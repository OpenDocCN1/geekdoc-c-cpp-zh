

## 示例 3.10. 虚函数的语义

点击此处查看代码图片

```
01	class a {
02	public:
03		void f(void) {
04			cout << "base f" << '\n';
05		}
06	};
07
08	virtual void g(void) {
09		cout << "base g" << '\n';
10	};
11
12	class b: public a {
13	public:
14		void f(void) {
15			cout << "derived f" << '\n';
16		}
17
18		void g(void) {
19			cout << "derived g" << '\n';
20		}
21	};
22
23	int main(void) {
24		a *my_b = new b();
25		my_b->f();
26		my_b->g();
27		return 0;
28	}
```

类 b 派生自 a 并重写了两个函数。在 main() 中声明了指向基类的指针 my_b，但将其赋值为派生类 b 的对象。当在第 25 行调用非虚函数 my_b->f() 时，会调用与 a（基类）关联的 f() 函数。当在第 26 行调用虚函数 my_b->g() 时，会调用与 b（派生类）关联的 g() 函数。

大多数 C++ 编译器使用虚函数表（VTBL）来实现虚函数。VTBL 是一个函数指针数组，在运行时用于分发虚函数调用。每个单独的对象通过对象头中的虚指针（VPTR）指向 VTBL。VTBL 包含指向每个虚函数实现的指针。图 3.2 显示了示例中的数据结构。

![](img/306ff08bf9633cc820247ee762b7c9da_92_0.png)

有可能覆盖 VTBL 中的函数指针，或将 VPTR 更改为指向另一个任意 VTBL。这可以通过任意内存写入或直接向对象中溢出缓冲区来实现。缓冲区会覆盖对象的 VPTR 和 VTBL，并允许攻击者使函数指针执行任意代码。VPTR 破坏在野外尚未广泛出现，但如果其他技术失败，可以采用此技术 [Pincus 2004]。

## 3.8. atexit() 和 on_exit() 函数

atexit() 函数是 C 标准中定义的通用实用函数。atexit() 函数注册一个在正常程序终止时无需参数即被调用的函数。C 要求实现至少支持注册 32 个函数。SunOS 中的 on_exit() 函数执行类似功能。该函数也存在于 libc4、libc5 和 glibc 中 [Bouchaerine 2005]。

示例 3.11 所示的程序使用 atexit() 在 main() 的第 8 行注册 test() 函数。程序在退出前将字符串 "Exiting.\n" 赋值给全局变量 glob（第 9 行）。test() 函数在程序退出后被调用，并打印出该字符串。

## 示例 3.11. 使用 atexit() 的程序

点击此处查看代码图片

```
01  char *glob;
02
03  void test(void) {
04      printf("%s\n", glob);
05  }
06
07  int main(void) {
08      atexit(test);
09      glob = "Exiting.\n";
10  }
```

atexit() 函数的工作原理是将指定函数添加到退出时要调用的现有函数数组中。当调用 exit() 时，它会以后进先出（LIFO）顺序调用数组中的每个函数。因为 atexit() 和 exit() 都需要访问此数组，所以它被分配为全局符号（BSD 操作系统上的 __atexit 和 Linux 上的 _exit_funcs）。

示例 3.12 所示的 atexit 程序的 gdb 会话显示了 atexit 数组的位置和结构。在调试会话中，在 main() 中对 atexit() 的调用之前设置了一个断点并运行程序。然后执行对 atexit() 的调用以注册 test() 函数。在 test() 函数注册后，会显示 _exit_funcs 处的内存。每个函数都包含在由四个双字组成的结构中。每个结构中的最后一个双字包含函数的实际地址。通过检查这些地址处的内存，可以看到已注册了三个函数：_dl_fini()、_libc_csu_fini() 和我们的 test() 函数。可以通过任意内存写入或直接向 _exit_funcs 结构中溢出缓冲区来将控制权转移到任意代码。请注意，即使易受攻击的程序没有显式调用 atexit() 函数，_dl_fini() 和 _libc_csu_fini() 函数也会存在。

## 示例 3.12. 使用 gdb 调试 atexit 程序

点击此处查看代码图片

```
(gdb) b main
Breakpoint 1 at 0x80483f6: file atexit.c, line 6.
(gdb) r
Starting program: /home/rcs/book/dtors/atexit

Breakpoint 1, main (argc=1, argv=0xbffff744) at atexit.c:6
6           atexit(test);
(gdb) next
7           glob = "Exiting.\n";
(gdb) x/12x _exit_funcs
0x42130e60 <__init>:    0x00000000  0x00000003  0x00000004  0x4000c660
0x42130e70 <__init+16>: 0x00000000  0x00000000  0x00000004  0x08048484
0x42130f00 <__init+32>: 0x00000000  0x00000000  0x00000004  0x08048438
(gdb) x/4x 0x4000c660
0x4000c660 <_dl_fini>:  0x57e58955  0x5ce85356  0x81000054  0x0091c1c3
(gdb) x/3x 0x08048484
0x08048484 <__libc_csu_fini>: 0x53e58955  0x9510b850  0x102d0804
(gdb) x/8x 0x08048438
0x08048438 <test>: 0x83e58955  0xec8308ec  0x2035ff08  0x68080496
```

## 3.9. longjmp() 函数

C 标准定义了 setjmp() 宏、longjmp() 函数和 jmp_buf 类型，可用于绕过正常的函数调用和返回机制。

setjmp() 宏保存其调用环境以供 longjmp() 函数稍后使用。longjmp() 函数恢复由 setjmp() 宏最近一次调用保存的环境。示例 3.13 显示了 longjmp() 函数如何将控制权返回到 setjmp() 调用点。

## 示例 3.13. longjmp() 函数的示例用法

点击此处查看代码图片

```
01  #include <setjmp.h>
02  jmp_buf buf;
03  void g(int n);
04  void h(int n);
05  int n = 6;
06  void f(void) {
07
08  setjmp(buf);
09

10  g(n);
11  }
12

13  void g(int n) {
14      h(n);
15  }
16

17  void h(int n) {
18      longjmp(buf, 2);
19  }
```

示例 3.14 显示了 Linux 上 jmp_buf 数据结构及其相关定义的实现。jmp_buf 结构（第 11–15 行）包含三个字段。调用环境存储在 __jmpbuf 中（第 1 行声明）。jmp_buf 类型是一个包含六个元素的整数数组。#define 语句指示每个数组元素中存储的值。例如，基指针（BP）存储在 __jmp_buf[3] 中，程序计数器（PC）存储在 __jmp_buf[5] 中。

## 示例 3.14. jmp_buf 结构的 Linux 实现

点击此处查看代码图片

```
01  typedef int __jmp_buf[6];

03  #define JB_BX 0
04  #define JB_SI 1
05  #define JB_DI 2
06  #define JB_BP 3
07  #define JB_SP 4
08  #define JB_PC 5

09

10  #define JB_SIZE 24

12  typedef struct __jmp_buf_tag {
13      __jmp_buf __jmpbuf;
14      int mask_was_saved;
15      __sigset_t __saved_mask;
16  } jmp_buf[1];
```

示例 3.15 显示了 Linux 上为 longjmp() 命令生成的汇编指令。第 2 行的 movl 指令恢复 BP，第 3 行的 movl 指令恢复堆栈指针（SP）。第 4 行将控制权转移到存储的 PC。

## 示例 3.15. Linux 上为 longjmp() 生成的汇编指令

点击此处查看代码图片

```
longjmp(env, i)
1  movl i, %eax /* return i */
2  movl env, __jmpbuf[JB_BP], %ebp
3  movl env, __jmpbuf[JB_SP], %esp
4  jmp (env, __jmpbuf[JB_PC])
```

可以通过用 shellcode 的起始地址覆盖 jmp_buf 缓冲区中 PC 的值来利用 longjmp() 函数。这可以通过任意内存写入或直接向 jmp_buf 结构中溢出缓冲区来实现。

## 3.10. 异常处理

异常是过程正常操作之外的任何事件。例如，除以零会生成异常。许多程序员实现异常处理程序块来处理这些特殊情况并避免意外的程序终止。此外，异常处理程序是链式的，并按定义的顺序调用，直到有一个能够处理异常。

Microsoft Windows 支持以下三种类型的异常处理程序。操作系统按给定顺序调用它们，直到有一个成功。

- 1. 矢量异常处理（VEH）。这些处理程序首先被调用以覆盖结构化异常处理程序。这些异常处理程序是在 Windows XP 中添加的。
- 2. 结构化异常处理（SEH）。这些处理程序实现为每函数或每线程异常处理程序。

