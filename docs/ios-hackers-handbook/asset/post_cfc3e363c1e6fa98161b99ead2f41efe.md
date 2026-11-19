

```c
if (p->p_csflags & CS_KILL) {
    p->p_csflags |= CS_KILLED;
    proc_unlock(p);
    printk("CODE SIGNING: cs_invalid_page(0x%llx): "
    "p%d%d%s (pid %d) honoring CS_KILL, final status"
    "0x%x\n",
    vaddr, p->p_pid, p->p_comm, p->p_csflags);
    csproc_killed(p);
    psignal(p, SIGKILL);
    proc_lock(p);
}
```

## How the iOS Ensures No Changes Are Made to Signed Pages

If a platform wants to enforce code signing, it is not enough to enforce it at the time code is loaded. It must be enforced continually. This prevents signed code from being tampered with, new code from being injected into the process, and other nastiness. iOS enforces this by not allowing any executable and writable pages. This prevents code modification and the dynamic creation of new code (with the exception provided for just-in-time (JIT) compiling, discussed in the next section). Such provisions are possible because there is code in the kernel at all the spots in which memory region permissions are created or modified. For example, in vm_map_enter, which is used when allocating a range in a virtual address map, you see the following:

```c
#if CONFIG_EMBEDDED
    if (cur_protection & VM_PROT_WRITE) {
        if ((cur_protection & VM_PROT_EXECUTE) && !(flags & VM_FLAGS_MAP_JIT)) {
            printf("*EMBEDDED: %s curprot cannot be"
"write+execute, turning off execute\n",
            __PRETTY_FUNCTION__);
            cur_protection &= ~VM_PROT_EXECUTE;
        }
    }
#endif /* CONFIG_EMBEDDED */
```

This says if a page is requested that is writable, executable, and not intended for JIT, don't let it be executable. Furthermore, in vm_map_protect, which is used to change the permissions on address regions, you see basically the same thing:

```c
#if CONFIG_EMBEDDED
    if (new_prot & VM_PROT_WRITE) {
        if ((new_prot & VM_PROT_EXECUTE) &&
!(current->used_for_jit)) {
    printf("EMBEDDED: %s can't have both write"
"and exec at the same time\n",
__FUNCTION__);
new_prot = ~VM_PROT_EXECUTE;
    }
#endif
```

In both of these cases, the kernel restricts memory regions from being executable and writable, except in the case of just-in-time compiling, which is the next topic. Not surprisingly, both of the previous code snippets are patched during the jailbreaking procedure. Chapter 10 discusses jailbreaking in more detail.

## Discovering Dynamic Code Signing

From the time code signing was introduced in iOS 2.0 until iOS 4.3, the previously discussed description of code signing was all that existed. All code needed to be signed, and no unsigned memory could be executed. However, this strict code signing policy ruled out technologies like Just-In-Time compiling (JIT), which is a feature that allows bytecode interpreters to run significantly faster. Because many JavaScript interpreters utilize JIT, Apple’s desire to have MobileSafari run faster finally outweighed its desire for total control over all executing code. In iOS 4.3, Apple introduced the idea of dynamic code signing to allow JIT.

To run faster, bytecode interpreters using JIT determine what machine code the bytecode is trying to run, write the machine code to a buffer, mark it executable, and then execute it with the actual processor. With typical iOS code signing, this is impossible. To allow JIT, but still keep much of the security of the original code signing scheme, Apple chose a compromise. It would allow only certain processes (for example, MobileSafari) to make a memory region that was writable and executable to perform their JIT work. Furthermore, the process could make exactly one such region. Any attempts to make additional writable and executable regions would fail.

## Why MobileSafari Is So Special

Using `ldid`, as shown earlier, you can see the special entitlement given to MobileSafari — dynamic code signing:

```xml
# ldid -e /Applications/MobileSafari.app/MobileSafari
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
<key>com.apple.coreteam.allow-amr-decode</key>
<true/>
<key>com.apple.coremedia.allow-protected-content-playback</key>
<true/>
<key>com.apple.managedconfiguration.profiled-access</key>
<true/>
<key>com.apple.springboard.opensensitiveurl</key>
<true/>
<key>dynamic-codesigning</key>
<true/>
<key>keychain-access-groups</key>
<array>
<string>com.apple.cfnetwork</string>
<string>com.apple.identities</string>
<string>com.apple.mobilesafari</string>
</array>
<key>platform-application</key>
<true/>
<key>seatbelt-profiles</key>
<array>
<string>MobileSafari</string>
</array>
</dict>
</plist>
```

Only executables with this entitlement are allowed to create these special regions, and _only_ MobileSafari has this entitlement.
If you look inside the WebKit source code, it is possible to see the JIT space get allocated. Namely, within JavaScriptCore, in the file `ExecutableAllocatorFixedVMPool.cpp`, you see the allocation take place:

```cpp
#define MMAP_FLAGS (MAP_PRIVATE | MAP_ANON | MAP_JIT)
// Cook up an address to allocate at, using the following recipe:
// 17 bits of zero, stay in userspace kids.
// 26 bits of randomness for ASLR.
// 21 bits of zero, at least stay aligned within one level of
// the pagetables.
//
// But! - as a temporary workaround for some plugin problems
// (rdar://problem/612854),
// for now instead of 2^26 bits of ASLR lets stick with 25 bits of
// randomization plus 2^24, which should put up somewhere in the
// middle of userspace (in the address range
// 0x200000000000 . 0x3fffffffffff).
input_random = 0;
#if VL_POOL_ASLR
    int VL_Random = arc4random() & ((1 << 25) - 1);
    randomLocation = (1 << 24);
    randomLocation <<= 21;
#endif
m_base = mmap(reinterpret_cast<void*>(randomLocation),
m_totalHeapSize, INITIAL_PROTECTION_FLAGS, MMAP_FLAGS,
VM_TAG_FOR_EXECUTABLELOCATOR_MEMORY, 0);
```

To see the call in action, set a breakpoint at mmap with a condition for the protection flags to be readable, writable, and executable (RWX), for example, for the protection flags (kept in r2) to be 0x7.

```
(gdb) attach MobileSafari
Attaching to process 17078.
...
(gdb) break mmap
Breakpoint 1 at 0x3415656a
(gdb) condition 1 $r2==0x7
(gdb) c
Continuing.
Reading symbols for shared libraries . done
Reading symbols for shared libraries . done
Reading symbols for shared libraries . done
[Switching to process 17078 thread 0x2703]

Breakpoint 1, 0x3415656a in mmap ()
(gdb) i r
r0 0x0 0
r1 0x10000000 16777216
r2 0x7 7
r3 0x1802 6146
...
```

Therefore, MobileSafari calls mmap requesting an RWX region of size 0x1000000 (16MB) with the flags 0x1802. Looking in mmap.h in the iOS SDK, you see that this value corresponds to having the bits MAP_PRIVATE | MAP_JIT | MAP_ANON set, as the JavaScriptCore source code indicated it would. The fact that r0 is zero also reveals that VM_POOL_ASLR must not be defined, and so the location of the JIT buffer is purely reliant on the ASLR of the iOS heap. The most interesting of the flags passed is MAP_JIT, which is defined as follows:

```c
#define MAP_FILE 0x0000
#define MAP_JIT 0x8000
/* Allocate a region that will be used for JIT purposes */
```

You’ve seen how the allocation occurs; now check out how the kernel handles this special flag.

## How the Kernel Handles JIT

mmap, which in XNU, is in the file bsd/kern/kern_mman.c, shown below, contains a line that ensures that only the types of JIT allocations that MobileSafari make are acceptable, namely PRIVATE | ANON mappings:

```c
int
mmap(proc_t p, struct mmap_args *uap, user_addr_t *retval)
...
if ((flags & MAP_JIT) && ((flags & MAP_FIXED) || (flags & MAP_SHARED)) || (flags & MAP_FILE)) {
    return EINVAL;
}
```

Sometimes after that, a check is made for the proper entitlement:
...

```c
if ((flags & MAP_ANON)) {
    maxprot = VM_PROT_ALL;
#if CONFIG_MACF
    error = mac_proc_check_map_anon(p, user_addr,
                                    user_size, prot, flags, &maxprot);
    if (error) {
        return EINVAL;
    }
#endif
...
```

The decompilation of this check is shown in Figure 4.9.

![](img/a4b144ae360abaea350d56658929f29a_113_0.png)

### Figure 4.9: Decompilation of amfi_proc_check_map_anon

If you continue on with the mmap function, you arrive at where it processes the flag:
...

```c
if ((flags & MAP_JIT)) {
    alloc_flags |= VM_FLAGS_MAP_JIT;
}
...
result = vm_map_enter_mem_object_control(..., alloc_flags, ...);
```

This function is defined in osfmk/vm/vm_map.c:

```c
...
kern_return_t
```

