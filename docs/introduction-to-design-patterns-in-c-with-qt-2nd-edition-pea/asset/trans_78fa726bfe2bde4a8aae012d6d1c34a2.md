

- 1. 清理内存泄漏。
- 2. 一个可运行的值。
- 3. 未初始化的指针！
- 4. 至少 k 不再未初始化。
- 5. 这里有麻烦了！

在不使用 valgrind 的情况下编译并运行经过轻微修复的测试，不会产生任何警告或错误，只会输出一个无意义的值：

```
src/debugging> g++ -g -Wall valgrind-test2.cpp
src/debugging> ./a.out
-1079391036
4
```

使用 valgrind 运行它产生的抱怨比之前少了：

```
src/debugging> valgrind ./a.out
For more details, rerun with: -v

Use of uninitialised value of size 4
 at 0x8048794: main (valgrind-test2.cpp:18)
-1096641724
4

ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 18 from 1)
malloc/free: in use at exit: 0 bytes in 0 blocks.
malloc/free: 1 allocs, 1 frees, 12 bytes allocated.
For counts of detected errors, rerun with: -v
All heap blocks were freed -- no leaks are possible.
src/debugging>
```

最后，在示例 C.8 中，我们消除了最后一个错误。

## 示例 C.8 src/debugging/valgrind-test3.cpp

```
#include <iostream>

int notSoBadPointer(int k) {
    int* ip = new int[3];
    ip[0] = k;
    delete[] ip;
    return k;
}

int main() {
    using namespace std;
    int num(4), k(4);
    int* iptr = new int[num] ;
    for (int i = 0; i < num; ++i)
        iptr[i] = i;
    cout << iptr[num-1] << endl;
    cout << notSoBadPointer(k) << endl;
    delete[] iptr;
}
```

- 1. 清理内存泄漏。
- 2. 一个可返回的值。
- 3. 至少 k 不再未初始化。
- 4. 指针不再未初始化。
- 5. 不再有麻烦了！

我们编译、运行，然后使用 valgrind 运行：

```
src/debugging> g++ -g -Wall valgrind-test3.cpp
src/debugging> ./a.out
3
4
src/debugging> valgrind ./a.out
3
4
ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 18 from 1)
malloc/free: in use at exit: 0 bytes in 0 blocks.
malloc/free: 2 allocs, 2 frees, 28 bytes allocated.
For counts of detected errors, rerun with: -v
All heap blocks were freed -- no leaks are possible.
src/debugging>
```

valgrind 在 MacOS X,* 并不容易获得，但 Mac 开发者工具包含一个名为 MallocDebug.app 的图形工具，可以替代 valgrind 的许多功能。

* 它可以从源代码安装，源代码可在 http://valgrind.org/downloads/repository.html 找到。

## C.5 开源开发工具、库和 IDE

以下是一些基于 Qt 构建的开源库，为您提供额外的可重用组件：

- Qwt¹⁰—面向技术应用的 Qt 小部件
- Qxt¹¹—Qt 扩展库

### 集成开发环境

使用普通文本编辑器进行面向对象开发并不实际。面向对象开发通常涉及处理许多类和许多文件（头文件 + 源文件）。在编辑窗口中编写代码只是开发过程的一小部分。一个好的程序员编辑器或集成开发环境（IDE）应支持以下许多功能：

- 以树状结构导航到任何文件中的对象/成员。
- 用于移动/重命名成员的重构辅助。
- 集成调试器。
- 链接到 API 文档的上下文相关帮助。
- 内置命令行 shell 窗口，因此您可以在不离开环境的情况下运行程序。
- 项目管理器，帮助管理相关文件的组和子组。
- 其他编程语言的编辑模式。
- 易于自定义键盘，能够使任何按键执行任何任务（尤其是光标移动，但也包括窗口移动）。
- 开放的插件架构，因此您可以轻松添加其他组件。
- 与版本控制设施集成是可取的。请查找 Subversion,¹² 或更先进的分布式 VCS 系统，例如 bzr、mercurial、git、monotone 或 darcs。
- 可学习且可脚本化的宏。
- 面向不同文件的语言感知导航（带有查找声明、查找定义和查找引用等快捷方式）。

¹⁰ http://qwt.sourceforge.net/
¹¹ http://doc.libxqt.org/index.html
¹² http://subversion.tigris.org/

## 一个开源 IDE

Nokia/Qt Software 已发布其免费开源的 QtCreator，现已包含在 Qt SDK 中。它是一个在 Qt 中使用 C++ 编写的 IDE。它完全支持 qmake/cmake 项目、上下文相关代码补全、代码导航、重构和集成调试。我们认为，它是在所有主要平台上使用 C++ 和 Qt 开发项目的理想 IDE——无论是初学者还是专家。

Mac OSX 用户在进行 C++/Qt 开发之前可能需要安装 Xcode。

对于所有平台，都有 Eclipse，一个基于 Java 的免费开源 IDE。Nokia 提供了一个 Eclipse 集成包，提供许多功能，使 Eclipse 成为一个合适的 Qt IDE。您需要先安装 C/C++ 开发工具 (CDT) 或用于 C++ 开发的插件。Qt 集成使您可以直接将 qmake .pro 文件导入 Eclipse 作为项目，并将 Designer 的可停靠项停靠在 Eclipse 主窗口中，因此您可以在不离开 Eclipse 的情况下使用 Designer 的所有功能。此外，还可以将 Qt API 文档集成到 Eclipse 的上下文相关帮助系统中。

## UML 建模工具

在本书中使用统一建模语言创建图表时，我们使用两个开源工具：Umbrello 和 Dia。每个工具都使用 XML 方言作为其本机文件格式。

如图 C.2 所示的 Umbrello 是 KDE UML 建模器 - 它可以直接导入 C++ 代码，使将导入的类拖放到图表中变得非常容易。

- http://qt.nokia.com/products/developer-tools
- http://www.eclipse.org
- http://qt.nokia.com/developer/eclipse-integration
- http://www.eclipse.org/cdt/
- http://uml.sourceforge.net/index.php
- http://www.gnome.org/projects/dia/

![](img/12fdd2321a174fc4308428425c32fe0d_720_0.png)

图 C.2 Umbrello 截图

Dia 是一个 Gnome 实用程序，是一个更通用的图表工具，具有一些 UML 功能。有许多插件和实用程序可让您导入代码，并将图表从 Dia 导出到其他语言和格式，或从其他语言和格式导入 Dia。

## Alan 的程序员 Debian 快速入门指南

本文总结了我为开发设置新 Debian 桌面所采取的步骤。对于初次使用 Debian Linux 桌面环境并希望利用 apt 系统的开发者来说，这很有用。

在尝试了多种不同的 Linux 发行版后，我目前使用 Debian Testing KDE 安装程序，我认为这非常适合我的目的：C++ / Java / Python / Qt / KDE 开发。

![](img/12fdd2321a174fc4308428425c32fe0d_721_0.png)

### 问题：为什么选择 Debian？

- 1. 可用软件包数量惊人地多——其中许多在其他发行版中很难找到。这意味着您可以获取几乎每个库的已编译二进制软件包，而不是从源代码自行构建。

- 2. Debian testing 似乎包含相当最新的 Qt 和 KDE 软件包。

1 KDE 是一个完全使用 Qt 编写的桌面环境和实用程序集合，与基于 Gtk 的 Gnome 形成对比。

- 3. 许多 KDE/Qt 开发者在 Debian 或 Kubuntu 上进行工作。

- 4. Debian 和 Ubuntu 发行版提供了一种名为 apt 的强大包管理系统，使用非常简单，出问题时也易于修复。

![](img/12fdd2321a174fc4308428425c32fe0d_722_0.png)

### 问题：为什么选择 KDE？

KDE 是本书两位作者最喜欢的桌面环境。我们两人都使用并偏好 KDE 自带的许多桌面实用程序，而不是其他桌面环境（例如 Gnome）自带的可比应用程序。除了是一个设计良好、用户友好的环境外，它还具有使用 C++ 和 Qt 编写的优势。

## 推荐的基于 Debian 的 Linux 发行版

以下发行版有几个重要的共同点：它们是 *可引导的*，这意味着您可以从 CD 或 USB 闪存盘镜像启动计算机并运行 Linux，而无需在硬盘上安装任何东西。但您也可以从同一张 CD 或 USB 闪存盘将完整的基于 Debian 的 Linux 安装到硬盘上。所有这些推荐的发行版都是免费的，可以从各种网站轻松下载。

- 1. Debian² 多年来一直是主要的“基础”发行版之一。最初，Debian 的卓越性得到了认可，但人们认为它对初学者来说安装太困难了。多年来，几个本质上是 Debian 外壳、带有简化且用户友好的设置脚本的其他发行版出现过又消失了。硬件检测和识别一直是设置系统时的主要困难领域之一。Debian 的优势之一（您可以自定义安装，使其完全针对您的硬件量身定制）也是其主要缺点（您必须知道如何为硬件查找驱动程序才能设置系统）。Debian 的最新版本具有更友好的设置脚本。您可以下载“netinst” ISO 镜像，将其刻录到 CD 或 USB 闪存盘，从中启动，并安装到硬盘上，使用

² http://www.debian.org

