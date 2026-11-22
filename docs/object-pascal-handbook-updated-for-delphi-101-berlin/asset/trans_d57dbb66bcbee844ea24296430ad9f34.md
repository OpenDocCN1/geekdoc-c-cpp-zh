
再说一次，有大量现成可用的 RTL 函数、类型、记录、接口和类，供你探索，以发挥 Object Pascal 的强大功能。请花时间浏览系统文档以了解更多信息。

## 结束语

本章的结束标志着本书的结束，仅剩下以下三个附录。这是我第一本专门聚焦于 Object Pascal 语言的书籍，我会尽力保持对其进行更新，并长期维护本书文本和示例。再次请参阅 简介 以获取最新的书籍源代码，并访问本书网站以获取未来的信息和更新。

我希望阅读本书的过程能让你感到愉快，就像我撰写本书以及在过去20年里撰写关于 Object Pascal 的内容一样让我喜爱。

## 结束。

本书的最后一部分包含几个附录，它们专注于值得考虑但超出正文流程的特定侧面问题。其中包括 Pascal 和 Object Pascal 语言的简史以及一个术语表。

## 附录摘要

- 附录 A：Object Pascal 的演变
- 附录 B：术语表
- 附录 C：索引

## 附录 A：Object Pascal 的演变

Object Pascal 是一门为当今不断扩展的计算设备范围而构建的语言，从智能手机和平板电脑到桌面机和服务器。它并非凭空出现。它在坚实的基础上经过精心设计，成为现代程序员的首选工具。它在编程速度与生成程序的运行速度、语法清晰度与表达能力之间提供了近乎理想的平衡。

Object Pascal 所建立的坚实基础是 Pascal 系列编程语言。就像 Go 语言或 Apple 的 Objective-C 语言根植于 C 语言一样，Object Pascal 根植于 Pascal。毫无疑问，你从名称中就能猜到这一点。

本简短附录包括该语言家族及其周围实际工具的简史，涵盖 Pascal、Turbo Pascal、Delphi 的 Pascal 和 Object Pascal。虽然学习语言并不一定需要阅读此内容，但了解语言的演变及其现状当然是值得的。

我们今天在 Embarcadero 开发工具中使用的 Object Pascal 编程语言，诞生于 1995 年，当时 Borland 推出了 Delphi，那是其新的可视化开发环境。第一个 Object Pascal 语言是从 Turbo Pascal 产品中已使用的语言扩展而来的，该语言通常被称为 Turbo Pascal。Borland 并未发明 Pascal，它只是帮助使其非常流行，并扩展其基础，以克服与 C 语言相比的一些局限性。

以下各节将介绍该语言从 Wirth 的 Pascal 到最新的基于 LLVM 的面向 ARM 芯片和移动设备的 Delphi Object Pascal 编译器的历史。

### Wirth 的 Pascal

Pascal 语言最初由瑞士苏黎世理工学院教授 Niklaus Wirth 于 1971 年设计。Wirth 最完整的传记可在 http://www.cs.inf.ethz.ch/~wirth 查阅。

Pascal 最初被设计为 Algol 语言的简化版本，用于教育目的。Algol 本身创建于 1960 年。当 Pascal 发明时，存在许多编程语言，但只有少数几种被广泛使用：FORTRAN、汇编语言、COBOL 和 BASIC。这种新语言的核心思想是秩序，通过强大的数据类型概念、变量声明和结构化程序控制来管理。该语言也被设计为教学工具，即使用最佳实践来教授编程。

不用说，Wirth 的 Pascal 的核心原则对所有编程语言的历史产生了巨大影响，远远超出了那些仍基于 Pascal 语法的语言。至于教学语言，学校和大学往往遵循其他标准（例如就业需求或工具供应商的捐赠），而不是考察哪种语言更有助于学习编程的关键概念。但那是另一个故事了。

### Turbo Pascal

Borland 世界闻名的 Pascal 编译器名为 Turbo Pascal，于 1983 年推出，实现了 Jensen 和 Wirth 所著的《Pascal 用户手册与报告》。Turbo Pascal 编译器有史以来一直是最畅销的编译器系列之一，并因其简洁与强大的平衡，使该语言在 PC 平台上特别流行。其原始作者是 Anders Hejlsberg，后来成为微软 C# 语言之父。

Turbo Pascal 引入了一个集成开发环境（IDE），你可以在其中编辑代码（在一个与 WordStar 兼容的编辑器中）、运行编译器、查看错误，并跳回包含这些错误的行。现在听起来似乎微不足道，但以前你必须退出编辑器，返回 DOS；运行命令行编译器，记下错误行，打开编辑器并跳转到错误行。

此外，Borland 以 49 美元的价格出售 Turbo Pascal，而微软的 Pascal 编译器售价几百美元。Turbo Pascal 多年的成功促使微软最终放弃了其 Pascal 编译器产品。

你实际上可以从 Embarcadero 开发者网络的博物馆部分下载 Borland Turbo Pascal 原始版本的副本：

```
http://edn.embarcadero.com/museum
```

> 注释
> 在最初的 Pascal 语言之后，Niklaus Wirth 设计了 Modula-2 语言，这是 Pascal 语法的一种扩展，如今几乎被遗忘，它引入了一种模块化概念，与早期 Turbo Pascal 和当今 Object Pascal 中的单元概念非常相似。
> 
> Modula-2 的进一步扩展是 Modula-3，它具有与 Object Pascal 类似的面向对象特性。Modula-3 的使用甚至比 Modula-2 还要少，大多数商业 Pascal 语言开发转向 Borland 和 Apple 编译器，直到 Apple 放弃 Object Pascal 转而采用 Objective-C，使 Borland 几乎垄断了该语言。

### Delphi Object Pascal 的早期

在 Turbo 和 Borland Pascal 编译器的 9 个版本之后，这些版本逐渐将语言扩展到面向对象编程（OOP）领域，Borland 于 1995 年发布了 Delphi，将 Pascal 转变为可视化编程语言。Delphi 以多种方式扩展了 Pascal 语言，包括许多面向对象扩展，这些扩展与其他 Object Pascal 变体不同，包括 Borland Pascal with Objects 编译器中的那些（Turbo Pascal 的最后一个版本）。

> **注释** 1995 年对编程语言来说确实是一个特殊的年份，因为它见证了 Delphi Object Pascal、Java、JavaScript 和 PHP 的首次亮相。这些是当今仍在使用的一些最流行的编程语言。事实上，其他大多数流行编程语言（C、C++、Objective-C 和 COBOL）都要古老得多，而唯一较新的流行语言是 C#。有关编程语言的历史，你可以查看 http://en.wikipedia.org/wiki/History_of_programming_languages。

随着 Delphi 2 的发布，Borland 将 Pascal 编译器带入 32 位世界，实际上对其进行了重新设计，以提供与 C++ 编译器共用的代码生成器。这将许多以前仅在 C/C++ 编译器中发现的优化带到了 Pascal 语言。在 Delphi 3 中，Borland 向语言添加了接口的概念，使类及其关系的表达能力跨上了新台阶。

随着 Delphi 7 版本的发布，Borland 正式开始将 Object Pascal 语言称为 Delphi 语言，但当时语言本身并未真正发生变化。当时 Borland 还创建了 Kylix，一个面向 Linux 的 Delphi 版本，后来又为 Microsoft .NET 框架创建了一个 Delphi 编译器（该产品是 Delphi 8）。这两个项目后来都被放弃了，但 Delphi 8（于 2003 年底发布）标志着语言的一组非常广泛的变更，这些变更后来被采用在 Win32 Delphi 编译器和所有后续编译器中。

### Object Pascal 从 CodeGear 到 Embarcadero

由于 Borland 对其开发工具投资持犹豫态度，后来的版本（如 Delphi 2007）由 CodeGear 制作，CodeGear 是该母公司的子公司。该子公司（或业务单元）后来被出售给 Embarcadero Technologies，即 Delphi 和 C++Builder 产品线（包括组合的 RAD Studio 产品）的当前所有者。在那次发布之后，该公司重新专注于发展和扩展 Object Pascal 语言，添加了长期期待的特性，如 Unicode 支持（在 Delphi 2009 中）、泛型、匿名方法或闭包、扩展运行时类型信息或反射，以及许多其他重要的语言特性（主要在本书第三部分中介绍）。

同时，除了 Win32 编译器，该公司还推出了 Win64 编译器（在 Delphi XE2 中）和 Mac OS X 编译器，在早期尝试在 Linux 上使用短命的 Kylix 产品之后，重新回归多平台策略。然而，这次的想法是拥有一个单一的 Windows 开发环境并交叉编译到其他平台。Mac 支持只是
