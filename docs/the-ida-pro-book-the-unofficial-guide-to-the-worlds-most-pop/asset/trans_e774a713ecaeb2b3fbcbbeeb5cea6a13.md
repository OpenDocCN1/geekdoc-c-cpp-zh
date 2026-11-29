
使用了对后续 shellcode 没有影响的 1 字节指令。由于此类 NOP 滑行可以存在无限多种排列，网络入侵检测系统识别并对 NOP 滑行发出警报的风险因此降低。最后，对被攻击应用程序的一些了解可能有助于区分供应用程序消费的数据元素与旨在被执行的 shellcode。在这种情况下，稍加努力，IDA 将前面的二进制内容反汇编为如下所示：

```
seg000:00000000    db    0ADh ; j
seg000:00000001    db    2
seg000:00000002    db    0Eh
seg000:00000003    db    8
seg000:00000004    db    1
seg000:00000005    db    0
seg000:00000006    db    0
seg000:00000007    db    0
seg000:00000008 ; ----------------------------------------------------------------
seg000:00000009    inc    edi
seg000:00000009    inc    ebx
seg000:0000000A    dec    esi
...                ; NOP slide and shellcode initialization omitted
seg000:0000006D    push    edx
seg000:0000006E    push    edx
seg000:0000006F loc_6F:
seg000:0000006F    inc    word ptr [esi-18h] ; CODE XREF: seg000:0000007Ej
seg000:00000073    push    10h
seg000:00000075    pop    eax
seg000:00000076    int    80h ; LINUX - sys pause
seg000:00000078    cmp    dword ptr [esi], 4B434148h
seg000:0000007E    jnz    short loc_6F
seg000:00000080    pop    edx
seg000:00000081    pop    edi
seg000:00000082    push    2
seg000:00000084    pop    ecx
seg000:00000085 loc_85:
seg000:00000085    push    5Ah ; 'Z' ; CODE XREF: seg000:000008Fj
seg000:00000087    pop    eax
seg000:00000088    cdq
seg000:00000089    push    ecx
seg000:0000008A    push    edi
seg000:0000008B    push    ecx
seg000:0000008C    int    80h ; LINUX - old_mmap
seg000:0000008E    dec    ecx
seg000:0000008F    jns    short loc_85
seg000:00000091    push    edx
seg000:00000092    push    'hs//'
seg000:00000097    push    'nib//'
...                ; continues to invoke execve to spawn the shell
```

值得注意的一点是，数据流 ❶ 的前 8 个字节实际上是协议数据，而不是 shellcode，因此我们选择不对它们进行反汇编。此外，IDA 似乎错误识别了 ❷ 和 ❸ 处正在进行的系统调用。我们省略了该漏洞利用程序针对的是 FreeBSD 应用程序这一事实，而这一事实有助于解码 payload 中使用的系统调用号。由于 IDA 只能标注 Linux 系统调用号，我们不得不做一些研究，才知道 FreeBSD 系统调用 29（1dh）实际上是 `recvfrom`（而不是 `pause`），系统调用 90（5Ah）实际上是 `dup2` 函数（而不是 `old_mmap`）。

由于 shellcode 缺乏对 IDA 有用的任何头部信息，通常要正确反汇编它需要格外注意。此外，shellcode 编码器经常被用作规避入侵检测系统的手段。此类编码器产生的影响与混淆工具对标准二进制文件产生的影响非常相似，进一步使 shellcode 反汇编过程复杂化。

# 总结

请记住，IDA 并不是一种能让漏洞从二进制文件中自动跳出来的银弹。如果你的最终目标只是使用 IDA 进行漏洞分析，那么明智的做法是尽可能实现自动化。在开发用于分析二进制文件的算法时，你应当始终考虑如何将这些算法自动化，以便在未来的分析任务中节省时间。最后，重要的是要明白，无论阅读多少最好的书籍，都不能使你精通漏洞分析和漏洞利用开发。如果你有兴趣提升技能，就必须练习。许多网站正是为此提供了练习挑战；一个很好的起点是位于 [http://www.overthewire.org/wargames/](http://www.overthewire.org/wargames/) 的 Wargames 部分。

## 23

### 真实世界中的 IDA 插件

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_524_0.png)

鉴于多年来 IDA 被用于各种各样的场景，大量插件被开发出来，以添加人们在特定 IDA 应用中发现有用的功能，这并不令人意外。如果你决定想利用他人的成果，要知道，公开可用的插件并没有一站式商店。你可能会找到插件引用的三个主要位置是 Hex-Rays 下载页面，[^1] OpenRCE 下载页面，[^2] 以及 RCE 逆向工程论坛。[^3] 当然，花点时间用 Google 搜索也无妨。

与任何其他公开可用的软件一样，在尝试安装第三方插件时，你可能会遇到一些挑战。在插件开发者选择发布其成果的情况下，插件会以源代码、编译后的二进制文件或两者的形式分发。如果被迫从源代码构建，你必须处理插件作者提供的 make 文件（或等效文件），它们可能与你的特定编译器配置兼容，也可能不兼容。另一方面，如果插件以二进制形式分发，它可能是使用与你所用 IDA 版本不兼容的 SDK 版本构建的，这意味着在作者选择发布更新版本之前，你根本无法运行该插件。最后，插件可能具有外部依赖项，必须满足这些依赖项才能构建它、运行它或两者兼而有之。

在本章中，我们将回顾几个流行的 IDA 插件：它们的用途；在哪里获取它们；以及如何构建、安装和使用它们。

### Hex-Rays

Hex-Rays 或许堪称所有 IDA 插件中的元老，它是一个反编译器插件，能够为编译后的 ARM 或 32 位 x86 二进制文件中的函数生成“类 C 伪代码”[^4]。Hex-Rays 是由开发 IDA 的同一家公司创建并销售的商业插件。该反编译器适用于所有 32 位版本的 IDA。Hex-Rays 仅以二进制形式提供，安装方法是将提供的插件复制到 `<IDADIR>/plugins`。在线提供了使用 Hex-Rays 的手册，[^5] 该手册很好地概述了 Hex-Rays 的使用方法，并包含一些用于创建反编译器插件的 Hex-Rays SDK[^6] 文档。

安装后，可通过 View ▸ Open Subviews ▸ Pseudocode（快捷键 F5）激活反编译器，以反编译光标所在函数；或通过 File ▸ Produce File ▸ Create C File（快捷键 CTRL-F5）反编译数据库中的所有函数并将其保存到文件。

当你为单个函数生成伪代码时，IDA 显示区中会打开一个包含反编译函数的新子视图（选项卡窗口）。清单 23-1 展示了使用 Hex-Rays 检查 Defcon 15 Capture the Flag 二进制文件时生成的伪代码示例。每次为函数生成伪代码时，Hex-Rays 都会打开一个新的选项卡窗口来显示结果。

```c
signed int __cdecl sub_8048B4(int fd)
{
    int v1; // eax@1
    signed int v2; // edx@1
    char buf; // [sp+4h] [bp-20Bh]@2
    char s; // [sp+104h] [bp-108h]@2

    v1 = sub_8048B4(fd, (int)"Hans Brix? Oh no! Oh, herro. Great to see you again, Hans! ", 0);
    v2 = -1;
    if ( v1 != -1 )
    {
        recv(fd, &buf, 0x100u, 0);
        snprintf(&s, 0x12Cu, "Hans Brix says: \"%s\"\n", &buf);
    }
    sub_8048844(fd, (int)&s, 0);
    v2 = 0;
}
return v2;
}
```

*清单 23-1：Hex-Rays 输出示例*

请注意，尽管 Hex-Rays 对参数（a1、a2 等）和局部变量（v1、v2）使用的虚拟命名约定与 IDA 中使用的略有不同，但区分函数参数和局部变量的能力仍然存在。如果你已在反汇编中更改了任何变量的名称，反编译器将使用这些名称，而不是内部生成的虚拟名称。

| 名称 | Hex-Rays 反编译器 |
| --- | --- |
| 作者 | Ilfak Guilfanov, Hex-Rays.com |
| 分发形式 | 仅二进制 |
| 价格 | US$2,239 |
| 描述 | 从编译后的 ARM 或 32 位 x86 函数生成类 C 伪代码 |
| 信息 | [http://www.hex-rays.com/decompiler.shtml](http://www.hex-rays.com/decompiler.shtml) |

Hex-Rays 利用与 IDA 相同的线索来推断数据类型；不过，你可能会注意到会发生一些类型强制转换，以强制进行类型转换，因为在操作中使用的类型似乎与 Hex-Rays 的预期不匹配。为方便起见，你可以通过右键单击并选择 Hide Casts 菜单选项，让 Hex-Rays 隐藏所有强制转换。

打开伪代码窗口后，你可以几乎像使用源代码编辑器和导航器一样使用它。在伪代码窗口内导航和编辑，与在标准 IDA 反汇编窗口内导航和编辑非常相似。例如，双击函数名会立即在伪代码窗口内反编译所选函数。许多编辑功能可通过上下文相关菜单使用，如图 23-1 所示，包括更改变量和函数的名称及类型的能力。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_526_0.png)

*图 23-1：Hex-Rays 反编译器编辑选项*

[^1]: 参见 [http://www.hex-rays.com/idapro/download.htm](http://www.hex-rays.com/idapro/download.htm).
[^2]: 参见 [http://www.openrce.org/downloads/](http://www.openrce.org/downloads/).
[^3]: 参见 [http://www.woodmann.com/forum/index.php](http://www.woodmann.com/forum/index.php).
[^4]: 参见 [http://www.hex-rays.com/decompiler.shtml](http://www.hex-rays.com/decompiler.shtml).
[^5]: 参见 [http://www.hex-rays.com/manual/](http://www.hex-rays.com/manual/).
[^6]: 参见 [http://www.hexblog.com/?p=107](http://www.hexblog.com/?p=107)。不要与 IDA SDK 混淆。

