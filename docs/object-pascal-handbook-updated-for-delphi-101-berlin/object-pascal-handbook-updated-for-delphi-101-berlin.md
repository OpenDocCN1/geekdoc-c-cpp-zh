# Object Pascal 手册（Delphi 10.1 Berlin 更新版）





![](img/47bdac4d840fa912ac17517f9e6c54fe_0_0.png)

# 开始

> 献给我的家人，Raffaella、Benedetta 和 Jacopo，充满我所有的爱，并衷心感谢你们为让我的生活超越期望所做的一切

力量与简洁，表达力与可读性，既适合学习也适合专业开发，这些是当今对象 Pascal 的一些特征，这是一门拥有悠久历史、活跃当下和光明未来的语言。

对象 Pascal 是一门多面的语言。它结合了面向对象编程的强大功能、对泛型编程和属性等动态结构的高级支持，但并未移除对更传统过程式编程风格的支持。这是一款全能工具，其编译器和开发工具拥抱移动时代。这是一门面向未来、但根植于过去的语言。

对象 Pascal 语言用于什么？从编写桌面应用到客户端-服务器应用程序，从大型 Web 服务器模块到中间件，从办公自动化到最新手机和平板电脑的应用，从工业自动化系统到互联网虚拟电话网络……这不是该语言可能的用途，而是它当今在现实世界中实际使用的用途。

当今我们使用的对象 Pascal 语言的核心源于其 1995 年的定义，那是编程语言的一个绝佳年份，因为 Java 和 JavaScript 也是在那一年发明的。虽然该语言的根源可以追溯到其 Pascal 祖先，但其演进并未在 1995 年停止，核心改进一直持续至今，包括由 Embarcadero Technologies 构建并在 Delphi 和 RAD Studio 中找到的桌面和移动编译器。

## 关于当今语言的书

鉴于语言角色的变化、多年来的扩展，以及它现在正在吸引新开发者的事实，我认为编写一本全面覆盖当今对象 Pascal 语言的书很重要。目标是为新开发者、来自其他类似语言的开发者，以及希望了解最近语言变化的不同 Pascal 方言的老手提供一本语言手册。

新来者当然需要一些基础知识，但鉴于变化是普遍的，即使是老手也会在初始章节中发现一些新内容。

除了附录中简要介绍对象 Pascal 语言的简短历史外，本书旨在涵盖当今的语言。该语言的大部分核心功能自 Delphi 早期版本（即 1995 年现代对象 Pascal 的首个实现）以来并未发生显著变化。

正如我将在全书中提到的，这门语言在这些年里远非停滞不前，而是以相当快的速度在演进。在我过去编写的其他书中，我遵循更按时间顺序的方法，先介绍经典 Pascal，然后大致按其出现的时间顺序介绍扩展。然而，在这本书中，想法是采用更逻辑化的方法，逐步深入各个主题，介绍语言当前的工作方式以及如何最佳使用它，而不是它随时间如何演变。

例如，追溯到原始 Pascal 语言的本机数据类型最近引入了类似方法的功能（归功于内置类型助手）。因此，在第 2 章中我将介绍如何使用此功能，尽管要等到更后面你才会明白如何制作此类自定义类型扩展。

换句话说，本书涵盖当今的对象 Pascal 语言，从基础开始教授，只有非常有限的历史视角。即使你过去使用过该语言，也可能希望浏览全文寻找更新的功能，而不仅仅关注最后几章。

## 通过实践学习

本书的理念是解释核心概念，并立即展示简短的演示，鼓励读者尝试执行、实验和扩展，以更好地理解和掌握概念。本书不是参考手册，不会理论上解释语言应该做什么并列出所有可能的边界情况。在力求精确的同时，重点更多地放在通过提供实用的逐步指南来教授语言上。示例通常非常简单，因为目标是一次专注于一个功能。

完整的源代码可在 GitHub 上的在线代码仓库中获取。您可以将其作为单个文件下载，克隆仓库，或者仅在线浏览并仅下载特定项目的代码。如果您获取了仓库，在我发布任何更改或额外演示时，您可以轻松更新代码。GitHub 上的位置是：

```
https://github.com/MarcoDelphiBooks/objectPascalHandbook
```

要编译和测试演示代码，您需要一个最近版本的 Delphi。有一个可用的试用版，通常允许您免费使用编译器和 IDE 30 天。

## 配套网站

本书有一个配套网站，提供更多信息、链接、更新等。既有一个静态的传统网站，信息位于：

```
http://www.marcocantu.com/objectpascalhandbook
```

以及 Facebook 上的在线页面，位于：

```
https://www.facebook.com/objectpascalhandbook
```

## 致谢

如同任何书籍一样，本卷受益匪浅，得益于许多人，人数太多无法一一列出。与本书合作最多的人是我的编辑 Peter Wood，他一直忍受我不断变化的日程安排，并且像往常一样显著地润色了我的技术英语，帮助本书（如同我之前的手册一样）成为现在的样子。





鉴于我目前在Embarcadero Technologies担任产品经理，我要感谢所有同事和研发团队成员，因为在公司任职期间，通过无数次交谈、会议和电子邮件往来中获得的见解，我对产品及其技术的理解有了进一步提升。考虑到要确保每个人都被提及有多困难，我不会真的尝试，只挑选三位因其角色对本书有直接贡献的人：开发者关系部的David I，开发工具产品管理负责人John Thomas（JT），以及首席RAD Studio架构师Allen Bauer。

Embarcadero之外的其他人继续是重要联系人，并时不时提供直接意见，从Wintech Italia的当前团队（Paolo和Andrea），到无数客户、Embarcadero销售和技术合作伙伴、Delphi社区成员、MVP，甚至我经常遇到的使用其他语言和工具的开发者。如果在这个群体中，加入Embarcadero之前我花了很多时间与之相处的人，那就是Cary Jensen，我曾与他组织过几轮在欧洲和美国举办的Delphi开发者日活动。

最后，衷心感谢我的家人，感谢他们包容我的出差行程、深夜会议，以及周末额外的书籍撰写。再次感谢Lella、Benedetta和Jacopo。

## 关于我，作者

过去20年里，我大部分时间都在使用Object Pascal语言进行软件开发的编写、教学和咨询工作。我撰写了畅销书系列《Mastering Delphi》，后来又自行出版了几本关于该开发工具的手册（涵盖从Delphi 2007到Delphi XE的不同版本）。

我在大多数大洲的众多编程会议上发表过演讲，并在会议、Delphi开发者活动、公司举办的课程、在线网络研讨会和CodeRage会议上向数百名开发者授课。

作为独立顾问和培训师工作多年后，2013年我的职业生涯发生了突变：我接受了Embarcadero Technologies（这家构建并销售这些优秀开发工具的公司）的Delphi和现今RAD Studio产品经理职位。

为了不再打扰您，我只补充一点：我目前住在意大利，往返加州，有一位可爱的妻子和两个可爱的孩子，并尽可能多地回归编程。

希望您阅读本书能像我撰写它一样享受其中（这是我第19本印刷作品）。如需更多信息，请使用以下任一联系方式：

- http://www.marcocantu.com
- http://blog.marcocantu.com
- http://twitter.com/marcocantu
- https://www.google.com/+MarcoCantu
- http://www.facebook.com/marcocantu


Object Pascal 是一种功能极其强大的语言，其核心基础包括良好的程序结构和可扩展的数据类型。这些基础部分源自传统 Pascal 语言，但即使是核心语言特性，从早期以来也经历了许多扩展。

在本书的第一部分中，你将学习语言语法、编码风格、程序结构、变量和数据类型的使用、基本语言语句（如条件和循环）、过程和函数的使用，以及数组、记录和字符串等核心类型构造函数。

这些是更高级特性（从类到泛型类型）的基础，我们将在本书的第二和第三部分中探讨这些特性。学习一门语言就像盖房子，你需要从坚实的地基和良好的基础开始，否则上面的一切看起来光鲜……但摇摇欲坠。

# 第一部分摘要

- 第 1 章：在 Pascal 中编码
- 第 2 章：变量和数据类型
- 第 3 章：语言语句
- 第 4 章：过程和函数
- 第 5 章：数组和记录
- 第 6 章：关于字符串的全部内容

## 01: 在 Pascal 中编码

本章从 Object Pascal 应用程序的一些构建块入手，涵盖编写代码和相关注释的标准方式，介绍关键字和程序结构。我将开始编写一些简单的应用程序，尝试解释它们的作用，从而介绍其他将在后续章节中详细介绍的关键概念。

### 让我们从代码开始

本章介绍了语言的基础，但我需要几章才能带你了解完整工作应用程序的细节。因此，现在让我们先看看两个初始程序（结构不同），而不深入细节。这里我只想向你展示我将用来构建演示的程序结构，以解释特定的语言结构，然后我将



能够涵盖所有各种元素。鉴于我希望你能尽快将书中的信息付诸实践，从一开始就查看示例会是个好主意。

Object Pascal 的设计初衷是与其集成开发环境紧密协作。正是通过这种强大的组合，Object Pascal 既能媲美程序员友好型语言的开发速度，又能媲美机器友好型语言的运行速度。

IDE 让你设计用户界面、编写代码、运行程序，以及更多更多功能。在本书中，我将在介绍 Object Pascal 的过程中一直使用 IDE。

## 第一个控制台应用程序

作为起点，我将向你展示一个简单的 Hello, World 控制台应用程序的代码，以展示 Object Pascal 程序的一些结构元素。控制台应用程序是一种没有图形用户界面、显示文本并接受键盘输入的程序，通常从操作系统控制台或命令提示符执行。控制台应用在移动平台上通常意义不大，如今在 PC 上也很少使用。

我暂时不会解释下面代码中各个元素的含义，因为这是本书前几章的目的。以下是 HelloConsole 应用程序项目的代码：

```
program HelloConsole;
{$APPTYPE CONSOLE}
var
  strMessage: string;
begin
  strMessage := 'Hello, world';
  writeln (strMessage);
  // wait until the Enter key is pressed
  readln;
end.
```

> **注意** 如前言所述，本书中所有演示的完整源代码可在子版本仓库中获取。有关如何获取这些演示的更多详细信息，请参阅本书前言。在文中，我提到的项目名称（本例中为 HelloConsole）也是包含演示各种文件的文件夹的名称。项目文件夹按章节分组，因此你可以在 01/HelloConsole 下找到这个第一个演示。

你可以在第一行特定声明之后看到程序名称，接着是一个编译器指令（以 $ 符号开头并用花括号括起来）、一个变量声明（一个带有给定名称的字符串），以及主 begin-end 块中的三行代码和一条注释。这三行代码将一个值复制到字符串中，调用一个系统函数将该行文本写入控制台，并调用另一个系统函数读取一行用户输入（或者在此示例中，等待用户按下 Enter 键）。正如我们将看到的，你可以定义自己的函数，但 Object Pascal 自带数百个预定义函数。

同样，我们很快就会学习所有这些元素，因为这一初始部分仅旨在让你了解一个小而完整的 Pascal 程序是什么样子。当然，你可以打开并运行这个应用程序，它将产生如下输出（实际的 Windows 版本显示在图 1.1 中）。

```
Hello, World
```

![](img/47bdac4d840fa912ac17517f9e6c54fe_23_0.png)

## 第一个可视化应用程序

不过，现代应用程序很少像这种老式控制台程序，而是通常由显示在窗口（称为窗体）中的可视元素（称为控件）组成。在本书的大多数情况下，我将使用 FireMonkey 库（也称为 FMX）构建可视化演示（即使在大多数情况下，它们归根结底只是显示简单文本）。

> **注意** 在 Delphi 中，可视化控件有两种形式：VCL（适用于 Windows 的可视组件库）和 FireMonkey（适用于所有受支持平台（桌面和移动端）的多设备库）。无论如何，将演示调整为 Windows 特定的 VCL 库应该都相当简单。

要了解可视化应用程序的确切结构，你需要阅读本书的大部分内容，因为窗体是给定类的对象，具有方法、事件处理程序和属性……所有这些功能都需要一段时间才能讲完。但是，要创建这些应用程序，你不需要成为专家，因为你只需使用菜单命令创建新的桌面或移动应用程序即可。在本书的初始部分，我将基于 FireMonkey 平台构建演示，并简单使用窗体和按钮单击操作的上下文。要开始，你可以创建任何类型的窗体（桌面或移动端，我通常会选择移动“空白”应用程序，因为它也可以在 Windows 上运行），并在其上放置一个按钮控件，随后放置一个多行文本控件（或 Memo）以显示输出。图 1.2 显示了在默认设置下，你的窗体在 IDE 中作为移动应用程序的样子。

要创建类似的应用程序，你需要做的是在空白移动窗体上添加一个按钮。现在，要添加实际代码（这是我们目前唯一感兴趣的内容），双击按钮，你将看到以下代码骨架（或非常相似的内容）：

```
procedure TForm1.Button1Click (Sender: TObject)
begin
end;
```

即使你不知道类的方法是什么（Button1Click 就是一个方法），你也可以在该代码片段中输入一些内容（即在 begin 和 end 关键字之间），当你按下按钮时，该代码将执行。

我们的第一个“可视化”程序的代码与第一个控制台应用程序的代码相匹配，只是在不同的上下文中调用了不同的库函数，即 ShowMessage。这是你可以在 HelloVisual 应用程序项目中找到的代码，你可以相当轻松地从头开始重建它：

```
procedure TForm1.Button1Click (Sender: TObject)
var
  strMessage: string;
begin
  strMessage := 'Hello, World!';
  ShowMessage (strMessage);
end;
```

### 图 1.2：
HelloVisual 演示使用的带有单个按钮的简单移动应用程序

![](img/47bdac4d840fa912ac17517f9e6c54fe_25_0.png)

请注意，你需要将 strMessage 变量的声明放在 begin 语句之前，实际代码放在之后。同样，如果事情不清楚，请不要担心，一切都会适时详细解释。

> **注意**
> 你可以在章节的 01 容器下的文件夹中找到此演示的源代码。但是，在这种情况下，有一个与演示同名的项目文件，还有一个次要单元文件，在项目名称后添加了单词 "Form"。这是我将在本书中遵循的标准。项目结构将在本章末尾介绍。

在图 1.3 中，你可以看到这个简单程序在 Windows 上运行的输出（你也可以在 Android 和 iOS 上运行此演示）。

既然我们有了编写和测试演示程序的方法，那么让我们回到起点，正如我在本章开头所承诺的那样，介绍应用程序最初几个构建块的所有细节。你需要知道的第一件事是如何阅读程序，各种元素是如何编写的，以及我们刚刚构建的应用程序的结构是什么（它既有 PAS 文件也有 DPR 文件）。

### 图 1.3：
HelloVisual 演示使用的带有单个按钮的简单移动应用程序

![](img/47bdac4d840fa912ac17517f9e6c54fe_26_0.png)

## 语法和编码风格

在进入编写实际 Object Pascal 语言语句的话题之前，有必要强调 Object Pascal 编码风格的一些元素。我在这里要解决的问题是：除了语法规则（我们尚未深入探讨）之外，你应该如何编写代码？这个问题没有单一答案，因为个人品味可以决定不同的风格。但是，关于注释、大写、空格以及多年前被称为“美化打印”（对我们人类而言美观，而非计算机）的一些原则，你需要知道，这个术语现在被认为已过时。

一般来说，任何编码风格的目标都是清晰。你所做的风格和格式决定是一种速记，用于指示给定代码片段的目的。清晰的一个基本工具是一致性——无论你选择哪种风格，都要确保在整个项目和跨项目中遵循它。

> **注意** IDE（集成开发环境）支持自动代码格式化（在单元或项目级别）：你可以要求编辑器使用 Ctrl+D 键重新格式化你的代码，遵循一组你可以通过调整约 40 个不同的格式化元素（在 IDE 选项中找到）来更改的规则，甚至可以与团队中的其他开发人员共享这些设置，以使格式化保持一致。

### 注释

虽然代码通常是自解释的，但在程序源代码中添加大量注释是相关的，以便进一步向他人（以及将来很久之后查看代码的你自己）解释代码以某种方式编写的原因以及所做的假设。

在传统的 Wirth Pascal 中，注释用花括号或带星号的括号括起来。该语言的现代版本还接受 C++ 风格的注释，即双斜杠，它一直延伸到行尾，不需要符号来指示注释的结束：

```
{ this is a comment }
(* this is another comment *)
// this is a comment up to the end of the line
```

第一种形式更短，使用更常见。第二种形式在欧洲常被偏好，因为许多欧洲键盘缺少花括号符号。第三种注释形式借鉴自 C/C++，它们也使用 /* comment */ 语法进行多行注释，与 C#、Objective-C、Java 和 JavaScript 一样。

行尾注释对于短注释和注释掉单行代码非常有帮助。它们是 Object Pascal 语言中绝对最常见的注释形式。

> **注意** 在 IDE 编辑器中，你可以使用直接按键注释或取消注释当前行（或一组选定的行）。在美式键盘上这是 Ctrl+/
，在其他键盘上则是不同的组合键（带有物理 / 键）：实际按键在编辑器的弹出菜单中列出。

拥有三种不同的注释形式对于标记嵌套注释可能很有帮助。如果你想注释掉几行源代码以禁用它们，并且


这些行包含一些真实的注释，你不能使用相同的注释标识符：

```
{
code...
{comment, creating problems}
code...
}
```

上面的代码会导致编译器错误，因为第一个右花括号表示整个注释部分的结束。使用第二个注释标识符，你可以编写以下代码，这是正确的：

```
{
code..
// this comment is OK
code...
}
```

另一种方法是像上面解释的那样注释掉一组行，因为这会在被注释的行上添加第二个//注释，你可以通过取消注释同一块来轻松删除（保留原始注释）。

注意 如果左花括号或括号星号后跟美元符号($)，它不再是注释，而是变成编译器指令，就像我们在第一个演示中看到的行 {$APPTYPE CONSOLE } 那样。编译器指令指示编译器做一些特殊的事情，并在本章末尾简要说明。实际上，编译器指令仍然是注释。例如，{$X+ This is a comment} 是合法的。它既是有效的指令也是注释，尽管大多数正常的程序员可能倾向于将指令和注释分开。

## 符号标识符

程序由许多你可以引入的不同符号组成，用于命名各种元素（数据类型、变量、函数、对象、类等等）。虽然你可以使用几乎任何想要的标识符，但必须遵循一些规则：

- 标识符不能包含空格（因为空格会将标识符与其他语言元素分开）
- 标识符可以使用字母和数字，包括整个Unicode字母表中的字母；因此如果你愿意，可以用自己的语言命名符号
- 在传统ASCII符号中，标识符只能使用下划线符号(_)；除字母和数字之外的所有其他ASCII符号都不允许。标识符中的非法符号包括数学符号（+、-、*、/、=）、所有括号和花括号、标点符号、特殊字符（包括@、#、$、%、^、&、|）。不过，你可以使用Unicode符号，例如或∞。
- 标识符必须以字母或下划线开头，不允许以数字开头（换句话说，你可以使用数字，但不能作为第一个符号）。这里提到的数字是指ASCII数字0到9，而其他Unicode数字表示是允许的。

以下是经典标识符的示例，列在IdentifiersTest应用程序中：

```
MyValue
Value1
My_Value
_Value
Value123
_123
```

以下是合法Unicode标识符的示例（最后一个有点极端）：

```
Cantù (Latin accented letter)
结 (Cash Balance in Simplified Chinese)
画像 (picture in Japanese)
ø (Sun Unicode symbol)
```

以下是几个无效标识符的示例：

```
123
1Value
My Value
My-Value
My%Value
```

> 提示 如果你想在运行时检查有效标识符（除非你正在编写帮助其他开发人员的工具，否则很少需要），可以使用运行时库中的一个名为IsValidIdent的函数。

## 大写字母的使用

与许多其他语言不同，包括所有基于C语法的语言（如C++、Java、C#和JavaScript），Object Pascal编译器忽略标识符的大小写或大写形式。因此，标识符MyName、MyName、myname、myName和MYNAME完全相同。在我看来，不区分大小写绝对是一个积极的特性，因为在区分大小写的语言中，不正确的大写形式可能导致语法错误和其他微妙的错误。

但是，如果考虑到你可以为标识符使用Unicode，事情就会变得有点复杂，因为字母的大写形式被视为同一元素，而同一字母的带重音形式被视为单独的符号。换句话说：

```
cantu: Integer;
Cantu: Integer; // error: duplicate identifier
cantu: Integer; // correct: different identifier
```

**注意** 该语言不区分大小写规则只有一个例外：组件包的Register过程必须以大写R开头，因为C++兼容性问题。当然，当你引用其他语言导出的标识符（如本机操作系统函数）时，可能需要使用正确的大写形式。

然而，有几个微妙的缺点。首先，你必须意识到这些标识符确实是相同的，因此必须避免将它们用作不同的元素。其次，你应该尽量在使用大写字母方面保持一致，以提高代码的可读性。

编译器并不强制要求一致的大小写使用，但这是一个值得养成的好习惯。一种常见的方法是只大写每个标识符的首字母。

当标识符由几个连续单词组成时（你不能在标识符中插入空格），每个单词的首字母都应该大写：

```
MyLongIdentifier
MyVeryLongAndAlmostStupidIdentifier
```

这通常被称为“Pascal-casing”，以与Java和其他基于C语法的语言的所谓“Camel-casing”形成对比，后者将内部单词的首字母小写，如下所示

```
myLongIdentifier
```

实际上，在Object Pascal代码中越来越常见的是局部变量使用camel-casing（小写开头），而类元素、参数和其他更全局的元素使用Pascal-casing。无论如何，在本书的源代码片段中，我尽量对所有符号一致地使用Pascal-casing。

## 空白字符

编译器完全忽略的其他元素是你添加到源代码中的空格、换行符和制表符。所有这些元素统称为*空白字符*。空白字符仅用于提高代码可读性；它以任何方式都不影响编译。

与传统BASIC不同，Object Pascal允许你将一条语句写在多行代码上，将长指令拆分为两行或多行。允许语句跨多行的缺点是，你必须记住添加分号来表示语句的结束，或者更准确地说，将一条语句与下一条语句分开。在不同行上拆分编程语句的唯一限制是字符串字面量不能跨多行。

虽然奇怪，但以下代码块都表示同一条语句：

```
a := b + 10;
a :=
  b
  +
  10;
a
:= // this is a mid-statement comment
b + 10;
```

同样，关于空格和多行语句的使用没有固定规则，只是一些经验法则：

- 编辑器有一条垂直线，你可以将其放置在大约80个字符之后。如果你使用这条线并尽量避免超过这个限制，你的源代码看起来会更好，而且在较小屏幕的电脑上阅读时不需要水平滚动。80个字符的最初想法是让代码在打印时看起来更好，这在今天不那么常见了（但仍然有价值）。
- 当函数或过程有几个复杂参数时，通常将参数放在不同行上，这种习惯主要来自C语言。
- 你可以在注释前留出一行完全空白，或者将长代码分成较小的部分。即使是这个简单的想法也可以提高代码的可读性。
- 使用空格分隔函数调用的参数，甚至可以在初始左括号前加一个空格。我也喜欢保持表达式操作符分开，尽管这是个人偏好问题...

## 缩进

关于空格使用的最后一条建议涉及典型的Pascal语言格式化风格，最初称为pretty-printing，但现在通常称为缩进。

这条规则很简单：每次需要编写复合语句时，将其向右缩进两个空格（而不是制表符，就像C程序员通常做的那样），相对于the


当前语句。在另一个复合语句内部的复合语句缩进四个空格，以此类推：

```
if ... then
    statement;
if ... then
begin
    statement1;
    statement2;
end;
if ... then
begin
    if ... then
        statement1;
    statement2;
end;
```

同样，程序员对这条通用规则有不同的理解。有些程序员将 begin 和 end 语句缩进到内部代码的级别，其他程序员则将 begin 放在上一行语句的末尾（类似 C 语言的风格）。这大多是个人喜好的问题。

类似的缩进格式也常用于变量或数据类型列表：

```
type
    Letters = ('A', 'B', 'C');
    AnotherType = ...;
var
    Name: string;
    I: Integer;
```

在过去，声明自定义类型和变量时，使用基于列的分隔符缩进也很常见，但现在这种做法较少见。在这种情况下，上面的代码将如下面不推荐的代码所示：

```
type
    Letters = ('A', 'B', 'C');
    AnotherType = ...;
var
    Name : string;
    I    : Integer;
```

缩进也常用于从上一行延续的语句或函数的参数（如果你不将每个参数放在单独一行上）：

```
MessageDlg('This is a message',
    mtInformation, [mbOk], 0);
```

## 语法高亮

为了更轻松地读写 Object Pascal 代码，IDE 编辑器具有一个称为语法高亮的功能。根据你输入的单词在语言中的含义，它们会以不同的颜色和字体样式显示。默认情况下，关键字为粗体，字符串和注释为彩色（且通常为斜体），以此类推。

保留字、注释和字符串可能是从该功能中受益最大的三个元素。你可以一眼看出拼写错误的关键字、未正确终止的字符串以及多行注释的长度。

你可以使用 IDE 选项对话框中的“编辑器颜色”页面轻松自定义语法高亮设置。如果你是唯一使用计算机查看 Object Pascal 源代码的人，请选择你喜欢的颜色。如果你与其他程序员密切合作，你们都应该同意一个标准配色方案。我经常发现，在使用与我通常使用的不同语法着色的计算机上工作会让人非常困惑。

### 错误洞察和代码洞察

IDE 编辑器有更多功能帮助你编写正确的代码。最明显的是 Error Insight，它会在不理解的源代码元素下方放置红色波浪线，方式与文字处理器标记拼写错误相同。

**注意** 有时你需要先编译一次程序，以避免 Error Insight 对完全合法的代码发出提示。另外，保存窗体等文件可能会强制包含当前组件所需的适当单元，从而解决错误的 Error Insight 提示。

其他功能，如代码补全，通过在你编写的位置提供合法符号列表来帮助你编写代码。当函数或方法有参数时，你在输入时会看到这些参数列出。你还可以将鼠标悬停在符号上以查看其定义。但是，这些是编辑器特定的功能，我不想深入探讨，因为我希望专注于语言，而不详细讨论 IDE 编辑器（尽管它是编写 Object Pascal 代码最常用的工具）。

## 语言关键字

关键字是语言保留的所有标识符。这些是具有预定义含义和角色的符号，你不能在不同的上下文中使用它们。从正式角度看，保留字和指令之间存在区别：保留字不能用作标识符，而指令具有特殊含义，但也可以在不同的上下文中使用（尽管不建议这样做）。在实践中，你不应将任何关键字用作标识符。

如果你编写如下代码（其中 `property` 确实是一个关键字）：

```
var
property: string
```

你会看到类似的错误消息：

```
E2029 Identifier expected but 'PROPERTY' found
```

一般来说，当你滥用关键字时，你会根据情况收到不同的错误消息，因为编译器识别了关键字，但被其在代码中的位置或后续元素搞混了。

在这里我不想展示关键字的完整列表，因为其中一些相当晦涩且很少使用，而只是列出几个，按其角色分组。探索所有这些关键字以及我在此列表中跳过的其他关键字，需要我花费几个章节。

> 请注意，某些关键字可以在不同的上下文中使用，这里我通常仅指最常见的上下文（尽管有几个关键字被列出了两次）。原因之一是，多年来编译器团队希望避免引入新关键字，因为这可能会破坏现有应用程序，因此他们回收了一些现有的关键字。

那么，让我们从你在初始演示源代码中已经见过的一些关键字开始探索，这些关键字用于定义 **应用程序项目的结构**：

| program | 表示应用程序项目的名称 |
| library | 表示库项目的名称 |
| package | 表示包库项目的名称 |
| unit | 表示单元（源代码文件）的名称 |
| uses | 引用代码依赖的其他单元 |
| interface | 单元中包含声明的部分 |
| implementation | 单元中包含实际代码的部分 |
| initialization | 程序启动时执行的代码 |
| finalization | 程序终止时执行的代码 |
| begin | 代码块的开始 |
| end | 代码块的结束 |

另一组关键字与不同基本 **数据类型** 及此类数据类型的变量声明有关：

| type | 引入类型声明块 |
| var | 引入变量声明块 |
| const | 引入常量声明块 |
| set | 定义幂集类型 |
| string | 定义字符串变量或自定义字符串类型 |
| array | 定义数组类型 |
| record | 定义记录类型 |
| integer | 定义整数变量 |
| real, single, double | 定义浮点变量 |
| file | 定义文件 |

> **注意** Object Pascal 中定义了许多其他数据类型，我将在后面介绍。

第三组包括用于 **基本语言语句** 的关键字，例如条件和循环，还包括函数和过程：

| if | 引入条件语句 |
| then | 将条件与要执行的代码分开 |
| else | 指示可能的替代代码 |
| case | 引入带有多个选项的条件语句 |
| of | 将条件与选项分开 |
| for | 引入固定重复循环 |
| to | 指示 for 循环的最终上限值 |
| downto | 指示 for 循环的最终下限值 |
| in | 指示循环中要迭代的集合 |
| while | 引入条件重复循环 |
| do | 将循环条件与代码分开 |
| repeat | 引入带有最终条件的重复循环 |
| until | 指示循环的最终条件 |
| with | 指示要使用的数据结构 |
| function | 返回结果的子例程或语句组 |
| procedure | 不返回结果的子例程或语句组 |
| inline | 请求编译器优化函数或过程 |
| overload | 允许重用函数或过程的名称 |

### 许多其他关键字与类和对象相关：

| class | 表示类类型 |
| object | 用于表示旧类类型（现已弃用） |
| abstract | 未完全定义的类 |
| sealed | 其他类无法继承的类 |
| interface | 表示接口类型（也列在第一组中） |
| constructor | 对象或类的初始化方法 |
| destructor | 对象或类的清理方法 |
| virtual | 虚方法 |
| override | 虚方法的修改版本 |
| inherited | 引用基类的方法 |
| private | 类中外部不可访问的部分 |





| 关键字 | 描述 |
| --- | --- |
| protected | 类中外部访问受限的部分 |
| public | 类中外部完全可访问的部分 |
| published | 专门提供给用户的类部分 |
| strict | 对 private 和 protected 部分的更强限制 |
| property | 映射到值或方法的符号 |
| read | 用于获取属性值的映射器 |
| write | 用于设置属性值的映射器 |
| nil | 零对象的值（也用于其他实体） |

一组较小的关键字用于**异常处理**（参见第 11 章）：

| 关键字 | 描述 |
| --- | --- |
| try | 异常处理块的开始 |
| finally | 引入无论是否发生异常都会执行的代码 |
| except | 引入在发生异常时执行的代码 |
| raise | 用于触发异常 |

另一组关键字用于**运算符**，将在本章后面的“表达式和运算符”部分介绍（除了一些仅在后面章节中介绍的高级运算符）：

- as
- is
- not
- shr
- and
- in
- or
- xor
- div
- mod
- shl

最后，以下是其他**很少使用的关键字**的部分列表，包括一些你真的应该避免使用的旧关键字。如果你想了解这些关键字的更多信息，请查阅帮助或本书的索引：

- default
- exports
- forward
- label
- nodefault
- dynamic
- external
- goto
- message
- on
- export
- file
- index
- name
- out

请注意，Object Pascal 语言关键字列表近年来很少有新增，因为任何新增关键字都可能导致那些恰好将新关键字用作符号的现有程序出现编译错误。语言最近的大多数新增功能都不需要新关键字，例如泛型和匿名方法。

## 程序的结构

你几乎永远不会把所有代码都写在一个文件中，尽管我在本章前面展示的第一个简单控制台应用程序就是这种情况。一旦你创建可视化应用程序，除了项目文件外，你至少会得到一个次要源代码文件。这个次要文件称为*单元*，其扩展名为 PAS（表示 Pascal 源单元），而主项目文件使用 DPR 扩展名（表示 Delphi 项目文件）。这两个文件都包含 Object Pascal 源代码。

Object Pascal 大量使用单元（或称程序模块）。事实上，即使不使用对象，单元也可以用于提供模块化和封装。Object Pascal 应用程序通常由多个单元组成，包括承载窗体和数据模块的单元。事实上，当你向项目添加新窗体时，IDE 实际上会添加一个新单元，用于定义新窗体的代码。

单元不需要定义窗体；它们可以简单地定义并提供一组例程，或一个或多个数据类型（包括类）。如果你向项目添加一个新的空白单元，它将只包含用于划分单元各个部分的关键字：

```
unit Unit1;
interface
implementation
end.
```

单元的结构相当简单，如上所示：

- 首先，单元有一个与其文件名对应的唯一名称（即，上面的示例单元必须存储在文件 *Unit1.pas* 中）。
- 其次，单元有一个*接口*部分，用于声明对其他单元可见的内容。
- 第三，单元有一个*实现*部分，包含实现细节、实际代码以及可能的其他局部声明，这些内容对单元外部不可见。

## 单元和程序名称

正如我提到的，单元名称必须与该单元的文件名对应。程序也是如此。要重命名单元，请在 IDE 中执行“另存为”操作，两者将保持同步。当然，你也可以在文件系统级别更改文件名，但如果你不同时更改单元开头的声明，在编译单元时（甚至在 IDE 中加载它时）会看到错误。如果你更改了单元的声明而没有同时更新文件名，将会收到如下示例错误消息：

```
[DCC Error] e1038 unit identifier 'Unit3' does not match file name
```

这条规则的含义是，单元或程序名称必须是有效的 Pascal 标识符，同时也是文件系统中的有效文件名。例如，它不能包含空格，也不能包含下划线（_）以外的特殊字符，如前面本章关于标识符的部分所述。由于单元和程序必须使用 Object Pascal 标识符命名，它们自动生成有效的文件名，因此你不必担心这一点。当然，例外情况是使用文件系统级别无效的文件名的 Unicode 符号。

## 带点的单元名称

单元标识符的基本规则有一个扩展：单元名称可以使用点号表示法。因此，以下所有都是有效的单元名称：

```
unit1
myproject.unit1
mycompany.myproject.unit1
```

此扩展的原因是单元名称必须唯一，随着 Embarcadero 和第三方供应商提供的单元越来越多，这变得越来越复杂。所有 RTL 单元以及作为产品库一部分提供的各种其他单元现在都遵循带点的单元名称规则，使用特定前缀表示区域，例如：

- System 用于核心 RTL
- Data 用于数据库访问等
- FMX 用于 FireMonkey 平台，即面向桌面和移动设备的单源代码多设备架构
- VCL 用于 Windows 的可视化组件库

**注意** 通常你会使用完整名称来引用带点的单元名称，包括库单元。
也可以在引用中仅使用名称的最后一部分（以便与旧代码保持向后兼容），方法是在项目选项中设置相应的规则。此设置称为“单元作用域名称”（"Unit scope names"），它是一个分号分隔的列表。但是请注意，使用此功能相比使用完全限定的单元名称往往会减慢编译速度。

## 关于单元结构的更多内容

除了接口和实现部分外，单元还可以有一个可选的初始化部分，包含在程序首次加载到内存时执行的启动代码。如果有初始化部分，你还可以有一个终止部分，在程序结束时执行。

**注意** 你还可以在类构造函数中添加初始化代码，这是第 12 章介绍的最近语言特性。使用类构造函数有助于链接器删除不需要的代码，因此建议使用类构造函数和析构函数，而不是旧的初始化和终止部分。作为历史说明，编译器仍然支持使用 begin 关键字代替 initialization 关键字。在项目源代码中，begin 的类似用法仍然是标准做法。

换句话说，带有所有可能部分和一些示例元素的单元的一般结构如下：

```
unit unitName;

interface
// other units we refer to in the interface section
uses
  unitA, unitB, unitC;

// exported type definitions
type
  newType = TypeDefinition;

// exported constants
const
  Zero = 0;

// global variables
var
  Total: Integer;

// list of exported functions and procedures
procedure MyProc;

implementation
// other units we refer to in the implementation
uses
unit1, unit2;
// hidden global variable
var
PartialTotal: Integer;
// all the exported functions must be coded
procedure MyProc;
begin
// ... code of procedure MyProc
end;
initialization
// optional initialization code
finalization
// optional clean-up code
end.
```

单元接口部分的目的是向将使用该单元的程序和其他单元公开该单元包含的内容及其功能的详细信息。而实现部分包含单元的核心细节，这些细节对外部查看者隐藏。Object Pascal 正是通过这种方式提供所谓的封装，即使不使用类和对象。

如你所见，单元的接口可以声明多种不同的元素，包括过程、函数、全局变量和数据类型。数据类型通常使用最多。每次你创建可视窗体时，IDE 都会自动在单元中放置一个新的类数据类型。但是，包含窗体定义当然不是 Object Pascal 中单元的唯一用途。你可以拥有仅包含代码的单元，其中包含函数和过程（以传统方式）以及不引用窗体或其他可视元素的类。

在接口或实现部分中，类型、变量、常量等的声明可以按任何顺序编写，并可以重复多次。你可以有几个常量、一些类型、然后更多常量、其他变量和另一个类型部分。唯一的规则是，引用符号时需要先声明它，这就是为什么你通常需要多个部分的原因。

## uses 子句

接口部分开头的 uses 子句指示我们需要在单元的接口部分访问哪些其他单元。这包括



define the data types we refer to in the definition of data types of this unit, such as the components used within a form we are defining.

The second uses clause, at the beginning of the implementation section, indicates additional units we need to access only in the implementation code. When you need to refer to other units from the code of the routines and methods, you should add elements in this second uses clause instead of the first one. All the units you refer to must be present in the project directory or in a directory of the search path.

**tip** You can set the Search Path for a project in the Project Options. The system also considers units in the Library path, which is a global setting of the IDE.

C++ programmers should be aware that the uses statement does not correspond to an include directive. The effect of a uses statement is to import just the pre-compiled interface portion of the units listed. The implementation portion of the unit is considered only when that unit is compiled. The units you refer to can be both in source code form (PAS) or compiled form (DCU).

Although seldom used, Object Pascal had also an $INCLUDE compiler directive that works similarly to C/C++ includes. These special include files are used by some libraries for sharing compiler directives or other settings among multiple units, and generally have the INC file extension. This directive is covered shortly at the end of this chapter.

**note** Notice that compiled units in Object Pascal are compatible only if they are built with the same version of the compiler and system libraries. A unit compiled in an older version of the product is generally not compatible with a later version of the compiler.

## Units and Scope

In Object Pascal units are the key to encapsulation and visibility and, in that sense, they are probably even more important than the private and public keywords of a class. The scope of an identifier (such as a variable, procedure, function, or a data type) is the portion of the code in which the identifier is accessible or visible. The basic rule is that an identifier is meaningful only within its scope—that is, only within the unit, function, or procedure in which it is declared. You cannot use an identifier outside its scope.

**note** Unlike C or C++, Object Pascal doesn't have the concept of a generic code block that can include a declaration. While you can use begin and end to create a compound statement, this isn't like a C or C++ block with curly braces that has its own scope for internally declared variables.

In general, an identifier is visible only after it is defined. There are techniques in the language that allow declaring an identifier before its complete definition, but the general rule still applies if we consider both definitions and declarations.

Given that it makes little sense to write an entire program in a single file, though, how does the rule above change when you use multiple units? In short, by referring to another unit with a uses statement, the identifiers in the interface section of that unit become visible to the new unit.

Reversing the perspective, if you declare an identifier (type, function, class, variable, and so on) in the interface portion of a unit, it becomes visible to any other module referring to that unit. If you declare an identifier in the implementation portion of a unit, instead, it can only be used in that unit (and it is generally referred to as a *local identifier*).

### Using Units Like Namespaces

We have seen that the uses statement is the standard technique to access identifiers declared in the scope of another unit. At that point you can access the definitions of the unit. But it might happen that two units you refer to declare the same identifier; that is, you might have two classes or two routines with the same name.

In this case you can simply use the unit name to prefix the name of the type or routine defined in the unit. For example, you can refer to the `computeTotal` procedure defined in the given `calc` unit as `Calc.ComputeTotal`. This isn't required often, as you are strongly advised against using the same identifier for two different elements of the same program, if you can avoid it.

However, if you look into the system or third party libraries, you'll find functions and classes that have the same name. A good example are the visual controls of different user interface frameworks. When you see a reference to `TForm` or `TControl`, it could mean different classes depending on the actual units you refer to.

If the same identifier is exposed by two units in your uses statement, the one in the last unit being used overrides the symbol, and will be the one that the compiler uses. In other words, the symbols defined in the last unit in the list win. If you simply cannot avoid such a scenario, it is recommended to prefix the symbol with the unit name, to avoid having your code depend on the order in which the units are listed.

## The Program File

As we have seen, a Delphi application consists of two kinds of source code files: one or more units and one, and only one, program file (saved in a DPR file). The units can be considered secondary files, which are referenced by the main part of the application, the program file. In theory, this is true. In practice, the program file is usually an automatically generated file with a limited role. It simply needs to start up the program, generally creating and running the main form, in case of a visual application. The code of the program file can be edited manually, but it is also modified automatically by using some of the Project Options of the IDE (like those related to the application object and the forms).

The structure of the program file is usually much simpler than the structure of the units. Here is the source code of a sample program file (with some optional standard units omitted) that is automatically created by the IDE for you:

```
program Project1;
uses
  FMX.Forms,
  Unit1 in 'Unit1.PAS' {Form1};
begin
  Application.Initialize;
  Application.CreateForm (TForm1, Form1);
  Application.Run;
end.
```

As you can see, there is simply a uses section and the main code of the application, enclosed by the begin and end keywords. The program’s uses statement is particularly important, because it is used to manage the compilation and linking of the application.

**note** The list of units in the program file corresponds to the list of the units that are part of the project in the IDE Project Manager. When you add a unit to a project in the IDE, the unit is automatically added to the list in the program file source. The opposite happens if you remove it from the project. In any case, if you edit the source code of the program file, the list of units in the Project Manager is updated accordingly.

## Compiler Directives

Another special element of the program structure (other than its actual code) are compiler directives, as mentioned earlier. These are special instructions for the compiler, written with the format:

```
{$x+}
```

Some compiler directives have a single character, as above, with a plus or minus symbol indicating if the directive is activated or unactivated. Most of the directives also have a longer and readable version, and use ON and OFF to mark if they are active. Some directives have only the longer, descriptive format.

Compiler directives don't generate compiled code directly, but affect how the compiler generates code after the directive is encountered. In many cases, using a compiler directive is an alternative to changing one of the compiler settings in the IDE Project Options, although there are scenarios in which you want to apply a specific compiler setting only to a unit or to a fragment of code.

I'll cover specific compiler directives when relevant in the discussion of a language feature they can affect. In this section I only want to mention a couple of directives that relate to the program code flow: conditional defines and includes.

### Conditional Defines

Conditional defines like $IFDEF let you indicate to the compiler to include a portion of source code or ignore it. They can be based on defined symbols or on constant values. The defined symbols can be predefined by the system (like the platform symbols), can be defined in a specific project option, or can be introduced with another compiler directive, $DEFINE:

```
{$DEFINE TEST}
{$IFDEF TEST}
// this is going to be compiled
{$ENDIF}
{$IFNDEF TEST}
// this is not going to be compiled
{$ENDIF}
```

You can also have two alternatives, using an $ELSE directive to separate them. A more flexible alternative is the use of the $IF directive, closed by the $IFEND directive and based on expressions like comparison functions (which can refer to any


代码中的常量值）。因此，你可以只需定义一个常量，然后针对它使用表达式。下面给出了与编译器版本相关的示例，这是系统定义的常见用途之一。

## 编译器版本

Delphi 编译器的每个版本都有一个特定的定义，你可以使用它来检查是否正在针对产品的特定版本进行编译。如果你使用了较新版本中引入的功能，但希望确保代码仍能针对旧版本编译，则可能需要这样做。

如果你需要针对 Delphi 某些较新版本编写特定代码，可以基于以下定义来编写 $IFDEF 语句：

| Delphi 版本 | Define |
|---|---|
| Delphi 2007 | VER180 |
| Delphi XE | VER220 |
| Delphi XE2 | VER230 |
| Delphi XE4 | VER250 |
| Delphi XE5 | VER260 |
| Appmethod Spring 2014 | VER260 |
| Delphi XE6 | VER270 |
| Appmethod June 2014 | VER270 |
| Delphi XE7 | VER280 |
| Appmethod September 2014 | VER280 |
| Delphi XE8 | VER290 |
| Appmethod Spring 2015 | VER290 |
| Delphi 2007 | VER180 |
| Delphi XE | VER220 |
| Delphi XE2 | VER230 |

| 版本 | 常量 |
|---|---|
| Delphi XE4 | VER250 |
| Delphi XE5 | VER260 |
| Appmethod Spring 2014 | VER260 |
| Delphi XE6 | VER270 |
| Appmethod June 2014 | VER270 |
| Delphi XE7 | VER280 |
| Appmethod September 2014 | VER280 |
| Delphi XE8 | VER290 |
| Appmethod Spring 2015 | VER290 |
| Delphi 10 Seattle | VER300 |
| Delphi 10.1 Berlin | VER310 |

这些版本号的小数位数指示实际编译器版本（例如 Delphi XE5 中的 26）。该数字序列并非 Delphi 特有，而是可以追溯到 Borland 发布的第一个 Turbo Pascal 编译器。

你还可以在 $IF 语句中使用内部版本常量，其优势在于可以使用比较运算符（>=），而不仅仅是匹配特定版本。该版本常量名为 CompilerVersion，在 Delphi XE5 中被赋值为浮点数 26.0。

例如：

```
{$IF CompilerVersion >= 26}
// code to compile in Delphi XE5 or later
{$IFEND}
```

同样，你可以使用针对不同可编译平台的系统定义，以防需要一些平台特定的代码（这在 Object Pascal 中通常是例外，并非常见做法）：

| 平台 | 定义 |
|---|---|
| Windows (both 32 and 64 bit) | MSWINDOWS |
| Mac OS X | MACOS |

以下是基于上述平台定义的测试代码片段，属于 HelloPlatform 项目的一部分：

```
{$IFDEF iOS}
ShowMessage ('Running on iOS');
{$ENDIF}
{$IFDEF ANDROID}
ShowMessage ('Running on Android');
{$ENDIF}
```

## 包含文件

我在此处要介绍的另一个指令是 $INCLUDE 指令，在讨论 uses 语句时已提及。该指令允许你在源代码文件的给定位置引用并包含一段源代码片段。有时会使用它来在不同单元中包含相同的片段，特别是当该代码片段定义了编译器直接使用的编译器指令和其他元素时。使用单元时，它只会被编译一次。而包含文件时，该代码会在添加到的每个单元中编译（这就是为什么你通常应避免在包含文件中声明任何新标识符的原因）。

换句话说，你通常不应该在包含文件中添加任何语言元素和定义（与 C 语言不同），因为这是单元的用途。那么如何使用包含文件呢？一个很好的示例是你希望在大多数单元中启用的一组编译器指令，或者一些额外的特殊定义。

大型库通常会为此使用包含文件，例如 FireDAC 库（一个现已成为系统库一部分的数据库库）。另一个示例由系统 RTL 单元展示，即为每个平台使用单独的包含文件，并使用 $IFDEF 有条件地仅包含其中一个。

## 02：变量和数据类型

Object Pascal 是一种被称为*强类型*的语言。Object Pascal 中的变量被声明为*数据类型（或用户定义的数据类型）*。变量的类型决定了变量可以持有的值以及可以对其执行的操作。这使得编译器既能识别代码中的错误，又能为你生成更快速的程序。

这就是为什么 Pascal 中的类型概念比 C 或 C++ 等语言更强。后来基于相同语法但与 C 不兼容的语言（如 C# 和 Java）偏离了 C 并接受了 Pascal 强数据类型的概念。例如，在 C 中，算术数据类型几乎可以互换。相比之下，最初的 BASIC 版本没有类似概念，而在当今的许多脚本语言（JavaScript 是一个明显的示例）中，数据类型的概念非常不同。

**注意** 事实上，有一些绕过类型安全的技巧，例如使用变体记录类型。强烈不鼓励使用这些技巧，而且今天很少使用。

正如我所提到的，从 JavaScript 开始的所有动态语言都没有相同的数据类型概念，或者（至少）对类型的概念非常松散。在这些语言中的一些中，类型是由你赋给变量的值推断的，并且变量类型会随时间而改变。重要的是要指出，数据类型是在编译时强制执行大型应用程序正确性的关键要素，而不是依赖运行时检查。数据类型需要更多的秩序和结构，以及对你将要编写的代码进行一些规划……这显然有利有弊。

> **注意** 毫无疑问，我更偏爱强类型语言，但无论如何，我写这本书的目标是解释语言的工作原理，而非倡导我认为它是一种伟大的编程语言。不过，我相信你在阅读文本时会得到这种印象。

## 变量和赋值

与其他强类型语言一样，Object Pascal 要求所有变量在使用前必须声明。每次声明变量时，都必须指定数据类型。以下是一些变量声明示例：

```
var
  Value: Integer;
  IsCorrect: Boolean;
  A, B: Char;
```

var 关键字可以在程序的多个位置使用，例如在函数或过程的开头，用于声明该部分代码的局部变量，或者在单元内部用于声明全局变量。

> **注意** 与 C 及其他花括号语言不同，在 Object Pascal 中，你不能将变量声明与编程语句混合，而需要将它们分组在特定部分（例如方法的开头）。由于这并不总是方便，IDE 代码编辑器允许你在方法或函数代码中实际键入 var 关键字及其后的实际声明，但它会立即将其移动到正确的位置。这是预定义的 Live Templates 之一，是 IDE 中一个非常不错的编码助手，你可以对其进行自定义和扩展。

var 关键字后面跟着变量名列表，然后是冒号和数据类型名称。你可以在同一行上写多个变量名，就像前面代码片段最后一条语句中的 A 和 B（与将声明拆分为两行相比，这种编码风格今天较少见）。

一旦定义了给定类型的变量，你就只能对其执行其数据类型支持的操作。例如，你可以在测试中使用布尔值，在数值表达式中使用整数值。例如，你不能混合布尔值和整数，或者任何不兼容的数据类型（即使内部表示可能在物理上兼容，就像布尔值和整数的情况一样）。

最简单的赋值是实际值，假设你希望 value 变量保存值 10。但是如何表达字面值呢？虽然这个概念可能很明显，但值得详细了解一下。

### 字面值

字面值是你直接在程序源代码中键入的值。如果你需要一个值为二十的数字，可以简单地写：

```
20
```

同一数值还有基于十六进制值的替代表示形式，例如：

```
$14
```

这些将是整数（或各种可用整数类型之一）的字面值。如果你想要相同的数值，但作为浮点数字面值，通常在其后添加一个空小数：

```
2.0
```

字面值不仅限于数字。你也可以有字符和字符串。两者都使用单引号（而许多其他编程语言会对两者都使用双引号，或者对字符使用单引号、对字符串使用双引号）：

```
// literal characters
'k'
#55
// literal string
'Marco'
```

如上所示，你还可以通过其对应的数值来指示字符（最初是 ASCII 编号，现在是 Unicode 代码点值），在数字前加上 # 符号，例如 #32（表示空格）。这主要用于源代码中没有文本表示的控制字符，例如退格或制表符。

如果你需要在字符串中包含引号，则需要将其加倍。因此，如果我想写我的名和姓（以结尾引号而非重音符号拼写），可以写：



```
'Marco Cantù'''
```

这两个引号代表字符串内的一个引号，而第三个连续引号则标记字符串的结束。另请注意，字符串字面量必须写在单行上，但你可以使用 + 号连接多个字符串字面量。如果你希望在字符串中包含换行或行断，请不要将其写成两行，而是使用 sLineBreak 系统常量（特定于平台）来连接两个元素，如下所示：

```
'Marco' + sLineBreak + 'Cantù'''
```

## 赋值语句

在 Object Pascal 中，赋值使用冒号等号运算符（:=），这种记法对于习惯其他语言的程序员来说有些奇怪。在许多其他语言中用于赋值的 = 运算符，在 Object Pascal 中用于测试相等性。

> 注意 := 运算源自 Pascal 的前身语言 Algol，这是当今极少数开发者听说过（更不用说使用过）的语言。当今的大多数语言都避免使用 := 记法，而偏爱 = 赋值记法。

通过为赋值和相等性测试使用不同的符号，Pascal 编译器（如同 C 编译器一样）可以更快地翻译源代码，因为它不需要检查运算符使用的上下文来确定其含义。使用不同的运算符也使代码更易于人们阅读。确实，Pascal 选择了与 C（以及 Java、C#、JavaScript 等语法派生语言）不同的两个运算符，后者使用 = 进行赋值，使用 == 进行相等性测试。

> 注意 为了完整性，我应该提到 JavaScript 也有一个 == 运算符，但这甚至会让大多数 JavaScript 程序员感到困惑。

赋值的两个元素通常称为 lvalue 和 rvalue，分别代表左值（你要赋值的变量或内存位置）和右值，即被赋值的表达式的值。虽然 rvalue 可以是一个表达式，但 lvalue 必须（直接或间接）引用你可以修改的内存位置。某些数据类型具有特定的赋值行为，我将在适当的时候介绍。

另一条规则是，lvalue 和 rvalue 的类型必须匹配，或者两者之间必须存在自动转换，如下一节所述。

### 赋值与转换

使用简单的赋值，我们可以编写以下代码（你可以在本节的 VariablesTest 项目中找到许多其他代码片段）：

```
Value := 10;
Value := Value + 10;
IsCorrect := True;
```

鉴于前面的变量声明，这三个赋值都是正确的。相反，给定的语句是不正确的，因为这两个变量具有不同的数据类型：

```
Value := IsCorrect; // error
```

如果你尝试编译此代码，编译器会发出类似这样的错误：

```
[dcc32 Error]: E2010 Incompatible types: 'Integer' and 'Boolean'
```

编译器会告知你代码中存在问题，即两个不兼容的数据类型。当然，通常可以将变量的值从一种类型转换为另一种类型。在某些情况下，转换是自动的，例如当你将整数值赋给浮点变量时（当然，反之则不行）。通常你需要调用一个特定的系统函数来更改数据的内部表示。

### 初始化全局变量

对于全局变量，你可以在声明变量时赋予初始值，使用下面介绍的常量赋值记法（=）而不是赋值运算符（:=）。例如，你可以写：

```
var
  Value: Integer = 10;
  Correct: Boolean = True;
```

此初始化技术仅适用于全局变量，这些变量无论如何都会被初始化为默认值（例如数字的 0）。

相反，在过程或函数开头声明的变量不会被初始化为默认值，也没有赋值语法。对于这些变量，在代码开头添加显式初始化代码通常是值得的：

```
var
  Value: Integer;
begin
  Value := 0; // initialize
```

同样，如果你不初始化局部变量却直接使用它，该变量将具有完全随机的值（取决于该内存位置中存在的字节）。在多种场景下，编译器会警告你潜在的错误，但并非总是如此。

换句话说，如果你写：

```
var
  Value: Integer;
begin
  ShowMessage (Value.ToString); // x is undefined
```

输出将是一个完全随机的值，无论 value 变量的内存位置中恰好有什么字节，这些字节被视为 Integer 时都会产生随机结果。

## 常量

Object Pascal 还允许声明常量。这样你可以为程序执行期间不变的值赋予有意义的名称（并可能通过不在编译代码中重复常量值来减小体积）。

声明常量时，你不需要指定数据类型，只需赋予一个初始值。编译器会查看该值并自动推断出合适的数据类型。以下是一些示例声明（同样来自 variablesTest 应用程序项目）：

```
const
  Thousand = 1000;
  Pi = 3.14;
  AuthorName = 'Marco Cantù';
```

编译器根据其值确定常量的数据类型。在上面的示例中，Thousand 常量被假定为 SmallInt 类型，即能容纳该值的最小整数类型。如果你想告诉编译器使用特定类型，可以在声明中简单地添加类型名，如下所示：

```
const
  Thousand: Integer = 1000;
```

当你声明一个常量时，编译器可以选择为常量分配一个内存位置并将其值保存在那里，或者在每次使用常量时复制实际值。这种第二种方法对于简单常量尤其有意义。

一旦你声明了一个常量，你几乎可以像使用任何其他变量一样使用它，但不能为其赋予新值。如果你尝试，将会得到一个编译器错误。

> 注意 奇怪的是，Object Pascal 确实允许你在运行时更改类型常量的值，就像它是一个变量一样，但前提是你启用了 {$J} 编译器指令，或使用相应的可赋值类型常量编译器选项。这种可选行为是为了与使用旧编译器编写的代码保持向后兼容而包含的。这显然不是一种推荐的编码风格，我在本注释中提及它，主要是作为关于此类编程技术的历史轶事。

### 资源字符串常量

虽然这是一个稍微高级的话题，但当你定义字符串常量时，你可以不编写标准常量声明，而是使用一个特定的指令 resourcestring，它指示编译器和链接器将字符串视为 Windows 资源（或 Object Pascal 支持的非 Windows 平台上的等效数据结构）：

```
const
  sAuthorName = 'Marco';
resourcestring
  strAuthorName = 'Marco';
begin
  ShowMessage (strAuthorName);
```

在这两种情况下，你都在定义一个常量；也就是说，一个在程序执行期间不更改的值。区别仅在于内部实现。使用 resourcestring 指令定义的字符串常量存储在程序的资源中，即字符串表中。

简而言之，使用资源的优势在于 Windows 执行更高效的内存处理、其他平台的相应实现，以及一种更好的程序本地化方式（将字符串翻译成不同语言）而无需修改其源代码。经验法则是，你应该为任何显示给用户且可能需要翻译的文本使用 resourcestring，而为其他每个内部程序字符串（如固定的配置文件名）使用内部常量。

> 提示 IDE 编辑器具有一个自动重构功能，你可以使用它将代码中的字符串常量替换为相应的 resourcestring 声明。将编辑光标放在字符串字面量内，然后按 Ctrl+Shift+L 以激活此重构。




## 变量的生存期与可见性

根据你定义变量的方式，它将使用不同的内存位置，并在不同的时间段内保持可用（通常称为变量的 *生存期*），并且在代码的不同部分中可用（这一特性由 *可见性* 这一术语所指代）。

现在，在书的这么早期，我们无法对所有选项进行完整描述，但我们当然可以考虑最相关的情况：

- **全局变量：** 如果你在单元的接口部分声明一个变量（或任何其他标识符），其作用域将扩展到任何使用该声明单元的其他单元。该变量的内存会在程序启动时分配，并一直存在直到程序终止。你可以为其分配默认值，或者在初始值以更复杂方式计算时使用单元的初始化部分。

- **全局隐藏变量：** 如果你在单元的实现部分声明一个变量，则不能在该单元外部使用它，但可以在单元内定义的任何代码块和过程中的声明位置之后使用它。此类变量使用全局内存，其生存期与第一组相同；唯一的区别在于其可见性。初始化与全局变量相同。

- **局部变量：** 如果你在定义函数、过程或方法的代码块内声明一个变量，则不能在该代码块外部使用该变量。标识符的作用域涵盖整个函数或方法，包括嵌套例程（除非嵌套例程中同名标识符隐藏了外部定义）。该变量的内存会在程序执行定义它的例程时在栈上分配。一旦例程终止，栈上的内存会自动释放。

单元接口部分中的任何声明都可以从程序中在 uses 子句中包含该单元的任何部分访问。窗体类的变量以相同方式声明，因此你可以从任何其他窗体的代码中引用一个窗体（及其公共字段、方法、属性和组件）。当然，将所有内容都声明为全局是不良的编程习惯。除了明显的内存消耗问题外，使用全局变量会使程序更难维护和更新。简而言之，你应该尽可能少地使用全局变量。

## 数据类型

在 Pascal 中有几种预定义的数据类型，可分为三组：枚举类型、实数类型和字符串。我们将在后续章节讨论枚举类型和实数类型，而字符串将在第 6 章中专门介绍。

Delphi 还包含一种名为 variant 的非类型化数据类型，以及其他“灵活”类型，例如 TValue（增强 RTTI 支持的一部分）。其中一些更高级的数据类型将在第 5 章中稍后讨论。

### 枚举类型和数值类型

枚举类型基于顺序或序列的概念。你不仅可以比较两个值以查看哪个更高，还可以请求任何值的下一个或前一个值，并计算数据类型可以表示的最低和最高可能值。

最重要的三个预定义枚举类型是 Integer、Boolean 和 Char（字符）。然而，还有其他相关类型，它们具有相同的含义，但内部表示不同，并支持不同的值范围。下表列出了用于表示数字的枚举数据类型：

| 大小 | 有符号 | 无符号 |
| :--- | :--- | :--- |
| 8 位 | ShortInt: -128 到 127 | Byte: 0 到 255 |
| 16 位 | SmallInt: -32768 到 32767（-32K 到 32K） | Word: 0 到 65,535（0 到 64K） |
| 32 位 | Integer: -2,147,483,648 到 2,147,483,647（~2GB 到 +2GB） | Cardinal: 0 到 4,294,967,295（0 到 4 GB） |
| 64 位 | Int64: -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 | UInt64: 0 到 18,446,744,073,709,551,615（如果你能读出来！） |

如你所见，这些类型对应于数字的不同表示，具体取决于用于表示值的位数，以及是否存在符号位。有符号值可以是正数或负数，但其值范围较小（为相应无符号值的一半），因为可用于存储值本身的位少了一位。

Int64 类型表示最多 18 位的整数。该类型完全得到运行时库中一些枚举类型例程（如 High 和 Low）、数值例程（如 Inc 和 Dec）以及字符串转换例程（如 IntToStr）的支持。

## 别名整数类型

如果你难以记住 ShortInt 和 SmallInt 之间的区别（包括哪个实际上更小），则可以使用 System 单元中声明的预定义别名之一，而不是实际类型：

```
type
Int8 = ShortInt;
Int16 = SmallInt;
Int32 = Integer;
UInt8 = Byte;
UInt16 = Word;
UInt32 = Cardinal;
```

同样，这些类型并没有增加任何新内容，但可能更易于使用，因为记住 Int16 的实际实现比记住 SmallInt 更简单。这些类型别名对来自 C 及其他使用类似类型名称的语言的开发人员也更易于使用。

## 整数类型、64 位、NativeInt 和 LargeInt

在 Object Pascal 的 64 位版本中，你可能会惊讶地发现 Integer 类型仍然是 32 位。之所以如此，是因为这是数值处理中最高效的类型。

64 位的是 Pointer 类型（稍后将详细介绍指针）及其他相关引用类型。如果你需要一种适应指针大小和原生 CPU 平台的数值类型，可以使用两个特殊的 NativeInt 和 NativeUInt 别名类型。它们在 32 位平台上为 32 位，在 64 位平台上为 64 位。

LargeInt 类型的情况略有不同，它常用于映射到原生平台 API 函数。在 32 位平台和 Windows 32 位上它为 32 位，而在 64 位 ARM 平台上为 64 位。除非你特别需要它为原生代码并以适应底层操作系统的方式使用，否则最好避免使用它。

## 整数类型助手

虽然在 Object Pascal 语言中，整数类型与对象是分开处理的，但可以对这些类型的变量（和常量值）应用使用“点表示法”的操作。这是通常用于对对象应用方法的表示法。

> **注意** 从技术上讲，对原生数据类型的这些操作是使用“内置记录助手”定义的。类和记录助手将在第 12 章中介绍。简而言之，你可以自定义适用于核心数据类型的操作。专家开发人员可以注意到，类型操作在匹配的内置记录助手中定义为类静态方法。

你可以从 IntegersTest 演示中提取的以下代码中看到几个示例：

```
var
  N: Integer;
begin
  N := 10;
  Show (N.ToString);
  // display a constant
  Show (33.ToString);
  // type operation, show the bytes required to store the type
  Show (Integer.Size.ToString);
```

> **注意** 此代码片段中使用的 Show 函数是一个简单过程，用于在备忘录控件中显示一些字符串输出，以避免关闭多个 ShowMessage 对话框。一个副作用是，这种方法更容易复制输出并粘贴到文本中（如我下面所做的）。你将在本书的大多数演示中看到这种方法。

程序的输出如下

```
10
33
4
```

鉴于这些操作非常重要（比运行时库中的其他操作更重要），因此在此列出它们是有价值的：

- ToString 将数字转换为字符串，使用十进制格式
- ToBoolean 转换为 Boolean 类型
- ToHexString 将数字转换为字符串，使用十六进制格式
- ToSingle 转换为单精度浮点数据类型
- ToDouble 转换为双精度浮点数据类型
- ToExtended 转换为扩展精度浮点数据类型

第一个和第三个操作将数字转换为字符串，使用十进制或十六进制操作。第二个是转换为 Boolean，而最后三个是转换为稍后描述的浮点类型。





可以对 Integer 类型（以及大多数其他数值类型）应用的其他操作，例如：

- Size: 存储此类型变量所需的字节数
- Parse: 将字符串转换为其表示的数值
- TryParse: 尝试将字符串转换为数字

## 标准序数类型例程

除了 Integer 类型辅助程序定义并上述列出的操作之外，还有几个标准和“经典”函数，可应用于任何序数类型（不仅限于数值类型）。一个经典示例是使用 Sizeof、High 和 Low 函数来获取有关类型本身的信息。Sizeof 系统函数（可应用于语言中的任何数据类型）的结果是一个整数，指示表示给定类型值所需的字节数（就像上面所示的 Size 辅助函数一样）

下表显示了用于序数类型的系统例程：

| 例程 | 描述 |
|---|---|
| Dec | 将作为参数传递的变量减一，或减去可选第二参数的值 |
| Inc | 将作为参数传递的变量加一，或加上指定的值 |
| Odd | 如果参数是奇数，则返回真。要测试偶数，应使用 not 表达式（not odd） |
| Pred | 返回数据类型确定的顺序中参数之前的值，即前驱 |
| Succ | 返回参数之后的值，即后继 |
| Ord | 返回一个数字，指示参数在数据类型值集合中的顺序（用于非数值序数类型） |
| Low | 返回作为参数传递的序数类型范围中的最低值 |
| High | 返回序数数据类型范围中的最高值 |

注意：C 和 C++ 程序员应注意，带有一个或两个参数的 Inc 过程分别对应 ++ 和 += 运算符（Dec 过程亦然，对应 – 和 –= 运算符）。Object Pascal 编译器会优化这些递增和递减操作，方式与 C 和 C++ 编译器类似。

请注意，其中一些例程会由编译器自动求值并替换为其值。例如，如果您调用 High(X)，其中 X 被定义为 Integer，则编译器会将该表达式替换为 Integer 数据类型的最高可能值。

在 IntegersTest 应用程序项目中，我添加了一个使用其中一些序数类型函数的事件：

```
var
  n: UInt16;
begin
  n := Low (UInt16);
  Inc (n);
  Show (IntToStr (n));
  Show (n: 10);
  Show (IntToStr (n));
  if odd (n) then
    Show (IntToStr (n) + ' is odd');
```

您应该看到的输出如下：

```
1
11
11 is odd
```

您可以将数据类型从 UInt16 更改为 Integer 或其他序数类型，以查看输出如何变化。

## 超出范围的操作

就像上面的 n 这样的变量，其有效值范围是有限的。如果您赋给它的值为负数或过大，就会导致错误。在超出范围的操作中，您可能会遇到三种不同类型的错误。

第一种错误类型是编译器错误，当您赋予超出范围的常量值（或常量表达式）时会发生。例如，如果在上面的代码中添加：

```
n := 100 + High (n);
```

编译器将发出以下错误：

```
[dcc32 Error] E1012 constant expression violates subrange bounds
```

第二种情况发生在编译器无法预见错误条件时，因为它取决于程序流程。假设我们编写（在同一段代码中）：

```
Inc (n, High (n));
Show (IntToStr (n));
```

编译器不会触发错误，因为存在函数调用，编译器事先不知道其效果（且错误还取决于 n 的初始值）。在这种情况下，有两种可能性。默认情况下，如果您编译并运行此应用程序，变量中将得到一个完全不合逻辑的值（在此情况下，该操作将导致减 1）。这是最糟糕的情况，因为您不会收到错误，但程序是不正确的。

您可以（且强烈建议）打开名为“溢出检查”的编译器选项，它将防范类似的溢出操作并引发错误，在此特定情况下为“整数溢出”。我在 IntegersTest 演示中启用了此检查，因此运行时您会看到一条错误消息。

## 布尔类型

布尔类型用于表示逻辑真和假值。这也是条件语句中条件的类型，我们将在下一章中看到。布尔类型只能是 True 和 False 两个可能值之一。

> note 为与 Microsoft 的 COM 和 OLE 自动化兼容，数据类型 ByteBool、wordBool 和 LongBool 用 +1 表示 True 值，而 False 值仍为 0。同样，除非绝对必要，否则您通常应忽略这些类型，避免进行所有低级布尔操作和数值映射。

与 C 语言及其某些派生语言不同，在 Object Pascal 中，Boolean 是一个枚举类型，没有直接转换为表示布尔值的值，您不应滥用直接类型转换来尝试将布尔值转换为数值。但是，布尔类型辅助程序确实包含 ToInteger 和 ToString 函数。我将在本章后面介绍枚举类型。

请注意，使用 ToString 返回的是带有布尔变量数值的字符串。作为替代方案，您可以使用 BoolToStr 全局函数，将第二个参数设置为 True，以指示输出使用布尔字符串（“True”和“False”）。（有关示例，请参见下面的“字符类型操作”部分。）

## 字符

字符变量使用 Char 类型定义。与旧版本不同，当前语言使用 Char 类型表示双字节 Unicode 字符。

> note Windows 和 Mac 版本的编译器仍然区分用于单字节 ANSI 字符的 AnsiChar 和用于 Unicode 字符的 WideChar，Char 类型定义为后者的别名。建议关注 WideChar，并对单字节元素使用 Byte 数据类型。

有关 Unicode 字符的介绍，包括代码点和代理对的定义（以及其他高级主题），您可以阅读第 6 章。在本节中，我将仅关注 Char 类型的核心概念。

如前面介绍字面量值时所述，常量字符可以使用符号表示法表示，例如 'k'，也可以使用数字表示法，例如 #78。后者也可以使用 Chr 系统函数表示，例如 Chr(78)。相反的转换可以使用 ord 函数完成。通常，在表示字母、数字或符号时，最好使用符号表示法。

当提到特殊字符（例如 #32 以下的控制字符）时，您通常会使用数字表示法。以下列表包含一些最常用的特殊字符：

- #8 退格
- #9 制表符
- #10 换行
- #13 回车
- #27 转义

## 字符类型操作

与其他序数类型一样，Char 类型有几个预定义操作，您可以使用点表示法对该类型的变量应用这些操作。这些操作再次通过内置记录辅助程序定义。

但是，使用场景截然不同。首先，要使用此功能，您需要在 uses 语句中引用 Character 单元来启用它。其次，Char 类型的辅助程序包含几十个特定于 Unicode 的操作，而不仅仅是几个转换函数，包括 IsLetter、IsNumber 和 IsPunctuation 等测试，以及 ToUpper 和 ToLower 等转换。以下示例摘自 CharsTest 应用程序项目：

```
uses
  Character;
var
  ch: Char;
begin
  ch := 'a';
  Show (BoolToStr(ch.IsLetter, True));
  Show (ch.ToUpper);
```

此代码的输出为：

```
True
A
```





**注意** Char 类型辅助操作的 ToUpper 操作完全支持 Unicode。这意味着如果你传入带重音的字符（如 ú），结果将是 Ú。一些传统的 RTL 函数并不那么智能，仅适用于普通 ASCII 字符。

## 作为序数类型的 Char

Char 数据类型范围相当大，但它仍然是一个序数类型，因此你可以在其上使用 Inc 和 Dec 函数（用于获取下一个或前一个字符，或按给定元素数量向前移动，如我们在“标准序数类型例程”一节中所见），并使用 Char 计数器编写 for 循环（有关 for 循环的更多内容请参见下一章）。

下面是一个简单的片段，用于显示从起始点递增值所获得的几个字符：

```
var
  ch: Char;
  str1: string;
begin
  ch := 'a';
  Show (ch);
  Inc (ch, 100);
  Show (ch);

  str1 := '';
  for ch := #32 to #1024 do
    str1 := str1 + ch;
  Show (str1)
```

CharTest 应用程序项目中的 for 循环向字符串添加了大量文本，使输出相当长。它以以下文本行开头：

```
A
a
!"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abc
defghijklmnopqrstuvwxyz{|}~
// few more lines omitted...
```

## 使用 Chr 进行转换

我们已经看到有一个 Ord 函数，用于返回字符的数值（或 Unicode 码点）。还有一个相反的函数可用于获取与码点对应的字符，即 Chr 特殊函数。

## 32 位字符

虽然默认的 Char 类型现在映射到 WideChar，但值得注意的是，Delphi 还定义了一个 4 字节字符类型 UCS4Char，在 System 单元中定义为：

```
type
UCS4Char = type Longword;
```

此类型定义及其对应的 UCS4String（定义为 UCS4Char 数组）使用较少，但它们是语言运行时的一部分，并用于字符单元中的一些函数。

## 浮点类型

虽然各种整数可以用一组序数值表示，但浮点数不是序数的（它们有顺序的概念，但没有元素序列的概念），并且由某些近似值表示，其表示中存在一些误差。

浮点数有多种格式，具体取决于用于表示它们的字节数和近似质量。以下是 Object Pascal 中的浮点数据类型列表：

- **单精度** 单精度数提供最小的存储大小，使用 4 字节值实现。该名称表示单精度浮点值，在其他语言中相同类型也称为 float。
- **双精度** 这些是使用 8 字节实现的浮点数。该名称表示双精度浮点值，并被许多语言共享。双精度是最常用的浮点数据类型，也是旧 Pascal 类型 real 的别名。
- **扩展精度** 这些是使用 10 字节实现的数字，但此类型在所有平台上均不可用（在某些平台上，如 Win64，它会回退到双精度，而在 Mac OS X 上它是 16 字节）。其他语言将此数据类型称为 long double。

这些都是具有不同精度的浮点数据类型，对应于 IEEE 标准浮点表示，并由 CPU（或者更准确地说，由 FPU，即浮点单元）直接支持，以实现最大速度。

还有两种特殊的非序数数值数据类型，可用于表示精确而非近似的数字：

- **补偿型**：使用 8 字节描述非常大的整数（可容纳 18 位十进制数字）。其思想是表示大数而不丢失精度，这与相应的浮点值不同。
- **货币**：表示带有四位小数的定点十进制值，并与 `Comp` 类型具有相同的 64 位表示。正如名称所暗示的那样，`Currency` 数据类型已添加用于处理非常精确的货币值，带有四位小数（计算中同样不丢失精度）。

所有这些非序数数据类型都没有 High、Low 或 Ord 函数的概念。实数类型（理论上）表示无限的数字集合；序数类型表示一组固定的值。

## 为什么浮点值不同

让我进一步解释。当你有整数 23 时，你可以确定下一个值是什么。整数是有限的（它们有确定的范围和顺序）。浮点数即使在很小的范围内也是无限的，并且没有顺序：事实上，23 和 24 之间有多少个值？23.46 之后是哪个数字？是 23.47、23.461 还是 23.4601？这真的无法知道！

因此，询问 Char 数据类型范围内字符 'w' 的序数位置是有意义的，但询问浮点数据类型范围内 7143.1562 的相同问题则完全没有意义。虽然你确实可以知道一个实数是否大于另一个实数，但询问在给定数字之前存在多少个实数则没有意义（这就是 Ord 函数的含义）。

浮点值背后的另一个关键概念是其实现无法精确表示所有数字。你期望计算结果是一个特定数字（有时是整数）的情况很常见，但实际上它可能是该数字的近似值。请考虑以下代码，摘自 FloatTest 应用程序项目：

```
var
  sl: Single;
begin
  sl := 0.5 * 0.2;
  Show (sl.ToString);
```

你期望结果是 0.1，但实际上你会得到类似 0.100000001490116 的值。这接近预期值，但不完全相同。不用说，如果你对结果进行四舍五入，你会得到预期值。如果你改用 Double 变量，输出将是 0.1，FloatTest 应用程序项目也显示了这一点。

**注意** 我现在没有时间深入讨论计算机上的浮点数学，因此我将这段讨论简短地结束，但如果你对从 Object Pascal 语言角度探讨此主题感兴趣，我可以向你推荐 Rudy Velthuis 的一篇优秀文章：http://rvelthuis.de/articles/articles-floats.html。

## 浮点辅助和 Math 单元

如上述代码片段所示，浮点数据类型也具有记录辅助，允许你直接对变量应用操作，就像它们是对象一样。事实上，浮点数的操作列表实际上相当长。

以下是 Single 类型实例的操作列表（大多数操作从名称中很明显，因此我省略了描述）：

| 指数 | 小数部分 | 尾数 |
| --- | --- | --- |
| 符号 | 指数 | 尾数 |
| 特殊类型 | 构建 | 转换为字符串 |
| 是否为 NaN | 是否为无穷大 | 是否为负无穷大 |
| 是否为正无穷大 | 字节 | 字 |

运行时库还有一个 Math 单元，定义了高级数学例程，涵盖三角函数（如 ArcCosH 函数）、财务（如 InterestPayment 函数）和统计（如 MeanAndStdDev 过程）。有许多这样的例程，其中一些对我来说听起来相当奇怪，例如 MomentsSkewKurtosis 函数（我让你自己去发现这是什么）。

Math 单元功能非常丰富，但你也会发现许多针对 Object Pascal 的外部数学函数集合。

## 简单用户定义数据类型

除了类型概念之外，Wirth 在 Pascal 语言中引入的伟大思想之一是能够在程序中定义新数据类型。你可以通过类型定义来定义自己的数据类型，例如子范围类型、数组类型、记录类型、枚举类型、指针类型和集合类型。最重要的用户定义数据类型是类，它是语言面向对象功能的一部分，将在本书第二部分中介绍。

如果你认为类型构造器在许多编程语言中很常见，你是对的，但 Pascal 是第一种以正式和



非常精确的方式。Object Pascal 仍然拥有一些相当独特的功能，如子范围、枚举和集合的定义，将在以下章节中介绍。更复杂的数据类型构造器（如数组和记录）将在第 5 章中介绍。

## 命名类型与未命名类型

用户定义的数据类型可以命名以供后续使用，也可以直接应用于变量。Object Pascal 的惯例是使用字母 T 前缀来表示任何数据类型，包括类但不限于此。我强烈建议你遵循此规则，即使如果你来自 Java 或 C# 背景，起初可能觉得不自然。

当你为类型命名时，必须在程序的“type”部分中完成（你可以在每个单元中添加任意数量的类型）。以下是几个类型声明的简单示例：

```pascal
type
  // subrange definition
  Tuppercase = 'A'..'Z';

  // enumerated type definition
  TMyColor = (Red, Yellow, Green, Cyan, Blue, Violet);

  // set definition
  TColorPalette = set of TMyColor;
```

有了这些类型，你现在可以定义一些变量：

```pascal
var
  UpSet: TUppercase;
  Color1: TMyColor;
```

在上述场景中，我使用的是命名类型。作为替代方案，类型定义可以直接用于定义变量，而无需显式类型名，如下面的代码所示：

```pascal
var
  Palette: set of TMyColor;
```

通常，你应该避免使用如上述代码中的未命名类型，因为你无法将它们作为参数传递给例程，也无法声明相同类型的其他变量。鉴于该语言最终依赖类型名称等价性而非结构类型等价性，为每个类型提供单一定义确实很重要。还要记住，单元接口部分中的类型定义可以通过 uses 语句在任何其他单元的代码中看到。

上面的类型定义是什么意思？我将为不熟悉传统 Pascal 类型构造的人提供一些描述。我还将尝试强调与其他编程语言中相同构造的差异，因此无论如何你可能都有兴趣阅读以下章节。

## 子范围类型

子范围类型定义了另一种类型范围内的一组值（因此得名 *subrange*）。

例如，你可以定义 Integer 类型的子范围，从 1 到 10 或从 100 到 1000，或者可以定义 Char 类型的子范围，仅包含英文大写字符，如下所示：

```pascal
type
  Tten = 1..10;
  TOverHundred = 100..1000;
  TUppercase = 'A'..'Z';
```

在子范围定义中，你不需要指定基类型的名称。你只需提供该类型的两个常量。原始类型必须是序数类型，而结果类型将是另一个序数类型。当你将变量定义为子范围后，可以为其分配该范围内的任何值。

```pascal
var
  UpLetter: TUpperCase;
begin
  UpLetter := 'F';
```

但下面这样不行：

```pascal
var
  UpLetter: TUpperCase;
begin
  UpLetter := 'e'; // compile-time error
```

编写上述代码会导致编译时错误，“常量表达式违反子范围边界。”如果你改为编写以下代码：

```pascal
var
  UpLetter: TUpperCase;
  Letter: Char;
begin
  Letter := 'e';
  UpLetter := Letter;
```

编译器会接受它。在运行时，如果你启用了范围检查编译器选项（在项目选项对话框的编译器页面中），你将收到预期的范围检查错误消息。这类似于我之前描述的整数类型溢出错误。

我建议你在开发程序时打开此编译器选项，这样程序会更健壮且更易于调试，因为在出错时你会收到明确的消息，而不是不确定的行为。你最终可以为程序的最终构建禁用此选项，以便它运行得稍快一些。然而，速度提升几乎可以忽略不计，因此我建议即使在交付程序时也保持所有这些运行时检查开启。

## 枚举类型

枚举类型（通常称为“enums”）是另一种用户定义的序数类型。与指示现有类型的范围不同，在枚举中，你列出类型的所有可能值。换句话说，枚举是一组（常量）值的列表。以下是一些示例：

```pascal
type
  TColors = (Red, Yellow, Green, Cyan, Blue, Violet);
  TSuit = (Club, Diamond, Heart, Spade);
```

列表中的每个值都有一个关联的序数，从零开始。当你将 ord 函数应用于枚举类型的值时，你会得到这个“基于零”的值。例如，Ord (Diamond) 返回 1。

枚举类型可以有不同的内部表示。默认情况下，Delphi 使用 8 位表示，除非有超过 256 个不同的值，在这种情况下它使用 16 位表示。还有一种 32 位表示，有时对于与 C 或 C++ 库的兼容性很有用。

> **note** 你可以使用 $Z 编译器指令更改枚举类型的默认表示，请求更大的表示。

## 作用域枚举

枚举类型的特定常量值在所有效果上都可以视为全局常量，并且不同枚举值之间曾出现过名称冲突的情况。这就是为什么语言支持作用域枚举，你可以使用特定的编译器指令 $SCOPEDENUMS 激活此功能，并且它要求你使用类型名作为前缀来引用枚举值：

```pascal
// classic enumerated value
s1 := Club;
// "scoped" enumerated value
s1 := TSuit.Club;
```

> **note** 这正是 C# 始终的工作方式，但在那种语言中，枚举的行为略有不同，序列中可以有空位，并且可以为各个常量分配特定值。

引入此功能时，默认值仍保持传统行为，以避免破坏现有代码。事实上，作用域枚举更改了枚举的行为，使得必须使用类型前缀来引用它们。

拥有引用枚举值的 *绝对* 名称消除了冲突的风险，可能让你避免使用枚举值的初始前缀作为与其他枚举区分的方式，并使代码更易读，尽管编写起来更长。

例如，System.IOUtils 单元定义了这个类型：

```pascal
{$SCOPEDENUMS ON}
type
  TSearchOption = (soTopDirectoryOnly, soAllDirectories);
```

这意味着你不能将第二个值称为 soAllDirectories，而必须使用其完整名称来引用它：

```pascal
TSearchOption.soAllDirectories
```

FM Platform 库也使用了相当数量的作用域枚举，要求将类型作为实际值的前缀。

> **note** Object Pascal 库中的枚举值通常在值的开头使用类型的两个或三个首字母，例如上面示例中 Search Options 的 "so"。当使用类型作为前缀时，这可能看起来有点冗余，但鉴于这种方法的普遍性，我认为它短期内不会消失。

## 集合类型

集合类型表示一组值，其中可用值的列表由集合基于的序数类型指示。这些序数类型通常是有限的，并且经常由枚举或子范围表示。

如果我们取子范围 1..3，基于它的集合的可能值包括仅 1、仅 2、仅 3、1 和 2、1 和 3、2 和 3、所有三个值，或者都没有。

变量通常保存其类型范围的一个可能值。相反，集合类型变量可以包含范围中的零个、一个、两个、三个或更多值。它甚至可以包含所有值。

以下是一个集合示例：

```pascal
type
  TSuit = (Club, Diamond, Heart, Spade);
  TSuits = set of TSuit;
```

现在我可以定义这种类型的变量并为其分配原始类型的一些值。要表示集合中的一些值，你需要编写一个用逗号分隔的列表，并用方括号括起来。以下代码显示了向变量分配多个值、单个值和空值：

```pascal
var
  Cards1, Cards2, Cards3: TSuits;
begin
  Cards1 := [Club, Diamond, Heart];
  Cards2 := [Diamond];
  Cards3 := [];
```

在 Object Pascal 中，集合通常用于表示多个非互斥标志。例如，基于集合类型的值是字体的样式。可能值表示粗体、斜体、下划线和删除线字体。当然，同一种字体既可以是斜体又可以是粗体，可以没有属性，或者拥有所有属性。出于这个原因，它被声明为集合。你可以在程序代码中为这个集合分配值，如下所示：

```pascal
Font.Style := []; // no style
Font.Style := [fsBold]; // bold style only
Font.Style := [fsBold, fsItalic]; // two styles active
```

## 集合运算符

我们已经看到，集合是一种非常特定于 Pascal 的用户定义数据类型。这就是为什么集合运算符值得单独介绍。它们包括并集 (+)、差集 (-)、交集 (*)、成员测试 (in)，以及一些关系运算符。

要向集合中添加元素，你可以将集合与仅包含所需元素的另一个集合进行并集运算。以下是与字体样式相关的示例：

```pascal
// add bold
Style := Style + [fsBold];
// add bold and italic, but remove underline if present
Style := Style + [fsBold, fsItalic] - [fsUnderline];
```





作为替代，你可以使用标准的 `Include` 和 `Exclude` 过程，它们效率更高（但不能用于集合类型的组件属性）：

```
Include (Style, fsBold);
Exclude (Style, fsItalic);
```

## 表达式和运算符

我们已经看到，可以将类型兼容的字面量值、常量值或另一个变量的值赋给变量。在许多情况下，赋给变量的是一个表达式的结果，该表达式涉及一个或多个值和一个或多个运算符。表达式是语言的另一个核心元素。

### 使用运算符

构建表达式没有通用规则，因为它们主要取决于所使用的运算符，而 Object Pascal 拥有多种运算符。有逻辑、算术、布尔、关系和集合运算符，以及一些其他特殊运算符：

```
// sample expressions
20 * 5        // multiplication
30 + n        // addition
a < b         // less than comparison
- 4           // negative value
c = 10        // test for equality (like == in C syntax)
```

表达式在大多数编程语言中都很常见，大多数运算符也相同。表达式是常量、变量、字面量值、运算符和函数结果的任何有效组合。表达式可用于确定要赋给变量的值、计算函数或过程的参数，或测试条件。每当你对标识符的值执行操作，而不是单独使用标识符时，你就在使用表达式。

> **注意** 表达式的结果通常存储在编译器自动为你生成的适当数据类型的临时变量中。如果你需要在同一代码片段中多次计算同一表达式，可能希望使用显式变量。请注意，复杂表达式可能需要多个临时变量来存储中间结果，这同样是编译器为你处理的事情，通常可以忽略。

### 显示表达式的结果

如果你想对表达式进行一些实验，没有比编写一个简单程序更好的方法了。与本书大多数初始演示一样，创建一个基于窗体的简单程序，并使用自定义 Show 函数向用户显示内容。如果要显示的信息不是字符串消息，而是数字或布尔逻辑值，则需要将其转换，例如调用 IntToStr 或 BoolToStr 函数。

> **注意** 在 Object Pascal 中，传递给函数或过程的参数用括号括起来。其他一些语言（尤其是 Rebol，以及在某种程度上 Ruby）允许你通过在函数或过程名称后直接写出参数来传递参数。回到 Object Pascal，嵌套函数调用使用嵌套括号，如下面的代码所示。

以下是 ExpressionsTest 应用程序项目中的示例代码片段：

```
Show (IntToStr (20 * 5));
Show (IntToStr (30 + 222));
Show (BoolToStr (3 < 30, True));
Show (BoolToStr (12 = 10, True));
```

这段代码片段的输出非常简单：

```
100
252
True
False
```

我提供这个演示作为骨架，供你尝试不同类型的表达式和运算符，并查看相应的输出。

> **注意** 你在 Object Pascal 中编写的表达式由编译器解析并生成汇编代码。如果要更改其中一个表达式，需要修改源代码并重新编译应用程序。但是，系统库支持在运行时计算动态表达式，这是一项与反射相关的功能，将在第 16 章中介绍。

### 运算符和优先级

表达式是应用于值的运算符组成。如前所述，大多数运算符在各种编程语言中是共享的，并且非常直观，例如基本数学和比较运算符。在本节中，我将只强调 Object Pascal 运算符的特定元素。

下面是按优先级分组的语言运算符列表，并与 C#、Java 和 Objective-C（以及大多数基于 C 语言语法的语言）的运算符进行了比较。

### 关系和比较运算符（最低优先级）

- = 测试是否相等（在 C 中这是 ==）
- <> 测试是否不相等（在 C 中这是 !=）
- < 测试是否小于
- > 测试是否大于
- <= 测试是否小于或等于，或是一个集合的子集
- >= 测试是否大于或等于，或是一个集合的超集
- in 测试该项是否是集合的成员
- is 测试对象是否与给定类型兼容（在第 8 章中介绍）或实现给定接口（在第 11 章中介绍）

### 加法运算符

- + 算术加法、集合并集、字符串连接、指针偏移算术
- - 算术减法、集合差集、指针偏移减法
- or 布尔或按位或（在 C 中这是 || 或 |）
- xor 布尔或按位异或（在 C 中按位异或是 ^）

### 乘法和按位运算符

- * 算术乘法或集合交集
- / 浮点除法
- div 整除（在 C 中这也使用 /）
- mod 取模（整除的余数）（在 C 中这是 %）
- as 允许在运行时进行类型检查的转换（在第 8 章中介绍）
- and 布尔或按位与（在 C 中这是 && &）
- shl 按位左移（在 C 中这是 <<）
- shr 按位右移（在 C 中这是 >>）

### 一元运算符（最高优先级）

- @ 变量或函数的内存地址（返回指针，在 C 中这是 &）
- not 布尔或按位非（在 C 中这是 !）

与许多其他编程语言不同，and 和 or 运算符的优先级高于比较运算符。因此，如果你写：

```
a < b and c < d
```

编译器会先执行 and 操作，通常会导致编译器错误。如果你想测试两个比较，应该将每个 < 表达式用括号括起来：

```
(a < b) and (c < d)
```

对于数学运算，则适用常规规则，乘法和除法优先于加法和减法。下面的前两个表达式是等价的，而第三个不同：

```
10 + 2 * 5    // result is 20
10 + (2 * 5)  // result is 20
(10 + 2) * 5  // result is 60
```

某些运算符在与不同数据类型一起使用时具有不同的含义。例如，+ 运算符可用于添加两个数字、连接两个字符串、创建两个集合的并集，甚至可以向指针添加偏移量（如果特定指针类型启用了指针数学）：

```
10 + 2 + 11
10.3 + 3.4
'He' + 'llo' + ' ' + 'world'
```

但是，你不能添加两个字符，这在 C 中是可能的。

一个不寻常的运算符是 div。在 Object Pascal 中，你可以用 / 运算符除以任何两个数字（实数或整数），并且总会得到实数结果。如果你需要除以两个整数并希望得到整数结果，请改用 div 运算符。这里有两个示例赋值（这段代码在下一章介绍数据类型后会更清晰）：

```
realValue := 123 / 12;
integerValue := 123 div 12;
```

为了确保整除没有余数，你可以使用 mod 运算符并检查结果是否为零，如下面的布尔表达式所示：

```
(x mod 12) = 0
```

### 日期和时间

虽然早期版本的 Pascal 语言没有日期和时间的本机类型，但 Object Pascal 有用于日期和时间的本机类型。它使用浮点表示来处理日期和时间信息。更准确地说，System 单元为此目的定义了特定的 TDateTime 数据类型。

这是一个浮点类型，因为它必须足够宽，以便在单个变量中存储年、月、日、时、分、秒，精度可达毫秒：

- 日期存储为 TDateTime 值整数部分中自 1899-12-30 以来的天数（负值表示 1899 年之前的日期）
- 时间存储为值小数部分中一天的分数

> **注意** 如果你想知道这个奇怪的日期来自哪里，背后有一个相当长的故事，与 Excel 和 Windows 应用程序中的日期表示有关。其想法是将第 1 天视为 1900 年 1 月 1 日，因此 1899 年除夕将是第 0 天。但是，该日期表示的原开发者恰当地忘记了 1900 年不是闰年，因此计算后来调整了 1 天，将 1900 年 1 月 1 日变成了第 2 天。

如前所述，TDateTime 不是编译器理解的预定义类型，而是在 System 单元中定义的：

```
type
  TDateTime = type Double;
```

> **注意** System 单元在某种程度上可以被视为核心语言的一部分，因为它始终自动包含在每次编译中，无需 uses 语句（实际上将 System 单元添加到 uses 节会导致编译错误）。然而，从技术上讲，该单元被视为运行时库（RTL）的核心部分，将在第 17 章中介绍。

还有两个相关类型用于处理 TDateTime 结构的时间和日期部分，分别定义为 TDate 和 TTime。这些特定类型是完整 TDateTime 的别名，但系统函数会通过修剪未使用的数据部分来处理它们。

使用日期和时间数据类型非常简单，因为 Delphi 包含许多针对该类型的函数。System.SysUtils 单元中有几个核心函数，System.DateUtils 单元中有许多特定函数（尽管名为 DateUtils，但也包括操作时间的函数）。

以下是常用日期/时间操作函数的简短列表：

| 函数 | 描述 |
|---|---|
| Now | 将当前日期和时间返回为日期/时间值。 |
| Date | 仅返回当前日期。 |
| Time | 仅返回当前时间。 |
| DateTimeToStr | 使用默认格式将日期和时间值转换为字符串；如需更多转换控制，请改用 FormatDateTime 函数。 |
| DateToStr | 将日期/时间值的日期部分转换为字符串。 |





- TimeToStr: 将日期/时间值的时间部分转换为字符串。
- FormatDateTime: 使用指定格式对日期和时间进行格式化；你可以通过提供复杂的格式字符串来指定想要查看的值以及要使用的格式。
- StrToDateTime: 将包含日期和时间信息的字符串转换为日期/时间值，如果字符串格式有误则引发异常。其配套函数 StrToDateTimeDef 在出错时返回默认值，而不是引发异常。
- DayOfWeek: 返回作为参数传递的日期/时间值对应的星期几的数字。
- DecodeDate: 从日期值中检索年、月、日值。
- DecodeTime: 从日期值中检索小时、分钟、秒和毫秒。
- EncodeDate: 将年、月、日值转换为日期/时间值。
- EncodeTime: 将小时、分钟、秒和毫秒值转换为日期/时间值。

为了向你展示如何使用这种数据类型及其一些相关例程，我构建了一个名为 TimeNow 的简单应用程序项目。当程序启动时，它会自动计算并显示当前时间和日期。

```
var
  StartTime: TDateTime;
begin
  StartTime := Now;
  Show ('Time is ' + TimeToStr (StartTime));
  Show ('Date is ' + DateToStr (StartTime));
end.
```

第一条语句是对 Now 函数的调用，该函数返回当前日期和时间。该值存储在 StartTime 变量中。

> **注意** 当以无参数方式调用 Object Pascal 函数时，不需要像 C 风格语言那样输入空括号。

接下来的两条语句显示 TDateTime 值的时间部分（转换为字符串）和同一值的日期部分。这是程序的输出：

```
Time is 6:33:14 PM
Date is 10/7/2014
```

要编译此程序，你需要引用属于单元 System.SysUtils（“系统实用程序”的简称）的函数。除了调用 TimeToStr 和 DateToStr，你还可以使用更强大的 FormatDateTime 函数。

请注意，时间和日期值会根据系统的国际化设置转换为字符串。日期和时间格式信息从系统中读取，具体取决于操作系统和区域设置，从而填充 TFormatSettings 数据结构。如果你需要自定义格式，可以创建该类型的自定义结构，并将其作为参数传递给大多数日期时间格式化函数。

> note TimeNow 项目还有一个第二个按钮，你可以用它来启用定时器。这是一个组件，会自动随时间执行事件处理程序（你指定间隔）。在演示中，如果启用定时器，你会看到当前时间每秒添加到列表中。更有用的用户界面是每秒用当前时间更新一个标签，基本上就是构建一个时钟。

## 类型转型与类型转换

正如我们所见，不能将一种数据类型的变量赋值给另一种不同类型的变量。原因是，取决于数据的实际表示形式，你可能会得到毫无意义的结果。

不过，这并非对每种数据类型都成立。例如，数值类型始终可以安全地提升。这里的“提升”意味着你始终可以安全地将值赋给表示范围更大的类型。因此，你可以将 word 赋给 integer，将 integer 赋给 Int64 值。相反的操作称为“降级”，编译器允许此操作但会发出警告，因为你可能会得到部分数据。其他自动转换是单向的：例如，你可以将 integer 赋给浮点数，但相反的操作是非法的。

存在一些场景，你希望更改值的类型且该操作有意义。当需要这样做时，有两种选择。一种是执行直接类型转型，它会复制物理数据，并可能根据类型产生正确的转换或不产生。当你执行类型转型时，你是在告诉编译器“我知道我在做什么，让我试试”。因此，最好你真的知道自己在做什么，因为你失去了编译器的安全网。

类型转型使用简单的函数表示法，以目标数据类型的名称作为函数：

```
var
  N: Integer;
  C: Char;
  B: Boolean;
begin
  N := Integer ( 'X' );
  C := Char ( N );
  B := Boolean ( N );
```

你可以安全地在大小相同的数据类型之间进行类型转型（即表示数据所需的字节数相同——与上面的代码片段不同！）。在序数类型之间进行类型转型通常是安全的，但你也可以在指针类型（以及对象）之间进行类型转型，只要你知道自己在做什么。

直接类型转型是一种危险的编程实践，因为它允许你访问一个值，就好像它代表其他东西一样。由于数据类型的内部表示通常不匹配（甚至可能因目标平台而异），你有无意中创建难以追踪的错误的风险。出于这个原因，你通常应该避免类型转型。

将变量赋给另一种不同类型的第二种选择是使用类型转换函数。下面总结了一组允许你在各种基本类型之间进行转换的函数（我已经在本章的演示中使用过其中一些函数）：

| Chr | 将序数转换为字符。 |
| --- | --- |
| Ord | 将序数类型值转换为表示其顺序的数字。 |
| Round | 将实数类型值转换为整数类型值，对其值进行四舍五入（另请参见以下注释）。 |
| Trunc | 将实数类型值转换为整数类型值，对其值进行截断。 |
| Int | 返回浮点数值参数的整数部分。 |
| FloatToDecimal | 将浮点数值转换为包含其小数表示（指数、数字、符号）的记录。 |
| FloatToStr | 使用默认格式将浮点数值转换为其字符串表示形式。 |
| StrToFloat | 将字符串转换为浮点数值。 |

> **注意** Round 函数的实现基于 CPU 提供的本机实现。现代处理器通常采用所谓的“银行家舍入法”，它会根据中间值（如 5.5 或 6.5）后面是奇数还是偶数，将其向上或向下舍入。还有其他舍入函数，例如 RoundTo，可让你对实际操作有更多控制。

如前所述，这些转换函数中的一些也可作为数据类型上的直接操作使用（归功于类型助手机制）。虽然存在像 IntToStr 这样的经典转换，但你可以将 ToString 操作应用于大多数数值类型，将其转换为字符串表示形式。有许多转换可以使用类型助手直接应用于变量，这应该是你首选的编码风格。

这些例程中的一些适用于我们将在后续章节中讨论的数据类型。请注意，表格不包括针对特殊类型（如 TDateTime 或 variant）的例程，也不包括专门用于格式化而非转换的例程，例如强大的 Format 和 FormatFloat 例程。

## 03：语言语句

如果数据类型的概念是 Pascal 编程语言最初发明时的一大突破，那么另一面则由代码或编程语句来体现。当时，这一思想由 Niklaus Wirth 的杰出著作《算法 + 数据结构 = 程序》阐明，该书于 1976 年 2 月由 Prentice Hall 出版（一本经典书籍，至今仍在重印并可购买）。虽然这本书比面向对象编程早出许多年，但它可以被视为现代编程的基础之一，其基于对数据类型的强烈概念，从而也成为导致面向对象编程语言的概念的基础。

编程语言的语句基于关键字（第 1 章已介绍）和其他元素，这些元素允许你向编译器指示要执行的一系列操作。语句通常包含在过程或函数中，我们将在下一章中更详细地看到这一点。目前，我们将只关注你可以编写以创建程序的基本指令类型。

正如我们在第 1 章（关于空白和代码格式的部分）中所见，实际程序代码可以相当自由地编写。我还介绍了注释和



一些其他特殊元素，但从未充分介绍一些核心概念，例如编程语句。

## Simple and Compound Statements

编程指令通常称为*语句*。程序块可以由*多个语句*组成。语句有两种类型：简单语句和复合语句。

当语句不包含任何其他子语句时，称为*简单语句*。简单语句的示例包括赋值语句和过程调用。在Object Pascal中，简单语句由分号*分隔*：

```
X := Y + Z;    // assignment
Randomize;     // procedure call
...
```

要定义*复合语句*，可以在关键字*begin*和*end*之间包含一个或多个语句，它们充当括号。复合语句可以出现在简单Object Pascal语句可以出现的任何位置。这是一个示例：

```
begin
  A := B;
  C := A * 2;
end;
```

复合语句中最后一条语句后的分号（即*end*之前）不是必需的，如下所示：

```
begin
  A := B;
  C := A * 2
end;
```

两个版本都正确。第一个版本有一个无用（但无害）的尾随分号。这个分号实际上是一个空语句或空语句；也就是说，一条没有代码的语句。这与许多其他编程语言（例如基于C语法的语言）有显著不同，在这些语言中，分号是语句*终止符*（而不是分隔符），并且始终需要在语句末尾。

请注意，有时空语句可以专门用于循环内部或其他特定情况，代替实际语句，如下所示：

```
while condition_with_side_effect do
  ; // null or empty statement
```

尽管这些尾随分号没有任何作用，但大多数开发者倾向于使用它们，我也建议你这样做。有时在写了几行代码后，你可能想再添加一条语句。如果缺少最后的分号，你需要记住添加它，因此最好一开始就添加它。正如我们马上就会看到，添加额外分号的这条规则有一个例外，即当下一个元素是条件语句中的else语句时。

## The If Statement

条件语句用于根据特定测试（或条件）执行其包含的语句之一或都不执行。条件语句有两种基本形式：`if`语句和`case`语句。

`if`语句可用于仅在满足特定条件时执行语句（`if-then`），或在两个不同的替代方案之间进行选择（`if-then-else`）。条件由布尔表达式定义。

一个名为`ifTest`的简单Object Pascal示例将演示如何编写条件语句。在这个程序中，我们将使用复选框获取用户输入，通过读取其`IsChecked`属性（并将其存储到临时变量中，虽然这并非严格要求，因为你可以直接在条件表达式中检查属性值）：

```
var
  ischecked: Boolean;
begin
  ischecked := Checkbox1.IsChecked;
  if ischecked then
    Show ('Checkbox is checked');
```

如果复选框被选中，程序将显示一条简单消息。否则什么都不会发生。相比之下，使用C语言语法的相同语句将如下所示（其中条件表达式`must`必须用括号括起来）：

```
if (ischecked)
  Show ('Checkbox is checked');
```

一些其他语言具有`endif`元素的概念，允许你编写多个语句，而在Object Pascal语法中，条件语句默认是单个语句。你使用`begin-end`块来执行多个语句作为同一条件的一部分。

如果你想根据条件执行不同的操作，可以使用if-then-else语句（在这种情况下，我使用直接表达式来读取复选框状态）：

```
// if-then-else statement
if CheckBox1.IsChecked then
  Show('Checkbox is checked')
else
  Show ('Checkbox is not checked');
```

请注意，你不能在第一条语句后和else关键字之前放置分号，否则编译器会报语法错误。原因是if-then-else语句是单个语句，因此你不能在其中间放置分号。

if语句可以非常复杂。条件可以转换成一系列条件（使用and、or和not布尔运算符），或者if语句可以嵌套第二个if语句。除了嵌套if语句外，当有多个不同条件时，通常会有连续的if-then-else-if-then语句。你可以继续链接任意数量的这些else-if条件。

IfTest应用程序项目的第三个按钮演示了这些场景，使用编辑框的第一个字符（可能缺失，因此需要外部测试）作为输入：

```
var
achar: Char;
begin
  // multiple nested if statements
  if Edit1.Text.Length > 0 then
  begin
    achar := Edit1.Text.Chars[0];
    // checks for a lowercase char (two conditions)
    if (achar >= 'a') and (achar <= 'z') then
      Show ('char is lowercase');
    // follow up conditions
    if achar = chr(47) then
      Show ('char is lower symbol1')
    else if (achar > '0') and (achar <= '9') then
      Show ('char is a number')
    else
      Show ('char is not a number or lower symbol');
  end;
```

仔细查看代码并运行程序，看看你是否理解它（并尝试编写类似的程序以了解更多）。你可以考虑更多选项和布尔表达式，并增加这个小示例的复杂性，进行任何你喜欢的测试。

## Case Statements

如果你的`if`语句变得非常复杂，有时可以用`case`语句替换它们。`case`语句由用于选择值的表达式和可能值列表或值范围组成。这些值是常数，必须是唯一的且为序数类型。最终，可以有一个`else`语句，如果你指定的任何值都不与选择器的值对应，则执行该语句。虽然没有特定的`endcase`语句，但`case`始终由`end`终止（在这种情况下，它不是块终止符，因为没有匹配的`begin`）。

**注意** 创建case语句需要枚举值。基于字符串值的case语句目前不允许。在这种情况下，你需要使用`if`语句或不同的数据结构，如字典（如我在书中第14章所示）。

这是一个示例（`CaseTest`项目的一部分），它使用在NumberBox控件（数值输入控件）中输入的数字的整数部分作为输入：

```
var
  number : Integer;
  aText: string;
begin
  number := Trunc(NumberBox1.Value);
  case number of
    1: aText := 'one';
    2: aText := 'Two';
    3: aText := 'Three';
  end;
  if aText <> '' then
    Show(aText)
```

另一个示例是之前复杂`if`语句的扩展，转换为`case`测试中的多个不同条件：

```
case achar of
  '+': aText := 'Plus sign';
  '-': aText := 'Minus sign';
  '*', '/': aText := 'Multiplication or division';
  '0'..'9': aText := 'Number';
  'a'..'z': aText := 'Lowercase character';
  'A'..'Z': aText := 'Uppercase character';
  #12032..#12255: aText := 'Kanji Radical';
else
  aText := 'Other character: ' + achar;
end;
```

**注意** 如前面的代码片段所示，值范围使用与子范围数据类型相同的语法定义。相反，单个分支的多个值由逗号分隔。对于康熙部首部分，我使用数值而不是实际字符，因为IDE编辑器使用的大多数固定大小字体无法正确显示诸如（该组的第一个元素）之类的符号。

包含else部分被认为是良好实践，以指示未定义或意外条件。Object Pascal中的case语句选择一个执行路径，它不会将自身定位在入口点。换句话说，它将执行所选值冒号后的语句或块，并跳转到case之后的下一条语句。

这与C语言（及其某些派生语言）非常不同，后者将switch语句的分支视为入口点，并将执行所有后续语句，除非你特别使用break请求（尽管这是Java和C#在其实现中实际不同的特定场景）。C语言语法如下所示：

```
switch (achar) {
    case '+': Text = "plus sign"; break;
    case '-': Text = "minus sign"; break;
    ...
    default: Text = "unknown"; break;
}
```

## The For Loop

Object Pascal语言具有大多数编程语言的典型重复或循环语句，包括for、while和repeat语句，以及更现代的for-in（或for-each）循环。如果你使用过其他编程语言，这些循环大多会很熟悉，因此我将简要介绍它们（指出与其他语言的关键区别）。

Object Pascal中的for循环严格基于计数器，每次执行循环时计数器可以递增或递减。这是一个用于计算前十个数字之和的for循环简单示例（ForTest演示的一部分）：

```
var Total, I: Integer;
begin
  Total := 0;
  for I := 1 to 10 do
    Total := Total + I;
```





```
Show(Total.ToString);
```

如果你好奇，输出是 55。Pascal 中的 `for` 循环不如其他语言灵活（无法指定不同于 1 的增量），但它简单易懂。作为对比，下面是用 C 语言语法编写的相同 `for` 循环：

```
int total = 0;
for (int i = 1; i <= 10; i++) {
    total = total + i;
}
```

在这些语言中，增量是一个表达式，可用于指定任何类型的序列，这可能会导致像下面这样难以阅读的代码：

```
int total = 0;
for (int i = 10; i > 0; total += i--) {
    ...
}
```

而在 Object Pascal 中，你只能使用单步增量。如果你想测试更复杂的条件，或想提供自定义计数器，则需要使用 `while` 或 `repeat` 语句，而不是 `for` 循环。

单步增量的唯一替代方案是单步递减，即反向 `for` 循环：

```
var
    Total, I: Integer;
begin
    Total := 0;
    for I := 10 downto 1 do
        Total := Total + I;
```

> 注意 反向计数很有用，例如，当你正在遍历并修改基于列表的数据结构时。删除某些元素时，你通常需要逆向遍历，因为使用正向循环可能会影响你正在操作的序列（也就是说，如果你删除列表中的第三个元素，第四个元素就会变成第三个：此时你位于第三个元素，移动到下一个（第四个），但实际上你操作的是原来的第五个元素，跳过了一个）。

在 Object Pascal 中，`for` 循环的计数器不必是数字。它可以是任何序数类型的值，例如字符或枚举类型。这有助于你编写更易读的代码。下面是一个基于 `Char` 类型的 `for` 循环示例：

```
var
aChar: Char;
begin
    for aChar := 'a' to 'z' do
        Show (aChar);
```

这段代码（`ForTest` 程序的一部分）显示英文字母表中的所有字母，每个字母占输出 Memo 控件的一行。

> 注意 我已经展示过类似的演示，但基于整数计数器，作为第 2 章 CharTest 示例的一部分。不过，在那种情况下，字符被连接成了一个输出字符串。

下面是另一个代码片段，展示了基于自定义枚举的 for 循环：

```
type
  TSuit = (Club, Diamond, Heart, Spade);
var
  ASuit: TSuit;
begin
  for ASuit := Club to Spade do
    ...
```

这个遍历数据类型所有元素的最后一个循环，也可以通过以下方式编写，以显式操作类型的每个元素，而不是特别指定第一个和最后一个：

```
for ASuit := Low (TSuit) to High (TSuit) do
```

类似地，遍历数据结构（例如字符串）的所有元素编写 for 循环也很常见。在这种情况下，你可以使用这段代码（也是 ForTest 项目的一部分）：

```
var
  S: string;
  I: Integer;
begin
  S := 'Hello world';
  for I := Low (S) to High (S) do
    Show (S[I]);
```

这段代码容易出错，因为你需要记住如何查询结构的第一个和最后一个元素。这就是为什么在类似场景中，最好使用 for-in 循环，这是下一节将讨论的一种特殊用途的 for 循环。

> 注意 编译器如何处理使用 [] 运算符直接访问字符串，并确定字符串的上下界，在 Object Pascal 中是一个相当复杂的话题。虽然这将在第 6 章中介绍，但上述代码（以及所有其他基于字符串的片段）在所有可能的场景中都可工作。

## for-in 循环

Microsoft 的 Visual Basic 一直有一种专门用于遍历列表或集合中所有元素的循环结构，称为 for each。同样的想法后来被引入 C#，其中 foreach 机制非常开放，基于使用 IEnumerator 接口和标准编码模式，而 Java 使用 for 关键字来表达两种类型的 for 循环。

Object Pascal 的最新版本有一个名为 for-in 的类似循环。在这个 for 循环中，循环作用于数组、列表、字符串或其他类型容器的每个元素。Object Pascal 不需要 IEnumerator 接口，但其内部实现有些相似。

> 注意 有关如何在类中支持 for-in 循环、添加自定义枚举支持的技术细节，请参见第 10 章。

让我们从一个非常简单的容器开始，即字符串，它可以被视为字符集合。我们在上一节末尾已经看到如何使用 for 循环来操作字符串的所有元素。使用基于字符串的以下 for-in 循环可以获得完全相同的效果，其中 ch 变量依次接收字符串的每个元素作为值：

```
var
  S: string;
  Ch: Char;
begin
  S := 'Hello world';
  for ch in S do
    Show(Ch);
```

这段代码片段也是 ForTest 应用程序项目的一部分。与使用传统 for 循环相比，其优势在于你不需要记住字符串的第一个元素是什么，以及如何提取最后一个元素的位置。这个循环更易于编写和维护，且效率相似。

for-in 循环可用于访问多种不同数据结构的元素：

- 字符串中的字符（参见前面的代码片段）
- 集合中的活动值
- 静态或动态数组中的项目，包括二维数组（第 5 章将介绍）
- 具有 GetEnumerator 支持的类引用的对象，包括许多预定义的对象，例如字符串列表中的字符串、各种容器类的元素、窗体拥有的组件等。如何实现这一点将在第 10 章中讨论。

在书的这个阶段，要介绍这些高级用法模式有点困难，所以我将在书中后面再回到这个循环的示例。

> 注意 在某些语言（例如 JavaScript）中，for-in 循环因运行非常缓慢而名声不好。在 Object Pascal 中并非如此，它所需的时间大约与相应的标准 for 循环相同。为了证明这一点，我在 LoopTest 应用程序项目中添加了一些计时代码，它首先创建一个包含 3000 万个元素的字符串，然后使用两种类型的循环扫描它（每次迭代执行一个非常简单的操作）。速度差异约为 10%，经典 for 循环更快（我的 Windows 机器上为 62 毫秒对 68 毫秒）。

## While 和 Repeat 语句

while-do 和 repeat-until 循环背后的思想是反复执行代码块，直到满足给定条件。这两个循环的区别在于条件是在循环开始处还是结束处检查。换句话说，repeat 语句的代码块至少执行一次。

> 注意 大多数其他编程语言只有一种开放循环语句，通常称为 while 循环且表现类似。C 语言语法与 Pascal 语法有相同的两种选项，即 while 和 do-while 循环。不过请注意，它们使用相同的逻辑条件，这与具有反向条件的 repeat-until 循环不同。

通过查看一个简单的代码示例，你可以轻松理解为什么 repeat 循环总是至少执行一次：

```
while (I <= 100) and (J <= 100) do
begin
  // use I and J to compute something...
  I := I + 1;
  J := J + 1;
end;

repeat
  // use I and J to compute something...
  I := I + 1;
  J := J + 1;
until (I > 100) or (J > 100);
```

> 注意 你会注意到，在 while 和 repeat 条件中，我都将“子条件”用括号括起来。在这种情况下这是必要的，因为编译器会在执行比较之前先处理 or（正如我在第 2 章关于运算符的部分中介绍的那样）。

如果 I 或 J 的初始值大于 100，while 循环将被完全跳过，而 repeat 循环内部的语句无论如何都会执行一次。





这两个循环之间的另一个关键区别是，repeat-until 循环具有反向条件。只要条件未满足，就会执行此循环。当条件满足时，循环终止。这与 while-do 循环相反，后者在条件为真时执行。出于这个原因，我在上面的代码中反转了条件，以获得类似的效果。

注意 “反向条件” 正式称为“德·摩根”定律（例如，在维基百科上有描述，网址为 http://en.wikipedia.org/wiki/De_Morgan%27s_laws）。

## 循环示例

要进一步探讨循环的细节，让我们看一个小的实际示例。LoopsTest 程序突出了带固定计数器的循环与带开放计数器的循环之间的区别。第一个带固定计数器的循环，即 for 循环，按顺序显示数字：

```
var
  I: Integer;
begin
  for I := 1 to 20 do
    Show ('Number ' + IntToStr (I));
end;
```

同样可以使用 while 循环实现，内部递增 1（注意在使用当前值后递增该值）。然而，使用 while 循环时，你可以自由设置自定义递增量，例如递增 2：

```
var
  I: Integer;
begin
  I := 1;
  while I <= 20 do
  begin
    Show ('Number ' + IntToStr (I));
    Inc (I, 2)
  end;
end;
```

此代码显示 1 到 19 之间的所有奇数。这些带固定递增量的循环在逻辑上是等价的，并且执行预定义的次数。情况并非总是如此。有些循环的执行更不确定，例如取决于外部条件。

**注意** 编写 while 循环时，必须始终考虑条件永远不会满足的情况。例如，如果你编写上面的循环但忘记递增循环计数器，这将导致无限循环（程序将永久停滞，CPU 占用率为 100%，直到操作系统终止它）。

为了展示一个不太确定的循环示例，我编写了一个仍基于计数器的 while 循环，但该计数器是随机递增的。为此，我使用范围值为 100 调用了 Random 函数。该函数的结果是 0 到 99 之间随机选择的一个数字。随机数系列控制 while 循环执行的次数：

```
var
I: Integer;
begin
  Randomize;
  I := 1;
  while I < 500 do
  begin
    Show ('Random Number: ' + IntToStr (I));
    I := I + Random (100);
  end;
end;
```

如果记得添加对 Randomize 过程的调用，该过程会在每次程序执行时在不同的点重置随机数生成器，那么每次运行程序时，数字都会不同。以下是两次单独执行的输出，并排显示：

| 随机数: 1 | 随机数: 1 |
| 随机数: 40 | 随机数: 47 |
| 随机数: 60 | 随机数: 104 |
| 随机数: 89 | 随机数: 201 |
| 随机数: 146 | 随机数: 223 |
| 随机数: 198 | 随机数: 258 |
| 随机数: 223 | 随机数: 322 |
| 随机数: 251 | 随机数: 349 |
| 随机数: 263 | 随机数: 444 |
| 随机数: 343 | 随机数: 466 |
| 随机数: 349 | |
| 随机数: 366 | |
| 随机数: 366 | |
| 随机数: 443 | |
| 随机数: 489 | |

请注意，生成的数字每次都不同，项目的数量也不同。此 while 循环执行随机次数。如果连续多次执行程序，你会看到输出的行数不同。

### 使用 Break 和 Continue 中断流程

尽管存在差异，每个循环都允许根据某些规则多次执行一段语句。但是，有些场景你可能希望添加一些额外行为。例如，假设你有一个 for 循环，用于查找给定字母的出现情况（此代码是 FlowTest 应用程序项目的一部分）：

```
var
  S: string;
  I: Integer;
  Found: Boolean;
begin
  S := 'Hello world';
  Found := False;
  for I := Low(S) to High(S) do
    if S[I] = 'o' then
      Found := True;
```

最后，你可以检查 found 的值，以查看给定字母是否是字符串的一部分。问题是，即使在找到字符出现后，程序仍会继续重复循环并检查给定字符（对于非常长的字符串来说，这将是一个问题）。

一个经典的替代方案是将其转换为 while 循环，并同时检查两个条件（循环计数器和 Found 的值）：

```
var
  S: string;
  I: Integer;
  Found: Boolean;
begin
  S := 'Hello world';
  Found := False;
  I := Low(S);
  while not Found and (I <= High(S)) do
  begin
    if S[I] = 'o' then
      Found := True;
    Inc (I);
  end;
```

虽然这段代码逻辑清晰且易于阅读，但需要编写更多代码，如果条件变得多样且更复杂，组合所有各种选项会使代码变得非常复杂。

这就是为什么该语言（或者更准确地说，其运行时支持）具有系统过程，允许你更改循环执行的标准流程：

- Break 过程会中断循环，直接跳转到其后的第一条语句，跳过任何进一步的执行
- Continue 过程会跳转到循环测试或计数器递增，继续进行循环的下一次迭代（除非条件不再为真或计数器已达到其最大值）

使用 Break 操作，我们可以按如下方式修改用于匹配字符的原始循环：

```
var
  S: string;
  I: Integer;
  Found: Boolean;
begin
  S := 'Hello world!';
  Found := False;
  for I := Low(S) to High(S) do
    if (S[I]) = 'o' then
      begin
        Found := True;
        Break; // Jumps out of the for loop
      end;
end;
```

两个系统过程，Exit 和 Halt，允许你立即从当前函数或过程返回，或终止程序。我将在下一章介绍 Exit，而基本上没有理由调用 Halt（因此我不会在书中实际讨论它）。

## 这里来了 Goto？绝无此事

实际上，中断流程的内容远不止上述四个系统过程。原始 Pascal 语言的功能之一是臭名昭著的 goto 语句，它允许你为源代码中的任何行附加标签，并从另一个位置跳转到该行。与揭示你希望偏离顺序代码流程原因的条件语句和循环语句不同，goto 语句通常看起来像是不规则的跳跃，并且确实被完全不鼓励。我是否提到过它们在 Object Pascal 中不受支持？没有，我没有提到，我也不会向你展示代码示例。对我来说，goto 已经一去不复返了。

> 还有其他我迄今未涵盖但属于语言定义的语句。其中之一是 with 语句，它专门与记录相关联，因此我将在第 5 章中介绍它。With 是另一个“有争议”的语言特性，但不像 goto 那样被广泛憎恨。

## 04: 过程和函数

Object Pascal 语言（以及 C 语言中的类似功能）强调的另一个重要理念是例程的概念，基本上是一组具有唯一名称的语句，可以多次激活。例程（或函数）通过其名称调用。这样，你就无需反复编写相同的代码，并且程序中多处使用的代码只有一个版本。从这个角度来看，你可以将例程视为基本的代码封装机制。

### 过程和函数

在 Object Pascal 中，例程可以采用两种形式：过程和函数。理论上，过程是你要求计算机执行的操作，函数是返回值的计算。这种差异在于函数具有结果、返回值或类型，而过程没有。C 语



语言语法提供了一种单一机制，即函数，在 C 语言中，过程是一个返回 void（或空）结果的函数。

这两种例程都可以拥有指定数据类型的多个参数。稍后我们将看到，过程和函数也是类方法的基础，在这种情况下，两种形式之间的区别依然存在。事实上，与 C、C++、Java、C# 或 JavaScript 不同，在声明函数或方法时，你需要使用这两个关键字之一。

实际上，即使有两个独立的关键字，函数和过程之间的区别也非常有限；你可以调用一个函数来执行某些工作，然后忽略结果（这可能是一个可选的错误代码或类似的东西），或者你可以调用一个过程，它通过参数之一返回结果（关于引用参数将在本章后面详细介绍）。

以下是使用 Object Pascal 语言语法定义的过程示例，它使用特定的 procedure 关键字，并属于 FunctionTest 项目：

```
procedure Hello;
begin
  Show ('Hello world!');
end;
```

作为比较，以下是使用 C 语言语法编写的相同函数，它没有关键字，即使没有参数也需要括号，并且具有 void 或空返回值以表示无结果：

```
void Hello ()
{
  Show ("Hello world!");
};
```

事实上，在 C 语言语法中，过程和函数没有区别。而在 Pascal 语言语法中，函数有特定的关键字，并且必须有返回值（或返回类型）。

**注意** Object Pascal 与其他语言之间还有一个非常具体的语法差异，即在定义中，函数或过程签名末尾（在 begin 关键字之前）存在分号。

指示函数调用结果有两种方式：将值赋给函数名或使用 Result 关键字：

```
// classic style
function doubleOld (value: Integer) : Integer;
begin
  DoubleOld := value * 2;
end;
```

```
// modern alternative
function Double (Value: Integer) : Integer;
begin
  Result := Value * 2;
end;
```

**注意** 与经典 Pascal 语言语法不同，Object Pascal 实际上有三种方式来指示函数的结果，包括本章“带结果退出”部分讨论的 Exit 机制。

使用 Result 而不是函数名来赋予函数返回值是最常见的语法，并倾向于使代码更易读。使用函数名是经典的 Pascal 记法，现在很少使用。

再次作比较，相同的函数可以使用 C 语言语法编写如下：

```
int double (int value)
{
  return value * 2;
};
```

如果这是定义这些例程的方式，那么调用语法相对简单直接，即输入标识符，后跟括号内的参数。在没有参数的情况下，可以省略空括号（同样，这与基于 C 语法的语言不同）。此代码片段及随后的几个片段属于本章的 FunctionsTest 项目：

```
// call the procedure
hello;
// call the function
X := Double (100);
Y := Double (X);
Show (Y.ToString);
```

这是我介绍的代码封装概念。当你调用 Double 函数时，不需要知道用于实现它的算法。如果你后来发现了一种更好的数字加倍方法，可以轻松更改函数的代码，但调用代码将保持不变（尽管执行它可能会更快）。

同样的原则也可以应用于 Hello 过程：我们可以通过更改此过程的代码来修改程序输出，主程序代码将自动改变其效果。以下是更改过程实现代码的方法：

```
procedure Hello;
begin
  Show ('Hello world, again!');
end;
```

## 前向声明

当你需要使用任何类型的标识符时，编译器必须已经见过它，以知道该标识符指代什么。出于这个原因，你通常在使用任何例程之前提供完整的定义。但是，存在不可能这样做的情况。如果过程 A 调用过程 B，而过程 B 调用过程 A，当你开始编写代码时，你将需要调用一个编译器尚未见过其定义的例程。

在这些情况（以及许多其他情况）中，你可以声明具有特定名称和给定参数的过程或函数的存在，而不提供其实际代码。声明而不定义过程或函数的一种方法是写出其名称和参数（称为函数签名），后跟 forward 关键字：

```
procedure NewHello; forward;
```

稍后，代码应提供过程的完整定义（必须在同一个单元中），但现在可以在完全定义之前调用该过程。以下是一个示例，仅供你了解大致情况：

```
procedure DoubleHello; forward;

procedure NewHello;
begin
  if MessageDlg ('do you want a double message?',
    TMsgDlgType.mtConfirmation,
    [TMsgDlgBtn.mbYes, TMsgDlgBtn.mbNo],
    0) = mresYes then
    DoubleHello
  else
    ShowMessage ('Hello');
end;

procedure DoubleHello;
begin
  NewHello;
  NewHello;
end;
```

**注意** 前一个片段中调用的 MessageDlg 函数是在 FireMonkey 框架中询问用户确认的一种相对简单的方法（VCL 框架中也存在类似的函数）。参数是消息、对话框类型以及要显示的按钮。结果是所选按钮的标识符。

这种方法（也是 FunctionTest 应用程序项目的一部分）允许你编写互递归：DoubleHello 调用 Hello，但 Hello 也可能调用 DoubleHello。换句话说，如果你不断选择“是”按钮，程序将继续显示消息，并且每次选择“是”都会显示两次。在递归代码中，必须有一个终止递归的条件，以避免称为栈溢出的情况。

**注意** 函数调用使用栈来存储参数、返回值、局部变量等。如果函数在无限循环中不断调用自身，用于栈的内存区域（通常是由链接器确定的固定预定义大小）将通过称为栈溢出的错误终止。不用说，流行的开发者支持网站（www.stackoverflow.com）就取名于此编程错误。

虽然在 Object Pascal 中前向过程声明并不常见，但存在一种更常见的类似情况。当你在单元的 interface 部分声明过程或函数时，即使没有 forward 关键字，它也会自动被视为前向声明。实际上，你不能在单元的 interface 部分编写例程的主体。同时，你必须在同一单元中提供每个声明例程的实际实现。

## 递归函数

既然我提到了递归，并举了一个相当特殊的例子（两个过程互相调用），让我也向你展示一个经典的递归函数调用自身的示例。使用递归通常是编写循环的另一种方式。

为了举一个经典的示例，假设你想计算一个数的幂，但缺少相应的函数（当然，运行时库中可用）。你可能还记得数学知识，2 的 3 次方相当于将 2 乘以自身 3 次，即 2*2*2。

在代码中表达这一点的一种方法是编写一个执行 3 次（或指数的值）的 for 循环，并将 2（或基数的值）乘以当前总数，从 1 开始：

```
function PowerL (Base, Exp: Integer): Integer;
var
  I: Integer;
begin
  Result := 1;
  for I := 1 to Exp do
    Result := Result * Base;
end;
```





另一种方法是反复将底数乘以同一个数的幂，指数逐渐递减，直到指数为0，此时结果恒为1。这可以通过反复调用同一个函数来表达，以递归方式：

```
function PowerR (Base, Exp: Integer): Integer;
var
  I: Integer;
begin
  if Exp = 0 then
    Result := 1
  else
    Result := Base * PowerR (Base, Exp - 1);
end;
```

递归版本的程序可能不比基于for循环的版本更快，也不更易读。然而，存在诸如解析代码结构（例如树结构）等场景，其中没有固定数量的元素需要处理，因此编写循环几乎是不可能的，而递归函数可以适应这一角色。

不过，总的来说，递归代码功能强大但往往更复杂。在递归几乎被遗忘的多年之后（与编程早期相比），Haskell、Erlang和Elixir等新的函数式语言大量使用递归，并正在将这一想法重新推向流行。

无论如何，你可以在FunctionTest应用程序项目的代码中找到这两个幂函数。

**注意** 演示中的两个幂函数不处理负指数的情况。在这种情况下，递归版本会无限循环（直到程序遇到物理限制）。此外，使用整数会相对较快地达到最大数据类型大小并导致溢出。我编写这些函数时带有这些固有限制，以尽量保持其代码简单。

## 什么是方法？

我们已经看到，如何在单元的接口部分使用forward关键字编写前置声明。类类型中方法的声明也被视为前置声明。

但方法究竟是什么？方法是一种特殊的函数或过程，与两种数据类型之一（记录或类）相关。在Object Pascal中，每次我们为可视组件处理事件时，都需要定义一个方法，通常是一个过程，但术语method用于表示绑定到类或记录的函数和过程。

以下是自动添加到窗体源代码中的空方法（窗体确实是一个类，我们将在书中后面部分详细探讨）：

```
procedure TForm1.Button1Click(Sender: TObject);
begin
  {here goes your code}
end;
```

## 参数和返回值

当你调用函数或过程时，需要传递正确数量的参数，并确保它们与预期类型匹配。否则，编译器会发出错误消息，类似于将错误类型的值赋给变量时出现的类型不匹配。鉴于之前定义的Double函数（接受一个Integer参数），如果你调用：

```
Double (10.0);
```

编译器将显示错误：

```
[[dcc32 Error] E2010 Incompatible types: 'Integer' and 'Extended'
```

提示 编辑器会在你输入函数或过程名称及左括号后，通过飞行提示建议其参数列表。此功能称为代码参数（Code Parameters），是代码洞察（Code Insight）技术的一部分（在其他IDE中称为IntelliSense）。

存在允许有限类型转换的场景，类似于赋值，但一般来说，你应该尝试使用特定类型的参数（对于引用参数这是强制性的，我们稍后将看到）。

调用函数时，可以传递表达式作为参数，而不是值。表达式会被求值，其结果被赋给参数。在简单情况下，你只需传递变量名。在这种情况下，变量的值会被复制到参数（通常名称不同）中。我强烈建议不要为参数和作为该参数值传递的变量使用相同的名称，因为这可能会非常令人困惑。

最后，请注意，你可以拥有不同版本的函数或过程（一项称为重载的功能），并且可以跳过某些参数以让它们使用预定义值（一项称为默认参数的功能）。这两个函数和过程的关键功能将在本章后面的特定部分详细介绍。

## 带结果退出

我们已经看到，从函数返回结果所使用的语法与C语言（或其他源自它的语言）有很大不同。不仅语法不同，行为也不同。给Result（或函数名）赋值并不会像return语句那样终止函数。

Object Pascal开发者经常利用这一特性，将Result用作临时存储。与其编写：

```
function ComputeValue: Integer;
var
  Value: Integer;
begin
  Value := 0;
  while ... do
  begin
    Inc (Value);
    Result := Value;
  end;
end;
```

你可以省略临时变量，直接使用Result。函数终止时Result的任何值都将是函数返回的值：

```
function ComputeValue: Integer;
begin
  Result := 0;
  while ... do
    Inc (Result);
end;
```

另一方面，存在你希望赋值并立即退出过程的情况，例如在特定的if分支中。如果你需要赋予函数结果并停止当前执行，必须使用两条独立的语句：给Result赋值，然后使用Exit关键字。

如果你还记得上一章FlowTest应用程序项目的代码（在“使用Break和Continue中断流程”部分中介绍过），可以将其重写为函数，将对Break的调用替换为对Exit的调用。我在以下代码片段中做了此更改，该片段属于ParamTest应用程序项目：

```
function CharInString (S: string; Ch: char): Boolean;
var
  I: Integer;
begin
  Result := False;
  for I := Low (S) to High (S) do
    if (S[I]) = Ch then
    begin
      Result := True;
      Exit;
    end;
end;
```

在Object Pascal中，你可以用对`Exit`的特殊调用替换`if`块的两条语句，将函数的返回值传递给它，这类似于C语言的`return`语句。因此，你可以以更紧凑的方式编写上述代码（此外，使用单条语句可以避免`begin`-`end`块）：

```
function CharInString2 (S: string; Ch: char): Boolean;
var
  I: Integer;
begin
  Result := False;
  for I := Low (S) to High (S) do
    if S[I] = Ch then
      Exit (True);
end;
```

> 注意 在Object Pascal中，Exit是一个函数，因此必须将要返回的值用括号括起来；而在C风格语言中，return是编译器关键字，不需要括号。

## 引用参数

在Object Pascal中，过程和函数允许按值传递和按引用传递参数。按值传递参数是默认方式：值被复制到堆栈上，例程使用和操作此数据副本，而不是原始值（如我在“函数参数和返回值”部分中之前所述）。

按引用传递参数意味着，其值不会被复制到例程的形式参数所在的堆栈上。相反，程序在例程代码中也引用原始值。这允许过程或函数更改作为参数传递的变量的实际值。按引用传递参数通过`var`关键字表示。

此技术在大多数编程语言中也可用，因为避免复制通常意味着程序执行速度更快。C语言中不存在此特性（在那里你可以直接使用指针），但它在C++及其他基于C语法的语言中被引入，在那里你使用&（按引用传递）符号。以下是使用`var`关键字按引用传递参数的示例：

```
procedure DoubleTheValue (var value: Integer);
begin
  Value := Value * 2;
end;
```





在这种情况下，参数既用于向过程传递值，也用于向调用代码返回新值。当你写：

```pascal
var
  X: Integer;
begin
  X := 10;
  DoubleTheValue(X);
  Show(X.ToString);
end;
```

X变量的值变为20，因为该函数使用对X原始内存位置的引用，影响其原始值。

与一般参数传递规则相比，向引用参数传递值受到更严格的规则限制，因为你传递的不是值，而是实际变量。你不能将常量值、表达式、函数结果或属性作为引用参数传递。另一条规则是，你不能传递类型略有不同（需要自动转换）的变量。变量的类型和参数的类型必须完全匹配，或者正如编译器错误消息所说：

```
[dcc32 Error] E2033 Types of actual and formal var parameters must be identical
```

例如，如果你写下以下代码，就会收到此错误消息（这也是ParamTest应用程序项目的一部分，但被注释掉了）：

```pascal
var
  C: Cardinal;
begin
  C := 10;
  DoubleTheValue(C);
end;
```

对序数类型和记录类型，按引用传递参数是有意义的（我们将在下一章中看到）。这些类型通常被称为值类型，因为它们默认具有按值传递和按值赋值的语义。

Object Pascal对象和字符串的行为略有不同，我们将在后面详细探讨。对象变量是引用，因此你可以修改作为参数传递的对象的实际数据。这些类型属于另一组，通常称为引用类型。

除了标准参数和引用(var)参数类型外，Object Pascal还有一种非常不寻常的参数说明符，out。out参数没有初始值，仅用于返回值。除了没有初始值外，out参数的行为与var参数相同。

**注意** out参数是为支持Windows组件对象模型（或COM）中的相应概念而引入的。它们在该上下文之外很少使用；一般来说，最好坚持使用更高效（也更易于理解）的var参数。

## 常量参数

作为引用参数的替代方案，你可以使用`const`参数。由于你无法在例程内为常量参数赋予新值，编译器可以优化参数传递。编译器可以选择类似于引用参数（或C++术语中的const引用）的方法，但行为将保持类似于值参数，因为原始值不能被函数修改。

事实上，如果你尝试编译以下代码（在`ParamsTest`项目中可用，但被注释掉），系统将发出错误：

```pascal
function DoubleTheValue(const Value: Integer): Integer;
begin
  Value := Value * 2; // compiler error
  Result := Value;
end;
```

你将看到的错误消息可能不够直观，因为它说：

> [dcc32 Error] E2064 左侧无法赋值

常量参数对于字符串非常常见，因为在这种情况下，编译器可以禁用引用计数机制以获得轻微优化。对于使用ARC（自动引用计数）的Object Pascal版本，传递常量对象也是如此。本书后面将详细介绍这些话题：无论如何，这里值得提及它们，因为这些优化是使用常量参数的最常见原因，而该功能对序数类型和标量类型来说意义有限。

## 函数重载

有时你可能希望拥有两个非常相似的函数，但具有不同的参数和不同的实现。传统上，你必须为每个函数想出略有不同的名称，而现代编程语言允许你用多个定义`overload`一个符号。

重载的想法很简单：编译器允许你使用相同的名称定义两个或多个函数或过程，前提是参数不同。事实上，通过检查参数，编译器可以确定你想要调用哪个版本的函数。

考虑从运行时库的System.Math单元中提取的这一系列函数：

```pascal
function Min(A, B: Integer): Integer; overload;
function Min(A, B: Int64): Int64; overload;
function Min(A, B: Single): Single; overload;
function Min(A, B: Double): Double; overload;
function Min(A, B: Extended): Extended; overload;
```

当你调用Min(10, 20)时，编译器确定你正在调用该组中的第一个函数，因此返回值也将是Integer。

### 重载的两条基本规则：

- 每个重载函数（或过程）的版本后面都必须跟随overload关键字（包括第一个）。
- 在重载函数之间，参数的数量或类型必须不同。参数名称不予考虑，因为它们在调用时未指示。此外，返回类型不能用于区分两个重载函数。

**注意** 有一条规则的例外：你不能根据返回值区分函数，但这不适用于隐式和显式转换运算符，将在第5章中介绍。

以下是我添加到overloadTest示例（一个演示重载和默认参数的应用程序）中的ShowMsg过程的三个重载版本：

```pascal
procedure ShowMsg(str: string); overload;
begin
  Show('Message: ' + str);
end;

procedure ShowMsg(FormatStr: string;
  Params: array of const); overload;
begin
  Show('Message: ' + Format(FormatStr, Params));
end;

procedure ShowMsg(I: Integer; Str: string); overload;
begin
  Show(I.ToString + ' ' + Str);
end;
```

这三个函数以不同方式可选地格式化字符串后，显示带有字符串的消息框。以下是程序的三个调用：

```pascal
ShowMsg('Hello');
ShowMsg('Total = %d.', [100]);
ShowMsg(10, 'MBytes');
```

这是它的效果：

```
Message: Hello
Message: Total = 100.
Message: 10 MBytes
```

**提示** IDE的代码参数技术与重载过程和函数配合得非常好。在例程名称后键入左括号时，将列出所有可用的替代方案。在输入参数时，代码洞察技术使用其类型来确定哪些替代方案仍然可用。

如果你尝试用与任何可用重载版本都不匹配的参数调用函数会怎样？当然，你会收到一条错误消息。假设你想调用：

```pascal
ShowMsg(10.0, 'Hello');
```

在这种情况下，你将看到一个非常具体的错误：

```
[dcc32 Error] E2250 There is no overloaded version of 'ShowMsg' that can be called with these arguments
```

每个重载例程的版本都必须正确标记这一事实意味着，你不能重载同一单元中未标记overload关键字的现有例程。

当你尝试时，你会收到以下错误消息：

```
Previous declaration of '<name>' was not marked with the 'overload' directive.
```

但是，你可以创建一个与在不同单元中声明的同名例程，因为单元充当命名空间。在这种情况下，你不是用新版本重载函数，而是用新版本替换函数，隐藏原始例程（可以使用单元名称前缀引用）。这就是为什么编译器无法根据参数选择版本，而是会尝试匹配它看到的唯一版本，如果参数类型不匹配，则会发出错误。

### 重载和歧义调用

当你调用重载函数时，编译器通常会找到匹配项并正确工作，或者如果没有任何重载版本具有正确的参数，则会发出错误（正如我们刚才看到的那样）。





但是还有一种第三种场景：鉴于编译器可以对函数的参数进行一些类型转换，对于单个调用可能存在不同的可能转换。当编译器找到可以调用的多个函数版本，并且没有一个是完美的类型匹配（否则会被选中）时，它会发出一条错误消息，指示函数调用是歧义的。

这不是一种常见的场景，我不得不构建一个相当不合理的示例来向你展示它，但值得考虑这种情况（因为它在现实世界中偶尔确实会发生）。

假设你决定实现两个重载函数来添加整数和浮点数：

```
function Add (N: Integer; S: Single): Single; overload;
begin
  Result := N + S;
end;

function Add (S: Single; N: Integer): Single; overload;
begin
  Result := N + S;
end;
```

这些函数位于 overloadTest 应用程序项目中。现在你可以以任何顺序传递两个参数来调用它们：

```
Show (Add (10, 10.0).ToString);
Show (Add (10.0, 10).ToString);
```

然而事实是，一般来说，当存在转换时，函数可以接受不同类型的参数，例如当函数期望浮点类型参数时接受整数。那么如果你调用：

```
Show (Add (10, 10).ToString);
```

编译器可以调用重载函数的第一个版本，但也可以调用第二个版本。由于不知道你要求什么（并且不知道调用哪个函数是否会产生相同的效果），它会发出一个错误：

```
[dcc32 Error] E2251 Ambiguous overloaded call to 'Add'
  Related method: function Add(Integer; Single): Single;
  Related method: function Add(Single; Integer): Single;
```

> **提示** 在 IDE 的错误窗格中，你会看到一条带有上述第一行的错误消息，以及旁边的一个加号，你可以展开它以查看接下来的两行，其中包含编译器认为歧义的重载函数的详细信息。

如果这是一个现实世界的场景，并且你需要进行调用，可以添加手动类型转换调用来解决问题，并向编译器指示你想要调用哪个版本的函数：

```
Show (Add (10, 10.ToSingle).ToString);
```

## 默认参数

与重载相关的另一个功能是，可以为函数的一些参数提供默认值，以便你可以带或不带这些参数调用函数。如果调用中缺少参数，它将采用默认值。

让我展示一个示例（仍然是 overloadTest 应用程序项目的一部分）。我们可以定义以下 Show 调用的封装，提供两个默认参数：

```
procedure NewMessage (Msg: string;
  Caption: string = 'Message';
  Separator: string = ' : ');
begin
  Show (Caption + Separator + Msg);
end;
```

有了这个定义，我们可以用以下每种方式调用该过程：

```
NewMessage ('Something wrong here!');
NewMessage ('Something wrong here!', 'Attention');
NewMessage ('Hello', 'Message', '---');
```

这是输出：

```
Message: Something wrong here!
Attention: Something wrong here!
Message---Hello
```

请注意，编译器不会生成任何特殊代码来支持默认参数；它也不会创建函数或过程的多个（重载）副本。缺少的参数只是由编译器添加到调用代码中。有一个重要的限制影响默认参数的使用：你不能“跳过”参数。例如，在省略第二个参数后，你不能将第三个参数传递给函数。

关于带有默认参数的函数和过程（以及方法）的定义和调用，还有几条其他规则：

- 在调用中，你只能从最后一个参数开始省略参数。换句话说，如果你省略了一个参数，也必须省略后面的参数。
- 在定义中，带有默认值的参数必须位于参数列表的末尾。
- 默认值必须是常量。显然，这限制了你可以与默认参数一起使用的类型。例如，动态数组或接口类型不能有除了 nil 以外的默认参数；记录根本不能使用。
- 带有默认值的参数必须按值或作为 const 传递。引用（var）参数不能有默认值。

同时使用默认参数和重载更可能导致让编译器困惑的情况，从而引发歧义调用错误，如前一节所述。例如，如果我在前一个示例中添加以下 NewMessage 过程的新版本：

```
procedure NewMessage (Str: string; I: Integer = 0); overload;
begin
  Show (Str + ':' + IntToStr (I))
end;
```

然后编译器不会抱怨，因为这是一个合法的定义。但是，调用：

```
NewMessage ('Hello');
```

会被编译器标记为：

```
[dcc32 Error] E2251 Ambiguous overloaded call to 'NewMessage'
  Related method: procedure NewMessage(string; string);
  Related method: procedure NewMessage(string; Integer);
```

请注意，此错误出现在新的重载定义之前编译正确的代码行中。实际上，我们无法用一个字符串参数调用 NewMessage 过程，因为编译器不知道我们是想调用只有字符串参数的版本，还是带有字符串参数和带默认值的整数参数的版本。当它有类似的疑虑时，编译器会停止并要求程序员更清楚地说明他的或她的意图。

## 内联

内联 Object Pascal 函数和方法是一种低级语言特性，可以带来显著的优化。一般来说，当你调用方法时，编译器会生成一些代码，让你的程序跳转到新的执行点。这涉及设置堆栈帧并执行一些额外操作，可能需要十几条机器指令。然而，你执行的方法可能非常短，甚至可能只是一个简单设置或返回某个私有字段的访问方法。在这种情况下，将实际代码复制到调用位置非常有意义，从而避免堆栈帧设置和其他一切。通过消除这种开销，你的程序将运行得更快，特别是当调用发生在执行成千上万次的紧密循环中时。

对于某些非常小的函数，生成的代码可能甚至更小，因为原地粘贴的代码可能比函数调用所需的代码更小。但是，请注意，如果将一个较长的函数内联，并且该函数在程序的许多不同位置被调用，你可能会遇到函数代码膨胀，即可执行文件大小不必要的增加。

在 Object Pascal 中，你可以使用 `inline` 指令要求编译器内联函数（或方法），该指令放置在函数（或方法）声明之后。在定义中不需要重复此指令。请始终记住，`inline` 指令只是对编译器的一个提示，编译器可以决定该函数不适合内联并跳过你的请求（不会以任何方式警告你）。编译器在分析调用代码并取决于调用位置的 `$INLINE` 指令状态后，也可能内联函数的一些调用，但不一定是所有调用。该指令可以有三个不同的值（请注意，此功能与优化编译器开关无关）：

- 使用 `{$INLINE OFF}` 可以禁止在程序、程序的一部分或特定调用位置中进行内联，无论被调用函数中是否存在 `inline` 指令。
- 使用默认值 `{$INLINE ON}`，内联功能对标记为 `inline` 指令的函数启用。
- 使用 `{$INLINE AUTO}`，编译器通常会内联你用指令标记的函数，并自动内联非常短的函数。请注意，因为该指令可能导致代码膨胀。

Object Pascal 运行时库中有许多函数已被标记为内联候选项。例如，System.Math 单元的 Max 函数具有如下定义：

```
function Max(const A, B: Integer): Integer;
overload; inline;
```

为了测试内联此函数的实际效果，我在 InliningTest 应用程序项目中编写了以下循环：

```
var
  sw: TStopwatch;
  I, J: Integer;
begin
  J := 0;
  sw := TStopwatch.StartNew;
```



```pascal
for I := 0 to LoopCount do
  J := Max (I, J);
sw.Stop;
Show ('Max ' + I.ToString +
  ' [' + sw.ElapsedMilliseconds.ToString + '] ');
```

在这段代码中，System.Diagnostics 单元的 TStopwatch 记录是一种结构，用于跟踪 Start（或 StartNew）和 Stop 调用之间经过的时间（或系统滴答数）。

窗体上有两个按钮，都调用这段完全相同的代码，但其中一个按钮在调用点禁用了内联。请注意，你需要使用 Release 配置编译才能看到任何差异（因为内联是一种 Release 优化）。在两千万次迭代（即 LoopCount 常量的值）下，我在我的电脑上得到以下结果：

```
// on Windows (running in a VM)
Max on 200000000 [17]
Max off 20000000 [45]

// on Android (on device)
Max on 200000000 [280]
Max off 20000000 [376]
```

如何解读这些数据？在 Windows 上，内联使执行速度提升了一倍多，而在 Android 上，它使程序快了约 35%。然而，在设备上程序运行要慢得多（慢一个数量级），因此虽然在 Windows 上我们节省了 30 毫秒，但在我的 Android 设备上，这项优化节省了约 100 毫秒。

同一个程序对 Length 函数进行了第二次类似的测试，Length 函数是一种编译器魔法函数，专门修改过以支持内联。同样，内联版本在 Windows 和 Android 上都快得显著：

```
// on Windows (running in a VM)
Length inlined 260000013 [11]
Length not inlined 260000013 [40]

// on Android (on device)
Length inlined 260000013 [401]
Length not inlined 260000013 [474]
```

这是第二个测试循环使用的代码：

```pascal
var
  sw: TStopwatch;
  I, J: Integer;
  sample: string;
begin
  J := 0;
  sample := 'sample string';
  sw := TStopwatch.StartNew;
for I := 0 to LoopCount do
  Inc (J, Length(sample));
  sw.Stop;
  Show ('Length not inlined' + IntToStr (J) +
    ' ' + IntToStr (sw.ElapsedMilliseconds) + ' ');
end;
```

Object Pascal 编译器并未定义可内联函数的大小明确限制，也未列出会阻止内联的特定结构（如 for 或 while 循环、条件语句）清单。然而，由于内联大型函数优势甚微，却可能带来一些实际缺点（例如代码膨胀），因此你应当避免这样做。

一种限制是，方法或函数不能引用在单元实现部分中定义的标识符（如类型、全局变量或函数），因为它们在调用位置不可访问。不过，如果你调用的是一个恰好也被内联的局部函数，编译器会接受你对该例程进行内联的请求。

一个缺点是，内联需要更频繁地重新编译单元，因为当你修改一个内联函数时，每个调用点的代码也都需要重新编译。在单元内部，你可以在调用内联函数之前编写其代码，但最好将它们放在实现部分的开头。

**注意** Object Pascal 使用单遍编译器，因此它无法粘贴尚未编译的函数的代码。

在不同单元之间，你需要显式地将包含内联函数的其他单元添加到 uses 语句中，即使你不直接调用那些方法。假设你的单元 A 调用单元 B 中定义的一个内联函数。如果该函数又调用单元 C 中的另一个内联函数，你的单元 A 也需要引用 C。否则，你会看到编译器警告，指出由于缺少单元引用，该调用未被内联。相关的影响是，当存在循环单元引用（通过其实现部分）时，函数永远不会被内联。

## 函数的高级特性

如果我迄今所涵盖的内容包括与函数相关的核心特性，那么还有几个值得探索的高级功能。不过，如果你在软件开发方面真的是个新手，可能现在想跳过本章剩余部分，直接进入下一章。

### Object Pascal 调用约定

每当你的代码调用函数时，双方需要就参数从调用方传递到被调方的实际方式达成一致，这称为调用约定。通常，函数调用是通过栈内存区域传递参数（并期望返回值）来进行的。然而，参数和返回值放置在栈上的顺序会因编程语言和平台而异，大多数语言都能使用多种不同的调用约定。

很久以前，Delphi 的 32 位版本引入了一种新的参数传递方式，称为“fastcall”：只要可能，最多三个参数可以通过 CPU 寄存器传递，从而使函数调用快得多。Object Pascal 默认使用这种快速调用约定，尽管也可以通过使用 register 关键字来请求。

问题是，这是默认约定，使用它的函数与外部库（如 Win32 中的 Windows API 函数）不兼容。Win32 API 的函数必须使用 stdcall（标准调用）调用约定来声明，这是 Win16 API 的原始 Pascal 调用约定与 C 语言的 cdecl 调用约定的混合体。Object Pascal 支持所有这些调用约定，但除非你需要调用用不同语言编写的库（如系统库），否则你很少会使用不同于默认值的约定。

你需要偏离默认快速调用约定的典型情况是，当你需要调用平台的原生 API 时，这取决于操作系统，需要不同的调用约定。即使是 Win64 也与 Win32 使用不同的模型，因此 Object Pascal 支持许多不同的选项，这里不再详细说明。相反，移动操作系统倾向于公开类，而不是原生函数，尽管即使在那种场景下，也必须考虑遵守给定调用约定的问题。

### 过程类型

Object Pascal 的另一个独特特性是存在过程类型。这确实是一个高级语言主题，只有少数程序员会经常使用。不过，由于我们将在后续章节中讨论相关主题（具体来说，是方法指针，这是环境用于定义事件处理程序的一种技术，以及匿名方法），因此值得在这里快速了解一下。

在 Object Pascal 中（但在更传统的 Pascal 语言中不存在），有过程类型的概念（类似于 C 语言中的函数指针概念——C# 和 Java 等语言已放弃这种概念，因为它与全局函数相关联）。

过程类型的声明指示参数列表，以及在函数的情况下，返回类型。例如，你可以使用以下代码声明一个新的过程类型，其中包含按引用传递的 Integer 参数：

```pascal
type
  TIntProc = procedure (var Num: Integer);
```

这种过程类型与任何具有完全相同参数（或使用 C 术语说，相同的函数签名）的例程兼容。以下是一个兼容例程的示例：

```pascal
procedure DoubleTheValue (var value: Integer);
begin
  Value := value * 2;
end;
```

过程类型可用于两种不同的目的：你可以声明过程类型的变量，或者将过程类型（即函数指针）作为参数传递给另一个例程。鉴于前面的类型和过程声明，你可以编写以下代码：

```pascal
var
  IP: TIntProc;
  X: Integer;
begin
  IP := DoubleTheValue;
  X := 5;
  IP (X);
end;
```

这段代码与以下更短的版本效果相同：

```pascal
var
  X: Integer;
begin
  X := 5;
  DoubleTheValue (X);
end;
```

第一个版本显然更复杂，那么我们为什么以及何时应该使用它？有些情况下，能够决定调用哪个函数并稍后实际调用它会非常强大。可以构建一个复杂的示例来展示这一点



方法。不过，我更愿意让你探索一个名为 ProcType 的相当简单的应用程序项目。

本示例基于两个过程。一个过程用于将参数值加倍，就像我之前展示的那样。第二个过程用于将参数值加三倍，因此名为 TripleTheValue：

```
procedure TripleTheValue (var Value: Integer);
begin
  Value := Value * 3;
end;
```

与直接调用这些函数不同，其中一个被保存在过程类型变量中。当用户选择复选框时会修改该变量，并在用户单击按钮时以这种通用方式调用当前过程。程序使用两个已初始化的全局变量（要调用的过程和当前值），以便这些值随时间保留。这是完整的代码，除了上面已显示的实际过程定义外：

```
var
  IntProc: TIntProc = DoubleTheValue;
  Value: Integer = 1;
procedure TForm1.CheckBox1Change(Sender: TObject);
begin
  if CheckBox1.IsChecked then
    IntProc := TripleTheValue
  else
    IntProc := DoubleTheValue;
end;
procedure TForm1.Button1Click(Sender: TObject);
begin
  IntProc (Value);
  Show (Value.ToString);
end;
```

当用户更改复选框状态时，随后的所有按钮单击都将调用活动函数。因此，如果你按两次按钮，更改选择，然后再按两次按钮，你将先对当前值加倍两次，然后加三倍两次，产生以下输出：

- 2
- 4
- 12
- 36

过程类型的另一个实际用例是当你需要将函数传递给类似 Windows 的操作系统时（在那里它们通常被称为“回调函数”）。正如本节开头所述，除了过程类型，Object Pascal 开发者还使用方法指针（在第 10 章中介绍）和匿名方法（在第 15 章中介绍）。

> **note** 获得后期绑定函数调用（即可在运行时更改的函数调用）最常见的面向对象机制是使用虚方法。虽然虚方法在 Object Pascal 中非常常见，但过程类型很少使用。不过，技术基础在某种程度上是相似的。虚函数和多态在第 8 章中介绍。

## 外部函数声明

系统编程中另一个重要元素是外部声明。外部声明最初用于将代码链接到用汇编语言编写的外部函数，后来在 Windows 编程中变得普遍，用于从 DLL（动态链接库）中调用函数。外部函数声明意味着能够调用编译器或链接器无法完全访问的函数，但需要能够加载外部动态库并调用其中的一个函数。

> **note** 只要你在 Object Pascal 代码中为特定平台调用 API，就失除了为其他任何平台重新编译应用程序的能力。例外情况是，如果调用被特定于平台的 $IFDEF 编译器指令包围。

例如，以下是如何从 Object Pascal 应用程序调用 Windows API 函数。如果你打开 winapi.windows 单元，你会找到许多类似的函数声明和定义：

```
// forward declaration
function GetUserName(lpBuffer: LPWSTR;
var nSize: DWORD): BOOL; stdcall;

// external declaration (instead of actual code)
function GetUserName; external advapi32
name 'GetUserNameW';
```

你很少需要编写像刚才所示的声明，因为它们已经在 winapi.windows 单元和许多其他系统单元中列出。你可能需要编写这种外部声明代码的唯一原因是调用自定义 DLL 中的函数，或者调用平台 API 中未翻译的 Windows 函数。

此声明意味着函数 GetUserName 的代码存储在 advapi32 动态库中（advapi32 是与 DLL 全名 'advapi32.dll' 关联的常量），名为 GetUserNameW，因为此 API 函数既有 ASCII 版本也有 WideString 版本。事实上，在外部声明内部，我们可以

## 延迟加载 DLL 函数

在 Windows 操作系统中，有两种方式可以调用 Windows SDK（或任何其他 DLL）的 API 函数：你可以让应用程序加载器解析所有对外部函数的引用，也可以编写特定代码来查找函数并在可用时执行它。

前者更容易编写（如我们在上一节中所见）：你只需要外部函数声明。但是，如果你想调用的库甚至只是其中一个函数在所有 Windows 版本中都不可用，你的程序将无法在不提供该函数的操作系统版本上启动。

动态加载允许更大的灵活性，但意味着需要手动加载库，使用 GetProcAddress API 查找你想调用的函数，并在将指针强制转换为适当类型后调用它。这种代码相当繁琐且容易出错。

这就是为什么 Object Pascal 编译器和链接器针对 Windows 操作系统级别现已提供且已被某些 C++ 编译器使用的功能（即在调用函数时才延迟加载函数）提供特定支持是件好事。此声明的目的不是避免 DLL 的隐式加载（这无论如何都会发生），而是允许延迟绑定 DLL 中的特定函数。

基本上，你以与经典 DLL 函数执行非常相似的方式编写代码，但函数地址是在首次调用函数时解析，而不是在加载时解析。这意味着如果函数不可用，你会得到运行时异常 EExternalException。但是，你通常可以验证操作系统的当前版本或你正在调用的特定库的版本，并提前决定是否要进行调用。

> **note** 如果你想要比异常更具体且在全局级别更易于处理的东西，你可以钩入延迟加载调用的错误机制，如 Allen Bauer 在其博客文章中所述：http://blogs.embarcadero.com/abauer/2009/08/29/38896

从 Object Pascal 语言角度来看，唯一的区别在于外部函数的声明。与编写：

```
function MessageBox;
external user32 name 'MessageBoxW';
```

你现在可以编写（同样来自 Windows 单元中的实际示例）：

```
function WindowFromPhysicalPoint;
  external
  user32
  name 'windowFromPhysicalPoint' delayed;
```

在运行时，考虑到该 API 首次添加到 Windows Vista（即 Windows 6.0），你可能希望编写如下代码：

```
if CheckWin32Version (6, 0) then
begin
  hWnd := WindowFromPhysicalPoint (aPoint);
```

这比没有延迟加载时为了在旧版 Windows 上运行同一程序所需编写的代码少得多，少得多。

另一个值得注意的观察是，在构建自己的 DLL 并在 Object Pascal 中调用它们时，你可以使用相同的机制，提供一个可绑定到同一 DLL 多个版本的单一可执行文件，只要你对新函数使用延迟加载即可。

同样，这主要与 Windows 编程相关，并不真正适用于其他操作系统，因为那些操作系统将类和更高级别的抽象作为核心，而不是像 Windows API 今天仍然做的那样使用纯 C 语言函数。不过，鉴于外部声明和延迟加载等功能在技术上属于编译器和语言的一部分，我认为在本章中提及它们是值得的。

## 05：数组和记录

当我在第 2 章中介绍数据类型时，我提到在 Object Pascal 中既有内置数据类型也有类型构造函数。类型构造函数的一个简单示例是枚举类型，已在该章中介绍。

类型定义的真正威力来自更高级的机制，例如数组、记录和类。在本章中，我将介绍前两者，它们本质上可以追溯到 Pascal 的早期定义，但多年来已发生了巨大变化（并变得非常强大），以至于与同名的祖先类型构造函数几乎没有相似之处。

在本章末尾，我还将简要介绍一些高级 Object Pascal 数据类型，例如指针。然而，自定义数据类型的真正威力将在第 7 章中揭晓，届时我们将开始探讨类和面向对象编程。





## 数组数据类型

数组类型定义了具有特定元素类型的列表。这些列表可以具有固定数量的元素（静态数组）或可变数量的元素（动态数组）。你通常使用方括号内的索引来访问数组的一个元素。方括号也用于指定固定大小数组的值的数量。

Object Pascal 语言支持不同的数组类型，从传统的静态数组到动态数组。推荐使用动态数组，特别是在编译器的移动版本中。我将先介绍静态数组，随后重点介绍动态数组。

## 静态数组

传统 Pascal 语言数组是使用静态或固定大小定义的。以下代码片段是一个示例，它定义了一个包含 24 个整数的列表，表示一天 24 小时的温度：

```
type TDayTemperatures = array[1..24] of Integer;
```

在这个经典的数组定义中，你可以在方括号内使用子范围类型，实际上使用两个序数类型的常量来定义一个新的特定子范围类型。这个子范围指示数组的有效索引。由于你同时指定了数组的上界和下界，索引不需要从零开始，如 C、C++、Java 和大多数其他语言中那样（尽管在 Object Pascal 中，从零开始的数组也很常见）。还要注意，Object Pascal 中静态数组的索引可以是数字，也可以是其他序数类型，如字符、枚举类型等。不过，非整数索引非常罕见。

> **注意** 有些语言（如 JavaScript）大量使用关联数组。Object Pascal 数组仅限于序数索引，因此你不能直接使用字符串作为索引。RTL 中提供了现成的数据结构，实现了字典和其他类似数据结构，提供此类功能。我将在本书第三部分关于泛型的章节中介绍它们。

由于数组索引基于子范围，编译器可以检查其范围。无效的常量子范围会导致编译时错误；而在运行时使用超出范围的索引会导致运行时错误，但前提是启用了相应的编译器选项。

> **注意** 这是 IDE 项目选项对话框的编译页面中运行时错误组的范围检查选项。我已在第 2 章的“子范围类型”部分中提及此选项。

使用上述数组定义，你可以按如下方式设置 TDayTemperatures 类型的 DayTemp1 变量的值（如我在 ArraysTest 应用程序项目中所做，以下代码片段摘自该项目）：

```
type
  TDayTemperatures = array[1..24] of Integer;
var
  DayTemp1: TDayTemperatures;
begin
  DayTemp1[1] := 54;
  DayTemp1[2] := 52;
  ...
  DayTemp1[24] := 66;
  // The following line causes:
  // E1012 Constant expression violates subrange bounds
  // DayTemp1[25] := 67;
```

操作数组的标准方法（鉴于其性质）是使用 for 循环。以下是一个用于显示一天所有温度的循环示例：

```
var
  I: Integer;
begin
  for I := 1 to 24 do
    Show(I.ToString + ': ' + DayTemp1[I].ToString);
```

虽然这段代码有效，但将数组边界（1 和 24）硬编码远非理想，因为数组定义本身可能会随时间而改变，你可能希望改用动态数组。

## 数组大小和边界

使用数组时，你始终可以使用标准的 Low 和 High 函数来测试其边界，这两个函数分别返回下界和上界。在操作数组时强烈建议使用 Low 和 High，尤其是在循环中，因为这使代码独立于数组的当前范围（该范围可能从 0 到数组长度减 1，可能从 1 开始并达到数组长度，或具有任何其他子范围定义）。如果你后来更改了数组索引的声明范围，使用 Low 和 High 的代码仍然有效。如果你编写了一个硬编码数组范围的循环，当数组大小改变时，你将不得不更新循环代码。Low 和 High 使你的代码更易于维护且更可靠。

> **注意** 顺便说一句，在静态数组中使用 Low 和 High 没有运行时开销。它们在编译时被解析为常量表达式，而不是实际的函数调用。这种表达式和函数调用的编译时解析也发生在许多其他系统函数中。

另一个相关函数是 Length，它返回数组的元素数量。我将这三个函数结合在以下代码中，该代码计算并显示一天的平均温度：

```
var
  I: Integer;
  Total: Integer;
begin
  Total := 0;
  for I := Low(DayTemp1) to High(DayTemp1) do
    Inc(Total, DayTemp1[I]);
  Show((Total / Length(DayTemp1)).ToString);
```

这段代码也是 ArraysTest 应用程序项目的一部分。

## 多维静态数组

数组可以有多个维度，表示矩阵或立方体，而不是列表。以下是两个示例定义：

```
type
  TAllMonthTemps = array[1..24, 1..31] of Integer;
  TAllYearTemps = array[1..24, 1..31, 1..12] of Integer;
```

你可以按如下方式访问元素：

```
var
  AllMonth1: TAllMonthTemps;
  AllYear1: TAllYearTemps;
begin
  AllMonth1[13, 30] := 55; // hour, day
  AllYear1[13, 30, 8] := 55; // hour, day, month
```

> **注意** 静态数组会立即占用大量内存（如上例中在栈上），这应当避免。AllYear1 变量需要 8,928 个整数，每个占用 4 字节，即近 35KB。在全局内存或栈上分配如此大的块（如演示代码中）确实是个错误。相反，动态数组使用堆内存，并在内存分配和管理方面提供了更大的灵活性。

鉴于这两个数组类型是基于相同的核心类型构建的，你最好使用前面的数据类型来声明它们，如以下代码所示：

```
type
  TMonthTemps = array[1..31] of TDayTemperatures;
  TYearTemps = array[1..12] of TMonthTemps;
```

此声明颠倒了上述索引的顺序，但它也允许在变量之间分配整个块。让我们看看如何分配单个值：

```
Month1[30][14] := 44;
Month1[30, 13] := 55; // day, hour
Year1[8, 30, 13] := 55; // month, day, hour
```

理论上，你应该使用第一行，选择一个数组的数组，然后选择结果数组的一个元素。但是，方括号内带有两个索引的版本也是允许的。或者在“立方体”示例中使用三个索引。

使用中间类型的重要性在于，数组只有在引用完全相同的类型名称（即完全相同的类型定义）时才是类型兼容的，而不是当它们的类型定义碰巧引用相同的实现时。这种类型兼容性规则适用于 Object Pascal 中的所有类型，只有少数特定例外。

例如，以下语句将一个月的温度复制到一年的第三个月：

```
Year[3] := Month1;
```

相反，基于独立数组定义（这些定义不兼容）的类似语句：

```
AllYear1[3] := AllMonth1;
```

会导致以下错误：

```
Error: Incompatible types: 'array[1..31] of array[1..12] of Integer'
and 'TAllMonthTemps'
```

正如我所提到的，静态数组存在内存管理问题，特别是当你想将它们作为参数传递或仅分配大数组的一部分时。此外，你无法在数组变量的生命周期内调整其大小。这就是为什么更倾向于使用动态数组，即使它们需要一些额外的管理，例如关于内存分配。

## 动态数组

在传统 Pascal 语言中，数组具有固定大小，你在声明数据类型时指定数组的元素数量。Object Pascal 还支持动态数组的直接和原生实现。

> **注意** 这里的“动态数组的直接实现”是指与使用指针和动态内存分配来获得类似效果（代码非常复杂且容易出错）相对。

动态数组是动态分配的并且是引用计数的（这使得参数传递快得多，因为只传递引用，而不是完整数组的副本）。当你使用完毕后，可以通过将变量设置为 nil 或将其长度设置为零来清除数组，但由于在大多数情况下它们是引用计数的，编译器会自动为你释放内存。

使用动态数组时，你声明一个不指定元素数量的数组类型，然后使用 SetLength 过程以给定大小分配它：

```
var
  Array1: array of Integer;
begin
  // this would cause a runtime Range Check error
  // Array1[1] := 100;
  SetLength(Array1, 10);
  Array1[1] := 100; // this is OK
```

在分配长度（在堆上分配所需内存）之前，你不能使用数组。如果这样做，你将看到范围检查错误（如果相应的编译器选项处于活动状态）或访问违规（在 Windows 上）或其他平台上的类似内存访问错误。SetLength 调用将所有值设置为零。初始化代码使你可以立即开始读取和写入数组的值，而无需担心内存错误（除非你违反数组边界）。

如果你确实需要显式分配内存，则不需要直接释放它。在上面的代码片段中，当代码终止且 Array1 变量超出作用域时，编译器会自动释放其内存（在此例中为已分配的十个整数）。因此，虽然你可以将动态数组变量赋值为 nil 或调用 SetLength 并传入 0 值，但这通常不是必需的（也很少这样做）。

请注意，SetLength 过程也可用于调整数组大小，而不会丢失其当前内容（如果你在扩展它），但如果你在缩小它，则会丢失一些元素。与初始的 SetLength 调用一样，你只需指示数组的元素数量，动态数组的索引始终从 0 开始，直到元素数量减 1。换句话说，动态数组不支持 sup-



支持经典静态 Pascal 数组的两个特性，即非零下界和非整数索引。同时，它们更贴合大多数基于 C 语法的语言中数组的工作方式。

与静态数组一样，要了解动态数组的当前大小，可以使用 Length、High 和 Low 函数。但是，对于动态数组，Low 始终返回 0，High 始终返回长度减一。这意味着对于空数组，High 返回 –1（仔细想一下，这是一个奇怪的值，因为它比 Low 返回的值还要低）。

因此，举个例子，在 dynArray 应用程序项目中，我使用可适应的循环填充并提取了动态数组中的信息。这是类型和变量定义：

```
type
  TIntegersArray = array of Integer;
var
  IntArray1: TIntegersArray;
```

数组被分配并用与索引匹配的值填充，使用以下循环：

```
var
  I: Integer;
begin
  SetLength(IntArray1, 20);
  for I := Low(IntArray1) to High(IntArray1) do
    IntArray1[I] := I;
end;
```

第二个按钮的代码既可以显示每个值，又可以计算平均值，与前一个示例类似，但只在一个循环中完成：

```
var
  I: Integer;
  total: Integer;
begin
  Total := 0;
  for I := Low(IntArray1) to High(IntArray1) do
  begin
    Inc(Total, IntArray1[I]);
    Show(I.ToString + ':' + IntArray1[I].ToString);
  end;
  Show('Average: ' + (Total / Length(IntArray1)).ToString);
end;
```

这段代码的输出相当明显（大部分已省略）：

```
0: 0
1: 1
2: 2
3: 3
...: 17
17: 17
18: 18
19: 19
Average: 9.5
```

除了 Length、SetLength、Low 和 High 之外，还可以在数组上使用其他常见过程，例如 Copy 函数，可用于复制数组的一部分（或全部）。请注意，你也可以将一个变量中的数组赋值给另一个变量，但在这种情况下，你并不是制作完整副本，而是让两个变量引用内存中的同一个数组。

DynArray 应用程序项目最后部分中唯一稍微复杂的代码，以两种不同的方式将一个数组复制到另一个数组：

- 使用 Copy 函数，它使用单独的内存区域在新数据结构中复制数组数据
- 使用赋值运算符，它实际上创建了一个别名，即引用内存中同一数组的新变量

此时，如果你修改新数组中的某个元素，是否会影响原始版本，取决于你复制的方式。这是完整代码：

```
var
  IntArray2: TIntegersArray;
  IntArray3: TIntegersArray;
begin
  // alias
  IntArray2 := IntArray1;
  // separate copy
  IntArray3 := Copy(IntArray1, Low(IntArray1), Length(IntArray1));
  // modify items
  IntArray2[1] := 100;
  IntArray3[2] := 100;
  // check values for each array
  Show(Format('[%d] %d -- %d -- %d',
    [1, IntArray1[1], IntArray2[1], IntArray3[1]]));
  Show(Format('[%d] %d -- %d -- %d',
    [2, IntArray1[2], IntArray2[2], IntArray3[2]]));
end;
```

你将得到的输出如下：

```
[1] 100 -- 100 -- 1
[2] 2 -- 2 -- 100
```

对 IntArray2 的更改会传播到 IntArray1，因为它们只是同一物理数组的两个引用；对 IntArray3 的更改是独立的，因为它拥有数据的单独副本。

## 动态数组的新原生操作

动态数组最近新增了一项功能，使其成为语言中更为突出的特性，即支持将常量数组赋值给动态数组以及动态数组的连接。

**注意** 这些动态数组扩展是在 Delphi XE7 中添加的。

实际上，你可以编写如下代码，这比早期的代码片段简化了很多：

```
var
  di: array of Integer;
  i: Integer;
begin
  di := [1, 2, 3]; // initialization
  di := di + di; // concatenation
  di := di + [4, 5]; // mixed concatenation

  for i in di do
    Show(i.ToString);
end;
```

请注意，此代码中使用了 for-in 语句来遍历数组元素，它是 DynArrayConcat 应用程序项目的一部分。请注意，这些数组可以基于任何数据类型，从上面代码中的简单整数，到记录和类。

与赋值和连接一起添加的第二个功能，但它更多属于 RTL 而非语言。现在可以在动态数组上使用以前常用于字符串的函数，例如 Insert 和 Delete。

这意味着你现在可以编写如下代码（属于同一项目的一部分）：

```
var
  di: array of Integer;
  i: Integer;
begin
  di := [1, 2, 3, 4, 5, 6];
  Insert([8, 9], di, 4);
  Delete(di, 2, 1); // remove the third (0-based)
end;
```

## 开放数组参数

数组使用中有一种非常特殊的场景，即向函数传递灵活的参数列表。除了直接传递数组之外，本节和下一节将解释两种特殊的语法结构。顺便说一句，这样的一个函数示例是 Format 函数，我在上一段代码片段中调用过它，它的第二个参数是方括号中的值数组。

与 C 语言（以及其他一些基于 C 语法的语言）不同，在传统 Pascal 语言中，函数或过程始终具有固定数量的参数。但是，在 Object Pascal 中，有一种方法可以使用数组作为参数向例程传递可变数量的参数，这种技术称为开放数组参数。

**注意** 历史上，开放数组参数早于动态数组，但今天这两个特性的工作方式非常相似，几乎难以区分。这就是为什么我只在讨论完动态数组后才介绍开放数组参数。

开放数组参数的基本定义与类型化动态数组类型相同，前面加上 `const` 说明符。这意味着你指示参数的类型，但不需要指示该类型的数组将有多少个元素。以下是从 OpenArray 应用程序项目中提取的此类定义示例：

```
function Sum(const A: array of Integer): Integer;
var
  I: Integer;
begin
  Result := 0;
  for I := Low(A) to High(A) do
    Result := Result + A[I];
end;
```

你可以通过传递一个整数数组常量表达式来调用此函数（该表达式也可以包含作为计算各个值的表达式一部分的变量）：

```
X := Sum([10, Y, 27 * I]);
```

给定一个整数动态数组，你可以将其直接传递给要求相同基元类型（本例中为整数）的开放数组参数的例程。以下是一个示例，其中完整数组作为参数传递：

```
var
  List: array of Integer;
  X, I: Integer;
begin
  // initialize the array
  SetLength(List, 10);
  for I := Low(List) to High(List) do
    List[I] := I * 2;
  // call
  X := Sum(List);
end;
```

也就是说，如果你有一个动态数组。如果你有一个匹配基元类型的静态数组，也可以将其传递给期望开放数组参数的函数，或者可以调用 Slice 函数仅传递现有数组的一部分（由其第二个参数指示）。以下片段（也是 OpenArray 应用程序项目的一部分）展示了如何将静态数组或其一部分传递给 Sum 函数：

```
var
  List: array [1..10] of Integer;
  X, I: Integer;
begin
  // initialize the array
  for I := Low(List) to High(List) do
    List[I] := I * 2;

  // call
  X := Sum(List);
  Show(X.ToString);

  // pass portion of the array
  X := Sum(Slice(List, 5));
  Show(X.ToString);
end;
```

## 类型变体开放数组参数

除了这些类型化的开放数组参数之外，Object Pascal 语言允许你定义类型变体或未类型化的开放数组。这种特殊的数组具有未定义数量的元素，但这些元素也具有未定义的数据类型，并可以传递不同类型的元素。这是语言中不完全类型安全的有限领域之一。

从技术上讲，你可以定义 array of const 类型的参数，以将具有未定义数量的不同类型元素的数组传递给函数。例如，以下是 Format 函数的定义（我们将在第 6 章介绍字符串时学习如何使用此函数，但我已经在一些演示中使用过它）：

```
function Format(const Format: string;
  const Args: array of const): string;
```

第二个参数是一个开放数组，接收未定义数量的值。事实上，你可以以以下方式调用此函数：

```
N := 20;
S := 'Total: ';
Show(Format('Total: %d', [N]));
```





Show (Format ('Int: %d, Float: %f', [N, 12.4]));
Show (Format ('%s %d', [S, N * 2]));

请注意，可以将参数作为常量值、变量的值或表达式来传递。声明此类函数很简单，但该如何编写呢？如何知道参数的类型？类型可变开放数组参数的值与 TVarRec 类型元素兼容。

> 注意 不要将 TVarRec 记录与变体类型使用的 TVarData 记录混淆。这两种结构的目的不同且不兼容。可能的类型列表也不同，因为 TVarRec 可以保存 Object Pascal 数据类型，而 TVarData 可以保存 Windows OLE 数据类型。变体类型将在本章后面介绍。

类型可变开放数组值和 TVarRec 记录支持的数据类型如下：

- vtInteger vtBoolean vtChar
- vtExtended vtString vtPointer
- vtPChar vtObject vtClass
- vtWideChar vtPWideChar vtAnsiString
- vtCurrency vtVariant vtInterface
- vtWideString vtInt64 vtUnicodeString

记录结构包含一个类型字段 (VType) 和一个变体字段，可用于访问实际数据（关于记录的更多内容将在几页后介绍，即使这是该结构的高级用法）。

典型的方法是使用 case 语句来操作此类调用中可接收的不同类型的参数。在 SumAll 函数示例中，我希望能够对不同类型的值求和，将字符串转换为整数，将字符转换为对应的序数值，并为 True 布尔值加 1。代码当然相当高级（并且使用了指针解引用），所以如果你暂时不完全理解也不用担心：

```
function SumAll (const Args: array of const): Extended;
var
  I: Integer;
begin
  Result := 0;
  for I := Low(Args) to High(Args) do
    case Args[I].VType of
      vtInteger:
        Result := Result + Args[I].VInteger;
      vtBoolean:
        if Args[I].VBoolean then
          Result := Result + 1;
      vtExtended:
        Result := Result + Args[I].VExtended^;
      vtWideChar:
        Result := Result + Ord(Args[I].WideChar);
      vtCurrency:
        Result := Result + Args[I].VCurrency^;
    end; // case
end;
```

我已将此函数添加到 OpenArray 应用程序项目中，其调用方式如下：

```
var
  X: Extended;
  Y: Integer;
begin
  Y := 10;
  X := SumAll([Y * Y, 'k', True, 10.34]);
  Show('SumAll: ' + X.ToString);
end;
```

此调用的输出将 Y 的平方、K 的序数值（即 107）、布尔值的 1 以及扩展数字相加，结果为：

```
| SumAll: 218.34
```

## 记录数据类型

虽然数组定义了由数值索引引用的相同项目列表，但记录定义了由名称引用的不同类型元素组。换句话说，记录是一组命名的项目（或字段），每个字段都有特定的数据类型。记录类型定义列出了所有这些字段，并为每个字段赋予用于引用它的名称。

> **注意**
> 记录在大多数编程语言中都可用。它们在 C 语言中使用 `struct` 关键字定义，而 C++ 具有包含方法的扩展定义，这很像 Object Pascal。某些更“纯粹”的面向对象语言只有类的概念，而没有记录或结构体的概念。

以下是一个小代码片段（来自 `RecordsDemo` 应用程序项目），包含记录类型的定义、该类型变量的声明以及使用该变量的几条语句：

```
type
  TMyDate = record
    Year: Integer;
    Month: Byte;
    Day: Byte;
  end;
var
  Birthday: TMyDate;
begin
  Birthday.Year := 1997;
  Birthday.Month := 2;
  Birthday.Day := 14;
  Show('Born in year ' + Birthday.Year.ToString);
```

**注意** 记录一词有时被比较宽泛地用来指代语言中的两个不同元素：记录类型定义和记录类型变量（或记录实例）。Record 既用作记录类型的同义词，也用作记录实例的同义词，这与类类型不同，后者的实例称为对象。

在 Object Pascal 中，这种数据结构远不止是一个简单的字段列表，本章剩余部分将对此进行说明，但让我们先从记录的这种传统方法开始。记录的内存通常为局部变量分配在堆栈上，为全局变量分配在全局内存中。SizeOf 调用突出了这一点，它返回变量或类型所需的字节数，如下面的语句所示：

```
Show('Record size is ' + SizeOf(Birthday).ToString);
```

该语句返回 8（为什么返回 8 而不是 6，4 个字节用于 Integer，每个 Byte 字段占用 2 字节，我将在“字段对齐”部分讨论）。

换句话说，记录是值类型。这意味着如果将一个记录赋值给另一个，则是在进行完整副本。如果对副本进行更改，原始记录不会受到影响。这段代码片段用代码术语解释了这一概念：

```
var
  Birthday: TMyDate;
  ADay: TMyDate;
begin
  Birthday.Year := 1997;
  Birthday.Month := 2;
  Birthday.Day := 14;
  ADay := Birthday;
  ADay.Year := 2008;
  Show(MyDateToString(Birthday));
  Show(MyDateToString(ADay));
```

输出（采用日语或国际日期格式）为：

```
1997.2.14
2008.2.14
```

当将记录作为参数传递给函数时，也会发生相同的复制操作，就像上面使用的 MyDateToString 函数一样：

```
function MyDateToString(MyDate: TMyDate): string;
begin
  Result := MyDate.Year.ToString + ',' +
    MyDate.Month.ToString + ',' +
    MyDate.Day.ToString;
end;
```

对该函数的每次调用都涉及记录数据的完整副本。为避免副本，并可能对原始记录进行更改，必须显式使用引用参数。以下过程突出了这一点，它对作为参数传递的记录进行了一些更改：

```
procedure IncreaseYear(var MyDate: TMyDate);
begin
  Inc(MyDate.Year);
end;
var
  ADay: TMyDate;
begin
  ADay.Year := 2016;
  ADay.Month := 3;
  ADay.Day := 18;
  IncreaseYear(ADay);
  Show(MyDateToString(ADay));
```

由于过程调用增加了原始记录值的年份字段，最终输出比输入晚一年：

```
2017.3.18
```

## 使用记录数组

如前所述，数组表示重复多次的数据结构，而记录表示具有不同元素的单一结构。鉴于这两个类型构造函数是正交的，将它们一起使用非常常见，即定义记录数组（虽然可以看到记录的数组，但这种情况很少见）。

数组代码与任何其他数组的代码类似，每个数组元素占用特定记录类型的大小。尽管我们稍后将看到如何使用更复杂的集合或容器类（用于元素列表），但使用记录数组在数据管理方面可以实现很多功能。

在 RecordsTest 应用程序项目中，我添加了一个 TMyDate 类型的数组，可以使用如下代码进行分配、初始化和使用：

```
var
  DatesList: array of TMyDate;
  I: Integer;
begin
  // allocate array elements
  SetLength(DatesList, 5);
  // assign random values
  for I := Low(DatesList) to High(DatesList) do
  begin
    DatesList[I].Year := 2000 + Random(50);
    DatesList[I].Month := 1 + Random(12);
    DatesList[I].Day := 1 + Random(27);
  end;

  // display the values
  for I := Low(DatesList) to High(DatesList) do
    Show(I.ToString + ' : ' +
      MyDateToString(DatesList[I]));
```

由于应用程序使用随机数据，每次的输出都会不同，可能如下所示（这是我捕获的）：

- 0: 2014.11.8
- 1: 2005.9.14
- 2: 2037.9.21
- 3: 2029.3.12
- 4: 2012.7.2

## 变体记录

自语言早期版本起，记录类型也可以具有变体部分；也就是说，多个字段可以映射到同一内存区域，即使它们具有不同的数据类型。（这对应于 C 语言中的联合体。）或者，你可以使用这些变体字段或字段组来访问记录中的同一内存位置，但从不同角度（就数据类型而言）考虑这些值。这种类型的主要用途是存储相似但不同的数据，并获得类似于类型转换的效果（在语言早期不允许直接类型转换时使用）。变体记录类型的使用在很大程度上已被面向对象和其他现代技术取代，尽管某些系统库在特殊情况下会在内部使用它们。

使用变体记录类型不是类型安全的，也不是推荐的编程实践，尤其是对于初学者。无论如何，在你成为真正的 Object Pascal 专家之前，不需要处理它们……这也是我决定避免展示实际示例并更详细地介绍此功能的原因。如果你真的想要一个提示，请查看我在“类型可变开放数组参数”部分的演示中使用的 TVarRec。





## 字段对齐

与记录相关的另一个高级主题是其字段的对齐方式，这也有助于理解记录的实际大小。如果你查看库，你经常会看到将 packed 关键字应用于记录：这意味着记录应使用尽可能少的字节数，即使这会导致数据访问操作变慢。

这种差异传统上与各个字段的 16 位或 32 位对齐有关，因此一个字节后跟一个整数可能会占用 32 位，即使只使用了 8 位。这是因为在 32 位边界上访问后续整数值会使代码执行速度更快。

一般来说，记录等数据结构使用字段对齐来提高某些 CPU 架构对单个字段的访问速度。你可以应用不同的参数到 $ALIGN 编译器指令来更改它。

使用 {$ALIGN 1} 时，编译器会通过使用所有可能的字节来节省内存使用，就像为记录使用 packed 说明符一样。在另一极端，{$ALIGN 16} 将使用最大对齐。进一步的选项使用 4 和 8 对齐。

例如，如果我回到 RecordsTest 项目并在记录定义中添加 packed 关键字：

```
type
  TMyDate = packed record
    Year: Integer;
    Month: Byte;
    Day: Byte;
  end;
```

对 sizeof 的调用输出现在将返回 6 而不是 8。

作为一个更高级的示例，如果你还不是熟练的 Object Pascal 开发者，可以跳过，让我们考虑以下结构（可在 AlignTest 应用程序项目中找到）：

```
type
  TMyRecord = record
    c: Byte;
    w: Word;
    b: Boolean;
    i: Integer;
    d: Double;
  end;
```

使用 {$ALIGN 1} 时，结构占用 16 字节（sizeof 返回的值），字段将位于以下相对内存地址：

```
c: 0 w: 1 b: 3 i: 4 d: 8
```

> note 相对地址是通过分配记录并计算指向结构的指针的数值与指向给定字段的指针的数值之间的差来计算的，表达式如下：Integer(@MyRec.w) - Integer(@MyRec)。指针和地址运算符 (@) 将在本章后面介绍。

相比之下，如果将对齐更改为 4（这可能导致优化的数据访问），大小将是 20 字节，相对地址为：

```
c: 0 w: 2 b: 4 i: 8 d: 12
```

如果使用极端选项 {$ALIGN 16}，结构需要 24 字节，并将字段映射如下：

```
c: 0 w: 2 b: 4 i: 8 d: 16
```

## 关于 With 语句？

目前为止我未提及的另一个传统语言语句是 with 语句，因为它仅用于处理记录或类。这个关键字曾是 Pascal 语法特有的，但后来被引入 JavaScript 和 Visual Basic。这个关键字可以非常方便地编写更少代码，但也可能变得非常危险，因为它使代码可读性大大降低。

你会发现关于 with 语句有很多争论，我倾向于同意应该谨慎使用，如果非要用的话。无论如何，我觉得将其包含在这本书中仍然很重要（与 goto 语句不同）。

> note 关于是否应该从 Object Pascal 语言中删除 goto 语句存在一些争论，也讨论过是否从语言的移动版本中删除 with。虽然有一些合法的用法，但考虑到语句可能引起的作用域问题，停止这些功能（或更改为要求别名，如 C# 中那样）是有充分理由的。

with 语句只不过是一种简写。当你需要引用记录类型变量（或对象）时，无需每次都重复其名称，可以使用 with 语句。

例如，在介绍记录类型时，我写了这段代码：

```
var
  Birthday: TMyDate;
begin
  Birthday.Year := 2008;
  Birthday.Month := 2;
  Birthday.Day := 14;
```

使用 with 语句，我可以修改这段代码的最后部分，如下所示：

```
with Birthday do
begin
  Year := 2008;
  Month := 2;
  Day := 14;
end;
```

这种方法可以在 Object Pascal 程序中用于引用组件和其他类。一般来说，当你处理组件或类时，with 语句允许你跳过编写一些代码，特别是对于嵌套数据结构。

那么，为什么我不鼓励使用 with 语句？原因是它可能导致非常难以捕获的微妙错误。虽然书中此时不易解释某些难以发现的错误，但让我们考虑一个温和的场景，这仍然可能让你挠头。这是一个记录类型和使用它的代码：

```
type
  TMyRecord = record
    MyName: string;
    MyValue: Integer;
  end;

procedure TForm1.Button2Click(Sender: TObject);
var
  Record1: TMyRecord;
begin
  with Record1 do
  begin
    MyName := 'Joe';
    MyValue := 22;
  end;

  with Record1 do
    Show (Name + ':' + MyValue.ToString);
```

没错！应用程序编译并运行，但其输出并非你可能预期的（至少乍一看）：

```
Form1: 22
```

输出的字符串部分不是之前设置的记录值。原因是第二个 with 语句错误地使用了 Name 字段，它不是记录字段，而是另一个碰巧在作用域内的字段（具体来说是 Button2Click 方法所属的表单对象的名称）。

如果你写了：

```
Show (Record1.Name + ':' + Record1.MyValue.ToString);
```

编译器会显示一条错误消息，指出给定的记录结构没有 Name 字段。

一般来说，我们可以说，由于 with 语句在当前作用域中引入新标识符，我们可能会隐藏现有标识符，或错误地访问同一作用域中的另一个标识符。这是不鼓励使用 with 语句的一个好理由。更进一步，你应该避免使用多个 with 语句，例如：

```
with MyRecord1, MyDate1 do ...
```

此后的代码可能非常难以阅读，因为对于块中使用的每个字段，你都需要思考它引用的是哪个记录。

## 带有方法的记录

在 Object Pascal 中，记录比原始 Pascal 语言或 C 语言中的结构体更强大。事实上，记录可以关联过程和函数（称为方法）。它们甚至可以以自定义方式重新定义语言运算符（一项称为运算符重载的功能），如下一节所示。

带有方法的记录在某种程度上类似于类，正如我们稍后将发现的，最重要的区别在于这两种结构管理内存的方式。Object Pascal 中的记录具有现代编程语言的两个基本特性：

- 方法，即与记录数据结构相关并可直接访问记录字段的函数和过程。换句话说，方法是在记录类型定义中声明（或具有前置声明）的函数和过程。

- 封装，即隐藏数据结构中某些字段（或方法）直接访问的能力，使其对其余代码不可见。你可以使用 private 访问说明符来实现封装，而对外可见的字段和方法标记为 public。记录的默认访问说明符是 public。

现在你已经了解了扩展记录的核心概念，让我们来看一个示例记录的定义，摘自 RecordMethods 应用程序项目：

```
type MyRecord = record private
  Name: string;
  Value: Integer;
  SomeChar: Char;
public
  procedure Print;
  procedure SetValue (NewString: string);
  procedure Init (NewValue: Integer);
end;
```

你可以看到记录结构分为两部分：private 和 public。你可以有多个部分，因为 private 和 public 关键字可以重复任意次，但清晰地划分这两个部分肯定有助于可读性。方法在记录定义中列出（如同类定义中），但没有完整代码。换句话说，记录具有方法的前置声明。

如何编写方法的实际代码，即其完整定义？几乎与编写全局函数或过程的方式相同。区别在于编写方法名称的方式，它是记录类型名和实际记录名的组合，并且你可以直接引用记录的字段和其他方法，而无需编写记录名：

```
procedure TMyRecord.SetValue (NewString: string);
begin
  Name := NewString;
end;
```

> note
>
> 虽然先写方法定义再写完整声明可能显得乏味，但你可以在 IDE 编辑器中使用 Ctrl+Shift+C 组合键自动从一个生成另一个。你还可以使用 Ctrl+Shift+上/下箭头键在方法声明和对应的定义之间来回切换。

以下是该记录类型其他方法的代码：

```
procedure TMyRecord.Init(NewValue: Integer);
begin
  Value := NewValue;
  SomeChar := 'A';
end;

function TMyRecord.ToString: string;
begin
  Result := Name + ' [' + SomeChar + ']: ' + Value.ToString;
end;
```

以下是使用此记录的示例代码片段：

```
var
  MyRec: TMyRecord;
begin


```
MyRec.Init(10);
MyRec.SetValue ('hello');
Show (MyRec.ToString);
```

如你所料，输出将是：

```
hello [A]: 10
```

现在，如果你想使用记录所在代码中的字段，就像上面的代码片段中那样：

```
MyRec.Value := 20;
```

这段代码实际上可以编译并运行，这可能令人惊讶，因为我们在 private 部分声明了该字段，因此只有记录方法可以访问它。事实是，在 Object Pascal 中，private 访问说明符实际上仅在不同单元之间启用，因此该行在不同单元中不合法，但在最初定义数据类型的单元中可以使用。正如我们将看到的，这对于类也是如此。

## Self：记录背后的魔力

假设你有两个记录，例如同一记录类型的 myrec1 和 myrec2。当你调用一个方法并执行其代码时，该方法如何知道它应该处理哪个记录副本？幕后，当你定义一个方法时，编译器会向其添加一个隐藏参数，即对你应用该方法的记录的引用。

换句话说，上面的方法调用会被编译器转换为类似如下的内容：

```
// you write
MyRec.SetValue ('hello');
// the compiler generates
SetValue (@MyRec, 'hello');
```

在这段伪代码中，@ 是取地址运算符，用于获取记录实例的内存位置。

> note 再次说明，取地址运算符将在本章末尾的（高级）部分“指针是什么？”中简要介绍。

这就是调用代码的转换方式，但实际方法调用如何引用和使用这个隐藏参数呢？通过隐式使用一个名为 self 的特殊关键字。因此，方法的代码可以写成：

```
procedure TMyRecord.SetValue (NewString: string);
```

```
pascal
begin
  Self.Name := NewString;
end;
```

虽然这段代码可以编译，但显式使用 self 很少有意义，除非你需要将记录作为一个整体来引用，例如将记录作为参数传递给另一个函数。这在类中更为常见，类的方法具有完全相同的隐藏参数和相同的 self 关键字。

使用显式 self 参数可以使代码更易读（即使不是必须的）的一种情况是，当你操作同一类型的第二个数据结构时，例如测试另一个实例中的值：

```
pascal
function TMyRecord.IsSameName (ARecord: TMyRecord): Boolean;
begin
  Result := (Self.Name = ARecord.Name);
end;
```

> **note** 在 C++ 和 Java 中，这个“隐藏”的 self 参数称为 this，但在 Objective-C（以及 Object Pascal 中，当然）中称为 self。

### 记录和构造函数

当你将记录类型的变量（或记录实例）定义为全局变量时，其字段会被初始化，但当你在栈上定义一个（作为函数或过程的局部变量）时，则不会。因此，如果你编写如下代码（也是 RecordMethods 项目的一部分）：

```
pascal
var
  MyRec: TMyRecord;
begin
  Show (MyRec.ToString);
```

其输出或多或少是随机的。虽然字符串被初始化为空字符串，但字符字段和整数字段将包含给定内存位置上碰巧存在的数据（这与栈上字符或整数变量的一般情况相同）。通常，你会根据实际的编译或执行得到不同的输出，例如：

1637580

这就是为什么在使用记录（以及大多数其他变量）之前对其进行初始化很重要，以避免读取不合理数据的风险，这甚至可能导致应用程序崩溃。

记录支持一种称为构造函数的特殊方法类型，你可以使用它来初始化记录数据。与其他方法不同，构造函数也可以应用于记录类型以定义新实例（但它们仍然可以应用于现有实例）。

向记录添加构造函数的方法如下：

```
type TMYNewRecord = record
 private
 public
 constructor Create (NewString: string);
 function ToString: string;
 ...
```

构造函数是带有以下代码的方法：

```
constructor TMYNewRecord.Create (NewString: string);
 begin
 Name := NewString;
 Init (0);
 end;
```

现在你可以使用以下两种编码风格之一来初始化记录：

```
var MyRec, MyRec2: TMYNewRecord;
 begin
 MyRec := TMYNewRecord.Create ('MySelf'); // class-like
 MyRec2.Create ('MySelf'); // direct call
```

请注意，记录构造函数必须有参数：如果你尝试使用 Create()，你将收到错误消息“记录类型不允许无参数构造函数”。

> **note** 根据文档，记录的无参数构造函数定义保留给系统（系统有自己的方式来初始化某些记录字段，例如字符串和接口）。这就是为什么任何用户定义的构造函数必须至少有一个参数。当然，你也可以有多个重载构造函数或多个名称不同的构造函数。我将在讨论类的构造函数时更详细地介绍这一点。

## 运算符获得新领域

与记录相关的另一个 Object Pascal 语言特性是运算符重载；即，能够为你的数据类型定义标准操作（加法、乘法、比较等）的自定义实现。其思路是，你可以实现一个加法运算符（一个特殊的 Add 方法），然后使用 + 符号来调用它。要定义运算符，你使用 class operator 关键字组合。

> note 通过重用现有保留字，语言设计师设法对现有代码没有任何影响。他们最近在 strict private、class operator 和 class var 等关键字组合中经常这样做。

这里的 _类_ 术语与类方法相关，这是一个我们将在后面（第 12 章）详细探讨的概念。在 directive 之后，你写运算符的名称，例如 Add：

```
type
  TPointRecord = record
  public
    class operator Add (
      a, b: TPointRecord): TPointRecord;
```

运算符 Add 随后使用 + 符号调用，如你所料：

```
var
  a, b, c: TPointRecord;
begin
  ...
  c := a + b;
```

那么可用的运算符有哪些？基本上是语言的整个运算符集，因为你不能定义全新的语言运算符：

- **强制转换运算符**：Implicit 和 Explicit
- **一元运算符**：Positive, Negative, Inc, Dec, LogicalNot, BitwiseNot, Trunc, 和 Round
- **比较运算符**：Equal, NotEqual, GreaterThan, GreaterThanOrEqual, LessThan, 和 LessThanOrEqual
- **二元运算符**：Add, Subtract, Multiply, Divide, IntDivide, Modulus, ShiftLeft, ShiftRight, LogicalAnd, LogicalXor, BitwiseAnd, BitwiseOr, 和 BitwiseXor.

在调用运算符的代码中，你不使用这些名称，而是使用相应的符号。你仅在定义中使用这些特殊名称，并加上 class operator 前缀以避免任何命名冲突。例如，你可以有一个带有 Add 方法的记录，并为其添加一个 Add 运算符。

定义这些运算符时，你需要拼写出参数，并且运算符仅应用于完全匹配的参数。要添加两个不同类型的值，你需要指定两个不同的 Add 操作，因为每个操作数可能是表达式的第一个或第二个条目。事实上，运算符的定义不提供自动交换性。此外，你必须非常精确地指示类型，因为不应用自动类型转换。很多时候，这意味着要重载重载的运算符并提供具有不同参数类型的多个版本。

另一个需要注意的重要因素是，有两个特殊运算符可用于数据转换，即 `Implicit` 和 `Explicit`。第一个用于定义隐式类型转换（或静默转换），这应该是完美的且无损的。第二个 `Explicit` 只能通过将一种类型的变量显式转换为另一种给定类型来调用。这两个运算符共同定义了允许转换到和从给定数据类型的转换。

请注意，`Implicit` 和 `Explicit` 运算符都可以根据函数返回类型进行重载，这对于重载方法来说通常是不可能的。事实上，在类型转换的情况下，编译器知道预期的结果类型，并可以确定应应用哪个类型转换操作。作为示例，我编写了 `operatorsOver` 应用程序项目，该项目定义了一个带有几个运算符的记录：

```
type
  TPointRecord = record
    private
      x, y: Integer;
    public
      procedure SetValue (x1, y1: Integer);
      class operator Add (a, b: TPointRecord): TPointRecord;
      class operator Explicit (a: TPointRecord): string;
      class operator Implicit (x1: Integer): TPointRecord;
  end;
```

以下是记录方法的实现：

```
class operator TPointRecord.Add(
  a, b: TPointRecord): TPointRecord;
begin
  Result.x := a.x + b.x;
  Result.y := a.y + b.y;
end;

class operator TPointRecord.Explicit(
  a: TPointRecord): string;
begin
  Result := Format('(%d:%d)', [a.x, a.y]);
end;

class operator TPointRecord.Implicit(
  x1: Integer): TPointRecord;
begin
  Result.x := x1;
  Result.y := 10;
end;
```

使用这样的记录非常简单，你可以编写如下代码：

```
procedure TForm1.Button1Click(Sender: TObject);
var
  a, b, c: TPointRecord;
begin
  a.SetValue(10, 10);




b := 30;
c := a + b;
Show (string(c));
end;

第二个赋值（b := 30;）是使用隐式运算符完成的，因为缺少类型转换，而 Show 调用使用转换表示法来激活显式类型转换。还要注意，运算符 Add 不会修改其参数；相反，它返回一个全新的值。

**注意** 运算符返回新值这一事实，使得为类实现运算符重载变得更加困难。如果运算符创建一个新的动态对象，谁来释放它呢？不过，随着移动编译器中 ARC 的引入，此功能变得可用……但桌面版本除外。

鲜为人知的事实是，从技术上讲，可以使用运算符的完全限定内部名称（如 &op_Addition）来调用运算符，在其前加上 &，而不是使用运算符符号。例如，你可以按如下方式重写记录求和（有关完整列表，请参阅演示）：

```
c := TPointRecord.&op_Addition(a, b);
```

虽然我能看到你可能想要这样做的极少数边缘情况。（定义运算符的整个目的是能够使用比方法名更友好的表示法，而不是像前面的直接调用那样更丑陋的表示法。）

## 实现交换律

假设你想要实现向记录中添加整数的功能。你可以定义以下运算符（该运算符可在 OperatorsOver 应用程序项目的代码中找到，用于略有不同的记录类型）：

```
class operator TPointRecord2.Add(a: TPointRecord2;
b: Integer): TPointRecord2;
begin
Result.x := a.x + b;
Result.y := a.y + b;
end;
```

**注意** 我之所以在新类型而非现有类型上定义此运算符，是因为同一结构已经定义了将整数隐式转换为记录类型，因此我无需定义特定运算符即可添加整数和记录。此问题将在下一节中更详细地说明。

现在你可以合法地将浮点值添加到记录中：

```
var
a: TPointRecord2;
begin
  a.SetValue(10, 20);
  a := a + 10;
```

但是，如果你尝试编写相反的加法：

```
a := 30 + a;
```

这将失败并出现错误：

```
[dcc32 Error] E2015 operator not applicable to this operand type
```

事实上，如我所述，应用于不同类型变量的运算符的交换律不是自动的，但必须通过重复调用或调用（如下所示）运算符的另一个版本来专门实现：

```
class operator TPointRecord2.Add(b: Integer;
  a: TPointRecord2): TPointRecord2;
begin
  Result := a + b; // implement commutativity
end;
```

## 隐式转换和类型提升

重要的是要注意，涉及运算符的调用解析相关规则与涉及方法的传统规则不同。通过自动类型提升，单个表达式可能最终会调用重载运算符的不同版本并导致歧义调用。这就是为什么在编写隐式运算符时需要格外小心的原因。

考虑前面示例中的这些表达式：

```
a := 50;
a := a + 30;
c := 30 + 30;
c := 30 + TPointRecord(30);
```

它们都是合法的！在第一种情况下，编译器将 30 转换为适当的记录类型；在第二种情况下，转换发生在赋值之后；在第三种情况下，显式转换在第一个值上强制执行隐式转换，因此执行的是记录之间的自定义加法。换句话说，第二个操作的结果与其他两个不同，如输出和这些语句的扩展版本所示：

// 输出

```
(80:20)
(80:10)
(80:10)
```

// 展开的语句

```
c := a + TPointRecord(30);
// that is: (30:10) + (30:10)
```

```
c := TPointRecord(50 + 30);
// that is 80 converted into (80:10)
c := TPointRecord(50) + TPointRecord(30);
// that is: (50:10) + (30:10)
```

## 变体

Object Pascal 最初引入变体（Variant）概念是为了提供对 Windows OLE 和 COM 的完整支持。变体是一种松散类型的本机数据类型。尽管名称让人联想到变体记录（前文提到过），且实现与开放数组参数有一些相似之处，但这是一个具有非常特定实现的独立功能（在 Windows 开发世界之外的语言中不常见）。

在本节中，我不会真正提及 OLE 及其他使用此数据类型的场景（例如数据集的字段访问）。我将在第 16 章中再次讨论动态类型、RTTI 和反射，届时还将介绍一种相关的（但类型安全）类型 TValue。在这里，我希望从一般角度讨论此数据类型。

## 变体没有类型

一般来说，你可以使用变体类型的变量来存储任何基本数据类型，并执行众多操作和类型转换。自动类型转换违背了 Object Pascal 语言的一般类型安全方法，它是一种动态类型的实现，最初由 Smalltalk 和 Objective-C 等语言引入，最近在包括 JavaScript、PHP、Python 和 Ruby 在内的脚本语言中变得流行。

变体在运行时进行类型检查和计算。编译器不会警告代码中的可能错误，这些错误只能通过广泛的测试才能捕获。总体而言，你可以将使用变体的代码部分视为解释型代码，因为与解释型代码一样，许多操作无法在运行时之前解决。特别是，这会影响代码的速度。

既然我已经警告你不要使用变体类型，那么是时候看看你可以用它做什么了。基本上，一旦你声明了如下的变体变量：

```
var
V: Variant;
```

你可以将几种不同类型的值赋给它：

```
V := 10;
V := 'Hello, world';
V := 45.55;
```

一旦你有了变体值，就可以将其复制到任何兼容或不兼容的数据类型。如果你将值赋给不兼容的数据类型，编译器通常不会将其标记为错误，但如果这有意义，它会执行运行时转换。否则，它会发出运行时错误。从技术上讲，变体将类型信息与实际数据一起存储，允许许多方便但缓慢且不安全的运行时操作。

考虑以下代码（variantTest 应用程序项目的一部分），它是上述代码的扩展：

```
var
  V: Variant;
  S: string;
begin
  V := 10;
  V := V + S;
  V := V + S;
  Show (V);

  V := 'Hello, world';
  V := V + S;
  Show (V);

  V := 45.55;
  V := V + S;
  Show (V);
end;
```

有趣，不是吗？这是输出（不出所料）：

```
20
Hello, world10
55.55
```

除了将持有字符串的变体赋给 S 变量外，你还可以将持有整数或浮点数的变体赋给它。更糟的是，你可以使用变体来计算值，操作 V := V + S; 会根据变体中存储的数据以不同方式解释。在上述代码中，同一行可以添加整数、浮点值或连接字符串。

说得轻一点，涉及变体的表达式编写是有风险的。如果字符串包含数字，一切正常。如果不包含，则会引发异常。除非有充分理由，否则你不应该使用变体类型；应坚持使用标准 Object Pascal 数据类型和类型检查方法。

## 深入了解变体

对于有兴趣更详细地了解变体的人，让我添加一些关于变体工作原理以及如何更好地控制它们的技术信息。RTL 包含一个变体记录类型 TVarData，它与 Variant 类型具有相同的内存布局。你可以使用它来访问变体的实际类型。TVarData 结构包括 Variant 的类型（表示为 VType）、一些保留字段以及实际值。

> 注意 有关更多详细信息，请查看 RTL 源代码（System 单元）中的 TVarData 定义。这远非一个简单的结构，我建议只有具有一定经验的开发人员才查看变体类型的实现细节。

VType 字段的可能值对应于可在 OLE 自动化中使用的数据类型，这些类型通常称为 OLE 类型或变体类型。以下是可用变体类型的完整按字母顺序列表：

| varAny | varArray | varBoolean |
|--------|----------|------------|
| varByte | varByRef | varCurrency |
| varDate | varDispatch | varDouble |
| varEmpty | varError | varEmpty |
| varInteger | varInt64 | varInt64 |
| varInterface | varLongWord | varLongWord |
| varOleStr | varRecord | varShortInt |
| varSingle | varSmallInt | varString |
| varTypeMask | varUInt64 | varUnknown |
| varUString | varVariant | varWord |

这些变体类型常量名称中的大部分都很容易理解。请注意，存在 null 值的概念，你可以通过赋值 NULL（而不是 nil）来获得它。

还有许多用于操作变体的函数，你可以使用它们来进行特定的类型转换或询问有关变体类型的信息（例如，VarType 函数）。这些类型转换和赋值函数中的大部分在你编写使用变体的表达式时实际上会自动调用。其他变体支持例程实际上操作变体数组，这是一种几乎专用于 Windows 上 OLE 集成的结构。

## 变体速度慢

使用变体类型的代码速度很慢，不仅在转换数据类型时如此，即使只是将两个持有整数的变体值相加也是如此。它们几乎和解释型代码一样慢。要比较基于变体的算法的速度



与基于整数的相同代码相比，你可以查看 VariantTest 项目的第二个按钮。

该程序运行一个循环，计时其速度并在进度条中显示状态。以下是两个非常相似的循环中的第一个，基于 Int64 和变体：

```
const
  maxno = 10000000; // 10 million
var
  time1, time2: TDateTime;
  n1, n2: Variant;
begin
  time1 := Now;
  n1 := 0;
  n2 := 0;
  while n1 < maxno do
  begin
    n2 := n2 + n1;
    Inc (n1);
  end;
  // we must use the result
  time2 := Now;
  Show (n2);
  Show ('Variants: ' + FormatDateTime ('ss.zzz', Time2 - Time1) + ' seconds ');
```

计时代码值得一看，因为它是你可以轻松适应任何类型性能测试的东西。如你所见，程序使用 Now 函数获取当前时间，并使用 FormatDateTime 函数输出时间差，仅显示秒数（"ss"）和毫秒数（"zzz"）。

在此示例中，速度差异实际上非常大，即使不进行精确计时你也能注意到：

```
4999999500000
Variants: 01.169 seconds
4999999500000
Integers: 00.026 second
```

这些是我在 Windows 虚拟机上得到的数字，基于变体的代码大约慢 50 倍。实际值取决于你运行此程序所使用的计算机，但相对差异不会变化太多。即使在我的 Android 手机上，我也得到类似的比例（但总时间要长得多）：

```
4999999500000
Variants: 07.717 seconds
4999999500000
Integers: 00.157 second
```

在我的手机上，这段代码耗时是 Windows 上的 6 倍，但事实是净差异超过 7 秒，使得基于变体的实现对用户来说明显缓慢，而基于 Int64 的实现仍然极快（用户几乎察觉不到十分之一秒）。

## 关于指针？

Object Pascal 语言的另一种基本数据类型由指针表示。一些面向对象的语言已经竭力隐藏这种强大但危险的语言结构，而 Object Pascal 允许程序员在需要时使用它（这通常并不频繁）。

但什么是指针，它的名称又从何而来？与大多数其他数据类型不同，指针不保存实际值，而是保存对变量的间接引用，而该变量又持有一个值。更技术性的表达是，指针类型定义了一个变量，该变量保存另一个给定数据类型（或未定义类型）变量的内存地址。

> 注意 这是本书的高级部分，在此添加是因为指针是 Object Pascal 语言的一部分，应该是任何开发者核心知识的一部分，尽管这不是一个基础话题，如果你是该语言的新手，第一次阅读本书时可能希望跳过此部分。同样，你可能使用过没有（显式）指针的编程语言，因此这篇简短的部分可能是一篇有趣的读物！

指针类型的定义不是基于特定关键字，而是使用一个特殊符号，即插入符（`^`）。例如，你可以使用以下声明定义指向 Integer 类型变量的指针：

```
type
TPointerToInt = ^Integer;
```

定义指针变量后，可以使用 @ 运算符将其赋值为同一类型另一个变量的地址：

```
var
P: ^Integer;
X: Integer;
begin
X := 10;
P := @X;
// change the value of X using the pointer
P^ := 20;
Show ('X: ' + X.ToString);
Show ('P: ' + P.ToString);
Show ('P: ' + Integer(P).ToHexString ());
```

此代码是 PointersTest 应用程序项目的一部分。鉴于指针 P 引用变量 X，你可以使用 P^ 来引用变量的值，并读取或更改它。你还可以通过将指针强制转换为整数来显示指针本身的值，即 X 的内存地址。代码不显示纯数值，而是显示十六进制表示，这对于内存地址更为常见。以下是输出（指针地址可能取决于特定编译）：

```
X: 20
P^: 20
P: 0018FC18
```

> 警告 将指针强制转换为 Integer 仅在 32 位平台上是正确代码，而不在 64 位平台上。更好的选择是强制转换为 NativeInt，但该类型缺少整数辅助方法，这会使示例代码更复杂。因此，此演示的代码特定于 32 位。

为了清晰起见，让我总结一下。当你拥有指针 P 时：

- 直接使用指针（使用表达式 `P`）引用指针所指向的内存位置的地址
- 解引用指针（使用表达式 `P^`）引用该内存位置的实际内容

指针不仅可以引用现有内存位置，还可以引用使用 New 过程在堆上动态分配的新特定内存块。在此情况下，当你不再需要指针访问的值时，还必须通过调用 Dispose 过程来释放已动态分配的内存。

> 注意 内存管理（尤其是堆的工作方式）在第 13 章中介绍。简而言之，堆是一个（较大的）内存区域，你可以在其中以无特定顺序分配和释放内存块。作为 New 和 Dispose 的替代方案，你可以使用 GetMem 和 FreeMem，但前两者使用起来更可取、更安全。

以下是一段动态分配内存的代码片段：

```
var
  P: ^Integer;
begin
  // initialization
  New (P);
  // operations
  P^ := 20;
  Show (P^.ToString);
  // termination
  Dispose (P);
```

如果使用后不释放内存，你的程序最终可能会耗尽所有可用内存并崩溃。未释放不再需要的内存被称为内存泄漏。

> 注意 为了更安全，上述代码确实应该使用异常处理 try-finally 块，这是一个我决定在此处不介绍的主题，但我将在第 9 章中介绍。

如果指针没有值，可以将 nil 值赋给它。你可以测试指针是否为 nil，以查看它当前是否通过直接相等测试或使用下面所示的特定 Assigned 函数来引用一个值。

这种测试经常被使用，因为解引用（即访问指针中存储的内存地址处的值）无效指针会导致内存访问违规（具体效果取决于操作系统而略有不同）：

```
var
  P: ^Integer;
begin
  P := nil;
  Show (P^.ToString);
```

你可以通过运行 PointersTest 应用程序项目来查看此代码效果的示例。你将看到的错误（在 Windows 上）应类似于：

> Access violation at address 0080B14E in module 'PointersTest.exe'. Read of address 00000000.

使指针数据访问更安全的方法之一是添加类似以下的“指针非空”安全检查：

```
if P <> nil then
  Show (P^.ToString);
end;
```

如前所述，另一种通常出于可读性考虑更可取的方法是使用 Assigned 伪函数：

```
if Assigned (P) then
  writeln (P^.ToString);
end;
```

> 注意 Assigned 不是真正的函数，因为它由编译器“解析”以生成适当的代码。此外，它可以用于过程类型变量（或方法引用），而无需实际调用它，只需检查它是否已赋值。

Object Pascal 还定义了 Pointer 数据类型，表示无类型指针（例如 C 语言中的 void*）。如果你使用无类型指针，应该使用 GetMem 而不是 New（指示要分配的字节数，因为此值无法从类型本身推断）。每次要分配的内存变量大小未定义时，都需要使用 GetMem 过程。

在 Object Pascal 中很少需要指针，这是该语言的一个有趣优势。尽管如此，拥有此功能可以帮助实现某些极高效的低级函数，并在调用操作系统 API 时派上用场。无论如何，理解指针对于高级编程以及全面理解语言对象模型都很重要，该模型在幕后使用指针（通常称为引用）。

## 文件类型，有人吗？

本章简要介绍的最后一个 Object Pascal 数据类型构造器是 *文件* 类型。文件类型表示物理磁盘文件，这无疑是原始 Pascal 语言的一个特点，因为很少有旧式或现代编程语言将文件作为原始数据类型包含在内。Object Pascal 语言有一个 *文件* 关键字，它是一个类型说明符，如 *数组* 或 *记录*。你使用 *文件* 定义新类型，然后可以使用新数据类型声明新变量：

```
type
  InFile = file of Integers;
var
  InFile1: InFile;
```

也可以使用 *文件* 关键字而不指示数据类型，以指定无类型文件。或者，你可以使用 *文本文件* 类型，该类型在 Run Time Library 的 *系统* 单元中定义，用于声明 ASCII 字符文件（或者，更准确地说，在当今时代是字节文件）。

尽管仍受支持，直接使用文件在当今越来越少见，因为 Run Time Library 包含许多用于在更高级别管理二进制和文本文件的类（例如，支持文本文件的 Unicode 编码）。Object Pascal 应用程序通常使用 RTL 流（*TStream* 及其派生类）来处理任何复杂的文件读写操作。流表示虚拟文件，可以映射到物理文件、内存块、套接字或任何其他连续字节序列。

你仍然可以看到一些旧式文件管理例程在使用的领域是编写控制台应用程序时，你可以使用 *写入*、*写入行*、*读取* 及相关函数来操作特殊文件，即标准输入和标准输出（C 和 C++ 对控制台输入和输出有类似支持，许多其他语言也提供类似服务）。




## 06: 关于字符串的一切

字符串是任何编程语言中最常用的数据类型之一。Object Pascal 使字符串处理相当简单，同时又非常快速且功能强大。即使字符串的基础知识易于掌握，并且我在前几章中已使用字符串进行输出，但幕后的情况比乍看之下要复杂一些。文本操作涉及几个密切相关的、值得探讨的主题：要完全理解字符串处理，你需要了解 Unicode 表示法，理解字符串如何映射到字符数组，并了解运行时库中一些最相关的字符串操作，包括将字符串保存到文本文件以及从中加载。

Object Pascal 提供了多种字符串操作选项，并提供了不同的数据类型和方法。本章将重点介绍标准字符串数据类型，但我也会花一些时间介绍旧字符串类型，这些类型在桌面编译器中仍可使用（但在移动编译器中不可用）。不过，在进入这些内容之前，让我从头开始：Unicode 表示法。

### Unicode：面向全世界的字母表

Object Pascal 的字符串管理以 Unicode 字符集为中心，特别是使用其中一种表示法，即 UTF-16。在深入实现的技术细节之前，花几个部分来完全理解 Unicode 标准是值得的。

Unicode 背后的理念（这也是它既简单又复杂的原因）是：世界上所有已知字母表中的每一个字符都有自己的描述、图形表示和唯一的数值（称为 Unicode 码点）。

> Unicode 联盟的参考网站是 http://www.unicode.org，该网站提供了大量文档。最终参考是《Unicode 标准》一书，可在 http://www.unicode.org/book/about.html 找到。

并非所有开发者都熟悉 Unicode，许多人仍然使用 ASCII 等较旧的有限表示法和 ISO 编码来思考字符。通过简要介绍这些旧标准，你将更好地理解 Unicode 的特性（及其复杂性）。

### 过去的字符：从 ASCII 到 ISO 编码

字符表示始于美国信息交换标准代码（ASCII），它在 20 世纪 60 年代初开发，作为计算机字符的标准编码，涵盖了英文字母表的 26 个字母（大写和小写）、10 个数字、常见标点符号以及许多控制字符（至今仍在使用）。

ASCII 使用 7 位编码系统来表示 128 个不同的字符。只有 #32（空格）到 #126（波浪号）之间的字符具有可视表示，如图 6.1 所示（从在 Windows 上运行的 Object Pascal 应用程序中提取）。

### 图 6.1：可打印 ASCII 字符集的表格

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | | | | | | | | | | | | | | | | |
| 16 | | | | | | | | | | | | | | | | |
| 32 | ! | " | # | $ | % | & | ' | ( | ) | * | + | , | - | . | / |
| 48 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; | < | = | > | ? |
| 64 | @ | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O |
| 80 | P | Q | R | S | T | U | V | W | X | Y | Z | [ | \\ | ] | ^ | _ |
| 96 | ` | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o |
| 112 | p | q | r | s | t | u | v | w | x | y | z | { | | | } | ~ |

虽然 ASCII 无疑是一个基础（其基本的 128 个字符集至今仍是 Unicode 核心的一部分），但它很快就被扩展版本所取代，这些版本使用第 8 位向集合中添加了另外 128 个字符。

现在的问题是，由于世界上有这么多语言，没有简单的方法来确定应该在集合中包含哪些其他字符（有时称为 ASCII-8）。长话短说，Windows 采用了一组不同的字符，称为代码页，其字符集取决于你的区域设置和 Windows 版本。除了 Windows 代码页之外，还有许多基于类似分页方法的其他标准，这些代码页成为国际 ISO 标准的一部分。

最相关的无疑是 ISO 8859 标准，它定义了几个区域字符集。最常用的字符集（更准确地说，是大多数西方国家使用的字符集）是 Latin 字符集，称为 ISO 8859-1。

> **注意** 即使部分相似，Windows 1252 代码页也不完全符合 ISO 8859-1 字符集。Windows 在 128 到 150 的区域添加了额外字符，例如 € 符号、额外的引号等。与 Latin 字符集中的所有其他值不同，这些 Windows 扩展不符合 Unicode 码点。

### Unicode 码点和字形

如果我真的想精确，我应该在码点之外再包含一个概念。事实上，有时可以使用多个码点来表示一个字形（一个可视字符）。这通常不是一个字母，而是字母或字母与符号的组合。例如，如果你有一个表示拉丁字母 a 的码点（#$0061）序列，后跟表示重音符号的码点（#$0300），这应该显示为一个带重音的字符。

用 Object Pascal 编码术语来说，如果你编写以下内容（CodePoints 应用程序项目的一部分），消息将有一个单一的带重音字符，如图 6.2 所示。

```
var
  str: String;
begin
  str := #$0061 + #$0300;
  ShowMessage (str);
```

### 图 6.2：单个字形可能是多个码点的结果

![](img/47bdac4d840fa912ac17517f9e6c54fe_162_0.png)

在这种情况下，我们有两个字符，表示两个码点，但只有一个字形（或可视元素）。事实是，虽然在拉丁字母表中，你可以使用特定的 Unicode 码点来表示给定的字形（带重音的字母 a 是码点 $00E0），但在其他字母表中，组合 Unicode 码点是获得给定字形（以及正确输出）的唯一方法。

即使显示的是带重音字符，值也没有自动规范化或转换（只有正确的显示），因此字符串在内部仍然与包含单个字符 à 的字符串不同。

> **注意** 从多个码点呈现字形可能取决于操作系统的特定支持以及所使用的文本呈现技术，因此你可能会发现，对于某些字形，并非所有操作系统都能提供正确的输出。

### 从码点到字节（UTF）

虽然 ASCII 使用字符到其数值表示的直接且简单的映射，但 Unicode 采用了更复杂的方法。正如我提到的，Unicode 字母表中的每个元素都有一个关联的码点，但映射到实际表示通常更加复杂。

Unicode 背后令人困惑的一个要素是，就实际存储（内存或文件中的物理字节）而言，有多种方式来表示相同的码点（或 Unicode 字符数值）。

问题的根源在于，以简单且统一的方式表示所有 Unicode 码点的唯一方法是为每个码点使用四个字节。这构成了固定长度表示（每个字符始终需要相同数量的字节），但大多数开发者会认为这在内存和处理方面太昂贵。

**注意** 在 Object Pascal 中，可以通过使用 UCS4Char 数据类型直接以 4 字节表示法表示 Unicode 码点。

这就是为什么 Unicode 标准定义了其他表示法，通常需要更少的内存，但每个符号的字节数不同，取决于其码点。其理念是为最常见的元素使用较小的表示，为不常遇到的元素使用较长的表示。

Unicode 码点的不同物理表示称为 Unicode 转换格式（或 UTF）。这些是算法映射，是 Unicode 标准的一部分，将每个码点（字符的绝对数值表示）映射到表示给定字符的唯一字节序列。请注意，这些映射可以双向使用，在不同表示之间来回转换。

标准定义了三种这样的格式，取决于用于表示集合初始部分（最初的 128 个字符）的位数：8、16 或 32。有趣的是，所有三种编码形式每个码点最多需要 4 字节的数据。

- UTF-8 将字符转换为 1 到 4 字节的可变长度编码。UTF-8 对于 HTML 和类似协议很流行，因为当大多数字符（如 HTML 中的标签）属于 ASCII 子集时，它非常紧凑。
- UTF-16 在许多操作系统（包括 Windows 和 Mac OS X）和开发环境中很流行。它非常方便，因为大多数字符适合两个字节，相当紧凑，并且处理速度快。
- UTF-32 对于处理非常有意义（所有码点长度相同），但它内存消耗大，在实际应用中使用有限。

一个常见的误解是 UTF-16 可以直接用两个字节映射所有码点，但由于 Unicode 定义了超过 100,000 个码点，你很容易就能明白它们无法容纳在 64K 个元素中。然而，事实是，有时开发者只使用 Unicode 的一个子集，以使其适合每个字符 2 字节的固定长度 rep-


表示。在早期，Unicode 的这个子集被称为 UCS-2，现在你经常看到它被称为基本多语言平面 (Basic Multilingual Plane, BMP)。然而，这只是 Unicode 的一个子集（许多 *平面* 之一）。

**注意** 与多字节表示（UTF-16 和 UTF-32）相关的一个问题是哪个字节在前？根据标准，所有形式都是允许的，因此你可以使用 UTF-16 BE（大端序）或 LE（小端序），UTF-32 也是如此。大端序字节序列化将最高有效字节放在前面，小端序字节序列化将最低有效字节放在前面。字节序列化通常与文件中的 UTF 表示一起，通过一个名为字节顺序标记（Byte Order Mark, BOM）的头部进行标记。

## 字节顺序标记

当你有一个存储 Unicode 字符的文本文件时，有一种方法可以指示用于代码点的 UTF 格式。这些信息存储在文件开头的一个头部或标记中，称为字节顺序标记（Byte Order Mark, BOM）。这是一个签名，指示所使用的 Unicode 格式和字节顺序格式（小端序或大端序 – LE 或 BE）。下表总结了各种 BOM，长度可以为 2、3 或 4 字节：

| 十六进制 | 编码 |
| --- | --- |
| 00 00 FE FF | UTF-32，大端序 |
| FF FE 00 00 | UTF-32，小端序 |
| FE FF | UTF-16，大端序 |
| FF FE | UTF-16，小端序 |
| EF BB BF | UTF-8 |

本章后面将介绍 Object Pascal 如何在其流类中管理 BOM。BOM 出现在文件的最开头，紧随其后的是实际的 Unicode 数据。因此，内容为 AB 的 UTF-8 文件包含五个十六进制值（3 个用于 BOM，2 个用于字母）：

```
|| EF BB BF 41 42
```

如果文本文件没有这些签名之一，通常被视为 ASCII 文本文件，但它也可能包含任何编码的文本。

**注意** 另一方面，当你从 Web 请求或通过其他 Internet 协议接收数据时，你可能有一个特定的头部（协议的一部分）指示编码，而不是依赖 BOM。

## 查看 Unicode

我们如何创建一个 Unicode 字符表，就像我之前为 ASCII 字符显示的那样？我们可以从显示基本多语言平面（BMP）中的代码点开始，排除所谓的代理对。

> 并非所有数值都是真正的 UTF-16 代码点，因为有些字符的非有效数值（称为代理）用于形成配对代码并表示高于 65535 的代码点。代理对的一个好例子是乐谱中用于 F（或低音）音符号的符号。它是代码点 D122，在 UTF-16 中由两个值表示，即 D834 后跟 DD22。

显示 BMP 的所有元素需要一个 256 * 256 的网格，在屏幕上难以容纳。这就是为什么 ShowUnicode 应用程序项目有一个带有两个页面的选项卡：第一个选项卡带有 256 个块的主选择器，而第二个页面一次显示一个部分的实际 Unicode 元素网格。这个程序比书中大多数其他程序多了一点用户界面，如果你只对其输出感兴趣（而不是内部实现），可以简单地浏览其代码。

当程序启动时，它用 256 个条目填充 TabControl 第一页上的 ListView 控件，每个条目指示一组 256 个字符的第一个和最后一个字符。以下是窗体 OnCreate 事件处理程序的实际代码以及用于显示每个元素的简单函数，相应的输出在图 6.3 中：

```
// helper function
function GetCharDescr(nChar: Integer): string;
begin
  if Char(nChar).IsControl then
    Result := 'Char #' + IntToStr(nChar) + ' [ ]'
  else
    Result := '"Char #' + IntToStr(nChar) + ' ' + Char(nChar) + ']';
end;

procedure TForm2.FormCreate(Sender: TObject);
var
  I: Integer;
  ListItem: TListViewItem;
begin
  for I := 0 to 255 do // 256 pages * 256 characters each
  begin
    ListItem := ListView1.Items.Add;
    ListItem.Tag := I;
    if (I < 216) or (I > 223) then
      ListItem.Text := GetCharDescr(I * 256) + '/' + GetCharDescr(I * 256 + 255)
    else
      ListItem.Text := 'Surrogate Code Points';
  end;
end;
```

### 图 6.3：

ShowUnicode 应用程序项目的第一页有一个 Unicode 字符部分的长列表

![](img/47bdac4d840fa912ac17517f9e6c54fe_166_0.png)

注意代码如何将“页”编号保存在 ListView 项目的 Tag 属性中，该信息稍后用于填充页面。当用户选择其中一个项目时，应用程序会移动到 TabControl 的第二页，用该部分的 256 个字符填充其字符串网格：

```
procedure TForm2.ListView1ItemClick(const Sender: TObject;
  const AItem: TListViewItem);
var
  I, NStart: Integer;
begin
  NStart := AItem.Tag * 256;
  for I := 0 to 255 do
  begin
    StringGrid1.Cells[I mod 16, I div 16] :=
      IfThen(not Char(I + NStart).IsControl, Char(I + NStart), '');
  end;
  TabControl1.ActiveTab := TabItem2;
end;
```

上面代码中使用的 `IfThen` 函数是一个双向测试：如果传递给第一个参数的条件为真，则函数返回第二个参数的值；否则，返回第三个参数的值。第一个参数中的测试使用 Char 类型辅助程序的 `IsControl` 方法，以过滤掉不可打印的控制字符。

> **注意** `IfThen` 函数的操作方式与大多数基于 C 语法的编程语言中的 `?:` 运算符类似。有一个用于字符串的版本和一个用于整数的单独版本。对于字符串版本，你需要包含 `System.StrUtils` 单元；对于 `IfThen` 的整数版本，需要 `System.SysUtils` 单元。

应用程序生成的 Unicode 字符网格在图 6.4 中可见。请注意，输出因所选字体和特定操作系统显示给定 Unicode 字符的能力而异。

### 图 6.4：

ShowUnicode 代码应用程序项目的第二页有一些实际的 Unicode 字符

![](img/47bdac4d840fa912ac17517f9e6c54fe_168_0.png)

## 再探 Char 类型

在对 Unicode 进行了此介绍之后，让我们回到本章的真正主题，即 Object Pascal 语言如何管理字符和字符串。我在第 2 章中介绍了 Char 数据类型，并提到了 Character 单元中可用的一些类型辅助函数。既然你对 Unicode 有了更好的理解，值得回顾该部分并了解更多细节。

首先，Char 类型并不总是代表一个 Unicode 代码点。事实上，该数据类型为每个元素使用 2 个字节。虽然它确实代表 Unicode 基本多语言平面（BMP）中元素的代码点，但 Char 也可以是代理值对的一部分，代表一个代码点。

从技术上讲，有一种不同的类型可以直接表示任何 Unicode 代码点，即 UCS4Char 类型，它使用 4 个字节来表示一个值）。这种类型很少使用，因为所需的额外内存通常难以证明其合理性，但你可以看到，Character 单元（下一节将介绍）也包含针对该数据类型的几个操作。

回到 Char 类型，请记住它是一个枚举类型（即使是一个相当大的类型），因此它具有序列概念，并提供 ord、Inc、Dec、High 和 Low 等代码操作。大多数扩展操作，包括特定的类型辅助程序，都不是基本系统 RTL 单元的一部分，而是需要包含 Character 单元。

## 使用 Character 单元的 Unicode 操作

Unicode 字符（当然也包括 Unicode 字符串）的大多数特定操作都定义在一个名为 System.Character 的特殊单元中。该单元为 Char 类型定义了 TCharHelper 辅助程序，允许你直接对该类型的变量应用操作。

**注意** Character 单元还定义了一个 TCharacter 记录，它基本上是一组静态类函数，加上若干映射到这些方法的全局例程。这些是较旧的、已弃用的函数，因为现在在 Unicode 级别处理 Char 类型的首选方式是使用类辅助程序。

该单元还定义了两个有趣的枚举类型。第一个称为 TUnicodeCategory，将各种字符映射到广泛的类别，如控制、空格、大写或小写字母、十进制数字、标点符号、数学符号等。第二个枚举称为 TUnicodeBreak，定义了各种空格、连字符和换行的系列。如果你习惯于 ASCII 操作，这是一个巨大的变化。

Unicode 中的数字不仅仅是 0 到 9 之间的字符；空格不仅限于字符 #32；诸此类推，针对（简单得多的）256 元素字母表的许多其他假设也是如此。

Char 类型辅助程序拥有 40 多个方法，包含许多不同的测试和操作。它们可用于：

- 获取字符的数值表示（GetNumericValue）。
- 请求类别（GetUnicodeCategory）或针对各种类别之一进行检查（IsLetterOrDigit, IsLetter, IsDigit, IsNumber, IsControl, IsWhiteSpace, IsPunctuation, IsSymbol, 和 IsSeparator）。我在之前的演示中使用了 IsControl 操作。





- 检查它是小写还是大写（IsLower 和 IsUpper）或转换它（ToLower 和 ToUpper）。
- 验证它是否是 UTF-16 代理对的一部分（IsSurrogate、IsLowSurrogate 和 IsHighSurrogate），并以各种方式转换代理对。
- 将其与 UTF32（ConvertFromUtf32 和 ConvertToUtf32）以及 UCS4Char 类型（ToUCS4Char）相互转换。
- 检查它是否是给定字符列表的一部分（IsInArray）。

请注意，其中一些操作可以应用于整个类型，而不是特定变量。在这种情况下，必须使用 Char 类型作为前缀来调用它们，如下面第二个代码片段所示。

为了对 Unicode 字符进行这些操作的实验，我创建了一个名为 CharTest 的应用程序项目。此演示的示例之一是对 Unicode 元素调用大写和小写操作的效果。事实上，RTL 的经典 UpCase 函数仅适用于 ANSI 表示中的基本 26 个英文字符，而对于某些确实具有特定大写表示的 Unicode 字符则会失效（并非所有字母都有大写的概念，因此这不是一个普遍概念）。

为了测试此场景，我在 CharTest 应用程序项目中添加了以下代码片段，它尝试将带重音字母转换为大写：

```
var
  ch1: Char;
begin
  ch1 := 'ù';
  Show ('uCase ù: ' + UpCase(ch1));
  Show ('ToUpper ù: ' + ch1.ToUpper);
```

传统的 upcase 调用不会转换拉丁带重音字符，而 ToUpper 函数可以正常工作：

```
UpCase ù: ù
ToUpper ù: Ù
```

Char 类型助手中有许多与 Unicode 相关的功能，如下面代码中突出显示的那些，该代码定义了一个字符串，其中还包括 BMP（Unicode 代码点的前 64K）之外的字符。该代码片段也是 CharTest 应用程序项目的一部分，对字符串的各个元素进行了一些测试，全部返回 True：

```
var
  str1: string;
begin
  str1 := '1.' + #9 + Char.ConvertFromUtf32 (128) +
    Char.ConvertFromUtf32($01D1E);
  ShowBool (str1.Chars[0].IsNumber);
  ShowBool (str1.chars[1].IsPunctuation);
  ShowBool (str1.chars[2].IsWhitespace);
  ShowBool (str1.chars[3].IsControl);
  ShowBool (str1.chars[4].IsSurrogate);
end;
```

此处使用的显示函数是一个改编版本：

```
procedure TForm1.ShowBool(value: Boolean);
begin
  Show(BoolToStr (value, True));
end;
```

note Unicode 代码点 $1D1E 是音乐符号 G 谱号。

## Unicode 字符字面量

在多个示例中，我们已经看到可以将单个字符字面量或字符串字面量赋值给 string 类型的变量。一般来说，使用带 # 前缀的字符数值表示法非常简单。不过也有一些例外。出于向后兼容性考虑，普通字符字面量会根据其上下文进行转换。请看下面对数值 128 的简单赋值，这可能表示使用欧元货币符号（€）：

```
var
  str1: string;
begin
  str1 := #$80;
```

此代码不符合 Unicode 规范，因为该符号的代码点是 8364。事实上，该值并非来自官方 ISO 代码页，而是 Windows 的特定 Microsoft 实现。为了使将现有代码迁移到 Unicode 更加容易，Object Pascal 编译器可以将 2 位数字符串字面量视为 ANSI 字符（这可能取决于您的实际代码页）。令人惊讶的是，如果您取该值，将其转换为 Char，然后再次显示它... 数值表示将更改为正确的值。因此，通过执行以下语句：

```
Show (str1 + ' - ' + IntToStr (ord (str1[1])));
```

我将得到以下输出：

```
€ - 8364
```

如果您希望完全迁移代码并摆脱基于 ANSI 的旧字面量值，可以使用特殊指令 $HIGHCHARUNICODE 更改编译器行为。该指令决定编译器如何处理 #$80 到 #$FF 之间的字面量值。我之前讨论的是默认选项（OFF）的效果。如果您打开它，同一程序将产生以下输出：

```
- 128
```

该数字被解释为实际的 Unicode 代码点，输出将包含不可打印的控制字符。表示该特定代码点（或任何低于 #$FFFF 的 Unicode 代码点）的另一种方法是使用四位数表示法：

```
str1 := #$0080;
```

无论 $HIGHCHARUNICODE 指令的设置如何，这都不会被解释为欧元货币符号。

> note 上述代码和匹配的演示仅适用于美国或西欧区域设置。对于其他区域设置，128 到 255 之间的字符会被不同地解释。

好的是，您可以使用四位数表示法来表示远东字符，例如以下两个日文字符：

```
str1 := #$3042#$3044;
Show (str1 + ' - ' + IntToStr (Ord (str1.Chars[0])) + ' - ' + IntToStr (Ord (str1.Chars[1])));
```

显示为（连同它们的整数表示）：

```
あい - 12354 - 12356
```

> note 根据 BabelFish，あい 翻译为 "meeting"，但我不完全确定最初在哪里找到它，而且由于我不懂日语，这很可能是错的。

您还可以使用超过 #$FFFF 的字面量元素，它们将被转换为适当的代理对。

## 字符串数据类型

Object Pascal 中的字符串数据类型远比简单的字符数组复杂得多，其功能远超大多数编程语言对类似数据类型的处理。在本节中，我将介绍这种数据类型背后的关键概念，并在后续章节中更详细地探讨其中的一些功能。

在以下项目符号列表中，我总结了理解该语言中字符串工作原理的关键概念（请记住，您可以在不了解太多这些内容的情况下使用 string，因为其内部行为非常透明）：

- 字符串类型的数据在堆上**动态分配**。字符串变量只是对实际数据的引用。请注意，您不必太担心这个问题，因为编译器会透明地处理它。与动态数组一样，当您声明一个新字符串时，它是空的。

- 虽然您可以通过多种方式向字符串赋值，但也可以**通过调用 SetLength 函数分配特定内存区域**。参数是字符串应能容纳的字符数（每个字符 2 字节）。当您扩展字符串时，现有数据会被保留（但可能会移动到新的物理内存位置）。当您减小大小时，部分内容可能会丢失。设置字符串长度很少需要。唯一常见的情况是当您需要将字符串缓冲区传递给给定平台的操作系统函数时。

- 如果您想**增加内存中字符串的大小**（通过与另一个字符串连接），但相邻内存中有其他内容，则字符串无法在同一内存位置增长，因此必须在另一个位置制作字符串的完整副本。

- 要清除字符串，您不需要对引用本身进行操作，只需将其设置为空字符串，即 ''。或者您可以使用 Empty 常量，它对应该值。

- 根据 Object Pascal 的规则，**字符串的长度**（可以通过调用 Length 获取）是有效元素的数量，而不是已分配元素的数量。与带有字符串终止符（#0）概念的 C 不同，早期以来的所有 Pascal 版本都倾向于使用特定内存区域（字符串的一部分）来存储实际长度信息。不过，有时您也会发现带有终止符的字符串。

- Object Pascal 字符串使用**引用计数**机制，用于跟踪有多少个字符串变量引用内存中的给定字符串。当字符串不再被使用时，引用计数会释放内存——也就是说，当不再有字符串变量引用该数据……并且引用计数达到零时。

- 字符串使用**写时复制**技术，效率很高。当您将一个字符串赋值给另一个或将其传递给字符串参数时，不会复制数据，引用计数会增加。但是，如果您更改其中一个引用的内容，系统会先制作一个副本，然后仅更改该副本，而其他引用保持不变。




使用 *字符串连接* 向现有字符串添加内容通常非常快，且没有显著缺点。虽然有替代方法，但连接字符串既快速又强大。这在当今的许多编程语言中并不成立。

我猜这个描述可能有点令人困惑，所以让我们看看字符串在实际中的用法。稍后我会展示一个演示，演示上述的一些操作，包括引用计数和写时复制。不过，在此之前，让我先回到字符串辅助操作以及一些用于字符串管理的其他基本 RTL 函数。

在继续之前，让我用实际代码来审视前一列表中的一些元素。由于字符串操作非常无缝，除非你开始查看字符串的内存结构，否则很难完全理解发生了什么，我将在本章后面进行介绍，因为目前这太高级了。所以让我们从一些简单的字符串操作开始，这些操作摘录自 Strings101 应用程序项目：

```
var
  String1, String2: string;
begin
  String1 := 'hello world';
  String2 := String1;
  Show('2: ' + String1);
  Show('2: ' + String2);
  String2 := String2 + ', again';
  Show('1: ' + String1);
  Show('2: ' + String2);
end;
```

执行此代码片段后，会显示如果将两个字符串分配给相同的内容，修改其中一个不会影响另一个。也就是说，String1 不受 String2 更改的影响：

```
2: hello world
2: hello world
1: hello world
2: hello world, again
```

不过，正如我们在后续演示中会更清楚地看到的，初始赋值不会导致字符串的完整副本，复制是延迟的（再次，一种称为写时复制的功能）。

另一个需要理解的重要功能是长度是如何管理的。如果你请求字符串的长度，你会得到实际值（它存储在字符串元数据中，使得操作非常快速）。但如果你调用 SetLength，你正在分配内存，这些内存大多数情况下未初始化。这通常用于将字符串作为缓冲区传递给外部系统函数。如果你需要一个空字符串，则可以使用伪构造器（create）。最后，你可以使用 SetLength 来修剪字符串。以下代码演示了所有这些内容：

```
var
  string1: string;
begin
  string1 := 'hello world';
  Show(string1);
  Show('Length: ' + string1.Length.ToString);
  SetLength(string1, 100);
  Show(string1);
  Show('Length: ' + string1.Length.ToString);
  string1 := 'hello world';
  Show(string1);
  Show('Length: ' + string1.Length.ToString);
  string1 := string1 + string.Create(' ', 100);
  SetLength(string1, 100);
  Show(string1);
  Show('Length: ' + string1.Length.ToString);
end;
```

输出大致如下：

```
hello world
Length: 11

Length: 100
hello world
Length: 11
hello world                                                
Length: 100
```

本节我要强调的第三个概念是空字符串。当字符串的内容为空字符串时，该字符串为空。对于赋值和测试，你可以使用两个连续的引号，或特定函数：

```
var
  string1: string;
begin
  string1 := 'hello world';
  if string1 = '' then
    Show('Empty');
  else
    Show('Not empty');
  string1 := ''; // or string1.Empty;
  if string1.IsEmpty then
    Show('Empty');
  else
    Show('Not empty');
end;
```

得到以下简单输出：

```
Not empty
Empty
```

## 将字符串作为参数传递

正如我所解释的，如果将一个字符串赋值给另一个，你只是在复制引用，而内存中的实际字符串并未重复。然而，如果你编写更改该字符串的代码（且仅在那时），字符串会先被复制，然后再被修改。

当你将字符串作为参数传递给函数或过程时，会发生非常相似的情况。默认情况下，你会得到一个新引用，如果你在函数中修改字符串，更改不会影响原始字符串。如果你想要不同的行为，即在函数中修改原始字符串的能力，你需要按引用传递字符串，使用 var 关键字（就像大多数其他简单和托管数据类型一样）。

但如果你不修改作为参数传递的字符串呢？在这种情况下，你可以通过为参数使用 const 修饰符来应用实际优化。在这种情况下，编译器不会让你在函数或过程中更改字符串，但也会优化参数传递操作。事实上，const 字符串不要求函数在启动时增加字符串引用计数并在结束时减少它。虽然这些操作非常快，但执行成千上万或数百万次会给你的程序增加轻微开销。这就是为什么在函数不需要修改字符串参数值的情况下，建议将字符串作为 const 传递。

从编码角度来看，以下是三个带有不同传递方式的字符串参数的过程声明：

```
procedure ShowMsg1 (str: string);
procedure ShowMsg2 (var str: string);
procedure ShowMsg3 (const str: string);
```

## [] 的使用和字符串字符计数模式

如果你使用过 Object Pascal 或任何其他编程语言，可能知道，访问字符串的一个元素是一项关键的字符串操作，这通常通过使用方括号表示法（[]）来实现，就像访问数组的元素一样。

在 Object Pascal 中，执行这些操作有两种略有不同的方式：

- Chars [] 字符串类型助手操作（完整列表在下一节中）是一种只读字符访问，使用基于 0 的索引。
- 标准 [] 字符串运算符支持读取和写入，并可根据编译器设置使用基于 0 或基于 1 的索引。

起初，这有点令人困惑，并且确实需要一些澄清，我将在一段简短的历史备注后提供。你可以跳过此备注（如果不感兴趣），其原因是，如果不回顾随时间发生的事情，就很难理解语言为何以当前方式运行。

### 注

让我回顾一下过去，解释一下我们是如何走到今天的。在 Pascal 语言早期，字符串被视为字符数组，其中第一个元素（即数组的第 0 个元素）用于存储字符串中有效字符的数量，也就是字符串长度。在那个时代，虽然 C 语言每次都要通过查找终止符来重新计算字符串长度，但 Pascal 代码可以直接检查该字节。由于字节编号 0 用于长度，因此存储在字符串中的第一个实际字符位于位置 1。随着时间的推移，几乎所有其他语言都采用了基于 0 的字符串和数组。后来，Object Pascal 采用了基于 0 的动态数组，大多数 RTL 和组件库使用基于 0 的数据结构，字符串是一个显著的例外。在转向移动世界时，Object Pascal 语言设计师决定给予“基于 0 的字符串”优先级，允许开发人员在需要迁移现有 Object Pascal 源代码时仍然使用旧模型。不用说，这在开发者社区引发了大量争论。

如果我们想做一个比较来更好地解释索引基数的差异，可以考虑欧洲和北美楼层的计数方式（老实说，我不了解世界其他地区）。在欧洲，底层是第 0 层，第一层是其上方的楼层（有时正式标记为“地面以上一层”）。在北美，第一层是底层，第二层是地面以上第一层。换句话说，美国使用基于 1 的楼层索引，而欧洲使用基于 0 的楼层索引。对于字符串，相反，绝大多数编程语言使用基于 0 的表示法，无论它们在哪个大陆发明。

让我更好地解释一下字符串索引的情况。如我上面所述，chars[] 表示法始终使用基于 0 的索引。所以如果你写

```
var
  string1: string;
begin
  string1 := 'hello world';
  Show(string1.Chars[1]);
```

输出将是：

e

如果你使用直接的 [] 表示法，那么以下内容的输出将是什么：

Show (string1[1]);




这可能是 0 或 1，具体取决于编译器定义 $ZEROBASEDSTRING。如果这是 ON，输出将是 0，如果这是 OFF，输出将是 1。鉴于此设置是为了向后兼容而引入的，移动编译器默认将其设置为 ON，而 Windows 编译器将其设置为 OFF。我们如何处理这种差异？有几种替代方案：

- 对于新应用程序，我的建议是为所有代码（在项目选项级别）启用基于零的字符串设置，包括桌面代码，并遵循大多数编程语言使用的标准方法。

- 如果您有经过测试和验证的现有代码，当前使用经典 Pascal 1-based 表示法，请通过为所有平台禁用编译器标志将其移植到移动端。

- 确保您的代码在两种情况下都能工作，方法是抽象索引，例如使用 Low(string) 作为第一个值的索引。这将根据字符串基数的本地编译器设置返回适当的值。然而，虽然这对于您希望无论编译器设置如何都能保持可读和可用的库（如 RTL 库）来说是有意义的，但它需要一些额外工作，这在应用程序级别并非真正需要。

实现第一和第二种策略相对简单，但实现无论此设置如何都能工作的代码需要一些努力。我在介绍 for 循环的章节中这样做了，例如，当我写下：

```
var
  s: string;
  I: Integer;
begin
  s := 'Hello world';
  for I := Low(s) to High(s) do
    Show(S[I]);
```

换句话说，字符串始终具有从对同一字符串应用的 Low 函数结果到 High 函数结果的元素。如果您想了解一般情况下哪个是活动编译器设置，可以使用：

`Low(s)`

这将根据活动选项返回 0 或 1。无论如何，请始终牢记，这只是一个本地编译器设置，它决定如何解释方括号内的索引。

> **注意** 字符串就是字符串，基于零的字符串的概念完全是错误的。内存中的数据结构没有任何不同，因此您可以将任何字符串传递给使用任何基值表示法的任何函数，根本没有问题。换句话说，如果您有一个使用基于零的表示法访问字符串的代码片段，您可以将该字符串传递给使用基于一的表示法设置编译的函数。

## 连接字符串

我已经提到过，与其他语言不同，Object Pascal 完全支持直接字符串连接，这实际上是一个相当快的操作。在本章中，我将展示一些字符串连接代码，同时进行一些速度测试。稍后，在第 18 章中，我将简要介绍 TStringBuilder 类，它遵循 .NET 表示法来从不同片段组装字符串。虽然有使用 TStringBuilder 的理由，但性能不是最相关的理由（如下例所示）。

那么，我们如何在 Object Pascal 中连接字符串？只需使用 + 运算符：

```
var
str1, str2: string;
begin
str1 := 'Hello, ';
str2 := ' world';
str1 := str1 + str2;
```

请注意，我如何在赋值的左右两边都使用了 str1 变量，即向现有字符串添加更多内容，而不是赋值给一个全新的字符串。两种操作都是可能的，但向现有字符串添加内容是您可以获得不错性能的地方。

这种连接也可以在循环中完成，如以下从 LargeString 应用程序项目中提取的示例：

```
uses
Diagnostics;

const
MaxLoop = 2000000; // two million

var
str1, str2: string;
i: Integer;
t1: TStopwatch;

begin
str1 := 'Marco ';
str2 := 'Cantù';

t1 := TStopwatch.StartNew;
for i := 1 to MaxLoop do
str1 := str1 + str2;

t1.Stop;
Show('Length: ' + str1.Length.ToString);
Show('Concatenation: ' + t1.ElapsedMilliseconds.ToString);
end;
```

运行此代码后，我在 Windows 虚拟机和 Android 设备上获得了以下计时（计算机快得多）：

```
// windows (in a VM)
Length: 12000006
Concatenation: 59
// Android (Nexus 4)
Length: 12000006
Concatenation: 991
```

该应用程序项目还包含基于 TStringBuilder 类的类似代码。虽然我不想深入该代码的细节（再次，我将在第 18 章中描述该类），但我想分享实际计时，以便与刚刚显示的普通连接计时进行比较。

```
// windows (in a VM)
Length: 12000006
StringBuilder: 79
// Android (Nexus 4)
Length: 12000006
StringBuilder: 1057
```

如您所见，连接可以安全地被认为是最快的选项。

## 字符串辅助操作

鉴于字符串类型的重要性，不足为奇的是，此类型的辅助程序有一个相当长的可执行操作列表。鉴于其重要性以及这些操作在大多数应用程序中的普遍性，我认为值得仔细浏览此列表。

我按逻辑对字符串辅助操作（其中大多数有许多重载版本）进行了分组，简要描述它们的功能，考虑到它们的名称通常相当直观：

- 复制或部分复制操作，如 Copy、CopyTo、Join 和 SubString
- 字符串修改操作，如 Insert、Remove 和 Replace
- 要将各种数据类型转换为字符串，可以使用 Parse 和 Format
- 尽可能将字符串转换为各种数据类型，可以使用 ToBoolean、ToInteger、ToSingle、ToDouble 和 ToExtended，而可以使用 ToCharArray 将字符串转换为字符数组
- 使用 PadLeft、PadRight 和 Create 的一个重载版本填充字符串空格或特定字符。相反，您可以使用 TrimRight、TrimLeft 和 Trim 删除字符串一端或两端的空格
- 字符串比较和相等性测试（Compare、CompareOrdinal、CompareText、CompareTo 和 Equals）——但请记住，您也可以在某种程度上使用相等运算符和比较运算符
- 使用 LowerCase 和 UpperCase、ToLower 和 ToUpper 以及 ToUpperInvariant 更改大小写
- 使用 Contains、StartsWith 和 EndsWith 等操作测试字符串内容。在字符串中搜索可以使用 IndexOf 来查找给定字符的位置（从开头或从给定位置开始），类似的 IndexOfAny（查找字符数组中的一个元素），LastIndexOf 和 LastIndexOfAny 操作从字符串末尾向后工作，以及特殊用途操作 IsDelimiter 和 LastDelimiter
- 使用 Length 等函数访问关于字符串的一般信息，Length 返回字符数，CountChars 也考虑代理对，GetHashCode 返回字符串的哈希值，以及各种“空”测试，包括 IsEmpty、IsNullOrEmpty 和 IsNullOrWhiteSpace
- 字符串特殊操作，如 Split，它根据特定字符将字符串拆分为多个字符串，以及使用 quotedString 和 Dequoted 在字符串周围删除或添加引号
- 最后，使用 Chars[] 访问单个字符，其中方括号内是字符串元素的数字索引。这只能用于读取值（而不能更改它），并且像所有其他字符串辅助操作一样使用基于零的索引。

事实上，需要注意的是，所有字符串辅助方法都是遵循许多其他语言使用的字符串约定构建的，其中包括字符串元素从零开始并一直到字符串长度减一的概念。换句话说，所有字符串辅助操作都使用基于零的索引作为参数和返回值。

> **注意** Split 操作对 Object Pascal RTL 来说相对较新。以前常见的方法是在设置特定行分隔符后将字符串加载到字符串列表中，然后再访问单个字符串或行。Split 操作效率更高且更灵活。

鉴于可以直接应用于字符串的大量操作，我本可以创建几个项目来演示这些功能。相反，我将坚持使用几个相对简单的操作，尽管它们非常常见。





StringHelperTest 应用程序项目有两个按钮。在每个按钮中，代码的第一部分都会构建并显示一个字符串：

```
var
Str1, Str2: string;
I, NIndex: Integer;
begin
Str1 := '';
// create string
for I := 1 to 10 do
Str1 := Str1 + ' object ';
Str2:= string.Copy (Str1);
Str1 := Str2 + 'Pascal ' + Str2.Substring (10, 30);
Show(Str1);
```

注意我如何使用 Copy 函数，来创建字符串数据的唯一副本，而不是别名……即使在这个特定的演示中也不会有任何区别。末尾的 Substring 调用用于提取字符串的一部分。生成的文本是：

```
Pascal ect object object object object object object object object
Pascal ect object object Object object
```

在此初始化之后，第一个按钮具有用于搜索子字符串的代码，并使用不同的初始索引重复此类搜索，以计算给定字符串（在示例中为单个字符）的出现次数：

```
// find substring
Show('Pascal at: ' +
Str1.IndexOf ('Pascal').ToString);
// count occurrences
I := -1;
NCount := 0;
repeat
I := Str1.IndexOf('o', I + 1); // search from next element
if I >= 0 then
Inc (NCount); // found one
until I < 0;
Show('o found: ' +
NCount.ToString + ' times');
```

我知道 repeat 循环不是最简单的一种：它从负索引开始，因为任何后续搜索都从当前索引之后的索引开始；它计算出现次数；并且其终止基于这样一个事实，即如果未找到元素则返回 -1。该代码的输出是：

```
Pascal at: 70
o found: 14 times
```

第二个按钮具有用于执行搜索并替换字符串中一个或多个元素为其他内容的代码。在第一部分中，它通过复制初始部分和最终部分并在中间添加一些新文本来创建一个新字符串。在第二部分中，它使用 Replace 函数，该函数可以通过传递适当的标志（rfReplaceAll）来对多个出现进行操作。

这是代码：

```
// single replace
nIndex := str1.IndexOf('Pascal');
str1 := str1.Substring(0, nIndex) + 'object' +
  str1.Substring(nIndex + ('Pascal').Length);
Show (str1);

// multi-replace
str1 := str1.Replace('o', 'o', [rfReplaceAll]);
Show (str1);
```

由于输出相当长且不易阅读，这里我仅列出了每个字符串的中间部分：

```
...Object Pascal ect object Object...
...Object Pascal ect object Object...
...object object ect object object...
```

同样，这只是你可以使用字符串类型可用操作（通过字符串类型助手）执行的丰富字符串操作的一个最小示例。

## 更多字符串 RTL

决定按照其他编程语言中常见的操作名称来实现字符串助手的一个影响是，类型操作的名称通常与传统的 Object Pascal 名称不同（后者今天仍可作为全局函数使用）。

下表列出了一些名称不匹配的函数：

| 全局 | 字符串类型助手 |
|--------|-------------------|
| Pos | IndexOf |
| IntToStr | Parse |
| StrToInt | ToInteger |
| CharOf | Create |
| StringReplace | Replace |

> note 请记住，全局操作和 Char 助手操作之间存在很大区别：第一组在字符串内对元素进行索引时使用基于一的表示法，而后一组使用基于零的表示法（如前所述）。

这些只是字符串 RTL 中名称已更改的最常用函数，而许多其他函数仍然使用相同的名称，例如 UpperCase 或 QuotedString。System.SysUtils 单元有更多内容，特定的 System.StrUtils 单元也有许多专注于字符串操作的函数，这些函数不属于字符串助手。

System.StrUtils 单元的一些著名函数包括：

- ResemblesText，它实现了 Soundex 算法（查找发音相似但拼写不同的单词）；
- DupeString，它返回给定字符串的请求数量的副本；
- IfThen，如果条件为真则返回传递的第一个字符串，否则返回第二个字符串（我在本章前面的代码片段中使用了此函数）；
- ReverseString，它返回字符序列相反的字符串。

## 格式化字符串

虽然可以使用加号（+）运算符连接字符串并使用一些转换函数，确实可以从各种数据类型的现有值构建复杂字符串，但将数字、货币值和其他字符串格式化为最终字符串有一种不同且更强大的方法。可以通过调用 Format 函数来实现复杂的字符串格式化，这是一种非常传统但仍然极其常见的机制，不仅在 Object Pascal 中，而且在大多数编程语言中都是如此。

> note “打印格式字符串”或 printf 函数系列可以追溯到编程早期以及 FORTRAN 66、PL/I 和 ALGOL 68 等语言。今天仍在使用（并由 Object Pascal 使用）的特定格式字符串结构与 C 语言的 printf 函数相近。如需历史概述，可以参考 en.wikipedia.org/wiki/Printf_format_string。

Format 函数需要作为参数一个带有基本文本和一些占位符（由 % 符号标记）的字符串，以及一个值数组，通常每个占位符对应一个值。例如，要将两个数字格式化为字符串，可以编写：

```
Format ('First %d, second %d', [n1, n2]);
```

其中 n1 和 n2 是两个 Integer 值。第一个占位符由第一个值替换，第二个匹配第二个值，依此类推。如果占位符的输出类型（由 % 符号后的字母指示）与相应参数的类型不匹配，则会发生运行时错误。没有编译时类型检查实际上是使用 Format 函数的最大缺点。同样，传递的参数不足也会导致运行时错误。

Format 函数使用开放数组参数（一种可以包含任意数量的值或任意数据类型的参数，如第 5 章中所述）。除了使用 %d，还可以使用此函数定义的许多其他占位符，下表简要列出了这些占位符。这些占位符为给定数据类型提供默认输出。但是，可以使用进一步的格式说明符来更改默认输出。例如，宽度说明符确定输出中的固定字符数，而精度说明符指示小数位数。例如，

```
Format (' %8d', [n1]);
```

将数字 n1 转换为八个字符的字符串，将文本右对齐（使用减号（-）符号指定左对齐），并用空格填充。以下是各种数据类型的格式占位符列表：

- d (十进制) 将相应的整数值转换为十进制数字字符串。
- x (十六进制) 将相应的整数值转换为十六进制数字字符串。
- p (指针) 将相应的指针值转换为用十六进制数字表示的字符串。
- s (字符串) 将相应的字符串、字符或 PChar（指向字符数组的指针）值复制到输出字符串。
- e (科学计数法) 将相应的浮点值转换为基于科学计数法的字符串。
- f (浮点) 将相应的浮点值转换为基于浮点表示法的字符串。
- g (通用) 将相应的浮点值转换为使用浮点或科学计数法的最短可能十进制字符串。
- n (数字) 将相应的浮点值转换为浮点字符串，但也使用千位分隔符。
- m (货币) 将相应的浮点值转换为表示货币金额的字符串。转换通常基于区域设置。

查看这些转换示例的最佳方法是亲自尝试格式字符串。为了方便起见，我编写了 FormatString 应用程序项目，它允许用户为几个预定义的整数值提供格式字符串。





程序窗体在按钮上方有一个编辑框，最初保存一个简单的预定义格式字符串作为占位符（'%d - %d - %d'）。应用程序的第一个按钮允许你在编辑框中显示一个更复杂的示例格式字符串（代码对格式字符串的编辑文本进行了简单的赋值：'Value %d, Align %d, Fill %4.4d'）。第二个按钮允许你将格式应用于预定义的值，使用以下代码：

```
var
  strFmt: string;
  n1, n2, n3: Integer;
begin
  strFmt := Edit1.Text;
  n1 := 8;
  n2 := 16;
  n3 := 256;
  Show (Format ('format string: %s', [strFmt]));
  Show (Format ('Input data: [%d, %d, %d]', [n1, n2, n3]));
  Show (Format ('Output: %s', [Format (strFmt, [n1, n2, n3])]));
  Show (''); // blank line
end;
```

如果你先使用初始格式字符串显示输出，然后再使用示例格式文本显示输出（也就是说，按第二个按钮，再按第一个，然后再按第二次第二个），你应该得到如下输出：

> 格式字符串: %d - %d - %d
> 输入数据: [8, 16, 256]
> 输出: 8 - 16 - 256
> 格式字符串: Value %d, Align %4d, Fill %4.4d
> 输入数据: [8, 16, 256]
> 输出: Value 8, Align 16, Fill 0256

然而，该程序背后的思想是编辑格式字符串并对其进行实验，以查看所有可用的各种格式选项。

## 字符串的内部结构

虽然你通常可以在不了解太多内部细节的情况下使用字符串，但查看这种数据类型背后的实际数据结构很有趣。在 Pascal 语言早期，字符串最多有 255 个元素，每个元素占一个字节，并使用第一个字节（或零字节）来存储字符串长度。自那些早期时代以来已经过去了很多时间，但将关于字符串的一些额外信息作为其数据一部分存储的概念，仍然是 Object Pascal 语言的一种特定方法（与许多从 C 语言派生并使用字符串终止符概念的语言不同）。

**注意** ShortString 是传统 Pascal 字符串类型的名称，即一种由单字节字符或 AnsiChar 组成、限制为 255 个字符的字符串。ShortString 类型在桌面编译器中仍然可用，但在移动编译器中不可用。你可以使用字节的动态数组、TBytes 或简单的字节元素静态数组来表示类似的数据结构。

正如我之前提到的，字符串变量只不过是指向堆上分配的数据结构的指针。实际上，字符串中存储的值不是对数据结构开头的引用，而是对字符串第一个字符的引用，字符串元数据可从该位置的负偏移处获得。字符串类型数据的内存表示如下：

| -12 | -10 | -8 | -4 | 字符串引用地址 |
|---|---|---|---|---|
| 代码页 | 元素大小 | 引用计数 | 长度 | 字符串的第一个字符 |

第一个元素（从字符串本身开头开始倒数）是一个包含字符串长度的 Integer，第二个元素保存引用计数。进一步的字段（用于桌面编译器）是以字节为单位的元素大小（1 或 2 字节）以及较旧的基于 Ansi 的字符串类型的代码页（可在桌面编译器中使用）。

出乎意料的是，可以使用特定的低级字符串元数据函数访问其中的大多数字段，除了显而易见的 Length 函数之外：

```
function StringElementSize(const S: string): word;
function StringCodePage(const S: string): word;
function StringRefCount(const S: string): Longint;
```

例如，你可以创建一个字符串并获取一些关于它的信息，就像我在 StringMetaTest 应用程序项目中所做的那样：

```
var
  str1: string;
begin
  str1 := 'F' + string.Create ('o', 2);
  Show ('Sizeof: ' + sizeof (str1).ToString);
  Show ('Length: ' + str1.Length.ToString);
  Show ('StringElementSize: ' +
    StringElementSize (str1).ToString);
  Show ('StringRefCount: ' +
    StringRefCount (str1).ToString);
  Show ('StringCodePage: ' + StringCodePage (str1).ToString);
  if StringCodePage (str1) = DefaultUnicodeCodePage then
    Show ('Is unicode');
  Show ('Size in bytes: ' +
    (Length (str1) * StringElementSize (str1)).ToString);
  Show ('ByteLength: ' +
    ByteLength (str1).ToString);
```

**注意** 程序动态构建 'Foo' 字符串而不是赋予常量，有一个特定原因，即常量字符串的引用计数被禁用（或设置为 -1）。在演示中，我更倾向于显示引用计数的适当值，因此采用了动态字符串构建。

该程序在 Windows 上运行时产生类似于以下内容的输出：

```
SizeOf: 4
Length: 3
StringElementSize: 2
StringRefCount: 1
StringCodePage: 1200
Is Unicode
Size in bytes: 6
ByteLength: 6
```

如果在 Android 上运行相同的程序，输出如下：

```
SizeOf: 4
Length: 3
StringElementSize: 2
StringRefCount: 1
StringCodePage: 1200
Is Unicode
Size in bytes: 6
ByteLength: 6
```

UnicodeString 返回的代码页是 1200，这是存储在全局变量 DefaultUnicodeCodePage 中的一个数字。在上面的代码（及其输出）中，你可以清楚地注意到字符串变量的大小（恒为 4）、逻辑长度和以字节为单位的物理长度之间的区别。

这可以通过将每个字符的字节大小乘以字符数来获得，或者通过调用 ByteLength 来获得。但是，后者函数不支持旧桌面编译器的一些字符串类型。

## 查看内存中的字符串

查看字符串元数据的能力可以用于更好地理解字符串内存管理的工作原理，特别是与引用计数的关系。为此，我向 StringMetaTest 应用程序项目添加了一些更多代码。

该程序有两个全局字符串：MyStr1 和 MyStr2。程序将一个动态字符串赋给这两个变量中的第一个（出于前面注意中解释的原因），然后将第二个变量赋给第一个：

```
MyStr1 := string.Create(['H', 'e', 'l', 'l', 'o']);
```

```
MyStr2 := MyStr1;
```

除了操作字符串之外，程序还使用以下 StringStatus 函数显示它们的内部状态：

```
function StringStatus (const str: string): string;
begin
  Result := 'Addr: ' +
    IntToStr (Integer (Str)) +
    ', Len: ' +
    IntToStr (Length (Str)) +
    ', Ref: ' +
    IntToStr (PInteger (Integer (Str) - 8)^) +
    ', Val: ' + str;
end;
```

在 StringStatus 函数中，将字符串参数作为 const 参数传递很重要。按值传递此参数会导致副作用，即在函数执行期间字符串多一个引用。相比之下，通过引用（var）或常量（const）传递参数并不意味着对字符串的进一步引用。在此示例中，我使用了 const 参数，因为该函数不应修改字符串。

要获取字符串的内存地址（这对于确定其实际身份以及查看两个不同字符串何时引用同一内存区域很有用），我只是将字符串类型强制转换为 Integer 类型。字符串在实践中是引用，它们是指针：它们的值保存的是字符串的实际内存位置，而不是字符串本身。

用于测试字符串会发生什么情况的代码如下：

```
Show ('MyStr1 - ' + stringStatus (MyStr1));
  Show ('MyStr2 - ' + stringStatus (MyStr2));
  MyStr1[1] := 'a';
  Show ('Change 2nd char');
  Show ('MyStr1 - ' + stringStatus (MyStr1));
  Show ('MyStr2 - ' + stringStatus (MyStr2));
```

最初，你应该得到两个内容相同、内存位置相同且引用计数为 2 的字符串。

MyStr1 - 地址: 51837036, 长度: 5, 引用: 2, 值: Hello
MyStr2 - 地址: 51837036, 长度: 5, 引用: 2, 值: Hello

当应用程序更改两个字符串中的一个的值（无论更改哪一个都无关紧要）时，更新后的字符串的内存位置将发生变化。这是写时复制技术的效果。这是输出的第二部分：

更改第 2 个字符
MyStr1 - 地址: 51848300, 长度: 5, 引用: 1, 值: Hallo
MyStr2 - 地址: 51837036, 长度: 5, 引用: 1, 值: Hello





你可以自由扩展此示例，并使用 `stringStatus` 函数来探索长字符串在许多其他情况下的行为，例如多个引用、作为参数传递、赋值给局部变量等。

## 字符串与编码

如前所述，Object Pascal 中的 string 类型映射到 Unicode UTF-16 格式，每个元素占用 2 字节，并管理 BMP（基本多语言平面）之外的代理对。

不过，在许多情况下，你需要将数据保存到文件、从文件加载、通过套接字连接传输，或接收使用不同表示（如 ANSI 或 UTF-8）的连接上的文本数据。

要在不同格式（或编码）之间转换文件和内存数据，Object Pascal RTL 提供了一个实用的 `TEncoding` 类，它定义在 `System.SysUtils` 单元中，并伴有多个继承类。

> **注意** Object Pascal RTL 中还有几个其他实用的类，可用于读写文本格式的数据。例如，`TStreamReader` 和 `TStreamWriter` 类支持任何编码的文本文件。这些类将在第 18 章中介绍。

虽然我尚未介绍类和继承，但这组编码类非常易于使用，因为每种编码都已有一个为你自动创建的全局对象。

换句话说，这些编码类中的每一个对象都作为类属性在 `TEncoding` 类中可用：

```
type
TEncoding = class
...
public
class property ASCII: TEncoding read GetASCII;
class property BigEndianUnicode: TEncoding
read GetBigEndianUnicode;
class property Default: TEncoding read GetDefault;
class property Unicode: TEncoding read GetUnicode;
class property UTF7: TEncoding read GetUTF7;
class property UTF8: TEncoding read GetUTF8;
```

**注意** Unicode 编码基于 TUnicodeEncoding 类，该类使用与 string 类型相同的 UTF-16 LE（小端序）格式。而 BigEndianUnicode 则使用较少见的大端序表示。如果你不熟悉“字节序”，这是一个用于指示构成代码点（或任何其他数据结构）的两个字节顺序的术语。小端序将最高有效字节放在前面，而大端序将最高有效字节放在最后。更多信息，请参阅 en.wikipedia.org/wiki/Endianness。

同样，与其在此书的这个阶段探讨这些类的一般用法（这有点困难），不如专注于几个实际示例。TEncoding 类具有将 Unicode 字符串读写到字节数组并执行适当转换的方法。

为了通过 TEncoding 类演示 UTF 格式转换，同时保持示例简单且专注，我在 EncodingTest 应用程序项目中避免了使用文件系统，而是使用一些特定数据在内存中创建了一个 UTF-8 字符串，并通过单个函数调用将其转换为 UTF-16：

```
var
  utf8string: TBytes;
  utf16string: string;
begin
  // process utf8data
  SetLength (Utf8String, 3);
  utf8String[0] := ord ('a'); // single byte ANSI char < 128
  utf8String[1] := $C9; // double byte, reversed latin a
  utf8String[2] := $90;
  utf16string := TEncoding.UTF8.GetString(Utf8String);
  Show ('Unicode: ' + utf16string);
end;
```

输出应为：

```
| Unicode: ae
```

为了更好地理解转换和表示之间的差异，我添加了以下代码：

```
Show ('utf8 bytes:');
for AByte in Utf8String do
  Show (AByte.ToString);
Show ('utf16 bytes:');
UniBytes := TEncoding.Unicode.GetBytes (Utf16String);
for AByte in UniBytes do
  Show (AByte.ToString);
```

这段代码会生成两种字符串表示的内存转储（十进制值），即 UTF-8（一个单字节和一个双字节代码点）和 UTF-16（两个代码点均为 2 字节）：

```
| utf8 bytes:
97
201
144
utf16 bytes:
97
0
80
2
```

请注意，对于 UTF-8，直接字符到字节的转换仅适用于 ANSI-7 字符，即值不超过 127 的字符。对于更高级别的 ANSI 字符，没有直接映射，你必须使用特定编码进行转换（不过这在处理多字节 UTF-8 元素时会失败）。因此，以下两种情况都会产生错误输出：

```
// error: cannot use char > 128
Utf8string[0] := ord ('à');
Utf16string := TEncoding.UTF8.GetString(Utf8string);
Show ('wrong high ANSI: ' + Utf16string);
// try different conversion
Utf16string := TEncoding.ANSI.GetString(Utf8string);
Show ('wrong double byte: ' + Utf16string);
// output
Wrong high ANSI:
Wrong double byte: â€
```

编码类允许双向转换，因此在此示例中，我正在从 UTF-16 转换为 UTF-8，对 UTF-8 字符串进行一些处理（鉴于该格式的可变长度特性，这需要小心进行），然后再转换回 UTF-16：

```
var
  Utf8String: TBytes;
  Utf16string: string;
  I: Integer;
begin
  Utf16string := 'This is my nice string with à and ℃';
  Show ('Initial: ' + Utf16string);
  Utf8String := TEncoding.UTF8.GetBytes(Utf16string);
  for I := 0 to High(Utf8String) do
    if Utf8String[I] = ord('?') then
      Utf8String[I] := Ord('!');
  Utf16string := TEncoding.UTF8.GetString(Utf8string);
  Show ('Final: ' + Utf16string);
end.
```

输出为：

```
Initial: This is my nice string with à and ℃
Final: This Is My niCe StRinG WiTh à and ℃
```

## 其他字符串类型

虽然 string 数据类型是表示字符串最常见且使用最广泛的类型，但 Object Pascal 桌面编译器过去和现在都拥有多种字符串类型。其中一些类型也可用于移动应用程序，在那里你可以直接使用 `bytes` 来操作具有 1 字节表示的字符串，如上一节所述的应用程序项目所示。

过去使用过 Object Pascal 的开发人员可能有大量基于这些预 Unicode 类型（或直接管理 UTF-8）的代码，但现代应用程序确实需要全面的 Unicode 支持。此外，虽然某些类型（如 UTF8String）在桌面编译器和移动编译器中都可用，但其 RTL 支持有限。建议使用标准的 Unicode 字符串。

关于 Object Pascal 移动编译器最初缺少 AnsiString 和 UTF8String 等原生类型，一直有很多讨论和批评。在 Delphi 10.1 Berlin 中，UTF8String 类型和低级 RawByteString 类型已被正式重新引入。仍然值得考虑的是，几乎没有其他编程语言拥有多于一个原生或内置字符串类型。多种字符串类型更难掌握，可能会导致不想要的副作用（例如大量自动转换调用会减慢程序速度），并且维护所有字符串管理和处理函数的多个版本成本很高。

### UCS4String 类型

一个有趣但很少使用的字符串类型是 UCS4String 类型，它在所有编译器中都可用。这只是字符串的 UTF32 表示，即 UTF32Char 元素数组，或 4 字节字符。如前所述，这种类型的原因在于它提供了所有 Unicode 代码点的直接表示。明显的缺点是，这样的字符串占用的内存是 UTF-16 字符串的两倍（而 UTF-16 字符串本身又占用 ANSI 字符串的两倍内存）。

虽然这种数据类型可以在特定情况下使用，但它不太适合一般情况。此外，这种类型不支持写时复制，也没有任何真正的系统函数和过程来处理它。

虽然 UCS4String 保证每个 Unicode 代码点对应一个 UTF32Char，但它不能保证每个图素（或“视觉字符”）对应一个 UTF32Char。

## 较旧的字符串类型

如前所述，Object Pascal 编译器的桌面版本支持一些较旧的传统字符串类型。其中一些字符串类型从 Delphi 10.1 Berlin 开始也可用于移动编译器。这些较旧的字符串类型包括：

- shortString 类型，对应原始 Pascal 语言字符串类型。这些字符串限制为 255 个字符。短字符串的每个元素类型为 ANSICHAR（该类型仅在桌面编译器中可用）。仅在桌面编译器中可用。

- ANSIString 类型，对应可变长度字符串。这些字符串动态分配、引用计数，并使用写时复制技术。这些字符串的大小几乎无限（可存储多达两亿个字符！）。该字符串类型也基于 ANSIChar 类型。仅在桌面编译器中可用，因为 ANSI 表示特定于 Windows。

- WideString 类型在表示上类似于 2 字节 Unicode 字符串，基于 Char 类型，但与标准 string 类型不同，它不使用写时复制，并且在内存分配方面效率较低。如果你想知道它为何被添加到语言中，原因是为了与 Microsoft COM 架构中的字符串管理兼容。仅在桌面编译器中可用。

- UTF8String 是基于可变字符长度 UTF-8 格式的字符串。如前所述，该类型的运行时库支持有限。桌面和移动编译器均可用，可用于直接操作 UTF8 字符串数据。

- RawByteString 是一个没有设置代码页的字符数组，系统永远不会对其进行字符转换（因此在逻辑上类似于 TBytes 结构，但允许一些字节数组目前缺少的直接字符串操作）。桌面和移动编译器均可用，但应很少使用。

- 一种字符串构造机制，允许你定义与特定 ISO 代码页关联的 1 字节字符串，这是预 Unicode 时代的遗留物，仅在桌面编译器中可用。

同样，所有这些字符串类型都可以在桌面编译器中使用，但仅出于向后兼容的原因而提供。目标是尽可能使用 Unicode、TEncoding 和其他现代字符串管理技术。





# 第二部分：Object Pascal 中的面向对象编程

许多现代编程语言都支持某种形式的*面向对象编程*（OOP）范式。其中许多使用基于类的范式，该范式基于三个基本概念：

- 类，具有公共接口和私有数据结构的数据类型，实现封装；这些数据类型的实例通常称为对象，
- 类可扩展性或继承，即在不修改原数据类型的情况下扩展其新功能的能力，
- 多态性或后期绑定，即能够使用统一接口引用不同类的对象，并仍按其特定类型定义的方式对对象进行操作。

> note 其他语言（如 IO、JavaScript、Lua 和 Rebol）使用基于原型的面向对象范式，其中对象可以从其他对象创建，而不是从类创建，具体取决于对象的创建方式。它们确实提供了一种继承形式，但继承自另一个对象而非类，并且具有可用于实现多态性的动态类型，尽管方式可能相当不同。

即使不深入了解面向对象编程，你也可以编写 Object Pascal 应用程序。在创建新窗体、添加新组件和处理事件时，IDE 会自动为你准备大部分相关代码。但了解语言及其实现的细节，将帮助你精确理解系统正在做什么，并使你能够完全掌握该语言。

你还将能够在应用程序中创建复杂的架构，甚至整个库，并拥抱和扩展开发环境附带的组件。

本书第二部分专注于核心面向对象编程（OOP）技术。本部分的目的既是教授 OOP 的基本概念，又详细说明 Object Pascal 如何实现这些概念，并将其与其他类似的 OOP 语言进行比较。

## 第二部分摘要

- 第 7 章：对象
- 第 8 章：继承
- 第 9 章：异常处理
- 第 10 章：属性和事件
- 第 11 章：接口
- 第 12 章：操作类
- 第 13 章：对象和内存

## 07：对象

即使你不详细了解面向对象编程（OOP），本章也将介绍每个关键概念。如果你已经精通 OOP，可能可以相对快速地浏览材料，并专注于 Object Pascal 语言的特点，与你可能已经了解的其他语言进行比较。

Object Pascal 对 OOP 的支持与 C# 和 Java 等语言有很多相似之处，也与 C++ 及其他静态和强类型语言有一些相似之处。相反，动态语言倾向于提供不同的 OOP 解释，因为它们以更宽松和灵活的方式处理类型系统。

> note C# 与 Object Pascal 之间许多概念上的相似之处，归因于两种语言拥有相同的设计师 Anders Hejlsberg。他是 Turbo Pascal 编译器、Delphi 的 Object Pascal 第一个版本的原始作者，后来移居微软并设计了 C#（以及最近的 JavaScript 派生语言 TypeScript）。你可以在附录 A 中阅读更多关于 Object Pascal 语言历史的内容。

## 介绍类和对象

类和对象是 Object Pascal 和其他 OOP 语言中常用的两个术语。然而，由于它们经常被误用，让我们从一开始就确保对它们的定义达成一致：

- 类是一种用户定义的数据类型；它定义状态（或表示）和一些操作（或行为）。换句话说，类具有一些内部数据和一些方法，以过程或函数的形式存在。类通常描述许多相似对象的特征和行为，尽管也有专门用于单个对象的特殊用途类。
- 对象是类的实例，即类所定义的数据类型的变量。对象是实际实体。当程序运行时，对象会占用一些内存用于其内部表示。

对象与类之间的关系与任何其他变量及其数据类型之间的关系相同。只是在这种情况下，变量有一个特殊的名称。

> OOP 术语可以追溯到最早采用该模型的几种语言，例如 Smalltalk。然而，大部分原始术语后来被过程式语言中使用的术语所取代。因此，虽然类和对象等术语仍然常用，但你通常会听到“调用方法”这一术语，而不是原始术语“向接收者（对象）发送消息”。一份关于 OOP 行话及其随时间演变的完整详细指南可能很有趣，但会占用本书过多篇幅。

## 类的定义

在 Object Pascal 中，你可以使用以下语法定义新的类数据类型（TDate），包含一些局部数据字段（Month、Day、Year）和一些方法（SetValue、LeapYear）：

```
type
  TDate = class
    Month, Day, Year: Integer;
    procedure SetValue (m, d, y: Integer);
    function LeapYear: Boolean;
  end;
```

> 我们已经看到记录的类似结构，在定义方面与类非常相似。在内存管理和其他方面存在差异，本章后面将详细说明。不过，从历史上看，在 Object Pascal 中，此语法最初用于类，后来又移植回记录。

Object Pascal 的惯例是为你编写的每个类的名称使用字母 T 作为前缀，就像任何其他类型一样（T 实际上代表 Type）。这只是一个惯例——对编译器来说，T 只是一个像其他字母一样的字母——但它非常普遍，遵循它会使其他程序员更容易理解你的代码。

与其他语言不同，Object Pascal 中的类定义不包括方法的实际实现（或定义），而仅包括其签名（或声明）。这使得类代码更加紧凑，并且可读性显著提高。

> note 虽然看起来访问方法的实际实现可能更耗时，但编辑器允许你使用 Shift 与上下箭头键的组合，在方法声明及其实现之间来回导航。此外，在编写类定义后，你可以让编辑器使用类完成（在光标位于类定义内时按 Ctrl-C 键）生成方法定义的骨架。

还要记住，除了编写类的定义（包含其字段和方法）之外，你还可以编写类的声明。这只有类名，如下所示：

```
type
  TMyDate = class;
```

此类声明的原因在于，你可能需要让两个类互相引用。由于在 Object Pascal 中，你不能在定义符号之前使用它，因此要引用尚未定义的类，你需要一个声明。我写下以下代码片段只是为了向你展示语法，而不是说它有任何意义：

```
type
  THusband = class;
  TWife = class
    husband: THusband;
  end;
  THusband = class
    wife: TWife;
  end;
```

你会在实际代码中遇到类似的交叉引用，这就是为什么牢记此语法很重要。请注意，与方法一样，在单元中声明的类必须在同一单元中稍后完全定义。

## 其他 OOP 语言中的类

作为比较，以下是使用更合适的命名规则编写的 C# 和 Java 中的 TDate 类（在此简化情况下两者碰巧相同），省略了方法代码：

```
// C# and Java language
class Date
{
	int month;
	int day;
	int year;
	void setvalue (int m, int d, int y)
	{
		// code
	}
	bool leapyear()
	{
		// code
	}
}
```

在 Java 和 C# 中，方法代码位于类定义内，而在 Object Pascal 中，类中声明的方法应在包含类定义的同一单元的实现部分中完全定义。换句话说，在 Object Pascal 中，类始终在一个单元中完全定义（当然，一个单元可以包含多个类）。相比之下，虽然在 C# 中方法像在 Object Pascal 中一样分别实现，但包含类定义的头文件与包含方法代码的实现文件之间没有严格的对应关系。相应的 C++ 类如下所示：

```
// C++ language
class Date
{
	int month;
	int day;
	int year;
	void setvalue (int m, int d, int y);
	BOOL leapyear();
}
```





## 类方法

像记录类型一样，当你定义方法代码时，需要指明该方法属于哪个类（本例中为 TDate 类），方法是使用类名作为前缀并采用点表示法，如下面的代码所示：

```
procedure TDate.SetValue(m, d, y: Integer);
begin
  Month := m;
  Day := d;
  Year := y;
end;
function TDate.IsLeapYear: Boolean;
begin
  // call IsLeapYear in SysUtils.pas
  Result := IsLeapYear (Year);
end;
```

与大多数将方法定义为函数的其他面向对象语言不同，Object Pascal 将过程和函数的核心区别（取决于是否有返回值）也应用于方法。C++ 中的情况并非如此，在 C++ 中，单独定义的方法实现看起来如下：

```
// C++ method
void Date::setValue(int m, int d, int y)
{
  month = m;
  day = d;
  year = y;
};
```

## 创建对象

与其他流行语言进行此比较后，让我们回到 Object Pascal，看看如何使用类。定义类后，我们可以创建该类型的对象并按以下代码片段使用它（本节中所有代码均摘自 Dates1 应用程序项目）：

```
var
  ADay: TDate;
begin
  // create
  ADay := TDate.Create;
  // use
  ADay.SetValue (1, 1, 2016);
  if ADay.IsLeapYear then
    Show ('Leap year: ' + IntToStr (ADay.year));
```

所使用的表示法并不特别，但很强大。我们可以编写一个复杂函数（例如 LeapYear），然后像访问原始数据类型一样访问每个 TDate 对象的其值。请注意，ADay.LeapYear 是一个类似于 ADay.Year 的表达式，尽管第一个调用是函数调用，第二个是直接数据访问。如第 10 章中所述，Object Pascal 用于访问属性的表示法再次相同。

**note** 在大多数基于 C 语言语法的编程语言中，无参数方法的调用需要括号，例如 ADay.LeapYear()。这种语法在 Object Pascal 中也是合法的，但很少使用。无参数方法通常不带括号调用。这与许多语言非常不同，在这些语言中，不带括号的函数或方法引用会返回函数地址。如第 4 章“过程类型”部分中所述，Object Pascal 使用相同的表示法来调用函数或读取其地址，具体取决于表达式的上下文。

上面代码片段的输出相当简单：

```
Leap year: 2016
```

再次，让我将对象创建与其他编程语言中编写的类似代码进行比较：

```
// C# and Java languages (object reference model)
ADay aDay = new Date();
// C++ language (two alternative styles)
Date aDay; // local allocation
Date* aDay = new Date(); // "manual" reference
```

## 对象引用模型

在某些面向对象语言（如 C++）中，声明类类型的变量会创建该类的一个实例（与 Object Pascal 中记录的情况或多或少相同）。局部对象的内存从堆栈中获取，并在函数终止时释放。但在大多数情况下，你需要显式使用指针和引用来更灵活地管理对象的生命周期，这会增加大量额外的复杂性。

相反，Object Pascal 语言基于对象引用模型，与 Java 或 C# 完全相同。其理念是，每个类类型的变量并不持有带有数据的对象的实际值（例如，用于存储日期、月份和年份）。相反，它只包含一个引用或指针，以指示实际对象数据存储的内存位置。

在我看来，采用对象引用模型是编译器团队在语言早期做出的最佳设计决策之一，当时这种模型在编程语言中并不常见（事实上，当时 Java 尚未推出，C# 也不存在）。

这就是为什么在这些语言中，你需要显式创建对象并将其赋值给变量，因为对象不会自动初始化。换句话说，当你声明变量时，你不会在内存中创建对象，只是为对象引用保留内存位置。对象实例必须手动且显式地创建，至少对于你定义的类的对象是这样。（不过在 Object Pascal 中，你放置在窗体上的组件的实例由运行时库自动构建。）

在 Object Pascal 中，要创建对象实例，我们可以调用其特殊的 Create 方法，它是类本身定义的构造函数或另一个自定义构造函数。代码如下：

```
ADay := TDate.Create;
```

如你所见，构造函数应用于类（类型），而不是对象（变量）。这是因为你要求类创建其类型的新实例，结果是一个新对象，你通常将其赋值给变量。

Create 方法来自哪里？它是类 TObject 的构造函数，所有其他类都从中继承，因此它是通用可用的。不过，向你的类添加自定义构造函数非常常见，我们将在本章后面看到。

## 释放对象和 ARC

在使用对象引用模型的语言中，你需要一种在使用对象之前创建它的方法，还需要一种在不再需要对象时释放其占用内存的手段。如果不释放对象，你最终会用不再需要的对象填满内存，造成所谓的内存泄漏问题。为了解决这个问题，基于虚拟执行环境（或虚拟机）的 C# 和 Java 等语言采用垃圾回收。虽然这使开发人员的生活更轻松，但这种方法存在一些与性能相关的复杂问题，这些问题在解释 Object Pascal 时并不真正相关。尽管这些问题很有趣，但我不想在这里深入探讨。

在 Object Pascal 中，你通常通过调用其特殊的 Free 方法（同样是 TObject 的方法，每个类都可用）来释放对象的内存。Free 在调用其析构函数（可以包含特殊的清理代码）后将对象从内存中删除。因此，你可以像下面这样完成上面的代码片段：

```
var
  ADay: TDate;
begin
  // create
  ADay := TDate.Create;
  // use
  ...
  // free the memory
  ADay.Free;
end;
```

虽然这是标准方法，但组件库添加了对象所有权等概念，以显著减轻手动内存管理的影响，使其成为相对容易处理的问题。

为了进一步简化内存管理，面向移动平台的 Object Pascal 编译器引入了一种称为自动引用计数（或 ARC）的附加机制。ARC 模型使用引用计数和其他一些高级技术来自动释放不再需要的对象（或没有引用指向的对象）。因此，在这些平台上，调用 Free 释放对象通常是多余的；当上述代码执行到 end 语句时，ADay 变量超出作用域，引用的对象会被自动删除。无论如何，如果你在代码中保留 Free 语句，它完全无害，桌面和移动编译器都能正常工作。

**note** 自动引用计数（ARC）是 Objective-C 和 Swift（Apple Xcode 中的首选语言）中 iOS 开发的标准内存管理技术。Object Pascal 从该模型中借鉴了包括弱引用在内的其他元素，但以几种方式对其进行了扩展，并具有非常高效的实现。

关于内存管理和 ARC，你还需要知道更多内容，但考虑到这是一个相当重要且不简单的话题，我决定在此仅提供简要介绍，并有一个专门的章节聚焦于此话题，即第 13 章。在该章中，我将详细介绍每个平台使用的不同技术以及跨平台适用的技术。

## 什么是 nil？

如前所述，变量可以引用给定类的对象。但它可能尚未初始化，或者它曾经引用的对象可能不再可用。这时可以使用 nil。这是一个常量值，表示变量是


未分配给任何对象（或者它被分配给一个 0 内存位置）。当类类型的变量没有值时，你可以这样初始化它：

```
AObj := nil;
```

要检查对象是否已被赋值给变量，你可以编写以下任一表达式：

```
if AObj <> nil then ...
if Assigned(AObj) then ...
```

不要犯将 nil 赋值给对象以将其从内存中移除的错误。将对象设置为 nil 和释放它是两种不同的操作，至少在桌面编译器上是这样（ARC 会让事情有点不同，当你将引用设置为 nil 时，它可能会释放对象）。因此，你通常需要既释放对象又将其引用设置为 nil，或者调用一个一次性完成这两个操作的特殊过程，称为 FreeAndNil。再说一遍，更多信息和一些实际演示将在第 13 章中介绍。

## 内存中的记录与类

如前所述，记录与对象之间的主要区别之一与其内存模型有关。记录类型变量使用本地内存，默认按值作为参数传递给函数，并且在赋值时具有“按值复制”的行为。这与类类型变量形成对比，后者分配在动态内存堆上，按引用传递，并且在赋值时具有“按引用复制”的行为（因此复制的是内存中同一对象的引用，而不是实际数据）。

**注意** 这种不同的内存管理的一个后果是，记录缺乏继承和多态性，这两个特性我们将在下一章中重点介绍。

例如，当你在堆栈上声明一个记录变量时，可以立即开始使用它，而无需调用其构造函数。这意味着与常规对象相比，记录变量在内存管理器上更精简（也更高效），因为它们不参与动态内存和 ARC 的管理。这些是使用记录而非对象来处理小型简单数据结构的关键原因。

关于记录和对象作为参数传递方式的区别，请考虑默认情况下会对表示记录的内存块（包括其所有数据）或对象的引用进行完整副本（而数据不会被复制）。当然，你可以使用 var 或 const 记录参数来修改传递记录类型参数的默认行为。

## 私有、受保护和公有

一个类可以拥有任意数量的数据字段和任意数量的方法。然而，为了良好的面向对象方法，数据应该隐藏（或封装）在使用它的类内部。例如，当你访问一个日期时，单独更改日期的日值是没有意义的。事实上，更改日期的日值可能会导致无效日期，例如 2 月 30 日。使用方法来访问对象的内部表示可以限制生成错误情况的风险，因为方法可以检查日期是否有效，如果无效则拒绝修改新值。适当的封装尤其重要，因为它让类编写者在未来版本中修改内部表示拥有自由。

封装的概念非常简单：只需将类视为一个带有小部分可见内容的“黑盒”。可见部分称为类接口，允许程序的其他部分访问和使用该类的对象。然而，当你使用对象时，其大部分代码是隐藏的。你很少知道对象具有什么内部数据，并且通常无法直接访问数据。相反，你使用方法来访问对象的数据或对其进行操作。

使用私有和受保护成员的封装是面向对象解决经典编程目标（称为信息隐藏）的方案。

Object Pascal 有三个基本访问（或可见性）说明符：private、protected 和 public。第四个说明符 published 将在第 10 章中讨论。以下是三个基本说明符：

- private 访问说明符表示类中不可在声明该类的单元（源代码文件）之外访问的字段和方法。
- public 访问说明符表示可以从程序的任何其他部分以及定义它们的单元中自由访问的字段和方法。
- protected 访问说明符用于指示可见性有限的方法和字段。只有当前类及其派生类（或子类）可以访问受保护的元素。我们将在下一章的“受保护字段和封装”部分再次讨论此关键字。

注意 语言中添加了另外两个访问说明符，strict private 和 strict protected，以匹配其他面向对象语言的行为。它们将很快讨论。这里未列出它们，是因为尽管它们有各自的作用，但使用得并不非常普遍。

通常，类的字段应该是 private；方法通常是 public。然而，情况并非总是如此。如果方法仅在内部用于执行某些部分操作，则可以是 private 或 protected。如果你非常确定字段的类型定义不会更改，并且可能希望在派生类中直接操作它们（如下一章所述），则字段可以是 protected，尽管这很少被推荐。

作为一般规则，你应始终避免公有字段，并通常通过属性公开对数据的直接访问，我们将在第 10 章中详细介绍。属性是其他面向对象语言封装机制的扩展，在 Object Pascal 中非常重要。

如前所述，访问说明符仅限制单元外部的代码访问在该单元中声明的类的某些成员。这意味着如果两个类在同一个单元中，则它们的私有字段没有保护，这将在下一节中更详细地介绍。

## 私有数据示例

作为使用这些访问说明符实现封装的示例，请考虑 TDate 类的这个新版本：

```
type
  TDate = class
  private
    Month, Day, Year: Integer;
  public
    procedure SetValue (m, d, y: Integer);
    function LeapYear: Boolean;
    function GetText: string;
    procedure Increase;
  end;
```

在这个版本中，字段现在被声明为 private，并且有一些新方法。第一个是 GetText，它是一个返回带有日期的字符串的函数。你可能会考虑添加其他函数，例如 GetDay、GetMonth 和 GetYear，它们只是返回相应的私有数据，但类似的直接数据访问函数并不总是需要。为每个字段提供访问函数可能会降低封装性，削弱抽象性，并使以后修改类的内部实现变得更加困难。只有当访问函数是你正在实现的类的逻辑接口的一部分时，才应该提供它们，而不只是因为有匹配的字段。

第二个新方法是 Increase 过程，它将日期增加一天。这远非简单，因为你需要考虑各个月份的不同长度以及闰年和平年。为了使编写代码更容易，我将把类的内部实现更改为使用 Object Pascal TDateTime 类型进行内部实现。因此，实际类将更改为以下代码，你可以在 Dates2 应用程序项目中找到：

```
type
  TDate = class
  private
    FDate: TDateTime;
  public
    procedure SetValue (m, d, y: Integer);
    function LeapYear: Boolean;
    function GetText: string;
    procedure Increase;
  end;
```

请注意，由于唯一的更改在类的 private 部分，你不需要修改任何使用它的现有程序。这就是封装的优势！

注意 在这个类的新版本中，（唯一的）字段标识符以字母 "F" 开头。这是 Object Pascal 中相当常见的约定，我将在本书中经常使用。虽然这是官方风格，但还有另一种替代且常用的约定，即使用小写字母 "f" 作为字段前缀。

为结束本节，让我通过列出类方法的源代码来完成项目描述，这些方法依赖于一些系统函数来将日期映射到内部结构及其反过来：

```
procedure TDate.SetValue (m, d, y: Integer);
begin
  FDate := EncodeDate (y, m, d);
end;
function TDate.GetText: string;
begin
  Result := DateToStr (FDate);
end;
procedure TDate.Increase;
begin
  FDate := FDate + 1;
end;
```




```pascal
function TDate.LeapYear: Boolean;
begin
  // call IsLeapYear in SysUtils and YearOf in DateUtils
  Result := IsLeapYear(YearOf(fDate));
end;
```

另请注意，使用该类的代码已不能再引用 Year 值，而只能返回其方法允许的日期对象信息：

```pascal
var ADay: TDate;
begin
  // create
  ADay := TDate.Create;

  // use
  ADay.SetValue(1, 1, 2016);
  ADay.Increase;

  if ADay.LeapYear then
    Show('Leap year: ' + ADay.GetText);

  // free the memory (for non ARC platforms)
  ADay.Free;
end;
```

输出与之前差不多：

| 输出 |
|------|
| 闰年：1/2/2016 |

## 当 Private 真正私有时

我已经提到过，与大多数其他面向对象语言不同，在 Object Pascal 中，类访问说明符（如 private 和 protected）仅限制来自类所在单元外部代码对给定类成员的访问。换句话说，任何在同一单元中编写的全局函数或类方法都可以访问该单元中任何类的私有数据。为了克服这一异常（与其他语言以及与封装概念相比），该语言还引入了 strict private 和 strict protected 说明符。

这两个说明符的工作方式可能符合你的预期，也符合大多数其他面向对象语言的惯例，这意味着即使在同一单元中，其他类也不能访问类的 strict private 符号，只有在继承自该类时才能访问 strict protected 符号。

尽管这些严格的访问说明符提供了更好、更安全的封装实现，但大多数 Object Pascal 开发者倾向于使用经典的宽松版本，并简单地避免在其代码中绕过规则。

> 注 C++ 语言具有友元类的概念，即允许访问另一个类私有数据的类。按照此术语，我们可以说在 Object Pascal 中，同一单元中的所有类都自动被视为友元类。

## 封装与窗体

封装的关键思想之一是减少程序使用的全局变量数量。全局变量可以从程序的每个部分访问。因此，对全局变量的更改会影响整个程序。另一方面，当你更改类中某个字段的表示时，只需更改引用该字段的该类某些方法的代码，无需更改其他内容。因此，我们可以说信息隐藏是指封装变更。

让我用一个实际示例来澄清这个想法。当你有一个包含多个窗体的程序时，可以通过在窗体单元的 interface 部分将其声明为全局变量，使某些数据对每个窗体都可用：

```pascal
var
  Form1: TForm1;
  nClicks: Integer;
```

这可行，但有两个问题。首先，数据（nClicks）与特定窗体实例无关，而是与整个程序相关。如果你创建两个相同类型的窗体，它们将共享数据。如果你希望每个相同类型的窗体都有自己的数据副本，唯一的解决方案是将其添加到窗体类中：

```pascal
type
  TForm1 = class(TForm)
  public
    nClicks: Integer;
  end;
```

第二个问题是，如果你将数据定义为全局变量或窗体的公共字段，那么将来在不影响使用该数据的代码的情况下，就无法修改其实现。例如，如果你只需要从其他窗体读取当前值，可以将数据声明为 private 并提供一个读取值的方法：

```pascal
type
  TForm1 = class(TForm)
    // components and event handlers here
  public
    function GetClicks: Integer;
  private
    nClicks: Integer;
  end;
```

```pascal
function TForm1.GetClicks: Integer;
begin
  Result := nClicks;
end;
```

更好的解决方案是为窗体添加一个属性，我们将在第 10 章中看到。你可以通过打开 Clickscount 应用程序项目来尝试此代码。简而言之，该项目的窗体顶部有两个按钮和一个标签，表面大部分为空，供用户单击（或轻触）。在这种情况下，计数会增加，标签会用新值更新：

```pascal
procedure TForm1.FormMouseDown(Sender: TObject; Button: TMouseButton;
  Shift: TShiftState; X, Y: Single);
begin
  Inc(nClicks);
  Label1.Text := nClicks.ToString;
end;
```

你可以在图 7.1 中看到该应用程序的运行情况。该项目的窗体还有两个按钮，一个用于创建相同类型的新窗体，另一个用于关闭它（以便将焦点返回给前一个窗体）。

图 7.1：ClicksCount 应用程序项目的窗体，显示在窗体上的单击或轻触次数（通过私有窗体数据跟踪）。

![](img/47bdac4d840fa912ac17517f9e6c54fe_211_0.png)

这样做是为了强调同一窗体类型的不同实例各自拥有自己的单击次数。以下是两个方法的代码：

```pascal
procedure TForm1.Button1Click(Sender: TObject);
var
  NewForm: TForm1;
begin
  NewForm := TForm1.Create(Application);
  NewForm.Show;
end;

procedure TForm1.Button2Click(Sender: TObject);
begin
  Close;
end;
```

## Self 关键字

我们已经看到，方法与过程和函数非常相似。真正的区别在于，方法有一个额外的隐式参数。这是对当前对象（即应用该方法的对象）的引用。在方法中，你可以使用 self 关键字引用此参数——即当前对象。

当你创建同一类的多个对象时，需要这个额外的隐藏参数，以便每次将方法应用到其中一个对象时，该方法只会操作其自身的数据，而不会影响其他同类对象。

> 我们在第 5 章讨论记录时，已经见过 self 关键字的作用。该概念及其实现非常相似。同样，从历史上看，self 首先为类引入，后来在向此数据结构添加方法时，又扩展到了记录。

例如，在前面列出的 TDate 类的 SetValue 方法中，我们只是使用 Month、Year 和 day 来引用当前对象的字段，你可以将其表示为：

```
Self.Month := m;
Self.Day := d;
```

这实际上是 Object Pascal 编译器翻译代码的方式，而不是你应该编写的方式。Self 关键字是编译器使用的基本语言结构，但有时程序员也会使用它来解决名称冲突，并使棘手的代码更易读。

> **注** C++、Java、C# 和 JavaScript 语言都有基于 this 关键字的类似特性。但是，在 JavaScript 中，在方法中使用 this 引用对象字段是强制性的，而 C++、C# 和 Java 则不是。

关于 self，你真正需要知道的是，调用方法的技术实现与调用通用子程序不同。方法有那个额外的隐藏参数 self。由于所有这些都在幕后发生，你目前不需要知道 self 的工作原理。

需要知道的第二件事是，你可以显式使用 self 来引用当前对象本身，例如将当前对象作为参数传递给另一个函数。

## 动态创建组件

作为我刚才提到的示例，当你需要在窗体的某个方法中显式引用当前窗体时，通常会使用 self 关键字。

典型示例是在运行时创建组件，此时必须将组件的所有者传递给其 Create 构造函数，并将相同值赋给其 Parent 属性。在这两种情况下，你都需要将当前窗体对象作为参数或值提供，而最好的方法是使用 self 关键字。

> **注** 组件的所有权表示两个对象之间的生命周期和内存管理关系。当组件的所有者被释放时，组件也会被释放。父控件关系是指可视控件在其表面上承载子控件。

为了演示这种代码，我编写了 CreateComps 应用程序项目。该应用程序有一个没有组件的简单窗体，以及其 OnMouseDown 事件的处理程序，该处理程序还将鼠标单击的位置作为参数接收。我需要这些信息来在该位置创建一个按钮组件。以下是该方法的代码：

```pascal
procedure TForm1.FormMouseDown(Sender: TObject;
  Button: TMouseButton; Shift: TShiftState; X, Y: Integer);
var
  Btn: TButton;
begin
  Btn := TButton.Create(Self);
  Btn.Parent := Self;
  Btn.Position.X := X;
  Btn.Position.Y := Y;
  Btn.Height := 35;
  Btn.Width := 135;
```



```
Btn.Text := Format ('At %d, %d', [X, Y]);
end;
```

请注意，需要将 FMX.StdCtrls 单元添加到 uses 语句中，才能编译此事件处理程序。

此代码的效果是在鼠标单击位置创建按钮，并带有指示确切位置的标题，如图 7.2 所示。在上述代码中，请特别注意 Self 关键字的用法，它既作为 Create 方法的参数，也作为 Parent 属性的值。

图 7.2：CreateComps 应用程序项目示例在移动设备上的输出

![](img/47bdac4d840fa912ac17517f9e6c54fe_214_0.png)

编写类似于您刚才看到的代码的过程时，您可能会想使用 Form1 变量而不是 Self。在此特定示例中，该更改不会产生任何实际差异（尽管这不是良好的编码实践），但如果存在多个窗体实例，使用 Form1 确实是一个错误。

事实上，如果 Form1 变量引用的是正在创建的该类型窗体（通常是第一个），并且您创建了同一窗体类型的两个实例，那么单击任何后续窗体时，新按钮始终会显示在第一个窗体中。其所有者和 Parent 将是 Form1，而不是用户单击的窗体。

一般来说，在需要当前对象时编写引用同一类特定实例的方法，是一种非常糟糕的 OOP 实践。

## 构造函数

在上述代码中，为了创建类的对象（或为对象分配内存），我调用了 Create 方法。这是一个构造函数，一种可应用于类以分配该类新实例内存的特殊方法：

```
ADay := TDate.Create;
```

构造函数返回该实例，并可将其赋值给变量以存储对象并稍后使用。在创建对象时，其内存会被初始化。新实例的所有数据均设置为零（或 nil、空字符串，或给定数据类型的适当“默认”值）。

如果希望实例数据以非零值开始（特别是当零值作为默认值意义不大时），则需要编写自定义构造函数来实现。新构造函数可以命名为 Create，也可以使用任何其他名称。决定其作用的不是名称，而是构造函数关键字的使用。

**注意** 换句话说，Object Pascal 支持命名构造函数，而在许多 OOP 语言中，构造函数必须以类本身命名。使用命名构造函数，可以拥有多个具有相同参数的构造函数（除了重载 Create 符号之外——重载将在下一节介绍）。该语言另一个非常特殊的特性，在 OOP 语言中相当独特，是构造函数也可以是虚拟的。我将在本书后面展示一些涵盖后果的示例。

为类添加自定义构造函数的主要原因是初始化其数据。如果创建对象而不进行初始化，稍后调用方法可能会导致奇怪的行为甚至运行时错误。与其等待这些错误出现，不如使用预防技术从一开始就避免它们。这种技术之一是始终使用构造函数来初始化对象数据。例如，我们必须在创建对象后调用 TDate 类的 SetValue 过程。作为替代方案，我们可以提供一个自定义构造函数，它创建对象并为其赋予初始值：

```
constructor TDate.Create;
begin
  FDate := Today;
end;
```

```
constructor TDate.CreateFromValues (m, d, y: Integer);
begin
  FDate := SetValue (m, d, y);
end;
```

您可以按以下方式使用这些构造函数，就像我在 Date3 应用程序项目中所做的那样，在附加到两个独立按钮的代码中：

```
ADay1 := TDate.Create;
ADay2 := TDate.CreateFromValues (12, 25, 2015);
```

虽然一般来说可以为构造函数使用任何名称，但请记住，如果使用 Create 以外的名称，基类 TObject 的 Create 构造函数仍然可用。如果您正在开发并分发供他人使用的代码，调用此默认 Create 构造函数的程序员可能会绕过您提供的初始化代码。通过定义带有某些参数（或没有参数，如上述示例所示）的 Create 构造函数，您用新定义替换默认定义，并使其使用成为强制性。

正如类可以拥有自定义构造函数一样，它也可以拥有自定义析构函数，即使用 destructor 关键字声明且始终名为 Destroy 的方法。此析构函数方法可以在对象销毁前执行一些资源清理，但在许多情况下不需要自定义析构函数。

正如构造函数调用为对象分配内存一样，析构函数调用会释放内存。自定义析构函数确实只在对象在其构造函数或生命周期中获取资源（例如另一个对象）时才需要。

与默认的 Create 构造函数不同，默认的 Destroy 析构函数是虚拟的，强烈建议开发者重写此虚拟析构函数（虚拟方法将在下一章介绍）。

这是因为，与其直接调用析构函数来释放对象，不如调用 TObject 类的特殊 Free 方法，这是 Object Pascal 中常见的编程做法，Free 方法仅在对象存在时（即不为 nil 时）才调用 Destroy。因此，如果您定义了名称不同的析构函数，Free 不会调用它。关于此主题，我们将在讨论第 13 章内存管理时再次详细介绍。

> 如前所述，Destroy 是虚拟方法。您可以在继承类中使用 override 关键字将其基础定义替换为新定义。顺便说一句，有一个静态方法调用虚拟方法是一种非常常见的编程风格，称为模板模式。在析构函数中，通常只应编写资源清理代码。尽量避免更复杂的操作，这些操作可能会引发异常或耗费大量时间。

### 使用构造函数和析构函数管理本地类数据

尽管我将在本书后面介绍更复杂的场景，但这里我想向您展示使用构造函数和析构函数进行资源保护的简单案例。这是使用析构函数最常见的场景。假设您有一个具有以下结构的类（也是 Date3 应用程序项目的一部分）：

```
type
  TPerson = class
  private
    FName: string;
    FBirthDate: TDate;
  public
    constructor Create (name: string);
    destructor Destroy; override;
    // some actual methods
    function Info: string;
  end;
```

此类引用了名为 FBirthDate 的另一个内部对象。创建 TPerson 类的实例时，也应创建此内部（或子）对象；销毁实例时，也应释放子对象。以下是编写构造函数和重写的析构函数以及内部方法的代码示例，该内部方法始终可以假定内部对象存在：

```
constructor TPerson.Create (name: string);
begin
  FName := Name;
  FBirthDate := TDate.Create;
end;

destructor TPerson.Destroy;
begin
  FBirthDate.Free;
  inherited;
end;

function TPerson.Info: string;
begin
  Result := FName + ':' + FBirthDate.GetText;
end;
```

**注意** 要理解定义析构函数时使用的 override 关键字及其定义中的 inherited 关键字，您需要等到下一章。目前只需知道，前者用于指示该类具有替换基础 Destroy 析构函数的新定义，而后者用于调用该基类析构函数。另请注意，override 用于方法声明，但不用于方法实现代码。

现在您可以像以下场景一样使用外部类的对象，内部对象将在创建 TPerson 对象时被正确创建，并在销毁 TPerson 时及时销毁：

```
var
  Person: TPerson;
begin
  Person := TPerson.Create ('John');
  // use the class and its internal object
  Show (Person.Info);
  Person.Free;
end;
```

同样，您可以在 Date3 应用程序项目中找到此代码。

虽然这是在 Object Pascal 中编写此类代码的标准方式，但启用 ARC 的编译器不需要在析构函数或上述示例代码中显式调用 Free。因此，在 ARC 下不需要析构函数，尽管（同样）它也无害。

**注意** 目前唯一启用 ARC 的 Object Pascal 编译器是 Android 编译器、iOS 设备编译器和 iOS 模拟器编译器。未来可能会有更多编译器可用。内存使用和编码风格的差异在第 13 章中有所突出。

## 重载的方法和构造函数

Object Pascal 支持重载的函数和方法：您可以拥有多个同名方法，前提是参数不同。我们已经了解过重载对全局函数和过程的工作方式，相同规则适用于方法。通过检查参数，编译器可以确定您想要调用的方法版本。

再次说明，重载有两条基本规则：

- 每个方法版本后面必须跟随 overload 关键字。
- 差异必须在于参数的数量或类型，或两者兼有。相反，返回类型不能用于区分两个方法。





如果重载可以应用于类的所有方法，那么这一特性对构造函数尤其重要，因为我们可以拥有多个构造函数并将它们都命名为 Create，这使得它们易于记忆。

从历史上看，重载被专门添加到 C++ 中，以允许使用多个构造函数，因为它们必须具有相同的名称（即类名）。在 Object Pascal 中，这一特性本可被视为多余，仅仅是因为多个构造函数可以拥有不同的特定名称，但它仍然被添加到了语言中，因为它在许多其他场景中也被证明是有用的。

作为重载的示例，我向 TDate 类添加了 SetValue 方法的两个不同版本：

```
type
TDate = class
public
procedure SetValue (Month, Day, Year: Integer); overload;
procedure SetValue (NewDate: TDateTime); overload;
procedure TDate.SetValue (Month, Day, Year: Integer);
begin
FDate := EncodeDate (Year, Month, Day);
end;
procedure TDate.SetValue(NewDate: TDateTime);
begin
FDate := NewDate;
end;
```

经过这一简单步骤后，我向类添加了两个独立的 Create 构造函数，一个不带参数（它隐藏了默认构造函数），另一个带有初始化值。不带参数的构造函数使用当天日期作为默认值：

```
type
TDate = class
public
constructor Create; overload;
constructor Create (Month, Day, Year: Integer); overload;
constructor TDate.Create (Month, Day, Year: Integer);
begin
FDate := EncodeDate (Year, Month, Day);
end;
constructor TDate.Create;
begin
FDate := Date;
end;
```

拥有这两个构造函数，可以用两种不同的方式定义新的 TDate 对象：

```
var
  Day1, Day2: TDate;
begin
  Day1 := TDate.Create (1999, 12, 25);
  Day2 := TDate.Create; // today
```

这段代码是 Date4 应用程序项目的一部分。

## TDate 类的完整代码

在本章中，我向你展示了 TDate 类不同版本的源代码片段。第一个版本基于三个整数来存储年、月、日；第二个版本使用了 RTL 提供的 TDateTime 类型的字段。以下是定义 TDate 类的单元中完整的接口部分：

```
unit units;
interface
type
  TDate = class
    private
      FDate: TDateTime;
    public
      constructor Create; overload;
      constructor Create (Month, Day, Year: Integer); overload;
      procedure SetValue (Month, Day, Year: Integer); overload;
      procedure SetValue (NewDate: TDateTime); overload;
      function LeapYear: Boolean;
      procedure Increase (NumberofDays: Integer = 1);
      procedure Decrease (NumberofDays: Integer = 1);
      function GetText: string;
  end;
implementation
...
```

新增的 Increase 和 Decrease 方法（其参数带有默认值）的目的非常容易理解。如果不带参数调用，它们会将日期值更改为下一天或前一天。如果调用中包含 NumberofDays 参数，它们会添加或减去该数字：

```
procedure TDate.Increase (NumberofDays: Integer = 1);
begin
  FDate := FDate + NumberofDays;
end;
```

GetText 方法返回一个带有格式化日期的字符串，使用 DateToStr 函数进行转换：

```
function TDate.GetText: string;
begin
  GetText := DateToStr (FDate);
end;
```

我们在前面的章节中已经见过大部分方法，因此我不会提供完整的代码清单：你可以在为测试该类而编写的 viewDate 应用程序项目的代码中找到它。该窗体比书中的其他窗体稍微复杂一些，它有一个用于显示日期的标题和六个按钮，可用于修改对象的值。你可以在图 7.3 中看到运行时的 viewDate 应用程序项目的主窗体。为了让 Label 组件看起来更美观，我为它设置了大字体，将其宽度设置为与窗体一样宽，将其 Alignment 属性设置为 taCenter，并将其 AutoSize 属性设置为 False。

### 图 7.3：
ViewDate 应用程序启动时的输出

![](img/47bdac4d840fa912ac17517f9e6c54fe_221_0.png)

此程序的启动代码位于窗体的 OnCreate 事件处理程序中。在相应的方法中，我们创建 TDate 类的一个实例，初始化该对象，然后在标签的 Text 中显示其文本描述，如图 7.3 所示。

```
procedure TDateForm.FormCreate(Sender: TObject);
begin
  ADay := TDate.Create;
  LabelDate.Text := ADay.GetText;
end;
```

ADay 是窗体类 TDateForm 的一个私有字段。顺便说一句，当你将窗体的 Name 属性更改为 TDateForm 时，开发环境会自动为类选择名称。

特定的日期对象在窗体创建时被创建（建立了我们之前在 person 类及其日期子对象之间看到的相同关系），然后随窗体一起销毁：

```
procedure TDateForm.FormDestroy(Sender: TObject);
begin
  ADay.Free;
end;
```

当用户单击六个按钮中的一个时，我们需要将相应的方法应用于 ADay 对象，然后在标签中显示日期的新值：

```
procedure TDateForm.BtnTodayClick(Sender: TObject);
begin
  ADay.SetValue (Today);
  LabelDate.Text := ADay.GetText;
end;
```

编写上述方法的另一种方式是销毁当前对象并创建一个新对象：

```
procedure TDateForm.BtnTodayClick(Sender: TObject);
begin
  ADay.Free;
  ADay := TDate.Create;
  LabelDate.Text := ADay.GetText;
end;
```

在这种情况下，这不是一种很好的方法（因为创建新对象和销毁现有对象会带来大量的时间开销，而我们只需要更改对象的值），但这让我能够向你展示几种 Object Pascal 技术。首先要注意的是，我们在分配新对象之前销毁之前的对象。事实上，赋值操作会替换引用，将对象留在内存中（即使没有指针指向它）。当你将一个对象赋值给另一个对象时，编译器只是将内存中对象的引用复制到新对象的引用中。

桌面平台上的情况就是这样。而在启用 ARC 的移动平台上，上述代码可以不调用 Free 来编写：

```
procedure TDateForm.BtnTodayClick(Sender: TObject);
begin
  ADay := TDate.Create;
  LabelDate.Text := ADay.GetText;
end;
```

事实上，当新对象被赋值时，旧对象失去了唯一的引用并被自动释放。

一个相关的问题是如何将一个对象的数据复制到另一个对象。这种情况非常简单，因为只有一个字段和一个用于初始化它的方法。一般来说，如果你想更改现有对象内部的数据，你必须复制每个字段，或提供一个特定的方法来复制所有内部数据。有些类有一个 Assign 方法，它执行这种深拷贝操作。

注意：更准确地说，在运行时库中，所有继承自 TPersistent 的类都有 Assign 方法，但大多数继承自 TComponent 的类都不实现它，调用时会引发异常。原因在于运行时库支持的流机制以及对 TPersistent 类型属性的支持，但这在本书的这个阶段过于复杂，无法深入探讨。

## 嵌套类型和嵌套常量

Object Pascal 允许你在单元的接口部分声明新类，以便程序的其他单元可以引用它们，或者在实现部分声明，此时它们只能从同一单元中其他类的方法或在该单元中类定义之后实现的全局例程访问。

一个较新的额外选项是在另一个类中声明类（或任何其他类型）。与类的任何其他成员一样，嵌套类和其他嵌套类型可以具有受限的可见性（例如，private 或 protected）。

嵌套类型的相关示例包括同一类使用的枚举以及其他实现支持类。

相关语法允许你定义嵌套常量，即与类关联的常量值（同样，如果是 private 则只能在内部使用，如果是 public 则可从程序的其余部分使用）。作为示例，请考虑以下嵌套类的声明（摘自 NestedTypes 应用程序项目的 NestedClass 单元）：

```
type
```





```pascal
TOne = class
  private
    someData: Integer;
  public
    // nested constant
    const foo = 12;

    // nested type
    type
      TInside = class
        public
          procedure InsideHello;
        private
          Msg: string;
        end;

      public
        procedure Hello;
      end;

procedure TOne.Hello;
var
  ins: TInside;
begin
  ins := TInside.Create;
  ins.Msg := 'hi';
  ins.InsideHello;
  Show ('constant is ' + IntToStr (foo));
  ins.Free;
end;

procedure TOne.TInside.InsideHello;
begin
  msg := 'new msg';
  Show ('Internal call!');
  if not Assigned (InsIns) then
    InsIns := TInsideInside.Create;
  InsIns.Two;
end;

procedure TOne.TInside.TInsideInside.Two;
begin
  Show ('this is a method of a nested/nested class');
end;
```

嵌套类可以直接在类内部使用（如清单所示），也可以在类外部使用（如果它在 public 部分声明），但需要使用完全限定名 TOne.TInside。嵌套类方法的定义中也使用类的全名，在此例中为 TOne.TInside。宿主类可以在声明嵌套类后立即拥有嵌套类类型的字段（如你在 NestedClass 应用程序项目的代码中所见）。

带有嵌套类的类的使用方式如下：

```pascal
var
  One: TOne;
begin
  One := TOne.Create;
  One.Hello;
  One.Free;
end;
```

这将产生以下输出：

```
internal call
this is a method of a nested/nested class
constant is 12
```

在 Object Pascal 语言中使用嵌套类有什么好处？该概念通常用于 Java 中实现事件处理程序委托，在 C# 中也很有意义，因为在 C# 中你无法将类隐藏在单元内。在 Object Pascal 中，嵌套类是唯一可以拥有另一个私有类（或内部类）类型字段而不将其添加到全局命名空间并使其全局可见的方法。

如果内部类仅由某个方法使用，可以通过在单元的实现部分中声明该类来达到相同效果。但如果内部类在单元的接口部分中被引用（例如因为它用于字段或参数），则必须在同一接口部分中声明，并最终变得可见。声明此类字段为泛型或基类型，然后将其强制转换为特定（私有）类型的技巧，远不如使用嵌套类整洁。

> note 在第 10 章中有一个实际示例，嵌套类在此非常有用，即为 for-in 循环实现自定义迭代器。

## 08：继承

编写类的关键原因是封装，而在类之间使用继承的关键原因是灵活性。结合这两个概念，你可以拥有可使用且不会更改的数据类型，并能够创建这些类型的修改版本，这最初被称为“开闭原则”。诚然，继承是一种非常强的绑定，会导致紧密耦合的代码，但它也确实为开发人员（是的，也带来更多责任）提供了强大的能力。然而，我的目标不是就此特性展开辩论，而是描述类型继承的工作原理，特别是它在 Object Pascal 语言中的工作原理。

### 从现有类型继承

我们经常需要使用自己编写或他人提供的现有类的略有不同的版本。例如，你可能需要添加一个新方法或稍微更改一个现有方法。你可以通过修改原始代码轻松实现这一点，除非你希望在不同情况下使用类的两个不同版本。此外，如果该类最初是由他人编写的（并且你在库中找到了它），你可能希望将你的更改保持分离。

拥有两个类似类版本的典型老派替代方案是复制原始类型定义，修改其代码以支持新功能，并为生成的类命名。这可能有效，但也可能导致代码重复问题——你也会复制错误；如果你想添加新功能，则需要根据随时间推移所制作的副本数量添加两次或更多次。此外，这种方法会导致两个完全不同的数据类型，因此编译器无法帮助你利用两种类型之间的相似之处。

为了解决在表达类之间相似性时出现的这类问题，Object Pascal 允许你直接从现有类定义新类。这种技术称为继承（或子类化、类型派生），是面向对象编程语言的基本要素之一。要从现有类继承，只需在子类声明的开头指示该类即可。例如，每次创建新窗体时都会自动执行此操作：

```pascal
type
  TForm1 = class(TForm)
end;
```

这个简单的定义表明 TForm1 类继承了 TForm 类的所有方法、字段、属性和事件。你可以将 TForm 类的任何公共方法应用于 TForm1 类型的对象。TForm 反过来又从另一个类继承了一些方法，依此类推，一直到 TObject 类（所有类的基类）。

相比之下，C++、C# 和 Java 会使用类似这样的语法：

```cpp
class Form1 : TForm
{
  ...
}
```

作为继承的简单示例，我们可以稍微修改上一章的 ViewDate 应用程序项目，从 TDate 派生一个新类并修改其函数 GetText。你可以在 DerivedDates 应用程序项目的 DATES.PAS 文件中找到此代码。

```pascal
type
  TNewDate = class (TDate)
  public
    Function GetText: string;
  end;
```

在此示例中，TNewDate 从 TDate 派生。通常可以说 TDate 是 TNewDate 的祖先类、基类或父类，而 TNewDate 是 TDate 的子类、派生类或子类。

为了实现 GetText 函数的新版本，我使用了 FormatDateTime 函数，该函数使用（除其他功能外）预定义的月份名称。以下是 GetText 方法，其中 'dddddd' 代表长日期格式：

```pascal
function TNewDate.GetText: string;
begin
  Result := FormatDateTime ('dddddd', fDate);
end;
```

定义新类后，我们需要在 derivedDates 项目的窗体代码中使用这种新数据类型。只需定义类型为 TNewDate 的 ADay 对象，并在 FormCreate 方法中调用其构造函数：

```pascal
type
  TDateForm = class(TForm)
    ...
  private
    ADay: TNewDate; // updated declaration
  end;
procedure TDateForm.FormCreate(Sender: TObject);
begin
  ADay := TNewDate.Create; // updated line
  DateLabel.text := ADay.GetText;
end;
```

无需其他更改，新应用程序即可正常工作。TNewDate 类继承了增加日期、添加若干天等方法。此外，调用这些方法的旧代码仍然有效。实际上，要调用 GetText 方法的新版本，我们不需要更改源代码！Object Pascal 编译器会自动将该调用绑定到新方法。

所有其他事件处理程序的源代码保持完全相同，尽管其含义发生了相当大的变化，如新输出所示（参见图 8.1）。

## 共同基类

我们已经看到，如果你可以通过编写以下内容从给定基类继承：

```pascal
type
  TNewDate = class (TDate)
    ...
end;
```

但如果你省略基类并编写以下内容会怎样：

图 8.1：
DerivedDates 程序的输出，
星期名称取决于
Windows 区域设置

![](img/47bdac4d840fa912ac17517f9e6c54fe_230_0.png)

```pascal
type
TNewDate = class
...
end;
```

在这种情况下，你的类将从名为 TObject 的基类继承。换句话说，Object Pascal 具有一个单根类层次结构，所有类都直接或间接地从一个共同的祖先类继承。TObject 最常用的方法是 Create、Free 和 Destroy；但还有许多其他方法我将在本书中使用。关于这个基本类（既可以被视为语言的一部分，也可以被视为运行时库的一部分）及其所有方法的完整描述可在第 17 章中找到。

> note 共同祖先类的概念也存在于 C# 和 Java 语言中，在那里它简称为 object。另一方面，C++ 语言没有这种概念，C++ 程序通常具有多个独立的类层次结构。





## 受保护字段与封装

TNewDate 类的 GetText 方法的代码只有在与 TDate 类位于同一个单元中时才能编译。实际上，它访问了祖先类的 fDate 私有字段。如果我们想将派生类放在一个新单元中，就必须要么将 fDate 字段声明为 protected，要么在祖先类中添加一个简单的（可能是 protected 的）方法来读取私有字段的值。

许多开发者认为第一种方案始终是最好的，因为将大多数字段声明为 protected 会使类更具可扩展性，并更容易编写子类。然而，这违背了封装的理念。在庞大的类层次结构中，更改基类中某些 protected 字段的定义，就像更改某些全局数据结构一样困难。如果有十个派生类正在访问这些数据，更改其定义就可能意味着需要修改这十个类中每一个的代码。

换句话说，灵活性、扩展性和封装性往往成为相互冲突的目标。出现这种情况时，你应尽量倾向于封装。如果能在不牺牲灵活性的前提下做到这一点，那就更好了。通常，这种折中方案可以通过使用虚方法来实现，我将在下文“晚期绑定与多态”一节中详细讨论这个话题。如果你选择不使用封装以便更快地编写子类代码，那么你的设计可能不符合面向对象原则。

还要记住，protected 字段与私有字段共享相同的访问规则，因此同一单元中的任何其他类始终可以访问其他类的 protected 成员。如前一章所述，你可以通过使用 strict protected 访问说明符来实现更强的封装。

### 使用“受保护的黑客技术”

> 如果你刚接触 Object Pascal 和 OOP，这是一个相当高级的章节，你第一次阅读本书时可能希望跳过，因为它可能会相当令人困惑。

鉴于单元保护的工作方式，即使是当前单元中声明的类的基类的 protected 成员也可以直接访问。这正是通常被称为“受保护的黑客技术”的原理，即定义一个与基类相同的派生类，唯一目的是访问基类的 protected 成员。其工作原理如下。

我们已经看到，类的 `private` 和 `protected` 数据对任何出现在 *与类位于同一单元中* 的函数或方法都是可访问的。例如，请考虑这个简单的类（Protection 应用程序项目的一部分）：

```pascal
type
  TTest = class
  protected
    ProtectedData: Integer;
  public
    PublicData: Integer;
    function GetValue: string;
  end;
```

`GetValue` 方法只是返回一个包含两个整数值的字符串：

```pascal
function TTest.GetValue: string;
begin
  Result := Format ('Public: %d, Protected: %d',
    [PublicData, ProtectedData]);
end;
```

一旦将此类放在其自己的单元中，你就无法直接从其他单元访问其 protected 部分。因此，如果你编写以下代码，

```pascal
procedure TForm1.Button1Click(Sender: TObject);
var
  obj: TTest;
begin
  obj := TTest.Create;
  Obj.PublicData := 10;
  Obj.ProtectedData := 20; // won't compile
  Show (Obj.GetValue);
  Obj.Free;
end;
```

编译器将发出一条错误消息，*未声明的标识符："ProtectedData".*

此时，你可能会认为无法访问在不同单元中定义的类的 protected 数据。但是，有一种绕过方法。考虑如果你创建一个看似无用的派生类，例如

```pascal
type
  TFake = class (TTest);
```

现在，在声明它的同一单元中，你可以调用 `TFake` 类的任何 protected 方法。事实上，你可以调用在同一单元中声明的类的 protected 方法。但这对使用 `TTest` 类的对象有什么帮助呢？考虑到两个类共享完全相同的内存布局（因为没有差异），你可以强制编译器将一个类的对象视为另一个类的对象，这通常是一种类型不安全的强制转换：

```pascal
procedure TForm1.Button2Click(Sender: TObject);
var
  Obj: TTest;
begin
  Obj := TTest.Create;
  Obj.PublicData := 10;
  TFake(Obj).ProtectedData := 20; // compiles!
  Show (Obj.GetValue);
  Obj.Free;
end;
```

这段代码可以编译并正常工作，你可以通过运行 Protection 应用程序项目来验证。同样，原因是 TFake 类自动继承了 TTest 基类的 protected 字段，并且因为 TFake 类与尝试访问继承字段中数据的代码位于同一单元中，所以 protected 数据是可访问的。

既然我已经向你展示了如何做到这一点，我必须警告你，以这种方式违反类保护机制很可能会导致程序出错（因为访问了你根本不应该访问的数据），并且这违背了良好的 OOP 技术。然而，在极少数情况下，使用这种技术是最佳解决方案，你将通过查看库源代码和许多组件的代码来了解这一点。

总的来说，这种技术是一种黑客手段，应尽可能避免使用，尽管它在所有效果上都可以被视为语言规范的一部分，并且可用于所有平台以及 Object Pascal 的所有当前和过去版本。

## 从继承到多态

继承是一种不错的技术，可以让你避免代码重复并在不同类之间共享代码方法。然而，它的真正威力在于能够以统一的方式处理不同类的对象，这在面向对象编程语言中通常用多态（polymorphism）一词来表示，或称为晚期绑定（late binding）。

要完全理解这一特性，我们需要探讨几个要素：派生类之间的类型兼容性、虚方法等，这些内容将在接下来的几个小节中介绍。

### 继承与类型兼容性

如我们在一定程度上所见，Object Pascal 是一种强类型语言。这意味着，例如，你不能将整数值赋给布尔变量，至少在没有显式类型转换的情况下不能。基本规则是，只有当两个值的数据类型相同，或者（更准确地说）它们的数据类型名称相同且定义来自同一单元时，它们才是类型兼容的。

在类类型的情况下，这条规则有一个重要的例外。如果你声明一个类，例如 TAnimal，并从中派生出一个新类，比如说 TDog，那么你就可以将 TDog 类型的对象赋给 TAnimal 类型的变量。这是因为狗是动物！所以，尽管这可能会让你感到惊讶，但以下构造函数调用都是合法的：

```pascal
var
  MyAnimal11, MyAnimal12: TAnimal;
begin
  MyAnimal11 := TAnimal.Create;
  MyAnimal12 := TDog.Create;
```

更准确地说，只要期望的是祖先类的对象，你就可以使用派生类的对象。但是反过来是不合法的；当期望的是派生类的对象时，你不能使用祖先类的对象。为了简化说明，以下是代码形式：

```pascal
MyAnimal := MyDog; // This is OK
MyDog := MyAnimal; // This is an error!!!
```

事实上，虽然我们总可以说狗是动物，但不能假设任何给定的动物都是狗。这有时可能是正确的，但并非总是如此。这非常合乎逻辑，语言的类型兼容性规则遵循相同的逻辑。

在探讨语言这一重要特性的影响之前，你可以尝试一下 AnimalS1 应用程序项目，它定义了两个简单的 TAnimal 和 TDog 类，彼此相互继承：

```pascal
type
  TAnimal = class
    public
      constructor Create;
      function GetKind: string;
    private
      FKind: string;
  end;

  TDog = class (TAnimal)
    public
      constructor Create;
  end;
```

两个 Create 方法只是设置 FKind 的值，该值由 GetKind 函数返回。

本示例的窗体如图 8.2 所示，包含两个单选按钮（由一个面板承载），用于选择其中一个类的对象。该对象存储在类型为 TAnimal 的私有字段 MyAnimal 中。创建并初始化此类的一个实例



当窗体创建，以及每次选择其中一个单选按钮时都会重新创建（这里我只显示第二个单选按钮的代码）：

```
procedure TFormAnimals.FormCreate(Sender: TObject);
begin
  MyAnimal := TAnimal.Create;
end;

procedure TFormAnimals.RadioButton2Change(Sender: TObject);
begin
  MyAnimal.Free;
  MyAnimal := TDog.Create;
end;
```

![](img/47bdac4d840fa912ac17517f9e6c54fe_235_0.png)

最后，Kind按钮会为当前动物调用getKind方法，并在覆盖窗体底部的备忘录中显示结果：

```
procedure TFormAnimals.BtnKindClick(Sender: TObject);
begin
  Show(MyAnimal.GetKind);
end;
```

## 后期绑定与多态

Object Pascal的函数和过程通常基于静态绑定，也称为早期绑定。这意味着方法调用由编译器或链接器解析，它们将请求替换为对编译后的函数或过程所在特定内存位置的调用。（这也称为函数的地址。）面向对象编程语言允许使用另一种绑定形式，称为动态绑定或后期绑定。在这种情况下，要调用的方法的实际地址是在运行时根据用于进行调用的实例类型确定的。

这种技术的优势被称为*多态性*。多态性意味着你可以编写对方法的调用，将其应用于变量，但Delphi实际调用哪个方法取决于变量关联的对象类型。Delphi无法在运行前确定变量所引用对象的实际类型，这仅仅是因为前一节讨论的类型兼容性规则。

**注意** Object Pascal方法默认采用早期绑定，与C++和C#相同。原因之一是这更高效。相反，Java默认采用后期绑定（并提供方法来指示编译器可以使用早期绑定优化方法）。

假设一个类及其子类（例如TAnimal和TDog）都定义了一个方法，并且该方法具有后期绑定。现在你可以将此方法应用于泛型变量，例如MyAnimal，在运行时它可以引用TAnimal类的对象或TDog类的对象。要调用的实际方法在运行时确定，取决于当前对象的类。

Animals1应用程序项目扩展了Animals1项目以演示此技术。在新版本中，TAnimal和TDog类有一个新方法：Voice，意思是以文本和声音两种形式输出所选动物发出的声音。该方法在TAnimal类中定义为虚方法，并在定义TDog类时通过使用virtual和override关键字进行重写：

```
type
  TAnimal = class
  public
    function Voice: string; virtual;
TDog = class (TAnimal)
  public
    function Voice: string; override;
```

当然，这两个方法也需要实现。下面是一种简单的方法：

```
function TAnimal.Voice: string;
begin
  Result := 'AnimalVoice';
end;

function TDog.Voice: string;
begin
  Result := 'ArfArf';
end;
```

现在MyAnimal.Voice调用有什么效果？这取决于情况。如果MyAnimal变量当前引用TAnimal类的对象，它将调用TAnimal.Voice方法。如果它引用TDog类的对象，它将改为调用TDog.Voice方法。这仅仅是因为该函数是虚方法。

对MyAnimal.Voice的调用适用于TAnimal类的任何后代类的实例，即使这些类是在该方法调用之后或在其作用域之外定义的。编译器不需要知道所有后代类，以便使调用与它们兼容；只需要祖先类。换句话说，对MyAnimal.Voice的调用与所有未来的TAnimal子类兼容。

这就是面向对象编程语言偏好可重用性的关键技术原因。你可以编写使用层次结构中类的代码，而无需了解属于该层次结构的特定类。换句话说，即使你已经使用它编写了数千行代码，该层次结构——以及程序——仍然是可扩展的。当然，有一个条件——层次结构的祖先类需要非常仔细地设计。

Animals2应用程序项目演示了这些新类的使用，并具有与前一个示例类似的窗体。单击按钮时执行此代码，显示输出并产生一些声音：

```
begin
  Show (MyAnimal.Voice);
  MediaPlayer1.FileName := SoundsFolder + MyAnimal.Voice + '.wav';
  MediaPlayer1.Play;
end;
```

> **注意** 该应用程序使用MediaPlayer组件播放随应用程序附带的两个声音文件之一（声音文件以实际声音命名，即voice方法返回的值）。对于通用动物是一些相当随机的噪音，对于狗则是一些吠声。现在代码在Windows上很容易工作，只要文件在正确的文件夹中，但部署到移动平台需要一些努力。请查看实际演示，了解部署和文件夹是如何结构的。

## 重写、重新定义和重新引入方法

正如我们刚才看到的，要在子类中重写后期绑定方法，需要使用override关键字。请注意，只有当方法在祖先类中定义为虚方法时，才能进行此操作。否则，如果它是静态方法，除了更改祖先类的代码外，没有办法激活后期绑定。

**注意** 你可能记得我在上一章也使用了相同的关键字来重写从基类TObject继承的Destroy默认析构函数。

规则很简单：定义为静态的方法在每个子类中保持静态，除非你用同名的新虚方法将其隐藏。定义为虚方法的方法在每个子类中保持后期绑定。无法更改这一点，因为编译器为后期绑定方法生成不同的代码。

要重新定义静态方法，你只需在子类中添加一个与原始方法具有相同参数或不同参数的方法，无需任何进一步说明。要重写虚方法，必须指定相同的参数并使用override关键字：

```
type
  MyClass = class
    procedure One; virtual;
    procedure Two; // static method
  end;

TMySubClass = class (MyClass)
  procedure One; override;
  procedure Two;
end;
```

重新定义的方法Two没有后期绑定。因此，当将其应用于基类变量时，无论什么情况它都会调用基类方法（也就是说，即使该变量引用的是派生类的对象，而该对象对该方法有不同的版本）。

通常有两种方法来重写方法。一种是用全新版本替换祖先类的方法。另一种是在现有方法的基础上添加更多代码。第二种方法可以通过使用inherited关键字调用祖先类的同一方法来实现。例如，你可以编写

```
procedure TMySubClass.One;
begin
  // new code
  // call inherited procedure TMyClass.one
  inherited One;
end;
```

你可能会问为什么需要使用override关键字。在其他语言中，当你在子类中重新定义虚方法时，会自动重写原始方法。但是，拥有特定关键字允许编译器检查祖先类中方法名与子类中方法名的对应关系（拼写错误重新定义的函数是某些其他OOP语言中的常见错误），检查方法在祖先类中是否为虚方法，等等。

**注意** 还有另一种流行的OOP语言也有相同的override关键字，即C#。这并不奇怪，考虑到这些语言共享一位共同设计师。Anders Hejlsberg有一些长篇文章解释为什么override关键字是设计库的基本版本控制工具，你可以在http://www.artima.com/intv/nonvirtual.html上阅读。更近期地，Apple的Swift语言也采用了override关键字来修改派生类中的方法。

此关键字的另一个优点是，如果你在库中某个类的任何继承类中定义静态方法，即使库更新了一个与你定义的方法同名的新虚方法，也不会出现问题。因为你的方法没有被override关键字标记，它将被视为一个独立的方法，而不是库中添加的方法的新版本（这可能会破坏你的现有代码）。

对重载的支持为这一图景增加了一些进一步的复杂性。子类可以使用overload关键字提供方法的新版本。如果方法的参数与基类中的版本不同，它实际上成为一个重载方法；否则它会替换基类方法。下面是一个示例：

```
type
  TMYClass = class
    procedure One;
  end;

  TMYSubClass = class (TMYClass)
    procedure One (S: string); overload;
  end;
```

请注意，方法不需要在基类中标记为overload。但是，如果基类中的方法是虚方法，编译器会发出警告“方法 'One' 隐藏了基类型 'TMYClass' 的虚方法”。

为了避免来自编译器的此消息，并更精确地指示编译器你的意图，你可以使用特定的reintroduce指令：

```
type
  TMYClass = class
    procedure One; virtual;
  end;

  TMYSubClass = class (TMYClass)
```





```
procedure One (S: string); reintroduce; overload;
end;
```

您可以在 ReintroduceTest 应用程序项目中找到此代码，并对其进行进一步实验。

> 注意 使用 reintroduce 关键字的场景是：当您想要为组件类添加自定义 Create 构造函数时，而该组件类已从 TComponent 基类继承了虚拟 Create 构造函数。

## 继承与构造函数

如前所述，您可以使用 inherited 关键字在派生类的方法中调用同名方法（或不同方法）。构造函数也是如此。

而在 C++、C# 或 Java 等其他语言中，对基类构造函数的调用是隐式且强制的（当需要向基类构造函数传递参数时），在 Object Pascal 中，调用基类构造函数并非严格要求。

然而，在大多数情况下，手动调用基类构造函数至关重要。以任何组件类为例，因为组件初始化实际上是在 TComponent 类级别完成的：

```
constructor TMYComponent.Create (Owner: TComponent);
begin
  inherited Create (Owner);
  // specific code...
end;
```

这一点尤其重要，因为对于组件来说，Create 是一个虚拟方法。同样，对于所有类，Destroy 析构函数是一个虚拟方法，您应该记得在其中调用 inherited。

还有一个问题：如果您创建的类仅继承自 TObject，在其构造函数中是否需要调用基类 TObject.Create 构造函数？从技术角度来看，答案是“否”，因为该构造函数为空。但是，我认为无论什么情况，始终调用基类构造函数都是一个好习惯。不过，如果您是性能狂人，我承认这可能会不必要地减慢您的代码速度……慢个完全无法察觉的微秒分数。

开玩笑归开玩笑，两种方法都有其充分的理由，但特别是对于该语言的初学者，我建议始终调用基类构造函数，作为良好的编程习惯，以促进更安全的代码。

## 虚拟方法与动态方法

在 Object Pascal 中，有两种不同的方式来激活后期绑定。您可以像之前看到的那样将方法声明为 virtual，也可以将其声明为 dynamic。这两个关键字的语法完全相同，使用结果也相同。不同之处在于编译器用于实现后期绑定的内部机制。

虚拟方法基于虚拟方法表（或 VMT，口语中也称为 vtable）。虚拟方法表是一个方法地址数组。对于对虚拟方法的调用，编译器会生成代码，跳转到对象虚拟方法表中第 n 个插槽存储的地址。

虚拟方法表允许快速执行方法调用。它们的主要缺点是，对于每个派生类，都需要为每个虚拟方法提供一个条目，即使该方法在子类中未被重写。有时，这会导致虚拟方法表条目在整个类层次结构中传播（即使对于未重新定义的方法也是如此）。这可能需要大量内存来多次存储相同的方法地址。

另一方面，动态方法调用是使用指示方法的唯一编号进行分发的。查找相应函数通常比虚拟方法的简单一步表查找要慢。优势在于，动态方法条目仅在子类重写方法时才会在子代中传播。对于大型或深层对象层次结构，使用动态方法而非虚拟方法可以节省大量内存，且仅带来微小的速度损失。

从程序员的角度来看，这两种方法之间的区别仅在于不同的内部表示以及略有不同的速度或内存使用情况。除此之外，虚拟方法和动态方法是相同的。

现在已经解释了这两种模型之间的区别，重要的是要强调，在绝大多数情况下，应用程序开发人员使用 virtual 而非 dynamic。

## Windows 上的消息处理程序

在为 Windows 构建应用程序时，可以使用一种特殊用途的后期绑定方法来处理 Windows 系统消息。为此，Object Pascal 提供了另一个指令 message，用于定义消息处理方法，这些方法必须是带有适当类型的单个 var 参数的过程。message 指令后跟方法要处理的 Windows 消息编号。例如，以下代码允许您处理用户定义的消息，其数值由 wm_User Windows 常量指示：

```
type
  TForm1 = class(TForm)
  ...
  procedure wmUser (var Msg: TMessage); message wm_User;
  end;
```

过程名称和参数的实际类型由您决定，只要物理数据结构与 Windows 消息结构匹配即可。用于与 Windows API 交互的单元包含各种 Windows 消息的多个预定义记录类型。这种技术对资深 Windows 程序员来说非常有用，他们了解 Windows 消息和 API 函数的方方面面，但它与其他操作系统（如 OS X、iOS 和 Android）完全不兼容。

## 抽象方法与类

在创建类层次结构时，有时很难确定哪个是基类，因为它可能不代表实际实体，而仅用于保存一些共享行为。例如，可以是猫或狗类的动物基类。对于不希望创建任何对象的此类类，通常称为抽象类，因为它没有具体且完整的实现。抽象类可以包含抽象方法，即没有实际实现的方法。

### 抽象方法

abstract 关键字用于声明仅在当前类的子类中定义的虚拟方法。abstract 指令完全定义了该方法；它不是前置声明。如果您尝试为该方法提供定义，编译器会报错。

在 Object Pascal 中，您可以创建带有抽象方法的类的实例。但是，当您尝试这样做时，编译器会发出警告消息：Constructing instance of <类名> containing abstract methods。如果您在运行时恰好调用抽象方法，Delphi 会引发特定的运行时异常。

> 注意 C++、Java 和其他语言采用更严格的方法：在这些语言中，您无法创建抽象类的实例。

您可能会问，为什么要使用抽象方法。原因在于多态的使用。如果类 `TAnimal` 具有 `virtual abstract` 方法 `Voice`，则每个子类都可以重新定义它。优势在于，您现在可以使用泛型 `MyAnimal` 对象来引用由子类定义的每个动物并调用此方法。如果此方法不在 `TAnimal` 类的接口中，则编译器（执行静态类型检查）将不允许该调用。使用泛型 `MyAnimal` 对象，您只能调用其自身类 `TAnimal` 定义的方法。

您无法调用子类提供的方法，除非父类至少以抽象方法的形式声明了此方法。下一个应用程序项目 Animals3 演示了抽象方法和抽象调用错误的使用。以下是此新示例中类的接口：

```
type
  TAnimal = class
  public
    constructor Create;
    function GetKind: string;
    function Voice: string; virtual; abstract;
  protected
    kind: string;
  end;

  TDog = class (TAnimal)
  public
    constructor Create;
    function Voice: string; override;
    function Eat: string; virtual;
  end;

  TCat = class (TAnimal)
  public
    constructor Create;
    function Voice: string; override;
  end;
```

最有趣的部分是类 `TAnimal` 的定义，其中包含 `virtual abstract` 方法 `Voice`。同样重要的是要注意，每个派生类都重写了此定义并添加了一个新的虚拟方法 `Eat`。这两种不同方法有什么影响？要调用 `Voice` 函数，我们可以简单地编写与程序先前版本相同的代码：

```
Show (MyAnimal.Voice);
```





我们如何调用 Eat 方法？我们不能将它应用于 TAnimal 类的对象。语句

```
Show (MyAnimal.Eat);
```

会生成编译器错误 Field identifier expected。

为解决此问题，可以使用动态且安全的类型转换，将 TAnimal 对象视为 TCat 或 TDog 对象，但这种方法非常繁琐且容易出错：

```
begin
  if MyAnimal is TDog then
    Show (TDog(MyAnimal).Eat)
  else if MyAnimal is TCat then
    Show (TCat(MyAnimal).Eat);
```

此代码将在“安全类型转换运算符”部分中稍后解释。向 TAnimal 类添加虚方法定义是解决此问题的典型方案，abstract 关键字的存在支持这一选择。上述代码看起来很丑陋，而避免此类代码正是使用多态的原因。

最后请注意，当一个类具有抽象方法时，它通常被视为抽象类。不过，你也可以专门使用 abstract 指令标记一个类（即使它没有抽象方法，它也会被视为抽象类）。同样，在 Object Pascal 中，这不会阻止你创建该类的实例，因此在这种语言中，抽象类声明的实用性相当有限。

## 密封类和最终方法

如前所述，Java 采用非常动态的方法，晚期绑定（或虚函数）为默认值。出于此原因，该语言引入了诸如不可继承的类（sealed）以及派生类中不可重写的方法（final 方法，即非虚方法）等概念。

密封类是你无法再从中继承的类。如果你在分发组件（不带源代码）或运行时包，并希望限制其他开发者修改代码的能力，这可能很有意义。最初的目标之一也是提高运行时安全性，而在像 Object Pascal 这样的完全编译语言中，你通常不需要此功能。

最终方法是你无法在继承类中进一步重写的虚方法。同样，虽然它们在 Java 中很有意义（其中所有方法默认为虚方法，且最终方法经过显著优化），但它们也被采用在 C# 中，在 C# 中虚函数是显式标记的，且重要性远低于 Java。同样，它们被添加到 Object Pascal 中，在那里很少使用。

从语法上看，这是密封类的代码：

```
type
  TDeriv1 = class sealed (TBase)
    procedure A; override;
  end;
```

尝试从中继承会导致错误：“Cannot extend sealed class TDeriv1”。

这是最终方法的语法：

```
type
  TDeriv2 = class (TBase)
    procedure A; override; final;
  end;
```

从该类继承并重写 A 方法会导致编译器错误：“Cannot override a final method”。

## 安全类型转换运算符

如前所述，语言中关于派生类的类型兼容性规则允许在期望祖先类的地方使用派生类。如前所述，反过来是不可能的。

现在假设 TDog 类具有一个 Eat 方法，而 TAnimal 类中不存在此方法。如果变量 MyAnimal 引用的是一只狗，你可能希望能够调用该函数。但如果你尝试，而该变量引用的是另一个类，结果将是一个错误。通过进行显式类型转换，我们可能会引起一个糟糕的运行时错误（或更糟，一种微妙的内存覆盖问题），因为编译器无法确定对象的类型是否正确以及我们正在调用的方法是否实际存在。

为解决此问题，我们可以使用基于运行时类型信息的技术。本质上，因为每个对象在运行时“知道”其类型及其父类。我们可以使用 `is` 运算符或 TObject 类的一些方法来请求此信息。`is` 运算符的参数是一个对象和一个类类型，返回值为布尔值：

```
if MyAnimal is TDog then
  ...
```

仅当 MyAnimal 对象当前引用的是 TDog 类的对象或 TDog 的兼容派生类型时，`is` 表达式才计算为 True。这意味着，如果你测试存储在 TAnimal 变量中的 TDog 对象是否真的是 TDog 对象，测试将成功。换句话说，如果可以安全地将对象（MyAnimal）赋值给数据类型（TDog）的变量，则该表达式计算为 True。

**note** is 运算符的实际实现由 TObject 类的 InheritsFrom 方法提供。因此，你可以将相同的表达式写为 MyAnimal.InheritsFrom(TDog)。直接使用此方法的原因在于，它也可以应用于类引用以及其他不支持 is 运算符的特殊用途类型。

既然你确定该动物是一只狗，你可以使用直接类型转换（通常这是不安全的），编写以下代码：

```
if MyAnimal is TDog then
begin
  MyDog := TDog (MyAnimal);
  Text := MyDog.Eat;
end;
```

相同的操作可以通过另一个相关的类型转换运算符 as 直接完成，它仅在请求的类与实际类兼容时才转换对象。as 运算符的参数是一个对象和一个类类型，结果是一个“转换”为新类类型的对象。我们可以编写以下片段：

```
MyDog := MyAnimal as TDog;
Text := MyDog.Eat;
```

如果我们只想调用 Eat 函数，还可以使用更简短的表示法：

```
(MyAnimal as TDog).Eat;
```

此表达式的结果是 TDog 类数据类型的对象，因此你可以向其应用该类的任何方法。传统转换与使用 as 转换之间的区别在于，后者会检查对象的实际类型，如果类型与你尝试转换的目标类型不兼容，则会引发异常。引发的异常是 EInvalidCast（异常将在下一章中描述）。

**note** 相比之下，在 C# 语言中，如果对象不兼容类型，as 表达式将返回 nil，而直接类型转换会引发异常。因此，基本上这两种操作与 Object Pascal 相反。

为避免此异常，请使用 is 运算符，如果成功，则执行普通类型转换（事实上，没有理由按顺序使用 is 和 as，即执行两次类型检查——尽管你经常会看到 is 和 as 的联合使用）：

```
if MyAnimal is TDog then
  TDog(MyAnimal).Eat;
```

这两个类型转换运算符在 Object Pascal 中非常有用，因为你经常希望编写可与多个相同类型甚至不同类型的组件一起使用的通用代码。例如，当组件作为参数传递给事件响应方法时，会使用泛型数据类型（`TObject`），因此你通常需要将其转换回原始组件类型：

```
procedure TForm1.ButtonClick(Sender: TObject);
begin
  if Sender is TButton then
end;
```

这是一种常用技术，我将在后面的一些示例中使用它（事件将在第 10 章中介绍）。

这两个类型转换运算符 `is` 和 `as` 功能极其强大，你可能会想将其视为标准编程结构。尽管它们确实功能强大，但你可能应该将其使用限制在特殊情况。当你需要解决涉及多个类的复杂问题时，请先尝试使用多态。只有在多态本身无法应用的特殊情况下，才应尝试使用类型转换运算符来补充它。

**note** 使用类型转换运算符对性能有轻微的负面影响，因为它必须遍历类层次结构以查看类型转换是否正确。如前所述，虚方法调用只需要一次内存查找，速度快得多。

## 可视窗体继承

继承不仅用于库类或你编写的类，而且在整个基于 Object Pascal 的开发环境中也非常普遍。如前所述，当你在 IDE 中创建窗体时，这是一个继承自 `TForm` 的类的实例。因此，任何可视应用程序都具有基于继承的结构，即使在你最终将大部分代码编写在简单事件处理程序中的情况也是如此。

不过，即使是经验更丰富的开发者也鲜为人知的是，你可以从已创建的窗体继承一个新窗体，这一功能通常称为 _可视窗体继承_（这是 Object Pascal 开发环境相当独特的特性）。

这里有趣的地方在于，你可以直观地看到继承的威力在发挥作用，并直接理解其规则！这在实践中也有用吗？嗯，它大多



取决于你正在构建的应用程序类型。如果它包含多个窗体，其中一些彼此非常相似或仅包含通用元素，那么你可以将通用组件和通用事件处理程序放在基窗体中，并将特定行为和组件添加到子类中。另一种常见场景是使用可视窗体继承来为特定公司定制应用程序中的某些窗体，而无需重复任何源代码（这就是最初使用继承的核心原因）。

你还可以使用可视窗体继承来为不同的操作系统和外形规格（例如从手机到平板电脑）定制应用程序，而无需重复任何源代码或窗体定义代码；只需从标准窗体继承客户端的特定版本即可。请记住，可视继承的主要优势在于你可以稍后更改原始窗体并自动更新所有派生窗体。这是面向对象编程语言中继承的一个众所周知的优势。但还有一个有益的副作用：多态性。你可以向基窗体添加虚方法，并在子类窗体中重写它。然后你可以引用这两个窗体，并为每个窗体调用此方法。

**注意** 构建具有相同元素的窗体的另一种方法是依赖于框架，即对窗体面板进行可视组合。在这两种情况下，在设计时你都可以处理窗体的两个版本。但是，在可视窗体继承中，你定义的是两个不同的类（父类和派生类），而使用框架时，你处理的是一个框架类及其由窗体承载的该框架实例。

## 从基窗体继承

一旦你清楚地了解继承是什么，管理可视窗体继承的规则就非常简单。基本上，子类窗体与父窗体具有相同的组件，此外还有一些新组件。你不能移除基类的组件，尽管（如果它是可视控件）你可以将其设为不可见。重要的是，你可以轻松更改继承组件的属性。

请注意，如果你更改继承窗体中某个组件的属性，那么在父窗体中对同一属性的任何修改都将无效。更改组件的其他属性也会影响继承的版本。你可以通过使用对象检查器的“还原为继承”本地菜单命令来重新同步两个属性值。将两个属性设置为相同值并重新编译代码也能达到同样的效果。修改多个属性后，你可以通过应用组件本地菜单的“还原为继承”命令，将它们全部重新同步到基版本。

除了继承组件之外，新窗体还继承基窗体的所有方法，包括事件处理程序。你可以在继承窗体中添加新的处理程序，也可以重写现有的处理程序。

为了演示可视窗体继承的工作原理，我构建了一个名为 visualInheritTest 的非常简单的示例。我将逐步介绍如何构建它。首先，启动一个新的移动项目，并向其主窗体添加两个按钮。然后选择 File ▶ New，并在“新建项目”对话框中选择“可继承项”页面（参见图 8.3）。在这里，你可以选择要从中继承的窗体。

### 图 8.3:
“新建项目”对话框
允许你
创建继承
窗体。

![](img/47bdac4d840fa912ac17517f9e6c54fe_249_0.png)

新窗体具有相同的两个按钮。以下是新窗体的初始文本描述：

```
inherited Form2: TForm2
Caption = 'Form2'
...
end
```

以下是其初始类声明，你可以看到基类不是通常的 TForm，而是实际的窗体类：

```
type
TForm2 = class(TForm1)
private
  {Private declarations}
public
  {Public declarations}
end;
```

请注意文本描述中 inherited 关键字的存在；还要注意，窗体确实包含一些组件，尽管它们是在基类窗体中定义的。如果你更改其中一个按钮的标题并添加一个新按钮，文本描述将相应更改：

```
inherited Form2: TForm2
  Caption = 'Form2'
  ...
  inherited Button1: TButton
    Text = 'Hide Form'
  end
  object Button3: TButton
    Text = 'New Button'
    OnClick = Button3Click
  end
end
```

仅列出具有不同值的属性，因为其他属性只是按原样继承。

### 图 2.7:
VirtualInheritTest
示例在运行时的
两个窗体

![](img/47bdac4d840fa912ac17517f9e6c54fe_250_0.png)

第一个窗体中的每个按钮都有一个 OnClick 处理程序，代码很简单。第一个按钮显示第二个窗体调用其 Show 方法；第二个按钮显示一条简单消息。

继承窗体中会发生什么？首先，我们应该更改 Show 按钮的行为，将其实现为 Hide 按钮。这意味着不执行基类事件处理程序（因此我们注释掉了默认的 inherited 调用）。对于 Hello 按钮，我们可以在基类显示的消息基础上添加第二条消息，方法是保留 inherited 调用：

```
procedure TForm2.Button1Click(Sender: TObject);
begin
  // inherited;
  Hide;
end;
procedure TForm2.Button2Click(Sender: TObject);
begin
  inherited;
  ShowMessage ('Hello from Form2');
end;
```

请记住，与继承方法不同，继承方法可以使用 inherited 关键字调用同名的基类方法；而在事件处理程序中，inherited 关键字表示调用基窗体的相应事件处理程序（无论事件处理程序方法名称如何）。

当然，你也可以将基窗体的每个方法视为你窗体的方法，并自由调用它们。这个示例让你探索可视窗体继承的一些特性，但要了解其真正威力，你需要查看比本书篇幅所允许的更复杂的实际示例。

## 09: 处理异常

在深入介绍 Object Pascal 语言中类的其他特性之前，我们需要关注一组特定的对象，这些对象用于处理错误条件，称为异常。

异常处理的理念是通过以简单且统一的方式处理软件或硬件错误（以及任何其他类型的错误）来使程序更加健壮。程序可以在发生此类错误时继续运行，或优雅地终止，从而允许用户在退出前保存数据。异常允许你将错误处理代码与常规代码分开，而不是将两者交织在一起。最终，你编写的代码更加紧凑，且不受与实际编程目标无关的维护琐事的干扰。

另一个好处是，异常定义了一种统一且通用的错误报告机制，该机制也被组件库使用。在运行时，当出现问题时，系统会引发异常。如果你的代码编写得当，它可以确认问题并尝试解决；否则，异常会被传递给其调用代码，以此类推。最终，如果你的代码中没有任何部分处理异常，系统通常会处理它，通过显示标准错误消息并尝试继续程序。在代码在任何异常处理块之外执行的罕见场景中，引发异常会导致程序终止。Object Pascal 中异常处理的整个机制基于五个独立的关键字：

- try 标记受保护代码块的开始
- except 标记受保护代码块的结束并引入异常处理代码
- on 标记单个异常处理语句，与特定异常相关联，每个语句的语法为 `on exception-type do statement`
- finally 用于指定必须始终执行的代码块，即使发生异常也是如此
- raise 是用于触发异常的语句，其参数为异常对象（此操作在其他编程语言中称为 throw）

这是 Object Pascal 中异常处理关键字与基于 C++ 异常语法的语言（如 C# 和 Java）的简单对比表：

| try | try |
| except on | catch |
| finally | finally |
| raise | throw |

一般来说，使用 C++ 语言的术语，你抛出一个异常对象并按类型捕获它。Object Pascal 中也是如此，你将异常对象传递给 raise 语句，并作为 except on 语句的参数接收它。

## Try-Except 块

让我从一个相当简单的 try-except 示例开始（ExceptionsTest 应用程序项目的一部分），它具有一个通用的异常处理块：

```pascal
function DividePlusOne (A, B: Integer): Integer;
begin
  try
    Result := A div B; // raises exception if B equals 0
    Inc (Result);
  except
    Result := 0;
  end;
end;
```



end;

**注意** 当你在调试器中运行程序时，调试器默认会在遇到异常时停止程序，即使有异常处理程序。当然，这通常是你想要的，因为你会知道异常发生的位置，并可以逐步查看处理程序的调用。如果你只想在异常被正确处理时让程序运行，并查看用户会看到的内容，请使用“不调试运行”命令。

请注意，“屏蔽”异常并将结果设置为 0 确实很有意义，但代码足以在合理的编码场景下理解核心机制。这是用于调用函数的事件处理程序的代码：

```
var
  N: Integer;
begin
  N := DividePlusOne (10, Random(3));
  Show (N.ToString);
```

如你所见，程序使用随机生成的值，因此当你单击按钮时，可能处于有效情况（3 次中有 2 次）或无效情况。这样可能会有两种不同的程序流程：

- 如果 B 不为零，程序执行除法，执行递增，然后跳过其后的 except 块直到 end 语句（//more）
- 如果 B 为零，除法引发异常，所有后续语句都被跳过（在此例中只有一条）直到第一个封闭的 try-except 块，该块将被执行。异常块之后，程序不会返回到原始语句，而是跳过直到 except 块之后，执行其后的第一条语句（//more）。

描述这种异常模型的一种方式是说它遵循非恢复方法。在发生错误时，尝试处理错误条件并返回到导致错误的语句是非常危险的，因为此时程序的状态可能是未定义的。异常会显著改变执行流程，跳过后续语句的执行并回滚堆栈，直到找到适当的错误处理代码。

上面的代码有一个非常简单的 except 块，没有 on 语句。当你需要处理多种类型的异常（或多种异常类类型）或想要访问传递给块的异常对象时，你需要有一个或多个 on 语句：

```
function DividePlusOneBis (A, B: Integer): Integer;
begin
  try
    Result := A div B; // error if B equals 0
    Result := Result + 1;
except
on E: EDivByZero do
begin
Result := 0;
ShowMessage (E.Message);
end;
end;
```

在异常处理语句中，我们捕获由运行时库定义的 EDivByZero 异常。有许多这样的异常类型，涉及运行时问题（例如除以零或错误的动态转换）、系统问题（例如内存不足错误）或组件错误（例如错误的索引）。所有这些异常类都继承自基类 Exception，该基类提供了一些最小功能，例如我在上面代码中使用的 Message 属性。这些类形成一个具有某种逻辑结构的实际层次结构。

请注意，虽然 Object Pascal 中的类型通常以字母 T 开头，但异常类是这一规则的例外，通常以字母 E 开头。

## 异常层次结构

以下是运行时库 System.SysUtils 单元中定义的核心异常类的部分列表（大多数其他系统库会添加它们自己的异常类型）：

- Exception:
- EArgumentException
- ArgumentOutOfRangeException
- ArgumentNilException
- EPathTooLongException
- ENotSupportedException
- EDirectoryNotFoundException
- EFileNotFoundException
- EPathNotFoundException
- EInOutError
- ExternalException
- EInvalidException
- ENoConstructException
- EAbort
- EHeapException
- EOutOfMemory
- EInvalidPointer
- EInOutError
- EExternalException
- EExternalException
- EIntError
- EDivByZero
- ERangeError
- EIntOverflow
- EMathError
- EInvalidOp
- EZeroDivide
- EOverflow
- EUnderflow
- EAccessViolation
- EPrivilege
- EControlC
- EEqu
- EInvalidCast
- EConvertError
- ECodeSetConversion
- EVariantError
- EPropReadOnly
- EPropWriteOnly
- EAssertionFailed
- EBreakException
- EIntCastError
- EInvalidContainer
- EInvalidInsert
- EPackageError
- ECFError
- EOSError
- ESafeCallException
- EMonitor
- EMonitorLockException
- ENoMonitorSupportException
- EProgrammerNotFound
- ENotImplemented
- EObjectDisposed
- EJNIException

**注意** 我不知道你怎么看，但我仍然需要弄清楚我认为最奇怪的异常类（即 EProgrammerNotFound 异常）的确切使用场景。

现在你已经了解了核心异常层次结构，我可以补充之前关于 `except-on` 语句描述的一点信息。这些语句按顺序求值，直到系统找到与引发的异常对象类型匹配的异常类。现在使用的匹配规则是我们在上一章中考察的类型兼容性规则：异常对象与其自身特定类型的任何基类型兼容（就像 `TDog` 对象与 `TAnimal` 类兼容一样）。

这意味着你可以有多个匹配异常的异常处理程序类型。如果你希望能够处理更细粒度的异常（层次结构中的较低类），同时在没有之前匹配项的情况下处理更通用的异常，则必须按从更具体到更通用的顺序（或从子异常类到其父类）列出处理程序块。另外，如果你为 Exception 类型编写处理程序，它将是一个捕获所有异常的子句。

以下是一个包含两个处理程序的代码片段：

```
function dividePlusOne (A, B: Integer): Integer;
begin
  try
    Result := A div B; // error if B equals 0
    Result := Result + 1;
  except
    on EDivByZero do
    begin
      Result := 0;
      MessageDlg ('Divide by zero error',
        mtError, [mbOK], 0);
    end;
    on E: Exception do
    begin
      Result := 0;
      MessageDlg (E.Message,
        mtError, [mbOK], 0);
    end;
  end; // end of except block
end;
```

在这段代码中，同一个 try 块后面有两个不同的异常处理程序。你可以有任意数量的这些处理程序，它们按上述说明的顺序求值。

请记住，为每个可能的异常使用处理程序通常不是一个好选择。最好将未知异常留给系统。默认异常处理程序通常会在消息框中显示异常类的错误消息，然后恢复程序的正常运行。

> 注意 你可以通过为 Application.OnException 事件提供方法来实际修改正常的异常处理程序，例如将异常消息记录到文件中，而不是将其显示给用户。

## 引发异常

在 Object Pascal 编程中，你遇到的大多数异常都由系统生成，但你也可以在自己的代码中引发异常，当你在运行时发现无效或不一致的数据时。

在大多数情况下，对于自定义异常，你会定义自己的异常类型。只需创建默认异常类或我们上面看到的其现有子类之一的新子类即可：

```
type EArrayFull = class (Exception);
```

在大多数情况下，你不需要向新异常类添加任何方法或字段，声明一个空的派生类就足够了。

这种异常类型的场景是一个向数组添加元素的方法，在数组已满时引发错误。这是通过创建异常对象并将其传递给 raise 关键字来完成的：

```
if MyArray.Full then raise EArrayFull.Create ('array full');
```

这个 Create 方法（从基类 Exception 继承）有一个字符串参数，用于向用户描述异常。

注意 你不需要担心销毁为异常创建的对象，因为它将由异常处理程序机制自动删除。

使用 raise 关键字的第二种场景。在 except 块中，你可能想要执行一些操作但不捕获异常，让它流向外围的异常处理程序块。在这种情况下，你可以不带参数调用 raise。此操作称为重新引发异常。

### 异常与堆栈

当程序引发异常且当前例程不处理它时，你的方法和函数调用堆栈会发生什么？程序开始在堆栈上已有的函数中查找处理程序。这意味着程序会退出现有函数，不执行剩余语句。要了解其工作原理，你可以使用调试器，也可以添加一些简单的输出行，以便在执行某个源代码语句时收到通知。在下一个应用程序项目 ExceptionFlow 中，我采用了第二种方法。

例如，当你在 ExceptionFlow 应用程序项目的窗体中按下 Raise1 按钮时，会引发异常且不予处理，因此代码的最终部分将永远不会执行：

```
procedure TForm1.ButtonRaise1Click(Sender: TObject); begin



```
// unguarded call
AddToArray (24);
Show ('Program never gets here');
end;
```

请注意，此方法会调用 AddToArray 过程，该过程必然会引发异常。当异常被处理时，执行流会从处理程序之后继续，而不是从引发异常的代码之后继续。请参考此修改后的方法：

```
procedure TForm1.ButtonRaise2Click(Sender: TObject);
begin
  try
    // this procedure raises an exception
    AddToArray (24);
    Show ('Program never gets here');
  except
    on E: EArrayFull do
      Show ('Handle the exception');
  end;
  Show ('ButtonRaise1Click call completed');
end;
```

最后一次 Show 调用将在第二次之后立即执行，而第一次始终会被忽略。建议运行程序、修改其代码并进行实验，以充分理解引发异常时的程序流程。

> **注意** 鉴于处理异常的代码位置与引发异常的位置不同，能够知道异常实际是在哪个方法中引发的将是一件好事。虽然有方法可以在引发异常时获取堆栈跟踪，并使该信息在处理程序中可用，但这确实是一个高级话题，我不打算在此涵盖。在大多数情况下，Object Pascal 开发人员依赖于第三方库和工具（例如来自 Jedi Component Library 的 JclDebug、MadExcept 或 EurekaLog）。

## finally 块

迄今为止，我提到过但尚未使用的异常处理第四个关键字是 finally。finally 块用于执行某些操作（通常是清理操作），这些操作应始终执行。事实上，无论是否发生异常，finally 块中的语句都会被处理。相反，try 块后面的普通代码仅在未引发异常或异常已被引发并处理时才会执行。换句话说，finally 块中的代码始终在 try 块的代码之后执行，即使引发了异常。

请参考此方法（ExceptFinally 应用程序项目的一部分），它执行一些耗时操作，并在窗体标题中显示其状态：

```
procedure TForm1.btnWrongClick(Sender: TObject);
var
  I, J: Integer;
begin
  Caption := 'Calculating';
  J := 0;
  // long (and wrong) computation...
  for I := 1000 downto 0 do
    J := J + J div I;
  Caption := 'Finished';
  Show ('Total: ' + J.ToString);
end;
```

由于算法中存在错误（变量 I 可能达到 0 值，且也用于除法运算），程序会中断，但不会重置窗体标题。这就是 try-finally 块的用途：

```
procedure TForm1.btnTryFinallyClick(Sender: TObject);
var
  I, J: Integer;
begin
  Caption := 'Calculating';
  J := 0;
  try
    // long (and wrong) computation...
    for I := 1000 downto 0 do
      J := J + J div I;
    Show ('Total: ' + J.ToString);
  finally
    Caption := 'Finished';
  end;
end;
```

当程序执行此函数时，无论是否发生任何类型的异常，它始终会重置光标。此版本函数的缺点是它不处理异常。

## finally 与 except

有趣的是，在 Object Pascal 语言中，try 块后面可以跟 except 或 finally 语句，但不能同时跟两者。鉴于你通常希望同时拥有两个块，典型的解决方案是使用嵌套的 try 块，将内部块与 finally 语句关联，将外部块与 except 语句关联，或者反之，具体取决于情况。以下是 ExceptFinally 应用程序项目中第三个按钮的代码：

```
procedure TForm1.btnTryTryClick(Sender: TObject);
var
  I, J: Integer;
begin
  Caption := 'Calculating';
  J := 0;
  try
    // long (and wrong) computation...
    for I := 1000 downto 0 do
      J := J + J div I;
    Show ('Total: ' + J.ToString);
  except
    on E: EDivByZero do
    begin
      // re-raise the exception with a new message
      raise Exception.Create ('Error in Algorithm');
    end;
  end;
  finally
    Caption := 'Finished';
  end;
end;
```

## 现实世界中的异常

异常是错误报告和错误处理的绝佳机制（指在更大的架构范围内，而不仅限于单个代码片段）。一般来说，异常不应替代检查本地错误条件（尽管有些开发人员确实这样使用）。

例如，如果你不确定文件名，在打开前检查文件是否存在，通常被认为比直接打开文件并使用异常来处理文件不存在的场景更好的方法。然而，在写入文件前检查磁盘空间是否充足，是一种在各处都进行检查意义不大的类型，因为这是一种极罕见的情况。

一种说法是，程序应检查常见的错误条件，并将不寻常和意外的情况留给异常处理机制。当然，两种场景之间的界限往往模糊不清，不同的开发人员会有不同的判断方式。

你必然会使用异常的地方，就是让不同的类和模块相互传递错误条件。与使用异常相比，返回错误代码极其繁琐且容易出错。在组件或库类中引发异常比在事件处理程序中更常见。你可能会编写大量代码而既不引发也不处理异常。

相反，在日常代码中极其重要且非常常见的是使用 finally 块来在发生异常时保护资源。你应始终使用 finally 语句保护引用外部资源的代码块，以避免在引发异常时发生资源泄漏。每当在单个函数或方法中打开和关闭、连接和断开、创建和销毁某物时，都需要使用 finally 语句。

最终，finally 语句让你即使在引发异常时也能保持程序稳定，使用户能够继续使用应用程序，或者（在出现更严重问题时）有序地关闭应用程序。

## 全局异常处理

如果事件处理程序引发的异常停止了标准执行流程，如果未找到异常处理程序，是否也会终止程序？对于控制台应用程序或其他特殊用途的代码结构来说，情况确实如此，而大多数可视化应用程序（包括基于 VCL 或 FireMonkey 库的应用程序）都有一个全局消息处理循环，它将每次执行包装在 try-except 块中，因此如果在事件处理程序中引发异常，该异常会被捕获。

此时会发生什么取决于库，但通常有一种编程方式可以使用全局处理程序拦截这些异常，或者显示错误消息。尽管某些细节有所不同，这对 VCL 和 FireMonkey 都适用。在之前的演示中，你在引发异常时看到了一个简单的错误消息。

如果你想更改该行为，可以处理全局 Application 对象的 OnException 事件。尽管此操作更多涉及应用程序的可视化库和事件处理方面，但它也与异常处理相关，因此值得在此介绍。

我采用了之前的应用程序项目，将其命名为 ErrorLog，并向主窗体添加了一个新方法：

```
public procedure LogException (Sender: TObject; E: Exception);
```

在 OnCreate 事件处理程序中，我添加了将方法挂钩到全局 OnException 事件的代码，之后我编写了全局处理程序的实际代码：

```
procedure TForm1.FormCreate(Sender: TObject);
begin
  Application.OnException := LogException;
end;

procedure TForm1.LogException(Sender: TObject; E: Exception);
begin
  Show('Exception ' + E.Message);
end;
```

> **注意** 你将在下一章中了解如何将方法指针分配给事件（如我上面所做）的详细信息。

在全局异常处理程序中添加新方法后，程序会将错误消息写入输出，而不会因错误消息停止应用程序。

## 异常与构造函数

围绕异常存在一个稍微高级一些的问题，即当在对象的构造函数中引发异常时会发生什么。并非所有 Object Pascal 程序员都知道，在这种情况下，该对象的析构函数（如果可用）会被调用。

了解这一点很重要，因为这意味着析构函数可能会针对部分初始化的对象被调用。理所当然地认为内部对象在析构函数中存在（因为它们在构造函数中创建），在实际发生错误时（即在第一个异常被处理之前引发另一个异常）可能会让你陷入危险境地。

这也意味着，try-finally 的正确顺序应涉及在块之外创建对象，因为编译器会自动保护它。因此，如果构造函数失败，无需释放对象。这就是为什么在 Object Pascal 中，保护对象的标准编码风格是编写：

```
AnObject := AClass.Create;
try
  // use the object...
finally
  AnObject.Free;
end;
```



**注意** TObject 类的两个特殊方法 AfterConstruction 和 BeforeDestruction 也会出现类似情况，它们是为 C++ 兼容性引入的伪构造函数和伪析构函数（但在 Object Pascal 中很少使用）。与普通构造函数和析构函数的情况类似，如果在 AfterConstruction 中引发异常，则会调用 BeforeDestruction（当然也会调用普通析构函数）。

请注意，使用启用 ARC 的 Object Pascal 编译器时，不需要使用 finally 块，因为在这种情况下对象内存的释放是自动的，我将在第 13 章中详细说明。鉴于我经常目睹在析构函数中正确释放对象时出现错误，让我通过一个实际演示进一步澄清这个问题，展示问题所在……以及实际修复方法。假设你有一个包含字符串列表的类，并编写以下代码来创建和销毁该类（constructorExcept 代码的一部分）：

```pascal
type
  TObjectWithList = class
  private
    FStringList: TStringList;
  public
    constructor Create(Value: Integer);
    destructor Destroy; override;
  end;

constructor TObjectWithList.Create(Value: Integer);
begin
  if Value < 0 then
    raise Exception.Create('Negative value not allowed');
  FStringList := TStringList.Create;
  FStringList.Add('one');
end;

destructor TObjectWithList.Destroy;
begin
  FStringList.Clear;
  FStringList.Free;
  inherited;
end;
```

乍一看，代码似乎是正确的。构造函数正在分配子对象，而析构函数正在正确释放它（在使用非 ARC 启用的 Object Pascal 编译器时这是必需的）。此外，调用代码的编写方式是：如果在构造函数之后引发异常，则会调用 Free 方法，但如果异常发生在构造函数中，则什么都不会发生：

```pascal
var
  Obj: TObjectWithList;
begin
  Obj := TObjectWithList.Create(-10);
  try
    // do something
  finally
    Show('Freeing object');
    Obj.Free;
  end;
end;
```

那么这行得通吗？绝对不行！当调用此代码时，会在构造函数中引发异常，此时还未创建字符串列表，系统会立即调用析构函数，析构函数尝试清除不存在的列表，从而引发访问违例或类似错误。

为什么会发生这种情况？同样，如果你颠倒构造函数中的顺序（先创建字符串列表，稍后引发异常），一切都能正常工作，因为析构函数确实需要释放字符串列表。但这不是真正的修复，只是一种权宜之计。你应始终考虑保护析构函数的代码，使其绝不假设构造函数已完全执行。这是一个示例：

```pascal
destructor TObjectWithList.Destroy;
begin
  if Assigned(FStringList) then
  begin
    FStringList.Clear;
    FStringList.Free;
  end;
  inherited;
end;
```

## 高级异常

> 这是本书中你初次阅读时可能希望跳过的章节之一，因为内容可能过于复杂。除非你已经对该语言有很好的了解，否则我建议跳到下一章。

在本章的最后部分，我将介绍一些与异常处理相关的更高级主题。我将介绍嵌套异常（RaiseOuterException）和拦截类的异常（RaisingException）。这些功能不是 Object Pascal 语言早期版本的一部分，为系统增加了强大的功能。

## 嵌套异常和 InnerException 机制

如果在异常处理程序中引发异常会发生什么？传统的回答是新异常将替换现有异常，因此常见的做法是至少合并错误消息，编写如下代码（不包含任何实际操作，仅显示与异常相关的语句）：

```pascal
procedure TFormExceptions.ClassicRaise;
begin
  try
    // do something...
    raise Exception.Create('Hello ');
  except on E: Exception do
    // try some fix...
    raise Exception.Create('Another: ' + E.Message);
  end;
end;
```

此代码是 AdvancedExcept 应用程序项目的一部分。在调用该方法并处理异常时，你将看到一个带有合并消息的单个异常：

```pascal
procedure TFormExceptions.btnTraditionalClick(
  Sender: TObject);
begin
  try
    ClassicRaise;
  except on E: Exception do
    Show('Message: ' + E.Message);
  end;
end;
```

（相当明显的）输出是：
Message: Another: Hello

现在 Object Pascal 提供了系统级的嵌套异常支持。在异常处理程序中，你可以创建并引发新异常，同时保持当前异常对象存活，并将其连接到新异常。为了实现这一点，Exception 类具有一个 InnerException 属性，用于引用前一个异常，以及一个 BaseException 属性，用于访问一系列中的第一个异常，因为异常嵌套可以是递归的。以下是与嵌套异常管理相关的 Exception 类元素：

```pascal
type
  Exception = class(TObject)
  private
    FAcquireInnerException: Boolean;
    FInnerException: Exception;
  protected
    procedure SetInnerException;
  public
    function GetBaseException: Exception; virtual;
    property BaseException: Exception read GetBaseException;
    property InnerException: Exception read FInnerException;
    class procedure RaiseOuterException(E: Exception); static;
    class procedure ThrowOuterException(E: Exception); static;
  end;
```

**注意** 静态类方法是类方法的一种特殊形式。此语言特性将在第 12 章中解释。

从用户角度来看，要在保留现有异常的同时引发异常，应调用 RaiseOuterException 类方法（或完全相同的 ThrowOuterException，后者使用面向 C++ 的命名）。处理此类异常时，可以使用新属性来访问更多信息。请注意，如基于源代码的文档所示，你只能在异常处理程序中调用 RaiseOuterException：

> 使用此函数可以在异常处理程序中引发异常实例，并希望“获取”活动异常并将其链接到新异常并保留上下文。这将导致 FInnerException 字段设置为当前正在使用的异常。
>
> 你只能在 except 块中调用此过程，且该新异常预期将在其他地方处理。

如需实际示例，可以参考 AdvancedExcept 应用程序项目。在此示例中，我添加了一种以新方式引发嵌套异常的方法（与前面列出的 ClassicRaise 方法相比）：

```pascal
procedure TFormExceptions.MethodWithNestedException;
begin
  try
    raise Exception.Create('Hello');
  except
    Exception.RaiseOuterException(
      Exception.Create('Another'));
  end;
end;
```

现在在处理此外部异常的处理程序中，我们可以访问两个异常对象（并尝试查看调用新 ToString 方法的效果）：

```pascal
try
  MethodWithNestedException;
except
  on E: Exception do
  begin
    Show('Message: ' + E.Message);
    Show('ToString: ' + E.ToString);
    if Assigned(E.BaseException) then
      Show('BaseException Message: ' +
        E.BaseException.Message);
    if Assigned(E.InnerException) then
      Show('InnerException Message: ' +
        E.InnerException.Message);
  end;
end;
```

此调用的输出如下：

```
Message: Another
ToString: Another
Hello
BaseException Message: Hello
InnerException Message: Hello
```

有两个需要注意的相关要点。首先，在单个嵌套异常的情况下，BaseException 属性和 InnerException 属性都引用同一个异常对象，即原始异常。其次，虽然新异常的消息仅包含实际消息，但通过调用 ToString，你可以访问所有嵌套异常的合并消息，它们由 sLineBreak 分隔（如你在 Exception.ToString 方法的代码中所见）。

在此情况下使用换行符会产生外观奇怪的输出，但一旦了解这一点，你就可以按喜好格式化，将换行符替换为你选择的符号，或将其分配给字符串列表的 Text 属性。

作为进一步的示例，让我展示引发两个嵌套异常时会发生什么。这是新方法：

```pascal
procedure TFormExceptions.MethodWithTwoNestedExceptions;
begin
  try
    raise Exception.Create('Hello');
  except
    begin
      try
        Exception.RaiseOuterException(
          Exception.Create('Another'));
      except
        Exception.RaiseOuterException(
          Exception.Create('A third'));
      end;
    end;
  end;
end;
```





这调用了一个与我们之前看到的相同的方法，并产生以下输出：

```
Message: A third
ToString: A third
Another
Hello
BaseException Message: Hello
InnerException Message: Another
```

这一次，BaseException 属性和 InnerException 属性引用不同的对象，ToString 的输出跨越三行。

## 拦截异常

Object Pascal 语言原始异常处理系统随时间添加的另一项高级功能是该方法：

```
procedure RaisingException(P: PExceptionRecord); virtual;
```

根据源代码文档：

> 此虚函数将在即将引发此异常之前被调用。在外部异常的情况下，这在对象创建后不久被调用，因为“引发”条件已经在进行中。

Exception 类中该函数的实现管理内部异常（通过调用内部的 SetInnerException），这可能解释了它最初被引入的原因，与内部异常机制同时引入。

无论如何，既然我们现在有了这个功能，就可以利用它。事实上，通过重写此方法，我们有一个始终被调用的单一后创建函数，无论使用哪个构造函数来创建异常。换句话说，您可以避免定义异常类的自定义构造函数，并让用户调用基础 Exception 类的多个构造函数之一，同时仍然具有自定义行为。例如，您可以记录给定类（或子类）的任何异常。

这是一个自定义异常类（在 AdvancedExcept 应用程序项目中再次定义），它重写了 RaisingException 方法：

```
type
  ECustomException = class (Exception)
  protected
    procedure RaisingException(
      P: PExceptionRecord); override;
  end;
```

```
procedure ECustomException.RaisingException(P: PExceptionRecord);
begin
  // log exception information
  FormExceptions.Show('Exception Addr: ' + IntToHex (
    Integer(P.ExceptionAddress), 8));
  FormExceptions.Show('Exception Mess: ' + Message);
  // modify the message
  Message := Message + ' (filtered)';
  // standard processing
  inherited;
end;
```

此方法实现的作用是记录有关异常的一些信息，修改异常消息，然后调用基类的标准处理（这是嵌套异常机制正常工作所必需的）。该方法在异常对象创建后但异常引发之前被调用。这一点可以从 Show 调用产生的输出在异常被调试器捕获之前生成中看出！同样，如果您在 RaisingException 方法中设置断点，调试器将在捕获异常之前在那里停止。

同样，嵌套异常和这种拦截机制在应用程序代码中不常用，因为它们更多是面向库和组件开发人员的语言特性。

## 10: 属性和事件

在过去三章中，我介绍了 Object Pascal 中 OOP 的基础知识，解释了这些概念，并展示了大多数面向对象语言中可用的功能是如何具体实现的。自 Delphi 早期以来，Object Pascal 语言就是一种完全面向对象的语言，但具有特定的 *风格*。事实上，它还充当了基于组件的可视化开发工具的语言。

这些并非互不相关的功能：对这种开发模型的支持基于一些核心语言特性，例如属性和事件，这些特性最初是在 Object Pascal 中引入的，早于任何其他语言，后来被少数几种 OOP 语言部分复制。例如，属性可以在 Java 和 C# 等语言中找到，但它们确实直接源自 Object Pascal……虽然我个人更喜欢原始实现，我稍后会解释。

Object Pascal 支持快速应用开发（RAD）和可视化编程的能力，是属性、published 访问说明符、事件、组件概念以及本章中介绍的其他一些想法的原因。

### 定义属性

什么是属性？属性可以描述为允许您访问和修改对象状态的标识符，可能通过副作用影响其行为。在 Object Pascal 中，属性通过字段或方法抽象和隐藏数据访问，使其成为封装的主要实现。描述属性的一种方式是“封装到极致”。

从技术上讲，属性是带有数据类型的标识符，它使用某些读取和写入说明符映射到实际数据。与 Java 或 C# 不同，在 Object Pascal 中，读取和写入说明符可以是 getter 或 setter 方法，也可以直接是字段。

例如，以下是使用常见方法（从字段读取，使用方法写入）为日期对象定义属性的示例：

```
private
  FMonth: Integer;
  procedure SetMonth(Value: Integer);
public
  property Month: Integer read FMonth write SetMonth;
```

要访问 Month 属性的值，此代码必须读取私有字段 FMonth 的值，而要更改值，它会调用 SetMonth 方法。更改值的代码（仅针对负值进行保护）可能如下所示：

```
procedure TDate.SetMonth (Value: Integer);
begin
  if value <= 0 then
    FMonth := 1
  else
    FMonth := Value;
end;
```

请注意，字段和属性的数据类型必须完全匹配（如果存在差异，可以使用简单的方法进行转换）；同样，setter 过程的单个参数类型或 getter 函数的返回值必须与属性类型完全匹配。

可能存在不同的组合（例如，我们也可以使用方法读取值，或在写入指令中直接更改字段），但使用方法更改属性值是最常见的。以下是同一属性的一些替代实现：

```
property Month: Integer read GetMonth write SetMonth;
property Month: Integer read FMonth write FMonth;
```

注意 编写访问属性的代码时，重要的是要意识到可能会调用方法。问题是，其中一些方法执行需要一些时间；它们还可能产生许多副作用，通常包括屏幕上控件的（缓慢）重绘。尽管属性的副作用很少被记录，但您应该意识到它们的存在，尤其是在尝试优化代码时。

属性的写入指令也可以省略，从而使属性成为只读属性：property Month: Integer read GetMonth;
从技术上讲，您也可以省略读取指令并定义一个只写属性，但这通常意义不大，而且非常少见。

### 与其他编程语言相比的属性

现在如果将此与 Java 或 C# 进行比较，在两种语言中，属性都映射到方法，但前者具有隐式映射（属性基本上是一种约定），而后者具有类似于 Object Pascal 的显式映射，即使仅映射到方法：

```
// properties in Java language
private int mMonth;
public int getMonth() { return mMonth; }
public void setMonth(int value) {
if (value <= 0)
mMonth = 1;
else
mMonth = value;
}
int s = date.getMonth();
date.setMonth(s+1);
// properties in C# language
private int mMonth;
public int mMonth {
get { return mMonth; }
set
if (value <= 0)
mMonth = 1;
else
mMonth = value;
}
}
date.Month++;
```

我并非想深入讨论各种编程语言中属性的相对优点，但正如我在本章介绍中提到的，我认为明确定义属性是一个有用的想法，而且将属性映射到字段而无需方法的额外负担所获得的进一步抽象层级也是一个非常好的补充。这就是为什么我更喜欢 Object Pascal 对属性的实现，而不是其他方案。

属性是一种非常可靠的 OOP 机制，是封装理念的非常周密的应用。本质上，您有一个名称，它隐藏了访问类信息的实现方式（无论是直接访问数据还是调用方法）。

事实上，使用属性，您最终会得到一个不太可能更改的接口。同时，如果您只想允许用户访问类中的某些字段，您可以轻松地将这些字段封装为属性，而不是将它们设为公共。您不需要编写更多代码（编写简单的 Get 和 Set 方法非常无聊），并且您仍然可以更改类的实现。即使您将直接数据访问替换为基于方法的访问，也根本不需要更改使用这些属性的源代码。您只需要重新编译它。可以将此视为将封装概念提升到最大程度！

注意 您可能会问，如果属性定义为直接访问私有变量，这是否消除了封装的一个优势？用户无法免受私有变量数据类型变化的影响，而使用 getter 和 setter 则可以。但是，鉴于用户将通过属性访问数据，类开发人员可以随时更改底层数据类型并引入 getter 和 setter，而不会影响使用它的代码。这就是为什么我称其为“封装到极致”。另一方面，这体现了 Object Pascal 的务实一面，即它允许程序员在适合情况时选择更简单的方式（以及快速的代码执行），并在需要时平稳过渡到“正规 OOP”方式。

不过，在 Object Pascal 中使用属性有一个注意事项。您通常可以为属性赋值或读取它，并且可以在表达式中自由使用属性。但是，您不能将属性作为引用参数传递给过程或方法。这是因为属性不是内存位置而是抽象，因此不能用作引用（var）参数。例如，与 C# 不同，您不能在属性上调用 Inc。





本章后面将介绍一个相关功能，即按引用传递属性。不过，这是一个使用较少的功能，需要启用特定的编译器设置才能使用，当然也绝非主流功能。

## 属性的代码补全

如果向类中添加属性可能看起来是件繁琐的工作，但 IDE 的编辑器允许你在编写属性声明的初始部分（在类中）时轻松自动补全属性，如下所示：

```
type
  TMyClass = class
  public
    property Month: Integer;
  end;
```

当光标位于属性声明上时，按 Ctrl+Shift+C 组合键，你将得到一个添加到类中的新字段，以及一个新的 setter 方法，属性定义中包含正确的映射，setter 方法的完整实现会按预期更改属性值。

换句话说，上面的代码通过一次按键（或使用编辑器本地菜单中的等效项）将变为：

```
type
  TMyClass = class
  private
    FMonth: Integer;
    procedure SetMonth(const Value: Integer);
  public
    property Month: Integer read FMonth write SetMonth;
  end;
```

```
{ TMyClass }
procedure TMyClass.SetMonth(const Value: Integer);
begin
  FMonth := Value;
end;
```

如果你也想要一个 getter 方法，请将定义中的读取部分替换为 GetMonth，如下所示：

```
property Month: Integer read GetMonth write SetMonth;
```

然后再次按 Ctrl+Shift+C，该函数也会被添加，但这次没有用于访问值的预定义代码：

```
function TMyClass.GetMonth: Integer;
begin
end;
```

## 向窗体添加属性

让我们看看使用属性进行封装的一个具体示例。这次，我将修改 IDE 为你创建的每个可视窗体生成的窗体类……我还将利用类完成功能。

当应用程序有多个窗体时，从一个窗体访问另一个窗体的信息通常很方便。你可能会想添加一个公共字段，但这总是个坏主意。每当你想要使窗体的某些信息可供其他窗体使用时，你应该使用属性。

只需在窗体类声明中写入属性名称和类型：

```
property Clicks: Integer;
```

然后按 Ctrl+Shift+C 激活代码补全。你将看到以下效果：

```
type
  TFormProp = class(TForm)
  private
    FClicks: Integer;
    procedure SetClicks(const value: Integer);
  public
    property Clicks: Integer
    read FClicks write SetClicks;
  end;
```

```
implementation
procedure TFormProp.SetClicks(const Value: Integer);
begin
  FClicks := Value;
end;
```

不用说，这为你节省了大量输入。现在，当用户单击窗体时，你可以通过编写以下行来增加点击计数，就像我在 FormProperties 应用程序项目的窗体 OnMouseDown 事件中所做的那样：

```
Clicks := Clicks + 1;
```

你可能会想，直接增加 FClicks 怎么样？嗯，在这个特定场景下那可能有效，但你也可以使用 SetClicks 方法来更新用户界面并实际显示当前值。如果你绕过属性直接访问字段，setter 的副作用将不会执行，显示可能会不同步。

这种封装的另一个优点是，你可以从另一个窗体以恰当抽象的方式引用点击次数。事实上，窗体类中的属性不仅可以用于访问自定义值，还可以用于封装对窗体组件的访问。例如，如果你有一个带有用于显示某些信息的标签的窗体，并且想要从次要窗体修改文本，你可能会想写：

```
Form1.StatusLabel.Text := 'new text';
```

这是一种常见做法，但不是好做法，因为它没有对窗体结构或组件提供任何封装。如果你在应用程序的许多地方都有类似代码，并且后来决定修改窗体的用户界面（将 `StatusLabel` 对象替换为另一个控件），你将不得不在许多地方修复代码。

替代方案是使用方法，或者更好的，使用属性来隐藏特定控件。你可以按照上述步骤添加带有读取和写入方法的属性，或者像下面这样完整输入它们：

```
property StatusText: string read GetStatusText write SetStatusText;
```

然后再次按 Ctrl+Shift+C 组合键，让编辑器添加读取和写入属性的两个方法的定义：

```
function TFormProp.GetStatusText: string;
begin
  Result := LabelStatus.Text;
end;

procedure TFormProp.SetStatusText(const Value: string);
begin
  LabelStatus.Text := Value;
end;
```

请注意，在这种情况下，属性不是映射到类的本地字段，而是映射到子对象（标签）的字段（如果你使用了自动代码生成，请记住实际删除编辑器可能代表你添加的 `FStatusText` 属性）。

在程序的其他窗体中，你可以简单地引用窗体的 `StatusText` 属性，如果用户界面发生变化，只有属性的 `Set` 和 `get` 方法会受到影响。你甚至可以在原始窗体内部也做同样的事，使两个属性的代码更加独立：

```
procedure TFormProp.SetClicks(const Value: Integer);
begin
  FClicks := Value;
  StatusText := FClicks.ToString + ' clicks';
end;
```

## 向 TDate 类添加属性

在第 7 章中，我构建了一个 TDate 类。现在我们可以使用属性来扩展它。这个新的应用程序项目 DateProperties，基本上是第 7 章中 ViewDate 应用程序项目的扩展。以下是类的新声明。它有一些新方法（用于设置和获取属性的值）和四个属性：

```
type
  TDate = class
  private
    fDate: TDateTime;
    function GetYear: Integer;
    function GetDay: Integer;
    function GetMonth: Integer;
    procedure SetDay(const Value: Integer);
    procedure SetMonth(const Value: Integer);
    procedure SetYear(const Value: Integer);
  public
    constructor Create; overload;
    constructor Create(y, m, d: Integer); overload;
    procedure SetValue(y, m, d: Integer); overload;
    procedure SetValue(NewDate: TDateTime); overload;
    function LeapYear: Boolean;
    procedure Increase(NumberOfDays: Integer = 1);
    procedure Decrease(NumberOfDays: Integer = 1);
    function GetText: string; virtual;
    property Day: Integer read GetDay write SetDay;
    property Month: Integer read GetMonth write SetMonth;
    property Year: Integer read GetYear write SetYear;
    property Text: string read GetText;
  end;
```

Year、Day 和 Month 属性使用相应的方法读取和写入它们的值。以下是与 Month 属性相关的两个方法：

```
function TDate.GetMonth: Integer;
var
  y, m, d: word;
begin
  DecodeDate(fDate, y, m, d);
  Result := m;
end;
procedure TDate.SetMonth(const Value: Integer);
begin
  if (Value < 1) or (Value > 12) then
    raise EDateOutOfRange.Create('Invalid month');
  SetValue(Year, Value, Day);
end;
```

对 SetValue 的调用执行日期的实际编码，在出错时引发异常。我定义了一个自定义异常类，每当值超出范围时都会引发它：

```
type
  EDateOutOfRange = class(Exception);
```

第四个属性 Text 仅映射到读取方法。该函数被声明为虚方法，因为它被 TNewDate 子类替换。属性的 Get 或 Set 方法没有理由不使用晚期绑定（这是第 8 章详细解释的一个功能）。

在这个示例中重要的是要认识到，属性并不直接映射到数据。它们只是从与属性看起来所暗示的不同类型和不同结构的存储信息中计算得出的。

在使用新属性更新类后，我们现在可以在适当的时候更新示例以使用属性。例如，我们可以直接使用 Text 属性，并可以使用一些编辑框让用户读取或写入三个主要属性的值。当按下 btnRead 按钮时会发生这种情况：

```
procedure TDateForm.BtnReadClick(Sender: TObject);
begin
  EditYear.Text := IntToStr(TheDay.Year);
  EditMonth.Text := IntToStr(TheDay.Month);
  EditDay.Text := IntToStr(TheDay.Day);
end;
```

btnWrite 按钮执行相反的操作。你可以以下列两种方式之一编写代码：

```
// direct use of properties
TheDay.Year := StrToInt(EditYear.Text);
TheDay.Month := StrToInt(EditMonth.Text);
TheDay.Day := StrToInt(EditDay.Text);

// update all values at once
TheDay.SetValue(StrToInt(EditMonth.Text),
  StrToInt(EditDay.Text),
  StrToInt(EditYear.Text));
```

两种方法之间的区别在于当输入不对应有效日期时会发生什么。当我们分别设置每个值时，程序可能会更改年份，然后引发异常并跳过执行其余代码，因此日期只被部分修改。当我们一次性设置所有值时，要么它们都正确并全部设置，要么有一个无效且日期对象保留原始值。





## 使用数组属性

属性通常允许你访问单个值，即使该值属于复杂数据类型。Object Pascal 还定义了数组属性，即在 C# 中称为索引器的内容。数组属性是带有进一步参数的属性，该参数可以是任何数据类型，用作索引或（更一般地说）实际值的选择器。

以下是使用整数索引并引用整数值的数组属性定义示例：

```
private
  function GetValue(I: Integer): Integer;
  procedure SetValue(I: Integer; const Value: Integer);
public
  property value [I: Integer]: Integer read GetValue write SetValue;
```

数组属性必须映射到带有表示索引的额外参数的读取和写入方法……你可以使用代码补全来定义这些方法，如同定义常规属性一样。值和索引有许多组合，RTL 中的少数几个类大量使用数组属性。例如，TStrings 类定义了 5 个：

```
property Names[Index: Integer]: string read GetName;
property objects[Index: Integer]: TObject
  read GetObject write PutObject;
property Values[const Name: string]: string
  read GetValue write SetValue;
property ValueFromIndex[Index: Integer]: string
  read GetValueFromIndex write SetValueFromIndex;
property Strings[Index: Integer]: string
  read GetString write PutString;
property value [I: Integer]: Integer default;
```

虽然这些数组属性中的大多数都使用列表中的字符串索引作为参数，但其他一些则使用字符串作为查找或搜索值（如上面的 Values 属性）。这些定义中的最后一个使用了另一个有用的功能：它被标记为 default 关键字。这是一个强大的语法助手：可以省略数组属性的名称，因此可以直接在相关对象上应用方括号运算符。因此，如果你有一个此 TStrings 类型的对象 slist，以下两条语句将读取相同的值：

```
slist.Strings[1]
slist[1]
```

换句话说，默认数组属性提供了一种为任何对象定义自定义 [ ] 运算符的方法。

## 按引用设置属性

这是一个相当高级的主题（也是一个很少使用的功能），如果你不熟悉 Object Pascal，可能应该跳过。但如果你熟悉，很有可能从未听说过这个功能。

当 Object Pascal 编译器扩展以原生支持 Windows COM 编程时，它获得了处理“按引用设置”属性（COM 术语）或可以接收引用而非值的属性的能力。

> note “按引用设置”是 Chris Bensen 在介绍此功能的博客文章中为此功能命名的：http://chrisbensen.blogspot.com/2008/04/delphi-put-by-ref-properties.html（当时 Chris 是该产品的研发工程师）。

这是通过在设置方法中使用 var 参数来实现的。鉴于这可能导致相当尴尬的场景，该功能（虽然仍是语言的一部分）被视为更多是例外而非规则，这就是为什么它默认不启用。换句话说，要启用此功能，你必须使用编译器指令专门请求它：

```
{$VARPROPSETTER ON}
```

没有此指令，以下代码将无法编译并发出错误“E2282 Property setters cannot take var parameters”：

```
type
TMyIntegerClass = class
private
fNumber: Integer;
function GetNumber: Integer;
procedure SetNumber(var Value: Integer);
public
property Number: Integer
read GetNumber write SetNumber;
end;
```

此类是 varProp 应用程序项目的一部分。现在非常奇怪的是，你可以在属性设置器中产生副作用：

```
procedure TMyIntegerClass.SetNumber(var Value: Integer);
begin
Inc(Value); // side effect
fNumber := Value;
end;
```

另一个非常不寻常的效果是，你不能将常量值赋给属性，只能赋给变量（这与任何涉及按引用传递参数的调用一样，是可以预期的）：

```
var
  mic: TMyIntegerClass;
  n: Integer;
begin
  ...
  mic.Number := 10; // Error: E2036 Variable required
  mic.Number := n;
```

虽然这不是你经常使用的功能，但这是一种相当高级的属性思考方式，它允许你初始化或更改分配给它的值。这可能导致极其奇怪的代码，例如：

```
  n := 10;
  mic.Number := n;
  mic.Number := n;
  Show(mic.Number.ToString);
```

两个连续的相同赋值看起来相当奇怪，但它们确实会产生副作用，将实际数字变为 12。这可能是获得该结果的最绕弯且毫无意义的方式...

## published 访问说明符

除了 public、protected 和 private 访问指令（以及较少使用的 strict private 和 strict protected）之外，Object Pascal 语言还有一个非常特殊的指令，称为 published。已发布的属性（或字段或方法）不仅在运行时可用（如 public 一样），而且会生成可查询的扩展运行时信息（RTTI）。

事实上，在编译型语言中，编译后的符号由编译器处理，在测试应用程序时可供调试器使用，但通常在运行时不会留下任何痕迹。换句话说（至少在 Object Pascal 的早期），如果一个类有一个名为 Name 的属性，你可以在代码中使用它来与该类交互，但你无法判断一个类是否具有与给定字符串“Name”匹配的属性。

> note Java 和 C# 语言都是编译型语言，它们利用复杂的虚拟执行环境，因此拥有广泛的运行时信息，通常称为反射。Object Pascal 语言在几年后引入了反射（也称为扩展 RTTI），因此它既保留了与 published 关键字相关的基本 RTTI（在本章中探讨），也保留了在第 16 章中介绍的更全面的反射形式。

为什么需要关于类的这些额外信息？这是 Object Pascal 库所依赖的组件模型和可视化编程模型的基础之一。这些信息中的一些在开发环境的设计时使用，用于用组件提供的属性列表填充对象检查器。这不是硬编码列表，而是通过对编译代码的运行时检查生成的内容。

另一个示例，可能现在有点复杂，不宜深入探讨，就是创建 FMX 和 DFM 文件及其伴随可视化窗体背后的流式处理机制。流式处理将仅在第 18 章中介绍，因为它更多属于运行时库而非核心语言。

总结这个概念，当你编写供自己或他人在开发环境中使用的组件时，经常使用 published 关键字很重要。通常，组件的 published 部分仅包含属性，而窗体类也使用 published 字段和方法，我将在后面介绍。

## 设计时属性

本章前面我们已经看到，属性在封装类数据方面起着重要作用。它们还在实现可视化开发模型方面发挥着根本作用。事实上，你可以编写一个组件类，使其在开发环境中可用，通过将其添加到设计图面来创建对象，并使用对象检查器与其属性交互。并非所有属性都可以在此场景中使用，只有组件类中标记为 published 的属性才可以。

这就是为什么 Object Pascal 程序员区分设计时属性和仅运行时属性。设计时属性是类声明中 published 部分声明的属性，可以在 IDE 的设计时和代码中使用。类中 public 部分声明的任何其他属性在设计时不可用，仅在代码中可用，通常称为仅运行时属性。

换句话说，你可以在设计时使用对象检查器查看并更改 published 属性的值。这是可视化编程环境提供的用于访问属性的工具。在运行时，你可以通过在代码中读取或写入其值，以完全相同的方式访问另一个类的任何 public 或 published 属性。

并非所有类都有属性。属性存在于组件和 TPersistent 类的其他子类中，因为属性通常可以流式处理并保存到文件中。事实上，窗体文件只不过是窗体上组件的 published 属性集合。





更准确地说，你不需要继承自 TPersistent 来支持已发布部分的概念，但需要使用 $M 编译器指令编译类。每个使用该指令编译的类，或从使用该指令编译的类派生的类，都支持已发布部分。由于 TPersistent 已使用此设置编译，任何派生类都具有此支持。

注意 以下关于默认可见性和自动 RTTI 的两个部分，对 $M 指令和 published 关键字的效果提供了进一步信息。

## 已发布部分和窗体

当 IDE 生成窗体时，它会将组件和方法的定义放在窗体定义的初始部分，即 public 和 private 关键字之前。类初始部分的这些字段和方法均为已发布。当组件类的元素前未添加特殊关键字时，默认为已发布。

注意 更准确地说，只有当类使用 $M+ 编译器指令编译，或从使用 $M+ 编译的类派生时，published 才是默认关键字。由于该指令在 TPersistent 类中使用，库中的大多数类和所有组件类均默认为已发布。但是，非组件类（如 TStream 和 TList）使用 $M- 编译，默认为 public 可见性。

示例如下：

```
type
  TForm1 = class(TForm)
    Memo1: TMemo;
    btnTest: TButton;
```

分配给任何事件的方法应为已发布方法，窗体中与组件对应的字段也应为已发布，以便与窗体文件中描述的对象自动连接，并随窗体一起创建。只有窗体声明中初始已发布部分的组件和方法才能出现在对象检查器中（在窗体的组件列表中，或在为事件选择下拉列表时显示的可用方法列表中）。

为什么类中的组件应使用已发布字段声明，而它们可以是 private 并更好地遵循 OOP 封装规则？原因在于，这些组件是通过读取其流式表示来创建的，但创建后需要将其分配给相应的窗体字段。

这是使用为已发布字段生成的 RTTI 完成的（在扩展 RTTI 引入之前，这是 Object Pascal 中可用的唯一 RTTI 类型，扩展 RTTI 将在第 16 章中介绍）。

注意 从技术上讲，组件并非强制使用已发布字段。你可以将它们设为 private，使代码更符合 OOP 规范。不过，这确实需要额外的运行时代码。我将在本章最后一节“RAD 和 OOP”中进一步说明。

### 自动 RTTI

Object Pascal 编译器的另一种特殊行为是，如果你向不继承自 TPersistent 的类添加 published 关键字，编译器会自动启用 RTTI 生成，自动添加 {$M+} 行为。

假设你有以下类：

```
type
  TMYTestClass = class
  private
    FValue: Integer;
    procedure SetValue(const Value: Integer);
  published
    property Value: Integer read FValue write SetValue;
  end;
```

编译器会显示类似下面的警告：

```
[dcc32 Warning] AutorTTIForm.pas(27): W1055 PUBLISHED caused RTTI ($M+)
to be added to type 'TMYTestClass'
```

发生的情况是，编译器会自动在代码中注入 {$M+} 指令，如 AutorTTI 应用程序项目所示，该项目包含上述代码。

在此程序中，你可以编写以下代码，它使用属性的动态访问（使用老式的 System.TypInfo 单元）：

```
uses
  TypInfo;

procedure TFormAutoRtti.btnTestClick(Sender: TObject);
var
  test1: TMyTestClass;
begin
  test1 := TMyTestClass.Create;
  try
    test1.Value := 22;
    Memo1.Lines.Add (GetPropValue (test1, 'Value'));
  finally
    test1.Free;
  end;
```

注意 虽然我偶尔会使用 TypInfo 单元及其中定义的 GetPropValue 等函数，但 RTTI 访问的真正威力来自更现代的 RTTI 单元及其对反射的广泛支持。鉴于这是一个相当复杂的主题，我认为有必要为其专门用一章来介绍，并区分 Object Pascal 支持的两种 RTTI 类型。

### 事件驱动编程

在基于组件的库中（以及许多其他场景中），你编写的代码不仅仅是一系列平铺直叙的操作，而主要是一组反应。也就是说，你定义应用程序在发生某事时应如何“反应”。这种“某事”可能是用户操作（例如单击按钮）、系统操作、传感器状态的变化、远程连接上数据可用，或几乎任何其他事情。

这些动作的外部或内部触发器通常称为事件。事件最初是面向消息的操作系统（如 Windows）的映射，但自那个原始概念以来已经走得很远。事实上，在现代库中，大多数事件是在设置属性、调用方法或与给定组件（或间接与另一个组件）交互时内部触发的。

事件和事件驱动编程与 OOP 有何关系？这两种方法在何时以及如何创建新继承类（与使用更通用的类相比）方面有所不同。

在纯粹的面向对象编程中，每当一个对象的行为（或方法）与另一个对象不同时，它应该属于不同的类。我们在几个演示中见过这一点。

现在让我们考虑这个场景。一个窗体有四个按钮。每个按钮在单击时都需要不同的行为。因此，在纯粹的 OOP 术语中，你应该有四个不同的按钮子类，每个子类都有“单击”方法的不同版本。这种方法在形式上是正确的，但需要编写大量额外代码，且不够灵活。

事件驱动编程考虑类似的场景，并建议开发者向都是同一类的按钮对象添加一些行为。该行为成为对象状态的装饰或扩展，而无需新类。该模型也称为委托，因为对象的行为被委托给对象自身类之外的类的方法。

不同的编程语言以不同方式实现事件，例如：

- 使用方法引用（如 Object Pascal 中的方法指针）或带有内部方法的事件对象引用（如 C# 中的情况）
- 将事件代码委托给实现接口的专用类（如 Java 中通常发生的情况）
- 使用闭包（如 JavaScript 中通常发生的情况；Object Pascal 也通过匿名方法支持这种方法，将在第 15 章介绍），尽管在 JavaScript 中所有方法都是闭包，因此该语言中两种概念之间的差异有些模糊。

如果事件和事件驱动编程的概念在过去十年中相当普遍，并得到许多不同编程语言的支持，那么 Object Pascal 实现事件支持的方式相当独特，以下各部分将详细说明。

### 方法指针

我们在第 4 章最后一部分中看到，该语言具有函数指针的概念。这是一个保存函数内存位置的变量，可用于间接调用函数。函数指针使用特定签名声明（即一组参数类型和返回类型，如果有的话）。

同样，该语言具有方法指针的概念。方法指针是指属于类的方法的内存位置的引用。与函数指针一样，方法指针类型具有特定签名。但是，方法指针还携带一些额外信息，即方法将应用的对象（换句话说，调用方法时将用作 self 参数的对象）。

换句话说，方法指针是指内存中特定对象的方法（在特定内存地址）的引用。当你为方法指针赋值时，必须引用给定对象的方法！

注意 如果你查看底层常用于表示此构造的数据结构定义（称为 TMethod），可以更好地理解方法指针的实现。此记录有两个字段 Code 和 Data，分别表示方法地址和将应用该方法的对象。在其他语言中，代码引用由委托（C#）或接口的方法（Java）捕获。





方法指针类型的声明与过程类型的声明相似，区别在于声明末尾带有 object 关键字：

```
type
  IntProceduralType = procedure (Num: Integer);
  TStringEventType = procedure (const s: string) of object;
```

声明了方法指针（如上所示）后，你可以声明该类型的变量，并将其赋值为任何对象的兼容方法。什么是兼容方法？即具有与方法指针类型所要求的相同参数的方法，例如上例中的单个字符串参数。

> 只要与方法指针类型兼容，任何对象的方法引用都可以赋值给方法指针。

现在你有了方法指针类型，可以声明该类型的变量，并将兼容方法赋值给它：

```
type
  TEEventTest = class
    public
      procedure ShowValue (const s: string);
      procedure UseMethod;
    end;
  procedure TEEventTest.ShowValue (const s: string);
  begin
    Show (s);
  end;
  procedure TEEventTest.UseMethod;
  var
    StringEvent: TStringEventType;
  begin
    StringEvent := ShowValue;
    StringEvent ('Hello');
  end;
```

这段简单的代码并未真正说明事件的用处，因为它侧重于底层方法指针类型概念。事件基于此技术实现，但超越了它：在一个对象（例如按钮）中存储方法指针，以引用另一个对象（例如带有按钮 OnClick 处理程序的窗体）的方法。在大多数情况下，事件也是通过属性实现的。

> note 虽然较少见，但在 Object Pascal 中，你也可以使用匿名方法来定义事件处理程序。之所以较少见，可能是因为该功能是在语言中较晚引入的，而当时许多库已经存在。此外，它还会增加一些额外的复杂性。你可以在第 15 章中找到这种方法的示例。另一种可能的扩展是为单个事件定义多个处理程序（如 C# 所支持），这不是标准功能，但你可以自行实现。

## 委托概念

乍一看，这种技术的目的可能不明显，但它是 Object Pascal 组件技术的基石之一。秘诀就在于“委托”一词。如果有人构建了一个带有某些方法指针的对象，你只需将新方法赋值给这些指针，就可以随意更改对象的行为。这听起来耳熟吗？应该是的。

当你为按钮添加 OnClick 事件处理程序时，开发环境正是如此操作的。按钮有一个名为 OnClick 的方法指针，你可以直接或间接地将窗体的方法赋值给它。当用户单击按钮时，该方法会被执行，即使你在另一个类中定义了它（通常是在窗体中）。

下面是一段代码清单，概述了 Object Pascal 库中实际用于定义按钮组件事件处理程序及窗体相关方法的代码：

```
type
  TNotifyEvent = procedure (Sender: TObject) of object;
  TMyButton = class
    OnClick: TNotifyEvent;
  end;

TForm1 = class (TForm)
  procedure Button1Click (Sender: TObject);
  Button1: TMyButton;
end;

var
  Form1: TForm1;
```

现在，在一个过程内，你可以写：

```
MyButton.OnClick := Form1.Button1Click;
```

这段代码片段与库代码之间唯一的真正区别在于，OnClick 是属性名称，而它实际引用的数据称为 FOnClick。

## 10：属性和事件

实际上，出现在对象检查器“事件”页中的事件，只不过是一个方法指针类型的属性。

这意味着，例如，你可以在设计时动态修改附加到组件上的事件处理程序，甚至在运行时构建新组件并为其分配事件处理程序。

DynamicEvents 应用程序项目展示了这两种场景。窗体上有一个关联了标准 OnClick 事件处理程序的按钮。不过，我向窗体添加了第二个具有相同签名（相同参数）的公共方法：

```
public
  procedure btnTest2Click(Sender: TObject);
```

当按钮被按下时，除了显示消息外，它还会将事件处理程序切换到第二个，从而改变单击操作的未来行为：

```
procedure TForm1.btnTestClick(Sender: TObject);
begin
  ShowMessage ('Test message');
  btnTest.OnClick := btnTest2Click;
end;

procedure TForm1.btnTest2Click(Sender: TObject);
begin
  ShowMessage ('Test message, again');
end;
```

第一次按下按钮时，会执行第一个（默认）事件处理程序，而之后每次都会运行第二个事件处理程序。

> note 在输入为事件分配方法的代码时，代码补全会向你建议可用的事件名称，并将其转换为带有末尾括号的实际函数调用。这是不正确的。你必须将方法本身（而非调用它）赋值给事件。否则，编译器会尝试赋值方法调用的结果（作为过程，该结果不存在），从而导致错误。

项目的第二部分演示了完全动态的事件关联。当你单击窗体表面时，会动态创建一个新按钮，并为其分配一个事件处理程序，用于显示关联按钮（Sender 对象）的标题：

```
procedure TForm1.btnNewClick(Sender: TObject);
begin
  ShowMessage ('you selected ' + (Sender as TButton).Text);
end;
```

```
procedure TForm1.FormMouseDown(Sender: TObject; Button: TMouseButton;
  Shift: TShiftState; X, Y: Single);
var
  AButton: TButton;
begin
  AButton := TButton.Create(Self);
  AButton.Parent := Self;
  AButton.SetBounds(X, Y, 100, 40);
  Inc (FCounter);
  AButton.Text := 'Button' + IntToStr (FCounter);
  AButton.OnClick := btnNewClick;
end;
```

使用这段代码，每个动态创建的按钮都会对鼠标单击做出反应，显示取决于按钮的消息，即使使用单个事件处理程序，也要归功于事件的 sender 参数。输出示例可见于图 10.1。

**图 10.1：**
DynamicEvents 应用程序项目中动态创建的按钮显示的消息

![](img/47bdac4d840fa912ac17517f9e6c54fe_293_0.png)

## 事件即属性

一个非常重要的概念是，Object Pascal 中的事件几乎总是作为方法指针类型的属性实现。这意味着，要处理组件的事件，你需要将方法赋值给相应的事件属性。就代码而言，这意味着你可以将对象的方法赋值给事件处理程序，使用与前一节中已见过的类似代码：

```
Button1.OnClick := ButtonClickHandler;
```

同样，规则是事件的方法指针类型必须与你赋值的方法的签名匹配，否则编译器会报错。系统为事件定义了几种常用的标准方法指针类型，从简单的开始：

```
type TNotifyEvent = procedure (Sender: TObject) of object;
```

这通常是 OnClick 事件处理程序的类型，因此上述方法必须（在类中）声明为：

```
procedure ButtonClickHandler (Sender: TObject);
```

如果这听起来有点令人困惑，请考虑开发环境中发生的情况。你选择一个按钮，假设是 Button1，双击它以及开发环境对象检查器中列出的 OnClick 事件，然后在容器模块（可能是窗体）中添加一个新的空方法：

```
procedure TForm1.Button1Click (Sender: TObject) begin end;
```

填写方法代码，大功告成，一切正常。这是因为将事件处理程序方法赋值给事件的操作在幕后进行，方式与你在设计时设置的所有其他属性应用到组件上的方式完全相同。

从上面的描述可以理解，事件与分配给它的方法之间不存在一对一的对应关系。恰恰相反。你可以有多个事件共享同一个事件处理程序，这解释了经常使用的 Sender 参数的原因，该参数指示是哪个对象触发了事件。例如，如果两个按钮使用相同的 OnClick 事件处理程序，Sender 值将包含对被单击按钮对象的引用。





你可以在代码中（如上所示）以及在设计时，将同一方法分配给不同的事件。当你在对象检查器中选择一个事件时，可以按下事件名称右侧的箭头按钮，查看“兼容”方法的下拉列表——即具有相同方法指针类型的方法列表。这样可以轻松地为不同组件的同一事件选择相同的方法。在某些情况下，你还可以将同一处理程序分配给同一组件的不同兼容事件。

## 为 TDate 类添加事件

既然我们已向 TDate 类添加了一些属性，现在可以添加一个事件了。这个事件将非常简单。它将命名为 OnChange，可用于警告组件的用户日期值已更改。要定义事件，我们只需定义与其对应的属性，并添加一些数据来存储事件所引用的实际方法指针。以下是添加到 dateEvent 应用程序项目中该类的新定义：

```
type
  TDate = class
  private
    FOnChange: TNotifyEvent;
    ...
  protected
    procedure DoChange; dynamic;
  public
    property OnChange: TNotifyEvent
      read FOnChange write FOnChange;
    ...
  end;
```

属性定义实际上非常简单。使用此类的开发者可以为该属性（进而为 FOnChange 私有字段）赋予新值。程序启动时，该字段通常未赋值：事件处理程序是供组件用户使用，而非组件编写者。需要某种行为的组件编写者会将其添加到组件方法中。

换句话说，TDate 类只需接受一个事件处理程序，并在日期值更改时调用存储在 FOnChange 字段中的方法。当然，只有在事件属性已赋值时才会进行调用。

DoChange 方法（作为事件触发方法的传统做法，声明为动态方法）执行测试和方法调用：

```
procedure TDate.DoChange;
begin
  if Assigned(FOnChange) then
    FOnChange(Self);
end;
```

> **注意** 如你可能还记得第 8 章所述，动态方法类似于虚方法，但采用不同的实现方式，以略慢的调用速度为代价降低了内存占用。

DoChange 方法反过来在每次值更改时都会被调用，如下面的代码所示：

```
procedure TDate.SetValue(y, m, d: Integer);
begin
  fDate := EncodeDate(y, m, d);
  // fire the event
  DoChange;
end;
```

现在，如果我们查看使用此类的程序，可以大大简化其代码。首先，我们向窗体类添加一个新的自定义方法：

```
type
  TDateForm = class(TForm)
  ...
  procedure DateChange(Sender: TObject);
  ...
```

此方法的代码只是使用 TDate 对象的 Text 属性的当前值更新标签：

```
procedure TDateForm.DateChange;
begin
  LabelDate.Text := TheDay.Text;
end;
```

然后，此事件处理程序在 FormCreate 方法中安装：

```
procedure TDateForm.FormCreate(Sender: TObject);
begin
  TheDay := TDate.Init(7, 4, 1995);
  LabelDate.Text := TheDay.Text;
  // assign the event handler for future changes
  TheDay.OnChange := DateChange;
end;
```

嗯，这似乎是一大堆工作。当我告诉你事件处理程序能为我们节省一些编码时，我在撒谎吗？不是。现在，在添加了一些代码后，当我们更改对象的某些数据时，可以完全忘记更新标签。以下是其中一个按钮的 OnClick 事件处理程序示例：

```
procedure TDateForm.BtnIncreaseClick(Sender: TObject);
begin
  TheDay.Increase;
end;
```

同样的简化代码出现在许多其他事件处理程序中。一旦安装了事件处理程序，我们就不必不断记住更新标签。这消除了程序中一个重要的潜在错误来源。还要注意，我们最初不得不编写一些代码，因为这并不是安装在开发环境中的组件，而只是一个类。对于组件，你只需在对象检查器中选择事件处理程序，并编写一行代码来更新标签。仅此而已。

这就引出了一个问题：在 Object Pascal 中编写新组件有多难？实际上非常简单，我将在下一节向你展示如何操作。

这只是对属性和事件的作用以及编写组件的简要介绍。对这些功能的基本了解对每个 Object Pascal 程序员都很重要。本书不深入探讨编写自定义组件的细节。

## 创建 TDate 组件

既然我们了解了属性和事件，下一步就是了解什么是组件。我们将通过将 TDate 类转换为组件来简要探讨这个主题。首先，我们必须让类继承自 TComponent 类，而不是默认的 TObject 类。代码如下：

```
type
  TDate = class (TComponent)
  public
    constructor Create(AOwner: TComponent); overload; override;
    constructor Create(y, m, d: Integer); reintroduce; overload;
```

如你所见，第二步是向类添加一个新构造函数，重写组件的默认构造函数以提供合适的初始值。由于存在重载版本，我们还需要为其使用 reintroduce 指令，以避免编译器发出警告消息。新构造函数的代码在调用基类构造函数后，仅将日期设置为当天日期：

```
constructor TDate.Create(AOwner: TComponent);
var
  Y, D, M: Word;
begin
  inherited Create(AOwner);
  // today...
  fDate := Date;
```

完成此操作后，我们需要在定义我们类的单元（DateComp 应用程序项目的 Dates 单元）中添加一个 Register 过程。（确保该标识符以大写 R 开头，否则将不被识别。）这是将组件添加到 IDE 所必需的。只需在单元的 interface 部分声明该过程（不需要参数），然后在 implementation 部分编写以下代码：

```
procedure Register;
begin
  RegisterComponents('sample', [TDate]);
end;
```

此代码将新组件添加到工具调色板的 Sample 页面，如有必要会创建该页面。

最后一步是安装组件。为此，我们需要创建一个包，这是一种托管组件的特殊应用程序项目类型。你只需执行以下操作：

- 选择 IDE 的 File | New | Other 菜单，打开“新建项目”对话框
- 选择“Package”
- 为包指定一个名称保存（最好与包含实际包代码的单元位于同一文件夹中）
- 在新创建的包项目中，在“项目管理器”窗格中，右键单击 Contains 节点以向项目添加新单元，并选择包含 TDate 组件类的单元。
- 现在，在“项目管理器”中，你可以右键单击包节点，不仅可以发出 Build 命令，还可以选择 Install 菜单项，以在开发环境中安装组件
- 如果你使用的是随书附带的上述代码，那么你只需执行上述序列的最后一步：从 DateComp 文件夹打开 datePackage 项目并对其进行编译和安装。

如果你现在创建一个新项目并切换到工具调色板，应该能在 Sample 下看到新组件。只需开始输入其名称即可搜索它。它将使用组件的默认图标显示。此时，你可以将组件放置在窗体上，并在对象检查器中开始操作其属性，如图 10.2 所示。你还可以以比上一个示例更简单的方式处理 OnChange 事件。

**图 10.2：**
对象检查器中我们新 TDate 组件的属性

![](img/47bdac4d840fa912ac17517f9e6c54fe_299_0.png)

除了尝试使用此组件构建自己的示例应用程序（我强烈建议你这样做）之外，你现在还可以打开 DateComponent 应用程序项目，这是本章前几个部分中我们逐步构建的组件的更新版本。这基本上是 DateEvent 应用程序项目的简化版本，因为现在事件处理程序可以直接在对象检查器中使用。

**注意** 如果在编译和安装特定组件包（DatePackage 应用程序项目）之前打开 DateCompTest 应用程序项目，IDE 在打开窗体时将无法识别该组件，并会显示错误消息。在安装新组件之前，你将无法编译程序或使其正常工作。

## 在类中实现枚举支持

在第 3 章中，我们已经了解了如何使用 for-in 循环作为经典 for 循环的替代方案。在该部分中，我描述了如何对数组、字符串、集合以及一些其他系统数据类型使用 for-in 循环。可以将此类循环应用于任何类，只要它定义了枚举支持。虽然最明显的示例将是包含元素列表的类，但从技术角度来看，此功能非常开放。

要在 Object Pascal 中支持枚举类的元素，必须遵循两条规则：添加一个名为 GetEnumerator 的方法，该方法返回一个类（实际的枚举类）；定义此枚举类，包含一个 next 方法和一个 Current 属性，前者用于在元素之间导航，后者用于



返回一个实际元素。完成此操作后（我将在稍后的实际示例中向您展示如何操作），编译器可以解析 for-in 循环，其中目标是我们的类，单个元素必须与枚举器的当前属性类型相同。

虽然这并非严格必要，但将枚举器支持类实现为嵌套类型（第 7 章中介绍的语言特性）似乎是个好主意，因为单独使用用于枚举的特定类型确实没有意义。

以下类是 TNumbersEnumerator 应用程序项目的一部分，它存储一组数字（一种抽象集合）并允许对其进行迭代。这是通过定义一个枚举器来实现的，该枚举器声明为嵌套类型，并由 GetEnumerator 函数返回：

```
type
  TNumbersRange = class
  public
    type
      TNumbersRangeEnum = class
      private
        nPos: Integer;
        frange: TNumbersRange;
      public
        constructor Create (aRange: TNumbersRange);
        function MoveNext: Boolean;
        function GetCurrent: Integer;
        property Current: Integer read GetCurrent;
      end;

    private
      FnStart: Integer;
      FnEnd: Integer;

    public
      function GetEnumerator: TNumbersRangeEnum;
      procedure set_nEnd(const Value: Integer);
      procedure set_nStart(const Value: Integer);

      property nStart: Integer
        read FnStart write set_nStart;
      property nEnd: Integer
        read FnEnd write set_nEnd;
    end;
```

GetEnumerator 方法创建嵌套类型的一个对象，该对象存储用于迭代数据的状态信息。

请注意，枚举器构造函数保留对其正在枚举的实际对象的引用（作为参数传递的对象使用 self），并将初始位置设置为开头：

```
function TNumbersRange.GetEnumerator: TNumbersRangeEnum;
begin
  Result := TNumbersRangeEnum.Create (self);
end;
```

```
constructor TNumbersRange.TNumbersRangeEnum.Create(ARange: TNumbersRange);
begin
  Inherited Create;
  fRange := ARange;
  nPos := fRange.nStart - 1;
end;
```

> **注意** 构造函数为什么将初始值设置为第一个值减 1，而不是按预期的第一个值？事实证明，编译器为 for-in 循环生成的代码对应于创建枚举器并执行 while Next do use Current 代码。在获取第一个值之前执行测试，因为列表可能没有值。这意味着在使用第一个元素之前会调用 Next。与其实现更复杂的逻辑，我只是简单地将初始值设置为第一个值之前的一个值，这样第一次调用 Next 时，枚举器就定位在第一个值上。

最后，枚举器方法提供对数据的访问以及移动到列表中下一个值（或范围内下一个元素）的方式：

```
function TNumbersRange.TNumbersRangeEnum.GetCurrent: Integer;
begin
  Result := nPos;
end;
```

```
function TNumbersRange.TNumbersRangeEnum.MoveNext: Boolean;
begin
  Inc (nPos);
  Result := nPos <= fRange.nEnd;
end;
```

如上面的代码所示，Next 方法有两种不同的用途：移动到列表中的下一个元素，以及检查枚举器是否已到达末尾，如果是，则该方法返回 false。

经过所有这些工作后，您现在可以使用 for .. in 循环遍历范围对象的值：

```
var
  ARange: TNumbersRange;
  I: Integer;
begin
  aRange := TNumbersRange.Create;
  aRange.nStart := 10;
  aRange.nEnd := 23;
  for I in aRange do
    Show (IntToStr (I));
```

输出只是 10 到 23（包含）之间枚举的值列表：

- 10
- 11
- 12
- 13
- 14
- 15
- 16
- 17
- 18
- 19
- 20
- 21
- 22
- 23

## 关于混合 RAD 和 OOP 的 15 条技巧

本章介绍了属性、事件和 published 关键字，这些构成了与快速应用程序开发（RAD）或可视化开发或事件驱动编程（三个术语指代同一概念模型）相关的核心语言特性。虽然这是一个非常强大的模型，但它有坚实的 OOP 架构作为支撑。有时，RAD 方法可能会导致开发人员忘记良好的 OOP 实践。同时，回到编写纯代码、忽略 RAD 方法往往会适得其反。在本章的最后一部分，我列出了一些关于连接这两种方法的技巧和建议。另一种描述方式是将其视为关于“RAD 之外的 OOP”的一节。

> **注意** 本章最后一部分的材料最初发表于 1999 年 7 月《The Delphi Magazine》第 17 期，标题为 "20 Rules for OOP in Delphi"。现在我删减了一些规则并重新表述了其他规则，但精髓依然保留。

### 技巧 1：窗体是一个类

程序员通常将窗体视为对象，而实际上它们是类。区别在于，您可以基于同一个窗体类拥有多个窗体对象。

令人困惑的是，IDE 会创建一个默认的全局变量，并且（取决于您的设置）还可以在启动时为您在项目中定义的每个窗体类创建一个窗体对象。这对新手来说当然很方便，但对于任何非平凡的应用程序来说，这通常是一个不良习惯。

当然，为每个窗体（及其类）和每个单元命名具有意义非常重要。不幸的是，这两个名称必须不同，但您可以使用约定以一致的方式将两者映射起来（例如 AboutForm 和 About.pas）。

随着您逐步学习以下步骤，您将看到“窗体是一个类”这一概念的实际效果。

### 技巧 2：为组件命名

为组件使用描述性名称也很重要。最常见的表示法是使用几个小写首字母表示类类型，后跟组件的角色，例如 btnAdd 或 editName。实际上，有许多遵循此风格的类似表示法，并没有理由说其中任何一种是最好的，这取决于您的个人喜好。

### 技巧 3：为事件命名

为事件处理方法命名同样重要。如果您正确命名组件，例如 ButtonClick 的默认名称将变为 btnAddClick。虽然我们可以从按钮名称猜测方法的作用，但我认为使用描述方法效果的名称，而不是方法触发时机的名称，要好得多。例如，btnAdd 按钮的 onClick 事件可以命名为 AddToList，如果这是该方法所做的操作。

这使代码更易读，尤其是在从类的另一个方法调用事件处理程序时，并有助于开发人员将同一方法附加到多个事件或不同的组件，尽管我必须说，在任何非平凡的程序中，使用 Actions 是将单个事件附加到多个用户界面元素的首选方法。

> **注意** Actions 和 ActionList 组件是 VCL 和 FireMonkey UI 库中非常出色的架构特性，它们在概念上将用户操作（及其状态）与关联的用户界面控件分离开来。激活控件会执行该操作。但是，如果从逻辑上禁用该操作，UI 元素也会被禁用。此主题超出了本书的范围，但如果您使用这些框架之一，值得深入研究。一个很好的起点是 Ray Konopka 的这篇（相当旧的）文章 http://edn.embarcadero.com/article/27058。

### 技巧 4：使用窗体方法

如果窗体是类，则其代码收集在方法中。除了事件处理程序（它们扮演特殊角色，但仍可作为其他方法调用）之外，向窗体类添加自定义方法通常很有用。您可以添加执行操作和访问窗体状态的方法。向窗体添加公共方法，比让其他窗体直接操作其组件要好得多。

### 技巧 5：添加窗体构造函数

在运行时创建的次要窗体可以在默认构造函数（从 TComponent 类继承）之外提供其他特定构造函数。我的建议是重载 Create 方法，添加所需的初始化参数，如以下代码片段所示：

```
public
  constructor Create (Text: string); reintroduce; overload;
constructor TFormDialog.Create(Text: string);
begin
  inherited Create (Application);
  Edit1.Text := Text;
end;
```

### 技巧 6：避免使用全局变量

应避免使用全局变量（即在单元的 interface 部分声明的变量）。以下是一些帮助您做到这一点的建议。如果您需要为窗体添加额外的数据存储，请向其添加一些私有字段。在这种情况下，每个窗体实例都将拥有数据的副本。





你可能会使用单元变量（在单元的实现部分声明）来共享多个窗体类实例之间的数据，但使用类数据（在第12章中解释）要好得多。

## 技巧 7：永远不要在 TForm1 方法中使用 Form1

你永远不应该在对象所属类的方法中引用特定对象。换句话说，永远不要在 TForm1 类的方法中引用 Form1。如果需要引用当前对象，请使用 Self 关键字。请记住，大多数情况下这并不需要，因为你可以直接引用当前对象的方法和数据。如果不遵循这条规则，当你创建窗体的多个实例时，就会遇到真正的麻烦。

## 技巧 8：在其他窗体中尽量少使用 Form1

即使在其他窗体的代码中，也要尽量避免直接引用全局对象，例如 Form1。声明局部变量或私有字段来引用其他窗体要好得多。例如，程序的主窗体可以有一个指向对话框的私有字段。显然，如果你计划创建次要窗体的多个实例，这条规则就变得至关重要。你可以在主窗体的动态数组中保存一个列表，或者直接使用全局 Screen 对象的 Forms 数组来引用应用程序中当前存在的任何窗体。

## 技巧 9：删除全局 Form1 变量

实际上，我的建议是删除 IDE 在你向项目添加新窗体时自动添加的全局窗体对象，例如 Form1。只有在禁用该窗体的自动创建后才能实现这一点，我建议你无论如何都应该摆脱它。或者，你可以从项目源代码中删除用于创建窗体的相应行。

我认为删除全局窗体对象对 Object Pascal 新手非常有用，这样他们就不会再在类和全局对象之间混淆了。事实上，删除全局对象后，对它的任何引用都会导致错误。

## 技巧 10：添加窗体属性

正如我已在本章“向窗体添加属性”一节中讨论过的，当你需要窗体数据时，添加一个私有字段。如果需要从其他类访问这些数据，则向窗体添加属性。采用这种方法，你可以更改窗体及其数据（包括其用户界面）的代码，而无需更改其他窗体或类的代码。你还应该使用属性或方法来初始化次要窗体或对话框，并读取其最终状态。初始化也可以使用构造函数来执行，正如我已经描述过的那样。

## 技巧 11：公开组件属性

当你需要访问另一个窗体的状态时，不应该直接引用其组件。这会将其他窗体或类的代码绑定到用户界面，而用户界面是应用程序中变化最频繁的部分之一。相反，应声明一个映射到组件属性的窗体属性：这通过读取组件状态的 get 方法和写入组件状态的 set 方法来实现。假设你现在更改了用户界面，用另一个组件替换了该组件。你所要做的就是修复与该属性相关的 get 和 set 方法，而不必检查和修改所有可能引用该组件的窗体和类的源代码。

## 技巧 12：需要时使用数组属性

如果你需要在窗体中处理一系列值，可以声明一个数组属性。如果这是窗体的重要信息，你还可以将其设为窗体的默认数组属性，这样你就可以通过编写 SpecialForm[3] 直接访问其值。这在“使用索引属性”一节中已经针对比窗体更通用的情况进行了介绍。

## 技巧 13：在属性中使用副作用

请记住，使用属性而不是访问全局数据的一个优势是，你可以在写入（或读取）属性值时引起副作用。例如，你可以直接在窗体表面上绘图，设置多个属性的值，调用特殊方法，一次更改多个组件的状态，或者（如果可用）触发一个事件。

另一个相关示例是使用属性 getter 来实现延迟创建。与其在类构造函数中创建子对象，不如在第一次需要时创建它，编写如下代码：

```
private
  FBitmap: TBitmap;
public
  property Bitmap: TBitmap read GetBitmap;

function TBitmap.GetBitmap: TBitmap;
begin
  if not Assigned (FBitmap) then
    FBitmap := ... // create it and initialize it
  Result := FBitmap;
end;
```

## 技巧 14：隐藏组件

我经常听到 OOP 纯粹主义者抱怨，因为窗体在 published 部分包含组件列表，这种方法不符合封装原则。他们实际上指出了一个重要问题，但大多数人似乎没有意识到，无需重写库或更改语言，解决方案就在眼前。添加到窗体的组件引用可以移动到 private 部分，这样其他窗体就无法访问它们了。这样，你可以强制使用映射到组件的属性（见上一节）来访问它们的状态。

如果 IDE 将所有组件都放在 published 部分，这是因为这些字段与从流文件（DFM 或 FMX）中创建的组件绑定的方式。当你设置组件名称时，VCL 会自动将组件对象附加到窗体中的其引用上。只有当引用是 published 时才有可能，因为流系统使用传统的 RTTI 和一些 TObject 方法来执行该操作。

因此，将组件引用从 published 部分移动到 private 部分会丢失这种自动行为。要解决这个问题，只需在窗体的 OnCreate 事件处理程序中为每个组件添加以下代码，使其手动化即可：

```
Edit1 := FindComponent('Edit1') as TEdit;
```

你必须执行的第二个操作是在系统中注册组件类，以便它们的 RTTI 信息被包含在编译后的程序中并可供系统使用。这对于每个组件类只需要一次，并且仅当你将该类型的所有组件引用都移动到 private 部分时才需要。即使不需要，你也可以添加此调用，因为多次调用 RegisterClasses 方法是无害的。RegisterClasses 调用通常添加到承载窗体的单元的 initialization 部分：

```
RegisterClasses([TEdit]);
```

## 技巧 15：使用 OOP 窗体向导

为每个窗体的每个组件重复上述两个操作无疑既枯燥又耗时。为了避免这种过重的负担，我编写了一个简单的向导，它会在一个小窗口中生成要添加到程序中的代码行。你需要为每个窗体执行简单的复制和粘贴操作，因为向导不会自动将源代码放置在单元的 initialization 部分。

如何获取向导？你可以在以下网址找到它，作为“Cantools Wizards”的一部分：

http://www.marcocantu.com/cantools

## 技巧总结（及进一步阅读）

这只是为更平衡的 RAD 和 OOP 开发模式提供的一小部分技巧和建议。当然，这个话题还有更多内容，远远超出了本书的关注范围，本书主要关注语言本身，而不是应用程序架构的最佳实践。

如需更多信息，你可以查看我的博客和其他几个 Delphi 资源，但特别要提及 Nick Hodges 的近期著作，包括《Delphi 编程》，你可以在以下网址找到：

http://www.codingindelphi.com/

## 11：接口

与 C++ 和其他一些语言的情况不同，Object Pascal 的继承模型不支持多重继承。这意味着每个类只能有一个基类。多重继承的有用性是一个争论激烈的话题。Object Pascal 中缺少这种结构既可以被视为一种劣势（因为你失去了 C++ 的一些功能），也可以被视为一种优势（因为你得到了更简单的语言和更少的问题）。

注意：当今大多数面向对象编程语言都不支持多重继承，而是使用接口，包括 Java 和 C#。多重继承支持主要局限于 C++ 语言。一些动态面向对象语言支持 mixins，这是一种不同的、相对简单的方式，可以实现类似多重继承的效果。

接口提供了声明类支持多个接口的灵活性和能力，同时避免了继承多个实现的问题。与其陷入这场争论，不如我简单假设从多个“视角”对待单个对象是有用的，即将其视为不同基类的对象。但在按照这一原则构建示例之前，我们必须介绍接口在 Object Pascal 中的角色，并弄清楚它们的工作原理。

从更一般的角度来看，接口支持与类略有不同的面向对象编程模型。实现接口的对象对其支持的每个接口都受多态性约束。确实，inter-



基于接口的模型很强大。话虽如此，我并不想尝试评估在每种情况下哪种方法更好。当然，接口有利于封装，并提供比继承更松散的类之间的连接。

> 注意 本章涵盖的技术以及对接口的整体支持最初被添加到 Object Pascal 中，作为支持和实现 Windows COM 架构的一种方式。后来该功能被扩展为可在该场景之外完全使用，但一些 COM 元素（例如通过 ID 进行接口标识和引用计数支持）仍然保留在当前 Object Pascal 对接口的实现中，使其与其他语言略有不同。

## 使用接口

除了声明抽象类（带有抽象方法的类）之外，在 Object Pascal 中你还可以编写纯抽象类；也就是说，一种仅包含虚拟抽象方法的类。这是通过使用特定关键字 interface 实现的。因此，我们将这些数据类型称为 *接口*。从技术上讲，接口实际上不是一个类，尽管它可能看起来像一个类。虽然类可以有实例，但接口不能。一个接口可以由一个或多个类实现，因此这些类的实例最终会 *支持* 或 *实现* 该接口。

接口具有几个独特的特性：

- 接口类型变量是引用计数的，而类类型变量不是
- 一个类可以继承自单个祖先类，但可以实现多个接口
- 正如所有类都继承自 TObject，所有接口都派生自 IInterface，形成一个独立的、正交的层次结构
- 按照惯例，接口名称以字母 I 开头，而不是大多数其他数据类型使用的字母 T。

> 注意 最初，Object Pascal 中的基础接口类型称为 IUnknown，因为这是 COM 所要求的。最近，IUnknown 接口已重命名为 IInterface，以强调你可以在 Object Pascal 中使用接口，即使在 COM 领域之外以及在 COM 不存在的操作系统上也是如此。无论如何，IInterface 的实际行为仍与之前的 IUnknown 相同。你可以使用接口在应用程序中实现抽象层，而无需构建 COM 服务器对象。

## 声明接口

这些是核心概念，让我们来看一些实际演示，这应该能帮助你理解接口在 Object Pascal 中的工作方式。从实际角度来看，接口有一个类似于类定义的定义。这个定义有一个方法列表，但这些方法没有以任何方式实现，这与常规类中的抽象方法的情况完全一样。

以下是接口的定义：

```
type
ICanFly = interface
function Fly: string;
end;
```

由于每个接口直接或间接继承自基础接口类型，这相当于编写：

```
type
ICanFly = interface (IInterface)
function Fly: string;
end;
```

稍后我会向你展示继承自 IInterface 的含义以及它带来的好处。目前，只需知道 IInterface 有几个基础方法（同样，这与 TObject 不无相似之处）。

与接口声明相关的最后一个小知识是。对于接口，部分类型检查是动态完成的，系统要求每个接口都有一个唯一标识符，即 GUID，你可以在编辑器中通过按 Ctrl+Shift+G 获取它。以下是接口的完整代码：

```
type
ICanFly = interface
['{D723EF2-820A-444A-9849-09657417AD87}']
function Fly: string;
end;
```

此接口及其即将实现的代码可在 Intf101 应用程序项目中找到。

> 注意 虽然你可以在不指定 GUID 的情况下编译和使用接口，但通常你会希望生成 GUID，因为使用该接口类型进行接口查询或动态 as 类型转换需要它。接口的整个要点在于利用运行时大大扩展的类型灵活性，这取决于接口拥有 GUID。编译器会代表你合成接口 ID 的唯一场景是针对它从泛型接口构建的接口，这是一个我们要直到第 14 章才会涉及的话题。

## 实现接口

任何类都可以实现一个接口（或多个），在它继承的基类之后列出它（或它们全部），并为每个方法提供可运行的代码：

```
type
TAirplane = class (..., ICanFly)
function Fly: string;
end;
function TAirplane.Fly: string;
begin
// actual code
end;
```

当一个类实现一个接口时，它必须提供所有接口方法的实现（并且签名相同），因此在这种情况下，TAirplane 类必须实现 Fly 方法，作为一个返回字符串的函数。由于接口也继承自基础接口，实现接口的类必须始终提供接口及其基础接口的所有方法。

这就是为什么在继承自已经实现 IInterface 基础接口方法的基类的类中实现接口非常常见的原因。Object Pascal 运行时库已经提供了一些基类来实现基本行为。最简单的是 TInterfacedObject 类，因此上面的代码可以变成：

```
type
TAirplane = class (TInterfacedObject, ICanFly)
function Fly: string;
end;
```

> 注意 实现接口时，你可以使用静态方法或虚拟方法。如果你计划在继承的类中重写方法，使用虚拟方法是有意义的。不过，还有一种替代方法，即指定基类也继承自同一个接口，并重写该方法。当需要时，我倾向于将实现接口方法的方法声明为虚拟方法。

现在我们已经定义了一个接口和一个实现它的类，可以创建该类的一个对象。我们可以将其视为常规类，通过编写：

```
var
Airplane1: TAirplane;
begin
Airplane1 := TAirplane.Create;
try
Airplane1.Fly;
finally
Airplane1.Free;
end;
end;
```

不过，我们也可以声明一个接口类型的变量，它会 _自动_ 启用引用内存模型：

```
var
  Flyer1: ICanFly;
begin
  Flyer1 := TAirplane.Create;
  Flyer1.Fly;
end;
```

关于这个看似简单的代码片段的第一行，还有几个相关的注意事项，它也是 Intf101 应用程序项目的一部分。

首先，一旦你将对象赋值给接口变量，运行时就会自动检查该对象是否实现了该接口，使用 as 运算符的一个特殊版本。你可以显式地表达此操作，如下所示：

```
// Flyer1 := TAirplane.Create as ICanFly;
```

其次，每当我们使用直接赋值或 as 语句时，运行时会多做一件事：它会调用对象的 _AddRef 方法，增加其引用计数。这是通过调用我们的对象从 IInterface 实现的方法来完成的。

同时，一旦 Flyer1 变量超出作用域（即执行 end 语句时），运行时会调用 _Release 方法，该方法减少引用计数，检查引用计数是否为零，并在必要时销毁对象。因此，在上面的清单中，无需释放我们在代码中创建的对象。

> 注意 作为缺少 Free 调用的副作用，代码也不再需要 try-finally 块。但是，由于编译器会添加对 _Release（以及可能的 Free）的隐式调用，它还会自动用隐式 try-finally 块装饰该方法。在 Object Pascal 中，这种情况经常发生：基本上每当方法具有一个或多个托管类型（如字符串、接口或动态数组）时，编译器都会自动添加一个隐式 try-finally 块。

## 接口与引用计数

如上面的代码所示，由接口变量引用的 Object Pascal 对象是引用计数的。我们还看到，当不再有接口变量引用它们时，它们可以自动释放。现在重要的是要认识到，虽然涉及一些编译器魔法（the



hidden _AddRef 和 _Release 调用) 实际的引用计数机制取决于特定的实现。在上一个示例中，引用计数确实在起作用，因为 TInterfacedObject 类方法中的代码（此处列出的略微简化版本）：

```pascal
function TInterfacedObject._AddRef: Integer;
begin
  Result := AtomicIncrement(FRefCount);
end;
function TInterfacedObject._Release: Integer;
begin
  Result := AtomicDecrement(FRefCount);
  if Result = 0 then
    begin
      Destroy;
    end;
end;
end;
```

注意 在基于自动引用计数（ARC）的移动平台上，场景截然不同，因为在这种情况下，引用计数机制既适用于常规对象引用，也适用于基于接口的变量。在这种情况下，该机制非常平滑且覆盖整个系统，无法禁用。有关 ARC 的更多内容，包括 ARC 和接口，请参见第 13 章。另外，从 Delphi 10.1 Berlin 开始，桌面平台上的接口引用行为也可以修改，如“弱引用和不安全接口引用”节中所述。

现在考虑另一个实现 IInterface 且也位于 RTL（在 Generics.Defaults 单元）中的基类 TSingletonImplementation。这个命名古怪的类基本上禁用了实际的引用计数机制：

```pascal
function TSingletonImplementation._AddRef: Integer;
begin
  Result := -1;
end;
function TSingletonImplementation._Release: Integer;
begin
  Result := -1;
end;
```

注意 这个类名实在是个误称，因为它与单例模式毫无关系。我们将在下一章中看到这种模式的示例。

虽然 TSingletonImplementation 不常用，但还有另一个类实现了接口并禁用了引用计数机制，仅仅是因为它有自己的内存管理模型，那就是常用的 TComponent 类。如果你想要一个实现接口的自定义组件，你不必担心引用计数和内存管理。我们将在本章末尾的“使用接口实现模式”节中看到一个实现接口的自定义组件示例。

## 混合引用中的错误

使用对象时，通常应该只使用对象变量或只使用接口变量来访问它们。混合这两种方法会破坏 Object Pascal 提供的引用计数方案，并可能导致极难追踪的内存错误。在实践中，如果你决定使用接口，那么可能应该专门使用基于接口的变量。

以下是许多可能的类似情况中的一个示例。假设你有一个接口、一个实现该接口的类，以及一个将接口作为参数的全局过程：

```pascal
type
  IMyInterface = interface
    ['{F7BEADFD-ED10-404B-B80C-5B232CF3F272}']
  procedure Show;
end;

TMyInfobject = class (TInterfacedObject, IMyInterface)
  public
  procedure Show;
end;

procedure ShowThat (anIntf: IMyInterface);
begin
  anIntf.Show;
end;
```

代码看起来非常简单且 100% 正确。可能出问题的是调用过程的方式（此代码属于 IntfError 应用程序项目的一部分）：

```pascal
procedure TForm1.btnMixClick(Sender: TObject);
var
  anobj: TMyInfobject;
begin
  anobj := TMyInfobject.Create;
  try
    ShowThat (anobj);
  finally
    anobj.Free;
  end;
end;
```

调用时。问题在于内存管理的方式。最初，对象的引用计数为零，因为没有接口引用它。进入 ShowThat 过程时，引用计数增加到 1。这没问题，调用会进行。现在，退出过程时引用计数减少并变为零，因此对象被销毁。换句话说，当你将 anObj 传递给过程时，它就会被销毁，这确实很尴尬。如果你运行此代码，它会因内存错误而失败（除非你在移动设备上运行并因此使用 ARC，在这种情况下它会运行顺畅）。

可能有多种解决方案。你可以人为增加引用计数并使用其他低级技巧。但真正的解决方案是不要混合接口和对象引用，而应仅使用接口来引用对象（此代码再次取自 IntfError 应用程序项目）：

```pascal
procedure TForm1.btnInfOnlyClick(Sender: TObject);
var
  anObj: IMyInterface;
begin
  anObj := TMyInfObject.Create;
  ShowThat (anObj);
end;
```

在这种情况下，解决方案唾手可得，但在许多其他情况下，很难写出正确的代码。再次强调，经验法则是避免混合不同类型的引用……但请继续阅读下一节，了解一些最近的替代方法。

## 弱引用和不安全接口引用

从 Delphi 10.1 Berlin 开始，Object Pascal 语言在所有平台上（包括 Win32 和 Win64）提供了一种新的接口引用管理模型。正如我们将在第 13 章中详细看到的那样，移动编译器实现了 ARC 内存管理。

ARC 的一个附加功能是能够定义接口的弱引用，即不增加或减少引用计数的引用。弱引用是受管理的，因此虽然引用计数不会增加，但当实际对象超出作用域时，弱引用会重新设置为 nil。另一个相关功能是使用不安全引用完全禁用引用机制——这与基本指针并无太大区别。

在引用计数处于活动状态的常见场景中，你可以有如下代码，它依赖引用计数来释放临时对象：

```pascal
procedure TForm3.Button2Click(Sender: TObject);
var
  one: ISimpleInterface;
begin
  one := TObjectOne.Create;
  one.DoSomething;
end;
```

如果对象具有标准引用计数实现，而你想要创建一个不计入引用总数的接口引用，该怎么办？你现在可以通过在接口变量声明中添加 [unsafe] 属性来实现这一点，将上述代码更改为：

```pascal
procedure TForm3.Button2Click(Sender: TObject);
var
  [unsafe] one: ISimpleInterface;
begin
  one := TObjectOne.Create;
  one.DoSomething;
end;
```

但这并非好主意，因为上述代码会导致内存泄漏。通过禁用引用计数，当变量超出作用域时，什么都不会发生。有些场景下这很有好处，因为你仍然可以使用接口而不触发额外的引用。换句话说，不安全引用被视为……指针，没有额外的编译器支持。

在考虑使用 unsafe 属性来拥有不增加计数的引用之前，请考虑在大多数情况下还有另一个更好的选择，即使用弱引用。弱引用也避免增加引用计数，但它们是受管理的。这意味着系统会跟踪弱引用，如果实际对象被删除，它会将弱引用设置为 nil。而使用不安全引用时，你无法知道目标对象的状态（这种情况称为悬空引用）。

弱引用在哪些场景下有用？一个经典案例是两个对象互相引用。在这种情况下，对象会人为地膨胀其他对象的引用计数，因此它们基本上会永远留在内存中（引用计数设置为 1），即使它们变得不可达。

作为示例，请考虑以下接口，它接受对同一类型另一个接口的引用，以及一个带有内部引用的实现类：

```pascal
type
  ISimpleInterface = interface
    procedure DoSomething;
    procedure AddObjectRef (simple: ISimpleInterface);
  end;
TObjectOne = class (TInterfacedObject, ISimpleInterface)
private
```






anotherObj: ISimpleInterface;
public
procedure DoSomething;
procedure AddObjectRef (simple: ISimpleInterface);
end;
```

如果你创建两个对象并让它们互相引用，最终会导致内存泄漏：

```
var
one, two: ISimpleInterface;
begin
one := TObjectOne.Create;
two := TObjectOne.Create;
one.AddObjectRef (two);
two.AddObjectRef (one);
```

Delphi 10.1 Berlin 中可用的解决方案是将私有字段 anotherObj 标记为 weak：

```
private
[weak] anotherObj: ISimpleInterface;
```

现在，当你将对象作为参数传递给 AddObjectRef 调用时，引用计数不会被修改，它保持为 1，并在变量超出作用域时回到零，从而将对象从内存中释放。

还有许多其他此功能非常有用的场景，其底层实现也存在一些真正的复杂性。这是一个很棒的功能，但要完全掌握它需要付出一些努力。此外，它确实有一些运行时开销，因为弱引用是受管理的（而非安全引用则不是）。

> **注意**
> 你可以在第 13 章中找到关于弱引用的更多信息，该章节涵盖了内存管理的一般内容，特别是移动平台上的 ARC。你可以参考图 13.2 和 13.3，以查看两个对象之间（有或没有弱引用）简单引用循环的图形表示。

## 高级接口技术

为了深入探讨接口的功能，在查看实际使用场景之前，有必要介绍一些更高级的技术特性，例如如何实现多个接口，或者如何使用名称不同的方法来实现接口方法（以防名称冲突）。接口的另一个重要特性是属性。为了演示所有这些与接口相关的更高级功能，我编写了 IntfDemo 应用程序项目。

## 接口属性

本节代码基于两个不同的接口 IWalker 和 IJumper，它们都定义了一些方法和一个属性。接口属性只是映射到读取方法和写入方法的名称。与类不同，你不能将接口属性直接映射到字段，仅仅是因为接口不能有字段。

以下是实际的接口定义：

```
IWalker = interface
['{0876F200-AAD3-11D2-8551-CCA30C584521}']
function Walk: string;
function Run: string;
procedure SetPos (Value: Integer);
function GetPos: Integer;

property Position: Integer
read GetPos write SetPos;
end;
```

```
IJumper = interface
['{0876F201-AAD3-11D2-8551-CCA30C584521}']
function Jump: string;
procedure SetPos (Value: Integer);
function GetPos: Integer;

property Position: Integer
read GetPos write SetPos;
end;
```

当你实现带有属性的接口时，你只需要实现实际的访问方法，因为属性是透明的，并且在类本身中不可用。

```
TRunner = class (TInterfacedObject, IWalker)
private
FPos: Integer;
public
function Walk: string;
function Run: string;
procedure SetPos (Value: Integer);
function GetPos: Integer;
end;
```

实现代码很简单（你可以在 IntfDemo 应用程序项目中找到它），其中包含计算新位置并显示正在执行内容的方法：

```
function TRunner.Run: string;
begin
Inc (FPos, 2);
Result := FPos.ToString + ' : Run';
end;
```

使用 IWalker 接口及其 TRunner 实现的演示代码如下：

```
procedure TForm1.ButtonClick(Sender: TObject);
var
  Inf: IWalker;
begin
  Inf := TRunner.Create;
  Inf.Position := 0;
  Show (Inf.Walk);
  Show (Inf.Run);
  Show (Inf.Run);
end;
```

输出结果不应令人惊讶：

```
1: Walk
3: Run
5: Run
```

## 接口委托

同样，我可以定义一个实现 IJumper 接口的简单类：

```
TJumperImpl = class (TAggregatedObject, IJumper)
private
  FPos: Integer;
public
  function Jump: string;
  function Walk: string;
  procedure SetPos (Value: Integer);
  function GetPos: Integer;
end;
```

此实现与之前的实现不同之处在于使用了特定的基类 TAggregatedObject。这是一种特殊用途的类，用于定义内部用于支持接口的对象，我将稍后展示其语法。

> **注意**
> TAggregatedObject 类是 System 单元中定义的另一种接口实现。与 TInterfacedObject 相比，它在引用计数的实现（基本上将所有引用计数委托给容器或控制器）以及接口查询的实现（如果容器支持多个接口）方面存在差异。

我将以不同的方式使用它。在以下类 TMyJumper 中，我不想用类似的方法重复实现 IJumper 接口。相反，我希望将该接口的实现委托给一个已经实现它的类。这无法通过继承完成（我们不能有两个基类）；相反，你可以使用语言的特定功能——接口委托。以下类通过属性引用实现对象来实现接口，而不是实现接口的实际方法。

```
TMyJumper = class (TInterfacedObject, IJumper)
  private
    FJumperImpl: TJumperImpl;
  public
    constructor Create;
    destructor Destroy; override;
    property Jumper: TJumperImpl
      read FJumperImpl implements IJumper;
end;
```

此声明表示，FJumperImpl 字段为 TMyJumper 类实现了 IJumper 接口。当然，该字段必须实际实现接口的所有方法。为了使其工作，你需要在创建 TMyJumper 对象时为该字段创建一个合适的对象（构造函数参数由基类 TAggregatedObject 要求）：

```
constructor TMyJumper.Create;
begin
  FJumperImpl := TJumperImpl.Create (self);
end;
```

该类还有一个析构函数用于释放内部对象，该对象通过常规字段而非接口引用（因为在这种情况下引用计数不起作用）。

这个例子很简单，但一般来说，当你开始修改某些方法或添加仍在操作内部 FJumperImpl 对象数据的其他方法时，事情会变得更复杂。这里的总体概念是，你可以在多个类中重用接口的实现。

使用此间接实现的接口的代码与你通常编写的标准代码相同：

```
procedure TForm1.Button2Click(Sender: TObject);
var
  Inf: IJumper;
begin
  Inf := TMyJumper.Create;
  Inf.Position := 0;
  Show (Inf.Walk);
  Show (Inf.Jump);
  Show (Inf.Walk);
end;
```

## 多个接口和方法别名

接口的另一个非常重要的特性是，一个类可以实现多个接口。以下 TAthlete 类演示了这一点，它同时实现了 IWalker 和 IJumper 接口：

```
TAthlete = class (TInterfacedObject, IWalker, IJumper)
  private
    FJumpImpl: TJumperImpl;
  public
    constructor Create;
    destructor Destroy; override;
    function Run: string; virtual;
    function IWalker.Walk: virtual;
    function IWalker.Walk = walk1;
    procedure SetPos (Value: Integer);
    function GetPos: Integer;

    property Jumper: TJumperImpl
      read FJumpImpl implements IJumper;
end;
```

其中一个接口是直接实现的，而另一个则委托给内部 FJumpImpl 对象，这与我在前一个示例中所做的完全相同。

现在我们遇到了一个问题。我们想要实现的两个接口都有一个 walk 方法，且参数签名相同，那么我们如何在类中同时实现它们？语言如何支持多个接口中的方法名称冲突？解决方案是使用以下语句重命名其中一个方法：

```
function IWalker.Walk = walk1;
```

此声明表示，该类使用名为 walk1 的方法（而不是同名方法）来实现 IWalker 接口的 walk 方法。最后，在该类所有方法的实现中，我们需要引用内部 FJumpImpl 对象的 Position 属性。

通过为 Position 属性声明新实现，我们最终会为单个运动员得到两个位置，这是一个相当奇怪的情况。以下是几个示例：

```
function TAthlete.GetPos: Integer;
begin
  Result := FJumpImpl.Position;
end;
```

```
function TAthlete.Run:string;
begin
  FJumpImpl.Position := FJumpImpl.Position + 2;
  Result := IntToStr (FJumpImpl.Position) + ' : Run';
end;
```





我们如何为这个 `TAthlete` 对象创建一个接口，并引用 `IWalker` 和 `IJumper` 接口中的两个操作呢？嗯，我们不能完全这样做，因为没有可用的基接口。不过，接口允许更动态的类型检查和类型转换，因此我们可以做的是将一个接口转换为另一个接口，只要我们引用的对象同时支持这两个接口，而编译器只有在运行时才能发现这一点。这是该场景的代码：

```pascal
procedure TForm1.Button3Click(Sender: TObject);
var
  Inf: IWalker;
begin
  Inf := TAthlete.Create;
  Inf.Position := 0;
  Show(Inf.Walk);
  Show(Inf.Run);
  Show((Inf as IJumper).Jump);
end;
```

当然，我们本可以选择两个接口中的任意一个，并将其转换为另一个。使用 as 转换是进行运行时转换的一种方法，但在处理接口时还有更多选项，我们将在下一节中看到。

## 接口多态

在上一节中，我们已经看到如何定义多个接口并让一个类实现其中两个。当然，这可以扩展到任意数量。你也可以创建接口层次结构，因为一个接口可以继承自现有接口：

```pascal
ITripleJumper = interface (IJumper)
  ['0876F202-A4D3-11D2-8551-CCA30C584521']
  function TripleJump: string;
end;
```

这个新接口类型拥有其基接口类型的所有方法（和属性），并添加了一个新方法。当然，存在与类非常相似的接口兼容性规则。

不过，本节我要关注的稍微不同的主题是基于接口的多态。给定一个一般基类对象，我们可以调用虚方法并确保会调用正确的版本。接口也可以发生同样的情况。然而，使用接口时，我们可以更进一步，通常会有查询接口的动态代码。鉴于对象与接口的关系可能非常复杂（一个对象可以实现多个接口，并间接实现它们的基接口），因此了解此场景中可能发生的情况非常重要。

作为起点，假设我们有一个泛型 IInterface 引用。我们如何知道它是否支持特定接口？实际上有多种技术，它们与类的对应方法略有不同：

- 使用 is 语句进行测试（并可能使用 as 转换进行后续转换）。这可以用于检查对象是否支持接口，但不能用于检查通过接口引用的对象是否也支持另一个接口（也就是说，不能对接口应用 is）。请注意，在任何情况下都需要 as 转换：直接转换为接口类型几乎总会导致错误。
- 调用全局 Supports 函数，使用其众多重载版本之一。你可以将要测试的对象或接口、目标接口（使用 GUID 或类型名）传递给此函数，如果函数成功，还可以传递一个接口变量来存储实际接口。
- 直接调用 IInterface 基接口的 QueryInterface 方法，这更底层一些，始终需要一个接口类型变量作为额外结果，并使用数值 HRESULT 而不是布尔结果。

以下是来自同一 IntfDemo 应用程序项目的代码片段，展示了如何将最后两种技术应用于泛型 IInterface 变量：

```pascal
procedure TForm1.Button4Click(Sender: TObject);
var
  Intf: IInterface;
  WalkIntf: IWalker;
begin
  Intf := TAthlete.Create;
  if Supports(Intf, Walker, WalkIntf) then
    Show(WalkIntf.Walk);
  if Intf.QueryInterface(IWalker, WalkIntf) = S_OK then
    Show(WalkIntf.Walk);
end;
```

我强烈建议使用 Supports 函数的重载版本之一，而不是调用 QueryInterface。归根结底，Supports 会调用它，但提供了更简单、更高级别的选项。

另一种你希望使用接口多态的情况是，当你拥有一个高级接口类型的接口数组（也可能是对象数组，其中一些对象可能支持给定接口）时。

### 从接口引用中提取对象

在 Object Pascal 的许多版本中，当你将对象赋值给接口变量时，无法访问原始对象。有时，开发人员会在接口中添加 getObject 方法来执行此操作，但这是一种相当奇怪的设计。

在当前语言中，你可以将接口引用转换回其被赋值的原始对象。你可以使用三种独立操作：

- 你可以编写 is 测试来验证给定类型的对象确实可以从接口引用中提取：
  `infVar is TMyObject`

- 你可以编写 as 转换来执行类型转换，在出错时引发异常：
  `infVar as TMyObject`

- 你可以编写强制类型转换来执行相同的转换，在出错时返回 nil 指针：
  `TMyObject(infVar)`

**注意** 在所有情况下，类型转换操作仅在接口最初是从 Object Pascal 对象（而非 COM 服务器）获得时才有效。另请注意，你只能转换为原始对象的精确类，也可以转换为其基类之一（遵循类型兼容性规则）。

作为示例，请考虑以下简单接口和实现类（属于 ObjFromIntf 应用程序项目的一部分）：

```pascal
type
  ITestIntf = interface (IInterface)
    ['{2A77A244-DC85-46B6-898E-A9592EF2A747}']
    procedure DoSomething;
  end;

  TTestImpl = class (TInterfacedObject, ITestIntf)
  public
    procedure DoSomething;
    procedure DoSomethingElse; // not in the interface
    destructor Destroy; override;
  end;
```

有了这些定义，你现在可以定义一个接口变量，将对象赋值给它，并使用新转换来调用接口中不存在的方法：

```pascal
var
  inf: ITestIntf;
begin
  inf := TTestImpl.Create;
  inf.DoSomething;
  (inf as TTestImpl).DoSomethingElse;
end;
```

你也可以按以下方式编写代码，使用 `is` 测试和直接转换，并且始终可以转换为对象实际类的基类：

```pascal
var
  intf: ITestIntf;
  original: TObject;
begin
  intf := TTestImpl.Create;
  intf.DoSomething;
  if intf is TObject then
    original := TObject(intf);
    (original as TTestImpl).DoSomethingElse;
end;
```

考虑到直接转换在不成功时返回 nil，你也可以按以下方式编写代码（无需之前的 `is` 测试）：

```pascal
original := TObject(intf);
if Assigned(original) then
  (original as TTestImpl).DoSomethingElse;
```

请注意，将从接口中提取的对象赋值给变量会使你面临引用计数问题：当接口设置为 nil 或超出作用域时，对象实际上会被删除，引用它的变量将变得无效。你将在示例的 btnRefCountIssueClick 事件处理程序中找到突出显示该问题的代码。

## 使用接口实现适配器模式

作为接口使用的实际示例，我在本章中添加了一个涵盖适配器模式的部分。简而言之，适配器模式用于将一个类的接口转换为类的用户所期望的另一个接口。这允许你在需要定义接口的框架中使用现有类。该模式可以通过创建执行映射的新类层次结构来实现，也可以通过扩展现有类使其暴露新接口来实现。这可以通过多重继承（在支持它的语言中）或使用接口来完成。在最后一种情况下（即我将在此处使用的情况），一个新的继承类将实现给定接口并将其现有行为映射到其方法。

在特定场景中，适配器为查询多个组件的值提供了一个通用接口，这些组件碰巧具有不一致的接口（因为它



在 UI 库中经常发生）。这个接口被称为 ITextAndValue，因为它允许通过获取文本描述或数值来访问组件的状态：

```
type
  ITextAndValue = interface
    '{51018CF1-0D3C-488E-81B0-0470B09013EB}'
    procedure SetText(const Value: string);
    procedure SetValue(const Value: Integer);
    function GetText: string;
    function GetValue: Integer;
    property Text: string read GetText write SetText;
    property Value: Integer read GetValue write SetValue;
  end;
```

下一步是为我们希望能与该接口一起使用的每个组件创建一个新子类。例如，我们可以编写：

```
type
  TAdapterLabel = class(TLabel, ITextAndValue)
  protected
    procedure SetText(const Value: string);
    procedure SetValue(const Value: Integer);
    function GetText: string;
    function GetValue: Integer;
  end;
```

实现这四个方法非常简单，因为它们可以映射到 Text 属性，并在值（或文本）是数字时执行类型转换。不过，现在你有了一个新组件，你必须安装它（如我们在上一章中提到的），并用这个新组件替换窗体中现有的组件。为你想要适配的每个组件重复相同的过程会非常耗时。

一个更简单的替代方案是使用拦截器类惯用法（即，定义一个与基类同名但位于不同单元中的类）。编译器和运行时流式系统都会正确识别它，因此在运行时你最终会得到一个新特定类的对象。唯一的区别是，在设计时你将看到并与基础组件类的实例进行交互。

**note** 拦截器类多年前首次在《The Delphi Magazine》中被提及，并赋予了这个名称。它们当然有点 hack 的味道，但有时很实用。我认为拦截器类，即与基类同名但定义在不同单元中的类，更多是一种 Object Pascal 惯用法。请注意，要使此机制正常工作，关键在于包含拦截器类的单元必须列在 uses 语句中位于它应该替换的常规类所在单元之后。换句话说，uses 语句中最后几个单元定义的符号会替换先前包含的单元中定义的相同符号。当然，你可以始终通过在符号前加上单元名称来区分它们，但这实际上会否定这个 hack 的整个理念，即利用全局名称解析规则。

```
type
  TLabel = class(StdCtrls.TLabel, ITextAndValue)
  protected
    procedure SetText(const Value: string);
    procedure SetValue(const Value: Integer);
    function GetText: string;
    function GetValue: Integer;
  end;
```

在这种情况下，你不需要安装组件或修改现有程序，只需在列表末尾为它们添加一个额外的 uses 语句即可。在两种情况下（但我编写的演示应用程序使用拦截器类），你可以查询窗体的组件是否支持此适配器接口，例如，编写代码将所有值设置为 50，这反过来会影响不同组件的不同属性：

```
procedure TForm1.Button1Click(Sender: TObject);
var
  Intf: ITextAndValue;
  I: Integer;
begin
  for I := 0 to ComponentCount - 1 do
    if Supports(Components[I], ITextAndValue, Intf) then
      Intf.Value := 50;
  end;
```

在这个特定示例中，这段代码会影响进度条或数字框的 Value，以及标签或编辑框的 Text。它还会完全忽略另外几个我未为其定义适配器接口的组件。虽然这只是一个非常特定的案例，但如果你研究其他设计模式，你会轻易发现其中许多可以更好地实现，利用接口相对于 Object Pascal 中类所具有的额外灵活性（就像在 Java 和 C# 中一样，仅举另外两个广泛使用接口的流行语言的例子）。

## 12: 操纵类

在过去几章中，你已经了解了 Object Pascal 语言面向对象方面的基础：类、对象、方法、构造函数、继承、晚期绑定、接口等。现在我们需要进一步深入，探讨与管理类相关的一些更高级且相当具体的语言特性。从类引用到类助手，本章涵盖了许多其他 OOP 语言中没有的功能，或者至少实现方式有显著不同。

重点在于类，以及在运行时操纵类，这一话题将在我们在第 16 章介绍反射和特性时进一步扩展。

### 类方法和类数据

在 Object Pascal 和大多数其他 OOP 语言中定义类时，你定义的是类的对象（或实例）的数据结构以及可以对该对象执行的操作。不过，也有可能定义类中所有对象共享的数据，以及可以独立于从类中创建的任何实际对象而为类调用的方法。

在 Object Pascal 中声明类方法，只需在其前面添加 class 关键字，这对于过程和函数都适用：

```
type
  TMyClass = class
  class function ClassMeanValue: Integer;
```

给定 TMyClass 类的对象 MyObject，你可以将该方法应用于对象或整个类来调用它：

```
I := TMyClass.ClassMeanValue;
J := MyObject.ClassMeanValue;
```

这种语法意味着你可以在创建类的对象之前调用类方法。存在仅由类方法组成的类的场景，其隐含意思是你永远不会创建这些类的对象（你可以通过将 Create 构造函数声明为私有来强制执行这一点）。

**note** 类方法的使用，尤其是仅由类方法组成的类，在那些不允许使用全局函数的 OOP 语言中更为常见。Object Pascal 仍然允许你声明老式的全局函数，但近年来，系统库和开发者编写的代码越来越倾向于一致地使用类方法。使用类方法的优势在于，它们在逻辑上与类绑定，类充当了一组相关函数的一种命名空间。

### 虚拟类方法和隐藏的 Self 参数

虽然类方法的概念在编程语言中是共享的，但 Object Pascal 的实现有一些特殊之处。首先，类方法有一个隐式（或隐藏）的 self 参数，类似于实例方法。然而，这个隐藏的 self 参数是对类本身的引用，而不是对类实例的引用。

乍一看，类方法有一个指向类本身的隐藏参数这一事实可能似乎相当无用。毕竟，编译器知道方法所属的类。然而，有一个独特的语言特性可以解释这一点：与大多数其他语言不同，在 Object Pascal 中，类方法可以是虚拟的。在派生类中，你可以重写基类型的类方法，就像你可以为常规方法所做的那样。

**note** 对虚拟类方法的支持与对虚拟构造函数（一种特殊用途的类方法）的支持相关。这两个特性在许多编译型和强类型 OOP 语言中都不常见。

### 类静态方法

类静态方法是为平台兼容性而引入语言的。普通类方法和类静态方法之间的区别在于，类静态方法没有对其自身类的引用（没有指示类本身的 self 参数），并且不能是虚拟的。

下面是一个简单示例，其中一些错误的语句被注释掉了，摘自 ClassStatic 应用程序项目：

```
type
  TBase = class
  private
    tmp: Integer;
  public
    class procedure One;
    class procedure Two; static;
    ...
  end;

class procedure TBase.One;
begin
  // Error: Instance member 'tmp' inaccessible here
  // Show (tmp);
  Show ('one');
  Show (ClassName);
end;

class procedure TBase.Two;
begin
  Show ('two');
  // error: Undeclared identifier: 'self'
  // Show (self.ClassName);
  Show (ClassName);
  Two;
end;
```

在这两种情况下，你都可以直接调用这些类方法或通过对象调用它们：

```
TBase.One;
TBase.Two;
```





```
base := TBase.Create;
base.One;
base.Two;
```

Object Pascal 中有两个有趣的特性使得类静态方法非常有用。第一是它们可以用于定义类属性，如即将介绍的章节所述。第二是类静态方法与 C 语言完全兼容，如下文所述。

## 类静态方法与 Windows API 回调

由于它们没有隐藏的 self 参数，这意味着类静态方法可以作为回调函数传递给操作系统（例如，在 Windows 上）。在实践中，你可以使用 stdcall 调用约定声明一个类静态方法，并将其用作直接的 Windows API 回调，就像我在 staticCallback 应用程序项目的 TimerCallback 方法中所做的那样：

```
type
  TFormCallback = class(TForm)
    TListBox: TListBox;
    procedure FormCreate(Sender: TObject);
    private
      class var
        nTimerCount: Integer;
    public
      procedure TimerCallback (hWnd: THandle;
        uMsg, idEvent, dwTime: cardinal); static; stdcall;
  end;
```

回调使用类数据作为计数器。onCreate 处理程序调用 SetTimer API 并传递类静态过程的地址：

```
procedure TFormCallback.FormCreate(Sender: TObject);
var
  callback: TFNTimerProc;
begin
  nTimerCount := 0;
  callback := TFNTimerProc(@TFormCallback.TimerCallback);
  SetTimer(handle, TIMERID, 1000, callback);
end;
```

> TFNTimerProc 的参数是一个方法指针，这就是为什么类静态方法的名称前面加上 @ 的原因。我们需要获取方法地址，而不是执行它。

现在，实际的回调函数增加计时器并更新窗体，通过相应的全局变量引用它，因为类方法不能将窗体作为 self 引用：

```
class procedure TFormCallback.TimerCallback(
  hWnd: THandle; uMsg, idEvent, dwTime: Cardinal);
begin
  try
    Inc(nTimerCount);
    FormCallback.ListBox1.Items.Add(
      IntToStr(nTimerCount) + ' at ' + TimeToStr(Now));
  except on E: Exception do
    Application.HandleException(nil);
  end;
end;
```

try-except 块的存在是为了避免将任何异常发送回 Windows……这是你必须对回调或 DLL 函数始终遵循的一条规则。

## 类数据

类数据是类中所有对象共享的数据，提供全局存储但具有类特定的访问（包括访问限制）。如何声明类数据？只需使用 class var 关键字组合定义类的一个新部分即可：

```
type
  TMYData = class
    private
    class var
      ClassCount: Integer;
    public
    class function GetCommon: Integer;
```

class var 部分引入一个或多个声明的块。你可以使用 var 部分（这是使用此关键字的一种新方式）在同一部分中声明其他实例字段（下面是 private）：

```
type
  TMYData = class
    private
    class var
      CommonCount: Integer;
    var
      MoreObjectData: string;
    public
    class function GetCommon: Integer;
```

除了声明类数据，你还可以定义类属性，如下一节所示。

### 类属性

如我所提到，使用类静态方法的原因之一是实现类属性。什么是类属性？与标准属性一样，它是附加到读写机制上的符号。与标准属性不同，它与类相关，并且必须使用类数据或类静态方法来实现。TBase 类（同样来自 ClassStatic 应用程序项目）以两种不同的方式定义了两个类属性：

```
type
  TBase = class
  private
    class var
      fMyName: string;
  public
    class function GetMyName: string; static;
    class procedure SetMyName (Value: string); static;
  class property MyName: string
    read GetMyName write SetMyName;
  class property DirectName: string
    read fMyName write fMyName;
  end;
```

### 带有实例计数器的类

如我所提到，类数据和类方法可以用于保存关于类整体的信息。此类信息的一个示例可能是迄今已创建的类实例数量……减去已销毁的实例数量。

countobj 应用程序项目展示了此场景。该程序并不十分有用，因为我更倾向于只关注特定问题及其解决方案。换句话说，目标对象有一个非常简单的类，仅存储一个数值：

```
type
  TCountedObj = class (TObject)
  private
    FValue: Integer;
  class var
    FTotal: Integer;
    FCurrent: Integer;
  public
    constructor Create;
    destructor Destroy; override;
    property Value: Integer read FValue write FValue;
  public
    class function GetTotal: Integer;
    class function GetCurrent: Integer;
  end;
```

每次创建对象时，程序在调用基类构造函数（如果有）后递增两个计数器。每次销毁对象时，当前对象计数器会减少：

```
constructor TCountedObj.Create (AOwner: TComponent);
begin
  Inherited Create;
  Inc(FTotal);
  Inc(FCurrent);
end;
```

```
destructor TCountedObj.Destroy;
begin
  Dec(FCurrent);
  Inherited Destroy;
end;
```

无需引用特定对象即可访问类信息。事实上，在某个时刻内存中可能没有对象：

```
class function TCountedObj.GetTotal: Integer;
begin
  Result := FTotal;
end;
```

```
// display status
Label1.Text := TCountedObj.GetCurrent.ToString + '/' +
TCountedObj.GetTotal.ToString;
```

此代码在计时器中执行，用于更新标签，因此它不需要引用任何特定对象实例，也不是由任何手动操作直接触发。相反，应用程序项目中的按钮只是创建和释放一些对象……或让一些对象留在内存中（事实上，该程序存在一些潜在的内存泄漏）。

## 类构造函数（和析构函数）

类构造函数提供了一种初始化与类相关的数据的方法，它们充当类初始化器的角色，因为它们实际上并不构造任何东西。类构造函数与标准实例构造函数无关：它只是在类使用之前用于一次性初始化类本身的代码。例如，类构造函数可以为类数据设置初始值，为类加载配置或支持文件，等等。

在 Object Pascal 中，类构造函数是单元初始化代码的替代方案。如果两者都存在（在一个单元中），类构造函数将首先执行，然后执行单元初始化代码。相反，你可以定义一个类析构函数，它将在终止代码之后执行。

然而，一个显著的区别是，虽然如果单元在程序中编译，单元初始化代码必然会执行，但类构造函数和析构函数仅在类实际使用时才会链接。这意味着使用类构造函数比使用初始化代码对链接器更友好。

> **注** 换句话说，使用类构造函数和析构函数时，如果类型未链接，初始化代码就不是程序的一部分且不会执行；在传统情况下则相反，初始化代码甚至可能导致链接器引入一些类代码，即使它在其他地方从未实际使用过。从实际角度来看，这是与手势框架一起引入的，这是一大段代码，如果未使用，则不会编译到可执行文件中。

从代码角度来看，你可以编写以下内容（摘自 ClassCtor 应用程序项目）：

```
type
  TTestClass = class
  public
    class var
      StartTime: TDateTime;
      EndTime: TDateTime;
    class constructor Create;
    class destructor Destroy;
  end;
```

该类有两个数据字段，由类构造函数初始化，由类析构函数修改，而单元的初始化和终止部分使用这些数据字段：

```
class constructor TTestClass.Create;
begin
  StartTime := Now;
end;

class destructor TTestClass.Destroy;
begin
  EndTime := Now;
end;

initialization
  ShowMessage(TimeToStr(TTestClass.StartTime));

finalization
  ShowMessage(TimeToStr(TTestClass.EndTime));





发生的情况是，启动序列按预期工作，在显示信息时类数据已经可用。而在关闭时，ShowMessage 调用会在类析构函数赋值之前执行，而析构函数会在最后执行。

请注意，你可以为类构造函数和析构函数指定任何名称，尽管 Create 和 Destroy 是非常好的默认名称。但是，你不能定义多个类构造函数或析构函数。如果尝试，编译器将发出以下错误消息：

```
[DCC Error] ClassCtorMainForm.pas(34): E2359 Multiple class constructors in class TTestClass: Create and Foo
```

## RTL 中的类构造函数

一些 RTL 类已经利用了此语言特性，例如 Exception 类，它同时定义了类构造函数（如下代码所示）和类析构函数：

```
class constructor Exception.Create;
begin
  InitExceptions;
end;
```

InitExceptions 过程之前是在 System.SysUtils 单元的初始化部分中调用的。

总的来说，我认为使用类构造函数和析构函数优于使用单元初始化和终止。在大多数情况下，这只是语法糖，因此你可能不想回头修改现有代码。但是，如果你面临初始化永远不会使用的数据结构的风险（因为永远不会创建该类型的类），转向类构造函数将提供明确的优势。这在通用库中比在应用程序代码中更常见，因为你不会使用该库的所有功能。

> 注意
> 类构造函数的一个非常具体用例是泛型类的情况。我将在专注于泛型的章节中介绍它。

## 实现单例模式

有些类创建一个且仅一个实例是有意义的。单例模式（另一种非常常见的设计模式）要求如此，并且还建议拥有访问该对象的全局访问点。

单例模式可以有多种实现方式，但一种经典方法是将用于访问唯一实例的函数命名为 Instance。在许多情况下，实现还遵循延迟初始化规则，因此此全局实例不会在程序启动时创建，而仅在第一次需要时创建。

在下面的实现中，我利用了类数据、类方法，还利用了类析构函数进行最终清理。以下是相关代码：

```
type
  TSingleton = class(TObject)
  public
    class function Instance: TSingleton;
  private
    class var theInstance: TSingleton;
    class destructor Destroy;
  end;

class function TSingleton.Instance: TSingleton;
begin
  if theInstance = nil then
    theInstance := TSingleton.Create;
  Result := theInstance;
end;

class destructor TSingleton.Destroy;
begin
  FreeAndNil (theInstance);
end;
```

你可以通过编写以下代码获取类的单一实例（无论该实例是否已被创建）：

```
var
  asingle: TSingleton;
begin
  asingle := TSingleton.Instance;
```

此外，你可以将常规类构造函数声明为 private 来隐藏它，这样就很难在不遵循该模式的情况下创建该类的对象。

## 类引用

在探讨了几个与方法相关的主题后，我们现在可以转到类引用主题，并进一步扩展我们动态创建组件的示例。首先要记住的是，类引用不是类，不是对象，也不是对对象的引用；它只是对类类型的引用。

类引用类型确定类引用变量的类型。听起来令人困惑？几行代码可能会让这变得更清晰一些。假设你已定义类 TMyClass。现在你可以定义一个与该类相关的新类引用类型：

```
type
TMyClassRef = class of TMyClass;
```

现在你可以声明这两种类型的变量。第一个变量引用对象，第二个引用类：

```
var
AClassRef: TMyClassRef;
AnObject: TMyClass;
begin
AClassRef := TMyClass;
AnObject := TMyClass.Create;
end;
```

你可能想知道类引用有什么用。一般来说，类引用允许你在运行时操作类数据类型。你可以在任何合法使用数据类型的表达式中使用类引用。实际上，这样的表达式不多，但少数几个案例很有趣。最简单的情况是创建对象。我们可以将上面的两行重写如下：

```
AClassRef := TMyClass;
AnObject := AClassRef.Create;
```

这次，我将 create 构造函数应用于类引用，而不是实际类；我使用类引用来创建该类的一个对象。

> 注意
> 
> 类引用与其他 OOP 语言中可用的元类概念相关。但是，在 Object Pascal 中，类引用本身不是类，而只是定义对类数据引用的特定类型。因此，与元类（描述其他类的类）的类比有些误导。实际上，TMetaClass 也是 C++ Builder 中使用的术语。

当你拥有一个类引用时，可以将其应用于相关类的类方法。因此，如果 TMyClass 有一个名为 Foo 的类方法，你可以编写以下任一内容：

```
TMyClass.Foo
AClassRef.Foo
```

如果类引用不支持与类类型相同的类型兼容性规则，那将不太有用。当你声明一个类引用变量（如上面的 MyClassRef）时，可以将其赋值为该特定类及其任何子类。因此，如果 MyNewClass 是我类的子类，你也可以编写

```
AClassRef := MyNewClass;
```

要理解为什么这确实很有趣，你需要记住，可以为类引用调用的类方法可以是虚方法，因此特定子类可以重写它们。使用类引用和虚类方法，你可以在类方法级别实现一种多态形式，而其他（如果有的话）静态 OOP 语言很少支持这种形式。

还要考虑，每个类都继承自 TObject，因此你可以将 TObject 的一些方法应用于每个类引用，包括 InstanceSize、ClassName、ParentClass 和 InheritsFrom。我将在第 17 章中讨论这些类方法和 TObject 类的其他方法。

## RTL 中的类引用

System 单元和其他核心 RTL 单元声明了许多类引用，包括以下内容：

```
TClass = class of TObject;
ExceptClass = class of Exception;
TComponentClass = class of TComponent;
TControlClass = class of TControl;
TFormClass = class of TForm;
```

特别是，TClass 类引用类型可用于存储你在 Object Pascal 中编写的任何类的引用，因为每个类最终都派生自 TObject。相反，TFormClass 引用用于基于 FireMonkey 或 VCL 的默认 Object Pascal 项目的源代码中。事实上，两个库的 Application 对象的 CreateForm 方法要求将要创建的窗体类作为参数：

```
Application.CreateForm(TForm1, Form1);
```

第一个参数是类引用，第二个是将接收创建对象实例引用的变量。

## 使用类引用创建组件

类引用在 Object Pascal 中有什么实际用途？能够在运行时操作数据类型是环境的基本要素。当你通过从组件调色板中选择来向窗体添加新组件时，你选择一个数据类型并创建该数据类型的一个对象。（实际上，这是开发环境在幕后为你做的。）

为了让你更好地了解类引用的工作原理，我构建了一个名为 ClassRef 的应用程序项目。此示例显示的窗体非常简单。它在窗体上方的一个面板内放置了三个单选按钮。当你选择其中一个单选按钮并单击窗体时，你将能够创建按钮标签指示的三种类型的新组件：单选按钮、常规推送按钮和编辑框。

为了使此程序正常运行，需要更改三个组件的名称。窗体还必须有一个类引用字段：

```
private
  FControlType: TControlClass;
  FControlNo: Integer;
```

每当用户单击三个单选按钮之一并更改其状态时，第一个字段都会存储一个新数据类型。以下是三个方法中的一个：

```
procedure TForm1.RadioButtonRadioChange(Sender: TObject);
begin
  FControlType := TRadioButton;
end;
```

其他两个单选按钮有类似的 OnChange 事件处理程序，将 TEdit 或 TButton 的值赋给 FControlType 字段。窗体的 OnCreate 事件处理程序中也存在类似的赋值，用作初始化方法。

当用户单击覆盖窗体大部分表面的 Layout 控件时，将执行代码的有趣部分。我选择了窗体的 OnMouseDown 事件来保存鼠标单击的位置：

```
procedure TForm1.Layout1MouseDown(Sender: TObject;
  Button: TMouseButton; Shift: TShiftState; X, Y: Single);
var
  NewCtrl: TControl;
  NewName: String;
begin
  // create the control
  NewCtrl := FControlType.Create (Self);
  // hide it temporarily, to avoid flickering
  NewCtrl.Visible := False;
  // set parent and position
  NewCtrl.Parent := Layout1;
  NewCtrl.Position.X := X;
  NewCtrl.Position.Y := Y;
  // compute the unique name (and text)
  Inc (FControlNo);
  NewName := FControlType.ClassName + FControlNo.ToString;
  Delete (NewName, 1, 1);
```





```pascal
NewCtrl1.Name := NewName;
// now show it
NewCtrl1.Visible := True;
end;
```

此方法代码的第一行是关键。它创建一个存储在 FControlType 字段中的类数据类型的新对象。我们只需将 Create 构造函数应用于类引用即可完成此操作。现在你可以设置 Parent 属性的值，设置新组件的位置，为其命名（该名称也会自动用作 Text），并使其可见。

尤其要注意用于构建名称的代码；为了模仿 Object Pascal 的默认命名约定，我使用表达式 FControlType.ClassName 获取了类名，这是 TObject 类的一个类方法。然后我在名称末尾添加了一个数字，并删除了字符串的首字母。对于第一个单选按钮，基本字符串是 TRadioButton，加上末尾的 1，再减去类名开头的 T——即 RadioButton1。听起来很熟悉吗？

你可以在图 12.1 中看到该程序输出的示例。请注意，命名与 IDE 使用的不完全相同，IDE 为每种控件类型使用单独的计数器。而此程序对所有组件使用单个计数器。如果你在 ClassRef 应用程序的窗体中放置一个单选按钮、一个推送按钮和一个编辑框，它们的名称将分别为 RadioButton1、Button2 和 Edit3，如图所示（尽管编辑框没有其名称的可见描述）。

## 图 12.1: ClassRef 应用程序在 Windows 下的输出示例

![](img/47bdac4d840fa912ac17517f9e6c54fe_343_0.png)

顺便说一句，请考虑：一旦你创建了一个泛型组件，就可以使用反射以非常动态的方式访问其属性，反射是第 16 章详细介绍的主题。在同一章中，我们还将看到除了类引用之外，还有其他方式可以引用类型和类信息。

## 类和记录助手

如在第 8 章中所见，类之间的继承概念是一种扩展类并提供新功能的方式，同时不会以任何方式影响原始实现。这就是所谓的开闭原则的实现：数据类型已完全定义（封闭），但仍可修改（开放）。

虽然类型继承是一种非常强大的机制，但在某些场景下它并非理想。事实上，当你使用现有且复杂的库时，你可能希望在不继承新类型的情况下扩展数据类型。当对象以某种自动方式创建，且替换其创建过程可能极其复杂时，这一点尤其正确。

对 Object Pascal 开发者来说，一个相当明显的场景是使用组件。如果你想向组件类添加一个方法，以提供一些新行为，你确实可以使用继承，但这意味着：创建新的派生类型，创建一个包来安装它，并用新组件类型替换窗体和其他设计界面中的所有现有组件（这一操作既影响窗体定义，也影响源代码文件）。

替代方法是使用类助手或记录助手。这些特殊用途的数据类型可以用新方法扩展现有类型。尽管它们确实有一些限制，但类助手让你只需向现有组件添加新方法，即可处理我刚刚概述的那种场景，而无需修改实际的组件类型。

> **注意** 我们实际上已经看到一种扩展库类的替代方法，即不完全替换其引用，而是使用继承和同名类，即插入类惯用法。我在上一章的最后一节中介绍了该惯用法。然而，类助手提供了一个更清晰的模型，但它们不能用于替换虚方法或实现额外接口，就像我在上一章的应用中所做的那样。

## 类助手

类助手是一种向你无权修改的类（例如库类）添加方法和属性的方法。在自己的代码中使用类助手来扩展类确实很不寻常，因为在这种情况下，你通常应该直接修改实际的类。

在类助手中你不能做的事情是添加实例数据，因为数据应该存在于实际对象中，而这些对象由其原始类定义；或者触及虚方法，同样由原始类的物理结构定义。

换句话说，助手类只能添加或替换现有类的非虚方法。这样你就能将新方法应用于原始类的对象，即使该类对该方法的存在一无所知。

如果这不清楚，而且很可能不清楚，让我们看一个示例（取自 ClassHelperDemo 应用程序项目——这只是一个演示你不应该做什么的示例，即使用类助手来扩展你自己的类）：

```pascal
type
  TMyObject = class
  protected
    Value: Integer;
    Text: string;
  public
    procedure Increase;
  end;

  TMyObjectHelper = class helper for TMyObject
  public
    procedure Show;
  end;
```

前面的代码声明了一个类及其助手类。这意味着从 TMyObject 类型的对象，你可以调用类的方法以及类助手的每个方法：

```pascal
Obj := TMyObject.Create;
Obj.Text := 'foo';
Obj.Show;
```

助手类方法成为类的一部分，可以像任何其他方法一样使用 Self 来引用当前对象（即它所帮助的类的对象，因为类助手不会被实例化），如以下代码所示：

```pascal
procedure TMyObjectHelper.Show;
begin
  Show(Text + ' ' + IntToStr(Value) + ' -- ' +
    ClassName + ' -- ' + ToString);
end;
```

最后，请注意，助手类方法可以替换原始方法。在代码中，我同时向类和助手类添加了 Show 方法，但只有助手类方法会被调用！

当然，在同一个单元甚至同一个程序中，使用类助手语法声明一个类及其对同一类的扩展几乎没有意义。我在演示中这样做只是为了更容易理解该语法的技术细节。类助手_不应_作为开发应用程序的通用语言结构使用，而主要是用于扩展你没有源代码或不想更改的库类，因为库维护者未来可能会更改这些类。

类助手还有一些适用的规则。类助手方法：

- 可以与类中原始方法具有不同的访问说明符
- 可以是类方法或实例方法、类变量和属性
- 可以是虚方法，可以在派生类中替换（虽然从实际角度来看，我发现这有点别扭）
- 可以引入额外的构造函数
- 可以向类型定义添加嵌套常量

它们设计上缺少的唯一功能是实例数据。还要注意，类助手在作用域中可见时启用。你需要添加一个引用声明类助手的单元的 uses 语句才能看到其方法，而不仅仅是在编译过程中包含一次。

> **注意** 在相当长的一段时间里，Delphi 编译器存在一个 bug，导致类助手可以访问它们所帮助的类的私有字段，而不考虑类声明所在的单元。这种“黑客手段”基本上打破了 OOP 封装规则。为了强制执行可见性语义，大多数最新版本的 Object Pascal 编译器（从 10.1 Berlin 开始）中的类助手和记录助手不能访问它们扩展的类或记录的私有成员。这确实导致现有代码无法再工作，即那些利用这一黑客手段的代码（这从未打算成为语言特性）。

## 列表框的类助手

类助手的一个实际用途是为库类提供额外方法。原因是你不想直接更改那些类（即使你有源代码，你也不想真正编辑核心库源代码）或从它们继承（因为这将迫使你在设计时替换窗体中的组件）。

举个例子，考虑这个简单的情况：你想要一种简单的方法来获取列表框当前选择的文本。与其编写经典代码：

```pascal
ListBox1.Items[ListBox1.ItemIndex]
```

你可以按如下方式定义类助手（取自 ControlHelper 项目）：

```pascal
type
  TListBoxHelper = class helper for TListBox
    function ItemIndexValue: string;
  end;

function TListBoxHelper.ItemIndexValue: string;
begin
  Result := '';
  if ItemIndex >= 0 then
    Result := Items[ItemIndex];
end;
```

现在你可以这样引用列表框的选定项：

```pascal
Show(ListBox1.ItemIndexValue);
```

这只是一个非常简单的例子，但它以非常实际的方式展示了这个想法。





## 类助手与继承

助手最显著的限制是，在任一时刻，每个类只能有一个助手。如果编译器遇到两个助手类，第二个将替换第一个。无法链式调用类助手，也就是说，无法有一个类助手进一步扩展已经被另一个类助手扩展的类。

解决这个问题的部分办法在于，你可以为一个类引入类助手，并为继承类添加进一步的类助手……但你不能直接从另一个类助手继承类助手。我并不真正鼓励深入复杂的类助手结构，因为它们可能会将你的代码变得非常晦涩难懂。

一个示例是 TGUID 记录，这是一个 Windows 数据结构，你实际上可以在 Object Pascal 中跨平台使用，它有一个助手添加了一些常见功能：

```pascal
type
  TGUIDHelper = record helper for TGUID
  class function Create(const B: TBytes): TGUID; overload; static;
  class function Create(const S: string): TGUID; overload; static;
  // ... more Create overloads omitted
  class function NewGUID: TGUID; static;
  function ToByteArray: TBytes;
  function ToString: string;
end;
```

你可能已经注意到，TGuidHelper 是一个记录助手，而不是类助手。没错，记录可以像类一样拥有助手。

## 内置类型的记录助手

记录助手概念的进一步扩展是能够为本地（或编译器内置）数据类型添加方法。虽然使用了相同的“记录助手”语法，但这并非应用于记录，而是应用于常规数据类型。

> 记录助手目前用于扩展和为本地数据类型添加类方法操作，但未来可能会发生变化。当前的运行时库定义了一些本地助手，未来可能会消失，保留使用这些助手的代码编写方式……但会破坏定义这些助手的代码的兼容性。这就是为什么你不应过度使用此功能，尽管它确实非常好用且方便。

内置类型助手在实践中如何工作？让我们考虑一下 Integer 类型的以下助手定义：

```pascal
type
  TIntHelper = record helper for Integer
  function AsString: string;
  end;
```

现在给定一个 Integer 变量 n，你可以写：

```pascal
n.AsString;
```

如何定义那个伪方法，以及如何引用变量的值？通过扩展 self 关键字的含义，使其引用函数应用的值：

```pascal
function TIntHelper.AsString: string;
begin
  Result := IntToStr(self);
end;
```

请注意，你也可以将方法应用于常量，例如：

```pascal
Caption := 400000.AsString;
```

但是，对于小值，你不能做同样的事情，因为编译器将常量解释为最小可能的类型。因此，如果你想将值 4 转换为字符串，必须使用第二种形式：

```pascal
Caption := 4.AsString; // nope!
Caption := Integer(4).AsString; // ok
```

或者你可以通过定义另一个助手来使第一条语句能够编译：

```pascal
type
  TByteHelper = record helper for Byte...
```

如我们在第 2 章中已经看到，对于 Integer 和 Byte 等类型，你不需要编写上面的代码，因为运行时库为大多数核心数据类型定义了相当全面的类助手列表，包括以下在 System.SysUtils 单元中定义的助手：

```pascal
TStringHelper = record helper for string
TSingleHelper = record helper for Single
TDoubleHelper = record helper for Double
TExtendedHelper = record helper for Extended
TByteHelper = record helper for Byte
TShortIntHelper = record helper for ShortInt
TSmallIntHelper = record helper for SmallInt
TWordHelper = record helper for Word
TCardinalHelper = record helper for Cardinal
TIntegerHelper = record helper for Integer
TInt64Helper = record helper for Int64
TUInt64Helper = record helper for UInt64
TNativeIntHelper = record helper for NativeInt
TNativeUIntHelper = record helper for NativeUInt
```

```pascal
TBoolHelper = record helper for Boolean
TByteBoolHelper = record helper for ByteBool
TWordBoolHelper = record helper for WordBool
TLongBoolHelper = record helper for LongBool
TWordBoolHelper = record helper for WordBool
```

目前在其他单元中还定义了一些其他内置类型助手，例如：

```pascal
// system.character:
TCharHelper = record helper for Char
// System.Classes:
TUInt32Helper = record helper for UInt32
```

鉴于我在书的前面部分已经在许多示例中介绍了这些助手的用法，这里无需重复。本节新增的内容是关于如何定义内置类型助手的说明。

## 类型别名的助手

如我们所见，为同一类型定义两个助手是不可能的，更不用说内置类型了。那么，如何为本地类型（如 Integer）添加额外的直接操作呢？虽然没有明确的解决方案，但有一些可能的变通方法（不包括复制内部类助手源代码并复制出带有额外方法的版本）。

我喜欢的一个解决方案是定义类型别名。类型别名在编译器看来是一个全新的类型，因此它可以拥有自己的助手，而不会替换原始类型的助手。由于类型是分开的，你仍然不能将两个类助手的方法应用于同一个变量，但其中一组方法只需进行类型转换即可。让我用代码来说明这一点。假设你创建一个类型别名，如：

```pascal
type
  MyInt = type Integer;
```

现在你可以为这个类型定义一个助手：

```pascal
type
  TMYIntHelper = record helper for MyInt
  function AsString: string;
end;
function TMYIntHelper.AsString: string;
begin
  Result := IntToStr(self);
end;
```

如果你声明这个新类型的变量，可以调用特定助手的方法，但仍然可以通过转换调用 Integer 类型助手的方法：

```pascal
procedure TForm1.Button1Click(Sender: TObject);
var
  mi: MyInt;
begin
  mi := 10;
  Show(mi.AsString);
  // Show(mi.ToString); // this doesn't work
  Show(Integer(mi).ToString);
end;
```

此代码位于 TypeAliasHelper 应用程序项目中，供你尝试更多变体。

## 13：对象与内存

本章聚焦于一个非常具体但相当重要的主题，即 Object Pascal 语言中的内存管理。该语言及其运行时环境提供了一种相当独特的解决方案，介于 C++ 风格的手动内存管理和 Java 或 C# 垃圾回收之间。

采用这种中间方法的原因是，它有助于避免大部分手动内存管理的麻烦（但显然不是全部），同时避免垃圾回收带来的限制和问题，从额外的内存分配到非确定性释放。

> 注意，我并无意深入探讨 GC（垃圾回收）策略的问题及其在各种平台上的实现方式。这更多是一个研究课题。重要的是，在移动设备等受限设备上，GC 似乎远非理想，但同样的问题在每个平台上都存在。

不过，使 Object Pascal 中的事情变得更加复杂的是，传统桌面编译器和较新的移动编译器在其核心内存管理模型上存在分歧，前者更偏向“手动”，而后者采用了 ARC（自动引用计数）。再加上接口支持的引用计数机制、基于组件的所有权模型以及其他一些选项，你很容易就能明白这不是一个简单的话题。本章旨在解决这个问题，从现代编程语言内存管理的一些基础知识以及对象引用模型背后的概念入手。

## 全局数据、栈和堆

任何平台上任何 Object Pascal 应用程序使用的内存可以分为两个区域：代码和数据。程序的可执行文件部分、其资源（位图和窗体描述文件）以及程序使用的库被加载到其内存空间中。这些内存块是只读的，（在某些平台如 Windows 上）可以在多个进程之间共享。

查看数据部分更有趣。Object Pascal 程序的数据（与大多数其他语言编写的程序一样）存储在三个明显不同的区域：全局内存、栈和堆。

### 全局内存

当 Object Pascal 编译器生成可执行文件时，它会确定存储整个程序生命周期内存在的变量所需的空间。在单元的 interface 或 implementation 部分声明的全局变量属于此类。请注意，如果全局变量是类类型（也包括字符串或动态数组），则全局内存中只存储 4 字节或 8 字节的对象引用。

你可以在编译程序后，使用 Project | Information 菜单项并查看数据大小的值来确定全局内存的大小。图 13.1 显示了近 205K 的全局数据使用量，其中包括你的程序和所使用的库的全局数据。

全局内存有时也称为静态内存，因为一旦程序加载，变量永远不会从其原始位置移动，内存也不会被释放。




图 13.11：已编译程序的相关信息。

![](img/47bdac4d840fa912ac17517f9e6c54fe_353_0.png)

## 栈

栈是一个动态内存区域，其分配和释放遵循 LIFO 顺序：后进先出（Last In, First Out）。这意味着你最后分配的内存对象将是第一个被删除的。

栈内存通常由例程（过程、函数和方法调用）用于传递参数及其返回值，以及用于在函数或方法中声明的局部变量。一旦例程调用终止，其在栈上的内存区域就会被释放。请记住，使用 Object Pascal 的默认寄存器调用约定时，参数尽可能在 CPU 寄存器中传递，而不是在栈中。

还要注意，为了节省时间，栈内存通常既不初始化也不清理。这就是为什么如果你声明一个（例如）Integer 作为局部变量并直接读取其值，你可能会读到几乎任何内容。所有局部变量在使用前都需要初始化。

栈的大小通常是固定的，由编译过程确定。你可以在“项目选项”的“链接器”页面中设置此参数。不过，默认值通常没问题。如果你收到“栈溢出”错误消息，这可能是因为某个函数无限递归调用自身，而不是因为栈空间太有限。初始栈大小是“项目 | 信息”对话框提供的另一条信息。

## 堆

堆是内存分配和释放以随机顺序进行的区域。这意味着如果你按顺序分配三个内存块，以后可以按任何顺序销毁它们。堆管理器会处理所有细节，因此你只需使用底层 GetMem 函数请求新内存，或通过调用构造函数来重用对象，系统就会为你返回一个新内存块（可能会重用已丢弃的内存块）。Object Pascal 使用堆来分配每个对象的内存、字符串的文本、动态数组以及大多数其他数据结构。

由于它是动态的，堆是程序通常出现最多问题的内存区域：

- 每次创建对象时，都需要销毁它。如果不这样做，就会出现一种称为“内存泄漏”的场景，除非反复发生直到整个堆内存被占满，否则不会造成太大危害。

- 每次销毁对象时，你必须确保它不再被使用，或者程序不会尝试第二次销毁它。

对于任何其他动态创建的数据结构也是如此，但语言运行库以大部分自动的方式管理字符串和动态数组，因此你几乎不需要担心这些。

## 对象引用模型

我们在第 7 章中已经看到，该语言中的对象是作为引用实现的。类类型的变量只是指向堆上对象数据所在内存位置的指针。实际上还有一些额外信息，例如类引用、访问对象虚方法表的方式，但这些超出了本章的重点。

我们还看到，将一个对象赋值给另一个对象只是复制了引用，因此内存中会有两个指向同一对象的引用。要拥有两个完全独立的对象，你需要创建第二个对象，并将第一个对象的数据复制到其中（此操作不会自动提供，因为其实现细节可能因实际数据结构而异）。

从代码角度看，如果你写

```
var
  Button2: TButton;
begin
  Button2 := Button1;
```

你并没有创建一个新对象，而是在内存中创建了对同一对象的新引用。内存中只有一个对象，Button1 和 Button2 变量都引用它。

### 将对象作为参数传递

当你将对象作为参数传递给函数或方法时，也会发生类似的情况。总的来说，你只是复制了指向同一对象的引用，在方法或函数内部，你可以对该对象进行操作并修改它，无论参数是作为 const 参数传递的。

例如，编写以下过程并按如下方式调用它，你将修改 Button1（或如果你喜欢，AButton）的标题：

```
procedure ChangeCaption (AButton: TButton; Text: string);
begin
  AButton.Text := Text;
end;
// call...
ChangeCaption (Button1, 'Hello')
```

如果你需要创建一个新对象呢。有些类（尤其是大多数从 TPersistent 而非 TComponent 派生的类）定义了 Assign 方法来复制对象的数据。例如，你可以写

```
ListBox1.Items.Assign (Memo1.Lines);
```

即使你直接赋值这些属性，Object Pascal 也会为你执行类似的代码。事实上，与列表框 items 属性相关的 SetItems 方法会调用表示列表框实际项目的 TStringList 类的 Assign 方法。

那么，让我们来总结一下各种参数传递修饰符应用于对象时的作用：

- 如果没有修饰符，你可以对对象及其引用变量执行任何操作。你可以修改原始对象，但如果将新对象赋值给参数，这个新对象与原始对象及其引用变量无关。

- 如果有 const 修饰符，你可以更改对象的值并调用其方法，但不能将新对象赋值给参数。在 ARC 平台上，这是一种更高效的参数传递形式，因为不需要增加和减少对象引用计数。

- 如果有 `var` 修饰符，你可以更改对象中的任何内容，并可以在调用位置用新对象替换原始对象，这与其他 `var` 参数的情况相同。

### 传统内存管理提示

Object Pascal 中的内存管理遵循两条简单规则：你必须销毁创建和分配的每个对象和内存块，并且每个对象和每个内存块只能销毁一次。Object Pascal 支持三种针对动态元素（即不在栈和全局内存区域中的元素）的内存管理类型，本节剩余部分将详细介绍：

- 每次创建对象时，也应该释放它。如果不这样做，该对象占用的内存将不会被释放供其他对象使用，直到程序终止。

- 创建组件时，可以指定一个所有者组件，将所有者传递给组件构造函数。所有者组件（通常是窗体或数据模块）将负责销毁其拥有的所有对象。换句话说，当你释放窗体时，它会释放其拥有的所有组件。因此，如果你创建一个组件并为其指定所有者，就不必担心销毁它。

- 为字符串、动态数组以及由接口变量引用的对象（如第 11 章所述）分配内存时，Object Pascal 会在引用超出作用域时自动释放内存。你不需要释放字符串：当它变得不可访问时，其内存就会被释放。在 ARC 下也会发生类似情况，我们稍后将看到。

### 销毁你创建的对象

在最简单的场景中，在桌面编译器上，你需要创建并销毁临时对象。任何非临时对象都应该有所有者，是集合的一部分，或通过某些数据结构回收，这些数据结构将在适当的时候负责销毁它。

用于创建和销毁临时对象的代码通常封装在 `try`-`finally` 块中，以便即使在使用过程中出问题，对象也会被销毁：

```
MyObj := TMyClass.Create;
try
  MyObj.DoSomething;
finally
  MyObj.Free;
end;
```

另一种常见场景是，一个对象被另一个对象使用，后者成为其所有者：

```
constructor TMyOwner.Create;
begin
  SubObj := TSubobject.Create;
end;
```

```
destructor TMyOwner.Destroy;
begin
  SubObj.Free;
end;
```

还有一些更复杂的常见场景，例如主体直到需要时才创建（延迟初始化），或者可能在所有者之前被销毁，如果它不再需要。要实现延迟初始化，你不在所有者对象的构造函数中创建主体，而是在需要时创建：

```
function TMyOwner.GetSubobject: TSubobject;
begin
  if not Assigned (SubObj) then
    SubObj := TSubobject.Create;
    Result := SubObj;
end;
```

```
destructor TMyOwner.Destroy;
begin
  SubObj.Free;
end;
```

请注意，在释放对象之前不需要测试它是否已赋值，因为 Free 所做的正是此操作，我们将在下一节中看到。

## 仅销毁对象一次

另一个问题是，如果你两次调用对象的析构函数，会出现错误。析构函数是释放对象内存的方法。我们可以为析构函数编写代码，通常是重写默认的 `destroy` 析构函数，以便对象在销毁前执行一些代码。当然，在你的代码中，你不需要处理内存释放——这是运行库为你做的。




Destroy 是 TObject 类的虚拟析构函数。大多数在对象销毁时需要自定义清理代码的类都会重写此虚拟方法。你永远不应该定义新析构函数的原因是，对象通常通过调用 Free 方法来销毁，而该方法会为你调用 Destroy 虚拟析构函数（可能是重写后的版本）。

正如我刚才提到的，Free 只是 TObject 类的一个方法，被所有其他类继承。Free 方法基本上会在调用 Destroy 虚拟析构函数之前，先检查当前对象（Self）是否不为 nil。

> 注意 你可能会好奇，为什么当对象引用为 nil 时可以安全地调用 Free，却不能调用 Destroy。原因在于 Free 是给定内存位置上的已知方法，而虚拟函数 Destroy 是在运行时通过查看对象类型来确定的，如果对象不再存在，这是一个非常危险的操作。

以下是 Free 的伪代码（根据 ARC 场景不同会有很大变化）：

```
procedure TObject.Free;
begin
if Self <> nil then
Destroy;
end;
```

接下来，我们可以将注意力转向 Assigned 函数。当我们将指针传递给此函数时，它只是测试指针是否为 nil。因此，以下两条语句在大多数情况下是等价的：

```
if Assigned (MyObj) then ...
if MyObj <> nil then ...
```

请注意，这些语句仅测试指针是否不为 nil；它们不会检查指针是否有效。如果你编写以下代码

```
MyObj.Free;
if MyObj <> nil then
MyObj.DoSomething;
```

测试将被满足；并且你会在调用对象方法的那一行上得到一个错误。重要的是要意识到，调用 Free 不会将对象的引用设置为 nil。

自动将对象设置为 nil 是不可能的。你可能有多个指向同一对象的引用，而 Object Pascal 在传统的非 ARC 编译器上不会跟踪它们。同时，在方法（例如 Free）内部，我们可以操作对象，但对对象引用一无所知——即我们用来调用该方法的变量的内存地址。

换句话说，在 `Free` 方法或类的任何其他方法内部，我们知道对象的内存地址（`Self`），但不知道指向该对象的变量的内存位置，例如 `ToDestroy`。因此，`Free` 方法无法影响 `MyObj` 变量。

然而，当我们调用外部过程（例如 `FreeAndNil`）时，该过程知道作为参数传递的对象引用，并可以对其进行操作。以下是 `FreeAndNil` 的 Object Pascal 代码：

```
procedure FreeAndNil(var obj);
var
  P: TObject;
begin
  P := TObject(obj);
  // clear the reference before destroying the object
  TObject(obj) := nil;
  P.Free;
end;
```

总而言之，以下是几条准则：

- 始终调用 `Free` 来销毁对象，而不是调用 `Destroy` 析构函数。
- 使用 `FreeAndNil`，或在调用 `Free` 后将对象引用设置为 `nil`，除非该引用即将超出作用域。

## 欢迎来到 ARC

迄今为止我所介绍的是经典的 Object Pascal 内存管理场景（不包括接口变量以及我在特定章节中已介绍的其他情况）。当你使用其中一种支持 ARC 的编译器时，情况会发生相当大的变化。

> 注意 就撰写本文时，支持 ARC 的 Object Pascal 编译器包括：iOS 32 位和 64 位编译器、Android 编译器、iOS 模拟器编译器。不支持 ARC 的编译器是 Windows 32 位和 64 位编译器以及 Mac OS X 编译器。

但是 ARC 是什么，它起源于哪里？自动引用计数（Automatic Reference Counting）是 Apple 在其 iOS 的 Objective-C 编译器中引入的一项功能，随后由 Apple 引入到其他语言和平台。该实现本身完全是 LLVM 基础架构和 CLANG 的一部分。你可以通过参考其在 Objective-C（CLANG 项目内）中的用法，了解更多关于 ARC 背后概念的信息，网址为：http://clang.llvm.org/docs/AutomaticReferenceCounting.html

如你在该页面所见，ARC 是一种管理对象生命周期的方式，无需显式释放不再需要的对象。当对对象的引用（例如局部变量）超出作用域时，对象将被自动销毁。Object Pascal 对字符串以及通过接口类型变量引用的对象提供引用计数支持。因此，说到对象，Object Pascal 传统编译器中最接近 ARC 的东西是使用接口。与垃圾回收（GC）不同，ARC 是确定性的，对象在应用程序流程中创建和销毁，而不是由单独的后台线程完成。这既有优点也有缺点，但 GC 与 ARC 的讨论远远超出了本书的范围。

### ARC 编码风格

当你使用支持引用计数的 ARC 启用编译器时，可以在方法中创建临时对象，而无需担心清理工作。新代码不仅不需要 Free 调用，某些托管类型还具有自动 try-finally 块，你也不需要添加异常块：

```
var
  MyObj: TMyClass;
begin
  MyObj := TMyClass.Create;
  MyObj.DoSomething;
end;
```

这里发生的情况是，当程序到达 end 语句时，即当 MyObj 变量超出作用域时，会调用该对象的析构函数。如果出于任何原因，你希望在方法结束前停止使用对象（例如因为方法很长），可以将变量设置为 nil：

```
var
  MyObj: TMyClass;
begin
  MyObj := TMyClass.Create;
  MyObj.DoSomething;
  MyObj := nil;
  // some other code not using MyObj
end;
```

在这种情况下，对象在方法结束前被销毁，正如我们将变量设置为 nil 时一样。

鉴于没有 try-finally 块，如果 DoSomething 过程引发异常会发生什么？nil 赋值语句将被跳过，但当方法终止时，对象仍会被销毁。

总之，一旦你将对象赋值给变量，以及当变量超出作用域时，引用计数就会被触发，无论它是基于栈的局部变量、编译器添加的临时变量，还是另一个对象的字段。就此而言，当一个对象拥有另一个对象并引用它时，在 ARC 编译器下，你不需要在所有者对象的析构函数中释放被拥有的对象。

参数也是如此：当你将对象作为参数传递给函数时，对象的引用计数会递增，当函数终止并返回时，它会递减：

```
function UseObj (AnObj: TMyClass);
begin
  ...
end;

var
  MyObj: TMyClass;
begin
  MyObj := TMyClass.Create; // refcount to 1
  UseObj (MyObj); // refcount to 2, then back to 1
end; // refcount to 0, object destroyed
```

> **注意** 与字符串的情况完全一样，你可以通过使用 const 修饰符来优化参数传递。作为常量传递的对象不会产生引用计数开销。由于相同的修饰符也可以在 Windows 上使用（在那里它是无用的），因此建议将代码更新为使用 const 对象参数和 const 字符串参数。不过，不要指望会有非常显著的速度提升，因为引用计数开销非常小。

为了更好地理解对象的生命周期并跟踪程序流程以了解 ARC 背后的引用计数机制，你可以使用新的 RefCount 属性来查询对象的引用计数。

你不应该使用此属性来更改对象的生命周期或程序流程，而只应将其作为检查对象状态和理解模型的手段。当然，此属性对所有对象都存在，但仅限于支持引用计数的平台。

> **注意** 存在一些非常特殊的场景，你希望为 ARC 和非 ARC 编译器都编写最佳代码，例如在库中。在这种情况下，与其检查单个编译器和平台（未来可能表现不同），不如考虑使用 {$IFDEF AUTOREFCOUNT} 指令来区分两种模型。这是一个重要的指令，不同于与 LLVM 基础编译器相关的 NEXTGEN 指令。事实上，未来 ARC 很可能也会在经典 Delphi 编译器之上实现（这在 iOS 模拟器中已经发生）。





## ARC 下的 Free 和 DisposeOf 方法

Object Pascal 开发者习惯于调用 Free 方法，并通常使用 try-finally 块对其进行保护。考虑到长期使用该语言的大多数开发者都有大量基于此模式的代码，并且可能仍需为 Delphi for Windows 兼容性编写此代码，因此关注 ARC 下 Free 的使用非常重要。

简而言之，您现有的代码仍然可用，但您应继续阅读本节以了解其工作原理、发生了哪些变化以及有哪些选项可用。例如，您通常会将上述代码写成：

```
var
MyObj : TMySimpleClass;
begin
  MyObj := TMySimpleClass.Create;
  try
    MyObj.DoSomething;
  finally
    MyObj.Free;
  end;
end;
```

在经典的非 ARC Object Pascal 编译器中，Free 是 TObject 的一个方法，它检查当前引用是否不为 nil，如果是，则调用 Destroy 析构函数，在执行适当的析构函数代码后将对象从内存中移除。

在新的 ARC Object Pascal 编译器中，Free 的调用被“替换”为将变量赋值为 nil。如果这是对象的最后一个引用，它仍会在调用其析构函数后从内存中移除。在这种情况下，两种内存模型的行为是相同的。如果还有其他未解除的引用，则什么也不会发生（除了引用计数减少），这与传统模型不同，在传统模型中，对象无论如何都会被删除，最终会导致悬空引用（指向不再存在的对象的引用）。

调用 FreeAndNil(MyObj) 而不是仅调用 Free 又如何呢？场景几乎相同，唯一的区别是在非 ARC 编译器中，我们还会将对象引用设置为 nil，而 ARC 编译器在调用 Free 时也会这样做。

这一切都没问题吗？在大多数情况下是的，但并非总是如此。有些场景中，您确实希望立即执行析构函数代码（也许是关闭文件或数据库连接），而不考虑是否存在其他未决引用。Object Pascal RTL 库和其他第三方库中也存在这样的情况，即存在其他未决引用，调用析构函数实际上会释放这些引用（例如对象之间的父子关系）。有时可以使用弱引用来解决这个问题（将在后面介绍），但另一个选择是强制立即执行析构函数代码。

为了允许开发者强制执行对象析构函数中的代码（而不从内存中释放实际对象），基于 ARC 的编译器引入了 dispose 模式。如果您调用：

```
MyObject.DisposeOf;
```

它会强制执行析构函数代码，即使对象有未决引用。此时，对象会被置于特殊状态，因此在进一步的 dispose 操作或引用计数达到零且实际释放内存时，析构函数不会再次被调用。这种“已释放”状态（或“僵尸”状态）在代码中非常值得考虑，这就是为什么您可以使用 Disposed 属性查询对象状态的原因。

例如，如果您需要强制立即执行析构函数，可以按以下方式编写代码：

```
var MyObj: TMySimpleClass;
begin
  MyObj := TMySimpleClass.Create;
  try
    MyObj.DoSomething;
  finally
    MyObj.DisposeOf;
  end;
end;
```

现在问题变成了，这段代码在非 ARC 编译器下能否工作？在这些编译器中，对 DisposeOf 的调用被映射为对 Free 的调用，因此您基本上会得到相同的行为。

少数开发者曾询问，鉴于这段代码是等价的，是否可以将其映射到标准且常用的 Free 调用？在我看来，这将是一个糟糕的主意，因为使用 DisposeOf 不应成为 ARC 启用代码的标准做法。使用弱引用或围绕新概念重新组织内存管理，远比尝试一种通用的方法要好得多。考虑到 Free 在非 ARC Object Pascal 代码中非常常见，而将引用设置为 nil 应该是 ARC 下的常规做法，将这两个概念相互映射（而不是映射到释放）是确保最平滑过渡和最高兼容性的方法。

**注意** Disposed“标志”的实际存储，而不是一个额外字段，而是 ARC 下每个对象都有的 FRefCount 字段中的一位。由于第二位用于相关的销毁跟踪目的，引用计数的理论限制为 2^30，这几乎不能被视为真正的限制。

正如 Allen Bauer（RAD Studio R&D 首席科学家）在一次谈话中向我建议的那样，了解 Free 和 DisposeOf 区别的一种方法是考虑这两种操作在 ARC 下的意图（与经典 Delphi 编译器下发生的情况相反）。

- 使用 Free 时，意图是特定引用应简单地从实例“分离”。它不意味着任何类型的释放或内存释放。仅仅是该代码块不再需要该引用。通常这会在退出作用域时发生，但您可以通过显式调用 Free 来强制执行。
- 相比之下，DisposeOf 是程序员明确告诉实例需要“自行清理”的方式。DisposeOf 不一定意味着内存释放；它只是对实例进行显式“清理”（执行任何特定的析构函数代码）。实例仍依赖正常的引用计数语义来最终释放其使用的内存。

换句话说，在 ARC 下，Free 是“以实例引用为中心”的操作，而 DisposeOf 是“以实例为中心”的操作。Free 意味着：“我不关心实例会发生什么，我只是不再需要它。”DisposeOf 意味着：“我需要这个实例在内部自行清理，因为它可能持有需要释放的非内存资源”（如文件句柄、数据库句柄、套接字等）。

DisposeOf 的另一个用途是为复杂的引用循环显式触发适当的清理和释放。虽然使用弱引用（将在下一节中介绍）使事情更加清晰和明确，但可能存在需要显式触发或通知来“告诉”其他实例释放其引用的情况。

**注意** 关于混合使用指针和对象的说明。在传统的非 ARC Object Pascal 代码中，您可以将对象赋值给指针，重用对象变量用于不同的对象，然后稍后将指针重新赋值给对象变量。如果在 ARC 下做同样的事情，对象将不再存在：当对象的引用计数降至零时（因为指针不计为引用且不增加引用计数），该对象会被销毁。

## ARC 和非 ARC 编译器下对象创建和销毁摘要

我知道阅读最后几节可能会造成相当大的困惑。Object Pascal 在不同编译器上支持两种不同的内存模型，这当然使事情变得更加复杂，尽管在现实世界中，像组件所有权（在第 17 章中介绍）以及许多其他常见技术等场景有助于减轻开发者在 Object Pascal 应用程序中管理内存的工作。

为了帮助理解两种模型之间的差异，我认为将它们在表格中进行对比会很有帮助，如下所示。对于每个常见操作，我分别针对非 ARC 和 ARC 编译器解释其效果及任何差异。

| | 传统风格 | ARC 风格 |
|---|---|---|
| 调用 Create 构造函数 | 分配内存并执行初始化代码。当然，如果构造函数名称不同也是一样的，因为这其实不重要。 | 效果相同。请注意，当新创建的对象被赋值给变量（临时变量或声明的变量）时，初始引用计数会增加，而不是在构造函数本身中增加。 |
| 赋值给另一个变量或作为（标准）值参数传递 | 两个变量将简单地引用内存中的同一个对象。由您来避免内存泄漏和悬空引用。 | 同样是两个变量引用单个对象，但对象的引用计数也会增加。在变量作用域内，ARC 会保持它们存活，自动管理内存。 |
| 作为 const 或引用参数传递 | 在内存管理方面没有显著差异。 | 引用计数没有增加/减少，如果适用，这会使代码更高效。 |
| 调用 Destroy 析构函数 | 不应直接调用 Destroy。其效果是执行对象的终结代码并释放其内存。 | 在 ARC 场景中，Destroy 执行对象的终结代码，而内存释放是一个单独的操作。 |





| 方法 | 传统风格 | ARC 风格 |
|---|---|---|
| 调用 Free 方法 | 调用 Free 会调用对象的 Destroy 析构函数（除非对该对象的引用之前已设置为 nil）。 | 调用 Free 将对该对象的引用赋值为 nil。这会导致对象的引用计数减少。如果引用计数减少到零，对象将自动被销毁。 |
| 调用 dispose of 方法 | 与调用 Free 相同。 | 强制执行析构函数代码，而不删除对象或减少引用计数。 |
| 将引用赋值为 nil | 什么都不做，意味着对象不会以任何方式被销毁。 | 减少引用计数，可能会销毁对象。 |
| 调用 FreeAndNil 过程 | 既执行销毁对象（Free）的操作，也执行将引用设置为 nil 的操作（部分防止后续操作）。 | 与设置为 nil 或调用 Free 相同（在 ARC 下实际上是同一件事）。 |

## Weak References

Another very important concept for Automatic Reference Counting (ARC) is the role of weak references. One issue with reference counting models, is that if two objects refer to one another they form a circular reference, and their reference count will basically never get to zero. Weak references offer a mechanism to break these cycles, allowing you to define a reference that doesn't increase the reference count.

Suppose that two objects refer to each other using one of their fields, and an external variable refers to the first. The reference count of the first object will be 2 (the external variable, and the field of the second object): while the reference count of the second object is 1 (the field of the first object). Figure 13-2 depicts this scenario.

### Figure 13.2: References among objects can form cycles, something weak references account for.

![](img/47bdac4d840fa912ac17517f9e6c54fe_367_0.png)

Now, as the external variable goes out of scope, the two objects’ reference count remains 1, and they’ll remain in memory indefinitely. To solve this type of situation, you should break the circular references, something far from simple, given that you don’t know when to perform this operation (it should be performed when the last external reference goes out of scope, a fact of which the objects have no knowledge). The solution to this situation, and many similar scenarios, is to use a weak reference. As mentioned, a weak reference is a reference to an object that doesn’t increase its reference count. Technically you define a weak reference by applying the [weak] attribute to it.

> **注意** 属性是第 16 章中介绍的高级 Object Pascal 语言特性。简而言之，它们是一种向符号添加运行时信息的方法，以便外部代码可以确定如何处理它。

Given the previous scenario, if the reference from the second object back to the first one is weak, as the external variable goes out of scope, both objects will be destroyed.

### Figure 13.3: The references cycle in Figure 13.2, broken using a weak reference (dotted line).

![](img/47bdac4d840fa912ac17517f9e6c54fe_367_1.png)

Let’s look at this simple situation in code:

```
type
  TMyComplexClass = class;
  TMySimpleClass = class
    private
    [weak] FOwnedBy: TMyComplexClass;
  public
    constructor Create();
    destructor Destroy () override;
    procedure DoSomething( bRaise: Boolean = False);
  end;

  TMyComplexClass = class
  private
    fSimple: TMySimpleClass;
  public
    constructor Create();
    destructor Destroy () override;
    class procedure CreateOnly();
  end;
```

Here the constructor of the “complex” class creates an object of the other class:

```
constructor TMyComplexClass.Create;
begin
  inherited Create;
  fSimple := TMySimpleClass.Create;
  FSimple.FOwnedBy := self;
end;
```

Remember that the FOwnedBy field is a weak reference, so it doesn’t increase the reference count of the object it refers to, in this case the current object (self). Given this class structure, we can write:

```
class procedure TMyComplexClass.CreateOnly;
var
  MyComplex: TMyComplexClass;
begin
  MyComplex := TMyComplexClass.Create;
  MyComplex.fSimple.DoSomething;
end;
```

This will cause no memory leak, as long as the weak reference is properly used.

## Weak References Are Managed

A very important element of the ARC model is that weak references are managed. In other words, the system keeps a list of the weak references in memory, and when an object is destroyed it checks if there is a weak reference referring to it, and marks it accordingly. This means weak references have a runtime cost, but on the other hand doing the same cross checks manually in code would likely be even more expensive.

The good thing about having managed weak references, compared to traditional ones, is that you can check if a reference is still valid or not (meaning the object it is referring to has been destroyed). When you are using a weak reference, you shouldn’t test if it nil. What you can do is to assign the weak reference to a strong reference first (which introduces some checks behind the scenes), and then check the strong reference value. As an example, given the FOwnedBy weak reference above, you could write:

```
var
  TheOwner: TMyComplexClass; // strong reference alias
begin
  TheOwner := FOwnedBy;
  if TheOwner <> nil then
    TheOwner.ClassName; // safe to use
end;
```

## Checking for Cycles

If you are in doubt whether a given set of cross references among a few objects can cause a cycle, there is a little function that might help you figure out how your application behaves. This is a function of the system classes unit and it is called CheckForCycles:

```
procedure CheckForCycles(const Obj: TObject);
  const PostFoundCycles: TPostFoundCycleProc; overload;
procedure CheckForCycles(const Intf: IInterface;
  const PostFoundCycles: TPostFoundCycleProc; overload;
```

This is not a function you'd generally use in your final code, but only for testing purposes during development and debugging. The second parameter of the procedure is an anonymous method (see Chapter 14 for more information) receiving as parameter the object's class, its memory address, and a stack with the objects in the cycle. This is a rather basic example of its usage, based on the class described earlier after removing the weak reference (with the weak reference, there is no cycle, of course):

```
var
  MyComplex: TMyComplexClass;
begin
  MyComplex := TMyComplexClass.Create;
  MyComplex.FSimple.DoSomething;
  CheckForCycles(MyComplex,
  procedure (const ClassName: string; Reference: IntPtr;
    const Stack: TStack<IntPtr>)
  begin
    Log('Object ' + IntToHex(Reference, 8) +
      ' of class ' + ClassName + ' has a cycle');
  end;
```

We'll have another look at weak references when discussing components ownership in Chapter 17.

## The Unsafe Attribute

There are some very specific circumstances (for example, during the creation of an instance) in which a function might return an object with a reference count set to zero. In this case, in order to avoid the compiler deleting the object right away (before it has a chance to be assigned to a variable, which would increase its reference count to 1), we have to mark the object as “unsafe”.

The implication here is that its reference count has to be temporarily ignored, to make the code “safe”. This behavior is accomplished by using a new specific attribute, “[unsafe]”, a feature you should need only in very specific circumstances. This is the syntax:

```
var [Unsafe] Obj1: TObject;
[Result: Unsafe] function GetObject: TObject;
```

The use of this attribute can make sense when implementing construction patterns, like the factory pattern, in general purpose libraries.

There is, however, also a more general scope for the unsafe attribute and unsafe references under ARC compilers. With this attribute references behave basically as traditional non-reference-counted references of the Delphi world. No increase or decrease of the reference count happens when an unsafe reference is assigned an object or goes out of scope. No check for zero references is performed. Just like with a “good old” Delphi reference.

> **注意** 同样，混合使用 unsafe 和 ARC 引用可能会让你陷入一些棘手的场景，这或多或少就像在 Windows 编译器上混合使用接口和对象引用一样。

Does this mean developers should scrap ARC and go for the traditional model? To me this does make sense in some very specific scenarios, in which another memory management model is already in action. In general, ARC is a very powerful and complete model I recommend understanding and embracing, rather than fighting. Make sure you learn your options, and then make a decision, rather than taking a shortcut to the scenario you know from the past.

Consider also that Delphi’s RTL and FireMonkey libraries embrace and use ARC and weak references on mobile.





## 不安全指令

在 System 单元中，该属性被一个相应的指令不安全所替代，因为你无法在属性定义之前使用它（在同一单元中稍后定义）。

此功能的一个示例是 TObject 类的低级 InitInstance 类函数，用于为对象分配内存，其声明如下：

```
type
  Object = class
    public
      constructor Create;
      procedure Free;
      class function InitInstance(Instance: Pointer): TObject {$IFDEF AUTOREFCOUNT}unsafe{$ENDIF};
```

在 Object Pascal 运行时库中，不安全指令（如上述代码所示）的使用仅限于 System 单元。绝不应在其他地方使用。相反，[不安全] 属性在库和应用程序代码中有一定作用。

## 引用计数背后

虽然在大多数场景下，你只需将代码调整为使用引用计数，根据需要添加弱引用和不安全属性，但有些情况下，你必须以完全自定义的方式直接分配和管理对象的内存。

在类似场景中，对象在引用计数方面不会得到妥善管理，你可能最终得到一个需要保留在内存中但没有实际引用的对象。在这种情况下，你可以通过调用 TObject 类的两个公共虚方法来强制更改引用计数：

```
function __ObjAddRef: Integer; virtual;
function __ObjRelease: Integer; virtual;
```

> note 上述两个函数实现了 Delphi 中引用计数代码的核心，由编译器根据需要自动触发。当你将对象分配给新变量时，开销仅为对虚方法表中某个函数的单次调用，该函数随后递增对象自身的一个字段。这比替代实现（包括 Apple 当前针对 Objective-C 的 ARC 实现）要快得多。

使用这些方法的一个潜在场景是，当你有一块内存（可能由外部 API 函数调用分配），并希望将其视为或强制转换为对象类型时。

另一个示例取自 RTL，即当你使用指针复制对象数据时（代码中有 IFDEFS，此处为 ARC 版本）：

```
class function TInterlocked.CompareExchange(
  var Target: TObject; Value, Comparand: TObject): TObject;
begin
  if Value <> nil then
    Value.__ObjAddRef;
  Result := TObject(CompareExchange(
    Pointer(Target), Pointer(Value), Pointer(Comparand)));
  if (Value <> nil) and
    (Pointer(Result) <> Pointer(Comparand)) then
    Value.__ObjRelease;
end;
```

## ARC 下混合接口和类

我们在第 11 章中看到，将指向内存中单个对象的对象引用和接口引用混合使用是非常不推荐的，因为两种模式可能会相互干扰。事实上，当接口引用计数降为零时，对象会被释放，即使还有待处理的对象引用。

不过，这仅适用于非 ARC 编译器。在 ARC 下，对象引用和接口引用共享相同的引用计数机制，因此即使没有更多接口引用，对象引用也会保持计数活跃且正确。这使得在启用 ARC 的平台上使用 Object Pascal 中的接口更加容易。

## 跟踪和检查内存

我们在本章中了解了 Object Pascal 内存管理的基础。在大多数情况下，只需应用此处强调的规则，就足以保持程序稳定、避免过度内存使用，并基本上让你忘记内存管理。本章后面将介绍一些编写健壮应用程序的进一步最佳实践。

在本节中，我将重点介绍你可以用来跟踪内存使用情况、监控异常情况和查找内存泄漏的技术。这对开发者来说是重要知识，即使它不真正属于语言本身，而更多属于运行时支持。此外，内存管理器的实现取决于目标平台和操作系统，你甚至可以在 Object Pascal 应用程序中插入自定义内存管理器（尽管这并不常见）。

请注意，所有与跟踪内存状态、内存管理器和泄漏检测相关的讨论仅涉及堆内存。栈和全局内存的管理方式不同，你基本上无法干预，但这些也是很少引起任何问题的内存区域。

## 内存状态

如何跟踪堆内存状态？RTL 提供了几个方便的函数，GetMemoryManagerState 和 GetMemoryMap。虽然内存管理器状态指示各种大小的已分配块数量，但堆映射非常有用，因为它在系统级别描绘了应用程序的内存状态。你可以通过编写如下代码来检查每个内存块的实际状态：

```
for I := Low(AMemoryMap) to High(AMemoryMap) do
begin
  case AMemoryMap[I] of
    csUnallocated: ....
    csAllocated: ....
    csReserved: ....
    csSysAllocated: ....
    csSysReserved: ....
  end;
end;
```

## FastMM4

在 Windows 平台上，当前的 Object Pascal 内存管理器称为 FastMM4，主要由南非 Delphi 程序员 Pierre La Riche 作为开源项目开发。FastMM4 优化内存分配，加快速度并释放更多 RAM 以供后续使用。FastMM4 能够对有效内存清理、对已删除对象的不正确使用（包括基于接口对该数据的访问）、内存覆盖和缓冲区溢出进行广泛的内存检查。它还可以对剩余对象提供一些反馈，帮助你跟踪内存泄漏。

实际上，FastMM4 的一些更高级功能仅在库的完整版本中可用（在“完整 FastMM4 中的缓冲区溢出”部分中介绍），而不在标准 RTL 包含的版本中。这就是为什么如果你想要完整版本的功能，必须从以下网址下载其完整源代码：http://fastmm.sourceforge.net

> note 如果你下载了 FastMM4 的完整版本（即使你使用的是 RTL 中已有的版本），也应该考虑向作者捐款，他投入了大量时间构建了这款出色的软件。

## 跟踪泄漏和其他全局设置

FastMM4 的 RTL 版本可以使用 system 单元中的全局设置进行调整。请注意，虽然相关的全局声明在 System 单元中，但实际的内存管理器是在 getmem.inc RTL 源代码文件中实现的。同样，这默认仅对 Windows 应用程序生效，而不适用于使用其平台原生内存管理器的其他操作系统。

更易于使用的设置是 ReportMemoryLeaksOnShutdown 全局变量，它允许你轻松跟踪内存泄漏。你需要在程序执行开始时将其打开，当程序终止时，它会告诉你你的代码（或你正在使用的任何库）中是否存在内存泄漏。

> note 内存管理器的更高级设置包括用于多线程分配的 NeverSleepOnMMThreadContention 全局变量；函数 GetMinimumBlockAlignment 和 SetMinimumBlockAlignment，它们可以以使用更多内存为代价加快某些 SSE 操作；以及通过调用全局过程 RegisterExpectedMemoryLeak 注册预期内存泄漏的功能。

为了演示标准内存泄漏报告和注册，我编写了简单的 LeakTest 应用程序项目。它有一个带有 onclick 事件处理程序的按钮，（糟糕地）编写如下：

```
var
  p: Pointer;
begin
  GetMem (p, 100); // leak!
end;
```

这段代码分配了 100 字节，这些字节丢失了……或者说泄漏了。如果你在 IDE 运行时运行 LeakTest 程序并按一次第一个按钮，当你关闭程序时，你会收到类似图 13.4 中所示的消息。




图 13.4: 程序终止时 Windows 上内存管理器报告的内存泄漏

![](img/47bdac4d840fa912ac17517f9e6c54fe_375_0.png)

程序的另一个“泄漏”是由创建并留在内存中的 TButton 引起的，但由于该对象包含许多子元素，泄漏报告变得更加复杂。不过，我们确实对泄漏本身有一些有限的信息。

程序还为一个永远不会被释放的全局指针分配了一些内存，但通过将此潜在泄漏注册为预期泄漏，它将不会被报告：

```
procedure TFormLeakTest.FormCreate(Sender: TObject);
begin
  GetMem (GlobalPointer, 200);
  RegisterExpectedMemoryLeak(GlobalPointer);
end;
```

同样，此基本泄漏报告默认仅在 Windows 平台上可用，FastMM4 实际上在该平台上默认使用。

## 完整 FastMM4 中的缓冲区溢出

这是一个相当高级的主题，且特定于 Windows 平台，因此我建议只有最有经验的开发人员阅读本节。

如果你想对泄漏报告有更多控制（例如启用基于文件的日志记录），微调分配策略并使用 FastMM4 提供的内存检查，则需要下载完整版。它由 FastMM4.pas 文件加上配置文件 FastMM4Options.inc 组成。

你需要编辑的正是后一个文件，只需对大量指令进行注释和取消注释，即可微调设置。按照惯例，这是通过在 $DEFINE 语句前加上句点来完成的，将其变成普通注释，如下面两行中来自包含文件的第一行所示：

```
{$DEFINE Align16Bytes} // comment
{$DEFINE USECustomFixedSizeMoveRoutines} // active setting
```

在此演示中，我已打开以下相关设置，在此列出以让你了解可用定义的类型：

```
{$DEFINE FullDebugMode}
{$DEFINE LogErrorsToFile}
{$DEFINE EnableMemoryLeakReporting}
{$DEFINE HideExpectedLeaksRegisteredByPointer}
{$DEFINE RequireDebuggerPresenceForLeakReporting}
```

测试程序（位于 FastMMCode 文件夹中，该文件夹还包含我使用的 FastMM4 版本的完整源代码，供你方便使用）在项目源代码文件中激活自定义版本的内存管理器，方法是将其设置为第一个程序单元：

```
program FastMMCode;
uses
  FastMM4 in 'FastMM4.pas',
  Forms,
  FastMMForm in 'FastMMForm.pas'; {Form1}
```

你还需要 FastMM_FullDebugMode.dll 文件的本地副本才能使其工作。此演示程序通过获取比本地缓冲区能容纳的更多文本来导致缓冲区溢出，因为 Length(Caption) 大于提供的 5 个字符：

```
procedure TForm1.Button2Click(Sender: TObject);
var
  pch1: PChar;
begin
  GetMem (pch1, 5);
  GetWindowText(Handle, pch1, Length(Caption));
  ShowMessage (pch1);
  FreeMem (pch1);
end;
```

内存管理器在每个内存块的开头和结尾分配带有特殊值的额外字节，并在释放每个内存块时检查这些值。这就是为什么你在 FreeMem 调用时会收到错误。当你按下按钮（在调试器中）时，你会看到一条非常长的错误消息，该消息也会记录到文件中：

```
FastMMCode_MemoryManager_EventLog.txt
```

这是溢出错误的输出，包含分配和释放操作时的堆栈跟踪，以及当前堆栈跟踪和（大部分省略的）内存转储：

```
FastMM has detected an error during a FreeMem operation. The block footer has been corrupted.
The block size is: 5

Stack trace of when this block was allocated (return addresses):
40305E [System][System.@GetMem]
44091A [Controls][Controls.TControl.Click]
44431B [Controls][Controls.TWinControl.WndProc]
420959 [StdCtrls][StdCtrls.TButtonControl.WndProc]
44446C [Controls][Controls.DoControlMsg]
444492 [Controls][Controls.TCustomForm.WndProc]
453A88 [Controls][Controls.TCustomForm.WndProc]
4434A3 [Controls][Controls.TWinControl.MainWndProc]
41F31A [Classes][Classes.TWndProc]
76281A10 [GetMessageW]

The block is currently used for an object of class: Unknown

The allocation number is: 381

Stack trace of when the block was previously freed (return addresses):
40307A [System][System.@FreeMem]
420D8A [StdCtrls][StdCtrls.TButton.CreateWnd]
443863 [Controls][Controls.TWinControl.UpdateShowing]
44392B [Controls][Controls.TWinControl.updateControlState]
44431B [Controls][Controls.TWinControl.WndProc]
45498A [Forms][Forms.TCustomForm.WndProc]
44009F [Controls][Controls.TControl.Perform]
454008 [Controls][Controls.TControl.SetVisible]
457770 [Controls][Controls.TControl]
76743833 [BaseThreadInitThunk]

The current stack trace leading to this error (return addresses):
40307A [System][System.@FreeMem]
44091A [Controls][Controls.TControl.Click]
44431B [Controls][Controls.TWinControl.WndProc]
420959 [StdCtrls][StdCtrls.TButtonControl.WndProc]
44446C [Controls][Controls.DoControlMsg]
444492 [Controls][Controls.TCustomForm.WndProc]
453A88 [Controls][Controls.TCustomForm.WndProc]
4434A3 [Controls][Controls.TWinControl.MainWndProc]
41F31A [Classes][Classes.StdWndProc]
76281A10 [GetMessageW]

Current memory dump of 256 bytes starting at pointer address 133DEF:
46 61 73 74 40 4D 43 6F 64 64 64 [... omitted...]
```

虽然这并非极其明显，但它应该提供足够的信息来帮助你开始追踪错误。请注意，如果没有内存管理器中的这些设置，你基本上看不到任何错误，程序会继续运行……尽管如果缓冲区溢出影响到存储其他内容的内存区域，你可能会遇到随机错误。届时，你可能会遇到一些奇怪且非常难以追踪的错误。例如，我曾见过对象数据初始部分（存储类引用的位置）被部分覆盖。通过这种内存损坏，类变得未定义，对其任何虚函数的调用都会导致严重崩溃……这与程序完全不同区域的内存写入操作很难关联起来。

## Windows 以外平台上的内存管理

考虑到 Object Pascal ARC 启用编译器的内存管理工作方式，值得考虑一些选项来确保一切受控。在继续之前，需要注意的是，在非 Windows 平台上，Delphi 不使用 FastMM4 内存管理器，因此将 ReportMemoryLeaksOnShutdown 全局标志设置为在程序关闭时检查内存泄漏是无用的。还有另一个原因，即在移动设备上通常没有关闭应用程序的方法，因为应用程序会保留在内存中，直到被用户或操作系统强制删除。

在 OS X、iOS 和 Android 平台上，Object Pascal RTL 直接调用原生 libc 库的 malloc 和 free 函数。监控此平台内存使用情况的一种方法是依赖外部平台工具。例如，在 iOS（和 OS X）上，你可以使用 Apple 的 Instruments 工具，这是一个完整的跟踪系统，用于监控在物理设备上运行的应用程序的所有方面。

注意：你可以在 http://www.danielmagin.de/blog/index.php/2013/03/apple-instruments-and-delphi-for-ios-movie/ 上找到 Daniel Magin 和 Daniel Wolf 制作的关于此工具的非常详细的视频，该视频从 Delphi 角度进行了介绍。

## 跟踪每类分配

最后，有一种针对特定类而非整体内存管理的 Object Pascal 特定跟踪方法。事实上，对象的内存分配是通过调用 NewInstance 虚类方法进行的，而清理则由 FreeInstance 虚方法完成。这些是你可以在特定类中重写的虚方法，以自定义特定的内存分配策略。

优点是你可以这样做，而不管构造函数（你可以有多个）和析构函数，从而清楚地将内存跟踪代码与标准对象初始化和终结代码分开。




虽然这是一个相当极端的边缘情况（可能只值得为某些大型内存结构这样做），你可以重写这些方法来统计给定类中创建和销毁的对象数量，计算活动实例的数量，并在最后检查计数是否按预期归零。

## 编写健壮的应用程序

在本章以及本节中许多前面的章节里，我介绍了不少专注于编写健壮应用程序以及正确管理内存分配和释放的技术。

在专注于内存管理的这一章的最后一节中，我决定列出一些稍微更高级的主题，以补充之前的内容。即使使用 try-finally 块和调用析构函数已经介绍过，这里强调的场景稍微复杂一些，涉及多个语言特性的共同使用。

这并不真正是一个高级章节，而是所有 Object Pascal 开发者都应该真正掌握的内容，以便能够编写健壮的应用程序。只有关于指针和对象引用的最后一小节在范围上肯定更高级，因为它深入探讨了对象和类引用的内部内存结构。

## 构造函数、析构函数和异常

构造函数和析构函数常常是应用程序中问题的根源。虚构造函数必须始终先调用其基类构造函数。析构函数则通常应该最后调用其继承的析构函数。

> 注意 为了遵循良好的编码实践，你通常应该在 Object Pascal 代码的每个构造函数中添加对基类构造函数的调用，即使这不是强制性的，且额外的调用可能是无用的（例如调用 TObject.Create 时）。

在本节中，我想具体关注在以下经典场景中构造函数失败时会发生什么：

```
myObj := TMyClass.Create;
try
  myObj.DoSomething;
finally
  myObj.Free;
end;
```

如果对象已创建并赋值给 myObj 变量，finally 块会负责销毁它。但如果 Create 调用引发异常，则不会进入 try-finally 块（*这是正确的*）。当构造函数引发异常时，对应的析构函数代码会在可能未完全初始化的对象上*自动执行*。例如，如果构造函数创建了两个子对象，则需要调用匹配的析构函数来清除它们。但是，如果在析构函数中假设对象已完全初始化，这可能会导致潜在问题。

理论上这并不简单，所以让我们看一个代码中的实际演示。SafeDestructor 应用程序项目包含一个带有构造函数和析构函数的类，通常是正确的……除非构造函数本身失败：

```
type
  TUnsafeDestructor = class
    private
      alist: TList;
    public
      constructor Create (positiveNumber: Integer);
      destructor Destroy; override;
  end;

constructor TUnsafeDestructor.Create(positiveNumber: Integer);
begin
  inherited Create;

  if positiveNumber <= 0 then
    raise Exception.Create ('Not a positive number');

  alist := TList.Create;
end;

destructor TUnsafeDestructor.Destroy;
begin
  alist.Clear;
  alist.Free;
  inherited;
end;
```

问题是，在对象已完全创建的情况下，析构函数工作正常，但如果在 alist 字段仍设置为 nil 时执行它，Clear 调用将引发“访问违例”异常。

编写相同代码的安全方式如下：

```
destructor TUnsafeDestructor.Destroy;
begin
  if assigned (alist) then
    alist.Clear;
  alist.Free;
  inherited;
end;
```

再说一遍，这个故事的寓意是：永远不要在析构函数中理所当然地认为对应的构造函数已完全初始化了对象。你可以对任何其他方法做此假设，但不能对析构函数这样做。

## 嵌套的 Finally 块

Finally 块可能是使程序安全的最重要、最常见的技术。我不认为这是一个高级话题，但你是否到处都使用 finally 呢？你是否在边界情况下（例如嵌套操作）正确使用了它，或者你是否将多个最终化操作合并到一个 finally 块中？以下是一个远非完美的代码示例：

```
procedure TForm1.btnTryFClick(Sender: TObject);
var
  a1, a2: TClass;
begin
  a1 := TClass.Create;
  a2 := TClass.Create;
  try
    a1.whatever := 'one';
    a2.whatever := 'two';
  finally
    a2.Free;
    a1.Free;
  end;
end;
```

以下是相同代码的更安全版本（同样来自 SafeCode 应用程序项目）：

```
procedure TForm1.btnTryFClick(Sender: TObject);
var
  a1, a2: TClass;
begin
  a1 := TClass.Create;
  try
    a2 := TClass.Create;
    try
      a1.whatever := 'one';
      a2.whatever := 'two';
    finally
      a2.Free;
    end;
  finally
    a1.Free;
  end;
end;
```

## 动态类型检查

类型之间的动态转换操作，尤其是类类型之间的转换，是另一个可能的陷阱来源。特别是如果你不使用 `is` 和 `as` 运算符而只是进行_硬_转换。事实上，每个直接类型转换都是潜在的错误来源（除非它紧跟在 `is` 检查之后）。

从对象到指针、到和从类引用、从对象到接口、到和从字符串的类型转换可能非常危险，但在某些特殊情况下难以避免。例如，你可能希望将对象引用保存在组件的 `Tag` 属性中。另一种情况是，当你将对象保存在指针列表中，即老式的 `TList`（而不是下一章将介绍的类型安全泛型列表）时。这是一个相当愚蠢的示例：

```
procedure TForm1.btnCastClick(Sender: TObject);
var
  list: TList;
begin
  list := TList.Create;
  try
    list.Add(Pointer(Sender));
    list.Add(Pointer(23422));
    // direct cast
    TButton(list[0]).Caption := 'ouch';
    TButton(list[1]).Caption := 'ouch';
  finally
    list.Free;
  end;
end;
```

运行此代码通常会导致访问违例。

> 注意 我写了_通常_，因为当你随机访问内存时，你永远不知道实际效果。有时程序只是覆盖内存而不会立即导致错误……但你以后会很难弄清楚为什么其他数据被损坏了。

你应尽可能避免类似情况，但如果你别无选择，可以做什么来修复此代码呢？自然的方法是使用 `as` 安全转换或 `is` 类型检查，如以下代码片段所示：

```
// as cast
(TObject(list[0] as TButton).Caption := 'ouch';
(TObject(list[1] as TButton).Caption := 'ouch';
// is cast
if TObject(list[0]) is TButton then
  TButton(list[0]).Caption := 'ouch';
if TObject(list[1]) is TButton then
  TButton(list[1]).Caption := 'ouch';
```

然而，这*不是*解决方案，你将继续遇到*访问违例*。问题是，`is` 和 `as` 最终都会调用 `TObject.InheritsFrom`，这是一个对数字执行的困难操作！

解决方案？真正的解决方案是从一开始就避免类似情况（那种代码老实说几乎没有意义），使用 `TObjectList` 或其他安全技术（同样，关于泛型容器类请参见下一章）。如果你真的在进行低级黑客操作并喜欢*玩弄指针*，你可以尝试弄清楚给定的“数值”究竟是不是对象的引用。不过，这并非一件平凡的操作。这里有一个有趣的方面，我借此作为这个演示的借口，向你解释对象的内部结构……以及类引用的内部结构。

## 这个指针是对象引用吗？

*本节解释了对象和类引用的内部结构，并远远超出了本书大部分内容的讨论层次。尽管如此，它仍能为更专业的读者提供一些有趣的见解，因此我决定保留我过去为一篇关于内存管理的高级论文编写的这些材料。另请注意，下面的特定实现在内存检查方面确实是 Windows 特定的。*

有时你会碰到一些指针。指针只是指向某些数据物理内存位置的数值。这些指针实际上可能是对象的引用，你通常知道何时是引用并将其作为对象使用。但每次进行低级转换时，你都真的处于搞砸整个程序的边缘。有一些技术可以使这种指针管理稍微安全一些，即使不能 100% 保证。

在使用指针之前，你可能想考虑的起点是它是否真的是一个合法的指针。`Assigned` 函数只检查指针是否不是 `nil`，在这种情况下这没有帮助。然而，Object Pascal RTL 中鲜为人知的 `FindHInstance` 函数（在 `System` 单元中，仅在 Windows 平台可用）返回包含作为参数传递的对象的堆块基地址，或者如果指针引用无效页面则返回零（防止相当罕见但极难追踪的内存页错误）。如果你几乎随机取一个数字，它很可能不会引用有效的内存页。

这是一个很好的起点，但我们可以做得更好，因为如果该值是字符串引用或任何其他有效指针而不是对象引用，这将无济于事。那么，你如何知道一个指针是否实际上是对象的引用呢？我提出了以下经验测试。对象的前 4 个字节是指向其类的指针。如果你



考虑类引用的内部数据结构，它在 vmtSelfPtr 位置有一个指向自身的指针。这在图 13-5 中大致描绘。

![](img/47bdac4d840fa912ac17517f9e6c54fe_384_0.png)

换句话说，通过解引用类引用指针向前 vmtSelfPtr 字节处的内存位置的值（这是一个负偏移，位于内存较低位置），你应该再次得到相同的类引用指针。此外，在类引用的内部数据结构中，你可以访问实例大小信息（位于 vmtInstanceSize 位置），并查看其中是否有一个合理的数字。以下是实际代码：

```pascal
function IsPointerToObject (Address: Pointer): Boolean;
var
  classPointer, vmtPointer: PChar;
  instsize: Integer;
begin
  Result := False;
  if (FindInstance (Address) > 0) then
  begin
    vmtPointer := PChar(Address);
    classPointer := vmtPointer + vmtSelfPtr;
    if Assigned (vmtPointer) and
      (FindInstance (vmtPointer) > 0) then
    begin
      instsize := (PInteger(
        vmtPointer + vmtInstanceSize)^);
      // check self pointer and "reasonable" instance size
      // pointer(pointer(classPointer)^) =
      // pointer(vmtPointer)) and
      (instsize > 0) and (instsize < 10000) then
      Result := True;
    end;
  end;
end;
```

有了这个函数，在之前的 safecode 应用程序项目中，我们可以在进行安全类型转换之前添加指针到对象的检查：

```pascal
if IsPointerToObject (list[0]) then
(TObject(list[0]) as TButton).Caption := 'ouch';
if IsPointerToObject(list[1]) then
(TObject(list[1]) as TButton).Caption := 'ouch';
```

同样的想法也可以直接应用于类引用，也用于在它们之间实现安全类型转换。同样，最好是通过编写更安全、更整洁的代码来首先避免类似问题，但如果无法避免，这个函数可能会派上用场。无论如何，本节应该已经解释了一些这些系统数据结构的内部工作原理。

# 第三部分：高级特性

现在我们已经深入探讨了语言基础和面向对象编程范式，是时候发现 Object Pascal 语言的一些最新和更高级的特性了。泛型、匿名方法和反射为使用新范式开发代码打开了大门，这些范式以重要方式扩展了面向对象编程。

事实上，这些更高级的语言特性让开发者能够采用新的编码方式，提供更多的类型和代码抽象，并允许使用反射发挥其全部潜力，采取更动态的编码方法。

本节的最后部分将通过概述核心运行时库元素来扩展这些语言特性，这些元素对 Object Pascal 开发模型至关重要，以至于语言与库之间的区别变得相当模糊。例如，我们将检查 TObject 类，如前面所见，它是你编写的所有类的基类：其角色过于重要，不能局限于库实现细节。

## 第三部分的章节

- 第 14 章：泛型
- 第 15 章：匿名方法
- 第 16 章：反射和特性
- 第 17 章：TObject 类
- 第 18 章：运行时库

## 第 14 章：泛型

Object Pascal 提供的强类型检查有助于提高代码的正确性，这是我在本书中反复强调的一个主题。然而，强类型检查也可能成为一种麻烦，因为你可能希望编写一个能够作用于不同数据类型的过程或类。Object Pascal 语言（类似 C# 和 Java 等语言也提供）的一项名为泛型的特性解决了这个问题。

泛型或模板类的概念源自 C++ 语言。以下是我 1994 年在一本关于 C++ 的书中写的内容：

> 你可以声明一个类而不指定一个或多个数据成员的类型：此操作可以推迟到实际声明该类的对象时再进行。同样，你可以定义一个函数而不指定其一个或多个参数的类型，直到调用该函数时。

**注** 本文摘录的书是《Borland C++ 4.0 面向对象编程》，由我与 Steve Tendon 在 90 年代初编写。

本章深入探讨该主题，从基础入手，同时也涵盖一些高级使用场景，甚至说明泛型如何应用于标准可视化编程。

### 泛型键值对

作为泛型类的第一个示例，我实现了一个键值对数据结构。下面的第一个代码片段展示了以传统方式编写的数据结构，使用对象来保存值：

```pascal
type
  TKeyValue = class
  private
    FKey: string;
    FValue: TObject;
  procedure SetKey(const Value: string);
  procedure SetValue(const Value: TObject);
  public
    property Key: string read FKey write SetKey;
    property Value: TObject read FValue write SetValue;
  end;
```

要使用此类，你可以创建一个对象，设置其键和值，并使用它，如下面 keyvalueClassic 应用程序项目主窗体的各种方法片段所示：

```pascal
// FormCreate
kv := TKeyValue.Create;
// Button1Click
kv.Key := 'mykey';
kv.Value := Sender;
// Button2Click
kv.Value := Self; // the form
// Button3Click
ShowMessage('Key = ' + kv.Key + ', ' + kv.Value.ClassName + '!');
```

如果你需要一个类似的类，但保存的是 Integer 而不是对象，该怎么办？要么进行非常不自然（且危险）的类型转换，要么创建一个新的独立类来保存带有数值的字符串键。虽然复制粘贴原始类听起来像是一个解决方案，但你最终会得到两个非常相似的代码副本，这违背了良好的编程原则……而且你将不得不两次、三次或二十次地更新新功能或修复相同的错误。

泛型使得可以为值使用更广泛的定义，编写一个单一的泛型类。一旦实例化键值泛型类，它就成为一个特定的类，与给定的数据类型绑定。因此，你最终仍然会有两个、三个或二十个类编译到你的应用程序中，但你为它们所有一个单一的源代码定义，仍然依赖于正确的字符串类型检查且没有运行时开销。但我为时过早了：让我们从定义泛型类所使用的语法开始：

```pascal
type
  TKeyValue<T> = class
  private
    FKey: string;
    FValue: T;
  procedure SetKey(const Value: string);
  procedure SetValue(const Value: T);
  public
    property Key: string read FKey write SetKey;
    property Value: T read FValue write SetValue;
  end;
```

在此类定义中，有一个未指定的类型，按照惯例，放置在尖括号内。符号 T 按照惯例经常被使用，但就编译器而言，你可以使用任何你喜欢的符号。当泛型类只使用一个参数化类型时，泛型地使用 T 使代码更易读；如果类需要多个参数化类型，通常根据其实际角色来命名它们，而不是使用一系列字母（T, u, v），就像 C++ 早期发生的情况一样。

**注** 自 C++ 语言在 90 年代初引入模板以来，“T”一直是泛型类型的标准名称或占位符。取决于作者，“T”代表“Type”或“Template type”。

泛型 TKeyValue<T> 类使用未指定的类型作为其两个字段之一、属性值和设置器方法参数的类型。方法的定照常进行，但请注意，无论它们是否与泛型类型有关，其定义都包含类的完整名称，包括泛型类型：

```pascal
procedure TKeyValue<T>.SetKey(const Value: string);
begin
  FKey := Value;
end;

procedure TKeyValue<T>.SetValue(const Value: T);
begin
  FValue := Value;
end;
```

要使用该类，你需要完全限定它，提供泛型类型的实际类型。例如，你现在可以通过编写以下内容来声明一个以按钮作为值的键值对象：

```pascal
kv: TKeyValue<TButton>;
```





创建实例时也需要使用全名，因为这是实际的类型名称（而泛型、未实例化的类型名称更像是一种类型构造机制）。

为键值对的值使用特定类型可以使代码更加健壮，因为现在你只能向键值对添加 TButton（或派生）对象，并可以使用提取对象的各种方法。以下是 keyValueGeneric 应用程序主窗体的一些代码片段：

```
// FormCreate
kv := TKeyValue<TButton>.Create;

// Button1Click
kv.Key := 'myKey';
kv.Value := Sender as TButton;

// Button2Click
kv.Value := Sender as TButton; // was "Self"

// Button3Click
ShowMessage ('[' + kv.Key + ', ' + kv.Value.Name + ']');
```

在之前版本的代码中，分配泛型对象时我们可以添加按钮或窗体，而现在只能使用对象，这是编译器强制执行的规则。同样，输出中不再使用泛型的 kv.Value.ClassName，而是可以使用组件的 Name，或 TButton 类的任何其他属性。

当然，我们也可以通过使用对象类型声明键值对来模仿原始程序，例如：

```
kvo: TKeyValue<TObject>;
```

在这个泛型键值对类的版本中，我们可以将任何对象作为值添加。但是，除非将提取的对象转换为更具体的类型，否则我们无法对其进行太多操作。为了取得良好的平衡，你可能希望在特定按钮和任何对象之间选择一个折中方案，要求值必须是一个组件：

```
kvc: TKeyValue<TComponent>;
```

你可以在同一个 keyValueGeneric 应用程序项目中查看相应的代码片段。最后，我们还可以创建一个不存储对象值，而是存储普通整数的泛型键值对类实例：

```
var
  kvi: TKeyValue<Integer>;
begin
  kvi := TKeyValue<Integer>.Create;
  kvi.Key := 'object';
  kvi.Value := 100;
  kvi.Value := Left;
  ShowMessage ('[' + kvi.Key + ', ' +
IntToStr (kvi.Value) + '}');
finally
kvi.Free;
end;
```

## 泛型的类型规则

当你声明泛型类型的实例时，该类型会获得一个特定版本，编译器会在所有后续操作中强制执行。因此，如果你有一个如下的泛型类：

```
type
TSimpleGeneric<T> = class
Value: T;
end;
```

当你用给定类型声明特定对象时，不能将不同类型赋值给值字段。给定以下两个对象，下面的一些赋值（属于 TypeCompRules 应用程序项目的一部分）是不正确的：

```
var
s1: TSimpleGeneric<string>;
sg2: TSimpleGeneric<Integer>;
begin
sg1 := TSimpleGeneric<string>.Create;
sg2 := TSimpleGeneric<Integer>.Create;
sg1.Value := 'foo';
sg1.Value := 10; // Error
// E2010 Incompatible types: 'string' and 'Integer'
// E2010 Incompatible types: 'string' and 'Integer'
sg2.Value := 'foo'; // Error
// E2010 Incompatible types: 'Integer' and 'string'
sg2.Value := 10;
```

一旦在泛型声明中定义了特定类型，编译器就会强制执行，这正是你从像 Object Pascal 这样的强类型语言中所期望的。对泛型对象整体也进行类型检查。当你为对象指定泛型参数时，不能将其赋值为基于不同且不兼容的类型实例的类似泛型类型。如果这看起来令人困惑，一个示例应该能帮助澄清：

```
sg1 := TSimpleGeneric<Integer>.Create; // Error
// E2010 Incompatible types:
// 'TSimpleGeneric<System.string>'
// and 'TSimpleGeneric<System.Integer>'
```

正如我们将在“泛型类型兼容性规则”部分中看到的，在这种情况下，类型兼容性规则是基于结构而非类型名称。一旦声明了泛型类型，就不能将其赋值为不同且不兼容的类型。

## Object Pascal 中的泛型

在前面的示例中，我们已经了解了如何在 Object Pascal 中定义和使用泛型类。我决定先用示例介绍这一功能，再深入探讨技术细节，这些细节既相当复杂又非常重要。在从语言角度介绍完泛型后，我们将回到更多示例，包括泛型容器类的使用和定义，这是该语言中这种技术的主要用途之一。

我们已经看到，在定义类时，可以在尖括号中添加一个额外的“参数”，用于占位稍后提供的类型：

```
type
  MyClass<T> = class
    ...
  end;
```

泛型类型可以用作字段的类型（就像我在前面示例中所做的那样）、属性的类型、函数参数或返回值的类型，等等。请注意，并非必须为局部字段（或数组）使用该类型，因为有些情况下泛型类型仅用作结果或参数，或者根本不用于类的声明，而仅用于其某些方法的定义中。

这种扩展或泛型类型声明形式不仅适用于类，也适用于记录（正如我在第 5 章中介绍的，记录也可以有方法、属性和重载运算符）。泛型类也可以有多个参数化类型，如下面的示例所示，你可以为方法指定不同类型的输入参数和返回值：

```
type
  TPWGeneric<TInput,TReturn> = class
    public
      function AnyFunction (Value: TInput): TReturn;
    end;
```

Object Pascal 中泛型的实现，与其他静态语言一样，不基于运行时支持。它由编译器和链接器处理，几乎不留给运行时机制。与在运行时绑定的虚函数调用不同，泛型类方法为每个实例化的泛型类型生成一次，并且是在编译时生成的！我们将看到这种方法的可能缺点，但从积极的一面来看，这意味着泛型类与普通类一样高效，甚至更高效，因为运行时检查的需求减少了。不过，在探讨一些内部机制之前，让我先关注一些非常重要的规则，这些规则打破了传统 Pascal 语言的类型兼容性规则。

## 泛型类型兼容性规则

在传统 Pascal 和 Object Pascal 中，核心类型兼容性规则基于类型名称等价。换句话说，只有当两个变量的类型名称相同时，它们才是类型兼容的，无论它们实际引用的数据结构如何。

这是静态数组类型不兼容的经典示例（属于 TypeCompatRules 应用程序项目的一部分）：

```
type
  TArrayof10 = array [1..10] of Integer;
procedure TForm30.Button1Click(Sender: TObject);
var
  array1: TArrayof10;
  array2: TArrayof10;
  array3: array [1..10] of Integer;
begin
  array1 := array2;
  array2 := array3; // Error
  // E2010 Incompatible types: 'TArrayof10' and 'Array'
  array3 := array4;
  array4 := array1; // Error
  // E2010 Incompatible types: 'Array' and 'TArrayof10'
end;
```

如上面的代码所示，所有四个数组在结构上都是相同的。但是，编译器只允许你赋值给类型兼容的数组，要么是因为它们的类型具有相同的显式名称（如 TArrayof10），要么是因为它们具有相同的隐式（或编译器生成的）类型名称，就像在单个语句中声明的两个数组一样。

这种类型兼容性规则的例外情况非常有限，例如与派生类相关的情况。规则的另一个例外，也是一个重要的例外，是泛型类型的类型兼容性，这可能也被编译器内部用来确定何时从泛型类型生成新类型及其所有方法。

新规则指出，当泛型类型共享相同的泛型类定义和实例类型时，它们是兼容的，无论与此定义关联的类型名称是什么。换句话说，泛型类型实例的全名是泛型类型和实例类型的组合。

在下面的示例中，四个变量都是类型兼容的：

```
type
  TGenericArray<T> = class
    anArray: array [1..10] of T;
  end;

TIntGenericArray = TGenericArray<Integer>;

procedure TForm30.Button2Click(Sender: TObject);
var
  array1: TIntGenericArray;
  array2: TIntGenericArray;
  array3, array4: TGenericArray<Integer>;
begin
  array1 := TIntGenericArray.Create;
  array2 := array1;
  array3 := array2;
  array4 := array3;
  array1 := array4;
end;
```

## 标准类的泛型方法

虽然使用泛型类型来定义类可能是最常见的场景，但泛型类型也可以用于非泛型类。换句话说，普通类可以拥有泛型方法。在这种情况下，你不仅在创建类实例时不为泛型占位符指定特定类型，在调用方法时也不指定。以下是来自 GenericMethod 应用程序项目的带有泛型方法的示例类：

```
type
  TGenericFunction = class
  public
    function withParam <T> (t1: T): string;
  end;
```

> 注意 当我最初编写这段代码时，可能是怀念我 C++ 时代的日子，我将参数写为 (t: T)。不用说，在像 Object Pascal 这样不区分大小写的语言中，这不是个好主意。编译器实际上会允许这样做，但每次你引用泛型类型 T 时都会报错。





在类似的类方法中你能做的事情不多（至少除非你使用约束，本章后面会介绍），所以我编写了一些代码，使用了特殊的泛型类型函数（同样在后面介绍）以及一个将类型转换为字符串的特殊函数，这里不再赘述：

```
function TGenericFunction.WithParam<T>(t1: T): string;
begin
  Result := GetTypeName (TypeInfo (T));
end;
```

如你所见，这个方法甚至不使用作为参数传递的实际值，只获取一些类型信息。同样，完全不知道T1的类型使得在代码中使用它变得相当复杂。

你可以按如下方式调用这个“全局泛型函数”的各种版本：

```
var
  gf: TGenericFunction;
begin
  gf := TGenericFunction.Create;
  try
    Show (gf.WithParam<string>('foo'));
    Show (gf.WithParam<Integer> (122));
    Show (gf.WithParam('hello'));
    Show (gf.WithParam (122));
    Show (gf.WithParam(Button1));
    Show (gf.WithParam<TObject>(Button1));
  finally
    gf.Free;
  end;
```

上述所有调用都是正确的，因为在这些调用中参数化类型可以是隐式的。请注意，显示的是泛型类型（按指定或推断），而不是参数的实际类型，这解释了以下输出：

```
string
Integer
string
ShortInt
TButton
TObject
```

如果不带尖括号中的类型调用该方法，实际类型会从参数的类型推断出来。如果带类型和参数调用该方法，参数的类型必须与泛型类型声明匹配。因此，下面三行代码无法编译：

```
Show (gf.WithParam<Integer>('foo'));
Show (gf.WithParam<string> (122));
Show (gf.WithParam<TButton>(self));
```

## 泛型类型实例化

*请注意，这是一个较为高级的章节，重点介绍泛型的一些内部机制及其潜在优化。适合第二次阅读，如果你是第一次接触泛型，则不建议阅读。*

除了一些优化之外，每次实例化泛型类型时（无论是在方法中还是在类中），编译器都会生成一个新类型。这个新类型与同一泛型类型的不同实例（或同一方法的不同版本）不共享任何代码。

让我们看一个示例（它是genericCodeGen应用程序项目的一部分）。该程序定义了一个泛型类，如下：

```
type
  TSampleClass<T> = class
    private
      data: T;
    public
      procedure One;
      function ReadT: T;
      procedure SetT (value: T);
    end;
```

这三个方法的实现如下（请注意，One方法与泛型类型完全独立）：

```
procedure TSampleClass<T>.One;
begin
  Form30.Show ('OneT');
end;

function TSampleClass<T>.ReadT: T;
begin
  Result := data;
end;

procedure TSampleClass<T>.SetT(value: T);
begin
  data := value;
end;
```

现在主程序主要使用泛型类型来确定实例生成（由编译器生成）后其方法的内存地址。代码如下：

```
procedure TForm30.Button1Click(Sender: TObject);
var
  t1: TSampleClass<Integer>;
  t2: TSampleClass<string>;
begin
  t1 := TSampleClass<Integer>.Create;
  t1.SetT (10);
  t1.One;

  t2 := TSampleClass<string>.Create;
  t2.SetT ('hello');
  t2.One;

  Show ('t1.SetT: ' +
    IntToHex (PInteger(@TSampleClass<Integer>.SetT)^, 8));
  Show ('t2.SetT: ' +
    IntToHex (PInteger(@TSampleClass<string>.SetT)^, 8));

  Show ('t1.One: ' +
    IntToHex (PInteger(@TSampleClass<Integer>.One)^, 8));
  Show ('t2.One: ' +
    IntToHex (PInteger(@TSampleClass<string>.One)^, 8));

end;
```

结果大致如下（实际值会有所不同）：

```
t1.SetT: C3045089
t2.SetT: 51EC8555
t1.One: 4657F0BA
t2.One: 46581CBA
```

正如我所预料的，不仅setT方法会为每种使用的数据类型在内存中由编译器生成不同的版本，即使是One方法也是如此，尽管它们完全相同。

此外，如果你重新声明一个相同的泛型类型，将会得到一组新的实现函数。同样，在不同单元中使用同一个泛型类型实例会迫使编译器反复生成相同的代码，可能导致显著的代码膨胀。因此，如果你有一个包含许多不依赖泛型类型的方法的泛型类，建议定义一个包含这些通用方法的基非泛型类，以及一个包含泛型方法的继承泛型类：这样基类方法只会被编译并包含在可执行文件中一次。

> **注意** 目前正在进行编译器、链接器和底层RTL方面的工作，以减少像本节所述场景中泛型导致的尺寸增加。例如，请参阅http://delphicsorcerery.blogspot.it/2014/10/new-language-feature-in-xe7.html中的注意事项。

## 泛型类型函数

到目前为止我们看到的泛型类型定义最大的问题是，你对泛型类类型的元素能做的事情非常少。有两种技术可以克服这一限制。第一种是利用运行时库中专门支持泛型类型的少数特殊函数；第二种（也是功能更强大的一种）是定义对可使用类型施加约束的泛型类。

本节我将重点介绍第一种技术，下一节将介绍约束。如我所提到，有一些RTL函数用于处理泛型类型定义的参数化类型（T）：

- Default (T) 实际上是随泛型一起引入的新函数，用于返回当前类型的空值、“零值”或null值；这可以是零、空字符串、nil等等；零初始化的内存具有与同类型全局变量相同的值（与局部变量不同，全局变量实际上由编译器初始化为“零”）；
- TypeInfo (T) 返回当前泛型类型版本的运行时信息指针；关于类型信息的更多内容请参见第16章；
- SizeOf (T) 返回类型的内存大小（以字节为单位）；对于字符串或对象等引用类型，这将是引用的大小，即32位编译器为4字节，64位编译器为8字节。
- IsManagedType (T) 指示类型是否在内存中受管理，如字符串和动态数组；
- HasWeakRef (T) 与启用ARC的编译器相关，指示目标类型是否具有弱引用，需要特定的内存管理支持；
- GetTypeKind (T) 是从类型信息访问类型种类的快捷方式；这比TypeInfo返回的定义稍高一级的类型定义。

> **注意** 所有这些方法返回的是由编译器求值的常量，而不是在运行时调用实际函数。其重要性不在于这些操作非常快，而在于这使得编译器和链接器能够优化生成的代码，删除未使用的分支。如果你有一个基于这些函数之一返回值的case或if语句，编译器可以推断出对于给定类型只有一个分支会被执行，从而删除无用代码。当同一泛型方法为不同类型编译时，它可能最终使用不同的分支，但同样，编译器可以提前推断并优化方法的大小。

GenericTypeFunc应用程序项目有一个泛型类，展示了三个泛型类型函数的实际应用：

```
type
  TSampleClass<T> = class
    private
      data: T;
    public
      procedure Zero;
      function GetDataSize: Integer;
      function GetDataName: string;
    end;
function TSampleClass<T>.GetDataSize: Integer;
begin
  Result := SizeOf (T);
end;
function TSampleClass<T>.GetDataName: string;
begin
  Result := GetTypeName (TypeInfo (T));
end;
procedure TSampleClass<T>.Zero;
begin
  data := Default (T);
end;
```

在GetDataName方法中，我使用了GetTypeName函数（来自System.TypInfo单元），而不是直接访问数据结构，因为它能正确转换存储类型名称的编码字符串值。

基于上述声明，你可以编译以下测试代码，该代码在三个不同的泛型类型实例上重复三次。我省略了重复的代码，但展示了用于访问数据字段的语句，因为它们会根据实际类型而变化：

```
var
  t1: TSampleClass<Integer>;
  t2: TSampleClass<string>;
  t3: TSampleClass<double>;
begin
  t1 := TSampleClass<Integer>.Create;
  t1.Zero;
  Show ('SampleClass<Integer> :');
  Show ('data: ' + IntToStr (t1.data));
  Show ('type: ' + t1.GetDataName);
  Show ('size: ' + IntToStr (t1.GetDataSize));
  t2 := TSampleClass<string>.Create;
  ...
  Show ('data: ' + t2.data);
  ...
  t3 := TSampleClass<double>.Create;
  ...
  Show ('data: ' + FloatToStr (t3.data));
```

运行此代码（来自GenericTypeFunc应用程序项目）将产生以下输出：



```
TSampleClass<Integer>
data: 0
type: Integer
size: 4
TSampleClass<string>
data: string
type: string
size: 4
TSampleClass<double>
data: 0
type: Double
size: 8
```

请注意，您也可以在泛型类上下文之外，针对特定类型使用泛型类型函数。例如，您可以编写：

```
var
  I: Integer;
  s: string;
begin
  I := Default (Integer);
  Show ('Default Integer: ' + IntToStr (I));
  s := Default (string);
  Show ('Default string: ' + s);
  Show ('TypeInfo string: ' +
    GetTypeName (TypeInfo (string)));
```

这是平凡的输出：

```
Default Integer: 0
Default String:
TypeInfo String: string
```

**注意** 您不能将 `TypeInfo` 调用应用于变量，例如上面代码中的 `TypeInfo(s)`，而只能应用于类型。

## 泛型类的类构造函数

当您为泛型类定义类构造函数时，会出现一种非常有趣的情况。事实上，编译器会生成这样的构造函数，并为每个泛型类实例（即使用泛型模板定义的每个实际类型）调用它。这非常有趣，因为如果没有类构造函数，为您将在程序中创建的泛型类的每个实际实例执行初始化代码将非常复杂。

例如，考虑一个带有某些类数据的泛型类。您将为每个泛型类实例获得此类数据的一个实例。如果您需要为此类数据分配初始值，则不能使用单元初始化代码，因为在定义泛型类的单元中，您不知道将需要哪些实际类。

以下是从 GenericClassCtor 应用程序项目中摘录的一个最简示例，展示了带有用于初始化 DataSize 类字段的类构造函数的泛型类：

```
type
  TGenericWithClassCtor<T> = class
  private
    FData: T;
    procedure SetData(const Value: T);
  public
    class constructor Create;
    property Data: T read FData write SetData;
    class var
      DataSize: Integer;
  end;
```

以下是泛型类构造函数的代码，它使用一个内部字符串列表（有关实现详细信息，请参阅完整源代码）来跟踪实际调用了哪些类构造函数：

```
class constructor TGenericWithClassCtor<T>.Create;
begin
  DataSize := Sizeof (T);
  ListSequence.Add(ClassName);
end;
```

演示程序创建并使用了泛型类的几个实例，还为第三个实例声明了数据类型，该类型将被链接器移除：

```
var
  genInt: TGenericWithClassCtor<SmallInt>;
  genStr: TGenericWithClassCtor<string>;
type
  TGenDouble = TGenericWithClassCtor<Double>;
```

如果要求程序显示 ListSequence 字符串列表的内容，您将只看到实际已初始化的类型：

```
TGenericWithClassCtor<System.SmallInt>
TGenericWithClassCtor<System.string>
```

但是，如果在不同单元中基于相同数据类型创建泛型实例，链接器可能无法按预期工作，您将对同一个泛型类构造函数进行多次调用（或者更准确地说，对同一类型有两个泛型类构造函数）。

**注意** 要解决类似问题并不容易。为了避免重复初始化，您可能需要检查类构造函数是否已执行。不过，总的来说，这个问题是泛型类更全面的局限性的一部分，也是链接器无法优化它们的原因。

我在本示例的次要单元中添加了一个名为 useless 的过程，取消注释后，它将突出显示该问题，初始化序列如下：

```
TGenericWithClassCtor<System.string>
TGenericWithClassCtor<System.SmallInt>
TGenericWithClassCtor<System.string>
```

## 泛型约束

如我们所见，在泛型类的方法中，您对泛型类型值能做的事情很少。您可以传递它（即赋值）并执行我刚才介绍的泛型类型函数允许的有限操作。

要能够对泛型类类型执行一些实际操作，您通常需要对其施加约束。例如，如果将泛型类型限制为类，编译器将允许您在其上调用所有 `TObject` 方法。您还可以进一步将类约束为给定层次结构的一部分或实现特定接口，从而可以在泛型类型的实例上调用类或接口方法。

## 类约束

您可以采用的最简单约束是类约束。要使用它，可以这样声明泛型类型：

```
type
  TSampleClass<T: class> = class
```

通过指定类约束，您表示只能将对象类型用作泛型类型。使用以下声明（摘自 `ClassConstraint` 应用程序项目）：

```
type
  TSampleClass<T: class> = class
    private
      data: T;
    public
    procedure One;
    function ReadT: T;
    procedure SetT (T: T);
  end;
```

您可以创建前两个实例，但不能创建第三个：

```
sample1: TSampleClass<TButton>;
sample2: TSampleClass<TStrings>;
sample3: TSampleClass<Integer>; // Error
```

此最后声明会导致编译器错误：

```
E2511 Type parameter 'T' must be a class type
```

指示此约束有什么优势？在泛型类方法中，您现在可以调用任何 `TObject` 方法，包括虚方法！这是 `TSampleClass` 泛型类的 `One` 方法：

```
procedure TSampleClass<T>.One;
begin
if Assigned (data) then
begin
Form30.Show ('ClassName: ' + data.ClassName);
Form30.Show ('Size: ' + IntToStr (data.InstanceSize));
Form30.Show ('ToString: ' + data.ToString);
end;
end;
```

**注意** 这里有两点评论。第一点是 `InstanceSize` 返回对象的实际大小，与我们之前使用的通用 `sizeof` 函数不同，后者返回引用类型的大小。第二点，请注意 `TObject` 类的 `ToString` 方法的使用。

您可以尝试该程序以查看其实际效果，因为它定义并使用了泛型类型的几个实例，如以下代码片段所示：

```
var
sample1: TSampleClass<TButton>;
begin
sample1 := TSampleClass<TButton>.Create;
try
sample1.SetT (Sender as TButton);
sample1.One;
finally
sample1.Free;
end;
```

请注意，通过声明带有自定义 `ToString` 方法的类，当数据对象为特定类型时，将调用此版本，而不考虑提供给泛型类型的实际类型。换句话说，如果您有一个 `TButton` 的派生类型，如：

```
type
TMyButton = class (TButton)
public
function ToString: string; override;
end;
```

您可以将此对象作为 `TSampleClass<TButton>` 的值传递，或定义泛型类型的特定实例，在两种情况下，调用 One 最终都会执行 `ToString` 的特定版本：

```
var
sample1: TSampleClass<TButton>;
sample2: TSampleClass<TMyButton>;
mb: TMyButton;
begin
...
sample1.SetT (mb);
sample1.One;
sample2.SetT (mb);
sample2.One;
end;
```

与类约束类似，您可以使用记录约束，声明如下：

```
type
TSampleRec<T: record> = class
```

但是，不同记录之间共有的东西很少（没有共同祖先），因此此声明有些局限。

## 特定类约束

如果您的泛型类需要处理特定子集的类（特定层次结构），您可能需要诉诸基于给定基类的约束。例如，如果您想声明：

```
type
TCompClass<T: TComponent> = class
```

此泛型类的实例只能应用于组件类，即任何 `TComponent` 的派生类。这使您能够拥有一个非常特定的泛型类型（是的，这听起来很奇怪，但事实如此），编译器将允许您在处理泛型类型时使用 `TComponent` 类的所有方法。

如果这看起来非常强大，请三思而后行。如果您考虑到可以通过继承和类型兼容性规则来实现，您可能能够使用传统的面向对象技术来解决相同的问题，而不必使用泛型类。我不是说特定类约束永远没有用，但它当然不如更高级别的类约束或（我发现非常有趣的）基于接口的约束强大。





## 接口约束

与其将泛型类限制为特定的类，通常更灵活的做是只接受实现给定接口的类作为类型参数。这样就可以在泛型类型的实例上调用接口。在C#语言中，对泛型使用接口约束也非常常见。让我先通过一个示例（来自IntfConstraint应用程序项目）向你展示。首先，我们需要声明一个接口：

```
type
  IGetValue = interface
    ['{6700EECD-2CD4-4CD1-A1A2-07973D902444}']
    function GetValue: Integer;
    procedure SetValue (Value: Integer);
    property Value: Integer read GetValue write SetValue;
  end;
```

接下来，我们可以定义一个实现它的类：

```
type
  TGetValue = class (TSingletonImplementation, IGetValue)
  private
    FValue: Integer;
  public
    constructor Create (Value: Integer = 0);
    function GetValue: Integer;
    procedure SetValue (Value: Integer);
  end;
```

在定义限制为实现给定接口的类型的泛型类时，事情开始变得有趣：

```
type
  TIntfClass<T: IGetValue> = class
  private
    val1, val2: T; // or IGetValue
  public
    procedure Set1 (val: T);
    procedure Set2 (val: T);
    function GetMin: Integer;
    function GetAverage: Integer;
    procedure IncreaseByTen;
  end;
```

请注意，在该类泛型方法的代码中，我们可以编写，例如：

```
function TIntfClass<T>.GetMin: Integer;
begin
  Result := min (val1.GetValue, val2.GetValue);
end;
procedure TIntfClass<T>.IncreaseByTen;
begin
  val1.SetValue (val1.GetValue + 10);
  val2.Value := val2.Value + 10;
end;
```

有了所有这些定义，我们现在可以按如下方式使用泛型类：

```
procedure TFormIntfConstraint.btnValueClick(
  Sender: TObject);
var
  iClass: TIntfClass<TGetValue>;
begin
  iClass := TIntfClass<TGetValue>.Create;
  try
    iClass.Set1 (TGetValue.Create (5));
    iClass.Set2 (TGetValue.Create (25));
    Show ('Average: ' + IntToStr (iClass.GetAverage));
    iClass.IncreaseByTen;
    Show ('Min: ' + IntToStr (iClass.GetMin));
  finally
    iClass.val1.Free;
    iClass.val2.Free;
    iClass.Free;
  end;
end;
```

为了展示这个泛型类的灵活性，我为该接口创建了另一个完全不同的实现：

```
TButtonValue = class (TButton, IGetValue)
public
  function GetValue: Integer;
  procedure SetValue (Value: Integer);
  Class function MakeButton (Owner: TComponent;
    Parent: TWinControl): TButtonValue;
end;
```

```
function TButtonValue.GetValue: Integer;
begin
  Result := Left;
end;
```

```
procedure TButtonValue.SetValue(Value: Integer);
begin
  Left := value;
end;
```

该类函数（未在书中列出）在Parent控件中随机位置创建一个按钮，并用于以下示例代码：

```
procedure TFormIntfConstraint.btnValueButtonClick(
  Sender: TObject);
var
  iClass: TIntfClass<TButtonValue>;
begin
  iClass := TIntfClass<TButtonValue>.Create;
try
  iClass.Set1 (TButtonValue.MakeButton (
    self, ScrollBox1));
  iClass.Set2 (TButtonValue.MakeButton (
    self, ScrollBox1));
  Show ('Average: ' + IntToStr (iClass.GetAverage));
  Show ('Min: ' + IntToStr (iClass.GetMin));
  iClass.IncreaseByTen;
  Show ('New Average: ' + IntToStr (iClass.GetAverage));
finally
  iClass.Free;
end;
end;
```

## 接口引用与泛型接口约束

在上一个示例中，我定义了一个可与任何实现给定接口的对象一起工作的泛型类。我本可以通过基于接口引用创建标准（非泛型）类来获得类似的效果。事实上，我本可以定义一个这样的类（同样是IntfConstraint应用程序项目的一部分）：

```
type
  TPlainIntfClass = class
    private
      val1, val2: IGetValue;
    public
      procedure Set1 (val: IGetValue);
      procedure Set2 (val: IGetValue);
      Function GetMin: Integer;
      Function GetAverage: Integer;
      procedure IncreaseByTen;
    end;
```

这两种方法有什么不同？第一个区别是，在上面的类中，你可以将两个不同类型的对象传递给设置器方法，前提是它们的类都实现了给定接口，而在泛型版本中，你只能传递给定类型的对象（对于泛型类的任何给定实例）。因此，泛型版本在类型检查方面更加保守和严格。

在我看来，关键区别在于，使用基于接口的版本意味着Object Pascal的引用计数机制在起作用，而使用泛型版本时，类处理的是给定类型的普通对象，不涉及引用计数。

此外，泛型版本可以有多个约束，例如构造函数约束，并允许你使用各种泛型函数（例如询问泛型类型的实际类型），而使用接口时则无法做到这一点。（事实上，使用接口时，你无法访问基础TObject方法）。

换句话说，使用带有接口约束的泛型类可以在不承受接口弊端的情况下获得接口的优点。不过，值得注意的是，在大多数情况下，这两种方法是等价的，而在其他情况下，基于接口的解决方案会更灵活。

## 默认构造函数约束

还有另一种可能的泛型类型约束，称为默认构造函数或无参数构造函数。如果你需要调用默认构造函数来创建泛型类型的新对象（例如用于填充列表），可以使用此约束。在理论上（根据文档），编译器应该只允许你对具有默认构造函数的类型使用它。在实践中，如果不存在默认构造函数，编译器会放行并调用TObject的默认构造函数。

带有构造函数应用的泛型类可以写成如下形式（此示例摘自TIntfConstructor应用程序项目）：

```
type
  TConstrClass<T: class, constructor> = class
  private
    val: T;
  public
    constructor Create;
    function Get: T;
  end;
```

> note 你也可以不带class约束而指定构造函数约束，因为前者可能隐含后者。同时列出两者可以使代码更易读。

有了这个声明，你可以使用构造函数创建泛型内部对象，而无需预先知道其实际类型，并编写：

```
constructor TConstrClass<T>.Create;
begin
  val := T.Create;
end;
```

我们如何使用这个泛型类，实际规则是什么？在下一个示例中，我定义了两个类，一个带有默认（无参数）构造函数，第二个带有一个参数的单个构造函数：

```
type
  TSimpleConst = class
    public
      Value: Integer;
      constructor Create; // set value to 10
    end;
  TParamConst = class
    public
      Value: Integer;
      constructor Create (I: Integer); // set value to I
    end;
```

如前所述，理论上你应该只能使用第一个类，而在实践中，你可以同时使用两者：

```
var
  constructObj: TConstrClass<TSimpleConst>;
  paramCostObj: TConstrClass<TParamConst>;
begin
  constructObj := TConstrClass<TSimpleConst>.Create;
  Show ('Value 1: ' + IntToStr (constructObj.Get.Value));
  paramCostObj := TConstrClass<TParamConst>.Create;
  Show ('Value 2: ' + IntToStr (paramCostObj.Get.Value));
```

这段代码的输出是：

```
Value 1: 10
Value 2: 0
```

事实上，第二个对象从未被初始化。如果你调试应用程序并跟踪到代码，你会看到对TObject.Create的调用（我认为这是错误的）。请注意，如果你尝试直接调用：

```
with TParamConst.Create do
```

编译器将（正确地）引发错误：

```
[DCC Error] E2035 Not enough actual parameters
```

**note** 即使对TParamConst.Create的直接调用会在编译时失败（如这里所述），使用类引用或任何其他形式的间接调用的类似调用都会成功，这可能解释了构造函数约束效果的行为。





## 约束条件摘要与组合

由于可以对泛型类型施加许多不同的约束，让我在此用代码术语简要总结一下：

```
type
TSampleClass <T: class> = class
TSampleRec <T: record> = class
TCompClass <T: TButton> = class
TIntfClass <T: IGetValue> = class
TConstructor <T: constructor> = class
```

查看约束后，你可能不会立即意识到（这确实让我花了一些时间才习惯）的是，你可以组合它们。例如，你可以定义一个限于子层次结构且还要求给定接口的泛型类，如下所示：

```
type
TInfComp <T: TComponent, IGetValue> = class
```

并非所有组合都有意义：例如，你不能同时指定类和记录，而将类约束与特定类约束结合使用则是多余的。最后，请注意，不存在类似方法约束的东西，这可以通过单方法接口约束来实现（不过表达起来要复杂得多）。

## 预定义泛型容器

自C++语言早期模板时代起，模板类最明显的用途之一就是定义模板容器或列表，以至于C++语言定义了标准模板库（STL）。

当你定义一个对象列表，例如Object Pascal自带的TObjectList时，你会得到一个可能容纳任何类型对象的列表。使用继承或组合，你确实可以为特定类型定义自定义容器，但这是一种繁琐（且可能出错）的方法。

Object Pascal编译器随附一小组泛型容器类，可在Generics.collections单元中找到。四个核心容器类均以独立方式实现（这些类之间没有继承关系），均以类似方式实现（使用动态数组），并且都映射到旧Contnrs单元中相应的非泛型容器类：

```
type
TList<T> = class
TQueue<T> = class
TStack<T> = class
TDictionary<TKey, TValue> = class
TObjectList<T> = class(TList<T>)
TObjectQueue<T: class> = class(TQueue<T>)
TObjectStack<T: class> = class(TStack<T>)
TObjectDictionary<TKey, TValue> = class (TDictionary<TKey, TValue>)
```

考虑到它们的名称，这些类之间的逻辑差异应该很明显。测试它们的一个好方法是，弄清楚需要对使用非泛型容器类的现有代码进行多少更改。

> **注意** 该程序只使用了少数方法，因此不是测试泛型列表与非泛型列表之间接口兼容性的绝佳测试，但我决定使用现有程序而非编造一个。展示此演示的另一个原因是，你可能也有不使用泛型集合类的现有程序，并会受到鼓励利用此语言特性来增强它们。

## 使用TList<T>

名为ListDemo2005的程序具有一个定义TDate类的单元，以及一个用于引用日期TList的主窗体。作为起点，我添加了一个引用Generics.Collections的uses子句，然后将主窗体字段的声明更改为：

```
private
ListDate: TList<TDate>;
```

当然，用于创建列表的主窗体OnCreate事件处理程序也需要更新，变为：

```
procedure TForm1.FormCreate(Sender: TObject);
begin
  ListDate := TList<TDate>.Create;
end;
```

现在我们可以尝试按原样编译其余代码。该程序有一个“预期”的错误，试图将TButton对象添加到列表中。相应的代码以前可以编译，现在失败了：

```
procedure TForm1.ButtonWrongClick(Sender: TObject);
begin
  // add a button to the list
  ListDate.Add (Sender); // Error;
  // E2010 Incompatible types: 'TDate' and 'TObject'
end;
```

新的日期列表在类型检查方面比原始泛型列表指针更加健壮。删除该行后，程序可以编译并运行。不过，它仍可改进。

以下是用于在ListBox控件中显示列表中所有日期的原始代码：

```
var
  I: Integer;
begin
  ListBox1.Clear;
  for I := 0 to ListDate.Count - 1 do
    ListBox1.Items.Add (
      (TObject(ListDate.Items[I]) as TDate).Text);
```

请注意类型转换，这是因为程序使用的是指针列表（TList），而不是对象列表（TObjectList）。我们可以通过编写以下内容轻松改进程序：

```
for I := 0 to ListDate.Count - 1 do
ListBox1.Items.Add (ListDate[I].Text);
```

改进此片段的另一种方法是使用枚举（预定义泛型列表完全支持）而不是普通for循环：

```
var
  adate: TDate;
begin
  for adate in ListDate do
    begin
      ListBox1.Items.Add (adate.Text);
    end;
end;
```

最后，可以通过使用拥有TDate对象的泛型TObjectList来改进程序，但这将在下一节中讨论。

如前所述，TList<T>泛型类具有高度的兼容性。它拥有所有经典方法，如Add、Insert、Remove和IndexOf。Capacity和Count属性也存在。奇怪的是，Items变成了Item，但由于它是默认属性（通过不带属性名的方括号访问），你很少会明确引用它。

## 对TList<T>进行排序

有趣的是要了解TList<T>排序的工作原理（我的目标是为ListDemoMd2005应用程序项目添加排序支持）。Sort方法定义为：

```
procedure Sort; overload;
procedure Sort(const AComparer: IComparer<T>); overload;
```

其中IComparer<T>接口在Generics.Defaults单元中声明。如果你调用第一个版本，程序将使用默认比较器，由TList<T>的默认构造函数初始化。在我们的情况中，这将毫无用处。

相反，我们需要做的是定义IComparer<T>接口的适当实现。为了类型兼容性，我们需要定义一个针对特定TDate类工作的实现。

实现此目的有多种方法，包括使用匿名方法（将在下一节中介绍，尽管那是下一章引入的主题）。一种有趣的技术，尽管它让我有机会展示泛型的几种使用模式，就是利用Generics.Defaults单元中名为TComparer的结构类。

> **注意** 我称此类为结构类，因为它有助于定义代码的结构和架构，但并未添加大量实际实现。不过，可能有更好的名称来指代这样的类。

该类定义为接口的抽象泛型实现，如下所示：

```
type
TComparer<T> = class(TInterfacedObject, IComparer<T>)
public
  class function Default: IComparer<T>;
  class function Construct(
    const Comparison: TComparison<T>): IComparer<T>;
  function Compare(
    const Left, Right: T): Integer; virtual; abstract;
end;
```

我们需要做的是为特定数据类型（示例中的TDate）实例化此泛型类，并继承一个实现特定类型Compare方法的具体类。这两个操作可以一次性完成，使用一种可能需要一段时间才能消化的编程习惯。

```
type
TDateComparer = class (TComparer<TDate>)
  function Compare(
    const Left, Right: TDate): Integer; override;
end;
```

如果你觉得这段代码非常不寻常，你并不孤单。新类继承自泛型类的特定实例，你可以将其表示为两个独立步骤：

```
type
TAnyDateComparer = TComparer<TDate>;
```

```
TMyDateComparer = class (TAnyDateComparer)
function Compare(
  const Left, Right: TDate): Integer; override;
end;
```

> **注意** 拥有两个独立的声明可能有助于减少在同一单元中重用基类型TAnyDateComparer时生成的代码。

Compare函数的实际实现可在源代码中找到，因为这不是我在这里想要强调的重点。不过请记住，即使对列表进行了排序，其IndexOf方法也不会利用这一点（与TStringList类不同）。

### 使用匿名方法进行排序

上一节介绍的排序代码看起来相当复杂，确实如此。将排序函数直接传递给Sort方法会更简单、更清晰。过去这通常是通过传递函数指针来实现的。在Object Pascal中，可以通过传递匿名方法（一种方法指针，带有多个额外功能，将在下一章详细介绍）来完成。

> **注意** 我建议你即使不太了解匿名方法，也可以先看看本节，然后在学完下一章后再读一遍。

事实上，TList<T>类的Sort方法的IComparer<T>参数，可以通过调用TComparer<T>的Construct方法来使用，将匿名方法作为参数传递，定义如下：

```
type
  TComparison<T> = reference to function(
    const Left, Right: T): Integer;
```

实际上，你可以编写一个类型兼容的函数并将其作为参数传递：

```
function doCompare (const Left, Right: TDate): Integer;
var
  ldate, rdate: TDateTime;
begin
  ldate := EncodeDate(Left.Year, Left.Month, Left.Day);
  rdate := EncodeDate(Right.Year, Right.Month, Right.Day);
  if ldate = rdate then
    Result := 0
  else if ldate < rdate then
    Result := -1
  else
    Result := 1;
```



```
end;
procedure TForm1.ButtonAnonSortClick(Sender: TObject);
begin
ListDate.Sort (TComparator<TDate>.Construct (DoCompare));
end;
```

**注意** 上面的 DoCompare 方法即使有名称，其工作方式也类似于匿名方法。不过，我们将在后面的代码片段中看到，这并不是必需的。请耐心等待下一章，以了解有关此 Object Pascal 语言结构的更多信息。另请注意，使用 `TDate` 记录时，我本可以定义小于和大于运算符，使代码更简单，但即使使用类，我也可以将比较代码放在类的方法中。

如果这看起来相当传统，请考虑你本可以避免声明一个单独的函数，并将其（其源代码）作为参数传递给 `Construct` 方法，如下所示：

```
procedure TForm1.ButtonAnonSortClick(Sender: TObject);
begin
ListDate.Sort (TComparator<TDate>.Construct (
function (const Left, Right: TDate): Integer
var
lDate, rDate: TDateTime;
begin
lDate := EncodeDate(Left.Year,
Left.Month, Left.Day),
rDate := EncodeDate(Right.Year,
Right.Month, Right.Day);
if lDate = rDate then
Result := 0
else if lDate < rDate then
Result := -1
else
Result := 1;
end;
));
end;
```

这个例子应该已经让你对学习更多关于匿名方法的内容跃跃欲试了！可以肯定的是，这个最后的版本比前一节中介绍的原始比较方法要简单得多，尽管对于许多 Object Pascal 开发者来说，拥有一个派生类可能看起来更整洁且更易于理解（继承版本更好地分离了逻辑，使潜在的代码重用更容易，但很多时候你根本不会用到它）。

## 对象容器

除了本节开头介绍的泛型类之外，还有四个继承的泛型类，它们派生自 generics.Collections 单元中定义的基类，模仿了 Contnrs 单元中现有的类：

```
type
  TObjectList<T: class> = class(TList<T>)
  TObjectQueue<T: class> = class(TQueue<T>)
  TObjectStack<T: class> = class(TStack<T>)
end;
```

与它们的基类相比，有两个关键区别。其一是这些泛型类型只能用于对象；其二是它们定义了一个自定义的通知方法，当对象从列表中移除时（除了可选地调用 OnNotify 事件处理程序外），该方法会释放该对象。

换句话说，当 OwnsObjects 属性设置时，TObjectList<T> 类的行为类似于其非泛型对应类。如果你在想为什么这不再是一个选项，请考虑 TList<T> 现在可以直接用于处理对象类型，而其非泛型对应类则不能。

还有第四个类，同样称为 TObjectDictionary<TKey, TValue>，它的定义方式不同，因为它可以拥有键对象、值对象或两者。有关更多详细信息，请参阅 TDictionaryOwnerships 集合和类构造函数。

## 使用泛型字典

在所有预定义的泛型容器类中，可能最值得详细研究的是泛型字典 TObjectDictionary<TKey, TValue>。

> > **注意** 在这种情况下，字典是指每个元素都带有一个（唯一）键值来引用它的集合。（它也被称为关联数组。）在经典字典中，单词充当其定义的键，但在编程术语中，键不必是字符串（即使这是一种相当常见的情况）。

其他类同样重要，但它们似乎更易于使用和理解。作为使用字典的示例，我编写了一个应用程序，它从数据库表中获取数据，为每条记录创建一个对象，并使用客户 ID 和描述作为键的复合索引。之所以这样分离，是因为类似的架构可以轻松用于创建代理，其中键取代了从数据库加载的实际对象的轻量版本。

以下是 CustomerDictionary 应用程序项目中用于键和实际值的两个类。第一个类只有对应数据库表中的两个相关字段，而第二个类具有完整的数据结构（我省略了私有字段、getter 方法和 setter 方法）：

```
type
  TCustomerKey = class
  private
  published
    property CustNo: Double
      read FCustNo write SetCustNo;
    property Company: string
      read FCompany write SetCompany;
  end;

  TCustomer = class
  private
    ...
    procedure Init;
    procedure EnforceInit;
  public
    constructor Create (aCustKey: TCustomerKey);
    property CustKey: TCustomerKey
      read FCustKey write SetCustKey;

  published
    property CustNo: Double
      read GetCustNo write SetCustNo;
    property Company: string
      read GetCompany write SetCompany;
    property Addr1: string
      read GetAddr1 write SetAddr1;
    property City: string
      read GetCity write SetCity;
    property State: string
      read GetState write SetState;
    property Zip: string
      read GetZip write SetZip;
    property Country: string
      read GetCountry write SetCountry;
    property Phone: string
      read GetPhone write SetPhone;
    property FAX: string
      read GetFAX write SetFAX;
    property Contact: string
      read GetContact write SetContact;
    class var
      RefDataSet: TDataSet;
  end;
```

虽然第一个类非常简单（每个对象在创建时都会初始化），但 TCustomer 类使用延迟初始化（或代理）模型，并保留对由所有对象共享（class var）的源数据库的引用。创建对象时，会为其分配对相应 TCustomerKey 的引用，而一个类数据字段引用源数据集。在每个 getter 方法中，类会在返回数据之前检查对象是否确实已初始化，如以下示例所示：

```
function TCustomer.GetCompany: string;
begin
  EnforceInit;
  Result := FCompany;
end;
```

EnforceInit 方法检查一个本地标志，最终调用 Init 将数据从数据库加载到内存对象中：

```
procedure TCustomer.EnforceInit;
begin
  if not FInitDone then
    Init;
end;
```

```
procedure TCustomer.Init;
begin
  RefDataSet.Locate('custno', CustKey.CustNo, []);
  //could also load each published field via RTTI
  FCustNo := RefDataSet.FieldByName('Custno').AsFloat;
  FCompany := RefDataSet.FieldByName('Company').AsString;
  FCountry := RefDataSet.FieldByName('Country').AsString;
  ...
  FInitDone := True;
end;
```

有了这两个类，我向应用程序中添加了一个特殊用途的字典。这个自定义字典类继承自使用适当类型实例化的泛型类，并向其添加了一个特定方法：

```
type
  TCustomerDictionary = class (
    TObjectDictionary <TCustomerKey, TCustomer>)
  public
    procedure LoadFromDataSet (dataset: TDataSet);
  end;
```

加载方法填充字典，仅为键对象将数据复制到内存中：

```
procedure TCustomerDictionary.LoadFromDataSet(
  dataset: TDataSet);
var
  custkey: TCustomerKey;
begin
  TCustomer.RefDataSet := dataset;
  dataset.First;
  while not dataset.EOF do
    begin
      custkey := TCustomerKey.Create;
      custkey.CustNo := dataset ['CustNo'];
      custkey.Company := dataset ['Company'];
      Self.Add(custkey, TCustomer.Create (custkey));
      dataset.Next;
    end;
end;
```

演示程序有一个主窗体和一个托管 ClientDataSet 组件的数据模块。主窗体有一个 ListView 控件，当用户按下唯一按钮时，该控件会被填充。

**注意** 你可能希望将 ClientDataSet 组件替换为真实的数据集，从而大大扩展示例的实用性，因为你可以为键运行一个查询，并为每个 TCustomer 对象的实际数据运行另一个查询。我有类似的代码，但在此添加它会过分分散我们对示例目标的关注，即尝试使用泛型字典类。

在字典中加载数据后，btnPopulateClick 方法使用字典键上的枚举器：

```
procedure TFormCustomerDictionary.btnPopulateClick(
  Sender: TObject);
var
  Custkey: TCustomerKey;
  ListItem: TListItem;
begin
  DataModule1.ClientDataSet1.Active := True;
  CustDict.LoadFromDataSet(DataModule1.ClientDataSet1);
  for custkey in CustDict.Keys do
  begin
    ListItem := ListView1.Items.Add;
    ListItem.Caption := custkey.Company;
    ListItem.SubItems.Add(FloatToStr (custkey.CustNo));
    ListItem.Data := custkey;
  end;
end;
```

这会使用键对象中可用的数据填充 ListView 控件的前两列。但是，每当用户选择 ListView 控件中的一个项目时，程序会填充第三列：

```
procedure TFormCustomerDictionary.ListView1SelectItem(
  Sender: TObject; Item: TListItem; Selected: Boolean);
var
  ACustomer: TCustomer;
begin
  ACustomer := CustDict.Items [Item.data];
  Item.SubItems.Add(IfThen (
    ACustomer.State <> '', '
    + ACustomer.Country,
    ACustomer.Country));
```



end;

上述方法获取给定键映射的对象，并使用其数据。在幕后，首次使用特定对象时，属性访问方法会触发加载 TCustomer 对象的全部数据。

## 字典与字符串列表

多年来，许多 Object Pascal 开发者（包括我自己）都过度使用了 TStringList 类。你不仅可以将其用于普通字符串列表和名称/值对列表，还可以将其用于存储与字符串关联的对象列表并搜索这些对象。自引入泛型以来，使用泛型远比将这种工具当作瑞士军刀一样万能使用要好得多。

特定且专注的容器类是更好的选择。例如，一个具有字符串键和对象值的泛型 TDictionary 通常比字符串列表在两个方面更好：代码更清晰、更安全，因为涉及的类型转换更少；执行速度更快，因为字典使用哈希表。

为了演示这些差异，我编写了一个名为 StringListVsDictionary 的简单应用程序项目。其主窗体存储两个相同的列表，声明如下：

```pascal
private
  slist: TStringList;
  sdict: TDictionary<string, TMyObject>;
```

列表通过一个循环填充随机但相同的条目，该循环重复以下代码：

```pascal
slist.AddObject(aName, anObject);
sdict.Add(aName, anObject);
```

两个按钮检索列表的每个元素，并按名称在每个列表中进行搜索。两种方法都扫描字符串列表以获取值，但第一种方法在字符串列表中定位对象，而第二种方法使用字典。请注意，在第一种情况下，你需要使用 as 转换来获取给定类型，而字典已绑定到该类。以下是两种方法的主循环：

```pascal
theTotal := 0;
for i := 0 to slist.Count - 1 do
begin
  aName := slist[i];
  // now search for it
  anIndex := slist.IndexOf(aName);
  // get the object
  anObject := slist.Objects[anIndex] as TMyObject;
  Inc(theTotal, anObject.Value);
end;
theTotal := 0;
for i := 0 to slist.Count - 1 do
begin
  aName := slist[i];
  // get the object
  anObject := sdict.Items[aName];
  Inc(theTotal, anObject.Value);
end;
```

我不想按顺序访问字符串，而是想计算在排序后的字符串列表（执行二分查找）中搜索所需的时间，与字典的哈希键相比。不出所料，字典更快，以下是一次测试的毫秒数：

```
Total: 99493811
StringList: 2839
Total: 99493811
Dictionary: 686
```

结果相同，因为初始值相同，但时间差异很大，对于一百万个条目，字典大约只需四分之一的时间。

## 泛型接口

在“排序 TList<T>”一节中，你可能注意到了一种相当奇怪的预定义接口用法，该接口具有泛型声明。值得详细探讨这种技术，因为它打开了重大机遇。

首先要注意的技术要点是，定义泛型接口是完全合法的，如我在 GenericInterface 应用程序项目中所做：

```pascal
type
  IGetValue<T> = interface
    function GetValue: T;
    procedure SetValue(value: T);
  end;
```

> 这是 IntfConstraints 应用程序项目中 IGetValue 接口的泛型版本，已在本章前一节“接口约束”中介绍。在那种情况下，接口具有 Integer 值，而现在它具有泛型值。

请注意，与标准接口不同，对于泛型接口，你不需要指定用作接口 ID（或 IID）的 GUID。编译器会为泛型接口的每个实例生成一个 IID，即使是隐式声明的。事实上，你不必创建泛型接口的特定实例来实现它，而是可以定义一个实现泛型接口的泛型类：

```pascal
type
  TGetValue<T> = class(TInterfacedObject, IGetValue<T>)
  private
    fValue: T;
  public
    constructor Create(Value: T);
    destructor Destroy; override;
    function GetValue: T;
    procedure SetValue(Value: T);
  end;
```

构造函数分配对象的初始值，而析构函数的唯一目的是记录对象已被销毁。我们可以通过编写以下代码创建此泛型类的实例（从而在幕后生成接口类型的特定实例）：

```pascal
procedure TFormGenericInterface.btnValueClick(
  Sender: TObject);
var
  aval: TGetValue<string>;
begin
  aval := TGetValue<string>.Create(Caption);
  try
    Show('TGetValue value: ' + aval.GetValue);
  finally
    aval.Free;
  end;
end;
```

另一种方法，如我们过去在 IntfConstraints 应用程序项目中所见，是使用相应类型的接口变量，使特定接口类型定义显式化（而非像前面代码片段中那样隐式）：

```pascal
procedure TFormGenericInterface.btnValueClick(
  Sender: TObject);
var
  aval: IGetValue<string>;
begin
  aval := TGetValue<string>.Create(Caption);
  Show('TGetValue value: ' + aval.GetValue);
  // freed automatically, as it is reference counted
end;
```

当然，我们也可以定义实现泛型接口的特定类，如下面的场景所示（来自 GenericInterface 应用程序项目）：

```pascal
type
  TButtonValue = class(TButton, IGetValue<Integer>)
  public
    function GetValue: Integer;
    procedure SetValue(Value: Integer);
    class function MakeTButtonValue(Owner: TComponent; Parent: TWinControl): TButtonValue;
  end;
```

请注意，虽然 TGetValue<> 泛型类实现了泛型 IGetValue<> 接口，但 TButtonValue 特定类实现了 IGetValue<Integer> 特定接口。具体来说，如之前的示例所示，该接口被重新映射到控件的 Left 属性：

```pascal
function TButtonValue.GetValue: Integer;
begin
  Result := Left;
end;
```

在上面的类中，MakeTButtonValue 类函数是一个现成的方法，用于创建该类的对象。此方法由主窗体的第三个按钮使用，如下所示：

```pascal
procedure TFormGenericInterface.btnValueButtonClick(
  Sender: TObject);
var
  iVal: IGetValue<Integer>;
begin
  iVal := TButtonValue.MakeTButtonValue(self, ScrollBox1);
  Show('Button value: ' + IntToStr(iVal.GetValue));
end;
```

虽然这与泛型类完全无关，以下是 MakeTButtonValue 类函数的实现：

```pascal
class function TButtonValue.MakeTButtonValue(
  Owner: TComponent; Parent: TWinControl): TButtonValue;
begin
  Result := TButtonValue.Create(Owner);
  Result.Parent := Parent;
  Result.SetBounds(Random(Parent.Width),
    Random(Parent.Height), Result.Width, Result.Height);
  Result.Text := 'btn' +
end;
```

## 预定义泛型接口

现在我们已经探讨了如何定义泛型接口，并将其与泛型类和特定类的使用相结合，可以重新审视 Generics.defaults 单元。该单元定义了两个泛型比较接口：

- IComparer<T> 具有 Compare 方法
- IEqualityComparer<T> 具有 Equals 和 GetHashCode 方法

这些接口由一些泛型类和特定类实现，如下所示（无实现细节）：

```pascal
type
  TComparer<T> = class(TInterfacedObject, IComparer<T>);
  IEqualityComparer<T> = class(TInterfacedObject, IEqualityComparer<T>);
  TCustomComparer<T> = class(TSingletonImplementation, IComparer<T>, IEqualityComparer<T>);
  TStringComparer = class(TCustomComparer<string>);
```

在上面的清单中，你可以看到，接口的泛型实现所使用的基类要么是经典的引用计数 `TInterfacedObject` 类，要么是新的 `TSingletonImplementation` 类。这是一个命名奇怪的类，它提供了无引用计数的 `TInterface` 基本实现。

**note** 单例一词通常用于定义只能创建一个实例的类，而不是没有引用计数的类。我认为这相当是一个误称。

如我们在本章前一节“排序 TList<T>”中已见，这些比较类被泛型容器使用。不过，为了使事情更加复杂，Generics.defaults 单元大量依赖匿名方法，因此你可能应该在阅读下一章后再查看它。

## Object Pascal 中的智能指针

在接触泛型时，你可能会错误地认为这种语言结构主要用于集合。虽然这是使用泛型类的最简单情况，也是书籍和文档中非常常见的第一个示例，但泛型的用途远超集合（或容器）类的范畴。在本章的最后一个示例中，我将向你展示一个非集合泛型类型，即智能指针的定义。

如果你来自 Object Pascal 背景，可能没有听说过智能指针，这是一个来自 C++ 语言的概念。在 C++ 中，你可以拥有指向对象的指针，需要直接手动管理内存，以及由系统自动管理但存在许多其他限制（包括缺乏多态性）的局部对象变量。智能指针的想法是使用局部


managed object to take care of the lifetime of the pointer to the real object you want to use. If this sounds too complicated, I hope the Object Pascal version (and its code) will help clarify it.

> note OOP 语言中的多态性一词用于表示以下情况：将派生类的对象赋给基类变量，并调用基类的虚方法，最终可能会调用特定子类的虚方法版本。

## 智能指针泛型记录

在 Object Pascal 中，对象通过引用进行管理，但记录的生命周期与其声明所在的方法绑定。当方法结束时，记录的内存区域会被清理。因此，我们可以使用记录来管理 Object Pascal 对象的生命周期。当然，我们希望只编写一次代码，因此可以使用泛型记录。以下是第一个版本：

```
type
  TSmartPointer<T: class> = record
    strict private
      FValue: T;
      function GetValue: T;
    public
      constructor Create(AValue: T);
      property Value: T read GetValue;
  end;
```

记录的 Create 和 GetValue 方法可以简单地赋值并读回该值。使用此代码，您可以创建一个对象，创建一个包装它的智能指针，并在两者之间引用：

```
var
  sl: TStringList;
  smartP: TSmartPointer<TStringList>;
begin
  sl := TStringList.Create;
  smartP := Create(sl);
  sl.Add('foo');
  smartP.Value.Add('foo2');
```

如您可能已经发现，这段代码会导致与不使用智能指针时完全相同的内存泄漏！事实上，记录在超出作用域时会被销毁，但它无法释放内部对象。考虑到记录没有析构函数，我们如何管理对象的释放？一个技巧是在记录本身内部使用接口，因为记录会自动释放接口对象。我们应该给要包装的对象添加接口吗？可能不应该，因为这会对我们能传递给智能指针的对象施加重大限制。

## 接口来解救

更好的替代方案可能是编写一个特定的包装器类，将其与接口绑定，并使用接口引用计数机制来管理包装对象。内部类可能如下所示：

```
type
  TFreeTheValue = class (TInterfacedObject)
  private
    fObjectToFree: TObject;
  public
    constructor Create(anObjectToFree: TObject);
    destructor Destroy; override;
  end;

constructor TFreeTheValue.Create(
  anObjectToFree: TObject);
begin
  fObjectToFree := anObjectToFree;
end;

destructor TFreeTheValue.Destroy;
begin
  fObjectToFree.Free;
  inherited;
end;
```

更棒的是，在实际示例中，我将其声明为泛型智能指针类型的嵌套类型。要在智能指针泛型类型中启用此功能，我们只需添加一个接口引用，并用指向包含对象的 TFreeTheValue 对象对其进行初始化：

```
type
  TSmartPointer<T: class> = record
    strict private
      FValue: T;
      FFreeTheValue: IInterface;
    public
      constructor Create(AValue: T); overload;
      property value: T read GetValue;
  end;
```

伪构造函数（记录没有真正的构造函数）变为：

```
constructor TSmartPointer<T>.Create(AValue: T);
begin
  FValue := AValue;
  FFreeTheValue := TFreeTheValue.Create(FValue);
end;
```

## 使用智能指针

有了这段代码，我们现在可以在程序中编写以下代码而不会导致内存泄漏：

```
procedure TFormSmartPointers.btnSmartClick(
  Sender: TObject);
var
  sl: TStringList;
  smartP: TSmartPointer<TStringList>;
begin
  sl := TStringList.Create;
  smartP.Create(sl);
  sl.Add('foo');
  Show ('Count: ' + IntToStr (sl.Count));
end;
```

在方法结束时，smartP 记录会被释放，这会导致其内部接口对象被销毁，从而释放 TStringList 对象。请注意，即使引发异常，此释放操作也会发生，因此我们不需要使用 try-finally 块来保护代码。

> note 实际上，编译器会到处添加隐式 try-finally 块来处理记录中的接口，但我们不需要编写它们（而且编译器不太可能遗漏一个）。

在程序中，我通过在初始化代码中将全局 ReportMemoryLeaksOnShutdown 设置为 True 来验证所有对象是否确实被销毁且没有内存泄漏。作为反向测试，程序中有一个按钮会导致泄漏，该泄漏会在程序终止时被捕获。

## 添加隐式转换

因此，使用智能指针记录，我们已经消除了对 Free 调用的需求，进而也消除了对 try-finally 块的需求，但仍需编写（并记住编写）相当多的代码。对智能指针类的一个扩展是包含一个 Implicit 转换运算子，它提供将目标对象赋值给智能指针的功能：

```
class operator TSmartPointer<T>.Implicit(AValue: T): TSmartPointer<T>;
begin
  Result := TSmartPointer<T>.Create(AValue);
end;
```

有了这段代码（并利用 `Value` 字段），我们现在可以编写更紧凑的代码版本，例如：

```
var
  smartP: TSmartPointer<TStringList>;
begin
  smartP := TStringList.Create;
  smartP.Value.Add('foo');
  Show ('Count: ' + IntToStr (smartP.Value.Count));
```

作为替代方案，我们可以使用 TStringList 变量，并使用复杂的构造函数来初始化智能指针记录，即使没有对它的显式引用：

```
var
  sl: TStringList;
begin
  sl := TSmartPointer<TStringList>.
    Create(TStringList.Create).Value;
  sl.Add('foo');
  Show ('Count: ' + IntToStr (sl.Count));
```

既然我们已经走上这条路，也可以定义相反的转换，并使用强制转换表示法而不是 Value 属性：

```
class operator TSmartPointer<T>.Implicit(AValue: T): TSmartPointer<T>;
begin
  Result := TSmartPointer<T>.Create(AValue);
end;
```

```
var
  smartP: TSmartPointer<TStringList>;
begin
  smartP := TStringList.Create;
  TStringList(smartP).Add('foo2');
```

现在，您可能还注意到，我在上面的代码中一直使用伪构造函数，但记录不需要它。我们只需要一种方法来初始化内部对象，可能在首次使用时调用其构造函数。我们无法测试内部对象是否已 ASSIGNED，因为记录（与类不同）不会初始化为零。但是，我们可以对已初始化的接口变量执行该测试。

## 添加自动创建

智能指针记录类型的额外代码是一个重载的 create 过程（它不能是构造函数，因为无参数构造函数对记录不合法）以及 Value 属性的延迟初始化：

```
procedure TSmartPointer<T>.Create;
begin
  TSmartPointer<T>.Create (T.Create);
end;
```

```
function TSmartPointer<T>.GetValue: T;
begin
  if not Assigned(FFreeTheValue) then
    self := TSmartPointer<T>.Create (T.Create);
  Result := FValue;
end;
```

有了这段代码，我们现在有多种使用智能指针的方式，包括不释放它，甚至不显式创建它：

```
var
  smartP: TSmartPointer<TStringList>;
begin
  SmartP.Value.Add ('foo');
  Show ('Count: ' + IntToStr (smartP.Value.Count));
end;
```

上述方法创建一个字符串列表并在末尾释放它，这听起来确实与 Object Pascal 开发者习惯的标准编码模式有很大偏离。这只是使用泛型处理非集合代码的一个特定场景。

## 完整的智能指针代码

不过，为了结束本节，让我列出我经过多次迭代构建的智能指针泛型记录的完整源代码：

```
type
  TSmartPointer<T: class, constructor> = record
    strict private
      FValue: T;
      FFreeTheValue: IInterface;
    function GetValue: T;
    private
      type
        TFreeTheValue = class (TInterfacedObject)
          private
            fObjectToFree: TObject;
          public
            constructor Create(anObjectToFree: TObject);
            destructor Destroy; override;
        end;
    public
      constructor Create(AValue: T); overload;
      procedure Create; overload;
      class operator Implicit(AValue: T): TSmartPointer<T>;
```




class operator Implicit(smart: TSmartPointer <T>): T;
property value: T read GetValue;
end;

本节中提到的完整代码和一些用法模式位于 SmartPointers 项目中。现在，我并不主张经常使用这种类型的代码，而是更标准的内存管理技术。本书这一节的原因是为了突出 Object Pascal 的深度，这使得可以编写一些非常复杂和强大的代码，例如本节中解释的智能指针实现。

## 带泛型的协变返回类型

一般来说，在 Object Pascal（以及大多数其他静态面向对象语言）中，一个方法可以返回一个类的对象，但你不能在派生类中将其重写为返回派生类对象。这种相当常见的做法称为“协变返回类型”，并由 C++ 等一些语言显式支持。

## 关于动物、狗和猫

从编码角度来看，如果 TDog 继承自 TAnimal，我希望拥有以下方法：

```
function TAnimal.Get (name: string): TAnimal;
function TDog.Get (name: string): TDog;
```

然而，在 Object Pascal 中，你不能拥有返回值不同的虚函数，也不能仅基于返回类型进行重载，只能在使用不同参数时进行重载。让我展示一个简单演示的完整代码。涉及的三个类如下：

```
type
TAnimal = class
private
FName: string;
procedure SetName(const Value: string);
public
property Name: string read FName write SetName;
public
class function Get (const aName: string): TAnimal;
function ToString: string; override;
end;

TDog = class (TAnimal)
end;
TCat = class (TAnimal)
end;
```

一旦你注意到类函数实际上用于创建新对象（内部调用构造函数），这两个方法的实现就非常简单。原因是我不想直接创建构造函数，这是一种更通用的技术，其中一个类的方法可以创建其他类（或类层次结构）的对象。代码如下：

```
class function TAnimal.Get(const aName: string): TAnimal;
begin
  Result := Create;
  Result.fName := aName;
end;
function TAnimal.ToString: string;
begin
  Result := 'This ' + Copy (ClassName, 2, maxint) +
    ' is called ' + FName;
end;
```

现在我们可以通过编写以下代码来使用该类，但我不太喜欢这种做法，因为我们需要将结果强制转换回适当的类型：

```
var
  aCat: TCat;
begin
  aCat := TCat.Get('Matisse') as TCat;
  Memo1.Lines.Add (aCat.ToString);
  aCat.Free;
```

同样，我希望能够将 TCat.Get 返回的值赋给 TCat 类的引用，而无需显式转换。我们该如何做到呢？

## 具有泛型结果的方法

结果表明，泛型可以帮助我们解决这个问题。不是泛型类型（这是最常用的泛型形式），而是针对非泛型类型的泛型方法（本章前面已讨论过）。我可以添加到 Animal 类的是一个带泛型类型参数的方法，例如：

```
class function GetAs<T: class> (const aName: string): T;
```

此方法需要一个泛型类型参数，该参数必须是类（或实例类型），并返回该类型的对象。示例实现如下：

```
class function TAnimal.GetAs<T>(const aName: string): T;
var
res: TAnimal;
begin
  res := Get (aName);
  if res.InheritsFrom (T) then
    Result := T(res)
  else
    Result := nil;
end;
```

现在我们可以创建一个实例并使用它，省略 *as* 转换，尽管我们仍然需要将类型作为参数传递：

```
var
  aDog: TDog;
begin
  aDog := TDog.GetAs<TDog>('Pluto');
  Memo1.Lines.Add (aDog.ToString);
  aDog.Free;
```

## 返回不同类的派生对象

当返回同一类的对象时，可以使用构造函数来替换此代码。但使用泛型来获取协变返回类型实际上更加灵活。事实上，我们可以使用它来返回不同类或类层次结构的对象：

```
type
  TAnimalShop = class
    class function GetAs<T: TAnimal, constructor> (
      const aName: string): T;
    end;
```

> 这样的类用于创建不同类的对象（或多个对象，具体取决于参数或状态），通常被称为“类工厂”。

现在我们可以使用特定的类构造函数（在类本身中这是不可能的），并且必须指定构造函数约束，以便能够在泛型方法内部创建给定类的对象：

```
class function TAnimalShop.GetAs<T>(const aName: string): T;
var
  res: TAnimal;
begin
  res := T.Create;
  res.Name := aName;
  if res.InheritsFrom (T) then
    Result := T(res)
else
    Result := nil;
end;
```

请注意，现在在调用时不需要重复两次类类型：

```
aDog := TAnimalShop.GetAs<TDog>('Pluto');
```

## 15: 匿名方法

Object Pascal 语言同时包含过程类型（即声明过程和函数指针的类型）和方法指针（即声明方法指针的类型）。

注意 如果您想了解更多信息，过程类型在第 4 章中有所介绍，而事件和方法指针类型在第 10 章中有所描述。

虽然您可能很少直接使用它们，但这些是每个开发者都会使用的 Object Pascal 关键特性。事实上，方法指针类型是组件和可视控件中事件处理程序的基础：每次您声明一个事件处理程序时，即使是简单的 `Button1Click`，您实际上也在声明一个方法，该方法将使用方法指针连接到一个事件（在此例中为 `OnClick` 事件）。

匿名方法通过允许您将方法的实际代码作为参数传递（而不是定义在其他地方的方法名称）来扩展此功能。不过，这并非唯一的区别。使匿名方法与其他技术截然不同的是它们管理局部变量生命周期的方式。

上述定义与许多其他语言（例如 JavaScript）中称为闭包的功能相匹配。如果 Object Pascal 的匿名方法实际上是闭包，那么该语言为何使用不同的术语来指代它们呢？原因在于不同语言使用这两个术语，而 Embarcadero 生产的 C++ 编译器将 Object Pascal 称为事件处理程序的功能称为 closures（因此，如果同一个名称对应不同的功能，将会令人困惑）。

匿名方法以不同形式和不同名称在许多编程语言中存在多年，尤其是动态语言。我曾在 JavaScript 中广泛使用过闭包，特别是 jQuery 库和 AJAX 调用。C# 中对应的功能称为匿名委托。

但在此我不想花太多时间比较各种编程语言中的闭包及相关技术，而是想详细描述它们在 Object Pascal 中的工作原理。

**注意** 从非常高的角度来看，泛型允许针对类型参数化代码，匿名方法允许针对方法参数化代码。

## 匿名方法的语法和语义

Object Pascal 中的匿名方法是一种机制，用于*在表达式上下文中创建方法值*。这是一个相当晦涩的定义，但相当精确，因为它强调了与方法指针的关键区别，即*表达式上下文*。不过，在进入此话题之前，让我从一个非常简单的代码示例开始（该示例包含在 `AnonymFirst` 应用程序项目中，与本节中大部分其他代码片段一起）。

这是匿名方法类型的声明，由于 Object Pascal 是一种强类型语言，因此你需要提供此声明：

```
type
TIntProc = reference to procedure (n: Integer);
```

这与方法引用类型的区别仅在于声明中使用的关键字：

```
type
```



```
TIntMethod = procedure (n: Integer) of object;
```

## 匿名方法变量

一旦你有了匿名方法类型，在最简单的情况下，可以声明此类型的变量，赋予一个类型兼容的匿名方法，并通过变量调用该方法。

```
procedure TFormAnonymousFirst.btnSimpleVarClick(
  Sender: TObject);
var
  anIntProc: TIntProc;
begin
  anIntProc :=
    procedure (n: Integer)
    begin
      Memo1.Lines.Add (IntToStr (n));
    end;
  anIntProc (22);
end;
```

注意为变量赋予带有内联代码的实际过程所使用的语法。

## 匿名方法参数

作为一个更有趣的例子（语法甚至更令人惊讶），我们可以将匿名方法作为参数传递给函数。假设你有一个接受匿名方法参数的函数：

```
procedure callTwice (value: Integer;
  anIntProc: TIntProc);
begin
  anIntProc (value);
  Inc (value);
  anIntProc (value);
end;
```

该函数会用两个连续的整数值（即传入的参数和紧随其后的值）分别调用两次作为参数传递的方法。你通过向函数传递一个实际的匿名方法来调用它，其中包含直接内联的代码，看起来令人惊讶：

```
procedure TFormAnonymousFirst.btnProcParamClick(
  Sender: TObject);
begin
  CallTwice (48,
    procedure (n: Integer)
    begin
      Show (IntToHex (n, 4));
    end;
  CallTwice (100,
    procedure (n: Integer)
    begin
      Show (FloatToStr(sqrt(n)));
    end,
  end;
```

从语法角度来看，请注意作为参数传递的过程位于括号内，且不以分号结尾。该代码的实际效果是分别用48和49调用IntToHex，并对100和101的平方根调用FloatToStr，产生以下输出：

```
0030
0031
10
10.0498756211209
```

## 使用局部变量

我们本可以使用方法指针实现相同的效果，尽管语法不同且可读性较差。使匿名方法明显不同的是它们引用调用方法局部变量的方式。请考虑以下代码：

```
procedure TFormAnonymousFirst.btnLocalValClick(
  Sender: TObject);
var
  aNumber: Integer;
begin
  aNumber := 0;
  CallTwice (10,
    procedure (n: Integer)
    begin
      Inc (aNumber, n);
      Show (IntToStr (aNumber));
    end;
  end;
```

这里，仍然传递给callTwice过程的方法使用了局部参数n，但也使用了调用它的上下文中的局部变量aNumber。效果如何？匿名方法的两次调用将修改局部变量，向其中添加参数，第一次是10，第二次是11。aNumber的最终值将是21。

## 扩展局部变量的生命周期

前一个示例展示了一个有趣的效果，但在一系列嵌套函数调用中，你可以使用局部变量这一事实并不那么令人惊讶。然而，匿名方法的强大之处在于它们可以使用局部变量，并且可以将其生命周期延长至需要时为止。一个示例比冗长的解释更能说明问题。

> 从稍微技术性的角度来看，匿名方法在创建时会将其使用的变量和参数复制到堆中，并保持它们存活，只要特定的匿名方法实例存在即可。

我使用类完成向AnonymousFirst应用程序项目的TFormAnonymousFirst窗体类添加了一个匿名方法指针类型的属性（实际上，就是我在项目所有代码中使用的同一种匿名方法指针类型）：

```
private
  FAnonMeth: TIntProc;
public
  procedure SetAnonMeth(const Value: TIntProc);
  property AnonMeth: TIntProc
    read FAnonMeth write SetAnonMeth;
end;
```

然后我在程序窗体上添加了两个按钮。第一个按钮将属性保存为一个使用局部变量的匿名方法（大致类似于之前的btnLocalValClick方法）：

```
procedure TFormAnonymousFirst.btnStoreClick(
  Sender: TObject);
var
  aNumber: Integer;
begin
  aNumber := 3;
  AnonMeth :=
    procedure (n: Integer)
    begin
      Inc (aNumber, n);
      Show (IntToStr (aNumber));
    end;
end;
```

当此方法执行时，匿名方法不会被执行，只会被存储。局部变量aNumber被初始化为3，未被修改，随着方法终止而超出局部作用域并被释放。至少，这是你从标准Object Pascal代码中所期望的。

我为这个特定步骤添加到窗体上的第二个按钮会调用存储在AnonMeth属性中的匿名方法：

```
procedure TFormAnonymousFirst.btnCallClick(Sender: TObject);
begin
  if Assigned (AnonMeth) then
    begin
      CallTwice (2, AnonMeth);
    end;
  end;
```

当此代码执行时，它会调用一个匿名方法，该方法使用一个不再位于堆栈上的方法的局部变量aNumber。然而，由于匿名方法会捕获其执行上下文，该变量仍然存在，并且只要该匿名方法的给定实例（即对该方法的引用）存在，就可以使用它。

作为进一步的证明，请执行以下操作。按一次Store按钮，按两次Call按钮，你会看到正在使用同一个被捕获的变量：

```
5
8
10
13
```

注意 之所以出现这个序列，是因为值从3开始，每次调用CallTwice都会先将其参数（即2）传递给匿名方法，然后在递增后再次传递（即第二次传递3）。

现在再按一次Store按钮，然后再按一次Call按钮。会发生什么？为什么局部变量的值被重置了？通过赋予一个新的匿名方法实例，旧的匿名方法（连同其自身的执行上下文）被删除，并捕获一个新的执行上下文，其中包括局部变量的一个新实例。完整的序列 Store – Call – Call – Store – Call 产生：

```
5
8
10
13
15
8
```

正是这种行为的含义（类似于其他一些语言所做的），使匿名方法成为一种极其强大的语言特性，你可以使用它来实现过去根本不可能实现的事情。

## 匿名方法的幕后实现

如果变量捕获特性是匿名方法中最相关的特性之一，那么在我们关注一些实际示例之前，还有几种值得探讨的技术。不过，如果你是匿名方法的新手，可能希望跳过这个相当高级的章节，并在第二次阅读时再回来。

### （可能）缺失的括号

请注意，在上面的代码中，我使用AnonMeth符号来引用匿名方法，而不是调用它。要调用它，我应该输入：

```
AnonMeth (2);
```

区别很明显；我需要传递一个适当的参数来调用该方法。对于无参数的匿名方法，事情会稍微令人困惑一些。如果你声明：

```
type
TAnyProc = reference to procedure;
var
AnyProc: TAnyProc;
```

对AnyProc的调用后面必须跟空括号，否则编译器会认为你试图获取该方法（其地址）而不是调用它：

```
AnyProc ();
```

当你调用一个返回匿名方法的函数时，也会发生类似的情况，如下面取自通常的AnonymousFirst应用程序项目的示例所示：

```
function GetShowMethod: TIntProc;
var
x: Integer;
begin
x := Random (100);
ShowMessage ('New x is ' + IntToStr (x));
Result :=
procedure (n: Integer)
begin
x := x + n;
ShowMessage (IntToStr (x));
end;
end;
```

现在问题是，如何调用它？如果你简单地调用

```
GetShowMethod;
```

它可以编译和执行，但它所做的只是调用匿名方法赋值代码，丢弃函数返回的匿名方法。

如何调用实际的匿名方法并向其传递参数？一个选项是使用临时匿名方法变量：

```
var
  ip: TIntProc;
begin
  ip := GetShowMethod();
  ip (3);
end;
```

请注意，在这种情况下，GetShowMethod调用后面的括号。如果你省略它们（这是标准的Pascal做法），你会得到以下错误：

```
E2010 Incompatible types: 'TIntProc' and 'Procedure'
```

没有括号，编译器会认为你想要将GetShowMethod函数本身，而不是其结果，赋值给ip方法指针。不过，在这种情况下使用临时变量可能不是最佳选择，因为它会使代码变得不自然地复杂。一个简单的调用

```
GetShowMethod(3);
```

无法编译，因为你不能向该方法传递参数。你需要在第一次调用中添加空括号，并向生成的匿名方法添加Integer参数。奇怪的是，你可以写：

```
GetShowMethod(3);
```

另一种解决方案是使用匿名方法的内部实现，并调用编译器添加的低级Invoke方法（在这种情况下，你可以省略空括号）：

```
GetShowMethod.Invoke (3);
```

## 匿名方法实现

这个Invoke方法是什么？匿名方法实现的幕后发生了什么？编译器为匿名方法生成的实际代码基于接口，包含一个名为Invoke的单个调用方法，加上通常的引用计数支持（这对于确定匿名方法及其捕获的上下文的生命周期很有用）。

如果你使用代码完成，可以在编辑器中看到这些接口方法，如图15.1所示。





![](img/47bdac4d840fa912ac17517f9e6c54fe_445_0.png)

深入了解内部细节可能非常复杂，且价值有限。可以肯定的是，该实现非常高效（从速度角度来看），并且每个匿名方法大约需要 500 个额外字节。

换句话说，Object Pascal 中的方法引用是通过一种特殊的单方法接口实现的，该接口包含一个由编译器生成的方法，其签名与所实现的方法引用相同。该接口利用引用计数来实现自动释放。

> 注意 尽管在实际中匿名方法使用的接口看起来与其他接口无异，但编译器会区分这些特殊接口，因此你不能在代码中混用它们。

除了这个隐藏接口之外，每次调用匿名方法时，编译器都会创建一个隐藏对象，该对象包含方法实现以及捕获调用上下文所需的数据。这就是每次调用该方法时都能获得一组新的捕获变量的原因。

## 即用型引用类型

每次将匿名方法用作参数时，都需要定义相应的引用指针数据类型。为了避免局部类型的泛滥，Object Pascal 在 System.SysUtils 单元中提供了一系列即用型引用指针类型。如下面的代码片段所示，这些类型定义大多使用参数化类型，因此通过单个泛型声明，你可以为每种可能的数据类型获得不同的引用指针类型：

```
type
  TProc = reference to procedure;
  TProc<T> = reference to procedure (Arg1: T);
  TProc<T1,T2> = reference to procedure (
    Arg1: T1; Arg2: T2);
  TProc<T1,T2,T3> = reference to procedure (
    Arg1: T1; Arg2: T2; Arg3: T3);
  TProc<T1,T2,T3,T4> = reference to procedure (
   Arg1: T1; Arg2: T2; Arg3: T3; Arg4: T4);
```

使用这些声明，你可以定义接受匿名方法参数的过程，如下所示：

```
procedure UseCode (proc: TProc);
function Dothis (proc: TProc): string;
function Dothat (procInt: TProc<Integer>): string;
```

在第一种和第二种情况下，你传递一个无参数的匿名方法；在第三种情况下，你传递一个带单个 Integer 参数的方法：

```
UseCode (
  procedure
  begin
  end;
)
strRes := DoThat (
  procedure (I: Integer)
  begin
  end;
);
```

同样，System.SysUtils 单元定义了一组带有泛型返回值的匿名方法类型：

```
type
  TFunc<TResult> = reference to function: TResult;
  TFunc<T,TResult> = reference to function (
    Arg1: T): TResult;
  TFunc<T1,T2,TResult> = reference to function (
    Arg1: T1; Arg2: T2): TResult;
  TFunc<T1,T2,T3,TResult> = reference to function (
    Arg1: T1; Arg2: T2; Arg3: T3): TResult;
  TFunc<T1,T2,T3,T4,TResult> = reference to function (
    Arg1: T1; Arg2: T2; Arg3: T3; Arg4: T4): TResult;
  TPredicate<T> = reference to function (
    Arg1: T): Boolean;
```

这些定义非常广泛，因为你可以为最多四个参数和一个返回类型使用无数种数据类型组合。最后一个定义与第二个非常相似，但对应一种非常常见的特定情况：一个接受泛型参数并返回布尔值的函数。

## 现实世界中的匿名方法

乍一看，要完全理解匿名方法的强大之处以及能够从中受益的场景并不容易。因此，与其提供更多晦涩难懂的语言示例，不如我决定专注于那些具有实际影响并可作为进一步探索起点的示例。

## 匿名事件处理程序

Object Pascal 的一个显著特点是其使用方法指针实现事件处理程序。匿名方法可以用于为事件附加新行为，而无需声明单独的方法并捕获方法的执行上下文。这样可以避免向窗体添加额外字段来在方法之间传递参数。

以示例（AonButton 应用程序项目）为例，我为按钮添加了一个匿名单击事件，声明了适当的方法指针类型，并为自定义按钮类（使用插入类定义）添加了新的事件处理程序：

```
type
  TAnonNotify = reference to procedure (Sender: TObject);

  // interposer class
  TButton = class (FMX.StdCtrls.TButton)
  private
    FAnonClick: TAnonNotify;
    procedure SetAnonClick(const Value: TAnonNotify);
  public
    procedure Click; override;
  public
    property AnonClick: TAnonNotify
      read FAnonClick write SetAnonClick;
  end;
```

**注意** 插入类是一个与其基类同名的派生类。之所以可以拥有同名的两个类，是因为这两个类位于不同的单元中，因此它们的全名（unitname.classname）不同。声明插入类非常方便，因为你可以直接将 Button 控件放置在窗体上并为其附加额外行为，而无需在 IDE 中安装新组件并用新类型替换窗体上的控件。你需要记住的唯一诀窍是，如果插入类的定义在单独的单元中（而不是像本简单示例中那样在窗体单元中），则该单元必须列在 uses 语句中，位于定义基类的单元之后。

这个类的代码相当简单，因为 setter 方法保存新指针，而 click 方法在执行标准处理（即，如果可用，则调用 OnClick 事件处理程序）之前调用它：

```
procedure TButton.SetAnonClick(const Value: TAnonNotify);
begin
  FAnonClick := Value;
end;

procedure TButton.Click;
begin
  if Assigned (FAnonClick) then
    FAnonClick (Self)
    inherited;
end;
```

如何使用这个新的事件处理程序？基本上你可以将匿名方法分配给它：

```
procedure TFormAnonButton.btnAssignClick(
Sender: TObject);
begin
  btnInvoke.AnonClick :=
  procedure (Sender: TObject)
  begin
    Show ((Sender as TButton).Text);
  end;
end;
```

现在这看起来相当没意义，因为使用标准事件处理程序方法也能轻松实现相同效果。不过，下面的示例开始有所不同，因为匿名方法通过引用 Sender 参数，捕获了分配事件处理程序的组件的引用。

这可以通过先将其临时分配给局部变量来实现，因为匿名方法的 Sender 参数会隐藏 btnKeepRefClick 方法的 Sender 参数。

```
procedure TFormAnonButton.btnKeepRefClick(
Sender: TObject);
var
  aCompRef: TComponent;
begin
  aCompRef := Sender as TComponent;
  btnInvoke.AnonClick :=
    procedure (Sender: TObject)
    begin
      Show ((Sender as TButton).Text +
        ' assigned by ' + aCompRef.Name);
    end;
  end;
```

当你按下 btnInvoke 按钮时，你将看到其标题以及分配匿名方法处理程序的组件的名称。

## 计时匿名方法

开发人员经常向现有例程添加计时代码来比较其相对速度。假设你有两段代码片段，并希望通过执行数百万次来比较它们的速度，你可以编写以下代码，这取自第 6 章的 LargeString 应用程序项目：

```
procedure TForm1.Button1Click(Sender: TObject);
var
  str1, str2: string;
  I: Integer;
  tl: TStopwatch;
begin
  str1 := 'Marco ';
  str2 := 'Cantu ';

  tl := TStopwatch.StartNew;
  for I := 1 to MaxLoop do
    str1 := str1 + str2;

  tl.Stop;
  Show('Length: ' + str1.Length.ToString);
  Show('Concatenation: ' + tl.ElapsedMilliseconds.ToString);
end;
```

第二个方法有类似的代码，但使用了 TStringBuilder 类而不是简单的连接。现在我们可以利用匿名方法来创建计时骨架，并将特定代码作为参数传递，就像我在 AnonymousStrings 应用程序项目中的更新代码版本所做的那样。

与其反复编写计时代码，不如编写一个带有计时代码的函数，通过无参数匿名方法来调用代码片段：

```
function TimeCode (nLoops: Integer; proc: TProc): string;
var
  tl: TStopwatch;
```





I: Integer;
begin
  t1 := TStopwatch.StartNew;
  for I := 1 to nLoops do
  begin
    proc;
    t1.Stop;
    Result := t1.ElapsedMilliseconds.ToString;
  end;
end;

procedure TForm1.Button1Click(Sender: TObject);
var
  str1, str2: string;
begin
  str1 := 'Marco ';
  str2 := 'Cantu ';
  Show('Concatenation: ' +
    TimeCode(MaxLoop,
    procedure
    begin
      str1 := str1 + str2;
    end);
  Show('Length: ' + str1.Length.ToString);
end;

请注意，不过，如果你执行标准版本和基于匿名方法的版本，你会得到略有不同的输出，匿名方法版本大约有 10% 的性能损耗。原因是，程序不是直接执行本地代码，而是需要对匿名方法实现进行虚拟调用。由于这种差异是一致的，测试代码无论如何都很有意义。

## 线程同步

在需要更新用户界面的多线程应用程序中，如果没有同步机制，你不能访问属于全局线程的可视组件（或内存对象）的属性。事实上，Object Pascal 的可视组件库不是线程安全的（大多数用户界面库也是如此）。两个线程同时访问一个对象可能会危及其状态。

Object Pascal 中 TThread 类提供的经典解决方案是调用一个特殊方法 Synchronize，将另一个方法（即要安全执行的方法）的引用作为参数传递。第二个方法不能有参数，因此常见的做法是向线程类添加额外字段，以在方法之间传递信息。

作为实际示例，我在《Mastering Delphi 2005》一书中编写了一个 webFind 应用程序（一个通过 HTTP 在 Google 上运行搜索并从页面 HTML 中提取结果链接的程序），包含以下线程类：

```pascal
type
  TFindWebThread = class(TThread)
protected
  Addr, Text, Status: string;
  procedure Execute; override;
  procedure AddToList;
  procedure ShowStatus;
  procedure HtmlToList;
  procedure HtmlToList;
  procedure HttpWork(Sender: TObject;
    AWorkMode: TWorkMode; AWorkCount: Int64);
public
  strUrl: string;
  strRead: string;
end;
```

这三个受保护的字符串字段和一些额外方法是为了支持与用户界面的同步而引入的。例如，挂钩到内部 TIdHttp 对象（一个支持 HTTP 协议客户端的 Indy 组件）的事件上的 HttpWork 事件处理程序，以前有以下代码，用于调用 ShowStatus 方法：

```pascal
procedure TFindWebThread.HttpWork(Sender: TObject;
  AWorkMode: TWorkMode; AWorkCount: Int64);
begin
  Status := 'Received ' + IntToStr(AWorkCount) +
    ' for ' + strUrl;
  Synchronize(ShowStatus);
end;
```

```pascal
procedure TFindWebThread.ShowStatus;
begin
  Form1.StatusBar1.SimpleText := Status;
end;
```

Object Pascal RTL 的 Synchronize 方法有两个不同的重载定义：

```pascal
type
  TThreadMethod = procedure of object;
  TThreadProcedure = reference to procedure;

TThread = class
  ...
  procedure Synchronize(AMethod: TThreadMethod); overload;
  procedure Synchronize(AThreadProc: TThreadProcedure); overload;
```

因此，我们可以删除 Status 文本字段和 ShowStatus 函数，并使用新版本的 Synchronize 和匿名方法重写 HttpWork 事件处理程序：

```pascal
procedure TFindWebThreadAnon.HttpWork(Sender: TObject;
  AWorkMode: TWorkMode; AWorkCount: Int64);
begin
  Synchronize(
  procedure
  begin
    Form1.StatusBar1.SimpleText :=
      'Received ' + IntToStr(AWorkCount) + ' for ' + strUrl;
  end);
end;
```

在类的代码中始终使用相同的方法，线程类变为以下内容（你可以在随本书源代码提供的 webFind 应用程序项目版本中找到这两个线程类）：

```pascal
type
  TFindWebThreadAnon = class(TThread)
protected
  procedure Execute; override;
  procedure GrabHtml;
  procedure HtmlToList;
  procedure HttpWork(Sender: TObject;
    AWorkMode: TWorkMode; AWorkCount: Int64);
public
  strUrl: string;
  strRead: string;
end;
```

使用匿名方法简化了线程同步所需的代码，因为你可以避免使用临时字段。

> note 匿名方法与线程有很多关系，因为线程用于运行一些代码，而匿名方法表示代码。这就是为什么 TThread 类支持使用它们，Parallel Programming Library（在 TParallel.For 和 To 中定义 TTask）也是如此。由于研究多线程远远超出了本章的范围，我不会在这方面添加更多示例。不过，我将在下一个示例中使用另一个线程，因为在进行 HTTP 调用时，这通常是一个要求。

## Object Pascal 中的 AJAX

本节的最后一个示例，AnonAjax 应用程序演示，是我最喜欢的匿名方法示例之一（即使有点极端）。原因是，我在使用 jQuery 库编写 AJAX 应用程序时，学习了在 JavaScript 中使用闭包（或匿名方法）。

> note AJAX 缩写代表 Asynchronous JavaScript XML，因为这最初是从浏览器进行 Web 服务调用时使用的格式。随着这项技术变得更加流行和普及，Web 服务转向 REST 架构和 JSON 格式，AJAX 这个术语有点淡出了，取而代之的是 REST。

AjaxCall 全局函数生成一个线程，并向线程传递一个在完成时执行的匿名方法。该函数只是线程构造函数的一个包装器：

```pascal
type
  TAjaxCallback = reference to procedure(ResponseContent: TStringStream);
procedure AjaxCall(const strUrl: string; ajaxCallback: TAjaxCallback);
begin
  TAjaxThread.Create(strUrl, ajaxCallback);
end;
```

所有代码都在 TAjaxThread 类中，这是一个线程类，带有内部 Indy HTTP 客户端组件，用于异步访问给定 URL：

```pascal
type
  TAjaxThread = class(TThread)
private
  FIdHttp: TIdHttp;
  fUrl: string;
  fAjaxCallback: TAjaxCallback;
protected
  procedure Execute; override;
public
  constructor Create(const strUrl: string; ajaxCallback: TAjaxCallback);
  destructor Destroy; override;
end;
```

构造函数进行一些初始化，将其参数复制到线程类的相应本地字段，并创建 FIdHttp 对象。该类的核心在于其 Execute 方法，该方法执行 HTTP 请求，将结果保存在一个流中，该流随后被重置并传递给回调函数——即匿名方法：

```pascal
procedure TAjaxThread.Execute;
var
  aResponseContent: TStringStream;
begin
  aResponseContent := TStringStream.Create;
  try
    FIdHttp.Get(fUrl, aResponseContent);
    aResponseContent.Position := 0;
    fAjaxCallback(aResponseContent);
  finally
    aResponseContent.Free;
  end;
end;
```

作为其用法示例，AnonAjax 应用程序项目有一个按钮，用于将网页内容复制到 Memo 控件（在开头添加请求的 URL）：

```pascal
procedure TFormAnonAjax.btnReadClick(Sender: TObject);
begin
  AjaxCall(edUrl.Text,
  procedure(aResponseContent: TStringStream)
  begin
    Memo1.Lines.Text := aResponseContent.DataString;
    Memo1.Lines.Insert(0, 'From URL: ' + edUrl.Text);
  end);
end;
```

HTTP 请求完成后，你可以对其进行任何想要的处理。

另一个示例是从 HTML 文件中提取链接（以类似之前介绍的 webFind 应用程序的方式）。同样，为了使此函数灵活，它将要为每个链接执行的匿名方法作为参数：

```pascal
type
  TLinkCallback = reference to procedure(
    const strLink: string);
procedure ExtractLinks(strData: string; procLink: TLinkCallback);
var
  strAddr: string;
  nBegin, nEnd: Integer;
begin
  strData := LowerCase(strData);
  nBegin := 1;
  repeat
    nBegin := PosEx('href=', strData, nBegin);
    if nBegin <> 0 then
    begin
      // find the end of the HTTP reference
      nBegin := nBegin + 6;
      nEnd := PosEx('"', strData, nBegin);
      strAddr := Copy(strData, nBegin, nEnd - nBegin);
      // move on
      nBegin := nEnd + 1;
      // execute anon method
      procLink(strAddr);
    end;
  end;
end;
```




until nBegin = 0;
end;

如果将此函数应用于 AJAX 调用的结果，并提供进一步的处理方法，您将得到两个嵌套的匿名方法调用，如 AnonAjax 应用程序项目中的第二个按钮所示：

```
procedure TFormAnonAjax.btnLinksClick(Sender: TObject);
begin
  AjaxCall (edUrl.Text,
    procedure (aResponseContent: TStringStream)
    begin
      ExtractLinks(aResponseContent.DataString,
        procedure (const aUrl: string)
        begin
          Memo1.Lines.Add (aUrl + ' in ' + edUrl.Text);
        end);
      end;
    end);
end;
```

在这种情况下，Memo 控件将接收一组链接，而不是返回页面的 HTML。上述链接提取例程的一个变体是图像提取例程。ExtractImages 函数会获取返回的 HTML 文件中 img 标签的源（src），并调用另一个 TLinkCallback 兼容的匿名方法（有关函数详细信息，请参阅源代码）。

现在您可以设想打开一个 HTML 页面（使用 AjaxCall 函数），提取图像链接，然后再次使用 AjaxCall 来获取实际图像。这意味着使用三重嵌套闭包，在一些 Object Pascal 程序员可能难以读懂的代码结构中（需要一段时间才能习惯！），但这无疑非常强大且富有表现力：

```
procedure TFormAnonAjax.btnImagesClick(Sender: TObject);
var
  nHit: Integer;
begin
  nHit := 0;
  AjaxCall (edUrl.Text,
    procedure (aResponseContent: TStringStream)
    begin
      ExtractImages(aResponseContent.DataString,
        procedure (const aUrl: string)
        begin
          Inc (nHit);
          Memo1.Lines.Add (IntToStr (nHit) + '.' +
            aUrl + ' in ' + edUrl.Text);
          if nHit = 1 then // load the first
            AjaxCall (aUrl,
              procedure (aResponseContent: TStringStream)
              begin
                // load image of the current type only
                Image1.Picture.Graphic.
                  LoadFromStream(aResponseContent);
                end;
                end;
                end;
                end;
                end;
                end;
              end;
            end);
          end;
        end;
      end;
    end);
end;
```

> **注意** 这段代码片段是我 2008 年 9 月的一篇博客文章“匿名，匿名，匿名”的主题，吸引了一些评论，如您在 http://blog.marcocantu.com/blog/anonymous_3.html 上所见：

除了图形仅在加载与图像组件中已有文件相同格式的文件时才能工作这一事实外，代码及其结果都令人印象深刻。

特别要注意编号序列，它基于对 nHit 局部变量的捕获。如果您快速连续按两次按钮，会发生什么？每个匿名方法都会得到 nHit 计数器的不同副本，并且它们可能会在列表中按乱序显示，第二个线程可能在第一个线程之前开始生成其输出。

## 16：反射与特性

传统上，Pascal 等强类型、静态类型语言的编译器在运行时提供的可用类型信息很少或没有。所有关于数据类型的信息仅在编译阶段可见。

Object Pascal 的第一个版本打破了这一传统，为使用特定编译器指令 published 标记的属性和其他类成员提供了运行时信息。该功能适用于使用特定设置 ($M+) 编译的类，它是 VCL 中 DFM 文件（以及 FireMonkey 库中的 FMX 文件）背后的流式传输机制的基础，也是您使用窗体和其他可视设计器的方式。当此功能在 Delphi 1 中首次提供时，这是一个完全新的想法，后来其他开发工具采用并以多种方式扩展了它。

首先，对类型系统进行了扩展（仅 Object Pascal 提供），以考虑 COM 中的方法发现和动态调用。Object Pascal 仍通过调度 ID、将方法应用于变体以及其他 COM 相关功能来支持这一点。最终，Object Pascal 中的 COM 支持扩展了其自身风格的运行时类型信息，但这远超语言书籍的范围。

托管环境（如 Java 和 .NET）的出现带来了一种非常广泛的运行时类型信息形式，编译器将详细的 RTTI 绑定到可执行模块，并可供使用这些模块的程序发现。这有揭示程序某些内部结构和增加模块大小的缺点，但它带来了新的编程模型，这些模型结合了动态语言的某些灵活性以及强类型语言的坚固结构和速度。

无论您是否喜欢（这确实是该功能引入时激烈辩论的主题），Object Pascal 正在朝着同一方向缓慢发展，采用广泛形式的 RTTI 标志着朝着该方向迈出了非常重要的一步。正如我们将看到的，您可以选择退出 RTTI，但如果不退出，您可以在应用程序中利用一些额外的功能。

该主题远非简单，因此我将分步进行。首先，我们将关注编译器内置的新扩展 RTTI 以及可用于探索它的 rtti 单元的新类。其次，我将介绍新的 TValue 结构和动态调用。第三，我将介绍自定义特性，这是一项与 .NET 对应物相平行的功能，可让您扩展编译器生成的 RTTI 信息。仅在本章的最后部分，我才会尝试回到扩展 RTTI 背后的原因，并探讨其使用的实际示例。

### 扩展 RTTI

Object Pascal 编译器默认会生成大量扩展 RTTI 信息。此运行时信息包括所有类型，包括类和所有其他用户定义的类型以及编译器预定义的核心数据类型，涵盖 published 字段以及 public 字段，甚至 protected 和 private 元素。这是为了能够深入任何对象的内部结构所必需的。

### 第一个示例

在查看编译器生成的信息以及访问这些信息的各种技术之前，让我直接进入结论，向您展示使用 RTTI 可以做什么。特定示例非常简化，也可以使用旧版 RTTI 编写，但它应该能让您了解我在说什么（还要考虑到并非所有 Object Pascal 开发人员都明确使用过传统 RTTI）。

假设您有一个带有按钮的窗体，如 RttiIntro 应用程序项目所示。您可以编写以下代码来读取控件的 Text 属性值：

```
uses
  Rtti;

procedure TFormRttiIntro.btnInfoClick(Sender: TObject);
var
  context: TRttiContext;
begin
  Show (context.
    GetType(TButton).
    GetProperty('Text').
    GetValue(Sender).ToString);
end;
```

该代码使用 TRttiContext 记录来引用 TButton 类型的信息，从该类型信息到属性的 RTTI 数据，再利用该属性数据引用属性的实际值，并将其转换为字符串。如果您想知道这是如何工作的，请继续阅读。我在这里要说明的是，这种方法现在不仅可以用于动态访问属性，还可以用于读取字段的值，包括 private 字段。

我们还可以更改属性的值，如 RttiIntro 应用程序项目中的第二个按钮所示：

```
procedure TFormRttiIntro.btnChangeClick(Sender: TObject);
var
  context: TRttiContext;
  aProp: TRttiProperty;
begin
  aProp := context.GetType(TButton).GetProperty('Text');
  aProp.SetValue(btnChange, stringOfChar (
    '*', random (10) + 1));
end;
```

此代码将 Text 替换为随机数量的星号。与上面的代码不同，它有一个指向属性 RTTI 信息的临时局部变量。既然您已经了解了我们正在做什么，让我们从头开始，检查编译器生成的扩展 RTTI 信息。





## 编译器生成的信息

你无需做任何事情即可让编译器将此额外信息添加到你的可执行程序中（无论其类型：应用程序、库、包等）。只需打开一个项目并编译它。默认情况下，编译器为所有字段（包括私有字段）以及公共和已发布的方法和属性生成扩展 RTTI。你可能会惊讶地发现，你会获得私有字段的 RTTI 信息，但这是动态操作（如二进制对象序列化和堆上对象跟踪）所必需的。

你可以根据一组设置矩阵来控制扩展 RTTI 的生成：一个轴是可见性，另一个轴是成员类型。下表显示了系统默认值：

| | 字段 | 方法 | 属性 |
|---|---|---|---|
| 私有 | x | | |
| 保护 | x | | |
| 公共 | x | x | x |
| 已发布 | x | x | x |

从技术上讲，四个可见性设置通过以下集合类型指示，该类型在 System 单元中声明：

```
type
  TVisibilityClasses = set of (vcPrivate,
    vcProtected, vcPublic, vcPublished);
```

为此集合有一些可直接使用的常量值，指示应用于 TObject 并默认由所有其他类继承的默认 RTTI 可见性设置：

```
const
  DefaultMethodRttiVisibility = [vcPublic, vcPublished];
  DefaultFieldRttiVisibility = [vcPrivate..vcPublished];
  DefaultPropertyRttiVisibility = [vcPublic, vcPublished];
```

编译器生成的信息由一个新指令 $RTTI 控制，该指令具有一个状态，指示设置是针对给定类型还是也针对其后代（EXPLICIT 或 INHERITED），后跟三个说明符以设置方法、字段和属性的可见性。System 单元中应用的默认值为：

```
{$RTTI INHERIT
  METHODS(DefaultMethodRttiVisibility)
  FIELDS(DefaultFieldRttiVisibility)
  PROPERTIES(DefaultPropertyRttiVisibility)}
```

要完全禁用类中所有成员的扩展 RTTI 生成，可以使用以下指令：

```
{$RTTI EXPLICIT METHODS([]) FIELDS([]) PROPERTIES([])}
```

> **注意** 你不能将 RTTI 指令放在单元声明之前，就像其他编译器指令那样，因为它取决于 System 单元中定义的设置。如果这样做，你会收到一条内部错误消息，这并不特别直观。无论如何，只需将其移至单元语句之后即可。

使用此设置时，请考虑它仅应用于你的代码，且无法完全移除，因为 RTL 和其他库类的 RTTI 信息已经编译到相应的 DCU 和包中。还要记住，$RTTI 指令不会对已发布类型生成的传统 RTTI 造成任何变化：无论 $RTTI 指令如何，这仍然会被生成。

> **注意** 可在 System.Rtti 单元中使用的 RTTI 处理类（将在即将到来的章节中介绍）会挂钩到传统 RTTI 及其 PTypeInfo 结构。

你可以使用此指令来停止为自己的类生成扩展 RTTI。在另一端，如果你愿意，也可以增加生成的 RTTI 数量，包括私有和保护的方法及属性（尽管这意义不大）。

将扩展 RTTI 信息添加到可执行文件的明显效果是文件会变大（主要缺点是分发的文件更大，因为额外的加载时间和内存占用并不那么重要）。现在你可以从程序的单元中移除 RTTI，如果你决定不在代码中使用 RTTI，这可能会产生积极影响……RTTI 是一种强大的技术，如你将在本章中看到，在大多数情况下，它值得付出额外的可执行文件大小。

## 弱链接和强链接类型

你还能做什么来减小程序的大小？实际上，你可以做些什么，即使其效果不会很大，但会是显著的。

在评估可执行文件中可用的 RTTI 信息时，请考虑编译器添加的内容，链接器可能会移除。默认情况下，程序中未编译的类和方法不会获得扩展 RTTI（这将相当无用），因为它们也不会获得基本 RTTI。在另一端，如果你希望包含并使所有扩展 RTTI 生效，你需要链接即使你在代码中未显式引用的类和方法。

有两个编译器指令可用于控制链接到可执行文件的信息。第一个（已完全记录）是 $weakLinkRTTI 指令。启用它后，对于程序中未使用的类型，类型本身及其 RTTI 信息都将从最终可执行文件中移除。

或者，你可以使用 $StrongLinkTypes 指令强制包含所有类型及其扩展 RTTI。对许多程序来说，效果很显著，程序大小几乎会增加一倍。

## RTTI 单元

如果为所有类型生成扩展 RTTI 是 Object Pascal 中反射的第一个支柱，那么第二个支柱就是能够以简单高层的方式导航这些信息，这要归功于 System.Rtti 单元。第三个支柱，正如我们稍后将看到的，是对自定义属性的支持。但让我一步步来。

传统上，Object Pascal 应用程序可以（并且仍然可以）使用 System.TypInfo 单元的函数来访问“已发布”的运行时类型信息。该单元定义了多个低级数据结构和函数（全部基于指针和记录），并附带几个高级例程来使事情变得容易一些。

相反，RTTI 单元使得使用扩展 RTTI 变得非常容易，提供了一组带有适当方法和属性的类。要访问各种对象，入口点是 TRttiContext 记录结构，它有四个方法来查找可用类型：

```
function GetType (ATypeInfo: Pointer): TRttiType; overload;
function GetType (AClass: TClass): TRttiType; overload;
function GetTypes: TArray<TRttiType>;
function FindType (const AQualifiedName: string): TRttiType;
```

如你所见，你可以传递一个类、从类型获得的 PTypeInfo 指针、一个限定名称（带有单元名称装饰的类型名称，如“System.TObject”），或者检索完整的类型列表，该列表定义为 RTTI 类型的数组，或者更准确地说是 TArray<TRttiType>。

我正是在下面的清单中使用了最后一个调用，这是 TypesList 应用程序项目中代码的简化版本：

```
procedure TFormTypesList.btnTypesListClick(Sender: TObject);
var
  aContext: TRttiContext;
  theTypes: TArray<TRttiType>;
  aType: TRttiType;
begin
  theTypes := aContext.GetTypes;
  for aType in theTypes do
    if aType is InstanceType then
      Show(aType.QualifiedName);
  end;
```

GetTypes 方法返回完整的数据类型列表，但程序仅筛选表示类的类型。该单元中还有大约十几个其他类表示类型。

> **注意** RTTI 单元将类类型称为“实例”或“实例类型”（如 TRttiInstanceType）。这有点令人困惑，因为我们通常使用实例一词来指代实际对象。

类型列表中的各个对象是继承自 TRttiType 基类的类。具体来说，我们可以查找 TRttiInstanceType 类类型，将上面的代码重写为以下修改后的片段：

```
for aType in theTypes do
  if aType is TRttiInstanceType then
    Show(aType.QualifiedName);
```

演示的实际代码要复杂一些，因为它首先填充一个字符串列表，对元素进行排序，然后填充 ListView 控件，使用 BeginUpdate 和 EndUpdate 进行优化，（并在周围使用 try finally 块以确保始终执行结束操作）：

```
var
  aContext: TRttiContext;
  theTypes: TArray<TRttiType>;
  sList: TStringList;
  aType: TRttiType;
  sTypeName: string;
begin
  ListView1.ClearItems;
  sList := TStringList.Create;
  try
    theTypes := aContext.GetTypes;
    for aType in theTypes do
      if aType is InstanceType then
        sList.Add(aType.QualifiedName);
    sList.Sort;
    ListView1.BeginUpdate;
    try
      for sTypeName in sList do
        (ListView1.Items.Add).Text := sTypeName;
    finally
      ListView1.EndUpdate;
```



end;
finally
slist.Free;
end;
end;

这段代码会生成一个相当长的列表，包含数百种数据类型，实际数量取决于平台和编译器版本，如图 16.1 所示。请注意，该图列出了 RTTI 单元中的类型，该单元将在下一节中介绍。

图 16.1：
TypesList 应用程序项目
的输出

![](img/47bdac4d840fa912ac17517f9e6c54fe_464_0.png)

## Rtti 单元中的 RTTI 类

在下面的列表中，您可以看到派生自抽象 TRttiObject 类并在 System.Rtti 单元中定义的类的完整继承图：

```
TRttiObject (abstract)
TRttiNamedObject
TRttiType
TRttiStructuredType (abstract)
TRttiRecordType
TRttiInstanceType
TRttiInterfaceType
TRttiOrdinalType
TRttiEnumerationType
TRttiSetType
TRttiArrayType
TRttiInvokeableType
TRttiMethodType
```

- TRttiProcedureType
- TRttiClassRefType
- TRttiEnumerationType
- TRttiSetType
- TRttiStringType
- TRttiAnsiStringType
- TRttiFloatType
- TRttiArrayType
- TRttiDynamicArrayType
- TRttiVariantArrayType
- TRttiOrdinalType
- TRttiMember
- TRttiField
- TRttiProperty
- TRttiInstanceProperty
- TRttiIndexedProperty
- TRttiMethod
- TRttiParameter
- TRttiPackage
- TRttiManagedField

这些类中的每一个都提供关于给定类型的特定信息。例如，只有 TRttiInterfaceType 提供访问接口 GUID 的方法。

> **注意** 在 Rtti 单元的第一个实现中，没有 RTTI 对象可用于访问索引属性（例如 TStringList 的 strings[]）。这后来被添加进来，现在已可用，使运行时类型信息真正完整。

### RTTI 对象生命周期管理和 TRttiContext 记录

如果查看前面列出的 btnTypesListClick 方法的源代码，会发现有些地方看起来相当不对劲。GetTypes 调用返回一个类型数组，但代码并未释放这些内部对象。

原因在于 TRttiContext 记录结构成为正在创建的所有 RTTI 对象的有效所有者。当记录被释放（即当它超出作用域时），会清除一个内部接口，调用其自身的析构函数，释放通过它创建的所有 RTTI 对象。

TRttiContext 记录实际上有双重作用。一方面它控制 RTTI 对象的生命周期（如我刚才解释的），另一方面它缓存通过搜索重新创建代价相当高昂的 RTTI 信息。这就是为什么您可能希望长期保持对 TRttiContext 记录的引用，从而可以继续访问它拥有的 RTTI 对象，而无需重新创建它们（同样，这是一项耗时的操作）。

在内部，TRttiContext 记录使用类型为 TRttiPool 的全局池，该池使用临界区使其访问线程安全。

**注意** RTTI 池机制的线程安全性存在例外，这些例外在 rtti 单元本身的注释中有详细说明。

因此，更准确地说，RTTI 池在 TRttiContext 记录之间共享，因此只要内存中至少有一个 TRttiContext 记录，池化的 RTTI 对象就会保留。引用单元中的注释：

> {... 如果没有至少一个上下文处于活动状态而使用 RTTI 对象是一个错误。保持至少一个上下文处于活动状态应该使 Pool 变量保持有效}

换句话说，您必须避免在释放 RTTI 上下文后缓存并保留 RTTI 对象。这是一个会导致内存访问违规的示例（同样是 TypesList 应用程序项目的一部分）：

```
function GetThisType (aClass: TClass): TRttiType;
var
  aContext: TRttiContext;
begin
  Result := aContext.GetType(aClass);
end;
```

```
procedure TFormTypesList.Button1Click(Sender: TObject);
var
  aType: TRttiType;
begin
  aType := GetThisType (TForm);
  Show (aType.QualifiedName);
end;
```

总之，RTTI 对象由上下文管理，您不应保留它们。上下文本身是一个记录，因此会自动释放。您可能会看到以下方式使用 TRttiContext 的代码：

```
context := TRttiContext.Create;
try
  // use the context
finally
  context.Free;
end;
```

伪构造函数和伪析构函数将管理幕后实际数据结构的内部接口设置为 nil，以清理池机制。但是，由于对于记录等局部类型此操作是自动的，因此不需要这样做，除非您在某处使用指针引用上下文记录。

## 显示类信息

您在运行时可能想要检查的最相关类型无疑是所谓的结构化类型，即实例、接口和记录。专注于实例时，可以通过遵循实例类型可用的 BaseType 信息来引用类之间的关系。

访问类型当然是一个有趣的起点，但相关且具体新颖的是能够了解这些类型的更多细节，包括它们的成员。当您单击其中一个类型（这里是 TPopup 组件类）时，程序会在选项卡控件的三个页面中显示该类型的属性、方法和字段列表，如图 16.2 所示。

图 16.2：
TypesList 应用程序项目显示的详细类型信息

![](img/47bdac4d840fa912ac17517f9e6c54fe_467_0.png)

这个次要窗体的单元（可能可以调整和扩展，以在其他应用程序中用作通用类型浏览器）具有一个名为 ShowTypeInformation 的方法，它遍历给定类型的每个属性、方法和字段，将它们添加到三个独立的列表框中，并指示其可见性（pri 表示 private，pro 表示 protected，pub 表示 public，pbl 表示 published，由 VisibilityToken 函数中的简单 case 语句返回）：

```
procedure TFormTypeInfo.ShowTypeDetails(typename: string);
var
  aContext: TRttiContext;
  aType: TRttiType;
  aProperty: TRttiProperty;
  aMethod: TRttiMethod;
  aField: TRttiField;
begin
  aType := aContext.FindType(typename);
  if not Assigned(aType) then
    Exit;
  LabelProperty.Text := aType.QualifiedName;
  for aProperty in aType.GetProperties do
    FormTypeInfo.LVProperties.Items.Add.Text := aProperty.Name +
      ' : ' + aProperty.PropertyType.Name + ' ' +
      VisibilityToken (aProperty.Visibility);
  for aMethod in aType.GetMethods do
    LVMethods.Items.Add.Text := aMethod.Name + ' ' +
      VisibilityToken (aMethod.Visibility);
  for aField in aType.GetFields do
    LVField.Items.Add.Text := aField.Name + ' : ' +
      aField.FieldType.Name +
      VisibilityToken (aField.Visibility);
end;
```

您可以继续从这些属性的类型中提取更多信息，获取方法的参数列表并检查返回类型，等等。在这里，我不想构建一个完整的 RTTI 浏览器，只是让您了解可以实现什么。

## 包的 RTTI

除了可用于访问类型或类型列表的方法之外，TRttiContext 记录还有一个非常有趣的方法 GetPackages，它返回当前应用程序使用的运行时包列表。如果在未编译运行时包的应用程序中执行此方法，您只会得到可执行文件本身。但是，如果在编译了运行时包的应用程序中执行它，您将得到这些包的列表。从这一点开始，您可以深入了解每个包提供的类型。请注意，在这种情况下，类型列表要长得多，因为智能链接器不会移除应用程序未使用的 RTL 和可视化库类型。

如果您使用运行时包，还可以使用类似以下的代码检索每个包（以及可执行文件本身）的类型列表：

```
var
  aContext: TRttiContext;
  aPackage: TRttiPackage;
  aType: TRttiType;
begin
  for aPackage in aContext.GetPackages do
```





## TValue 结构

```pascal
begin
ListBox1.Items.Add('PACKAGE ' + aPackage.Name);
for aType in aPackage.GetTypes do
if aType.IsInstance then
begin
ListBox1.Items.Add(' - ' + aType.QualifiedName);
end;
end;
end;
```

在 Object Pascal 中，包可以用于向开发环境添加组件，如第 11 章所示。但是，包也可以在运行时使用，部署一个带有几个运行时包的主可执行文件，而不是一个单一的、更大的可执行文件。如果你熟悉 Windows 开发，包的作用类似于 DLL（从技术上讲它们就是 DLL），或者更准确地说是 .NET 程序集。虽然包在 Windows 上起着非常重要的作用，但目前不支持在移动平台上使用（这也受操作系统应用程序部署限制的影响，例如 iOS）。

新的扩展 RTTI 不仅让你浏览程序的内部结构，还提供特定信息，包括属性和字段值。虽然 TypInfo 单元提供了 GetPropValue 函数来访问泛型属性并检索带有其值的变体类型，但新的 RTTI 单元使用不同的结构来保存无类型元素，即 TValue 记录。

此记录可以存储几乎任何可能的 Object Pascal 数据类型，方法是跟踪原始数据表示，同时保存数据及其数据类型。它能做的是以给定格式读取和写入数据。如果你向 TValue 写入一个 Integer，则只能从中读取一个 Integer。如果你写入一个字符串，则可以读回该字符串。

它不能做的是在一种格式与另一种格式之间转换。因此，即使 TValue 具有 AsString 和 AsInteger 方法，你也只能在数据确实表示字符串时使用前者，只能在最初分配了整数时使用后者。例如，在这种情况下，你可以使用 AsInteger 方法，如果你调用 IsOrdinal 方法，它将返回 True：

```pascal
var
v1: TValue;
begin
v1 := 100;
if v1.IsOrdinal then
Log (IntToStr (v1.AsInteger));
end;
```

但是，你不能使用 AsString 方法，这将引发无效类型转换异常：

```pascal
var
  v1: TValue;
begin
  v1 := 100;
  Log (v1.AsString);
end;
```

不过，如果你需要字符串表示形式，可以使用 ToString 方法，它包含一个大的 case 语句，尝试适应大多数数据类型：

```pascal
var
  v1: TValue;
begin
  v1 := 100;
  Log (v1.ToString);
end;
```

你可能通过阅读 Barry Kelly 的话来更好地理解，他是曾在 Embarcadero R&D 团队工作并参与 RTTI 开发的成员：

> TValue 是用于将值封送到和从基于 RTTI 的方法调用、字段和属性读写的类型。
> 它在某种程度上类似于 Variant，但更贴合 Object Pascal 类型系统；例如，可以直接存储实例，以及集合、类引用等。它也更严格地类型化，并且不会（例如）执行静默的字符串到数字转换。

现在你更好地理解了它的作用，让我们来看看 TValue 记录的实际功能。它具有一组用于分配和提取实际值的高级方法，以及一组基于低级指针的方法。我将专注于第一组。对于分配值，TValue 定义了几个 Implicit 运算符，允许你执行直接赋值，如上述代码片段所示：

```pascal
class operator Implicit(const Value: string): TValue;
class operator Implicit(Value: Integer): TValue;
class operator Implicit(Value: Extended): TValue;
class operator Implicit(Value: Int64): TValue;
class operator Implicit(Value: TObject): TValue;
class operator Implicit(Value: TClass): TValue;
class operator Implicit(Value: Boolean): TValue;
```

所有这些运算符所做的就是调用 From 泛型类方法：

```pascal
class function From<T>(const Value: T): TValue; static;
```

当你调用这些类函数时，需要指定数据类型并传递该类型的值，如下面的代码所示，替换了前面代码片段中值 100 的赋值：

```pascal
v1 := TValue.From<Integer>(100);
```

这是一种将任何数据类型移入 TValue 的通用技术。一旦数据被分配，你可以使用几种方法来测试其类型：

```pascal
property Kind: TTypeKind read GetTypeKind;
function IsObject: Boolean;
function IsClass: Boolean;
function IsOrdinal: Boolean;
function IsType<T>: Boolean; overload;
function IsArray: Boolean;
```

请注意，泛型 IsType 可用于几乎任何数据类型。

有相应的方法用于提取数据，但同样，你只能使用与 TValue 中实际存储的数据兼容的方法，因为不会进行任何转换：

```pascal
function AsObject: TObject;
function AsClass: TClass;
function AsOrdinal: Int64;
function AsType<T>: T;
function AsInteger: Integer;
function AsBoolean: Boolean;
function AsExtended: Extended;
function AsInt64: Int64;
function AsInterface: IInterface;
function AsString: string;
function AsVariant: Variant;
function AsCurrency: Currency;
```

其中一些方法带有 Try 版本，在数据类型不兼容时返回 False 而不是引发异常。还有一些有限的转换方法，最相关的是泛型 Cast 和我已在代码中使用的 ToString 函数：

```pascal
function Cast<T>: TValue; overload;
function ToString: string;
```

## 使用 TValue 读取属性

TValue 的重要性在于，这是使用扩展 RTTI 和 rtti 单元访问属性和字段值时使用的结构。作为 TValue 使用的实际示例，我们可以使用此记录类型来访问 TButton 对象的公开属性和私有字段，如下面的代码所示（RttiAccess 应用程序项目的一部分）：

```pascal
var
  context: TRttiContext;
  aType: TRttiType;
  aProperty: TRttiProperty;
  aValue: TValue;
  aField: TRttiField;
begin
  aType := context.GetType(TButton);
  aProperty := aType.GetProperty('Text');
  aValue := aProperty.GetValue(Sender);
  Show (aValue.AsString);
  aField := aType.GetField('FDesignInfo');
  aValue := aField.GetValue(Sender);
  Show (aValue.AsInteger.ToString);
end;
```

## 调用方法

新的扩展 RTTI 不仅让你访问值和字段，还提供了一种简化的方法来调用方法。在这种情况下，你需要为方法的每个参数定义一个 TValue 元素。有一个全局 Invoke 函数，你可以调用它来执行方法：

```pascal
function Invoke(CodeAddress: Pointer; const Args: TArray<TValue>;
  CallingConvention: TCallConv; AResultType: PTypeInfo): TValue;
```

作为更好的替代方案，TRttiMethod 类中有一个简化的 Invoke 重载方法：

```pascal
function Invoke(Instance: TObject;
  const Args: array of TValue; overload;
```

使用这种第二种简化形式调用方法的两个示例（一个返回值，第二个需要参数）是 rttiAccess 应用程序项目的一部分，如下所示：

```pascal
var
  context: TRttiContext;
  aType: TRttiType;
  aMethod: TRttiMethod;
  theValues: array of TValue;
  aValue: TValue;
begin
  aType := context.GetType(TButton);
  aMethod := aType.GetMethod('ToString');
  theValues := [];
  aValue := aMethod.Invoke(Sender, theValues);
  Show(aValue.AsString);
  aType := context.GetType(TForm1);
  aMethod := aType.GetMethod('Show');
  SetLength(theValues, 1);
  theValues[0] := aValue;
  aMethod.Invoke(Self, theValues);
end;
```

## 使用属性

本章第一部分让你很好地掌握了 Object Pascal 编译器生成的扩展 RTTI 以及新 rtti 单元引入的 RTTI 访问功能。在本章第二部分，我们终于可以关注引入整个架构的关键原因之一：定义自定义属性并以特定方式扩展编译器生成的 RTTI 的可能性。我们将从相当抽象的角度来看待这项技术，然后通过查看实际示例，重点介绍这对 Object Pascal 来说是一个重要进步的原因。

## 什么是属性？

属性（在 Object Pascal 或 C# 术语中）或注解（在 Java 术语中）是你可以添加到源代码中的注释或指示，将其应用于类型、字段、方法或属性，编译器会将其嵌入程序中。这通常用方括号表示，如下所示：

```pascal
type
  [MyAttribute]
  TMyClass = class
  ...
```

通过在开发工具的设计时或在最终应用程序的运行时读取此信息，程序可以根据找到的值更改其行为。

通常，属性不用于更改对象类的实际核心功能，而是让这些类指定它们可以参与的进一步机制。将类声明为可序列化不会以任何方式影响其代码，但会让序列化代码知道它可以对该类进行操作以及如何操作（如果你在属性旁边提供进一步信息，或标记类字段或属性的进一步属性）。

这正是原始且有限的 RTTI 在 Object Pascal 内部使用的方式。标记为公开的属性可以显示在对象检查器中，流式传输到 DFM 文件，并在运行时访问。属性打开了这种机制，使其变得更加灵活和强大。它们也更复杂，容易滥用，就像任何强大的语言特性一样。我的意思是，不要扔掉你所知道的关于面向对象编程的所有好东西来拥抱这个新模型，而是将两者相辅相成。





以员工类为例，它仍将作为派生自人员类的类在层次结构中表示；员工对象仍将拥有用于其徽章的 ID；但你可以将员工类“标记”或“注释”为可以映射到数据库表或由特定运行时窗体显示的类。因此，我们有继承（is-a）、所有权（has-a）和注释（marked-as）作为在设计应用程序时可以使用的三种独立机制。

在了解了 Object Pascal 中支持自定义特性的编译器特性并查看了一些实际示例后，我刚才提到的抽象概念应该会变得更容易理解，或者至少是我希望的那样！

## 特性类和特性声明

如何定义一个新的特性类（或特性类别）？你必须继承 System 单元中可用的新 TCustomAttribute 类：

```
type
  SimpleAttribute = class(TCustomAttribute)
end;
```

你为特性类指定的类名将成为源代码中使用的符号，可选择排除 Attribute 后缀。因此，如果你将类命名为 SimpleAttribute，则可以在代码中使用名为 Simple 或 SimpleAttribute 的特性。这就是为什么在特性的情况下，通常不使用 Object Pascal 类的经典首字母 T。

现在我们已经定义了自定义特性，可以将其应用于程序的大多数符号：类型、方法、属性、字段和参数。应用特性所使用的语法是方括号内的特性名称：

```
type
  [Simple]
  TMyClass = class(TObject)
  public
    [Simple]
    procedure one;
```

在本章中，我将 Simple 特性应用于整个类和一个方法。除了名称之外，特性可以支持一个或多个参数。传递给特性的参数必须与特性类构造函数中指示的参数匹配（如果有）。

```
type
  ValueAttribute = class(TCustomAttribute)
  private
    FValue: Integer;
  public
    constructor Create(N: Integer);
    property Value: Integer read FValue;
  end;
```

以下是如何应用带有一个参数的此特性：

```
type
  [Value(22)]
  TMyClass = class(TObject)
  public
    [Value(0)]
    procedure Two;
  end;
```

传递给其构造函数的特性值必须是常量表达式，因为它们在编译时解析。这就是为什么你只能使用少数几种数据类型：序数值、字符串、集合和类引用。从积极的一面来看，你可以拥有具有不同参数的多个重载构造函数。

请注意，你可以将多个特性应用于同一个符号，就像我在 RttiAttrib 应用程序项目中所做的那样，该项目汇总了本节的代码片段：

```
type
  [Simple]
  [Value(22)]
  TMyClass = class(TObject)
  public
    [Simple]
    procedure One;
    [Value(0)]
    procedure Two;
  end;
```

如果你尝试使用未定义的特性（可能是因为缺少 uses 语句）会怎样？你会收到一条非常具有误导性的警告消息：

```
[DCC Warning] RttiAttrib\MainForm.pas(44): w1025
Unsupported Language feature: 'custom attribute'
```

这是一个警告这一事实意味着该特性将被忽略，因此你必须注意这些警告，或者更好的做是将“不支持的语言特性”警告视为错误（你可以在项目选项对话框的“提示和警告”页面中执行此操作）：

```
[DCC Error] RttiAttrib\MainForm.pas(38):
E1025 Unsupported language feature: 'custom attribute'
```

最后，与同一概念的其他实现相比，目前无法限制特性的范围，例如声明特性可以应用于类型但不能应用于方法。相反，编辑器中可用的是重构重命名中对特性的完整支持。你不仅可以更改特性类的名称，系统还会在特性同时使用其全名和不带最终“attribute”部分时识别出来。

> **注意** 特性重构最初由 Malcolm Groves 在他的博客 http://www.malcolmgroves.com/blog/?p=554 上提及

## 浏览特性

如果没有一种方法来发现定义了哪些特性，并可能因为这些特性而向对象注入不同的行为，那么这段代码现在看起来将完全无用。让我先专注于第一部分。RTTI 单元的类让你找出哪些符号具有关联特性。以下代码摘自 RTTIAttrib 应用程序项目，显示了当前类的特性列表：

```
procedure TMyClass.One;
var
  context: TRttiContext;
  attributes: TArray<TCustomAttribute>;
  attrib: TCustomAttribute;
begin
  attributes := context.GetType(ClassType).GetAttributes;
  for attrib in attributes do
    Form39.Log(attrib.ClassName);
end;
```

运行此代码将输出：

```
SimpleAttribute
ValueAttribute
```

你可以通过在 for-in 循环代码中添加以下代码来扩展它，以提取给定特性类型的特定值：

```
if attrib is ValueAttribute then
  Form39.Show('-' + IntToStr(ValueAttribute(attrib).Value));
```

获取具有给定特性或任何特性的方法又如何呢？你无法预先过滤方法，而必须逐个检查它们，查看它们的特性，并判断是否与你相关。为了帮助完成此过程，我编写了一个函数来检查方法是否支持给定特性：

```
type
  TCustomAttributeClass = class of TCustomAttribute;

function HasAttribute(aMethod: TRttiMethod;
  attribClass: TCustomAttributeClass): Boolean;
var
  attributes: TArray<TCustomAttribute>;
  attrib: TCustomAttribute;
begin
  Result := False;
  Attributes := aMethod.GetAttributes;
  for attrib in attributes do
    if attrib.InheritsFrom(attribClass) then
      Exit(True);
end;
```

RttiAttrib 程序在检查给定特性或任何特性时会调用 HasAttribute 函数：

```
var
  context: TRttiContext;
  aType: TRttiType;
  aMethod: TRttiMethod;
begin
  aType := context.GetType(TMyClass);
  for aMethod in aType.GetMethods do
    if HasAttribute(aMethod, SimpleAttribute) then
      Show(aMethod.name);
  for aMethod in aType.GetMethods do
    if HasAttribute(aMethod, TCustomAttribute) then
      Show(aMethod.name);
end;
```

效果是列出标记了给定特性的方法，如上面列表中我省略的进一步 Log 调用所描述：

- 标记了 [Simple] 特性的方法
  - One
- 标记了任何特性的方法
  - One
  - Two

与其简单地描述特性，你通常所做的是添加由类的特性（而非其实际代码）决定的一些独立行为。例如，我可以在前面的代码中注入特定行为：目标可能是调用类中标记了给定特性的所有方法，并将它们视为无参数方法。

```
procedure TForm39.btnInvokeIfZeroClick(Sender: TObject);
var
  context: TRttiContext;
  aType: TRttiType;
  aMethod: TRttiMethod;
  aTarget: TMyClass;
  zeroParams: array of TValue;
begin
  aTarget := TMyClass.Create;
  try
    aType := context.GetType(aTarget.ClassType);
    for aMethod in aType.GetMethods do
      if HasAttribute(aMethod, SimpleAttribute) then
        aMethod.Invoke(aTarget, zeroParams);
  finally
    aTarget.Free;
  end;
end;
```

这段代码片段的作用是创建一个对象，获取其类型，检查给定特性，并调用每个带有 `Simple` 特性的方法。与其从基类继承、实现接口或编写特定代码来执行请求，我们要做的只是将一个或多个方法标记为给定特性，即可获得新行为。请注意，此示例使特性的用法极其明显：有关使用特性的一些常见模式和一些实际案例研究，你可以参考本章的最后部分。

## 虚拟方法拦截器

在引入扩展 RTTI 之后，还添加了另一个相关功能，即能够通过为现有对象创建代理类来*拦截*现有类虚拟方法的执行。换句话说，你可以获取现有对象并更改其虚拟方法（一次一个或全部）。

你为什么想要这样做？在标准 Object Pascal 应用程序中，你可能不会使用此功能。如果你需要一个行为不同的对象，只需更改它或创建子类即可。对于库来说，情况就不同了，因为库应该以非常通用的方式编写，对其能够操作的对象知之甚少，并尽可能少地给对象本身施加负担。虚拟方法拦截器被添加到 Object Pascal 中，正是为了这种场景。

> **注意** Barry Kelly 关于虚拟方法拦截器（我从中受益匪浅）的非常详细的博客文章可于 http://blog.barkel.com/2010/09/virtual-method-interception.html 查看。

在讨论可能的场景之前，让我先讨论一下技术本身。假设你有一个至少带有一个虚拟方法的现有类，如下所示：

```
type
  TPerson = class
  ...
  public
    property Name: string read FName write SetName;
    property BirthDate: TDate read FBirthDate write SetBirthDate;
    function Age: Integer; virtual;
    function ToString: string; override;
  end;
```





```
end;
function TPerson.Age: Integer;
begin
Result := YearsBetween (Date, FBirthDate);
end;
```

```
function TPerson.ToString: string;
begin
Result := FName + ' is ' + IntToStr (Age) + ' years old';
end;
```

现在你可以做的是创建一个 TVirtualMethodInterceptor 对象（RTTI 单元中定义的一个新类），将其绑定到类，对该对象进行子类化，将对象的静态类更改为动态类：

```
var vmi: TVirtualMethodInterceptor;
begin
vmi := TVirtualMethodInterceptor.Create(TPerson);
vmi.Proxyify(Person1);
```

一旦你有了 vmi 对象，就可以使用匿名方法为其事件（OnBefore、OnAfter 和 OnException）安装特殊处理程序。这些将在任何虚方法调用之前、任何虚方法调用之后以及虚方法中发生异常时触发。以下是三种匿名方法类型的签名：

```
TInterceptBeforeNotify = reference to procedure(
Instance: TObject; Method: TRttiMethod;
const Args: TArray<TValue>; out DoInvoke: Boolean;
out Result: TValue);
TInterceptAfterNotify = reference to procedure(
Instance: TObject; Method: TRttiMethod;
const Args: TArray<TValue>; var Result: TValue);
TInterceptException = reference to procedure(
Instance: TObject; Method: TRttiMethod;
const Args: TArray<TValue>; out RaiseException: Boolean;
TheException: Exception; out Result: TValue);
```

在每个事件中，你都会得到对象、方法引用、参数和结果（可能已经设置，也可能未设置）。在 OnBefore 事件中，你可以设置 DoInvoke 参数以禁用标准执行。在 OnException 事件中，你会得到关于异常的信息。

在使用上述 TPerson 类的 InterceptBaseClass 应用程序项目中，我使用了以下日志代码拦截了类的虚方法：

```
procedure TFormIntercept.btnInterceptClick(Sender: TObject);
begin
vmi := TVirtualMethodInterceptor.Create(TPerson);
vmi.OnBefore := procedure(Instance: TObject; Method: TRttiMethod;
const Args: TArray<TValue>; out DoInvoke: Boolean;
out Result: TValue)
begin
  Show('Before calling ' + Method.Name);
end;
vmi.OnAfter := procedure(Instance: TObject; Method: TRttiMethod;
  const Args: TArray<TValue>; var Result: TValue)
begin
  Show('After calling ' + Method.Name);
end;
vmi.Proxyify(Person1);
end;
```

请注意，vmi 对象需要保留，至少直到 Person1 对象使用完毕为止，否则你将使用一个已不可用的动态类，并调用已经释放的匿名方法。在演示中，我将其保存为窗体字段，就像它所引用的对象一样。

程序通过调用对象的方法并检查基类名称来使用该对象：

```
Show ('Age: ' + IntToStr (Person1.Age));
Show ('Person: ' + Person1.ToString);
Show ('Class: ' + Person1.ClassName);
Show ('Base Class: ' + Person1.ClassParent.ClassName);
```

在安装拦截器之前，输出如下：

```
Age: 26
Person: Mark is 26 years old
Class: TPerson
Base Class: TObject
```

安装拦截器后，输出变为：

```
Before calling Age
After calling Age
Age: 26
Before calling ToString
Before calling Age
After calling Age
After calling ToString
Person: Mark is 26 years old
Class: TPerson
Base Class: TPerson
```

请注意，该类与基类同名，但实际上是一个不同的类，即由 Virtual Method Interceptor 创建的动态类。虽然没有官方方法可以将目标对象的类恢复为原始类，但该类本身在 Virtual Method Interceptor 对象中可用，也可作为对象的基类使用。不过，你可以使用蛮力方法，将正确的类引用赋给对象的类数据（其前四个字节）：

```
PPointer(Person1)^ := vmi.OriginalClass;
```

作为进一步的示例，我修改了 OnBefore 代码，以便在调用 Age 时返回给定值并跳过执行实际方法：

```
vmi.OnBefore := procedure(Instance: TObject; Method: TRttiMethod;
  const Args: TArray<TValue>; out DoInvoke: Boolean;
  out Result: TValue)
begin
  Show ('Before calling ' + Method.Name);
  if Method.Name = 'Age' then
  begin
    Result := 33;
    DoInvoke := False;
  end;
end;
```

输出与上述版本有所变化，如下所示（请注意，Age 调用及相关的 OnAfter 事件被跳过）：

Before calling Age
Age: 33
Before calling ToString
Before calling Age
After calling ToString
Person: TPerson is 33 years old
Class: TPerson
Base Class: TPerson

现在我们已经了解了 Virtual Methods Interceptor 背后的技术细节，可以回头考虑在哪些场景下会想要使用此功能。同样，在标准应用程序中基本没有理由使用它。相反，重点主要在于那些开发高级库并需要为测试或处理对象实现自定义行为的人。

例如，这有助于构建单元测试库，尽管它仅限于虚方法。你也可能将其与自定义属性结合使用，以实现类似于面向切面编程的编码风格。

## RTTI 案例研究

在介绍了 RTTI 的基础知识和属性的使用后，值得探讨一些使用这些技术将证明有用的实际场景。有许多场景中，更灵活的 RTTI 以及通过属性自定义它的能力非常相关，但我没有空间列举一长串情况。我将做的相反是，指导你逐步开发两个简单但重要的示例。

第一个演示程序将展示使用属性来识别类中特定信息。特别是，我们希望能够检查一个声明属于某个架构的类的对象，并拥有对该对象本身的描述和唯一 ID。在多种情况下这可能很有用，例如描述存储在集合中的对象（无论是泛型集合还是传统集合）。

第二个演示将是流式处理的一个示例，具体来说是将类流式传输到 XML 文件。我将从使用公开 RTTI 的经典方法开始，转向新的扩展 RTTI，最后展示如何使用属性来自定义代码并使其更加灵活。

## 用于 ID 和描述的属性

如果你希望在许多对象之间共享一组方法，最经典的方法是定义一个带有虚方法的基类，并从基类继承各种对象，重写虚方法。这很好，但就可以参与架构的类而言，它带来了很多限制，因为你有一个固定的基类。

克服这种情况的标准技术是使用接口而不是通用基类。实现接口的多个类（但没有共同的祖先类）可以提供接口方法的实现，这些方法的行为与虚方法非常相似。

一种完全不同的风格（既有优点也有缺点）是使用属性来标记参与的类和给定的方法（或属性）。这提供了更多灵活性，不涉及接口，但基于相对缓慢且容易出错的运行时信息查找，而不是编译时解析。这意味着我并不主张这种编码风格优于接口作为更好的方法，只是作为一种在某些情况下可能值得评估且有趣的使用方式。

## 描述属性类

对于此演示，我定义了一个带有指示其应用元素的设置的属性。我本可以使用三个不同的属性，但更倾向于避免污染属性名称空间。这是属性类定义：

```
type
  TDescriptionAttrKind = (dakClass, dakDescription, dakId);
  TDescriptionAttribute = class (TCustomAttribute)
    private
```


## 示例类

接下来，我编写了两个使用该特性的示例类。每个类都标记了该特性，并有两个使用相同特性的方法，这些特性通过不同的种类进行了自定义。第一个类（TPerson）将描述映射到 GetName 函数，并使用其 TObject.GetHashCode 方法提供一个（临时）ID，重新声明该方法以将特性应用到它上面（该方法代码只是对继承版本的调用）：

```
type
[Description]
TPerson = class
private
FBirthdate: TDate;
FName: string;
FCountry: string;
procedure SetBirthdate(const Value: TDate);
procedure SetCountry(const Value: string);
procedure SetName(const Value: string);
public
[Description (dakDescription)]
function GetName: string;
[Description (dakID)]
function GetStringCode: Integer;
published
property Name: string read GetName write SetName;
property Birthdate: TDate
read FBirthdate write SetBirthdate;
property Country: string read FCountry write SetCountry;
end;
```

第二个类（TCompany）甚至更简单，因为它为 ID 和描述拥有自己的值：

```
type
[Description]
TCompany = class
private
FName: string;
FCountry: string;
FID: string;
procedure SetName(const Value: string);
procedure SetID(const Value: string);
public
  [Description (dakDescription)]
  function GetName: string;
  [Description (dakID)]
  function GetID: string;
published
  property Name: string read GetName write SetName;
  property Country: string read FCountry write SetCountry;
  property ID: string read FID write SetID;
end;
```

尽管这两个类之间存在相似之处，但在层次结构、公共接口或任何类似方面它们完全无关。它们共享的是使用相同的特性。

## 示例项目和特性导航

该特性的共同用途是用于显示添加到列表中的对象的信息，该列表在程序的主窗体中声明为：

```
fobjectsList: TObjectList<TObject>;
```

该列表在程序启动时创建和初始化：

```
procedure TFormDescrAttr.FormCreate(Sender: TObject);
var
  aPerson: TPerson;
  aCompany: TCompany;
begin
  fobjectsList := TObjectList<TObject>.Create;
  // add a person
  aPerson := TPerson.Create;
  aPerson.Name := 'wiley';
  aPerson.Country := 'Desert';
  aPerson.BirthDate := Date - 1000;
  fobjectsList.Add(aPerson);
  // add a company
  aCompany := TCompany.Create;
  aCompany.Name := 'ACME Inc.';
  aCompany.ID := IntToStr(GetTickCount);
  aCompany.Country := 'worldwide';
  fobjectsList.Add(aCompany);
  // add an unrelated object
  fobjectsList.Add(TStringList.Create);
```

为了显示对象的信息（即 ID 和描述，如果可用），程序通过 RTTI 使用特性发现。首先，它使用一个辅助函数来确定类是否标记了特定的特性：

```
function TypeHasDescription(aType: TRttiType): Boolean;
var
  attrib: TCustomAttribute;
begin
  for attrib in aType.GetAttributes do
    begin
      if (attrib is DescriptionAttribute) then
        Exit(True);
    end;
  Result := False;
end;
```

注意 在这种情况下，您需要检查完整的类名 DescriptionAttribute，而不仅仅是 'Description'，后者是在应用特性时可以使用的符号。

如果是这种情况，程序将通过嵌套循环获取每个方法的每个特性，并检查这是否是我们要查找的特性：

```
if TypeHasDescription(aType) then
  begin
    for aMethod in aType.GetMethods do
      for attrib in aMethod.GetAttributes do
        if attrib is DescriptionAttribute then
          ...
```

在循环的核心部分，标记了特性的方法被调用以读取结果到两个临时字符串中（稍后添加到用户界面）：

```
if attrib is DescriptionAttribute then
  case DescriptionAttribute(attrib).Kind of
    dakClass: ; // ignore
    dakDescription:
      strDesc := aMethod.Invoke(anObject, []).ToString;
      strID := aMethod.Invoke(anObject, []).ToString;
```

代码未能做到的是检查特性是否重复（即，如果有多个方法标记了相同的特性，在这种情况下您可能希望引发异常）。汇总前一页的所有代码片段，这是 UpdateList 方法的完整代码：

```
procedure TFormDescrAttr.UpdateList;
var
  anObject: TObject;
  context: TRttiContext;
  aType: TRttiType;
  attrib: TCustomAttribute;
  aMethod: TRttiMethod;
  strDesc, strID: string;
begin
  for anObject in fobjectsList do
    begin
      aType := context.GetType(anObject.ClassInfo);
      if TypeHasDescription(aType) then
        begin
          for aMethod in aType.GetMethods do
            for attrib in aMethod.GetAttributes do
              if attrib is DescriptionAttribute then
                case DescriptionAttribute(attrib).Kind of
                  dakClass: ; // ignore
                  dakDescription:
                    // should check if duplicate attribute
                    strDesc := aMethod.Invoke(anObject, []).ToString;
                  dakID:
                    strID := aMethod.Invoke(anObject, []).ToString;
                end;
              // done looking for attributes
              // should check if we found anything
              with ListView1.Items.Add do
                begin
                  Text := aType.Name;
                  Detail := strDesc;
                end;
            end;
          end;
        end;
      // else ignore the object, could raise an exception
    end;
end;
```

如果这个程序产生的输出相当乏味，那么其做法仍然很有意义，因为我用一个特性标记了一些类和这些类中的两个方法，并能够使用外部算法处理这些类。

换句话说，这些类本身不需要特定的基类、接口实现或任何内部代码来成为架构的一部分，只需要通过使用特性声明它们想要参与即可。管理这些类的全部责任在于某些外部代码。

## XML 流

使用 RTTI 一个有趣且非常有用的用例是创建对象的“外部”映像，用于将其状态保存到文件或通过网络发送到另一个应用程序。传统上，Object Pascal 解决此问题的方法是流式传输对象的已发布属性，与创建 DFM 文件时使用的方法相同。现在 RTTI 允许您保存对象的实际数据（即其字段），而不是外部接口。这更强大，尽管可能导致额外的复杂性，例如在管理内部对象的数据方面。同样，该演示作为该技术的简单展示，并不深入探讨其所有影响。

此示例有三个版本，为简单起见编译在单个项目中。第一个是基于已发布属性的传统 Object Pascal 方法，第二个使用扩展 RTTI 和字段，第三个使用特性来自定义数据映射。

## 简单 XML 写入器类

为了帮助生成 XML，我将 XmlPersist 应用程序项目基于我最初在 Delphi 2009 手册中编写的 TTrivialXmlWriter 类的扩展版本，用于演示 TTextWriter 类的使用。在这里我不想再次介绍它。只需说，该类可以通过一堆字符串来跟踪它打开的 XML 节点，并以 LIFO（后进先出）顺序关闭 XML 节点。

> 注意 Delphi 2009 手册中 TTrivialXmlWriter 类的源代码可在以下网址找到：
> http://www.marcocantu.com/code/dh2009/ReaderWriter.htm

我向原始类添加了一些有限的格式化代码和三个用于保存对象的方法，这些方法基于我将在本节中探讨的三种不同方法。这是完整的类声明：

```
type
  TTrivialXmlWriter = class
  private
    fWriter: TTextWriter;
    fNodes: TStack<string>;
    fStreamWriter: Boolean;
  public
    constructor Create(aWriter: TTextWriter); overload;
    constructor Create(aStream: TStream); overload;
    destructor Destroy; override;
    procedure WriteStartElement(const sName: string);
    procedure WriteEndElement(const bValue: Boolean = False);
    procedure WriteString(const sValue: string);
    procedure WriteBoolean(const bValue: Boolean);
    procedure WriteObject(AnObject: TObject);
    procedure WriteObjectRTTI(AnObject: TObject);
    procedure WriteObjectAttr(AnObject: TObject);
    function Indentation: string;
  end;
```

为了了解代码，这是 WriteStartElement 方法，它使用 Indentation 函数来留出内部堆栈中当前节点数量两倍的空格：

```
procedure TTrivialXmlWriter.WriteStartElement(
  const sName: string);
begin
  fWriter.Write(Indentation + '<' + sName + '>');
```




fNodes.Push (sname);
end;

你可以在项目源代码中找到该类的完整代码。

## 基于经典 RTTI 的流式处理

在介绍完辅助类之后，让我从头开始，即使用经典 RTTI 为已发布属性将对象保存为基于 XML 的格式。

writeObjectPublished 方法的代码相当复杂，需要稍作解释。它基于 TypInfo 单元，并使用旧 RTTI 的低级版本，以便能够获取给定对象（Anobj 参数）的已发布属性列表，代码如下：

```
nProps := GetTypeData(Anobj.ClassInfo)^.PropCount;
GetMem(PropList, nProps * Sizeof(Pointer));
GetPropInfos(Anobj.ClassInfo, PropList);
for i := 0 to nProps - 1 do
  ...
```

这段代码的作用是请求属性数量，分配适当大小的数据结构，并用已发布属性的信息填充该数据结构。如果你在想是否可以编写这种低级代码，那么你刚好找到了引入新 RTTI 的一个非常充分的理由。对于每个属性，程序会提取数值和字符串类型属性的值，同时会提取任何子对象并对其进行递归处理：

```
strPropName := UTF8ToString (PropList[i]^.Name);
case PropList[i]^.PropType^.Kind of
  tkInteger, tkEnumeration, tkString, tkString, ...:
  begin
    WriteStartElement (strPropName);
    WriteString (GetPropValue(Anobj, strPropName));
    WriteEndElement;
  end;
  tkClass:
  begin
    internalObject := GetObjectProp(Anobj, strPropName);
    // recurse in subclass
    WriteStartElement (strPropName);
    writeStartPublished (internalObject as TPersistent);
    WriteEndElement (True);
  end;
end;
```

这里还有一些额外的复杂性，但为了示例目的，并让你了解传统方法的大致情况，这些内容应该足够了。

为了演示程序的效果，我编写了两个类（TCompany 和 TPerson），它们改编自之前的示例。不过，这次公司可以分配给一个人作为名为 boss 的额外属性。在现实世界中这会更复杂，但对于这个示例来说，这是一个合理的假设。以下是这两个类的已发布属性：

```
type
  TPerson = class (TPersistent)
    published
      property Name: string read FName write FName;
      property Country: string read FCountry write FCountry;
    end;

  TCompany = class (TPersistent)
    published
      property Name: string read FName write FName;
      property Country: string read FCountry write FCountry;
      property ID: string read FID write FID;
      property Boss: TPerson read FPerson write FPerson;
    end;
```

程序的主窗体有一个按钮，用于创建并连接这两个类的两个对象，并将其保存到 XML 流中，随后进行显示。

流式处理部分包含以下代码：

```
ss := TStringStream.Create;
  xmlWri := TTrivialXmlWriter.Create (ss);
  xmlWri.writeStartElement('company');
  xmlWri.writeObjectPublished(aCompany);
  xmlWri.writeEndElement;
```

结果是类似这样的 XML 文件：

```
<company>
  <Name>ACME Inc.</Name>
  <Country>worldwide</Country>
  <ID>29088851</ID>
  <Boss>
    <Name>Wiley</Name>
    <Country>Desert</Country>
  </Boss>
</company>
```

## 使用扩展 RTTI 流式处理字段

借助 Object Pascal 中可用的高级 RTTI，我本可以将这个旧程序转换为使用扩展 RTTI 来访问已发布属性。但我要做的相反，是使用它来保存对象的内部表示，即其私有数据字段。我不仅做了一些更硬核的事情，而且使用了更高级别的代码。writeObjectRtti 方法的完整代码如下：

```
procedure TTrivialXmlWriter.writeObjectRtti(AnObj: TObject);
var
aContext: TRttiContext;
aType: TRttiType;
aField: TRttiField;
begin
  aType := aContext.GetType (anObj.ClassType);
  for afield in atype.GetFields do
  begin
    if aField.FieldType.IsInstance then
    begin
      WriteStartElement (aField.Name);
      writeObjectRtti (aField.GetValue(anobj).AsObject);
      WriteEndElement (True);
    end
    else
    begin
      WriteStartElement (aField.Name);
      writeString (aField.GetValue(anobj).ToString);
      WriteEndElement;
    end;
  end;
end;
```

生成的 XML 有些相似，但由于字段名称通常比属性名称可读性差，所以看起来不够整洁：

```
<company>
  <FName>ACME Inc.</FName>
  <FCountry>worldwide</FCountry>
  <FId>29470148</FId>
  <FPerson>
    <FName>Wiley</FName>
    <FCountry>Desert</FCountry>
  </FPerson>
</company>
```

不过，另一个巨大的区别是，在这种情况下，类不需要继承自 TPersistent 类，也不需要使用任何特殊选项进行编译。

## 使用特性自定义流式处理

除了标签名称的问题之外，还有另一个我未提及的问题。使用实际为编译符号的 XML 标签名称远非好主意。此外，在代码中无法排除某些属性或字段不参与基于 XML 的流式处理。

请注意，Object Pascal 属性的流式处理可以使用 stored 指令进行控制，该指令可以通过 TypInfo 单元读取。然而，这个解决方案远非简单和整洁，即使 DFM 流式处理机制有效地使用了它。

这些问题可以使用特性来解决，尽管缺点是我们需要在类声明中大量使用它们，这是一种我不太喜欢的编码风格。对于代码的新版本，我定义了一个带有可选参数的特性构造函数：

```
type
  xmlAttribute = class (TCustomAttribute)
  private
    fTag: string;
  public
    constructor Create (strTag: string = '');
    property TagName: string read fTag;
  end;
```

基于特性的流式处理代码是基于扩展 RTTI 的上一个版本的变体。唯一的区别是，现在程序调用 CheckXmlAttr 辅助函数来验证字段是否具有 xml 特性以及（可选的）标签名称装饰：

```
procedure TTrivialXmlWriter.WriteObjectAttr(AnObj: TObject);
var
  aContext: TRttiContext;
  aType: TRttiType;
  aField: TRttiField;
  strTagName: string;
begin
  aType := aContext.GetType (anobj.ClassType);
  for aField in aType.GetFields do
    begin
      if CheckXmlAttr (aField, strTagName) then
        begin
          if aField.FieldType.IsInstance then
            begin
              writeStartElement (strTagName);
              writeObjectAttr (aField.GetValue(anobj).AsObject);
              writeEndElement (True);
            end
          else
            begin
              writeStartElement (strTagName);
              writeString (aField.GetValue(anobj).ToString);
              writeEndElement;
            end;
        end;
    end;
  end;
end;
```

最相关的代码在 CheckXmlAttr 辅助函数中：

```
function CheckXmlAttr (aField: TRttiField;
  var strTag: string): Boolean;
var
  attrib: TCustomAttribute;
begin
  Result := False;
  for attr in aField.GetAttributes do
    if attr is XmlAttribute then
    begin
      strTag := XmlAttribute(attr).TagName;
      if strTag = '' then // default value
        strTag := aField.Name;
      Exit (True);
    end;
  end;
end;
```

没有 XML 特性的字段将被忽略，XML 输出中使用的标签是可自定义的。为了演示这一点，程序包含以下类（这次我从列表中省略了已发布属性，因为它们不相关）：

```
type
  TAttrPerson = class
  private
    [Xml ('Name')]
    FName: string;
    [Xml]
    FCountry: string;
    ...

  TAttrCompany = class
  private
    [Xml ('CompanyName')]
    FName: string;
    [Xml ('Country')]
    FCountry: string;
    FId: string; // omitted
    [Xml ('TheBoss')]
    FPerson: TAttrPerson;
    ...
```

使用这些声明后，XML 输出将如下所示（请注意标签名称、ID 被省略的事实，以及 FCountry 字段（看起来不太好看）的默认名称）：

```
<company>
  <CompanyName>ACME Inc.</CompanyName>
  <Country>Worldwide</Country>
  <TheBoss>
    <Name>Wiley</Name>
    <FCountry>Desert</FCountry>
  </TheBoss>
</company>





## 其他基于 RTTI 的库

要结束本章，我想指出这样一个事实：产品自带的库和第三方库中，已有多个库开始利用扩展 RTTI。其中一个示例是视觉实时绑定背后的绑定表达式机制。你可以创建一个绑定表达式，为其指定一个表达式（即包含连接或加法等操作的文本字符串），并让该表达式引用外部对象及其字段。

尽管我不想深入探讨这个话题（它实际上是一个特定的库，而非语言或核心系统的一部分），但我认为简短的代码清单可以让你了解大致情况：

```
var
  bindExpr: TBindingExpression;
  pers: TPerson;
begin
  pers := TPerson.Create;
  pers.Name := 'John';
  pers.City := 'San Francisco';

  bindExpr := TBindingExpressionDefault.Create;
  bindExpr.Source := 'person.name + " Tives is " + person.city';
  BindExpr.Compile([
    TBindingAssociation.Create(pers, 'person')]);
  Show (BindExpr.Evaluate.getValue.ToString);

  pers.Free;
  bindExpr.Free;
end;
```

请注意，这里的优势在于你可以在运行时更改表达式（尽管上述特定代码片段中它是一个常量字符串）。表达式可以来自编辑，也可以从多个可能的表达式中动态选择。它首先被分配给 TBindingExpression 对象，然后通过 compile 调用在运行时进行分析和编译（即转换为符号形式，而非汇编代码）。执行时，它将使用 RTTI 来访问 TPerson 对象。

缺点是，这种方法使表达式求值的速度明显慢于执行类似的编译 Object Pascal 源代码。换句话说，你需要在降低的性能与增加的灵活性之间取得平衡。此外，基于此构建的视觉实时绑定模型提供了非常出色且易于使用的开发体验。

## 17：TObject 和 System 单元

任何 Object Pascal 语言应用程序的核心都是一个类层次结构。系统中的每个类最终都是 TObject 类的子类，因此整个层次结构只有一个根。这允许你使用 TObject 数据类型来替代系统中任何类类型的数据类型。

TObject 类定义在名为 System 的核心 RTL 单元中，该单元的作用非常重要，以至于它会自动包含在每次编译中。虽然我不会涵盖 System 单元的所有类和其他 System 单元函数，但有几个值得深入探讨，而 TObject 无疑是其中最重要的一个。

> 注意 关于像 TObject 这样的核心系统类是属于语言还是属于运行时库（RTL），可以长期争论。System 单元的其他功能也是如此，这个单元非常关键，以至于它会自动包含在任何其他单元的编译中。（实际上，向其中添加 uses 语句是非法的。）不过，这样的争论相当徒劳，所以我就不在此展开。

### TObject 类

正如我刚才提到的，`TObject` 类是一个非常特殊的类，因为所有其他类都从它继承。事实上，在声明新类时，如果你没有指定基类，该类将自动从 `TObject` 继承。在编程语言术语中，这种场景称为*单根类层次结构*，Object Pascal 与 C#、Java 以及许多其他现代编程语言共享这一特性。值得注意的例外是 C++，它没有单个基类的概念，并允许你定义多个完全独立的类层次结构。

这个基类不是你直接通过创建其实例来使用的类。然而，它是一个你很可能会频繁使用的类。每当你需要一个可以容纳任何类型对象的变量时，你都会将其声明为 `TObject` 类型。这种用法的一个好例子是组件库中的事件处理程序，它们通常将第一个参数（通常称为 `Sender`）的类型设为 `TObject`。这意味着*任何*实际类的*任何*对象。

许多泛型集合也是对象集合，并且有多种场景会直接使用 `TObject` 类型。在接下来的几节中，我将介绍该类的一些功能，这些功能对系统中的所有类都可用。

### 构造和析构

虽然直接创建 `TObject` 实例意义不大，但该类的构造函数和析构函数很重要，因为它们会自动被所有其他类继承。如果你定义一个没有构造函数的类，仍然可以在其上调用 `Create`，从而调用 `TObject` 构造函数，这是一个空方法（因为在这个基类中没有什么需要初始化）。这个 `TObject` 构造函数是非虚拟的，你可以在自己的类中完全替换它，除非这个什么都不做的构造函数已经足够。为任何子类调用基类构造函数是一种良好的实践，即使直接调用 `TObject.Create` 并不特别有用。

> 注意 我强调这是一个非虚拟构造函数，因为还有另一个核心库类 `TComponent`，它定义了一个虚拟构造函数。`TComponent` 类的虚拟构造函数在流式系统中起着关键作用，将在下一章中介绍。

销毁对象时，`TObject` 类有一个 `Free` 方法（最终会调用 `Destroy` 析构函数），以及 ARC 特定的功能，如 `DisposeOf`。我在第 13 章中详细介绍了这些内容，并提供了许多关于正确内存使用的建议，因此无需在此重复。

### 了解对象

TObject 类中一个有趣的方法组是那些返回类型信息的方法。最常用的是 ClassType 和 ClassName 方法。ClassName 方法返回一个包含类名的字符串。因为它是一个类方法（与 TObject 类的许多方法一样），你可以将其应用于对象和类。假设你定义了一个 TButton 类和该类的 Button1 对象，那么以下语句效果相同：

```
Text := Button1.ClassName;
Text := TButton.ClassName;
```

当然，你也可以将这些方法应用于泛型 TObject，但你得到的不是 TObject 信息，而是变量当前所指对象的具体类信息。例如，在按钮的 onClick 事件处理程序中，调用：

```
Text := Sender.ClassName;
```

可能会返回与上述相同的结果，即字符串 'TButton'。这是因为类名在运行时（由具体对象本身）确定，而不是由编译器确定（编译器只会认为这是一个 TObject 对象）。

虽然获取类名对于调试、日志记录以及一般显示类信息很有用，但访问类的类引用通常更为重要。例如，比较两个类引用比比较类名字符串更好。我们可以使用 ClassType 方法获取类引用，而 ClassParent 方法返回当前类基类的类引用，从而允许浏览基类列表。唯一的例外是该方法对 TObject 返回 nil（因为它没有父类）。一旦你拥有类引用，就可以使用它来调用任何类方法，包括 ClassName 方法。

另一个非常有趣的返回类信息的方法是 InstanceSize，它返回对象的运行时大小，即其字段（以及从基类继承的字段）所需的内存量。当系统需要为类分配新实例时，这是内部使用的功能。

> 注意
> 虽然你可能认为 sizeof 全局函数也提供此信息，但该函数实际上返回的是对象引用（即指针）的大小，其大小始终为四或八字节，具体取决于目标平台，而不是对象本身的大小。





## TObject 类的更多方法

TObject 类还有其他方法，可应用于任何对象（也可应用于任何类或类引用，因为它们是类方法）。以下是部分列表，附有简要说明：

- ClassName 返回一个包含类名称的字符串，用于显示。
- ClassNameIs 将类名称与某个值进行比对。
- ClassParent 返回当前类或对象所属类的父类的类引用。你可以从 ClassParent 一直导航到 ClassParent，直到到达 TObject 类本身，此时该方法返回 nil。
- ClassInfo 返回指向类内部底层运行时类型信息（RTTI）的指针。这在 TypInfo 单元的早期曾被使用，但现在已被 RTTI 单元的功能所取代（如第 16 章所述）。在内部，获取类 RTTI 的方式仍然如此。
- ClassType 返回对象的类引用（这不能直接应用于类，只能应用于对象）。
- InheritsFrom 测试类是否（直接或间接）继承自给定的基类（这与 is 运算符非常相似，实际上也是 is 运算符最终的实现方式）。
- InstanceSize 返回对象数据的大小（字节）。这是字段之和，加上一些额外的特殊保留字节（例如类引用）。请注意，这里还有一点，这是实例大小，而对实例的引用长度仅为一个指针（4 或 8 字节，取决于平台）。
- UnitName 返回定义该类的单元名称，这在描述类时可能很有用。事实上，类名称在系统中并不唯一。正如我们在上一章中看到的，只有限定类名称（由单元名称和类名称组成，中间用点分隔）在应用程序中才是唯一的。
- qualifiedClassName 返回单元和类名称的这种组合，该值在运行中的系统中确实是唯一的。

TObject 的这些方法可用于每个类的对象，因为 TObject 是每个类的共同祖先类。以下是我们如何使用这些方法来访问类信息：

```
procedure TSenderForm.ShowSender(Sender: TObject);
begin
  Memo1.Lines.Add ('Class Name: ' +
    Sender.ClassName);
  if Sender.ClassParent <> nil then
    Memo1.Lines.Add ('Parent Class: ' +
      Sender.ClassParent.ClassName);
  Memo1.Lines.Add ('Instance Size: ' +
    IntToStr(Sender.InstanceSize));
```

代码会检查 ClassParent 是否为 nil，以防你实际使用的是 TObject 类型的实例（该类型没有基类型）。你可以使用其他方法来执行测试。例如，你可以使用以下代码检查 Sender 对象是否为特定类型：

```
if Sender.ClassType = TButton then ...
```

你也可以使用以下测试检查 Sender 参数是否对应于给定对象：

```
if Sender = Button1 then...
```

与其检查特定的类或对象，你通常需要测试对象与给定类的类型兼容性；也就是说，你需要检查对象的类是否为给定类或其子类之一。这样你就能知道是否可以使用为该类定义的方法来操作该对象。此测试可以使用 InheritsFrom 方法来完成，使用 is 运算符时也会调用该方法。以下两个测试是等价的：

```
if Sender.InheritsFrom(TButton) then ...
if Sender is TButton then ...
```

## 显示类信息

一旦你拥有类引用，就可以在其描述（或显示信息）中添加所有基类的列表。在以下代码片段中，MyClass 的基类被添加到 ListBox 控件：

```
ListParent.Items.Clear;
while MyClass.ClassParent <> nil do
begin
  MyClass := MyClass.ClassParent;
  ListParent.Items.Add(MyClass.ClassName);
end;
```

你会注意到，我们在 while 循环的核心处使用了类引用，用于测试是否没有父类（在这种情况下，当前类是 TObject）。或者，我们也可以用以下任一方式编写 while 语句：

```
while not MyClass.ClassNameIs('TObject') do... // slow, error prone
while MyClass <> TObject do... // fast, and readable
```

## TObject 的虚方法

虽然 TObject 类的结构自 Object Pascal 语言早期以来一直相当稳定，但某个阶段它添加了三个极其有用的虚方法。这些方法可以像任何其他 TObject 方法一样在任何对象上调用，但关键在于，这些是你应该在自己的类中重写和重新定义的方法。

> **注意** 如果你使用过 .NET 框架，你会立即认识到这些方法是 C# 基类库中 System.Object 类的一部分。类似的方法用于 Java 中可用的基类，通常用于 JavaScript 和其他语言。其中一些方法（例如 ToString）的起源可以追溯到 Smalltalk，Smalltalk 被认为是第一种面向对象编程语言。

### ToString 方法

ToString 虚函数是返回给定对象的文本表示（描述甚至序列化）的占位符。TObject 类中该方法的默认实现返回类名称：

```
function TObject.ToString: string;
begin
  Result := ClassName;
end;
```

当然，这远远不够有用。理论上，每个类都应该提供一种方式来向用户描述自身，例如当对象被添加到可视列表时。运行时库中的一些类重写了 ToString 虚函数，例如 TStringBuilder、TStringWriter 和 Exception 类，用于返回异常列表中的消息（如第 9 章“内部异常机制”部分所述）。

拥有一种返回任何对象字符串表示的标准方式是一个非常有趣的想法，我建议你充分利用 TObject 类的这一核心功能，将其视为一种语言特性。

> **注意** 请注意，ToString 方法“在语义上重载”了 Classes 单元中定义的“解析标记 String”或 toString 符号。因此，你经常会看到该符号被引用为 Classes.ToString。

### Equals 方法

Equals 虚函数是用于检查两个对象是否具有相同逻辑值的占位符，这与检查两个变量是否引用内存中的同一对象是不同的操作，后者可以通过 = 运算符实现。然而，这真的很令人困惑，默认实现恰恰就是这么做的，因为缺乏更好的方法：

```
function TObject.Equals(obj: TObject): Boolean;
begin
  Result := obj = Self;
end;
```

该方法的一个示例（带有适当的重写）在 TStrings 类中，其中 Equals 方法逐个比较列表中的字符串数量和实际字符串的内容。

广泛使用这种技术的库部分是泛型支持，特别是在 Generics.default 和 Generics.collections 单元中。一般来说，库或框架将对象“值等价”的概念与对象标识分开定义非常重要。拥有一种按“值”比较对象的标准机制是一个巨大的优势。

### GetHashCode 方法

GetHashCode 虚函数是从 .NET 框架借来的另一个占位符，用于让每个类为其对象计算哈希码。默认代码返回一个看似随机的值，即对象本身的地址：

```
function TObject.GetHashCode: Integer;
begin
  Result := Integer(Self);
end;
```

> **注意** 由于创建的对象的地址通常取自有限的堆区域，这些数字的分布不均匀，这可能会对哈希算法产生不利影响。强烈建议自定义此方法，基于对象内部的数据（而非其地址）创建具有良好哈希分布的基于逻辑值的哈希。字典和其他数据结构依赖于哈希值，改进哈希分布可以带来显著更好的性能。

GetHashCode 虚函数被一些支持哈希表的集合类使用，也作为优化某些代码的一种方式，例如 TDictionary<T>。




## 使用 TObject 虚方法

这是一个基于部分 TObject 虚方法的示例。该示例中的类重写了其中两个方法：

```
type
  TAnyObject = class
    private
      Value: Integer;
      name: string;
    public
      constructor Create (aName: string; aValue: Integer);
      function Equals(obj: TObject): Boolean; override;
      function ToString: string; override;
  end;
```

在三个方法的实现中，我只需将对 GetType 的调用更改为 ClassType：

```
constructor TAnyObject.Create(aName: string;
  aValue: Integer);
begin
  inherited Create;
  name := aName;
  Value := aValue;
end;

function TAnyObject.Equals(obj: TObject): Boolean;
begin
  Result := (obj.ClassType = Self.ClassType) and
    ((obj as TAnyObject).Value = Self.Value);
end;

function TAnyObject.ToString: string;
begin
  Result := Name;
end;
```

请注意，如果对象属于完全相同的类且值匹配，则视为相等，而其字符串表示仅包含 name 字段。程序在启动时会创建此类的一些对象：

```
procedure TFormSystemObject.FormCreate(Sender: TObject);
begin
  a01 := TAnyObject.Create ('a01', 10);
  a02 := TAnyObject.Create ('a02 or a03', 20);
  a03 := a02;
  a04 := TAnyObject.Create ('a04', 20);
  ...
```

请注意，两个引用（a02 和 a03）指向内存中的同一个对象，且最后一个对象（a04）具有相同的数值。程序有一个用户界面，允许用户选择任意两个项目，并使用 Equals 以及直接引用比较来比较所选对象。

以下是部分结果：

```
Comparing a01 and a04
Equals: False
Reference = False

Comparing a02 and a03
Equals: True
Reference = True

Comparing a03 and a04
Equals: True
Reference = False
```

程序还有另一个按钮，用于对按钮本身测试其中一些方法：

```
var
  btn2: TButton;
begin
  btn2 := btnTest;
  Log ('Equals: ' +
    BoolToStr (btnTest.Equals (btn2), True));
  Log ('Reference = ' +
    BoolToStr (btnTest = btn2, True));
  Log ('GetHashCode: ' +
    IntToStr (btnTest.GetHashCode));
  Log ('ToString: ' + btnTest.ToString);
end;
```

输出如下（哈希值在每次执行时会变化）：

```
Equals = True
Reference = True
GetHashCode: 28253904
ToString: TButton
```

## TObject 类摘要

作为总结，这是编译器最新版本中 TObject 类的完整接口（省略了大部分 IFDEF 和低级重载，以及私有和受保护部分）：

```
type
  TObject = class
  public
    constructor Create;
    procedure Free;
    procedure DisposeOf;
    class function InitInstance(Instance: Pointer): TObject;
    procedure CleanupInstance;
    function ClassType: TClass; inline;
    class function ClassName: string;
    class function ClassNameIs(const Name: string): Boolean;
    class function ClassParent: TClass;
    class function ClassInfo: Pointer; inline;
    class function ClassInstanceSize: Integer; inline;
    class function InheritsFrom(Ancestor: TClass): Boolean;
    class function MethodAddress(const Name: string): Pointer;
    class function MethodName(Address: Pointer): string;
    function QualifiedClassName: string;
    function FieldAddress(const Name: string): Pointer;
    function GetInterface(const IID: TGUID; out Obj): Boolean;
    class function GetInterfaceEntry(const IID: TGUID): PInterfaceEntry;
    class function GetInterfaceTable: PInterfaceTable;
    class function UnitName: string;
    class function UnitScope: string;
    {$IFDEF AUTOREFCOUNT}
    function _ObjAddRef: Integer; virtual;
    function _ObjRelease: Integer; virtual;
    {$ENDIF}
    function Equals(Obj: TObject): Boolean; virtual;
    function GetHashCode: Integer; virtual;
    function ToString: string; virtual;
    function SafeCallException(ExceptObject: TObject; ExceptAddr: Pointer): HResult; virtual;
    procedure AfterConstruction; virtual;
    procedure BeforeDestruction; virtual;
    procedure Dispatch(var Message); virtual;
    procedure DefaultHandler(var Message); virtual;
    class function NewInstance: TObject; virtual;
    procedure FreeInstance; virtual;
    destructor Destroy; virtual;
    public
    property RefCount: Integer read FRefCount;
    property Disposed: Boolean read GetDisposed;
  end;
```

## Unicode 与类名

像 MethodAddress 和 FieldAddress 这样的重载方法可以接受 UnicodeString（通常为 UTF-16）或 ShortString 参数（后者被视为 UTF-8 字符串）。事实上，接受普通 Unicode 字符串的版本会通过调用函数 UTF8EncodeToShortString 将其转换：

```
function TObject.FieldAddress(const Name: string): Pointer;
begin
  Result := FieldAddress(UTF8EncodeToShortString(Name));
end;
```

自语言引入 Unicode 支持以来，Object Pascal 中的类名在内部使用 ShortString 表示（一个字节字符的数组），但采用 UTF-8 编码，而非 ShortString 类型的传统 ANSI 编码。这种情况既发生在 TObject 层级，也发生在 RTTI 层级。

例如，ClassName 方法的实现方式为（使用了一些非常丑陋的低级代码）：

```
class function TObject.ClassName: string;
begin
  Result := UTF8ToString (
    PShortString (PPointer (
    Integer(Self) + vmtClassName)^)^);
end;
```

同样，在 TypInfo 单元中，所有访问类名的函数都会将内部的 UTF-8 ShortString 表示转换为 UnicodeString。属性名称也会发生类似情况。

## System 单元

虽然 TObject 类在语言中显然起着根本作用，以至于很难说它是语言的一部分还是运行时库的一部分，但 System 单元中还有其他低级类，它们构成了编译器支持的基本且集成的部分。不过，该单元的大部分内容由低级数据结构、简单记录结构、函数和过程以及少数几个类组成。

这里我将主要关注类，但不可否认的是，System 单元中的许多其他功能对语言至关重要。例如，系统单元定义了所谓的“内置”函数，这些函数没有实际代码，而是由编译器直接解析。sizeof 就是一个示例，编译器会直接将其替换为作为参数传递的数据结构的实际大小。

通过阅读添加到 System 单元开头的注释，可以了解其特殊作用（这主要是为了解释为什么浏览系统符号会导致进入此单元……但不是你要找的那个符号）：

> { 预定义的常量、类型、过程、 }
> { 和函数（例如 True、Integer 或 }
> { writeln）没有实际声明。}
> { 相反，它们内置于编译器中。}
> { 并被视为在 System 单元开头声明。}

阅读该单元的源代码可能相当乏味，也正因为如此，这里可以找到整个运行时库的一些低级代码。因此，我决定只描述其内容中非常有限的部分。

## 选定的 System 类型

如上所述，System 单元定义了核心数据类型以及针对不同数值类型、其他序数类型和字符串的许多类型别名。还有其他由系统在低级别使用的核心数据类型（包括枚举、记录和强类型别名），值得一看：

- TVisibilityClasses 是一个用于 RTTI 可见性设置的枚举（有关更多详细信息，请参见第 16 章）
- TGUID 是一个用于表示 Windows 上 GUID 的记录，但也适用于所有其他受支持的操作系统
- TMethod 是一个核心记录，表示用于事件处理程序的结构，包含一个指向方法地址的指针和一个指向当前对象的指针（在第 10 章中简要提及）
- TMonitor 是一个实现线程同步机制（称为“监视器”）的记录，该机制由 C.A.R. Hoare 和 Per Brinch Hansen 发明，并在 Wikipedia 的“监视器同步”条目下详细介绍。这是语言本身的核心线程支持功能，因为 TMonitor 信息附加到系统中的任何对象。
- TDateTime 是 Double 类型的强类型别名，用于存储日期信息（在值的整数部分）和时间信息（在值的小数部分）。其他别名包括 TDate 和 TTime 类型。这些类型在第 2 章中介绍。
- THandle 是数值类型的别名，用于表示对操作系统对象的引用，通常称为“句柄”（至少在 Windows API 术语中）。
- TMemoryManagerEx 是一个记录，保存核心内存操作，允许用自定义内存管理器替换系统内存管理器（这是 TMemoryManager 的较新版本，仍可用于向后兼容）。
- THeapStatus 是一个包含堆内存状态信息的记录，在第 13 章中简要提及。




TTextLineBreakStyle 是一个枚举，指示给定操作系统上文本文件的换行符样式。此类型的 DefaultTextLineBreakStyle 全局变量保存当前信息，被许多系统库使用。同样，sLineBreak 常量以字符串值表达相同信息。

## System 单元中的接口

System 单元中包含几种接口类型（以及少数在核心级别实现接口的类），值得深入了解。第 11 章已介绍过接口。以下是 System 单元中最相关的接口相关类型：

- IInterface 是所有其他接口继承的基本接口类型，对类而言其基本角色与 TObject 相同。
- IInvokable 和 IDispatch 是支持动态调用形式的接口（部分与 Windows COM 实现相关）。
- 枚举器支持和比较操作由以下接口定义：IEnumerator、IEnumerable、IEnumerator<T>、IEnumerable<T>、IComparable、IComparable<T> 和 IEquatable<T>。

还有一些核心类提供了接口的基本实现。在实现接口时，您通常会从这些类继承（第 11 章也有介绍）：

- TInterfacedObject，一个具有引用计数和接口 ID 检查基本实现的类。
- TAggregatedObject 和 TContainedObject，两个为聚合对象和 implements 语法提供特殊实现的类。

## 精选系统例程

System 单元中内置和标准过程与函数的数量相当庞大，但其中大部分并不常用。以下是每个 Object Pascal 开发者都应该了解的核心函数和过程的有限选集：

- CheckForCyclesProc 用于验证 ARC 下对象之间是否存在循环引用。它只能在 ARC 编译器中使用。
- Move 是系统中的核心内存复制操作，仅将给定字节数从一个内存位置复制到另一个位置（非常强大，非常快速，但略有危险）。
- ParamCount 和 ParamStr 函数可用于处理应用程序的命令行参数（实际上在 Windows 和 Mac 等 GUI 系统上也可用）。
- Random 和 Randomize 是两个经典函数（可能源自 BASIC），为您提供随机值（但只有在您记得调用 Randomize 时才是真正的随机）。
- 大量核心数学函数，此处完全省略。
- 许多字符串处理和字符串转换函数（在 UTF-16 Unicode、UTF-8、ANSI 和其他字符串格式之间），其中一些是平台特定的。

> **注意** 这些函数中的一些具有间接定义。换句话说，该函数实际上是指向真实函数的指针，以便原始系统行为可以在运行时代码中动态替换。（当然，前提是您知道自己在做什么，因为这可能是搞乱整个系统的好方法。）

## 预定义 RTTI 特性

本章要提到的最后一组数据类型与特性有关，即您可以附加到语言中任何符号上的额外 RTTI 信息。第 16 章已介绍过此主题，但在那里我没有提到系统中的预定义特性。

以下是系统单元中定义的特性类：

- TCustomAttribute 是为所有自定义特性定义的基类。这是您必须从中继承特性的基类（这也是编译器将类识别为特性的唯一方式，因为没有特殊的声明语法）。
- WeakAttribute 用于指示 ARC 下的弱引用（参见第 13 章）。
- UnsafeAttribute 也用于 ARC 下的特殊处理（第 13 章也有介绍）。
- RefAttribute 显然用于引用值。
- VolatileAttribute 指示易变变量，这些变量可能被外部修改，不应由编译器优化。
- StoredAttribute 是表达属性 stored 标志的替代方式。
- HPPGenAttribute 控制 C++ 接口文件（HPP）生成。
- HFAAttribute 目前未记录（但与 ARM 64 位架构相关）。

System 单元还有更多内容，但那是专家开发者的范畴。我更希望进入最后一章，在那里我将涉及 Classes 单元和一些 RTL 功能。

## 18：其他核心 RTL 类

如果可以说 TObject 类和 System 单元在所有意义上都是语言的结构部分，是编译器本身构建任何应用程序所需的内容，那么运行时库中的其他所有内容都可以被视为核心系统的可选扩展。

RTL 拥有非常庞大的系统函数集合，涵盖最常见的标准操作，部分可追溯到 Turbo Pascal 时代，早于 Object Pascal 语言。RTL 的许多单元是函数和例程的集合，包括核心单元（sysutils）、数学函数（math）、字符串操作（stringutils）以及日期和时间处理（DateUtils）等。

在本书中，我并不真正想深入探讨 RTL 的这一更传统部分，而是希望专注于核心类，这些类是 Object Pascal 中使用的可视化组件库（VCL 和 FireMonkey）以及其他子系统的基础。例如，TComponent 类定义了“基于组件”的架构概念。它也是内存管理和其他基础功能的基础。TPersistent 类对于流式传输组件表示至关重要。

还有许多其他类我们可以查看，因为 RTL 极其庞大，涵盖文件系统、核心线程支持、并行编程库、字符串构建、多种不同类型的集合和容器类、核心几何结构（如点和矩形）、核心数学结构（如向量和矩阵），以及更多更多内容。

鉴于本书的重点确实是 Object Pascal 语言，而不是库指南，此处我将只关注少数精选类，这些类要么因其关键角色被选中，要么因为它们是在近年来引入的，并且在很大程度上被开发者忽略。

### Classes 单元

Object Pascal RTL 类库（以及可视化库）的基础单元恰当地名为 System.Classes。此单元包含大部分杂项类的大型集合，没有特定侧重点。值得简要查看重要的类，然后对最重要的类进行深入分析。

### Classes 单元中的类

以下是简短列表（大约是该单元中实际定义的一半类）：

- `TList` 是指针的核心列表，通常被调整为无类型列表。一般来说，建议改用 `TList<T>`（第 14 章有介绍）。
- `TInterfaceList` 是实现 `IInterfaceList` 的线程安全接口列表，值得再看一眼（但此处不介绍）。
- `TBits` 是一个非常简单的类，用于操作数字或其他值中的单个位。它比使用移位和二进制 `or` 和 `and` 运算符进行位操作要高级得多。
- `TPersistent` 是一个基础类（`TComponent` 的基类），下一节将详细介绍。
- `TCollectionItem` 和 `TCollection` 是用于定义集合属性（即带有值数组的属性）的类。这些是组件开发者的重要类（间接地，在使用组件时也是），对通用最终用户代码则不那么重要。
- TStrings 是字符串的抽象列表，而 TStringList 是基础 TStrings 类的实际实现，用于存储实际字符串。每个项还附加了一个对象，这些是使用字符串列表作为名称/值字符串对的标准方式。关于此类的更多信息，请参见本章末尾的“使用字符串列表”部分。
- TStream 是表示任何带有顺序访问的字节序列的抽象类，可以涵盖许多不同的存储选项（内存、文件、字符串、套接字、BLOB 字段和许多其他）。Classes 单元定义了许多特定的流类，包括 THandleStream、TFileStream、TCustomMemoryStream、TMemoryStream、TBytesStream、TStringStream 和 TResourceStream。其他特定流在不同的 RTL 单元中声明。您可以在本章的“流简介”部分阅读流的介绍。
- 用于低级组件流式传输的类，如 TFiler、TReader、TWriter 和 TParser，主要由组件作者使用……甚至他们也不常使用。
- TThread 类，定义了平台无关的多线程应用程序支持。还有一个用于异步操作的类，称为 TBaseAsyncResult。
- 用于实现观察者模式的类（例如用于可视化实时绑定），包括 TObservers、TLinkObservers 和 TObserverMapping。
- 用于特定自定义特性的类，如 DefaultAttribute、NoDefaultAttribute、StoredAttribute 和 TObservableMemberAttribute。
- 基础 TComponent 类，是 VCL 和 FireMonkey 中所有可视和非可视组件的基类，本章后面将详细介绍。
- 用于操作和操作列表支持的类（操作是 UI 元素或内部发出的“命令”的抽象），包括 TBasicAction 和 TBasicActionLink。
- 表示非可视组件容器的类，TDataModule。
- 用于文件和流操作的更高级别接口，包括 TTextReader 和 TTextWriter、TBinaryReader 和 TBinaryWriter、TStringReader 和 TStringWriter、TStreamReader 和 TStreamWriter。这些类在本章中也有介绍。





## TPersistent 类

TObject 类有一个非常重要的子类，它是整个库的基础之一，名为 TPersistent。如果你查看该类的方法，其重要性可能令人惊讶……因为该类做的事情很少。TPersistent 类的一个关键元素是，它使用特殊的编译器选项 {M+} 定义，其作用是启用 published 关键字（第 10 章将介绍）。

published 关键字对流式属性具有根本作用，这也解释了该类的名称。最初，只有继承自 TPersistent 的类才能用作 published 属性的数据类型。Object Pascal 编译器后续版本中 RTTI 的扩展在一定程度上改变了这一局面，但 published 关键字和 {M+} 编译器选项的作用依然存在。

注意 使用当今的编译器，如果你将 published 关键字添加到不继承自 TPersistent 且没有 {M+} 编译器标志的类中，系统仍会添加适当的支持，并以警告形式提示。

TPersistent 类在层次结构中的具体作用是什么？首先，它是 TComponent 的基类（我将在下一节介绍）。其次，它是用作属性值数据类型的基类，以便这些属性及其内部结构能够被正确流式处理。示例包括表示字符串列表、位图、字体和其他对象的类。

如果 TPersistent 类最相关的特性是其对 published 关键字的“激活”，那么它仍有几个值得审视的有趣方法。第一个是 Assign 方法，用于将一个实例的对象数据复制到另一个实例（深拷贝，而非引用拷贝）。这是每个用作属性值的持久化类都应手动实现的功能（因为语言中没有自动深拷贝操作）。第二个是反向操作 AssignTo，它是受保护的。这两个方法以及类中可用的其他少数方法，主要由组件编写者使用，而非应用程序开发者。

## TComponent 类

TComponent 类是与 Object Pascal 编译器配合使用最多的组件库的基石。组件的概念基本上是指一个类，它具有一些额外的设计时行为、特定的流式处理能力（以便设计时配置可以在运行中的应用程序中保存和恢复），以及我们在第 10 章中讨论的 PME（属性-方法-事件）模型。

该类定义了大量标准行为和特性，引入了基于对象所有权概念的自身内存模型、跨组件通知等众多内容。虽然不会对所有属性和方法进行完整分析，但鉴于 TComponent 类在 RTL 中的核心作用，聚焦于其一些关键特性绝对值得。

TComponent 类的另一个关键特性是，它引入了虚拟 Create 构造函数，这对于从类引用创建对象的同时仍调用类特定的构造函数代码至关重要。我们在第 12 章中简要提及过，但这是 Object Pascal 语言的一个独特特性，值得理解。

## 组件所有权

所有权机制是 TComponent 类的关键元素。如果在创建组件时指定了所有者组件（作为参数传递给其虚拟构造函数），则该所有者组件负责销毁被拥有的组件。简而言之，每个组件都持有对其所有者的引用（Owner 属性），同时也持有其拥有的组件列表（Components 数组属性）及其数量（ComponentCount 属性）。

默认情况下，当你在设计器（窗体、帧或数据模块）中放置一个组件时，该设计器被视为组件的所有者。在代码中创建组件时，由你指定所有者，或传递 nil（在这种情况下，你需要自己负责从内存中释放该组件）。

可以使用 Components 和 ComponentCount 属性列出组件拥有的组件（此处为 aComp），代码如下：

```
var
  I: Integer;
begin
  for I := 0 to aComp.ComponentCount - 1 do
    aComp.Components[I].DoSomething;
```

或者使用原生枚举支持，编写如下：

```
var
  childComp: TComponent;
begin
  for childComp in aComp do
    childComp.DoSomething;
```

当组件被销毁时，它会从所有者列表中移除自身（如果有），并销毁其拥有的所有组件。这种机制对 Object Pascal 的内存管理至关重要：由于没有垃圾回收，所有权可以解决大多数内存管理问题，如第 13 章中部分所述。

如前所述，窗体或数据模块中的所有组件通常都以窗体或数据模块为所有者。只要释放窗体或数据模块，它们托管的组件也会被销毁。当从流中创建组件时，就会发生这种情况。

## 组件属性

除核心所有权机制外（该机制还包括此处未介绍的通知和其他特性），每个组件都有两个 published 属性：

- Name 是包含组件名称的字符串。它用于动态查找组件（调用所有者的 FindComponent 方法）以及将组件与引用它的窗体字段关联起来。同一所有者拥有的所有组件必须具有不同的名称，但它们的名称也可以为空。这里有两条简短规则：设置合适的组件名称以提高代码可读性，并且在运行时永远不要更改组件的名称（除非你真正了解可能产生的不良副作用）。

- Tag 是一个 NativeInt 值（过去曾是 Integer），库本身不使用它，但可供你用来将额外信息关联到组件。该类型与指针和对象引用大小兼容，这些指针和引用通常存储在组件的 Tag 中。

## ARC 下的组件所有权

在 ARC 编译器下，组件所有权的定义略有变化，但变化不大。主要区别在于，组件列表是常规引用列表，而组件指回其所有者的引用是弱引用。以下是类声明中的代码片段：

```
type
  TComponent = class(TPersistent, IInterface,
    IInterfaceComponentReference
  private
    [weak] FOwner: TComponent;
```

请注意，如果在使用经典 Delphi 编译器编译的代码中使用 weak 属性，则会被忽略。其余代码基本保持不变。

## 组件流式处理

FireMonkey 和 VCL 用于创建 FMX 或 DFM 文件的流式处理机制围绕 TComponent 类构建。以下是简要摘要。

Object Pascal 的流式处理机制保存组件及其子组件的 published 属性和事件。这就是你在 DFM 或 FMX 文件中看到的表示形式，也是你将组件从设计器复制粘贴到文本编辑器时得到的内容。有方法可以在运行时获取相同信息，但这超出了本简要介绍的范围。

一个关键点是，流式处理并不是组件 published 属性的完整集合。流式处理仅包括值不同于默认值的 published 属性（换句话说，为了减小体积，默认值不予保存），并且仅当它们被标记为 stored 时（这是默认行为）。stored 设置为 false（或返回 false 的函数）的属性不会被保存。此外，还有一种机制可以向流中添加额外的“假”属性并将其读回。因此，流中可以包含与任何 published 属性不匹配的值。

当从流文件重新创建组件时，会发生以下序列：

- 调用组件的虚拟 Create 构造函数（执行适当的初始化代码）
- 从流中加载属性和事件（对于事件，将方法名称重新映射到内存中的实际方法地址）
- 调用 Loaded 虚拟方法以完成加载（组件可以执行额外的自定义处理，此时属性值已可用）

## 现代文件访问

借鉴其祖先 Pascal 语言，Object Pascal 仍然拥有用于处理文件的关键字和核心语言机制。这些机制在引入 Object Pascal 时基本上已被弃用，我不会在本书中涉及它们。相反，本节将介绍几种处理文件的现代技术，包括 IOUtils 单元、流类以及读取器和写入器类。我不会深入探讨这些主题中的任何一个，而只是提供简要摘要和极少数演示。





## 输入/输出实用工具单元

System.IOUtils 单元是运行时库中相对较新的补充。它定义了三个记录，其中包含大部分类方法：TDirectory、TPath 和 TFile。

虽然 TDirectory 用于浏览文件夹并查找其文件和子文件夹这一点显而易见，但 TPath 和 TFile 之间的区别可能不太清楚。TPath 用于操作文件名和目录名，具有提取驱动器、不带路径的文件名、扩展名等的方法，也可用于操作 UNC 路径。而 TFile 记录则允许你检查文件时间戳和属性，还可以操作文件，例如向其中写入或复制它。

通常，查看示例会很有价值。IOFilesInFolder 应用程序项目可以提取给定文件夹的所有子文件夹，并可以获取该文件夹下具有特定扩展名的所有文件。

## 提取子文件夹

该程序可以使用 TDirectory 记录的 GetDirectories 方法，将参数 TSearchOption.soAllDirectories 传递给它，从而用目录下的文件夹列表填充列表框。结果是一个字符串数组，你可以对其进行枚举：

```
procedure TFormIOFiles.btnSubfoldersClick(Sender: TObject);
var
  pathList: TStringDynArray;
  strPath: string;
begin
  if TDirectory.Exists (edBaseFolder.Text) then
    begin
      ListBox1.Items.Clear;
      pathList := TDirectory.GetDirectories(edBaseFolder.Text,
        TSearchOption.soAllDirectories, nil);
      for strPath in pathList do
        ListBox1.Items.Add (strPath);
    end;
end;
```

## 搜索文件

程序的第二个按钮允许你获取这些文件夹中的所有文件，方法是基于给定掩码使用 GetFiles 调用扫描每个目录。你可以将类型为 TFilterPredicate 的匿名方法传递给 GetFiles 的重载版本，以实现更复杂的过滤。

此示例使用更简单的基于掩码的过滤，并填充一个内部字符串列表。然后在删除完整路径、仅保留文件名后，将该字符串列表的元素复制到用户界面。由于调用 GetDirectories 方法只能获取子文件夹而不能获取当前文件夹，因此程序先在当前文件夹中搜索，然后再查看每个子文件夹：

```
procedure TFormIOFiles.btnPasFilesClick(Sender: TObject);
var
  pathList, filesList: TStringDynArray;
  strPath, strFile: string;
begin
  if TDirectory.Exists (edBaseFolder.Text) then
  begin
    // clean up
    ListBox1.Items.Clear;

    // search in the given folder
    filesList := TDirectory.GetFiles (edBaseFolder.Text, '*.pas');
    for strFile in filesList do
      sFilesList.Add(strFile);

    // search in all subfolders
    pathList := TDirectory.GetDirectories(edBaseFolder.Text,
      TSearchOption.soAllDirectories, nil);
    for strPath in pathList do
    Begin
      filesList := TDirectory.GetFiles (strPath, '*.pas');
      for strFile in filesList do
        sFilesList.Add(strFile);
    end;

    // now copy the file names only (no path) to a listbox
    for strFile in sFilesList do
      ListBox1.Items.Add (TPath.GetFileName(strFile));
  end;
end;
```

在最后几行中，TPath 的 GetFileName 函数用于从文件的完整路径中提取文件名。TPath 记录还有其他一些有趣的方法，包括 GetTempFileName、GetRandomFileName、用于合并路径的方法、一些用于检查路径是否有效或包含非法字符的方法，以及更多。

## 流简介

如果 IOUtils 单元用于查找和操作文件，而当你想要读取或写入文件（或任何其他类似的顺序访问数据结构）时，可以使用 TStream 类及其众多派生类。TStream 抽象类只有少数属性（大小和 Position），以及所有流类共享的基本接口，主要是 Read 和 Write 方法。这个类表达的概念是顺序访问。每次读取或写入若干字节后，当前位置会随之推进相同的字节数。对于大多数流，你可以将位置向后移动，但也可能存在单向流。

## 常见流类

如前所述，Classes 单元定义了多个具体流类……包括以下几种：

- THandleStream 定义了通过文件句柄引用的磁盘文件流。
- TFileStream 定义了通过文件名引用的磁盘文件流。
- TBufferedFileStream 是一种优化的磁盘文件流，使用内存缓冲区以获得额外性能。该流类在 Delphi 10.1 Berlin 中引入。
- TMemoryStream 定义了内存中的数据流，也可以使用指针访问。
- TBytesStream 表示内存中的字节流，也可以像字节数组一样访问。
- TStringStream 将流与内存中的字符串关联。
- TResourceStream 定义了可以读取链接到应用程序可执行文件中的资源数据的流。

## 使用流

创建和使用流可以很简单，即创建特定类型的变量并调用组件的方法从文件加载内容。例如，给定一个流和一个备忘录组件，你可以写：

```
astream := TFileStream.Create (FileName, fmOpenRead);
Memo1.Lines.LoadFromStream (astream);
```

如你在此代码中所见，文件流的 Create 方法有两个参数：文件名和指示请求访问模式的某些标志。如前所述，流支持读取和写入操作，但这些操作相当底层，因此我更建议使用下一节中讨论的读取器和写入器类。

直接使用流提供的功能是全面操作，例如像上面代码片段中那样加载整个流，或者将一个流复制到另一个流：

```
procedure CopyFile (SourceName, TargetName: String);
var
  Stream1, Stream2: TFileStream;
begin
  Stream1 := TFileStream.Create (SourceName, fmOpenRead);
  try
    Stream2 := TFileStream.Create (TargetName,
      fmOpenWrite or fmCreate);
    try
      Stream2.CopyFrom (Stream1, Stream1.Size);
    finally
      Stream2.Free;
    end
  finally
    Stream1.Free;
  end
end;
```

## 使用读取器和写入器

向流写入和从流读取的一种非常好的方法是使用 RTL 中的读取器和写入器类。Classes 单元中定义了六个读取和写入类：

- TStringReader 和 TStringWriter 操作内存中的字符串（直接或使用 TStringBuilder）
- TStreamReader 和 TStreamWriter 操作通用流（文件流、内存流等）
- TBinaryReader 和 TBinaryWriter 操作二进制数据而非文本。

每个文本读取器实现几种基本读取技术：

```
function Read: Integer; overload;
function ReadLine: string;
function ReadToEnd: string;
```

每个文本写入器都有两组重载操作，不带（write）和带（writeLine）行结束符分隔符。以下是第一组：

```
procedure write(Value: Boolean); overload;
procedure write(Value: Char); overload;
procedure write(const Value: TCharArray); overload;
procedure write(Value: Double); overload;
procedure write(const Value: Int64); overload;
procedure write(Value: Integer); overload;
procedure write(Value: Int64); overload;
procedure write(Value: Object); overload;
procedure write(Value: Single); overload;
procedure write(const Value: string); overload;
procedure write(Value: Cardinal); overload;
procedure write(Value: UInt64); overload;
procedure write(const Format: string;
  Args: array of const); overload;
procedure Write(Value: TCharArray;
  Index, Count: Integer); overload;
```

## 文本读取器和写入器

向流写入时，TStreamWriter 类使用流，或使用文件名、追加/创建属性以及作为参数传递的 Unicode 编码创建一个流。

因此，我们可以像我在 Readerwriter 应用程序项目中所做的那样写：

```
var
sw: TStreamWriter;
begin
sw := TStreamWriter.Create('test.txt',
False, TEncoding.UTF8);
try
sw.WriteLine ('Hello, world');
sw.writeline ('Have a nice day');
sw.WriteLine (Left);
finally
sw.Free;
end;
```

对于 TStreamReader，你可以同样在流或文件上工作（在这种情况下，它可以从 UTF BOM 标记检测编码）：

```
var
sr: TStreamReader;
begin
sr := TStreamReader.Create('test.txt', True);
try
while not sr.EndOfStream do
Memo1.Lines.Add (sr.ReadLine);
finally
sr.Free;
end;
```

注意你如何检查 EndOfStream 状态。与直接使用文本流（甚至字符串）相比，这些类特别易于使用，并且性能良好。

## 二进制读取器和写入器

TBinaryReader 和 TBinaryWriter 类用于管理二进制数据而非文本文件。这些类通常封装一个流（文件流或任何类型的内存流，包括套接字和数据库表 BLOB 字段），并具有重载的 Read 和 Write 方法。





作为一个（相当简单）的示例，我编写了 BinaryFiles 应用程序项目。在第一部分中，该程序将几个二进制元素写入文件（属性值和当前时间），并将其读回，重新分配属性值：

```pascal
procedure TFormBinary.btnWriteClick(Sender: TObject);
var
  bw: TBinaryWriter;
begin
  bw := TBinaryWriter.Create('test.data', False);
  try
    bw.Write(Left);
    bw.Write(Now);
    Log ('File size: ' + IntToStr (bw.BaseStream.Size));
  finally
    bw.Free;
  end;
end;
```

```pascal
procedure TFormBinary.btnReadClick(Sender: TObject);
var
  br: TBinaryReader;
  time: TDateTime;
begin
  br := TBinaryReader.Create('test.data');
  try
    Left := br.ReadInt32;
    Log ('Left read: ' + IntToStr (Left));
    time := br.ReadDouble;
    Log ('Time read: ' + TimeToStr (time));
  finally
    br.Free;
  end;
end;
```

使用这些读取器和写入器类的关键规则是，你必须按照写入数据的相同顺序读取数据，否则数据将完全混乱。事实上，仅保存各个字段的二进制数据，而不包含字段本身的信息。没有什么能阻止你在文件中插入数据和元数据，例如在实际值之前保存下一个数据结构的大小，或引用字段的标记。

## 构建字符串和字符串列表

在了解文件和流之后，我想花点时间专注于操作字符串和字符串列表的方法。这些是非常常见的操作，RTL 提供了一组丰富的相关功能。这里我只介绍其中几个。

## TStringBuilder 类

我在第 6 章中已经提到过，与其他语言不同，Object Pascal 完全支持直接字符串连接，这实际上是一个相当快速的操作。然而，语言 RTL 还包含一个特定的类，用于从不同数据类型的片段中组装字符串，称为 TStringBuilder。

作为 TStringBuilder 类使用的简单示例，请考虑以下代码片段：

```pascal
var
  sBuilder: TStringBuilder;
  str1: string;
begin
  sBuilder := TStringBuilder.Create;
  sBuilder.Append(12);
  sBuilder.Append(' hello');
  str1 := sBuilder.ToString;
  sBuilder.Free;
end;
```

请注意，我们必须创建和销毁这个 TStringBuilder 对象。你从上面还可以注意到，可以将许多不同的数据类型作为参数传递给 Append 函数。

TStringBuilder 类的其他有趣方法包括 AppendFormat（内部调用 Format）和 AppendLine（添加 sLineBreak 值）。与 Append 一起，有一系列相应的 Insert 重载方法，以及 Remove 和几个 Replace 方法。

> **注意** TStringBuilder 类拥有友好的界面并提供良好的易用性。然而，就性能而言，使用标准字符串连接和格式化函数可以提供更好的结果，这与其他定义不可变字符串的编程语言不同，后者在纯字符串连接的情况下性能非常差。

## StringBuilder 中的方法链

TStringBuilder 类的一个非常具体的特性是，大多数方法都是返回其应用对象的当前对象的函数。

这种编程惯用法打开了方法链的可能性，即在前一个方法返回的对象上调用方法。而不是编写：

```pascal
sBuilder.Append(12);
sBuilder.AppendLine;
sBuilder.Append('hello');
```

你可以编写：

```pascal
sBuilder.Append(12).AppendLine.Append('hello');
```

可以格式化为：

```pascal
sBuilder.
Append(12).
AppendLine
Append('hello');
```

我倾向于比原始语法更喜欢这种语法，但我知道这只是语法糖，有些人确实更喜欢在每一行都拼写出对象的原始版本。无论如何，请记住，对 Append 的各种调用不会返回新对象（因此没有潜在的内存泄漏），而是你正在应用方法的完全相同的对象。

## 使用字符串列表

字符串列表是许多可视组件使用的非常常见的抽象，但也用作操作由单独行组成的文本的一种方式。有两个主要类用于处理字符串列表：

- TStrings 是一个抽象类，用于表示所有形式的字符串列表，无论其存储实现如何。该类定义了一个抽象字符串列表。出于这个原因，TStrings 对象仅用作能够存储字符串本身的组件的属性。
- TStringList 是 TStrings 的子类，定义了带有自己的存储的字符串列表。你可以使用此类在程序中定义字符串列表。

这两个字符串列表类还具有现成的方法，用于将其内容保存到文本文件或从文本文件加载，即 SaveToFile 和 LoadFromFile（两者均完全支持 Unicode）。要遍历列表，可以基于其索引使用简单的 for 语句，就像列表是一个数组一样，或者使用 for-in 枚举器。

## 运行时库非常庞大

RTL 中还有很多可以与 Object Pascal 编译器一起使用的内容，涵盖了多个操作系统开发的许多核心功能。详细介绍整个运行时库很容易填满另一本与本书同等大小的书。

如果我们只考虑库的主要部分，即“System”命名空间，它包括以下单元（我已从中删除了一些很少使用的单元）：

- System.Actions 包含操作架构的核心支持，该架构提供了一种表示与用户界面层相连但抽象的用户命令的方式。
- System.AnsiStrings 包含处理 Ansi 字符串的旧函数（仅限 Windows），在第 6 章中介绍过。
- System.Character 包含 Unicode 字符（Char 类型）的内置类型帮助程序，已在第 3 章中介绍。
- System.Classes 提供核心系统类，是我在本章第一部分中详细介绍的单元。
- System.Contnrs 包含旧的非泛型容器类，如对象列表、字典、队列和栈。我建议在可能时使用相同类的泛型版本。
- System.ConvertUtils 包含不同度量单位的转换实用程序库
- System.DateUtils 包含处理日期和时间值的函数
- System.Devices 与系统设备（如 GPS、加速度计等）进行交互。
- System.Diagnostics 定义了一种记录结构，用于在测试代码中精确测量经过时间，我在本书中偶尔使用过它。
- System.Generics 实际上有两个独立的单元，一个用于泛型集合，一个用于泛型类型。这些单元在第 14 章中介绍。
- System.Hash 包含定义哈希值的核心支持。
- System.ImageList 包含一个抽象的、与库无关的实现，用于将图像列表和单个图像的部分作为元素集合进行管理。
- System.IniFiles 定义了一个用于处理 INI 配置文件的接口，这类文件在 Windows 中很常见。
- System.IOUtils 定义了用于文件系统访问（文件、文件夹、路径）的记录，这些在本章前面已经介绍过。
- System.JSON 包含用于处理常用 JavaScript 对象表示法（即 JSON）数据的核心类。
- System.Math 定义数学运算函数，包括三角函数和财务函数。它的命名空间中还有用于向量和矩阵的其他单元。
- System.Messaging 包含用于在不同操作系统上处理消息的共享代码。
- System.NetEncoding 包含对一些常见 Internet 编码的处理，如 base64、HTML 和 URL。
- System.RegularExpressions 定义正则表达式（regex）支持。
- System.Rtti 包含完整的 RTTI 类集合，如第 16 章所述。
- System.StrUtils 包含核心和传统的字符串处理函数。
- System.SyncObjs 定义了一些用于同步多线程应用程序的类。
- System.SysUtils 包含基本的系统实用程序集合，其中一些最传统的实用程序可以追溯到编译器的早期。
- System.Threading 包含相当新的并行编程库的接口、记录和类。
- System.Types 包含一些核心附加数据类型，如 TPoint、TRectangle 和 TSize 记录，TBitConverter 类，以及 RTL 使用的更多基本数据类型。
- System.TypInfo 定义了较旧的 RTTI 接口，也在第 16 章中介绍，基本上已被 System.RTTI 单元中的接口取代。
- System.Variants 和 System.VarUtils 包含用于处理变体（第 5 章介绍的语言特性）的函数。
- System.Zip 与文件压缩和解压缩库进行交互。

RTL 还有几个其他部分是 System 命名空间的子部分，每个部分包含多个单元（偶尔数量很大，例如 System.win 命名空间），包括 HTTP 客户端（System.Net）和物联网支持（System.Beacon、System.Bluetooth、System.Sensors 和 System.Tether）。当然，还有用于与所有受支持的操作系统进行交互的翻译 API 和头文件。




再说一次，有大量现成可用的 RTL 函数、类型、记录、接口和类，供你探索，以发挥 Object Pascal 的强大功能。请花时间浏览系统文档以了解更多信息。

# 结束语

本章的结束标志着本书的结束，仅剩下以下三个附录。这是我第一本专门聚焦于 Object Pascal 语言的书籍，我会尽力保持对其进行更新，并长期维护本书文本和示例。再次请参阅 简介 以获取最新的书籍源代码，并访问本书网站以获取未来的信息和更新。

我希望阅读本书的过程能让你感到愉快，就像我撰写本书以及在过去20年里撰写关于 Object Pascal 的内容一样让我喜爱。

## 结束。

本书的最后一部分包含几个附录，它们专注于值得考虑但超出正文流程的特定侧面问题。其中包括 Pascal 和 Object Pascal 语言的简史以及一个术语表。

# 附录摘要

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


## 移动端

向移动端的转变以及面向ARM芯片的第一个Object Pascal编译器（由于Delphi之前支持的所有平台都仅限于Intel x86芯片）与基于开源LLVM编译器架构对编译器及相关工具（或“编译器工具链”）进行的整体重构相关联。Delphi XE4中发布的iOS ARM编译器是第一个基于LLVM的Object Pascal编译器，也是第一个引入一些新特性的编译器，例如自动引用计数（或ARC）以及对字符串数据类型的大规模“清理”。

同年晚些时候（2013年），Delphi XE5增加了对Android平台的支持，配备了第二个基于LLVM的ARM编译器。总结一下，Delphi XE5随附了6个用于Object Pascal语言的编译器（用于Win32、Win64、Mac OS X、Mac上的iOS模拟器、iOS ARM和Android ARM支持）。所有这些编译器都支持大体相同的语言定义，只有少数我已在本书中详细介绍的显著差异。

2014年头几个月，Embarcadero发布了一款基于相同核心移动技术的新开发工具，名为Appmethod。Appmethod使用了之前仅在Delphi中才有的相同Object Pascal编译器。2014年4月，该公司还发布了Delphi的XE6版本，而2014年9月则迎来了Appmethod的第三个版本和Delphi XE7，随后在2015年9月发布了Delphi XE8，其中包含了第一个面向iOS的ARM 64位编译器。

截至2016年初，Embarcadero又发布了两个新版本的Delphi，即10 Seattle和10.1 Berlin，并决定停用AppMethod产品。

## Glossary

### A

- **抽象类**
  一个未完全定义且仅提供子类应实现的方法接口的类。

- **歧义调用**
  当编译器有两个或多个选项来解析函数调用，且无法自动确定你试图调用哪一个时，你会收到此错误消息。

- **Android**
  Google为手机和平板电脑开发的操作系统名称，由于其开放性，已被数百家硬件供应商（除Google外）采用。Android目前是世界上使用最广泛的操作系统，已超越Microsoft Windows。

- **匿名方法**
  匿名方法或匿名函数是一个不与函数名称关联的函数，可以赋值给变量或作为参数传递给另一个函数，后者随后可以执行其代码。你可能会觉得与常规函数相比，匿名方法有点神奇。没错，它们确实如此！真正的神奇之处在于，它们可以访问声明它们的代码块中的变量，即使它们最终在不同的代码块中运行。匿名函数及其可访问的变量被称为闭包，这是同一功能的另一个名称。

### API

应用程序编程接口（API）由软件（如操作系统）提供，以便应用程序可以与其协同工作。例如，当应用程序在屏幕上显示一行文本时，通常会调用计算机GUI中的一个函数。计算机GUI提供的函数集合称为GUI的API。

通常，当软件为其所使用的语言提供API时，该API是用该语言编写的。例如，Microsoft Windows提供了面向C和C++语言的API。

注意 Object Pascal Windows单元为Microsoft Windows提供了一个Object Pascal API，消除了直接调用为从C或C++调用而编写的函数的麻烦。

### B

### 布尔表达式

布尔表达式是一个求值结果为true或false的表达式。一个简单的例子是1 = 2，结果恰好为false。布尔表达式不必是传统的数学表达式，它可以只是一个布尔类型的变量，甚至是一个返回布尔值的函数调用。

### C

### 基数

基数是自然数之一。简单来说，这意味着一个可用于计数且始终大于零的数字。

### 类

类是对象（该类的对象）在创建时将拥有的属性、方法和数据字段的定义。

### 注意

并非所有面向对象的语言都需要类来定义对象。JavaScript、IO和Rebol中的对象可以直接定义，而无需先定义类。

### 注意

记录的定义与Object Pascal中类的定义非常相似。记录具有成员，这些成员执行与类中的属性相同的功能，以及过程和函数，它们执行与类中的方法相同的功能。

### 代码点

Unicode字符集中元素的数值。世界上每个字母表中的每个字母、数字、标点符号都有一个代表它的Unicode代码点。

### 编译器指令

编译器指令是给编译器的一种特殊指令，用于更改其标准行为。编译器指令通过以$符号开头的特殊关键字指定，或可在项目选项中设置。

### 组件

组件是预构建的、可直接使用的代码对象，可以轻松地与应用程序代码和其他组件结合，从而大幅缩短应用程序开发所需时间。

VCL库和FireMonkey平台是随Delphi提供的两大此类组件集合。

### COM

组件对象模型是Microsoft Windows架构的核心部分。

### 控件

控件是GUI的一个元素，例如按钮、文本输入字段、图像容器等。控件通常被称为可视组件。

### CPU

CPU或中央处理器是任何计算机的核心，也是实际执行代码的部件。Object Pascal语言的语句需要被翻译成汇编代码，以便CPU能够理解。请注意，调试器中有CPU视图，这不适合新手。CPU通常与FPU协同工作。

### D

### 数据类型

数据类型是数据的特定类别，例如整数。在Object Pascal中，包含数据的变量（直接或间接）和所包含的值都有一个值。

注意 该值实际上以由其数据类型决定的形式作为二进制数据存储在可执行程序中。

### 设计模式

观察不同开发者用于解决不同问题的软件架构，你可以注意到相似之处和共同元素。设计模式是对这种常见设计的认可，以标准方式表达，并抽象到足以适用于多种不同情况。软件世界的设计模式运动始于1994年，当时Erich Gamma、Richard Helm、Ralph Johnson和John Vlissides编写了《设计模式：可复用面向对象软件的基础》（"Design Patterns, Elements of Reusable Object-Oriented Software"，Addison-Wesley，1994年，ISBN：0-201-633612）。作者通常被称为"Gamma et al."，但更常被称为“四人帮”或简称“GoF”。该书通常口语化地称为“GoF书”。在GoF书中，作者描述了软件模式的概念，指出了描述它们的精确方法，并提供了23种模式的目录，分为三组：创建型、结构型和行为型。

### DLL

动态链接库是一个函数库，这些函数不包含在应用程序的可执行代码中。相反，当应用程序运行时，它会将库加载到内存中，然后就能调用库中包含的函数。这些库通常设计为由许多应用程序使用。在Windows以外的平台上，同类型的库称为共享对象（或SO）。

### E

### 事件

类的一个特殊属性，允许将特定的“行为”附加到对象上，以便在发生某事（“事件”）时执行。事件是RAD开发模型的一部分。

### F

### FireMonkey

FireMonkey（或更正式的FM平台）或FMX是随Delphi提供的可视和非可视组件库。这些组件是跨平台的，因此在Windows、OS X、iOS和Android上都能同样好地工作。

### 窗体

窗体是VCL和FireMonkey中用于主窗口的术语。

### 文件系统

文件系统是计算机操作系统的一部分，用于组织计算机上数据的存储方式并管理数据的存储和检索。

### FPU

FPU或浮点单元是CPU的伴随部件，专注于极快地执行复杂的浮点数计算。

### 函数

函数是执行某些操作（或计算）并返回结果的代码块。它可以



接受预设数量的参数以变化计算。

### 函数重载

函数重载是编程语言的一项特性，这些语言对变量类型要求严格，允许程序员声明不同版本的函数，这些版本可以接受不同类型的参数。

## G

### 全局内存

全局内存是应用程序全局变量的静态内存区域。此内存在应用程序的整个生命周期内使用，且不能增长（有关动态分配内存区域，请参见堆内存）。全局内存在 Object Pascal 应用程序中很少使用。

### GUI

图形用户界面，允许用户通过图形图标和其他可视指示器与计算机、平板电脑和手机进行交互。与 GUI 的大多数用户交互是通过使用鼠标（或类似的指针设备）或手指进行指向、触摸、按压、滑动和其他手势来完成的。

## H

### 堆内存

堆是用于动态分配内存块的内存区域。顾名思义，堆内存分配中没有结构或顺序。每当需要一个块时，它会从空闲区域获取。各个块的生命周期不同，分配和释放的顺序无关。堆内存用于对象、字符串、动态数组和其他引用类型的数据（参见引用），也用于手动分配的块（参见指针）。堆很大但不是无限的，如果你不从内存中释放未使用的对象，你的应用程序最终会耗尽内存。

## I

### IDE

集成开发环境是一个单一应用程序，为开发人员提供广泛的工具，以便他们能够高效工作。至少，IDE 将提供源代码编辑器、构建自动化工具和调试器。现代 IDE 的概念是与来自 Borland 的最初几个 Turbo Pascal 编译器一起发明的，这些是 Embarcadero Technologies 当今 Object Pascal IDE 的前身。Delphi 附带的 Object Pascal IDE 非常复杂，例如包括 GUI 设计、代码模板、代码重构和集成单元测试。

### （类型）继承

类型继承是面向对象编程（OOP）的核心原则之一。其思想是数据类型可以扩展现有数据类型，为其添加新功能。这种类型扩展称为类型继承，还涉及基类和派生类、或父类和子类等术语。

### 接口

通常指软件模块能做什么的抽象声明。在 Object Pascal 中，接口是纯抽象类定义（仅由方法组成，没有数据），类似于 C# 或 Java。有关完整内容，请参见第 11 章。但是，该语言对于单元仍然有接口的概念，在这种情况下，这是单元中声明对其他单元可见内容的部分。两种情况都使用相同的 interface 关键字。

### iOS

为 Apple iPhone、iPad 和类似设备提供动力的操作系统的名称。

## M

### 方法

方法是与对象绑定的函数或过程。方法可以访问对象中存储的所有数据。

## O

### 对象

对象是一些数据项（属性和字段）和代码（方法）的组合。对象是类的实例，类定义了一组（或类型）对象。

### OOP

面向对象编程是 Object Pascal 背后的概念结构，基于类、继承和多态等概念。现代 Object Pascal 也支持其他编程范式，得益于泛型、匿名方法和反射等特性。

### 序数类型

序数类型是带有序列概念的类型。你可以想到整数，但字符也有序列，甚至自定义枚举类型也是如此。

### OS X

Apple Mac 计算机的操作系统名称。

## P

### 指针

指针是直接持有内存地址的变量。指针可以引用内存中某些数据或函数的位置。指针不常用，而引用（参见引用）是不透明且受管理的指针，非常常见，而且也要容易使用得多。

### 多态

多态是对方法的调用能够根据其作用的对象呈现“不同形式”（即最终执行不同操作）的能力。它是 OOP 语言的标准特征。

### 过程

过程是一段代码（或子程序），可以从程序的其他部分调用。过程可以接受参数以变化其执行的操作。与函数不同，过程不返回值。

### 项目选项

一组配置选项，影响应用程序项目的整体结构，以及编译器和链接器的行为。

### 属性

属性是对象的“抽象”数据项，可以直接映射到数据，或使用方法来读取和写入数据。

## R

### RAD

快速应用程序开发是开发环境的一种特性，使构建应用程序变得容易且快速。RAD 工具通常基于可视化设计器，尽管这是一个相当古老的定义，如今很少使用。

### 记录

简单记录是以结构化方式存储的数据项集合。记录在类型定义中定义，显示记录中各个数据项的顺序和类型。

Object Pascal 还包括高级记录，可以像对象一样具有方法。

### 递归

递归或递归调用是描述一个函数的方式，该函数不断调用自身，直到满足给定条件。递归调用通常是循环或迭代的更好替代方案。乘法的递归实现示例是：取第一个数字的值，然后加上同一个数字乘以另一个数字减一的结果，直到另一个数字变为零。

### 引用

引用是指向内存中其他位置某些数据的变量，而不是直接存储它。在 Object Pascal 中，类和字符串类型的变量，以及接口和动态数组，都是引用。与指针（参见指针）不同，引用通常由编译器和运行时库管理，开发人员只需很少的低级知识和直接内存操作。

### RTTI（或反射）

运行时类型信息的缩写，是指在实际应用程序中访问运行时信息（传统上仅编译器可用）的能力。其他编程环境将此功能称为反射。

### 运行时库（RTL）

这是一组预先编写的例程，编译器会自动将其与应用程序代码一起包含以构建可执行应用程序。它包括对许多基本操作的支持，尤其是在运行应用程序时需要与操作系统交互的操作（例如分配内存、读写数据、与文件系统交互）。

## S

### SDK

软件开发工具包是一组用于为特定环境构建软件的软件工具。一个很好的示例是 Android SDK，它提供了构建、测试和调试 Android 应用程序所需的 API 库和开发者工具。

**注意** Object Pascal 和 FireMonkey 平台提供单元，允许程序利用 Android API 库，而 IDE 处理 Android 应用程序的构建、测试和调试。

### 搜索路径

编译器在查找 uses 语句中引用的外部单元时会搜索的一组文件夹。

### 栈（内存）

栈是动态且有序分配的内存区域。每次调用方法、过程或函数时，都会预留其自身的内存区域（用于局部变量，包括临时变量，以及参数）。当方法返回时，内存会以非常有序的方式被清除。耗尽栈内存的唯一真实场景是方法进入无限递归调用（参见递归）。

**注意** 在大多数情况下，在栈上分配的局部变量不会初始化为零；你需要在使用前设置它们的值。

## U

### Unicode

Unicode 是将单个文本字符记录为二进制数据（0 和 1 的序列）的标准方式。如果文本符合 Unicode 标准，则可以在程序之间可靠地交换、处理和显示。该标准非常庞大，涵盖了来自约 100 种不同书写字母和文字的 110,000 多种不同字符。

## V

### VCL

可视化组件库是随 Delphi 提供的一组庞大的可视化组件。VCL 的 GUI 组件是原生 Windows GUI 组件。

### 虚方法

虚方法是在类的类型定义中声明的函数或过程，可以被其子类重写。所谓基类也可以为该方法包含定义



可由子类使用。如果基类没有定义方法的默认版本，任何子类都必须提供虚方法的定义。

## W

- 窗口：窗口是屏幕上的一个区域，包含用户可与之交互的 GUI 元素。GUI 应用程序可以显示多个窗口。在 VCL 和 FireMonkey 中，窗口使用 Form 进行定义。
- Windows：Microsoft 操作系统的名称，它（与当时的其他操作系统如 Apple Mac 操作系统一起）率先引入了图形窗口的概念（参见上一条目）。

## Index

- 1
- 1252 代码页 159
- 1900 75
- 1983 530
- 1995 1, 531
- 6
- 64 位 56, 64, 154, 398, 533

### A

- 抽象 34, 240 页
- 抽象类 308, 535
- 访问违例 381
- ActionList 302
- 适配器模式 324
- 地址运算符 138, 142, 153
- 销毁后 263
- AJAX 451
- Algol 50, 530
- 算法 + 数据结构 = 程序 81
- 对齐 137, 219
- Allen Bauer 4, 118, 362
- 字母表 158
- 歧义调用 107, 535
- And 73
- Anders Hejlsberg 195, 237, 531
- Android 46, 533, 535, 539, 544
- 尖括号 389, 392
- 匿名委托 436
- 匿名事件处理程序 445
- 匿名方法 436, 535
- ANSI 190
- ANSIChr 60, 185
- AnsiString 191 页
- API 536, 542
- Append 522
- Apple 531, 541 页, 546
- Apple 的 Instruments 工具 376
- Application 261
- Appmethod 533
- ARC 105, 147, 211 页, 216, 263, 312, 353, 357, 360 页, 370, 514
- ArcCosh 65
- ARM 芯片 533
- 数组 33
- 数组属性 280, 304
- 数组 122
- 记录数组 135
- As 73, 244, 311, 323, 380
- ASCII 158
- 汇编器 530
- Assign 221, 353, 312
- Assigned 155, 381
- 赋值 48, 50
- 特性类 472
- 特性 471
- 自动引用计数 357
- AUTOREFCOUNT 359
- AutoSize 219

### B

- 银行家舍入法 78
- Barry Kelly 468, 476
- BASIC 28, 47, 530
- 基本多语文平面 162
- 构造前 263
- Begin 33
- BOM 标记 520
- 布尔 55, 60
- 布尔表达式 536
- 布尔类型 536
- BoolToStr 60
- Borland 530 页
  - Borland C++ 4.0 面向对象编程 387
  - Break 93 页, 102
  - 缓冲区溢出 373
  - Button1Click 22
  - 字节 55
  - 字节顺序标记 162
  - ByteLength 186

### C

- C 27, 29, 46, 48, 50, 56, 58, 60, 73, 76, 82 页, 86 页, 90, 95, 97, 103, 115, 122, 140
- C# 25, 47, 50, 66, 69, 73, 86, 88, 96, 138, 195, 198, 200, 211, 223, 223, 228, 234, 237, 242, 244, 252, 272 页, 280, 282, 287, 289, 307, 326, 387, 405, 436
- C++ 25, 27, 40, 47, 58, 96, 103, 122, 143, 195, 208, 211, 217, 234, 252, 307, 387, 430, 532
- 回调函数 330
- 调用约定 351
- 调用约定 114
- 驼峰命名法 28
- 捕获变量 440
- Cardinal 55, 537
- 插入符号 153
- Cary Jensen 4
- Case 33, 85 页
- 不区分大小写 27
- Catch 252
- Cdecl 114
- Char 55, 60 页, 166
- 字符 60
- Chars[] 174 页, 179
- 复选框 83
- CheckForCycles 367
- CheckForCyclesProc 505
- 检查内存 370
- Chr 62, 78
- Chris Bensen 281
- 类 34, 537
- 类完成 197
- 类约束 402
- 类构造函数 38, 333, 400
- 类数据 327
- 类助手 342
- 类方法 327
- Class Of 337
- 类运算符 144
- 类属性 332
- 类引用 336
- 类变量 331
- 类 196
- Classes 单元 519
- ClassInfo 496
- ClassName 338, 495 页
- ClassNames 496
- ClassParent 496
- ClassType 495 页
- Clear 378
- ClientDataSet 419
- 关闭 526
- 闭包 287, 436, 536
- COBOL 530
- 代码 19
- 代码补全 31, 275 页, 280, 290
- 代码洞察 31
- 代码参数 101, 107
- 代码点 537
- 代码点 159
- CodeGear 532
- CodeRage 4
- Delphi 中的编码 306
- COM 60, 105, 149, 192, 281, 308, 323, 537
- 逗号 86
- 注释 25
- 公共祖先类 228
- Comp 64
- Compare 179
- 编译器指令 458
  - RTTI 458
  - $ALIGN 137
  - $DEFINE 43, 373
  - $ELSE 43
  - $HIGHCHARUNICODE 169 页
  - $IF 43, 45
  - $IFDEF 43 页, 46, 117
  - $IFEND 43, 45
  - $INCLUDE 40, 46
  - $INLINE 111
  - $J 53
  - $M 284 页, 455, 512
  - $RTTI 458 页
  - $SCOPEDENUMS 68 页
  - $StrongLinkTypes 460
  - $VARPROPSSETTER 281
  - $WeakLinkRTTI 460
  - $Z 68
  - $ZEROBASEDSTRING 176
- 编译器指令 26, 43, 537
- 编译器版本 44
- CompilerCount 513
- 组件 513, 537
- 复合语句 82
- 字符串连接 177
- 连接 74
- 条件定义 43
- 控制台应用程序 20
- Const 33, 353, 359
- 常量参数 105
- 常量 52
- 构造函数 34
- 构造函数 213, 238, 262, 302, 377
- Contains 179
- Continue 93 页
- 控制字符 61
- 控件 537
- 转换 51
- 转换 77
- ConvertFromUtf32 168
- Copy 128, 178
- 写时复制 171 页
- CountChars 179
- 协变返回类型 430
- CPU 63, 78, 92, 538 页
- Create 228, 363, 378, 494, 515
- 创建组件 295
- 货币 64
- Current 297

### D

- Daniel Magin 376
- Daniel Wolf 376
- 数据类型 55, 538
- 日期 74 页
- DateTimeToStr 75
- David I 4
- DayOfWeek 76
- 德摩根定律 91
- 调试器 253
- Dec 58, 167
- DecodeDate 76
- 默认 280, 398
- 默认构造函数约束 408
- 默认参数 109
- DefaultTextLineBreakStyle 505
- DefaultUnicodeCodePage 186
- 延迟加载 118
- 委托 286, 289
- Delete 129
- Delphi 2, 531, 537, 541
- DeQuoted 179
- 设计模式 538
- 设计时 283
- Destroy 214, 228, 356, 363
- 析构函数 34, 214, 355
- 析构函数 377
- 字典 416
- Dispose 154





## D
- 已处置 361
- DisposeOf 360pp., 364
- Div 73p.
- DLL 539
- Do 34, 252
- DoCompare 415
- 带点单元名 37
- Double 33, 63
- Downto 34
- DupString 182
- Dynamic 239, 293
- 动态数组 126, 129
- 动态绑定 233
- 动态链接库 539

## E
- 早期绑定 31
- 编辑器颜色 31
- EDivByZero 254
- EExternalException 118
- EInvalidCast 244
- Elir 100
- Else 33, 84
- Embarcadero Technologies 2, 4, 532, 541
- Empty 171
- 封装 140, 204, 229, 272, 284
- EncodeDate 76
- End 33
- EndOfStream 520
- EndsWith 179
- 枚举类型 68
- 枚举 297
- EProgrammerNotFound 255
- Equals 179, 499
- 埃里希·伽玛 538
- Erlang 100
- 错误洞察 31
- EurekaLog 258
- 事件驱动编程 286
- 事件 286pp., 290, 292, 301, 539

### 示例
- AdvancedExcept 265p., 268
- AlignTest 137
- Animals1 232pp.
- Animals2 234p.
- Animals3 241
- AnonAjax 450, 452p.
- AnonButton 445
- AnonLargeStrings 447
- AnonymousFirst 436, 439, 441
- ArraysTest 123p.
- AutoRTTI 285
- BinaryFiles 521
- CaseTest 85
- CharsTest 61p., 88
- CharTest 168
- ClassConstraint 402
- ClassCtor 334
- ClassHelperDemo 342
- ClassRef 339p.
- ClassStatic 329, 332
- ClicksCount 209
- CodePoints 160
- ControlHelper 344
- CountObj 332
- CreateComps 211p.
- CustomerDictionary 417
- Date3 214p.
- DateComp 296
- DateComponent 297
- DateCompTest 297
- DateEvent 293, 297
- DatePackage 296p.
- DateProperties 278
- Dates1 199
- Dates2 206
- Dates3 216
- Dates4 218
- DerivedDates 226p.
- DynamicEvents 290
- DynArray 127p.
- DynArrayConcat 129
- EncodingTest 189
- ErrorLog 261
- ExceptFinally 259
- ExceptionFlow 257
- ExceptionsTest 252
- ExpressionsTest 72
- FloatTest 64
- FlowTest 93, 102
- FormatString 183
- FormProperties 276
- For.Test 88p.
- Functions.Test 97
- FunctionTest 96, 499p.
- GenericClassCtor 401
- GenericCodeGen 396
- GenericInterface 421p.
- GenericMethod 394
- GenericTypeFunc 398p.
- HelloConsole 20
- HelloPlatform 46
- HelloVisual 22
- IdentifiersTest 27
- IfTest 83p.
- InliningTest 111
- IntegersTest 57, 59
- InterceptBaseClass 477
- Intf101 309, 311
- IntfConstraint 405, 407p., 422
- IntfConstraints 421
- IntfDemo 316p., 322
- IntfError 313p.
- IoFilesInFolder 516
- KeyValueClassic 388
- KeyValueGeneric 390
- LargeString 177, 447
- LeakTest 372
- ListDemoMd2005 411p.
- LoopsTest 90
- NestedClass 222
- NestedTypes 221
- NumbersEnumerator 298
- ObjFromIntf 323
- OpenArray 130p., 133
- OperatorsOver 146p.
- OverloadTest 106, 108p.
- ParamsTest 102, 104p.
- PointersTest 154p.
- ProcType 116
- Protection 230p.
- RecordWriter 520
- RecordMethods 140, 143
- RecordsDemo 133
- RecordsTest 135, 137
- ReintroduceTest 238
- RttiAccess 469p.
- RttiAttrib 473p.
- RttiIntro 457
- SafeCode 378p., 382
- ShowUnicode 163
- SmartPointers 430
- StaticCallBack 330
- StringHelperTest 180
- StringListVsDictionary 420
- StringMetaTest 185p.
- Strings101 172
- TimeNow 76
- TypeAliasHelper 348
- TypeCompRules 391, 393
- TypesList 460, 464
- VariablesTest 51p.
- VariantTest 150, 152
- VarProp 281
- ViewDate 219, 226, 278
- VisualInheritTest 247
- WebFind 449p., 452
- XmlPersist 485

- 异常 35, 252p., 255, 259, 265, 267, 335
- 异常处理 251
- 异常 377
- 异常处理 35
- 异常层次结构 254
- Exclude 71
- Exit 94, 102
- Explicit 145p.
- 表达式上下文 436
- 表达式 71p.
- Extended 63
- 扩展RTTI 458
- 外部函数 117

## F
- 法布里齐奥·斯基亚维 3
- Facebook 3
- False 60
- Fastcall 114
- FastMM4 371, 373
- 字段对齐 137
- File 33
- 文件访问 515
- 文件系统 539
- 文件类型 156

### 文件
- DCU 40
- DFM 283, 305
- DPR 24, 42
- FMX 283, 305
- INC 40
- INI 524
- PAS 24, 40

- 最终方法 242
- 终止化 33, 38, 334
- Finally 35, 252, 258p., 354, 358, 378p.
- FindComponent 514
- FindHInstance 381
- FindType 460
- FireDAC 46
- FireMonkey 21, 533, 537, 539
- 浮点数 63
- FloatToDecimal 78
- FloatToStr 78
- For 33, 86p., 297
- For-in 88
- Form 301p., 539, 546
- Format 79, 131, 178, 182
- FormatDateTime 76, 152
- FormatFloat 79
- Forms 276
- FORTRAN 530
- Forward 98
- 前置声明 98
- FPU 63, 538p.
- Free 20p., 214, 228, 263, 355p., 362, 364
- FreeAndNil 203, 357, 360, 364
- FreeInstance 376
- FreeMem 374
- 友元类 208
- From 468
- Function 34, 96, 539
- 函数指针 115

## G
- 四人帮 538
- 垃圾回收 201, 349, 358
- 泛型约束 402
- 泛型容器 410
- 泛型字典 416
- 泛型方法 394
- 泛型类型声明 392
- GetDirectories 516
- GetEnumerator 89, 297, 299
- GetFiles 516
- GetHashCode 179, 481, 499
- GetMem 352, 374
- GetMemoryManagerState 371
- GetMemoryMap 371
- GetMinimumBlockAlignment 372
- GetNumericValue 167
- GetPackages 466
- GetPropValue 286
- GetType 460
- GetTypeKind 398
- GetUnicodeCategory 167
- GetUserName 117
- GetWindowText 374
- 全局内存 350, 540
- 全局变量 51, 54, 302, 350
- Google 353
- Goto 94
- 字素 159
- GUI 536p., 540
- GUID 309, 322, 422

## H
- Halt 94
- Haskell 100
- HasWeakRef 398
- 堆 171, 351, 540
- HFAAttribute 507
- High 58, 123p., 127, 167, 176
- HPPGENAttribute 507

## I
- IComparer 413p., 424
- IDE 20, 25, 107, 141, 245, 275, 284, 296, 531, 541
- 标识符 26p.
- IDispatch 505
- IEnumerator 89
- IEqualityComparer 424
- If 33, 83p.
- IfThen 165, 182
- Interface 308p., 318, 322, 505





- 可调用 505
- 实现 33, 36
- 实现 319, 505
- 隐式 145, 148, 427, 468
- In 34, 70
- Inc 58, 167, 274
- 包含 40, 71
- 缩进 29
- 索引器 280
- IndexOf 179
- IndexOfAny 179
- 信息隐藏 204
- 继承 225, 231, 238, 541
- Inherited 34, 216, 238, 248
- InheritsFrom 338, 381, 496
- 初始化 33, 38, 334
- 内联 34, 111
- InnerException 265, 268
- 插入 129, 178, 522
- InstanceSize 338, 403, 495
- Int 78
- Int64 55
- Integer 33, 55
- 整数类型帮助程序 56
- InterfacedPayment 65
- 接口 32, 34, 36
- 接口约束 405
- 接口委托 318
- 接口 ID 422
- 接口属性 317
- 接口 307, 311, 324, 370, 541
- 物联网 525
- 拦截器类 325, 342
- 内置记录帮助程序 57
- 内置类型帮助程序 2
- IntToStr 78
- 无效类型转换 468
- 调用 442, 470
- IO 193
- IOS 46, 533, 539, 541
- Is 243, 322, 380
- IsChecked 83
- IsControl 167
- IsDelimiter 179
- IsEmpty 179
- IsInArray 168
- IsLetter 61
- IsLetterOrDigit 167
- IsLower 168
- IsManagedType 398
- IsNullOrWhiteSpace 179
- IsNumber 61, 167
- ISO 编码 158
- IsPointerToObject 382
- IsPunctuation 61
- IsSurrogate 168
- IsUpper 168
- IsWhiteSpace 167
- IUnknown 308

### J

- Java 1, 25, 27, 47, 50, 66, 73, 86, 96, 122, 143, 198, 200, 211, 223, 228, 234, 242, 252, 272, 282, 287, 307, 326, 532
- JavaScript 2, 25, 27, 47, 50, 90, 96, 122, 138, 149, 193, 211, 287, 436, 532
- JclDebug 258
- John Thomas 4
- Join 178
- JSON 525

### K

- 键值对 388
- 关键字 32

### L

- 标签 219
- 语言关键字 32
- LargeInt 56
- LastIndexOf 179
- 后期绑定 233
- 延迟初始化 355, 417, 428
- 泄漏检测 371
- Length 127, 171
- 库 32
- 库路径 40
- 生命周期 54
- 局部变量的生命周期 439
- LIFO 351
- ListBox 412
- ListView 163, 419
- 字面量值 49
- 字面量 169
- 小端序 189
- 实时模板 48
- LLVM 357, 359, 533
- 已加载 515
- LoadFromFile 523
- 加载变量 54
- 循环 88, 90
- Low 58, 123, 17, 167, 176
- LowerCase 179
- Lua 193
- LValue 50

### M

- Mac OS X 45
- MadExcept 258
- Malcolm Groves 474
- Malloc 376
- Marco Cantu 4
- 精通 Delphi 4
- Max 111
- MeanAndStdDev 65
- MediaPlayer 235
- Memo 22
- 内存泄漏 201
- 消息处理程序 239
- MessageDlg 98
- 元类 337
- 方法 100
- 方法链 522
- 方法指针 287
- 方法 140, 199, 542
- 方法别名 320
- Microsoft 531, 546
- Mod 73
- Modula-2 531
- MomentSkewKurtosis 65
- 监视器同步 504
- 移动 506
- 多维静态数组 124
- 多重继承 307

### N

- 名称 301, 514
- 命名构造函数 213
- 命名类型 66
- 命名空间 41
- NativeInt 56, 154
- 嵌套异常 265
- 嵌套类型 221
- NeverSleepOnMMThreadContention 372
- New 154
- NewInstance 376
- NEXTGEN 359
- Nick Hodges 306
- Niklaus Wirth 81, 531
- Nicklaus Wirth 530
- Nil 35, 151, 202, 356, 394
- Not 73
- 通知 416
- Now 75
- NULL 151
- 空语句 82
- NumberBox 85
- 数值类型 55

### O

- 对象 34, 542
- 对象检查器 290, 293, 295
- 对象引用模型 200, 352
- 面向对象编程 193, 195
- Objective-C 25, 73, 143, 149, 202, 357, 369
- 对象 196, 199
- 对象作为参数 353
- Odd 58
- Of 33
- Of Object 288, 292
- On 252
- OnChange 339
- OnClick 288, 292, 301, 446
- OnCreate 163, 330
- OnException 256, 261
- OnMouseDown 339
- OOP 541
- 开放数组参数 130
- 开闭原则 341
- 运算符重载 144





- 运算符 ... 35, 71p.
- 或 ... 73
- Ord ... 58, 78, 167
- 序数类型 ... 542
- 序数类型 ... 55
- OS X ... 539, 542
- Out ... 105
- 超出范围 ... 59
- 溢出检查 ... 60
- 溢出 ... 34, 106, 295
- 重载方法 ... 216
- 重载 ... 540
- 重写 ... 34, 216, 234p, 295
- 所有者 ... 354, 513
- 所有权 ... 354, 513

## P
- 包 ... 32
- PadLeft ... 179
- 并行编程库 ... 450, 525
- ParamCount ... 506
- 参数 ... 101
- 参数化类型 ... 389
- ParamStr ... 506
- 父级 ... 212, 340
- 父类 ... 338
- 解析 ... 58, 178
- Pascal ... 114, 529p.
- 彼得·伍德 ... 3
- PHP ... 149, 532
- 皮亚琴察 ... 2
- 皮埃尔·拉里什 ... 371
- 指针 ... 138, 153, 362, 542
- 多态 ... 231, 233, 321, 543
- 苏黎世理工学院 ... 530
- 位置 ... 517
- 优先级 ... 72
- Pred ... 58
- 美化打印 ... 24
- 私有 ... 34, 142, 204p, 207, 230
- 过程类型 ... 114
- 过程 ... 34, 96, 543
- 程序 ... 32
- 程序文件 ... 42
- 项目管理器 ... 42, 296
- 项目选项 ... 42p, 68, 543

- 属性 ... 272, 292, 304, 332, 543
- 按引用的属性 ... 281
- 属性 ... 35
- 受保护 ... 35, 204, 229p.
- 受保护黑客 ... 229
- 公共 ... 35, 204, 283
- 已发布 ... 35, 282pp, 455, 512
- Python ... 149

## Q
- 限定类名 ... 496
- QueryInterface ... 322
- QuotedString ... 179
- 引号 ... 49p.

## R
- RAD ... 543
- RAD 和 OOP ... 300
- RAD Studio ... 2
- 引发 ... 35, 252, 257
- RaiseOuterException ... 266
- Random ... 506
- Randomize ... 506
- 范围检查错误 ... 68
- 范围检查 ... 123
- RawByteString ... 192
- 雷·科诺普卡 ... 302
- 只读属性 ... 35, 272, 518pp.
- 只读属性 ... 273
- 读取器 ... 519
- Real ... 33, 63
- Rebol ... 72, 193
- 记录 ... 33, 543
- 记录助手 ... 346
- 记录助手 ... 345
- 记录类型 ... 133
- 记录与类 ... 203
- 带方法的记录 ... 140
- 递归 ... 99, 543
- RefAttribute ... 506
- 引用 ... 544
- 引用计数 ... 311, 369
- 引用参数 ... 103
- 引用类型 ... 443
- 引用计数 ... 171
- 反射 ... 282, 455, 544
- 注册 ... 28, 114, 296
- RegisterClasses ... 306
- RegisterComponents ... 296
- RegisterExpectedMemoryLeak ... 372
- 重新引入 ... 237, 295, 302
- 移除 ... 178, 522
- 重复 ... 34, 90
- 替换 ... 178, 181, 522
- ReportMemoryLeaksOnShutdown ... 372
- GitHub 仓库 ... 3
- ResemblesText ... 182
- ResolveString ... 182
- Result ... 96, 102
- 返回类型 ... 96
- 返回值 ... 101
- 逆向 For ... 87
- 健壮应用程序 ... 377
- Round ... 78
- RTTI ... 282, 284pp., 305, 456, 544
- RTTI 类 ... 462
- Ruby ... 72, 149
- 鲁迪·维尔特胡伊斯 ... 65
- 运行时类型信息 ... 456
- 运行时库 ... 544
- Rvalue ... 50

## S
- SaveToFile ... 523
- 作用域 ... 40
- 作用域枚举 ... 68
- Screen ... 303
- SDK ... 544
- 密封 ... 34
- 密封类 ... 242
- 搜索选项 ... 69
- 搜索路径 ... 40, 545
- Self ... 142, 210p., 287, 303, 328p., 356
- 分号 ... 82
- 发送者 ... 291, 446
- 集合 ... 33, 69
- 集合运算符 ... 70
- SetLength ... 126
- SetMinimumBlockAlignment ... 372
- SetTimer ... 330
- 共享对象 ... 539
- Shl ... 73
- 快捷键 ... 25
- Ctrl+ ... 197
- Ctrl+C ... 25
- Ctrl+D ... 141, 275pp.
- Ctrl+Shift+C ... 275
- Ctrl+Shift+G ... 309
- Ctrl+Shift+L ... 53
- Ctrl+Shift+Up ... 141
- ShortInt ... 185, 192
- ShortString ... 22
- ShowMessage ... 73
- Shr ... 33, 63
- 单例 ... 312, 335
- 单例模式 ... 494
- 单根类层次结构 ... 58, 517
- 大小 ... 403
- SizeOf ... 131
- 切片 ... 505, 522
- SLineBreak ... 55
- SmallInt ... 149, 196
- Smalltalk ... 424
- 智能指针 ... 412
- 排序 ... 3
- 源代码 ... 179
- 分割 ... 174, 471
- 方括号 ... 257, 351, 545
- 栈 ... 99
- 栈溢出 ... 410
- 标准模板库 ... 179
- StartsWith ... 81
- 语句 ... 122
- 静态数组 ... 330
- 静态类方法 ... 114
- Stdcall ... 387
- 史蒂夫·腾登 ... 507
- StoredAttribute ... 515
- 流处理 ... 517
- 流 ... 517
- 严格 ... 35
- 严格私有 ... 207
- 字符串 ... 33, 170
- 字符串连接 ... 172
- 字符串助手 ... 178
- 字符串列表 ... 521
- StringRefCount ... 185
- StrToDateTime ... 76
- StrToFloat ... 78
- 程序结构 ... 36
- 子类化 ... 226
- 子范围 ... 67
- SubString ... 178
- Succ ... 58
- 支持 ... 322
- 开关 ... 202, 237
- 开关 ... 86
- 同步 ... 448
- 语法 ... 24
- 语法高亮 ... 31

## T
- TabControl ... 163
- 目录 ... 7
- 标记 ... 380, 514
- TAggregatedObject ... 318, 505
- TBasicAction ... 511
- TBinaryReader ... 520
- TBinaryWriter ... 520
- TBits ... 510
- TBufferedFileStream ... 518
- TButton ... 339, 373, 411
- TBytesStream ... 518
- TCharacter ... 167
- TCharHelper ... 167
- TClass ... 338
- TCollection ... 510
- TComparer ... 413p
- TComponent ... 295, 302, 312, 519p
- TContainedObject ... 505
- TCustomAttribute ... 472, 506
- TDataModule ... 511
- TDate ... 75
- TDateTime ... 74pp, 79, 206, 504
- TDictionary ... 411, 420
- TDirectory ... 516
- TEdit ... 305, 339
- 模板类 ... 387
- TEncoding ... 188p, 192
- TextFile ... 156
- TFile ... 516
- TFileStream ... 518
- TFilterPredicate ... 516
- TForm ... 245
- TFormatSettings ... 77
- TFunc ... 444
- TGUID ... 345, 504
- THandle ... 504
- Delphi 杂志 ... 300, 326
- THeapStatus ... 504
- Then ... 33
- This ... 143
- 线程同步 ... 448
- 抛出 ... 252
- 时间 ... 74p
- 计时器 ... 77
- TInterfacedObject ... 310pp, 318, 505
- TInterfaceList ... 510
- TList ... 378, 380, 411, 510
- TMemoryManagerEx ... 504
- TMemoryStream ... 518
- TMethod ... 287, 504
- TMonitor ... 504
- To ... 33
- TObject ... 201, 214, 228, 238, 245, 263, 308, 338, 356, 493p
- TObjectDictionary ... 411, 416
- TObjectList ... 381, 410pp, 416
- TObjectQueue ... 411, 416
- TObjectStack ... 411, 416
- ToCharArray ... 178
- ToInteger ... 178
- ToLower ... 61, 168, 179
- 工具调色板 ... 296
- ToString ... 57, 60, 78, 267, 498
- ToUpper ... 61p, 168, 179
- TPath ... 516p
- TPersistent ... 283pp, 353, 510, 512
- TProc ... 443
- TQueue ... 411
- TResourceStream ... 518
- 试用版 ... 3
- Trim ... 179
- TRttiContext ... 460, 463, 466
- TRttiObject ... 462
- TRttiType ... 461
- True ... 60
- True ... 78





- Try....................................35, 252, 258
- TryParse....................................58
- TSingletonImplementation...........312, 424
- TStack....................................411
- TStopWatch................................111
- TStream..................................511, 517
- TStreamReader..........................510
- TStreamWriter..........................519
- TStringBuilder........................177, 522
- TStringList..........................353, 420, 511, 523
- TStringReader........................519
- TStrings............................280, 511, 523
- TStringStream........................518
- TStringWriter........................519
- TTextLineBreakStyle................505
- TTextWriter..........................485
- TThread..............................448, 511
- TTime..................................75
- TUnicodeBreak........................167
- TUnicodeCategory....................167
- Turbo Pascal........................530, 541
- TValue...............................467, 469
- TVarData.............................132, 151
- TVarRec..............................132
- TVirtualMethodInterceptor..........477
- TVisibilityClasses..................458, 504
- Type..................................333
- 类型别名........................347
- 类型转换运算符................243
- 类型兼容性................231
- 类型兼容性规则..........393
- 类型派生....................226
- 类型名称等价.............66
- 类型提升....................148
- 类型变体开放数组参数..131
- 类型转换........................77
- TypeInfo.............................398
- TypeScript...........................195

## U

- UCS4Char...........................63, 161, 167
- UCS4String.........................191
- UInt64.............................55
- Unicode............................27, 49, 61, 158, 163, 188, 545
- Unicode 转换格式....161
- Unit...............................32, 36
- Generics.Collections...............410, 416
- Generics.Defaults..................312, 413, 423
- System.............................56, 75, 151, 156, 493, 503
- System.Actions.....................524
- System.AnsiStrings.................524
- System.Character...................61, 63, 167, 524
- System.Classes.....................367, 510, 519, 524
- System.Consts......................410, 524
- System.ConvUtils...................524
- System.DateUtils...................75, 524
- System.Devices.....................524
- System.Diagnostics.................112, 524
- System.Hash........................524
- System.ImageList...................524
- System.IniFiles....................524
- System.IOUtils.....................69, 516, 525
- System.JSON........................525
- System.Math........................65, 106, 111, 525
- System.Messaging...................525
- System.NetEncoding................525
- System.RegularExpressions..........525
- System.Rtti........................460, 525
- System.StrUtils....................165, 182, 525
- System.SysUtils....................525
- System.SysUtils....................75, 165, 182, 188, 254, 335, 346, 443, 525
- System.Threading...................525
- System.Types.......................525
- System.TypInfo.....................285, 399, 460, 525
- System.Variants....................525
- System.Zip.........................525
- Winapi.Windows.....................117
- 单元名..........................37
- 单元作用域名...................38
- UnitName...........................496
- 未命名类型......................66
- 不安全.............................368
- UnsafeAttribute....................506
- Until..............................34
- UpCase.............................168
- UpperCase..........................27, 179
- 用户定义的数据类型............65
- Uses...............................32, 39, 42
- UTF-16.............................161, 188
- UTF-32.............................161
- UTF-8..............................161, 188, 190

## V

- Var........................................33, 48, 103
- 变量....................................48
- Variant......................................132
- 变体记录..............................136
- Variants.....................................149, 151
- VCL..........................................537, 545
- Virtual.....................................34, 234, 239
- 虚拟类方法.........................328
- 虚拟方法表..........................239
- 虚拟方法...............................545
- 虚拟方法拦截器..................476
- 可见性..................................40, 54
- Visual Basic................................88, 138
- 可视化组件库......................21
- 可视窗体继承.......................245
- VmtInstanceSize...............................382
- VmtSelfPtr..................................382
- VolatileAttribute.............................506
- VType.......................................151

## W

- 弱引用...............................364, 366
- WeakAttribute.................................506
- While.......................................34, 90
- 空白字符.................................28
- WideChar....................................63
- WideString..................................192
- Windows.....................................45, 535, 539, 546
- Windows API.................................117, 119, 240, 330
- With........................................34, 138
- Wm_User.....................................240
- Word........................................55
- Write.......................................35, 272, 518
- 写入器.....................................519

## X

- Xcode.......................................202
- XML 流...............................484
- Xor.........................................73

### -

- ObjAddRef....................................369
- ObjRelease...................................369
- AddRef.......................................311
- Release......................................311

### :

- :=...........................................50

### @

- @@...........................................73

### #

- #...........................................169

### =

- ==..........................................50
- ===.........................................50

## C

- C...........................................159, 169

