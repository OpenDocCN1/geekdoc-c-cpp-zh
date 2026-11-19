

```
Breakpoint 1 at 0x400538: file hello.c, line 10.
(gdb) break foo
Breakpoint 2 at 0x400524: file hello.c, line 5.
(gdb) run
Starting program: /afs/asu.edu/users/x/l/kxiao8/CSE240/debugthis
warning: no loadable sections found in added symbol-file system-supplied DSO at
0x7aaaaaaab000
Breakpoint 1, main () at hello.c:10
warning: Source file is more recent than executable.
10
10
    printf("Hello CSE240!\n");
(gdb) s
Hello CSE240!
11
11
    foo();
(gdb) b a
Breakpoint 2, foo () at hello.c:5
5
5
    printf("foo\n");
(gdb)
```

- 5. 另一种选择是使用 "step-over" 或 n，在逐行执行时跳过函数调用。

- 6. 执行一行后，我们也可以使用 print i 打印变量值，例如。

```
Breakpoint 1 at 0x400538: file hello.c, line 10.
(gdb) run
Starting program: /afs/asu.edu/users/x/l/kxiao8/CSE240/debugthis
warning: no loadable sections found in added symbol-file system-supplied DSO at
0x7aaaaaaab000
Breakpoint 1, main () at hello.c:10
10
10
    printf("Hello CSE240!\n");
(gdb) n
Hello CSE240!
11
11
    foo();
(gdb) n
12
12
    int i = 2;
(gdb) n
13
13
    }
(gdb) print i
$1 = 2
```

- 7. 最后，要退出调试器，可以使用 quit，如果程序仍在运行，则输入 y。

内存泄漏检测工具也包含在 GNU GCC 中。例如，Valgrind 是一个 GNU GCC/C++ 内存泄漏检测工具。其详细信息可在以下网址找到：

http://www.valgrind.org/docs/

该工具已安装在 ASU 通用服务器的 GNU GCC/G++ 中。以下命令可用于包含内存泄漏检测工具：

```
g++ -o myProg -g myProg.cc // Compile
// The use of -g allows exact line numbers in error messages
valgrind --leak-check=full --tool=memcheck ./myProg
```

## B.2.6 常用 GCC 编译器选项

GCC 有许多可用选项。为方便起见，我们在表 B.3 中列出了一些常用选项。可以在一个命令中应用多个选项。

| 命令 | 编译选项描述 |
|---|---|
| gcc hello.c | 无选项。它生成默认可执行代码：a.out |
| gcc hello.c -o hello | -o 生成可执行代码：hello |
| gcc -Wall hello.c -o hello | -Wall 生成警告 |
| gcc -E hello.c > hello.i | -E 生成预处理器（宏）输出并将其重定向到 hello.i |
| gcc -S hello.c > hello.s | -S 生成汇编代码输出并将其重定向到 hello.s |
| gcc -c hello.c | -c 生成不链接的目标文件并保存为 hello.o |
| gcc -Wall -v hello.c -o hello | -v 打印编译步骤 |

表 B.3. 常用 GCC 编译选项。

## B.2.7 C/C++ 运算符

表 B.4 列出了 C 和 C++ 运算符、它们的优先级、描述和结合性。表格还在描述部分指明了无法重载的运算符。

[参考：https://en.wikipedia.org/wiki/Operators_in_C_and_C%2B%2B]

| 优先级 | 运算符 | 描述 | 结合性 |
|---|---|---|---|
| 1（最高） | :: | 作用域解析（仅限 C++）。不可重载。 | 无 |
| 2 | ++ | 后置递增 | 从左到右 |
| | -- | 后置递减 | |
| | () | 函数调用 | |
| | [] | 数组下标 | |
| | . | 通过值语义进行元素选择。不可重载。 | |
| | -> | 通过指针进行元素选择 | |
| | typeid() | 运行时类型信息（仅限 C++） | |
| | const_cast | 类型转换（仅限 C++）。不可重载。 | |
| | dynamic_cast | 类型转换（仅限 C++）。不可重载。 | |
| | reinterpret_cast | 类型转换（仅限 C++）。不可重载。 | |
| | static_cast | 类型转换（仅限 C++）。不可重载。 | |
| 3 | ++ | 前置递增 | 从右到左 |
| | -- | 前置递减 | |
| | + | 一元加（正号） | |
| | - | 一元减（负号） | |
| | ! | 逻辑非 | |
| | ~ | 按位非（补码） | |
| | (type) | 类型转换。 | |
| | * | 间接（解引用） | |
| | & | 取地址 | |
| | sizeof | 对象大小。不可重载 | |
| | new, new[] | 动态内存分配（仅限 C++） | |
| | delete, delete[] | 动态内存释放（仅限 C++） | |
| 4 | .* | 通过指向成员的指针名称选择对象的成员。不可重载。 | 从左到右 |
| | ->* | 指向成员的指针（仅限 C++）。 | |
| 5 | * | 乘法 | 从左到右 |
| | / | 除法 | |
| | % | 返回余数的模运算 | |
| 6 | + | 加法 | 从左到右 |
| | - | 减法 | |
| 7 | << | 按位左移 | 从左到右 |
| | >> | 按位右移 | |
| 8 | < | 小于 | 从左到右 |
| | <= | 小于或等于 | |
| | > | 大于 | |
| | >= | 大于或等于 | |
| 9 | == | 等于 | 从左到右 |
| | != | 不等于 | |
| 10 | & | 按位与 | 从左到右 |
| 11 | ^ | 按位异或（异或） | 从左到右 |
| 12 | `|` | 按位或（包含或） | 从左到右 |
| 13 | && | 逻辑与 | 从左到右 |
| 14 | `||` | 逻辑或 | 从左到右 |
| 15 | ?: | 三元条件运算。不可重载。 | 从右到左 |
| 16 | = | 直接赋值 | 从右到左 |
| | += | 按和赋值 | |
| | -= | 按差/减法赋值 | |
| | *= | 按积赋值 | |
| | /= | 按商赋值 | |
| | %= | 按余数赋值 | |
| | <<= | 按按位左移赋值 | |
| | >>= | 按按位右移赋值 | |
| | &= | 按按位与赋值 | |
| | ^= | 按按位异或赋值 | |
| | |= | 按按位或赋值 | |
| 17 | throw | 异常抛出运算符（仅限 C++） | 从右到左 |
| 18（最低） | , | 逗号 | 从左到右 |

表 B.4. C/C++ 运算符、其特性和重载能力。

## B.2.8 下载编程开发环境和教程

您可以从 GNU 主页下载 GNU GCC 的桌面版本：

http://www.gnu.org/

GNU GCC 页面：

http://www.gnu.org/software/gcc/gcc.html

本节相关的教程和参考资料可在以下网址找到：

- 1. Nano（Linux 命令行文本编辑器）初学者指南
  http://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/
- 2. 交互式 Vim 教程
  http://www.openvim.com/
- 3. Vim 教程
  https://linuxconfig.org/vim-tutorial
- 4. 终极 Vim 配置：vimrc
  https://github.com/amix/vimrc
- 5. 编译 C 和 C++ 程序
  http://pages.cs.wisc.edu/~beechung/ref/gcc-intro.html
- 6. gcc 和 gdb 教程
  http://cseweb.ucsd.edu/classes/fa09/cse141/tutorial_gcc_gdb.html
- 7. GDB 教程 – 带示例的演练
  https://www.cs.umd.edu/~srhuang/teaching/cmsc212/gdb-tutorial-handout.pdf
- 8. GDB 简介教程（视频）
  https://www.youtube.com/watch?v=sCIY-xRUyI

## B.3 开始使用 Visual Studio 编程环境

在本小节中，我们介绍支持开发 C/C++、C# 和 SOA 程序的 Visual Studio 环境。

您可以从 Microsoft DreamSpark (https://www.dreamspark.com) 下载免费的 Visual Studio Professional 副本。您必须是注册学生才能从此网站下载。您可以使用 Visual Studio 进行 C、C++ 和 C# 程序开发。

### B.3.1 在 Visual Studio 中创建 C/C++ 项目

Visual Studio 支持 C、C++ 和 C#。Visual Studio 中的 C# 和 SOA 编程在第 6 章中讨论。要启动 C 或 C++ 项目，可以按照以下步骤正确设置系统。

- 启动 Visual Studio。
- 选择 Visual Studio 菜单“文件”–“新建”–“项目...”：将弹出“新建项目”对话框。
- 在左侧窗口中选择“Visual C++ 项目”，然后在右侧窗口中选择“Win32 项目”。在两个窗口下方的文本框中输入项目名称。假设您的项目名称为“MyCprogram”。单击“确定”。
- 在“项目类型”下，选择“Win32”。
- 在“模板”下，选择“控制台应用程序”。
- 单击“下一步”。
- 将弹出一个新窗口。单击“应用程序类型”并选择“空项目”，如图 B.5 所示。
- 单击“完成”。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_440_0.png)

**图 B.5.** 创建新的 C/C++ 项目。

现在您已创建一个可用于运行 C/C++ 程序的空项目。将 C/C++ 程序添加到项目中有两种可能性：（1）您想在 Visual Studio 中输入程序。（2）您已将程序保存在 .c 文件或 .cpp 文件中。

### 选项 1：在 Visual Studio 中输入您的程序

步骤 1。在解决方案资源管理器中，右键单击文件夹“源文件”，选择“添加” → “新建项...”，如图 B.6 所示：

