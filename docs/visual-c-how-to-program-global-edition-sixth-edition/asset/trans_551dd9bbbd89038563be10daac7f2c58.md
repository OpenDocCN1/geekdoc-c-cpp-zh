

## 函数式编程

使用函数式编程，你指定在任务中想要完成什么，而不是如何完成它。例如，使用 Microsoft 的 LINQ——我们在第 9 章介绍，并在许多后续章节中使用——你可以说：“这里有一组数字，给我它们元素的总和。”你不需要指定遍历元素并一次将它们加到运行总数中的机制——LINQ 会为你处理所有这些。函数式编程加速应用程序开发并减少错误。我们将在第 21 章更深入地探讨函数式编程。

### 1.8.5 国际标准

C# 已通过 ECMA International 标准化：

```
http://www.ecma-international.org
```

这使得除了 Microsoft 的 Visual C# 之外，还可以有该语言的其他实现。在撰写本文时，C# 标准文档——ECMA-334——仍在为 C# 6 进行更新。有关 ECMA-334 的信息，请访问

```
http://www.ecma-international.org/publications/standards/Ecma-334.htm
```

访问 Microsoft 下载中心，查找 Microsoft C# 6 规范的最新版本、其他文档和软件下载。

### 1.8.6 非 Windows 平台上的 C#

虽然 C# 最初由 Microsoft 为 Windows 平台开发，但该语言可以通过 Mono 项目和 .NET Core 在其他平台上使用——两者均由 .NET Foundation 管理

```
http://www.dotnetfoundation.org/
```

有关更多信息，请参见前言之后的“开始之前”部分。

### 1.8.7 互联网和 Web 编程

当今的应用程序可以编写为旨在在世界各地的计算机之间进行通信。正如你将看到的，这是 Microsoft .NET 策略的重点。在在线章节中，你将使用 C# 和 Microsoft 的 ASP.NET 技术构建基于 Web 的应用程序。

### 1.8.8 使用 async 和 await 进行异步编程

在当今的大多数编程中，程序中的每个任务必须先执行完毕，下一个任务才能开始。这称为同步编程，也是本书大部分内容所采用的风格。C# 还允许异步编程，其中多个任务可以同时执行。异步编程可以帮助你使应用程序对用户交互（如鼠标单击和按键）更加响应，还有许多其他用途。

早期版本的 Visual C# 中的异步编程既困难又容易出错。C# 的 async 和 await 功能通过使编译器能够向开发者隐藏大部分相关复杂性，简化了异步编程。在第 23 章，我们将介绍使用 async 和 await 进行异步编程。

### 1.8.9 其他关键编程语言

图 1.6 对几种流行的编程语言进行了简要说明。

| Programming language | Description |
|---|---|
| Ada | Ada 基于 Pascal，在 1970 年代和 1980 年代初在美国国防部（DOD）的赞助下开发。DOD 希望有一种能满足其大部分需求的单一语言。这种基于 Pascal 的语言以诗人拜伦勋爵的女儿 Ada Lovelace 女士命名。她被认为在 19 世纪初编写了世界上第一个计算机程序（用于查尔斯·巴贝奇设计的分析机机械计算设备）。Ada 还支持面向对象编程。 |
| Basic | Basic 于 1960 年代在达特茅斯学院开发，旨在让新手熟悉编程技术。其许多最新版本都是面向对象的。 |
| C | C 由 Dennis Ritchie 在 1970 年代初于贝尔实验室开发。它最初广为人知是作为 UNIX 操作系统的开发语言。今天，大多数通用操作系统的代码是用 C 或 C++ 编写的。 |
| C++ | C++ 基于 C，由 Bjarne Stroustrup 在 1980 年代初于贝尔实验室开发。C++ 提供了几种“美化” C 语言的功能，但更重要的是，它提供了面向对象编程的功能。 |
| COBOL | COBOL（公共商业导向语言）于 1950 年代末由计算机制造商、美国政府和工业计算机用户开发，基于 Grace Hopper 开发的语言，Grace Hopper 是一名职业美国海军军官和计算机科学家。COBOL 仍广泛用于需要精确高效处理大量数据的商业应用。其最新版本支持面向对象编程。 |
| Fortran | Fortran（公式翻译器）由 IBM 公司在 1950 年代中期开发，用于需要复杂数学计算的科学和工程应用。它仍被广泛使用，其最新版本支持面向对象编程。 |
| Java | Sun Microsystems 于 1991 年资助了由 James Gosling 领导的一项内部企业研究项目，从而产生了基于 C++ 的面向对象编程语言 Java。Java 的一个关键目标是使开发者能够编写可在各种计算机系统和计算机控制设备上运行的程序。这有时被称为“一次编写，到处运行”。Java 用于开发大规模企业应用程序、增强 Web 服务器（即我们在 Web 浏览器中看到的内容提供计算机）的功能、为消费设备（例如智能手机、平板电脑、电视机顶盒、家电、汽车等）提供应用程序，以及许多其他用途。Java 也是开发 Android 智能手机和平板电脑应用程序的关键语言。 |
| Objective-C | Objective-C 是一种基于 C 的面向对象语言。它在 1980 年代初开发，后来被 NeXT 收购，而 NeXT 随后又被 Apple 收购。它成为 OS X 操作系统和所有 iOS 设备（如 iPod、iPhone 和 iPad）的关键编程语言。 |
| JavaScript | JavaScript 是使用最广泛的脚本语言。它主要用于为网页添加可编程性——例如，动画和与用户的交互。所有主要 Web 浏览器都支持它。 |
| Pascal | 20 世纪 60 年代的研究催生了结构化编程——一种编写比以前技术产生的程序更清晰、更易于测试和调试以及更易于修改的程序的有纪律的方法。由 Niklaus Wirth 教授于 1971 年开发的 Pascal 语言源于这项研究。它在几十年里一直是教授结构化编程的热门语言。 |
| PHP | PHP 是一种面向对象、开源的“脚本”语言，由开发者社区支持，并被众多网站使用。PHP 与平台无关——所有主要 UNIX、Linux、Mac 和 Windows 操作系统都有其实现。 |
| Python | Python 是另一种面向对象的脚本语言，于 1991 年公开发布。由阿姆斯特丹国家数学与计算机科学研究所（CWI）的 Guido van Rossum 开发，Python 大量借鉴了 Modula-3——一种系统编程语言。Python 是“可扩展的”——它可以通过类和编程接口进行扩展。 |
| Swift | Swift 于 2014 年推出，是 Apple 开发 iOS 和 OS X 应用程序（应用）的未来编程语言。Swift 是一种当代语言，包含 Objective-C、Java、C#、Ruby、Python 等语言中流行的编程语言特性。2015 年，Apple 发布了带有新功能和更新功能的 Swift 2。根据 Tiobe 指数，Swift 已成为最流行的编程语言之一。Swift 现在是开源的，因此也可以在非 Apple 平台上使用。 |
| Ruby on Rails | Ruby——由 Yukihiro Matsumoto 在 1990 年代中期创建——是一种开源的面向对象编程语言，具有类似于 Python 的简单语法。Ruby on Rails 将脚本语言 Ruby 与由 37signals 公司开发的 Rails Web 应用程序框架相结合。他们的书《Getting Real》（可免费获取，网址为 http://gettingreal.37signals.com/toc.php）是 Web 开发者的必读书籍。许多 Ruby on Rails 开发者报告称，在开发数据库密集型 Web 应用程序时，其生产率优于其他语言。 |
| Scala | Scala（http://www.scala-lang.org/what-is-scala.html）——即“可扩展语言”的缩写——由瑞士洛桑联邦理工学院（EPFL）教授 Martin Odersky 设计。Scala 于 2003 年发布，同时使用面向对象编程和函数式编程范式，并旨在与 Java 集成。使用 Scala 编程可以显著减少应用程序中的代码量。 |
| Visual Basic | Microsoft 的 Visual Basic 语言于 1990 年代初推出，旨在简化 Microsoft Windows 应用程序的开发。其最新版本支持面向对象编程。 |

