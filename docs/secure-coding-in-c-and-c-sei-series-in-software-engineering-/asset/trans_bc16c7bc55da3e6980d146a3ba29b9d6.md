

![](img/306ff08bf9633cc820247ee762b7c9da_142_0.png)

## 图 4.21. 内存访问错误检查（来源：[Rational 2003]）

PurifyPlus 除了具备 Purify 的功能外，还包括两项功能。PurifyPlus 执行代码覆盖率和性能分析，并且同时适用于 Windows 和 Linux。它能识别未经测试的代码行，并找出应用程序性能瓶颈。

## Valgrind

Valgrind 允许您分析和调试 Linux/x86-32 可执行文件 [Valgrind 2004]。该系统由软件中的合成 x86-32 CPU 和一组调试、分析及其他工具组成。该架构是模块化的，因此可以轻松创建新工具，而不会干扰现有结构。Valgrind 与 CPU、操作系统以及（在较小程度上）编译器和基本 C 库的细节紧密相关。Valgrind 可在多个 Linux 平台上使用，并根据 GNU 通用公共许可证第 2 版授权。

Valgrind 包含内存检查工具 Memcheck，用于检测常见的内存错误。此类错误包括访问无效内存、使用未初始化的值、错误释放内存以及内存泄漏。但是，Memcheck 不检查静态数组的边界。

在以下代码中，如果输入过长的字符串，Valgrind 将检测到缓冲区溢出：

单击此处查看代码图像

```
1 /* caesar.c */
2 #define LINELENGTH 80
3 /* ... */
4 if ((inbuf = malloc(LINELENGTH)) )
5 errx(1, "Couldn't allocate memory. ");
6 while (fgets(inbuf, 100, infile)
```

发生溢出时，Valgrind 会生成类似于以下的消息，指出 80 字节内存块之后写入了字节。

单击此处查看代码图像

```
[...lots of invalid read/write messages...]
==22501== Invalid write of size 1
==22501== at 0x401E842: memcpy(mc_replace_strmem.c:406)
==22501== by 0x4085102: _IO_getline_info(in /lib/tls/...
==22501== by 0x4084F8E: _IO_getline(in /lib/tls/...
==22501== by 0x4083F1B: fgets(in /lib/tls/i686/libc/libc-2.3.6.so)
==22501== by 0x8048873: main (caesar.c:43)
==22501== Address 0x401603A7 is 15 bytes after block of size 80 alloc'd
==22501== at 0x401C621: malloc (vg_replace_malloc.c:149)
==22501== by 0x80487CA: main (caesar.c:43)
[...]
==22501== ERROR SUMMARY: 52 errors from 7 contexts
==22501== malloc/free: in use at exit: 2,032 bytes in 27 blocks.
==22501== malloc/free: 27 allocs, 0 frees, 2,032 bytes allocated.
```

Valgrind 还检测以下程序片段中未初始化值的使用：

单击此处查看代码图像

```
1 /* in decrypt() of caesar.c */
2 int i;
/* ... */
4 if ((rot < 0) || (rot > 26))
5     errx(i, "bad rotation value");
```

在这种情况下，Valgrind 生成一条消息，指出 i 的值未初始化：

单击此处查看代码图像

```
==20338== SyscallParamExecve_group contains uninitialized byte(s)
==20338==    at 0x40BC4F4: _Exit (in /lib/tls/i686/cmov/libc-2.3.6.so)
==20338==    by 0x40B80924: execv (in /lib/tls/i686/cmov/libc-2.3.6.so)
==20338==    by 0x80488C8: decrypt (caesar.c:62)
==20338==    by 0x8048848: main (caesar.c:51)
==20338==
==20338== ERROR SUMMARY: 1 errors from 1 contexts
```

Valgrind 还有助于检测内存泄漏的存在。例如，以下报告显示分析的程序包含多个内存泄漏。内存泄漏可能允许攻击者对受影响的程序造成拒绝服务。

单击此处查看代码图像

```
==6436== 1,300 bytes in 13 blocks are lost in loss record 4 of 4
==6436==    at 0x4022A88: malloc (vg_replace_malloc.c:207)
==6436==    by 0x80488FB: decrypt (caesar.c:64)
==6436==    by 0x8048863: main (caesar.c:51)
==6436==
==6436== LEAK SUMMARY:
==6436==    definitely lost: 1,432 bytes in 27 blocks.
==6436==      possibly lost: 0 bytes in 0 blocks.
==6436==    still reachable: 704 bytes in 2 blocks.
==6436==         suppressed: 0 bytes in 0 blocks.
```

## Insure++

Parasoft Insure++ 是一种自动化运行时应用程序测试工具，可检测内存损坏、内存泄漏、内存分配错误、变量初始化错误、变量定义冲突、指针错误、库错误、I/O 错误和逻辑错误 [Parasoft 2004]。

在编译期间，Insure++ 读取并分析源代码，在每一行周围插入测试和分析函数。Insure++ 构建所有程序元素的数据库。特别是，Insure++ 检查以下类别的动态内存问题：

- 从已释放内存中读取或向其写入
- 将悬空指针作为参数传递给函数或从函数返回它们
- 多次释放同一内存块
- 尝试释放静态分配的内存
- 释放栈内存（局部变量）
- 传递一个指向 `free()` 但不指向内存块开头的指针
- 使用 `NULL` 或未初始化指针调用 `free`
- 将错误数据类型的参数传递给 `malloc()`、`calloc()`、`realloc()` 或 `free()`

## Application Verifier

Microsoft 的 Application Verifier 帮助您发现 Windows 平台应用程序代码中常见的兼容性问题。

Page Heap 实用程序（以前曾随 Windows 应用程序兼容性工具包分发）已集成到 Application Verifier 的 Detect Heap Corruptions 测试中。它侧重于损坏而非泄漏，并能发现几乎任何可检测的堆相关错误。

Application Verifier 页堆测试的一个优点是，许多错误可以在发生时即被检测到。例如，动态分配缓冲区末尾的 off-by-one 字节错误可能会导致立即发生访问违例。对于无法即时检测的错误类别，错误报告会延迟，直到块被释放为止。

## 4.9. 著名漏洞

许多著名漏洞源于动态内存管理的不当使用。基于堆的缓冲区溢出相对常见。双重释放漏洞较为新颖，因此已知病例较少。向已释放内存写入并未被视为一种独立的漏洞类型，因此频率数据不易获得。

## CVS 缓冲区溢出漏洞

CVS 是一种广泛使用的源代码维护系统。CVS 在处理条目行中修改和未修改标志的插入方式中存在堆缓冲区溢出漏洞。该漏洞已在以下文档中描述：

- [US-CERT 技术网络安全警报 TA04-147A](www.us-cert.gov/cas/techalerts/TA04-147A.html)
- [US-CERT 漏洞通告 VU#192038](www.kb.cert.org/vuls/id/192038)

当 CVS 处理条目行时，会分配一个额外的内存字节来标记条目为已修改或未修改。CVS 不会检查是否已为标志预先分配了一个字节，这会导致 off-by-one 缓冲区溢出。通过多次调用易受攻击的函数并将特定字符插入条目行，远程攻击者可以覆盖多个内存块。在某些环境中，CVS 服务器进程由 Internet 服务守护进程 (inetd) 启动，并可能以 root 权限运行。

## Microsoft 数据访问组件 (MDAC)

远程数据服务 (RDS) 组件为客户端向后端数据库请求服务提供了一个中间步骤，使网站能够对请求应用业务逻辑。

RDS 组件中的数据存根函数包含对缓冲区的未检查写入。该函数解析传入的 HTTP 请求并生成 RDS 命令。缓冲区溢出漏洞可能被利用来在分配的内存中造成缓冲区溢出。该漏洞已在以下文档中描述：

- [Microsoft 安全公告 MS02-065](www.microsoft.com/technet/security/bulletin/MS02-065.mspx)
- [CERT 公告 CA-2002-33](www.cert.org/advisories/CA-2002-33.html)
- [CERT 漏洞通告 VU#542081](www.kb.cert.org/vuls/id/542081)

该漏洞有两种利用方式。第一种涉及攻击者向易受攻击的服务（例如 IIS 服务器）发送恶意 HTTP 请求。如果启用了 RDS，攻击者可以在 IIS 服务器上执行任意代码。RDS 在 Windows 2000 和 Windows XP 系统中默认禁用。可以通过遵循 Microsoft 安全公告中的说明在其他系统上禁用它。

利用此漏洞的另一种方式涉及恶意网站托管一个页面，该页面通过客户端应用程序（例如 Internet Explorer）利用 MDAC RDS 存根中的缓冲区溢出。攻击者可以以查看恶意网页的用户身份运行任意代码。大多数在 Windows XP 之前的操作系统上运行 Internet Explorer 的系统都易受此攻击。

## CVS 服务器双重释放

CVS 服务器中的双重释放漏洞可能允许远程攻击者在易受攻击的系统上执行任意代码或命令，或导致拒绝服务。该漏洞已在以下文档中描述：

- [CERT 公告 CA-2003-02](www.cert.org/advisories/CA-2003-02.html)
- [CERT 漏洞通告 VU#650937](www.kb.cert.org/vuls/id/650937)

CVS 服务器包含一个双重释放漏洞，该漏洞可通过一组特制的目录更改请求触发。在处理这些请求时，错误检查函数可能会多次尝试 free() 相同的内存引用。如本章所述，释放已释放的内存可能导致堆损坏，攻击者可能利用此来执行任意代码。

## MIT Kerberos 5 中的漏洞

MIT 实现的 Kerberos 5 协议中存在多个双重释放漏洞。这些漏洞已在以下文档中描述：

- [MIT krb5 安全公告 2004-002](http://web.mit.edu/kerberos/advisories/MITKRBS-SA-2004-002-dbl-free.txt)
- [US-CERT 技术网络安全警报 TA04-247A](www.us-cert.gov/cas/techalerts/TA04-247A.html)
- [US-CERT 漏洞通告 VU#866472](www.kb.cert.org/vuls/id/866472)

特别是，VU#866472 描述了 MIT Kerberos 5 库中 krb5_rd_cred() 函数的一个双重释放漏洞。在 krb5-1.3.2 版本之前的 krb5_rd_cred() 实现中包含代码，当解码器返回错误时显式释放由 ASN.1 解码器函数 decode_krb5_enc_cred_part() 返回的缓冲区。这是一个双重释放
