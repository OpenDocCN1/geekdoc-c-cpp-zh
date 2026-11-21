# 更高效的 C++：35 个改善程序与设计的新方法 (Addison-Wesley Professional Computing Series)










此页故意留空












For Clancy,
my favorite enemy within.

This page intentionally left blank

## 致谢

大量人士帮助本书得以出版。有人贡献了技术话题的想法，有人协助了图书制作过程，有人则让我在写作期间生活更加有趣。

当一本书的贡献者人数众多时，不列出个人致谢而改用笼统的“本书贡献者众多，无法一一列举”也是常见的做法。我更倾向于效仿 John L. Hennessy 和 David A. Patterson 在《计算机体系结构：量化研究方法》（Morgan Kaufmann，第一版 1990）中所采取的开阔态度。除了激励接下来的详尽致谢外，他们的书还为 90-10 法则提供了硬数据，我在条款 16 中提到了该法则。

### 关于条款

除直接引用外，本书中的所有文字均为我所写。然而，我所讨论的许多想法来自他人。我已尽力记录谁贡献了什么，但我知道我包含了一些我现在无法回忆来源的信息，其中最主要的是许多 Usenet 新闻组 comp.lang.c++ 和 comp.std.c++ 的发帖者。

C++ 社区中的许多想法是由许多人独立开发的。在接下来的内容中，我只注明我接触特定想法的地方，而不一定是这些想法的起源地。

Brian Kernighan 建议使用宏来近似我在第 2 条款中描述的新 C++ 强制类型转换运算符的语法。

在第 3 条款中，我关于通过基类指针删除派生类对象数组的警告，基于 Dan Saks 的“陷阱”演讲材料，他在多次会议和贸易展览会上发表过该演讲。

在第 5 条款中，防止单参数构造函数不必要应用的代理类技术，基于 Andrew Koenig 在 1994 年 1 月 C++ Report 专栏中的材料。

James Kanze 在 comp.lang.c++ 上发帖，介绍了通过相应的前缀函数实现后缀自增和自减运算符的方法：我在第 6 条款中使用了他的技术。

David Cok 在给我关于《Effective C++》中所涵盖材料的来信时，提请我注意 operator new 与 new 运算符之间的区别，这是第 8 条款的关键。即使读完他的信后，我仍未真正理解这一区别，但如果没有他最初的提醒，我可能至今仍不明白。

使用析构函数防止资源泄漏的概念（在第 9 条款中使用）来自 Margaret A. Ellis 和 Bjarne Stroustrup 的《C++ 注释参考手册》第 15.3 节（参见第 285 页）。在那里，该技术被称为“资源获取即初始化”。Tom Cargill 建议我将该方法的重点从资源获取转移到资源释放。

我在第 11 条款中的部分讨论受到 Taligent 的《程序设计指南》（Addison-Wesley，1994）第 4 章材料的启发。

我在第 18 条款中对 DynArray 类过度急切内存分配的描述，基于 Tom Cargill 在 1992 年 6 月 C++ Report 上发表的文章“动态向量比看起来更难”。一个更复杂的动态数组类设计可以在 Cargill 于 1994 年 1 月 C++ Report 中的后续专栏中找到。

第 21 条款受到 Brian Kernighan 在 1991 年 USENIX C++ 会议上发表的论文“从 AWK 到 C++ 的转换器”的启发。他使用重载运算器（多达六十七个！）来处理混合类型算术运算，尽管旨在解决与我在第 21 条款中探讨的问题无关的问题，但这引导我考虑多重重载作为解决临时对象创建问题的方案。

在第 26 条款中，我设计的用于计数对象的模板类，基于 Jamshid Afshar 在 comp.lang.c++ 上的发帖。

用于跟踪 operator new 指针的混入类的想法（参见第 27 条款）基于 Don Box 的建议。Steve Clamage 通过解释如何使用 dynamic_cast 找到对象内存的起始位置，使该想法变得实用。

第 28 条款中关于智能指针的讨论部分基于 Steven Buroff 和 Rob Murray 在 1993 年 10 月 C++ Report 中的 C++ Oracle 专栏；Daniel R. Edelson 的经典论文“智能指针：它们很聪明，但它们不是指针”，收录于 1992 年 USENIX C++ 会议论文集；Bjarne Stroustrup 的《C++ 的设计与演化》第 15.9.1 节（参见第 285 页）；Gregory Colvin 在 C/C++ Solutions '95 上的“C++ 内存管理”课堂笔记；以及 Cay Horstmann 在 1993 年 3-4 月 C++ Report 期号中的专栏。不过，部分材料是我自己开发的。真的。

在第 29 条款中，使用基类存储引用计数并使用智能指针操纵这些计数的方法，基于 Rob Murray 在其《C++ 策略与战术》中分别在第 6.3.2 节和第 7.4.2 节对相同主题的讨论（参见第 286 页）。为现有类添加引用计数的设计遵循 Cay Horstmann 在 1993 年 3-4 月 C++ Report 专栏中提出的设计。

在第 30 条款中，我对左值上下文的讨论基于 Dan Saks 在 1993 年 1 月 C User's Journal（现为 C/C++ Users Journal）专栏中的评论。通过代理调用时不可用非代理成员函数的观察，来自 Cay Horstmann 的一篇未发表论文。

使用运行时类型信息构建类似 vtbl 的函数指针数组（在第 31 条款中）基于 Bjarne Stroustrup 在 comp.lang.c++ 上的发帖以及其《C++ 的设计与演化》第 13.8.1 节中提出的想法（参见第 285 页）。

第 33 条款中的材料基于我 1994 年和 1995 年在 C++ Report 上的几篇专栏。那些专栏反过来包含了我从 Klaus Kreft 处收到的关于如何使用 dynamic_cast 实现检测错误类型参数的虚拟 operator= 的评论。

第 34 条款中的大部分材料受到 Steve Clamage 在 1992 年 5 月 C++ Report 上发表的文章“将 C++ 与其他语言链接”的启发。在同一条款中，我对 strdup 等函数引起的问题的处理，受到一位匿名评审员的启发。

### 关于本书

审阅书稿草稿是艰苦——且至关重要——的工作。我很感激有这么多人愿意投入时间和精力帮助我。我特别感谢 Jill Huchital、Tim Johnson、Brian Kernighan、Eric Nagler 和 Chris Van Wyk，因为他们读过本书（或其大部分内容）不止一次。除了这些“自讨苦吃”的人之外，完整的书稿草稿还由 Katrin Avery、Don Box、Steve Burkett、Tom Cargill、Tony Davis、Carolyn Duby、Bruce Eckel、Read Fleming、Cay Horstmann、James Kanze、Russ Paielli、Steve Rosenthal、Robin Rowe、Dan Saks、Chris Sells、Webb Stacy、Dave Swift、Steve Vinoski 和 Fred Wild 阅读。部分草稿由 Bob Beauchaine、Gerd Hoeren、


Jeff Jackson，和 Nancy L. Urbano。这些审稿人中的每一位都提出了意见，极大地提高了你在此处找到的材料的准确性、实用性和呈现效果。

本书出版后，我收到了许多人的更正和建议：Luis Kida, John Potter, Tim Uttormark, Mike Fulverson, Dan Saks, Wolfgang Glunz, Clovis Tondo, Michael Lofus, Liz Hanks, Wil Evers, Stefan Kuhlins, Jim McCracken, Alan Duchan, John Jacobson, Ramesh Nagabushman, Ed Willink, Kirk Swenson, Jack Reeves, Doug Schmidt, Tim Buchowski, Paul Chisholm, Andrew Klein, Eric Nagler, Jeffrey Smith, Sam Bent, Oleg Shteynuk, Anton Doblmaier, Ulf Michaelis, Sekhar Mudduana, Michael Baker, Yechiel Kimchi, David Papurt, Ian Haggard, Robert Schwartz, David Halprin, Graham Mark, David Barrett, Damian Kanarek, Ron Coutts, Lance Whitesel, Jon Lachelt, Cheryl Ferguson, Munir Mahmoud, Klaus-Georg Adams, David Goh, Chris Morley, Rainer Baumschlager, Christopher Tavares, Brian Kernighan, Charles Green, Mark Rodgers, Bobby Schmidt, Sivaraman Krishnan J., Eric Anderson, Phil Brabbin, Felix Kluzniak, Evan McLean, Kurt Miller, Niels Dekker, Balog Pal, Dean Stanton, William Mattison, Chulsu Park, Pankaj Datta, John Newell, Ant Taggu, Christopher Creutzi, Chris Wineinger, Alexander Bogdanchikov, Michael Tegtmeyer, Aharon Robbins, Davide Gennaro, Adrian Spermezan, Matthias Hofmann, Chang Chen, John Wismar, Mark Symonds, Thomas Kim, Ita Ryan, Rice Yeh, Colas Schretter, and Johannes Laire。他们的建议使我能够在更新的印刷本（如本册）中改进 More Effective C++，我非常感谢他们的帮助。

在准备本书期间，我遇到了关于新兴 C++ ISO/ANSI 标准的许多问题，感谢 Steve Clamage 和 Dan Saks 花时间回复我源源不断的电子邮件询问。

John Max Skaller 和 Steve Rumbsby 合谋为我弄到了草案版 ANSI C++ 标准的 HTML，在该标准广泛可用之前就已入手。Vivien Neu 指引我使用 Netscape WWW 浏览器作为 (16 位) Microsoft Windows 下的独立 HTML 查看器，我深深感谢 Netscape Communications 的人员，他们将这个出色的查看器免费提供在如此可怜的操作系统上。

Bryan Hobbs 和 Hachemi Zenad 慷慨安排为我弄到一份 MetaWare C++ 编译器的内部工程版本副本，以便我能使用该语言的最新特性来检查本书中的代码。Cay Horstmann 帮助我在非常陌生的 DOS 和 DOS 扩展器世界中让编译器运行起来。Borland 提供了一份其最先进编译器的测试版副本，Eric Nagler 和 Chris Sells 在我无法接触到的编译器上为我测试代码提供了宝贵帮助。

## 致谢

没有 Addison-Wesley 企业与专业出版部门的员工，就不会有这本书，我欠 Kim Dawley, Lana Langlois, Simone Payment, Marty Rabinowitz, Pradeepa Siva, John Wait 以及其余员工的人情，感谢他们在制作这部作品过程中的鼓励、耐心和帮助。

Chris Guzikowski 帮助起草了本书的封底文案，Tim Johnson 从他对低温物理的研究中抽出时间，对该文本的后续版本提出了批评意见。

Tom Cargill 谨慎地同意将他关于异常的 C++ Report 文章（参见第 287 页）在 Addison-Wesley 的互联网站点上提供。

## 那些人

Kathy Reed 负责让我入门编程；她肯定不该不得不忍受像我这样的孩子。在我没有业绩记录时，Donald French 相信我有能力开发和展示 C++ 教学材料。他还把我介绍给 John Wait，我在 Addison-Wesley 的编辑，我对此将永远心怀感激。Beaver Ridge 的三人组——Jayni Besaw, Lorri Fields, 和 Beth McKee——在我写书期间的休息时间提供了无数乐趣。

我的妻子 Nancy L. Urbano，在我写书期间、继续写书期间、一直写书期间，忍受了我、忍受了我、又忍受了我。她听我说过多少次，等书写完我们就去做某事？现在书写完了，我们会去做那些事。她让我惊叹。我爱她。

最后，我必须感谢我们的小狗 Persephone，她的存在永远改变了我们的世界。没有她，这本书本会更早完成，睡眠不足也更少，但也会少得多的喜剧效果。

本页故意留空

## 简介

对 C++ 程序员来说，这是令人兴奋的日子。C++ 商用不足十年，却已成为几乎所有主要计算平台上系统编程的首选语言。面对具有挑战性的编程问题，越来越多的公司和个人开始采用该语言，而不使用 C++ 的人面临的问题通常是*何时*开始，而不是*是否*开始。C++ 标准化已完成，随附库的广度和范围——该库既远超又涵盖了 C 的库——使得可以编写丰富、复杂的程序，而无需牺牲可移植性或从头实现常见算法和数据结构。C++ 编译器不断涌现，它们提供的功能不断扩展，生成的代码质量不断提高。C++ 开发的工具和环境变得越来越丰富、强大和可靠。商业库在许多应用领域几乎消除了编写代码的必要性。

随着语言的成熟和我们对它的经验增加，我们对它的信息需求也发生了变化。1990 年，人们想知道*什么*是 C++。到 1992 年，他们想知道*如何*让它运行。现在，C++ 程序员提出更高层次的问题：我如何设计软件，使其能够适应未来的需求？我如何在不牺牲正确性或使其更难使用的前提下提高代码效率？我如何实现语言不直接支持的复杂功能？

在本书中，我回答了这些问题以及许多类似的问题。

本书展示了如何设计和实现*更有效*的 C++ 软件：更有可能正确运行；在面对异常时更健壮；更高效；更可移植；更好地利用语言特性；更优雅地适应变化；在混合语言环境中工作得更好；更容易正确使用；更难被错误使用。简而言之，就是*更好*的软件。

本书内容分为 35 条条目（Items）。每条条目总结了 C++ 编程社区在特定主题上积累的智慧。大多数条目以准则的形式呈现，每条准则的说明都描述了该准则存在的原因、不遵循它会发生什么，以及在什么情况下违反它可能仍然合理。

条目分为几个类别。有些涉及特定的语言特性，尤其是你可能经验不足的较新特性。例如，条目 9 到 15 专门讨论异常。其他条目解释如何组合语言特性以实现更高层次的目标。例如，条目 25 到 31 描述了如何限制对象的数量或位置，如何创建对多个对象类型表现为“虚拟”的函数，如何创建“智能指针”等等。还有其他条目涉及更广泛的主题；条目 16 到 24 侧重于效率。无论某条条目的主题是什么，每条都采取不拐弯抹角的方法来探讨该主题。在 More Effective C++ 中，你将学习如何更有效地使用 C++。大多数 C++ 教材的主体部分——对语言特性的描述——在本书中仅是背景信息。

这种方法的一个含义是，你在阅读本书之前应该熟悉 C++。我默认你理解类、保护级别、虚函数和非虚函数等，并假设你了解模板和异常背后的概念。同时，我并不期望你是语言专家，因此在探讨 C++ 较为冷门的角落时，我始终会解释发生了什么。

## More Effective C++ 中的 C++

本书中描述的 C++ 是 1998 年 C++ 国际标准所规定的语言。这意味着我可能会使用你的编译器尚未支持的一些特性。别担心。我假设你拥有的唯一“新”特性是模板，而模板现在几乎普遍可用。我也使用异常，但这种使用主要局限于条目 9 到 15，这些条目专门讨论异常。如果你没有提供异常支持的编译器，也没关系。这不会影响你利用本书其他部分内容的能力。此外，即使你不支持异常，也应该阅读条目 9 到 15，因为这些条目探讨的是你无论如何都需要理解的问题。

我认识到，仅仅因为标准化委员会批准了某个特性或认可了一种做法，并不能保证该特性存在于当前编译器中，或该做法适用于现有



环境。当理论（委员会所说的）与实践（实际有效的）之间出现差异时，我会两者都讨论，尽管我的偏向是行之有效的事物。因为我讨论了两者，这本书将在你的编译器逐步符合标准时帮助你。它将向你展示如何使用现有结构来近似编译器尚未支持的语言特性，并在你决定将变通方法转换为新支持的特性时指导你。

请注意，我提到的是你们的编译器——复数。不同的编译器对标准实现了不同的近似，因此我鼓励你在至少两个编译器下开发代码。这样做将帮助你避免无意中依赖某个供应商的专有语言扩展或其对标准的误解。它还能帮助你远离编译器技术的前沿；例如，仅由一个供应商支持的新特性。此类特性通常实现不佳（有缺陷或运行缓慢——常常两者兼有），并且在推出之初，C++社区缺乏经验来指导你正确使用它们。开拓先河可能令人兴奋，但当你的目标是生产可靠代码时，通常最好让其他人先试水，再跳入其中。

本书中有两个结构你可能不熟悉。两者都是相对较新的语言扩展。有些编译器支持它们，但如果你的编译器不支持，你可以轻松使用现有特性来近似它们。

第一个结构是bool类型，其值为关键字true和false。如果你的编译器尚未实现bool，有两种近似方法。一种是使用全局枚举：

```
enum bool { false, true };
```

这允许你根据函数接受bool还是int来重载函数，但其缺点是内置比较运算符（即==、!=、<、>等）仍然返回int。因此，如下代码将无法按预期行为：

```
void f(int);
void f(bool);
int x, y;
...
f( x < y );       // calls f(int), but it
                  // should call f(bool)
```

因此，枚举近似可能导致代码在提交给真正支持bool的编译器时行为发生变化。

另一种方法是为`bool`使用typedef，为`true`和`false`使用常量对象：

```
typedef int bool;
const bool false = 0;
const bool true = 1;
```

这与C和C++的传统语义兼容，使用此近似的程序在移植到支持`bool`的编译器时行为不会改变。缺点是你在重载函数时无法区分`bool`和`int`。两种近似都是合理的。选择最适合你情况的一种。

第二个新结构实际上是四个结构，即强制转换形式`static_cast`、`const_cast`、`dynamic_cast`和`reinterpret_cast`。如果你不熟悉这些强制转换，你会想转到第2条详细阅读它们。它们不仅比所替代的C风格强制转换做得更多，而且做得更好。在本书中，每当需要执行强制转换时，我都会使用这些新的强制转换形式。

C++不仅仅是语言本身。还有标准库。在可能的情况下，我使用标准`string`类型，而不是使用原始`char*`指针，我也鼓励你这样做。`string`对象的操作难度不比基于`char*`的字符串大，而且它们能让你摆脱大部分内存管理顾虑。此外，如果抛出异常，`string`对象不太容易发生内存泄漏（参见第9条和第10条）。一个实现良好的`string`类型在与其`char*`等价物的效率竞赛中可以不落下风，甚至可能表现更好。（要了解这可能如何实现，参见第29条。）如果你无法获得标准`string`类型的实现，你几乎肯定可以获得某个类似`string`的类。使用它。几乎任何东西都比原始`char*`好。

我尽可能使用标准库中的数据结构。这些数据结构来自标准模板库（即“STL”——参见第35条）。STL包括位集、向量、列表、队列、栈、映射、集合等等，你应该优先使用这些标准化的数据结构，而不是你可能会想要编写的临时等价物。你的编译器可能没有捆绑STL，但不要让这阻止你使用它。多亏了硅谷图形公司，你可以从SGI STL网站下载一个可与许多编译器配合使用的免费副本：`http://www.sgi.com/tech/stl/`。

如果你目前使用一个算法和数据结构库并且对其满意，就没有必要仅仅因为它是“标准”的而转向STL。但是，如果你在使用STL组件和从头编写自己的代码之间有选择，你应该倾向于使用STL。还记得代码复用吗？STL（以及标准库的其余部分）有大量非常值得复用的代码。

## 约定和术语

在本书中，每当我提到继承时，我指的是公有继承。如果我不是指公有继承，我会明确说明。在绘制继承层次结构时，我通过从派生类指向基类的箭头来描绘基类-派生类关系。例如，这是第31条中的一个层次结构：

![](img/cf6caacae3d358edd9446ba5c4af14fa_21_0.png)

这种表示法与我用于《Effective C++》第一版（但不是第二版）的惯例相反。我现在确信大多数C++实践者绘制从派生类到基类的继承箭头，我很乐意遵循这一惯例。在这样的图表中，抽象类（例如，GameObject）被阴影覆盖，而具体类（例如，SpaceShip）没有阴影。

继承产生具有两种不同类型的指针和引用，即静态类型和动态类型。指针或引用的静态类型是其声明类型。动态类型由它实际引用的对象的类型决定。基于上述类，这里有一些示例：

```
GameObject *pgo = new SpaceShip;    // static type of pgo is
                                        // GameObject*, dynamic
                                        // type is SpaceShip*

Asteroid *pa = new Asteroid;        // static type of pa is
                                    // Asteroid*. So is its
                                    // dynamic type

pgo = pa;                           // static type of pgo is
                                    // still (and always)
                                    // GameObject*. Its
                                    // dynamic type is now
                                    // Asteroid*
```

```
GameObject& rgo = *pa;       // static type of rgo is
                       // GameObject, dynamic
                       // type is Asteroid
```

这些示例还展示了我喜欢的命名约定。pgo是指向GameObject的指针；pa是指向Asteroid的指针；rgo是指向GameObject的引用。我经常以这种方式连接指针和引用名称。

我最喜欢的两个参数名是lhs和rhs，分别是“左侧”和“右侧”的缩写。要理解这些名称背后的理由，请考虑一个表示有理数的类：

```
class Rational { ... };
```

如果我想要一个函数来比较一对Rational对象，我会这样声明它：

```
bool operator==(const Rational& lhs, const Rational& rhs);
```

这将让我编写这样的代码：

```
Rational r1, r2;
...
if (r1 == r2) ...
```

在调用operator==时，r1出现在“==”的左侧并绑定到lhs，而r2出现在“==”的右侧并绑定到rhs。

我使用的其他缩写包括ctor表示“构造函数”，dtor表示“析构函数”，以及RTTI表示C++对运行时类型识别的支持（其中dynamic_cast是最常用的组件）。

当你分配内存却未能释放它时，你就有了内存泄漏。内存泄漏在C和C++中都会发生，但在C++中，内存泄漏泄漏的不仅仅是内存。这是因为C++在创建对象时会自动调用构造函数，而构造函数本身可能会分配资源。例如，考虑这段代码：

```
class Widget { ... };       // some class - it doesn't
                       // matter what it is
Widget *pw = new Widget;    // dynamically allocate a
                       // Widget object
...                         // assume pw is never
                       // deleted
```

这段代码会泄漏内存，因为pw指向的Widget永远不会被删除。但是，如果Widget构造函数分配了额外的re-



当 `Widget` 销毁时应释放的资源（例如文件描述符、信号量、窗口句柄、数据库锁等），这些资源和内存一样，肯定会丢失。为强调 C++ 中的内存泄漏常常也会泄漏其他资源，我在本书中通常谈论资源泄漏，而非内存泄漏。

你在这本书中不会看到很多内联函数。这并非因为我不喜欢内联。恰恰相反，我相信内联函数是 C++ 的一项重要特性。然而，判断一个函数是否应当内联的标准可能复杂、微妙且依赖于平台。因此，除非我想阐述关于内联的某个观点，否则我会避免使用内联。当你在 More Effective C++ 中看到一个非内联函数时，这并不意味着我认为将该函数声明为 `inline` 是个坏主意，而只是意味着内联该函数的决定与我在此处所考察的材料无关。

标准化委员会已弃用少数 C++ 特性。此类特性计划最终从语言中移除，因为已添加了更新的特性，它们能完成弃用特性所做的工作，并且做得更好。在本书中，我会指出弃用的构造，并说明替代它们的特性。你应尽量避免使用弃用特性，但无需对其使用过分担忧。出于为用户保持向后兼容性的考虑，编译器厂商可能会在多年内继续支持弃用特性。

客户端是指使用你编写代码的某人（通常是程序员）或某物（通常是类或函数）。例如，如果你编写一个 Date 类（用于表示生日、截止日期、第二次降临发生的时间等），任何使用该类的人都是你的客户端。此外，任何使用 Date 类的代码片段也是你的客户端。客户端很重要。事实上，客户端才是关键！如果没有人使用你编写的软件，那为什么还要编写它？你会发现，我非常关注如何让客户端更容易使用，即使这往往会让你的工作变得更困难，因为优秀的软件是“以客户端为中心”的——它围绕客户端展开。如果你觉得这过于不计回报，不妨从自身利益的角度来看待。你会使用自己编写的类或函数吗？如果会，那你就是你自己的客户端，因此让客户端普遍更容易使用，也会让你更容易使用。

在讨论类或函数模板及其生成的类或函数时，我保留对模板与其实例化之间差异表述不严谨的权利。例如，如果 Array 是一个接受类型参数 T 的类模板，我可能会将模板的某个特定实例化称为 Array，尽管 Array<T> 才是类的真实名称。同样，如果 swap 是一个接受类型参数 T 的函数模板，我可能会将实例化称为 swap，而不是 swap<T>。在可能产生歧义的情况下，我会在引用模板实例化时包含模板参数。

## 报告错误、提出建议、获取图书更新

我已尽力使本书尽可能准确、易读且实用，但我知道仍有改进空间。如果你发现任何类型的错误——技术性、语法性、排版性或其他——请告知我。我会尝试在未来的印刷版本中纠正错误，如果你是第一个报告该错误的人，我很乐意将你的名字添加到本书的致谢中。如果你有其他改进建议，我也欢迎。

我继续收集关于有效 C++ 编程的准则。如果你有新准则的想法，我很乐意与你分享。请将你的准则、评论、批评和错误报告发送至：

Scott Meyers
c/o Editor-in-Chief, Corporate and Professional Publishing
Addison-Wesley Publishing Company
1 Jacob Way
Reading, MA 01867
U.S.A.

或者，你也可以发送电子邮件至 mec++@aristeia.com。

我维护了一份自本书首次印刷以来的更改列表，包括错误修正、澄清和技术更新。该列表连同其他与图书相关的信息，可从 Addison-Wesley 的 World Wide Web URL http://www.awl.com/cp/mec++.html 获取。如果你想获取本书更改列表的副本，但无法上网，请向上述地址之一发送请求，我会确保将列表发送给你。

如果你希望在本书有更改时收到通知，请考虑加入我的邮件列表。详情请参阅 http://www.aristeia.com/MailingList/index.html。

废话不多说。开始正题！

## 基础

啊，基础。指针、引用、强制类型转换、数组、构造函数——再基础不过了。除了最简单的 C++ 程序外，几乎所有程序都会使用这些特性中的大部分，而许多程序会全部使用。

尽管我们对语言的这些部分很熟悉，但有时它们仍会让我们感到惊讶。这对于从 C 过渡到 C++ 的程序员尤其如此，因为引用、动态强制类型转换、默认构造函数以及其他非 C 特性背后的概念通常有些模糊。

本章描述了指针与引用的区别，并提供了何时使用各自的指导。它介绍了用于强制类型转换的新 C++ 语法，并解释了为什么新的强制类型转换优于它们所取代的 C 风格强制类型转换。它考察了数组的 C 表示法和多态的 C++ 表示法，并描述了为什么将两者混合是一个永远不会流行的主意。最后，它探讨了默认构造函数的优缺点，并提出了绕过语言限制的方法，这些限制会在没有必要时鼓励你拥有一个默认构造函数。

通过遵循后续条目中的建议，你将朝着一个值得追求的目标迈进：生产出清晰且正确地表达你设计意图的软件。

### 条目 1：区分指针和引用。

指针和引用看起来差异足够大（指针使用 "*" 和 "->" 运算符，引用使用 "."），但它们似乎做着类似的事情。指针和引用都允许你间接地引用其他对象。那么，你如何决定何时使用其中一个而不使用另一个呢？

首先，要认识到不存在空引用。引用必须始终引用某个对象。因此，如果你有一个变量，其目的是引用另一个对象，但可能不存在可引用的对象，那么你应该将该变量设为指针，因为这样你可以将其设为 null。另一方面，如果变量必须始终引用一个对象，即你的设计不允许变量为 null，那么你可能应该将该变量设为引用。

> “但等等，”你会想，“这种阴险的做法呢？”

```
char *pc = 0;     // set pointer to null
char& rc = *pc;   // make reference refer to
                  // dereferenced null pointer
```

嗯，这纯粹是邪恶的。结果是未定义的（编译器可以生成任何它们喜欢的输出），编写此类代码的人应该被摒弃，直到他们同意停止这种行为。如果你在软件中不得不担心这类事情，那你最好完全避免使用引用。要么如此，要么找到更好的程序员一起工作。今后我们将忽略引用可能为“null”的可能性。

因为引用必须引用一个对象，C++ 要求引用必须初始化：

```
string& rs;       // error! References must
                  // be initialized
string s("xyzzy");
string& rs = s;   // okay, rs refers to s
```

指针不受此类限制：

```
string *ps;       // uninitialized pointer:
                  // valid but risky
```

不存在空引用这一事实意味着，使用引用可能比使用指针更高效。这是因为在使用引用之前，无需测试其有效性：

```
void printDouble(const double& rd)
{
    cout << rd;   // no need to test rd; it
                  // must refer to a double
}
```

另一方面，指针通常应针对 null 进行测试：

```
void printDouble(const double *pd)
{
    if (pd) {     // check for null pointer
        cout << *pd;
    }
}





指针与引用之间的另一个重要区别在于，指针可以被重新赋值以指向不同的对象。然而，引用始终指向其初始化时所绑定的对象：

```
string s1("Nancy");
string s2("Clancy");
string& rs = s1;      // rs refers to s1
string *ps = &s1;     // ps points to s1
rs = s2;              // rs still refers to s1,
                      // but s1's value is now
                      // "Clancy"
ps = &s2;             // ps now points to s2;
                      // s1 is unchanged
```

一般而言，当你需要考虑可能没有对象可引用的情况（此时可以将指针设为null），或者需要在不同时间引用不同的事物（此时需要能够改变指针指向的位置）时，应使用指针。当你知道总会有对象可引用，并且知道一旦引用该对象后就永远不想引用其他任何东西时，应使用引用。

还有一种情况应该使用引用，即在实现某些运算符时。最常见的例子是operator[]。该运算符通常需要返回一个可以作为赋值目标的东西：

```
vector<int> v(10);    // create an int vector of size 10;
                      // vector is a template in the
                      // standard C++ library (see Item 35)
v[5] = 10;            // the target of this assignment is
                      // the return value of operator[]
```

如果operator[]返回一个指针，那么最后一条语句就必须这样写：

```
*v[5] = 10;
```

但这会让v看起来像是一个指针向量，而实际上并非如此。因此，你几乎总是希望operator[]返回一个引用。（关于这条规则的一个有趣例外，请参见第30条。）

因此，当你知道有对象可引用，并且永远不想引用其他任何东西时，引用是首选特性。在实现那些语法要求使得使用指针不合适的运算符时，引用也很合适。在所有其他情况下，请坚持使用指针。

### 第2条：优先使用C++风格的强制类型转换。

来看看这个卑微的强制类型转换。它几乎和goto一样是编程界的过街老鼠，但尽管如此，它依然存在，因为在万不得已、迫不得已的时候，强制类型转换可能是必要的。在万不得已、迫不得已的时候，强制类型转换尤其必要。

尽管如此，C风格的强制类型转换并不完美。首先，它们是相当粗糙的家伙，允许你把几乎任何类型转换成几乎任何其他类型。能够更精确地指定每个强制类型转换的目的将是件好事。例如，将指向常量对象的指针转换为指向非常量对象的指针（即仅更改对象const属性的转换）与将指向基类对象的指针转换为指向派生类对象的指针（即完全更改对象类型的转换）之间存在巨大差异。传统的C风格强制类型转换不做此类区分。（这并不令人惊讶。C风格强制类型转换是为C设计的，而不是为C++。）

强制类型转换的第二个问题是它们难以查找。从语法上讲，强制类型转换只不过是一对圆括号和一个标识符，而圆括号和标识符在C++中到处都有。这使得即使是回答最基本的强制类型转换相关问题（例如，“这个程序中是否使用了任何强制类型转换？”）也变得困难。这是因为人类读者很可能忽略强制类型转换，而grep之类的工具无法将它们与语法相似的非强制类型转换结构区分开来。

C++通过引入四个新的强制类型转换运算符（static_cast、const_cast、dynamic_cast和reinterpret_cast）来弥补C风格强制类型转换的不足。对于大多数目的，你只需要知道这些运算符：你习惯这样写的内容，

```
(type) expression
```

现在通常应该这样写：

```
static_cast<type>(expression)
```

例如，假设你想将int转换为double，以强制涉及int的表达式产生浮点值。使用C风格强制类型转换，你可以这样做：

```
int firstNumber, secondNumber;
...
double result = ((double)firstNumber)/secondNumber;
```

使用新的强制类型转换，你应该这样写：

```
double result = static_cast<double>(firstNumber)/secondNumber;
```

现在有一个对人类和程序都容易看到的强制类型转换了。

static_cast基本上与通用的C风格强制类型转换具有相同的能力和含义。它也有相同的限制。例如，你不能使用static_cast将struct转换为int或将double转换为指针，这与使用C风格强制类型转换一样不可行。此外，static_cast无法从表达式中移除const属性，因为另一个新的强制类型转换const_cast正是专门为此设计的。

其他新的C++强制类型转换用于更受限的目的。const_cast用于移除表达式的const或volatile属性。通过使用const_cast，你强调（对人类和编译器而言）你希望通过强制类型转换更改的唯一事物是某物的const或volatile属性。编译器会强制执行此含义。如果你尝试将const_cast用于修改表达式的const或volatile属性以外的任何事情，你的强制类型转换将被拒绝。以下是一些示例：

```
class Widget { ... };
class SpecialWidget: public Widget { ... };
void update(SpecialWidget *psw);
SpecialWidget sw;
const SpecialWidget& csw = sw; // sw is a non-const object,
                               // but csw is a reference to
                               // it as a const object
update(&csw); // error! can't pass a const
              // SpecialWidget* to a function
              // taking a SpecialWidget*
update(const_cast<SpecialWidget*>(&csw));
// fine, the constness of &csw is
// explicitly cast away (and
// csw – and sw – may now be
// changed inside update)
update((SpecialWidget*)&csw);
// same as above, but using a
// harder-to-recognize C-style cast
Widget *pw = new SpecialWidget;
update(pw); // error! pw's type is Widget*, but
            // update takes a SpecialWidget*
update(const_cast<SpecialWidget*>(pw));
// error! const_cast can be used only
// to affect constness or volatileness,
// never to cast down the inheritance
// hierarchy
```

const_cast最常见的用途是移除对象的const属性。

第二种专用的强制类型转换是dynamic_cast，用于在继承层次结构中执行安全的向下或横向强制类型转换。也就是说，你使用dynamic_cast将指向基类对象的指针或引用转换为指向派生类或同级基类对象的指针或引用，以便你可以确定转换是否成功。失败的转换通过空指针（转换指针时）或异常（转换引用时）来指示：

```cpp
Widget *pw;
...
update(dynamic_cast<SpecialWidget*>(pw));
     // fine, passes to update a pointer
     // to the SpecialWidget pw points to
     // if pw really points to one,
     // otherwise passes the null pointer
```

```cpp
void updateViaRef(SpecialWidget& rsw);
updateViaRef(dynamic_cast<SpecialWidget&>(*pw));
     // fine, passes to updateViaRef the
     // SpecialWidget pw points to if pw
     // really points to one, otherwise
     // throws an exception
```

dynamic_cast仅限于帮助你在继承层次结构中导航。它们不能应用于缺乏虚函数的类型（另请参见第24条），也不能移除const属性：

```cpp
int firstNumber, secondNumber;
...
double result = dynamic_cast<double>(firstNumber)/secondNumber;
     // error! int has no virtual functions
```

```cpp
const SpecialWidget sw;
...
update(dynamic_cast<SpecialWidget*>(&sw));
     // error! dynamic_cast can't cast
     // away constness
```

如果你想对不涉及继承的类型执行强制类型转换，你可能需要static_cast。要移除const属性，你总是需要const_cast。

四种新强制类型转换形式中的最后一种是reinterpret_cast。该运算符用于执行结果几乎总是由实现定义的类型转换。因此，reinterpret_cast很少可移植。





`reinterpret_cast` 最常见的用途是在函数指针类型之间进行强制转换。例如，假设你有一个指向特定类型函数的指针数组：

```cpp
typedef void (*FuncPtr)();    // a FuncPtr is a pointer
                                      // to a function taking no
                                      // args and returning void
FuncPtr funcPtrArray[10];     // funcPtrArray is an array
                                      // of 10 FuncPtrs
```

让我们假设你（出于某种难以理解的原因）希望将以下函数的指针放入 funcPtrArray 中：

```cpp
int doSomething();
```

如果不进行强制转换，你无法实现想要的操作，因为 doSomething 的类型不适用于 funcPtrArray。funcPtrArray 中的函数返回 void，而 doSomething 返回 int：

```cpp
funcPtrArray[0] = &doSomething;   // error! type mismatch
```

reinterpret_cast 允许你强迫编译器按你的方式看待事物：

```cpp
funcPtrArray[0] =      // this compiles
    reinterpret_cast<FuncPtr>(&doSomething);
```

对函数指针进行强制转换不可移植（C++ 不保证所有函数指针的表示方式相同），并且在某些情况下，此类转换会产生错误结果（参见条款 31），因此除非你走投无路、万不得已，否则应避免对函数指针进行强制转换。一把锋利的刀。一把非常锋利的刀。

如果你的编译器不支持新的强制转换形式，可以使用传统强制转换来替代 static_cast、const_cast 和 reinterpret_cast。此外，你可以使用宏来模拟新语法：

```cpp
#define static_cast(TYPE, EXPR)     ((TYPE)(EXPR))
#define const_cast(TYPE, EXPR)      ((TYPE)(EXPR))
#define reinterpret_cast(TYPE, EXPR) ((TYPE)(EXPR))
```

你可以这样使用这些近似宏：

```cpp
double result = static_cast(double, firstNumber)/secondNumber;
update(const_cast(SpecialWidget*, &sw));
funcPtrArray[0] = reinterpret_cast(FuncPtr, &doSomething);
```

当然，这些近似宏不如真正的强制转换安全，但当你的编译器支持新的强制转换时，它们会简化升级代码的过程。

没有简单的方法来模拟 dynamic_cast 的行为，但许多库提供函数来为你执行安全的基于继承的强制转换。如果你没有此类函数且必须执行这种类型的强制转换，也可以回退到 C 风格强制转换，但那样你就失去了判断强制转换是否失败的能力。不言而喻，你可以定义一个宏来模仿 dynamic_cast，就像你可以为其他强制转换所做的那样：

```cpp
#define dynamic_cast(TYPE, EXPR) ((TYPE) (EXPR))
```

请记住，这个近似宏并未执行真正的 dynamic_cast；无法判断强制转换是否失败。

我知道，我知道，新的强制转换丑陋且难以输入。如果你觉得它们太难看，不妨安慰自己：C 风格强制转换仍然有效。然而，新的强制转换在美观上所欠缺的，在意义的精确性和易于识别性上得到了弥补。使用新的强制转换的程序更易于解析（无论是对人类还是工具），并且它们允许编译器诊断那些否则将无法被发现的强制转换错误。这些都是放弃 C 风格强制转换的有力论据，可能还有一个第三个理由：也许让强制转换变得丑陋且难以输入是一件好事。

### 条款 3：绝不要以多态方式处理数组。

继承最重要的特性之一是，你可以通过基类对象的指针和引用来操作派生类对象。这种指针和引用被认为具有多态行为——仿佛它们拥有多种类型。C++ 还允许你通过基类指针和引用来操作派生类对象的数组。但这根本不是什么特性，因为它几乎从不会按你想要的方式工作。

例如，假设你有一个名为 BST（用于二叉搜索树对象）的类和一个名为 BalancedBST、继承自 BST 的第二个类：

```cpp
class BST { ... };
class BalancedBST: public BST { ... };
```

在实际程序中，这些类会是模板，但这里不重要，添加所有模板语法只会让事情更难阅读。为了本次讨论，我们假设 BST 和 BalancedBST 对象只包含 int。

考虑一个打印 BST 数组中每个 BST 内容的函数：

```cpp
void printBSTArray(ostream& s,
                   const BST array[],
                   int numElements)
{
    for (int i = 0; i < numElements; ++i) {
        s << array[i];        // this assumes an
    }                         // operator<< is defined
                              // for BST objects
}
```

当你传递一个 BST 对象数组给它时，这将工作正常：

```cpp
BST BSTArray[10];
...
printBSTArray(cout, BSTArray, 10);    // works fine
```

然而，考虑当你将 BalancedBST 对象数组传递给 printBSTArray 时会发生什么：

```cpp
BalancedBST bBSTArray[10];
...
printBSTArray(cout, bBSTArray, 10);   // works fine?
```

你的编译器会毫不抱怨地接受这个函数调用，但请再看一下我们必须生成代码的循环：

```cpp
for (int i = 0; i < numElements; ++i) {
    s << array[i];
}
```

现在，array[i] 实际上只是涉及指针运算的表达式的简写：它代表 *(array+i)。我们知道 array 是指向数组开头的指针，但 array+i 指向的内存位置距离 array 指向的内存位置有多远？它们之间的距离是 i*sizeof(数组中的一个对象)，因为 array[0] 和 array[i] 之间有 i 个对象。为了让编译器生成正确遍历数组的代码，它们必须能够确定数组中对象的大小。这对它们来说很容易。参数 array 被声明为 BST 数组类型，因此数组的每个元素必须是 BST，array 和 array+i 之间的距离必须是 i*sizeof(BST)。

至少编译器是这么看待的。但是，如果你将 BalancedBST 对象数组传递给了 printBSTArray，你的编译器可能就错了。在这种情况下，它们会假设数组中的每个对象的大小是 BST，但实际上每个对象的大小是 BalancedBST。派生类通常比基类拥有更多的数据成员，因此派生类对象通常比基类对象大。我们因此预期 BalancedBST 对象会比 BST 对象大。如果是这样，为 printBSTArray 生成的指针运算对于 BalancedBST 对象数组将是错误的，当在 BalancedBST 数组上调用 printBSTArray 时会发生什么，无法预料。无论发生什么，大概率都不会愉快。

如果你尝试通过基类指针删除派生类对象数组，问题会以另一种形式出现。以下是你可能天真地尝试的一种方法：

```cpp
// delete an array, but first log a message about its
// deletion
void deleteArray(ostream& logStream, BST array[])
{
    logStream << "Deleting at address "
              << static_cast<void*>(array) << '\n';
    delete [] array;
}
BalancedBST *balTreeArray =      // create a BalancedBST
    new BalancedBST[50];         // array
...
deleteArray(cout, balTreeArray); // log its deletion
```

你看不到，但这里也涉及指针运算。删除数组时，必须为数组中的每个元素调用析构函数（参见条款 8）。当编译器看到语句

```cpp
delete [] array;
```

它们必须生成类似这样的代码：

```cpp
// destruct the objects in *array in the inverse order
// in which they were constructed
for (int i = the number of elements in the array - 1;
     i >= 0;
     --i)
{
    array[i].BST::~BST();    // call array[i]'s
                             // destructor
}
```

就像你编写这种循环时它无法正常工作一样，当编译器编写它时也会失败。语言规范指出，通过基类指针删除派生类对象数组的结果是未定义的，但我们知道这实际上意味着什么：执行该代码几乎肯定会导致麻烦。多态和指针运算根本不兼容。数组操作几乎总是涉及指针运算，因此数组和多态不兼容。

请注意，如果你避免拥有具体类（如 BalancedBST），你不太可能犯以多态方式处理数组的错误。in-



从另一个具体类继承（例如 BST）。如条目 33 所述，设计你的软件使得具体类之间永不相互继承有很多好处。我鼓励你转到条目 33 阅读有关它们的所有内容。

### 条目 4: 避免不必要的默认构造函数。

默认构造函数（即可以不带任何参数调用的构造函数）是 C++ 表达“你可以无中生有”的方式。构造函数用于初始化对象，因此默认构造函数在没有任何来自对象创建位置的信息的情况下初始化对象。有时这完全合理。例如，表现得像数字的对象可以合理地初始化为零或未定义值。表现得像指针的对象（参见条目 28）可以合理地初始化为 null 或未定义值。链表、哈希表、映射等数据结构可以合理地初始化为空容器。

并非所有对象都属于此类。对于许多对象，在没有外部信息的情况下，没有合理的方法来执行完整的初始化。例如，表示通讯录中条目的对象，如果不提供所输入事物的名称，就没有意义。在一些公司，所有设备都必须贴上公司 ID 编号，在这些公司中，除非提供适当的 ID 编号，否则创建一个对象来建模一件设备是没有意义的。

在完美的世界里，那些可以合理地从无中创建对象的类会包含默认构造函数，而那些在对象构造时需要信息的类则不会。可惜，我们的世界并非最好的世界，因此我们必须考虑其他因素。特别是，如果一个类缺少默认构造函数，那么使用该类时会有一些限制。

考虑一个用于公司设备的类，其中设备的公司 ID 编号是必需的构造函数参数：

```
class EquipmentPiece {
public:
    EquipmentPiece(int IDNumber);
    ...
};
```

由于 EquipmentPiece 缺少默认构造函数，在三种情况下使用它可能会出问题。第一种是创建数组。通常，无法为数组中的对象指定构造函数参数，因此通常不可能创建 EquipmentPiece 对象的数组：

```
EquipmentPiece bestPieces[10];  // error! No way to call
                                  // EquipmentPiece ctors

EquipmentPiece *bestPieces =
    new EquipmentPiece[10];       // error! same problem
```

有三种方法可以绕过这一限制。对于非堆数组，一种解决方案是在定义数组的位置提供必要的参数：

```
int ID1, ID2, ID3, ..., ID10;   // variables to hold
                                // equipment ID numbers
...
EquipmentPiece bestPieces[] = { // fine, ctor arguments
    EquipmentPiece(ID1),        // are provided
    EquipmentPiece(ID2),
    EquipmentPiece(ID3),
    ...
    EquipmentPiece(ID10)
};
```

遗憾的是，无法将此策略扩展到堆数组。

一种更通用的方法是使用指针数组而不是对象数组：

```
typedef EquipmentPiece* PEP;    // a PEP is a pointer to
                                // an EquipmentPiece

PEP bestPieces[10];             // fine, no ctors called

PEP *bestPieces = new PEP[10];  // also fine
```

然后可以让数组中的每个指针指向不同的 EquipmentPiece 对象：

```
for (int i = 0; i < 10; ++i)
    bestPieces[i] = new EquipmentPiece( ID Number );
```

这种方法有两个缺点。首先，你必须记住删除数组所指向的所有对象。如果忘记，就会发生资源泄漏。其次，你需要的内存总量会增加，因为你既需要指针的空间，也需要 EquipmentPiece 对象的空间。

如果你为数组分配原始内存，然后使用“定位 new”（参见条目 8）在内存中构造 EquipmentPiece 对象，就可以避免空间开销：

```
// allocate enough raw memory for an array of 10
// EquipmentPiece objects; see Item 8 for details on
// the operator new[] function
void *rawMemory =
    operator new[](10*sizeof(EquipmentPiece));

// make bestPieces point to it so it can be treated as an
// EquipmentPiece array
EquipmentPiece *bestPieces =
    static_cast<EquipmentPiece*>(rawMemory);

// construct the EquipmentPiece objects in the memory
// using 'placement new' (see Item 8)
for (int i = 0; i < 10; ++i)
    new (&bestPieces[i]) EquipmentPiece( ID Number );
```

请注意，你仍然需要为每个 EquipmentPiece 对象提供构造函数参数。这种技术（以及指针数组的想法）允许你在类缺少默认构造函数时创建对象数组；它不会向你展示如何绕过必需的构造函数参数。无法做到这一点。如果可以，那将违背构造函数的目的，即保证对象被初始化。

使用定位 new 的缺点（除了大多数程序员不熟悉它，这会使维护更加困难之外）是，当你希望数组中的对象消失时，必须手动调用它们的析构函数，然后必须通过调用 operator delete[] 手动释放原始内存（同样，参见条目 8）：

```
// destroy the objects in bestPieces in the inverse
// order in which they were constructed
for (int i = 9; i >= 0; --i)
    bestPieces[i].~EquipmentPiece();

// deallocate the raw memory
operator delete[](rawMemory);
```

如果你忘记这一要求并使用普通的数组删除语法，你的程序将表现出不可预测的行为。这是因为删除一个不是由 new 运算符来的指针的结果是未定义的：

```
delete [] bestPieces;        // undefined! bestPieces
                                // didn't come from the new
                                // operator
```

有关 new 运算符、定位 new 以及它们如何与构造函数和析构函数交互的更多信息，请参见条目 8。

缺少默认构造函数的类的第二个问题是，它们不适用于许多基于模板的容器类。这是因为这类模板的一个常见要求是，用于实例化模板的类型必须提供默认构造函数。这一要求几乎总是源于这样一个事实：在模板内部，正在创建模板参数类型的数组。例如，一个 Array 类的模板可能如下所示：

```
template<class T>
class Array {
public:
  Array(int size);
  ...
private:
  T *data;
};

template<class T>
Array<T>::Array(int size)
{
  data = new T[size];       // calls T::T() for each
                            // element of the array
  ...
}
```

在大多数情况下，精心的模板设计可以消除对默认构造函数的需求。例如，标准 vector 模板（生成表现得像可扩展数组的类）不要求其类型参数具有默认构造函数。不幸的是，许多模板的设计远非精心。既然如此，没有默认构造函数的类将与许多模板不兼容。随着 C++ 程序员对模板设计了解得更多，这个问题的重要性应该会下降。然而，要花多长时间才能实现这一点，无人能知。

在是否提供默认构造函数的两难抉择中，最后一个考虑因素涉及虚基类。缺少默认构造函数的虚基类很难使用。这是因为虚基类构造函数的参数必须由正在构造的对象的最派生类提供。因此，缺少默认构造函数的虚基类要求所有从该类派生的类——无论派生层次多深——都必须了解、理解并提供虚基类构造函数的参数。派生类的作者既不期望也不欣赏这一要求。

由于对缺少默认构造函数的类施加了限制，有些人认为所有类都应该有默认构造函数，即使是


默认构造函数没有足够的信息来完全初始化该类的对象。例如，遵循这种哲学的人可能会像下面这样修改 EquipmentPiece：

```
class EquipmentPiece {
public:
    EquipmentPiece(int IDNumber = UNSPECIFIED);
    ...
private:
    static const int UNSPECIFIED; // magic ID number value
                                // meaning no ID was
                                // specified
};
```

这样就可以像下面这样创建 EquipmentPiece 对象了：

```
EquipmentPiece e; // now okay
```

这种转换几乎总是会使类的其他成员函数变得复杂，因为不再能保证 EquipmentPiece 对象的字段已被有意义地初始化。假设没有 ID 字段的 EquipmentPiece 没有意义，那么大多数成员函数都必须检查 ID 是否存在。如果不存在，它们就得想办法勉强继续运行。通常不清楚该怎么做，许多实现选择的方案只图权宜之计：它们抛出异常或调用终止程序的函数。当这种情况发生时，很难认为在一个本不该包含默认构造函数的类中加入默认构造函数，就能提高软件的整体质量。

加入无意义的默认构造函数也会影响类的效率。如果成员函数必须测试字段是否已真正初始化，那么这些函数的调用者就得为这些测试所花的时间买单。此外，他们还得为测试代码本身买单，因为这会使可执行文件和库变得更大。他们还得为处理测试失败情况的代码买单。如果类的构造函数能确保对象的所有字段都被正确初始化，就可以避免所有这些开销。通常默认构造函数无法提供这种保证，因此最好在没有意义的类中避免使用它们。诚然，这对这类类的使用方式设定了一些限制，但它也保证了：当你使用这类类时，可以期望它们生成的对象已被完全初始化，并且实现高效。

## 运算符

可重载运算符——你非得喜欢它们不可！它们允许你为自定义类型提供与 C++ 内置类型相同的语法，同时还能让你在运算符背后的函数中注入内置类型所无法企及的功能。当然，你可以让 "+" 和 "-=" 等符号随心所欲地执行任何操作，这也意味着你可以利用重载运算符编写出堪称难以理解的程序。熟练的 C++ 程序员知道如何驾驭运算符重载的强大功能，而不会陷入难以理解的境地。

遗憾的是，很容易就走上这条不归路。单参数构造函数和隐式类型转换运算符尤其棘手，因为它们可以在没有任何源代码显示调用的情况下被调用。这可能导致难以理解的程序行为。当你重载 && 和 || 等运算符时，会出现另一个问题，因为从内置运算符转向用户定义函数会带来容易被忽略的微妙语义变化。最后，许多运算符之间有标准的关联关系，但运算符重载的能力使得违反这些公认关系成为可能。

在接下来的条目中，我将重点解释重载运算符何时以及如何被调用、它们如何行为、它们之间应当如何关联，以及你如何掌控重载运算符的这些方面。掌握本章的信息后，你就能像专业人士一样重载（或不重载）运算符了。

### 条目 5：当心用户定义的转换函数。

C++ 允许编译器在类型之间执行隐式转换。例如，为了向其 C 语言传统致敬，语言允许从 char 到 int 以及从 short 到 double 的静默转换。这就是为什么你可以将 short 传递给期望 double 的函数，而调用仍能成功。C 语言中更令人担忧的转换——那些可能丢失信息的转换——在 C++ 中也存在，包括 int 到 short 以及 double 到（说来也怪）char 的转换。

你无法对这类转换采取任何措施，因为它们被硬编码进了语言。不过，当你添加自己的类型时，控制权更大，因为你可以选择是否提供编译器允许用于隐式类型转换的函数。

两种函数允许编译器执行此类转换：单参数构造函数和隐式类型转换运算符。单参数构造函数是指只能用一个参数调用的构造函数。这样的构造函数可以声明一个参数，也可以声明多个参数，其中第一个参数之后的每个参数都有默认值。以下是两个示例：

```cpp
class Name {
public:
    Name(const string& s); // for names of things
    ... // converts string to Name
    // Name
};

class Rational { // for rational numbers
public:
    Rational(int numerator = 0, // converts int to
    int denominator = 1); // Rational
    ...
};
```

隐式类型转换运算符只是一个名称奇怪的成员函数：由关键字 operator 后跟一个类型说明组成。你不允许为函数的返回值指定类型，因为返回值的类型基本上就是函数的名称。例如，为了允许 Rational 对象隐式转换为 double（这对于涉及 Rational 对象的混合模式算术可能很有用），你可以像下面这样定义 class Rational：

```cpp
class Rational {
public:
    ...
    operator double() const; // converts Rational to
    // double
};
```

该函数会在如下上下文中自动调用：

```cpp
Rational r(1, 2); // r has the value 1/2
double d = 0.5 * r; // converts r to a double,
// then does multiplication
```

也许这一切都是复习。没关系，因为我真正想解释的是，为什么你通常不想提供任何类型的类型转换函数。

根本问题是，这类函数往往会在你既不想也不期望它们被调用的时候被调用。结果可能是错误且不符合直觉的程序行为，其诊断难度令人沮丧。

我们先来处理隐式类型转换运算符，因为它们是最容易处理的情况。假设你有一个类似于上面的有理数类，并且希望能像打印内置类型一样打印 Rational 对象。也就是说，你希望能够这样做：

```
Rational r(1, 2);

cout << r;            // should print "1/2"
```

再假设你忘记为 Rational 对象编写 operator<<。你可能会期望打印 r 的尝试会失败，因为没有合适的 operator<< 可调用。但你错了。当编译器面对一个接受 Rational 的名为 operator<< 的函数调用时，它会发现不存在这样的函数，但随后会尝试寻找一组可接受的隐式类型转换序列，以使调用成功。定义哪些转换序列可接受的规则很复杂，但在这种情况下，你的编译器会发现可以通过隐式将 r 转换为 double（调用 Rational::operator double）来使调用成功。上面代码的结果将是将 r 作为浮点数打印出来，而不是作为有理数。这几乎算不上灾难，但它展示了隐式类型转换运算符的缺点：它的存在可能导致调用错误的函数（即非预期的那个函数）。

解决方案是用没有语法上神奇名称的等效函数来替换运算符。例如，为了允许将 Rational 对象转换为 double，用名为 asDouble 之类的函数替换 operator double：

```cpp
class Rational {
  public:
  ...
  double asDouble() const;  // converts Rational
                          // to double
  };
```

这样的成员函数必须显式调用：

```
Rational r(1, 2);

cout << r;            // error! No operator<<
                          // for Rationals
```


cout << r.asDouble(); // fine, prints r as a // double

在大多数情况下，显式调用转换函数的不便之处，远远被“无意中调用函数”这一事实所弥补。一般而言，C++ 程序员的经验越丰富，就越倾向于避免使用类型转换运算符。例如，负责标准 C++ 库工作的委员会成员（参见第 35 条）是业内最有经验的人之一，也许这正是他们向库中添加的 string 类型不包含从 string 对象到 C 风格的 char* 的隐式转换的原因。相反，库提供了一个显式成员函数 c_str 来执行该转换。巧合？我可不这么认为。

通过单参数构造函数进行的隐式转换更难以消除。此外，这些函数引起的问题在许多情况下比隐式类型转换运算符引起的问题更严重。

例如，请考虑一个用于数组对象的类模板。这些数组允许客户端指定上下界索引：

```
template<class T> class Array {
public:
    Array(int lowBound, int highBound);
    Array(int size);
    T& operator[](int index);
    ...
};
```

类中的第一个构造函数允许客户端指定一组数组索引，例如从 10 到 20。作为一个两参数构造函数，该函数不符合用作类型转换函数的条件。第二个构造函数（允许客户端仅通过指定数组中的元素个数来定义 Array 对象，其方式与内置数组类似）则不同。它可以用作类型转换函数，这可能会导致无尽的痛苦。

例如，请考虑用于比较 Array<int> 对象的模板特化，以及使用此类对象的一些代码：

```
bool operator==(const Array<int>& lhs, const Array<int>& rhs);
```

```
Array<int> a(10);
Array<int> b(10);
...
for (int i = 0; i < 10; ++i)
    if (a == b[i]) {       // oops! "a" should be "a[i]"
        do something for when
            a[i] and b[i] are equal;
    }
    else {
        do something for when they're not;
    }
```

我们本意是比较 a 的每个元素与 b 中对应的元素，但在输入 a 时不小心漏掉了下标语法。当然，我们期望这会引来编译器的各种不满，但编译器却毫无怨言。这是因为它们看到对 operator== 的调用，其参数类型分别为 Array<int>（对应 a）和 int（对应 b[i]），尽管不存在接受这两种类型的 operator== 函数，但编译器注意到可以通过调用接受单个 int 参数的 Array<int> 构造函数，将 int 转换为 Array<int> 对象。编译器确实这么做了，从而生成了我们从未打算编写的程序代码，其形式如下：

```
for (int i = 0; i < 10; ++i)
    if (a == static_cast< Array<int> >(b[i])) ...
```

因此，循环的每次迭代都会将 a 的内容与一个大小为 b[i] 的临时数组的内容进行比较（该临时数组的内容大概是未定义的）。这不仅不太可能表现得令人满意，而且效率极低，因为每次循环都会创建并销毁一个临时 Array<int> 对象（参见第 19 条）。

可以通过简单地不声明这些运算符来避免隐式类型转换运算符的缺点，但单参数构造函数不能如此轻易地被搪塞过去。毕竟，你可能确实希望向客户端提供单参数构造函数。同时，你可能希望防止编译器随意调用此类构造函数。幸运的是，有办法两全其美。事实上，有两种方法：简单的方法，以及如果你的编译器尚不支持简单方法时不得不使用的方法。

简单的方法是避免使用 C++ 最新特性之一：explicit 关键字。该特性专门用于解决隐式类型转换问题，其用法再简单不过了。构造函数可以声明为 explicit，如果声明了，编译器就被禁止将其用于隐式类型转换。不过，显式转换仍然是合法的：

```
template<class T>
class Array {
public:
...
explicit Array(int size); // note use of "explicit"
...
};

Array<int> a(10); // okay, explicit ctors can
// be used as usual for
// object construction

Array<int> b(10); // also okay
if (a == b[i]) ... // error! no way to
// implicitly convert
// int to Array<int>

if (a == Array<int>(b[i])) ... // okay, the conversion
// from int to Array<int> is
// explicit (but the logic is
// the code is suspect)

if (a == static_cast< Array<int> >(b[i])) ... // equally okay,
// suspect

if (a == (Array<int>)b[i]) ... // C-style casts are also
// okay, but the logic of
// the code is still suspect
```

在使用 static_cast 的示例中（参见第 2 条），分隔两个 ">" 字符的空格并非偶然。如果语句这样写，

```
if (a == static_cast<Array<int>>(b[i])) ...
```

它的含义将会不同。这是因为 C++ 编译器将 ">>" 解析为单个标记。如果两个 ">" 字符之间没有空格，该语句将产生语法错误。

如果你的编译器尚不支持 explicit，你将不得不求助于自制方法，以防止将单参数构造函数用作隐式类型转换函数。这些方法只有在 _之后_ 你见过它们才显而易见。

我之前提到过，有一套复杂的规则来决定哪些隐式类型转换序列是合法的，哪些不是。其中一条规则是：转换序列中不允许包含多于一个用户定义的转换（即调用单参数构造函数或隐式类型转换运算符）。通过正确构建你的类，你可以利用这条规则，使你希望允许的对象构造是合法的，而你不希望允许的隐式转换是非法的。

请再次考虑 Array 模板。你需要一种方法，允许指定数组大小的整数作为构造函数参数，但同时必须防止将整数隐式转换为临时 Array 对象。你可以先创建一个新类 ArraySize 来实现这一点。此类型的对象只有一个目的：表示即将创建的数组的大小。然后，你修改 Array 的单参数构造函数，使其接受 ArraySize 对象而不是 int。代码如下：

```
template<class T> class Array {
public:
class ArraySize { // this class is new
public:
ArraySize(int numElements) : theSize(numElements) {}
int size() const { return theSize; }
private:
int theSize;
};
Array(int lowBound, int highBound);
Array(ArraySize size); // note new declaration
...
};
```

在这里，你将 ArraySize 嵌套在 Array 内部，以强调它总是与该类一起使用。你还在 Array 中将 ArraySize 设为 public，以便任何人都可以使用它。很好。

考虑当通过类的单参数构造函数定义 Array 对象时会发生什么：

Array<int> a(10);

编译器被要求调用 Array<int> 类中接受 int 参数的构造函数，但不存在这样的构造函数。编译器意识到可以将 int 参数转换为临时 ArraySize 对象，而 ArraySize 对象正是 Array<int> 构造函数所需要的，因此编译器会以惯常的热情执行此转换。这使得函数调用（及相关的对象构造）得以成功。

你仍然可以使用 int 参数构造 Array 对象，这令人放心，但除非你想要避免的类型转换被阻止，否则这帮不上什么忙。它们确实被阻止了。请再次考虑这段代码：

```
bool operator==(const Array<int>& lhs,
                const Array<int>& rhs);

Array<int> a(10);
Array<int> b(a);
...
for (int i = 0; i < 10; ++i)
    if (a == b[i]) ...    // oops! "a" should be "a[i]";
                          // this is now an error
```

编译器需要在 "==" 的右侧有一个 `Array<int>` 类型的对象，才能为 `Array<int>` 对象调用 `operator==`，但不存在接受 `int` 参数的单参数构造函数。此外，编译器不能考虑将 `int` 转换为临时 `ArraySize` 对象，然后再从该临时对象创建所需的 `Array<int>` 对象，因为这将需要两个用户定义的转换：一个从 `int` 到 `ArraySize`，另一个从 `ArraySize` 到 `Array<int>`。这样的转换序列是 `verboten`，因此编译器必须对尝试执行此比较的代码报错。

本示例中 `ArraySize` 类的使用看起来可能像是一个专用的 hack，但实际上它是更通用技术的一个具体实例。像 `ArraySize` 这样的类通常被称为 **代理类**，因为此类类的每个对象都代表（是某个其他对象的代理）另一个对象。`ArraySize` 对象实际上只是用于指定正在创建的 `Array` 大小的整数的替身。代理对象可以让你控制软件行为的某些方面——在此例中为隐式类型转换——而这些方面原本超出你的掌控，因此学习如何使用它们非常值得。你可能会问，如何获得这样的知识？一种方法是转到第 30 条：它专门介绍代理类。

不过，在转向代理类之前，请先回顾一下本条的教训。授予编译器执行隐式类型转换的许可通常弊大于利，因此除非你确定需要，否则不要提供转换函数。

### 第 6 条：区分递增和递减运算符的前置形式与后置形式

很久很久以前（20 世纪 80 年代末），在当时遥远的一种语言中，没有办法区分 `++` 和 `--` 运算符的前置调用与后置调用。程序员作为程序员，



他们对此遗漏表示抱怨，C++ 被扩展以允许重载递增和递减运算符的两种形式。

然而，存在一个语法问题：重载函数根据其接受的参数类型进行区分，但前缀和后缀递增或递减都不接受参数。为了跨越这个语言陷阱，规定后缀形式接受一个 int 参数，编译器在调用这些函数时会静默传递 0 作为该 int：

```cpp
class UPInt {        // "unlimited precision int"
public:
  UPInt& operator++();   // prefix ++
  const UPInt operator++(int);  // postfix ++

  UPInt& operator--();   // prefix --
  const UPInt operator--(int);  // postfix --

  UPInt& operator+=(int);  // a += operator for UPInts
                           // and ints
  ...
};
```

UPInt i;
++i;   // calls i.operator++();
i++;   // calls i.operator++(0);
--i;   // calls i.operator--();
i--;   // calls i.operator--(0);

这个约定有点奇怪，但你会习惯的。不过，更重要的是要习惯这一点：这些运算符的前缀和后缀形式返回不同的类型。特别是，前缀形式返回引用，后缀形式返回 const 对象。我们这里将重点关注前缀和后缀 ++ 运算符，但 -- 运算符的情况类似。

从你作为 C 程序员的日子里，你可能记得，递增运算符的前缀形式有时被称为“先递增后取值”，而后缀形式通常被称为“先取值后递增”。这两个短语很重要，因为它们几乎充当前缀和后缀递增应如何实现的正式规范：

```cpp
// prefix form: increment and fetch
// UPInt& UPInt::operator++()
{
  *this += 1;    // increment
  return *this;  // fetch
}
```

```cpp
// postfix form: fetch and increment
const UPInt UPInt::operator++(int)
{
    const UPInt oldValue = *this; // fetch
    ++(*this); // increment
    return oldValue; // return what was
} // fetched
```

注意后缀运算符没有使用其参数。这很典型。参数的唯一目的是区分前缀和后缀函数调用。如果你在函数体中未使用命名参数，许多编译器会发出警告，这可能会很烦人。为了避免此类警告，常见的策略是省略不打算使用的参数的名称；上面就是这样做的。

很明显，后缀递增必须返回一个对象（它返回旧值），但为什么是 const 对象？假设它不是。那么以下代码将是合法的：

```cpp
UPInt i;
i++++; // apply postfix increment
       // twice
```

这与以下代码相同：

```cpp
i.operator++(0).operator++(0);
```

并且很明显，第二次调用 operator++ 是应用于第一次调用返回的对象。

厌恶这一点有两个原因。首先，它与内置类型的行为不一致。设计类时遵循的一个好规则是：拿不准时，就照 int 的做法来，而 int 肯定不允许后缀递增的双重应用：

```cpp
int i;
i++++; // error!
```

第二个原因是，后缀递增的双重应用几乎从不符合客户的预期。如上所述，双重递增中第二次应用 operator++ 改变的是第一次调用返回的对象的值，而不是原始对象的值。因此，如果

```cpp
i++++;
```

是合法的，i 只会递增一次。这既违反直觉又令人困惑（对 int 和 UPInt 都是如此），因此最好禁止。

C++ 对 int 禁止了这一点，但你必须为自己编写的类自行禁止。最简单的方法是将后缀递增的返回类型设为 const 对象。然后，当编译器看到

```cpp
i++++; // same as i.operator++(0).operator++(0);
```

它们会识别出第一次调用 operator++ 返回的 const 对象正在被用来再次调用 operator++。然而，operator++ 是一个非 const 成员函数，因此 const 对象——例如后缀 operator++ 返回的对象——不能调用它。如果你曾经想过函数返回 const 对象是否合理，现在你知道了：有时是合理的，后缀递增和递减就是例子。

如果你是那种担心效率的人，当你第一次看到后缀递增函数时可能会出一身冷汗。该函数必须为其返回值创建一个临时对象（参见第 19 条），上面的实现还创建了一个显式临时对象（oldValue），它需要构造和析构。前缀递增函数没有这样的临时对象。这导致了一个可能令人惊讶的结论：仅出于效率考虑，UPInt 的客户端应该优先使用前缀递增而非后缀递增，除非他们真的需要后缀递增的行为。让我们明确这一点。处理用户定义类型时，应尽可能使用前缀递增，因为它本质上更高效。

关于前缀和后缀递增运算符，还有一点观察。除了返回值，它们做的是同一件事：递增一个值。也就是说，它们应该做同一件事。你如何确保后缀递增的行为与前缀递增一致？你有什么保证，它们的实现不会随时间分歧，可能是由于不同的程序员维护和增强它们？除非你遵循了上面代码所体现的设计原则，否则你没有这样的保证。该原则是：后缀递增和递减应根据其前缀对应物来实现。然后你只需要维护前缀版本，因为后缀版本会自动以一致的方式行为。

可以看出，掌握前缀和后缀递增和递减很容易。一旦你知道它们正确的返回类型，并且后缀运算符应根据前缀运算符实现，就没什么好学的了。

### 第 7 条：永远不要重载 &&、|| 或 ,.

与 C 语言一样，C++ 对布尔表达式采用短路求值。这意味着一旦表达式的真假性确定，表达式的求值就会停止，即使表达式的某些部分尚未被检查。例如，在这种情况下，

```cpp
char *p;
...
if ((p != 0) && (strlen(p) > 10)) ...
```

不需要担心对空指针 p 调用 strlen，因为如果 p 对 0 的测试失败，strlen 永远不会被调用。同样，给定

```cpp
int rangeCheck(int index)
{
if ((index < lowerBound) || (index > upperBound)) ...
...}
```

如果 index 小于 lowerBound，则它永远不会与 upperBound 进行比较。

这种行为自古以来就被灌输给 C 和 C++ 程序员，所以这是他们所期望的。此外，他们编写的程序的正确行为依赖于短路求值。例如，在上面的第一个代码片段中，如果 p 是空指针，重要的是不要调用 strlen，因为 C++ 标准（与 C 标准一样）规定，对空指针调用 strlen 的结果是未定义的。

C++ 允许你为用户定义类型自定义 && 和 || 运算符的行为。你通过重载函数 operator&& 和 operator|| 来实现，可以在全局作用域或按类基础进行。但是，如果你决定利用这个机会，你必须意识到你正在相当根本地改变游戏规则，因为你正在用函数调用语义取代短路语义。也就是说，如果你重载 operator&&，对你来说看起来像这样的代码，

```cpp
if (expression1 && expression2) ...
```

对编译器来说看起来像下面之一：

```cpp
if (expression1.operator&&(expression2)) ... // when operator&& is a
// member function
```






```
if (operator&&(expression1, expression2)) ...
   // when operator&& is a
   // global function
```

这可能看起来不是什么大问题，但函数调用语义与短路语义在两个关键方面有所不同。首先，当进行函数调用时，*所有*参数都必须被求值，因此在调用函数 `operator&&` 和 `operator||` 时，*两个*参数都会被求值。换句话说，没有短路。其次，语言规范未定义函数调用参数求值的顺序，因此无法知道 `expression1` 或 `expression2` 哪个会先被求值。这与短路求值形成鲜明对比，后者*总是*按从左到右的顺序求值其参数。

因此，如果你重载 `&&` 或 `||`，就无法为程序员提供他们既期望又已经依赖的行为。所以不要重载 `&&` 或 `||`。

逗号运算符的情况类似，但在深入探讨之前，我会停顿一下，让你喘过气来——你刚才惊呼道：“逗号运算符？有一个*逗号运算符*？确实有。”

逗号运算符用于构成*表达式*，你最有可能在 `for` 循环的更新部分遇到它。例如，下面的函数基于 Kernighan 和 Ritchie 经典著作《C程序设计语言》（Prentice-Hall, 1988）第二版中的一个函数：

```
// reverse string s in place
void reverse(char s[])
{
for (int i = 0, j = strlen(s)-1;
i < j;
++i, --j) // aha! the comma operator!
{
int c = s[i];
s[i] = s[j];
s[j] = c;
}
}
```

在这里，`i` 在 `for` 循环的最后一部分递增，`j` 递减。在这里使用逗号运算符很方便，因为 `for` 循环的最后一部分只允许出现表达式；分别改变 `i` 和 `j` 值的独立语句是非法的。

正如 C++ 中有规则定义 && 和 || 对内置类型的行为一样，也有规则定义逗号运算符对这类类型的行为。包含逗号的表达式的求值方式是：先求值逗号左边的表达式部分，再求值逗号右边的表达式；整个逗号表达式的结果是右边表达式的值。因此，在上面循环的最后一部分，编译器先求值 ++i，再求值 --j，逗号表达式的结果是 --j 返回的值。

也许你在想为什么需要知道这些。你需要知道，因为如果你打算亲自编写自己的逗号运算符，就需要模仿这种行为。不幸的是，你无法进行所需的模仿。

如果你将 operator, 编写为非成员函数，你永远无法保证左侧表达式在右侧表达式之前求值，因为两个表达式都会作为参数传递给函数调用（即 operator,）。但你无法控制函数参数求值的顺序。因此，非成员方法绝对不行。

这只剩下将 operator, 编写为成员函数的可能性。即便如此，你也不能依赖逗号运算符的左操作数先被求值，因为编译器不受此约束。因此，你无法重载逗号运算符，同时又保证它会按预期行为。所以，根本不应该重载它。

你可能在想，这种重载疯狂到底有没有尽头。毕竟，如果你能重载逗号运算符，那还有什么不能重载？结果表明，是有限制的。你不能重载以下运算符：

| . | .* | :: | ?: |
|---|---|---|---|
| new | delete | sizeof | typeid |
| static_cast | dynamic_cast | const_cast | reinterpret_cast |

你可以重载这些：

```
operator new       operator delete
operator new[]     operator delete[]
+ - * / % ^ & | ~
!= < > += -= *= /= %=
^= == <= << >> >>= <<=
<= >= && || ++ -- , ->* ->
() []
```

（有关 `new` 和 `delete` 运算符，以及 `operator new`、`operator delete`、`operator new[]` 和 `operator delete[]` 的信息，请参见第 8 条。）

当然，仅仅因为你可以重载这些运算符，并不是去这么做的理由。运算符重载的目的是让程序更易于阅读、编写和理解，而不是用你知道逗号是一个运算符这一知识来炫耀。如果你没有充分的理由重载某个运算符，就不要重载它。对于 `&&`、`||` 和 `,`，很难找到充分的理由，因为无论你多么努力，都无法让它们按预期行为。

### 第 8 条：理解 new 和 delete 的不同含义。

有时似乎有人特意让 C++ 术语难以理解。典型例子：`new 运算符` 和 `operator new` 之间的区别。

当你编写如下代码时，

```
string *ps = new string("Memory Management");
```

你使用的 `new` 是 `new 运算符`。这个运算符是语言内置的，和 `sizeof` 一样，你无法改变其含义：它总是做同一件事。它的作用有两方面。首先，它分配足够的内存来容纳请求类型的对象。在上面的示例中，它分配足够的内存来容纳一个 `string` 对象。其次，它调用构造函数来初始化已分配内存中的对象。`new` 运算符总是做这两件事；你无法以任何方式改变其行为。

你可以改变的是为对象分配内存的*方式*。`new 运算符`调用一个函数来执行所需的内存分配，你可以重写或重载该函数来改变其行为。`new 运算符`用于分配内存而调用的函数名为 `operator new`。说真的。

`operator new` 函数通常声明如下：

```
void * operator new(size_t size);
```

返回类型是 `void*`，因为该函数返回指向原始未初始化内存的指针。（如果你愿意，可以编写一个 `operator new` 版本，在返回指针之前将内存初始化为某个值，但这不常见。）`size_t` 参数指定要分配多少内存。你可以通过添加额外参数来重载 `operator new`，但第一个参数必须始终是 size_t 类型。

你可能永远不想直接调用 operator new，但万一你这么做，你会像调用其他任何函数一样调用它：

```
void *rawMemory = operator new(sizeof(string));
```

这里 operator new 将返回指向足够容纳 string 对象的内存块的指针。

和 malloc 一样，operator new 的唯一职责是分配内存。它对构造函数一无所知。operator new 所理解的只有内存分配。`new 运算符`的工作是获取 operator new 返回的原始内存，并将其转换为对象。当你的编译器看到如下语句时

```
string *ps = new string("Memory Management");
```

它们必须生成大致对应于以下内容的代码：

```
void *memory =     // 获取原始内存
operator new(sizeof(string)); // 用于 string
                                      // 对象

call string::string("Memory Management") // 初始化
on *memory;                              // 内存中的对象

string *ps =       // 使 ps 指向
static_cast<string*>(memory); // 新对象
```

请注意，上面的第二步涉及调用构造函数，而你这个普通程序员被禁止这样做。不过，你的编译器不受凡人限制，可以随心所欲。这就是为什么如果你想创建基于堆的对象，就必须使用 `new 运算符`：你无法直接调用初始化对象所需的构造函数（包括其 vtbl 等关键组件——参见第 24 条）。

#### 配置 new

有时你确实想直接调用构造函数。在现有对象上调用构造函数没有意义，因为构造函数用于初始化对象，而对象只能被初始化一次（赋予其第一个值）。但偶尔你会有一些已经分配好的原始内存，并且需要在你拥有的内存中构造一个对象。一种称为配置 new（placement new）的 operator new 特殊版本允许你这样做。

作为 placement new 可能用法的示例，请考虑：



此函数返回指向在传递给该函数的缓冲区内构造的 Widget 对象的指针。此类函数对于使用共享内存或内存映射 I/O 的应用程序可能很有用，因为此类应用程序中的对象必须放置在特定地址或由特殊例程分配的内存中。（关于 placement new 的另一个用法示例，请参见条目 4。）

在 constructWidgetInBuffer 内，被返回的表达式是

```cpp
new (buffer) Widget(widgetSize)
```

乍一看这有点奇怪，但这只是 `new` 运算符的一种用法，其中为 `new` 运算符对 `operator new` 进行的隐式调用指定了一个额外参数（buffer）。被如此调用的 `operator new`，除了强制性的 `size_t` 参数外，还必须接受一个 `void*` 参数，该参数指向被构造对象所要占据的内存。被如此调用的 `operator new` 就是 placement new，它长这样：

```cpp
void * operator new(size_t, void *location)
{
    return location;
}
```

这可能比你预期的要简单，但 placement new 只需要做这些。毕竟，`operator new` 的目的是为对象查找内存并返回指向该内存的指针。在 placement new 的情况下，调用者已经知道指向内存的指针应该是什么，因为调用者知道对象应该被放置在哪里。因此，placement new 所要做的全部就是返回传递给它的指针。（未使用的（但强制性的）`size_t` 参数没有名称，以防止编译器抱怨其未被使用；请参见条目 6。）placement new 是标准 C++ 库的一部分。要使用 placement new，你只需 `#include <new>`（或者，如果你的编译器尚不支持新式头文件名，则使用 `<new.h>`）。

如果我们暂时放下 placement new，就会发现 `new` 运算符与 `operator new` 之间的关系，尽管在术语上可能令人困惑，但在概念上是简单直接的。如果你想在堆上创建对象，请使用 `new` 运算符。它既分配内存，又为对象调用构造函数。如果你只想分配内存，请调用 `operator new`；不会调用构造函数。如果你想自定义创建堆对象时进行的内存分配，请编写你自己的 `operator new` 版本并使用 `new` 运算符；它将自动调用你自定义的 `operator new` 版本。如果你想在已经拥有指针的内存中构造对象，请使用 placement `new`。

#### 删除与内存释放

为避免资源泄漏，每一次动态分配都必须配对进行相等且相反的释放。函数 `operator delete` 与内置 `delete` 运算符的关系，就像 `operator new` 与 `new` 运算符的关系一样。当你写类似这样的代码时，

```cpp
string *ps;
...
delete ps;          // use the delete operator
```

你的编译器必须生成代码，既要析构 `ps` 指向的对象，又要释放该对象所占用的内存。

内存释放由 `operator delete` 函数执行，该函数通常声明如下：

```cpp
void operator delete(void *memoryToBeDeallocated);
```

因此，

```cpp
delete ps;
```

会导致编译器生成大致对应以下内容的代码：

```cpp
ps->~string();      // call the object's dtor
operator delete(ps); // deallocate the memory
                        // the object occupied
```

这的一个含义是，如果你只想处理原始的未初始化内存，应该完全绕过 `new` 和 `delete` 运算符。相反，你应该调用 `operator new` 来获取内存，并调用 `operator delete` 将其归还给系统：

```cpp
void *buffer =      // allocate enough
operator new(50*sizeof(char)); // memory to hold 50
                                    // chars; call no ctors
...
operator delete(buffer); // deallocate the memory;
                             // call no dtors
```

这是调用 `malloc` 和 `free` 的 C++ 等价写法。

如果你使用 placement new 在某些内存中创建对象，应该避免对该内存使用 `delete` 运算符。这是因为 `delete` 运算符会调用 `operator delete` 来释放内存，但包含该对象的内存最初并不是由 `operator new` 分配的；placement new 只是返回了传递给它的指针。谁知道那个指针来自哪里？相反，你应该通过显式调用对象的析构函数来撤销构造函数的效果：

```cpp
// functions for allocating and deallocating memory in
// shared memory
void * mallocShared(size_t size);
void freeShared(void *memory);

void *sharedMemory = mallocShared(sizeof(Widget));
Widget *pw = // as above,
             constructWidgetInBuffer(sharedMemory, 10); // placement
                                                      // new is used

...

delete pw;        // undefined! sharedMemory came from
                  // mallocShared, not operator new

pw->~Widget();    // fine, destructs the Widget pointed to
                  // by pw, but doesn't deallocate the
                  // memory containing the Widget

freeShared(pw);   // fine, deallocates the memory pointed
                  // to by pw, but calls no destructor
```

正如本示例所示，如果传递给 placement new 的原始内存本身也是动态分配的（通过一些非传统的手段），如果你希望避免内存泄漏，仍然必须释放该内存。

#### 数组

到目前为止一切都好，但还有更多内容。我们迄今为止考察的一切都只涉及单个对象。那数组分配呢？这里会发生什么？

```cpp
string *ps = new string[10]; // allocate an array of
                             // objects
```

此处使用的 `new` 仍然是 `new` 运算符，但由于正在创建数组，`new` 运算符的行为与单个对象创建的情况略有不同。首先，内存不再由 `operator new` 分配。相反，它由数组分配的等效函数分配，该函数称为 `operator new[]`（通常称为“数组 new”）。与 `operator new` 类似，`operator new[]` 也可以被重载。这使你能够以控制单个对象内存分配的同样方式来控制数组的内存分配。

（`operator new[]` 是 C++ 中相对较新的特性，因此你的编译器可能尚不支持它。如果不支持，则会使用全局版本的 `operator new` 为每个数组分配内存，而不考虑数组中对象的类型。在这样的编译器下自定义数组内存分配是一项艰巨的任务，因为这要求你重写全局 `operator new`。这不是一项可以轻率着手的工作。默认情况下，全局 `operator new` 负责处理程序中所有的动态内存分配，因此对其行为的任何更改都会产生显著且广泛的影响。此外，只有一个具有“正常”签名（即仅接受单个 `size_t` 参数）的全局 `operator new`，因此如果你决定将其据为己有，你的软件将立即与任何做出相同决定的库不兼容。（另请参见条目 27。）基于这些考虑，对于缺乏对 `operator new[]` 支持的编译器，自定义数组内存管理通常不是一个合理的设计决策。）

`new` 运算符对数组和对象表现不同的第二种方式在于它进行构造函数调用的次数。对于数组，必须为数组中的每个对象调用构造函数：

```cpp
string *ps =             // call operator new[] to allocate
    new string[10];      // memory for 10 string objects,
                             // then call the default string
                             // ctor for each array element
```

同样，当对数组使用 `delete` 运算符时，它会为每个数组元素调用析构函数，然后调用 `operator delete[]` 来释放内存：

```cpp
delete [] ps;            // call the string dtor for each
                             // array element, then call
                             // operator delete[] to
                             // deallocate the array's memory
```

正如你可以替换或重载 `operator delete` 一样，你也可以替换或重载 `operator delete[]`。但是，关于它们如何重载有一些限制；有关详细信息，请参阅一本好的 C++ 参考书。（关于好的 C++ 参考书的建议，请参见第 285 页开始的推荐列表。）

总而言之，`new` 和 `delete` 运算符是内置的，不受你控制，但它们调用的内存分配和释放函数则不是。当你考虑自定义 `new` 和 `delete` 运算符的行为时，请记住，你实际上无法做到这一点。你可以修改它们执行操作的方式，但它们执行的操作是由语言固定的。





## 异常

将异常添加到 C++ 中会改变事物。深刻地。彻底地。可能令人不安地。例如，使用原始、裸指针变得有风险。资源泄漏的机会数量增加。编写按我们期望方式行为的构造函数和析构函数变得更加困难。必须特别小心，以防止程序执行突然停止。可执行文件和库通常会增大体积并降低速度。

而这些只是我们知道的事情。C++ 社区关于使用异常编写程序还有很多不知道的地方，包括大部分如何正确地做到这一点。目前还没有对一套技术达成一致，当常规应用时，这套技术能导致在抛出异常时表现可预测且可靠的软件。（有关涉及的一些问题的见解，请参见我在第 287 页提到的 Tom Cargill 的文章。）

我们至少知道这一点：在存在异常时表现良好的程序，之所以如此，是因为它们经过设计，而非碰巧如此。异常安全的程序并非偶然创建。一个未针对异常进行设计的程序在存在异常时表现良好的机会，大约等于一个未针对多线程执行进行设计的程序在存在多个控制线程时表现良好的机会：大约为零。

既然如此，为什么要使用异常？自 C 语言发明以来，错误代码对 C 程序员来说一直足够，所以为什么要费心使用异常，尤其是如果它们像我说的那样有问题呢？答案很简单：异常不能被忽略。如果函数通过设置状态变量或返回错误代码来发出异常情况信号，就无法保证函数的调用者会检查该变量或查看代码。结果，执行可能会在遇到该情况很久之后继续。然而，如果函数通过抛出异常来发出该情况信号，并且该异常未被捕获，程序执行将立即停止。

这是 C 程序员只能通过使用 setjmp 和 longjmp 才能接近的行为。但是 longjmp 在与 C++ 一起使用时表现出一个严重的缺陷：当它调整堆栈时，未能为局部对象调用析构函数。大多数 C++ 程序依赖于调用此类析构函数，因此 setjmp 和 longjmp 是真实异常的糟糕替代品。如果你需要一种无法被忽略的发出异常情况信号的方式，并且你必须确保在搜索堆栈以查找可以处理异常情况的代码时调用局部析构函数，你需要 C++ 异常。就这么简单。

由于我们关于使用异常编程还有很多要学习，接下来的 Items 构成了一份编写异常安全软件的不完整指南。尽管如此，它们为任何在 C++ 中使用异常的人介绍了重要的注意事项。通过遵循下面材料中的指导，你将提高所编写软件的正确性、健壮性和效率，并将避开使用异常时常见的许多问题。

### Item 9: 使用析构函数防止资源泄漏。

向指针说再见。承认吧：你其实从来就不太喜欢它们。

好吧，你不必向所有指针说再见，但你确实需要向用于操作局部资源的指针说 sayonara。例如，假设你正在为“可爱小动物庇护所”编写软件，该组织为小狗和小猫寻找家庭。庇护所每天都会创建一个包含当天安排的领养信息的文件，你的工作是编写一个程序来读取这些文件，并对每个领养进行适当处理。

处理此任务的一个合理方法是定义一个抽象基类 ALA（“可爱小动物”），以及针对小狗和小猫的具体派生类。虚函数 processAdoption 处理必要的物种特定处理：

![](img/cf6caacae3d358edd9446ba5c4af14fa_61_0.png)

```
class ALA {
public:
    virtual void processAdoption() = 0;
    ...
};
class Puppy: public ALA {
public:
    virtual void processAdoption();
    ...
};
class Kitten: public ALA {
public:
    virtual void processAdoption();
    ...
};
```

你需要一个函数，它可以从文件中读取信息，并根据文件中的信息生成一个 Puppy 对象或一个 Kitten 对象。这是虚拟构造函数的完美工作，这是 Item 25 中描述的一种函数。就我们在此的目的而言，函数的声明就是我们需要的全部：

```
// read animal information from s, then return a pointer
// to a newly allocated object of the appropriate type
ALA * readALA(istream& s);
```

你的程序核心很可能是一个如下所示的函数：

```
void processAdoptions(istream& dataSource)
{
    while (dataSource) { // while there's data
        ALA *pa = readALA(dataSource); // get next animal
        pa->processAdoption(); // process adoption
        delete pa; // delete object that
        // readALA returned
    }
}
```

此函数遍历 dataSource 中的信息，并在过程中处理每个条目。唯一稍微棘手的地方是需要记住在每次迭代结束时删除 pa。这是必要的，因为 readALA 每次被调用时都会创建一个新的堆对象。如果不调用 delete，循环将包含资源泄漏。

现在考虑如果 pa->processAdoption 抛出异常会发生什么。processAdoptions 未能捕获异常，因此异常将传播到 processAdoptions 的调用者。在这样做时，processAdoptions 中对 pa->processAdoption 的调用之后的所有语句都将被跳过，这意味着 pa 永远不会被删除。结果，每当 pa->processAdoption 抛出异常时，processAdoptions 都包含资源泄漏。

堵住泄漏足够简单，

```
void processAdoptions(istream& dataSource)
{
    while (dataSource) {
        ALA *pa = readALA(dataSource);
        try {
            pa->processAdoption();
        } catch (...) {        // catch all exceptions
            delete pa;         // avoid resource leak when an
                               // exception is thrown
            throw;             // propagate exception to caller
        }
        delete pa;             // avoid resource leak when no
                               // exception is thrown
    }
}
```

但随后你必须在代码中到处都是 try 和 catch 块。更重要的是，你被迫复制对正常和异常控制路径都通用的清理代码。在此情况下，必须复制对 delete 的调用。像所有复制的代码一样，这既令人烦躁又难以维护，但也感觉不对。无论我们是通过正常返回还是通过抛出异常离开 processAdoptions，我们都需要删除 pa，那么为什么必须在不止一个地方说出来呢？

如果我们能以某种方式将必须始终执行的清理代码移动到 processAdoptions 中局部对象的析构函数中，就不必这样做。这是因为局部对象在离开函数时总是会被销毁，无论该函数以何种方式退出。（此规则的唯一例外是当你调用 longjmp 时，而 longjmp 的这一缺陷正是 C++ 最初支持异常的主要原因。）因此，我们真正关心的是将 processAdoptions 中的 delete 移动到 processAdoptions 中局部对象的析构函数中。

解决方案是用一个表现得像指针的对象来替换指针 pa。这样，当指针类对象被（自动）销毁时，我们可以让其析构函数调用 delete。表现得像指针但功能更多的对象称为智能指针，如 Item 28 所述，你可以让指针类对象变得非常智能。在此情况下，我们不需要特别聪明的指针，我们只需要一个


像指针一样的对象，当该指针类对象超出作用域时，它知道足够多的信息来删除其所指向的对象。

为这类对象编写类并不困难，但我们无需如此。标准C++库中包含一个名为auto_ptr的类模板，它正好实现了我们想要的功能。每个auto_ptr类在其构造函数中获取指向堆对象的指针，并在其析构函数中删除该对象。精简到这些基本功能后，auto_ptr如下所示：

```
template<class T>
class auto_ptr {
public:
    auto_ptr(T *p = 0): ptr(p) { } // save ptr to object
    ~auto_ptr() { delete ptr; } // delete ptr to object
private:
    T *ptr; // raw ptr to object
};
```

标准版本的auto_ptr要复杂得多，而这个精简版的实现不适合实际使用†（我们必须至少添加Item 28中讨论的拷贝构造函数、赋值运算符和模拟指针的函数），但其背后的概念应该很清楚：使用auto_ptr对象代替原始指针，你就不必担心堆对象没有被删除，即使抛出异常也无需担心。（因为auto_ptr析构函数使用单对象形式的delete，auto_ptr不适合用于指向对象数组的指针。如果你想要一个类似auto_ptr的数组模板，你将不得不自己编写。不过，在这种情况下，使用vector而不是数组通常是一个更好的设计决策。）

使用auto_ptr对象代替原始指针，processAdoptions如下所示：

```
void processAdoptions(istream& dataSource)
{
    while (dataSource) {
        auto_ptr<ALA> pa(readALA(dataSource));
        pa->processAdoption();
    }
}
```

这个版本的processAdoptions与原版只有两处不同。首先，pa被声明为auto_ptr<ALA>对象，而不是原始ALA*指针。其次，循环末尾没有delete语句。仅此而已。其他一切都相同，因为除了销毁之外，auto_ptr对象的行为就像普通指针一样。简单，对吧？

auto_ptr背后的理念——使用对象来存储需要自动释放的资源，并依赖该对象的析构函数来释放它——不仅适用于基于指针的资源。考虑GUI应用程序中一个需要创建窗口以显示某些信息的函数：

```
// this function may leak resources if an exception
// is thrown
void displayInfo(const Information& info)
{
    WINDOW_HANDLE w(createWindow());
    display info in window corresponding to w;
    destroyWindow(w);
}
```

许多窗口系统具有类似C的接口，使用createWindow和destroyWindow等函数来获取和释放窗口资源。如果在显示w中的信息过程中抛出异常，w所代表的窗口将像任何其他动态分配的资源一样丢失。

解决方案与之前相同。创建一个类，其构造函数和析构函数获取并释放资源：

```
// class for acquiring and releasing a window handle
class WindowHandle {
public:
    WindowHandle(WINDOW_HANDLE handle) : w(handle) {}
    ~WindowHandle() { destroyWindow(w); }
    operator WINDOW_HANDLE() { return w; } // see below
private:
    WINDOW_HANDLE w;

    // The following functions are declared private to prevent
    // multiple copies of a WINDOW_HANDLE from being created.
    // See Item 28 for a discussion of a more flexible approach.
    WindowHandle(const WindowHandle&);
    WindowHandle& operator=(const WindowHandle&);
};
```

这看起来就像auto_ptr模板，只是赋值和拷贝被明确禁止，并且有一个隐式转换运算符可以用于将WindowHandle转换为WINDOW_HANDLE。这种能力对于WindowHandle对象的实际应用至关重要，因为这意味着你可以在几乎任何通常使用原始WINDOW_HANDLE的地方使用WindowHandle。（但是，请参见Item 5，了解为什么你通常应该对隐式类型转换运算符保持警惕。）

有了WindowHandle类，我们可以按如下方式重写displayInfo：

```
// this function avoids leaking resources if an
// exception is thrown
void displayInfo(const Information& info)
{
    WindowHandle w(createWindow());
    display info in window corresponding to w;
}
```

即使在displayInfo内部抛出异常，由createWindow创建的窗口也将始终†被销毁。

通过遵循资源应封装在对象内部的规则，你通常可以在存在异常的情况下避免资源泄漏。但是，如果在获取资源的过程中抛出异常（例如，在资源获取类的构造函数中），会发生什么？如果在自动销毁此类资源期间抛出异常，会发生什么？构造函数和析构函数是否需要特殊技术？确实需要，你可以在Items 10和11中阅读相关内容。

### Item 10：防止构造函数中的资源泄漏。

想象你正在为多媒体通讯录开发软件。这样的通讯录除了存储姓名、地址和电话号码等常规文本信息外，还可能存储该人的照片和声音（可能提供其姓名的正确发音）。

要实现该通讯录，你可能会提出如下设计：

```
class Image {
    public:     // for image data
        Image(const string& imageDataFileName);
    ...
};

class AudioClip {     // for audio data
    public:
        AudioClip(const string& audioDataFileName);
    ...
};

class PhoneNumber { ... };     // for holding phone numbers
```

† 好吧，几乎总是如此。如果异常未被捕获，程序将终止。在这种情况下，无法保证局部对象（例如示例中的w）的析构函数会被调用。有些编译器会调用，有些则不会。这两种行为都是有效的。

```cpp
class BookEntry {
public:
    BookEntry(const string& name,
              const string& address = "",
              const string& imageFileName = "",
              const string& audioClipFileName = "");
    ~BookEntry();
    // phone numbers are added via this function
    void addPhoneNumber(const PhoneNumber& number);
    ...
private:
    string theName;
    string theAddress;
    list<PhoneNumber> thePhones;
    Image *theImage;
    AudioClip *theAudioClip;
};
```

每个BookEntry都必须有姓名数据，因此你将其作为构造函数参数（参见Item 4），但其他字段——该人的地址以及包含图像和音频数据的文件名——是可选的。注意使用list类来存储该人的电话号码。这是标准C++库中包含的几个容器类之一（参见Item 35）。

编写BookEntry构造函数和析构函数的一种直接方法如下：

```cpp
BookEntry::BookEntry(const string& name,
                     const string& address,
                     const string& imageFileName,
                     const string& audioClipFileName)
: theName(name), theAddress(address),
  theImage(0), theAudioClip(0)
{
    if (imageFileName != "") {
        theImage = new Image(imageFileName);
    }
    if (audioClipFileName != "") {
        theAudioClip = new AudioClip(audioClipFileName);
    }
}
BookEntry::~BookEntry()
{
    delete theImage;
    delete theAudioClip;
}
```

构造函数将指针`theImage`和`theAudioClip`初始化为null，然后如果相应的参数是非空字符串，则使它们指向实际对象。析构函数删除这两个指针，从而确保`BookEntry`对象不会导致资源泄漏。因为C++保证删除空指针是安全的，`BookEntry`的析构函数不需要在删除前检查指针是否实际指向某个对象。

这里看起来一切都很好，在正常情况下一切都很好，但在异常情况下——在*异常条件*下——情况根本不好。

考虑如果在`BookEntry`构造函数的这部分执行期间抛出异常会发生什么：

```
if (audioClipFileName != "")
{
    theAudioClip = new AudioClip(audioClipFileName);
}
```

异常可能是因为`operator new`（参见Item 8）无法为`AudioClip`对象分配足够内存而引起的。也可能是因为`AudioClip`构造函数本身抛出异常。无论异常的原因是什么，如果在`BookEntry`构造函数中抛出异常，它将传播到创建`BookEntry`对象的位置。

现在，如果在`theAudioClip`应该指向的对象创建期间抛出异常（从而将控制权转移出`BookEntry`构造函数），谁来删除`theImage`已经指向的对象？显而易见的答案是`BookEntry`的析构函数，但显而易见的答案是错误的。`BookEntry`的析构函数永远不会被调用。永远不会。

C++只销毁*完全构造*的对象，并且在构造函数运行完成之前，对象不是完全构造的。因此，如果`BookEntry`对象`b`作为局部对象创建，

```
void testBookEntryClass()
{
    BookEntry b("Addison-Wesley Publishing Company",
                "One Jacob Way, Reading, MA 01867");
    ...
}
```

并且在构造`b`期间抛出异常，`b`的析构函数不会被调用。此外，如果你试图通过在堆上分配`b`并在抛出异常时调用`delete`来亲自处理，


```cpp
void testBookEntryClass()
{
    BookEntry *pb = 0;

    try {
        pb = new BookEntry("Addison-Wesley Publishing Company",
                           "One Jacob Way, Reading, MA 01867");
        ...
    } catch (...) {        // catch all exceptions
        delete pb;         // delete pb when an
                           // exception is thrown
        throw;             // propagate exception to
                           // caller
    }
    delete pb;             // delete pb normally
}
```

你会发现，在BookEntry的构造函数内部分配的Image对象仍然会丢失，因为除非new操作成功，否则不会对pb进行赋值。如果BookEntry的构造函数抛出异常，pb将是空指针，因此在catch块中删除它除了让你自己感觉好受些之外什么也不做。使用智能指针类auto_ptr<BookEntry>（参见第9条）而不是原始BookEntry*也无济于事，因为除非new操作成功，否则仍然不会对pb进行赋值。

C++拒绝为尚未完全构造的对象调用析构函数是有原因的，这并非仅仅是为了给你制造困难。这是因为在许多情况下，这样做是毫无意义的——甚至可能是有害的。如果在一个尚未完全构造的对象上调用析构函数，析构函数怎么知道该做什么呢？唯一能让它知道的办法，就是给每个对象添加一些位，指示构造函数执行了多少。然后析构函数可以检查这些位，并（也许）弄清楚该采取什么操作。这种记账工作会减慢构造函数的速度，并且也会让每个对象变得更大。C++避免了这种开销，但你要付出的代价是，部分构造的对象不会被自动销毁。

由于C++不会清理在构造过程中抛出异常的对象，你必须设计构造函数，使其能够自行清理。通常，这只需捕获所有可能的异常，执行一些清理代码，然后重新抛出异常，使其继续传播。这种策略可以这样融入BookEntry构造函数中：

```cpp
BookEntry::BookEntry(const string& name,
                     const string& address,
                     const string& imageFileName,
                     const string& audioClipFileName)
    : theName(name), theAddress(address),
      theImage(0), theAudioClip(0)
{
    try {                       // this try block is new
        if (imageFileName != "") {
            theImage = new Image(imageFileName);
        }
        if (audioClipFileName != "") {
            theAudioClip = new AudioClip(audioClipFileName);
        }
    }
    catch (...) {               // catch any exception
        delete theImage;        // perform necessary
        delete theAudioClip;    // cleanup actions
        throw;                  // propagate the exception
    }
}
```

无需担心BookEntry的非指针数据成员。数据成员在类的构造函数被调用之前会自动初始化，因此如果BookEntry构造函数体开始执行，对象的theName、theAddress和thePhones数据成员已经完全构造。作为完全构造的对象，这些数据成员即使在BookEntry构造函数中出现异常也会被自动销毁。当然，如果这些对象的构造函数调用可能抛出异常的函数，那些构造函数必须担心在允许异常传播之前捕获异常并执行必要的清理工作。

你可能已经注意到，BookEntry的catch块中的语句与BookEntry析构函数中的语句几乎相同。这里的代码重复和其他地方一样不可接受，因此最好的结构方式是将公共代码移至一个私有辅助函数中，并让构造函数和析构函数都调用它：

```cpp
class BookEntry {
public:
    ...
private:
    ...
    void cleanup();             // common cleanup statements
};
```

† 前提是，再次强调，异常被捕获。

```cpp
void BookEntry::cleanup()
{
    delete theImage;
    delete theAudioClip;
}
```

```cpp
BookEntry::BookEntry( const string& name,
                      const string& address,
                      const string& imageFileName,
                      const string& audioClipFileName)
    : theName(name), theAddress(address),
      theImage(0), theAudioClip(0)
{
    try {
        ...       // as before
    }
    catch(...) {  // release resources
        cleanup();
        throw;    // propagate exception
    }
}
```

```cpp
BookEntry::~BookEntry()
{
    cleanup();
}
```

这很好，但这并没有让问题告一段落。让我们假设我们稍微不同地设计BookEntry类，使theImage和theAudioClip成为常量指针：

```cpp
class BookEntry {
public:
    ...       // as above
private:
    ...
    Image * const theImage;      // pointers are now
    AudioClip * const theAudioClip; // const
};
```

这样的指针必须通过BookEntry构造函数的成员初始化列表进行初始化，因为没有其他方法可以给const指针赋值。一种常见的诱惑是像这样初始化theImage和theAudioClip。

```cpp
// an implementation that may leak resources if an
// exception is thrown.
BookEntry::BookEntry(const string& name,
    const string& address,
    const string& imageFileName,
    const string& audioClipFileName)
: theName(name), theAddress(address),
    theImage(imageFileName != ""
    ? new Image(imageFileName)
    : 0),
    theAudioClip(audioClipFileName != ""
    ? new AudioClip(audioClipFileName)
    : 0)
{}
```

但这会导致我们最初想要消除的问题：如果在初始化theAudioClip期间抛出异常，theImage所指向的对象永远不会被销毁。此外，我们无法通过在构造函数中添加try和catch块来解决这个问题，因为try和catch语句以及成员初始化列表只允许表达式。（这就是为什么我们在初始化theImage和theAudioClip时不得不使用?:语法。）

尽管如此，在异常从构造函数传播出去之前执行清理工作的唯一方法就是捕获这些异常，因此如果我们无法将try和catch放入成员初始化列表中，就必须将它们放在其他地方。一种可能性是将它们放在私有成员函数中，这些函数返回用于初始化theImage和theAudioClip的指针：

```cpp
class BookEntry {
public:
    ...    // as above
private:
    ...    // data members as above
    Image * initImage(const string& imageFileName);
    AudioClip * initAudioClip(const string& audioClipFileName);
};
BookEntry::BookEntry(const string& name,
    const string& address,
    const string& imageFileName,
    const string& audioClipFileName)
: theName(name), theAddress(address),
    theImage(initImage(imageFileName)),
    theAudioClip(initAudioClip(audioClipFileName))
{}
```

```cpp
// theImage is initialized first, so there is no need to
// worry about a resource leak if this initialization
// fails. This function therefore handles no exceptions
Image * BookEntry::initImage(const string& imageFileName)
{
    if (imageFileName != "") return new Image(imageFileName);
    else return 0;
}
```

```cpp
// theAudioClip is initialized second, so it must make
// sure theImage's resources are released if an exception
// is thrown during initialization of theAudioClip. That's
// why this function uses try...catch.
AudioClip * BookEntry::initAudioClip(const string& audioClipFileName)
{
    try {
        if (audioClipFileName != "") {
            return new AudioClip(audioClipFileName);
        }
        else return 0;
    }
    catch (...) {
        delete theImage;
        throw;
    }
}
```

这完全合规，甚至解决了我们一直努力要克服的问题。缺点是，从概念上属于构造函数的代码现在分散在多个函数中，这会带来维护上的麻烦。

更好的解决方案是采纳第9条的建议，将theImage和theAudioClip所指向的对象视为由局部对象管理的资源。这种方案利用了以下事实：theImage和theAudioClip都是指向动态分配对象的指针，并且当指针本身消失时，这些对象应该被删除。这正是auto_ptr类（参见第9条）设计所针对的一组条件。因此，我们可以将theImage和theAudioClip的原始指针类型更改为它们的auto_ptr等价类型：

```cpp
class BookEntry {
public:
    ...    // as above
private:
    ...
    const auto_ptr<Image> theImage;    // these are now
    const auto_ptr<AudioClip> theAudioClip;    // auto_ptr objects
};
```



这样做可以使 BookEntry 的构造函数在存在异常时具有泄漏安全性，并且它允许我们使用成员初始化列表来初始化 theImage 和 theAudioClip：

```cpp
BookEntry::BookEntry(const string& name,
             const string& address,
             const string& imageFileName,
             const string& audioClipFileName)
    : theName(name), theAddress(address),
      theImage (imageFileName != ""
        ? new Image(imageFileName)
        : 0),
      theAudioClip(audioClipFileName != ""
        ? new AudioClip(audioClipFileName)
        : 0)
{ }
```

在这种设计中，如果在初始化 theAudioClip 时抛出异常，theImage 已经是一个完全构造的对象，因此它会自动被销毁，就像 theName、theAddress 和 thePhones 一样。此外，因为 theImage 和 theAudioClip 现在是对象，当包含它们的 BookEntry 对象被销毁时，它们也会自动被销毁。因此，无需手动删除它们指向的内容。这大大简化了 BookEntry 的析构函数：

```cpp
BookEntry::~BookEntry()    // nothing to do!
{ }
```

这意味着你可以完全消除 BookEntry 的析构函数。

归根结底就是：如果你用相应的 auto_ptr 对象替换指针类成员，你就能在存在异常时增强构造函数对资源泄漏的防御能力，消除在析构函数中手动释放资源的需求，并允许 const 成员指针以与非 const 指针相同优雅的方式进行处理。

处理构造过程中可能出现异常的情况可能很棘手，但 auto_ptr（以及类似 auto_ptr 的类）可以消除大部分繁琐工作。使用它们留下的代码不仅易于理解，而且在面对异常时也很健壮。

### Item 11：防止异常离开析构函数。

析构函数被调用有两种情况。第一种是在“正常”条件下销毁对象，例如，当对象超出作用域或被显式删除时。第二种是在异常传播的栈展开阶段，由异常处理机制销毁对象时。

既然如此，调用析构函数时异常可能处于活动状态，也可能不处于活动状态。遗憾的是，无法从析构函数内部区分这两种情况。† 因此，你必须在保守假设异常处于活动状态的前提下编写析构函数，因为如果在另一个异常处于活动状态时，由于异常导致控制离开析构函数，C++ 会调用 terminate 函数。该函数正如其名称所暗示的那样：它会终止程序的执行。而且，它会立即终止：甚至连局部对象都不会被销毁。

例如，考虑一个用于监控在线计算机会话的 Session 类，即从登录到登出期间发生的事情。每个 Session 对象都会记录其创建和销毁的日期和时间：

```cpp
class Session {
public:
    Session();
    ~Session();
    ...
private:
    static void logCreation(Session *objAddr);
    static void logDestruction(Session *objAddr);
};
```

函数 logCreation 和 logDestruction 分别用于记录对象的创建和销毁。因此，我们可能会期望可以像这样编写 Session 的析构函数：

```cpp
Session::~Session() {
    logDestruction(this);
}
```

这看起来没问题，但考虑一下如果 logDestruction 抛出异常会发生什么。该异常不会在 Session 的析构函数中被捕获，因此会传播到该析构函数的调用者。但是，如果析构函数本身是因为抛出了其他异常而被调用的，那么 terminate 函数会自动被调用，这会让你的程序立即停止运行。

在许多情况下，这并不是你希望发生的事情。Session 对象的销毁无法被记录可能很不幸，甚至可能是极大的不便，但程序无法继续运行真的那么可怕吗？如果不是，你就必须阻止 logDestruction 抛出的异常从 Session 的析构函数中传播出去。做到这一点的唯一方法是使用 try 和 catch 块。一种天真的尝试可能是这样的：

```cpp
Session::~Session()
{
  try {
    logDestruction(this);
  }
  catch (...) {
    cerr << "Unable to log destruction of Session object "
         << "at address "
         << this
         << ".\n";
  }
}
```

但这可能比我们原来的代码并不更安全。如果 catch 块中对 operator<< 的调用之一导致抛出异常，我们就回到了原点，异常从 Session 析构函数中传播出去。

我们总可以在 catch 块内部放置一个 try 块，但这似乎有点过分。相反，如果 logDestruction 抛出异常，我们就干脆放弃记录 Session 的销毁：

```cpp
Session::~Session()
{
  try {
    logDestruction(this);
  }
  catch (...) {}
}
```

catch 块看起来什么都不做，但表象可能具有欺骗性。该块防止从 logDestruction 抛出的异常传播到 Session 析构函数之外。它只需要做到这一点。现在我们可以放心了，因为如果 Session 对象作为栈展开的一部分被销毁，terminate 不会被调用。

不允许异常从析构函数传播出去的第二个原因是，这是一种不良做法。如果从析构函数抛出异常且未在其中捕获，该析构函数将无法运行完成。（它会在抛出异常的地方停止。）如果析构函数没有运行完成，它就不会完成所有应该做的事情。例如，考虑 Session 类的一个修改版本，其中会话的创建启动数据库事务，而会话的终止结束该事务：

```cpp
Session::Session()
{
    logCreation(this); // exceptions
    startTransaction(); // start DB transaction
}
Session::~Session()
{
    logDestruction(this);
    endTransaction(); // end DB transaction
}
```

在这里，如果 logDestruction 抛出异常，Session 构造函数中启动的事务将永远不会结束。在这种情况下，我们可能可以重新排序 Session 析构函数中的函数调用来消除问题，但如果 endTransaction 可能抛出异常，我们别无选择，只能使用 try 和 catch 块。

因此，我们有两个充分的理由来防止异常从析构函数传播出去。首先，它可以防止在异常传播的栈展开阶段调用 terminate。其次，它有助于确保析构函数始终完成所有应该完成的事情。每个论据本身都很有说服力，但合在一起，论据就无懈可击了。

### Item 12：了解抛出异常与传递参数或调用虚函数的区别。

声明函数参数的语法与 catch 子句的语法几乎相同：

```cpp
class Widget { ... }; // some class; it makes no
// difference what it is

void f1(Widget w); // all these functions
void f2(Widget& w); // take parameters of
void f3(const Widget& w); // type Widget, Widget&, or
void f4(Widget *pw); // Widget*

void f5(const Widget *pw);

catch (Widget w) ... // all these catch clauses
catch (Widget& w) ... // catch exceptions of
catch (const Widget& w) ... // type Widget, Widget&, or
catch (const Widget *pw) ... // Widget*
```

你可能会因此认为，将异常从 throw 位置传递到 catch 子句基本上与将参数从函数调用位置传递到函数参数是一样的。诚然，有一些相似之处，但也存在显著差异。

让我们先从相似之处开始。函数参数和异常都可以按值、按引用或按指针传递。然而，传递参数和异常时发生的情况却截然不同。这种差异源于这样一个事实：当你调用函数时，控制最终会返回到调用位置（除非函数未能返回），但当你抛出异常时，控制不会返回到 throw 位置。

考虑一个既将 Widget 作为参数传递，又将 Widget 作为异常抛出的函数：

```cpp
// function to read the value of a Widget from a stream
istream& operator>>(istream& s, Widget& w);

void passAndThrowWidget()
{
    Widget localWidget;

    cin >> localWidget;    // pass localWidget to operator>>

    throw localWidget;     // throw localWidget as an exception
}
```

当 localWidget 传递给 operator>> 时，不会进行复制。相反，operator>> 内部的引用 w 绑定到 localWidget，对 w 的任何操作实际上都是对 localWidget 的操作。当 localWidget 作为异常抛出时，情况就不同了。无论异常是按值还是按引用捕获（它不能按指针捕获——那会是类型不匹配），都会制作 localWidget 的副本，并且是副本被传递给 catch 子句。情况必须如此，因为一旦控制离开 passAndThrowWidget，localWidget 就会超出作用域，当 localWidget 超出作用域时，其析构函数会被调用。如果 localWidget 本身被传递给 catch 子句，子句将接收到一个已销毁的 Widget，一个 ex-Widget，一个 former Widget，一个曾经是但不再是 Widget 的残骸。那将没有用处，这就是为什么 C++ 规定作为异常抛出的对象会被复制。

即使被抛出的对象不面临被销毁的危险，这种复制也会发生。例如，如果 passAndThrowWidget 将 localWidget 声明为 static，

```cpp
void passAndThrowWidget()
{
    static Widget localWidget;    // this is now static; it
                                  // will exist until the
                                  // end of the program
}
```



```
cin >> localWidget;        // this works as before
                                 throw localWidget;        // a copy of localWidget is
}                          // still made and thrown
```

当抛出异常时，localWidget 的副本仍会被创建。这意味着即使异常是通过引用捕获的，catch 块也无法修改 localWidget：它只能修改 localWidget 的副本。对异常对象的这种强制复制有助于解释参数传递与抛出异常之间的另一个区别：后者通常比前者慢得多（参见第 15 条）。

当对象被复制以用作异常时，复制操作由对象的拷贝构造函数执行。这个拷贝构造函数是对象静态类型对应的类中的那个，而不是其动态类型。例如，请考虑 passAndThrowWidget 的略作修改的版本：

```
class Widget { ... };
class SpecialWidget: public Widget { ... };
void passAndThrowWidget()
{
    SpecialWidget localSpecialWidget;
    ...
    Widget& rw = localSpecialWidget;   // rw refers to a
                                       // SpecialWidget
    throw rw;                          // this throws an
                                       // exception of type
                                       // Widget!
}
```

这里抛出的是 Widget 异常，尽管 rw 指向的是一个 SpecialWidget。这是因为 rw 的静态类型是 Widget，而不是 SpecialWidget。编译器并不关心 rw 实际指向的是一个 SpecialWidget：它们只关心 rw 的静态类型。这种行为可能不是你想要的，但它与 C++ 中复制对象的所有其他情况保持一致。复制始终基于对象的静态类型（但请参见第 25 条，了解一种基于对象动态类型进行复制的技术）。

异常是其他对象的副本这一事实会影响你从 catch 块中传播异常的方式。请考虑以下两个 catch 块，乍一看它们似乎做的是同一件事：

```
catch (Widget& w)     // catch Widget exceptions
{
  ...                 // handle the exception
  throw;              // rethrow the exception so it
}                     // continues to propagate
catch (Widget& w)     // catch Widget exceptions
{
  ...                 // handle the exception
  throw w;            // propagate a copy of the
}                     // caught exception
```

这两个块之间的唯一区别是，第一个块重新抛出当前异常，而第二个块抛出当前异常的一个新副本。暂不考虑额外复制操作的性能开销，这两种方法之间有区别吗？

有区别。第一个块重新抛出 *当前* 异常，无论其类型如何。特别是，如果最初抛出的异常类型是 `SpecialWidget`，第一个块将传播一个 `SpecialWidget` 异常，尽管 `w` 的静态类型是 `Widget`。这是因为重新抛出异常时不会进行复制。第二个 `catch` 块抛出一个 *新* 异常，它将始终是 `Widget` 类型，因为那是 `w` 的静态类型。通常，你会想要使用

```
throw;
```

语法来重新抛出当前异常，因为这绝不会改变正在传播的异常的类型。此外，这更高效，因为不需要生成新的异常对象。

（顺便说一句，为异常制作的副本是一个 *临时对象*。如第 19 条所述，这赋予了编译器将其优化掉的权利。不过，我不指望你的编译器会费那么大劲。异常本应是罕见的，因此编译器厂商投入大量精力来优化它们几乎没有意义。）

让我们来看看可以捕获 passAndThrowWidget 抛出的 Widget 异常的三种 catch 子句。它们是：

```
catch (Widget w) ...     // catch exception by value
catch (Widget& w) ...    // catch exception by
                         // reference
catch (const Widget& w) ... // catch exception by
                            // reference-to-const
```

我们立即注意到参数传递与异常传播之间的另一个区别。抛出的对象（如上所述，始终是一个临时对象）可以通过简单引用捕获；不必通过引用到 const 捕获。将临时对象传递给非 const 引用参数在函数调用中是不允许的（参见第 19 条），但在异常中是允许的。

不过，让我们暂且忽略这个区别，回到对复制异常对象的考察。我们知道，当按值传递函数参数时，我们会创建传递对象的副本，并将该副本存储在函数参数中。按值传递异常时也会发生同样的情况。因此，当我们声明这样的 catch 子句时，

```
catch (Widget w) ... // catch by value
```

我们预计要为抛出对象的创建两个副本付出代价：一个用于创建所有异常都会生成的临时对象，第二个用于将该临时对象复制到 w。同样，当按引用捕获异常时，

```
catch (Widget& w) ... // catch by reference
catch (const Widget& w) ... // also catch by reference
```

我们仍然预计要为创建异常的副本付出代价：即那个临时对象的副本。相比之下，当按引用传递函数参数时，不会进行复制。因此，抛出异常时，我们预计会构造（随后析构）比将同一个对象传递给函数多出的一个副本。

我们尚未讨论通过指针抛出异常，但通过指针抛出等同于通过指针传递。无论哪种情况，都会传递指针的副本。你需要记住的主要是不要抛出指向局部对象的指针，因为当异常离开局部对象的作用域时，该局部对象将被销毁。catch 子句随后将用指向已销毁对象的指针进行初始化。这就是强制复制规则旨在避免的行为。

对象从调用或抛出位置移动到参数或 catch 子句的方式，是参数传递与异常传播之间的一个区别。第二个区别在于调用者或抛出者与被调用者或捕获者之间构成类型匹配的条件。请考虑标准数学库中的 sqrt 函数：

```
double sqrt(double); // from <cmath> or <math.h>
```

我们可以这样确定一个整数的平方根：

```
int i;
double sqrtOfi = sqrt(i);
```

这里没有什么令人惊讶的。语言允许从 int 到 double 的隐式转换，因此在调用 sqrt 时，i 会被静默转换为 double，sqrt 的结果对应于该 double。（有关隐式类型转换的更详细讨论，请参见第 5 条。）通常，在将异常与 catch 子句匹配时，不会应用此类转换。在这段代码中，

```
void f(int value)
{
    try {
        if (someFunction()) { // if someFunction() returns
            throw value; // true, throw an int
        }
        ...
    } catch (double d) { // handle exceptions of
        ... // type double here
    }
    ...
}
```

try 块内抛出的 int 异常永远不会被接受 double 的 catch 子句捕获。该子句只捕获类型恰好为 double 的异常：不应用任何类型转换。因此，如果 int 异常未被捕获，它必须由某个其他（动态包围的）接受 int 或 int&（可能被 const 或 volatile 修饰）的 catch 子句捕获。

在将异常与 catch 子句匹配时，会应用两种转换。第一种是基于继承的转换。用于基类异常的 catch 子句也允许处理（公有）派生类类型的异常。例如，请考虑标准 C++ 库定义的异常层次结构中的诊断部分：

![](img/cf6caacae3d358edd9446ba5c4af14fa_82_0.png)





runtime_error 的 catch 子句也可以捕获 range_error、underflow_error 和 overflow_error 类型的异常，而接受根类 exception 对象的 catch 子句可以捕获该层次结构中派生的任何类型的异常。

这种基于继承的异常转换规则以常规方式适用于值、引用和指针（尽管第 13 条解释了为什么捕获值或指针通常是个坏主意）：

```
catch (runtime_error ...) // can catch errors of type
catch (runtime_error&) ... // runtime_error,
catch (const runtime_error&) ... // range_error, or
... // overflow_error

catch (runtime_error*) ... // can catch errors of type
catch (const runtime_error*) ... // runtime_error,
... // range_error*, or
... // overflow_error*
```

第二种允许的转换是从类型指针到无类型指针，因此接受 const void* 指针的 catch 子句将捕获任何指针类型的异常：

```
catch (const void*) ... // catches any exception
// that's a pointer
```

传递参数与传播异常之间的最终区别在于，catch 子句始终按其出现的顺序尝试。因此，(公有)派生类类型的异常可能由其某个基类类型的 catch 子句处理——即使与同一个 try 块关联的派生类 catch 子句也存在！例如，

```
try {
...
} catch (logic_error& ex) { // this block will catch
... // all logic_error
} // exceptions, even those
// of derived types

catch (invalid_argument& ex) { // this block can never be
... // executed, because all
// invalid_argument
// exceptions will be caught
// by the clause above
```

将这种行为与调用虚函数时发生的情况形成对比。当你调用虚函数时，被调用的函数是与调用函数的对象的动态类型最接近的类中的函数。你可以说虚函数采用“最佳匹配”算法，而异常处理遵循“先匹配”策略。如果派生类的 catch 子句出现在基类 catch 子句之后，编译器可能会警告你（有些会报错，因为这种代码在 C++ 中曾经是非法的），但你最好的做法是事先预防：永远不要在派生类的 catch 子句之前放置基类的 catch 子句。例如，上面的代码应该重新排序如下：

```
try {
    ...
}
catch (invalid_argument& ex) { // handle invalid_argument
    ...
}
catch (logic_error& ex) { // handle all other
    ... // logic_errors here
}
```

因此，将对象传递给函数或使用该对象调用虚函数，与将对象作为异常抛出，主要有三种不同之处。首先，异常对象始终会被复制；按值捕获时，它们会被复制两次。传递给函数参数的对象根本不需要复制。其次，作为异常抛出的对象所受的类型转换形式少于传递给函数的对象。最后，catch 子句按其在源代码中出现的顺序进行检查，并选择第一个能够成功的子句执行。当对象用于调用虚函数时，被选中的函数是能为对象类型提供最佳匹配的函数，即使它不是源代码中列出的第一个。

### 第 13 条：按引用捕获异常。

编写 catch 子句时，必须指定异常对象如何传递给该子句。你有三种选择，就像指定参数如何传递给函数一样：按指针、按值或按引用。

首先考虑按指针捕获。从理论上讲，这应该是实现从抛出点到 catch 子句移动异常这一始终缓慢过程的最不低效的方式（参见第 15 条）。这是因为按指针抛出是移动异常信息而不复制对象的唯一方式（参见第 12 条）。例如：

```
class exception { ... }; // from the standard C++
// library exception
// hierarchy (see Item 12)

void someFunction()
{
    static exception ex; // exception object
    ...
    throw &ex;    // throw a pointer to ex
    ...
}
void doSomething()
{
    try {
        someFunction();    // may throw an exception*
    }
    catch (exception *ex) {    // catches the exception*;
        ...    // no object is copied
    }
}
```

这看起来整洁有序，但实际并非表面那样完美。要使其正常工作，程序员必须以一种方式定义异常对象，以确保在控制离开抛出指针的函数后，这些对象仍然存在。全局对象和静态对象工作正常，但程序员很容易忘记这个约束。如果忘记了，他们通常会写出如下代码：

```
void someFunction()
{
    exception ex;    // local exception object;
                     // will be destroyed when
                     // this function's scope is
                     // exited
    ...
    throw &ex;    // throw a pointer to an
                  // object that's about to
                  // be destroyed
    ...
}
```

这比无用更糟，因为处理此异常的 catch 子句收到的是一个指向已不存在对象的指针。

另一种方法是抛出指向新堆对象的指针：

```
void someFunction()
{
    ...
    throw new exception;    // throw a pointer to a new heap-
                            // based object (and hope that
                            // operator new – see Item 8 –
                            // doesn't itself throw an
                            // exception!)
    ...
}
```

这避免了“我刚刚捕获了一个指向已销毁对象的指针”的问题，但现在 catch 子句的作者面临一个棘手的问题：他们应该删除收到的指针吗？如果异常对象在堆上分配，他们必须删除，否则会发生资源泄漏。如果异常对象没有在堆上分配，他们不得删除，否则会导致未定义的程序行为。该怎么办？

无法得知。有些客户端可能传递全局或静态对象的地址，其他客户端可能传递堆上异常的地址。因此，按指针捕获引发了哈姆莱特式的两难：删除还是不删除？这是一个没有答案的问题。你最好回避它。

此外，按指针捕获违背了语言本身确立的惯例。四个标准异常——bad_alloc（当 operator new 无法满足内存请求时抛出；参见第 8 条）、bad_cast（当向引用的 dynamic_cast 失败时抛出；参见第 2 条）、bad_typeid（当 typeid 应用于解引用的空指针时抛出）和 bad_exception（用于意外异常；参见第 14 条）——全都是对象，而非对象指针，因此无论如何你都必须按值或按引用捕获它们。

按值捕获消除了关于异常删除的问题，并适用于标准异常类型。然而，它要求每次抛出异常对象时都要复制两次（参见第 12 条）。它还引发了切片问题的幽灵，即作为基类异常捕获的派生类异常对象会被“切掉”其派生特性。这种“切片”后的对象是基类对象：它们缺少派生类数据成员，并且在它们上调用虚函数时，会解析为基类的虚函数。（当对象按值传递给函数时，也会发生完全相同的情况。）例如，考虑一个扩展标准异常类层次结构的应用程序：

```
class exception {
    public:        // as above, this is a
                    // standard exception class
    virtual const char * what() const throw();
                    // returns a brief descrip-
                    // tion of the exception (see
                    // Item 14 for info about
                    // the "throw()" at the
                    // end of the declaration)
};

class runtime_error:
    public exception ( ... ); // also from the standard
                              // C++ exception hierarchy

class Validation_error:
    public runtime_error {   // this is a class added by
    public:                  // a client
    virtual const char * what() const throw();
                    // this is a redefinition
                    // of the function declared
                    // in class exception above
    ...
};
```



```
void someFunction()    // may throw a validation
{                       // exception
    ...

    if (a validation test fails) {
        throw Validation_error();
    }
    ...
}
```

```
void doSomething()
{
    try {
        someFunction();    // may throw a validation
    }                    // exception

    catch (exception ex) { // catches all exceptions
        // in or derived from
        // the standard hierarchy
        cerr << ex.what();    // calls exception::what(),
        ...                // never
    }                    // Validation_error::what()
}
```

被调用的 `what` 版本是基类的版本，即使抛出的异常是 `Validation_error` 类型，且 `Validation_error` 重定义了该虚函数。这种切片行为几乎从来不是你想要的。

因此只剩下按引用捕获。按引用捕获不存在我们讨论过的任何问题。与按指针捕获不同，对象删除的问题不会出现，而且捕获标准异常类型也没有困难。与按值捕获不同，不存在切片问题，异常对象只被复制一次。

如果我们使用按引用捕获来重写最后一个示例，它看起来像这样：

```
void someFunction()    // nothing changes in this
{                       // function
    ...

    if (a validation test fails) {
        throw Validation_error();
    }
    ...
}
```

```
void doSomething()
{
    try {
        someFunction();        // no change here
    } catch (exception& ex) {  // here we catch by reference
        cerr << ex.what();     // instead of by value
        ...                    // now calls
    }                          // Validation_error::what(),
                               // not exception::what()
}
```

抛出点没有任何变化，catch 子句中唯一的变化是添加一个与符号。然而，这个微小的修改带来了巨大的不同，因为 catch 块中的虚函数现在按我们预期的方式工作：如果 `Validation_error` 中的函数重定义了 `exception` 中的函数，则会调用它们。当然，如果在处理程序中不需要修改异常对象，你不仅应该按引用捕获，还应该按常量引用捕获。

多么令人欣喜的巧合！如果你按引用捕获，就能绕过关于对象删除的问题（做也不行，不做也不行）；你可以避免切片异常对象；你保留了捕获标准异常的能力；并且限制了异常对象需要被复制的次数。你还在等什么？按引用捕获异常！

### 第14条：谨慎使用异常规范。

不可否认：异常规范很有吸引力。它们使代码更易于理解，因为它们明确说明了函数可能抛出什么异常。但它们不仅仅是花哨的注释。编译器有时能在编译期间检测到不一致的异常规范。此外，如果函数抛出的异常未在其异常规范中列出，则该故障会在运行时被检测到，并自动调用特殊函数 `unexpected`。因此，无论是作为文档辅助工具，还是作为对异常使用约束的强制机制，异常规范都似乎很有吸引力。

然而，美丽往往只是表面的。`unexpected` 的默认行为是调用 `terminate`，而 `terminate` 的默认行为是调用 `abort`，因此违反异常规范的程序的默认行为是停止。活动栈帧中的局部变量不会被销毁，因为 `abort` 在不执行此类清理的情况下关闭程序执行。因此，违反的异常规范是一场灾难，几乎绝不应该发生。

不幸的是，很容易编写导致这种可怕情况发生的函数。编译器只*部分*检查异常使用是否与异常规范一致。它们不检查的内容——语言标准*禁止*它们拒绝的内容（尽管它们可能会发出警告）——是对一个*可能*违反调用函数异常规范的函数的调用。

考虑一个没有异常规范的函数 `f1` 的声明。这样的函数可能抛出任何类型的异常：

```
extern void f1(); // might throw anything
```

现在考虑一个函数 `f2`，它通过其异常规范声明只抛出 `int` 类型的异常：

```
void f2() throw(int);
```

`f2` 调用 `f1` 是完全合法的 C++，即使 `f1` 可能抛出违反 `f2` 异常规范的异常：

```
void f2() throw(int)
{
    ...
    f1(); // legal even though f1 might throw
          // something besides an int
    ...
}
```

如果要将带有异常规范的新代码与缺乏此类规范的旧代码集成，这种灵活性是必不可少的。

因为你的编译器很乐意让你调用那些异常规范与包含调用的例程不一致的函数，并且这样的调用可能导致你的程序执行被终止，因此以一种最大限度减少此类不一致的方式编写软件非常重要。一个好的开始是避免在接受类型参数的模板上放置异常规范。考虑这个模板，它看起来确实似乎不会抛出任何异常：

```
// a poorly designed template wrt exception specifications
template<class T>
bool operator==(const T& lhs, const T& rhs) throw()
{
    return &lhs == &rhs;
}
```

此模板为所有类型定义了一个 `operator==` 函数。对于任何同类型对象对，如果对象具有相同的地址，则返回 `true`，否则返回 `false`。

此模板包含一个异常规范，声明从模板生成的函数不会抛出任何异常。但这不一定是真的，因为某些类型可能重载了 `operator&`（取地址运算符）。如果是这样，`operator&` 在从 `operator==` 内部调用时可能会抛出异常。如果发生这种情况，我们的异常规范就会被违反，然后就进入 `unexpected` 了。

这是一个更一般问题的具体示例，即无法了解模板类型参数抛出的异常的任何信息。我们几乎永远无法为模板提供有意义的异常规范，因为模板几乎总是以某种方式使用其类型参数。结论？模板和异常规范不兼容。

避免调用 `unexpected` 的第二种技术是，在调用自身缺乏异常规范的函数的函数上省略异常规范。这是简单的常识，但有一种情况容易被遗忘。那就是允许用户注册回调函数时：

```
// Function pointer type for a window system callback
// when a window system event occurs
typedef void (*CallBackPtr)(int eventXLocation,
                             int eventYLocation,
                             void *dataToPassBack);
```

```
// Window system class for holding onto callback
// functions registered by window system clients
class CallBack {
public:
    CallBack(CallBackPtr fPtr, void *dataToPassBack)
        : func(fPtr), data(dataToPassBack) {}
    void makeCallBack(int eventXLocation,
                      int eventYLocation) const throw();
private:
    CallBackPtr func;    // function to call when
                         // callback is made
    void *data;          // data to pass to callback
};                       // function
```

```
// To implement the callback, we call the registered function
// with event's coordinates and the registered data
void CallBack::makeCallBack(int eventXLocation,
                             int eventYLocation) const throw()
{
    func(eventXLocation, eventYLocation, data);
}
```





这里 makeCallBack 中对 func 的调用存在违反异常规范的风险，因为无法知道 func 可能抛出什么异常。

可以通过收紧 CallBackPtr typedef 中的异常规范来消除此问题：†

```
typedef void (*CallBackPtr)(int eventXLocation,
 int eventYLocation,
 void *dataToPassBack) throw();
```

有了这个 typedef，注册无法保证不抛出任何异常的回调函数现在是错误的：

```
// a callBack function without an exception specification
 void callBackFn1(int eventXLocation, int eventYLocation,
 void *dataToPassBack);
```

```
void *callBackData;
 ...
 CallBack c1(callBackFn1, callBackData); // error: callBackFn1
 // might throw an exception
```

```
// a callback function with an exception specification
 void callBackFn2(int eventXLocation,
 int eventYLocation,
 void *dataToPassBack) throw();
```

```
CallBack c2(callBackFn2, callBackData); // okay, callBackFn2 has a
 conforming ex. spec.
```

在传递函数指针时检查异常规范是语言中相对较新的补充，因此如果您的编译器尚不支持此功能，请不要感到惊讶。如果不支持，则由您自己确保不犯此类错误。

您可以使用的第三种技术是处理"系统"可能抛出的异常，以避免调用 unexpected。在这些异常中，最常见的是 bad_alloc，当内存分配失败时，operator new 和 operator new[] 会抛出此异常（参见第 8 条）。如果您在任何函数中使用 new 运算符（再次参见第 8 条），就必须做好该函数可能遇到 bad_alloc 异常的准备。

现在，预防胜于治疗，但有时预防很难而治疗容易。也就是说，有时直接应对意外异常比从一开始就防止它们发生更容易。例如，如果您正在编写严格使用异常规范的软件，但被迫调用不使用异常规范的库中的函数，那么防止意外异常发生是不切实际的，因为这需要更改库中的代码。

如果防止意外异常不切实际，您可以利用 C++ 允许您用不同类型的异常替换意外异常这一事实。例如，假设您希望所有意外异常都被 UnexpectedException 对象替换。您可以这样设置，

```
class UnexpectedException {}; // all unexpected exception
// objects will be replaced
// by objects of this type

void convertUnexpected() // function to call if
{ // an unexpected exception
throw UnexpectedException(); // is thrown
}
```

并通过用 convertUnexpected 替换默认的 unexpected 函数来实现这一点：

```
set_unexpected(convertUnexpected);
```

一旦您这样做，任何意外异常都会导致调用 convertUnexpected。然后，意外异常将被类型为 UnexpectedException 的新异常替换。只要被违反的异常规范包含 UnexpectedException，异常传播就会继续，就好像异常规范一直得到满足一样。（如果异常规范不包含 UnexpectedException，则会调用 terminate，就好像您从未替换过 unexpected 一样。）

将意外异常转换为众所周知类型的另一种方法是依赖这一事实：如果 unexpected 函数的替换函数抛出当前异常，该异常将被标准类型 bad_exception 的新异常替换。以下是安排此情况的方法：

```
void convertUnexpected() // function to call if
// an unexpected exception
{ throw; // is thrown; just rethrow
// the current exception
}

set_unexpected(convertUnexpected); // install convertUnexpected
// as the unexpected
// replacement
```

如果您这样做，并在所有异常规范中包含 bad_exception（或其基类，标准类 exception），那么如果遇到意外异常，您就永远不必担心程序会停止。相反，任何违规异常都将被 bad_exception 替换，该异常将代替原始异常进行传播。

到现在您应该明白，异常规范可能会带来很多麻烦。编译器只对其一致使用情况进行部分检查，它们在模板中存在问题，很容易被无意中违反，并且默认情况下，当它们被违反时会导致程序突然终止。异常规范还有另一个缺点，即即使更高级别的调用者准备好应对发生的异常，也会导致调用 unexpected。例如，考虑以下代码，它几乎逐字摘自第 11 条：

```
class Session { // for modeling online
    public: // sessions
    ~Session();
    ...
    private:
    static void logDestruction(Session *objAddr) throw();
};

Session::~Session()
{
    try {
    logDestruction(this);
    }
    catch (...) {}
}
```

Session 析构函数调用 logDestruction 来记录 Session 对象正在被销毁的事实，但它显式捕获 logDestruction 可能抛出的任何异常。然而，logDestruction 带有声明其不抛出任何异常的异常规范。现在假设 logDestruction 调用的某个函数抛出了 logDestruction 未能捕获的异常。本不应该发生，但正如我们所见，编写导致违反异常规范的代码并不困难。当这种未预料的异常通过 logDestruction 传播时，将调用 unexpected，并且默认情况下，这将导致程序终止。这当然是正确的行为，但这是 Session 析构函数作者想要的行为吗？那位作者费尽心思处理所有可能的异常，因此在不给 Session 析构函数的 catch 块机会工作的情况下就停止程序，似乎几乎不公平。如果 logDestruction 没有异常规范，这种"我愿意捕获，只要你给我机会"的场景就永远不会发生。（防止它的一种方法是如上所述替换 unexpected。）

保持对异常规范的平衡看法很重要。它们提供了关于函数预期抛出的异常类型的出色文档，并且在违反异常规范的情况非常严重以至于证明立即终止程序是合理的情况下，它们默认提供该行为。同时，它们只被编译器部分检查，并且很容易被无意中违反。此外，它们可能阻止高级别异常处理程序处理意外异常，即使他们知道如何处理。既然如此，异常规范是一种需要审慎应用的工具。在将它们添加到您的函数之前，请考虑它们赋予您的软件的行为是否真的是您想要的行为。

### 第 15 条：了解异常处理的开销。

在运行时处理异常时，程序必须进行大量的簿记工作。在执行过程中的每个点，它们都必须能够识别如果抛出异常需要销毁的对象；它们必须记录每个 try 块的进入和退出；并且对于每个 try 块，它们必须跟踪关联的 catch 子句以及这些子句可以处理的异常类型。这种簿记工作不是免费的。确保满足异常规范所需的运行时比较也不是免费的。当抛出异常时，销毁适当对象并找到正确 catch 子句所花费的工作也不是免费的。不，异常处理是有代价的，即使您从不使用 try、throw、catch 关键字，也至少要支付其中一些代价。

让我们先来看看即使您从不使用任何异常处理功能也要支付的东西。您要为跟踪哪些对象已完全构造所需的数据结构所占用的空间付费（参见第 10 条），还要为保持这些数据结构更新所需的时间付费。这些成本通常相当适中。然而，未启用异常支持编译的程序通常比启用异常支持编译的程序更快、更小。

从理论上讲，您无法选择这些成本：异常是 C++ 的一部分，编译器必须支持它们，事情就是这样。即使您不使用任何异常处理功能，也不能指望编译器供应商消除这些成本，因为程序通常由多个独立生成的目标文件组成，仅仅因为一个目标文件不涉及异常并不意味着其他



don't. Furthermore, even if none of the object files linked to form an executable use exceptions, what about the libraries they're linked with? If any part of a program uses exceptions, the rest of the program must support them, too. Otherwise it may not be possible to provide correct exception-handling behavior at runtime.

That's the theory. In practice, most vendors who support exception handling allow you to control whether support for exceptions is included in the code they generate. If you know that no part of your program uses try, throw, or catch, and you also know that no library with which you'll link uses try, throw, or catch, you might as well compile without exception-handling support and save yourself the size and speed penalty you'd otherwise probably be assessed for a feature you're not using. As time goes on and libraries employing exceptions become more common, this strategy will become less tenable, but given the current state of C++ software development, compiling without support for exceptions is a reasonable performance optimization if you have already decided not to use exceptions. It may also be an attractive optimization for libraries that eschew exceptions, provided that they can guarantee that exceptions thrown from client code never propagate into the library. This is a difficult guarantee to make, as it precludes client redefinitions of library-declared virtual functions; it also rules out client-defined callback functions.

A second cost of exception-handling arises from try blocks, and you pay it whenever you use one, i.e., whenever you decide you want to be able to catch exceptions. Different compilers implement try blocks in different ways, so the cost varies from compiler to compiler. As a rough estimate, expect your overall code size to increase by 5-10% and your runtime to go up by a similar amount if you use try blocks. This assumes no exceptions are thrown; what we're discussing here is just the cost of having try blocks in your programs. To minimize this cost, you should avoid unnecessary try blocks.

Compilers tend to generate code for exception specifications much as they do for try blocks, so an exception specification generally incurs about the same cost as a try block. Excuse me? You say you thought exception specifications were just specifications, you didn't think they generated code? Well, now you have something new to think about.

Which brings us to the heart of the matter, the cost of throwing an exception. In truth, this shouldn't be much of a concern, because exceptions should be rare. After all, they indicate the occurrence of events that are exceptional. The 80-20 rule (see Item 16) tells us that such events should almost never have much impact on a program's overall performance. Nevertheless, I know you're curious about just how big a hit you'll take if you throw an exception, and the answer is it's probably a big one. Compared to a normal function return, returning from a function by throwing an exception may be as much as **three orders of magnitude** slower. That's quite a hit. But you'll take it only if you throw an exception, and that should be almost never. If, however, you've been thinking of using exceptions to indicate relatively common conditions like the completion of a data structure traversal or the termination of a loop, now would be an excellent time to think again.

But wait. How can I know this stuff? If support for exceptions is a relatively recent addition to most compilers (it is), and if different compilers implement their support in different ways (they do), how can I say that a program's size will generally grow by about 5-10%, its speed will decrease by a similar amount, and it may run orders of magnitude slower if lots of exceptions are thrown? The answer is frightening: a little rumor and a handful of benchmarks (see Item 23). The fact is that most people — including most compiler vendors — have little experience with exceptions, so though we know there are costs associated with them, it is difficult to predict those costs accurately.

The prudent course of action is to be aware of the costs described in this item, but not to take the numbers very seriously. Whatever the cost of exception handling, you don't want to pay any more than you have to. To minimize your exception-related costs, compile without support for exceptions when that is feasible; limit your use of `try` blocks and exception specifications to those locations where you honestly need them; and throw exceptions only under conditions that are truly exceptional. If you still have performance problems, profile your software (see Item 16) to determine if exception support is a contributing factor. If it is, consider switching to different compilers, ones that provide more efficient implementations of C++'s exception-handling features.

## Efficiency

I harbor a suspicion that someone has performed secret Pavlovian experiments on C++ software developers. How else can one explain the fact that when the word “efficiency” is mentioned, scores of programmers start to drool?

In fact, efficiency is no laughing matter. Programs that are too big or too slow fail to find acceptance, no matter how compelling their merits. This is perhaps as it should be. Software is supposed to help us do things better, and it’s difficult to argue that slower is better, that demanding 32 megabytes of memory is better than requiring a mere 16, that chewing up 100 megabytes of disk space is better than swallowing only 50. Furthermore, though some programs take longer and use more memory because they perform more ambitious computations, too many programs can blame their sorry pace and bloated footprint on nothing more than bad design and slipshod programming.

Writing efficient programs in C++ starts with the recognition that C++ may well have nothing to do with any performance problems you’ve been having. If you want to write an efficient C++ program, you must first be able to write an efficient program. Too many developers overlook this simple truth. Yes, loops may be unrolled by hand and multiplications may be replaced by shift operations, but such micro-tuning leads nowhere if the higher-level algorithms you employ are inherently inefficient. Do you use quadratic algorithms when linear ones are available? Do you compute the same value over and over? Do you squander opportunities to reduce the average cost of expensive operations? If so, you can hardly be surprised if your programs are described like second-rate tourist attractions: worth a look, but only if you’ve got some extra time.

The material in this chapter attacks the topic of efficiency from two angles. The first is language-independent, focusing on things you can do in any programming language. C++ provides a particularly appealing implementation medium for these ideas, because its strong support for encapsulation makes it possible to replace inefficient class implementations with better algorithms and data structures that support the same interface.

The second focus is on C++ itself. High-performance algorithms and data structures are great, but sloppy implementation practices can reduce their effectiveness considerably. The most insidious mistake is both simple to make and hard to recognize: creating and destroying too many objects. Superfluous object constructions and destructions act like a hemorrhage on your program's performance, with precious clock-ticks bleeding away each time an unnecessary object is created and destroyed. This problem is so pervasive in C++ programs, I devote four separate items to describing where these objects come from and how you can eliminate them without compromising the correctness of your code.

Programs don't get big and slow only by creating too many objects. Other potholes on the road to high performance include library selection and implementations of language features. In the items that follow, I address these issues, too.

After reading the material in this chapter, you'll be familiar with several principles that can improve the performance of virtually any program you write, you know exactly how to prevent unnecessary objects from creeping into your software, and you'll have a keener awareness of how your compilers behave when generating executables.

It's been said that forewarned is forearmed. If so, think of the information that follows as preparation for battle.

### Item 16: Remember the 80-20 rule.

The 80-20 rule states that 80 percent of a program's resources are used by about 20 percent of the code; 80 percent of the runtime is spent in approximately 20 percent of the code; 80 percent of the memory is used by some 20 percent of the code; 80 percent of the disk accesses are performed for about 20 percent of the code; 80 percent of the maintenance effort is devoted to around 20 percent of the code. The rule has been repeatedly verified through examinations of countless machines, operating systems, and applications. The 80-20 rule is more than just a catchy phrase; it's a guideline about system performance that has both wide applicability and a solid empirical basis.

When considering the 80-20 rule, it's important not to get too hung up on numbers. Some people favor the more stringent 90-10 rule, and there's experimental evidence to back that, too. Whatever the precise


numbers, the fundamental point is this: the overall performance of your software is almost always determined by a small part of its constituent code.

数字，根本点在于：你的软件的整体性能几乎总是由其组成代码的一小部分决定。

As a programmer striving to maximize your software's performance, the 80-20 rule both simplifies and complicates your life. On one hand, the 80-20 rule implies that most of the time you can produce code whose performance is, frankly, rather mediocre, because 80 percent of the time its efficiency doesn't affect the overall performance of the system you're working on. That may not do much for your ego, but it should reduce your stress level a little. On the other hand, the rule implies that if your software has a performance problem, you've got a tough job ahead of you, because you not only have to locate the small pockets of code that are causing the problem, you have to find ways to increase their performance dramatically. Of these tasks, the more troublesome is generally locating the bottlenecks. There are two fundamentally different ways to approach the matter: the way most people do it and the right way.

作为一名致力于最大化软件性能的程序员，80-20 法则既简化了你的生活，也使其复杂化。一方面，80-20 法则意味着，大多数时候你可以编写性能，坦白说，相当平庸的代码，因为 80% 的时候，其效率并不影响你正在开发的系统的整体性能。这可能对你的自尊心帮助不大，但应该能稍微减轻你的压力。另一方面，该法则意味着，如果你的软件存在性能问题，你面前有一场艰苦的工作，因为你不仅要定位导致问题的那些小块代码，还要想办法大幅提升它们的性能。在这些任务中，定位瓶颈通常是最棘手的。处理此问题有两种根本不同的方法：大多数人的做法，和正确的做法。

The way most people locate bottlenecks is to guess. Using experience, intuition, tarot cards and Ouija boards, rumors or worse, developer after developer solemnly proclaims that a program's efficiency problems can be traced to network delays, improperly tuned memory allocators, compilers that don't optimize aggressively enough, or some bonehead manager's refusal to permit assembly language for crucial inner loops. Such assessments are generally delivered with a condescending sneer, and usually both the sneerers and their prognostications are flat-out wrong.

大多数人定位瓶颈的方式是猜测。凭借经验、直觉、塔罗牌和灵板、谣言或更糟的东西，一个又一个开发者郑重宣称，程序的效率问题可归因于网络延迟、未正确调优的内存分配器、优化不够积极的编译器，或是某个蠢经理拒绝为关键内循环使用汇编语言。此类评估通常带着傲慢的冷笑表达，而冷笑者及其预言通常都完全错误。

Most programmers have lousy intuition about the performance characteristics of their programs, because program performance characteristics tend to be highly unintuitive. As a result, untold effort is poured into improving the efficiency of parts of programs that will never have a noticeable effect on their overall behavior. For example, fancy algorithms and data structures that minimize computation may be added to a program, but it's all for naught if the program is I/O-bound. Souped-up I/O libraries (参见条目 23) may be substituted for the ones shipped with compilers, but there's not much point if the programs using them are CPU-bound.

大多数程序员对自己程序的性能特性直觉很差，因为程序的性能特性往往非常反直觉。结果，无数精力被投入到改进那些永远不会对程序整体行为产生明显影响的部分的效率上。例如，可能会向程序中添加花哨的算法和数据结构来最小化计算，但如果程序是 I/O 受限的，那一切都是徒劳。可以用增强版的 I/O 库（参见条目 23）替换编译器随附的库，但如果使用它们的程序是 CPU 受限的，那也没多大意义。

That being the case, what do you do if you're faced with a slow program or one that uses too much memory? The 80-20 rule means that improving random parts of the program is unlikely to help very much. The fact that programs tend to have unintuitive performance characteristics means that trying to guess the causes of performance bottlenecks is unlikely to be much better than just improving random parts of your program. What, then, will work?

既然如此，如果你面对的是一个运行缓慢或占用内存过多的程序，你该怎么办？80-20 法则意味着，改进程序的随机部分不太可能有多大帮助。程序往往具有反直觉的性能特性这一事实意味着，试图猜测性能瓶颈的原因，不太可能比单纯改进程序的随机部分好多少。那么，什么方法有效呢？

What will work is to empirically identify the 20 percent of your program that is causing you heartache, and the way to identify that horrid 20 percent is to use a program profiler. Not just any profiler will do, however. You want one that *直接* measures the resources you are interested in. For example, if your program is too slow, you want a profiler that tells you how much *时间* is being spent in different parts of the program. That way you can focus on those places where a significant improvement in local efficiency will also yield a significant improvement in overall efficiency.

有效的方法是经验性地识别出导致你头疼的那 20% 的程序代码，而识别出这可怕的 20% 的方法是使用程序分析器。不过，随便一个分析器可不行。你需要一个能 *直接* 测量你感兴趣的资源的分析器。例如，如果你的程序运行太慢，你需要一个能告诉你程序不同部分花费了多少 *时间* 的分析器。这样，你就可以专注于那些局部效率的显著提升也能带来整体效率显著提升的地方。

Profilers that tell you how many times each statement is executed or how many times each function is called are of limited utility. From a performance point of view, you do not care how many times a statement is executed or a function is called. It is, after all, rather rare to encounter a user of a program or a client of a library who complains that too many statements are being executed or too many functions are being called. If your software is fast enough, nobody cares how many statements are executed, and if it's too slow, nobody cares how few. All they care about is that they hate to wait, and if your program is making them do it, they hate you, too.

那些告诉你每条语句执行了多少次或每个函数被调用了多少次的分析器，实用性有限。从性能角度来看，你并不关心一条语句执行了多少次或一个函数被调用了多少次。毕竟，遇到程序用户或库客户抱怨执行了太多语句或调用了太多函数的情况，相当罕见。如果你的软件足够快，没人关心执行了多少语句；如果它太慢，也没人关心执行了多少。他们关心的只是讨厌等待，如果你的程序让他们等待，他们也会讨厌你。

Still, knowing how often statements are executed or functions are called can sometimes yield insight into what your software is doing. If, for example, you think you're creating about a hundred objects of a particular type, you would certainly be worthwhile to discover that you're calling constructors in that class thousands of times. Furthermore, statement and function call counts can indirectly help you understand facets of your software's behavior you can't directly measure. If you have no direct way of measuring dynamic memory usage, for example, it may be helpful to know at least how often memory allocation and deallocation functions (e.g., operators `new`, `new[]`, `delete`, and `delete[]` — 参见条目 8) are called.

不过，了解语句执行频率或函数调用次数有时可以让你了解软件在做什么。例如，如果你认为自己正在创建大约一百个特定类型的对象，那么发现你正在调用该类的构造函数成千上万次，那肯定值得一提。此外，语句和函数调用计数可以间接帮助你了解无法直接测量的软件行为的某些方面。例如，如果你没有直接测量动态内存使用量的方法，那么至少了解内存分配和释放函数（例如，运算符 `new`、`new[]`、`delete` 和 `delete[]` — 参见条目 8）被调用的频率，可能会有所帮助。

Of course, even the best of profilers is hostage to the data it's given to process. If you profile your program while it's processing unrepresentative input data, you're in no position to complain if the profiler leads you to fine-tune parts of your software — the parts making up some 80 percent of it — that have no bearing on its usual performance. Remember that a profiler can only tell you how a program behaved on a particular run (or set of runs), so if you profile a program using input data that is unrepresentative, you're going to get back a profile that is equally unrepresentative. That, in turn, is likely to lead to you to optimize your software's behavior for uncommon uses, and the overall impact on common uses may even be negative.

当然，即使是最好的分析器也受制于它所处理的数据。如果你在程序处理不具代表性的输入数据时进行分析，那么如果分析器引导你去微调软件中一些（约占 80%）与通常性能无关的部分，你也就没资格抱怨了。请记住，分析器只能告诉你程序在特定运行（或一组运行）中的表现，因此，如果你使用不具代表性的输入数据来分析程序，你得到的分析结果也将同样不具代表性。这反过来可能会导致你为不常见的用例优化软件行为，而对常见用例的整体影响甚至可能是负面的。

The best way to guard against these kinds of pathological results is to profile your software using as many data sets as possible. Moreover, you must ensure that each data set is representative of how the software is used by its clients (or at least its most important clients). It is usually easy to acquire representative data sets, because many clients are happy to let you use their data when profiling. After all, you'll then be tuning your software to meet their needs, and that can only be good for both of you.

防范此类病态结果的最佳方法是尽可能使用多组数据集对软件进行分析。此外，你必须确保每组数据集都能代表客户端（或至少是最重要的客户端）使用软件的方式。通常很容易获取具有代表性的数据集，因为许多客户端在分析时很乐意让你使用他们的数据。毕竟，届时你将根据他们的需求调整软件，这对双方都只有好处。

### 条目 17: 考虑使用惰性求值。

From the perspective of efficiency, the best computations are those you never perform at all. That's fine, but if you don't need to do something, why would you put code in your program to do it in the first place? And if you do need to do something, how can you possibly avoid executing the code that does it?

从效率角度来看，最好的计算是根本不执行的计算。这很好，但如果你不需要做某事，为什么一开始要在程序中放入代码去做它呢？如果你确实需要做某事，又如何才能避免执行去做它的代码呢？

The key is to be lazy.

关键在于懒惰。

Remember when you were a child and your parents told you to clean your room? If you were anything like me, you'd say "Okay," then promptly go back to what you were doing. You would _不_ clean your room. In fact, cleaning your room would be the last thing on your mind — _直到_ you heard your parents coming down the hall to confirm that your room had, in fact, been cleaned. Then you'd sprint to your room and get to work as fast as you possibly could. If you were lucky, your parents would never check, and you'd avoid all the work cleaning your room normally entails.

还记得小时候父母让你打扫房间吗？如果你和我一样，你会说“好的”，然后立刻回去做你自己的事。你_不_会打扫房间。事实上，打扫房间会是你脑子里最后想到的事情 — _直到_ 你听到父母走过走廊来确认你的房间确实已经打扫过了。然后你会冲回房间，尽可能快地开始工作。如果你运气好，父母永远不会检查，你就能避免打扫房间通常所需的所有工作。

It turns out that the same delay tactics that work for a five year old work for a C++ programmer. In Computer Science, however, we dignify such procrastination with the name _惰性求值_. When you employ lazy evaluation, you write your classes in such a way that they defer computations until the _结果_ of those computations are required. If the results are never required, the computations are never performed, and neither your software's clients nor your parents are any the wiser.

事实证明，对五岁孩子有效的拖延策略对 C++ 程序员也有效。然而，在计算机科学中，我们给这种拖延冠以一个名字，叫做 _惰性求值_。当你采用惰性求值时，你会以这样的方式编写类：它们会推迟计算，直到这些计算的 _结果_ 被需要为止。如果结果永远不被需要，计算就永远不会执行，你的软件客户端和你的父母都不会察觉。

Perhaps you're wondering exactly what I'm talking about. Perhaps an example would help. Well, lazy evaluation is applicable in an enormous variety of application areas, so I'll describe four.

也许你在想我到底在说什么。也许一个例子会有帮助。好吧，惰性求值适用于大量的应用领域，所以我将描述四个。

#### 引用计数

Consider this code:

```
class String { ... }; // a string class (the standard
// string type may be implemented
// as described below, but it
// doesn't have to be)

String s1 = "Hello";
String s2 = s1; // call String copy ctor
```

请考虑这段代码：

A common implementation for the String copy constructor would result in s1 and s2 each having its own copy of "Hello" after s2 is initialized with s1. Such a copy constructor would incur a relatively large expense, because it would have to make a copy of s1's value to give to s2, and that would typically entail allocating heap memory via the new operator (参见条目 8) and calling strcpy to copy the data in s1 into the memory allocated by s2. This is eager evaluation: making a copy of s1 and putting it into s2 just because the String copy constructor was called. At this point, however, there has been no real need for s2 to have a copy of the value, because s2 hasn't been used yet.

String 拷贝构造函数的常见实现会导致 s1 和 s2 在 s2 用 s1 初始化后，各自持有 "Hello" 的一份副本。这样的拷贝构造函数代价相对较大，因为它需要复制 s1 的值给 s2，这通常涉及通过 new 运算符（参见条目 8）分配堆内存，并调用 strcpy 将 s1 的数据复制到 s2 分配的内存中。这是急切求值：仅仅因为调用了 String 拷贝构造函数，就复制 s1 并将其放入 s2。然而，此时 s2 并没有真正需要持有该值的副本，因为 s2 还没有被使用。

The lazy approach is a lot less work. Instead of giving s2 a copy of s1's value, we have s2 share s1's value. All we have to do is a little bookkeeping so we know who's sharing what, and in return we save the cost of a call to new and the expense of copying anything. The fact that s1 and s2 are sharing a data structure is transparent to clients, and it certainly makes no difference in statements like the following, because they only read values, they don't write them:

懒惰方法要少得多工作。我们不给 s2 一份 s1 值的副本，而是让 s2 共享 s1 的值。我们只需做一点簿记，以知道谁在共享什么，作为回报，我们节省了调用 new 的开销和复制任何东西的开销。s1 和 s2 共享数据结构这一事实对客户端是透明的，并且在以下语句中肯定没有区别，因为它们只读取值，不写入值：

```
cout << s1; // read s1's value
cout << s1 + s2; // read s1's and s2's values
```

In fact, the only time the sharing of values makes a difference is when one or the other string is modified: then it's important that only one string be changed, not both. In this statement,

事实上，值共享只有在其中一个字符串被修改时才会产生区别：此时重要的是只更改一个字符串，而不是两个。在这个语句中，

```
s2.convertToUpperCase();
```

it's crucial that only s2's value be changed, not s1's also.

至关重要的是只更改 s2 的值，而不更改 s1 的值。

To handle statements like this, we have to implement String's convertToUpperCase function so that it makes a copy of s2's value and makes that value private to s2 before modifying it. Inside convertToUpperCase, we can be lazy no longer: we have to make a copy of s2's (shared) value for s2's private use. On the other hand, if s2 is never modified, we never have to make a private copy of its value. It can continue to share a value as long as it exists. If we're lucky, s2 will never be modified, in which case we'll never have to expend the effort to give it its own value.

为了处理这类语句，我们必须实现 String 的 convertToUpperCase 函数，使其在修改前复制 s2 的值并将该值设为 s2 私有。在 convertToUpperCase 内部，我们不能再懒惰了：我们必须为 s2 的私有使用复制 s2 的（共享）值。另一方面，如果 s2 从未被修改，我们就永远不需要为其值制作私有副本。只要 s2 存在，它就可以继续共享一个值。如果我们运气好，s2 永远不会被修改，那样我们就永远不需要花费精力给它自己的值。

The details on making this kind of value sharing work (including all the code) are provided in 条目 29, but the idea is 惰性求值: don't bother to make a copy of something until you really need one. Instead, be lazy — use someone else's copy as long as you can get away with it. In some application areas, you can often get away with it forever.

关于如何使这种值共享工作的详细信息（包括所有代码）在 条目 29 中提供，但其思想是 惰性求值：在真正需要副本之前，不要费心去制作副本。相反，要懒惰——只要你能蒙混过关，就使用别人的副本。在某些应用领域，你通常可以永远蒙混过关。




#### 区分读取与写入

进一步探讨引用计数字符串的示例，我们发现惰性求值可以帮助我们的第二种方式。考虑这段代码：

```cpp
String s = "Homer's Iliad"; // Assume s is a
// reference-counted string
...
cout << s[3]; // call operator[] to read s[3]
s[3] = 'x'; // call operator[] to write s[3]
```

对 operator[] 的第一次调用是读取字符串的一部分，而第二次调用是执行写入。我们希望能够区分读取调用和写入调用，因为读取引用计数字符串很便宜，但向这样的字符串写入可能需要在写入之前分离出字符串值的新副本。

这使我们陷入了困难的实现境地。为了达到我们想要的效果，我们需要在 operator[] 内部做不同的事情（取决于它是被调用来执行读取还是写入）。我们如何确定 operator[] 是在读取上下文还是写入上下文中被调用的？残酷的事实是，我们无法确定。然而，通过使用 Item 30 中描述的惰性求值和代理类，我们可以推迟是否采取读取操作或写入操作的决定，直到我们能够确定哪个是正确的。

#### 惰性获取

作为惰性求值的第三个例子，想象你有一个程序，它使用包含许多组成字段的大对象。这样的对象必须在程序运行之间持久化，因此存储在数据库中。每个对象都有一个唯一的对象标识符，可用于从数据库中检索对象：

```cpp
class LargeObject { // large persistent objects
public:
    LargeObject(ObjectID id); // restore object from disk
    const string& field1() const; // value of field 1
    int field2() const; // value of field 2
    double field3() const; // ...
    const string& field4() const;
    const string& field5() const;
    ...
};
```

现在考虑从磁盘恢复 LargeObject 的代价：

```cpp
void restoreAndProcessObject(ObjectID id)
{
    LargeObject object(id);     // restore object
    ...
}
```

因为 LargeObject 实例很大，获取这样一个对象的所有数据可能是一个昂贵的数据库操作，尤其是如果数据必须从远程数据库检索并通过网络传输。在某些情况下，读取所有这些数据的成本是不必要的。例如，考虑这种类型的应用程序：

```cpp
void restoreAndProcessObject(ObjectID id)
{
    LargeObject object(id);

    if (object.field2() == 0) {
        cout << "Object " << id << ": null field2.\n";
    }
}
```

这里只需要 field2 的值，因此花费在设置其他字段上的任何努力都是浪费。

解决这个问题的惰性方法是在创建 LargeObject 对象时不从磁盘读取任何数据。相反，只创建对象的“外壳”，并且只有在对象内部需要特定数据时才从数据库中检索数据。以下是实现这种“按需分页”对象初始化的一种方法：

```cpp
class LargeObject {
public:
    LargeObject(ObjectID id);

    const string& field1() const;
    int field2() const;
    double field3() const;
    const string& field4() const;
    ...

private:
    ObjectID oid;

    mutable string* field1Value;    // see below for a
    mutable int *field2Value;       // discussion of “mutable”
    mutable double *field3Value;
    mutable string *field4Value;
    ...
};
```

```cpp
LargeObject::LargeObject(ObjectID id)
: oid(id), field1Value(0), field2Value(0), field3Value(0), ...
{
}

const string& LargeObject::field1() const
{
    if (field1Value == 0) {
        // read the data from file 1 from the database and make
        field1Value point to it;
    }
    return *field1Value;
}
```

对象中的每个字段都表示为指向所需数据的指针，LargeObject 构造函数将每个指针初始化为 null。这样的空指针表示尚未从数据库中读取的字段。每个 LargeObject 成员函数在访问指针指向的数据之前必须检查字段指针的状态。如果指针为 null，则在对该数据执行任何操作之前，必须先从数据库中读取相应的数据。

在实现惰性获取时，你必须面对这样一个问题：空指针可能需要从任何成员函数内部（包括像 field1() 这样的 const 成员函数）初始化为指向真实数据。然而，当你尝试在 const 成员函数内部修改数据成员时，编译器会很不高兴，所以你必须找到一种方式来表达：“没关系，我知道我在做什么。”表达这一点的最佳方式是将指针字段声明为 mutable，这意味着它们可以在任何成员函数内部修改，甚至可以在 const 成员函数内部修改。这就是为什么上面 LargeObject 内部的字段被声明为 mutable。

mutable 关键字是 C++ 相对较新的添加，因此你的供应商可能尚不支持它。如果不支持，你需要找到另一种方式说服编译器允许你在 const 成员函数内部修改数据成员。一种可行的策略是“假 this”方法，即你创建一个指向非 const 的指针，它指向与 this 相同的对象。当你想要修改数据成员时，你通过“假 this”指针访问它：

```cpp
class LargeObject {
public:
    const string& field1() const; // unchanged
    ...

private:
    string *field1Value;        // not declared mutable
    ...                         // so that older
};                              // compilers will accept it
```

```cpp
const string& LargeObject::field1() const
{
    // declare a pointer, fakeThis, that points where this
    // does, but where the constness of the object has been
    // cast away
    LargeObject * const fakeThis =
        const_cast<LargeObject*>(this);

    if (field1Value == 0) {
        fakeThis->field1Value =   // this assignment is OK,
        // because what fakeThis
        // points to isn't const
        the appropriate data
        from the database;
    }

    return *field1Value;
}
```

这个函数使用 const_cast（参见 Item 2）来消除 *this 的 const 性。如果你的编译器不支持 const_cast，你可以使用旧式 C 风格的强制转换：

```cpp
// Use of old-style cast to help emulate mutable
const string& LargeObject::field1() const
{
    LargeObject * const fakeThis = (LargeObject* const)this;
    ...          // as above
}
```

再看一眼 LargeObject 内部的指针。说实话，必须将所有这些指针初始化为 null，然后在使用前逐一测试，既乏味又容易出错。幸运的是，通过使用智能指针，这种苦差事可以自动化，你可以在 Item 28 中阅读相关内容。如果你在 LargeObject 内部使用智能指针，你还会发现不再需要将指针声明为 mutable。唉，这只是暂时的喘息，因为当你坐下来实现智能指针类时，你最终仍然需要 mutable。把它看作是不便守恒吧。

#### 惰性表达式求值

惰性求值的最后一个例子来自数值应用程序。考虑这段代码：

```cpp
template<class T>
class Matrix { ... };    // for homogeneous matrices

Matrix<int> m1(1000, 1000);   // a 1000 by 1000 matrix
Matrix<int> m2(1000, 1000);   // ditto
...
Matrix<int> m3 = m1 + m2;   // add m1 and m2
```

operator+ 的常规实现会使用急切求值；在这种情况下，它会计算并返回 m1 和 m2 的和。这需要相当多的计算（1,000,000 次加法），当然，还有分配内存来保存所有这些值的成本。

惰性求值策略认为这工作量太大，所以不这么做。相反，它在 m3 内部设置一个数据结构，指示 m3 的值是 m1 和 m2 的和。这样的数据结构可能仅仅由指向 m1 和 m2 的指针，加上一个指示对它们执行加法操作的枚举组成。显然，设置这个数据结构比将 m1 和 m2 相加要快，而且使用的内存也少得多。

假设程序稍后在 m3 被使用之前执行了这段代码：

```cpp
Matrix<int> m4(1000, 1000);
...
// give m4 some values
...
m3 = m4 * m1;
```

现在我们可以完全忘记 m3 是 m1 和 m2 的和（从而节省计算成本），取而代之的是，我们开始记住 m3 是 m4 和 m1 的乘积。不用说，我们不执行乘法。何必费心呢？记住，我们是惰性的。

这个例子看起来很牵强，因为没有好的程序员会编写一个计算两个矩阵之和却不使用它的程序，但它看起来并没有那么牵强。没有好的程序员会故意计算一个不需要的值，但在维护期间，程序员修改程序路径，使得以前有用的计算变得不必要，这并不罕见。在使用前立即定义对象可以降低这种情况发生的可能性，但这仍然是一个不时会发生的问题。

尽管如此，如果惰性求值只有在这种情况下才有效，那它就不值得费这个劲了。更常见的场景是，我们只需要计算的一部分。例如，假设我们将 m3 初始化为 m1 和 m2 的和，然后如下使用 m3：

```cpp
cout << m3[4]; // print the 4th row of m3
```

显然我们不能再完全惰性了——我们必须计算 m3 第四行的值。但也不要过分野心。没有理由我们必须计算超过 m3 第四行的任何内容；m3 的其余部分可以保持未计算状态，直到实际需要为止。但愿它永远不会被需要。





我们有多大运气？矩阵计算领域的经验表明，胜算在我们这边。事实上，惰性求值正是APL之妙处所在。APL在20世纪60年代开发，供需要进行基于矩阵计算的人们交互式使用。APL运行在计算能力不如现在高端微波炉中芯片的计算机上，却似乎能够瞬间对大型矩阵进行加法、乘法甚至除法运算！它的诀窍就是惰性求值。这个诀窍通常很有效，因为APL用户对矩阵进行加法、乘法或除法，通常并非因为需要整个结果矩阵，而只是因为只需要其中的一小部分。APL采用惰性求值来推迟计算，直到确切知道结果矩阵的哪一部分被需要，然后只计算那一部分。在实践中，这使用户能够在底层机器对于采用急切求值的实现来说完全不足的环境中，*交互式*地执行计算密集型任务。如今机器更快了，但数据集更大，用户也更没耐心，因此许多当代矩阵库继续利用惰性求值。

公平地说，懒惰有时并不划算。如果m3以这种方式使用，

```
cout << m3; // print out all of m3
```

那就完蛋了，我们必须为m3计算一个完整的值。同样，如果m3依赖的某个矩阵即将被修改，我们必须立即采取行动：

```
m3 = m1 + m2; // remember that m3 is the
// sum of m1 and m2
m1 = m4; // now m3 is the sum of m2
// and the OLD value of m1!
```

在这里，我们必须做些什么，以确保对m1的赋值不会改变m3。在Matrix<int>赋值运算符内部，我们可以在更改m1之前计算m3的值，或者可以复制m1的旧值并使m3依赖于该值，但我们必须做些什么来保证m3在m1成为赋值目标后具有其应有的值。其他可能修改矩阵的函数必须以类似的方式处理。

由于需要存储值之间的依赖关系；维护可以存储值、依赖关系或两者结合的数据结构；以及重载赋值、复制和加法等运算符，数值领域的惰性求值需要大量工作。另一方面，它在程序运行期间通常能节省大量时间和空间，在许多应用中，这种回报足以轻易证明惰性求值所需的大量努力是合理的。

## 摘要

这四个例子表明，惰性求值在各种领域都可能很有用：避免不必要的对象复制，使用`operator[]`区分读取和写入，避免不必要的数据库读取，以及避免不必要的数值计算。尽管如此，它并不总是个好主意。就像如果你的父母总是检查你，拖延打扫家务不会为你省下任何工作一样，如果你的所有计算都是必要的，惰性求值也不会为你的程序省下任何工作。事实上，如果你的所有计算都是必不可少的，惰性求值可能会拖慢你并增加内存使用，因为除了要执行你希望避免的所有计算外，你还必须操作使惰性求值成为可能所需的花哨数据结构。只有当你的软件有合理的机会被要求执行可以避免的计算时，惰性求值才有用。

惰性求值与C++无关。该技术可以应用于任何编程语言，几种语言——尤其是APL、某些Lisp方言以及几乎所有数据流语言——都将这一理念作为语言的基本组成部分。然而，主流编程语言采用急切求值，而C++是主流语言。然而，C++特别适合作为用户实现惰性求值的载体，因为其对封装的支持使得可以在类中添加惰性求值，而该类的客户端不会知道已经这样做了。

再看一遍上述示例中使用的代码片段，你可以验证类接口没有提供任何关于类是使用急切求值还是惰性求值的提示。这意味着可以使用简单的急切求值策略实现一个类，但如果你的性能分析调查（参见项目16）显示该类的实现是性能瓶颈，你可以将其实现替换为基于惰性求值的实现。你的客户端看到的唯一变化（在重新编译或重新链接后）是性能的提升。这就是客户端喜欢的那种软件改进，它可以让你为自己懒惰而感到无比自豪。

### 项目18：分摊预期计算的成本。

在项目17中，我赞扬了懒惰的美德，即把事情拖延到尽可能晚，并解释了懒惰如何提高程序的效率。在这个项目中，我采取不同的立场。这里，懒惰没有立足之地。我现在鼓励你通过让软件做比要求的*更多*的事情来提高软件的性能。这个项目的哲学可能被称为_过度急切求值_：在被要求做事情*之前*就去做它们。

例如，考虑一个表示大型数值数据集合的类模板：

```
template<class NumericalType>
class DataCollection {
public:
    NumericalType min() const;
    NumericalType max() const;
    NumericalType avg() const;
    ...
};
```

假设min、max和avg函数返回集合的当前最小值、最大值和平均值，则有三种方法可以实现这些函数。使用急切求值，当调用min、max或avg时，我们会检查集合中的所有数据，并返回适当的值。使用惰性求值，我们会让函数返回可用于在实际使用函数返回值时确定适当值的数据结构。使用过度急切求值，我们会跟踪集合的运行最小值、最大值和平均值，因此当调用min、max或avg时，我们可以立即返回正确的值——不需要任何计算。如果min、max和avg被频繁调用，我们就能将跟踪集合最小值、最大值和平均值的成本分摊到对这些函数的所有调用上，每次调用的分摊成本将低于急切求值或惰性求值。

过度急切求值背后的想法是，如果你预期某个计算会被频繁请求，你可以通过设计数据结构来特别高效地处理请求，从而降低每次请求的平均成本。

做到这一点的最简单方法之一是缓存已经计算且可能再次需要的值。例如，假设你正在编写一个提供员工信息的程序，并且你预期会被频繁请求的信息之一是员工的隔间号。再假设员工信息存储在数据库中，但对于大多数应用程序，员工的隔间号无关紧要，因此数据库未针对查找它进行优化。为了避免你的专用应用程序通过反复查找员工隔间号而过度给数据库带来压力，你可以编写一个`findCubicleNumber`函数，该函数缓存它查找的隔间号。随后对已检索的隔间号的请求可以通过查询缓存而不是查询数据库来满足。

以下是实现findCubicleNumber的一种方法：它使用标准模板库（STL，参见项目35）中的map对象作为本地缓存：

```
int findCubicleNumber(const string& employeeName)
{
   // define a static map to hold (employee name, cubicle number)
   // pairs. This map is the local cache.
   typedef map<string, int> CubicleMap;
   static CubicleMap cubes;

   // try to find an entry for employeeName in the cache;
   // the STL iterator "it" will then point to the found
   // entry, if there is one (see Item 35 for details
   CubicleMap::iterator it = cubes.find(employeeName);

   // "it's value will be cubes.end() if no entry was
   // found (this is standard STL behavior). If this is
   // the case, consult the database for the cubicle
   // number, then add it to the cache
   if (it == cubes.end()) {
      int cubicle
         = the result of looking up employeeName's cubicle
           number in the database;

      cubes[employeeName] = cubicle; // add the pair
                                     // (employeeName, cubicle)
                                     // to the cache

      return cubicle;
   }
   else { // "it" points to the correct cache entry, which is a
          // (employee name, cubicle number) pair. We want only
          // the second component of this pair, and the member
          // "second" will give it to us
      return (*it).second;
   }
}
```

尽量不要陷入STL代码的细节中（阅读项目35后会更清晰）。相反，应关注该函数所体现的一般策略。该策略是使用本地缓存，用内存中数据结构中相对廉价的查找来替代相对昂贵的数据库查询。只要我们假设隔间号会被频繁请求多次是正确的，在findCubicleNumber中使用缓存应该能降低返回员工隔间号的平均成本。





(代码的一个细节需要解释。最后一条语句返回 (*it).second 而不是更常规的 it->second。为什么？答案与 STL 遵循的惯例有关。简而言之，迭代器 it 是一个对象，而不是指针，因此不能保证可以对它应用 "->"。† 然而，STL 确实要求迭代器对 "." 和 "*" 有效，因此 (*it).second 虽然语法笨拙，但保证可用。)

缓存是摊销预期计算成本的一种方法。预取是另一种。你可以把预取看作是批量购买折扣的计算等价物。例如，磁盘控制器在从磁盘读取时会读取整个块或扇区的数据，即使程序只请求少量数据。这是因为一次性读取大块数据比在不同时间读取两三个小块更快。此外，经验表明，如果请求某个位置的数据，通常也会想要附近的数据。这就是臭名昭著的引用局部性现象，系统设计师依赖它来证明磁盘缓存、用于指令和数据的内存缓存以及指令预取的合理性。

抱歉！你说你不担心磁盘控制器或 CPU 缓存之类的低级问题？没问题。即使是像你这样高层次的人，预取也能带来收益。例如，假设你想实现一个动态数组的模板，即从大小为一开始并自动扩展自身，使得所有非负索引都有效的数组：

```
template<class T>
class DynArray { ... };    // template for dynamic
                           // array-of-T classes
DynArray<double> a;        // at this point, only a[0]
                           // is a legitimate array
                           // element
a[22] = 3.5;               // a is automatically
                           // extended: valid indices
                           // are now 0-22
a[32] = 0;                 // a extends itself again;
                           // now a[0]-a[32] are valid
```

当 DynArray 对象需要扩展自身时，它是如何做到的呢？一种直接的策略是只分配所需的额外内存，大致如下：

† 1995 年 7 月，负责标准化 C++ 的 ISO/ANSI 委员会添加了一个要求，即大多数 STL 迭代器支持 "->" 运算符，因此 it->second 现在应该可以工作。然而，一些 STL 实现未能满足此要求，因此 (*it).second 仍然是更具可移植性的结构。

```
template<class T>
T& DynArray<T>::operator[](int index)
{
    if (index < 0) {
        throw an exception;    // negative indices are
    }                          // still invalid
    if (index > the current maximum index value) {
        call new to allocate enough additional memory so that
        index is valid;
    }
    return the indexth element of the array;
}
```

这种方法在每次需要增加数组大小时都会调用 new，但对 new 的调用会调用 operator new（参见第 8 条），而对 operator new（和 operator delete）的调用通常代价高昂。这是因为它们通常会导致对底层操作系统的调用，而系统调用通常比进程内函数调用慢。因此，我们希望尽可能少地进行系统调用。

过度急切求值策略采用这种推理：如果我们现在必须增加数组大小以容纳索引 i，引用局部性原则表明我们将来可能需要再次增加它以容纳比 i 大一点的另一个索引。为了避免第二次（预期的）扩展的内存分配成本，我们现在会将 DynArray 的大小增加到超过使 i 有效所需的程度，并希望未来的扩展发生在我们由此提供的范围内。例如，我们可以这样编写 DynArray::operator[]：

```
template<class T>
T& DynArray<T>::operator[](int index)
{
    if (index < 0) throw an exception;
    if (index > the current maximum index value) {
        int diff = index - the current maximum index value;
        call new to allocate enough additional memory so that
        index+diff is valid;
    }
    return the indexth element of the array;
}
```

该函数在每次必须扩展数组时分配所需内存的两倍。如果我们再看一下之前看到的使用场景，我们会注意到，尽管 DynArray 的逻辑大小被扩展了两次，但它只分配了一次额外内存：

```
DynArray<double> a; // only a[0] is valid
a[22] = 3.5; // new is called to expand
             // a's storage through
             // index 44; a's logical
             // size becomes 23
a[32] = 0; // a's logical size is
           // changed to allow a[32],
           // but new isn't called
```

如果再次需要扩展，只要新的最大索引不大于 44，该扩展也将是廉价的。

本条贯穿始终的一个共同主题是：更高的速度通常可以用增加内存使用量来换取。跟踪运行最小值、最大值和平均值需要额外空间，但可以节省时间。缓存结果需要更多内存使用，但减少了结果被缓存后重新生成所需的时间。预取需要一个地方来存放预取的内容，但减少了访问这些内容所需的时间。这个故事在计算机科学中已久：你通常可以用空间换取时间。（不过，并非总是如此。使用更大的对象意味着更少的对象能放入虚拟内存或缓存页。在极少数情况下，使对象变大会降低软件性能，因为分页活动增加、缓存命中率下降，或两者兼而有之。你如何知道是否正在遭受此类问题？你进行性能分析，性能分析，再性能分析（参见第 16 条）。）

我在这条中提出的建议——即通过缓存和预取等过度急切策略来摊销预期计算的成本——与我在第 17 条中提出的关于惰性求值的建议并不矛盾。惰性求值是一种在必须支持其结果并非总是需要的操作时提高程序效率的技术。过度急切求值是一种在必须支持其结果几乎总是需要或其结果通常需要多次的操作时提高程序效率的技术。两者都比普通的急切求值更难以实现，但两者都可以在程序的行为特征证明额外编程工作是合理的情况下带来显著的性能改进。

### 第 19 条：理解临时对象的起源。

程序员私下交谈时，经常将仅在短时间内需要的变量称为“临时对象”。例如，在这个交换例程中，

```
template<class T>
void swap(T& object1, T& object2)
{
    T temp = object1;
    object1 = object2;
    object2 = temp;
}
```

通常将 temp 称为“临时对象”。然而，就 C++ 而言，temp 根本不是临时对象。它只是函数局部的一个对象。

C++ 中的真正临时对象是不可见的——它们不会出现在你的源代码中。它们在创建非堆对象但未命名时产生。这种无名对象通常在两种情况下产生：当应用隐式类型转换以使函数调用成功时，以及当函数返回对象时。理解这些临时对象如何以及为何被创建和销毁非常重要，因为与它们的构造和销毁相关的开销可能对程序性能产生明显影响。

首先考虑为了使函数调用成功而创建临时对象的情况。当传递给函数的对象类型与其绑定的参数类型不同时会发生这种情况。例如，考虑一个计算字符在字符串中出现次数的函数：

```
// returns the number of occurrences of ch in str
size_t countChar(const string& str, char ch);
char buffer[MAX_STRING_LEN];
char c;
// read in a char and a string; use setw to avoid
// overflowing buffer when reading the string
cin >> c >> setw(MAX_STRING_LEN) >> buffer;
cout << "There are " << countChar(buffer, c)
     << " occurrences of the character " << c
     << " in " << buffer << endl;
```

查看对 countChar 的调用。传递的第一个参数是 char 数组，但相应的函数参数是 const string 类型。只有当类型不匹配可以被消除时，此调用才能成功，而编译器会很乐意通过创建 string 类型的临时对象来消除它。该临时对象通过以 buffer 为参数调用 string 构造函数来初始化。然后，countChar 的 str 参数绑定到这个临时 string 对象。当包含对 countChar 调用的语句执行完毕时，临时对象会自动销毁。





像这样的转换很方便（虽然危险——参见第5条），但从效率角度来看，临时字符串对象的构造和销毁是不必要的开销。消除它有两种一般方法。一种是重新设计你的代码，使这样的转换无法发生。该策略在第5条中进行了探讨。另一种方法是修改你的软件，使转换变得不必要。第21条描述了如何做到这一点。

这些转换仅在按值传递对象或传递给常量引用参数时发生。当将对象传递给非常量引用参数时，不会发生这种情况。考虑这个函数：

```
void uppercasify(string& str); // changes all chars in
// str to upper case
```

在字符计数示例中，char数组可以成功传递给countChar，但在这里，尝试用char数组调用uppercasify会失败：

```
char subtleBookPlug[] = "Effective C++";
uppercasify(subtleBookPlug); // error!
```

不会创建临时对象来使调用成功。为什么？

假设创建了一个临时对象。那么该临时对象将被传递给uppercasify，uppercasify会修改临时对象，使其字符变为大写。但是函数调用的实际参数——subtleBookPlug——不会受到影响：只有从subtleBookPlug生成的临时字符串对象会被更改。这肯定不是程序员的本意。那个程序员将subtleBookPlug传递给uppercasify，并期望subtleBookPlug被修改。因此，对非常量引用对象的隐式类型转换将允许修改临时对象，而程序员期望修改的是非临时对象。这就是语言禁止为非常量引用参数生成临时对象的原因。常量引用参数不存在这个问题，因为这样的参数本身就是const，不能被更改。

创建临时对象的第二种情况是函数返回对象时。例如，operator+必须返回一个表示其操作数之和的对象。以类型Number为例，该类型的operator+将这样声明：

```
const Number operator+(const Number& lhs,
const Number& rhs);
```

该函数的返回值是一个临时对象，因为它没有名字：它只是函数的返回值。每次调用`operator+`时，都必须为构造和销毁这个对象付出代价。（关于返回值为`const`的原因，参见第6条。）

和往常一样，你不想承担这个成本。对于这个特定的函数，你可以通过切换到类似的函数`operator+=`来避免付出代价；第22条会告诉你这种转换。然而，对于大多数返回对象的函数来说，切换到其他函数不是一种选择，无法避免返回值的构造和销毁。至少，*概念上*无法避免。然而，在概念与现实之间，存在一个名为*优化*的模糊地带，有时你可以以一种方式编写返回对象的函数，使编译器能够优化掉临时对象。在这些优化中，最常见且最有用的是*返回值优化*，这是第20条的主题。

简而言之，临时对象可能代价高昂，因此你应尽可能消除它们。然而，更重要的是，要训练自己寻找可能创建临时对象的地方。每当你看到指向`const`的引用参数时，就存在创建临时对象绑定到该参数的可能性。每当你看到返回对象的函数时，就会创建一个临时对象（随后销毁）。学会寻找这样的结构，你对“幕后”编译器操作成本的洞察将显著提高。

### 第20条：促进返回值优化。

返回对象的函数让效率爱好者感到沮丧，因为按值返回（包括其隐含的构造函数和析构函数调用，参见第19条）无法消除。问题很简单：一个函数要么为了提供正确行为而必须返回对象，要么就不需要。如果需要，就无法摆脱被返回的对象。就这样。

考虑有理数的`operator*`函数：

```
class Rational {
public:
    Rational(int numerator = 0, int denominator = 1);
    ...
    int numerator() const;
    int denominator() const;
};
// For an explanation of why the return value is const,
// see Item 6
const Rational operator*(const Rational& lhs,
                         const Rational& rhs);
```

甚至不需要查看`operator*`的代码，我们就知道它必须返回一个对象，因为它返回两个任意数字的乘积。这些是*任意*数字。`operator*`怎么可能避免创建一个新对象来存放它们的乘积呢？它做不到，所以必须创建一个新对象并返回它。C++程序员从未费尽赫拉克勒斯之力去寻找消除按值返回的传说中的方法。

有时人们返回指针，这导致了这种语法上的荒谬：

```
// an unreasonable way to avoid returning an object
const Rational * operator*(const Rational& lhs,
                           const Rational& rhs);

Rational a = 10;
Rational b(1, 2);
Rational c = *(a * b);        // Does this look "natural"
// to you?
```

这也引发了一个问题。调用者应该删除函数返回的指针吗？答案通常是肯定的，而这通常会导致资源泄漏。

其他开发者返回引用。这会产生一种可以接受的语法，

```
// a dangerous (and incorrect) way to avoid returning
// an object
const Rational& operator*(const Rational& lhs,
                          const Rational& rhs);

Rational a = 10;
Rational b(1, 2);
Rational c = a * b;           // looks perfectly reasonable
```

但这样的函数无法以正确的方式实现。一种常见的尝试如下：

```
// another dangerous (and incorrect) way to avoid
// returning an object
const Rational& operator*(const Rational& lhs,
                          const Rational& rhs)
{
    Rational result(lhs.numerator() * rhs.numerator(),
                    lhs.denominator() * rhs.denominator());
    return result;
}
```

这个函数返回一个指向不再存在的对象的引用。具体来说，它返回局部对象result的引用，但result在operator*退出时会自动销毁。返回一个指向已销毁对象的引用几乎没有用处。

相信我：有些函数（operator*就是其中之一）确实必须返回对象。事情就是这样。不要与之对抗。你赢不了。

也就是说，你无法在消除那些需要按值返回的函数的按值返回方面取得胜利。但这是错误的战斗方式。从效率角度来看，你不应该关心函数是否返回对象，而只应该关心该对象的成本。你需要做的是将精力集中在寻找降低返回对象成本的方法上，而不是消除对象本身（我们现在认识到这是一场徒劳的追求）。如果这样的对象没有关联成本，谁在乎创建了多少个？

通常可以以一种方式编写返回对象的函数，使编译器能够消除临时对象的成本。诀窍是返回构造函数参数而不是对象，你可以这样做：

```
// an efficient and correct way to implement a
// function that returns an object
const Rational operator*(const Rational& lhs,
                         const Rational& rhs)
{
    return Rational(lhs.numerator() * rhs.numerator(),
                    lhs.denominator() * rhs.denominator());
}
```

仔细看看被返回的表达式。它看起来像是在调用Rational构造函数，事实上确实如此。你正通过这个表达式创建一个临时Rational。

```
Rational(lhs.numerator() * rhs.numerator(),
lhs.denominator() * rhs.denominator());
```

而函数正在为其返回值复制这个临时对象。





这种返回构造函数参数而非局部对象的做法，似乎并没有给你带来多少好处，因为你仍然需要为函数内部创建的临时对象的构造和析构付出代价，同时也需要为函数返回的对象的构造和析构付出代价。但你确实获得了一些东西。C++ 的规则允许编译器将临时对象优化掉。因此，如果你在如下上下文中调用 operator*，

```
Rational a = 10;
Rational b(1, 2);
Rational c = a * b;    // operator* is called here
```

你的编译器被允许消除 operator* 内部的临时对象以及 operator* 返回的临时对象。它们可以在为对象 c 分配的内存中构造由返回表达式定义的对象。如果你的编译器这样做，那么由于调用 operator* 而导致的临时对象总成本为零：不会创建任何临时对象。相反，你只需为一次构造函数调用付出代价——即创建 c 的那一次。此外，你无法做得比这更好了，因为 c 是一个命名对象，而命名对象无法被消除（另见项目 22）。† 不过，你可以通过将该函数声明为内联来消除调用 operator* 的开销：

```
// the most efficient way to write a function returning
// an object
inline const Rational operator*(const Rational& lhs,
                                const Rational& rhs)
{
    return Rational(lhs.numerator() * rhs.numerator(),
                    lhs.denominator() * rhs.denominator());
}
```

"是啊，是啊，"你咕哝道，"优化，舒优化。谁在乎编译器能做什么？我想知道它们实际做了什么。这些废话在真实编译器中有效吗？有效。这种特定的优化——通过使用函数的返回位置来消除局部临时对象（并可能用函数调用点的对象替换它）——既广为人知，也常被实现。它甚至有一个名字：返回值优化。事实上，为这种优化存在一个名称，可能解释了为什么它如此普遍。寻找 C++ 编译器的程序员可以询问供应商是否实现了返回值优化。如果一个供应商说有，而另一个说"什么？"，那么第一个供应商就拥有显著的竞争优势。啊，资本主义。有时候你就得喜欢它。

† 1996 年 7 月，ISO/ANSI 标准化委员会宣布，命名对象和未命名对象都可以通过返回值优化被优化掉。

### 项目 21：重载以避免隐式类型转换。

下面是一些看起来再合理不过的代码：

```
class UPInt {       // class for unlimited
public:             // precision integers
  UPInt();
  UPInt(int value);
  ...
};
// For an explanation of why the return value is const,
// see Item 6
const UPInt operator+(const UPInt& lhs, const UPInt& rhs);
UPInt upi1, upi2;
...
UPInt upi3 = upi1 + upi2;
```

这里没有任何意外。upi1 和 upi2 都是 UPInt 对象，因此将它们相加只是调用 UPInt 的 operator+。

现在考虑这些语句：

```
upi3 = upi1 + 10;
upi3 = 10 + upi2;
```

这些语句也能成功。它们通过创建临时对象来将整数 10 转换为 UPInt（另见项目 19）。

让编译器执行这种转换很方便，但为使转换工作而创建的临时对象是我们可能不愿承担的代价。就像大多数人想要政府福利却不想为其付费一样，大多数 C++ 程序员希望隐式类型转换而不愿为临时对象承担任何代价。但如果没有相当于赤字支出的计算手段，我们该如何做到呢？

我们可以退后一步，认识到我们的目标并非真的是类型转换。我们的目标是能够对 UPInt 和 int 参数的组合调用 operator+。隐式类型转换恰好是达到这一目的的一种手段，但我们不要混淆手段和目的。还有另一种方法可以使混合类型的 operator+ 调用成功，那就是从一开始就消除对类型转换的需求。如果我们希望能够将 UPInt 和 int 对象相加，我们只需要声明出来即可。我们通过声明多个函数来实现这一点，每个函数都有一组不同的参数类型：

```
const UPInt operator+(const UPInt& lhs,       // add UPInt
                      const UPInt& rhs);      // and UPInt
const UPInt operator+(const UPInt& lhs,
                     int rhs);        // add UPInt
                                        // and int
const UPInt operator+(int lhs,
                      const UPInt& rhs); // add int and
                                        // UPInt

UPInt upi1, upi2;

...

UPInt upi3 = upi1 + upi2;   // fine, no temporary for
                            // upi1 or upi2

upi3 = upi1 + 10;           // fine, no temporary for
                            // upi1 or 10

upi3 = 10 + upi2;           // fine, no temporary for
                            // 10 or upi2
```

一旦你开始通过重载来消除类型转换，你就有可能被当下的热情冲昏头脑，声明如下这样的函数：

```
const UPInt operator+(int lhs, int rhs); // error!
```

这种思路是合理的。对于类型 `UPInt` 和 `int`，我们希望对 `operator+` 的所有可能组合进行重载。鉴于上面的三个重载，唯一缺失的是接受两个 `int` 参数的 `operator+`，因此我们希望添加它。

无论合理与否，这个 C++ 游戏是有规则的，其中之一是每个重载运算符必须至少接受一个用户定义类型的参数。`int` 不是用户定义类型，因此我们不能重载仅接受该类型参数的运算符。（如果这条规则不存在，程序员将能够更改预定义操作的含义，这无疑会导致混乱。例如，上面尝试重载的 `operator+` 将更改 `int` 上加法的含义。我们真的希望人们能够这样做吗？）

避免临时对象的重载并不仅限于运算符函数。例如，在大多数程序中，你不会希望在所有可以接受 `char*` 的地方都允许 `string` 对象，反之亦然。同样，如果你使用像 `complex`（另见项目 35）这样的数值类，你会希望 `int` 和 `double` 等类型在任何需要数值对象的地方都是有效的。因此，任何接受 `string`、`char*`、`complex` 等类型参数的函数，都是通过重载来消除类型转换的合理候选者。

不过，切记 80-20 法则（另见项目 16）。除非你

### 项目 22：考虑使用 op= 而非独立的 op。

大多数程序员期望，如果他们能说诸如

```
x = x + y; x = x - y;
```

这样的话，他们也能说诸如

```
x += y; x -= y;
```

这样的话。如果 x 和 y 是用户定义类型，则不能保证这是成立的。就 C++ 而言，operator+、operator-、operator+=、operator-= 之间没有关系，因此如果你希望这三个运算符都存在并具有预期的关系，你必须自己实现它们。对于 -、*、/ 等运算符也是如此。

确保运算符的赋值版本（例如 operator+=）与独立版本（例如 operator+）之间存在自然关系的一个好方法，是使用前者来实现后者（另见项目 6）。这很容易做到：

```
class Rational {
  public:
  ...
  Rational& operator+=(const Rational& rhs);
  Rational& operator-=(const Rational& rhs);
};
```

```
// operator+ implemented in terms of operator+=; see
// Item 6 for an explanation of why the return value is
// const and page 109 for a warning about implementation
const Rational operator+(const Rational& lhs,
                         const Rational& rhs)
{
  return Rational(lhs) += rhs;
}
```

```
// operator- implemented in terms of operator-=
const Rational operator-(const Rational& lhs,
                         const Rational& rhs)
{
  return Rational(lhs) -= rhs;
}
```

在此示例中，运算符 += 和 -= 在其他地方从头实现，而 operator+ 和 operator- 调用它们以提供自身功能。采用这种设计，只需维护这些运算符的赋值版本。此外，假设


运算符的赋值版本位于类的公共接口中，因此独立运算符永远不需要成为类的友元。

如果你不介意将所有独立运算符放在全局作用域中，可以使用模板来消除编写独立函数的需要：

```
template<class T>
const T operator+(const T& lhs, const T& rhs)
{
    return T(lhs) += rhs;    // see discussion below
}

template<class T>
const T operator-(const T& lhs, const T& rhs)
{
    return T(lhs) -= rhs;    // see discussion below
}
...
```

有了这些模板，只要为某个类型 T 定义了运算符的赋值版本，如果需要，相应的独立运算符就会自动生成。

这一切固然很好，但迄今为止我们尚未考虑效率问题，而效率毕竟是本章的主题。这里值得注意的效率方面有三点。首先，一般来说，运算符的赋值版本比独立版本更高效，因为独立版本通常必须返回一个新对象，这会带来临时对象的构造和析构开销（参见条款 19 和 20）。运算符的赋值版本写入其左侧参数，因此不需要生成临时对象来保存运算符的返回值。

第二点是，通过同时提供运算符的赋值版本和独立版本，你允许你的类的客户端在效率和便利性之间做出艰难的权衡。也就是说，你的客户端可以决定是否像这样编写代码：

```
Rational a, b, c, d;
...
result = a + b + c + d;    // probably uses 3 temporary
                           // objects, one for each call
                           // to operator+
```

或者像这样：

```
result = a;    // no temporary needed
result += b;   // no temporary needed
result += c;   // no temporary needed
result += d;   // no temporary needed
```

前者更容易编写、调试和维护，并且大约 80% 的时间提供可接受的性能（参见条款 16）。后者更高效，而且，人们认为，对汇编语言程序员来说更直观。通过提供这两种选择，你让客户端使用更易读的独立运算符来开发和调试代码，同时仍保留用更高效的运算符赋值版本替换它们的权利。此外，通过用赋值版本来实现独立运算符，你确保当客户端在两者之间切换时，操作的语义保持不变。

最后关于效率的观察涉及实现独立运算符。再看一下 operator+ 的实现：

```
template<class T>
const T operator+(const T& lhs, const T& rhs)
{
    return T(lhs) += rhs;
}
```

表达式 T(lhs) 是对 T 的拷贝构造函数的调用。它创建一个值与 lhs 相同的临时对象。然后使用这个临时对象与 rhs 一起调用 operator+=，并将该操作的结果从 operator+ 返回。这段代码似乎过于晦涩。难道不应该像这样写吗？

```
template<class T>
const T operator+(const T& lhs, const T& rhs)
{
    T result(lhs);        // copy lhs into result
    return result += rhs; // add rhs to it and return
}
```

这个模板与上面的模板几乎等价，但有一个关键区别。第二个模板包含一个名为 result 的命名对象。由于该对象有名称，直到最近，返回值优化（参见条款 20）对于这种 operator+ 实现一直不可用（参见第 104 页的脚注）。第一个实现始终符合返回值优化的条件，因此你使用的编译器更有可能为其生成优化后的代码。

现在，诚实原则迫使我指出，表达式

```
return T(lhs) += rhs;
```

比大多数编译器愿意用于返回值优化的表达式更复杂。因此，上面的第一个实现可能会在函数内部让你付出一个临时对象的代价，就像使用名为 result 的命名对象一样。然而，事实是，无名对象在历史上比命名对象更容易消除，因此在命名对象和临时对象之间做出选择时，使用临时对象可能更好。它永远不会比它的命名同事花费更多，而且，尤其是在旧编译器上，它可能花费更少。

关于命名对象、无名对象和编译器优化的所有这些讨论都很有趣，但让我们不要忘记大局。大局是，运算符的赋值版本（例如 `operator+=`）通常比这些运算符的独立版本（例如 `operator+`）更高效。作为库设计者，你应该同时提供两者；作为应用程序开发者，当性能至关重要时，你应该考虑使用运算符的赋值版本而不是独立版本。

### 条款 23：考虑替代库。

库设计是一门妥协的艺术。理想的库应该小巧、快速、强大、灵活、可扩展、直观、普遍可用、支持良好、无使用限制且无缺陷。但这样的库并不存在。针对大小和速度优化的库通常不可移植。功能丰富的库很少直观。无缺陷的库范围有限。在现实世界中，你不可能什么都有；总得有所取舍。

不同的设计者对这些标准赋予不同的优先级。因此，他们在设计中牺牲的东西也不同。结果是，提供类似功能的两个库具有截然不同的性能特征，这并不罕见。

例如，考虑 iostream 和 stdio 库，这两个库每个 C++ 程序员都应该可以使用。iostream 库相对于其 C 版本有几个优势。例如，它是类型安全的，并且可扩展。然而，就效率而言，iostream 库通常不如 stdio，因为 stdio 通常产生的可执行文件比 iostream 产生的更小、更快。

首先考虑速度问题。了解 iostream 和 stdio 之间性能差异的一种方法是同时使用这两个库运行基准应用程序。现在，重要的是要记住，基准测试会说谎。不仅很难找到一组与程序或库“典型”用法相对应的输入，而且除非你有可靠的方法来确定你或你的客户有多“典型”，否则也是无用的。尽管如此，基准测试可以对解决问题的不同方法的相对性能提供 _一些_ 洞察，因此，虽然完全依赖它们是愚蠢的，但忽视它们也是愚蠢的。

让我们来看一个简单的基准程序，它只测试最基本的 I/O 功能。该程序从标准输入读取 30,000 个浮点数，并以固定格式将它们写入标准输出。iostream 和 stdio 库之间的选择在编译期间进行，由预处理器符号 `STDIO` 决定。如果定义了该符号，则使用 stdio 库；否则使用 iostream 库。

```cpp
#ifdef STDIO
#include <stdio.h>
#else
#include <iostream>
#include <iomanip>
using namespace std;
#endif
```

```cpp
const int VALUES = 30000;   // # of values to read/write
int main()
{
    double d;
    for (int n = 1; n <= VALUES; ++n) {
#ifdef STDIO
        scanf("%lf", &d);
        printf("%10.5f", d);
#else
        cin >> d;
        cout << setw(10)       // set field width
             << setprecision(5)   // set decimal places
             << setiosflags(ios::showpoint) // keep trailing 0s
             << setiosflags(ios::fixed)     // use these settings
             << d;
#endif
        if (n % 5 == 0) {
#ifdef STDIO
        printf("\n");
#else
        cout << '\n';
#endif
        }
    }
    return 0;
}
```

当该程序以正整数的自然对数作为输入时，它会产生如下输出：


| 0.00000 | 0.69315 | 1.09861 | 1.38629 | 1.60944 |
|---------|---------|---------|---------|---------|
| 1.79176 | 1.94591 | 2.07944 | 2.19722 | 2.30259 |
| 2.39790 | 2.48491 | 2.56495 | 2.63906 | 2.70805 |
| 2.77259 | 2.83321 | 2.89037 | 2.94444 | 2.99573 |
| 3.04452 | 3.09104 | 3.13549 | 3.17805 | 3.21888 |

Such output demonstrates, if nothing else, that it's possible to produce fixed-format I/O using iostreams. Of course,

```
cout << setw(10)
<< setprecision(5)
<< setiosflags(ios::showpoint)
<< setiosflags(ios::fixed)
<< d;
```

is nowhere near as easy to type as

```
printf("%10.5f", d);
```

but operator<< is both type-safe and extensible, and printf is neither.

I have run this program on several combinations of machines, operating systems, and compilers, and in every case the stdio version has been faster. Sometimes it's been only a little faster (about 20%), sometimes it's been substantially faster (nearly 200%), but I've never come across an iostream implementation that was as fast as the corresponding stdio implementation. In addition, the size of this trivial program's executable using stdio tends to be smaller (sometimes much smaller) than the corresponding program using iostreams. (For programs of a realistic size, this difference is rarely significant.)

Bear in mind that any efficiency advantages of stdio are highly implementation-dependent, so future implementations of systems I've tested or existing implementations of systems I haven't tested may show a negligible performance difference between iostreams and stdio. In fact, one can reasonably hope to discover an iostream implementation that's faster than stdio, because iostreams determine the types of their operands during compilation, while stdio functions typically parse a format string at runtime.

The contrast in performance between iostreams and stdio is just an example, however, it's not the main point. The main point is that different libraries offering similar functionality often feature different performance trade-offs, so once you've identified the bottlenecks in your software (via profiling — see Item 16), you should see if it's possible to remove those bottlenecks by replacing one library with another. If your program has an I/O bottleneck, for example, you might consider replacing iostreams with stdio, but if it spends a significant portion of its time on dynamic memory allocation and deallocation, you might see if there are alternative implementations of `operator new` and `operator delete` available (see Item 8). Because different libraries embody different design decisions regarding efficiency, extensibility, portability, type safety, and other issues, you can sometimes significantly improve the efficiency of your software by switching to libraries whose designers gave more weight to performance considerations than to other factors.

### 第 24 条：理解虚函数、多重继承、虚基类和 RTTI 的代价

C++ compilers must find a way to implement each feature in the language. Such implementation details are, of course, compiler-dependent, and different compilers implement language features in different ways. For the most part, you need not concern yourself with such matters. However, the implementation of some features can have a noticeable impact on the size of objects and the speed at which member functions execute, so for those features, it's important to have a basic understanding of what compilers are likely to be doing under the hood. The foremost example of such a feature is virtual functions.

When a virtual function is called, the code executed must correspond to the dynamic type of the object on which the function is invoked; the type of the pointer or reference to the object is immaterial. How can compilers provide this behavior efficiently? Most implementations use `virtual tables` and `virtual table pointers`. Virtual tables and virtual table pointers are commonly referred to as `vtbls` and `vptrs`, respectively.

A vtbl is usually an array of pointers to functions. (Some compilers use a form of linked list instead of an array, but the fundamental strategy is the same.) Each class in a program that declares or inherits virtual functions has its own vtbl, and the entries in a class's vtbl are pointers to the implementations of the virtual functions for that class. For example, given a class definition like this,

```
class C1 {
public:
C1();
virtual ~C1();
virtual void f1();
virtual int f2(char c) const;
virtual void f3(const string& s);
void f4() const;
...
};
```

C1's virtual table array will look something like this:

![](img/cf6caacae3d358edd9446ba5c4af14fa_130_0.png)

Note that the nonvirtual function f4 is not in the table, nor is C1's constructor. Nonvirtual functions -- including constructors, which are by definition nonvirtual -- are implemented just like ordinary C functions, so there are no special performance considerations surrounding their use.

If a class C2 inherits from C1, redefines some of the virtual functions it inherits, and adds some new ones of its own.

```
class C2: public C1 {
public:
C2(); // nonvirtual function
virtual ~C2(); // redefined function
virtual void f1(); // redefined function
virtual void f5(char *str); // new virtual function
...
};
```

its virtual table entries point to the functions that are appropriate for objects of its type. These entries include pointers to the C1 virtual functions that C2 chose not to redefine:

![](img/cf6caacae3d358edd9446ba5c4af14fa_130_1.png)

This discussion brings out the first cost of virtual functions: you have to set aside space for a virtual table for each class that contains virtual functions. The size of a class's vtbl is proportional to the number of virtual functions declared for that class (including those it inherits from its base classes). There should be only one virtual table per class, so the total amount of space required for virtual tables is not usually significant, but if you have a large number of classes or a large number of virtual functions in each class, you may find that the vtbls take a significant bite out of your address space.

Because you need only one copy of a class's vtbl in your programs, compilers must address a tricky problem: where to put it. Most programs and libraries are created by linking together many object files, but each object file is generated independently of the others. Which object file should contain the vtbl for any given class? You might think to put it in the object file containing main, but libraries have no main, and at any rate the source file containing main may make no mention of many of the classes requiring vtbls. How could compilers then know which vtbls they were supposed to create?

A different strategy must be adopted, and compiler vendors tend to fall into two camps. For vendors who provide an integrated environment containing both compiler and linker, a brute-force strategy is to generate a copy of the vtbl in each object file that might need it. The linker then strips out duplicate copies, leaving only a single instance of each vtbl in the final executable or library.

A more common design is to employ a heuristic to determine which object file should contain the vtbl for a class. Usually this heuristic is as follows: a class's vtbl is generated in the object file containing the definition (i.e., the body) of the first non-inline non-pure virtual function in that class. Thus, the vtbl for class C1 above would be placed in the object file containing the definition of C1::C1 (provided that function wasn't inline), and the vtbl for class C2 would be placed in that object file containing the definition of C2::~C2 (again, provided that function wasn't inline).

In practice, this heuristic works well, but you can get into trouble if you go overboard on declaring virtual functions inline. If all virtual functions in a class are declared inline, the heuristic fails, and most heuristic-based implementations then generate a copy of the class's vtbl in every object file that uses it. In large systems, this can lead to programs containing hundreds or thousands of copies of a class's vtbl! Most compilers following this heuristic give you some way to control vtbl generation manually, but a better solution to this problem is to avoid declaring virtual functions inline. As we'll see below, there are


当今编译器通常忽略虚函数的`inline`指令，这有充分的理由。

虚表是虚函数实现机制的一半，但单靠它们本身毫无用处。只有当有某种方式指示哪个vtbl对应于每个对象时，它们才变得有用，而建立这种对应关系正是虚表指针的职责。

每个其类声明了虚函数的对象都带有一个隐藏数据成员，指向该类的虚表。这个隐藏数据成员——即`vptr`——由编译器添加到对象中仅编译器知道的位置。从概念上讲，我们可以将带有虚函数的对象布局视为如下所示：

| 对象的数据成员 |
| 对象的vptr |

这张图显示vptr位于对象末尾，但别被迷惑：不同的编译器将它们放在不同的位置。在存在继承的情况下，对象的vptr通常被数据成员包围。多重继承使这种情况更加复杂，但我们稍后再讨论。目前，只需注意虚函数的第二个代价：你需要为每个包含虚函数的类的对象内部多付出一个指针的代价。

如果你的对象很小，这可能是一笔可观的开销。例如，如果你的对象平均包含四字节的成员数据，添加一个vptr可能会使它们的大小翻倍（假设vptr占用四字节）。在内存有限的系统上，这意味着你能创建的对象数量减少。即使在内存不受限制的系统上，你可能会发现软件性能下降，因为较大的对象意味着每个缓存或虚拟内存页面能容纳的对象更少，而这可能会增加你的分页活动。

假设我们有一个程序，其中包含几个类型为`C1`和`C2`的对象。基于我们刚刚看到的对象、vptr和vtbl之间的关系，我们可以将程序中的对象设想如下：

![](img/cf6caacae3d358edd9446ba5c4af14fa_133_0.png)

现在考虑这段程序片段：

```
void makeACall(C1 *pc1)
{
    pc1->f1();
}
```

这是通过指针pc1对虚函数f1的调用。仅通过查看这段代码，无法知道应该调用哪个f1函数——是C1::f1还是C2::f1——因为pc1可能指向一个C1对象或一个C2对象。尽管如此，你的编译器必须为makeACall内部对f1的调用生成代码，并且必须确保无论pc1指向什么，都调用正确的函数。它们通过生成代码来执行以下操作：

- 1. 沿对象的vptr找到其vtbl。这是一个简单的操作，因为编译器知道在对象内部哪里查找vptr。毕竟，是它们把它放在那里的。因此，这只需要一次偏移调整（以到达vptr）和一次指针间接寻址（以到达vtbl）。
- 2. 在vtbl中找到与被调用函数（本例中为f1）对应的指针。这也很简单，因为编译器为每个虚函数在表中分配一个唯一索引。此步骤的代价只是vtbl数组中的一个偏移量。
- 3. 调用步骤2中找到的指针所指向的函数。

如果我们想象每个对象都有一个名为vptr的隐藏成员，并且函数f1的vtbl索引为i，那么为语句

```
pC1->f1();
```

生成的代码是

```
(*pC1->vptr[i]) (pC1); // call the function pointed to by the
                             // i-th entry in the vtbl pointed to
                             // by pC1->vptr; pC1 is passed to the
                             // function as the "this" pointer
```

这几乎与非虚函数调用一样高效：在大多数机器上，它只多执行几条指令。因此，调用虚函数的代价基本上与通过函数指针调用函数的代价相同。虚函数本身通常不是性能瓶颈。

虚函数的真正运行时代价与它们与内联的交互有关。就所有实际目的而言，虚函数不会被内联。这是因为"inline"意味着"在编译期间，用被调用函数的函数体替换调用点"，而"virtual"意味着"等到运行时才查看调用的是哪个函数"。如果你的编译器不知道特定调用点将调用哪个函数，你就无法理解它们为什么不内联该函数调用。这是虚函数的第三个代价：你实际上放弃了内联。（虚函数在通过对象调用时可以被内联，但大多数虚函数调用是通过对象的指针或引用进行的，而此类调用不会被内联。因为此类调用是常态，所以虚函数实际上不会被内联。）

我们迄今所看到的一切都适用于单继承和多重继承，但当多重继承出现时，事情变得更加复杂。没有必要深入细节，但使用多重继承时，在对象中查找vptr的偏移计算变得更加复杂；单个对象中存在多个vptr（每个基类一个）；除了我们讨论过的独立vtbl之外，还必须为基类生成特殊的vtbl。结果，虚函数的每类和每对象空间开销都增加，运行时调用代价也略有增加。

多重继承常常导致对虚基类的需求。如果没有虚基类，当一个派生类有多条继承路径到达一个基类时，该基类的数据成员会在每个派生类对象中复制，派生类与基类之间每条路径一份。这种复制几乎从来不是程序员想要的，而将基类设为虚基类则消除了复制。然而，虚基类可能会带来其自身的代价，因为虚基类的实现通常使用指向虚基类部分的指针来避免复制，而其中一个或多个指针可能存储在你的对象内部。

例如，考虑这个，我通常称之为“可怕的多重继承菱形：”

```cpp
class A { ... };
class B: virtual public A { ... };
class C: virtual public A { ... };
class D: public B, public C { ... };
```

![](img/cf6caacae3d358edd9446ba5c4af14fa_135_0.png)

这里A是虚基类，因为B和C从它虚拟继承。使用某些编译器（尤其是旧编译器）时，类型D对象的布局可能如下所示：

![](img/cf6caacae3d358edd9446ba5c4af14fa_135_1.png)

将基类数据成员放在对象末尾似乎有点奇怪，但通常就是这样做的。当然，实现可以自由地以任何方式组织内存，因此你绝不应将此图视为超出对虚基类如何导致向对象添加隐藏指针的概念性概述之外的任何依据。有些实现添加的指针更少，有些则找到完全不添加指针的方法。（此类实现让vptr和vtbl发挥双重作用。）

如果我们将此图与之前显示虚表指针如何添加到对象的图结合起来，我们就会意识到，如果第119页层次结构中的基类A带有任何虚函数，那么类型D对象的内存布局可能如下所示：

| |
| --- |
| B数据成员 |
| vptr |
| 指向虚基类的指针 |
| C数据成员 |
| vptr |
| 指向虚基类的指针 |
| D数据成员 |
| A数据成员 |
| vptr |

这里我阴影了编译器添加的对象部分。这张图可能具有误导性，因为阴影区域与非阴影区域的比例由你的类中的数据量决定。对于小类，相对开销很大。对于包含更多数据的类，相对开销不那么显著，尽管通常仍然可以察觉。

上图中的一个奇特之处是，尽管涉及四个类，但只有三个vptr。实现可以自由生成四个vptr（如果它们愿意），但三个就足够了（事实证明B和D可以共享一个vptr），大多数实现都利用这个机会来减少编译器生成的开销。

我们现在已经了解了虚函数如何使对象变大并阻止内联，并考察了多重继承和虚基类如何也会增加对象的大小。因此，让我们转向最后一个主题：运行时类型识别（RTTI）的代价。

RTTI允许我们在运行时发现有关对象和类的信息，因此必须有一个地方来存储我们被允许查询的信息。这些信息存储在类型为type_info的对象中，你可以通过使用typeid运算符来访问类的type_info对象。

每个类只需要一份RTTI信息的副本，但必须有一种方法可以为任何对象获取该信息。实际上，这并不完全正确。语言规范规定，我们保证能获得关于对象动态类型的准确信息


只有当该类型至少具有一个虚函数时才成立。这使得RTTI数据听起来很像虚函数表。我们每个类只需要一份信息副本，并且需要一种方法从任何包含虚函数的对象中获取适当的信息。RTTI与虚函数表之间的这种平行关系并非巧合：RTTI的设计就是为了以类的vtbl为基础来实现。

例如，vtbl数组的索引0可能包含指向与该vtbl对应的类的type_info对象的指针。第114页中类C1的vtbl则如下所示：

![](img/cf6caacae3d358edd9446ba5c4af14fa_137_0.png)

使用这种实现方式，RTTI的空间开销是每个类vtbl中的一个额外条目，加上每个类的type_info对象的存储开销。然而，正如虚表的内存对大多数应用来说不太可能被注意到一样，你也不太可能因为type_info对象的大小而遇到问题。

下表总结了虚函数、多重继承、虚基类和RTTI的主要开销：

| 特性 | 增加对象大小 | 增加每类数据 | 减少内联 |
| :--- | :--- | :--- | :--- |
| 虚函数 | 是 | 是 | 是 |
| 多重继承 | 是 | 是 | 否 |
| 虚基类 | 经常 | 有时 | 否 |
| RTTI | 否 | 是 | 否 |

有些人看到这个表会惊愕不已。“我还是坚持用C！”，他们宣称。这也说得通。但请记住，这些特性中的每一项都提供了你否则不得不亲手编写的功能。在大多数情况下，你的手动模拟可能比编译器生成的代码效率更低、鲁棒性更差。例如，使用嵌套switch语句或层叠if-then-else语句来模拟虚函数调用，产生的代码比虚函数调用更多，运行速度也更慢。此外，你还必须手动跟踪对象类型，这意味着你的对象自带类型标签；因此，你往往甚至无法获得更小对象的好处。

理解虚函数、多重继承、虚基类和RTTI的开销很重要，但同样重要的是要明白，如果你需要这些特性提供的功能，你总得为此付出代价，无可避免。有时你有正当理由绕过编译器生成的服务。例如，隐藏的vptr和指向虚基类的指针可能会使将C++对象存储在数据库中或跨进程边界移动它们变得困难，因此你可能希望以一种更容易完成这些其他任务的方式来模拟这些特性。然而，从效率角度来看，你亲手编写这些特性，不太可能比编译器生成的实现做得更好。

## 技巧

本书大部分内容涉及编程准则。这样的准则很重要，但没有程序员仅靠准则就能生存。根据老电视节目《Felix the Cat》，“每当他陷入困境时，他就会伸手进他的技巧包。”好吧，如果卡通人物可以有一个技巧包，C++程序员也可以。请将本章视为你技巧包的入门套装。

在设计C++软件时，有些问题会反复出现。如何让构造函数和非成员函数表现得像虚函数？如何限制类的实例数量？如何防止对象在堆上创建？如何保证它们会在那里创建？如何创建对象，使其在其他类的成员函数被调用时自动执行某些操作？如何让不同对象共享数据结构，同时让客户端误以为每个对象都有自己的副本？如何区分operator[]的读取和写入用法？如何创建一个行为取决于多个对象动态类型的虚函数？

本章将回答所有这些问题（以及更多问题），其中我描述了C++程序员常遇到问题的经过验证的解决方案。我称这些解决方案为技巧，但它们也被称为惯用语，并且在以样式化方式记录时，被称为模式。无论你如何称呼它们，接下来的信息在你进行日常实际软件开发的小规模交锋时都将对你大有裨益。它还应该让你相信，无论你想做什么，在C++中几乎肯定都有方法可以实现。

### 第25条：虚拟化构造函数和非成员函数

乍一看，谈论“虚拟构造函数”似乎说不通。当你持有对象的指针或引用但不知道对象的实际类型时，你会调用虚函数以实现特定于类型的行为。只有在你尚未拥有对象但确切知道想要哪种类型时，才会调用构造函数。那么，如何谈论虚拟构造函数呢？

这很容易。虽然虚拟构造函数可能看起来荒谬，但它们非常有用。（如果你认为荒谬的想法从来都没有用，那你如何解释现代物理学的成功？）例如，假设你正在编写用于处理通讯的应用程序，通讯由文本或图形组件组成。你可以这样组织事物：

```
class NLComponent { // abstract base class for
public: // newsletter components
    ...
}; // contains at least one
// pure virtual function
class TextBlock: public NLComponent {
public:
    ... // contains no pure virtual
// functions
};
class Graphic: public NLComponent {
public:
    ... // contains no pure virtual
// functions
};
class NewsLetter { // a newsletter object
public: // consists of a list of
... // NLComponent objects
private:
    list<NLComponent*> components;
};
```

这些类的关系如下：

![](img/cf6caacae3d358edd9446ba5c4af14fa_140_0.png)

NewsLetter内部使用的list类是标准模板库的一部分，而标准模板库是标准C++库的一部分（参见第35条）。

list类型的对象表现得像双向链表，尽管它们不一定以这种方式实现。

当不处理NewsLetter对象时，它们可能会被存储在磁盘上。为了支持从其磁盘表示创建NewsLetter，给NewsLetter一个接受istream的构造函数会很方便。构造函数在创建必要的内存数据结构时会从流中读取信息：

```cpp
class NewsLetter {
public:
    NewsLetter(istream& str);
    ...
};
```

此构造函数的伪代码可能如下，

```
NewsLetter::NewsLetter(istream& str)
{
    while (str) {
        read the next component object from str;
        add the object to the list of this
        newsletter's components;
    }
}
```

或者，在将棘手的内容移动到名为readComponent的单独函数后，如下所示：

```cpp
class NewsLetter {
public:
    ...
private:
    // read the data for the next NLComponent from str,
    // create the component and return a pointer to it
    static NLComponent * readComponent(istream& str);
    ...
};
```

```
NewsLetter::NewsLetter(istream& str)
{
    while (str) {
        // add the pointer returned by readComponent to the
        // end of the components list; "push_back" is a list
        // member function that inserts at the end of the list
        components.push_back(readComponent(str));
    }
}
```

考虑readComponent的作用。它根据读取的数据创建一个新对象，可以是TextBlock或Graphic。因为它创建新对象，它的行为很像构造函数，但因为它可以创建不同类型的对象，我们称之为虚拟构造函数。虚拟构造函数是根据给定的输入创建不同类型对象的函数。虚拟构造函数在许多场景中都很有用，其中仅一个场景是从磁盘（或通过网络连接或磁带等）读取对象信息。

一种特殊的虚拟构造函数——虚拟拷贝构造函数——也非常有用。虚拟拷贝构造函数返回调用该函数的对象的新副本的指针。由于这种行为，虚拟拷贝构造函数通常被命名为copySelf、cloneSelf，或如下所示的简单clone。很少有函数的实现比这更直接：

```
class NLComponent {
public:
    // declaration of virtual copy constructor
    virtual NLComponent * clone() const = 0;
    ...
};
```

```
class TextBlock: public NLComponent {
public:
    virtual TextBlock * clone() const // virtual copy
    { return new TextBlock(*this); } // constructor
    ...
};
```

```
class Graphic: public NLComponent {
public:
    virtual Graphic * clone() const // virtual copy
    { return new Graphic(*this); } // constructor
    ...
};
```

如你所见，一个类的虚拟拷贝构造函数只是调用其实际拷贝构造函数。因此，“copy”对两个函数的含义相同。如果实际拷贝构造函数执行浅拷贝，虚拟拷贝构造函数也执行浅拷贝。如果实际拷贝构造函数执行深拷贝，虚拟拷贝构造函数也执行深拷贝。如果实际拷贝构造函数做一些花哨的事情，比如引用计数或写时复制（参见第29条），虚拟拷贝构造函数也会这样做。一致性——多么美妙的事情。

请注意，上述实现利用了相对较近期采用的虚函数返回类型规则的放宽。派生类对基类虚函数的重新定义不再必须声明相同的返回类型。相反，如果



函数的返回类型是指向基类的指针（或引用），派生类的函数可以返回指向从该基类派生的类的指针（或引用）。这不会在 C++ 的类型系统中留下任何漏洞，并且使得可以准确地声明诸如虚拟拷贝构造函数之类的函数。这就是为什么 TextBlock 的 clone 可以返回 TextBlock*，而 Graphic 的 clone 可以返回 Graphic*，即使 NLComponent 的 clone 的返回类型是 NLComponent*。

```cpp
class NewsLetter {
public:
  NewsLetter(const NewsLetter& rhs);
  ...
private:
  list<NLComponent*> components;
};

NewsLetter::NewsLetter(const NewsLetter& rhs)
{
  // iterate over rhs's list, using each element's
  // virtual copy constructor to copy the element into
  // the components list for this object. For details on
  // how the following code works, see Item 35.
  for (list<NLComponent*>::const_iterator it =
       rhs.components.begin();
       it != rhs.components.end();
       ++it)
    // "it" points to the current element of rhs.components,
    // so call that element's clone function to get a copy
    // of the element, and add that copy to the end of
    // this object's list of components
    components.push_back((*it)->clone());
}
```

除非你熟悉标准模板库，否则这段代码看起来很奇怪。我知道，但思路很简单：只需遍历正在复制的 NewsLetter 对象的组件列表，并对列表中的每个组件调用其虚拟拷贝构造函数。我们在这里需要虚拟拷贝构造函数，因为列表包含指向 NLComponent 对象的指针，但我们知道每个指针实际上都指向一个 TextBlock 或 Graphic。我们想要复制指针实际指向的内容，而虚拟拷贝构造函数正是为此而设。

#### 让非成员函数表现得像虚函数

正如构造函数不能真正成为虚函数一样，非成员函数也不能。然而，正如构思构造不同类型新对象的函数是有意义的一样，构思其行为取决于参数动态类型的非成员函数也是有意义的。例如，假设你想为 TextBlock 和 Graphic 类实现输出运算符。解决这个问题的显而易见的方法是将输出运算符设为虚函数。然而，输出运算符是 operator<<，该函数将 ostream& 作为其左侧参数；这实际上排除了将其设为 TextBlock 或 Graphic 类成员函数的可能性。

（这可以做到，但看看会发生什么：

```cpp
class NLComponent {
public:
  // unconventional declaration of output operator
  virtual ostream& operator<<(ostream& str) const = 0;
  ...
};

class TextBlock: public NLComponent {
public:
  // virtual output operator (also unconventional)
  virtual ostream& operator<<(ostream& str) const;
};

class Graphic: public NLComponent {
public:
  // virtual output operator (still unconventional)
  virtual ostream& operator<<(ostream& str) const;
};

TextBlock t;
Graphic g;
...
t << cout;    // print t on cout via
              // virtual operator<<; note
              // unconventional syntax
g << cout;    // print g on cout via
              // virtual operator<<; note
              // unconventional syntax
```

客户端必须将流对象放在“<<”符号的右侧，这违背了输出运算符的惯例。为了恢复正常语法，我们将 operator<< 移出 TextBlock 和 Graphic 类，但如果这样做，我们就无法再将其声明为虚函数了。）

另一种方法是声明一个用于打印的虚函数（例如 print），并为 TextBlock 和 Graphic 类定义它。但如果我们这样做，打印 TextBlock 和 Graphic 对象的语法将与语言中其他类型的语法不一致，后者都依赖 operator<< 作为其输出运算符。

这两种方案都不太令人满意。我们想要的是一个名为 operator<< 的非成员函数，它表现出类似 print 的虚函数的行为。对我们想要什么的描述，实际上与如何实现它的描述非常接近。我们同时定义 operator<< 和 print，并让前者调用后者！

```cpp
class NLComponent {
public:
    virtual ostream& print(ostream& s) const = 0;
    ...
}

class TextBlock: public NLComponent {
public:
    virtual ostream& print(ostream& s) const;
    ...
}

class Graphic: public NLComponent {
public:
    virtual ostream& print(ostream& s) const;
    ...
};

inline
ostream& operator<<(ostream& s, const NLComponent& c)
{
    return c.print(s);
}
```

因此，表现得像虚函数的非成员函数很容易实现。你编写虚函数来完成工作，然后编写一个非虚函数，它只负责调用该虚函数。当然，为了避免为这种语法技巧付出函数调用的代价，你会将非虚函数内联。

现在你知道如何让非成员函数对其一个参数表现得像虚函数了，你可能会想知道是否可以让它们对多个参数表现得像虚函数。可以，但并不容易。有多难？请参阅 Item 31；它专门讨论这个问题。

### Item 26：限制类的对象数量

好吧，你对对象情有独钟，但有时你希望给自己的这种痴迷设定界限。例如，你的系统中只有一台打印机，因此你希望以某种方式将打印机对象的数量限制为一。或者你只有 16 个文件描述符可以分配，因此你必须确保永远不会存在超过这个数量的文件描述符对象。如何做到这些？如何限制对象的数量？

如果这是一个数学归纳法证明，我们可能会从 n = 1 开始，然后在此基础上构建。幸运的是，这既不是证明也不是归纳。而且，从 n = 0 开始似乎很有启发性，所以我们就从这里开始。你如何完全防止对象被实例化？

#### 允许零个或一个对象

每次实例化对象时，我们可以肯定一件事：会调用构造函数。既然如此，防止特定类的对象被创建的最简单方法是将该类的构造函数声明为私有：

```cpp
class CantBeInstantiated {
  private:
    CantBeInstantiated();
    CantBeInstantiated(const CantBeInstantiated&);
    ...
};
```

在剥夺所有人创建对象的权利后，我们可以有选择地放宽限制。例如，如果我们想要创建一个打印机类，但又希望遵守只有一台打印机可用的约束，我们可以将打印机对象封装在一个函数中，这样每个人都可以访问打印机，但只会创建一个打印机对象：

```cpp
class PrintJob;         // forward declaration
class Printer {
public:
    void submitJob(const PrintJob& job);
    void reset();
    void performSelfTest();
    ...
friend Printer& thePrinter();

private:
    Printer();
    Printer(const Printer& rhs);
    ...
};
Printer& thePrinter()
{
    static Printer p;       // the single printer object
    return p;
}
```

这种设计包含三个独立的部分。首先，Printer 类的构造函数是私有的。这抑制了对象的创建。其次，全局函数 thePrinter 被声明为该类的友元。这使得 thePrinter 能够摆脱私有构造函数所施加的限制。最后，thePrinter 包含一个静态 Printer 对象。这意味着只会创建一个对象。

客户端代码在希望与系统中唯一的打印机交互时，会引用 thePrinter。通过返回对 Printer 对象的引用，thePrinter 可以在任何可以使用 Printer 对象本身的上下文中使用：

```cpp
class PrintJob {
public:
    PrintJob(const string& whatToPrint);
    ...
};
string buffer;
...       // put stuff in buffer
thePrinter().reset();
thePrinter().submitJob(buffer);
```

当然，thePrinter 可能让你觉得是对全局命名空间的不必要添加。“是的，”你可能会说，“作为全局函数，它看起来更像全局变量，但全局变量很不雅，我更愿意将所有与打印机相关的功能都本地化到 Printer 类中。”好吧，我可不想和使用像 gauche 这样词的人争论。thePrinter 同样可以轻松地成为 Printer 的静态成员函数，这样它就正好在你想要的位置。它还消除了对友元声明的需求，而许多人认为友元声明本身也很俗气。使用静态成员函数，Printer 看起来像这样：



```
class Printer {
public:
    static Printer& thePrinter();
    ...
private:
    Printer();
    Printer(const Printer& rhs);
    ...
};
Printer& Printer::thePrinter()
{
    static Printer p;
    return p;
}
```

Clients must now be a bit wordier when they refer to the printer:

```
Printer::thePrinter().reset();
Printer::thePrinter().submitJob(buffer);
```

Another approach is to move Printer and thePrinter out of the global scope and into a namespace. Namespaces are a recent addition to C++. Anything that can be declared at global scope can also be declared in a namespace. This includes classes, structs, functions, variables, objects, typedefs, etc. The fact that something is in a namespace doesn't affect its behavior, but it does prevent name conflicts between entities in different namespaces. By putting the Printer class and the thePrinter function into a namespace, we don't have to worry about whether anyone else happened to choose the names Printer or thePrinter for themselves; our namespace prevents name conflicts.

Syntactically, namespaces look much like classes, but there are no public, protected, or private sections; everything is public. This is how we'd put Printer and thePrinter into a namespace called PrintingStuff:

```
namespace PrintingStuff {
class Printer {
public:        // this class is in the
               // PrintingStuff namespace
    void submitJob(const PrintJob& job);
    void reset();
    void performSelfTest();
    ...
private:
    Printer();
    Printer(const Printer& rhs);
    ...
};
friend Printer& thePrinter();
Printer& thePrinter()        // so is this function
{
    static Printer p;
    return p;
}                            // this is the end of the
                             // namespace
```

Given this namespace, clients can refer to `thePrinter` using a fully-qualified name (i.e., one that includes the name of the namespace).

```
PrintingStuff::thePrinter().reset();
PrintingStuff::thePrinter().submitJob(buffer);
```

but they can also employ a `using declaration` to save themselves key-strokes:

```
using PrintingStuff::thePrinter; // import the name
                                     // "thePrinter" from the
                                     // namespace "PrintingStuff"
                                     // into the current scope
thePrinter().reset();            // now thePrinter can be
thePrinter().submitJob(buffer);  // used as if it were a
                                   // local name
```

There are two subtleties in the implementation of `thePrinter` that are worth exploring. First, it's important that the single `Printer` object be static in a `function` and not in a class. An object that's static in a class is, for all intents and purposes, `always` constructed (and destructed), even if it's never used. In contrast, an object that's static in a function is created the first time through the function, so if the function is never called, the object is never created. (You do, however, pay for a check each time the function is called to see whether the object needs to be created.) One of the philosophical pillars on which C++ was built is the idea that you shouldn't pay for things you don't use, and defining an object like our printer as a static object in a function is one way of adhering to this philosophy. It's a philosophy you should adhere to whenever you can.

There is another drawback to making the printer a class static versus a function static, and that has to do with its time of initialization. We know exactly when a function static is initialized: the first time through the function at the point where the static is defined. The situation with a class static (or, for that matter, a global static, should you be so gauche as to use one) is less well defined. C++ offers certain guarantees regarding the order of initialization of statics within a particular translation unit (i.e., a body of source code that yields a single object file), but it says nothing about the initialization order of static objects in different translation units. In practice, this turns out to be a source of countless headaches. Function statics, when they can be made to suffice, allow us to avoid these headaches. In our example here, they can, so why suffer?

The second subtlety has to do with the interaction of inlining and static objects inside functions. Look again at the code for the non-member version of thePrinter:

```
Printer& thePrinter()
{
    static Printer p;
    return p;
}
```

Except for the first time through this function (when p must be constructed), this is a one-line function — it consists entirely of the statement “return p;”. If ever there were a good candidate for inlining, this function would certainly seem to be the one. Yet it’s not declared inline. Why not?

Consider for a moment why you'd declare an object to be static. It's usually because you want only a single copy of that object, right? Now consider what inline means. Conceptually, it means compilers should replace each call to the function with a copy of the function body, but for non-member functions, it also means something else. It means the functions in question have internal linkage.

You don't ordinarily need to worry about such linguistic mumbo jumbo, but there is one thing you must remember: functions with internal linkage may be duplicated within a program (i.e., the object code for the program may contain more than one copy of each function with internal linkage), and this duplication includes static objects contained within the functions. The result? If you create an inline non-member function containing a local static object, you may end up with more than one copy of the static object in your program! So don't create inline non-member functions that contain local static data.†

But maybe you think this business of creating a function to return a reference to a hidden object is the wrong way to go about limiting the number of objects in the first place. Perhaps you think it's better to simply count the number of objects in existence and throw an exception in a constructor if too many objects are requested. In other words, maybe you think we should handle printer creation like this:

```
class Printer {
public:
    class TooManyObjects{}; // exception class for use
    // when too many objects
    // are requested

    Printer();
    ~Printer();
    ...

private:
    static size_t numObjects;
    Printer(const Printer& rhs); // there is a limit of 1
    Printer(); // Printer, so never allow
}; // copying
```

The idea is to use numObjects to keep track of how many Printer objects are in existence. This value will be incremented in the class constructor and decremented in its destructor. If an attempt is made to construct too many Printer objects, we throw an exception of type TooManyObjects:

```
// Obligatory definition of the class static
// size_t Printer::numObjects = 0;
Printer::Printer()
{
    if (numObjects >= 1)
        throw TooManyObjects();
    }
    proceed with normal construction here;
    ++numObjects;
}
Printer::~Printer()
{
    perform normal destruction here;
    --numObjects;
}
```

This approach to limiting object creation is attractive for a couple of reasons. For one thing, it's straightforward — everybody should be able to understand what's going on. For another, it's easy to generalize so that the maximum number of objects is some number other than one.

#### Contexts for Object Construction

There is also a problem with this strategy. Suppose we have a special kind of printer, say, a color printer. The class for such printers would have much in common with our generic printer class, so of course we'd inherit from it:

```
class ColorPrinter: public Printer {
 ...
 };
```

Now suppose we have one generic printer and one color printer in our system:

```
Printer p;
ColorPrinter cp;
```

How many Printer objects result from these object definitions? The answer is two: one for p and one for the part of cp. At runtime, a TooManyObjects exception will be thrown during the construction of the base class part of cp. For many programmers, this is neither what they want nor what they expect. (Designs that avoid having concrete classes inherit from other concrete classes do not suffer from this problem. For details on this design philosophy, see Item 33.)

A similar problem occurs when Printer objects are contained inside other objects:

```
class CPFMachine { // for machines that can
private: // copy, print, and fax
 Printer p; // for printing capabilities
 FaxMachine f; // for faxing capabilities
 CopyMachine c; // for copying capabilities
 ...
};
```

```
CPFMachine m1; // fine
CPFMachine m2; // throws TooManyObjects exception
```

The problem is that Printer objects can exist in three different contexts: on their own, as base class parts of more derived objects, and embedded inside larger objects. The presence of these different contexts significantly muddies the waters regarding what it means to keep track of the “number of objects in existence,” because what you consider to be the existence of an object may not jibe with your compilers’.

Often you will be interested only in allowing objects to exist on their own, and you will wish to limit the number of those kinds of instantiations. That restriction is easy to satisfy if you adopt the strategy exem-



由我们最初的 Printer 类简化，因为 Printer 构造函数是私有的，并且（在没有友元声明的情况下）带有私有构造函数的类不能用作基类，也不能嵌入到其他对象中。

你无法从带有私有构造函数的类派生，这一事实引出了一种防止派生的通用方案，该方案不一定非要与限制对象实例化相耦合。例如，假设你有一个名为 FSA 的类，用于表示有限状态自动机。（这种状态机在许多场景中都很有用，其中包括用户界面设计。）再假设你希望允许创建任意数量的 FSA 对象，但又希望确保没有任何类会从 FSA 继承。（这样做的一个理由可能是为了证明 FSA 中存在非虚析构函数的合理性。如第 24 条所述，没有虚函数的类所产生的对象比带有虚函数的等效类更小。）以下是如何设计 FSA 以同时满足这两个标准：

```
class FSA {
public:
    // pseudo-constructors
    static FSA * makeFSA();
    static FSA * makeFSA(const FSA& rhs);
    ...

private:
    FSA();
    FSA(const FSA& rhs);
    ...
}

FSA * FSA::makeFSA()
{ return new FSA(); }

FSA * FSA::makeFSA(const FSA& rhs)
{ return new FSA(rhs); }
```

与始终返回单个对象引用的 thePrinter 函数不同，每个 makeFSA 伪构造函数都返回指向唯一对象的指针。这正是允许创建无限数量 FSA 对象的原因。

这很好，但每个伪构造函数都调用 new 这一事实意味着调用者必须记得调用 delete。否则将引入资源泄漏。希望在退出当前作用域时自动调用 delete 的调用者，可以将 makeFSA 返回的指针存储在 auto_ptr 对象中（参见第 9 条）；此类对象在自身超出作用域时会自动删除其所指向的内容：

```
// indirectly call default FSA constructor
auto_ptr<FSA> pfsa1(FSA::makeFSA());

// indirectly call FSA copy constructor
auto_ptr<FSA> pfsa2(FSA::makeFSA(*pfsa1));
...
// use pfsa1 and pfsa2 as normal pointers,
// but don't worry about deleting them
```

#### 允许对象来来去去

我们现在知道如何设计一个只允许单个实例化的类，我们知道跟踪特定类的对象数量之所以复杂，是因为对象构造函数在三种不同的上下文中被调用，并且我们知道可以通过将构造函数设为私有来消除围绕对象计数的混淆。值得做最后一个观察。我们使用 thePrinter 函数来封装对单个对象的访问，这将 Printer 对象的数量限制为一个，但它也将我们限制为每次程序运行只有一个 Printer 对象。结果，不可能编写这样的代码：

```
create Printer object p1;
use p1;
destroy p1;
create Printer object p2;
use p2;
destroy p2;
...
```

这种设计一次从不实例化多于一个 Printer 对象，但它确实在程序的不同部分使用不同的 Printer 对象。不允许这样做似乎有些不合理。毕竟，我们从未违反过只允许存在一个打印机的约束。难道没有办法使其合法吗？

有。我们所要做的就是将之前使用的对象计数代码与刚才看到的伪构造函数结合起来：

```
class Printer {
public:
    class TooManyObjects{};
    // pseudo-constructor
    static Printer * makePrinter();
    ~Printer();

    void submitJob(const PrintJob& job);
    void reset();
    void performSelfTest();
    ...

private:
    static size_t numObjects;

    Printer();
    Printer(const Printer& rhs); // we don't define this
    // function, because we'll
    // never allow copying
}

// Obligatory definition of class static
size_t Printer::numObjects = 0;

Printer::Printer()
{
    if (numObjects >= 1) {
        throw TooManyObjects();
    }
    proceed with normal object construction here;
    ++numObjects;
}

Printer * Printer::makePrinter()
{
    return new Printer;
}
```

如果在请求过多对象时抛出异常的想法让你觉得过于严厉，你可以让伪构造函数改为返回空指针。当然，客户端在使用它之前必须先检查这一点。

客户端使用这个 Printer 类就像使用任何其他类一样，只是他们必须调用伪构造函数而不是真正的构造函数：

```
Printer p1; // error! default ctor is
// private

Printer *p2 =
Printer::makePrinter(); // fine, indirectly calls
// default ctor

Printer p3 = *p2; // error! copy ctor is
// private

p2->performSelfTest(); // all other functions are
p2->reset(); // called as usual

...

delete p2; // avoid resource leak; this
// would be unnecessary if
// p2 were an auto_ptr
```

这种技术很容易推广到任意数量的对象。我们所要做的就是将硬编码的常数 1 替换为特定于类的值，然后取消对复制对象的限制。例如，我们的 Printer 类的以下修订实现允许最多存在 10 个 Printer 对象：

```
class Printer {
public:
    class TooManyObjects{};
    // pseudo-constructors
    static Printer * makePrinter();
    static Printer * makePrinter(const Printer& rhs);
    ...

private:
    static size_t numObjects;
    static const size_t maxObjects = 10; // see below
    Printer();
    Printer(const Printer& rhs);
};
// Obligatory definitions of class statics
size_t Printer::numObjects = 0;
const size_t Printer::maxObjects;
Printer::Printer()
{
    if (numObjects >= maxObjects) {
        throw TooManyObjects();
    }
    ...
}
Printer::Printer(const Printer& rhs)
{
    if (numObjects >= maxObjects) {
        throw TooManyObjects();
    }
    ...
}
Printer * Printer::makePrinter()
{ return new Printer; }
Printer * Printer::makePrinter(const Printer& rhs)
{ return new Printer(rhs); }
```

如果你的编译器对上面类定义中 Printer::maxObjects 的声明感到不满，请不要惊讶。特别是，要做好它们抱怨将 10 指定为该变量初始值的准备。在类定义内部为静态 const 成员（整数类型，例如 int、char、enum 等）指定初始值的功能只是相对较近期才添加到 C++ 中的，因此有些编译器尚不允许这样做。如果你的编译器尚未更新，可以通过将 maxObjects 声明为私有匿名枚举中的枚举常量来安抚它们，

```
class Printer {
private:
    enum { maxObjects = 10 }; // within this class,
                              // maxObjects is the
                              // constant 10
};
```

或者像非 const 静态成员一样初始化该常量静态成员：

```
class Printer {
private:
    static const size_t maxObjects; // no initial value given
    ...
};
// this goes in a single implementation file
const size_t Printer::maxObjects = 10;
```

后一种方法与上面的原始代码效果相同，但显式指定初始值更易于其他程序员理解。当你的编译器支持在类定义中为 const 静态成员指定初始值时，你应该利用该功能。

#### 对象计数基类

除了静态成员的初始化问题，上述方法效果极佳，但仍有一个方面令人耿耿于怀。如果我们有很多像 Printer 这样需要限制实例化的类，就不得不为每个类重复编写这段代码。那将是令人乏味至极的工作。鉴于 C++ 这种花哨的语言，我们似乎应该能够自动化这个过程。难道没有办法将计数实例的概念封装并打包到一个类中吗？

我们可以轻松地设计一个用于计数对象实例的基类，并让像 Printer 这样的类从中继承，但结果发现我们可以做得更好。我们实际上可以想出一种方法来封装整个计数机制，我的意思是，不仅包括操作实例计数的函数，还包括实例计数本身。（当我们在第 29 条中检查引用计数时，会看到需要类似的技巧。）





Printer 类中的计数器是静态变量 numObjects，因此我们需要将该变量移入一个实例计数类。不过，我们也需要确保每个正在统计其实例的类都有独立的计数器。使用计数类模板可以让我们自动生成适当数量的计数器，因为我们可以将计数器设为模板生成的类的静态成员：

```
template<class BeingCounted>
class Counted {
public:
    class TooManyObjects{}; // for throwing exceptions
    static size_t objectCount() { return numObjects; }

protected:
    Counted();
    Counted(const Counted& rhs);
    ~Counted() { --numObjects; }

private:
    static size_t numObjects;
    static const size_t maxObjects;

    void init(); // to avoid ctor code
}; // duplication

template<class BeingCounted>
Counted<BeingCounted>::Counted()
{ init(); }

template<class BeingCounted>
Counted<BeingCounted>::Counted(const Counted<BeingCounted>&)
{ init(); }

template<class BeingCounted>
void Counted<BeingCounted>::init()
{
    if (numObjects >= maxObjects) throw TooManyObjects();
    ++numObjects;
}
```

从该模板生成的类设计为仅用作基类，因此构造函数和析构函数为 protected。请注意使用私有成员函数 init 来避免在两个 Counted 构造函数中重复语句。

我们现在可以修改 Printer 类以使用 Counted 模板：

```
class Printer: private Counted<Printer> {
public:
    // pseudo-constructors
    static Printer * makePrinter();
    static Printer * makePrinter(const Printer& rhs);
    ~Printer();

    void submitJob(const PrintJob& job);
    void reset();
    void performSelfTest();
    ...

    using Counted<Printer>::objectCount;      // see below
    using Counted<Printer>::TooManyObjects;   // see below

private:
    Printer();
    Printer(const Printer& rhs);
};
```

Printer 使用 Counted 模板来跟踪存在多少个 Printer 对象，坦率地说，这与 Printer 的作者以外的任何人都无关。此类实现细节最好保持私有，这就是此处使用私有继承的原因。替代方案是在 Printer 和 Counted<Printer> 之间使用公有继承，但那样我们就必须给 Counted 类提供一个虚析构函数。（否则，如果有人通过 Counted<Printer>* 指针删除 Printer 对象，我们就会面临行为不正确的风险。）正如条款 24 所明确指出的，Counted 中存在虚函数几乎肯定会影响继承自 Counted 的类的对象的大小和布局。我们不想承担这种开销，而使用私有继承可以让我们避免它。

很合理的是，Counted 做的大部分事情对 Printer 的客户端是隐藏的，但这些客户端可能合理地想要知道存在多少个 Printer 对象。Counted 模板提供 objectCount 函数来提供此信息，但由于我们使用私有继承，该函数在 Printer 中变成了私有。为了恢复该函数的公有可访问性，我们使用 using 声明：

```
class Printer: private Counted<Printer> {
public:
    ...

    using Counted<Printer>::objectCount;   // make this function
                                           // public for clients
                                           // of Printer
    ...
};
```

这完全合法，但如果你的编译器尚不支持 using 声明，它们就不会允许这样做。如果不支持，你可以使用较旧的访问声明语法：

```
class Printer: private Counted<Printer> {
public:
    ...
    Counted<Printer>::objectCount;    // make objectCount
                                      // public in Printer
    ...
};

```

这种更传统的语法与 using 声明具有相同的含义，但已被弃用。类 TooManyObjects 的处理方式与 objectCount 相同，因为 Printer 的客户端必须能够访问 TooManyObjects，才能捕获该类型的异常。

当 Printer 继承自 Counted<Printer> 时，它可以忘记对象计数的事情。这个类可以编写得仿佛由其他人为它进行计数，因为确实有其他人（Counted<Printer>）在做。现在 Printer 构造函数如下所示：

```
Printer::Printer()
{
    proceed with normal object construction;
}

```

这里有趣的是，不是你看到了什么，而是你没看到什么。没有检查对象数量以查看是否即将超过限制，也没有在构造函数完成后递增存在的对象数量。所有这些现在都由 Counted<Printer> 构造函数处理，并且因为 Counted<Printer> 是 Printer 的基类，我们知道 Counted<Printer> 构造函数总是在 Printer 构造函数之前被调用。如果创建了太多对象，Counted<Printer> 构造函数会抛出异常，Printer 构造函数甚至不会被调用。很酷，对吧？

不管酷不酷，有一个松散的末端需要处理，那就是 Counted 内部静态成员的强制定义。处理 numObjects 很容易——我们只需将此放入 Counted 的实现文件中：

```
template<class BeingCounted>
size_t Counted<BeingCounted>::numObjects; // defines numObjects
                                          // and automatically
                                          // initializes it to 0

```

maxObjects 的情况有点棘手。我们应该将此变量初始化为何值？如果我们想允许最多 10 台打印机，我们应该将 Counted<Printer>::maxObjects 初始化为 10。另一方面，如果我们想允许最多 16 个文件描述符对象，我们应该将 Counted<FileDescriptor>::maxObjects 初始化为 16。该怎么办？

我们采取了简便方法：什么都不做。我们根本不为 maxObjects 提供任何初始化。相反，我们要求该类的客户端提供适当的初始化。Printer 的作者必须将此添加到实现文件中：

```
const size_t Counted<Printer>::maxObjects = 10;
```

同样，FileDescriptor 的作者必须添加此内容：

```
const size_t Counted<FileDescriptor>::maxObjects = 16;
```

如果这些作者忘记为 maxObjects 提供合适的定义，会发生什么？很简单：他们会在链接期间收到错误，因为 maxObjects 将未定义。只要我们为 Counted 的客户端充分记录了此要求，他们就可以对自己说 "Duh"，然后回去添加所需的初始化。

### 条款 27：要求或禁止基于堆的对象

有时你希望安排事物，使特定类型的对象能够自毁，即可以 "delete this"。这种安排显然要求该类型的对象分配在堆上。其他时候，你会希望确信某个特定类不会有内存泄漏，因为其没有任何对象可能在堆上分配。如果你正在开发嵌入式系统，情况可能就是这样，在嵌入式系统中，内存泄漏尤其麻烦且堆空间非常宝贵。有可能编写出要求或禁止基于堆的对象的代码吗？通常是可能的，但也发现，"在堆上" 的概念比你想象的更模糊。

#### 要求基于堆的对象

让我们先从将对象创建限制在堆上的前景开始。要强制执行此限制，你必须找到一种方法，防止客户端通过调用 new 以外的方式创建对象。这很容易做到。非堆对象在定义点自动构造，并在生命周期结束时自动析构，因此只需使这些隐式构造和析构非法即可。

使这些调用非法的直接方法是将构造函数和析构函数声明为私有。这有点过度。没有理由两者都需要私有。更好的做法是将析构函数设为私有，构造函数设为公有。然后，在一个应该从条款 26 中熟悉的过程中，你可以引入一个特权伪析构函数-



具有访问真实析构函数权限的伪析构函数。客户端随后调用伪析构函数来销毁它们创建的对象。

如果，例如，我们希望表示无限精度数字的对象仅在堆上创建，可以这样做：

```
class UPNumber {
public:
    UPNumber();
    UPNumber(int initValue);
    UPNumber(double initValue);
    UPNumber(const UPNumber& rhs);

    // pseudo-destructor (a const member function, because
    // even const objects may be destroyed)
    void destroy() const { delete this; }

    ...

private:
    ~UPNumber();
};
```

客户端随后会这样编程：

```
UPNumber n;             // error! (legal here, but
                        // illegal when n's dtor is
                        // later implicitly invoked)

UPNumber *p = new UPNumber;   // fine

...

delete p;               // error! attempt to call
                        // private destructor

p->destroy();           // fine
```

另一种方法是将所有构造函数声明为私有。该想法的缺点是，一个类通常有许多构造函数，类的作者必须记住将每个构造函数都声明为私有。这包括拷贝构造函数，如果这些函数本会由编译器生成，还可能包括默认构造函数；编译器生成的函数始终是公有的。因此，只将析构函数声明为私有更容易，因为一个类只能有一个析构函数。

限制对类析构函数或其构造函数的访问可以防止创建非堆对象，但在条款26中讲述的故事中，它还会阻止继承和包含：

```
class UPNumber { ... };   // declares dtor or ctors
                        // private

class NonNegativeUPNumber:
    public UPNumber { ... };  // error! dtor or ctors
                              // won't compile
```

```
class Asset {
private:
UPNumber* value;
... // error! dtor or ctors
// won't compile
};
```

这些困难都不是无法克服的。继承问题可以通过将UPNumber的析构函数设为保护（同时保持其构造函数公有）来解决，而需要包含UPNumber类型对象的类可以修改为包含指向UPNumber对象的指针：

```
class UPNumber { ... }; // declares dtor protected
class NonNegativeUPNumber:
public UPNumber { ... }; // okay; derived
// classes have access to
// protected members
```

```
class Asset {
public:
Asset(int initValue);
~Asset();
...
private:
UPNumber* value;
};

Asset::Asset(int initValue)
: value(new UPNumber(initValue)) // fine
{ ... }

Asset::~Asset()
{ value->destroy(); } // also fine
```

#### 判断对象是否在堆上

如果采用此策略，我们必须重新审视“在堆上”的含义。鉴于上面概述的类定义，定义一个非堆NonNegativeUPNumber对象是合法的：

```
NonNegativeUPNumber n; // fine
```

现在，NonNegativeUPNumber对象n的UPNumber部分不在堆上。这可以接受吗？答案取决于类的设计和实现细节，但让我们假设这*不可接受*，即所有UPNumber对象——即使是更派生对象的基类部分——*必须*在堆上。我们如何强制执行此限制？

没有简单的方法。UPNumber构造函数无法确定它是否作为基于堆的对象的基类部分被调用。也就是说，UPNumber构造函数无法检测以下情况是不同的：

```
NonNegativeUPNumber *n1 =
    new NonNegativeUPNumber;    // on heap
NonNegativeUPNumber n2;         // not on heap
```

但也许你不相信我。也许你认为你可以利用new运算符、operator new以及new运算符调用的构造函数之间的交互来玩些花招（参见条款8）。也许你认为你可以通过以下方式修改UPNumber来智胜它们所有人：

```
class UPNumber {
public:
    // exception to throw if a non-heap object is created
    class HeapConstraintViolation {};
    static void * operator new(size_t size);
    UPNumber();
    ...
private:
    static bool onTheHeap;      // inside ctors, whether
                                // the object being
                                // constructed is on heap
    ...
};

// obligatory definition of class static
// bool UPNumber::onTheHeap = false;
void *UPNumber::operator new(size_t size)
{
    onTheHeap = true;
    return ::operator new(size);
}

UPNumber::UPNumber()
{
    if (!onTheHeap) {
        throw HeapConstraintViolation();
    }
    proceed with normal construction here;
    onTheHeap = false;          // clear flag for next obj.
}
```

这里并没有什么深奥的东西。其思路是利用这样一个事实：当对象在堆上分配时，会调用operator new来分配原始内存，然后调用构造函数来在该内存中初始化对象。具体来说，operator new将onTheHeap设置为true，每个构造函数都会检查onTheHeap，以查看正在构建的对象的原始内存是否由operator new分配。如果不是，则抛出类型为HeapConstraintViolation的异常。否则，构造按常规进行，当构造完成时，onTheHeap被设置为false，从而为下一个要构建的对象重置默认值。

这个想法不错，但行不通。考虑一下这段潜在的客户端代码：

```
UPNumber *numberArray = new UPNumber[100];
```

第一个问题是，数组的内存由operator new[]分配，而不是operator new，但（只要你的编译器支持）你可以像编写后者一样轻松地编写前者。更麻烦的是，numberArray有100个元素，因此会有100次构造函数调用。但只有一次分配内存的调用，因此onTheHeap仅对这100个构造函数中的第一个设置为true。当第二个构造函数被调用时，会抛出异常，你就倒霉了。

即使没有箭头，这种设置位的做法也可能失败。考虑一下这条语句：

```
UPNumber *pn = new UPNumber(*new UPNumber);
```

这里我们在堆上创建两个UPNumber，并使pn指向其中一个；它用第二个的值进行初始化。这段代码存在资源泄漏，但让我们忽略这一点，转而考察表达式执行期间发生的情况：

```
new UPNumber(*new UPNumber)
```

这包含两次new运算符调用，因此有两次operator new调用和两次UPNumber构造函数调用（参见条款8）。程序员通常期望这些函数调用按以下顺序执行，

- 1. 为第一个对象（上面最左边的那个）调用operator new
- 2. 为第一个对象调用构造函数
- 3. 为第二个对象（用作第一个UPNumber构造函数参数的那个）调用operator new
- 4. 为第二个对象调用构造函数

但语言不保证会这样执行。有些编译器会按以下顺序生成函数调用：

- 1. 为第一个对象调用operator new
- 2. 为第二个对象调用operator new
- 3. 为第二个对象调用构造函数
- 4. 为第一个对象调用构造函数

生成这种代码的编译器本身没有问题，但在此类编译器中，在operator new中设置位的技巧会失败。这是因为步骤1和2中设置的位在步骤3中被清除，从而使步骤3中构建的对象认为它不在堆上，尽管它实际上在堆上。

这些困难并不否定让每个构造函数检查*this*是否在堆上的基本想法。相反，它们表明检查在`operator new`（或`operator new[]`）内部设置的位并不是确定此信息的可靠方法。我们需要一个更好的方法来弄清楚这一点。

如果你足够绝望，可能会被诱惑进入不可移植的领域。例如，你可能会决定利用这样一个事实：在许多系统上，程序的地址空间被组织为线性地址序列，程序的栈从地址空间顶部向下增长，而堆从底部向上增长：

![](img/cf6caacae3d358edd9446ba5c4af14fa_166_0.png)

在以这种方式组织程序内存的系统上（许多系统如此，但许多系统并非如此），你可能会认为可以使用以下函数来确定特定地址是否在堆上：

```
// incorrect attempt to determine whether an address
// is on the heap
bool onHeap(const void *address)
{
    char onTheStack;    // local stack variable
    return address < &onTheStack;
}
```

这个函数背后的思路很有趣。在`onHeap`内部，`onTheStack`是一个局部变量。作为这样一个变量，它，嗯，它在栈上。





当调用 onHeap 时，其栈帧（即激活记录）将被放置在程序栈的顶部，并且由于在此架构中栈向下生长（朝向较低地址），onTheStack 的地址必须小于任何其他基于栈的变量或对象的地址。如果参数地址小于 onTheStack 的位置，它就不可能在栈上，因此必须在堆上。

这种逻辑在其适用范围内是没问题的，但它还不够深入。根本问题是，对象可能被分配的地方有三个，而不是两个。没错，栈和堆确实存放对象，但让我们不要忘记静态对象。静态对象是在程序运行期间仅初始化一次的对象。静态对象不仅包括显式声明为 static 的对象，还包括全局和命名空间作用域中的对象。这些对象必须放在某个地方，而那个地方既不是栈也不是堆。

它们放在哪里取决于系统，但在许多栈和堆相向生长的系统中，它们位于堆下方。早期的内存组织图，虽然对许多系统而言陈述了事实且仅陈述了事实，但对于那些系统来说，却未能讲述完整的真相。加入静态对象后，情况如下：

![](img/cf6caacae3d358edd9446ba5c4af14fa_167_0.png)

突然间就清楚为什么 onHeap 无法工作了，即使在声称可以工作的系统上也是如此：它无法区分堆对象和静态对象：

```cpp
void allocateSomeObjects()
{
    char *pc = new char;    // heap object: onHeap(pc)
                            // will return true
    char c;                 // stack object; onHeap(&c)
                            // will return false
    static char sc;         // static object: onHeap(&sc)
                            // will return true
    ...
}
```

现在，你可能急于找到一种区分堆对象和栈对象的方法，在急切之下，你可能愿意与可移植性魔鬼做交易，但你是否急切到愿意做一笔无法保证你得到正确答案的交易？当然不会，所以我知道你会拒绝这个诱人但不可靠的比较地址技巧。

悲伤的事实是，不仅没有可移植的方法来确定对象是否在堆上，甚至没有一种大多数时间都有效的半可移植方法。如果你绝对、肯定必须判断一个地址是否在堆上，你将不得不求助于不可移植的、依赖实现的系统调用，事情就是这样。既然如此，你最好还是尝试重新设计你的软件，这样你根本就不需要判断对象是否在堆上。

如果你发现自己在纠结对象是否在堆上，其可能原因是你想知道是否可以安全地对其调用 delete。这种删除通常采用臭名昭著的 "delete this" 的形式。然而，知道删除指针是否安全，与仅仅知道该指针是否指向堆上的东西并不相同，因为并非所有指向堆上对象的指针都可以安全地删除。再考虑一个包含 UPNumber 对象的 Asset 对象：

```cpp
class Asset {
private:
    UPNumber value;
...
};

Asset *pa = new Asset;
```

显然 *pa（包括其成员 value）在堆上。同样明显的是，对指向 pa->value 的指针调用 delete 是不安全的，因为没有这样的指针是从 new 返回的。

幸运的是，判断删除指针是否安全，比判断指针是否指向堆上的东西要容易，因为回答前一个问题所需的一切，就是一组由 operator new 返回的地址集合。由于我们可以自己编写 operator new，构建这样的集合很容易。我们处理这个问题的方法如下：

† 我后来深信，基于签名的技术几乎万无一失。详情请参阅 http://www.aristeia.com/BookErrata/M27Comments.html。

```cpp
void *operator new(size_t size)
{
    void *p = getMemory(size);    // call some function to
                                  // allocate memory and
                                  // handle out-of-memory
                                  // conditions

    add p to the collection of allocated addresses;
    return p;
}
```

```cpp
void operator delete(void *ptr)
{
    releaseMemory(ptr);           // return memory to
                                  // free store

    remove ptr from the collection of allocated addresses;
}
```

```cpp
bool isSafeToDelete(const void *address)
{
    return whether address is in collection of
           allocated addresses;
}
```

事情就这么简单。`operator new` 向已分配地址集合添加条目，`operator delete` 删除条目，而 `isSafeToDelete` 在集合中查找以查看特定地址是否存在。如果 `operator new` 和 `operator delete` 函数位于全局作用域，这应该适用于所有类型，甚至包括内置类型。

在实践中，有三件事可能会削弱我们对这种设计的热情。第一是我们极不愿意在全局作用域定义任何东西，尤其是像 `operator new` 和 `operator delete` 这样具有预定义含义的函数。正如我们所知，只有一个全局作用域，并且在该作用域内只有一个具有“正常”签名（即参数类型集）的 `operator new` 和 `operator delete` 版本，我们最不想做的就是为自己占用这些函数签名。这样做会使我们的软件与任何其他也实现了全局版本的 `operator new` 和 `operator delete` 的软件（例如许多面向对象数据库系统）不兼容。

我们的第二个考虑是效率问题：如果我们不需要，为什么要给所有堆分配增加跟踪返回地址所必需的簿记开销？

我们最后的担忧是平凡但重要的。事实证明，要实现 `isSafeToDelete` 使其始终有效几乎是不可能的。困难在于，带有多重或虚拟基类的对象有多个地址，因此无法保证传递给 isSafeToDelete 的地址与 operator new 返回的地址相同，即使相关对象是在堆上分配的。详情请参见条款 24 和 31。

我们不喜欢的是这些函数提供的功能，却伴随着全局命名空间的污染、强制性的开销以及正确性问题。幸运的是，C++ 以抽象混入基类的形式给了我们正好需要的东西。

抽象基类是不能被实例化的基类，即至少包含一个纯虚函数的类。混入（“mix in”）类是提供单一明确功能，并设计为与继承类可能提供的任何其他功能兼容的类。此类几乎总是抽象的。因此，我们可以设计一个抽象混入基类，为派生类提供判断指针是否由 operator new 分配的能力。这样的类如下：

```cpp
class HeapTracked {   // mixin class; keeps track of
public:               // ptrs returned from op. new
  class MissingAddress; // exception class; see below
  virtual ~HeapTracked() = 0;
  static void *operator new(size_t size);
  static void operator delete(void *ptr);
  bool isOnHeap() const;
private:
  typedef const void *RawAddress;
  static list<RawAddress*> addresses;
};
```

这个类使用标准 C++ 库的一部分 list 数据结构（参见条款 35）来跟踪 operator new 返回的所有指针。该函数分配内存并向列表添加条目；operator delete 释放内存并从列表中删除条目；isOnHeap 回忆对象的地址是否在列表中。

HeapTracked 类的实现很简单，因为全局 operator new 和 operator delete 函数被调用来执行真正的内存分配和释放，而 list 类具有使插入、删除和查找成为单语句操作的函数。以下是 HeapTracked 的完整实现：

```cpp
// mandatory definition of static class member
list<RawAddress*> HeapTracked::addresses;
```



```
// HeapTracked's destructor is pure virtual to make the
// class abstract. The destructor must still be
// defined, however, so we provide this empty definition.
HeapTracked::~HeapTracked() {}

void * HeapTracked::operator new(size_t size)
{
    void *memPtr = ::operator new(size); // get the memory
    addresses.push_front(memPtr);        // put its address at
    return memPtr;                       // the front of the list
}

void HeapTracked::operator delete(void *ptr)
{
    // gracefully handle null pointers
    if (ptr == 0) return;

    // get an "iterator" that identifies the list
    // entry containing ptr; see Item 35 for details
    list<RawAddress*>::iterator it =
        find(addresses.begin(), addresses.end(), ptr);

    if (it != addresses.end()) {   // if an entry was found
        addresses.erase(it);       // remove the entry
        ::operator delete(ptr);    // deallocate the memory
    } else {                       // otherwise
        throw MissingAddress();    // ptr wasn't allocated by
                                   // operator new, so throw an
                                   // exception
    }
}
```

```
bool HeapTracked::isOnHeap() const
{
    // get a pointer to the beginning of the memory
    // occupied by *this; see below for details
    const void *rawAddress = dynamic_cast<const void*>(this);

    // look up the pointer in the list of addresses
    // returned by operator new
    list<RawAddress*>::iterator it =
        find(addresses.begin(), addresses.end(), rawAddress);

    return it != addresses.end(); // return whether it was
                                  // found
}
```

这段代码很简单，不过如果你不熟悉 list 类和标准模板库的其他组件，可能看不出来。第 35 条解释了一切，但上面代码中的注释应该足以解释这个示例中发生了什么。

可能让你困惑的唯一其他事情是 isOnHeap 中的这条语句：

```
const void *rawAddress = dynamic_cast<const void*>(this);
```

我之前提到过，编写全局函数 isSafeToDelete 之所以复杂，是因为带有多重或虚基类的对象有多个地址。这个问题在 isOnHeap 中也困扰着我们，但由于 isOnHeap 仅适用于 HeapTracked 对象，我们可以利用 dynamic_cast 运算符的一个特殊特性（参见第 2 条）来消除这个问题。简单来说，dynamic_cast 到 void*（或 const void* 或 volatile void*，或者，对于那些平时修饰符用不够的人来说，const volatile void*）会产生一个指向所指对象内存起始位置的指针。但 dynamic_cast 仅适用于至少带有一个虚函数的对象的指针。我们那个不幸的 isSafeToDelete 函数必须处理任何类型的指针，所以 dynamic_cast 对它无济于事。isOnHeap 更具选择性（它只测试指向 HeapTracked 对象的指针），因此将 this dynamic_cast 为 const void* 会给我们一个指向当前对象内存起始位置的指针。如果当前对象的内存最初是由 HeapTracked::operator new 分配的，那么这就是 HeapTracked::operator new 必须返回的指针。只要你的编译器支持 dynamic_cast 运算符，这种技术就完全可移植。

有了这个类，即使是 BASIC 程序员也能给一个类添加跟踪堆分配指针的能力。他们需要做的就是让该类继承自 HeapTracked。例如，如果我们想确定指向 Asset 对象的指针是否指向基于堆的对象，我们会修改 Asset 的类定义，将 HeapTracked 指定为基类：

```
class Asset: public HeapTracked {
private:
    UPNumber value;
    ...
};
```

然后我们可以这样查询 Asset* 指针：

```
void inventoryAsset(const Asset *ap)
{
    if (ap->isOnHeap()) {
        ap is a heap-based asset – inventory it as such;
    }
    else {
        ap is a non-heap-based asset – record it that way;
    }
}
```

像 HeapTracked 这样的 mixin 类的一个缺点是它不能与内置类型一起使用，因为 int 和 char 之类的类型不能继承自任何东西。尽管如此，想要使用像 HeapTracked 这样的类的最常见原因是确定是否可以“delete this”，而你永远不想对内置类型这样做，因为这类类型没有 this 指针。

#### 禁止基于堆的对象

关于确定对象是否在堆上的探讨到此结束。在光谱的另一端是防止对象在堆上分配。这里的前景稍微乐观一些。和往常一样，有三种情况：直接实例化的对象、作为派生类对象基类部分实例化的对象，以及嵌套在其他对象内部的对象。我们将逐一考虑。

防止客户端直接在堆上实例化对象很容易，因为这类对象总是通过调用 new 创建，你可以让客户端无法调用 new。现在，你不能影响 new 运算符的可用性（它是语言内置的），但你可以利用这样一个事实：new 运算符总是调用 operator new（参见第 8 条），而这个函数是你可以自己声明的。特别是，你可以将其声明为 private。例如，如果你想防止客户端在堆上创建 UPNumber 对象，可以这样做：

```
class UPNumber {
private:
    static void *operator new(size_t size);
    static void operator delete(void *ptr);
    ...
};
```

客户端现在只能做他们应该能做的事：

```
UPNumber n1;             // okay
static UPNumber n2;      // also okay
UPNumber *p = new UPNumber; // error! attempt to call
                         // private operator new
```

声明 operator new 为 private 就足够了，但让 operator new 为 private 而 operator delete 为 public 看起来很奇怪，所以除非有充分的理由拆分这对函数，最好将它们声明在类的同一部分。如果你还想禁止 UPNumber 对象的基于堆的数组，也可以将 operator new[] 和 operator delete[]（参见第 8 条）声明为 private。

有趣的是，将 operator new 声明为 private 通常还能防止 UPNumber 对象作为基于堆的派生类对象的基类部分被实例化。这是因为 operator new 和 operator delete 是被继承的，所以如果这些函数在派生类中没有被声明为 public，该类就会继承其基类中声明的 private 版本：

```
class UPNumber { ... }; // as above
class NonNegativeUPNumber: // assume this
public UPNumber { // declares no operator new
    ...;
};
NonNegativeUPNumber n1; // okay
static NonNegativeUPNumber n2; // also okay
NonNegativeUPNumber *p = // error! attempt to call
new NonNegativeUPNumber; // private operator new
```

如果派生类声明了自己的 operator new，那么在堆上分配派生类对象时会调用该函数，必须找到另一种方法来防止 UPNumber 基类部分出现在那里。同样，UPNumber 的 operator new 是 private 这一事实，对尝试分配包含 UPNumber 对象作为成员的对象没有影响：

```
class Asset {
public:
    Asset(int initValue);
    ...
private:
    UPNumber value;
};
Asset *pa = new Asset(100); // fine, calls
// Asset::operator new or
// operator new, not
// UPNumber::operator new
```

就实际目的而言，这让我们回到了当初希望在 UPNumber 构造函数中抛出异常的情况，当时是如果 UPNumber 对象在非堆内存中构造时抛出异常。这次，当然，我们希望在对象在堆上时抛出异常。然而，正如没有可移植的方法来确定一个地址是否在堆上一样，也没有可移植的方法来确定它不在堆上，所以我们没办法。这不应该令人惊讶。毕竟，如果我们能判断一个地址何时在堆上，我们当然也能判断一个地址何时不在堆上。但我们做不到，所以做不到。算了。





### 第 28 条：智能指针。

智能指针是设计成外观、行为和感觉都像内置指针的对象，但提供了更强大的功能。它们有多种应用，包括资源管理（参见第 9、10、25 和 31 条）以及重复编码任务的自动化（参见第 17 和 29 条）。

当你使用智能指针取代 C++ 的内置指针（即“笨指针”）时，你就能控制指针行为的以下方面：

- **构造和析构。** 你决定智能指针在创建和销毁时会发生什么。通常会将智能指针的默认值设为 0，以避免与未初始化指针相关的麻烦。有些智能指针负责在指向该对象的最后一个智能指针被销毁时删除它们所指向的对象。这在很大程度上有助于消除资源泄漏。

- **复制和赋值。** 你控制智能指针在被复制或参与赋值时会发生什么。对于某些智能指针类型，所需的行为是自动复制或对所指向的内容进行赋值，即执行深拷贝。对于另一些，则只应复制或赋值指针本身。对于再一些，根本不应允许这些操作。无论你认为哪种行为是“正确”的，使用智能指针都能让你做主。

- **解引用。** 当客户端引用智能指针所指向的对象时，应该发生什么？你可以自己决定。例如，你可以使用智能指针来帮助实现第 17 条中概述的延迟获取策略。

智能指针是从模板生成的，因为与内置指针一样，它们必须是强类型的；模板参数指定所指向对象的类型。大多数智能指针模板大致如下：

```
template<class T>
class SmartPtr {
  // pointer objects
public:
  SmartPtr(T* realPtr = 0); // create a smart ptr to an
                            // object given a dumb ptr to
                            // it; uninitialized ptrs
                            // default to 0 (null)

  SmartPtr(const SmartPtr& rhs); // copy a smart ptr
  ~SmartPtr();                   // destroy a smart ptr

  // make an assignment to a smart ptr
  SmartPtr& operator=(const SmartPtr& rhs);

  T* operator->() const;         // dereference a smart ptr
                                   // to get at a member of
                                   // what it points to

  T& operator*() const;          // dereference a smart ptr

private:
  T* pointee;                    // what the smart ptr
                                   // points to
};
```

这里同时显示了拷贝构造函数和赋值运算符为 public。对于不允许复制和赋值的智能指针类，它们通常会被声明为 private。这两个解引用运算符被声明为 `const`，因为解引用指针不会修改它（尽管可能会导致它所指向的内容被修改）。最后，每个指向 T 的智能指针对象都是通过在其内部包含一个指向 T 的笨指针来实现的。正是这个笨指针执行实际的指向操作。

在深入智能指针实现细节之前，值得看看客户端可能如何使用智能指针。考虑一个分布式系统，其中一些对象是本地的，另一些是远程的。访问本地对象通常比访问远程对象更简单、更快，因为远程访问可能需要远程过程调用或与远程机器通信的其他方式。

为编写应用程序代码的客户端提供不同处理本地和远程对象的需求是一件麻烦事。让所有对象看起来都位于同一位置更方便。智能指针允许库提供这种幻觉：

```cpp
template<class T>
class DBPtr {                   // template for smart ptrs
public:                         // to objects in a
                                // distributed DB
  DBPtr(T* realPtr = 0);        // create a smart ptr to a
                                // DB object given a local
                                // dumb pointer to it

  DBPtr(DataBaseID id);       // create a smart ptr to a
                            // DB object given its
                            // unique DB identifier
...                         // other smart ptr
};                          // functions as above
class Tuple {               // class for database
public:                     // tuples
  ...
  void displayEditDialog(); // present a graphical
                            // dialog box allowing a
                            // user to edit the tuple
  bool isValid() const;     // return whether *this
                            // passes validity check
};                          // entries
// class template for making log entries whenever a T
// object is modified; see below for details
template<class T>
class LogEntry {
public:
  LogEntry(const T& objectToBeModified);
  ~LogEntry();
};

void editTuple(DBPtr<Tuple>& pt)
{
  LogEntry<Tuple> entry(*pt); // make log entry for this
                              // editing operation; see
                              // below for details

  // repeatedly display edit dialog until valid values
  // are provided
  do {
    pt->displayEditDialog();
  } while (pt->isValid() == false);
}
```

editTuple 中要编辑的元组可能物理上位于远程机器上，但编写 editTuple 的程序员无需关心此类问题；智能指针类隐藏了系统的这一方面。就程序员而言，所有元组都是通过对象来访问的，这些对象除了声明方式外，行为就像普通的内置指针一样。

注意 editTuple 中 LogEntry 对象的使用。更传统的设计是将对 displayEditDialog 的调用包围在开始和结束日志条目的调用之间。在所示方法中，LogEntry 的构造函数开始日志条目，其析构函数结束日志条目。如第 9 条所述，使用对象来开始和结束日志记录比显式调用函数在面对异常时更健壮，因此你应该习惯使用类似 LogEntry 的类。此外，创建一个 LogEntry 对象比添加单独的启动和停止条目调用更容易。

如你所见，使用智能指针与使用它所取代的笨指针并无太大区别。这证明了封装的有效性。智能指针的客户端应该能够将它们视为笨指针。正如我们将看到的，有时替换比其他时候更透明。

#### 智能指针的构造、赋值和析构

智能指针的构造通常很简单：找到要指向的对象（通常通过使用智能指针的构造函数参数），然后使智能指针的内部笨指针指向那里。如果找不到对象，则将内部指针设置为 0 或发出错误信号（可能通过抛出异常）。

实现智能指针的拷贝构造函数、赋值运算符和析构函数在所有权问题上有些复杂。如果智能指针拥有它所指向的对象，那么在它（智能指针）被销毁时，它负责删除该对象。这假设智能指针所指向的对象是动态分配的。在使用智能指针时，这种假设很常见。（关于如何确保该假设成立的想法，参见第 27 条。）

考虑标准 C++ 库中的 auto_ptr 模板。如第 9 条所述，auto_ptr 对象是一个智能指针，它指向基于堆的对象，直到它（auto_ptr）被销毁。当这种情况发生时，auto_ptr 的析构函数会删除所指向的对象。auto_ptr 模板可能是这样实现的：

```cpp
template<class T>
class auto_ptr {
public:
    auto_ptr(T* ptr = 0): pointee(ptr) {}
    ~auto_ptr() { delete pointee; }
    ...
private:
    T *pointee;
};
```

只要只有一个 auto_ptr 拥有一个对象，这工作得很好。但是当 auto_ptr 被复制或赋值时，应该发生什么呢？

```cpp
auto_ptr<TreeNode> ptn1(new TreeNode);
auto_ptr<TreeNode> ptn2 = ptn1; // call to copy ctor;
// what should happen?
```



```
auto_ptr<TreeNode> ptn3;
ptn3 = ptn2;       // call to operator=;
                 // what should happen?
```

如果我们只是复制了内部的原始指针，最终会得到两个指向同一对象的 `auto_ptr`。这会导致麻烦，因为每个 `auto_ptr` 在被销毁时都会删除它所指向的对象。这意味着我们会删除一个对象多次。这种双重删除的结果是未定义的（而且通常会造成灾难性后果）。

另一种方案是通过调用 new 来创建所指对象的新副本。这样可以保证不会有多个 `auto_ptr` 指向同一个对象，但可能会为新对象的创建（以及后来的销毁）带来不可接受的性能损失。此外，我们不一定知道应该创建什么类型的对象，因为 `auto_ptr<T>` 对象不一定指向类型 T 的对象；它可能指向从 T 派生的类型 `derived` 的对象。虚拟构造函数（参见第 25 条）可以帮助解决这个问题，但在像 `auto_ptr` 这样的通用类中要求使用它们似乎不合适。

如果 `auto_ptr` 禁止复制和赋值，问题就会消失，但 `auto_ptr` 类采用了更灵活的方案：当复制或赋值 `auto_ptr` 时，对象所有权会被 `转移`：

```
template<class T>
class auto_ptr {
public:
  ...
  auto_ptr(auto_ptr<T>& rhs);   // copy constructor
  auto_ptr<T>&
  operator=(auto_ptr<T>& rhs);  // operator
};
...
```

```
template<class T>
auto_ptr<T>::auto_ptr(auto_ptr<T>& rhs)
{
  pointee = rhs.pointee;      // transfer ownership of
                             // *pointee to *this
  rhs.pointee = 0;            // rhs no longer owns
}                             // anything
```

```
template<class T>
auto_ptr<T>& auto_ptr<T>::operator=(auto_ptr<T>& rhs)
{
    if (this == &rhs)     // do nothing if this
        return *this;     // object is being
                        // to itself
    delete pointee;       // delete currently owned
                        // object
    pointee = rhs.pointee;  // transfer ownership of
    rhs.pointee = 0;      // *pointee from rhs to *this
    return *this;
}
```

请注意，赋值运算符必须在接管新对象之前先删除它拥有的对象。如果不这样做，该对象将永远不会被删除。请记住，除了 auto_ptr 对象本身，没有其他东西拥有 auto_ptr 所指向的对象。

因为在调用 auto_ptr 的拷贝构造函数时会转移对象所有权，所以按值传递 auto_ptr 通常是个非常糟糕的主意。原因如下：

```
// this function will often lead to disaster
void printTreeNode(ostream& s, auto_ptr<TreeNode> p)
{ s << *p; }

int main()
{
    auto_ptr<TreeNode> ptn(new TreeNode);
    ...
    printTreeNode(cout, ptn);   // pass auto_ptr by value
    ...
}
```

当 printTreeNode 的参数 p 被初始化时（通过调用 auto_ptr 的拷贝构造函数），ptn 所指向对象的所有权被转移给 p。当 printTreeNode 执行完毕后，p 离开作用域，其析构函数会删除它所指向的对象（即 ptn 曾经指向的对象）。然而，ptn 不再指向任何东西（其底层指针为空），因此在调用 printTreeNode 后几乎任何尝试使用 ptn 的行为都会导致未定义行为。因此，按值传递 auto_ptr 只有在你确定要将对象所有权转移给（临时的）函数参数时才应这样做。你很少会想要这样做。

这并不意味着你不能将 auto_ptr 作为参数传递，只是按值传递不是正确的做法。应该使用按常量引用传递：

```
// this function behaves much more intuitively
void printTreeNode(ostream& s,
                   const auto_ptr<TreeNode>& p)
{
    s << *p;
}
```

在这个函数中，p 是一个引用，而不是对象，因此不会调用构造函数来初始化 p。当 ptn 传递给这个版本的 printTreeNode 时，它保留对其所指向对象的所有权，并且在调用 printTreeNode 后可以安全地使用 ptn。因此，按常量引用传递 auto_ptr 避免了按值传递带来的风险。

在复制和赋值期间将所有权从一个智能指针转移到另一个智能指针的概念很有趣，但你可能同样对拷贝构造函数和赋值运算符的非传统声明感兴趣。这些函数通常接受 const 参数，但上面的代码并非如此。事实上，上面的代码在复制或赋值过程中会修改这些参数。换句话说，如果 auto_ptr 对象被复制或作为赋值的源，它们就会被修改！

是的，情况正是如此。C++ 足够灵活，允许你这样做，难道不是件好事吗？如果语言要求拷贝构造函数和赋值运算符接受 const 参数，你可能不得不去掉参数的 const 属性或玩其他花招来实现所有权转移！相反，你可以准确地表达你想表达的意思：当对象被复制或作为赋值的源时，该对象会被修改。这可能看起来不直观，但它简单、直接，而且在这种情况下是准确的。

如果你对 auto_ptr 成员函数的这个考察感兴趣，可能希望查看完整的实现。你可以在第 291-294 页找到一个实现，在那里你还会看到标准 C++ 库中的 auto_ptr 模板具有比这里描述的更灵活的拷贝构造函数和赋值运算符。在标准 auto_ptr 模板中，这些函数是成员函数模板，而不仅仅是成员函数。（成员函数模板将在本条的后面部分描述。）

智能指针的析构函数通常如下所示：

```
template<class T>
SmartPtr<T>::~SmartPtr()
{
    if (*this owns *pointee) {
        delete pointee;
    }
}
```

有时不需要进行此测试。例如，auto_ptr 始终拥有它所指向的对象。在其他时候，测试会稍微复杂一些。使用引用计数的智能指针（参见第 29 条）必须在确定是否有权删除其所指向的对象之前调整引用计数。当然，有些智能指针就像原始指针一样：当它们自身被销毁时，对其所指向的对象没有任何影响。

#### 实现解引用运算符

现在让我们将注意力转向智能指针的核心，即 operator* 和 operator-> 函数。前者返回所指向的对象。从概念上讲，这很简单：

```
template<class T>
T& SmartPtr<T>::operator*() const
{
    perform "smart pointer" processing;
    return *pointee;
}
```

首先，函数会执行所需的任何处理来初始化或以其他方式使 pointee 有效。例如，如果使用了延迟获取（参见第 17 条），函数可能需要为 pointee 创建一个新对象来指向。一旦 pointee 有效，operator* 函数就会返回指向对象的引用。

请注意，返回类型是引用。返回对象而不是引用会造成灾难性后果，尽管编译器会允许你这样做。请记住，pointee 不一定指向类型 T 的对象；它可能指向从 T 派生的类的对象。如果是这种情况，而你的 operator* 函数返回一个 T 对象，而不是对实际派生类对象的引用，那么你的函数将返回错误类型的对象！（这是切片问题——参见第 13 条。）在你那不幸的 operator* 返回的对象上调用的虚函数，不会调用与所指向对象的动态类型对应的函数。本质上，你的智能指针将无法正确支持虚函数，那样的指针还有多聪明？此外，返回引用效率更高，因为不需要构造临时对象（参见第 19 条）。这是正确性和效率兼得的高兴时刻之一。

如果你是那种喜欢担心的人，你可能会想，如果有人在空智能指针（即其嵌入的原始指针为空的智能指针）上调用 `operator*`，应该怎么办。放宽心。你可以随心所欲。解引用空指针的结果是未定义的，所以没有“错误”的行为。想抛出异常？尽管抛。想调用 abort（可能通过让 assert 调用失败来实现）？没问题，尽管调用。想遍历内存并将每个字节设置为你的出生日期模 256？那也可以。这不友好，但就语言而言，你完全不受限制。

`operator->` 的情况与 `operator*` 类似，但在考察 `operator->` 之前，让我们先提醒自己调用这个函数的不寻常含义。再次考虑使用指向 Tuple 对象的智能指针的 `editTuple` 函数：

```
void editTuple(DBPtr<Tuple>& pt)
{
    LogEntry<Tuple> entry(*pt);

    do {
        pt->displayEditDialog();
    } while (pt->isValid() == false);
}
```

语句

```
pt->displayEditDialog();
```

被编译器解释为：

```
(pt.operator->())->displayEditDialog();
```

这意味着，无论 `operator->` 返回什么，对其应用成员选择运算符（`->`）必须是合法的。因此，`operator->` 只能返回两样东西之一：指向对象的原始指针，或另一个智能指针对象。大多数时候，你会想要返回一个普通的原始指针。在这种情况下，你可以这样实现 `operator->`：

```
template<class T>
T* SmartPtr<T>::operator->() const
{
    perform "smart pointer" processing;
    return pointee;
}
```

这样做可以正常工作。因为这个函数返回一个指针，通过 `operator->` 进行的虚函数调用将按预期工作。





对于许多应用程序，关于智能指针你需要知道的就是这些。例如，条款 29 中的引用计数代码所用到的功能，并不超过我们在此讨论过的内容。然而，如果你想进一步深入智能指针，就必须了解更多关于哑指针行为的知识，以及智能指针能够和不能够模拟的行为。如果你的座右铭是“大多数人会在 Z 处停下——但我不会！”，那么接下来的材料就是为你准备的。

#### 测试智能指针是否为空

与我们迄今讨论过的函数一样，我们可以创建、销毁、复制、赋值和解引用智能指针。然而，我们无法做到的一件事是，找出一个智能指针是否为空：

```
SmartPtr<TreeNode> ptn;
...
if (ptn == 0) ... // error!
if (ptn) ... // error!
if (!ptn) ... // error!
```

这是一个严重的限制。

向我们的智能指针类添加一个 isNull 成员函数很容易，但这无法解决智能指针在测试空值时不像哑指针那样行为的问题。另一种方法是提供一个隐式转换运算符，使上述测试能够编译通过。传统上为此目的使用的转换是 void*：

```
template<class T>
class SmartPtr {
public:
...
operator void*(); // returns 0 if the smart
... // ptr is null, nonzero
}; // otherwise
```

```
SmartPtr<TreeNode> ptn;
...
if (ptn == 0) ... // now fine
if (ptn) ... // also fine
if (!ptn) ... // fine
```

这与 iostream 类提供的转换类似，也解释了为什么可以编写如下代码：

```
ifstream inputFile("datafile.dat");
```

```
if (inputFile) ...        // test to see if inputFile
                          // was successfully
                          // opened
```

与所有类型转换函数一样，这个函数的缺点在于，它允许大多数程序员预期会失败的函数调用成功（参见条款 5）。特别是，它允许对完全不同类型的智能指针进行比较：

```
SmartPtr<Apple> pa;
SmartPtr<Orange> po;

...

if (pa == po) ...         // this compiles!
```

即使没有接受 SmartPtr<Apple> 和 SmartPtr<Orange> 的 operator==，这段代码也能编译通过，因为两个智能指针都可以隐式转换为 void* 指针，而且内置指针有内置的比较函数。这种行为使得隐式转换函数很危险。（再次参见条款 5，并反复查看，直到你在黑暗中也能看清它。）

对转换到 void* 模式有变体。有些设计师主张转换到 const void*，另一些人则拥抱转换到 bool。这些变体都没有消除允许混合类型比较的问题。

有一种中间立场，它允许你为测试空值提供合理的语法形式，同时最大限度地减少意外比较不同类型智能指针的可能性。做法是为你的智能指针类重载 operator!，使得 operator! 当且仅当其作用的智能指针为空时返回 true：

```
template<class T>
class SmartPtr {
public:
    ...
    bool operator!() const;   // returns true if and only
    ...                       // if the smart ptr is null
};
```

这让你的客户端可以这样编程，

```
SmartPtr<TreeNode> ptn;
...
if (!ptn) {
    // fine
    ... // ptn is null
} else {
    ... // ptn is not null
}
```

但不能这样：

```
if (ptn == 0) ... // still an error
if (ptn) ... // also an error
```

混合类型比较的唯一风险是诸如下面这样的语句：

```
SmartPtr<Apple> pa;
SmartPtr<Orange> po;
...
if (!pa == !po) ... // alas, this compiles
```

幸运的是，程序员不常写这样的代码。有趣的是，iostreams 库实现除了提供对 `void*` 的隐式转换外，还提供 `operator!`，但这两个函数通常测试的是略有不同的流状态。（在 C++ 库标准中（参见条款 35），对 `void*` 的隐式转换已被对 `bool` 的隐式转换取代，而 `operator bool` 始终返回 `operator!` 的否定。）

#### 将智能指针转换为哑指针

有时你希望向已经使用哑指针的应用程序或库中添加智能指针。例如，你的分布式数据库系统最初可能并非分布式，因此你可能有一些旧的库函数，它们不是为使用智能指针而设计的：

```
class Tuple { ... }; // as before
void normalize(Tuple *pt); // put *pt into canonical form; note use of dumb pointer
```

考虑一下，如果你尝试用指向 Tuple 的智能指针调用 normalize，会发生什么：

```
DBPtr<Tuple> pt;
...
normalize(pt); // error!
```

该调用将无法编译，因为无法将 DBPtr<Tuple> 转换为 Tuple*。你可以通过以下方式使其工作：

```
normalize(&pt); // gross, but legal
```

但我希望你会同意这很令人反感。

可以通过向指向 T 的智能指针模板添加一个指向哑指针 T 的隐式转换运算符，使调用成功：

```
template<class T>
class DBPtr {
    public:
    ...
    operator T*() { return pointee; }
    ...
};
DBPtr<Tuple> pt;
...
normalize(pt); // this now works
```

添加此函数也消除了测试空值的问题：

```
if (pt == 0) ... // fine, converts pt to a
                 // Tuple*
if (pt) ... // ditto
if (!pt) ... // ditto (reprise)
```

然而，这种转换函数有个阴暗的一面。（几乎总是如此。你一直在看到条款 52 吗？）它们使客户端很容易直接使用哑指针进行编程，从而绕过了你的指针类对象旨在提供的智能行为：

```
void processTuple(DBPtr<Tuple>& pt)
{
    Tuple *rawTuplePtr = pt; // converts DBPtr<Tuple> to
                             // Tuple*
    use rawTuplePtr to modify the tuple;
}
```

通常，智能指针提供的“智能”行为是你设计的重要组成部分，因此允许客户端使用哑指针通常会导致灾难。例如，如果 DBPtr 实现了条款 29 的引用计数策略，允许客户端直接操纵哑指针几乎肯定会导致簿记错误，从而损坏引用计数数据结构。

即使你提供一个从智能指针到其构建所基于的哑指针的隐式转换运算符，你的智能指针也永远不会与哑指针真正可互换。这是因为从智能指针到哑指针的转换是用户定义的转换，编译器被禁止一次应用多个此类转换。例如，假设你有一个表示所有访问过特定元组的客户端的类：

```
class TupleAccessors {
public:
  TupleAccessors(const Tuple* pt); // pt identifies the
                                   // tuple whose accessors
  ...;                             // we care about
};
```

像往常一样，TupleAccessors 的单参数构造函数也充当从 Tuple* 到 TupleAccessors 的类型转换运算符（参见条款 5）。现在考虑一个合并两个 TupleAccessors 对象中信息的函数：

```
TupleAccessors merge(const TupleAccessors& ta1,
                     const TupleAccessors& ta2);
```

由于 Tuple* 可以隐式转换为 TupleAccessors，因此用两个哑 Tuple* 指针调用 merge 没问题：

```
Tuple *pt1, *pt2;

...

merge(pt1, pt2); // fine, both pointers are converted
                 // to TupleAccessors objects
```

然而，使用智能 DBPtr<Tuple> 指针的相应调用将无法编译：

```
DBPtr<Tuple> pt1, pt2;

...

merge(pt1, pt2); // error! No way to convert pt1 and
                 // pt2 to TupleAccessors objects
```

这是因为从 DBPtr<Tuple> 到 TupleAccessors 的转换需要两个用户定义的转换（一个从 DBPtr<Tuple> 到 Tuple*，另一个从 Tuple* 到 TupleAccessors），而语言禁止这种转换序列。

提供向哑指针隐式转换的智能指针类为一个特别棘手的 bug 打开了大门。考虑这段代码：

```
DBPtr<Tuple> pt = new Tuple;

...

delete pt;
```




这不应该编译。毕竟，pt 不是指针，它是一个对象，你不能删除对象。只有指针才能被删除，对吧？

没错。但请记住条目 5 中提到的，编译器会尽可能使用隐式类型转换来使函数调用成功，并回顾条目 8 中提到的，使用 delete 运算符会导致调用析构函数和 operator delete，它们都是函数。编译器希望这些函数调用成功，因此在上面的 delete 语句中，它们会将 pt 隐式转换为 Tuple*，然后删除它。这几乎肯定会破坏你的程序。

如果 pt 拥有它所指向的对象，那么该对象现在会被删除两次：一次是在调用 delete 时，另一次是在调用 pt 的析构函数时。如果 pt 不拥有该对象，那么其他人拥有。那个其他人可能就是删除 pt 的人，在这种情况下一切都好。然而，如果被 pt 指向的对象的所有者不是删除 pt 的人，我们可以预期合法所有者稍后会再次删除该对象。这些场景中的第一个和最后一个会导致对象被删除两次，而多次删除对象会产生未定义行为。

这个 bug 特别具有隐蔽性，因为智能指针背后的整个理念就是让它们尽可能像普通指针一样看起来和感觉。你越接近这个理想，你的客户就越可能忘记自己正在使用智能指针。如果他们这样做了，如果他们继续认为为了避免资源泄漏，只要调用了 new 就必须调用 delete，又有谁能责怪他们呢？

结论很简单：除非有充分理由，否则不要提供向普通指针的隐式转换运算符。

#### 智能指针与基于继承的类型转换

![](img/cf6caacae3d358edd9446ba5c4af14fa_189_0.png)

```
class MusicProduct {
public:
    MusicProduct(const string& title);
    virtual void play() const = 0;
    virtual void displayTitle() const = 0;
    ...
};
```

```
class Cassette: public MusicProduct {
public:
    Cassette(const string& title);
    virtual void play() const;
    virtual void displayTitle() const;
    ...
};

class CD: public MusicProduct {
public:
    CD(const string& title);
    virtual void play() const;
    virtual void displayTitle() const;
    ...
};
```

再假设我们有一个函数，给定一个 MusicProduct 对象，显示产品的标题然后播放它：

```
void displayAndPlay(const MusicProduct* prmp, int numTimes)
{
    for (int i = 1; i <= numTimes; ++i) {
        prmp->displayTitle();
        prmp->play();
    }
}
```

这样的函数可能会这样使用：

```
Cassette *funMusic = new Cassette("Alapalooza");
CD *nightmareMusic = new CD("Disco Hits of the 70s");
displayAndPlay(funMusic, 10);
displayAndPlay(nightmareMusic, 0);
```

这里没有什么意外，但看看如果我们用所谓的智能对应物替换普通指针会发生什么：

```
void displayAndPlay(const std::tr1::MusicProduct& prmp,
                    int numTimes);

SmartPtr<Cassette> funMusic(new Cassette("Alapalooza"));
SmartPtr<CD> nightmareMusic(new CD("Disco Hits of the 70s"));
displayAndPlay(funMusic, 10);   // error!
displayAndPlay(nightmareMusic, 0); // error!
```

如果智能指针这么聪明，为什么它们无法编译？

它们无法编译是因为不存在从 SmartPtr<CD> 或 SmartPtr<Cassette> 到 SmartPtr<MusicProduct> 的转换。就编译器而言，这是三个独立的类——它们之间没有任何关系。编译器凭什么要认为否则呢？毕竟，SmartPtr<CD> 或 SmartPtr<Cassette> 并不继承自 SmartPtr<MusicProduct>。由于这些类之间没有继承关系，我们很难指望编译器四处将一种类型的对象转换为另一种类型的对象。

幸运的是，有一种方法可以绕过这一限制，其想法（如果不说做法）很简单：为每个智能指针类添加一个隐式类型转换运算符（参见条目 5），用于每个它应该能够隐式转换到的智能指针类。例如，在音乐层次结构中，你会向 Cassette 和 CD 的智能指针类添加一个 operator SmartPtr<MusicProduct>：

```
class SmartPtr<Cassette> {
public:
    operator SmartPtr<MusicProduct>() {
        return SmartPtr<MusicProduct>(pointee);
    }
    ...
private:
    Cassette *pointee;
};

class SmartPtr<CD> {
public:
    operator SmartPtr<MusicProduct>() {
        return SmartPtr<MusicProduct>(pointee);
    }
    ...
private:
    CD *pointee;
};
```

这种方法的缺点有两个。首先，你必须手动特化 SmartPtr 类的实例化，以便添加必要的隐式类型转换运算符，但这基本上违背了模板的初衷。其次，你可能需要添加许多这样的转换运算符，因为你所指向的对象可能位于继承层次结构的深处，你必须为该对象直接或间接继承的每个基类提供一个转换运算符。（如果你认为可以通过仅为每个直接基类提供一个隐式类型转换运算符来绕过这个问题，那就再想想。因为编译器被禁止一次使用多个用户定义的类型转换函数，除非能在一步内完成，否则它们无法将智能指针到 T 转换为智能指针到 T 的间接基类。）

如果能以某种方式让编译器为你编写所有这些隐式类型转换函数，那将是一个巨大的节省时间的方法。多亏了最近的语言扩展，你可以做到。所提及的扩展是能够声明（非虚拟）成员函数模板（通常简称为成员模板），你可以使用它来生成智能指针转换函数，如下所示：

```
template<class T>
class SmartPtr {
public:
    SmartPtr(T* realPtr = 0);
    T* operator->() const;
    T& operator*() const;
    template<class newType>
    operator SmartPtr<newType>() // implicit conversion ops.
    {
        return SmartPtr<newType>(pointee);
    }
    ...
};
```

现在稳住，这不是魔法——但也差不多。它的工作原理如下。（我稍后会给出一个具体示例，所以如果这段剩余部分读起来像天书，请不要绝望。看完示例后，它会更有意义，我保证。）假设编译器有一个智能指针到 T 的对象，并且需要将该对象转换为智能指针到 T 的基类。编译器检查 SmartPtr<T> 的类定义，看是否声明了所需的转换运算符，但并没有。（不可能：上面的模板中没有声明转换运算符。）然后编译器检查是否有一个可以实例化的成员函数模板，以便执行它所寻找的转换。它找到了这样的模板（即接受形式类型参数 newType 的那个）。因此，它用 newType 绑定到 T 的基类（即转换的目标）来实例化该模板。此时，唯一的问题是实例化的成员函数的代码是否能编译。为了能够编译，将（普通）指针 pointee 传递给智能指针到基类的构造函数必须是合法的，pointee 的类型是 T，因此将其转换为指向其（公有或保护）基类的指针当然是合法的。因此，类型转换运算符的代码将能够编译，从智能指针到 T 到智能指针到基类的隐式转换将会成功。

一个示例会有所帮助。让我们回到 CD、磁带和音乐产品的层次结构中。我们之前看到，以下代码无法编译，因为编译器无法将 CD 或磁带的智能指针转换为音乐产品的智能指针：

```
void displayAndPlay(const SmartPtr<MusicProduct>& pmp,
    int howMany) ;

SmartPtr<Cassette> funMusic(new Cassette("Alapalooza")) ;
SmartPtr<CD> nightmareMusic(new CD("Disco Hits of the 70s")) ;

displayAndPlay(funMusic, 10) ; // used to be an error
displayAndPlay(nightmareMusic, 0) ; // used to be an error
```

使用包含隐式类型转换运算符成员函数模板的修订版智能指针类后，这段代码将能够编译。要了解原因，请看这个调用：

```
displayAndPlay(funMusic, 10) ;
```

对象 funMusic 的类型是 SmartPtr<Cassette>。函数 displayAndPlay 期望一个 SmartPtr<MusicProduct> 对象。编译器检测到类型不匹配，并寻找将 funMusic 转换为 SmartPtr<MusicProduct> 对象的方法。它们在 SmartPtr<MusicProduct> 类中查找接受 SmartPtr<Cassette> 的单参数构造函数（参见条目 5），但未找到。它们在 SmartPtr<Cassette> 类中查找生成 SmartPtr<MusicProduct> 类的隐式类型转换运算符，但该查找也失败了。然后它们查找可以实例化以生成其中一个函数的成员函数模板。它们发现 SmartPtr<Cassette> 内部的模板，当用 newType 绑定到 MusicProduct 来实例化时，会生成所需的函数。它们实例化该函数，生成以下代码：

```
SmartPtr<Cassette>::operator SmartPtr<MusicProduct>()
{
    return SmartPtr<MusicProduct>(pointee) ;
}
```

这能编译吗？就所有实际目的而言，这里除了用 pointee 作为参数调用 SmartPtr<MusicProduct> 构造函数外，什么也没发生，所以真正的问题是能否用 Cassette* 指针构造一个 SmartPtr<MusicProduct> 对象。SmartPtr<MusicProduct> 构造函数期望一个 MusicProduct* 指针，但现在我们处于普通指针类型之间转换的熟悉领域，很明显 Cassette* 可以在期望 MusicProduct* 的地方传递。因此，SmartPtr<MusicProduct> 的构造成功了，SmartPtr<Cassette> 到 SmartPtr<MusicProduct> 的转换也同样成功。瞧！智能指针类型的隐式转换。还有什么比这更简单的呢？

此外，还有什么比这更强大的呢？不要被这个示例误导，以为这仅适用于继承层次结构向上的指针转换。所示方法适用于任何合法的

指针类型之间的隐式转换。如果你有一个笨指针类型 T1* 和另一个笨指针类型 T2*，当且仅当你可以将 T1* 隐式转换为 T2* 时，才能将智能指针-to-T1 隐式转换为智能指针-to-T2。

这种技术几乎能给你想要的行为——差不多。假设我们用一个新类 CasSingle 扩展 MusicProduct 层次结构，用于表示磁带单曲。修订后的层次结构如下：

![](img/cf6caacae3d358edd9446ba5c4af14fa_194_0.png)

现在考虑这段代码：

```
template<class T>       // as above, including member template
class SmartPtr { ... }; // for conversion operators

void displayAndPlay(const SmartPtr<MusicProduct>& pmp,
                    int howMany);

void displayAndPlay(const SmartPtr<CasSingle>& pc,
                    int howMany);

SmartPtr<CasSingle> dumbMusic(new CasSingle("Achy Breaky Heart"));
displayAndPlay(dumbMusic, 1); // error!
```

在这个示例中，displayAndPlay 被重载，一个函数接受 SmartPtr<MusicProduct> 对象，另一个接受 SmartPtr<CasSingle> 对象。当我们用 SmartPtr<CasSingle> 调用 displayAndPlay 时，我们期望选择 SmartPtr<CasSingle> 函数，因为 CasSingle 直接继承自 Cassette，只间接继承自 MusicProduct。当然，使用笨指针时情况正是如此。可惜，我们的智能指针并不那么聪明。它们使用成员函数作为转换运算符，就 C++ 编译器而言，所有对转换函数的调用都同样好。因此，对 displayAndPlay 的调用是歧义的，因为从 SmartPtr<CasSingle> 到 SmartPtr<Cassette> 的转换并不比转换到 SmartPtr<MusicProduct> 更好。

通过成员模板实现智能指针转换还有两个额外缺点。首先，对成员模板的支持很少，因此这种技术目前远非可移植。将来会改变，但没人知道要过多久。其次，其工作原理远非显而易见，因为它依赖于对函数调用的实参匹配规则、隐式类型转换函数、模板函数的隐式实例化以及成员函数模板存在的详细理解。可怜那些从未见过此技巧却被要求维护或增强依赖它的代码的程序员吧。这种技术确实巧妙，但过分的巧妙可能是危险的。

让我们别绕弯子了。我们真正想知道的是如何让智能指针类在基于继承的类型转换方面表现得就像笨指针一样。答案很简单：做不到。正如 Daniel Edelson 所指出的，智能指针很聪明，但它们不是指针。我们能做的最好办法是使用成员模板生成转换函数，然后在出现歧义的情况下使用强制类型转换（参见 Item 2）。这并非完美的状态，但相当不错，为在少数情况下不得不强制消除歧义而付出的代价，相对于智能指针能提供的复杂功能来说，微不足道。

#### 智能指针与 const

回顾一下，对于笨指针，const 可以指向所指对象、指针本身，或两者兼有：

```
CD goodCD("Flood");

const CD *p;        // p is a non-const pointer
                    // to a const CD object

CD * const p = &goodCD;   // p is a const pointer to
                          // a non-const CD object;
                          // because p is const, it
                          // must be initialized

const CD * const p = &goodCD; // p is a const pointer to
                              // a const CD object
```

当然，我们希望智能指针也有同样的灵活性。不幸的是，只有一个位置可以放置 const，而且它作用于指针，而非所指对象：

```
const SmartPtr<CD> p = &goodCD;   // p is a const smart ptr
                                    // to a non-const CD object
```

这似乎很容易补救——只需创建一个指向 `const` CD 的智能指针：

```
SmartPtr<const CD> p = &goodCD;       // p is a non-const smart ptr
                                     // to a const CD object
```

现在我们可以创建所需的 const 和非 const 对象及指针的四种组合：

```
SmartPtr<CD> p;                 // non-const object,
                                // non-const pointer

SmartPtr<const CD> p;           // const object,
                                // non-const pointer

const SmartPtr<CD> p = &goodCD; // non-const object,
                                // const pointer

const SmartPtr<const CD> p = &goodCD; // const object,
                                      // const pointer,
                                      // const pointer
```

可惜，这桶蜜里有苍蝇。使用笨指针时，我们可以用非 const 指针初始化 const 指针，也可以用指向非 const 的指针初始化指向 const 对象的指针；赋值规则类似。例如：

```
CD *pCD = new CD("Famous Movie Themes");
const CD *pConstCD = pCD;       // fine
```

但如果我们用智能指针尝试同样的操作，会发生什么呢？

```
SmartPtr<CD> pCD = new CD("Famous Movie Themes");
SmartPtr<const CD> pConstCD = pCD; // fine?
```

SmartPtr<CD> 和 SmartPtr<const CD> 是完全不同的类型。就编译器所知，它们互不相关，因此没有理由认为它们赋值兼容。如今这大概是个老掉牙的故事了，唯一让这两种类型被视为赋值兼容的办法，是你提供了一个将 SmartPtr<CD> 类型对象转换为 SmartPtr<const CD> 类型对象的函数。如果你拥有支持成员模板的编译器，可以使用上面展示的技术自动生成所需的隐式类型转换运算符。（我之前说过，只要笨指针对应的转换可行，该技术就有效，我没开玩笑。涉及 const 的转换也不例外。）如果你没有这样的编译器，就得多费一番周折。

涉及 const 的转换是单行道：从非 const 到 const 是安全的，但从 const 到非 const 则不安全。此外，你用 const 指针能做的事，用非 const 指针也能做，但用非 const 指针还能做其他事（例如赋值）。同样，你用指向 const 的指针能做的事，用指向非 const 的指针也是合法的，但用指向非 const 的指针能做一些事（例如赋值），而用指向 const 的指针却做不到。

这些规则听起来像公有继承的规则。你可以从派生类对象转换为基类对象，但反过来不行，而且你对派生类对象能做的事，对基类对象也能做，但通常你还能对派生类对象做更多事。我们可以利用这种相似性来实现智能指针，让每个指向 T 的智能指针类公有继承自相应的指向 const T 的智能指针类：

![](img/cf6caacae3d358edd9446ba5c4af14fa_197_0.png)

```
template<class T>       // smart pointers to const
class SmartPtrToConst { // objects
  ...                   // the usual smart pointer
                        // member functions
protected:
  union {
    const T* constPointee; // for SmartPtrToConst access
    T* pointee; // for SmartPtr access
  };
};

template<class T>       // smart pointers to
class SmartPtr:         // non-const objects
public SmartPtrToConst<T> {
  ...                   // no data members
};
```

采用这种设计，指向非 const T 的智能指针对象需要包含一个指向非 const T 的笨指针，而指向 const T 的智能指针需要包含一个指向 const T 的笨指针。处理这种情况的天真的做法是在基类中放置一个指向 const T 的笨指针


派生类中以及一个指向非 const T 的原生指针。然而，这样做会很浪费，因为 `SmartPtr` 对象将包含两个原生指针：一个是从 `SmartPtrToConst` 继承的，另一个是 `SmartPtr` 本身中的。

这个问题通过采用 C 语言世界的老掉牙法宝——联合体（union）来解决，联合体在 C++ 中和在 C 中一样有用。该联合体受保护，因此两个类都可以访问它，并且它包含两种必要的原生指针类型。`SmartPtrToConst<T>` 对象使用 `constPointee` 指针，`SmartPtr<T>` 对象使用 `pointee` 指针。因此，我们无需为多个指针分配空间，就能获得两种不同指针的优势。这就是联合体的妙处。当然，两个类的成员函数必须自行限制只使用适当的指针，编译器不会在强制执行该约束方面提供任何帮助。这就是联合体的风险。

有了这种新设计，我们就得到了想要的行为：

```
SmartPtr<CD> pCD = new CD("Famous Movie Themes");
SmartPtrToConst<CD> pConstCD = pCD; // fine
```

#### 评估

这就结束了智能指针的话题，但在离开这个话题之前，我们应该问一个问题：它们值得费这个劲吗，尤其是当你的编译器不支持成员函数模板时？

通常是值得的。例如，Item 29 中的引用计数代码通过使用智能指针得到了极大的简化。此外，正如该示例所示，某些智能指针的用途范围足够有限，以至于诸如空性测试、转换为原生指针、基于继承的转换以及对指向 const 的指针的支持等都无关紧要。与此同时，智能指针的实现、理解和维护都可能很棘手。使用智能指针调试代码比使用原生指针调试代码更困难。无论你多么努力，都永远无法设计出一个能够无缝替代其原生指针对应物的通用智能指针。

尽管如此，智能指针仍然使得在代码中实现某些原本难以实现的效果成为可能。智能指针应谨慎使用，但每个 C++ 程序员迟早都会发现它们很有用。

### Item 29: Reference counting.

引用计数是一种允许多个具有相同值的对象共享该值的单一表示的技术。使用该技术有两种常见的动机。第一种是简化堆对象周围的簿记工作。一旦通过调用 `new` 分配了对象，跟踪谁 `**拥有**` 该对象就至关重要，因为所有者——且只有所有者——负责对其调用 `delete`。但是，随着程序的运行（例如通过作为参数传递指针），所有权可以在对象之间转移，因此跟踪对象的所有权是一项艰苦的工作。像 `auto_ptr`（参见 Item 9）这样的类可以帮助完成这项任务，但经验表明，大多数程序仍然无法做到这一点。引用计数消除了跟踪对象所有权的负担，因为当对象采用引用计数时，它拥有自己。当不再有人使用它时，它会自动销毁。因此，引用计数构成了一种简单的垃圾回收形式。

使用引用计数的第二种动机是简单的常识。如果许多对象具有相同的值，那么多次存储该值是愚蠢的。相反，最好让所有具有该值的对象共享其表示。这样做不仅节省内存，还能使程序运行得更快，因为不需要构建和销毁相同值的冗余副本。

像大多数简单的想法一样，这个想法悬浮在一个有趣细节的海洋之上。上帝是否在细节中未可知，但引用计数的成功实现肯定在细节中。然而，在深入细节之前，让我们先掌握基础。一个好的开始方式是看看我们最初是如何拥有许多具有相同值的对象的。以下是一种方法：

```
class String {
public:
	// the standard string type may
	// employ the techniques in this
	// Item, but that is not required
	String(const char *value = "");
	String& operator=(const String& rhs);
	...
private:
	char *data;
};
String a, b, c, d, e;
a = b = c = d = e = "Hello";
```

显而易见，对象 a 到 e 都具有相同的值，即 "Hello"。该值的表示方式取决于 String 类的实现方式，但常见的实现会让每个 String 对象携带其自身的值副本。例如，String 的赋值运算符可能像这样实现：

```
String& String::operator=(const String& rhs)
{
    if (this == &rhs) return *this;

    delete [] data;
    data = new char[strlen(rhs.data) + 1];
    strcpy(data, rhs.data);

    return *this;
}
```

鉴于此实现，我们可以如下设想五个对象及其值：

![](img/cf6caacae3d358edd9446ba5c4af14fa_200_0.png)

这种方法中的冗余显而易见。在理想世界中，我们希望将图片更改为如下所示：

![](img/cf6caacae3d358edd9446ba5c4af14fa_200_1.png)

这里只存储了一份值 “Hello” 的副本，所有具有该值的 String 对象都共享其表示。

在实践中，无法实现这个理想，因为我们需要跟踪有多少个对象正在共享一个值。如果上面的对象 a 被赋予了不同于 “Hello” 的值，我们就不能销毁值 “Hello”，因为还有四个其他对象需要它。另一方面，如果只有一个对象具有值 “Hello” 并且该对象超出了作用域，那么没有对象具有该值，我们必须销毁该值以避免资源泄漏。

需要存储当前正在共享——引用——一个值的对象数量的信息，这意味着我们的理想图片必须稍作修改，以考虑引用计数的存在：

![](img/cf6caacae3d358edd9446ba5c4af14fa_201_0.png)

（有些人把这个数字称为使用计数，但我不是其中之一。C++ 已经有足够多的自身特性了；它最后需要的就是术语派系主义。）

#### 实现引用计数

创建一个引用计数的 String 类并不困难，但确实需要注意细节，因此我们将逐步讲解此类类中最常见成员函数的实现。然而，在这样做之前，重要的是要认识到，我们需要一个地方来存储每个 String 值的引用计数。该地方不能在 String 对象中，因为我们需要每个字符串值一个引用，而不是每个字符串对象一个引用计数。这意味着值和引用计数之间存在耦合，因此我们将创建一个类来存储引用计数及其跟踪的值。我们将此类称为 StringValue，并且因为它存在的唯一理由是帮助实现 String 类，我们将其嵌套在 String 的私有部分中。此外，将 String 的所有成员函数完全访问 StringValue 数据结构会很方便，因此我们将 StringValue 声明为一个 struct。这是一个值得知道的技巧：在类的私有部分中嵌套一个 struct，是向类的所有成员提供对 struct 的访问权限，但拒绝其他所有人访问（当然，类的友元除外）的便捷方式。

我们的基本设计如下：

```
class String {
public:
... // the usual String member
// functions go here
private:
struct StringValue { ... }; // holds a reference count
// and a string value
StringValue *value; // value of this String
};
```

我们可以给这个类起一个不同的名字（也许是 RCString）来强调它是使用引用计数实现的，但类的实现不应该是该类客户关心的问题。相反，客户应该只关心类的公共接口。我们对 String 接口的引用计数实现支持与非引用计数版本完全相同的操作，那么为什么要通过将实现决策嵌入到与抽象概念对应的类名中来搞混概念水域呢？为什么要这样做呢？所以我们不这么做。

#### 以下是 StringValue：

```
class String {
private:
  struct StringValue {
    size_t refCount;
    char *data;
    StringValue(const char *initValue);
    ~StringValue();
  };
  ...
}
String::StringValue::StringValue(const char *initValue)
: refCount(1)
{
  data = new char[strlen(initValue) + 1];
  strcpy(data, initValue);
}
String::StringValue::~StringValue()
{
  delete [] data;
}
```

仅此而已，而且很明显，这远远不足以实现引用计数字符串的完整功能。首先，既没有拷贝构造函数，也没有赋值



运算符，另一方面，没有对 `refCount` 字段进行操作。别担心——缺失的功能将由 `String` 类提供。`StringValue` 的主要目的是给我们一个地方，将特定值与共享该值的 `String` 对象数量关联起来。`StringValue` 就能做到这一点，这就足够了。

现在我们准备好逐一了解 `String` 的成员函数了。我们将从构造函数开始：

```
class String {
public:
    String(const char *initValue = "");
    String(const String& rhs);
    ...
};
```

第一个构造函数的实现尽可能简单。我们使用传入的 `char*` 字符串创建一个新的 `StringValue` 对象，然后让正在构造的 `String` 对象指向这个新创建的 `StringValue`：

```
String::String(const char *initValue)
: value(new StringValue(initValue))
{}
```

对于如下形式的客户端代码，

```
String s("More Effective C++");
```

最终得到的数据结构如下：

![](img/cf6caacae3d358edd9446ba5c4af14fa_203_0.png)

分别构造但初始值相同的 `String` 对象不共享数据结构，因此如下形式的客户端代码，

```
String s1("More Effective C++");
String s2("More Effective C++");
```

会得到这个数据结构：

![](img/cf6caacae3d358edd9446ba5c4af14fa_203_1.png)

可以通过让 `String`（或 `StringValue`）跟踪现有的 `StringValue` 对象，仅针对真正唯一的字符串创建新对象来消除这种重复，但对引用计数的此类改进有些偏离正轨。因此，我将把它们留给读者作为那令人畏惧和厌恶的练习。

`String` 的拷贝构造函数不仅不受束缚，而且高效：新创建的 `String` 对象与正在被复制的 `String` 对象共享同一个 `StringValue` 对象：

```
String::String(const String& rhs)
: value(rhs.value)
{
    ++value->refCount;
}
```

从图形上看，如下代码，

```
String s1("More Effective C++");
String s2 = s1;
```

会产生这个数据结构：

![](img/cf6caacae3d358edd9446ba5c4af14fa_204_0.png)

这比传统的（非引用计数的）`String` 类高效得多，因为不需要为字符串值的第二个副本分配内存，以后也不需要释放该内存，更不需要复制本应存入该内存的值。相反，我们只需复制一个指针并递增引用计数。

`String` 析构函数也很容易实现，因为大多数时候它什么都不做。只要 `StringValue` 的引用计数不为零，就至少有一个 `String` 对象在使用该值；因此它不能被销毁。只有当被销毁的 `String` 是该值的唯一用户——即该值的引用计数为 1 时——`String` 析构函数才应销毁 `StringValue` 对象：

```
class String {
public:
    ~String();   // ...
};
...

String::~String()
{
    if (--value->refCount == 0) delete value;
}
```

将此函数的效率与非引用计数实现的析构函数进行比较。这样的函数总会调用 `delete`，并且几乎肯定会有非平凡的运行时开销。只要不同的 `String` 对象有时确实具有相同的值，上述实现有时只需递减一个计数器并将其与零比较即可。

如果到这时引用计数的优势仍不明显，那你只是没在认真听讲。

`String` 的构造和销毁就这些，所以我们将继续讨论 `String` 赋值运算符：

```
class String {
public:
    String& operator=(const String& rhs);
    ...
};
```

当客户端编写如下代码时，

```
s1 = s2; // s1 and s2 are both String objects
```

赋值的结果应该是 `s1` 和 `s2` 都指向同一个 `StringValue` 对象。因此在赋值期间应递增该对象的引用计数。此外，赋值前 `s1` 指向的 `StringValue` 对象的引用计数应递减，因为 `s1` 不再拥有该值。如果 `s1` 是唯一拥有该值的 `String`，则应销毁该值。在 C++ 中，这一切如下所示：

```
String& String::operator=(const String& rhs)
{
    if (value == rhs.value) { // do nothing if the values
        return *this; // are already the same; this
    } // subsumes the usual test of
    // this against rhs

    if (--value->refCount == 0) { // destroy this's value if
        delete value; // no one else is using it
    }

    value = rhs.value; // have *this share rhs's
    ++value->refCount; // value

    return *this; // value
}
```

#### 写时复制

为了完善对引用计数字符串的考察，请考虑数组下标运算符（`[]`），它允许读写字符串中的单个字符：

```
class String {
public:
  const char& operator[](int index) const; // for const Strings
  char& operator[](int index); // for non-const Strings
  ...
};
```

此函数 const 版本的实现很简单，因为它是只读操作；字符串的值不会受到影响：

```
const char& String::operator[](int index) const
{
  return value->data[index];
}
```

（此函数遵循 C++ 的伟大传统，对 `index` 不进行任何合理性检查。和往常一样，如果你希望更严格的参数验证，很容易添加。）

`operator[]` 的非 const 版本则完全是另一回事。此函数可能被调用来读取一个字符，但也可能被调用来写入一个字符：

```
String s;
...
cout << s[3]; // this is a read
s[5] = 'x'; // this is a write
```

我们希望以不同的方式处理写入。简单的读取可以像上面 `operator[]` 的 const 版本一样处理，但写入必须以完全不同的方式实现。

当我们修改 `String` 的值时，必须小心避免修改碰巧共享同一 `StringValue` 对象的其他 `String` 对象的值。不幸的是，C++ 编译器无法告诉我们特定的 `operator[]` 用法是用于读取还是写入，因此我们必须悲观地假设所有对非 const `operator[]` 的调用都是用于写入。（代理类可以帮助我们区分读取和写入——参见第 30 条。）

为了安全地实现非 const `operator[]`，我们必须确保没有其他 `String` 对象共享即将被假定写入修改的 `StringValue`。简而言之，每当我们返回指向该 `StringValue` 对象内部字符的引用时，必须确保该 `String` 的 `StringValue` 对象的引用计数恰好为一。具体做法如下：

```
char& String::operator[](int index)
{
    // if we're sharing a value with other String objects,
    // break off a separate copy of the value for ourselves
    if (value->refCount > 1) {
        --value->refCount; // decrement current value's
        // refCount, because we won't
        // be using that value any more
        value =
        new StringValue(value->data); // make a copy of the
        // value for ourselves
    }
    // return a reference to a character inside our
    // unshared StringValue object
    return value->data[index];
}
```

这一想法——在不得不在自己的值副本上进行写入之前，先与其他对象共享该值——在计算机科学中有着悠久而卓越的历史，尤其是在操作系统中，进程通常被允许共享页面，直到它们想要修改自己页面副本上的数据。这种技术足够常见，以至于有了一个名字：写时复制。它是更一般效率方法的一个具体示例，即惰性求值（参见第 17 条）。

#### 指针、引用和写时复制

这种写时复制实现使我们几乎可以同时保持效率和正确性。还有一个持续存在的问题。请考虑这段代码：

```
String s1 = "Hello";
char *p = &s1[1];
```

此时我们的数据结构如下：

![](img/cf6caacae3d358edd9446ba5c4af14fa_207_0.png)

现在请考虑一条额外的语句：

```
String s2 = s1;
```



String 的拷贝构造函数会让 s2 共享 s1 的 StringValue，因此生成的数据结构如下：

![](img/cf6caacae3d358edd9446ba5c4af14fa_208_0.png)

那么，诸如下面这样的语句的含义，实在不堪设想：

```
*p = 'x'; // modifies both s1 and s2!
```

String 的拷贝构造函数无法检测到这个问题，因为它无法知道是否存在指向 s1 的 StringValue 对象的指针。而且这个问题不仅限于指针；如果有人保存了对 String 的非 const operator [] 返回结果的引用，也会存在这个问题。

处理这个问题至少有三种方法。第一种是忽略它，假装它不存在。这种方法在实现引用计数字符串的类库中令人沮丧地常见。如果你能使用引用计数字符串，试试上面的例子，看看你是否也感到沮丧。如果你不确定是否能使用引用计数字符串，无论如何也试试这个例子。通过封装的妙用，你可能在不知不觉中正在使用这种类型。

并非所有实现都忽略此类问题。处理此类困难的一种稍微高级一点的方法是将其定义为不存在。采用此策略的实现通常会在文档中写下类似这样的话：“不要这样做。如果你这样做，结果是未定义的。”如果你随后仍然这样做——无论是有意还是无意——并对结果抱怨，它们会回答说：“好吧，我们告诉过你不要这样做。”此类实现通常效率很高，但在可用性方面却令人不满意。

第三种解决方案是消除问题。其实现并不困难，但可以减少对象之间的值共享量。其要点如下：为每个 StringValue 对象添加一个标志，指示该对象是否可共享。最初打开该标志（对象可共享），但每当对该对象所代表的值调用非 const operator [] 时，就将其关闭。一旦标志设置为 false，它将永远保持该状态。†

† 标准 C++ 库中的 string 类型（参见条款 35）采用了解决方案二和三的组合。非 const operator [] 返回的引用保证在下一次可能修改字符串的函数调用之前保持有效。之后，使用该引用（或其所指向的字符）会产生未定义的结果。这使得每当调用可能修改字符串的函数时，字符串的可共享标志都可以重置为 true。

下面是包含可共享标志的 StringValue 的修改版本：

```
class String {
private:
struct StringValue {
size_t refCount;
bool shareable; // add this line
char *data;
StringValue(const char *initValue);
~StringValue();
};
...
String::StringValue::StringValue(const char *initValue)
    : refCount(1), // add this comma
      shareable(true) // add this line
{
    data = new char[strlen(initValue) + 1];
    strcpy(data, initValue);
}
String::~StringValue()
{
    delete [] data;
}
```

可以看出，不需要做太多改动；需要修改的三行代码已用注释标记。当然，String 的成员函数必须更新以考虑 shareable 字段。拷贝构造函数的做法如下：

```
String::String(const String& rhs)
{
    if (rhs.value->shareable) {
        value = rhs.value;
        ++value->refCount;
    }
    else {
        value = new StringValue(rhs.value->data);
    }
}
```

String 的所有其他成员函数都必须以类似的方式检查 shareable 字段。operator[] 的非 const 版本是唯一会将 shareable 标志设置为 false 的函数：

```
char& String::operator[](int index)
{
    if (value->refCount > 1) {
        --value->refCount;
        value = new StringValue(value->data);
    }
    value->shareable = false;    // add this

    return value->data[index];
}
```

如果你使用条款 30 中的代理类技术来区分 `operator[]` 中的读取用法和写入用法，通常可以减少必须标记为不可共享的 StringValue 对象的数量。

#### 引用计数基类

引用计数不仅对字符串有用。任何不同对象可能共享值的类，都是引用计数的合适候选者。然而，重写一个类以利用引用计数可能需要大量工作，而我们大多数人已经有足够多的事情要做。如果我们能以与上下文无关的方式编写（并测试和文档化）引用计数代码，然后在需要时将其移植到类上，那该多好？当然会很好。命运的一个奇妙转折是，有一种方法可以做到这一点（或者至少做到大部分）。

第一步是为引用计数对象创建一个名为 `RCObject` 的基类。任何希望利用自动引用计数的类都必须继承自这个类。`RCObject` 封装了引用计数本身，以及递增和递减该计数的函数。它还包含在值不再使用时（即其引用计数变为 0 时）销毁该值的代码。最后，它包含一个用于跟踪该值是否可共享的字段，并提供查询该值并将其设置为 false 的函数。不需要将可共享字段设置为 true 的函数，因为所有值默认都是可共享的。如上所述，一旦对象被标记为不可共享，就无法再使其可共享。

RCObject 的类定义如下：

```
class RCObject {
public:
    RCObject();
    RCObject(const RCObject& rhs);
    RCObject& operator=(const RCObject& rhs);
    virtual ~RCObject() = 0;

    void addReference();
    void removeReference();
    void markUnshareable();
    bool isShareable() const;
    bool isShared() const;

private:
    size_t refCount;
    bool shareable;
};
```

RCObject 可以被创建（作为更派生对象的基类部分）和销毁；可以向其添加新引用并移除当前引用；可以查询其可共享状态并将其禁用；还可以报告它们当前是否正在被共享。这就是它们所提供的全部。作为封装可引用计数概念的类，我们有权期望它们做的也就这些。请注意那个一目了然的虚析构函数，这无疑表明该类设计用作基类。还请注意析构函数是纯虚函数，这无疑表明该类设计为仅用作基类。

实现 RCObject 的代码，至少是简洁的：

```
RCObject::RCObject()
    : refCount(0), shareable(true) { }

RCObject::RCObject(const RCObject&)
    : refCount(0), shareable(true) { }

RCObject& RCObject::operator=(const RCObject&)
{ return *this; }

RCObject::~RCObject() {    // virtual dtors must always
    // be implemented, even if
    // they are pure virtual
    // and do nothing (see also
    // Item 33)
}

void RCObject::addReference() { ++refCount; }

void RCObject::removeReference()
{ if (--refCount == 0) delete this; }

void RCObject::markUnshareable()
{ shareable = false; }

bool RCObject::isShareable() const
{ return shareable; }

bool RCObject::isShared() const
{ return refCount > 1; }
```

奇怪的是，我们在两个构造函数中都将 `refCount` 设置为 0。这似乎违反直觉。至少新 `RCObject` 的创建者肯定在引用它！结果表明，让 `RCObject` 的创建者自己将 `refCount` 设置为 1 可以简化事情，因此我们在这里不妨碍他们。我们很快就会看到由此带来的代码简化。

另一个奇怪的是，拷贝构造函数总是将 `refCount` 设置为 0，无论我们正在拷贝的 `RCObject` 的 `refCount` 值是多少。这是因为我们正在创建一个表示值的新对象，而新值始终是未共享的，并且仅由其创建者引用。同样，创建者负责将 `refCount` 设置为适当的值。

`RCObject` 的赋值运算符看起来简直颠覆：它 _什么都不做_。坦率地说，这个运算符不太可能被调用。`RCObject` 是共享 _值_ 对象的基类，在基于引用计数的系统中，此类对象不会相互赋值，而是 _指向_ 它们的对象会进行赋值。在我们的情况中，我们不期望 `StringValue` 对象相互赋值，我们只期望 `String` 对象参与赋值。在这样的赋值中，`StringValue` 的值没有任何变化——只修改了 `StringValue` 的引用计数。

尽管如此，可以想象某个尚未编写的类将来可能会从 `RCObject` 继承，并希望允许引用计数值的赋值（参见条款 32）。如果是这样，`RCObject` 的赋值运算符应该做正确的事，而正确的事就是什么都不做。要了解原因，想象一下我们希望允许 `StringValue` 对象之间的赋值。给定 `StringValue` 对象 `sv1` 和 `sv2`，在赋值时 `sv1` 和 `sv2` 的引用计数会发生什么变化？

```
sv1 = sv2;       // how are sv1's and sv2's reference
                 // counts affected?
```

在赋值之前，有一些 String 对象指向 sv1。赋值不会改变这个数字，因为只有 sv1 的值发生了变化。同样，在赋值之前，有一些 String 对象指向 sv2，赋值后，完全相同的 String 对象仍然指向 sv2。sv2 的引用计数也保持不变。因此，当 RCObjects 参与赋值时，指向这些对象的对象数量不受影响，因此 `RCObject::operator=` 不应更改任何引用计数。上面的实现正是如此。违反直觉？也许吧，但它仍然是正确的。

`RCObject::removeReference` 的代码不仅负责递减对象的 `refCount`，还负责销毁该对象



如果 refCount 的新值为 0。它完成后一项任务的方式是删除 this，正如第 27 条所解释的，只有在我们知道 *this 是堆对象时才安全。为了让这个类成功，我们必须设计事物，使得 RCObjects 只能在堆上创建。实现这一目标的一般方法在第 27 条中讨论，但我们在此情况下将采用的具体措施在本条末尾描述。

为了利用我们新的引用计数基类，我们修改 StringValue 以从 RCObject 继承其引用计数能力：

```cpp
class String {
private:
    struct StringValue: public RCObject {
        char *data;
        StringValue(const char *initValue);
        ~StringValue();
    };
    ...
};
String::StringValue::StringValue(const char *initValue)
{
    data = new char[strlen(initValue) + 1];
    strcpy(data, initValue);
}
String::StringValue::~StringValue()
{
    delete [] data;
}
```

这个版本的 StringValue 与我们之前看到的几乎完全相同。唯一改变的是 StringValue 的成员函数不再操作 refCount 字段。RCObject 现在处理它们过去所做的事情。

如果看到嵌套类（StringValue）从与嵌套类（String）无关的类（RCObject）继承而感到不安，请不要难过。起初对每个人来说都看起来很奇怪，但这完全没问题。嵌套类和其他类一样是一个类，因此它有自由继承它喜欢的任何其他类。随着时间的推移，你对这种继承关系会习以为常。

#### 自动化引用计数操作

RCObject 类为我们提供了存储引用计数的地方，并提供了可通过其操作该引用计数的成员函数，但对这些函数的调用仍必须手动插入到其他类中。仍然由 String 的拷贝构造函数和 String 的赋值运算符来在 StringValue 对象上调用 addReference 和 removeReference。这很笨拙。我们希望也将这些调用移出到一个可重用的类中，从而让 String 等类的作者无需担心引用计数的任何细节。这能做到吗？C++ 不应该支持重用吗？

可以，而且确实如此。没有简单的方法来安排事物，使得所有引用计数考虑都能从应用程序类中移出，但有一种方法可以为大多数类消除其中的大部分。（在某些应用程序类中，你无法消除所有引用计数代码，但不幸的是，我们的 String 类并非其中之一。一个成员函数破坏了派对，我猜你不会太惊讶地听到，它是我们的老对头，即 operator[] 的非 const 版本。不过，请鼓起勇气；我们最终会驯服那个捣蛋鬼。）

请注意，每个 String 对象都包含一个指向表示该 String 值的 StringValue 对象的指针：

```cpp
class String {
private:
    struct StringValue: public RCObject { ... };
    StringValue *value; // value of this String
    ...
};
```

每当指向它的指针上发生任何“有趣”的事情时，我们都必须操作 StringValue 对象的 refCount 字段。“有趣的事情”包括复制指针、重新赋值指针和销毁指针。如果我们能以某种方式让指针本身检测到这些事情，并自动执行对 refCount 字段所需的操作，那我们就万事大吉了。不幸的是，指针是相当迟钝的生物，它们检测到任何事情的可能性都很小，更不用说自动对检测到的事情做出反应了。幸运的是，有一种方法可以让它们变得敏锐：用表现得像指针但功能更多的对象来替换它们。

这样的对象称为智能指针，你可以在第 28 条中阅读比你可能关心的更详细的内容。就我们这里的目的而言，只需知道智能指针对象支持成员选择（->）和解引用（*）操作，就像真正的指针一样（在此上下文中，通常被称为“笨指针”），并且像笨指针一样，它们是强类型的：你不能让指向 T 的智能指针指向不是 T 类型的对象。

以下是一个用于充当引用计数对象智能指针的对象的模板：

```cpp
// template class for smart pointers-to-T objects. T must
// support the RCObject interface, typically by inheriting
// from RCObject
template<class T>
class RCPtr {
public:
    RCPtr(T* realPtr = 0);
    RCPtr(const RCPtr& rhs);
    ~RCPtr();

    RCPtr& operator=(const RCPtr& rhs);

    T* operator->() const;   // see Item 28
    T& operator*() const;    // see Item 28

private:
    T* pointee;              // dumb pointer to
                             // object is emulating

    void init();             // common initialization
                             // code
};
```

这个模板使智能指针对象能够控制其构造、赋值和销毁期间发生的事情。当发生此类事件时，这些对象可以自动对其指向的对象中的 refCount 字段执行适当的操作。

例如，当创建 RCPtr 时，它指向的对象需要增加其引用计数。无需强迫应用程序开发人员手动处理这个烦人的细节，因为 RCPtr 构造函数可以自行处理。两个构造函数中的代码几乎相同——只有成员初始化列表不同——因此，与其写两遍，不如将其放在一个名为 init 的私有成员函数中，并让两个构造函数都调用它：

```cpp
template<class T>
RCPtr<T>::RCPtr(T* realPtr) : pointee(realPtr)
{
    init();
}

template<class T>
RCPtr<T>::RCPtr(const RCPtr& rhs) : pointee(rhs.pointee)
{
    init();
}
```

```cpp
template<class T>
void RCPtr<T>::init()
{
    if (pointee == 0) {        // if the dumb pointer is
        return;                // null, so is the smart one
    }

    if (pointee->isShareable() == false) { // if the value
        pointee = new T(*pointee); // isn't shareable,
    }                            // copy it

    pointee->addReference();   // note that there is now a
    // new reference to the value
}
```

将通用代码移动到像 init 这样的单独函数中是堪称典范的软件工程，但当像这种情况一样，该函数行为不正确时，其光彩就会黯淡。

问题在于。当 init 需要创建一个值的新副本（因为现有副本不可共享）时，它执行以下代码：

```
pointee = new T(*pointee);
```

pointee 的类型是指向 T 的指针，因此该语句创建一个新的 T 对象，并通过调用 T 的拷贝构造函数对其进行初始化。在 String 类的 RCPtr 情况下，T 将是 String::StringValue，因此上述语句将调用 String::StringValue 的拷贝构造函数。然而，我们没有为该类声明拷贝构造函数，因此我们的编译器会为我们生成一个。根据 C++ 中自动生成的拷贝构造函数的规则，生成的拷贝构造函数只会复制 StringValue 的 data 指针；它不会复制 data 指向的 char* 字符串。这种行为在几乎任何类中都是灾难性的（不仅仅是引用计数类），这就是为什么你应该养成习惯，为所有包含指针的类编写拷贝构造函数（和赋值运算符）。

RCPtr<T> 模板的正确行为取决于 T 包含一个拷贝构造函数，该函数对 T 所表示的值进行真正独立的副本（即深拷贝）。在将 StringValue 与 RCPtr 类一起使用之前，我们必须为其添加这样的构造函数：

```cpp
class String {
private:
    struct StringValue: public RCObject {
        StringValue(const StringValue& rhs);
        ...
    };
    ...
};

String::StringValue::StringValue(const StringValue& rhs)
{
    data = new char[strlen(rhs.data) + 1];
    strcpy(data, rhs.data);
}
```

存在深拷贝拷贝构造函数并非 RCPtr<T> 对 T 做出的唯一假设。它还要求 T 继承自 RCObject，或者至少 T 提供 RCObject 所提供的所有功能。考虑到 RCPtr 对象设计为仅指向引用计数对象，这几乎不是一个不合理的假设。尽管如此，该假设必须被文档化。

RCPtr<T> 中的最后一个假设是，被指向对象的类型是 T。这似乎足够明显。毕竟，pointee 被声明为 T* 类型。但 pointee 实际上可能指向从 T 派生的类。例如，如果我们有一个名为 SpecialStringValue 的类，它继承自 String::StringValue。

```cpp
class String {
private:
    struct StringValue: public RCObject { ... };
    struct SpecialStringValue: public StringValue { ... };
    ...
};
```





我们可能最终得到一个包含 RCPtr<StringValue> 的 String，该指针指向一个 SpecialStringValue 对象。在这种情况下，我们希望调用 init 的这部分。

```
pointee = new T(*pointee); // T is StringValue, but // pointee really points to // a SpecialStringValue
```

以调用 SpecialStringValue 的拷贝构造函数，而不是 StringValue 的。我们可以通过使用虚拟拷贝构造函数（参见第 25 条）来安排这种情况。就我们的 String 类而言，我们不希望类从 StringValue 派生，因此我们将忽略此问题。

有了 RCPtr 的构造函数，类的其余函数可以以显著更快的速度来处理。RCPtr 的赋值很简单，尽管需要测试新赋值的值是否可共享，这会稍微复杂化问题。幸运的是，此类复杂情况已经由为 RCPtr 构造函数创建的 init 函数处理过了。我们利用这一事实，在此再次使用它：

```
template<class T>
RCPtr<T>& RCPtr<T>::operator=(const RCPtr<T>& rhs)
{
if (pointee != rhs.pointee) { // skip assignments
// where the value
// doesn't change
T *oldPointee = pointee; // save old pointee value
pointee = rhs.pointee; // point to new value
init(); // if possible, share it
// else make own copy
if (oldPointee) {
oldPointee->removeReference(); // remove reference to
// current value
}
}
return *this;
}
```

析构函数更简单。当 RCPtr 被销毁时，它只是移除对引用计数对象的引用：

```
template<class T>
RCPtr<T>::~RCPtr()
{
if (pointee) pointee->removeReference();
}
```

如果刚刚过期的 RCPtr 是对该对象的最后一个引用，该对象将在 RCPtr 的 removeReference 成员函数内部被销毁。因此，RCPtr 对象永远不需要担心销毁它们指向的值。

最后，RCPtr 的指针模拟运算符是智能指针样板代码的一部分，你可以在第 28 条中阅读相关内容：

```
template<class T>
T* RCPtr<T>::operator->() const { return pointee; }

template<class T>
T& RCPtr<T>::operator*() const { return *pointee; }
```

#### 把所有部分组合在一起

够了！终于！长久以来，我们终于有条件把所有部分组合起来，基于可重用的 RCOObject 和 RCPtr 类构建一个引用计数的 String 类。希望你没有忘记，那正是我们最初的目标。

每个引用计数字符串都通过此数据结构实现：

![](img/cf6caacae3d358edd9446ba5c4af14fa_219_0.png)

构成此数据结构的类定义如下：

```
template<class T>
// template class for smart
// pointers-to-T objects; T
// must inherit from RCOObject
class RCPtr {
 public:
  RCPtr(T* realPtr = 0);
  RCPtr(const RCPtr& rhs);
  ~RCPtr();

  RCPtr& operator=(const RCPtr& rhs);

  T* operator->() const;
  T& operator*() const;

 private:
  T* pointee;

  void init();
};
```

```
class RCOObject {
    public:
    // base class for reference-
    // counted objects
    RCOObject();
    RCOObject(const RCOObject& rhs);
    RCOObject& operator=(const RCOObject& rhs);
    virtual ~RCOObject() = 0;

    void addReference();
    void removeReference();

    void markUnshareable();
    bool isShareable() const;
    bool isShared() const;

    private:
    size_t refCount;
    bool shareable;
};
```

```
class String { // class to be used by
    public: // application developers
    String(const char *value = "");

    const char &operator[](int index) const;
    char &operator[](int index);

    private:
    // class representing string values
    struct StringValue: public RCOObject {
    char *data;
    StringValue(const char *initValue);
    StringValue(const StringValue& rhs);
    void init(const char *initValue);
    ~StringValue();
    };

    RCPtr<StringValue> value;
};
```

大部分情况下，这只是对我们已开发内容的回顾，因此不应有太多意外。仔细检查会发现，我们为 String::StringValue 添加了一个 init 函数，但正如下面将看到的，它与 RCPtr 中对应函数的目的相同：它防止构造函数中的代码重复。

此 String 类的公共接口与我们在本条开头使用的那个之间存在显著差异。拷贝构造函数在哪里？赋值运算符在哪里？析构函数在哪里？这里肯定有问题。

其实不然。没有问题。事实上，有些东西运行得非常完美。如果你看不出是什么，请做好迎接 C++ 领悟时刻的准备。

我们不再需要那些函数了。当然，String 对象的拷贝仍然受支持，而且拷贝确实会正确处理底层的引用计数 StringValue 对象，但 String 类不需要提供一行代码来实现这一点。这是因为编译器生成的 String 拷贝构造函数会自动调用 String 的 RCPtr 成员的拷贝构造函数，而该类的拷贝构造函数将执行 StringValue 对象的所有必要操作，包括其引用计数。记住，RCPtr 是一个智能指针？我们设计它来处理引用计数的细节，所以它就是这样做的。它还处理赋值和销毁，这就是为什么 String 也不需要编写那些函数。我们最初的目标是将不可重用的引用计数代码从手写的 String 类中移出，放入与上下文无关的类中，以便任何类都可以使用。现在我们已经做到了（以 RCOObject 和 RCPtr 类的形式），所以当它突然开始工作时，不要太惊讶。它本就应该这样工作。

为了让你所有内容都在一个地方，以下是 RCOObject 的实现：

```cpp
RCOObject::RCOObject()
: refCount(0), shareable(true) {}
RCOObject::RCOObject(const RCOObject&)
: refCount(0), shareable(true) {}
RCOObject& RCOObject::operator=(const RCOObject&)
{ return *this; }
RCOObject::~RCOObject() {}
void RCOObject::addReference() { ++refCount; }
void RCOObject::removeReference()
{ if (--refCount == 0) delete this; }
void RCOObject::markUnshareable()
{ shareable = false; }
bool RCOObject::isShareable() const
{ return shareable; }
bool RCOObject::isShared() const
{ return refCount > 1; }
```

以下是 RCPtr 的实现：

```
template<class T>
void RCPtr<T>::init()
{
    if (pointee == 0) return;
    if (pointee->isShareable() == false) {
        pointee = new T(*pointee);
    }
    pointee->addReference();
}
```

```
template<class T>
RCPtr<T>::RCPtr(T* realPtr)
    : pointee(realPtr)
{ init(); }
```

```
template<class T>
RCPtr<T>::RCPtr(const RCPtr& rhs)
    : pointee(rhs.pointee)
{ init(); }
```

```
template<class T>
RCPtr<T>::~RCPtr()
{ if (pointee) pointee->removeReference(); }
```

```
template<class T>
RCPtr<T>& RCPtr<T>::operator=(const RCPtr& rhs)
{
    if (pointee != rhs.pointee) {
        T *oldPointee = pointee;
        pointee = rhs.pointee;
        init();
        if (oldPointee) oldPointee->removeReference();
    }
    return *this;
}
```

```
template<class T>
T* RCPtr<T>::operator->() const { return pointee; }
```

```
template<class T>
T& RCPtr<T>::operator*() const { return *pointee; }
```

String::StringValue 的实现如下：

```
void String::StringValue::init(const char *initValue)
{
    data = new char[strlen(initValue) + 1];
    strcpy(data, initValue);
}
```

```
String::StringValue::StringValue(const char *initValue)
{ init(initValue); }
```

```
String::StringValue::StringValue(const StringValue& rhs)
{ init(rhs.data); }
String::StringValue::~StringValue()
{ delete [] data; }
```

最终，所有道路都通向 String，该类的实现方式如下：

```
String::String(const char *initValue)
: value(new StringValue(initValue)) {}
const char& String::operator[](int index) const
{ return value->data[index]; }
char& String::operator[](int index)
{
if (value->isShared())
{
value = new StringValue(value->data);
}
value->markUnshareable();
return value->data[index];
}
```

如果将此 String 类的代码与我们使用原始指针为 String 类开发的代码进行比较，你会被两点所震撼。首先，这里的代码比那里少得多。这是因为 RCPtr 承担了以前由 String 承担的大部分引用计数负担。其次，String 中保留的代码几乎没有变化：智能指针基本上无缝地替换了原始指针。事实上，唯一的变化在 operator[] 中，我们在那里调用 isShared 而不是直接检查 refCount 的值，并且我们使用智能 RCPtr 对象消除了在写时复制期间手动操作引用计数的需要。

当然，这一切都很好。谁能反对更少的代码？谁能反对封装成功案例？然而，底线更多地取决于这个新式 String 类对其客户端的影响，而不是其实现细节，而正是在这里事情真正闪耀。如果说没有消息就是好消息，那么这里的消息确实非常好。String 接口没有改变。我们添加了引用计数，我们添加了将单个字符串值标记为不可共享的能力，我们将引用计数性的概念移入一个新的基类，我们添加了智能指针来自动化引用计数的操作，然而不需要更改一行客户端代码。当然，我们更改了 String 类定义，因此希望利用引用计数字符串的客户端必须重新编译和重新链接，但他们在代码上的投资完全得到了保留。你看？封装确实是一件美妙的事情。




#### 为现有类添加引用计数

迄今为止我们讨论的一切都假设我们能够访问感兴趣类的源代码。但如果我们想将引用计数的好处应用到某个类 Widget 上，而这个类位于我们无法修改的库中，该怎么办呢？无法让 Widget 继承自 RCObject，因此我们无法将智能 RCPtr 与其配合使用。我们就没办法了吗？

并非如此。通过对我们的设计进行一些小修改，我们可以为任何类型添加引用计数。

首先，让我们考虑一下，如果可以让 Widget 继承自 RCObject，我们的设计会是什么样子。在这种情况下，我们需要为客户端添加一个 RCWidget 类，但之后一切都将与我们的 String/StringValue 示例类似，RCWidget 扮演 String 的角色，Widget 扮演 StringValue 的角色。设计如下所示：

![](img/cf6caacae3d358edd9446ba5c4af14fa_224_0.png)

我们现在可以应用计算机科学中的一条格言：大多数问题都可以通过增加一层间接性来解决。我们添加一个新类 CountHolder 来保存引用计数，并让 CountHolder 继承自 RCObject。我们还让 CountHolder 包含一个指向 Widget 的指针。然后，我们用同样智能的 RCIPtr 模板替换智能 RCPtr 模板，RCIPtr 模板了解 CountHolder 类的存在。（RCIPtr 中的 "I" 代表 "indirect"，即间接。）修改后的设计如下所示：

![](img/cf6caacae3d358edd9446ba5c4af14fa_224_1.png)

正如 StringValue 是对 String 客户端隐藏的实现细节一样，CountHolder 也是对 RCWidget 客户端隐藏的实现细节。事实上，它是 RCIPtr 的实现细节，因此嵌套在该类中。RCIPtr 的实现如下：

```cpp
template<class T>
class RCIPtr {
public:
    RCIPtr(T* realPtr = 0);
    RCIPtr(const RCIPtr& rhs);
    ~RCIPtr();
    RCIPtr& operator=(const RCIPtr& rhs);
    T* operator->() const;
    T& operator*() const;
    RCObject& getRCObject()    // give clients access to
    { return *counter; }    // isShared, etc.
private:
    struct CountHolder: public RCObject {
        ~CountHolder() { delete pointee; }
        T* pointee;
    };
    CountHolder *counter;
    void init();
};
```

```cpp
template<class T>
void RCIPtr<T>::init()
{
    if (counter->isShareable() == false) {
        T *oldValue = counter->pointee;
        counter = new CountHolder;
        counter->pointee = oldValue ? new T(*oldValue) : 0;
    }
    counter->addReference();
}
```

```cpp
template<class T>
RCIPtr<T>::RCIPtr(T* realPtr)
    : counter(new CountHolder)
{
    counter->pointee = realPtr;
    init();
}
```

```cpp
template<class T>
RCIPtr<T>::RCIPtr(const RCIPtr& rhs)
    : counter(rhs.counter)
{
    init();
}
```

```cpp
template<class T>
RCIPtr<T>::~RCIPtr()
{
    counter->removeReference();
}
```

```cpp
template<class T>
RCIPtr<T>& RCIPtr<T>::operator=(const RCIPtr& rhs)
{
    if (counter == rhs.counter) {
        counter->removeReference();
        counter = rhs.counter;
        init();
    }
    return *this;
}
```

```cpp
template<class T>
T* RCIPtr<T>::operator->() const
{
    return counter->pointee;
}
template<class T>
T& RCIPtr<T>::operator*() const
{
    return *(counter->pointee);
}
```

如果将此实现与 RCPtr 的实现进行比较，你会发现它们在概念上是相同的。它们的区别仅在于：RCPtr 对象直接指向值，而 RCIPtr 对象通过中间的 CountHolder 对象指向值。

有了 RCIPtr，实现 RCWidget 就很容易了，因为 RCWidget 中的每个函数都是通过底层 RCIPtr 将调用转发给 Widget 对象来实现的。例如，如果 Widget 如下所示，

```cpp
class Widget {
public:
    Widget(int size);
    Widget(const Widget& rhs);
    ~Widget();
    Widget& operator=(const Widget& rhs);
    void doThis() const;
    int showThat() const;
};
```

RCWidget 将定义如下：

```cpp
class RCWidget {
public:
    RCWidget(int size): value(new Widget(size)) {}
    void doThis()
    {
        if (value.getRCObject().isShared()) { // do COW if
            value = new Widget(*value); // Widget is shared
        }
        value->doThis();
    }
    int showThat() const { return value->showThat(); }
private:
    RCIPtr<Widget> value;
};
```

#### 引用计数

请注意，RCWidget 构造函数如何通过 new 运算符（参见第 8 条）将其接收到的参数传递给 Widget 构造函数；RCWidget::doThis 如何调用 Widget 类中的 doThis；以及 RCWidget::showThat 如何返回其 Widget 对应项所返回的内容。还要注意，RCWidget 没有声明拷贝构造函数、赋值运算符和析构函数。与 String 类一样，无需编写这些函数。得益于 RCIPtr 类的行为，默认版本会做正确的事。

如果你觉得创建 RCWidget 如此机械，可以将其自动化，那么你是对的。编写一个以类似 Widget 的类作为输入并生成类似 RCWidget 的类作为输出的程序并不困难。如果你编写了这样的程序，请告诉我。

#### 评估

让我们摆脱小部件、字符串、值、智能指针和引用计数基类等细节。这为我们提供了一个后退一步、从更广阔的背景下审视引用计数的机会。在那个更一般的背景下，我们必须解决一个更高层次的问题，即：引用计数何时是一种合适的技术？

引用计数实现并非没有代价。每个引用计数值都会随身携带一个引用计数，大多数操作都需要以某种方式检查或操纵这个引用计数。因此，对象值需要更多内存，并且在处理它们时有时会执行更多代码。此外，引用计数类的底层源代码比实现较简单的类要复杂得多。未引用计数的字符串类通常独立存在，而我们最终的 String 类除非辅以三个辅助类（StringValue、RCObject 和 RCPtr），否则毫无用处。诚然，我们更复杂的设计在值可以共享时承诺更高的效率，它消除了跟踪对象所有权的需求，并促进了引用计数思想和实现的可重用性。尽管如此，这四个类必须被编写、测试、记录和维护，这比编写、测试、记录和维护一个单一类要多得多的工作。即使是经理也能看出来。

引用计数是一种优化技术，其前提是对象通常会共享值（另见第 18 条）。如果这个假设不成立，引用计数将比更传统的实现使用更多内存，并且会执行更多代码。另一方面，如果你的对象确实倾向于具有共同值，引用计数应该能为你节省时间和空间。你的对象值越大，能够同时共享值的对象越多，你节省的内存就越多。你能够在对象之间复制和赋值的次数越多，你节省的时间就越多。创建和销毁一个值的代价越高，你在那里节省的时间也就越多。简而言之，引用计数在以下条件下最有助于提高效率：

- 相对较少的值被相对较多的对象共享。这种共享通常通过对赋值运算符和拷贝构造函数的调用产生。对象/值比率越高，引用计数的论据就越充分。

- 对象值的创建或销毁代价高昂，或者它们占用大量内存。即使是这种情况，除非这些值可以被多个对象共享，否则引用计数也不会给你带来任何好处。

判断这些条件是否满足只有一个可靠的方法，而那种方法不是猜测或依赖程序员的直觉（另见第 16 条）。判断你的程序是否能从引用计数中受益的可靠方法是对其进行性能分析或插桩。这样你就可以发现创建和销毁值是否是性能瓶颈，并可以测量对象/值比率。只有在掌握了这些数据后，你才能确定引用计数的好处（有很多）是否超过了其缺点（也有很多）。

即使满足上述条件，采用引用计数的设计仍可能不合适。某些数据结构（例如，有向图）会导致自引用或循环依赖结构。这类数据结构倾向于产生孤立的对象集合，无人使用，其引用计数永远不会降至零。这是因为未使用结构中的每个对象都至少被同一结构中的另一个对象指向。工业级垃圾回收器使用特殊技术来查找此类结构并将其消除，但我们在此处考察的简单引用计数方法不容易扩展以包含此类技术。

即使效率不是你的首要考虑，引用计数也可能很有吸引力。如果你发现自己因不确定谁有权删除什么而感到负担沉重，引用计数可能正是你需要的减轻负担的技术。许多程序员仅出于这个原因就专注于引用计数。

让我们以一个技术细节结束这次讨论，来处理一个剩余的悬而未决的问题。当 RCObject::removeReference 递减对象的引用计数时，它会检查新计数是否为 0。如果它


是，removeReference 通过删除 this 来销毁对象。只有当对象是通过调用 new 分配时，这才是安全的操作，因此我们需要某种方法来确保 RCObjects 仅以这种方式创建。

在这种情况下，我们通过约定来做到这一点。RCObject 设计用于作为引用计数值对象的基类，而这些值对象应仅由智能 RCPtr 指针引用。此外，值对象应仅由意识到值正在共享的应用程序对象实例化；描述值对象的类永远不应可供一般使用。在我们的示例中，值对象的类是 StringValue，我们通过将其设为 String 中的私有类来限制其使用。只有 String 可以创建 StringValue 对象，因此 String 类的作者有责任确保所有此类对象都通过 new 分配。

因此，我们针对 RCObjects 只能在堆上创建这一约束的方法是，将遵守该约束的责任分配给一组明确定义的类，并确保只有这组类可以创建 RCObjects。没有可能让随意的客户端意外（或恶意地）以不当方式创建 RCObjects。我们限制创建引用计数对象的权利，当我们授予该权利时，会明确说明它伴随着遵循对象创建规则的相应责任。

### 第 30 条：代理类。

虽然你的亲戚可能是一维的，但世界一般来说不是。不幸的是，C++ 尚未认识到这一事实。至少，在语言对数组的支持中，几乎没有证据表明如此。你可以在 FORTRAN、BASIC，甚至 COBOL 中创建二维、三维——哎呀，你可以创建 n维——数组（好吧，FORTRAN 只允许最多七个维度，但我们不必计较），但你能在 C++ 中做到吗？只能有时做到，而且即便如此也只能算是勉强。

以下是合法的：

```
int data[10][20]; // 2D array: 10 by 20
```

然而，使用变量作为维度大小的相应结构则不合法：

```
void processInput(int dim1, int dim2)
{
    int data[dim1][dim2]; // error! array dimensions
    ... // must be known during
} // compilation
```

对于基于堆的分配，甚至也不合法：

```
int *data =
new int[dim1][dim2]; // error!
```

#### 实现二维数组

多维数组在 C++ 中和在其他任何语言中一样有用，因此找到一种为其提供不错支持的方法很重要。通常的方法是 C++ 中的标准做法：创建一个类来表示我们需要但语言本身缺失的对象。因此，我们可以为二维数组定义一个类模板：

```
template<class T>
class Array2D {
public:
    Array2D(int dim1, int dim2);
    ...
};
```

现在我们可以定义想要的数组了：

```
Array2D<int> data(10, 20); // fine
Array2D<float>* data =
    new Array2D<float>(10, 20); // fine
void processInput(int dim1, int dim2)
{
    Array2D<int> data(dim1, dim2); // fine
    ...
}
```

然而，使用这些数组对象并不那么简单直接。为了遵循 C 和 C++ 的宏大语法传统，我们希望能够使用方括号来为数组建立索引，

```
cout << data[3][6];
```

但是，我们该如何在 Array2D 中声明索引运算符来实现这一点呢？

我们的第一反应可能是声明 operator[][] 函数，像这样：

```
template<class T>
class Array2D {
public:
// declarations that won't compile
T& operator[][](int index1, int index2);
const T& operator[][](int index1, int index2) const;
...
};
```

然而，我们很快就会学会克制这种冲动，因为根本不存在 operator[][] 这一说，也别指望编译器会忘记这一点。（有关运算符的完整列表，包括可重载和不可重载的运算符，请参见第 7 条。）我们不得不采取其他方法。

如果你能忍受这种语法，可以效仿许多使用圆括号为数组建立索引的编程语言。要使用圆括号，只需重载 operator()：

```
template<class T>
class Array2D {
public:
// declarations that will compile
T& operator()(int index1, int index2);
const T& operator()(int index1, int index2) const;
...
};
```

客户端随后这样使用数组：
cout << data(3, 6);

这很容易实现，也很容易推广到任意多个维度。缺点是你的 Array2D 对象不再看起来像内置数组了。事实上，上述对 data 中元素 (3, 6) 的访问，表面上看就像一个函数调用。

如果你拒绝让你的数组看起来像 FORTRAN（那样），你可能会再次考虑使用方括号作为索引运算符的想法。虽然不存在 operator[][] 这一说，但编写看似使用它的代码仍然是合法的：

```
int data[10][20];
...
cout << data[3][6]; // fine
```

怎么回事？

事情是这样的：变量 `data` 根本不是真正的二维数组，而是一个包含 10 个元素的一维数组。这 10 个元素中的每一个本身都是一个包含 20 个元素的数组，因此表达式 `data[3][6]` 实际上意味着 `(data[3])[6]`，即 `data` 的第四个元素所代表的数组中的第七个元素。简而言之，第一次应用方括号得到的值是另一个数组，因此第二次应用方括号从该次级数组中获取一个元素。

我们可以通过重载 operator[] 来返回一个名为 Array1D 的新类的对象，从而在我们的 Array2D 类中玩同样的把戏。然后我们可以在 Array1D 中再次重载 operator[] 以返回原始二维数组中的一个元素：

```
template<class T>
class Array2D {
public:
    class Array1D {
    public:
        T& operator[](int index);
        const T& operator[](int index) const;
        ...
    };
    Array1D operator[](int index);
    const Array1D operator[](int index) const;
    ...
};
```

随后以下代码就合法了：

```
Array2D<float> data(10, 20);
...
cout << data[3][6]; // fine
```

在这里，`data[3]` 产生一个 Array1D 对象，而对该对象的 operator[] 调用会产生原始二维数组中位置 (3, 6) 处的 float 值。

Array2D 类的客户端无需了解 Array1D 类的存在。后者类的对象代表一维数组对象，在概念上，对于 Array2D 的客户端来说，这些对象并不存在。这样的客户端编程时，就像在使用真实、活生生、名副其实的二维数组一样。Array2D 的客户端无需关心那些对象必须（为了满足 C++ 的古怪特性）在语法上与其他一维数组的一维数组兼容。

每个 Array1D 对象代表一个一维数组，该数组在 Array2D 客户端使用的概念模型中不存在。代表其他对象的对象通常称为代理对象，产生代理对象的类通常称为代理类。在此示例中，Array1D 是一个代理类。其实例代表在概念上不存在的一维数组。（代理对象和类的术语远非通用；此类类的对象有时也被称为代用品。）

#### 通过 operator[] 区分读取与写入

使用代理来实现其实例表现得像多维数组的类是常见的做法，但代理类的灵活性远不止于此。例如，第 5 条展示了如何使用代理类来防止单参数构造函数被用于执行不需要的类型转换。然而，在代理类的各种用途中，最受推崇的是通过 operator[] 帮助区分读取与写入。

考虑一个支持 operator[] 的引用计数字符串类型。这种类型在第 29 条中已详细探讨。如果引用计数背后的概念已经从你脑中淡忘，那么现在熟悉该条中的材料会是个好主意。

支持 operator[] 的字符串类型允许客户端编写如下代码：

```
String s1, s2;        // a string-like class; the
                      // use of proxies keeps this
                      // class from conforming to
                      // the standard string
                      // interface
...
cout << s1[5];        // read s1
s2[5] = 'x';          // write s2
s1[3] = s2[8];        // write s1, read s2
```

请注意，operator[] 可以在两种不同的上下文中调用：读取字符或写入字符。读取称为右值用法；写入称为左值用法。（这些术语来自编译器领域，其中左值位于赋值语句的左侧，右值位于右侧。）一般来说，将对象用作左值意味着可能对其进行修改的方式使用它，而将对象用作右值意味着不能对其进行修改的方式使用它。

我们希望区分 operator[] 的左值和右值用法，因为特别是对于引用计数数据结构，读取的实现成本可能远低于写入。如第 29 条所讨论的——


坦率地说，对引用计数对象的写入可能涉及复制整个数据结构，但读取永远不需要超过简单返回一个值。不幸的是，在 `operator[]` 内部，无法确定函数被调用的上下文；在 `operator[]` 内部无法区分左值用法和右值用法。

“但等等，”你说，“我们不需要这样做。我们可以基于其 const 性重载 `operator[]`，这样就能区分读取和写入了。”换句话说，你建议我们这样解决问题：

```
class String {
public:
    const char& operator[](int index) const; // for reads
    char& operator[](int index); // for writes
    ...
};
```

唉，这行不通。编译器在 const 和非 const 成员函数之间做选择时，仅查看调用函数的 *对象* 是否为 const。不会考虑调用的上下文。因此：

```
String s1, s2;
...
cout << s1[5]; // calls non-const operator[],
             // because s1 isn't const
s2[5] = 'x'; // also calls non-const
             // operator[]: s2 isn't const
s1[3] = s2[8]; // both calls are to non-const
             // operator[], because both s1
             // and s2 are non-const objects
```

因此，重载 `operator[]` 无法区分读取和写入。

在第 29 条中，我们对此不尽如人意的现状无可奈何，并做出了保守假设：所有对 `operator[]` 的调用都是为了写入。这一次，我们不会这么轻易放弃。在 `operator[]` 内部区分左值和右值用法可能是不可能的，但我们仍然想要做到这一点。因此我们会找到一种方法。如果你允许自己受限于可能的事，生活还有什么乐趣？

我们的方法基于这样一个事实：虽然在 `operator[]` 内部可能无法判断 `operator[]` 是在左值还是右值上下文中被调用，但如果我们 *推迟* 左值与右值操作，直到看到 operator[] 的结果如何被使用，我们仍然可以区别对待读取和写入。我们只需要一种方法，在 operator[] 返回后再决定我们的对象是被读取还是被写入。（这是惰性求值的一个示例——参见第 17 条。）

代理类让我们能够争取所需的时间，因为我们可以修改 operator[]，使其返回字符串字符的代理，而不是字符串字符本身。然后我们可以等待，看看代理是如何被使用的。如果它被读取，我们可以事后将对 operator[] 的调用视为读取。如果它被写入，我们必须将对 operator[] 的调用视为写入。

我们稍后会看到这方面的代码，但首先，了解我们将使用的代理很重要。使用代理只有三件事可以做：

- 创建它，即指定它代表哪个字符串字符。
- 将其用作赋值的目标，在这种情况下，你实际上是在对它所代表的字符串字符进行赋值。以这种方式使用时，代理表示对调用了 operator[] 的字符串的左值用法。
- 以任何其他方式使用它。以这种方式使用时，代理表示对调用了 operator[] 的字符串的右值用法。

下面是使用代理类来区分 operator[] 左值和右值用法的引用计数 String 类的类定义：

```
class String { // reference-counted strings;
public: // see Item 29 for details
    class CharProxy { // proxies for string chars
    public:
        CharProxy(String& str, int index); // creation
        CharProxy& operator=(const CharProxy& rhs); // lvalue
        CharProxy& operator=(char c); // uses
        operator char() const; // rvalue
        // use
    private:
        String& theString; // string this proxy pertains to
        int charIndex; // char within that string
        // this proxy stands for
    };
    // continuation of String class
    const CharProxy
    operator[](int index) const; // for const Strings
    CharProxy operator[](int index); // for non-const Strings
    ...
    friend class CharProxy;
private:
    RCPtr<StringValue> value;
};
```

除了添加 CharProxy 类（我们将在下面检查）之外，这个 String 类与第 29 条中的最终 String 类的唯一区别在于，两个 operator[] 函数现在都返回 CharProxy 对象。然而，String 的客户端通常可以忽略这一点，并像往常一样编程，就好像 operator[] 函数返回字符（或对字符的引用——参见第 1 条）：

```
String s1, s2; // reference-counted strings
... // using proxies
cout << s1[5]; // still legal, still works
s2[5] = 'x'; // also legal, also works
s1[3] = s2[8]; // of course it's legal,
// of course it works
```

有趣的是，这并非在于它能工作。有趣的是它如何工作。

首先考虑这条语句：

```
cout << s1[5];
```

表达式 s1[5] 产生一个 CharProxy 对象。针对这种对象未定义输出运算符，因此你的编译器会费力寻找可以应用的隐式类型转换，以使对 operator<< 的调用成功（参见第 5 条）。它们找到了一个：CharProxy 类中声明的从 CharProxy 到 char 的隐式转换。它们会自动调用这个转换运算符，结果是由 CharProxy 表示的字符被打印出来。这代表了所有作为右值使用的 CharProxy 对象所发生的 CharProxy 到 char 的转换。

左值用法的处理方式不同。再看一下

```
s2[5] = 'x';
```

与之前一样，表达式 s2[5] 产生一个 CharProxy 对象，但这次该对象是赋值的目标。调用的是哪个赋值运算符？赋值的目标是一个 CharProxy，因此被调用的赋值运算符位于 CharProxy 类中。这一点至关重要，因为在 CharProxy 赋值运算符内部，我们知道被赋值的 CharProxy 对象正在作为左值使用。因此我们知道，代理所代表的字符串字符正在作为左值使用，我们必须采取必要的措施来实现该字符的左值访问。

同样，语句

```
s1[3] = s2[8];
```

调用两个 CharProxy 对象的赋值运算符，在该运算符内部，我们知道左边的对象正在作为左值使用，右边的对象正在作为右值使用。

“好吧，好吧，好吧，”你抱怨道，“给我看看。”好的。这是 String 的 operator[] 函数的代码：

```
const String::CharProxy String::operator[] (int index) const
{
    return CharProxy(const_cast<String&>(*this), index);
}

String::CharProxy String::operator[] (int index)
{
    return CharProxy(*this, index);
}
```

每个函数只是为请求的字符创建并返回一个代理。对字符本身不采取任何操作：我们推迟此类操作，直到知道访问是用于读取还是写入。

请注意，operator[] 的 const 版本返回一个 const 代理。因为 CharProxy::operator= 不是 const 成员函数，这样的代理不能用作赋值的目标。因此，从 operator[] 的 const 版本返回的代理，以及它所代表的字符，都不能用作左值。幸运的是，这正是我们希望 operator[] 的 const 版本具有的行为。

还要注意，在创建 const operator[] 返回的 CharProxy 对象时，对 *this 使用了 const_cast（参见第 2 条）。这是为了满足 CharProxy 构造函数的约束，该构造函数只接受非 const String。强制转换通常令人担忧，但在这种情况下，operator[] 返回的 CharProxy 对象本身是 const 的，因此没有风险会修改包含代理所引用字符的 String。

operator[] 函数返回的每个代理都会记住它所属的字符串，以及在该字符串中它所代表的字符的索引：

```
String::CharProxy::CharProxy(String& str, int index)
: theString(str), charIndex(index) {}
```

将代理转换为右值很简单——我们只需返回代理所代表字符的副本：

```
String::CharProxy::operator char() const
{
    return theString.value->data[charIndex];
}
```

如果你忘记了 String 对象、其 value 成员以及它指向的 data 成员之间的关系，可以翻到第 29 条来刷新记忆。因为该函数按值返回一个字符，而且 C++ 将这种按值返回的使用限制在右值上下文中，所以这个转换函数只能在合法的右值位置使用。

因此，我们转向 CharProxy 赋值运算符的实现，我们必须在此处理代理所代表的字符正在被用作赋值目标（即左值）的事实。我们可以按如下方式实现 CharProxy 的常规赋值运算符：

```
String::CharProxy&
String::CharProxy::operator=(const CharProxy& rhs)
{
    // if the string is sharing a value with other String objects,
    // break off a separate copy of the value for this string only
    if (theString.value->isShared()) {
        theString.value = new StringValue(theString.value->data);
    }
    // now make the assignment: assign the value of the char
    // represented by rhs to the char
    // represented by *this
    theString.value->data[charIndex] = rhs.theString.value->data[rhs.charIndex];
    return *this;
}
```

如果你将此与第 29 条第 207 页中非 const String::operator[] 的实现进行比较，你会发现它们惊人地相似。这是可以预料的。在第 29 条中，我们悲观地假设所有对非 const operator[] 的调用都是写入，因此我们将其视为写入。在这里，我们将实现写入的代码移到了 CharProxy 的赋值运算符中，这样当非 const operator[] 仅在右值上下文中使用时，我们就可以避免为写入付出代价。顺便说一句，请注意，此函数需要访问 String 的私有数据成员 value。这就是为什么


CharProxy 在 String 的早期类定义中被声明为友元。

第二个 CharProxy 赋值运算符几乎相同：

```cpp
String::CharProxy& String::CharProxy::operator=(char c)
{
  if (theString.value->isShared()) {
    theString.value = new StringValue(theString.value->data);
  }
  theString.value->data[charIndex] = c;
  return *this;
}
```

作为一名经验丰富的软件工程师，你当然会将这两个赋值运算符中存在的代码重复部分封装到一个私有的 CharProxy 成员函数中，两者都会调用它。你可真是个模块化的高手呢？

#### 局限性

使用代理类是区分 operator[] 的左值和右值用法的一种不错方式，但该技术并非没有缺点。我们希望代理对象能够无缝替代它们所代表的对象，但这一理想很难实现。这是因为对象不仅在赋值中用作左值，在其他上下文中也会用作左值，而在此类上下文中使用代理通常会产生与使用真实对象不同的行为。

再次考虑来自条款 29 的代码片段，它促使我们决定为每个 StringValue 对象添加一个共享性标志。如果 String::operator[] 返回 CharProxy 而不是 char&，那段代码将不再编译：

```cpp
String s1 = "Hello";
char *p = &s1[1]; // error!
```

表达式 s1[1] 返回一个 CharProxy，因此等号右侧表达式的类型是 CharProxy*。不存在从 CharProxy* 到 char* 的转换，因此 p 的初始化无法编译。一般来说，对代理取地址得到的指针类型与对真实对象取地址得到的不同。

为消除这一困难，你需要为 CharProxy 类重载取地址运算符：

```cpp
class String {
public:
    class CharProxy {
    public:
        ...
        char * operator&();
        const char * operator&() const;
        ...
    };
};
...
```

这些函数很容易实现。const 版本只需返回代理所代表字符的 const 版本的指针：

```cpp
const char * String::CharProxy::operator&() const
{
    return &(theString.value->data[charIndex]);
}
```

非 const 版本稍微复杂一些，因为它返回一个指向可能被修改的字符的指针。这与条款 29 中 String::operator[] 非 const 版本的行为类似，实现也同样类似：

```cpp
char & String::CharProxy::operator&()
{
    // make sure the character to which this function returns
    // a pointer isn't shared by any other String objects
    if (theString.value->isShared()) {
        theString.value = new StringValue(*theString.value->data);
    }

    // we don't know how long the pointer this function
    // returns will be kept by clients, so the StringValue
    // object can never be shared
    theString.value->markUnshareable();
    return &(theString.value->data[charIndex]);
}
```

这段代码的大部分内容与其他 CharProxy 成员函数共有，所以我知道你会将其封装到一个所有函数都会调用的私有成员函数中。

字符与代表它们的 CharProxy 之间的第二个区别变得明显，如果我们有一个用于引用计数数组的模板，该模板使用代理类来区分 operator[] 的左值和右值调用：

```cpp
template<class T>
class Array {
    // reference-counted array
    // using proxies
public:
    class Proxy {
    public:
        Proxy(Array<T>& array, int index);
        Proxy& operator=(const T& rhs);
        operator T() const;
        ...
    };
    const Proxy operator[](int index) const;
    Proxy operator[](int index);
    ...
};
```

考虑这些数组可能的用法：

```cpp
Array<int> intArray;
...
intArray[5] = 22;       // fine
intArray[5] += 5;       // error!
++intArray[5];          // error!
```

如预期，将 operator[] 用作简单赋值的目标会成功，但将 operator[] 用于 operator+= 或 operator++ 调用的左侧会失败。这是因为 operator[] 返回一个代理，而 Proxy 对象没有 operator+ 或 operator++。对于其他需要左值的运算符（包括 operator*=、operator<<=、operator-= 等）也存在类似情况。如果你希望这些运算符与返回代理的 operator[] 函数配合使用，就必须为 Array<T>::Proxy 类定义每个这样的函数。这工作量很大，你可能也不想做。不幸的是，要么做这项工作，要么就没有。没办法。

一个相关的问题是通过代理对真实对象调用成员函数。坦白说，你做不到。例如，假设我们想处理有理数的引用计数数组。我们可以定义一个 Rational 类，然后使用刚才看到的 Array 模板：

```cpp
class Rational {
public:
    Rational(int numerator = 0, int denominator = 1);
    int numerator() const;
    int denominator() const;
    ...
};
Array<Rational> array;
```

我们本期望能这样使用这类数组，但可惜，我们会失望：

```cpp
cout << array[4].numerator();   // error!
int denom = array[22].denominator(); // error!
```

到现在这个困难已经可以预料到：operator[] 返回一个有理数的代理，而不是实际的 Rational 对象。但 numerator 和 denominator 成员函数只存在于 Rational 对象上，而不存在于它们的代理上。因此编译器会报错。要让代理表现得像它们所代表的对象，你必须重载每个适用于真实对象的函数，使其也适用于代理。

代理无法替代真实对象的另一种情况是，当它们被传递给接受非 const 对象引用的函数时：

```cpp
void swap(char& a, char& b);   // swaps the value of a and b
String s = "C++";              // oops, should be "C++"
swap(s[0], s[1]);              // this should fix the
                               // problem, but it won't
                               // compile
```

String::operator[] 返回一个 CharProxy，但 swap 要求其参数为 char 类型。CharProxy 可以隐式转换为 char，但不存在转换为 char& 的转换函数。此外，它可能转换得到的 char 无法绑定到 swap 的 char& 参数，因为那个 char 是一个临时对象（它是 operator char 的返回值），而且，如条款 19 所解释，拒绝将临时对象绑定到非 const 引用参数是有充分理由的。

代理无法无缝替代真实对象的最后一种方式与隐式类型转换有关。当代理对象被隐式转换为它所代表的真实对象时，会调用用户定义的转换函数。例如，CharProxy 可以通过调用 operator char 转换为它所代表的 char。如条款 5 所解释，编译器在将调用点的参数转换为相应函数参数所需类型时，只能使用一个用户定义的转换函数。因此，传递真实对象时成功的函数调用，传递代理时可能会失败。例如，假设我们有一个 TVStation 类和一个 watchTV 函数：

```cpp
class TVStation {
public:
    TVStation(int channel);
    ...
};
```

```cpp
void watchTV(const TVStation& station, float hoursToWatch);
```

得益于从 int 到 TVStation 的隐式类型转换（参见条款 5），我们可以这样做：

```cpp
watchTV(10, 2.5); // watch channel 10 for 2.5 hours
```

然而，使用使用代理类来区分 operator[] 左值和右值调用的引用计数数组模板时，我们无法这样做：

```cpp
Array<int> intArray;
intArray[4] = 10;
watchTV(intArray[4], 2.5); // error! no conversion from Proxy<int> to TVStation
```

考虑到隐式类型转换带来的问题，对此不必过于懊恼。事实上，TVStation 类的更好设计会将其构造函数声明为 explicit，在这种情况下，即使是第一次调用 watchTV 也无法编译。关于隐式类型转换的所有细节以及 explicit 如何影响它们，请参见条款 5。

#### 评估

代理类允许你实现某些否则难以或无法实现的行为。多维数组是一个例子，左值/右值区分是第二个，抑制隐式转换（参见条款 5）是第三个。

与此同时，代理类也有缺点。作为函数返回值，代理对象是临时对象（参见条款 19），因此必须创建和销毁。这并非免费，尽管通过区分写操作和读操作的能力可能会收回成本。代理类的存在本身就增加了使用它们的软件系统的复杂性，因为额外的类会使设计、实现、理解和维护变得更加困难，而不是更容易。

最后，从使用真实对象的类转向使用代理的类通常会改变类的语义，因为代理对象通常表现出与它们所代表的真实对象略有不同的行为。有时这使得代理在设计系统时是不好的选择，但在许多情况下，客户端几乎不需要那些会让代理存在变得明显的操作。例如，很少有客户端会想要取地址



本条目前面提到的二维数组示例中的一个 `Array1D` 对象，而且将一个 `ArraySize` 对象（参见第 5 条）传递给期望不同类型的函数的可能性并不大。在许多情况下，代理对象可以完全可以接受地充当真实对象。当可以这样做时，往往别无他法。

### 第 31 条：针对多个对象使函数成为虚函数

有时，借用贾奎琳·苏珊的一句话，一次是不够的。例如，假设你正在争取华盛顿州雷德蒙德那家著名软件公司的某个高知名度、高声望、高薪水的编程工作——我当然指的是任天堂。为了引起任天堂管理层的注意，你可能决定编写一款视频游戏。这样的游戏可能发生在外太空，涉及飞船、空间站和小行星。

当飞船、空间站和小行星在你的人造世界中飞驰时，它们自然面临相互碰撞的风险。让我们假设此类碰撞的规则如下：

- 如果飞船和空间站以低速碰撞，飞船会与空间站对接。否则，飞船和空间站将遭受与碰撞速度成比例的损坏。
- 如果飞船与飞船或空间站与空间站碰撞，碰撞的双方都将遭受与撞击速度成比例的损坏。
- 如果小行星与飞船或空间站碰撞，小行星会被摧毁。如果是大小行星，飞船或空间站会被摧毁。
- 如果小行星与另一个小行星碰撞，两者都会破碎成碎片，并向四面八方散射小小的小行星碎片。

这听起来可能是一款乏味的游戏，但它足以满足我们在这里的目的，即考虑如何构建处理对象之间碰撞的 C++ 代码。

我们首先注意到，飞船、空间站和小行星共享一些共同特征。至少，它们都在运动，因此都有一个描述运动的速度。鉴于这种共性，定义一个它们都继承的基类是很自然的。在实践中，这样的类几乎总是抽象基类，如果你注意我在第 33 条中给出的警告，基类始终是抽象的。因此，层次结构可能如下所示：

![](img/cf6caacae3d358edd9446ba5c4af14fa_245_0.png)

```
class GameObject { ... };
class SpaceShip: public GameObject { ... };
class SpaceStation: public GameObject { ... };
class Asteroid: public GameObject { ... };
```

现在，假设你深陷于程序的内部，编写检查和处理对象碰撞的代码。你可能会想出一个如下所示的函数：

```
void checkForCollision(GameObject& object1,
                       GameObject& object2)
{
    if (theyJustCollided(object1, object2)) {
        processCollided(object1, object2);
    } else {
        ...
    }
}
```

编程挑战就在这里变得明显。当你调用 processCollision 时，你知道 object1 和 object2 刚刚发生了碰撞，并且你知道碰撞中发生的事情取决于 object1 到底是什么和 object2 到底是什么，但你不知道它们到底是什么类型的对象；你所知道的只是它们都是 GameObjects。如果碰撞处理仅取决于 object1 的动态类型，你可以在 GameObject 中将 processCollision 声明为虚函数并调用 object1.processCollision(object2)。如果碰撞细节仅取决于 object2 的动态类型，你也可以对 object2 做同样的事情。然而，碰撞中发生的事情取决于两者的动态类型。你看，仅对一个对象虚拟的函数调用是不够的。

你需要的是一种行为在某种意义上对多个对象的类型都是虚拟的函数。C++ 不提供这样的函数。尽管如此，你仍然必须实现上述要求的行为。那么，问题就在于你将如何实现它。

一种可能性是放弃使用 C++ 并选择另一种编程语言。例如，你可以转向 CLOS，即 Common Lisp 对象系统。CLOS 支持你所能想象的最通用的面向对象函数调用机制之一：多方法。多方法是一种可以对任意多个参数都为虚拟的函数，而 CLOS 更进一步，让你对重载多方法的调用如何解析拥有相当大的控制权。

然而，让我们假设你必须在 C++ 中实现你的游戏——你必须想出一种实现通常称为双重分派（double-dispatching）的方法。（这个名称来自面向对象编程社区，在那里 C++ 程序员所知的虚函数调用被称为“消息分派”。对两个参数都为虚拟的调用是通过“双重分派”实现的。）这种推广——对多个参数都表现为虚拟的函数——称为多分派（multiple dispatch）。你可以考虑几种方法。没有一种是没有缺点的，但这不应该让你惊讶。C++ 不提供对双重分派的直接支持，因此你必须自己完成编译器在实现虚函数时所做的工作（参见第 24 条）。如果这很容易做到，我们可能都会亲自去做，并简单地使用 C 语言编程。但事实并非如此，所以系好安全带，这将是一段颠簸的旅程。

#### 使用虚函数和 RTTI

虚函数实现单分派：这只是我们需要的一半；编译器为我们处理虚函数，因此我们首先在 GameObject 中声明一个虚函数 collide。该函数以通常的方式在派生类中被重写：

```
class GameObject {
public:
    virtual void collide(GameObject& otherObject) = 0;
    ...
};

class SpaceShip: public GameObject {
public:
    virtual void collide(GameObject& otherObject);
    ...
};
```

这里我只展示了派生类 SpaceShip，但 SpaceStation 和 Asteroid 的处理方式完全相同。

双重分派最常见的方法将我们带回到通过 if-then-else 链模拟虚函数的无情世界。在这个严酷的世界里，我们首先发现 otherObject 的真实类型，然后将其与所有可能性进行测试：

```
// if we collide with an object of unknown type, we
// throw an exception of this type:
class CollisionWithUnknownObject {
  public:
    CollisionWithUnknownObject(GameObject& whatWeHit);
    ...
};
```

```
void SpaceShip::collide(GameObject& otherObject)
{
  const type_info& objectType = typeid(otherObject);
  if (objectType == typeid(SpaceShip)) {
    SpaceShip& ss = static_cast<SpaceShip&>(otherObject);
    process a SpaceShip-SpaceShip collision;
  }
  else if (objectType == typeid(SpaceStation)) {
    SpaceStation& ss = static_cast<SpaceStation&>(otherObject);
    process a SpaceShip-SpaceStation collision;
  }
  else if (objectType == typeid(Asteroid)) {
    Asteroid& a = static_cast<Asteroid&>(otherObject);
    process a SpaceShip-Asteroid collision;
  }
  else {
    throw CollisionWithUnknownObject(otherObject);
  }
}
```

请注意，我们只需要确定参与碰撞的对象中一个对象的类型。另一个对象是 *this*，其类型由虚函数机制确定。我们在 SpaceShip 成员函数内部，因此 *this* 必须是一个 SpaceShip 对象。因此，我们只需要弄清楚 otherObject 的真实类型。

这段代码并没有什么复杂的。它易于编写。它甚至易于使其工作。这就是 RTTI 令人担忧的原因之一：它看起来无害。这段代码中的真正危险仅由最后的 else 子句和在那里抛出的异常触发。

我们基本上已经向封装说声*再见*了，因为每个 `collide` 函数都必须了解它的每个兄弟类，即那些从 `GameObject` 继承的类。特别是，如果向游戏中添加了一种新类型的对象——一个新类——我们必须更新程序中可能遇到新对象类型的每个基于 RTTI 的 `if`-then-else 链。如果我们漏掉哪怕一个，程序就会有一个错误，而且这个错误不会*明显*。此外，编译器无法帮助我们检测这种疏忽，因为它们不知道我们在做什么。

这种基于类型的编程在 C 语言中有着悠久的历史，我们所知道的一点是，它产生的程序基本上是不可维护的。对这类程序的增强最终变得不可思议。这就是最初发明虚函数的主要原因：将生成和维护基于类型的函数调用的负担从程序员转移到编译器。当我们使用 RTTI 来实现双重分派时，我们正在重回糟糕的旧时光。

糟糕的旧时光的技术在 C 语言中导致了错误，在 C++ 中也会导致错误。出于对我们人类脆弱性的认识，我们在 `collide` 函数中包含了一个最终的 `else` 子句，如果我们撞到一个未知的对象，控制流就会到达那里。从原则上讲，这种情况是不可能的，但当我们决定使用 RTTI 时，我们的原则去哪里了？处理此类未预料的交互有多种方法，但没有一种非常令人满意。在这种情况下，我们选择抛出一个异常，但不清楚我们的调用者能否比我们更好地处理错误，因为我们刚刚遇到了一个我们不知道存在的东西。

#### 仅使用虚函数

有一种方法可以最大限度地降低使用 RTTI 方法实现双重分派所固有的风险，但在研究这一点之前，先看看如何仅使用虚函数来解决这个问题会很方便。该策略与 RTTI 方法具有相同的基本结构。`collide` 函数在 `GameObject` 中被声明为虚函数，并在每个派生类中被重新定义。此外，`collide` 在每个类中被重载，层次结构中的每个派生类对应一个重载：

```
class SpaceShip;
class SpaceStation;
class Asteroid;    // forward declarations
```





```
class GameObject {
public:
    virtual void collide(GameObject& otherObject) = 0;
    virtual void collide(SpaceShip& otherObject) = 0;
    virtual void collide(SpaceStation& otherObject) = 0;
    virtual void collide(Asteroid& otherObject) = 0;
    ...
};
```

```
class SpaceShip: public GameObject {
public:
    virtual void collide(GameObject& otherObject);
    virtual void collide(SpaceShip& otherObject);
    virtual void collide(SpaceStation& otherObject);
    virtual void collide(Asteroid& otherObject);
    ...
};
```

基本思路是将双重分派实现为两次单分派，即两次独立的虚函数调用：第一次确定第一个对象的动态类型，第二次确定第二个对象的动态类型。与之前一样，第一次虚函数调用是针对接受 GameObject& 参数的 collide 函数。该函数的实现现在变得出奇简单：

```
void SpaceShip::collide(GameObject& otherObject)
{
    otherObject.collide(*this);
}
```

乍一看，这似乎只不过是一次参数顺序颠倒的 collide 递归调用，即 otherObject 成为调用成员函数的对象，*this 成为函数的参数。不过请再仔细看一下，因为这并不是递归调用。如你所知，编译器根据传递给函数的参数的静态类型来确定调用哪个函数。在此情况下，可能会调用四个不同的 collide 函数，但所选取的函数取决于 *this 的静态类型。那个静态类型是什么？由于身处类 SpaceShip 的成员函数内部，*this 必须是 SpaceShip 类型。因此，调用的是接受 SpaceShip& 的 collide 函数，而不是接受 GameObject& 的 collide 函数。

所有 collide 函数都是虚函数，因此 SpaceShip::collide 内部的调用会解析为与 otherObject 实际类型对应的 collide 实现。在那个 collide 实现内部，两个对象的实际类型都已知，因为左侧对象是 *this（因此其类型是实现该成员函数的类），而右侧对象的实际类型是 SpaceShip，与参数的声明类型相同。

当你看到 SpaceShip 中其他 collide 函数的实现时，这一切可能会更加清晰：

```
void SpaceShip::collide(SpaceShip& otherObject)
{
    process a SpaceShip-SpaceShip collision;
}

void SpaceShip::collide(SpaceStation& otherObject)
{
    process a SpaceShip-SpaceStation collision;
}

void SpaceShip::collide(Asteroid& otherObject)
{
    process a SpaceShip-Asteroid collision;
}
```

如你所见，这里没有乱七八糟，没有麻烦，没有 RTTI，也不需要为意外的对象类型抛出异常。不可能出现意外的对象类型——这正是使用虚函数的整个要点。事实上，要不是因为它的致命缺陷，这将是解决双重分派问题的完美方案。

这个缺陷与我们之前看到的 RTTI 方法相同：每个类都必须了解其兄弟类。随着新类的添加，代码必须更新。然而，在这种情况下，代码更新的方式有所不同。诚然，没有 if-then-else 需要修改，但有一件事情通常更糟糕：每个类定义都必须修改以包含一个新的虚函数。例如，如果你决定向游戏中添加一个新类 Satellite（继承自 GameObject），你就必须在程序中的每个现有类中添加一个新的 collide 函数。

修改现有类通常是你无法做到的事情。如果你不是亲自编写整个视频游戏，而是从一个包含视频游戏应用程序框架的现成类库开始，你可能没有 GameObject 类或其派生框架类的写入权限。在这种情况下，添加新成员函数（无论是虚函数还是其他）都不是一种选择。或者，你可能可以物理访问需要修改的类，但可能无法实际访问。例如，假设你受雇于 Nintendo，负责开发使用包含 GameObject 和其他有用类的库的程序。当然，你不会是唯一使用该库的人，Nintendo 可能也不太乐意每次你决定向程序中添加新对象类型时都重新编译所有使用该库的应用程序。在实践中，广泛使用的库很少被修改，因为重新编译所有使用这些库的代码的成本太高。

简而言之，如果你需要在程序中实现双重分派，最好的办法是修改设计以消除这一需求。如果做不到，虚函数方法比 RTTI 策略更安全，但它会将系统的可扩展性限制在你编辑头文件的能力范围内。另一方面，RTTI 方法不需要重新编译，但如果按上述方式实现，通常会导致不可维护的软件。你花钱，你冒险。

#### 模拟虚函数表

有一种方法可以提高这些机会。你可能还记得，根据条款 24，编译器通常通过创建函数指针数组（vtbl）来实现虚函数，并在调用虚函数时对该数组进行索引。使用 vtbl 消除了编译器执行类似 if-then-else 链计算的需要，并允许编译器在所有虚函数调用点生成相同的代码：确定正确的 vtbl 索引，然后调用 vtbl 中该位置指向的函数。

没有理由你不能自己这样做。如果你这样做，你不仅会使基于 RTTI 的代码更高效（对数组进行索引并跟随函数指针几乎总是比运行一系列 if-then-else 测试更高效，而且生成的代码也更少），你还将 RTTI 的使用隔离到单一位置：即初始化函数指针数组的地方。我应该提到，温顺的人可能会继承大地，但内心温顺的人在阅读接下来的内容之前最好先深呼吸几次。

```
class GameObject {
public:
    virtual void collide(GameObject& otherObject) = 0;
    ...
};

class SpaceShip: public GameObject {
public:
    virtual void collide(GameObject& otherObject);
    virtual void hitSpaceShip(SpaceShip& otherObject);
    virtual void hitSpaceStation(SpaceStation& otherObject);
    virtual void hitAsteroid(Asteroid& otherObject);
    ...
};
```

```
void SpaceShip::hitSpaceShip(SpaceShip& otherObject)
{
   process a SpaceShip-SpaceShip collision;
}
void SpaceShip::hitSpaceStation(SpaceStation& otherObject)
{
   process a SpaceShip-SpaceStation collision;
}
void SpaceShip::hitAsteroid(Asteroid& otherObject)
{
   process a SpaceShip-Asteroid collision;
}
```

与我们最初使用的基于 RTTI 的层次结构一样，GameObject 类只包含一个用于处理碰撞的函数，即执行两次必要分派中第一次分派的函数。与我们后来看到的基于虚函数的层次结构一样，每种交互都封装在单独的函数中，不过在此情况下，这些函数使用不同的名称，而不是共享 collide 名称。放弃重载是有原因的，我们很快就会看到。暂时请注意，上述设计包含了我们所需的一切，除了 SpaceShip::collide 的实现：各种 hit 函数将在那里被调用。与之前一样，一旦我们成功实现 SpaceShip 类，SpaceStation 和 Asteroid 类也将随之实现。

在 SpaceShip::collide 内部，我们需要一种方法，将参数 otherObject 的动态类型映射到指向适当碰撞处理函数的成员函数指针。一种简单的方法是创建一个关联数组，给定类名，返回适当的成员函数指针。可以直接使用这样的关联数组来实现 collide，但如果我们添加一个中间函数 lookup，它接受一个 GameObject 并返回适当的成员函数指针，那么理解正在发生的事情会容易一些。也就是说，你向 lookup 传递一个 GameObject，它会返回一个指向成员函数的指针，当你与该 GameObject 类型的对象发生碰撞时应调用该函数。

以下是 lookup 的声明：

```
class SpaceShip: public GameObject {
private:
   typedef void (SpaceShip::*HitFunctionPtr)(GameObject&);
   static HitFunctionPtr lookup(const GameObject& whatWeHit);
};
...
```





#### 实现多重分派

函数指针的语法从来都不太好看，而成员函数指针则更糟糕，因此我们将 HitFunctionPtr 定义为指向 SpaceShip 成员函数的简写，该函数接受 GameObject& 且不返回任何内容。

有了 lookup 之后，collide 的实现就变得轻而易举：

```cpp
void SpaceShip::collide(GameObject& otherObject)
{
    HitFunctionPtr hfp =
    lookup(otherObject); // find the function to call
    if (hfp) // if a function was found
    (this->*hfp)(otherObject); // call it
    else
    throw CollisionWithUnknownObject(otherObject);
}
```

只要我们保持关联数组的内容与 GameObject 下的类层次结构同步，lookup 就一定能为我们传给它的对象找到有效的函数指针。然而，人非圣贤，即使是最精心打造的软件系统中也可能会出现错误。这就是为什么我们仍然要检查 lookup 是否返回了有效指针，也是为什么如果不可能的情况发生且 lookup 失败，我们仍然会抛出异常。

现在剩下的就是 lookup 的实现。给定一个从对象类型映射到成员函数指针的关联数组，查找本身很简单，但创建、初始化和销毁关联数组本身是一个有趣的问题。

这样的数组应该在使用前创建和初始化，并在不再需要时销毁。我们可以使用 new 和 delete 手动创建和销毁数组，但这容易出错：我们如何保证数组在初始化之前不会被使用？更好的解决方案是让编译器自动化这个过程，我们可以通过在 lookup 中将关联数组设为 static 来实现。这样，它将在第一次调用 lookup 时创建和初始化，并在 main 退出后的某个时间自动销毁。

此外，我们可以使用标准模板库（参见第 35 条）中的 map 模板作为关联数组，因为 map 就是这样的东西：

```cpp
class SpaceShip: public GameObject {
private:
    typedef void (SpaceShip::*HitFunctionPtr)(GameObject&);
    typedef map<string, HitFunctionPtr> HitMap;
    ...
};
SpaceShip::HitFunctionPtr
SpaceShip::lookup(const GameObject& whatWeHit)
{
    static HitMap collisionMap;
    ...
}
```

在这里，collisionMap 是我们的关联数组。它将类名（作为字符串对象）映射到 SpaceShip 成员函数指针。由于 map<string, HitFunctionPtr> 相当拗口，我们使用 typedef 来使其更易于接受。（为了好玩，尝试在不使用 HitMap 和 HitFunctionPtr typedef 的情况下编写 collisionMap 的声明。大多数人可能只想这样做一次。）

有了 collisionMap，lookup 的实现就有些反高潮了。这是因为查找某物是 map 类直接支持的操作，而我们可以始终（可移植地）在 typedef 调用的结果上调用的唯一成员函数是 name（可预测地，它会产生对象动态类型的名称）。因此，要实现 lookup，我们只需在 collisionMap 中查找与 lookup 参数的动态类型对应的条目即可。

lookup 的代码很简单，但如果你不熟悉标准模板库（再次参见第 35 条），可能看起来并非如此。别担心。函数中的注释解释了正在发生的事情。

```cpp
SpaceShip::HitFunctionPtr
SpaceShip::lookup(const GameObject& whatWeHit)
{
    static HitMap collisionMap; // we'll see how to
                                // initialize this below

    // look up the collision-processing function for the type
    // of whatWeHit. The value returned is a pointer-like
    // object called an "iterator" (see Item 35).
    HitMap::iterator mapEntry =
        collisionMap.find(typeid(whatWeHit).name());

    // mapEntry == collisionMap.end() if the lookup failed;
    // this is standard behavior. Again, see Item 35.
    if (mapEntry == collisionMap.end()) return 0;

    // If we get here, the search succeeded. mapEntry
    // points to a complete map entry, which is a
    // (string, HitFunctionPtr) pair. We want only the
    // second part of the pair, so that's what we return.
    return (*mapEntry).second;
}
```

函数中的最后一条语句返回 `(*mapEntry).second` 而不是更常规的 `mapEntry->second`，以满足 STL 的各种特性。详情请参见第 96 页。

† 事实证明，情况并非如此可预测。C++ 标准没有指定 type_info::name 的返回值，不同的实现表现确实不同。更可取的设计是使用包装 type_info 对象的容器友好类，例如 Andrei Alexandrescu 的 TypeInfo 类，该类在他的《Modern C++ Design》（Addison Wesley, 2001）第 2.8 节中有所描述。

#### 初始化模拟虚函数表

这引出了 collisionMap 的初始化问题。我们希望能这样写：

```cpp
// An incorrect implementation
SpaceShip::HitFunctionPtr
SpaceShip::lookup(const GameObject& whatWeHit)
{
    static HitMap collisionMap;
    collisionMap["SpaceShip"] = &hitSpaceShip;
    collisionMap["SpaceStation"] = &hitSpaceStation;
    collisionMap["Asteroid"] = &hitAsteroid;
    ...
}
```

但这会在每次调用 lookup 时将成员函数指针插入 collisionMap，这毫无必要地低效。此外，这无法编译，但那是一个我们稍后将解决的次要问题。

我们现在需要的是一种方法，只在创建 collisionMap 时将成员函数指针放入其中一次。这很容易实现；我们只需编写一个名为 initializeCollisionMap 的私有静态成员函数来创建和初始化我们的映射，然后用 initializeCollisionMap 的返回值初始化 collisionMap：

```cpp
class SpaceShip: public GameObject {
    private:
    static HitMap initializeCollisionMap();
    ...
};
SpaceShip::HitFunctionPtr
SpaceShip::lookup(const GameObject& whatWeHit)
{
    static HitMap collisionMap = initializeCollisionMap();
    ...
}
```

但这意味着我们可能需要支付将 initializeCollisionMap 返回的映射对象复制到 collisionMap 的代价（参见第 19 条和第 20 条）。我们宁愿不这样做。如果 initializeCollisionMap 返回一个指针，我们就不必支付这个代价，但那时我们就必须担心确保指针指向的映射对象在适当的时间被销毁。

幸运的是，我们可以两全其美。我们可以将 collisionMap 转换为一个智能指针（参见第 28 条），当指针本身被销毁时，它会自动删除所指向的内容。事实上，标准 C++ 库包含一个名为 auto_ptr 的模板，专门用于此类智能指针（参见第 9 条）。通过在 lookup 中将 collisionMap 设为静态 auto_ptr，我们可以让 initializeCollisionMap 返回指向已初始化映射对象的指针，而永远不必担心资源泄漏：collisionMap 指向的映射将在 collisionMap 被销毁时自动销毁。因此：

```cpp
class SpaceShip: public GameObject {
  private:
    static HitMap * initializeCollisionMap();
    ...
};
```

```cpp
SpaceShip::HitFunctionPtr
SpaceShip::lookup(const GameObject& whatWeHit)
{
  static auto_ptr<HitMap>
    collisionMap(initializeCollisionMap());
  ...
}
```

实现 initializeCollisionMap 最清晰的方法似乎是这样的，

```cpp
SpaceShip::HitMap * SpaceShip::initializeCollisionMap()
{
  HitMap *phm = new HitMap;
  (*phm)["SpaceShip"] = &hitSpaceShip;
  (*phm)["SpaceStation"] = &hitSpaceStation;
  (*phm)["Asteroid"] = &hitAsteroid;
  return phm;
}
```

但如前所述，这无法编译。这是因为 HitMap 被声明为持有所有接受相同参数类型（即 GameObject）的成员函数指针。但 hitSpaceShip 接受 SpaceShip，hitSpaceStation 接受 SpaceStation，hitAsteroid 接受 Asteroid。尽管 SpaceShip、SpaceStation 和 Asteroid 都可以隐式转换为 GameObject，但对于接受这些参数类型的函数指针，不存在这样的转换。

为了安抚你的编译器，你可能会想使用 reinterpret_cast（参见第 2 条），在转换函数指针类型时，这通常是首选的强制转换：

```cpp
// A bad idea...
SpaceShip::HitMap * SpaceShip::initializeCollisionMap()
{
  HitMap *phm = new HitMap;
  (*phm)["SpaceShip"] =
    reinterpret_cast<HitFunctionPtr>(&hitSpaceShip);
  (*phm)["SpaceStation"] =
    reinterpret_cast<HitFunctionPtr>(&hitSpaceStation);
  (*phm)["Asteroid"] =
    reinterpret_cast<HitFunctionPtr>(&hitAsteroid);
  return phm;
}
```

这可以编译，但这是个坏主意。这涉及到你永远不应该做的事情：对编译器撒谎。告诉它们 hitSpaceShip、hitSpaceStation 和 hitAsteroid 是期望 GameObject 参数的函数，这根本不真实。hitSpaceShip 期望 SpaceShip，hitSpaceStation 期望 SpaceStation，hitAsteroid 期望 Asteroid。强制转换说的不是这样。强制转换在撒谎。

这里涉及的不仅仅是道德问题。编译器不喜欢被撒谎，当它们发现被欺骗时，往往会找到报复的方式。在这种情况下，它们可能会通过为你通过 *phm 调用的函数生成糟糕的代码来报复你，特别是在 GameObject 的派生类使用多重继承或具有虚基类的情况下。换句话说，如果 SpaceStation、SpaceShip 或 Asteroid 有其他基类（除了 GameObject），你可能会发现你在 collide 中对碰撞处理函数的调用行为非常糟糕。





再次考虑 A-B-C-D 继承层次结构以及 Item 24 中描述的 D 对象的可能对象布局：

![](img/cf6caacae3d358edd9446ba5c4af14fa_258_0.png)

| 成员 |
| --- |
| B 数据成员 |
| vptr |
| 指向虚基类的指针 |
| C 数据成员 |
| vptr |
| 指向虚基类的指针 |
| D 数据成员 |
| A 数据成员 |
| vptr |

D 对象中的四个类部分各自拥有不同的地址。这一点很重要（因为尽管指针和引用的行为不同（参见 Item 1），但编译器通常在生成的代码中使用指针来实现引用。因此，按引用传递通常通过传递对象指针来实现。当带有多个基类的对象（例如 D 对象）按引用传递时，编译器传递正确地址至关重要——即被调用函数中参数的声明类型所对应的地址。

但是，如果你欺骗了编译器，告诉它你的函数期望一个 GameObject，而实际上它期望的是 SpaceShip 或 SpaceStation 呢？那么在调用函数时，它们会传递错误的地址，导致的运行时后果可能非常严重。此外，要确定问题的原因也会非常困难。不鼓励强制类型转换有充分的理由。这就是其中之一。

好吧，所以强制类型转换行不通。没问题。但是 HitMap 愿意包含的函数指针与 hitSpaceShip、hitSpaceStation 和 hitAsteroid 函数的指针之间的类型不匹配仍然存在。解决冲突只有一种方法：更改函数的类型，使它们都接受 GameObject 参数：

```cpp
class GameObject {
public:
    // this is unchanged
    virtual void collide(GameObject& otherObject) = 0;
    ...
};
```

```cpp
class SpaceShip: public GameObject {
public:
virtual void collide(GameObject& otherObject);
// these functions now all take a GameObject parameter
virtual void hitSpaceShip(GameObject& spaceShip);
virtual void hitSpaceStation(GameObject& spaceStation);
virtual void hitAsteroid(GameObject& asteroid);
};
```

我们基于虚函数解决双分派问题的方案重载了函数名 collide。现在我们可以理解为什么在这里没有效仿——为什么我们决定改用成员函数指针的关联数组。所有 hit 函数都接受相同的参数类型，因此我们必须给它们起不同的名字。

现在我们可以按我们一直想要的方式编写 initializeCollisionMap 了：

```cpp
HitMap * SpaceShip::initializeCollisionMap()
{
HitMap *pm = new HitMap;
(*pm)["SpaceShip"] = &hitSpaceShip;
(*pm)["SpaceStation"] = &hitSpaceStation;
(*pm)["Asteroid"] = &hitAsteroid;
return pm;
}
```

遗憾的是，我们的 hit 函数现在得到的是一个通用的 GameObject 参数，而不是它们期望的派生类参数。为了使现实符合预期，我们必须在每个函数的开头使用 dynamic_cast（参见 Item 2）：

```cpp
void SpaceShip::hitSpaceShip(GameObject& spaceShip)
{
SpaceShip& otherShip=
dynamic_cast<SpaceShip&>(spaceShip);
process a SpaceShip-SpaceShip collision;
}
```

```cpp
void SpaceShip::hitSpaceStation(GameObject& spaceStation)
{
SpaceStation& station=
dynamic_cast<SpaceStation&>(spaceStation);
process a SpaceShip-SpaceStation collision;
}
```

```cpp
void SpaceShip::hitAsteroid(GameObject& asteroid)
{
    Asteroid& theAsteroid =
        dynamic_cast<Asteroid&>(asteroid);
    process a SpaceShip-Asteroid collision;
}
```

如果转换失败，每个 dynamic_cast 都会抛出 bad_cast 异常。当然，它们永远不应该失败，因为 hit 函数绝不应该以错误的参数类型被调用。不过，谨慎总比后悔好。

#### 使用非成员碰撞处理函数

我们现在知道如何构建一个类似 vtbl 的关联数组，以实现双分派的下半部分，并且我们知道如何将关联数组的细节封装在查找函数中。然而，由于该数组包含成员函数指针，如果游戏中添加了新的 GameObject 类型，我们仍然需要修改类定义，这意味着每个人都必须重新编译，即使是那些不关心新对象类型的人也是如此。例如，如果将 Satellite 添加到我们的游戏中，我们就必须在 SpaceShip 类中添加一个处理卫星与飞船之间碰撞的函数声明。然后所有 SpaceShip 客户端都必须重新编译，即使他们对卫星的存在毫不在意。这就是导致我们拒绝基于纯虚函数的双分派实现的问题，而那个方案比我们刚才看到的方案要少得多工作。

如果我们的关联数组包含非成员函数指针，重新编译的问题就会消失。此外，转向非成员碰撞处理函数将使我们能够解决迄今忽略的一个设计问题，即不同类型对象之间的碰撞应该在哪个类中处理？使用我们刚刚开发的实现，如果对象 1 和对象 2 发生碰撞，且对象 1 碰巧是 processCollision 的左侧参数，则碰撞将在对象 1 的类中处理。然而，如果对象 2 碰巧是 processCollision 的左侧参数，则碰撞将在对象 2 的类中处理。这合理吗？将类型 A 和类型 B 对象之间的碰撞由 A 和 B 以外的某个中立位置（即两个类之外）来处理，岂不更好吗？

如果我们将碰撞处理函数移出类，就可以向客户端提供包含类定义但不含任何 hit 或 collide 函数的头文件。然后我们可以按照如下方式组织 processCollision 的实现文件：

```cpp
#include "SpaceShip.h"
#include "SpaceStation.h"
#include "Asteroid.h"
namespace {
    // unnamed namespace - see below
    // primary collision-processing functions
    void shipAsteroid(GameObject& spaceShip,
                      GameObject& asteroid);
    void shipStation(GameObject& spaceShip,
                     GameObject& spaceStation);
    void asteroidStation(GameObject& asteroid,
                         GameObject& spaceStation);
    ...
    // secondary collision-processing functions that just
    // implement symmetry: swap the parameters and call a
    // primary function
    void asteroidShip(GameObject& asteroid,
                      GameObject& spaceShip)
    { shipAsteroid(spaceShip, asteroid); }
    void stationShip(GameObject& spaceStation,
                     GameObject& spaceShip)
    { shipStation(spaceShip, spaceStation); }
    void stationAsteroid(GameObject& spaceStation,
                         GameObject& asteroid)
    { asteroidStation(asteroid, spaceStation); }
    ...
    // see below for a description of these types/functions
    typedef void (*HitFunctionPtr) (GameObject&, GameObject&);
    typedef map< pair<string,string>, HitFunctionPtr > HitMap;
    pair<string,string> makeStringPair(const char *s1,
                                       const char *s2);
    HitMap * initializeCollisionMap();
    HitFunctionPtr lookup(const string &class1,
                          const string &class2);
} // end namespace
void processCollision(GameObject& object1,
                      GameObject& object2)
{
    HitFunctionPtr phf = lookup(typeid(object1).name(),
                                typeid(object2).name());
    if (phf) phf(object1, object2);
    else throw UnknownCollision(object1, object2);
}
```

请注意使用未命名命名空间来包含用于实现 processCollision 的函数。此类未命名命名空间中的所有内容对当前翻译单元（基本上是当前文件）是私有的——这就像在文件作用域将函数声明为 static 一样。然而，随着命名空间的出现，文件作用域的 static 已被弃用，因此一旦编译器支持，你应该尽早习惯使用未命名命名空间。

从概念上讲，此实现与使用成员函数的实现相同，但有一些细微差别。首先，HitFunctionPtr 现在是非成员函数指针的 typedef。其次，异常类 CollisionWithUnknownObject 已重命名为 UnknownCollision，并修改为接受两个对象而不是一个。最后，lookup 现在必须接受两个类型名称并执行双分派的两个部分。这意味着我们的碰撞映射现在必须保存三个信息：两个类型名称和一个 HitFunctionPtr。

出人意料的是，标准 map 类被定义为仅保存两个信息。我们可以通过使用标准 pair 模板来巧妙解决这个问题，它允许将两个类型名称捆绑为一个对象。initializeCollisionMap 及其 makeStringPair 辅助函数如下所示：

```cpp
// we use this function to create pair<string,string>
// objects from two char* literals. It's used in
// initializeCollisionMap below. Note how this function
// enables the return value optimization (see Item 20).
namespace { // unnamed namespace again - see below
pair<string,string> makeStringPair(const char *s1,
                                   const char *s2)
{
    return pair<string,string>(s1, s2); // char *
} // end namespace

namespace { // still the unnamed namespace - see below
HitMap * initializeCollisionMap()
{
    HitMap *phm = new HitMap;

    (*phm)[makeStringPair("SpaceShip","Asteroid")] =
        &shipAsteroid;

    (*phm)[makeStringPair("SpaceShip", "SpaceStation")] =
        &shipStation;

    ...

    return phm;
} // end namespace
```



lookup 也必须进行修改，以便与现在构成碰撞映射第一个组件的 pair<string, string> 对象一起工作。

```
namespace { // I explain this below – trust me
    HitFunctionPtr lookup(const string& class1,
                          const string& class2)
    {
        static auto_ptr<HitMap>
        collisionMap(initializeCollisionMap());
        // see below for a description of make_pair
        HitMap::iterator mapEntry=
        collisionMap->find(make_pair(class1, class2));
        if (mapEntry == collisionMap->end()) return 0;
        return (*mapEntry).second;
    } // end namespace
}
```

这与我们之前拥有的几乎完全一样。唯一的真正区别是在这条语句中使用了 make_pair 函数：

```
HitMap::iterator mapEntry=
collisionMap->find(make_pair(class1, class2));
```

make_pair 只是标准库中的一个便捷函数（模板）（参见第 35 条），它省去了我们在构造 pair 对象时指定类型的麻烦。我们本可以同样地这样写这条语句：

```
HitMap::iterator mapEntry=
collisionMap->find(pair<string,string>(class1, class2));
```

然而，这需要更多的输入，并且为 pair 指定类型是多余的（它们与 class1 和 class2 的类型相同），因此 make_pair 形式更常用。

因为 makeStringPair、initializeCollisionMap 和 lookup 是在未命名命名空间中声明的，所以每个都必须在同一命名空间内实现。这就是为什么上面的函数实现位于未命名命名空间中（与它们的声明在同一翻译单元内）：这样链接器才能正确地将它们的定义（即实现）与之前的声明关联起来。

我们终于实现了目标。如果向我们的层次结构中添加新的 GameObject 子类，现有类无需重新编译（除非它们希望使用新类）。我们无需维护一团基于 RTTI 的 switch 或 if-then-else 条件语句。向层次结构中添加新类只需要对我们的系统进行明确且局部的更改：在 `initializeCollisionMap` 中添加一个或多个映射插入，以及在与 `processCollision` 实现关联的未命名命名空间中声明新的碰撞处理函数。走到这一步可能花费了大量工作，但至少这趟旅程是值得的。是吗？是吗？

也许。

#### 继承与模拟虚函数表

我们必须面对一个最后的问题。（如果此时你在想是否*总会*有一个最后的问题需要面对，那么你确实已经体会到为虚函数设计实现机制的困难了。）只要在调用碰撞处理函数时永远不需要允许基于继承的类型转换，我们所做的一切都能正常工作。但假设我们正在开发一款游戏，有时需要区分商业飞船和军用飞船。我们可以按照如下方式修改我们的层次结构，我们遵循了第 33 条的指导，使具体类 `CommercialShip` 和 `MilitaryShip` 继承自新的抽象类 `SpaceShip`：

![](img/cf6caacae3d358edd9446ba5c4af14fa_264_0.png)

假设商业飞船和军用飞船与某物碰撞时的行为完全相同。那么我们期望能够使用在添加 `CommercialShip` 和 `MilitaryShip` 之前拥有的相同碰撞处理函数。特别是，如果一个 `MilitaryShip` 对象和一个 `Asteroid` 发生碰撞，我们期望

```
void shipAsteroid(GameObject& spaceShip,
                 GameObject& asteroid);
```

被调用。情况并非如此。相反，将抛出一个 `UnknownCollision` 异常。这是因为 `lookup` 将被要求查找与类型名称 "MilitaryShip" 和 "Asteroid" 对应的函数，而在 `collisionMap` 中找不到这样的函数。尽管 MilitaryShip 可以被当作 SpaceShip 来处理，但 lookup 无法得知这一点。

此外，没有简单的方法告诉它。如果你需要实现双重分派，并且需要支持诸如此类的基于继承的参数转换，你唯一实际的办法就是回退到我们之前研究过的双虚函数调用机制。这意味着当你向继承层次结构添加内容时，每个人都必须重新编译，但生活有时就是这样。

#### 初始化模拟虚函数表（再述）

关于双重分派，要说的其实就这些，但以如此令人沮丧的基调结束讨论会很不愉快，而不愉快，嗯，就是不愉快。相反，让我们通过概述初始化 collisionMap 的一种替代方法来结束。

目前，我们的设计完全是静态的。一旦我们为两种对象类型之间的碰撞注册了一个函数，那就结束了；我们将永远使用该函数。如果我们希望在游戏进行过程中添加、删除或更改碰撞处理函数，该怎么办？无法做到。

但可以做到。我们可以将存储碰撞处理函数的映射概念转化为一个类，该类提供成员函数，允许我们动态修改映射的内容。例如：

```
class CollisionMap {
public:
typedef void (*HitFunctionPtr) (GameObject&, GameObject&);
void addEntry(const string& type1,
const string& type2,
HitFunctionPtr collisionFunction,
bool symmetric = true); // see below
void removeEntry(const string& type1,
const string& type2);
HitFunctionPtr lookup(const string& type1,
const string& type2);
// this function returns a reference to the one and only
// map -- see Item 26
static CollisionMap& theCollisionMap();
private:
// these functions are private to prevent the creation
// of multiple maps -- see Item 26
CollisionMap();
CollisionMap(const CollisionMap&);
};
```

这个类让我们可以向映射中添加条目、从中删除条目，并查找与特定类型名称对相关联的碰撞处理函数。它还使用第 26 条的技术将 CollisionMap 对象的数量限制为一个，因为我们的系统中只有一个映射。（可以轻松想象拥有多个映射的更复杂的游戏。）最后，它允许我们简化向映射中添加对称碰撞（即类型 T1 的对象撞击类型 T2 的对象的效果与类型 T2 的对象撞击类型 T1 的对象的效果相同的碰撞），方法是在调用 addEntry 且可选参数 symmetric 设置为 true 时自动添加隐含的映射条目。

使用 CollisionMap 类，每个希望向映射中添加条目的客户端都可以直接这样做：

```
void shipAsteroid(GameObject& spaceShip,
                      GameObject& asteroid);
CollisionMap::theCollisionMap().addEntry("SpaceShip",
                                           "Asteroid",
                                           &shipAsteroid);

void shipStation(GameObject& spaceShip,
                 GameObject& spaceStation);
CollisionMap::theCollisionMap().addEntry("SpaceShip",
                                           "SpaceStation",
                                           &shipStation);

void asteroidStation(GameObject& asteroid,
                     GameObject& spaceStation);
CollisionMap::theCollisionMap().addEntry("Asteroid",
                                           "SpaceStation",
                                           &asteroidStation);

...
```

必须小心，确保这些映射条目在任何会调用相关函数的碰撞发生之前被添加到映射中。一种方法是在 GameObject 子类的构造函数中检查，确保每次创建对象时都已添加适当的映射。这种方法在运行时会带来微小的性能损失。另一种方法是创建一个 RegisterCollisionFunction 类：

```
class RegisterCollisionFunction {
public:
  RegisterCollisionFunction(
      const string& type1,
      const string& type2,
      CollisionMap::HitFunctionPtr collisionFunction,
      bool symmetric = true)
  {
    CollisionMap::theCollisionMap().addEntry(type1, type2,
                                             collisionFunction,
                                             symmetric);
  }
};





客户端随后可以使用此类型的全局对象来自动注册它们需要的函数：

```
RegisterCollisionFunction cf1("SpaceShip", "Asteroid",
&shipAsteroid);
RegisterCollisionFunction cf2("SpaceShip", "SpaceStation",
&shipStation);
RegisterCollisionFunction cf3("Asteroid", "SpaceStation",
&asteroidStation);
```

...

```
int main(int argc, char * argv[])
{
... 
}
```

由于这些对象在 main 被调用之前就被创建，因此它们的构造函数注册的函数也会在 main 被调用之前被添加到映射中。如果稍后添加了一个新的派生类

```
class Satellite: public GameObject { ... };
```

并且编写了一个或多个新的碰撞处理函数，

```
void satelliteShip(GameObject& satellite,
GameObject& spaceShip);
void satelliteAsteroid(GameObject& satellite,
GameObject& asteroid);
```

这些新函数可以同样地被添加到映射中，而无需干扰现有代码：

```
RegisterCollisionFunction cf4("Satellite", "SpaceShip",
&satelliteShip);
RegisterCollisionFunction cf5("Satellite", "Asteroid",
&satelliteAsteroid);
```

这并没有改变没有完美的方式来实现多分派这一事实，但如果我们决定这种方法最符合我们的需求，它确实使为基于映射的实现提供数据变得容易。

## 杂项

我们由此来到了组织的“公交车尾部”，这一章包含了其他人不会有的准则。我们从两个关于 C++ 软件开发的条目开始，它们描述了如何设计能够适应变化的系统。面向对象系统构建方法的优势之一是其对变化的支持，而这些条目描述了你可以采取的具体步骤，以加固你的软件，使其能够抵御这个拒绝静止不动的世界中的种种冲击。

接着，我们探讨如何在同一个程序中结合 C 和 C++。这必然会导致对超语言问题的考虑，但 C++ 存在于现实世界中，因此有时我们必须面对这些事情。

最后，我总结了自事实标准参考出版以来 C++ 语言标准的变化。我特别涵盖了标准库中所做的重大变化。如果你没有密切关注标准化进程，你可能会遇到一些惊喜——其中许多都相当令人愉快。

### 条目 32：用将来时编程。

#### 事物总在变化。

作为软件开发人员，我们可能不了解太多，但我们确实知道事物会发生变化。我们不一定知道会发生什么变化、变化将如何实现、变化将在何时发生，或者变化将出于何种原因，但我们确实知道这一点：事物会发生变化。

优秀的软件能很好地适应变化。它容纳新特性，它移植到新平台，它适应新需求，它处理新输入。如此灵活、如此健壮、如此可靠的软件并非偶然产生。它是由那些既遵循今天的约束，又牢记明天可能需求的程序员设计和实现的。这种软件——能够优雅接受变化的软件——是由用将来时编程的人编写的。

用将来时编程意味着接受事物会发生变化并为此做好准备。这意味着认识到新函数将被添加到库中，新的重载将会出现，并留意可能由此产生的潜在歧义函数调用。这意味着承认新类将被添加到层次结构中，当今的派生类可能成为明天的基类，并为这种可能性做好准备。这意味着接受新应用程序将被编写，函数将在新的上下文中被调用，并编写这些函数使它们继续正确执行。这意味着记住负责软件维护的程序员通常不是代码的原始开发人员，因此以一种便于他人理解、修改和增强的方式进行设计和实现。

做到这一点的一种方法是在 C++ 中表达设计约束，而不是（或除了）注释或其他文档。例如，如果一个类被设计为永远不允许有派生类，不要只是在头文件中类上方放置一个注释；使用 C++ 来防止派生；条目 26 向你展示了如何做到这一点。如果一个类要求所有实例都在堆上，不要只是告诉客户端这一点，而是通过应用条目 27 的方法来强制执行该限制。如果复制和赋值对一个类来说没有意义，通过将复制构造函数和赋值运算符声明为私有来防止这些操作。C++ 提供了强大的能力、灵活性和表达性。使用这些语言特性来强制执行你程序中的设计决策。

鉴于事物会发生变化，编写能够经受住软件演进这个波谲云诡世界的类。避免“按需分页”虚函数，即除非有人过来要求你这么做，否则不将任何函数声明为虚函数。相反，确定函数的含义以及是否允许在派生类中重新定义它是有意义的。如果有意义，就将其声明为虚函数，即使目前没有人立即重新定义它。如果没有意义，就将其声明为非虚函数，并且不要仅仅因为对某人方便就稍后更改它；确保更改在整个类及其所代表的抽象的上下文中是有意义的。

在每个类中处理赋值和复制构造，即使“没有人打算做这些事情”。仅仅因为他们现在不做，并不意味着他们将来不会做。如果这些函数难以实现，就将它们声明为私有。这样就没有人会无意中调用编译器生成的做错事的函数（就像默认赋值运算符和复制构造函数经常发生的情况一样）。

遵循最小惊讶原则：努力提供那些运算符和函数具有自然语法和直观语义的类。保持与内置类型行为的一致性：当有疑问时，像 int 那样做。

认识到任何人能做的事情，他们都会做。他们会抛出异常，他们会将对象赋值给自身，他们会在给对象赋值之前使用对象，他们会给对象赋值却从不使用，他们会给对象赋巨大的值，他们会给对象赋极小的值，他们会给对象赋空值。总的来说，如果能编译通过，总会有人去做。因此，使你的类易于正确使用且难以错误使用。接受客户端会犯错误，并设计你的类，使你能够防止、检测或纠正此类错误（例如，参见条目 33）。

努力编写可移植代码。编写可移植程序并不比编写不可移植程序困难多少，而且性能差异很少会显著到足以证明不可移植结构的合理性（参见条目 16）。即使是为定制硬件设计的程序，最终也常常会被移植，因为标准硬件通常在几年内就能达到相当的性能水平。编写可移植代码使你能够轻松切换平台、扩大客户群，并吹嘘支持开放系统。如果你在操作系统抽奖中押错了宝，它也能让你更容易恢复。

设计你的代码，使得在需要更改时，影响是局部化的。尽可能多地封装；将实现细节设为私有。在适用的地方，使用未命名命名空间或文件静态对象和函数（参见条目 31）。尽量避免导致虚基类的设计，因为这样的类必须由从它们派生的每个类进行初始化——即使是间接派生的类（参见条目 4）。避免使用级联 if-then-else 语句的基于 RTTI 的设计（再次参见条目 31）。每次类层次结构发生变化时，每组语句都必须更新，如果你漏掉一个，你将不会收到编译器的任何警告。

这些都是众所周知且常被重复的劝诫，但大多数程序员仍然停留在现在时。不幸的是，许多作者也是如此。考虑一下一位备受尊敬的 C++ 专家的建议：

> 只要有人删除一个实际上指向 D 的 B*，你就需要一个虚析构函数。

这里 B 是基类，D 是派生类。换句话说，这位作者建议，如果你的程序如下所示，你不需要在 B 中使用虚析构函数：



class B { ... };
class D: public B { ... };
B *pb = new D;

但是，如果添加以下语句，情况就会改变：

delete pb;

这意味着，对客户端代码进行微小更改——添加一条delete语句——可能导致需要更改类B的定义。当这种情况发生时，所有B的客户端都必须重新编译。因此，遵循这位作者的建议，在一个函数中添加一条语句就可能导致库中所有客户端进行大量的代码重新编译和重新链接。这远非有效的软件设计。

同一主题，另一位作者写道：

如果公有基类没有虚析构函数，那么派生类及其成员都不应该有析构函数。

换句话说，这样是可以的，

class string {
public:
~string();
};
class B { ... };

但是如果从B派生出一个新类，情况就变了：

class D: public B {
string name;
};

同样，对B的使用方式做出微小更改（这里，添加一个包含带析构函数的成员的派生类）可能会要求客户端进行大量的重新编译和重新链接。但是，软件中的小更改应该对系统产生小影响。这种设计未通过该测试。

同一位作者写道：

如果多重继承层次结构中有任何析构函数，那么每个基类都应该有虚析构函数。

在所有这些引文中，请注意现在时态思维方式。客户端当前如何操作指针？哪些类成员当前有析构函数？层次结构中的哪些类当前有析构函数？

未来时态思维方式截然不同。它不询问一个类当前如何被使用，而是询问该类被设计用于如何使用。未来时态思维方式说，如果一个类被设计为用作基类（即使它当前未被用作基类），它应该有虚析构函数。这样的类现在和未来都能正确行为，并且当新类从它们派生时，不会影响其他库客户端。（至少，就析构函数而言，它们没有影响。如果需要对类进行其他更改，其他客户端可能会受到影响。）

一个商业类库（早于C++库标准中的string规范）包含一个没有虚析构函数的string类。供应商的解释是？

> > 我们没有将析构函数设为虚函数，因为我们不希望String拥有vtbl。我们无意拥有String*，所以这不是问题。我们充分了解这可能造成的困难。

这是现在时态还是未来时态思维方式？

当然，vtbl问题是一个合法的技术问题（参见Item 24）。大多数String类的实现中，每个String对象内部只包含一个char*指针，因此为每个String*添加vptr会使这些对象的大小翻倍。很容易理解为什么供应商不愿意这样做，尤其是对于像String这样高度可见、使用频繁的类。这样的类的性能很容易落在程序中起决定性作用的20%部分内（参见Item 16）。

然而，用于string对象的总内存——对象本身的内存加上保存字符串值所需的堆内存——通常远大于仅保存char*指针所需的空间。从这个角度看，vptr带来的开销不那么重要。尽管如此，这仍然是一个合法的技术考量。（当然，ISO/ANSI标准化委员会似乎也这么认为：标准string类型具有非虚析构函数。）

更令人担忧的是供应商的言论：“我们无意拥有String*，所以这不是问题。”这可能是事实，但他们的String类是他们提供给成千上万开发者的库的一部分。这是很多开发者，每个人对C++的经验水平不同，每个人都在做独特的事情。这些开发者理解String中没有虚析构函数的后果吗？他们可能知道，因为String没有虚析构函数，所以从String派生新类是一项高风险的尝试吗？这位供应商是否确信他们的客户会理解，在没有虚析构函数的情况下，通过String*指针删除对象将无法正常工作，并且对Strings的指针和引用进行RTTI操作可能会返回错误信息。这个类是否易于正确使用且难以错误使用？

这位供应商应该为其String类提供文档，明确说明该类不是为派生而设计的，但如果程序员忽略了警告或干脆不阅读文档怎么办？

另一种方法是使用C++本身来禁止派生。Item 26描述了如何通过将对象创建限制在堆上，然后使用auto_ptr对象来操作堆对象来实现这一点。String创建的接口将既非传统也不方便，需要这样做，

auto_ptr<String> ps(String::makeString("Future tense C++"));
... // treat ps as a pointer to
// a String object, but don't
// worry about deleting it

而不是这样做，

String s("Future tense C++");

但也许，减少行为不当的派生类的风险所带来的好处，足以抵消语法上的不便。（对于String，这不太可能，但对于其他类，这种权衡可能是值得的。）

当然，现在时态思维方式也是必要的。你正在开发的软件必须能与当前编译器一起工作：你无法等待最新语言特性被实现。它必须在你当前支持的硬件上运行，并且必须在你的客户端可用的配置下运行；你不能强迫客户升级系统或修改其操作环境。它现在必须提供可接受的性能；几年后更小、更快程序的承诺通常不会让潜在客户感到欣慰。而且你正在开发的软件必须“尽快”可用，这通常意味着不久前的某个时间。这些是重要的约束。你不能忽视它们。

未来时态思维方式只是增加了几个额外的考虑因素。

- 提供完整的类，即使某些部分当前未被使用。当对你的类提出新需求时，你不太可能需要回头修改它们。

- 设计你的接口以促进常见操作并防止常见错误。使类易于正确使用，难以错误使用。例如，对于那些操作没有意义的类，禁止复制和赋值。防止部分赋值（参见Item 33）。

- 如果对你的代码进行泛化没有太大代价，就将其泛化。例如，如果你正在编写树遍历算法，考虑将其泛化以处理任何类型的有向无环图。

未来时态思维方式提高了你编写代码的可重用性，增强了其可维护性，使其更加健壮，并在变化是必然的环境中促进平稳变化。它必须与现在时态约束相平衡。然而，太多程序员只关注当前需求，这样做牺牲了他们设计和实现的软件的长期可行性。与众不同。做个反叛者。用未来时态编程。

### Item 33：使非叶类成为抽象类。

假设你正在从事一个处理动物的软件项目。在这个软件中，大多数动物可以大致相同地对待，但两种动物——蜥蜴和鸡——需要特殊处理。既然如此，将动物、蜥蜴和鸡的类关联起来的明显方式是这样的：

![](img/cf6caacae3d358edd9446ba5c4af14fa_274_0.png)

Animal类体现了你所处理的所有生物共享的特征，而Lizard和Chicken类分别以适合蜥蜴和鸡的方式对Animal进行特化。

以下是这些类定义的草图：

```cpp
class Animal {
public:
    Animal& operator=(const Animal& rhs);
    ...
};
```



class Lizard: public Animal {
public:
    Lizard& operator=(const Lizard& rhs);
    ...
};

class Chicken: public Animal {
public:
    Chicken& operator=(const Chicken& rhs);
    ...
};

这里只展示了赋值运算符，但这已经足够让我们忙活一阵子了。请考虑这段代码：

```cpp
Lizard liz1;
Lizard liz2;

Animal *pAnimal1 = &liz1;
Animal *pAnimal2 = &liz2;

...

*pAnimal1 = *pAnimal2;
```

这里有两个问题。首先，最后一行调用的赋值运算符是 Animal 类的，即使涉及的对象类型是 Lizard。结果是，只有 liz1 的 Animal 部分会被修改。这是一种部分赋值。赋值之后，liz1 的 Animal 成员获得了来自 liz2 的值，但 liz1 的 Lizard 成员保持不变。

第二个问题是，真正的程序员会写这样的代码。通过指针对对象进行赋值并不罕见，尤其是对于从 C 转到 C++ 的有经验的 C 程序员而言。既然如此，我们希望赋值能以更合理的方式行为。如条款 32 所指出，我们的类应该易于正确使用且难以错误使用，而上面层次结构中的类很容易被错误使用。

解决问题的一种方法是将赋值运算符声明为虚函数。如果 Animal::operator= 是虚函数，赋值将调用 Lizard 的赋值运算符，这当然是正确的调用。然而，看看如果我们将赋值运算符声明为虚函数会发生什么：

```cpp
class Animal {
public:
    virtual Animal& operator=(const Animal& rhs);
    ...
};
```

```cpp
class Lizard: public Animal {
public:
    virtual Lizard& operator=(const Animal& rhs);
    ...
};
```

```cpp
class Chicken: public Animal {
public:
    virtual Chicken& operator=(const Animal& rhs);
    ...
};
```

由于语言的相对较新的变化，我们可以自定义赋值运算符的返回值，使每个运算符都返回对正确类的引用，但 C++ 的规则强制要求在每个声明该虚函数的类中声明相同的参数类型。这意味着 Lizard 和 Chicken 类的赋值运算符必须准备好接受赋值号右侧的任何类型的 Animal 对象。这反过来意味着，我们不得不面对这样一个事实：如下代码是合法的：

```cpp
Lizard liz;
Chicken chick;

Animal *pAnimal1 = &liz;
Animal *pAnimal2 = &chick;

...

*pAnimal1 = *pAnimal2;    // assign a chicken to
                           // a lizard!
```

这是一种混合类型赋值：左侧是 Lizard，右侧是 Chicken。在 C++ 中，混合类型赋值通常不是问题，因为语言的强类型通常使它们非法。然而，通过将 Animal 的赋值运算符设为虚函数，我们为这种混合类型操作打开了大门。

这让我们陷入了困境。我们希望允许通过指针进行同类型赋值，但又希望通过相同的指针禁止混合类型赋值。换句话说，我们希望允许这样做，

```cpp
Animal *pAnimal1 = &liz1;
Animal *pAnimal2 = &liz2;

...

*pAnimal1 = *pAnimal2;    // assign a lizard to a lizard
```

但我们希望禁止这样做：

```cpp
Animal *pAnimal1 = &liz;
Animal *pAnimal2 = &chick;
...
*pAnimal1 = *pAnimal2;    // assign a chicken to a lizard
```

只有在运行时才能做出这样的区分，因为有时将 *pAnimal2 赋值给 *pAnimal1 是有效的，有时则无效。因此，我们进入了基于类型的运行时错误的模糊世界。特别是，如果我们面临混合类型赋值，需要在 operator= 内部发出错误信号，但如果类型相同，我们希望以通常方式执行赋值。

我们可以使用 dynamic_cast（参见条款 2）来实现这种行为。以下是为 Lizard 的赋值运算符这样做的方法：

```cpp
Lizard& Lizard::operator=(const Animal& rhs)
{
    // make sure rhs is really a lizard
    const Lizard& rhs_liz = dynamic_cast<const Lizard&>(rhs);
    proceed with a normal assignment of rhs_liz to *this;
}
```

只有当 rhs 真的是 Lizard 时，此函数才将 rhs 赋值给 *this。如果不是，该函数会传播 dynamic_cast 在向引用转换失败时抛出的 bad_cast 异常。（实际上，异常的类型是 std::bad_cast，因为标准库的组件，包括标准组件抛出的异常，都在 std 命名空间中。有关标准库的概述，参见条款 35。）

即使不考虑异常，这个函数似乎也毫无必要地复杂且昂贵——dynamic_cast 必须查询 type_info 结构；参见条款 24——在常见的一种蜥蜴对象被赋值给另一种蜥蜴对象的情况下：

```cpp
Lizard liz1, liz2;
...
liz1 = liz2;    // no need to perform a
            // dynamic_cast: this
            // assignment must be valid
```

我们可以通过向 Lizard 添加常规赋值运算符来处理这种情况，而无需为 dynamic_cast 的复杂性或成本买单：

```cpp
class Lizard: public Animal {
public:
    virtual Lizard& operator=(const Animal& rhs);
    Lizard& operator=(const Lizard& rhs);    // add this
    ...
};

Lizard liz1, liz2;
...
liz1 = liz2;    // calls operator= taking
                // a const Lizard&

Animal *pAnimal1 = &liz1;
Animal *pAnimal2 = &liz2;
...
*pAnimal1 = *pAnimal2;    // calls operator= taking
                // a const Animal&
```

事实上，有了这个后一个 operator=，用它来实现前一个 operator= 简单得不能再简单了：

```cpp
Lizard& Lizard::operator=(const Animal& rhs)
{
    return operator=(dynamic_cast<const Lizard&>(rhs));
}
```

坦白说，所有这些在运行时检查类型和使用 dynamic_cast 的事情让我感到紧张。一方面，一些编译器仍然不支持 dynamic_cast，因此使用它的代码，虽然理论上可移植，但在实际中不一定可移植。更重要的是，它要求 Lizard 和 Chicken 的客户端每次执行赋值时都准备好捕获 bad_cast 异常并对其做出合理处理。根据我的经验，很少有程序员愿意以这种方式编程。如果他们不这样做，就不清楚我们是否比原本试图防止部分赋值的情况有了多大改进。

鉴于关于虚拟赋值运算符的这种相当不令人满意的状况，重新集结并尝试找到一种方法，防止客户端在一开始就进行有问题的赋值是有意义的。如果此类赋值在编译期间被拒绝，我们就不必担心它们会做错事。

防止此类赋值的最简单方法是将 Animal 中的 operator= 设为私有。这样，蜥蜴可以赋值给蜥蜴，鸡可以赋值给鸡，但部分赋值和混合类型赋值被禁止：

```cpp
class Animal {
private:
    Animal& operator=(const Animal& rhs); // this is now
    ... // private
};

class Lizard: public Animal {
public:
    Lizard& operator=(const Lizard& rhs);
    ...
};

class Chicken: public Animal {
public:
    Chicken& operator=(const Chicken& rhs);
    ...
};
```

```cpp
Lizard liz1, liz2;
...
liz1 = liz2; // fine

Chicken chick1, chick2;
...
chick1 = chick2; // also fine

Animal *pAnimal1 = &liz1;
Animal *pAnimal2 = &chick1;
...
*pAnimal1 = *pAnimal2; // error! attempt to call
// private Animal::operator=
```

不幸的是，Animal 是一个具体类，这种方法也使得 Animal 对象之间的赋值非法：

```cpp
Animal animal1, animal2;
...
animal1 = animal2; // error! attempt to call
// private Animal::operator=
```

此外，它使得正确实现 Lizard 和 Chicken 的赋值运算符变得不可能，因为派生类中的赋值运算符负责调用其基类中的赋值运算符：



```cpp
Lizard& Lizard::operator=(const Lizard& rhs)
{
    if (this == &rhs) return *this;

    Animal::operator=(rhs); // error! attempt to call
    // private function. But
    // Lizard::operator= must
    // call this function to
    // assign the Animal parts
    // of *this!
    ...
}
```

我们可以通过将 Animal::operator= 声明为 protected 来解决后一个问题，但允许 Animal 对象之间进行赋值，同时又通过 Animal 指针防止对 Lizard 和 Chicken 对象进行部分赋值这一难题依然存在。可怜的程序员该怎么办？

最简单的做法是消除允许 Animal 对象之间赋值的需求，而做到这一点的最简单方法就是将 Animal 设为抽象类。作为抽象类，Animal 无法被实例化，因此也就不需要允许 Animal 之间的赋值了。当然，这又带来了一个新问题，因为我们最初的系统设计预设了 Animal 对象是必要的。绕过这个困难有一个简单的办法：与其让 Animal 本身成为抽象类，不如创建一个新类——比如 AbstractAnimal——它包含 Animal、Lizard 和 Chicken 对象的共同特征，并将*这个*类设为抽象类。然后让我们的每个具体类都继承自 AbstractAnimal。修改后的层次结构如下。

![](img/cf6caacae3d358edd9446ba5c4af14fa_280_0.png)

类定义如下：

```cpp
class AbstractAnimal {
protected:
    AbstractAnimal& operator=(const AbstractAnimal& rhs);

public:
    virtual ~AbstractAnimal() = 0; // see below
    ...
};
```

```cpp
class Animal: public AbstractAnimal {
public:
    Animal& operator=(const Animal& rhs);
    ...
};

class Lizard: public AbstractAnimal {
public:
    Lizard& operator=(const Lizard& rhs);
    ...
};

class Chicken: public AbstractAnimal {
public:
    Chicken& operator=(const Chicken& rhs);
    ...
};
```

这种设计能满足你的所有需求。蜥蜴、鸡和动物之间允许同类型赋值；禁止部分赋值和异质赋值；并且派生类的赋值运算符可以调用基类中的赋值运算符。此外，所有使用 Animal、Lizard 或 Chicken 类编写的代码都无需修改，因为这些类继续存在，并且表现得与引入 AbstractAnimal 之前一样。当然，这类代码需要重新编译，但为了确保能够编译通过的赋值行为符合直觉，而那些行为不符合直觉的赋值无法编译通过，付出这点小代价是值得的。

要使这一切正常工作，AbstractAnimal 必须是抽象类——它必须包含至少一个纯虚函数。在大多数情况下，想出一个合适的函数并非难事，但在极少数情况下，你可能会发现自己需要创建一个类似 AbstractAnimal 的类，其中没有哪个成员函数会自然而然地被声明为纯虚函数。在这种情况下，常用的做法是将析构函数设为纯虚函数；上面展示的就是这种做法。为了正确支持通过指针进行多态，基类本身就需要虚析构函数，因此将此类析构函数设为纯虚函数所带来的唯一代价，就是不得不在类定义之外实现它们的不便之处。（示例请参见第 195 页。）

（如果你觉得实现纯虚函数这件事很奇怪，那只是因为你出门太少了。声明一个函数为纯虚函数，并不意味着它没有实现，而是意味着：
- 当前类是抽象类，并且
- 任何从当前类继承的具体类都必须将该函数声明为“普通”虚函数（即不带“=0”）。

诚然，大多数纯虚函数从未被实现，但纯虚析构函数是个特例。它们必须被实现，因为每当调用派生类析构函数时都会调用它们。此外，它们常常执行有用的任务，例如释放资源（参见条款 9）或记录日志消息。总的来说，实现纯虚函数并不常见，但对于纯虚析构函数来说，这不仅是常见的，而且是强制性的。）

你可能已经注意到，关于通过基类指针进行赋值的讨论，是基于这样一个假设：像 Lizard 这样的具体派生类包含数据成员。你可能会指出，如果派生类中没有数据成员，那就没有问题，让一个无数据的具体类继承自另一个具体类也是安全的。然而，仅仅因为一个类目前没有数据，并不能得出结论说它将来也不会有数据。如果它将来可能会有数据成员，你所做的只是将问题推迟到添加数据成员的时候，到那时你只不过是用短期的便利换取长期的麻烦（另见条款 32）。

将像 Animal 这样的具体基类替换为像 AbstractAnimal 这样的抽象基类，其益处远不止于让 operator= 的行为更易于理解。它还能降低你尝试以多态方式处理数组的可能性，其不良后果在条款 3 中有所探讨。然而，这种技术最重要的益处在于设计层面，因为用抽象基类替换具体基类迫使你明确认识到有用抽象的存在。也就是说，它让你为有用的概念创建新的抽象类，即使你并未意识到这些有用概念的存在。

如果你有两个具体类 C1 和 C2，并希望 C2 公有继承自 C1，你应该通过创建一个新的抽象类 A，并让 C1 和 C2 都公有继承自它，将这个两类层次结构转换为三类层次结构：

![](img/cf6caacae3d358edd9446ba5c4af14fa_282_0.png)

这种转换的主要价值在于它迫使你识别出抽象类 A。显然，C1 和 C2 有某种共同点；这就是它们通过公有继承相关联的原因。通过这种转换，你必须找出那个共同点是什么。此外，你必须将那个共同点形式化为 C++ 中的一个类，此时它就不再仅仅是一个模糊的共同点；它获得了形式抽象的地位，具备明确定义的成员函数和明确定义的语义。

这一切引发了一些令人担忧的思考。毕竟，每个类都代表*某种*抽象，那么我们是否应该为层次结构中的每个概念创建两个类：一个抽象类（用于体现抽象的部分）和一个具体类（用于体现对象生成的部分）？不。如果你这样做，最终会得到一个类过多的层次结构。这样的层次结构难以理解、难以维护，且编译成本高昂。这并非面向对象设计的目标。

目标是识别出*有用的*抽象，并迫使——且只迫使——它们以抽象类的形式存在。但是，你如何识别有用的抽象呢？谁知道将来哪些抽象会证明有用？谁能预测谁会想要继承什么呢？

嗯，我不知道如何预测继承层次结构的未来用途，但我知道一件事：在某个上下文中对抽象的需求可能是偶然的，但在多个上下文中对抽象的需求通常是有意义的。因此，有用的抽象是那些在多个上下文中都需要的抽象。也就是说，它们对应于那些本身就有用的类（即拥有该类型的对象是有用的），并且对一个或多个派生类的目的也有用的类。

这正是从具体基类到抽象基类的转换有用的原因：它仅在现有的具体类即将被用作基类时，才强制引入一个新的抽象类，也就是说，当该类即将在新的上下文中被（重）用时。这样的抽象是*有用的*，因为它们通过已被证明的需求，表明自己确实是有用的。

当某个概念第一次被需要时，我们无法证明创建一个抽象类（用于该概念）和一个具体类（用于对应于该概念的对象）是合理的，但当该概念第二次被需要时，我们*可以*证明创建抽象类和具体类都是合理的。我描述的这种转换简单地将这一过程机械化，从而迫使设计者和程序员显式地表示那些有用的抽象，即使 de-



设计师和程序员并未自觉意识到这些有用概念。这也让赋值运算符的行为更容易变得合理。

让我们来看一个简短的例子。假设你正在开发一个应用程序，它通过将信息分解为数据包并按照某种协议传输它们来处理计算机之间的信息传递。这里我们只考虑表示数据包的类或类。我们假设这些类对这个应用程序是有意义的。

假设你只处理一种传输协议和一种数据包。也许你听说过其他协议和数据包类型存在，但你从未支持过它们，也未来没有计划支持它们。你是否应该为数据包（即数据包所代表的概念）创建一个抽象类，以及为你实际将要使用的数据包创建一个具体类？如果这样做，你希望以后可以在不更改数据包基类的情况下添加新的数据包类型。如果添加新的数据包类型，这将使你免于重新编译使用数据包的应用程序。但这种设计需要两个类，而目前你只需要一个（针对你使用的特定类型的数据包）。现在为了可能永远不会发生的未来扩展而使设计复杂化，值得吗？

这里没有明确正确的选择，但经验表明，为我们不太理解的概念设计好的类几乎是不可能的。如果你为数据包创建一个抽象类，你有多大可能做对，尤其是你的经验仅限于一种数据包类型？请记住，只有当你能设计该类，使得未来的类可以从中继承而无需以任何方式更改它时，你才能获得抽象数据包类的好处。（如果它需要更改，你必须重新编译所有数据包客户端，那么你就一无所获。）

除非你精通多种不同类型的数据包以及它们被使用的各种上下文，否则你不太可能设计出一个令人满意的抽象数据包类。考虑到你在这种情况下的经验有限，我的建议是不要为数据包定义抽象类，只有在发现需要从具体数据包类继承时才添加一个。

我在这里描述的转变是识别抽象类需求的一种方法，而不是*唯一*的方法。有许多其他方法可以识别抽象类的良好候选者：面向对象分析的书籍中充满了它们。并非只有在你发现自己希望让一个具体类继承自另一个具体类时才应该引入抽象类。然而，这种愿望

#### 将非叶类设为抽象类

通过公有继承将两个具体类关联起来通常表明需要一个新的抽象类。

在这类事情中，往往是如此，粗鲁的现实有时会打扰理论的宁静沉思。第三方C++类库正在蓬勃发展，如果你发现自己想要创建一个继承自你只有读取权限的库中的具体类的具体类，你该怎么办？

- 将你的具体类派生自现有的具体类，并忍受我们在本条目开头检查过的与赋值相关的问题。你还必须注意第3条中描述的与数组相关的陷阱。

- 尝试在库层次结构中更高的位置找到一个完成大部分你需要的功能的抽象类，然后从该类继承。当然，可能没有合适的类，即使有，你可能不得不重复大量已经投入到你想要扩展功能的具体类实现中的工作。

- 使用你想要继承的库类来实现你的新类。例如，你可以将库类的一个对象作为数据成员，然后在你的新类中重新实现库类的接口：

```
class Window { // this is the library class
public:
    virtual void resize(int newWidth, int newHeight);
    virtual void repaint() const;
    int width() const;
    int height() const;
};

class SpecialWindow { // this is the class you
public: // wanted to have inherit
... // from Window

// pass-through implementations of nonvirtual functions
int width() const { return w.width(); }
int height() const { return w.height(); }

// new implementations of "inherited" virtual functions
virtual void resize(int newWidth, int newHeight);
virtual void repaint() const;

private:
Window w;
};
```

- 将就于现有条件。使用库中的具体类，并修改你的软件使该类足够用。编写非成员函数来提供你想要添加到类但无法添加的功能。生成的软件可能不如你希望的那样清晰、高效、易于维护或可扩展，但至少它能完成工作。

这些选择都不太吸引人，因此你必须运用一些工程判断，选择你觉得最不糟糕的选项。这并不有趣，但生活有时就是这样。为了让你自己（以及我们其他人）在未来更轻松，请向那些你认为设计不佳的库的供应商投诉。幸运的是（并且有大量客户的反馈），这些设计会随着时间的推移而改进。

尽管如此，一般规则依然成立：非叶类应该是抽象类。在使用外部库时，你可能需要打破这个规则，但在你控制的代码中，遵守它将以提高可靠性、健壮性、可理解性和可扩展性的形式在整个软件中带来回报。

### 第34条：了解如何在同一程序中结合C++和C

在很多方面，当你用一些C++组件和一些C组件制作程序时，需要担心的事情与你将多个C编译器生成的目标文件拼凑成一个C程序时需要担心的事情是相同的。除非不同的编译器在实现相关特性（如int和double的大小、参数从调用者到被调用者的传递机制，以及是调用者还是被调用者协调传递）上达成一致，否则无法组合此类文件。混合编译器软件开发的这些实际方面被语言标准化工作恰当地忽略，因此，了解编译器A和编译器B的目标文件是否可以安全地组合在一个程序中的唯一可靠方法是获得A和B供应商的保证，即其产品生成兼容的输出。这对于由C++和C组成的程序与全C++或全C程序一样适用，因此在尝试在同一程序中混合C++和C之前，请确保你的C++和C编译器生成兼容的目标文件。

做完这些之后，还有四件事需要考虑：名称修饰、静态变量的初始化、动态内存分配和数据结构兼容性。

#### 名称修饰

如你所知，名称修饰是你的C++编译器为程序中的每个函数赋予唯一名称的过程。在C++中，这个过程是不必要的，因为你不能重载函数名，但几乎所有C++程序都有至少几个同名函数。（例如，iostream库声明了多个版本的operator<<和operator>>。）重载与大多数链接器不兼容，因为链接器通常不喜欢多个同名函数。名称修饰是对链接器现实的一种让步；特别是，链接器通常坚持所有函数名必须唯一。

只要你待在C++的范围内，名称修饰不太可能让你担心。如果你有一个名为drawLine的函数，编译器将其修饰为xyzzy，你将始终使用drawLine这个名字，并且几乎没有理由关心底层目标文件恰好引用xyzzy。

如果drawLine在C库中，情况就不同了。在这种情况下，你的C++源文件可能包含一个头文件，其中包含这样的声明，

```
void drawLine(int x1, int y1, int x2, int y2);
```

你的代码以通常的方式包含对drawLine的调用。每个这样的调用都由你的编译器翻译为对该函数修饰后名称的调用，因此当你写下这个时，

```
drawLine(a, b, c, d); // call to unmangled function name
```

你的目标文件包含一个对应于以下内容的函数调用：

```
xyzzy(a, b, c, d); // call to mangled function name
```

但是如果drawLine是一个C函数，包含drawLine编译版本的目标文件（或存档或动态链接库等）中包含一个名为drawLine的函数：没有发生名称修饰。当你尝试链接组成程序的目标文件时，你会得到一个错误，因为链接器正在寻找名为xyzzy的函数，而不存在这样的函数。

要解决这个问题，你需要一种方法告诉你的C++编译器不要修饰某些函数名。你永远不想修饰用其他语言编写的函数的名称，无论它们是用C、汇编、FORTRAN、Lisp、Forth或其他语言编写的。（是的，其他语言



本应包括 COBOL，但那又能怎样呢？毕竟，如果你调用一个名为 drawLine 的 C 函数，它实际上就叫做 drawLine，你的目标代码中应该包含对该名称的引用，而不是对该名称某个经过修饰版本的引用。

要抑制名称修饰，请使用 C++ 的 extern "C" 指令：

```
// declare a function called drawLine; don't mangle
// its name
extern "C"
void drawLine(int x1, int y1, int x2, int y2);
```

不要陷入这样的陷阱：认为只要有 extern "C"，就必须有 extern "Pascal" 和 extern "FORTRAN"。标准中并没有（至少没有）。理解 extern "C" 的最佳方式，不是将其视为“相关函数是用 C 编写的”这一断言，而是将其视为“该函数应当像用 C 编写一样被调用”的声明。（从技术上讲，extern "C" 意味着该函数具有 C 链接，但这究竟意味着什么远非清晰。不过，它始终意味着一件事：名称修饰被抑制。）

例如，如果你不幸不得不用汇编语言编写一个函数，也可以将其声明为 extern "C"：

```
// this function is in assembly – don't mangle its name
extern "C" void twiddleBits(unsigned char bits);
```

你甚至可以将 C++ 函数声明为 extern "C"。如果你正在用 C++ 编写一个库，并希望提供给使用其他编程语言的客户端，这将非常有用。通过抑制 C++ 函数名称的名称修饰，你的客户端可以使用你选择的自然直观的名称，而不是编译器原本会生成的修饰后的名称：

```
// the following C++ function is designed for use outside
// C++ and should not have its name mangled
extern "C" void simulate(int iterations);
```

你通常会有一大堆不希望修饰名称的函数，如果要在每个函数前都加上 extern "C"，那会很麻烦。幸运的是，你不必这样做。extern "C" 也可以作用于一整组函数。只需将它们全部用花括号括起来：

```
extern "C" {            // disable name mangling for
                            // all the following functions
        void drawLine(int x1, int y1, int x2, int y2);
        void twiddleBits(unsigned char bits);
        void simulate(int iterations);
        ...
}
```

这种 extern "C" 的用法简化了必须同时被 C++ 和 C 使用的头文件的维护工作。在为 C++ 编译时，你会希望包含 extern "C"，但在为 C 编译时则不会。利用预处理器符号 __cplusplus 仅在 C++ 编译中被定义这一事实，你可以将多语言头文件结构化如下：

```
#ifdef __cplusplus
extern "C" {
#endif
void drawLine(int x1, int y1, int x2, int y2);
void twiddleBits(unsigned char bits);
void simulate(int iterations);
...
#ifdef __cplusplus
}
#endif
```

顺便说一句，并不存在所谓“标准”的名称修饰算法。不同的编译器可以以不同的方式修饰名称，而且确实如此。这是一件好事。如果所有编译器都以相同的方式修饰名称，你可能会被误导，以为它们都生成了兼容的代码。而按照目前的情况，如果你试图混合来自不兼容 C++ 编译器的目标代码，在链接时很可能会出错，因为修饰后的名称无法匹配。这意味着你可能还会遇到其他兼容性问题，因此越早发现此类不兼容性越好。

#### 静态初始化

一旦你掌握了名称修饰，就需要面对这样一个事实：在 C++ 中，大量代码可以在 main 之前和之后执行。特别是，静态类对象以及全局命名空间和文件作用域中的对象的构造函数，通常在 main 函数体执行之前被调用。这个过程称为静态初始化。这与我们通常对 C++ 和 C 程序的看法直接相反，即我们把 main 视为程序执行的入口点。同样，通过静态初始化创建的对象，其析构函数必须在静态销毁期间被调用；该过程通常在 main 执行完毕后进行。

为了解决 main 应该首先被调用，而对象却需要在 main 执行之前被构造的两难局面，许多编译器会在 main 开头插入对一个特殊编译器生成函数的调用，正是这个特殊函数负责静态初始化。同样，编译器通常会在 main 末尾插入对另一个特殊函数的调用，以处理静态对象的销毁。为 main 生成的代码通常看起来就像 main 被写成了这样：

```cpp
int main(int argc, char *argv[])
{
    performStaticInitialization();        // generated by the
                                              // implementation

    the statements you put in main go here;

    performStaticDestruction();           // generated by the
                                              // implementation
}
```

不过不要过于字面地理解。performStaticInitialization 和 performStaticDestruction 函数通常有更加晦涩的名称，而且它们甚至可能被内联生成，在这种情况下，你在目标文件中看不到它们的任何函数。重要的一点是：如果 C++ 编译器采用这种方式来处理静态对象的初始化和销毁，那么除非 main 是用 C++ 编写的，否则这类对象既不会被初始化，也不会被销毁。由于这种静态初始化和销毁的方法很常见，如果你用 C++ 编写软件系统的任何部分，都应该尽量用 C++ 编写 main。

有时候，用 C 编写 main 似乎更合理——比如说，如果程序的大部分是 C，而 C++ 只是一个支持库。尽管如此，C++ 库很可能包含静态对象（如果现在没有，将来很可能会有——参见 Item 32），因此如果可能，用 C++ 编写 main 仍然是个好主意。不过，这并不意味着你需要重写 C 代码。只需将你用 C 编写的 main 重命名为 realMain，然后让 C++ 版本的 main 调用 realMain：

```cpp
extern "C"
int realMain(int argc, char *argv[]);     // implement this
                                              // function in C

int main(int argc, char *argv[])          // write this in C++
{
    return realMain(argc, argv);
}
```

如果你这样做，最好在 main 上方加上一条注释，说明正在发生什么。

如果你无法用 C++ 编写 main，那就有问题了，因为没有其他可移植的方法可以确保静态对象的构造函数和析构函数被调用。这并不意味着一切都完了，只是意味着你需要多花些力气。编译器厂商都非常熟悉这个问题，因此几乎所有厂商都提供某种超越语言层面的机制来启动静态初始化和静态销毁过程。要了解这在你的编译器中如何工作，请查阅编译器的文档或联系其厂商。

#### 动态内存分配

这就引出了动态内存分配。一般规则很简单：程序的 C++ 部分使用 new 和 delete（参见 Item 8），而程序的 C 部分使用 malloc（及其变体）和 free。只要通过 delete 释放由 new 分配的内存，并通过 free 释放由 malloc 分配的内存，一切就都没问题。然而，在通过 new 分配的指针上调用 free 会导致未定义行为，对通过 malloc 分配的指针调用 delete 也是如此。因此，唯一需要记住的是，要严格地将你的 new 和 delete 与 malloc 和 free 分开。

说起来容易做起来难。考虑一下 strdup 函数，它虽在 C 和 C++ 标准中都不是标准函数，但却广泛可用：

```
char * strdup(const char *ps); // return a copy of the
// string pointed to by ps
```

为了避免内存泄漏，strdup 内部分配的内存必须由 strdup 的调用者释放。但是，内存该如何释放呢？使用 delete？还是调用 free？如果你调用的 strdup 来自 C 库，那就是后者。如果它是为 C++ 库编写的，那很可能是前者。因此，调用 strdup 后需要做什么，不仅因系统而异，还因编译器而异。为了减少此类可移植性问题，请尽量避免调用那些既不在标准库中（参见 Item 35），也在大多数计算平台上没有稳定形式的函数。

#### 数据结构兼容性

这终于把我们带到了在 C++ 和 C 程序之间传递数据的话题。不可能让 C 函数理解 C++ 特性，因此两种语言之间的交流必须局限于 C 能够表达的概念。由此可见，没有可移植的方法可以将对象或指向成员函数的指针传递给用 C 编写的例程。不过，C 确实理解普通指针，因此只要你的 C++ 和 C 编译器生成兼容的输出，两种语言中的函数就可以安全地交换指向对象的指针和指向非成员或静态函数的指针。当然，


结构体和内置类型（例如 ints、chars 等）的变量也可以自由跨越 C++/C 边界。

因为 C++ 中 `struct` 的布局规则与 C 一致，可以安全地假设：同时符合两种语言的结构体定义，会被两种编译器以相同的方式布局。此类结构体可以在 C++ 和 C 之间安全地来回传递。如果你向 C++ 版本的结构体添加 `non-virtual` 函数，其内存布局不应改变，因此仅包含非虚函数的结构体（或类）对象，应与那些结构体定义仅缺少成员函数声明的 C 语言对应物兼容。添加 `virtual` 函数就宣告游戏结束，因为向类添加虚函数会导致该类型的对象使用不同的内存布局（参见 Item 24）。让结构体继承自另一个结构体（或类）通常也会改变其布局，因此带有基础结构体（或类）的结构体也不适合与 C 函数交换。

从数据结构角度来看，结论如下：只要这些结构体的定义在 C++ 和 C 中都符合规范，就可以安全地将数据结构从 C++ 传递到 C，也可以从 C 传递到 C++。向与 C 兼容的 C++ 结构体版本添加非虚成员函数，可能不会影响其兼容性，但对结构体的几乎任何其他更改都会影响兼容性。

#### 摘要

- 确保 C++ 和 C 编译器生成兼容的目标文件。
- 将由两种语言使用的函数声明为 `extern "C"`。
- 如果可能，请用 C++ 编写 `main`。
- 总是将 `delete` 与 `new` 分配的内存配对；总是将 `free` 与 `malloc` 分配的内存配对。
- 限制在两种语言之间传递的内容，仅限于在 C 下可编译的数据结构；C++ 版本的结构体可以包含非虚成员函数。

### 项目 35：熟悉语言标准。

自 1990 年出版以来，《带注释的 C++ 参考手册》（参见第 285 页）一直是需要了解 C++ 包含哪些内容和不包含哪些内容的程序员的权威参考。自 ARM（如人们亲切地称呼它）问世以来，负责标准化该语言的 ISO/ANSI 委员会以大大小小的方式（主要是扩展）改变了该语言。作为权威参考，ARM 已不再足够。

ARM 之后对 C++ 的更改显著影响了优秀程序的编写方式。因此，C++ 程序员有必要熟悉标准规定的 C++ 与 ARM 所描述的 C++ 之间的主要差异。

C++ 的 ISO/ANSI 标准是供应商在实现编译器时会查阅的内容，是作者在准备书籍时会检查的内容，也是程序员在寻找关于 C++ 问题的权威答案时会查找的内容。自 ARM 以来，C++ 最重要的更改如下：

- **已添加新功能：** RTTI、命名空间、bool、mutable 和 explicit 关键字、为枚举重载运算符的能力，以及在类定义中初始化常量整型静态类成员的能力。

- **模板已扩展：** 现在允许成员模板，强制模板实例化有标准语法，函数模板现在允许非类型参数，类模板本身可以用作模板参数。

- **异常处理已改进：** 编译期间对异常规范的检查更加严格，unexpected 函数现在可以抛出 bad_exception 对象。

- **内存分配例程已修改：** 已添加 operator new[] 和 operator delete[]，如果无法分配内存，new/new[] 运算符现在可以抛出异常，并且现在有 new/new[] 运算符的替代版本，在分配失败时返回 0。

- 已添加新的强制转换形式：static_cast、dynamic_cast、const_cast 和 reinterpret_cast。

- 语言规则已改进：虚函数的重定义不再需要具有与其重定义的函数完全匹配的返回类型，并且临时对象的生存期已被精确定义。

几乎所有这些更改都在《C++ 的设计与演化》（参见第 285 页）中有所描述。当前的 C++ 教材（1994 年之后编写的）也应该包含这些内容。（如果你发现某本教材没有包含，请拒绝它。）此外，《更多高效 C++》（即本书）包含了如何使用这些新功能中大多数功能的示例。如果你对列表中的某项感到好奇，可以尝试在索引中查找。

C++ 本身的变化与标准库所发生的变化相比微不足道。此外，标准库的演进不如语言的演进得到广泛宣传。例如，《C++ 的设计与演化》几乎未提及标准库。那些确实讨论库的书籍有时已经过时，因为库在 1994 年发生了相当大的变化。

标准库的功能可以分为以下几个一般类别：

- **对标准 C 库的支持。** 别担心，C++ 仍然记得自己的根源。一些小的调整使 C++ 版本的 C 库符合 C++ 更严格的类型检查，但就所有实际目的而言，你了解并喜爱（或讨厌）的关于 C 库的一切，在 C++ 中继续可以被了解和喜爱（或讨厌）。

- **对字符串的支持。** 作为标准 C++ 库工作组的主席，Mike Vilot 被告知：“如果没有标准字符串类型，街头就会流血！”（有些人太情绪化了。）冷静下来，收起那些斧头和截断操作——标准 C++ 库有字符串。

- **对本地化的支持。** 不同文化使用不同的字符集，并在显示日期和时间、排序字符串、打印货币值等方面遵循不同的惯例。标准库中的本地化支持有助于开发适应此类文化差异的程序。

- **对 I/O 的支持。** iostream 库仍然是 C++ 标准的一部分，但委员会对它进行了一些修改。虽然一些类已被消除（尤其是 iostream 和 fstream）和一些已被替换（例如，基于字符串的 stringstreams 取代了基于 char* 的 strstreams，后者现已弃用，标准 iostream 类的基本功能与多年来存在的实现相似。

- **对数值应用的支持。** 复数长期以来一直是 C++ 教材示例的主流，终于被纳入标准库。此外，库中包含限制别名的特殊数组类（valarrays）。这些数组比内置数组更适合进行更激进的优化，尤其是在多处理器架构上。库还提供了一些常用的数值函数，包括部分和和相邻差。

- **对通用容器和算法的支持。** 标准 C++ 库中包含一组类和函数模板，统称为标准模板库（STL）。STL 是标准 C++ 库中最具革命性的部分。我将在下面总结其功能。

不过，在描述 STL 之前，我必须先说明你需要知道的标准 C++ 库的两个特性。

首先，库中几乎所有东西都是 *模板*。在这本书中，我可能提到过标准字符串类，但实际上不存在这样的类。相反，有一个名为 `basic_string` 的类模板，表示字符序列，该模板将构成序列的字符类型作为参数。这允许字符串由 chars、wide chars、Unicode chars 等组成。

我们通常认为的字符串类实际上是模板实例化 `basic_string<char>`。由于其使用非常普遍，标准库提供了一个 typedef：

```
typedef basic_string<char> string;
```

即便如此，这也掩盖了许多细节，因为 `basic_string` 模板接受三个参数；除了第一个之外，所有参数都有默认值。要 *真正* 理解 `string` 类型，你必须面对 `basic_string` 的这个完整、未经删减的声明：

```
template<class charT,
 class traits = char_traits<charT>,
 class Allocator = allocator<charT> >
 class basic_string;
```

你不需要理解这些天书就可以使用 `string` 类型，因为尽管 `string` 是来自地狱的模板实例化的 typedef，但它的行为就像一个不起眼的非模-


typedef 让它看起来像的那个类。只要在脑海角落记住这样一个事实：如果你需要自定义字符串中字符的类型，或者想要微调这些字符的行为，或者想要掌控字符串内存分配的方式，basic_string 模板都允许你做这些事情。

在 string 类型设计中采用的方法——将其泛化并将泛化形式化为模板——在标准 C++ 库中反复出现。IOstreams？它们是模板；类型参数定义了构成流的字符类型。复数？也是模板；类型参数定义了数字各分量的存储方式。Valarrays？模板；类型参数指定了每个数组中包含的内容。当然，STL 几乎完全由模板组成。如果你对模板还不熟悉，现在正是开始朝着这个目标取得实质性进展的绝佳时机。

关于标准库需要知道的另一件事是，它包含的几乎所有内容都位于命名空间 std 内。若要在不显式限定名称的情况下使用标准库中的内容，你需要使用 using 指令或（更推荐）using 声明。幸运的是，当你 #include 适当的头文件时，这种语法上的琐事会自动得到处理。

## The Standard Template Library

标准 C++ 库中最大的新闻是 STL，即标准模板库。（由于 C++ 库中几乎所有内容都是模板，STL 这个名称并不特别具有描述性。尽管如此，这是库中容器和算法部分的名称，所以不管名字好不好，这就是我们所使用的。）

STL 很可能会影响许多——或许是大多数——C++ 库的组织方式，因此熟悉其一般原则很重要。这些原则并不难理解。STL 基于三个基本概念：容器、迭代器和算法。容器保存对象的集合。迭代器是类指针的对象，让你能够像使用指针遍历内置数组一样遍历 STL 容器。算法是作用于 STL 容器并使用算法来帮助完成工作的函数。

要理解 STL 的世界观，最简单的方法是提醒自己 C++（和 C）中关于数组的规则。我们真正需要知道的其实只有一条规则：指向数组的指针可以合法地指向数组中的任何元素，或者指向数组末尾之后的一个元素。如果指针指向数组末尾之后的元素，它只能与其他指向该数组的指针进行比较：解引用它的结果是未定义的。

我们可以利用这条规则来编写一个在数组中查找特定值的函数。对于整数数组，我们的函数可能如下所示：

```
int * find(int *begin, int *end, int value)
{
    while (begin != end && *begin != value) ++begin;
    return begin;
}
```

该函数在 begin 和 end 之间的范围内查找 value（不包括 end——end 指向数组末尾之后的一个元素），并返回指向数组中 value 第一次出现位置的指针；如果未找到，则返回 end。

返回 end 似乎是一种奇怪的方式来表示搜索无果。0（空指针）难道不是更好吗？当然，null 看起来更自然，但这并不使其“更好”。find 函数必须返回某个独特的指针值来指示搜索失败，为此目的，end 指针和空指针一样好。此外，正如我们很快将看到的，end 指针比空指针更好地推广到其他类型的容器。

坦率地说，这可能不是你编写 find 函数的方式，但这并不不合理，而且它推广得惊人地好。如果你跟上了这个简单的示例，你就掌握了 STL 所基于的大部分思想。

你可以这样使用 find 函数：

```
int values[50];
...
int *firstFive = find(values,
                      values+50,    // search the range
                      5);           // values[0] - values[49]
                                      // for the value 5
if (firstFive != values+50) {       // did the search succeed?
    ...                             // yes
}
else {
    ...                             // no, the search failed
}
```

你也可以使用 find 来搜索数组的子范围：

```
int *firstFive = find(values,
                      values+10,   // values[0] - values[9]
                      5);          // for the value 5

int age = 36;
...
int *firstValue = find(values+10,   // search the range
                       values+20,   // values[10] - values[19]
                       age);        // for the value in age
```

find 函数本身并没有什么限制其仅适用于 int 数组的东西，所以它实际上应该是一个模板：

```
template<class T>
T * find(T* begin, T *end, const T& value)
{
    while (begin != end && *begin != value) ++begin;
    return begin;
}
```

在转换为模板时，请注意我们如何将 value 从按值传递改为按常量引用传递。这是因为现在我们传递的是任意类型，必须考虑按值传递的开销。每个按类型传递的参数在每次调用函数时都会调用一次参数的构造函数和析构函数。我们通过使用按引用传递来避免这些开销，这不涉及对象的构造或析构。

这个模板不错，但可以进一步泛化。看看 begin 和 end 上的操作。使用的只有不等性比较、解引用、前置递增（参见 Item 6）和复制（用于函数的返回值——参见 Item 19）。这些都是我们可以重载的操作，所以为什么要将 find 限制为使用指针呢？为什么不允许任何支持这些操作的对象在指针之外也能被使用呢？这样做将使 find 函数摆脱指针操作的内置含义。例如，我们可以为链表定义一个类指针对象，其前置递增运算符将我们移动到列表中的下一个元素。

这就是 STL 迭代器背后的概念。迭代器是为与 STL 容器一起使用而设计的类指针对象。它们与 Item 28 中的智能指针是近亲，但智能指针在功能上往往比 STL 迭代器更雄心勃勃。然而，从技术角度来看，它们是使用相同的技术实现的。

秉持将迭代器视为类指针对象的观念，我们可以用迭代器替换 find 中的指针，从而将 find 重写如下：

```
template<class Iterator, class T>
Iterator find(Iterator begin, Iterator end, const T& value)
{
    while (begin != end && *begin != value) ++begin;
    return begin;
}
```

恭喜！你刚刚编写了标准模板库的一部分。STL 包含几十种与容器和迭代器一起工作的算法，find 就是其中之一。

STL 中的容器包括 bitset、vector、list、deque、queue、priority_queue、stack、set 和 map，你可以将 find 应用于这些容器类型中的任何一种。

```
list<char> charList; // create STL list object
// for holding chars
...
// find the first occurrence of 'x' in charList
list<char>::iterator it = find(charList.begin(),
                               charList.end(),
                               'x');
```

“哇！，我听到你喊道。”“这跟上面数组示例中的完全不一样！”啊，但它确实一样；你只需要知道该寻找什么。

要为 list 对象调用 find，你需要找到指向列表第一个元素和指向列表最后一个元素之后一个位置的迭代器。如果没有 list 类的帮助，这是一项困难的任务，因为你不知道列表是如何实现的。幸运的是，list（像所有 STL 容器一样）通过提供成员函数 begin 和 end 来满足这一需求。这些成员函数返回你需要的迭代器，正是这些迭代器被传递给上面 find 的前两个参数。

当 find 完成时，它返回一个迭代器对象，指向找到的元素（如果有的话）或 charList.end()（如果没有的话）。

因为你对 list 的实现一无所知，你也对列表中的迭代器如何实现一无所知。那么，你怎么知道 find 返回什么类型的对象呢？同样，list 类像所有 STL 容器一样来解围：它提供了一个 typedef，iterator，它是列表中迭代器的类型。由于 charList 是 char 的列表，因此这样的列表中迭代器的类型是 list<char>::iterator，这就是上面示例中使用的类型。（每个 STL 容器类实际上定义了两种迭代器类型，iterator 和 const_iterator。前者表现得像普通指针，后者表现得像指向常量的指针。）





与其他 STL 容器一样，完全可以采用同样的方法。此外，C++ 指针就是 STL 迭代器，因此原始数组示例也适用于 STL 查找函数：

```
int values[50];
...
int *firstFive = find(values, values+50, 5); // fine, calls
// STL find
```

从本质上讲，STL 非常简单。它只是一组遵循一套约定的类和函数模板。STL 集合类提供诸如 begin 和 end 之类的函数，这些函数返回由类定义类型的迭代器对象。STL 算法函数通过在 STL 集合上使用迭代器对象来遍历对象集合。STL 迭代器的行为类似于指针。事情真的就这么简单。没有庞大的继承层次结构，没有虚函数，没有那些东西。只是一些类和函数模板，以及它们都遵循的一套约定。

这引出了另一个启示：STL 是可扩展的。你可以将自己的集合、算法和迭代器添加到 STL 家族中。只要遵循 STL 约定，标准 STL 集合就能与你的算法协同工作，你的集合也能与标准 STL 算法协同工作。当然，你的模板不会成为标准 C++ 库的一部分，但它们将基于相同的原则构建，并且同样可重用。

C++ 库的内容远比我在这里描述的要多。要有效地使用该库，你需要了解的内容比我这里能概括的更多；要编写自己的 STL 兼容模板，你也需要了解更多关于 STL 约定的内容。标准 C++ 库远比 C 库丰富，花时间熟悉它是非常值得的。此外，该库所体现的设计原则——即通用性、可扩展性、可定制性、效率和可重用性——本身也非常值得学习。通过研究标准 C++ 库，你不仅能增加对可用于软件的现成组件的了解，还能学会如何更有效地应用 C++ 特性，并获得如何设计更好库的见解。

## 推荐阅读

如果你对 C++ 信息的渴望仍未得到满足，请放心，还有更多——更多。在接下来的章节中，我将提出关于 C++ 进一步阅读的推荐。不言而喻，此类推荐既是主观的也是有选择的，但考虑到我们生活在一个多事之秋的时代，说出来大概也是个好主意。

### 书籍

关于 C++ 的书籍有成百上千本，新书层出不穷。我没有看过所有这些书，更不用说读过了，但我的经验是，有些书非常好，而有些书，嗯，有些书就不怎么样。

以下是我在 C++ 软件开发方面有疑问时会查阅的书单。我相信还有其他好书，但这些是我使用的、真正可以推荐的书。

一个很好的起点是阅读描述语言本身的书籍。除非你对官方标准文档的细微差别至关重要，否则我也建议你这样做。

- *C++ 注释参考手册*，Margaret A. Ellis 和 Bjarne Stroustrup 著，Addison-Wesley，1990 年，ISBN 0-201-51459-1。
- *C++ 的设计与演化*，Bjarne Stroustrup 著，Addison-Wesley，1994 年，ISBN 0-201-54330-3。

这些书不仅描述了语言的内容，还解释了设计决策背后的理由——这是你在官方标准文档中找不到的。*C++ 注释参考手册*现在已经不完整（自出版以来已添加了几个语言特性——参见第 35 条），在某些情况下也已过时，但它仍然是语言核心部分（包括模板和异常）的最佳参考。*C++ 的设计与演化*涵盖了*C++ 注释参考手册*中缺失的大部分内容；它唯一缺少的是对标准模板库的讨论（同样，参见第 35 条）。这些书不是教程，而是参考书，但如果不理解这些书中的内容，你就无法真正理解 C++。

如需了解语言、标准库及其应用的更通用参考，没有比 C++ 之父所著的书更好的选择了：

*C++ 程序设计语言（第三版）*，Bjarne Stroustrup 著，Addison-Wesley，1997 年，ISBN 0-201-88954-4。

Stroustrup 从 C++ 诞生之初就深度参与了其设计、实现、应用和标准化工作，他可能比任何人都更了解这门语言。他对语言特性的描述读起来晦涩难懂，但这主要是因为其中包含了大量信息。关于标准 C++ 库的章节对现代 C++ 的这一关键方面提供了良好的入门介绍。

如果你准备超越语言本身，并有兴趣了解如何有效地应用它，你可以考虑我关于该主题的第一本书：

*高效 C++，第三版：改进程序和设计的 55 种具体方法*，Scott Meyers 著，Addison-Wesley，2005 年，ISBN 0-321-33487-6。

那本书的组织方式与此书类似，但涵盖了不同的（可以说更基础的）材料。

一本与我的《高效 C++》一书水平大致相当，但涵盖不同主题的书是

*C++ 策略与战术*，Robert Murray 著，Addison-Wesley，1993 年，ISBN 0-201-56382-7。

Murray 的书在模板设计基础方面尤其出色，他为此专门用了两章。他还包含了一章关于从 C 开发迁移到 C++ 开发这一重要主题的内容。我关于引用计数的大部分讨论（参见第 29 条）都基于 C++ 策略与战术中的思想。

如果你是那种喜欢通过阅读代码来学习正确编程技巧的人，那么这本书适合你：

C++ 编程风格，Tom Cargill 著，Addison-Wesley，1992 年，ISBN 0-201-56365-7。

本书的每一章都以一些已发布的 C++ 软件开头，作为如何正确做某事的示例。Cargill 随后对每个程序进行解剖——不，是严厉抨击——找出可能的问题点、糟糕的设计选择、脆弱的实现决策以及纯粹错误的地方。然后他迭代地重写每个示例以消除弱点，到完成时，他产生的代码更加健壮、更易于维护、更高效、更具可移植性，并且仍然满足原始问题规范。任何使用 C++ 编程的人都应该注意这本书的教训，但对于参与代码检查的人来说，这尤其重要。

Cargill 在 C++ 编程风格中未讨论的一个主题是异常。然而，他在以下文章中将批判性目光投向了这一语言特性，该文章展示了编写异常安全代码比大多数程序员意识到的更加困难：

> "异常处理：一种虚假的安全感"，C++ Report，第 6 卷，第 9 期，1994 年 11 月 - 12 月，第 21-24 页。

如果你正在考虑使用异常，请在继续之前阅读这篇文章。如果你无法查阅 C++ Report 的过刊，可以在 Addison-Wesley 的互联网站点上找到这篇文章。万维网 URL 是 http://www.awl.com/cp/mec++.html。

一旦你掌握了 C++ 的基础知识并准备开始突破极限，就必须熟悉

高级 C++：编程风格与惯用法，James Coplien 著，Addison-Wesley，1992 年，ISBN 0-201-54855-0。

我通常称这本书为"the LSD book"，因为它是紫色的，而且会开阔你的思维。Coplien 涵盖了一些直观的材料，但其重点实际上是向你展示如何在 C++ 中做那些你本不应该能做的事情。你想在对象之上构建对象？他会教你怎么做。你想绕过强类型？他会给你一个方法。你想在程序运行时向类添加数据和函数？他会解释怎么做。大多数时候，你会想要避开他描述的技术，但有时它们正好能为你面临的棘手问题提供所需的解决方案。此外，仅仅看看其中的内容就很有启发性。




用C++可以做各种各样的事情。这本书可能会让你感到畏惧，也可能会让你眼花缭乱，但读完之后，你再也不会以同样的眼光看待C++了。

如果你与C++库的设计和实现有任何关系，那么忽略
*设计与编写可重用的C++*，马丁·D·卡罗尔和玛格丽特·A·埃利斯 著，艾迪生-韦斯利，1995年。ISBN 0-201-51284-X。
将是不明智的。

卡罗尔和埃利斯讨论了库设计与实现的许多实际方面，而这些方面恰恰是其他人所忽视的。优秀的库应该小巧、快速、可扩展、易于升级、在模板实例化时优雅、功能强大且健壮。不可能针对每一项属性都进行优化，因此必须在某些方面改进库的同时牺牲其他方面，从而进行权衡。*设计与编写可重用的C++* 审视了这些权衡，并就如何进行权衡提供了切实可行的建议。

无论你是否为科学和工程应用编写软件，都值得自己看看
*科学与工程C++*，约翰·J·巴顿和李·R·纳克曼 著，艾迪生-韦斯利，1994年。ISBN 0-201-53393-6。

本书的第一部分为FORTRAN程序员讲解C++（这可不是一件令人羡慕的任务），但后半部分涵盖了几乎在任何领域都适用的技术。书中关于模板的详尽材料堪称革命性；这可能是目前可获得的最先进的材料，而且我怀疑，当你见过这些作者用模板创造的奇迹后，你就再也不会把模板仅仅视为加强版的宏了。

最后，面向对象软件开发中新兴的模式学科（参见第123页）在
*设计模式：可复用面向对象软件的基础*，埃里希·伽马、理查德·赫尔姆、拉尔夫·约翰逊和约翰·弗利西德斯 著，艾迪生-韦斯利，1995年。ISBN 0-201-63361-2。中描述。

本书概述了模式背后的理念，但其主要贡献是一份包含23种基本模式的目录，这些模式在许多应用领域都很有用。浏览这些页面，几乎肯定会发现某个你过去不得不自己发明的模式，而当你找到它时，几乎可以肯定会发现书中的设计优于你自己想出的临时方案。这里的模式名称已经成为面向对象设计新兴词汇的一部分；不了解这些名称可能很快就会妨碍你与同事沟通。本书的一个特别优势是，它强调以一种能够优雅容纳未来演变的方式设计和实现软件（参见条目32和33）。

## 推荐阅读

《设计模式》也有CD-ROM版本：
设计模式CD：可复用面向对象软件的基础。埃里希·伽马、理查德·赫尔姆、拉尔夫·约翰逊和约翰·弗利西德斯 著。艾迪生-韦斯利，1998年。ISBN 0-201-63498-8。

## 杂志

对于硬核C++程序员来说，这个城里实际上只有一家：
C++ Report，SIGS Publications，纽约，纽约。

该杂志有意决定摆脱其“仅限C++”的根源，但对领域和系统特定编程问题的更多报道本身就很有价值，而关于C++的材料，即使偶尔有点深奥，仍然是目前最好的资料。

如果你更习惯使用C而非C++，或者觉得C++ Report的材料过于极端而无用，你可能会发现这本杂志的文章更符合你的口味：
C/C++ Users Journal，Miller Freeman, Inc.，堪萨斯州，劳伦斯。

正如其名称所示，这本杂志同时涵盖C和C++。其中关于C++的文章往往假设读者的背景比C++ Report中的文章要薄弱。此外，编辑部对作者的控制比Report更严，因此杂志中的材料往往相对主流。这有助于过滤掉极端边缘的想法，但也限制了你接触真正前沿技术的机会。

† 截至2008年1月，这两本杂志均已停刊。目前没有广泛发行的专门针对C++的纸质出版物。

## Usenet新闻组

有三个Usenet新闻组专门讨论C++。通用的随意发言新闻组是comp.lang.c++。那里的帖子内容从对高级编程技术的详细解释，到热爱或憎恨C++者的牢骚和抱怨，再到全世界本科生为他们拖延到太晚才去做的作业寻求帮助，应有尽有。该新闻组的帖子量极大。除非你手头有大量空闲时间，否则你会想要使用一个过滤器来帮助区分精华与糟粕。找一个好的过滤器——糟粕多得很。

1995年11月，创建了comp.lang.c++的受管理版本。名为comp.lang.c++.moderated的新闻组也旨在进行C++及相关问题的一般讨论，但管理员的目标是剔除特定于实现的问题和评论、涵盖在详尽在线FAQ（“常见问题解答”列表）中的问题、吵架和其他大多数C++从业者不太感兴趣的事情。

一个更专注的新闻组是comp.std.c++，专门讨论C++标准本身。这个群体中“语言律师”众多，但如果你关于C++的刁钻问题在其他可用参考资料中得不到解答，这里是个不错的去处。该新闻组受管理，因此信噪比相当高；你在这里看不到任何寻求作业帮助的恳求。

## auto_ptr的实现

条目9、10、26、31和32证明了auto_ptr模板的非凡实用性。不幸的是，目前很少有编译器随附“正确”的实现。条目9和28勾勒出你如何自己编写一个的思路，但在着手实际项目时，拥有比草图更多的内容总是件好事。

下面是auto_ptr实现的两种呈现方式。第一种呈现方式记录了类接口，并在类定义之外实现所有成员函数。第二种在类定义内部实现每个成员函数。从风格上看，第二种呈现方式不如第一种，因为它未能将类接口与其实现分开。然而，auto_ptr产生简单的类，第二种呈现方式比第一种更清晰地体现了这一点。

以下是带有文档化接口的auto_ptr：

```
template<class T>
class auto_ptr {
public:
    explicit auto_ptr(T *p = 0); // see Item 5 for a
    // description of "explicit"

    template<class U>
    auto_ptr(auto_ptr<T>& rhs); // copy constructor (member
    // template (see Item 28):
    // initialize a new auto_ptr
    // with any compatible
    // auto_ptr

    ~auto_ptr();

    template<class U>
    auto_ptr& operator=(auto_ptr<U>& rhs); // assignment operator
    // member template (see
    // Item 28): assign from any
    // compatible auto_ptr
};
```

这主要是因为auto_ptr的规范多年来一直是一个移动目标。最终规范直到1997年11月才被采纳。有关详细信息，请参阅本书WWW站点上的auto_ptr信息（参见第8页）。请注意，此处描述的auto_ptr省略了官方版本中存在的一些细节，例如auto_ptr位于std命名空间中（参见条目35）以及其成员函数承诺不抛出异常。

## auto_ptr的实现

```
T& operator*() const;       // see Item 28
T* operator->() const;      // see Item 28
T* get() const;             // return value of current
                             // dumb pointer
T* release();               // relinquish ownership of
                             // current dumb pointer and
                             // return its value
void reset(T* p = 0);       // delete owned pointer;
                             // assume ownership of p
private:
  T* pointee;
  template<class U>
  friend class auto_ptr<U>;   // friends of one another
};

template<class T>
inline auto_ptr<T>::auto_ptr(T* p)
  : pointee(p)
{ }

template<class T>
template<class U>
inline auto_ptr<T>::auto_ptr(auto_ptr<U>& rhs)
  : pointee(rhs.release())
{ }

template<class T>
inline auto_ptr<T>::~auto_ptr()
{ delete pointee; }

template<class T>
template<class U>
inline auto_ptr<T>& auto_ptr<T>::operator=(auto_ptr<U>& rhs)
{
  if (this != &rhs) reset(rhs.release());
  return *this;
}

template<class T>
inline T& auto_ptr<T>::operator*() const
{ return *pointee; }

template<class T>
inline T* auto_ptr<T>::operator->() const
{ return pointee; }

template<class T>
inline T* auto_ptr<T>::get() const
{ return pointee; }




```cpp
template<class T>
inline T* auto_ptr<T>::release()
{
    T *oldPointee = pointee;
    pointee = 0;
    return oldPointee;
}

template<class T>
inline void auto_ptr<T>::reset(T *p)
{
    if (pointee != p) {
        delete pointee;
        pointee = p;
    }
}
```

这里是 auto_ptr 中在类定义里定义的所有函数。如你所见，这里并没有什么高深莫测的东西：

```cpp
template<class T>
class auto_ptr {
public:
    explicit auto_ptr(T *p = 0) : pointee(p) {}
    template<class U>
    auto_ptr(auto_ptr<U>& rhs) : pointee(rhs.release()) {}
    ~auto_ptr() { delete pointee; }
    template<class U>
    auto_ptr& operator=(auto_ptr<U>& rhs)
    {
        if (this != &rhs) reset(rhs.release());
        return *this;
    }
    T& operator*() const { return *pointee; }
    T* operator->() const { return pointee; }
    T* get() const { return pointee; }
    T* release()
    {
        T *oldPointee = pointee;
        pointee = 0;
        return oldPointee;
    }
    void reset(T *p = 0)
    {
        if (pointee != p) {
            delete pointee;
            pointee = p;
        }
    }
private:
    T *pointee;
    template<class U> friend class auto_ptr<U>;
};
```

如果你的编译器尚不支持 explicit，你可以安全地将其 #define 掉。

这不会让 auto_ptr 功能变弱，但会使其稍微不那么安全。详情请参见第 5 条。

如果你的编译器不支持成员模板，可以使用第 28 条中描述的非模板 auto_ptr 拷贝构造函数和赋值运算符。这会让你的 auto_ptr 使用起来不那么方便，但遗憾的是，无法模拟成员模板的行为。如果成员模板（或其他语言特性）对你很重要，请告知你的编译器厂商。客户越多地要求新的语言特性，厂商实现它们的速度就越快。

## 总索引

本索引收录本书中的所有内容，除了我用作示例的类、函数和模板。如果你要查找我用作示例的某个特定类、函数或模板的引用，请翻到第 313 页开始的索引。其他所有内容，这里都是查找的地方。特别是，标准 C++ 库中的类、函数和模板（例如 string、auto_ptr、list、vector 等）均在此处索引。

大多数运算符都列在 operator 项下。例如，operator<< 列在 operator<< 下，而不是列在 << 下，等等。但是，名称是单词或类单词的运算符（例如 new、delete、sizeof、const_cast 等）列在相应的单词项下（例如 new、delete、sizeof、const_cast 等）。

new 的示例用法和不太为人知的语言特性均索引于“示例用法”项下。

- **在 A 之前**
- #define 294
- ?. 与 if/then 56
- cplusplus 273
- --> 与 -> " > " 29
- 80-20 法则 79, 82-85, 106
- 90-10 法则 xi, 82
- **A**
- 中止
  - 与 assert 167
  - 与对象销毁 72
  - 与 terminate 的关系 72
- 抽象类
  - 与继承 258-270
  - 绘制 5
  - 识别 267, 268
  - 从具体类转换 266-269
- 抽象混入基类 154
- 抽象
  - 识别 267, 268
  - 有用的 267
- 访问声明 144
- 在运行时向类添加数据和函数 287
- Addison-Wesley 互联网站点 8, 287
- 用于确定对象位置的地址比较 180-182
- 取地址运算符 — 参见运算符
- 《高级 C++：编程风格与惯用法》287
- Adventure，典故 271
- 内存分配 — 参见内存分配
- 分摊计算成本 93-98
- 《C++ 参考手册（注释版）》277, 285
- ANSI/ISO 标准化委员会 59, 96, 256, 277
- APL 92
- 应用程序框架 234
- bool 3-4
- C++ 风格的强制类型转换 15-16
- const 静态数据成员 141
- explicit 28-31
- 类内 using 声明 144
- 成员模板 294
- mutable 89-90
- 虚函数 121
- vtbls 235-251
- ARM 277
- 数组 new 42
- 数组和 auto_ptr 48
  - 与默认构造函数 19-21
  - 与继承 17-18
  - 与指针运算 17
- 关联式 236, 237
  - 动态的 96-98
  - 其内存分配 42-43
  - 多维的 213-217
  - 函数指针的 15, 113
  - 指针的，作为数组的替代品，作为对象数组的替代品 20
  - 指向其中的指针 280
  - 使用定位 new 进行初始化 20-21
- assert，与 abort 167
- 赋值运算符 — 参见 operator= 赋值
  - 在引用计数值类中 196
  - 混合类型 260, 261, 263-265
  - 指针和引用的 11
  - 部分的 259, 263-265
  - 通过指针 259, 260
- 关联数组 236, 237
- auto_ptr 49, 53, 57, 58, 137, 139, 162, 240, 257
  - 与堆数组 48
  - 与对象所有权 183
  - 与按引用传递 165
  - 与按值传递 164
  - 与防止资源泄漏 48, 58
  - 赋值 162-165
  - 拷贝 162-165
  - 实现 291-294

## B
- bad_alloc 类 70, 75
- bad_cast 类 70, 261, 262
- bad_exception 类 70, 77
- bad_typeid 类 70
- Barton, John J. 288
- 基类和 catch 子句 67
  - 与 delete 18
  - 用于计数对象 141-145
- BASIC 156, 213
- basic_string 类 279, 280
- begin_function 283
- 基准测试 80, 110, 111
- 最佳匹配 67
- 《圣经》，典故 235
- bitset 模板 4, 283
- 推荐书籍 285-289
- bool 3, 4
- 本书中的错误，报告 8
- 跳过构造函数 21
  - 与异常相关的开销 79
  - RTTI 信息 122
  - 智能指针的“智能” 171
  - 强类型 287
  - 虚基类 122
  - 虚函数 122

## C
- C 动态内存分配 275
- 函数和名称修饰 271
- 链接 272
- 迁移到 C++ 286
- 与 C++ 混合 270-276
- 标准库 278
- 《C 程序设计语言》36
- C 风格的强制类型转换 12, 90
- C++ 动态内存分配 275
- 从 C 迁移 286
- 与 C 混合 270-276
- 标准库 — 参见标准 C++ 库
- 《C++ 程序设计语言》286
- C++ 编程风格 287
- C++ Report 287, 289
- C++ 风格的强制类型转换 12-16
  - 近似 15-16
- C/C++ Users Journal 289
- C-str 287
- 回调 94-95, 98
- 回调函数 74-75, 79
- 《老实人》，典故 19
- Cargill, Tom 44, 287
- Carroll, Martin D. 288
- 强制类型转换
  - C++ 风格 12-16
  - C 风格 12, 90
  - 函数指针的 15, 242
  - 安全的 14
  - 用于移除 constness 或 volatile 13, 221
- catch 56
  - 与继承 67
  - 与临时对象 65
  - 按指针捕获 70
  - 按引用捕获 71
  - 按值捕获 70
  - 子句，检查顺序 67-68
  - 子句 vs. 虚函数 67
  - 另参见按值传递、按引用传递；以及按指针传递
- 为变化而设计 252-270
- char 与 string 对象 4
- 字符
  - Unicode 279
  - 宽字符 279
- Clancy — 参见 Urbano, Nancy L.
- 类
  - 抽象混入基类 154
  - 抽象类，绘制 5
  - 在运行时添加成员 287
  - 基类 — 参见基类
  - 具体类，绘制 5
  - 派生类 — 参见派生类
  - 设计 — 参见设计
  - 诊断类，在标准库中 66
  - 用于注册事物的类 250
  - 混入类 154
  - 修改，以及重新编译 234, 249
  - 嵌套类，与继承 197
  - 代理类 — 参见代理类
  - 类模板，特例化 175
  - 将具体类转换为抽象类 266-269
- 清理你的房间 85
- 客户端，定义 7
- CLOS 230
- COBOL 213, 272
- 代码重复 47, 54, 142, 204, 223, 224
- 通过智能指针模板和基类进行代码复用 211
- 通过标准库 5
- 代码，泛化 258
- 逗号运算符 — 参见运算符
- C++ 标准化委员会 — 参见 ANSI/ISO 标准化委员会
- comp.lang.c++ 289
- comp.lang.c++.moderated 289
- comp.std.c++ 290
- 比较地址以确定对象位置 150-152
- 欺骗编译器 241
- 复数 279, 280
- 具体类
  - 与继承 258–270
  - 绘制 5
  - 转换为抽象类 266–269
- 一致性
  - 在 +、-、+= 等之间 107
  - 在内置类型和用户定义类型之间 254
  - 在前缀和后缀 operator++ 与 operator-- 之间 34
  - 在真实和虚拟拷贝构造函数之间 126
- const 成员函数 89, 160, 218
- const 返回类型 33–34, 101
- const 静态数据成员，初始化 140
- const_cast 13, 14, 15, 37, 90
- const_iterator 类型 127, 283
- 常量指针 55–56
- 去除 constness 13, 221
- 在对象之上构造对象 287
- 构造函数
  - 与完全构造的对象 52
  - 与 malloc 39
  - 与内存泄漏 6
  - 与 operator new 39, 149–150
  - 与 operator new[] 43
  - 与引用 165
  - 与静态初始化 273
  - 作为类型转换函数 27–31
  - 跳过 21
  - 直接调用 39
  - 拷贝 — 参见拷贝构造函数
  - 默认 — 参见默认构造函数
  - 惰性 88–90
  - 防止与异常相关的资源泄漏 50–58
  - 私有 130, 137, 146
  - 受保护 142
  - 伪 — 参见伪构造函数
  - 目的 21
  - 与 new 运算符和 operator new 的关系 40
  - 单参数 25, 27–31, 177
  - 虚拟 — 参见虚拟构造函数
- 联系本书作者 8
- 容器 — 参见标准模板库
- 对象构造的上下文 136
- 约定
  - 与 STL 284
  - 对于 I/O 运算符 128
  - 本书中使用的 5–8
- 转换函数 — 参见类型转换函数
- 转换 — 参见类型转换
- Coplien, James 287
- 拷贝构造函数 146
  - 与带指针的类 200
  - 与异常 63, 68
  - 与非 const 参数 165
  - 与智能指针 205
  - 用于字符串 96
  - 虚拟 — 参见虚拟拷贝构造函数
- 拷贝对象和异常 68
  - 静态类型 vs. 动态类型 63
  - 抛出异常时 62–63
- 写时复制 190–194
- 计数对象实例化 141–145
- C 风格的强制类型转换 12
- ctor，定义 6
- 自定义内存管理 38–43

## D
- 数据成员
  - 在运行时添加 287
  - auto_ptr 58
  - 当 const 时的初始化 55–56
  - 当 static 时的初始化 140
  - 在多重继承下的复制 118–120
  - 静态的，在模板中 144
- 数据流语言 93
- Davis, Bette，典故 230
- 递减运算符 — 参见 operator--





### 默认构造函数
- 与数组 19-21
- 与模板 22
- 与虚基类 22
- 定义 19
- 无意义 23
- 19-22页的限制
- 何时/不应声明 19

### delete
- 与继承 18
- 与非new分配的内存 21
- 与非虚析构函数 256
- 与空指针 52
- 与对象 173
- 与智能指针 173
- 与 this 145, 152, 157, 197, 213
- 确定何时有效 152-157
- 另请参见 delete 运算符和所有权

### delete 运算符
- 37, 41, 173
- 与 operator delete[] 配合
- 与析构函数 43
- 与自由存储 new 42
- 与 this 145, 152, 157, 197, 213

### 已弃用的特性
- 7
- 访问声明符 144
- 文件作用域的静态量 246
- strstream 类 279

### deque 模板
- 283

### 派生类
- 与 catch 子句 67
- 与 delete 18
- 与 operator= 263
- 禁止 137

### 设计
- 与多重分派 235
- 为了变化而设计 252-270
- 类的设计 33, 133, 186, 227, 258, 268
- 函数位置的设计 244
- 库的设计 110, 113, 284, 288
- 表的设计 286
- 虚函数实现的设计 248
- 模式 123, 288

### 《C++的设计与演化》
- 278, 285

### 《设计模式：可复用面向对象软件的基础》
- 288

### 《设计与编写可复用的C++》
- 288

### 静态销毁
- 273-275

### 析构函数
- 与 delete 256
- 与异常 45
- 与完全构造的对象 52
- 与 longjmp 47
- 与内存泄漏 6
- 与 operator delete[] 43
- 与智能指针 205
- 与虚基类 205
- 私有 145
- 受保护 142, 147
- 伪析构函数 145, 146
- 纯虚 195, 265
- 虚 143, 254-257

### 确定指针是否可以被删除
- 152-157

### 确定对象是否在堆上
- 147-157

### 标准库的诊断类
- 66

### 分派
- 参见 多重分派

### 区分 operator[] 的左值和右值用法
- 87, 217-223

### domain_error 类
- 66

### 递增和递减的双重应用
- 33

### 双重分派
- 参见 多重分派

### dtor，定义
- 6

### 笨指针
- 159, 207

### 代码重复
- 47, 54, 142, 204, 223, 224

### 动态数组
- 96-98

### 动态类型 vs. 静态类型
- 5-6
- 与静态类型相比：在复制时 63

### dynamic_cast
- 5, 37, 261-262
- 与空指针 70
- 与虚函数 14, 156
- 近似 16
- 含义 14
- 获取指向对象开头的指针 155
- 转换为引用，失败 70
- 转换为 void* 156

## E

### 急切求值
- 86, 91, 92, 94, 98
- 转换为惰性求值 93

### Edelson, Daniel
- 179

### 《Effective C++》
- 5, 100, 286

### 效率
- 与赋值智能指针 163
- 与基准测试 110
- 与缓存命中率 98
- 与构造函数和析构函数 53
- 与复制智能指针 163
- 与封装智能
- 与封装 82
- 与枚举返回值 101
- 与内联 129
- 与库 110, 113
- 与维护 91
- 与多重继承 118-120
- 与对象大小 98
- 与运算符 new 和 delete 97, 113
- 与分页行为 98
- 与按指针传递 65
- 与按引用传递 65
- 与按值传递 65
- 与性能分析 84-85, 93
- 与引用计数 183, 211
- 与系统调用 97
- 与临时对象 99-101
- 与跟踪堆分配 153
- 与虚函数 113-118
- 与 vptrs 116, 256
- 与 vtbls 114, 256
- 分类 94-95, 98
- 类静态量 vs. 函数静态量 133
- 成本摊销 93-98
- 无意义默认构造函数的影响 23
- iostreams vs. stdio 110-112
- 定位瓶颈 83
- 手动方法 vs. 语言特性 122
- 与异常相关特性的开销 64, 70, 78-80
- 前缀 vs. 后缀递增和递减的开销 34
- 独立运算符 vs. 赋值版本的开销 108
- 预取 96-98
- 读取 vs. 写入引用计数对象 87, 217
- 空间 vs. 时间 98
- 各种语言特性开销摘要 121
- 虚函数 vs. 手动方法 121, 235
- 与语法便利性相比 108
- 另请参见 优化

### Ellis, Margaret A.
- 285, 288

### 模拟特性
- 参见 近似

### 封装
- 允许类实现发生变化 207
- 与效率 82

### end 函数
- 283

### 枚举
- 与运算符重载 277
- 作为类常量 141

### 求值
- 将急切求值转换为惰性求值 93
- 急切求值 86, 91, 92, 94, 98
- 惰性求值 85-93, 94, 98, 191, 219
- 过度急切 94-98
- 短路求值 35, 36

### 示例用法
- __cplusplus 273
- auto_ptr 48, 57, 138, 164, 165, 240, 247, 257
- const 指针 55
- const_cast 13, 90, 221
- dynamic_cast 14, 155, 243, 244, 261, 262
- 异常规范 70, 73, 74, 75, 77
- explicit 28, 291, 293
- find 函数 283
- 隐式类型转换运算符 25, 26, 49, 171, 175, 219, 225
- 类内 const 静态成员的初始化 140
- list_template 51, 124, 154, 283
- make_pair 模板 247
- map 模板 95, 238, 245
- 成员模板 176, 291, 292, 293
- mutable 88
- 命名空间 132, 245, 246, 247
- 使用继承的嵌套类 197
- operator delete 41, 155
- operator delete[] 21
- operator new 41, 155
- operator new[] 21
- operator>> 224
- operator->* (内置) 237
- pair 模板 246
- placement new 24, 40
- 指向成员的迭代器 236, 238
- 纯虚析构函数 154, 194
- 引用数据成员 219
- 虚函数的细化返回类型 126, 260
- reinterpret_cast 15
- setiosflags 111
- setprecision 111
- setw 99, 111
- 标准模板库 95, 125, 127, 155, 238, 247, 283, 284
- static_cast 12, 18, 21, 28, 29, 231
- typedef 231, 238, 245
- using 声明 133, 143
- vector 模板 11

### exception 类
- 66, 77

### 异常规范
- 72-78
- 优点 72
- 与回调函数 74-75
- 与分层设计 77
- 与库 76, 79
- 与模板 73-74
- 一致性检查 72
- 开销 73
- 混用有无异常规范的代码 73, 75

### exception ::what
- 70, 71

### 异常
- 287
- 与析构函数 45
- 与 operator new 52
- 与类型转换 66-67
- 与虚函数 79
- 在构造函数中导致资源泄漏 52
- 传递的选择 68
- 缺点 44
- 效率 63, 65, 78-80
- 强制复制 62-63
- 修改 throw 表达式 63
- 动机 44
- 优化 64
- 最近的修订 277
- 再次抛出 64
- 规范 — 参见 异常规范
- 标准 66, 70
- 意外 — 参见 意外异常
- 使用拷贝构造函数 63
- 用于指示常见条件 80
- 与 setjmp 和 longjmp 相比 45
- 另请参见 catch, throw

### explicit
- 28-31, 227, 294

### extern "C"
- 272-273

## F

### false this
- 89

### false
- 3

### Felix the Cat
- 123

### 取值并递增
- 32

### 惰性取值
- 87-90

### find 函数
- 283

### 首次适应
- 67

### 首次适应 I/O
- 112

### Forth
- 271

### FORTRAN
- 213, 215, 271, 288

### free
- 42, 275

### 法语，滥用
- 177, 185

### 避免友元
- 108, 131

### fstream 类
- 278

### 完全构造的对象
- 52

### 函数调用语义
- 35-36

### 函数
- 运行时添加 287
- C 语言，与名称修饰 271
- 回调 74-75, 79
- 用于类型转换 25-31
- 内联，在本书中 7
- 成员 — 参见 成员函数
- 成员模板 — 参见 成员模板
- 返回类型 — 参见 返回类型
- 虚 — 参见 虚函数

### 将来时编程
- 252-258

## G

### Gamma, Erich
- 288

### 垃圾回收
- 183, 212

### 泛化代码
- 258

### 德语，滥用
- 31

### 全局重载 operator new/delete
- 43, 153

### GUI 系统
- 49, 74-75

## H

### 《哈姆雷特》，典故
- 22, 70, 252

### 堆对象
- 参见 对象

### Helm, Richard
- 288

### vtbl 生成的启发式
- 115

## I

### 识别抽象
- 267, 268

### 惯用法
- 123

### 《伊利亚特》，荷马
- 87

### 实现
- 基于 += 等实现 + 107
- 库的实现 288
- 多重分派的实现 230-251
- 运算符 ++ 和 -- 的实现 34
- 按引用传递的实现 242
- 纯虚函数的实现 265
- 引用的实现 242
- RTTI 的实现 120-121
- 虚基类的实现 118-120
- 虚函数的实现 113-118

### 隐式类型转换运算符
- 参见 类型转换运算符

### 隐式类型转换
- 参见 类型转换

### 递增并取值
- 32

### 递增运算符
- 参见 operator++

### 数组索引
- 与继承 17-18
- 与指针运算 17

### 继承
- 与抽象类 258-270
- 与 catch 类 67
- 与具体类 258-270
- 与 delete 18
- 与模拟的 vtbls 248-249
- 与库 269-270
- 与嵌套类 197
- 与 operator delete 158
- 与 operator new 158
- 与私有构造函数和析构函数 137, 146
- 与智能指针 163, 173-179
- 与成员函数的类型转换 65
- 多重 — 参见 多重继承
- 私有 143

### 初始化
- 按需分页 88
- 通过 placement new 对数组进行初始化 20-21
- const 指针成员的初始化 55-56
- const 静态成员的初始化 140
- 模拟的 vtbls 的初始化 239-244, 249-251
- 函数静态量的初始化 133
- 对象的初始化 39, 237
- 指针的初始化 10
- 引用的初始化 10
- 顺序，在不同的翻译单元中 133
- 静态初始化 273-275

### 内联
- 与“虚”非成员函数 129


和函数静态变量 134
和返回值优化 104
和虚函数表生成 115
在本书中 7
实例化，模板 7
内部链接 134
免费 STL 实现的互联网站点 4
关于本书 8, 287
invalid_argument 类 66
iostream 类 278
iostreams 280
和固定格式 I/O 112
和运算符! 170
转换为 void* 168
与 stdio 对比 110-112
ISO 标准化委员会 — 参见 ANSI/ISO 标准化委员会
迭代器 283
和运算符-> 96
与指针对比 282, 284
另参见 标准模板库

## J

日语，不必要地使用 45
约翰逊，拉尔夫 288

## K

克尼汉，布莱恩·W. 36
柯克舰长，典故 79

## L

语言律师 290
拉丁语，不必要地使用 203, 252
懒构造 88-90
懒求值 85-93, 94, 191, 219
- 和对象依赖 92
- 从急切求值转换 93
- 在适当时 93, 98
懒加载 87-90
泄漏，内存 — 参见 内存泄漏
泄漏，资源 — 参见 资源泄漏
length_error 类 66
左操作数，定义 6
库和异常规范 75, 76, 79
- 设计与实现 110, 113, 284, 288
- 修改的影响 235
- 从中继承 269-270
C++ 标准库 — 参见 标准 C++ 库
临时对象的生存期 278
类型转换序列的限制 29, 31, 172, 175, 226
限制对象实例化 130-145
链接
- C 272
- 内部 134
链接器，和重载 271
Lisp 93, 230, 271
list 模板 4, 51, 124, 125, 154, 283
引用的区域设置 96, 97
本地化，标准 C++ 库中的支持 278
logic_error 类 66
longjmp 和析构函数 47 和 setjmp 与异常 45
LSD 287
左值，定义 217
欺骗编译器 241

## M

杂志，推荐 289
main 251, 273, 274
维护 57, 91, 107, 179, 211, 227, 253, 257, 270, 273
- 和迭代器 232
make_pair 247
malloc 39, 42, 275
- 和构造函数 39
- 和运算符 new 39
map 模板 4, 95, 237, 246, 283
成员数据 — 参见 数据成员

成员函数
- 和 C++ 与 C 结构体的兼容性 276
- const 89, 160, 218
- 通过代理调用 226
- 指针 240
成员初始化列表 58
- 和 ? : 与 if/then 对比 56
- 和 try 和 catch 56
成员模板 165
- 和智能指针赋值 180
- 和智能指针拷贝 180
- 近似 294
- 用于类型转换 175-179
- 可移植性 179
内存分配 112
- 对于 basic_string 类 280
- 对于堆数组 42-43
- 对于堆对象 38
- 在 C++ 与 C 中 275
内存泄漏 6, 7, 42, 145
- 另参见 资源泄漏
内存管理
- 最小化 38-38
内存值，调用运算符 new 后 38
内存，共享 40
内存映射 I/O 40
消息分发 — 参见 多分派
从 C 迁移到 C++ 286
混合类型赋值 260, 261
- 禁止 263-265
混合类型比较 169
混入类 154
混合代码
- C++ 和 C 270-276
- 带有和不带异常规范 75
多维数组 213-217
多方法 230
多分派 230-251
多重继承 153
- 和对象地址 241
- 和虚表指针与虚表 118-120
mutable 88-90

## N

纳克曼，李·R. 288
名称函数 238
名称修饰 271-273
命名对象 109
- 和优化 104
- 与临时对象对比 109
命名空间 132, 144
- 和标准 C++ 库 280
- std 261
- 未命名 246, 247
嵌套类，和继承 197
新语言特性，摘要 277
new 运算符 37, 38, 42
- 和 bad_alloc 75
- 和运算符 new 与构造函数 39, 40
- 和运算符 new[] 与构造函数 43
new，定位 — 参见 定位 new
新闻组，推荐 289
牛顿，典故 41
非成员函数，表现为虚函数 128-129
空指针
- 和 dynamic_cast 70
- 和 strncpy 35
- 和 STL 281
- 删除 52
- 解引用 10
- 悬空指针 167
- 测试 10
空引用 9-10
数值应用 90, 279

## O

对象
- 地址 241
- 允许恰好一个 130-134
- 和虚函数 118
- 作为函数返回类型 99
- 通过指针赋值 259, 260
- 在彼此之上构造 287
- 布局，不良 88-90
- 构造上下文 136
- 拷贝，和异常 62-63, 68
- 计数实例化 141-145
- 删除 173
- 通过地址比较确定位置 150-152
- 确定是否在堆上 147-157
- 初始化 39, 88, 237
- 限制数量 130-145
- 位置 151
- 内存布局图 116, 119, 120, 242
- 抛出时修改 63
- 命名 — 参见 命名对象
- 所有权 162, 163-165, 183
- 部分构造 55
- 防止实例化 130
- 防止堆对象 157-158
- 代理 — 参见 代理对象
- 限制在堆上 145-157
- 大小，和缓存命中率 98
- 大小，和分页行为 98
- 静态 — 参见 静态对象
- 代理对象 217
- 临时 — 参见 临时对象
- 未命名 — 参见 临时对象
- 使用 dynamic_cast 查找开头 155
- 用于防止资源泄漏 47-50, 161
- 与指针对比，在类中 147
《超越斑马》，典故 168
运算符 delete 37, 41, 84, 113, 173
- 和效率 97
- 和继承 158
运算符 delete[] 37, 84
- 和 delete 运算符与析构函数 43
- 私有 157
运算符 new 37, 38, 69, 70, 84, 113, 149
- 和 bad_alloc 75
- 和构造函数 39, 149-150
- 和效率 97
- 和异常 52
- 和继承 158
- 和 malloc 39
- 和 new 运算符与构造函数 40
- 直接调用 39
- 在全局作用域重载 43, 153
- 私有 157
- 从中返回的内存值 38
运算符 new[] 37, 42, 84, 149
- 和 bad_alloc 75
- 和 new 运算符与构造函数 43
- 私有 157
运算符重载，目的 38
运算符重载 168-169
运算符! 37
- 在 tostream 类中 170
- 在智能指针类中 169
运算符!= 37
运算符% 37
运算符%= 37, 74, 223
运算符&= 35-36, 37
运算符&= 37
运算符() 37, 215
运算符* 37, 101, 103, 104, 107
- 和空智能指针 167
- 和 STL 迭代器 96
- 作为 const 成员函数 160
运算符*= 37, 107, 225
运算符+ 37, 91, 100, 107, 109
- 模板用于 108
运算符++ 31-34, 37, 225
- 双重应用 33
- 前缀 vs. 后缀 34
运算符++ 37, 107, 109, 225
运算符- 36-37
运算符-= 37, 107
- 模板用于 108
运算符-= 37, 107
运算符-> 37
- 和 STL 迭代器 96
- 作为 const 成员函数 160
运算符--> 37
运算符-- 31-34, 37, 225
- 双重应用 33
- 前缀 vs. 后缀 34
运算符. 37
- 和代理对象 226
运算符.* 37
运算符/ 37, 107
运算符/= 37, 107
运算符:: 37
运算符< 37
运算符<< 37, 112, 129
- 为什么是成员函数 128
运算符<<= 37, 225
运算符<= 37
运算符= 37, 107, 268
- 和带指针的类 200
- 和派生类 263
- 和继承 259-265
- 和混合类型赋值 260, 261, 263-265
- 和非 const 参数 165
- 和部分赋值 259, 263-265
- 和智能指针 205
- 虚 259-262
运算符== 37
运算符= 37
运算符>= 37
运算符>> 37
运算符>>= 37
运算符[] 37, 56
运算符[] 11, 37, 216
- const 与 非 const 对比 218
- 区分左值和右值使用 87, 217-223
运算符() [] 214
运算符^ 37
运算符^= 37
运算符| 37
运算符|= 37
运算符| 35-36, 37
运算符~ 37

运算符
- 隐式类型转换 — 参见 类型转换运算符
- 不可重载 37
- 可重载 37
- 返回指针 102
- 返回引用 102
- 独立版与赋值版对比 107-110
优化
- 和剖析数据 84
- 和返回表达式 104
- 和临时对象 104
- 异常的优化 64
- 引用计数的优化 187
- 在多重继承下的 vptr 优化 120
- 返回值 — 参见 返回值
- 通过优化
- 参见 valarray 对象 279
- 另参见 效率
catch 子句的求值顺序 67-68
灵板 83
out_of_range 类 66
过早求值 94-98
overflow_error 类 66
可重载运算符 37
重载
- 和枚举 277
- 和函数指针 243
- 和链接器 271
- 和用户定义类型 106
- 在全局作用域的运算符 new/delete 43, 153
- 函数调用的解析 233
- 限制 106
- 为避免类型转换 105-107
对象所有权 162, 183
- 转移 163-165

## P

pair 模板 246
参数
- 传递，与抛出异常对比 62-67
- 未使用 33, 40




## General Index

- 部分赋值 259, 263–265
- 部分计算 91
- 部分构造的对象，以及析构函数 53
- 指针传递 65
- 引用传递和 auto_ptrs 165
  - 和 const 100
  - 和临时对象 100
  - 和 STL 282
  - 和类型转换 100
  - 效率，以及异常 65
  - 实现 242
- 值传递和 auto_ptrs 164
  - 和 STL 282
  - 和虚函数 70
  - 效率，以及异常 65
- 传递异常，选择 68
- 模式 123, 288
- 巴甫洛夫，典故 81
- 性能和效率 参见 new 39–40
- 配置定位 new 初始化 20–21
  - 和 delete 运算符 42
- 指针算术和数组索引 17
  - 和继承 17–18
- 指针和对象赋值 259, 260
  - 和代理对象 223
  - 和虚函数 118
  - 作为参数 — 参见 指针传递
- 指针赋值 11
  - 常量 55
  - 空时解引用 10
  - 确定是否可以删除 152–157
  - 原始指针 159
  - 对拷贝构造函数和赋值运算符的影响 200
  - 初始化 10, 55–56
  - 到数组 280
  - 空 — 参见 空指针
  - 用智能指针替换原始指针 207
  - 从运算符返回 102
  - 智能 — 参见 智能指针
- 测试空性 10
- 到函数 15, 241, 243
- 到成员函数 240
- 与迭代器相比 284
- 与对象相比，在类中 147
- 与引用相比 9–11
- 何时使用 11
- 多态，定义 16
- 《穷理查年鉴》，典故 75
- 可移植性和非标准函数 275
  - 函数指针强制转换 15
  - 确定对象位置 152, 158
  - dynamic_cast 到 void* 156
  - 成员模板 179
  - 在 C++ 和 C 之间传递数据 275
  - reinterpret_cast
  - 静态初始化和销毁 274
- 预取 95–98
- 对象实例化的偏好 130
- 最小惊讶原则 254
- printf 112
- priority_queue 模板 283
- 私有继承 143
- 性能分析 — 参见 程序性能分析
- 程序性能分析 84–85, 93, 98, 112, 212
- 将来时编程 252–258
- 受保护的构造函数和析构函数 142
- 代理类 31, 87, 190, 194, 213–228
  - 定义 217
  - 局限性 223–227
  - 另请参见 代理对象
- 代理对象和 +, -, += 等 225
  - 和成员函数调用 226
  - 和运算符 226
  - 和指针 223
  - 作为临时对象 227
  - 传递给非常量引用参数 226
  - 另请参见 proxy derives

## Q

- queue 模板 4, 283

## R

- range_error 类 66
- 推荐阅读
  - 书籍 285-289
  - 杂志 289
  - 关于异常 287
  - Usenet 新闻组 289
- 重新编译，影响 234, 249
- 引用计数 85-87, 171, 183-213, 286
  - 和效率 211
  - 和只读类型 208-211
  - 和可共享性 192-194
  - 赋值 189
  - 自动化 194-203
  - 用于的基类 194-197
  - 构造 187-188
  - 读取与写入的成本 87, 217
  - 设计图 203, 208
  - 销毁 188
  - String 类的实现 203-207
  - operator[] 190-194
  - 优化 187
  - 优缺点 211-212
  - 用于的智能指针 198-203
  - 何时适用 212
- 引用和构造函数 165
  - 和虚函数 118
  - 作为 operator[] 返回类型 11
  - 作为参数 — 参见 引用传递
  - 赋值 11
  - 实现 242
  - 强制初始化 10
  - 空 9-10
- 从运算符返回 102
  - 返回到局部变量 103
  - 与指针相比 9-11
- 返回
  - 何时使用 11
- 虚函数的精炼返回类型 126
- reinterpret_cast 14-15, 37, 241
- 关系
  - delete 运算符、operator delete 和析构函数之间 41
  - delete 运算符、operator delete[] 和析构函数之间 43
  - new 运算符、operator new 和构造函数之间 40
  - new 运算符、operator new[] 和构造函数之间 43
  - operator+、operator- 和 operator+= 之间 107
  - operator new 和 bad_alloc 之间 75
  - bad_alloc new[] 和 bad_alloc 之间 75
  - terminate 和 abort 之间 72
  - new 运算符和 bad_alloc 之间 75
  - unexpected 和 terminate 之间 72
- 代码复制 47, 54, 142, 204, 223, 224
- 多重继承下的数据复制 118-120
- 在本书中报告错误 8
- 重载函数调用的解析 233
- 资源泄漏 46, 52, 69, 102, 137, 149, 173, 240
  - 和异常 45-58
  - 和智能指针 159
  - 定义 7
  - 在构造函数中 52, 53
  - 通过使用对象防止 47-50, 58, 161
  - 与内存泄漏相比 7
- 带有默认构造函数的类的限制 19-22
- 抛出异常 64
- 返回表达式，和优化 104
- 返回类型
  - 和临时对象 100-104
  - const 33-34, 101
  - 对象 99
  - operator-- 的 32
  - operator++ 的 32
  - operator[] 的 11
  - 智能指针解引用运算符的 166
  - 虚函数的 126
- 引用 103
- 返回值优化 101-104, 109
- 复用 — 参见 代码复用
- rhs，定义 6
- 权利和责任 213
- Ritchie, Dennis M. 36
- 《罗密欧与朱丽叶》，典故 166
- RTTI 6, 261-262
  - 和维护 232
  - 和多重继承 120, 256
  - 和 vtbls 120
  - 实现 120-121
  - 与虚函数相比 231-232
- 运行时类型识别 — 参见 RTTI
- runtime_error 类 66
- 右值，定义 217

## S

- 安全强制转换 14
- 《红字》，典故 232
- 《科学与工程 C++》 288
- 函数调用的语义 35-36
- 类型转换序列 29, 31, 172, 175, 226
- set 模板 4, 283
- set_unexpected 函数 76
- setjmp 标志，示例用法 111
- setjmp/longjmp，与异常相比 45
- setprecision，示例用法 111
- setw，示例用法 99, 111
- 共享内存 40
- 共享值 86
  - 另请参见 引用计数
- 短路求值 35, 36
- 单参数构造函数 — 参见 构造函数
- sizeof 37
- 切片问题 70, 71
- 智能指针 47, 90, 159-182, 240, 282
  - 和 const 179-182
  - 和分布式系统 160-162
  - 和继承 163, 173-179
  - 和成员模板 175-182
  - 和资源泄漏 159, 173
  - 和虚构造函数 163
  - 和虚拷贝构造函数 202
  - 和虚函数 166
  - 赋值 162-163, 180
  - 转换 162
  - 转换为原始指针 170-173
  - 复制 162-163, 180
  - 调试 162
  - 删除 173
  - 销毁 165-166
  - 用于引用计数 198-203
  - operator* 166-167
  - operator-> 166-167
  - 替换原始指针 207
  - 测试空性 168-170, 171
- 西班牙语，滥用 232
- sqrt 函数 65
- 栈对象 — 参见 对象
- stack 模板 4, 283
- 标准 C 库 278
- 标准 C++ 库 1, 4-5, 11, 48, 51, 280
  - 和代码复用 5
  - 诊断类 66
  - 功能摘要 278-279
  - 模板的使用 279-280
  - 另请参见 标准模板库
- 标准模板库 4-5, 95-96, 280-284
  - 和引用传递 282
  - 和值传递 282
  - 约定 284
  - 示例用法 — 参见 示例用法
  - 可扩展性 284
  - 免费实现 4
  - 迭代器和 operator-> 96
  - 标准化委员会 — 参见 ANSI/ISO 标准化委员会
- 《星球大战》，典故 31
- 静态销毁 273-275
- 静态初始化 273-275
- 静态对象 151
  - 和内联 134
  - 在文件作用域 246
  - 在类中与在函数中 133-134
  - 在函数中 133, 237
  - 何时初始化 133
- 静态类型与动态类型 5-6
  - 复制时 63
- static_cast 13, 14, 15, 37
- std 命名空间 261
  - 和标准 C++ 库 280
- 标准流 110-112
- STL — 参见 标准模板库
- strdup 275
- string 类 27, 279-280
  - c_str 成员函数 27
  - 析构函数 256
- String 类 — 参见 引用计数
- string 对象与 char*s 4
- stringstream 278
- strlen，和空指针 35
- 强类型，绕过 287
- Stroustrup, Bjarne 285, 286
- strstream 类 278
- 结构体
  - C++ 与 C 之间的兼容性 276
  - 私有 185
- 摘要
  - 各种语言特性的效率成本 121
  - 新语言特性 277
  - 标准 C++ 库 278-279
- 抑制类型转换 26, 28-29
- 未使用参数的警告 33, 40
- 外科医生总书的烟草警告，典故 288
- 代理 217
- Susann, Jacqueline 228
- 系统调用 97

## T

- 模板 286, 288
  - 和 "->*"，与 "->" 相比 29
  - 和默认构造函数 22
  - 和异常规范 73-74
  - 和引用传递 282
  - 和值传递 282
  - 和静态数据成员 144
  - 用于 operator+ 和 operator- 108
  - 在标准 C++ 库中 279-280
  - 成员 — 参见 成员模板
  - 最近的扩展 277
  - 特化 175
  - 与模板实例化相比 7
- 临时对象 34, 64, 98-101, 105, 108, 109
  - 和效率 99-101
  - 和异常 68
  - 和函数返回类型 100-104
  - 和优化 104
  - 和引用传递 100
  - 和类型转换 99-100
  - 捕获与参数传递 65
  - 消除 100, 103-104
  - 生命周期 278
  - 与命名对象相比 109
- terminate 72, 76
- 本书使用的术语 5-8
- this
  - this，删除 145, 152, 157, 197, 213
- throw
  - 通过指针 70
  - 执行成本 63, 79
  - 修改抛出的对象 63
  - 重新抛出当前异常 64





与参数传递相比 62-67
另见 catch
将具体类转换为抽象类 266-269
true 3
try块 56, 79
类型转换函数 25-31
有效序列 29, 31, 172, 175, 226
类型转换运算符 25, 26-27, 49, 168
与智能指针 175
通过成员模板 175-179
类型转换 66, 220, 226
与异常 66-67
与函数指针 241
与按引用传递 100
与临时对象 99-100
通过重载避免 105-107
隐式 66, 99
抑制 26, 28-29
通过隐式转换运算符 25, 26-27, 49
通过单参数构造函数 27-31
类型错误，在运行时检测 261-262
类型系统，绕过 287
type_info类 120, 121, 261
name成员函数 120, 121, 261
typeid 37, 120, 238
类型，静态与动态 5-6
复制时 63

## U

未定义行为
  使用空指针调用strlen 35
  删除非由new返回的内存 21
  删除对象两次 163, 173
  解引用空指针 10, 167
  解引用超出数组的指针 281
  混合使用new/free或malloc/delete 275
unexpected 72, 74, 76, 77, 78

unexpected异常 70
  处理 75-77
  替换为其他异常 76
  另见 unexpected
Unicode 279
using，用于避免不必要的数据 182
未命名命名空间 246, 247
无名对象 — 另见 临时对象
未使用的参数，抑制有关警告 33, 40
Urbano, Nancy L. — 另见 Clancy
本书的URL 8, 287
引用计数 185
另见 引用计数
有用的抽象 267
推荐的Usenet新闻组 289
用户定义的转换函数 — 另见 类型转换函数
用户定义的类型和重载运算符 106
  与内置类型的一致性 254
using声明 133, 143

## V

valarray类 279, 280
值，作为参数 — 另见 按值传递
vector模板 4, 11, 22, 283
虚基类 118-120, 154
  与默认构造函数 22
  与对象地址 241
虚构造函数 46, 123-127
  与智能指针 163
  定义 126
  示例用法 46, 125
虚拷贝构造函数 126-127
  与智能指针 202
虚析构函数 143, 254-257
  与delete 256
  另见 纯虚析构函数
虚函数
  按需分页 253
  与dynamic_cast 14, 156
  与效率 113-118
  与异常 79
  与混合类型赋值 260, 261
  与按引用传递/捕获 72
  与按值传递/捕获 70
  与RTTI 120, 256
  与智能指针 166
  设计挑战 248
  效率 118
  实现 113–118
  纯 154, 265
  细化返回类型 126, 260
  与catch子句相比 67
  与RTTI相比 231–232
  vtbl索引 117
  "虚"非成员函数 128–129
虚表指针 — 另见 vptrs
虚表 — 另见 vtbls
Vlissides, John 288
void*，dynamic_cast转换至 156
volatile，丢弃 13
vptrs 113, 116, 117, 256
  与效率 116
  有效开销 256
  在多重继承下的优化 120
vtbls 113–116, 117, 121, 256
  与内联虚函数 115
  与RTTI 120
  模拟 235–251
  生成的启发式 115

## W

警告，抑制
  针对未使用的参数 33, 40
what函数 70, 71
宽字符 279
本书的万维网URL 8, 287

## Y

意第绪语，滥用 32

## 示例类、函数和模板索引

### 类和类模板

- **AbstractAnimal** 264
- **AIA** 46
- **Animal** 258, 259, 263, 265
- **Array** 22, 27, 29, 30, 225
- **Array::ArraySize** 30
- **Array::Proxy** 225
- **Array2D** 214, 215, 216
- **Array2D::Array1D** 216
- **Asset** 147, 152, 156, 158
- **Asteroid** 229
- **AudioClip** 50
- **B** 255
- **BalancedBST** 16
- **BookEntry** 51, 54, 55, 56, 57
- **BST** 16
- **CI** 114
- **C2** 114
- **CallBack** 74
- **CantBeInstantiated** 130
- **CatBe** 174
- **CatSingle** 178
- **CD** 174
- **Cassette** 174
- **Chicken** 259, 260, 263, 265
- **CollisionMap** 249
- **CollisionWithUnknownObject** 231
- **ColorPrinter** 136
- **Counted** 142
- **CPFMachine** 136
- **D** 255
- **DataCollection** 94
- **DBPtr** 160, 171
- **DynArray** 96
- **EquipmentPiece** 19, 23
- **FSA** 137
- **GameObject** 229, 230, 233, 235, 242
- **Graphic** 124, 126, 128, 129
- **HeapTracked** 154
- **HeapTracked::MissingAddress** 154
- **Image** 50
- **Kitten** 46
- **LargeObject** 87, 88, 89
- **Lizard** 259, 260, 262, 263, 265
- **LogEntry** 161
- **Matrix90**
- **MusicProduct** 173
- **Name** 25
- **NewsLetter** 124, 125, 127
- **NLComponent** 124, 126, 128, 129
- **NonNegativeUPNumber** 146, 147, 158
- **Phoneme** 50
- **Printer** 130, 132
- **Printer** 130, 133, 135, 138, 140, 141, 143, 144
- **Printer::TooManyObjects** 135, 138, 140
- **PrintingStuff::Printer** 132
- **PrinterJob** 130, 131
- **Puppy** 46
- **Rational** 6, 25, 26, 102, 107, 225
- **RCIPtr** 209
- **CountHolder** 209
- **RCOObject** 194, 204
- **RCptr** 199, 203
- **RCWidget** 210
- **RegisterCollisionFunction** 250
- **Satellite** 251
- **Session** 59, 77
- **SmartPtr** 160, 168, 169, 176, 178, 181
- **SmartPtr<Cassette>** 175
- **SmartPtr<CD>** 175
- **SmartPtrToConst** 181
- **SpaceShip** 229, 230, 233, 235, 236, 238, 239, 240, 243
- **SpaceStation** 229
- **SpecialWidget** 13, 63
- **SpecialWindow** 269
- **String** 85, 183, 186, 187, 188, 189, 190, 193, 197, 198, 201, 204, 218, 219, 224
- **String::CharProxy** 219, 224
- **String::SpecialStringValue** 201
- **String::StringValue** 186, 193, 197, 201, 204
- **TextBlock** 124, 126, 128, 129
- **Tuple** 161, 170
- **TupleAccessors** 172
- **TVStation** 226
- **UnexpectedException** 76
- **UPInt** 32, 105
- **UPNNumber** 146, 147, 148, 157, 158
- **UPNNumber::HeapConstraintViolation** 148
- **Validation_error** 70
- **Widget** 6, 13, 40, 61, 63, 210
- **Window** 269
- **WindowHandle** 49

### 函数和函数模板

### 模板

- AbstractAnimal::AbstractAnimal 264
- ~AbstractAnimal 264
- operator= 264
- AIA::processAdoption 46
- allocateSomeObjects 151
- Animal::operator= 258, 259, 263, 265
- Array::Array 22, 27, 29, 30
  - operator[] 27
- Array::ArraySize::ArraySize 30
  - size 30
- Array<T>::Proxy::operator T 225
  - operator= 225
  - Proxy 225
- Array2D::Array2D 214
  - operator() 215
  - operator[] 216
- Asset::Asset 147
  - ~Asset 147
  - Asset 147, 158
- asteroidShip 245
- asteroidStation 245, 250
- AudioClip::AudioClip 50
- BookEntry::BookEntry 51, 55, 58
  - BookEntry 51, 54, 55, 56, 58
  - cleanup 54, 55
  - initAudioClip 57
  - initImage 57
- C1::C1 114
  - C1 114
  - f1 114
  - f2 114
  - f3 114
  - f4 114
- C2::C2 114
  - C2 114
  - f1 114
  - f5 114
- CallBack::CallBack 74
  - makeCallBack 74
  - callBackFcn1 75
  - callBackFcn2 75

## 示例索引

- CantBeInstantiated::CantBeInstantiated 130
- Cassette::Cassette 174
  - displayTitle 174
  - play 174
- CD::CD 174
  - displayTitle 174
  - play 174
- checkForCollision 229
- Chicken::operator= 259, 260, 263, 265
- CollisionMap::CollisionMap 249
  - addEntry 249
  - lookup 249
  - removeEntry 249
  - theCollisionMap 249
- CollisionWithUnknownObject::CollisionWithUnknownObject 231
- constructWidgetInBuffer 40
- convertUnexpected 76
- countChar 99
- Counted::Counted 142
  - ~Counted 142
  - init 142
  - objectCount 142
- DataCollection::DataCollection
  - avg 94
  - max 94
  - min 94
- DBPtr<>::DBPtr 160, 161
  - operator T* 171
- deleteArray 18
- displayAndPlay 174, 177, 178
- displayInfo 49, 50
- doSomething 69, 71, 72
- drawLine 271, 272, 273
- DynArray::operator[] 97
- editTuple 161, 167
- EquipmentPiece::EquipmentPiece 19
- f 3, 66
- f1 61, 73
- f2 61, 73
- f3 61
- f4 61
- f5 61
- find 281, 282, 283
- findCubicleNumber 95
- freeShared 42
- FSA::FSA 137
  - makeFSA 137
- GameObject::collide 230, 233, 235, 242
- Graphic::Graphic
  - clone 126
  - operator<< 128
  - print 129
- HeapTracked::HeapTracked
  - ~HeapTracked 154, 155
  - isOnHeap 154, 155
  - operator delete 154, 155
  - operator new 154, 155
- Image::Image 50
- initializeCollisionMap 245, 246
- inventoryAssetSet 156
- isSafeToDelete 153
- Kitten::processAdoption 46
- LargeObject::LargeObject 87, 88, 89
  - field1 87, 88, 89, 90
  - field2 87, 88
  - field3 87, 88
  - field4 87, 88
  - field5 87
- Lizard::operator= 259, 260, 261, 262, 263, 264, 265
- LogEntry::LogEntry 161
  - ~LogEntry 161
- lookup 245, 247
- main 111, 251, 274
- makeStringPair 245, 246
- mallocShared 42
- merge 172




### MusicProduct
- displayTitle 173
- MusicProduct 173
- play 173

### Name
- Name 25

### NewsLetter
- NewsLetter 125, 127
- readComponent 125

### NLComponent
- clone 126
- operator<< 128
- print 129

- normalize 170
- onHeap 150
- operator delete 41, 153
- operator new 38, 40, 153
- operator<< 102, 103, 104
- operator>> 100, 105, 106, 107, 108, 109
- operator< 107, 108
- operator<= 129
- operator= 6
- operator== 27, 31, 73
- operator>> 62
- passAndThrowWidget 62, 63
- printBSTArray 17
- printDouble 10

### Printer
- ~Printer 135, 138, 143
- makePrinter 138, 139, 140, 143
- performSelfTest 130, 139, 143
- Printer 131, 132, 135, 139, 140, 143
- reset 130, 139, 143
- submitJob 130, 139, 143
- thePrinter 132

### PrintingStuff
#### Printer
- performSelfTest 132
- Printer 133
- reset 132
- submitJob 132

- thePrinter 132, 133

### PrintJob
- PrintJob 131

- printTreeNode 164, 165
- processAdoptions 46, 47, 48
- processCollision 245
- processInput 213, 214
- processTuple 171

### Puppy
- processAdoption 46

- rangeCheck 35

### Rational
- asDouble 26
- denominator 102, 225
- numerator 102, 225
- operator double 25
- operator+= 107
- operator= 107
- Rational 25, 102, 225

### RCIPtr
- ~RCIPtr 209
- init 209
- operator* 209, 210
- operator-> 209, 210
- RCIPtr 209

### RCIPtr
#### CountHolder
- ~CountHolder 209

### RCObject
- ~RCObject 194, 204, 205
- addReference 195, 204, 205
- isShareable 195, 204, 205
- isShared 195, 204, 205
- markUnshareable 195, 204, 205
- operator= 194, 195, 204, 205
- RCObject 194, 195, 204, 205
- removeReference 195, 204, 205

### RCPtr
- ~RCPtr 199, 202, 203, 206
- init 199, 200, 203, 206
- operator* 199, 203, 206
- operator-> 199, 202, 203, 206
- operator-> 199, 203, 206
- RCPtr 199, 203, 206

### RCWidget
- doThis 210
- RCWidget 210
- showWhat 210

- realMain 274

### RegisterCollisionFunction
- RegisterCollisionFunction 250

- restoreAndProcessObject 88
- reverse 36
- satelliteAsteroid 251
- satelliteShip 251

### Session
- ~Session 59, 60, 61, 77
- logCreation 59
- logDestruction 59, 77
- Session 59, 61

- shipAsteroid 245, 248, 250
- shipStation 245, 250, 250
- simulate 272, 273

### SmartPtr<Cassette>
- operator SmartPtr<MusicProduct> 175

### SmartPtr<CD>
- operator SmartPtr<MusicProduct> 175

### SmartPtr<T>
- ~SmartPtr 160, 166
- operator SmartPtr<U> 176
- operator void* 168
- operator! 169
- operator* 160, 166, 176
- operator= 160
- operator-> 160, 167, 176
- SmartPtr 160, 176

- someFunction 68, 69, 71

### SpaceShip
- collide 230, 231, 233, 234, 235, 237, 243
- hitAsteroid 235, 236, 243, 244
- hitSpaceShip 235, 236, 243
- hitSpaceStation 235, 236, 243, 243
- initializeCollisionMap 239, 240, 241, 243
- lookup 236, 238, 239, 240

### SpecialWindow
- height 269
- repaint 269
- resize 269
- width 269

- stationAsteroid 245
- stationShip 245

### String
- ~String 188
- markUnshareable 207
- operator= 183, 184, 189
- operator[] 190, 191, 194, 204, 207, 218, 219, 220, 221
- String 183, 187, 188, 193, 204, 207

### String::CharProxy
- CharProxy 219, 222
- operator char 219, 222
- operator& 224
- operator= 219, 222, 223

### String::StringValue
- ~StringValue 186, 189, 197, 204, 207
- init 204, 206
- StringValue 186, 193, 197, 201, 204, 206, 207

- swap 99, 226
- testBookEntryClass 52, 53

### TextBlock
- clone 126
- operator<< 128
- print 129
- thePrinter 130, 131, 134

### Tuple
- displayEditDialog 161
- isValid 161

### TupleAccessors
- TupleAccessors 172

- TVStation::TVStation 226
- twiddleBits 272, 273
- update 13
- updateViaRef 14

### UPInt
- operator-- 32
- operator++ 32, 33
- operator+= 32
- UPInt 105

### UPNumber
- ~UPNumber 146
- destroy 146
- operator delete 157
- operator new 148, 157
- UPNumber 146, 148

- uppercasify 100

- Validation_error::what 70

- watchTV 227

### Widget
- ~Widget 210
- doThis 210
- operator 210
- showThat 210
- Widget 40, 210

### Window
- height 269
- repaint 269
- resize 269
- width 269

### WindowHandle
- ~WindowHandle 49
- operator WINDOW_HANDLE 49
- operator= 49
- WindowHandle 49

## 另可获取

![](img/cf6caacae3d358edd9446ba5c4af14fa_335_0.png)

C++ 标准模板库（STL）革命性十足，但学会良好使用它一直是个挑战。直到现在。在这本书中，畅销书作者斯科特·梅耶斯揭示了专家们所采用的关键经验法则——他们几乎总是做或几乎总是避免做的事情——以充分利用该库。其他书籍描述 STL 中包含的内容，《高效 STL》向你展示如何使用它。本书的 50 条准则均有梅耶斯传奇式的分析和犀利示例作为支撑，因此你不仅会学到该做什么，还会学到何时做以及为什么。

0-201-74962-9

![](img/cf6caacae3d358edd9446ba5c4af14fa_335_1.png)

斯科特·梅耶斯针对 C++ 的实用方法描述了专家们所采用的经验法则——他们几乎总是做或几乎总是避免做的事情——以编写清晰、正确、高效的代码。《高效 C++》继续是每位使用 C++ 的开发者必读的书籍。

0-201-92488-9

![](img/cf6caacae3d358edd9446ba5c4af14fa_335_2.png)

这不仅仅是将梅耶斯两本书转移到光盘上的简单合集，《高效 C++ CD》包含两本书的完整文本，以及书籍、补充文章和互联网之间超过 2000 个独立链接。你可以创建自己的链接，并可以对光盘上的所有内容进行全文搜索。亲自试用此光盘的演示版，请访问 http://meyerscd.awl.com。

0-201-31015-5

# 现已推出！

# 斯科特·梅耶斯畅销作品的电子书版本

斯科特·梅耶斯的开创性 C++ 图书——《高效 C++》、《更高效 C++》和《高效 STL》——对数十万 C++ 程序员帮助巨大。这三本书终于都提供 PDF 电子书格式。这些并非普通的 PDF——斯科特与艾迪生-韦斯利的制作团队紧密合作，利用电子呈现的功能，避免对电子书读者施加的那些人为限制。

# 这些 PDF 版本不提供 DRM 保护，因此允许您：

- 复制、粘贴和打印摘录（仅限个人使用）
- 在您的其他机器上安装副本（仅限个人使用）
- 无需网络连接即可运行，从快速本地存储访问电子书
- 添加您自己的书签和批注（取决于您的 PDF 查看器）
- 使用桌面搜索工具建立索引
- 在任何操作系统上使用任何 PDF 查看程序阅读

# 这些电子书的 PDF 功能包括：

- 每本电子书内包含超链接的目录、索引和交叉引用
- 来自引用参考文献和 URL 的超链接，指向 Web
- 强大、便捷的全文搜索（取决于您的 PDF 查看器）
- 印刷版的制作质量

# 出版社还提供：

- 同时购买全部三本梅耶斯电子书可享受特别折扣
- 同时购买某本书的印刷版和电子版可享受特别价格

了解更多信息并购买，请访问 informit.com

![](img/cf6caacae3d358edd9446ba5c4af14fa_336_0.png)

![](img/cf6caacae3d358edd9446ba5c4af14fa_336_1.png)

![](img/cf6caacae3d358edd9446ba5c4af14fa_336_2.png)
