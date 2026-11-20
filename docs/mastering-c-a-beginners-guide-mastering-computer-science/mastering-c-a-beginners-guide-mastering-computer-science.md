# C# 初学者指南 (计算机科学精通)








# 关于编辑

**苏菲扬·本·乌扎尔** 是一位作家、程序员和企业家，在行业内拥有十余年经验。他过去撰写过多本书籍，涵盖从历史到计算机/IT 等多样化主题。

苏菲扬是 Parakoz 的总监，这是一家专注于教育科技解决方案的跨国 IT 公司。他还运营着 Zebra Academy，这是一个专注于 STEM 领域的在线学习和教学垂直平台。

苏菲扬精通多种技术，例如 JavaScript、Dart、WordPress、Drupal、Linux 和 Python。他持有多个学位，包括管理、IT、文学和政治科学学位。

苏菲扬是一名数字游民，将时间分配在四个国家之间。他曾在世界各地的大学和教育机构生活和任教。苏菲扬对技术、政治、文学、历史和体育浓厚兴趣，在空闲时间，他喜欢向年轻学生教授编程和英语。

了解更多，请访问 sufyanism.com。

![](img/6b4a11430094ffae479912974fe57937_18_0.png)


# 精通 C# 编程语言——初学者指南

## 本章内容

- C# 是什么？
- C# 基础简介
- C# 的演进

在这个数字化转型飞速发展的世界里，几乎人人都能接触到互联网和智能手机。互联网的使用主要是浏览网站和各种移动应用。有趣的是，你可能数不清自己每天使用多少个应用。无论是像 Twitter 这样最普遍使用的微博客应用，像 Netflix 这样的流媒体服务，还是像 WhatsApp 这样的消息应用，编程始终是一切的基础。今天，互联网上拥有超过 17 亿个网站，它们都由某种编程语言驱动。随着系统和应用的变化，编程在工业界和研究领域持续演进。编程是创建软件、应用程序和网站的过程。它是一种人工语言，可用于控制机器（尤其是计算机或手机等设备）的行为。我们已经知道，计算机或任何其他类似技术无法自行思考；它们需要用户提供一组有序的指令才知道该做什么。因此，编程就派上用场了。它用于促进关于组织和处理信息的沟通，并精确表达算法。其语言与大多数其他形式的人类表达截然不同，因为它们需要更高的精确性和完整性。

这种语言被称为“代码”。你在计算机和互联网上使用的大多数资源都是用代码制作的。学习这种编程很简单。你只需要有一些想法和合适的工具。编写应用程序包括拍照、设计应用、测试和发布。开发应用程序再没有比今天更理想的时机了。令人惊讶的是，一旦你的应用登上 Google Play 和 App Store，你就会拥有一个巨大的市场。如果你是移动应用开发领域的新手，但热切希望以某种方式亲自参与其中，那么这本书是一本详细指南，将帮助学习者入门 C# 编程。它首先介绍基础知识，然后转向实践练习，帮助读者快速获得所需知识。

## C# 编程语言简介

C# 是一种由 Microsoft 创建、运行于 .NET Framework 的通用、高级面向对象编程语言，读作 "C sharp"。C# 源自 C 语言家族，与 C++ 和 Java 等其他流行语言相近。第一个版本于 2002 年发布。最新版本 C# 8 于 2019 年 9 月发布。C# 被 ECMA 和 ISO 承认为标准。C# 专为公共语言基础结构（CLI）设计。它是描述可执行代码及其运行环境的标准。C# 最初被称为类 C 面向对象语言（COOL），但后来更名以避免商标问题。由于 C# 是在 Microsoft 的 .NET Framework 计划内形成的，它提供了各种集成开发环境（IDE）来流畅运行 C# 程序。

虽然各种程序员都能更好地使用 C#，但该语言的大部分用户群由偏爱 Microsoft 平台的人组成。

### C# 是什么

C#（读作 "C-sharp"）是一种来自 Microsoft 的基于对象的编程语言，重点在于将 C++ 的计算能力与 Visual Basic 的编程便捷性相结合。C# 基于 C++，并包含与 Java 类似的特性。它是 C 和 C++ 的结合体。C# 通常用于后端服务、Windows 应用程序、网站开发和游戏开发。

C# 旨在与 Microsoft 的 .NET 平台协同工作。Microsoft 的主要目标是促进通过 Web 交换信息和服务，并让开发者构建高度可移植的应用程序。C# 通过使用可扩展标记语言（XML）和简单对象访问协议（SOAP）来简化编程，这允许访问编程对象或方法，而无需程序员为每个步骤编写额外代码。这非常有趣。你知道吗？程序员可以在现有代码基础上构建，而不是反复重复代码。预计 C# 将使推出新产品和服务更快、成本更低。C# 程序在 .NET 和名为公共语言运行时（CLR）的虚拟执行系统上运行，并包含许多类库。CLR 是 Microsoft 对 CLI（国际标准）的实现。CLI 是创建执行和开发环境的基础，使语言和库能够持续协同工作。

用 C# 编写的源代码被编译为符合 CLI 规范的中间语言（IL）。IL 代码及其资源（如位图和字符串）保存在程序集中，通常以 .dll 结尾。程序集包含一个清单，提供有关程序集类型、版本和区域性的信息。





当 C# 程序执行时，程序集被加载到 CLR 中。CLR 执行即时（JIT）编译，将 IL 代码转换为本机机器指令。CLR 提供与自动垃圾回收、异常处理和资源管理相关的其他服务。由 CLR 执行的代码有时被称为“托管代码”，与“非托管代码”相比，后者被编译为选择特定平台的本机机器语言。

语言互操作性是 .NET 的一项关键功能。C# 编译器生成的 IL 代码符合公共类型规范（CTS）。从 C# 生成的 IL 代码可以轻松与 F#、Visual Basic、C++ 的 .NET 版本或其他 20 多种符合 CTS 的语言生成的代码进行交互。单个程序集可以包含用不同 .NET 语言编写的不同模块，并且类型可以相互引用，仿佛它们是用同一种独特语言编写的。

除了运行时服务，.NET 还包含全面的库。这些库支持多种不同类型的工作负载。它们被组织为命名空间，为从文件输入和输出到字符串操作再到 XML 解析、Web 应用程序框架和 Windows Forms 控件等各种功能提供了广泛的支持。典型的 C# 应用程序大量使用 .NET 类库来处理日常的“管道”工作。

### 为什么 C# 很重要

作为初学者，学习 C# 非常简单；要了解 C#，你至少应该对编写代码有基本概念，即使你尚未构建第一个应用程序或程序。与更复杂的语言相比，C# 的学习曲线相对较低。

C# 是具有中级到高级编码经验的开发人员的绝佳选择。虽然专家承认该语言具有合理的复杂性，但他们同意它相对容易掌握和精通。一旦你接触 C# 并花时间熟练掌握它，你就可以期望从业余爱好者快速成长为专家。

这是因为 C# 是一种一流语言，这意味着它相对容易理解和编写，使其成为初学者的绝佳选择和专家的便捷选项。除了可读性，C# 还可以自动化那些需要花费大量时间才能取得微小成果的复杂任务。

这种编程语言也是静态类型的，这意味着错误在应用程序上线之前就被识别出来。这使得检测技术栈中的微小缺陷变得简单，而这些缺陷否则几乎是不可能的。

### C# 的历史

2000 年，Microsoft 宣布其初始版本的 C# 作为 .NET Framework 的一部分。VB.NET 也是一种替代方案，但 VB.NET 坚持使用标准 Microsoft Visual Basic 语法，而 C# 则接近 Java，这是一种 C 风格的语言。最初赋予 C# 的名称是“Cool”。Microsoft 意识到自己正在使用一种非常接近 C++ 的语言，因此他们希望说明其新语言比 C++ 高一个层次。C# 是 Microsoft 开发的市场上一种新推出的语言。最初，Microsoft 推进并部署了 Active Server Pages (ASP) 语言。这种语言现在被称为 Classic ASP，其支持已被停止。ASP 允许程序员生成类似 VB 的脚本来增强动态网页。此类网页在运行 Windows 的旧版 Internet Information Services (IIS) 服务器上运行。一些 Linux 提供商也支持 Classic ASP，但它通常是一种非标准的创建网页的方式。在 20 世纪 90 年代末，Microsoft 决定开发一种与 Java 竞争激烈的语言。在此期间，Java 是最常见的语言，其受欢迎程度正在上升。Classic ASP 有其地位，但创建产品所需的软件是付费应用程序。Java 用于开发 Web 应用程序，并且受到理解 C 和 C++ 的开发人员的青睐。他们没有将新语言标记为 C++，而是决定使用 C# 名称（读作 C sharp），这暗示了音乐记谱法中表示音符音调应更高的含义。C# 团队继续创新并添加新的特定功能。

本章介绍了 C# 语言重要版本的历史，因为它们精心专注于显著创新和添加惊艳的功能。

- C# 版本 1.0
- C# 版本 1.2
- C# 版本 2.0
- C# 版本 3.0
- C# 版本 4.0
- C# 版本 5.0
- C# 版本 6.0
- C# 版本 7.0
- C# 版本 7.1
- C# 版本 7.2
- C# 版本 7.3
- C# 版本 8.0
- C# 版本 9.0

### C# 版本 1.0

Microsoft 随 Visual Studio 2002 发布了第一个版本的 C#。此版本引入了托管代码的使用。C# 1.0 是开发人员采用来构建 .NET 应用程序的第一种语言。

C# 1.0 的重要功能包括：

- 类
- 结构体
- 接口
- 事件
- 属性
- 委托

### C# 版本 1.2

此版本随 Visual Studio .NET 2003 推出。它主要包含对语言的一些小增强。最重要的是，为每个循环生成的代码会在 IEnumerator 实现 IDisposable 时对 IEnumerator 调用 Dispose。

### C# 版本 2.0

随 Visual Studio 2005（以前代号 Whidbey），C# 带着一些创新回归。C# 语言已成功更新至 2.0 版本，并附带多种语言扩展。除了泛型类型，C# 语言还引入了其他令人兴奋的功能，例如迭代器、分部类、匿名方法、分部类型和可空值类型。

其他 C# 2.0 功能本质上为现有功能添加了功能：

- Getter/setter 独立可访问性
- 方法组转换（委托）
- 静态类
- 委托推断

虽然 C# 最初可能是一种面向对象的语言，但 C# 2.0 版本迅速改变了这一状况。一旦他们对它们拥有完全控制权，他们就着手解决一些复杂的开发人员痛点。并且他们甚至以重大方式解决了这些问题。

### C# 版本 3.0

C# 3.0 版作为 .NET 3.5 版的一部分发布。此版本明确添加的许多功能都支持语言集成查询 (LINQ)。

### 添加的功能列表

- LINQ
- Lambda 表达式
- 扩展方法
- 匿名类型
- 隐式类型变量
- 对象和集合初始化器
- 自动实现的属性
- 表达式树

回顾起来，上述许多功能似乎既不可避免又密不可分。它们都在战略上完美契合。普遍认为，该 C# 版本的杀手级功能是查询表达式，也广为人知的是语言集成查询 (LINQ)。

更细致的观点将表达式树、Lambda 表达式和匿名类型视为 LINQ 的基础。但是，无论哪种情况，C# 3.0 都引入了一个令人惊叹的概念。C# 3.0 已经开始为将 C# 转变为混合 OO/函数式语言奠定基础。重要的是，你现在可以编写 SQL 风格的声明性查询来对集合执行操作，等等。

### C# 版本 4.0

Microsoft 于 2010 年 4 月随 Visual Studio 2010 推出了此版本的 C#。Mono C# 编译器在 2010 年 10 月随 Mono 2.8 的发布完全支持了新版本。下一个版本确实引入了一些有趣的新功能：

- 动态绑定
- 命名/可选参数
- 泛型协变和逆变
- 嵌入互操作类型

C# 语言的新版本引入了一种新的动态类型。一旦变量被声明为 dynamic 类型，对这些值的操作不会在编译时执行或验证，而是完全在运行时发生。这也称为鸭子类型。

嵌入互操作类型减轻了为应用程序创建 COM 互操作程序集的部署痛苦。泛型协变和逆变为你提供了更强大的泛型使用能力，但它们有点学术化，可能最受框架和库作者的赞赏。命名和可选参数让你消除许多方法重载并提供便利。但这些功能中没有哪一个能够精确地改变编程范式。

### C# 版本 5.0

C# 5.0 版随 Visual Studio 2012 发布，是该语言的一个专注版本。该版本几乎所有的努力都投入到了另一种颠覆性的语言概念中：用于异步编程的 async 和 await 模型。以下是重要功能列表：

- 异步方法
- 调用方信息特性



Async 功能建立了两个关键字，async 和 await，它允许你像编写同步代码一样更快速、更直观地编写异步代码。在 C# 5.0 之前，编写异步代码时，你必须定义回调（也称为 continuation）来捕获异步进程完成后发生的情况。这会使你的代码以及异常处理等另一项常规任务变得复杂。调用方信息可以帮助你进行跟踪、调试和创建诊断工具。它将帮助你避免重复代码，这些代码通常在许多方法中为相同目的被调用，例如日志记录和跟踪。

### C# 6.0 版本

在 3.0 和 5.0 版本中，C# 在面向对象语言中增加了重要且出色的新功能。随 Visual Studio 2015 发布的独特 6.0 版本，不再专注于单一的主导性杀手级功能，而是发布了更多次要功能，使 C# 编程更加高效。C# 6.0 版本包含许多将提高开发人员生产力的基本元素。其中一些如下：

- 使用 static。
- 异常筛选器。
- 自动属性初始化器。
- 表达式主体成员。
- 空传播器。
- 字符串插值。

- 运算符名称。
- 索引初始化器。
- catch/finally 块中的 await。
- 仅 getter 属性的默认值。

这些功能各自都颇具趣味。但如果将它们全部放在一起审视，你会发现一个有趣的模式。在此版本中，C# 消除了语言样板代码，使代码更加简洁易读。因此，对于简洁简单代码的爱好者来说，这个语言版本是一次巨大的胜利。

### C# 7.0 版本

随 Visual Studio 2017（2017 年 3 月 7 日）发布，我们获得了 C# 的一个新版本——C# 7.0。有许多令人兴奋的新功能，它们很好地建立在现有功能之上。

以下是 C# 中新功能的概述：

- Out 变量。
- 模式匹配。
- 元组。
- 解构。
- 弃元。
- 局部函数。
- 二进制字面量。
- 数字分隔符。

所有这些功能都为开发人员提供了非凡的新功能，并有机会编写比以往更整洁的代码。一个亮点是压缩与 out 关键字一起使用的变量声明，并通过元组允许多个返回值。

但是 C# 正在被应用到越来越广泛的领域。.NET Core 现在面向任何操作系统，并将目光坚定地投向云和可移植性。这些新功能确实占据了语言设计师的思考和时间，并催生出新功能。

### C# 7.1 版本

C# 7.1 于 2017 年 8 月作为 Visual Studio 2017 的 15.3 更新的一部分发布。C# 7.1 中最显著的新功能是能够拥有 async Main 方法。从 C# 7.0 开始，我们开始看到 C# 的点版本发布，起始于 7.1 版本。这标志着 C# 发布频率的提高。此版本的新语言功能如下：

- async Main 方法，
- 默认字面量表达式，
- 推断的元组元素名称，以及
- 泛型类型参数上的模式匹配。

C# 7.1 还添加了语言版本选择配置元素，以及新的编译器行为。

### C# 7.2 版本

C# 7.2 为 C# 添加了更多次要语言功能。这些功能包括：

- 添加允许开发人员编写安全、高效代码的代码增强功能，
- 参数上的 in 修饰符，
- 方法返回上的 ref 只读修饰符，
- 只读 struct 声明，
- ref struct 声明，
- 非尾随命名参数，
- 数字字面量中的前导下划线，
- private protected 访问修饰符，以及
- 条件 ref 表达式。

### C# 7.3 版本

C# 7 的点版本使开发人员能够更早而非更晚地接触到新语言功能。C# 7.3 的发布有两个主要主题。一个主题允许安全代码执行不安全代码，另一个主题对现有功能提供了额外改进。

从更高性能、安全代码的角度来看，我们看到了：

- 无需固定即可访问字段；
- 重新分配 ref 局部变量；
- 在 stackalloc 数组上，使用初始化器；
- Fix 语句可用于支持模式的任何类型；以及
- 其他泛型约束。

### C# 8.0 版本

C# 8.0 是第一个明确面向 .NET Core 的主要 C# 版本。某些功能依赖于新的 CLR 功能，其他功能则依赖于仅在 .NET Core 中添加的库类型。C# 8.0 为 C# 语言添加了以下规范和增强功能：

- 默认接口方法。
- 可空引用类型。
- 模式匹配增强。
- 异步流/异步可释放对象。
- using 声明。
- 插值逐字字符串的增强。
- 空合并赋值。
- 静态局部函数。
- 索引和范围。
- 非托管构造类型。
- 只读成员。

可空引用类型可能是 C# 8.0 中最重要的功能。它引入了一项可配置的更改，即引用类型默认不可为 null，但可以通过可空修饰符显式允许 null。当然，新功能列表远不止于此。其他更突出的功能包括对数据和模式匹配改进的支持。后者提供了一种简洁语法，用于替代 switch 表达式（是的，表达式），以便启用条件检查来评估对象中的形状和数据，从而确定结果。此外，还有多项杂项增强功能，例如默认接口实现、using 声明、静态局部函数、索引/范围以及空合并赋值运算符。

### C# 9.0 版本

C# 9.0 随 .NET 5 发布。它是面向 .NET 5 发行版的任何程序集的默认语言版本。许多 C# 9.0 功能依赖于 .NET 5.0 库中的新功能以及作为 .NET 5.0 一部分的 .NET CLR 更新。因此，C# 9.0 仅在 .NET 5.0 上受支持。C# 9.0 专注于有助于原生云应用程序、现代软件工程实践以及更简洁易读代码的功能。

C# 9.0 为 C# 语言添加了以下功能和增强功能：

- 顶级语句。
- 记录类型。
- 仅 init 设置器。
- 模式匹配增强。
- 自然大小整数。
- 函数指针。
- 省略 localinit。
- 目标类型 new。

- 目标类型条件。
- 静态匿名方法。
- 协变返回类型。
- Lambda 弃元参数。
- 局部函数上的特性。

C# 9.0 延续了之前版本的三个主题：消除样板代码、将数据与算法分离，以及在更多位置提供更多模式。record 的引入为遵循值相等语义的引用类型提供了简洁语法。你将使用这些类型来定义通常只定义最小行为的数据容器。仅 init 设置器为记录中的非破坏性突变（使用表达式）提供了功能。C# 9.0 还添加了协变返回类型，以便派生形式可以重写虚方法并返回从基方法返回类型派生的类型。

## 了解 C# 程序的基本结构

典型的 C# 程序包括以下几个不同的部分：

- 命名空间。
- 类。
- Main 方法。
- 类中的方法。

- 类定义或类特性。
- 语句。
- 注释。

编写 C# 程序时需要牢记几点。C# 程序区分大小写，这意味着“string”不同于“String”。你在程序中编写的所有语句都应以分号结尾，即“；”，分号明确告诉程序当前语句行已结束。

### using 关键字

using 关键字主要用于处理用于执行命名空间的任何对象。它主要用于引入命名空间。因为命名空间是类的集合，每个类都有其功能，我们可以使用该关键字来实现从已导入命名空间中的各种功能。

### 命名空间

命名空间是对相似类和对象的逻辑分组。其目的是使一组多样的项目相互隔离。这允许程序员在一个命名空间中定义一个类，在另一个命名空间中定义另一个类，而不会产生任何问题。

假设我们要创建两个命名空间：“fruits”和“colors”。这两个命名空间都可以有一个“Orange”类，而不会相互干扰。命名空间是通过输入命名空间名称后跟 namespace 关键字来创建的。

例如，Namespace ConsoleApplication。





### 类

定义类类似于定义数据类型的蓝图。数据不是通过样式来描述的；相反，它被组织为一个重要的实体。

例如，如果我们有一个名为“Fruit”的类，我们可以在其中创建许多相关对象，例如芒果、苹果、葡萄等等。因此，fruit 类将包含具有不同属性的不同对象，例如颜色、气味、味道、是否可食用等。这些项目和属性中的每一个都将是类的一部分。

与上面提到的示例类似，C# 等面向对象编程语言也在内部定义了不同的属性，即字段、方法、条件、事件等。类内部的对象包括可执行操作的定义。对象是类的实例，以及作为类成员的方法或变量。总之，类使您能够通过组合不同的技术、事件和对象类型来创建唯一对象。

类通过在类名前加上关键字“class”来定义。一对花括号确定类体。

```
class program1
{
//body
of the class
}
```

### 访问修饰符

它定义了对象的可访问性，这一点非常重要。所有 C# 组件都有一个访问级别，可以使用访问修饰符来控制，以限制对类内成员对象的访问。

要定义对象的可访问性级别，必须使用 C# 语言提供的关键字之一进行声明，即 Public、Private、Protected 和 Internal。访问修饰符通过在类或方法之前使用上述关键字之一来表达。示例：

```
public class program//Set the access modifier to public.
{
}
```

### 方法

它是一组协同工作以完成任务的语句集合。每个 C# 应用程序中都会存在至少一个包含 Main 方法的类。

它包含以下定义。它以访问修饰符声明开始，然后是返回类型，之后我们定义方法名称，并在圆括号内指定参数。

```
{Access Modifiers} {return type definition}
Method Name ({parameter})
public static void Main(String[] args) {
}
```

方法定义后，可以在花括号内编写命令或语句。参数可以在方法名称后的圆括号内传递。

这些参数在使用特定参数调用方法时很有帮助。在上面的示例中，我们只传递了一个参数“args”，其参数类型为字符串数组。

### 构造函数

构造函数是独特的类方法，每当创建特定类型的实例时都会自动调用。构造函数的主要优点是它可以初始化类的私有字段。一个类可以有多个构造函数，并且不需要任何返回类型。

类中只允许有一个静态构造函数，并且不能参数化。构造函数通过使用任何访问修饰符，然后使用创建它的类名来声明。例如，构造函数定义将如下所示。

```
class program1
{
public class() //This is a constructor
}
}
```

### 数据类型

数据类型在几乎所有编程语言中都有使用。数据类型告诉编译器变量将保存什么类型的值。C# 有几种内置数据类型，例如 String、Integer、Float、Boolean 等。每种数据类型都有自己可保存值的一组定义。

数据类型用于使用数据类型关键字声明变量。

```
class program1
{
static void Main(string[] args)
{
string stringValue = "Hello";
int integerValue = 10;
float floatValue = 13.2f;
bool booleanValue = false;
}
}
```

### 花括号

它定义了程序块中任何逻辑语句的开始和结束。花括号仅限于 C# 语言，但也存在于 Java、C++ 等其他几种语言中。您可以看到我们第一个“Hello World”代码，用于将多行代码包装在一起。它为编译器标记了逻辑语句的起点和终点。

像 Namespace、Class、Method、条件语句、Loops 等任何逻辑实体都应该用花括号括起来，以标记编译器的报告开始和结束。为了更好地掌握 C# 程序的整体结构，以下是最简单的 C# 程序：

```
/* C# Program Structure - Example */
using System;
namespace HelloEveryoneApp
{
class HelloEveryoneClass
{
static void Main(string[] args)
{

/* this is first program in C#
language */
Console.WriteLine("Hello Everyone");
Console.ReadKey();
}
}
```

编译并执行上述代码后，将产生以下输出：

- Hello Everyone

以下是上述 C# 程序的解释：

- /* C# Program Structure - Example program */：C# 编译器忽略此行；这是程序中的注释。
- using System;：using 关键字将系统命名空间包含在 C# 程序中。
- namespace HelloEveryoneApp：这是命名空间声明。它只是类的集合。HelloEveryoneApp 命名空间包含名为 HelloEveryoneClass 的类——在这里，HelloEveryoneClass 类包括您的 C# 程序使用的数据和方法定义。
- static void Main(string[] args)：此行定义了 Main 方法，它是所有 C# 程序的入口点。
- /*：C# 编译器也忽略此行；这也是程序中的注释。
- Console.WriteLine("Hello Everyone")：这与 Main 方法的行为相同。在这里，WriteLine() 是 Console 类的方法，该类在系统命名空间中定义。此语句导致消息 "Hello Everyone" 显示在输出屏幕上。
- Console.ReadKey();：这是针对 VS.NET 用户的。此语句使 C# 程序等待按键，并防止在从 Visual Studio .NET 启动程序时输出屏幕突然关闭。

要使用 Visual Studio.NET (VS.NET) 编译和运行上述 C# 程序，请执行以下步骤：

- 打开 Visual Studio
- 在菜单栏上
- 选择 FILE -> NEW -> PROJECT
- 从模板中选择 visual C#
- 选择 Windows
- 选择控制台应用程序
- 为您的项目指定名称
- 单击 OK

处理完上述步骤后，您的新项目将在解决方案资源管理器中创建。现在只需在代码编辑器中编写上述代码。编写代码后，要运行 C# 程序，只需按 F5 键或单击运行按钮来执行项目。执行此操作后，将出现一个命令提示符窗口，包含一行 Hello World。

# C# 的构建块

## 本章内容

- C# 的构建块
- 了解 CLI
- 方法和运算符

我们在上一章中了解了 C# 编程的基本概念，现在我们将学习 C# 的构建块。

## 成员

类的成员分为两种类型。

1. 静态成员：静态成员属于类。
2. 实例成员：实例成员与对象（类的实例）相关联。

以下是类可以包含的成员类型的概要：

- 字段：与类相关的变量。
- 类型：由类声明的嵌套类型。
- 属性：与读取和写入类的命名属性相关的操作。
- 常量：与类关联的常量值。
- 索引器：与将类的实例像数组一样编入索引相关的操作。
- 事件：类可以创建的通知。
- 运算符：类辅助的转换和表达式运算符。
- 构造函数：初始化类实例或类本身所需的操作。
- 方法：类可以执行的操作。
- 终结器：在永久删除类实例之前采取的操作。

## 可访问性

每个类成员都有关联的可访问性，它控制可以访问该成员的程序文本区域。可能的可访问性形式有六种，可总结如下：

1. Protected：访问仅限于此类或从此类派生的类。
2. Private protected：访问仅限于同一程序集中此类或从此类型派生的类。





- 3. **Protected internal**: 访问限于此类、从此类派生的类或同一程序集中的类。

- 4. **Public**: 访问不受限制。

- 5. **Private**: 访问限于此类。

- 6. **Internal**: 访问限于当前程序集。

### Fields

字段是与类或类实例相关的变量。

使用 static 修饰符声明的字段称为静态字段。它精确地标识一个存储位置。无论创建多少个类的实例，静态字段都只有一个副本。

未使用 static 修饰符声明的字段明确定义实例字段。类的每个实例都包含该类所有实例字段的单独副本。

### Methods

方法是引入对象或类可以执行的计算或操作的成员。静态方法通过类获取，而实例方法通过类的实例获取。

方法可能包含一组参数，包括传递给方法的值或变量引用。方法有返回类型，描述方法计算并返回的值的类型。如果方法不返回值，则其返回类型为 void。

与类型一样，方法也可能有多个参数，调用方法时必须指定类型参数。与类型不同，类型参数可以从方法调用的参数中推断，无需显式给出。

方法的签名在声明方法的类中应是唯一的。方法的签名始终包括方法名称、类型参数的数量以及其参数的修饰符、数量和类型。方法的签名不包含返回类型。

### Parameters

参数通常用于将值或变量引用传递给方法。方法的参数在调用方法时从指定的参数中获取确切值。参数有四种：

- 1. 值参数。
- 2. 引用参数。
- 3. 输出参数。
- 4. 参数数组。

### Method Body and Local Variables

方法体突出显示调用方法时应执行的语句。

特定于方法调用的变量可以在方法体中声明。它们称为局部变量。局部变量声明指定变量名、类型名，以及可能的初始值。

### Static and Instance Methods

静态方法是使用 static 修饰符声明的一种方法。它只能直接访问静态成员，不能对特定实例进行操作。

实例方法是未使用 static 修饰符声明的方法。它在特定实例上运行，可以轻松访问静态成员和实例成员。调用实例方法的实例可以通过 this 访问。在静态方法中引用 this 是错误的。

### Method Overloading

由于方法重载，同一类中的各种方法可以具有相同的名称，只要它们的签名不同即可。编译器在编译重载方法的调用时使用重载解析来找到要调用的确切方法。重载解析找到适合参数的那个方法。如果找不到唯一的最佳匹配，将报告错误。

以下示例说明重载解析的实际应用。UsageExample 方法中每个调用的注释指示调用了哪个方法。

### Method Overloading Example

```
{
    static void F() => Console.
        WriteLine("F()");
    static void F(object x) => Console.
        WriteLine("F(object)");
    static void F(int x) => Console.
        WriteLine("F(int)");
    static void F(double x) => Console.
        WriteLine("F(double)");
    static void F<T>(T x) => Console.
        WriteLine("F<T>(T)");
    static void F(double x, double y) =>
        Console.WriteLine("F(double, double)");

    public static void UsageExample()
    {
        F();                    // Invokes F()
        F(1);                   // Invokes F(int)
        F(1.0);                 // Invokes F(double)
        F("abc");               // Invokes
        F<string>(string);     // Invokes F(double)
        F<object>(1);            // Invokes F(object)
        F<int>(1);               // Invokes
        F(1, 1);                 // Invokes
        F(double, double)
        }
    }
```

上述示例明确表明，通过转换相同的参数类型和类型参数，始终可以选择特定方法。

### Other Function Members

包含可执行代码的成员统称为类的函数成员。

### Constructors

C# 支持实例构造函数和静态构造函数。

- **实例构造函数：** 实现初始化类实例所需操作的成员。
- **静态构造函数：** 在首次加载类时执行初始化类本身所需操作的成员。

构造函数的声明方式类似于方法，没有返回类型，且与包含类同名。如果构造函数声明包含 static 修饰符，则声明静态构造函数。否则，声明实例构造函数。

实例构造函数可以重载，并可以具有可选参数。例如，MyList<T> 类声明一个带单个可选 int 参数的实例构造函数。实例构造函数使用 new 运算符调用。以下语句使用 MyList 类的构造函数（带和不带可选参数）分配两个 MyList<string> 实例。

```
MyList<string> list1 = new MyList<string>();
MyList<string> list2 = new MyList<string>(10);
```

实例构造函数不像其他成员那样被继承。除了类中声明的构造函数外，类中没有实例构造函数。如果类没有实例构造函数，则默认为无参数的空构造函数。

### Events

事件是允许类或对象提供通知的成员。事件的声明方式类似于字段，只是声明包含 event 关键字，且类型必须是委托类型。

### Operators

为类实例应用特定表达式运算符提供含义的成员称为运算符。一元运算符、二元运算符和转换运算符是可指定的三种运算符类型。所有运算符都应指定为 public 和 static。

### Finalizers

终结器是实现关闭类实例所需操作的类成员。通常，终结器用于释放非托管资源。终结器不能有参数，不能有可访问性修饰符，也不能被调用。例如，终结器在垃圾回收期间自动回收。

### Expressions

表达式由操作数和运算符组成。表达式的运算符指出要对操作数应用哪些操作。运算符示例包括 +、-、*、/ 和 new。操作数示例包含文本、字段、局部变量和表达式。

### Statements

程序的操作使用语句来演示。C# 支持不同种类的语句，其中几种语句是以嵌入语句定义的。

# UNDERSTANDING THE CLI

公共语言运行时 (CLR) 代码使用基于公共语言基础结构 (CLI) 的标准公共类型系统 (CTS)。CLI 是 Microsoft .NET 平台的一部分，预计将成为 ECMA 标准。CLI 包括 CTS 和公共语言规范 (CLS)。

CLI 是 Microsoft 创建的一种规范，用于说明可执行代码和运行时环境。简单来说，这使我们能够在众多机器上使用各种高级编程语言，而无需重写代码。

.NET Framework、.NET Core 和 Mono 是 CLI 的一些实现（图片）。

CLI 可分为四个主要组件。

## Common Type System

CTS 负责制定同时使用两种或多种语言的框架。它定义了在 CLR 中任何 .NET 语言的源代码中如何声明和控制类型，在此过程中字节码或可移植可执行文件转换为机器代码。它还提供面向对象编程 (OOP) 模型，从而能够执行不同的高级语言。它定义了必须遵循的指令，以便其他语言可以通信并提供原始数据类型库。





## 通用语言规范

CLS 是任何语言要被视为 .NET 兼容必须满足的一组要求。它是一组规则的集合，也是 CTS 类型的子集。消除指针和多重继承就是其示例。

## 元数据

元数据提供有关程序集中指定的所有类和类成员的信息。

## 虚拟执行系统

虚拟执行系统 (VES) 加载并运行与 CLI 兼容的程序。

CLI 的优势如下：

- 定义一致的编程模型。例如，.NET 程序在语法上与 C.NET 或 VB.NET 相似，在访问和获取数据时遵循相同的基本步骤。
- 管理员可以通过限制数据访问和确保用户真实性来定义和强化安全性。
- 实现 HTTP、传输控制协议/互联网协议 (TCP/IP)、简单对象访问协议 (SOAP) 和可扩展标记语言 (XML) 等协议，在提供技术兼容性的同时增加安全层。
- 允许用户使用元数据将应用程序的表示逻辑与业务逻辑分离，以提高可维护性和可移植性。为了说得更清楚，CLI 是一组针对虚拟操作系统 (OS) 的规范，该操作系统仅是 CLR。

## .NET 框架

.NET Framework 是面向 Windows 的托管执行环境，为其运行的应用程序提供各种服务。.NET Framework 有两种主要组件。

### CLR

它是 .NET Framework 的主要组件和虚拟机组件。.NET Framework 中的运行时环境运行代码，并通过提供远程处理、线程管理、类型安全、内存管理、健壮性等各种服务来简化开发过程。它负责控制 .NET 程序的执行，而不考虑任何 .NET 编程语言。它还对代码进行区分，即命中运行时的代码明确称为托管代码，而不切换到运行时的代码称为非托管代码。

### 框架类库 (FCL)

可重用的面向对象类库和方法等组的集合可以与 CLR 结合使用。它也称为程序集。它类似于 C/C++ 中的头文件和 Java 中的包。安装 .NET Framework 就是将 CLR 和 FCL 安装到系统中。

### 应用模型

在 .NET Framework 中创建软件应用程序的常见应用模型包含以下内容：

- ADO.NET：这始终用于创建与数据库交互的应用程序，例如 Microsoft SQL Server 和 Oracle。
- ASP.NET：此模型用于构建可在浏览器上运行的基于 Web 的应用程序。
- WinForms：此模型用于构建部署在最终用户设备上的基于窗体的应用程序。

以下是 .NET Framework 为运行中的应用程序提供的一些优势：

- 内存管理：在许多编程语言中，程序员负责分配和释放内存并管理对象生存期。CLR 在 .NET Framework 应用程序中代表应用程序提供各种服务。
- 典型的类型系统如下：在常规编程语言中，基本类型由编译器解释，这会使跨语言兼容性变得复杂。在 .NET Framework 中，基本类型由 .NET Framework 类型系统确定，并且是专门面向 .NET Framework 的所有语言通用的。
- 广泛的类库：程序员可以使用 .NET FCL 中现成可用的类型和成员库，而不是编写大量代码来处理常见的低级编程操作。
- 开发框架和技术：.NET Framework 包含用于应用程序开发特定领域的库，例如用于面向服务的应用程序的 Windows Communication Foundation、用于 Web 应用程序的 ASP.NET、用于数据访问的 ADO.NET 以及用于 Windows 桌面应用程序的 Windows Presentation Foundation。

## 公司为何使用 .NET？

语言互操作性。专门面向 .NET Framework 的语言编译器会发布一种称为公共中间语言 (CIL) 的中间代码，随后由 CLR 在运行时对其进行编译。这样一来，用一种语言编写的例程可供其他语言使用，程序员可以使用他们偏好的语言开发应用程序。

- **版本兼容性**：使用特定版本的 .NET Framework 创建的应用程序在较新版本上无需修改即可运行。
- **并行执行**：.NET Framework 允许不同版本的 CLR 存在于同一台计算机上，从而解决版本冲突。这意味着多个版本的应用程序可以简单地共存，并且应用程序可以在其开发所用的 .NET Framework 版本上运行。.NET Framework 版本组会受到并行执行的影响。
- **多目标**：通过面向 .NET Standard，开发人员构建可在该标准版本支持的多个 .NET Framework 平台上运行的类库。例如，面向 .NET Standard 2.0 的库可供面向 .NET Framework 4.6.1、.NET Core 2.0 和 UWP 10.0.16299 的程序使用。

- **可靠性**：自 2002 年发布以来，.NET 一直被用于创建和运行成千上万的应用程序。尽管创建了新的和先进的版本，但早期版本仍能提供可靠的性能。
- **可移植性**：.NET Framework 允许应用程序在任何 Windows 平台上运行。它还提供跨平台功能，让开发人员创建可以在其他操作系统上运行的程序。第三方可以使用符合规范的语言在各种平台上创建兼容的框架实现。
- **与旧系统集成**：.NET Framework 可以与 XML 等旧系统平滑集成。它可以快速编写和处理任何文件格式，使其成为一个具有多种用途的灵活系统。

## 面向用户的 .NET Framework

如果您不创建 .NET Framework 应用程序但使用它们，则无需特别了解 .NET Framework 或其运作方式。在大多数情况下，框架对用户完全透明。

如果 Windows 是您的操作系统，.NET Framework 可能已经安装在您的计算机上。不仅如此，如果您安装需要 .NET Framework 的应用程序，该应用程序的安装程序本身可能会在您的计算机上安装特定版本的框架。在某些情况下，您可能会注意到一个要求您安装 .NET Framework 的对话框。如果您刚刚尝试运行应用程序时此对话框弹出，并且您的计算机可以联网，则可以访问一个允许您安装缺失版本的 .NET Framework 的网页。

通常，出于两个原因，您不应卸载计算机上已安装的 .NET Framework 版本：

如果您使用依赖于特定版本的 .NET Framework 的应用程序，则删除该版本后，该应用程序可能会停止工作。

某些版本的 .NET Framework 是早期版本的就地更新。例如，.NET Framework 3.5 是版本 2.0 的就地更新，.NET Framework 4.8 更新了版本 4 到 4.7.2。

在 Windows 8 上，如果您选择删除 .NET Framework，请始终使用控制面板中的“程序和功能”来卸载它。切勿手动删除 .NET Framework 的某个版本。在 Windows 8 及更高版本中，.NET Framework 是操作系统组件，无法独立卸载。

多个版本的 .NET Framework 可以在单台计算机上同时共存。这意味着您不必在安装新版本之前卸载旧版本。

如果您的操作系统之前未安装该版本，请安装您的应用程序将面向的 .NET Framework 版本。新版本是 .NET Framework 4.8。它已安装在 2019 年 5 月 10 日更新及后续更新之后的 Windows 上，现在可供下载用于较早版本的 Windows 操作系统。其他 .NET Framework 包会非定期发布，这意味着它们会在常规或计划发布周期之外滚动发布。

选择并安装开发环境来开发您的应用程序，这有助于您选择的编程



语言或多种语言。Visual Studio 中用于 .NET Framework 应用的 Microsoft 集成开发环境 (IDE)。它有多个版本可供选择。OS 架构和 CPU 架构的组合称为平台。平台依赖是指编程语言代码仅在特定操作系统上运行。.NET 应用程序是平台相关的，因为 .NET 框架仅在基于 Windows 的操作系统上运行。.NET 应用程序也是平台无关的，因为 Mono 框架。使用 Mono 框架，.NET 应用程序可以在任何操作系统上运行，包括 Windows。

## 重要事项

.NET for Visual Studio 是用于设计和创建 .NET 应用程序的开发工具。要使用 Visual Studio，用户首先需要在计算机上安装 .NET 框架。

在早期的 Windows 操作系统版本（如 XP SP1、SP2 或 SP3）中，.NET 框架已集成到安装介质中。

Windows 8、8.1 或 10 未提供已安装的 .NET Framework 3.5 或更高版本。因此，必须从 Windows 安装介质或按需从 Internet 安装高于 3.5 版本的 .NET Framework，这一点至关重要。Windows Update 会建议安装 .NET 框架，该框架只能在基于 Windows 的操作系统上运行。.NET 应用程序也是平台无关的，因为 Mono 框架。通过使用 Mono 框架，.NET 应用程序可以在任何操作系统上运行，包括 Windows。

## 开发者使用 .NET 时可以使用哪些语言？

.NET Framework 是一种多语言框架，允许受支持的编程语言之间进行互操作。该框架支持以下编程语言：

- C#：这是一种高级的面向对象语言，提供垃圾回收、版本控制类型安全、可扩展性支持以及其他提高生产力的功能。它易于使用，可帮助您在开发应用时节省时间。
- F#：这是一种跨平台、开源的语言，具有出色的面向对象功能。它是 .NET 的主要函数式编程语言。
- Visual Basic：这是一种用于开发面向对象应用的简单语言。它提供类型安全，并使用简单语法。

开发者可以使用托管 C++、IronPython、Visual COBOL、IronRuby 以及 Visual Studio 语言中找到的许多其他语言来在 .NET 中编码。

要创建 .NET 应用或组件，请执行以下步骤：

- 安装将用于执行应用程序的 .NET Framework 版本。
- 选择用于构建项目的 .NET Framework 语言。C#、F#、C++、Visual Basic 和 IronRuby 均为可选项。
- 选择并安装允许构建兼容应用程序的开发环境。Microsoft Visual Studio 是 .NET Framework 的 IDE。

## .NET 中的程序集

程序集是主要的构建基块。使用 .NET Framework 的应用程序。它是 CLR 可以直接执行的编译代码。它是一组为协同工作并构建功能逻辑基础而创建的资源和类型。它可以是 DLL 或 exe，具体取决于我们选择的项目。您可以在 .NET Core 和 .NET Framework 中从一个或多个源代码文件创建程序集。在 .NET Framework 中，程序集可以包含一个或多个模块。这样可以设计大型项目，使其他开发者可以在不同的源代码文件或模块上工作，这些文件或模块被整合以构建单个程序集。程序集本质上是 .NET Framework 应用程序的构建基块。元数据使用 Microsoft 中间语言 (MSIL) 创建，并在编译期间放置在程序集清单中。元数据和 MSIL 都封装在可移植可执行 (PE) 文件中。程序集清单包含其自身的信息。此信息称为程序集清单，其中包含运行时执行所需的类型、引用、成员及所有其他数据的信息。

您创建的每个程序集都包含一个或多个程序文件和一个清单。进程程序集 (EXE) 和库程序集是两种软件文件 (DLL)。每个程序集只能有一个入口点 (DllMain、WinMain 或 Main)。

程序集分为两种类型：

- 1. 共享程序集：可在多个项目中使用的程序集称为共享程序集。这些程序集通常被安装到全局程序集缓存 (GAC) 中。在 GAC 中建立的程序集可供该计算机上的所有 .NET 应用程序使用。
- 2. 私有程序集：仅由单个应用程序使用的程序集。假设我们有一个项目，其中引用了一个 DLL，因此在开发该特定项目时，该 DLL 将被复制到我们项目的 bin 文件夹中。该 DLL 成为我们项目中的私有程序集。通常，专门用于特定项目的 DLL 是私有程序集。

卫星程序集和共享程序集是 .NET 中的其他程序集类型。

## GAC

GAC 代表全局程序集缓存，是一种通常用于存储由其他不同应用程序使用的程序集的内存。

所有安装了 CLR 的计算机都需要有 GAC，其位置对于框架版本最高为 3.5 的 .NET 应用程序可以在“C:\Windows\assembly”中查看。对于 4 和 4.5 等更高版本的框架，GAC 位于：

- "C:\Windows\Microsoft.NET\assembly\GAC_MSIL."

程序集的特性如下：

- .exe 或 .dll 文件用于实现程序集。

我们可以通过将程序集放在 GAC 中来在应用程序之间共享专门针对 .NET Framework 的库程序集。在将所有程序集插入 GAC 之前，应当具有强名称程序集。

程序集文件仅在需要时才加载到内存中。如果未使用，则不会加载。这意味着程序集是处理大型项目资源的一种高效方式。

您可以通过使用反射以编程方式获取有关程序集的信息。

您可以使用 .NET Core 中的 MetadataLoadContext 类以及 .NET Core 和 .NET Framework 中的 Assembly.ReflectionOnlyLoad 或 Assembly.ReflectionOnlyLoadFrom 方法，简单地加载程序集以对其进行监视。

## 程序集清单

每个程序集都需要一个清单程序集文件。类似于目录，程序集清单包括：

- 程序集的标识（其名称和版本）。

文件表详细说明构成程序集的所有其他文件，例如您开发的其他程序集（您的 .exe 或 .dll 文件依赖的程序集）、位图文件或 Readme 文件。

程序集引用列表本质上是所有外部依赖项的列表，例如 dll 或其他文件。程序集引用包括对全局对象和私有对象的引用。全局对象可供所有其他应用程序访问。在 .NET Core 中，全局对象与特定的 .NET Core 运行时相关联。在 .NET Framework 中，全局对象位于 GAC 中。System.IO.dll 是 GAC 中程序集的完美示例。私有对象必须位于应用程序安装目录或其下级目录中。

## 使用程序集有哪些好处？

程序集主要是为了解决版本控制、DLL 冲突以及简化部署等问题而引入的。大多数最终用户在安装新版本或现有应用程序的新应用时，都遇到过版本控制或部署问题。存在许多情况：您安装了一个新应用程序，却发现现有应用程序停止工作，系统无法从中恢复。许多开发者花费大量时间来保持注册表项的一致性以激活 COM 类。所有这些挫折都源于基于组件的应用程序中出现的版本控制问题。

## 版本控制问题

WIN32 应用程序中会出现两个版本控制问题。版本控制规则由操作系统强制执行，而不是应用程序各部分之间。新旧代码部分之间的向后兼容性是当前的版本控制方式，在大多数应用程序中几乎不可能维持。除此之外，只有一个



## DLL 冲突

应用程序的某个版本可以在计算机上的任何给定时间点被允许并执行。第二个问题是，无法在运行时保持一起创建的组件与当前存在的组之间的一致性。

## 解决方案

由于上述两个版本控制问题，DLL 冲突确实会出现。在安装新应用程序时，现有应用程序可能会中断，因为新安装的应用程序安装了一个组件或 DLL 的新版本，该版本与之前的版本不完全向后兼容。

为了解决上述问题，Microsoft 在其 Windows 2000 平台上启动了一种复杂的方法。Windows 2000 允许您将应用程序使用的 DLL 文件放置在与应用程序 exe 文件相同的目录中，以使用专为该用途设计的正确版本。除此之外，Windows 2000 锁定 System32 目录中存在的文件，以防止在安装较新应用程序时替换它们，这防止了现有应用程序使用的 DLL 被替换，从而避免了现有应用程序崩溃。

.NET 框架将程序集确立为解决版本控制问题和 DLL 冲突的完整方案的演进。程序集在其核心设计中允许开发人员指定组件之间的版本规则，提供强制执行这些规则所需的基础架构，并使不同版本的组件能够同时并排运行。

## 它是如何工作的？

您可能知道，程序集清单包含当前程序集的版本控制要求。程序集的版本以及所需程序集和组件的版本都包含在清单中。因此，当您运行应用程序时，.NET 运行时会检查应用程序的程序集清单，并执行清单中包含的程序集或组件的版本。如果您想获得版本控制的优势，必须为您的程序集提供强名称。

要在应用程序中使用程序集，必须向其添加引用。一旦引用了程序集，其命名空间中所有可访问的类型、方法、属性和其他成员都可供您的应用程序使用，就好像它们的代码是您源文件的一部分一样。

![](img/6b4a11430094ffae479912974fe57937_68_0.png)

Taylor & Francis Group
http://taylorandfrancis.com

# 数据类型和运算符

## 本章内容

- 基本数据类型
- 变量
- 常量
- 引用类型和值类型
- 数组和运算符

在上一章中，我们介绍了 C# 的构建块、.NET Framework 以及 .NET 中的程序集，现在我们将讨论数据类型和变量。用任何编程语言编写的桌面应用程序包含三个元素：数据、对数据的操作以及确定操作的逻辑。因此，操作数据（即保存和操作数据）是典型计算机程序的核心。变量存储数据，操作通过使用运算符来执行。数据类型是数据的分类，它告诉编译器或解释器程序员打算如何使用数据。数据类型代表变量能够存储的数据类型，例如整数、浮点数、字符等。

C# 中有三种数据类型。

| 类型 | 数据类型 |
| --- | --- |
| 值数据类型 | Short, int, char, float, double 等 |
| 引用数据类型 | String、类、对象和接口 |
| 指针数据类型 | 指针 |

## 值数据类型

值数据类型基于整数和浮点数。C# 语言支持有符号和无符号字面量。

C# 语言中有两种值数据类型：

- 1. 预定义数据类型：包括整数、布尔值、浮点数等值
- 2. 用户定义数据类型：由结构和枚举组成

数据类型的内存大小可能因 32 位或 64 位操作系统而异。

让我们来看看值数据类型的大小，以下是根据 32 位操作系统给出的：¹

| Char | 1 字节 | -128 到 127 |
| Signed char | 1 字节 | -128 到 127 |
| Unsigned char | 1 字节 | 0 到 127 |
| Short | 2 字节 | 2 字节 |
| Signed short | 2 字节 | -32,768 到 32,767 |
| Unsigned short | 2 字节 | 0 到 65,535 |
| Int | 4 字节 | -2,147,483,648 到 2,147,483,647 |
| Signed int | 4 字节 | -2,147,483,648 到 2,147,483,647 |
| Unsigned int | 4 字节 | 0 到 4,294,967,295 |
| Long | 8 字节 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| Signed long | 8 字节 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| Unsigned long | 8 字节 | 0 到 18,446,744,073,709,551,615 |
| Float | 4 字节 | 1.5 * 10^-45 到 3.4 * 10^38，7 位精度 |
| Double | 8 字节 | 5.0 * 10^-324 到 1.7 * 10^308，15 位精度 |
| Decimal | 16 字节 | 至少 -7.9 * 10^28 到 7.9 * 10^28，至少 28 位精度 |

## 引用数据类型

这种特定的数据类型不包含变量中存储的实际数据，但它们对变量有一定的引用。

因此，如果数据被其中一个变量编辑，下一个变量会立即返回此值的修改。

C# 语言中有两种引用数据类型：

- 1. 预定义类型：例如对象、字符串。
- 2. 用户定义类型：例如类、接口。

## 指针数据类型

C# 语言中的指针是一个变量，也称为定位器或指示器，用于指示值的地址。

## 运算符

运算符是任何编程语言的基本基础。² 因此，如果不使用运算符，C# 语言的功能是不够的。运算符让我们能够对操作数执行不同类型的操作。在 C# 中，运算符可以根据其不同功能分类：

- 算术运算符。
- 关系运算符。
- 逻辑运算符。
- 位运算符。
- 赋值运算符。
- 条件运算符

在 C# 中，运算符也可以根据操作数的数量分类：

- 1. 一元运算符：选择一个操作数来执行操作的运算符。
- 2. 二元运算符：选择两个操作数来执行操作的运算符。
- 3. 三元运算符：选择三个操作数来执行操作的运算符。

我们将在本章最后部分详细介绍不同运算符的详细信息。

## C# 中的基本数据类型

C# 语言附带一组基本数据类型。这些数据类型始终用于构建应用程序中应用的值。让我们深入了解 C# 中的基本数据类型。对于每个示例，我们将仅修改 Program.cs 文件中的主函数。

### 整数

整数数据类型始终用于操作数字。当我们说数字时，特指 20、30 或 40 等整数。此外，在 C# 中，该数据类型由 Int32 关键字标记。让我们看看如何使用此数据类型的示例。在我们的示例中，我们将详细介绍一个名为 num 的 Int32 变量

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
namespace DemoApplication
{
class Program
{
static void Main(string[] args)
{
Int32 num=30;
Console.Write(num);
Console.ReadKey();
}
}
}
```

- **代码说明：** 上述 Int32 数据类型设置为包含名为 num 的整数变量。然后将变量赋值为 30。至于控制台，请确保添加用于将数字反映到控制台的函数。

### 双精度浮点数

双精度浮点数数据类型非常适合操作小数。与上述数据类型类似，数字应为 20.21、30.32 或 40.43 等小数。此特定数据类型由关键字“Double”标记。为了举例说明：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
```





```csharp
namespace DemoApplication
{
class Program
{
static void Main(string[] args)
{
double num = 30.33;
Console.Write(num);
Console.ReadKey();
}
}
}
```

- **代码说明：** double 数据类型用于表示名为 num 的双精度变量。之后，该变量被赋值为 30.33。

至于控制台，您需要包含用于将数字反映到控制台的函数。

### 布尔类型

布尔数据类型主要用于操作 true 和 false 的布尔值。该数据类型由 Boolean 关键字标记。让我们看看在以下示例中如何使用此数据类型：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
namespace DemoApplication
{
class Program
{
    static void Main(string[] args)
    {
        Boolean status = true;
        Console.Write(status);
        Console.ReadKey();
    }
}
}
```

- **代码说明：** 布尔数据类型专门包含一个名为“status”的布尔变量。然后将该变量赋值为 true/false。最后，不要忘记控制台值。

### 字符串

字符串数据类型用于管理字符串值。该数据类型由关键字“String”标记。为了演示此数据类型的示例，我们将使用一个名为“message”的字符串变量。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
namespace DemoApplication
{
    class Program
    {
        static void Main(string[] args)
        {
            String message = "Hello";
            Console.Write(message);
            Console.ReadKey();
        }
    }
}
```

- **代码说明：** 字符串数据类型用于标记名为 message 的字符串变量。然后将该变量赋值为“Hello。”

## 变量

变量是指向内存位置的名称，对变量执行的所有操作都会作用于该内存位置。在 C# 中，所有变量必须在使用前声明。它被视为程序中的主要存储单位。变量中提供的值可以在程序执行期间修改。

- 局部变量。
- 实例变量或非静态变量。
- 静态变量或类变量。
- 常量变量。
- 只读变量。

### 局部变量

在块、方法或构造函数中指定的变量称为局部变量。

这些变量在进入块时创建，或在离开块后函数返回时，或当调用从函数退出时创建。

这些变量的作用域只能停留在声明变量的块内。这意味着只能在该块内访问这些变量。

```csharp
// C# program to demonstrate
// the local variables
using System;
class StudentDetails {
    // Method
    public void StudentAge()
    {
        // local variable age
        int age = 0;
        age = age + 10;
        Console.WriteLine("Student age is: " + age);
    }
    // Main Method
    public static void Main(String[] args)
    {
        // Creating object
        StudentDetails obj = new StudentDetails();
        // calling the function
        obj.StudentAge();
    }
}
```

- 输出：Student age is: 10.

从上面的程序可以看出，变量“age”是一个属于函数 StudentAge() 的局部变量。如果您尝试在 StudentAge() 函数外使用变量 age，编译器将会报错：

```csharp
// C# program to demonstrate the error
// due to using the local variable
// outside its scope
using System;
class StudentDetails {
// Method
public void StudentAge()
{
// local variable age
int age = 0;
age = age + 10;
}
// Main Method
public static void Main(String[] args)
{
// using local variable age outside
its scope
Console.WriteLine("Student age is: " + age );
}
}
```

- 错误：当前上下文中不存在名称“age”。

### 实例变量或非静态变量

实例变量或非静态变量是在类中声明但位于任何方法、构造函数或块之外的变量。由于实例变量在类中声明，这些变量在创建类的对象时构建，在对象被删除时移除。此外，您可以将访问修饰符应用于这些变量。

为了举例说明：

```csharp
// C# program to illustrate the
// Instance variables
using System;
class Marks {
    // These variables are instance
    // variables.
    // These variables are in a class and
    // are not inside any function
    int engMarks;
    int mathsMarks;
    int phyMarks;
    // Main Method
    public static void Main(String[] args)
    {
        // first object
        Marks obj1 = new Marks();
        obj1.engMarks = 90;
        obj1.mathsMarks = 80;
        obj1.phyMarks = 93;
        // second object
        Marks obj2 = new Marks();
        obj2.engMarks = 95;
        obj2.mathsMarks = 70;
        obj2.phyMarks = 90;

        // displaying marks for first object
        Console.WriteLine("Marks for first object:");
        Console.WriteLine(obj1.engMarks);
        Console.WriteLine(obj1.mathsMarks);
        Console.WriteLine(obj1.phyMarks);
        // displaying marks for second object
        Console.WriteLine("Marks for second object:");
        Console.WriteLine(obj2.engMarks);
        Console.WriteLine(obj2.mathsMarks);
        Console.WriteLine(obj2.phyMarks);
    }
}
```

- 输出：第一个对象的成绩：
  - 90
  - 80
  - 93
- 第二个对象的成绩：
  - 95
  - 70
  - 90

在上述程序中，变量 engMarks、mathsMarks、phyMarks 代表基本实例变量。当您看到如上示例中的多个对象时，每个对象都应分配其自身的实例变量副本。从上述输出可以明显看出，每个对象都将有其自身的实例变量副本。

### 静态变量或类变量

静态变量或类变量是专门使用 static 修饰符声明的变量。这些变量的声明方式与实例变量相同，唯一的区别是静态变量在类中任何方法、构造函数或块之外使用 static 关键字。

与实例变量不同，无论开发多少个对象，每个类只能分配一个静态变量副本。此外，静态变量在程序实现开始时声明，在实现结束时自动删除。

要访问静态变量，无需创建该类的对象；只需按以下方式访问变量：

```csharp
class_name.variable_name;
// C# program to illustrate
// the static variables
using System;
class Emp {
    // static variable salary
    static double salary;
    static String name = "Aks";

    // Main Method
    public static void Main(String[] args)
    {
        // accessing static variable
        // without object
        Emp.salary = 100000;
        Console.WriteLine(Emp.name + "'s average salary:" + Emp.salary);
    }
}
```

- 输出：Aks's average salary: 100000

非静态变量的初始化与实例创建和构造函数调用相关联，因此非静态变量也可以通过构造函数初始化。我们不会通过构造函数初始化静态变量，因为每次构造函数调用时，都会用新值覆盖现有值。

### 实例变量与静态变量的区别

每个对象都有其自身的实例变量副本，而无论开发多少个对象，每个类只能有一个静态变量副本。

使用一个对象对实例变量所做的更改不会在其他对象中体现，因为每个对象都有其自身的实例变量副本。在静态变量的情况下，更改会反映在其他对象中，因为静态变量是类中所有对象共有的。

可以通过对象引用访问实例变量，而静态变量可以直接使用类名访问。

可以通过对象引用访问实例变量，而静态变量可以直接使用类名访问。





### 常量与变量

在类的生命周期中，静态变量（即仅初始化一次），而实例变量如果未创建实例则初始化 0 次，如果创建 n 个实例则初始化 n 次。

静态变量和实例变量的语法如下：

```
class Example
{
    static int a; // static variable
    int b; // instance variable
}
```

如果看到使用关键字 "const" 声明的变量，则它是常量变量，且声明后不可编辑，因此应仅在声明时初始化。要展示常量变量的用法：⁴

```
using System;
class Program {
    // instance variable
    int a = 10;

    // static variable
    static int b = 20;

    // constant variable
    const float max = 50;

// Main Method
public static void Main()
{
    // creating object
    Program obj = new Program();

    // displaying result
    Console.WriteLine("The value of a is = " + obj.a);
    Console.WriteLine("The value of b is = " + Program.b);
    Console.WriteLine("The value of max is = " + Program.max);
}
```

- a 的值为 10。
- b 的值为 20。
- max 的值为 50。

常量变量的行为与静态变量类似，即在类的生命周期中仅初始化一次，且访问或初始化不需要类的实例。

静态变量与常量变量的区别在于：静态变量可以修改，而常量变量一旦声明后不可修改。

下面的程序将显示错误，因为在常量变量声明时未提供值。

```csharp
// C# program to illustrate the
// constant variables
using System;
class Program {
    // constant variable max
    // but no value is provided
    const float max;

    // Main Method
    public static void Main()
    {
        // creating object
        Program obj = new Program();

        // it will give error
        Console.WriteLine("The value of b is = " + Program.b);
    }
}
```

- 错误：prog.cs(8,17): error CS0145: const 字段需要提供一个值。

### 只读变量

如果变量使用 readonly 关键字标记，则它将成为只读变量，这些变量在初始化后不能像常量那样进行优化。

声明时不必初始化只读变量，也可以在构造函数中进行初始化。要说明在构造函数中初始化只读变量：5

```
using System;
class Cats {
    // instance variable
    int a = 80;

    // static variable
    static int b = 40;

    // Constant variables
    const float max = 50;

    // readonly variables
    readonly int k;

    // constructor
    public Cats()
    {
        // initializing readonly variable k
        this.k = 90;
    }
```

```csharp
// Main Method
public static void Main()
{
    // Creating object
    Cats obj = new Cats();

    Console.WriteLine("The value of a is = " + obj.a);
    Console.WriteLine("The value of b is = " + Cats.b);
    Console.WriteLine("The value of max is = " + Cats.max);
    Console.WriteLine("The value of k is = " + obj.k);
}
```

- **输出：**
  - a 的值为 = 80。
  - b 的值为 = 40。
  - max 的值为 = 50。
  - k 的值为 = 90。

### 常量

我们之前讨论了很多关于变量的内容，变量的值始终可以更改。与此相反的是常量，在 C# 中使用 const 关键字声明。声明常量时，应立即为其赋值，之后无法对该常量的值进行任何更改。当你有一个不变的值，并且希望确保代码中不会遗漏它（即使是意外）时，这非常有用。

在框架本身中你会发现许多常量，例如，在 Math 类中，已定义一个圆周率（3.14）常量：

但当然，你应该学习如何声明自己的常量。常量可以在方法作用域中定义，如下所示：

```
static void Main(string[] args)
{
    const int TheAnswerToLife = 42;
    Console.WriteLine("The answer to life, the universe and everything: " + TheAnswerToLife);
}
```

但是，大多数常量是在类级别声明的，以便可以从所有类方法甚至类外部访问（当然不能更改），具体取决于可见性。常量将充当类的静态成员，这意味着你可以在不实例化类的情况下访问它。考虑到这一点，让我们尝试一个完整示例，其中定义了两个常量——一个私有常量和一个公共常量：

```
using System;

namespace Constants
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("The fake answer to life: " + SomeClass.TheFakeAnswerToLife);
            Console.WriteLine("The real answer to life: " + SomeClass.GetAnswer());
        }
    }

    class SomeClass
    {
        private const int TheAnswerToLife = 42;
        public const int TheFakeAnswerToLife = 43;

        public static int GetAnswer()
        {
            return TheAnswerToLife;
        }
    }
}
```

注意我如何定义一个带有两个常量的类（SomeClass）。第一个是私有的，因此只能从类本身访问，而另一个是公共的。因此，在我们的主程序代码中，我以不同方式访问这两个常量——首先直接访问，因为假答案是公开可用的，其次通过 GetAnswer() 方法访问。

### 哪些类型可以用作常量？

由于常量必须立即声明且之后不能更改，因此你赋给常量的值必须是常量表达式。编译器必须在编译时计算该值。这意味着数字、布尔值和字符串可以很好地用作常量，而例如 DateTime 对象不能用作常量。

由于编译器需要知道值，这也意味着在设置值时存在一些限制。例如，以下是你可以做的完美示例：

```
const int a = 10;
const float b = a * 2.5f;
const string s1 = "Hello, world!";
const string s2 = s1 + " How are you?";
```

另一方面，你不能使用方法调用的结果或非常量类成员，因为这些不是常量表达式。让我们讨论一些你不能做的示例：

```
// NOT possible:
// const int a = Math.Cos(4) * 2;
// Possible:
// const string s1 = "Hello, world!";
// NOT possible:
const string s2 = s1.Substring(0, 6) + " Universe";
```

区别在于编译器在到达你的代码时预期知道的内容（例如数字、字符串和其他常量），与它必须执行以获取值的内容形成对比。

### 常量的替代方案：只读字段

如果你在寻找类常量的一种稍微不那么严格的版本，可能需要查看 readonly 关键字。它在方法级别不可用。但是，它可以在类级别用于定义一个字段，该字段只能在声明或类构造函数方法执行期间修改。因此，一旦对象可供使用，只读字段将永远保持相同的值，且用户无法修改。让我们试一下：

```
class SomeClass
{
    private readonly DateTime rightNow;
    public readonly DateTime later = DateTime.Now.AddHours(2);

    public SomeClass()
    {
        this.rightNow = DateTime.Now;
    }
}
```

因此，我们有两个只读字段：第一个是私有的，第二个是公共的（我们通常会为此使用属性，但请在此处包涵我）。第一个在声明时没有值（我们可以对只读字段这样做，而不能对常量这样做），而另一个则立即初始化。你还会注意到，我们使用 DateTime 类作为数据类型，并为其赋予一个非常量值。换句话说，我们做了许多常量无法做到的事情，这使得只读字段成为常量的绝佳替代方案。

注意我们如何在 SomeClass 类的构造函数中为 rightNow 字段赋值。如前所述，这是为只读字段赋值的最后机会。之后，无论你是在定义类内部的方法中还是在外部，如果给只读字段赋值，都会得到编译错误。





# REFERENCE TYPE AND VALUE TYPES

# 引用类型和值类型

Data types in C# have two distinct flavors: value types and reference types. In order to get the difference, it helps to contemplate how space is allocated in C#. Whenever a method is called, the space that has to execute that method is allotted from a data structure called the call stack. The space for a method contains its local variables, including its parameters, but it has exceptions left out or ref parameters.

C#中的数据类型有两种不同的形式：值类型和引用类型。为了理解两者的区别，有助于思考C#中如何分配空间。每当调用方法时，执行该方法所需的空间会从名为调用栈的数据结构中分配。方法的空间包含其局部变量，包括其参数，但ref参数除外。

Value types are two kinds:

值类型有两种：

- structures
- enumerations

- 结构体
- 枚举

Typically, structures contain numeric types such as int, double, and char.

通常，结构体包含int、double和char等数值类型。

Because value types are stored entirely in variables, whenever a value is allocated to a variable of a value type, the entire value should be written to the variable. For performance reasons, value types, therefore, should be significantly small.

由于值类型完全存储在变量中，每当将值分配给值类型变量时，整个值都应写入该变量。出于性能原因，值类型因此应当非常小。

In the case of reference types, the values are not saved directly into the space allotted for the variable. Instead, the variable saves a reference, which is like an address where the value of the variable can definitely be found. When a reference type is created with a new expression, space for that instance is allocated from a large data structure called the heap (which is unrelated to a heap used to implement a priority queue).

对于引用类型，值不会直接保存到分配给变量的空间中。相反，变量保存一个引用，这就像一个地址，变量的值肯定可以在该地址找到。当使用new表达式创建引用类型时，该实例的空间从名为堆的大型数据结构中分配（与用于实现优先队列的堆无关）。

The heap basically stands for a large pool of available memory from which space of multiple sizes may be allocated at any time. It is more complex and less efficient than the stack. When space for a reference type is allotted from the heap, a reference to that space is saved in the variable.

堆基本上代表一个可用内存的大池，可以随时从中分配多种大小的空间。它比栈更复杂，效率更低。当从堆中为引用类型分配空间时，对该空间的引用会保存在变量中。

Larger data types are more productively implemented as reference types as an assignment to a variable of a reference type only required to write a reference, not the entire data value. At the same time, there are three kinds of reference types:

较大的数据类型更适合实现为引用类型，因为对引用类型变量的赋值只需写入引用，而无需写入整个数据值。同时，引用类型有三种：

- classes
- interfaces
- delegates

- 类
- 接口
- 委托

Delegates are used to represent individual methods and are beyond the scope of this course.

委托用于表示单个方法，超出了本课程的范围。

Variables of a reference type do not need to refer to any data value. In this case, they store a value of null (variables of a value type cannot store null). Any attempt to access a method, property, or another member of a null or apply an index to it will result in a NullReferenceException.

引用类型变量不需要引用任何数据值。在这种情况下，它们存储null值（值类型变量不能存储null）。任何尝试访问null的方法、属性或其他成员，或对其应用索引的操作都会导致NullReferenceException。

The fields of classes or structures are stored depending on whether the field is a value type or a reference type. If it is a value type, the value is stored in the field, regardless of whether that field belongs to an object allocated from the stack or the heap. If it is a reference type, it stores either null or a reference to an object allocated from the heap.

类或结构体的字段存储方式取决于该字段是值类型还是引用类型。如果是值类型，值存储在字段中，无论该字段属于从栈还是堆分配的对象。如果是引用类型，它存储null或对从堆分配的对象的引用。

The difference between value types and reference types can be illustrated with the following code example:

值类型和引用类型之间的区别可以通过以下代码示例说明：

```
private int[] DoSomething(int i, int j)
{
    Point a = new Point(i, j);
    Point b = a;
    a.X = i + j;
    int[] c = new int[10];
    int[] d = c;
    c[0] = b.X;
    return d;
}
```

Suppose this method is called as follows:

假设此方法按以下方式调用：

```
int[] values = DoSomething(1, 2);
```

The method contains six local variables: i, j, a, b, c, and d. int is a structure, and hence a value type. Point is a structure (and hence a value type) containing public properties X and Y, each of which can be read or modified. int[], however, is a reference type. Space for all six of these variables is allocated from the stack, and the space for the two points includes space to store two int fields for each. The values 1 and 2 passed for i and j, respectively, are stored directly in these variables.

该方法包含六个局部变量：i、j、a、b、c和d。int是结构体，因此是值类型。Point是结构体（因此是值类型），包含公共属性X和Y，每个属性都可以读取或修改。然而，int[]是引用类型。所有六个变量的空间都从栈中分配，两个点的空间包括为每个点存储两个int字段的空间。分别传递给i和j的值1和2直接存储在这些变量中。

# ARRAYS AND OPERATORS

# 数组和运算符

Arrays could be defined as collections of items, for example, strings. You can apply them to collect items in a single group, and complete various operations on them, like sorting. Moreover, several methods within the framework work on arrays to make it possible to accept a range of items instead of just one. This fact alone makes it important to know a bit about arrays.

数组可以定义为项目的集合，例如字符串。你可以使用它们将项目收集在单个组中，并对其完成各种操作，如排序。此外，框架中的多个方法在数组上工作，使得可以接受一系列项目而不仅仅是一个。仅凭这一点，了解一些数组知识就很重要。

Arrays are initiated similar to variables, with a set of [] brackets after the data type, like this:

数组的初始化与变量类似，在数据类型后跟一组[]括号，如下所示：

```
string[] names;
```

You need to instantiate the array to be able to use it, which is done like this:

需要实例化数组才能使用它，操作如下：

```
string[] names = new string[2];
```

The number (2) is the size of the array, that is, the number of items we can put in it. Putting items into the array is pretty simple as well:

数字（2）是数组的大小，即可以放入其中的项目数量。将项目放入数组也很简单：

```
names[0] = "John Smith";
```

The most common way of getting data out of an array is to loop through it and perform some sort of operation with each value. Let's use the array from before, to make a real example.

从数组中获取数据的最常见方法是遍历它并对每个值执行某种操作。让我们使用之前的数组，来举一个实际的例子。

```
using System;
using System.Collections;
namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] names = new string[2];
            names[0] = "John Doe";
            names[1] = "Jane Doe";
            foreach (string s in names)
            Console.WriteLine(s);
            Console.ReadLine();
        }
    }
}
```

We use the foreach loop, because it's the simplest way, but of course it is possible to use one of the other types of loop instead. The for loop is good with arrays as well, for instance if you need to count each item, like this:

我们使用foreach循环，因为它是最简单的方法，但当然也可以使用其他类型的循环。for循环在处理数组时也很好，例如如果你需要计数每个项目，如下所示：

```
for(int i = 0; i < names.Length; i++)
Console.WriteLine("Item number " + i + ": " + names[i]);
```

We use the above Length property of the array to see how many times the loop should iterate, and then we use the counter (i) to output where we are in the process, as well as get the item from the array. Just like we used a number, a so called index, to put items into the array, we can use it to get a specific item out again.

我们使用数组的上述Length属性来查看循环应迭代多少次，然后使用计数器（i）来输出我们在过程中所处的位置，以及从数组中获取项目。就像我们使用一个数字（即所谓的索引）来将项目放入数组一样，我们可以使用它来再次取出特定项目。

You could use an array to sort a range of values, and it's very straightforward. The array class holds a bunch of smart methods for working with arrays. This example uses numbers instead of strings, just to try something else, but it could just as easily have been strings. I wish to show you another way of populating an array, which is much easier if you have a small, predefined set of items that you wish to put into your array. Take a look:

你可以使用数组对一系列值进行排序，这非常简单直接。数组类包含许多用于处理数组的智能方法。此示例使用数字而不是字符串，只是为了尝试其他内容，但同样可以使用字符串。我想向你展示另一种填充数组的方法，如果你有一小组预定义的项目想要放入数组，这种方法要容易得多。请看：

```
int[] numbers = new int[5] { 4, 3, 8, 0, 5 };
```

With one line, we have created an array with a size of 5, and filled it with 5 integers. By filling the array like this, you get an extra advantage, since the compiler will check and make sure that you don't insert too many items into the array. Try adding a number more—you will see the compiler notify about the potential error.

只需一行，我们就创建了一个大小为5的数组，并用5个整数填充了它。以这种方式填充数组，你会获得额外的优势，因为编译器会检查并确保你不会向数组中插入过多项目。试着再添加一个数字——你会看到编译器通知潜在错误。

The arrays we have used so far have only had one dimension. However, C# arrays can also be multidimensional, sometimes referred to as arrays in arrays. Multidimensional arrays come in two types with C#: Rectangular arrays and jagged arrays. The difference is that with rectangular arrays, all the dimensions have to be the same size, hence the name rectangular. A jagged array can have dimensions of different sizes.

迄今为止我们使用的数组只有一个维度。但是，C#数组也可以是多维数组，有时被称为数组的数组。C#中的多维数组有两种类型：矩形数组和交错数组。区别在于，对于矩形数组，所有维度的大小必须相同，因此得名矩形。交错数组可以具有不同大小的维度。

# OPERATORS

# 运算符

An operator is a symbol that regulates the compiler to complete specific mathematical or logical manipulations. C# has an extensive set of built-in operators and offers the following type of operators:

运算符是一个符号，用于指示编译器完成特定的数学或逻辑操作。C#拥有广泛的内置运算符集，并提供以下类型的运算符：

- Arithmetic operators
- Relational operators
- Logical operators
- Assignment operators
- Misc operators
- Bitwise operators

- 算术运算符
- 关系运算符
- 逻辑运算符
- 赋值运算符
- 杂项运算符
- 位运算符

## Arithmetic Operators

## 算术运算符

The arithmetic operator lets the program execute general algebraic operations against numeric values.

算术运算符允许程序对数值执行一般代数运算。

There are five basic operators available in the C# programming language.

C#编程语言中有五个基本运算符可用。

- 1. Addition (symbol "+"): Perform the addition of operands.
- 2. Subtraction (symbol "-"): Performs subtraction of operands.
- 3. Division (symbol "/"): execute division of operands.
- 4. Multiplication (symbol "*"): do multiplication on operands.
- 5. Modulus (symbol "%"): Returns the remainder after the division of integers.

- 1. 加法（符号"+"）：执行操作数的加法。
- 2. 减法（符号"-"）：执行操作数的减法。
- 3. 除法（符号"/"）：执行操作数的除法。
- 4. 乘法（符号"*"）：对操作数执行乘法。
- 5. 取模（符号"%"）：返回整数除法后的余数。

Example of this is given below.

示例如下。

```
int a = 10;
int b = 5;
int result;
result = a + b;
result = a - b;
result = a * b;
result = a / b;
result = a % b;
```

- The result of the first operation will be 15, that is, the summation of two integers.
- The result of the second operation will be 5, that is, subtraction of two integers.
- The result of the third operation will be 50, that is, multiplication between two integers.
- The result of the fourth operation will be 2, which is an output of the division of two integers.
- The result of the fifth operation will be 0 as there will be no remainder left when two given integers are divided.

- 第一次操作的结果将是15，即两个整数的和。
- 第二次操作的结果将是5，即两个整数的差。
- 第三次操作的结果将是50，即两个整数的乘积。
- 第四次操作的结果将是2，即两个整数相除的输出。
- 第五次操作的结果将是0，因为两个给定整数相除时不会留下余数。





你必须记住，操作的结果将取决于用于存储结果的数据类型。

因此，如果两个整数值的除法返回一个浮点值，并且结果被赋给一个整数变量，那么由于数据类型不同，小数部分将丢失。

取模运算符与其他运算符不同，它返回整数除法的余数值。也就是说，如果我们用20除以6，除法运算符将返回3（商），而取模运算符将返回2，即除法的余数。

除了上述五个定义的运算符外，C#还提供了两个特殊运算符，用于将变量的值增加或减少1。

这些是：

- 1. 递增运算符：由符号“++”表示
- 2. 递减运算符：由符号“--”表示

这些运算符可以与变量一起作为前缀或后缀进行操作。

### 示例：

```
int a = 10;
int b = 5;
int increment;
int decrement;
increment = a++;
decrement = b--;
```

在上述示例中，递增的答案将是11，即a的值将增加1。而递减的答案将是4，即b的值将减少1。

## 关系运算符

通过关系运算符来验证两个操作数之间的任何关系。关系运算符返回布尔值。如果两个操作数之间的关系成功验证，则返回“true”；如果验证失败，则返回“false”。

关系运算符主要用于决策或定义循环条件。

让我们来看看C#提供的关系运算符

- - 大于运算符：(由“>”表示)：验证操作数之间的大于关系。
- - 小于运算符：(由“<”表示)：验证操作数之间的小于关系。
- - 等于运算符：(由“==”表示)：验证两个操作数的相等性。
- - 大于或等于 (由“>=”表示)：验证两个操作数之间的大于或等于关系。
- - 小于或等于 (由“<=”表示)：验证两个操作数之间的小于或等于关系。
- - 不等于：(由“!=”表示)：验证两个操作数之间的不等关系。

## 逻辑运算符

逻辑运算符用于执行逻辑操作。逻辑运算符与布尔表达式一起工作并返回布尔值。逻辑运算符用于循环和决策语句中的条件运算符。

逻辑运算符及其用法。

- 逻辑AND运算符

符号: "&&"

当两个值都为真时，AND运算符返回true。如果任何一个值为假，则返回false。

例如，如果A和B都为真，A && B将返回true；如果其中任何一个或两者都为假，则返回false。

- 逻辑OR运算符

符号: "||"

如果任何条件/操作数为真，逻辑OR运算符返回true。当两个操作数都为假时，它将返回false。

例如，如果A或B的值为真，A || B将返回true。如果A和B都有false值，则返回false。

符号: "!"

## 赋值运算符

赋值运算符用于为变量赋值。这些通常在算术运算符之前使用。

让我们来看看C#提供的赋值运算符：

- • 等于 ("="): 它是最简单的赋值运算符之一。它将一个操作数的值赋给另一个。例如，将右侧操作数的值赋给左侧操作数。

- • 示例: a = b

- • 加等于赋值运算符：顾名思义，它是加号"+"和等号"="的组合。它写作"+="，将右侧操作数加到左侧操作数，并将最终值存储在左侧操作数中。

- • 示例: a += b 表示 (a = a + b)

- • 减等于赋值运算符：类似于加等于，它减去右操作数的值，从左操作数中减去，然后将值赋给左操作数。

- • 示例: a -= b 表示 (a = a - b)

- • 除等于赋值运算符：它用右操作数的值除以左操作数，然后将结果存储在左操作数中。

- 示例: a /= b 表示 (a = a/b)

- • 乘等于赋值运算符：它将右操作数的值乘以左操作数，然后将结果存储在左操作数中。

- • 示例: a *= b 表示 (a = a*b)

- • 取模等于赋值运算符：它计算左操作数和右操作数的模，并将值存储在左操作数中。

- • 示例: a %= b 表示 (a = a%b)

下面给出一个程序以更清晰地说明：10

```
int a = 10;
int b = 5;
a += b; //1
Console.WriteLine(a);
a -= b; //2
Console.WriteLine(a);
a /= b; //3
Console.WriteLine(a);
a *= b; //4
Console.WriteLine(a);
a %= b; //5
Console.WriteLine(a);
```

- • 输出：

第一个值将返回15，即 a = a + b。
第二个运算符将返回10，即 a = a - b。
第三个运算符将返回2，即 a /= b。
第四个运算符将返回50，即 a = a * b。
第五个运算符将返回0，即 a = a % b。

值得提及的其他运算符包括以下内容：

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| Sizeof() | 返回指定变量的大小 | Sizeof(a)，其中a是整数将返回4 |
| & | 返回变量的地址 | &a; 返回变量的实际地址 |
| * | 指向变量的指针 | *a; |
| ?: | 条件表达式 | 如果条件为真？则值x：否则值Y |

为了举例说明：11

```
/*A C Program for Misc. Operators*/
#include <stdio.h>
int main()
{
 int num1 = 4;
 short num2;
 double num3;
 int * ptr;

/* example of sizeof operator */
 printf("Line 1 - Size of variable num1 = %d\n", sizeof( num1) );
 printf("Line 2 - Size of variable num2 = %d\n", sizeof(num2) );
 printf("Line 3 - Size of variable num3= %d\n", sizeof(num3) );
```

```
/* example of & and * operators */
ptr = &num1; /* 'ptr' now contains the
address of 'a'*/
printf("Value of num1 is %d\n", num1);
printf("*ptr is %d.\n", *ptr);
```

```
/* example of ternary operator */
num1 = 10;
num2 = (num1 == 1)? 20: 30;
printf("Value of num2 is %d\n", num2 );
num2 = (num1 == 10)? 20: 30;
printf("Value of num2 is %d\n", num2 );
return 0;
}
```

- • 输出：
- num1的值是4。
- *ptr是4。
- num2的值是30。
- num2的值是20。

# 探索用户定义的类型

## 本章内容

- > 类和对象
- > 结构体
- > 枚举
- > 命名空间

在本章中，我们将学习如何使用类、结构体和枚举创建自定义用户类型。我们将探索类中的字段、属性、方法、索引器和构造函数是什么。我们将学习C#中的访问修饰符，并学习如何使用它们来定义类型和成员的可见性。

类是相似类型对象的逻辑集合。它是C#中最基本的类型之一。它是一种数据结构，是方法、函数和字段的组合。它定义了动态实例，即需要为类创建的对象。

编程语言中的对象与现实世界中的对象几乎相似。面向对象编程是一种思想，即使用一组类和对象来设计程序，以简化程序的开发和维护。

## 类和对象

C#中的类由关键字class说明，后跟类的标识符（名称）以及不同代码块中的数据成员和方法。

C#中的类可以包含以下元素：

- - 字段：特定类型的成员变量。
- - 属性：这些是特定类型的元素，在从类字段中提取和记录数据时提供额外的数据管理，从而扩展字段的功能。
- - 方法：它们设计数据的操作。

我们将给出一个C#类的示例，其中包含上述元素。类Cat模拟现实世界的对象“猫”，并具有名称和颜色的精确属性。给定的类定义了多个方法、字段和属性。那么让我们来看看类的定义。

```
public class Cat
{
    // Field name
    private string name;
```





```csharp
// Field color
private string color;
public string Name
{
    // Getter of the property "Name."
    get
    {
        return this.name;
    }
    // Setter of the property "Name"
    set
    {
        this.name = value;
    }
}
public string Color
{
    // Getter of the property "Color"
    get
    {
        return this.color;
    }
    // Setter of the property "Color"
    set
    {
        this.color = value;
    }
}
// Default constructor
public Cat()
{
    this.name = "Unnamed";
    this.color = "gray";
}
// Constructor with parameters
public Cat (string name, string color)
{
    this.name = name;
    this.color = color;
}
// Method SayMiau
public void SayMiau()
{
    Console.WriteLine("Cat {0} said:
Miauuuuuu!", name);
}
}
```

示例类 Cat 说明了属性 name 和 color，它们反过来将值保存在隐藏（私有）字段 name 和 color 中。不仅如此，还为创建类 Cat 的实例定义了两个构造函数，分别带有和不带参数，以及类的方法 SayMiau()。

定义示例类后，我们现在可以按以下方式使用它：

```
static void Main()
{
    Cat firstCat = new Cat ();
    firstCat.Name = "Tony";
    firstCat.SayMiau ();

    Cat secondCat = new Cat ("Pepy", "red");
    secondCat.SayMiau ();
    Console.WriteLine("Cat {0} is {1}.",
    secondCat.Name, secondCat.Color);
}
```

- 猫 Tony 说：Miauuuuuu!
- 猫 Pepy 说：Miauuuuuu!
- 猫 Pepy 是红色的。

我们看到了一个定义和使用类的清晰示例，在章节“创建和使用对象”中，我们将详细解释如何创建对象、如何访问它们的属性以及如何调用它们的方法，这将帮助我们理解此示例的工作原理。

## 系统类

调用类 System 的方法 Console.WriteLine(...)。控制台是 C# 中系统类使用的一个示例。我们可以将系统类定义为在标准库中为使用 C#（或其他编程语言）构建应用程序而定义的类。它们可以在 .NET 应用程序中使用（特别是那些用 C# 编写的应用程序）。例如，类 String、Math 和 Environment。

如我们已知，.NET Framework SDK 随附一组编程语言（如 C# 和 VB.NET）、编译器和标准类库，后者提供数千个系统类，用于完成编程中最常见的任务，例如文本处理、基于控制台的输入/输出、集合类、网络、并行执行、数据库访问、数据处理，以及开发基于 Web 的、图形用户界面（GUI）和移动应用程序。

必须知道，类中逻辑的实现被封装（隐藏）在其内部。对于程序员来说，重要的是它们做什么，而不是如何做，因此，大部分类不公开可访问（public）。对于系统类，实现有时对程序员完全不可访问。因此，构建了新的抽象层，这是 OOP 的基本原则之一。

## 创建和使用对象

让我们专注于在程序中创建和使用对象，这主要是使用已定义良好的类，以及大部分来自 .NET Framework 的系统类。

在程序实现期间，从预先定义的类创建对象是通过运算符 new 完成的。新创建的对象通常分配给与对象类型匹配的类型的变量。我们需要注意，在此赋值中，对象不会被复制，只将对新创建对象的引用记录在变量中（其在内存中的地址）。以下是其工作原理的简单示例：

```
Cat someCat = new Cat();
```

类型为 Cat 的变量 someCat 获得了类 Cat 的新创建实例。变量 someCat 保留在栈中，而其值（类 Cat 的实例）保留在托管堆中。

现在，我们将采用上面示例的略有不同的变体，在其中创建对象时设置参数：

```
Cat someCat = new Cat("Jack", "brown");
```

在此示例中，我们希望对象 someCat 表示一只名为“jack”且棕色的猫。我们通过在类名称后的括号中使用单词“jack”和“brown”来指示这一点。

使用运算符 new 创建对象时，会发生两件事：为该对象分配内存，并初始化其数据成员。初始化由一种称为构造函数的特殊方法执行。在上面的示例中，初始化参数实际上是类构造函数的参数。

由于类 Cat 的成员变量 name 和 color 是引用类型（类 String 类型），它们也记录在动态内存（堆）中，而在对象本身中则保留它们的引用（地址/指针）。

## 释放对象

在 C# 中使用对象的一个基本特性是，无需手动销毁它们并释放它们占用的内存。之所以可能，是因为 .NET CLR 中嵌入了内存清理系统（垃圾回收器），它负责代替我们释放未使用的对象。在特定时刻，程序中没有引用的对象会被自动释放，其占用的内存也会被释放。这样，许多潜在的错误和问题都得到了控制。如果我们想手动释放特定对象，需要销毁对它的引用，例如：

```
someCat = null ;
```

## 访问对象的字段

运算符 '.'（点）用于访问给定对象的字段和属性，它位于对象名和字段名（或属性名）之间。如果在同一类的方法体中访问给定类的字段或属性，则不需要此运算符。

我们可以访问字段和属性，以从中提取数据或向其中分配新数据。在属性中，访问的实现方式与字段相同——C# 为我们提供了这种能力。关键字 get 和 set 在属性定义中实现此功能，分别用于提取属性值和分配新值。在上面描述的类 Cat 中，属性是 Name 和 Color。

## 访问对象的内存和属性—示例

我们将给出一个使用对象属性的示例，并使用上面已解释的类 Cat。我们开发类 Cat 的实例 myCat，并将 "James" 分配给属性 Name。之后，我们在标准输出上打印一个带有我们猫的名称的格式化字符串。您可以看到示例的实现：

```
class CatManipulating
{
    static void Main()
    {
        Cat myCat = new Cat();
        myCat.Name = "James";
        Console.WriteLine("The name of my
cat is {0} ",
myCat.Name );
    }
}
```

## 调用对象的方法

调用给定对象的方法是通过调用运算符 () 并借助运算符 '.'（点）完成的。只有在同一类的另一个方法体中调用方法时，运算符 '.'（点）才不是必需的。调用方法是通过其名称后跟 () 或 (<parameters>) 来执行的，用于向其传递参数的情况。

现在是时候提到，类的方法具有访问修饰符 private、public 或 protected，这些修饰符可以限制调用它们的可能性。目前，只需知道访问修饰符 public 对调用方法不引入任何限制，即使其公开可用。

## 调用对象的方法–示例

我们将补充已经提供的示例，在其中调用类 Cat 的方法 SayMiau。以下是结果：

```
class CatManipulating
{
static void Main()
{
Cat myCat = new Cat();
```



myCat.Name = "Jack";
Console.WriteLine("The name of my
cat is {0}.", myCat.Name);
myCat.SayMiau();
}
}

执行上述程序后，以下文本将在标准输出上打印：

- 我的猫的名字是 Alfred。
- 猫 Jack 说：Miauuuuu！

## 构造函数

构造函数是类的一种特殊方法，在创建该类的对象时会自动调用，并执行其数据的初始化（这就是其目的）。构造函数没有返回值类型，其名称不是随意的，且必须与类名一致。构造函数可以带参数，也可以不带参数。不带参数的构造函数也称为无参构造函数。

### 带参数的构造函数

构造函数可以像任何其他方法一样接受参数。每个类可以拥有不同数量的构造函数，唯一限制是它们的参数个数和类型必须不同（不同的签名）。在创建该类的对象时，会调用其中一个构造函数。

当类中存在多个构造函数时，会涉及创建对象时调用哪一个的问题。这个问题的处理方式与方法非常直观，编译器会在创建对象时根据给定的参数组自动选择合适的构造函数。我们采用最佳匹配原则。

### 调用构造函数——示例

让我们再次回顾类 Cat 的定义，更具体地说，是该类的两个构造函数：

```
public class Cat
{
    // Field name
    private string name;
    // Field color
    private string color;
    ...
    // Parameterless constructor
    public Cat()
    {
        this.name = "Unnamed";
        this.color = "gray";
    }
    // Constructor with parameters
    public Cat(string name, string color)
    {
        this.name = name;
        this.color = color;
    }
}
```

我们将使用这些构造函数来演示带参数和不带参数构造函数的用法。对于以这种方式定义的类 Cat，我们将分别使用这两个构造函数创建其实例。其中一个对象将是一只普通的未定义猫，另一个是我们的棕色猫 Jack。之后，我们将对每只猫执行方法 SayMiau 并分析结果。源代码如下：

```
class CatManipulating
{
    static void Main()
    {
        Cat someCat = new Cat();
        someCat.SayMiau();
        Console.WriteLine("The color of
        cat {0} is {1}.",
        someCat.Name, someCat.Color);
        Cat someCat = new Cat("Jack",
        "brown");
        someCat.SayMiau();
        Console.WriteLine("The color of
        cat {0} is {1}.",
        someCat.Name, someCat.Color);
    }
}
```

程序执行后，以下文本将打印到标准输出：

- 猫 Unnamed 说：Miauuuuu！
- 猫 Unnamed 的颜色是灰色。
- 猫 Jack 说：Miauuuuu！
- 猫 Johnny 的颜色是棕色。

## 静态字段和方法

到目前为止我们考虑过的数据成员实现了对象的状态，并与特定类直接相关。在面向对象编程中，特殊类别的字段和方法与数据类型（类）相关联，而非特定实例（对象）。我们称它们为静态成员，因为它们独立于具体对象。此外，它们在使用时无需创建定义它们的类的实例。它们可以是字段、方法和构造函数。让我们简要考虑一下 C# 中的静态成员。给定类中的静态字段或方法是使用关键字 static 定义的，该关键字位于字段类型或方法返回值类型之前。定义静态构造函数时，单词 static 放在构造函数名称之前。

### 何时使用静态字段和方法

要找到这个问题的答案，我们必须理解静态成员和非静态成员之间的区别。我们将详细探讨这一点。

我们已经解释了这两种成员之间的主要区别。让我们把类比喻为对象的类别，把对象比喻为这个类别的代表。那么，静态成员反映类别本身的状态和行为，而非静态成员代表该特定类别各个独立代表的状态和行为。

现在，我们将特别关注静态字段和非静态字段的初始化。我们已经知道，非静态字段在创建类的实例时通过调用类的构造函数进行初始化——无论是在构造函数体内还是体外。然而，静态字段的初始化不能在创建类的对象时执行，因为它们可以在没有创建类实例的情况下使用。

### 静态字段和方法——示例

我们要给出的示例解决了以下简单问题：我们需要一个方法，该方法返回的值比上一次调用该方法时返回的值大一。我们将第一个返回值设为 0。当然，这个方法生成自然数序列。类似功能在实践中被明确使用，例如，用于对象的统一编号。现在，我们将看看如何使用面向对象编程的手段来实现这一点。

假设该方法名为 NextValue()，定义在名为 Sequence 的类中。该类有一个 int 类型的字段 currentValue，它包含方法返回的最后一个值。我们希望在方法体中依次执行以下两个操作：增加字段的值，并将其新值作为结果返回。显然，该方法返回的值不依赖于类 Sequence 的具体实例。出于这个原因，该方法和字段都是静态的。现在你可以看到类的所述实现：

```
public class Sequence
{
    // Static field, holding the current
    sequence value
    private static int currentValue = 0;

    // Intentionally deny instantiation of
    this class
    private Sequence()
    {
    } // Static method for taking the next
    sequence value
    public static int NextValue()
    {
    currentValue++;
    return currentValue;
    }
}
```

## 结构体

结构体是不同变量的集合，包含类似 Int、Float、Char 等各种变量。C# 语言也有一种数据类型，它包含 int、float 和字符等其他数据类型。用户将数据类型定义为结构体，这为我们提供了创建能够容纳 int 值、float 值或字符值的数据类型的便利。

结构体是用户定义的数据类型，用于创建单个变量，从而可以声明一个 int、float 或字符值。结构体就像一个容器，容纳所有其他变量及其不同的值和不同的长度。

请始终记住，结构体的成员通过（点）运算符访问，或者如果我们想访问结构体的变量，则必须使用 .（点）运算符。声明结构体时，可以使用以下语法：

```
struct sta
{
char name[10],lastname[10] ;
int age;
float height ;
}
```

结构体也是一种用户定义的数据类型，但数组与结构体的主要区别在于：数组的所有组件都是相同类型，而结构体中的所有组件都是不同的数据类型。

### 带方法的结构体

C# 结构体也可以包含静态或非静态成员。但静态方法只能访问其他静态成员，且不能通过结构体的对象来调用。它们只能通过结构体名称来访问。为了举例说明：

```
/*Structs with Methods/Function*/
using System;
struct str
{
    int a,b;
    public void get()
    {
        Console.WriteLine("Enter a No. ");
        a = Int32.Parse(Console.ReadLine());
        b = Int32.Parse(Console.ReadLine());
    }
    public void show()
    {
        int c = a + b;
        Console.WriteLine("Sum = " + c);
    }
}





## 结构体和构造函数

class ABC
{
    public static void Main()
    {
        str obj = new str();
        obj.get();
        obj.show();
    }
}

C# 结构体可以声明构造函数，但必须带有特定参数。默认构造函数（无参数的构造函数）可用于将结构体字段初始化为其默认值。结构体内的参数化构造函数也可以重载。

```csharp
/*Structs and Constructors */
using System;
struct str
{
    int a,b;
    public str()
    {
    //Error, we can't use default structure of constructor
    a = 100;
    b = 200;
    }
    public void show()
    {
        int c = a + b;
        Console.WriteLine("Sum="+c);
    }
}
```

## 嵌套结构体

我们可以声明嵌套结构体，因为默认结构体被放置在其他结构体内。以下代码片段说明了这一点：

```csharp
/* Nested Structure */
using System;
struct student
{
    public String name, last;
}
struct Marks    //Nested Structure
{
    public student s;
    public int math, sci;
}
class nest
{
    public static void Main()
    {
        Marks m;
        m.s.name = "Pardeep";
        m.s.last = "Kumar";
        m.math = 75;
        m.sci = 70;

        Console.WriteLine(" Name = "+m.s.name );
        Console.WriteLine(" Last Name = "+m.s.last );
        Console.WriteLine(" Math Marks = "+m.math );
        Console.WriteLine(" Science = "+m.sci );
    }
}
```

在 C# 中使用结构体非常轻松。以下编程示例将向您展示如何在 C# 编程中创建和使用结构体：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Structure_Statements
{
    class Program
    {
        // creating three different variables in a single structure
        struct book
        {
            public string bookname;
            public int price;
            public string category;
        }

        static void Main(string[] args)
        {
            //Creating two book type variable
            book language, database;
            // Storing value in language
            Console.Write("Enter book name:\t");
            language.bookname = Console.ReadLine();
            Console.Write("Enter book price:\t");
            language.price = Convert.ToInt32(Console.ReadLine());
            Console.Write("Enter book category:\t");
            language.category = Console.ReadLine();

            //Storing value in database
            Console.Write("\n\nEnter book name:\t");
            database.bookname = Console.ReadLine();
            Console.Write("Enter book price:\t");
            database.price = Convert.ToInt32(Console.ReadLine());
            Console.Write("Enter book category:\t");
            database.category = Console.ReadLine();

            //Displaying value of language variable
            Console.Write("\n\n==================");
            Console.Write ("\n\tLanguage\n");
            Console.Write ("==================\n\n");
            Console.Write ("Book Name :\t{0}", language.bookname);
            Console.Write ("\nBook Price :\t{0}", language.price);
            Console.Write ("\nBook Category :\t{0}", language.category);
            Console.Write ("\n\n==================\n");
            Console.Write ("\n\tDatabase\n");
            Console.Write ("==================\n\n");
            Console.Write ("Book Name :\t{0}", database.bookname);
            Console.Write ("\nBook Price :\t{0}", database.price);
            Console.Write ("\nBook Category :\t{0}", database.category);
            Console.ReadLine ();
        }
    }
}
```

- **输出：**
  请输入书名：C Sharp。
  请输入书价：34。
  请输入书籍类别：面向对象编程。
  请输入书名：SQL Server。
  请输入书价：23。
  请输入书籍类别：数据库编程。

- **语言：**
  请输入书名：C Sharp。
  请输入书价：34。
  请输入书籍类别：面向对象编程。

- **数据库：**
  请输入书名：SQL Server。
  请输入书价：23。
  请输入书籍类别：数据库编程。

在上面的示例中，我们刚刚创建了一个名为 book 的结构体，其中包含三个变量：bookname、price 和 category。这些变量可以通过创建 book 结构体的对象来访问。

## 枚举

枚举（或 enum）是 C# 中的另一种值类型数据类型，主要用于为整型常量赋予名称或字符串值，使代码易于阅读和操作。enum 的主要目的是定义我们的数据类型（枚举数据类型）。枚举使用 enum 关键字直接在命名空间、类或结构体内部声明。

### 语法：

```csharp
enum Enum_variable
{
    string_1,
    string_2,
    .
    .
    .
}
```

在上述语法中，Enum_variable 是枚举器的名称，string_1 被赋值为 0，string_2 被赋值为 1，以此类推。由于枚举的第一个成员值为 0，每个后续枚举成员的值将增加 1。然而，可以更改此默认值。

现在，让我们考虑下面的枚举代码。首先，创建名为 month 的枚举，其数据成员为月份名称，如 jan、feb、mar、apr、may。接着，我们打印这些枚举的默认整数值。从枚举类型转换为整型类型需要显式强制转换。

```csharp
// C# program to illustrate the enums
// with their default values
using System;
namespace ConsoleApplication1 {
// making an enumerator 'month'
enum month
{
    // following are the data members
    jan,
    feb,
    mar,
    apr,
    may,
}
class Program {
    // Main Method
    static void Main(string[] args)
    {
       // getting the integer values of
       // data members..
       Console.WriteLine("The value of jan in month " +
               "enum is " +
       (int)month.jan);
       Console.WriteLine("The value of feb in month " +
       "enum is " +
       (int)month.feb);
       Console.WriteLine("The value of mar in month " +
       "enum is " +
       (int)month.mar);
       Console.WriteLine("The value of apr in month " +
       "enum is " +
       (int)month.apr);
       Console.WriteLine("The value of may in month " +
       "enum is " +
       (int)month.may);
   }
}
}
```

- **输出：**
  month 枚举中 jan 的值为 0。
  month 枚举中 feb 的值为 1。
  month 枚举中 mar 的值为 2。
  month 枚举中 apr 的值为 3。
  month 枚举中 may 的值为 4。

如上所述，第一个枚举成员的默认值设置为 0，并且枚举的后续数据成员将按 1 递增。但是，用户也可以更改这些默认值：

```csharp
enum days {
    day1 = 1,
    day2 = day1 + 1,
    day3 = day1 + 2
    .
    .
    .
}
```

在上述示例中，day1 被用户赋值为 '1'，day2 将被赋值为 '2'，day3 成员的情况类似。因此，您只需更改枚举第一个数据成员的值，枚举的后续数据成员将自动比前一个成员增加 1。

如果枚举成员的数据成员未初始化，则其值将根据以下规则设置：

- 如果它是第一个成员，则其值设置为 0，否则。
- 它设置的值是通过在枚举数据成员的前一个值上加 1 得到的。

为了通过示例进行演示：

```csharp
enum random {
A,
B,
C = 6,
D
}
```

这里，A 默认设置为 0，B 将递增到 1。但是，由于 C 被初始化为 6，因此 D 的值将为 7。

为了演示用户定义值的枚举数据成员初始化以及某些特殊初始化情况：

```csharp
// C# program to illustrate the enum
// data member Initialisation
using System;
namespace ConsoleApplication3 {
// enum declaration
enum days {
// enum data members
Monday,
Tuesday,
Wednesday,
Thursday,
Friday,
Saturday,
Sunday
}
}

// enum declaration
enum color {
// enum data members
Red,
Yellow,
Blue,
// assigning value yellow(1) + 5
Green = Yellow + 5,
Brown,
// assigning value Green(6) + 3
Black = Green + 3
}

class Program {
// Main Method
static void Main(string[] args)
{
Console.WriteLine("Demonstrating the difference "+ "between Special Initialisation" + "cases and non-initialisation cases\n");
// first of all non-initialized enum
// 'days' will be displayed
```




```csharp
// as mentioned already, the first
// member is initialized to 0
// hence the output will numbers
// from 0 1 2 3 4 5 6
Console.WriteLine("Value of Monday is " +
(int)Days.Monday);
Console.WriteLine("Value of Tuesday is " +
(int)Days.Tuesday);
Console.WriteLine("Value of Wednesday is " +
(int)Days.Wednesday);
Console.WriteLine("Value of Thursday is " +
(int)Days.Thursday);
Console.WriteLine("Value of Friday is " +
(int)Days.Friday);
Console.WriteLine("Value of Saturday is " +
(int)Days.Saturday);
Console.WriteLine("Value of Sunday is " +
(int)Days.Sunday);
// Now the use of special
// initialisation cases is demonstrated as expected
// Red will be assigned 0 value
// similarly
// yellow will be 1 and blue will be 2
```

// however, green will be assigned
// the value 1+5=6; similarly is the case
// with brown and black
Console.WriteLine("\n\nColor Enum");
Console.WriteLine("Value of Red Color is " +
(int)Color.Red);
Console.WriteLine("Value of Yellow Color is " +
(int)Color.Yellow);
Console.WriteLine("Value of Blue Color is " +
(int)Color.Blue);
Console.WriteLine("Value of Green Color is " +
(int)Color.Green);
Console.WriteLine("Value of Brown Color is " +
(int)Color.Brown);
Console.WriteLine("Value of Black Color is " +
(int)Color.Black);
}
}

- 输出：
- 星期一的值为 0。
- 星期二的值为 1。
- 星期三的值为 2。
- 星期四的值为 3。
- 星期五的值为 4。
- 星期六的值为 5。
- 星期日的值为 6。

- 颜色枚举：
  - 红色的值为 0。
  - 黄色的值为 1。
  - 蓝色的值为 2。
  - 绿色的值为 6。
  - 棕色的值为 7。
  - 黑色的值为 9。

# 命名空间

命名空间用于组织类。它们非常适合管理方法和类的作用域。简单来说，它提供了一种方法，使一组名称（如类名）与其他一组名称保持不同。使用命名空间的最重要优势是，一个命名空间中声明的类名不会与另一个命名空间中显示的相同类名冲突。它也被称为具有共同特征的类的命名组。命名空间的项目可以是命名空间、接口、结构和委托。

在 C# 中定义命名空间时，将使用 namespace 关键字，后跟命名空间的名称，以及包含命名空间主体的花括号，如下所示：

```
namespace name_of_namespace {
// Namespace (Nested Namespaces)
// Classes
// Interfaces
// Structures
// Delegates
}
```

## 示例

```
// defining the namespace name1
namespace name1
{
    // C1 is the class in the namespace
    class C1
    {
        // class code
    }
}
```

请记住，命名空间的成员是通过使用点(.)运算符来访问的。其各自的命名空间完全了解 C# 中的一个类：

```
[namespace_name].[member_name]
```

同时，请记住，在单个程序中，可以在两个不同的命名空间内创建同名的两个类。在一个命名空间内，不能有两个类具有相同的名称。

在 C# 中，类的全名从其命名空间名称开始，后跟点(.)运算符和类名，这被称为类的完全限定名。例如：⁶

```
// C# program to illustrate the
// use of namespaces
// namespace declaration
```

```
namespace first {
    // name_1 namespace members
    // i.e. class
    class Newsco_1
    {
        // function of class Newsco_1
        public static void display()
        {
            // Here System is the namespace
            // under which Console class
            // is defined
            // You can avoid writing System
            // with the help of "using" keyword
            // later in this article
            System.Console.WriteLine("Hello Newsco!");
        }
    }

    /* Removing comment will give the error
    because no two classes can have the
    same name under a single namespace
    class Newsco_1
    {
    }
    */
} // ending of first namespace
```

```
class Newsco_2
{

    // Main Method
    public static void Main(String []args)
    {
        // calling the display method of
        // class Newsco_1 by using two dot
        // operator as one is use to access
        // the class of first namespace
        // and
        // another is use to access the
        // static method of class Newsco_1.
        // Termed as fully qualified name
        first.Newsco_1.display();

    }
}
```

输出将如下所示：

- Hello Newsco!

每次使用完全限定名来调用函数或类（或命名空间的任何其他成员）实际上并不实际。在上面的示例中，System.Console.WriteLine("Hello Newsco!"); 和 first.Newsco_1.display(); 是完全限定名。因此，C# 使用关键字 "using"，帮助用户避免每次都编写完全限定名。用户需要在程序开头添加命名空间名称，然后就可以轻松省略使用完全限定名。为了演示：7

```
// predefined namespace name
using System;
// user-defined namespace name
using name1;
// namespace having subnamespace
using System.Collections.Generic;
```

## 程序：

```
// C# program to illustrate the
// use of using keyword
// predefined namespace
using System;
// user-defined namespace
using first;

// namespace declaration
namespace first {
    // name_1 namespace members
    // i.e. class
    class Newsco_1
    {
        // function of class
        public static void display()
        {
            // No need to write fully qualified name
            Console.WriteLine("Hello Newsco!");
        }
    }
}
// ending of first namespace
// Class declaration
class Newsco_2
{
    // Main Method
    public static void Main(String []args)
    {
        // calling the display method of
        // class Newsco_1 by using only
        // one dot operator as display is the
        // static method of class Newsco_1
        Newsco_1.display();
    }
}
```

最终输出为：

- Hello Newsco!

## 嵌套命名空间

作为一种替代方案，您可以在另一个命名空间中定义一个命名空间，这被称为嵌套命名空间。为了访问嵌套命名空间的成员，用户必须使用点(.)运算符。

例如，Generic 是 collections 命名空间中的嵌套命名空间，即 System.Collections.Generic，其语法如下：⁸

```
namespace name_of_namespace_1
{
    // Member declarations & definitions
    namespace name_of_namespace_2
    {
        // Member declarations & definitions
    }
}
```

## 程序：

```
// C# program to illustrate use of
// nested namespace
using System;

// You can also use
// using Main_name.Nest_name;
// to avoid the use of fully
// qualified name
// main namespace
namespace Main_name
{
    // nested namespace
    namespace Nest_name
    {
        class Newsco_1
        {
            // Constructor of nested namespace class Newsco_1
            public Newsco_1() {
                Console.WriteLine("Nested Namespace Constructor");
            }
        }
    }
}
// Driver Class
class Driver
{
    // Main Method
    public static void Main(string[] args)
    {
        // accessing the Nested Namespace by using fully qualified name
        // "new" is used as Newsco_1() is the Constructor
        new Main_name.Nest_name.Newsco_1();
    }
}
```

最终输出将为

- Nested Namespace Constructor.

![](img/6b4a11430094ffae479912974fe57937_144_0.png)

## 泰勒与弗朗西斯

Taylor & Francis Group
http://taylorandfrancis.com

# C# 中的面向对象编程

## 本章内容

- 什么是 OOP
- OOP 的实现
- 封装和继承

我们在上一章中探讨了用户定义的类型，现在将讨论 C# 中的面向对象编程 (OOP)。这是一种编程结构，其中程序围绕对象进行排列，作为操作和逻辑的替代方案。这是一种使用不同编程语言集的设计，例如 C#。理解 OOP 概念可以帮助决定我们应该如何设计应用程序以及使用什么语言。





面向对象编程（OOP）中的一切都被组合为自给自足的“对象”。对象是执行一组相关活动的函数、变量和数据的组合。当对象执行这些活动时，它定义了对象的行为。此外，对象是类的实例。

与其他编程模型相比，OOP 提供了多种优势，例如：

- 程序的精确清晰的模块化方法提供了易于理解和维护的特点。
- 项目中构建的类和对象可以在整个项目中使用。
- 模块化方法允许不同模块独立存在，从而让多个开发人员可以共同处理不同模块。OOP 系统可以轻松地从小型系统升级到大型系统。
- 多个对象实例可以在没有任何干扰的情况下共存。
- 可以将问题领域中的对象映射到程序中的对象。
- 通过使用继承，我们可以肯定地消除冗余代码并扩展现有类的使用。
- 消息传递技术用于对象之间的通信，本质上使与外部系统的接口描述变得更加简单。
- 数据中心的设计方法帮助我们以可实现的形式捕获模型的更多细节。
- 基于对象将工作划分为项目非常轻松。
- 数据隐藏原则允许程序员构建安全程序，代码不能侵入程序的其他部分。

## 什么是 OOP

如上所述，OOP 是一种围绕对象而非动作或逻辑运行的编程模型。它使用户能够根据需求创建对象，然后创建方法来操作这些对象。

通过处理这些对象来获得所需结果，最终是 OOP 的目标。

## C# 编程中的基本原则概念

- 抽象。
- 多态。
- 封装。
- 继承。

抽象让你关注对象确切做什么，而不是它如何做，这是隐藏对象工作方式并以易于理解的方式显示对象信息的过程。多态是针对不同数据输入以不同方式使用运算符或运行的过程。封装向其他对象隐藏类的实现细节。继承是一种使用已解释的类来形成新类的方式。

## OOP 的结构

OOP 的构建块或结构包括以下内容：

- 类：是用户定义的数据类型，用作单个属性、方法和对象的设计。
- 对象：是使用精确定义的数据开发的类的示例。对象可以对应现实世界的对象或抽象实体。当类首先被定义时，描述是唯一定义的对象。
- 属性：在类模板中特别标记，表示对象的状态。对象通常在属性部分包含数据。类属性属于类本身。
- 方法：是在类中设置的函数，用于阐述对象的本质。类定义中包含的每个方法都以引用实例对象开头。此外，附加到对象的子例程称为实例方法。程序员通常应用方法来一次保存一个对象内部封装的功能。

在这里，类和对象是 OOP 的两个主要方面。

## 类

类是对象的集合，代表了共享相同属性和行为的对象的描述。它用于阐述一种对象的所有特征和行为。

一旦实例化，将生成一个对象，该对象具有类中定义的所有属性、方法和其他行为。

类不应与对象一起添加。类是程序员在设计时创建的对象的抽象概念。基于类的对象是类在运行时发生的具体实例。例如，Car 类将定义所有汽车都有品牌、型号和颜色。

类的语法和声明示例：

```
namespace ClassTest
{
    public class Vehicle
    {
        //your code goes here..
    }
}
```

## 实例化类

```
static void Main(string[] args)
{
    Vehicle car = new Vehicle();
    Console.WriteLine(car.ToString()); //
Outputs "ClassTest.Vehicle"
}
```

## 对象

对象是 C# OOP 程序的基本构建块。对象是方法和数据的组合。数据和方法称为对象的成员。在 OOP 程序中，我们开发对象。这些对象通过方法相互通信。每个对象可以发送消息、接收消息和处理数据。

创建对象有两个步骤。首先，我们定义一个类。类实际上是对象的模板。它是阐述类中所有对象共享的状态和行为的设计。一个类可以用来创建任意数量的对象。从类在运行时创建的对象称为该类的实例。

例如，“Car”通常具有汽车颜色、发动机、里程等共同元素。在 OOP 术语中，这些被称为类属性或 Bike 对象的属性。以下是一个对象示例：

```
public class Car
{
    //This is the class that include
    all properties and behavior of an object
Car //here are some properties of class
public string color;
public string engine;
public int mileage;
Car //here is some behavior of class
public string GetColor()
{
    return "red";
}
public int GetMileage()
{
    return 24;
}
}
```

现在，要访问 Car 类，我们需要创建 Car 类的对象，然后访问其方法和对象：

```
//It is also considered as an "Instance of
a Car Class"
Car objCar = new Car ();
//Accessing Car class methods
objCar.GetColor ();
objCar.GetMileage ();
```

## 方法

方法是在类体内定义的一种函数。它们用于执行对象属性的操作。方法为程序带来模块化。

方法在 OOP 范式的封装概念中很重要，这一点通过一个示例清晰地说明：我们可能在 AccessDatabase 类中有一个 Connect() 方法。我们不需要知道 Connect() 方法如何精确地连接到数据库。我们只知道它用于连接数据库。这在编程中划分职责时至关重要，尤其是在大型应用程序中。

对象将状态和行为分组，方法代表对象的行为部分：

```
using System;
public class Circle
{
    private int radius;
    public void SetRadius(int radius)
    {
        this.radius = radius;
    }
    public double Area()
    {
        return this.radius * this.radius *
        Math.PI;
    }
}
public class Methods
{
    static void Main()
    {
        Circle c = new Circle();
        c.SetRadius(5);
        Console.WriteLine(c.Area());
    }
}
```

代码示例中有一个 Circle 类。我们定义了两个方法。

- 1. private int radius：我们有一个成员字段。它是圆的半径。private 关键字是访问说明符。它说明该变量仅限于外部世界之外。如果我们想从外部修改此变量，应该使用公开可用的 SetRadius() 方法。这样，我们保护了数据。

- 2. public void SetRadius(int radius)

```
{
    this.radius = radius;
}
```

这是 SetRadius() 方法。这个变量是我们用来从方法访问成员字段的特殊变量。this.radius 是实例变量，而 radius 是局部变量，仅在 SetRadius() 方法内有效：

```
Circle c = new Circle();
c.SetRadius(5);
```

我们创建 Circle 类的实例，并通过在圆的对象上调用 SetRadius() 方法来设置其半径。我们必须在这里使用点运算符来调用方法：

```
public double Area()
{
    return this.radius * this.radius *
    Math.PI;
}
```

Area() 方法返回圆的面积。

## 封装

封装是将一个或多个项目封装在单个物理或逻辑包中的过程。在 OOP 方法论中，它阻止访问实现细节。





## 示例—封装

### 如何实现封装
我们可以通过使用 private 访问修饰符来实现封装，如下面的示例方法所示。

```csharp
private string GetEngineMakeFormula()
{
    string formula = "a*b";
    return formula;
}
```

```csharp
public class Car
{
    public int mileage = 65;
    public string color = "Black";
    private string formula = "a*b";

    // Its public - so accessible outside
    public int GetMileage()
    {
        return mileage;
    }

    // Its public - so accessible outside
    public string GetColor()
    {
        return color;
    }

    // Its private - so not accessible outside class
    private string GetEngineMakeFormula()
    {
        return formula;
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        Car objCar = new Car();
        Console.WriteLine("Car mileage is : " + objCar.GetMileage()); // accessible outside "Car"
        Console.WriteLine("Car color is : " + objCar.GetColor()); // accessible outside "Car"
        // we can't call this method as it is inaccessible outside "Car"
        // objBike.GetEngineMakeFormula(); // commented because we can't access it
        Console.Read();
    }
}
```

- 汽车里程数为：65。
- 汽车颜色为：黑色

## 抽象类

在 C# 中，抽象是通过抽象类实现的。抽象类通过 abstract 关键字声明。

在 C# 中，不允许创建抽象类的对象。换句话说，不能直接使用 new 运算符来使用抽象类。

包含 abstract 关键字及其部分方法（并非所有抽象方法）的类称为抽象基类。而包含 abstract 关键字及其所有方法的类称为纯抽象基类。

不允许在抽象类之外声明抽象方法。不允许将抽象类声明为 Sealed 类。

例如，我们继续以“汽车”为例，我们无法直接访问活塞，而是使用启动按钮来驱动活塞。想象一下，如果汽车制造商允许直接访问活塞，控制活塞的操作将非常困难。这就是汽车提供商将其内部实现与外部接口分开的原因。

```csharp
public class Car
{
    public int mileage = 24;
    public string color = "Black";
    private string formula = "a*b";

    // Its public - so accessible outside
    public int GetMileage()
    {
        return mileage;
    }

    // Its public - so accessible outside
    public string GetColor()
    {
        return color;
    }

    // Its private - so not accessible outside
    private string GetEngineMakeFormula()
    {
        return formula;
    }

    // Its public - so accessible outside
    public string DisplayMakeFormula()
    {
        // "GetEngineMakeFormula()" is private but accessible and limited to this class only
        return GetEngineMakeFormula();
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        Car objCar = new Car();
        Console.WriteLine("Car mileage is : " + objCar.GetMileage()); // accessible outside "Car"
        Console.WriteLine("Car color is : " + objCar.GetColor()); // accessible outside "Car"
        // we can't call this method as it is inaccessible outside "Car"
        // objCar.GetEngineFormula();
        GetMakeFormula(); // commented because we can't access it
        Console.WriteLine("Car color is : " + objCar.DisplayMakeFormula()); // accessible outside
        Console.Read();
    }
}
```

从上面的代码可以看出，必要的方法和属性通过 public 访问修饰符公开，而不必要的方法和属性通过 private 访问修饰符隐藏。这样，我们就可以在代码或 Web 应用程序中实现抽象。

## 继承

继承是一种使用已定义的类来创建新类的方式。新形成的类称为派生类；我们从中派生的类称为基类。继承的重要优点是代码复用和降低程序的复杂性。派生类（后代）会重写或扩展基类（祖先）的功能。下面通过一个示例来说明：

```csharp
using System;
public class Being
{
    public Being()
    {
        Console.WriteLine("Being is created");
    }
}

public class Human : Being
{
    public Human()
    {
        Console.WriteLine("Human is created");
    }
}

public class Inheritance
{
    static void Main()
    {
        new Human();
    }
}
```

在这个程序中，我们有两个类：一个基类 Being 和一个派生类 Human。派生类从基类继承：

- public class Human : Being

在 C# 中，我们使用冒号 (:) 运算符来创建继承关系：

- new Human();

我们实例化派生类 Human。

上面继承代码的输出将是：

- 已创建 Being
- 已创建 Human

可以看到，两个构造函数都被调用了。首先调用基类的构造函数，然后调用派生类的构造函数。

## 多态

多态可以描述为针对不同的数据输入以多种方式应用运算符或函数。

从实际角度来看，多态意味着如果类 B 继承自类 A，它不必继承类 A 的所有内容；这意味着它可以以不同的方式执行类 A 的某些操作。

多态还代表为派生类重新定义方法的能力。C# 中有两种多态：编译时多态和运行时多态。

编译时多态通过 C# 中的方法重载或运算符重载实现。它也称为静态绑定或早期绑定。让我们来看看编译时多态的示例：

```csharp
public class clsCalculation
{
    public int Add(int a, int b)
    {
        return a + b;
    }
    public double Add(int z, int x, int c)
    {
        return z + x + c;
    }
}
```

在上面的代码中，我们有一个名为“clsCalculation”的类，它有两个同名函数“Add”，但具有不同的输入参数。

第一个函数有两个参数，第二个函数有三个参数。因此，这种多态也称为方法重载。

这是编译时多态，因为编译器已经知道它正在链接什么类型的对象，将要调用什么方法。因此，在编译时链接方法也称为早期绑定。

运行时多态通过方法重写实现，也称为动态绑定或晚期绑定。运行时多态的示例如下：

```csharp
using System;
public abstract class Shape
{
    protected int x;
    protected int y;
    public abstract int Area();
}
public class Rectangle : Shape
{
    public Rectangle(int x, int y)
    {
        this.x = x;
        this.y = y;
    }
    public override int Area()
    {
    }
}
public class Square : Shape
{
    public Square(int x)
    {
        this.x = x;
    }
    public override int Area()
    {
        return this.x * this.x;
    }
}
public class Polymorphism
{
    static void Main()
    {
        Shape[] shapes = { new Square(5),
            new Rectangle(9, 4), new Square(12) };
        foreach (Shape shape in shapes)
        {
            Console.WriteLine(shape.Area());
        }
    }
}
```

在上面的程序中，我们有一个抽象 Shape 类。这个类派生出两个子类：Rectangle 和 Square。两者都提供了 Area() 方法的各自实现：

```csharp
public override int Area()
{
    return this.x * this.y;
}
...
public override int Area()
{
    return this.x * this.x;
}
```

Rectangle 和 Square 类都有各自的 Area() 方法实现。

```csharp
Shape[] shapes = { new Square(5),
    new Rectangle(9, 4), new Square(12) };
```




我们创建一个包含三个 Shapes 的数组。

```
foreach (Shape shape in shapes)
{
    Console.WriteLine(shape.Area());
}
```

你需要遍历每个形状并对其调用 Area() 方法。编译器会为每个形状返回最合适的方法。这定义了多态的本质。

## OOP 的实现

OOP 背后的主要思想是将数据和管理数据的方法放在一个单元中；这样的单元称为对象。所有 OOP 语言都提供帮助你实现面向对象模型的机制——封装、继承、多态和可重用性。²

## 封装

封装将代码和它所管理的数据结合在一起，并保持两者的安全。封装是一种保护工具，可防止容器外部的其他代码篡改代码和数据。

## 继承

继承是一个对象接收另一个对象属性的过程。当你需要升级现有类型的功能时，继承最有用。例如，所有 .NET 类都继承自 System.Object 类，因此一个类既可以包含新功能，也可以使用现有对象的类函数和特性。

## 多态

多态是一种允许一个接口用于一般动作类的特性。这个概念有时被定义为“一个接口，多个动作”。具体动作由情况的精确性质决定。

## 可重用性

一旦一个类被编写并调试，它就可以与其他程序员共享，用于他们自己的程序。这称为可重用性。程序员可以使用现有类，并在不优化它的情况下，如果需要，添加其他功能。

这个简单的单类控制台“Hello world”程序阐述了许多基本概念：

```
using System;
namespace oops
{
    //class definition
    public class SimpleHelloWorld
    {
        //Entry point of the program
        static void Main(string[] args)
        {
            //print "Hello world"
            Console.WriteLine("Hello World!");
        }
    }
}
```

在第 1 行，using 指令指示编译器，此源文件引用 System 命名空间内声明的类和构造。第 6 行的 public 关键字显示程序对其他应用程序或组件的可访问性范围。

在第 7 行，我们可以看到左花括号 ("{")，它指示 SimpleHelloWorld 类体的开始。类体中属于类的所有内容，如字段、属性和方法，都出现在左花括号和右花括号之间。Main() 方法中的 static 关键字表示该方法将在不实例化类的情况下实现。

## 编译程序

可以将 C# 程序编译为程序集或模块。如果程序包含一个带有 Main() 方法的类，则可以直接将其编译为程序集。该文件具有 ".exe" 扩展名。没有 Main() 方法的程序可以编译为模块，如下所示：

```
csc /target:module "program name"
```

然后，你可以按 F9 编译此程序，或者直接运行 C# 命令行编译器 (csc.exe) 针对源文件，如下所示：

```
csc oops.cs
```

## 类和对象

类可以被视为特殊的模板，你可以从中创建对象。每个对象都有自己的数据和用于操作和访问该数据的方法。类定义了该类的每个对象可以包含的数据和功能。

类声明由类头和类体组成。类头包含修饰符、特性和 class 关键字。类体封装了类的成员，即数据成员和成员函数。类声明的语法如下：

- 特性 可访问性修饰符 class 标识符: 基列表 (类体)

特性可以为类带来额外的上下文，就像形容词一样。下表列出了可访问性关键字：³

| 关键字 | 描述 |
|---|---|
| Public | 公共类在当前程序集和引用程序集中可见。 |
| Private | 在当前类内可见。 |
| Protected | 在当前类和派生类内可见。 |
| Internal | 在包含程序集内可见。 |
| Internal protected | 在包含程序集和当前类的派生类内可见。 |

此外，你可以使用修饰符来细化类的声明。下表列出了所有定义的修饰符：4

| 修饰符 | 描述 |
| --- | --- |
| Sealed | 类不能被派生类继承 |
| Static | 类仅包含静态成员 |
| Unsafe | 类包含一些不安全的构造，如指针。 |
| Abstract | 如果类是抽象的，则不会创建类的实例。 |

## 多类声明

有时，情况需要在单个命名空间中声明多个类。因此，不需要将单独的类添加到解决方案中。相反，你可以将新类引入现有的 program.cs 或另一个文件，如下所示：5

```
using System;
namespace oops
{
    class Program
    {
        public void MainFunction()
        {
            Console.WriteLine("Main class");
        }
        static void Main(string[] args)
        {
            //main class instance
            Program obj = new Program();
            obj.MainFunction();

            //other class instance
            demo dobj = new demo();
            dobj.addition();
        }
    }

    class demo
    {
        int x = 10;
        int y = 20;
        int z;

        public void addition()
        {
            z = x + y;
            Console.WriteLine("other class in Namespace");
            Console.WriteLine(z);
        }
    }
}
```

在此示例中，我们在 program.cs 文件的第 12 行创建了一个额外的类“demo”。之后，我们在第 6 到 11 行的 Main() 方法中，实例化 demo 类。

## 部分类

通常，一个类会占用一个文件。但是，当多个开发人员需要访问同一个类时，将类放在多个文件中可能很有帮助。partial 关键字允许一个类跨越多个源文件。编译时，部分类型的元素会被收集到一个程序集中。

定义部分类时有一些规则，如下所示：

- 部分类型必须具有相同的可访问性。
- "partial" 关键字位于每个部分类型之前。
- 如果部分类型被密封或省略，则整个类将是抽象的。

在以下示例中，我们包含两个文件 partialPart1.cs 和 partialPart2.cs，并在两个类中声明一个部分类 partialclassDemo：

```
partialPart1.cs
using System;
namespace oops
{
    public partial class partialclassDemo
    {
        public void method1()
        {
            Console.WriteLine("method from part1 class");
        }
    }
}
```

```
partialPart2.cs
using System;
namespace oops
{
    public partial class partialclassDemo
    {
        public void method2()
        {
            Console.WriteLine("method from part2 class");
        }
    }
}
```

最后，我们在 program.cs 文件中创建 partialclassDemo 的实例，如下所示：

```
Program.cs
using System;
namespace oops
{
    class Program
    {
        static void Main(string[] args)
        {
            //partial class instance
            partialclassDemo obj = new partialclassDemo();
            obj.method1();
            obj.method2();
        }
    }
}
```

## 静态类

静态类使用“static”关键字声明。如果类被声明为静态，则编译器永远不会创建该类的实例。所有成员字段、属性和函数都应声明为静态，并且它们通过类名直接访问，而不是通过类实例对象。为了举例说明：

```
using System;
namespace oops
{
    static class staticDemo
    {
        //static fields
        static int x = 10, y;
        //static method
        static void calcute()
        {
            y = x * x;
            Console.WriteLine(y);
        }
        static void Main(string[] args)
        {
            //function calling directly
            staticDemo.calcute();
        }
    }
}
```

## 构造函数和析构函数

构造函数是一种专门用于初始化字段的函数。构造函数与类同名。实例构造函数通过 new 运算符调用，并


不能以与其他成员函数相同的方式调用。有关构造函数的一些重要规则你需要知道：

- 没有构造函数的类具有一个隐式构造函数，称为默认构造函数，它是无参数的。
- 公共构造函数允许在当前程序集或引用的程序集中创建对象。
- 构造函数上只允许使用 extern 修饰符。
- 构造函数返回 void，但没有显式声明的返回类型。
- 构造函数可以有零个或多个参数。
- 类可以有多个构造函数，形式为默认构造函数、参数构造函数或两者兼有。

以下示例展示了 customer 类的一个构造函数：7

```
using System;
namespace oops
{
    class customer
    {
        // Member Variables
        public string Name;

//constructor for initializing fields
public customer(string fname,
string lname)
{
    Name = fname + " " + lname;
}
//method for displaying customer records
public void AppendData()
{
    Console.WriteLine(Name);
}
//Entry point
static void Main(string[] args)
{
    // object instantiation
    customer obj = new
    customer("Barack", "Obama");
    //Method calling
    obj.AppendData();
}
}
}
```

一旦实现 new 语句，就会调用默认构造函数。

## 静态构造函数

你创建静态构造函数来初始化静态字段。静态构造函数不会与 new 语句同时调用。它们在类首次被引用时调用。同时，静态构造函数存在某些限制，如下所示：

- 静态构造函数无参数。
- 静态构造函数不能重载。
- 静态构造函数未指定可访问性。

在以下示例中，customer 类具有一个初始化静态字段的静态构造函数，该构造函数在类在 Main() 第 26 行被引用时调用，如下所示：4

```
using System;
namespace oops
{
    class customer
    {
        // Member Variables
        static private int x;
        //constructor for static initializing fields
        static customer()
        {
            x = 10;
        }
        //method for get static field
        static public void getData()
        {
           Console.WriteLine(x);
        }
   //Entry point
static void Main(string[] args)
{
   //static Method calling
   customer.getData();
}
}
}
```

## 析构函数

析构函数方法的目的是清理未使用的对象和资源。析构函数在垃圾回收期间不会被调用。与构造函数类似，析构函数与类同名，但析构函数前加波浪号 (~)。析构函数存在一些限制，如下所示：

- 析构函数无参数。
- 析构函数不能重载。
- 析构函数不可继承。
- 析构函数可能会影响性能和效率。

以下是析构函数和 Dispose 方法的实现。首先，我们通过构造函数初始化字段，对该数据进行一些计算，并将其发送到控制台。但是在第 9 行，我们引入了析构函数，它调用 Dispose() 方法来释放所有资源。

```
using System;
namespace oops
{
    class customer
    {
        // Member Variables
        public int x, y;
        //constructor for initializing fields
        customer()
        {
            Console.WriteLine("Fields initialized");
            x = 10;
        }
        //method for get field
        public void getData()
        {
            y = x * x;
            Console.WriteLine(y);
        }
        //method to release resources explicitly
        public void Dispose()
        {
            Console.WriteLine("Fields cleaned");
            x = 0;
        }
y = 0;
}
//destructor
~customer()
{
    Dispose();
}
//Entry point
static void Main(string[] args)
{
    //instance created
    customer obj = new customer();
    obj.getData();
}
}
}
```

## 函数重载

函数重载是在类中运行同一函数的多个实现。重载方法具有相同的名称但不同的特定签名。参数的数量、参数的类型或两者都不应相同。函数不能仅基于不同的返回类型进行重载：

```
using System;
namespace oops
{
    class funOverload
    {
        public string name;

//overloaded functions
public void setName(string last)
{
    name = last;
}

public void setName(string first,
string last)
{
    name = first + " " + last;
}

public void setName(string first,
string middle, string last)
{
    name = first + " " + middle + " " + last;
}

//Entry point
static void Main(string[] args)
{
    funOverload obj = new funOverload();

    obj.setName("barack");
    obj.setName("barack ", "obama");
    obj.setName("barack ", "hussian", "obama");
}
}
```

在第 3、4 和 5 行，我们定义了三个名称相同但参数不同的方法。在 Main() 中，你创建类的实例，并通过 obj 在第 7、8 和 9 行调用函数 setName()，然后 intellisense 将自动显示前向签名。

## 虚方法

通过将基类函数声明为 virtual，允许该函数在任何派生类中被重写。虚函数的思想是根据需要在派生类中重新定义基类方法的实现。如果基类中的方法是 virtual，则需要在派生类中使用 override 关键字。成员字段和静态函数都不能声明为 virtual。以下示例演示：

```
using System;
namespace oops
{
    class myBase
    {
        //virtual function
        public virtual void VirtualMethod()
        {
            Console.WriteLine("virtual method defined in the base class");
        }
    }

    class myDerived : myBase
    {
        //redefining the implementation of base class method
        public override void VirtualMethod()
        {
            Console.WriteLine("virtual method defined in the Derived class");
        }
    class virtualClass
    {
        static void Main(string[] args)
        {
            // class instance
            new myDerived().VirtualMethod();
            Console.ReadKey();
        }
    }
}
```

## 隐藏方法

如果在基类和派生类中都声明了具有相同签名的方法，但这些方法分别未声明为 virtual 和 override，则派生类版本被认为隐藏了基类版本。在大多数情况下，你需要重写方法而不是隐藏它们。否则，.NET 会自动生成警告。

在以下示例中，我们在 myBase 类中定义了 VirtualMethod()，但在派生类中未重写它，因此在这种情况下，编译器会生成警告。编译器会认为你正在隐藏基类方法。为了解决该问题，如果在派生类方法前加上 new 关键字，则编译器将选择最派生版本的方法：10

```
using System;
namespace oops
{
    class myBase
    {
        //virtual function
        public virtual void VirtualMethod()
        {
            Console.WriteLine("virtual method defined in the base class");
        }
    }

    class myDerived : myBase
    {
        // hiding the implementation of base class method
        public new void VirtualMethod()
        {
            Console.WriteLine("virtual method defined in the Derived class");
        }
        //still access the base class method
        base.VirtualMethod();
    }
class virtualClass
{
    static void Main(string[] args)
    {
        // class instance
        new myDerived().VirtualMethod();
        Console.ReadKey();
    }
}
}
```

## 抽象类

C# 允许使用 abstract 关键字声明类和函数。你无法创建抽象类的实例。抽象成员有自己的签名，但没有函数体，并且应在任何非抽象派生类中重写。抽象类主要用于继承。成员函数、属性和索引器可以是抽象的。具有一个或多个抽象成员的类也必须是抽象类。但是，静态成员不能是抽象的。

在以下示例中，我们声明了一个名为 Employees 的抽象类，其中包含一个没有实现的 displayData() 方法。然后我们在派生类中实现 displayData() 体。这里需要注意的是，我们必须在派生类中为抽象方法加上 override 关键字：

```
using System;
namespace oops
{
    //abstract class
    public abstract class Employees
```



{
    // abstract method with no implementation
    public abstract void displayData();
}
// derived class
public class test : Employees
{
    // abstract class method implementation
    public override void displayData()
    {
        Console.WriteLine("Abstract class method");
    }
}
class abstractClass
{
    static void Main(string[] args)
    {
        // class instance
        new test().displayData();
    }
}
}
}

## 密封类

密封类是抽象类的对立面。虽然抽象类会被继承并在派生类中细化，但密封类不能被继承。你可以创建密封类的实例。

假设你是一个类库的开发人员，类库中的某些类是可扩展的，而其他类则不可扩展，因此在这种情况下，这些类被标记为密封：

```csharp
using System;
namespace oops
{
    sealed class SealedClass
    {
        void myfun();
    }

    public class test : SealedClass // wrong. will give a compilation error
    {
    }
}
```

## 接口

接口是一组必须在派生类中实现的相关函数。接口与抽象类相似。首先，这两种类型都必须被继承；其次，你都不能创建其实例。虽然存在以下几点差异。

- 抽象类可以包含一些实现，但接口不能。
- 接口只能继承其他接口，但抽象类可以继承其他类和接口。
- 抽象类可以包含构造函数和析构函数，但接口不能。
- 抽象类包含字段，但接口不包含。

同时，使用接口时，派生类型仍然可以继承另一种类型，且接口比抽象类更直观。请参阅以下示例：12

```csharp
using System;
namespace oops
{
    // interface
    public interface xyz
    {
        void methodA();
        void methodB();
    }

    // interface method implementation
    class test : xyz
    {
        public void methodA()
        {
            Console.WriteLine("methodA");
        }
        public void methodB()
        {
            Console.WriteLine("methodB");
        }
    }
    class interfaceDemo
    {
        static void Main(string[] args)
        {
            test obj = new test();
            obj.methodA();
            obj.methodB();
        }
    }
}
```

12 https://www.c-sharpcorner.com/UploadFile/84c85b/object-oriented-programming-using-C-Sharp-net/, C-sharpcorner

## 封装与继承

封装被定义为将数据封装在一个单元中。它是将代码与其操作的数据缝合在一起的机制。不同的是，封装是一个保护屏障，防止屏障外部的代码访问数据。

从技术上讲，在封装中，类的变量或数据对任何其他类都隐藏，只能通过声明它们的类的任何成员函数获得。

可以通过以下方式实现封装：将类中的所有变量声明为私有，并使用类中的 C# 属性来设置和获取变量的值。例如：13

```csharp
// C# program to illustrate encapsulation
using System;
public class DemoEncap {
    // private variables declared
    // these can only be accessed by
    // public methods of class
    private String studentName;
    private int studentAge;

    // using accessors to get and
    // set the value of studentName
    public String Name
    {
        get
        {
            return studentName;
        }

        set
        {
            studentName = value;
        }
    }

    // using accessors to get and
    // set the value of studentAge
    public int Age
    {
        get
        {
            return studentAge;
        }

        set
        {
            studentAge = value;
        }
    }
}

// Driver Class
class GFG {
    // Main Method
    static public void Main()
    {
        // creating object
        DemoEncap obj = new DemoEncap();

        // calls set accessor of the
        // property Name,
        // and pass "Ankita" as value of the
        // standard field 'value'
        obj.Name = "Ankita";

        // calls set accessor of the
        // property Age,
        // and pass "21" as value of the
        // standard field 'value'
        obj.Age = 21;

        // Displaying values of the
        // variables
        Console.WriteLine("Name: " + obj.Name);
        Console.WriteLine("Age: " + obj.Age);
    }
}
```

- 输出：
    - Name: Ankita
    - Age: 21

在上述程序中，类 DemoEncap 是封装的，因为变量被声明为私有。为了访问这些私有变量，我们使用 Name 和 Age 访问器，它们包含 get 和 set 方法来检索和设置私有字段的值。访问器被定义为公共，以便可以在其他类中访问。

## 封装的优点

- 数据隐藏：用户将不知道类的内部实现。[14] 用户将看不到类如何在变量中存储值。
- 灵活性更高：你可以根据要求将类的变量设置为只读或只写。如果希望变量为只读，则代码中只需使用 Get 访问器。如果希望变量为只写，则代码中只需使用 Set 访问器。
- 可重用性：封装还提高了可重用性，并且易于根据新要求进行更改。
- 测试代码易于进行：封装的代码易于进行单元测试。

## 继承

我们之前已经讨论过继承，并将其描述为将一个类的所有属性获取到另一个类的过程。具体来说，有两个类，分别称为基类和派生类。基类充当父类，我们希望将该类的属性或方法继承到另一个类。

派生类被视为子类，用于继承基类或父类的属性和方法。它允许重复使用相同的代码，而无需再次定义相同的属性。

### C# 中的继承类型

C# 中有不同类型的继承：

- 1. 单级继承：在单继承中，只有一个基类和一个派生类。这意味着子类将继承父类的属性并使用它们。例如：15

```csharp
class BaseClass
{
    public void hello()
    {
        Console.WriteLine("Parent's Hello Method");
    }
}
class ChildClass : BaseClass
{
    public void World()
    {
        Console.WriteLine("Child's World Method");
    }
}
```

- 2. 多级继承：在这种继承类型中，只有一个基类，并且有多个派生类可用。如果使用另一个派生类创建一个类，则称为多级继承。示例：

```csharp
class BaseClass
{
    public void hello()
    {
        Console.WriteLine("Parent's Hello Method");
    }
}
class ChildClass : BaseClass
{
    public void World()
    {
        Console.WriteLine("Child's World Method");
    }
}
class SecondChildClass : ChildClass
{
    public void Hi ()
    {
    }
}
```

- 3. 多重继承：在这种继承类型中，可以通过多个接口而不是类来实现。简单来说，C# 不支持多重继承，但如果你想实现它，则只能通过接口来实现。例如：

- 接口 A []
- 接口 B []
- 类 C: A, B []

- 4. 层次继承：在这种继承类型中，有一个父类，其他派生类继承同一个父类以实现这种继承。为了说明：

```csharp
class BaseClass
{
    public void hello()
    {
        Console.WriteLine("Parent's Hello Method");
    }
}
class ChildClass : BaseClass
{
    public void World()
    {
        Console.WriteLine("Child's World Method");
    }
}
```





```
}
class SecondChildClass : BaseClass
{
    public void Hi ()
    {
    }
}
```

## C# 中继承的优势

以下是继承的主要优势：

- 它减少了代码冗余。
- 它还减少了源代码和文件的大小。
- 它有助于提供代码的可扩展性。
- 由于代码分为基类和子类，因此易于管理。
- 当基类成员被派生类继承时，私有成员在派生类中不可访问。
- 它不支持多重继承，但可以通过接口实现。
- 它有助于实现多态性，允许对象表示多种类型。

以下是继承的基本特征：

- 继承可用于防止类的直接实例化，为此使用了 abstract 关键字。
- 基类成员可以在派生类中访问，但私有成员除外。
- 基类成员可以在派生类中继承，但构造函数和析构函数除外。
- 在 C# 中，基类的虚方法需要在派生类中使用 override 关键字。
- 在 C# 中，可以使用 sealed 关键字声明类以防止其被继承。
- 如果继承的成员需要在派生类中使用相同的名称和签名隐藏，则该方法需要使用 new 关键字定义。

## 为什么使用继承以及它如何简化工作？

它使工作变得容易，因为它有助于避免方法调用的混淆，即不清楚正在调用哪个类的方法。它提高了代码的可重用性，并通过减少源代码行数使文件更轻量。这使得代码冗余更少，并且在不同类中使用更加灵活。它保持了程序的结构，有助于轻松阅读代码。

## 结论

总而言之，继承是所有面向对象语言（包括 C#）中最广泛使用的 OOP 概念。它帮助开发人员完成许多任务，并使代码更易读、更易于理解。

多态性是另一个伟大的概念，只能通过继承来实现。大多数问题都通过这两个概念协同工作得到了解决。

继承需要非常谨慎地使用，因为如果数据成员未被正确使用并为其分配内存，则会影响应用程序的性能。同时，编程或开发应用程序中使用了多种继承级别。它可以用于任何类型的应用程序，例如基于 Web 或基于桌面的应用程序。通常取决于开发人员如何以及在哪里使用继承，因为它提供了大量的灵活性、功能，并有助于实现特定的代码目标。

# C# 中的泛型

## 本章内容

- 什么是泛型
- 泛型类型和方法
- 泛型中的协变和逆变

在上一章中，我们介绍了面向对象编程（OOP）及其实现，现在，我们将讨论泛型及其类型和方法。“Generic”一词的意思是“不确定的”。简单来说，它是表示元素的一种通用形式。在快速变化的软件世界中，泛型解决方案显然是当务之急。我们需要的是一种全面的解决方案，可以简单地解决多个性质相似的问题，而无需对解决方案进行任何更改。同样，在开发代码时，我们可能会以同样的方式遇到多种数据类型。例如，代码中有一组字符串。在其中，我们使用列表的内置功能执行某些操作。不仅如此，代码中还有一个整数列表，我们可以完全自由地使用列表的内置功能来运行操作。

所以，想象一下需要实现一个用户定义的功能，并且它必须熟悉并适用于所有原始和用户定义的数据类型。因此，需要开发一个类似于 List（随 C# 集合提供）的泛型类，并且它应该包含列表中具有的方法（Add、AddRange、Where 等）。并且这些方法必须与新类使用相同的数据类型集合一起工作。

那么，如何创建一个在运行时分配数据类型并执行其部分方法的用户定义类？C# 带有一个名为 Generics 的功能，为我们提供了这个问题的答案。

## 什么是泛型

泛型是一个类，它允许用户使用占位符定义类和方法。泛型被纳入 C# 语言的 2.0 版本。使用泛型的基本思想是让类型（Integer、String……等等，以及用户定义的类型）作为类、方法和接口的参数。集合的一个主要限制是缺乏有效的类型检查。这实际上意味着你可以将任何对象放入集合中，因为 C# 编程语言中的所有类都继承自 object 基类。这实际上损害了类型安全，并与 C# 作为类型安全语言的基本定义相矛盾。不仅如此，使用集合会带来显著的性能开销，形式为添加或从集合中检索对象所必需的隐式和显式类型转换。

为了直接解决类型安全问题，.NET 框架提供了泛型，用于创建结构、类、方法和接口，这些结构、类、方法和接口为其使用的类型提供占位符。泛型通常用于为引用类型和值类型创建类型安全的集合。.NET 框架在 System.Collections.Generic 命名空间中提供了一组广泛的接口和类，用于实现泛型集合。

## 泛型的特征

泛型是一种以多种方式增强程序的技术，例如：

- 它允许你在代码性能、重用性和类型安全方面进行优化。
- 你可以创建自己的泛型方法、类、接口和委托。
- 你可以创建泛型集合类。.NET Framework 类库在 System.Collections.Generic 命名空间中包含许多新的泛型集合类。
- 你将在运行时获取有关泛型数据类型中使用的类型的信息。

泛型类型有一些重要特征，使其区别于传统的非泛型类型，如下所示：

- 类型安全。
- 性能。
- 二进制代码重用。

## 类型安全

类型安全是泛型最重要的特性之一。在非泛型 ArrayList 类中，如果使用对象，则任何类型都可以附加到集合中，有时会导致严重问题。以下示例指出，将整数、字符串和对象添加到 ArrayList 类型的集合中：

```
ArrayList obj = new ArrayList();
obj.Add(50);
obj.Add("dog");
obj.Add(new TestClass());
```

现在，如果集合使用整数元素遍历 foreach 语句，编译器会接受代码，但因为集合中的所有元素都不是整数，因此会发生运行时异常：

```
foreach(int i in obj)
{
    Console.WriteLine(i);
}
```

编程中的经验法则是错误应尽早检测出来。使用泛型类 Test<T>，泛型类型 T 定义了允许的类型。使用 Test<int> 定义时，只能将整数类型添加到集合中。编译器不会编译代码，因为 Add() 方法具有无效参数，如下所示：

```
Test<int> obj = new Test<int> ();
obj.Add(50);
obj.Add("Dog"); //compiler error
obj.Add(new TestClass() ); //compiler error
```

## 性能

泛型的另一个关键组件是其性能。将值类型与非泛型集合类一起使用时，通常会在值类型转换为引用类型后产生装箱和拆箱开销。

在下一个示例中，ArrayList 类存储对象，Add() 方法设置为保存某个整数类型参数。因此，整数值被装箱。当使用 foreach 语句从 ArrayList 读取值时，会激活拆箱：

```
ArrayList obj = new ArrayList ();
obj.Add(50); //boxing- convert value type to reference type
int x = (int)obj[0]; //unboxing
foreach(int i in obj)
{
Console.WriteLine(i); // unboxing
}
```





泛型比其他集合（如 ArrayList）更快。不使用对象，而是将 TestClass<T> 类的泛型类型定义为 int，因此编译器动态生成的类内部使用 int 类型。因此，不再发生如下所示的装箱和拆箱：

```
TestClass<int> obj = new TestClass<int>();
obj.Add(50); //No boxing
int x = obj[0]; // No unboxing
foreach(int i in obj)
{
    Console.WriteLine(i); //No unboxing
}
```

## 二进制代码复用

泛型提供了一种源代码保护。泛型类可以定义一次，并可用多种不同类型进行实例化。泛型可以在一种 CLR 支持的语言中定义，并从另一种 .NET 语言中使用。以下 TestClass<T> 分别使用 int 和 string 类型进行实例化：

```
TestClass<int> obj = new TestClass<int>();
obj.Add(50);

TestClass<string> obj1 = new TestClass<string>();
obj1.Add("hello");
```

## 泛型方法

虽然大多数开发人员通常会使用基类库中现有的泛型类型，但完全可以构建自己的泛型成员和自定义泛型类型。本示例的主要目标是构建一个交换方法，该方法可以使用单个类型参数对任何可能的数据类型（基于值或基于引用）进行操作。由于交换算法的特性，传入的参数将通过 ref 关键字按引用传递：

```
using System;
using System.Collections.Generic;
namespace GenericApp
{
    class Program
    {
        //Generic method
        static void Swap<T>(ref T a, ref T b)
        {
            T temp;
            temp = a;
            a = b;
            b = temp;
        }
        static void Main(string[] args)
        {
            // Swap of two integers.
            int a = 40, b = 60;
            Console.WriteLine("Before swap:\n{0}, {1}", a, b);
            Swap<int>(ref a, ref b);
            Console.WriteLine("After swap: {0}, {1}", a, b);
            Console.ReadLine();
        }
    }
}
```

## 泛型类和方法

C# 还具有不是为特定类型制作的类和方法，但可以与任何通用类型一起使用。

通常为此目的使用 <> 角括号。假设我们设置了带有 <T> 的类或方法，并在方法或类内部对 T 运行每个操作。在调用时添加了一个整数——<int>，那么类或方法内部的 T 将在编译时更改为采用 int。让我们来看看泛型类：

```
using System;
class Generic<T>
{
    private T genericVariable;
    public Generic(T genericValue)
    {
        this.genericVariable = genericValue;
    }
    public void Display()
    {
        Console.WriteLine(this.genericVariable);
    }
}
class Test
{
    static void Main(string[] args)
    {
        Generic<int> g = new Generic<int>(5);
        Generic<string> g1 = new Generic<string>("CodesDope");
        g.Display();
        g1.Display();
    }
}
```

- 输出：CodesDope

在上面的示例中，我们定义了一个泛型类——class Generic<T>。在类中，我们将 T 视为普通数据，并声明了类型为 T 的变量——private T genericVariable。

另外，在构造函数中，我们接受一个类型为 T 的变量——public Generic(T genericValue)。稍后，请确保在创建类的对象时确定 T 的类型。

Generic<int> g = new Generic<int>(5); → 这里，T 的类型是整数。因此，T 在类定义内部将变为 int。

Generic<string> g1 = new Generic<string>("CodesDope"); → 在对象 g1 中，T 是 string。因此，T 在类定义内部将变为 string。

实现 Generic<int> g = new Generic<int>(5); 后，泛型类将类似于：

```
class Generic
{
    private int genericVariable;
    public Generic(int genericValue)
    {
        this.genericVariable = genericValue;
    }
    public void Display()
    {
        Console.WriteLine(this.genericVariable);
    }
}
```

让我们再看一个示例：

```
using System;
class Generic<T, U>
{
    public T GenericVariableFirst
    {
        get;
        set;
    }
    public U GenericVariableSecond
    {
        get;
        set;
    }
}
class Test
{
    static void Main(string[] args)
    {
        Generic<int, string> g = new Generic<int, string>();
        g.GenericVariableFirst = 10;
        g.GenericVariableSecond = "abc";
        Console.WriteLine(g.GenericVariableFirst);
        Console.WriteLine(g.GenericVariableSecond);
    }
}
```

10
abc

在此示例中，我们定义了类以用于 class Generic<T, U>。另外，在创建对象时，我们将 T 设置为 int，U 设置为 string——Generic<int, string> g。

## C# 约束

在上面的示例中，我们使用了占位符 T，该占位符可以是任何类型。在 C# 中，我们还可以使用 where 关键字约束占位符的类型。假设我们定义了一个类如下：

```
class ClassName<T> where T: class
```

在这种情况下，T 只能是引用类型，如 class、string 等。如果尝试其他类型，将会出错。这里，where T: class 中的 class 表示 T 可以是引用类型。让我们看下面的表格，了解另一种约束类型。

| 约束 | 描述 |
| :--- | :--- |
| Class | 必须是引用类型 |
| Struct | 必须是值类型 |
| new() | 必须具有公共无参数构造函数 |
| BaseClassName | 必须派生自 BaseClassName 类 |
| InterfaceName | 必须实现 InterfaceName 接口。 |
| U | 必须是或派生自为 U 提供的参数。 |

现在让我们通过以下示例说明这些类型：

```
using System;
class Generic<T> where T: class
{
    public T GenericVariable
    {
        get;
        set;
    }
}

class Test
{
    static void Main(string[] args)
    {
        Generic<int> g = new Generic<int>();
        g.GenericVariable = 10;
        Console.WriteLine(g.GenericVariable);
    }
}
```

在上面的示例中，我们使用 class 约束占位符只能采用引用类型，并尝试使用整数为占位符创建对象。由于 int 是值类型，编译代码时出现了错误。

让我们尝试使用引用类型。

```
using System;
class Generic<T> where T: class
{
    public T GenericVariable
    {
        get;
        set;
    }
}
class Test
{
    static void Main(string[] args)
    {
        Generic<string> g = new Generic<string>();
        g.GenericVariable = "CodesDope";
        Console.WriteLine(g.GenericVariable);
    }
}
```

在此示例中，我们尝试了 string（一种引用类型），因此代码编译成功。

## C# 多重约束

我们还可以有多个约束。让我们看一个示例：

```
using System;
class Generic<T, U> where T: class where U: struct
{
    public T GenericVariableFirst
    {
        get;
        set;
    }
    public U GenericVariableSecond
    {
        get;
        set;
    }
}
class Test
{
    static void Main(string[] args)
    {
        Generic<string, int> g = new Generic<string, int>();
        g.GenericVariableFirst = "CodesDope";
        g.GenericVariableSecond = 10;
        Console.WriteLine(g.GenericVariableFirst);
        Console.WriteLine(g.GenericVariableSecond);
    }
}
```

此外，您可以派生泛型类以创建其子类。让我们通过一个示例来说明：

```
using System;
class Generic<T>
{
    public T GenericVariable
    {
        get;
        set;
    }
}
class Derived: Generic<int>
{
}
class Test
{
    static void Main(string[] args)
    {
        Derived d = new Derived();
    }
}
```

在此示例中，我们创建了一个子类并在传递时传入了 int。class Derived : Generic<int>。

## 泛型类型和方法

泛型类型和方法在视觉上易于区分，因为它们在名称后始终带有角括号（< 和 >）。这些包括逗号分隔的参数或参数列表。这里的参数/参数区别与方法相同：声明指定参数列表。当您决定应用方法或类型时，您为这些参数提供参数。因此，List<T> 定义单个类型参数 T，而 List<int> 为该参数提供类型实参 int。

类型参数可以按喜好命名，但需遵循 C# 中标识符的常规约束。当只有一个参数时，通常但不普遍地使用 T。对于多参数泛型，您往往会看到稍微更具描述性的名称。

## 泛型类型

类、接口和结构体都可以是泛型。结构体和接口的语法相似：类型名称是



紧随其后的是类型参数列表。定义泛型类：

```csharp
public class NamedContainer<T>
{
    public NamedContainer(T item, string
        name)
    {
        Item = item;
        Name = name;
    }

    public T Item { get; }
    public string Name { get; }
}
```

在类体中，我们可以在通常会看到类型名称的任何地方使用类型参数 `T`。在此示例中，我们将其用作构造函数参数的类型，也用作 `Item` 属性的类型。我们也可以定义类型为 `T` 的字段。

上面示例中的类（如同任何泛型类型一样）定义的并不是一个完整类型。泛型类型声明不受约束，这意味着必须填充类型参数才能生成完整类型。当提供类型实参时，结果有时被称为构造类型。

你可以在任何使用普通类型的地方使用构造泛型类型。例如，你可以将其用作方法参数和返回值、字段或属性的类型。你甚至可以将其用作另一个泛型类型的类型实参。

```csharp
// ...where a, and b come from in the Example.
var namedInts = new List<NamedContainer<int>>() { a, b };
var namedNamedItem = new NamedContainer<NamedContainer<int>>(a, "Wrapped");
```

我们为 `NamedContainer<T>` 提供的每种不同类型作为实参都会构造出一个不同的类型。基本上这意味着 `NamedContainer<int>` 与 `NamedContainer<string>` 是不同的类型。这就是为什么使用 `NamedContainer<int>` 作为另一个 `NamedContainer` 的类型实参不会产生冲突，正如示例最后一行所说明的那样。

由于每种不同的类型实参集都对应一个不同的类型，在大多数情况下，同一泛型类型的不同形式之间不存在隐式兼容性。你不可能将 `NamedContainer<int>` 转换为 `NamedContainer<string>` 类型的变量，反之亦然。这两种类型无法调和是合理的，因为 `int` 和 `string` 是截然不同的类型。

然而，如果我们使用 `object` 作为类型实参呢？你可以将几乎任何东西放入 `object` 变量中。如果包含一个参数类型为 `object` 的方法，传递 `string` 是可以接受的，因此你可能会期望接受 `NamedContainer<object>` 的方法与 `NamedContainer<string>` 兼容。但这行不通，不过某些泛型类型（明确地说，是接口和委托）可以声明需要这种兼容性关系。支持这种机制的（称为协变和逆变）与类型系统的继承机制密切相关。

类型参数的数量构成了泛型类型身份的一部分。这使得只要类型参数不同，就可以引入多个同名类型。也就是说，你可以定义一个名为 `Operation<T>` 的泛型类，然后定义另一个类 `Operation<T1, T2>`，以及 `Operation<T1, T2, T3>`，等等，全部位于同一命名空间中，而不会引入任何歧义。使用这些类型时，从实参的数量就能清楚地看出指的是哪种类型——例如，`Operation<int>` 使用第一个，而 `Operation<string, double>` 使用第二个。按照同样的模式，非泛型的 `Operation` 类与同名的泛型类型也截然不同。

我的 `NamedContainer<T>` 示例不会影响其类型实参 `T` 的实例——它从不调用 `T` 的任何方法，也不使用 `T` 的任何属性或其他成员。它所做的只是接受一个 `T` 作为构造函数参数，并将其存储起来以供后续检索。.NET 类库中的许多泛型类型也是如此——我们提到过一些集合类，它们都是围绕“包含数据以供后续检索”这一主题的变体。原因很简单：泛型类可能需要处理任何类型，因此对其类型实参能计算的内容很少。不过，你可以对其进行修改，并为类型实参指定约束。

## 约束

C# 允许你声明类型实参必须满足特定要求。例如，假设你希望能够按需创建类型的新实例。示例展示了一个提供延迟构造的简单类——它通过静态属性公开实例，但直到首次读取该属性时才尝试构造该实例。下面的示例展示了如何创建参数化类型的新实例：

```csharp
public static class Deferred<T>
    where T : new()
{
    private static T _instance;

    public static T Instance
    {
        get
        {
            if (_instance == null)
            {
                _instance = new T();
            }
            return _instance;
        }
    }
}
```

要激活此类，你需要为作为 `T` 实参提供的任何类型构造一个实例。`get` 访问器使用 `new` 关键字。由于它不传递任何参数，因此要求 `T` 提供一个无参数构造函数。但并非所有类型都有，所以如果我们尝试使用没有合适构造函数的类型作为 `Deferred<T>` 的实参，编译器必然会拒绝它。约束位于类的开括号之前，并以 `where` 关键字开头。上面示例中的 `new()` 约束声明 `T` 必须提供一个零参数构造函数。

## 类型约束

你可以将类型参数的实参约束为匹配特定类型。例如，你可以使用此方式要求实参类型实现某个接口。让我们来看看这种语法：

```csharp
using System;
using System.Collections.Generic;

public class GenericComparer<T> : IComparer<T>
    where T : IComparable<T>
{
    public int Compare(T x, T y)
    {
        return x.CompareTo(y);
    }
}
```

在描述此示例如何利用类型约束之前，让我们简要说明其目的。这个类充当了 .NET 中两种值比较风格之间的桥梁。某些数据类型有自己的比较逻辑，但有时将比较作为其类中实现的独立函数更有用。这两种风格由 `IComparable<T>` 和 `IComparer<T>` 接口表示，它们都是类库的一部分。该接口定义了一个 `Compare` 方法，该方法接受两个参数，如果第一个参数小于、等于或大于第二个参数，则返回负数、0 或正数。`IComparable<T>` 非常相似，但其 `CompareTo` 方法只接受一个参数，因为使用此接口时，你是在要求一个实例将其自身与另一个实例进行比较。

.NET 类库中的某些集合类要求你提供一个 `IComparer<T>` 以支持排序等排序操作。它们使用由单独对象进行比较的模型，因为这相对于 `IComparable<T>` 模型提供了两个优势。首先，它允许你使用不实现 `IComparable<T>` 的数据类型。其次，它让你访问不同的排序顺序。因此 `IComparer<T>` 是更灵活的模型。但是，如果你使用实现 `IComparable<T>` 的数据类型，只需使用专为这种场景设计的 .NET 功能：`Comparer<T>.Default`。如果 `T` 实现 `IComparable<T>`，该属性将返回一个 `IComparer<T>`，它正好能完成你想要的操作。因此在实践中，你不必编写上面示例中的代码，因为 Microsoft 已经为你编写好了。

同时，接口约束有些不寻常。如果方法需要特定参数实现特定接口，通常不需要泛型类型约束。你可以直接将该接口用作参数类型，这样它就不会编译通过：

```csharp
public class GenericComparer<T> : IComparer<T>
{
    public int Compare(IComparable<T> x, T y)
    {
        return x.CompareTo(y);
    }
}
```

编译器会抱怨我们没有实现 `IComparer<T>` 接口的 `Compare` 方法。上面的示例有一个 `Compare` 方法，但其签名不正确——第一个参数应该是 `T`。

```csharp
public class GenericComparer<T> :
    IComparer<T>
{
    public int Compare(T x, T y)
    {
        return x.CompareTo(y);
    }
}
```

这也会编译失败，因为编译器找不到我们试图使用的 `CompareTo` 方法。示例中对 `T` 的约束使编译器知道该方法到底是什么。

类型约束不必是接口。你可以使用任何类型。例如，你可以将特定实参约束为始终派生自特定基类。此外，你还可以用另一个类型参数来定义一个类型参数的约束：

```csharp
public class Foo<T1, T2>
    where T1 : T2
{
    ...
}
```

类型约束非常具体——它们要么要求特殊的继承关系，要么要求实现特定接口。不过，你可以定义稍微不那么具体的约束。




## 引用类型约束

基本上，你可以将类型参数约束为引用类型。只需使用关键字 class 而不是类型名即可。如果你使用的是 C# 8.0，并且处于启用可为 null 的注释上下文中，则此注释的含义会发生变化：它要求类型参数必须是非可为 null 的引用类型。如果你同时指定了 class，则类型参数可以是可为 null 或非可为 null 的引用类型。标准语法：

```
public class Bar<T>
    where T : class
...
```

此约束阻止使用 int、double 或任何 struct 等值类型作为类型参数。它的存在使你的代码能够完成三件原本不可能的事情。首先，这意味着你可以添加代码来测试相关类型的变量是否为 null。其次，你可以将其用作运算符的目标类型。这只是第一个功能的一种变体——as 关键字需要引用类型，因为它可以产生 null 结果。

引用类型约束允许的第三个功能是能够使用某些其他泛型类型。对于泛型代码来说，将其一个类型参数作为另一个泛型类型的参数通常很有用。如果该其他类型指定了约束，则你需要在你的类型参数上放置相同的约束。因此，如果某个其他类型指定了 class 约束，这可能要求你以相同的方式约束你的一个参数。

当然，这确实引发了一个问题：你使用的类型为什么一开始就需要这个约束。原因是，有时你只需要类型参数是引用类型——有些情况下，泛型方法可能在没有 class 约束的情况下也能编译，但如果与值类型一起使用，它将无法正确工作。

创建我们正在测试的类的实例，并且还需要一个或多个假对象来充当被测试对象想要交互的真实对象的替身的测试。使用这些替身可以最大限度地减少单个测试必须执行的代码量，并可以更轻松地验证被测试对象的行为：

```
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;

public class TestBase<TSubject, TFake>
    where TSubject : new()
    where TFake : class
{
    public TSubject Subject { get; private set; }
    public Mock<TFake> Fake { get; private set; }

    [TestInitialize]
    public void Initialize()
    {
        Subject = new TSubject();
        Fake = new Mock<TFake>();
    }
}
```

为测试目的构建模拟对象有多种方法。你可以编写实现与真实对象相同接口的新类，但第三方库可以生成它们。这样的一个库叫做 Moq，上面示例中的 Mock<T> 类正是来自这里。它能够为任何接口或任何非密封类生成假实现。默认情况下，它还会为所有成员提供空实现，如果需要，你可以配置更有趣的行为。

此外，Moq 在运行时生成一个类型，如果 T 是接口，则生成的类型将实现它，而如果 T 是类，则生成的类型将从中派生。

简单来说，如果你想将自己的一个类型参数作为指定约束的泛型的类型参数，则需要在你的类型参数上指定相同的约束。

## 值类型约束

正如你可以将类型参数约束为引用类型一样，你也可以将其约束为值类型。上面的示例显示，语法与引用类型约束类似，但使用 struct 关键字。让我们看看要求值类型的约束示例：

```csharp
public class Quux<T>
    where T : struct
    ...
```

在此之前，我们只在自定义值类型的上下文中见过 struct 关键字，但尽管看起来如此，此约束允许任何内置数值类型（如 int）以及自定义结构。

.NET 的 Nullable<T> 类型强制执行此约束。此类型存在的唯一原因是为那些原本无法保存 null 值的类型提供可为 null 性。因此，仅在值类型上使用此约束才有意义——引用类型变量已经可以设置为 null，而不需要此包装器。值类型约束阻止你在不需要的类型上使用 Nullable<T>。

## 带非托管约束的值类型

还可以将 unmanaged 指定为约束，它要求类型参数是值类型，并且不包含任何引用。这不仅意味着类型的所有字段都必须是值类型，而且每个字段的类型反过来也必须仅包含值类型字段，以此类推。在实践中，这意味着所有实际数据必须是固定内置类型集合之一或枚举类型。这主要是因为匹配非托管约束的类型可以安全且高效地传递给非托管代码。

## 非 null 约束

C# 8.0 引入了一种新的约束类型，not null，如果你添加了进一步的可为 null 的引用功能，则可以使用它。如果这样做，则允许值类型或非可为 null 的引用类型。

## 其他特殊类型约束

有时，将类型参数约束为这些类型之一很方便。这没有什么独特的诀窍：你可以简单地使用类型约束。所有委托类型都派生自 System.Delegate，所有枚举类型都派生自 System.Enum。因此，你可以编写一个类型约束，要求类型参数从其中之一派生。

```
public class RequireDelegate<T>
    where T : Delegate
{
}
```

```
public class RequireEnum<T>
    where T : Enum
{
}
```

## 多个约束

如果你想为单个类型参数强制执行多个约束，可以将它们放在列表中。但是，有一些顺序限制：如果你有引用或值类型约束，class 或 struct 关键字必须在列表中排在第一位。如果存在 new() 约束，它必须排在最后：

```
public class Spong<T>
    where T : IEnumerable<T>, IDisposable,
        new()
    ...
```

当你的类型有多个类型参数时，你为要约束的每个类型参数添加一个子句。

## 类型推断

C# 编译器通常用于推断泛型方法的类型参数。泛型方法类型参数推断的标准示例如下：

```
int[] values = { 1, 2, 3 };
int last = GetLast(values);
```

当提供这种看起来普通的方法调用时，如果没有可用的同名非泛型方法，编译器将开始查找其他泛型方法。

不过，在更复杂的情况下，情况会变得更加复杂。C# 规范大约有六页专门介绍类型推断算法。尽管如此，这一切都是为了支持一个目的：在类型参数多余时允许你省略它们。顺便说一句，类型推断始终在编译时运行，因此它基于方法参数的静态类型。

大量使用泛型且显式列出每个类型参数的 API 会使代码非常难以记住，因此通常依赖于类型推断。如果你使用匿名类型，则类型参数推断就变得必要，因为无法显式提供类型参数。

## 泛型中的协变和逆变

协变和逆变是指能够使用比最初指定的更派生的类型（更具体）或不那么派生的类型（不那么具体）的能力。泛型类型参数支持协变和逆变，以便在分配和使用泛型类型时提供更大的灵活性。

协变类型参数允许你进行看起来非常像普通多态的赋值，如以下代码所示：

```
IEnumerable<Derived> d = new List<Derived>();
IEnumerable<Base> b = d;
```

List<T> 类实现了 IEnumerable<T> 接口，因此 List<Derived>（Visual Basic 中的 List(Of Derived)）实现了 IEnumerable<Derived>。协变类型参数完成其余工作。

另一方面，逆变似乎违反直觉。下面的示例创建了类型为 Action<Base>（Visual Basic 中的 Action(Of Base)）的委托，然后将该委托分配给类型为 Action<Derived> 的变量：

```
Action<Base> b = (target) => { Console.WriteLine(target.GetType().Name); };
Action<Derived> d = b;
d(new Derived());
```

这可能看起来是反的，但它是可编译和运行的类型安全代码。lambda 表达式与其分配的委托匹配，因此它定义了一个接受一个 Base 类型参数且没有返回值的方法。生成的委托可以分配给类型为 Action<Derived> 的变量，因为 Action<T> 委托的类型参数 T 是逆变的。该代码是类型安全的，因为 T 指定了参数类型。当类型为 Action<Base> 的委托


当它被调用时，仿佛是类型为 Action<Derived> 的委托，其参数必须为 Derived 类型。此参数始终可以安全地传递给底层方法，因为该方法的参数为 Base 类型。

一般来说，协变类型参数可以用作委托的返回类型，而逆变类型参数可以视为参数类型。

基本上，协变和逆变统称为变体。未设置为协变或逆变的泛型类型参数称为不变。关于公共语言运行时中变体的事实摘要如下：

- 变体类型参数仅限于泛型接口和泛型委托类型。
- 泛型接口或泛型委托类型可以同时拥有协变和逆变类型参数。
- 变体仅适用于引用类型；如果为变体类型参数指定值类型，则该类型参数对于生成的构造类型是不变的。
- 变体不适用于委托组合。也就是说，给定类型为 Action<Derived> 和 Action<Base>（Visual Basic 中为 Action(Of Derived) 和 Action(Of Base)）的两个委托，你不能将第二个委托与第一个组合，尽管结果将是类型安全的。
- 变体允许将第二个委托分配给类型为 Action<Derived> 的变量，但委托只能在类型完全匹配时才能组合。

现在让我们来看下面的示例，以详细说明协变类型参数。该示例定义了两种类型：Base 具有一个名为 PrintBases 的静态方法，该方法接受 IEnumerable<Base>（Visual Basic 中为 IEnumerable(Of Base)）并打印元素。Derived 继承自 Base。该示例创建一个空的 List<Derived>（Visual Basic 中为 List(Of Derived)），并演示该类型可以在不进行强制转换的情况下传递给 PrintBases 并分配给类型为 IEnumerable<Base> 的变量。List<T> 实现 IEnumerable<T>，后者具有一个协变类型参数。

```csharp
using System;
using System.Collections.Generic;
class Base
{
    public static void PrintBases(IEnumerable<Base> bases)
    {
        foreach(Base b in bases)
        {
            Console.WriteLine(b);
        }
    }
}
class Derived : Base
{
    public static void Main()
    {
        List<Derived> dlist = new List<Derived>();
        Derived.PrintBases(dlist);
        IEnumerable<Base> bEnum = dlist;
    }
}
```

## 具有逆变类型参数的泛型接口

多个泛型接口具有逆变类型参数；例如：IComparer<T>、IComparable<T> 和 IEqualityComparer<T>。这些接口仅具有逆变类型参数，因此类型参数仅用作接口成员中的参数类型。

为了说明如何使用逆变类型参数，让我们来看下面的示例。该示例定义了一个带有 Area 属性的抽象（Visual Basic 中为 MustInherit）Shape 类。它还定义了一个实现 IComparer<Shape>（Visual Basic 中为 IComparer(Of Shape)）的 ShapeAreaComparer 类。IComparer<T>.Compare 方法的实现基于 Area 属性的值，因此可以使用 ShapeAreaComparer 按面积对 Shape 对象进行排序。

你还可以观察 Circle 类如何继承 Shape 并重写 Area。该示例创建一个 Circle 对象的 SortedSet<T>，使用接受 IComparer<Circle>（Visual Basic 中为 IComparer(Of Circle)）的构造函数。但是，示例传递的是 ShapeAreaComparer 对象（实现 IComparer<Shape>），而不是 IComparer<Circle>。当代码需要更派生类型（Circle）的比较器时，示例可以传递较不派生类型（Shape）的比较器，因为 IComparer<T> 泛型接口的类型参数是逆变的。

同时，该方法的参数类型（Shape）比正在传递的类型（Circle）派生程度低，因此调用是类型安全的。逆变使 ShapeAreaComparer 能够对任何单一类型的集合以及从 Shape 派生的类型的混合集合进行排序。⁸
⁸ https://csisolutions.wordpress.com/tag/generic-type/, Wordpress

```csharp
using System;
using System.Collections.Generic;

abstract class Shape
{
    public virtual double Area { get {
    return 0; }}
}

class Circle : Shape
{
    private double r;
    public Circle(double radius) { r = radius; }
    public double Radius { get { return r; } }
    public override double Area { get {
    return Math.PI * r * r; }}
}

class ShapeAreaComparer : System.Collections.Generic.IComparer<Shape>
{
    int IComparer<Shape>.Compare(Shape a,
    Shape b)
    {
    if (a == null) return b == null ?
    0 : -1;
    return b == null? 1 : a.Area.CompareTo(b.Area);
    }
}
class Program
{
    static void Main()
    {
        // You can pass ShapeAreaComparer,
        // which implements IComparer<Shape>,
        // even though the constructor for
        // SortedSet<Circle> expects
        // IComparer<Circle>, because type
        // parameter T of IComparer<T> is
        // contravariant.
        SortedSet<Circle> circlesByArea =
        new SortedSet<Circle>(new ShapeAreaComparer())
        { new Circle(7.2), new Circle(100), null, new Circle(.01) };
        foreach (Circle c in circlesByArea)
        {
            Console.WriteLine(c == null? "null" :
            "Circle with area " + c.Area);
        }
    }
}
/* This code example produces the following
output:
null
Circle with area 0.00031458979
Circle with area 162.8613162095
Circle with area 31415.92653
*/
```

# C# 中的函数式编程和 Lambda

## 本章内容

- 函数式编程
- Lambda 表达式
- LINQ

我们在上一章中介绍了泛型及其方法，现在将讨论函数式编程。函数式编程及其概念对于软件行业和数据驱动型应用程序变得越来越重要。但是，要从函数式编程中受益，我们不必使用像 Haskell 这样严格的函数式语言。

C# 通过委托支持高阶函数。这意味着我们可以将函数作为参数接受，也可以返回函数。换句话说，函数在 C# 中是一等公民，这意味着我们可以像函数式语言一样以函数式方式构建程序。

函数式编程比计算机更古老。它基本源于数理逻辑（λ演算）。在函数式编程中，我们使用函数进行编程，函数不会更改或突变任何内容。它们将输入映射到输出。

## 函数式编程

函数式编程是一种编程范式，开发者尝试将一切都绑定为纯数学函数风格。程序员构建函数并将其发送给计算机后，就轮到计算机执行其工作了。一般来说，计算机的角色是评估函数中的表达式并返回结果。我们可以把计算机想象成计算器，因为它会分析函数中的表达式，并以打印格式将结果输出给用户。计算器将评估由作为参数传递的变量和构成函数体的表达式组成的函数。它们的值替换表达式中的变量。我们可以使用代数运算符给出简单表达式和复合表达式。由于没有赋值的表达式永远不会改变值，子表达式只需评估一次。

假设函数中有表达式 3 + 5。计算机会在彻底评估后立即返回 8 作为结果。然而，这只是计算机在评估表达式时行为的一个简单示例。程序员可以通过在函数中创建复杂的定义和表达式来增强计算机的能力。计算机不仅可以评估简单表达式，还可以评估复杂计算，而表达式是一种声明式编程风格。其主要关注点是如何解决问题，而不是指令式风格（其中确切的方向是如何解决问题）。它使用表达式而不是语句。表达式被评估以创建值，而语句被执行以分配变量。

## 函数式编程的优点

- 纯函数使推理我们的代码变得更简单。

帮助我们更好地理解一段代码的最重要的事情之一，是知道变化的来源是什么。这一点至关重要，因为如果我们确切知道一段代码做了什么和没做什么，那么我们就可以更有信心地修改代码。这种代码清晰度带来的另一个好处是，当我们需要在系统中查找问题或进行调试时。

- 测试纯函数更容易。





纯函数中不会有隐藏状态或对外部世界的任何依赖。这一事实将使测试变得容易得多，因为我们不必担心模拟依赖或其他技巧来为测试准备功能。

- 以函数式风格编写的程序，调试更加顺畅。

编写使程序更加清晰的纯函数也有助于调试。如果我们确定知道一个函数的作用，那么我们所要做的就是查看传入了什么参数，并跟踪该值以查看出了什么问题。

- 声明式方法使代码更易于理解。

在面向对象编程风格中，我们有直接修改和操作值的语句。这种编程风格被称为命令式编程。但还有另一种风格，称为声明式编程。在这种风格中，我们不是直接更改程序，而是编写小的功能片段，专门做某件事并且做得很好。这些片段可以与独立的值一起使用，我们将这些函数组合在一起。结果，我们只是声明需要做什么，而不是直接将所有所需的计算汇总到一个地方。这最终导致代码更易读，并让我们能够专注于解决实际业务问题。

- 方法签名的诚实性。

这个概念意味着纯函数的方法签名经过深思熟虑。在非函数式代码中，我们经常会遇到没有返回值或参数却执行某些操作的方法。通过查看签名，我们不知道该函数的输入和输出是什么，也不清楚它的作用。此外，方法名称在这方面也不是可靠的信息来源。因此，我们唯一的选择是阅读整个函数。

但在纯函数中，我们只需查看其签名就能立即获得关于函数作用的大量信息。有时这就是我们了解函数所需的全部，这比非纯函数清晰且快得多。

函数式编程是C#中的一种编程范式，它始终与面向对象编程结合使用。C#允许你使用面向对象概念进行命令式编程，但它也使用声明式编程。在声明式编程中，你使用更具描述性的方式来定义你需要做什么，而不是如何执行某个操作，正如我们之前讨论的。例如，假设你想查找价格低于20的前10本书并按标题排序。在函数式编程中，你可以定义类似这样的内容：

```
books.Where(price<20).OrderBy(title).
Take(10);
```

这里，你只需指定需要选择价格低于40的书籍，按标题排序，并取前二十本。如你所见，你不需要指定如何执行——只需指定你需要做什么。

函数式编程中的基本概念是函数。在函数式编程中，我们必须像创建其他对象一样创建函数，操作它们，将它们传递给其他函数等。因此，我们需要更多的自由，因为函数不仅仅是类的一部分——它们应该是独立的对象。在C#中，你可以像使用任何其他对象类型一样使用函数对象。

## 函数类型

函数对象必须具有某种类型。在C#中，我们可以定义泛型函数或强类型委托。委托可以被视为定义函数原型的一种方式，其中定义了方法签名。委托类型的“实例对象”是指向与委托定义匹配的原型的函数（静态方法、类方法）的指针。委托定义的示例在以下代码中显示：

```
delegate double MyFunction(double x);
```

此委托定义了一个带有double参数并以double值返回结果的函数原型。请注意，只有类型才重要；方法及其参数的实际名称是任意的。此委托类型匹配多个三角函数、指数函数、多项式函数、对数函数和其他函数。例如，你可以简单地定义一个引用某个数学函数的函数变量，通过函数变量执行它，并将结果放入另一个变量中。示例在以下清单中显示：

```
MyFunction f = Math.Sin;
double y = f(4); //y=sin(4)
f = Math.Exp;
y = f(4); //y=exp(4)
```

除了强类型委托，你当然可以使用泛型函数类型Func<T1, T2, T3, ..., Tn, Tresult>，其中T1、T2、T3、...Tn是参数的类型（如果函数有参数时使用），而Result是返回类型。与前面代码等效的示例在以下清单中显示：

```
Func<double, double> f = Math.Sin;
double y = f(4); //y=sin(4)
f = Math.Exp;
y = f(4); //y=exp(4)
```

你可以定义自己的命名委托，也可以使用泛型类型。除了Func，还有两个类似的泛型类型：

- Predicate<T1, T2, T3, ...Tn> 表示返回true/false值的函数 – 等效于Func<T1, T2, T3, ...Tn, bool>
- Action<T1, T2, T3, ...Tn> 表示不返回任何值的过程 – 等效于Func<T1, T2, T3, ...Tn, void>

谓词是一个接受一些参数并返回true或false值的函数。在以下示例中，显示了一个接收字符串参数的谓词函数。该函数的值设置为String.IsNullOrEmpty。该函数接受一个字符串参数并返回该字符串是否为null或空的信息 - 因此，它匹配Predicate<string>类型：

```
Predicate<string> isEmptyString = String.IsNullOrEmpty;
if (isEmptyString("Test"))
{
    throw new Exception("'Test' cannot be
    empty");
}
```

操作可以定义为可执行的过程。它们接受一些参数但不返回任何内容。在以下示例中，显示了一个接受字符串参数的操作，它指向标准Console.WriteLine方法：

```
Action<string> printLn = Console.WriteLine;
printLn("Test");
```

当带有参数的操作引用被调用时，调用会转发到Console.WriteLine方法。当使用Action类型时，你只需要定义输入参数列表，因为没有结果。在此示例中，Action<string>等效于Func<string, void>。

一旦定义了函数对象，你可以将其分配给前面清单中所示的其他现有函数或其他函数变量。此外，你可以将它们作为标准变量传递给其他函数。如果你想为函数赋值，有以下几种可能性：

- 将函数对象指向按名称引用某个现有方法。
- 使用lambda表达式或委托创建匿名函数并将其分配给函数对象。
- 创建一个函数表达式，其中你可以添加或减去一个函数，并将这种多播委托分配给函数对象

为函数赋值的一些示例在以下清单中详细说明：

```
Func<double, double> f1 = Math.Sin;
Func<double, double> f2 = Math.Exp;
double y = f1(4) + f2(5) ; //y=sin(3) + exp(5)
f2 = f1; //y=sin(9)
y = f2(9);
```

在这种情况下，方法被称为ClassName.MethodName。而不是使用现有函数，你可以动态创建函数并将其分配给变量。在这种情况下，你可以使用匿名委托或lambda表达式。示例在以下清单中显示：

```
Func<double, double> f = delegate(double x) { return 3*x+1; }
double y = f(4); //y=13
f = x => 3*x+1;
y = f(5);
//y=16
```

在此代码中，我们分配了一个接受double参数x并返回double值3*x+1的委托。由于此动态创建的函数匹配Func<double, double>，它可以分配给函数变量。在第三行，分配了一个等效的lambda表达式。如你所见，lambda表达式与函数相同：它只是以参数 => 返回表达式格式的函数表示。在以下表格中，显示了一些lambda表达式和等效的委托：

| Lambda 表达式 | 委托 |
|---|---|
| () => 3 | delegate(){ return 3; }; |
| () => DateTime.Now | delegate(){ return DateTime.Now; }; |
| (x) => x+1 | delegate(int x){ return x+1; }; |
| x => Math.Log(x+1)-1 | delegate(int x){ return Math.Log(x+1)-1; }; |
| (x, y) => x+y | delegate(int x, int y){ return x+y; }; |
| (x, y) => x+y | delegate(string x, string y){ return x+y; }; |

Lambda表达式必须包含参数名称定义部分 - 如果lambda表达式没有参数，应放置空括号()。如果列表中只有一个参数，则不需要括号。在=>符号之后，你需要放置一个将被返回的表达式。





构建自己的函数的能力在你需要创建新函数时可能很有用。例如，你可以创建一些不属于 Math 类但必须使用的数学函数。其中一些函数是

```
asinh(x) = log(x + sqrt(x2 + 1))
acosh(x) = log(x + sqrt(x2 - 1))
atanh(x) = (log(1+x) - log(1-x)) / 2
```

## 函数运算

你可以在表达式中添加或减去函数（委托）。如果添加两个函数值，当调用生成的函数变量时，两个函数都会被执行。这也就是所谓的多播委托。你也可以从多播委托中移除一些函数。在以下示例中，我们添加了两个与 Action<string> 类型匹配的函数：

```
static void Hello(string s)
{
    System.Console.WriteLine("Hello, {0}!", s);
}
static void Goodbye(string s)
{
    System.Console.WriteLine("Goodbye, {0}!", s);
}
```

这些方法接受一个字符串参数且不返回任何内容。在以下代码中，演示了如何应用委托运算来操作多播委托：

```csharp
Action<string> action = Console.WriteLine;
Action<string> hello = Hello;
Action<string> goodbye = Goodbye;
action += Hello;
action += (x) => { Console.WriteLine(
    "Greeting {0} from lambda expression", x); };
action("First"); // called WriteLine,
Hello, and lambda expression
```

```csharp
action -= hello;
action("Second"); // called WriteLine, and
lambda expression
```

```csharp
action = Console.WriteLine + goodbye
    + delegate(string x) {
    Console.WriteLine(" Greeting {0} from
    delegate", x);
};
```

```csharp
action("Third"); // called WriteLine,
Goodbye, and delegate
(action - Goodbye)("Fourth"); // called
WriteLine and delegate
```

首先，我们创建了三个指向 WriteLine、Hello 和 Goodbye 函数的委托。然后，我们将 Hello 函数和一个新的 lambda 表达式添加到第一个委托中。运算符 += 用于附加将由多播委托调用的新函数。最终，它将创建一个多播委托，一旦被调用就会调用所有三个函数。最后，你可以看到如何创建表达式并实现它。在最后一条语句中，表达式 action - goodbye 的结果是一个不包含 Goodbye 函数的 action 函数组合。

## C# 函数式编程

现在，我们可以继续学习一些函数式编程示例。函数可以作为参数传递这一事实使我们能够开发非常通用的结构。例如，假设你想创建一个通用函数，用于确定数组中满足某些条件的对象数量。以下示例展示了如何实现此函数。6

```csharp
public static int Count<T>(T[] arr,
Predicate<T> condition)
{
    int counter = 0;
    for (int i = 0; i < arr.Length; i++)
    if (condition(arr[i]))
        counter++;
    return counter;
}
```

在此函数中，我们正在统计数组中满足条件的元素。确定条件是否满足的代码没有硬编码在函数中，而是作为参数（谓词）传递。此函数可用于各种情况，例如统计标题长度超过十个字符的书籍数量，或价格低于二十的书籍数量，或统计数组中的负数。

此外，你还可以使用函数式编程来替换一些标准的 C# 结构。一个典型示例是使用以下清单中所示的块：

```csharp
using (obj)
{
    obj.DoAction();
}
```

using 块应用于可释放对象。在 using 块中，你可以操作对象、调用一些方法等。当 using 块结束时，对象将被简单地移除。或者，你可以不使用 using 块，而是创建自己的函数来包装将应用于对象的操作：

```csharp
public static void Use<T>(this T obj,
    Action<T> action) where T : IDisposable
{
    using (obj)
    {
        action(obj);
    }
}
```

## 高阶函数

将函数作为常规对象使用，使我们能够将它们作为其他函数的参数和结果来应用。管理其他函数的函数称为高阶函数。

在使用 LINQ 库时，高阶函数很常见。例如，如果你想使用某个函数将序列转换为新序列，你会使用类似于 Select LINQ 函数的东西：

```csharp
// Apply a function f T1 -> T2 to each
// element of data using a List
public static IEnumerable<T2> MySelect<T1,
    T2>(this IEnumerable<T1> data, Func<T1,
    T2> f)
{
    List<T2> retVal = new List<T2>();
    foreach (T1 x in data) retVal.
        Add(f(x));
    return retVal;
}
```

在此示例中，函数遍历列表，将函数 f 应用于每个元素，将结果放入新列表，并返回集合。通过修改函数 f，你可以使用相同的通用高阶函数创建原始序列的各种转换。

## 异步函数

函数的基本特性之一是它们可以异步调用，这意味着你可以启动一个函数，继续工作，然后在需要结果时等待函数结束。C# 中的每个函数对象都有以下方法：

- BeginInvoke 启动函数执行但不等待函数完成。
- IsCompleted 检查执行是否完成。
- EndInvoke 阻塞当前线程的执行，直到函数完成。

函数异步执行示例：

```csharp
Func<int, int, int> f = Klass.SlowFunction;
//Start execution
IAsyncResult async = f.BeginInvoke(5, 3,
null, null); //calls function with
arguments (5,3)
//Check is function completed
if(async.IsCompleted) {
int result = f.EndInvoke(async);
}
//Finally - demand result
int sum = f.EndInvoke(async);
```

在此示例中，变量 f 提供了对某个计算两个数字之和的慢函数的引用。或者，你可以分别启动调用并传递参数，检查计算是否完成，并显式请求结果。此类函数的示例在以下清单中显示：

```csharp
public class Klass{
public static int SlowFunction(int x,
int y) {
    Thread.Sleep(10000);
    return x+y;
}
}
```

## 带回调的异步函数

在前面的示例中，你了解到参数被传递给函数，但还有其他设置为 null 的参数。这些参数是：

- 函数完成时将被调用的回调函数。
- 将传递给回调函数的一些对象。

这样一来，你不需要显式检查函数是否已执行——只需传递将在函数完成执行时被调用的回调函数。带回调的调用示例在以下代码中显示：⁸

```csharp
Func<int, int, int> f = Klass.SlowFunction;
//Start execution
f.BeginInvoke(5, 3, async => {
    string arguments = (string)async.AsyncState;
    var ar = (AsyncResult)async;
    var fn = (Func<int, int, int>)ar.AsyncDelegate;
    int result = fn.EndInvoke(async);
    Console.WriteLine("f({0}) = {1}", arguments, result);
},
"5,3"
);
```

回调函数（或本示例中的 lambda 表达式）接受一个名为 async 的参数，该参数包含有关异步调用的信息。当你将 lambda 表达式的参数强制转换为 AsyncResult 时，可以找到原始函数并调用其 EndInvoke 方法。结果，你可以在控制台窗口中打印它。此外，不需要在主代码中显式检查函数是否已完成——只需让它知道完成时应该做什么即可。

## 元组

元组是动态形成所需数据结构的绝佳方式。你可以通过将属于元组的一组字段传递给 Tuple 来创建元组。下面展示了一个使用元组的函数示例：

```csharp
Random rnd = new Random();
Tuple<double, double> CreateRandomPoint()
{
    var x = rnd.NextDouble() * 10;
    var y = rnd.NextDouble() * 10;
    return Tuple.Create(x, y);
}
```

此函数在 10x10 区域内创建一个随机的 2D 点。




元组也可用于设置使用结构化数据的泛型函数。如果你想创建一个谓词，用于判断一个二维点是否位于半径为1的圆内，你会使用类似下面的代码：

```
Predicate<Tuple<double, double>> isInCircle;
isInCircle = t => (t.Item1*t.Item1+t.Item2*t.Item2 < 1 );
```

这里，你有一个函数，它接受一个包含两个 double 项的元组，并决定坐标是否在圆内。你可以使用 Item1、Item2 等属性访问元组中的任何字段。

当你想要在不创建预定义类的情况下创建数据结构时，也可以应用元组。元组可以在使用动态对象或匿名对象的相同代码中使用，但元组的一个优势是你可以将它们用作参数或返回值。

现在，让我们来看一个更复杂的示例——假设你已将公司信息表示为类型为 Tuple<int, string, bool, int> 的元组，其中第一项是 ID，第二项是公司名称，第三项是标记元组为分支的标志，最后一项是总部 ID。如果你创建类似 SELECT id, name, isOffice, parentOfficeID 的查询，并将每一列放在元组的单独维度中，这种情况非常常见。现在，我们将创建一个函数，它接受一个元组并创建一个新的分支办公室元组：⁹

```csharp
Tuple<int, string, bool, int>
CreateBranchOffice (Tuple<int, string, bool,
int?> company) {
	var branch = Tuple.Create(1, company.Item2, company.Item3, null);
	Console.WriteLine(company);
	branch = Tuple.Create(10*company.Item1+1, company.Item2 +
		" Office", true,
		company.Item1);
	Console.WriteLine(t);
	var office = new { ID = branch.Item1,
		Name = branch.Item2,
		IsOffice = branch.Item3,
		ParentID = company.Item4 };
	return branch;
}
```

在此示例中，该函数接受公司并创建一个分支办公室。公司和分支办公室都表示为包含四个项的元组。此外，在此代码中，添加了一个具有 ID、Name、IsOffice 和 ParentID 属性的匿名办公室，它等同于元组（此对象只是被创建，但在任何地方都未使用）。在此语句中，你可以看到将元组转换为实际对象是多么容易。office 对象是一个匿名对象；其类在函数体外部不以名称知晓。因此，你无法定义函数的返回类型。如果你想返回某个动态结构而不是元组，你将不得不创建一个单独的类而不是匿名类，或者你需要将返回类型设置为 dynamic，但在这种情况下，你将丢失关于返回对象结构的信息。

## 闭包

在讨论函数时，我们应该谈论变量的作用域。在标准函数中，我们有以下类型的变量：10

- 传递给函数的参数。
- 在函数体内定义和使用的局部变量。函数结束时它们会立即被销毁。
- 在函数外部定义并在函数体中引用的全局变量。这些变量在函数结束后仍然存在。

如果你需要开发委托或 Lambda 表达式，应该使用参数和局部变量，并在委托外部引用它们。示例显示在以下清单中：

```
int val = 0;
Func<int, int> add = delegate(int delta) {
    val+=delta; return val; };
val = 10;
var x = add(5);
// val = 15, x = 15
var y = add(7);
// val = 22, y = 22
```

在此，我们开发了一个委托，它将参数的值添加到在委托外部定义的变量 val 中。

现在，如果变量 val 是返回此委托的高阶函数中的局部变量，结果会怎样？这种函数的示例如下所示：

```
static Func<int, int> ReturnClosureFunction()
{
    int val = 0;
    Func<int, int> add = delegate(int delta)
    {
        val += delta; return val;
    };
    return add;
}
```

配合调用代码：

```
Func<int, int> add = ReturnClosureFunction();
var x = add(5);
var y = add(7);
```

这可能是一个问题，因为局部变量 val 在 ReturnClosureFunction 结束时会销毁，但委托被返回并在调用代码中仍然存活。如果委托引用外部变量，该变量将绑定到委托，只要它在任何作用域中存活。这意味着上述调用代码将在变量 x 中设置值 15，在变量 y 中设置值 22。如果委托引用其作用域外的某个变量，该变量将充当函数对象的属性，并在每次调用函数时成为函数的一部分。

## Lambda 表达式

“Lambda 表达式”一词源自“Lambda”演算，而后者是定义函数的数学术语。以下是一个 Lambda 表达式示例 –

```
y => y * y
```

上述表达式设置了一个名为 y 的参数，并对 y 的值进行平方。但是，无法以这种形式执行 Lambda 表达式。C# 中 Lambda 表达式的示例如下所示：11

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace lambdaexample {
    class Program {
        delegate int del(int i);
        static void Main(string[] args) {
            del myDelegate = y => y * y;
            int j = myDelegate(5);

            Console.WriteLine(j);

            Console.ReadLine();
        }
    }
}
```

```vb
Module Module1
    Private Delegate Function del(ByVal i As Integer) As Integer
```

(1) https://www.tutorialspoint.com/linq/linq_lambda_expressions.htm, Tutorialspoint

```vb
Sub Main(ByVal args As String())
    Dim myDelegate As del = Function(y)
        y * y
    Dim j As Integer = myDelegate(5)
Console.WriteLine(j)
Console.ReadLine()
End Module
```

一旦上述 C# 或 VB 代码被编译并执行，它将产生以下结果：

25

## 异步 Lambda

将异步处理与 async 关键字相结合创建的 Lambda 表达式称为异步 Lambda。以下是异步 Lambda 的示例：

```
Func<Task<string>> getWordAsync = async () => "hello";
```

查询运算符中的 Lambda 表达式是按需检查的。它持续对输入序列中的每个组件进行操作，而不是对整个序列操作。在以下示例中，开发人员使用了“Where”运算符，通过 Lambda 表达式从给定列表中筛选出奇数值：12

```
//Get the average of the odd Fibonacci
numbers in the series...
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
namespace lambdaexample {
class Program {
static void Main(string[] args) {
int[] fibNum = { 1, 1, 2, 3, 5,
8, 13, 21, 34 };
double averageValue = fibNum.Where(num => num % 2 == 1).Average();
Console.WriteLine(averageValue);
Console.ReadLine();
}
}
}
```

```vb
Module Module1
Sub Main()
Dim fibNum As Integer() = {1, 1, 2,
3, 5, 8, 13, 21, 34}
Dim averageValue As Double = fibNum.Where(Function(num) num Mod 2 = 1).Average()
Console.WriteLine(averageValue)
Console.ReadLine()
End Module
```

执行上述代码后，将产生以下结果 –

- 7.33333333333333

在 C# 中，类型推断用于不同场景，且无需显式指定类型。但是，在 Lambda 表达式中，类型推断仅在每种类型都已指定时才会起作用，因为编译器必须得到满足。让我们考虑以下示例：

```
delegate int Transformer (int i);
```

在此，编译器使用类型推断来得出 x 是整数的事实，这是通过调用 Transformer 的参数类型来完成的。

## Lambda 表达式中的变量作用域

在 Lambda 表达式中使用变量作用域时适用某些规则，例如在 Lambda 表达式内部启动的变量不应在外部方法中可见。还有一条规则是，被捕获的变量不应被移除，除非引用它的委托也有资格被移除。此外，还有一条规则禁止 Lambda 表达式中的 return 语句导致封闭方法返回。以下是一个演示 Lambda 表达式中变量作用域的示例：13


```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace lambdaexample {
    class Program {
        delegate bool D();
        delegate bool D2(int i);

        class Test {
            D del;
            D2 del2;

            public void TestMethod(int input) {
                int j = 0;
                // Initialize the delegates
                // with lambda expressions.
                // Note access to 2 outer
                // variables.
                // del will be invoked within
                // this method.
                del = () => { j = 10; return j > input; };

                // del2 will be invoked after
                // TestMethod goes out of scope.
                del2 = (x) => { return x == j; };

                // Demonstrate value of j:
                // The delegate has not been
                // invoked yet.
                Console.WriteLine("j = {0}", j); // Invoke the delegate.
                bool boolResult = del();
                Console.WriteLine("j = {0}. b = {1}", j, boolResult);
            }
        }

        static void Main() {
            Test test = new Test();
            test.TestMethod(5); // Prove that del2 still has a copy of
            // local variable j from TestMethod.
            bool result = test.del2(10);
            Console.WriteLine(result);
            Console.ReadKey();
        }
    }
}
```

上述代码编译后，将显示以下结果 –

- j = 0
- j = 10. b = True
- True

## 语句 Lambda

还有语句 lambda，它包含两条或三条语句，但不包含在表达式树的构建中。语句 lambda 中必须插入 return 语句。语句 lambda 的基本语法是：

```csharp
(params) => { statements }
```

语句 lambda 示例
```csharp
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Linq.Expressions;
namespace lambdaexample {
    class Program
    {
        static void Main(string[] args) {
            int[] source = new[] { 3, 8, 4, 6, 1, 7, 9, 2, 4, 8 };

            foreach (int i in source.Where(x =>
            {
                if (x <= 3)
                    return true;
                else if (x >= 7)
                    return true;
                return false;
            }))
            Console.WriteLine(i);
            Console.ReadLine();
        }
    }
}
```

上述代码完全实现后，将产生以下结果：

- 3
- 8
- 1
- 7
- 9
- 2
- 8

Lambda 表达式用作基于方法的 LINQ 查询的参数，且不允许出现在 = 或 as 等运算符的左侧，这与匿名方法类似。虽然 Lambda 表达式与匿名方法有很多相似之处，但它们绝不仅限于用作委托。

## LINQ

语言集成查询 (LINQ) 是一组技术的名称，这些技术基于将查询功能直接集成到 C# 语言中。LINQ 为对象 (LINQ to Objects)、关系型数据库 (LINQ to SQL) 和 XML (LINQ to XML) 提供一致的查询体验。

## LINQ 的优势包括以下几点：

- 由于 LINQ 已集成到 C# 语言中，因此它提供语法高亮显示和 IntelliSense。这些特性使得编写准确的查询更加容易，并能在设计时发现错误。

- 由于 LINQ 查询已集成到 C# 语言中，与编写旧式查询相比，你可以更快地编写代码。

- 将查询集成到 C# 语言中还使得使用集成调试器逐步执行查询变得容易。

- LINQ 的分层特性使你可以轻松查看表之间的关系，从而轻松编写快速连接多个表的查询。

- LINQ 的统一基础使你在查询多个数据源时可以使用单一的 LINQ 语法。这将使你能够更快地掌握新技术。

- 由于 LINQ 是可扩展的，你可以利用 LINQ 知识使新类型的数据源可查询。

- 创建或发现新的 LINQ 提供程序后，你可以利用 LINQ 知识快速了解如何针对这些新数据源编写查询。

- 由于 LINQ 是可组合的，你可以在单个查询或一系列相关查询中快速连接多个数据源。

- LINQ 的转换特性使将一种类型的数据转换为另一种类型变得容易。例如，你可以使用 LINQ 快速将 SQL 数据转换为 XML 数据。

- LINQ 通过添加查询表达式来扩展语言，这些表达式类似于 SQL 语句。LINQ 查询表达式可用于方便地从数组、可枚举类、XML 文档、关系型数据库和第三方数据源中提取和处理数据。

- 查询表达式可用于查询和转换任何启用 LINQ 的数据源中的数据。

16 https://exceptionnotfound.net/csharp-in-simple-terms-14-linq-basics/, Exceptionnotfound

如上所述，LINQ 允许我们在 C# 中查询和操作对象组。它通过两种方式实现：一种是类似于 SQL 查询的查询语法，另一种是由一组方法调用组成的 API 语法。以下是查询语法的示例：

```csharp
List<int> myNumbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8 };
var evenNumbers = from x in myNumbers
where x % 2 == 0
select x; //Get all even numbers
foreach (var num in evenNumbers)
{
Console.WriteLine(num.ToString());
}
```

此代码块从数字集中选择偶数，并将其输出到控制台。

以下是使用 API 语法的相同查询：

```csharp
List<int> myNumbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8 };
var myEvenNumbers = myNumbers.Where(x => x % 2 == 0);
foreach (var num in myEvenNumbers)
{
Console.WriteLine(num.ToString());
}
```

在大多数情况下，API 语法更简洁，但使用查询语法编写特定查询更简单，也更易于理解。

## 命名空间

LINQ 操作位于 System.Linq 命名空间中：

```csharp
using System.Linq;
```

基本 LINQ 查询包含三个部分：

- from 和 in 子句。from 后面的变量指定迭代器的名称，而 in 子句指定我们正在查询的集合。
- select 子句。select 关键字指示要选择对象的哪些部分。这可以包含整个对象，也可以仅包含特定属性。

以下是使用自定义类的稍微复杂一些的查询：

```csharp
public class User
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public int BirthYear { get; set; }
}
var users = new List<User>()
{
    new User()
    {
        FirstName = "Terrance",
        LastName = "Johnson",
        BirthYear = 2005
    },
    new User()
    {
        FirstName = "John",
        LastName = "Smith",
        BirthYear = 1966
    },
    new User()
    {
        FirstName = "Eva",
        LastName = "Birch",
        BirthYear = 2002
    }
};
```

//获取 1990 年或之后出生的人的全名

```csharp
var fullName = from x in users
where x.BirthYear >= 1990
select new { x.FirstName, x.LastName };
```

这说明了投影的一个示例：我们可以使用 LINQ 选择类型的属性而不选择整个实例，生成的集合仅包含我们决定的属性，而不包含整个对象。

## 筛选

除了使用 where 子句之外，还有许多方法可以筛选查询结果。例如，我们可能只想要返回的第一个项目。为此，我们必须使用 => 运算符（即“去到”运算符）来定义记录必须满足才能被选中的条件：

```csharp
var first = users.First(); //First element in the collection
//First element that matches a condition
var firstWithCondition = users.First(x => x.BirthYear > 2001);
```

如果未找到任何项目，First() 方法将引发异常。

我们可以改用 FirstOrDefault() 使其返回默认值（对于所有 C# 类，默认值均为 null）：

```csharp
// First element in collection or default value
var firstOrDefault = users.FirstOrDefault();
// First element that matches a condition or default value
var firstOrDefaultWithCondition = users.FirstOrDefault(x => x.BirthYear > 2005);
```

我们还可以使用 Single() 或 SingleOrDefault() 获取恰好一个项目：

```csharp
var singleUser = users.Single(x => x.FirstName == "John");
var singleUserOrDefault = users.SingleOrDefault(x => x.LastName == "Johnson");
```

如果多个项目匹配条件，Single() 和 SingleOrDefault() 都会引发异常。

## 去重

LINQ 还可以返回集合中所有不同的项目，类似于以下示例：

```csharp
var indistinctNumbers = new List<int> { 4, 2, 6, 4, 6, 1, 7, 2, 7 };
var distinctNumbers = indistinctNumbers.Distinct();
```




你还可以使用 OrderBy() 和 ThenBy() 方法按属性对 LINQ 查询结果进行排序：21

```
//Same User class as earlier
List<User> users = SomeOtherClass.GetUsers();
var orderedUsers = users.OrderBy(x => x.FirstName)
    .ThenBy(x => x.LastName); //Alphabetical order
//by first name
//then by last name
```

请注意，在先调用 OrderBy() 之前，不能使用 ThenBy()。

这些方法也有降序版本：

```
var descendingOrderUsers
    = users.OrderByDescending(x =>
    x.FirstName)
    .ThenByDescending(x => x.LastName); //
Reverse alphabetical order by
//first name, then
//by last name
```

我们也可以在查询语法中使用 orderby 和 descending 关键字：

```
var users = new List<User>();
var myUsers = from x in users
    orderby x.BirthYear descending, x.FirstName
    descending
    select x;
```

## 聚合

在管理数值集合时，LINQ 提供了一些聚合方法，例如 Sum()、Min()、Max()、Count() 和 Average()。这些方法都可以可选地在 Where() 子句之后使用：

```
var numbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
Console.WriteLine("Sum: " + numbers.Sum());
//55
Console.WriteLine("Min: " + numbers.Where(x => x >= 2).Min()); //2
Console.WriteLine("Max: " + numbers.Where(x => x < 7).Max()); //6
//Returns the number of elements: 10
Console.WriteLine("Count: " + numbers.Count());
//Returns the average of numbers whose value is > 3. Result: 7
Console.WriteLine("Average: " + numbers.Where(x => x > 3).Average());
```

## 方法链

LINQ API 语法的妙处在于，我们可以链式调用方法来生成简洁、易懂的代码，即使是复杂的查询也是如此。

例如，假设我们有一个用户集合，需要获取所有组合后的用户名（名 + 姓），按名字字母顺序排列，且姓氏的首字母是 J，出生年份在 2000 到 2015 之间。生成的 LINQ 方法调用如下：

```
var resultUsers = moreUsers.Where(x =>
    x.LastName[0] == 'J'
    && x.BirthYear >= 2000
    && x.BirthYear <= 2015)
    .OrderBy(x => x.FirstName)
    .Select(x => x.FirstName + " " + x.LastName);
```

使用 LINQ 时，查询的返回类型通常是 IEnumerable<T>。这是一个泛型接口，集合使用它来实现可枚举性，这意味着它们可以在集合上创建迭代器，从而返回其中的元素。

不过，有时我们真正想要的是一个完整的集合。在这种情况下，LINQ 包含将 IEnumerable<T> 转换为具体集合（例如 List<T> 或数组）的方法：

```
var numbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
var evenNumbers = numbers.Where(x => x % 2 == 0);
List<int> list = evenNumbers.ToList();
int[] array = evenNumbers.ToArray();
```

## 存在性操作

LINQ 也非常适合用于检查集合中是否存在符合给定条件的对象。例如，假设我们有一个用户列表，想知道是否有任何用户出生于 1997 年：²²

```
bool isAnyoneBornIn1997 = users.Any(x => x.BirthYear == 1997);
```

我们也可以不带条件地使用 Any() 来检查集合中是否有任何元素：

```
var users = SomeOtherClass.GetCertainUsers();
bool hasAny = users.Any(); //True if there are any elements, false otherwise.
```

我们还可以检查特定集合中的所有用户是否都出生于 1997 年：

```
bool isEveryoneBornIn1997 = users.All(x => x.BirthYear == 1997);
```

我们甚至可以检查集合是否包含特定值：

```
List<int> newNumbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
bool hasAFive = newNumbers.Contains(5);
```

此外，LINQ 允许我们对两个或多个对象集执行以下集合操作：²³

## 交集

交集是同时出现在两个列表中的对象组：

```
var intersectionList1 = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
var intersectionList2 = new List<int> { 2, 4, 6, 8, 10, 12, 14 };
var intersection = intersectionList1.Intersect(intersectionList2);
// (2, 4, 6, 8)
```

## 并集

并集是两个独立列表中唯一对象的组合列表。如果某项同时出现在两个列表中，它在并集对象中只会出现一次：

```
var unionList1 = new List<int> { 5, 7, 3, 2, 9, 8 };
var unionList2 = new List<int> { 9, 4, 6, 1, 5 };
var union = unionList1.Union(unionList2);
// (5, 7, 3, 2, 9, 8, 4, 6, 1)
```

## 差集

还有 LINQ 方法 Except()，它生成存在于第一个集合但不存在于第二个集合中的元素：

```
var exceptList1 = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
var exceptList2 = new List<int> { 7, 2, 8, 5, 0, 10, 3 };
var except = exceptList1.Except(exceptList2); // ( 1, 4, 6, 9)
```

## 分组

假设我们有以下 Book 类：

```
public class Book
{
    public long ID { get; set; }
    public string Title { get; set; }
    public string AuthorName { get; set; }
    public int YearOfPublication { get; set; }
}
```

另外，假设我们在集合中有以下 Book 实例：

```
var books = new List<Book>()
{
    new Book()
    {
        ID = 1,
        Title = "Title 1",
        AuthorName = "Author 1",
        YearOfPublication = 2015
    },
    new Book()
    {
        ID = 2,
        Title = "Title 2",
        AuthorName = "Author 2",
        YearOfPublication = 2015
    },
    new Book()
    {
        ID = 3,
        Title = "Title 3",
        AuthorName = "Author 1",
        YearOfPublication = 2017
    },
    new Book()
    {
        ID = 4,
        Title = "Title 4",
        AuthorName = "Author 3",
        YearOfPublication = 1999
    },
    new Book()
    {
        ID = 5,
        Title = "Title 5",
        AuthorName = "Author 4",
        YearOfPublication = 2017
    }
};
```

我们可能想要运行的一个查询是使用 group by 查询的查询。group by 查询的格式如下。24

```
var results = from collectionVar in
    collectionName
    group collectionVar by collectionVar.PropertyName
    into varGroupName
    orderby varGroupName.Key //orderby is optional
    select new {
        Key = varGroupName.Key,
        Objects = varGroupName.ToList()
    };
```

24 https://exceptionnotfound.net/csharp-in-simple-terms-14-linq-basics/, Exceptionnotfound

使用此格式，我们按出版年份获取所有图书的查询如下：

```
List<Book> books = SomeOtherClass.GetBooks();
var results = from b in books
    group b by b.YearOfPublication into g
    orderby g.Key
    select new { Year = g.Key, Books = g.ToList() };
```

然后我们可以使用嵌套的 foreach 循环来输出所有图书：

```
foreach(var result in results)
{
    Console.WriteLine("Books published in " + result.Year.ToString());

    var yearBooks = result.Books;
    foreach(var book in yearBooks)
    {
        Console.WriteLine(book.Title + " by " + book.AuthorName);
    }
}
```

# 动态编程和反射

## 本章内容

- 什么是动态编程
- 理解反射
- 使用动态类型

我们在上一章中介绍了 C# 中的函数式编程和 Lambda，现在将讨论动态编程和反射。静态语言和动态语言是软件开发语言的两种主要类型。动态语言与静态语言之间的根本区别在于它如何处理类型（或不处理类型）。

静态语言（静态类型语言）围绕静态类型变量的概念展开。在动态语言中，变量类型不必立即定义。换句话说，变量在静态语言中在“编译时”确定，在动态语言中在“运行时”确定。

那么这意味着什么？

在静态语言中，变量在项目编译时被赋予其类型，并在应用程序的整个执行过程中保持这种状态。在动态语言中，变量在应用程序运行期间可以多次更改其类型。

以下是静态语言和动态语言的示例：

- 这两个类别中都有重要的语言。
- 这两个类别中都有重要的语言。

| 静态 | 动态 |
| --- | --- |
| C | JavaScript |
| Java | Perl |
| C# | Python |
| C++ | PHP |
| F# | Ruby |
| Go | Objective-C |




## 动态语言与静态语言的优势

动态语言虽然运行较慢，但编写起来简单得多！而且你可以快速编写它们，无需考虑使用什么类型或如何初始化。

这需要付出在运行时识别更多错误的代价，因为解释器未能熟悉变量的类型。同时，此类代码看起来易于阅读且整体更小，因此错误通常藏身之处较少。

另一方面，静态语言通常被认为更快，因为它们在编译阶段确定类型。这有助于提升应用程序的性能和优化。

除了速度快之外，静态语言也能快速失败。你可以在应用程序启动之前就通过编译器检查发现错误。这意味着应用程序运行后，错误会更少。

任何语言在得当使用时都很重要，深入了解任何语言并利用其突出特性是开发优秀应用程序的关键。动态规划是一种优化方法，它将复杂问题转化为一系列更简单的问题；其基本特征是优化过程的多阶段性。动态规划为分析多种问题类型提供了通用框架。可以在该框架内采用各种优化技术，以解决更一般表述中的特定方面。通常，在认识到某个特定问题可以有效地表述为动态规划问题之前，需要创造力。通常，需要微妙的洞察力来重构表述，以便有效求解。

动态规划的定义阐述，它是一种通过将复杂问题分解为一组更简单的子问题、仅求解每个子问题一次，然后存储其解以防止重复计算来解决复杂问题的技术。

现在通过一个示例来理解这种方法。请思考斐波那契数列的一个示例。我们为您提供下面的斐波那契数列：

- 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, ...
- F(n) = F(n-1) + F(n-2),

基础值为 F(0) = 0 和 F(1) = 1。要计算其他数字，我们遵循上述关系。

例如，F(2) 是 f(0) 和 f(1) 的和，等于 1。

那么我们如何在此计算 F(20) 呢？

此处的 F(20) 项将使用斐波那契数列的第 n 项公式进行计算。下图阐述了 F(20) 的计算方式。

![](img/6b4a11430094ffae479912974fe57937_279_0.png)

从上图可以看出，F(20) 计算为 F(19) 和 F(18) 之和。在动态规划方法中，我们试图将问题划分为相似的子问题。在上述案例中，我们遵循这种方法，其中 F(20) 被划分为相似的子问题，即 F(19) 和 F(18)。如果我们回顾动态规划的定义，它指出同一子问题不应被计算多次。但是，在上述案例中，子问题被计算了两次。在示例中，F(18) 被计算了两次；同样，F(17) 也被计算了两次。然而，这种技术是有益的，因为它解决了相似的子问题。不过，我们在存储结果时需要谨慎，因为如果我们不特别保留已计算一次的结果，则可能导致资源浪费。

计算结果被保存在数组中，作为上述问题的解决方案。令人惊讶的是，我们计算 F(16) 和 F(17)，并将它们的值保存在数组中。F(18) 通过求和 F(17) 和 F(16) 的值来计算，这些值保存在数组中。F(18) 的计算值存储在数组中。F(19) 的值使用 F(18) 和 F(17) 之和来计算，它们的值存储在数组中。F(19) 的计算值存储在数组中。F(20) 的值可以通过添加 F(19) 和 F(18) 的值来计算，F(19) 和 F(18) 的值都保存在数组中。F(20) 的最终计算值保存在数组中。

动态规划方法如何工作？以下是动态规划遵循的步骤：

- 它将复杂问题分解为更简单的子问题。
- 它发现这些子问题的最优解。
- 它存储子问题的结果（备忘录）。我们获得的子问题结果存储过程称为备忘录。
- 它重复使用它们，以便同一子问题仅计算一次。
- 最后，计算复杂问题的结果。

上述五个步骤是动态规划的基本步骤。动态规划适用于具有以下属性的问题：

那些同时具有重叠子问题和最优子结构的问题。最优子结构意味着优化问题的解可以通过简单地组合所有子问题的最优解来获得。

与动态规划的情况一样，由于我们存储中间结果，空间复杂度会增加，但时间复杂度会降低。

## 递归与动态规划

递归倾向于多次求解相同的子问题。这种低效率由动态规划来解决和弥补。

## 递归与迭代

关于迭代，递归具有以下优点和缺点：

- **简便性：** 通常，与迭代算法相比，递归算法更优雅、更直接。
- **空间低效率：** 每次递归调用都会在系统调用栈中添加一层。如果堆叠的递归调用数量过大，结果将是栈溢出。

## 动态规划的方法

动态规划有两种方法：

- 1. 自顶向下方法。
- 2. 自底向上方法。

## 自顶向下方法

自顶向下方法遵循备忘录技术，而自底向上方法遵循表格填充方法。在这里，备忘录等同于缓存和递归的组合。递归实际上用于调用函数，缓存用于存储中间结果。

## 优点

- 很容易构思并实现。
- 它仅在需要时解决子问题。
- 它易于调试。

现在让我们通过一个示例来认识动态规划。

```
int fib(int n)
{
if(n<0)
error;
if(n==0)
return 0;
if(n==1)
return 1;
sum = fib(n-1) + fib(n-2) ;
}
```

在上述代码中，我们使用递归方法来计算斐波那契数列。当 'n' 的值增加时，函数调用也会增加，计算量也会上升。在这种情况下，时间复杂度呈指数级增长，变为 2^n。

解决此类问题的一种方法是使用动态规划方法。与其反复创建递归树，不如重用已计算的值。如果我们尝试使用动态规划方法，时间复杂度将为 O(n)。

当我们为斐波那契数列实现动态规划方法时，代码将如下所示：

```cpp
static int count = 0;
int fib(int n)
{
    if (memo[n] != NULL)
    return memo[n];
    count++;
}
if (n<0)
error;
if (n==0)
return 0;
if (n==1)
return 1;
sum = fib(n-1) + fib(n-2);
memo[n] = sum;
}
```

在我们提供的代码中，我们使用了备忘录技术将结果存储在数组中以便重复使用这些值。这也被称为自顶向下策略，即我们从顶部开始，逐步求解子问题。

## 自底向上方法

自底向上方法是一种可用于实现动态规划的技术。它利用表格填充技术来实现动态规划方法。它解决同类问题，但也消除了递归。如果消除递归，就没有栈溢出问题，也没有递归函数的开销。在这种表格填充技术中，我们可以解决问题并将结果存储在矩阵中。

自底向上方法用于避免递归，从而节省内存空间。自底向上算法从起点开始，而递归算法从终点开始并向后推导。在自底向上方法中，我们从基础情况出发来求解终点的答案，因为我们已经知道斐波那契数列中的基础情况是 0 和 1。由于自底向上方法从基础情况开始，我们将从 0 和 1 出发。

## 关键点

- 我们求解解决较大子问题所需的所有较小子问题，然后使用较小子问题转向更大的问题。
- 我们使用 for 循环遍历子问题。
- 表格填充法是自底向上方法的另一个名称。

## C# 中的动态规划

C# 4.0 引入了一种使用动态语言运行时 (DLR) 库的灵活且声明式的编程风格。





这种样式称为动态编程。程序员现在可以使用“Dynamic”关键字（新的静态类型）来创建类型化对象或占位符。这些动态类型对象绕过编译时类型检查。这就是为什么这些占位符的类型在运行时之前都是未知的。在 .NET Framework 4.0 架构中，DLR 构建在公共语言运行时 (CLR) 之上，以支持 Python 和 Ruby 等动态编程语言的动态性。

## 如何使用 Dynamic

首先，我们必须向您展示动态类型声明的一些代码片段。您必须声明一个静态类型为 dynamic 的变量。如上所述，dynamic 是类型化对象或占位符（类似于 Visual Basic 中的 var），它向编译器指示对象类型将动态解析。

```csharp
dynamic objdynamic = "Dynamic Programming Sample";
dynamic objstring = objdynamic;
dynamic objint = 1;
dynamic objlist = new List<int> { 1, 2, 3 };
```

在上述示例中，“objstring”对象的类型在运行时将是 System.String。您也可以将任何方法的返回值赋给动态对象。以下代码片段说明了这一点：

```csharp
static void Main(string[] args)
{
    dynamic objdynamic = GetDynamicObject();
}
public static int GetDynamicObject()
{
    int i = 3;
    int j = 4;
    return i + j;
}
```

2 CodeGuru 员工 (2010)，使用 C# 4.0 和 Microsoft Visual Studio 进行动态编程，CodeGuru

现在让我们展示在使用动态静态类型时可能发生的几个 RuntimeBindingException 示例。

```csharp
dynamic dynnullvalue = null;
dynamic objtype = dynnullvalue.GetType();
```

上述代码在编译时可以工作，但在运行时会抛出异常，因为第二条语句试图访问 null 引用的类型。动态对象无法对 null 引用执行对象绑定。

```csharp
dynamic objdynamic = "Dynamic Programming Sample";
int i = objdynamic;
```

上述代码在运行时会给出隐式转换错误（字符串无法转换为整数）。Dynamic 也会对不存在的属性或方法给出运行时异常。以下代码片段将出于同样的原因抛出 RuntimeBindingException。

```csharp
dynamic objdynamic = "Dynamic Programming Sample";
int i = objdynamic.IntValue; // Property doesn't exist
int j = objdynamic.GetIntValue(); // Method doesn't exist
```

现在让我们为您演示 dynamic 关键字的一个工作示例。为了创建示例 C# 编程控制台应用程序，我使用了带有 .NET Framework 4.0 的 Microsoft Visual Studio 2010 Ultimate Edition。首先，我创建了一个带有名为 ConvertCurrency() 的 1 个方法的货币转换类。这个 ConvertCurrency() 方法使用转换因子将源货币转换为目标货币类型。以下是 CurrencyConvert 类的代码片段。

```csharp
public class CurrencyConversionService : ICurrencyConversionService
{
    public double ConvertCurrency(string fromCurrency, string toCurrency, double amount)
    {
        if (fromCurrency.Length <= 0 || toCurrency.Length <= 0)
            return 0;
        if (amount <= 0)
            return 0;
        switch (fromCurrency)
        {
            case "INR":
                if (toCurrency.Trim().ToString() == "USD")
                    return amount * 0.0214938;
                if (toCurrency.Trim().ToString() == "EUR")
                    return amount * 0.0175683;
                if (toCurrency.Trim().ToString() == "GBP")
                    return amount * 0.0145759;
                break;
            case "USD":
                if (toCurrency.Trim().ToString() == "INR")
                    return amount * 45.67;
                if (toCurrency.Trim().ToString() == "EUR")
                    return amount * 0.817748;
                if (toCurrency.Trim().ToString() == "GBP")
                    return amount * 0.678214;
                break;
            case "GBP":
                if (toCurrency.Trim().ToString() == "INR")
                    return amount * 68.5929;
                if (toCurrency.Trim().ToString() == "EUR")
                    return amount * 1.20610;
                if (toCurrency.Trim().ToString() == "USD")
                    return amount * 1.47431;
                break;
            default:
                return 0;
        }
        return 0;
    }
}
```

接下来，我们编写 main() 方法来展示静态 CurrencyConvert 类和动态对象是如何工作的。如果您传递相同的输入参数，两种情况都会得到相同的转换值。main() 方法的代码示例如下所示：

```csharp
class Program
{
    static void Main(string[] args)
    {
        CurrencyConvert objConverter = GetConverter();

        Console.WriteLine(
            objConverter.ConvertCurrency("USD",
            "INR", 50));

        Console.Read();

        // Dynamic

        dynamic dyobjConverter = GetConverter();

        Console.WriteLine(dyobjConverter.ConvertCurrency("USD", "INR", 50));

        Console.ReadLine();
    }

    public static CurrencyConvert GetConverter()
    {
        CurrencyConvert objConverter = new CurrencyConvert();

        return objConverter;
    }
}
```

## 动态与方法重载

在重载方法中，运行时根据输入参数的数据类型确定必须调用哪个函数。我们开发了一个带有 add 函数两个重载版本的计算器类，以展示动态对象的运行时解析。以下是我计算器类的代码示例。

```csharp
class Calculator
{
    public double Add(int i, double j)
    {
        return i + j;
    }

    public double Add(int i, int j)
    {
        return System.Convert.ToDouble(i + j);
    }
}
```

接下来，我们在 main() 方法中编写了以下代码部分，以动态调用 add 方法。

```csharp
static void Main(string[] args)
{
    Calculator objcal = new Calculator();
    dynamic myDynamic = GetIntValue();
    dynamic myDynamic1 = GetDoubleValue();
    Console.WriteLine(objcal.Add(myDynamic,
    myDynamic1));
    Console.ReadLine();
    dynamic myDynamic2 = GetIntValue();
    dynamic myDynamic3 = GetIntValue();

    Console.WriteLine(objcal.Add(
    myDynamic2, myDynamic3));
    Console.ReadLine();
}

public static int GetIntValue()
{
    return 10;
}

public static double GetDoubleValue()
{
    return 10.25;
}
```

第一次调用 objcal.Add(myDynamic, myDynamic1) 方法时。因为动态输入参数类型是整数和双精度浮点数，所以调用了计算器类的 Add(int i, double j) 重载方法。同样，objcal 第二次调用 Add 函数。Add(myDynamic2, myDynamic3)，即针对匹配输入参数数据类型的计算器类重载方法，由 Add(int i, int j) 表达式调用。

## 结论

开发者现在可以使用 dynamics 进行互操作调用。您也可以使用 dynamic 来调用 COM 对象的函数。dynamic 关键字可以用来替换您之前编写的复杂反射代码，但它也带来某些缺点。例如，我们无法调用扩展方法或匿名函数。

## 了解反射

反射是托管代码能够读取其元数据以了解程序集的过程。它允许代码检查同一程序集中的其他代码。如果对象不符合已知接口，Java 的静态类型系统并不设计用于支持 "doSomething" 方法。但是使用反射，您的代码可以查看对象并确定它是否具有 "doSomething" 方法。此外，如果需要，您可以调用它。

在 C# 中使用反射，您可以动态创建类型的实例并将该类型绑定到现有对象。此外，您可以从当前对象获取类型并访问其属性。每当您在代码中使用特性时，反射都会为您提供访问权限，因为它提供描述模块、类型和程序集的 Type 对象。

### 在 C# 中定义反射

要了解反射，您应该了解一些关于模块、类型和成员的基础知识：

- 程序集包含模块。
- 模块包含类型。
- 类型包含成员。

当您需要检查程序集的内容时，必须使用反射，因为在查看 Visual Studio 编辑器 IntelliSense 时，您可以通过在对象前键入 "." 来获取对象的所有成员。

当程序从其程序集中提取元数据，然后使用它来修改其行为或


通知用户。你可以将 Reflection 与 C++-RTTI（运行时类型信息）进行评估，只不过它拥有强大得多的功能。当你编写想要使用 Reflection 的 C# 程序时，可以使用 typeof 运算符或 GetType() 方法来获取对象的 Type。

## A Simple Use Case

Reflection 还可以创建名为类型浏览器的应用程序，允许用户选择类型，然后读取所提供的数据。本示例详细说明了如何使用静态方法 GetType 来确定变量的类型：

```
// Using GetType to obtain type information:
int i = 42;
System.Type type = i.GetType();
System.Console.WriteLine(type);
```

上述示例将得到以下输出：

- System.Int32
- C# 中的 Reflection 示例
- 在 C# 中实现 Reflection 需要两个步骤。
- 首先获取“类型”对象，
- 使用 Type 浏览“属性”和“方法”等成员。

这是从系统程序集创建 DateTime 类实例的方式：

```
// create instance of class DateTime
DateTime dateTime = (DateTime)Activator.CreateInstance(typeof(DateTime));
```

要访问 Test.dll 程序集中的示例类 Calculator，Calculator 类必须定义如下：

```
namespace Test
{
    public class Calculator
    {
        public Calculator() { ... }
        private double __number;
        public double Number { get { ... } set { ... } }
        public void Clear() { ... }
        private void DoClear() { ... }
        public double Add(double number) {
        ... }
        public static double Pi { ... }
        public static double GetPi() { ... }
    }
}
```

然后，你就可以使用 Reflection 加载 Test.dll 程序集了：

```
// dynamically load an assembly from file
Assembly testAssembly = Assembly.LoadFile(@"c:\Test.dll");
```

要创建计算器类的实例：

```
// get type of class Calculator from just
// loaded assembly
Type calcType = testAssembly.GetType("Test.Calculator");
// create instance of class Calculator
object calcInstance = Activator.CreateInstance(calcType);
```

并获取其成员（以下示例详细说明如何获取 public double Number 属性的值）：

```
// get info about the property: public
double Number
PropertyInfo numberPropertyInfo = calcType.GetProperty("Number");
// get value of property: public double Number
double value = (double)numberPropertyInfo.GetValue(calcInstance, null);
// set value of property: public double Number
numberPropertyInfo.SetValue(calcInstance, 10.0, null);
```

## How Reflection in C# Works

Reflection 的关键类是 System.Type 类，这是一个表示公共类型系统 (CTS) 中类型的抽象类。每当你使用此类时，可以查找模块和命名空间中使用的类型，并确定给定类型是引用类型还是值类型。你可以分析相应的元数据表来浏览这些项目：

- 字段。
- 属性。
- 方法。
- 事件。

还可以通过 Reflection 实现后期绑定。具体来说，你在编译时不知道要加载哪个程序集。在这种情况下，可以要求用户在运行时输入程序集名称和 Type，以便应用程序加载相应的程序集。使用 System.Reflection.Assembly 类，可以使用三个静态方法直接加载程序集：

1. LoadFrom。
2. LoadFile。
3. LoadWithPartialName。

当你思考程序集是逻辑 DLL 或 EXE 且清单是程序集的全面概览时，那么 CTS 的可移植可执行 (PE) 文件扩展名为 .dll 或 .exe 就很合理了。PE 文件中主要是元数据，其中包含多种多样的表：

- 方法定义表。
- 字段定义表。
- 类型定义表。

当你分析这些表时，可以检索程序集的属性和类型。

## Uses for Reflection in C#

C# 中 Reflection 的用途非常多，这里列举了一些：

- 使用 Module 获取模块中定义的所有全局和非全局方法。
- 使用 MethodInfo 查看参数、名称、返回类型、访问修饰符和实现详细信息。
- 使用 EventInfo 确定事件处理程序数据类型、名称、声明 Type 和自定义属性。
- 使用 PropertyInfo 获取属性的声明 Type、反射 Type、数据类型、名称和可写状态，或获取和设置属性值。
- 使用 CustomAttributeData 了解自定义属性的信息，或在不创建更多实例的情况下查看属性。
- Reflection 的其他用途包括构建符号表以确定要持久化的字段，并通过序列化实现。
- 使用 ConstructorInfo 获取构造函数的参数、访问修饰符和实现详细信息。
- 使用 Assembly 加载程序集清单中列出的模块。

## Using Dynamic Type

动态数据类型是在 C# 4.0 中引入的。动态数据类型是动态的，声明时不需要初始化。这也意味着动态类型没有预定义的类型，可以存储任何数据。

### How Does Dynamic Type Work?

老实说，当你将变量声明为 dynamic 时，你指示编译器关闭编译时类型检查。dynamic 是 System.Object 类型，但使用前不需要显式转换值。我们稍后会讨论这个问题。

目前，让我们通过一些示例来说明 dynamic 类型的工作原理。

我们可以先创建一个动态变量：

```
dynamic testVariable = 5;
Console.WriteLine(testVariable.GetType());
```

你能想象 Console.WriteLine() 的输出吗？这不难想象——当然是 System.Int32。

那么如果我们将 testVariable 的值更改为完全不同的内容（例如 "Hello World"）会发生什么呢？

我们可以这样做吗？

让我们看看。

```
testVariable = "Hello World";
Console.WriteLine(testVariable.GetType());
```

现在我们得到的输出是 System.String。

但如果我们现在想对值进行递增等操作，将会得到一个异常：

```
Console.WriteLine(testVariable++);
```

代码会编译通过，但在运行应用程序时会得到一个异常：

RuntimeBinderException 是使用动态类型时你最常会看到的异常。正如异常消息所示，我们不能对字符串类型的变量使用 ++ 运算符，异常通知中已说明这一点。这意味着 dynamic 类型的行为就像我们最后赋给它的类型一样。

再举一个总结性的例子。

我们有一个类，它提供某个日志实现的实例：

```
public class Logger
{
    public void LogInfo(string message)
    {
        Console.WriteLine($"INFO: {message}");
    }
    public void LogWarning(string message)
    {
        Console.WriteLine($"WARNING: {message}");
    }
    public void LogError(string message)
    {
        Console.WriteLine($"ERROR: {message}");
    }
}

public class LoggerFactory
{
    public static Logger GetLogger()
    {
        return new Logger();
    }
}
```

```
}
dynamic logger = LoggerFactory.GetLogger();
logger.LogInfo("Hi");
logger.LogWarning("You are going to enter a time warp");
logger.LogError("System is malfunctioning");
logger.LogTrace("Communication lost");
```

从编译器的角度来看，一切都很舒适。但再次，我们得到了 RuntimeBinderException，因为未定义 LogTrace 方法。

## Short Overview of DLR

既然我们已经了解了动态类型的工作原理，让我们稍微讨论一下幕后的原理。

DLR（动态语言运行时）使动态类型在 C# 这种静态类型语言中易于使用。DLR 将一组执行动态工作的服务附加到 CLR 上。

正如我们所看到的，DLR 包含在 CLR 已有功能中的服务包括调用站点缓存、表达式树和动态对象互操作性。

## Call Site Caching

DLR 提供了一种缓存先前调用的操作的方法，以实现操作执行的最大效率。动态调用站点是你可以在动态对象上使用 a.b() 和 a+b 函数的位置。DLR 缓存执行这些操作时使用的对象类型，并存储


将它们存储在缓存中。如果再次执行类似操作，DLR 可以从该缓存中检索信息。

## 表达式树

表达式树将代码构建为树状数据结构，其中每个节点都是一个表达式，例如方法调用或二元运算。DLR 通过赋值、控制流和其他语言建模节点扩展了 LINQ 表达式树。

## 动态对象互操作性

为了实现与不同语言的互操作性，并使作者能够实现动态库，DLR 提供了一组用于此目的的类和接口：IDynamicMetaObjectProvider、ExpandoObject、DynamicMetaObject 和 DynamicObject。

DLR 的优势如下：

- 将动态语言移植到 .NET 的过程简化。
- 允许在静态语言中使用动态特性。
- 增强静态语言与动态语言之间的库共享和通信。
- 快速分发和调用（使用缓存）。

总而言之，DLR 使动态类型得以像我们所熟知的那样工作，没有它及其提供的机制，我们将无法使用动态类型。

## 为什么应该使用动态类型

到此，你可能已经了解在哪些地方可以使用动态类型。但让我们来探讨一些常见场景，动态类型可能在这些场景中增强我们的应用程序，并让我们作为开发人员的生活更加舒适。

首先，让我们明确 dynamic 并非万能解决方案。我们不应该仅仅因为能够使用它就尝试使用它。

尽管动态类型有其自身的优点，但在编写代码时，动态对象更难处理，因为由于动态类型的特性，我们没有针对它们的 IntelliSense。另一方面，如果我们需要到处实现动态类型，那可能是使用了错误类型的语言。动态语言最适合这类情况。

那么，应用动态类型的典型场景有哪些：

- 用于与其他类型的动态语言通信
- 当我们不熟悉（或不关心）预期对象类型时，简化 API 调用的响应

好的，那么让我们来看看 dynamic 的一些具体示例。

## 动态类型 vs. 反射

反射是一种获取抽象 System.Object 类型并调用其成员的机制，而无需了解该对象的具体类型。

举个例子，让我们看看典型的反射流程是什么样子：

```
EmployeeFactory employeeFactory =
GetEmployeeFactory();
object firstEmployee = employeeFactory.
GetFirstEmployee();
Type firstEmployeeType = firstEmployee.
GetType();
object workStatusObject =
firstEmployeeType.
InvokeMember("GetWorkStatus", BindingFlags.
InvokeMethod, null, firstEmployee, null);
WorkStatus workStatus = Enum.Parse<WorkStatus>(workStatusObject.ToString());
Console.WriteLine(workStatus.ToString());
```

尽管这段代码为了实现其目的显得非常复杂和冗长，但它确实获取了员工的工作状态。所有这些代码都是为了调用一个方法而编写的。

因为我们的 EmployeeFactory 类将员工作为通用 System.Object 返回，所以会出现这种情况。System.Object 是所有其他类的基本类，如果我们不知道应该预期什么类型的对象，可以使用它。

要调用 System.Object 的方法，对于该对象，我们必须先确定它是什么类型的对象。我们通过调用 object.GetType() 方法来做到这一点。然后，使用 InvokeMember() 方法，我们就能在 firstEmployee 对象上执行 GetWorkStatus 函数。

经过一些枚举解析后，我们最终可以确定 firstEmployee 的工作状态。

虽然看起来有点复杂，但它是可行的。

现在让我们看看使用 dynamic 时相同示例是什么样子：

```
EmployeeFactory employeeFactory =
GetEmployeeFactory();
dynamic firstEmployee = employeeFactory.
GetFirstEmployee();
WorkStatus workStatus = firstEmployee.
GetWorkStatus();
Console.WriteLine(workStatus);
```

嗯，这看起来容易得多，而且非常易读。类型和方法名称不必被当作字符串来考虑。

作为动态类型与反射之争的结果，我们将获得：

- 更清晰、更易读的代码。
- 由于动态类型缓存，性能良好。
- 代码中没有硬编码字符串。
- 更简单的实现。

此示例仅用于说明目的；反射和动态类型都必须谨慎使用，而不能仅仅“因为我们可以”就使用。

两者都可能降低应用程序的性能，并引入本可通过正确实现静态机制和抽象来避免的错误。

## Var vs. Object vs. Dynamic

如果你是 C# 世界的初学者，可能仍在区分这三个主要关键字。

让我们下面来讨论它们。

### Var 关键字

Var 用于在方法作用域中隐式对变量进行类型化。该变量是强类型的，但编译器会在运行时决定它将是什么类型。我们甚至可以通过将鼠标悬停在 var 关键字上来注意到类型。

我们的观点是 var 增强了代码的可读性，应该使用它，因为通常我们不需要显式地对变量进行类型化。

如果类型很复杂。

举个例子，Dictionary<string, IEnumerable<Employee>> 或更复杂的类型。变量的类型不能在运行时更改。

```
var imNumber = 10; //implicitly typed variable
int exNumber = 10; //explicitly typed variable
```

### Object 关键字

object 是 System.Object 的别名。object 是 C# 中的基类。C# 中的每个类都派生自 System.Object，我们可以利用这一事实来构建更通用的代码库。我们将通过 object 类型在运行时获取正在处理的对象的具体类型。同时，我们可以使用 System.Object 获得几乎任何抽象，有时我们被迫使用反射来实现目标，这并不理想。

如果你想使用分配给 System.Object 变量的类型，我们需要先显式地将其强制转换。例如：

```
object testObj = 10;
testObj = (int)testObj + 10;
```

### Dynamic 关键字

Dynamic 是一种对象类型，但它绕过了编译器类型检查。我们可以将任何内容赋值给 dynamic 变量，而无需为编译器或类型感到困惑。它使用 DLR 的功能，DLR 是 CLR 的扩展。虽然绕过编译器检查很简单，但如果不谨慎使用，可能会导致意外行为。我们不需要在尝试不同操作之前显式地对行为进行强制转换。

```
dynamic testDynamic = 10;
testDynamic = testDynamic + 25;
RuntimeBinderException
```

RuntimeBinderException 是我们在执行时可能遇到的异常，如果动态类型无法解析我们在不支持该操作的类型上提供的操作。

简单来说，想象你正在尝试对静态类型执行某个操作，而该静态类型未实现该行为。

例如，尝试递增字符串。或者在整数上调用 .Split()。

不过，事情并不那么简单，我们必须注意一些问题。例如，在已赋予 ICollection 的动态对象上调用 .Count()：

```
public static void ExamplePrintCount(ICollection collection)
{
    dynamic d = collection;
    Console.WriteLine("Static typing: {0}", collection.Count);
    Console.WriteLine("Dynamic typing: {0}", d.Count);
}
```

如果通过传递 int 数组来运行此示例：

```
ExamplePrintCount(new int[20]);
```

你想象结果会是什么？

假设你猜测第一个 Console.WriteLine() 将输出 2，而第二个会抛出 RuntimeBinderException，那么你的猜测是正确的。

## 评估

C# 是一种由 Microsoft 与 .NET 平台共同开发的现代面向对象通用编程语言。使用 C# 和 .NET 平台开发的软件极其多样：办公和 Web 应用程序、桌面应用程序、移动应用程序、游戏等。C# 是一种高级语言，类似于 Java 和 C++，在一定程度上也类似于 Delphi、VB.NET 和 C 等语言。由于所有 C# 程序都是面向对象的，它们在类中保存一组定义，这些类由方法组成，而这些方法包含程序逻辑——计算机运行的指令。

毫无疑问，C# 是最流行的编程语言之一。它被全球数百万开发人员使用。此外，由于 C# 是由 Microsoft 作为其新的应用程序开发和执行平台（.NET Framework）的一部分创建的，该语言在基于 Microsoft 的公司、组织和个人开发者中被广泛应用。

C# 是一种面向对象的编程语言；所有用于构建软件系统的现代编程语言都是如此。面向对象编程的优势在许多段落中都有提及


本书，但就目前而言，你可以将面向对象语言视为具有属性并能够执行操作的语言。本书通过现实世界示例介绍面向对象编程的概念。随后，你将深入学习泛型和集合等高级概念，并熟悉对象和LINQ。在书末，你将使用应用程序组件，这些组件将阐明本书中解释的所有概念。

本书采用独特且实用的方法，面向零基础初学者教授C#。它从教授基础知识开始，通过实践方式介绍语言的重要特性和细微差别，让你熟悉C#编程，帮助你流畅地掌握概念。

我们将从检查C#中的原始类型和变量开始——它们是什么以及如何使用它们。首先，我们将回顾所有数据类型——整数类型、实数浮点类型、布尔类型、字符类型、字符串和对象类型。接着，我们将介绍变量、它们的特性、如何声明变量、如何为变量赋值，以及什么是变量初始化。同样重要的是熟悉C#中数据类型的主要类别——值类型和引用类型。我们还将讨论字面量，它们是什么以及有哪些类型的字面量。

在了解语言基础知识后，你需要花一些时间学习数组，作为操作同类型元素序列的手段。本书解释了数组是什么，以及如何声明、创建和实例化数组以访问其元素。你将能够检查一维数组和多维数组，并学习遍历数组的各种方法、从标准输入读取以及向标准输出写入。沿途将提供许多可用数组解决的练习示例，以向你展示这些工具有多有用。

此外，你将详细了解编程中的子程序，在C#中称为方法。我们将描述何时以及为何使用方法；展示如何声明方法以及什么是方法签名。你将学习如何创建自定义方法以及如何随后调用它，使用参数以及处理方法时的一些既定做法。同样，所有这些都将通过详细解释的示例来支持。

回到面向对象编程的原则，准备好深入了解类继承、接口实现、数据和行为抽象、数据封装和隐藏实现细节、多态性以及虚方法等概念。更不用说内聚和耦合的原则了。我们还将简要概述面向对象建模以及基于特定技术问题的对象模型创建。

你还将接触到C#的一些更高级功能。具体来说，我们将特别关注阐明如何使用lambda表达式和LINQ对集合进行查询。本书详细解释了如何使用扩展方法为已创建的类添加功能。我们将熟悉匿名类型，并简要描述其性质和用法。此外，我们还将回顾lambda表达式，并在实践中展示大多数内置lambda函数的工作原理。

本书还包含关于流行.NET技术语言集成查询（LINQ）的一个章节，它允许在数组、列表和其他对象上执行各种查询（如搜索、排序、求和和其他组操作）。它被特意放在书末，在数据结构和算法复杂度的基本章节之后。其原因在于，优秀的程序员应该知道对列表进行排序或根据条件在数组中搜索时会发生什么，以及这些操作需要多少步骤。如果应用了LINQ，给定查询如何运行以及需要多少时间就不那么明显了。LINQ是一种非常强大且广泛使用的技术，但必须在后期阶段掌握，即在你熟悉编程基础和主要算法之后。否则，你可能会学会编写低效代码，却不了解其工作原理以及在后台运行了多少操作。

作为初学者，无需担心，因为学习C#相当简单。然而，要了解C#，你至少应该对编写代码有基本概念，即使你尚未构建第一个应用程序或程序。与更复杂的语言相比，C#的学习曲线相对较低。

如果你打算在行业中开始职业生涯，可以尝试查看程序员招聘网站，你会亲眼看到C#和.NET专家的需求非常高。PHP、C++和其他技术专家的需求远低于C#和Java工程师。同时，对于优秀的有经验的程序员来说，他们使用的语言并无重大意义，因为他们懂得如何编程。无论任务可能需要什么语言和技术，他们都能快速掌握。因此，你的目标不仅是学习C#，而是要获得对编程的理解。在掌握编程基础并学会算法思维后，当你接触其他编程语言时，你会亲眼看到它们与C#有多少共同点，以及学习它们有多容易。

编程建立在多年来几乎不变的原则之上，本书教授的正是这些原则。你应该意识到，编程的本质是在不同层面上控制计算机的工作。这是通过程序员的“指令”和“命令”（也称为编程指令）来完成的。“编程”意味着通过指令序列来协调计算机的工作。这些命令以书面形式给出，并由计算机（分别由操作系统、CPU和外围设备）隐式遵循。因此，“编程”意味着能够编写多个指令序列，以组织计算机的工作并最终实现某个结果。这些指令序列称为“计算机程序”或“脚本”。为完成某项工作或获得某个结果而设计的一系列步骤称为算法。这就是编程与算法的关系。

简单来说，编程涉及通过一系列步骤描述你希望计算机做什么。而程序员是创建这些控制计算机指令的专业人士。这些指令称为程序。存在大量程序，它们使用不同种类的编程语言开发。每种语言都面向在不同层面上控制计算机。有些语言面向机器级别（最低级别），例如汇编语言。其他语言在系统级别（与操作系统交互）最有用，例如C。还有用于创建应用程序的高级语言。这类语言包括C#、Java、C++、PHP、Visual Basic、Python、Ruby、Perl、JavaScript等。当程序员使用C#时，他以高级别发出命令，就像工厂总经理的位置一样。以C#编写的程序形式给出的指令可以直接或通过操作系统访问和控制几乎所有计算机资源。

本书旨在教你，除了编程基础知识之外，正确的算法思维以及在编程中使用基本数据结构。数据结构和算法是程序员最重要的基础技能。如果你对它们有良好的理解，你将不会在精通任何软件技术、开发工具、框架或API方面遇到任何困难。这就是最严肃的软件公司在招聘员工时所依赖的。这一点在谷歌和微软等大公司的招聘面试中得到了证明，这些面试完全依赖算法思维和对所有基本数据结构和算法的了解。

C#是具有中级到高级编码经验的开发人员的绝佳选择。虽然专家承认该语言具有合理的复杂性，但他们也确认它相当直接，making


它简单易学且性能出色。由于 C# 是一流语言，这意味着它具有出色的可读性，并且可以自动化那些需要花费大量时间才能取得微小成果的复杂任务。一旦你接触 C# 并花时间掌握它，你就可以期望从业余爱好者迅速成长为专家。

在构建 Web 应用程序时，有许多部分需要理解，初次接触基础概念时可能会感到有些模糊。本 C# 精通指南也会确保关注一些附加主题，如果它们有重叠，以两种不同方式听到相同内容的解释只会让理解更加清晰。

尽管如此，本书不会教你如何使用整个 .NET 平台、如何使用数据库、如何开发移动应用程序、创建基于窗口的图形用户界面 (GUI) 和富互联网应用程序 (RIA)。你不会学习如何开发像 Zoom、MS Word 这样的复杂软件应用程序和系统，或者像 Facebook 这样的社交网络，以及像 Amazon.com 这样的零售网站。也没有任何其他单本书能做到。这类项目需要多年的辛勤工作和经验，而本书中的知识只是任何未来程序员的一个绝佳起点。

掌握编程基础是一项关键任务，需要花费大量时间。即使你变得非常出色，也不可能在一两个月内学好编程。为了学习任何人类技能，你需要阅读、观看或被展示如何做，然后亲自尝试并大量练习。编程也是如此——你必须阅读、观看或聆听如何做，最重要的是，亲自尝试。

然后你可能会成功，也可能不会，你会再试一次，直到最终意识到你已经学会了。请记住，学习是一步步、连续地、一系列地进行的，需要付出大量努力并保持一致性。

在提供这些免责声明后，人们可能会得出结论：C# 是一门伟大的语言，其新功能如此独特，无疑将在开发者和 IT 学习社区中占有一席之地。因此，如果你想为这样具有巨大增长潜力的趋势做出贡献，现在是开始的好时机。事物尚未完全确立。许多服务仍有待开发，你自己制作的一个小型个人项目可能会对语言社区的发展和进步产生相当大的帮助。你现在拥有开始创作所需的所有信息。

# Index

- A
  - 抽象类，138–140, 165–166
  - 可访问性，28–29
  - Action.Base, 207
  - Action.Derived, 207–208
  - Active Server Pages (ASP) 语言, 7
  - Add() 方法, 183
  - 算术运算符, 80–83
  - 数组和运算符, 77–80
  - ASP 语言，参见 Active Server Pages 语言
  - 程序集清单, 46–47
  - 程序集运算符, 84–88
  - 异步函数, 227–229
    - 带回调, 229–230
  - 异步 Lambda, 236–238
  - 特性, 130

- B
  - 基类, 141
  - BeginInvoke, 227
  - 二进制代码复用, 184
  - 二元运算符, 55
  - 布尔数据类型, 57–58
  - 布尔表达式, 84
  - 自底向上方法, 266
  - C# 构建基块, 27
    - .NET 中的程序集, 44
    - 程序集清单, 46–47
    - DLL 冲突, 48
    - 全局程序集缓存 (GAC), 45–46
    - 解决方案, 48–49
    - 版本控制问题, 47–48
    - 公共语言基础结构 (CLI), 35
    - 公共语言规范, 36
    - 公共类型系统, 35
    - 元数据, 36
    - 虚拟执行系统 (VES), 36
  - .NET Framework, 37
    - 公共语言运行时 (CLR), 37
    - 框架类库 (FCL), 37–44
  - 成员, 27
    - 可访问性, 28–29
    - 构造函数, 33–34
    - 事件, 34
    - 表达式, 34
    - 字段, 29
    - 终结器, 34
    - 函数成员, 33
    - 实例方法, 31
    - 方法体和局部变量, 30-31
    - 方法重载, 31-32
    - 方法, 29-30
    - 运算符, 34
    - 参数, 30
    - 语句, 35
    - 静态方法, 31

- C
  - Calculator 类, 277
  - 回调函数, 230
  - 带回调的异步函数, 229-230
  - 调用站点缓存, 283
  - CIL，参见 公共中间语言
  - 类, 20, 89, 130, 131
    - 访问修饰符, 20-21
  - 类和对象, 90, 149-150
    - 访问对象的字段, 96
    - 访问对象的内存和属性, 96-97
    - 调用对象的方法, 97-98
    - 创建和使用对象, 94-95
    - 释放对象, 95
    - 系统类, 93-94
  - 类变量, 64-65
  - CLI，参见 公共语言基础结构
  - C 类面向对象语言 (COOL), 3
  - 闭包, 233
  - CLR，参见 公共语言运行时
  - CLS，参见 公共语言规范
  - 公共中间语言 (CIL), 39
  - 公共语言基础结构 (CLI), 35
  - 公共语言规范, 36
  - 公共类型系统, 35 元数据, 36
  - 虚拟执行系统 (VES), 36
  - 公共语言运行时 (CLR), 4, 35, 37, 267
  - 公共语言规范 (CLS), 35
  - 公共类型规范 (CTS), 5
  - 公共类型系统 (CTS), 35, 278
  - 编译时多态性, 143
  - 编译 C# 程序, 148
    - 抽象类, 165-166
    - 类和对象, 149-150
    - 构造函数和析构函数, 154-156
    - 析构函数, 158-160
    - 函数重载, 160-162
    - 隐藏方法, 163-165
    - 接口, 167–169
    - 多重类声明, 150–151
    - 分部类, 151–153
    - 密封类, 166–167
    - 静态类, 154
    - 静态构造函数, 156–158
    - 虚方法, 162–163
  - Connect() 方法, 133
  - Console.WriteLine 方法, 220
  - 常量, 70
    - 替代方案, 73–74
    - 用作常量的类型, 72–73
  - 常量变量, 66–68
  - 约束, 196–198
  - 构造函数, 22, 33–34, 98
    - 和析构函数, 154–156
    - 带参数, 98
    - 调用构造函数, 99–101
    - 静态字段和方法, 101–103
  - ConvertCurrency() 方法, 269
  - COOL，参见 C 类面向对象语言
  - 泛型中的协变和逆变, 206
    - 带逆变类型参数的泛型接口, 210–212
  - CTS，参见 公共类型系统规范；公共类型系统
  - 花括号, 23–26

- D
  - 数据类型, 22–23, 51 数组和运算符, 77–80
    - 布尔, 57–58
    - 常量, 70
    - 常量替代, 73–74
    - 用作类型, 72–73
    - double, 56–57
    - integer, 55–56
    - 引用数据类型, 53
    - 运算符, 54–55
    - 指针数据类型, 54
    - 引用类型和值类型, 75–77
    - string, 58–59
    - 值数据类型, 52–53
    - 变量, 59
    - 常量变量, 66–68
    - 实例变量和静态变量之间的区别, 65–66
    - 实例变量或非静态变量, 61–64
    - 静态变量, 61–64
    - 局部变量, 59–61 只读变量, 68–70
    - 静态变量或类变量, 64–65
  - DemoEncaps, 172
  - 派生类, 141
  - 析构函数, 158–160
  - displayData(), 165
  - Dispose() 方法, 159
  - DLR 库，参见 动态语言运行时库
  - “doSomething” 方法, 275
  - .NET CLR 系统, 95
  - .NET Framework, 37, 93, 94, 291 程序集, 44 程序集清单, 46–47 DLL 冲突, 48
    - 全局程序集缓存 (GAC), 45–46
    - 解决方案, 48–49
    - 版本控制问题, 47–48
    - 公共语言运行时 (CLR), 37
    - 框架类库 (FCL), 37
    - 应用模型, 37–39
    - 面向用户的 .NET Framework, 40–42
    - 重要要点, 42
    - 语言互操作性, 39–40
    - 作为多语言框架, 43–44
    - 面向用户, 40–42
  - .NET 语言, 5, 6
  - Double 数据类型, 56–57
  - 动态和静态语言的优势, 259
    - 递归与动态规划, 263
    - 动态规划方法, 263
    - 递归与迭代, 263
    - 自顶向下方法, 263
    - 优势, 264–265
    - 自底向上方法, 266
    - 关键点, 266
  - Dynamic 关键字, 289
  - 动态语言运行时 (DLR) 库, 266–267
  - DynamicObject, 284
  - 动态编程, 257, 266
    - 动态和方法重载, 272–274
  - 和方法重载, 272–274
    - 递归与动态规划, 263
    - 动态规划方法, 263
    - 递归与迭代, 263
    - 自顶向下方法, 263
    - 优势, 264–265
    - 自底向上方法, 266
    - 关键点, 266
    - 使用, 267–272
  - 动态类型, 281
    - 调用站点缓存, 283
    - dynamic 关键字, 289
    - 动态对象互操作性, 284
    - dynamic 与反射, 286
    - 表达式树, 284
    - 使用的必要性, 284
    - object 关键字, 288
    - var 关键字, 288
    - var 与 object 与 dynamic, 288
    - 工作原理, 281

- E
  - 封装, 135–137, 146
    - 优势, 172
  - EndInvoke, 228
  - 枚举, 110–118
  - 事件, 34
  - ExpandoObject DynamicMetaObject, 284
  - 表达式, 34





- 表达式树，284
- 可扩展标记语言 (XML)，4

## F

- FCL，参见 框架类库
- 字段，29
- 终结器，34
- First() 方法，248
- FirstOrDefault()，248
- 框架类库 (FCL)，37
  - 应用模型，37–39
  - 面向用户的 .NET Framework，40–42
  - 重要要点，42
  - 语言互操作性，39–40
  - 作为多语言框架，43–44
- 函数式编程，214
  - 异步函数，227–229
  - 带回调的异步函数，229–230
  - 优点，215–218
  - C# 函数式编程，225–226
  - 闭包，233
  - 函数运算，223–225
  - 函数类型，218–223
  - 高阶函数，226–227
  - 元组，230–232
- 函数重载，160–162

## G

- GAC，参见 全局程序集缓存
- 泛型类和方法，186–189
- 泛型方法，185–186
- 泛型，179, 180
  - C# 约束，189–191
  - C# 多重约束，191–193
  - 特性，181
  - 二进制代码复用，184
  - 性能，183–184
  - 类型安全，182–183
  - 泛型中的协变和逆变，206
  - 带逆变类型参数的泛型接口，210–212
  - 泛型类和方法，186–189
  - 泛型方法，185–186
  - 泛型类型，193–196
  - 约束，196–198
  - 多重约束，205
  - 非空约束，204
  - 引用类型约束，201–203
  - 特殊类型约束，204–205
  - 类型约束，198–200
  - 类型推断，206
  - 值类型约束，203
  - 值类型与非托管约束，204
- 全局程序集缓存 (GAC)，45–46

## H

- 图形用户界面 (GUI)，297
- GUI，参见 图形用户界面
- HelloEveryoneApp，24
- 隐藏方法，163-165
- 层次继承，175-177
- 高阶函数，226-227
- C# 的历史，6
  - 1.0 版，8
  - 1.2 版，8-9
  - 2.0 版，9
  - 3.0 版，9-10
  - 4.0 版，10-11
  - 5.0 版，11-12
  - 6.0 版，12-13
  - 7.0 版，13-14
  - 7.1 版，14
  - 7.2 版，14-15
  - 7.3 版，15
  - 8.0 版，16-17
  - 9.0 版，17-18

## I

- IComparable<T> 接口，198-199, 210
- IComparer<T> 接口，198-200, 210
- IDE，参见 集成开发环境
- IDynamicMetaObjectProvider，284
- IEnumerable<Base>，209
- IEqualityComparer<T>，210
- IIS，参见 互联网信息服务
- IL，参见 中间语言
- 继承，140-142, 146-147, 173
  - 优点，176-177
  - 层次继承，175-177
  - 如何简化工作，177
  - 多级继承，174
  - 多重继承，175
  - 单级继承，173-174
  - 类型，173-176
- 实例方法，31
- 实例变量和非静态变量，61-64
  - 与静态变量，65-66
- 整数数据类型，55-56
- 集成开发环境 (IDE)，3, 42
- 接口，167-169
- 中间语言 (IL)，4
- 互联网信息服务 (IIS)，7
- IsCompleted，228

## J

- JIT 编译，参见 即时编译
- 即时 (JIT) 编译，5

## K

- 关键字，using，19

## L

- Lambda 表达式，222, 230, 234
  - 异步 Lambda，236–238
  - 语句 Lambda，240–242
  - 变量作用域，238–240
- 语言集成查询 (LINQ)，9, 10, 242, 292, 293, 294
  - 优点，243–245
  - 聚合，250
  - 去重，248–250
  - 存在性操作，251
  - 差集，253
  - 分组，254–256
  - 交集，253
  - 并集，253
  - 筛选，247–248
  - 方法链，250–251
  - 命名空间，245–247
- 语言互操作性，39–40
- LINQ，参见 语言集成查询
- 局部变量，59–61
- 逻辑运算符，84

## M

- 主用户，103
- 类的成员，27
  - 可访问性，28–29
  - 构造函数，33–34
  - 事件，34
  - 表达式，34
  - 字段，29
  - 终结器，34
  - 函数成员，33
  - 实例方法，31
  - 方法体和局部变量，30–31
  - 方法重载，31–32
  - 方法，29–30
  - 运算符，34
  - 参数，30
  - 语句，35
  - 静态方法，31
- 元数据，36
- 方法，21–22, 29–30, 130, 133–135
  - 方法体和局部变量，30–31
  - 方法重载，31–32
- Microsoft 中间语言 (MSIL)，44
- MSIL，参见 Microsoft 中间语言
- 多级继承，174
- 多类声明，150–151
- 多重约束，205
- 多重继承，175

## N

- 命名空间，19, 118
  - 嵌套命名空间，123–125
- 嵌套命名空间，123–125
- 嵌套结构体，106–110
- Next(Value)，102
- 非静态变量，61–64
- 非空约束，204
- Nullable<T> 类型，203–204

## O

- object.GetType() 方法，287
- Object 关键字，288
- 面向对象编程 (OOP)，35, 127
  - C# 编程中的基本原则概念，129-130
  - 封装，优点，172
  - 实现，146
  - 编译 C# 程序，148-169
  - 封装，146
  - 继承，146-147
  - 多态性，147
  - 可重用性，147-148
  - 继承，173
  - 优点，176-177
  - 如何简化工作，177
  - 类型，173-176
  - 结构，130
  - 抽象类，138-140
  - 类，131
  - 封装，135-137
  - 继承，140-142
  - 方法，133-135
  - 对象，132-133
  - 多态性，142-146
- 对象，130, 132-133
- OOP，参见 面向对象编程
- 运算符，34, 54-55, 80
  - 算术运算符，80-83
  - 关系运算符，83
  - 赋值运算符，84-88
  - 逻辑运算符，84

## P

- 参数，30
- partial class Demo，152
- 部分类，151-153
- PE 文件，参见 可移植可执行文件
- 指针数据类型，54
- 多态性，142-147, 207
- 可移植可执行 (PE) 文件，44, 279
- 预定义数据类型，52
- private int radius，134-135
- public void SetRadius(int radius)，135

## R

- 只读变量，68-70
- 递归与动态规划，263
  - 动态规划的方法，263
  - 递归与迭代，263
- 引用数据类型，53
  - 运算符，54-55
  - 指针数据类型，54
- 引用类型约束，75-77, 201-203
- 反射，275
  - 在 C# 中定义反射，275-276
  - dynamic 与反射的对比，286
  - 用例，276-278
  - 在 C# 中的工作原理，278
  - C# 中反射的用途，280
- 关系运算符，83
  - 赋值运算符，84-88
  - 逻辑运算符，84
- ReturnCloseFunction，234
- 可重用性，147-148
- RIA，参见 富互联网应用
- 富互联网应用 (RIA)，297
- RuntimeBinderException，282, 289
- RuntimeBindingException，268
- 运行时多态性，143-144

## S

- 密封类，166-167
- 序列，102
- SetRadius() 方法，135
- ShapeAreaComparer，210
- 简单对象访问协议 (SOAP)，4
- 单级继承，173-174
- SOAP，参见 简单对象访问协议
- 语句 Lambda，240-242
- 语句，35
- 静态类，154
- 静态构造函数，156-158
- 静态字段和方法，101-103
- 静态语言，258
- 静态方法，31
- 静态变量/类变量，64-65
- 字符串数据类型，58-59
- C# 程序结构，18-19
- 结构体，103
  - 嵌套结构体，106-110
  - 结构体和构造函数，105-106
  - 带方法的结构体，104-105
- System.Type 类，278

## T

- 三元运算符，55
- TestClass<T> 类，184
- 元组，230-232
- 类型浏览器，276
- 类型约束，198-200
- 类型推断，206

## U

- 一元运算符，55
- 用户定义数据类型，52
- 探索用户定义类型，89
  - 类和对象，90
  - 访问对象的字段，96-98
  - 创建和使用对象，94-95
  - 释放对象，95
  - 系统类，93-94
  - 构造函数，98
  - 带参数的构造函数，98-101
  - 静态字段和方法，101-103
  - 枚举，110-118
  - 命名空间，118
  - 嵌套命名空间，123-125
  - 结构体，103
    - 嵌套结构体，106–110
    - 结构体和构造函数，105–106
    - 带方法的结构体，104–105

## V

- 值数据类型，52–53, 75–77
- 值类型约束，203
  - 非托管约束，值类型下放，204
- 变量，59
  - 常量变量，66–68
  - 实例变量和静态变量之间的差异，65–66
  - 实例变量/非静态变量，61–64
  - 局部变量，59–61
  - 只读变量，68–70
  - 静态变量/类变量，64–65
- Lambda 表达式中的变量作用域，238–240
- var 关键字，288
- var 与 object 与 dynamic 的对比，288
- VB.NET，6
- VES，参见 虚拟执行系统
- 虚拟执行系统 (VES)，36
- 虚方法，162–163

## X

- XML，参见 可扩展标记语言

