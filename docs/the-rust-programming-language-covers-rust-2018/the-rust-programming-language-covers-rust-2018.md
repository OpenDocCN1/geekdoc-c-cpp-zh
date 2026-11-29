# Rust 程序设计语言（涵盖 Rust 2018）





## 作者简介

**Steve Klabnik** 领导 Rust 文档团队，并且是 Rust 的核心开发人员之一。他经常受邀演讲，是生产力极高的开源贡献者，曾参与 Ruby 和 Ruby on Rails 等项目。

**Carol Nichols** 是 Rust 核心团队的一员，也是 Integer 32, LLC 的联合创始人，该公司是全球首家专注于 Rust 的软件咨询公司。Nichols 负责组织 Rust Belt Rust 会议。

## 前言

一开始并不总是那么清楚，但 Rust 编程语言从根本上说是关于*赋能*的：无论你目前正在编写何种代码，Rust 都能让你走得更远，让你比以往更有信心地在更广泛的领域中进行编程。

以处理内存管理、数据表示和并发等底层细节的“系统级”工作为例。传统上，这个编程领域被视为深奥难解，只有少数投入必要数年学习以避开其臭名昭著的陷阱的人才能触及。即使是实践它的人也会谨慎行事，以免他们的代码容易受到攻击、崩溃或损坏。

Rust 通过消除旧的陷阱并提供一套友好、精良的工具来打破这些障碍，帮助你在前进的道路上。需要“深入”到底层控制的程序员可以使用 Rust 做到这一点，而无需承担通常的崩溃或安全漏洞风险，也无需学习一个反复无常的工具链的细微之处。更好的是，这门语言的设计旨在自然地引导你走向可靠的代码，在速度和内存使用方面高效。

已经在处理底层代码的程序员可以使用 Rust 提升自己的抱负。例如，在 Rust 中引入并行是一个相对低风险的操作：编译器会为你捕获经典的错误。而且你可以更有信心地在代码中进行更激进的优化，因为你不会意外引入崩溃或漏洞。

但 Rust 并不局限于底层系统编程。它的表达能力和人体工学性足以让 CLI 应用、Web 服务器以及许多其他类型的代码写起来相当愉快——你会在本书后面找到两者的简单示例。使用 Rust 可以让你构建从一个领域迁移到另一个领域的技能；你可以通过编写 Web 应用来学习 Rust，然后将同样的技能应用于你的树莓派。

本书充分拥抱 Rust 赋能用户的潜力。这是一本友好且易于上手的文本，旨在帮助你提升的不仅是 Rust 知识，还有你作为程序员的总体视野和信心。所以，投入其中，准备好学习——欢迎来到 Rust 社区！

Nicholas Matsakis 和 Aaron Turon

## 前言

本版本文本假设你使用的是 Rust 1.31.0 或更高版本，并在所有项目的 *Cargo.toml* 中设置 edition="2018"，以使用 Rust 2018 版惯用法。参见第 1 页的“安装”以安装或更新 Rust，并参见新的附录 E 了解版本相关信息。

Rust 语言的 2018 版包含许多改进，使 Rust 更符合人体工学、更易学习。本书这一版本包含许多变更以反映这些改进：

- 第 7 章“使用包、crate 和模块管理不断增长的项目”已被大幅重写。2018 版中的模块系统以及路径的工作方式变得更加一致。
- 第 10 章新增了名为“将 trait 作为参数”和“返回实现 trait 的类型”的章节，解释了新的 `impl Trait` 语法。
- 第 11 章新增了名为“在测试中使用 `Result<T, E>`”的章节，展示了如何编写使用 `?` 运算符的测试。
- 第 19 章中的“高级生命周期”一节已被移除，因为编译器的改进使该节中的构造变得更加罕见。
- 之前的附录 D“宏”已扩充以包含过程宏，并被移至第 19 章的“宏”一节。
- 附录 A“关键字”还解释了新的原始标识符特性，它使 2015 版和 2018 版编写的代码能够互操作。
- 附录 D 现在标题为“实用的开发工具”，涵盖最近发布的帮助你编写 Rust 代码的工具。
- 我们修正了全书中的许多小错误和不精确的措辞。感谢报告这些问题的读者！

请注意，本书第一版中任何能够编译的代码，即使你更新了所使用的 Rust 编译器版本，只要项目的 `Cargo.toml` 中没有 edition="2018"，仍将继续编译。这就是 Rust 的向后兼容性保证在起作用！

## 致谢

我们要感谢每一位参与 Rust 语言工作的人，创造了这门了不起的语言，值得为它写一本书。我们感谢 Rust 社区中的每一个人，他们热情友好，营造了一个值得更多人加入的环境。

我们尤其感谢每一位在线阅读本书早期版本并提供反馈、错误报告和拉取请求的人。特别感谢 Eduard-Mihai Burtescu 和 Alex Crichton 提供技术审阅，感谢 Karen Rustad Tölva 提供封面艺术。感谢 No Starch 的团队，包括 Bill Pollock、Liz Chadwick 和 Janelle Ludowise，改进了本书并使其得以付印。

Steve 要感谢 Carol 是一位了不起的合著者。没有她，这本书的质量会差很多，也会花费更多时间。还要感谢 Ashley Williams，她在开始、中间和最后都提供了难以置信的支持 <3。

Carol 要感谢 Steve 引起了她对 Rust 的兴趣，并给她参与本书的机会。她感谢家人始终的爱与支持，尤其是她的丈夫 Jake Goulding 和女儿 Vivian。

## 简介

![](img/bbd319a26287a2bfc6b979b7d4f184a4_26_0.png)

欢迎来到*Rust 程序设计语言*，一本关于 Rust 的入门书。Rust 编程语言帮助你编写更快、更可靠的软件。高级别的人体工学与低级别的控制在编程语言设计中常常相互冲突；Rust 挑战了这种冲突。通过平衡强大的技术能力和出色的开发者体验，Rust 让你可以选择控制底层细节（如内存使用），而无需承担传统上与这种控制相关的所有麻烦。

### Rust 适合谁

出于各种原因，Rust 对许多人来说是理想的选择。让我们看看几个最重要的群体。

### 开发团队

Rust 被证明是大型开发团队协作的高效工具，这些团队成员的系统编程知识水平参差不齐。底层代码容易出现各种微妙的错误，在大多数其他语言中，这些错误只能通过大量测试和经验丰富的开发者的仔细代码审查才能发现。在 Rust 中，编译器扮演守门人的角色，拒绝编译包含这些难以捉摸的错误（包括并发错误）的代码。通过与编译器并肩工作，团队可以把时间花在关注程序的逻辑上，而不是追查错误。

Rust 还将当代开发者工具带入了系统编程世界：

- Cargo，内置的依赖管理器和构建工具，使添加、编译和管理依赖变得轻松，并在整个 Rust 生态系统中保持一致。
- Rustfmt 确保开发者之间编码风格一致。
- Rust 语言服务器为集成开发环境（IDE）集成提供支持，实现代码补全和行内错误消息。

通过使用这些以及 Rust 生态系统中的其他工具，开发者在编写系统级代码时也能保持高效。

### 学生

Rust 适合学生以及对学习系统概念感兴趣的人。使用 Rust，许多人学习了诸如操作系统开发之类的主题。社区非常热情，乐于回答学生的问题。通过本书这样的努力，Rust 团队希望让系统概念对更多人（尤其是编程新手）来说更易接触。

### 公司

数百家公司，无论大小，都在生产环境中使用 Rust 完成各种任务。这些任务包括命令行工具、Web 服务、DevOps 工具、嵌入式设备、音视频分析与转码、加密货币、生物信息学、搜索引擎、物联网应用、机器学习，甚至 Firefox Web 浏览器的主要部分。

### 开源开发者

Rust 面向那些想要构建 Rust 编程语言、社区、开发者工具和库的人。我们很乐意你为 Rust 语言做出贡献。




## 重视速度与稳定性的人群

Rust 适合那些渴望语言具备速度和稳定性的人。这里所说的速度，既指你能用 Rust 创建的程序的运行速度，也指 Rust 让你编写这些程序的速度。Rust 编译器通过功能添加和重构检查来确保持久稳定的状态。这与没有这些检查的语言中那些脆弱的遗留代码形成对比，开发者往往不敢轻易修改这类代码。Rust 努力追求零成本抽象，即更高级的特性编译后能生成与手写代码同样高效的底层代码，从而致力于让安全的代码也具备快速执行的能力。

Rust 语言希望支持更多其他用户；这里提到的只是其中最主要的利益相关者之一。总体而言，Rust 最大的雄心是提供安全性和生产力、速度和人机工程学，从而消除程序员们几十年来不得不接受的妥协。尝试一下 Rust，看看它的设计是否适合你。

## 本书适合谁阅读

本书假定你曾在其他编程语言中编写过代码，但不预设你使用的是哪种语言。我们努力使内容对来自各种编程背景的人都具有广泛的可读性。我们不会花费大量时间讨论什么是编程或如何思考编程。如果你完全是编程新手，阅读一本专门介绍编程入门的书籍会更适合你。

## 如何使用本书

一般而言，本书假定你按顺序从前往后阅读。后面的章节基于前面章节中的概念，而前面的章节可能不会深入探讨某个主题的细节；我们通常会在后面的章节中重新回顾该主题。

你将在本书中发现两种类型的章节：概念章节和项目章节。在概念章节中，你将了解 Rust 的某一方面。在项目章节中，我们将一起构建小型程序，应用你迄今为止所学的知识。第 2、12 和 20 章是项目章节；其余为概念章节。

第 1 章解释了如何安装 Rust，如何编写“Hello, world!”（你好，世界！）程序，以及如何使用 Cargo，即 Rust 的包管理器和构建工具。第 2 章是 Rust 语言的实际操作入门。在这里，我们高层级地介绍概念，后续章节将提供更多细节。如果你想立即动手实践，第 2 章就是合适的地方。起初，你甚至可能想跳过第 3 章——该章介绍了与其他编程语言类似的功能——直接前往第 4 章学习 Rust 的所有权系统。然而，如果你是一个特别严谨的学习者，更喜欢在继续学习下一部分之前掌握每一个细节，你可能希望跳过第 2 章直接阅读第 3 章，并在想要动手应用所学细节时再回到第 2 章进行项目练习。

第 5 章讨论结构体（structs）和方法，第 6 章涵盖枚举（enums）、match 表达式以及 `if let` 控制流结构。你将使用结构体和枚举在 Rust 中创建自定义类型。

在第 7 章中，你将了解 Rust 的模块系统以及用于组织代码及其公共应用程序接口（API）的隐私规则。第 8 章讨论标准库提供的一些常见集合数据结构，如向量、字符串和哈希映射。第 9 章探讨 Rust 的错误处理哲学和技术。

第 10 章深入探讨泛型（generics）、特性（traits）和生命周期（lifetimes），这些让你有能力定义适用于多种类型的代码。第 11 章全部关于测试，即便有了 Rust 的安全性保证，测试对于确保程序逻辑正确性仍然是必要的。在第 12 章中，我们将构建自己实现的 `grep` 命令行工具功能子集，该工具用于在文件中搜索文本。为此，我们将使用前几章讨论过的许多概念。

第 13 章探讨闭包（closures）和迭代器（iterators）：这些是来自函数式编程语言的特性。在第 14 章中，我们将更深入地研究 Cargo，并讨论与其他人共享库的最佳实践。第 15 章讨论标准库提供的智能指针（smart pointers）以及使这些功能成为可能的特性。

在第 16 章中，我们将遍历不同的并发编程模型，并讨论 Rust 如何帮助无畏地进行多线程编程。第 17 章考察 Rust 惯用用法与你可能熟悉的面向对象编程原则之间的对比。

第 18 章是关于模式和模式匹配的参考内容，这些是在 Rust 程序中表达想法的强大方式。第 19 章包含各种高级主题的大杂烩，包括不安全的 Rust（unsafe Rust）、宏（macros），以及更多关于特性、类型、函数和闭包的内容。

在第 20 章中，我们将完成一个项目，在其中实现一个低级多线程 Web 服务器！

最后，一些附录以类似参考手册的形式提供了关于该语言的有用信息。附录 A 涵盖 Rust 的关键字，附录 B 涵盖 Rust 的运算符和符号，附录 C 涵盖标准库提供的可派生特性，附录 D 涵盖一些有用的开发工具，附录 E 解释 Rust 版本（editions）。

阅读这本书没有错误的方式：如果你想跳着读，就尽管去试吧！如果在阅读过程中遇到困惑，你可能需要跳回前面的章节。但请采用任何对你有效的方法。

学习 Rust 过程的一个重要部分是学习如何阅读编译器显示的错误信息：这些将引导你走向可工作的代码。因此，我们将提供许多无法编译的示例，并附上编译器在每种情况下会显示的错误信息。要知道，如果你输入并运行一个随机示例，它可能无法编译！务必阅读周围文本，查看你试图运行的示例是否本来就应该报错。在大多数情况下，我们会引导你到任何无法编译代码的正确版本。

## 资源以及如何为本书做贡献

本书是开源的。如果你发现错误，请不要犹豫在 GitHub 上提交 issue 或发送拉取请求：[https://github.com/rust-lang/book/](https://github.com/rust-lang/book/)。有关更多细节，请参阅位于 [https://github.com/rust-lang/book/blob/master/CONTRIBUTING.md](https://github.com/rust-lang/book/blob/master/CONTRIBUTING.md) 的 [CONTRIBUTING.md](https://github.com/rust-lang/book/blob/master/CONTRIBUTING.md)。

本书示例的源代码、勘误及其他信息可在 [https://www.nostarch.com/Rust2018/](https://www.nostarch.com/Rust2018/) 获取。

## 开始

![](img/bbd319a26287a2bfc6b979b7d4f184a4_32_0.png)

让我们开始你的 Rust 之旅！有很多东西要学习，但每段旅程总有起点。在本章中，我们将讨论：

- 在 Linux、macOS 和 Windows 上安装 Rust
- 编写一个打印 Hello, world! 的程序
- 使用 Cargo，即 Rust 的包管理系统和构建系统

### 安装

第一步是安装 Rust。我们将通过 rustup 下载 Rust，这是一个用于管理 Rust 版本及相关工具的命令行工具。下载时需要互联网连接。

> **注意** 如果你出于某种原因不想使用 rustup，请参阅位于 https://www.rust-lang.org/tools/install/ 的 Rust 安装页面以了解其他选项。

以下步骤安装最新稳定版本的 Rust 编译器。Rust 的稳定性保证确保书中所有可编译的示例在更新的 Rust 版本中将继续编译。不同版本之间的输出可能略有不同，因为 Rust 经常改进错误信息和警告。换句话说，使用这些步骤安装的任何更新的稳定版 Rust 都应该能按预期处理本书的内容。

> **命令行标记**
>
> 在本章及全书中，我们将展示一些在终端中使用的命令。你应该在终端中输入的行都以 `$` 开头。你不需要输入 `$` 字符；它表示每条命令的开始。不以 `$` 开头的行通常显示上一条命令的输出。此外，PowerShell 特定的示例将使用 `>` 而不是 `$`。

#### 在 Linux 或 macOS 上安装 `rustup`

如果你使用的是 Linux 或 macOS，打开终端并输入以下命令：

```bash
$ curl https://sh.rustup.rs -sSf | sh
```

该命令下载一个脚本并开始安装 `rustup` 工具，该工具会安装最新稳定版本的 Rust。系统可能会提示你输入密码。如果安装成功，将出现以下行：

```
Rust is installed now. Great!
```

如果你愿意，可以自由下载脚本并在运行前检查它。

安装脚本会自动在你下次登录后将 Rust 添加到你的系统 `PATH` 中。如果你想立即开始使用 Rust 而不是重启终端，请在你的 shell 中运行以下命令，手动将 Rust 添加到你的系统 `PATH`：

```bash
$ source $HOME/.cargo/env
```

或者，你可以将以下行添加到你的 `~/.bash_profile`：

```bash
$ export PATH="$HOME/.cargo/bin:$PATH"
```

此外，你需要某种链接器（linker）。很可能已经安装了一个，但当你尝试编译 Rust 程序并出现表明链接器无法执行的错误时，这意味着系统上没有安装链接器



你的系统，并且你可能需要手动安装一个。C 编译器通常附带正确的链接器。请查阅你的平台文档，了解如何安装 C 编译器。此外，一些常见的 Rust 软件包依赖于 C 代码，因此也需要一个 C 编译器。因此，现在安装一个可能很有价值。

### 在 Windows 上安装 rustup

在 Windows 上，请访问 https://www.rust-lang.org/tools/install/ 并按照说明安装 Rust。在安装过程中的某个阶段，你会收到一条消息，解释你还需要 Visual Studio 2013 或更高版本的 C++ 构建工具。获取这些构建工具的最简单方法是安装 Build Tools for Visual Studio 2019，地址为 https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2019。这些工具位于“其他工具和框架”部分。

本书的其余部分使用的命令在 cmd.exe 和 PowerShell 中都能正常工作。如果存在特定差异，我们会解释该使用哪一个。

### 更新和卸载

通过 rustup 安装 Rust 后，更新到最新版本非常容易。在你的 shell 中，运行以下更新脚本：

```
$ rustup update
```

要卸载 Rust 和 rustup，请从你的 shell 中运行以下卸载脚本：

```
$ rustup self uninstall
```

### 故障排除

要检查你是否正确安装了 Rust，请打开一个 shell 并输入以下行：

```
$ rustc --version
```

你应该看到最新发布稳定版的版本号、提交哈希值和提交日期，格式如下：

```
rustc x.y.z (abcabcabc yyyy-mm-dd)
```

如果你看到这些信息，说明你已成功安装 Rust！如果你没有看到这些信息且你在 Windows 上，请检查 Rust 是否在 %PATH% 系统变量中。如果一切都正确但 Rust 仍然无法工作，你可以到很多地方寻求帮助。最简单的方式是在官方 Rust Discord 的 #beginners 频道中交流，地址为 https://discord.gg/rust-lang。在那里，你可以与其他 Rustaceans（我们给自己起的一个俏皮昵称）聊天，他们可以帮助你。其他很棒的资源包括位于 `https://users.rust-lang.org/` 的用户论坛和位于 `http://stackoverflow.com/questions/tagged/rust/` 的 Stack Overflow。

### 本地文档

安装程序还包含一份本地文档副本，因此你可以离线阅读。运行 `rustup doc` 可在浏览器中打开本地文档。

每当标准库提供某种类型或函数，而你不清楚它的作用或如何使用它时，请使用应用程序接口 (API) 文档来查明！

## Hello, World!

既然你已安装 Rust，让我们编写你的第一个 Rust 程序。在学习新语言时，编写一个将文本 `Hello, world!` 打印到屏幕上的小程序是传统惯例，所以我们在这里也将这么做！

> 本书假设你熟悉命令行。Rust 对你的编辑器、工具或代码存放位置没有具体要求，因此如果你更喜欢使用集成开发环境 (IDE) 而不是命令行，请随意使用你最喜欢的 IDE。许多 IDE 现在都提供一定程度的 Rust 支持；请查阅 IDE 文档以获取详细信息。最近，Rust 团队一直在致力于提供卓越的 IDE 支持，在这方面取得了快速进展！

### 创建项目目录

你将首先创建一个目录来存储你的 Rust 代码。Rust 并不关心你的代码存放在哪里，但为了本书中的练习和项目，我们建议在你的主目录中创建一个 `projects` 目录，并将所有项目都放在那里。

打开一个终端并输入以下命令，以创建一个 `projects` 目录，并在 `projects` 目录内创建 Hello, World! 项目目录。

对于 Linux、macOS 和 Windows 上的 PowerShell，输入以下命令：

```
$ mkdir ~/projects
$ cd ~/projects
$ mkdir hello_world
$ cd hello_world
```

对于 Windows CMD，输入以下命令：

```
> mkdir "%USERPROFILE%\projects"
> cd /d "%USERPROFILE%\projects"
> mkdir hello_world
> cd hello_world
```

### 编写和运行 Rust 程序

接下来，创建一个新源文件并将其命名为 *main.rs*。Rust 文件始终以 *.rs* 扩展名结尾。如果文件名中有多个单词，请使用下划线分隔它们。例如，使用 *hello_world.rs* 而不是 *helloworld.rs*。

现在打开你刚刚创建的 *main.rs* 文件，并输入列表 1-1 中的代码。

`main.rs`

```
fn main() {
    println!("Hello, world!");
}
```

*列表 1-1：一个打印 Hello, world! 的程序*

保存文件并返回你的终端窗口。在 Linux 或 macOS 上，输入以下命令来编译并运行该文件：

```
$ rustc main.rs
$ ./main
Hello, world!
```

在 Windows 上，输入命令 `.\main.exe` 而不是 `./main`：

```
> rustc main.rs
> .\main.exe
Hello, world!
```

无论你的操作系统是什么，字符串 `Hello, world!` 都应该打印到终端。如果你没有看到此输出，请参阅第 3 页的“故障排除”部分，了解获取帮助的方法。

如果 `Hello, world!` 已打印，恭喜！你已正式编写了一个 Rust 程序。这使你成为一名 Rust 程序员——欢迎！

### Rust 程序的结构

让我们详细回顾一下在 `Hello, world!` 程序中刚才发生的情况。以下是谜题的第一部分：

```
fn main() {
}
```

这些行在 Rust 中定义了一个函数。`main` 函数很特殊：它是每个可执行 Rust 程序中始终首先运行的代码。第一行声明了一个名为 `main` 的函数，该函数没有参数且不返回任何内容。如果有参数，它们将放在括号 `()` 内。

还要注意，函数体用大括号 `{}` 包裹。Rust 要求在所有函数体周围使用这些括号。良好的风格是将开大括号放在与函数声明相同的行上，并在中间加一个空格。

在撰写本书时，一个名为 `rustfmt` 的自动格式化工具正在开发中。如果你希望在 Rust 项目中坚持一种标准风格，`rustfmt` 会以特定风格格式化你的代码。Rust 团队计划最终将此工具包含在标准 Rust 发行版中，就像 `rustc` 一样。因此，取决于你阅读本书的时间，它可能已经安装在你的电脑上了！请查阅在线文档以获取更多详细信息。

`main` 函数内部包含以下代码：

```
println!("Hello, world!");
```

这一行完成了这个小程序的所有工作：它将文本打印到屏幕上。这里有四个需要注意的重要细节。首先，Rust 风格是使用四个空格缩进，而不是制表符。

其次，`println!` 调用了一个 Rust 宏。如果它调用的是一个函数，输入方式将是 `println`（不带 `!`）。我们将在第 19 章中更详细地讨论 Rust 宏。目前，你只需要知道使用 `!` 意味着你正在调用一个宏，而不是普通函数。

第三，你看到了 `"Hello, world!"` 字符串。我们将此字符串作为参数传递给 `println!`，然后该字符串会被打印到屏幕上。

第四，我们在行末以分号 (`;`) 结束，这表示该表达式已经结束，下一个表达式准备开始。大多数 Rust 代码行都以分号结尾。

### 编译和运行是分开的步骤

你刚刚运行了一个新创建的程序，所以让我们检查一下该过程中的每个步骤。

在运行 Rust 程序之前，你必须使用 Rust 编译器对其进行编译，方法是输入 `rustc` 命令并传入你的源文件名，如下所示：

```
$ rustc main.rs
```

如果你有 C 或 C++ 背景，你会注意到这与 `gcc` 或 `clang` 类似。编译成功后，Rust 会输出一个二进制可执行文件。

在 Linux、macOS 和 Windows 上的 PowerShell 中，你可以在 shell 中输入 `ls` 命令来查看可执行文件。在 Linux 和 macOS 上，你将看到两个文件。在 Windows 上使用 PowerShell 时，你会看到与使用 CMD 时相同的三个文件。

```
$ ls
main main.rs
```

在 Windows 上使用 CMD 时，你会输入以下内容：

```
> dir /B %= the /B option says to only show the file names =%
main.exe
main.pdb
main.rs
```


这显示了带有 `.rs` 扩展名的源代码文件、可执行文件（在 Windows 上是 `main.exe`，但在所有其他平台上都是 `main`），以及在使用 Windows 时，一个带有 `.pdb` 扩展名、包含调试信息的文件。从这里开始，你可以这样运行 `main` 或 `main.exe` 文件：

```console
$ ./main # or .\main.exe on Windows
```

如果 `main.rs` 是你的 `Hello, world!` 程序，那么这一行会将 `Hello, world!` 打印到你的终端。

如果你更熟悉动态语言，例如 Ruby、Python 或 JavaScript，你可能不习惯将编译和运行程序作为分开的步骤。Rust 是一种*提前编译*的语言，这意味着你可以编译一个程序，并把可执行文件交给别人，即使他们没有安装 Rust 也能运行它。如果你给别人一个 `.rb`、`.py` 或 `.js` 文件，他们需要分别安装 Ruby、Python 或 JavaScript 实现。但在那些语言中，你只需要一条命令就能编译并运行你的程序。语言设计中的一切都是权衡。

对于简单的程序，仅使用 `rustc` 编译就足够了，但随着项目增长，你会希望管理所有选项，并让代码易于分享。接下来，我们将向你介绍 Cargo 工具，它将帮助你编写实际的 Rust 程序。

## 你好，Cargo！

Cargo 是 Rust 的构建系统和包管理器。大多数 Rust 开发者使用这个工具来管理他们的 Rust 项目，因为 Cargo 会为你处理许多任务，例如构建你的代码、下载你的代码所依赖的库，以及构建这些库。（我们把你代码所需的库称为*依赖项*。）

最简单的 Rust 程序，就像我们目前编写的那个，没有任何依赖项。因此，如果我们用 Cargo 构建 `Hello, world!` 项目，它只会用到 Cargo 中负责构建代码的部分。随着你编写更复杂的 Rust 程序，你会添加依赖项，而如果你使用 Cargo 启动项目，添加依赖项会容易得多。

由于绝大多数 Rust 项目都使用 Cargo，本书其余部分假设你也使用 Cargo。如果你使用了第 1 页“安装”一节中讨论的官方安装程序，那么 Cargo 会随 Rust 一起安装。如果你通过其他方式安装了 Rust，可以通过在终端中输入以下内容来检查是否安装了 Cargo：

```console
$ cargo --version
```

如果你看到版本号，说明你已经安装了！如果你看到错误，例如 `command not found`，请查看你所使用的安装方式的文档，以确定如何单独安装 Cargo。

## 使用 Cargo 创建项目

让我们使用 Cargo 创建一个新项目，并看看它与我们最初的 Hello, world! 项目有何不同。返回你的 *projects* 目录（或你决定存储代码的任何位置）。然后，在任何操作系统上，运行以下命令：

```console
$ cargo new hello_cargo
$ cd hello_cargo
```

第一条命令创建了一个名为 *hello_cargo* 的新目录。我们将项目命名为 *hello_cargo*，而 Cargo 会在同名的目录中创建它的文件。

进入 *hello_cargo* 目录并列出文件。你会看到 Cargo 为我们生成了两个文件和一个目录：一个 *Cargo.toml* 文件，以及一个 *src* 目录，其中包含一个 *main.rs* 文件。它还初始化了一个新的 Git 仓库，并附带一个 *.gitignore* 文件。

> **注意：** Git 是一个常见的版本控制系统。你可以使用 `--vcs` 标志更改 `cargo new`，使其使用不同的版本控制系统或不使用版本控制系统。运行 `cargo new --help` 查看可用选项。

在文本编辑器中打开 *Cargo.toml*。它应该类似于清单 1-2 中的代码。

`Cargo.toml`

```toml
[package]
name = "hello_cargo"
version = "0.1.0"
authors = ["Your Name <you@example.com>"]
edition = "2018"

[dependencies]
```

*清单 1-2：由 cargo new 生成的 Cargo.toml 内容*

这个文件采用 *TOML*（*Tom 的显而易见、极简语言*）格式，这是 Cargo 的配置格式。

第一行 `[package]` 是一个节标题，表示接下来的语句正在配置一个包。随着我们向这个文件添加更多信息，我们还会添加其他节。

接下来的四行设置了 Cargo 编译你的程序所需的配置信息：名称、版本、编写者以及要使用的 Rust edition。Cargo 会从你的环境中获取你的姓名和电子邮件信息，因此如果这些信息不正确，请现在修正信息，然后保存文件。我们将在附录 E 中讨论 edition 键。

最后一行 `[dependencies]` 是一个节的开始，你可以在其中列出项目的任何依赖项。在 Rust 中，代码包被称为 *crates*。这个项目不需要任何其他 crate，但第 2 章中的第一个项目会需要，所以那时我们会使用这个 dependencies 节。

现在打开 `src/main.rs` 看看：

![](img/bbd319a26287a2bfc6b979b7d4f184a4_40_0.png)

```rust
fn main() {
    println!("Hello, world!");
}
```

Cargo 已经为你生成了一个 Hello, world! 程序，就像我们在清单 1-1 中编写的那个一样！到目前为止，我们之前的项目与 Cargo 生成的项目之间的区别在于，Cargo 将代码放在了 `src` 目录中，并且我们在顶级目录中有一个 `Cargo.toml` 配置文件。

Cargo 期望你的源文件位于 `src` 目录中。顶级项目目录只用于 README 文件、许可证信息、配置文件，以及任何与你的代码无关的内容。使用 Cargo 可以帮助你组织项目。每样东西都有其位置，每样东西也都在其位置上。

如果你启动了一个不使用 Cargo 的项目，就像我们对 Hello, world! 项目所做的那样，你可以将其转换为使用 Cargo 的项目。将项目代码移动到 `src` 目录中，并创建一个合适的 `Cargo.toml` 文件。

## 构建和运行 Cargo 项目

现在让我们看看使用 Cargo 构建和运行 Hello, world! 程序时有什么不同！在你的 `hello_cargo` 目录中，通过输入以下命令来构建你的项目：

```console
$ cargo build
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
 Finished dev [unoptimized + debuginfo] target(s) in 2.85 secs
```

这个命令会在 `target/debug/hello_cargo`（或在 Windows 上的 `target\debug\hello_cargo.exe`）中创建一个可执行文件，而不是在当前目录中。你可以使用以下命令运行该可执行文件：

```console
$ ./target/debug/hello_cargo # or .\target\debug\hello_cargo.exe on Windows
Hello, world!
```

如果一切顺利，Hello, world! 应该会打印到终端。第一次运行 `cargo build` 还会导致 Cargo 在顶级目录中创建一个新文件：`Cargo.lock`。这个文件会跟踪你项目中依赖项的确切版本。这个项目没有依赖项，所以文件内容有点稀疏。你不需要手动更改这个文件；Cargo 会为你管理其内容。

我们刚刚使用 cargo build 构建了一个项目，并使用 `./target/debug/hello_cargo` 运行了它，但我们也可以使用 cargo run 用一条命令编译代码，然后运行生成的可执行文件：

```console
$ cargo run
 Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
 Running `target/debug/hello_cargo`
Hello, world!
```

注意，这次我们没有看到表明 Cargo 正在编译 *hello_cargo* 的输出。Cargo 判断出文件没有变化，所以它只是运行了二进制文件。如果你修改了源代码，Cargo 会在运行之前重新构建项目，并且你会看到以下输出：

```console
$ cargo run
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.33 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

Cargo 还提供了一个名为 `cargo check` 的命令。这个命令会快速检查你的代码，确保它可以编译，但不会生成可执行文件：

```console
$ cargo check
    Checking hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.32 secs
```

为什么你可能不想要可执行文件？通常，`cargo check` 比 `cargo build` 快得多，因为它跳过了生成可执行文件的步骤。如果你在编写代码时不断检查工作，使用 `cargo check` 会加快这个过程！因此，许多 Rust 开发者会在编写程序时定期运行 `cargo check`，以确保它能够编译。然后，当他们准备好使用可执行文件时，再运行 `cargo build`。

让我们回顾一下到目前为止我们学到的关于 Cargo 的内容：

- 我们可以使用 `cargo build` 或 `cargo check` 构建项目。
- 我们可以使用 `cargo run` 一步构建并运行项目。
- Cargo 不会将构建结果保存在与代码相同的目录中，而是将其存储在 *target/debug* 目录中。

使用 Cargo 的另一个优点是，无论你在哪种操作系统上工作，命令都是相同的。因此，从现在开始，我们将不再分别提供 Linux 和 macOS 与 Windows 的具体说明。

### 构建发布版本

当你的项目最终准备好发布时，你可以使用 `cargo build --release` 进行带优化的编译。这个命令会在 *target/release* 中创建可执行文件，而不是在 *target/debug* 中。优化会使你的 Rust 代码运行得更快，但开启优化会延长程序编译所需的时间。这就是为什么有两种不同的配置：一种用于开发，此时你希望快速且频繁地重新构建；另一种用于构建最终提供给用户的程序，该程序不会反复重新构建，并且会尽可能快地运行。如果你要对代码的运行时间进行基准测试，请务必运行 `cargo build --release`，并使用 *target/release* 中的可执行文件进行基准测试。



## Cargo 作为约定

对于简单的项目，Cargo 相比直接使用 rustc 并不能提供太多价值，但随着程序变得更加复杂，它会证明自己的价值。对于由多个 crate 组成的复杂项目，让 Cargo 来协调构建要容易得多。

尽管 hello_cargo 项目很简单，但它现在使用了你在今后 Rust 生涯中会大量使用的实际工具。事实上，要处理任何现有项目，你可以使用以下命令通过 Git 检出代码、切换到该项目目录并构建：

```console
$ git clone someurl.com/someproject
$ cd someproject
$ cargo build
```

有关 Cargo 的更多信息，请查看其文档：https://doc.rust-lang.org/cargo/。

## 摘要

你的 Rust 之旅已经有了很好的开端！在本章中，你已学会如何：

- 使用 rustup 安装最新稳定版 Rust
- 更新到更新的 Rust 版本
- 打开本地安装的文档
- 直接使用 rustc 编写并运行“Hello, world!”程序
- 使用 Cargo 的约定创建并运行新项目

现在正是构建一个更实质性的程序、熟悉阅读和编写 Rust 代码的好时机。因此，在第 2 章中，我们将构建一个猜数字游戏程序。如果你更想先学习常见编程概念在 Rust 中如何工作，请参阅第 3 章，然后再回到第 2 章。

# 2 编写猜数字游戏

![](img/bbd319a26287a2bfc6b979b7d4f184a4_44_0.png)

让我们通过一起完成一个动手项目来深入 Rust！本章通过向你展示如何在真实程序中使用它们，介绍几个常见的 Rust 概念。你将学习 `let`、`match`、方法、关联函数、使用外部 crate 等等！后续章节将更详细地探讨这些概念。在本章中，你将练习基础知识。

我们将实现一个经典的初学者编程问题：猜数字游戏。它的工作方式如下：程序将生成一个 1 到 100 之间的随机整数。然后它会提示玩家输入一个猜测。输入猜测后，程序会指出猜测是太低还是太高。如果猜测正确，游戏将打印一条祝贺消息并退出。

## 设置新项目

要设置一个新项目，请转到你在第 1 章中创建的 *projects* 目录，并使用 Cargo 创建一个新项目，如下所示：

```console
$ cargo new guessing_game
$ cd guessing_game
```

第一个命令 `cargo new` 将项目名称（`guessing_game`）作为第一个参数。第二个命令切换到新项目的目录。

查看生成的 `Cargo.toml` 文件：

Cargo.toml

```toml
[package]
name = "guessing_game"
version = "0.1.0"
authors = ["Your Name <you@example.com>"]
edition = "2018"

[dependencies]
```

如果 Cargo 从你的环境中获取的作者信息不正确，请在该文件中修正并再次保存。

正如你在第 1 章中看到的，`cargo new` 会为你生成一个“Hello, world!”程序。查看 `src/main.rs` 文件：

src/main.rs

```rust
fn main() {
    println!("Hello, world!");
}
```

现在让我们使用 `cargo run` 命令在同一步中编译并运行这个“Hello, world!”程序：

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/guessing_game`
Hello, world!
```

当你需要快速迭代一个项目时，`run` 命令非常方便，就像我们在这个游戏中将做的那样，在继续下一个迭代之前快速测试每次迭代。

重新打开 `src/main.rs` 文件。你将在这个文件中编写所有代码。

## 处理猜测

猜数字游戏程序的第一部分将请求用户输入、处理该输入，并检查输入是否为预期形式。首先，我们将允许玩家输入一个猜测。将清单 2-1 中的代码输入到 `src/main.rs` 中。

```rust
use std::io;

fn main() {
    println!("Guess the number!");

    println!("Please input your guess.");

    let mut guess = String::new();

    io::stdin().read_line(&mut guess)
        .expect("Failed to read line");

    println!("You guessed: {}", guess);
}
```

*清单 2-1：从用户获取猜测并打印它的代码*

这段代码包含很多信息，因此让我们逐行检查。要获取用户输入，然后将结果作为输出打印，我们需要将 io（输入/输出）库引入作用域。io 库来自标准库（也称为 std）：

```rust
use std::io;
```

默认情况下，Rust 只会通过 *prelude* 将少数类型引入每个程序的作用域。如果你想使用的类型不在 prelude 中，就必须使用 `use` 语句显式将该类型引入作用域。使用 `std::io` 库可以为你提供许多有用的功能，包括接受用户输入的能力。

正如你在第 1 章中看到的，`main` 函数是程序的入口点：

```rust
fn main() {
```

`fn` 语法声明一个新函数，括号 `()` 表示没有参数，而花括号 `{` 开始函数体。

正如你在第 1 章中还学到的，`println!` 是一个将字符串打印到屏幕上的宏：

```rust
println!("Guess the number!");

println!("Please input your guess.");
```

这段代码正在打印一个提示，说明游戏是什么，并请求用户输入。

### 使用变量存储值

接下来，我们将创建一个存储用户输入的地方，如下所示：

```rust
let mut guess = String::new();
```

现在程序开始变得有趣了！这一小行代码里有很多内容。注意这是一个 let 语句，用于创建一个 *变量*。这是另一个例子：

```rust
let foo = bar;
```

这一行创建了一个名为 `foo` 的新变量，并将其绑定到 bar 变量的值。在 Rust 中，变量默认是不可变的。我们将在第 32 页的“变量与可变性”中详细讨论这个概念。下面的示例展示了如何在变量名前使用 `mut` 来使变量可变：

```rust
let foo = 5; // immutable
let mut bar = 5; // mutable
```

> **注意**
>
> `//` 语法开始一个注释，该注释持续到行末。Rust 会忽略注释中的所有内容，第 3 章将更详细地讨论注释。

让我们回到猜数字游戏程序。你现在知道 `let mut guess` 将引入一个名为 `guess` 的可变变量。等号（`=`）的另一侧是 `guess` 绑定的值，它是调用 `String::new` 的结果，该函数返回一个 `String` 的新实例。`String` 是标准库提供的字符串类型，是可增长的、UTF-8 编码的文本片段。

`::new` 行中的 `::` 语法表明 `new` 是 `String` 类型的一个 *关联函数*。关联函数是在类型上实现的，在本例中是 `String`，而不是在 `String` 的某个特定实例上实现。一些语言将其称为 *静态方法*。

这个 `new` 函数创建一个新的空字符串。你会在许多类型上找到 `new` 函数，因为它是用于创建某种新值的函数的常见名称。

总结一下，`let mut guess = String::new();` 这一行创建了一个可变变量，它当前绑定到一个新的空 `String` 实例。呼！

回想一下，我们在程序的第一行使用 `use std::io;` 引入了标准库的输入/输出功能。现在我们将调用 `io` 模块中的 `stdin` 函数：

```rust
io::stdin().read_line(&mut guess)
    .expect("Failed to read line");
```

如果我们没有在程序开头列出 `use std::io` 行，我们可以将这个函数调用写成 `std::io::stdin`。`stdin` 函数返回一个 `std::io::Stdin` 实例，该类型表示终端标准输入的句柄。

代码的下一部分 `.read_line(&mut guess)` 在标准输入句柄上调用 `read_line` 方法以获取用户输入。我们还向 `read_line` 传递了一个参数：`&mut guess`。




`read_line` 的作用是获取用户在标准输入中键入的内容，并将其放入一个字符串中，因此它将该字符串作为参数传入。该字符串参数需要是可变的，以便方法通过添加用户输入来修改字符串的内容。

`&` 表示该参数是一个引用，这让你能够以一种方式让代码的多个部分访问同一份数据，而不需要将数据在内存中多次复制。引用是一个复杂的特性，而 Rust 的一大优势在于使用引用的安全性和简便性。在完成这个程序之前，你不需要了解这些细节的太多内容。目前，你只需要知道，与变量类似，引用默认是不可变的。因此，为了使其可变，你需要编写 `&mut guess` 而不是 `&guess`。（第 4 章将更详细地解释引用。）

## 使用 Result 类型处理潜在失败

我们还没有完全结束这行代码的讨论。虽然到目前为止我们所讨论的是单行文本，但这只是单条逻辑代码行的第一部分。第二部分是这个方法：

```rust
.expect("Failed to read line");
```

当你使用 `.foo()` 语法调用方法时，引入一个换行符和其他空白符以帮助下断长行，通常是个明智之举。我们可以这样写这段代码：

```rust
io::stdin().read_line(&mut guess).expect("Failed to read line");
```

然而，一整行代码很难阅读，所以最好将其拆分：两个方法调用占两行。现在让我们讨论一下这行代码的作用。

如前所述，`read_line` 将用户输入的内容放入我们传递给它的字符串中，但它也返回一个值——在这种情况下，是一个 `io::Result`。Rust 标准库中有许多名为 `Result` 的类型：一个通用的 `Result` 以及子模块的特定版本，例如 `io::Result`。

`Result` 类型是枚举，通常简称为 enum。枚举是一种具有固定取值集合的类型，这些值被称为枚举的变体。第 6 章将更详细地介绍枚举。

对于 `Result` 而言，变体是 `Ok` 或 `Err`。`Ok` 变体表示操作成功，并且 `Ok` 内部包含成功生成的值。`Err` 变体表示操作失败，并且 `Err` 包含关于操作如何或为何失败的信息。

这些 `Result` 类型的目的是编码错误处理信息。`Result` 类型的值，就像任何类型的值一样，上面定义了一些方法。`io::Result` 的实例有一个你可以调用的 `expect` 方法。如果这个 `io::Result` 实例是一个 `Err` 值，`expect` 将导致程序崩溃并显示你作为参数传递给 `expect` 的信息。如果 `read_line` 方法返回一个 `Err`，那很可能来源于底层操作系统的错误。如果这个 `io::Result` 实例是一个 `Ok` 值，`expect` 将获取 `Ok` 持有的返回值，并仅仅将该值返回给你，以便你可以使用它。在这种情况下，该值是用户在标准输入中输入内容的字节数。

如果你不调用 `expect`，程序仍然可以编译，但你将会收到警告：

```text
    $ cargo build
       Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    warning: unused `std::result::Result` which must be used
      --> src/main.rs:10:5
       |
    10 |     io::stdin().read_line(&mut guess);
       |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
       |
       = note: `#[warn(unused_must_use)]` on by default
```

Rust 警告你没有使用从 `read_line` 返回的 `Result` 值，表明程序没有处理可能的错误。消除警告的正确方式是实际编写错误处理代码，但因为你只想在出现问题时让程序崩溃，所以你可以使用 `expect`。你将在第 9 章学习如何从错误中恢复。

## 使用 `println!` 占位符打印值

除了闭合的花括号，我们目前添加的代码中只有一行需要讨论，即下面这一行：

```rust
    println!("You guessed: {}", guess);
```

这行代码打印了我们保存用户输入的字符串。花括号集合 `{}` 是一个占位符：你可以将 `{}` 想象成小蟹钳，它们将值固定在其位置。使用花括号可以打印多个值：第一组花括号持有格式字符串后列出的第一个值，第二组持有第二个值，等等。在单次 `println!` 调用中打印多个值看起来像这样：

```rust
    let x = 5;
    let y = 10;

    println!("x = {} and y = {}", x, y);
```

这段代码将打印 `x = 5` 和 `y = 10`。

## 测试第一部分

让我们测试猜数字游戏的第一部分。使用 `cargo run` 运行它：

```text
    $ cargo run
       Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
        Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
         Running `target/debug/guessing_game`
    Guess the number!
    Please input your guess.
    6
    You guessed: 6
```

此时，游戏的第一部分已完成：我们从键盘获取输入并打印它。

## 生成一个秘密数字

接下来，我们需要生成一个秘密数字，用户将试图猜中它。秘密数字每次应该不同，这样玩多次才会有趣。让我们使用 1 到 100 之间的一个随机数，这样游戏就不会太难。Rust 的标准库中尚未包含随机数功能。然而，Rust 团队确实提供了一个 *rand* crate，位于 <https://crates.io/crates/rand/>。

### 使用 Crate 获取更多功能

请记住，crate 是 Rust 源代码文件的集合。我们一直在构建的项目是一个 *二进制 crate*，即一个可执行文件。*rand* crate 是一个 *库 crate*，它包含旨在被其他程序使用的代码。

Cargo 对外部 crate 的使用是其真正发光的亮点。在我们编写使用 *rand* 的代码之前，我们需要修改 *Cargo.toml* 文件，将 *rand* crate 作为依赖项包含在内。现在打开该文件，并在 Cargo 为你创建的 `[dependencies]` 部分标题下方添加下面这行：

```toml
# Cargo.toml

[dependencies]
rand = "0.3.14"
```

在 *Cargo.toml* 文件中，跟随在标题后面的所有内容都是某个部分的一部分，该部分持续到另一个部分开始为止。`[dependencies]` 部分是你告诉 Cargo 你的项目依赖于哪些外部 crate 以及需要这些 crate 的哪个版本的地方。在这种情况下，我们将指定 *rand* crate，并使用语义版本规范 0.3.14。Cargo 理解语义版本（有时称为 *SemVer*），这是一种编写版本号的规范。数字 0.3.14 实际上是“^0.3.14”的简写，意思是“任何公共 API 与版本 0.3.14 兼容的版本”。

现在，在不改变任何代码的情况下，让我们构建项目，如下清单 2-2 所示：

```text
$ cargo build
    Updating registry `https://github.com/rust-lang/crates.io-index`
 Downloading rand v0.3.14
 Downloading libc v0.2.14
   Compiling libc v0.2.14
   Compiling rand v0.3.14
 Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
 Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
```

**清单 2-2：** 在添加 `rand` crate 作为依赖项后运行 `cargo build` 的输出。

你可能会看到不同的版本号（但由于 SemVer，它们都将与代码兼容），并且行可能会以不同的顺序出现。

现在我们有了一个外部依赖，Cargo 从注册表获取所有内容的最新版本，该注册表是 <https://crates.io/> 数据的副本。Crates.io 是 Rust 生态系统中的人们发布其开源 Rust 项目供他人使用的地方。

更新注册表后，Cargo 检查 `[dependencies] 部分并下载你尚未拥有的任何 crate。在这种情况下，虽然我们只列出了 `rand` 作为依赖项，但 Cargo 还获取了 `libc` 的副本，因为 `rand` 依赖于 `libc` 才能工作。下载 crate 后，Rust 编译它们，然后编译具有可用依赖项的项目。

如果你在不做任何更改的情况下立即再次运行 `cargo build`，除了 `Finished` 这一行外，你不会得到任何输出。Cargo 知道它已经下载并编译了依赖项，并且你还没有在你的 `Cargo.toml` 文件中改变关于它们的内容。Cargo 也知道你没有改变关于代码的任何内容，因此它也不会重新编译它们。没有什么可做的，它就简单地退出了。

如果你打开 `src/main.rs` 文件，进行一个微小的更改，然后保存并再次构建，你将只看到两行输出：

```text
$ cargo build
Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
```

这些行表明 Cargo 仅更新构建以反映你对 `src/main.rs` 文件的小改动。你的依赖项没有改变，因此 Cargo 知道它可以重用已经为这些依赖项下载和编译的内容。它只是重新编译你的代码部分。

## 使用 `Cargo.lock` 文件确保可重现的构建

Cargo 拥有一种机制，确保每次你或他人构建你的代码时都能重建相同的工件：Cargo 将仅使用你指定的依赖项版本，直到你另有指示。例如，如果下周 `rand` crate 的 0.3.15 版本发布，包含重要的 bug 修复，但也包含一个会破坏你代码的回归错误，会发生什么？

这个问题的答案是 `Cargo.lock` 文件，它在你第一次运行 `cargo build` 时创建，现在位于你的 `guessing_game` 目录中。当你第一次构建项目时，Cargo 确定符合标准的所有依赖项版本，然后将其写入 `Cargo.lock` 文件。当你将来构建你的项目时，Cargo 将看到 `Cargo.lock` 文件存在，并使用其中指定的版本，而不是……


而不是重新做一遍确定版本的所有工作。这让你可以自动获得可复现的构建。换句话说，得益于 *Cargo.lock* 文件，你的项目将保持在 0.3.14，直到你显式升级。

## 更新 crate 以获取新版本

当你*确实*想要更新一个 crate 时，Cargo 提供了另一个命令 `update`，它会忽略 *Cargo.lock* 文件，并找出所有符合你在 *Cargo.toml* 中指定要求的最新版本。如果可行，Cargo 会将这些版本写入 *Cargo.lock* 文件。

但默认情况下，Cargo 只会查找大于 0.3.0 且小于 0.4.0 的版本。如果 `rand` crate 发布两个新版本 0.3.15 和 0.4.0，那么运行 `cargo update` 时你会看到以下内容：

```
$ cargo update
    Updating registry `https://github.com/rust-lang/crates.io-index`
    Updating rand v0.3.14 -> v0.3.15
```

此时，你还会注意到 *Cargo.lock* 文件发生变化，指出你现在使用的 `rand` crate 版本是 0.3.15。

如果你想使用 `rand` 0.4.0 版本或 0.4.x 系列中的任何版本，你必须改为更新 *Cargo.toml* 文件，使其如下所示：

`Cargo.toml`

```
[dependencies]

rand = "0.4.0"
```

下次运行 `cargo build` 时，Cargo 将更新可用 crate 的注册表，并根据你指定的新版本重新评估你的 `rand` 要求。

关于 Cargo 及其生态系统还有很多可说的内容，我们将在第 14 章中讨论，但目前你只需要知道这些。Cargo 使复用库变得非常容易，因此 Rust 开发者能够编写由许多包组装而成的较小项目。

## 生成随机数

现在你已经将 `rand` crate 添加到 *Cargo.toml*，让我们开始使用 `rand`。下一步是更新 *src/main.rs*，如清单 2-3 所示。

```rust
use std::io;
❶ use rand::Rng;

fn main() {
    println!("Guess the number!");

❷ let secret_number = rand::thread_rng().gen_range(1, 101);

    println!("The secret number is: {}", secret_number);

    println!("Please input your guess.");

    let mut guess = String::new();

    io::stdin().read_line(&mut guess)
        .expect("Failed to read line");

    println!("You guessed: {}", guess);
}
```

### 清单 2-3：添加生成随机数的代码

首先，我们添加一行 `use rand::Rng;` ❶。Rng trait 定义了随机数生成器实现的方法，并且我们必须将该 trait 引入作用域才能使用这些方法。第 10 章将详细介绍 trait。

接下来，我们在中间再添加两行 ❷。rand::thread_rng 函数将为我们提供将要使用的特定随机数生成器：一个与当前执行线程相关、由操作系统提供种子的生成器。然后我们在随机数生成器上调用 gen_range 方法。该方法由我们通过 use rand::Rng 语句引入作用域的 Rng trait 定义。gen_range 方法接受两个数字作为参数，并在它们之间生成一个随机数。它包含下界但不包含上界，因此我们需要指定 1 和 101 来请求 1 到 100 之间的数字。

> **注意** 你不可能凭空知道该使用哪些 trait，以及该调用某个 crate 中的哪些函数和方法。使用 crate 的说明位于每个 crate 的文档中。Cargo 的另一个实用功能是，你可以运行 cargo doc --open 命令，它会在本地构建所有依赖项提供的文档，并在浏览器中打开。例如，如果你对 rand crate 中的其他功能感兴趣，可以运行 cargo doc --open，然后单击左侧边栏中的 rand。

我们在代码中间添加的第二行会打印秘密数字。这在开发程序时便于测试，但我们会在最终版本中删除它。如果程序一启动就打印答案，那就没什么游戏性了！

尝试运行几次程序：

```
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 7
Please input your guess.
4
You guessed: 4
$ cargo run
Running `target/debug/guessing_game`
Guess the number!
The secret number is: 83
Please input your guess.
5
You guessed: 5
```

你应该会得到不同的随机数，并且它们都应该是 1 到 100 之间的数字。干得好！

## 将猜测与秘密数字进行比较

现在我们有了用户输入和随机数，就可以比较它们了。该步骤如清单 2-4 所示。注意，这段代码现在还无法编译，我们会稍后解释。

`src/main.rs`

```rust
use std::io;
❶ use std::cmp::Ordering;
use rand::Rng;

fn main() {
    // --snip--

    println!("You guessed: {}", guess);

    match ❷ guess.cmp(&secret_number) ❸ {
        Ordering::Less => println!("Too small!"),
        Ordering::Greater => println!("Too big!"),
        Ordering::Equal => println!("You win!"),
    }
}
```

*清单 2-4：处理比较两个数字时可能的返回值*

这里第一个新内容又是一个 use 语句 ❶，它从标准库中将一个名为 std::cmp::Ordering 的类型引入作用域。与 Result 一样，Ordering 也是另一个枚举，但 Ordering 的变体是 Less、Greater 和 Equal。这些是比较两个值时可能出现的三种结果。

然后我们在底部添加五行使用 Ordering 类型的新代码。cmp 方法 ❷ 比较两个值，并且可以在任何可比较的内容上调用。它接受一个指向你要与之比较的内容的引用：这里它将 guess 与 secret_number 进行比较。然后它返回我们通过 use 语句引入作用域的 Ordering 枚举的一个变体。我们使用 match 表达式 ❸ 来根据使用 guess 和 secret_number 中的值调用 cmp 后返回的 Ordering 变体决定接下来做什么。

match 表达式由多个分支组成。一个分支由模式和当提供给 match 表达式开头的值符合该分支的模式时应运行的代码组成。Rust 会取得提供给 match 的值，并依次查看每个分支的模式。match 构造和模式是 Rust 中强大的特性，让你能够表达代码可能遇到的各种情况，并确保你处理所有情况。这些特性将分别在第 6 章和第 18 章中详细介绍。

让我们通过一个示例来了解这里使用的 `match` 表达式会发生什么。假设用户猜了 50，而这次随机生成的秘密数字是 38。当代码将 50 与 38 比较时，`cmp` 方法将返回 `Ordering::Greater`，因为 50 大于 38。`match` 表达式获取 `Ordering::Greater` 值，并开始检查每个分支的模式。它查看第一个分支的模式 `Ordering::Less`，发现值 `Ordering::Greater` 不匹配 `Ordering::Less`，于是忽略该分支中的代码并转到下一个分支。下一个分支的模式 `Ordering::Greater` 确实匹配 `Ordering::Greater`！该分支中关联的代码将执行，并在屏幕上打印 `Too big!`。`match` 表达式结束，因为在这种情况下它无需查看最后一个分支。

然而，清单 2-4 中的代码现在还无法编译。让我们试试：

```text
$ cargo build
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
error[E0308]: mismatched types
 --> src/main.rs:23:21
   |
23 |     match guess.cmp(&secret_number) {
   |                     ^^^^^^^^^^^^^^ expected struct `std::string::String`,
found integral variable
   |
   = note: expected type `&std::string::String`
   = note:    found type `&{integer}`

error: aborting due to previous error
Could not compile `guessing_game`.
```

错误的核心指出存在*类型不匹配*。Rust 具有强静态类型系统。不过，它也有类型推断。当我们编写 `let mut guess = String::new()` 时，Rust 能够推断出 `guess` 应该是 `String`，并且没有让我们编写类型。另一方面，`secret_number` 是数字类型。有几种数字类型可以表示 1 到 100 之间的值：`i32`，32 位数字；`u32`，无符号 32 位数字；`i64`，64 位数字；以及其他类型。Rust 默认使用 `i32`，这就是 `secret_number` 的类型，除非你在其他地方添加了类型信息，使 Rust 推断出不同的数值类型。这里报错的原因是 Rust 无法比较字符串和数字类型。

最终，我们希望将程序读取的 `String` 输入转换为真正的数字类型，以便与秘密数字进行数值比较。我们可以通过在 `main` 函数体中添加以下两行来实现：

src/main.rs

```rust
// --snip--

let mut guess = String::new();
```




## 通过循环允许多次猜测

我们创建了一个名为 `guess` 的变量。但是等等，程序中不是已经有一个名为 `guess` 的变量了吗？是的，但 Rust 允许我们用一个新的值来“遮蔽”（shadow）之前 `guess` 的值。这个特性常用于将一个类型的值转换为另一种类型的情况。遮蔽让我们可以重用 `guess` 这个变量名，而无需被迫创建两个唯一的变量，例如 `guess_str` 和 `guess`。（第 3 章将更详细地讨论遮蔽。）

我们将 `guess` 绑定到表达式 `guess.trim().parse()`。表达式中的 `guess` 指的是原始的、包含输入的 `String` 类型的 `guess`。`String` 实例上的 `trim` 方法会去除首尾的空白字符。虽然 `u32` 只能包含数字字符，但用户必须按下 ENTER 键才能满足 `read_line` 的要求。当用户按下 ENTER 时，字符串中会添加一个换行符。例如，如果用户输入 5 并按下回车，`guess` 看起来是这样的：`5\n`。`\n` 代表“换行”，即按下 ENTER 的结果。`trim` 方法会消除 `\n`，结果只剩下 5。

字符串上的 `parse` 方法将字符串解析为某种数字。由于该方法可以解析多种数字类型，我们需要使用 `let guess: u32` 告诉 Rust 我们想要的确切数字类型。`guess` 后面的冒号 (:) 告诉 Rust 我们将标注变量的类型。Rust 有一些内置的数字类型；这里看到的 `u32` 是一个无符号的 32 位整数。它是小型正数的良好默认选择。你将在第 3 章了解其他数字类型。此外，本示例程序中的 `u32` 注释以及与 `secret_number` 的比较意味着 Rust 会推断 `secret_number` 也应该是 `u32` 类型。所以现在比较将在两个相同类型的值之间进行！

调用 `parse` 很容易导致错误。例如，如果字符串包含 `A%`，就没有办法将其转换为数字。因为它可能会失败，`parse` 方法返回一个 `Result` 类型，这与 `read_line` 方法的行为类似（在第 17 页的“使用 Result 类型处理潜在失败”中讨论过）。我们将再次使用 `expect` 方法以相同的方式处理这个结果。如果 `parse` 因为无法从字符串中创建数字而返回 `Err` 类型的 `Result` 变体，`expect` 调用将导致游戏崩溃并打印我们提供的信息。如果 `parse` 能成功将字符串转换为数字，它将返回 `Result` 的 `Ok` 变体，`expect` 将返回 `Ok` 值中我们想要的数字。

现在让我们运行程序！

```
$ cargo run
  Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished dev[unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 58
Please input your guess.
76
You guessed: 76
Too big!
```

不错！尽管在猜测之前添加了空格，程序仍然判断出用户猜测的是 **76**。运行程序几次以验证不同种类输入的不同行为：正确猜测数字，猜测一个过高的数字，以及猜测一个过低的数字。

现在游戏的大部分功能已经可以工作了，但用户只能猜一次。让我们通过添加一个循环来改变这一点！

*loop* 关键字创建一个无限循环。我们将立即添加它，以给用户更多猜测数字的机会：

```rust
// --snip--
    println!("The secret number is: {}", secret_number);

    loop {
        println!("Please input your guess.");

        // --snip--

        match guess.cmp(&secret_number) {
            Ordering::Less => println!("Too small!"),
            Ordering::Greater => println!("Too big!"),
            Ordering::Equal => println!("You win!"),
        }
    }
```

你可以看到，我们从猜测输入提示开始，将所有内容都移入了循环中。务必将循环内部的每一行再缩进四个空格，并再次运行程序。注意，出现了一个新问题，因为程序正在做我们告诉它做的事情：永远请求另一个猜测！似乎用户无法退出！

用户可以通过使用键盘快捷键 CTRL-C 来中断程序。但在第 23 页“比较猜测值与秘密数字”中关于 `parse` 的讨论中提到，还有另一种方法可以摆脱这个不吉利的怪物；如果用户输入非数字答案，程序将崩溃。用户可以利用这一点来退出，如下所示：

```
    $ cargo run
       Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
        Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
         Running `target/debug/guessing_game`
    Guess the number!
    The secret number is: 59
    Please input your guess.
    45
    You guessed: 45
    Too small!
    Please input your guess.
    60
    You guessed: 60
    Too big!
    Please input your guess.
    59
    You guessed: 59
    You win!
    Please input your guess.
    quit
    thread 'main' panicked at 'Please type a number!: ParseIntError { kind: InvalidDigit }', src/libcore/result.rs:785
    note: Run with `RUST_BACKTRACE=1` for a backtrace.
```

输入 `quit` 确实退出了游戏，但任何其他非数字输入也会这样做。然而，这至少可以说是次优的。我们希望游戏在猜对数字时自动停止。

## 在猜对后退出

让我们通过添加一个 `break` 语句来编程，使游戏在用户获胜时退出：

```rust
src/main.rs

    // --snip--

        match guess.cmp(&secret_number) {
            Ordering::Less => println!("Too small!"),
            Ordering::Greater => println!("Too big!"),
            Ordering::Equal => {
                println!("You win!");
                break;
            }
        }
    }
```

在 *You win!* 之后添加 `break` 行，使程序在用户正确猜测秘密数字时退出循环。退出循环也意味着退出程序，因为循环是 `main` 的最后部分。

## 处理无效输入

为了进一步完善游戏的行为，当用户输入非数字时，让我们让游戏忽略非数字，这样用户就可以继续猜测，而不是让程序崩溃。我们可以通过修改将 `guess` 从 `String` 转换为 `u32` 的那一行来实现，如清单 2-5 所示。

`src/main.rs`

```rust
// --snip--

io::stdin().read_line(&mut guess)
    .expect("Failed to read line");

let guess: u32 = match guess.trim().parse() {
    Ok(num) => num,
    Err(_) => continue,
};

println!("You guessed: {}", guess);

// --snip--
```

*清单 2-5：忽略非数字的猜测并请求另一个猜测，而不是让程序崩溃*

从 `expect` 调用切换到 `match` 表达式，通常是你从在错误时崩溃转变为处理错误的方式。请记住 `parse` 返回一个 `Result` 类型，而 `Result` 是一个具有 `Ok` 或 `Err` 变体的枚举。我们在这里使用 `match` 表达式，就像我们之前处理 `cmp` 方法的 `Ordering` 结果时那样。

如果 `parse` 能够成功将字符串转换为数字，它将返回一个包含结果数字的 `Ok` 值。该 `Ok` 值将匹配第一个分支的模式，`match` 表达式将只是返回 `parse` 产生并放入 `Ok` 值中的 `num` 值。该数字最终会进入我们正在创建的新 `guess` 变量中我们想要的位置。

如果 `parse` 无法将字符串转换为数字，它将返回一个包含更多错误信息的 `Err` 值。`Err` 值不匹配第一个 `match` 分支中的 `Ok(num)` 模式，但它匹配第二个分支中的 `Err(_)` 模式。下划线 `_` 是一个通配符值；在这个例子中，我们说的是希望匹配所有的 `Err` 值，不管它们内部包含什么信息。所以程序将执行第二个分支的代码 `continue`，这告诉程序进入循环的下一个迭代并请求另一个猜测。因此，实际上，程序忽略了 `parse` 可能遇到的所有错误！

现在程序中的所有内容都应该按预期工作了。让我们试试：

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 61
Please input your guess.
```





```
10
You guessed: 10
Too small!
Please input your guess.
99
You guessed: 99
Too big!
Please input your guess.
foo
Please input your guess.
61
You guessed: 61
You win!
```

太棒了！只需做一处小小的调整，我们就能完成猜数字游戏。回想一下，程序仍在打印秘密数字。这在测试时很好用，但会破坏游戏体验。让我们删除输出秘密数字的 `println!`。清单 2-6 展示了最终代码。

`src/main.rs`

```rust
use std::io;
use std::cmp::Ordering;
use rand::Rng;

fn main() {
    println!("Guess the number!");

    let secret_number = rand::thread_rng().gen_range(1, 101);

    loop {
        println!("Please input your guess.");

        let mut guess = String::new();

        io::stdin().read_line(&mut guess)
            .expect("Failed to read line");

        let guess: u32 = match guess.trim().parse() {
            Ok(num) => num,
            Err(_) => continue,
        };

        println!("You guessed: {}", guess);

        match guess.cmp(&secret_number) {
            Ordering::Less => println!("Too small!"),
            Ordering::Greater => println!("Too big!"),
            Ordering::Equal => {
                println!("You win!");
                break;
            }
        }
    }
}
```

清单 2-6：完整的猜数字游戏代码

### 总结

到这里，你已经成功构建了猜数字游戏。恭喜！这个项目通过实践向你介绍了许多新的 Rust 概念：`let`、`match`、方法、关联函数、外部 crate 的使用等等。在接下来的几章中，你将更详细地学习这些概念。第 3 章介绍大多数编程语言都有的概念，例如变量、数据类型和函数，并展示如何在 Rust 中使用它们。第 4 章探讨所有权，这是使 Rust 与其他语言不同的特性。第 5 章讨论结构体和方法语法，第 6 章解释枚举如何工作。

# 3 通用编程概念

![](img/bbd319a26287a2bfc6b979b7d4f184a4_62_0.png)

本章介绍几乎每种编程语言都会出现的概念，以及它们在 Rust 中的工作方式。许多编程语言在核心上有很多共同点。本章介绍的概念没有一个是 Rust 独有的，但我们会在 Rust 的语境中讨论它们，并解释使用这些概念的约定。

具体来说，你将学习变量、基本类型、函数、注释和控制流。这些基础会出现在每个 Rust 程序中，尽早学习它们会给你一个坚实的起点。

### 关键字

Rust 语言有一组*关键字*，它们仅供该语言使用，就像其他语言一样。请记住，你不能将这些词用作变量或函数的名称。大多数关键字具有特殊含义，你会在 Rust 程序中使用它们来完成各种任务；少数关键字目前没有相关功能，但已被保留，以备将来可能添加到 Rust 的功能。你可以在附录 A 中找到关键字列表。

### 变量与可变性

如第 2 章所述，默认情况下变量是*不可变的*。这是 Rust 给你的众多提示之一，促使你以利用 Rust 所提供的安全性和易并发性的方式编写代码。不过，你仍然可以选择让变量*可变*。让我们探讨 Rust 为什么鼓励你倾向于*不可变性*，以及为什么有时你可能想要选择退出。

当变量不可变时，一旦一个值绑定到某个名称，你就不能更改该值。为了说明这一点，让我们使用 `cargo new variables` 在你的 *projects* 目录中生成一个名为 *variables* 的新项目。

然后，在你的新 *variables* 目录中，打开 *src/main.rs*，并将其代码替换为以下暂时还无法编译的代码：

`src/main.rs`

```rust
fn main() {
    let x = 5;
    println!("The value of x is: {}", x);
    x = 6;
    println!("The value of x is: {}", x);
}
```

使用 `cargo run` 保存并运行程序。你应该会收到一条错误消息，如下所示：

```text
error[E0384]: cannot assign twice to immutable variable `x`
 --> src/main.rs:4:5
  |
2 |     let x = 5;
  |         - first assignment to `x`
3 |     println!("The value of x is: {}", x);
4 |     x = 6;
  |     ^^^^^ cannot assign twice to immutable variable
```

这个示例展示了编译器如何帮助你发现程序中的错误。即使编译器错误可能令人沮丧，它们只意味着你的程序还没有安全地做你想让它做的事；它们*不*意味着你不是一个好的程序员！经验丰富的 Rust 程序员仍然会遇到编译器错误。

错误消息表明，错误的原因是你不能对不可变变量 *x* 赋值两次，因为你试图向不可变的 *x* 变量赋第二个值。

当我们尝试更改先前指定为不可变的值时，得到编译时错误很重要，因为这种情况本身可能导致 bug。如果我们代码的一部分基于某个值永远不会改变的假设运行，而另一部分代码更改了该值，那么第一部分代码可能不会执行其设计要做的事情。事后很难追查这类 bug 的原因，尤其是当第二段代码只在*有时*更改该值时。

在 Rust 中，编译器保证当你声明一个值不会改变时，它确实不会改变。这意味着当你阅读和编写代码时，你不必跟踪某个值可能如何以及在哪里改变。因此，你的代码更容易推理。

但可变性可能非常有用。变量只是默认不可变；正如你在第 2 章中所做的那样，你可以通过在变量名前添加 *mut* 使它们可变。除了允许该值改变之外，*mut* 还通过表明代码的其他部分将更改此变量值，向未来的代码读者传达意图。

例如，让我们将 *src/main.rs* 更改为以下内容：

`src/main.rs`

```rust
fn main() {
    let mut x = 5;
    println!("The value of x is: {}", x);
    x = 6;
    println!("The value of x is: {}", x);
}
```

现在运行程序时，我们会得到以下结果：

```console
$ cargo run
   Compiling variables v0.1.0 (file:///projects/variables)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/variables`
The value of x is: 5
The value of x is: 6
```

当使用 *mut* 时，我们被允许将 *x* 绑定的值从 5 更改为 6。在某些情况下，你会希望让变量可变，因为与只有不可变变量相比，这会使代码更易于编写。

除了防止 bug 之外，还有多个权衡需要考虑。例如，在使用大型数据结构的情况下，原地修改实例可能比复制并返回新分配的实例更快。对于较小的数据结构，创建新实例并以更函数式的编程风格编写可能更容易思考，因此较低的性能可能是为获得这种清晰性而付出的值得的代价。

### 变量与常量之间的区别

无法更改变量的值可能让你想起大多数其他语言都有的另一个编程概念：*常量*。与不可变变量一样，常量是绑定到名称且不允许更改的值，但常量与变量之间有一些区别。

首先，你不能将 `mut` 用于常量。常量不仅仅是默认不可变——它们始终不可变。

你使用 `const` 关键字而不是 `let` 关键字来声明常量，并且值的类型*必须*标注。我们即将在第 36 页的“数据类型”中介绍类型和类型标注，所以现在不用担心细节。只需知道你必须始终标注类型。

常量可以在任何作用域中声明，包括全局作用域，这使它们对于代码的许多部分都需要知道的值很有用。

最后一个区别是，常量只能设置为常量表达式，而不能设置为函数调用的结果或任何其他只能在运行时计算的值。

下面是一个常量声明的示例，其中常量名为 `MAX_POINTS`，其值设置为 `100,000`。（Rust 的常量命名约定是使用全大写，单词之间用下划线分隔，并且可以在数字字面量中插入下划线以提高可读性：）

```rust
const MAX_POINTS: u32 = 100_000;
```

常量在其声明的作用域内，在程序运行的整个期间都有效，这使它们成为应用程序域中多个部分可能需要知道的值的有用选择，例如游戏中任何玩家允许获得的最大分数或光速。

将程序中使用的硬编码值命名为常量，有助于向未来的代码维护者传达该值的含义。如果将来需要更新硬编码值，这也很有帮助，因为代码中只需要更改一个地方。

### 遮蔽

正如你在第 23 页“将猜测与秘密数字进行比较”中的猜数字游戏教程中所见，你可以声明一个与先前变量同名的新变量，新变量会遮蔽先前变量。Rust 程序员说第一个变量被第二个变量*遮蔽*，这意味着使用该变量时显示的是第二个变量的值。我们可以通过使用相同变量名并重复使用 `let` 关键字来遮蔽变量，如下所示：

`src/main.rs`

```rust
fn main() {
    let x = 5;
```


```
let x = x + 1;

let x = x * 2;

println!("The value of x is: {}", x);
}
```

这个程序首先将 x 绑定到值 5。然后通过重复使用 let x = 来遮蔽（shadow）x，取原始值并加 1，因此 x 的值变为 6。第三个 let 语句也遮蔽了 x，将前一个值乘以 2，使 x 的最终值为 12。当我们运行这个程序时，它将输出以下内容：

```
$ cargo run
   Compiling variables v0.1.0 (file:///projects/variables)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/variables`
The value of x is: 12
```

遮蔽与将变量标记为 mut 不同，因为如果我们试图不使用 let 关键字而意外地重新赋值该变量，我们将得到编译时错误。通过使用 let，我们可以对值进行一些转换，但在这些转换完成后，变量是可变性的。

mut 和遮蔽之间的另一个区别是，由于当我们再次使用 let 关键字时实际上创建了一个新变量，我们可以改变值的类型，但重新使用相同的名称。例如，假设我们的程序要求用户通过输入空格字符来显示他们想在某些文本之间有多少个空格，但我们真正希望将该输入存储为一个数字：

```
let spaces = " ";
let spaces = spaces.len();
```

这种结构是允许的，因为第一个 spaces 变量是字符串类型，而第二个 spaces 变量是一个全新的变量，碰巧与第一个变量同名，是数字类型。因此，遮蔽使我们要避免想出不同的名称，如 spaces_str 和 spaces_num；相反，我们可以重新使用更简单的名称。然而，如果我们尝试为此使用 mut，如下所示，我们将得到一个编译时错误：

```
let mut spaces = " ";
spaces = spaces.len();
```

错误信息表明我们不允许改变变量的类型：

```
error[E0308]: mismatched types
--> src/main.rs:3:14
3 |     spaces = spaces.len();
  |   ^^^^^^^^^^^^^^^^^^^^^^^ expected &str, found usize
= note: expected type `&str`
          found type `usize`
```

现在我们已经探索了变量的工作方式，让我们看看它们可以拥有的更多数据类型。

## 数据类型

Rust 中的每个值都是某种*数据类型*，它告诉 Rust 指定的是什么类型的数据，以便它知道如何处理该数据。我们将研究两个数据类型子集：标量和复合。

请记住，Rust 是一种*静态类型*语言，这意味着它必须在编译时知道所有变量的类型。编译器通常可以根据值及其使用情况推断我们要使用的类型。在许多类型可能的情况下，例如当我们在第 23 页的“比较猜测和秘密数字”中使用 `parse` 将 `String` 转换为数值类型时，我们必须添加类型注释，如下所示：

```
let guess: u32 = "42".parse().expect("Not a number!");
```

如果我们不在此处添加类型注释，Rust 将显示以下错误，这意味着编译器需要我们从那里获取更多信息以了解我们想要使用哪种类型：

```
error[E0282]: type annotations needed
 --> src/main.rs:2:9
2 |     let guess = "42".parse().expect("Not a number!");
  |            ^^^^ cannot infer type for `_`
  |            consider giving `guess` a type
```

你会看到其他数据类型的不同类型注释。

### 标量类型

*标量*类型表示单个值。Rust 有四种主要标量类型：整数、浮点数、布尔值和字符。你可能从其他编程语言中认识这些类型。让我们深入研究它们在 Rust 中的工作方式。

### 整数类型

*整数*是没有小数部分的数字。我们在第 2 章中使用了 `u32` 类型的整数。这个类型声明表明与之关联的值应该是一个无符号整数（有符号整数类型以 i 而不是 u 开头），占用 32 位空间。表 3-1 显示了 Rust 中的内置整数类型。有符号和无符号列中的每个变体（例如，i16）都可以用于声明整数值的类型。

### 表 3-1：Rust 中的整数类型

| 长度 | 有符号 | 无符号 |
|---|---|---|
| 8位 | i8 | u8 |
| 16位 | i16 | u16 |
| 32位 | i32 | u32 |
| 64位 | i64 | u64 |
| 128位 | i128 | u128 |
| 架构 | isize | usize |

每个变体都可以是有符号或无符号，并具有明确的大小。*有符号*和*无符号*指的是数字是否可能为负数或正数——换句话说，数字是否需要伴随符号（有符号）或仅为正数并且因此可以无符号表示（无符号）。这就像在纸上写数字：当符号重要时，数字显示为加号或减号；然而，当可以安全地假设数字为正时，它显示为无符号。有符号数字使用二进制补码表示（如果你不确定这是什么，你可以在线搜索；解释超出了本书的范围）。

每个有符号变体可以存储从 −(2^(n−1)) 到 2^(n−1) − 1 的数字（包含），其中 n 是该变体使用的位数。因此，i8 可以存储从 −(2^7) 到 2^7 − 1 的数字，即 −128 到 127。无符号变体可以存储从 0 到 2^n − 1 的数字，因此 u8 可以存储从 0 到 2^8 − 1 的数字，即 0 到 255。

此外，isize 和 usize 类型取决于你的程序运行的计算机类型：如果你在 64 位架构上，则为 64 位；如果你在 32 位架构上，则为 32 位。

你可以使用表 3-2 中所示的任何形式写入整数字面量。注意，除了字节字面量外，所有数字字面量都允许类型后缀，如 57u8，以及 _ 作为视觉分隔符，如 1_000。

### 表 3-2：Rust 中的整数字面量

| 数字字面量 | 示例 |
|---|---|
| 十进制 | 98_222 |
| 十六进制 | 0xff |
| 八进制 | 0o77 |
| 二进制 | 0b1111_0000 |
| 字节（仅限 u8） | b'A' |

那么，你知道该使用哪种类型的整数吗？如果你不确定，Rust 的默认值通常是不错的选择，并且整数类型默认为 `i32`：即使在 64 位系统上，这种类型通常也是最快的。使用 `isize` 或 `usize` 的主要情况是当你在索引某种集合时。

### 整数溢出

假设你有一个类型为 `u8` 的变量，可以保存 0 到 255 之间的值。如果你试图将该变量更改为该范围之外的值，如 256，将发生*整数溢出*。Rust 有一些涉及此行为的有趣规则。当你在调试模式下编译时，Rust 包含整数溢出检查，如果发生此行为，程序会在运行时*panic*。Rust 使用*panic*术语来表示程序因错误而退出；我们将在第 152 页的“使用 `panic!` 的不可恢复错误”中更深入地讨论 panic。

当你在发布模式下使用 `--release` 标志编译时，Rust *不*包含导致 panic 的整数溢出检查。相反，如果发生溢出，Rust 执行*二进制补码回绕*。简而言之，大于类型可以保存的最大值的值“回绕”到类型可以保存的最小值。对于 `u8`，256 变为 0，257 变为 1，等等。程序不会 panic，但变量将具有可能不是你预期的值。依赖整数溢出的回绕行为被视为错误。如果你想显式回绕，可以使用标准库类型 `Wrapping`。

### 浮点数类型

Rust 还有两个用于*浮点数*的原始类型，这些是带有小数点的数字。Rust 的浮点类型是 `f32` 和 `f64`，它们的大小分别为 32 位和 64 位。默认类型是 `f64`，因为在现代 CPU 上，它速度与 `f32` 大致相同，但具有更高的精度。

以下是一个显示浮点数实际应用的示例：

```
`src/main.rs`

    fn main() {
        let x = 2.0; // f64

        let y: f32 = 3.0; // f32
    }
```

浮点数根据 IEEE-754 标准进行表示。`f32` 类型是单精度浮点数，而 `f64` 具有双精度。





## 数值运算

Rust 支持你对所有数字类型所期望的基本数学运算：加法、减法、乘法、除法和取余。下面的代码展示了如何在 let 语句中使用每一种运算：

```rust
src/main.rs

fn main() {
    // addition
    let sum = 5 + 10;

    // subtraction
    let difference = 95.5 - 4.3;

    // multiplication
    let product = 4 * 30;

    // division
    let quotient = 56.7 / 32.2;

    // remainder
    let remainder = 43 % 5;
}
```

这些语句中的每个表达式都使用一个数学运算符，并求值为单个值，然后将该值绑定到一个变量。附录 B 列出了 Rust 提供的所有运算符。

## 布尔类型

与大多数其他编程语言一样，Rust 中的布尔类型有两个可能的值：true 和 false。布尔值的大小为一个字节。Rust 中的布尔类型使用 bool 指定。例如：

```rust
src/main.rs

fn main() {
    let t = true;

    let f: bool = false; // with explicit type annotation
}
```

使用布尔值的主要方式是通过条件表达式，例如 if 表达式。我们将在第 49 页的“控制流”一节中介绍 if 表达式在 Rust 中如何工作。

## 字符类型

到目前为止，我们只处理了数字，但 Rust 也支持字母。Rust 的 char 类型是语言中最原始的字母类型，下面的代码展示了使用它的一种方式。（注意，字符字面量使用单引号指定，而字符串字面量使用双引号。）

```rust
fn main() {
    let c = 'z';
    let z = 'ℤ';
    let heart_eyed_cat = '😻';
}
```

Rust 的 char 类型大小为四个字节，表示一个 Unicode 标量值，这意味着它可以表示的不只是 ASCII。重音字母；中文、日文和韩文字符；表情符号；以及零宽空格都是 Rust 中有效的 char 值。Unicode 标量值的范围是从 U+0000 到 U+D7FF，以及从 U+E000 到 U+10FFFF（包含两端）。然而，“字符”在 Unicode 中并不是一个真正的概念，所以你对“字符”是什么的人类直觉可能与 Rust 中的 char 并不一致。我们将在第 137 页的“使用字符串存储 UTF-8 编码的文本”一节中详细讨论这个话题。

## 复合类型

*复合类型* 可以将多个值组合成一个类型。Rust 有两种原始复合类型：元组和数组。

### 元组类型

元组是一种通用方式，将任意数量的其他类型的值组合成一个复合类型。元组具有固定长度：一旦声明，它们的大小就不能增长或缩小。

我们通过在一个圆括号内编写一个用逗号分隔的值列表来创建元组。元组中的每个位置都有一个类型，元组中不同值的类型不必相同。在这个例子中，我们添加了可选的类型标注：

```rust
fn main() {
    let tup: (i32, f64, u8) = (500, 6.4, 1);
}
```

变量 tup 绑定到整个元组，因为元组被视为单个复合元素。要从元组中取出各个值，我们可以使用模式匹配来解构元组值，如下所示：

```rust
fn main() {
    let tup = (500, 6.4, 1);

    let (x, y, z) = tup;

    println!("The value of y is: {}", y);
}
```

这个程序首先创建一个元组并将其绑定到变量 tup。然后它使用一个带 let 的模式，将 tup 变成三个独立的变量 x、y 和 z。这被称为*解构*，因为它将单个元组分解为三个部分。最后，程序打印 y 的值，即 6.4。

除了通过模式匹配进行解构之外，我们还可以使用句点（.）后跟要访问的值的索引来直接访问元组元素。例如：

```rust
src/main.rs

fn main() {
    let x: (i32, f64, u8) = (500, 6.4, 1);

    let five_hundred = x.0;

    let six_point_four = x.1;

    let one = x.2;
}
```

这个程序创建了一个元组 x，然后通过使用它们的索引为每个元素创建新变量。与大多数编程语言一样，元组中的第一个索引是 0。

### 数组类型

拥有多个值集合的另一种方式是使用*数组*。与元组不同，数组的每个元素必须具有相同的类型。Rust 中的数组与某些其他语言中的数组不同，因为 Rust 中的数组具有固定长度，就像元组一样。

在 Rust 中，放入数组的值写成方括号内的逗号分隔列表：

```rust
src/main.rs

fn main() {
    let a = [1, 2, 3, 4, 5];
}
```

当你希望数据分配在栈上而不是堆上（我们将在第 4 章中更详细地讨论栈和堆），或者当你希望确保始终具有固定数量的元素时，数组非常有用。不过，数组不如向量类型灵活。向量是标准库提供的类似集合类型，允许其大小增长或缩小。如果你不确定是使用数组还是向量，那么你可能应该使用向量。第 8 章更详细地讨论了向量。

你可能想使用数组而不是向量的一个例子是在一个需要知道一年中月份名称的程序中。这样的程序不太可能需要添加或删除月份，所以你可以使用数组，因为你知道它总是包含 12 个项目：

```rust
let months = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"];
```

你会使用方括号编写数组的类型，并在括号内包含每个元素的类型、一个分号，然后是数组中元素的数量，如下所示：

```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

这里，i32 是每个元素的类型。分号后面的数字 5 表示该数组包含五个项目。

以这种方式编写数组的类型看起来类似于初始化数组的另一种语法：如果你想创建一个每个元素都包含相同值的数组，你可以指定初始值，后跟一个分号，然后是方括号内的数组长度，如下所示：

```rust
let a = [3; 5];
```

名为 a 的数组将包含 5 个元素，它们最初都将设置为值 3。这与编写 let a = [3, 3, 3, 3, 3]; 相同，但方式更简洁。

### 访问数组元素

数组是在栈上分配的单个内存块。你可以使用索引访问数组的元素，如下所示：

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];

    let first = a[0];
    let second = a[1];
}
```

在这个例子中，名为 first 的变量将获得值 1，因为那是数组中索引 [0] 处的值。名为 second 的变量将从数组中的索引 [1] 获得值 2。

### 无效的数组元素访问

如果你尝试访问数组末尾之后的元素会发生什么？假设你将示例更改为以下代码，它将编译但在运行时出错退出：

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    let index = 10;

    let element = a[index];

    println!("The value of element is: {}", element);
}
```

使用 cargo run 运行此代码会产生以下结果：

```text
$ cargo run
   Compiling arrays v0.1.0 (file:///projects/arrays)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/arrays`
thread 'main' panicked at 'index out of bounds: the len is 5 but the index is 10', src/main.rs:6
note: Run with `RUST_BACKTRACE=1` for a backtrace.
```

编译没有产生任何错误，但程序导致了*运行时*错误，并且没有成功退出。当你尝试使用索引访问元素时，Rust 将检查你指定的索引是否小于数组长度。如果索引大于或等于长度，Rust 将发生 panic。

这是 Rust 安全原则起作用的第一个例子。在许多低级语言中，不执行此类检查，当你提供不正确的索引时，可以访问无效的内存。Rust 通过立即退出而不是允许内存访问并继续执行来保护你免受此类错误的影响。第 9 章讨论了更多 Rust 的错误处理。

## 函数

函数在 Rust 代码中无处不在。你已经看到了该语言中最重要的函数之一：`main` 函数，它是许多程序的入口点。你还看到了 `fn` 关键字，它允许你声明新函数。

Rust 代码使用*蛇形命名法*作为函数和变量名称的惯用风格。在蛇形命名法中，所有字母都是小写，下划线分隔单词。下面是一个包含示例函数定义的程序：

`src/main.rs`

```rust
fn main() {
    println!("Hello, world!");

    another_function();
}

fn another_function() {
    println!("Another function.");
}
```

Rust 中的函数定义以 `fn` 开头，函数名后有一组圆括号。花括号告诉编译器函数体从哪里开始和结束。

我们可以通过输入我们定义的任何函数的名称后跟一组圆括号来调用它。因为 `another_function` 在程序中定义，所以可以从 `main` 函数内部调用它。注意，我们定义了另一个



## 函数

在源代码中把函数放在 `main` 函数之后；我们也可以把它定义在前面。Rust 不在乎你在哪里定义函数，只在乎它们在某处被定义了。

让我们新建一个名为 *functions* 的二进制项目，进一步探索函数。把 `another_function` 示例放入 `src/main.rs` 并运行它。你应该会看到以下输出：

```text
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/functions`
Hello, world!
Another function.
```

这些行按照它们在 `main` 函数中出现的顺序执行。首先打印“Hello, world!”消息，然后调用 `another_function` 并打印它的消息。

## 函数参数

函数也可以定义为拥有*参数*，参数是函数签名的一部分，是一种特殊的变量。当函数有参数时，你可以为这些参数提供具体的值。严格来说，这些具体的值被称为*实参*，但在日常交流中，人们往往把*参数*和*实参*这两个词混用，既可以指函数定义中的变量，也可以指调用函数时传入的具体值。

下面重写的 `another_function` 版本展示了 Rust 中参数的样子：

`src/main.rs`

```rust
fn main() {
    another_function(5);
}

fn another_function(x: i32) {
    println!("The value of x is: {}", x);
}
```

试着运行这个程序；你应该会得到以下输出：

```text
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/functions`
The value of x is: 5
```

`another_function` 的声明中有一个名为 `x` 的参数。`x` 的类型被指定为 `i32`。当 `5` 被传入 `another_function` 时，`println!` 宏会把 `5` 放到格式字符串中那对花括号所在的位置。

在函数签名中，你*必须*声明每个参数的类型。这是 Rust 设计中的一项刻意决定：要求函数定义中提供类型标注，意味着编译器几乎从不需要你在代码的其他地方使用类型标注来推断你的意图。

当你希望函数拥有多个参数时，用逗号分隔各个参数声明，如下所示：

`src/main.rs`

```rust
fn main() {
    another_function(5, 6);
}

fn another_function(x: i32, y: i32) {
    println!("The value of x is: {}", x);
    println!("The value of y is: {}", y);
}
```

这个示例创建了一个带有两个参数的函数，两个参数都是 i32 类型。随后该函数打印出它两个参数的值。注意，函数参数并不需要都是相同的类型；只是在这个示例中恰好如此。

让我们试着运行这段代码。用前面的示例替换你 *functions* 项目中 *src/main.rs* 文件里当前的程序，然后用 cargo run 运行它：

```console
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/functions`
The value of x is: 5
The value of y is: 6
```

因为我们调用函数时把 5 作为 x 的值传入，把 6 作为 y 的值传入，所以这两个字符串会带着这些值被打印出来。

## 函数体中的语句与表达式

函数体由一系列语句组成，可以选择以表达式结尾。到目前为止，我们只涉及了没有结尾表达式的函数，但你已经见过作为语句一部分的表达式。由于 Rust 是一门基于表达式的语言，理解这一区别很重要。其他语言没有相同的区分，所以让我们看看语句和表达式是什么，以及它们的差异如何影响函数体。

实际上我们已经用过语句和表达式了。*语句*是执行某些操作且不返回值的指令。*表达式*会求值得到一个结果值。让我们看一些例子。

使用 let 关键字创建变量并为其赋值是一条语句。在清单 3-1 中，`let y = 6;` 就是一条语句。

```rust
fn main() {
    let y = 6;
}
```

*清单 3-1：一个包含一条语句的 main 函数声明*

函数定义也是语句；前面整个示例本身就是一个语句。

语句不返回值。因此，你不能像下面这段代码尝试的那样，把一个 `let` 语句赋值给另一个变量；你会得到一个错误：

```rust
fn main() {
    let x = (let y = 6);
}
```

运行这个程序时，你会得到如下错误：

```console
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
error: expected expression, found statement (`let`)
 --> src/main.rs:2:14
  |
2 |     let x = (let y = 6);
  |              ^^^
  |
  = note: variable declaration using `let` is a statement
```

`let y = 6` 语句不返回值，所以没有任何东西可供 `x` 绑定。这与 C 和 Ruby 等其他语言中的行为不同，在那些语言里，赋值操作会返回所赋的值。在那些语言中，你可以写 `x = y = 6`，让 `x` 和 `y` 都包含值 `6`；在 Rust 中则不是这样。

表达式会求值得到某个结果，并构成你在 Rust 中将要编写的其余大部分代码。考虑一个简单的数学运算，比如 `5 + 6`，它是一个求值为 `11` 的表达式。表达式可以是语句的一部分：在清单 3-1 中，语句 `let y = 6;` 里的 `6` 就是一个求值为 `6` 的表达式。调用函数是一个表达式。调用宏是一个表达式。我们用来创建新作用域的块 `{ }` 也是一个表达式，例如：

```rust
fn main() {
    let x = 5;

    ❶ let y = {
        let x = 3;
        ❷ x + 1
    };

    println!("The value of y is: {}", y);
}
```

表达式 **3** 是一个块，在这种情况下它求值为 `4`。这个值作为 `let` 语句 **4** 的一部分被绑定到 `y`。注意最后一行末尾没有分号 **5**，这与你目前为止见过的大多数行不同。表达式不包含结尾的分号。如果你在表达式末尾加上分号，就会把它变成一条语句，而语句将不会返回值。在接下来探索函数返回值和表达式时，请记住这一点。

## 带返回值的函数

函数可以向调用它的代码返回值。我们不给返回值命名，但会在箭头（`->`）之后声明它们的类型。在 Rust 中，函数的返回值与函数体块中最后一个表达式的值同义。你可以使用 `return` 关键字并指定一个值来提前从函数返回，但大多数函数会隐式地返回最后一个表达式。下面是一个返回值的函数示例：

```rust
fn five() -> i32 {
    5
}

fn main() {
    let x = five();

    println!("The value of x is: {}", x);
}
```

`five` 函数中没有函数调用、宏，甚至没有 `let` 语句——只有数字 `5` 本身。这在 Rust 中是一个完全有效的函数。注意函数的返回类型也被指定了，为 `-> i32`。试着运行这段代码；输出应该像这样：

```text
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/functions`
The value of x is: 5
```

`five` 中的 `5` 是函数的返回值，这就是为什么返回类型是 `i32`。让我们更详细地研究这一点。有两个重要的点：首先，`let x = five();` 这一行表明我们使用函数的返回值来初始化一个变量。因为函数 `five` 返回一个 `5`，所以这一行与下面这行相同：

```rust
let x = 5;
```

其次，`five` 函数没有参数，并且定义了返回值的类型，但函数体只是一个孤零零的 `5`，没有分号，因为它是一个我们想要返回其值的表达式。




## 注释

所有程序员都力求让自己的代码易于理解，但有时需要额外的解释。在这些情况下，程序员会在源代码中留下说明，即*注释*，编译器会忽略它们，但阅读源代码的人可能会觉得有用。

这里有一个简单的注释：

```rust
// hello, world
```

在 Rust 中，注释必须以两个斜杠开头，并持续到行尾。对于跨越多行的注释，你需要在每一行都包含 `//`，如下所示：

```rust
// So we’re doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what’s going on.
```

注释也可以放在包含代码的行的末尾：

`src/main.rs`

```rust
fn main() {
    let lucky_number = 7; // I’m feeling lucky today
}
```

但更常见的是以下格式，注释单独放在它所注解的代码上方：

`src/main.rs`

```rust
fn main() {
    // I’m feeling lucky today
    let lucky_number = 7;
}
```

Rust 还有另一种注释，即文档注释，我们将在第 293 页的“将 crate 发布到 *Crates.io*”中讨论。

## 控制流

根据条件是否为真来决定是否运行某些代码，以及在条件为真时决定重复运行某些代码，是大多数编程语言中的基本构建块。控制 Rust 代码执行流程的最常见构造是 *if* 表达式和循环。

### If 表达式

*if* 表达式允许你根据条件对代码进行分支。你提供一个条件，然后声明：“如果满足此条件，则运行这段代码块。如果不满足条件，则不运行这段代码块。”

在你的 *projects* 目录中创建一个名为 *branches* 的新项目，以探索 *if* 表达式。在 *src/main.rs* 文件中，输入以下内容：

```rust
// src/main.rs
fn main() {
    let number = 3;

    if number < 5 {
        println!("condition was true");
    } else {
        println!("condition was false");
    }
}
```

所有 *if* 表达式都以关键字 *if* 开头，后面跟着一个条件。在本例中，条件检查变量 *number* 的值是否小于 5。如果条件为真，我们希望执行的代码块紧跟在条件之后，放在花括号内。与 *if* 表达式中的条件相关联的代码块有时称为 *分支*，就像我们在第 23 页“将猜测与秘密数字进行比较”中讨论的 *match* 表达式中的分支一样。

可选地，我们还可以包含一个 *else* 表达式，这里我们选择这样做，以便在条件求值为假时给程序一个可替代执行的代码块。如果你不提供 *else* 表达式且条件为假，程序将直接跳过 *if* 块并继续执行下一段代码。

尝试运行这段代码；你应该会看到以下输出：

```console
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/branches`
condition was true
```

让我们尝试将 *number* 的值改为使条件为假的值，看看会发生什么：

```rust
let number = 7;
```

再次运行程序，并查看输出：

```console
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/branches`
condition was false
```

还值得注意的是，这段代码中的条件*必须*是 bool。如果条件不是 bool，我们会得到一个错误。例如，尝试运行以下代码：

```
src/main.rs

fn main() {
    let number = 3;

    if number {
        println!("number was three");
    }
}
```

这次 *if* 条件求值为 *3*，Rust 抛出一个错误：

```text
error[E0308]: mismatched types
 --> src/main.rs:4:8
4 |     if number {
  |        ^^^^^^ expected bool, found integral variable

 = note: expected type `bool`
           found type `{integer}`
```

该错误表明 Rust 期望一个 *bool*，但得到了一个整数。与 Ruby 和 JavaScript 等语言不同，Rust 不会自动尝试将非布尔类型转换为布尔值。你必须明确无误，始终为 *if* 提供一个布尔值作为其条件。例如，如果我们希望 *if* 代码块仅在数字不等于 0 时运行，我们可以将 *if* 表达式改为以下内容：

```
src/main.rs

fn main() {
    let number = 3;

    if number != 0 {
        println!("number was something other than zero");
    }
}
```

运行这段代码将打印 `number was something other than zero`。

### 使用 `else if` 处理多个条件

你可以通过在 *else if* 表达式中组合 *if* 和 *else* 来拥有多个条件。例如：

```
src/main.rs

fn main() {
    let number = 6;

    if number % 4 == 0 {
        println!("number is divisible by 4");
    } else if number % 3 == 0 {
        println!("number is divisible by 3");
    } else if number % 2 == 0 {
        println!("number is divisible by 2");
    } else {
        println!("number is not divisible by 4, 3, or 2");
    }
}
```

这个程序有四条可能的执行路径。运行后，你应该会看到以下输出：

```console
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/branches`
number is divisible by 3
```

当此程序执行时，它会依次检查每个 if 表达式，并执行第一个条件成立的代码体。注意，尽管 6 能被 2 整除，我们并没有看到输出 number is divisible by 2，也没有看到 else 块中的 number is not divisible by 4, 3, or 2 文本。这是因为 Rust 只执行第一个为真的条件对应的块，一旦找到一个，它甚至不会检查其余部分。

使用太多 else if 表达式会使代码杂乱，因此如果你有多个，可能想要重构代码。第 6 章介绍了一个强大的 Rust 分支构造，称为 match，适用于这些情况。

### 在 `let` 语句中使用 if

因为 if 是表达式，我们可以在 let 语句的右侧使用它，如清单 3-2 所示。

```
src/main.rs
fn main() {
    let condition = true;
    let number = if condition {
        5
    } else {
        6
    };

    println!("The value of number is: {}", number);
}
```

清单 3-2：将 if 表达式的结果赋给变量

number 变量将根据 if 表达式的结果绑定到一个值。运行这段代码看看会发生什么：

```console
$ cargo run
   Compiling branches v0.1.0 (file:///projects/branches)
```




# Rust 语言指南

## 重复执行代码块

number 的值是：5

记住，代码块求值为其最后一个表达式的值，而数字本身也是表达式。在这种情况下，整个 if 表达式的值取决于执行哪一段代码。这意味着 if 的每个分支中具有结果潜力的值必须是相同类型的；在清单 3-2 中，if 分支和 else 分支的结果都是 `i32` 整数。如果类型不匹配，如下面的示例所示，我们将得到一个错误：

```text
src/main.rs

fn main() {
    let condition = true;

    let number = if condition {
        5
    } else {
        "six"
    };

    println!("The value of number is: {}", number);
}
```

当我们尝试编译这段代码时，我们会得到一个错误。if 和 else 分支具有不兼容的值类型，Rust 指示了程序中确切的问题位置：

```text
error[E0308]: if and else have incompatible types
 --> src/main.rs:4:18
  |
4 |     let number = if condition {
  |                  ^ expected integral variable, found &str
5 |         5
6 |     } else {
7 |         "six"
8 |     };
  |     - ^ expected integral variable, found &str
  |
  = note: expected type `{integer}`
             found type `&str`
```

if 块中的表达式求值为整数，而 else 块中的表达式求值为字符串。这行不通，因为变量必须具有单一类型。Rust 需要在编译时确定 `number` 变量的类型，以便在编译时验证其类型在我们使用 `number` 的所有地方都是有效的。如果 `number` 的类型仅在运行时确定，Rust 将无法做到这一点；如果必须跟踪任何变量的多个假设类型，编译器会更复杂，并且对代码的保证会更少。

## 使用循环进行重复

执行代码块不止一次通常很有用。为此，Rust 提供了几种循环。循环从循环体开始执行到结束，然后立即重新开始。为了实验循环，让我们创建一个名为 loops 的新项目。

Rust 有三种类型的循环：loop、while 和 for。让我们尝试每一个。

### 使用 loop 重复代码

`loop` 关键字告诉 Rust 永远重复执行一块代码，或者直到你明确告诉它停止。

作为一个例子，将 loops 目录中的 `src/main.rs` 文件更改为如下所示：

```text
src/main.rs

fn main() {
    loop {
        println!("again!");
    }
}
```

当我们运行这个程序时，我们会看到 `again!` 不断打印，直到我们手动停止程序。大多数终端都支持键盘快捷键 `ctrl-C` 来中断卡在持续循环中的程序。试试看：

```text
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/loops`
again!
again!
again!
again!
^Cagain!
```

符号 `^C` 代表你按下 `ctrl-C` 的位置。根据代码在接收到停止信号时在循环中的位置，你可能会或不会看到 `^C` 之后的 `again!`。

幸运的是，Rust 提供了另一种更可靠的方法来跳出循环。你可以在循环内放置 `break` 关键字，以告诉程序何时停止执行循环。回想一下，我们在第 27 页的“在正确猜测后退出”的猜数字游戏中这样做，以在用户通过猜测正确数字赢得游戏时退出程序。

### 从循环中返回值

循环的用途之一是重试可能失败的操作，例如检查线程是否已完成其工作。然而，你可能需要将操作的结果传递给代码的其余部分。为此，

你可以在用于停止循环的 `break` 表达式后添加你想要返回的值；该值将从循环中返回，以便你可以使用它，如下所示：

```text
fn main() {
    let mut counter = 0;

    let result = loop {
        counter += 1;

        if counter == 10 {
            break counter * 2;
        }
    };

    println!("The result is {}", result);
}
```

在循环之前，我们声明一个名为 `counter` 的变量并将其初始化为 0。然后我们声明一个名为 `result` 的变量，用于保存从循环返回的值。在循环的每次迭代中，我们将 1 加到 `counter` 变量，然后检查 `counter` 是否等于 10。如果是这样，我们使用带有值 `counter * 2` 的 `break` 关键字。在循环之后，我们使用分号结束将值分配给 `result` 的语句。最后，我们打印 `result` 中的值，在这种情况下为 20。

### 使用 while 的条件循环

在循环中评估条件通常很有用。当条件为真时，循环运行。当条件不再为真时，程序调用 `break`，停止循环。这种类型的循环可以使用 `loop`、`if`、`else` 和 `break` 的组合来实现；如果你喜欢，现在就可以在程序中尝试一下。

然而，这种模式非常常见，Rust 为其提供了内置的语言结构，称为 `while` 循环。清单 3-3 使用了 `while`：程序循环三次，每次倒计时，然后，在循环之后，它打印另一条消息并退出。

`src/main.rs`

```text
fn main() {
    let mut number = 3;

    while number != 0 {
        println!("{}!", number);

        number = number - 1;
    }

    println!("LIFTOFF!!!");
}
```

*清单 3-3：使用 while 循环在条件保持为真时运行代码*

这种构造消除了使用 `loop`、`if`、`else` 和 `break` 时需要的许多嵌套，并且更清晰。只要条件为真，代码就会运行；否则，它会退出循环。

### 使用 for 遍历集合

你可以使用 `while` 构造来遍历集合（如数组）的元素。例如，让我们看看清单 3-4。

```text
fn main() {
    let a = [10, 20, 30, 40, 50];
    let mut index = 0;

    while index < 5 {
        println!("the value is: {}", a[index]);

        index = index + 1;
    }
}
```

- 清单 3-4：使用 while 循环遍历集合中的每个元素

这里，代码对数组中的元素进行计数。它从索引 0 开始，然后循环直到达到数组的最后一个索引（即当 `index < 5` 不再为真时）。运行这段代码将打印数组中的每个元素：

```text
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/loops`

the value is: 10
the value is: 20
the value is: 30
the value is: 40
the value is: 50
```

所有五个数组值都如预期出现在终端中。虽然 `index` 在某个时刻会达到值 5，但在尝试从数组中获取第六个值之前，循环就停止执行了。

但这种方法容易出错：如果索引长度不正确，我们可能会导致程序 panic。它也很慢，因为编译器添加了运行时代码，以便在每次迭代中对每个元素进行条件检查。

作为一种更简洁的替代方案，你可以使用 `for` 循环并为集合中的每个项目执行一些代码。`for` 循环看起来像清单 3-5 中的代码。

```text
fn main() {
    let a = [10, 20, 30, 40, 50];

    for element in a.iter() {
        println!("the value is: {}", element);
    }
}
```

*清单 3-5：使用 for 循环遍历集合中的每个元素*

当我们运行这段代码时，我们会看到与清单 3-4 相同的输出。更重要的是，我们现在提高了代码的安全性，并消除了因超出数组末尾或未走足够远而错过某些项目可能导致的 bug 机会。

例如，在清单 3-4 的代码中，如果你从数组中删除一个项目但忘记将条件更新为 `while index < 4`，代码将 panic。使用 `for` 循环，如果你更改了数组中值的数量，就不需要记得更改任何其他代码。

`for` 循环的安全性和简洁性使其成为 Rust 中最常用的循环构造。即使在你想运行某些代码特定次数的情况下，如清单 3-3 中使用 `while` 循环的倒计时示例，大多数 Rustacean 都会使用 `for` 循环。那样做的办法是使用范围，这是标准库提供的一种类型，它生成从一个数字开始并结束于另一个数字之前的所有顺序数字。

使用 `for` 循环和另一个我们尚未讨论的方法 `rev`（反转范围）时，倒计时的样子如下：

`src/main.rs`

```text
fn main() {
    for number in (1..4).rev() {
        println!("{}!", number);
    }
    println!("LIFTOFF!!!");
}
```

这段代码稍微好看一点，不是吗？

## 摘要

你做到了！这是一个相当大的章节：你学习了变量、标量和复合数据类型、函数、注释、if 表达式和循环！如果你想练习本章讨论的概念，可以尝试构建程序来完成以下任务：

- 在华氏温度和摄氏温度之间转换温度。
- 生成第 *n* 个斐波那契数。
- 打印圣诞颂歌“圣诞十二天”的歌词，利用歌曲中的重复。

当你准备好继续前进时，我们将讨论 Rust 中在其他编程语言中不常见的一个概念：所有权。




# 4

## 所有权（Ownership）

![](img/bbd319a26287a2bfc6b979b7d4f184a4_90_0.png)

所有权（Ownership）是 Rust 最独特的特性，它使 Rust 能够无需垃圾回收器（garbage collector）即可提供内存安全保障。因此，理解 Rust 中所有权的工作机制至关重要。在本章中，我们将讨论所有权以及几个相关特性：借用（borrowing）、切片（slices）以及 Rust 如何在内存中布局数据。

### 什么是所有权？

Rust 的核心特性是*所有权*（ownership）。虽然这个特性本身容易解释，但它对该语言的其他部分产生了深远的影响。

所有程序在运行时都必须管理它们使用计算机内存的方式。一些语言使用垃圾回收（garbage collection），在程序运行过程中不断查找不再使用的内存；而在其他语言中，程序员必须显式地分配和释放内存。Rust 采用了一种第三种方法：通过一套所有权系统来管理内存，并有一套规则供编译器在编译时进行检查。这些所有权特性不会在你程序运行时拖慢速度。

由于所有权对许多程序员来说是一个新概念，因此需要一些时间才能习惯它。好消息是，随着你对 Rust 和所有权系统规则的经验越来越丰富，你将能够更自然地编写出既安全又高效的代码。坚持练下去！

当你理解所有权后，你将拥有理解使 Rust 独特的特性的坚实基础。在本章中，你将通过研究一些专注于一种非常常见的数据结构——字符串（strings）的示例来学习所有权。

### 栈（Stack）和堆（Heap）

在许多编程语言中，你不需要经常思考*栈*（stack）和*堆*（heap）。但在像 Rust 这样的系统编程语言中，一个值是在栈上还是在堆上，对语言的行为以及你为何必须做出某些决定有着更大的影响。本章稍后部分关于所有权的描述将与栈和堆相关联，因此这里先做一个简短的说明作为准备。

*栈*（stack）和*堆*（heap）都是你的代码在运行时可用的内存部分，但它们的结构方式不同。栈按照获取值的顺序存储值，并以相反的顺序移除这些值。这被称为*后进先出*（last in, first out）。想象一下一摞盘子：当你添加更多盘子时，你将它们放在堆的顶部；当你需要一个盘子时，你从顶部取走一个。从中间或底部添加或移除盘子就不那么好了！添加数据被称为*压栈*（pushing onto the stack），移除数据被称为*出栈*（popping off the stack）。

存储在*栈*（stack）上的所有数据必须具有*已知的、固定的大小*（known, fixed size）。如果在编译时大小未知或大小可能会改变的数据，则必须存储在*堆*（heap）上。*堆*（heap）的组织方式没那么有序：当你把数据放到*堆*（heap）上时，你请求一定量的空间。操作系统会在*堆*（heap）中找到一个足够大的*空位*（empty spot），将其标记为使用中，并返回一个*指针*（pointer），即该位置的地址。这个过程被称为*堆分配*（allocating on the heap），有时简称为*分配*（allocating）。向栈压入值不被视为分配。因为指针是已知大小的，所以你可以将指针存储在栈上，但当你想要实际数据时，你必须跟随指针。

想象你坐在餐厅里。当你进入时，你报上你小组的人数，工作人员会找到一个容纳所有人的空桌，并把你带到那里。如果你小组中的某人迟到，他们可以询问你坐在哪里来找到你。

向栈压入值比在堆上分配更快，因为操作系统永远不需要寻找存储新数据的位置；该位置总是在栈的顶部。相比之下，在堆上分配空间需要更多工作，因为操作系统首先必须找到一个足够大的空间来容纳数据，然后进行记录工作以为下一次分配做准备。

访问堆中的数据比访问栈中的数据慢，因为你需要跟随指针才能到达那里。现代处理器如果在内存中跳来跳去得少一些，速度会更快。继续这个类比，考虑一下餐厅服务员从多张桌子点餐的情况。在移动到下一张桌子之前先拿到一张桌子所有的点餐是最有效的。从 A 桌点餐，然后从 B 桌点餐，再从 A 桌点一次，再从 B 桌点一次，这个过程会慢得多。同理，如果处理器处理与其他数据（如栈上）相近的数据，而不是更远处的数据（如堆上），它的工作效率会更高。在堆上分配大量空间也可能需要时间。

当你的代码调用函数时，传入函数的值（包括可能指向堆上数据的指针）和函数的局部变量会被压入栈中。当函数结束时，这些值会被弹出栈。

追踪哪些代码部分正在使用堆上的哪些数据、最小化堆上的重复数据量以及清理堆上未使用的数据以免空间耗尽，这些都是所有权所解决的问题。一旦你理解了所有权，你就不需要经常思考栈和堆，但知道管理堆数据是所有权存在的原因，可以帮助你解释它为何是这样工作的。

### 所有权规则

首先，让我们看看所有权规则。在我们通过示例说明这些规则时，请记住这些规则：

- Rust 中的每个值都有一个被称为其*所有者*（owner）的变量。
- 同一时间只能有一个所有者。
- 当所有者离开作用域（scope）时，该值将被丢弃（dropped）。

### 变量的作用域

我们在第 2 章中已经走过一个 Rust 程序的例子。既然我们超越了基本语法，我们就不在示例中包含所有的 `fn main() {` 代码，所以如果你跟着做，你将不得不手动将以下示例放入 main 函数中。因此，我们的示例会更简洁一些，让我们关注细节而不是样板代码。

作为所有权的一个初步示例，我们将查看一些变量的*作用域*（scope）。*作用域*（scope）是程序内一个项目有效的范围。假设我们有一个看起来像这样的变量：

```rust
let s = "hello";
```

变量 *s* 引用一个字符串字面量，其中字符串的值被硬编码在我们程序的文本中。该变量从声明它的点开始有效，直到当前*作用域*（scope）的结束。Listing 4-1 中的注释说明了变量 *s* 有效的范围。

```rust
{
    let s = "hello";  // 从这一点开始 s 是有效的

    // 对 s 做一些事情
} // 现在这个作用域结束了，s 不再有效
```

*Listing 4-1：一个变量及其有效的范围*

换句话说，这里有两个重要的时间点：

- 当 *s* *进入作用域*（into scope）时，它是有效的。
- 它保持有效直到它*离开作用域*（out of scope）。

此时，作用域与变量何时有效的关系与其他编程语言类似。现在我们将在此基础上引入 *String* 类型。

### String 类型

为了说明所有权规则，我们需要一个比我们在第 36 页“数据类型”中涵盖的类型更复杂的数据类型。之前涵盖的类型都存储在*栈*（stack）上，并在它们的作用域结束时从栈上弹出，但我们希望查看存储在*堆*（heap）上的数据，并探索 Rust 如何知道何时清理这些数据。

我们将使用 *String* 作为这里的示例，并集中关注 *String* 与所有权相关的部分。这些方面也适用于标准库提供的其他复杂数据类型以及你创建的数据类型。我们将在第 8 章中更深入地讨论 *String*。

我们已经看过字符串字面量，其中字符串值被硬编码在我们的程序中。字符串字面量很方便，但它们并不适用于我们希望使用文本的每种情况。一个原因是它们是不可变的。另一个原因是，并非所有字符串值在我们编写代码时都是已知的：例如，如果我们想获取用户输入并存储它怎么办？对于这些情况，Rust 有第二种字符串类型，*String*。这种类型在堆上分配，因此能够存储在编译时对我们来说未知的文本量。你可以使用 `from` 函数从字符串字面量创建一个 *String*，如下所示：

```rust
let s = String::from("hello");
```




双冒号运算符（::）是一种运算符，它允许我们将这个特定的 `from` 函数置于 `String` 类型的命名空间之下，而不是使用类似 `string_from` 这样的名字。我们将在第 92 页的「方法语法」一节，以及第 115 页讨论使用模块进行命名空间划分时的「用于在模块树中引用项的路径」一节中，更详细地讨论这种语法。

这种字符串*可以*被修改：

```rust
let mut s = String::from("hello");

s.push_str(", world!"); // push_str() appends a literal to a String

println!("{}", s); // this will print `hello, world!`
```

那么，这里的区别是什么呢？为什么 String 可以被修改而字面值不行？区别在于这两种类型处理内存的方式。

### 内存与分配

对于字符串字面值来说，我们在编译时就知道其内容，因此文本被直接硬编码进最终的可执行文件中。这就是为什么字符串字面值既快速又高效。但这些特性只源于字符串字面值的不可变性。遗憾的是，对于每一段在编译时大小未知、并且在程序运行期间大小可能变化的文本，我们无法在二进制文件中放入一块内存。

使用 `String` 类型时，为了支持一段可变、可增长的文本，我们需要在堆上分配一块在编译时未知大小的内存来保存内容。这意味着：

-   内存必须在运行时向操作系统请求。
-   我们需要一种方式，在用完我们的 `String` 之后把这块内存归还给操作系统。

第一部分由我们完成：当我们调用 `String::from` 时，它的实现会请求它所需的内存。这在编程语言中基本上很普遍。

然而，第二部分则不同。在带有垃圾回收器（GC）的语言中，GC 会跟踪并清理不再被使用的内存，我们无需考虑它。而在没有 GC 的语言中，识别内存何时不再被使用并调用代码显式归还它（就像我们请求它时那样）是我们的责任。正确地做到这一点在历史上一直是一个困难的编程问题。如果我们忘记归还，就会浪费内存。如果我们过早归还，就会得到一个无效的变量。如果我们归还两次，那也是一个 bug。我们需要将恰好一次分配与恰好一次释放配对起来。

Rust 采取了不同的路径：当拥有内存的变量离开作用域时，内存会被自动归还。下面是清单 4-1 中作用域示例的一个版本，使用 `String` 而不是字符串字面值：

```rust
{
    let s = String::from("hello"); // s is valid from this point forward
    // do stuff with s
}
// this scope is now over, and s is no longer valid
```

存在一个自然的时机，我们可以把 `String` 所需的内存归还给操作系统：当 `s` 离开作用域时。当变量离开作用域时，Rust 会为我们调用一个特殊函数。这个函数叫做 `drop`，`String` 的作者可以在其中放入归还内存的代码。Rust 会在右花括号处自动调用 `drop`。

> **注意**
>
> *在 C++ 中，这种在项的生命周期结束时释放资源的模式有时被称为资源获取即初始化（RAII）。如果你使用过 RAII 模式，Rust 中的 `drop` 函数对你来说会很熟悉。*

这种模式对 Rust 代码的编写方式有着深远的影响。现在看起来可能很简单，但在更复杂的情况下，当我们希望多个变量使用我们在堆上分配的数据时，代码的行为可能会出乎意料。现在让我们来探讨其中一些情况。

### 变量与数据交互的方式：移动

在 Rust 中，多个变量可以以不同的方式与同一数据交互。让我们看一个清单 4-2 中使用整数的例子。

```rust
let x = 5;
let y = x;
```

*清单 4-2：将变量 x 的整数值赋给 y*

我们大概可以猜到这段代码在做什么：「将值 5 绑定到 `x`；然后复制 `x` 中的值并将其绑定到 `y`。」现在我们有两个变量 `x` 和 `y`，它们都等于 5。这确实就是正在发生的事情，因为整数是已知的、固定大小的简单值，这两个 5 值被压入栈中。

现在让我们看看 `String` 版本：

```rust
let s1 = String::from("hello");
let s2 = s1;
```

这看起来与前面的代码非常相似，所以我们可能会假设它的工作方式相同：也就是说，第二行会复制 `s1` 中的值并将其绑定到 `s2`。但实际发生的情况并非如此。

请查看图 4-1，了解 `String` 在底层发生了什么。一个 `String` 由三部分组成，显示在左侧：指向保存字符串内容的内存块的指针、一个长度和一个容量。这组数据存储在栈上。右侧是保存内容的堆内存。

长度是 `String` 的内容当前使用的内存字节数。容量是 `String` 从操作系统获得的内存总字节数。长度和容量之间的差值很重要，但在此上下文中并不重要，所以现在可以忽略容量。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_96_0.png)

当我们把 `s1` 赋给 `s2` 时，`String` 数据被复制，意味着我们复制了栈上的指针、长度和容量。我们不会复制指针所指向的堆上的数据。换句话说，内存中的数据表示如图 4-2 所示。

该表示*不*像图 4-3 那样，图 4-3 是如果 Rust 也复制堆数据时内存的样子。如果 Rust 这样做，那么当堆上的数据很大时，`s2 = s1` 操作在运行时性能方面可能会非常昂贵。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_96_1.png)

![](img/bbd319a26287a2bfc6b979b7d4f184a4_96_2.png)

前面我们说过，当变量离开作用域时，Rust 会自动调用 `drop` 函数并清理该变量的堆内存。但图 4-2 显示两个数据指针指向同一位置。这是一个问题：当 `s2` 和 `s1` 离开作用域时，它们都会尝试释放同一块内存。这被称为*双重释放*（double free）错误，是我们之前提到的内存安全 bug 之一。释放内存两次可能导致内存损坏，进而可能引发安全漏洞。

为了确保内存安全，Rust 在这种情况下还有一个额外的细节。Rust 不会尝试复制已分配的内存，而是认为 s1 不再有效，因此当 s1 离开作用域时，Rust 不需要释放任何东西。看看当你在创建 s2 之后尝试使用 s1 时会发生什么；它不会成功：

```rust
let s1 = String::from("hello");
let s2 = s1;

println!("{}, world!", s1);
```

你会得到类似这样的错误，因为 Rust 阻止你使用已失效的引用：

```
error[E0382]: use of moved value: `s1`
 --> src/main.rs:5:28
 |
 3 |     let s2 = s1;
   |         -- value moved here
 4 |
 5 |     println!("{}, world!", s1);
   |                       ^^^ value used here after move
 |
 = note: move occurs because `s1` has type `std::string::String`, which does not implement the `Copy` trait
```

如果你在使用其他语言时听说过浅拷贝和深拷贝这些术语，那么复制指针、长度和容量而不复制数据的概念听起来可能像是进行浅拷贝。但由于 Rust 还会使第一个变量失效，因此它被称为移动（move），而不是浅拷贝。在这个例子中，我们会说 s1 被移动到了 s2 中。所以实际发生的情况如图 4-4 所示。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_97_0.png)

图 4-4：s1 失效后的内存表示

这解决了我们的问题！只有 s2 有效，当它离开作用域时，只有它会释放内存，我们就完成了。

此外，这里还隐含着一个设计选择：Rust 永远不会自动创建你数据的「深」拷贝。因此，任何自动复制都可以假定在运行时性能方面开销很小。





## 变量与数据交互的方式：克隆

如果我们*确实*想要深拷贝 `String` 的堆数据，而不仅仅是栈数据，我们可以使用一种称为 `clone` 的通用方法。我们会在第 5 章讨论方法语法，但由于方法在许多编程语言中都是常见特性，你以前可能已经见过它们了。

下面是 `clone` 方法的一个示例：

```rust
let s1 = String::from("hello");
let s2 = s1.clone();

println!("s1 = {}, s2 = {}", s1, s2);
```

这段代码运行得很好，并且明确地产生了图 4-3 所示的行为，即堆数据*确实*被复制了。

当你看到对 `clone` 的调用时，你就知道有某些任意的代码正在被执行，而这些代码可能开销很大。它是一个视觉提示，表明正在发生一些不同的事情。

## 仅存于栈上的数据：Copy

还有一个我们尚未讨论的复杂情况。这段使用整数的代码（其中一部分在清单 4-2 中展示过）可以正常工作且是有效的：

```rust
let x = 5;
let y = x;

println!("x = {}, y = {}", x, y);
```

但这段代码似乎与我们刚才学到的内容相矛盾：我们没有调用 `clone`，但 *x* 仍然有效，并且没有被移动到 *y* 中。

原因在于，像整数这样在编译时大小已知的类型会完全存储在栈上，因此复制实际值的速度很快。这意味着，在创建变量 *y* 之后，我们没有理由阻止 *x* 继续有效。换句话说，这里深拷贝和浅拷贝之间没有区别，所以调用 `clone` 与通常的浅拷贝不会有什么不同，我们可以省略它。

Rust 有一个特殊的注解，称为 `Copy` trait，我们可以把它放在像整数这样存储在栈上的类型上（我们会在第 10 章更详细地讨论 trait）。如果一个类型具有 `Copy` trait，那么较旧的变量在赋值之后仍然可用。如果该类型或其任何部分实现了 `Drop` trait，Rust 就不允许我们用 `Copy` trait 来注解该类型。如果该类型在值离开作用域时需要发生某些特殊的事情，而我们又为该类型添加了 `Copy` 注解，那么我们就会得到一个*编译时错误*。要了解如何为你的类型添加 `Copy` 注解，请参阅附录 C。

那么哪些类型是 `Copy` 呢？你可以查阅给定类型的文档来确认，但一般来说，任何一组简单的标量值都可以是 Copy，而任何需要分配内存或是某种形式的资源的东西都不是 Copy。以下是一些是 Copy 的类型：

-   所有整数类型，例如 `u32`。
-   布尔类型 `bool`，其值为 `true` 和 `false`。
-   字符类型 `char`。
-   所有浮点数类型，例如 `f64`。
-   元组，如果它们只包含也是 Copy 的类型。例如，`(i32, i32)` 是 Copy，但 `(i32, String)` 不是。

## 所有权与函数

将值传递给函数的语义与将值赋给变量的语义类似。将变量传递给函数会像赋值一样发生移动或复制。清单 4-3 给出了一个示例，其中有一些注解显示了变量在何处进入和离开作用域。

**src/main.rs**

```rust
fn main() {
    let s = String::from("hello");  // s comes into scope

    takes_ownership(s);             // s's value moves into the function...
                                    // ... and so is no longer valid here

    let x = 5;                      // x comes into scope

    makes_copy(x);                  // x would move into the function,
                                    // but i32 is Copy, so it's okay to
                                    // still use x afterward

} // Here, x goes out of scope, then s. But because s's value was moved,
  // nothing special happens.

fn takes_ownership(some_string: String) { // some_string comes into scope
    println!("{}", some_string);
} // Here, some_string goes out of scope and `drop` is called. The backing
  // memory is freed.

fn makes_copy(some_integer: i32) { // some_integer comes into scope
    println!("{}", some_integer);
} // Here, some_integer goes out of scope. Nothing special happens.
```

**清单 4-3：带有所有权和作用域注解的函数**

如果我们试图在调用 `takes_ownership` 之后使用 `s`，Rust 会抛出编译时错误。这些静态检查可以保护我们免受错误之害。试着在 `main` 中添加使用 `s` 和 `x` 的代码，看看你在哪里可以使用它们，以及所有权规则在何处阻止你这样做。

## 返回值与作用域

返回值也可以转移所有权。清单 4-4 是一个示例，其注解与清单 4-3 中的类似。

**src/main.rs**

```rust
fn main() {
    let s1 = gives_ownership();           // gives_ownership moves its return
                                          // value into s1

    let s2 = String::from("hello");       // s2 comes into scope

    let s3 = takes_and_gives_back(s2);    // s2 is moved into
                                          // takes_and_gives_back, which also
                                          // moves its return value into s3
} // Here, s3 goes out of scope and is dropped. s2 goes out of scope but was
  // moved, so nothing happens. s1 goes out of scope and is dropped.

fn gives_ownership() -> String {          // gives_ownership will move its
                                          // return value into the function
                                          // that calls it

    let some_string = String::from("hello"); // some_string comes into scope

    some_string                           // some_string is returned and
                                          // moves out to the calling
                                          // function
}

// takes_and_gives_back will take a String and return one
fn takes_and_gives_back(a_string: String) -> String { // a_string comes into
                                                      // scope

    a_string // a_string is returned and moves out to the calling function
}
```

**清单 4-4：转移返回值的所有权**

变量的所有权每次都遵循相同的模式：将值赋给另一个变量会移动它。当一个包含堆上数据的变量离开作用域时，该值将被 drop 清理，除非数据已被移动并由另一个变量所拥有。

在每个函数中都先取得所有权再返回所有权有点繁琐。如果我们想让函数使用某个值但不取得所有权该怎么办？我们传入的任何东西，如果想再次使用就还需要被传回来，此外还有函数体产生的、我们可能也想返回的任何数据，这相当烦人。

可以使用元组返回多个值，如清单 4-5 所示。

**src/main.rs**

```rust
fn main() {
    let s1 = String::from("hello");

    let (s2, len) = calculate_length(s1);

    println!("The length of '{}' is {}.", s2, len);
}

fn calculate_length(s: String) -> (String, usize) {
    let length = s.len(); // len() returns the length of a String

    (s, length)
}
```

**清单 4-5：返回参数的所有权**

但对于一个本应很常见的概念来说，这太繁琐、太费事了。幸运的是，Rust 为这个概念提供了一个特性，称为引用（references）。

## 引用与借用

清单 4-5 中元组代码的问题在于，我们必须把 String 返回给调用函数，这样在调用 calculate_length 之后我们仍然可以使用该 String，因为 String 被移动到了 calculate_length 中。

下面是如何定义和使用一个 calculate_length 函数，它以对某个对象的引用作为参数，而不是取得该值的所有权：

**src/main.rs**

```rust
fn main() {
    let s1 = String::from("hello");

    let len = calculate_length(&s1);

    println!("The length of '{}' is {}.", s1, len);
}

fn calculate_length(s: &String) -> usize {
    s.len()
}
```

首先，注意变量声明和函数返回值中所有元组代码都不见了。其次，注意我们将 &s1 传入 calculate_length，而在其定义中，我们接受的是 &String 而不是 String。这些 & 符号是引用，它们允许你引用某个值而不取得其所有权。图 4-5 展示了一个示意图。

![图 4-5：&String s 指向 String s1 的示意图](img/bbd319a26287a2bfc6b979b7d4f184a4_101_0.png)

**注意** 使用 `&` 进行引用的反面是解引用，它通过解引用运算符 `*` 来完成。我们将在第 8 章看到解引用运算符的一些用法，并在第 15 章讨论解引用的细节。





让我们更仔细地看看这里的函数调用：

```rust
let s1 = String::from("hello");

let len = calculate_length(&s1);
```

`s1` 的 `&s1` 语法让我们创建一个*指向* s1 的值的引用，但并不拥有它。因为它不拥有这个值，所以当引用离开作用域时，它所指向的值不会被释放。

同样，函数的签名使用 `&` 来表示参数 s 的类型是一个引用。让我们添加一些解释性的注释：

```rust
fn calculate_length(s: &String) -> usize { // s is a reference to a String
    s.len()
} // Here, s goes out of scope. But because it does not have ownership of
  // what it refers to, nothing happens.
```

变量 s 有效的作用域与任何函数参数的作用域相同，但当它离开作用域时，我们不会释放引用所指向的内容，因为我们并不拥有它。当函数以引用作为参数而不是实际的值时，我们不需要返回值来归还所有权，因为我们从未拥有过所有权。

我们把以引用作为函数参数称为*借用*。就像在现实生活中一样，如果某人拥有某样东西，你可以从他们那里借用它。当你用完后，你必须把它还回去。

那么，如果我们试图修改我们借用的东西会发生什么？试试清单 4-6 中的代码。剧透警告：它行不通！

src/main.rs

```rust
fn main() {
    let s = String::from("hello");

    change(&s);
}

fn change(some_string: &String) {
    some_string.push_str(", world");
}
```

*清单 4-6：尝试修改一个借用的值*

下面是错误信息：

```text
error[E0596]: cannot borrow immutable borrowed content `*some_string` as
mutable
 --> error.rs:8:5
  |
7 | fn change(some_string: &String) {
  |                           ------- use `&mut String` here to make mutable
8 |     some_string.push_str(", world");
  |     ^^^^^^^^^^^ cannot borrow as mutable
```

正如变量默认是不可变的，引用也是如此。我们不允许修改我们拥有引用的东西。

## 可变引用

我们可以通过一个小小的调整来修复清单 4-6 代码中的错误：

```rust
// src/main.rs
fn main() {
    let mut s = String::from("hello");

    change(&mut s);
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}
```

首先，我们必须把 s 改成 mut。然后我们必须用 `&mut s` 创建一个可变引用，并用 `some_string: &mut String` 接受一个可变引用。

但可变引用有一个很大的限制：在特定的作用域内，对特定数据只能有一个可变引用。这段代码会失败：

```rust
// src/main.rs
let mut s = String::from("hello");

let r1 = &mut s;
let r2 = &mut s;

println!("{}, {}", r1, r2);
```

下面是错误信息：

```text
error[E0499]: cannot borrow `s` as mutable more than once at a time
 --> src/main.rs:5:14
  |
4 |     let r1 = &mut s;
  |              -------- first mutable borrow occurs here
5 |     let r2 = &mut s;
  |              ^^^^^^^^ second mutable borrow occurs here
6 |
7 |     println!("{}, {}", r1, r2);
  |                       -- first borrow later used here
```

这个限制允许修改，但是以一种非常受控的方式。这是 Rust 新手们会感到困难的地方，因为大多数语言允许你随时进行修改。

这个限制的好处是，Rust 可以在编译时防止数据竞争。*数据竞争*类似于竞态条件，当以下三种行为发生时就会出现：

-   两个或更多指针同时访问相同的数据。
-   至少有一个指针被用于写入数据。
-   没有使用任何机制来同步对数据的访问。

数据竞争会导致未定义行为，当你在运行时试图追踪它们时，可能很难诊断和修复；Rust 通过阻止这种问题的发生来避免它，因为它甚至不会编译带有数据竞争的代码！

一如既往，我们可以使用花括号来创建一个新的作用域，从而允许多个可变引用，只是不能是*同时*的：

```rust
let mut s = String::from("hello");

{
    let r1 = &mut s;
} // r1 goes out of scope here, so we can make a new reference with no
// problems.

let r2 = &mut s;
```

对于组合可变引用和不可变引用，也存在类似的规则。这段代码会导致一个错误：

```rust
let mut s = String::from("hello");

let r1 = &s; // no problem
let r2 = &s; // no problem
let r3 = &mut s; // BIG PROBLEM

println!("{}, {}, and {}", r1, r2, r3);
```

下面是错误信息：

```text
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
 --> src/main.rs:6:14
  |
4 |     let r1 = &s; // no problem
  |              -- immutable borrow occurs here
5 |     let r2 = &s; // no problem
6 |     let r3 = &mut s; // BIG PROBLEM
  |              ^^^^^^ mutable borrow occurs here
7 | 
8 |     println!("{}, {}, and {}", r1, r2, r3);
  |                                -- immutable borrow later used here
```

呼！当我们持有一个不可变引用时，我们*也*不能拥有一个可变引用。不可变引用的使用者不希望这些值突然在他们脚下发生变化！然而，多个不可变引用是可以的，因为任何只是读取数据的人都没有能力影响其他人对数据的读取。

即使这些错误有时会让人感到沮丧，请记住，这是 Rust 编译器在及早（在编译时而不是运行时）指出一个潜在的 bug，并向你准确地展示问题所在。这样你就不必去追查为什么你的数据不是你以为的那样了。

### 悬垂引用

在具有指针的语言中，很容易错误地创建一个悬垂指针，即指向可能已被分配给其他人的内存位置的指针，方法是在释放某些内存的同时保留指向该内存的指针。相比之下，在 Rust 中，编译器保证引用永远不会是悬垂引用：如果你有一个指向某些数据的引用，编译器将确保数据不会在该引用之前离开作用域。

让我们尝试创建一个悬垂引用，Rust 将通过编译时错误来阻止它：

src/main.rs

```rust
fn main() {
    let reference_to_nothing = dangle();
}

fn dangle() -> &String {
    let s = String::from("hello");

    &s
}
```

下面是错误信息：

```text
error[E0106]: missing lifetime specifier
 --> main.rs:5:16
  |
5 | fn dangle() -> &String {
  |                 ^ expected lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but there is
    no value for it to be borrowed from
  = help: consider giving it a 'static lifetime
```

这条错误信息提到了一个我们还没有介绍过的特性：生命周期。我们将在第 10 章中详细讨论生命周期。但是，如果你忽略关于生命周期的部分，这条信息确实包含了这段代码为什么有问题的关键：

> this function's return type contains a borrowed value, but there is
> no value for it to be borrowed from.

让我们更仔细地看看我们的悬垂代码在每个阶段究竟发生了什么：

src/main.rs

```rust
fn dangle() -> &String { // dangle returns a reference to a String

    let s = String::from("hello"); // s is a new String

    &s // we return a reference to the String, s
}
// Here, s goes out of scope, and is dropped. Its memory goes away.
// Dangle!
```

因为 `s` 是在 `dangle` 内部创建的，当 `dangle` 的代码执行完毕时，`s` 将被释放。但我们试图返回一个指向它的引用。这意味着这个引用将指向一个无效的 String。那可不行！Rust 不会让我们这样做。

这里的解决方案是直接返回 String：

src/main.rs

```rust
fn no_dangle() -> String {
    let s = String::from("hello");

    s
}
```

这样可以在没有任何问题的情况下工作。所有权被移出，没有任何东西被释放。

## 引用的规则

让我们回顾一下我们讨论过的关于引用的内容：

-   在任意给定时刻，你可以拥有以下两者之一，但不能同时拥有：一个可变引用*或*任意数量的不可变引用。
-   引用必须始终有效。

接下来，我们将看看另一种引用：切片。

## 切片类型

另一种没有所有权的数据类型是*切片*。切片让你可以引用集合中一段连续的元素序列，而不是整个集合。

这里有一个小小的编程问题：编写一个函数，它接受一个字符串并返回该字符串中找到的第一个单词。如果函数在字符串中没有找到空格，那么整个字符串必须是一个单词，因此应该返回整个字符串。

让我们思考一下这个函数的签名：

```rust
fn first_word(s: &String) -> ?
```




这个函数 first_word 有一个 &String 类型的参数。我们不想要所有权，所以这样没问题。但我们该返回什么？我们其实没有办法表示字符串的一部分。不过，我们可以返回单词结束处的索引。让我们试试这种方法，如清单 4-7 所示。

src/main.rs

```rust
fn first_word(s: &String) -> usize {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return i;
        }
    }

    s.len()
}
```

清单 4-7。first_word 函数返回一个指向 String 参数的字节索引值

由于我们需要逐个遍历 String 的元素并检查某个值是否为空格，我们将使用 as_bytes 方法把 String 转换为字节数组 ❶。接下来，我们使用 iter 方法创建一个遍历字节数组的迭代器 ❷。

我们将在第 13 章中更详细地讨论迭代器。现在，只需知道 iter 是一个返回集合中每个元素的方法，而 enumerate 会包装 iter 的结果，并改为将每个元素作为元组的一部分返回。enumerate 返回的元组的第一个元素是索引，第二个元素是指向该元素的引用。这比我们自己计算索引要方便一些。

由于 enumerate 方法返回一个元组，我们可以像 Rust 中其他地方一样使用模式来解构该元组。因此在 for 循环中，我们指定一个模式，其中 i 表示元组中的索引，&item 表示元组中的单个字节 ❸。因为我们从 .iter().enumerate() 得到的是元素的引用，所以我们在模式中使用 &。

在 for 循环内部，我们使用字节字面量语法 ❹ 搜索表示空格的字节。如果找到空格，我们就返回该位置。否则，我们使用 s.len() 返回字符串的长度 ❺。

现在我们有了找出字符串中第一个单词结束索引的方法，但有一个问题。我们单独返回一个 usize，但它只有在 &String 的上下文中才是一个有意义的数字。换句话说，因为它是与 String 分离的值，所以无法保证它在未来仍然有效。请考虑清单 4-8 中的程序，它使用了清单 4-7 中的 first_word 函数。

src/main.rs

```rust
fn main() {
    let mut s = String::from("hello world");

    let word = first_word(&s); // word will get the value 5

    s.clear(); // this empties the String, making it equal to ""

    // word still has the value 5 here, but there's no more string that
    // we could meaningfully use the value 5 with. word is now totally
    // invalid!
}
```

*清单 4-8：存储调用 first_word 函数的结果，然后更改 String 内容*

这个程序可以无错误地编译，如果我们在调用 s.clear() 之后使用 word，它也能编译。因为 word 与 s 的状态完全没有关联，所以 word 仍然包含值 5。我们可以将值 5 与变量 s 一起使用，尝试提取第一个单词，但这会是一个 bug，因为自从我们将 5 保存到 word 中以来，s 的内容已经发生了变化。

不得不担心 word 中的索引与 s 中的数据不同步，这既乏味又容易出错！如果我们编写一个 second_word 函数，管理这些索引会更加脆弱。它的签名必须如下所示：

```rust
fn second_word(s: &String) -> (usize, usize) {
```

现在我们正在跟踪一个起始索引和一个结束索引，并且我们有更多根据特定状态中的数据计算出来的值，但这些值与那种状态完全无关。现在我们有三个互不相关的变量四处游荡，需要保持同步。

幸运的是，Rust 有解决这个问题的方案：字符串切片。

### 字符串切片

字符串切片是对 String 一部分的引用，它看起来像这样：

```rust
let s = String::from("hello world");

let hello = &s[0..5];
❶ let world = &s[6..11];
```

这类似于获取对整个 String 的引用，但多了一个 [0..5] 部分。它不是对整个 String 的引用，而是对 String 一部分的引用。

我们可以通过指定 [starting_index..ending_index] 在方括号内使用范围来创建切片，其中 starting_index 是切片中的第一个位置，ending_index 是切片中最后一个位置再加一。在内部，切片数据结构存储起始位置和切片的长度，这对应于 ending_index 减去 starting_index。因此在 ❶ 处，world 将是一个切片，它包含指向 s 的第 7 个字节的指针，长度值为 5。

图 4-6 用图示展示了这一点。

| 名称 | 值 |
|---|---|
| ptr | — |
| len | 5 |
| capacity | 5 |

| 索引 | 值 |
|---|---|
| 0 | h |
| 1 | e |
| 2 | l |
| 3 | l |
| 4 | o |
| 5 |  |
| 6 | w |
| 7 | o |
| 8 | r |
| 9 | l |
| 10 | d |

图 4-6：字符串切片引用 String 的一部分

使用 Rust 的 .. 范围语法，如果你想从第一个索引（零）开始，可以省略两个点之前的值。换句话说，以下写法是等价的：

```
let s = String::from("hello");
let slice = &s[0..2];
let slice = &s[..2];
```

同理，如果你的切片包含 String 的最后一个字节，可以省略末尾的数字。这意味着以下写法是等价的：

```
let s = String::from("hello");
let len = s.len();
let slice = &s[3..len];
let slice = &s[3..];
```

你也可以省略两个值，以截取整个字符串的切片。因此以下写法是等价的：

```
let s = String::from("hello");
let len = s.len();
let slice = &s[0..len];
let slice = &s[..];
```

> **注意** 字符串切片范围索引必须出现在有效的 UTF-8 字符边界处。如果你尝试在多字节字符中间创建字符串切片，你的程序将因错误而退出。为了介绍字符串切片，本节只假设使用 ASCII；关于 UTF-8 处理的更全面讨论见第 137 页的“使用 String 存储 UTF-8 编码文本”。

考虑到所有这些信息，让我们重写 `first_word` 使其返回一个切片。表示“字符串切片”的类型写作 `&str`：

src/main.rs

```rust
fn first_word(s: &String) -> &str {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }

    &s[..]
}
```

我们像清单 4-7 中那样，通过查找空格的第一次出现，以相同的方式获取单词结束的索引。当我们找到空格时，我们使用字符串的开始和空格的索引作为起始和结束索引，返回一个字符串切片。

现在，当我们调用 `first_word` 时，我们会得到一个与底层数据绑定的单个值。该值由一个指向字符串的指针和一个长度组成。我们不能再将第一个单词的索引与空字符串一起使用。切片使这种 bug 不可能发生，并让我们更早地知道代码有问题。使用 `first_word` 的切片版本会抛出编译时错误：

现在我们有一个直接的 API，它更难以弄错，因为编译器会确保对 `String` 的引用保持有效。还记得清单 4-8 程序中的 bug 吗？当时我们获取了第一个单词结束的索引，但随后清空了字符串，使我们的索引无效？那段代码在逻辑上是不正确的，但没有显示任何直接错误。如果我们继续尝试将第一个单词的索引与空字符串一起使用，问题稍后会显现出来。切片使这种 bug 不可能发生，并让我们更早地知道代码有问题。使用 `first_word` 的切片版本会抛出编译时错误：

src/main.rs

```rust
fn main() {
    let mut s = String::from("hello world");

    let word = first_word(&s);

    s.clear(); // error!

    println!("the first word is: {}", word);
}
```

以下是编译器错误：

```text
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
 --> src/main.rs:18:5
  |
16 |     let word = first_word(&s);
   |                ---- immutable borrow occurs here
17 |
18 |     s.clear(); // error!
   |     ^^^^^^^ mutable borrow occurs here
19 |
20 |     println!("the first word is: {}", word);
   |                                       ---- immutable borrow later used here
```

回想借用规则，如果我们要对某个东西拥有不可变引用，就不能同时获取可变引用。因为 clear 需要截断 String，它会尝试获取可变引用，而这会失败。Rust 不仅使我们的 API 更易于使用，还在编译时消除了一整类错误！

### 字符串字面量是切片

回想我们曾讨论过字符串字面量存储在二进制文件中。现在我们知道切片了，可以正确理解字符串字面量：

```rust
let s = "Hello, world!";
```

这里 `s` 的类型是 `&str`：它是一个指向二进制文件中特定位置的切片。这也是为什么字符串字面量是不可变的；`&str` 是不可变引用。

### 字符串切片作为参数

知道你可以对字面量和 `String` 值进行切片，这促使我们对 `first_word` 做出一项改进，那就是它的签名：

```rust
fn first_word(s: &String) -> &str {
```

更有经验的 Rust 程序员会改为编写清单 4-9 中所示的签名，因为它允许我们对 `String` 和 `&str` 值都使用同一个函数。

```rust
fn first_word(s: &str) -> &str {
```

*清单 4-9：通过使用字符串切片作为 `s` 参数的类型来改进 `first_word` 函数*




如果我们有一个字符串切片，可以直接传递它。如果我们有一个 String，可以传递整个 String 的切片。定义一个接受字符串切片而不是 String 引用的函数，可以让我们的 API 更加通用和有用，而且不会丢失任何功能：

```rust
// src/main.rs
fn main() {
    let my_string = String::from("hello world");

    // first_word works on slices of `String`s
    let word = first_word(&my_string[..]);

    let my_string_literal = "hello world";

    // first_word works on slices of string literals
    let word = first_word(&my_string_literal[..]);

    // Because string literals *are* string slices already,
    // this works too, without the slice syntax!
    let word = first_word(my_string_literal);
}
```

### 其他切片

字符串切片，正如你可能想象的那样，是字符串专用的。但还有一种更通用的切片类型。考虑这个数组：

```rust
let a = [1, 2, 3, 4, 5];
```

正如我们可能想要引用字符串的一部分一样，我们也可能想要引用数组的一部分。我们可以这样做：

```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];
```

这个切片的类型是 `&[i32]`。它的工作方式与字符串切片相同，通过存储对第一个元素的引用和一个长度。你会将这种切片用于各种其他集合。我们会在第 8 章讨论向量时详细讨论这些集合。

## 总结

所有权、借用和切片的概念确保 Rust 程序在编译时内存安全。Rust 语言让你像其他系统编程语言一样控制内存的使用，但当数据的所有者离开作用域时，所有者会自动清理该数据，这意味着你不必编写和调试额外的代码来获得这种控制。

所有权影响 Rust 的许多其他部分的工作方式，所以我们会在本书的其余部分进一步讨论这些概念。让我们继续第 5 章，看看如何将数据片段组合在结构体中。

# 第 5 章

# 使用结构体组织相关数据

![](img/bbd319a26287a2bfc6b979b7d4f184a4_114_0.png)

*结构体*（struct），或称*结构*，是一种自定义数据类型，让你可以将多个相关的值命名并打包在一起，组成一个有意义的分组。如果你熟悉面向对象语言，*结构体*就像对象的数据属性。在本章中，我们将比较元组与结构体，演示如何使用结构体，并讨论如何定义方法和关联函数来指定与结构体数据相关的行为。结构体和枚举（在第 6 章中讨论）是在程序领域中创建新类型的构建块，以充分利用 Rust 的编译时类型检查。

### 定义和实例化结构体

结构体类似于第 3 章中讨论的元组。与元组一样，结构体的各个部分可以是不同的类型。与元组不同的是，你会为每个数据片段命名，这样值代表什么就一目了然。由于有了这些名称，结构体比元组更灵活：你不必依赖数据的顺序来指定或访问实例的值。

要定义结构体，我们输入关键字 struct 并为整个结构体命名。结构体的名称应该描述被组合在一起的数据片段的意义。然后，在花括号内，我们定义数据片段的名称和类型，我们称之为字段。例如，清单 5-1 展示了一个存储用户账户信息的结构体。

```rust
struct User {
    username: String,
    email: String,
    sign_in_count: u64,
    active: bool,
}
```

*清单 5-1：User 结构体定义*

在定义结构体之后要使用它，我们通过为每个字段指定具体的值来创建该结构体的实例。我们通过写出结构体的名称，然后添加包含 key: value 对的花括号来创建实例，其中键是字段的名称，值是我们要存储在这些字段中的数据。我们不必按照在结构体中声明它们的相同顺序来指定字段。换句话说，结构体定义就像该类型的一个通用模板，实例用特定的数据填充该模板，从而创建该类型的值。例如，我们可以像清单 5-2 中那样声明一个特定的用户。

```rust
let user1 = User {
    email: String::from("someone@example.com"),
    username: String::from("someusername123"),
    active: true,
    sign_in_count: 1,
};
```

*清单 5-2：创建 User 结构体的实例*

要从结构体中获取特定的值，我们可以使用点表示法。如果我们只想要这个用户的电子邮件地址，我们可以在任何想使用这个值的地方使用 user1.email。如果实例是可变的，我们可以使用点表示法并赋值给特定字段来更改值。清单 5-3 展示了如何更改可变 User 实例中 email 字段的值。

```rust
let mut user1 = User {
    email: String::from("someone@example.com"),
    username: String::from("someusername123"),
    active: true,
    sign_in_count: 1,
};

user1.email = String::from("anotheremail@example.com");
```

*清单 5-3：更改 User 实例中 email 字段的值*

注意，整个实例必须是可变的；Rust 不允许我们只将某些字段标记为可变。与任何表达式一样，我们可以将结构体的新实例作为函数体中的最后一个表达式来构造，从而隐式返回该新实例。

```rust
fn build_user(email: String, username: String) -> User {
    User {
        email: email,
        username: username,
        active: true,
        sign_in_count: 1,
    }
}
```

*清单 5-4：一个接受 email 和 username 并返回 User 实例的 build_user 函数*

将函数参数命名为与结构体字段相同的名称是合理的，但必须重复 email 和 username 字段名和变量有点繁琐。如果结构体有更多字段，重复每个名称会更加烦人。幸运的是，有一种方便的简写！

### 当变量和字段具有相同名称时使用字段初始化简写

因为在清单 5-4 中参数名和结构体字段名完全相同，我们可以使用字段初始化简写语法来重写 `build_user`，使其行为完全相同，但不再重复 `email` 和 `username`，如清单 5-5 所示。

```rust
fn build_user(email: String, username: String) -> User {
    User {
        email,
        username,
        active: true,
        sign_in_count: 1,
    }
}
```

*清单 5-5：一个使用字段初始化简写的 build_user 函数，因为 email 和 username 参数与结构体字段同名*

在这里，我们正在创建 `User` 结构体的一个新实例，它有一个名为 `email` 的字段。我们想把 `email` 字段的值设置为 `build_user` 函数中 `email` 参数的值。因为 `email` 字段和 `email` 参数具有相同的名称，我们只需要写 `email`，而不是 `email: email`。

## 使用结构体更新语法从其他实例创建实例

创建一个使用旧实例的大部分值但更改一些值的结构体新实例通常很有用。你将使用**结构体更新语法**来做到这一点。

首先，清单 5–6 展示了我们如何在不使用更新语法的情况下在 `user2` 中创建新的用户实例。我们为 `email` 和 `username` 设置了新值，但其他情况下使用我们在清单 5–2 中创建的 `user1` 的相同值。

```rust
let user2 = User {
    email: String::from("another@example.com"),
    username: String::from("anotherusername567"),
    active: user1.active,
    sign_in_count: user1.sign_in_count,
};
```

*清单 5–6：使用 user1 的一些值创建新的 User 实例*

使用**结构体更新语法**，我们可以用更少的代码达到相同的效果，如清单 5–7 所示。语法 `..` 指定未明确设置的其余字段应与给定实例中的字段具有相同的值。

```rust
let user2 = User {
    email: String::from("another@example.com"),
    username: String::from("anotherusername567"),
    ..user1
};
```

*清单 5–7：使用结构体更新语法为 User 实例设置新的 email 和 username 值，但使用 user1 变量中实例字段的其他值*

清单 5–7 中的代码还在 `user2` 中创建了一个实例，它的 `email` 和 `username` 值不同，但 `active` 和 `sign_in_count` 字段的值与 `user1` 相同。

## 使用没有命名字段的元组结构体创建不同类型

你还可以定义看起来类似于元组的结构体，称为*元组结构体*。元组结构体具有结构体名称提供的额外含义，但其字段没有关联的名称；相反，它们只有字段的类型。当你想要给整个元组命名，并使该元组与其他元组成为不同的类型，而像常规结构体那样为每个字段命名会显得冗长或多余时，元组结构体很有用。

要定义元组结构体，以 `struct` 关键字和结构体名称开头，后跟元组中的类型。例如，以下是两个名为 `Color` 和 `Point` 的元组结构体的定义和用法：

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

let black = Color(0, 0, 0);
let origin = Point(0, 0, 0);
```





请注意，黑色（black）和原色（origin）的值是不同类型，因为它们是不同元组结构体的实例。你定义的每个结构体都是其自身的类型，即使结构体内的字段类型相同。例如，一个接受 `Color` 类型参数的函数不能接受 `Point` 作为参数，尽管这两种类型都由三个 `i32` 值组成。除此之外，元组结构体的实例表现得像元组：你可以将它们解构为各个部分，可以使用点号（`.`）后跟索引来访问单个值，等等。

### 没有字段的单元类似结构体

你也可以定义没有任何字段的结构体！这些被称为单元类似结构体，因为它们的行为类似于 `()`，即单元类型。单元类似结构体在需要为某种类型实现 trait 但不想在该类型本身中存储任何数据的情况下非常有用。我们将在第 10 章讨论 trait。

### 结构体数据的所有权

在列表 5-1 中的 `User` 结构体定义中，我们使用拥有所有权（owned）的 `String` 类型，而不是 `&str` 字符串切片类型。这是一种有意的选择，因为我们希望该结构体的实例拥有其所有数据，并且该数据在整个结构体有效期间保持有效。

结构体也可以存储指向其他对象所拥有数据的引用，但要做到这一点需要使用生命周期（lifetimes），这是我们将要在第 10 章讨论的一个 Rust 特性。生命周期确保结构体引用的数据在结构体存在期间是有效的。假设你尝试在不指定生命周期的情况下在结构体中存储引用，如下所示，这是行不通的：

```rust
struct User {
    username: &str,
    email: &str,
    sign_in_count: u64,
    active: bool,
}

fn main() {
    let user1 = User {
        email: "someone@example.com",
        username: "someusername123",
        active: true,
        sign_in_count: 1,
    };
}
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_118_0.png)

编译器会抱怨它需要生命周期说明符：

```text
error[E0106]: missing lifetime specifier
 --> 
2 |     username: &str,
  |               ^ expected lifetime parameter

error[E0106]: missing lifetime specifier
 --> 
3 |     email: &str,
  |            ^ expected lifetime parameter
```

在第 10 章中，我们将讨论如何修复这些错误，以便你可以在结构体中存储引用，但在此时，我们将使用像 `String` 这样的拥有所有权的类型而不是像 `&str` 这样的引用来修复此类错误。

### 使用结构体示例程序

为了了解我们可能想使用结构体的时机，让我们编写一个计算矩形面积的程序。我们将从单个变量开始，然后重构程序，直到我们改用结构体。

让我们使用 Cargo 创建一个名为 *rectangles* 的新二进制项目，它接受以像素为单位的矩形宽度和高度，并计算矩形的面积。列表 5-8 展示了一个简短的程序，其中一种方式可以在项目的 *src/main.rs* 中完全做到这一点。

`src/main.rs`

```
fn main() {
    let width1 = 30;
    let height1 = 50;

    println!(
        "The area of the rectangle is {} square pixels.",
        area(width1, height1)
    );
}

fn area(width: u32, height: u32) -> u32 {
    width * height
}
```

*列表 5-8：通过单独的宽度和高度变量指定并计算矩形面积*

现在，使用 `cargo run` 运行此程序：

```
The area of the rectangle is 1500 square pixels.
```

尽管列表 5-8 有效，并通过用每个维度调用 `area` 函数得出了矩形的面积，但我们还可以做得更好。宽度和高度彼此相关，因为它们共同描述一个矩形。

这段代码的问题在 `area` 的签名中显而易见：

```
fn area(width: u32, height: u32) -> u32 {
```

`area` 函数本应计算一个矩形的面积，但我们编写的函数有两个参数。参数是相关的，但我们的程序中没有任何地方表达这一点。将宽度和高度组合在一起会更易读且更易于管理。我们已经在第 40 页的“元组类型”部分讨论过一种可能的方法：使用元组。

### 使用元组进行重构

列表 5-9 展示了使用元组的程序的另一版本。

```
src/main.rs
fn main() {
    let rect1 = (30, 50);

    println!(
        "The area of the rectangle is {} square pixels.",
        area(rect1)
    );
}

fn area(dimensions: (u32, u32)) -> u32 {
    dimensions.0 * dimensions.1
}
```

列表 5-9：使用元组指定矩形的宽度和高度

在某种程度上，这个程序更好。元组让我们增加了一些结构，我们现在只传递一个参数。但在另一个方面，这个版本不太清晰：元组不为其元素命名，因此由于我们必须索引元组的部分，我们的计算变得更加令人困惑。

如果我们在面积计算中混淆了宽度和高度，没关系，但如果我们想在屏幕上绘制矩形，那就很重要了！我们必须记住宽度是元组索引 0，高度是元组索引 1。如果其他人处理这段代码，他们也需要弄清楚这一点并保持这种理解。由于我们没有在代码中传达数据含义，因此很容易忘记或混淆这些值并导致错误。

### 使用结构体重构：添加更多含义

我们使用结构体通过标记数据来添加含义。我们可以将我们使用的元组转换为一个具有整体名称和部分名称的数据类型，如列表 5-10 所示。

```rust
❶ struct Rectangle {
    ❷ width: u32,
    height: u32,
}

fn main() {
    ❸ let rect1 = Rectangle { width: 30, height: 50 };

    println!(
        "The area of the rectangle is {} square pixels.",
        ❻ area(&rect1)
    );
}

❹ fn area(rectangle: &Rectangle) -> u32 {
    ❺ rectangle.width * rectangle.height
}
```

*列表 5-10：定义 Rectangle 结构体*

在这里，我们定义了一个名为 Rectangle 的结构体 ❶。在花括号内，我们将字段定义为 `width` 和 `height`，两者的类型都是 `u32` ❷。然后在 `main` 中，我们创建了一个特定的 `Rectangle` 实例，其宽度为 30，高度为 50 ❸。

我们的 `area` 函数现在用一个参数定义，我们将其命名为 `rectangle`，其类型是 `Rectangle` 结构体实例的不可变借用 ❹。正如在第 4 章中提到的，我们要借用结构体而不是获取其所有权。这样，`main` 保留其所有权并可以继续使用 `rect1`，这就是我们在函数签名和调用函数时使用 `&` 的原因。

`area` 函数访问 `Rectangle` 实例的 `width` 和 `height` 字段 ❺。我们现在的 `area` 函数签名准确表达了我们的意思：使用其 `width` 和 `height` 字段计算 `Rectangle` 的面积。这传达了宽度和高度彼此相关，并给出了描述性的名称，而不是使用元组索引值 0 和 1。这对清晰度是一个提升。

### 通过派生 trait 添加有用的功能

在调试程序时，能够打印 `Rectangle` 的实例并查看其所有字段的值将会很棒。列表 5-11 尝试像我们在前几章中使用的那样使用 `println!` 宏。然而，这行不通。

```rust
// src/main.rs
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect1 = Rectangle { width: 30, height: 50 };
    println!("rect1 is {}", rect1);
}
```

*列表 5-11：尝试打印 Rectangle 实例*

当我们运行这段代码时，我们得到一个错误，其核心信息如下：

```text
error[E0277]: `Rectangle` doesn't implement `std::fmt::Display`
```

`println!` 宏可以进行许多类型的格式化，默认情况下，花括号告诉 `println!` 使用称为 `Display` 的格式：旨在直接供最终用户消费的输出。我们到目前为止看到的基本类型默认实现 `Display`，因为只有一种你希望向用户显示 1 或任何其他基本类型的方式。但对于结构体，`println!` 应该如何格式化输出不太清楚，因为有更多的显示可能性：你是否想要逗号？你是否想要打印花括号？是否应该显示所有字段？由于这种模棱两可，Rust 不会猜测我们的意图，结构体没有提供 `Display` 的实现。

如果我们继续阅读错误，我们会发现这个有用的提示：

```text
= help: the trait `std::fmt::Display` is not implemented for `Rectangle`
= note: in format strings you may be able to use `{:?}` (or {:#?} for pretty-print) instead
```

让我们试试吧！`println!` 宏调用现在将看起来像 `println!("{:?}", rect1);`。在花括号内放入说明符 `:?` 告诉 `println!` 我们想使用一种称为 `Debug` 的输出格式。`Debug` trait 使我们能够以开发人员有用的方式打印我们的结构体，以便在调试代码时可以看到其值。

用此更改运行代码。糟糕！我们仍然得到一个错误：

```text
error[E0277]: `Rectangle` doesn't implement `std::fmt::Debug`
```

但再次，编译器给我们一个有用的提示：

```text
= help: the trait `std::fmt::Debug` is not implemented for `Rectangle`
= note: add `#[derive(Debug)]` or manually implement `std::fmt::Debug`
```

Rust 确实包含打印调试信息的功能，但我们必须显式选择启用该功能才能使它可用于我们的结构体。为此，我们在结构体定义之前添加注释 `#[derive(Debug)]`，如列表 5-12 所示。

`src/main.rs`

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
```





## 方法语法

方法与函数类似：它们使用 `fn` 关键字和名称声明，可以拥有参数和返回值，并且包含一些在从其他地方调用时运行的代码。然而，方法与函数不同之处在于，它们定义在结构体（或枚举或 trait 对象，我们分别在第 6 章和第 17 章介绍）的上下文中，并且它们的第一个参数始终是 `self`，它表示调用该方法的结构体实例。

## 定义方法

让我们把以 Rectangle 实例作为参数的 area 函数改一改，改为在 Rectangle 结构体上定义一个 area 方法，如清单 5-13 所示。

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

❶ impl Rectangle {
    ❷ fn area(&self) -> u32 {
        self.width * self.height
    }
}

fn main() {
    let rect1 = Rectangle { width: 30, height: 50 };

    println!(
        "The area of the rectangle is {} square pixels.",
        ❸ rect1.area()
    );
}
```

*清单 5-13：在 Rectangle 结构体上定义 area 方法*

为了在 Rectangle 的上下文中定义该函数，我们开始一个 impl（实现）块 ❶。然后我们将 area 函数移到 impl 花括号内 ❷，并在签名以及函数体中的每一处将第一个（在本例中也是唯一）参数改为 self。在 main 中，我们之前调用 area 函数并将 rect1 作为参数传入，现在可以改为使用方法语法在 Rectangle 实例上调用 area 方法 ❸。方法语法跟在实例后面：我们添加一个点，然后是方法名、括号以及任何参数。

在 area 的签名中，我们使用 &self 而不是 rectangle: &Rectangle，因为由于该方法位于 impl Rectangle 上下文中，Rust 知道 self 的类型是 Rectangle。注意，我们仍然需要在 self 前使用 &，就像我们在 &Rectangle 中所做的那样。方法可以获取 self 的所有权、像这里一样不可变地借用 self，或可变地借用 self，就像它们可以获取任何其他参数一样。

我们在这里选择 &self 的原因与我们在函数版本中使用 &Rectangle 的原因相同：我们不想获取所有权，我们只想读取结构体中的数据，而不是写入它。如果我们想作为方法行为的一部分更改调用该方法所在的实例，我们会将 &mut self 用作第一个参数。使用方法并仅使用 self 作为第一个参数来获取实例所有权的情况很少见；这种技术通常用于方法将 self 转换为其他内容，并且你希望在转换后阻止调用者使用原始实例的情况。

使用方法而不是函数的主要好处，除了使用方法语法以及不必在每个方法的签名中重复 self 的类型之外，还在于组织性。我们将可以对某个类型的实例执行的所有操作放在一个 `impl` 块中，而不是让将来使用我们代码的人在库的各处搜索 `Rectangle` 的功能。

## -> 运算符在哪里？

在 C 和 C++ 中，调用方法使用两种不同的运算符：如果你直接对对象调用方法，使用 `.` 运算符；如果你对指向对象的指针调用方法并且需要先解引用该指针，则使用 `->` 运算符。换句话说，如果 `object` 是一个指针，`object->something()` 类似于 `(*object).something()`。

Rust 没有与 `->` 运算符等效的东西；相反，Rust 有一个称为自动引用和自动解引用的特性。调用方法是 Rust 中少数具有此行为的地方之一。

它的工作原理如下：当你使用 `object.something()` 调用方法时，Rust 会自动添加 `&`、`&mut` 或 `*`，以便 `object` 匹配方法的签名。换句话说，以下两者是相同的：

```rust
p1.distance(&p2);
(&p1).distance(&p2);
```

第一个看起来干净得多。这种自动引用行为之所以有效，是因为方法有一个明确的接收者——`self` 的类型。给定接收者和方法名，Rust 可以确定性地判断该方法是在读取（`self`）、修改（`&mut self`）还是消耗（`self`）。Rust 使方法接收者的借用隐式化这一事实，是使所有权在实践中符合人体工程学的重要部分。

## 具有更多参数的方法

让我们通过在 `Rectangle` 结构体上实现第二个方法来练习使用方法。这一次，我们希望 `Rectangle` 的一个实例接受另一个 `Rectangle` 实例，如果第二个 `Rectangle` 可以完全放入 `self` 中，则返回 `true`；否则应返回 `false`。也就是说，一旦我们定义了 `can_hold` 方法，我们就希望能够编写清单 5-14 所示的程序。

`src/main.rs`

```rust
fn main() {
    let rect1 = Rectangle { width: 30, height: 50 };
    let rect2 = Rectangle { width: 10, height: 40 };
    let rect3 = Rectangle { width: 60, height: 45 };

    println!("Can rect1 hold rect2? {}", rect1.can_hold(&rect2));
    println!("Can rect1 hold rect3? {}", rect1.can_hold(&rect3));
}
```

*清单 5-14：使用尚未编写的 `can_hold` 方法*

预期输出将如下所示，因为 rect2 的两个维度都小于 rect1 的维度，但 rect3 比 rect1 更宽：

```text
Can rect1 hold rect2? true
Can rect1 hold rect3? false
```

我们知道我们想定义一个方法，因此它将位于 impl Rectangle 块内。方法名将是 can_hold，它将接受另一个 Rectangle 的不可变借用作为参数。我们可以通过查看调用该方法的代码来判断参数的类型：rect1.can_hold(&rect2) 传入 rect2，这是对 rect2（一个 Rectangle 实例）的不可变借用。这是合理的，因为我们只需要读取 rect2（而不是写入，这意味着我们需要可变借用），并且我们希望 main 保留 rect2 的所有权，以便在调用 can_hold 方法后再次使用它。can_hold 的返回值将是一个布尔值，实现将检查 self 的宽度和高度是否分别都大于另一个 Rectangle 的宽度和高度。让我们将新的 can_hold 方法添加到清单 5-13 中的 impl 块中，如清单 5-15 所示。

`src/main.rs`

```rust
impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}
```

*清单 5-15：在 Rectangle 上实现 can_hold 方法，该方法接受另一个 Rectangle 实例作为参数*

当我们使用清单 5-14 中的 main 函数运行此代码时，我们将得到所需的输出。方法可以接受多个参数，我们将这些参数添加到签名中 self 参数之后，这些参数的工作方式与函数中的参数相同。

## 关联函数

impl 块的另一个有用特性是，我们可以在 impl 块中定义不接受 self 作为参数的函数。这些函数称为关联函数，因为它们与结构体相关联。它们仍然是函数，而不是方法，因为它们没有可以处理的结构体实例。你已经使用过 String::from 关联函数。

关联函数通常用于构造函数，它将返回结构体的新实例。例如，我们可以提供一个关联



function that would have one dimension parameter and use that as both width and height, thus making it easier to create a square Rectangle rather than having to specify the same value twice:

```rust
impl Rectangle {
    fn square(size: u32) -> Rectangle {
        Rectangle { width: size, height: size }
    }
}
```

要调用这个关联函数，我们使用结构体名称加 `::` 语法；`let sq = Rectangle::square(3);` 就是一个例子。这个函数由结构体进行命名空间限定：`::` 语法既用于关联函数，也用于模块创建的命名空间。我们将在第 7 章中讨论模块。

## 多个 impl 块

每个结构体都允许拥有多个 `impl` 块。例如，清单 5-15 与清单 5-16 中所示的代码等价，后者将每个方法放在其自己的 `impl` 块中。

```rust
impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

impl Rectangle {
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}
```

> *清单 5-16：使用多个 impl 块重写清单 5-15*

在这里没有理由将这些方法拆分到多个 `impl` 块中，但这是有效的语法。我们将在第 10 章中看到多个 `impl` 块有用的情形，届时我们会讨论泛型和 trait。

## 总结

结构体让你能够创建对你的领域有意义的自定义类型。通过使用结构体，你可以将相关的数据片段彼此关联起来，并为每个片段命名，从而使代码清晰易懂。方法让你能够指定结构体实例所具有的行为，而关联函数让你能够在没有实例可用的情况下，为特定于结构体的功能建立命名空间。

但结构体并不是创建自定义类型的唯一方式：让我们转向 Rust 的枚举特性，为你的工具箱再添加一种工具。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_128_0.png)

# 枚举与模式匹配

![](img/bbd319a26287a2bfc6b979b7d4f184a4_128_1.png)

在本章中，我们将看看*枚举*，也称为*枚举*。枚举允许你通过列举其可能的值来定义一种类型。首先，我们将定义并使用一个枚举，以展示枚举如何将含义与数据一起编码。接下来，我们将探索一个特别有用的枚举，称为 `Option`，它表示一个值可以是某个东西，也可以是空。然后，我们将看看 `match` 表达式中的模式匹配如何让你轻松地为枚举的不同值运行不同的代码。最后，我们将介绍 `if let` 构造，这是你在代码中处理枚举时可用的另一种方便而简洁的惯用法。

枚举是许多语言中的特性，但它们的能力因语言而异。Rust 的枚举与函数式语言（如 F#、OCaml 和 Haskell）中的*代数数据类型*最为相似。

## 定义枚举

让我们看一个可能想用代码表达的场景，并看看为什么在这种情况下枚举比结构体更有用、更合适。假设我们需要处理 IP 地址。目前，IP 地址使用两个主要标准：第四版和第六版。这些是我们的程序会遇到的 IP 地址仅有的可能性：我们可以 _枚举_ 所有可能的值，这就是“枚举”这个名字的由来。

任何 IP 地址都可以是第四版地址或第六版地址，但不能同时是两者。IP 地址的这一属性使得枚举数据结构很合适，因为枚举值只能是其中一个变体。第四版和第六版地址在本质上仍然是 IP 地址，因此当代码处理适用于任何类型 IP 地址的情况时，应将它们视为同一类型。

我们可以通过定义一个 `IPAddrKind` 枚举并列出 IP 地址可能的种类（V4 和 V6）来在代码中表达这一概念。这些被称为该枚举的 _变体_：

```rust
enum IPAddrKind {
    V4,
    V6,
}
```

`IPAddrKind` 现在是一个自定义数据类型，我们可以在代码的其他地方使用它。

## 枚举值

我们可以像这样创建 `IPAddrKind` 两个变体中的每一个的实例：

```rust
let four = IPAddrKind::V4;
let six = IPAddrKind::V6;
```

请注意，枚举的变体在其标识符下进行了命名空间限定，我们使用双冒号将两者分开。这样做有用的原因是，现在 `IPAddrKind::V4` 和 `IPAddrKind::V6` 都是同一类型：`IPAddrKind`。然后，例如，我们可以定义一个接受任意 `IPAddrKind` 的函数：

```rust
fn route(ip_kind: IPAddrKind) { }
```

我们可以用任一变体调用这个函数：

```rust
route(IPAddrKind::V4);
route(IPAddrKind::V6);
```

使用枚举还有更多优势。进一步思考我们的 IP 地址类型，目前我们没有办法存储实际的 IP 地址 `data`；我们只知道它是什么 `kind`。鉴于你刚刚在第 5 章学习了结构体，你可能会像清单 6-1 中所示那样解决这个问题。

```rust
enum IpAddrKind {
    V4,
    V6,
}

struct IpAddr {
    kind: IpAddrKind,
    address: String,
}

let home = IpAddr {
    kind: IpAddrKind::V4,
    address: String::from("127.0.0.1"),
};

let loopback = IpAddr {
    kind: IpAddrKind::V6,
    address: String::from("::1"),
};
```

*清单 6-1：使用结构体存储 IP 地址的数据和 `IpAddrKind` 变体*

在这里，我们定义了一个结构体 `IpAddr` ⓞ，它有两个字段：一个 `kind` 字段 ⓟ，类型为 `IpAddrKind`（我们之前定义的枚举 ⓑ），以及一个地址字段 ①，类型为 `String`。我们有两个此结构体的实例。第一个 `home` ⓥ 的 `kind` 值为 `IpAddrKind::V4`，关联的地址数据为 `127.0.0.1`。第二个实例 `loopback` ⓦ 的 `kind` 值是 `IpAddrKind` 的另一个变体 `V6`，并关联地址 `::1`。我们使用结构体将 `kind` 和 `address` 值捆绑在一起，所以现在变体与值相关联。

我们可以通过将数据直接放入每个枚举变体，使用仅一个枚举（而不是结构体中的枚举）以更简洁的方式表示相同的概念。这个新的 `IpAddr` 枚举定义表明，`V4` 和 `V6` 变体都将具有关联的 `String` 值：

```rust
enum IpAddr {
    V4(String),
    V6(String),
}

let home = IpAddr::V4(String::from("127.0.0.1"));
let loopback = IpAddr::V6(String::from("::1"));
```

我们直接将数据附加到枚举的每个变体上，因此不需要额外的结构体。

使用枚举而不是结构体还有另一个优势：每个变体可以具有不同类型和数量的关联数据。第四版类型的 IP 地址总是有四个数字组件，其值在 0 到 255 之间。如果我们想将 `V4` 地址存储为四个 `u8` 值，但仍然将 `V6` 地址表示为一个 `String` 值，使用结构体就无法做到。枚举可以轻松处理这种情况。

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

let home = IpAddr::V4(127, 0, 0, 1);
let loopback = IpAddr::V6(String::from("::1"));
```

我们已经展示了多种定义数据结构来存储第四版和第六版 IP 地址的方法。然而，事实证明，想要存储 IP 地址并编码它们属于哪种类型是如此常见，以至于标准库有一个我们可以使用的定义！让我们看看标准库如何定义 `IpAddr`：它拥有与我们定义和使用的一模一样的枚举和变体，但它将地址数据以两个不同结构体的形式嵌入到变体中，并且每个变体的定义方式不同：

```rust
struct Ipv4Addr {
    // --snip--
}

struct Ipv6Addr {
    // --snip--
}

enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

这段代码说明，你可以在枚举变体中放入任何类型的数据：例如字符串、数值类型或结构体。你甚至可以包含另一个枚举！此外，标准库类型通常并不比你可能想出的方案复杂多少。

请注意，尽管标准库包含 `IpAddr` 的定义，我们仍然可以创建并使用我们自己的定义而不冲突，因为我们还没有将标准库的定义引入我们的作用域。我们将在第 7 章中更详细地讨论将类型引入作用域。

让我们看看清单 6-2 中的另一个枚举示例：这个枚举在其变体中嵌入了各种各样的类型。

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}
```

*清单 6-2：一个 `Message` 枚举，其变体各自存储不同数量和类型的值*




该枚举有四个变体，且类型各不相同：

- Quit 没有关联任何数据。
- Move 内部包含一个匿名结构体。
- Write 包含一个 String。
- ChangeColor 包含三个 i32 值。

定义类似清单 6-2 中所示变体的枚举，与定义不同种类的结构体定义类似，区别在于枚举不使用 struct 关键字，并且所有变体都被分组在 Message 类型之下。以下结构体可以持有与上述枚举变体相同的数据：

```rust
struct QuitMessage; // unit struct
struct MoveMessage {
    x: i32,
    y: i32,
}
struct WriteMessage(String); // tuple struct
struct ChangeColorMessage(i32, i32, i32); // tuple struct
```

但如果我们使用这些各自具有自身类型的不同结构体，我们就不能像使用清单 6-2 中定义的 Message 枚举那样方便地定义一个函数来接受这些消息中的任何一种。Message 枚举是单一类型。

枚举和结构体之间还有另一个相似之处：就像我们可以使用 impl 在结构体上定义方法一样，我们也可以为枚举定义方法。以下是我们可以在 Message 枚举上定义的一个名为 call 的方法：

```rust
impl Message {
    fn call(&self) {
        ❶ // 方法体将在此处定义
    }
}

❶ let m = Message::Write(String::from("hello"));
m.call();
```

方法体将使用 self 来获取调用该方法时的值。在这个例子中，我们创建了一个变量 m ❶，其值为 Message::Write(String::from("hello"))，当 m.call() 运行时，这就是 call 方法 ❶ 体中的 self 所对应的值。

让我们看看标准库中的另一个非常常见且有用的枚举：Option。

## Option 枚举及其相对于 Null 值的优势

在前一节中，我们研究了如何使用 IpAddr 枚举利用 Rust 的类型系统向程序编码比数据更多的信息。本节探讨 Option 的个案研究，这是由标准库定义的另一个枚举。Option 类型在许多地方被使用，因为它编码了这样一种非常常见的场景：一个值可以是某个东西，也可以什么都不是。在类型系统中表达这一概念意味着编译器可以检查你是否处理了所有应处理的案例；这种功能可以防止其他编程语言中极其常见的错误。

编程语言设计通常被考虑为包含哪些功能，但你排除的功能也很重要。Rust 没有许多其他语言所具有的 null（空值）功能。Null 是一个表示该处没有值的值。在具有 null 的语言中，变量始终处于两种状态之一：null 或非 null。

在其 2009 年的演讲“Null References: The Billion Dollar Mistake”（空引用：价值十亿美元的错误）中，null 的发明者 Tony Hoare 这样说道：

> 我称其为我的十亿美元错误。那时，我正在为一门面向对象语言设计第一个全面的引用类型系统。我的目标是确保引用的所有使用都是绝对安全的，并由编译器自动进行检查。但我无法抗拒放入一个空引用的诱惑，仅仅因为它非常容易实现。这导致了无数的错误、漏洞和系统崩溃，在过去四十年中可能造成了十亿美元的痛苦和损害。

null 值的问题在于，如果你试图将 null 值作为非 null 值使用，你会得到某种错误。由于这种 null 或非 null 的属性是普遍的，因此极易犯这类错误。

然而，null 试图表达的概念仍然很有用：null 是一个由于某种原因当前无效或缺失的值。

问题不在于概念本身，而在于特定的实现方式。因此，Rust 没有 null，但它确实有一个可以编码值存在或缺失概念的枚举。这个枚举是 Option<T>，标准库将其定义如下：

```rust
enum Option<T> {
    Some(T),
    None,
}
```

Option<T> 枚举非常有用，它甚至包含在预导入（prelude）中；你不需要显式将其引入作用域。此外，它的变体也是如此：你可以直接使用 Some 和 None，而不需要 Option:: 前缀。Option<T> 枚举仍然只是一个普通的枚举，Some(T) 和 None 仍然是 Option<T> 类型的变体。

<T> 语法是 Rust 的一个特性，我们还没有讨论过。它是一个泛型类型参数，我们将在第 10 章中更详细地介绍泛型。目前，你只需要知道 <T> 意味着 Option 枚举的 Some 变体可以持有任意类型的一个数据片段。这里有一些使用 Option 值来持有数字类型和字符串类型的示例：

```rust
let some_number = Some(5);
let some_string = Some("a string");

let absent_number: Option<i32> = None;
```

如果我们使用 None 而不是 Some，我们需要告诉 Rust 我们拥有的 Option<T> 是什么类型，因为编译器无法仅通过查看 None 值来推断 Some 变体将持有的类型。

当我们有一个 Some 值时，我们知道值存在，并且该值包含在 Some 内部。当我们有一个 None 值时，从某种意义上说，它与 null 意味着相同的事情：我们没有有效的值。那么，拥有 Option<T> 为什么比拥有 null 更好呢？

简而言之，因为 Option<T> 和 T（其中 T 可以是任何类型）是不同的类型，编译器不允许我们将 Option<T> 值当作绝对有效的值来使用。例如，以下代码无法编译，因为它试图将一个 i8 与一个 Option<i8> 相加：

```rust
let x: i8 = 5;
let y: Option<i8> = Some(5);

let sum = x + y;
```

如果我们运行此代码，我们会得到类似以下的错误消息：

```text
error[E0277]: the trait bound `i8: std::ops::Add<std::option::Option<i8>>` is not satisfied
  -->
5 | let sum = x + y;
  | ^ no implementation for `i8 + std::option::Option<i8>`
```

这很强烈！实际上，这条错误消息意味着 Rust 不知道如何将 i8 和 Option<i8> 相加，因为它们是不同类型的。当我们在 Rust 中拥有一个像 i8 这样的类型的值时，编译器将确保我们始终拥有一个有效的值。我们可以放心地继续，而无需在使用该值之前检查 null。只有当我们拥有一个 Option<i8>（或我们正在处理的任何其他类型的值）时，我们才需要担心可能没有值的情况，并且编译器会确保我们在使用该值之前处理了这种情况。

换句话说，你必须先将 Option<T> 转换为 T，然后才能对其执行 T 的操作。通常，这有助于捕获与 null 相关的最常见的问题之一：假设某事物不是 null，而它实际上是 null。

不必担心错误地假设非 null 值有助于你对代码更有信心。为了拥有一个可能为 null 的值，你必须通过将该值的类型设置为 Option<T> 来显式选择加入。然后，当你使用该值时，你必须显式处理值为 null 的情况。在值的类型不是 Option<T> 的任何地方，你可以安全地假设该值不是 null。这是 Rust 的一个刻意设计决策，旨在限制 null 的普遍性并提高 Rust 代码的安全性。

那么，当你拥有一个 Option<T> 类型的值时，你如何从 Some 变体中获取 T 值以便使用该值？Option<T> 枚举有许多在多种情况下有用的方法；你可以在其文档中查看它们。熟悉 Option<T> 上的方法将对你在 Rust 的旅程中极其有用。

通常，为了使用 Option<T> 值，你需要编写能处理每个变体的代码。你需要一段代码仅在拥有 Some(T) 值时运行，并且这段代码允许使用内部的 T。如果你拥有 None 值，你需要另一段代码运行，并且该代码没有可用的 T 值。match 表达式是一种控制流构造，当与枚举一起使用时，它做的就是根据枚举的哪个变体来运行不同的代码，并且该代码可以使用匹配值内部的数据。

## match 控制流操作符

Rust 拥有一个极其强大的控制流操作符，称为 match，它允许你将值与一系列模式进行比较，然后根据哪个模式匹配来执行代码。模式可以由字面值、变量名、通配符和许多其他东西组成；第 18 章涵盖了所有不同种类的模式及其作用。match 的强大之处在于模式的表达能力以及编译器确认所有可能的情况都已得到处理的事实。

可以将 match 表达式想象成一台硬币分拣机：硬币沿着带有不同大小孔洞的轨道滑动，每个硬币穿过它遇到的第一个能容纳它的孔洞。同样，值通过 match 中的每个模式，在值“适合”的第一个模式中，值落入相关的代码块中以便在执行期间使用。

因为我们刚才提到了硬币，让我们将它们作为使用 match 的示例！我们可以编写一个函数，该函数可以接受一枚未知的美国硬币，并以类似计数机的方式确定它是哪种硬币并返回其分币值，如清单 6-3 所示。

```rust
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter,
}
```


```rust
fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        ① Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}
```

Listing 6-3: 一个枚举和一个匹配表达式，其中该表达式的模式是枚举的各个变体

让我们详细剖析 `value_in_cents` 函数中的 match 表达式。首先，我们列出 `match` 关键字，其后跟一个表达式，在本例中即为值 `coin` ②。这看起来与 `if` 语句中使用的表达式非常相似，但有一个很大的区别：使用 `if` 时，表达式必须返回布尔值，而在这里，它可以是任何类型。本例中 `coin` 的类型是我们定义在 ① 处的 `Coin` 枚举。接下来是匹配分支。匹配分支由两部分组成：一个模式和一段代码。这里的第一个分支的模式是值 `Coin::Penny`，然后是 `=>` 运算符，用于分隔模式和要运行的代码 ③。本例中的代码仅仅是值 1。每个值之间用逗号与下一个值分隔。当 match 表达式执行时，它会按顺序将结果值与每个分支的模式进行比较。如果某个模式与值匹配，则执行与该模式关联的代码。如果该模式不匹配该值，则执行继续到下一个分支，就像在硬币分类机中一样。我们可以拥有任意数量的分支：在 Listing 6-3 中，我们的 match 有四个分支。与每个分支关联的代码是一个表达式，匹配分支中表达式的结果值就是整个 match 表达式返回的值。如果匹配分支的代码很短（如 Listing 6-3 中每个分支仅返回一个值的情况），通常不使用花括号。如果你想在一个匹配分支中运行多行代码，可以使用花括号。例如，以下代码每次以 `Coin::Penny` 调用该方法时会打印“Lucky penny!”，但仍然返回代码块的最后一个值 1：

```rust
fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => {
            println!("Lucky penny!");
            1
        }
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}
```

## 绑定到值的模式

match 分支的另一个有用特性是它们可以绑定到匹配模式中的值的各个部分。这就是我们如何从枚举变体中提取值的方法。

作为一个例子，让我们修改我们的一个枚举变体，使其内部包含数据。从 1999 年到 2008 年，美国为 50 个州中的每一个铸造了带有不同图案的州州际四分之一美元硬币（quarter）。没有其他硬币拥有州州际图案，因此只有四分之一美元硬币拥有这种额外的价值。我们可以通过将 `Quarter` 变体修改为包含一个存储在其中的 `UsState` 值来向我们的枚举添加此信息，我们已在 Listing 6-4 中完成了此操作。

```rust
#[derive(Debug)] // 以便我们可以稍后检查该州
enum UsState {
    Alabama,
    Alaska,
    // --snip--
}

enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter(UsState),
}
```

Listing 6-4: 一个 `Coin` 枚举，其中 `Quarter` 变体还持有一个 `UsState` 值

让我们想象一下，我们的一个朋友正在尝试收集所有 50 个州的四分之一美元硬币。当我们在按硬币类型分拣零钱时，我们还会喊出每个四分之一美元硬币所属州的名称，以便如果是我们朋友没有的，他们可以将其添加到他们的收藏中。

在此代码的 match 表达式中，我们在匹配 `Coin::Quarter` 变体值的模式中添加了名为 `state` 的变量。当 `Coin::Quarter` 匹配时，`state` 变量将绑定到该四分之一美元硬币所属州的值。然后我们可以在该分支的代码中使用 `state`，如下所示：

```rust
fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter(state) => {
            println!("State quarter from {:?}", state);
            25
        },
    }
}
```

如果我们调用 `value_in_cents(Coin::Quarter(UsState::Alaska))`，那么 `coin` 将是 `Coin::Quarter(UsState::Alaska)`。当我们将该值与每个匹配分支进行比较时，直到达到 `Coin::Quarter(state)` 时它们都不匹配。此时，`state` 的绑定将是值 `UsState::Alaska`。然后我们可以将 `println!` 表达式中该绑定，从而从 `Quarter` 的 `Coin` 枚举变体中提取出内部的州值。

### 使用 Option<T> 进行匹配

在上一节中，当使用 `Option<T>` 时，我们想要从 `Some` 情况中提取内部的 `T` 值；我们也可以使用 match 来处理 `Option<T>`，就像我们处理 `Coin` 枚举那样！我们要比较的不是硬币，而是 `Option<T>` 的变体，但 match 表达式的工作方式保持不变。

假设我们要编写一个函数，它接收一个 `Option<i32>`，如果内部有值，则将该值加 1。如果内部没有值，函数应返回 `None` 值，并且不尝试执行任何操作。

多亏了 match，编写这个函数非常容易，并且将类似于 Listing 6-5。

```rust
fn plus_one(x: Option<i32>) -> Option<i32> {
    match x {
        None => None,
        Some(i) => Some(i + 1),
    }
}

let five = Some(5);
let six = plus_one(five); ①
let none = plus_one(None); ②
```

Listing 6-5: 一个在 `Option<i32>` 上使用 match 表达式的函数

让我们更详细地检查 `plus_one` 的第一次执行。当我们调用 `plus_one(five)` ①时，`plus_one` 主体中的变量 `x` 将具有值 `Some(5)`。然后我们将其与每个匹配分支进行比较。

`Some(5)` 值不匹配模式 `None` ①，因此我们继续到下一个分支。`Some(5)` 匹配 `Some(i)` ②吗？是的，它匹配！我们有相同的变体。`i` 绑定到 `Some` 中包含的值，因此 `i` 取值 5。然后执行匹配分支中的代码，因此我们将 `i` 的值加 1，并创建一个内部为总和 6 的新 `Some` 值。

现在让我们考虑 Listing 6-5 中 `plus_one` 的第二次调用，此时 `x` 是 `None` ②。我们进入 match 并与第一个分支 ① 进行比较。

它匹配了！没有值可以相加，因此程序停止并返回 `=>` 右侧的 `None` 值。因为第一个分支匹配了，所以不再比较其他分支。

结合 match 和枚举在许多情况下都很有用。你将在 Rust 代码中经常看到这种模式：与枚举进行 match，将变量绑定到内部数据，然后基于它执行代码。起初这有点棘手，但一旦你习惯了，你会希望所有语言都有它。它始终深受用户喜爱。

## 匹配是完备的

关于 `match`，我们需要讨论另一个方面。考虑我们的 `plus_one` 函数这个有 bug 且无法编译的版本：

```rust
fn plus_one(x: Option<i32>) -> Option<i32> {
    match x {
        Some(i) => Some(i + 1),
    }
}
```

我们没有处理 `None` 情况，因此这段代码将导致 bug。幸运的是，这是一个 Rust 知道如何捕获的 bug。如果我们尝试编译这段代码，我们会得到这个错误：

```text
error[E0004]: non-exhaustive patterns: `None` not covered
 -->
6 |     match x {
  |         ^ pattern `None` not covered
```

Rust 知道我们没有涵盖每一种可能的情况，甚至知道我们忘记了哪个模式！Rust 中的匹配是*完备的*（exhaustive）：为了使代码有效，我们必须穷尽每一种可能性。特别是在 `Option<T>` 的情况下，当 Rust 阻止我们忘记显式处理 `None` 情况时，它保护我们不去假设我们在可能拥有 `null` 时拥有值，从而避免我们之前讨论过的十亿美元错误。

## _ 占位符

Rust 还有一个模式，当我们不想列出所有可能值时可以使用。例如，`u8` 可以拥有 `0` 到 `255` 的有效值。如果我们只关心值 `1, 3, 5` 和 `7`，我们不想被迫列出从 `0, 2, 4, 6, 8, 9` 一直到 `255` 的所有值。幸运的是，我们不必这样做：我们可以使用特殊模式 _ 代替：

```rust
let some_u8_value = 0u8;
match some_u8_value {
    1 => println!("one"),
    3 => println!("three"),
    5 => println!("five"),
    7 => println!("seven"),
    _ => (),
}
```

_ 模式将匹配任何值。通过将 _ 放在其他分支之后，_ 将匹配之前未指定的所有可能情况。`()`


只是单元值，因此在 `_` 情况下不会发生任何事。因此，我们可以说，对于我们在 `_` 占位符之前未列出的所有可能值，我们想什么都不做。

然而，在只关心*一个*情况的情形中，match 表达式可能有点冗长。对于这种情况，Rust 提供了 `if let`。

### 使用 if let 的简洁控制流

`if let` 语法让你将 `if` 和 `let` 结合成一种更不冗长的方式，来处理匹配一个模式的值，同时忽略其余值。考虑清单 6-6 中的程序，它匹配一个 `Option<u8>` 值，但只希望在值为 `3` 时执行代码。

```rust
let some_u8_value = Some(0u8);
match some_u8_value {
    Some(3) => println!("three"),
    _ => (),
}
```

**清单 6-6：一个只关心在值为 `Some(3)` 时执行代码的 match**

我们想对 `Some(3)` 匹配做一些事情，但对任何其他 `Some<u8>` 值或 `None` 值什么都不做。为了满足 match 表达式，我们在只处理一个变体之后不得不添加 `_ => ()`，这是大量需要添加的样板代码。

相反，我们可以使用 `if let` 以更短的方式编写这段代码。以下代码的行为与清单 6-6 中的 match 相同：

```rust
if let Some(3) = some_u8_value {
    println!("three");
}
```

`if let` 语法接受一个模式和一个由等号分隔的表达式。它的工作方式与 `match` 相同，其中表达式被提供给 `match`，模式是它的第一个分支。

使用 `if let` 意味着更少的键入、更少的缩进和更少的样板代码。然而，你会失去 `match` 所强制执行的穷尽检查。在 `match` 和 `if let` 之间进行选择取决于你在特定情况下正在做什么，以及获得简洁性是否适合作为失去穷尽检查的权衡。

换句话说，你可以将 `if let` 视为一种语法糖，它相当于一个 `match`：当值匹配一个模式时运行代码，然后忽略所有其他值。

我们可以在 `if let` 中包含一个 `else`。与 `else` 一起的代码块，与等价于 `if let` 和 `else` 的 `match` 表达式中 `_` 情况所带的代码块相同。回想清单 6-4 中的 Coin 枚举定义，其中 Quarter 变体还持有一个 UsState 值。如果我们想统计看到的所有非 25 美分硬币，同时宣布 25 美分硬币的州，我们可以使用这样的 match 表达式：

```rust
let mut count = 0;
match coin {
    Coin::Quarter(state) => println!("State quarter from {:?}!", state),
    _ => count += 1,
}
```

或者我们可以使用这样的 if let 和 else 表达式：

```rust
let mut count = 0;
if let Coin::Quarter(state) = coin {
    println!("State quarter from {:?}!", state);
} else {
    count += 1;
}
```

如果你的程序中有一些逻辑过于冗长，无法使用 match 表达，请记住 if let 也在你的 Rust 工具箱中。

## 摘要

我们现在已经介绍了如何使用枚举创建自定义类型，这些类型可以是枚举值集合中的一个。我们展示了标准库的 Option<T> 类型如何帮助你利用类型系统防止错误。当枚举值内部包含数据时，你可以使用 match 或 if let 来提取并使用这些值，具体取决于你需要处理多少种情况。

你的 Rust 程序现在可以使用结构体和枚举来表达你所在领域中的概念。创建要在 API 中使用的自定义类型可确保类型安全：编译器会确保你的函数只获得每个函数所期望的类型的值。

为了向用户提供一个组织良好、易于使用且只准确暴露用户所需内容的 API，我们现在转向 Rust 的模块。

# 7

# 使用包、crate 和模块管理不断成长的项目

![](img/bbd319a26287a2bfc6b979b7d4f184a4_142_0.png)

当你编写大型程序时，组织代码将变得重要，因为在脑中跟踪整个程序将变得不可能。通过对相关功能进行分组，并将具有不同特性的代码分开，你将明确在哪里可以找到实现特定功能的代码，以及该去哪里更改功能的运作方式。

到目前为止，我们编写的程序都位于一个文件中的一个模块中。随着项目增长，你可以通过将代码拆分为多个模块、再拆分为多个文件来组织代码。一个包可以包含多个二进制 crate，并可选地包含一个库 crate。随着包的增长，你可以将部分代码提取到成为外部依赖的独立 crate 中。本章涵盖所有这些技术。对于由一组相互关联、共同演进的包组成的超大型项目，Cargo 提供了工作区，我们将在第 303 页的“Cargo 工作区”中介绍。

除了对功能进行分组之外，封装实现细节还能让你在高层次上复用代码：一旦你实现了一个操作，其他代码就可以通过该代码的公共接口调用它，而无需了解实现是如何工作的。你编写代码的方式定义了哪些部分对其他代码公开以供使用，以及哪些部分是你保留更改权利的私有实现细节。这是限制你必须在脑中保留的细节数量的另一种方式。

一个相关概念是*作用域*：编写代码所处的嵌套上下文具有一组被定义为“在作用域内”的名称。在读取、编写和编译代码时，程序员和编译器需要知道某个特定位置上的特定名称是指变量、函数、结构体、枚举、模块、常量还是其他项，以及该项的含义。你可以创建作用域，并更改哪些名称在作用域内或不在作用域内。你不能在同一作用域中拥有两个同名项；有工具可用于解决名称冲突。

Rust 有许多特性可让你管理代码的组织，包括哪些细节被暴露、哪些细节是私有的，以及程序中每个作用域内有哪些名称。这些特性有时统称为*模块系统*，包括：

-   **包** 一种 Cargo 特性，让你可以构建、测试和共享 crate
-   **crate** 一棵模块树，生成库或可执行文件
-   **模块和 use** 让你控制路径的组织、作用域和可见性
-   **路径** 一种为项命名的方式，例如结构体、函数或模块

在本章中，我们将介绍所有这些特性，讨论它们如何交互，并解释如何使用它们来管理作用域。到本章结束时，你应该对模块系统有扎实的理解，并能够像专业人士一样使用作用域！

## 包和 crate

我们将介绍模块系统的前几个部分是包和 crate。crate 是二进制或库。*crate 根*是一个源文件，Rust 编译器从它开始，并且它构成 crate 的根模块（我们将在第 113 页的“定义模块以控制作用域和可见性”中深入解释模块）。*包*是一个或多个提供一组功能的 crate。包包含一个 `Cargo.toml` 文件，描述如何构建这些 crate。

有几条规则决定包可以包含什么。一个包*必须*包含零个或一个库 crate，不能更多。它可以包含任意多个二进制 crate，但必须至少包含一个 crate（库或二进制）。

让我们逐步了解创建包时会发生什么。首先，我们输入命令 cargo new：

```
$ cargo new my-project
 Created binary (application) `my-project` package
 $ ls
 my-project
 Cargo.toml
 src
 $ ls my-project/src
 main.rs
```

当我们输入命令时，Cargo 创建了一个 Cargo.toml 文件，给了我们一个包。查看 Cargo.toml 的内容，没有提到 src/main.rs，因为 Cargo 遵循一个约定：src/main.rs 是与包同名的二进制 crate 的 crate 根。同样，Cargo 知道如果包目录包含 src/lib.rs，则该包包含一个与包同名的库 crate，并且 src/lib.rs 是它的 crate 根。Cargo 将 crate 根文件传递给 rustc 以构建库或二进制。

这里，我们有一个只包含 src/main.rs 的包，这意味着它只包含一个名为 my-project 的二进制 crate。如果一个包包含 src/main.rs 和 src/lib.rs，它有两个 crate：一个库和一个二进制，两者都与包同名。通过将文件放入 src/bin 目录，一个包可以拥有多个二进制 crate：每个文件都将是一个单独的二进制 crate。

crate 会将相关功能分组到一个作用域中，以便该功能易于在多个项目之间共享。例如，我们在第 19 页“生成秘密数字”中使用的 rand crate 提供了生成随机数的功能。我们可以通过将 rand crate 引入项目的作用域，在自己的项目中使用该功能。rand crate 提供的所有功能都可以通过 crate 的名称 rand 访问。

将 crate 的功能保留在它自己的作用域中，可以明确特定功能是在我们的 crate 中定义还是在 rand crate 中定义，并防止潜在冲突。例如，rand crate 提供了一个名为 Rng 的 trait。我们也可以在自己的 crate 中定义一个名为 Rng 的结构体。因为 crate 的功能在其自己的作用域中进行了命名空间隔离，所以当我们添加 rand 作为依赖时，编译器不会混淆名称 Rng 指的是什么。在我们的 crate 中，它指的是我们定义的结构体 Rng。我们将通过 rand::Rng 访问来自 rand crate 的 Rng trait。

让我们继续讨论模块系统！

# 定义模块以控制作用域和可见性

在本节中，我们将讨论模块以及模块系统的其他部分，即允许你为项命名的路径、将路径引入作用域的 use 关键字，以及使项公开的 pub 关键字。我们还将讨论 as 关键字、外部包和 glob 运算符。现在，让我们专注于模块！




*模块*允许我们将代码组织到一个 crate 中的组中，以提高可读性和便于重用。模块还控制着项的*隐私*，即项是否可以被外部代码使用（*公开*），还是内部实现细节且不可供外部使用（*私有*）。

作为一个例子，让我们编写一个库 crate，提供餐厅的功能。我们将定义函数的签名，但让函数体保持为空，以便专注于代码的组织方式，而不是实际在代码中实现一个餐厅。

在餐饮行业中，餐厅的一些部分被称为*前台*，而其他部分则被称为*后台*。前台是顾客所在的位置；这里是迎宾员安排顾客入座、服务员点餐和收款，以及调酒师制作饮品的地方。后台则是厨师和帮厨在厨房工作的地方，洗碗工在那里清理，经理则处理行政事务。

为了像真实餐厅那样组织我们的 crate，我们可以将函数组织到嵌套的模块中。通过运行 `cargo new --lib restaurant` 创建一个名为 restaurant 的新库；然后将列表 7-1 中的代码放入 `src/lib.rs` 以定义一些模块和函数签名。

```rust
// src/lib.rs
mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}

        fn seat_at_table() {}
    }

    mod serving {
        fn take_order() {}

        fn serve_order() {}

        fn take_payment() {}
    }
}
```

列表 7-1：一个包含其他模块的 *front_of_house* 模块，这些模块随后又包含函数

我们通过以 `mod` 关键字开头来定义一个模块，然后指定模块的名称（在本例中为 `front_of_house`），并用花括号括住模块的主体。在模块内部，我们可以有其他模块，就像本例中的 `hosting` 和 `serving` 模块一样。模块还可以包含其他项的定义，例如结构体、枚举、常量、特质——或者如列表 7-1 所示的函数。

通过使用模块，我们可以将相关的定义组合在一起，并命名它们相关的理由。使用此代码的程序员将更容易找到他们想要使用的定义，因为他们可以基于组来导航代码，而不是阅读所有定义。向此代码添加新功能的程序员将知道将代码放在哪里以保持程序的整洁。

之前，我们提到 `src/main.rs` 和 `src/lib.rs` 被称为 crate 根。它们名称的原因是，这两个文件中的任何一个的内容构成了 crate 模块结构根部的一个名为 `crate` 的模块，被称为_模块树_。

列表 7-2 显示了列表 7-1 中结构的模块树。

```
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

列表 7-2：列表 7-1 中代码的模块树

此树显示一些模块嵌套在彼此内部（例如，hosting 嵌套在 front_of_house 内部）。此树还显示一些模块互为_兄弟_，意味着它们定义在同一个模块中（hosting 和 serving 都定义在 front_of_house 内部）。继续家庭比喻，如果模块 A 包含在模块 B 内部，我们说模块 A 是模块 B 的_子模块_，而模块 B 是模块 A 的_父模块_。请注意，整个模块树都根植于隐式名为 `crate` 的模块之下。

模块树可能会让你想起计算机上的文件系统目录树；这是一个非常贴切的比较！就像文件系统目录一样，你使用模块来组织代码。就像目录中的文件一样，我们需要一种方式来找到我们的模块。

## 引用模块树中项的路径

为了向 Rust 显示在模块树中查找项的位置，我们使用路径的方式与我们在文件系统导航中使用路径的方式相同。如果我们想调用一个函数，我们需要知道它的路径。

路径可以有两种形式：

- 绝对路径从 crate 根开始，通过 crate 名称或字面量 `crate`。
- 相对路径从当前模块开始，使用 `self`、`super` 或当前模块中的标识符。

绝对路径和相对路径后面都跟随一个或多个由双冒号（`::`）分隔的标识符。

让我们回到列表 7-1 中的例子。我们如何调用 add_to_waitlist 函数？这与询问 add_to_waitlist 函数的路径相同。在列表 7-3 中，我们通过删除一些模块和函数简化了代码。我们将展示两种从 crate 根定义的新函数 `eat_at_restaurant` 中调用 `add_to_waitlist` 函数的方式。`eat_at_restaurant` 函数是我们库 crate 公开 API 的一部分，因此我们将其标记为 `pub` 关键字。在第 117 页的“使用 pub 关键字公开路径”中，我们将更详细地介绍 `pub`。请注意，这个例子目前还无法编译；我们稍后解释原因。

```rust
src/lib.rs

mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}
    }
}

pub fn eat_at_restaurant() {
    // 绝对路径
    crate::front_of_house::hosting::add_to_waitlist();

    // 相对路径
    front_of_house::hosting::add_to_waitlist();
}
```

*列表 7-3：使用绝对路径和相对路径调用 `add_to_waitlist` 函数*

第一次在 `eat_at_restaurant` 中调用 `add_to_waitlist` 函数时，我们使用绝对路径。`add_to_waitlist` 函数在与 `eat_at_restaurant` 相同的 crate 中定义，这意味着我们可以使用 `crate` 关键字开始绝对路径。

在 `crate` 之后，我们依次包含每个模块，直到到达 `add_to_waitlist`。你可以想象一个具有相同结构文件系统，我们将指定路径 `/front_of_house/hosting/add_to_waitlist` 来运行 `add_to_waitlist` 程序；使用 crate 名称从 crate 根开始，就像在 shell 中使用 `/` 从文件系统根开始一样。

第二次在 `eat_at_restaurant` 中调用 `add_to_waitlist` 时，我们使用相对路径。路径以 `front_of_house` 开头，这是在模块树中与 `eat_at_restaurant` 同一级别定义的模块名称。这里文件系统的等价物将是使用路径 `front_of_house/hosting/add_to_waitlist`。以名称开头意味着路径是相对的。

选择使用相对路径还是绝对路径是你基于项目做出的决定。这个决定应该取决于你更可能将项定义代码与使用该项目的代码分开移动还是一起移动。例如，如果我们移动 `front_of_house` 模块和 `eat_at_restaurant` 函数到一个名为 `customer_experience` 的模块中，我们需要更新到 `add_to_waitlist` 的绝对路径，但相对路径仍然有效。但是，如果我们单独将 `eat_at_restaurant` 函数移动到一个名为 `dining` 的模块中，`add_to_waitlist` 调用的绝对路径将保持不变，但相对路径需要更新。我们偏好指定绝对路径，因为代码定义和项调用更可能独立移动。

让我们尝试编译列表 7-3，看看为什么它目前还无法编译！我们得到的错误显示在列表 7-4 中。

```
$ cargo build
   Compiling restaurant v0.1.0 (file:///projects/restaurant)
error[E0603]: module `hosting` is private
 --> src/lib.rs:9:28
  9 |     crate::front_of_house::hosting::add_to_waitlist();
    |                              ^^^^^^

error[E0603]: module `hosting` is private
 --> src/lib.rs:12:21
 12 |     front_of_house::hosting::add_to_waitlist();
    |                     ^^^^^^

列表 7-4：编译列表 7-3 中代码时的编译器错误
```

错误信息说模块 hosting 是私有的。换句话说，我们有 hosting 模块和 add_to_waitlist 函数的正确路径，但 Rust 不允许我们使用它们，因为它没有访问私有部分的权限。

模块不仅对组织代码有用。它们还定义了 Rust 的隐私边界：封装外部代码不允许知道、调用或依赖的实现细节的线。因此，如果你想让像函数或结构体这样的项变为私有，就把它放在一个模块中。

Rust 中隐私的工作方式是所有项（函数、方法、结构体、枚举、模块和常量）默认都是私有的。父模块中的项不能使用子模块内部的私有项，但子模块中的项可以使用其祖先模块中的项。原因是子模块包装并隐藏其实现细节，但子模块可以看到定义它们的上下文。继续餐厅比喻，将隐私规则想象成餐厅的后台办公室：里面发生的事情对餐厅顾客是私有的，但办公室经理可以看到并做他们在其中工作的餐厅里的一切。

Rust 选择让模块系统这样工作，以便隐藏内部实现细节是默认的。这样，你知道内部代码的哪些部分可以在不破坏外部代码的情况下更改。但你可以通过使用 `pub` 关键字使项变为公开，从而将子模块代码的内部部分暴露给外部祖先模块。

## 使用 pub 关键字公开路径

让我们回到列表 7-4 中的错误，它告诉我们 hosting 模块是私有的。我们希望父模块中的 eat_at_restaurant 函数能够访问子模块中的 add_to_waitlist 函数，因此我们按照列表 7-5 所示，用 `pub` 关键字标记 hosting 模块。

```rust
src/lib.rs
mod front_of_house {
    pub mod hosting {
        fn add_to_waitlist() {}
    }
}
```





```rust
pub fn eat_at_restaurant() {
    // Absolute path
    crate::front_of_house::hosting::add_to_waitlist();

    // Relative path
    front_of_house::hosting::add_to_waitlist();
}
```

清单 7-5：将 hosting 模块声明为 pub，以便从 eat_at_restaurant 中使用它

不幸的是，清单 7-5 中的代码仍然会导致错误，如清单 7-6 所示。

```console
$ cargo build
   Compiling restaurant v0.1.0 (file:///projects/restaurant)
error[E0603]: function `add_to_waitlist` is private
  --> src/lib.rs:9:37
   |
9  |     crate::front_of_house::hosting::add_to_waitlist();
   |                                     ^^^^^^^^^^^^^^^^^ private function

error[E0603]: function `add_to_waitlist` is private
  --> src/lib.rs:12:30
   |
12 |     front_of_house::hosting::add_to_waitlist();
   |                              ^^^^^^^^^^^^^^^^^ private function
```

清单 7-6：构建清单 7-5 中的代码时产生的编译器错误

发生了什么？在 mod hosting 前添加 pub 关键字会使该模块变为公有。经过此更改，如果我们能访问 front_of_house，就能访问 hosting。但 hosting 的内容仍然是私有的；将模块设为公有并不会使其内容变为公有。模块上的 pub 关键字只允许其祖先模块中的代码引用它。

清单 7-6 中的错误指出 add_to_waitlist 函数是私有的。隐私规则同样适用于结构体、枚举、函数和方法，以及模块。

让我们也通过在 add_to_waitlist 函数定义前添加 pub 关键字来将其设为公有，如清单 7-7 所示。

src/lib.rs

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub fn eat_at_restaurant() {
    // Absolute path
    crate::front_of_house::hosting::add_to_waitlist();

    // Relative path
    front_of_house::hosting::add_to_waitlist();
}
```

*清单 7-7：为 mod hosting 和 fn add_to_waitlist 添加 pub 关键字，使我们能够从 eat_at_restaurant 调用该函数*

现在代码可以编译了！让我们看看绝对路径和相对路径，并再次确认为什么添加 pub 关键字后，我们就能根据隐私规则在 add_to_waitlist 中使用这些路径。

在绝对路径中，我们从 crate 开始，它是我们 crate 模块树的根。然后，front_of_house 模块定义在 crate 根中。front_of_house 模块不是公有的，但由于 eat_at_restaurant 函数与 front_of_house 定义在同一个模块中（也就是说，eat_at_restaurant 和 front_of_house 是兄弟），我们可以从 eat_at_restaurant 引用 front_of_house。接下来是标记为 pub 的 hosting 模块。我们可以访问 hosting 的父模块，因此可以访问 hosting。最后，add_to_waitlist 函数标记为 pub，并且我们可以访问其父模块，所以此函数调用有效！

在相对路径中，除了第一步外，逻辑与绝对路径相同：路径不是从 crate 根开始，而是从 front_of_house 开始。front_of_house 模块定义在与 eat_at_restaurant 相同的模块内，因此从定义 eat_at_restaurant 的模块开始的相对路径有效。然后，由于 hosting 和 add_to_waitlist 标记为 pub，路径的其余部分有效，并且此函数调用有效！

### 使用 super 开始相对路径

我们还可以通过在路径开头使用 super 来构造从父模块开始的相对路径。这类似于以 .. 语法开始文件系统路径。我们为什么要这样做呢？

考虑清单 7-8 中的代码，它模拟了厨师修正错误订单并亲自将其送给顾客的情况。fix_incorrect_order 函数通过指定以 super 开头的 serve_order 路径来调用 serve_order 函数。

`src/lib.rs`

```rust
fn serve_order() {}

mod back_of_house {
    fn fix_incorrect_order() {
        cook_order();
        super::serve_order();
    }

    fn cook_order() {}
}
```

*清单 7-8：使用以 super 开头的相对路径调用函数*

fix_incorrect_order 函数位于 back_of_house 模块中，因此我们可以使用 super 转到 back_of_house 的父模块，在此例中就是 crate，即根。从那里，我们查找 serve_order 并找到它。成功！我们认为，如果我们决定重组 crate 的模块树，back_of_house 模块和 serve_order 函数很可能会保持彼此之间的关系并一起移动。因此，我们使用 super，这样如果这段代码将来被移动到不同的模块，我们需要更新代码的地方就会更少。

### 将结构体和枚举设为公有

我们也可以使用 pub 将结构体和枚举指定为公有，但还有一些额外的细节。如果我们在结构体定义前使用 pub，会使该结构体变为公有，但该结构体的字段仍然是私有的。我们可以逐个地决定将每个字段设为公有还是不设为公有。在清单 7-9 中，我们定义了一个公有的 back_of_house::Breakfast 结构体，其中有一个公有的 toast 字段和一个私有的 seasonal_fruit 字段。这模拟了餐厅中的情况：顾客可以选择随餐提供的面包类型，但厨师会根据当季和库存情况决定哪种水果随餐提供。可用的水果变化很快，因此顾客无法选择水果，甚至无法看到他们将得到哪种水果。

`src/lib.rs`

```rust
mod back_of_house {
    pub struct Breakfast {
        pub toast: String,
        seasonal_fruit: String,
    }

    impl Breakfast {
        pub fn summer(toast: &str) -> Breakfast {
            Breakfast {
                toast: String::from(toast),
                seasonal_fruit: String::from("peaches"),
            }
        }
    }
}

pub fn eat_at_restaurant() {
    // Order a breakfast in the summer with Rye toast
    let mut meal = back_of_house::Breakfast::summer("Rye");
    // Change our mind about what bread we'd like
    meal.toast = String::from("Wheat");
    println!("I'd like {} toast please", meal.toast);

    // The next line won't compile if we uncomment it; we're not allowed
    // to see or modify the seasonal fruit that comes with the meal
    // meal.seasonal_fruit = String::from("blueberries");
}
```

*清单 7-9：一个具有一些公有字段和一些私有字段的结构体*

由于 back_of_house::Breakfast 结构体中的 toast 字段是公有的，在 eat_at_restaurant 中我们可以使用点表示法写入和读取 toast 字段。注意，我们不能在 eat_at_restaurant 中使用 seasonal_fruit 字段，因为 seasonal_fruit 是私有的。尝试取消注释修改 seasonal_fruit 字段值的行，看看会得到什么错误！

此外，请注意，由于 back_of_house::Breakfast 有一个私有字段，该结构体需要提供一个构造 Breakfast 实例的公有关联函数（我们在这里将其命名为 summer）。如果 Breakfast 没有这样的函数，我们就无法在 eat_at_restaurant 中创建 Breakfast 实例，因为我们无法在 eat_at_restaurant 中设置私有 seasonal_fruit 字段的值。

相比之下，如果我们将枚举设为公有，则其所有变体都会变为公有。我们只需在 enum 关键字前使用 pub，如清单 7-10 所示。

```rust
// src/lib.rs
mod back_of_house {
    pub enum Appetizer {
        Soup,
        Salad,
    }
}

pub fn eat_at_restaurant() {
    let order1 = back_of_house::Appetizer::Soup;
    let order2 = back_of_house::Appetizer::Salad;
}
```

由于我们将 Appetizer 枚举设为公有，我们可以在 eat_at_restaurant 中使用 Soup 和 Salad 变体。除非枚举的变体是公有的，否则枚举不太有用；如果每种情况下都必须用 pub 标注所有枚举变体，那会很烦人，因此枚举变体的默认是公有的。结构体通常在其字段不是公有的情况下也很有用，因此结构体字段遵循默认一切为私有、除非用 pub 标注的通用规则。

还有一个涉及 pub 的情况我们尚未涵盖，那就是我们最后一个模块系统特性：use 关键字。我们将先单独介绍 use，然后展示如何组合 pub 和 use。

### 使用 use 关键字将路径引入作用域

到目前为止，我们用于调用函数的路径似乎不方便地冗长且重复。例如，在清单 7-7 中，无论我们选择到 add_to_waitlist 函数的绝对路径还是相对路径，每次我们想调用 add_to_waitlist 时都必须同时指定 front_of_house 和 hosting。幸运的是，有一种方法可以简化这个过程。我们可以使用 use 关键字将路径引入作用域一次，然后像调用本地项一样调用该路径中的项。





在 Listing 7-11 中，我们将 `crate::front_of_house::hosting` 模块引入到 `eat_at_restaurant` 函数的作用域中，这样我们在 `eat_at_restaurant` 中调用 `add_to_waitlist` 函数时，只需指定 `hosting::add_to_waitlist` 即可。

```rust
// src/lib.rs
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
    hosting::add_to_waitlist();
    hosting::add_to_waitlist();
}
```

*Listing 7-11. 使用 use 将模块引入作用域*

在作用域中添加 `use` 和一个路径类似于在文件系统中创建符号链接。通过在 crate 根目录中添加 `use crate::front_of_house::hosting`，`hosting` 成为该作用域中的有效名称，就好像 `hosting` 模块是在 crate 根目录中定义的一样。通过 `use` 引入作用域的路径也会像其他路径一样检查隐私权限。

使用 `use` 指定相对路径略有不同。我们不是从当前作用域中的某个名称开始，而是必须使用关键字 `self` 开始提供给 `use` 的路径。Listing 7-12 展示了如何通过指定相对路径来获得与 Listing 7-11 相同的行为。

```rust
// src/lib.rs
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

use self::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
    hosting::add_to_waitlist();
    hosting::add_to_waitlist();
}
```

*Listing 7-12. 使用 use 和以 self 开头的相对路径将模块引入作用域*

请注意，未来可能不再需要以这种方式使用 `self`；这是语言中的一个不一致之处，Rust 开发者正在努力消除这种不一致。

### 创建符合惯用做法的 use 路径

在 Listing 7-11 中，你可能会 wondering 为什么我们指定了 `use crate::front_of_house::hosting` 然后在 `eat_at_restaurant` 中调用 `hosting::add_to_waitlist`，而不是将 `use` 路径一直指定到 `add_to_waitlist` 函数以达到相同的结果，如 Listing 7-13 所示。

```rust
// src/lib.rs
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

use crate::front_of_house::hosting::add_to_waitlist;

pub fn eat_at_restaurant() {
    add_to_waitlist();
    add_to_waitlist();
    add_to_waitlist();
}
```

*Listing 7-13: 使用 use 将 add_to_waitlist 函数引入作用域，这不是惯用做法*

虽然 Listing 7-11 和 7-13 都完成了相同的任务，但 Listing 7-11 是使用 `use` 将函数引入作用域的惯用方式。通过 `use` 将函数的父模块引入作用域，使得我们在调用函数时必须指定父模块，这使得很清楚该函数不是在本地定义的，同时最大限度地减少了完整路径的重复。Listing 7-13 中的代码对于 `add_to_waitlist` 在哪里定义并不清楚。

另一方面，当使用 `use` 引入 structs、enums 和其他项时，指定完整路径是惯用的。Listing 7-14 展示了将标准库中的 `HashMap` struct 引入二进制 crate 作用域的惯用方式。

```rust
// src/main.rs
use std::collections::HashMap;

fn main() {
    let mut map = HashMap::new();
    map.insert(1, 2);
}
```

*Listing 7-14: 以惯用方式将 HashMap 引入作用域*

这种惯用法背后没有强有力理由：这只是已经形成的约定，人们已经习惯以这种方式阅读和编写 Rust 代码。

这个惯用法的例外情况是，当我们通过 `use` 语句将两个同名的项引入作用域时，因为 Rust 不允许这样做。Listing 7-15 展示了如何引入两个同名但父模块不同的 `Result` 类型，以及如何引用它们。

```rust
// src/lib.rs
use std::fmt;
use std::io;

fn function1() -> fmt::Result {
    // --snip--
}

fn function2() -> io::Result<()> {
    // --snip--
}
```

> Listing 7-15: 将两个同名的类型引入同一作用域需要用到它们的父模块。

如图所示，使用父模块来区分两个 `Result` 类型。如果我们改为指定 `use std::fmt::Result` 和 `use std::io::Result`，我们在同一作用域中就有了两个 `Result` 类型，Rust 将无法知道当我们使用 `Result` 时指的是哪一个。

### 使用 as 关键字提供新名称

将两个同名的类型通过 `use` 引入同一作用域的问题还有另一个解决方案：在路径之后，我们可以指定 `as` 和该类型的新局部名称，或别名。Listing 7-16 展示了通过 `as` 重命名两个 `Result` 类型之一来编写 Listing 7-15 中代码的另一种方式。

```rust
// src/lib.rs
use std::fmt::Result;
use std::io::Result as IoResult;

fn function1() -> Result {
    // --snip--
}

fn function2() -> IoResult<()> {
    // --snip--
}
```

> Listing 7-16: 使用 as 关键字将类型引入作用域时重命名该类型

在第二个 `use` 语句中，我们为 `std::io::Result` 类型选择了新名称 `IoResult`，这不会与我们也引入作用域的来自 `std::fmt` 的 `Result` 发生冲突。Listing 7-15 和 Listing 7-16 都被认为是惯用的，所以选择权在你！

### 使用 pub use 重新导出名称

当我们通过 `use` 关键字将名称引入作用域时，新作用域中可用的名称是私有的。为了使调用我们代码的代码能够像该名称是在其作用域中定义的那样引用该名称，我们可以结合使用 `pub` 和 `use`。这种技术被称为*重新导出*，因为我们将项引入作用域，但也使该项可供其他人引入他们的作用域。

Listing 7-17 展示了 Listing 7-11 中的代码，将根模块中的 `use` 更改为 `pub use`。

```rust
// src/lib.rs
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() { }
    }
}

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
    hosting::add_to_waitlist();
    hosting::add_to_waitlist();
}
```

> Listing 7-17. 使用 pub use 使名称可供任何代码从新作用域使用

通过使用 `pub use`，外部代码现在可以使用 `hosting::add_to_waitlist` 调用 `add_to_waitlist` 函数。如果我们没有指定 `pub use`，`eat_at_restaurant` 函数可以在其作用域内调用 `hosting::add_to_waitlist`，但外部代码无法利用这个新路径。

当你的代码内部结构与调用你代码的程序员对领域的思考方式不同时，重新导出很有用。例如，在这个餐厅隐喻中，运营餐厅的人思考的是“前厅”和“后厨”。但访问餐厅的顾客可能不会用这些术语来思考餐厅的各个部分。通过 `pub use`，我们可以使用一种结构编写代码，但公开一种不同的结构。这样做使得我们的库对于在库上工作的程序员和调用库的程序员来说都组织得很好。

### 使用外部包

在第 2 章中，我们编程了一个猜数字游戏项目，该项目使用了一个名为 `rand` 的外部包来获取随机数。要在我们的项目中使用 `rand`，我们在 `Cargo.toml` 中添加了这一行：

```toml
[dependencies]
rand = "0.5.5"
```

在 `Cargo.toml` 中将 `rand` 添加为依赖项，告知 Cargo 从 https://crates.io/ 下载 `rand` 包及其任何依赖项，并使 `rand` 可供我们的项目使用。

然后，为了将 `rand` 的定义引入我们包的作用域，我们添加了一个以包名称 `rand` 开头的 `use` 行，并列出了我们要引入作用域的项。回忆一下，在第 21 页的“生成随机数”中，我们将 `Rng` trait 引入作用域并调用了 `rand::thread_rng` 函数：

```rust
use rand::Rng;

fn main() {
    let secret_number = rand::thread_rng().gen_range(1, 101);
}
```

Rust 社区的成员在 https://crates.io/ 上提供了许多包，将它们中的任何一个引入你的包都涉及相同的步骤：在包的 `Cargo.toml` 文件中列出它们，并使用 `use` 将项引入作用域。

请注意，标准库（`std`）也是我们包外部的 crate。由于标准库随 Rust 语言一起提供，我们不需要修改 `Cargo.toml` 来包含 `std`。但我们需要使用 `use` 来引用它，以将那里的项引入我们包的作用域。例如，对于 `HashMap`，我们将使用这一行：

```rust
use std::collections::HashMap;
```

这是一个以 `std`（标准库 crate 的名称）开头的绝对路径。

### 使用嵌套路径清理大型 use 列表

如果我们使用多个定义在同一个包或同一个模块中的项，将每个项单独列在一行可能会占用文件中的大量垂直空间。例如，我们在第 23 页 Listing 2-4 的猜数字游戏中拥有的这两个 `use` 语句将来自 `std` 的项引入作用域：

```rust
use std::io;
use std::cmp::Ordering;

// --snip--
```

相反，我们可以使用嵌套路径在一行内将相同的项引入作用域。我们通过指定路径的公共部分，后跟两个冒号，然后用花括号括起来列出路径中不同的部分，如 Listing 7-18 所示。

```rust
use std::{io, cmp::Ordering};
// --snip--
```

> Listing 7-18: 指定嵌套路径将具有相同前缀的多个项引入作用域

在更大的程序中，使用嵌套路径将来自同一包或模块的许多项引入作用域可以大大减少所需的独立 `use` 语句数量！





我们可以在路径中的任意层级使用嵌套路径，这在组合两个共享子路径的 use 语句时很有用。例如，清单 7-19 展示了两个 use 语句：一个将 `std::io` 引入作用域，另一个将 `std::io::Write` 引入作用域。

```rust:src/lib.rs
use std::io;
use std::io::Write;
```

*清单 7-19：两个 use 语句，其中一个路径是另一个的子路径*

这两条路径的公共部分是 `std::io`，它构成了完整的第一个路径。要把这两条路径合并为一个 use 语句，我们可以在嵌套路径中使用 `self`，如清单 7-20 所示。

```rust:src/lib.rs
use std::io::{self, Write};
```

*清单 7-20：将清单 7-19 中的路径合并为一个 use 语句*

这一行将 `std::io` 和 `std::io::Write` 都引入了作用域。

### Glob 运算符

如果要将某个路径中定义的所有公开项都引入作用域，可以在该路径后指定 `*`，即 glob 运算符：

```rust
use std::collections::*;
```

这个 use 语句将 `std::collections` 中定义的所有公开项都引入当前作用域。使用 glob 运算符时要小心！glob 会让你更难判断作用域中有哪些名称，以及程序中用到的某个名称是在哪里定义的。

在测试时，常用 glob 运算符把被测的所有内容引入 tests 模块；我们会在第 208 页的“如何编写测试”一节中讨论这一点。glob 运算符有时也用作 prelude 模式的一部分：关于该模式的更多信息，请参阅标准库文档 `https://doc.rust-lang.org/stable/std/prelude/index.html#other-preludes`。

### 将模块拆分到不同文件

到目前为止，本章的所有示例都在一个文件中定义了多个模块。当模块变得很大时，你可能希望把它们的定义移到单独的文件中，以便代码更易于浏览。

例如，让我们从清单 7-17 中的代码开始，通过修改 crate 根文件使其包含清单 7-21 所示的代码，把 `front_of_house` 模块移到它自己的文件 `src/front_of_house.rs` 中。在这个例子中，crate 根文件是 `src/lib.rs`，但这个过程同样适用于 crate 根文件为 `src/main.rs` 的二进制 crate。

src/lib.rs

```rust
mod front_of_house;

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
    hosting::add_to_waitlist();
    hosting::add_to_waitlist();
}
```

*清单 7-21：声明 front_of_house 模块，其模块体将位于 src/front_of_house.rs*

而 *src/front_of_house.rs* 则获得 front_of_house 模块体中的定义，如清单 7-22 所示。

src/front_of_house.rs

```rust
pub mod hosting {
    pub fn add_to_waitlist() {}
}
```

*清单 7-22：src/front_of_house.rs 中 front_of_house 模块内的定义*

在 `mod front_of_house` 后使用分号而不是使用代码块，会告诉 Rust 从另一个与该模块同名的文件中加载该模块的内容。继续我们的例子，把 hosting 模块也提取到它自己的文件中，我们将 *src/front_of_house.rs* 改为只包含 hosting 模块的声明：

src/front_of_house.rs

```rust
pub mod hosting;
```

然后我们创建一个 *src/front_of_house* 目录和一个 *src/front_of_house/hosting.rs* 文件，用来包含 hosting 模块中做出的定义：

src/front_of_house/hosting.rs

```rust
pub fn add_to_waitlist() {}
```

模块树保持不变，*eat_at_restaurant* 中的函数调用无需任何修改即可正常工作，尽管这些定义位于不同的文件中。这项技术让你可以在模块体积增长时将其移到新的文件里。

注意，*src/lib.rs* 中的 `pub use crate::front_of_house::hosting` 语句也没有改变，并且 `use` 不会影响哪些文件会作为 crate 的一部分被编译。`mod` 关键字声明模块，Rust 会在与该模块同名的文件中查找放入该模块的代码。

### 总结

Rust 允许你将包组织成 crate，再将 crate 组织成模块，这样你就可以从一个模块中引用另一个模块里定义的项。你可以通过指定绝对路径或相对路径来做到这一点。这些路径可以通过 use 语句引入作用域，从而在该作用域中多次使用某个条目时使用更短的路径。模块代码默认是私有的，但你可以添加 pub 关键字让定义变为公开。

在下一章中，我们将看看标准库中的一些集合数据类型，你可以在自己精心组织的代码中使用它们。

# 8 常用集合

![](img/bbd319a26287a2bfc6b979b7d4f184a4_162_0.png)

Rust 的标准库中包含了若干非常有用的数据结构，它们被称为*集合*（collection）。大多数其他数据类型表示一个特定的值，而集合可以包含多个值。与内建的数组和元组类型不同，这些集合所指向的数据存储在堆上，这意味着数据量不需要在编译时就知道，并且可以在程序运行时增长或缩小。每种集合都有不同的能力和开销，为当前情况选择合适的集合是一项你会随着时间慢慢培养起来的技能。在本章中，我们将讨论 Rust 程序中非常常用的三种集合：

-   *向量*（vector）允许你将可变数量的值彼此相邻地存储在一起。
-   *字符串*（string）是字符的集合。我们之前提到过 String 类型，但本章将深入探讨它。
-   *哈希映射*（hash map）允许你将一个值与某个特定的键关联起来。它是更一般的数据结构*映射*（map）的一种特定实现。

要了解标准库提供的其他类型的集合，请参阅文档 [https://doc.rust-lang.org/stable/std/collections/](https://doc.rust-lang.org/stable/std/collections/)。  
我们将讨论如何创建和更新向量、字符串以及哈希映射，还有它们各自的特别之处。

### 使用向量存储列表

我们要看的第一个集合类型是 Vec<T>，也称为向量（vector）。向量允许你将多个值存储在单个数据结构中，该结构会把所有值在内存中彼此相邻地存放。向量只能存储相同类型的值。当你有一系列条目时，它们非常有用，比如文件中的文本行，或者购物车中商品的价格。

### 创建新的向量

要创建一个新的空向量，我们可以调用 Vec::new 函数，如清单 8-1 所示。

```
let v: Vec<i32> = Vec::new();
```

清单 8-1：创建一个新的空向量，用于存放 i32 类型的值

注意我们在这里添加了类型标注。因为我们没有向这个向量中插入任何值，所以 Rust 不知道我们打算存储哪种类型的元素。这是一个重要的点。向量是使用泛型实现的；我们将在第 10 章介绍如何在自己的类型上使用泛型。现在，你只需知道标准库提供的 Vec<T> 类型可以存放任何类型，而当某个具体的向量存放某种具体类型时，该类型会在尖括号中指定。在清单 8-1 中，我们告诉 Rust，v 中的 Vec<i32> 将存放 i32 类型的元素。

在更实际的代码中，一旦你插入了值，Rust 通常就能推断出你想存储的值的类型，因此你很少需要进行这样的类型标注。更常见的是创建一个带有初始值的 Vec<T>，Rust 为了方便提供了 vec! 宏。该宏会创建一个新向量，其中存放你提供的值。清单 8-2 创建了一个存放值 1、2 和 3 的新 Vec<i32>。

```
let v = vec![1, 2, 3];
```

清单 8-2：创建一个包含值的新向量

因为我们给出了初始的 i32 值，Rust 可以推断出 v 的类型是 Vec<i32>，所以类型标注并不是必需的。接下来，我们将看看如何修改向量。

### 更新向量

要创建一个向量然后向其中添加元素，我们可以使用 push 方法，如清单 8-3 所示。




```rust
let mut v = Vec::new();

v.push(5);
v.push(6);
v.push(7);
v.push(8);
```

清单 8-3：使用 push 方法向向量添加值

与任何变量一样，如果我们想要能够更改它的值，就需要使用 mut 关键字将其设为可变，正如第 3 章所讨论的那样。我们放入其中的数字都是 i32 类型，Rust 会从数据中推断出这一点，因此我们不需要 Vec<i32> 标注。

## 丢弃向量会丢弃其元素

与其他任何结构体一样，向量在离开作用域时会被释放，如清单 8-4 中所示。

```rust
{
    let v = vec![1, 2, 3, 4];

    // do stuff with v
}
// ← v goes out of scope and is freed here
```

清单 8-4：展示向量及其元素在哪里被丢弃

当向量被丢弃时，它的所有内容也会被丢弃，这意味着它持有的那些整数将被清理。这看起来似乎是一个直截了当的点，但当你开始引入对向量元素的引用时，情况可能会变得稍微复杂一些。接下来我们就来研究这个问题！

## 读取向量中的元素

既然你已经知道如何创建、更新和销毁向量，那么了解如何读取它们的内容就是一个很好的下一步。有两种方式可以引用存储在向量中的值。在示例中，我们标注了这些函数返回的值的类型，以便更清晰。

清单 8-5 展示了访问向量中的值的两种方法：使用索引语法或 get 方法。

```rust
let v = vec![1, 2, 3, 4, 5];

let third: &i32 = &v[2];
println!("The third element is {}", third);

match v.get(2) {
    Some(third) => println!("The third element is {}", third),
    None => println!("There is no third element."),
}
```

清单 8-5：使用索引语法或 get 方法访问向量中的项

这里注意两个细节。首先，我们使用索引值 `2` 来获取第三个元素：向量按数字索引，从零开始。其次，获取第三个元素的两种方式分别是使用 `&` 和 `[]`，这会给我们一个引用；或者将索引作为参数传递给 `get` 方法，这会给我们一个 `Option<&T>`。

Rust 有两种引用元素的方式，因此当尝试使用向量中不存在的索引值时，你可以选择程序的行为。例如，我们来看看，如果程序有一个包含五个元素的向量，然后尝试访问索引 `100` 处的元素，会发生什么，如清单 8-6 所示。

```rust
let v = vec![1, 2, 3, 4, 5];

let does_not_exist = &v[100];
let does_not_exist = v.get(100);
```

*清单 8-6：尝试访问包含五个元素的向量中索引 100 处的元素*

当我们运行这段代码时，第一种 `[]` 方法会导致程序 panic，因为它引用了一个不存在的元素。当你希望程序在尝试访问向量末尾之后的元素时崩溃，这种方法最合适。

当 `get` 方法接收到一个超出向量范围的索引时，它会返回 `None` 而不会 panic。如果在正常情况下偶尔会访问超出向量范围的元素，你就会使用这种方法。然后你的代码将具有处理 `Some(&element)` 或 `None` 的逻辑，正如第 6 章所讨论的那样。例如，索引可能来自某个人输入的数字。如果他们不小心输入了一个太大的数字，程序得到了 `None` 值，你可以告诉用户当前向量中有多少项，并给他们另一次输入有效值的机会。这比因拼写错误而导致程序崩溃更用户友好！

当程序有一个有效引用时，借用检查器会执行所有权和借用规则（在第 4 章中介绍），以确保此引用以及对该向量内容的任何其他引用保持有效。回想一下那条规则：你不能在同一作用域中同时拥有可变引用和不可变引用。该规则适用于清单 8-7，其中我们持有对向量中第一个元素的不可变引用，并尝试向末尾添加一个元素，这不会成功。

```rust
let mut v = vec![1, 2, 3, 4, 5];

let first = &v[0];

v.push(6);

println!("The first element is: {}", first);
```

*清单 8-7：在持有对某个项的引用时尝试向向量添加元素*

编译这段代码会导致以下错误：

```text
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
 --> src/main.rs:6:5
  |
4 |     let first = &v[0];
  |                  - immutable borrow occurs here
5 |
6 |     v.push(6);
  |     ^^^^^^^^^ mutable borrow occurs here
7 |
8 |     println!("The first element is: {}", first);
  |                                                     ---- immutable borrow later used here
```

清单 8-7 中的代码看起来可能应该能正常工作：为什么对第一个元素的引用会关心向量末尾发生了什么变化呢？这个错误是由于向量的工作方式导致的：如果向量当前所在的位置没有足够空间将所有元素彼此相邻地放置，那么在向量末尾添加新元素可能需要分配新内存并将旧元素复制到新空间。在这种情况下，对第一个元素的引用将指向已释放的内存。借用规则可防止程序陷入这种境地。

> **注意**
>
> *有关 `Vec<T>` 类型实现细节的更多信息，请参阅 [Rust 死灵书](https://doc.rust-lang.org/stable/nomicon/vec.html)。*

## 遍历向量中的值

如果我们想依次访问向量中的每个元素，可以遍历所有元素，而不是使用索引一次访问一个。清单 8-8 展示了如何使用 for 循环获取 i32 值向量中每个元素的不可变引用并打印它们。

```rust
let v = vec![100, 32, 57];
for i in &v {
    println!("{}", i);
}
```

*清单 8-8：通过使用 for 循环遍历元素来打印向量中的每个元素*

我们还可以遍历可变向量中每个元素的可变引用，以便对所有元素进行更改。清单 8-9 中的 for 循环将为每个元素加 50。

```rust
let mut v = vec![100, 32, 57];
for i in &mut v {
    *i += 50;
}
```

*清单 8-9：遍历向量中元素的可变引用*

要更改可变引用所指向的值，我们必须使用解引用运算符 (*) 来访问其中的值，然后才能使用 += 运算符。我们将在第 318 页的“使用解引用运算符跟随指针到值”一节中更详细地讨论解引用运算符。

## 使用枚举存储多种类型

在本章开头，我们说过向量只能存储相同类型的值。这可能不太方便；确实有需要存储不同类型项列表的使用场景。幸运的是，枚举的变体定义在同一个枚举类型下，因此当我们需要在向量中存储不同类型的元素时，可以定义并使用一个枚举！

例如，假设我们想从电子表格中的一行获取值，其中该行的某些列包含整数，某些列包含浮点数，某些列包含字符串。我们可以定义一个枚举，其变体将保存不同的值类型，然后所有枚举变体都将被视为相同的类型：枚举的类型。然后我们可以创建一个持有该枚举的向量，从而最终持有不同的类型。我们在清单 8-10 中演示了这一点。

```rust
enum SpreadsheetCell {
    Int(i32),
    Float(f64),
    Text(String),
}

let row = vec![
    SpreadsheetCell::Int(3),
    SpreadsheetCell::Text(String::from("blue")),
    SpreadsheetCell::Float(10.12),
];
```

清单 8-10：定义一个枚举，以便在一个向量中存储不同类型的值

Rust 需要在编译时知道向量中将包含哪些类型，以便它确切知道在堆上存储每个元素需要多少内存。一个次要优点是，我们可以明确此向量中允许哪些类型。如果 Rust 允许向量持有任何类型，那么其中一个或多个类型就有可能导致对向量元素执行的操作出现错误。使用枚举加上 match 表达式意味着 Rust 将在编译时确保处理每种可能的情况，正如第 6 章所讨论的那样。

在编写程序时，如果你不知道程序在运行时会获得哪些类型的完整集合来存储在向量中，那么枚举技术就行不通。相反，你可以使用 trait 对象，我们将在第 17 章中介绍。

既然我们已经讨论了一些最常见的使用向量的方式，请务必查阅 API 文档，了解标准库在 Vec<T> 上定义的所有许多有用的方法。例如，除了 push 之外，pop 方法会移除并返回最后一个元素。让我们继续学习下一个集合类型：String！



## 使用 String 存储 UTF-8 编码的文本

我们在第 4 章中讨论过字符串，但现在我们会更深入地研究它们。Rust aceans 新手常常在字符串上卡住，原因有三个方面的组合：Rust 倾向于暴露可能的错误、字符串是比许多程序员所认为的更复杂的数据结构，以及 UTF-8。当你从其他编程语言转过来时，这些因素以某种方式组合在一起，可能会显得困难。

在集合的上下文中讨论字符串很有用，因为字符串被实现为字节集合，外加一些方法，当这些字节被解释为文本时提供有用的功能。在本节中，我们将讨论每种集合类型都有的对 `String` 的操作，例如创建、更新和读取。我们还将讨论 `String` 与其他集合的不同之处，即由于人和计算机解释 `String` 数据的方式不同，对 `String` 进行索引会变得复杂。

### 什么是字符串？

我们首先定义我们所说的*字符串*这个术语。Rust 核心语言中只有一种字符串类型，即字符串切片 `str`，它通常以借用形式 `&str` 出现。在第 4 章中，我们讨论过*字符串切片*，它们是对存储在别处的某些 UTF-8 编码字符串数据的引用。例如，字符串字面量存储在程序的二进制文件中，因此是字符串切片。

`String` 类型由 Rust 标准库提供，而不是编码在核心语言中，它是一种可增长、可变、拥有所有权、UTF-8 编码的字符串类型。当 Rust aceans 在 Rust 中谈到“字符串”时，他们通常指的是 `String` 和字符串切片 `&str` 类型，而不仅仅是其中一种类型。尽管本节主要讨论 `String`，但这两种类型在 Rust 标准库中都大量使用，并且 `String` 和字符串切片都是 UTF-8 编码的。

Rust 标准库还包含许多其他字符串类型，例如 `OsString`、`OsStr`、`CString` 和 `CStr`。库 crate 可以提供更多存储字符串数据的选项。注意这些名称都以 `String` 或 `Str` 结尾吗？它们指的是拥有所有权和借用的变体，就像你之前见过的 `String` 和 `str` 类型一样。例如，这些字符串类型可以以不同的编码存储文本，或以不同的方式在内存中表示。我们不会在本章中讨论这些其他字符串类型；有关如何使用它们以及何时适合使用每种类型的更多信息，请参阅它们的 API 文档。

### 创建新字符串

许多可用于 `Vec<T>` 的相同操作也可用于 `String`，首先是从清单 8-11 中所示的 `new` 函数开始，用于创建字符串。

```rust
let mut s = String::new();
```

清单 8-11：*创建一个全新的空 String*

这一行创建了一个名为 `s` 的全新空字符串，然后我们可以向其中加载数据。通常，我们会有一些初始数据，希望以它们作为字符串的开头。为此，我们使用 `to_string` 方法，它可用于任何实现了 `Display` trait 的类型，字符串字面量也是如此。清单 8-12 展示了两个示例。

```rust
let data = "initial contents";
let s = data.to_string();
// The method also works on a literal directly:
let s = "initial contents".to_string();
```

这段代码创建了一个包含初始内容的字符串。

我们还可以使用 `String::from` 函数从字符串字面量创建 String。清单 8-13 中的代码等效于清单 8-12 中使用 `to_string` 的代码。

```rust
let s = String::from("initial contents");
```

由于字符串用于如此多的场景，我们可以使用许多不同的泛型 API 来处理字符串，这为我们提供了大量选项。其中一些可能看起来是多余的，但它们都有各自的用途！在这种情况下，`String::from` 和 `to_string` 做的是同一件事，因此你选择哪一个取决于风格。

请记住，字符串是 UTF-8 编码的，因此我们可以在其中包含任何正确编码的数据，如清单 8-14 所示。

```rust
let hello = String::from("مكتبة مَلاسِل");
let hello = String::from("Dobrý den");
let hello = String::from("Hello");
let hello = String::from("你好");
let hello = String::from("नमस्ते");
let hello = String::from("こんばんは");
let hello = String::from("안녕하세요");
let hello = String::from("你好");
let hello = String::from("Olá");
let hello = String::from("Здравствуйте");
let hello = String::from("Hola");
```

所有这些都是有效的 `String` 值。

### 更新字符串

String 可以增长大小，其内容也可以改变，就像 `Vec<T>` 的内容一样，如果你向其中推送更多数据。此外，你可以方便地使用 `+` 运算符或 `format!` 宏来连接 `String` 值。

### 使用 push_str 和 push 向 String 追加内容

我们可以使用 push_str 方法追加字符串切片来增长 String，如清单 8-15 所示。

```rust
let mut s = String::from("foo");
s.push_str("bar");
```

*清单 8-15：使用 push_str 方法将字符串切片追加到 String*

在这两行之后，s 将包含 foobar。push_str 方法接受字符串切片，因为我们不一定想要获取参数的所有权。例如，清单 8-16 中的代码表明，如果我们在将其内容追加到 s1 后无法使用 s2，那将是不幸的。

```rust
let mut s1 = String::from("foo");
let s2 = "bar";
s1.push_str(s2);
println!("s2 is {}", s2);
```

*清单 8-16：在将其内容追加到 String 后使用字符串切片*

如果 push_str 方法获取了 s2 的所有权，我们就无法在最后一行打印它的值。然而，这段代码按我们预期的方式工作！

push 方法接受单个字符作为参数，并将其添加到 String 中。清单 8-17 展示了使用 push 方法将字母 l 添加到 String 的代码。

```rust
let mut s = String::from("lo");
s.push('l');
```

*清单 8-17：使用 push 向 String 值添加一个字符*

这段代码的结果是，s 将包含 lol。

### 使用 + 运算符或 format! 宏进行连接

通常，你会想要组合两个现有的字符串。一种方法是使用 + 运算符，如清单 8-18 所示。

```rust
let s1 = String::from("Hello, ");
let s2 = String::from("world!");
let s3 = s1 + &s2; // note s1 has been moved here and can no longer be used
```

*清单 8-18：使用 + 运算符将两个 String 值组合成一个新的 String 值*

这段代码的结果是，字符串 s3 将包含 Hello, world!。s1 在相加后不再有效的原因，以及我们使用 s2 的引用的原因，与我们在使用 + 运算符时调用的方法的签名有关。+ 运算符使用 add 方法，其签名如下所示：

```rust
fn add(self, s: &str) -> String {
```

这不是标准库中的确切签名：在标准库中，`add` 是使用泛型定义的。这里，我们查看的是将具体类型替换泛型后的 `add` 签名，这正是我们用 `String` 值调用此方法时发生的情况。我们将在第 10 章中讨论泛型。这个签名给了我们理解 `+` 运算符棘手之处的线索。

首先，`s2` 有一个 `&`，这意味着由于 `add` 函数中的 `s` 参数，我们正在将第二个字符串的*引用*添加到第一个字符串：我们只能将 `&str` 添加到 `String`；我们不能将两个 `String` 值相加。但等等——`&s2` 的类型是 `&String`，而不是 `add` 的第二个参数中指定的 `&str`。那么为什么清单 8-18 能编译通过？

我们能够在对 `add` 的调用中使用 `&s2` 的原因是，编译器可以将 `&String` 参数*强制转换*为 `&str`。当我们调用 `add` 方法时，Rust 使用*解引用强制转换*，这里它将 `&s2` 转换为 `&s2[..]`。我们将在第 15 章中更深入地讨论解引用强制转换。因为 `add` 不会获取 `s` 参数的所有权，所以在此操作之后 `s2` 仍将是有效的 `String`。

其次，我们可以从签名中看到 `add` 获取了 `self` 的所有权，因为 `self` *没有* `&`。这意味着清单 8-18 中的 `s1` 将被移动到 `add` 调用中，之后不再有效。因此，尽管 `let s3 = s1 + &s2;` 看起来会复制两个字符串并创建一个新字符串，但这条语句实际上获取了 `s1` 的所有权，追加了 `s2` 内容的副本，然后返回结果的所有权。换句话说，它看起来像是在做很多复制，但实际上并没有；其实现比复制更高效。

如果我们需要连接多个字符串，`+` 运算符的行为会变得笨拙：

```rust
let s1 = String::from("tic");
let s2 = String::from("tac");
let s3 = String::from("toe");

let s = s1 + "-" + &s2 + "-" + &s3;
```

此时，`s` 将为 `tic-tac-toe`。由于有这么多 `+` 和 `"` 字符，很难看清发生了什么。对于更复杂的字符串组合，我们可以使用 `format!` 宏：

```rust
let s1 = String::from("tic");
let s2 = String::from("tac");
let s3 = String::from("toe");

let s = format!("{}-{}-{}", s1, s2, s3);
```

这段代码也将 `s` 设置为 `tic-tac-toe`。`format!` 宏的工作方式与 `println!` 相同，但它不是将输出打印到屏幕上，而是返回一个包含内容的 `String`。使用 `format!` 的代码版本更易读，并且不会获取其任何参数的所有权。




## 对字符串进行索引

在许多其他编程语言中，通过引用索引来访问字符串中的单个字符是一个有效且常见的操作。然而，如果你尝试在 Rust 中使用索引语法访问 `String` 的一部分，你会得到一个错误。请考虑列表 8-19 中的无效代码。

```rust
let s1 = String::from("hello");
let h = s1[0];
```

*列表 8-19：尝试对字符串使用索引语法*

这段代码会导致以下错误：

```text
error[E0277]: the trait bound `std::string::String: std::ops::Index<{integer}>` is not satisfied
 --> 
  |
3 |     let h = s1[0];
  |             ^^^^^^ the type `std::string::String` cannot be indexed by `{integer}`
  |
  = help: the trait `std::ops::Index<{integer}>` is not implemented for `std::string::String`
```

错误信息和注释说明了原因：Rust 字符串不支持索引。但为什么不支持呢？要回答这个问题，我们需要讨论 Rust 如何在内存中存储字符串。

### 内部表示

`String` 是 `Vec<u8>` 的封装。让我们看看列表 8-14 中一些正确编码的 UTF-8 示例字符串。首先是这个：

```rust
let len = String::from("Hola").len();
```

在这种情况下，`len` 将为 4，这意味着存储字符串 "Hola" 的向量长度为 4 字节。当以 UTF-8 编码时，这些字母中的每一个都占用 1 字节。那么下面这一行呢？（注意，这个字符串以大写的西里尔字母 Ze 开头，而不是阿拉伯数字 3。）

```rust
let len = String::from("Здравствуйте").len();
```

当被问及字符串有多长时，你可能会说是 12。然而，Rust 的答案是 24：这就是在 UTF-8 中编码 "Здравствуйте" 所需的字节数，因为该字符串中的每个 Unicode 标量值都需要 2 字节的存储空间。因此，字符串字节的索引并不总是对应于有效的 Unicode 标量值。为了说明这一点，请考虑以下无效的 Rust 代码：

```rust
let hello = "Здравствуйте";
let answer = &hello[0];
```

`answer` 的值应该是什么？应该是 З，即第一个字母吗？当以 UTF-8 编码时，З 的第一个字节是 208，第二个是 151，因此 `answer` 实际上应该是 `208`，但 `208` 本身并不是一个有效的字符。如果用户请求的是这个字符串的第一个字母，返回 `208` 很可能不是他们想要的；然而，这是 Rust 在字节索引 0 处仅有的数据。即使字符串只包含拉丁字母，用户通常也不希望返回字节值：如果 `&"he\u{0251}lo"[0]` 是返回字节值的有效代码，它将返回 `104`，而不是 `h`。为了避免返回意外的值并导致可能不会立即发现的错误，Rust 根本不编译这段代码，并在开发过程的早期防止误解。

### 字节、标量值和字素簇！天哪！

关于 UTF-8 的另一个要点是，实际上有三种与 Rust 视角下查看字符串相关的方式：作为字节、标量值和字素簇（最接近我们所谓的*字母*的东西）。

如果我们查看以天城文写成的印地语单词 “नमस्ते”，它被存储为看起来像这样的 u8 值向量：

```rust
[224, 164, 168, 224, 164, 174, 224, 164, 184, 224, 165, 141, 224, 164, 164, 224, 165, 135]
```

那是 18 个字节，这就是计算机最终存储这些数据的方式。如果我们把它们看作 Unicode 标量值，也就是 Rust 的 char 类型，那些字节看起来像这样：

```rust
['न', 'म', 'स', '्', 'त', 'े']
```

这里有六个 char 值，但第四个和第六个不是字母：它们是单独来看没有意义的变音符号。最后，如果我们把它们看作字素簇，我们会得到人们所说的组成该印地语单词的四个字母：

```rust
["न", "म", "स", "ते"]
```

Rust 提供了不同的方法来解释计算机存储的原始字符串数据，以便每个程序都可以选择其需要的解释，无论数据使用哪种人类语言。

Rust 不允许我们索引 String 以获取字符的最后原因是，预期索引操作始终应花费常时间（O(1)）。但是，对于 String，无法保证这种性能，因为 Rust 必须从头开始遍历内容直到索引位置，以确定有多少个有效字符。

### 切片字符串

对字符串进行索引通常是个坏主意，因为字符串索引操作的返回类型不明确：是字节值、字符、字素簇还是字符串切片。因此，如果你确实需要使用索引创建字符串切片，Rust 要求你更具体。要在索引中更具体并表明你想要一个字符串切片，而不是使用单个数字通过 [] 进行索引，你可以使用带范围的 [] 来创建包含特定字节的字符串切片：

```rust
let hello = "Здравствуйте";

let s = &hello[0..4];
```

在这里，s 将是一个 &str，包含字符串的前 4 个字节。之前，我们提到这些字符中的每一个都是 2 字节，这意味着 s 将是 Зд。

如果我们使用 `&hello[0..1]` 会发生什么？答案是：Rust 会在运行时 panic，就像在向量中访问无效索引一样：

```text
thread 'main' panicked at 'byte index 1 is not a char boundary; it is inside 'З' (bytes 0..2) of `Здравствуйте`', src/libcore/str/mod.rs:2188:4
```

你应该小心地使用范围来创建字符串切片，因为这样做可能会使你的程序崩溃。

### 用于遍历字符串的方法

幸运的是，你可以通过其他方式访问字符串中的元素。

如果你需要对单个 Unicode 标量值执行操作，最好的方法是使用 chars 方法。对 "नमस्ते" 调用 chars 会分离并返回六个 char 类型的值，你可以遍历结果以访问每个元素：

```rust
for c in "नमस्ते".chars() {
    println!("{}", c);
}
```

这段代码将打印以下内容：

```text
न
म
स
्
त
े
```

bytes 方法返回每个原始字节，这可能适合你的领域：

```rust
for b in "नमस्ते".bytes() {
    println!("{}", b);
}
```

这段代码将打印组成此 String 的 18 个字节：

```
224
164
// --snip--
165
135
```

但请记住，有效的 Unicode 标量值可能由多于 1 个字节组成。

从字符串获取字素簇很复杂，因此标准库不提供此功能。如果需要此功能，[https://crates.io/](https://crates.io/) 上有可用的 crates。

### 字符串并不那么简单

总结一下，字符串很复杂。不同的编程语言在如何向程序员呈现这种复杂性方面做出了不同的选择。Rust 选择将正确`处理 String`数据作为所有 Rust 程序的默认行为，这意味着程序员必须在前端更多地考虑如何处理 UTF-8 数据。这种权衡暴露了比其他编程语言更明显的字符串复杂性，但它防止你在开发生命周期的后期处理涉及非 ASCII 字符的错误。

让我们切换到稍微不那么复杂的东西：哈希表！

## 在哈希表中存储与键关联的值

我们常见的集合的最后一个是*哈希表*。类型 `HashMap<K, V>` 存储类型 `K` 的键到类型 `V` 的值的映射。它通过*哈希函数*来实现这一点，该函数确定如何将这些键和值放入内存中。许多编程语言支持这种数据结构，但它们通常使用不同的名称，例如 hash、map、object、hash table、dictionary 或 associative array，仅举几例。

当你想通过键（可以是任何类型）而不是像向量那样使用索引来查找数据时，哈希表非常有用。例如，在游戏中，你可以使用哈希表来跟踪每个团队的分数，其中每个键是团队名称，每个值是团队的分数。给定一个团队名称，你可以检索其分数。

我们将在本节中介绍哈希表的基本 API，但标准库中定义的 `HashMap<K, V>` 的函数中还隐藏着许多好东西。一如既往，请查阅标准库文档以获取更多信息。

### 创建新的哈希表

你可以使用 `new` 创建一个空哈希表，并使用 `insert` 添加元素。在列表 8-20 中，我们正在跟踪两个团队的成绩，它们的名称


是蓝色队和黄色队。蓝色队从 10 分开始，黄色队从 50 分开始。

```rust
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);
```

*列表 8-20：创建一个新的哈希映射并插入一些键和值*

注意，我们需要首先使用标准库 collections 模块中的 `HashMap`。在我们常用的三种集合中，这是使用频率最低的一种，因此它并未包含在预lude（prelude）中自动引入作用域的特性中。哈希映射在标准库中的支持也较少；例如，没有用于构建它们的内置宏。

与向量类似，哈希映射将其数据存储堆上。这个 `HashMap` 的键类型是 `String`，值的类型是 `i32`。与向量一样，哈希映射是同质的：所有键必须具有相同的类型，所有值必须具有相同的类型。

构建哈希映射的另一种方法是使用元组向量上的 `collect` 方法，其中每个元组由一个键及其值组成。`collect` 方法可以将数据收集到多种集合类型中，包括 `HashMap`。例如，如果我们团队名称和初始分数分别在两个独立的向量中，我们可以使用 `zip` 方法来创建一个元组向量，其中 "Blue" 与 10 配对，依此类推。然后，我们可以使用 `collect` 方法将该元组向量转换为哈希映射，如列表 8-21 所示。

```rust
use std::collections::HashMap;

let teams = vec![String::from("Blue"), String::from("Yellow")];
let initial_scores = vec![10, 50];

let scores: HashMap<_, _> = teams.iter().zip(initial_scores.iter()).collect();
```

*列表 8-21：从团队列表和分数列表创建哈希映射*

此处需要类型注解 `HashMap<_, _>`，因为可以收集到许多不同的数据结构中，除非指定，否则 Rust 不知道你想要哪种。然而，对于键和值类型的参数，我们使用下划线，Rust 可以根据向量中数据的类型推断哈希映射包含的类型。

## 哈希映射与所有权

对于实现了 `Copy` trait 的类型，例如 `i32`，值会被复制到哈希映射中。对于拥有的值，例如 `String`，值将被移动，并且哈希映射将成为这些值的所有者，如列表 8-22 所示。

```rust
use std::collections::HashMap;

let field_name = String::from("Favorite color");
let field_value = String::from("Blue");

let mut map = HashMap::new();
map.insert(field_name, field_value);
// field_name 和 field_value 在此时无效，尝试使用它们并查看你得到什么编译错误！
```

*列表 8-22：展示一旦插入，键和值即由哈希映射拥有*

在通过调用 `insert` 将变量 `field_name` 和 `field_value` 移动进哈希映射后，我们就无法再使用这两个变量了。

如果我们向哈希映射中插入值的引用，值就不会被移动进哈希映射。引用所指向的值必须至少在哈希映射有效的期间保持有效。我们将在第 192 页的“通过生命周期验证引用”中更详细地讨论这些问题。

## 访问哈希映射中的值

我们可以通过向 `get` 方法提供其键来获取哈希映射中的值，如列表 8-23 所示。

```rust
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);

let team_name = String::from("Blue");
let score = scores.get(&team_name);
```

*列表 8-23：访问存储在哈希映射中的蓝色队的分数*

在这里，`score` 将是与蓝色队关联的值，结果将是 `Some(10)`。结果被包裹在 `Some` 中，因为 `get` 返回 `Option<&V>`；如果哈希映射中没有该键的值，`get` 将返回 `None`。程序将需要以我们在第 6 章中介绍的某一种方式处理该 `Option`。

我们可以使用 `for` 循环，以与向量类似的方式遍历哈希映射中的每个键/值对：

```rust
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);

for (key, value) in &scores {
    println!("{}: {}", key, value);
}
```

此代码将以任意顺序打印每个键值对：

```
Yellow: 50
Blue: 10
```

## 更新哈希映射

虽然键和值的数量是可增长的，但每个键在同一时间只能关联一个值。当你想要更改哈希映射中的数据时，必须决定如何处理键已经分配了值的情况。你可以用新值替换旧值，完全忽略旧值。你可以保留旧值并忽略新值，仅当键*没有*值时才添加新值。或者你可以组合旧值和新值。让我们看看如何实现每一种方式！

### 覆盖值

如果我们向哈希映射中插入一个键和一个值，然后再次插入相同键但不同的值，与该键关联的值将被替换。尽管列表 8-24 中的代码调用了两次 *insert*，但哈希映射将只包含一个键值对，因为我们两次都为蓝色队的键插入了值。

```rust
use std::collections::HashMap;
let mut scores = HashMap::new();
scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Blue"), 25);
println!("{:?}", scores);
```

*列表 8-24：替换与特定键关联的值*

此代码将打印 `{"Blue": 25}`。原来的值 10 已被覆盖。

### 仅在键没有值时插入值

通常，我们需要检查特定键是否有值，如果没有，则为该键插入一个值。哈希映射有一个专门用于此目的的特殊 API，称为 *entry*，它将你要检查的键作为参数。*entry* 方法的返回值是一个枚举，称为 *Entry*，表示可能存在也可能不存在的值。假设我们要检查黄色队的键是否有关联的值。如果没有，我们希望插入值 50，蓝色队也是如此。使用 *entry* API，代码如列表 8-25 所示。

```rust
use std::collections::HashMap;

let mut scores = HashMap::new();
scores.insert(String::from("Blue"), 10);

scores.entry(String::from("Yellow")).or_insert(50);
scores.entry(String::from("Blue")).or_insert(50);

println!("{:?}", scores);
```

*列表 8-25：使用 entry 方法仅在键没有值时插入*

`Entry` 上的 `or_insert` 方法定义为：如果该键存在，则返回对应 `Entry` 键值的可变引用；如果不存在，则插入参数作为该键的新值并返回新值的可变引用。这种技术比我们自行编写逻辑要整洁得多，并且与借用检查器的配合也更好。

运行列表 8-25 中的代码将打印 `{"Yellow": 50, "Blue": 10}`。对 `entry` 的第一次调用将插入黄色队的键，值为 50，因为黄色队没有现有的值。对 `entry` 的第二次调用不会改变哈希映射，因为蓝色队已经拥有值 10。

### 基于旧值更新值

哈希映射的另一个常见用例是查找键的值，然后根据旧值更新它。例如，列表 8-26 展示了用于统计某些文本中每个单词出现次数的代码。我们使用以单词为键的哈希映射，并增加值以记录我们见过该单词的次数。如果是我们第一次见到某个单词，我们将首先插入值 0。

```rust
use std::collections::HashMap;

let text = "hello world wonderful world";

let mut map = HashMap::new();

for word in text.split_whitespace() {
    let count = map.entry(word).or_insert(0);
    *count += 1;
}

println!("{:?}", map);
```

*列表 8-26：使用存储单词和计数的哈希映射来统计单词出现的次数*

此代码将打印 `{"world": 2, "hello": 1, "wonderful": 1}`。`or_insert` 方法实际上返回该键值的可变引用（`&mut V`）。在这里我们将该可变引用存储在 `count` 变量中，因此为了

要为该值赋值，我们必须先使用星号（*）对 count 进行解引用。可变引用在 for 循环结束时离开作用域，因此所有这些更改都是安全的，并且被借用规则所允许。

### 哈希函数

默认情况下，`HashMap` 使用加密强度高的哈希函数，可以提供对拒绝服务（DoS）攻击的抵抗。这不是可用的最快哈希算法，但随着性能下降而带来的更好安全性，这一权衡是值得的。如果你分析代码的性能，并发现默认哈希函数对你的目的来说太慢，你可以通过指定不同的 `hasher` 来切换到另一个函数。`hasher` 是实现 `BuildHasher` 特征的类型。我们将在第 10 章讨论特征以及如何实现它们。你不一定需要从头实现自己的 hasher；https://crates.io/ 上有其他 Rust 用户共享的库，它们提供了实现许多常见哈希算法的 hasher。

## 总结

当你需要存储、访问和修改数据时，向量、字符串和哈希映射将为程序提供大量必要的功能。以下是一些你现在应该有能力解决的练习题：

-   给定一个整数列表，使用向量返回该列表的均值（平均值）、中位数（排序后位于中间位置的值）和众数（出现次数最多的值；这里哈希映射会很有帮助）。
-   将字符串转换为猪拉丁语。每个单词的第一个辅音字母被移到单词末尾，并添加“ay”，因此“first”变成“irst-fay”。以元音开头的单词则在末尾添加“hay”（“apple”变成“apple-hay”）。请记住关于 UTF-8 编码的细节！
-   使用哈希映射和向量，创建一个文本界面，允许用户将员工姓名添加到公司的某个部门。例如，“将 Sally 添加到工程部”或“将 Amir 添加到销售部”。然后让用户检索某个部门的所有人员名单，或按部门检索公司所有人员名单，并按字母顺序排序。

标准库 API 文档介绍了向量、字符串和哈希映射具有的、对这些练习有帮助的方法！

我们即将进入更复杂的程序，其中操作可能会失败，因此现在是讨论错误处理的绝佳时机。我们接下来就会讨论！

# 9 错误处理

![](img/bbd319a26287a2bfc6b979b7d4f184a4_182_0.png)

Rust 对可靠性的承诺也延伸到了错误处理。错误是软件中不可避免的事实，因此 Rust 提供了许多特性来处理出现问题的情形。在许多情况下，Rust 要求你承认错误发生的可能性，并在你的代码能够编译之前采取一些行动。这一要求使你的程序更加健壮，因为它确保你在将代码部署到生产环境之前就能发现错误并妥善处理它们！

Rust 将错误分为两大类：*可恢复的* 和 *不可恢复的* 错误。对于可恢复的错误，例如文件未找到错误，向用户报告问题并重试操作是合理的。不可恢复的错误始终是 bug 的症状，例如试图访问数组末尾之外的位置。

大多数语言不会区分这两类错误，而是使用异常等机制以相同方式处理它们。Rust 没有异常。相反，它使用 `Result<T, E>` 类型处理可恢复的错误，并使用 `panic!` 宏在程序遇到不可恢复的错误时停止执行。本章首先介绍调用 `panic!`，然后讨论返回 `Result<T, E>` 值。此外，我们还将探讨在决定是尝试从错误中恢复还是停止执行时需要考虑的因素。

## 不可恢复的错误与 panic!

有时，你的代码中会发生糟糕的事情，而你对此无能为力。在这种情况下，Rust 提供了 `panic!` 宏。当 `panic!` 宏执行时，你的程序将打印失败消息，展开并清理栈，然后退出。这最常发生在检测到某种 bug，而程序员不清楚如何处理该错误时。

> **展开栈或在响应 panic 时中止**
>
> 默认情况下，当发生 panic 时，程序会开始 *展开*，这意味着 Rust 会沿栈向上回溯，并清理它遇到的每个函数中的数据。但这种回溯和清理工作量很大。另一种选择是立即 *中止*，这会结束程序而不进行清理。程序当时使用的内存随后需要由操作系统清理。如果你的项目需要让生成的二进制文件尽可能小，你可以通过在 *Cargo.toml* 文件的相应 `[profile]` 部分中添加 `panic = 'abort'`，在 panic 时从展开切换为中止。例如，如果你希望在发布模式下 panic 时中止，请添加以下内容：
>
> ```toml
> [profile.release]
> panic = 'abort'
> ```

让我们尝试在一个简单程序中调用 `panic!`：

*src/main.rs*

```rust
fn main() {
    panic!("crash and burn");
}
```

当你运行程序时，你会看到类似以下内容：

```console
$ cargo run
   Compiling panic v0.1.0 (file:///projects/panic)
    Finished dev [unoptimized + debuginfo] target(s) in 0.25 secs
     Running `target/debug/panic`
thread 'main' panicked at 'crash and burn', src/main.rs:2:5
note: Run with `RUST_BACKTRACE=1` for a backtrace.
```

对 `panic!` 的调用导致了最后两行中包含的错误消息。第一行显示了我们的 panic 消息以及源代码中发生 panic 的位置：*src/main.rs:2:5* 表示它是 *src/main.rs* 文件的第二行第五个字符。

在这种情况下，所指示的行是我们代码的一部分，如果我们转到该行，就会看到 `panic!` 宏调用。在其他情况下，`panic!` 调用可能位于我们的代码所调用的代码中，错误消息报告的文件名和行号将是调用 `panic!` 宏的其他人的代码，而不是最终导致 `panic!` 调用的我们的代码行。我们可以使用 `panic!` 调用所来自的函数的回溯，来找出我们的代码中导致问题的部分。我们接下来会更详细地讨论什么是回溯。

### 使用 *panic!* 回溯

让我们看另一个例子，看看当 `panic!` 调用由于我们代码中的 bug 而来自库，而不是来自我们的代码直接调用该宏时是什么样子。清单 9-1 包含一些代码，尝试通过索引访问向量中的元素。

`src/main.rs`

```rust
fn main() {
    let v = vec![1, 2, 3];

    v[99];
}
```

*清单 9-1：尝试访问向量末尾之外的元素，这将导致调用 panic!*

在这里，我们尝试访问向量的第 100 个元素（其索引为 99，因为索引从零开始），但它只有 3 个元素。在这种情况下，Rust 会发生 panic。使用 `[]` 本应返回一个元素，但如果你传入无效的索引，Rust 在这里无法返回任何正确的元素。

其他语言（如 C）在这种情况下会尝试给你确切要求的东西，即使那并不是你想要的：你会得到内存中对应于向量中该元素的位置上的任何内容，即使该内存并不属于向量。这称为 *缓冲区过度读取*，如果攻击者能够操纵索引，以读取存储在数组之后、他们不应被允许读取的数据，就可能导致安全漏洞。

为了保护你的程序免受此类漏洞的影响，如果你尝试读取不存在索引处的元素，Rust 将停止执行并拒绝继续。让我们试一试，看看结果：

```text
$ cargo run
   Compiling panic v0.1.0 (file:///projects/panic)
```

## 可恢复的错误与 Result

Finished dev [unoptimized + debuginfo] target(s) in 0.27 secs
Running `target/debug/panic`
thread 'main' panicked at 'index out of bounds: the len is 3 but the index is 99', libcore/slice/mod.rs:2448:10
note: Run with `RUST_BACKTRACE=1` for a backtrace.

这个错误指向了一个不是我们编写的文件。libcore/slice/mod.rs。这是 Rust 源代码中 slice 的实现。当我们对向量 v 使用 [] 时运行的代码位于 libcore/slice/mod.rs 中，panic 实际上就发生在这里。

下一行 note 告诉我们，可以设置 RUST_BACKTRACE 环境变量，以获取导致错误的确切回溯。回溯是到达这一点所调用的所有函数的列表。Rust 中的回溯与其他语言中的工作方式相同：阅读回溯的关键是自上而下阅读，直到看到你自己编写的文件。那就是问题起源的地方。提到你的文件的行上方的行是你的代码调用的代码；下方的行是调用你的代码的代码。这些行可能包括 Rust 核心代码、标准库代码或你正在使用的 crate。让我们尝试通过将 RUST_BACKTRACE 环境变量设置为除 0 之外的任何值来获取回溯。清单 9-2 显示了类似你将看到的输出。

```
$ RUST_BACKTRACE=1 cargo run
    Finished dev [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/panic`
thread 'main' panicked at 'index out of bounds: the len is 3 but the index is 99', libcore/slice/mod.rs:2448:10
stack backtrace:
   0: std::sys::unix::backtrace::tracing::imp::unwind_backtrace
             at libstd/sys/unix/backtrace/tracing/gcc_s.rs:49
   1: std::sys_common::backtrace::print
             at libstd/sys_common/backtrace.rs:71
             at libstd/sys_common/backtrace.rs:59
   2: std::panicking::default_hook::{{closure}}
             at libstd/panicking.rs:211
   3: std::panicking::default_hook
             at libstd/panicking.rs:227
   4: <std::panicking::begin_panic::PanicPayload<A> as core::panic::BoxMeUp>::get
             at libstd/panicking.rs:476
   5: std::panicking::continue_panic_fmt
             at libstd/panicking.rs:390
   6: std::panicking::try::do_call
             at libstd/panicking.rs:325
   7: core::ptr::drop_in_place
             at libcore/panicking.rs:77
   8: core::ptr::drop_in_place
             at libcore/panicking.rs:59
   9: <usize as core::slice::SliceIndex<[T]>>::index
             at libcore/slice/mod.rs:2448
  10: core::slice::<impl core::ops::index::Index<I> for [T]>::index
             at libcore/slice/mod.rs:2316
  11: <alloc::vec::Vec<T> as core::ops::index::Index<I>>::index
             at liballoc/vec.rs:1653
  12: panic::main
             at src/main.rs:4
  13: std::rt::lang_start::{{closure}}
             at libstd/rt.rs:74
  14: std::panicking::try::do_call
             at libstd/panicking.rs:310
  15: macho_symbol_search
             at libpanic_unwind/lib.rs:102
  16: std::alloc::default_alloc_error_hook
             at libstd/panicking.rs:289
             at libstd/panicking.rs:392
             at libstd/rt.rs:58
  17: std::rt::lang_start
             at libstd/rt.rs:74
  18: panic::main
```

*清单 9-2. 当环境变量 RUST_BACKTRACE 被设置时，由 panic! 调用生成的回溯*

输出真多！你可能看到的确切输出会因操作系统和 Rust 版本而异。要获得包含这些信息的回溯，必须启用调试符号。当使用 cargo build 或 cargo run 而不带 --release 标志时，调试符号默认启用，就像我们这里一样。

在清单 9-2 的输出中，回溯的第 12 行指向我们项目中导致问题的行：*src/main.rs* 的第 4 行。如果我们不希望程序 panic，那么第一条提到我们编写的文件的行所指向的位置就是我们应该开始调查的地方。在清单 9-1 中，我们故意编写了会 panic 的代码来演示如何使用回溯，修复 panic 的方法是不要从只包含 3 个项的向量中请求索引 99 处的元素。将来当你的代码 panic 时，你需要弄清楚代码正在对什么值执行什么操作而导致 panic，以及代码应该改为做什么。

我们将在第 164 页的“要 panic! 还是不要 panic!”中回到 panic!，以及我们应该和不应该使用 panic! 来处理错误条件。接下来，我们将看看如何使用 Result 从错误中恢复。

大多数错误并没有严重到需要完全停止程序。有时，当函数失败时，原因是你能够轻松解释和响应的。例如，如果你尝试打开一个文件，而该操作因为文件不存在而失败，你可能想要创建该文件，而不是终止进程。

回想第 17 页的“使用 Result 类型处理潜在失败”，Result 枚举被定义为具有两个变体，Ok 和 Err，如下所示：

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

T 和 E 是泛型类型参数；我们将在第 10 章中更详细地讨论泛型。你现在需要知道的是，T 表示在 Ok 变体中成功情况下将返回的值的类型，E 表示在 Err 变体中失败情况下将返回的错误类型。因为 Result 具有这些泛型类型参数，我们可以在许多不同的情况下使用 Result 类型以及标准库在其上定义的函数，在这些情况下我们想要返回的成功值和错误值可能不同。

让我们调用一个可能失败、因而返回 Result 值的函数。在清单 9-3 中，我们尝试打开一个文件。

```rust
src/main.rs

use std::fs::File;

fn main() {
    let f = File::open("hello.txt");
}
```

*清单 9-3：打开文件*

我们怎么知道 File::open 返回 Result？我们可以查看标准库 API 文档，或者我们可以问编译器！如果我们给 f 一个我们知道不是函数返回类型的类型注解，然后尝试编译代码，编译器会告诉我们类型不匹配。错误消息随后会告诉我们 f 的类型是什么。让我们试试！我们知道 File::open 的返回类型不是 u32 类型，所以让我们把 let f 语句改成这样：

```rust
let f: u32 = File::open("hello.txt");
```

现在尝试编译会给我们以下输出：

```
error[E0308]: mismatched types
 --> src/main.rs:4:18
  |
4 |     let f: u32 = File::open("hello.txt");
  |                  ^^^^^^^^^^^^^^^^^^^^^^^ expected u32, found enum
  |                  `std::result::Result`
  |
  = note: expected type `u32`
             found type `std::result::Result<std::fs::File, std::io::Error>`
```

这告诉我们 File::open 函数的返回类型是 Result<T, E>。这里泛型参数 T 已填入成功值的类型 std::fs::File，它是一个文件句柄。错误值中使用的 E 类型是 std::io::Error。

这个返回类型意味着对 File::open 的调用可能成功并返回一个我们可以从中读取或写入的文件句柄。函数调用也可能失败：例如，文件可能不存在，或者我们可能没有访问该文件的权限。File::open 函数需要有一种方式告诉我们它是成功还是失败，同时给我们文件句柄或错误信息。这些信息正是 Result 枚举所传达的。

在 File::open 成功的情况下，变量 f 中的值将是一个包含文件句柄的 Ok 实例。在失败的情况下，f 中的值将是一个包含有关发生错误种类的更多信息的 Err 实例。

我们需要在清单 9-3 的代码中添加内容，以根据 File::open 返回的值采取不同的操作。清单 9-4 展示了使用基本工具 match 表达式处理 Result 的一种方式，我们在第 6 章中讨论过。

`src/main.rs`

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt");

    let f = match f {
        Ok(file) => file,
        Err(error) => {
            panic!("Problem opening the file: {:?}", error)
        },
    };
}
```

*清单 9-4：使用 match 表达式处理可能返回的 Result 变体*

注意，与 Option 枚举一样，Result 枚举及其变体已由 prelude 引入作用域，因此我们不需要在 match 分支中的 Ok 和 Err 变体之前指定 Result::。

这里我们告诉 Rust，当结果是 Ok 时，从 Ok 变体中返回内部文件值，然后我们将该文件句柄值赋给变量 f。在 match 之后，我们可以使用文件句柄进行读取或写入。

match 的另一个分支处理我们从 File::open 得到 Err 值的情况。在此示例中，我们选择调用 panic! 宏。如果当前目录中没有名为 hello.txt 的文件并且我们运行此代码，我们将看到 panic! 宏的以下输出：

```
thread 'main' panicked at 'Problem opening the file: Error { repr: Os { code:
2, message: "No such file or directory" } }', src/main.rs:9:12
```

像往常一样，此输出准确地告诉我们出了什么问题。




## 匹配不同的错误

清单 9-4 中的代码无论 File::open 因何失败都会 panic!。我们真正想做的是针对不同失败原因采取不同操作：如果 File::open 失败是因为文件不存在，我们希望创建该文件并返回新文件的句柄。如果 File::open 因任何其他原因失败——例如，我们没有打开该文件的权限——我们仍希望代码像清单 9-4 中那样 panic!。请查看清单 9-5，它添加了一个内层 match 表达式。

`src/main.rs`

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let f = File::open("hello.txt");

    let f = match f {
        Ok(file) => file,
        Err(error) => match error.kind() {
            ErrorKind::NotFound => match File::create("hello.txt") {
                Ok(fc) => fc,
                Err(e) => panic!("Problem creating the file: {:?}", e),
            },
            other_error => panic!("Problem opening the file: {:?}", other_error),
        },
    };
}
```

*清单 9-5：以不同方式处理不同类型的错误*

File::open 在 Err 变体内部返回的值的类型是 io::Error，这是标准库提供的一个结构体。该结构体有一个 kind 方法，我们可以调用它来获取一个 io::ErrorKind 值。枚举 io::ErrorKind 由标准库提供，其变体表示 io 操作可能产生的不同类型的错误。我们要使用的变体是 ErrorKind::NotFound，它表示我们尝试打开的文件尚不存在。因此我们对 f 进行 match，但我们也对 error.kind() 进行内层 match。

我们在内层 match 中要检查的条件是 error.kind() 返回的值是否为 ErrorKind 枚举的 NotFound 变体。如果是，我们就尝试用 File::create 创建文件。

然而，由于 File::create 也可能失败，我们需要在内层 match 表达式中添加第二个分支。当文件无法创建时，会打印不同的错误消息。外层 match 的第二个分支保持不变，因此对于除文件缺失错误之外的任何错误，程序都会 panic。

这是很多 match！match 表达式非常有用，但也非常原始。在第 13 章中，你将学习闭包；Result<T, E> 类型有许多接受闭包并使用 match 表达式实现的方法。使用这些方法会使你的代码更简洁。更有经验的 Rust 程序员可能会写这段代码来代替清单 9-5：

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let f = File::open("hello.txt").unwrap_or_else(|error| {
        if error.kind() == ErrorKind::NotFound {
            let created = File::create("hello.txt").unwrap_or_else(|error| {
                panic!("Problem creating the file: {}", error);
            });
            created
        } else {
            panic!("Problem opening the file: {}", error);
        }
    });
}
```

尽管这段代码的行为与清单 9-5 相同，但它不包含任何 match 表达式，而且更易读。在你读完第 13 章后，请回到这个示例，并在标准库文档中查阅 `unwrap_or_else` 方法。当你处理错误时，还有更多这样的方法可以清理庞大的嵌套 match 表达式。

## 出错时 panic 的快捷方式：unwrap 和 expect

使用 match 效果足够好，但它可能有点冗长，而且并不总能很好地传达意图。`Result<T, E>` 类型定义了许多辅助方法来完成各种任务。其中一个名为 `unwrap` 的方法是一个快捷方法，其实现方式就像我们在清单 9-4 中编写的 match 表达式。如果 Result 值是 Ok 变体，unwrap 将返回 Ok 内部的值。如果 Result 是 Err 变体，unwrap 将为我们调用 panic! 宏。下面是一个 unwrap 实际用法的示例：

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt").unwrap();
}
```

如果我们在没有 *hello.txt* 文件的情况下运行这段代码，我们将看到 `unwrap` 方法所调用的 panic! 产生的错误消息：

```text
thread 'main' panicked at 'called `Result::unwrap()` on an `Err` value: Error { repr: Os { code: 2, message: "No such file or directory" } }', /src/libcore/result.rs:906:4
```

另一个与 unwrap 类似的方法 expect 还允许我们选择 panic! 错误消息。使用 expect 代替 unwrap 并提供良好的错误消息可以传达你的意图，并使追踪 panic 的来源更容易。expect 的语法如下所示：

`src/main.rs`

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt").expect("Failed to open hello.txt");
}
```

我们使用 expect 的方式与 unwrap 相同：返回文件句柄或调用 panic! 宏。expect 在调用 panic! 时使用的错误消息将是我们传递给 expect 的参数，而不是 unwrap 使用的默认 panic! 消息。如下所示：

```text
thread 'main' panicked at 'Failed to open hello.txt: Error { repr: Os { code: 2, message: "No such file or directory" } }', /src/libcore/result.rs:906:4
```

由于这条错误消息以我们指定的文本 Failed to open hello.txt 开头，因此更容易找到代码中这条错误消息的来源。如果我们在多个地方使用 unwrap，可能就需要花更多时间才能准确找出是哪个 unwrap 导致了 panic，因为所有导致 panic 的 unwrap 调用都会打印相同的消息。

### 传播错误

当你编写一个函数，其实现调用了可能失败的东西时，与其在这个函数内部处理错误，你可以将错误返回给调用代码，让它决定该做什么。这被称为*传播*错误，并且会给调用代码更多控制权，因为调用代码所在的位置可能拥有比你代码上下文中可用的更多信息或逻辑，来决定应如何处理错误。

例如，清单 9-6 展示了一个从文件中读取用户名的函数。如果文件不存在或无法读取，该函数会将这些错误返回给调用它的代码。

`src/main.rs`

```rust
use std::io;
use std::io::Read;
use std::fs::File;

fn read_username_from_file() -> Result<String, io::Error>❶ {
    let f = File::open("hello.txt")❷;

    let mut f = match f {
        Ok(file) => file,
        Err(e) => return Err(e),
    };

    let mut s = String::new();❸

    match f.read_to_string(&mut s) {
        Ok(_) => Ok(s),
        Err(e) => Err(e),
    }
}
```

清单 9-6：一个使用 match 将错误返回给调用代码的函数

这个函数可以用更短的方式编写，但我们将先手动完成其中大部分内容，以便探索错误处理；最后，我们会展示更短的写法。我们先看看该函数的返回类型：`Result<String, io::Error>`。这意味着该函数返回一个 `Result<T, E>` 类型的值，其中泛型参数 `T` 被具体类型 `String` 填充，泛型类型 `E` 被具体类型 `io::Error` 填充。如果该函数没有任何问题地成功，调用该函数的代码将收到一个 `Ok` 值，其中包含一个 `String`——该函数从文件中读取的用户名。如果该函数遇到任何问题，调用该函数的代码将收到一个 `Err` 值，其中包含一个 `io::Error` 实例，该实例包含有关问题是什么的更多信息。我们选择 `io::Error` 作为该函数的返回类型，因为它恰好是该函数体中我们调用的两个可能失败的操作所返回的错误值的类型：`File::open` 函数和 `read_to_string` 方法。

函数体首先调用 `File::open` 函数。然后我们使用一个类似于清单 9-4 中 match 的 match 来处理返回的 `Result` 值，只是在 `Err` 情况下不调用 panic!，而是提前从该函数返回，并将 `File::open` 的错误值作为该函数的错误值传回给调用代码。如果 `File::open` 成功，我们就将文件句柄存储在变量 `f` 中并继续。

然后我们在变量 `s` 中创建一个新的 `String`，并调用 `f` 中文件句柄上的 `read_to_string` 方法，将文件内容读入 `s`。`read_to_string` 方法也返回一个 `Result`，因为它可能失败，即使 `File::open` 成功了。因此我们需要另一个 match 来处理该 `Result`：如果 `read_to_string` 成功，那么我们的函数就成功了，我们返回现在位于 `s` 中的文件用户名，并用 `Ok` 包装。如果 `read_to_string` 失败，我们就以与处理 `File::open` 返回值的 match 中返回 `err` 值相同的方式返回 `err` 值。不过，我们不需要显式写 `return`，因为这是函数中的最后一个表达式。

调用这段代码的代码随后将处理获得一个包含用户名的 `Ok` 值或一个包含 `io::Error` 的 `Err` 值。我们不知道调用代码会对这些值做什么。如果调用代码得到一个 `Err` 值，它可能调用 `panic!` 并使程序崩溃、使用默认用户名，或者从文件之外的某个地方查找用户名，等等。我们没有足够的信息来了解调用代码实际上想做什么，因此我们将所有成功或错误信息向上传播，让它适当地处理。

这种传播错误的模式在 Rust 中非常常见，因此 Rust 提供了问号运算符 `?` 来使这更容易。




## 错误传播的捷径：`?` 运算符

清单 9-7 展示了一个 `read_username_from_file` 的实现，其功能与清单 9-6 中的实现相同，但这个实现使用了 `?` 运算符。

```rust
use std::io;
use std::io::Read;
use std::fs::File;

fn read_username_from_file() -> Result<String, io::Error> {
    let mut f = File::open("hello.txt")?;
    let mut s = String::new();
    f.read_to_string(&mut s)?;
    Ok(s)
}
```

清单 9-7 一个使用 `?` 运算符将错误返回给调用代码的函数

放在 `Result` 值后面的 `?` 被定义为几乎以与清单 9-6 中我们定义的用于处理 `Result` 值的 `match` 表达式相同的方式工作。如果 `Result` 的值是 `Ok`，那么 `Ok` 内部的值将从此表达式返回，程序将继续执行。如果值是 `Err`，那么 `Err` 将从整个函数返回，就像我们使用了 `return` 关键字一样，从而将错误值传播给调用代码。

清单 9-6 中的 `match` 表达式与 `?` 运算符所做的事情有一个区别：对其调用 `?` 运算符的错误值会经过 `from` 函数，该函数定义在标准库的 `From` trait 中，用于将错误从一种类型转换为另一种类型。当 `?` 运算符调用 `from` 函数时，接收到的错误类型会被转换为当前函数返回类型中定义的错误类型。当函数返回一种错误类型来表示函数可能失败的所有方式时，这很有用，即使某些部分可能出于许多不同原因而失败。只要每种错误类型都实现了 `from` 函数来定义如何将其自身转换为返回的错误类型，`?` 运算符就会自动处理转换。

在清单 9-7 的上下文中，`File::open` 调用末尾的 `?` 会将 `Ok` 内部的值返回给变量 `f`。如果发生错误，`?` 运算符将提前从整个函数返回，并将任何 `Err` 值交给调用代码。同样的情况也适用于 `read_to_string` 调用末尾的 `?`。

`?` 运算符消除了大量样板代码，使这个函数的实现更简单。我们甚至可以通过在 `?` 之后立即链式调用方法来进一步缩短这段代码，如清单 9-8 所示。

```rust
use std::io;
use std::io::Read;
use std::fs::File;

fn read_username_from_file() -> Result<String, io::Error> {
    let mut s = String::new();

    File::open("hello.txt").read_to_string(&mut s)?;

    Ok(s)
}
```

*清单 9-8。在 ? 运算符后链式调用方法*

我们已经将 `s` 中新建 `String` 的操作移到了函数开头；这部分没有改变。我们不再创建变量 `f`，而是将 `read_to_string` 的调用直接链接到 `File::open("hello.txt")?` 的结果上；我们仍然在 `read_to_string` 调用末尾保留一个 `?`，并且当 `File::open` 和 `read_to_string` 都成功而不是返回错误时，我们仍然返回一个包含 `s` 中用户名的 `Ok` 值。其功能再次与清单 9-6 和清单 9-7 中的相同；这只是编写它的另一种不同且更顺手的方式。

说到编写这个函数的不同方式，清单 9-9 展示了一种可以让它更短的方法：

src/main.rs

```rust
use std::io;
use std::fs;

fn read_username_from_file() -> Result<String, io::Error> {
    fs::read_to_string("hello.txt")
}
```

*清单 9-9。使用 fs::read_to_string 而不是先打开再读取文件*

将文件读取到字符串中是一种常见操作，因此 Rust 提供了方便的 `fs::read_to_string` 函数，它会打开文件、创建一个新的 `String`、读取文件内容、将内容放入该 `String` 并返回它。当然，使用 `fs::read_to_string` 没有给我们机会解释所有错误处理，所以我们先用了更长的方式。

### `?` 运算符只能用于返回 `Result` 的函数

`?` 运算符只能用于返回类型为 `Result` 的函数，因为它被定义为以与清单 9-6 中我们定义的 `match` 表达式相同的方式工作。`match` 中要求返回类型为 `Result` 的部分是 `return Err(e)`，因此函数的返回类型必须是 `Result`，才能与此返回兼容。

让我们看看如果在 `main` 函数中使用 `?` 运算符会发生什么，你应该记得 `main` 的返回类型是 `()`：

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt")?;
}
```

当我们编译这段代码时，会得到以下错误信息：

```text
error[E0277]: the `?` operator can only be used in a function that returns `Result` or `Option` (or another type that implements `std::ops::Try`)
  --> src/main.rs:4:13
   |
 4 |     let f = File::open("hello.txt")?;
   |             ^^^^^^^^^^^^^^^^^^^^^^^^ cannot use the `?` operator in a function that returns `()`
   |
   = help: the trait `std::ops::Try` is not implemented for `()`
   = note: required by `std::ops::Try::from_error`
```

这个错误指出，我们只允许在返回 `Result<T, E>` 的函数中使用 `?` 运算符。当你在一个不返回 `Result<T, E>` 的函数中编写代码，并且想在调用其他返回 `Result<T, E>` 的函数时使用 `?` 时，你有两个选择来解决这个问题。一种技术是在没有限制阻止的情况下，将函数的返回类型改为 `Result<T, E>`。另一种技术是使用 `match` 或 `Result<T, E>` 的某个方法，以任何合适的方式处理 `Result<T, E>`。

`main` 函数是特殊的，其返回类型必须是什么有限制。`main` 的一个有效返回类型是 `()`，并且方便的是，另一个有效返回类型是 `Result<T, E>`，如下所示：

```rust
use std::error::Error;
use std::fs::File;

fn main() -> Result<(), Box<dyn Error>> {
    let f = File::open("hello.txt")?;

    Ok(())
}
```

`Box<dyn Error>` 类型被称为 trait 对象，我们将在第 375 页的“使用允许不同类型值的 trait 对象”中讨论它。现在，你可以将 `Box<dyn Error>` 理解为“任何类型的错误”。在具有此返回类型的 `main` 函数中使用 `?` 是允许的。

既然我们已经讨论了调用 `panic!` 或返回 `Result` 的细节，让我们回到如何决定在哪些情况下适合使用哪一个的话题。

## 要 panic! 还是不要 panic！

那么，你如何决定何时应该调用 `panic!`，何时应该返回 `Result`？当代码 panic 时，没有办法恢复。你可以对任何错误情况调用 `panic!`，无论是否有恢复的可能，但这样你就是代表调用你代码的代码做出决定，认为某种情况不可恢复。当你选择返回 `Result` 值时，你是在给调用代码提供选项，而不是替它做决定。调用代码可以选择以适合其情况的方式尝试恢复，或者它可以决定在这种情况下 `Err` 值是不可恢复的，因此它可以调用 `panic!`，将你可恢复的错误变成不可恢复的错误。因此，当你定义一个可能失败的函数时，返回 `Result` 是一个好的默认选择。

在少数情况下，编写会 panic 的代码而不是返回 `Result` 更合适。让我们探讨为什么在示例、原型代码和测试中 panic 是合适的。然后我们将讨论编译器无法判断失败不可能发生，但作为人类你可以判断的情况。本章将以一些关于如何决定是否在库代码中 panic 的一般性指南作为结尾。

### 示例、原型代码和测试

当你编写示例来说明某个概念时，在示例中也包含健壮的错误处理代码可能会使示例不够清晰。在示例中，人们理解对 `unwrap` 这类可能 panic 的方法的调用只是占位符，表示你希望应用程序处理错误的方式，而这种方式可能因代码其余部分所做的事情而有所不同。

类似地，在原型设计阶段，在你准备好决定如何处理错误之前，`unwrap` 和 `expect` 方法非常方便。它们会在你的代码中留下清晰的标记，供你准备好让程序更健壮时使用。

如果测试中某个方法调用失败，你会希望整个测试失败，即使该方法不是被测功能。因为 `panic!` 是测试被标记为失败的方式，所以调用 `unwrap` 或 `expect` 正是应该发生的事情。

### 你比编译器拥有更多信息的情况

当你有一些其他逻辑确保 `Result` 将具有 `Ok` 值，但该逻辑不是编译器能理解的东西时，调用 `unwrap` 也是合适的。你仍然会有一个需要处理的 `Result` 值：无论你调用什么操作，它总体上仍然有可能失败，尽管在你的特定情况下这在逻辑上是不可能的。如果你可以通过手动检查代码来确保你永远不会遇到 `Err` 变体，那么调用 `unwrap` 是完全可接受的。下面是一个例子：

```rust
use std::net::IpAddr;

let home: IpAddr = "127.0.0.1".parse().unwrap();
```

我们通过解析一个硬编码字符串来创建 `IpAddr` 实例。我们可以看到 `127.0.0.1` 是一个有效的 IP 地址，因此在这里使用 `unwrap` 是可以接受的。然而，拥有一个硬编码的有效字符串并不会改变 `parse` 方法的返回类型：我们仍然会得到一个 `Result` 值，并且编译器仍然会让我们处理这个 `Result`，就好像 `Err` 变体是一种可能性一样，因为编译器不够聪明，无法看出这个字符串始终是一个有效的 IP 地址。



地址。如果 IP 地址字符串来自用户，而不是硬编码到程序中，因此*确实*有可能失败，那么我们肯定希望改为以更健壮的方式处理 `Result`。

## 错误处理指南

当你的代码可能进入坏状态时，建议让代码 panic。在此上下文中，*坏状态*是指某个假设、保证、契约或不变式被破坏的情况，例如无效值、矛盾值或缺失值被传入你的代码——并且还满足以下一项或多项条件：

- 这种坏状态并不是*预期*偶尔会发生的。
- 此后的代码需要依赖不处于这种坏状态。
- 没有好的办法在你使用的类型中编码这一信息。

如果有人调用你的代码并传入没有意义的值，最好的选择可能是调用 `panic!`，提醒使用你的库的人其代码中存在 bug，以便他们在开发期间修复。类似地，如果你调用的外部代码不受你控制，并且它返回了你无法修复的无效状态，那么 `panic!` 通常也是合适的。

然而，当失败是预期之内的情况时，返回 `Result` 比调用 `panic!` 更合适。示例包括解析器收到格式错误的数据，或 HTTP 请求返回表示你已触及速率限制的状态。在这些情况下，返回 `Result` 表示失败是一种预期可能发生的情况，调用代码必须决定如何处理。

当你的代码对值执行操作时，代码应首先验证这些值是否有效，如果值无效则 panic。这主要是出于安全原因：尝试对无效数据执行操作可能会使你的代码暴露于漏洞。这也是标准库在你尝试越界访问内存时会调用 `panic!` 的主要原因：尝试访问不属于当前数据结构的内存是一个常见的安全问题。函数通常有*契约*：只有输入满足特定要求时，其行为才得到保证。当契约被违反时 panic 是合理的，因为契约违反始终表明调用方存在 bug，而且这不是你希望调用代码必须显式处理的一类错误。事实上，调用代码没有合理的恢复方式；调用方*程序员*需要修复代码。函数的契约，尤其是违反契约会导致 panic 的情况，应在其 API 文档中说明。

然而，在所有函数中放置大量错误检查会冗长且烦人。幸运的是，你可以使用 Rust 的类型系统（以及编译器进行的类型检查）来替你完成许多检查。如果你的函数以特定类型作为参数，你就可以继续编写代码逻辑，因为知道编译器已经确保你拥有有效值。例如，如果你使用的是某个类型而不是 `Option`，你的程序期望拥有*某个值*而不是*没有值*。这样你的代码就不必处理 `Some` 和 `None` 两个变体对应的两种情况：它只需要处理确定拥有值的一种情况。试图向你的函数传入空值的代码甚至无法编译，因此你的函数不必在运行时检查这种情况。另一个例子是使用 `u32` 这样的无符号整数类型，它可以确保参数永远不为负数。

## 创建用于验证的自定义类型

让我们把使用 Rust 类型系统确保拥有有效值的想法再推进一步，看看如何创建用于验证的自定义类型。回想第 2 章中的猜数字游戏，我们的代码要求用户猜一个 1 到 100 之间的数字。在将用户的猜测与秘密数字比较之前，我们从未验证过用户的猜测是否在这些数字之间；我们只验证了猜测是正数。在这种情况下，后果并不严重：我们输出“太高”或“太低”仍然是正确的。但如果能引导用户进行有效猜测，并且在用户猜测的数字超出范围时采取不同行为，而不是在用户输入例如字母时采取不同行为，那将是一个有用的改进。

一种做法是将猜测解析为 `i32` 而不是仅解析为 `u32`，以允许可能为负数的数字，然后添加对数字是否在范围内的检查，如下所示：

```rust
loop {
    // --snip--

    let guess: i32 = match guess.trim().parse() {
        Ok(num) => num,
        Err(_) => continue,
    };

    if guess < 1 || guess > 100 {
        println!("The secret number will be between 1 and 100.");
        continue;
    }

    match guess.cmp(&secret_number) {
        // --snip--
    }
}
```

`if` 表达式检查我们的值是否超出范围，告知用户问题所在，并调用 `continue` 开始循环的下一次迭代并请求另一次猜测。在 `if` 表达式之后，我们就可以继续比较 `guess` 和秘密数字，因为知道 `guess` 在 1 到 100 之间。

然而，这不是一个理想的解决方案：如果程序只对 1 到 100 之间的值进行操作是绝对关键的，并且它有许多函数都有这一要求，那么在每个函数中都放置这样的检查会很繁琐（而且可能影响性能）。

相反，我们可以创建一个新类型，并将验证放在一个用于创建该类型实例的函数中，而不是在各处重复验证。这样，函数就可以安全地在其签名中使用新类型，并自信地使用它们接收到的值。示例 9-10 展示了一种定义 `Guess` 类型的方式：只有当 `new` 函数接收到 1 到 100 之间的值时，才会创建 `Guess` 的实例。

```
pub struct Guess {
    value: i32,
}

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 || value > 100 {
            panic!("Guess value must be between 1 and 100, got {}.", value);
        }

        Guess {
            value
        }
    }

    pub fn value(&self) -> i32 {
        self.value
    }
}
```

示例 9-10：一个 `Guess` 类型，它只会继续处理 1 到 100 之间的值

首先，我们定义一个名为 `Guess` 的结构体，它有一个名为 `value` 的字段，用于保存 `i32`。数字将存储在这里。

然后，我们在 `Guess` 上实现一个名为 `new` 的关联函数，用于创建 `Guess` 值的实例。该函数被定义为有一个名为 `value`、类型为 `i32` 的参数，并返回一个 `Guess`。`new` 函数体中的代码会测试以确保该值在 1 到 100 之间。如果它没有通过此测试，我们就调用 `panic!`，这会提醒编写调用代码的程序员：他们有一个需要修复的 bug，因为用此范围之外的值创建 `Guess` 会违反 `Guess::new` 所依赖的契约。`Guess::new` 可能 panic 的条件应在其面向公众的 API 文档中讨论；我们将在第 14 章介绍在你创建的 API 文档中表明可能发生 `panic!` 的文档约定。如果 `value` 确实通过了测试，我们就创建一个新的 `Guess`，将其 `value` 字段设置为 `value` 参数，并返回该 `Guess`。

接下来，我们实现一个名为 `value` 的方法，它借用 `self`，没有其他参数，并返回一个 `i32`。这类方法有时被称为获取器（getter），因为其目的是从字段中获取一些数据并返回它。这个公共方法是必要的，因为 `Guess` 结构体的 `value` 字段是私有的。`value` 字段保持私有很重要，这样使用 `Guess` 结构体的代码就不允许直接设置 `value`：模块外的代码必须使用 `Guess::new` 函数来创建 `Guess` 的实例，从而确保 `Guess` 不可能拥有未经 `Guess::new` 函数中的条件检查的值。

一个具有参数或只返回 1 到 100 之间数字的函数，随后可以在其签名中声明它接收或返回 `Guess` 而不是 `i32`，并且不需要在其函数体中执行任何额外检查。

## 总结

Rust 的错误处理特性旨在帮助你编写更健壮的代码。`panic!` 宏表示你的程序处于无法处理的状态，并让你告诉进程停止，而不是试图用无效或不正确的值继续执行。`Result` 枚举使用 Rust 的类型系统来表示操作可能以你的代码能够恢复的方式失败。你也可以使用 `Result` 来告诉调用你的代码的代码：它也需要处理潜在的成功或失败。在适当的情况下使用 `panic!` 和 `Result`，将使你的代码在面对不可避免的问题时更加可靠。

现在你已经了解了标准库在 `Option` 和 `Result` 枚举中使用泛型的一些有用方式，我们将讨论泛型如何工作，以及如何在你的代码中使用它们。




# 10 泛型、Trait 和生命周期

![](img/bbd319a26287a2bfc6b979b7d4f184a4_202_0.png)

每种编程语言都有一些有效处理概念重复的工具。在 Rust 中，其中一个工具就是*泛型*。

泛型是对具体类型或其他属性的抽象替身。在编写代码时，我们可以表达泛型的行为，或者它们与其他泛型之间的关系，而无需知道在编译和运行代码时它们的位置上会是什么。

类似于函数接受未知值的参数，以便对多个具体值运行相同的代码，函数也可以接受某个泛型类型的参数，而不是像 `i32` 或 `String` 这样的具体类型。事实上，我们已经在第 6 章使用过泛型 `Option<T>`，在第 8 章使用过 `Vec<T>` 和 `HashMap<K, V>`，在第 9 章使用过 `Result<T, E>`。在本章中，你将探索如何用泛型定义自己的类型、函数和方法！

首先，我们会回顾如何提取函数来减少代码重复。接下来，我们会用同样的技术，把两个仅在参数类型上不同的函数合并成一个泛型函数。我们还会解释如何在结构体（struct）和枚举（enum）定义中使用泛型类型。

然后你将学习如何使用 *Trait* 以泛型的方式定义行为。你可以将 Trait 与泛型类型结合，把泛型类型约束为只有那些具有特定行为的类型，而不是任意类型。

最后，我们会讨论*生命周期*，这是一类泛型，它向编译器提供关于引用之间如何相互关联的信息。生命周期让我们在许多情况下都能借用值，同时仍然能让编译器检查引用是否有效。

## 通过提取函数来消除重复

在深入泛型语法之前，我们先来看看如何通过提取函数来消除不涉及泛型类型的重复。然后我们会把这项技术应用到提取泛型函数上！就像你会识别出重复代码并将其提取到函数中一样，你也会开始识别出可以使用泛型的重复代码。

考虑一个简短的程序，它找出列表中的最大数字，如示例 10-1 所示。

src/main.rs

```rust
fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let mut largest = number_list[0];

    for number in number_list {
        if number > largest {
            largest = number;
        }
    }

    println!("The largest number is {}", largest);
}
```

示例 10-1：在数字列表中查找最大数字的代码

这段代码把一组整数存储在变量 *number_list* 中，并把列表中的第一个数字放入名为 *largest* 的变量。然后它遍历列表中的所有数字，如果当前数字大于 *largest* 中存储的数字，就替换该变量中的数字。不过，如果当前数字小于目前为止见过的最大数字，该变量不会改变，代码继续处理列表中的下一个数字。在考虑完列表中的所有数字后，*largest* 应该保存最大的数字，在这个例子中就是 100。

为了在两个不同的数字列表中找到最大数字，我们可以复制示例 10-1 中的代码，并在程序的两个不同位置使用相同的逻辑，如示例 10-2 所示。

```rust
fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let mut largest = number_list[0];

    for number in number_list {
        if number > largest {
            largest = number;
        }
    }

    println!("The largest number is {}", largest);

    let number_list = vec![102, 34, 6000, 89, 54, 2, 43, 8];

    let mut largest = number_list[0];

    for number in number_list {
        if number > largest {
            largest = number;
        }
    }

    println!("The largest number is {}", largest);
}
```

示例 10-2：在两个数字列表中查找最大数字的代码

虽然这段代码能工作，但复制代码既乏味又容易出错。而且当我们想修改它时，还得在多个地方更新代码。

为了消除这种重复，我们可以通过定义一个函数来创建抽象，该函数对其参数中传入的任何整数列表进行操作。这个方案让我们的代码更清晰，也让我们能够抽象地表达“在列表中找最大数字”这个概念。

在示例 10-3 中，我们把查找最大数字的代码提取到了一个名为 largest 的函数中。与示例 10-1 中只能在一个特定列表里找最大数字的代码不同，这个程序可以在两个不同的列表中找到最大数字。

```rust
fn largest(list: &[i32]) -> i32 {
    let mut largest = list[0];

    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }

    largest
}
```

```rust
fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let result = largest(&number_list);
    println!("The largest number is {}", result);

    let number_list = vec![102, 34, 6000, 89, 54, 2, 43, 8];

    let result = largest(&number_list);
    println!("The largest number is {}", result);
}
```

示例 10-3：抽象后的代码，在两个列表中查找最大数字

largest 函数有一个名为 list 的参数，它代表我们可能传入函数的任何具体的 i32 值切片。因此，当我们调用该函数时，代码会针对我们传入的具体值运行。

总之，我们把代码从示例 10-2 改到示例 10-3 所采取的步骤如下：

-   1. 识别重复代码。
-   2. 将重复代码提取到函数体中，并在函数签名中指定该代码的输入和返回值。
-   3. 更新两处重复代码，改为调用该函数。

接下来，我们会用同样的步骤结合泛型，以不同的方式减少代码重复。就像函数体可以对抽象列表而不是具体值进行操作一样，泛型让代码可以对抽象类型进行操作。

例如，假设我们有两个函数：一个在 i32 值切片中找最大项，另一个在 char 值切片中找最大项。我们该如何消除这种重复呢？让我们来找出答案！

## 泛型数据类型

我们可以使用泛型为函数签名或结构体等项目创建定义，然后将这些定义用于许多不同的具体数据类型。我们先来看看如何使用泛型定义函数、结构体、枚举和方法。然后我们会讨论泛型如何影响代码性能。

### 函数定义中

在定义使用泛型的函数时，我们把泛型放在函数签名中通常指定参数和返回值数据类型的位置。这样做使我们的代码更灵活，为函数的调用者提供更多功能，同时避免代码重复。

继续看我们的 largest 函数，示例 10-4 展示了两个都在切片中找最大值的函数。

src/main.rs

```rust
fn largest_i32(list: &[i32]) -> i32 {
    let mut largest = list[0];

    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn largest_char(list: &[char]) -> char {
    let mut largest = list[0];

    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let result = largest_i32(&number_list);
    println!("The largest number is {}", result);

    let char_list = vec!['y', 'm', 'a', 'q'];

    let result = largest_char(&char_list);
    println!("The largest char is {}", result);
}
```

> *示例 10-4：两个仅在名称和签名中的类型上不同的函数*

largest_i32 函数就是我们在示例 10-3 中提取的那个在切片中找最大 i32 的函数。largest_char 函数在切片中找最大的 char。两个函数体中的代码相同，所以让我们通过在单个函数中引入泛型类型参数来消除重复。

为了对我们要定义的新函数中的类型进行参数化，我们需要为类型参数命名，就像我们为参数命名一样。但我们会使用 T，因为按照惯例，Rust 中的参数名很短，通常只是一个字母，而 Rust 的类型命名约定是 CamelCase（大驼峰式）。T 是“type”的缩写，是大多数 Rust 程序员的首选。

当我们在函数体中使用一个参数时，必须在签名中声明该参数名，这样编译器才知道这个名字



这意味着。类似地，当我们在函数签名中使用类型参数名时，必须先声明该类型参数名，然后才能使用它。要定义泛型 largest 函数，请将类型名声明放在尖括号 <> 内，位于函数名和参数列表之间，如下所示：

```rust
fn largest<T>(list: &[T]) -> T {
```

我们将这个定义读作：函数 largest 在某个类型 T 上是泛型的。这个函数有一个名为 list 的参数，它是类型 T 的值的切片。largest 函数将返回一个相同类型 T 的值。清单 10-5 展示了合并后的 largest 函数定义，其签名中使用了泛型数据类型。该清单还展示了如何使用 i32 值的切片或 char 值的切片调用该函数。注意，这段代码还无法编译，但我们会在本章后面修复它。

`src/main.rs`

```rust
fn largest<T>(list: &[T]) -> T {
    let mut largest = list[0];

    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let result = largest(&number_list);
    println!("The largest number is {}", result);

    let char_list = vec!['y', 'm', 'a', 'q'];

    let result = largest(&char_list);
    println!("The largest char is {}", result);
}
```

*清单 10-5：一个使用泛型类型参数但还无法编译的 largest 函数定义*

如果我们现在编译这段代码，会得到如下错误：

```text
error[E0369]: binary operation `>` cannot be applied to type `T`
 --> src/main.rs:5:12
  |
5 |         if item > largest {
  |            ^^^^^^^^^^^^^^^^
  |
  = note: an implementation of `std::cmp::PartialOrd` might be missing for `T`
```

该注释提到了 std::cmp::PartialOrd，它是一个特征（trait）。我们将在第 182 页的“特征：定义共享行为”中讨论特征。目前，这个错误说明 largest 的函数体无法适用于 T 可能的所有类型。因为我们要在函数体中比较类型 T 的值，所以只能使用值可排序的类型。为了支持比较，标准库提供了 std::cmp::PartialOrd 特征，你可以在类型上实现它（有关该特征的更多信息，请参见附录 C）。你将在第 186 页的“特征作为参数”中了解如何指定泛型类型具有某个特定特征，但我们先来探索使用泛型类型参数的其他方式。

### 在结构体定义中

我们还可以使用 <T> 语法定义结构体，使其一个或多个字段使用泛型类型参数。清单 10-6 展示了如何定义 Point<T> 结构体来保存任意类型的 x 和 y 坐标值。

`src/main.rs`

```rust
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let integer = Point { x: 5, y: 10 };
    let float = Point { x: 1.0, y: 4.0 };
}
```

*清单 10-6：一个保存类型 T 的 x 和 y 值的 `Point<T>` 结构体*

在结构体定义中使用泛型的语法与函数定义中使用的语法类似。首先，我们在结构体名称之后的尖括号内声明类型参数的名称 1。然后，我们可以在结构体定义中使用该泛型类型，而原本需要指定具体数据类型的地方 2。

注意，因为我们只使用了一个泛型类型来定义 Point<T>，这意味着 Point<T> 结构体在某个类型 T 上是泛型的，并且字段 x 和 y 都是相同的类型，无论该类型可能是什么。如果我们创建一个 Point<T> 实例，其值具有不同的类型，如清单 10-7 所示，我们的代码将无法编译。

`src/main.rs`

```rust
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let wont_work = Point { x: 5, y: 4.0 };
}
```

*清单 10-7：字段 x 和 y 必须是相同的类型，因为它们具有相同的泛型数据类型 T。*

在这个例子中，当我们把整数值 5 赋给 x 时，我们让编译器知道对于这个 Point<T> 实例，泛型类型 T 将是一个整数。然后，当我们为 y 指定 4.0 时，而我们已经定义 y 与 x 具有相同的类型，我们会得到如下类型不匹配错误：

```text
error[E0308]: mismatched types
--> src/main.rs:7:38
|
7 |     let wont_work = Point { x: 5, y: 4.0 };
  |                                  ^^^^^^ expected integral variable, found floating-point variable
|
= note: expected type `{integer}`
         found type `{float}`
```

要定义一个 Point 结构体，其中 x 和 y 都是泛型但可能具有不同的类型，我们可以使用多个泛型类型参数。例如，在清单 10-8 中，我们可以将 Point 的定义改为在类型 T 和 U 上是泛型的，其中 x 的类型是 T，y 的类型是 U。

```rust
struct Point<T, U> {
    x: T,
    y: U,
}

fn main() {
    let both_integer = Point { x: 5, y: 10 };
    let both_float = Point { x: 1.0, y: 4.0 };
    let integer_and_float = Point { x: 5, y: 4.0 };
}
```

*清单 10-8：一个在两种类型上泛型的 `Point<T, U>`，因此 x 和 y 可以是不同类型的值*

现在，所示的所有 Point 实例都是允许的！你可以在定义中使用任意多个泛型类型参数，但使用超过几个会使代码难以阅读。当你的代码需要大量泛型类型时，这可能表明你的代码需要重构为更小的部分。

### 在枚举定义中

与结构体一样，我们可以定义枚举，使其变体保存泛型数据类型。让我们再次看看标准库提供的 `Option<T>` 枚举，我们在第 6 章中用过它：

```rust
enum Option<T> {
    Some(T),
    None,
}
```

现在，这个定义应该对你更有意义了。正如你所见，Option<T> 是一个在类型 T 上泛型的枚举，它有两个变体：Some，保存一个类型 T 的值；以及 None 变体，不保存任何值。通过使用 Option<T> 枚举，我们可以表达拥有可选值的抽象概念，而且因为 Option<T> 是泛型的，无论可选值的类型是什么，我们都可以使用这种抽象。

枚举也可以使用多个泛型类型。我们在第 9 章中使用的 Result 枚举的定义就是一个例子：

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Result 枚举在两种类型 T 和 E 上是泛型的，并且有两个变体：Ok，保存一个类型 T 的值；Err，保存一个类型 E 的值。这个定义使得我们可以在任何可能成功（返回某个类型 T 的值）或失败（返回某个类型 E 的错误）的操作中使用 Result 枚举。事实上，这就是我们在第 156 页的清单 9-3 中打开文件时使用的，其中当文件成功打开时，T 被填入类型 std::fs::File；当打开文件出现问题时，E 被填入类型 std::io::Error。

当你发现代码中有多个结构体或枚举定义，它们仅在所保存值的类型上有所不同时，你可以改用泛型类型来避免重复。

### 在方法定义中

我们可以在结构体和枚举上实现方法（正如我们在第 5 章中所做的那样），也可以在它们的方法定义中使用泛型类型。清单 10-9 展示了我们在清单 10-6 中定义的 Point<T> 结构体，并在其上实现了一个名为 x 的方法。

`src/main.rs`

```rust
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }
}

fn main() {
    let p = Point { x: 5, y: 10 };

    println!("p.x = {}", p.x());
}
```

*清单 10-9：在 Point<T> 结构体上实现一个名为 x 的方法，该方法将返回类型 T 的 x 字段的引用*

在这里，我们在 Point<T> 上定义了一个名为 x 的方法，它返回字段 x 中数据的引用。

注意，我们必须在 impl 之后声明 T，以便使用它来指定我们正在为类型 Point<T> 实现方法。通过在 impl 之后将 T 声明为泛型类型，Rust 可以识别出 Point 中尖括号内的类型是泛型类型，而不是具体类型。

例如，我们可以只在 Point<f32> 实例上实现方法，而不是在具有任意泛型类型的 Point<T> 实例上实现方法。在清单 10-10 中，我们使用了具体类型 f32，这意味着我们在 impl 之后不声明任何类型。

```rust
impl Point<f32> {
    fn distance_from_origin(&self) -> f32 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}
```

*清单 10-10：一个仅应用于为泛型类型参数 T 指定特定具体类型的结构体的 impl 块*

这段代码意味着类型 Point<f32> 将有一个名为 distance_from_origin 的方法，而其他 T 不是 f32 类型的 Point<T> 实例将不会定义此方法。该方法测量我们的点距离坐标 (0.0, 0.0) 处的点有多远，并使用仅适用于浮点类型的数学运算。

结构体定义中的泛型类型参数并不总是与你在该结构体方法签名中使用的那些相同。例如，清单 10-11 在清单 10-8 中的 Point<T, U> 结构体上定义了 mixup 方法。该方法接受另一个 Point 作为参数，该参数的类型可能不同于我们调用 mixup 的 self Point。该方法创建一个新 Point 实例，其 x 值来自 self Point（类型为 T），y 值来自传入的 Point（类型为 W）。

`src/main.rs`

```rust
struct Point<T, U> {
    x: T,
    y: U,
}

impl<T, U> Point<T, U> {
    fn mixup<V, W>(self, other: Point<V, W>) -> Point<T, W> {
        Point {
            x: self.x,
            y: other.y,
        }
    }
}

fn main() {
    let p1 = Point { x: 5, y: 10.4 };
    let p2 = Point { x: "Hello", y: 'c' };

    let p3 = p1.mixup(p2);
}
```





```rust
    println!("p3.x = {}, p3.y = {}", p3.x, p3.y);
}
```

*清单 10-11：一个使用方法中泛型类型不同于其结构体定义的方法*

在 main 中，我们定义了一个 `Point`，其 `x` 为 `i32`（值为 5），`y` 为 `f64`（值为 10.4 ❹）。`p2` 变量是一个 `Point` 结构体，其 `x` 为字符串切片（值为 `"Hello"`），`y` 为 `char`（值为 `c` ❸）。以 `p2` 为参数对 `p1` 调用 `mixup` 会得到 `p3` ❷，其 `x` 为 `i32`，因为 `x` 来自 `p1`。`p3` 变量的 `y` 为 `char`，因为 `y` 来自 `p2`。`println!` 宏调用 ❶ 将打印 `p3.x = 5`、`p3.y = c`。

这个示例的目的是演示一种情况：一些泛型参数使用 `impl` 声明，而另一些则使用方法定义声明。这里，泛型参数 `T` 和 `U` 在 `impl` 之后声明 ❶，因为它们与结构体定义相关。泛型参数 `V` 和 `W` 在 `fn mixup` 之后声明 ❷，因为它们只与方法相关。

### 使用泛型的代码性能

你可能想知道，使用泛型类型参数时是否存在运行时开销。好消息是，Rust 实现泛型的方式使得使用泛型类型的代码运行起来不会比使用具体类型更慢。

Rust 通过在编译时对使用泛型的代码执行单态化来实现这一点。*单态化* 是通过填入编译时使用的具体类型，将泛型代码转换为具体代码的过程。

在这个过程中，编译器执行与我们创建清单 10-5 中的泛型函数所用步骤相反的操作：编译器查看所有调用泛型代码的地方，并为调用泛型代码时使用的具体类型生成代码。

让我们通过一个使用标准库 `Option<T>` 枚举的示例来看看它是如何工作的：

```rust
let integer = Some(5);
let float = Some(5.0);
```

当 Rust 编译这段代码时，它会执行单态化。在这个过程中，编译器读取 `Option<T>` 实例中使用的值，并识别出两种 `Option<T>`：一种是 `i32`，另一种是 `f64`。因此，它将 `Option<T>` 的泛型定义展开为 `Option_i32` 和 `Option_f64`，从而用具体定义替换泛型定义。

单态化后的代码版本如下所示。泛型 `Option<T>` 被替换为编译器创建的具体定义：

`src/main.rs`

```rust
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}

fn main() {
    let integer = Option_i32::Some(5);
    let float = Option_f64::Some(5.0);
}
```

因为 Rust 将泛型代码编译为在每个实例中指定类型的代码，所以使用泛型没有运行时开销。代码运行时，其表现就像我们手动复制每个定义一样。单态化过程使 Rust 的泛型在运行时极其高效。

## 特征：定义共享行为

一个*特征*告诉 Rust 编译器某个特定类型具有哪些功能，以及可以与其他类型共享哪些功能。我们可以使用特征以抽象方式定义共享行为。我们可以使用特征约束来指定泛型可以是任何具有特定行为的类型。

> **注意**
>
> *特征类似于其他语言中常称为接口的特性，尽管存在一些差异。*

### 定义特征

一个类型的行为由我们可以在该类型上调用的方法组成。如果我们可以对所有这些类型调用相同的方法，那么不同类型就共享相同的行为。特征定义是一种将方法签名组合在一起的方式，用于定义完成某个目的所需的一组行为。

例如，假设我们有多个结构体，它们保存各种类型和数量的文本：一个 NewsArticle 结构体，保存一篇在某个特定地点归档的新闻报道；以及一个 Tweet，最多可以有 280 个字符，并带有元数据，指示它是新推文、转发还是对另一条推文的回复。

我们想要制作一个媒体聚合库，它可以显示可能存储在 NewsArticle 或 Tweet 实例中的数据摘要。为此，我们需要每种类型都提供一个摘要，并且需要通过在实例上调用 summarize 方法来请求该摘要。清单 10-12 展示了一个表达此行为的 Summary 特征的定义。

`src/lib.rs`

```rust
pub trait Summary {
    fn summarize(&self) -> String;
}
```

*清单 10-12：一个由 summarize 方法提供的行为组成的 Summary 特征*

这里，我们使用 trait 关键字声明一个特征，然后是特征的名称，在本例中是 Summary。在大括号内，我们声明方法签名，描述实现此特征的类型的行为，在本例中是 fn summarize(&self) -> String。

在方法签名之后，我们不在大括号内提供实现，而是使用分号。每个实现此特征的类型都必须为方法体提供自己的自定义行为。编译器将强制要求任何具有 Summary 特征的类型都精确地以此签名定义 summarize 方法。

一个特征在其主体中可以有多个方法：方法签名每行列出一个，并且每行以分号结尾。

### 在类型上实现特征

既然我们已经使用 Summary 特征定义了所需行为，就可以在媒体聚合器中的类型上实现它。清单 10-13 展示了在 NewsArticle 结构体上实现 Summary 特征，它使用标题、作者和位置来创建 summarize 的返回值。对于 Tweet 结构体，我们将 summarize 定义为用户名后跟推文的完整文本，假设推文内容已经限制为 280 个字符。

```rust
pub struct NewsArticle {
    pub headline: String,
    pub location: String,
    pub author: String,
    pub content: String,
}

impl Summary for NewsArticle {
    fn summarize(&self) -> String {
        format!("{}, by {} ({})", self.headline, self.author, self.location)
    }
}

pub struct Tweet {
    pub username: String,
    pub content: String,
    pub reply: bool,
    pub retweet: bool,
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)
    }
}
```

清单 10-13：在 NewsArticle 和 Tweet 类型上实现 Summary 特征

在类型上实现特征类似于实现常规方法。区别在于，在 impl 之后，我们放入想要实现的特征名称，然后使用 `for` 关键字，再指定想要为其实现特征的类型名称。在 `impl` 块内，我们放入特征定义所定义的方法签名。我们不在每个签名后添加分号，而是使用大括号，并用我们想要该特征的方法针对特定类型具有的具体行为来填充方法体。

实现特征后，我们可以像调用常规方法一样，在 `NewsArticle` 和 `Tweet` 的实例上调用这些方法，如下所示：

```rust
let tweet = Tweet { 
    username: String::from("horse_ebooks"),
    content: String::from("of course, as you probably already know, people"),
    reply: false,
    retweet: false,
};

println!("1 new tweet: {}", tweet.summarize());
```

这段代码打印 `1 new tweet: horse_ebooks: of course, as you probably already know, people`。

注意，因为我们在清单 10-13 的同一个 `lib.rs` 中定义了 `Summary` 特征以及 `NewsArticle` 和 `Tweet` 类型，所以它们都在同一个作用域中。假设这个 `lib.rs` 属于我们称为 `aggregator` 的 crate，而其他人想使用我们 crate 的功能，在他们库的作用域内定义的结构体上实现 `Summary` 特征。他们首先需要将该特征引入他们的作用域。他们会通过指定 `use aggregator::Summary` 来做到这一点，然后这会使他们能够为自己的类型实现 `Summary`。另一个 crate 要实现 `Summary` 特征，它还需要是一个公共特征；它确实是公共的，因为我们在清单 10-12 中将 `pub` 关键字放在 `trait` 之前。

关于特征实现，需要注意一个限制：只有当特征或类型对我们的 crate 来说是本地的时候，我们才能在类型上实现特征。例如，作为我们 aggregator crate 功能的一部分，我们可以在自定义类型（如 `Tweet`）上实现标准库特征（如 `Display`），因为类型 `Tweet` 对我们的 `aggregator` crate 来说是本地的。我们还可以在我们的 aggregator crate 中为 `Vec<T>` 实现 `Summary`，因为特征 `Summary` 对我们的 `aggregator` crate 来说是本地的。

但我们不能为外部类型实现外部特征。例如，我们不能在我们的 aggregator crate 中为 `Vec<T>` 实现 `Display` 特征，因为 `Display` 和 `Vec<T>` 定义在标准库中，并且对我们的 `aggregator` crate 来说不是本地的。这一限制是程序的一种属性的一部分，称为*一致性*，更具体地说，称为*孤儿规则*，之所以这样命名，是因为父类型不存在。这条规则确保其他人的代码不能破坏你的代码，反之亦然。如果没有这条规则，两个 crate 可以为同一类型实现同一个特征，而 Rust 将不知道使用哪个实现。





# 默认实现

有时，为 trait 中的某些方法或全部方法提供默认行为会很有用，而不是要求每个类型都实现所有方法。这样，当我们在某个特定类型上实现该 trait 时，就可以保留或覆盖每个方法的默认行为。

示例 10-14 展示了如何为 Summary trait 的 summarize 方法指定一个默认字符串，而不是像示例 10-12 中那样只定义方法签名。

```rust
pub trait Summary {
    fn summarize(&self) -> String {
        String::from("Read more...")
    }
}
```

> 示例 10-14：Summary trait 的定义，其中 summarize 方法有默认实现

若要使用默认实现来总结 NewsArticle 的实例，而不是定义自定义实现，我们可以指定一个空的 impl 块：`impl Summary for NewsArticle {}`。尽管我们不再直接在 NewsArticle 上定义 summarize 方法，但我们提供了默认实现，并指定了 NewsArticle 实现了 Summary trait。因此，我们仍然可以像下面这样在 NewsArticle 的实例上调用 summarize 方法：

```rust
let article = NewsArticle {
    headline: String::from("Penguins win the Stanley Cup Championship!"),
    location: String::from("Pittsburgh, PA, USA"),
    content: String::from("Iceburgh"),
    summary: String::from("The Pittsburgh Penguins once again are the best hockey team in the NHL."),
};

println!("New article available! {}", article.summarize());
```

> 这段代码会打印 New article available! (Read more...)。

为 summarize 创建默认实现并不要求我们对示例 10-13 中 Tweet 上 Summary 的实现做任何更改。原因是覆盖默认实现的语法与实现一个没有默认实现的 trait 方法的语法相同。

默认实现可以调用同一 trait 中的其他方法，即使那些其他方法没有默认实现。通过这种方式，trait 可以提供大量有用的功能，而只要求实现者指定其中一小部分。例如，我们可以定义 Summary trait 包含一个必须实现的 summarize_author 方法，然后定义一个 summarize 方法，它有默认实现，会调用 summarize_author 方法：

```rust
pub trait Summary {
    fn summarize_author(&self) -> String;

    fn summarize(&self) -> String {
        format!("(Read more from {...})", self.summarize_author())
    }
}
```

要使用这个版本的 Summary，我们在为某个类型实现该 trait 时只需定义 summarize_author：

```rust
impl Summary for Tweet {
    fn summarize_author(&self) -> String {
        format!("@{}", self.username)
    }
}
```

定义 summarize_author 之后，我们就可以在 Tweet 结构体的实例上调用 summarize，而 summarize 的默认实现会调用我们提供的 summarize_author 定义。由于我们实现了 summarize_author，Summary trait 就给了我们 summarize 方法的行为，而不需要我们编写更多代码。

```rust
let tweet = Tweet {
    username: String::from("horse_ebooks"),
    content: String::from("of course, as you probably already know, people"),
    reply: false,
    retweet: false,
};

println!("1 new tweet: {}", tweet.summarize());
```

这段代码会打印 1 new tweet: (Read more from @horse_ebooks...)。注意，无法从同一方法的覆盖实现中调用默认实现。

# 将 trait 用作参数

现在你已经知道如何定义和实现 trait 了，我们可以探讨如何使用 trait 来定义接受多种不同类型的函数。

例如，在示例 10-13 中，我们在 NewsArticle 和 Tweet 类型上实现了 Summary trait。我们可以定义一个 notify 函数，在其 item 参数上调用 summarize 方法，该参数是某个实现了 Summary trait 的类型。为此，我们可以使用 impl Trait 语法，如下所示：

```rust
pub fn notify(item: impl Summary) {
    println!("Breaking news! {}", item.summarize());
}
```

对于 item 参数，我们指定的是 `impl` 关键字和 trait 名称，而不是具体类型。该参数接受任何实现了指定 trait 的类型。在 `notify` 的函数体中，我们可以调用 `item` 上任何来自 `Summary` trait 的方法，例如 `summarize`。我们可以调用 `notify` 并传入任何 `NewsArticle` 或 `Tweet` 的实例。用任何其他类型（例如 `String` 或 `i32`）调用该函数的代码将无法编译，因为这些类型没有实现 `Summary`。

# trait 约束语法

`impl Trait` 语法适用于简单的情况，但它实际上是更长形式的语法糖，这种形式称为 *trait 约束*；它看起来像这样：

```rust
pub fn notify<T: Summary>(item: T) {
    println!("Breaking news! {}", item.summarize());
}
```

这种较长的形式与上一节中的示例等价，但更为冗长。我们把 trait 约束放在泛型类型参数声明之后，用冒号引出并放在尖括号内。

`impl Trait` 语法很方便，在简单情况下能让代码更简洁。trait 约束语法在其他情况下可以表达更复杂的内容。例如，我们可以有两个实现了 `Summary` 的参数。使用 `impl Trait` 语法看起来像这样：

```rust
pub fn notify(item: impl Summary, item2: impl Summary) {
```

如果我们希望这个函数允许 `item1` 和 `item2` 具有不同的类型，使用 `impl Trait` 是合适的（只要两种类型都实现了 `Summary`）。如果我们想强制两个参数具有相同的类型，那只能用 trait 约束来表达，如下所示：

```rust
pub fn notify<T: Summary>(item1: T, item2: T) {
```

将泛型类型 `T` 指定为 `item1` 和 `item2` 参数的类型，会约束该函数，使得作为 `item1` 和 `item2` 实参传入的值的具体类型必须相同。

# 使用 + 语法指定多个 trait 约束

我们还可以指定多个 trait 约束。假设我们希望 `notify` 除了使用 `summarize` 方法外，还要对 `item` 使用显示格式化：我们在 `notify` 的定义中指定 `item` 必须同时实现 `Display` 和 `Summary`。我们可以使用 `+` 语法来实现：

```rust
pub fn notify(item: impl Summary + Display) {
```

`+` 语法在泛型类型上的 trait 约束中同样有效：

```rust
pub fn notify<T: Summary + Display>(item: T) {
```

指定这两个 trait 约束后，notify 的函数体就可以调用 summarize，并使用 {} 来格式化 item。

### 使用 where 子句让 trait 约束更清晰

使用过多的 trait 约束有其缺点。每个泛型都有自己的 trait 约束，因此具有多个泛型类型参数的函数可能会在函数名和参数列表之间包含大量 trait 约束信息，使函数签名难以阅读。因此，Rust 提供了另一种语法，可以在函数签名之后的 where 子句中指定 trait 约束。所以，与其这样写：

```rust
fn some_function<T: Display + Clone, U: Clone + Debug>(t: T, u: U) -> i32 {
```

我们可以使用 where 子句，如下所示：

```rust
fn some_function<T, U>(t: T, u: U) -> i32
    where T: Display + Clone,
          U: Clone + Debug
{
```

这个函数的签名不那么杂乱：函数名、参数列表和返回类型靠得很近，类似于没有大量 trait 约束的函数。

### 返回实现了 trait 的类型

我们还可以在返回位置使用 impl Trait 语法，返回某个实现了 trait 的类型的值，如下所示：

```rust
fn returns_summarizable() -> impl Summary {
    Tweet {
        username: String::from("horse_ebooks"),
        content: String::from("of course, as you probably already know, people"),
        reply: false,
        retweet: false,
    }
}
```

通过在返回类型中使用 impl Summary，我们指定 returns_summarizable 函数返回某个实现了 Summary trait 的类型，而无需指明具体类型。在这种情况下，returns_summarizable 返回一个 Tweet，但调用该函数的代码并不知道这一点。

返回一个仅由其实现的 trait 来指定的类型的能力，在闭包和迭代器的上下文中尤其有用，我们将在第 13 章介绍这些内容。闭包和迭代器会创建只有编译器才知道的类型，或者非常长、难以指定的类型。impl Trait 语法让你可以简洁地指定函数返回某个实现了 Iterator trait 的类型，而无需写出一个非常长的类型。





不过，只有在返回单一类型时才能使用 `impl Trait`。例如，下面这段代码将返回类型指定为 `impl Summary`，但它要么返回 `NewsArticle`，要么返回 `Tweet`，这样是行不通的：

```rust
fn returns_summary(switch: bool) -> impl Summary {
    if switch {
        NewsArticle {
            headline: String::from("Penguins win the Stanley Cup Championship!"),
            location: String::from("Pittsburgh, PA, USA"),
            author: String::from("Iceburgh"),
            content: String::from("The Pittsburgh Penguins once again are the best hockey team in the NHL."),
        }
    } else {
        Tweet {
            username: String::from("horse_ebooks"),
            content: String::from("of course, as you probably already know, people"),
            reply: false,
            retweet: false,
        }
    }
}
```

由于编译器实现 `impl Trait` 语法的方式存在限制，返回 `NewsArticle` 或 `Tweet` 中的任一个都是不被允许的。我们将在第 375 页的“使用允许不同类型值的 trait 对象”一节中介绍如何编写具有这种行为特征的函数。

## 使用 trait 约束修复 largest 函数

现在你已经知道如何使用泛型类型参数的约束来指定你想要使用的行为，让我们回到清单 10-5，修复使用泛型类型参数的 largest 函数的定义吧！上次我们尝试运行那段代码时，收到了这个错误：

```text
error[E0369]: binary operation '>' cannot be applied to type 'T'
--> src/main.rs:5:12
|
5 |         if item > largest {
|         ^^^^^^^^^^^^^^^^^^^
|
= note: an implementation of 'std::cmp::PartialOrd' might be missing for 'T'
```

在 largest 的函数体中，我们想使用大于号（>）运算符来比较两个 T 类型的值。由于该运算符被定义为标准库 trait `std::cmp::PartialOrd` 上的默认方法，我们需要在 `T` 的 trait 约束中指定 `PartialOrd`，这样 `largest` 函数才能作用于任何我们可以比较其类型的切片。我们不需要将 `PartialOrd` 引入作用域，因为它在 prelude 中。将 `largest` 的签名改成这样：

```rust
fn largest<T: PartialOrd>(list: &[T]) -> T {
```

这次编译代码时，我们得到了一组不同的错误：

```text
error[E0508]: cannot move out of type `[T]`, a non-copy slice
 --> src/main.rs:2:23
  |
2 |     let mut largest = list[0];
  |                       ^^^^^^^
  |                       |
  |                       cannot move out of here
  |                       help: consider using a reference instead: `&list[0]`

error[E0507]: cannot move out of borrowed content
 --> src/main.rs:4:9
  |
4 |     for &item in list.iter() {
  |         ^----
  |         |
  |         hint: to prevent move, use `ref item` or `ref mut item`
  |         cannot move out of borrowed content
```

这个错误中的关键行是*不能从 `[T]` 类型（一个非 copy 的切片）中移动出值*。在我们非泛型的 `largest` 函数版本中，我们只是试图找出最大的 `i32` 或 `char`。正如第 67 页“仅存于栈上的数据：Copy”中所讨论的，像 `i32` 和 `char` 这样大小已知的类型可以存储在栈上，因此它们实现了 `Copy` trait。但当我们把 `largest` 函数改成泛型后，`list` 参数就可能包含未实现 `Copy` trait 的类型。因此，我们无法将值从 `list[0]` 移动到 `largest` 变量中，从而导致这个错误。

为了只用那些实现了 `Copy` trait 的类型来调用这段代码，我们可以在 `T` 的 trait 约束中添加 `Copy`！清单 10-15 展示了一个泛型 `largest` 函数的完整代码，只要传入函数的切片中值的类型实现了 `PartialOrd` 和 `Copy` trait（就像 `i32` 和 `char` 那样），它就能编译通过。

src/main.rs

```rust
fn largest<T: PartialOrd + Copy>(list: &[T]) -> T {
    let mut largest = list[0];

    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let result = largest(&number_list);
    println!("The largest number is {}", result);

    let char_list = vec!['y', 'm', 'a', 'q'];
    let result = largest(&char_list);
    println!("The largest char is {}", result);
}
```

## 清单 10-15：一个可用的 largest 函数定义，适用于任何实现了 PartialOrd 和 Copy trait 的泛型类型

如果我们不想把 largest 函数限制为实现 Copy trait 的类型，我们可以指定 T 具有 Clone trait 约束而不是 Copy。这样，当我们希望 largest 函数拥有所有权时，就可以克隆切片中的每个值。使用 clone 函数意味着对于像 String 这样拥有堆数据的类型，我们可能会进行更多的堆分配，而当我们处理大量数据时，堆分配可能会很慢。

另一种实现 largest 的方式是让函数返回指向切片中某个 T 值的引用。如果我们将返回类型从 T 改为 &T，从而将函数体改为返回一个引用，我们就不需要 Clone 或 Copy trait 约束，并且可以避免堆分配。试着自己去实现这些替代方案吧！

## 使用 trait 约束有条件地实现方法

通过在使用了泛型类型参数的 impl 块中使用 trait 约束，我们可以为实现了指定 trait 的类型有条件地实现方法。例如，清单 10-16 中的 Pair<T> 类型总是实现 new 函数。但只有当其内部类型 T 实现了支持比较的 PartialOrd trait 和支持打印的 Display trait 时，Pair<T> 才会实现 cmp_display 方法。

```rust
use std::fmt::Display;

struct Pair<T> {
    x: T,
    y: T,
}

impl<T> Pair<T> {
    fn new(x: T, y: T) -> Self {
        Self {
            x,
            y,
        }
    }
}
```

```rust
impl<T: Display + PartialOrd> Pair<T> {
    fn cmp_display(&self) {
        if self.x >= self.y {
            println!("The largest member is x = {}", self.x);
        } else {
            println!("The largest member is y = {}", self.y);
        }
    }
}
```

*清单 10-16：根据 trait 约束有条件地为泛型类型实现方法*

我们还可以为任何实现了另一个 trait 的类型有条件地实现某个 trait。对满足 trait 约束的任何类型实现某个 trait，称为*blanket 实现*（blanket implementations），这在 Rust 标准库中被广泛使用。例如，标准库为任何实现了 `Display` trait 的类型实现了 `ToString` trait。标准库中的 `impl` 块看起来类似于这段代码：

```rust
impl<T: Display> ToString for T {
    // --snip--
}
```

由于标准库有了这个 blanket 实现，我们可以在任何实现了 `Display` trait 的类型上调用由 `ToString` trait 定义的 `to_string` 方法。例如，因为整数实现了 `Display`，我们可以像这样把整数转换为对应的 `String` 值：

```rust
let s = 3.to_string();
```

blanket 实现会出现在该 trait 文档的“实现者”（Implementers）部分中。

trait 和 trait 约束让我们能够编写使用泛型类型参数来减少重复代码的代码，同时也向编译器指明我们希望泛型类型具有特定的行为。然后编译器就可以利用 trait 约束信息来检查与我们代码一起使用的所有具体类型是否提供了正确的行为。在动态类型语言中，如果我们在某个类型上调用该类型未实现的方法，就会在运行时得到错误。但 Rust 将这些错误移到了编译时，因此我们被迫在代码甚至能够运行之前就修复问题。此外，我们不必编写在运行时检查行为的代码，因为我们在编译时已经检查过了。这样做可以在不放弃泛型灵活性的情况下提高性能。

我们已经在使用的另一种泛型称为*生命周期*（lifetimes）。生命周期不是确保某个类型具有我们想要的行为，而是确保引用在我们需要它们的时间内保持有效。让我们来看看生命周期是如何做到这一点的。

## 使用生命周期验证引用

第 70 页“引用与借用”中我们没有讨论的一个细节是，Rust 中的每个引用都有一个*生命周期*，即该引用有效的作用域。大多数时候，生命周期是隐式且被推断出来的，就像大多数时候类型也是被推断出来的一样。当存在多种可能的类型时，我们必须标注类型。类似地，我们必须标注生命周期


当引用的生命周期之间可能存在几种不同的关联方式时。
Rust 要求我们使用泛型生命周期参数来注释这些关系，以确保运行时实际使用的引用必定是有效的。

生命周期的概念与其他编程语言中的工具略有不同，可以说生命周期是 Rust 最具特色的功能。虽然我们不会在本章中完整地介绍生命周期，但我们会讨论你可能遇到的常见生命周期语法形式，以便你熟悉这些概念。

## 使用生命周期防止悬空引用

生命周期的主要目的是防止悬空引用，悬空引用会导致程序引用非预期的数据。请考虑清单 10-17 中的程序，它包含一个外层作用域和一个内层作用域。

```rust
{
  let r;

  {
    let x = 5;
    r = &x;
  }

  println!("r: {r}");
}
```

清单 10-17：尝试使用值已超出作用域的引用

> **注意**
> 清单 10-17、10-18 和 10-24 中的示例声明了变量而未赋予初始值，因此变量名存在于外层作用域中。乍一看，这似乎与 Rust 不允许空值的特性相冲突。然而，如果我们尝试在使用变量之前赋予其值，我们会得到一个编译时错误，这表明 Rust 确实不允许空值。

外层作用域声明了一个名为 r 的变量，没有初始值 ①，内层作用域声明了一个名为 x 的变量，初始值为 5 ②。在内层作用域中，我们尝试将 r 的值设置为对 x 的引用 ③。然后内层作用域结束 ④，我们尝试打印 r 中的值 ⑤。这段代码无法编译，因为 r 引用的值在我们试图使用它之前已超出作用域。以下是错误信息：

```text
error[E0597]: `x` does not live long enough
 --> src/main.rs:7:5

6   r = &x;
          | - borrow occurs here
7 }  ^
7   | `x` dropped here while still borrowed
...
10  | }
    |
    - borrowed value needs to live until here
```

变量 x 没有“活得更久”。原因是当内层作用域结束时，x 将超出作用域。但 r 在外层作用域中仍然有效；因为它的范围更大，我们说它“活得更久”。如果 Rust 允许这段代码工作，r 将引用在 x 超出作用域时被释放的内存，我们试图使用 r 所做的任何操作都不会正确工作。那么 Rust 如何确定这段代码无效呢？它使用借用检查器。

## 借用检查器

Rust 编译器有一个借用检查器，通过比较作用域来确定所有借用是否有效。清单 10-18 展示了与清单 10-17 相同的代码，但带有显示变量生命周期的注释。

```rust
{
    let r;
    // ------- 'a
    {
        let x = 5;
        // ------- 'b
        r = &x;
        // ^
        println!("r: {}", r);
        // --
    }
    // -------+
}
```

清单 10-18：x 和 r 的生命周期注释，分别命名为 'a 和 'b

这里，我们用 'a 注释了 r 的生命周期，用 'b 注释了 x 的生命周期。如你所见，内部的 'b 块比外部的 'a 生命周期块小得多。在编译时，Rust 比较这两个生命周期的大小，发现 r 的生命周期为 'a，但它引用的内存的生命周期为 'b。程序被拒绝，因为 'b 比 'a 短：引用的主体没有引用本身活得久。清单 10-19 修复了代码，使其没有悬空引用，并且编译时没有任何错误。

```rust
{
    let x = 5;
    // ------- 'b
    let r = &x;
    // -- 'a
    println!("r: {}", r);
    // --
}
// -------+
```

清单 10-19：有效引用，因为数据比引用有更长的生命周期

这里，x 具有生命周期 'b，在这种情况下，它比 'a 大。这意味着 r 可以引用 x，因为 Rust 知道只要 x 有效，r 中的引用始终有效。

既然知道了引用的生命周期在哪里，以及 Rust 如何分析生命周期以确保引用始终有效，让我们探索函数上下文中参数和返回值的泛型生命周期。

## 函数中的泛型生命周期

让我们编写一个函数，返回两个字符串切片中较长的一个。该函数将接收两个字符串切片并返回一个字符串切片。在实现了 longest 函数后，清单 10-20 中的代码应打印 The longest string is abcd。

*src/main.rs*

```rust
fn main() {
    let string1 = String::from("abcd");
    let string2 = "xyz";

    let result = longest(string1.as_str(), string2);
    println!("The longest string is {}", result);
}
```

*清单 10-20：调用 longest 函数以找到两个字符串切片中较长者的 main 函数*

请注意，我们希望该函数接收字符串切片，即引用，因为我们不希望 longest 函数接管其参数。我们希望允许该函数接受 String（存储在变量 string1 中的类型）的切片，以及字符串字面量（即变量 string2 包含的内容）。

有关为什么我们在清单 10-20 中使用的参数是我们要的更详细的讨论，请参阅第 80 页的“作为参数的字符串切片”。

如果我们尝试实现清单 10-21 中所示的 longest 函数，它无法编译。

*src/main.rs*

```rust
fn longest(x: &str, y: &str) -> &str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```

*清单 10-21：longest 函数的实现，返回两个字符串切片中较长者，但尚不能编译*

相反，我们得到以下关于生命周期的错误：

```text
error[E0106]: missing lifetime specifier
 --> src/main.rs:1:33
  |
1 | fn longest(x: &str, y: &str) -> &str {
  |                                 ^ expected lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the
    signature does not say whether it is borrowed from `x` or `y`
```

帮助文本揭示返回类型需要一个泛型生命周期参数，因为 Rust 无法判断返回的引用是指向 `x` 还是 `y`。实际上，我们自己也不知道，因为该函数主体中的 `if` 块返回 `x` 的引用，而 `else` 块返回 `y` 的引用！

在定义此函数时，我们不知道将传入该函数的具体值，因此我们不知道 `if` 情况还是 `else` 情况将执行。我们也不知道传入引用的具体生命周期，因此我们无法像清单 10-18 和 10-19 中那样查看作用域，以确定我们返回的引用是否始终有效。借用检查器也无法确定这一点，因为它不知道 `x` 和 `y` 的生命周期与返回值生命周期的关系如何。为了修复此错误，我们将添加定义引用之间关系的泛型生命周期参数，以便借用检查器可以执行其分析。

## 生命周期注释语法

生命周期注释不会改变任何引用的存活时间。正如函数可以在签名指定泛型类型参数时接受任何类型一样，通过指定泛型生命周期参数，函数可以接受任何生命周期的引用。生命周期注释描述多个引用的生命周期之间的关系，而不影响这些生命周期。

生命周期注释的语法稍不寻常：生命周期参数的名称必须以单引号（`'`）开头，通常全部小写且非常短，类似于泛型类型。大多数人使用名称 ` 'a`。我们将生命周期参数注释放在引用的 `&` 之后，使用空格将注释与引用的类型分开。

以下是一些示例：没有生命周期参数的 `i32` 引用，具有名为 ` 'a` 的生命周期参数的 `i32` 引用，以及同样具有生命周期 ` 'a` 的可变 `i32` 引用。

```rust
&i32          // a reference
&'a i32       // a reference with an explicit lifetime
&'a mut i32   // a mutable reference with an explicit lifetime
```

单独一个生命周期注释没有太大意义，因为注释旨在告诉 Rust 多个引用的泛型生命周期参数如何相互关联。例如，假设我们有一个函数，其参数 `first` 是具有生命周期 ` 'a` 的 `i32` 引用。该函数还有另一个名为 `second` 的参数，这是另一个同样具有生命周期 ` 'a` 的 `i32` 引用。生命周期注释表明引用 `first` 和 `second` 必须都活得像该泛型生命周期一样长。





## 函数签名中的生命周期标注

现在让我们结合 `longest` 函数来考察生命周期标注。与泛型类型参数类似，我们需要在函数名和参数列表之间的尖括号内声明泛型生命周期参数。我们想在此签名中表达的约束是：参数和返回值中的所有引用必须具有相同的生命周期。我们将把这个生命周期命名为 `'a`，然后将其添加到每个引用中，如清单 10-22 所示。

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```

**清单 10-22：** 指定签名中所有引用必须具有相同生命周期 `'a` 的 `longest` 函数定义

当我们将此代码与清单 10-20 中的 `main` 函数配合使用时，它应该能够编译并产生我们想要的结果。

现在，该函数签名告知 Rust：对于某个生命周期 `'a`，该函数接受两个参数，它们都是至少存活 `'a` 时长那么长的字符串切片。函数签名还告知 Rust，从该函数返回的字符串切片也将至少存活 `'a` 时长那么长。这些正是我们希望 Rust 强制执行的约束。请记住，当我们在此函数签名中指定生命周期参数时，我们并没有改变传入或返回的任何值的生命周期。相反，我们是在指定借用检查器应当拒绝任何不符合这些约束的值。请注意，`longest` 函数不需要知道 `x` 和 `y` 确切存活多久，只需要知道存在某个作用域可以替代 `'a` 并满足此签名即可。

在对函数进行生命周期标注时，标注位于函数签名中，而不是函数体中。Rust 可以独立分析函数内部的代码。然而，当函数引用了函数外部的代码（或被外部代码引用）时，Rust 几乎不可能自行确定参数或返回值的生命周期。每次调用该函数时，生命周期可能都不同。这就是为什么我们需要手动标注生命周期。

当我们向 `longest` 传入具体引用时，替代 `'a` 的具体生命周期是 `x` 的作用域与 `y` 的作用域重叠的部分。换句话说，泛型生命周期 `'a` 将获得等于 `x` 和 `y` 生命周期中较短者的具体生命周期。由于我们用相同生命周期参数 `'a` 标注了返回引用，因此返回引用也将在 `x` 和 `y` 生命周期中较短者所对应的时长内有效。

让我们通过传入具有不同具体生命周期的引用，看看生命周期标注如何限制 `longest` 函数。清单 10-23 是一个直接的示例。

`src/main.rs`

```rust
fn main() {
    let string1 = String::from("long string is long");

    {
        let string2 = String::from("xyz");
        let result = longest(string1.as_str(), string2.as_str());
        println!("The longest string is {}", result);
    }
}
```

**清单 10-23：** 使用具有不同具体生命周期的 `String` 值引用的 `longest` 函数

在这个例子中，`string1` 在外层作用域结束前都有效，`string2` 在内层作用域结束前都有效，而 `result` 引用的内容在内层作用域结束前都有效。运行这段代码，你会看到借用检查器批准了这段代码；它将编译并打印 "The longest string is long string is long"。

接下来，让我们尝试一个示例，说明 `result` 中引用的生命周期必须是两个参数中较短的那个生命周期。我们将把 `result` 变量的声明移出内层作用域，但将向 `result` 变量赋值的操作保留在包含 `string2` 的作用域内。然后，我们将把使用 `result` 的 `println!` 移出内层作用域，置于内层作用域结束之后。清单 10-24 中的代码将无法编译。

`src/main.rs`

```rust
fn main() {
    let string1 = String::from("long string is long");
    let result;
    {
        let string2 = String::from("xyz");
        result = longest(string1.as_str(), string2.as_str());
    }
    println!("The longest string is {}", result);
}
```

**清单 10-24：** 尝试在 `string2` 离开作用域后使用 `result`

当我们尝试编译这段代码时，会收到以下错误：

```text
error[E0597]: `string2` does not live long enough
 --> src/main.rs:15:5
   |
14 |         result = longest(string1.as_str(), string2.as_str());
   |                                            -------- borrow occurs here
15 |     }
   |     ^ `string2` dropped here while still borrowed
16 |     println!("The longest string is {}", result);
17 | }
   | - borrowed value needs to live until here
```

该错误表明，为了让 `result` 在 `println!` 语句处有效，`string2` 需要在外层作用域结束前都保持有效。Rust 之所以知道这一点，是因为我们使用相同生命周期参数 `'a` 标注了函数参数和返回值。

作为人类，我们可以审视这段代码，看到 `string1` 比 `string2` 更长，因此 `result` 将包含指向 `string1` 的引用。由于 `string1` 尚未离开作用域，指向 `string1` 的引用在 `println!` 语句处仍然有效。然而，编译器无法看到在此情况下引用是有效的。我们已经告诉 Rust，`longest` 函数返回的引用的生命周期等于传入引用生命周期中较短者的时长。因此，借用检查器禁止清单 10-24 中的代码，因为它可能包含无效的引用。

尝试设计更多实验，改变传入 `longest` 函数的引用的值和生命周期，以及返回引用的使用方式。在编译之前，对实验是否能通过借用检查器做出假设；然后检查你的假设是否正确！

## 以生命周期思维进行思考

指定生命周期参数的方式取决于你的函数在做什么。例如，如果我们修改 `longest` 函数的实现，使其始终返回第一个参数而不是最长的字符串切片，那么我们就无需为 `y` 参数指定生命周期。以下代码可以编译：

`src/main.rs`

```rust
fn longest<'a>(x: &'a str, y: &str) -> &'a str {
    x
}
```

在这个例子中，我们为参数 `x` 和返回类型指定了生命周期参数 `'a`，但没有为参数 `y` 指定，因为 `y` 的生命周期与 `x` 或返回值的生命周期没有任何关系。

从函数返回引用时，返回类型所需的生命周期参数必须与某个参数的生命周期参数匹配。如果返回的引用不指向某个参数，它必须指向在该函数内部创建的值，这将是一个悬垂引用，因为该值会在函数结束时离开作用域。考虑下面这个无法编译的 `longest` 函数实现尝试：

`src/main.rs`

```rust
fn longest<'a>(x: &str, y: &str) -> &'a str {
    let result = String::from("really long string");
    result.as_str()
}
```

在这里，尽管我们为返回类型指定了生命周期参数 `'a`，但该实现无法编译，因为返回值的生命周期与参数的生命周期完全无关。以下是我们收到的错误信息：

```text
error[E0597]: `result` does not live long enough
  --> src/main.rs:3:5
   |
3  |     result.as_str()
   |     ^^^^^^ does not live long enough
4  | }
   | - borrowed value only lives until here
   |
note: borrowed value must be valid for the lifetime 'a as defined on the
function body at 1:1...
  --> src/main.rs:1:1
   |
1  | / fn longest<'a>(x: &str, y: &str) -> &'a str {
2  | |     let result = String::from("really long string");
3  | |     result.as_str()
4  | | }
   | |_^
```

问题在于 `result` 在 `longest` 函数结束时离开作用域并被清理。同时，我们还试图从该函数返回指向 `result` 的引用。我们无法通过指定生命周期参数来改变悬垂引用，Rust 也不允许我们创建悬垂引用。在这种情况下，最好的修复方法是返回一个拥有数据类型的值，而不是引用，这样调用函数将负责清理该值。

最终，生命周期语法的作用在于连接函数各个参数和返回值的生命周期。一旦它们被连接起来，Rust 就有足够的信息来允许内存安全的操作，并禁止那些会创建悬垂指针或以其他方式违反内存安全的操作。

## 结构体定义中的生命周期标注

到目前为止，我们只定义了持有拥有类型的结构体。结构体可以持有引用，但在这种情况下，我们需要在结构体定义的每个引用上添加生命周期标注。清单 10-25 是一个名为 `ImportantExcerpt` 的结构体，它持有一个字符串切片。

`src/main.rs`

```rust
❶ struct ImportantExcerpt<'a> {
    ❷ part: &'a str,
}

fn main() {
    ❶ let novel = String::from("Call me Ishmael. Some years ago...");
    ❷ let first_sentence = novel.split('.')
        .next()
        .expect("Could not find a '.'");
}
```





```rust
let i = ImportantExcerpt { part: first_sentence };
}
```

清单 10-25：一个持有引用的结构体，因此其定义需要生命周期标注

这个结构体有一个字段 part，它保存一个字符串切片，而字符串切片是一个引用 ❷。与泛型数据类型一样，我们在结构体名称之后的尖括号内声明泛型生命周期参数的名称，以便在结构体定义体中使用该生命周期参数 ❶。这个标注意味着 ImportantExcerpt 的实例不能比它在 part 字段中持有的引用存活得更久。

这里的 main 函数创建了一个 ImportantExcerpt 结构体的实例 ❸，它持有对变量 novel ❺ 所拥有的 String ❹ 的第一句话的引用。novel 中的数据在 ImportantExcerpt 实例创建之前就已存在。此外，novel 直到 ImportantExcerpt 离开作用域之后才离开作用域，因此 ImportantExcerpt 实例中的引用是有效的。

## 生命周期省略

你已经了解到每个引用都有一个生命周期，并且对于使用引用的函数或结构体，你需要指定生命周期参数。然而，我们在第 80 页的清单 4-9 中有一个函数，它在清单 10-26 中再次展示，这个函数在没有生命周期标注的情况下也能编译。

src/lib.rs

```rust
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }

    &s[..]
}
```

清单 10-26：我们在清单 4-9 中定义的函数，即使参数和返回类型都是引用，它也能在没有生命周期标注的情况下编译

这个函数之所以能在没有生命周期标注的情况下编译，是出于历史原因：在 Rust 的早期版本（1.0 之前）中，这段代码无法编译，因为每个引用都需要显式生命周期。那时，函数签名会写成这样：

```rust
fn first_word<'a>(s: &'a str) -> &'a str {
```

在编写了大量 Rust 代码之后，Rust 团队发现 Rust 程序员在特定情况下会一遍又一遍地输入相同的生命周期标注。这些情况是可预测的，并遵循几种确定性的模式。开发者将这些模式编入编译器的代码中，这样借用检查器就能在这些情况下推断生命周期，而不需要显式标注。

这段 Rust 历史与之相关，因为未来可能会出现更多确定性模式并被添加到编译器中。将来，可能需要的生命周期标注会更少。

编入 Rust 引用分析中的这些模式称为生命周期省略规则。这些不是程序员需要遵循的规则；它们是一组编译器会考虑的特殊情况，如果你的代码符合这些情况，你就不需要显式编写生命周期。

省略规则并不提供完整的推断。如果 Rust 确定性地应用了这些规则，但引用具有什么生命周期仍然存在歧义，编译器不会猜测剩余引用的生命周期应该是什么。在这种情况下，编译器不会猜测，而是会给你一个错误，你可以通过添加指定引用之间如何相互关联的生命周期标注来解决它。

函数或方法参数上的生命周期称为输入生命周期，返回值上的生命周期称为输出生命周期。

当没有显式标注时，编译器使用三条规则来确定引用具有什么生命周期。第一条规则适用于输入生命周期，第二条和第三条规则适用于输出生命周期。如果编译器走到三条规则的末尾，仍然有引用无法确定生命周期，编译器将停止并报错。这些规则适用于 fn 定义以及 impl 块。

第一条规则是，每个是引用的参数都会获得自己的生命周期参数。换句话说，具有一个参数的函数会获得一个生命周期参数：fn foo<'a>(x: &'a i32)；具有两个参数的函数会获得两个独立的生命周期参数：fn foo<'a, 'b>(x: &'a i32, y: &'b i32)；依此类推。

第二条规则是，如果恰好有一个输入生命周期参数，那么该生命周期会被赋给所有输出生命周期参数：fn foo<'a>(x: &'a i32) -> &'a i32。

第三条规则是，如果有多个输入生命周期参数，但其中一个是 &self 或 &mut self，因为这是一个方法，那么 self 的生命周期会被赋给所有输出生命周期参数。这第三条规则使方法更易于阅读和编写，因为需要的符号更少。

让我们假装自己是编译器。我们将应用这些规则来确定清单 10-26 中 first_word 函数签名里引用的生命周期是什么。该签名开始时没有任何与引用关联的生命周期：

```
fn first_word(s: &str) -> &str {
```

然后编译器应用第一条规则，该规则规定每个参数都获得自己的生命周期。我们照常称它为 'a，所以现在签名是这样的：

```
fn first_word<'a>(s: &'a str) -> &str {
```

第二条规则适用，因为恰好有一个输入生命周期。第二条规则规定，这个输入参数的生命周期会被赋给输出生命周期，所以现在签名是这样的：

```rust
fn first_word<'a>(s: &'a str) -> &'a str {
```

现在此函数签名中的所有引用都有生命周期了，编译器可以继续进行分析，而不需要程序员在此函数签名中标注生命周期。

让我们看另一个例子，这次使用 longest 函数，当我们开始在清单 10-21 中使用它时，它没有生命周期参数：

```rust
fn longest(x: &str, y: &str) -> &str {
```

让我们应用第一条规则：每个参数都获得自己的生命周期。这次我们有两个参数而不是一个，所以有两个生命周期：

```rust
fn longest<'a, 'b>(x: &'a str, y: &'b str) -> &str {
```

你可以看到第二条规则不适用，因为输入生命周期多于一个。第三条规则也不适用，因为 longest 是一个函数而不是方法，所以没有参数是 self。在遍历完所有三条规则后，我们仍然没有弄清楚返回类型的生命周期是什么。这就是为什么尝试编译清单 10-21 中的代码时我们会得到一个错误：编译器遍历了生命周期省略规则，但仍然无法弄清楚签名中所有引用的生命周期。

因为第三条规则实际上只适用于方法签名，接下来我们将在该上下文中查看生命周期，以了解为什么第三条规则意味着我们不必经常标注方法签名中的生命周期。

## 方法定义中的生命周期标注

当我们在带有生命周期的结构体上实现方法时，我们使用与清单 10-11 中所示的泛型类型参数相同的语法。我们在哪里声明和使用生命周期参数，取决于它们是与结构体字段相关，还是与方法参数和返回值相关。

结构体字段的生命周期名称始终需要在 `impl` 关键字之后声明，然后在结构体名称之后使用，因为这些生命周期是结构体类型的一部分。

在 `impl` 块内的方法签名中，引用可能与结构体字段的引用的生命周期绑定，也可能是独立的。此外，生命周期省略规则通常使得方法签名中不需要生命周期标注。让我们使用我们在清单 10-25 中定义的名为 `ImportantExcerpt` 的结构体来看一些例子。

首先，我们将使用一个名为 level 的方法，它唯一的参数是对 self 的引用，返回值是 i32，它不是对任何事物的引用：

```
impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 {
        3
    }
}
```

`impl` 之后的生命周期参数声明以及类型名称之后的使用是必需的，但由于第一条省略规则，我们不要求标注对 self 的引用的生命周期。

下面是一个应用第三条生命周期省略规则的例子：

```
impl<'a> ImportantExcerpt<'a> {
    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("Attention please: {}", announcement);
        self.part
    }
}
```

这里有两个输入生命周期，所以 Rust 应用第一条生命周期省略规则，并给 `&self` 和 `announcement` 各自分配生命周期。然后，因为其中一个参数是 `&self`，返回类型获得 `&self` 的生命周期，所有生命周期都已得到处理。

## 静态生命周期

我们需要讨论的一个特殊生命周期是 'static，它表示程序的整个持续时间。所有字符串字面量都具有 'static 生命周期，我们可以如下标注：

```
let s: &'static str = "I have a static lifetime.";
```

此字符串的文本直接存储在程序的二进制文件中，该二进制文件始终可用。因此，所有字符串字面量的生命周期都是 'static。

你可能会在错误消息中看到建议使用 'static 生命周期。但在将 'static 指定为引用的生命周期之前，请考虑你拥有的引用是否真的在整个程序的生命周期内存活。即使它可以存活那么久，你也可能要考虑是否希望它存活那么久。大多数情况下，问题源于试图创建悬空引用或可用生命周期不匹配。在这种情况下，解决方案是修复这些问题，而不是指定 'static 生命周期。





### 泛型类型参数、trait 约束和生命周期一起使用

让我们简要看看如何在一个函数中同时指定泛型类型参数、trait 约束和生命周期的语法！

```rust
use std::fmt::Display;

fn longest_with_an_announcement<'a, T>(x: &'a str, y: &'a str, ann: T) -> &'a str
    where T: Display
{
    println!("Announcement! {}", ann);
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```

这是清单 10-22 中的 longest 函数，它返回两个字符串切片中较长的一个。但现在它多了一个名为 ann 的额外参数，其类型为泛型类型 T，该参数可以由任何实现了 Display trait 的类型填充，如 where 子句所指定。这个额外参数会在函数比较字符串切片长度之前被打印，这就是为什么需要 Display trait 约束。由于生命周期是一种泛型，生命周期参数 'a 和泛型类型参数 T 的声明会放在函数名后面尖括号内的同一个列表中。

### 总结

我们在本章中覆盖了很多内容！现在你已经了解了泛型类型参数、trait 和 trait 约束，以及泛型生命周期参数，你已经准备好编写没有重复且能在许多不同场景中工作的代码了。泛型类型参数让你可以将代码应用于不同的类型。trait 和 trait 约束确保即使类型是泛型的，它们也会具有代码所需的行为。你学会了如何使用生命周期标注来确保这种灵活的代码不会包含任何悬垂引用。而所有这些分析都发生在编译时，不会影响运行时性能！

信不信由你，关于我们在本章讨论的主题，还有很多内容需要学习：第 17 章讨论 trait 对象，这是使用 trait 的另一种方式。第 19 章涵盖涉及生命周期标注的更复杂场景，以及一些高级类型系统特性。但接下来，你将学习如何在 Rust 中编写测试，以便确保你的代码按预期方式工作。

# 11 编写自动化测试

![](img/bbd319a26287a2bfc6b979b7d4f184a4_238_0.png)

在 1972 年的文章《谦卑的程序员》中，Edsger W. Dijkstra 说：“程序测试可以非常有效地表明缺陷的存在，但对于表明缺陷的不存在却完全无能为力。”这并不意味着我们不应该尽可能多地进行测试！

程序的正确性是指我们的代码在多大程度上做了我们打算让它做的事情。Rust 在设计时高度关注程序的正确性，但正确性是复杂的，不容易证明。Rust 的类型系统承担了其中很大一部分负担，但类型系统无法捕获每一种不正确性。因此，Rust 在语言中内置了对编写自动化软件测试的支持。

举个例子，假设我们编写一个名为 `add_two` 的函数，它会将传入的数字加 2。这个函数的签名接受一个整数作为参数，并返回一个整数作为结果。当我们实现并编译这个函数时，Rust 会执行你到目前为止学到的所有类型检查和借用检查，以确保例如我们不会向这个函数传递 `String` 值或无效引用。但 Rust 无法检查这个函数是否确实做了我们打算做的事情，也就是返回参数加 2，而不是比如参数加 10 或参数减 50！这就是测试发挥作用的地方。

我们可以编写测试来断言，例如，当我们向 add_two 函数传入 3 时，返回值是 5。每当我们对代码进行更改时，都可以运行这些测试，以确保任何现有的正确行为没有改变。

测试是一项复杂的技能：虽然我们无法在一章中涵盖编写良好测试的每个细节，但我们将讨论 Rust 测试设施的机制。我们将讨论编写测试时可用的标注和宏、运行测试时提供的默认行为和选项，以及如何将测试组织为单元测试和集成测试。

### 如何编写测试

测试是用于验证非测试代码是否按预期方式运行的 Rust 函数。测试函数的函数体通常执行以下三个操作：

- 1. 设置任何所需的数据或状态。
- 2. 运行你想要测试的代码。
- 3. 断言结果是你所期望的。

让我们看看 Rust 为编写执行这些操作的测试而专门提供的特性，其中包括 `test` 属性、一些宏以及 `should_panic` 属性。

### 测试函数的剖析

在最简单的情况下，Rust 中的测试就是一个用 test 属性标注的函数。属性是关于 Rust 代码片段的元数据；一个例子是我们在第 5 章中用于结构体的 derive 属性。要将函数转换为测试函数，在 fn 之前的行添加 #[test]。当你使用 cargo test 命令运行测试时，Rust 会构建一个测试运行器二进制文件，它会运行用 test 属性标注的函数，并报告每个测试函数是通过还是失败。

当我们使用 Cargo 创建新的库项目时，它会自动为我们生成一个包含测试函数的测试模块。这个模块帮助你开始编写测试，这样你就不必在每次开始新项目时都查找测试函数的确切结构和语法。你可以添加任意多个额外的测试函数和任意多个测试模块！

我们将通过试验为我们生成的模板测试来探索测试工作方式的一些方面，而不实际测试任何代码。然后我们将编写一些实际测试，调用我们编写的一些代码，并断言其行为是正确的。

让我们创建一个名为 adder 的新库项目：

```console
$ cargo new adder --lib
    Created library `adder` project
$ cd adder
```

你的 adder 库中 *src/lib.rs* 文件的内容应该如清单 11-1 所示。

*src/lib.rs*

```rust
#[cfg(test)]
mod tests {
    #[test] ❶
    fn it_works() {
        assert_eq!(2 + 2, 4); ❷
    }
}
```

*清单 11-1：由 cargo new 自动生成的测试模块和函数*

现在，让我们忽略前两行，专注于函数，看看它是如何工作的。注意 `#[test]` 标注 ❶：这个属性表明这是一个测试函数，因此测试运行器知道要将这个函数视为测试。我们也可以在 tests 模块中拥有非测试函数，以帮助设置常见场景或执行常见操作，因此我们需要使用 `#[test]` 属性来指示哪些函数是测试。

函数体使用 `assert_eq!` 宏 ❷ 来断言 2 + 2 等于 4。这个断言作为典型测试格式的示例。让我们运行它，看看这个测试是否通过。

`cargo test` 命令会运行我们项目中的所有测试，如清单 11-2 所示。

```console
$ cargo test
   Compiling adder v0.1.0 (file:///projects/adder)
    Finished dev [unoptimized + debuginfo] target(s) in 0.22 secs
     Running target/debug/deps/adder-ce99bcc2479f4607

❶ running 1 test
❷ test tests::it_works ... ok

❸ test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

❹ Doc-tests adder

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

*清单 11-2：运行自动生成的测试时的输出*

Cargo 编译并运行了测试。在 *Compiling*、*Finished* 和 *Running* 行之后，是运行 1 个测试的行 ❶。下一行显示生成的测试函数的名称，名为 *it_works*，以及运行该测试的结果，ok。接下来是运行测试的总体摘要。文本 test result: ok. 表示所有测试都通过了，而 1 passed; 0 failed 部分统计了通过或失败的测试数量。

因为我们没有任何标记为忽略的测试，所以摘要显示 0 ignored。我们也没有过滤正在运行的测试，所以摘要末尾显示 0 filtered out。我们将在第 221 页的“控制测试的运行方式”中讨论忽略和过滤测试。

0 measured 统计信息用于测量性能的基准测试。截至撰写本文时，基准测试仅在 nightly Rust 中可用。有关基准测试的更多信息，请参阅 https://doc.rust-lang.org/nightly/unstable-book/library-features/test.html 处的文档。

测试输出的下一部分以 Doc-tests adder 开头，用于任何文档测试的结果。我们还没有任何文档测试，但 Rust 可以编译出现在 API 文档中的任何代码示例。这个特性帮助我们保持文档和代码同步！我们将在第 295 页的“作为测试的文档注释”中讨论如何编写文档测试。现在，我们将忽略 Doc-tests 输出。

让我们更改测试的名称，看看这会如何改变测试输出。将 it_works 函数更改为不同的名称，例如 exploration，如下所示：

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn exploration() {
        assert_eq!(2 + 2, 4);
    }
}
```

然后再次运行 cargo test。输出现在显示 exploration 而不是 it_works：

```text
running 1 test
test tests::exploration ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

让我们再添加一个测试，但这次我们要创建一个会失败的测试！当测试函数中的某些内容发生 panic 时，测试就会失败。每个测试都在一个新线程中运行，当主线程看到测试线程已经终止时，该测试会被标记为失败。我们在第 9 章中讨论过导致 panic 的最简单方法，即调用 panic! 宏。输入新的测试 another，使你的 src/lib.rs 文件看起来像清单 11-3。

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn exploration() {
        assert_eq!(2 + 2, 4);
    }
}
```





```rust
#[test]
fn another() {
    panic!("Make this test fail");
}
```

清单 11-3：添加第二个测试，它将失败，因为我们调用了 panic! 宏

再次使用 cargo test 运行测试。输出应类似清单 11-4，其中显示我们的 exploration 测试通过，而 another 失败。

```text
running 2 tests
test tests::exploration ... ok
❶ test tests::another ... FAILED

❷ failures:

---- tests::another stdout ----
thread 'tests::another' panicked at 'Make this test fail', src/lib.rs:10:8
note: Run with `RUST_BACKTRACE=1` for a backtrace.

❸ failures:
    tests::another

❹ test result: FAILED. 1 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out

error: test failed
```

清单 11-4：一个测试通过而另一个测试失败时的测试结果

test tests::another 这一行显示的不是 ok，而是 FAILED ❶。在单独的结果和摘要之间出现了两个新部分：第一部分 ❷ 显示每个测试失败的详细原因。在本例中，another 失败是因为它在 'Make this test fail' 处触发 panic，这发生在 src/lib.rs 文件的第 10 行。下一部分 ❸ 只列出所有失败测试的名称，这在测试很多且失败测试的详细输出很多时很有用。我们可以使用失败测试的名称只运行该测试，从而更容易调试它；我们将在第 221 页的“控制测试的运行方式”中更详细地讨论运行测试的方法。

摘要行在最后显示 ❹：总体而言，我们的测试结果是 FAILED。我们有一个测试通过，一个测试失败。

既然你已经看到了测试在不同场景下的结果，让我们来看看除 panic! 之外在测试中很有用的一些宏。

## 使用 assert! 宏检查结果

标准库提供的 assert! 宏在你希望确保测试中的某个条件求值为 true 时很有用。我们给 assert! 宏一个求值为布尔值的参数。如果该值为 true，assert! 什么也不做，测试通过。如果该值为 false，assert! 宏会调用 panic! 宏，从而导致测试失败。使用 assert! 宏有助于我们检查代码是否按预期方式运行。

在第 95 页的清单 5-15 中，我们使用了一个 `Rectangle` 结构体和一个 `can_hold` 方法，它们在清单 11-5 中重复出现。让我们把这段代码放入 `src/lib.rs` 文件，并使用 `assert!` 宏为它编写一些测试。

`src/lib.rs`

```rust
#[derive(Debug)]
pub struct Rectangle {
    length: u32,
    width: u32,
}

impl Rectangle {
    pub fn can_hold(&self, other: &Rectangle) -> bool {
        self.length > other.length && self.width > other.width
    }
}
```

*清单 11-5：使用第 5 章中的 Rectangle 结构体及其 can_hold 方法*

`can_hold` 方法返回一个布尔值，这意味着它是 `assert!` 宏的完美用例。在清单 11-6 中，我们编写了一个测试来演练 `can_hold` 方法：创建一个长度为 8、宽度为 7 的 `Rectangle` 实例，并断言它可以容纳另一个长度为 5、宽度为 1 的 `Rectangle` 实例。

`src/lib.rs`

```rust
#[cfg(test)]
mod tests {
    ❶ use super::*;

    #[test]
    ❷ fn larger_can_hold_smaller() {
        ❸ let larger = Rectangle { length: 8, width: 7 };
        let smaller = Rectangle { length: 5, width: 1 };

        ❹ assert!(larger.can_hold(&smaller));
    }
}
```

*清单 11-6：一个针对 can_hold 的测试，检查较大的矩形是否确实能容纳较小的矩形*

注意，我们在 tests 模块内添加了一行新代码：`use super::*;` ❶。tests 模块是一个常规模块，遵循我们在第 115 页“在模块树中引用项的路径”中介绍的常用可见性规则。因为 tests 模块是一个内部模块，我们需要将外部模块中受测代码引入内部模块的作用域。这里我们使用 glob，以便我们在外部模块中定义的任何内容都可供此 tests 模块使用。

我们将测试命名为 `larger_can_hold_smaller` ❷，并创建了我们需要的两个 `Rectangle` 实例 ❸。然后我们调用 `assert!` 宏，并将调用 `larger.can_hold(&smaller)` 的结果传递给它 ❹。这个表达式应该返回 true，所以我们的测试应该通过。让我们试试看！

```text
running 1 test
test tests::larger_can_hold_smaller ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

它确实通过了！让我们再添加一个测试，这次断言较小的矩形不能容纳较大的矩形：

```rust
src/lib.rs
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn larger_can_hold_smaller() {
        // --snip--
    }

    #[test]
    fn smaller_cannot_hold_larger() {
        let larger = Rectangle { length: 8, width: 7 };
        let smaller = Rectangle { length: 5, width: 1 };

        assert!(!smaller.can_hold(&larger));
    }
}
```

因为在这种情况下 can_hold 函数的正确结果是 false，所以我们需要在将其传递给 assert! 宏之前对该结果取反。因此，如果 can_hold 返回 false，我们的测试就会通过：

```text
running 2 tests
test tests::smaller_cannot_hold_larger ... ok
test tests::larger_can_hold_smaller ... ok

test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

两个测试都通过了！现在让我们看看当我们在代码中引入一个 bug 时，测试结果会发生什么。让我们修改 can_hold 方法的实现，在比较长度时将大于号替换为小于号：

```rust
// --snip--
impl Rectangle {
    pub fn can_hold(&self, other: &Rectangle) -> bool {
        self.length < other.length && self.width > other.width
    }
}
```

现在运行测试会产生以下结果：

```text
running 2 tests
test tests::smaller_cannot_hold_larger ... ok
test tests::larger_can_hold_smaller .... FAILED

failures:

---- tests::larger_can_hold_smaller stdout ----
thread 'tests::larger_can_hold_smaller' panicked at 'assertion failed:
  larger.can_hold(&smaller)', src/lib.rs:22:8
note: Run with `RUST_BACKTRACE=1` for a backtrace.

failures:
  tests::larger_can_hold_smaller

test result: FAILED. 1 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out
```

我们的测试捕获到了这个 bug！因为 larger.length 是 8，smaller.length 是 5，can_hold 中长度的比较现在返回 false：8 不小于 5。

## 使用 assert_eq! 和 assert_ne! 宏测试相等性

测试功能的一种常见方法是将受测代码的结果与你期望代码返回的值进行比较，以确保它们相等。你可以使用 assert! 宏并传递一个使用 == 运算符的表达式来做到这一点。然而，这是一种非常常见的测试，因此标准库提供了一对宏——assert_eq! 和 assert_ne!——来更方便地执行此测试。这些宏分别比较两个参数是否相等或不等。如果断言失败，它们还会打印这两个值，这使得更容易看出测试失败的原因；相反，assert! 宏只表明它为 == 表达式得到了 false 值，而不是导致该 false 值的值。

在清单 11-7 中，我们编写了一个名为 add_two 的函数，它将其参数加 2 并返回结果。然后我们使用 assert_eq! 宏测试此函数。

```rust
# src/lib.rs
pub fn add_two(a: i32) -> i32 {
    a + 2
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn it_adds_two() {
        assert_eq!(4, add_two(2));
    }
}
```

*清单 11-7：使用 assert_eq! 宏测试 add_two 函数*

让我们检查它是否通过！

```text
running 1 test
test tests::it_adds_two ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

我们传递给 `assert_eq!` 宏的第一个参数 4 等于调用 `add_two(2)` 的结果。此测试对应的行是 `tests::it_adds_two ... ok`，`ok` 文本表明我们的测试通过了！

让我们在我们的代码中引入一个 bug，看看使用 `assert_eq!` 的测试失败时是什么样子。将 `add_two` 函数的实现改为加 3：

```rust
pub fn add_two(a: i32) -> i32 {
    a + 3
}
```

再次运行测试：

```text
running 1 test
test tests::it_adds_two ... FAILED

failures:

---- tests::it_adds_two stdout ----
❶ thread 'tests::it_adds_two' panicked at 'assertion failed:
(left == right)'
❷ left: 4,
❸ right: 5', src/lib.rs:11:8
note: Run with `RUST_BACKTRACE=1` for a backtrace.

failures:
    tests::it_adds_two

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out
```

我们的测试捕获到了这个 bug！`it_adds_two` 测试失败，显示消息 `assertion failed: (left == right)` ❶，并显示 left 是 4 ❷，right 是 5 ❸。这条消息很有用，帮助我们开始调试：它意味着 `assert_eq!` 的 left 参数是 4，但 right 参数（我们在这里写的是 `add_two(2)`）是 5。

注意，在某些语言和测试框架中，断言两个值相等的函数的参数称为 `expected` 和 `actual`，并且我们指定参数的顺序很重要。然而，在 Rust 中，它们称为 `left` 和 `right`，并且我们指定期望值以及受测代码产生的值的顺序并不重要。我们可以将此测试中的断言写成 `assert_eq!(add_two(2), 4)`，这将导致失败消息显示 `assertion failed: (left == right)`，并且 left 是 5，right 是 4。




`assert_ne!` 宏在我们给它的两个值不相等时会通过，在它们相等时会失败。这个宏最适用于这样的场景：我们不确定某个值*会是什么*，但我们知道如果代码按我们的预期运行，这个值*肯定不会是什么*。例如，假设我们正在测试一个保证会以某种方式改变其输入的函数，但输入被改变的方式取决于我们运行测试时是星期几，那么最合适的断言可能就是函数的输出不等于输入。

在底层，`assert_eq!` 和 `assert_ne!` 宏分别使用运算符 `==` 和 `!=`。当断言失败时，这些宏会用调试格式打印它们的参数，这意味着被比较的值必须实现 `PartialEq` 和 `Debug` trait。所有原始类型和大多数标准库类型都实现了这些 trait。对于你定义的结构体和枚举，你需要实现 `PartialEq` 才能断言这些类型的值相等或不等。你还需要实现 `Debug`，以便在断言失败时打印这些值。由于这两个 trait 都是可派生的 trait，正如第 91 页的清单 5-12 中所提到的，通常只需在你的结构体或枚举定义上添加 `#[derive(PartialEq, Debug)]` 注解即可。关于这些以及其他可派生 trait 的更多细节，请参见附录 C。

### 添加自定义失败消息

你还可以向 `assert!`、`assert_eq!` 和 `assert_ne!` 宏添加自定义消息，作为可选参数与失败消息一起打印。在 `assert!` 的那一个必需参数之后，或在 `assert_eq!` 和 `assert_ne!` 的两个必需参数之后指定的任何参数，都会被传递给 `format!` 宏（在第 139 页的“使用 + 运算符或 format! 宏进行拼接”一节中讨论过），因此你可以传入一个包含 `{}` 占位符的格式字符串，以及要填入这些占位符的值。自定义消息有助于说明断言的含义；当测试失败时，你会更清楚代码的问题出在哪里。

例如，假设我们有一个按名字向人们打招呼的函数，我们想测试传入函数的那个名字是否出现在输出中：

`src/lib.rs`

```rust
pub fn greeting(name: &str) -> String {
    format!("Hello {}!", name)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn greeting_contains_name() {
        let result = greeting("Carol");
        assert!(result.contains("Carol"));
    }
}
```

这个程序的需求还没有确定下来，而且我们相当确定问候语开头的 `Hello` 文本会发生变化。

我们决定不想在需求变化时还得更新测试，因此我们不去检查输出与问候函数返回的值是否完全相等，而只是断言输出中包含输入参数的文本。

让我们在这段代码中引入一个 bug，把 greeting 改成不包含 name，看看这个测试失败是什么样子：

```rust
pub fn greeting(name: &str) -> String {
    String::from("Hello!")
}
```

运行这个测试会产生以下结果：

```text
running 1 test
test tests::greeting_contains_name ... FAILED

failures:

---- tests::greeting_contains_name stdout ----
thread 'tests::greeting_contains_name' panicked at 'assertion failed: result.contains("Carol")', src/lib.rs:12:8
note: Run with `RUST_BACKTRACE=1` for a backtrace.

failures:
    tests::greeting_contains_name
```

这个结果只是表明断言失败了，以及断言位于哪一行。在这种情况下，更有用的失败消息应该打印我们从问候函数得到的值。让我们修改测试函数，给它一个自定义失败消息，这个消息由格式字符串构成，其中的占位符填入我们从问候函数实际得到的值：

```rust
#[test]
fn greeting_contains_name() {
    let result = greeting("Carol");
    assert!(
        result.contains("Carol"),
        "Greeting did not contain name, value was `{}`", result
    );
}
```

现在当我们运行测试时，会得到一条信息更丰富的错误消息：

```text
---- tests::greeting_contains_name stdout ----
thread 'tests::greeting_contains_name' panicked at 'Greeting did not contain name, value was `Hello`', src/lib.rs:12:8
note: Run with `RUST_BACKTRACE=1` for a backtrace.
```

我们可以在测试输出中看到实际得到的值，这能帮助我们调试实际发生的事情，而不是我们期望发生的事情。

### 使用 should_panic 检查 panic

除了检查我们的代码返回我们期望的正确值之外，检查代码是否按我们期望的方式处理错误条件也很重要。例如，考虑我们在第 168 页清单 9-10 中创建的 Guess 类型。使用 Guess 的其他代码依赖于这样一个保证：Guess 实例只会包含 1 到 100 之间的值。我们可以编写一个测试，确保试图用超出该范围的值创建 Guess 实例会引发 panic。

我们通过在测试函数上添加另一个属性 should_panic 来做到这一点。这个属性使得如果函数内部的代码发生 panic，测试就通过；如果函数内部的代码没有 panic，测试就会失败。

清单 11-8 展示了一个测试，它检查 Guess::new 的错误条件是否在我们期望的时候发生。

`src/lib.rs`

```rust
pub struct Guess {
    value: i32,
}

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 || value > 100 {
            panic!("Guess value must be between 1 and 100, got {}.", value);
        }

        Guess {
            value
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    #[should_panic]
    fn greater_than_100() {
        Guess::new(200);
    }
}
```

*清单 11-8：测试某个条件会导致 panic！*

我们把 `#[should_panic]` 属性放在 `#[test]` 属性之后、它所应用的测试函数之前。让我们看看这个测试通过时的结果：

```text
running 1 test
test tests::greater_than_100 ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

看起来不错！现在让我们引入一个 bug，移除 new 函数在值大于 100 时会 panic 的条件：

```rust
// --snip--

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 {
            panic!(
                "Guess value must be between 1 and 100, got {}.", value
            );
        }

        Guess {
            value
        }
    }
}
```

当我们运行清单 11-8 中的测试时，它会失败：

```text
running 1 test
test tests::greater_than_100 ... FAILED

failures:

failures:

tests::greater_than_100

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out
```

在这种情况下我们没有得到很有帮助的消息，但当我们查看测试函数时，会看到它带有 `#[should_panic]` 注解。我们得到的失败意味着测试函数中的代码没有引发 panic。使用 `should_panic` 的测试可能不够精确，因为它们只表明代码引发了某种 panic。即使测试因为与我们期望发生的原因不同的原因而 panic，`should_panic` 测试也会通过。为了使 `should_panic` 测试更精确，我们可以给 `should_panic` 属性添加一个可选的 expected 参数。测试框架会确保失败消息包含所提供的文本。例如，考虑清单 11-9 中修改后的 Guess 代码，其中 new 函数会根据值太小还是太大而 panic 出不同的消息。

```rust
// --snip--

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 {
            panic!("Guess value must be greater than or equal to 1, got {}.",
                value);
        } else if value > 100 {
            panic!("Guess value must be less than or equal to 100, got {}.",
                value);
        }
    }
}
```




```rust
Guess {
    value
}
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    #[should_panic(expected = "Guess value must be less than or equal to 100")]
    fn greater_than_100() {
        Guess::new(200);
    }
}
```

*清单 11-9：测试某个条件会导致 panic! 并带有特定的 panic 消息*

这个测试会通过，因为我们在 `should_panic` 属性的 `expected` 参数中放入的值是 `Guess::new` 函数 panic 时产生的消息的子字符串。我们本可以指定我们期望的整个 panic 消息，在这种情况下它将是 `Guess value must be less than or equal to 100, got 200`。你在 `should_panic` 的 `expected` 参数中选择指定什么，取决于 panic 消息中有多少是唯一的或动态的，以及你希望测试有多精确。在这种情况下，panic 消息的一个子字符串就足以确保测试函数中的代码执行 `else if value > 100` 分支。

为了看看带有预期消息的 `should_panic` 测试失败时会发生什么，让我们再次通过交换 `if value < 1` 和 `else if value > 100` 代码块的主体，在代码中引入一个 bug：

```rust
if value < 1 {
    panic!("Guess value must be less than or equal to 100, got {}.", value);
} else if value > 100 {
    panic!("Guess value must be greater than or equal to 1, got {}.", value);
}
```

这次当我们运行 `should_panic` 测试时，它会失败：

```text
running 1 test
test tests::greater_than_100 ... FAILED

failures:

---- tests::greater_than_100 stdout ----
thread 'tests::greater_than_100' panicked at 'Guess value must be
greater than or equal to 1, got 200.', src/lib.rs:11:12
note: Run with `RUST_BACKTRACE=1` for a backtrace.
note: Panic did not include expected string 'Guess value must be less than or
equal to 100'.

failures:
    tests::greater_than_100

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out
```

失败消息表明，这个测试确实如我们所预期的那样 panic 了，但 panic 消息没有包含预期的字符串 'Guess value must be less than or equal to 100'。在这种情况下我们实际得到的 panic 消息是 `Guess value must be greater than or equal to 1, got 200`。现在我们可以开始找出我们的 bug 在哪里了！

### 在测试中使用 Result<T, E>

到目前为止，我们编写的测试在失败时会 panic。我们也可以编写使用 `Result<T, E>` 的测试！下面是清单 11-1 中的测试，经过改写以使用 `Result<T, E>` 并返回 `Err`，而不是 panic：

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn it_works() -> Result<(), String> {
        if 2 + 2 == 4 {
            Ok(())
        } else {
            Err(String::from("two plus two does not equal four"))
        }
    }
}
```

`it_works` 函数现在有一个返回类型 `Result<(), String>`。在函数体中，我们不再调用 `assert_eq!` 宏，而是在测试通过时返回 `Ok(())`，在测试失败时返回一个内部包含 `String` 的 `Err`。

编写返回 `Result<T, E>` 的测试，使你可以使用测试体中的问号运算符，这是一种方便的方式来编写这样的测试：如果其中任何操作返回 `Err` 变体，测试就应当失败。

你不能在使用 `Result<T, E>` 的测试上使用 `#[should_panic]` 注解。相反，当测试应当失败时，你应该直接返回一个 `Err` 值。

现在你已经知道了几种编写测试的方法，让我们看看运行测试时发生了什么，并探索我们可以与 `cargo test` 一起使用的不同选项。

## 控制测试的运行方式

正如 `cargo run` 编译你的代码然后运行生成的二进制文件一样，`cargo test` 以测试模式编译你的代码并运行生成的测试二进制文件。你可以指定命令行选项来改变 `cargo test` 的默认行为。例如，`cargo test` 生成的二进制文件的默认行为是并行运行所有测试，并捕获测试运行期间生成的输出，防止输出被显示，并使与测试结果相关的输出更易读。

一些命令行选项传给 `cargo test`，一些传给生成的测试二进制文件。为了分隔这两类参数，你要先列出传给 `cargo test` 的参数，然后是分隔符 `--`，接着是传给测试二进制文件的参数。运行 `cargo test --help` 会显示你可以与 `cargo test` 一起使用的选项，运行 `cargo test -- --help` 会显示你可以在分隔符 `--` 之后使用的选项。

### 并行或连续运行测试

当你运行多个测试时，默认情况下它们使用线程并行运行。这意味着测试会更快完成，因此你可以更快获得关于代码是否工作的反馈。由于测试同时运行，请确保你的测试不依赖于彼此或任何共享状态，包括共享环境，例如当前工作目录或环境变量。

例如，假设你的每个测试都运行一些代码，在磁盘上创建一个名为 `test-output.txt` 的文件并向该文件写入一些数据。然后每个测试读取该文件中的数据，并断言该文件包含某个特定值，而这个值在每个测试中都不同。由于测试同时运行，一个测试可能在另一个测试写入和读取文件之间覆盖该文件。那么第二个测试将会失败，不是因为代码不正确，而是因为测试在并行运行时相互干扰。一种解决方案是确保每个测试写入不同的文件；另一种解决方案是一次运行一个测试。

如果你不想并行运行测试，或者你想对使用的线程数进行更细粒度的控制，你可以将 `--test-threads` 标志和你想要使用的线程数发送给测试二进制文件。看看下面的示例：

```console
$ cargo test -- --test-threads=1
```

我们将测试线程数设置为 1，告诉程序不要使用任何并行性。使用一个线程运行测试会比并行运行花费更长时间，但如果测试共享状态，它们不会相互干扰。

### 显示函数输出

默认情况下，如果测试通过，Rust 的测试库会捕获打印到标准输出的任何内容。例如，如果我们在测试中调用 `println!` 并且测试通过，我们不会在终端中看到 `println!` 的输出；我们只会看到指示测试通过的那一行。如果测试失败，我们会看到打印到标准输出的内容以及失败消息的其余部分。

作为示例，清单 11-10 有一个愚蠢的函数，它打印其参数的值并返回 10，还有一个通过的测试和一个失败的测试。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_253_0.png)

```rust
fn prints_and_returns_10(a: i32) -> i32 {
    println!("I got the value {}", a);
    10
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn this_test_will_pass() {
        let value = prints_and_returns_10(4);
        assert_eq!(10, value);
    }

    #[test]
    fn this_test_will_fail() {
        let value = prints_and_returns_10(8);
        assert_eq!(5, value);
    }
}
```

*清单 11-10：针对调用 println! 的函数的测试*

当我们用 `cargo test` 运行这些测试时，我们会看到以下输出：

```text
running 2 tests
test tests::this_test_will_pass ... ok
test tests::this_test_will_fail ... FAILED

failures:

---- tests::this_test_will_fail stdout ----
❶ I got the value 8
thread 'tests::this_test_will_fail' panicked at 'assertion failed: `(left == right)`
  left: `5`,
 right: `10`, src/lib.rs:19:8
note: Run with `RUST_BACKTRACE=1` for a backtrace.

failures:
    tests::this_test_will_fail

test result: FAILED. 1 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out
```

注意，在这个输出中我们看不到 `I got the value 4`，而这是通过的测试运行时打印的内容。该输出已被捕获。失败测试的输出 `I got the value 8` ❶ 出现在测试摘要输出的部分中，该部分还显示了测试失败的原因。

如果我们还想看到通过测试的打印值，我们可以使用 `--nocapture` 标志禁用输出捕获行为：

```console
$ cargo test -- --nocapture
```




当我们再次使用 --nocapture 标志运行清单 11-10 中的测试时，我们会看到以下输出：

```text
running 2 tests
I got the value 4
I got the value 8
test tests::this_test_will_pass ... ok
test tests::this_test_will_fail ... FAILED
failures:
---- this_test_will_fail stdout ----
panicked at 'assertion failed: `(left == right)`
  left: `5`,
  right: `10`', src/lib.rs:19:8
note: run with `RUST_BACKTRACE=1` for a backtrace.
failures:
    tests::this_test_will_fail

test result: FAILED. 1 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out
```

注意，测试和测试结果的输出是交错的；原因是测试正在并行运行，正如我们在上一节中讨论的那样。尝试使用 --test-threads=1 选项和 --nocapture 标志，看看输出会是什么样子！

## 按名称运行测试子集

有时，运行完整的测试套件可能需要很长时间。如果你正在处理某个特定区域的代码，你可能只想运行与该代码相关的测试。你可以通过将你想要运行的测试的名称作为参数传递给 cargo test 来选择要运行哪些测试。

为了演示如何运行测试子集，我们将为 add_two 函数创建三个测试，如清单 11-11 所示，并选择要运行哪些测试。

```rust
src/lib.rs
pub fn add_two(a: i32) -> i32 {
    a + 2
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn add_two_and_two() {
        assert_eq!(4, add_two(2));
    }

    #[test]
    fn add_three_and_two() {
        assert_eq!(5, add_two(3));
    }

    #[test]
    fn one_hundred() {
        assert_eq!(102, add_two(100));
    }
}
```

*清单 11-11：三个具有三个不同名称的测试*

如果我们不传递任何参数运行测试，就像我们之前看到的那样，所有测试都将并行运行：

```text
running 3 tests
test tests::add_two_and_two ... ok
test tests::add_three_and_two ... ok
test tests::one_hundred ... ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

### 运行单个测试

我们可以将任何测试函数的名称传递给 `cargo test`，以仅运行该测试：

```text
$ cargo test one_hundred
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running target/debug/deps/adder-06a75b4a1f2515e9

running 1 test
test tests::one_hundred ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 2 filtered out
```

只有名称为 `one_hundred` 的测试运行了；另外两个测试不匹配该名称。测试输出通过在摘要行末尾显示 `2 filtered out`，让我们知道我们拥有的测试比这个命令运行的测试要多。

我们不能以这种方式指定多个测试的名称；只有传递给 `cargo test` 的第一个值会被使用。但是有一种方法可以运行多个测试。

### 过滤以运行多个测试

我们可以指定测试名称的一部分，任何名称与该值匹配的测试都将运行。例如，因为我们有两个测试的名称包含 `add`，我们可以通过运行 `cargo test add` 来运行这两个测试：

```text
$ cargo test add
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running target/debug/deps/adder-06a75b4a1f2515e9

running 2 tests
test tests::add_two_and_two ... ok
test tests::add_three_and_two ... ok

test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 1 filtered out
```

此命令运行了名称中包含 `add` 的所有测试，并过滤掉了名为 `one_hundred` 的测试。还要注意，测试出现的模块会成为测试名称的一部分，因此我们可以通过按模块名称过滤来运行模块中的所有测试。

### 除非特别要求，否则忽略某些测试

有时，一些特定的测试执行起来非常耗时，因此你可能希望在大多数 `cargo test` 运行期间排除它们。与其将所有你确实想要运行的测试列为参数，不如使用 `ignore` 属性标注耗时的测试以排除它们，如下所示：

```rust
// src/lib.rs
#[test]
fn it_works() {
    assert_eq!(2 + 2, 4);
}

#[test]
#[ignore]
fn expensive_test() {
    // code that takes an hour to run
}
```

在 `#[test]` 之后，我们向想要排除的测试添加 `#[ignore]` 行。现在当我们运行测试时，`it_works` 会运行，但 `expensive_test` 不会：

```text
$ cargo test
   Compiling adder v0.1.0 (file:///projects/adder)
     Finished dev [unoptimized + debuginfo] target(s) in 0.24 secs
     Running target/debug/deps/adder-ce99bccc2479f4607

running 2 tests
test expensive_test ... ignored
test it_works ... ok

test result: ok. 1 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out
```

`expensive_test` 函数被列为忽略。如果我们只想运行被忽略的测试，我们可以使用 `cargo test -- --ignored`：

```text
$ cargo test -- --ignored
     Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running target/debug/deps/adder-ce99bccc2479f4607

running 1 test
test expensive_test ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 1 filtered out
```

通过控制运行哪些测试，你可以确保你的 `cargo test` 结果很快返回。当你到了检查 `ignored` 测试结果并且有时间等待结果的时候，你可以改为运行 `cargo test` `-- --ignored`。

## 测试组织

正如本章开头所提到的，测试是一门复杂的学科，不同的人使用不同的术语和组织方式。Rust 社区从两个主要类别来考虑测试：`unit tests` 和 `integration tests`。`Unit tests` 很小且更专注，一次隔离地测试一个模块，并且可以测试私有接口。`Integration tests` 完全位于你的库之外，以任何其他外部代码相同的方式使用你的代码，只使用公共接口，并且每个测试可能会执行多个模块。

编写这两种测试都很重要，以确保你的库的各个部分单独和一起都能按你的预期工作。

### 单元测试

单元测试的目的是将每个代码单元与代码的其余部分隔离开来测试，以快速确定代码在何处以及未在何处按预期工作。你将在 `src` 目录中每个包含被测试代码的文件中放置单元测试。约定是在每个文件中创建一个名为 `tests` 的模块来包含测试函数，并使用 `#[cfg(test)]` 标注该模块。

### tests 模块和 `#[cfg(test)]`

对 `tests` 模块使用 `#[cfg(test)]` 标注会告诉 Rust 仅在你运行 `cargo test` 时编译和运行测试代码，而不是在你运行 `cargo build` 时。当你只想构建库时，这可以节省编译时间，并且可以节省生成编译产物中的空间，因为测试不包含在内。你会看到，因为集成测试放在不同的目录中，它们不需要 `#[cfg(test)]` 标注。然而，因为单元测试与代码放在同一个文件中，所以你会使用 `#[cfg(test)]` 来指定它们不应包含在编译结果中。

回想一下，当我们在本章第一节中生成新的 `adder` 项目时，Cargo 为我们生成了这段代码：

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn it_works() {
        assert_eq!(2 + 2, 4);
    }
}
```

*src/lib.rs*

这段代码是自动生成的测试模块。属性 `cfg` 代表 *配置*，并告诉 Rust 只有在给定某个配置选项时，才应包含后续项。在这种情况下，配置选项是 `test`，它由 Rust 提供用于编译和运行测试。通过使用 `cfg` 属性，Cargo 仅在我们主动使用 `cargo test` 运行测试时编译我们的测试代码。这包括可能在此模块内的任何辅助函数，以及使用 `#[test]` 标注的函数。

### 测试私有函数

测试社区内部对是否应该直接测试私有函数存在争论，而其他语言使测试私有函数变得困难或不可能。无论你遵循哪种测试理念，Rust 的隐私规则确实允许你测试私有函数。考虑清单 11-12 中具有私有函数 `internal_adder` 的代码。

`src/lib.rs`

```rust
pub fn add_two(a: i32) -> i32 {
    internal_adder(a, 2)
}

fn internal_adder(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn internal() {
        assert_eq!(4, internal_adder(2, 2));
    }
}
```

*清单 11-12：测试私有函数*

注意，`internal_adder` 函数没有标记为 `pub`，但因为测试只是 Rust 代码，而 `tests` 模块只是另一个模块，所以你可以将 `internal_adder` 引入测试的作用域并调用它。如果你认为私有函数不应该被测试，Rust 中没有任何东西会强迫你这样做。

### 集成测试

在 Rust 中，集成测试完全位于你的库之外。它们以任何其他代码相同的方式使用你的库，这意味着它们只能调用属于你的库公共 API 的函数。它们的目的是测试你库的许多部分是否能正确协同工作。单独工作正确的代码单元在集成时可能会出现问题，因此对集成代码的测试覆盖也很重要。要创建集成测试，你首先需要有一个 `tests` 目录。



## tests 目录

我们在项目目录的顶层创建一个 `tests` 目录，与 `src` 并列。Cargo 知道要在此目录中查找集成测试文件。然后我们可以在此目录中创建任意多个测试文件，Cargo 会将每个文件作为单独的 crate 进行编译。

让我们创建一个集成测试。在 `src/lib.rs` 文件中保留清单 11-12 中的代码，创建一个 `tests` 目录，创建一个名为 `tests/integration_test.rs` 的新文件，并输入清单 11-13 中的代码。

```rust
use adder;

#[test]
fn it_adds_two() {
    assert_eq!(4, adder::add_two(2));
}
```

**清单 11-13：`adder` crate 中某个函数的集成测试**

我们在代码顶部添加了 `use adder`，这是单元测试中不需要的。原因是 `tests` 目录中的每个测试都是一个单独的 crate，因此我们需要将库引入每个测试 crate 的作用域。

我们不需要用 `#[cfg(test)]` 标注 `tests/integration_test.rs` 中的任何代码。Cargo 会特殊处理 `tests` 目录，并且只在我们运行 `cargo test` 时编译该目录中的文件。现在运行 cargo test：

```bash
$ cargo test
   Compiling adder v0.1.0 (file:///projects/adder)
    Finished dev [unoptimized + debuginfo] target(s) in 0.31 secs
     Running target/debug/deps/adder-abcdabcd

running 1 test
test tests::internal ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

     Running target/debug/deps/integration_test-ce99bcc2479f4607

running 1 test
test it_adds_two ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Doc-tests adder

running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

输出的三个部分包括单元测试、集成测试和文档测试。单元测试的第一部分与我们之前看到的一样：每个单元测试一行（其中一个名为 `internal`，是我们在清单 11-12 中添加的），然后是单元测试的汇总行。

集成测试部分以 `Running target/debug/deps/integration_test-ce99bc2479f4607` 这一行开始（你输出末尾的哈希会不同）。接下来，该集成测试中的每个测试函数各占一行，而在 Doc-tests adder 部分开始之前，还有一行该集成测试结果的汇总行。

与向单元测试部分添加更多单元测试函数会增加更多结果行类似，向集成测试文件添加更多测试函数会增加该集成测试文件部分的结果行。每个集成测试文件都有自己的部分，因此如果我们在 `tests` 目录中添加更多文件，就会有更多集成测试部分。

我们仍然可以通过将测试函数的名称作为参数传递给 `cargo test` 来运行特定的集成测试函数。要运行特定集成测试文件中的所有测试，请使用 `cargo test` 的 `--test` 参数，后跟文件名：

```bash
$ cargo test --test integration_test
   Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
    Running target/debug/integration_test-952a27e0126bb565

running 1 test
test it_adds_two ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

此命令仅运行 `tests/integration_test.rs` 文件中的测试。

### 集成测试中的子模块

随着添加更多集成测试，你可能希望在 `tests` 目录中创建多个文件来帮助组织它们；例如，你可以按测试功能对测试函数进行分组。如前所述，`tests` 目录中的每个文件都会作为其自己的独立 crate 进行编译。

将每个集成测试文件视为其自己的 crate 有助于创建更接近最终用户使用你的 crate 的方式的独立作用域。然而，这意味着 `tests` 目录中的文件不像 `src` 中的文件那样共享相同的行为，正如你在第 7 章中关于如何将代码分离到模块和文件中所学到的那样。

`tests` 目录中文件的不同行为在你有一组可在多个集成测试文件中使用的辅助函数，并尝试按照第 127 页“将模块分离到不同文件”中的步骤将它们提取到一个公共模块时最为明显。例如，如果我们创建 `tests/common.rs` 并在其中放置一个名为 `setup` 的函数，我们就可以向 `setup` 添加一些代码，这些代码我们希望从多个测试文件中的多个测试函数调用：

**tests/common.rs**

```rust
pub fn setup() {
    // setup code specific to your library's tests would go here
}
```

当我们再次运行测试时，即使该文件不包含任何测试函数，我们也没有从任何地方调用 setup 函数，我们仍会在测试输出中看到 `common.rs` 文件的新部分：

```bash
running 1 test
test tests::internal ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Running target/debug/deps/common-b880b7b6f1be2bd70

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Running target/debug/deps/integration_test-d993c68b431d39df

running 1 test
test it_adds_two ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Doc-tests adder

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

让 `common` 出现在测试结果中并显示 **运行 0 个测试** 并不是我们想要的。我们只是想与其他集成测试文件共享一些代码。

为了避免 `common` 出现在测试输出中，我们将不创建 `tests/common.rs`，而是创建 `tests/common/mod.rs`。这是 Rust 也能理解的另一种命名约定。以这种方式命名文件会告诉 Rust 不要将 `common` 模块视为集成测试文件。当我们把 setup 函数代码移动到 `tests/common/mod.rs` 并删除 `tests/common.rs` 文件后，测试输出中的该部分将不再出现。`tests` 目录子目录中的文件不会被编译为单独的 crate，也不会在测试输出中有对应的部分。

创建 `tests/common/mod.rs` 后，我们可以将其作为模块在任何集成测试文件中使用。下面是从 `tests/integration_test.rs` 中的 `it_adds_two` 测试调用 setup 函数的示例：

```rust
use adder;
mod common;

#[test]
fn it_adds_two() {
    common::setup();
    assert_eq!(4, adder::add_two(2));
}
```

请注意，`mod common;` 声明与我们在第 128 页清单 7-21 中演示的模块声明相同。然后在测试函数中，我们可以调用 `common::setup()` 函数。

## 二进制 crate 的集成测试

如果我们的项目是一个仅包含 `src/main.rs` 文件而没有 `src/lib.rs` 文件的二进制 crate，我们就无法在 `tests` 目录中创建集成测试，也无法通过 `use` 语句将 `src/main.rs` 文件中定义的函数引入作用域。只有库 crate 会暴露其他 crate 可以使用的函数；二进制 crate 旨在独立运行。

这是提供二进制的 Rust 项目通常有一个简单的 `src/main.rs` 文件来调用位于 `src/lib.rs` 文件中的逻辑的原因之一。使用这种结构，集成测试可以通过 `use` 测试库 crate，以验证重要功能。如果重要功能正常工作，那么 `src/main.rs` 文件中的少量代码也会正常工作，而这少量代码不需要测试。

## 总结

Rust 的测试功能提供了一种指定代码应如何工作的方式，以确保即使在你进行更改时，代码仍能按预期工作。单元测试分别测试库的不同部分，并且可以测试私有实现细节。集成测试检查库的许多部分是否正确协同工作，并且它们使用库的公开 API 以与外部代码使用它的相同方式来测试代码。尽管 Rust 的类型系统和所有权规则有助于防止某些类型的错误，但测试对于减少与代码预期行为相关的逻辑错误仍然很重要。

让我们结合本章和前面章节中学到的知识来完成一个项目！




# 12

# 一个 I/O 项目：构建一个命令行程序

![](img/bbd319a26287a2bfc6b979b7d4f184a4_264_0.png)

本章是对你迄今为止所学到的许多技能的一次回顾，同时也是对另外一些标准库特性的探索。我们将构建一个命令行工具，它与文件以及命令行输入/输出进行交互，从而练习一些你现在已经掌握的 Rust 概念。

Rust 的速度、安全性、单一二进制文件输出以及跨平台支持，使它成为创建命令行工具的理想语言，因此在我们的项目中，我们将制作我们自己版本的经典命令行工具 **grep**（全局搜索一个正则表达式并**打印**）。在最简单的用例中，**grep** 在指定文件中搜索指定的字符串。为此，**grep** 接受一个文件名和一个字符串作为其参数。然后它读取该文件，找出该文件中包含该字符串参数的行，并打印这些行。

在此过程中，我们将展示如何让我们的命令行工具使用许多命令行工具都会使用的终端特性。我们将读取一个环境变量的值，以允许用户配置我们工具的行为。我们还会打印到标准错误控制台流（`stderr`）而不是标准输出（`stdout`），这样，举例来说，用户可以把成功的输出重定向到文件中，同时仍然能在屏幕上看到错误消息。

Rust 社区的一位成员 Andrew Gallant 已经创建了一个功能完备、速度极快的 `grep` 版本，名为 `ripgrep`。相比之下，我们的 `grep` 版本会相当简单，但本章将为你提供一些背景知识，帮助你理解像 `ripgrep` 这样的真实世界项目。

我们的 `grep` 项目将结合你迄今为止学到的若干概念：

-   组织代码（使用你在第 7 章学到的关于模块的知识）
-   使用向量和字符串（集合，第 8 章）
-   处理错误（第 9 章）
-   在适当的地方使用 trait 和生命周期（第 10 章）
-   编写测试（第 11 章）

我们还会简要介绍闭包、迭代器和 trait 对象，第 13 章和第 17 章将详细涵盖这些内容。

### 接受命令行参数

让我们像往常一样用 `cargo new` 创建一个新项目。我们将项目命名为 `minigrep`，以区别于你系统上可能已经有的 `grep` 工具。

```console
$ cargo new minigrep
    Created binary (application) `minigrep` project
$ cd minigrep
```

第一个任务是让 `minigrep` 接受它的两个命令行参数：文件名和要搜索的字符串。也就是说，我们希望能够通过 `cargo run`、一个要搜索的字符串以及一个要在其中搜索的文件路径来运行我们的程序，如下所示：

```console
$ cargo run searchstring example-filename.txt
```

目前，`cargo new` 生成的程序无法处理我们给它的参数。https://crates.io/ 上的一些现有库可以帮助编写接受命令行参数的程序，但由于你正在学习这个概念，让我们自己来实现这个功能。

### 读取参数值

为了让 `minigrep` 能够读取我们传递给它的命令行参数的值，我们需要 Rust 标准库中提供的一个函数，即 `std::env::args`。这个函数返回一个迭代器，其中包含传递给 `minigrep` 的命令行参数。我们将在第 13 章完整介绍迭代器。现在，你只需要了解关于迭代器的两个细节：迭代器会产生一系列的值，而且我们可以在迭代器上调用 collect 方法，把它变成一个集合，例如一个向量，其中包含迭代器产生的所有元素。

使用清单 12-1 中的代码，让你的 minigrep 程序能够读取传递给它的任何命令行参数，然后把这些值收集到一个向量中。

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    println!("{:?}", args);
}
```

清单 12-1：将命令行参数收集到一个向量中并打印它们

首先，我们通过一个 `use` 语句把 `std::env` 模块引入作用域，这样我们就可以使用它的 `args` 函数。注意 `std::env::args` 函数嵌套在两层模块之中。正如我们在第 7 章中讨论的，在所需的函数嵌套在多个模块中的情况下，惯例是把父模块引入作用域，而不是引入该函数。这样做，我们可以轻松地使用 `std::env` 中的其他函数。这也不像添加 `use std::env::args` 然后只用 `args` 调用函数那样含糊不清，因为 `args` 很容易被误认为是当前模块中定义的函数。

> ### ARGS 函数与无效的 Unicode
>
> 注意，如果任何参数包含无效的 Unicode，`std::env::args` 会 panic。如果你的程序需要接受包含无效 Unicode 的参数，请改用 `std::env::args_os`。该函数返回一个产生 `OsString` 值而不是 `String` 值的迭代器。我们在这里选择使用 `std::env::args` 是为了简单，因为 `OsString` 值因平台而异，而且比 `String` 值更复杂、更难处理。

在 `main` 的第一行，我们调用 `env::args`，并立即使用 `collect` 把迭代器转换成一个包含迭代器产生的所有值的向量。我们可以使用 `collect` 函数创建许多种集合，因此我们显式标注 `args` 的类型，以指定我们想要一个字符串向量。虽然我们在 Rust 中极少需要标注类型，但 `collect` 是我们确实经常需要标注的函数之一，因为 Rust 无法推断出你想要的集合种类。

最后，我们使用调试格式化器 `:?` 打印这个向量。让我们先不带参数运行代码，然后再带两个参数运行：

```console
$ cargo run
   --snip--
```

```console
["target/debug/minigrep"]

$ cargo run needle haystack
--snip--
["target/debug/minigrep", "needle", "haystack"]
```

注意，向量中的第一个值是 "target/debug/minigrep"，也就是我们二进制文件的名字。这与 C 语言中参数列表的行为一致，让程序可以在执行时使用调用它的名称。在你想在消息中打印程序名，或者根据调用程序时所用的命令行别名来改变程序行为时，能够访问程序名往往很方便。但就本章的目的而言，我们会忽略它，只保存我们需要的两个参数。

### 将参数值保存到变量中

打印参数向量的值说明了程序能够访问作为命令行参数指定的值。现在我们需要把这两个参数的值保存到变量中，这样我们就可以在程序的其余部分使用这些值。我们在清单 12-2 中这样做。

```text
src/main.rs
```

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();

    let query = &args[1];
    let filename = &args[2];

    println!("Searching for {}", query);
    println!("In file {}", filename);
}
```

*清单 12-2：创建变量来保存 query 参数和 filename 参数*

正如我们在打印向量时看到的，程序名占据了向量中的第一个值 args[0]，所以我们从索引 1 开始。minigrep 接受的第一个参数是我们要搜索的字符串，因此我们把第一个参数的引用放入变量 query。第二个参数将是文件名，因此我们把第二个参数的引用放入变量 filename。

我们临时打印这些变量的值，以证明代码按我们的预期工作。让我们用参数 test 和 sample.txt 再次运行这个程序：

```console
$ cargo run test sample.txt
   Compiling minigrep v0.1.0 (file:///projects/minigrep)
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/minigrep test sample.txt`
Searching for test
In file sample.txt
```




太好了，程序可以运行了！我们需要的参数值正被保存到正确的变量中。稍后我们会添加一些错误处理，以处理某些潜在的错误情况，例如用户没有提供参数时；现在，我们将忽略这种情况，转而致力于添加文件读取功能。

## 读取文件

现在我们将添加读取 filename 命令行参数中指定文件的功能。首先，我们需要一个示例文件来测试它：为了确保 minigrep 正常工作，最好使用一个包含少量文本、跨多行且有一些重复单词的文件。清单 12-3 中有一首艾米莉·狄金森的诗，效果很好！在你的项目根级别创建一个名为 poem.txt 的文件，并输入诗 “我谁也不是！你是谁？”

poem.txt

```text
I’m nobody! Who are you?
Are you nobody, too?
Then there’s a pair of us — don’t tell!
They’d banish us, you know.

How dreary to be somebody!
How public, like a frog
To tell your name the livelong day
To an admiring bog!
```

*清单 12-3。艾米莉·狄金森的一首诗是一个很好的测试用例。*

文本就位后，编辑 *src/main.rs* 并添加读取文件的代码，如清单 12-4 所示。

src/main.rs

```rust
use std::env;
❶ use std::fs;

fn main() {
    // --snip--
    println!("In file {}", filename);

    ❶ let contents = fs::read_to_string(filename)
        .expect("Something went wrong reading the file");

    ❷ println!("With text:\n{}", contents);
}
```

*清单 12-4：读取第二个参数指定的文件内容*

首先，我们添加另一个 `use` 语句来引入标准库的相关部分：我们需要 `std::fs` 来处理文件 ❶。

在 `main` 中，我们添加了一条新语句：`fs::read_to_string` 接受文件名，打开该文件，并返回文件内容的 `Result<String>` ❷。

在那条语句之后，我们再次添加了一个临时的 println! 语句，在文件读取后打印 contents 的值，以便我们可以检查程序到目前为止是否正常工作 ❸。让我们以任意字符串作为第一个命令行参数（因为我们还没有实现搜索部分），并以 poem.txt 文件作为第二个参数来运行这段代码：

```text
$ cargo run the poem.txt
     Compiling minigrep v0.1.0 (file:///projects/minigrep)
     Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/minigrep the poem.txt`
     Searching for the
     In file poem.txt
     With text:
     I'm nobody! Who are you?
     Are you nobody, too?
     Then there's a pair of us - don't tell!
     They'd banish us, you know.

     How dreary to be somebody!
     How public, like a frog
     To tell your name the livelong day
     To an admiring bog!
```

太好了！代码读取了文件，然后打印了文件内容。但代码有一些缺陷。main 函数有多个职责：一般来说，如果每个函数只负责一个想法，函数会更清晰、更易于维护。另一个问题是我们没有尽可能好地处理错误。程序仍然很小，所以这些缺陷不是大问题，但随着程序增长，干净地修复它们将变得更加困难。在开发程序时尽早开始重构是一种好习惯，因为重构较少的代码要容易得多。我们接下来会这样做。

## 重构以提高模块化和错误处理

为了改进我们的程序，我们将修复四个与程序结构以及如何处理潜在错误有关的问题。

首先，我们的 main 函数现在执行两项任务：它解析参数并读取文件。对于这样一个小函数，这不是大问题。然而，如果我们继续在 main 内部扩展程序，main 函数处理的独立任务数量将增加。随着函数承担更多职责，它会变得更难以推理、更难以测试，并且更难以在不破坏其某一部分的情况下进行修改。最好将功能分开，使每个函数只负责一项任务。

这个问题与第二个问题相关：尽管 query 和 filename 是我们程序的配置变量，但像 contents 这样的变量用于执行程序的逻辑。main 越长，我们需要引入作用域的变量就越多；作用域中的变量越多，就越难跟踪每个变量的用途。最好将配置变量分组到一个结构中，以明确它们的用途。

第三个问题是我们使用了 expect 在读取文件失败时打印错误消息，但错误消息只打印 `something went wrong reading the file`。读取文件可能以多种方式失败：例如，文件可能缺失，或者我们可能没有权限打开它。现在，无论哪种情况，我们都会打印 `something went wrong reading the file` 错误消息，这不会给用户提供任何信息！

第四，我们反复使用 expect 来处理不同的错误，如果用户运行我们的程序时没有指定足够的参数，他们会从 Rust 得到一个 `index out of bounds` 错误，该错误没有清楚地解释问题。最好将所有错误处理代码放在一个地方，这样如果错误处理逻辑需要更改，未来的维护者只需查阅代码中的一个地方。将所有错误处理代码放在一个地方还将确保我们打印的消息对最终用户有意义。

让我们通过重构项目来解决这四个问题。

## 二进制项目的关注点分离

将多个任务的责任分配给 `main` 函数的组织问题在许多二进制项目中很常见。因此，Rust 社区制定了一个流程，作为当 `main` 开始变得庞大时拆分二进制程序各个关注点的指导。该流程包含以下步骤：

- 将你的程序拆分为 `main.rs` 和 `lib.rs`，并将程序的逻辑移到 `lib.rs` 中。
- 只要你的命令行解析逻辑很小，它就可以保留在 `main.rs` 中。
- 当命令行解析逻辑开始变得复杂时，将其从 `main.rs` 中提取出来并移到 `lib.rs` 中。

此过程之后，`main` 函数中保留的职责应限于以下内容：

- 使用参数值调用命令行解析逻辑
- 设置任何其他配置
- 调用 `lib.rs` 中的 `run` 函数
- 如果 `run` 返回错误，则处理该错误

这种模式关乎分离*关注点*：`main.rs` 处理程序的运行，而 `lib.rs` 处理当前任务的所有逻辑。因为你不能直接测试 `main` 函数，所以这种结构允许你通过将逻辑移到 `lib.rs` 中的函数来测试程序的所有逻辑。保留在 `main.rs` 中的唯一代码将足够小，以至于可以通过阅读来验证其正确性。让我们按照这个流程重新构建我们的程序。

## 提取参数解析器

我们将把解析参数的功能提取到一个函数中，main 将调用该函数，为将命令行解析逻辑移到 *src/lib.rs* 做准备。清单 12-5 展示了 main 的新开头，它调用一个新函数 parse_config，我们暂时将在 *src/main.rs* 中定义它。

```rust
// src/main.rs
fn main() {
    let args: Vec<String> = env::args().collect();

    let (query, filename) = parse_config(&args);

    // --snip--
}

fn parse_config(args: &[String]) -> (&str, &str) {
    let query = &args[1];
    let filename = &args[2];

    (query, filename)
}
```

*清单 12-5：从 main 中提取 parse_config 函数*

我们仍然将命令行参数收集到一个向量中，但不再在 main 函数内将索引 1 处的参数值赋给变量 query、将索引 2 处的参数值赋给变量 filename，而是将整个向量传递给 parse_config 函数。然后 parse_config 函数持有确定哪个参数放入哪个变量的逻辑，并将值传回 main。我们仍然在 main 中创建 query 和 filename 变量，但 main 不再负责确定命令行参数和变量如何对应。

这种重构对于我们的小程序来说可能看起来有些小题大做，但我们正在以小的、增量的步骤进行重构。做出此更改后，再次运行程序以验证参数解析仍然有效。经常检查你的进度是一个好习惯，有助于在问题发生时找出原因。

## 分组配置值

我们可以再采取一个小步骤来进一步改进 parse_config 函数。目前，我们返回一个元组，但随后又立即将该元组拆分成单独的部分。这表明也许我们还没有正确的抽象。

另一个表明还有改进空间的指标是 parse_config 中的 config 部分，它暗示我们返回的两个值是相关的，并且都是同一个配置值的一部分。目前，除了将这两个值分组到一个元组中之外，我们并没有在数据结构方面传达这一含义；我们可以将这两个值放入一个结构体中，并给每个

为结构体的字段起一个有意义的名称。这样做会让今后维护此代码的人更容易理解不同的值之间如何相互关联以及它们的用途是什么。

> **注意**
>
> *在更合适使用复杂类型时使用原始值，是一种被称为原始类型偏执（primitive obsession）的反模式。*

清单 12-6 展示了对 parse_config 函数的改进。

src/main.rs

```rust
    fn main() {
        let args: Vec<String> = env::args().collect();

    ❶ let config = parse_config(&args);

        println!("Searching for {}", config.query❷);
        println!("In file {}", config.filename❷);

        let contents = fs::read_to_string(config.filename❸)
            .expect("Something went wrong reading the file");

        // --snip--
    }

❷ struct Config {
        query: String,
        filename: String,
    }

❸ fn parse_config(args: &[String]) -> Config {
    ❶ let query = args[1].clone();
    ❷ let filename = args[2].clone();

        Config { query, filename }
    }
```

*清单 12-6：重构 parse_config 以返回 Config 结构体的实例*

我们添加了一个名为 Config 的结构体，它定义的字段名为 query 和 filename ❷。parse_config 的签名现在表明它返回一个 Config 值 ❸。在 parse_config 的函数体中，我们过去返回引用 args 中 String 值的字符串切片，现在我们将 Config 定义为包含拥有所有权的 String 值。main 中的 args 变量是参数值的所有者，它只是允许 parse_config 函数借用这些值，这意味着如果 Config 试图获取 args 中值的所有权，我们将违反 Rust 的借用规则。

我们可以通过多种不同方式管理 String 数据，但最简单（尽管有些低效）的方法是在这些值上调用 clone 方法 ❶❷。这将为 `Config` 实例制作一份完整的数据副本以供其拥有，这比存储对字符串数据的引用花费更多时间和内存。然而，克隆数据也使我们的代码非常直观，因为我们不必管理引用的生命周期；在这种情况下，放弃一点性能以换取简单性是一个值得的权衡。

## 使用 clone 的权衡

许多 Rust 程序员有一种倾向，即避免使用 `clone` 来解决所有权问题，因为它的运行时开销。在第 13 章中，你将学习如何在这类情况下使用更高效的方法。但现在，复制几个字符串以继续取得进展是可以的，因为你只会进行这些复制一次，而且你的 filename 和 query 字符串非常小。拥有一个能工作但有点低效的程序，比在第一次尝试时试图对代码进行超优化要好。随着你对 Rust 越来越有经验，从最有效的解决方案开始会更容易，但现在，调用 `clone` 是完全可接受的。

我们更新了 `main`，使其将 `parse_config` 返回的 `Config` 实例放入一个名为 `config` 的变量中 ❸，并且我们更新了之前使用单独的 `query` 和 `filename` 变量的代码，使其现在改为使用 `Config` 结构体上的字段 ❹❺❻。

现在我们的代码更清楚地传达了 `query` 和 `filename` 是相关的，并且它们的目的是配置程序的工作方式。任何使用这些值的代码都知道要在 `config` 实例中以其用途命名的字段里找到它们。

## 为 Config 创建构造函数

到目前为止，我们已经从 `main` 中提取了负责解析命令行参数的逻辑，并将其放入 `parse_config` 函数中。这样做帮助我们看到 `query` 和 `filename` 值是相关的，并且这种关系应该在代码中体现出来。然后我们添加了一个 `Config` 结构体，用于命名 `query` 和 `filename` 的相关用途，并能够从 `parse_config` 函数返回这些值的名称作为结构体字段名。

现在 `parse_config` 函数的目的是创建一个 `Config` 实例，我们可以将 `parse_config` 从一个普通函数更改为一个名为 `new` 且与 `Config` 结构体关联的函数。进行此更改将使代码更符合惯用写法。我们可以通过调用 `String::new` 来创建标准库中的类型（例如 `String`）的实例。类似地，通过将 `parse_config` 更改为与 `Config` 关联的 `new` 函数，我们将能够通过调用 `Config::new` 来创建 `Config` 的实例。清单 12-7 展示我们需要进行的更改。

```rust
fn main() {
    let args: Vec<String> = env::args().collect();

❶ let config = Config::new(&args);

    // --snip--
}

// --snip--
```

```rust
❷ impl Config {
    ❸ fn new(args: &[String]) -> Config {
        let query = args[1].clone();
        let filename = args[2].clone();

        Config { query, filename }
    }
}
```

*清单 12-7：将 parse_config 更改为 Config::new*

我们更新了 main 中调用 parse_config 的地方，改为调用 Config::new ❶。我们将 parse_config 的名称更改为 new ❷，并将其移到 impl 块内 ❸，这将 new 函数与 Config 关联起来。再次尝试编译此代码，以确保它能正常工作。

### 修复错误处理

现在我们将着手修复错误处理。回想一下，如果 args 向量包含少于三个项，尝试访问索引 1 或索引 2 处的值将导致程序 panic。尝试不带任何参数运行程序；它看起来像这样：

```console
$ cargo run
   Compiling minigrep v0.1.0 (file:///projects/minigrep)
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/minigrep`
thread 'main' panicked at 'index out of bounds: the len is 1 but the index is 1', src/main.rs:25:21
note: Run with `RUST_BACKTRACE=1` for a backtrace.
```

index out of bounds: the len is 1 but the index is 1 这一行是面向程序员的错误消息。它不会帮助我们的最终用户理解发生了什么以及他们应该改为做什么。现在让我们修复它。

### 改进错误消息

在清单 12-8 中，我们在 new 函数中添加了一个检查，在访问索引 1 和 2 之前验证切片是否足够长。如果切片不够长，程序会 panic 并显示比 index out of bounds 消息更好的错误消息。

```rust
// --snip--
fn new(args: &[String]) -> Config {
    if args.len() < 3 {
        panic!("not enough arguments");
    }
}
// --snip--
```

*清单 12-8：添加对参数数量的检查*

这段代码类似于我们在清单 9-10 中编写的 `Guess::new` 函数，在该函数中，当 value 参数超出有效值范围时我们调用了 `panic!`。这里我们不是检查值的范围，而是检查 `args` 的长度至少为 3，并且函数的其余部分可以在已满足此条件的前提下运行。如果 `args` 少于三个项，此条件将为 true，我们调用 `panic!` 宏来立即终止程序。

在 `new` 中添加了这几行额外代码后，让我们再次不带任何参数运行程序，看看现在的错误是什么样子：

```console
$ cargo run
   Compiling minigrep v0.1.0 (file:///projects/minigrep)
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/minigrep`
thread 'main' panicked at 'not enough arguments', src/main.rs:26:13
note: Run with `RUST_BACKTRACE=1` for a backtrace.
```

这个输出更好：我们现在有了一个合理的错误消息。然而，我们也拥有一些不想提供给用户的额外信息。也许使用我们在清单 9-10 中使用的技术在这里并不是最好的：如第 9 章所讨论的，调用 `panic!` 更适合编程问题而不是使用问题。相反，我们可以使用你在第 9 章中学到的另一种技术——返回一个 `Result`，它指示成功或错误。

## 从 new 返回 Result 而不是调用 panic!

我们可以改为返回一个 `Result` 值，该值在成功情况下将包含一个 `Config` 实例，在错误情况下将描述问题。当 `Config::new` 与 `main` 通信时，我们可以使用 `Result` 类型来发出存在问题的信号。然后我们可以更改 `main`，将 `Err` 变体转换为对用户更实用的错误，而不带调用 `panic!` 所导致的关于 `thread 'main'` 和 `RUST_BACKTRACE` 的周围文本。

清单 12-9 展示我们需要对 `Config::new` 的返回值以及函数体进行的更改，以便返回一个 `Result`。注意，在我们也更新 `main` 之前，这不会编译，我们将在下一个清单中这样做。

```rust
impl Config {
    fn new(args: &[String]) -> Result<Config, &'static str> {
        if args.len() < 3 {
            return Err("not enough arguments");
        }
    }
}
```




```rust
        let query = args[1].clone();
        let filename = args[2].clone();

        Ok(Config { query, filename })
    }
}
```

*Listing 12-9: 从 Config::new 返回 Result*

我们的新函数现在在成功情况下返回一个包含 Config 实例的 Result，在错误情况下返回一个 &'static str。回顾第 204 页的“静态生命周期”，&'static str 是字符串字面量的类型，目前这是我们的错误消息类型。

我们在 new 函数体中做了两处更改：当用户传入的参数不足时，不再调用 panic!，而是返回一个 Err 值，并将 Config 返回值包装在 Ok 中。这些更改使函数符合其新的类型签名。

从 Config::new 返回 Err 值允许 main 函数处理 new 函数返回的 Result 值，并在错误情况下更干净地退出进程。

## 调用 Config::new 并处理错误

为了处理错误情况并打印用户友好的消息，我们需要更新 main 以处理 Config::new 返回的 Result，如清单 12-10 所示。我们还将承担从 panic! 移交的责任，以非零错误码退出命令行工具，并手动实现。非零退出状态是一种约定，用于向调用我们程序的进程发出信号，表明程序以错误状态退出。

```rust
src/main.rs

❶ use std::process;

fn main() {
    let args: Vec<String> = env::args().collect();

❷ let config = Config::new(&args).unwrap_or_else(|err| {
    ❸ println!("Problem parsing arguments: {}", err);
    ❹ process::exit(1);
});

    // --snip--
}
```

*Listing 12-10: 创建新 Config 失败时以错误码退出*

在这个清单中，我们使用了之前未介绍过的方法：unwrap_or_else，它由标准库定义在 Result<T, E> 上 ❺。使用 unwrap_or_else 允许我们定义一些自定义的、非 panic! 的错误处理。如果 Result 是 Ok 值，该方法的行为类似于 unwrap：它返回 Ok 包装的内部值。然而，如果值是 Err 值，该方法会调用闭包中的代码，闭包是我们定义并作为参数传递给 unwrap_or_else 的匿名函数 ❻。我们将在第 13 章更详细地介绍闭包。目前，你只需要知道 unwrap_or_else 会将 Err 的内部值（在此例中是我们在清单 12-9 中添加的静态字符串 not enough arguments）传递给出现在竖线之间的参数 err ❶。闭包中的代码在运行时可以使用 err 值。

我们添加了一条新的 use 语句，将标准库中的 process 引入作用域 ❷。在错误情况下将运行的闭包中的代码只有两行：我们打印 err 值 ❸，然后调用 process::exit ❹。process::exit 函数会立即停止程序，并返回作为退出状态码传递的数字。这与我们在清单 12-8 中使用的基于 panic! 的处理类似，但我们不再获得所有额外输出。让我们试一下：

```text
$ cargo run
   Compiling minigrep v0.1.0 (file:///projects/minigrep)
    Finished dev [unoptimized + debuginfo] target(s) in 0.48 secs
     Running `target/debug/minigrep`
Problem parsing arguments: not enough arguments
```

太棒了！这个输出对我们的用户来说友好得多。

## 从 main 中提取逻辑

现在我们已经完成了配置解析的重构，让我们转向程序的逻辑。正如我们在第 239 页的“二进制项目的关注点分离”中所述，我们将提取一个名为 run 的函数，它将包含 main 函数中当前所有不涉及设置配置或处理错误的逻辑。完成后，main 将简洁且易于通过检查验证，并且我们将能够为所有其他逻辑编写测试。

清单 12-11 显示了提取的 run 函数。目前，我们只是做出了提取函数的小幅渐进式改进。我们仍在 src/main.rs 中定义该函数。

```rust
fn main() {
    // --snip--

    println!("Searching for {}", config.query);
    println!("In file {}", config.filename);

    run(config);
}

fn run(config: Config) {
    let contents = fs::read_to_string(config.filename)
        .expect("Something went wrong reading the file");

    println!("With text:\n{}", contents);
}

// --snip--
```

*Listing 12-11: 提取包含其余程序逻辑的 run 函数*

run 函数现在包含了 main 中从读取文件开始的所有剩余逻辑。run 函数将 Config 实例作为参数。

## 从 run 函数返回错误

在将剩余程序逻辑分离到 run 函数后，我们可以像在清单 12-9 中对 Config::new 所做的那样改进错误处理。run 函数不会通过调用 expect 允许程序 panic，而是在出错时返回一个 Result<T, E>。这将使我们能够进一步将 main 中处理错误的逻辑以用户友好的方式整合在一起。清单 12-12 显示了我们需要对 run 的签名和函数体所做的更改。

```rust
src/main.rs

use std::error::Error;

// --snip--

fn run(config: Config) -> Result<(), Box<dyn Error>> {
    let contents = fs::read_to_string(config.filename)?;

    println!("With text:\n{}", contents);

    Ok(())
}
```

*Listing 12-12: 将 run 函数更改为返回 Result*

这里我们做了三处重大更改。首先，我们将 run 函数的返回类型更改为 Result<(), Box<dyn Error>>（此前我们返回的是单元类型 ()，并且在 Ok 情况下仍将其作为返回值保留）。

对于错误类型，我们使用了 trait 对象 Box<dyn Error>（我们已通过顶部的 use 语句将 std::error::Error 引入作用域 (1)。我们将在第 17 章介绍 trait 对象。目前，只需知道 Box<dyn Error> 意味着函数将返回一个实现 Error trait 的类型，但我们不必指定返回值将是何种特定类型。这使我们在不同错误情况下能够返回可能为不同类型的错误值。dyn 关键字是“dynamic”的缩写。

其次，我们移除了对 expect 的调用，改用 ? 运算符 (2)，正如我们在第 9 章中讨论的那样。与在出错时 panic! 不同，? 运算符将从当前函数返回错误值，供调用者处理。

第三，run 函数现在在成功情况下返回一个 Ok 值 (3)。

我们在签名中声明了 run 函数的成功类型为 ()，这意味着我们需要将单元类型值包装在 Ok 值中。这种 Ok(()) 语法起初可能看起来有点奇怪，但以这种方式使用 () 是惯用法，用于表示我们仅为了副作用而调用 run；它不返回我们需要的值。

当你运行这段代码时，它会编译但会显示一个警告：

```text
warning: unused `std::result::Result` that must be used
 --> src/main.rs:17:5
  |
17 |     run(config);
   |     ^^^^^^^^^^^^^
   |
   = note: `#[warn(unused_must_use)]` on by default
   = note: this `Result` may be an `Err` variant, which should be handled
```

Rust 告诉我们，我们的代码忽略了 Result 值，而该 Result 值可能表示发生了错误。但我们并没有检查是否存在错误，编译器提醒我们可能本意是在此处编写一些错误处理代码！让我们现在解决这个问题。

## 在 main 中处理 run 返回的错误

我们将使用与在清单 12-10 中对 `Config::new` 使用的类似技术来检查错误并处理它们，但略有不同：

```rust
[[!code:block]]
#[filename=src/main.rs]
fn main() {
    // --snip--
    println!("Searching for {}", config.query);
    println!("In file {}", config.filename);
    if let Err(e) = run(config) {
        println!("Application error: {}", e);
        process::exit(1);
    }
}
```

我们使用 `if let` 而不是 `unwrap_or_else` 来检查 `run` 是否返回 `Err` 值，并在出现时调用 `process::exit(1)`。`run` 函数不返回我们想要以与 `Config::new` 返回 `Config` 实例相同的方式 `unwrap` 的值。因为 `run` 在成功情况下返回 `()`，我们只关心检测错误，因此不需要 `unwrap_or_else` 来返回解包后的值，因为那只会是 `()`。

在这两种情况下，`if let` 和 `unwrap_or_else` 的函数体是相同的：我们打印错误并退出。

## 将代码拆分为库 Crate

我们的 `minigrep` 项目目前看起来不错！现在我们将拆分 `src/main.rs` 文件，并将一些代码放入 `src/lib.rs` 文件中，以便我们可以对其进行测试，并拥有一个职责更少的 `src/main.rs` 文件。





让我们把 `src/main.rs` 中所有不属于 **main** 函数的代码移动到 `src/lib.rs`：

-   `run` 函数定义
-   `Config` 结构体定义
-   `Config::new` 函数定义

`src/lib.rs` 的内容应该具有清单 12-13 中所示的签名（为了简洁，我们省略了函数体）。注意，在我们修改清单 12-14 中的 `src/main.rs` 之前，这段代码无法编译。

```rust
// src/lib.rs
use std::error::Error;
use std::fs;

pub struct Config {
    pub query: String,
    pub filename: String,
}

impl Config {
    pub fn new(args: &[String]) -> Result<Config, &'static str> {
        // Snip--
    }
}

pub fn run(config: Config) -> Result<(), Box<dyn Error>> {
    // Snip--
}
```

*清单 12-13：将 `Config` 和 `run` 移动到 `src/lib.rs`*

我们大量使用了 **pub** 关键字：用在 **Config** 上、它的字段和它的 **new** 方法上，以及 **run** 函数上。现在我们拥有了一个带有公共 API 的库 crate，我们可以对它进行测试！

现在我们需要把移动到 `src/lib.rs` 的代码引入 `src/main.rs` 中二进制 crate 的作用域，如清单 12-14 所示。

```rust
// src/main.rs
use std::env;
use std::process;

use minigrep::Config;

fn main() {
    // Snip--
    if let Err(e) = minigrep::run(config) {
        // Snip--
    }
}
```

*清单 12-14：在 `src/main.rs` 中使用 `minigrep` crate*

我们添加了一行 `use minigrep::Config`，把库 crate 中的 `Config` 类型引入二进制 crate 的作用域，并且我们在 `run` 函数前加上了我们的 crate 名称作为前缀。现在所有功能都应该连接好了，并且应该能正常工作。用 `cargo run` 运行程序，确保一切都能正确工作。

呼！工作量不小，但我们已经为未来的成功做好了准备。现在处理错误容易多了，而且我们让代码更加模块化了。从现在起，几乎所有的工作都将在 *src/lib.rs* 中完成。

让我们利用这份新获得的模块化，做一些用旧代码很难做到、而用新代码很容易的事情：我们要写一些测试！

## 使用测试驱动开发来开发库的功能

既然我们已经把逻辑提取到了 *src/lib.rs* 中，而把参数收集和错误处理留在了 *src/main.rs* 中，那么为代码的核心功能编写测试就容易多了。我们可以直接用各种参数调用函数并检查返回值，而不必从命令行调用我们的二进制文件。请随意自行尝试为 `Config::new` 和 `run` 函数中的功能编写一些测试。

在本节中，我们将使用测试驱动开发（TDD）流程为 `minigrep` 程序添加搜索逻辑。这种软件开发技术遵循以下步骤：

1.  编写一个会失败的测试并运行它，确保它因你预期的原因而失败。
2.  编写或修改刚好足够的代码，让新测试通过。
3.  重构你刚添加或修改的代码，并确保测试继续通过。
4.  从第 1 步重复！

这个过程只是编写软件的众多方式之一，但 TDD 也能帮助驱动代码设计。在编写让测试通过的代码之前先写测试，有助于在整个过程中保持较高的测试覆盖率。

我们将以测试驱动的方式实现真正在文件内容中搜索查询字符串并生成匹配查询的行列表的功能。我们将把这个功能添加到一个名为 `search` 的函数中。

### 编写一个失败的测试

既然我们不再需要它们了，那就把 *src/lib.rs* 和 *src/main.rs* 中我们用来检查程序行为的 `println!` 语句删掉。然后，在 *src/lib.rs* 中，我们将添加一个带有测试函数的 `tests` 模块，就像我们在第 11 章所做的那样。测试函数指定了我们希望 search 函数具有的行为：它将接收一个查询以及要在其中搜索该查询的文本，并且只返回文本中包含该查询的行。清单 12-15 展示了这个测试，它目前还无法编译。

```rust
// src/lib.rs
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn one_result() {
        let query = "duct";
        let contents = "";

        let got = search(query, contents);

        assert_eq!(
            vec!["safe, fast, productive."],
            got
        );
    }
}
```

*清单 12-15：为我们希望拥有的 search 函数创建一个失败的测试*

这个测试搜索字符串 "duct"。我们搜索的文本有三行，其中只有一行包含 "duct"。我们断言 search 函数返回的值只包含我们预期的那一行。

我们无法运行这个测试并观察它失败，因为这个测试甚至无法编译：search 函数还不存在！所以现在我们将添加刚好足够的代码让测试能够编译并运行，即添加一个总是返回空向量的 search 函数定义，如清单 12-16 所示。然后测试应该能够编译并失败，因为空向量与包含 "safe, fast, productive." 这一行的向量不匹配。

```rust
// src/lib.rs
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    vec![]
}
```

*清单 12-16：只定义足够多的 search 函数，使我们的测试能够编译*

注意，我们需要在 search 的签名中定义一个显式的生命周期 `'a`，并将其用于 contents 参数和返回值。回想第 10 章，生命周期参数指定了哪个参数的生命周期与返回值的生命周期相关联。在这种情况下，我们指明返回的向量应该包含引用参数 contents 切片的字符串切片（而不是参数 query 的切片）。

换句话说，我们告诉 Rust，search 函数返回的数据的生命周期将与通过 contents 参数传入 search 函数的数据一样长。这一点很重要！切片所引用的数据必须有效，引用才有效；如果编译器假设我们是在对 query 而不是 contents 做字符串切片，它就会进行错误的安全检查。

如果我们忘记生命周期标注并尝试编译这个函数，我们会得到这个错误：

```
error[E0106]: missing lifetime specifier
 --> src/lib.rs:5:51
  |
5 | pub fn search(query: &str, contents: &str) -> Vec<&str> {
  |                                                   ^ expected lifetime
  |                                                   parameter
  |
  = help: this function's return type contains a borrowed value, but the
  signature does not say whether it is borrowed from `query` or `contents`
```

Rust 不可能知道我们需要两个参数中的哪一个，所以我们需要告诉它。因为 contents 是包含我们所有文本的参数，而我们想返回该文本中的匹配部分，所以我们知道 contents 就是应该使用生命周期语法与返回值关联起来的那个参数。

其他编程语言不要求你在签名中把参数与返回值关联起来。虽然这看起来可能有点奇怪，但随着时间的推移它会变得更容易。你可能想把这个例子与第 192 页的“使用生命周期验证引用”进行比较。

现在让我们运行测试：

```
$ cargo test
   Compiling minigrep v0.1.0 (file:///projects/minigrep)
    Finished dev [unoptimized + debuginfo] target(s) in 0.43 secs
     Running target/debug/deps/minigrep-abcabcabc

running 1 test
test tests::one_result ... FAILED

failures:

---- tests::one_result stdout ----
        thread 'tests::one_result' panicked at 'assertion failed: `(left == right)`
  left: `["safe, fast, productive."]`,
 right: `[]`', src/lib.rs:48:8
note: Run with `RUST_BACKTRACE=1` for a backtrace.

failures:
    tests::one_result

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out

error: test failed, to rerun pass '--lib'
```

太好了，测试失败了，正如我们所预期的那样。让我们让测试通过吧！





## 编写代码以通过测试

目前，我们的测试失败了，因为我们总是返回一个空向量。为了修复这个问题并实现搜索，我们的程序需要遵循以下步骤：

- 1. 遍历内容的每一行。
- 2. 检查该行是否包含我们的查询字符串。
- 3. 如果包含，就把它添加到我们要返回的值列表中。
- 4. 如果不包含，就什么也不做。
- 5. 返回匹配的结果列表。

让我们逐步完成每个步骤，从遍历各行开始。

### 使用 lines 方法遍历各行

Rust 有一个很有用的方法可以逐行处理字符串，它恰如其分地命名为 `lines`，其用法如示例 12-17 所示。注意，这段代码目前还无法编译。

```rust
// src/lib.rs
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<'a str> {
    for line in contents.lines() {
        // do something with line
    }
}
```

*示例 12-17：遍历 `contents` 中的每一行*

`lines` 方法返回一个迭代器。我们将在第 13 章深入探讨迭代器，但请回想一下，你在第 57 页的示例 3-5 中已经见过这种使用迭代器的方式，当时我们用一个 `for` 循环配合迭代器，对集合中的每个元素运行一些代码。

### 在每一行中搜索查询字符串

接下来，我们要检查当前行是否包含我们的查询字符串。幸运的是，字符串有一个名为 `contains` 的实用方法可以替我们完成这件事！在 `search` 函数中添加对 `contains` 方法的调用，如示例 12-18 所示。注意，这段代码仍然无法编译。

```rust
// src/lib.rs
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<'a str> {
    for line in contents.lines() {
        if line.contains(query) {
            // do something with line
        }
    }
}
```

*示例 12-18：添加用于查看该行是否包含 `query` 中字符串的功能*

### 存储匹配的行

我们还需要一种方法来存储包含查询字符串的行。为此，我们可以在 for 循环之前创建一个可变向量，并调用 push 方法把一行存入向量中。在 for 循环之后，我们返回这个向量，如示例 12-19 所示。

*src/lib.rs*

```rust
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    let mut results = Vec::new();

    for line in contents.lines() {
        if line.contains(query) {
            results.push(line);
        }
    }

    results
}
```

*示例 12-19：存储匹配的行，以便我们可以返回它们*

现在 search 函数应该只返回包含 query 的行，我们的测试应该能通过。让我们运行测试：

```text
$ cargo test
--snip--
running 1 test
test tests::one_result ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

我们的测试通过了，所以我们知道它是有效的！

此时，我们可以考虑在保持测试通过（以维持相同的功能）的前提下重构 search 函数实现的机会。search 函数中的代码还算不错，但它没有充分利用迭代器的一些有用特性。我们将在第 13 章回到这个例子，那时我们会详细探讨迭代器，并看看如何改进它。

### 在 run 函数中使用 search 函数

现在 search 函数已经可以工作并经过测试了，我们需要在 run 函数中调用 search。我们需要把 config.query 的值以及 run 从文件中读取的 contents 传给 search 函数。然后 run 会打印 search 返回的每一行：

*src/lib.rs*

```rust
pub fn run(config: Config) -> Result<(), Box<dyn Error>> {
    let contents = fs::read_to_string(config.filename)?;

    for line in search(&config.query, &contents) {
        println!("{}", line);
    }
}
```

我们仍然使用 for 循环来取得 search 返回的每一行并打印它。现在整个程序应该可以工作了！让我们试一下，先用一个应该只从艾米莉·狄金森的诗中返回一行的单词“frog”：

```text
$ cargo run frog_poem.txt
Compiling minigrep v0.1.0 (file:///projects/minigrep)
Finished dev [unoptimized + debuginfo] target(s) in 0.38 secs
Running `target/debug/minigrep frog_poem.txt`
How public, like a frog
```

太棒了！现在让我们试一个会匹配多行的单词，比如“body”：

```text
$ cargo run body_poem.txt
Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
Running `target/debug/minigrep body_poem.txt`
I’m nobody! Who are you?
Are you nobody, too?
How dreary to be somebody!
```

最后，让我们确认一下，当搜索一个诗中根本不存在的单词（比如“monomorphization”）时，我们不会得到任何行：

```text
$ cargo run monomorphization_poem.txt
Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
Running `target/debug/minigrep monomorphization_poem.txt`
```

太棒了！我们构建了自己版本的经典工具迷你版，并且学到了很多关于如何组织应用程序的知识。我们还了解了一些关于文件输入输出、生命周期、测试以及命令行解析的内容。

为了给这个项目收尾，我们将简要演示如何处理环境变量以及如何打印到标准错误，这两点在编写命令行程序时都很有用。

## 使用环境变量

我们将通过添加一个额外的功能来改进 minigrep：一个可由用户通过环境变量开启的大小写不敏感搜索选项。我们本可以把这个功能做成命令行选项，要求用户每次想启用时都输入它，但这次我们选择使用环境变量。这样做可以让用户只需设置一次环境变量，就能让该终端会话中的所有搜索都变为大小写不敏感。

### 为大小写不敏感的 search 函数编写一个失败的测试

我们想添加一个新的 search_case_insensitive 函数，当环境变量开启时就会调用它。我们将继续遵循 TDD 流程，所以第一步仍然是编写一个失败的测试。我们会为新的 search_case_insensitive 函数添加一个新测试，并把旧测试从 one_result 重命名为 case_sensitive，以明确两个测试之间的区别，如示例 12-20 所示。

*src/lib.rs*

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn case_sensitive() {
        let query = "duct";
        let contents = "\
Rust:
safe, fast, productive.
Pick three.
Duct tape.";

        assert_eq!(
            vec!["safe, fast, productive."],
            search(query, contents)
        );
    }

    #[test]
    fn case_insensitive() {
        let query = "rUsT";
        let contents = "\
Rust:
safe, fast, productive.
Pick three.
Trust me.";

        assert_eq!(
            vec!["Rust:", "Trust me."],
            search_case_insensitive(query, contents)
        );
    }
}
```

示例 12-20：为我们即将添加的大小写不敏感函数添加一个新的失败测试

注意，我们也修改了旧测试的内容。我们添加了一行文本为 "Duct tape" 的新内容，其中使用大写的 D，在大小写敏感搜索时它不应该匹配查询 "duct"。以这种方式修改旧测试有助于确保我们不会意外破坏已经实现的大小写敏感搜索功能。这个测试现在应该能通过，并且在我们开发大小写不敏感搜索的过程中也应该继续通过。

针对 case_insensitive 搜索的新测试使用 "rUsT" 作为查询。在我们即将添加的 search_case_insensitive 函数中，查询 "rUsT" 应该匹配包含 "Rust:"（大写 R）的行，也应该匹配 "Trust me." 这一行，尽管这两行的大小写都与查询不同。这就是我们失败的测试，它将会编译失败，因为我们还没有定义 search_case_insensitive 函数。你可以随意添加一个总是返回空向量的骨架实现，就像我们在示例 12-16 中为 search 函数所做的那样，以便看到测试编译并失败。

### 实现 search_case_insensitive 函数

示例 12-21 中所示的 search_case_insensitive 函数几乎与 search 函数相同。唯一的区别是，我们会把查询和每一行都转换为小写，这样无论输入参数的大小写如何，在我们检查该行是否包含查询时它们的大小写都相同。

*src/lib.rs*

```rust
pub fn search_case_insensitive<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    let query = query.to_lowercase();
    let mut results = Vec::new();

    for line in contents.lines() {
        if line.to_lowercase().contains(&query) {
            results.push(line);
        }
    }

    results
}
```

*示例 12-21：定义 search_case_insensitive 函数，在比较之前将查询和行转换为小写*

首先，我们把查询字符串转换为小写，并存入一个同名的被遮蔽变量中。对查询调用 to_lowercase 是必要的，这样无论用户的查询是 "rust"、"RUST"、"Rust" 还是 "rust"，我们都会把查询当作 "rust" 来处理，从而对大小写不敏感。

注意，query 现在是一个 String 而不是字符串切片，因为调用 to_lowercase 会创建新数据，而不是引用已有数据。以查询为 "rust" 为例：那个字符串切片中并不包含小写的 u 或 t 供我们使用，所以我们必须分配一个新的包含 "rust" 的 String。

现在当我们把 query 作为参数传给 contains 方法时，需要加上一个 &，因为 contains 的签名被定义为接收一个字符串切片。

接下来，我们在检查每行是否包含 query 之前，先对每行调用 to_lowercase，把所有字符都转为小写。现在我们已经把 line 和 query 都转换为小写，无论查询的大小写如何，我们都能找到匹配。

让我们看看这个实现能否通过测试：

```text
running 2 tests
test tests::case_insensitive ... ok
test tests::case_sensitive ... ok
test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```




太好了！它们通过了。现在，让我们从 run 函数中调用新的 search_case_insensitive 函数。首先，我们将在 Config 结构体中添加一个配置选项，用于在区分大小写和不区分大小写的搜索之间切换。添加此字段会导致编译器错误，因为我们还没有在任何地方初始化此字段：

src/lib.rs

```rust
pub struct Config {
    pub query: String,
    pub filename: String,
    pub case_sensitive: bool,
}
```

注意，我们添加了保存布尔值的 case_sensitive 字段。接下来，我们需要 run 函数检查 case_sensitive 字段的值，并使用该值来决定调用 search 函数还是 search_case_insensitive 函数，如清单 12-22 所示。注意，这仍然无法编译。

src/lib.rs

```rust
pub fn run(config: Config) -> Result<(), Box<dyn Error>> {
    let contents = fs::read_to_string(config.filename)?;

    let results = if config.case_sensitive {
        search(&config.query, &contents)
    } else {
        search_case_insensitive(&config.query, &contents)
    };

    for line in results {
        println!("{}", line);
    }

    Ok(())
}
```

*清单 12-22：根据 config.case_sensitive 中的值调用 search 或 search_case_insensitive*

最后，我们需要检查环境变量。处理环境变量的函数位于标准库的 env 模块中，因此我们希望在 src/lib.rs 顶部使用 use std::env; 将该模块引入作用域。然后，我们将使用 env 模块中的 var 函数检查名为 CASE_INSENSITIVE 的环境变量，如清单 12-23 所示。

src/lib.rs

```rust
use std::env;

// --snip--

impl Config {
    pub fn new(args: &[String]) -> Result<Config, &'static str> {
        if args.len() < 3 {
            return Err("not enough arguments");
        }

        let query = args[1].clone();

        let filename = args[2].clone();

        let case_sensitive = env::var("CASE_INSENSITIVE").is_err();

        Ok(Config { query, filename, case_sensitive })
    }
}
```

*清单 12-23：检查名为 CASE_INSENSITIVE 的环境变量*

在这里，我们创建了一个新变量 case_sensitive。要设置它的值，我们调用 env::var 函数并传入 CASE_INSENSITIVE 环境变量的名称。如果环境变量已设置，env::var 函数将返回一个 Result，即成功的 Ok 变体，其中包含环境变量的值。如果环境变量未设置，它将返回 Err 变体。

我们使用 Result 上的 is_err 方法来检查它是否为错误，因此未设置，这意味着它应该执行区分大小写的搜索。如果 CASE_INSENSITIVE 环境变量被设置为任何值，is_err 将返回 false，程序将执行不区分大小写的搜索。我们不关心环境变量的值，只关心它是否已设置，因此我们检查 is_err，而不是使用 unwrap、expect 或我们在 Result 上见过的任何其他方法。

我们将 case_sensitive 变量中的值传递给 Config 实例，这样我们的 run 函数就可以读取该值并决定调用 search 还是 search_case_insensitive，正如我们在清单 12-22 中实现的。

让我们试一试！首先，我们将在未设置环境变量的情况下运行程序，查询为 to，这应该匹配任何包含全小写单词“to”的行：

```text
$ cargo run to poem.txt
    Compiling minigrep v0.1.0 (file:///projects/minigrep)
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/minigrep to poem.txt`
Are you nobody, too?
How dreary to be somebody!
```

看起来这仍然有效！现在，让我们将 CASE_INSENSITIVE 设置为 1，但使用相同的查询 to 来运行程序。

如果你使用 PowerShell，你需要用两个命令而不是一个命令来设置环境变量并运行程序：

```text
$ $env:CASE_INSENSITIVE=1
$ cargo run to poem.txt
```

我们应该得到包含“to”的行，这些行可能包含大写字母：

```text
$ CASE_INSENSITIVE=1 cargo run to poem.txt
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/minigrep to poem.txt`
Are you nobody, too?
How dreary to be somebody!
To tell your name the livelong day
To an admiring bog!
```

太好了，我们还得到了包含“To”的行！我们的 minigrep 程序现在可以通过环境变量控制执行不区分大小写的搜索。现在你知道如何使用命令行参数或环境变量来管理选项了。

有些程序允许对同一配置使用参数*和*环境变量。在这些情况下，程序会决定其中一个优先。作为另一个练习，尝试通过命令行参数或环境变量来控制不区分大小写。如果程序运行时一个设置为区分大小写，另一个设置为不区分大小写，请决定命令行参数还是环境变量应该优先。

std::env 模块包含许多更多用于处理环境变量的有用功能：查看其文档以了解可用内容。

## 将错误消息写入标准错误而不是标准输出

目前，我们使用 `println!` 函数将所有输出写入终端。大多数终端提供两种输出：用于一般信息的*标准输出*（stdout）和用于错误消息的*标准错误*（stderr）。这种区别使用户可以选择将程序的成功输出定向到文件，但仍然将错误消息打印到屏幕上。

`println!` 函数只能打印到标准输出，因此我们必须使用其他方法来打印到标准错误。

### 检查错误写入的位置

首先，让我们观察 `minigrep` 打印的内容目前是如何写入标准输出的，包括我们想要改为写入标准错误的任何错误消息。我们将通过将标准输出流重定向到文件，同时故意引发错误来做到这一点。我们不会重定向标准错误流，因此发送到标准错误的任何内容将继续显示在屏幕上。

命令行程序应该将错误消息发送到标准错误流，这样即使我们将标准输出流重定向到文件，我们仍然可以在屏幕上看到错误消息。我们的程序目前行为不良；我们即将看到它将错误消息输出保存到文件中！

演示此行为的方法是使用 `>` 和文件名 *output.txt* 运行程序，我们想要将标准输出流重定向到该文件。我们不会传递任何参数，这应该会导致错误：

```text
$ cargo run > output.txt
```

`>` 语法告诉 shell 将标准输出的内容写入 *output.txt* 而不是屏幕。我们没有看到预期的错误消息打印到屏幕上，这意味着它一定最终进入了文件。这是 *output.txt* 包含的内容：

```text
Problem parsing arguments: not enough arguments
```

是的，我们的错误消息正在被打印到标准输出。对于这样的错误消息，打印到标准错误更有用，这样只有成功运行的数据才会最终进入文件。我们将改变这一点。

## 将错误打印到标准错误

我们将使用清单 12-24 中的代码来更改错误消息的打印方式。由于我们在本章前面进行的重构，所有打印错误消息的代码都位于一个函数 `main` 中。标准库提供了 `eprintln!` 宏，它打印到标准错误流，因此让我们将两处调用 `println!` 打印错误的地方改为使用 `eprintln!`。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_292_0.png)

```rust
fn main() {
    let args: Vec<String> = env::args().collect();

    let config = Config::new(&args)
        .unwrap_or_else(|err| {
            eprintln!("Problem parsing arguments: {}", err);
            process::exit(1);
        });

    if let Err(e) = minigrep::run(config) {
        eprintln!("Application error: {}", e);

        process::exit(1);
    }
}
```

*清单 12-24：使用 `eprintln!` 将错误消息写入标准错误而不是标准输出*

将 `println!` 改为 `eprintln!` 后，让我们以相同的方式再次运行程序，不传递任何参数，并使用 `>` 重定向标准输出：

```text
$ cargo run > output.txt
Problem parsing arguments: not enough arguments
```

现在我们在屏幕上看到了错误，并且 *output.txt* 不包含任何内容，这是我们对命令行程序所期望的行为。




让我们再次运行程序，这次传入不会导致错误的参数，但仍然将标准输出重定向到文件中，如下所示：

```
$ cargo run to poem.txt > output.txt
```

我们不会在终端中看到任何输出，而 *output.txt* 将包含我们的结果：

| output.txt | |
| --- | --- |
| | 你也是个无名小卒吗？<br>做个大人物多么乏味！ |

这表明我们现在恰当地将标准输出用于成功输出，将标准错误用于错误输出。

## 总结

本章回顾了你到目前为止学到的一些主要概念，并介绍了如何在 Rust 中执行常见的 I/O 操作。通过使用命令行参数、文件、环境变量以及用于打印错误的 eprintln! 宏，你现在已经准备好编写命令行应用程序了。借助前面章节中的概念，你的代码将组织良好，能把数据有效地存储在合适的数据结构中，能妥善处理错误，并且经过良好的测试。

接下来，我们将探索一些受函数式语言影响的 Rust 特性：闭包与迭代器。

# 13

# 函数式语言特性：迭代器与闭包

![](img/bbd319a26287a2bfc6b979b7d4f184a4_294_0.png)

Rust 的设计从许多现有语言和技术中汲取了灵感，其中一个重要影响是*函数式编程*。以函数式风格进行编程通常包括把函数当作值来使用：将它们作为参数传递、从其他函数中返回它们、将它们赋值给变量以供稍后执行，等等。

在本章中，我们不会争论函数式编程是什么或不是什么，而是讨论 Rust 中一些与许多通常被称为函数式的语言中的特性相似的特性。

更具体地说，我们将涵盖：

-   *闭包*，一种可以存储在变量中的类函数构造
-   *迭代器*，一种处理一系列元素的方式
-   如何使用这两个特性来改进第 12 章中的 I/O 项目
-   这两个特性的性能（剧透警告：它们比你想象的更快！）

我们在其他章节中介绍过的其他 Rust 特性，例如模式匹配和枚举，也受到了函数式风格的影响。掌握闭包和迭代器是编写地道、快速的 Rust 代码的重要部分，因此我们将用整个一章来讨论它们。

## 闭包：可以捕获其环境的匿名函数

Rust 的闭包是匿名函数，你可以将其保存在变量中或作为参数传递给其他函数。你可以在一个地方创建闭包，然后在不同的上下文中调用该闭包对其进行求值。与函数不同，闭包可以捕获定义它们的作用域中的值。我们将演示这些闭包特性如何实现代码复用和行为定制。

### 使用闭包创建行为的抽象

让我们来看一个示例场景，其中存储一个稍后执行的闭包会很有用。在此过程中，我们将讨论闭包的语法、类型推断和 trait。

考虑这样一个假想情形：我们在一家初创公司工作，正在开发一个生成自定义健身计划的应用。后端用 Rust 编写，生成健身计划的算法会考虑许多因素，例如应用用户的年龄、身体质量指数、运动偏好、近期锻炼情况以及他们指定的强度数字。在这个示例中，实际使用的算法并不重要；重要的是这个计算需要几秒钟。我们只想在需要时调用这个算法，并且只调用一次，这样就不会让用户等待不必要的时间。

我们将使用清单 13-1 中所示的 simulated_expensive_calculation 函数来模拟调用这个假想算法，该函数将打印 calculating slowly...，等待 2 秒，然后返回我们传入的任何数字。

```
src/main.rs
use std::thread;
use std::time::Duration;

fn simulated_expensive_calculation(intensity: u32) -> u32 {
    println!("calculating slowly...");
    thread::sleep(Duration::from_secs(2));
    intensity
}
```

清单 13-1：一个用于替代某个大约需要 2 秒运行时间的假想计算的函数

接下来是 main 函数，它包含本示例中健身应用的重要部分。这个函数代表当用户请求健身计划时应用将调用的代码。由于与应用前端的交互与使用闭包无关，我们将硬编码代表程序输入的值，并打印输出。

所需的输入如下：

-   用户提供的强度数字，在请求健身时指定，用于表明他们想要低强度健身还是高强度健身
-   一个随机数，将为健身计划产生一些变化

输出将是推荐的健身计划。清单 13-2 展示了我们将要使用的 main 函数。

```rust
// src/main.rs
fn main() {
    let simulated_user_specified_value = 10;
    let simulated_random_number = 7;

    generate_workout(
        simulated_user_specified_value,
        simulated_random_number
    );
}
```

清单 13-2：一个带有硬编码值的 main 函数，用于模拟用户输入和随机数生成

为了简单起见，我们将变量 simulated_user_specified_value 硬编码为 10，将变量 simulated_random_number 硬编码为 7；在实际程序中，我们会从应用前端获取强度数字，并使用 rand crate 生成随机数，就像我们在第 2 章的猜谜游戏示例中所做的那样。main 函数使用模拟的输入值调用 generate_workout 函数。

现在我们已经有了上下文，让我们来看算法。清单 13-3 中的 generate_workout 函数包含本示例中我们最关心的应用业务逻辑。本示例中其余的代码更改都将针对这个函数进行。

```rust
// src/main.rs
fn generate_workout(intensity: u32, random_number: u32) {
    if intensity < 25 {
        println!(
            "Today, do {} pushups!",
            simulated_expensive_calculation(intensity)
        );
        println!(
            "Next, do {} situps!",
            simulated_expensive_calculation(intensity)
        );
    } else {
        if random_number == 3 {
            println!("Take a break today! Remember to stay hydrated!");
        } else {
            println!(
                "Today, run for {} minutes!",
                simulated_expensive_calculation(intensity)
            );
        }
    }
}
```

*清单 13-3：根据输入和对 `simulated_expensive_calculation` 函数的调用打印健身计划的业务逻辑*

清单 13-3 中的代码多次调用了这个缓慢的计算函数。第一个 if 块 ❶ 调用了两次 `simulated_expensive_calculation`，外层 else 内部的 if ❷ 根本没有调用它，而第二个 else 分支 ❸ 中的代码调用了一次。

`generate_workout` 函数期望的行为是首先检查用户想要低强度健身（由小于 25 的数字表示）还是高强度健身（25 或更大的数字）。

低强度健身计划将基于我们正在模拟的复杂算法推荐一定数量的俯卧撑和仰卧起坐。

如果用户想要高强度健身，还有一些额外的逻辑：如果应用生成的随机数的值恰好是 3，应用将建议休息和补充水分。如果不是，用户将获得基于复杂算法的若干分钟跑步。

这段代码现在按业务方期望的方式工作，但假设数据科学团队决定我们将来需要对调用 `simulated_expensive_calculation` 函数的方式做一些更改。为了在那些更改发生时简化更新，我们希望重构这段代码，使其只调用一次 `simulated_expensive_calculation` 函数。我们还希望去掉当前不必要地调用该函数两次的地方，同时在这个过程中不增加对该函数的任何其他调用。也就是说，如果不需要结果，我们就不想调用它，而且我们仍然只想调用它一次。

### 使用函数进行重构

我们可以通过多种方式重构这个健身程序。首先，我们将尝试把对 `simulated_expensive_calculation` 函数的重复调用提取到一个变量中，如清单 13-4 所示。

```rust
src/main.rs

fn generate_workout(intensity: u32, random_number: u32) {
    let expensive_result = simulated_expensive_calculation(intensity);

    if intensity < 25 {
        println!(
            "Today, do {} pushups!",
            expensive_result
        );
        println!(
            "Next, do {} situps!",
            expensive_result
        );
    } else {
```




```rust
        );
    } else {
        if random_number == 3 {
            println!("Take a break today! Remember to stay hydrated!");
        } else {
            println!(
                "Today, run for {} minutes!",
                expensive_result
            );
        }
    }
}
```

*清单 13-4：将 simulated_expensive_calculation 的调用提取到一处，并将结果存储在 expensive_result 变量中*

这一更改统一了所有对 simulated_expensive_calculation 的调用，并解决了第一个 if 块不必要地两次调用该函数的问题。不幸的是，我们现在在所有情况下都会调用这个函数并等待结果，这包括根本不使用结果值的内层 if 块。

我们希望在程序中的一处定义代码，但只在确实需要结果的地方*执行*该代码。这正是闭包的用例！

### 使用闭包重构以存储代码

与其总是在 if 块之前调用 simulated_expensive_calculation 函数，我们可以定义一个闭包，并将*闭包*存储在变量中，而不是存储函数调用的结果，如清单 13-5 所示。实际上，我们可以将 simulated_expensive_calculation 的整个函数体移动到我们在这里引入的闭包中。

src/main.rs

```rust
let expensive_closure = |num| {
    println!("calculating slowly...");
    thread::sleep(Duration::from_secs(2));
    num
};
```

*清单 13-5：定义一个闭包并将其存储在 expensive_closure 变量中*

闭包定义位于 = 之后，以便将其赋值给变量 expensive_closure。要定义闭包，我们从一对竖线（|）开始，在其中指定闭包的参数；选择这种语法是因为它与 Smalltalk 和 Ruby 中的闭包定义相似。这个闭包有一个名为 num 的参数：如果有多个参数，我们会用逗号分隔它们，例如 |param1, param2|。

参数之后，我们放置花括号来包含闭包体——如果闭包体是单个表达式，这些花括号是可选的。闭包的结尾，在花括号之后，需要一个分号来完成 let 语句。闭包体中最后一行返回的值（num）将是调用闭包时返回的值，因为该行不以分号结尾，就像函数体一样。

请注意，这个 let 语句意味着 expensive_closure 包含匿名函数的*定义*，而不是调用匿名函数得到的*结果值*。回想一下，我们使用闭包是因为我们希望在某一处定义要调用的代码，存储该代码，并在之后调用它；我们现在想要调用的代码存储在 expensive_closure 中。

定义闭包后，我们可以更改 if 块中的代码，调用闭包来执行代码并获取结果值。我们调用闭包的方式与调用函数相同：指定保存闭包定义的变量名，并在其后加上包含我们想要使用的实参值的括号，如清单 13-6 所示。

src/main.rs

```rust
fn generate_workout(intensity: u32, random_number: u32) {
    let expensive_closure = |num| {
        println!("calculating slowly...");
        thread::sleep(Duration::from_secs(2));
        num
    };

    if intensity < 25 {
        println!(
            "Today, do {} pushups!",
            expensive_closure(intensity)
        );
        println!(
            "Next, do {} situps!",
            expensive_closure(intensity)
        );
    } else {
        if random_number == 3 {
            println!("Take a break today! Remember to stay hydrated!");
        } else {
            println!(
                "Today, run for {} minutes!",
                expensive_closure(intensity)
            );
        }
    }
}
```

> *清单 13-6：调用我们定义的 expensive_closure*

现在，昂贵的计算只在一处被调用，并且我们只在需要结果的地方执行该代码。

然而，我们重新引入了清单 13-3 中的一个问题：我们仍然在第一个 if 块中两次调用闭包，这将两次调用昂贵的代码，并让用户等待的时间是所需时间的两倍。我们可以通过创建一个局部于该 if 块的变量来保存调用闭包的结果，从而解决这个问题，但闭包为我们提供了另一种解决方案。我们稍后会讨论该解决方案。但首先，让我们讨论为什么闭包定义中没有类型注解，以及闭包涉及的 trait。

### 闭包类型推断与注解

闭包不要求你像 fn 函数那样注解参数或返回值的类型。函数需要类型注解，因为它们是暴露给用户的显式接口的一部分。严格定义这个接口很重要，可以确保每个人都对函数使用和返回的值类型达成一致。但闭包不会以这种方式用于暴露的接口：它们存储在变量中，并在不命名和不向库用户暴露的情况下使用。

闭包通常很短，并且只在狭窄的上下文中相关，而不是在任何任意场景中相关。在这些有限的上下文中，编译器能够可靠地推断参数和返回值的类型，类似于它能够推断大多数变量的类型。

让程序员在这些小型匿名函数中注解类型会令人厌烦，并且在很大程度上与编译器已经拥有的信息冗余。

与变量一样，如果我们想提高显式性和清晰度，可以添加类型注解，代价是比严格必要的更冗长。为清单 13-5 中定义的闭包注解类型，看起来会像清单 13-7 中所示的定义。

src/main.rs

```rust
    let expensive_closure = |num: u32| -> u32 {
        println!("calculating slowly...");
        thread::sleep(Duration::from_secs(2));
        num
    };
```

*清单 13-7：在闭包中添加参数和返回值类型的可选类型注解*

添加类型注解后，闭包的语法看起来更像函数的语法。下面是对一个将其参数加 1 的函数定义与具有相同行为的闭包定义的语法进行垂直比较。我们添加了一些空格来对齐相关部分。这说明了闭包语法与函数语法相似，除了使用竖线以及可选语法的数量之外：

```
    fn  add_one_v1   (x: u32) -> u32 { x + 1 }
    let add_one_v2 = |x: u32| -> u32 { x + 1 };
    let add_one_v3 = |x|             { x + 1 };
    let add_one_v4 = |x|               x + 1  ;
```

第一行显示函数定义，第二行显示完全注解的闭包定义。第三行从闭包定义中移除了类型注解，第四行移除了括号，这些括号是可选的，因为闭包体只有一个表达式。这些都是有效的定义，调用时会产生相同的行为。

闭包定义会为每个参数和返回值推断出一个具体类型。例如，清单 13-8 显示了一个短闭包的定义，它只返回作为参数接收到的值。除了这个示例的目的之外，这个闭包并不是很有用。请注意，我们没有向定义添加任何类型注解：如果我们随后尝试两次调用该闭包，第一次使用 `String` 作为参数，第二次使用 u32，我们会得到一个错误。

src/main.rs

```rust
let example_closure = |x| x;

let s = example_closure(String::from("hello"));
let n = example_closure(5);
```

> 清单 13-8：尝试用两种不同的类型调用一个类型被推断的闭包

编译器给了我们以下错误：

```text
error[E0308]: mismatched types
 --> src/main.rs
  |
  | let n = example_closure(5);
  |                      ^ expected struct `std::string::String`, found integral variable
  |
  = note: expected type `std::string::String`
            found type `{integer}`
```

当我们第一次使用 `String` 值调用 `example_closure` 时，编译器推断 `x` 的类型和闭包的返回类型为 `String`。然后这些类型被锁定到 `example_closure` 中的闭包里，如果我们尝试在同一个闭包中使用不同的类型，就会得到类型错误。

### 使用泛型参数和 `Fn` trait 存储闭包

让我们回到我们的锻炼生成应用。在清单 13-6 中，我们的代码仍然调用了昂贵计算闭包超过所需的次数。解决此问题的一种选择是将昂贵闭包的结果保存在变量中以供重用，并在每个需要结果的地方使用该变量，而不是再次调用闭包。然而，这种方法可能导致大量重复代码。

幸运的是，我们还有另一种解决方案。我们可以创建一个结构体，它将保存闭包以及调用闭包产生的结果值。该结构体只在我们需要结果值时才执行闭包，并且它会缓存结果值，这样代码的其余部分就不必负责保存和重用结果。你可能知道这种模式称为*记忆化*或*惰性求值*。

要创建一个保存闭包的结构体，我们需要指定闭包的类型，因为结构体定义需要知道其每个字段的类型。每个闭包实例都有自己的唯一匿名类型：也就是说，即使两个闭包具有相同的签名，它们的类型仍被视为不同。要定义使用闭包的结构体、枚举或函数参数，我们使用泛型和 trait 约束，正如我们在第 10 章中讨论的那样。




`Fn` trait 由标准库提供。所有闭包都至少实现了以下 trait 之一：`Fn`、`FnMut` 或 `FnOnce`。我们会在第 274 页的“使用闭包捕获环境”一节讨论这些 trait 之间的区别；在这个例子中，我们可以使用 `Fn` trait。

我们在 `Fn` trait bound 中加入类型，用来表示闭包为了匹配这个 trait bound 必须拥有的参数和返回值的类型。在这个例子中，我们的闭包有一个 `u32` 类型的参数并返回一个 `u32`，所以我们指定的 trait bound 是 `Fn(u32) -> u32`。

示例 13-9 展示了持有闭包和一个可选结果值的 `Cacher` 结构体的定义。

**src/main.rs**
```rust
struct Cacher<T>
    where T: Fn(u32) -> u32
{
    calculation: T,
    value: Option<u32>,
}
```

*示例 13-9：定义一个 `Cacher` 结构体，它在 `calculation` 中持有闭包，在 `value` 中持有可选的结果*

`Cacher` 结构体有一个泛型类型 `T` 的 `calculation` 字段。`T` 上的 trait bound 通过使用 `Fn` trait 指定它是一个闭包。任何我们想存储在 `calculation` 字段中的闭包必须有一个 `u32` 参数（在 `Fn` 后的括号中指定），并且必须返回一个 `u32`（在 `->` 之后指定）。

> **注意**
>
> 函数也可以实现全部三个 `Fn` trait。如果我们想做的事情不需要从环境中捕获值，那么在我们需要某种实现了 `Fn` trait 的东西的地方，可以使用函数而不是闭包。

`value` 字段的类型是 `Option<u32>`。在我们执行闭包之前，`value` 会是 `None`。当使用 `Cacher` 的代码请求闭包的结果时，`Cacher` 会在此时执行闭包，并将结果存储在 `value` 字段的 `Some` 变体之中。之后如果代码再次请求闭包的结果，`Cacher` 不会再次执行闭包，而是返回 `Some` 变体中保存的结果。

我们刚才描述的围绕 `value` 字段的逻辑在示例 13-10 中定义。

**src/main.rs**
```rust
impl<T> Cacher<T>
    where T: Fn(u32) -> u32
{
    fn new(calculation: T) -> Cacher<T> {
        Cacher {
            calculation,
            value: None,
        }
    }

    fn value(&mut self, arg: u32) -> u32 {
        match self.value {
            Some(v) => v,
            None => {
                let v = (self.calculation)(arg);
                self.value = Some(v);
                v
            },
        }
    }
}
```

*示例 13-10：`Cacher` 的缓存逻辑*

我们希望 `Cacher` 管理结构体字段的取值，而不是让调用代码有可能直接修改这些字段中的值，所以这些字段是私有的。

`Cacher::new` 函数接受一个泛型参数 `T` ❶，我们将其定义为与 `Cacher` 结构体 ❷ 相同的 trait bound。然后 `Cacher::new` 返回一个 `Cacher` 实例 ❸，它在 `calculation` 字段中持有指定的闭包，在 `value` 字段中持有 `None` 值，因为我们还没有执行闭包。

当调用代码需要闭包求值的结果时，它不会直接调用闭包，而是调用 `value` 方法 ❶。这个方法检查 `self.value` 中是否已经有一个位于 `Some` 中的结果值；如果有，它返回 `Some` 中的值而不再执行闭包 ❷。如果 `self.value` 是 `None`，代码会调用存储在 `self.calculation` 中的闭包，将结果保存在 `self.value` 中以备将来使用，并且也返回这个值 ❸。

示例 13-11 展示了我们如何在示例 13-6 的 `generate_workout` 函数中使用这个 `Cacher` 结构体。

**src/main.rs**
```rust
fn generate_workout(intensity: u32, random_number: u32) {
    ❶ let mut expensive_result = Cacher::new(|num| {
        println!("calculating slowly...");
        thread::sleep(Duration::from_secs(2));
        num
    });

    if intensity < 25 {
        println!(
            "Today, do {} pushups!",
            ❷ expensive_result.value(intensity)
        );
        println!(
            "Next, do {} situps!",
            ❸ expensive_result.value(intensity)
        );
    } else {
        if random_number == 3 {
            println!("Take a break today! Remember to stay hydrated!");
        } else {
            println!(
                "Today, run for {} minutes!",
                ❹ expensive_result.value(intensity)
            );
        }
    }
}
```

*示例 13-11：在 `generate_workout` 函数中使用 `Cacher` 来抽象掉缓存逻辑*

我们不再直接将闭包保存在变量中，而是保存一个持有该闭包的 `Cacher` 新实例 ❶。然后，在每个我们需要结果的地方 ❷ ❸ ❹，我们调用 `Cacher` 实例的 `value` 方法。我们可以想调用多少次 `value` 方法就调用多少次，或者完全不调用，而代价高昂的计算最多只会运行一次。

尝试使用示例 13-2 中的 `main` 函数运行这个程序。修改 `simulated_user_specified_value` 和 `simulated_random_number` 变量的值，验证在各个 `if` 和 `else` 块的所有情况中，“计算*缓慢*……”只出现一次，并且只在需要时出现。`Cacher` 负责处理必要的逻辑，确保我们不会超出需要地调用代价高昂的计算，这样 `generate_workout` 就可以专注于业务逻辑。

### `Cacher` 实现的局限性

缓存值是一种通常很有用的行为，我们可能想在代码的其他部分配合不同的闭包来使用它。然而，当前 `Cacher` 的实现存在两个问题，使得在不同上下文中重用它会很困难。

第一个问题是，`Cacher` 实例假定传给 `value` 方法的参数 `arg` 总是相同的值。也就是说，这个 `Cacher` 的测试会失败：

```rust
#[test]
fn call_with_different_values() {
    let mut c = Cacher::new(|a| a);

    let v1 = c.value(1);
    let v2 = c.value(2);

    assert_eq!(v2, 2);
}
```

这个测试创建了一个新的 `Cacher` 实例，其闭包返回传入的值。我们以 `arg` 值 `1` 调用这个 `Cacher` 实例的 `value` 方法，然后以 `arg` 值 `2` 调用，我们期望以 `arg` 值 `2` 调用 `value` 会返回 `2`。

使用示例 13-9 和示例 13-10 中的 `Cacher` 实现运行这个测试，测试会在 `assert_eq!` 处失败，并显示以下信息：

```
thread 'call_with_different_values' panicked at 'assertion failed: `(left == right)`
 left: `1`,
 right: `2`', src/main.rs
```

问题在于，我们第一次以 `1` 调用 `c.value` 时，`Cacher` 实例在 `self.value` 中保存了 `Some(1)`。此后，无论我们向 `value` 方法传入什么，它都会一直返回 `1`。

尝试修改 `Cacher`，让它持有一个哈希 map 而不是单个值。哈希 map 的键将是传入的 `arg` 值，哈希 map 的值将是以该键调用闭包的结果。`value` 函数不再检查 `self.value` 是否直接含有 `Some` 或 `None` 值，而是会在哈希 map 中查找 `arg`，如果存在就返回对应的值。如果不存在，`Cacher` 会调用闭包，并将结果值保存在哈希 map 中与其 `arg` 值相关联的位置。

当前 `Cacher` 实现的第二个问题是，它只接受带有一个 `u32` 类型参数并返回 `u32` 的闭包。例如，我们可能想缓存那些接受字符串切片并返回 `usize` 值的闭包的结果。为了解决这个问题，尝试引入更多的泛型参数，以提高 `Cacher` 功能的灵活性。

## 使用闭包捕获环境

在健身计划生成器的例子中，我们只把闭包用作内联匿名函数。然而，闭包还有一种函数不具备的能力：它们可以捕获其环境，并访问定义它们的作用域中的变量。

示例 13-12 展示了一个存储在 `equal_to_x` 变量中的闭包示例，它使用了闭包周围环境里的 `x` 变量。

**src/main.rs**
```rust
fn main() {
    let x = 4;

    let equal_to_x = |z| z == x;

    let y = 4;

    assert!(equal_to_x(y));
}
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_305_0.png)

在这里，尽管 `x` 不是 `equal_to_x` 的参数之一，`equal_to_x` 闭包仍然被允许使用与 `equal_to_x` 定义在相同作用域中的 `x` 变量。

我们不能对函数这样做；如果我们尝试下面的例子，代码将无法编译：

**src/main.rs**
```rust
fn main() {
    let x = 4;

    fn equal_to_x(z: i32) -> bool { z == x }

    let y = 4;

    assert!(equal_to_x(y));
}
```





我们得到一个错误：

```text
error[E0434]: can't capture dynamic environment in a fn item; use the `|| { ... }` closure form instead
 --> /src/main.rs:4:35
  |
4 |     fn equal_to_x(z: i32) -> bool { z == x }
  |                                  ^
```

编译器甚至提醒我们，这只适用于闭包！当闭包从其环境中捕获值时，它会使用内存来存储这些值以供闭包体使用。这种内存使用是我们在更常见的情况下不想支付的开销，在这些情况下我们想要执行不捕获其环境的代码。因为函数永远不允许捕获其环境，所以定义和使用函数永远不会产生这种开销。

闭包可以以三种方式从其环境中捕获值，这直接对应于函数获取参数的三种方式：获取所有权、可变借用和不可变借用。这些在三个 `Fn` 特性中编码如下：

- `FnOnce` 消耗它从封闭作用域中捕获的变量，称为闭包的 _所有权_。要消耗捕获的变量，闭包必须在定义时获取这些变量的所有权并将其移动到闭包中。名称中的 `once` 部分表示闭包不能多次获取同一变量的所有权，因此只能调用一次。
- `FnMut` 可以更改环境，因为它可变地借用值。
- `Fn` 不可变地从环境中借用值。

创建闭包时，Rust 会根据闭包如何使用环境中的值来推断使用哪个特性。所有闭包都实现 `FnOnce`，因为它们都至少可以被调用一次。不移动捕获变量的闭包也实现 `FnMut`，而不需要对捕获变量进行可变访问的闭包也实现 `Fn`。在清单 13-12 中，`equal_to_x` 闭包不可变地借用 `x`（因此 `equal_to_x` 具有 `Fn` 特性），因为闭包体只需要读取 `x` 中的值。

如果要强制闭包获取其在环境中使用的值的所有权，可以在参数列表前使用 `move` 关键字。这种技术在将闭包传递给新线程以移动数据并使其由新线程拥有时最有用。

我们将在第 16 章讨论并发时提供更多移动闭包的示例。目前，这是清单 13-12 的代码，在闭包定义中添加了 `move` 关键字，并使用向量而不是整数，因为整数可以被复制而不是移动；请注意，此代码目前尚无法编译。

```rust
fn main() {
    let x = vec![1, 2, 3];

    let equal_to_x = move |z| z == x;

    println!("can't use x here: {:?}", x);

    let y = vec![1, 2, 3];

    assert!(equal_to_x(y));
}
```

```text
error[E0382]: use of moved value: `x`
  --> src/main.rs:6:40
   |
 4 |     let equal_to_x = move |z| z == x;
   |                        -------- value moved (into closure) here
 5 |
 6 |     println!("can't use x here: {:?}", x);
   |                                        ^ value used here after move
   |
   = note: move occurs because `x` has type `std::vec::Vec<i32>`, which does not implement the `Copy` trait
```

定义闭包时，`x` 值会被移动到闭包中，因为我们添加了 `move` 关键字。然后闭包拥有 `x` 的所有权，`main` 不再允许在 `println!` 语句中使用 `x`。删除 `println!` 将修复此示例。

大多数时候，在指定 Fn 特性边界之一时，可以从 `Fn` 开始，编译器会根据闭包体中发生的情况告诉你是否需要 `FnMut` 或 `FnOnce`。

为了说明可以捕获其环境的闭包作为函数参数的有用情况，让我们继续学习下一个主题：迭代器。

## 使用迭代器处理一系列项目

迭代器模式允许你依次对一系列项目执行某项任务。迭代器负责遍历每个项目的逻辑并确定序列何时结束。使用迭代器时，你不必自己重新实现该逻辑。

在 Rust 中，迭代器是惰性的，这意味着在调用消耗迭代器以用尽它的方法之前，它们没有任何效果。例如，清单 13-13 中的代码通过调用在 `Vec<T>` 上定义的 `iter` 方法，在向量 `v1` 的项目上创建一个迭代器。这段代码本身没有任何有用的作用。

```rust
let v1 = vec![1, 2, 3];

let v1_iter = v1.iter();
```

*清单 13-13：创建一个迭代器*

创建迭代器后，我们可以以多种方式使用它。在清单 3-5 中，我们将迭代器与 `for` 循环一起用于对每个项目执行一些代码，尽管直到现在我们才解释 `iter` 调用的作用。

清单 13-14 中的示例将迭代器的创建与在 `for` 循环中使用迭代器分开。迭代器存储在 `v1_iter` 变量中，此时不会进行任何迭代。当使用 `v1_iter` 中的迭代器调用 `for` 循环时，迭代器中的每个元素都会在循环的一次迭代中使用，从而打印每个值。

```rust
let v1 = vec![1, 2, 3];

let v1_iter = v1.iter();

for val in v1_iter {
    println!("Got: {}", val);
}
```

*清单 13-14：在 `for` 循环中使用迭代器*

在标准库未提供迭代器的语言中，你可能会通过将变量从索引 0 开始、使用该变量索引向量以获取值，并在循环中递增变量值直到达到向量中项目总数来编写相同的功能。

迭代器为你处理所有这些逻辑，减少了你可能搞错的重复代码。迭代器让你在使用许多不同种类的序列时更具灵活性，而不仅仅是像向量这样可以索引的数据结构。让我们来看看迭代器是如何做到这一点的。

## Iterator 特性和 next 方法

所有迭代器都实现了在标准库中定义的名为 `Iterator` 的特性。该特性的定义如下：

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;

    // methods with default implementations elided
}
```

请注意，此定义使用了一些新语法：`type Item` 和 `Self::Item`，它们正在为此特性定义关联类型。我们将在第 19 章深入讨论关联类型。目前，你只需要知道这段代码表示实现 `Iterator` 特性要求你也定义一个 `Item` 类型，并且此 `Item` 类型用于 `next` 方法的返回类型。换句话说，`Item` 类型将是迭代器返回的类型。

`Iterator` 特性只要求实现者定义一个方法：`next` 方法，它一次返回迭代器的一个项目，包装在 `Some` 中，当迭代结束时返回 `None`。

我们可以直接在迭代器上调用 `next` 方法；清单 13-15 演示了对从向量创建的迭代器重复调用 `next` 时返回的值。

```rust
#[test]
fn iterator_demonstration() {
    let v1 = vec![1, 2, 3];

    let mut v1_iter = v1.iter();

    assert_eq!(v1_iter.next(), Some(&1));
    assert_eq!(v1_iter.next(), Some(&2));
    assert_eq!(v1_iter.next(), Some(&3));
    assert_eq!(v1_iter.next(), None);
}
```

*清单 13-15：在迭代器上调用 `next` 方法*

请注意，我们需要将 `v1_iter` 设为可变：在迭代器上调用 `next` 方法会更改迭代器用于跟踪其在序列中位置的内部状态。换句话说，这段代码 *消耗*，或用尽，迭代器。每次调用 `next` 都会从迭代器中取出一个项目。当我们使用 `for` 循环时，不需要将 `v1_iter` 设为可变，因为循环获取了 `v1_iter` 的所有权并在幕后将其设为可变。

还要注意，从 `next` 调用中获得的值是向量中值的不可变引用。`iter` 方法生成一个不可变引用的迭代器。如果我们想要创建一个获取 `v1` 所有权并返回拥有的值的迭代器，可以调用 `into_iter` 而不是 `iter`。同样，如果我们想要遍历可变引用，可以调用 `iter_mut` 而不是 `iter`。

## 消耗迭代器的方法

`Iterator` 特性拥有许多由标准库提供默认实现的不同方法；你可以通过查看 `Iterator` 特性的标准库 API 文档来了解这些方法。其中一些方法在其定义中调用 `next` 方法，这就是为什么在实现 `Iterator` 特性时需要实现 `next` 方法的原因。

调用 `next` 的方法被称为 *消耗适配器*，因为调用它们会用尽迭代器。一个示例是 `sum` 方法，它获取迭代器的所有权并通过重复调用 `next` 遍历项目，从而消耗迭代器。在遍历过程中，它将每个项目添加到运行总计中，并在迭代完成时返回总计。清单 13-16 包含一个示例，说明了 `sum` 方法的用法。





`src/lib.rs`

```rust
#[test]
fn iterator_sum() {
    let v1 = vec![1, 2, 3];

    let v1_iter = v1.iter();

    let total: i32 = v1_iter.sum();

    assert_eq!(total, 6);
}
```

*列表 13-16：调用 `sum` 方法获取迭代器中所有项目的总和*

我们不允许在调用 `sum` 后使用 `v1_iter`，因为 `sum` 会获取我们调用它的迭代器的所有权。

## 生成其他迭代器的方法

`Iterator` 特性上定义的其他方法，称为 *迭代器适配器*，允许你将迭代器转换为不同种类的迭代器。你可以链式调用多个迭代器适配器，以可读的方式执行复杂操作。但由于所有迭代器都是惰性的，你必须调用其中一个消费型适配器方法，才能从迭代器适配器的调用中获取结果。

列表 13-17 展示了调用迭代器适配器方法 `map` 的示例，它接受一个闭包，对每个项目调用该闭包以生成一个新迭代器。这里的闭包创建了一个新迭代器，其中向量中的每个项目都加 1。但是，这段代码会产生一个警告。

`src/main.rs`

```rust
let v1: Vec<i32> = vec![1, 2, 3];

v1.iter().map(|x| x + 1);
```

*列表 13-17：调用迭代器适配器 `map` 创建一个新迭代器*

我们得到的警告如下：

```text
warning: unused `std::iter::Map` which must be used: iterator adaptors are
lazy and do nothing unless consumed
 --> src/main.rs:4:5
  |
4 |     v1.iter().map(|x| x + 1);
  |     ^^^^^^^^^^^^^^^^^^^^^^^^^
  |
  = note: `#[warn(unused_must_use)]` on by default
```

列表 13-17 中的代码什么也不做：我们指定的闭包永远不会被调用。警告提醒了我们原因：迭代器适配器是惰性的，我们需要在这里消费迭代器。

要修复此问题并消费迭代器，我们将使用 `collect` 方法，我们在列表 12-1 中将其与 `env::args` 一起使用过。此方法消费迭代器并将结果值收集到集合数据类型中。

在列表 13-18 中，我们将对从 `map` 调用返回的迭代器进行迭代的结果收集到一个向量中。这个向量最终将包含原始向量中每个项目加 1 的结果。

```rust
let v1: Vec<i32> = vec![1, 2, 3];

let v2: Vec<_> = v1.iter().map(|x| x + 1).collect();

assert_eq!(v2, vec![2, 3, 4]);
```

> 列表 13-18：调用 `map` 方法创建一个新迭代器，然后调用 `collect` 方法消费新迭代器并创建一个向量

因为 `map` 接受一个闭包，我们可以指定要对每个项目执行的任何操作。这是闭包如何让你在重用 `Iterator` 特性提供的迭代行为的同时自定义某些行为的一个绝佳示例。

## 使用捕获其环境的闭包

既然我们已经介绍了迭代器，我们可以通过使用 `filter` 迭代器适配器来演示捕获其环境的闭包的常见用法。迭代器上的 `filter` 方法接受一个闭包，该闭包获取迭代器中的每个项目并返回一个布尔值。如果闭包返回 true，则该值将包含在 `filter` 生成的迭代器中。如果闭包返回 false，则该值不会包含在生成的迭代器中。

在列表 13-19 中，我们使用 `filter` 配合一个从其环境中捕获 `shoe_size` 变量的闭包，来遍历一组 `Shoe` 结构体实例。它将只返回指定尺寸的鞋子。

```rust
#[derive(PartialEq, Debug)]
struct Shoe {
    size: u32,
    style: String,
}

fn shoes_in_my_size(shoes: Vec<Shoe>, shoe_size: u32) -> Vec<Shoe> {
    shoes.into_iter()
        .filter(|s| s.size == shoe_size)
        .collect()
}

#[test]
fn filters_by_size() {
    let shoes = vec![
        Shoe { size: 10, style: String::from("sneaker") },
        Shoe { size: 13, style: String::from("sandal") },
        Shoe { size: 10, style: String::from("boot") },
    ];

    let in_my_size = shoes_in_my_size(shoes, 10);

    assert_eq!(
        in_my_size,
        vec![
            Shoe { size: 10, style: String::from("sneaker") },
            Shoe { size: 10, style: String::from("boot") },
        ]
    );
}
```

*列表 13-19：使用捕获 `shoe_size` 的闭包配合 `filter` 方法*

`shoes_in_my_size` 函数获取一个鞋子向量和一个鞋码作为参数的所有权 ❶。它返回一个仅包含指定尺寸鞋子的向量。

在 `shoes_in_my_size` 的函数体中，我们调用 `into_iter` 来创建一个获取向量所有权的迭代器 ❷。然后我们调用 `filter` 将该迭代器适配为一个新迭代器，该迭代器仅包含闭包返回 `true` 的元素 ❸。

闭包从环境中捕获 `shoe_size` 参数，并将该值与每个鞋子的尺寸进行比较，只保留指定尺寸的鞋子。最后，调用 `collect` 将适配迭代器返回的值收集到一个由函数返回的向量中 ❹。

测试表明，当我们调用 `shoes_in_my_size` 时，只会返回与我们指定的值尺寸相同的鞋子。

## 使用 `Iterator` 特性创建我们自己的迭代器

我们已经展示了，你可以通过在向量上调用 `iter`、`into_iter` 或 `iter_mut` 来创建一个迭代器。你可以从标准库中的其他集合类型（例如哈希映射）创建迭代器。你还可以通过在自己的类型上实现 `Iterator` 特性来创建执行任何你想要操作的迭代器。如前所述，你必须提供定义的唯一方法是 `next` 方法。一旦你完成了这一点，你就可以使用 `Iterator` 特性提供的所有其他带有默认实现的方法！

为了演示，让我们创建一个只会从 1 计数到 5 的迭代器。首先，我们将创建一个结构体来保存一些值。然后，我们将通过实现 `Iterator` 特性并在该实现中使用这些值，将此结构体变成一个迭代器。

`src/lib.rs`

```rust
struct Counter {
    count: u32,
}

impl Counter {
    fn new() -> Counter {
        Counter { count: 0 }
    }
}
```

*列表 13-20：`Counter` 结构体的定义以及用于创建 `Counter` 实例的关联 `new` 函数。*

`Counter` 结构体有一个名为 `count` 的字段。该字段保存一个 `u32` 值，用于跟踪我们在从 1 到 5 迭代过程中的位置。`count` 字段是私有的，因为我们希望 `Counter` 的实现来管理其值。`new` 函数强制执行始终以 `count` 字段中值为 0 启动新实例的行为。

接下来，我们将通过定义 `next` 方法的函数体来为我们的 `Counter` 类型实现 `Iterator` 特性，以指定使用此迭代器时我们希望发生什么，如列表 13-21 所示。

`src/lib.rs`

```rust
impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        self.count += 1;

        if self.count < 6 {
            Some(self.count)
        } else {
            None
        }
    }
}
```

*列表 13-21：在我们的 `Counter` 结构体上实现 `Iterator` 特性*

我们将迭代器的关联 `Item` 类型设置为 `u32`，这意味着迭代器将返回 `u32` 值。同样，暂时不必担心关联类型，我们将在第 19 章中介绍它们。

我们希望我们的迭代器将当前状态加 1，因此我们将 `count` 初始化为 0，以便它首先返回 1。如果 `count` 的值小于 6，`next` 将返回包装在 `Some` 中的当前值，但如果 `count` 是 6 或更高，我们的迭代器将返回 `None`。

### 使用我们的 Counter 迭代器的 next 方法

一旦我们实现了 `Iterator` 特性，我们就有了一个迭代器！列表 13-22 展示了一个测试，演示了我们可以通过直接在我们的 `Counter` 结构体上调用 `next` 方法来使用其迭代器功能，就像我们在列表 13-15 中对从向量创建的迭代器所做的那样。

`src/lib.rs`

```rust
#[test]
fn calling_next_directly() {
    let mut counter = Counter::new();
}
```





```rust
assert_eq!(counter.next(), Some(1));
assert_eq!(counter.next(), Some(2));
assert_eq!(counter.next(), Some(3));
assert_eq!(counter.next(), Some(4));
assert_eq!(counter.next(), Some(5));
assert_eq!(counter.next(), None);
}
```

## 清单 13-22：测试 next 方法实现的功能

此测试在 counter 变量中创建一个新的 Counter 实例，然后反复调用 next，验证我们已实现希望此迭代器具有的行为：返回 1 到 5 的值。

## 使用其他迭代器特征方法

我们通过定义 next 方法实现了 Iterator 特征，因此现在可以使用标准库中定义的任何 Iterator 特征方法的默认实现，因为它们都使用 next 方法的功能。

例如，出于某种原因，如果我们想要获取 Counter 实例生成的值，将其与另一个 Counter 实例在跳过第一个值后生成的值配对，将每对相乘，仅保留能被 3 整除的结果，并将所有结果相加，我们可以这样做，如清单 13-23 中的测试所示。

`src/lib.rs`

```rust
#[test]
fn using_other_iterator_trait_methods() {
    let sum: u32 = Counter::new().zip(Counter::new().skip(1))
        .map(|(a, b)| a * b)
        .filter(|x| x % 3 == 0)
        .sum();

    assert_eq!(18, sum);
}
```

## 清单 13-23：在我们的 Counter 迭代器上使用各种迭代器特征方法

请注意，zip 只生成四对；理论上的第五对 (5, None) 永远不会生成，因为当任何一个输入迭代器返回 None 时，zip 就会返回 None。

所有这些方法调用都是可能的，因为我们指定了 next 方法的工作方式，而标准库为其他调用 next 的方法提供了默认实现。

## 改进我们的 I/O 项目

有了关于迭代器的这些新知识，我们可以通过使用迭代器来使代码中的位置更清晰、更简洁，从而改进第 12 章中的 I/O 项目。让我们看看迭代器如何改进我们对 Config::new 函数和 search 函数的实现。

### 使用迭代器移除 clone

在清单 12-6 中，我们添加了代码，该代码获取 String 值的切片，通过对切片进行索引并克隆值来创建 Config 结构体的实例，从而允许 Config 结构体拥有这些值。在清单 13-24 中，我们重现了清单 12-23 中的 Config::new 函数实现。

`src/lib.rs`

```rust
impl Config {
    pub fn new(args: &[String]) -> Result<Config, &'static str> {
        if args.len() < 3 {
            return Err("not enough arguments");
        }

        let query = args[1].clone();
        let filename = args[2].clone();

        let case_sensitive = env::var("CASE_INSENSITIVE").is_err();

        Ok(Config { query, filename, case_sensitive })
    }
}
```

*清单 13-24：清单 12-23 中 Config::new 函数的重现*

当时，我们说不必担心低效的 clone 调用，因为我们将在未来移除它们。嗯，那个时候现在就到了！

我们在这里需要 clone，因为参数 args 中包含 String 元素的切片，但 new 函数不拥有 args。为了返回 Config 实例的所有权，我们必须克隆 Config 的 query 和 filename 字段中的值，以便 Config 实例可以拥有其值。

有了关于迭代器的这些新知识，我们可以将 new 函数更改为获取迭代器的所有权作为其参数，而不是借用切片。我们将使用迭代器功能，而不是检查切片长度并索引到特定位置的代码。这将澄清 Config::new 函数正在做什么，因为迭代器将访问这些值。

一旦 Config::new 获取迭代器的所有权并停止使用借用的索引操作，我们就可以将 String 值从迭代器移动到 Config 中，而不是调用 clone 并进行新的分配。

### 直接使用返回的迭代器

打开你的 I/O 项目的 src/main.rs 文件，它应该如下所示：

`src/main.rs`

```rust
fn main() {
    let args: Vec<String> = env::args().collect();

    let config = Config::new(&args).unwrap_or_else(|err| {
        eprintln!("Problem parsing arguments: {}", err);
        process::exit(1);
    });

    // --snip--
}
```

我们将把清单 12-24 中的 main 函数开头更改为清单 13-25 中的代码。在我们也更新 `Config::new` 之前，这将无法编译。

`src/main.rs`

```rust
fn main() {
    let config = Config::new(env::args().unwrap_or_else(|err| {
        eprintln!("Problem parsing arguments: {}", err);
        process::exit(1);
    }));
    // --snip--
}
```

*清单 13-25：将 env::args 的返回值传递给 Config::new*

`env::args` 函数返回一个迭代器！与其将迭代器值收集到向量中，然后将切片传递给 `Config::new`，现在我们直接将从 `env::args` 返回的迭代器的所有权传递给 `Config::new`。

接下来，我们需要更新 `Config::new` 的定义。在你的 I/O 项目的 `src/lib.rs` 文件中，让我们将 `Config::new` 的签名更改为清单 13-26 所示的样子。这仍然无法编译，因为我们需要更新函数体。

`src/lib.rs`

```rust
impl Config {
    pub fn new(mut args: std::env::Args) -> Result<Config, &'static str> {
        // --snip--
    }
}
```

*清单 13-26：更新 Config::new 的签名以期望一个迭代器*

`env::args` 函数的标准库文档显示，它返回的迭代器的类型是 `std::env::Args`。我们已更新 `Config::new` 函数的签名，使参数 `args` 的类型为 `std::env::Args`，而不是 `&[String]`。因为我们获取 `args` 的所有权，并且将通过迭代对其进行变更，所以可以将 `mut` 关键字添加到 `args` 参数的规范中，使其可变。

### 使用迭代器特征方法而非索引

接下来，我们将修复 `Config::new` 的函数体。标准库文档还提到 `std::env::Args` 实现了 `Iterator` 特征，因此我们知道可以在其上调用 `next` 方法！清单 13-27 将清单 12-23 中的代码更新为使用 `next` 方法。

`src/lib.rs`

```rust
impl Config {
    pub fn new(mut args: std::env::Args) -> Result<Config, &'static str> {
        args.next();

        let query = match args.next() {
            Some(arg) => arg,
            None => return Err("Didn't get a query string"),
        };

        let filename = match args.next() {
            Some(arg) => arg,
            None => return Err("Didn't get a file name"),
        };

        let case_sensitive = env::var("CASE_INSENSITIVE").is_err();

        Ok(Config { query, filename, case_sensitive })
    }
}
```

*清单 13-27：更改 Config::new 的函数体以使用迭代器方法*

请记住，env::args 返回值中的第一个值是程序的名称。我们想忽略它并获取下一个值，因此首先我们调用 next 且不处理返回值。其次，我们调用 next 以获取要放入 Config 的 query 字段中的值。如果 next 返回 Some，我们使用 match 来提取值。如果它返回 None，则表示未提供足够的参数，我们提前返回一个 Err 值。我们对 filename 值也做同样的事情。

### 使用迭代器适配器使代码更清晰

我们还可以利用我们 I/O 项目中的 search 函数中的迭代器，该函数在清单 13-28 中按清单 12-19 的原样重现。

`src/lib.rs`

```rust
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    let mut results = Vec::new();

    for line in contents.lines() {
        if line.contains(query) {
            results.push(line);
        }
    }

    results
}
```

*清单 13-28：清单 12-19 中 search 函数的实现*

我们可以使用迭代器适配器方法以更简洁的方式编写此代码。这样做还可以让我们避免拥有一个可变的中间结果向量。函数式编程风格倾向于尽量减少可变状态的数量，以使代码更清晰。删除可变状态可能会使未来的增强能够实现并行搜索，因为我们不必管理对结果向量的并发访问。清单 13-29 显示了此更改。





`src/lib.rs`

```rust
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    contents.lines()
        .filter(|line| line.contains(query))
        .collect()
}
```

*Listing 13-29. 在 search 函数的实现中使用迭代器适配器方法*

请回顾，search 函数的目的是返回 contents 中包含 query 的所有行。与 Listing 13-19 中的 `filter` 示例类似，这段代码使用 `filter` 适配器仅保留 `line.contains(query)` 返回 true 的行。然后我们使用 `collect` 将匹配的行收集到另一个向量中。简单多了！请随意对 search_case_insensitive 函数也做同样的更改，以使用迭代器方法。

接下来的合乎逻辑的问题是：在你自己的代码中应该选择哪种风格，以及为什么：是 Listing 13-28 中的原始实现，还是 Listing 13-29 中使用迭代器的版本？大多数 Rust 程序员更喜欢使用迭代器风格。起初上手可能稍微困难一些，但一旦你对各种迭代器适配器及其功能有所了解，迭代器可能更容易理解。代码不再纠结于循环的各个细节和构建新向量，而是专注于循环的高级目标。这抽象掉了一些常见代码，从而更容易看到该代码特有的概念，例如迭代器中每个元素必须通过的过滤条件。

但是，这两种实现真正等价吗？直觉上的假设可能是更底层的循环会更快。让我们来谈谈性能。

## 比较性能：循环与迭代器

要确定是使用循环还是迭代器，你需要知道 search 函数的哪个版本更快：带有显式 `for` 循环的版本，还是使用迭代器的版本。

我们通过将 *《福尔摩斯探案集》* 的全部内容加载到 String 中，并在内容中查找单词 `the` 来运行了一个基准测试。以下是使用 `for` 循环的 search 版本和使用迭代器的版本的基准测试结果：

```text
test bench_search_for ... bench:  19,620,300 ns/iter (+/- 915,700)
test bench_search_iter ... bench:  19,234,900 ns/iter (+/- 657,200)
```

迭代器版本稍微快了一些！我们这里不会解释基准测试代码，因为重点不在于证明两个版本等价，而是大致了解这两种实现的性能对比情况。

为了进行更全面的基准测试，你应该使用各种大小的文本作为内容、不同的单词、不同长度的单词作为查询，以及各种其他变体来检查。重点是：迭代器虽然是一种高级抽象，但会被编译成与你手写底层代码大致相同的代码。迭代器是 Rust 零成本抽象的一种，这意味着使用该抽象不会带来额外的运行时开销。这类似于 C++ 的原始设计者和实现者 Bjarne Stroustrup 在《C++ 基础》（2012）中对零开销的定义：

> 一般来说，C++ 实现遵循零开销原则：你不用的，不需要为其付费。而且：你用的，你也无法手写得更好。

另一个示例是，以下代码摘自一个音频解码器。解码算法使用线性预测数学运算，基于之前样本的线性函数来估计未来值。这段代码使用迭代器链对作用域中的三个变量进行一些数学运算：一个数据缓冲区切片、一个包含 12 个系数的数组，以及在 qlp_shift 中移动数据的量。我们在本示例中声明了这些变量但未赋予任何值；虽然这段代码脱离上下文意义不大，但它仍然是 Rust 将高级思想转换为低级代码的一个简洁、真实的示例。

```rust
let buffer: &mut [i32];
let coefficients: [i64; 12];
let qlp_shift: i16;

for i in 12..buffer.len() {
    let prediction = coefficients.iter()
        .zip(&buffer[i - 12..i])
        .map(|&c, &s| c * s as i64)
        .sum::<i64>() >> qlp_shift;

    let delta = buffer[i];
    buffer[i] = prediction as i32 + delta;
}
```

要计算 prediction 的值，这段代码遍历 coefficients 中的每个 12 个值，并使用 zip 方法将系数值与 buffer 中之前的 12 个值配对。然后，对于每对值，我们将它们相乘，求和所有结果，并将总和的位向右移动 qlp_shift 位。

像音频解码器这样的应用程序中的计算通常将性能放在首位。在这里，我们创建一个迭代器，使用两个适配器，然后消费该值。这段 Rust 代码会编译成什么汇编代码？嗯，截至撰写本文时，它会编译成你手写的相同汇编代码。对 coefficients 中的值进行迭代根本没有对应的循环：Rust 知道有 12 次迭代，因此它会“展开”循环。*循环展开*是一种优化，它移除了循环控制代码的开销，而是为循环的每次迭代生成重复代码。

所有系数都存储在寄存器中，这意味着访问这些值非常快。运行时对数组访问没有边界检查。Rust 能够应用的所有这些优化使生成的代码极其高效。既然你知道了这一点，就可以放心地使用迭代器和闭包了！它们让代码看起来更高级，但不会因此带来运行时性能惩罚。

## 总结

闭包和迭代器是受函数式编程语言思想启发的 Rust 特性。它们有助于 Rust 以低级性能清晰地表达高级思想。闭包和迭代器的实现方式使得运行时性能不受影响。这是 Rust 力求提供零成本抽象目标的一部分。

既然我们已经提高了 I/O 项目的表达能力，让我们来看看 cargo 的一些更多功能，这些功能将帮助我们与世界分享项目。

# 14

# 关于 Cargo 和 Crates.io 的更多内容

![](img/bbd319a26287a2bfc6b979b7d4f184a4_322_0.png)

到目前为止，我们只使用了 Cargo 的最基本功能来构建、运行和测试代码，但它还能做更多。在本章中，我们将讨论一些其他更高级的功能，向你展示如何执行以下操作：

- 通过发布配置文件自定义构建
- 在 [crates.io](https://crates.io/) 上发布库
- 使用工作区组织大型项目
- 从 [crates.io](https://crates.io/) 安装二进制文件
- 使用自定义命令扩展 Cargo

Cargo 能做的远比本章介绍的更多，如需了解其所有功能的完整说明，请参阅 [Cargo 文档](https://doc.rust-lang.org/cargo/)。

## 使用发布配置文件自定义构建

在 Rust 中，*发布配置文件*是预定义且可自定义的配置文件，具有不同的配置，允许程序员对编译代码的各种选项有更多控制权。每个配置文件都独立于其他配置文件进行配置。

Cargo 有两个主要配置文件：运行 `cargo build` 时 Cargo 使用的 dev 配置文件，以及运行 `cargo build --release` 时 Cargo 使用的 release 配置文件。dev 配置文件针对开发定义了良好的默认值，而 release 配置文件针对发布构建定义了良好的默认值。

这些配置文件名称可能在你的构建输出中很常见：

```text
$ cargo build
  Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
$ cargo build --release
  Finished release [optimized] target(s) in 0.0 secs
```

此构建输出中显示的 dev 和 release 表明编译器正在使用不同的配置文件。

Cargo 为每个配置文件都有默认设置，当项目的 Cargo.toml 文件中没有任何 [profile.*] 部分时，这些默认设置适用。通过为要自定义的任何配置文件添加 [profile.*] 部分，你可以覆盖任何子集的默认设置。例如，以下是 dev 和 release 配置文件中 opt-level 设置的默认值：

```toml
[profile.dev]
opt-level = 0

[profile.release]
opt-level = 3
```

opt-level 设置控制 Rust 将应用于你的代码的优化数量，范围为 0 到 3。应用更多优化会延长编译时间，因此如果你在开发中并经常编译代码，你会希望编译更快，即使生成的代码运行得更慢。这就是 dev 的默认 opt-level 为 0 的原因。当你准备好发布代码时，最好花更多时间进行编译。你只会在发布模式下编译一次，但会多次运行编译后的程序，因此发布模式用更长的编译时间换取运行更快的代码。这就是 release 配置文件的默认 opt-level 为 3 的原因。

你可以通过在 Cargo.toml 中为其添加不同的值来覆盖任何默认设置。例如，如果我们想在开发配置文件中使用优化级别 1，可以将以下两行添加到项目的 Cargo.toml 文件中：

```toml
[profile.dev]
opt-level = 1
```

这段代码覆盖了默认值 0。现在当我们运行 `cargo build` 时，Cargo 将使用 dev 配置文件的默认值加上我们的自定义设置


到 opt-level。因为我们将 opt-level 设置为 1，Cargo 将应用比默认设置更多的优化，但不如发布构建中的优化多。有关每个配置文件的完整配置选项和默认值列表，请参阅 Cargo 的文档 https://doc.rust-lang.org/cargo/。

## 将 Crate 发布到 Crates.io

我们已将 https://crates.io/ 上的包作为项目的依赖项，但你也可以通过发布自己的包与其他人共享代码。https://crates.io/ 上的 crate 注册表分发你包的源代码，因此它主要托管开源代码。
Rust 和 Cargo 具有功能，可帮助使你发布的包更易于人们使用和查找。我们将先讨论其中一些功能，然后解释如何发布包。

### 编写有用的文档注释

准确记录你的包将帮助其他用户了解如何以及何时使用它们，因此花时间编写文档是值得的。在第 3 章中，我们讨论了如何使用两个斜杠 `//` 注释 Rust 代码。Rust 还有一种特殊的文档注释，方便地称为 *文档注释*，它将生成 HTML 文档。HTML 显示面向有兴趣了解如何 *使用* 你的 crate 而非你的 crate 如何 *实现* 的程序员的公共 API 项的文档注释内容。

文档注释使用三个斜杠 `///`，而不是两个，并支持 Markdown 表示法来格式化文本。请将文档注释放在其记录的项目之前。清单 14-1 显示了名为 `my_crate` 的 crate 中 `add_one` 函数的文档注释。

`src/lib.rs`

```rust
/// Adds one to the number given.
///
/// # Examples
///
/// ```
/// let arg = 5;
/// let answer = my_crate::add_one(arg);
///
/// assert_eq!(6, answer);
/// ```
pub fn add_one(x: i32) -> i32 {
    x + 1
}
```

*清单 14-1：函数的文档注释*

在这里，我们描述 `add_one` 函数的功能，以标题 *示例* 开始一个部分，然后提供演示如何使用 `add_one` 函数的代码。我们可以通过运行 `cargo doc` 从此文档注释生成 HTML 文档。此命令运行随 Rust 分发的 rustdoc 工具，并将生成的 HTML 文档放在 target/doc 目录中。

为方便起见，运行 cargo doc --open 将为当前 crate 的文档（以及所有 crate 依赖项的文档）构建 HTML，并在 Web 浏览器中打开结果。导航到 add_one 函数，你将看到文档注释中的文本呈现方式，如图 14-1 所示。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_325_0.png)

图 14-1：add_one 函数的 HTML 文档

## 常用部分

我们在清单 14-1 中使用了 # 示例 Markdown 标题来创建标题为 "示例" 的 HTML 部分。以下是 crate 作者在其文档中常用的其他一些部分：

- **Panics** 记录的函数可能发生 panic 的场景。不希望其程序 panic 的函数调用者应确保不在这些情况下调用该函数。
- **Errors** 如果函数返回 Result，描述可能发生的错误类型以及可能导致返回这些错误的条件，对调用者很有帮助，以便他们可以以不同的方式编写代码来处理不同类型的错误。
- **Safety** 如果函数调用不安全（我们在第 19 章讨论不安全性），则应有一个部分解释函数为何不安全，并涵盖函数期望调用者遵守的不变量。

大多数文档注释不需要所有这些部分，但这是一个很好的检查清单，可提醒你注意调用你代码的人会想了解的代码方面。

## 文档注释作为测试

向文档注释添加示例代码块可以帮助演示如何使用你的库，这样做还有一个额外的好处：运行 cargo test 将把文档中的代码示例作为测试运行！没有比带有示例的文档更好的了。但没有比示例无法工作更糟糕的了，因为自编写文档以来代码已更改。如果我们对清单 14-1 中 add_one 函数的文档运行 cargo test，我们将在测试结果中看到类似这样的部分：

```
Doc-tests my_crate

running 1 test
test src/lib.rs - add_one (line 5) ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

现在，如果我们更改函数或示例，使示例中的 assert_eq! 发生 panic，然后再次运行 cargo test，我们将看到文档测试捕捉到示例和代码不同步！

## 注释包含的项目

另一种文档注释样式 //!，将文档添加到包含注释的项目，而不是添加到注释后面的项目。我们通常在 crate 根文件（按惯例为 src/lib.rs）或模块内使用这些文档注释，以记录整个 crate 或模块。

例如，如果我们想要添加描述包含 add_one 函数的 my_crate crate 目的的文档，可以将以 //! 开头的文档注释添加到 src/lib.rs 文件的开头，如清单 14-2 所示。

`src/lib.rs`

```rust
//! # My Crate
//!
//! `my_crate` is a collection of utilities to make performing certain
//! calculations more convenient.

/// Adds one to the number given.
// --snip--
```

*清单 14-2：my_crate crate 整体的文档*

请注意，以 //! 开头的最后一行后面没有任何代码。因为我们使用 //! 而不是 /// 开始注释，所以我们记录的是包含此注释的项目，而不是此注释后面的项目。在这种情况下，包含此注释的项目是 src/lib.rs 文件，即 crate 根。这些注释描述整个 crate。

当我们运行 cargo doc --open 时，这些注释将显示在 my_crate 文档的首页上，位于 crate 中公共项目列表之上，如图 14-2 所示。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_327_0.png)

*图 14-2：my_crate 的呈现文档，包括描述整个 crate 的注释*

项目内的文档注释对于描述 crate 和模块尤其有用。使用它们来解释容器的总体目的，以帮助用户了解 crate 的组织。

### 使用 pub use 导出便捷的公共 API

在第 7 章中，我们介绍了如何使用 mod 关键字将代码组织为模块，如何使用 pub 关键字使项目公开，以及如何使用 use 关键字将项目导入作用域。然而，在开发 crate 时对你有意义的结构可能对你的用户来说并不十分方便。你可能希望将结构体组织为包含多个层级的层次结构，但然后想要使用你在层次结构深处定义的类型的人可能难以发现该类型的存在。他们也可能不得不输入 use my_crate::some_module::another_module::UsefulType; 而不是 use my_crate::UsefulType; 而感到烦恼。

发布 crate 时，公共 API 的结构是一个主要考虑因素。使用你的 crate 的人不如你熟悉其结构，如果你的 crate 有大型模块层次结构，他们可能难以找到想要使用的部分。

好消息是，如果结构对其他库的使用不方便，你不必重新安排内部组织：相反，你可以使用 pub use 重新导出项目，以创建与私有结构不同的公共结构。重新导出将一个位置的公共项目变为另一个位置的公共项目，就好像它是在另一个位置定义的一样。

例如，假设我们制作了一个名为 art 的库来建模艺术概念。在这个库中有两个模块：一个 kinds 模块，包含名为 PrimaryColor 和 SecondaryColor 的两个枚举；以及一个 utils 模块，包含名为 mix 的函数，如清单 14-3 所示。




```rust
/// # Art
///
/// A library for modeling artistic concepts.

pub mod kinds {
    /// The primary colors according to the RYB color model.
    pub enum PrimaryColor {
        Red,
        Yellow,
        Blue,
    }

    /// The secondary colors according to the RYB color model.
    pub enum SecondaryColor {
        Orange,
        Green,
        Purple,
    }
}

pub mod utils {
    use crate::kinds::*;

    /// Combines two primary colors in equal amounts to create
    /// a secondary color.
    pub fn mix(c1: PrimaryColor, c2: PrimaryColor) -> SecondaryColor {
        // --snip--
    }
}
```

*清单 14-3: 艺术库，按 kinds 和 utils 模块组织项目*

Figure 14-3 显示了由 cargo doc 生成的该 crate 文档的首页外观。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_328_0.png)

*图 14-3: 艺术库文档的首页，列出了 kinds 和 utils 模块*

请注意，PrimaryColor 和 SecondaryColor 类型未列在首页上，mix 函数也未列出。我们需要点击 kinds 和 utils 才能查看它们。

另一个依赖此库的 crate 需要 use 语句将 art 中的项目引入作用域，指定当前定义的模块结构。清单 14-4 展示了一个使用 art crate 中 PrimaryColor 和 mix 项目的 crate 示例。

`src/main.rs`

```rust
use art::kinds::PrimaryColor;
use art::utils::mix;

fn main() {
    let red = PrimaryColor::Red;
    let yellow = PrimaryColor::Yellow;
    mix(red, yellow);
}
```

*清单 14-4: 使用 art crate 项目且导出其内部结构的 crate*

使用 art crate 的清单 14-4 中代码的作者，必须弄清楚 PrimaryColor 在 kinds 模块中，mix 在 utils 模块中。art crate 的模块结构对正在开发 art crate 的开发者比对使用 art crate 的开发者更相关。将 crate 部分组织为 kinds 模块和 utils 模块的内部结构，对于试图了解如何使用 art crate 的人来说不包含任何有用信息。相反，art crate 的模块结构会造成混淆，因为开发者必须弄清楚在哪里查找，并且结构不方便，因为开发者必须在 use 语句中指定模块名。

要从公共 API 中移除内部组织，我们可以修改清单 14-3 中的 art crate 代码，添加 pub use 语句以在顶层重新导出项目，如清单 14-5 所示。

`src/lib.rs`

```rust
//! # Art
//!
//! A library for modeling artistic concepts.

pub use self::kinds::PrimaryColor;
pub use self::kinds::SecondaryColor;
pub use self::utils::mix;

pub mod kinds {
    // --snip--
}

pub mod utils {
    // --snip--
}
```

*清单 14-5: 添加 pub use 语句以重新导出项目*

cargo doc 为此 crate 生成的 API 文档现在将在首页上列出并链接重新导出的项目，如图 14-4 所示，使 PrimaryColor 和 SecondaryColor 类型以及 mix 函数更容易找到。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_330_0.png)

图 14-4: 艺术库文档的首页，列出了重新导出的项目

art crate 的用户仍然可以查看和使用清单 14-3 中的内部结构，如清单 14-4 所示，或者他们可以使用清单 14-5 中更方便的结构，如清单 14-6 所示。

`src/main.rs`

```rust
use art::PrimaryColor;
use art::mix;

fn main() {
    // --snip--
}
```

清单 14-6: 使用 art crate 重新导出项目的程序

在存在许多嵌套模块的情况下，使用 pub use 在顶层重新导出类型可以显著改善使用 crate 的人的体验。

创建有用的公共 API 结构更多是一门艺术而非科学，你可以迭代以找到最适合你用户的 API。选择 pub use 使你在内部构建 crate 时具有灵活性，并将内部结构与向用户展示的内容解耦。查看你安装的一些 crate 的代码，看看它们的内部结构是否与公共 API 不同。

## 设置 Crates.io 账户

在发布任何 crate 之前，你需要在 https://crates.io/ 上创建账户并获取 API 令牌。为此，请访问 https://crates.io/ 的主页并通过 GitHub 账户登录。（目前 GitHub 账户是必需的，但该网站未来可能支持其他创建账户的方式。）登录后，访问 https://crates.io/me/ 的账户设置并检索你的 API 密钥。然后使用你的 API 密钥运行 cargo login 命令，如下所示：

```
$ cargo login abcdefghijklmnopqrstuvwxyz012345
```

此命令将向 Cargo 提供你的 API 令牌，并将其本地存储在 ~/.cargo/credentials 中。请注意，此令牌是秘密：不要与任何人共享。如果出于任何原因你与任何人共享了它，你应该撤销它并在 https://crates.io/ 上生成一个新令牌。

## 为新 crate 添加元数据

既然你已经有了账户，假设你有一个想要发布的 crate。在发布之前，你需要通过将元数据添加到 crate 的 Cargo.toml 文件的 [package] 部分来为 crate 添加一些元数据。

你的 crate 需要一个唯一的名称。在本地开发 crate 时，你可以随意命名。但是，https://crates.io/ 上的 crate 名称按照先到先得的原则分配。一旦 crate 名称被占用，其他人就无法再发布同名的 crate。在尝试发布 crate 之前，请在网站上搜索你想要使用的名称。如果该名称已被另一个 crate 使用，你需要找到另一个名称，并编辑 [package] 部分下 Cargo.toml 文件中的 name 字段，以使用新名称进行发布，如下所示：

Cargo.toml

```
[package]
name = "guessing_game"
```

即使你选择了唯一的名称，当你此时运行 cargo publish 发布 crate 时，你会收到一个警告，然后是一个错误：

```
$ cargo publish
Updating registry 'https://github.com/rust-lang/crates.io-index'
warning: manifest has no description, license, license-file, documentation, homepage or repository.
--snip--
error: api errors: missing or missing metadata fields: description, license.
```

原因是你缺少一些关键信息：需要描述和许可证，以便人们知道你的 crate 的作用以及在什么条款下可以使用它。要纠正此错误，你需要在 Cargo.toml 文件中包含这些信息。

添加一两句话的描述，因为它将与你的 crate 一起出现在搜索结果中。对于 license 字段，你需要提供一个 **许可证标识符值**。Linux 基金会的软件包数据交换 (SPDX) 在 http://spdx.org/licenses/ 上列出了你可以用于此值的标识符。例如，要指定你使用 MIT 许可证为 crate 授权，请添加 `MIT` 标识符：

![](img/bbd319a26287a2bfc6b979b7d4f184a4_332_0.png)

```
[package]
name = "guessing_game"
license = "MIT"
```

如果你想使用 SPDX 中没有的许可证，你需要将该许可证的文本放入文件中，将文件包含在你的项目中，然后使用 `license-file` 指定该文件的名称，而不是使用 `license` 键。

关于哪种许可证适合你的项目超出了本书的范围。Rust 社区中的许多人以与 Rust 相同的方式为其项目授权，即使用 `MIT OR Apache-2.0` 的双重许可证。这种做法表明你可以用 `OR` 分隔多个许可证标识符，为你的项目指定多个许可证。

拥有唯一名称、版本、创建 crate 时 `cargo new` 添加的作者详细信息、你的描述以及许可证后，准备发布的项目的 `Cargo.toml` 文件可能如下所示：

![](img/bbd319a26287a2bfc6b979b7d4f184a4_332_1.png)

```
[package]
name = "guessing_game"
version = "0.1.0"
authors = ["Your Name <you@example.com>"]
description = "A fun game where you guess what number the computer has chosen."
license = "MIT OR Apache-2.0"
edition = "2018"

[dependencies]
```

https://doc.rust-lang.org/cargo/ 上的 Cargo 文档描述了你可以指定的其他元数据，以确保其他人能够更轻松地发现和使用你的 crate。

## 发布到 Crates.io

既然你已经创建了账户、保存了 API 令牌、为 crate 选择了名称并指定了所需的元数据，你就可以发布了！发布 crate 会将特定版本上传到 https://crates.io/ 供其他人使用。

发布 crate 时要小心，因为发布是 *永久* 的。版本永远无法被覆盖，代码也无法被删除。https://crates.io/ 的一个主要目标是充当代码的永久存档，以便所有依赖于 https://crates.io/ 中 crate 的项目的构建都能继续工作。允许删除版本将使实现该目标变得不可能。但是，你可以发布的 crate 版本数量没有限制。




再次运行 cargo publish 命令。现在应该可以成功了：

```
$ cargo publish
Updating registry `https://github.com/rust-lang/crates.io-index`
Packaging guessing_game v0.1.0 (file:///projects/guessing_game)
Verifying guessing_game v0.1.0 (file:///projects/guessing_game)
Compiling guessing_game v0.1.0
(file:///projects/guessing_game)
Finished dev [unoptimized + debuginfo] target(s) in 0.19 secs
Uploading guessing_game v0.1.0 (file:///projects/guessing_game)
```

恭喜！你现在已经将代码分享给了 Rust 社区，任何人都可以轻松地将你的 crate 添加为其项目的依赖。

## 发布现有 Crate 的新版本

当你对 crate 进行了更改并准备发布新版本时，需要修改 Cargo.toml 文件中指定的版本值并重新发布。使用 http://semver.org/ 上的语义化版本控制规则，根据你所做的更改类型来决定合适的下一个版本号。然后运行 cargo publish 上传新版本。

## 使用 cargo yank 从 Crates.io 移除版本

虽然你无法移除 crate 的先前版本，但可以阻止未来的项目将它们作为新依赖添加。当某个 crate 版本出于某种原因无法使用时，这非常有用。在这种情况下，Cargo 支持对 crate 版本执行 yank 操作。

对某个版本进行 yank 可以阻止新项目开始依赖该版本，同时允许所有已依赖该版本的现有项目继续下载和依赖该版本。本质上，yank 意味着所有带有 Cargo.lock 的项目都不会中断，任何未来生成的 Cargo.lock 文件都不会使用被 yank 的版本。

要对 crate 的某个版本执行 yank，请运行 cargo yank 并指定要 yank 的版本：

```
$ cargo yank --vers 1.0.1
```

通过在命令中添加 --undo，你也可以撤销 yank 操作，允许项目再次开始依赖某个版本：

```
$ cargo yank --vers 1.0.1 --undo
```

yank 操作不会删除任何代码。例如，yank 功能并非用于删除意外上传的密钥。如果发生这种情况，你必须立即重置这些密钥。

## Cargo 工作区

在第 12 章中，我们构建了一个包含二进制 crate 和库 crate 的包。随着项目的发展，你可能会发现库 crate 变得越来越大，并希望将包进一步拆分为多个库 crate。在这种情况下，Cargo 提供了一种称为工作区（workspaces）的功能，可以帮助管理多个同步开发的相关包。

## 创建工作区

工作区是一组共享相同 Cargo.lock 和输出目录的包。让我们使用工作区创建一个项目——我们将使用简单的代码，以便专注于工作区的结构。构建工作区有多种方式；我们将展示一种常见的方式。我们将创建一个包含一个二进制 crate 和两个库 crate 的工作区。该二进制 crate 将提供主功能，并依赖于这两个库。一个库将提供 add_one 函数，另一个库将提供 add_two 函数。这三个 crate 将属于同一个工作区。我们将先为工作区创建一个新目录：

```
$ mkdir add
$ cd add
```

接下来，在 add 目录中，我们创建将配置整个工作区的 Cargo.toml 文件。该文件不会包含 [package] 节或我们在其他 Cargo.toml 文件中见过的元数据。相反，它将以 [workspace] 节开头，这允许我们通过指定二进制 crate 的路径来将成员添加到工作区；在此示例中，该路径是 adder：

```
[workspace]
members = [
    "adder",
]
```

接下来，我们将在 add 目录中运行 cargo new 来创建 adder 二进制 crate：

```
$ cargo new adder
Created binary (application) `adder` project
```

此时，我们可以通过运行 cargo build 来构建工作区。你的 add 目录中的文件应该如下所示：

```
├── Cargo.lock
├── Cargo.toml
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

工作区在顶层具有一个 *target* 目录，用于存放编译产物；adder crate 没有自己的 *target* 目录。即使我们在 *adder* 目录内部运行 cargo build，编译产物也会最终位于 *add/target* 而不是 *add/adder/target* 中。Cargo 在工作区中这样组织 target 目录，是因为工作区中的 crate 旨在相互依赖。如果每个 crate 都有自己的 *target* 目录，那么每个 crate 都必须重新编译工作区中的其他每个 crate，以便将产物放在其自己的 *target* 目录中。通过共享一个 *target* 目录，crate 可以避免不必要的重新构建。

## 在工作区中创建第二个 crate

接下来，让我们在工作区中创建另一个成员 crate，并将其命名为 add-one。修改顶层 Cargo.toml，在 members 列表中指定 add-one 路径：

Cargo.toml

```
[workspace]
members = [
    "adder",
    "add-one",
]
```

然后生成一个名为 add-one 的新库 crate：

```
$ cargo new add-one --lib
     Created library `add-one` project
```

你的 add 目录现在应该有以下目录和文件：

```
├── Cargo.lock
├── Cargo.toml
├── add-one
│   ├── Cargo.toml
│   └── src
│       └── lib.rs
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

在 add-one/src/lib.rs 文件中，让我们添加一个 add_one 函数：

add-one/src/lib.rs

```
pub fn add_one(x: i32) -> i32 {
    x + 1
}
```

既然工作区中有了一个库 crate，我们就可以让二进制 crate adder 依赖于库 crate add-one。首先，我们需要在 adder/Cargo.toml 中添加对 add-one 的路径依赖。

`adder/Cargo.toml`

```toml
[dependencies]
add-one = { path = "../add-one" }
```

Cargo 不会假设工作区中的 crate 会相互依赖，因此我们需要明确 crate 之间的依赖关系。

接下来，让我们在 `adder` crate 中使用 `add-one` crate 的 `add_one` 函数。打开 `adder/src/main.rs` 文件，在顶部添加一行 `use` 语句，将新的 `add-one` 库 crate 引入作用域。然后修改 `main` 函数以调用 `add_one` 函数，如清单 14-7 所示。

`adder/src/main.rs`

```rust
use add_one;

fn main() {
    let num = 10;
    println!("Hello, world! {} plus one is {}!", num, add_one::add_one(num));
}
```

*清单 14-7：从 adder crate 使用 add-one 库 crate*

让我们在顶层 `add` 目录中运行 `cargo build` 来构建工作区！

```
$ cargo build
   Compiling add-one v0.1.0 (file:///projects/add/add-one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished dev [unoptimized + debuginfo] target(s) in 0.68 secs
```

要从 `add` 目录运行二进制 crate，我们需要使用 `-p` 参数和包名指定要使用的工作区中的哪个包，并配合 `cargo run`：

```
$ cargo run -p adder
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/adder`
Hello, world! 10 plus one is 11!
```

这将运行 `adder/src/main.rs` 中的代码，该代码依赖于 `add-one` crate。

## 在工作区中依赖外部 crate

请注意，工作区在顶层只有一个 `Cargo.lock` 文件，而不是在每个 crate 的目录中都有一个 `Cargo.lock`。这确保了所有 crate 都使用相同版本的所有依赖项。如果我们将 `rand` crate 添加到 `adder/Cargo.toml` 和 `add-one/Cargo.toml` 文件中，Cargo 会将两者都解析为 `rand` 的同一版本，并将其记录在同一个 `Cargo.lock` 中。让工作区中的所有 crate 都使用相同的依赖项，意味着工作区中的 crate 将始终相互兼容。让我们将 rand crate 添加到 *add-one/Cargo.toml* 文件的 `[dependencies]` 节中，以便在 add-one crate 中使用 rand crate：

`add-one/Cargo.toml`

```toml
[dependencies]

rand = "0.3.14"
```

我们现在可以将 `use rand;` 添加到 *add-one/src/lib.rs* 文件中，并在 *add* 目录中运行 `cargo build` 构建整个工作区，这将拉取并编译 rand crate：

```
$ cargo build
   Updating registry `https://github.com/rust-lang/crates.io-index`
 Downloading rand v0.3.14
   Compiling rand v0.3.14
   Compiling add-one v0.1.0 (file:///projects/add-one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished dev [unoptimized + debuginfo] target(s) in 10.18 secs
```

顶层 *Cargo.lock* 现在包含了 add-one 对 rand 依赖的信息。但是，即使 rand 在工作区的某处被使用，除非我们也将 rand 添加到其他 crate 的 *Cargo.toml* 文件中，否则无法在工作区中的其他 crate 中使用它。例如，如果我们将 `use rand;` 添加到 adder crate 的 *adder/src/main.rs* 文件中，我们会得到一个错误：

```
$ cargo build
   Compiling adder v0.1.0 (file:///projects/add/adder)
error: use of unstable library feature 'rand': use `rand` from crates.io (see issue #27703)
  --> adder/src/main.rs:1:1
   |
 1 | use rand;
   | ^^^^^^^^^
```

要修复此问题，请编辑 adder crate 的 *Cargo.toml* 文件，并指示 rand 也是该 crate 的依赖项。构建 adder crate 会将 rand 添加到 *Cargo.lock* 中 adder 的依赖项列表，但不会下载额外的 rand 副本。Cargo 已确保工作区中使用 rand crate 的每个 crate 都将使用相同的版本。在整个工作区中使用相同版本的 rand 可以节省空间，因为我们不会有多个副本，并确保工作区中的 crate 将相互兼容。

## 向工作区添加测试

作为另一项改进，让我们在 `add_one` crate 中添加对 `add_one::add_one` 函数的测试：

`add-one/src/lib.rs`

```rust
pub fn add_one(x: i32) -> i32 {
    x + 1
}
```




```
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn it_works() {
        assert_eq!(3, add_one(2));
    }
}
```

现在在顶层 add 目录中运行 cargo test：

```
$ cargo test
    Compiling add-one v0.1.0 (file:///projects/add/add-one)
    Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished dev [unoptimized + debuginfo] target(s) in 0.27 secs
     Running target/debug/deps/add_one-f02515919f77f841

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

     Running target/debug/deps/adder-f88a9fd2cc175a5e

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Doc-tests add-one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

输出的第一部分显示，`add-one` crate 中的 `it_works` 测试已通过。下一部分显示在 `adder` crate 中未找到任何测试，最后一部分显示在 `add-one` crate 中未找到任何文档测试。在结构如本工作区中运行 `cargo test` 将运行工作区中所有 crate 的测试。

我们也可以使用 `-p` 标志并指定要测试的 crate 名称，从顶层目录运行工作区中某个特定 crate 的测试：

```
$ cargo test -p add-one
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running target/debug/deps/add_one-b3235fea9156f7f4

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Doc-tests add-one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

此输出显示 cargo test 仅运行了 add-one crate 的测试，未运行 adder crate 的测试。

如果将工作区中的 crate 发布到 https://crates.io/，工作区中的每个 crate 都需要单独发布。`cargo publish` 命令没有 `--all` 标志或 `-p` 标志，因此必须切换到每个 crate 的目录，并在工作区中的每个 crate 上运行 `cargo publish` 来发布这些 crate。

作为额外练习，请以类似 `add-one` crate 的方式，向此工作区添加一个 `add-two` crate！

随着项目的增长，考虑使用工作区：理解较小的独立组件比理解一大块代码更容易。此外，如果这些 crate 经常同时更改，将它们保留在工作区中可以使它们之间的协调更加容易。

## 使用 `cargo install` 从 Crates.io 安装二进制文件

`cargo install` 命令允许你在本地安装和使用二进制 crate。这并非旨在替换系统软件包；其目的是为 Rust 开发者提供一种便捷方式，以安装其他人在 https://crates.io/ 上共享的工具。请注意，你只能安装带有二进制目标的包。*二进制目标*是如果 crate 具有 `src/main.rs` 文件或另一个指定为二进制的文件时创建的可运行程序，这与库目标不同，库目标本身不可运行，但适合包含在其他程序中。通常，crate 在 *README* 文件中会有关于该 crate 是库、二进制目标还是两者兼有的信息。

使用 `cargo install` 安装的所有二进制文件都存储在安装根目录的 *bin* 文件夹中。如果你使用 *rustup* 安装了 Rust 且没有任何自定义配置，此目录将是 `$HOME/.cargo/bin`。请确保该目录在你的 `$PATH` 中，以便运行使用 `cargo install` 安装的程序。

例如，在第 12 章中我们提到，有一个名为 `ripgrep` 的 Rust 实现的 `grep` 工具用于搜索文件。如果我们想安装 `ripgrep`，可以运行以下命令：

```
$ cargo install ripgrep
Updating registry `https://github.com/rust-lang/crates.io-index`
Downloading ripgrep v0.3.2
  -snip-
   Compiling ripgrep v0.3.2
    Finished release [optimized + debuginfo] target(s) in 97.91 secs
     Installing ~/.cargo/bin/rg
```

输出的最后一行显示已安装二进制文件的位置和名称，在 ripgrep 的情况下为 `rg`。只要安装目录在你的 `$PATH` 中（如前所述），你就可以运行 `rg --help` 并开始使用一个更快、更 Rust 风格的文件搜索工具了！

## 使用自定义命令扩展 Cargo

Cargo 的设计允许你通过新子命令扩展它，而无需修改 Cargo。如果 `$PATH` 中的二进制文件名为 `cargo-something`，你可以通过运行 `cargo something` 将其作为 Cargo 子命令来运行。运行 `cargo --list` 时也会列出此类自定义命令。能够使用 `cargo install` 安装扩展，然后像内置 Cargo 工具一样运行它们，是 Cargo 设计的一项超级便捷的优势！

## 总结

使用 Cargo 和 *https://crates.io/* 共享代码，是 Rust 生态系统对许多不同任务有用的一部分。Rust 的标准库虽小且稳定，但 crate 易于共享、使用和改进，其时间表与语言本身不同。不要害羞，在 *https://crates.io/* 上共享对你有用的代码；它很可能也会对其他人有用！

# 15

# 智能指针

![](img/bbd319a26287a2bfc6b979b7d4f184a4_342_0.png)

*指针*是一个通用概念，指包含内存地址的变量。该地址引用或“指向”其他一些数据。Rust 中最常见的指针类型是引用，你在第 4 章中学习过。引用由 & 符号表示，并借用它们指向的值。除了引用数据外，它们没有任何特殊功能。此外，它们没有任何开销，是我们最常使用的指针类型。

另一方面，*智能指针*是不仅表现得像指针，还具有额外元数据和功能的数据结构。智能指针的概念并非 Rust 所独有：智能指针起源于 C++，也存在于其他语言中。在 Rust 中，标准库中定义的不同智能指针提供了超出引用所提供的功能。本章将探讨的一个示例是 *引用计数* 智能指针类型。该指针通过跟踪所有者数量，使你能够拥有数据的多个所有者，并在没有所有者剩余时清理数据。

在 Rust 中（使用所有权和借用概念），引用与智能指针之间的另一个区别在于：引用是仅借用数据的指针；相比之下，在许多情况下，智能指针 *拥有* 它们指向的数据。

我们在本书中已经遇到过一些智能指针，例如第 8 章中的 `String` 和 `Vec<T>`，尽管当时我们没有称它们为智能指针。这两种类型都算作智能指针，因为它们拥有一些内存并允许你操作它。它们还具有元数据（例如容量）和额外功能或保证（例如 `String` 确保其数据始终是有效的 UTF-8）。

智能指针通常使用结构体实现。区分智能指针与普通结构体的特征在于，智能指针实现了 `Deref` 和 `Drop` 特性。`Deref` 特性允许智能指针结构体的实例表现得像引用一样，因此你可以编写同时适用于引用和智能指针的代码。`Drop` 特性允许你自定义智能指针实例超出作用域时运行的代码。本章将讨论这两个特性，并演示它们对智能指针的重要性。

鉴于智能指针模式是 Rust 中经常使用的通用设计模式，本章不会涵盖每个现有的智能指针。许多库都有自己的智能指针，你甚至可以编写自己的。我们将介绍标准库中最常见的智能指针：

- `Box<T>` 用于在堆上分配值
- `Rc<T>`，一种引用计数类型，支持多重所有权
- `Ref<T>` 和 `RefMut<T>`，通过 `RefCell<T>` 访问，这是一种在运行时而非编译时强制执行借用规则的类型

此外，我们将介绍 *内部可变性* 模式，其中不可变类型公开用于变更内部值的 API。我们还将讨论 *引用循环*：它们如何导致内存泄漏以及如何防止。

让我们深入了解！

### 使用 `Box<T>` 指向堆上的数据

最简单的智能指针是 *盒子*，其类型写作 `Box<T>`。盒子允许你将数据存储在堆上而不是栈上。保留在栈上的是指向堆数据的指针。请参阅第 4 章以回顾栈和堆之间的区别。





Box 没有性能开销，除了将数据存储在堆上而不是栈上之外。但它们也没有多少额外功能。你最常会在以下情况中使用它们：

- 当你有一个类型，其大小在编译时无法得知，并且你想在需要确切大小的上下文中使用该类型的值时
- 当你有大量数据并且想要转移所有权，但又要确保在这样做时数据不会被复制时
- 当你想要拥有一个值，并且只关心它是实现特定特性的类型，而不是特定类型时

我们将在“使用 Box 启用递归类型”第 314 页中演示第一种情况。在第二种情况下，转移大量数据的所有权可能需要很长时间，因为数据在栈上被反复复制。为了改善这种情况下的性能，我们可以将大量数据存储在 Box 中的堆上。然后，只有少量的指针数据在栈上被复制，而它引用的数据保持在堆上的同一位置。第三种情况被称为特性对象，第 17 章专门用一个章节（“允许不同类型值的特性对象”第 375 页）来讨论该主题。所以你在这里学到的内容，将在 17 章中再次应用！

## 使用 `Box<T>` 在堆上存储数据

在讨论 `Box<T>` 的此用例之前，我们将介绍语法以及如何与 `Box<T>` 中存储的值进行交互。

清单 15-1 展示了如何使用 Box 在堆上存储一个 `i32` 值。

```rust
// src/main.rs
fn main() {
    let b = Box::new(5);
    println!("b = {}", b);
}
```

清单 15-1: 使用 Box 在堆上存储 `i32` 值

我们定义变量 `b` 为指向值 `5` 的 `Box`，该值分配在堆上。该程序将打印 `b = 5`；在这种情况下，我们可以访问 Box 中的数据，就像这些数据在栈上一样。就像任何拥有所有权的值一样，当 Box 离开作用域时（如 `b` 在 `main` 结束时），它将被释放。释放发生在 Box（存储在栈上）和它指向的数据（存储在堆上）上。

将单个值放在堆上并不十分有用，因此你不会经常以这种方式单独使用 Box。在大多数情况下，将单个 `i32` 之类的值放在栈上（默认存储位置）更为合适。让我们看看 Box 允许我们定义哪些类型，如果没有 Box 则不允许定义。

## 使用 Box 启用递归类型

在编译时，Rust 需要知道一个类型占用多少空间。一种在编译时无法得知大小的类型是递归类型，其中一个值可以包含同一类型的另一个值。由于这种值的嵌套理论上可以无限继续，Rust 不知道递归类型的值需要多少空间。但是，Box 具有已知大小，因此通过在递归类型定义中插入 Box，你可以拥有递归类型。

让我们探讨 *cons 列表*，这是函数式编程语言中常见的数据类型，作为递归类型的示例。我们将定义的 cons 列表类型除了递归之外很简单；因此，我们将使用的示例中的概念，在你遇到涉及递归类型的更复杂情况时都会很有用。

## 关于 cons 列表的更多信息

*cons 列表* 是源自 Lisp 编程语言及其方言的数据结构。在 Lisp 中，`cons` 函数（“构造函数”的缩写）从其两个参数构造一个新对，这两个参数通常是一个单值和另一个对。这些包含对的对形成一个列表。

cons 函数的概念已进入更通用的函数式编程术语：“将 x cons 到 y 上”非正式地意味着通过将元素 x 放在新容器的开头，然后跟上容器 y 来构造一个新容器实例。

cons 列表中的每个项目包含两个元素：当前项目的值和下一个项目。列表中的最后一个项目只包含一个名为 `Nil` 的值，没有下一个项目。cons 列表是通过递归调用 `cons` 函数生成的。用于表示递归基本情况的规范名称是 `Nil`。请注意，这与第 6 章中的“null”概念不同，后者是无效或缺失的值。

虽然函数式编程语言频繁使用 cons 列表，但 cons 列表在 Rust 中并不是常用的数据结构。在 Rust 中，大多数时候当你有一个项目列表时，`Vec<T>` 是更好的选择。其他更复杂的递归数据类型在各种情况下*确实*有用，但通过从 cons 列表开始，我们可以探索 Box 如何让我们在没有太多干扰的情况下定义递归数据类型。

清单 15-2 包含 cons 列表的枚举定义。请注意，此代码目前还无法编译，因为 `List` 类型没有已知大小，我们将演示这一点。

```rust
// src/main.rs
enum List {
    Cons(i32, List),
    Nil,
}
```

清单 15-2: 尝试定义表示 i32 值 cons 列表数据结构的枚举

注意

我们在此示例中实现的 cons 列表仅持有 i32 值。我们本可以使用泛型（如在第 10 章中讨论的）来实现它，以定义可以存储任何类型值的 cons 列表类型。

使用 List 类型存储列表 1、2、3 将如清单 15-3 中的代码所示。

```rust
// src/main.rs
use crate::List::{Cons, Nil};

fn main() {
    let list = Cons(1, Cons(2, Cons(3, Nil))));
}
```

清单 15-3: 使用 List 枚举存储列表 1、2、3

第一个 Cons 值持有 1 和另一个 List 值。这个 List 值是另一个持有 2 和另一个 List 值的 Cons 值。这个 List 值是再一个持有 3 和一个 List 值的 Cons 值，该 List 值最终是 Nil，即表示列表结束的非递归变体。

如果我们尝试编译清单 15-3 中的代码，我们会得到清单 15-4 中显示的错误。

```
error[E0072]: recursive type `List` has infinite size
 --> src/main.rs:1:1
  |
1 | enum List {
  | ^^^^^^^^^^^ recursive type has infinite size
2 |     Cons(i32, List),
  |       ^^^^^^^^^^^^^ recursive without indirection
  |
  = help: insert indirection (e.g., a `Box`, `Rc`, or `&`) at some point to
make `List` representable
```

清单 15-4: 尝试定义递归枚举时遇到的错误

错误显示此类型“无限大小”。原因是我们定义了一个具有递归变体的 List：它直接持有自身的另一个值。结果，Rust 无法确定存储 List 值需要多少空间。让我们分析一下为什么会出现这个错误。首先，让我们看看 Rust 如何决定存储非递归类型的值需要多少空间。

## 计算非递归类型的大小

回顾我们在第 6 章讨论枚举定义时在清单 6-2 中定义的 Message 枚举：

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}
```

为了确定为 `Message` 值分配多少空间，Rust 会遍历每个变体，看哪个变体需要最多空间。Rust 看到 `Message::Quit` 不需要任何空间，`Message::Move` 需要足够存储两个 `i32` 值的空间，依此类推。因为只会使用一个变体，`Message` 值所需的最大空间就是存储其最大变体所需的空间。

与 Rust 尝试确定像清单 15-2 中的 `List` 枚举这样的递归类型需要多少空间时发生的情况形成对比。编译器首先查看 `Cons` 变体，它持有一个 `i32` 类型的值和一个 `List` 类型的值。因此，`Cons` 需要的空间等于 `i32` 的大小加上 `List` 的大小。为了弄清楚 `List` 类型需要多少内存，编译器查看变体，从 `Cons` 变体开始。`Cons` 变体持有一个 `i32` 类型的值和一个 `List` 类型的值，这个过程会无限继续下去，如图 15-1 所示。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_347_0.png)

## 使用 `Box<T>` 获取具有已知大小的递归类型

Rust 无法确定为递归定义的类型分配多少空间，因此编译器会给出清单 15-4 中的错误。但错误确实包含这个有用的建议：

```
= help: insert indirection (e.g., a `Box`, `Rc`, or `&`) at some point to make `List` representable
```

在这个建议中，*间接*意味着，我们不直接存储值，而是将数据结构更改为通过存储指向值的指针来间接存储该值。

因为 `Box<T>` 是一个指针，Rust 始终知道 `Box<T>` 需要多少空间：指针的大小不会根据它指向的数据量而变化。这意味着我们可以将 `Box<T>` 放在 `Cons` 变体中，而不是直接放置另一个 `List` 值。`Box<T>` 将指向堆上的下一个 `List` 值，而不是位于 `Cons` 变体内部。从概念上讲，我们仍然有一个列表，由列表“持有”其他列表组成，但此实现现在更像是将项目并排放置，而不是嵌套放置。

我们可以将清单 15-2 中 `List` 枚举的定义和清单 15-3 中 `List` 的用法更改为清单 15-5 中的代码，该代码可以编译。

```rust
// src/main.rs
enum List {
    Cons(i32, Box<List>),
    Nil,
}
```



use crate::List::{Cons, Nil};

fn main() {
    let list = Cons(1,
        Box::new(Cons(2,
            Box::new(Cons(3,
                Box::new(Nil))))));
}

示例 15-5: 使用 Box<T> 以获得已知大小的 List 定义

Cons 变体需要 i32 的大小加上存储 Box 指针数据的空间。Nil 变体不存储任何值，因此所需空间少于 Cons 变体。现在我们知道，任何 List 值都将占用 i32 的大小加上 Box 指针数据的大小。通过使用 Box，我们打破了无限的递归链，因此编译器可以计算出存储 List 值所需的大小。图 15-2 显示了 Cons 变体现在的样子。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_348_0.png)

Box 仅提供间接引用和堆分配；它们没有其他特殊功能，如我们将在其他智能指针类型中看到的那些。它们也没有这些特殊功能所带来的性能开销，因此在类似 cons 列表（间接引用是我们需要的唯一功能）的情况下很有用。我们也将在第 17 章中查看更多 Box 的用例。

Box<T> 类型是一种智能指针，因为它实现了 Deref 特性，这允许将 Box<T> 值当作引用来处理。当 Box<T> 值超出作用域时，由于 Drop 特性的实现，Box 指向的堆数据也会被清理。让我们更详细地探讨这两个特性。这些特性对于本章后面将讨论的其他智能指针类型提供的功能将更加重要。

## 使用 Deref 特性将智能指针当作常规引用来处理

实现 Deref 特性允许你自定义解引用运算符 * 的行为（与乘法或 glob 运算符相对）。通过以这种方式实现 Deref，使智能指针可以像常规引用一样被处理，你可以编写操作引用的代码，并将该代码与智能指针一起使用。

让我们先看看解引用运算符如何与常规引用一起工作。然后我们将尝试定义一个表现得像 Box<T> 这样的自定义类型，并看看为什么解引用运算符在我们新定义的类型上不像引用那样工作。我们将探讨实现 Deref 特性如何使智能指针能够以类似引用的方式工作。然后我们将看看 Rust 的解引用强制转换功能，以及它如何让我们使用引用或智能指针。

### 使用解引用运算符跟随指针到达值

常规引用是一种指针，思考指针的一种方式是将其视为指向存储在其他位置的值的箭头。在示例 15-6 中，我们创建一个指向 `i32` 值的引用，然后使用解引用运算符跟随引用到达数据。

`src/main.rs`

```rust
1 let x = 5;
2 let y = &x;

3 assert_eq!(5, x);
4 assert_eq!(5, y);
```

示例 15-6: 使用解引用运算符跟随引用到达 i32 值

变量 `x` 保存一个 `i32` 值，5 1。我们将 `y` 设置为指向 `x` 的引用 2。我们可以断言 `x` 等于 5 3。但是，如果我们想对 `y` 中的值进行断言，我们必须使用 `*` 来跟随引用到达它所指向的值（因此是 _解引用_）4。一旦我们解引用 `y`，我们就可以访问 `y` 所指向的整数值，并将其与 5 进行比较 5。

如果我们尝试改为编写 `assert_eq!(5, y);`，我们将得到这个编译错误：

```
error[E0277]: can't compare `{integer}` with `&{integer}`
 --> src/main.rs:6
 |
 6 |     assert_eq!(5, y);
   |       ^^^^^^^^^^^^^^^ no implementation for `{integer} == &{integer}`
 |
 = help: the trait `std::cmp::PartialEq<{integer}>` is not implemented for `{integer}`
```

比较数字和数字的引用是不允许的，因为它们具有不同的类型。我们必须使用解引用运算符来跟随引用到达它所指向的值。

### 将 Box<T> 当作引用使用

我们可以重写示例 15-6 中的代码，使用 `Box<T>` 而不是引用；解引用运算符将如示例 15-7 所示工作。

`src/main.rs`

```rust
fn main() {
    let x = 5;
❶   let y = Box::new(x);

    assert_eq!(5, x);
❷   assert_eq!(5, *y);
}
```

示例 15-7: 在 `Box<i32>` 上使用解引用运算符

示例 15-7 与示例 15-6 唯一的区别在于，这里我们将 `y` 设置为指向 `x` 中值的 Box 实例，而不是指向 `x` 值的引用 ❶。在最后的断言 ❷ 中，我们可以使用解引用运算符以与 `y` 为引用时相同的方式跟随 Box 的指针。接下来，我们将通过定义自己的 Box 类型来探讨 `Box<T>` 有什么特别之处，使我们能够使用解引用运算符。

### 定义我们自己的智能指针

让我们构建一个类似于标准库提供的 `Box<T>` 类型的智能指针，以体验智能指针与引用在默认行为上的不同。然后我们将看看如何添加使用解引用运算符的能力。

`Box<T>` 类型最终被定义为带有一个元素的元组结构体，因此示例 15-8 以相同的方式定义了 `MyBox<T>` 类型。我们还将定义一个与 `Box<T>` 上定义的 `new` 函数相匹配的新函数。

`src/main.rs`

```rust
❶ struct MyBox<T>(T);

impl<T> MyBox<T> {
    ❷ fn new(x: T) -> MyBox<T> {
        ❸ MyBox(x)
    }
}
```

示例 15-8: 定义 `MyBox<T>` 类型

我们定义一个名为 `MyBox` 的结构体并声明泛型参数 `T` ❶，因为我们希望我们的类型能够容纳任何类型的值。`MyBox` 类型是一个带有一个类型为 `T` 的元素的元组结构体。`MyBox::new` 函数接受一个类型为 `T` 的参数 ❷，并返回一个持有传入值的 `MyBox` 实例 ❸。

让我们尝试将示例 15-7 中的 `main` 函数添加到示例 15-8，并将其更改为使用我们定义的 `MyBox<T>` 类型，而不是 `Box<T>`。示例 15-9 中的代码无法编译，因为 Rust 不知道如何解引用 `MyBox`。

```rust
fn main() {
    let x = 5;
    let y = MyBox::new(x);

    assert_eq!(5, x);
    assert_eq!(5, *y);
}
```

示例 15-9. 尝试以与使用引用和 Box<T> 相同的方式使用 MyBox<T>

这是生成的编译错误：

```
error[E0614]: type `MyBox<{integer}>` cannot be dereferenced
  --> src/main.rs:14:19
   |
14 |     assert_eq!(5, *y);
   |                   ^
```

我们的 MyBox<T> 类型无法被解引用，因为我们没有在我们的类型上实现该能力。要启用使用 * 运算符的解引用，我们实现 Deref 特性。

### 通过实现 Deref 特性创建类似引用的类型

如第 10 章所讨论，要实现一个特性，我们需要为特性要求的方法提供实现。标准库提供的 Deref 特性要求我们实现一个名为 deref 的方法，该方法借用 self 并返回指向内部数据的引用。示例 15-10 包含要添加到 MyBox 定义的 Deref 实现。

```rust
use std::ops::Deref;

impl<T> Deref for MyBox<T> {
    type Target = T;

    fn deref(&self) -> &T {
        &self.0
    }
}
```

示例 15-10. 在 MyBox<T> 上实现 Deref

`type Target = T;` 语法为 Deref 特性定义了一个关联类型。关联类型是声明泛型参数的一种略有不同的方式，但你现在不需要担心它们；我们将在第 19 章中更详细地介绍它们。

我们用 &self.0 填充 deref 方法的主体，因此 deref 返回一个指向我们想要使用 * 运算符访问的值的引用。示例 15-9 中对 MyBox<T> 值调用 * 的 main 函数现在可以编译，断言也通过了！





没有 Deref trait，编译器只能解引用 & 引用。deref 方法赋予编译器获取任何实现 Deref 的类型的值并调用 deref 方法来获取它知道如何解引用的 & 引用的能力。

当我们在清单 15-9 中输入 *y 时，Rust 在幕后实际上运行了以下代码：

```rust
* (y.deref())
```

Rust 将 * 运算符替换为对 deref 方法的调用，然后进行普通解引用，因此我们不必考虑是否需要调用 deref 方法。这个 Rust 特性让我们编写的代码无论拥有普通引用还是实现 Deref 的类型，都能以相同的方式工作。

deref 方法返回对值的引用，并且 *(y.deref()) 括号外的普通解引用仍然是必要的，其原因是所有权系统。如果 deref 方法直接返回值而不是对值的引用，那么该值将被移出 self。在这种情况下，或者在大多数使用解引用运算符的场景中，我们都不想获取 MyBox<T> 内部值的所有权。

请注意，每次在代码中使用 * 时，* 运算符都会被替换为对 deref 方法的调用，然后再调用一次 * 运算符。由于 * 运算符的替换不会无限递归，我们最终得到的数据类型为 i32，这与清单 15-9 中 assert_eq! 中的 5 匹配。

## 与函数和方法的隐式 Deref 强制转换

Deref 强制转换是 Rust 对函数和方法参数执行的一种便利操作。Deref 强制转换将指向实现 Deref 的类型的引用转换为指向 DereF 可以将原始类型转换为的类型的引用。当我们将特定类型值的引用作为参数传递给函数或方法，而该参数类型与函数或方法定义中的参数类型不匹配时，Deref 强制转换会自动发生。一系列对 deref 方法的调用将我们提供的类型转换为参数所需的类型。

Rust 添加了 Deref 强制转换，以便编写函数和方法调用的程序员不需要添加那么多使用 & 和 * 的显式引用和解引用。Deref 强制转换特性还让我们编写更多可以同时适用于引用和智能指针的代码。

要查看 Deref 强制转换的实际效果，让我们使用在清单 15-8 中定义的 MyBox<T> 类型以及在清单 15-10 中添加的 Deref 实现。清单 15-11 显示了一个带有字符串切片参数的函数定义。

`src/main.rs`

```rust
fn hello(name: &str) {
    println!("Hello, {}!", name);
}
```

清单 15-11：带有类型为 &str 的 name 参数的 hello 函数

我们可以用字符串切片作为参数调用 hello 函数，例如 hello("Rust")。Deref 强制转换使得可以用指向 Box<String> 类型值的引用调用 hello，如清单 15-12 所示。

```rust
// src/main.rs
fn main() {
    let m = MyBox::new(String::from("Rust"));
    hello(&m);
}
```

清单 15-12：用指向 MyBox<String> 值的引用调用 hello，这之所以可行是因为 Deref 强制转换

在这里，我们使用参数 &m（即指向 MyBox<String> 值的引用）调用 hello 函数。由于我们在清单 15-10 中为 MyBox<T> 实现了 Deref trait，Rust 可以通过调用 deref 将 &MyBox<String> 转换为 &String。标准库为 String 提供了返回字符串切片的 Deref 实现，这在 Deref 的 API 文档中有说明。Rust 再次调用 deref 将 &String 转换为 &str，这与 hello 函数的定义相匹配。

如果 Rust 没有实现 Deref 强制转换，我们就必须编写清单 15-13 中的代码，而不是清单 15-12 中的代码，以便用类型为 &MyBox<String> 的值调用 hello。

```rust
// src/main.rs
fn main() {
    let m = MyBox::new(String::from("Rust"));
    hello(&(*m)[..]);
}
```

清单 15-13：如果 Rust 没有 Deref 强制转换，我们将不得不编写的代码

(*m) 将 MyBox<String> 解引用为 String。然后 & 和 [..] 获取等于整个字符串的 String 的字符串切片，以匹配 hello 的签名。没有 Deref 强制转换的代码由于涉及所有这些符号，更难以阅读、编写和理解。Deref 强制转换允许 Rust 自动为我们处理这些转换。

当为涉及的类型定义了 Deref trait 时，Rust 会分析类型并根据需要尽可能多地使用 Deref::deref 来获取与参数类型匹配的引用。需要插入 Deref::deref 的次数在编译时解析，因此利用 Deref 强制转换没有运行时开销！

## Deref 强制转换如何与可变性交互

与使用 Deref trait 重写不可变引用上的 * 运算符类似，你可以使用 DerefMut trait 重写可变引用上的 * 运算符。

Rust 在发现类型和 trait 实现的三种情况下会执行 Deref 强制转换：

- 当 `T: Deref<Target=U>` 时，从 `&T` 到 `&U`
- 当 `T: Deref<Target=U>` 时，从 `&mut T` 到 `&mut U`
- 当 `T: Deref<Target=U>` 时，从 `&mut T` 到 `&U`

前两种情况除了可变性外是相同的。第一种情况指出，如果你有一个 `&T`，并且 `T` 实现了到某个类型 `U` 的 `Deref`，你可以透明地获得一个 `&U`。第二种情况指出，相同的 Deref 强制转换也适用于可变引用。

第三种情况更棘手：Rust 还会将可变引用强制转换为不可变引用。但反过来是不可能的：不可变引用永远不会强制转换为可变引用。由于借用规则，如果你有一个可变引用，该可变引用必须是对该数据的唯一引用（否则，程序无法编译）。将一个可变引用转换为一个不可变引用永远不会违反借用规则。将不可变引用转换为可变引用要求该数据只有一个不可变引用，而借用规则不保证这一点。因此，Rust 不能假设将不可变引用转换为可变引用是可能的。

## 使用 Drop trait 在清理时运行代码

与智能指针模式相关的第二个 trait 是 Drop，它允许你自定义值即将离开作用域时发生的情况。你可以为任何类型提供 Drop trait 的实现，你指定的代码可用于释放文件或网络连接等资源。我们在智能指针的上下文中介绍 Drop，因为 Drop trait 的功能几乎总是在实现智能指针时使用。例如，`Box<T>` 自定义 `Drop` 以释放 box 指向的堆空间。

在某些语言中，程序员每次使用完智能指针的实例后都必须调用代码来释放内存或资源。如果忘记，系统可能会过载并崩溃。在 Rust 中，你可以指定某段代码在值离开作用域时运行，编译器会自动插入此代码。因此，你不需要小心地在程序中到处放置清理代码，即使某个类型的实例使用完毕，你也不会泄漏资源！

通过实现 Drop trait 来指定值离开作用域时要运行的代码。Drop trait 要求你实现一个名为 drop 的方法，该方法接受 self 的可变引用。为了查看 Rust 何时调用 drop，让我们先使用 println! 语句实现 drop。

清单 15-14 显示了一个 CustomSmartPointer 结构体，其唯一的自定义功能是当实例离开作用域时会打印 "Dropping CustomSmartPointer!"。此示例演示了 Rust 何时运行 drop 函数。

```rust
// src/main.rs
struct CustomSmartPointer {
    data: String,
}

❶ impl Drop for CustomSmartPointer {
    fn drop(&mut self) {
❷         println!("Dropping CustomSmartPointer with data `{}`!", self.data);
    }
}

fn main() {
❸     let c = CustomSmartPointer { data: String::from("my stuff") };
❹     let d = CustomSmartPointer { data: String::from("other stuff") };
❺     println!("CustomSmartPointers created.");
❻ }
```

清单 15-14：实现了 Drop trait 的 CustomSmartPointer 结构体，我们将在其中放置清理代码

Drop trait 包含在 prelude 中，因此我们不需要将其导入作用域。我们在 CustomSmartPointer ❶ 上实现了 Drop trait，并为 drop 方法提供了调用 println! ❷ 的实现。drop 函数的主体是你放置任何希望在类型实例离开作用域时运行的逻辑的地方。我们在这里打印一些文本来演示 Rust 何时会调用 drop。

在 main 中，我们创建两个 CustomSmartPointer 实例 ❸ 和 ❹，然后打印 "CustomSmartPointers created." ❺。在 main 结束处 ❻，我们的 CustomSmartPointer 实例将离开作用域，Rust 将调用我们在 drop 方法中放置的代码 ❷，打印我们的最终消息。请注意，我们不需要显式调用 drop 方法。

当我们运行此程序时，将看到以下输出：

```text
CustomSmartPointers created.
Dropping CustomSmartPointer with data `other stuff`!
Dropping CustomSmartPointer with data `my stuff`!
```

当我们的实例离开作用域时，Rust 自动为我们调用了 drop，调用了我们指定的代码。变量按创建顺序的相反顺序被丢弃，因此 d 在 c 之前被丢弃。此示例为 drop 方法的工作原理提供了直观指南；通常你会指定类型需要运行的清理代码，而不是打印消息。





## 使用 std::mem::drop 提前释放值

不幸的是，禁用自动释放功能并不简单。通常没有必要禁用释放：Drop trait 的整个目的就是自动处理。不过，偶尔你可能想要提前清理一个值。一个例子是使用管理锁的智能指针时：你可能希望强制运行释放锁的 drop 方法，以便同一作用域中的其他代码可以获取锁。Rust 不允许你手动调用 Drop trait 的 drop 方法；相反，如果你想在作用域结束前强制释放一个值，必须调用标准库提供的 std::mem::drop 函数。

如果我们尝试通过修改清单 15-14 中的 main 函数来手动调用 drop trait 的 drop 方法，如清单 15-15 所示，将会得到编译器错误。

```
fn main() {
    let c = CustomSmartPointer { data: String::from("some data") };
    println!("CustomSmartPointer created.");
    c.drop();
    println!("CustomSmartPointer dropped before the end of main.");
}
```

*清单 15-15：尝试手动调用 Drop trait 的 drop 方法以提前清理*

当我们尝试编译此代码时，将会得到这个错误：

```
error[E0040]: explicit use of destructor method
--> src/main.rs:14:7
|
14 |     c.drop();
  |       ^^^^^^ explicit destructor calls not allowed
```

此错误消息表明我们不允许显式调用 drop。错误消息使用了析构函数（destructor）一词，这是清理实例的函数的通用编程术语。析构函数类似于构造函数，后者创建实例。Rust 中的 drop 函数是一种特定的析构函数。

Rust 不允许我们显式调用 drop，因为 Rust 仍然会在 main 结束时自动对该值调用 drop。这将是一个双重释放错误，因为 Rust 会尝试清理同一个值两次。

我们无法禁用值超出作用域时自动插入的 drop，也不能显式调用 drop 方法。因此，如果我们需要强制提前清理一个值，我们使用 std::mem::drop 函数。

std::mem::drop 函数与 Drop trait 中的 drop 方法不同。我们通过将想要强制提前释放的值作为参数传递来调用它。该函数在 prelude 中，因此我们可以修改清单 15-15 中的 main 来调用 drop 函数，如清单 15-16 所示。

```rust
fn main() {
    let c = CustomSmartPointer { data: String::from("some data") };
    println!("CustomSmartPointer created.");
    drop(c);
    println!("CustomSmartPointer dropped before the end of main.");
}
```

*清单 15-16：调用 `std::mem::drop` 在值超出作用域前显式释放它*

运行此代码将打印以下内容：

```
CustomSmartPointer created.
Dropping CustomSmartPointer with data `some data`!
CustomSmartPointer dropped before the end of main.
```

文本 Dropping CustomSmartPointer with data `some data`! 会在 CustomSmartPointer created. 和 CustomSmartPointer dropped before the end of main. 文本之间打印，表明此时调用了 drop 方法代码来释放 c。

你可以以多种方式使用 Drop trait 实现中指定的代码，使清理变得方便且安全：例如，你可以使用它来创建自己的内存分配器！借助 Drop trait 和 Rust 的所有权系统，你不必记得清理，因为 Rust 会自动完成。

你也不必担心意外清理仍在使用中的值所导致的问题：确保引用始终有效的所有权系统也保证，当值不再被使用时，drop 只会被调用一次。

现在我们已经研究了 `Box<T>` 和智能指针的一些特征，让我们来看看标准库中定义的几个其他智能指针。

## Rc<T>，引用计数智能指针

在大多数情况下，所有权是明确的：你确切知道哪个变量拥有给定值。然而，存在单个值可能有多个所有者的情况。例如，在图数据结构中，多个边可能指向同一个节点，该节点在概念上由所有指向它的边拥有。除非没有边指向该节点，否则不应清理该节点。

为了支持多重所有权，Rust 有一个名为 `Rc<T>` 的类型，它是 *引用计数* 的缩写。`Rc<T>` 类型跟踪对值的引用数量，这决定了值是否仍在使用。如果对值的引用数量为零，则可以在不使任何引用失效的情况下清理该值。

将 `Rc<T>` 想象成家庭房间里的电视。当有人进入观看电视时，他们会打开它。其他人可以进房间观看电视。当最后一个人离开房间时，他们会关掉电视，因为它不再被使用。如果有人在其他人仍在观看时关掉电视，剩下的观众会哗然！

当我们想要在堆上分配一些数据供程序的多个部分读取，且无法在编译时确定哪个部分会最后使用数据时，我们使用 `Rc<T>` 类型。如果我们知道哪个部分会最后完成，我们可以简单地让该部分成为数据的所有者，编译时强制执行的正常所有权规则就会生效。

请注意，`Rc<T>` 仅用于单线程场景。当我们在第 16 章讨论并发时，将介绍如何在多线程程序中进行引用计数。

### 使用 `Rc<T>` 共享数据

让我们回到清单 15-5 中的 cons 列表示例。回顾我们之前使用 `Box<T>` 定义了它。这次，我们将创建两个共享第三个列表所有权的列表。从概念上看，这类似于图 15-3。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_358_0.png)

*图 15-3：两个列表 b 和 c 共享第三个列表 a 的所有权*

我们将创建一个包含 5 然后 10 的列表。然后我们将创建两个更多列表：以 3 开头的 b 和以 4 开头的 c。b 和 c 列表都将继续连接到第一个包含 5 和 10 的 a 列表。换句话说，两个列表都将共享第一个包含 5 和 10 的列表。

尝试使用我们的 `Box<T>` List 定义来实现此场景行不通，如清单 15-17 所示。

`src/main.rs`

```rust
enum List {
    Cons(i32, Box<List>),
    Nil,
}

use crate::List::{Cons, Nil};

fn main() {
    let a = Cons(5,
        Box::new(Cons(10,
            Box::new(Nil))));
    ❶ let b = Cons(3, Box::new(a));
    ❷ let c = Cons(4, Box::new(a));
}
```

*清单 15-17：演示不允许使用 `Box<T>` 的两个列表尝试共享第三个列表的所有权*

当我们编译此代码时，得到这个错误：

```
error[E0382]: use of moved value: `a`
  --> src/main.rs:13:30
   |
12 |     let b = Cons(3, Box::new(a));
   |                           - value moved here
13 |     let c = Cons(4, Box::new(a));
   |                           ^ value used here after move
   |
   = note: move occurs because `a` has type `List`, which does not implement
           the `Copy` trait
```

`Cons` 变体拥有它们持有的数据，因此当我们创建 `b` 列表 ❶ 时，`a` 被移动到 `b` 中，`b` 拥有 `a`。然后，当我们在创建 `c` 时再次尝试使用 `a` ❷，我们不被允许，因为 `a` 已经被移动。

我们可以将 `Cons` 的定义更改为持有引用，但那样我们就必须指定生命周期参数。通过指定生命周期参数，我们将指定列表中的每个元素都将至少与整个列表一样长寿。例如，借用检查器不会允许我们编译 `let a = Cons(10, &Nil);`，因为临时 `Nil` 值会在 `a` 能够获取其引用之前被释放。

相反，我们将更改 `List` 的定义，使用 `Rc<T>` 代替 `Box<T>`，如清单 15-18 所示。每个 `Cons` 变体现在将持有一个值和一个指向 `List` 的 `Rc<T>`。当我们创建 `b` 时，我们将克隆 `a` 持有的 `Rc<List>`，而不是获取 `a` 的所有权，从而将引用数量从一增加到二，让 `a` 和 `b` 共享该 `Rc<List>` 中数据的所有权。我们在创建 `c` 时也会克隆 `a`，将引用数量从二增加到三。每次调用 `Rc::clone` 时，对 `Rc<List>` 内数据的引用计数都会增加，除非没有引用指向它，否则数据不会被清理。

`*src/main.rs*`

```rust
enum List {
    Cons(i32, Rc<List>),
    Nil,
}

use crate::List::{Cons, Nil};
❶ use std::rc::Rc;

fn main() {
    ❶ let a = Rc::new(Cons(5, Rc::new(Cons(10, Rc::new(Nil)))));
    ❷ let b = Cons(3, Rc::clone(&a));
    ❸ let c = Cons(4, Rc::clone(&a));
}
```

*清单 15-18：使用 Rc<T> 的 List 定义*





我们需要添加一条语句来将 `Rc<T>` 引入作用域，因为它不在 prelude 中。在 main 中，我们创建包含 5 和 10 的列表并将其存储在 a 中的一个新 `Rc<List>` 中。然后我们创建 b 和 c，调用 `Rc::clone` 函数，并将 a 中 `Rc<List>` 的引用作为参数传递。

我们本可以调用 `a.clone()` 而不是 `Rc::clone(&a)`，但 Rust 的惯例是在这种情况下使用 `Rc::clone`。`Rc::clone` 的实现不会像大多数类型的 clone 实现那样对所有数据进行深拷贝。调用 `Rc::clone` 仅递增引用计数，这不需要太多时间。数据的深拷贝可能需要很长时间。通过使用 `Rc::clone` 进行引用计数，我们可以在视觉上区分深拷贝类型的克隆和增加引用计数的克隆。在查找代码中的性能问题时，我们只需考虑深拷贝克隆，可以忽略对 `Rc::clone` 的调用。

## 克隆 `Rc<T>` 会增加引用计数

让我们将工作示例更改为清单 15-18，以便我们可以看到在创建和释放对 `a` 中 `Rc<List>` 的引用时引用计数的变化。

在清单 15-19 中，我们将更改 main，使其在列表 c 周围有一个内部作用域；然后我们可以看到当 c 超出作用域时引用计数如何变化。

```rust
fn main() {
    let a = Rc::new(Cons(5, Rc::new(Cons(10, Rc::new(Nil)))));
    println!("count after creating a = {}", Rc::strong_count(&a));
    let b = Cons(3, Rc::clone(&a));
    println!("count after creating b = {}", Rc::strong_count(&a));
    {
        let c = Cons(4, Rc::clone(&a));
        println!("count after creating c = {}", Rc::strong_count(&a));
    }
    println!("count after c goes out of scope = {}", Rc::strong_count(&a));
}
```

## 清单 15-19：打印引用计数

在程序中引用计数发生变化的每个点，我们都会打印引用计数，可以通过调用 `Rc::strong_count` 函数获取。这个 `Rc<T>` 类型还有一个 `weak_count`；我们将在第 341 页的“防止引用循环：将 `Rc<T>` 转换为 `Weak<T>`”中了解 `weak_count` 的用途。

```text
count after creating a = 1
count after creating b = 2
count after creating c = 3
count after c goes out of scope = 2
```

我们可以看到，`a` 中的 `Rc<List>` 初始引用计数为 1；然后每次调用 `clone` 时，计数加 1。当 `c` 超出作用域时，计数减 1。我们不需要像调用 `Rc::clone` 来增加引用计数那样调用函数来减少引用计数；`Drop` trait 的实现会在 `Rc<T>` 值超出作用域时自动减少引用计数。

在这个示例中我们看不到的是，当 `b` 然后 `a` 在 `main` 结束时超出作用域时，计数变为 0，`Rc<List>` 此时会被完全清理。使用 `Rc<T>` 允许单个值有多个所有者，计数确保只要任何所有者仍然存在，值就保持有效。

通过不可变引用，`Rc<T>` 允许你在程序的多个部分之间共享数据仅用于读取。如果 `Rc<T>` 也允许你拥有多个可变引用，你可能会违反第 4 章讨论的借用规则之一：对同一位置的多个可变借用可能导致数据竞争和不一致。但是能够修改数据非常有用！在下一节中，我们将讨论内部可变性模式以及 `RefCell<T>` 类型，你可以将其与 `Rc<T>` 配合使用来处理这种不可变性限制。

## `RefCell<T>` 和内部可变性模式

*内部可变性* 是 Rust 中的一种设计模式，它允许你在存在对该数据的不可变引用时修改数据；通常，借用规则不允许此操作。要修改数据，该模式在数据结构内部使用 unsafe 代码来绕过 Rust 通常管理修改和借用的规则。我们尚未介绍 unsafe 代码；我们将在第 19 章中介绍。当我们可以确保借用规则在运行时会被遵循时，即使编译器无法保证这一点，我们也可以使用采用内部可变性模式的类型。涉及的 unsafe 代码随后被包装在安全 API 中，外部类型仍然是不可变的。

让我们通过查看遵循内部可变性模式的 `RefCell<T>` 类型来探索这个概念。

### 使用 `RefCell<T>` 在运行时强制执行借用规则

与 `Rc<T>` 不同，`RefCell<T>` 类型表示对其持有数据的单一所有权。那么，`RefCell<T>` 与 `Box<T>` 等类型有什么不同呢？回顾你在第 4 章中学习的借用规则：

- 在任何给定时间，你可以拥有 *以下之一*，但不能同时拥有：一个可变引用或任意数量的不可变引用。
- 引用必须始终有效。

对于引用和 `Box<T>`，借用规则的不变量在编译时强制执行。对于 `RefCell<T>`，这些不变量在 *运行时* 强制执行。对于引用，如果你违反这些规则，你会得到编译器错误。对于 `RefCell<T>`，如果你违反这些规则，你的程序会 panic 并退出。

在编译时检查借用规则的优势在于错误会在开发过程中更早被捕获，并且对运行时性能没有影响，因为所有分析都事先完成。出于这些原因，在编译时检查借用规则在大多数情况下是最佳选择，这就是 Rust 的默认行为。

在运行时检查借用规则的优势在于，这样允许某些内存安全场景，而这些场景被编译时检查所禁止。像 Rust 编译器这样的静态分析本质上是保守的。代码的一些属性通过分析代码是不可能检测到的：最著名的例子是停机问题，这超出了本书的范围，但是一个值得研究的有趣话题。

由于某些分析是不可能的，如果 Rust 编译器无法确定代码符合所有权规则，它可能会拒绝一个正确的程序；在这方面，它是保守的。如果 Rust 接受一个错误的程序，用户将无法信任 Rust 提供的保证。但是，如果 Rust 拒绝一个正确的程序，程序员会感到不便，但不会发生灾难性的事情。当你确定你的代码遵循借用规则但编译器无法理解和保证这一点时，`RefCell<T>` 类型很有用。

与 `Rc<T>` 类似，`RefCell<T>` 仅用于单线程场景，如果你尝试在多线程上下文中使用它，会得到编译时错误。我们将在第 16 章中讨论如何在多线程程序中获得 `RefCell<T>` 的功能。

以下是选择 `Box<T>`、`Rc<T>` 或 `RefCell<T>` 的原因回顾：

- `Rc<T>` 允许同一数据有多个所有者；`Box<T>` 和 `RefCell<T>` 只有一个所有者。
- `Box<T>` 允许在编译时检查的不可变或可变借用；`Rc<T>` 只允许在编译时检查的不可变借用；`RefCell<T>` 允许在运行时检查的不可变或可变借用。
- 因为 `RefCell<T>` 允许在运行时检查的可变借用，你可以在 `RefCell<T>` 是不可变的情况下修改其内部的值。

修改不可变值内部的值是 *内部可变性* 模式。让我们看看内部可变性有用的情况，并探讨它是如何实现的。

### 内部可变性：对不可变值的可变借用

借用规则的一个后果是，当你有一个不可变值时，你不能可变地借用它。例如，这段代码无法编译：

```rust
fn main() {
    let x = 5;
    let y = &mut x;
}
```

如果你尝试编译这段代码，你会得到以下错误：

```text
error[E0596]: cannot borrow immutable local variable `x` as mutable
 --> src/main.rs:3:18
  |
2 |     let x = 5;
  |         - consider changing this to `mut x`
3 |     let y = &mut x;
  |             ^ cannot borrow mutably
```

但是，存在一种情况：值在其方法中对自身进行修改，但对其他代码来说看起来是不可变的。值的方法外部的代码将无法修改该值。使用 `RefCell<T>` 是获得内部可变性能力的一种方法。但是 `RefCell<T>` 并没有完全绕过借用规则：编译器中的借用检查器允许这种内部可变性，借用规则改为在运行时检查。如果你违反规则，你会得到 `panic!` 而不是编译器错误。

让我们通过一个实际示例，了解如何使用 `RefCell<T>` 来修改不可变值，并看看为什么这很有用。

### 内部可变性的用例：模拟对象

*测试替身* 是测试期间用于替代另一种类型的类型的通用编程概念。*模拟对象* 是特定类型的测试替身，它们记录测试期间发生的情况，以便你可以断言正确的操作已发生。

Rust 不像其他语言那样具有对象的概念，Rust 也没有像某些其他语言那样在标准库中内置模拟对象功能。但是，你绝对可以创建一个结构体来实现与模拟对象相同的目的。

我们将测试的场景是：我们将创建一个库，用于跟踪值与最大值的关系，并根据当前值与最大值的接近程度发送消息。例如，此库可用于跟踪用户被允许进行的 API 调用次数的配额。

我们的库将仅提供跟踪值与最大值的接近程度以及在何时发送什么消息的功能。使用我们库的应用程序将被期望提供发送消息的机制：应用程序可以在应用程序中放置一条消息、发送电子邮件、发送短信或其他方式。库不需要知道这些细节。它只需要一个实现我们将提供的名为 `Messenger` 的 trait 的东西。清单 15-20 显示了库代码。

```rust
src/lib.rs
pub trait Messenger {
    fn send(&self, msg: &str);
}

pub struct LimitTracker<'a, T: 'a + Messenger> {
```





```rust
        messenger: &'a T,
        value: usize,
        max: usize,
    }

    impl<'a, T> LimitTracker<'a, T>
        where T: Messenger {
        pub fn new(messenger: &T, max: usize) -> LimitTracker<T> {
            LimitTracker {
                messenger,
                value: 0,
                max,
            }
        }

        ❶ pub fn set_value(&mut self, value: usize) {
            self.value = value;

            let percentage_of_max = self.value as f64 / self.max as f64;

            if percentage_of_max >= 1.0 {
                self.messenger.send("Error: You are over your quota!");
            } else if percentage_of_max >= 0.9 {
                self.messenger.send("Urgent warning: You've used up over 90% of your quota!");
            } else if percentage_of_max >= 0.75 {
                self.messenger.send("Warning: You've used up over 75% of your quota!");
            }
        }
    }
```

*Listing 15-20: 一个用于跟踪值与最大值接近程度并在值达到特定级别时发出警告的库*

这段代码的一个重要部分是，Messenger trait 具有一个名为 send 的方法，它接受 self 的不可变引用和消息文本 ❶。这是我们的模拟对象需要具备的接口。另一个重要部分是，我们想要测试 LimitTracker 上 set_value 方法的行为 ❷。我们可以更改传入 value 参数的内容，但 set_value 不会返回任何东西供我们进行断言。我们想要能够说，如果我们用实现了 Messenger trait 的某个东西和特定的 max 值创建一个 LimitTracker，当我们为 value 传入不同的数字时，messenger 会被告知发送适当的消息。

我们需要一个模拟对象，当我们调用 send 时，它不发送电子邮件或短信，而只是跟踪它被告知要发送的消息。我们可以创建模拟对象的新实例，创建使用模拟对象的 LimitTracker，在 LimitTracker 上调用 set_value 方法，然后检查模拟对象是否包含我们期望的消息。Listing 15-21 展示了尝试实现这样一个模拟对象，但借用检查器不允许。

```rust
#[cfg(test)]
mod tests {
    use super::*;

    ❶ struct MockMessenger {
        ❷ sent_messages: Vec<String>,
    }

    impl MockMessenger {
        ❸ fn new() -> MockMessenger {
            MockMessenger { sent_messages: vec![] }
        }
    }

    ❹ impl Messenger for MockMessenger {
        fn send(&self, message: &str) {
            ❺ self.sent_messages.push(String::from(message));
        }
    }

    #[test]
    ❻ fn it_sends_an_over_75_percent_warning_message() {
        let mock_messenger = MockMessenger::new();
        let mut limit_tracker = LimitTracker::new(&mock_messenger, 100);

        limit_tracker.set_value(80);

        assert_eq!(mock_messenger.sent_messages.len(), 1);
    }
}
```

*Listing 15-21: 尝试实现借用检查器不允许的 MockMessenger*

这段测试代码定义了一个 MockMessenger 结构体 ❶，它具有一个 sent_messages 字段，其中包含 String 值的 Vec ❷，用于跟踪它被告知要发送的消息。我们还定义了一个关联函数 new ❸，以便创建以空消息列表开始的新 MockMessenger 值。然后我们为 MockMessenger 实现 Messenger trait ❹，以便可以将 MockMessenger 传递给 LimitTracker。在 send 方法的定义中 ❺，我们将作为参数传入的消息存储在 MockMessenger 的 sent_messages 列表中。

在测试中，我们测试当 LimitTracker 被告知将值设置为超过 max 值 75% 的内容时会发生什么 ❻。首先，我们创建一个新的 MockMessenger，它将以空消息列表开始。然后我们创建一个新的 LimitTracker，并给它一个指向新 MockMessenger 的引用和一个 100 的 max 值。我们在 LimitTracker 上调用 set_value 方法，值为 80，这超过了 100 的 75%。然后我们断言 MockMessenger 跟踪的消息列表现在应该包含一条消息。

但是，这个测试有一个问题，如下所示：

```
error[E0596]: cannot borrow immutable field `self.sent_messages` as mutable
  --> src/lib.rs:52:13

51 |        fn send(&self, message: &str) {
   |           ---- in method via here to make mutable
52 |            self.sent_messages.push(String::from(message));
   |            ^^^^^^^^^^^^^^^^^^^^ cannot mutably borrow immutable field
```

我们无法修改 MockMessenger 来跟踪消息，因为 send 方法接受 self 的不可变引用。我们也不能采用错误文本中的建议使用 `&mut self` 代替，因为那样 send 的签名将与 Messenger trait 定义中的签名不匹配（欢迎尝试并查看你会得到什么错误消息）。

这是内部可变性可以提供帮助的情况！我们将把 sent_messages 存储在 RefCell<T> 中，然后 send 消息将能够修改 sent_messages 以存储我们看到的消息。Listing 15-22 展示了这看起来是什么样子。

```
src/lib.rs
# [cfg (test)]
mod tests {
use super::*;
use std::cell::RefCell;

struct MockMessenger {
sent_messages: RefCell<Vec<String>>,
}

impl MockMessenger {
fn new() -> MockMessenger {
MockMessenger { sent_messages: RefCell::new(vec![]) }
}
}

impl Messenger for MockMessenger {
fn send(&self, message: &str) {
self.sent_messages.borrow_mut().push(String::from(message));
}
}

# [test]
fn it_sends_an_over_75_percent_warning_message() {
// --snip--
assert_eq!(mock_messenger.sent_messages.borrow().len(), 1);
}
```

*Listing 15-22. 使用 `RefCell<T>` 在外部值被视为不可变时改变内部值*

`sent_messages` 字段现在的类型是 `RefCell<Vec<String>>` ❶，而不是 `Vec<String>`。在 new 函数中，我们在空 vector 周围创建一个新的 `RefCell<Vec<String>>` 实例 ❷。

对于 `send` 方法的实现，第一个参数仍然是对 `self` 的不可变借用，这与 trait 定义匹配。我们在 `self.sent_messages` 中的 `RefCell<Vec<String>>` 上调用 `borrow_mut` ❸，以获取 `RefCell<Vec<String>>` 内部值（即 vector）的可变引用。然后我们可以在 vector 的可变引用上调用 `push`，以跟踪测试期间发送的消息。

我们需要做的最后更改是在断言中：要查看内部 vector 中有多少项，我们在 `RefCell<Vec<String>>` 上调用 `borrow` 以获取 vector 的不可变引用 ❹。

现在你已经了解了如何使用 `RefCell<T>`，让我们深入了解它的工作原理！

## 使用 `RefCell<T>` 在运行时跟踪借用

在创建不可变和可变引用时，我们分别使用 `&` 和 `&mut` 语法。使用 `RefCell<T>` 时，我们使用 `borrow` 和 `borrow_mut` 方法，它们属于 `RefCell<T>` 的安全 API。`borrow` 方法返回智能指针类型 `Ref<T>`，而 `borrow_mut` 返回智能指针类型 `RefMut<T>`。这两种类型都实现了 `Deref`，因此我们可以将它们视为常规引用。

`RefCell<T>` 跟踪当前有多少个 `Ref<T>` 和 `RefMut<T>` 智能指针处于活动状态。每次调用 `borrow` 时，`RefCell<T>` 都会增加活动不可变借用的计数。当 `Ref<T>` 值超出作用域时，活动不可变借用的计数会减一。就像编译时借用规则一样，`RefCell<T>` 允许我们在任意时刻拥有多个不可变借用或一个可变借用。

如果我们试图违反这些规则，与使用引用时会得到编译器错误不同，`RefCell<T>` 的实现将在运行时 panic。Listing 15-23 展示了对 Listing 15-22 中 `send` 实现的修改。我们故意尝试在同一作用域中创建两个活动的可变借用，以说明 `RefCell<T>` 会在运行时阻止我们这样做。

```rust
// src/lib.rs
impl Messenger for MockMessenger {
    fn send(&self, message: &str) {
        let mut one_borrow = self.sent_messages.borrow_mut();
        let mut two_borrow = self.sent_messages.borrow_mut();

        one_borrow.push(String::from(message));
        two_borrow.push(String::from(message));
    }
}
```

*Listing 15-23: 在同一作用域中创建两个可变引用以查看 `RefCell<T>` 将如何 panic*





我们创建一个变量 `one_borrow` 用于从 `borrow_mut` 返回的 `RefMut<...>` 智能指针。然后我们以同样的方式在变量 `two_borrow` 中创建另一个可变借用。这会在同一作用域中创建两个可变引用，这是不允许的。当我们为库运行测试时，清单 15-23 中的代码将在没有任何错误的情况下编译，但测试会失败：

```
--- tests::it_sends_an_over_75_percent_warning_message stdout ---
thread 'tests::it_sends_an_over_75_percent_warning_message' panicked at 'already borrowed: BorrowMutError', src/libcore/result.rs:906:4
note: run with 'RUST_BACKTRACE=1' for a backtrace.
```

注意，代码因消息 "已借用: `BorrowMutError`" 而 panic。这就是 `RefCell<...>` 在运行时处理借用规则违规的方式。

在运行时而非编译时捕获借用错误意味着你会在开发过程的更晚阶段才发现代码中的错误，甚至可能要等到代码部署到生产环境后才发现。此外，由于在运行时而非编译时跟踪借用，你的代码会产生少量的运行时性能开销。但是，使用 `RefCell<...>` 使得可以编写一个模拟对象，该对象可以在仅允许不可变值的上下文中使用时修改自身以跟踪其所见的消息。尽管存在权衡，你仍可以使用 `RefCell<...>` 来获得比常规引用提供的更多功能。

## 通过组合 `Rc<T>` 和 `RefCell<T>` 拥有可变数据的多个所有者

使用 `RefCell<T>` 的常见方式是将其与 `Rc<T>` 结合使用。请回顾，`Rc<T>` 允许你对某些数据拥有多个所有者，但它只对该数据提供不可变访问。如果你有一个持有 `RefCell<T>` 的 `Rc<T>`，你可以获得一个既可以有多个所有者 *且* 可以被修改的值！

例如，请回顾清单 15-18 中的 cons 列表示例，我们在其中使用 `Rc<T>` 来允许多个列表共享对另一个列表的所有权。由于 `Rc<T>` 仅持有不可变值，一旦创建了列表，我们就无法更改列表中的任何值。让我们添加 `RefCell<T>` 以获得更改列表中值的能力。清单 15-24 显示，通过在 `Cons` 定义中使用 `RefCell<T>`，我们可以修改所有列表中存储的值。

```
#[derive(Debug)]
enum List {
    Cons(Rc<RefCell<i32>>, Rc<List>),
    Nil,
}

use crate::List::{Cons, Nil};
use std::rc::Rc;
use std::cell::RefCell;

fn main() {
    let value = Rc::new(RefCell::new(5));

    let a = Rc::new(Cons(Rc::clone(&value), Rc::new(Nil)));
    let b = Cons(Rc::new(RefCell::new(6)), Rc::clone(&a));
    let c = Cons(Rc::new(RefCell::new(10)), Rc::clone(&a));

    *value.borrow_mut() += 10;

    println!("a after = {:?}", a);
    println!("b after = {:?}", b);
    println!("c after = {:?}", c);
}
```

清单 15-24：使用 `Rc<RefCell<i32>>` 创建一个我们可以修改的列表

我们创建一个 `Rc<RefCell<i32>>` 的实例并将其存储在名为 `value` 的变量 **1** 中，以便稍后可以直接访问它。然后我们在 `a` 中创建一个带有 `Cons` 变体的列表，该变体持有 `value` **2**。我们需要克隆 `value`，以便 `a` 和 `value` 都拥有内部 **5** 值的所有权，而不是将所有权从 `value` 转移到 `a` 或从 `value` 进行借用。

我们将列表 `a` 包装在 `Rc<T>` 中，这样当我们创建列表 `b` 和 `c` 时，它们都可以引用 `a`，这正是我们在清单 15-18 中所做的。

在 `a`、`b` 和 `c` 中创建列表后，我们向 `value` **3** 中的值添加 10。我们通过在 `value` 上调用 `borrow_mut` 来实现这一点，它使用我们在第 5 章中讨论的自动解引用功能（参见第 94 页的“-> 运算符在哪里？”）将 `Rc<T>` 解引用为内部 `RefCell<T>` 值。`borrow_mut` 方法返回一个 `RefMut<T>` 智能指针，我们对其使用解引用运算符并更改内部值。

当我们打印 `a`、`b` 和 `c` 时，可以看到它们都具有修改后的值 15 而不是 5：

```
a after = Cons(RefCell { value: 15 }, Nil)
b after = Cons(RefCell { value: 6 }, Cons(RefCell { value: 15 }, Nil))
c after = Cons(RefCell { value: 10 }, Cons(RefCell { value: 15 }, Nil))
```

这个技术非常巧妙！通过使用 `RefCell<T>`，我们有一个外部不可变的 `List` 值。但是，我们可以使用 `RefCell<T>` 上提供对其内部可变性访问的方法，以便在需要时修改我们的数据。运行时的借用规则检查保护我们免受数据竞争，有时为了这种数据结构的灵活性，牺牲一点速度是值得的。

标准库中还有其他提供内部可变性的类型，例如 `Cell<T>`，它类似，只不过不是向内部值提供引用，而是将值复制进出 `Cell<T>`。还有 `Mutex<T>`，它提供了跨线程使用安全的内部可变性；我们将在第 16 章讨论其用法。有关这些类型之间差异的更多详细信息，请查看标准库文档。

## 引用循环可能导致内存泄漏

Rust 的内存安全保证使得意外创建永远不会被清理的内存（即内存泄漏）变得困难，但并非不可能。完全防止内存泄漏并不像在编译时禁止数据竞争那样是 Rust 的保证之一，这意味着在 Rust 中内存泄漏是内存安全的。我们可以看到，Rust 通过使用 `Rc<T>` 和 `RefCell<T>` 允许内存泄漏：可以创建项目之间循环引用的引用。这会导致内存泄漏，因为循环中每个项目的引用计数永远不会达到 0，值也永远不会被丢弃。

### 创建引用循环

让我们看看引用循环是如何发生的以及如何防止它，从清单 15-25 中的 `List` 枚举定义和 `tail` 方法开始。

```
src/main.rs

use std::rc::Rc;
use std::cell::RefCell;
use crate::List::{Cons, Nil};

#[derive(Debug)]
enum List {
    Cons(i32, RefCell<Rc<List>>),
    Nil,
}

impl List {
    fn tail(&self) -> Option<&RefCell<Rc<List>>> {
        match self {
            Cons(_, item) => Some(item),
            Nil => None,
        }
    }
}
```

清单 15-25. 一个持有 `RefCell<T>` 的 cons 列表定义，以便我们可以修改 `Cons` 变体所引用的内容

我们使用的是清单 15-5 中 `List` 定义的另一种变体。`Cons` 变体中的第二个元素现在是 `RefCell<Rc<List>>`，这意味着我们不是像在清单 15-24 中那样修改 `i32` 值，而是想要修改 `Cons` 变体所指向的 `List` 值。我们还添加了一个 `tail` 方法，以便在拥有 `Cons` 变体时方便地访问第二个项目。

在清单 15-26 中，我们添加了一个使用清单 15-25 中定义的 `main` 函数。这段代码在 `a` 中创建一个列表，在 `b` 中创建一个指向 `a` 中列表的列表。然后它修改 `a` 中的列表以指向 `b`，从而创建一个引用循环。沿途有一些 `println!` 语句来显示在此过程的各个点上的引用计数。

```
src/main.rs
fn main() {
    let a = Rc::new(Cons(5, RefCell::new(Rc::new(Nil))));
    
    println!("a initial rc count = {}", Rc::strong_count(&a));
    println!("a next item = {:?}", a.tail());

    let b = Rc::new(Cons(10, RefCell::new(Rc::clone(&a))));
    
    println!("a rc count after b creation = {}", Rc::strong_count(&a));
    println!("b initial rc count = {}", Rc::strong_count(&b));
    println!("b next item = {:?}", b.tail());

    if let Some(link) = a.tail() {
        *link.borrow_mut() = Rc::clone(&b);
    }
    
    println!("b rc count after changing a = {}", Rc::strong_count(&b));
    println!("a rc count after changing a = {}", Rc::strong_count(&a));

    // Uncomment the next line to see that we have a cycle;
    // it will overflow the stack.
    // println!("a next item = {:?}", a.tail());
}
```

> *清单 15-26：创建两个相互指向的 List 值的引用循环*

我们在变量 `a` 中创建一个持有初始列表为 `5, Nil` 的 `List` 值的 `Rc<Cons>` 实例。然后我们在变量 `b` 中创建另一个持有 `List` 值的 `Rc<Cons>` 实例，它包含值 `10` 并指向 `a` 中的列表。

我们修改 `a` 使其指向 `b` 而不是 `Nil`，从而创建一个循环。我们通过使用 `tail` 方法获取对 `a` 中 `RefCell<Rc<Cons>>` 的引用，并将其放入变量 `link` 中。然后我们在 `RefCell<Rc<Cons>>` 上使用 `borrow_mut` 方法，将内部值从持有 `Nil` 值的 `Rc<Cons>` 更改为 `b` 中的 `Rc<Cons>`。

当我们运行这段代码，暂时保留最后一行 `println!` 被注释掉时，我们将得到以下输出：

```
a initial rc count = 1
a next item = Some(RefCell { value: Nil })
a rc count after b creation = 2
b initial rc count = 1
b next item = Some(RefCell { value: Cons(5, RefCell { value: Nil }) })
b rc count after changing a = 2
a rc count after changing a = 2
```

在我们将 `a` 中的列表更改为指向 `b` 之后，`a` 和 `b` 中 `Rc<Cons>` 实例的引用计数都是 2。在 `main` 结束时，Rust 会先尝试丢弃 `b`，这会将 `b` 中 `Rc<Cons>` 实例的计数减少 1。但是，因为 `a` 仍然引用了原来在 `b` 中的那个 `Rc<Cons>`，该 `Rc<Cons>` 的计数为 1 而不是 0，因此 `Rc<Cons>` 在堆上的内存不会被丢弃。内存将就那样留在那里，计数为


为 1，永远。为了可视化这个引用循环，我们在图 15-4 中创建了该图。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_372_0.png)

如果取消最后一行 `println!` 的注释并运行程序，Rust 将尝试打印这个循环，a 指向 b，b 指向 a，如此循环直到栈溢出。

在这种情况下，创建引用循环后程序立即结束。这个循环的后果并不严重。但是，如果一个更复杂的程序在循环中分配了大量内存并长期持有它，该程序将使用比所需更多的内存，并可能使系统不堪重负，导致可用内存耗尽。

创建引用循环并不容易，但也并非不可能。如果你拥有包含 `Rc<T>` 值的 `RefCell<T>` 值，或类似的具有内部可变性和引用计数的类型嵌套组合，你必须确保不创建循环：你不能依赖 Rust 来捕获它们。创建引用循环将是你程序中的一个逻辑错误，你应该使用自动化测试、代码审查和其他软件开发实践来尽量减少这种情况。

避免引用循环的另一种方法是重新组织数据结构，使一些引用表示所有权，而另一些引用不表示所有权。结果是，你可以拥有由一些所有权关系和一些非所有权关系组成的循环，并且只有所有权关系会影响值是否可以被丢弃。在清单 15-25 中，我们始终希望 `Cons` 变体拥有其列表，因此无法重新组织数据结构。让我们看一个使用由父节点和子节点组成的图的示例，以了解何时使用非所有权关系是防止引用循环的适当方式。

## 防止引用循环：将 `Rc<T>` 转换为 `Weak<T>`

到目前为止，我们已经演示了调用 `Rc::clone` 会增加 `Rc<T>` 实例的 `strong_count`，并且只有当 `Rc<T>` 实例的 `strong_count` 为 0 时才会清理它。你也可以通过调用 `Rc::downgrade` 并传递 `Rc<T>` 的引用来在 `Rc<T>` 实例内创建对值的弱引用。当你调用 `Rc::downgrade` 时，你会得到类型为 `Weak<T>` 的智能指针。调用 `Rc::downgrade` 不是将 `Rc<T>` 实例中的 `strong_count` 增加 1，而是将 `weak_count` 增加 1。`Rc<T>` 类型使用 `weak_count` 来跟踪存在多少个 `Weak<T>` 引用，类似于 `strong_count`。区别在于 `weak_count` 不需要为 0，`Rc<T>` 实例才会被清理。

强引用是共享 `Rc<T>` 实例所有权的方式。弱引用不表示所有权关系。它们不会导致引用循环，因为任何涉及弱引用的循环都会在涉及值的强引用计数为 0 时被打破。

因为 `Weak<T>` 引用的值可能已被丢弃，所以要对 `Weak<T>` 指向的值做任何操作，你必须确保该值仍然存在。方法是对 `Weak<T>` 实例调用 `upgrade` 方法，它将返回一个 `Option<Rc<T>>`。如果 `Rc<T>` 值尚未被丢弃，你会得到 `Some` 结果；如果 `Rc<T>` 值已被丢弃，你会得到 `None` 结果。因为 `upgrade` 返回 `Option<T>`，Rust 将确保处理 `Some` 情况和 `None` 情况，且不会出现无效指针。

举例来说，我们将不再使用只知道下一项的列表，而是创建一棵树，其项既知道子项 *也* 知道父项。

### 创建树数据结构：带有子节点的节点

首先，我们将构建一棵知道其子节点的树。我们将创建一个名为 `Node` 的结构体，它持有自己的 `i32` 值以及对其子节点 `Node` 值的引用：

```rust filename=src/main.rs
use std::rc::Rc;
use std::cell::RefCell;

#[derive(Debug)]
struct Node {
    value: i32,
    children: RefCell<Vec<Rc<RefCell<Node>>>>,
}
```

我们希望 `Node` 拥有其子节点，并希望与变量共享该所有权，以便可以直接访问树中的每个 `Node`。为此，我们将 `Vec<T>` 的项定义为 `Rc<Node>` 类型的值。我们还希望修改哪些节点是另一个节点的子节点，因此在子节点中的 `Vec<Rc<Node>>` 外部有一个 `RefCell<T>`。

接下来，我们将使用结构体定义创建一个名为 `leaf`、值为 `3` 且没有子节点的 `Node` 实例，以及另一个名为 `branch`、值为 `5` 且以 `leaf` 作为其子节点之一的实例，如清单 15-27 所示。

```rust filename=src/main.rs
fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        children: RefCell::new(vec![]),
    });

    let branch = Rc::new(Node {
        value: 5,
        children: RefCell::new(vec![Rc::clone(&leaf)]),
    });
}
```

> 清单 15-27. 创建没有子节点的叶节点和带有 leaf 作为其子节点之一的分支节点

我们克隆 `leaf` 中的 `Rc<Node>` 并将其存储在 `branch` 中，这意味着 `leaf` 中的 `Node` 现在有两个所有者：`leaf` 和 `branch`。我们可以通过 `branch.children` 从 `branch` 到达 `leaf`，但无法从 `leaf` 到达 `branch`。原因是 `leaf` 没有指向 `branch` 的引用，不知道它们有关联。我们希望 `leaf` 知道 `branch` 是其父节点。我们将在下一部分这样做。

### 添加从子节点到父节点的引用

为了让子节点知道其父节点，我们需要在 `Node` 结构体定义中添加一个 parent 字段。难点在于决定 parent 的类型应该是什么。我们知道它不能包含 `Rc<T>`，因为这会创建一个引用循环：`leaf.parent` 指向 branch，而 `branch.children` 指向 leaf，这会导致它们的 `strong_count` 值永远不会为 0。

换一种方式思考关系，父节点应该拥有其子节点：如果父节点被丢弃，其子节点也应该被丢弃。但是，子节点不应该拥有其父节点：如果我们丢弃子节点，父节点仍应存在。这是弱引用的用武之地！

因此，我们不使用 `Rc<T>`，而是让 `parent` 的类型使用 `Weak<T>`，具体来说是 `RefCell<Weak<Node>>`。现在我们的 `Node` 结构体定义如下：

```rust filename=src/main.rs
use std::rc::{Rc, Weak};
use std::cell::RefCell;

#[derive(Debug)]
struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,
    children: RefCell<Vec<Rc<Node>>>,
}
```

节点将能够引用其父节点，但不拥有其父节点。在清单 15-28 中，我们更新 `main` 以使用这个新定义，这样叶节点就有办法引用其父节点 `branch`。

```rust filename=src/main.rs
fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        ① parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });

    ② println!("leaf parent = {:?}", leaf.parent.borrow().upgrade());

    let branch = Rc::new(Node {
        value: 5,
        ③ parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![Rc::clone(&leaf)]),
    });

    ④ *leaf.parent.borrow_mut() = Rc::downgrade(&branch);

    ⑤ println!("leaf parent = {:?}", leaf.parent.borrow().upgrade());
}
```

> *清单 15-28：带有指向其父节点 `branch` 的弱引用的叶节点*

创建叶节点与清单 15-27 中创建叶节点的方式类似，除了 parent 字段：leaf 开始时没有父节点，因此我们创建一个新的空 `Weak<Node>` 引用实例 ①。

此时，当我们尝试使用 upgrade 方法获取 `leaf` 的父节点引用时，会得到一个 None 值。我们在第一个 `println!` 语句 **3** 的输出中看到了这一点：

```
leaf parent = None
```

当我们创建 `branch` 节点时，它的 `parent` 字段中也会有一个新的 `Weak<Node>` 引用 **3**，因为 `branch` 没有父节点。我们仍然将 `leaf` 作为 `branch` 的子节点之一。一旦在 `branch` 中有了 `Node` 实例，我们就可以修改 `leaf` 以给它一个指向其父节点的 `Weak<Node>` 引用 **3**。我们在 `leaf` 的 `parent` 字段中的 `RefCell<Weak<Node>>` 上使用 `borrow_mut` 方法，然后使用 `Rc::downgrade` 函数从 `branch` 中的 `Rc<Node>` 创建一个指向 `branch` 的 `Weak<Node>` 引用。

当我们再次打印 `leaf` 的父节点 **5** 时，这次我们会得到一个包含 `branch` 的 Some 变体：现在 `leaf` 可以访问其父节点了！当我们打印 `leaf` 时，我们也避免了最终导致栈溢出的循环，就像在清单 15-26 中那样；`Weak<Node>` 引用被打印为 `(Weak)`：

```
leaf parent = Some(Node { value: 5, parent: RefCell { value: (Weak) }, children: RefCell { value: [Node { value: 3, parent: RefCell { value: (Weak) }, children: RefCell { value: [] } } ] } })
```

没有无限输出表明这段代码没有创建引用循环。我们还可以通过查看调用 `Rc::strong_count` 和 `Rc::weak_count` 得到的值来判断这一点。

### 可视化 strong_count 和 weak_count 的变化

让我们通过创建一个新的内部作用域并将 `branch` 的创建移入该作用域，来查看 `Rc<Node>` 实例的 `strong_count` 和 `weak_count` 值如何变化。这样做，我们可以看到 `branch` 被创建并在超出作用域时被丢弃时会发生什么。修改内容如清单 15-29 所示。

```rust filename=src/main.rs
fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });

    **3** println!(
        "leaf strong = {}, weak = {}",
        Rc::strong_count(&leaf),
        Rc::weak_count(&leaf),
    );

    **4** {
        let branch = Rc::new(Node {
            value: 5,
            parent: RefCell::new(Weak::new()),
```



```
children: RefCell::new(vec![Rc::clone(&leaf)]),
});
*leaf.parent.borrow_mut() = Rc::downgrade(&branch);
① println!(
    "branch strong = {}, weak = {}",
    Rc::strong_count(&branch),
    Rc::weak_count(&branch),
);
② println!(
    "leaf strong = {}, weak = {}",
    Rc::strong_count(&leaf),
    Rc::weak_count(&leaf),
);
③ })
④ println!("leaf parent = {:?}", leaf.parent.borrow().upgrade());
⑤ println!(
    "leaf strong = {}, weak = {}",
    Rc::strong_count(&leaf),
    Rc::weak_count(&leaf),
);
}
```

# 清单 15-29：在内部作用域中创建分支并检查强引用和弱引用计数

创建 leaf 后，其 Rc<Node> 的强引用计数为 1，弱引用计数为 0。在 ① 处，我们创建 branch 并将其与 leaf 关联，此时当我们打印计数 ② 时，branch 中的 Rc<Node> 将具有强引用计数 1 和弱引用计数 1（leaf.parent 通过 Weak<Node> 指向 branch）。当我们在 leaf 中打印计数 ③ 时，我们会看到它的强引用计数为 2，因为 branch 现在在 branch.children 中存储了 leaf 的 Rc<Node> 的一个克隆，但弱引用计数仍为 0。

当内部作用域结束 ④ 时，branch 离开作用域，Rc<Node> 的强引用计数减少到 0，因此其 Node 被丢弃。来自 leaf.parent 的弱引用计数 1 不会影响 Node 是否被丢弃，因此我们不会出现内存泄漏！

如果我们在作用域结束后尝试访问 leaf 的父节点，我们会再次得到 None ⑤。在程序结束时 ⑥，leaf 中的 Rc<Node> 具有强引用计数 1 和弱引用计数 0，因为变量 leaf 现在再次是对 Rc<Node> 的唯一引用。

管理计数和值丢弃的所有逻辑都内置于 Rc<T> 和 Weak<T> 及其 Drop trait 的实现中。通过在 Node 的定义中指定从子节点到父节点的关系应为 Weak<T> 引用，您可以让父节点指向子节点，反之亦然，而不会创建引用循环和内存泄漏。

## 摘要

本章介绍了如何使用智能指针来做出与 Rust 对常规引用的默认行为不同的保证和权衡。`Box<T>` 类型具有已知大小，并指向分配在堆上的数据。`Rc<T>` 类型跟踪堆上数据的引用数量，以便数据可以有多个所有者。`RefCell<T>` 类型具有内部可变性，当我们需要一个不可变类型但需要更改该类型的内部值时，可以使用它；它还在运行时而非编译时强制执行借用规则。

还讨论了 `Deref` 和 `Drop` trait，它们使智能指针的许多功能成为可能。我们探讨了可能导致内存泄漏的引用循环以及如何使用 `Weak<T>` 来防止它们。

如果本章激发了您的兴趣，并且您想实现自己的智能指针，请查看 *The Rustonomicon* 以获取更多信息：[https://doc.rust-lang.org/stable/nomicon/](https://doc.rust-lang.org/stable/nomicon/)

接下来，我们将讨论 Rust 中的并发。您甚至将了解一些新的智能指针。

# 16

# 无畏并发

![](img/bbd319a26287a2bfc6b979b7d4f184a4_378_0.png)

安全高效地处理并发编程是 Rust 的另一大主要目标。并发编程（程序的不同部分独立执行）和并行编程（程序的不同部分同时执行）正变得越来越重要，因为越来越多的计算机利用其多处理器。历史上，在这些情境下的编程一直困难且容易出错：Rust 希望改变这一现状。

最初，Rust 团队认为确保内存安全和防止并发问题是两个需要用不同方法解决的独立挑战。随着时间的推移，团队发现所有权和类型系统是一组强大的工具，可帮助管理内存安全和并发问题！通过利用所有权和类型检查，许多并发错误在 Rust 中是编译时错误，而非运行时错误。因此，与其让你花费大量时间去重现运行时并发错误发生的精确情况，不如让错误代码拒绝编译并呈现解释问题的错误。结果，你可以在编写代码时修复它，而不是在代码可能已部署到生产环境后才修复。我们将 Rust 的这一方面昵称为“无畏并发”。无畏并发让你能够编写没有微妙错误且易于重构而不会引入新错误的代码。

> **注意**  
> 为求简单，我们将许多问题称为并发，而非更精确地说并发和/或并行。如果本书是关于并发和/或并行的，我们会更具体。在本章中，每当我们使用“并发”时，请在脑海中将其替换为并发和/或并行。

许多语言对其提供的处理并发问题的解决方案持教条态度。例如，Erlang 为消息传递并发提供了优雅的功能，但在线程间共享状态方面只有晦涩的方式。仅支持可能解决方案的一个子集是高级语言的合理策略，因为高级语言承诺通过放弃一些控制来换取抽象，从而获得好处。然而，低级语言被期望在任何给定情况下提供性能最佳的解决方案，并且对硬件的抽象更少。因此，Rust 提供了各种工具，以适合您的情况和要求的方式对问题进行建模。

本章将涵盖以下主题：

- 如何创建线程以同时运行多段代码
- 消息传递并发，其中通道在线程之间发送消息
- 共享状态并发，其中多个线程可以访问某些数据
- Sync 和 Send trait，它们将 Rust 的并发保证扩展到用户定义的类型以及标准库提供的类型

### 使用线程同时运行代码

在大多数当前操作系统中，已执行程序的代码在进程中运行，操作系统同时管理多个进程。在您的程序中，也可以有同时运行的独立部分。运行这些独立部分的功能称为线程。

将程序中的计算拆分为多个线程可以提高性能，因为程序同时执行多个任务，但这也增加了复杂性。由于线程可以同时运行，不同线程上的代码部分运行顺序没有固有保证。这可能导致诸如以下问题：

- 竞态条件，线程以不一致的顺序访问数据或资源
- 死锁，两个线程互相等待对方释放资源，导致两个线程都无法继续
- 仅在特定情况下发生且难以可靠重现和修复的错误

Rust 试图减轻使用线程的负面影响，但在多线程上下文中进行编程仍需要仔细思考，并要求与单线程程序不同的代码结构。

编程语言以几种不同的方式实现线程。许多操作系统提供用于创建新线程的 API。这种语言调用操作系统 API 来创建线程的模型有时称为 1:1 模型，即一个操作系统线程对应一个语言线程。

许多编程语言提供自己的特殊线程实现。编程语言提供的线程称为绿色线程，使用这些绿色线程的语言将在不同数量的操作系统线程上下文中执行它们。因此，绿色线程模型称为 M:N 模型：每 N 个操作系统线程对应 M 个绿色线程，其中 M 和 N 不一定相同。

每种模型都有其自身的优势和权衡，而对 Rust 最重要的权衡是运行时支持。运行时是一个令人困惑的术语，在不同情境下可能有不同含义。

在此情境下，运行时是指语言包含在每个二进制文件中的代码。此代码的大小取决于语言，但每种非汇编语言都会包含一些运行时代码。因此，当人们口语中说一种语言“没有运行时”时，他们通常指的是“小运行时”。小运行时功能较少，但优势在于生成更小的二进制文件，这使得在更多情境下更容易将该语言与其他语言结合使用。虽然许多语言可以通过增加运行时大小来换取更多功能，但 Rust 需要几乎没有运行时，并且不能在能够调用 C 以保持性能方面妥协。

基于绿色线程的 M:N 模型需要更大的语言运行时来管理线程。因此，Rust 标准库仅提供 1:1 线程的实现。由于 Rust 是一种低级语言，如果您宁愿为了更多控制（例如控制哪些线程何时运行）和更低的上下文切换成本等方面而权衡开销，那么有一些 crate 实现了 M:N 线程。

现在我们已经定义了 Rust 中的线程，让我们探讨如何使用标准库提供的线程相关 API。




## 使用 spawn 创建新线程

要创建新线程，我们调用 thread::spawn 函数并将其传递一个闭包（我们在第 13 章中讨论过闭包），其中包含我们想要在新线程中运行的代码。清单 16-1 的示例从主线程打印一些文本，并从新线程打印其他文本。

src/main.rs

```rust
use std::thread;
use std::time::Duration;

fn main() {
    thread::spawn(|| {
        for i in 1..10 {
            println!("hi number {} from the spawned thread!", i);
            thread::sleep(Duration::from_millis(1));
        }
    });

    for i in 1..5 {
        println!("hi number {} from the main thread!", i);
        thread::sleep(Duration::from_millis(1));
    }
}
```

清单 16-1：在主线程打印其他内容的同时创建新线程打印某内容

请注意，使用此函数时，无论新线程是否运行完毕，当主线程结束时，新线程都会停止。此程序的输出每次可能略有不同，但将类似于以下内容：

```
hi number 1 from the main thread!
hi number 1 from the spawned thread!
hi number 2 from the main thread!
hi number 2 from the spawned thread!
hi number 3 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the main thread!
hi number 4 from the spawned thread!
hi number 5 from the main thread!
```

对 thread::sleep 的调用会强制线程暂停执行一小段时间，以便其他线程可以运行。线程可能会轮流执行，但这并不保证：这取决于操作系统如何调度线程。在此次运行中，主线程先打印，尽管代码中新线程的打印语句出现在前面。尽管我们告诉新线程打印直到 i 为 9，但在主线程关闭之前，它只打印到了 5。

如果运行此代码且只看到主线程的输出，或没有看到任何重叠，请尝试增加范围中的数字，以便操作系统有更多机会在线程之间切换。

## 使用 join 句柄等待所有线程完成

清单 16-1 中的代码不仅由于主线程结束而大多数时候过早停止新线程，而且无法保证新线程能够运行。原因是线程运行的顺序没有保证！

我们可以通过将 thread::spawn 的返回值保存在变量中，来修复新线程无法运行或无法完全运行的问题。thread::spawn 的返回类型是 JoinHandle。JoinHandle 是一个拥有的值，当我们在其上调用 join 方法时，它会等待其线程完成。清单 16-2 展示了如何使用清单 16-1 中创建的线程的 JoinHandle 并调用 join，以确保新线程在 main 退出前完成。

src/main.rs

```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..10 {
            println!("hi number {} from the spawned thread!", i);
            thread::sleep(Duration::from_millis(1));
        }
    });

    for i in 1..5 {
        println!("hi number {} from the main thread!", i);
        thread::sleep(Duration::from_millis(1));
    }

    handle.join().unwrap();
}
```

清单 16-2：保存 thread::spawn 的 JoinHandle 以保证线程运行完成

在句柄上调用 join 会阻塞当前运行的线程，直到句柄所代表的线程终止。*阻塞*线程意味着该线程被阻止执行工作或退出。因为我们将 join 的调用放在主线程的 for 循环之后，运行清单 16-2 应该产生类似于以下内容的输出：

```
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 1 from the spawned thread!
hi number 3 from the main thread!
hi number 2 from the spawned thread!
hi number 4 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
```

两个线程继续交替，但主线程由于调用 `handle.join()` 而等待，并且在新线程完成之前不会结束。

但让我们看看如果将 `handle.join()` 移到 **main** 中的 `for` 循环之前会发生什么，如下所示：

src/main.rs

```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..10 {
            println!("hi number {} from the spawned thread!", i);
            thread::sleep(Duration::from_millis(1));
        }
    });

    handle.join().unwrap();

    for i in 1..5 {
        println!("hi number {} from the main thread!", i);
        thread::sleep(Duration::from_millis(1));
    }
}
```

主线程将等待新线程完成，然后运行其 `for` 循环，因此输出不再交错，如下所示：

```
hi number 1 from the spawned thread!
hi number 2 from the spawned thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 3 from the main thread!
hi number 4 from the main thread!
```

像 `join` 被调用的位置这样的小细节，可能会影响你的线程是否同时运行。

## 将 move 闭包与线程一起使用

`move` 闭包通常与 `thread::spawn` 一起使用，因为它允许你在一个线程中使用另一个线程的数据。

在第 13 章中，我们提到可以在闭包的参数列表前使用 `move` 关键字，以强制闭包获取其在环境中使用的值的所有权。在创建新线程以将值的所有权从一个线程转移到另一个线程时，这种技术特别有用。

请注意，在清单 16-1 中，我们传递给 `thread::spawn` 的闭包不接受任何参数：我们没有在新线程的代码中使用主线程的任何数据。要在新线程中使用主线程的数据，新线程的闭包必须捕获它需要的值。清单 16-3 展示了在主线程中创建向量并在新线程中使用它的尝试。然而，这目前还无法工作，如你稍后将看到。

src/main.rs

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(|| {
        println!("Here's a vector: {:?}", v);
    });

    handle.join().unwrap();
}
```

清单 16-3：尝试在另一个线程中使用由主线程创建的向量

闭包使用 `v`，因此它会捕获 `v` 并将其作为闭包环境的一部分。因为 `thread::spawn` 在新线程中运行此闭包，我们应该能够在该新线程内访问 `v`。但是，当我们编译此示例时，会得到以下错误：

```
error[E0373]: closure may outlive the current function, but it borrows `v`,
        which is owned by the current function
    --> src/main.rs:6:32
    |
6   |     let handle = thread::spawn(|| {
    |                   ^^^^^^^ may outlive borrowed value `v`
7   |         println!("Here's a vector: {:?}", v);
    |                                                 - `v` is borrowed here

help: to force the closure to take ownership of `v` (and any other referenced variables), use the `move` keyword
  |
6 |     let handle = thread::spawn(move || {
  |                   ^^^^^^^^
```

Rust *推断*如何捕获 `v`，并且因为 `println!` 只需要 `v` 的引用，闭包尝试借用 `v`。然而，存在一个问题：Rust 无法判断新线程会运行多久，因此不知道对 `v` 的引用是否始终有效。

清单 16-4 提供了一个更可能出现对 `v` 的无效引用的场景。

src/main.rs

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(|| {
        println!("Here's a vector: {:?}", v);
    });

    drop(v); // oh no!

    handle.join().unwrap();
}
```

清单 16-4：一个线程，其闭包尝试捕获来自丢弃 `v` 的主线程中 `v` 的引用

如果允许运行此代码，新线程可能会立即被放入后台而根本不运行。新线程内部持有对 `v` 的引用，但主线程立即使用我们在第 15 章中讨论过的 `drop` 函数丢弃 `v`。然后，当新线程开始执行时，`v` 不再有效，因此对它的引用也无效。糟糕！

要修复清单 16-3 中的编译器错误，我们可以使用错误消息中的建议：

```
help: force the closure to take ownership of `v` (and any other referenced variables), use the `move` keyword
6 |     let handle = thread::spawn(move || {
  |                              ^^^^^^^^
```

通过在闭包前添加 `move` 关键字，我们强制闭包获取其使用的值的所有权，而不是允许 Rust 推断它应该借用这些值。清单 16-5 中所示的对清单 16-3 的修改将按我们的意图编译和运行。

src/main.rs

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(move || {
        println!("Here's a vector: {:?}", v);
    });
```


handle.join().unwrap();

## 列表 16-5: 使用 `move` 关键字强制闭包获取其使用的值的所有权

如果在列表 16-4 中，主线程调用了 `drop`，而我们使用了 `move` 闭包，会发生什么？`move` 能修复这种情况吗？不幸的是，不能；我们会得到一个不同的错误，因为列表 16-4 试图做的事情出于另一个原因是不允许的。如果我们向闭包添加 `move`，我们会将 `v` 移动到闭包的环境中，并且在主线程中将无法再对其调用 `drop`。我们会得到这个编译器错误：

```
error[E0382]: use of moved value: `v`
 --> src/main.rs:10:10
  |
6 |     let handle = thread::spawn(move || {
  |                     ------- value moved (into closure) here
... |
10 |     drop(v); // oh no!
  |     ^ value used here after move
  |
  = note: move occurs because `v` has type `std::vec::Vec<i32>`, which does not implement the `Copy` trait
```

Rust 的所有权规则再次拯救了我们！我们从列表 16-3 的代码中得到了一个错误，因为 Rust 采取了保守的做法，仅为线程借用 `v`，这意味着主线程理论上可能会使生成线程的引用失效。通过告诉 Rust 将 `v` 的所有权移动到生成的线程，我们向 Rust 保证主线程不会再使用 `v`。如果我们以同样的方式更改列表 16-4，那么当我们尝试在主线程中使用 `v` 时，我们就违反了所有权规则。`move` 关键字覆盖了 Rust 保守的默认借用行为；它并不允许我们违反所有权规则。

对线程和线程 API 有基本了解后，让我们来看看可以用线程 *做* 什么。

## 使用消息传递在线程间传输数据

确保安全并发的一种越来越流行的方法是 *消息传递*，其中线程或参与者通过相互发送包含数据的消息来进行通信。这里的想法来自 Go 语言文档（http://golang.org/doc/effective_go.html）的一句口号：“不要通过共享内存来通信；相反，通过通信来共享内存。”

Rust 用于实现消息发送并发的一个主要工具是 *通道*，这是 Rust 标准库提供实现的一个编程概念。你可以把编程中的通道想象成水道，比如溪流或河流。如果你把橡皮鸭或船之类的东西放入溪流，它会顺流而下到达水道的尽头。

编程中的通道有两个部分：发送端和接收端。发送端是上游位置，你把橡皮鸭放入河流的地方，而接收端是橡皮鸭顺流而下到达的地方。你代码的一部分使用要发送的数据对发送端调用方法，另一部分检查接收端是否有到达的消息。如果发送端或接收端任一被丢弃，则该通道被认为是 _已关闭_。

在这里，我们将构建一个程序，其中一个线程生成值并将其发送到通道中，另一个线程接收这些值并打印它们。我们将使用通道在线程之间发送简单值来演示该功能。一旦你熟悉了这种技术，就可以使用通道来实现聊天系统，或者一个由许多线程执行计算部分并将部分发送到汇总结果的单个线程的系统。

首先，在列表 16-6 中，我们将创建一个通道但不做任何操作。请注意，这目前还无法编译，因为 Rust 无法判断我们想要通过通道发送什么类型的值。

```
use std::sync::mpsc;

fn main() {
    let (tx, rx) = mpsc::channel();
}
```

## 列表 16-6: 创建通道并将两个半部分分配给 tx 和 rx

我们使用 mpsc::channel 函数创建一个新通道；mpsc 代表 _多生产者，单消费者_。简而言之，Rust 标准库实现通道的方式意味着一个通道可以有多个产生值的发送端，但只有一个消耗这些值的 _接收端_。想象多条溪流汇聚成一条大河：通过任何一条溪流发送的所有东西最终都会汇入同一条河流。我们先从单个生产者开始，但当我们让这个示例运行起来后，会添加多个生产者。

mpsc::channel 函数返回一个元组，第一个元素是发送端，第二个元素是接收端。缩写 tx 和 rx 在许多领域中传统上分别用于 _发送端_ 和 _接收端_，因此我们将变量命名为 tx 和 rx 以指示每一端。我们使用带有解构元组模式的 let 语句；我们将在第 18 章讨论 let 语句中模式的使用和解构。以这种方式使用 let 语句是从 mpsc::channel 返回的元组中提取各个部分的便捷方法。

让我们将发送端移动到生成的线程中，并让它发送一个字符串，以便生成的线程与主线程通信，如列表 16-7 所示。这就像把橡皮鸭放在上游河流中，或者从一个线程向另一个线程发送聊天消息。

```
src/main.rs
use std::thread;
use std::sync::mpsc;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let val = String::from("hi");
        tx.send(val).unwrap();
    });
}
```

## 列表 16-7: 将 `tx` 移动到生成的线程并发送 "hi"

同样，我们使用 `thread::spawn` 创建一个新线程，然后使用 `move` 将 `tx` 移动到闭包中，以便生成的线程拥有 `tx`。生成的线程需要拥有通道的发送端才能通过通道发送消息。

发送端有一个 `send` 方法，它接受我们想要发送的值。`send` 方法返回 `Result<T, E>` 类型，因此如果接收端已经被丢弃且没有地方可以发送值，发送操作将返回一个错误。在这个示例中，我们调用 `unwrap` 以在发生错误时 panic。但在实际应用程序中，我们会妥善处理它；返回第 9 章以复习正确错误处理的策略。

在列表 16-8 中，我们将在主线程中从通道的接收端获取值。这就像从河流尽头的水中取回橡皮鸭，或者接收一条聊天消息。

```
src/main.rs
use std::thread;
use std::sync::mpsc;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let val = String::from("hi");
        tx.send(val).unwrap();
    });

    let received = rx.recv().unwrap();
    println!("Got: {}", received);
}
```

## 列表 16-8: 在主线程中接收值 "hi" 并打印它

通道的接收端有两个有用的方法：`recv` 和 `try_recv`。我们使用 `recv`，即 `receive` 的缩写，它会阻塞主线程的执行并等待直到有值被发送到通道中。一旦发送了值，`recv` 会在 `Result<T, E>` 中返回它。当通道的发送端关闭时，`recv` 会返回一个错误以表明不会再有值到来。

`try_recv` 方法不会阻塞，而是会立即返回一个 `Result<T, E>`：如果有可用消息，则返回持有消息的 `Ok` 值；如果这次没有消息，则返回 `Err` 值。如果这个线程在等待消息时还有其他工作要做，使用 `try_recv` 很有用：我们可以编写一个循环，不时调用 `try_recv`，如果有可用消息则处理它，否则在再次检查之前先做一小会儿其他工作。
我们在这个示例中使用了 `recv` 以求简单；主线程除了等待消息之外没有其他工作要做，因此阻塞主线程是合适的。
当我们运行列表 16-8 中的代码时，我们将看到从主线程打印的值：

```
Got: hi

Perfect!
```

## 通道和所有权转移

所有权规则在消息发送中起着至关重要的作用，因为它们帮助你编写安全的并发代码。在整个 Rust 程序中思考所有权是防止并发编程中出现错误的优势。让我们做一个实验，展示通道和所有权如何共同工作以防止问题：我们将尝试在将 `val` 值发送到通道后，在生成的线程中使用它。尝试编译列表 16-9 中的代码，看看为什么不允许此代码。

```
src/main.rs
use std::thread;
use std::sync::mpsc;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let val = String::from("hi");
        tx.send(val).unwrap();
        println!("val is {}", val);
    });

    let received = rx.recv().unwrap();
    println!("Got: {}", received);
}
```

## 列表 16-9: 尝试在将值发送到通道后使用 `val`

在这里，我们尝试通过 `tx.send` 将值发送到通道后打印 `val`。允许这样做是个坏主意：一旦值被发送到另一个线程，该线程可能会在我们再次尝试使用该值之前修改或丢弃它。潜在地，另一个线程的修改可能会导致由于数据不一致或不存在而出现错误或意外结果。但是，如果我们尝试编译列表 16-9 中的代码，Rust 会给我们一个错误。

```
error[E0382]: use of moved value: `val`
 --> src/main.rs:10:31
```




```rust
9    tx.send(val).unwrap();
10   println!("val is {}", val);
        ^^^ value used here after move
```
= note: 移动发生是因为 `val` 具有类型 `std::string::String`，它不实现 `Copy` trait

我们的并发错误导致了一个编译时错误。send 函数获取其参数的所有权，当值被移动时，接收者获取其所有权。这防止我们在发送后意外再次使用该值；所有权系统会检查一切是否正常。

## 发送多个值并查看接收器等待

清单 16-8 中的代码编译并运行了，但它并没有清楚地向我们展示两个独立的线程正在通过通道互相通信。在清单 16-10 中，我们做了一些修改，这些修改将证明清单 16-8 中的代码是并发运行的：生成的线程现在将发送多条消息，并在每条消息之间暂停一秒。

`src/main.rs`

```rust
use std::thread;
use std::sync::mpsc;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let vals = vec![
            String::from("hi"),
            String::from("from"),
            String::from("the"),
            String::from("thread"),
        ];

        for val in vals {
            tx.send(val).unwrap();
            thread::sleep(Duration::from_secs(1));
        }
    });

    for received in rx {
        println!("Got: {}", received);
    }
}
```

*清单 16-10：发送多条消息并在每条之间暂停*

这次，生成的线程有一个字符串向量，我们想将其发送到主线程。我们遍历它们，逐个发送，并在每个之间通过调用 `thread::sleep` 函数并传入 1 秒的 `Duration` 值来暂停。

在主线程中，我们不再显式调用 `recv` 函数：相反，我们将 `rx` 视为一个迭代器。对于接收到的每个值，我们将其打印出来。当通道关闭时，迭代将结束。

运行清单 16-10 中的代码时，您应该看到以下输出，每行之间暂停 1 秒：

Got: hi
Got: from
Got: the
Got: thread

因为主线程的 `for` 循环中没有任何暂停或延迟代码，我们可以判断主线程正在等待接收来自生成线程的值。

## 通过克隆发送端创建多个生产者

此前我们提到 `mpsc` 是 *多生产者，单消费者* 的缩写。让我们使用 `mpsc` 并扩展清单 16-10 中的代码，创建多个线程，它们都将值发送到同一个接收器。我们可以通过克隆通道的发送端来实现这一点，如清单 16-11 所示。

src/main.rs

// --snip--

let (tx, rx) = mpsc::channel();

let tx1 = mpsc::Sender::clone(&tx);
thread::spawn(move || {
    let vals = vec![
        String::from("hi"),
        String::from("from"),
        String::from("the"),
        String::from("thread"),
    ];

    for val in vals {
        tx1.send(val).unwrap();
        thread::sleep(Duration::from_secs(1));
    }
});

thread::spawn(move || {
    let vals = vec![
        String::from("more"),
        String::from("messages"),
        String::from("for"),
        String::from("you"),
    ];

for val in vals {
    tx.send(val).unwrap();
    thread::sleep(Duration::from_secs(1));
}
});

// --snip--

> *清单 16-11：从多个生产者发送多条消息*

这次，在创建第一个生成的线程之前，我们在通道的发送端上调用 `clone`。这将为我们提供一个新的发送句柄，可以将其传递给第一个生成的线程。我们将通道的原始发送端传递给第二个生成的线程。这给了我们两个线程，每个线程都向通道的接收端发送不同的消息。

运行代码时，您的输出应该类似于这样：

Got: hi
Got: more
Got: from
Got: messages
Got: for
Got: the
Got: thread
Got: you

您可能会看到值的顺序不同；这取决于您的系统。这正是并发既有趣又困难的原因。如果您尝试 `thread::sleep`，在不同线程中给它不同的值，每次运行都会更具非确定性，并且每次都会产生不同的输出。

现在我们已经了解了通道的工作原理，让我们来看看另一种并发方法。

## 共享状态并发

消息传递是处理并发的一种好方法，但不是唯一方法。请再次考虑 Go 语言文档口号中的这一部分：“通过共享内存进行通信。”

通过共享内存进行通信是什么样子？此外，为什么消息传递的爱好者不使用它，反而做相反的事？

从某种意义上说，任何编程语言中的通道都类似于单一所有权，因为一旦你将值通过通道传输，就不应该再使用该值。共享状态并发类似于多重所有权：多个线程可以同时访问同一个内存位置。如您在第 15 章中所见，智能指针使多重所有权成为可能，多重所有权可能会增加复杂性，因为这些不同的所有者需要管理。Rust 的类型系统和所有权规则大大有助于正确完成此管理。举个例子，让我们来看看互斥锁，它是共享内存中更常见的并发原语之一。

## 使用互斥锁一次允许一个线程访问数据

互斥锁是 *互斥* 的缩写，也就是说，互斥锁在任何给定时间只允许一个线程访问某些数据。要访问互斥锁中的数据，线程必须先请求获取互斥锁的 *锁*，以表明它想要访问。锁是互斥锁的一部分，是一个数据结构，用于跟踪谁当前对数据拥有独占访问权。因此，互斥锁被描述为通过锁定系统 *守护* 其持有的数据。

互斥锁以难以使用而闻名，因为您需要记住两条规则：

- 在使用数据之前，必须尝试获取锁。
- 使用完互斥锁所守护的数据后，必须解锁数据，以便其他线程可以获取锁。

作为互斥锁的现实世界比喻，想象一次只有单个麦克风的会议小组讨论。在小组成员发言之前，他们必须请求或表示他们想要使用麦克风。当他们拿到麦克风时，可以随意说话，然后将麦克风交给下一个请求发言的小组成员。如果小组成员用完后忘记传递麦克风，其他人就无法发言。如果共享麦克风的管理出错，小组讨论将无法按计划进行！

正确管理互斥锁可能非常棘手，这就是为什么许多人对通道情有独钟的原因。然而，得益于 Rust 的类型系统和所有权规则，您不可能在锁定和解锁上出错。

## Mutex<T> 的 API

作为使用互斥锁的示例，让我们先在单线程上下文中使用互斥锁，如清单 16-12 所示。

```rust
use std::sync::Mutex;

fn main() {
    let m = Mutex::new(5);

    {
        let mut num = m.lock().unwrap();
        *num = 6;
    }

    println!("m = {:?}", m);
}
```

清单 16-12：*出于简单性，在单线程上下文中探索 Mutex<T> 的 API*

与许多类型一样，我们使用关联函数 new 创建一个 Mutex<T> ①。要访问互斥锁内部的数据，我们使用 lock 方法来获取锁 ②。此调用将阻塞当前线程，直到轮到我们拥有锁之前，它都无法执行任何工作。

如果持有锁的另一个线程发生了 panic，对 lock 的调用将失败。在这种情况下，没有人能够获取锁，因此我们选择使用 unwrap，如果发生这种情况，该线程将发生 panic。

获取锁后，我们可以将返回值（在此例中名为 num）视为指向内部数据的可变引用 ③。类型系统确保我们在使用 m 中的值之前获取锁：Mutex<i32> 不是 i32，因此我们必须获取锁才能使用 i32 值。我们不能忘记；否则类型系统不会允许我们访问内部的 i32。

如您所料，Mutex<T> 是一个智能指针。更准确地说，对 lock 的调用返回一个名为 MutexGuard 的智能指针。这个智能指针实现了 Deref 来指向我们的内部数据；该智能指针还具有 Drop 实现，当 MutexGuard 超出作用域时会自动释放锁，这发生在内部作用域的末尾 ④。因此，我们不会冒忘记释放锁并阻止其他线程使用互斥锁的风险，因为锁释放是自动发生的。

释放锁后，我们可以打印互斥锁的值，并看到我们已经能够将内部的 i32 更改为 6 ⑤。

## 在多个线程之间共享 Mutex<T>

现在，让我们尝试使用 Mutex<T> 在多个线程之间共享一个值。我们将启动 10 个线程，每个线程将计数器值加 1，使计数器从 0 变为 10。请注意，接下来的几个示例会有编译器错误，我们将利用这些错误来了解更多关于 Mutex<T> 的知识，以及 Rust 如何帮助我们正确实现它。清单 16-13 是我们的起始示例。

```rust
src/main.rs
use std::sync::Mutex;
use std::thread;

fn main() {
    ① let mut counter = Mutex::new(0);
    let mut handles = vec![];

    for _ in 0..10 {
        ② let handle = thread::spawn(move || {
            ③ let mut num = counter.lock().unwrap();

            ④ *num += 1;
            ⑤ handles.push(handle);
        });
    }

    for handle in handles {
        ⑥ handle.join().unwrap();
    }
}
```





```rust
println!("Result: {}", *counter.lock().unwrap());
}
```

Listing 16-13: *十个线程各自递增一个由 Mutex<T> 保护的计数器*

我们创建一个计数器变量，在 Mutex<T> 中持有一个 i32 1，就像我们在清单 16-12 中所做的那样。接下来，我们通过遍历一组数字来创建 10 个线程 2。我们使用 thread::spawn 并给所有线程相同的闭包，该闭包将计数器移动到线程中 3，通过调用 lock 方法对 Mutex<T> 获取锁 4，然后将 1 加到互斥体中的值上 5。当线程完成其闭包的运行时，num 将超出作用域并释放锁，以便另一个线程可以获取它。

在主线程中，我们收集所有的 join 句柄 6。然后，就像我们在清单 16-2 中所做的那样，我们在每个句柄上调用 join 以确保所有线程完成 7。此时，主线程将获取锁并打印此程序的结果 8。

我们暗示这个示例无法编译。现在让我们找出原因！

```
error[E0382]: capture of moved value: `counter`
 --> src/main.rs:10:27

9 let handle = thread::spawn(move || {
            ------- value moved (into closure) here
10 let mut num = counter.lock().unwrap();
   ^^^^^^^ value captured here after move

 = note: move occurs because `counter` has type `std::sync::Mutex<i32>`,
 which does not implement the `Copy` trait

error[E0382]: use of moved value: `counter`
 --> src/main.rs:21:29

9 let handle = thread::spawn(move || {
            ------- value moved (into closure) here
...21 println!("Result: {}", *counter.lock().unwrap());
                       ^^^^^^^ value used here after move

 = note: move occurs because `counter` has type `std::sync::Mutex<i32>`,
 which does not implement the `Copy` trait

error: aborting due to 2 previous errors
```

错误消息指出，计数器值被移动到闭包中，然后在我们调用 lock 时被捕获。这个描述听起来像是我们想要的，但这是不允许的！

让我们通过简化程序来弄清楚这一点。与其在 for 循环中创建 10 个线程，不如直接创建 2 个线程而不使用循环，看看会发生什么。用以下代码替换清单 16-13 中的第一个 for 循环。

```rust
let handle = thread::spawn(move || {
    let mut num = counter.lock().unwrap();
    *num += 1;
});
handles.push(handle);

let handle2 = thread::spawn(move || {
    let mut num2 = counter.lock().unwrap();
    *num2 += 1;
});
handles.push(handle2);
```

我们创建两个线程，并将第二个线程中使用的变量名更改为 handle2 和 num2。这次运行代码时，编译会给出以下内容：

```
error[E0382]: capture of moved value: `counter`
 --> src/main.rs:16:24
  |
8 |   let handle = thread::spawn(move || {
  |                 ------------ value moved (into closure) here
... 
16 |       let mut num2 = counter.lock().unwrap();
  |                ^^^^^ value captured here after move

  = note: move occurs because `counter` has type `std::sync::Mutex<i32>`,
          which does not implement the `Copy` trait

error[E0382]: use of moved value: `counter`
 --> src/main.rs:26:29
  |
8 |   let handle = thread::spawn(move || {
  |                 ------------ value moved (into closure) here
... 
26 |       println!("Result: {}", *counter.lock().unwrap());
  |                          ^^^^^ value used here after move

  = note: move occurs because `counter` has type `std::sync::Mutex<i32>`,
          which does not implement the `Copy` trait

error: aborting due to 2 previous errors
```

啊哈！第一条错误消息表明，counter 被移动到与 handle 关联的线程的闭包中。这种移动阻止了我们在尝试对其调用 lock 并将结果存储在第二个线程的 num2 中时捕获 counter！所以 Rust 告诉我们，我们不能将 counter 的所有权移动到多个线程中。之前这很难看出，因为我们的线程在循环中，而 Rust 无法指向循环不同迭代中的不同线程。让我们使用多所有权方法来修复编译器错误。

## 多线程中的多所有权

在第 15 章中，我们通过使用智能指针 `Rc<T>` 来创建引用计数值，从而给一个值多个所有者。让我们在这里也这样做，看看会发生什么。我们将在清单 16-14 中将 `Mutex<T>` 包装在 `Rc<T>` 中，并在将所有权移动到线程之前克隆 `Rc<T>`。既然我们已经看到了错误，我们也将切换回使用 `for` 循环，并保留闭包中的 `move` 关键字。

```rust
// src/main.rs
use std::rc::Rc;
use std::sync::Mutex;
use std::thread;

fn main() {
    let counter = Rc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Rc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();

            *num += 1;
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("Result: {}", *counter.lock().unwrap());
}
```

## 清单 16-14：尝试使用 `Rc<T>` 允许多个线程拥有 `Mutex<T>`

再次编译，我们得到了……不同的错误！编译器在教我们很多东西。

```
error[E0277]: the trait bound `std::rc::Rc<std::sync::Mutex<i32>>: std::marker::Send` is not satisfied in `[closure@src/main.rs:11:36: 15:10 counter::std::rc::Rc<std::sync::Mutex<i32>>]`
 --> src/main.rs:11:22

11 |         let handle = thread::spawn(move || {
   |                                 ^^^^^^^^ `std::rc::Rc<std::sync::Mutex<i32>>`
   |
   = note: the trait `Send` is not implemented for `std::rc::Rc<T>`

note: required because it appears within the type `[closure@src/main.rs:11:36: 15:10 counter::std::rc::Rc<std::sync::Mutex<i32>>]`
 = note: required by `std::thread::spawn`
```

哇，那条错误消息非常啰嗦！以下是需要关注的一些重要部分：第一个内联错误说 `std::rc::Rc<std::sync::Mutex<i32>>` 无法安全地在线程之间发送 2。造成这种情况的原因在于下一个需要关注的重要部分，即错误消息。精简后的错误消息说特征约束 `Send` 未得到满足 1。我们将在下一节讨论 Send：它是确保我们与线程一起使用的类型适用于并发场景的特征之一。

不幸的是，`Rc<T>` 不能安全地在线程之间共享。当 `Rc<T>` 管理引用计数时，每次调用 `clone` 都会增加计数，每个克隆被丢弃时都会减少计数。但它不使用任何并发原语来确保对计数的更改不会被另一个线程中断。这可能导致计数错误——这些微妙的错误反过来可能导致内存泄漏，或者在我们完成使用之前丢弃一个值。我们需要一个与 `Rc<T>` 完全相同的类型，但它以线程安全的方式对引用计数进行更改。

## 使用 `Arc<T>` 进行原子引用计数

幸运的是，`Arc<T>` 是一个类似于 `Rc<T>` 的类型，可以安全地用于并发场景。*a* 代表 *原子*，意味着它是一种 *原子引用计数* 类型。原子是一种额外的并发原语，我们不会在这里详细介绍；有关更多详细信息，请参阅 `std::sync::atomic` 的标准库文档。此时，你只需要知道原子的工作方式类似于原始类型，但可以安全地在线程之间共享。

你可能会想，为什么所有原始类型都不是 *原子*，为什么标准库类型没有默认实现为使用 `Arc<T>`。原因是线程安全伴随着性能惩罚，你只在真正需要时才愿意支付。如果你只是在单个线程内对值执行操作，如果不必强制执行原子提供的保证，你的代码可以运行得更快。

让我们回到我们的示例：`Arc<T>` 和 `Rc<T>` 具有相同的 API，因此我们通过更改 use 行、`new` 的调用和 `clone` 的调用来修复我们的程序。清单 16-15 中的代码最终将编译并运行。

```rust
use std::sync::{Mutex, Arc};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();

            *num += 1;

            handles.push(handle);
        });
    }
}
```





```rust
for handle in handles {
    handle.join().unwrap();
}

println!("Result: {}", *counter.lock().unwrap());
}
```

## 列表 16-15：使用 Arc<T> 包装 Mutex<T> 以便在多个线程之间共享所有权

这段代码将打印以下内容：

```
Result: 10
```

我们做到了！我们从 0 数到了 10，这可能看起来不太令人印象深刻，但它确实让我们学到了很多关于 Mutex<T> 和线程安全的知识。你也可以使用这个程序的结构来执行比仅仅递增计数器更复杂的操作。使用这种策略，你可以将计算分成独立的部分，将这些部分分配到不同的线程中，然后使用 Mutex<T> 让每个线程用自己的部分更新最终结果。

## RefCell<T>/Rc<T> 与 Mutex<T>/Arc<T> 的相似之处

你可能已经注意到，counter 是不可变的，但我们可以获取其内部值的可变引用；这意味着 Mutex<T> 提供了内部可变性，就像 Cell 家族一样。就像我们在第 15 章中使用 RefCell<T> 来允许我们修改 Rc<T> 内部的内容一样，我们使用 Mutex<T> 来修改 Arc<T> 内部的内容。

需要注意的另一个细节是，当你使用 Mutex<T> 时，Rust 无法保护你免受所有类型逻辑错误的影响。回顾第 15 章，使用 Rc<T> 伴随着创建引用循环的风险，即两个 Rc<T> 值互相引用，导致内存泄漏。同样，Mutex<T> 伴随着创建死锁的风险。当一个操作需要锁定两个资源，而两个线程各自已获取其中一个锁，导致它们永远互相等待时，就会发生死锁。如果你对死锁感兴趣，可以尝试创建一个带有死锁的 Rust 程序；然后研究任何语言中关于互斥锁的死锁缓解策略，并尝试在 Rust 中实现它们。Mutex<T> 和 MutexGuard 的标准库 API 文档提供了有用的信息。

我们将通过讨论 Send 和 Sync 特性以及如何将它们与自定义类型一起使用来结束本章。然而，两个并发概念已嵌入语言中：`std::marker` 特性 `Sync` 和 `Send`。

## 使用 Sync 和 Send 特性实现可扩展的并发

有趣的是，Rust 语言本身的并发特性非常少。本章迄今为止讨论的几乎所有并发特性都是标准库的一部分，而不是语言本身。处理并发的选择并不局限于语言或标准库；你可以编写自己的并发特性，或使用他人编写的特性。

### 使用 Send 在线程之间转移所有权

`Send` 标记特性表示实现 `Send` 的类型的所有权可以在线程之间转移。几乎每个 Rust 类型都是 `Send`，但也有一些例外，包括 `Rc<T>`：它不能是 `Send`，因为如果你克隆了一个 `Rc<T>` 值并尝试将克隆体的所有权转移到另一个线程，两个线程可能会同时更新引用计数。出于这个原因，`Rc<T>` 是为单线程场景实现的，在这些场景中你不想支付线程安全的性能开销。

因此，Rust 的类型系统和特性约束确保你永远不会意外地不安全地将 `Rc<T>` 值跨线程发送。当我们在列表 16-14 中尝试这样做时，我们得到了错误 *特性 `Send` 未为 `Rc<Mutex<i32>>` 实现*。当我们切换到 `Arc<T>`（它是 `Send`）时，代码编译通过了。

完全由 `Send` 类型组成的任何类型也会自动标记为 `Send`。几乎所有原始类型都是 `Send`，原始指针除外，我们将在第 19 章中讨论。

### 使用 Sync 允许多线程访问

`Sync` 标记特性表示实现 `Sync` 的类型可以从多个线程安全地引用。换句话说，如果 `&T`（对 `T` 的引用）是 `Send`，则任何类型 `T` 都是 `Sync`，这意味着该引用可以安全地发送到另一个线程。与 `Send` 类似，原始类型是 `Sync`，完全由 `Sync` 类型组成的类型也是 `Sync`。

智能指针 `Rc<T>` 也不是 `Sync`，原因与它不是 `Send` 相同。`RefCell<T>` 类型（我们在第 15 章中讨论过）以及相关的 `Cell<T>` 类型家族都不是 `Sync`。`RefCell<T>` 在运行时执行的借用检查实现不是线程安全的。智能指针 `Mutex<T>` 是 `Sync`，可以用于在多个线程之间共享访问，就像你在第 363 页的“在多个线程之间共享 `Mutex<T>`”中看到的那样。

### 手动实现 Send 和 Sync 是不安全的

因为由 `Send` 和 `Sync` 特性组成的类型也会自动成为 `Send` 和 `Sync`，所以我们不需要手动实现这些特性。作为标记特性，它们甚至没有任何方法可实现。它们仅用于强制执行与并发相关的不变量。

手动实现这些特性涉及编写不安全的 Rust 代码。我们将在第 19 章讨论使用不安全的 Rust 代码；目前，重要的是，构建不是由 `Send` 和 `Sync` 部分组成的新并发类型需要仔细思考，以维护安全保证。*Rustonomicon* 位于 <https://doc.rust-lang.org/stable/nomicon/>，有关这些保证及其维护方法的更多信息。

## 总结

这并不是你在这本书中最后一次看到并发：第 20 章的项目将在比这里讨论的较小示例更现实的场景中使用本章的概念。

如前所述，因为 Rust 处理并发的方式很少是语言本身的一部分，许多并发解决方案是作为 crate 实现的。这些 crate 的发展速度比标准库快，因此请务必在线搜索当前最先进的 crate，以用于多线程场景。

Rust 标准库提供了用于消息传递的通道以及诸如 `Mutex<T>` 和 `Arc<T>` 之类的智能指针类型，这些类型在并发上下文中是安全的。类型系统和借用检查器确保使用这些解决方案的代码不会出现数据竞争或无效引用。一旦你的代码编译通过，你就可以放心，它将在多个线程上愉快地运行，而不会出现其他语言中常见的那种难以追踪的错误。并发编程不再是一个令人畏惧的概念；大胆前行，让你的程序并发起来，无所畏惧！

接下来，我们将讨论随着 Rust 程序变大，以惯用方式建模问题和构建解决方案的方法。此外，我们还将讨论 Rust 的惯用法与你可能熟悉的面向对象编程中的惯用法之间的关系。

# Rust 的面向对象编程特性

![](img/bbd319a26287a2bfc6b979b7d4f184a4_402_0.png)

面向对象编程（OOP）是建模程序的一种方式。对象起源于 20 世纪 60 年代的 Simula。这些对象影响了 Alan Kay 的编程架构，在该架构中，对象之间相互传递消息。他于 1967 年创造了 *面向对象编程* 这一术语来描述这种架构。许多相互竞争的定义描述了 OOP 是什么；有些定义会将 Rust 归类为面向对象语言，而其他定义则不会。在本章中，我们将探讨通常被认为是面向对象的某些特性，以及这些特性如何转化为惯用的 Rust。然后，我们将向你展示如何在 Rust 中实现面向对象设计模式，并讨论这样做与使用 Rust 的某些优势来实现解决方案之间的权衡。

### 面向对象语言的特性

编程社区对于一种语言必须具备哪些特性才能被视为面向对象语言并没有共识。Rust 受到许多编程范式的影响，包括 OOP；例如，我们在第 13 章中探讨了来自函数式编程的特性。可以说，OOP 语言共享某些共同特性，即对象、封装和继承。让我们来看看每个特性的含义，以及 Rust 是否支持它们。

### 对象包含数据和行为

Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides 合著的 *设计模式：可复用面向对象软件的基础*（Addison-Wesley Professional, 1994），俗称 *四人组* 书，是一本面向对象设计模式目录。它这样定义 OOP：

> 面向对象程序由对象组成。一个 *对象* 将数据和操作该数据的过程封装在一起。这些过程通常称为 *方法* 或 *操作*。

根据这个定义，Rust 是面向对象的：结构体和枚举具有数据，而 `impl` 块为结构体和枚举提供方法。尽管带有方法的结构体和枚举不被 *称为* 对象，但根据四人组对对象的定义，它们提供了相同的功能。

### 隐藏实现细节的封装

与 OOP 通常关联的另一个方面是 *封装* 的概念，这意味着对象的实现细节对使用该对象的代码不可见。因此，与对象交互的唯一方式是通过其公共 API；使用该对象的代码不应该能够深入对象内部并直接更改数据或行为。这使程序员能够更改和重构对象的内部，而无需更改使用该对象的代码。

我们在第 7 章中讨论了如何控制封装：我们可以使用 `pub` 关键字来决定代码中哪些模块、类型、函数和方法应该是公共的，而默认情况下其他一切都是私有的。作为 *示例*，我们可以定义一个名为 *AveragedCollection* 的结构体，它包含一个存储 `i32` 值向量的字段。该结构体还可以包含一个存储向量中值的平均值的字段，这意味着不需要在每次有人需要时都按需计算平均值。换句话说，*AveragedCollection* 会为我们缓存计算出的平均值。列表 17-1 包含 *AveragedCollection* 结构体的定义。

```rust:src/lib.rs
pub struct AveragedCollection {
    list: Vec<i32>,
    average: f64,
}
```

*列表 17-1：一个 `AveragedCollection` 结构体，它维护一个整数列表和集合中项目的平均值*

该结构体被标记为 `pub`，以便其他代码可以使用它，但结构体内的字段保持私有。在这种情况下，这一点很重要，因为我们



希望确保每当向列表添加或移除值时，平均值也会更新。我们通过在结构体上实现 add、remove 和 average 方法来做到这一点，如清单 17-2 所示。

```rust
src/lib.rs
impl AveragedCollection {
    pub fn add(&mut self, value: i32) {
        self.list.push(value);
        self.update_average();
    }

    pub fn remove(&mut self) -> Option<i32> {
        let result = self.list.pop();
        match result {
            Some(value) => {
                self.update_average();
                Some(value)
            }
            None => None,
        }
    }

    pub fn average(&self) -> f64 {
        self.average
    }

    fn update_average(&mut self) {
        let total: i32 = self.list.iter().sum();
        self.average = total as f64 / self.list.len() as f64;
    }
}
```

*清单 17-2. AveragedCollection 上公共方法 add、remove 和 average 的实现*

公共方法 add、remove 和 average 是访问或修改 AveragedCollection 实例中数据的唯一方式。当使用 add 方法向列表添加项或使用 remove 方法移除项时，每个方法的实现都会调用私有 update_average 方法来处理更新 average 字段。

我们将 list 和 average 字段设为私有，因此外部代码无法直接向 list 字段添加或移除项；否则，当列表发生变化时，average 字段可能会不同步。average 方法返回 average 字段中的值，允许外部代码读取平均值但不修改它。

由于我们封装了结构体 AveragedCollection 的实现细节，未来可以轻松更改数据结构等方面。例如，我们可以为 list 字段使用 HashSet<i32> 而不是 Vec<i32>。只要 add、remove 和 average 公共方法的签名保持不变，使用 AveragedCollection 的代码就不需要更改。如果我们改为将 list 设为公有，情况不一定如此：HashSet<i32> 和 Vec<i32> 用于添加和移除项的方法不同，因此如果外部代码直接修改 list，它很可能需要更改。

如果封装是一门语言被视为面向对象语言的必要方面，那么 Rust 满足这一要求。对代码不同部分使用或不使用 `pub` 的选项使实现细节的封装成为可能。

## 作为类型系统和代码共享的继承

*继承* 是一种机制，通过该机制，对象可以从另一个对象的定义继承，从而获得父对象的数据和行为，而无需再次定义它们。

如果一门语言必须具有继承才能被视为面向对象语言，那么 Rust 就不是。无法定义继承父结构体字段和方法实现的结构体。但是，如果你习惯于在编程工具箱中使用继承，可以根据最初使用继承的原因，在 Rust 中使用其他解决方案。

选择继承有两个主要原因。一个是代码复用：你可以为一种类型实现特定行为，继承使你能够为另一种类型复用该实现。你可以改为使用默认 trait 方法实现来共享 Rust 代码，就像在清单 10-14 中我们为 `Summary` trait 添加了 `summarize` 方法的默认实现一样。任何实现 `Summary` trait 的类型都可以在无需额外代码的情况下使用 `summarize` 方法。这类似于父类拥有方法的实现，而继承的子类也拥有该方法的实现。我们还可以在实现 `Summary` trait 时覆盖 `summarize` 方法的默认实现，这类似于子类覆盖从父类继承的方法的实现。

使用继承的另一个原因与类型系统有关：使子类型可以在与父类型相同的位置使用。这也称为 *多态*，这意味着如果多个对象共享某些特征，则可以在运行时相互替换。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_405_0.png)

继承近年来在许多编程语言中作为编程设计方案已不再受青睐，因为它常常面临共享超出必要范围代码的风险。子类不应总是共享父类的所有特征，但使用继承时会这样做。这会使程序的设计不够灵活。它还引入了在子类上调用没有意义或导致错误的方法的可能性，因为这些方法不适用于子类。此外，某些语言只允许子类继承自一个类，进一步限制了程序设计的灵活性。

出于这些原因，Rust 采用了不同的方法，使用 trait 对象而不是继承。让我们来看看 trait 对象如何在 Rust 中实现多态。

## 使用允许不同类型值的 trait 对象

在第 8 章中，我们提到向量的一个局限性是它们只能存储一种类型的元素。我们在清单 8-10 中创建了一个变通方法，定义了一个 SpreadsheetCell 枚举，其中包含用于存储整数、浮点数和文本的变体。这意味着我们可以在每个单元格中存储不同类型的数据，同时仍然有一个表示单元格行的向量。当我们可互换的项目是编译代码时已知的一组固定类型时，这是一个完全可行的解决方案。

然而，有时我们希望库用户能够扩展特定情况下有效的类型集。为了展示如何实现这一点，我们将创建一个示例图形用户界面（GUI）工具，它遍历项目列表，对每个项目调用 draw 方法将其绘制到屏幕上——这是 GUI 工具的常见技术。我们将创建一个名为 gui 的库 crate，其中包含 GUI 库的结构。这个 crate 可能包含一些供人使用的类型，例如 Button 或 TextField。此外，gui 用户将希望创建自己的可绘制类型：例如，一位程序员可能会添加 Image，另一位可能会添加 SelectBox。

本示例中我们不会实现一个功能完备的 GUI 库——但会展示各个部分如何组合在一起。在编写库时，我们无法知道并定义其他程序员可能想要创建的所有类型。但我们确实知道，gui 需要跟踪许多不同类型的值，并且需要对这些不同类型的值中的每一个调用 draw 方法。它不需要知道调用 draw 方法时会发生什么，只需知道该值将有该方法可供我们调用即可。

要在支持继承的语言中实现这一点，我们可以定义一个名为 Component 的类，其中带有名为 draw 的方法。其他类，例如 Button、Image 和 SelectBox，将从 Component 继承，从而继承 draw 方法。它们各自可以覆盖 draw 方法以定义自定义行为，但框架可以将所有类型视为 Component 实例并对它们调用 draw。但由于 Rust 没有继承，我们需要另一种方式来构建 gui 库，以允许用户使用新类型扩展它。

## 为共同行为定义 trait

为了实现我们希望 gui 具有的行为，我们将定义一个名为 Draw 的 trait，它将具有一个名为 draw 的方法。然后我们可以定义一个接受 trait 对象的向量。trait 对象既指向实现我们指定 trait 的类型的实例，也指向用于在运行时查找该类型 trait 方法的表。我们通过指定某种指针（例如 `&` 引用或 `Box<T>` 智能指针），然后是 `dyn` 关键字，接着是相关 trait 来创建 trait 对象。（我们将在第 441 页的“动态大小类型和 Sized trait”中讨论 trait 对象必须使用指针的原因。）我们可以使用 trait 对象来代替泛型或具体类型。无论在何处使用 trait 对象，Rust 的类型系统都会在编译时确保在该上下文中使用的任何值都将实现 trait 对象的 trait。因此，我们不需要知道编译时的所有可能类型。

我们提到过，在 Rust 中，我们避免将结构体和枚举称为“对象”，以将其与其他语言的对象区分开来。在结构体或枚举中，结构体字段中的数据和 `impl` 块中的行为是分开的，而在其他语言中，将数据和行为合并为一个概念的通常被标记为对象。然而，trait 对象 *确实* 更像其他语言中的对象，因为它们将数据和行为合并在一起。但 trait 对象与传统对象不同之处在于，我们无法向 trait 对象添加数据。trait 对象不如其他语言中的对象通用：它们的特定目的是允许跨共同行为进行抽象。

清单 17-3 展示了如何定义一个名为 `Draw`、具有一个名为 `draw` 方法的 trait。

```rust
# src/lib.rs
pub trait Draw {
    fn draw(&self);
}
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_407_0.png)

这种语法应该与我们在第 10 章中讨论如何定义 trait 时的内容很熟悉。接下来是一些新语法：清单 17-4 定义了一个名为 `Screen` 的结构体，它持有一个名为 `components` 的向量。该向量的类型是 `Vec<Box<dyn Draw>>`，这是一个 trait 对象；它是实现 `Draw` trait 的任何类型在 `Box` 内的替代品。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_407_1.png)

在 `Screen` 结构体上，我们将定义一个名为 `run` 的方法，它将对每个组件调用 `draw` 方法，如清单 17-5 所示。

```rust
# src/lib.rs
impl Screen {
    pub fn run(&self) {
        for component in self.components.iter() {
            component.draw();
        }
    }
}
```



        }
    }
}

> 清单 17-5：Screen 上的 run 方法，它会对每个组件调用 draw 方法

这与定义使用带有 trait 约束的泛型类型参数的结构体不同。泛型类型参数一次只能替换为一个具体类型，而 trait 对象允许在运行时使用多个具体类型来充当 trait 对象。例如，我们本可以使用泛型类型和 trait 约束来定义 Screen 结构体，如清单 17-6 所示。

src/lib.rs

```
pub struct Screen<T: Draw> {
    pub components: Vec<T>,
}

impl<T> Screen<T>
where
    T: Draw
{
    pub fn run(&self) {
        for component in self.components.iter() {
            component.draw();
        }
    }
}
```

> 清单 17-6：使用泛型和 trait 约束的 Screen 结构体及其 run 方法的替代实现

这将我们限制为 Screen 实例，其组件列表全部为 Button 类型或全部为 TextField 类型。如果你只会拥有同构集合，使用泛型和 trait 约束更可取，因为定义会在编译时单态化以使用具体类型。

另一方面，使用 trait 对象的方法，一个 Screen 实例可以持有一个 Vec<T>，其中包含 Box<Button> 以及 Box<TextField>。让我们看看这是如何工作的，然后我们再讨论运行时性能影响。

## 实现特性

现在我们将添加一些实现 Draw 特性的类型。我们将提供 Button 类型。同样，实际实现 GUI 库超出了本书的范围，因此 draw 方法在其函数体中不会有任何有用的实现。要想象实现可能是什么样子，Button 结构体可能具有 width、height 和 label 字段，如清单 17-7 所示。

src/lib.rs

```
pub struct Button {
    pub width: u32,
    pub height: u32,
    pub label: String,
}

impl Draw for Button {
    fn draw(&self) {
        // code to actually draw a button
    }
}
```

> 清单 17-7：实现 Draw 特性的 Button 结构体

Button 上的 width、height 和 label 字段将与其他组件（例如 TextField 类型）上的字段不同，TextField 可能拥有这些字段外加一个 placeholder 字段。我们希望在屏幕上绘制的每种类型都会实现 Draw 特性，但在 `draw` 方法中使用不同的代码来定义如何绘制该特定类型，就像这里的 Button 一样（不包含实际的 GUI 代码，这超出了本章的范围）。例如，Button 类型可能有一个额外的 `impl` 块，包含与用户单击按钮时发生的情况相关的方法。这类方法不适用于 TextField 等类型。

如果使用我们库的人决定实现一个具有 width、height 和 options 字段的 SelectBox 结构体，他们也会在 SelectBox 类型上实现 Draw 特性，如清单 17-8 所示。

src/main.rs

use gui::Draw;

struct SelectBox {
    width: u32,
    height: u32,
    options: Vec<String>,
}

impl Draw for SelectBox {
    fn draw(&self) {
        // code to actually draw a select box
    }
}

> 清单 17-8：另一个使用 gui 并在 SelectBox 结构体上实现 Draw 特性的 crate

我们库的用户现在可以编写 main 函数来创建一个 Screen 实例。他们可以向 Screen 实例添加一个 SelectBox 和一个 Button，方法是将每个放入 Box<T> 中以成为 trait 对象。然后他们可以在 Screen 实例上调用 run 方法，该方法会对每个组件调用 draw。清单 17-9 显示了此实现。

src/main.rs

use gui::{Screen, Button};

fn main() {
    let screen = Screen {
        components: vec![
            Box::new(SelectBox {
                width: 75,
                height: 10,
                options: vec![
                    String::from("Yes"),
                    String::from("Maybe"),
                    String::from("No")
                ],
            }),
            Box::new(Button {
                width: 50,
                height: 10,
                label: String::from("OK"),
            }),
        ],
    };

    screen.run();
}
```

> 清单 17-9：使用 trait 对象存储实现相同特性的不同类型的值

当我们编写库时，不知道有人可能会添加 SelectBox 类型，但我们的 Screen 实现能够处理新类型并绘制它，因为 SelectBox 实现了 Draw 特性，这意味着它实现了 draw 方法。

这个概念——只关心值响应的消息而非值的具体类型——与动态类型语言中的鸭子类型概念相似：如果它走起路来像鸭子，叫起来像鸭子，那么它一定是一只鸭子！在清单 17-5 中 Screen 上的 run 实现里，run 不需要知道每个组件的具体类型是什么。它不会检查组件是 Button 的实例还是 SelectBox 的实例；它只是在组件上调用 draw 方法。通过将 Box<dyn Draw> 指定为 components 向量中值的类型，我们定义了 Screen 需要我们可以在其上调用 draw 方法的值。

使用 trait 对象和 Rust 的类型系统来编写类似于使用鸭子类型的代码的优势在于，我们永远不需要在运行时检查值是否实现了特定方法，也不必担心如果值没有实现方法而我们却调用它会出错。如果值没有实现 trait 对象所需的 trait，Rust 不会编译我们的代码。

例如，清单 17-10 显示如果我们尝试使用 String 作为组件创建 Screen 时会发生什么。

src/main.rs

use gui::Screen;

fn main() {
    let screen = Screen {
        components: vec![
            Box::new(String::from("Hi")),
        ],
    };

    screen.run();
}
```

> 清单 17-10：尝试使用未实现 trait 对象特性的类型

我们会收到这个错误，因为 String 没有实现 Draw 特性：

```
error[E0277]: the trait bound `std::string::String: gui::Draw` is not
satisfied
 --> src/main.rs:7:13
7 |
7 |     Box::new(String::from("Hi!")),
  |       ^^^^^^^^^^^^^^^^^^^^^^^^ the trait gui::Draw is not
  |       implemented for `std::string::String`
  |
  = note: required for the cast to the object type `gui::Draw`
```

这个错误告诉我们，要么我们向 Screen 传递了不想传递的内容，应该传递不同的类型，要么我们应该在 String 上实现 Draw，以便 Screen 能够在其上调用 draw。

## trait 对象执行动态分派

回顾第 181 页“使用泛型的代码性能”中我们关于编译器在对泛型使用 trait 约束时执行的单态化过程的讨论：编译器为我们用来替换泛型类型参数的每个具体类型生成函数和方法的非泛型实现。单态化产生的代码执行的是 *静态分派*，即编译器在编译时知道你正在调用什么方法。这与 *动态分派* 相反，即编译器无法在编译时判断你正在调用哪个方法。在动态分派的情况下，编译器会生成在运行时确定调用哪个方法的代码。

当我们使用 trait 对象时，Rust 必须使用动态分派。编译器不知道可能与使用 trait 对象的代码一起使用的所有类型，因此不知道应该调用哪个类型上实现的哪个方法。相反，在运行时，Rust 使用 trait 对象内部的指针来知道调用哪个方法。当发生此查找时，会产生静态分派中没有的运行时开销。动态分派还阻止编译器选择内联方法的代码，从而阻止某些优化。然而，我们确实在清单 17-5 中编写的代码和清单 17-9 中支持的代码获得了额外的灵活性，因此这是一个需要权衡的选择。

## trait 对象需要对象安全

你只能将 *对象安全* 的 trait 转换为 trait 对象。一些复杂的规则管理使 trait 对象安全的所有属性，但在实践中，只有两条规则是相关的。如果 trait 中定义的所有方法都具有以下属性，则该 trait 是对象安全的：

- 返回类型不是 `Self`。
- 没有泛型类型参数。





`Self` 关键字是我们正在为其实现 trait 或方法的类型的别名。Trait 对象必须是对象安全的，因为一旦你使用了 trait 对象，Rust 就不再知道实现该 trait 的具体类型了。如果 trait 方法返回具体的 `Self` 类型，但 trait 对象忘记了 `Self` 的确切类型，那么该方法就无法使用原始的具体类型。当 trait 被使用时，用具体类型参数填充的泛型类型参数也是如此：具体类型成为实现该 trait 的类型的一部分。当通过使用 trait 对象而遗忘类型时，无法知道用什么类型来填充泛型类型参数。

方法不是对象安全的 trait 的一个例子是标准库的 `Clone` trait。`Clone` trait 中 `clone` 方法的签名如下：

```rust
pub trait Clone {
    fn clone(&self) -> Self;
}
```

`String` 类型实现了 `Clone` trait，当我们在 `String` 的实例上调用 `clone` 方法时，会得到一个 `String` 实例。同样，如果我们在 `Vec<T>` 的实例上调用 `clone`，会得到一个 `Vec<T>` 实例。`clone` 的签名需要知道什么类型将代替 `Self`，因为那是返回类型。

当你尝试做违反 trait 对象对象安全规则的事情时，编译器会提示。例如，假设我们尝试实现清单 17-4 中的 `Screen` 结构体，用于持有实现 `Clone` trait 而非 `Draw` trait 的类型，如下所示：

```rust
pub struct Screen {
    pub components: Vec<Box<dyn Clone>>,
}
```

我们会得到这个错误：

```
error[E0038]: the trait `std::clone::Clone` cannot be made into an object
 --> src/lib.rs:2:5
  |
2 |     pub components: Vec<Box<dyn Clone>>,
  |     ^^^ the trait `std::clone::Clone` cannot be made into an object
  |
  = note: the trait cannot require that `Self : Sized`
```

这个错误意味着你不能以这种方式将此 trait 用作 trait 对象。有关对象安全的更多详细信息，请参阅 [Rust RFC 255](https://github.com/rust-lang/rfcs/blob/master/text/0255-object-safety.md)。

## 实现面向对象设计模式

状态模式是一种面向对象设计模式。该模式的核心在于：一个值具有一些内部状态，由一组状态对象表示，该值的行为会根据内部状态发生变化。状态对象共享功能：在 Rust 中，我们当然使用结构体和 trait，而不是对象和继承。每个状态对象负责自己的行为，并负责管理何时应转换为另一个状态。持有状态对象的值对状态的不同行为或何时在状态之间转换一无所知。

使用状态模式意味着当程序的业务需求发生变化时，我们不需要更改持有状态的值的代码或使用该值的代码。我们只需要更新其中一个状态对象内部的代码来更改其规则，或者也许添加更多状态对象。让我们来看看状态设计模式的示例以及如何在 Rust 中使用它。

我们将以增量方式实现博客文章工作流。博客的最终功能将如下所示：

- 1. 博客文章最初是一个空草稿。
- 2. 当草稿完成后，会请求对文章进行审核。
- 3. 当文章获批后，它会被发布。
- 4. 只有已发布的博客文章会返回要打印的内容，因此未获批的文章不会意外发布。

对文章尝试的任何其他更改都不应产生任何影响。例如，如果我们在请求审核之前尝试批准草稿博客文章，文章应保持为未发布的草稿。

清单 17-11 以代码形式展示了此工作流：这是我们将在名为 blog 的库 crate 中实现的 API 的示例用法。这目前还无法编译，因为我们尚未实现 blog crate。

```rust
use blog::Post;

fn main() {
 let mut post = Post::new();
 
 post.add_text("I ate a salad for lunch today");
 assert_eq!("", post.content());
 
 post.request_review();
 assert_eq!("", post.content());
 
 post.approve();
 assert_eq!("I ate a salad for lunch today", post.content());
}
```

清单 17-11：演示我们希望 blog crate 具有的所需行为的代码

我们希望允许用户使用 Post::new 创建新的草稿博客文章 1。然后，我们希望在文章处于草稿状态时允许向其中添加文本 2。如果我们在获批之前立即尝试获取文章的内容，则不应该发生任何事情，因为文章仍然是草稿。我们在代码中添加了 assert_eq! 以供演示 3。一个出色的单元测试将是断言草稿博客文章的 content 方法返回空字符串，但我们不会为本示例编写测试。

接下来，我们希望启用对文章的审核请求 4，并且在等待审核期间 content 返回空字符串 5。当文章获批 6 时，它应该被发布，这意味着调用 content 时将返回文章的文本 7。

请注意，我们与 crate 交互的唯一类型是 Post 类型。该类型将使用状态模式，并将持有一个值，该值将是三个状态对象之一，代表文章可能处于的各种状态——草稿、等待审核或已发布。从一个状态转换到另一个状态将在 Post 类型内部进行管理。状态会响应我们库的用户在 Post 类型上调用的方法而发生变化，但用户不需要直接管理状态更改。此外，用户不能在状态上犯错，例如在文章审核之前发布它。

## 定义 Post 并在草稿状态中创建新实例

让我们开始实现库吧！我们知道需要一个公共的 Post 结构体来保存一些内容，因此我们将从结构体的定义和一个关联的公共 new 函数开始，以创建 Post 的实例，如清单 17-12 所示。我们还将创建一个私有 State trait。然后 Post 将在名为 state 的私有字段中的 Option<T> 内部持有一个 Box<dyn State> 类型的 trait 对象。稍后你将了解 Option<T> 为何必要。

```rust
pub struct Post {
    state: Option<Box<dyn State>>,
    content: String,
}

impl Post {
    pub fn new() -> Post {
        Post {
            state: Some(Box::new(Draft {})),
            content: String::new(),
        }
    }
}

trait State {}

struct Draft {}

impl State for Draft {}
```

清单 17-12：Post 结构体的定义、创建新 Post 实例的 new 函数、State trait 和 Draft 结构体

`State` trait 定义了不同文章状态共享的行为，`Draft`、`PendingReview` 和 `Published` 状态都将实现 `State` trait。目前，该 trait 没有任何方法，我们将先定义 `Draft` 状态，因为这是我们希望文章开始时所处的状态。

当我们创建新的 `Post` 时，我们将其 state 字段设置为持有 `Box` 的 `Some` 值 ①。这个 `Box` 指向 `Draft` 结构体的新实例。这样可以确保每次创建 `Post` 的新实例时，它都会以草稿状态开始。由于 `Post` 的 state 字段是私有的，因此无法创建任何其他状态的 `Post`！在 `Post::new` 函数中，我们将 `content` 字段设置为一个新的空 `String` ②。

## 存储文章内容的文本

清单 17-11 显示，我们希望能够调用名为 `add_text` 的方法并向其传递一个 `&str`，然后将其添加到博客文章的文本内容中。我们将其实现为方法，而不是将 `content` 字段公开为 `pub`。这意味着我们以后可以实现一个方法来控制 `content` 字段数据的读取方式。`add_text` 方法非常简单，因此让我们将清单 17-13 中的实现添加到 `impl Post` 块中。

```rust
src/lib.rs

impl Post {
    // --snip--
    pub fn add_text(&mut self, text: &str) {
        self.content.push_str(text);
    }
}
```

*清单 17-13：实现 `add_text` 方法以向文章内容添加文本*

`add_text` 方法接受 `self` 的可变引用，因为我们正在更改正在调用 `add_text` 的 `Post` 实例。然后，我们在 `content` 中的 `String` 上调用 `push_str` 并传递 `text` 参数，将其添加到保存的内容中。此行为不依赖于文章所处的状态，因此不属于状态模式的一部分。`add_text` 方法根本不与 state 字段交互，但它是我们希望支持的行为的一部分。

## 确保草稿文章的内容为空

即使在我们调用 `add_text` 并向文章添加了一些内容之后，我们仍然希望 `content` 方法返回一个空字符串切片，因为文章仍处于草稿状态，如清单 17-11 中的 ③ 所示。目前，让我们用最简单的方法实现 `content` 方法来满足此要求：始终返回一个空字符串切片。我们将在以后实现更改文章状态以使其可发布的功能后再更改此行为。到目前为止，文章只能处于草稿状态，因此文章内容应始终为空。清单 17-14 显示了此占位符实现。

```rust
src/lib.rs

impl Post {
    // --snip--
```





pub fn content(&self) -> &str {
    ""
}
}
```

> 清单 17-14：为 Post 上的 content 方法添加一个始终返回空字符串切片的占位符实现

添加此 content 方法后，Listing 17-11 中直到该行处的所有内容都按预期工作。

## 请求对帖子进行评审会更改其状态

接下来，我们需要添加请求对帖子进行评审的功能，这应将其状态从 Draft 更改为 PendingReview。清单 17-15 显示了此代码。

```
src/lib.rs
impl Post {
    // --snip--
    pub fn request_review(&mut self) {
        if let Some(s) = self.state.take() {
            self.state = Some(s.request_review())
        }
    }
}

trait State {
    fn request_review(self: Box<Self>) -> Box<dyn State>;
}

struct Draft {}

impl State for Draft {
    fn request_review(self: Box<Self>) -> Box<dyn State> {
        Box::new(PendingReview {})
    }
}

struct PendingReview {}

impl State for PendingReview {
    fn request_review(self: Box<Self>) -> Box<dyn State> {
        self
    }
}
```

> 清单 17-15：在 Post 和 State trait 上实现 request_review 方法

我们为 Post 添加一个名为 request_review 的公共方法，它将获取 self 的可变引用。然后我们在 Post 的当前状态上调用一个内部 request_review 方法，这个第二个 request_review 方法会消耗当前状态并返回一个新状态。

我们已将 request_review 方法添加到 State trait；所有实现该 trait 的类型现在都需要实现 request_review 方法。请注意，方法的第一个参数不是 self、&self 或 &mut self，而是 self: Box<Self>。此语法表示该方法仅在对持有该类型的 Box 调用时有效。此语法获取 Box<Self> 的所有权，使旧状态失效，以便 Post 的状态值可以转换为新状态。

为了消耗旧状态，request_review 方法需要获取状态值的所有权。这时 Post 的 state 字段中的 Option 就派上用场了：我们调用 take 方法从 state 字段中取出 Some 值，并在其位置留下 None，因为 Rust 不允许结构体中有未填充的字段。这样我们就可以将状态值从 Post 中移出，而不是借用它。然后我们将把帖子的状态值设置为此操作的结果。

我们需要暂时将 state 设置为 None，而不是直接使用类似 self.state = self.state.request_review(); 的代码来设置它，以获取状态值的所有权。这确保在我们将旧状态转换为新状态后，Post 无法再使用旧状态值。

Draft 上的 request_review 方法需要返回一个新的、装箱的 PendingReview 结构体实例，它表示帖子正在等待评审时的状态。PendingReview 结构体也实现了 request_review 方法，但不执行任何转换。相反，当我们对已处于 PendingReview 状态的帖子请求评审时，它返回 self，因此它应保持在 PendingReview 状态。

现在我们可以开始看到状态模式的优势了：无论 Post 的状态值如何，request_review 方法都是相同的。每个状态都负责自己的规则。

我们将保持 Post 上的 content 方法不变，返回一个空字符串切片。现在我们可以拥有处于 PendingReview 状态的 Post，也可以拥有处于 Draft 状态的 Post，但我们希望在 PendingReview 状态下也有相同的行为。Listing 17-11 现在延伸到该行处。

## 添加更改 content 行为的 approve 方法

approve 方法将与 request_review 方法类似：它将把 state 设置为当前状态在该状态被批准时所说的它应该具有的值，如清单 17-16 所示。

```
impl Post {
    // --snip--

    pub fn approve(&mut self) {
        if let Some(s) = self.state.take() {
            self.state = Some(s.approve())
        }
    }
}

trait State {
    fn request_review(self: Box<Self>) -> Box<dyn State>;
    fn approve(self: Box<Self>) -> Box<dyn State>;
}

struct Draft {}
```

```rust
impl State for Draft {
    // --snip--
    fn approve(self: Box<Self>) -> Box<dyn State> {
        Box::new(Published)
    }
}

struct PendingReview {}

impl State for PendingReview {
    // --snip--
    fn approve(self: Box<Self>) -> Box<dyn State> {
        Box::new(Published)
    }
}

struct Published {}

impl State for Published {
    fn request_review(self: Box<Self>) -> Box<dyn State> {
        self
    }

    fn approve(self: Box<Self>) -> Box<dyn State> {
        self
    }
}
```

> 清单 17-16：在 `Post` 和 `State` trait 上实现 `approve` 方法

我们将 `approve` 方法添加到 `State` trait，并添加一个实现 `State` 的新结构体，即 `Published` 状态。

与 `request_review` 类似，如果我们在 `Draft` 上调用 `approve` 方法，它将没有效果，因为它会返回 `self`。当我们在 `PendingReview` 上调用 `approve` 时，它将返回 `Published` 结构体的一个新装箱实例。`Published` 结构体实现了 `State` trait，对于 `request_review` 方法和 `approve` 方法，它都返回自身，因为在这些情况下帖子应保持在 `Published` 状态。

现在我们需要更新 `Post` 上的 `content` 方法：如果状态是 `Published`，我们希望返回帖子 `content` 字段中的值；否则，我们希望返回一个空字符串切片，如清单 17-17 所示。

```rust
src/lib.rs
impl Post {
    // --snip--
    pub fn content(&self) -> &str {
        self.state.as_ref().unwrap().content(&self)
    }
    // --snip--
}
```

> 清单 17-17：更新 `Post` 上的 `content` 方法以委托给 `State` 上的 `content` 方法

因为目标是将所有这些规则保留在实现 State 的结构体内部，我们在 state 中的值上调用一个 content 方法，并将帖子实例（即 self）作为参数传递。然后我们返回在状态值上使用 content 方法所返回的值。

我们在 Option 上调用 as_ref 方法，因为我们想要 Option 内部值的引用，而不是值的所有权。因为 state 是 Option<Box<dyn State>>，当我们调用 as_ref 时，会返回一个 Option<&Box<dyn State>>。如果我们不调用 as_ref，就会报错，因为我们无法从函数参数的借用 &self 中移动 state。

然后我们调用 unwrap 方法，我们知道它绝不会 panic，因为我们知道 Post 上的方法确保在这些方法完成时，state 始终包含一个 Some 值。这是我们在第 165 页“编译器了解得比你多的情况”中讨论过的一种情况，当时我们知道 None 值永远不可能出现，即使编译器无法理解这一点。

此时，当我们在 &Box<dyn State> 上调用 content 时，解引用强制多态会对 & 和 box 生效，因此 content 方法最终将在实现 State trait 的类型上被调用。这意味着我们需要将 content 添加到 State trait 定义中，我们将在那里放置根据当前状态返回什么内容的逻辑，如清单 17-18 所示。

```
// --snip--
trait State {
    // --snip--
    fn content<'a>(&self, post: &'a Post) -> &'a str {
        ""
    }
}

// --snip--

struct Published {}

impl State for Published {
    // --snip--
    fn content<'a>(&self, post: &'a Post) -> &'a str {
        &post.content
    }
}
```

> 清单 17-18：将 content 方法添加到 State trait

我们为 content 方法添加一个返回空字符串切片的默认实现。这意味着我们不需要在 Draft 和 PendingReview 结构体上实现 content。Published 结构体将重写 content 方法并返回 post.content 中的值。

请注意，我们需要为此方法添加生命周期标注，如在第 10 章中讨论的那样。我们将对帖子的引用作为参数，并返回该帖子一部分的引用，因此返回引用的生命周期与 post 参数的生命周期相关。





我们完成了——清单 17-11 现在全部可用了！我们按照博客文章工作流的规则实现了状态模式。与规则相关的逻辑位于状态对象中，而不是分散在 `Post` 中。

## 状态模式的权衡

我们已经表明，Rust 能够实现面向对象的状态模式，以封装帖子在每个状态下应具有的不同行为。`Post` 上的方法对各种行为一无所知。由于我们组织代码的方式，我们只需查看一个地方就能了解已发布帖子的不同行为方式：即 `Published` 结构体上 `State` trait 的实现。

如果我们要创建一个不使用状态模式的替代实现，我们可能会改为在 `Post` 上的方法中，甚至在检查帖子状态并更改这些位置行为的 `main` 代码中使用 `match` 表达式。这意味着我们将不得不在多个地方查找，才能理解帖子处于已发布状态的所有影响！而且我们添加的状态越多，这种情况就会越严重：每个这样的 `match` 表达式都需要另一个分支。

使用状态模式时，`Post` 方法和使用 `Post` 的位置不需要 `match` 表达式，而要添加新状态，我们只需添加一个新结构体，并在该结构体上实现 trait 方法即可。

使用状态模式的实现易于扩展以添加更多功能。要了解使用状态模式的代码维护有多简单，请尝试以下几条建议：

- 添加一个 `reject` 方法，将帖子的状态从 `PendingReview` 改回 `Draft`。
- 要求调用两次 `approve` 后，状态才能更改为 `Published`。
- 仅当帖子处于 `Draft` 状态时，才允许用户添加文本内容。
  - 提示：让状态对象负责内容可能发生的变化，但不负责修改 `Post`。

状态模式的一个缺点是，由于状态实现了状态之间的转换，因此一些状态之间存在耦合。如果我们在 `PendingReview` 和 `Published` 之间添加另一个状态，例如 `Scheduled`，我们就必须更改 `PendingReview` 中的代码，使其转换到 `Scheduled` 而不是原来的目标。如果 `PendingReview` 在添加新状态时不需要更改，那工作量会更小，但那意味着要切换到另一种设计模式。

另一个缺点是，我们重复了一些逻辑。为了消除部分重复，我们可以尝试在 `State` trait 上为 `request_review` 和 `approve` 方法提供返回 self 的默认实现；然而，这将违反对象安全性，因为 trait 不知道具体的 self 究竟是什么。我们希望能够将 `State` 用作 trait 对象，因此需要其方法是对象安全的。

其他重复包括 `Post` 上 `request_review` 和 `approve` 方法的相似实现。这两种方法都将调用委托给 Option 中 state 字段的值上相同方法的实现，并将 state 字段的新值设置为结果。如果我们有很多遵循此模式的 Post 方法，可以考虑定义一个宏来消除重复（参见第 19 章中的“宏”部分）。

如果完全按照面向对象语言中定义的方式来实现状态模式，我们就无法充分发挥 Rust 的优势。让我们来看看可以对 blog crate 做哪些更改，使无效状态和转换变成编译时错误。

## 将状态和行为编码为类型

我们将向你展示如何重新思考状态模式，以获得不同的权衡。我们不会完全封装状态和转换，使外部代码对它们一无所知，而是将状态编码为不同的类型。因此，Rust 的类型检查系统会通过发出编译器错误来阻止在只允许使用已发布帖子的地方尝试使用草稿帖子。

让我们来看看清单 17-11 中 main 的第一部分：

```
src/main.rs
fn main() {
    let mut post = Post::new();

    post.add_text("I ate a salad for lunch today");
    assert_eq!("", post.content());
}
```

我们仍然允许使用 Post::new 创建处于草稿状态的新帖子，并能够向帖子内容添加文本。但与其在草稿帖子上拥有一个返回空字符串的 content 方法，不如直接让草稿帖子根本没有 content 方法。这样，如果我们尝试获取草稿帖子的内容，将得到一个编译器错误，告诉我们该方法不存在。因此，我们不可能在生产环境中意外显示草稿帖子的内容，因为那段代码甚至都无法编译。

清单 17-19 展示了 Post 结构体和 DraftPost 结构体的定义，以及它们各自的方法。

```
src/lib.rs
pub struct Post {
    content: String,
}

pub struct DraftPost {
    content: String,
}

impl Post {
    pub fn new() -> DraftPost {
        DraftPost {
            content: String::new(),
        }
    }

    pub fn content(&self) -> &str {
        &self.content
    }
}

impl DraftPost {
    pub fn add_text(&mut self, text: &str) {
        self.content.push_str(text);
    }
}
```

清单 17-19：带有 content 方法的 Post 和没有 content 方法的 DraftPost

Post 和 DraftPost 结构体都有一个私有的 content 字段，用于存储博客文章文本。这些结构体不再有 state 字段，因为我们将状态的编码转移到了结构体的类型上。Post 结构体将表示已发布的帖子，并带有一个返回内容的 content 方法。

我们仍然有 Post::new 函数，但它返回的不是 Post 实例，而是 DraftPost 实例。由于 content 是私有的，且没有任何函数返回 Post，目前无法创建 Post 的实例。

DraftPost 结构体有一个 add_text 方法，因此我们可以像以前一样向 content 添加文本，但请注意，DraftPost 没有定义 content 方法！现在程序确保所有帖子都从草稿帖子开始，且草稿帖子的内容不可用于显示。任何试图绕过这些限制的行为都会导致编译器错误。

## 将转换实现为转换为不同的类型

那么，我们如何获得已发布的帖子呢？我们希望强制执行一条规则：草稿帖子必须经过审核和批准后才能发布。处于待审核状态的帖子仍然不应显示任何内容。让我们通过添加另一个结构体 PendingReviewPost，在 DraftPost 上定义 request_review 方法以返回 PendingReviewPost，并在 PendingReviewPost 上定义 approve 方法以返回 Post，来实现这些约束，如清单 17-20 所示。

```
impl DraftPost {
    // --snip--

    pub fn request_review(self) -> PendingReviewPost {
        PendingReviewPost {
            content: self.content,
        }
    }
}

pub struct PendingReviewPost {
    content: String,
}

impl PendingReviewPost {
    pub fn approve(self) -> Post {
        Post {
            content: self.content,
        }
    }
}
```

清单 17-20：一个 *PendingReviewPost*，它是 *通过在 DraftPost 上调用 request_review 创建的*，*以及一个将 PendingReviewPost 转换为已发布帖子的 approve 方法*

request_review 和 approve 方法获取 self 的所有权，从而消耗 DraftPost 和 PendingReviewPost 实例，并分别将它们转换为 PendingReviewPost 和已发布的 Post。这样一来，在对它们调用 request_review 之后，就不会有任何残留的 DraftPost 实例了，以此类推。PendingReviewPost 结构体上没有定义 content 方法，因此尝试读取其内容会导致编译器错误，与 DraftPost 类似。由于获得带有 content 方法定义的已发布 Post 实例的唯一方法是在 PendingReviewPost 上调用 approve 方法，而获得 PendingReviewPost 的唯一方法是在 DraftPost 上调用 request_review 方法，我们现在已将博客文章工作流编码到了类型系统中。

但我们也需要对 main 做一些小的更改。request_review 和 approve 方法返回新实例，而不是修改它们被调用的结构体，因此我们需要添加更多 let post = 遮蔽赋值来保存返回的实例。我们也不能再有关于草稿帖子和待审核帖子内容为空字符串的断言，也不再需要它们：我们无法再编译尝试使用这些状态下帖子内容的代码了。main 中的更新代码如清单 17-21 所示。

```
src/main.rs

use blog::Post;

fn main() {
    let mut post = Post::new();

    post.add_text("I ate a salad for lunch today");

    let post = post.request_review();

    let post = post.approve();

    assert_eq!("I ate a salad for lunch today", post.content());
}
```

清单 17-21：对 main 进行修改以使用博客文章工作流的新实现

我们需要对 main 所做的重新赋值 post 的更改意味着，此实现不再完全遵循面向对象状态模式：状态之间的转换不再完全封装在 Post 实现中。然而，我们的收获是，由于类型系统和类型检查，无效状态现在已成为不可能。





发生在编译时！这确保了某些错误，例如未发布帖子的内容显示，会在进入生产环境之前被发现。

尝试我们在本节开头提到的博客 crate 中 Listing 17-20 之后建议的额外要求的任务，看看你对这个版本代码的设计有什么看法。请注意，此设计中可能已经完成了一些任务。

我们已经看到，尽管 Rust 能够实现面向对象设计模式，但其他模式，例如将状态编码到类型系统中，在 Rust 中也可用。这些模式有不同的权衡。尽管你可能非常熟悉面向对象模式，但重新思考问题以利用 Rust 的特性可以带来好处，例如在编译时防止某些错误。由于面向对象语言没有的某些特性（如所有权），面向对象模式在 Rust 中不一定总是最佳解决方案。

### 摘要

无论你读完本章后是否认为 Rust 是面向对象语言，你现在都知道可以使用 trait 对象来获得 Rust 中的一些面向对象特性。动态分发可以用少量运行时性能作为代价，为你的代码提供一些灵活性。你可以利用这种灵活性来实现有助于代码可维护性的面向对象模式。Rust 还具有面向对象语言没有的其他特性，如所有权。面向对象模式不一定总是利用 Rust 优势的最佳方式，但它是一个可用的选项。

接下来，我们将探讨模式，这是 Rust 实现大量灵活性的另一项特性。我们在书中简要地看过它们，但尚未看到它们的全部能力。让我们开始吧！

# 18

# 模式与匹配

![](img/bbd319a26287a2bfc6b979b7d4f184a4_426_0.png)

模式是 Rust 中用于匹配类型（无论是复杂还是简单）结构的一种特殊语法。将模式与 `match` 表达式和其他构造结合使用，可以让你更好地控制程序的控制流。模式由以下内容的某种组合构成：

- 字面量
- 解构的数组、枚举、结构体或元组
- 变量
- 通配符
- 占位符

这些组件描述了我们正在处理的数据的形状，然后我们将其与值进行匹配，以确定我们的程序是否拥有继续运行特定代码片段所需的正确数据。

要使用模式，我们将其与某个值进行比较。如果模式与值匹配，我们就在代码中使用该值的部分。回想第 6 章中使用模式的 match 表达式，例如硬币分类机示例。如果值符合模式的形状，我们可以使用命名的部分。如果不符合，与模式关联的代码将不会运行。

本章是关于模式的所有内容的参考。我们将介绍可以使用模式的有效位置、可反驳模式与不可反驳模式的区别，以及你可能会看到的不同种类的模式语法。到本章结束时，你将知道如何使用模式以清晰的方式表达许多概念。

### 可以使用模式的所有位置

模式在 Rust 的许多地方出现，而且你一直在使用它们，却浑然不觉！本节讨论了模式有效的所有位置。

### match 分支

如第 6 章所讨论，我们在 match 表达式的分支中使用模式。从形式上讲，match 表达式定义为关键字 match、要匹配的值，以及一个或多个 match 分支，每个分支由一个模式和一个表达式组成，如果值与该分支的模式匹配，则运行该表达式，如下所示：

```rust
match VALUE {
    PATTERN => EXPRESSION,
    PATTERN => EXPRESSION,
    PATTERN => EXPRESSION,
}
```

match 表达式的一个要求是它们需要是穷尽的，也就是说，必须考虑 match 表达式中值的所有可能性。确保你已覆盖每种可能性的一种方法是为最后一个分支提供一个兜底模式：例如，一个匹配任何值的变量名永远不会失败，因此涵盖了所有剩余情况。

特定的模式 `_` 会匹配任何内容，但它从不绑定到变量，因此通常用于最后一个 match 分支。例如，当你想要忽略任何未指定的值时，`_` 模式很有用。我们将在第 409 页的“在模式中忽略值”中更详细地介绍 `_` 模式。

### 条件 if let 表达式

在第 6 章中，我们讨论了如何使用 if let 表达式，主要是作为编写仅匹配一种情况的 match 的等价形式的更简短方法。可选地，if let 可以有一个相应的 else，包含在 if let 中的模式不匹配时要运行的代码。

清单 18-1 表明，还可以混合使用 if let、else if 和 else if let 表达式。这样做比 match 表达式更具灵活性，因为 match 表达式只能表达一个要与模式比较的值。此外，一系列 if let、else if 和 else if let 分支中的条件不需要彼此相关。

清单 18-1 中的代码显示了一系列用于决定背景颜色的条件检查。对于此示例，我们创建了带有硬编码值的变量，实际程序可能会从用户输入中接收这些值。

src/main.rs

```rust
fn main() {
    let favorite_color: Option<&str> = None;
    let is_tuesday = false;
    let age: Result<u8, _> = "34".parse();
    if let Some(color) = favorite_color {
        println!("Using your favorite color, {}, as the background", color);
    } else if is_tuesday {
        println!("Tuesday is green day!");
    } else if let Ok(age) = age {
        if age > 30 {
            println!("Using purple as the background color");
        } else {
            println!("Using orange as the background color");
        }
    } else {
        println!("Using blue as the background color");
    }
}
```

清单 18-1：混合使用 if let、else if、else if let 和 else

如果用户指定了喜欢的颜色 ❶，则该颜色为背景色 ②。如果今天是星期二 ③，则背景色为绿色 ④。如果用户以字符串形式指定年龄并且我们可以成功将其解析为数字 ⑤，则颜色根据数字的值 ⑥ 为紫色 ⑦ 或橙色 ⑧。如果这些条件都不适用 ⑩，则背景色为蓝色 ⑪。这种条件结构让我们能够支持复杂的要求。使用我们这里的硬编码值，此示例将打印 Using purple as the background color。

你可以看到，if let 也可以像 match 分支一样引入 shadow 变量：第 ⑤ 行 if let Ok(age) = age 引入了一个新的 shadow age 变量，其中包含 Ok 变体中的值。这意味着我们需要将 if age > 30 条件 ⑥ 放在该块中：我们不能将这两个条件合并为 if let Ok(age) = age && age > 30。我们想要与 30 进行比较的 shadow age 变量，直到新作用域以花括号开始才有效。

使用 if let 表达式的缺点是编译器不会检查穷尽性，而 match 表达式会。如果我们省略了最后一个 else 块 ⑩，从而遗漏了对某些情况的处理，编译器不会提醒我们可能的逻辑错误。

### while let 条件循环

与 if let 结构相似，while let 条件循环允许 while 循环运行，只要模式继续匹配即可。清单 18-2 中的示例展示了一个 while let 循环，它使用 vector 作为栈，并以与压入顺序相反的顺序打印 vector 中的值。

```rust
let mut stack = Vec::new();

stack.push(1);
stack.push(2);
stack.push(3);

while let Some(top) = stack.pop() {
    println!("{}", top);
}
```

> *清单 18-2：使用 while let 循环打印值，只要 stack.pop() 返回 Some*

此示例打印 3、2，然后是 1。pop 方法从 vector 中取出最后一个元素并返回 Some(value)。如果 vector 为空，pop 返回 None。只要 pop 返回 Some，while 循环就会继续运行其块中的代码。当 pop 返回 None 时，循环停止。我们可以使用 while let 将栈中的每个元素都弹出。

### for 循环

在第 3 章中，我们提到 for 循环是 Rust 代码中最常见的循环结构，但我们尚未讨论 for 接受的模式。在 for 循环中，模式是紧跟在关键字 for 后面的值，因此在 for x in y 中，x 是模式。

清单 18-3 演示了如何在 for 循环中使用模式来解构（或拆分）元组作为 for 循环的一部分。

```rust
let v = vec!["a", 'b', "c"];

for (index, value) in v.iter().enumerate() {
    println!("{} is at index {}", value, index);
}
```

> *清单 18-3：在 for 循环中使用模式来解构元组*

清单 18-3 中的代码将打印以下内容：

```
a is at index 0
b is at index 1
c is at index 2
```

我们使用 enumerate 方法来调整迭代器，以生成一个值及其在迭代器中的索引，并将其放入元组中。第一次调用



enumerate 生成元组 `(0, 'a')`。当此值与模式 `(index, value)` 匹配时，`index` 将为 `0`，`value` 将为 `'a'`，从而打印输出的第一行。

## let 语句

在本章之前，我们仅明确讨论过将模式与 `match` 和 `if let` 一起使用，但实际上，我们在其他地方也使用过模式，包括在 `let` 语句中。例如，考虑这种使用 `let` 的简单变量赋值：

```
let x = 5;
```

在本书中，我们已经这样成百上千次地使用了 `let`，尽管你可能没有意识到，但你一直在使用模式！更正式地说，`let` 语句如下所示：

```
let PATTERN = EXPRESSION;
```

在类似 `let x = 5;` 的语句中，`PATTERN` 位置是一个变量名，变量名只是模式的一种特别简单的形式。Rust 将表达式与模式进行比较，并分配它找到的任何名称。因此，在 `let x = 5;` 示例中，`x` 是一个模式，意思是“将此处匹配的内容绑定到变量 `x`。因为名称 `x` 是整个模式，这个模式实际上意味着“无论值是什么，都将所有内容绑定到变量 `x`。”

要更清楚地看到 `let` 的模式匹配特性，请考虑清单 18-4，它使用带有 `let` 的模式来解构元组。

```
let (x, y, z) = (1, 2, 3);
```

清单 18-4: 使用模式解构元组并一次创建三个变量

在这里，我们将元组与模式进行匹配。Rust 将值 `(1, 2, 3)` 与模式 `(x, y, z)` 进行比较，发现值与模式匹配，因此 Rust 将 `1` 绑定到 `x`，将 `2` 绑定到 `y`，将 `3` 绑定到 `z`。你可以将这个元组模式视为在其中嵌套了三个单独的变量模式。

如果模式中的元素数量与元组中的元素数量不匹配，则整体类型将不匹配，我们会得到编译器错误。例如，清单 18-5 展示了尝试将包含三个元素的元组解构为两个变量的尝试，这行不通。

```
let (x, y) = (1, 2, 3);
```

清单 18-5: 构建的模式中变量数量与元组中的元素数量不匹配

尝试编译此代码会导致以下类型错误：

```
error[E0308]: mismatched types
--> src/main.rs:2:9
let (x, y) = (1, 2, 3);
^^^^^^ expected a tuple with 3 elements, found one with 2 elements

= note: expected type `((integer), {integer}, {integer})`
      found type `(_, _)`
```

如果我们想忽略元组中的一个或多个值，可以使用 `_` 或 `..`，如你将在“模式中忽略值”第 409 页中看到。如果问题是模式中的变量太多，解决方案是通过删除变量使类型匹配，以便变量数量等于元组中的元素数量。

## 函数参数

函数参数也可以是模式。清单 18-6 中的代码声明了一个名为 foo 的函数，它接受一个名为 x 且类型为 i32 的参数，到现在应该看起来很熟悉了。

```rust
fn foo(x: i32) {
    // code goes here
}
```

清单 18-6: 函数签名在参数中使用模式

x 部分是一个模式！就像我们使用 let 那样，我们可以将函数参数中的元组与模式匹配。清单 18-7 在将元组传递给函数时拆分其中的值。

```rust
src/main.rs
fn print_coordinates(&(x, y): &(i32, i32)) {
    println!("Current location: ({}, {})", x, y);
}

fn main() {
    let point = (3, 5);
    print_coordinates(&point);
}
```

清单 18-7: 具有解构元组的参数的函数

此代码打印 Current location: (3, 5)。值 &(3, 5) 与模式 &(x, y) 匹配，因此 x 是值 3，y 是值 5。

我们也可以以与函数参数列表相同的方式在闭包参数列表中使用模式，因为闭包与函数类似，如第 13 章中所讨论。

到目前为止，你已经看到了几种使用模式的方式，但模式在每个可使用它们的地方并不以相同的方式工作。在某些地方，模式必须是不可反驳的；在其他情况下，它们可以是可反驳的。我们将在下一节讨论这两个概念。

## 可反驳性：模式是否可能匹配失败

模式有两种形式：可反驳和不可反驳。对于任何可能传递的值都会匹配的模式是 _不可反驳的_。例如，语句 `let x = 5;` 中的 `x`，因为 `x` 匹配任何内容，因此不可能匹配失败。对于某些可能的值可能匹配失败的模式是 _可反驳的_。例如，表达式 `if let Some(x) = a_value` 中的 `Some(x)`，因为如果 `a_value` 变量中的值是 `None` 而不是 `Some`，则 `Some(x)` 模式将不匹配。

函数参数、`let` 语句和 `for` 循环只能接受不可反驳的模式，因为当值不匹配时，程序无法做任何有意义的事情。`if let` 和 `while let` 表达式只接受可反驳的模式，因为根据定义，它们旨在处理可能的失败：条件功能在于其能够根据成功或失败执行不同操作的能力。

通常，你不必担心可反驳模式和不可反驳模式之间的区别；但是，你需要熟悉可反驳性的概念，以便在错误消息中看到它时能够做出反应。在这些情况下，你需要根据代码的预期行为，更改模式或使用模式的结构。

让我们看一个示例，看看当我们尝试在 Rust 要求不可反驳模式的地方使用可反驳模式（反之亦然）时会发生什么。清单 18-8 显示了一个 let 语句，但我们为模式指定了 `Some(x)`，这是一个可反驳模式。如你所料，此代码无法编译。

```
let Some(x) = some_option_value;
```

清单 18-8: 尝试将可反驳模式与 let 一起使用

如果 `some_option_value` 是 `None` 值，它将无法匹配模式 `Some(x)`，这意味着该模式是可反驳的。但是，`let` 语句只能接受不可反驳的模式，因为代码无法对 `None` 值做任何有效的事情。在编译时，Rust 会抱怨我们尝试在需要不可反驳模式的地方使用可反驳模式：

```
error[E0005]: refutable pattern in local binding: `None` not covered
-->
|
3 | let Some(x) = some_option_value;
|  ^^^^^^^^^^^^^^^^^ pattern `None` not covered
```

因为我们没有（也无法！）用模式 `Some(x)` 覆盖每个有效值，Rust 理所当然地产生了一个编译器错误。

要解决在需要不可反驳模式时却拥有可反驳模式的问题，我们可以更改使用模式的代码：不使用 `let`，而是使用 `if let`。然后，如果模式不匹配，代码将只跳过花括号中的代码，从而获得一种有效继续的方式。清单 18-9 展示了如何修复清单 18-8 中的代码。

```
if let Some(x) = some_option_value {
    println!("{}", x);
}
```

清单 18-9: 使用 if let 和带有可反驳模式的块而不是 let

我们给代码留了一个后路！此代码完全有效，尽管这意味着如果使用不可反驳模式，将收到错误。如果我们给 if let 一个始终匹配的模式，例如 x，如清单 18-10 所示，它将无法编译。

```
if let x = 5 {
    println!("{}", x);
};
```

清单 18-10: 尝试将不可反驳模式与 if let 一起使用

Rust 抱怨将 if let 与不可反驳模式一起使用没有意义：

```
error[E0162]: irrefutable if-let pattern
 --> canon::2:8
2 | if let x = 5 {
  |    ^ irrefutable pattern
```

出于这个原因，match 分支必须使用可反驳模式，最后一个分支除外，最后一个分支应使用不可反驳模式匹配任何剩余值。Rust 允许我们在只有一个分支的 match 中使用不可反驳模式，但此语法并不特别有用，可以用更简单的 let 语句替换。

现在你知道在哪里使用模式以及可反驳模式和不可反驳模式之间的区别了，让我们介绍可以用来创建模式的所有语法。

## 模式语法

在本书中，你已经看到了多种模式的示例。在本节中，我们收集了模式中有效的所有语法，并讨论你可能想要使用每种语法的原因。

### 匹配字面量

如你在第 6 章中所见，可以直接将模式与字面量匹配。以下代码给出了一些示例：

```
let x = 1;

match x {
    1 => println!("one"),
    2 => println!("two"),
```

    3 => println!("three"),
    _ => println!("anything"),
}

这段代码打印 one，因为 x 中的值是 1。当你希望代码在收到特定具体值时采取行动时，这种语法很有用。

## 匹配命名变量

命名变量是可匹配任何值的不可反驳模式，在本书中我们已经多次使用它们。但是，在 match 表达式中使用命名变量时会有一个复杂情况。因为 match 会开启一个新作用域，在 match 表达式内部作为模式一部分声明的变量会遮蔽与 match 构造外部同名的变量，这与所有变量的情况相同。在清单 18-11 中，我们声明了一个名为 x 且值为 Some(5) 的变量和一个名为 y 且值为 10 的变量。然后我们在值 x 上创建一个 match 表达式。查看 match 分支中的模式和末尾的 println!，并尝试在运行此代码或继续阅读之前弄清楚代码会打印什么。

src/main.rs

```rust
fn main() {
    let x = Some(5);
    let y = 10;

    match x {
        Some(50) => println!("Got 50"),
        Some(y) => println!("Matched, y = {:?}", y),
        _ => println!("Default case, x = {:?}", x),
    }

    println!("at the end: x = {:?}, y = {:?}", x, y);
}
```

清单 18-11：引入遮蔽变量 y 的 match 表达式

让我们逐步了解 match 表达式运行时发生的情况。第一个 match 分支中的模式不匹配 x 的定义值，因此代码继续执行。

第二个 match 分支中的模式引入了一个名为 y 的新变量，它将匹配 Some 内部的任何值。因为我们在 match 表达式内部处于一个新作用域中，这是一个新的 y 变量，而不是我们在开头声明的值为 10 的 y。这个新的 y 绑定将匹配 Some 内部的任何值，而这正是 x 中拥有的值。因此，这个新的 y 绑定到 x 中 Some 的内部值。该值是 5，所以该分支的表达式执行并打印 Matched, y = 5。

如果 x 是 None 值而不是 Some(5)，前两个分支中的模式都不会匹配，因此该值将匹配下划线。我们没有在下划线分支的模式中引入 x 变量，因此表达式中的 x 仍然是外部未被遮蔽的 x。在这种情况下，match 将打印 Default case, x = None。

当 match 表达式完成时，其作用域结束，内部 y 的作用域也随之结束。最后的 println! 产生 at the end: x = Some(5), y = 10。

要创建一个比较外部 x 和 y 值的 match 表达式，而不是引入遮蔽变量，我们需要改用 match guard 条件。我们将在“使用 match guard 的额外条件”第 413 页中讨论 match guards。

## 多个模式

在 match 表达式中，你可以使用 | 语法匹配多个模式，它表示或。例如，以下代码将 x 的值与 match 分支进行匹配，第一个分支有一个或选项，这意味着如果 x 的值匹配该分支中的任何一个值，该分支的代码将运行：

```rust
let x = 1;

match x {
    1 | 2 => println!("one or two"),
    3 => println!("three"),
    _ => println!("anything"),
}
```

这段代码打印 one or two。

## 使用 ..= 语法匹配值范围

..= 语法允许我们匹配一个包含边界的值范围。在以下代码中，当模式匹配范围内的任何值时，该分支将执行：

```rust
let x = 5;

match x {
    1..=5 => println!("one through five"),
    _ => println!("something else"),
}
```

如果 x 是 1、2、3、4 或 5，第一个分支将匹配。这种语法比使用 | 运算符来表达相同的想法更方便；如果使用 |，我们将不得不指定 1 | 2 | 3 | 4 | 5，而不是 1..=5。指定范围要短得多，尤其是当我们想要匹配例如 1 到 1,000 之间的任何数字时！

范围仅允许用于数值或 char 值，因为编译器会在编译时检查范围不是空的。Rust 能够判断范围是否为空的唯一类型是 char 和数值类型。

以下是使用 char 值范围的示例：

```rust
let x = 'c';
match x {
    'a'..='j' => println!("early ASCII letter"),
    'k'..='z' => println!("late ASCII letter"),
    _ => println!("something else"),
}
```

Rust 可以判断 c 在第一个模式的范围内，并打印 early ASCII letter。

## 解构以拆分值

我们也可以使用模式来解构结构体、枚举、元组和引用，以使用这些值的不同部分。让我们逐一介绍每个值。

### 解构结构体

清单 18-12 显示了一个带有 x 和 y 两个字段的 `Point` 结构体，我们可以使用带有 let 语句的模式将其拆分。

src/main.rs

```rust
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p = Point { x: 0, y: 7 };

    let Point { x: a, y: b } = p;
    assert_eq!(0, a);
    assert_eq!(7, b);
}
```

清单 18-12：将结构体的字段解构为单独的变量

这段代码创建与 p 结构体的 x 和 y 字段的值匹配的变量 a 和 b。此示例表明，模式中的变量名称不必与结构体的字段名称匹配。但是，通常希望变量名称与字段名称匹配，以便更容易记住哪些变量来自哪些字段。

因为让变量名称与字段匹配很常见，并且编写 `let Point { x: x, y: y } = p;` 包含大量重复，因此存在匹配结构体字段的简写：你只需要列出结构体字段的名称，从模式中创建的变量将具有相同的名称。清单 18-13 显示的代码与清单 18-12 中的代码行为相同，但 let 模式中创建的变量是 x 和 y，而不是 a 和 b。

src/main.rs

```rust
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p = Point { x: 0, y: 7 };

    let Point { x, y } = p;
    assert_eq!(0, x);
    assert_eq!(7, y);
}
```

清单 18-13：使用结构体字段简写解构结构体字段

这段代码创建与 p 变量的 x 和 y 字段匹配的变量 x 和 y。结果是变量 x 和 y 包含来自 p 结构体的值。

我们还可以作为结构体模式的一部分解构字面值，而不是为所有字段创建变量。这样做允许我们测试某些字段的特定值，同时创建变量来解构其他字段。

清单 18-14 显示了一个 match 表达式，它将 Point 值分为三种情况：直接位于 x 轴上的点（当 y = 0 时为真）、位于 y 轴上的点（x = 0）或两者皆不。

src/main.rs

```rust
fn main() {
    let p = Point { x: 0, y: 7 };

    match p {
        Point { x, y: 0 } => println!("On the x axis at {}", x),
        Point { x: 0, y } => println!("On the y axis at {}", y),
        Point { x, y } => println!("On neither axis: ({} , {})", x, y),
    }
}
```

清单 18-14：在一个模式中解构并匹配字面值

第一个分支将通过指定 y 字段匹配（如果其值与字面值 0 匹配）来匹配任何位于 x 轴上的点。该模式仍然创建一个我们可以在此分支代码中使用的 x 变量。

同样，第二个分支通过指定 x 字段匹配（如果其值为 0）来匹配任何位于 y 轴上的点，并为 y 字段的值创建一个变量 y。第三个分支不指定任何字面值，因此它匹配任何其他 Point 并为 x 和 y 字段创建变量。

在此示例中，值 p 因为 x 包含 0 而匹配第二个分支，因此此代码将打印 On the y axis at 7。

### 解构枚举

我们在本书前面已经解构过枚举，例如，在第 107 页的清单 6-5 中解构了 Option<i32>。我们没有明确提到的一个细节是，解构枚举的模式应该与枚举中存储的数据定义方式相对应。例如，在清单 18-15 中，我们使用第 100 页清单 6-2 中的 Message 枚举，并编写带有将解构每个内部值的模式的 match。




## 清单 18-15：解构持有不同类型值的枚举变体

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

fn main() {
    let msg = Message::ChangeColor(0, 160, 255);
    match msg {
        Message::Quit => {
            println!("The Quit variant has no data to destructure.")
        },
        Message::Move { x, y } => {
            println!(
                "Move in the x direction {} and in the y direction {}",
                x,
                y
            );
        },
        Message::Write(text) => println!("Text message: {}", text),
        Message::ChangeColor(r, g, b) => {
            println!(
                "Change the color to red {}, green {}, and blue {}",
                r,
                g,
                b
            )
        }
    }
}
```

这段代码将打印 Change the color to red 0, green 160, and blue 255。尝试更改 msg ① 的值，以查看其他分支中的代码运行。

对于不带任何数据的枚举变体，例如 Message::Quit ②，我们无法再进一步解构该值。我们只能匹配字面量 Message::Quit 值，且该模式中没有变量。

对于类结构体的枚举变体，例如 Message::Move ③，我们可以使用与匹配结构体时指定的模式相似的模式。在变体名称之后，我们放置花括号，然后列出带有变量的字段，以便拆分各个部分以在此分支的代码中使用。这里我们使用了与清单 18-13 中相同的简写形式。

对于类元组的枚举变体，例如持有一个元素元组 ⑤ 的 Message::Write ④ 和持有三个元素元组 ⑥ 的 Message::ChangeColor，该模式与我们用于匹配元组时指定的模式相似。模式中的变量数量必须与我们匹配的变体中的元素数量相匹配。

## 解构嵌套结构体和枚举

到目前为止，我们所有的示例都是匹配只有一层深度的结构体或枚举。匹配也可以用于嵌套项！

例如，我们可以重构清单 18-15 中的代码，以在 ChangeColor 消息中支持 RGB 和 HSV 颜色，如清单 18-16 所示。

```rust
enum Color {
    Rgb(i32, i32, i32),
    Hsv(i32, i32, i32)
}

enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(Color),
}

fn main() {
    let msg = Message::ChangeColor(Color::Hsv(0, 160, 255));

    match msg {
        Message::ChangeColor(Color::Rgb(r, g, b)) => {
            println!(
                "Change the color to red {}, green {}, and blue {}",
                r,
                g,
                b
            )
        }
        Message::ChangeColor(Color::Hsv(h, s, v)) => {
            println!(
                "Change the color to hue {}, saturation {}, and value {}",
                h,
                s,
                v
            )
        }
        _ => ()
    }
}
```

## 清单 18-16：匹配嵌套枚举

`match` 表达式中第一个分支的模式匹配包含 `Color::Rgb` 变体的 `Message::ChangeColor` 枚举变体；然后该模式绑定到三个内部 `i32` 值。第二个分支的模式也匹配 `Message::ChangeColor` 枚举变体，但内部枚举匹配的是 `Color::Hsv` 变体。尽管涉及两个枚举，我们仍可以在一个 match 表达式中指定这些复杂条件。

## 解构结构体和元组

我们可以以更复杂的方式混合、匹配和嵌套解构模式。以下示例展示了一个复杂的解构，其中我们将结构体和元组嵌套在元组内部，并解构出所有原始值：

```rust
let ((feet, inches), Point(x, y)) = ((3, 10), Point{ x: 3, y: -10 });
```

这段代码让我们将复杂类型拆分为组成部分，以便我们可以单独使用感兴趣的值。

使用模式进行解构是一种方便的方式，用于分别使用值的各个部分，例如结构体中每个字段的值。

## 在模式中忽略值

你已经看到，在模式中忽略值有时很有用，例如在 `match` 的最后一个分支中，以获得一个实际上不做任何事情但涵盖所有剩余可能值的兜底分支。在模式中忽略整个值或值的一部分有几种方法：使用 `_` 模式（你已经见过）、在另一个模式中使用 `_` 模式、使用以下划线开头的名称，或使用 `..` 来忽略值的其余部分。让我们探讨如何以及为何使用每种模式。

## 使用 _ 忽略整个值

我们已将下划线（`_`）用作通配符模式，它会匹配任何值但不绑定到该值。尽管 `_` 模式作为 `match` 表达式中的最后一个分支特别有用，但我们可以在任何模式中使用它，包括函数参数，如清单 18-17 所示。

```rust
src/main.rs

fn foo(x: i32, y: i32) {
    println!("This code only uses the y parameter: {}", y);
}

fn main() {
    foo(3, 4);
}
```

*清单 18-17：在函数签名中使用 `_`*

这段代码将完全忽略作为第一个参数传递的值 3，并将打印 *这段代码仅使用 y 参数：4*。

在大多数情况下，当你不再需要某个特定的函数参数时，你会修改签名，使其不包含未使用的参数。在某些情况下，忽略函数参数可能 *特别* 有用，例如，在实现 trait 时，你需要某种类型签名，但你的实现中的函数体不需要其中一个参数。编译器随后不会警告未使用的函数参数，就像如果你使用了名称一样。

## 使用嵌套 _ 忽略值的一部分

我们还可以在另一个模式中使用 `_` 来仅忽略值的一部分，例如，当我们想要测试值的一部分但对要运行的相应代码中的其他部分没有用处时。清单 18-18 显示了负责管理设置值的代码。业务要求是，用户不应被允许覆盖设置的现有自定义，但可以取消设置，并在设置当前未设置时为其赋值。

```rust
let mut setting_value = Some(5);
let new_setting_value = Some(10);

match (setting_value, new_setting_value) {
    (Some(_), Some(_)) => {
        println!("Can’t overwrite an existing customized value");
    }
    _ => {
        setting_value = new_setting_value;
    }
}

println!("setting is {:?}", setting_value);
```

> *清单 18-18：在匹配 Some 变体的模式中使用下划线，当我们不需要使用 Some 内部的值时*

这段代码将打印 `Can’t overwrite an existing customized value`，然后打印 `setting is Some(5)`。在第一个 match 分支中，我们不需要匹配或使用任一 `Some` 变体内部的值，但我们需要测试 `setting_value` 和 `new_setting_value` 都是 `Some` 变体的情况。在这种情况下，我们打印不更改 `setting_value` 的原因，并且它不会被更改。

在所有其他情况下（如果 `setting_value` 或 `new_setting_value` 之一为 `None`），由第二个分支中的 `_` 模式表示，我们希望允许 `new_setting_value` 成为 `setting_value`。

我们还可以在一个模式的多个位置使用下划线来忽略特定值。清单 18-19 展示了忽略五个元素元组中第二个和第四个值的示例。

```rust
let numbers = (2, 4, 8, 16, 32);

match numbers {
    (first, _, third, _, fifth) => {
        println!("Some numbers: {}, {}, {}", first, third, fifth)
    },
}
```

> *清单 18-19：忽略元组的多个部分*

这段代码将打印 `Some numbers: 2, 8, 32,`，并且值 4 和 16 将被忽略。

## 通过以下划线开头的名称忽略未使用的变量

如果你创建了一个变量但在任何地方都不使用它，Rust 通常会发出警告，因为这可能是一个错误。但有时创建一个你暂时不会使用的变量很有用，例如在进行原型设计或刚开始一个项目时。在这种情况下，你可以通过将变量名以下划线开头来告诉 Rust 不要警告未使用的变量。在清单 18-20 中，我们创建了两个未使用的变量，但当我们运行这段代码时，我们应该只收到关于其中一个变量的警告。

```rust
fn main() {
    let _x = 5;
    let y = 10;
}
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_442_0.png)

这里我们会收到关于未使用变量 y 的警告，但不会收到关于未使用以下划线开头的变量的警告。

请注意，仅使用 _ 与使用以下划线开头的名称之间存在微妙的区别。语法 _x 仍然将值绑定到变量，而 _ 根本不绑定。为了展示这种区别重要的情况，清单 18-21 将为我们提供一个错误。

```rust
let s = Some(String::from("Hello!"));

if let Some(_s) = s {
    println!("found a string");
}

println!("{:?}", s);
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_442_1.png)

我们会收到一个错误，因为 s 值仍然会被移动到 _s，这阻止我们再次使用 s。然而，单独使用下划线永远不会绑定到值。清单 18-22 将在没有任何错误的情况下编译，因为 s 没有被移动到 _。

```rust
let s = Some(String::from("Hello!"));

if let Some(_) = s {
    println!("found a string");
}

println!("{:?}", s);
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_442_2.png)

这段代码工作正常，因为我们从未将 s 绑定到任何东西；它没有被移动。




## 忽略值中其余部分的 ..

对于包含许多部分的值，我们可以使用 `..` 语法只使用其中几个部分并忽略其余部分，从而避免为每个被忽略的值都列出下划线。`..` 模式会忽略值中在模式其余部分未显式匹配的任何部分。在清单 18-23 中，我们有一个 `Point` 结构体，它保存三维空间中的坐标。在 match 表达式中，我们只想对 x 坐标进行操作，并忽略 y 和 z 字段中的值。

```rust
struct Point {
    x: i32,
    y: i32,
    z: i32,
}

let origin = Point { x: 0, y: 0, z: 0 };

match origin {
    Point { x, .. } => println!("{} is {}", x),
}
```

> *清单 18-23: 使用 .. 忽略 Point 除 x 以外的所有字段*

我们列出 x 值，然后只需包含 `..` 模式。这比必须列出 `y: _` 和 `z: _` 要快得多，尤其是在处理字段众多的结构体且只有一两个字段相关的情况下。

`..` 语法会根据需要扩展为所需数量的值。清单 18-24 展示了如何在元组中使用 `..`。

src/main.rs

```rust
fn main() {
    let numbers = (2, 4, 8, 16, 32);

    match numbers {
        (first, .., last) => {
            println!("Some numbers: {}, {}", first, last);
        }
    }
}
```

> *清单 18-24: 仅匹配元组中的第一个和最后一个值，忽略所有其他值*

在这段代码中，第一个和最后一个值分别与 first 和 last 匹配。`..` 将匹配并忽略中间的所有内容。

但是，使用 `..` 必须是明确的。如果不清楚哪些值是用于匹配、哪些应该被忽略，Rust 会报错。清单 18-25 展示了一个使用 `..` 存在歧义的示例，因此无法编译。

src/main.rs

```rust
fn main() {
    let numbers = (2, 4, 8, 16, 32);

    match numbers {
        (.., second, ..) => {
            println!("Some numbers: {}", second)
        },
    }
}
```

> *清单 18-25: 尝试以歧义方式使用 ..*

编译此示例时，我们会得到以下错误：

```
error: `..` can only be used once per tuple or tuple struct pattern
 --> src/main.rs:5:22
5 | (.., second, ..) => {
| ^ ^ ^
```

Rust 无法确定在将值与 second 匹配之前应忽略元组中的多少个值，以及之后还应忽略多少个值。这段代码可能意味着我们想忽略 2，将 second 绑定到 4，然后忽略 8、16 和 32；或者意味着我们想忽略 2 和 4，将 second 绑定到 8，然后忽略 16 和 32；以此类推。变量名 second 对 Rust 来说没有任何特殊含义，因此我们会得到编译器错误，因为像这样在两个位置使用 `..` 是歧义的。

## 匹配守卫中的额外条件

匹配守卫是在 match 分支的模式之后指定的额外 if 条件，该条件也必须满足，连同模式匹配，才会选择该分支。匹配守卫对于表达单靠模式无法表达的更复杂的想法很有用。

条件可以使用模式中创建的变量。清单 18-26 展示了一个 match，其中第一个分支具有模式 Some(x)，并且还带有匹配守卫 if x < 5。

```rust
let num = Some(4);

match num {
    Some(x) if x < 5 => println!("less than five: {}", x),
    Some(x) => println!("{}"),
    None => (),
}
```

> *清单 18-26: 向模式添加匹配守卫*

此示例将打印 less than five: 4。当 num 与第一个分支中的模式比较时，它匹配，因为 Some(4) 匹配 Some(x)。然后匹配守卫检查 x 中的值是否小于 5，因为它是，所以选择第一个分支。

如果 num 而是 Some(10)，则第一个分支中的匹配守卫将为 false，因为 10 不小于 5。Rust 然后会转到第二个分支，该分支将匹配，因为第二个分支没有匹配守卫，因此匹配任何 Some 变体。

无法在模式中表达 `if x < 5` 条件，因此匹配守卫使我们能够表达此逻辑。

在清单 18-11 的讨论中，我们提到可以使用匹配守卫来解决模式遮蔽问题。请回顾，match 表达式中的模式内部创建了一个新变量，而不是使用 match 外部的变量。这个新变量意味着我们无法针对外部变量的值进行测试。清单 18-27 展示了如何使用匹配守卫来修复此问题。

```rust
fn main() {
    let x = Some(5);
    let y = 10;

    match x {
        Some(50) => println!("Got 50"),
        Some(n) if n == y => println!("Matched, n = {:?}", n),
        _ => println!("Default case, x = {:?}", x),
    }

    println!("at the end: x = {:?}, y = {:?}", x, y);
}
```

> *清单 18-27: 使用匹配守卫测试与外部变量的相等性*

此代码现在将打印 `Default case, x = Some(5)`。第二个 match 分支中的模式不会引入新变量 `y` 来遮蔽外部 `y`，这意味着我们可以在匹配守卫中使用外部 `y`。我们没有将模式指定为 `Some(y)`（这会遮蔽外部 `y`），而是指定 `Some(n)`。这会创建一个新变量 `n`，它不会遮蔽任何东西，因为 match 外部没有 `n` 变量。

匹配守卫 `if n == y` 不是模式，因此不会引入新变量。这个 `y` 是外部 `y` 而不是新的遮蔽 `y`，我们可以通过将 `n` 与 `y` 比较来查找与外部 `y` 具有相同值的值。

你也可以在匹配守卫中使用 `or` 运算符 `|` 来指定多个模式；匹配守卫条件将应用于所有模式。清单 18-28 展示了将匹配守卫与使用 `|` 的模式结合时的优先级。此示例的重要部分是，`if` `y` 匹配守卫适用于 4、5 和 6，尽管它可能看起来 `if` `y` 只适用于 6。

```rust
let x = 4;
let y = false;

match x {
    4 | 5 | 6 if y => println!("yes"),
    _ => println!("no"),
}
```

> *清单 18-28: 将多个模式与匹配守卫结合*

匹配条件指出，只有当 x 的值等于 4、5 或 6 且 y 为 true 时，分支才匹配。运行此代码时，第一个分支的模式匹配，因为 x 是 4，但匹配守卫 if y 为 false，因此不选择第一个分支。代码继续到第二个分支，该分支匹配，程序打印 no。原因是 if 条件应用于整个模式 4 | 5 | 6，而不仅仅是最后一个值 6。换句话说，匹配守卫与模式的优先级表现如下：

```
(4 | 5 | 6) if y => ...
```

而不是：

```
4 | 5 | (6 if y) => ...
```

运行代码后，优先级行为很明显：如果匹配守卫仅应用于使用 `|` 运算符指定的值列表中的最后一个值，则分支将匹配且程序将打印 yes。

## @ 绑定

`at` 运算符 (@) 允许我们在测试值是否匹配模式的同时创建一个保存该值的变量。清单 18-29 展示了一个示例，其中我们想要测试 `Message::Hello` 的 id 字段是否在范围 3..=7 内。但我们还想将该值绑定到变量 id，以便在分支关联的代码中使用它。我们可以将此变量命名为 id，与字段同名，但在此示例中，我们将使用不同的名称。

```rust
enum Message {
    Hello { id: i32 },
}

let msg = Message::Hello { id: 5 };

match msg {
    Message::Hello { id: id_variable @ 3..=7 } => {
        println!("Found an id in range: {}", id_variable)
    },
    Message::Hello { id: 10..=12 } => {
        println!("Found an id in another range")
    },
    Message::Hello { id } => {
        println!("Found some other id: {}", id)
    },
}
```

> *清单 18-29: 使用 @ 在测试模式的同时绑定到模式中的值*




此示例将打印 Found an id in range: 5。通过在范围 3..=7 之前指定 id_variable @，我们捕获与范围匹配的任何值，同时测试该值是否匹配范围模式。

在第二个分支中，模式中仅指定了一个范围，与该分支关联的代码没有包含 id 字段实际值的变量。id 字段的值可能是 10、11 或 12，但与该模式关联的代码不知道是哪一个。模式代码无法使用 id 字段的值，因为我们没有将 id 值保存在变量中。

在最后一个分支中，我们指定了一个没有范围的变量，因此在分支的代码中可以使用名为 id 的变量来获取该值。原因是我们使用了结构体字段简写语法。但是，我们在这个分支中没有对 id 字段的值应用任何测试，不像前两个分支那样：任何值都会匹配这个模式。

使用 `let` 可以让我们在一个模式中测试一个值并将其保存在变量中。

## 摘要

Rust 的模式非常有用，因为它们有助于区分不同种类的数据。当在 match 表达式中使用时，Rust 确保你的模式覆盖每一个可能的值，否则你的程序将无法编译。let 语句和函数参数中的模式使这些结构更加有用，能够在将值赋给变量的同时将其解构为更小的部分。我们可以创建简单或复杂的模式以满足我们的需求。

接下来，在本书的倒数第二章中，我们将探讨 Rust 各种功能的一些高级方面。

# 19

# 高级功能

![](img/bbd319a26287a2bfc6b979b7d4f184a4_448_0.png)

到目前为止，你已经学习了 Rust 编程语言中最常用的部分。在进行第 20 章的另一个项目之前，我们将探讨你在使用 Rust 时可能偶尔会遇到的几个语言方面。你可以将本章用作参考，以便在使用 Rust 时遇到任何不确定的地方。本章中你将学习使用的功能在非常特定的情况下很有用。虽然你可能不会经常使用它们，但我们希望确保你掌握 Rust 提供的所有功能。

在本章中，我们将介绍：

- **不安全 Rust** 如何选择退出 Rust 的某些保证，并承担手动维护这些保证的责任
- **高级特性** 关联类型、默认类型参数、完全限定语法、超特性以及与特性相关的新类型模式
- **高级类型** 关于新类型模式的更多内容、类型别名、never 类型和动态大小类型
- **高级函数和闭包** 函数指针和返回闭包
- **宏** 在编译时定义更多代码的代码定义方式

这是一场 Rust 功能的盛宴，适合每个人！让我们深入探讨吧！

### 不安全 Rust

迄今为止我们讨论的所有代码，其内存安全保证都在编译时由 Rust 强制执行。然而，Rust 内部隐藏着一种第二种语言，它不强制执行这些内存安全保证：它被称为 `unsafe Rust`，工作方式与常规 Rust 相同，但赋予我们额外的超能力。不安全 Rust 之所以存在，是因为静态分析本质上是保守的。当编译器试图确定代码是否遵守这些保证时，拒绝一些有效的程序总好于接受一些无效的程序。虽然代码可能没问题，但就 Rust 能够判断的而言，它并没有！在这种情况下，你可以使用不安全代码告诉编译器：“相信我，我知道我在做什么。”缺点是你自担风险：如果不正确地使用不安全代码，可能会发生由于内存不安全导致的问题，例如空指针解引用，这些问题可能会 `occur`。

Rust 拥有不安全的另一面的另一个原因是，底层计算机硬件本质上是不安全的。如果 Rust 不允许你执行不安全操作，你就无法完成某些任务。Rust 需要允许你进行低级系统编程，例如直接与操作系统交互，甚至编写自己的操作系统。确实，使用低级系统编程是该语言的目标之一。让我们探讨一下可以用不安全 Rust 做什么以及如何操作。

### 不安全超能力

要切换到不安全 Rust，请使用 `unsafe` 关键字，然后启动一个包含不安全代码的新块。在不安全 Rust 中，你可以执行四种操作，称为 *不安全超能力*，而在安全 Rust 中无法执行。这些超能力包括：

- 解引用原始指针
- 调用不安全函数或方法
- 访问或修改可变静态变量
- 实现不安全 trait

重要的是要理解，`unsafe` 不会关闭借用检查器或禁用 Rust 的任何其他安全检查：如果你在不安全代码中使用引用，它仍然会被检查。`unsafe` 关键字仅让你访问这四个功能，编译器随后不会对其进行内存安全检查。你在不安全块内部仍然会获得一定程度的安全性。

此外，`unsafe` 并不意味着块内的代码必然危险或肯定会有内存安全问题：其意图是，作为程序员，你将确保 `unsafe` 块内的代码以有效的方式访问内存。

人会犯错，错误难免发生，但通过要求这四个 `unsafe` 操作位于标记为 `unsafe` 的块内，你将知道任何与内存安全相关的错误都必须在 `unsafe` 块内。保持 `unsafe` 块较小；以后调查内存错误时你会感激不尽。

为了尽可能隔离 `unsafe` 代码，最好将 `unsafe` 代码封装在安全抽象中并提供安全 API，我们将在本章后面检查 `unsafe` 函数和方法时讨论这一点。标准库的部分内容被实现为经过审计的 `unsafe` 代码上的安全抽象。将 `unsafe` 代码包装在安全抽象中，可以防止 `unsafe` 的使用泄露到你或你的用户可能希望使用使用 `unsafe` 代码实现的功能的所有地方，因为使用安全抽象是安全的。

让我们逐一查看四个 `unsafe` 超能力。我们还将查看一些为 `unsafe` 代码提供安全接口的抽象。

### 解引用原始指针

在“悬垂引用”第 74 页中，我们提到编译器确保引用始终有效。不安全 Rust 有两种称为 *原始指针* 的新类型，与引用类似。与引用一样，原始指针可以是不可变或可变的，分别写作 `*const T` 和 `*mut T`。星号不是解引用运算符；它是类型名称的一部分。在原始指针的上下文中，*不可变性*意味着指针在被解引用后不能直接赋值。

与引用和智能指针不同，原始指针：

- 允许通过同时拥有不可变和可变指针或多个指向同一位置的可变指针来忽略借用规则
- 不保证指向有效内存
- 允许为 null
- 不实现任何自动清理

通过选择不让 Rust 强制执行这些保证，你可以放弃有保证的安全性，以换取更高的性能或与 Rust 保证不适用的其他语言或硬件进行交互的能力。

清单 19-1 展示了如何从引用创建不可变和可变原始指针。

```
let mut num = 5;

let r1 = &num as *const i32;
let r2 = &mut num as *mut i32;
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_450_0.png)

请注意，此代码中我们没有包含 unsafe 关键字。我们可以在安全代码中创建原始指针；只是不能在不安全块之外解引用原始指针，如你稍后将看到。

我们通过使用 as 将不可变和可变引用强制转换为相应的原始指针类型来创建原始指针。因为我们直接从保证有效的引用创建它们，所以我们知道这些特定的原始指针是有效的，但我们不能对任意原始指针做出这种假设。

接下来，我们将创建一个有效性无法确定的原始指针。清单 19-2 展示了如何创建指向内存任意位置的原始指针。尝试使用任意内存是未定义的：该地址可能有数据，也可能没有，编译器可能会优化代码以至于没有内存访问，或者程序可能会因段错误而出错。通常，没有充分理由编写这样的代码，但这是可能的。

```
let address = 0x012345usize;
let r = address as *const i32;
```

**清单 19-2：** 创建指向任意内存地址的原始指针

请记住，我们可以在安全代码中创建原始指针，但不能解引用原始指针并读取其指向的数据。在清单 19-3 中，我们在原始指针上使用解引用运算符 *，这需要一个不安全块。

```
let mut num = 5;
let r1 = &num as *const i32;
let r2 = &mut num as *mut i32;
unsafe {
    println!("r1 is: {}", *r1);
    println!("r2 is: {}", *r2);
}
```

**清单 19-3：** 在不安全块中解引用原始指针

创建指针本身没有害处；只有当我们尝试访问它指向的值时，才可能会遇到无效值。

还要注意，在清单 19-1 和 19-3 中，我们创建了 *const i32 和 *mut i32 原始指针，它们都指向存储 num 的同一内存位置。如果我们尝试创建对 num 的不可变引用和可变引用，代码将无法编译，因为 Rust 的所有权规则不允许在同时存在任何不可变引用的情况下存在可变引用。使用原始指针，我们可以创建指向同一位置的可变指针和不可变指针，并通过可变指针更改数据，可能会创建数据竞争。要小心！

考虑到所有这些危险，你为什么还会使用原始指针呢？一个主要用例是在与 C 代码交互时，如你将在下一节中看到。





section. 另一种情况是构建借用检查器无法理解的安全抽象。我们将介绍不安全函数，然后看一个使用不安全代码的安全抽象示例。

## 调用不安全函数或方法

需要不安全块的第二种操作类型是调用不安全函数。不安全函数和方法看起来与常规函数和方法完全一样，但它们在定义的其余部分前有一个额外的 *不安全*。在此上下文中，*不安全* 关键字表示该函数在调用时我们需要遵守的要求，因为 Rust 无法保证我们已满足这些要求。通过在 *不安全* 块中调用不安全函数，我们表示我们已阅读该函数的文档，并承担遵守该函数契约的责任。

Here is an unsafe function named *dangerous* that doesn't do anything in its body:

```
unsafe fn dangerous() {}
```

```
unsafe {
    dangerous();
}
```

We must call the *dangerous* function within a separate *unsafe* block. If we try to call *dangerous* without the *unsafe* block, we'll get an error:

```
error[E0133]: call to unsafe function requires unsafe function or block
 -->
4 |	    dangerous();
  |	    ^^^^^^^^^ call to unsafe function
```

By inserting the *unsafe* block around our call to *dangerous*, we're asserting to Rust that we've read the function's documentation, we understand how to use it properly, and we've verified that we're fulfilling the contract of the function.

Bodies of unsafe functions are effectively *unsafe* blocks, so to perform other unsafe operations within an unsafe function, we don't need to add another *unsafe* block.

## 在不安全代码之上创建安全抽象

Just because a function contains unsafe code doesn't mean we need to mark the entire function as unsafe. In fact, wrapping unsafe code in a safe function is a common abstraction. As an example, let's study a function from the standard library, *split_at_mut*, that requires some unsafe code and explore how we might implement it. This safe method is defined on mutable slices: it takes one slice and makes it two by splitting the slice at the index given as an argument. Listing 19-4 shows how to use *split_at_mut*.

```
let mut v = vec![1, 2, 3, 4, 5, 6];

let r = &mut v[..];

let (a, b) = r.split_at_mut(3);

assert_eq!(a, &mut [1, 2, 3]);
assert_eq!(b, &mut [4, 5, 6]);
```

### *Listing 19-4: Using the safe split_at_mut function*

We can't implement this function using only safe Rust. An attempt might look something like Listing 19-5, which won't compile. For simplicity, we'll implement split_at_mut as a function rather than a method and only for slices of i32 values rather than for a generic type T.

```
fn split_at_mut(slice: &mut [i32], mid: usize) -> (&mut [i32], &mut [i32]) {
    let len = slice.len();

    assert!(mid <= len);

    (&mut slice[..mid],
     &mut slice[mid..])
}
```

### *Listing 19-5: An attempted implementation of split_at_mut using only safe Rust*

This function first gets the total length of the slice. Then it asserts that the index given as a parameter is within the slice by checking whether it's less than or equal to the length. The assertion means that if we pass an index that is greater than the index to split the slice at, the function will panic before it attempts to use that index.

Then we return two mutable slices in a tuple: one from the start of the original slice to the mid index and another from mid to the end of the slice. When we try to compile the code in Listing 19-5, we'll get an error:

```
error[E0499]: cannot borrow `*slice` as mutable more than once at a time
 -->
 6 |         (&mut slice[..mid],
  |          -^^^ first mutable borrow occurs here
 7 |         &mut slice[mid..])
  |          ^^^^ second mutable borrow occurs here
 8 |     }
  |     - first borrow ends here
```

Rust's borrow checker can't understand that we're borrowing different parts of the slice; it only knows that we're borrowing from the same slice twice. Borrowing different parts of a slice is fundamentally okay because the two slices aren't overlapping, but Rust isn't smart enough to know this. When we know code is okay, but Rust doesn't, it's time to reach for unsafe code.

### *Listing 19-6: Using unsafe code in the implementation of the split_at_mut function*

```
use std::slice;

fn split_at_mut(slice: &mut [i32], mid: usize) -> (&mut [i32], &mut [i32]) {
    1 let len = slice.len();
    2 let ptr = slice.as_mut_ptr();

    3 assert!(mid <= len);

    4 unsafe {
        5 (slice::from_raw_parts_mut(ptr, mid),
        6  slice::from_raw_parts_mut(ptr.offset(mid as isize), len - mid))
    }
}
```

Recall from “The Slice Type” on page 75 that slices are a pointer to some data and the length of the slice. We use the `len` method to get the length of a slice **1** and the `as_mut_ptr` method to access the raw pointer of a slice **2**. In this case, because we have a mutable slice to i32 values, `as_mut_ptr` returns a raw pointer with the type `*mut i32`, which we've stored in the variable `ptr`.

We keep the assertion that the `mid` index is within the slice **3**. Then we get to the unsafe code **4**: the `slice::from_raw_parts_mut` function takes a raw pointer and a length, and it creates a slice. We use this function to create a slice that starts from `ptr` and is `mid` items long **5**. Then we call the `offset` method on `ptr` with `mid` as an argument to get a raw pointer that starts at `mid`, and we create a slice using that pointer and the remaining number of items after `mid` as the length **6**.

The function `slice::from_raw_parts_mut` is unsafe because it takes a raw pointer and must trust that this pointer is valid. The `offset` method on raw pointers is also unsafe, because it must trust that the offset location is also a valid pointer. Therefore, we had to put an unsafe block around our calls to `slice::from_raw_parts_mut` and offset so we could call them. By looking at the code and by adding the assertion that `mid` must be less than or equal to `len`, we can tell that all the raw pointers used within the unsafe block will be valid pointers to data within the slice. This is an acceptable and appropriate use of unsafe.

Note that we don't need to mark the resulting `split_at_mut` function as unsafe, and we can call this function from safe Rust. We've created a safe abstraction to the unsafe code with an implementation of the function that uses unsafe code in a safe way, because it creates only valid pointers from the data this function has access to.

In contrast, the use of `slice::from_raw_parts_mut` in Listing 19-7 would likely crash when the slice is used. This code takes an arbitrary memory location and creates a slice 10,000 items long.

```
use std::slice;
let address = 0x012345usize;
let r = address as *mut i32;
let slice: &[i32] = unsafe {
    slice::from_raw_parts_mut(r, 10000)
};
```

Listing 19-7: Creating a slice from an arbitrary memory location

We don't own the memory at this arbitrary location, and there is no guarantee that the slice this code creates contains valid i32 values. Attempting to use slice as though it's a valid slice results in undefined behavior.

## 使用 extern 函数调用外部代码

Sometimes, your Rust code might need to interact with code written in another language. For this, Rust has a keyword, `extern`, that facilitates the creation and use of a Foreign Function Interface (FFI). An FFI is a way for a programming language to define functions and enable a different (foreign) programming language to call those functions.

Listing 19-8 demonstrates how to set up an integration with the abs function from the C standard library. Functions declared within `extern` blocks are always unsafe to call from Rust code. The reason is that other languages don't enforce Rust's rules and guarantees, and Rust can't check them, so responsibility falls on the programmer to ensure safety.

```
extern "C" {
    fn abs(input: i32) -> i32;
}
fn main() {
    unsafe {
        println!("Absolute value of -3 according to C: {}", abs(-3));
    }
}
```

Listing 19-8: Declaring and calling an extern function defined in another language

Within the `extern "C"` block, we list the names and signatures of external functions from another language we want to call. The `"C"` part defines which application binary interface (ABI) the external function uses; the ABI defines how to call the function at the assembly level. The `"C"` ABI is the most common and follows the C programming language's ABI.





## 从其他语言调用 Rust 函数

我们还可以使用 extern 来创建一个接口，允许其他语言调用 Rust 函数。与使用 extern 块不同，我们在 fn 关键字之前添加 extern 关键字并指定要使用的 ABI。我们还需要添加 #[no_mangle] 注解，告诉 Rust 编译器不要对该函数的名称进行修饰。修饰是指编译器将我们给函数的名称更改为另一个名称，该名称包含编译过程其他部分所需的更多信息，但可读性较低。每种编程语言编译器对名称的修饰方式略有不同，因此为了让 Rust 函数能被其他语言调用，我们必须禁用 Rust 编译器的名称修饰。

```rust
#[no_mangle]
pub extern "C" fn call_from_c() {
    println!("Just called a Rust function from C!");
}
```

这种 extern 用法不需要 unsafe。

### 访问或修改可变静态变量

到目前为止，我们还没有讨论过 *全局变量*，Rust 确实支持全局变量，但它们可能与 Rust 的所有权规则产生问题。如果两个线程访问同一个可变全局变量，可能会导致数据竞争。

在 Rust 中，全局变量称为 *静态变量*。清单 19-9 展示了一个以字符串切片作为值的静态变量的声明和使用示例。

```rust
src/main.rs

static HELLO_WORLD: &str = "Hello, world!";

fn main() {
    println!("name is: {}", HELLO_WORLD);
}
```

> *清单 19-9：定义和使用不可变静态变量*

静态变量与常量类似，我们在第 34 页的“变量与常量的区别”中讨论过。按照惯例，静态变量的名称采用 SCREAMING_SNAKE_CASE，并且我们 *必须* 注明变量的类型，在本示例中为 &'static str。静态变量只能存储具有 'static 生命周期的引用，这意味着 Rust 编译器可以推断出生命周期；我们不需要显式注明。访问不可变静态变量是安全的。

常量和不可变静态变量看起来可能相似，但一个微妙的区别是，静态变量中的值在内存中具有固定地址。使用该值将始终访问相同的数据。另一方面，常量在每次使用时都允许复制其数据。

常量与静态变量之间的另一个区别是，静态变量可以是可变的。访问和修改可变静态变量是 *unsafe* 的。清单 19-10 展示了如何声明、访问和修改名为 `COUNTER` 的可变静态变量。

```rust
src/main.rs

static mut COUNTER: u32 = 0;

fn add_to_count(inc: u32) {
    unsafe {
        COUNTER += inc;
    }
}

fn main() {
    add_to_count(3);

    unsafe {
        println!("COUNTER: {}", COUNTER);
    }
}
```

> *清单 19-10：读取或写入可变静态变量是 unsafe 的。*

与普通变量一样，我们使用 `mut` 关键字指定可变性。任何读取或写入 `COUNTER` 的代码都必须位于 `unsafe` 块中。此代码按预期编译并打印 COUNTER: 3，因为它是单线程的。如果多个线程访问 `COUNTER`，可能会导致数据竞争。

对于全局可访问的可变数据，很难确保没有数据竞争，这就是为什么 Rust 认为可变静态变量是 *unsafe* 的。在可能的情况下，最好使用第 16 章中讨论的并发技术和线程安全智能指针，以便编译器检查不同线程访问的数据是否安全。

### 实现 unsafe trait

仅与 `unsafe` 一起使用的最后一个操作是实现 unsafe trait。当 trait 的至少一个方法具有编译器无法验证的不变量时，该 trait 是 *unsafe* 的。我们可以通过在 `trait` 之前添加 `unsafe` 关键字，并将 trait 的实现也标记为 `unsafe` 来声明 trait 是 *unsafe* 的，如清单 19-11 所示。

```rust
unsafe trait Foo {
    // methods go here
}

unsafe impl Foo for i32 {
    // method implementations go here
}
```

> *清单 19-11：定义和实现 unsafe trait*

通过使用 `unsafe impl`，我们承诺将维护编译器无法验证的不变量。

例如，回顾我们在第 368 页的“使用 Sync 和 Send trait 实现可扩展并发”中讨论的 `Sync` 和 `Send` 标记 trait：如果我们的类型完全由 `Send` 或 `Sync` 类型组成，编译器会自动实现这些 trait。如果我们实现一个包含不是 `Send` 或 `Sync` 的类型（如原始指针）的类型，并希望将该类型标记为 `Send` 或 `Sync`，则必须使用 `unsafe`。Rust 无法验证我们的类型是否遵守可以安全跨线程发送或从多个线程访问的保证；因此，我们需要手动执行这些检查，并使用 `unsafe` 进行标记。

### 何时使用 unsafe 代码

使用 `unsafe` 来执行刚才讨论的四个操作（超能力）之一并不是错误的，甚至不会被不齿。但是，编写正确的 unsafe 代码更棘手，因为编译器无法帮助维护内存安全。当你有理由使用 `unsafe` 代码时，可以使用它，并且显式的 `unsafe` 注解使得在出现问题时更容易追踪问题根源。

### 高级 trait

我们在第 182 页的“trait：定义共享行为”中首次介绍了 trait，但与生命周期一样，我们没有讨论更高级的细节。现在你对 Rust 了解更多，我们可以深入探讨细节了。

### 在 trait 定义中使用关联类型指定占位符类型

关联类型将类型占位符与 trait 关联，使得 trait 方法定义可以在其签名中使用这些占位符类型。trait 的实现者将为特定实现指定要用于此类型位置的具体类型。这样，我们可以定义一个使用某些类型的 trait，而无需在实现 trait 之前确切知道这些类型是什么。

我们将本章中大多数高级特性描述为很少需要。关联类型介于两者之间：它们比本书其余部分解释的特性使用得少，但比本章讨论的许多其他特性使用得多。

标准库提供的带有关联类型的 trait 的一个示例是 `Iterator` trait。关联类型名为 `Item`，代表实现 `Iterator` trait 的类型正在迭代的值的类型。在第 277 页的“`Iterator` trait 和 `next` 方法”中，我们提到 `Iterator` trait 的定义如清单 19-12 所示。

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;
}
```

清单 19-12：带有关联类型 Item 的 Iterator trait 的定义

类型 Item 是一个占位符类型，next 方法的定义显示它将返回类型为 Option<Self::Item> 的值。Iterator trait 的实现者将为 Item 指定具体类型，next 方法将返回一个包含该具体类型值的 Option。

关联类型可能看起来与泛型相似，因为后者允许我们定义函数而无需指定它可以处理什么类型。那么为什么要使用关联类型呢？

让我们通过第 13 章中在 Counter 结构体上实现 Iterator trait 的示例来考察这两个概念之间的区别。在第 282 页的清单 13-21 中，我们指定 Item 类型为 u32：

```rust
impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        // --snip--
```

这种语法看起来与泛型类似。那么为什么不直接使用泛型定义 Iterator trait，如清单 19-13 所示？

```rust
pub trait Iterator<T> {
    fn next(&mut self) -> Option<T>;
}
```

清单 19-13：使用泛型的 Iterator trait 假设定义

区别在于，当使用泛型时，如清单 19-13 所示，我们必须在每个实现中注明类型；因为我们也可以为 Counter 或任何其他类型实现 Iterator<String>，因此我们可以为 Counter 拥有多个 Iterator 实现。换句话说，当 trait 具有泛型参数时，它可以针对同一类型实现多次，每次更改泛型类型参数的具体类型。当我们在 Counter 上使用 next 方法时，我们将不得不提供类型注解以指示我们想要使用哪个 Iterator 实现。

使用关联类型时，我们不需要注明类型，因为我们不能在同一类型上多次实现 trait。在使用关联类型定义的清单 19-12 中，我们只能选择 Item 的类型一次，因为只能有一个 impl Iterator for Counter。我们不必在每次在 Counter 上调用 next 时都指定我们想要 u32 值的迭代器。





## 默认泛型类型参数和运算符重载

当我们使用泛型类型参数时，可以为泛型类型指定一个默认的具体类型。如果默认类型可用，这消除了特性实现者指定具体类型的需要。在声明泛型类型时，指定默认类型的语法是 `<PlaceholderType=ConcreteType>`。

这种技术有用的一个绝佳示例是运算符重载。运算符重载是在特定情况下自定义运算符（如 +）的行为。

Rust 不允许你创建自己的运算符或重载任意运算符。但你可以通过实现与运算符关联的特性，来重载 std::ops 中列出的操作和相应的特性。例如，在清单 19-14 中，我们重载 + 运算符以将两个 Point 实例相加。我们通过在 Point 结构体上实现 Add 特性来做到这一点。

```rust
src/main.rs
use std::ops::Add;

#[derive(Debug, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

impl Add for Point {
    type Output = Point;

    fn add(self, other: Point) -> Point {
        Point {
            x: self.x + other.x,
            y: self.y + other.y,
        }
    }
}

fn main() {
    assert_eq!(Point { x: 1, y: 0 } + Point { x: 2, y: 3 },
               Point { x: 3, y: 3 });
}
```

清单 19-14：为 Point 实例重载 + 运算符而实现 Add 特性

add 方法将两个 Point 实例的 x 值和两个 Point 实例的 y 值相加，以创建一个新的 Point。Add 特性具有一个名为 Output 的关联类型，用于确定 add 方法返回的类型。

此代码中的默认泛型类型位于 Add 特性中。以下是其定义：

```rust
trait Add<Rhs=Self> {
    type Output;

    fn add(self, rhs: Rhs) -> Self::Output;
}
```

这段代码应该看起来很熟悉：一个具有一个方法和一个关联类型的特性。新的部分是 `Rhs=Self`：这种语法称为**默认类型参数**。`Rhs` 泛型类型参数（“右侧操作数”的缩写）定义了 `add` 方法中 `rhs` 参数的类型。如果我们在实现 `Add` 特性时没有为 `Rhs` 指定具体类型，则 `Rhs` 的类型将默认为 `Self`，即我们正在实现 `Add` 的那个类型。

当我们为 `Point` 实现 `Add` 时，我们使用了 `Rhs` 的默认值，因为我们想要将两个 `Point` 实例相加。让我们看一个实现 `Add` 特性的示例，其中我们想要自定义 `Rhs` 类型而不是使用默认值。

我们有两个结构体，`Millimeters` 和 `Meters`，分别持有不同单位的值。我们想要将毫米数值加到米数值上，并让 `Add` 的实现正确执行转换。我们可以为 `Millimeters` 实现 `Add`，并将 `Meters` 作为 `Rhs`，如清单 19-15 所示。

```rust
use std::ops::Add;

struct Millimeters(u32);
struct Meters(u32);

impl Add<Meters> for Millimeters {
    type Output = Millimeters;

    fn add(self, other: Meters) -> Millimeters {
        Millimeters(self.0 + (other.0 * 1000))
    }
}
```

清单 19-15：在 `Millimeters` 上实现 `Add` 特性以将 `Millimeters` 加到 `Meters`

要将 `Millimeters` 和 `Meters` 相加，我们指定 `impl Add<Meters>` 来设置 `Rhs` 类型参数的值，而不是使用 `Self` 的默认值。你将在两种主要方式中使用默认类型参数：

- 在不破坏现有代码的情况下扩展类型
- 在大多数用户不需要的特定情况下允许自定义

标准库的 `Add` 特性是第二种目的的示例：通常，你会添加两个相同类型的值，但 `Add` 特性提供了超越此功能的自定义能力。在 `Add` 特性定义中使用默认类型参数意味着你大多数时候不需要指定额外的参数。换句话说，不需要一些实现样板代码，这使得使用特性更加容易。

第一种目的与第二种目的类似，但方向相反：如果你想向现有特性添加类型参数，可以为其提供默认值，以便在不破坏现有实现代码的情况下扩展特性的功能。

## 用于消除歧义的完全限定语法：调用同名方法

Rust 中没有任何东西阻止特性拥有与另一个特性的方法同名的方法，Rust 也不阻止你在一个类型上实现两个特性。还可以直接在类型上实现一个与特性方法同名的方法。

调用同名方法时，你需要告诉 Rust 想要使用哪一个。考虑清单 19-16 中的代码，我们定义了两个特性 `Pilot` 和 `Wizard`，它们都有一个名为 `fly` 的方法。然后我们将这两个特性实现于类型 `Human` 上，而 `Human` 上已经实现了一个名为 `fly` 的方法。每个 `fly` 方法都做不同的事情。

```rust
src/main.rs

trait Pilot {
    fn fly(&self);
}

trait Wizard {
    fn fly(&self);
}

struct Human;

impl Pilot for Human {
    fn fly(&self) {
        println!("This is your captain speaking.");
    }
}

impl Wizard for Human {
    fn fly(&self) {
        println!("Up!");
    }
}

impl Human {
    fn fly(&self) {
        println!("*waving arms furiously*");
    }
}
```

清单 19-16：定义了两个具有 `fly` 方法的特性，并在 `Human` 类型上实现了它们，同时还在 `Human` 上直接实现了一个 `fly` 方法。

当我们在 `Human` 的实例上调用 `fly` 时，编译器默认调用直接在类型上实现的方法，如清单 19-17 所示。

```rust
fn main() {
    let person = Human;
    person.fly();
}
```

清单 19-17：在 `Human` 的实例上调用 `fly`

运行此代码将打印 `*waving arms furiously*`，表明 Rust 调用了直接在 `Human` 上实现的 `fly` 方法。

要调用 `Pilot` 特性或 `Wizard` 特性中的 `fly` 方法，我们需要使用更显式的语法来指定我们指的是哪个 `fly` 方法。清单 19-18 演示了这种语法。

```rust
fn main() {
    let person = Human;
    Pilot::fly(&person);
    Wizard::fly(&person);
    person.fly();
}
```

清单 19-18：指定我们想要调用哪个特性的 `fly` 方法

在方法名之前指定特性名称可以向 Rust 明确我们想要调用哪个 `fly` 的实现。我们也可以写 `Human::fly(&person)`，这与我们在清单 19-18 中使用的 `person.fly()` 等效，但如果不需要消除歧义，这样写稍长。

运行此代码打印以下内容：

```text
This is your captain speaking.
Up!
*waving arms furiously*
```

因为 `fly` 方法接受一个 `self` 参数，如果我们有两个 *类型* 都实现了同一个 *特性*，Rust 可以根据 `self` 的类型来确定使用哪个特性实现。

但是，作为特性一部分的关联函数没有 `self` 参数。当同一作用域中的两个类型实现该特性时，除非使用 *完全限定语法*，否则 Rust 无法确定你指的是哪个类型，这是调用函数时可以做到的最具体的方式。例如，清单 19-19 中的 `Animal` 特性具有关联函数 `baby_name`，针对结构体 `Dog` 的 `Animal` 实现，以及直接在 `Dog` 上定义的关联函数 `baby_name`。

```rust
trait Animal {
    fn baby_name() -> String;
}

struct Dog;

impl Dog {
    fn baby_name() -> String {
        String::from("Spot")
    }
}

impl Animal for Dog {
    fn baby_name() -> String {
        String::from("puppy")
    }
}

fn main() {
    println!("A baby dog is called a {}", Dog::baby_name());
}
```

清单 19-19：具有关联函数的特性，以及具有同名关联函数且也实现了该特性的类型

这段代码是为一个想要给所有小狗命名为 Spot 的动物收容所编写的，这在直接定义于 `Dog` 上的 `baby_name` 关联函数中实现。`Dog` 类型也实现了 `Animal` 特性，该特性描述了所有动物都具有的特征。小狗被称为 puppy，这在 `Dog` 上针对 `Animal` 特性的实现中，通过与 `Animal` 特性关联的 `baby_name` 函数来表达。

在 `main` 中，我们调用 `Dog::baby_name` 函数，该函数调用直接在 `Dog` 上定义的关联函数。此代码打印以下内容：

一只小狗叫做 Spot

这不是我们想要的输出。我们想要调用作为 `Animal` 特性一部分并在 `Dog` 上实现的 `baby_name` 函数，以便代码打印 A baby dog is called a puppy。我们在清单 19-18 中使用的指定特性名称的技术在这里没有帮助；如果我们将 `main` 更改为清单 19-20 中的代码，将会得到一个编译错误。

```rust
src/main.rs

fn main() {
    println!("A baby dog is called a {}", Animal::baby_name());
}
```

清单 19-20：尝试从 `Animal` 特性调用 `baby_name` 函数，但 Rust 不知道使用哪个实现

因为 `Animal::baby_name` 是关联函数而非方法，因此没有 `self` 参数，Rust 无法确定我们想要 `Animal::baby_name` 的哪个实现。我们会得到这个编译器错误：

```text
error[E0283]: type annotations required: cannot resolve `_: Animal`
 --> src/main.rs:20:43
20 |     println!("A baby dog is called a {}", Animal::baby_name());
 |                                               ^^^^^^^
 = note: required by `Animal::baby_name`
```





为了消除歧义并告诉 Rust 我们想要使用 `Dog` 上的 `Animal` 实现，我们需要使用完全限定语法。清单 19-21 演示了如何使用完全限定语法。

src/main.rs

```rust
fn main() {
    println!("A baby dog is called a {}", <Dog as Animal>::baby_name());
}
```

> *清单 19-21: 使用完全限定语法来指定我们想要调用在 Dog 上实现的 Animal trait 中的 baby_name 函数*

我们在尖括号中为 Rust 提供了一个类型注解，这表示我们想要调用在 `Dog` 上实现的 `Animal` trait 中的 `baby_name` 方法，也就是说我们想要在此函数调用中将 `Dog` 类型视为 `Animal`。这段代码现在将打印我们想要的内容：

A baby dog is called a puppy

通常，完全限定语法定义如下：

```
<Type as Trait>::function(receiver_if_method, next_arg, ...);
```

对于关联函数，不会有 `receiver`；只有其他参数的列表。你可以在调用函数或方法的任何地方使用完全限定语法。但是，你可以省略 Rust 能从程序中的其他信息推断出的语法部分。只有在存在多个使用相同名称的实现且 Rust 需要帮助来识别你想要调用的实现时，才需要使用这种更冗长的语法。

## 使用超特征要求在另一个特征中使用一个特征的功能

有时，你可能需要一个特征来使用另一个特征的功能。在这种情况下，你需要依赖被依赖的特征也被实现。你依赖的特征是你正在实现的特征的 *超特征*。

例如，假设我们想要创建一个带有 `outline_print` 方法的 `OutlinePrint` 特征，该方法将用星号框住一个值并打印。也就是说，给定一个实现了 `Display` 并将结果显示为 `(x, y)` 的 `Point` 结构体，当我们在 `x` 为 `1`、`y` 为 `3` 的 `Point` 实例上调用 `outline_print` 时，它应该打印以下内容：

```
**********
*        *
* (1, 3) *
**********
```

在 `outline_print` 的实现中，我们想要使用 `Display` 特征的功能。因此，我们需要指定 `OutlinePrint` 特征仅适用于也实现 Display 并提供 OutlinePrint 所需功能的类型。我们可以在特征定义中通过指定 `OutlinePrint: Display` 来做到这一点。这种技术类似于向特征添加特征约束。清单 19-22 显示了

```rust
use std::fmt;

trait OutlinePrint: fmt::Display {
    fn outline_print(&self) {
        let output = self.to_string();
        let len = output.len();
        println!("{}", "-".repeat(len + 4));
        println!("|*{}*|", " ".repeat(len + 2));
        println!("|* {} *|", output);
        println!("|*{}*|", " ".repeat(len + 2));
        println!("{}", "-".repeat(len + 4));
    }
}
```

> *清单 19-22: 实现需要 Display 功能的 OutlinePrint 特征*

因为我们已经指定 OutlinePrint 需要 Display 特征，所以我们可以使用为任何实现 Display 的类型自动实现的 to_string 函数。如果我们尝试在不添加冒号并在特征名称后指定 Display 特征的情况下使用 to_string，我们会得到一个错误，指出在当前作用域中未找到类型 &Self 的名为 to_string 的方法。

让我们看看当我们尝试在未实现 Display 的类型（例如 Point 结构体）上实现 OutlinePrint 时会发生什么：

```rust
struct Point {
    x: i32,
    y: i32,
}

impl OutlinePrint for Point {}
```

```
error[E0277]: the trait bound `Point: std::fmt::Display` is not satisfied
  --> src/main.rs:20:6
   |
20 | impl OutlinePrint for Point {}
   | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ `Point` cannot be formatted with the default formatter;
   | try using `:?` instead if you are using a format string
   |
   = help: the trait `std::fmt::Display` is not implemented for `Point`
```

要修复这个问题，我们在 `Point` 上实现 `Display` 并满足 `OutlinePrint` 要求的约束，如下所示：

src/main.rs

```rust
use std::fmt;

impl fmt::Display for Point {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}
```

然后在 `Point` 上实现 `OutlinePrint` 特征将编译成功，我们可以在 `Point` 实例上调用 `outline_print` 以在星号轮廓中显示它。

## 使用新类型模式在外部类型上实现外部特征

在“在类型上实现特征”（第 183 页）中，我们提到了孤儿规则，该规则指出只要特征或类型中有一个是我们 crate 的本地类型，我们就可以在类型上实现特征。可以使用 *新类型模式* 绕过此限制，该模式涉及在元组结构体中创建一个新类型。（我们在“使用没有命名字段的元组结构体创建不同类型”（第 86 页）中介绍了元组结构体。）该元组结构体将具有一个字段，并作为我们想要为其实现特征的类型的薄包装器。然后包装器类型是我们 crate 的本地类型，我们可以在 *包装器* 上实现该特征。*新类型* 这个术语源自 Haskell 编程语言。使用此模式没有运行时性能损失，包装器类型在编译时会被省略。

例如，假设我们想要在 `Vec<T>` 上实现 `Display`，但孤儿规则阻止我们直接这样做，因为 `Display` 特征和 `Vec<T>` 类型是在我们 crate 之外定义的。我们可以创建一个持有 `Vec<T>` 实例的 `Wrapper` 结构体；然后我们可以在 `Wrapper` 上实现 `Display` 并使用 `Vec<T>` 值，如清单 19-23 所示。

src/main.rs

```rust
use std::fmt;

struct Wrapper(Vec<String>);

impl fmt::Display for Wrapper {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "[{}]", self.0.join(", "))
    }
}

fn main() {
    let w = Wrapper(vec![String::from("hello"), String::from("world")]);
    println!("w = {}", w);
}
```

> *清单 19-23: 在 `Vec<String>` 周围创建 `Wrapper` 类型以实现 `Display`*

`Display` 的实现使用 `self.0` 来访问内部的 `Vec<T>`，因为 `Wrapper` 是一个元组结构体，而 `Vec<T>` 是元组中索引为 0 的项目。然后我们可以在 `wrapper` 上使用 `Display` 的功能。

使用此技术的缺点是 `wrapper` 是一个新类型，因此它没有所持有值的方法。我们将不得不将 `Vec<T>` 的所有方法直接实现在 `wrapper` 上，使这些方法委托给 `self.0`，这样我们就可以将 `wrapper` 完全当作 `Vec<T>` 来对待。如果我们希望新类型具有内部类型的所有方法，那么在 `wrapper` 上实现 `Deref` 特征（在“使用 `Deref` 特征将智能指针视为常规引用”（第 317 页）中讨论）以返回内部类型将是一个解决方案。如果我们不希望 `wrapper` 类型具有内部类型的所有方法——例如，为了限制 `wrapper` 类型的行为——我们将不得不手动实现仅我们想要的方法。

现在你知道新类型模式与特征的关系是如何使用的了；即使不涉及特征，它也是一种有用的模式。让我们转换焦点，看看一些与 Rust 类型系统交互的高级方式。

## 高级类型

Rust 类型系统有一些我们在本书中提到过但尚未讨论的功能。我们将首先讨论新类型的一般概念，并探讨为什么新类型作为类型很有用。然后我们将转向类型别名，这是一个与新类型类似但语义略有不同的功能。我们还将讨论 `!` 类型和动态大小类型。

**注意**

> 下一节假设你已经阅读了“使用新类型模式在外部类型上实现外部特征”（第 436 页）。

### 使用新类型模式实现类型安全和抽象

新类型模式对于迄今为止我们讨论的任务之外的工作也很有用，包括在静态上强制执行值永远不会被混淆以及指示值的单位。你在清单 19-15 中看到了使用新类型指示单位的示例：回想一下，`Millimeters` 和 `Meters` 结构体在新类型中包装了 `u32` 值。如果我们编写一个参数类型为 `Millimeters` 的函数，我们就无法编译一个意外尝试用 `Meters` 类型或普通 `u32` 值调用该函数的程序。

新类型模式的另一个用途是抽象掉类型的一些实现细节：例如，如果我们直接使用新类型来限制可用功能，新类型可以暴露与私有内部类型的 API 不同的公共 API。

新类型还可以隐藏内部实现。例如，我们可以提供一个 `People` 类型来包装一个 `HashMap<i32, String>`，该映射存储人员 ID 与其姓名的关联。使用 `People` 的代码只会与我们提供的公共 API 交互，例如向 `People` 集合添加姓名字符串的方法；该代码不需要知道我们在内部为名称分配 `i32` ID。新类型模式是实现封装的一种轻量级方式





为了隐藏实现细节，我们在“隐藏实现细节的封装”一节中讨论过，在第 372 页。

## 使用类型别名创建类型同义词

与 newtype 模式一起，Rust 提供了声明 *类型别名* 的功能，以给现有类型另起一个名字。为此，我们使用 `type` 关键字。例如，我们可以像这样创建别名 `Kilometers` 到 `i32`：

```rust
fn main() {
    type Kilometers = i32;
}
```

现在，别名 `Kilometers` 是 `i32` 的 *同义词*；与我们在清单 19-15 中创建的 `Millimeters` 和 `Meters` 类型不同，`Kilometers` 不是一个独立的新类型。具有类型 `Kilometers` 的值将与类型 `i32` 的值得到相同的处理：

```rust
fn main() {
    type Kilometers = i32;

    let x: i32 = 5;
    let y: Kilometers = 5;

    println!("x + y = {}", x + y);
}
```

因为 `Kilometers` 和 `i32` 是同一种类型，我们可以将两种类型的值相加，并可以将 `Kilometers` 值传递给接受 `i32` 参数的函数。但是，使用这种方法，我们无法获得之前讨论的 newtype 模式所带来的类型检查优势。

类型同义词的主要用例是减少重复。例如，我们可能有一个像这样的冗长类型：

```rust
Box<dyn Fn() + Send + 'static>
```

在函数签名和代码中到处作为类型注解编写这种冗长的类型既乏味又容易出错。想象一下，你的项目中充满了像清单 19-24 中那样的代码。

```rust
use std::io::Read;
use std::io::Write;
use std::thread;

fn main() {
    let f: Box<dyn Fn() + Send + 'static> = Box::new(|| println!("hi"));

    fn takes_long_type(f: Box<dyn Fn() + Send + 'static>) {
        // --snip--
    }

    fn returns_long_type() -> Box<dyn Fn() + Send + 'static> {
        // --snip--
    }
}
```

类型别名通过减少重复使这段代码更易于管理。在清单 19-25 中，我们为冗长的类型引入了一个名为 `Thunk` 的别名，并可以用较短的别名 `Thunk` 替换该类型的所有用法。

```rust
type Thunk = Box<dyn Fn() + Send + 'static>;

let f: Thunk = Box::new(|| println!("hi"));

fn takes_long_type(f: Thunk) {
    // --snip--
}

fn returns_long_type() -> Thunk {
    // --snip--
}
```

清单 19-25：引入类型别名 Thunk 以减少重复

这段代码读写起来要容易得多！为类型别名选择一个有意义的名称也有助于传达你的意图（*thunk* 是一个指将在稍后求值的代码的词，因此它是存储闭包的合适名称）。

类型别名也常与 `Result<T, E>` 类型一起用于减少重复。考虑标准库中的 `std::io` 模块。I/O 操作通常返回 `Result<T, E>` 来处理操作失败的情况。该库有一个 `std::io::Error` 结构体，表示所有可能的 I/O 错误。`std::io` 中的许多函数将返回 `Result<T, E>`，其中 E 是 `std::io::Error`，例如 `Write` trait 中的这些函数：

```rust
use std::io::Error;
use std::fmt;

pub trait Write {
    fn write(&mut self, buf: &[u8]) -> Result<usize, Error>;
    fn flush(&mut self) -> Result<(), Error>;

    fn write_all(&mut self, buf: &[u8]) -> Result<(), Error>;
    fn write_fmt(&mut self, fmt: fmt::Arguments) -> Result<(), Error>;
}
```

`Result<_, Error>` 被大量重复。因此，`std::io` 有这样的类型别名声明：

```rust
type Result<T> = Result<T, std::io::Error>;
```

因为此声明在 `std::io` 模块中，我们可以使用完全限定的别名 `std::io::Result<T>`——即，一个将 E 填充为 `std::io::Error` 的 `Result<T, E>`。`Write` trait 的函数签名最终看起来像这样：

```rust
pub trait Write {
    fn write(&mut self, buf: &[u8]) -> Result<usize>;
    fn flush(&mut self) -> Result<()>;

    fn write_all(&mut self, buf: &[u8]) -> Result<()>;
    fn write_fmt(&mut self, fmt: Arguments) -> Result<()>;
}
```

类型别名在两方面有帮助：它使代码更易于编写 _并且_ 它为整个 `std::io` 提供了一致的接口。因为它是一个别名，它只是另一个 `Result<T, E>`，这意味着我们可以使用任何适用于 `Result<T, E>` 的方法，以及像 `?` 运算符这样的特殊语法。

## 永不返回的 never 类型

Rust 有一个名为 `!` 的特殊类型，在类型理论术语中被称为 _空类型_，因为它没有值。我们更喜欢称其为 _never 类型_，因为当函数永不返回时，它占据返回类型的位置。这是一个示例：

```rust
fn bar() -> ! {
    // --snip--
}
```

这段代码读作“函数 bar 返回 never”。返回 never 的函数被称为 _发散函数_。我们无法创建类型 `!` 的值，因此 `bar` 永远不可能返回。

但是，一个你永远无法为其创建值的类型有什么用呢？回顾第 28 页清单 2-5 中的代码；我们在此处在清单 19-26 中复制了其中的一部分：

```rust
let guess: u32 = match guess.trim().parse() {
    Ok(num) => num,
    Err(_) => continue,
};
```

清单 19-26：以 continue 结尾的 match 分支

当时，我们跳过了这段代码中的一些细节。在第 104 页的“match 控制流运算符”中，我们讨论过 match 分支必须都返回相同的类型。因此，例如，以下代码无法工作：

```rust
let guess = match guess.trim().parse() {
    Ok(_) => 5,
    Err(_) => "hello",
};
```

在这段代码中，guess 的类型必须既是整数 _又_ 是字符串，而 Rust 要求 guess 只有一种类型。那么 `continue` 返回什么？我们是如何被允许从一个分支返回 `u32`，而另一个分支以 continue 结尾的，如清单 19-26 所示？

如你所料，continue 具有一个 `!` 值。也就是说，当 Rust 计算 guess 的类型时，它会查看两个 match 分支，前者的值为 `u32`，后者的值为 `!`。因为 `!` 永远不可能有值，Rust 决定 guess 的类型是 `u32`。

描述这种行为的正式方式是，类型 `!` 的表达式可以强制转换为任何其他类型。我们被允许用 `continue` 结束这个 match 分支，因为 `continue` 不返回值；相反，它将控制权移回循环顶部，因此在 `Err` 情况下，我们永远不会给 guess 赋值。

never 类型与 `panic!` 宏一起使用也很有用。回顾我们在 `Option<T>` 值上调用以生成值或 `panic!` 的 `unwrap` 函数。以下是它的定义：

```rust
impl<T> Option<T> {
    pub fn unwrap(self) -> T {
        match self {
            Some(val) => val,
            None => panic!("Called `Option::unwrap()` on a `None` value"),
        }
    }
}
```

在这段代码中，发生了与清单 19-26 中的 match 相同的事情：Rust 看到 `val` 具有类型 `T`，而 `panic!` 具有类型 `!`，因此整个 match 表达式的结果是 `T`。这段代码有效是因为 `panic!` 不产生值；它结束程序。在 `None` 情况下，我们不会从 `unwrap` 返回值，因此这段代码是有效的。

最后一个具有类型 `!` 的表达式是循环：

```rust
print!("forever ");

loop {
    print!("and ever ");
}
```

在这里，循环永不结束，因此 `!` 是表达式的值。但是，如果我们包含了 `break`，这就不成立了，因为循环在到达 break 时会终止。

## 动态大小类型和 Sized trait

由于 Rust 需要知道某些细节，例如为特定类型的值分配多少空间，其类型系统中有一个可能令人困惑的角落：*动态大小类型* 的概念。这些类型有时被称为 *DSTs* 或 *未定大小类型*，它们让我们编写代码，使用其大小只能在运行时才能知道的值。

让我们深入了解一种称为 `str` 的动态大小类型的细节，我们在本书中一直在使用它。没错，不是 `&str`，而是 `str` 本身是一个 DST。我们无法在运行时之前知道字符串有多长，这意味着我们不能创建类型为 `str` 的变量，也不能接受类型为 `str` 的参数。考虑以下无法工作的代码：

```rust
let s1: str = "Hello there!";
let s2: str = "How's it going?";
```





Rust 需要知道为特定类型的任何值分配多少内存，并且同一类型的所有值必须使用相同数量的内存。如果 Rust 允许我们编写这段代码，这两个 `str` 值将需要占用相同数量的空间。但它们长度不同：`s1` 需要 12 字节的存储空间，`s2` 需要 15 字节。这就是为什么无法创建持有动态大小类型的变量。

那我们该怎么办？在这种情况下，你已经知道答案了：我们将 `s1` 和 `s2` 的类型设为 `&str` 而不是 `str`。还记得在第 77 页的“字符串切片”中，我们说过切片数据结构存储切片的起始位置和长度。

所以虽然 `&T` 是一个存储 `T` 所在位置内存地址的单个值，但 `&str` 是 *两个* 值：`str` 的地址及其长度。因此，我们可以在编译时知道 `&str` 值的 *大小*：它是 `usize` 长度的两倍。也就是说，无论它引用的字符串有多长，我们总是知道 `&str` 的大小。一般来说，这就是动态大小类型在 Rust 中的使用方式：它们有一个额外的元数据位来存储动态信息的大小。动态大小类型的黄金法则是，我们必须始终将动态大小类型的值放在某种指针后面。

我们可以将 `str` 与各种指针组合：例如 `Box<str>` 或 `Rc<str>`。事实上，你以前见过这种情况，但使用的是另一种动态大小类型：trait。每个 trait 都是一种动态大小类型，我们可以使用 trait 的名称来引用它。在第 375 页的“使用允许不同类型值的 trait 对象”中，我们提到要将 trait 用作 trait 对象，必须将它们放在指针后面，例如 `&dyn Trait` 或 `Box<dyn Trait>`（`&Rc<dyn Trait>` 也可以）。

为了处理 DST，Rust 有一个特殊的 trait，称为 Sized trait，用于确定类型的大小是否在编译时已知。这个 trait 会自动实现于所有在编译时大小已知的类型上。此外，Rust 隐式地为每个泛型函数添加了 Sized 的约束。也就是说，像这样的泛型函数定义。

```
fn generic<T>(t: T) {
  // --snip--
}
```

实际上会被视为我们写了这样的代码：

```
fn generic<T: Sized>(t: T) {
  // --snip--
}
```

默认情况下，泛型函数只适用于在编译时大小已知的类型。但是，你可以使用以下特殊语法来放宽此限制：

```
fn generic<T: ?Sized>(t: &T) {
  // --snip--
}
```

对 ?Sized 的 trait 约束与对 Sized 的 trait 约束相反：我们会将其读作 "T 可能是 Sized，也可能不是"。此语法仅适用于 Sized，不适用于任何其他 trait。还要注意，我们将 `t` 参数的类型从 `T` 更改为 `&T`。因为该类型可能不是 Sized，所以我们需要将其放在某种指针后面使用。在这种情况下，我们选择了引用。

接下来，我们将讨论函数和闭包！

## 高级函数和闭包

最后，我们将探讨与函数和闭包相关的一些高级特性，包括函数指针和返回闭包。

### 函数指针

我们已经讨论过如何将闭包传递给函数；你也可以将普通函数传递给函数！当你想要传递已经定义的函数而不是定义一个新闭包时，这种技术很有用。使用函数指针这样做将允许你将函数作为参数传递给其他函数。函数会强制转换为类型 `fn`（小写 `f`），不要与 `Fn` 闭包 trait 混淆。`fn` 类型称为 *函数指针*。指定参数为函数指针的语法与闭包类似，如清单 19-27 所示。

```
src/main.rs
fn add_one(x: i32) -> i32 {
    x + 1
}

fn do_twice(f: fn(i32) -> i32, arg: i32) -> i32 {
    f(arg) + f(arg)
}

fn main() {
    let answer = do_twice(add_one, 5);

    println!("The answer is: {}", answer);
}
```

清单 19-27：使用 `fn` 类型接受函数指针作为参数

这段代码打印 `The answer is: 12.`。我们指定 `do_twice` 中的参数 `f` 是一个 `fn`，它接受一个 i32 类型的参数并返回一个 i32。然后我们可以在 `do_twice` 的函数体中调用 `f`。在 `main` 中，我们可以将函数名 `add_one` 作为第一个参数传递给 `do_twice`。

与闭包不同，`fn` 是一种类型而不是 trait，因此我们直接将 `fn` 指定为参数类型，而不是声明一个带有 `Fn` trait 之一作为 trait 约束的泛型类型参数。函数指针实现了所有三个闭包 trait（`Fn`、`FnMut` 和 `FnOnce`），因此你始终可以将函数指针作为参数传递给期望闭包的函数。最好使用泛型类型和闭包 trait 之一来编写函数，这样你的函数可以接受函数或闭包。

一个你只想接受 `fn` 而不接受闭包的示例是与没有闭包的外部代码交互时：C 函数可以接受函数作为参数，但 C 没有闭包。

作为可以使用内联定义的闭包或命名函数的示例，让我们看看 map 的用法。要使用 map 函数将数字向量转换为字符串向量，我们可以使用闭包，如下所示：

```
let list_of_numbers = vec![1, 2, 3];
let list_of_strings: Vec<String> = list_of_numbers
    .iter()
    .map(|i| i.to_string())
    .collect();
```

或者我们可以将函数命名为 map 的参数，而不是闭包，如下所示：

```
let list_of_numbers = vec![1, 2, 3];
let list_of_strings: Vec<String> = list_of_numbers
    .iter()
    .map(ToString::to_string)
    .collect();
```

请注意，我们必须使用在第 427 页的“高级 trait”中讨论过的完全限定语法，因为有多个名为 to_string 的函数可用。这里，我们使用的是在 ToString trait 中定义的 to_string 函数，标准库为任何实现 Display 的类型实现了该函数。

有些人偏好这种风格，有些人偏好使用闭包。它们最终编译为相同的代码，所以使用对你来说更清晰的风格。

我们还有一个有用的模式，它利用了元组结构体和元组结构体枚举变体的一个实现细节。这些类型使用 () 作为初始化器语法，看起来像函数调用。初始化器实际上被实现为从其参数构造实例的函数。我们可以将这些初始化器函数用作实现闭包 trait 的函数指针，这意味着我们可以将初始化器函数指定为接受闭包的方法的参数，如下所示：

```
enum Status {
    Value(u32),
    Stop,
}

let list_of_statuses: Vec<Status> =
    (0u32..20)
    .map(Status::Value)
    .collect();
```

这里我们使用 `Status::Value` 的初始化器函数，对 `map` 被调用的范围中的每个 `u32` 值创建 `Status::Value` 实例。有些人偏好这种风格，有些人偏好使用闭包。它们编译为相同的代码，所以使用对你来说更清晰的风格。

### 返回闭包

闭包由 trait 表示，这意味着你不能直接返回闭包。在大多数你可能想要返回 trait 的情况下，你可以改用实现该 trait 的具体类型作为函数的返回值。但你不能对闭包这样做，因为它们没有一个可返回的具体类型；例如，你不允许将函数指针 `fn` 用作返回类型。

以下代码尝试直接返回一个闭包，但无法编译：

```rust
fn returns_closure() -> Fn(i32) -> i32 {
    |x| x + 1
}
```

编译器错误如下：

```
error[E0277]: the trait bound `std::ops::Fn(i32) -> i32 + 'static:
   std::marker::Sized` is not satisfied
  -->
1 | fn returns_closure() -> Fn(i32) -> i32 {
  |                           ^^^^^^^^^^^^^^^ `std::ops::Fn(i32) -> i32 +
  |                           'static` does not have a constant size known at compile-time
  |
  = help: the trait `std::marker::Sized` is not implemented for
          `std::ops::Fn(i32) -> i32 + 'static`
  = note: the return type of a function must have a statically known size
```

错误再次引用了 `Sized` trait！Rust 不知道存储闭包需要多少空间。我们之前已经看到了这个问题的解决方案。我们可以使用 trait 对象：

```rust
fn returns_closure() -> Box<dyn Fn(i32) -> i32> {
    Box::new(|x| x + 1)
}
```

这段代码可以正常编译。有关 trait 对象的更多信息，请参阅第 [375](page-375.html) 页的“使用允许不同类型值的 trait 对象”。

接下来，让我们看看宏！





## 宏

在本书中，我们一直使用诸如 `print!` 这样的宏，但尚未充分探究宏是什么以及它如何工作。术语 *宏* 指的是 Rust 中的一组功能：带有 `macro_rules!` 的*声明式*宏和三种*过程式*宏：

- 自定义 `#[derive]` 宏，用于指定在结构体和枚举上使用 *派生* 属性时添加的代码
- 属性类宏，用于定义可用于任何项目的自定义属性
- 函数类宏，看起来像函数调用，但对指定为其参数的标记进行操作

我们将逐一讨论这些内容，但首先，让我们看看在已经有函数的情况下，为什么还需要宏。

## 宏与函数的区别

从根本上说，宏是一种编写能够编写其他代码的代码的方式，这被称为*元编程*。在附录 C 中，我们讨论了 *派生* 属性，它会为你生成各种 trait 的实现。在本书中，我们还使用了 `print!` 和 `vec!` 宏。所有这些宏都会*展开*以产生比你手动编写的更多代码。

元编程有助于减少你需要编写和维护的代码量，这也是函数的作用之一。然而，宏拥有函数所没有的一些额外能力。

函数签名必须声明函数的参数数量和类型。而另一方面，宏可以接受可变数量的参数：我们可以用一个参数调用 `println!("hello")`，或用两个参数调用 `println!("{}", name)`。此外，宏在编译器解释代码含义之前*展开*，因此宏可以例如在给定类型上实现一个 trait。函数做不到，因为函数在运行时被调用，而 trait 需要在编译时实现。

与实现函数相比，实现宏的缺点是宏定义比函数定义更复杂，因为你正在编写能够编写 Rust 代码的 Rust 代码。由于这种间接性，宏定义通常比函数定义更难阅读、理解和维护。

宏与函数之间的另一个重要区别是，你必须在文件中调用宏*之前*定义宏或将其引入作用域，而函数则可以在任何位置定义并在任何位置调用。

## 使用 `macro_rules!` 的声明式宏进行通用元编程

在 Rust 中，最广泛使用的宏形式是*声明式宏*。它们有时也被称为“按示例定义的宏”、“`macro_rules!` 宏”，或者简称为“宏”。从本质上讲，声明式宏允许你编写类似于 Rust *匹配* 表达式的内容。如第 6 章所讨论，匹配表达式是控制结构，它获取一个表达式，将表达式的结果值与模式进行比较，然后运行与匹配模式关联的代码。宏也将一个值与与特定代码关联的模式进行比较；在这种情况下，该值是传递给宏的字面 Rust 源代码；模式与该源代码的结构进行比较；当匹配时，与每个模式关联的代码会替换传递给宏的代码。这一切都在编译期间发生。

要定义宏，你使用 macro_rules! 构造。让我们通过查看 vec! 宏的定义来探索如何使用 macro_rules!。第 8 章介绍了如何使用 vec! 宏创建带有特定值的新向量。例如，以下宏创建一个包含三个整数的新向量：

```rust
let v: Vec<u32> = vec![1, 2, 3];
```

我们也可以使用 vec! 宏创建包含两个整数的向量或包含五个字符串切片的向量。我们无法使用函数来做同样的事情，因为我们事先不知道值的数量或类型。清单 19-28 显示了 vec! 宏的略微简化定义。

```rust
#[macro_export]
macro_rules! vec {
    ( $( $x:expr ),* ) => {
        {
            let mut temp_vec = Vec::new();
            $(
                temp_vec.push($x);
            )*
            temp_vec
        }
    }
}
```

清单 19-28：vec! 宏定义的简化版本

> **注意**
> 标准库中 vec! 宏的实际定义包含用于预先分配正确内存量的代码。该代码是一种优化，我们在此未包含，以使示例更简单。

`#[macro_export]` 注释 1 表示，每当定义宏的 crate 被引入作用域时，都应使该宏可用。如果没有此注释，宏无法被引入作用域。

然后，我们以 macro_rules! 和我们正在定义的宏名称（不带感叹号）2 开始宏定义。名称（在此例中为 vec）后面跟着表示宏定义主体的花括号。

vec! 主体中的结构与匹配表达式的结构相似。这里我们有一个分支，带有模式 `( $( $x:expr ),* )`，后跟 `=>` 和与此模式关联的代码块 3。如果模式匹配，将发出关联的代码块。鉴于这是该宏中唯一的模式，只有一种有效的匹配方式；任何其他模式都会导致错误。更复杂的宏将有多个分支。

宏定义中的有效模式语法与第 18 章介绍的模式语法不同，因为宏模式是与 Rust 代码结构而非值进行匹配的。让我们逐一了解清单 19-28 中模式片段的含义；有关完整的宏模式语法，请参阅 [参考文档](https://doc.rust-lang.org/stable/reference/macros.html)。

首先，一组括号涵盖整个模式。接下来是美元符号 ($)，后跟一组括号，用于捕获括号内匹配模式的值，以便在替换代码中使用。在 $() 内是 $e:expr，它匹配任何 Rust 表达式，并将表达式命名为 $e。

$() 后面的逗号表示，与 $() 中的代码匹配的代码后可以可选地出现一个字面逗号分隔符。* 指定模式匹配 * 前面的内容零次或多次。

当我们用 vec![1, 2, 3] 调用此宏时，$e 模式与三个表达式 1、2 和 3 匹配三次。

现在让我们看看与此分支关联的代码主体中的模式：temp_vec.push() $e 在 $() 内，$*$e 会为模式中与 $() 匹配的每个部分生成，具体次数取决于模式匹配的次数。$e $ 将被每个匹配的表达式替换。当我们用 vec![1, 2, 3] 调用此宏时，替换此宏调用的生成代码将如下所示：

```rust
let mut temp_vec = Vec::new();
temp_vec.push(1);
temp_vec.push(2);
temp_vec.push(3);
temp_vec
```

我们已经定义了一个可以接受任意数量的任意类型参数，并能生成代码以创建包含指定元素的向量的宏。

macro_rules! 存在一些奇怪的边缘情况。未来，Rust 将拥有第二种声明式宏，其工作方式类似，但会修复其中一些边缘情况。在那次更新之后，macro_rules! 将实际上被弃用。考虑到这一点，以及大多数 Rust 程序员使用宏的次数多于编写宏的事实，我们将不再进一步讨论 macro_rules!。要了解有关如何编写宏的更多信息，请查阅在线文档或其他资源，例如 [《Rust 宏小书》](https://daniellek.github.io/llbom/book/index.html)。

## 用于从属性生成代码的过程式宏

宏的第二种形式是*过程式宏*，它们的行为更像函数（并且是一种过程）。过程式宏接受一些代码作为输入，对该代码进行操作，并产生一些代码作为输出，而不是像声明式宏那样与模式匹配并用其他代码替换代码。

三种过程式宏（自定义 derive、属性类和函数类）的工作方式都类似。

创建过程式宏时，定义必须位于具有特殊 crate 类型的独立 crate 中。这是出于我们希望将来消除的复杂技术原因。使用过程式宏看起来就像清单 19-29 中的代码，其中 some_attribute 是使用特定宏的占位符。

```rust
src/lib.rs
use proc_macro;

#[some_attribute]
pub fn some_name(input: TokenStream) -> TokenStream {
}
```

*清单 19-29：使用过程式宏的示例*

定义过程式宏的函数将 `TokenStream` 作为输入并生成 `TokenStream` 作为输出。`TokenStream` 类型由随 Rust 提供的 proc_macro crate 定义，表示一系列标记。这是宏的核心：宏正在操作的源代码构成输入 `TokenStream`，而宏生成的代码是输出 `TokenStream`。该函数还附带一个属性，用于指定我们正在创建哪种过程式宏。我们可以在同一个 crate 中拥有多种过程式宏。

让我们来看看不同种类的过程式宏。我们将从自定义 derive 宏开始，然后解释使其他形式有所不同的细微差异。

## 如何编写自定义 derive 宏

让我们创建一个名为 hello_macro 的 crate，它定义一个名为 `HelloMacro` 的 trait，该 trait 具有一个名为 `hello_macro` 的关联函数。我们不要求 crate 用户为每种类型实现 `HelloMacro` trait，而是提供一个过程式宏，让用户可以使用 `#[derive(HelloMacro)]` 标注其类型，以获得 `hello_macro` 函数的默认实现。默认实现将 `println!` 输出 `Hello, Macro! My name is {}`，其中 `TypeName` 是定义该 trait 的类型的名称。换句话说，我们将编写一个 crate，使另一位程序员能够使用我们的 crate 编写类似清单 19-30 的代码。





src/main.rs

```
use hello_macro::HelloMacro;
use hello_macro_derive::HelloMacro;

#[derive(HelloMacro)]
struct Pancakes;

fn main() {
    Pancakes::hello_macro();
}
```

### 清单 19-30: 使用我们的过程宏时用户能够编写的代码

这段代码在完成后将打印 "Hello, Macro! My name is Pancakes!"。第一步是创建一个新的库 crate，如下所示：

```
$ cargo new hello_macro --lib
```

接下来，我们将定义 HelloMacro trait 及其关联函数：

src/lib.rs

```
pub trait HelloMacro {
    fn hello_macro();
}
```

我们有了 trait 及其函数。此时，crate 用户可以实现该 trait 以达到所需功能，如下所示：

```
use hello_macro::HelloMacro;

struct Pancakes;

impl HelloMacro for Pancakes {
    fn hello_macro() {
        println!("Hello, Macro! My name is Pancakes!");
    }
}

fn main() {
    Pancakes::hello_macro();
}
```

然而，他们需要为每个想要与 hello_macro 一起使用的类型编写实现块；我们希望免去他们这项工作。

此外，我们目前还无法为 hello_macro 函数提供默认实现来打印实现该 trait 的类型的名称：Rust 没有反射能力，因此无法在运行时查找类型的名称。我们需要一个宏在编译时生成代码。

下一步是定义过程宏。在撰写本文时，过程宏需要位于它们自己的 crate 中。最终，此限制可能会被解除。结构化 crates 和宏的约定如下：对于名为 **foo** 的 crate，自定义 derive 过程宏 crate 称为 **foo_derive**。让我们在我们的 **hello_macro** 项目中启动一个名为 **hello_macro_derive** 的新 crate：

```
$ cargo new hello_macro_derive --lib
```

我们的两个 crate 关系紧密，因此我们在 **hello_macro** crate 的目录中创建过程宏 crate。如果我们更改了 **hello_macro** 中的 trait 定义，我们还需要更改 **hello_macro_derive** 中过程宏的实现。这两个 crate 需要分别发布，使用这些 crate 的程序员需要将两者都添加为依赖项并将两者都引入作用域。我们也可以让 **hello_macro** crate 将 **hello_macro_derive** 用作依赖项并重新导出过程宏代码。但是，我们构建项目的方式使得程序员即使不想要 *派生* 功能，也可以使用 **hello_macro**。

我们需要将 **hello_macro_derive** crate 声明为过程宏 crate。我们还需要来自 **syn** 和 **quote** crate 的功能，如你稍后所见，因此需要将它们添加为依赖项。将以下内容添加到 **hello_macro_derive** 的 **Cargo.toml** 文件中：

![](img/bbd319a26287a2bfc6b979b7d4f184a4_482_0.png)

要开始定义过程宏，请将清单 19-31 中的代码放入 **hello_macro_derive** crate 的 **src/lib.rs** 文件中。请注意，在我们为 **impl_hello_macro** 函数添加定义之前，这段代码无法编译。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_482_1.png)

### 清单 19-31: 大多数过程宏 crate 处理 Rust 代码所需的代码

请注意，我们已将代码分为 `hello_macro_derive` 函数（负责解析 `TokenStream`）和 `impl_hello_macro` 函数（负责转换语法树）：这样编写过程宏更加方便。外部函数（本例中为 `hello_macro_derive`）中的代码对于你遇到或创建的几乎每个过程宏都将相同。你在内部函数（本例中为 `impl_hello_macro`）体中指定的代码将取决于你的过程宏的用途。

我们介绍了三个新 crate：`proc_macro`、`syn`（可从 `https://crates.io/crates/syn` 获取）和 `quote`（可从 `https://crates.io/crates/quote` 获取）。`proc_macro` crate 随 Rust 一起提供，因此我们不需要将其添加到 `Cargo.toml` 的依赖项中。`proc_macro` crate 是编译器的 API，允许我们从代码中读取和操作 Rust 代码。

`syn` crate 将 Rust 代码从字符串解析为我们可以对其进行操作的数据结构。`quote` crate 将 `syn` 数据结构转换回 Rust 代码。这些 crate 使解析我们可能想要处理的任何类型的 Rust 代码变得简单得多：为 Rust 代码编写一个完整的解析器并非易事。

当我们的库的用户在类型上指定 `#[derive(HelloMacro)]` 时，将调用 `hello_macro_derive` 函数。之所以可能，是因为我们在此处用 `proc_macro_derive` 注释了 `hello_macro_derive` 函数，并指定了名称 `HelloMacro`，该名称与我们的 trait 名称匹配；这是大多数过程宏遵循的约定。

`hello_macro_derive` 函数首先将输入从 `TokenStream` 转换为我们可以随后解释和操作的数据结构。这就是 `syn` 发挥作用的地方。`syn` 中的 parse 函数接受一个 `TokenStream` 并返回一个表示解析后的 Rust 代码的 `DeriveInput` 结构体。清单 19-32 显示了我们从解析结构体 `Pancakes` 中获得的 `DeriveInput` 结构体的相关部分：

```
DeriveInput {
    // --snip--
    ident: Ident {
        ident: "Pancakes",
        span: #0 bytes(95..103)
    },
    data: Struct(
        DataStruct {
            struct_token: Struct,
            fields: Unit,
            semi_token: Some(
                Semi
            )
        }
    )
}
```

### 清单 19-32. 解析带有清单 19-30 中 `macro's` 属性的代码时获得的 `DeriveInput` 实例

此结构体的字段表明我们解析的 Rust 代码是一个带有 `ident`（标识符，即名称）的单元结构体，名为 Pancakes。此结构体上有更多字段用于描述各种 Rust 代码；有关更多信息，请查看 `DeriveInput` 的 syn 文档：https://docs.rs/syn/0.14.4/syn/struct.DeriveInput.html。

很快我们将定义 `impl_hello_macro` 宏函数，我们将在其中构建想要包含的新 Rust 代码。但在此之前，请注意，我们的 derive 宏的输出也是一个 `TokenStream`。返回的 `TokenStream` 会添加到 crate 用户编写的代码中，因此当他们编译 crate 时，将获得我们在修改后的 `TokenStream` 中提供的额外功能。

你可能已经注意到，我们正在调用 `unwrap`，以便如果在此处对 `syn::parse` 函数的调用失败，则导致 `hello_macro_derive` 函数 panic。对于我们的过程宏来说，在出错时 panic 是必要的，因为过程宏 derive 函数必须返回 `TokenStream` 而不是 `Result`，以符合过程宏 API。我们通过使用 `unwrap` 简化了此示例；在生产代码中，你应该使用 `panic!` 或 `expect` 提供关于出了什么问题的更具体错误消息。

现在我们有了将带注释的 Rust 代码从 `TokenStream` 转换为 `DeriveInput` 实例的代码，让我们生成在带注释类型上实现 `HelloMacro` trait 的代码，如清单 19-33 所示。

```rust
// hello_macro_derive/src/lib.rs

fn impl_hello_macro(ast: &syn::DeriveInput) -> TokenStream {
    let name = ast.ident;
    let gen = quote! {
        impl HelloMacro for #name {
            fn hello_macro() {
                println!("Hello, Macro! My name is {}", stringify!(#name));
            }
        }
    };
    gen.into()
}
```

### 清单 19-33: 使用解析后的 Rust 代码实现 `HelloMacro` trait

我们使用 `ast.ident` 获取一个包含带注释类型名称（标识符）的 `Ident` 结构体实例。清单 19-32 中的结构体显示，当我们在清单 19-30 的代码上运行 `impl_hello_macro` 函数时，我们获得的 `ident` 将具有值为 "Pancakes" 的 `ident` 字段。因此，清单 19-33 中的 name 变量将包含一个 `Ident` 结构体实例，打印时将是字符串 "Pancakes"，即清单 19-30 中结构体的名称。

`quote!` 宏允许我们定义想要返回的 Rust 代码。编译器期望得到与 `quote!` 宏执行的直接结果不同的内容，因此我们需要将其转换为 `TokenStream`。我们通过调用 `into` 方法来实现这一点，该方法消耗此中间表示并返回所需的 `TokenStream` 类型的值。

`quote!` 宏还提供了一些非常酷的模板机制：我们可以输入 `#name`，`quote!` 将用变量中的值替换它。





name。你甚至可以进行一些类似常规宏工作方式的重复。查看 quote crate 的文档，网址为 https://docs.rs/quote，以获取详细介绍。

我们希望我们的过程宏为用户标注的类型生成我们的 `HelloMacro` trait 的实现，我们可以通过使用 `#name` 来获取该类型。该 trait 实现有一个函数 `hello_macro`，其主体包含我们想要提供的功能：打印 `Hello, Macro! My name is`，然后是标注类型的名称。

此处使用的 `stringify!` 宏是 Rust 内置的。它接受一个 Rust 表达式，例如 `1 + 2`，并在编译时将表达式转换为字符串字面量，例如 `"1 + 2"`。这与 `format!` 或 `println!` 宏不同，后者会对表达式求值，然后将结果转换为 `String`。`#name` 输入可能是一个要原样打印的表达式，因此我们使用 `stringify!`。使用 `stringify!` 还可以通过在编译时将 `#name` 转换为字符串字面量来节省一次分配。

此时，cargo build 应该可以在 `hello_macro` 和 `hello_macro_derive` 中都成功完成。让我们将这些 crate 与清单 19-30 中的代码连接起来，看看过程宏的实际效果！在你的 `projects` 目录中使用 `cargo new panicles` 创建一个新的二进制项目。我们需要在 panicles crate 的 `Cargo.toml` 中将 `hello_macro` 和 `hello_macro_derive` 添加为依赖项。如果你将 `hello_macro` 和 `hello_macro_derive` 的版本发布到 https://crates.io/，它们将是常规依赖项；否则，你可以按如下方式将它们指定为路径依赖项：

```
[dependencies]
hello_macro = { path = "../hello_macro" }
hello_macro_derive = { path = "../hello_macro/hello_macro_derive" }
```

将清单 19-30 中的代码放入 `src/main.rs`，并运行 `cargo run`：它应该打印 `Hello, Macro! My name is Panicles!` 过程宏中的 `HelloMacro` trait 实现已被包含，而无需 panicles crate 自行实现；`#[derive(HelloMacro)]` 添加了该 trait 实现。

接下来，让我们探讨其他类型的过程宏与自定义派生宏有何不同。

## 属性类宏

属性类宏与自定义派生宏类似，但它们不是为 `derive` 属性生成代码，而是允许你创建新属性。它们也更灵活：`derive` 仅适用于结构体和枚举；属性也可以应用于其他项目，例如函数。以下是使用属性类宏的示例：假设你有一个名为 `route` 的属性，在使用 Web 应用程序框架时用于标注函数：

```rust
#[route(GET, "/")]
fn index() {
```

这个 `#[route]` 属性将由框架定义为过程宏。宏定义函数的签名如下所示：

```rust
#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
```

这里，我们有两个 `TokenStream` 类型的参数。第一个用于属性的内容：即 `GET` 和 `"/"` 部分。第二个是属性所附加项目的主体：在此例中，即 `fn index() { }` 以及函数其余部分的主体。

除此之外，属性类宏的工作方式与自定义派生宏相同：你创建一个 `proc-macro` crate 类型的 crate，并实现一个生成所需代码的函数！

## 函数类宏

函数类宏定义看起来像函数调用的宏。与 `macro_rules!` 宏类似，它们比函数更灵活；例如，它们可以接受未知数量的参数。但是，`macro_rules!` 宏只能使用我们在“使用 `macro_rules!` 进行通用元编程的声明式宏”中讨论的类 match 语法定义，该内容在第 446 页。函数类宏接受一个 `TokenStream` 参数，其定义使用 Rust 代码操作该 `TokenStream`，方式与其他两种过程宏相同。函数类宏的一个示例是 `sql!` 宏，其调用方式可能如下：

```rust
let sql = sql!(SELECT * FROM posts WHERE id=1);
```

该宏将解析其中的 SQL 语句并检查其语法是否正确，这比 `macro_rules!` 宏能做的要复杂得多。`sql!` 宏的定义如下：

```rust
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
```

此定义与自定义派生宏的签名类似：我们接收括号内的标记，并返回我们想要生成的代码。

## 总结

好了！现在你的工具箱里有一些 Rust 特性，虽然你不会经常使用，但会知道在非常特定的情况下它们是可用的。我们介绍了几个复杂主题，以便当你在错误消息建议或他人代码中遇到它们时，能够识别这些概念和语法。请将本章作为参考，指导你找到解决方案。

接下来，我们将把本书中讨论的所有内容付诸实践，再做一个项目！

# 20

# 最终项目：构建多线程 Web 服务器

![](img/bbd319a26287a2bfc6b979b7d4f184a4_488_0.png)

这是一段漫长的旅程，但我们已到达本书的末尾。在本章中，我们将一起构建另一个项目，以演示我们在最后几章中介绍的一些概念，同时回顾一些早期的课程。

对于我们的最终项目，我们将构建一个 Web 服务器，它会说“Hello！”，并在 Web 浏览器中如图 20-1 所示。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_488_1.png)

*图 20-1：我们的最终共享项目*

构建 Web 服务器的计划如下：

- 1. 了解一些 TCP 和 HTTP 的知识。
- 2. 在套接字上监听 TCP 连接。
- 3. 解析少量 HTTP 请求。
- 4. 创建适当的 HTTP 响应。
- 5. 使用线程池提高服务器的吞吐量。

但在开始之前，我们应该提及一个细节：我们将使用的方法不是使用 Rust 构建 Web 服务器的最佳方式。https://crates.io/ 上有许多可用于生产的 crate，它们提供的 Web 服务器和线程池实现比我们构建的更完整。

然而，本章的目的是帮助你学习，而不是走捷径。因为 Rust 是一种系统编程语言，我们可以选择想要使用的抽象级别，并可以进入比其他语言可能或实际更低的层级。我们将手动编写基本的 HTTP 服务器和线程池，以便你了解未来可能使用的 crate 背后的通用思想和技术。

## 构建单线程 Web 服务器

我们将先让单线程 Web 服务器运行起来。在开始之前，让我们快速概览一下构建 Web 服务器所涉及的协议。这些协议的细节超出了本书的范围，但简要概述将为你提供所需的信息。

Web 服务器涉及的两个主要协议是超文本传输协议（HTTP）和传输控制协议（TCP）。这两个协议都是请求-响应协议，这意味着客户端发起请求，服务器监听请求并向客户端提供响应。这些请求和响应的内容由协议定义。

TCP 是较低级别的协议，描述了信息如何从一个服务器传输到另一个服务器的细节，但不指定该信息是什么。HTTP 在 TCP 之上构建，通过定义请求和响应的内容。从技术上讲，可以将 HTTP 与其他协议一起使用，但在绝大多数情况下，HTTP 通过 TCP 发送其数据。我们将使用 TCP 和 HTTP 请求及响应的原始字节。

## 监听 TCP 连接

我们的 Web 服务器需要监听 TCP 连接，因此这是我们要处理的第一部分。标准库提供了一个 `std::net` 模块，允许我们执行此操作。让我们按常规方式创建一个新项目：

```
$ cargo new hello
Created binary (application) `hello` project
$ cd hello
```





现在在 `src/main.rs` 中输入清单 20-1 的代码以开始。此代码将在地址 127.0.0.1:7878 上监听传入的 TCP 流。当它收到一个传入流时，它将打印 `Connection established!`。

```rust
use std::net::TcpListener;

fn main() {
    let listener = TcpListener::bind("127.0.0.1:7878").unwrap();
    for stream in listener.incoming() {
        let stream = stream.unwrap();
        println!("Connection established!");
    }
}
```

*清单 20-1：监听传入流并在收到流时打印消息*

使用 `TcpListener`，我们可以在地址 127.0.0.1:7878 上监听 TCP 连接 **1**。在地址中，冒号前的部分是代表你计算机的 IP 地址（这在每台计算机上都是相同的，并不特指作者的计算机），而 7878 是端口。我们选择这个端口有两个原因：HTTP 通常在此端口上被接受，并且 7878 是在电话上输入 `rust` 时对应的数字。

在此场景中，`bind` 函数的工作方式类似于 `new` 函数，因为它将返回一个新的 `TcpListener` 实例。该函数被称为 `bind` 的原因是，在网络中，连接到一个端口以进行监听被称为“绑定到端口”。

`bind` 函数返回一个 `Result<T, E>`，这表明绑定可能会失败。例如，连接到端口 80 需要管理员权限（非管理员只能监听高于 1024 的端口），因此如果我们尝试在不是管理员的情况下连接到端口 80，绑定将不起作用。另一个例子是，如果我们运行程序的两个实例，从而有两个程序监听同一端口，绑定也不会起作用。因为我们只是为了学习目的编写一个基本服务器，所以我们不必担心处理这类错误；相反，我们使用 `unwrap` 在发生错误时停止程序。

`TcpListener` 上的 `incoming` 方法返回一个迭代器，它为我们提供一系列流 **2**（更具体地说，是类型为 `TcpStream` 的流）。单个 `stream` 表示客户端和服务器之间的打开连接。一个 *连接* 是客户端连接到服务器、服务器生成响应、服务器关闭连接的完整请求和响应过程的名称。因此，`TcpStream` 将从自身读取以查看客户端发送了什么，然后允许我们将响应写入流。总体而言，这个 for 循环将依次处理每个连接，并为我们提供一系列流来处理。

目前，我们对流的处理包括在流有任何错误时调用 `unwrap` 来终止程序 **3**；如果没有错误，程序将打印一条消息 **4**。我们将在下一个清单中为成功情况添加更多功能。当客户端连接到服务器时，我们可能从 `incoming` 方法收到错误的原因是，我们并非实际上在遍历连接。相反，我们在遍历 *连接尝试*。连接可能出于多种原因不成功，其中许多原因与操作系统特定。例如，许多操作系统对它们可以支持的同时打开连接的数量有限制；超过该数量的新连接尝试将产生错误，直到一些打开的连接被关闭。

让我们尝试运行此代码！在终端中调用 `cargo run`，然后在 Web 浏览器中加载 `127.0.0.1:7878`。浏览器应显示类似“Connection reset”的错误消息，因为服务器当前没有发送任何数据。但是当你查看终端时，你应该看到浏览器连接到服务器时打印的几条消息！

```
Running `target/debug/hello`
Connection established!
Connection established!
Connection established!
```

有时，你会看到针对一个浏览器请求打印了多条消息；原因可能是浏览器既在请求页面，也在请求其他资源，例如出现在浏览器标签页中的 `favicon.ico` 图标。

也可能是浏览器尝试多次连接到服务器，因为服务器没有返回任何数据。当 `stream` 超出作用域并在循环结束时被释放时，连接作为释放实现的一部分被关闭。浏览器有时会通过重试来处理关闭的连接，因为问题可能是暂时的。重要的是，我们已成功获得对 TCP 连接的句柄！

在运行完特定版本的代码后，请记住通过按 **CTRL-C** 停止程序。然后在每次进行一组代码更改后重新启动 `cargo run`，以确保你运行的是最新代码。

## 读取请求

让我们实现从浏览器读取请求的功能！为了分离首先获取连接然后对连接采取某些操作的关注点，我们将启动一个新函数来处理连接。在这个新的 `handle_connection` 函数中，我们将从 TCP 流读取数据并打印，以便我们可以看到从浏览器发送的数据。将代码更改为类似于清单 20-2 的样子。

```rust
use std::io::prelude::*;
use std::net::TcpStream;
use std::net::TcpListener;

fn main() {
    let listener = TcpListener::bind("127.0.0.1:7878").unwrap();
    for stream in listener.incoming() {
        let stream = stream.unwrap();

        handle_connection(stream);
    }
}

fn handle_connection(mut stream: TcpStream) {
    let mut buffer = [0; 512];

    stream.read(&mut buffer).unwrap();

    println!("Request: {}", String::from_utf8_lossy(&buffer[..]));
}
```

*清单 20-2：从 TcpStream 读取并打印数据*

我们将 std::io::prelude 引入作用域，以获取允许我们从流读取和写入流的某些特征 1。在 main 函数的 for 循环中，我们不再打印一条表示已建立连接的消息，而是调用新的 handle_connection 函数并将流传递给它 2。

在 handle_connection 函数中，我们已将 stream 参数设为可变 3。原因是 TcpStream 实例会在内部跟踪它返回给我们的数据。它可能读取比我们请求的更多数据，并将这些数据保存到下次我们请求数据时。因此它需要是 mut，因为其内部状态可能会改变；通常，我们认为“读取”不需要变更，但在这种情况下，我们需要 mut 关键字。

接下来，我们需要实际从流中读取。我们分两步完成：首先，我们在栈上声明一个缓冲区以保存读取的数据 4。我们将缓冲区设为 512 字节，这足以容纳基本请求的数据，并满足本章的目的。如果我们想要处理任意大小的请求，缓冲区管理将需要更复杂；我们暂时保持简单。我们将缓冲区传递给 stream.read，它将从 TcpStream 读取字节并将它们放入缓冲区 5。

其次，我们将缓冲区中的字节转换为字符串并打印该字符串 6。String::from_utf8_lossy 函数接受一个 &[u8] 并从中生成一个 String。名称中的“有损”部分指示该函数在看到无效 UTF-8 序列时的行为：它将用 �（U+FFFD 替换字符）替换无效序列。你可能会看到缓冲区中未被请求数据填充的字符的替换字符。

让我们尝试此代码！启动程序，并在 Web 浏览器中再次发出请求。请注意，我们在浏览器中仍然会收到错误页面，但我们程序在终端中的输出现在将类似于此：

```
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
Finished dev [unoptimized + debuginfo] target(s) in 0.42 secs
     Running `target/debug/hello`
Request: GET / HTTP/1.1
Host: 127.0.0.1:7878
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; rv:52.0) Gecko/20100101
```




## 深入了解 HTTP 请求

取决于你的浏览器，你可能会得到略有不同的输出。现在我们正在打印请求数据，我们可以通过查看请求：GET 后面的路径来了解为什么一个浏览器请求会产生多个连接。如果重复的连接都在请求 /，我们知道浏览器正在尝试反复获取 /，因为它没有从我们的程序中得到响应。让我们分解这些请求数据，以了解浏览器正在向我们的程序请求什么。

```
Firefox/52.0
Accept: text/html, application/xhtml+xml, application/xml;q=0.9, */*;q=0.8
Accept-Language: en-US, en;q=0.5
Accept-Encoding: gzip, deflate
Connection: keep-alive
Upgrade-Insecure-Requests: 1
```

HTTP 是一种基于文本的协议，请求采用以下格式：

```
Method Request-URI HTTP-Version CRLF
headers CRLF
message-body
```

第一行是请求行，包含有关客户端正在请求什么的信息。请求行的第一部分指示正在使用的方法，例如 GET 或 POST，它描述了客户端发出此请求的方式。我们的客户端使用了 GET 请求。

请求行的下一部分是 /，它指示客户端正在请求的统一资源标识符（URI）：URI 几乎，但不完全与统一资源定位符（URL）相同。URI 和 URL 之间的区别对于本章的目的来说并不重要，但 HTTP 规范使用 URI 这个术语，因此我们可以在这里在脑海中将 URL 替换为 URI。

最后一部分是客户端使用的 HTTP 版本，然后请求行以 CRLF 序列结束。（CRLF 代表回车和换行，这些术语源自打字机时代！）CRLF 序列也可以写成 \r\n，其中 \r 是回车，\n 是换行。CRLF 序列将请求行与其余请求数据分开。请注意，打印 CRLF 时，我们看到的是新行开始，而不是 \r\n。

查看我们迄今从运行程序中收到的请求行数据，我们看到 GET 是方法，/ 是请求 URI，HTTP/1.1 是版本。

请求行之后，从 host: 开始的其余行是标头。GET 请求没有主体。

尝试从不同的浏览器发出请求或请求不同的地址，例如 127.0.0.1:7878/test，以查看请求数据如何变化。

既然我们知道浏览器在请求什么，让我们发回一些数据！

## 编写响应

现在我们将实现响应客户端请求而发送数据。响应采用以下格式：

```
HTTP-Version Status-Code Reason-Phrase CRLF
headers CRLF
message-body
```

第一行是状态行，包含响应中使用的 HTTP 版本、总结请求结果的数字状态码以及提供状态码文本描述的原因短语。CRLF 序列之后是任何标头、另一个 CRLF 序列以及响应的主体。

以下是一个使用 HTTP 版本 1.1、状态码为 200、OK 原因短语、无标头和无主体的响应示例：

```
HTTP/1.1 200 OK\r\n\r\n
```

状态码 200 是标准成功响应。该文本是一个微小的成功 HTTP 响应。让我们将其写入流中作为对成功请求的响应！从 handle_connection 函数中，删除打印请求数据的 println! 并用清单 20-3 中的代码替换它。

```
fn handle_connection(mut stream: TcpStream) {
    let mut buffer = [0; 512];
    stream.read(&mut buffer).unwrap();
    let response = "HTTP/1.1 200 OK\r\n\r\n";
    stream.write(response.as_bytes()).unwrap();
    stream.flush().unwrap();
}
```

清单 20-3：将微小的成功 HTTP 响应写入流

第一行新代码定义了保存成功消息数据的 response 变量。然后我们在 response 上调用 as_bytes 将数据转换为字节。stream 上的方法采用 [u8] 并将这些字节直接发送到连接中。

由于写入操作可能会失败，我们像以前一样对任何错误结果使用 unwrap。同样，在实际应用程序中，您会在此处添加错误处理。

最后，flush 会等待并阻止程序继续，直到所有字节都写入连接。TcpStream 包含一个内部缓冲区，以最大限度地减少对底层操作系统的调用。

做出这些更改后，让我们运行代码并发出请求。我们不再向终端打印任何数据，因此除了 Cargo 的输出外，我们不会看到任何输出。当您在 Web 浏览器中加载 `127.0.0.1:7878` 时，您应该会看到一个空白页而不是错误。您刚刚手动编码了一个 HTTP 请求和响应！

### 返回真实 HTML

让我们实现返回不仅仅是空白页的功能。在项目目录的根目录下（而不是 `src` 目录中）创建一个名为 `hello.html` 的新文件。您可以输入任何想要的 HTML；清单 20-4 显示了一种可能性。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Hello!</title>
</head>
<body>
    <h1>Hello!</h1>
    <p>Hi from Rust</p>
</body>
</html>
```

*清单 20-4：要在响应中返回的示例 HTML 文件*

这是一个带有标题和一些文本的最小 HTML5 文档。为了在收到请求时从服务器返回此内容，我们将按清单 20-5 所示修改 handle_connection 以读取 HTML 文件，将其作为主体添加到响应中并发送它。

```rust
use std::fs;
// --Snip--
fn handle_connection(mut stream: TcpStream) {
    let mut buffer = [0; 512];
    stream.read(&mut buffer).unwrap();

    let contents = fs::read_to_string("hello.html").unwrap();

    let response = format!("HTTP/1.1 200 OK\r\n\r\n{}", contents);

    stream.write(response.as_bytes()).unwrap();
    stream.flush().unwrap();
}
```

*清单 20-5：将 hello.html 的内容作为响应主体发送*

我们在顶部添加了一行，将标准库的文件系统模块引入作用域 `①`。将文件内容读取为字符串的代码应该很熟悉；我们在第 12 章中读取 I/O 项目的文件内容时使用过它，如第 237 页的清单 12-4 所示。

接下来，我们使用 `format!` 将文件内容作为成功响应的主体添加进去 `②`。

使用 `cargo run` 运行此代码并在浏览器中加载 `127.0.0.1:7878`；您应该能看到您的 HTML 渲染出来！

目前，我们忽略了 `buffer` 中的请求数据，只是无条件地发回 HTML 文件的内容。这意味着如果您在浏览器中尝试请求 `127.0.0.1:7878/something-else`，您仍然会收到相同的 HTML 响应。我们的服务器非常有限，这不是大多数 Web 服务器所做的。我们希望根据请求自定义响应，并且仅针对对 `/` 的格式正确的请求发回 HTML 文件。

## 验证请求并选择性响应

目前，无论客户端请求什么，我们的 Web 服务器都会返回文件中的 HTML。让我们添加功能，在返回 HTML 文件之前检查浏览器是否正在请求 `/`，如果浏览器请求其他内容则返回错误。为此，我们需要修改 `handle_connection`，如清单 20-6 所示。这段新代码将收到的请求内容与我们已知的对 `/` 的请求进行比较，并添加 `if` 和 `else` 块来区别对待请求。

```
// --snip--

fn handle_connection(mut stream: TcpStream) {
    let mut buffer = [0; 512];
    stream.read(&mut buffer).unwrap();

**1** let get = b"GET / HTTP/1.1\r\n";

**2** if buffer.starts_with(get) {
        let contents = fs::read_to_string("hello.html").unwrap();

        let response = format!("HTTP/1.1 200 OK\r\n\r\n{}", contents);

        stream.write(response.as_bytes()).unwrap();
        stream.flush().unwrap();
**3** } else {
        // some other request
    }
}
```

*清单 20-6：匹配请求并以不同于其他请求的方式处理对 / 的请求*

首先，我们将对 `/` 请求对应的数据硬编码到 get 变量中 **1**。因为我们正在将原始字节读入缓冲区，所以通过在内容数据开头添加 `b""` 字节字符串语法将 get 转换为字节字符串。然后我们检查 `buffer` 是否以 get 中的字节开头 **2**。如果是，这意味着我们收到了对 `/` 的格式正确的请求，这是我们将在返回 HTML 文件内容的 `if` 块中处理的成功情况。如果 `buffer` *不*以 `get` 中的字节开头，这意味着我们收到了其他请求。我们稍后将向 `else` 块 **3** 添加代码来响应所有其他请求。




现在运行这段代码并请求 `127.0.0.1:7878`；你应该能得到 `hello.html` 中的 HTML。如果你发出任何其他请求，例如 `127.0.0.1:7878/something-else`，你会得到一个连接错误，就像你运行清单 20-1 和 20-2 中的代码时看到的那样。

现在让我们将清单 20-7 中的代码添加到 `else` 块中，以返回带有状态码 `404` 的响应，该状态码表示未找到请求的内容。我们还将返回一些 HTML，用于在浏览器中渲染一个页面，向最终用户指示响应。

```rust
// --snip--
} else {
    let status_line = "HTTP/1.1 404 NOT FOUND\r\n\r\n";
    let contents = fs::read_to_string("404.html").unwrap();
    let response = format!("{}{}", status_line, contents);
    stream.write(response.as_bytes()).unwrap();
    stream.flush().unwrap();
}
```

清单 20-7：如果请求的不是 /，则使用状态码 404 和错误页面进行响应

在这里，我们的响应包含带有状态码 404 和原因短语 NOT FOUND 的状态行。我们仍然不返回头部，响应体将是文件 404.html 中的 HTML。你需要在 hello.html 旁边创建一个 404.html 文件作为错误页面；同样，随意使用任何你想要的 HTML，或使用清单 20-8 中的示例 HTML。

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Hello</title>
</head>
<body>
<h1>Oops!</h1>
<p>Sorry, I don't know what you're asking for.</p>
</body>
</html>
```

清单 20-8：与任何 404 响应一起发送回的页面示例内容

做出这些更改后，再次运行你的服务器。请求 `127.0.0.1:7878` 应该返回 `hello.html` 的内容，任何其他请求，例如 `127.0.0.1:7878/foo`，都应该返回来自 `404.html` 的错误 HTML。

## 稍作重构

目前，`if` 和 `else` 块有大量重复：它们都在读取文件并将文件内容写入流。唯一的区别是状态行和文件名。让我们通过将这些差异提取到单独的 `if` 和 `else` 行中来使代码更简洁，这些行将把状态行和文件名的值分配给变量；然后我们可以在代码中无条件地使用这些变量来读取文件并写入响应。清单 20-9 显示了替换大型 `if` 和 `else` 块后的结果代码。

```rust
// --snip--

fn handle_connection(mut stream: TcpStream) {
    // --snip--

    let (status_line, filename) = if buffer.starts_with(get) {
        ("HTTP/1.1 200 OK\r\n\r\n", "hello.html")
    } else {
        ("HTTP/1.1 404 NOT FOUND\r\n\r\n", "404.html")
    };

    let contents = fs::read_to_string(filename).unwrap();

    let response = format!("{}{}", status_line, contents);

    stream.write(response.as_bytes()).unwrap();
    stream.flush().unwrap();
}
```

清单 20-9：重构 `if` 和 `else` 块，使其仅包含两种情况之间不同的代码

现在，`if` 和 `else` 块仅在元组中返回状态行和文件名的适当值；然后我们使用解构，通过 `let` 语句中的模式将这两个值分配给 `status_line` 和 `filename`，如第 18 章所讨论。

先前重复的代码现在位于 `if` 和 `else` 块之外，并使用 `status_line` 和 `filename` 变量。这使得更容易看到两种情况之间的区别，并且这意味着如果我们想更改文件读取和响应写入的工作方式，只有一个地方需要更新代码。清单 20-9 中的代码行为将与清单 20-7 中的相同。

太棒了！我们现在有了一个大约 40 行 Rust 代码的简单 Web 服务器，它对一个请求返回一个内容页面，并对所有其他请求返回 404 响应。

目前，我们的服务器在单个线程中运行，这意味着它一次只能处理一个请求。让我们通过模拟一些慢请求来检查这可能成为一个问题。然后我们将修复它，以便我们的服务器可以同时处理多个请求。

## 将我们的单线程服务器转变为多线程服务器

目前，服务器会依次处理每个请求，这意味着在第一个连接处理完成之前，它不会处理第二个连接。如果服务器收到越来越多的请求，这种串行执行就会变得越来越次优。如果服务器收到一个处理时间很长的请求，后续请求将不得不等待，直到长请求处理完成，即使新请求可以快速处理。我们需要修复这个问题，但首先，我们将看看问题在实际中的表现。

## 在当前服务器实现中模拟慢请求

我们将看看慢处理请求如何影响对当前服务器实现的其他请求。清单 20-10 实现了对 /sleep 请求的处理，带有一个模拟的慢响应，这会导致服务器在响应前休眠 5 秒钟。

```rust
src/main.rs
use std::thread;
use std::time::Duration;

// --snip--

fn handle_connection(mut stream: TcpStream) {
    // --snip--

    let get = b"GET / HTTP/1.1\r\n";
    let sleep = b"GET /sleep HTTP/1.1\r\n";

    let (status_line, filename) = if buffer.starts_with(get) {
        ("HTTP/1.1 200 OK\r\n\r\n", "hello.html")
    } else if buffer.starts_with(sleep) {
        thread::sleep(Duration::from_secs(5));
        ("HTTP/1.1 200 OK\r\n\r\n", "hello.html")
    } else {
        ("HTTP/1.1 404 NOT FOUND\r\n\r\n", "404.html")
    };

    // --snip--
}
```

清单 20-10：通过识别 /sleep 并休眠 5 秒钟来模拟慢请求

这段代码有点乱，但对于模拟目的来说已经足够了。我们创建了第二个请求 sleep，我们的服务器识别其数据。我们在 if 块之后添加了一个 else if 来检查对 /sleep 的请求。当收到该请求时，服务器将在响应成功 HTML 页面之前休眠 5 秒钟。你可以看到我们的服务器是多么原始：真正的库将以更不啰嗦的方式处理多个请求的识别！使用 cargo run 启动服务器。然后打开两个浏览器窗口：一个用于 http://127.0.0.1:7878，另一个用于 http://127.0.0.1:7878/sleep。如果你像之前一样多次输入 `/`，你会看到它响应很快。但是，如果你输入 `/sleep` 然后加载 `/`，你会看到 `/` 会等待 `sleep` 休眠完整的 5 秒钟后才加载。

我们有多种方法可以更改 Web 服务器的工作方式，以避免更多请求在慢请求后面堆积；我们将实现的方法是线程池。

## 使用线程池提高吞吐量

一个 *线程池* 是一组生成的线程，它们正在等待并准备处理任务。当程序接收到新任务时，它会将池中的一个线程分配给该任务，该线程将处理该任务。池中的其余线程可用于处理第一个线程处理时到来的任何其他任务。当第一个线程完成其任务处理后，它会返回到空闲线程池中，准备处理新任务。线程池允许你并发处理连接，从而提高服务器的吞吐量。

我们将限制池中线程的数量为少量，以保护我们免受拒绝服务（DoS）攻击；如果我们的程序为每个到来的请求创建一个新线程，某人向我们的服务器发出 1000 万个请求可能会造成混乱，耗尽我们服务器的所有资源，并使请求处理停滞不前。

与其生成无限数量的线程，不如在池中固定数量的线程等待。当请求到来时，它们会被发送到池中进行处理。池将维护一个传入请求的队列。池中的每个线程都会从这个队列中弹出一个请求，处理该请求，然后向队列请求另一个请求。通过这种设计，我们可以并发处理 $N$ 个请求，其中 $N$ 是线程的数量。如果每个线程都在响应一个长时间运行的请求，后续请求仍然可能在队列中堆积，但我们增加了在到达那个点之前可以处理的长时间运行请求的数量。

这种技术只是改进 Web 服务器吞吐量的许多方法之一。你可能想探索的其他选项是 `fork`/`join` 模型和单线程 `async` I/O 模型。如果你对这个主题感兴趣，可以阅读更多关于其他解决方案的内容，并尝试在 Rust 中实现它们；使用像 Rust 这样的低级语言，所有这些选项都是可能的。

在开始实现线程池之前，让我们谈谈使用池应该是什么样子。当你尝试设计代码时，先编写客户端接口可以帮助指导你的设计。以你希望调用的方式构建代码的 API；然后在该结构中实现功能，而不是先实现功能再设计公共 API。

类似于我们在第 12 章的项目中使用测试驱动开发的方式，我们在这里将使用编译器驱动开发。我们将编写调用所需函数的代码，然后查看编译器的错误，以确定下一步应该更改什么才能使代码工作。





## 如果能为每个请求生成一个线程的代码结构

首先，让我们探讨一下如果为每个连接创建一个新线程，我们的代码可能是什么样子。如前所述，这不是我们的最终计划，因为可能会生成无限数量的线程的问题，但它是一个起点。清单 20-11 显示了对 main 所做的更改，以在 for 循环中为每个流生成一个新线程来处理。

```rust
fn main() {
    let listener = TcpListener::bind("127.0.0.1:7878").unwrap();

    for stream in listener.incoming() {
        let stream = stream.unwrap();

        thread::spawn(|| {
            handle_connection(stream);
        });
    }
}
```

清单 20-11：为每个流生成一个新线程

如在第 16 章中所学，thread::spawn 会创建一个新线程，然后在新线程中运行闭包中的代码。如果你运行这段代码并在浏览器中加载 /sleep，然后在另外两个浏览器标签页中加载 /，你会确实看到对 / 的请求不需要等待 /sleep 完成。但如前所述，这最终会使系统不堪重负，因为你会在没有任何限制的情况下创建新线程。

## 为有限数量的线程创建类似的接口

我们希望线程池以类似、熟悉的方式工作，这样从线程切换到线程池就不需要对使用我们 API 的代码进行大幅更改。清单 20-12 显示了我们想要用来替代 thread::spawn 的 ThreadPool 结构体的假设接口。

```rust
fn main() {
    let listener = TcpListener::bind("127.0.0.1:7878").unwrap();
    let pool = ThreadPool::new(4);

    for stream in listener.incoming() {
        let stream = stream.unwrap();

        pool.execute(|| {
            handle_connection(stream);
        });
    }
}
```

清单 20-12：我们理想的 ThreadPool 接口

我们使用 ThreadPool::new 创建一个具有可配置线程数量的新线程池，在这里是四个 ①。然后，在 for 循环中，pool.execute 具有与 `thread::spawn` 类似的接口，因为它接受一个池应该为每个流运行的闭包。我们需要实现 `pool.execute`，使其接受闭包并将其交给池中的一个线程来运行。这段代码目前还无法编译，但我们会尝试编译，以便编译器指导我们如何修复它。

## 使用编译器驱动开发构建 ThreadPool 结构体

对 `src/main.rs` 进行清单 20-12 中的更改，然后让我们使用 `cargo check` 的编译器错误来驱动我们的开发。以下是我们得到的第一个错误：

```
$ cargo check
  Compiling hello v0.1.0 (file:///projects/hello)
error[E0433]: failed to resolve: Use of undeclared type or module `ThreadPool`
 --> src\main.rs:10:16
  |
10 |     let pool = ThreadPool::new(4);
  |                 ^^^^^^^^^^^ Use of undeclared type or module
  |                 `ThreadPool`

error: aborting due to previous error
```

太好了！这个错误告诉我们需要一个 `ThreadPool` 类型或模块，所以我们现在就来构建一个。我们的 `ThreadPool` 实现将与 Web 服务器正在执行的工作类型无关。因此，让我们将 `hello` crate 从二进制 crate 切换为库 crate 来保存我们的 `ThreadPool` 实现。切换为库 crate 后，我们还可以为任何想要使用线程池完成的工作使用单独的线程池库，而不仅仅是用于处理 Web 请求。

创建一个包含以下内容的 `src/lib.rs`，这是我们目前可以拥有的最简单的 `ThreadPool` 结构体定义：

```rust
pub struct ThreadPool;
```

然后创建一个新目录 `src/bin`，并将根植于 `src/main.rs` 的二进制 crate 移动到 `src/bin/main.rs`。这样做会使库 crate 成为 `hello` 目录中的主 crate；我们仍然可以使用 `cargo run` 运行 `src/bin/main.rs` 中的二进制文件。移动 `main.rs` 文件后，通过在 `src/bin/main.rs` 顶部添加以下代码来编辑它，以引入库 crate 并将 `ThreadPool` 带入作用域：

```rust
use hello::ThreadPool;
```

这段代码仍然无法工作，但让我们再次检查它，以获取我们需要解决的下一个错误：

```
$ cargo check
  Compiling hello v0.1.0 (file:///projects/hello)
error[E0599]: no function or associated item named `new` found for type
`hello::ThreadPool` in the current scope
 --> src/bin/main.rs:13:16
13 |     let pool = ThreadPool::new(4);
   |        ^^^^^^^^^^^^^^^ function or associated item not found in
   | `hello::ThreadPool`
```

这个错误表明，接下来我们需要为 `ThreadPool` 创建一个名为 `new` 的关联函数。我们还知道 `new` 需要有一个可以接受 `4` 作为参数的参数，并且应该返回一个 `ThreadPool` 实例。让我们实现最简单的 `new` 函数，它将具有这些特征：

```rust
pub struct ThreadPool;

impl ThreadPool {
    pub fn new(size: usize) -> ThreadPool {
        ThreadPool
    }
}
```

我们选择 `usize` 作为 size 参数的类型，因为我们知道负数个线程没有任何意义。我们还知道我们会将这个 `4` 用作线程集合中的元素数量，这就是 `usize` 类型的用途，如第 36 页“整数类型”中所讨论的。

让我们再次检查代码：

```
$ cargo check
   Compiling hello v0.1.0 (file:///projects/hello)
warning: unused variable: `size`
 --> src/lib.rs:4:16
4 |     pub fn new(size: usize) -> ThreadPool {
  |                ^^^^
= note: `#[warn(unused_variables)]` on by default
= note: to avoid this warning, consider using `_size` instead

error[E0599]: no method named `execute` found for type `hello::ThreadPool` in
 the current scope
 --> src/bin/main.rs:18:14
18 |         pool.execute(|| {
   |                ^^^^^^^
```

现在我们得到了一个警告和一个错误。暂时忽略警告，错误发生是因为 `ThreadPool` 上没有 `execute` 方法。回顾第 470 页“为有限数量的线程创建类似的接口”中，我们决定线程池应该具有与 `thread::spawn` 类似的接口。此外，我们将实现 `execute` 函数，使其接受给定的闭包并将其交给池中的空闲线程来运行。

我们将在 `ThreadPool` 上定义 `execute` 方法，以闭包作为参数。回顾第 270 页“使用泛型参数和 FnTraits 存储闭包”中，我们可以使用三种不同的 trait 将闭包作为参数：Fn、FnMut 和 FnOnce。我们需要决定在这里使用哪种闭包。我们知道我们最终会做类似于标准库 thread::spawn 实现的事情，所以我们可以查看 thread::spawn 签名对其参数的约束。文档向我们显示了以下内容：

```
pub fn spawn<T, F>(f: F) -> JoinHandle<T>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static
```

这里我们关心的 F 类型参数；T 类型参数与返回值相关，我们不关心。我们可以看到 spawn 将 FnOnce 用作 F 的 trait 约束。这很可能也是我们想要的，因为我们最终会将 execute 中获得的参数传递给 spawn。我们可以更加确信 FnOnce 是我们想要使用的 trait，因为运行请求的线程只会执行该请求的闭包一次，这与 FnOnce 中的 Once 相匹配。

F 类型参数还具有 Send trait 约束和 'static 生命周期约束，这在我们的情况中很有用：我们需要 Send 来将闭包从一个线程传输到另一个线程，需要 'static 因为我们不知道线程执行需要多长时间。让我们在 ThreadPool 上创建一个 execute 方法，它将接受带有这些约束的类型 F 的泛型参数：

src/lib.rs

```rust
impl ThreadPool {
    // --snip--
    pub fn execute<F>(&self, f: F)
    where
        F: FnOnce() + Send + 'static
    {
    }
}
```

我们仍然在 FnOnce 后使用 () ❶，因为这个 FnOnce 表示一个不接受参数且不返回值的闭包。就像函数定义一样，返回类型可以从签名中省略，但即使没有参数，我们仍然需要括号。

同样，这是 execute 方法的最简单实现：它什么也不做，但我们只是试图让代码编译。让我们再次检查它：

```
$ cargo check
   Compiling hello v0.1.0 (file:///projects/hello)
warning: unused variable: `size`
 --> src/lib.rs:4:16
4 |     pub fn new(size: usize) -> ThreadPool {
```



= note: #[warn(unused_variables)] 默认开启
= note: 要避免此警告，请考虑使用 `_size` 代替

warning: 未使用的变量：`f`
--> src/lib.rs:8:30
  |
8 | pub fn execute<F>(&self, f: F)
  |                    ^
  |
= note: 要避免此警告，请考虑使用 `_f` 代替

我们现在只收到警告了，这意味着它可以编译！但是请注意，如果你尝试 `cargo run` 并在浏览器中发出请求，你会在浏览器中看到本章开头看到的那些错误。我们的库实际上还没有调用传递给 `execute` 的闭包！

> **注意**
>
> *你可能听过关于具有严格编译器的语言（如 Haskell 和 Rust）的一句谚语：“如果代码可以编译，它就能运行。”但这句谚语并不普遍适用。我们的项目可以编译，但它什么也不做！如果我们正在构建一个真正的、完整的项目，现在是开始编写单元测试以检查代码是否可以编译并具有我们想要的行为的好时机。*

## 在 `new` 中验证线程数量

我们将继续收到警告，因为我们没有对 `new` 和 `execute` 的参数做任何处理。让我们按照想要的行为实现这些函数的函数体。首先，让我们考虑 `new`。之前，我们为 size 参数选择了 `u32` 类型，因为线程数为负的线程池没有意义。然而，线程数为零的线程池也没有意义，但零是一个完全有效的 `u32`。我们将添加代码，在返回 `ThreadPool` 实例之前检查 `size` 是否大于零，如果收到零，则使用 `assert!` 宏使程序 panic，如清单 20-13 所示。

```rust:filename[src/lib.rs]
impl ThreadPool {
    /// Create a new `ThreadPool`.
    ///
    /// The size is the number of threads in the pool.
    ///
    /// # Panics
    ///
    /// The `new` function will panic if the size is zero.
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        ThreadPool
    }
    // --snip--
}
```

清单 20-13: 如果 `size` 为零，则实现 `ThreadPool::new` 以 panic

我们使用文档注释为 `ThreadPool` 添加了一些文档。请注意，我们遵循了良好的文档实践，添加了一个指出函数可能 panic 的情况的章节 ❶，如第 14 章所讨论。尝试运行 `cargo doc --open` 并单击 `ThreadPool` 结构体，查看为 `new` 生成的文档是否美观！

与在这里添加 `assert!` 宏不同 ❷，我们可以让 `new` 返回一个 `Result`，就像我们在清单 12-9 第 245 页的 *I/O* 项目中对 `Config::new` 所做的那样。但是，我们在此情况下决定，尝试创建没有任何线程的线程池应该是一个不可恢复的错误。如果你觉得有挑战精神，尝试编写一个带有以下签名的 `new` 版本以比较两个版本：

```rust
pub fn new(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

### 创建存储线程的空间

现在我们知道如何确保拥有存储在池中的有效线程数量，可以在返回 `ThreadPool` 结构体之前创建这些线程并将其存储其中。但是，我们如何“存储”一个线程呢？让我们再看一眼 `thread::spawn` 的签名：

```rust
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static
```

`spawn` 函数返回一个 `JoinHandle<T>`，其中 `T` 是闭包返回的类型。让我们也尝试使用 `JoinHandle` 并看看会发生什么。在我们的情况中，我们传递给线程池的闭包将处理连接且不返回任何内容，因此 `T` 将是单元类型 `()`。

清单 20-14 中的代码可以编译，但尚未创建任何线程。我们更改了 `ThreadPool` 的定义，使其持有 `thread::JoinHandle<()>` 实例的向量，将向量的容量初始化为 `size`，设置了一个将运行一些代码以创建线程的 `for` 循环，并返回了一个包含它们的 `ThreadPool` 实例。

```rust
src/lib.rs
❶ use std::thread;

pub struct ThreadPool {
    ❷ threads: Vec<thread::JoinHandle<()>>,
}

impl ThreadPool {
    // --snip--
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        ❸ let mut threads = Vec::with_capacity(size);

        for _ in 0..size {
            // create some threads and store them in the vector
        }

        ThreadPool {
            threads
        }
    }
    // --snip--
}
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_507_0.png)

我们已将 `std::thread` 引入库 crate 的作用域 ❶，因为我们正在将 `thread::JoinHandle` 用作 `ThreadPool` 中向量项的类型 ❷。

一旦收到有效的 size，我们的 `ThreadPool` 就会创建一个可以容纳 `size` 个项的新向量 ❸。我们在这本书中尚未使用过 `with_capacity` 函数，它执行与 `Vec::new` 相同的任务，但有一个重要区别：它在向量中预先分配空间。因为我们知道需要在向量中存储 `size` 个元素，所以提前进行此分配比使用 `Vec::new` 略高效，后者会在插入元素时自行调整大小。

当你再次运行 `cargo check` 时，你会收到更多警告，但它应该会成功。

## **负责将代码从 `ThreadPool` 发送到线程的 `Worker` 结构体**

我们在清单 20-14 的 `for` 循环中留下了一个关于创建线程的注释。在这里，我们将看看如何实际创建线程。标准库提供了 `thread::spawn` 作为创建线程的一种方式，并且 `thread::spawn` 期望获取线程创建后应立即运行的代码。然而，在我们的情况中，我们想要创建线程并让它们 *等待* 我们稍后发送的代码。标准库的线程实现不包含任何做到这一点的方法；我们必须手动实现它。

我们将通过在 `ThreadPool` 和线程之间引入一个新的数据结构来改变这种行为，该数据结构将管理这种新行为。我们将此数据结构称为 `Worker`，这是池实现中的常见术语。想象一下餐厅厨房里工作的人：工人们等待顾客的订单到来，然后负责接收这些订单并完成它们。

我们将不再在 `ThreadPool` 中存储 `JoinHandle<()>` 实例的向量，而是存储 `Worker` 结构体的实例。每个 `Worker` 将存储一个 `JoinHandle<()>` 实例。然后我们将在 `Worker` 上实现一个方法，该方法将获取要运行的代码闭包并将其发送给已经在运行的线程以执行。我们还将给每个 worker 一个 `id`，以便在记录日志或调试时能够区分池中的不同 worker。

让我们对创建 `ThreadPool` 时发生的情况做出以下更改。我们将在以这种方式设置好 `Worker` 后，实现将闭包发送到线程的代码：

- 1. 定义一个持有 `id` 和 `JoinHandle<()>` 的 `Worker` 结构体。
- 2. 更改 `ThreadPool` 以持有 `Worker` 实例的向量。

- 3. 定义一个 `Worker::new` 函数，它接收一个 id 编号并返回一个持有该 id 和使用空闭包生成的线程的 `Worker` 实例。

- 4. 在 `ThreadPool::new` 中，使用 `for` 循环计数器生成一个 id，使用该 id 创建一个新的 `Worker`，并将 worker 存储在向量中。

- 如果你想接受挑战，请在查看清单 20-15 中的代码之前尝试自行实现这些更改。

- 准备好了吗？这里是清单 20-15，展示了一种进行上述修改的方法。

src/lib.rs
```rust
use std::thread;

pub struct ThreadPool {
    workers: Vec<Worker>,
}

impl ThreadPool {
    // --snip--
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        let mut workers = Vec::with_capacity(size);

        for id in 0..size {
            workers.push(Worker::new(id));
        }

        ThreadPool {
            workers
        }
    }
    // --snip--
}

struct Worker {
    id: usize,
    thread: thread::JoinHandle<()>,
}

impl Worker {
    fn new(id: usize) -> Worker {
        let thread = thread::spawn(move || {
            Worker {
                id,
                thread,
            }
        });
    }
}
```

> 清单 20-15: 修改 ThreadPool 以持有 Worker 实例，而不是直接持有线程




我们将 `ThreadPool` 中的字段名称从 `threads` 改为 `workers`，因为它现在保存的是 `Worker` 实例，而不是 `JoinHandle<()>` 实例。我们使用 for 循环中的计数器作为 `Worker::new` 的参数，并将每个新的 `worker` 存储在名为 `workers` 的向量中。

外部代码（如我们在 `src/bin/main.rs` 中的服务器）不需要知道在 `ThreadPool` 中使用 `worker` 结构体的实现细节，因此我们将 `Worker` 结构体及其 new 函数设为私有。`Worker::new` 函数使用我们给它的 `id`，并存储一个通过使用空闭包生成新线程而创建的 `JoinHandle<()>` 实例。

这段代码将编译通过，并存储我们作为 `ThreadPool::new` 参数指定的 `Worker` 实例数量。但我们在 `execute` 中得到的闭包*仍然*没有被处理。让我们看看接下来如何做到这一点。

## 通过通道向线程发送请求

现在我们要解决传给 `thread::spawn` 的闭包完全不执行任何操作的问题。目前，我们在 `execute` 方法中获取要执行的闭包。但我们需要在创建 `ThreadPool` 时为每个 `Worker` 提供一个给 `thread::spawn` 运行的闭包。

我们希望刚刚创建的 `Worker` 结构体从 `ThreadPool` 中保存的队列获取要运行的代码，并将该代码发送到其线程中运行。

在第 16 章中，你学习了 `channels`——一种在两个线程之间通信的简单方式——这非常适合这个用例。我们将使用通道作为作业队列，`execute` 会将作业从 `ThreadPool` 发送到 `Worker` 实例，然后由 `Worker` 将作业发送到其线程。计划如下：

- 1. `ThreadPool` 将创建一个通道并保留通道的发送端。
- 2. 每个 `worker` 将保留通道的接收端。
- 3. 我们将创建一个新的 `Job` 结构体，用于保存我们想要通过通道发送的闭包。
- 4. `execute` 方法将要执行的作业通过通道的发送端发送出去。
- 5. 在其线程中，`worker` 将遍历其接收端的通道，并执行接收到的任何作业的闭包。

让我们先在 `ThreadPool::new` 中创建一个通道，并在 `ThreadPool` 实例中保留发送端，如清单 20-16 所示。目前 `Job` 结构体不保存任何内容，但将是我们通过通道发送的项目类型。

```rust
// --snip--
use std::sync::mpsc;

pub struct ThreadPool {
    workers: Vec<Worker>,
    sender: mpsc::Sender<Job>,
}
```

清单 20-16：修改 `ThreadPool` 以存储发送 `Job` 实例的通道的发送端

在 `ThreadPool::new` 中，我们创建新通道并让线程池保留发送端。这将成功编译，但仍有警告。
让我们尝试在线程池创建通道时将通道的接收端传递给每个 worker。我们知道我们想在 worker 生成的线程中使用接收端，因此我们将在闭包中引用 `receiver` 参数。清单 20-17 中的代码目前还不能完全编译通过。

```rust
// --snip--
impl ThreadPool {
    // --snip--
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        let (sender, receiver) = mpsc::channel();

        let mut workers = Vec::with_capacity(size);

        for id in 0..size {
            workers.push(Worker::new(id, receiver));
        }

        ThreadPool {
            workers,
            sender,
        }
    }
    // --snip--
}
```

```rust
// --snip--
impl Worker {
    fn new(id: usize, receiver: mpsc::Receiver<Job>) -> Worker {
        let thread = thread::spawn(|| {
            // receiver;
        });
        Worker {
            id,
            thread,
        }
    }
}
```

清单 20-17：*将通道的接收端传递给 workers*

我们做了一些小而直接的更改：我们将通道的接收端传递给 `Worker::new`，然后在闭包中使用它。当我们尝试检查这段代码时，会得到这个错误：

```
$ cargo check
   Compiling hello v0.1.0 (file:///projects/hello)
error[E0382]: use of moved value: `receiver`
  --> src/lib.rs:27:42
27 |                 workers.push(Worker::new(id, receiver));
   |                                            ^^^^^^ value moved here in
   |                                            previous iteration of loop
   = note: move occurs because `receiver` has type `std::sync::mpsc::Receiver<Job>`, which does not implement the `Copy` trait
```

这段代码试图将 `receiver` 传递给多个 `Worker` 实例。这行不通，正如你从第 16 章中回忆的那样：Rust 提供的通道实现是多个 *生产者*，单个 *消费者*。这意味着我们不能只是克隆通道的消费端来修复这段代码。即使可以，那也不是我们想要使用的技术；相反，我们希望通过在所有 worker 之间共享单个接收端来在线程间分发作业。此外，从通道接收端获取作业涉及对 `receiver` 进行可变操作，因此线程需要一种安全的方式来共享和修改 `receiver`；否则，我们可能会遇到竞态条件（如第 16 章所述）。

回顾第 16 章中讨论的线程安全智能指针：为了在多个线程之间共享所有权并允许线程修改值，我们需要使用 `Arc<Mutex<T>>`。`Arc` 类型将允许多个 worker 拥有接收端，而 `Mutex` 将确保同一时间只有一个 worker 从接收端获取作业。清单 20-18 显示了我们需要做的更改。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_511_0.png)

```rust
// --snip--

impl ThreadPool {
    // --snip--
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        let (sender, receiver) = mpsc::channel();

        let receiver = Arc::new(Mutex::new(receiver));

        let mut workers = Vec::with_capacity(size);

        for id in 0..size {
            workers.push(Worker::new(id, Arc::clone(&receiver)));
        }

        ThreadPool {
            workers,
            sender,
        }
    } // --snip--

} // --snip--

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        // --snip--
    }
}
```

清单 20-18：使用 Arc 和 Mutex 在 workers 之间共享通道的接收端

在 `ThreadPool::new` 中，我们将通道的接收端放入 Arc 和 Mutex 中。对于每个新 worker，我们克隆 Arc 以增加引用计数，以便 workers 可以共享接收端的所有权。有了这些更改，代码可以编译了！我们快成功了！

## 实现 execute 方法

让我们终于在 ThreadPool 上实现 execute 方法。我们还将把 Job 从结构体更改为类型别名，用于保存 execute 接收的闭包类型的 trait 对象。如第 438 页“使用类型别名创建类型同义词”中所述，类型别名允许我们将长类型缩短。查看清单 20-19。

```rust
// --snip--

type Job = Box<FnOnce() + Send + 'static>;

impl ThreadPool {
    // --snip--
```

```rust
pub fn execute<F>(&self, f: F)
where
    F: FnOnce() + Send + 'static
{
    let job = Box::new(f);

    self.sender.send(job).unwrap();
}
```

清单 20-19：为保存每个闭包的 box 创建 Job 类型别名，然后将作业发送到通道中

在使用 execute 中获取的闭包创建新 Job 实例后，我们将该作业通过通道的发送端发送出去。我们在 send 上调用 unwrap 是为了处理发送失败的情况。例如，如果我们停止所有线程执行，这可能会发生，这意味着接收端已停止接收新消息。目前，我们无法停止线程执行：只要线程池存在，线程就会继续执行。我们使用 unwrap 的原因是我们知道失败情况不会发生，但编译器不知道。

但我们还没完全完成！在 worker 中，传递给 `thread::spawn` 的闭包仍然引用通道的接收端。相反，我们需要闭包无限循环，向通道的接收端请求作业，并在获取作业时运行它。让我们对 `Worker::new` 做清单 20-20 中所示的更改。

```rust
impl Worker {
    fn new(
        id: usize,
        receiver: Arc<Mutex<mpsc::Receiver<Job>>>,
    ) -> Worker {
        let thread = thread::spawn(move || {
            loop {
                let job = receiver.lock().unwrap().recv().unwrap();
                println!("Worker {} got a job; executing.", id);
                (*job)();
            }
        });
        Worker {
            id,
            thread,
        }
    }
}
```

清单 20-20：在 worker 的线程中接收并执行作业




这里，我们首先在接收器上调用 lock 来获取互斥锁 ➊，然后调用 unwrap 在出现任何错误时 panic ➋。如果互斥锁处于中毒状态，获取锁可能会失败，这种情况可能发生在其他线程在持有锁时 panic 而不是释放锁。在这种情况下，调用 unwrap 让当前线程 panic 是正确的做法。请随意将此 unwrap 改为 expect，并附上对你有意义的错误消息。

如果我们获取了互斥锁的锁，我们调用 recv 从通道接收一个 Job ➌。最后一个 unwrap 也会跳过这里的任何错误 ➍，这可能发生在持有通道发送端的线程已关闭时，类似于当接收端关闭时 send 方法返回 Err。

recv 调用会阻塞，因此如果还没有 job，当前线程会等待直到有 job 可用。Mutex<T> 确保同一时间只有一个 Worker 线程在尝试请求 job。

理论上，这段代码应该可以编译。不幸的是，Rust 编译器还不完美，我们得到了这个错误：

```
error[E0561]: cannot move a value of type std::ops::FnOnce() +
std::marker::Send: the size of std::ops::FnOnce() + std::marker::Send cannot
be statically determined
--> src/lib.rs:63:17
|
63 | (*job)();
  | ^^^^^^^^
```

这个错误相当晦涩，因为问题本身也相当晦涩。要调用存储在 Box<dyn Fn> 中的 FnOnce 闭包（这就是我们的 Job 类型别名所是的），闭包需要将自身从 Box<dyn Fn> 中移出，因为在调用闭包时它会获取 self 的所有权。通常，Rust 不允许我们从 Box<dyn Fn> 中移出一个值，因为 Rust 不知道 Box<dyn Fn> 内部值的大小：回顾第 15 章，我们之所以使用 Box<dyn Fn>，正是因为我们有一个大小未知的东西，想要将其存储在 Box<dyn Fn> 中以获得一个大小已知的值。

如你在第 385 页的清单 17-15 中所见，我们可以编写使用 self: Box<Self> 语法的方法，这允许方法获取存储在 Box<Self> 中的 Self 值的所有权。这正是我们在这里想要做的，但不幸的是 Rust 不允许我们这样做：Rust 中实现闭包调用时行为的部分并不是使用 self: Box<Self> 实现的。因此，Rust 还不明白在这种情况下可以使用 self: Box<Self> 来获取闭包的所有权并将闭包从 Box<dyn Fn> 中移出。

Rust 仍在不断完善中，编译器还有可以改进的地方，但将来，清单 20-20 中的代码应该可以正常工作。和你一样的人正在努力修复这个问题和其他问题！读完这本书后，我们非常欢迎你加入进来。

但目前，让我们使用一个巧妙的技巧来绕过这个问题。我们可以明确告诉 Rust，在这种情况下，我们可以使用 self: Box<Self> 获取 Box<dyn Fn> 内部值的所有权；然后，一旦我们拥有闭包的所有权，就可以调用它。这涉及定义一个名为 FnBox 的新 trait，其中带有将在其签名中使用 self: Box<Self> 的 call_box 方法，为任何实现 `FnOnce()` 的类型定义 FnBox，将我们的类型别名更改为使用新 trait，并将 `Worker` 更改为使用 `call_box` 方法。这些更改在清单 20-21 中显示。

```rust:src/lib.rs
trait FnBox {
    fn call_box(self: Box<Self>);
}

impl<F: FnOnce()> FnBox for F {
    fn call_box(self: Box<F>) {
        (*self)()
    }
}

type Job = Box<FnBox + Send + 'static>;

// --snip--
impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        let thread = thread::spawn(move || {
            loop {
                let job = receiver.lock().unwrap().recv().unwrap();

                println!("Worker {} got a job; executing.", id);

                job.call_box();
            }
        });

        Worker {
            id,
            thread,
        }
    }
}
```

## 清单 20-21：添加新 trait `FnBox` 以绕过 `Box<FnOnce()>` 的当前限制

首先，我们创建一个名为 `FnBox` 的新 trait **1**。这个 trait 只有一个方法 `call_box` **2**，它与其他 `Fn*` trait 上的调用方法类似，只是它接受 self: `Box<Self>` 以获取 self 的所有权并将值从 `Box<T>` 中移出。

接下来，我们为任何实现 `FnOnce()` trait 的类型 `F` 实现 `FnBox` trait **3**。这实际上意味着任何 `FnOnce()` 闭包都可以使用我们的 `call_box` 方法。`call_box` 的实现使用 `(*self)()` 将闭包从 `Box<T>` 中移出并调用闭包 **4**。

现在，我们需要将 `Job` 类型别名改为任何实现我们新 trait `FnBox` 的东西的 `Box` **5**。这将允许我们在 `Worker` 中获取 `Job` 值时使用 `call_box`，而不是直接调用闭包 **6**。为任何 FnOnce() 闭包实现 FnBox trait 意味着我们不需要更改发送到通道中的实际值的任何内容。现在 Rust 能够识别我们想要做的事情是可以的。

这个技巧非常狡猾且复杂。如果它不完全合理，请不要担心；总有一天，它将完全不再需要。

实现这个技巧后，我们的线程池现在处于工作状态！运行 `cargo run` 并发出一些请求：

```
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
warning: field is never used: `workers`
 --> src/lib.rs:7:5
7     | workers: Vec<Worker>,
  |         ^^^^^^^^^^^^^
  |
  = note: #[warn(dead_code)] on by default
warning: field is never used: `id`
 --> src/lib.rs:61:5
61    |     id: usize,
  |         ^^^^^^^^^^^^^
  |
  = note: #[warn(dead_code)] on by default
warning: field is never used: `thread`
 --> src/lib.rs:62:5
62    |     thread: thread::JoinHandle<()>,
  |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  |
  = note: #[warn(dead_code)] on by default

Finished dev [unoptimized + debuginfo] target(s) in 0.99 secs
Running `target/debug/hello`
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
```

成功！我们现在有一个异步执行连接的线程池。创建的线程永远不会超过四个，因此如果服务器收到大量请求，我们的系统不会过载。如果我们对 /sleep 发出请求，服务器将能够通过让另一个线程运行它们来处理其他请求。

如果你在多个浏览器窗口中同时打开 /sleep，它们可能会以 5 秒间隔逐个加载。某些网络浏览器出于缓存原因会按顺序执行同一请求的多个实例。此限制不是由我们的 Web 服务器引起的。

在学习了第 18 章中的 while let 循环后，你可能会想为什么我们没有按照清单 20-22 所示编写工作线程代码。

```rust
// --snip--
impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        let thread = thread::spawn(move || {
            while let Ok(job) = receiver.lock().unwrap().recv() {
                println!("Worker {} got a job; executing.", id);
                job.call_box();
            }
        });

        Worker {
            id,
            thread,
        }
    }
}
```

## 清单 20-22：使用 while let 的 Worker::new 的替代实现

这段代码可以编译和运行，但不能产生所需的线程行为：慢请求仍会导致其他请求等待处理。原因有些微妙：Mutex 结构体没有公共 unlock 方法，因为锁的所有权基于 lock 方法返回的 LockResult<MutexGuard<T>> 中的 MutexGuard<T> 的生命周期。在编译时，借用检查器可以强制执行一条规则：除非我们持有锁，否则不能访问由 Mutex 保护的资源。但是，如果我们不仔细考虑 MutexGuard<T> 的生命周期，此实现也可能导致锁被持有的时间比预期更长。因为 while 表达式中的值在整个块期间保持作用域，所以锁在 job.call_box() 调用期间一直被持有，这意味着其他 worker 无法接收 job。

通过使用 loop 而不是 while let，并在块内部而不是外部获取锁和 job，lock 方法返回的 MutexGuard 在 let 语句结束时立即被丢弃。这确保了在 recv 调用期间持有锁，但在 job.call_box() 调用之前释放锁，从而允许多个请求并发处理。





## 优雅关闭与清理

清单 20-21 中的代码通过使用线程池来异步响应请求，正如我们所期望的那样。我们会收到一些关于 `workers`、`id` 和 `thread` 字段的警告，提醒我们并没有以直接的方式使用这些字段，也提醒我们并没有清理任何东西。当我们使用不那么优雅的 `CTRL-C` 方法来停止主线程时，所有其他线程也会立即停止，即使它们正在处理请求。

现在我们将实现 `Drop` trait，对池中的每个线程调用 `join`，以便它们在关闭前完成正在处理的请求。然后我们将实现一种方式来告诉线程停止接受新请求并关闭。为了看到这段代码的实际效果，我们将修改服务器，使其只接受两个请求后就优雅地关闭其线程池。

## 在 `ThreadPool` 上实现 `Drop` Trait

让我们从在线程池上实现 `Drop` 开始。当池被丢弃时，我们的线程都应该 join，以确保它们完成工作。清单 20-23 展示了 `Drop` 实现的第一次尝试；这段代码暂时还不能正常工作。

```rust
impl Drop for ThreadPool {
    fn drop(&mut self) {
        for worker in &mut self.workers {
            println!("Shutting down worker {}", worker.id);

            worker.thread.join().unwrap();
        }
    }
}
```

清单 20-23：当线程池超出作用域时 join 每个线程

首先，我们遍历线程池中的每个 `workers` **1**。我们使用 `&mut` 是因为 `self` 是一个可变引用，并且我们还需要能够修改 `worker`。对于每个 `worker`，我们打印一条消息，说明该特定 worker 正在关闭 **2**，然后对该 worker 的线程调用 `join` **3**。如果 `join` 调用失败，我们使用 `unwrap` 来让 Rust panic 并进入非优雅关闭。

编译这段代码时我们会得到以下错误：

```
error[E0507]: cannot move out of borrowed content
 --> src/lib.rs:65:13

 65 |        worker.thread.join().unwrap();
    |        ^^^^^^^ cannot move out of borrowed content
```

错误告诉我们无法调用 `join`，因为我们只对每个 `worker` 拥有可变借用，而 `join` 会获取其参数的所有权。要解决这个问题，我们需要将 `thread` 从拥有它的 `worker` 实例中移出，以便 join 可以消耗该线程。我们在清单 17-15（第 385 页）中做过类似的操作：如果 Worker 持有 `Option<thread::JoinHandle<()>>` 而不是直接持有线程，我们可以对 Option 调用 `take` 方法，将值从 Some 变体中移出，并留下一个 None 变体。换句话说，正在运行的 worker 在 thread 中会持有 Some 变体，当我们想要清理 Worker 时，我们会将 Some 替换为 None，这样 Worker 就没有线程可运行了。

因此，我们知道我们希望像这样更新 Worker 的定义：

```rust
struct Worker {
    id: usize,
    thread: Option<thread::JoinHandle<()>>,
}
```

现在让我们依靠编译器来找出其他需要更改的地方。检查这段代码，我们会得到两个错误：

```
error[E0599]: no method named `join` found for type `std::option::Option<std::thread::JoinHandle<()>>` in the current scope
---> src/lib.rs:65:27
|
65 |         worker.thread.join().unwrap();
|         ^^^^^^ method not found in `Option<thread::JoinHandle<()>>`

error[E0308]: mismatched types
---> src/lib.rs:89:13
|
89 |         thread,
|         ^^^^^^ expected enum `std::option::Option`, found struct `std::thread::JoinHandle`
|
= note: expected type `std::option::Option<std::thread::JoinHandle<()>>`
           found type `std::thread::JoinHandle<()>`
```

让我们先解决第二个错误，它指向 Worker::new 末尾的代码；我们需要在创建新 Worker 时将线程包装在 Some 中。进行以下更改以修复此错误：

```rust
impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        // --snip--

        Worker {
            id,
            thread: Some(thread),
        }
    }
}
```

第一个错误出现在我们的 Drop 实现中。如前所述，我们打算对 Option 值调用 take 方法，将 thread 从 worker 中移出。以下更改将实现这一点：

```rust
impl Drop for ThreadPool {
    fn drop(&mut self) {
        for worker in &mut self.workers {
            println!("Shutting down worker {}", worker.id);

            if let Some(thread) = worker.thread.take() {
                thread.join().unwrap();
            }
        }
    }
}
```

如第 17 章所讨论的，Option 上的 take 方法会取出 Some 变体并留下 None。我们使用 if let 来解构 Some 并获取线程；然后对线程调用 join。如果 worker 的线程已经是 None，我们知道该 worker 的线程已经被清理过了，因此在这种情况下不会发生任何事情。

## 向线程发送停止监听任务的信号

经过我们所做的所有更改，代码可以编译且没有任何警告。但坏消息是，这段代码还没有按我们想要的方式运行。关键在于 worker 实例的线程运行的闭包中的逻辑：目前，我们调用 join，但这不会关闭线程，因为它们会无限循环地查找任务。如果我们使用当前的 drop 实现来丢弃 ThreadPool，主线程会永远阻塞，等待第一个线程完成。

要修复这个问题，我们将修改线程，使它们监听要运行的 Job 或告诉它们停止监听并退出无限循环的信号。我们的通道将不再发送 Job 实例，而是发送以下两个枚举变体之一。

```rust
enum Message {
    NewJob(Job),
    Terminate,
}
```

这个 Message 枚举要么是持有线程应运行的 Job 的 NewJob 变体，要么是会导致线程退出循环并停止的 Terminate 变体。

我们需要调整通道，使其使用 Message 类型的值而不是 Job 类型的值，如清单 20-24 所示。

```rust
pub struct ThreadPool {
    workers: Vec<Worker>,
    sender: mpsc::Sender<Message>,
}

// --snip--
impl ThreadPool {
    // --snip--
    pub fn execute<F>(&self, f: F)
    where
        F: FnOnce() + Send + 'static
    {
        let job = Box::new(f);
        self.sender.send(Message::NewJob(job)).unwrap();
    }
    // --snip--
}

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Message>>>) -> Worker {
        let thread = thread::spawn(move || {
            let message = receiver.lock().unwrap().recv().unwrap();

            match message {
                Message::NewJob(job) => {
                    println!("Worker {} got a job; executing.", id);
                    job.call_box();
                }
                Message::Terminate => {
                    println!("Worker {} was told to terminate.", id);

                    break;
                }
            }
        });

        Worker {
            id,
            thread: Some(thread),
        }
    }
}
```

清单 20-24：发送和接收 `Message` 值，如果 `Worker` 接收到 `Message::Terminate` 则退出循环

为了引入 `Message` 枚举，我们需要在两个地方将 `Job` 改为 `Message`：`ThreadPool` 的定义 **1** 和 `Worker::new` 的签名 **3**。`ThreadPool` 的 `execute` 方法需要将任务封装在 `Message::NewJob` 变体中发送 **2**。然后，在 `Worker::new` 中从通道接收 `Message` 时 8，如果接收到 NewJob 变体 5，将处理任务 9；如果接收到 Terminate 变体 7，线程将跳出循环 9。

经过这些更改后，代码将能够编译，并且与清单 20-21 之后的方式继续以相同的方式运行。但我们会收到一个警告，因为我们没有创建任何 Terminate 类型的消息。让我们通过将 Drop 实现更改为清单 20-25 的样子来修复此警告。

```rust
impl Drop for ThreadPool {
    fn drop(&mut self) {
        println!("Sending terminate message to all workers.");
        for i in &mut self.workers {
            self.sender.send(Message::Terminate).unwrap();
        }
        println!("Shutting down all workers.");
        for worker in &mut self.workers {
            println!("Shutting down worker {}", worker.id);
            if let Some(thread) = worker.thread.take() {
                thread.join().unwrap();
            }
        }
    }
}
```

清单 20-25：在对每个 worker 线程调用 join 之前向 worker 发送 Message::Terminate

我们现在遍历 workers 两次：一次是为每个 worker 发送一条 Terminate 消息 1，另一次是对每个 worker 的线程调用 join 8。如果我们尝试在同一个循环中发送消息并立即调用 join，我们无法保证当前迭代中的 worker 会是从通道接收到消息的那个。

为了更好地理解为什么需要两个独立的循环，想象一个有两个 worker 的场景。如果我们使用单个循环遍历每个 worker，在第一次迭代时，一条终止消息会被发送到通道，并对第一个 worker 的线程调用 join。如果第一个 worker 此时正忙于处理请求，第二个 worker 会从通道中取出终止消息并关闭。我们将一直等待第一个 worker 关闭，但它永远不会关闭，因为第二个线程取走了终止消息。死锁！

为了防止这种情况，我们首先在一个循环中将所有 Terminate 消息放入通道；然后在另一个循环中对所有线程调用 join。每个 worker 在收到终止消息后将停止从通道接收请求。因此，我们可以确定，如果我们发送的终止消息数量与 worker 数量相同，每个 worker 都会在对其线程调用 join 之前收到一条终止消息。





要查看此代码的实际效果，让我们修改 **main** 使其仅接受两个请求，然后优雅地关闭服务器，如清单 20-26 所示。

```rust
fn main() {
    let listener = TcpListener::bind("127.0.0.1:7878").unwrap();
    let pool = ThreadPool::new(4);

    for stream in listener.incoming().take(2) {
        let stream = stream.unwrap();

        pool.execute(|| {
            handle_connection(stream);
        });
    }

    println!("Shutting down.");
}
```

*清单 20-26: 通过退出循环在处理两个请求后关闭服务器*

你不会希望真实世界的 Web 服务器在仅处理两个请求后就关闭。这段代码只是演示优雅关闭和清理工作正常。

`take` 方法定义在 `Iterator` trait 中，最多将迭代限制为前两个项目。`ThreadPool` 将在 `main` 结束时超出作用域，drop 实现将运行。

使用 `cargo run` 启动服务器，并发出三个请求。第三个请求应报错，在终端中你应该看到类似以下的输出：

```
$ cargo run
    Compiling hello v0.1.0 (file:///bugprojects/hello)
    Finished dev [unoptimized + debuginfo] target(s) in 1.0 secs
     Running `target/debug/hello`
Worker 0 got a job; executing.
Worker 3 got a job; executing.
Shutting down.
Sending terminate message to all workers.
Shutting down all workers.
Shutting down worker 0
Worker 1 was told to terminate.
Worker 2 was told to terminate.
Worker 0 was told to terminate.
Worker 3 was told to terminate.
Shutting down worker 1
Shutting down worker 2
Shutting down worker 3
```

你可能会看到不同的 worker 和消息打印顺序。我们可以从消息中看出这段代码的工作方式：worker 0 和 3 获得了前两个请求，然后在第三个请求时，服务器停止接受连接。当 `ThreadPool` 在 `main` 结束时超出作用域，其 Drop 实现生效，池会告诉所有 worker 终止。当 worker 看到终止消息时，各自打印一条消息，然后线程池调用 join 关闭每个 worker 线程。

注意此次执行的一个有趣方面：ThreadPool 将终止消息发送到通道中，在任何 worker 接收到消息之前，我们尝试 join worker 0。Worker 0 尚未收到终止消息，因此主线程阻塞等待 worker 0 完成。在此期间，每个 worker 都收到了终止消息。当 worker 0 完成后，主线程等待其余 worker 完成。到那时，它们都已收到终止消息并能够关闭。

恭喜！我们现在已完成项目；我们有一个使用线程池异步响应的基本 Web 服务器。我们能够对服务器执行优雅关闭，这会清理池中的所有线程。参见 https://www.nostarch.com/Rust2018/ 以下载本章完整代码供参考。

我们还可以做更多！如果你想继续增强此项目，以下是一些想法：

- 为 ThreadPool 及其公共方法添加更多文档。
- 为库的功能添加测试。
- 将 unwrap 调用更改为更健壮的错误处理。
- 使用 ThreadPool 执行处理 Web 请求以外的某些任务。
- 在 https://crates.io/ 上查找一个线程池 crate，并使用该 crate 而不是我们实现的线程池来实现类似的 Web 服务器。然后比较其 API 和健壮性与我们实现的线程池。

## 总结

做得好！你已读完本书！感谢你加入我们这次 Rust 之旅。你现在已准备好实现自己的 Rust 项目并帮助他人的项目。请记住，有一个欢迎的 Rustaceans 社区，他们很乐意帮助你解决在 Rust 旅程中遇到的任何挑战。

# A

## 关键字

![](img/bbd319a26287a2bfc6b979b7d4f184a4_526_0.png)

以下列表包含 Rust 语言当前或未来保留的关键字。因此，它们不能用作标识符（除非是我们将在“原始标识符”第 497 页讨论的原始标识符），包括函数、变量、参数、结构体字段、模块、crate、常量、宏、静态值、属性、类型、trait 或生命周期的名称。

### 当前使用的关键字

以下关键字目前具有所述功能。

- as 执行原始类型转换、消除包含某项的特定 trait 的歧义，或重命名项目并使用 extern crate 语句
- break 立即退出循环
- const 定义常量项或常量原始指针
- continue 继续下一次循环迭代
- crate 链接外部 crate 或表示定义宏的 crate 的宏变量
- dyn 动态分发到 trait 对象
- else if 和 if let 控制流构造的回退
- enum 定义枚举
- extern 链接外部 crate、函数或变量
- false 布尔 false 字面量
- fn 定义函数或函数指针类型
- for 遍历迭代器中的项目、实现 trait 或指定高阶生命周期
- if 根据条件表达式的结果进行分支
- impl 实现固有或 trait 功能
- in for 循环语法的一部分
- let 绑定变量
- loop 无条件循环
- match 将值与模式匹配
- mod 定义模块
- move 使闭包获取其所有捕获的所有权
- mut 在引用、原始指针或模式绑定中表示可变性
- pub 在结构体字段、impl 块或模块中表示公共可见性
- ref 按引用绑定
- return 从函数返回
- Self 实现 trait 的类型的类型别名
- self 方法的接收者或当前模块
- static 全局变量或持续整个程序执行的生命周期
- struct 定义结构体
- super 当前模块的父模块
- trait 定义 trait
- true 布尔 true 字面量
- type 定义类型别名或关联类型
- unsafe 表示不安全代码、函数、trait 或实现
- use 将符号带入作用域
- where 表示约束类型的子句
- while 根据表达式结果有条件地循环

## 为未来使用保留的关键字

以下关键字目前没有任何功能，但由 Rust 保留以供将来可能使用。

- abstract
- async
- become
- box
- do
- final
- macro
- override
- priv
- try
- typeof
- unsized
- virtual
- yield

## 原始标识符

*原始标识符* 是允许你在通常不允许的地方使用关键字的语法。你通过在关键字前加上 `r#` 来使用原始标识符。

例如，`match` 是一个关键字。如果你尝试编译以下使用 `match` 作为函数名的函数：

```rust
fn match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}
```

你会得到这个错误：

```
error: expected identifier, found keyword `match`
 --> src/main.rs:4:4
  |
4 | fn match(needle: &str, haystack: &str) -> bool {
  |    ^^^^^ expected identifier, found keyword
```

错误表明你不能将关键字 `match` 用作函数标识符。要将 `match` 用作函数名，你需要使用原始标识符语法，如下所示：

```rust
fn r#match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}

fn main() {
    assert!(r#match("foo", "foobar"));
}
```

这段代码将无错误编译。请注意函数名在定义处以及在 `main` 中调用函数处的 `r#` 前缀。

原始标识符允许你使用任何你选择的单词作为标识符，即使该单词恰好是保留关键字。此外，原始标识符允许你使用用与你的 crate 不同的 Rust 版本编写的库。例如，`try` 在 2015 版中不是关键字，但在 2018 版中是。如果你依赖一个使用 2015 版编写并带有 `try` 函数的库，你将需要使用原始标识符语法（在此例中为 `r#try`）从你的 2018 版代码调用该函数。有关版本的更多信息，请参见附录 E。





# B

## 运算符和符号

![](img/bbd319a26287a2bfc6b979b7d4f184a4_530_0.png)

本附录包含 Rust 语法的术语表，包括运算符以及在路径、泛型、trait 约束、宏、属性、注释、元组和括号上下文中单独出现的其他符号。

### 运算符

表 B-1 包含 Rust 中的运算符、运算符在上下文中出现的示例、简短说明，以及该运算符是否可重载。如果运算符可重载，则列出用于重载该运算符的相关 trait。

### 表 B-1: 运算符

| 运算符 | 示例 | 说明 | 是否可重载? |
|---|---|---|---|
| `!` | `ident!{...}`, `ident![...]`, `ident!(...)` | 宏展开 | |
| `!` | `!expr` | 按位或逻辑补码 | `Not` |
| `!=` | `var != expr` | 不等比较 | `PartialEq` |
| `%` | `expr % expr` | 算术余数 | `Rem` |
| `%=` | `var %= expr` | 算术余数与赋值 | `RemAssign` |
| `&` | `&expr`, `&mut expr` | 借用 | |
| `&` | `&type`, `&mut type`, `&'a type`, `&'a mut type` | 借用指针类型 | |
| `&` | `expr & expr` | 按位与 | `BitAnd` |
| `&=` | `var &= expr` | 按位与与赋值 | `BitAndAssign` |
| `&&` | `expr && expr` | 逻辑与 | |
| `*` | `expr * expr` | 算术乘法 | `Mul` |
| `*=` | `var *= expr` | 算术乘法与赋值 | `MulAssign` |
| `*` | `*expr` | 解引用 | |
| `*` | `*const type`, `*mut type` | 原始指针 | |
| `+` | `trait + trait`, `'a + trait` | 复合类型约束 | |
| `+` | `expr + expr` | 算术加法 | `Add` |
| `+=` | `var += expr` | 算术加法与赋值 | `AddAssign` |
| `,` | `expr, expr` | 参数和元素分隔符 | |
| `-` | `- expr` | 算术取负 | `Neg` |
| `-` | `expr - expr` | 算术减法 | `Sub` |
| `-=` | `var -= expr` | 算术减法与赋值 | `SubAssign` |
| `->` | `fn(...) -> type`, `|...| -> type` | 函数和闭包返回类型 | |
| `.` | `expr.ident` | 成员访问 | |
| `..` | `...`, `expr1..`, `..expr`, `expr1..expr` | 右开区间字面量 | |
| `..=` | `..=expr`, `expr1..=expr` | 右闭区间字面量 | |
| `..` | `..expr` | 结构体字面量更新语法 | |
| `..` | `variant(x, ..)`, `struct_type { x, .. }` | “其余部分”模式绑定 | |
| `...` | `expr1...expr` | 在模式中：闭区间模式 | |
| `/` | `expr / expr` | 算术除法 | `Div` |
| `/=` | `var /= expr` | 算术除法与赋值 | `DivAssign` |
| `:` | `pat: type`, `ident: type` | 约束 | |
| `:` | `ident: expr` | 结构体字段初始化器 | |
| `:` | `'a: loop { ... }` | 循环标签 | |
| `;` | `expr;` | 语句和项终止符 | |
| `;` | `[...; ] len` | 固定大小数组语法的一部分 | |
| `<<` | `expr << expr` | 左移 | `Shl` |
| `<<=` | `var <<= expr` | 左移与赋值 | `ShlAssign` |
| `<` | `expr < expr` | 小于比较 | `PartialOrd` |
| `<=` | `expr <= expr` | 小于或等于比较 | `PartialOrd` |
| `=` | `var = expr, ident = type` | 赋值/等价 | |
| `==` | `expr == expr` | 相等比较 | `PartialEq` |
| `>` | `pat > expr` | match 分支语法的一部分 | |
| `>` | `expr > expr` | 大于比较 | `PartialOrd` |
| `>=` | `expr >= expr` | 大于或等于比较 | `PartialOrd` |
| `>>` | `expr >> expr` | 右移 | `Shr` |
| `>>=` | `var >>= expr` | 右移与赋值 | `ShrAssign` |
| `@` | `ident @ pat` | 模式绑定 | |
| `^` | `expr ^ expr` | 按位异或 | `BitXor` |
| `^=` | `var ^= expr` | 按位异或与赋值 | `BitXorAssign` |
| `|` | `pat | pat` | 模式选项 | |
| `|` | `expr | expr` | 按位或 | `BitOr` |
| `|=` | `var |= expr` | 按位或与赋值 | `BitOrAssign` |
| `||` | `expr || expr` | 逻辑或 | |
| `?` | `expr?` | 错误传播 | |

### 非运算符符号

以下表格包含所有不充当运算符的非字母字符；也就是说，它们不表现得像函数或方法调用。

### 表 B-2: 独立语法

| 符号 | 说明 |
|---|---|
| `'ident` | 命名生命周期或循环标签 |
| `'...u8`, `'...i32`, `'...f64`, `'...usize` 等 | 特定类型的数字字面量 |
| `"..."` | 字符串字面量 |
| `r"…"`, `r#"…"#`, `r##"…"##` 等 | 原始字符串字面量；不处理转义字符 |
| `b"…"` | 字节字符串字面量；构造 `[u8]` 而非 `String` |
| `br"…"`, `b##"…"#`, `b##"…"##` 等 | 原始字节字符串字面量；原始字符串和字节字符串字面量的组合 |
| `'…'` | 字符字面量 |
| `b'…'` | ASCII 字节字面量 |
| `|…| expr` | 闭包 |
| `!` | 发散函数中始终为空的底类型 |
| `-` | “忽略”模式绑定；也用于使整数字面量更易读 |

### 表 B-3: 路径相关语法

| 符号 | 说明 |
|---|---|
| `ident::ident` | 命名空间路径 |
| `::path` | 相对于 crate 根的路径（即显式绝对路径） |
| `self::path` | 相对于当前模块的路径（即显式相对路径） |
| `super::path` | 相对于当前模块父级的路径 |
| `type::ident`, `<type as trait>::ident` | 关联常量、函数和类型 |
| `<type>::...` | 无法直接命名的类型的关联项（例如 `<&T>::...`、`[T]::...` 等） |
| `trait::method(…)` | 通过命名定义该方法的 trait 来消除方法调用的歧义 |
| `type::method(…)` | 通过命名定义该方法的类型来消除方法调用的歧义 |
| `<type as trait>::method(…)` | 通过命名 trait 和类型来消除方法调用的歧义 |

### 表 B-4: 泛型

| 符号 | 说明 |
|---|---|
| `path<...>` | 在类型中指定泛型类型的参数（例如 `Vec<u8>`） |
| `path::<...>`, `method::<...>` | 在表达式中指定泛型类型、函数或方法的参数；通常称为 turbofish（例如 `"42".parse::<i32>()`） |
| `fn ident<...> ...` | 定义泛型函数 |
| `struct ident<...> ...` | 定义泛型结构体 |
| `enum ident<...> ...` | 定义泛型枚举 |
| `impl<...> ...` | 定义泛型实现 |
| `for<...> type` | 高阶生命周期约束 |
| `type<ident=type>` | 一个或多个关联类型有特定赋值的泛型类型（例如 `Iterator<Item=i32>`） |

### 表 B-5: trait 约束

| 符号 | 说明 |
|---|---|
| `T: U` | 泛型参数 T 约束为实现 U 的类型 |
| `T: 'a` | 泛型类型 T 必须比生命周期 'a 活得久（意味着该类型不能传递包含任何生命周期短于 'a 的引用） |
| `T: 'static` | 泛型类型 T 不包含除 'static 以外的任何借用引用 |
| `'b: 'a` | 泛型生命周期 'b 必须比生命周期 'a 活得久 |
| `T: ?Sized` | 允许泛型类型参数为动态大小类型 |
| `'a + trait`, `'b + trait` | 复合类型约束 |

### 表 B-6: 宏和属性

| 符号 | 说明 |
|---|---|
| `#[meta]` | 外部属性 |
| `#![meta]` | 内部属性 |
| `$ident` | 宏替换 |
| `$ident:kind` | 宏捕获 |
| `$({...})...` | 宏重复 |

### 表 B-7: 注释

| 符号 | 说明 |
|---|---|
| `//` | 行注释 |
| `//!` | 内部行文档注释 |
| `///` | 外部行文档注释 |
| `/* ... */` | 块注释 |
| `/** ... */` | 内部块文档注释 |
| `/*! ... */` | 外部块文档注释 |

### 表 B-8: 元组

| 符号 | 说明 |
|---|---|
| `()` | 空元组（又称 unit），既是字面量也是类型 |
| `(expr)` | 带括号的表达式 |
| `(expr,)` | 单元素元组表达式 |
| `(type,)` | 单元素元组类型 |
| `(expr, ...)` | 元组表达式 |
| `(type, ...)` | 元组类型 |
| `expr(expr, ...)` | 函数调用表达式；也用于初始化元组结构体和元组枚举变体 |
| `ident!(...)`, `ident![{...}]`, `ident![...]` | 宏调用 |
| `expr.0`, `expr.1` 等 | 元组索引 |

### 表 B-9: 花括号

| 上下文 | 说明 |
|---|---|
| `{...}` | 块表达式 |
| `type {...}` | 结构体字面量 |





表 B-10 显示了使用方括号的内容。

## 表 B-10：方括号

| 上下文 | 说明 |
| :--- | :--- |
| `[...]` | 数组字面量 |
| `[expr; len]` | 包含 len 个 expr 副本的数组字面量 |
| `[type; len]` | 包含 len 个 type 实例的数组类型 |
| `expr[expr]` | 集合索引：可重载 (Index, IndexMut) |
| `expr[..]`, `expr[a..]`, `expr[..b]`, `expr[a..b]` | 假装是集合切片的集合索引，使用 Range、RangeFrom、RangeTo 或 RangeFull 作为“索引” |

![](img/bbd319a26287a2bfc6b979b7d4f184a4_538_0.png)

## 可派生特性

![](img/bbd319a26287a2bfc6b979b7d4f184a4_538_1.png)

在本书的各个地方，我们都讨论过 derive 属性，你可以将其应用于结构体或枚举定义。derive 属性会生成代码，为你使用 derive 语法标注的类型实现带有其自身默认实现的特性。

在本附录中，我们提供了可与 derive 一起使用的标准库中所有特性的参考。每个部分涵盖：

- 派生此特性将启用的运算符和方法
- derive 提供的特性实现的作用
- 实现该特性关于类型的含义
- 允许或不允许实现该特性的条件
- 要求该特性的操作示例

如果你希望获得与 `derive` 属性提供的不同行为，请查阅每个特性的标准库文档，了解如何手动实现它们的详细信息。

标准库中定义的其余特性无法在你的类型上使用 `derive` 实现。这些特性没有合理的默认行为，因此由你决定以符合你试图完成的目标的方式实现它们。

无法派生的特性示例是 `Display`，它处理面向最终用户的格式化。你应始终考虑向最终用户展示类型的适当方式。最终用户应被允许看到类型的哪些部分？他们会发现哪些部分相关？哪种数据格式对他们最相关？Rust 编译器没有这种洞察，因此无法为你提供适当的默认行为。

本附录中提供的可派生特性列表并不详尽：库可以为其自身特性实现 `derive`，使得你可以使用 `derive` 的特性列表真正无穷无尽。实现 `derive` 涉及使用过程宏，这在“宏”第 446 页中有介绍。

### 用于程序员输出的 Debug

`Debug` 特性在 `format!` 字符串中启用调试格式，你可以通过在 `{}` 占位符内添加 `{:?}` 来指示。

`Debug` 特性允许你打印类型的实例以供调试，因此你和使用你的类型的其他程序员可以在程序执行的特定点检查一个实例。

例如，使用 `assert_eq!` 宏时需要 `Debug` 特性。如果相等性断言失败，该宏会打印作为参数给出的实例的值，以便程序员可以看到两个实例不相等的原因。

### 用于相等性比较的 PartialEq 和 Eq

`PartialEq` 特性允许你比较类型的实例以检查相等性，并启用 `==` 和 `!=` 运算符的使用。

派生 `PartialEq` 会实现 `eq` 方法。当在结构体上派生 `PartialEq` 时，只有当所有字段都相等时，两个实例才相等；如果有任何字段不相等，则两个实例不相等。当在枚举上派生时，每个变体等于其自身，不等于其他变体。

例如，使用 `assert_eq!` 宏时需要 `PartialEq` 特性，该宏需要能够比较类型的两个实例是否相等。

`Eq` 特性没有方法。其目的是表明，对于标注类型的每个值，该值都等于其自身。`Eq` 特性只能应用于同时实现 `PartialEq` 的类型，尽管并非所有实现 `PartialEq` 的类型都能实现 `Eq`。一个例子是浮点数类型：浮点数的实现规定，两个非数字（NaN）值的实例互不相等。

需要 `Eq` 的一个例子是 `HashMap<K,V>` 中的键，以便 `HashMap<K,V>` 可以判断两个键是否相同。

### 用于排序比较的 PartialOrd 和 Ord

`PartialOrd` 特性允许你为了排序目的比较类型的实例。实现 `PartialOrd` 的类型可以与 `<`、`>`、`<=` 和 `>=` 运算符一起使用。你只能将 `PartialOrd` 特性应用于同时实现 `PartialEq` 的类型。

派生 `PartialOrd` 会实现 `partial_cmp` 方法，该方法返回一个 `Option<Ordering>`，当给定的值不产生排序时将为 `None`。一个不产生排序的值示例是非数字（`NaN`）浮点值，尽管该类型的大多数值都可以比较。将任何浮点数与 `NaN` 浮点值一起调用 `partial_cmp` 将返回 `None`。

当在结构体上派生时，`PartialOrd` 按结构体定义中字段出现的顺序比较每个字段中的值来比较两个实例。当在枚举上派生时，枚举定义中较早声明的变体被视为小于列在后面的变体。

例如，`rand` crate 中的 `gen_range` 方法需要 `PartialOrd` 特性，该方法在指定的低值和高值范围内生成随机值。

`Ord` 特性让你知道，对于标注类型的任何两个值，都会存在一个有效的排序。`Ord` 特性实现 `cmp` 方法，该方法返回 `Ordering` 而不是 `Option<Ordering>`，因为总是可能存在有效排序。你只能将 `Ord` 特性应用于同时实现 `PartialOrd` 和 `Eq`（而 `Eq` 要求 `PartialEq`）的类型。当在结构体和枚举上派生时，`cmp` 的行为与 `PartialOrd` 的 `partial_cmp` 派生实现的方式相同。

需要 `Ord` 的一个例子是将值存储在 `BTreeSet<T>` 中，这是一种基于值的排序顺序存储数据的数据结构。

### 用于复制值的 Clone 和 Copy

`Clone` 特性允许你显式创建值的深拷贝，复制过程可能涉及运行任意代码和复制堆数据。有关 `Clone` 的更多信息，请参见第 67 页的“变量和数据交互的方式：Clone”。

派生 `Clone` 会实现 `clone` 方法，当为整个类型实现时，它会对类型的每个部分调用 `clone`。这意味着类型中的所有字段或值也必须实现 `Clone` 才能派生 `Clone`。

需要 `Clone` 的一个例子是在切片上调用 `to_vec` 方法。切片不拥有其包含的类型实例，但 `to_vec` 返回的向量需要拥有其实例，因此 `to_vec` 会对每个项目调用 `clone`。因此，存储在切片中的类型必须实现 `Clone`。

`Copy` 特性允许你仅通过复制存储在栈上的位来复制值；不需要运行任意代码。有关 `Copy` 的更多信息，请参见第 67 页的“仅栈数据：Copy”。

`Copy` 特性不定义任何方法，以防止程序员重载这些方法并违反不运行任意代码的假设。这样，所有程序员都可以假设复制值将非常快。

你可以对所有部分都实现 `Copy` 的类型派生 `Copy`。你只能将 `Copy` 特性应用于同时实现 `Clone` 的类型，因为实现 `Copy` 的类型具有 `Clone` 的平凡实现，该实现执行与 `Copy` 相同的任务。

`Copy` 特性很少被要求；实现 `Copy` 的类型有可用的优化，这意味着你不必调用 `clone`，从而使代码更简洁。

使用 `Copy` 能够完成的所有事情，你也可以使用 `Clone` 完成，但代码可能会更慢，或者在某些地方不得不使用 `clone`。

### 用于将值映射到固定大小值的 Hash

`Hash` 特性允许你获取任意大小类型的实例，并使用哈希函数将该实例映射到固定大小的值。派生 `Hash` 会实现 `hash` 方法。`hash` 方法的派生实现会结合对类型每个部分调用 `hash` 的结果，这意味着所有字段或值也必须实现 `Hash` 才能派生 `Hash`。

需要 `Hash` 的一个例子是在 `HashMap<K, V>` 中存储键，以高效地存储数据。

### 用于默认值的 Default

`Default` 特性允许你为类型创建默认值。派生 `Default` 会实现 `default` 函数。`default` 函数的派生实现会对类型的每个部分调用 `default` 函数，这意味着类型中的所有字段或值也必须实现 `Default` 才能派生 `Default`。

`Default::default` 函数通常与第 86 页“使用结构体更新语法从其他实例创建实例”中讨论的结构体更新语法结合使用。你可以自定义结构体的几个字段，然后通过使用 `..Default::default()` 为其余字段设置和使用默认值。

例如，在 `Option<T>` 实例上使用 `unwrap_or_default` 方法时需要 `Default` 特性。如果 `Option<T>` 是 `None`，则 `unwrap_or_default` 方法将返回 `Option<T>` 中存储的类型 `T` 的 `Default::default` 结果。





# D

### 有用的开发工具

![](img/bbd319a26287a2bfc6b979b7d4f184a4_542_0.png)

在本附录中，我们将讨论 Rust 项目提供的一些有用的开发工具。我们将了解自动格式化、应用警告修复的快速方法、一个 lint 工具以及与 IDE 的集成。

### 使用 rustfmt 进行自动格式化

`rustfmt` 工具会根据社区代码风格重新格式化你的代码。许多协作项目使用 `rustfmt` 来避免在编写 Rust 代码时关于使用哪种风格的争论：每个人都使用该工具格式化自己的代码。要安装 `rustfmt`，请输入以下命令：

```
$ rustup component add rustfmt
```

此命令会为你提供 rustfmt 和 cargo-fmt，类似于 Rust 同时提供 rustc 和 cargo。要格式化任何 Cargo 项目，请输入以下命令：

```
$ cargo fmt
```

运行此命令会重新格式化当前 crate 中的所有 Rust 代码。这应该只更改代码风格，而不更改代码语义。有关 rustfmt 的更多信息，请参阅其文档 https://github.com/rust-lang/rustfmt/。

### 使用 rustfix 修复你的代码

rustfix 工具随 Rust 安装一起提供，可以自动修复一些编译器警告。如果你用 Rust 编写过代码，可能已经见过编译器警告。例如，请考虑这段代码：

```
src/main.rs
fn do_something() {
}
fn main() {
    for i in 0..100 {
        do_something();
    }
}
```

在这里，我们调用 do_something 函数 100 次，但在 for 循环体中从未使用变量 i。Rust 会对此发出警告：

```
$ cargo build
Compiling myprogram v0.1.0 (file:///projects/myprogram)
warning: unused variable: `i`
 --> src/main.rs:4:9
|
4 |     for i in 1..100 {
  |          ^ help: consider using `_i` instead
  |
  = note: #[warn(unused_variables)] on by default

Finished dev [unoptimized + debuginfo] target(s) in 0.50s
```

警告建议我们使用 _i 作为名称：下划线表示我们打算让这个变量未被使用。我们可以通过运行 cargo fix 命令使用 rustfix 工具自动应用该建议：

```
$ cargo fix
Checking myprogram v0.1.0 (file:///projects/myprogram)
Fixing src/main.rs (1 fix)
Finished dev [unoptimized + debuginfo] target(s) in 0.59s
```

当我们再次查看 _src/main.rs_ 时，会发现 cargo fix 已更改了代码：

```rust
fn do_something() {}

fn main() {
    for _i in 0..100 {
        do_something();
    }
}
```

for 循环变量现在命名为 _i_，警告不再出现。

你也可以使用 cargo fix 命令在不同的 Rust 版本之间迁移你的代码。版本在附录 E 中介绍。

### 使用 Clippy 进行更多 Lint 检查

Clippy 工具是一组 lint 检查的集合，用于分析你的代码，以便你可以捕获常见错误并改进你的 Rust 代码。

要安装 Clippy，请输入以下命令：

```
$ rustup component add clippy
```

要在任何 Cargo 项目上运行 Clippy 的 lint 检查，请输入以下命令：

```
$ cargo clippy
```

例如，假设你编写一个使用数学常数近似值（例如 pi）的程序，就像这个程序所做的那样：

```rust
fn main() {
    let x = 3.1415;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

在该项目上运行 cargo clippy 会产生以下错误：

```
error: approximate value of `f{32, 64}::consts::PI` found. Consider using it directly
 --> src/main.rs:2:13
  |
2 |     let x = 3.1415;
  |  _________^ 
  |
  = note: #[deny(clippy::approx_constant)] on by default
  = help: for further information visit https://rust-lang-nursery.github.io/rust-clippy/master/index.html#approx_constant
```

此错误会让你知道 Rust 已经更精确地定义了这个常数，如果你使用该常数而不是近似值，你的程序会更正确。然后你会更改代码以使用 PI 常数。以下代码不会产生任何 Clippy 错误或警告：

```
src/main.rs

fn main() {
    let x = std::f64::consts::PI;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

有关 Clippy 的更多信息，请参阅其文档 https://github.com/rust-lang/rust-clippy/。

### 使用 Rust 语言服务器进行 IDE 集成

为了帮助 IDE 集成，Rust 项目分发了 Rust 语言服务器 (rls)。该工具使用 http://langserver.org/ 上描述的语言服务器协议，这是 IDE 和编程语言之间相互通信的规范。不同的客户端可以使用 rls，例如可从 https://marketplace.visualstudio.com/items?itemName=rust-lang.rust 获取的 Visual Studio Code Rust 插件。

要安装 rls，请输入以下命令：

```
$ rustup component add rls
```

然后在你的特定 IDE 中安装语言服务器支持；你将获得诸如自动补全、跳转到定义和内联错误等功能。有关 rls 的更多信息，请参阅其文档 https://github.com/rust-lang/rls/。

# E

### 版本

![](img/bbd319a26287a2bfc6b979b7d4f184a4_546_0.png)

在第 1 章中，你看到 *cargo new* 会向你的 *Cargo.toml* 文件添加关于版本的一些元数据。本附录将讨论这意味着什么！

Rust 语言和编译器采用六周发布周期，这意味着用户将不断获得新功能。其他编程语言发布较大的变更频率较低；Rust 则更频繁地发布较小的更新。过了一段时间，所有这些微小的变化都会累积。但是，从一个发布版本到另一个发布版本，很难回过头来说：“哇，在 Rust 1.10 和 Rust 1.31 之间，Rust 发生了很大的变化！”

每两三年，Rust 团队会发布一个新的 Rust *版本*。每个版本将已推送的功能整合到一个清晰的包中，并附带完全更新的文档和工具。新版本作为常规六周发布流程的一部分发布。

版本对不同的人群有不同的作用：

- 对于活跃的 Rust 用户，新版本将增量变更整合成一个易于理解的包。

- 对于非用户，新版本表明一些重大进展已经到来，这可能会让 Rust 值得再次审视。

- 对于开发 Rust 的人，新版本为整个项目提供了一个集结点。

在撰写本文时，有两个 Rust 版本可用：Rust 2015 和 Rust 2018。本书使用 Rust 2018 版本惯例编写。`Cargo.toml` 中的 *版本* 键指示编译器应为你的代码使用哪个版本。如果该键不存在，Rust 出于向后兼容的原因将 2015 用作版本值。

每个项目可以选择使用除默认 2015 版本以外的版本。版本可能包含不兼容的更改，例如包含与代码中的标识符冲突的新关键字。但是，除非你选择这些更改，否则即使你升级所使用的 Rust 编译器版本，你的代码也将继续编译。

所有 Rust 编译器版本都支持该编译器发布之前存在的任何版本，并且可以链接任何受支持版本的 crate。版本更改仅影响编译器最初解析代码的方式。因此，如果你使用 Rust 2015，而你的一个依赖项使用 Rust 2018，你的项目将编译并能够使用该依赖项。相反的情况（你的项目使用 Rust 2018，而依赖项使用 Rust 2015）也同样适用。

需要澄清的是：大多数功能将在所有版本中可用。使用任何 Rust 版本的开发者将继续在发布新的稳定版本时看到改进。但是，在某些情况下，主要是在添加新关键字时，某些新功能可能仅在较新版本中可用。如果你想利用此类功能，则需要切换版本。

有关更多详细信息，位于 `https://doc.rust-lang.org/stable/edition-guide/` 的 *版本指南* 是一本关于版本的完整书籍，它列举了版本之间的差异，并解释了如何通过 `cargo fix` 自动将代码升级到新版本。





# INDEX

### Symbols and Numbers

- +（加法运算符），39，139–140，500
- &（与符号），17，500
- <>（尖括号），502–503
  - 用于指定生命周期参数，197
  - 用于指定类型参数，132，176，177
- ->（箭头），47–48，500
- *（星号），500
  - 解引用运算符，70，317–321，420
  - glob运算符，127
  - 乘法运算符，39
- @（at运算符），415–416，501
- :（冒号），500，503
  - 用于结构体字段，84
  - 用于trait约束，187
- {}（花括号），504
  - 用于函数体，5，15
  - 作为占位符，println!宏，18
  - 作用域创建，46，73
- /（除法运算符），39，500
- .（点），500
  - 用于方法语法，93
  - 用于结构体字段访问，84
  - 用于元组元素访问，41
- ::（双冒号），502
  - 用于关联函数，96
  - 用于枚举变体，98
  - 用于命名空间，115
- "（双引号），39，501
- -（连字符）
  - 用于取负，500
  - 用于减法，39，500
- +（多重trait约束语法），187，500
- !（never类型），440–441，502
- ()（圆括号），504
  - 用于函数参数，5，15
  - 用于元组，40–41
- ?（问号运算符），162–164，501
- §（余数运算符），39，500
- ;（分号），6，42，501
- '（单引号），501–502
  - 用于字符，39
  - 用于生命周期参数名，196
- []（方括号），505
  - 用于数组创建，41
  - 用于数组类型，42
  - 用于枚举变体，42–43，133–135
- _（下划线），502
  - 作为匹配所有模式，28，108–109，409–411
  - 作为整数字面量中的视觉分隔符，37
- |（竖线），501–502
  - 在闭包定义中，267
  - 在模式中，404
- 1:1训练模型，349
- 2015版。另见版本
- 2018版。另见版本

### A

- ABI（应用二进制接口），424
- abort，152
- 绝对路径，115–116，119
- 加法
  - 自定义类型的加法，429–430
  - 数字类型的加法，39
  - 字符串的加法，139–140
- 加法运算符（+），39，139–140，500
- 提前编译，7
- &（与符号），17，500
- 祖先模块，117
- <>（尖括号），502–503
  - 用于指定生命周期参数，197
  - 用于指定类型参数，132，176，177
- API（应用程序编程接口），xxviii，4
- 应用二进制接口（ABI），424
- Arc<T>类型，367–368，480–481

### B

- 参数，44
- 分支
  - 在`if`表达式中，50
  - 在match表达式中，23–24，105
- 数组数据类型，41–43
  - 无效元素访问，42–43
  - 遍历其元素，56–57
  - 其切片，81
- ->（箭头），47–48，500
- as，bytes方法，76
- as关键字，124
- assert_eq!宏，214–216
- assert!宏，211–214
- assert_ne!宏，216
- 关联函数，16，95–96
- 关联类型，427–428
- 关联数组。*另见* HashMap，`V`类型
- *（星号），500
  - 解引用运算符，70，317–321，420
  - glob运算符，127
  - 乘法运算符，39
- 原子引用计数，367–368
- @（at运算符），415–416，501
- 属性类过程宏，454–455
- 自动解引用，94
- 自动引用，94

- 后厨，114
- 回溯，153–155
- 二进制crate，19，111–113，239
- 二进制目标，308
- 覆盖实现，192
- 阻塞，351
- 布尔数据类型，39，51
- 借用检查器，194–196，197
- 借用，70–75
- Box<T>类型，312–317
- break关键字，27，54–55
- 缓冲区溢出，153
- Visual Studio生成工具，3
- 字节字面量语法，37，76，502

### C

- Cargo，xxvi，7–11
  - 命令
    - build，9，10
    - check，10
    - clippy，513–514
    - doc，22，293–294，296
    - fix，512–513，516
    - fmt，511–512
    - install，308–309
    - login，300
    - new，8，14
    - publish，300–302
    - run，9–10，305
    - test，208–211，221–227，295，306–308
    - update，21
    - yank，302
  - 通过自定义命令扩展，309
  - 工作区，303–308
- Cargo.lock，9，20–21
- Cargo.toml，19–21，112–113
  - 依赖部分，8，19
  - 包部分，8，300–301
  - 配置文件部分，292–293
  - 在其中更新crate版本，21
- 回车，462
- cfg（配置）属性，227–228
- 通道，355–361，478–483
- 字符数据类型，39–40
- 子模块，115，117
- 客户端，458
- Clippy，513–514
- clone方法
  - 深拷贝创建，67
  - 权衡，242
- Clone trait，509–510
- 已关闭通道，356
- 闭包，264–276
  - 使用闭包捕获环境，274–276，280–281
  - 返回，445
  - 在线程中运行，350
  - 类型推断，269–270
- cmp方法，283–284
- 连贯性，184
- 集合，131–149
- collect方法，145，235
- :（冒号），500
  - 用于结构体字段，84
  - 用于trait约束，187
- 接受命令行参数，234–237
- 命令行表示法，2
- 注释，49，293–296，475
- 编译器驱动开发，469
- 编译
  - 使用cargo，7–11
  - 在发布模式下，10
  - 使用rustc，6–7
- 复合数据类型，40–43
- 并发，347–370
- 并发编程，347
- 配置（cfg）属性，228
- 连接，415–462
- cons列表，317–318
- 常量，34
  - 与静态变量相比，425–426
  - 与变量相比，34
- 构造函数，325
- *const T，419–421，500
- 消耗，278–279
- 消耗型适配器，278–279
- continue关键字，28
- 契约，166
- 控制流，49–57
- Copy trait，67，190–191，509–510
- crate，8，112–113
  - 二进制与库，19
  - 许可证，300–301
  - 发布，301–302
  - 更新版本，21
  - 作为依赖使用，19–21，125–126
  - 撤销，302
- crate关键字，115–116
- crate根，112，115，127
- crates.io，293–302
  - 发布到，301–302
  - 搜索，302
  - 在其中设置账户，300
- CRLF序列，462
- ctrl-C，26，54，460，487
- {}（花括号），504
  - 用于函数体，5，15
  - 作为println!宏中的占位符，18
  - 作用域，46，73
- 自定义派生过程宏，449–454

### D

- 悬垂指针，74
- 悬垂引用，74–75，193–195，199–200
- 数据竞争，73，425–426
- 数据类型，36–43
  - 注解，25，36
  - 复合，40–43
  - 标量，36–40
- debug!，349，368，381
- Debug trait，91–92，504
- 声明式宏，446–448
- 深拷贝，66–67，509
- Default trait，312
- 默认类型参数，429–430
- Cargo.toml中结构体参数的默认值，8，19
- 依赖，7，8，19–20
- Deref强制转换，140，321–323
- DerefMut trait，322–323
- Deref trait，317–323，437
- derive注解，91–92，449–454，507–510
- 析构函数，325
- 解构
  - 枚举的解构，406–407，408
  - 嵌套项的解构，408
  - 结构体的解构，405–406，408，409
  - 元组的解构，40–41，398–400，409
- Dickinson, Emily，237
- 字典。另见HashMap<K, V>类型
- Dijkstra, Edsger W.，207
- Display trait，91，191–192，205，434–437
- 发散函数，440
- 除法运算符（/），39，500
- 文档测试，295
- 文档
  - 注释，293–296，475
  - Rust中的内联文档，4
  - 测试，295
  - 查看crate的文档，22
  - 编写，293–296
- .（点），500
  - 用于方法语法，93
  - 用于结构体字段访问，84
  - 用于元组元素访问，41
- ::（双冒号），502
  - 用于关联函数，96
  - 用于枚举变体，98
  - 用于命名空间，115
- 双重释放错误，65，325
- "（双引号），39，501
- Doyle, Sir Arthur Conan，287
- drop函数，64，323–326
- Drop trait，323–326，487–489
- 动态大小类型（DST），441–443
- 动态分发，380
- dyn关键字，247，376

### E

- 版本，xxi–xxii，8，498，513，515–516
- else if表达式，51–52
- else关键字，50
- 空类型，440–441，502
- 封装，112，372–374
- entry方法，147–149
- Entry trait，147–149
- enumerate方法，76，398–399
- 枚举，97–104
  - 定义，98–101
  - 实例化，98
  - 公开，120–121
  - 变体，98
- 环境，274–276
- 环境变量，255–260
  - println!宏，261–262
- Eq trait，508
- 错误处理，151–169
- 可执行文件，6–7
- 执行代码，6–7
- 退出状态码，245–246
- expect方法，17–18，25，159–160
- 表达式，45–47
- extern函数，424–425

### F

- 无畏并发，348
- FFI（外部函数接口），424
- 字段初始化简写，85
- 字段，84
- 文件，237–238
- 浮点数据类型，39
- fn关键字，15
- FnMut trait，271，275–276，443，473
- FnOnce trait，271，275–276，443，473
- Fn trait，271，275–276，443，473
- fn类型，443–445
- 外部函数接口（FFI），424
- for关键字
  - 循环，56–57
  - 在trait实现中，183–184
- format!宏，139–140
- from函数
  - 在From trait上，162
  - 在String上，62–63，138
- 前厅，114
- 完全限定语法，431–434，439
- 函数式编程，263–264
- 函数式过程宏，455
- 函数指针，443–445
- 函数，43–48
  - 参数，44
  - 函数体、语句和表达式，45–47
  - 使用元组返回多个值，69–70
  - 参数，44–45
  - 公有与私有，137–139
  - 提前返回，47
  - 带返回值，47–48

### G

- Gallant, Andrew，234
- Gamma, Erich，372
- 垃圾回收器（GC），60，63
- 泛型，171–182，205
  - 默认类型，429–430
  - 在枚举定义中，178–179
  - 在函数定义中，174–177
  - 在方法定义中，179–181
  - 性能，181–182
  - 在结构体定义中，177–178
- get方法
  - 在HashMap<K, V>上，146
  - 在Vec<T>上，133–134
- getter，168
- Git，8，11
- 全局变量，425–426
- 字素簇，142–143，144
- 绿色线程，349
- grep，233–234
- 守卫，362
- 猜数字游戏，13–30

### H

- 哈希。另见HashMap<K, V>类型
- 哈希器，149
- 哈希函数，144，149
- 哈希映射。另见HashMap<K, V>类型
- HashMap<K, V>类型，144–149
  - entry方法，147–148
  - get方法，146
  - insert方法，144–146
  - 遍历，146–147
  - new函数，144–145
- 哈希表。另见HashMap<K, V>类型
- Hash trait，510
- 堆
  - 在堆上分配，60–61，312–313
  - 与栈，60–61
- Helm, Richard，372





## I
- 集成开发环境 (IDE), xxvi, 4, 514
- if 关键字, 49–53
- if let 语法, 109–110
- ignore 属性, 226–227
- 不可变性, *参见* 可变性
- impl 关键字
  - 用于定义关联函数, 95–96
  - 用于定义方法, 92–94
  - 用于实现 trait, 183–186
- impl Trait 语法, 186–187, 188–189
- 索引语法, 133–135
- 间接, 316–317
- 固有, 374–375
- 输出生命周期, 202
- 输入/输出 (I/O) 库, 15
- Rust 安装, 1–4
- 实例, 16, 84
- 整数数据类型, 36–38
  - 与之进行的数值运算, 39
  - 有符号, 36–37
  - 类型后缀, 37
  - 无符号, 36–37
- 整数溢出, 38
- 集成开发环境 (IDE), xxvi, 4, 514
- 集成测试, 228–232
- 接口, *参见* trait
- 内部可变性, 330–336, 338, 368
- 失效变量, 66
- io (输入/输出) 库, 15
- IpAddr 类型, 99–100
- 不可反驳模式, 401–402
- usize 类型
  - 与架构相关的大小, 37
  - 用于索引集合, 38
- 迭代器适配器, 279–281, 286–287
- 迭代器, 276–289
  - 使用 iter 方法创建, 76
  - 上的 enumerate 方法, 76
  - 上的 next 方法, 281–283
  - 性能, 287–289
- iter 方法, 76

## J
- 约翰逊, 拉尔夫, 372
- JsonHandle 类型, 351

## K
- 凯, 艾伦, 371
- 关键字, 32, 495–498

## L
- 语言服务器协议, 514
- 后进先出顺序, 60
- 惰性求值, 270, 276, 279
- len 方法, 76
- let 关键字, 15–16
- 库 crate, 7, 19, 111–113
- 许可证, 300–301
- 许可证标识符值, 301
- 生命周期, 192–205
  - 注解, 196–204
  - 省略, 201–203
- 换行, 462
- 链接器, 2–3
- lint, 513–514
- Linux 上的 Rust 安装, 2–3
- *《Rust 小书》宏*, *The*, 448
- 锁, 363–365
- loop 关键字, 26–27, 54–55

## M
- macOS 上的 Rust 安装, 2–3
- macro_export 注解, 447
- macro_rules! 宏, 446–448
- 宏, 446–455
  - 声明式, 446–448
  - 过程式, 449–455
- main 函数, 5, 164
- 名称修饰, 425
- 映射, *参见* HashMap, *或* 类型
- match 表达式, 104–109
  - 穷尽性, 108
  - 使用 match 处理比较结果, 23–24
  - 使用 match 处理错误值, 158
  - 使用 match 处理 Result 值, 28
- match 守卫, 413–415
- 记忆化, 270
- 内存泄漏, 339, 345
- 消息传递, 355–361
- 元编程, 446
- 方法
  - 定义于枚举上, 101
  - 定义于结构体上, 92–95
- 方法语法, 93
- M:N 线程模型, 349
- 模拟对象, 332–336
- mod 关键字, 115–119
- 模块, 112, 113–120, 127–128
  - 移动到其他文件, 127–128
  - 根模块, 115–116
- 模块系统, 112
- 模块树, 115
- 单态化, 181–182
- move 关键字, 275–276, 353–355
- 移动所有权, 64–66
  - 与借用相比, 70–75
    - 与函数调用, 68
    - 与函数返回值, 68–70
- 多生产者, 单消费者 (mpsc), 356, 360, 480
- 多 trait 约束语法 (+), 187, 500
- 乘法, 39
- 可变性
  - 引用的可变性, 72–74
  - 变量的可变性, 32–33
- Mutex<T> 类型, 362–368, 480–481, 486
- mut 关键字
  - 使用 mut 使引用可变, 72–74
  - 使用 mut 使变量可变, 33
- &mut T, 419–421, 500
- 互斥, 362

## N
- 命名空间, 63, 96, 98, 113
- 嵌套路径, 126–127
- never 类型 (!), 440–441, 502
- new 函数
  - 在 HashMap<K, V> 上, 144–145
  - 在 String 上, 137–138
  - 在 Vec<T> 上, 132
- 新项目设置, 使用 cargo, 14
- 新类型模式, 436–438
- null, 101–104
- 数值运算, 39

## O
- 对象, 372, 376. 另请参见 HashMap<K, V> 类型
- 面向对象编程 (OOP), 371–393
- 对象安全 trait, 380–381, 389
- 运算符重载, 429–430
- 运算符, 499–501
- 优化, 10
- Option<T> 枚举, 101–104
- Ordering 类型, 23–24
- Ord trait, 509
- 孤儿规则, 184, 436
- 输出生命周期, 202
- 整数溢出, 38
- 所有权, 59–81
  - 与函数, 68–70
  - 规则, 61

## P
- 包, 112–113
- Cargo.toml 中的 package 节, 8, 300–301
- 恐慌, 38
- panic! 宏, 152–153, 164–169
- 并行编程, 347
- 参数, 44–45
- 括号, (), 504
  - 用于函数参数, 5, 15
  - 用于元组, 40–41
- 父模块, 115, 117
- parse 方法, 25
- PartialEq trait, 508
- PartialOrd trait, 509
- 路径, 112, 113, 115–127
  - 绝对路径, 115–116, 119
  - 嵌套路径, 126–127
  - 相对路径, 115–116, 119–120
- PATH 系统变量, 2, 3, 308–309
- 模式, 395–416
  - 使用模式绑定值, 106–107
  - 在 for 循环中, 398–399
  - 在函数参数中, 400
  - 在 let 语法中, 109–110, 396–397
  - 在 match 语句中, 399–400
  - 可反驳 vs. 不可反驳, 401–402
  - while let 语法, 398
- let 表达式, 104–107, 396
- -pdp 文件扩展名, 7
- 指针, 60, 311
  - 悬垂, 74
  - 指向堆上数据的指针, 60–61
  - 原始指针, 419–420
  - 智能指针, 311–346

## Q
- 问号运算符 (?), 162–164, 501
- quote crate, 451–454

## R
- 竞态条件, 73, 349
- RAII (资源获取即初始化), 64
- rand crate, 19–23
- 随机数功能, 19, 21–23
- Range 类型, 57
- 原始标识符, 497–498
- 原始指针, 419–421
- Rc<T> 类型, 326–330, 337–345
- read_line 方法, 15–18
- 接收器, 356
- 可恢复错误, 151, 155–164
- 递归类型, 314–317
- 重导出, 124–125, 296–299
- RefCell<T> 类型, 330–345
- 引用计数, 312, 326–330, 366–368
- 引用循环, 339–345
- 引用
  - 用于从多个位置访问数据, 17
  - 与借用, 70–75
  - 悬垂, 74–75
  - 解引用, 70
  - 可变性, 72–74, 75
  - 规则, 75
- 不可反驳模式, 401–402
- 注册表, 20, 293–302
- 相对路径, 115–116, 119–120
- 发布模式, 10, 38
- 发布配置文件, 292–293
- 取余运算符 (%), 39, 500
- 请求行, 462
- 请求-响应协议, 458
- 资源获取即初始化 (RAII), 64
- Result<T, E> 类型, 17–18, 155–164
  - 上的 expect 方法, 17–18, 25, 159–160
  - 与 panic! 相比, 164–169
  - 在测试中, 221
  - 类型别名, 439–440
  - 上的 unwrap 方法, 159–160
  - 上的 unwrap_or_else 方法, 159, 245–246, 248
- return 关键字, 47
- 返回值
  - 函数的返回值, 47–48
  - 使用元组返回多个值, 69–70
- rev 方法, 57
- ripgrep, 234, 308–309
- RLS (Rust 语言服务器), xxvi, 514
- 根模块, 115–116
- .rs 文件扩展名, 5
- 运行代码, 5, 6–7, 9–10
- 运行时, 349
- Rustaceans, 3–4
- rustc, 3, 5, 6–7
- rustfix, 512–513
- rustfmt, xxvi, 6, 511–512
- Rust 语言服务器 (RLS), xxvi, 514
- 《Rustonomicon》, 135, 346, 369
- rustup 命令, 1–4
  - doc, 4
  - uninstall, 3
  - update, 5

## S
- 标量数据类型, 36–40, 67–68
- 作用域, 62, 112, 113
- SCREAMING_SNAKE_CASE, 425
- Self 关键字, 380–381
- self 模块, 115, 122, 127
- self 参数, 92
- 语义化版本 (SemVer), 19–20, 302
- 分号 (;), 6, 42, 501
- Send trait, 368–369, 427, 473
- 序列, 57
- 服务器, 458
- 遮蔽, 25, 34–36
- 浅拷贝, 66
- 共享状态并发, 361–368
- should_panic 属性, 218–221
- 兄弟模块, 115
- 有符号整数类型, 36–37
- 单引号 ('), 501–502
  - 用于字符, 39
  - 用于生命周期参数, 196
- ?sized, 442–443
- Sized trait, 441–443, 445
- Sized 类型, 75–81
- 切片类型, 81
  - 数组的切片, 81
  - 字符串切片, 77–80
- 智能指针, 311–346
- 烟雾测试, 43
- 软件包数据交换 (SPDX), 301
- 方括号 ([ ]), 505
  - 用于创建数组, 41
  - 在数组类型中, 42
  - 用于元素访问, 42–43, 133–135
- 栈
  - 与堆, 60–61
  - 后进先出顺序, 60
  - 弹出, 60
  - 压入, 60
- 标准错误 (stderr), 260–262
- 标准输出 (stdout), 260–262
- 语句, 45–47
- 状态对象, 383
- 状态模式, 382–393
- 静态类型, 98
- 静态分发, 380
- 'static 生命周期, 204, 425, 473
- 静态方法, 16, 95–96
- 静态变量, 425–426
- 状态行, 463
- std:: (标准错误), 260–262
- stdin 函数, 16
- stdout (标准输出), 260–262
- &str (字符串切片类型), 77–80
- str (字符串切片类型), 454
- 流, 459
- stringify 宏, 454
- 字符串字面量, 62
  - 字符串切片的形式, 63
  - 字符串切片类型, 80–81
- String 切片类型 (&str), 77–80
- String 类型, 62–63, 137–144
  - 上的 as_bytes 方法, 76
  - 上的 bytes 方法, 143–144
  - 上的 chars 方法, 143
  - 使用 + 进行拼接, 139–140
  - 上的 from 函数, 62–63, 140
  - 索引, 141–142
  - 内部结构, 64–65, 141–142
  - 迭代, 143–144
  - 上的 len 方法, 76
  - 上的 new 函数, 137–138
  - 上的 parse 方法, 25
  - 上的 push 方法, 139
  - 上的 push_str 方法, 63, 139
  - 切片, 142–145
  - 上的 trim 方法, 25
  - UTF-8 编码, 137
- 强类型, 83–84
- 结构体, 83–99
  - 定义, 83–84
  - 字段初始化简写, 85
  - 字段, 84
  - 实例化, 84–85
  - 设为公有, 120–121
  - 数据所有权, 87–88
  - 元组结构体, 86–87, 436–437
  - 单元结构体, 87
  - 更新语法, 86
- 减法, 39
- super 关键字, 115, 119–120
- supertrait, 434–436
- 符号, 501–505
- sync crate, 451–453
- Sync trait, 368–369, 427





- TCP (传输控制协议), 458–460
- 测试属性, 208–209
- 测试替身, 332
- 测试驱动开发 (TDD), 250
- 测试函数, 208–211
- 测试, 207–232
  - 自定义失败消息, 216–217
  - 过滤, 224–226
  - 忽略, 226–227
  - 集成, 228–232
  - 组织, 227–232
  - 私有函数的测试, 228
  - 运行, 221–227
  - 单元, 227–228
  - 使用 ResultOf, 5 in, 221
  - 编写, 208–221
- 线程池, 469–493
- 线程, 348–355
  - 使用 spawn 创建, 350, 470–473
  - 加入, 351
  - 使用 sleep 解析, 350
- 思考, 438–439
- 汤姆的明显、最小语言 (TOML), 8
- to *字符串* 方法, 138, 192
- 特性约束, 187–192, 205
  - 使用条件实现方法, 191–192
  - 使用修复最大函数, 189–191
- 特性对象, 375–381, 445
  - 动态分发, 380
  - 对象安全, 380–381
- 特性, 182–192
  - 关联类型, 427–428
  - 默认实现, 185–186
  - 定义, 182–183
  - 实现, 183–184
  - 不安全, 426–427
- 传输控制协议 (TCP), 458–460
- 发送器, 356
- *修剪* 方法, 25
- 元组数据类型, 40–41, 69–70
- 元组结构体, 86–87, 436–437, 444–445
- 补码环绕, 38
- 类型别名, 438–440, 481–482
- 类型标注, 25, 36
- 类型推断, 24
- 类型后缀, 37

### U

- 下划线 (_), 502
  - 作为匹配所有模式, 28, 108–109, 409–411
  - 作为整数字面量中的视觉分隔符, 37
- Unicode 标量值, 40, 141–144
- 统一资源标识符 (URI), 462
- 统一资源定位符 (URL), 462
- *直到* 块, 87
- 单元测试, 227–228
- 不可恢复错误, 152–155
- 展开, 288–289
- 不安全, 418–427
  - 函数, 421–424
  - 超能力, 418–419, 427
  - 特性, 426–427
- 无符号整数类型, 36–37
- *未定大小* 类型, 441–443
- *展开*, 152
- 解包 方法, 159–160
- *解包* 或 *否则* 方法, 245–246
- URI (统一资源标识符), 462
- URL (统一资源定位符), 462
- *use* 关键字, 22, 112, 121–127
  - 与 as, 124
  - 与外部包, 125–126
  - 与 glob 运算符, 127
  - 与嵌套路径, 126–127
  - 与 pub, 124–125
- 用户输入, 15
- *usize* 类型
  - 架构相关的大小, 37
  - 使用索引集合, 38
- UTF-8 编码, 137, 141–142

### V

- 变体, 98
- vec! 宏, 132
- 向量。**参见 Vec<T> 类型。**
- Vec<T> 类型, 132–136
  - get 方法, 133–135
  - 迭代, 135–136
  - new 函数, 132
  - push 方法, 132–133
- 竖线 (|), 501–502
  - 在闭包定义中, 267
  - 在模式中, 404
- Visual Studio, 3
- Visual Studio Code, 514
- Vlissides, John, 372

### W

- 警告, 512–513
- 弱引用, 341–342
- Weak<T> 类型, 341–345
- where 子句, 188
- while 循环, 55–56
- Windows 上的 Rust 安装, 3
- 工作区, 303–308
- 包装类型, 38

### Y

- 撤销发布, 302

### Z

- 零成本抽象, xxvii, 288–289
- 零开销, 288

*《Rust 编程语言》*采用 New Baskerville、Futura、Dogma 和 TheSansMono Condensed 字体排版。

## RESOURCES

访问 https://www.nostarch.com/Rust2018/ 获取资源、勘误表和更多信息。

### 来自 **无淀粉出版社** 的更多直截了当的图书

![](img/bbd319a26287a2bfc6b979b7d4f184a4_560_0.png)

## PYTHON 速成课，第 2 版

编程实践、基于项目的入门
by 埃里克·马蒂斯
2019 年 5 月，544 页，$39.95
ISBN 978-1-59327-928-8

![](img/bbd319a26287a2bfc6b979b7d4f184a4_560_1.png)

## 程序的秘密生活

理解计算机——编写更好的代码
by 乔纳森·E·斯坦哈特
2019 年夏季，504 页，$44.95
ISBN 978-1-59327-970-7

![](img/bbd319a26287a2bfc6b979b7d4f184a4_560_2.png)

## 优雅 JavaScript，第 3 版

编程现代介绍
by 马尔ijn·哈弗贝克
2018 年 12 月，472 页，$39.95
ISBN 978-1-59327-950-9

![](img/bbd319a26287a2bfc6b979b7d4f184a4_560_3.png)

## Linux 命令行，第 2 版

完整介绍
by 威廉·E·肖茨 Jr.
2019 年 3 月，504 页，$39.95
ISBN 978-1-59327-952-3

![](img/bbd319a26287a2bfc6b979b7d4f184a4_560_4.png)

## Python 进阶

关于部署、可扩展性、测试及更多内容的黑带建议
by 朱利安·当朱
2018 年 12 月，300 页，$34.95
ISBN 978-1-59327-878-6

![](img/bbd319a26287a2bfc6b979b7d4f184a4_560_5.png)

## C++ 速成课

快节奏介绍
by 乔什·洛斯皮诺
2019 年夏季，784 页，$59.95
ISBN 978-1-59327-888-5

**电话：**
1.800.420.7240 或
1.415.863.9900
**电子邮件：**
SALES@NOSTARCH.COM
**网站：**
WWW.NOSTARCH.COM

## Rust 编程官方指南

## 涵盖 Rust 2018 版

![](img/bbd319a26287a2bfc6b979b7d4f184a4_561_0.png)

《Rust 编程语言》是 Rust 的官方图书：Rust 是一种开源系统编程语言，可帮助你编写更快、更可靠的软件。Rust 将对低级细节（例如内存使用）的控制与高级易用性相结合，消除了传统上与低级语言相关的麻烦。

《Rust 编程语言》的作者，两位 Rust 核心团队成员，分享他们的知识和经验，向你展示如何充分利用 Rust 的功能——从安装到创建健壮且可扩展的程序。你将从创建函数、选择数据类型和绑定变量等基础知识开始，然后继续学习更高级的概念，例如：

- 所有权和借用、生命周期和特性
- 使用 Rust 的内存安全保证来构建快速、安全的程序
- 测试、错误处理和有效的重构
- 泛型、智能指针、多线程、特性对象和高级模式匹配

- 使用 Cargo（Rust 的内置包管理器）来构建、测试和记录你的代码并管理依赖项
- 如何最好地使用 Rust 的高级编译器，配合编译器引导的编程技术

你将在全书中找到大量代码示例，以及三个专门用于构建完整项目以测试你所学内容的章节：一个数字猜谜游戏、一个 Rust 命令行工具实现和一个多线程服务器。

**本版新增内容：** 关于 Rust 宏的扩展章节、关于模块的扩展章节，以及关于 Rust 开发工具和版本的附录

## 关于作者

**史蒂夫·克拉布尼克** 领导 Rust 文档团队，是 Rust 的核心开发者之一。他是一位经常演讲的开源贡献者，产出丰富，此前曾参与 Ruby 和 Ruby on Rails 等项目。

**卡罗尔·尼科尔斯** 是 Rust 核心团队成员，Integer 32, LLC 联合创始人，以及 Rust Belt Rust Conference 组织者。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_561_1.png)

极客娱乐之精选™
www.nostarch.com

$39.95（$53.95 加元）

ISBN: 978-1-7185-0044-0
53995
9 781718 500440

由企鹅随机房发行

