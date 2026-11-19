

```
*csflags |= CS_HARD|CS_KILL;
)
return 0;
}
```

如果未设置 CS_HARD 和 CS_KILL 标志，代码签名实际上已被禁用。然而，当前越狱为何修补此变量尚不清楚，因为 mac_vnode_check_exec() 策略检查（在 execve() 和 posix_spawn() 系统调用中使用）已被 proc_enforce 补丁禁用，如下面的代码所示：

```
int mac_vnode_check_exec(vfs_context_t ctx, struct vnode *vp,
struct image_params *imgp)
{
kauth_cred_t cred;
int error;
if ((mac_vnode_enforce || !mac_proc_enforce))
return (0);
cred = vfs_context_ucred(ctx);
MAC_CHECK(vnode_check_exec, cred, vp, vp->v_label,
(imgp == NULL) ? imgp->ip_execlabelp : NULL,
(imgp == NULL) ? imgp->ip_ndp->ni_cnd : NULL,
(imgp == NULL) ? imgp->ip_csflags : NULL);
return (error);
}
```

如果 proc_enforce 标志被设置为 0（大多数公开越狱都会这样做），AMFI 策略检查根本不会被执行。相反，检查会返回成功。因此，只有在未修改 proc_enforce 标志时，此补丁才有用，而在我们所知的一些非公开越狱中，情况正是如此。

## PE_i_can_has_debugger

iOS 内核导出了一个名为 PE_i_can_has_debugger() 的函数。它在内核的多个位置以及若干内核扩展中用于确定是否允许调试。例如，如果此函数未返回 true，则无法使用 KDP 内核调试器。由于此函数在 XNU 源代码中不可用，您可以在此处阅读其反编译代码：

```
int PE_i_can_has_debugger(int *pFlag)
{
int v1; // r1@3
if ( pFlag )
{
if ( debug_enable )
v1 = debug_boot_arg;
else
v1 = 0;
*PFlag = v1;
return debug_enable;
}
```

在 iOS 4.3 之前的越狱中，此函数被修补为始终返回 true。这似乎有效，直到我们尝试使用 KDP 内核调试器。设置调试启动参数导致一些 iOS 内核扩展出现内核恐慌，因为此时返回 true 并未完全模拟原始函数。这就是为什么大多数当前越狱不再修补该函数的代码，而是在内存中修补 `debug_enable` 变量。要确定此变量的地址，有必要分析 `PE_i_can_has_debugger()` 函数的代码。由于此变量位于内核的未初始化数据段中，此补丁只能在运行时执行。要查找启动期间初始化此变量的代码，应搜索字符串 `debug_enabled`。这将直接引导您找到将值复制到该变量中的代码。

## vm_map_enter

当内存被映射到进程的地址空间时，会调用内核函数 `vm_map_enter()` 来在虚拟地址映射中分配一个范围。例如，您可以通过使用 `mmap()` 系统调用来触发此函数。在越狱的背景下，此函数很有趣，因为它强制执行一条规则：映射的内存不能同时可写和可执行。以下代码强制执行此规则。如果您想查看该函数的完整代码，请查看文件 `/osfmk/vm/vm_map.c`。如代码所示，如果同时设置了 `VM_PROT_WRITE` 标志，则会清除 `VM_PROT_EXECUTE` 标志：

```
kern_return_t vm_map_enter(
vm_map_t map,
vm_map_offset_t *address, /* IN/OUT */
vm_map_size_t size,
vm_map_offset_t mask,
int flags,
vm_object_t object,
vm_object_offset_t offset,
boolean_t needs_copy,
vm_prot_t cur_protection,
vm_prot_t max_protection,
vm_inherit_t inheritance)
{
...
if (cur_protection & VM_PROT_WRITE){
if ((cur_protection & VM_PROT_EXECUTE) && !(flags &
VM_FLAGS_MAP_JIT)) {
    printf("EMBEDDED: %s corrupt cannot be write+execute.
    turning off execute\n", __PRETTY_FUNCTION__);
    cur_protection &= ~VM_PROT_EXECUTE;
}
}
```

如您在第 4 章中所见，该规则有一个例外，即所谓的 JIT（即时编译）映射。这是一种特殊的内存区域，允许同时可写和可执行，这是 MobileSafari 内部 JIT JavaScript 编译器所必需的。应用程序只能使用一次此例外，并且前提是它具有动态代码签名权利。

到目前为止，这仅适用于 MobileSafari。所有其他应用程序都不能拥有自修改代码、动态代码生成器或 JIT 编译器，例外情况是 Charlie Miller 发现的动态代码签名漏洞，该漏洞在第 4 章中讨论。对于完整的越狱来说，这是一个不想要的限制，因为它禁止运行时修补应用程序，而这是流行的 MobileSubstrate 所必需的。此外，许多可用于越狱 iPhone 的模拟器也需要自修改代码。

要找到修补此检查的最佳方法，应查看 iOS 内核二进制文件。虽然 `vm_map_enter()` 函数没有符号，但通过查找包含 `vm_map_enter` 的字符串，可以非常容易地找到该函数。查看检查的 ARM 汇编代码表明，存在多种不同的单字节补丁来禁用该检查。例如，可以将 `AND.W R0, R1, #6` 更改为 `AND.W R0, R1, #8`；或者将 `BIC.W R0, R0, #4` 更改为 `BIC.W R0, R0, #0`：

```
800497C6 LDR R1, [R7,#cur_protection]
800497C8 AND.W R0, R4, #0x80000
800497CC STR R0, [SP,#0x88+var_54]
800497CE STR R1, [SP,#0x88+var_78]
800497D0 AND.W R0, R1, #6
800497D4 CMP R0, #6
800497D6 ITT EQ
800497D8 LDREQ R0, [SP,#0x88+var_54]
800497DA CMPEQ R0, #0
800497DC BNE loc_800497F0
800497DE LDR.W R1, =aKernReturn_
800497E2 MOVS R0, #0
800497E4 BL sub_8001D608
800497E8 LDR R0, [R7,#cur_protection]
800497EA BIC.W R0, R0, #4
800497EE STR R0, [SP,#0x88+var_78]
```

对于仅出于安全研究目的或为了获得 shell 访问权限而越狱 iPhone 的人来说，不需要此补丁。实际上，修补此限制是适得其反的，因为手机的表现会不那么像默认的 iPhone。

## vm_map_protect

当映射内存的保护发生更改时，会调用内核函数 vm_map_protect()。例如，您可以通过使用 mprotect() 系统调用来触发此操作。与 vm_map_enter() 函数类似，它不允许将保护更改为同时可写和可执行。以下代码强制执行此规则。如果您想更详细地查看，也可以在文件 /osfmk/vm/vm_map.c 中找到此函数的完整代码。如代码所示，如果同时设置了 VM_PROT_WRITE 标志，则会再次清除 VM_PROT_EXECUTE 标志：

```
kern_return_t vm_map_protect(
    register vm_map_t map,
    register vm_map_offset_t start,
    register vm_map_offset_t end,
    register vm_prot_t new_prot,
    register boolean_t set_max)
{
    ...
}
#if CONFIG_EMBEDDED
    if ((new_prot & VM_PROT_WRITE)) {
        if ((new_prot & VM_PROT_EXECUTE) && !(current->used_for_jit)) {
            printf("EMBEDDED: %s can't have both write and exec at the same time\n", __FUNCTION__);
            new_prot &= ~VM_PROT_EXECUTE;
        }
    }
#endif
```

同样可以看出，仅为用于 JIT 的内存范围做出了例外，这些范围只能由具有动态代码签名权利的应用程序创建。其他任何应用程序都不能使用 mprotect() 使内存区域同时可写和可执行。因此，标准越狱会修补此检查，以允许应用程序将先前分配的内存设置为可写和可执行。

要修补此函数，首先必须找到它。虽然没有内核符号指向它，但函数中对字符串 vm_map_protect 的引用使其易于查找。查看 ARM 反汇编代码表明，同样可以应用两种替代的单字节补丁来移除安全检查。可以将 AND.W R1, R6, #6 更改为 AND.W R1, R6, #8；或者将 BIC.W R6, R6, #4 更改为 BIC.W R6, R6, #0：

| Address | Instruction | Operands |
|---|---|---|
| 8004A950 | AND.W | R1, R6, #6 |
| 8004A954 | CMP | R1, #6 |
| 8004A956 | IT EQ | |
| 8004A958 | TSTEQ.W | R0, #0x40000000 |
| 8004A95C | BNE | loc_8004A96A |
| 8004A95E | BIC.W | R6, R6, #4 |

