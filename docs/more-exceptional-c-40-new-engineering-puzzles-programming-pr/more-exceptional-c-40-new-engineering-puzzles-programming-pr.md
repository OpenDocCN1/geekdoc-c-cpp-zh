# 更多 Exceptional C++：40个新的工程谜题、编程问题与解决方案（C++ 深度系列）









![](img/f51baeab982efeb9138d200070538a86_0_0.png)



> > 我写这封信比平时更长，因为我没有时间把它写短。
> > ——布莱兹·帕斯卡



## 前言

你如何成为专家？在我所见的所有领域，答案都是一样的：

- 1. 学习基础知识。
- 2. 再次学习相同的材料——但这一次，专注于你第一次没有意识到的重要细节。

如果你选择正确的细节并彻底掌握它们，以至于不再需要思考它们，你就会离成为专家更近一步。然而，在成为专家之前，你如何知道该选择哪些细节呢？如果有人已经去过那里，为你挑选正确的细节，你会学得更快，也更享受过程。

例如，我曾参加过一位名叫弗雷德·皮克的优秀摄影师举办的摄影研讨会。他告诉我们，摄影中只有两个难点：把相机放在哪里，以及何时按下快门。然后，他花了大部分研讨会时间教我们关于曝光、冲洗和打印的技术细节——我们必须完全吸收这些细节，才能很好地控制照片，以至于专注于那两个“难点”才有意义。

了解 C++ 编程细节的一种特别有趣的方法是尝试回答关于 C++ 程序的问题。例如：

- f(++a); 和 f(a++); 的效果是否相同？
- 你能使用迭代器更改 set 的内容吗？
- 假设你正在使用一个名为 v 的 vector，它已经增长到占用了令人不安的内存量。你想清除 vector 并将该内存返回给系统。调用 v.clear() 会起作用吗？

你可能已经猜到，这些看似显而易见问题的答案必然是否定的——否则我就不会问它们了——但你知道答案为什么是否定的吗？你确定吗？

本书回答了这些问题以及许多其他经过精心选择的关于看似普通程序的问题。没有多少其他书像它那样——当然，


当然，其前作是 Exceptional C++。大多数声称是“高级”的 C++ 书籍要么涉及专门主题——如果你想掌握这些特定主题，这没问题，但如果你试图深入了解日常程序，则不然——要么仅仅使用“高级”一词来吸引读者。

一旦你彻底理解这些问题和答案，编程时就不必再过多考虑细节；你将能够专注于真正试图解决的问题。

Andrew Koenig
2001 年 6 月

## 前言

希腊哲学家苏格拉底通过向学生提问来教学——这些问题旨在引导他们，帮助他们从已知知识中得出结论，并向他们展示所学事物之间以及与既有知识之间的关系。这种方法闻名遐迩，我们现在称之为“苏格拉底方法”。从学生的角度来看，苏格拉底的方法让我们参与其中，让我们思考，并帮助我们将已知知识与新信息相关联和应用。

本书借鉴了苏格拉底的方法，其前作 *Exceptional C++* [Sutter00] 亦是如此。它假设你当前正参与生产环境 C++ 软件编写的某个方面，并采用问答形式教你如何有效地使用标准 C++ 及其标准库，特别关注现代 C++ 中的良好软件工程实践。许多问题直接源自我和其他人在使用生产 C++ 代码时的经验。问题的目标是帮助你从已知知识和刚学到的知识中得出结论，并展示它们之间的相互关系。这些谜题将展示如何推理 C++ 设计和编程问题——其中一些是常见问题，一些不那么常见；一些是直白问题，一些更为深奥；还有一两个，嗯，仅仅因为它们很有趣。

本书涉及 C++ 的方方面面。我并非说它涵盖了 C++ 的每一个细节——那需要更多页面——而是借鉴 C++ 语言和库特性的广阔调色板，展示表面上毫不相关的项目如何共同使用，为常见问题合成新颖解决方案。它还展示调色板中表面上毫不相关的部分如何自行相互关联，即使你不希望它们如此，以及该如何应对。你将找到关于模板和命名空间、异常和继承、稳健的类设计和设计模式、泛型编程和宏魔法的内容——这些内容并非随机的零散片段，而是连贯的条目，展示现代 C++ 所有这些部分之间的相互关系。

### 什么是“更多”？

More Exceptional C++ 承接 Exceptional C++ 的内容。本书延续第一本书的传统：提供新材料，以小块条目（Items）组织，并按主题分组。第一本书的读者会发现一些熟悉的章节主题，现在包含新材料，例如异常安全、泛型编程和内存管理技术。两本书在结构和主题上重叠，而非内容。

More Exceptional C++ 在其他方面有何不同？本书对泛型编程和有效使用 C++ 标准库有更强的侧重，包括 traits 和谓词等重要技术。若干条目深入探讨了使用标准容器和算法时需注意的事项；其中许多事项我在其他地方未见涉及。书中新增了一个章节和两个附录，专注于单线程和多线程环境中的优化——这些问题对于编写生产代码的开发团队来说，比以往任何时候都更具实际意义。

大多数条目的早期版本最初发表在互联网和杂志专栏中，特别是作为 Guru of the Week [GotW] 第 #31 到 62 期，以及我为 C/C++ Users Journal、Dr. Dobb's Journal、已停刊的 C++ Report 和其他出版物撰写的印刷专栏和文章。自最初版本以来，本书中的材料已进行了重大修订、扩展、更正和更新，本书（连同其可在 www.gotw.ca 上查阅的严谨勘误表）应被视为该原始材料的当前权威版本。

### 我假设你已知

我假设你已经掌握 C++ 基础。如果没有，请先从一本优秀的 C++ 入门和概览书籍开始。不错的选择包括 Bjarne Stroustrup 的经典著作 The C++ Programming Language [Stroustrup00]，或 Stan Lippman 和 Josée Lajoie 的 C++ Primer 第三版 [Lippman98]。接下来，务必获取一本风格指南，例如 Scott Meyers 的经典 Effective C++ 系列 [Meyers96] [Meyers97]。我发现基于浏览器的 CD 版本 [Meyers99] 很方便也很有用。

### 如何阅读本书

本书中的每个条目都以谜题或问题的形式呈现，带有一个类似于以下内容的介绍性标题：

#### 条目 #：本谜题的主题
难度：X

主题标签和难度评级会让你大致了解会遇到什么。请注意，难度评级是我主观猜测大多数人会觉得每个问题有多难，因此你可能会发现某个“7”难度的问题对你来说比某个“5”难度的问题更容易。自撰写 *Exceptional C++* 以来，我经常收到电子邮件，说“条目 #N 比那个容易（或难）！”不同的人对同一条目投“容易”和“难”票的情况很常见。评级是个人的；任何条目对你的实际难度真的取决于你的知识和经验，对其他人来说可能更容易或更难。不过，在大多数情况下，你应该发现评级是预期内容的一个良好经验法则指南。

你可以选择从头到尾读完整本书；那很好，但你不必如此。你可能决定一起读完某个章节的所有条目，因为你特别感兴趣该章节的主题；那也很不错。除了一些我称之为“迷你系列”的相关问题（你会看到它们被标记为“第 1 部分”、“第 2 部分”等等）之外，条目相当独立，你可以随意跳跃阅读，遵循书中条目之间的众多交叉引用，以及对 *Exceptional C++* 的一些引用。我唯一提供的指导是，迷你系列旨在作为一个组连续阅读；除此之外，选择权在你。

### 命名空间、typename、引用及其他约定

本书中我提出了不少建议，我不会给出让我自己都不做的事情的准则。这包括本书中我自己示例代码中的做法。我也会遵循现有惯例和现代风格，即使这确实没有实质性区别。

顺便说一句，关于命名空间：在代码示例中，如果你在一个示例中看到文件作用域的 using 指令，而在几页或几个条目后的另一个示例中看到函数作用域的 using 指令，那并无更深层次的原因，只是我觉得在那种特定情况下这样做更合适、更美观；关于理由，请参见条目 40。在叙述文本本身中，当我想强调我谈论的是标准设施时，我选择用 std:: 限定标准库名称。一旦确立，我通常会切换回使用非限定名称。

在声明模板参数方面，我有时会遇到一些人，他们认为使用 class 而不是 typename 是老派的，尽管两者之间没有功能差异，标准本身大多数情况下也使用 class。纯粹出于风格考虑，并为了强调本书是关于当今现代 C++ 的，我已改用 typename 而不是 class 来声明模板参数。唯一的例外是条目 33 中的一个地方，我直接引用了标准；标准说 class，所以我保留了它。

除非我将某物称为“完整程序”，否则它可能不是。请记住，代码示例通常只是片段或部分程序，不希望独立编译。你通常需要提供一些明显的脚手架，才能从所示片段构建出一个完整程序。

最后，关于网址的一句话。在网络上，东西会移动。特别是，我无法控制的东西会移动。这使得在印刷书籍中发布随机 Web 网址变得非常麻烦，生怕它们在书送到印刷厂之前就过时了，更不用说放在你的书桌上五年之后了。当我在本书中引用他人的文章或网站时，我通过我自己网站 www.gotw.ca 上的网址来实现，我可以控制该网站，它只是一个指向真实网页的简单重定向。如果你发现本书中印刷的链接不再有效，请给我发电子邮件告诉我；我会更新该重定向器，指向新页面的位置（如果我能再次找到该页面）或说明该页面不再存在（如果找不到）。无论如何，本书的网址将在互联网世界中印刷媒体的严酷考验下保持最新。好了。

### 致谢

非常感谢系列编辑 Bjarne Stroustrup，以及 Debbie Lafferty、Tyrrell Albaugh、Chanda Leary-Coutu、Charles Leddy、Curt Johnson 和 Addison-Wesley 团队的其他成员，感谢他们在此项目中的协助和坚持。很难想象有比这更好的一群人可以合作，他们的热情和合作帮助本书成为我所期望的样子。

还有一群人值得感谢和赞扬，即许多专家评审人，他们慷慨地在需要的地方提供了深刻的评论和尖锐的批评。他们的努力使你手中的文本比原本更加完整、更易读、更有用。特别感谢（按我收到评审意见的大致顺序）Scott Meyers、Jan Christiaan van Winkel、Steve Dewhurst、Dennis Mancl、Jim Hyslop、Steve Clamage、Kevin Henney、Andrew Koenig、Patrick McKillen，以及几位匿名评审人。剩余的错误、遗漏和不怀好意的双关语由我负责，与他们无关。

最后，最要感谢我的家人和朋友，在此项目中及其他时候始终陪伴在我身边。

Herb Sutter
多伦多，2001 年 6 月




## 泛型编程与 C++ 标准库

C++ 最强大的特性之一是其对泛型编程的支持。这种能力直接体现在 C++ 标准库的灵活性上，尤其是其容器、迭代器和算法部分，最初称为标准模板库 (STL)。

本章开头部分重点介绍如何充分利用 C++ 标准库，特别是 STL。何时以及如何最好地使用 std::vector 和 std::deque？使用 std::map 和 std::set 时可能会遇到哪些陷阱，又该如何安全避免？为什么 std::remove() 实际上并没有删除任何东西？

本节还将介绍编写泛型代码（包括用于与 STL 协同工作并对其进行扩展的代码）时出现的一些有用技术以及陷阱。哪些谓词可以安全地与 STL 一起使用；哪些不能，以及为什么？有哪些技术可用于编写强大的泛型模板代码，使其能够根据所处理类型的能力改变自身行为？如何在不同类型的输入和输出流之间轻松切换？模板特化和重载是如何工作的？这个奇怪的 typename 关键字到底是怎么回事？

更多内容，将在我们深入探讨与泛型编程和 C++ 标准库相关的主题时揭晓。

### 条目 1：切换流 **难度：2**

*动态使用不同流源和目标（包括标准控制台流和文件）的最佳方式是什么？*

- 1. std::cin 和 std::cout 的类型是什么？
- 2. 编写一个 ECHO 程序，它只需回显其输入，并可以以下述两种等价方式调用：

```
ECHO <infile >outfile
```

```
ECHO infile outfile
```

在大多数流行的命令行环境中，第一条命令假设程序从 cin 获取输入并将输出发送到 cout。第二条命令告诉程序从名为 infile 的文件获取输入，并将输出生成到名为 outfile 的文件中。程序应能够支持上述所有输入/输出选项。

#### 解决方案

##### 1. std::cin 和 std::cout 的类型是什么？

简短的答案是，cin 归结为：

```
std::basic_istream<char, std::char_traits<char> >
```

而 cout 归结为：

```
std::basic_ostream<char, std::char_traits<char> >
```

更详细的答案通过遵循一些标准 typedef 和模板来展示这种联系。首先，cin 和 cout 的类型分别为 std::istream 和 std::ostream。进而，它们被 typedef 为 std::basic_istream<char> 和 std::basic_ostream<char>。最后，在考虑默认模板参数后，我们得到了上述内容。

注意：如果你使用的是 iostreams 子系统的预标准实现，可能仍会看到中间类，例如 iostream_with_assign。这些类在标准中不存在。

##### 2. 编写一个 ECHO 程序，它只需回显其输入，并可以以下述两种等价方式调用：

```
ECHO <infile >outfile
```

```
ECHO infile outfile
```

##### 简洁解决方案

对于喜欢简洁代码的人来说，最简洁的解决方案是仅包含一条语句的程序：

```
// Example 1-1: A one-statement wonder
//
#include <fstream>
#include <iostream>

int main( int argc, char* argv[] )
{
    using namespace std;

    (argc > 2
     ? ofstream(argv[2], ios::out | ios::binary)
     : cout)
    <<
    (argc > 1
     ? ifstream(argv[1], ios::in | ios::binary)
     : cin)
    .rdbuf();
}
```

这之所以有效，是因为两个协作设施：首先，basic_ios 提供了一个方便的 rdbuf() 成员函数，用于返回给定流对象内部使用的 streambuf，在这里是 cin 或临时 fstream，两者都派生自 basic_ios。其次，basic_ostream 提供了一个 operator<<()，它接受这样的 basic_streambuf 对象作为输入，然后高兴地读取直到耗尽。正如法国人所说，“C’est ça”（“就是这样”）。

##### 迈向更灵活的解决方案

示例 1-1 中的方法有两个主要缺点：首先，简洁程度勉强可接受，极端的简洁不适合生产代码。

> **准则**
> 优先考虑可读性。避免编写简洁代码（简短但难以理解和维护）。摒弃混淆。

其次，尽管示例 1-1 回答了当前的问题，但它仅在你想逐字复制输入时才有用。这今天可能足够了，但如果明天你需要对输入进行其他处理，例如将其转换为大写、计算总计或删除每第三个字符呢？将来想要这样做可能是合理的，因此现在最好将处理工作封装在一个单独的函数中，该函数可以多态地使用正确类型的输入或输出对象：

```
#include <fstream>
#include <iostream>
int main( int argc, char* argv[] )
{
    using namespace std;
    fstream in, out;
    if( argc > 1 ) in.open( argv[1], ios::in | ios::binary );
    if( argc > 2 ) out.open( argv[2], ios::out | ios::binary );
    Process( in.is_open() ? in : cin,
             out.is_open() ? out : cout );
}
```

但是我们如何实现 Process()？在 C++ 中，有四种主要方式可以获得多态行为：虚函数、模板、重载和转换。前两种方法在此直接适用，以表达我们需要的多态类型。

###### 方法 A：模板（编译时多态）

第一种方法是使用模板实现编译时多态，这只要求传递的对象具有合适的接口（例如名为 rdbuf() 的成员函数）：

```
// Example 1-2(a): A templatized Process()
//
template<typename In, typename Out>
void Process( In& in, Out& out )
{
    // ... do something more sophisticated,
    //     or just plain "out << in.rdbuf();"...
}
```

###### 方法 B：虚函数（运行时多态）

第二种方法是使用运行时多态，它利用存在一个带有合适接口的公共基类这一事实：

```
// Example 1-2(b): First attempt, sort of okay
//
void Process( basic_istream<char>& in,
              basic_ostream<char>& out )
{
    // ... do something more sophisticated,
    //     or just plain "out << in.rdbuf();"...
}
```

请注意，在示例 1-2(b) 中，Process() 的参数不是 basic_ios<char>& 类型，因为那样将不允许使用 operator<<()。

当然，示例 1-2(b) 中的方法取决于输入和输出流是否派生自 basic_istream<char>& 和 basic_ostream<char>。这对于我们的示例来说恰好足够，但并非所有流都基于普通 char，甚至不基于 char_traits<char>。例如，宽字符流基于 wchar_t，而《Exceptional C++》[Sutter00] 的项目 2 和 3 展示了具有不同行为的用户定义特性的潜在用途（在这些情况下，ci_char_traits 提供了大小写不敏感性）。

因此，即使是方法 B 也应该使用模板，并让编译器适当地推断参数：

```
// Example 1-2(c): Better solution
//
template<typename C, typename T>
void Process( basic_istream<C,T>& in,
              basic_ostream<C,T>& out )
{
    // ... do something more sophisticated,
    //     or just plain "out << in.rdbuf();"...
}
```

##### 合理的工程原则

所有这些答案在其范围内都是“正确”的，但在这种情况下，我个人倾向于偏好方法 A。这是因为两条有价值的准则。第一条是：

> 准则
> 优先考虑可扩展性。
> >
> 避免编写仅解决当前问题的代码。编写可扩展的解决方案几乎总是更好——当然，前提是不要过度。

平衡的判断是经验丰富的程序员的一个标志。特别是，经验丰富的程序员了解如何在编写仅解决当前问题的特殊用途代码（短视、难以扩展）与编写用于解决本应是简单问题的宏大通用框架（疯狂的过度设计）之间取得正确的平衡。

与示例 1-1 中的方法相比，方法 A 的总体复杂度差不多，但更易于理解，而且更具可扩展性。与方法 B 相比，方法 A 同时更简单、更灵活；它更能适应新情况，因为它避免了被硬编码为仅与 iostreams 层次结构协同工作。





所以，如果两个选项在设计和实现上所需的精力差不多，且清晰度和可维护性也差不多，就优先考虑可扩展性。这条建议*并非*旨在给你一张通行证，让你过度设计、过度设计本应是简单的系统；我们已经太常这么做了。然而，这条建议鼓励你做的不仅仅是解决眼前的问题，当稍加思考能让你发现你正在解决的问题其实是更一般问题的特例时，就应该这样做。这一点尤其正确，因为为可扩展性而设计通常隐含着为封装而设计。

#### 准则

优先考虑封装。关注点分离。

尽可能地，一段代码——函数或类——应该只了解并负责一件事。

可以说，最好的一点是，方法 A 体现了良好的关注点分离。了解输入/输出源和接收器可能差异的代码，与了解如何实际执行工作的代码是分开的。这种分离也使代码的意图更清晰，更易于人类阅读和理解。良好的关注点分离是良好工程的第二个标志，我们将在这些条目中反复看到。

### 条目 2：谓词，第 1 部分：remove() 移除什么

难度：4

本条目让你测试标准算法技能。标准库算法 remove() 实际上做什么，你又该如何编写一个泛型函数来仅移除容器中的第三个元素？

- 1. std::remove() 算法做什么？请具体说明。
- 2. 编写代码，从 std::vector<int> 中移除所有等于 3 的值。
- 3. 你团队中的一位程序员编写了以下替代代码片段，用于移除容器中的第 n 个元素。

```
// Method 1: Write a special-purpose
// remove_nth algorithm.
template<typename FwdIter>
FwdIter remove_nth(FwdIter first, FwdIter last, size_t n)
{
    /* ... */
}
```

```
// Method 2: Write a function object which returns
// true the nth time it's applied, and use
// that as a predicate for remove_if.

class FlagNth
{
public:
    FlagNth( size_t n ) : current_(0), n_(n) { }

template<typename T>
bool operator()( const T& ) { return ++current_ == n_; }

private:
    size_t      current_;
    const size_t n_;
};

// Example invocation
... remove_if( v.begin(), v.end(), FlagNth(3) ) ...
```

- a) 实现方法 1 中缺失的部分。
- b) 哪种方法更好？为什么？讨论任一方案可能存在的问题。

## 解答

## remove() 移除什么

- 1. std::remove() 算法做什么？请具体说明。

标准算法 remove() 不会从容器中物理移除对象；remove() 完成其操作后，容器的大小保持不变。相反，remove() 会将“未移除”的对象前移，以填充被移除对象留下的空隙，在末尾为每个被移除的对象留下一个“死”对象。最后，remove() 返回一个指向第一个“死”对象的迭代器，或者如果没有对象被移除，remove() 返回 end() 迭代器。

例如，考虑一个包含以下九个元素的 vector<int> v：

- 1 2 3 1 2 3 1 2 3

假设你使用了以下代码来尝试从容器中移除所有 3：

```
// Example 2-1
//
remove( v.begin(), v.end(), 3 ); // subtly wrong
```

会发生什么？答案大致如下：

![](img/f51baeab982efeb9138d200070538a86_22_0.png)

需要移除三个对象，其余对象被复制以填充空隙。容器末尾的对象可能保留其原始值（1 2 3），也可能不保留；不要依赖这一点。再次注意，容器的大小保持不变。

如果你想知道为什么 remove() 是这样工作的，最基本的原因是 remove() 作用于迭代器范围，而不是容器，并且不存在这样的迭代器操作：‘将此迭代器指向的元素从其所在的容器中移除。’要做到这一点，我们必须直接访问容器。有关 remove() 的更多信息，另请参阅 Andrew Koenig 在 [Koenig99] 中对此主题的详细论述。

- 2. 编写代码，从 std::vector<int> 中移除所有等于 3 的值。

以下是一行代码来完成此操作，其中 v 是一个 vector<int>：

```
// Example 2-2: Removing 3's from a vector<int> v
// erase( remove( v.begin(), v.end(), 3 ), v.end() );
```

对 remove( v.begin(), v.end(), 3 ) 的调用完成实际工作，并返回指向第一个“死”元素的迭代器。从该点到 v.end() 调用 erase() 可移除死元素，使 vector 仅包含未移除的对象。

- 3. 你团队中的一位程序员编写了以下替代代码片段，用于移除容器中的第 n 个元素。

```
// Example 2-3(a)
// Method 1: Write a special-purpose
// remove_nth algorithm.
// template<typename FwdIter>
FwdIter remove_nth( FwdIter first, FwdIter last, size_t n )
{
    /* ... */
}
```

```
// Example 2-3(b)
// Method 2: Write a function object which returns
// true the nth time it's applied, and use
// that as a predicate for remove_if.
class FlagNth
{
public:
    FlagNth( size_t n ) : current_(0), n_(n) { }
    template<typename T>
    bool operator()( const T& ) { return ++current_ == n_; }
private:
    size_t      current_;
    const size_t n_;
};
// Example invocation
... remove_if( v.begin(), v.end(), FlagNth(3) ) ...
```

- a) 实现方法 1 中缺失的部分。

人们经常提出与以下代码具有相同错误的实现。你也犯了吗？

```
// Example 2-3(c): Can you see the problem(s)?
//
template<typename FwdIter>
FwdIter remove_nth( FwdIter first, FwdIter last, size_t n )
{
    for( ; n > 0; ++first, --n )
    {
        if( first != last )
        {
            FwdIter dest = first;
            return copy( ++first, last, dest );
        }
    }
    return last;
}
```

示例 2-3(c) 中有一个问题，而这个问题有两个方面：

- 1. 正确的前提条件：我们不要求 n <= distance( first, last )，因此初始循环可能会将 first 移过 last，此时 [first,last) 不再是有效的迭代器范围。如果是这样，在函数的其余部分，就会发生糟糕的事情。

- 2. 效率：假设我们决定记录（并测试！）一个前提条件，即 n 对给定范围有效，作为解决问题 #1 的方法。那么我们仍然应该完全摒弃迭代器前进循环，而直接编写 advance( first, n )。标准的迭代器 advance() 算法已经了解迭代器类别，并会针对随机访问迭代器自动优化。特别是，对于随机访问迭代器，它将以常数时间执行，而不是其他迭代器所需的线性时间。

以下是一个合理的实现：

```
// Example 2-3(d): Solving the problems
//
// Precondition:
//   - n must not exceed the size of the range
//
template<typename FwdIter>
FwdIter remove_nth( FwdIter first, FwdIter last, size_t n )
{
  // Check precondition. Incurs overhead in debug mode only.
  assert( distance( first, last ) >= n );

  // The real work.
  advance( first, n );
  if( first != last )
  {
    FwdIter dest = first;
    return copy( ++first, last, dest );
  }
  return last;
}
```

- b) 哪种方法更好？为什么？讨论任一方案可能存在的问题。

方法 1 有两个优势：

- 1. 它是正确的。

- 2. 它可以利用迭代器特性，具体来说是迭代器类别，因此对于随机访问迭代器可以表现得更好。

方法 2 有相应的劣势，我们将在本迷你系列的第二部分中详细分析。

### 条目 3：谓词，第 2 部分：状态问题

难度：7

承接条目 2 中的介绍，我们现在来考察“有状态”的谓词。它们是什么？何时有用？它们与标准容器和算法的兼容性如何？

- 1. 什么是谓词，它们在 STL 中如何使用？给出一个示例。
- 2. “有状态”谓词何时有用？给出示例。
- 3. 为了使有状态谓词正确工作，对算法有什么要求？

## 解答

## 一元和二元谓词

- 1. 什么是谓词，它们在 STL 中如何使用？

谓词是指向函数的指针，或者是函数对象（提供函数调用运算符 operator()() 的对象），它对关于对象的问题给出是/否答案。许多算法使用谓词来对其操作的每个元素做出决定，因此谓词 pred 在以下使用方式下应能正确工作：

```
// Example 3-1(a): Using a unary predicate
//
if( pred( *first ) )
{
    /* ... */
}
```

从这个示例可以看出，pred 应返回一个可以作为真值测试的值。注意，谓词只能通过解引用的迭代器使用 const 函数。

有些谓词是二元的——也就是说，它们接受两个对象（通常是解引用的迭代器）作为参数。这意味着二元谓词 bpred 在以下使用方式下应能正确工作：

```
// Example 3-1(b): Using a binary predicate
//
if( bpred( *first1, *first2 ) )
{
    /* ... */
}
```



## 给出一个示例。

考虑以下标准算法 find_if() 的实现：

```cpp
// Example 3-1(c): A sample find_if()
template<typename Iter, typename Pred> inline
Iter find_if( Iter first, Iter last, Pred pred )
{
    while( first != last && !pred(*first) )
    {
        ++first;
    }
    return first;
}
```

这个算法的实现按顺序访问范围 [first, last) 中的每个元素，将谓词函数指针或对象 pred 应用于每个元素。如果存在使谓词求值为 true 的元素，find_if() 返回指向第一个此类元素的迭代器。否则，find_if() 返回 last 以表明未找到满足谓词的元素。

我们可以像下面这样将 find_if() 与函数指针谓词一起使用：

```cpp
// Example 3-1(d):
// Using find_if() with a function pointer.
//
bool GreaterThanFive( int i )
{
    return i > 5;
}

bool IsAnyElementGreaterThanFive( vector<int>& v )
{
    return find_if( v.begin(), v.end(), GreaterThanFive )
        != v.end();
}
```

下面是相同的示例，只是使用函数对象而不是自由函数来使用 find_if()：

```cpp
// Example 3-1(e):
// Using find_if() with a function object.
//
class GreaterThanFive : public std::unary_function<int, bool>
{
public:
    bool operator()( int i ) const
    {
        return i > 5;
    }
};

bool IsAnyElementGreaterThanFive( vector<int>& v )
{
    return find_if( v.begin(), v.end(), GreaterThanFive() )
        != v.end();
}
```

在这个示例中，使用函数对象而非自由函数似乎并没有多大好处，是吧？但这很好地引出了我们的其他问题，在这些问题中，函数对象表现出了更大的灵活性。

## 2. 什么时候“有状态”的谓词会有用？举例说明。

接着示例 3-1(d) 和 3-1(e) 的内容，下面是自由函数不太容易做到的事情，除非使用类似静态变量的东西：

```cpp
// Example 3-2(a):
// Using find_if() with a more general function object.
//
class GreaterThan : public std::unary_function<int, bool>
{
public:
    GreaterThan( int value ) : value_( value ) { }
    bool operator()( int i ) const
    {
        return i > value_;
    }

private:
    const int value_;
};

bool IsAnyElementGreaterThanFive( vector<int>& v )
{
    return find_if( v.begin(), v.end(), GreaterThan(5) )
        != v.end();
}
```

这个 GreaterThan 谓词具有成员数据，用于记住一个值，在这里就是它应该将每个元素与之比较的值。你已经可以看出，这个版本比示例 3-1(d) 和 3-1(e) 中的特殊用途代码更易于使用——也更可重用——而其中很大一部分能力来自能够像这样在对象内部存储局部信息。

再进一步，我们最终得到了更加通用的东西：

```cpp
// Example 3-2(b):
// Using find_if() with a fully general function object.
//
template<typename T>
class GreaterThan : public std::unary_function<T, bool>
{
public:
    GreaterThan( T value ) : value_( value ) { }

    bool operator()( const T & t ) const
    {
        return t > value_;
    }

private:
    const T value_;
};

bool IsAnyElementGreaterThanFive( vector<int>& v )
{
    return find_if( v.begin(), v.end(), GreaterThan<int>( 5 ) )
        != v.end();
}
```

所以我们可以看到，使用存储值的谓词会带来一些可用性上的好处。

## 下一步：有状态谓词

示例 3-2(a) 和 3-2(b) 中的谓词都有一个重要属性：副本是等价的。也就是说，如果你复制一个 GreaterThan<int> 对象，它在各方面都与原对象表现相同，可以互换使用。这一点很重要，正如我们将在问题 3 中看到的那样。

有些人尝试编写更进一步的有状态谓词，即在使用过程中发生变化的谓词——也就是说，应用谓词的结果取决于其之前应用的历史。在示例 3-2(a) 和 3-2(b) 中，对象确实携带了一些内部值，但这些值在构造时就固定了；它们不是对象生命周期中可以改变的状态。当我们谈论有状态谓词时，我们主要指的是具有可变状态的谓词，使得谓词对象对随时间发生在它身上的事情敏感，就像一个小型状态机。1

此类有状态谓词的示例出现在书籍中。特别是，人们尝试编写能够跟踪其应用对象的各种信息的谓词。例如，人们提出了能够记住其应用对象的值的谓词，以便执行计算（例如，只要迄今应用对象的值的平均值大于 50，或者总和小于 100，就返回 true，等等）。我们刚刚在项目 2，问题 #3 中看到了这种有状态谓词的一个具体示例：

```cpp
// Example 3-2(c)
// (From Item 2, Example 2-3(b))
//
// Method 2: Write a function object which returns
// true the nth time it's applied, and use
// that as a predicate for remove_if.
//
class FlagNth
{
public:
  FlagNth( size_t n ) : current_(0), n_(n) { }

  template<typename T>
  bool operator()( const T& ) { return ++current_ == n_; }

private:
  size_t current_;
  const size_t n_;
};
```

像上面这样的有状态谓词对其在操作范围内应用于元素的方式敏感。这个特定的谓词既取决于它被应用的次数，也取决于它在范围内应用于元素的顺序（例如，如果与 remove_if() 之类的东西一起使用）。

有状态谓词与非有状态谓词之间的主要区别在于，对于有状态谓词，副本不等价。显然，算法不能复制一个 FlagNth 对象，并将一个对象应用于某些元素，另一个对象应用于其他元素。那根本不会给出预期的结果，因为两个谓词对象会独立更新它们的计数，都无法标记正确的第 n 个元素；每个只能标记它碰巧被应用到的第 n 个元素。

问题是，在示例 3-2(c) 中，方法 2 可能试图以这种方式使用 FlagNth 对象：

```cpp
// Example invocation

... remove_if( v.begin(), v.end(), FlagNth(3) ) ...
```

“看起来合理，我也用过这种技术，”有些人可能会说。“我刚读过一本 C++ 书，演示了这种技术，所以它一定没问题，”有些人可能会说。好吧，事实是，这种技术在你的实现上（或书中出错的作者所使用的实现上）可能碰巧有效，但它不能保证在所有实现上可移植地工作，甚至不能保证在你（或那位作者）当前正在使用的实现的下一个版本上工作。

让我们通过在问题 #3 中更详细地检查 remove_if() 来看看为什么：

## 3. 为了使有状态谓词正确工作，算法需要满足哪些要求？

为了使有状态谓词与算法真正有用，算法通常需要保证关于其使用谓词的两点：

- a) 算法不得复制谓词（也就是说，它应该始终使用给定的同一个对象），以及
- b) 算法必须按某种已知顺序将谓词应用于范围中的元素（通常是从第一个到最后一个）。

不幸的是，标准并不要求标准算法满足这两个保证。尽管有状态谓词出现在书籍中，但在标准与书籍之间的较量中，标准胜出。标准确实为标准算法规定了其他事项，例如性能复杂性和谓词被应用的次数，但特别是，它从未为任何算法指定要求 (a)。

例如，考虑 std::remove_if()：

- a) 标准库实现通常通过 find_if() 来实现 remove_if()，并按值将谓词传递给 find_if()。这会导致谓词表现出意外行为，因为实际传递给 remove_if() 的谓词对象不一定被应用到范围中的每个元素一次。相反，保证被应用到每个元素一次的是谓词对象或其副本。这是因为符合标准的 remove_if() 可以假设谓词的副本是等价的。
- b) 标准要求传递给 remove_if() 的谓词被应用恰好 last - first 次，但没有说明顺序。可以编写一个符合标准的 remove_if() 实现，它不按顺序将谓词应用于元素，虽然这有点令人讨厌。关键是，如果标准没有要求，你就不能可移植地依赖它。

“好吧，”你问道，“难道就没有办法让像 FlagNth 这样的有状态谓词与标准算法可靠地一起工作吗？”不幸的是，答案是否定的。

好了好了，我已经能听到那些使用引用计数技术来解决上述谓词复制问题 (a) 的人发出的抗议声了。是的，你可以共享谓词状态，这样谓词就可以安全地复制而不改变其在应用于对象时的语义。下面的代码使用了这种技术（针对合适的 CountedPtr 模板；后续问题：提供 CountedPtr 的合适实现）：

```cpp
// Example 3-3(a): A (partial) solution
// that shares state between copies.
//
class FlagNthImpl
```





```cpp
class FlagNthImpl
{
public:
    FlagNthImpl( size_t n ) : i(0), n(n) { }
    size_t i;
    const size_t n;
};

class FlagNth
{
public:
    FlagNth( size_t n )
        : pimpl_( new FlagNthImpl( n ) )
    {
    }

    template <typename T>
    bool operator()( const T& )
    {
        return ++(pimpl_->i) == pimpl_->n;
    }

private:
    CountedPtr<FlagNthImpl> pimpl_;
};
```

但这既不能，也无法解决上述的排序问题（b）。也就是说，你作为程序员，完全依赖于算法应用谓词的顺序。无法绕过这一点，即使使用花哨的指针技术也不行，除非算法本身保证遍历顺序。

## 后续问题

上述的后续问题是提供计数指针（Counted Ptr）的一个合适实现，这是一种智能指针，制作新副本只需指向相同的表示，最后被销毁的副本会清理已分配的对象。下面是一个可行的实现，尽管为了生产环境还可以进一步增强：

```cpp
template <typename T>
class CountedPtr
{
private:
    class Impl
    {
    public:
        Impl( T* pp ) : p( pp ), refs( 1 ) { }

        ~Impl() { delete p; }

        T* p;
        size_t refs;
    };

    Impl* impl_;

public:
    explicit CountedPtr( T* p )
        : impl_( new Impl( p ) ) { }
    ~CountedPtr() { Decrement(); }
    CountedPtr( const CountedPtr& other )
        : impl_( other.impl_ )
    {
        Increment();
    }
    CountedPtr& operator=( const CountedPtr& other )
    {
        if( impl_ != other.impl_ )
        {
            Decrement();
            impl_ = other.impl_;
            Increment();
        }
        return *this;
    }
    T* operator->() const
    {
        return impl_->p;
    }
    T& operator*() const
    {
        return *(impl_->p);
    }
private:
    void Decrement()
    {
        if( --(impl_->refs) == 0 )
        {
            delete impl_;
        }
    }
    void Increment()
    {
        ++(impl_->refs);
    }
};
```

### 第 4 条：可扩展模板：通过继承还是特性？

**难度：7**

本条回顾特性模板，并演示一些酷炫的特性技术。即使没有特性，模板也能了解其类型的哪些信息——又能对此做什么？答案既巧妙又启发性，不仅适用于编写 C++ 库的人。

- 1. 什么是特性类？

- 2. 演示如何检测并利用模板参数的成员，使用以下激励案例：你想要编写一个类模板 C，它只能在具有名为 Clone() 的成员函数的类型上实例化，该函数不接受参数并返回指向同种对象的指针。

```cpp
// T must provide T* T::Clone() const
template<typename T>
class C
{
  // ...
};
```

注意：很明显，如果 C 编写的代码只是尝试在没有参数的情况下调用 T::Clone()，那么如果没有可以无参数调用的 T::Clone()，此类代码将无法编译。但这不足以回答这个问题，因为尝试在没有参数的情况下调用 T::Clone() 也可能成功调用带有默认参数和/或不返回 T* 的 Clone()。这里的目标是专门强制 T 提供一个完全如下所示的函数：T* T::Clone() const。

- 3. 一位程序员想要编写一个模板，该模板可以要求（或仅检测）其实例化的类型是否具有 Clone() 成员函数。程序员决定通过要求提供此类 Clone() 的类必须从预定义的 Cloneable 基类派生来实现这一点。演示如何编写以下模板：

```cpp
template<typename T>
class X
{
  // ...
};
```

- a) 要求 T 派生自 Cloneable；以及
- b) 如果 T 派生自 Cloneable，则提供替代实现，否则以某种默认模式工作。

- 4. #3 中的方法是要求/检测 Clone() 是否可用的最佳方式吗？描述替代方案。

- 5. 对于模板来说，知道其参数类型 T 派生自某个其他类型有多大用处？了解这种派生关系是否能带来在没有继承关系的情况下也无法实现的好处？

### 解答

### 1. 什么是特性类？

引用 C++ 标准 [C++98] 中的 17.1.18，特性类是

> 一个封装了一组类型和函数的类，这些类型和函数是模板类和模板函数操作其实例化类型的对象所必需的。²

其思想是，特性类是模板的实例，用于携带关于特性模板所实例化的类型的额外信息——具体来说，是其他模板可以使用的信息。好处在于，特性类 T<C> 让我们能够记录关于类 C 的此类额外信息，而无需对 C 做任何更改。

例如，在标准库中，std::char_traits<T> 提供关于字符类型 T 的信息，特别是如何比较和操作此类 T 对象。此信息用于 std::basic_string 和 std::basic_ostream 等模板，使它们能够处理不一定是 char 或 wchar_t 的字符类型，包括处理你为其提供合适的 std::char_traits 特化的用户定义类型。同样，std::iterator_traits 提供关于迭代器的信息，其他模板（尤其是算法和容器）可以很好地利用这些信息。甚至 std::numeric_limits 也参与其中，提供关于你特定平台和编译器上各种数值类型的功能和行为的信息。

有关更多示例，请参见：

- 关于智能指针成员的第 30 条和第 31 条
- Exceptional C++ [Sutter00] 第 2 条和第 3 条，展示了如何自定义 std::char_traits 以自定义 std::basic_string 的行为
- 2000 年 4 月、5 月和 6 月的 C++ Report 期刊，其中包含了几篇关于特性的优秀专栏

2. 这里的 encapsulates 是指将事物集中在一起，而不是隐藏在外壳之后。特性类中的一切通常都是公有的，而且它们确实通常被实现为 struct 模板。

### 要求成员函数

- 2. 演示如何检测并利用模板参数的成员，使用以下激励案例：你想要编写一个类模板 C，它只能在具有名为 Clone() 的成员函数的类型上实例化，该函数不接受参数并返回指向同种对象的指针。

```cpp
// Example 4-2
//
// T must provide T* T::Clone() const
template<typename T>
class C
{
    // ...
};

```

注意：很明显，如果 C 编写的代码只是尝试在没有参数的情况下调用 T::Clone()，那么如果没有可以无参数调用的 T::Clone()，此类代码将无法编译。

为了说明上述最后一点，请考虑以下示例：

```cpp
// Example 4-2(a): Initial attempt,
// sort of requires Clone()
//
// T must provide T* T::Clone() const
template<typename T>
class C
{
public:
    void SomeFunc( const T* t )
    {
        // ...
        t->Clone();
        // ...
    }
};

```

示例 4-2(a) 的第一个问题是，它实际上并不一定要求任何东西。在模板中，只有实际使用的成员函数才会被实例化。如果 SomeFunc() 从未被使用，它将永远不会被实例化，因此 C 可以轻松地与不具有任何类似 Clone() 成员的类型 T 一起实例化。

解决方案是将强制执行要求的代码放入一定会被实例化的函数中。许多人将其放在构造函数中，因为不可能不以某种方式调用 C 的构造函数就使用 C，对吧？（例如，[Stroustrup94] 中提到了这种方法。）诚然，但可能有多个构造函数。那么，为了保险起见，我们必须将强制执行要求的代码放入每个

- 3. 最终，所有编译器都会正确处理这条规则。你的编译器可能仍然会实例化所有函数，而不仅仅是被使用的函数。





构造函数。一个更简单的解决方案是将其放在析构函数中。毕竟，只有一个析构函数，而且不太可能在不调用其析构函数的情况下使用C（通过动态创建C对象且永不删除它）。因此，也许，析构函数是要求强制代码所在的一个稍微简单的地方：

```
// Example 4-2(b): Revised attempt, requires Clone()
//
// T must provide /*...*/ T::Clone( /*...*/ )
template<typename T>
class C
{
public:
    ~C()
    {
        // ...
        const T t; // kind of wasteful, plus also requires
        // that T have a default constructor
        t.Clone();
        // ...
    }
};
```

这仍然不完全令人满意。暂且搁置此事，但我们很快会回来，在多思考一下之后进一步改进这种强制机制。

这留给我们第二个问题：示例4-2(a)和4-2(b)与其说是在测试约束，不如说只是依赖它。（在示例4-2(b)的情况下，情况更糟，因为4(b)以一种浪费的方式这样做，仅为了尝试强制约束而添加不必要的运行时代码。）

**但这还不足以回答这个问题**，因为仅仅尝试不带参数调用`T::Clone()`也会成功调用一个带有默认参数和/或不返回`T*`的`Clone()`。

示例4-2(a)和4-2(b)中的代码，如果存在一个形如`T* T::Clone()`的函数，确实会运行得非常好。问题是，如果存在一个函数`void T::Clone()`，或者`T* T::Clone( int n = 42 )`，或者其他一些古怪的变体签名，例如`T* T::Clone( const char* = "xyzzy" )`，只要它可以不带参数调用，它也会运行得非常好。（更何况，即使根本没有`Clone()`成员函数，只要有一个宏将名称`Clone`更改为其他东西，它也能工作，但对此我们无能为力。）

所有这些在某些应用中可能没问题，但这不是问题所要求的。我们想要实现的是更强的东西：

**这里的目标是专门强制`T`提供一个看起来完全像这样的函数：**`T* T::Clone() const`。

下面是一种可以做到的方法：

```
// Example 4-2(c): Better, requires
// exactly T* T::Clone() const
// T must provide T* T::Clone() const
template<typename T>
class C
{
public:
    // in C's destructor (easier than putting it
    // in every C constructor):
    ~C()
    {
        T* (T::*test)() const = &T::Clone;
        // ...
        // suppress warnings about unused variables
        // this unused variable is likely to be optimized
        // away entirely
    }
    // ...
};
// ...
```

或者，一种更简洁且更具可扩展性的方法：

```
// Example 4-2(d): Alternative way of requiring
// exactly T* T::Clone() const
// T must provide T* T::Clone() const
template<typename T>
class C
{
    bool ValidateRequirements() const
    {
        T* (T::*test)() const = &T::Clone;
        // ...
        // suppress warnings about unused variables
        return true;
    }

public:
    // in C's destructor (easier than putting it
    // in every C constructor):
    ~C()
    {
        assert( ValidateRequirements() );
    }

    // ...
};
```

拥有一个ValidateRequirements()函数是可扩展的，因为它为我们提供了一个干净整洁的地方来添加任何未来的要求检查。在assert()中调用它还能进一步确保所有要求机制的痕迹都会从发布版本中消失。

## 约束类

不过，还有一种更干净的方法。以下技术由Bjarne Stroustrup在他的C++风格与技术FAQ [StroustrupFAQ]中公开，他将使用函数指针的功劳归于Alex Stepanov和Jeremy Siek。4

假设我们编写以下HasClone约束类：

```
// Example 4-2(e): Using constraint inheritance
// to require exactly T* T::Clone() const
//
// HasClone requires that T must provide
//   T* T::Clone() const
template<typename T>
class HasClone
{
public:
  static void Constraints()
  {
    T* (T::*test) const = &T::Clone;
    test; // suppress warnings about unused variables
  }
  HasClone() { void (*p)() = Constraints; }
};
```

现在我们有一种优雅——我敢说“酷”吗？——在编译时强制约束的方法：

```
template<typename T>
class C : HasClone<T>
{
}; // ...
```

这个想法很简单：每个C构造函数都必须调用HasClone<T>的默认构造函数，而该构造函数除了测试约束外什么也不做。如果约束测试失败，大多数编译器会发出相当可读的错误消息。HasClone<T>派生相当于对T的某个特征进行断言，以易于诊断的方式。

## 要求继承，第一种方案：IsDerivedFrom1值辅助类

3. 一位程序员想要编写一个模板，它可以要求（或仅检测）实例化的类型是否具有Clone()成员函数。程序员决定通过要求提供此类Clone()的类必须从预定义的Cloneable基类派生来实现这一点。演示如何编写以下模板：

```
template<typename T>
class X
{
// ...
};
```

### a) 要求T从Cloneable派生

我们将看看两种方法。两种都有效。第一种方法有点棘手且复杂；第二种简单而优雅。考虑这两种方法很有价值，因为它们都展示了值得了解的有趣技术，尽管其中一种技术在这里更适用。

第一种方法基于Andrei Alexandrescu在《类型与值之间的映射》[Alexandrescu00a]中的想法。首先，我们定义一个辅助模板来测试候选类型D是否从B派生。它通过确定指向D的指针是否可以转换为指向B的指针来做出此判断。以下是一种类似于Alexandrescu方法的做法：

```
// Example 4-3(a): An IsDerivedFrom1 value helper
// Advantages: Can be used for compile-time value test
// Drawbacks: Pretty complex
//
template<typename D, typename B>
class IsDerivedFrom1
{
class No {};
class Yes { No no[2]; };
static Yes Test( B* ); // declared, but not defined
static No Test( ... ); // declared, but not defined
public:
enum { Is = sizeof(Test(static_cast<D*>(0))) == sizeof(Yes) };
};
```

明白吗？在继续阅读之前，先思考一下这段代码。

上述技巧依赖于三点：

- 1. Yes和No的大小不同。这是通过让Yes包含一个不止一个No对象的数组来保证的。（无论如何，两个否定有时确实会构成肯定。这次它确实不是一个“不不”。）
- 2. 重载决策和确定sizeof的值都在编译时执行，而不是在运行时。
- 3. 枚举值在编译时求值，并且可以在编译时使用。

让我们更详细地分析枚举定义。首先，最内层部分是：

```
Test(static_cast<D*>(0))
```

这一切所做的只是提及一个名为Test的函数，并假装将一个D*传递给它——在这里，一个适当转换的空指针就足够了。请注意，这里实际上没有做任何事情，也没有生成任何代码，因此指针从未被解引用，甚至根本没有被实际创建。我们所做的只是创建一个带类型的表达式。现在，编译器知道D是什么，并将在编译时应用重载决策来决定应该选择Test()的哪个重载。如果D*可以转换为B*，那么Test(B*)（返回Yes）将被选中；否则，Test(...)（返回No）将被选中。

那么，显而易见的下一步是检查将选择哪个重载：

```
sizeof(Test(static_cast<D*>(0))) == sizeof(Yes)
```

这个表达式仍然完全在编译时求值，如果D*可以转换为B*，则结果为1，否则为0。这基本上就是我们想要知道的一切，因为D*可以转换为B*当且仅当D从B派生，或者D与B是同一类型。

既然我们已经算出了需要知道的东西，我们只需要将结果存储在某个地方。这个“某个地方”必须是一个可以在编译时设置和使用其值的地方。幸运的是，枚举正好符合要求：

```
enum { Is = sizeof(Test(static_cast<D*>(0))) == sizeof(Yes) };
```

在这种情况下，出于我们的Cloneable目的，我们不关心D和B是否是同一类型。我们只想知道D是否可以作为B多态地使用，而这正是IsDerivedFrom1所测试的。确实，B可以作为B使用。

就是这样。我们现在可以使用这个设施来帮助构建问题的答案，具体如下：

```
// Example 4-3(a), continued: Using IsDerivedFrom1
// helper to enforce derivation from Cloneable
//
template<typename T>
class X
```

- 5. 或者B恰好是 void。





```
{
 bool ValidateRequirements() const
 {
   // typedef needed because otherwise , will be
   // interpreted as delimiting macro parameters to assert
   typedef IsDerivedFrom1<T, Cloneable> Y;

   // a runtime check, but one that can be turned
   // into a compile-time check without much work
   assert( Y::Is );

   return true;
 }
}

public:
 // in X's destructor (easier than putting it
 // in every X constructor):
 ~X()
 {
   assert( ValidateRequirements() );
 }

};// ...
```

## 要求继承，第 2 版：IsDerivedFrom2 约束基类

到目前为止，你可能已经注意到，我们可以使用 Stroustrup 的方法来创建一个功能等效的版本，在语法上更优雅：

```
// Example 4-3(b): An IsDerivedFrom2 constraints base class
// Advantages: Compile-time evaluation
// Simpler to use directly
// Drawbacks: Not directly usable for compile-time value test
template<typename D, typename B>
class IsDerivedFrom2
{
 static void Constraints(D* p)
 {
   B* pb = p;
   pb = p; // suppress warnings about unused variables
 }

protected:
 IsDerivedFrom2() { void(*p)(D*) = Constraints; }
 };
```

```
// Force it to fail in the case where B is void

template<typename D>
class IsDerivedFrom2<D, void>
{
  IsDerivedFrom2() { char* p = (int*)0; /* error */ }
};
```

现在检查要简单得多：

```
// Example 4-3(b), continued: Using IsDerivedFrom2
// constraints base to enforce derivation from Cloneable
//
template<typename T>
class X : IsDerivedFrom2<T, Cloneable>
{
  // ...
};
```

## 要求继承，第 3 版：合并的 IsDerivedFrom

IsDerivedFrom1 相对于 IsDerivedFrom2 的主要优势在于，IsDerivedFrom1 提供了一个在编译时生成并可测试的枚举值。这在本节展示的类 X 示例中并不重要，但在下一节中会很重要，届时我们希望基于这样的值在编译时切换不同的 traits 实现。另一方面，IsDerivedFrom2 在常见情况下提供了显著的易用性，即当我们只需要对模板参数施加要求以确保某些设施存在，而无需做任何花哨的事情（例如在备选实现之间进行选择）时。我们可以直接提供两个版本，但重复且相似的功能是一个问题，尤其是在命名方面。我们无法比目前做得更好来区分它们，即在名称上附加一些后缀使其不同，这样用户就必须始终记住他们想要的是 IsDerivedFrom1 还是 IsDerivedFrom2。这很丑陋。

何不鱼和熊掌兼得呢？让我们直接合并这两种方法：

```
// Example 4-3(c): An IsDerivedFrom constraints base
// with testable value
//
template<typename D, typename B>
class IsDerivedFrom
{
  class No { };
  class Yes { No no[2]; };
  static Yes Test(B *); // not defined
  static No Test(...); // not defined
  static void Constraints(D* p) { B* pb = p; pb = p; }

public:
    enum { Is = sizeof(Test(static_cast<D*>(0))) == sizeof(Yes) };
    IsDerivedFrom() { void(*p)(D*) = Constraints; }
};
```

## 选择备选实现

3(a) 中的解决方案很好，它们会确保 T 必须是 Cloneable。但如果它不是 Cloneable 呢？如果我们可以采取一些备选操作呢？也许我们可以让事情更加灵活——这引出了问题的第二部分。

- b) [...] 如果 T 派生自 Cloneable，则提供备选实现，否则以默认模式工作。

为此，我们引入了那句著名的“额外间接层”，它能解决许多计算问题。在此例中，额外的间接层采用辅助模板的形式：X 将使用示例 4-3(c) 中的 IsDerivedFrom，并使用辅助模板的偏特化来在“是 Cloneable”和“不是 Cloneable”的实现之间切换。（请注意，这需要 IsDerivedFrom1 中的可在编译时测试的值，该值也已合并到 IsDerivedFrom 中，以便我们有可供测试的内容来在不同实现之间切换。）

```
// Example 4-3(d): Using IsDerivedFrom to make use of
// derivation from Cloneable if available, and do
// something else otherwise.
//
template<typename T, int>
class XImpl
{
    // general case: T is not derived from Cloneable
};

template<typename T>
class XImpl<T, 1>
{
    // T is derived from Cloneable
};

template<typename T>
class X
{
    XImpl<T, IsDerivedFrom<T, Cloneable>::Is> impl_;
    // ... delegates to impl_ ...
};
```

你看到这是如何工作了吗？让我们通过一个快速示例来演示：

```
class MyCloneable : public Cloneable { /*...*/ };
```

```
X<MyCloneable> x1;
```

X<T> 的 impl_ 具有类型：

```
XImpl<T, IsDerivedFrom<T, Cloneable>::Is>
```

在此例中，T 是 MyCloneable，因此 X<MyCloneable> 的 impl_ 具有类型：

```
XImpl<MyCloneable, IsDerivedFrom<MyCloneable, Cloneable>::Is>
```

其值为：

```
XImpl<MyCloneable, 1>
```

这使用了 XImpl 的特化，利用了 MyCloneable 派生自 Cloneable 的事实。但如果我们用其他类型实例化 X 呢？考虑：

```
X<int> x2;
```

现在 T 是 int，因此 X<int> 的 impl_ 具有类型：

```
XImpl<int, IsDerivedFrom<int, Cloneable>::Is>
```

其值为：

```
XImpl<int, 0>
```

这使用了未特化的 XImpl。很妙，不是吗？一旦写好，使用起来也不难。从用户的角度来看，复杂性都隐藏在 X 内部。从 X 的作者角度来看，这只是直接重用 IsDerivedFrom 中已封装的机制，而无需理解其中的魔法是如何工作的。

请注意，我们并没有大量增加模板实例化。对于任何给定的 T，只会实例化一个 XImpl<T, ...>，要么是 XImpl<T, 0>，要么是 XImpl<T, 1>。虽然 XImpl 的第二个参数理论上可以取任何整数值，但我们在此设置中使得该整数只能是 0 或 1。（既然如此，为什么不使用 bool 而不是 int 呢？答案是出于可扩展性：使用 int 没有坏处，并且这样做可以在将来根据需要轻松添加更多备选实现——例如，如果我们以后想要支持另一个具有类似 Cloneable 的基类但接口不同的层次结构。）

## 要求与 Traits

- 4. 第 #3 种方法是要求/检测 Clone() 可用性的最佳方式吗？请描述替代方案。

问题 #3 中的方法很妙，但我倾向于在许多情况下更喜欢 traits——它们大致同样简单（除非需要为层次结构中的每个类进行特化），并且如条目 30 和 31 所示，它们更具可扩展性。

其思路是创建一个 traits 模板，在此例中，其唯一目的是实现 Clone() 操作。该 traits 模板很像 XImpl，即会有一个通用的未特化版本来执行通用操作，以及可能存在多个特化版本来处理那些提供更好或仅仅是不同克隆方式的类。

```
// Example 4-4: Using traits instead of IsDerivedFrom
// to make use of Cloneability if available, and do
// something otherwise. Requires writing a
// specialization for each Cloneable class.
//
template<typename T>
class XTraits
{
public:
  // general case: use copy constructor
  static T* Clone( const T* p ) { return new T( *p ); }
};

template<>
class XTraits<MyCloneable>
{
public:
  // MyCloneable is derived from Cloneable, so use Clone()
  static MyCloneable* Clone( const MyCloneable* p )
  {
    return p->Clone();
  }
};

// ... etc. for every class derived from Cloneable
```

X<T> 然后仅在适当的地方调用 XTraits<T>::Clone()，它就会做正确的事情。

traits 与示例 4-3(b) 中所示的普通旧 XImpl 之间的主要区别在于，使用 traits 时，当用户定义某种新类型时，需要完成的最多工作是将其与 X 一起使用，这部分工作是在 X 外部完成的——只需为新类型特化 traits 模板以“做正确的事情”。这比上面 #3 中相对硬编码的方法更具可扩展性，后者在 XImpl 的实现内部完成所有选择，而不是将其开放以供扩展。它还允许其他克隆方法，而不仅仅是从特定命名的基类继承的名为 Clone() 的函数，这也提供了额外的灵活性。

有关更多详细信息，包括针对非常相似示例的更长 traits 示例实现，请参见条目 31，示例 31-2(d) 和 31-2(e)。

注意：上述 traits 方法的主要缺点是，它需要为层次结构中的每个类进行单独的特化。有方法可以一次为整个类层次结构提供 traits，而不是乏味地编写大量特化。请参见 [Alexandrescu00b]，其中描述了一种巧妙的技术来做到这一点。他的



该技术需要对外部类层次结构的基类进行小手术——在此例中，即 Cloneable。

## 继承与特性

- 5. 模板了解其参数类型 T 派生自其他类型有多大用处？了解这种派生关系是否能带来不通过继承关系也能实现的好处？

模板了解其某个模板参数派生自某个给定基类所能获得的额外好处很少，这些好处通过特性可以更具扩展性地获得。使用特性的唯一真正缺点是，特性可能需要编写大量特例化来处理大型层次结构中的许多类，但有技术可以减轻或消除这一缺点。

本条目的主要动机是为了展示，“在模板中使用继承进行分类”也许并不像有些人认为的那样是使用继承的必要理由。特性提供了一种更通用的机制，在需要将现有模板实例化为新类型时更具扩展性——例如来自第三方库的类型，这些类型可能不容易从预先确定的基类派生。

### 条目 5：typename 困难：难度 7

> “名字里有什么（类型名）？” 这里有一个练习，演示了为什么以及如何使用 typename，使用的是标准库中常见的惯用法：

- 1. 什么是 typename，它有什么作用？

- 2. 下面的代码有什么问题（如果有的话）？

```cpp
template<typename T>
class X_base {
public:
    typedef T instantiated_type;
};

template<typename A, typename B>
class X : public X_base<B> {
public:
    bool operator()( const instantiated_type& i ) const
    {
        return i != instantiated_type();
    }
};

// ... more stuff ...
```

### 解答

### 1. 什么是 typename，它有什么作用？

这让我们重新进入名称查找领域。一个有激励意义的例子是模板中的依赖名称——也就是说，给定以下代码：

```cpp
// Example 5-1
//
template<typename T>
void f()
{
    T::A* pa; // what does this line do?
}
```

名称 T::A 是一个依赖名称，因为它依赖于模板参数 T。在这种情况下，程序员可能期望 T::A 是 T 中的嵌套类或 typedef，因为如果它是其他东西（例如静态成员变量或函数），代码将无法正确编译。问题是，标准规定：

> 在模板声明或定义中使用且依赖于模板参数的名称，除非适用的名称查找找到一个类型名或该名称由关键字 typename 限定，否则默认不被视为类型名

这引出了主要问题：

### 2. 下面的代码有什么问题（如果有的话）？

这个示例说明了为什么以及如何使用 typename 来引用依赖名称，并可能对“名字里有什么？”这个问题有所启发。

```cpp
// Example 5-2
//
template<typename T>
class X_base
{
public:
    typedef T instantiated_type;
};

template<typename A, typename B>
class X : public X_base<B>
{
public:
    bool operator()( const instantiated_type& i ) const
    {
        return i != instantiated_type();
    }
}

// ... more stuff ...
```

### 1. 为依赖名称使用 typename

X 的问题在于，instantiated_type 本意是指本应从基类 X_base<B> 继承的 typedef。不幸的是，在编译器解析 X<A, B>::operator()() 的内联定义时，依赖名称（再次，依赖于模板参数的名称，例如继承的 X_base<instantiated_type>）不可见，因此编译器会抱怨它不知道 instantiated_type 应该是什么意思。依赖名称只有在模板实际实例化时才会变得可见。

如果你在想编译器为什么不能自己弄清楚，那就假装你是编译器，问问自己你会如何弄清楚 instantiated_type 在这里的含义。这是一个启发性的练习。结论是：你无法弄清楚，因为你还不知道 B 是什么，以及以后是否可能会有针对 X_base<B> 的特例化，使得 X_base<B>::instantiated_type 变成意料之外的东西——任何类型名，甚至是一个成员变量。在上面未特例化的 X_base 模板中，X_base<T>::instantiated_type 总是 T，但没有什么能阻止有人在特例化时更改它。例如：

```cpp
template<>
class X_base<int>
{
public:
    typedef Y instantiated_type;
};
```

诚然，如果他们那样做，typedef 的名字会有点误导，但这是合法的。或者甚至：

```cpp
template<>
class X_base<double>
{
public:
    double instantiated_type;
};
```

现在这个名字不那么误导了，但模板 X 无法以 X_base<double> 作为基类工作，因为 instantiated_type 是一个成员变量，而不是类型名。

总之，除非我们告诉编译器 instantiated_type 是什么——至少是它是类型还是其他东西，否则编译器不会知道如何解析 X<A, B>::operator()() 的定义。在这里，我们希望它是一个类型。

告诉编译器这样的东西是类型名的方法是加入关键字 typename。这里有两种做法。不那么优雅的方法是，在每次引用 instantiated_type 时都写上 typename：

```cpp
// Example 5-2(a): Somewhat horrid
//
template<typename A, typename B>
class X : public X_base<B>
{
public:
    bool operator()(
        const typename X_base<B>::instantiated_type& i
    ) const
    {
        return i != typename X_base<B>::instantiated_type();
    }
};
// ... more stuff ...
```

希望你读到这段代码时感到不适。像往常一样，typedef 使这种事情更易读，通过提供另一个 typedef，定义的其余部分可以按原样工作：

```cpp
// Example 5-2(b): Better
//
template<typename A, typename B>
class X : public X_base<B>
{
public:
    typedef typename X_base<B>::instantiated_type
        instantiated_type;

    bool operator()( const instantiated_type& i ) const
    {
        return i != instantiated_type();
    }
};
// ... more stuff ...
```

在继续阅读之前，添加这个 typedef 有什么让你觉得不寻常的地方吗？

### 2. 次要（且微妙）的观点

我本可以使用更简单的例子来说明这一点（标准第 14.6/2 节中有几个），但那样就不会指出那个不寻常的地方：空基类 X_base 似乎存在的唯一原因就是提供 typedef。然而，派生类通常最终还是会再次对其进行 typedef。

这似乎是多余的吗？是的，但只有一点点。毕竟，仍然是 X_base 的特例化负责确定适当的类型应该是什么，并且该类型对于不同的特例化可能会改变。

标准库中包含这样的基类，即“typedef 袋”，旨在以这种方式使用。希望本条目能帮助避免一些关于为什么派生类看似多余地重新 typedef 那些 typedef 的问题，并表明这种效果与其说是语言设计的失误，不如说是古老问题“名字里有什么？”的又一个方面。

### 后记

作为额外福利，这里有一个与 typename 相关的代码笑话：

```cpp
#include <iostream>

class Rose {};

class A { public: typedef Rose rose; };

template<typename T>
class B : public T { public: typedef typename T::rose foo; };

template<typename T>
void smell( T ) { std::cout << "awful"; }

void smell( Rose ) { std::cout << "sweet"; }

int main()
{
    smell( A::rose() );
    smell( B<A>::foo() ); // :-)
}
```

## 条目 6：容器、指针以及并非容器的容器 难度：5

油和水就是不融洽。指针和标准容器混合得更好吗？

- 1. 考虑以下代码：

```cpp
vector<char> v;
// ... populate v ...
char* p = &v[0];
// ... do something with *p ...
```

这段代码有效吗？无论有效与否，如何改进它？

- 2. 现在考虑以下代码：

```cpp
template<typename T>
void f( T& t )
{
    typename T::value_type* p1 = &t[0];
    typename T::value_type* p2 = &t.begin();
    } // ... do something with *p1 and *p2 ...
```

这段代码有效吗？请讨论。

### 解答

### 前奏

小斯坦尼斯劳看着母亲在冰箱里忙乱地翻找：“乖孩子，斯坦，”她没有回头对他说，“给我拿个可以倒果汁的容器来。”

斯坦尼斯劳是个好孩子，他很确定自己知道什么是容器。他环顾四周，看到了正合适的东西——一个底部带网格的亮丽塑料碗。嗯，小斯坦尼斯劳知道碗是容器，于是高兴地拿来递给母亲。母亲正忙着，还没来得及好好看清自己往什么里倒果汁就开始倒了，斯坦尼斯劳带着乐于助人的微笑拿着筛子，果汁欢快地流进筛子……又流过了筛子，洒在地板上。

那天斯坦尼斯劳挨了骂。不过他并不真的认为是自己的错。那个带网格底部的碗看起来和其他碗很像。他怎么会知道它不符他母亲对容器的要求呢？

在本条目中，我们将了解 C++ 标准的一些容器要求、使用获取容器指针技术的一些原因，以及——可能令你沮丧且大出意料的是——一个根本不是真正容器的标准容器。





## 为什么要将指针或引用放入容器中？

- 1. Consider the following code:

```cpp
// Example 6-1(a): Is this code valid? safe? good?
//
vector<char> v;

// ... populate v ...

char* p = &v[0];

// ... do something with "p" ...
```

### Is this code valid?

The standard guarantees that if a conforming sequence (such as vector<char>) provides operator[], that operator must return an lvalue of type char, which in turn can have its address taken. So the answer to the question is: Yes, as long as v is not empty, the code in Example 6-1(a) is perfectly valid.

Is this code safe? Some C++ programmers are initially surprised at the idea of taking a pointer into a container, but the answer is: Yes, it's safe, as long as we remain aware of when the pointer might be invalidated, which is pretty much whenever an equivalent iterator would be invalidated. For example, clearly, if we decide to start inserting or erasing elements of the container, not only iterators but also any pointers into the container will be invalidated as the underlying memory moves.

But does this code make sense? Again, yes; it can make perfect sense to have pointers or references into a container. One common case is when you read a data structure into memory once, say on program startup, and thereafter you never modify it, but you do need to access it in different ways. In that case, it can make sense to have additional data structures that contain pointers into the main container to optimize different access methods. I'll give a simple example in the next section.

## How Could the Code Be Improved?

Whether it's valid or not, how could it be improved?

Example 6-1(a) could be improved in the following way:

```cpp
// Example 6-1(b): An improvement (when it's possible)
vector<char> v;

// ... populate v ...
vector<char>::iterator i = v.begin();
// ... do something with *i ...
```

6. In this item, I use different phrases for this term—for example, "pointer into a container," "pointer to an object inside a container," and "pointer to a contained object"—but they are all intended to mean the same thing.

In general, it's not a bad guideline to prefer using iterators instead of pointers when you want to point at an object that's inside a container. After all, iterators are invalidated at mostly the same times and in the same ways as pointers, and one reason iterators exist is to provide a way to "point" at a contained object. If you have a choice, prefer to use iterators into containers.

Unfortunately, you can't always get the same effect with iterators that you get with pointers into a container. There are two main potential drawbacks to the iterator method, and when either applies we have to continue to use pointers:

- 1. You can't always conveniently use an iterator where you can use a pointer (see example below).

- 2. Using iterators might incur extra space and performance overhead when the iterator is an object and not just a bald pointer.

For example, say you have a map<Name, PhoneNumber> that is loaded once at program startup and thereafter is only queried. The idea is that, given a name, this makes it easy to look up the corresponding phone number in the fixed dictionary. But what if you need to do the reverse lookup too? A clean solution could be to build a second structure, perhaps a map<PhoneNumber*, Name, Deref> that enables the reverse lookup but avoids doubling the storage overhead, because, using pointers, there's no need to store each name and phone number twice. The second structure simply has pointers into the first.

That's fine, and it will work well, but note that this effect would be more difficult to achieve using iterators instead of pointers. Why? Because the natural iterator candidate, map<Name, PhoneNumber>::iterator, points to a pair<Name, PhoneNumber>, and there's no handy way to get an iterator to just the name or phone number part individually. (We could store the entire iterator and always explicitly say ->first and ->second everywhere, but that's inconvenient to code, and it would mean that the reverse-lookup map would have to be redesigned or replaced by a different structure.)

This brings us to the next (and in my opinion, the most interesting) point of this Item's theme:

- 2. Now consider the following code:

```cpp
// Example 6-2: Is this code valid?
//
template<typename T>
void f( T& t )
{
    typename T::value_type* p1 = &t[0];
    typename T::value_type* p2 = &t.begin();

// ... do something with *p1 and *p2 ...
}
```

Before reading on, think about these questions: Is this code valid? If yes, under what conditions is it valid? Specifically, what kinds of things can we say about a T that makes this code valid? (Ignore runtime considerations, such as whether t happens to be in a suitable state to have t[0] called on it. We're interested in program legality here.)

## When Is a Container Not a Container?

Well, is Example 6-2 valid? In short, yes, it can be valid.

The longer answer involves thinking about what kinds of T would make the code valid: What characteristics and abilities must a suitable T have? Let's do some detective work:

- a) To make the expression &t[0] valid, T::operator[]() must exist and must return something that understands operator&(), which in turn must return a valid T::value_type* (or something that can be meaningfully converted to a valid T::value_type*).

In particular, this is true of containers that meet the standard's container and sequence requirements and implement the optional operator[], because that operator must return a reference to the contained object. By definition, you can then take the contained object's address.

- b) To make the expression &*t.begin() valid, T::begin() must exist, and it must return something that understands operator*(), which in turn must return something that understands operator&, which in turn must return a valid T::value_type* (or something that can be meaningfully converted to a valid T::value_type*).

In particular, this is true of containers whose iterators meet the standard's iterator requirements, because the iterator returned by begin() must, when dereferenced using operator*(), return a reference to the contained object. By definition, you can then take the contained object's address.

## Which Brings Us to the Awkward Part

So here's the thing: The code in Example 6-2 will work for any container in the standard library that supports operator[]. If you take away the line containing "&t[0]", it will work for every container in the standard library, except for std::vector<bool>.

To see why, note that the following template works for every type T except bool.

```cpp
// Example 6-3: Also works for every T except bool
//
template<typename T>
void g( vector<T>& v )
{
    T* p = &v.front();
    // ... do something with *p ...
}
```

Do you see why? At first (or even second and third) glance, it may seem odd that this is valid for all types but one. What makes vector<bool> so special?

The reason is as simple as it is unfortunate: Not all the templates defined in the C++ standard library that look like containers actually are containers. In particular, the standard library requires a specialization of vector for bool, and the specialization

> vector<bool> is not a container

in that it does not meet the standard library's requirements for containers. True, vector<bool> does appear in the "containers and sequences" part of the standard; and, true, there's no note to indicate that it's really neither a container nor a sequence. But the fact is that vector<bool> is not a container, and so it should not be surprising that it cannot always be used as one.7

If this state of affairs seems a little strange to you, you're not alone, but there is a logical explanation.

## The Life and Times of vector<bool>

The vector<bool> specialization is commonly (mis)used as an example right from the C++ standard showing how to write a proxied container. A "proxied container" is a container whose objects aren't accessed or manipulated directly. Instead of giving you pointers or references to a contained object, a proxied container gives you proxy objects that can be used to indirectly access or manipulate a contained object. Proxied collections can be useful in cases where the objects within the collection cannot always be reliably accessed directly as though they were in memory—as, for example, with a disk-based collection that automatically pages pieces of itself in and out of memory under the covers as needed. So the mistaken idea that many people have is that vector<bool> shows how to make such a proxied collection meet the requirements of a "container" in the sense defined by the standard library.

The fly in the ointment is that vector<bool> is not a "container" in the sense of meeting the standard's container and iterator requirements.8 Proxied containers are

- 7. If anyone else had written vector<bool>, it would have been called "nonconforming" and "nonstandard." But it's in the standard, so it's harder to call it those names at this point. One correct solution to this discrepancy would be to remove clause 23.2.5, the vector<bool> specialization requirement, so that vector<bool> would be just another instantiation of the primary vector template, and so would really be what it claims to be — a vector of plain old bools. (Besides, many aspects of vector<bool> are redundant; std::bitset was designed for this kind of packed-representation work.)

- 8. Obviously it's a container in the general sense of being a collection that you can put things into and take things out of.





被标准的容器和迭代器要求明确禁止。例如，container<T>::reference 必须是真正的引用（T&），绝不能是代理。迭代器有类似的要求，因此对前向、双向或随机访问迭代器进行解引用必须产生真正的引用（T&），绝不能是代理。这些要点排除了任何基于代理的容器满足标准当前容器要求的可能。

vector<bool> 之所以必然不符合标准，是因为它试图在内部不可见地、在封装之下做额外工作，以尝试优化空间。一个普通的 bool 对象至少和 char 一样大；sizeof(bool) 是实现定义的，会因编译器而异，但必须至少为 1。这看起来奢侈吗？有些人这么认为，因此 vector<bool> 试图在其使用的存储量上更高效。它不是为每个包含的 "bool" 存储一个完整的 char 或 int，而是将 bools 打包，并将其作为单独的位（例如，在 char 或 int 内部）存储在其内部表示中。这使得 vector<bool> 在具有 8 位 "普通" bools 的平台上至少具有 8:1 的空间优势，甚至可能更多。（到这一点，你们中的一些人可能已经注意到，这种优化使得 vector<bool> 这个名称相当具有误导性。里面的东西根本不是真正的普通 bools。）

这种打包表示的一个后果是，vector<bool> 显然不能从其 operator[] 或解引用的迭代器中直接返回一个普通的 bool&。9 相反，它必须返回一个 "类引用" 的代理对象，在许多方面看起来和闻起来像 bool，但它不是 bool&。不幸的是，这也可能使访问 vector<bool> 变慢，因为我们必须处理代理而不是直接指针和引用（更不用说额外的位操作了）。因此，vector<bool> 不是纯粹的优化，而是一种以 "潜在速度变慢" 为代价来偏好 "更少空间" 的权衡。稍后将详细介绍这一点。

例如，虽然函数 vector<T>::operator[] 和 vector<T>::front 通常只返回一个 T&（指向包含的 T 的引用），但 vector<bool>::operator[] 和 vector<bool>::front 实际上返回的是类型为 vector<bool>::reference 的 "类引用" 代理对象。为了使这个代理对象尽可能看起来和感觉上像一个真正的 bool，reference 提供了向 bool 的隐式转换，即 operator bool()，以便引用可以在大多数可以使用 bool 的地方使用，至少作为值。它还提供成员函数 operator=(bool)、operator=(reference&) 和 flip()，可用于间接更改容器内实际 bool 的值，从而实现诸如 "v[0] = v[1];" 这样的自然编码风格。（为了更有趣，请注意 vector<bool>::reference 无法提供的唯一服务是 bool* operator&()。也就是说，它无法提供合适的取地址运算符，因为无法获取 vector<bool> 内部该 reference 对象所代理的单个位的地址。）

## 基于代理的容器与 STL 假设

结论：`std::vector<bool>` 可能是标准的，但它不是一个容器。（它也不是一个特别好的位向量，因为它缺少一些适当的位操作，而这些操作在 `std::bitset` 中是存在的。）

此外，原始 STL 的容器要求和 C++ 标准的容器要求都基于隐含假设（其中之一）是解引用迭代器：(a) 是常数时间操作；(b) 与其他操作相比所需时间可忽略。对于基于磁盘的容器或打包表示的容器，这两个假设都不成立。对于基于磁盘的容器，通过代理对象的访问可能需要磁盘寻道，这可能比主内存访问慢几个数量级。为了说明，考虑一下你不太可能将 `std::find` 这样的标准算法应用于基于磁盘的容器；与专用替代方案相比，性能会非常糟糕，很大程度上是因为内存容器的基本性能假设不适用于基于磁盘的容器。（出于类似的原因，即使是内存容器，例如 `std::map`，也会将其自己的 `find` 作为成员函数提供。）对于像 `vector<bool>` 这样的打包表示容器，通过代理对象的访问需要位操作，这通常比操作像 `int` 这样的原生类型慢得多。此外，每当代理对象的构造和析构无法被编译器完全优化掉时，管理代理对象本身会增加额外开销。

尽管 `vector<bool>` 在一定程度上旨在作为编写基于代理容器的示例，以便其他程序员在编写基于磁盘或其他其包含对象无法可靠直接访问的容器时可以遵循其示例，但它也用于证明标准的当前容器要求不允许基于代理的容器。

基于代理的集合是一个有用的工具，并且通常很合适，特别是对于可能变得非常大的集合。每个程序员都应该了解它们。它们只是不如许多人想象的那样适合 STL，仅此而已。即使 `vector<bool>` 仍然是编写基于代理集合的一个非常好的模型；它只是在 STL 意义上不是一个 "容器"，应该叫别的名字（有些人要求叫 "bitvector"），这样人们就不会认为它与符合标准的容器有任何关系。

## 谨防过早优化

如果你读过 *异常 C++*，你就已经熟悉我反对过早优化的经常性说教了。10 规则归结为：(1) 不要过早优化。(2) 在知道需要之前不要优化。(3) 即便如此，在知道需要什么以及在哪里需要之前也不要优化。” 如其他人更简洁地所说：

- 优化的第一条规则：不要做。
- 优化的第二条规则：暂时不要做。

总的来说，程序员——包括你和我——在猜测自己代码中的实际空间/时间性能瓶颈方面臭名昭著地糟糕。如果你没有性能分析或其他经验证据来指导你，你很容易花几天时间优化不需要优化且不会对运行时空间或时间性能产生可衡量影响的东西。然而，更糟糕的是，当你不了解需要优化什么时，你可能实际上会通过节省小成本而无意中招致大成本来使程序变差（性能劣化）！一旦你运行了性能分析和其他测试，并且确实知道某项特定优化在你的情况下会有帮助，那么就是优化的正确时机。

到现在，你可能已经看出我要说什么了：最过早的优化莫过于被写入标准且无法轻易避免的优化。特别是，vector<bool> 故意以 "速度变慢" 为代价来偏好 "更少空间"，并将这种优化选择强加给所有程序。这种优化选择隐含地假设，几乎所有布尔向量的用户都会宁愿以潜在速度变慢为代价来使用更少空间，即他们更受空间限制而非性能限制，等等。这显然不正确；在许多流行的实现中，bool 的大小与 8 位 char 相同，一个包含 1,000 个 bools 的 vector 消耗大约 1K 内存。在许多应用中，节省这 1K 并不重要。（是的，显然在某些环境中，例如嵌入式系统，节省 1K 空间是重要的，并且显然有些应用可能会操作包含数百万个 bools 的 vector，其中节省的兆字节是真实且重要的。）关键在于，正确的优化取决于应用程序。如果你正在编写一个在内循环中操作包含 1,000 个条目的 vector<bool> 的应用程序，那么由于 CPU 工作量减少（没有代理对象和位操作的开销），你更有可能从潜在的更快原始性能中受益，而不是从微小的空间节省中受益，即使空间节省会减少缓存未命中。

## 那么你应该怎么做？

如果你在代码中使用 vector<bool>，你可能正在将其与期望真实容器的算法一起使用（因此，这些算法可能也可能不可移植地工作），并且你正在使用一种偏好空间而非时间的优化（可能难以察觉）。要么

11. 关于此的一个有趣示例，另请参见附录 A "Optimizations That Aren't (in a Multithreaded World)" 作为具体案例。该附录剖析了一种流行的优化，结果发现它（相当无意地）主要针对单线程环境，并且实际上可能成为（可能）多线程代码的明显性能劣化。





point可能不适合你的应用程序。发现第一个问题的简单方法是使用代码直到它无法编译；那一天可能永远不会到来。发现第二个问题的唯一方法是运行经验测试来测量你的代码使用vector<bool>时的性能。在许多情况下，与类似vector<int>的东西相比（如果存在差异的话），性能差异可能微不足道。

如果你受到vector<bool>的非容器性影响，或者在你的环境中测得的性能差异不微不足道，并且该差异对你的应用程序至关重要，那么请不要使用vector<bool>。你最初可能会考虑改用vector<char>或vector<int>（也就是说，将bool存储为char或int），并在向容器设置值时使用强制转换，但这很繁琐。一个更好的替代方案是使用deque<bool>；这是一个更简单的解决方案，并与项目7中关于deque的建议相呼应。

总结：

- 1. vector<bool> 不是容器。

- 2. vector<bool> 试图说明如何编写符合标准的代理容器，这些容器在幕后不可见地执行额外工作。不幸的是，这不是一个明智的主意，因为尽管代理集合可以是一个重要且有用的工具，但根据定义，它必须违反标准的容器要求，因此永远不能成为符合标准的容器（参见#1）。

推论：请放心编写代理集合，但不要尝试编写仍然满足标准容器或序列要求的代理集合。首先，这是不可能的。其次，集合符合标准容器要求的主要原因是为了与标准算法一起使用，然而标准算法通常不适合代理容器，因为代理容器的性能特征与普通内存容器不同。

- 3. vector<bool> 的名称有些误导，因为内部的东西甚至不是标准布尔值。标准布尔值至少和char一样大，以便可以“正常”使用。因此，事实上，vector<bool> 并不真正存储布尔值，尽管名字如此。

- 4. vector<bool> 通过将其写入标准，对所有用户强制实施特定优化。这可能不是个好主意，即使对于大多数应用程序和给定编译器来说，实际的性能开销可能微不足道；不同用户有不同的要求。

最后的一句建议：明智地优化。在没有经验证据表明优化在你的情况中有益之前，永远不要屈服于进行过早优化的诱惑。

### 条目 7: 使用 vector 和 deque
**难度：3**

vector 和 deque 有什么区别？你应该在什么情况下使用每一个？当你不再需要它们的全部容量时，如何正确地缩小这类容器？这些答案及更多内容，将在我们探讨标准前沿的新闻更新时揭晓。

- 1. 在标准库中，vector 和 deque 提供类似的服务。你通常应该使用哪一个？为什么？在什么情况下会使用另一个？

- 2. 以下代码的作用是什么？

```cpp
vector<> c( 10000 );
c.erase( c.begin()+10, c.end() );
c.reserve( 10 );
```

- 3. vector 或 deque 通常会预留额外的内部存储空间，以应对未来的增长，防止在添加新元素时过于频繁地重新分配内存。是否可以完全清空一个 vector 或 deque（也就是说，不仅删除所有包含的元素，还要释放所有内部预留的存储空间）？请说明原因。

警告：答案 2 和 3 可能很微妙。每个都有一个表面的答案，但不要止步于表面：尽可能详细。

### 解答

本项目回答以下问题：

- 你能否将 vector 与 C 风格数组互换使用（例如，与期望数组的现有函数一起使用）？如何操作？有哪些问题？

- 为什么你通常更倾向于使用 vector 而不是 deque？

- 如何缩小容量已超过你需求的 vector？特别是，如何进行“缩小到适配”（使 vector 的大小刚好足以容纳其当前内容，或完全清除 vector 的内部存储空间（使 vector 真正为空，没有内容，且几乎没有或没有幕后预分配的存储空间）？相同的技术能否用于其他容器？

### 将 vector 用作数组：一个激励示例

强烈鼓励 C++ 程序员使用标准 vector 模板，而不是 C 风格数组。使用 vector 比使用数组更容易、更安全，因为 vector 是一种更抽象、更封装的容器形式——例如，vector 可以根据需要增长和缩小，而数组的大小是固定的。

尽管如此，仍然有大量代码是为使用 C 风格数组而设计的。例如，请考虑以下代码：

```cpp
// Example 7-1(a): A function that operates
// on a C-style array
int FindCustomer(
    const char* szName,    // name to search for
    Customer* pCustomers,  // pointer to beginning
    size_t   nLength )     // of a Customer array
                      // with nLength entries
{
    // performs a (possibly optimized) search and
    // returns the index at which the specified
    // name was found
}
```

要使用上述函数，我们可以创建、填充并传入一个数组，如下所示：

```cpp
// Example 7-1(b): Using an array
// Customer c[100];
// -- populate the contents of c somehow --
int i = FindCustomer( "Fred Jones", &c[0], 100 );
```

示例 7-1(b) 很好，但作为现代 C++ 程序员，难道我们不应该使用 vector 而不是数组吗？确实，如果能两全其美——使用 vector 以获得便利和安全性，同时仍能将 vector 的内容与期望数组的函数一起使用，那该多好？当组织迁移到 C++ 时，这种愿望最常出现，那些想要以“新更好”的方式编写系统新部分的人，仍希望能轻松地与旧代码库集成。

那么，让我们使用 vector。我们的第一次尝试可能如下所示：

```cpp
// Example 7-1(c): Using a vector -- will this work?
vector<Customer> c;
// -- populate the contents of c somehow --
int i = FindCustomer( "Fred Jones", &c[0], c.size() );
```

在示例 7-1(c) 中，当需要调用 FindCustomer() 时，想法是传入第一个元素的地址和元素的数量，这基本上就是我们在示例 7-1(b) 中所做的。

在继续阅读之前，请停下来考虑一下这些问题：示例 7-1(c) 中的代码相比示例 7-1(b) 有哪些潜在好处？你是否看到示例 7-1(c) 有任何潜在问题，或者你认为它会按预期工作？

### 一个小小的麻烦？

我并非凭空捏造示例 7-1(c)。事实证明，有许多现实世界中的 C++ 程序员都做过完全相同的事情，并且有充分的理由，因为像示例 7-1(c) 这样的代码说明了使用 vector 带来的一些重要好处：

- 我们不必事先知道 c 的潜在大小。在许多 C 程序中，数组被悲观地分配，以便足够大以满足大多数预期用途。不幸的是，这意味着在大多数情况下，当不需要完整大小时，空间会被不必要地浪费。（更糟的是，如果最终需要比我们想象的更多空间，程序就会崩溃。）使用 C++ 程序，我们可以根据需要增长容器，而不是仅仅猜测。此外，如果我们确实事先知道要向 vector 中放入多少对象，我们可以简单地说出来（例如，如果我们想为 100 个元素预留空间，先调用 c.reserve(100)），因此与数组相比，vector 没有性能劣势，因为我们有方法在向 vector 插入新元素时避免重复重新分配内存。

- 我们不必单独跟踪数组的实际长度，以便将其作为最后一个（nLength）参数传递给 FindCustomer()。是的，你可以使用 C 数组并使用一些变通方法来更轻松地记住或重新计算长度，但没有哪种变通方法像直接编写 c.size() 那样简单和安全。

简而言之，据我所知，示例 7-1(c) 在所有曾经存在过的 std::vector 实现中一直有效。

直到 2001 年，一个小小的麻烦是，1998 年 C++ 标准 [C++98] 并不实际保证示例 7-1(c) 会在你可能购买的每个 C++ 平台上可移植地工作。这是因为示例 7-1(c) 假设 vector 的内部内容以与数组相同的格式连续存储，但原始 C++ 标准并不要求供应商以这种方式实现 vector。例如，如果 vector 实现耍花招，以其他方式存储其内容（例如，连续但逆序存储，或按顺序存储但在元素之间额外有一个字节的管家信息），那么示例 7-1(c) 实际上会惨遭失败。这在 2001 年作为 C++ 标准技术更正 #1 的一部分得到了修复，现在要求 vector 的内容连续存储，就像数组一样。

即使你的编译器尚未包含对技术更正的支持，示例 7-1(c) 在今天实际上也应该可以工作。同样，我不知道有任何商业 vector 实现不连续存储其元素。

结论：优先使用 vector（或 deque；见下文）而不是数组。





## 在大多数情况下，优先使用 vector

- 在标准库中，vector 和 deque 提供类似的服务。你通常应该使用哪一个？为什么？在什么情况下你会使用另一个？

C++ 标准 [C++98] 在第 23.1.1 节中对应优先使用的容器提供了一些建议。它说：

> vector 是默认情况下应使用的序列类型 ... 当大部分插入和删除操作发生在序列的开头或结尾时，deque 是首选的数据结构。

vector 和 deque 提供几乎相同的接口，通常可以互换。deque 还提供 push_front() 和 pop_front()，而 vector 没有。（诚然，vector 提供 capacity() 和 reserve()，而 deque 没有，但这并非损失。那些函数实际上在某种程度上是 vector 的弱点，我稍后将演示。）

vector 与 deque 之间的主要结构差异在于两个容器组织其内部存储的方式。在底层，deque 以页或“块”的方式分配其存储，每个页包含固定数量的元素。这就是为什么 deque 经常被比作（并且发音为）“一副牌”，尽管其名称最初源自“双端队列”，因为它能够高效地在序列的任一端插入元素。另一方面，vector 分配一块连续的内存，并且只能高效地在序列末尾插入元素。

deque 的分页组织提供了多种好处：

- deque 在容器前端提供常数时间的 insert() 和 erase() 操作，而 vector 则不提供，因此标准中有注释指出，如果你需要在序列的两端进行插入或删除，应使用 deque。

- deque 以更友好的操作系统方式使用内存。例如，一个 10 兆字节的 vector 使用一个单一的 10 兆字节内存块。在某些操作系统上，这个单一块在实践中可能不如一个可以放入一系列较小内存块中的 10 兆字节 deque 高效。在其他操作系统上，连续地址空间在底层也可以由较小的块构建。在这样的平台上，deque 的非连续性优势将不重要。

- 与 vector 相比，deque 使用起来稍微容易一些，并且在增长方面本质上更高效。vector 提供而 deque 没有的唯一操作是 capacity() 和 reserve()。这是因为 deque 不需要它们！对于 vector，在大量 push_back() 之前调用 reserve() 可以避免每次发现当前缓冲区不够大时都重新分配越来越大的同一缓冲区版本。deque 没有这个问题，在大量 push_back() 之前拥有 deque::reserve() 也不会消除任何分配（或任何其他工作），因为没有分配是多余的。无论 deque 是一次性分配还是在实际追加元素时分配，它都必须分配相同数量的额外片段。

13. 我所知 deque 的“一副牌”类比的首次使用是由 Donald Knuth 在 [Knuth97] 中提出的。

有趣的是，请注意，在 C++ 标准本身中，stack 适配器更偏好 deque。尽管栈只能向一个方向增长，因此永远不需要在中间或另一端进行插入，但默认实现必须是 deque：

```
namespace std
{
  template<typename T, typename Container = deque<T> >
  class stack
  {
    // ...
  };
}
```

尽管如此，为了可读性和简单性，除非你知道需要高效地在容器开头进行插入和删除，并且不需要底层对象连续存储，否则请在程序中默认优先使用 vector。请注意，vector 对 C++ 而言就像 array 对 C 而言——是你在程序中应使用的默认容器类型，除非你知道需要不同的东西，否则它能做出相当不错的通用工作。

## 神奇的缩小 vector

如前所述，vector 管理其自身存储，并且我们可以在它增长时给它关于应保留多少容量的提示，这很好。如果我们有一个即将增长到包含 100 个元素的 vector<T> c，我们可以先调用 c.reserve(100)，最多只会发生一次重新分配开销。这允许最优高效的增长。

但如果我们做相反的事情呢？如果我们正在使用一个相当大的 vector，然后删除不再需要的元素并希望 vector 收缩以适应——也就是说，我们希望它摆脱现在不再需要的额外容量？你可能会认为以下方法有效：

- 以下代码的作用是什么？

```
// Example 7-2(a): A naive attempt at shrinking a vector.
vector<> c( 10000 );
```

现在 c.size() == 10000，且 c.capacity() >= 10000。

接下来，我们删除除了前十个元素之外的所有元素：

```
c.erase( c.begin()+10, c.end() );
```

现在 c.size() == 10，我们知道不需要所有那些额外容量，但以下行并不会将 c 的内部缓冲区收缩以适应：

```
c.reserve( 10 );
```

Example 7-2(a) 中最后一行无法达到预期效果的原因是，调用 reserve() 永远不会缩小 vector 的容量。调用 reserve() 只能增加容量，或者在容量已经足够时什么也不做。

幸运的是，有一种正确的方法可以达到预期效果：

```
// Example 7-2(b): The right way to shrink-to-fit a vector.
//
vector<Customer> c( 10000 );
// ...now c.capacity() >= 10000...

// erase all but the first 10 elements
c.erase( c.begin()+10, c.end() );

// the following line does shrink c's
// internal buffer to fit (or close)
vector<Customer>( c ).swap( c );

// ...now c.capacity() == c.size(), or
// perhaps a little more than c.size()
```

你看到这个收缩适配语句是如何工作的吗？它有点微妙：

- 首先，我们创建一个临时（无名）vector<Customer> 并将其初始化为持有与 c 相同的内容。临时 vector 与 c 之间的显著区别在于，虽然 c 仍然在其过大的内部缓冲区中携带大量额外容量，但临时 vector 只有足够容纳其 c 内容副本的容量。（某些实现可能会选择将容量稍微向上取整到其下一个较大的“块大小”，结果是容量实际上最终会略大于内容的大小。）

- 接下来，我们调用 swap() 来交换 c 与临时 vector 的内部内容。现在临时 vector 拥有我们试图摆脱的带有额外容量的过大缓冲区，而 c 拥有带有足够容量的“合适大小”缓冲区。

- 最后，临时 vector 超出作用域，带走了旧的过大缓冲区。当临时 vector 被销毁时，旧缓冲区被删除。我们只剩下 c 本身，但现在 c 具有“合适大小”的容量。

请注意，此过程并非毫无必要地低效。即使 vector 有一个专用的 shrink_to_fit() 成员函数，它也必须执行刚才描述的几乎相同的工作。

- vector 或 deque 通常会预留额外的内部存储作为未来增长的缓冲，以防止在添加新元素时过于频繁地重新分配。是否可以完全清除 vector 或 deque（即不仅删除所有包含的元素，还释放所有内部预留的存储）？请说明原因或原因。

要完全清除 vector 使其没有内容且没有额外容量，代码几乎相同。我们只需将临时 vector 初始化为空，而不是将其作为 c 的副本：

```
// Example 7-3: The right way to clear out a vector.
//
// vector<Customer> c( 10000 );
// ...now c.capacity() >= 10000...

// the following line makes
// c be truly empty
vector<Customer>().swap( c );

// ...now c.capacity() == 0, unless the
// implementation happens to enforce a
// minimum size even for empty vectors
```

同样，请注意你选择的 vector 实现可能会使即使是空 vector 也有一些轻微容量，但现在可以保证 c 的容量将是你的实现允许的最小可能值。它将与空 vector 的容量相同。

这些技术也适用于 deque，但你不需要为 list、set、map、multiset 或 multimap 偟这种事情，因为它们按“正好按需”基础分配存储，因此永远不应该有多余容量。

## 总结

可以安全地将 vector 与 C 风格数组互换使用，并且你应始终优先使用 vector 或 deque 而不是数组。除非你知道需要不同的东西并且不需要所有包含的元素在内存中连续，否则请将 vector 作为默认容器类型。如果你想收缩现有的 vector 或 deque，请使用与临时容器交换的惯用法。最后，如前所述在



第 6 条，除非你明确知道自己真的需要空间优化，否则请始终使用 deque<bool> 而非 vector<bool>。

### 第 8 条：使用 set 和 map 难度：5

在第 7 条中，我们讨论了 vector 和 deque。本次重点介绍关于关联容器 set、multiset、map 和 multimap 的更多内容。14

- 1. a) 以下代码有什么问题？应如何修正？

```
map<int,string>::iterator i = m.find( 13 );
if( i == m.end() )
{
    const_cast<int&>( i->first ) = 999999;
}
```

- b) 改用以下代码，问题在多大程度上得到了解决？

```
map<int,string>::iterator i = m.find( 13 );
if( i == m.end() )
{
    string s = i->second;
    m.erase( i );
    m.insert( make_pair( 999999, s ) );
}
```

- 2. 能否通过 set::iterator 修改 set 的内容？为什么或为什么不？

### 解答

### 关联容器：回顾

首先，快速回顾一下：以下是关于遍历关联容器的含义，以及关联容器的迭代器的作用和特性的一些要点。

14. 请注意，set 和 multiset 并不真正符合通常意义上的“关联”容器（即像字典那样将查找键与另一个值关联起来）。那是 map 和 multimap 的工作。但这四个容器都出现在 C++ 标准的“关联容器”标题下，因此我将遵循此惯例以保持一致性。

图 1 总结了四个标准关联容器。每个容器在内部都以一种方式维护其元素，以便按非递减键顺序快速遍历并按键快速检索，其中键始终根据提供的 Compare 类型进行比较（默认为 less<Key>，它使用 Key 对象提供的 operator<()）。每当向容器中插入新键时，容器都会找到合适的位置插入新键，以保持其内部数据结构的正确顺序。

迭代器很容易实现，因为它们应该按非递减键顺序遍历条目，而容器在内部已经以一种自然支持该顺序的方式存储元素。很简单，对吧？

```
set<Key, Compare>
multiset<Key, Compare>
map<Key, Value, Compare>
multimap<Key, Value, Compare>
```

图 1：标准关联容器（不包括分配器参数）。

这就引出了“键”问题：

### 键要求

一个基本要求是，如果没有这个要求，关联容器根本无法可靠工作：一旦键被插入容器，该键最好不要以任何会改变其在容器中相对位置的方式进行修改。如果真的发生了这种情况，容器将不会知道，其关于条目顺序的假设将被违反，对有效条目的搜索可能会失败，迭代器不再保证按键顺序遍历内容，一般来说，就会发生糟糕的事情。

我将通过一个示例来说明这个问题，然后讨论你可以采取什么措施。

### 一个激励性示例

考虑一个名为 m 的 map<int, string>，其内容如图 2 所示；m 中的每个节点都显示为 pair<const int, string>。我将内部结构显示为二叉树，因为这是所有当前标准库实现实际使用的结构。

在插入键时，树的结构会被维护和平衡，使得普通的中序遍历按通常的 less<int> 顺序访问键。目前为止，一切正常。

![](img/f51baeab982efeb9138d200070538a86_69_0.png)

但现在假设，我们可以通过迭代器任意更改第二个条目的键，使用类似以下的代码：

- 1. a) 以下代码有什么问题？应如何修正？

```
// Example 8-1: Wrong way to change a
// key in a map<int, string> m.
//
map<int, string>::iterator i = m.find( 13 );
if( i != m.end() )
{
    const_cast<int&>( i->first ) = 9999999; // oops!
}
```

请注意，我们必须去除 const 才能使这段代码编译通过。稍后会详细说明这一点。这里的问题是，该代码以 map 不期望且无法处理的方式更改了 map 的内部表示，从而干扰了 map 的内部表现。

示例 8-1 破坏了 map 的内部结构（见图 3）。例如，现在遍历将不会按键顺序返回 map 的内容，正如它应该做的那样。例如，搜索键 144 可能会失败，即使该键存在于 map 中。一般来说，容器不再处于一致或可用的状态。请注意，要求 map 自动防御此类非法用途是不可行的，因为它甚至无法在发生此类更改时检测到它。在示例 8-1 中，更改是通过对容器的引用进行的，而没有调用任何 map 成员函数。

![](img/f51baeab982efeb9138d200070538a86_69_1.png)

如果示例 8-1 中的代码更改键的方式使得相对顺序保持不变，那么此 map 实现就不会有问题。问题仅在于那些试图在键进入容器后更改其相对顺序的代码。

处理此问题的最佳方式是什么？理想情况下，我们希望通过合适的编码规范来防止这种情况。那么，这样的编码规范应该说些什么呢？

### 选项 #1：说“const 即 const！”（不足）

在示例 8-1 中，我们需要去除 const 才能更改键。这是因为标准 C++ 积极试图防止更改键相对顺序的代码。事实上，标准 C++ 强制执行一个（看似）更严格的要求——即，对于 map 和 multimap，键根本不应被修改。map<Key, Value>::iterator 指向一个 pair<const Key, Value>，这显然允许你修改所指向 map 条目的值部分，但不能修改键部分。这同样显然，完全阻止了键的更改，更不用说以改变其在 map 对象内部顺序中的位置的方式更改了。

那么，一个选择是印刷写有“const 即 const！”的大海报，举办有名人演讲者的集会，并煽动大众媒体报道，以提高对这一可悲问题的认识。这将防止像示例 8-1 中的代码，而这段代码在实际中根本无法运行，对吧？

这是个好主意，但不幸的是，即使告诉人们要尊重 const 也不够。例如，如果 Key 类型具有一个影响 Compare 比较 Key 对象方式的可变成员，那么在 const 键上调用 const 成员函数仍然可能改变键的相对顺序。

### 选项 #2：说“始终使用删除-再插入来更改键”（更好，但仍不足）

一个更好但仍不足的解决方案是遵循这一纪律：要更改键，请将其删除并重新插入。例如：

- b) 改用以下代码，问题在多大程度上得到了解决？

```
// Example 8-2: Better way to change a key
// in a map<int, string>. m
//
map<int,string>::iterator i = m.find( 13 );
if( i != m.end() )
{
    string s = i->second;
    m.erase( i );
    m.insert( make_pair( 9999999, s ) ); // OK
}
```

这样更好，因为它避免了对键的任何更改，即使是对排序中具有重要意义的可变成员的键也是如此。它甚至适用于我们的特定示例。那么，这一定就是解决方案，对吧？

不幸的是，在一般情况下，这仍然不够，因为键在容器中仍然可能被更改。有人可能会问：“什么？”“如果我们采用从不直接更改键对象的纪律，键如何在容器中被更改？”以下是两个反例：

- 1. 假设 Key 类型具有一些其他代码可以访问的外部可用状态——例如，指向可由系统其他部分修改（而无需通过 Key 对象）的共享缓冲区的指针。假设该外部可用状态参与 Compare 执行的比较。那么，更改外部可用状态，即使 Key 对象和使用关联容器的代码都不知道，也仍然可能改变键的相对顺序。因此，在这种情况下，即使拥有容器的代码试图遵循删除-再插入纪律，键顺序更改也可能在任何其他地方随时发生，因此无需执行删除-再插入操作。

- 2. 考虑 Key 类型为 string，Compare 类型将键解释为文件名并比较文件内容的情况。很明显，即使键从未更改，如果文件被另一个进程修改，或者（如果文件在网络上共享）甚至被世界另一端不同机器上的用户修改，键的相对顺序仍然可能改变。

### set 怎么样？

这就引出了 set。因为我们还没有为 map 找到好的答案，不妨看看 set 是如何处理这个问题的。

- 2. 能否通过 set::iterator 修改 set 的内容？为什么或为什么不？

思考 set 的一种方式是将其视为 Value 类型为 void 的 map<Key, Value>。你可能会期望 set 对其键类型的处理与 map 大致相同，并且 set<Key>::iterator 和 set<Key>::const_iterator 是同一回事——即它们都指向 const Key。这将防止程序员修改所指向的键。

遗憾的是，标准对 set 的说明不如对 map 那样清晰，但希望修改 set 中的对象是合理的——毕竟，所包含的对象可能包含不影响比较的其他信息。关于 set::iterator 是否应指向非 const 键，存在两种截然不同的观点阵营，因此在某些标准库实现中它确实如此，而在某些实现中则不然，这也不足为奇。换句话说，在实际中，你不能可移植地依赖于无需 const_cast 就能通过 set::iterator 修改 set 元素。在本书付印时，当前意图在标准 stan-



标准委员会正在为标准添加措辞，正式要求 set::iterator 和 set::const_iterator 都必须是常量迭代器，并且如果你想修改 set 中的对象，必须使用 const_cast 运算符。

然而，使用 const_cast 运算符是有充分理由的。请记住，集合和映射通常旨在以略有不同的方式使用。例如，假设你想要实现一个查找，给定客户姓名，查找客户的地址或电话号码。那么你可能会实现一个 map<string, CustData>，其中键是客户姓名，值是包含地址和电话信息的 CustData 结构。

但是，如果你已经有一个非常好的 Customer 类，其中包含客户的姓名和信息呢？那么，添加另一个包含除一个姓名字符串外所有相同信息的 CustData 结构，似乎是浪费程序员时间的不必要复杂性。另一方面，实现 map<string, Customer> 会浪费运行时资源，其中键是客户姓名的冗余副本，而该姓名已经存储在 Customer 对象内部。我们真的不应该存储两次该姓名。相反，你自然会想到实现一个 set<Customer>，它不需要新的数据结构，也不会产生冗余字符串开销。map<string, Customer> 允许你在 Customer 对象进入容器后修改它——set<Customer> 也应该如此，但在现实中（并且可能很快在合法性上），你将不得不使用 const_cast 来完成。当前一些 set 的实现允许你在不进行强制转换的情况下修改它；有些则不会。如果你使用的实现允许你修改它，并且/或者故意使用 const_cast 来修改它，请记住，set 的实现仍然要求你不要以改变 Customer 对象在容器中相对顺序的方式修改它。

考虑到我们最初两次制定更具体规则的尝试未能覆盖所有情况，并且考虑到即使是 set 和 map 也处理得略有不同，也许我们最好还是制定一条一般规则。

## 关键要求（再述）

我们应遵循什么规则才能确保正确使用关联容器？虽然将更具体的纪律编纂成法固然不错，但仅靠 const 是不够的（而且，无论如何，set 和 map 在当今实践中具有不同的“键常量性”政策），仅靠简单的编码规则也不够。因此，我们实际上无法比简单地陈述要求并补充“你必须知道自己在做什么”更具体了。

| 关联容器键规则 |
| :--- |
| 一旦键被插入关联容器，该键绝不能改变其在容器中的相对位置。 |

要注意键可能改变其相对顺序的直接和间接方式，并避免那些做法。你将避免与标准关联容器不必要的问题。

### 第 9 条：等价代码？难度：5

> 微妙的代码差异真的重要吗，尤其是在像递增函数参数这样简单的事情中？本条探讨了一种在 STL 风格代码中变得重要的有趣交互。

- 1. 描述以下代码的作用：
- // 示例 9-1
- // f( a++ );
- 尽可能完整地说明所有可能性。

- 2. 以下两个代码片段之间有什么区别（如果有）？
- // 示例 9-2(a)
- f( a++ );
- // 示例 9-2(b)
- f( a );
- a++;

- 3. 在问题 #2 中，做出简化假设：f() 是一个按值传递参数的函数，a 是具有自然语义的 operator++(int) 的类类型对象。现在示例 9-2(a) 和示例 9-2(b) 之间有什么区别（如果有）？

## 解答

- 1. 描述以下代码的作用：
- // 示例 9-1
- // f( a++ );
- 尽可能完整地说明所有可能性。
- 详尽的列表会令人望而生畏，但以下是主要可能性。

首先，f 可能是以下任何一种：

- 1. 宏。

在这种情况下，该语句可能意味着几乎任何东西，a++ 可能会被求值多次或根本不被求值。例如：

```
#define f(x) x            // once
#define f(x) (x,x,x,x,x,x,x,x,x) // 9 times
#define f(x)              // not at all
```

> 准则
> 避免使用宏。它们通常会使代码更难以理解，因此更难以维护。

- 2. 函数。

在这种情况下，首先对 a++ 求值，然后将结果作为参数传递给函数。通常，后递增以临时对象的形式返回 a 的先前值，因此 f() 可以按值或按常量引用获取其参数，但不能按非常量引用，因为非常量引用不能绑定到临时对象。

- 3. 对象。

在这种情况下，f 将是一个函数对象，即定义了 operator()() 的对象。同样，如果后递增返回 a 的先前值（后递增始终应该这样做），那么 f 的 operator()() 可以按值或按常量引用获取其参数。

- 4. 类型名。

在这种情况下，该语句首先对 a++ 求值，并使用该表达式的结果来初始化类型 f 的临时对象。

*****

接下来，a 可能是：

- 1. 宏。

在这种情况下，同样，a 可能意味着几乎任何东西。

- 2. 对象（可能是内置类型）。

在这种情况下，它必须是定义了合适的 operator++(int) 后递增运算符的类型。

通常，后递增应通过前递增实现，并应返回 a 的先前值：

```
// Canonical form of postincrement:
T T::operator++(int)
{
    T old( *this ); // remember our original value
    ++*this;        // always implement postincrement
                    // in terms of preincrement
    return old;     // return our original value
}
```

当然，重载运算符时，你确实有选择更改其正常语义来做“某些不寻常的事情”的选项。例如，以下代码可能会破坏大多数 f 类型的示例 9-1 代码，假设 a 是类型 A：

```
void A::operator++(int) // doesn't return anything
```

不要这样做。相反，请遵循以下明智的建议：

![](img/f51baeab982efeb9138d200070538a86_75_0.png)

- 3. 一个值，例如地址。

例如，a 可以是一个指针。

### 副作用的一些影响

对于剩余的问题，我将做出简化假设：f() 不是宏，且 a 是具有自然后递增语义的对象。

- 2. 以下两个代码片段之间有什么区别（如果有）？

// 示例 9-2(a)
//
f( a++ );

示例 9-2(a) 执行以下步骤：

- 1. a++。递增 a 并返回旧值。
- 2. f()。执行 f()，并将 a 的旧值传递给它。

示例 9-2(a) 确保在 f() 执行之前执行后递增，因此 a 获得其新值。如前所述，f() 仍然可能是函数、函数对象或导致构造函数调用的类型名。

一些编码标准指出，++ 等操作应始终出现在单独的行上，理由是在同一语句中执行多个 ++ 等操作可能很危险，因为存在序列点（关于此内容将在第 20 条和第 21 条中详细介绍）。相反，此类编码标准将推荐示例 9-2(b)：

// 示例 9-2(b)
//
f( a++ );
a++;

此示例执行以下步骤：

- 1. f()。执行 f()，并将 a 的旧值传递给它。
- 2. a++。递增 a 并返回旧值，然后忽略该值。

在两种情况下，f() 都会得到 a 的旧值。“那有什么大区别？”你可能会问。嗯，示例 9-2(b) 不会始终与示例 9-2(a) 产生相同的效果，因为示例 9-2(b) 确保在 f() 执行之后执行后递增，因此 a 获得其新值。

这有两个主要后果。首先，在 f() 抛出异常的情况下，示例 9-2(a) 确保 a++ 及其所有副作用已经成功完成；而示例 9-2(b) 确保 a++ 未被执行，且未发生任何副作用。

其次，即使在非异常情况下，如果 f() 和 a.operator++(int) 具有可见的副作用，那么它们执行的顺序可能很重要。更具体地说，考虑如果 f() 具有影响 a 本身状态的副作用会发生什么。这既非不可能也不罕见，即使 f() 不能且不会直接更改 a，也可能发生，我们将通过一个示例来说明。

### 剪刀、交通与迭代器

- 3. 在问题 #2 中，做出简化假设：f() 是一个按值传递参数的函数，a 是具有自然语义的 operator++(int) 的类类型对象。现在示例 9-2(a) 和示例 9-2(b) 之间有什么区别（如果有）？





区别在于，对于完全正常的 C++ 代码，示例 9-2(a) 可能是合法的，而示例 9-2(b) 则不合法。这是因为在示例 9-2(a) 中，存在一段时间，对象与 a 的旧值和新值同时存在。在示例 9-2(b) 中，不存在这样的重叠。

考虑当我们将 f() 替换为 list::erase()，并将 a 替换为 list::iterator 时会发生什么。现在第一种形式是有效的：

```
// Example 9-3(a)
//
// l is a list<int>
// i is a valid non-end iterator into l
//
l.erase( i++ ); // OK, incrementing a valid iterator
```

但第二种形式无效：

```
// Example 9-3(b)
//
// l is a list<int>
// i is a valid non-end iterator into l
//
l.erase( i ); // error, i is not a valid iterator
i++;
```

示例 9-3(b) 不正确的原因是，对 l.erase( i ) 的调用使 i 失效，因此之后你无法再对 i 调用 operator++()。

警告：有些程序员确实会编写类似示例 9-3(b) 的代码，也许是因为编码准则中有一项一刀切的政策，即在函数调用语句中丢弃类似 ++ 的操作。编写类似示例 9-3(b) 代码的程序员甚至可能经常“侥幸逃脱”（而未意识到危险），仅仅是因为它在当前编译器和库版本上碰巧能工作。但让他们警惕：类似示例 9-3(b) 的代码不可移植；它未被标准认可，并且很可能在将其移植到另一个编译器平台，甚至只是升级当前正在使用的编译器时，反咬他们一口。当它真的反咬时，会咬得很狠，因为“使用无效迭代器”bug 可能非常难以查找——除非你在调试时有幸使用一个良好的检查库实现，但那样你早就已经被警告过此类错误了。

一些母亲（同时也是软件工程师）给出了以下三条良好建议，我们应当始终努力遵循，以造福自己：

- 1. 不要拿着剪刀奔跑。
- 2. 不要在交通中玩耍。
- 3. 不要使用无效迭代器。

### 条目 10: 模板特例化和重载
难度：6

如何特例化和重载模板？当你这样做时，如何确定哪个模板被调用？尝试分析这 12 个示例。

- 1. 什么是模板特例化？给出一个示例。
- 2. 什么是偏特例化？给出一个示例。
- 3. 考虑以下声明：

```
template<class T1, typename T2>
void g( T1, T2 ); // 1
template<typename T> void g( T ); // 2
template<class T> void g( T, T ); // 3
template<class T> void g( T* ); // 4
template<class T> void g( T*, T ); // 5
template<class T> void g( T, T* ); // 6
template<class T> void g( int, T* ); // 7
template<> void g<int>( int ); // 8
void g( int, double ); // 9
void g( int ); // 10
```

以下每个调用会调用上述哪个函数？在适当的地方识别模板参数类型。

```
int i;
double d;
float f;
complex<double> c;

g( i ); // a
g<int>( i ); // b
g( i, i ); // c
g( c ); // d
g( i, f ); // e
g( i, d ); // f
g( c, &c ); // g
g( i, &d ); // h
g( &d, &d ); // i
g( &d ); // j
g( d, &i ); // k
g( &i, &i ); // l
```

## 解答

模板提供了 C++ 最强大的泛型形式。它们允许你编写与多种不相关对象一起工作的泛型代码——例如，包含各种字符的字符串、可以容纳任意类型对象的容器，以及可以对任意类型序列进行操作的算法。

- 1. 什么是模板特例化？给出一个示例。

模板特例化让模板能够处理特殊情况。有时，泛型算法对于某一类序列（例如，当给定随机访问迭代器时）可以工作得高效得多，因此为该情况特例化它，而对所有其他情况使用较慢但更通用的方法是有意义的。性能是特例化的常见原因，但不是唯一原因。例如，你也可以特例化模板，使其适用于不符合泛型模板所期望的正常接口的某些对象。

这些特殊情况可以使用两种形式的模板特例化来处理：显式特例化和偏特例化。

### 显式特例化

显式特例化允许你为特定的模板参数组合编写特定实现。例如，考虑以下函数模板：

```
template<typename T> void sort( Array<T>& v ) { /* ... */ };
```

如果我们有一种更快（或其他专门化）的方式来处理 char* 的数组，我们可以为该情况显式特例化 sort()：

```
template<> void sort<char*>( Array<char*>& );
```

编译器随后会选择最合适的模板。例如：

```
Array<int> ai;
Array<char*> apc;
sort( ai ); // calls sort<int>
sort( apc ); // calls specialized sort<char*>
```

### 偏特例化

#### 2. 什么是偏特例化？给出一个示例。

仅对于类模板，你可以定义不必修正主（未特例化）类模板所有参数的偏特例化。

以下是 C++ 标准 [C++98] 中 14.5.4 [temp.class.spec] 的一个示例。第一个模板是主模板类：

```
template<typename T1, typename T2, int I>
class A
{ };        // #1
```

我们可以将其特例化为 T2 是 T1* 的情况：

```
template<typename T, int I>
class A<T, T*, I> { };        // #2
```

或者 T1 是任意指针的情况：

```
template<typename T1, typename T2, int I>
class A<T1*, T2, I> { };      // #3
```

或者 T1 是 int 且 T2 是任意指针且 I 是 5 的情况：

```
template<typename T>
class A<int, T*, 5> { };      // #4
```

或者 T2 是任意指针的情况：

```
template<typename T1, typename T2, int I>
class A<T1, T2*, I> { };      // #5
```

声明 2 到 5 声明了主模板的偏特例化。编译器随后会选择合适的模板。来自 [C++98] 第 14.5.4.1 节的以下内容：

```
A<int, int, 1> a1;     // uses #1
A<int, int*, 1> a2;    // uses #2,
                         // T is int,
                         // I is 1
A<int, char*, 5> a3;   // uses #4, T is char
A<int, char*, 1> a4;   // uses #5, T1 is int,
                         // T2 is char,
                         // I is 1
A<int*, int*, 2> a5;   // ambiguous:
                         // matches #3 and #5
```

### 函数模板重载

现在让我们考虑函数模板重载。它与特例化不同，但与之相关。

C++ 允许你重载函数，同时确保调用正确的函数：

```
int f( int );
long f( double );

int i;
double d;

f( i );   // calls f(int)
f( d );   // calls f(double)
```

同样，你也可以重载函数模板，这引出了最后一个问题：

#### 3. 考虑以下声明：

```
template<typename T1, typename T2>
void g( T1, T2 );        // 1
template<typename T> void g( T );    // 2
template<typename T> void g( T, T ); // 3
template<typename T> void g( T* );   // 4
template<typename T> void g( T*, T ); // 5
template<typename T> void g( T, T* ); // 6
template<typename T> void g( int, T* ); // 7
template<typename T> void g( int, T* ); // 8
void g( int, double ); // 9
void g( int ); // 10
```

首先，让我们通过注意到这里有两组 g() 重载来稍微简化事情：接受单个参数的和接受两个参数的。

```
template<typename T1, typename T2>
void g( T1, T2 );        // 1
template<typename T> void g( T );    // 3
template<typename T> void g( T*, T ); // 5
template<typename T> void g( T, T* ); // 6
template<typename T> void g( int, T* ); // 7
void g( int, double ); // 9

template<typename T> void g( T ); // 2
template<typename T> void g( T* ); // 4
template<typename T> void g( int, T* ); // 8
void g( int ); // 10
```

请注意，我故意没有通过包含第二个参数带有默认值的重载来搅浑水。如果有这样的函数，



然后为了确定正确的顺序，它应在两个列表中都予以考虑——一次作为单参数函数（使用默认值），一次作为双参数函数（不使用默认值）。

现在让我们逐个考虑每个调用：

## 以下各项分别调用了上述哪些函数？在适当的地方，识别模板参数类型。

```
int     i;
double  d;
float   f;
complex<double> c;
```

```
g( i );     // a
```

- A. 这调用了 #10，因为它与 #10 完全匹配，且此类非模板函数始终优先于模板函数（参见 13.3.3）。

```
g<int>( i );     // b
```

- B. 这调用了 #8，因为正在显式请求 g<int>()。

```
g( i, i );     // c
```

- C. 这调用了 #3（T 为 int），因为这是最佳匹配。

```
g( c );     // d
```

- D. 这调用了 #2（T 为 complex<double>），因为没有其他 g() 可以匹配。

```
g( i, f );     // e
```

- E. 这调用了 #1（T1 为 int，T2 为 float）。你可能会认为 #9 非常接近——确实如此——但非模板函数仅在完全匹配时才被优先选用。在此例中，#9 只是接近，而非完全匹配。

```
g( i, d );     // f
```

- F. 这一次确实调用了 #9，因为此时 #9 是完全匹配，且非模板函数被优先选用。

```
g( c, &c );     // g
```

- G. 这调用了 #6（T 为 complex<double>），因为 #6 是最接近的重载。模板 #6 提供了 g() 的一个重载，其中第二个参数是指向与第一个参数相同类型的指针。

```
g( i, &d );     // h
```

- H. 这调用了 #7（T 为 double），因为 #7 是最接近的重载。

```
g( &d, d );     // i
```

- I. 这调用了 #5（T 为 double）。#5 提供了 g() 的一个重载，其中第一个参数是指向与第二个参数相同类型的指针。只剩下几个了：

```
g( c, d ); // j
```

- J. 显然，现在我们要的是 #4（T 为 double）。

```
g( d, &i ); // k
```

- K. 其他几个重载也很接近，但只有 #1 符合这里的要求（T1 为 double，T2 为 int*）。

最后：

```
g( &i, &i ); // l
```

- L. 这调用了 #3（T 为 int*），这是最接近的重载，尽管其他一些重载明确提到了指针参数。

好消息是，现代编译器通常对模板支持良好，因此你可以比过去更可靠、更可移植地使用上述特性。

（潜在的）坏消息是，如果你全部答对了，你可能比当前编译器更了解这些规则。

### 第 11 条：大师难度：8

为结束本节，这个谜题提供了一些有趣且轻松的代码技巧，同时也让你有机会练习构建自己的函数对象并复用标准库内置的算法设施。

编写一个程序来玩简化版大师棋，仅使用标准库容器、算法和流。通常，本书的目标是展示严谨且合理的软件工程。这一次，仅为了好玩，挑战稍微轻量一些。尽可能少使用 if、while、for 等关键字，并让程序使用尽可能少的语句。对于这一条，紧凑的代码是可以接受的。

## 简化规则摘要

开始游戏时，程序会随机选择四个钉子组成的字符串，采用某种内部顺序。每个钉子可以是三种颜色之一：红色（R）、绿色（G）或蓝色（B）。例如，程序可能会选 "RRBB"、"GGGG" 或 "BRGG"。

玩家进行连续猜测，直到猜出顺序。对于每个猜测，程序告诉玩家两个数字。第一个是颜色正确的钉子数量，与顺序无关。第二个是颜色和位置都正确的钉子数量。

以下是一个示例会话，其中程序选择了组合 "RRBB"：

```
guess--> RRBB
3 1
guess--> RBGG
2 1
guess--> BBRR
4 0
guess--> RRBB
4 4 - solved!
```

## 解答

这里提出的解答并非唯一正确答案。两者都可以很好地扩展到更多颜色和钉子，因为它们避免在算法中硬编码钉子颜色和组合大小限制。钉子颜色可以通过更改 colors 字符串来扩展；组合长度可以通过更改 comb 字符串的长度来直接更改。缺点是，两个解答都缺乏足够的错误检查。

问题的要求之一是尽量减少语句数量，因此这些解答在可能的地方都使用逗号而非分号作为语句分隔符。我们大多数人不习惯在 C 或 C++ 代码中看到这么多逗号，但实际上逗号可以用在比最初想象中更多的地方。另一个要求是避免内置控制关键字，因此出于我们的目的，三元 ?: 运算符将充当 if/else 的替代品。

## 解答 #1

第一个解答的思路是，通过仅对玩家输入的猜测字符串进行一次遍历来评估每个猜测。第一个解答仍然使用一个 while。在第二个解答中，我们将用 find_if 替换它（尽管会进一步牺牲清晰度）。

要了解此代码的基本结构，让我们从主程序开始：

```
typedef map<int,int> M;

int main() {
    const string colors("BGR"); // possible colors
    string comb(4, ' '),         // combination
           guess;                // current guess
```

扩展此程序以处理更多颜色或每个组合更多钉子很容易：要更改颜色，请更改 colors。要使猜测长度更长或更短，请使 comb 更长或更短。

int cok, pok = 0;        // right color & place
M cm, gm;                // helper structures

我们需要一个字符串来保存要查找的组合，另一个来保存猜测。其余的是用于处理每个猜测的工作数据。

我们需要做的第一件事是生成组合：

```
srand( time(0) ),
generate( comb.begin(), comb.end(),
          ChoosePeg(colors) );
```

在对内置随机数生成器播种后，我们使用标准库的 generate() 设施来生成一个组合。这里 generate() 使用类型为 ChoosePeg 的函数对象，通过为每个钉子位置调用一次 ChoosePeg 的函数调用运算符 operator()() 来生成组合，以确定该位置的颜色。我们稍后将看到 ChoosePeg 的工作原理。

现在我们只需要主循环，以打印提示并处理猜测：

```
while( pok < comb.size() )
    cout << "\n\nguess--> ",
    cin >> guess,
    guess.resize( comb.size(), ' ' ),
```

我们进行一些基本的输入错误处理。如果玩家的猜测太长，则截断猜测；如果太短，则用空格填充。填充短猜测允许玩家作弊，方法是尝试单字母猜测直到找到正确字母，然后尝试双字母猜测找到第二个字母，以此类推，逐步猜出解答。此代码不费心防止这种情况。

接下来，我们需要清除工作区并处理猜测：

cm = gm = M(),

我们需要以两种方式处理猜测：首先，确定颜色和位置都正确的钉子数量（pok，即"位置正确"）。分别，确定颜色正确但不一定位置正确的钉子数量（cok，即"颜色正确"）。为了避免对猜测进行两次遍历，我们首先使用 transform() 处理两个范围，并让 CountPlace 函数对象累积关于组合和猜测中每种颜色出现的钉子数量的信息：

```
transform( comb.begin(), comb.end(),
 guess.begin(), guess.begin(),
 CountPlace( cm, gm, pok ) ),
```

标准库的 transform 算法作用于两个输入范围——这里，组合和猜测字符串被视为字符序列。现在，transform() 实际上做的比我们需要的更多；它还可以生成输出，而我们不关心输出。忽略输出的最简单方法是确保提供的 CountPlace 函数对象实际上不更改任何内容，然后将输出放回猜测字符串，这实际上是一个空操作。

请注意，CountPlace 函数对象还会填充我们的 cm 和 gm 映射，除了其主要目的计算 pok 之外。这些辅助映射随后在第二阶段中使用，其中 for_each 循环遍历颜色（而不是猜测）并计算每种颜色有多少个钉子会匹配：

```
for_each ( colors.begin(), colors.end(), ColorColor( cm, gm, cok ) ),
```

for_each() 算法可能是标准库中最著名的算法。它所做的就是遍历一个范围，并将提供的函数对象应用于范围中的每个元素。在此例中，CountColor 对象负责计数，然后统计两个字符串中每种颜色有多少个钉子匹配。

在完成处理猜测的所有工作后，我们报告结果：

cout << cok << " " << pok;

请注意，while 循环体周围不需要花括号，因为整个循环体是一条语句，多亏了所有那些逗号。

最后，当循环结束时，我们就完成了：

cout << " - solved\n";

在了解整个程序预期工作方式后，让我们看看三个辅助函数对象。

## ChoosePeg

辅助对象中最简单的是 ChoosePeg，用于生成组合：

```
class ChoosePeg
{
public:
	ChoosePeg( const string& colors )
		: colors_(colors) { }

	char operator()() const
```



{ return colors_[rand() % colors_.size(); }

private:
    const string& colors_;
};

每次调用 operator()() 都会生成另一个钉子的颜色。
要不是 ChoosePeg 记住了对有效颜色字符串的引用，它本可以是一个普通函数。我们本可以将 colors 设为全局字符串，从而污染全局命名空间。此解决方案更倾向于避免全局数据，并让 ChoosePeg 封装得更好，而不是将 colors 字符串设为全局，并让 ChoosePeg 依赖于对全局数据的了解。

## CountPlace

接下来，CountPlace 负责计算 pok，即颜色正确且位置正确的钉子数量。它还负责填充关于猜测字符串和组合字符串的统计信息，以便 CountColor 稍后进行汇总。

```
class CountPlace {
public:
    CountPlace( M& cm, M& gm, int& pok )
    : cm_(cm), gm_(gm), pok_(pok=0) { }
    char operator()( char c, char g )
    {
        return ++cm_[c],
        ++gm_[g],
        pok_ += (c == g),
        g;
    }
private:
    M& cm_, M& gm_;
    int& pok_;
};
```

每次调用 operator()() 都会将组合中的一个钉子 c 与猜测中对应的钉子 g 进行比较。如果它们相等，我们就递增 pok_。现在映射的目的更加清晰了。每个映射存储给定字符串中出现的某种颜色（颜色的 char 值转换为 int）的钉子数量。

由于 transform() 的语义，operator()() 必须返回某个 char。我们返回什么其实并不重要，因为尽管输出被重定向回猜测字符串，但猜测字符串不会再被使用。不过，为了简单和整洁，我们只是返回猜测的钉子颜色，这样猜测字符串就保持未修改状态。

## CountColor

最后，CountColor 负责计算 cok，使用 CountPlace 生成的统计信息。它以显而易见的方式实现这一点：对于每种可能的颜色，它添加匹配钉子的数量，不论位置如何，也就是说组合中和猜测中该颜色钉子数量的较小值。

```
class CountColor {
public:
    CountColor( M& cm, M& gm, int& cok )
        : cm_(cm), gm_(gm), cok_(cok) { }

    void operator()( char c ) const
    { cok_ += min( cm_[c], gm_[c] ); }

private:
    M& cm_, M& gm_;
    int& cok_;
};
```

## Summary

将所有内容整合到一个完整程序中，我们得到如下内容：

```
#include <iostream>
#include <algorithm>
#include <map>
#include <string>
#include <ctime>
#include <cstdlib>
using namespace std;

typedef map<int,int> M;

class ChoosePeg {
public:
    ChoosePeg( const string& colors )
        : colors_(colors) { }

    char operator()( ) const
    { return colors_[rand( ) % colors_.size( )]; }

private:
    const string& colors_;
};

class CountPlace {
public:
    CountPlace( M& cm, M& gm, int& pok )
        : cm_(cm), gm_(gm), pok_(pok=0) { }

    char operator()( char c, char g )
    {
        return ++cm_[c],
               ++gm_[g],
               pok_  += (c == g),
               g;
    }

private:
    M& cm_, M& gm_;
    int& pok_;
};

class CountColor {
public:
    CountColor( M &cm, M &gm, int &cok )
        : cm_(cm), gm_(gm), cok_(cok) { }
    void operator()( char c ) const
    { cok_ += min( cm_[c], gm_[c] ); }

private:
    M &cm_, M &gm_;
    int &cok_;
};

int main()
{
    const string colors("BGR");    // possible colors
    string comb(4, '.');           // combination
    string guess;                  // current guess
    int cok, pok = 0;              // right color & place
    M cm, gm;                      // helper structures

    srand( time(0) );
    generate( comb.begin(), comb.end(),
              ChoosePeg( colors ) );

    while( pok < comb.size() )
    {
        cout << "\n\nguess--> ",
        cin >> guess,
        guess.resize( comb.size() ),
        cm = gm = M();

        transform( comb.begin(), comb.end(),
                   guess.begin(), guess.begin(),
                   CountPlace( cm, gm, pok ) );

        for_each( colors.begin(), colors.end(),
                  CountColor( cm, gm, cok ) );

        cout << cok << ' ' << pok;
    }
    cout << " - solved!\n";
}
```

## Solution #2

第二个解决方案的想法是让主程序简单到只需说“在输入中查找组合”。以下是主程序：

```
int main()
{
    srand( time(0) ),
    find_if( istream_iterator<string>(cin),
             istream_iterator<string>(),
             Combination() );
}
```

就这些。Combination 谓词必须完成所有工作。

## Combination

显然，我们期望 Combination 的默认构造函数会生成一个组合：

```
class Combination {
public:
    Combination()
    : comb_(4, '.' )
    {
        generate( comb_.begin(), comb_.end(), ChoosePeg() ),
        Prompt();
    }
};
```

请注意，这个 ChoosePeg() 与第一个解决方案中的不同；稍后会详细说明。生成组合后，构造函数会发出第一个提示，仅此而已。

接下来，Combination::operator()() 会将每个输入的猜测字符串与组合进行比较，如果匹配组合则返回 true，否则返回 false：

```
bool operator()( string guess ) const // one round
{
    int cok, pok; // right color & place
    guess.resize( comb_.size(), '\0' );
    cok = accumulate( colors.begin(), colors.end(),
                      ColorMatch( 0, &comb_, &guess ),
                      ColorMatch::Count );
    pok = inner_product( comb_.begin(), comb_.end(),
                         guess.begin(), 0,
                         plus<int>(),
                         equal_to<char>() );
    cout << cok << ' ' << pok,
    (pok == comb_.size())
    ? cout << " - solved!\n", true
    : (Prompt(), false);
}
```

同样，我们会根据需要调整猜测的大小，以进行一些基本的错误处理。

主要工作将再次分两个阶段完成。区别在于，这次两个阶段是颠倒的，我们也不限制自己只遍历一次输入。首先，我们确定 cok，即颜色正确但可能位置正确也可能不正确的钉子数量：

```
cok = accumulate( colors.begin(), colors.end(),
                  ColorMatch( 0, &comb_, &guess ),
                  ColorMatch::Count );
```

稍后我们将查看 ColorMatch 辅助类。

第 2 阶段是计算 pok，即颜色和位置都正确的钉子数量。为此，我们将使用一个看似不合适的算法：

```
pok = inner_product( comb_.begin(), comb_.end(),
                     guess.begin(), 0,
                     plus<int>(),
                     equal_to<char>() );
```

我们这里并没有进行数学矩阵计算，那为什么要使用 inner_product() 呢？简短的回答是，因为它就在那里。

更详细的回答是，它是行为最接近我们想要的算法。inner_product() 算法：

- 接受两个输入范围
- 对两个范围的第一个元素执行指定操作（我们称之为 op2），然后对两个范围的第二个元素执行该操作，依此类推；以及
- 执行另一个指定操作符（我们称之为 op1）来组合结果。

碰巧 op1 和 op2 的默认值分别是加法和乘法。但我们想要的只是略有不同。对于 op1，加法就可以了，我们只希望 op2 在两个字符相等时返回 1，否则返回 0，这恰好是使用类似 equal_to<char>() 的相等比较并让生成的 bool 提升为 int 时得到的结果。

如果 inner_product() 这个名称仍然让你担心，可以把这个标准算法看作是 accumulate()（在单个输入范围中计数事物）和 transform（处理两个输入范围）的一种混合体，并带有一点灵活性来自定义如何处理两个范围中的元素。数学内积计算是同一描述的一种特例，但 inner_product() 算法的规定更为通用，可以适应不同的组合和统计输入序列的方式，正如我们刚才所见。

```
cout << cok << ' ' << pok,
(pok == comb_.size())
? cout << " - solved!\n", true
: (Prompt(), false);
}
```

最后，该运算符还生成用户界面，包括猜测反馈以及随后的提示或完成消息。

至于非静态数据成员，我们只需要最明显的一个：



private:
string comb; // 实际组合

非静态成员到此为止。Combination 的其余成员都是静态的：

```
static char ChoosePeg() { return colors[rand() % colors.size()]; }
```

请注意，由于封装发生了变化——colors 字符串与 ChoosePeg() 在同一作用域中——我们可以简化 ChoosePeg()，并将其变成一个无状态函数。

```
static void Prompt() { cout << "\n\nGuess--> "; }
static const string colors; // possible colors
};
```

```
const string Combination::colors = "BGR";
```

由于 Combination 现在是唯一需要知道可能颜色和猜测长度的类，我们可以将这些信息巧妙地隐藏在 Combination 的作用域内。

## ColorMatch

我们还需要的唯一东西是一个 ColorMatch 函数对象。请记住，它的用法如下：

```
cok = accumulate( colors.begin(), colors.end(),
ColorMatch( 0, &comb_, &guess ),
ColorMatch::Count ),
```

这里有几个细节需要注意。请注意，ColorMatch 实际上是被累积的值的类型。这意味着 accumulate() 将返回最终的 ColorMatch 值，而我们需要的是一个 int。这很容易解决——我们只需提供一个到 int 的转换：

```
class ColorMatch {
public:
ColorMatch( int i, const string* s1, const string* s2 )
    : cok_( i ), s1_(s1), s2_(s2) { }
operator int() const { return cok_; }
```

现在，当我们像上面这样使用 accumulate() 时，我们将使用 ColorMatch 对象进行 Count() 计算，而不是添加 int 之类的普通值。也就是说，对于 colors 中的每个字符，accumulate() 都会应用函数 ColorMatch::Count()，它接收一个表示目前计数的 ColorMatch 值和要处理的下一个 colors 字符：

```
static ColorMatch Count( ColorMatch& cm, char c )
{
    return
    ColorMatch(
        cm.cok_ +
        min( count( cm.s1_->begin(), cm.s1_->end(), c ),
             count( cm.s2_->begin(), cm.s2_->end(), c ) ),
        cm.s1_, cm.s2_ );
}
```

Count() 的任务是找出两个字符串中颜色为 c 的钉子数量（虽然不一定在相同位置），并将其添加到当前的 ColorMatch 计数中。它通过简单地使用另一个标准算法 count() 来确定每个字符串中颜色为 c 的钉子数量，并取较小的那个数值。Count() 然后返回一个包含新计数的新 ColorMatch 对象。由于 Count() 会对每种可能的颜色调用一次，最终 ColorMatch 对象的 cok_ 值将正好是我们想要的数字：即颜色正确但不一定位置正确的钉子数量。

最后，函数对象保存一些私有状态：

```
private:
    int cok_;
    const string *s1_, *s2_;
};
```

## 总结

同样，将所有部分组合成一个完整的程序，可以更容易地看到各个部分如何配合和共存：

```
#include <iostream>
#include <algorithm>
#include <iterator>
#include <functional>
#include <string>
#include <ctime>
#include <cstdlib>
using namespace std;

class ColorMatch {
public:
    ColorMatch( int i, const string* s1, const string* s2 )
        : cok_(i), s1_(s1), s2_(s2) {}

    operator int() const { return cok_; }

    static ColorMatch Count( ColorMatch& cm, char c )
    {
        return
        ColorMatch(
            cm.cok_ +
            min( count( cm.s1_->begin(), cm.s1_->end(), c ),
                 count( cm.s2_->begin(), cm.s2_->end(), c ) ),
            cm.s1_, cm.s2_ );
    }

private:
    int cok_;
    const string *s1_, *s2_;
};

class Combination
{
    public:
    Combination()
        : comb_(4, '.' )
    {
        generate( comb_.begin(), comb_.end(), ChoosePeg ),
              Prompt();
    }

    bool operator()( string guess ) const // one round
    {
        int cok, pok; // right color & place

        return
        guess.resize( comb_.size(), '.' ),
        cok = accumulate( colors.begin(), colors.end(),
                          ColorMatch( 0, &comb_, &guess ),
                          ColorMatch::Count ),
        pok = inner_product( comb_.begin(), comb_.end(),
                             guess.begin(), 0,
                             plus<int>(),
                             equal_to<char>() ),
        cout << cok << '<' << pok,
        (pok == comb_.size())
            ? (cout << " - solved!\n", true)
            : (Prompt(), false);
    }

private:
    string comb_; // actual combination

    static char ChoosePeg() { return colors[rand() % colors.size()]; }
    static void Prompt() { cout << "\n>guess-> "; }
    static const string colors; // possible colors
};

const string Combination::colors = "BGR";

int main()
{
    srand( time(0) ),
    find_if( istream_iterator<string>(cin),
             istream_iterator<string>(),
             Combination() );
}
```

## 比较两种解决方案

本条目有两个目的。一个目的是对一些 C++ 特性进行一些有趣的尝试，因此我们享受了一些逗号运算符的创造性用法，这些用法在实际生产代码中很少，甚至永远不应该使用。

然而，另一个目的，也是更严肃的目的，是更好地了解泛型编程以及 C++ 标准库所提供的现成、可直接使用的内容。每种解决方案都以不同的方式和不同的目标来实现这一目的。塑造解决方案 1 的主要目标是避免多次遍历输入。在这个简单的程序中，这并非性能考量，因为其运行时间主要由用户输入而非程序处理所主导，但避免多次遍历是一项值得了解的实用技术，适用于实际代码。在什么情况下你可能希望避免多次遍历数据？一个常见的例子是，当输入数据非常大时，如果数据大于内存且需要从磁盘读取两次或更多次，多次遍历可能代价高昂——显然，避免不必要的慢速二级存储访问是可取的。另一个例子是，多次遍历可能是不可能的——你可能只有一次机会处理数据，例如当输入来自输入迭代器时。

塑造解决方案 2 的主要目标是拥有简洁且富有表现力的主流程，以及更好地封装的内部代码。虽然比解决方案 1 稍长，但解决方案 2 更清晰，因为它避免了通过辅助结构在主循环的两次遍历之间进行解决方案 1 那种可能令人困惑的间接协调。当我们允许对输入数据进行两次遍历时，就不需要那些结构了，因此两次遍历变得独立而非相互依赖。因此，它们更容易理解。

两种解决方案都让我们有机会重复使用标准库，并且都展示了在生产代码中可能有用的技术。（但是，是的，在生产代码中，我会避开所有那些逗号；那些只是为了好玩。）

本页故意留空

## 优化与性能

效率对程序员来说一直很重要。它是 C 和 C++ 传统中的关键支柱之一，其中“不为不使用的东西付费”的指导原则——也称为零成本原则——一直处于语言和库设计的前沿，并且在很大程度上已经实现。

本节连同书末的两个附录，对几个因其实际影响而被选中的关键 C++ 优化问题进行了深入探讨。何时以及如何优化你的代码？`inline` 到底有什么作用？为什么花哨的优化会（并且确实会）给我们带来麻烦？最后，也是对我来说最有趣的是，如果你在编写多线程安全代码，这些答案中的一些会如何改变？毕竟，我们关注的是现实世界中的效率问题，虽然 C++ 标准对线程只字未提，但越来越多的一线程序员每天都在编写多线程 C++ 代码。他们会关心这些答案。

### 条目 12：inline

> 与普遍看法相反，关键字 `inline` 并非某种万能药。然而，在正确使用时，它是一个有用的工具。问题是：你应该何时使用它？

- 1. `inline` 有什么作用？
- 2. 将函数声明为 `inline` 是否能提高效率？
- 3. 你应当何时以及如何决定将函数声明为 `inline`？

## 解答

- 1. `inline` 有什么作用？

  将函数声明为 `inline` 会指示编译器可以选择将函数代码的副本直接放置在代码使用的每个位置。在编译器这样做的情况下，它避免生成函数调用。





## 2. 将函数声明为 `inline` 是否能提高效率？

不一定。

首先，如果你在先问清楚自己想优化什么之前就试图回答这个问题，那你就掉进了一个经典陷阱。第一个问题必须是：“你所说的效率是什么意思？”上面的问题是指程序大小？内存占用？执行时间？开发速度？构建时间？还是其他什么？

其次，与普遍看法相反，内联可能会改善或恶化上述任何一种效率方面：

- a) 程序大小。许多程序员认为内联会增加程序大小，因为编译器不是只保留一份函数代码，而是在每个使用该函数的地方都创建一份副本。这通常是对的，但不总是如此。如果函数的大小小于编译器为执行函数调用而必须生成的代码，内联将减少程序大小。

- b) 内存占用。除了基本程序大小（见上文）之外，内联通常对程序的内存使用几乎没有或没有影响。

- c) 执行时间。许多程序员认为内联函数会改善执行时间，因为它避免了函数调用开销，并且因为“看穿”函数调用的面纱，让编译器的优化器有更多机会施展其优化技巧。这可能是对的，但通常不是。如果函数不是被极其频繁地调用，通常不会在整体程序执行时间上看到明显改善。事实上，情况往往恰恰相反。如果内联增加了调用函数的大小，它将降低该调用者的引用局部性，这意味着如果调用者的内循环不再适合处理器缓存，整体程序速度实际上可能会变慢。

为了更好地理解这一点，请记住大多数程序不是CPU密集型的。最常见的瓶颈可能是I/O密集型，这可能包括从网络带宽或延迟到文件或数据库访问的任何内容。

- d) 开发速度，构建时间。为了最有用，`inline` 代码必须对调用者可见，这意味着调用者必须依赖于 `inlined` 代码的内部实现。依赖于另一个模块的内部实现细节会增加模块的实际耦合（不过，它不会增加它们的理论耦合，因为调用者实际上并不使用被调用者的任何内部内容）。通常，当函数发生变化时，调用者不需要重新编译，只需重新链接。当 `inlined` 函数发生变化时，调用者被迫重新编译。此外，在调试时还有一个完全独立的开发速度损失，因为对大多数调试器来说，进入内联函数并管理其中的断点往往更加困难。

有一种情况可以说，内联函数可以被视为一种开发速度优化——即当编写访问器函数（见下文）的成本过高，以至于无法证明提供访问器函数以避免将数据成员设为公开这一良好做法是合理的。在这种情况下，有些人会认为内联鼓励良好的编码风格和更好的模块封装。

最后，如果你想以某种方式提高效率，请始终首先考虑你的算法和数据结构。它们会带来数量级的整体改进，而像内联这样的过程优化通常（注意，通常）会产生不那么显著的结果。

### 先说“不”

## 3. 何时以及如何决定内联函数？

答案与应用任何其他优化的时间相同：在性能分析器告诉你之后，绝不早一分钟。对于这个准则有少数有效的例外情况，在这种情况下你可以合理地立即内联，例如对于一个可能始终为空的空函数，或者当你被绝对迫使时——例如，在编写非导出模板时。

> 准则
> 优化的第一条规则：不要做。
> 优化的第二条规则：暂时不要做。

归根结底，内联总是要付出代价的，哪怕只是增加耦合，你在知道自己会获利之前——也就是说，得到更好的回报之前——绝不应该为任何东西付费。

“但是我总能知道瓶颈在哪里，”你可能会想。别担心，你并不孤单。大多数程序员在某个时候都这么想，但他们仍然是错的。大错特错。程序员臭名昭著地不擅长猜测其代码真正瓶颈所在的地方。有时，我们运气好，猜对了。大多数时候，我们没有。

通常，只有实验证据（即性能分析输出）才能帮助你找出真正的热点所在。十有八九，程序员在没有某种性能分析工具的情况下，无法识别其代码中的头号热点瓶颈。多年来，我遇到过几位程序员，他们争论不休，直到自己（或同事）满脸通红，声称这不适用于他们，他们能持续“感觉”到代码中热点所在。在同样的岁月里，我从未见过这样的说法被证明是始终正确的。我们很擅长自欺欺人。

最后，请注意另一个实际原因：性能分析器在识别哪些内联函数不应该被内联方面要差得多。

### 计算密集型任务（例如数值库）呢？

有些人编写小巧精悍的库代码，例如高级科学和工程数值库，可以凭经验进行内联并取得相当不错的效果。然而，即使是那些开发人员，也倾向于审慎地进行内联，并在之后而非之前进行调优。请注意，编写一个模块然后比较“开启内联”和“关闭内联”的性能通常是一个不可靠的想法，因为“全开”或“全关”是一种粗略的衡量方式，只能告诉你平均情况。它不会告诉你哪些函数受益，也不会告诉你每个函数受益了多少。即使在这些情况下，你通常也最好使用性能分析器，并根据其建议进行优化。

### 访问器呢？

有些人会争辩说，单行访问器函数（例如“X& Y::f() { return myX_; }”）是一个合理的例外，可以或应该自动内联。我理解这种推理，但要小心。至少，所有内联代码都会增加耦合。因此，除非你事先确定内联会有帮助，否则将决定推迟到性能分析时并无坏处。如果到那时，性能分析器确实指出内联会有帮助，至少你知道你所做的是值得做的，并且你将耦合和可能的构建开销推迟到了真正重要的时候。这还不算是个坏交易。

> **准则**
> 在性能分析证明需要之前，避免内联或详细调优。

### 第13条：延迟优化，第1部分：一个普通的旧字符串

### 难度：2

写时复制（也称为“惰性复制”）是一种使用引用计数的常见优化。你知道如何实现它吗？在这个第一个条目中，我们考虑一个简单的普通字符串，它根本没有引用计数。在本迷你系列的其余部分，我们将看到添加写时复制语义对类可能产生的影响。

请考虑以下简化的String类。（注意：这并非旨在成为一个完整的字符串设施。它已被精简以作为示例，缺少你在真实字符串类中通常会看到的许多常见操作。特别是，我没有显示operator=()，因为其代码基本上与拷贝构造相同。）

```
namespace Original
{
    class String
    {
    public:
        String();            // start off empty
        ~String();           // free the buffer
        String( const String& ); // take a full copy
        void Append( char );   // append one character

        // ... operator=() etc. omitted ...

    private:
        char*    buf_;       // allocated buffer
        size_t   len_;       // length of buffer
        size_t   used_;      // # chars actually used
    };
};
```

这是一个不包含任何花哨优化的简单String。当你复制一个Original::String时，新对象会立即分配自己的缓冲区，你立即就有两个完全不同的对象。

你的任务：实现Original::String。

### 解决方案

### 实现Original::String

下面是一个直接的实现。默认构造函数和析构函数很容易编写：

```
namespace Original {

String::String() : buf_(0), len_(0), used_(0) { }

String::~String() { delete[] buf_; }
}
```

接下来，要实现拷贝赋值，我们只需创建一个新缓冲区，并使用标准copy()算法来复制原始内容：

```
String::String( const String& other )
    : buf_( new char[other.len_] ),
      len_(other.len_),
      used_(other.used_)
```



```
{ copy( other.buf_, other.buf_ + used_, buf_ ); }
```

我选择实现一个额外的 Reserve() 辅助函数以提高代码清晰度，因为除了 Append() 之外，其他修改函数也会用到它。Reserve() 确保我们的内部缓冲区至少为 n 字节长，并使用指数增长策略分配额外空间：

```
void String::Reserve( size_t n )
{
if( len_ < n )
{
size_t newlen = max( len_ * 1.5, n );
char* newbuf = new char[ newlen ];
copy( buf_, buf_ + used_, newbuf );
delete[] buf_; // now all the real work is
buf_ = newbuf; // done, so take ownership
len_ = newlen;
}
}
```

最后，Append() 只需确保有足够空间，然后追加新字符：

```
void String::Append( char c )
{
Reserve( used_ + 1 );
buf_[used_++] = c;
}
```

## 旁注：最佳缓冲区增长策略是什么？

当 String 对象在当前分配的缓冲区中空间不足时，它需要分配一个更大的缓冲区。关键问题是：新缓冲区应该有多大？请注意，这个问题很重要，因为我们即将进行的分析也适用于其他使用分配缓冲区的结构和容器，例如标准 vector。

有几种流行的缓冲区增长策略。我将按所需分配次数以及给定字符平均被复制的次数来说明每种策略的复杂度，针对最终长度为 N 的字符串。

### a) 精确增长。

在这种策略中，新缓冲区的大小正好足以满足当前操作的需求。例如，追加一个字符，然后再追加另一个字符，将强制进行两次分配。首先，分配一个新缓冲区，为现有字符串和第一个新字符腾出空间。接下来，再分配另一个新缓冲区，为之前的内容和第二个新字符腾出空间。

- 优点：没有空间浪费。
- 缺点：性能较差。这种策略需要 O(N) 次分配，每个字符平均需要 O(N) 次复制操作，但在最坏情况下常数因子较高（与下面选项 (b) 中增量大小为 1 的情况相同）。常数因子的控制权在用户代码手中，而非 String 实现者。

### b) 固定增量增长。

新缓冲区应比当前缓冲区大固定的量。例如，64 字节的增量大小意味着所有字符串缓冲区的长度都将是 64 字节的整数倍。

- 优点：空间浪费很少。缓冲区中未使用空间的量受增量大小限制，且不随字符串长度变化。
- 缺点：性能中等。这种策略既需要 O(N) 次分配，每个字符平均也需要 O(N) 次复制操作。也就是说，分配次数和给定字符被复制的平均次数都随字符串长度呈线性变化。然而，常数因子的控制权在 String 实现者手中。

### 指数增长。

新缓冲区的大小是当前缓冲区的 F 倍。例如，当 F = 5 时，向一个已经长度为 100 字节的满字符串追加另一个字符，将分配一个长度为 150 字节的新缓冲区。

优点：性能良好。这种策略需要 O(logN) 次分配，每个字符平均需要 O(1) 次复制操作。也就是说，分配次数随字符串长度的对数变化，但给定字符被复制的平均次数是常数，这意味着使用此策略创建字符串所需的复制工作量，最多比事先知道字符串大小所需的工作量大一个常数因子。

缺点：有一些空间浪费。缓冲区中未使用空间的量始终严格小于 N×F 字节，但这仍然是 O(N) 的平均空间浪费。

下表总结了权衡：

| 增长策略 | 分配次数 | 字符复制次数 | 浪费空间 |
|---|---|---|---|
| 精确 | O(N)，常数因子高 | O(N)，常数因子高 | 无 |
| 固定增量 | O(N) | O(N) | O(1) |
| 指数 | O(logN) | O(1) | O(N) |

一般来说，性能最好的策略是指数增长。考虑一个从空开始增长到 1,200 个字符长的字符串。固定增量增长需要 O(N) 次分配，并且平均需要将每个字符复制 O(N) 次（在此例中，使用 32 字节增量，即 38 次分配，平均每个字符复制 19 次）。指数增长需要 O(log N) 次分配，并且平均只需要对每个字符进行 O(1) 次——即一到两次——复制（是的，真的；请参见下方参考）。在此例中，使用 1.5 的因子，即 10 次分配，平均每个字符复制 2 次。

| | 1,200 字符字符串 | | 12,000 字符字符串 | |
|---|---|---|---|---|
| | 固定增量增长（32 字节） | 指数增长（1.5x） | 固定增量增长（32 字节） | 指数增长（1.5x） |
| 内存分配次数 | 38 | 10 | 380 | 16 |
| 每个字符平均复制次数 | 19 | 2 | 190 | 2 |

这一结果可能令人惊讶。更多信息，请参见 Andrew Koenig 在 1998 年 9 月 JOOP（面向对象编程期刊）上的专栏。Koenig 还说明了，同样一般来说，最佳增长因子不是 2，而是大约 1.5。他还说明了为什么给定字符被复制的平均次数是常数——也就是说，它不取决于字符串的长度。

### 第 14 条：懒惰优化，第 2 部分：引入懒惰
难度：3

写时复制是一种常见的优化。你知道如何实现它吗？

Original::String（来自第 13 条）固然很好，但有时会对字符串对象进行复制，使用时不做修改，然后丢弃。

> “这似乎很可惜，”第 13 条中 Original::String 的实现者可能会对自己皱眉说，“我总是要做分配新缓冲区的所有工作（这可能很昂贵），而结果可能是根本不需要，如果用户只是从新字符串读取然后销毁它。我本可以简单地让两个字符串对象在内部共享一个缓冲区，暂时避免复制，只有在确定需要时才真正进行复制，因为其中一个对象将尝试修改字符串。这样一来，如果用户从不修改副本，我就永远不需要做额外的工作！”

她面带微笑，眼中充满决心，设计了一个 Optimized::String，它使用写时复制实现（也称为“懒惰复制”），通过对底层字符串表示进行引用计数来实现：

```cpp
namespace Optimized
{
    class StringBuf
    {
    public:
        StringBuf();        // start off empty
        ~StringBuf();       // delete the buffer
        void Reserve( size_t n ); // ensure len >= n

        char*  buf;         // allocated buffer
        size_t len;         // length of buffer
        size_t used;        // # chars actually used
        unsigned refs;      // reference count

    private:
        // No copying...
        // ...
        StringBuf( const StringBuf& );
        StringBuf& operator=( const StringBuf& );
    };

    class String
    {
    public:
        String();           // start off empty
        ~String();          // decrement reference count
                            // (delete buffer if refs==0)
        String( const String& );  // point at same buffer and
                            // increment reference count
        void Append( char );      // append one character

        // ... operator=() etc. omitted ...

    private:
        StringBuf* data_;
    };
};
```

你的任务：实现 Optimized::StringBuf 和 Optimized::String。你可能希望添加一个私有的 String::AboutToModify() 辅助函数来简化逻辑。

- 1. 此条目恰好还展示了命名空间的另一种用途——即更清晰的阐述。它使代码既易于作为代码阅读，也易于用人类语言讨论。撰写上述描述比撰写名为 Original String 和 OptimizedString 的不同类要好得多，更不用说那些更长的名称会使阅读和编写示例代码稍微困难一些。明智地使用命名空间同样可以提高生产代码的可读性，以及在设计会议和代码评审中的“可讨论性”。





## SOLUTION

首先，让我们考虑 StringBuf。请注意，默认的成员逐个复制和赋值对 StringBuf 来说没有意义，因此这两个操作都被禁止（声明为私有且未定义）。

Optimized::StringBuf 现在承担了 Original::String 曾为你完成的部分工作。StringBuf 的默认构造和析构正如你所期望的那样：

```cpp
namespace Optimized
{
StringBuf::StringBuf()
: buf(0), len(0), used(0), refs(1) { }

StringBuf::~StringBuf() { delete[] buf; }
}
```

Reserve() 同样来自我们的 Original::String，很熟悉：

```cpp
void StringBuf::Reserve( size_t n )
{
    if( len < n )
    {
        size_t newlen = max( len * 1.5, n );
        char* newbuf = new char[ newlen ];
        copy( buf, buf+used, newbuf );

        delete[] buf; // now all the real work is
        buf = newbuf; // done, so take ownership
        len = newlen;
    }
}
```

StringBuf 就这些。

接下来，考虑 String 本身。默认构造函数很容易实现：

```cpp
String::String() : data_(new StringBuf) { }
```

在析构函数中，我们必须记住管理引用计数，因为可能有其他 String 对象共享同一个 StringBuf 表示。如果其他 String 仍在使用 StringBuf，我们就不去管它，只是在递减使用计数后离开，以表示我们不再关心它。但如果我们是 StringBuf 的最后一个客户端，我们就清理它：

```cpp
String::~String()
{
    if( --data_->refs < 1 ) // last one out ...
    {
        delete data_; // ... turns off the lights
    }
}
```

改变引用计数的唯一其他地方是在拷贝构造函数中，我们将编写它以实现懒拷贝语义，只需指向另一个 String 现有的 StringBuf 并增加计数以记录我们的存在。这是一个“浅”拷贝。只有当我们发现需要修改共享此缓冲区的字符串之一时，我们才会分离出共享表示（即进行深拷贝）。

```cpp
String::String( const String& other )
    : data_(other.data_)
{
    ++data_->refs;
}
```

我选择实现一个额外的 AboutToModify() 辅助函数以提高代码清晰度，因为除了 Append() 之外，其他修改器也会用到它。AboutToModify() 确保我们拥有内部缓冲区的非共享副本——如果尚未执行深拷贝，它会懒惰地执行深拷贝。为了方便，AboutToModify() 还接受一个最小缓冲区大小提示，这样我们就不会不必要地对整个字符串进行自己的副本，然后立即进行第二次分配以获取更多空间。

```cpp
void String::AboutToModify( size_t n )
{
    if( data_->refs > 1 )
    {
        auto_ptr<StringBuf> newdata( new StringBuf );
        newdata->Reserve( max( data_->len, n ) );
        copy( data_->buf, data_->buf+data_->used, newdata->buf );
        newdata->used = data_->used;

        --data_->refs;
        data_ = newdata.release(); // now all the real work is
    } // done, so take ownership
    else
    {
        data_->Reserve( n );
    }
}
```

既然所有其他机制都已就位，Append() 就很简单了。和以前一样，它只是声明即将修改字符串，从而确保物理字符串缓冲区既未共享又足够大以容纳一个额外字符。然后它继续进行更改：

```cpp
void String::Append( char c ) {
    AboutToModify( data_->used+1 );
    data_->buf[data_->used++] = c;
}
```

就这些。在下一步中，我们将使接口稍微丰富一点，看看会发生什么。

### 第 15 条：延迟优化，第 3 部分：
#### 迭代器和引用
#### 难度：6

在这个小系列的第三部分中，我们将研究引用和迭代器对写时复制字符串的影响。你能发现问题所在吗？

考虑来自第 14 条的写时复制 Optimized::String 类，但增加了两个新函数：Length() 和 operator[]()。

```cpp
namespace Optimized
{
    class StringBuf
    {
    public:
        StringBuf();          // start off empty
        ~StringBuf();         // delete the buffer
        void Reserve( size_t n ); // ensure len >= n

        char*   buf;          // allocated buffer
        size_t  len;          // length of buffer
        size_t  used;         // # chars actually used
        unsigned refs;        // reference count

    private:
        // No copying...
        //
        StringBuf( const StringBuf& );
        StringBuf& operator=( const StringBuf& );
    };
    class String
    {
    public:
        String();             // start off empty
        ~String();              // decrement reference count
                               // (delete buffer if refs==0)
        String( const String & ); // point to same buffer and
                               // increment reference count
        void Append( char );   // append one character
                               // append one character
        size_t Length() const; // string length

        char& operator[](size_t); // element access
        const char operator[](size_t) const;

        // ... operator=() etc. omitted ...

    private:
       void AboutToModify( size_t n );
       StringBuf* data_;    // lazy copy, ensure len==n
    };
}
```

这允许如下代码：

```cpp
if ( s.Length() > 0 )
{
   cout << s[0];
   s[0] = 'a';
}
```

实现 Optimized::String 的新成员。其他成员是否需要因为新成员函数而更改？请解释。

## SOLUTION

考虑来自第 14 条的写时复制 Optimized::String 类，但增加了两个新函数：Length() 和 operator[]()。

本条的目的是演示，为什么添加像 operator[] 这样的功能会改变 Optimized::String 的语义，以至于影响类的其他部分。但首先要解决首要问题：

实现 Optimized::String 的新成员。

Length() 函数很简单：

```cpp
namespace Optimized
{
   size_t String::Length() const
   {
      return data_->used;
   }
}
```

然而，operator[] 并不像乍看之下那么简单。在接下来的内容中，我希望你注意到，operator[] 所做的事情（非 const 版本返回指向字符串的引用）与 begin() 和 end() 对标准字符串所做的事情（它们返回“指向”字符串的迭代器）实在没有什么不同。任何 std::basic_string 的写时复制实现都会遇到我们下面讨论的相同考虑因素。

### 为可共享字符串编写 operator[]

下面是一个天真的第一次尝试：

```cpp
// BAD: Naïve attempt #1 at operator[]
//
char& String::operator[]( size_t n )
{
    return data_->buf[n];
}

const char String::operator[]( size_t n ) const
{
    return data_->buf[n];
}
```

这远远不够好。考虑：

```cpp
// Example 15-1: Why attempt #1 doesn't work
//
void f( const Optimized::String& s )
{
    Optimized::String s2( s ); // take a copy of the string
    s2[0] = 'x';               // oops: also modifies s!
}
```

你可能会认为，示例 15-1 的程序员对这个副作用会有点不高兴。你是对的。毕竟，他不仅在本意只修改一个字符串时却同时修改了两个字符串，而且那个不可见地被修改的字符串本应是 const！可怜的 f() 的作者因此变成了某种撒谎者，因为他最终无意中修改了他承诺会保持 const 的东西。但他并非有意撒谎，因为这里根本没有任何强制转换或其他颠覆/扭曲行为。事情尽管如此还是出了严重问题，这可不是什么好景象，除非是少数也喜欢看车祸的奇怪人士。

那么，让我们回到 String::operator[]() 再试一次。至少，我们最好确保字符串不是共享的，否则调用者可能会无意中修改在他看来是两个无关 String 的东西。“啊哈，”曾经天真的程序员想，“我会调用 AboutToModify() 来确保我使用的是非共享表示。”于是他做了如下事情：

```cpp
// BAD: Inadequate attempt #2 at operator[]
//
char& String::operator[]( size_t n )
{
    AboutToModify( data_->len );
    return data_->buf[n];
}

const char String::operator[]( size_t n ) const
{   // no need to check sharing status this time
    return data_->buf[n];
}
```

这看起来不错，但仍然不够。问题是，我们只需稍微重新排列示例 15-1 中的问题代码，就又回到了之前的情况：

```cpp
// Example 15-2: Why attempt #2 doesn't work either
//
void f( Optimized::String& s )
{
    char& rc = s[0];   // take a reference to the first char
    Optimized::String s2( s );   // take a copy of the string
    rc = 'x';   // oops: also modifies s2!
}
```

你可能会认为，示例 15-2 的可怜程序员对这个惊喜也会有点不安。你又是对的，但就撰写本文时而言，某些流行的 basic_string 实现恰恰存在这个写时复制相关的 bug。

问题在于，引用是在原始字符串未共享时获取的，但随后字符串变成了共享状态，通过引用的单次更新修改了两个 String 对象的可见状态。

### 关键概念：不可共享的字符串

当调用非 const operator[]() 时，除了获取 StringBuf 的非共享副本外，我们还需要将字符串标记为“不可共享”，以防用户记住了引用（并稍后尝试使用它）。

现在，将字符串标记为“永久不可共享”会起作用，但这实际上有点过分。事实证明，我们真正需要做的只是将字符串标记为“暂时不可共享。”要了解我的意思，请考虑，引用已经是



returned by operator[]() into the string must be considered invalid after the next mutating operation. That is, code like this:

```cpp
// Example 15-3: Why references are
// invalidated by mutating operations
//
void f( Optimized::String& s )
{
    char& rc = s[0];
    s.Append( 'i' );
    rc = 'x';    // error: oops, buffer may have
                 // moved if s did a reallocation
}
```

should already be documented as invalid, whether or not the string uses copy-on-write. In short, calling a mutator clearly invalidates references into the string because you never know if the underlying memory may move—and move invisibly, from the point of view of the calling code.

Given that fact, in Example 15-2, rc would be invalidated anyway by the next mutating operation on s. So instead of marking s as "unshareable for all time" just because someone might have remembered a reference into it, we could just mark it "unshareable until after the next mutating operation," when any such remembered reference would be invalidated anyway. To the user, the documented behavior is the same.

### Do any of the other members need to be changed because of the new member functions? Explain.

As we can now see, the answer is yes.

First, we need to be able to remember whether a given string is currently unshareable so that we won't use reference counting when copying it. We could just throw in a Boolean flag. To avoid even that overhead, though, let's just encode the "unshareable" state directly in the refs count by agreeing that "refs == the biggest unsigned int there can possibly be" means "unshareable." We'll also add a flag to AboutToModify() that advises whether to mark the string unshareable.

```cpp
// GOOD: Correct attempt #3 at operator[]
//
// Add a new static member for convenience, and
// change AboutToModify() appropriately. Because
// now we'll need to clone a StringBuf more than
// one function (see the String copy constructor,
// below), we'll also move that logic to a
// single function... it was time for StringBuf to
// have its own copy constructor, anyway.
//
const size_t String::Unshareable = numeric_limits<size_t>::max();
```

StringBuf::StringBuf( const StringBuf& other, size_t n )
: buf(0), len(0), used(0), refs(1)
{
    Reserve( max( other.len, n ) );
    copy( other.buf, other.buf+other.used, buf );
    used = other.used;
}

void String::AboutToModify(
    size_t n,
    bool markUnshareable /* = false */
)
{
    if( data_->refs > 1 && data_->refs != Unshareable )
    {
        StringBuf* newdata = new StringBuf( *data_, n );
        --data_->refs; // now all the real work is
        data_ = newdata; // done, so take ownership
    }
    else
    {
        data_->Reserve( n );
    }
    data_->refs = markUnshareable ? Unshareable : 1;
}

char& String::operator[]( size_t n )
{
    AboutToModify( data_->len, true );
    return data_->buf[n];
}

const char String::operator[]( size_t n ) const
{
    return data_->buf[n];
}

Note that all the other calls to AboutToModify() continue to work as originally written.

Now all we need to do is make String's copy constructor respect the unshareable state, if it's set:

String::String( const String& other )
{
    // If possible, use copy-on-write.
    // Otherwise, take a deep copy immediately.
    //
    if( other.data_->refs != Unshareable )
    {
        data_ = other.data_;
        ++data_->refs;
    }
    else
    {
        data_ = new StringBuf( *other.data_ );
    }
}

String's destructor needs a small tweak, too:

String::~String()
{
    if( data_->refs == Unshareable || --data_->refs < 1 )
    {
        delete data_;
    }
}

The other String functions work as originally written:

String::String() : data_(new StringBuf) { }

void String::Append( char c )
{
    AboutToModify( data_->used+1 );
    data_->buf[data_->used++] = c;
}

That's about it... in a single-threaded environment, that is. In the final Item of this lazy-optimization miniseries, we'll consider how multithreading affects our copy-on-write string. See Item 16 for the juicy details.

## Summary

Here's all the code together. Note that I've also taken this opportunity to implement a slight change to StringBuf::Reserve(); it now rounds up the chosen "new buffer size" to the next multiple of four, in order to ensure that the size of the memory buffer's size is always a multiple of 4 bytes. This is in the name of efficiency, because many popular operating systems don't allocate memory in chunks smaller than this, anyway. For small strings, this code is also a bit faster than the original version. (The original code would allocate a 1-byte buffer, then a 2-byte buffer, then a 3-byte buffer, then a 4-byte buffer, and then a 6-byte buffer before the exponential-growth strategy would really kick in. The code below goes straight to a 4-byte buffer, then an 8-byte buffer, and so on.)

```cpp
namespace Optimized {

class StringBuf
{
public:
    StringBuf();
    // start off empty
    ~StringBuf(); // delete the buffer
    StringBuf( const StringBuf& other, size_t n = 0 );
    // initialize to copy of other,
    // and ensure len == n

    void Reserve( size_t n ); // ensure len >= n

    char* buf; // allocated buffer
    size_t len; // length of buffer
    size_t used; // # chars actually used
    unsigned refs; // reference count

private:
    // No copying...
    StringBuf( const StringBuf& );
    StringBuf& operator=( const StringBuf& );
};

class String
{
public:
    String(); // start off empty
    ~String(); // decrement reference count
    String( const String& ); // (delete buffer if refs==0)
    // point at same buffer and
    // increment reference count
    void Append( char ); // append one character
    size_t Length() const; // string length
    char& operator[]( size_t ); // element access
    const char operator[]( size_t ) const;
    // ... etc. omitted

private:
    void AboutToModify( size_t n, bool markUnshareable /* = false */ );
    // lazy copy, ensure len>=n
    // and mark if unshareable
    static size_t Unshareable;
    StringBuf* data_;
};

}

StringBuf::StringBuf()
: buf(0), len(0), used(0), refs(1) { }

StringBuf::~StringBuf() { delete[] buf; }

StringBuf::StringBuf( const StringBuf& other, size_t n )
{
    Reserve( max( other.len, n ) );
    copy( other.buf, other.buf+other.used, buf );
    used = other.used;
}

void StringBuf::Reserve( size_t n )
{
    if( len < n )
    {
        // Same growth code as in Item 14, except now we round
        // the new size up to the nearest multiple of 4 bytes.
        size_t needed = max( size_t(len * 1.5), n );
        size_t newlen = needed ? 4 * ((needed-1)/4 + 1) : 0;
        char* newbuf = newlen ? new char[ newlen ] : 0;
        if( buf )
        {
            copy( buf, buf+used, newbuf );
        }

        delete[] buf; // now all the real work is
        buf = newbuf; // done, so take ownership
        len = newlen;
    }
}

const size_t String::Unshareable = numeric_limits<size_t>::max();

String::String() : data_(new StringBuf) {}

String::~String()
{
    if( data_->refs == Unshareable || --data_->refs < 1 )
    {
        delete data_;
    }
}

String::String( const String& other )
{
    // If possible, use copy-on-write.
    // Otherwise, take a deep copy immediately.
    //
    if( other.data_->refs != Unshareable )
    {
        data_ = other.data_;
        ++data_->refs;
    }
    else
    {
        data_ = new StringBuf( *other.data_ );
    }
}

void String::AboutToModify(
    size_t n,
    bool markUnshareable /* = false */
)
{
    if( data_->refs > 1 && data_->refs != Unshareable )
    {
        StringBuf* newdata = new StringBuf( *data_, n );
        --data_->refs; // now all the real work is
        data_ = newdata; // done, so take ownership
    }
    else
    {
        data_->Reserve( n );
    }
    data_->refs = markUnshareable ? Unshareable : 1;
}

void String::Append( char c )
{
    AboutToModify( data_->used+1 );
    data_->buf[data_->used++] = c;
}

size_t String::Length() const
{
    return data_->used;
}

char& String::operator[]( size_t n )
{
    AboutToModify( data_->len, true );
    return data_->buf[n];
}

const char String::operator[]( size_t n ) const
{
    return data_->buf[n];
}

### 第 16 条：延迟优化，第 4 部分：多线程环境 难度：8

In this final chapter of the miniseries, we consider the effects of thread safety on copy-on-write strings. Is lazy copy really an optimization? The answer may surprise you.

- 1. Why is Optimized::String (from Item 15) not thread-safe? Give examples.
- 2. Demonstrate how to make Optimized::String thread-safe:



- a) 假设存在用于获取、设置和比较整数值的原子操作；并且
- b) 假设不存在。
- 3. 对性能有什么影响？请讨论。

## SOLUTION

## 写时复制（COW）的线程安全问题

标准 C++ 对线程问题保持沉默。与 Java 不同，C++ 没有内置的线程支持，也不试图通过语言来解决线程安全问题。那么，为什么要有一个关于线程和并发相关问题的条目呢？仅仅是因为我们中越来越多的人正在编写多线程（MT）程序，如果不涵盖线程安全问题，对写时复制 String 实现的讨论就不完整。良好的 C++ 线程类和框架几乎与 C++ 本身一样悠久。今天，它们包括 ACE 中的设施、作为 omniORB 一部分提供的 omniThread 库以及许多商业库。很有可能，今天你已经在使用这些库之一，或者在使用你自己围绕操作系统本机服务的内部封装。

与本条目配合使用，另请参见附录 A：并非真正的优化（在多线程世界中）。该附录与本条目中的结果有重叠并在此基础上进行了扩展。它不仅演示了错误优化对你和你的生产代码可能产生的影响，还演示了如何检测它们并保护自己免受其影响。本条目呈现了结果摘要，更多详细信息见附录 B：单线程与多线程安全 String 实现的测试结果。

- 1. 为什么 Optimized::String（来自条目 15）不是线程安全的？请举例说明。

使用对象的代码有责任根据需要确保对对象的访问被串行化。例如，如果某个 String 对象可能被两个不同的线程修改，那么可怜的 String 对象本身并不负责保护自己免受滥用。使用 String 的代码有责任确保两个线程永远不会同时尝试修改同一个 String 对象。

条目 15 中代码的问题有两个方面。首先，写时复制（COW）实现旨在隐藏这样一个事实：两个不同的可见 String 对象可能共享一个共同的隐藏状态。因此，String 类有责任确保调用代码永远不会修改其表示被共享的 String。所示的 String 代码已经做到了这一点，即在调用者尝试修改 String 时，如果有必要，执行深拷贝（取消共享表示）。这一部分通常没问题。

不幸的是，这引出了第二个问题，即 String 中取消共享表示的代码不是线程安全的。想象两个 String 对象 s1 和 s2，满足以下条件：

- a) s1 和 s2 碰巧在底层共享相同的表示（没问题，因为 String 就是为此设计的）；
- b) 线程 1 尝试修改 s1（没问题，因为线程 1 知道没有其他人正在尝试修改 s1）；
- c) 线程 2 尝试修改 s2（没问题，因为线程 2 知道没有其他人正在尝试修改 s2）；
- d) 同时（错误）

问题在于 (d)。同时，s1 和 s2 都会尝试取消共享它们的共享表示，而执行此操作的代码不是线程安全的。具体来说，请考虑 String::AboutToModify() 中的第一行代码：

```
void String::AboutToModify(
    size_t n,
    bool markInshareable = false)
{
    if (data_->refs > 1 && data_->refs != Unshareable)
    {
    /* ... etc ... */
```

这个 if 条件不是线程安全的。首先，即使是对 data_->refs > 1 的求值也可能不是原子的。如果是这样，那么当线程 1 尝试求值 data_->refs > 1 而线程 2 正在更新 refs 的值时，从 data_->refs 读取的值可能是任何值——1、2，甚至既不是原始值也不是新值。问题在于 String 没有遵循基本的线程安全要求：使用对象的代码必须根据需要确保对对象的访问被串行化。在这里，String 必须确保没有两个线程会同时以危险的方式使用相同的 refs 值。实现此目的的传统方法是使用互斥量或信号量来串行化对共享 StringBuf（或仅其 refs 成员）的访问。在这种情况下，至少“比较 int”操作必须保证是原子的。

这引出了第二个问题：即使读取和更新 refs 是原子的，即使我们知道我们运行在单 CPU 机器上，因此线程是交错执行而非真正并发的，if 条件仍然有两个部分。问题在于执行上述代码的线程可能在求值条件的第一部分后、求值第二部分之前被中断。在我们的示例中：

| 线程 1 | 线程 2 |
| :--- | :--- |
| 进入 s1 的 AboutToModify() 求值 "data_->refs > 1"（真，因为 data_->refs 是 2） | |
| 上下文切换 | |
| | 进入 s2 的 AboutToModify()（运行至完成，包括将 data_->refs 递减到值 1）退出 s2 的 AboutToModify() |
| 上下文切换 | |
| 求值 "data_->refs != Unshareable"（真，因为 data_->refs 现在是 1）进入 AboutToModify() 的“我是共享的并且需要取消共享”块，该块克隆表示，将 data_->refs 递减到值 0，并放弃对 StringBuf 的最后一个指针。砰，我们有了内存泄漏，因为之前由 s1 和 s2 共享的 StringBuf 现在永远无法被删除 退出 s1 的 AboutToModify() |

讲完这些，我们现在准备看看如何解决这些安全问题。

## 保护 COW 字符串

在接下来的所有内容中，请记住，目标不是保护 Optimized::String 免受所有可能的滥用。毕竟，使用 String 对象的代码仍有责任知道任何给定的可见 String 对象是否可能被不同线程使用，并在必要时进行适当的并发控制——这只是正常情况。这里的问题是，由于底层存在额外的共享，调用代码无法仅仅履行其正常的注意义务，因为它不知道哪些 String 对象真正完全不同，哪些只是看起来不同但实际上不可见地连接在一起。因此，目标仅仅是让 Optimized::String 回到足够安全的水平，以便其他使用 String 的代码可以假设不同的 String 对象真正不同，并因此根据需要执行通常的适当并发控制。

## 2. 演示如何使 Optimized::String 线程安全：

- a) 假设存在用于获取、设置和比较整数值的原子操作；并且
- b) 假设不存在。

我将先回答 (b)，因为它更通用。这里需要的是一种锁管理设备，例如互斥量。4 我们即将做的事情的关键非常简单。事实证明，如果我们做得正确，我们只需要锁定对引用计数本身的访问。

在做任何其他事情之前，我们需要将一个 Mutex 成员对象添加到 Optimized::StringBuf 中。让我们将该成员命名为 m：

```
namespace Optimized
{
class StringBuf
{
public:
StringBuf(); // start off empty
~StringBuf(); // delete the buffer
StringBuf( const StringBuf& other, size_t n = 0 ); // initialize to copy of other,
// and ensure len >= n

void Reserve( size_t n ); // allocate len >= n

char* buf; // allocated buffer
size_t len; // length of buffer
size_t used; // # chars actually used
unsigned refs; // reference count
Mutex m; // serialize work on this object

private:
// No copying..
// StringBuf( const StringBuf& );
StringBuf& operator=( const StringBuf& );
};
};
```

唯一必然同时操作两个 StringBuf 对象的函数是拷贝构造函数。String 仅从两个地方调用 StringBuf 的拷贝构造函数（来自 String 自己的拷贝构造函数和 AboutToModify()）。请注意，String 只需要串行化对引用计数的访问，因为根据定义，没有 String 会对共享的 StringBuf 执行任何操作。（如果它是共享的，它将被读

- 4. 如果你使用 Win32，所谓的“临界区”（对该术语的轻微挪用）比互斥量高效得多，除非你真的需要 Win32 互斥量的重量级功能，否则应该使用它。





为了拷贝一份。但我们不必担心其他人试图更改或调用 Reserve() 或以其他方式修改/移动缓冲区。)

默认构造函数不需要锁：

```
String::String() : data_(new StringBuf) {}
```

析构函数只需锁定对引用计数的检查和更新即可：

```
String::~String()
{
    bool bDelete = false;
    data_->m_Lock(); //--------------------------------
    if( data_->refs == Unshareable || --data_->refs < 1 )
    {
        bDelete = true;
    }
    data_->m_Unlock(); //--------------------------------
    if( bDelete )
    {
        delete data_;
    }
}
```

对于 String 拷贝构造函数，请注意，我们可以假设在该操作期间，另一个 String 的数据缓冲区不会被修改或移动，因为序列化对可见对象的访问是调用者的责任。然而，我们仍然必须像上面一样序列化对引用计数本身的访问：

```
String::String( const String& other )
{
    bool bSharedIt = false;
    other.data_->m_Lock(); //--------------------------------
    if( other.data_->refs == Unshareable )
    {
        bSharedIt = true;
        data_ = other.data_;
        ++data_->refs;
    }
    other.data_->m_Unlock(); //--------------------------------

    if( bSharedIt )
    {
        data_ = new StringBuf( *other.data_ );
    }
}
```

因此，使 String 拷贝构造函数变得安全并不算太难。这引出了 AboutToModify()，它非常相似。但请注意，此示例代码实际上在整个深拷贝操作期间都持有锁——实际上，锁仅在查看 refs 值时以及在末尾更新 refs 值时才严格需要。但我们不妨锁定整个操作，而不是在深拷贝期间释放锁然后仅为了更新 refs 而重新获取锁，以换取略好的并发性：

```
void String::AboutToModify(
        size_t n,
        bool markUnshareable /* = false */
)
{
    data_->mLock(); //----------------------------
    if( data_->refs > 1 && data_->refs != Unshareable )
    {
        StringBuf* newdata = new StringBuf( *data_, n );
        //--data_->refs; // now all the real work is
        data_->mUnlock(); // done, so take ownership
        data_ = newdata; // done, so take ownership
    }
    else
    {
        data_->mUnlock(); //----------------------------
        data_->Reserve( n );
    }
    data_->refs = markUnshareable ? Unshareable : 1;
}
```

其他函数都不需要更改。Append() 和 operator[]() 不需要锁，因为一旦 AboutToModify() 完成，我们就保证不再使用共享表示。Length() 不需要锁，因为根据定义，如果我们的 StringBuf 未共享，我们也没问题（没有其他线程会修改我们的 used 计数），如果它是共享的，我们也没问题（其他线程在执行任何工作前会先获取自己的副本，因此仍然不会修改我们的 used 计数）：

```
void String::Append( char c )
{
    AboutToModify( data_->used+1 );
    data_->buf[data_->used++] = c;
}
```

```
size_t String::Length() const
{
    return data_->used;
}
```

```
char& String::operator[]( size_t n )
{
    AboutToModify( data_->len, true );
    return data_->buf[n];
}
```

```
const char String::operator[]( size_t n ) const
{
    return data_->buf[n];
}
```

再次请注意，这一切中有趣的地方在于：我们需要进行的唯一锁定涉及引用计数本身。

有了上述观察和通用解决方案，让我们回头看问题的 (a) 部分：

- a) 假设存在用于获取、设置和比较整数值的原子操作；以及

> 注意：这些函数通常比互斥锁等通用同步原语高效得多。然而，说我们可以使用原子整数操作“代替锁”是一种谬误，因为仍然需要锁定——锁定通常只是比其他替代方案便宜，但绝非免费，正如我们将看到的那样。

以下是 String 的线程安全实现，假设我们有三个函数：IntAtomicGet()、IntAtomicDecrement() 和 IntAtomicIncrement()，它们安全地返回新值。我们将基本上做与上面相同的事情，但仅使用原子整数操作来序列化对引用计数的访问：

```
namespace Optimized
{

String::String() : data_(new StringBuf) { }

String::~String()
{
    if( IntAtomicGet( data_->refs ) == Unshareable ||
        IntAtomicDecrement( data_->refs ) < 1 )
    {
        delete data_;
    }
}

String::String( const String& other )
{
    if( IntAtomicGet( other.data_->refs ) != Unshareable )
    {
        data_ = other.data_;
        IntAtomicIncrement( data_->refs );
    }
    else
    {
        data_ = new StringBuf( *other.data_ );
    }
}
```

```
void String::AboutToModify(
    size_t n,
    bool markUnshareable = false /* = false */
)
{
    size_t refs = IntAtomicGet( data_->refs );
    if( refs > 1 && refs != Unshareable )
    {
        StringBuf* newdata = new StringBuf( *data_, n );
        if( IntAtomicDecrement( data_->refs ) < 1 )
        {
            // just in case two threads
            delete newdata; // are trying this at once
        }
        else
        {
            data_ = newdata; // now all the real work is
            // done, so take ownership
        }
    }
    else
    {
        data_->Reserve( n );
    }
    data_->refs = markUnshareable ? Unshareable : 1;
}
```

```
void String::Append( char c )
{
    AboutToModify( data_->used+1 );
    data_->buf[data_->used++] = c;
}
```

```
size_t String::Length() const
{
    return data_->used;
}
```

```
char& String::operator[]( size_t n )
{
    AboutToModify( data_->len, true );
    return data_->buf[n];
}
```

```
const char String::operator[]( size_t n ) const
{
    return data_->buf[n];
}
```

- 3. 性能有什么影响？请讨论。

没有原子整数操作，写时复制通常会带来显著的性能惩罚。即使有原子整数操作，COW 也会使常见的 String 操作花费近 50% 更长的时间，即使在单线程程序中也是如此。

一般来说，在多线程就绪的代码中，写时复制往往是个坏主意。这是因为调用代码不再能知道两个不同的 String 对象在底层是否实际共享同一表示，因此 String 必须承担开销以进行足够的序列化，使得调用代码可以承担其正常的线程安全责任。取决于更高效选项（如原子整数操作）的可用性，性能影响范围从中等到深远。

## 一些实证结果

在此测试环境中，我测试了以下六种主要的字符串实现风格。

| 名称 | 描述（之前所示代码的改进版本） |
|---|---|
| Plain | 未引用计数的字符串；所有其他实现均以此为模型 |
| COW_Unsafe | Plain + COW，非线程安全 |
| COW_AtomicInt | Plain + COW + 线程安全 |
| COW_AtomicInt2 | COW_AtomicInt + StringBuf 与数据在同一缓冲区中 |
| COW_CritSec | Plain + COW + 线程安全（Win32 临界区） |
| COW_Mutex | Plain + COW + 线程安全（Win32 互斥量）（使用 Win32 互斥量而非 Win32 临界区的 COW_CritSec） |

我还加入了第七种风格，以衡量优化内存分配而非优化拷贝的结果：

| Plain_FastAlloc | Plain + 优化的内存分配器 |

我重点比较了 Plain 与 COW_AtomicInt。COW_AtomicInt 通常是最高效的线程安全 COW 实现。结果如下：

- 1. 对于所有修改和可能修改的操作，COW_AtomicInt 始终不如 Plain。这是自然而然的，也是预料之中的。

- 2. 当存在许多未修改的副本时，COW 应该能发挥优势。但对于平均字符串长度为 50 的情况：



- a) 当所有副本中有 33% 从未被修改，其余各仅被修改一次时，COW_AtomicInt 仍然比 Plain 慢。

- b) 当所有副本中有 50% 从未被修改，其余各仅被修改三次时，COW_AtomicInt 仍然比 Plain 慢。

This second result may be the more surprising one to many—particularly the result that COW_AtomicInt is slower in cases in which there are more copy operations than mutating operations in the entire system!

这一结果对许多人来说可能更令人惊讶——特别是在整个系统中复制操作多于变更操作的情况下，COW_AtomicInt 反而更慢的结果！

Note that in both cases traditional thread-unsafe COW did perform better than Plain. This shows that COW can be an optimization for purely single-threaded environments, but it is less often appropriate for thread-safe code.

请注意，在两种情况下，传统的非线程安全 COW 确实优于 Plain。这表明 COW 可以作为纯单线程环境的一种优化，但对于线程安全代码来说，它较少适用。

- 3. It is a myth that COW's principal advantage lies in avoiding memory allocations. Especially for longer strings, COW's principal advantage is that it avoids copying the characters in the string.

- 3. 认为 COW 的主要优势在于避免内存分配是一种误解。尤其是对于较长的字符串，COW 的主要优势在于它避免了复制字符串中的字符。

- 4. Optimized allocation, not COW, was a consistent true speed optimization in all cases (but note that it does trade off space). Here is perhaps the most important conclusion from the Detailed Measurements section in the appendices:

- 4. 优化的分配，而非 COW，在所有情况下都是一致的真正速度优化（但请注意，这确实以空间为代价）。以下是附录“详细测量”部分中或许最重要的结论：

> Most of COW's primary advantage for small strings could be gained without COW by using a more efficient allocator. (Of course, you could also do both—use COW and an efficient allocator.)

> 对于小字符串，COW 的大部分主要优势可以通过使用更高效的分配器在不使用 COW 的情况下获得。（当然，你也可以两者兼用——既使用 COW 又使用高效的分配器。）

Let's briefly raise and answer two natural questions.

让我们简要地提出并回答两个自然的问题。

First, why measure something as inefficient as COW_CritSec? The answer is simple: Because at least one popular commercial basic_string implementation used this method as recently as 2000 (and perhaps still does, I haven't seen their code lately), despite the fact that COW_CritSec is nearly always a pessimization. Be sure to check whether your library vendor is doing this, because if the library is built for possible multithread use, you will bear the performance cost all the time, even if your program is single-threaded.

首先，为什么要测量像 COW_CritSec 这样低效的东西？答案很简单：因为至少有一个流行的商业 basic_string 实现在 2000 年（也许至今仍在，我最近没看过他们的代码）仍在使用这种方法，尽管 COW_CritSec 几乎总是一种性能劣化。请务必检查你的库供应商是否在这样做，因为如果库是为可能的多线程用途构建的，你将始终承担性能代价，即使你的程序是单线程的。

Second, what's COW_AtomicInt2? It's the same as COW_AtomicInt except that instead of allocating a StringBuf and then separately allocating the data buffer, the StringBuf and data are in the same allocated block of memory. Note that all other COW_* variants use a fast allocator for the StringBuf object (so that there's no unfair double allocation cost), and the purpose of COW_AtomicInt2 is mainly to demonstrate that I have actually addressed that concern. COW_AtomicInt2 is actually slightly slower than COW_AtomicInt for most operations, because of the extra logic.

其次，COW_AtomicInt2 是什么？它与 COW_AtomicInt 相同，只是不再是先分配一个 StringBuf 然后再单独分配数据缓冲区，而是将 StringBuf 和数据放在同一块已分配的内存中。请注意，所有其他 COW_* 变体都为 StringBuf 对象使用快速分配器（因此没有不公平的双重分配开销），而 COW_AtomicInt2 的目的主要是证明我确实解决了该问题。COW_AtomicInt2 对大多数操作实际上比 COW_AtomicInt 稍慢，因为有额外的逻辑。

I also tested the relative performance of various integer operations (incrementing int, incrementing volatile int, and incrementing int using the Win32 atomic integer operations) to ensure that COW_AtomicInt results were not unfairly skewed by poor implementations or function call overhead.

我还测试了各种整数操作（递增 int、递增 volatile int、以及使用 Win32 原子整数操作递增 int）的相对性能，以确保 COW_AtomicInt 的结果没有因实现不佳或函数调用开销而不公平地偏离。

## Summary

## 摘要

A few important points about this test harness and these results:

关于此测试框架及这些结果的几点重要说明：

- 1. Caveat lector: Take this for what it is, a first cut at a test harness. Comments and corrections are welcome. I’m showing raw performance numbers here. I haven’t inspected the compiled machine code, and I’ve made no attempt to determine the impact of cache hits/misses and other secondary effects.

- 1. 读者自负（Caveat lector）：请将其视为它本身，即一个测试框架的初步版本。欢迎评论和更正。我在此展示原始性能数字。我没有检查过编译后的机器代码，也没有试图确定缓存命中/未命中及其他次要效应的影响。

- 2. TANSTAAFL. (“There ain’t no such thing as a free lunch.”—Robert A. Heinlein) Even with atomic integer operations, it is incorrect to say “there’s no locking required,” because the atomic integer operations clearly do perform serialization and do incur significant overhead.

- 2. TANSTAAFL。（《没有免费的午餐”——罗伯特·A·海因莱因）即使使用原子整数操作，说“不需要锁定”也是不正确的，因为原子整数操作显然会执行序列化并带来显著开销。

- 3. Tanji. (“There ain’t no justice.”—Larry Niven) The test harness itself is single-threaded. A thread-safe COW implementation incurs overhead even in programs that are not themselves multithreaded. At best, COW could be a true optimization only when the COW code does not need to be made thread-safe at all (even then, see [Murray93] pages 70–72 for more empirical tests that show COW is beneficial only in certain situations). If thread safety is required, COW imposes a significant performance penalty on all users, even users running only single-threaded code.

- 3. Tanji。（《没有公正”——拉里·尼文）测试框架本身是单线程的。即使在并非多线程的程序中，线程安全的 COW 实现也会带来开销。最好的情况下，只有当 COW 代码根本不需要被设计为线程安全时，COW 才可能是真正的优化（即便如此，请参见 [Murray93] 第 70–72 页，了解显示 COW 仅在特定情况下有益的更多实证测试）。如果需要线程安全，COW 会对所有用户（包括仅运行单线程代码的用户）施加显著的性能惩罚。

## Exception Safety Issues and Techniques

## 异常安全问题与技术

It's pretty near impossible to write robust code in modern C++ without knowing about exception safety issues. Period.

在不了解异常安全问题的情况下，几乎不可能编写健壮的现代 C++ 代码。绝无例外。

If you use the C++ standard library, including even just new, you have to be prepared for exceptions. This section builds on the corresponding section of Exceptional C++ and considers new issues and techniques, such as, what's std::uncaught_exception(), and does it help you to write more-robust code? Does exception safety affect a class's design, or can it just be retrofitted as an afterthought? Why use manager objects to encapsulate resource ownership, and why is the "resource acquisition is initialization" idiom so important for writing safe code?

如果你使用 C++ 标准库（哪怕仅仅是 new），就必须做好处理异常的准备。本节基于《Exceptional C++》中对应的章节，探讨新的问题和技术，例如，std::uncaught_exception() 是什么，以及它是否能帮助你编写更健壮的代码？异常安全是否会影响类的设计，或者它只是事后补救的附加想法？为什么要使用管理对象来封装资源所有权，为什么“资源获取即初始化”惯用法对于编写安全代码如此重要？

But first, let's get our feet wet by considering an exception safety lesson that also demonstrates the deeper meaning of key fundamental C++ concepts: What does construction mean, and what is an object's lifetime?

但首先，让我们通过考虑一个异常安全教程来初探门径，该教程也展示了关键基础 C++ 概念的深层含义：构造意味着什么，对象的生存期是什么？

### 第 17 条：构造函数失败，第 1 部分：对象生存期 难度：4

### 第 17 条：构造函数失败，第 1 部分：对象生存期 难度：4

What exactly happens when a constructor emits an exception? What if the exception comes from an attempt to construct a subobject or member object?

当构造函数抛出异常时，究竟会发生什么？如果异常来自构造子对象或成员对象的尝试，又会怎样？

- 1. Consider the following class:

- 1. 考虑以下类：

```
// Example 17-1
//
// class C : private A
{
 B b_;
};
```

In the C constructor, how can you catch an exception thrown from the constructor of a base subobject (such as A) or a member object (such as b_)?

在 C 的构造函数中，如何捕获从基子对象（如 A）或成员对象（如 b_）的构造函数抛出的异常？

- 2. Consider the following code:

- 2. 考虑以下代码：

```
// Example 17-2
//
{
    Parrot p;
}
```

When does the object's lifetime begin? When does it end? Outside the object's lifetime, what is the status of the object? Finally, what would it mean if the constructor threw an exception?

对象的生存期何时开始？何时结束？在对象的生存期之外，对象的状态是什么？最后，如果构造函数抛出异常，意味着什么？

### SOLUTION

### 解答

Function try blocks were added to C++ to slightly enlarge the scope of exceptions that a function can catch. This Item covers

函数 try 块被添加到 C++ 中，以略微扩大函数可以捕获的异常范围。本条目涵盖

- What object construction and construction failure mean in C++; and

- C++ 中对象构造和构造失败的含义；以及

- That function try blocks are useful to translate (not suppress) an exception thrown from a base or member subobject constructor—and that's pretty much it.

- 函数 try 块有助于转换（而非抑制）从基或成员子对象构造函数抛出的异常——基本上就是这些。

For convenience, throughout this Item, member means “nonstatic class data member” unless otherwise noted.

为方便起见，在本条目中，除非另有说明，member 指“非静态类数据成员”。

### Function Try Blocks

### 函数 Try 块

- 1. Consider the following class:

- 1. 考虑以下类：

```
// Example 17-1
//
class C : private A
{
    B b_;
};
```

In the C constructor, how can you catch an exception thrown from the constructor of a base subobject (such as A) or a member object (such as b_)? That's what function try blocks are for:

在 C 的构造函数中，如何捕获从基子对象（如 A）或成员对象（如 b_）的构造函数抛出的异常？这就是函数 try 块的用途：

```
// Example 17-1(a): Constructor function try block
//
C::C()
try
 : A ( /*.* / ) // optional initialization list
 , B_( /*.* / )
 {
 }
 catch( ... )
 {
 // We get here if either A::A() or B::B() throws.
 // If A::A() succeeds and then B::B() throws, the
 // language guarantees that A::~A() will be called
 // to destroy the already-created base subobject
 // before control reaches this catch block.
 }
```

The more interesting question, though, is: Why would you want to do this? That question brings us to the first of two key points in this Item.

不过，更有趣的问题是：你为什么想要这样做？这个问题引出了本条目中的两个关键点中的第一个。

### Object Lifetimes and What a Constructor Exception Means

### 对象生存期及构造函数异常的含义

In a moment, we'll consider the question of whether the above C constructor can, or should, absorb an A or B constructor exception and emit no exception at all. But before we can answer that question correctly, we need to make sure we fully understand object lifetimes' and what it means for a constructor to throw an exception.

稍后，我们将探讨上述 C 构造函数是否可以或应该吸收 A 或 B 构造函数异常且不抛出任何异常。但在正确回答该问题之前，我们需要确保完全理解对象生存期，以及构造函数抛出异常意味着什么。

- 2. Consider the following code:

- 2. 考虑以下代码：

```
// Example 17-2
//
{
 Parrot p;
 }
```

When does the object's lifetime begin? When does it end? Outside the object's lifetime, what is the status of the object? Finally, what would it mean if the constructor threw an exception?

对象的生存期何时开始？何时结束？在对象的生存期之外，对象的状态是什么？最后，如果构造函数抛出异常，意味着什么？

Let's take the questions one at a time:

让我们逐一解答这些问题：

Q: When does an object's lifetime begin?
A: When its constructor completes successfully and returns normally. That is, when control reaches the end of the constructor body or completes an earlier return statement.

Q：对象的生存期何时开始？
A：当其构造函数成功完成并正常返回时。即，当控制流到达构造函数体末尾或完成较早的 return 语句时。

Q: When does an object's lifetime end?

Q：对象的生存期何时结束？

- 1. For simplicity, I'm speaking only of the lifetime of an object of class type that has a constructor.

- 1. 为简单起见，我仅讨论带有构造函数的类类型对象的生存期。





A: 当其析构函数开始时。也就是说，当控制流到达析构函数体开头时。

Q: 对象生命周期结束后，对象的状态是什么？

A: 正如一位著名的软件大师在谈论一段类似代码片段，并拟人地将局部对象称为“他”时所说：

```
```
// Example 17-3
//
{
    Parrot& perch = Parrot();
    }
// <-- the soliloquy takes place here
```
```

> > 他并非在叹息！他已经去世了！这只鹦鹉不再存在！他已经停止存在！他已经过期，去见造物主了！他僵硬了！失去生命，他安息了！要不是你把他钉在栖木上，他早就——在代码块结束之前——就去见菩萨了！他的新陈代谢现在已成历史！他已经离开树枝！他已经蹬腿了，他已经脱离凡胎肉体，拉下帷幕，加入了那看不见的合唱团！这是一只死鹦鹉！
> 
> — M. Python 博士，B.Math，MA.Sc.，Ph.D.（计算机科学）²

开玩笑归开玩笑，这里的重要观点是：对象在生命周期开始前的状态，与生命周期结束后的状态完全相同：根本不存在对象，就此为止。这一观察引出了下一个关键问题：

Q: 从构造函数抛出异常是什么意思？

A: 这意味着构造失败，对象从未存在过，其生命周期从未开始。事实上，报告构造失败——即无法正确构建给定类型的可用对象——的唯一方法就是抛出异常。（是的，现在已过时的一种编程约定曾说过：“如果遇到麻烦，只需将状态标志设置为‘错误’，并让调用者通过 IsOK() 函数检查。”我稍后会对此发表评论。）

顺便说一句，这就是为什么如果构造函数未成功，析构函数永远不会被调用——没有什么可销毁的。它无法死亡，因为它从未活过。请注意，这使得“构造函数抛出了异常的对象”这一短语实际上是一个矛盾修辞法。这样的东西甚至不如一个“死对象”。它从未活过，从未成为对象。它是一个非对象。

我们可以这样总结 C++ 构造函数模型：
- a) 构造函数通过到达其末尾或 return 语句正常返回，并且对象退出，或者
- b) 构造函数通过抛出异常退出，并且对象不仅现在不存在，而且从未作为对象存在过。

没有其他可能性。有了这些信息，我们现在可以更好地解决下一个 Item 的问题：关于吸收异常呢？

### 第 18 条：构造函数失败，第 2 部分：吸收？
难度：7

本条目详细分析构造函数失败，说明 C++ 规则应当如此工作的原因，并展示对构造函数异常规范的影响。

- 1. 在 Item 17 的示例 17-1 中，如果 A 或 B 构造函数抛出异常，C 构造函数是否可以吸收该异常且完全不抛出异常？请证明你的答案，并通过示例解释为什么情况应当如此。

- 2. A 和 B 必须满足的最低要求是什么，才能安全地在 C 的构造函数上放置一个空的 throw 规范？

## 解答

## 我无法保留任何已捕获的异常³

- 1. 在 Item 17 的示例 17-1 中，如果 A 或 B 构造函数抛出异常，C 构造函数是否可以吸收该异常且完全不抛出异常？

如果我们不考虑对象生命周期规则，可能会尝试如下做法：

```
```
// Example 18-1(a): Absorbing exceptions?
//
C::C()
try
{
    A( /*...*/ ) // optional initialization-list
    , b( /*...*/ )
    {
    }
catch( ... )
{
    // ?
}

```

try 块的处理程序将如何退出？请考虑：

- 处理程序不能简单地“return;”，因为这是非法的。
- 如果处理程序只是说“throw;”，它将重新抛出 A::A(C) 或 B::B(C) 原先发出的任何异常。
- 如果处理程序抛出其他异常，该异常将取代基类或成员子对象构造函数原先抛出的异常而被发出。
- 不太明显但 C++ 标准中明确规定的是：如果处理程序不是通过抛出异常退出（无论是重新抛出原始异常还是抛出新异常），并且控制流到达构造函数或析构函数 catch 块的末尾，那么原始异常将被自动重新抛出，就好像处理程序的最后一条语句是 throw 一样。

想想这意味着什么：构造函数或析构函数的函数 try 块的处理程序代码必须通过发出某个异常来结束。没有其他方式。只要你不试图违反异常规范，语言并不在意发出的是什么异常——可以是原始异常，也可以是其他翻译后的异常——但必须有一个异常！不可能阻止基类或成员子对象构造函数抛出的任何异常导致某个异常泄漏到其包含构造函数之外。

简而言之，这意味着：

> 在 C++ 中，如果任何基类或成员子对象的构造失败，整个对象的构造必须失败。

构造函数不可能在其某个基类或成员子对象的构造函数抛出异常后恢复并做出任何合理的处理。它甚至无法将其自身对象置于编译器可识别的“构造失败”状态。它的对象未被构造；无论处理程序试图做出多少“弗兰肯斯坦式”的努力来给这个非对象注入生命，它永远不会被构造。而语言已经自动完成了所有可以完成的销毁工作；这包括所有基类和成员子对象。

如果你的类确实可以拥有一个合理的“部分构造失败”状态——也就是说，它确实有一些并非严格要求的“可选”成员，对象可以在没有它们的情况下勉强运行，功能可能会降低——那么请使用 Pimpl 惯用法（在 *Exceptional C++* [Sutter00] 的条目 27–30 中有描述）来将对象可能出错的部分隔离开来。出于类似理由，请参阅 *Exceptional C++* 条目 31–34，了解关于继承滥用的内容。顺便说一句，这个“对象的可选部分”的想法是另一个绝佳理由，即尽可能使用委托而非继承。基类子对象永远不能变为可选，因为你无法将基类子对象放入 Pimpl 中。⁴

在过去，我有时与异常有着爱恨交织的关系。尽管如此，我始终不得不承认，异常是发出构造函数失败信号的正确方式，因为构造函数无法通过返回代码报告错误（大多数运算符亦然）。我发现，“如果构造函数遇到错误，设置一个状态位，并让用户调用 IsOK() 来查看构造是否实际成功”的方法已经过时、危险、乏味，并且绝不比抛出异常更好。其孪生兄弟——两阶段构造方法——也是如此。我不是唯一认为这些方法令人反感的人。如需由 Stroustrup 本人对这些过时风格的彻底驳斥，包括“垃圾”和“这种风格是前异常 C++ 的遗物”等精彩语录，请参见 [Stroustrup00] 的第 E.3.5 节。

## 迈向道德的一步

顺便说一句，这也意味着构造函数函数 try 块唯一（重复一遍：唯一）可能的用途是翻译来自基类或成员子对象抛出的异常。这是道德准则 #1。道德准则 #2 说析构函数函数 try 块完全无用——

> ——“等等！”我听到房间中间有人打断道。“我不同意道德准则 #1。我能想到构造函数函数 try 块的另一个可能用途——释放在初始化列表或构造函数体中分配的资源！”抱歉，不行。请记住，一旦进入构造函数 try 块的处理程序，构造函数体中的任何局部变量也已经超出作用域，而且可以保证不再存在任何基类子对象或成员对象，就此为止。你甚至无法引用它们的名称。要么你对象的部分从未被构造，要么那些已被构造的部分已经被销毁。因此，你无法清理任何依赖于引用类的基类或成员的东西（而且，那不正是基类和成员析构函数的职责吗，对吧？）。

3. 这是一个双关语，可以唱滚石乐队 "Satisfaction" 的副歌，也可以唱粉红·弗洛伊德 "Another Brick in the Wall, Part N." 的开头几小节。

4. 汇聚有时很有趣。很久以前我开始推广 Pimpl 惯用法并抨击不必要的继承之后，我不断遇到新问题，这些问题通过使用 Pimpl 或移除不必要的继承得到了解决，尤其是为了改进异常安全性。我想这不应该令人惊讶，因为这又是那个耦合问题。更高的耦合意味着相关组件更大的失败风险。对此评论，Bobby Schmidt 在私人信函中回应道：“也许这就是从中汲取的核心教训——我们实际上只是重新发现并放大了那个古老的最小耦合-最大内聚公理。”





## 旁白：C++ 为什么要这样做？

为了理解 C++ 这样做的好处，让我们暂时搁置这一限制，想象 C++ 确实允许你在构造函数 try 块的处理程序中提及成员名称。然后想象以下情况，并尝试决定：处理程序应该删除 t_ 还是 z_？（同样，暂时忽略在真正的 C++ 中，它甚至无法引用 t_ 或 z_。）

```
// Example 18-1(b): Very Buggy Class
//
class X : Y
{
    T* t_;
    Z* z_;
public:
    X()
    try
    : Y(1)
    , t_( new T( static_cast<Y*>(this) ) )
    , z_( new Z( static_cast<Y*>(this), t_ ) )
    {
    /*...*/
    }
    catch(...) // Y::Y() or T::T() or Z::Z()
    { // or X::X()'s body has thrown
    // Q: should I delete t_ or z_?
    // (Note: NOT legal C++!)
    }
};
```

第一个问题是，我们不可能知道 t_ 或 z_ 是否曾经被分配。因此删除其中任何一个可能都不安全。

第二，即使我们知道已经到达了其中一个分配，我们可能也无法销毁 *t_ 或 *z_，因为它们引用的 Y（以及可能的 T）不再存在，并且它们可能试图使用该 Y（以及可能的 T）。顺便说一句，这意味着不仅我们无法销毁 *t_ 或 *z_，而且它们永远无法被任何人销毁。

如果这还没让你清醒过来，那它应该能做到。我见过有人编写与上述类似精神的代码，从未想象过他们正在创建的对象，如果发生错误的事情，可能永远无法被销毁！好消息是，有一种简单的方法可以避免这个问题。如果 T* 成员改为由 auto_ptr 或类似的管理器对象持有，这些困难在很大程度上就会消失。（有关 auto_ptr 成员的危险及如何避免的更多信息，请参阅条款 30 和 31。）

最后，如果 Y::~Y() 可以抛出异常，那么就不可能可靠地在任何时候创建 X 对象！如果你还没有被清醒过来，这肯定能做到。如果 Y::~Y() 可以抛出异常，即使编写 "X x;" 也充满危险。这加强了这样一条格言：在任何情况下，析构函数都绝不能允许抛出异常，编写一个可能抛出异常的析构函数简直就是错误。销毁和抛出异常不兼容。

好了，关于这个就说到这里。前面的旁白讨论只是为了更好地理解为什么规则应该是现在这个样子。在真正的 C++ 中，你根本无法在处理程序中引用 `this` 或 `z_`。到目前为止我一直避免引用标准条文，这里给你一剂，来自 C++ 标准 [C++98]，第 15.3 条，第 10 段：“在构造函数或析构函数的函数 try 块的处理程序中引用对象的任何非静态成员或基类，将导致未定义行为。”

## 关于函数 try 块的格言

因此，现状可以总结如下：

> 格言 #1：构造函数函数 try 块处理程序仅适用于翻译从基类或成员子对象构造函数抛出的异常（并且可能为了响应此类失败而进行相关日志记录或其他副作用）。它们对于任何其他目的都没有用处。

> 格言 #2：析构函数函数 try 块几乎没有或没有实际用途，因为析构函数绝不应该抛出异常。5 因此，析构函数函数 try 块永远不应该检测到任何无法用普通 try 块检测到的东西。即使有东西需要检测，因为有恶意代码（即其析构函数可能抛出异常的成员子对象），处理程序也无法用于处理它，因为它无法抑制异常。它最多只能记录一些东西，或者以其他方式抱怨。

> 格言 #3：所有其他函数 try 块都没有实际用途。普通函数 try 块无法捕获函数内部普通 try 块同样能够捕获的任何内容。

## 关于安全编码的格言

> 格言 #4：始终在构造函数体中执行非托管资源获取，永远不要在初始化列表中执行。换句话说，要么使用“资源获取即初始化”（从而完全避免非托管资源），要么在构造函数体中执行资源获取。6

例如，基于示例 18-1(b)，假设 T 是 char，t_ 是一个普通的 char*，在初始化列表中使用 new[] 分配。那么在处理程序或任何其他地方都无法 delete[] 它。修复方法要么是包装动态分配的内存资源（例如，将 char* 改为 string），要么在构造函数体中 new[] 它，在那里可以使用局部 try 块或其他方式安全地清理它。

- 5. 甚至不适用于日志记录或其他副作用，因为不应该有来自基类或成员子对象析构函数的异常。因此，你在析构函数函数 try 块中能捕获的任何东西，都可以同样好地使用析构函数体内的普通 try 块来捕获。
- 6. 参见 [Stroustrup94] 第 16.5 节和 [Stroustrup00] 第 14.4 节。

格言 #5：始终在构造函数或析构函数体内的局部 try 块处理程序中清理非托管资源获取，永远不要在构造函数或析构函数函数 try 块处理程序中清理。

格言 #6：如果构造函数有异常规范，该异常规范必须允许基类和成员子对象可能抛出的所有可能异常的并集。正如福尔摩斯可能会补充的那样，“它真的必须，你知道。”（确实，隐式生成的构造函数就是这样声明的；参见 [GotW] #69。）

格言 #7：使用 Pimpl 惯用法来持有类内部的“可选部分”。如果成员对象的构造函数可以抛出异常，但你可以没有该成员，则按指针持有它，并使用指针的空性来记住你是否已经得到了一个，如常。使用 Pimpl 惯用法来分组这些“可选”成员，这样你只需分配一次。

最后，还有一条与其他格言重叠但值得单独重述的格言。

格言 #8：优先使用“资源获取即初始化”来管理资源。真的，真的，真的。它会为你节省比你可能想象的更多的头痛，包括难以发现的头痛，类似于我们已经解剖过的一些。

## 事情就是这样

从合法性，我们现在转向道德：

**请证明你的答案，并通过示例解释为什么事情应该是这样。**

一旦你思考 C++ 对象生命周期模型和哲学的含义，语言的运作方式就完全正确且易于辩护。

构造函数异常必须被传播。没有其他方法来表明构造函数失败了。有两个案例浮现在脑海中：

```
// Example 18-1(c): Auto object
//
{
    X x;
    g( x ); // do something else
}
```

如果 X 的构造失败——无论是由于 X 自身的构造函数体代码，还是由于某个 X 基子对象或成员对象构造失败——控制流不得不继续在这个代码块的作用域内。毕竟，没有 x 对象！控制流不继续的唯一方法是抛出异常。因此，自动对象的构造失败必须导致某种异常，无论是导致基类或成员子对象构造失败的同一个异常，还是从 X 构造函数函数 try 块中发出的某个翻译异常。

同样：

```
// Example 18-1(d): Array of objects
//
{
 X ax[10];
} // ...
```

假设第五个 X 对象构造失败——无论是由于 X 自身的构造函数体失败，还是由于某个 X 基类或成员子对象构造失败。那么控制流不得不继续在这个代码块的作用域内。毕竟，如果你尝试继续，你会得到一个“空洞数组”——一个并非所有对象都真正存在的数组。（即使那可能也比让事情处于一种神圣的混乱状态要好，但我跑题了。）

## 最后一句话：防失败构造函数？

- 2. A 和 B 必须满足什么最低要求，才能安全地在 C 的构造函数上放置空 throw 规范？

考虑：如果某个基类或成员构造函数可能抛出异常，是否可以为类（如条款 17 示例 17-1 中的 C）的构造函数编写和强制执行空 throw 规范？答案是否定的；你可以编写“我不会抛出任何东西”的空 throw 规范，但这将是一个谎言，因为没有办法强制执行它。要为任何函数强制执行“不抛出任何东西”的保证，我们必须能够吸收来自底层代码的任何可能异常，以避免意外尝试将它们发送给我们自己的调用者。如果你真的想编写一个承诺不抛出异常的构造函数，你可以绕过可能抛出异常的成员子对象（例如，如果你可以按指针或 Pimpl 持有它们，因为它们确实是可选的），但你无法绕过可能抛出异常的基类子对象——这是避免不必要的继承的又一个原因，而不必要的继承总是意味着多余的耦合。

要使构造函数具有空 throw 规范，所有基类和成员子对象都必须已知永远不会抛出异常，无论它们是否有声明此的 throw 规范。构造函数上的空 throw 规范向世界宣告构造不可能失败。如果出于任何原因它确实可能失败，那么空 throw 规范就是不合适的。

如果你在构造函数上编写了空 throw 规范，而某个基类或成员子对象构造函数确实抛出了异常，会发生什么？简短的回答：“直接进入 terminate()。” 直接进入 terminate()。不要经过 try，不要收取 $200。” 稍长一点的回答：unexpected() 函数会被调用，它有两种选择——抛出或重新抛出异常规范允许的异常。



(impossible, because it's empty and won't allow anything) or to call terminate(). terminate(), in turn, immediately aborts the program.8 In automobile terms: screech, crunch.

## 摘要

A C++ object's lifetime begins only after its constructor completes successfully. Therefore, throwing an exception from a constructor always means (and is the only way of reporting) that construction failed. There is no way to recover from failed construction of a base or member subobject, so if construction of any base or member subobject fails, the whole object's construction must fail.

Avoid function try blocks, not because they're evil but because they offer few or no benefits over plain try blocks—and when you're hiring, you'll find that more people understand the latter than the former. This follows the principles of picking the simplest solution that's effective, and of writing for clarity first. Constructor function try blocks are useful only to translate exceptions emitted from base or member constructors. All other function try blocks are rarely if ever useful at all.

Finally, as pointed out repeatedly in *Exceptional C++* Items 8 to 19, use owning objects and "resource acquisition is initialization" to manage resources, and you'll usually avoid having to write try and catch at all in your code, never mind in function try blocks.

### 第 19 条：未捕获异常 难度：6

> What is the standard function uncaught_exception(), and when should it be used? The answer given here isn't one that most people expect.

- 1. What does std::uncaught_exception() do?

- 2. Consider the following code:

```
T::~T()
{
    if ( std::uncaught_exception() )
    {
        // ... code that could throw ...
    }
    else
    {
        // ... code that won't throw ...
    }
}
```

8. You can use set_unexpected() and set_terminate() to get your own handlers invoked, which gives you a chance to do a bit of extra logging or cleanup, but they'll end up doing much the same things.

Is this a good technique? Present arguments for and against.

- 3. Is there any other good use for uncaught_exception()? Discuss and draw conclusions.

## 解答

### 回顾 uncaught_exception()

- 1. What does std::uncaught_exception() do?

The standard std::uncaught_exception() function provides a way of knowing whether there is an exception currently active. An important thing to note is that this is not the same thing as knowing whether it is safe to throw an exception. To quote directly from the standard (15.5.3/1):

> The function bool uncaught_exception() returns true after completing evaluation of the object to be thrown until completing the initialization of the exception-declaration in the matching handler. This includes stack unwinding. If the exception is rethrown, uncaught_exception() returns true from the point of rethrow until the rethrown exception is caught again.

As it turns out, this specification is deceptively close to being useful.

### 背景：抛出异常的析构函数的问题

If a destructor throws an exception, Bad Things can happen. Specifically, consider code like the following:

```
// Example 19-1: The problem
// class X {
// public:
//   ~X() { throw 1; }
// };

void f() {
  X x;
  throw 2;
} // calls X::~X (which throws), then calls terminate()
```

If a destructor throws an exception while another exception is already active (that is, during stack unwinding), the program is terminated. This is usually not a good thing.

For more information, see also *Exceptional C++* [Sutter00] Item 16, which discusses “Destructors That Throw and Why They’re Evil.”

### 错误的解决方案

“Aha,” many people, including many experts, have said, “let’s use uncaught_exception() to figure out whether we can throw!” And that’s where the code in Question 2 comes from. It’s an attempt to solve the illustrated problem:

- 2. Consider the following code:

```
// Example 19-2: The wrong solution
//
T::~T()
{
    if( std::uncaught_exception() )
    {
        // ... code that could throw ...
    }
    else
    {
        // ... code that won't throw ...
    }
}
```

Is this a good technique? Present arguments for and against.

In short: No, this is not a good technique, even though it attempts to solve a problem. There are technical grounds why this technique shouldn’t be used. But I’m more interested in arguing against this idiom on moral grounds.

The idea behind the idiom in Example 19-2 is simple: We’ll use the path that could throw as long as it’s safe to throw. This philosophy is wrong on two counts. First, this code doesn’t do that. Second (and more important, in my opinion), the philosophy itself is in error. Let’s investigate these two points separately.

### 为什么错误的解决方案站不住脚

The first problem is that the idiom in Example 19-2 won’t actually work as intended in some situations. That’s because it can end up using the path that doesn’t throw even when it would be safe to throw.

```
// Example 19-2(a): Why the wrong solution is wrong
//
U::~U()
{
    try
    {
        T t;
        // do work
    }
    catch( ... )
    {
        // clean up
    }
}
```

If a U object is destroyed because of stack unwinding during exception propagation, T::~T() will fail to use the "code that could throw" path even though it safely could. T::~T() doesn't know that in this case it's already protected by a catch(...) block external to itself, up in U::~U().

Note that none of this is materially different from the following:

```
// Example 19-3: Variant, another wrong solution
//
Transaction::~Transaction()
{
    if( uncaught_exception() )
    {
        RollBack();
    }
    else
    {
        // ...
    }
}
```

Again, note that this doesn't do the right thing if a transaction is attempted in a destructor that might be called during stack unwinding:

```
// Example 19-3(a): Why the variant wrong solution
// is still wrong
U::~U()
{
    try
    {
        Transaction t( /*...*/ );
        // do work
    }
    catch( ... ) {
        // clean up
    }
}
```

So Example 19-2 doesn't work the way it's intended to work. That's fine, but it's not the main issue.

### 为什么错误的解决方案在道德上是错误的

The second and more fundamental problem with this solution is not technical, but moral. It is poor design to give T::~T() two different "modes" of operation for its error reporting semantics. The reason is that it is always poor design to allow an operation to report the same error in two different ways. Making the interface not merely modal, but modal in a way that the calling code can't easily control or account for, has two major failings. It complicates the interface and the semantics. And it makes the caller's life harder because the caller must be able to handle both flavors of error reporting—and this when far too many programmers don't check errors well in the first place.

Sometimes, when I'm driving my car, I find myself behind another driver who's partly in one lane and partly in the next. After several seconds have passed and the driver is still (from my point of view) behaving erratically, I feel the urge to roll down the window and call out, in a loud, but kind, thoughtful, and caring voice: "C'mon, buddy! Pick a lane! Any lane!" As long as the other driver continues to straddle the line, I have to be ready to handle the possibility of his moving into either lane at any time. This is not only annoying, but it slows down my own progress.

Sometimes, when we're writing code, we find ourselves using another programmer's class or function that has a schizophrenic interface, such as indecisively trying to report the same failure in more than one way, instead of just picking one set of semantics and running with those semantics consistently. We should all feel the urge to walk over to the offender's office or cube and help this poor unenlightened person to make a decision that would simplify life for us and other users.

### 正确的解决方案

The right answer to the Example 19-1 problem is much simpler:

```
// Example 19-4: The right solution
//
T::~T() /* throw() */
{
    // ... code that won't throw ...
}
```

Example 19-4 demonstrates how to make a design decision instead of waffling.

Note that the throw() throws-nothing exception specification is only a comment. That's the style I've chosen to follow, in part because it turns out that exception specifications confer a lot less benefit than they're worth. Whether or not you decide to actually write the specification is a matter of taste. The important thing is that this function won't emit an exception. For a discussion about the possibility of exceptions thrown by destructors of members of T, turn to Item 18.




如果需要，T 可以提供一个“预析构”函数（例如 `T::Close()`），它可以抛出异常，并执行 T 对象及其拥有的任何资源的所有关闭操作。这样一来，调用代码可以在想要检测硬错误时调用 `T::Close()`，而 `T::~T()` 可以通过 `T::Close()` 加上 try/catch 块来实现：

```cpp
// Example 19-5: Alternative right solution
//
T::Close()
{
    // ... code that could throw ...
}

T::~T() /* throw() */
{
    try
    {
        Close();
    }
    catch( ... ) { }
}
```

这很好地遵循了“一个函数，一个职责”的原则。原始代码的问题在于，同一个函数既负责销毁对象，又负责最终清理/报告。

另请参见第 17 条和第 18 条，了解为什么这个 try 块位于析构函数体内，而不应该是析构函数函数 try 块。

> **准则**
> 
> 永远不要允许异常从析构函数中抛出。编写析构函数时，就好像它们带有异常规范 `throw()` 一样（异常规范是否实际出现在代码中是个人品味问题）。

> **准则**
> 
> 如果析构函数调用的函数可能抛出异常，请始终将调用包装在 try/catch 块中，以防止异常逃逸。

- 3. `uncaught_exception()` 还有其他良好用途吗？讨论并得出结论。

不幸的是，我不知道 `uncaught_exception()` 有任何良好且安全的用途。我的建议：不要使用它。

### 第 20 条：非托管指针问题，第 1 部分：参数求值

难度：6

《Exceptional C++》和本书的读者都知道，异常安全绝非易事。本条指出了一个最近才被发现的异常安全问题，并展示了如何在你自己的代码中最好地避免它。

- 1. 在下面的每条语句中，你能说出函数 f、g、h 以及表达式 expr1 和 expr2 的求值顺序吗？假设 expr1 和 expr2 不包含更多函数调用。

```cpp
// Example 20-1(a)
f( expr1, expr2 );
```

```cpp
// Example 20-1(b)
f( g( expr1 ), h( expr2 ) );
```

- 2. 在你翻阅公司代码档案中那些尘封角落的过程中，你发现了以下代码片段：

```cpp
// Example 20-2
//
// In some header file:
void f( T1*, T2* );
// In some implementation file:
f( new T1, new T2 );
```

这段代码有潜在的异常安全问题吗？请解释。

## 解答

## 回顾：求值顺序与混乱

- 1. 在下面的每条语句中，你能说出函数 f、g、h 以及表达式 expr1 和 expr2 的求值顺序吗？假设 expr1 和 expr2 不包含更多函数调用。

忽略线程（C++ 标准未提及线程），第一个问题的答案取决于以下基本规则：

- 1. 函数的所有参数必须在函数被调用前完全求值。这包括用作函数参数的表达式的所有副作用完成。

- 2. 一旦函数开始执行，在被调用函数执行完成之前，调用函数中的任何表达式都不会开始或继续求值。函数执行永远不会相互交错。

- 3. 用作函数参数的表达式通常可以按任何顺序求值，包括交错求值，除非受其他规则的限制。

根据这些规则，让我们看看在开头的示例中会发生什么：

```cpp
// Example 20-1(a)
//
f( expr1, expr2 );
```

在示例 20-1(a) 中，我们只能说 expr1 和 expr2 必须在 f() 被调用前求值。

仅此而已。编译器可以选择在 expr2 之前、之后，或与 expr2 的求值交错地进行 expr1 的求值。有足够多的人对此感到惊讶，以至于它在新闻组中成为常见问题，但这只是 C 和 C++ 关于序列点规则的直接结果。

```cpp
// Example 20-1(b)
//
f( g( expr1 ), h( expr2 ) );
```

在示例 20-1(b) 中，函数和表达式可以按任何顺序求值，只要遵守以下规则：

- expr1 必须在 g() 被调用前求值。

- expr2 必须在 h() 被调用前求值。

- g() 和 h() 都必须在 f() 被调用前完成。

- expr1 和 expr2 的求值可以相互交错，但任何内容都不能与函数调用交错。例如，从 g() 开始直到结束，expr2 的求值的任何部分都不能发生，h() 的执行也不能发生。

仅此而已。例如，这意味着以下任何一种或多种情况都是可能的：

- g() 或 h() 可以先被调用。

- expr1 的求值可以开始，然后被 h() 的调用中断，然后完成。（expr2 和 g() 也是如此。）

## 函数调用的一些异常安全问题

- 2. 在你翻阅公司代码档案中那些尘封角落的过程中，你发现了以下代码片段：

```cpp
// Example 20-2
//
// In some header file:
void f( T1*, T2* );
// In some implementation file:
f( new T1, new T2 );
```

这段代码有潜在的异常安全问题吗？请解释。

是的，存在几个潜在的异常安全问题。

简单回顾：像 `new T1` 这样的表达式，简单来说叫做 new-expression。请回顾，new-expression 实际上会（为简单起见，忽略原地形式和数组形式，因为它们在这里不太相关）：

- 分配内存；

- 在该内存中构造一个新对象；以及

- 如果构造因为异常而失败，则释放已分配的内存。

因此，每个 new-expression 本质上是一系列两个函数调用：一次对 `operator new()` 的调用（可以是全局的，也可以是由正在创建的对象类型提供的），然后是对构造函数的调用。

对于示例 20-2，考虑如果编译器决定按以下方式生成代码会发生什么：

- 1：为 T1 分配内存

- 2：构造 T1

- 3：为 T2 分配内存

- 4：构造 T2

- 5：调用 f()

问题在于：如果步骤 3 或步骤 4 因为异常而失败，C++ 标准不要求销毁 T1 对象并释放其内存。这是一个经典的内存泄漏，显然不是一件好事。

另一种可能的事件序列如下：

- 1：为 T1 分配内存

- 2：为 T2 分配内存

- 3：构造 T1

- 4：构造 T2

- 5：调用 f()

这个序列不止一个，而是有两个效果不同的异常安全问题：

- a) 如果步骤 3 因为异常而失败，那么为 T1 对象分配的内存会自动释放（步骤 1 被撤销），但标准不要求释放为 T2 对象分配的内存。内存泄漏了。

- b) 如果步骤 4 因为异常而失败，那么 T1 对象已被分配并完全构造，但标准不要求销毁它并释放其内存。T1 对象泄漏了。

“嗯，”你可能会想，“那么这个异常安全漏洞为什么会存在呢？标准为什么不直接要求编译器在清理方面做正确的事情来防止这个问题呢？”

出于效率方面对 C 精神的遵循，C++ 标准允许编译器在表达式求值顺序上有一定的灵活性，因为这使得编译器能够执行否则可能无法进行的优化。为了允许这一点，表达式求值规则被指定为非异常安全的方式，因此如果你想编写异常安全的代码，你需要知道这些情况并避免它们。幸运的是，你可以做到这一点并防止这个问题。也许像 `auto_ptr` 这样的托管指针能有所帮助？我们将在第 21 条中看到答案。

### 第 21 条：非托管指针问题，第 2 部分：auto_ptr 怎么样？

难度：8

使用 `auto_ptr` 是否有助于解决第 20 条中的问题？

- 1. 当你继续翻阅档案时，你看到有人肯定不喜欢第 20 条的示例 20-2，因为相关文件的后续版本被更改如下：

```cpp
// Example 21-1
//
// In some header file:
void f( auto_ptr<T1>, auto_ptr<T2> );
//
// In some implementation file:
f( auto_ptr<T1>( new T1 ), auto_ptr<T2>( new T2 ) );
```

与第 20 条的示例 20-2 相比，这个版本提供了哪些改进（如果有的话）？是否仍然存在异常安全问题？请解释。

- 2. 演示如何编写一个 `auto_ptr_new` 设施，它解决了问题 1 中的安全问题，并可以按以下方式调用：


```
// Example 21-2
//
// In some header file:
void f( auto_ptr<T1>, auto_ptr<T2> );
// In some implementation file:
f( auto_ptr<T1>(new T1()), auto_ptr<T2>() );
```

## 解决方案

- 1. 当你继续翻阅档案时，你会发现有人一定不喜欢第20条的示例20-2，因为相关文件的后续版本被更改如下：

```
// Example 21-1
//
// In some header file:
void f( auto_ptr<T1>, auto_ptr<T2> );
// In some implementation file:
f( auto_ptr<T1>( new T1 ), auto_ptr<T2>( new T2 ) );
```

与第20条的示例20-2相比，这个版本提供了哪些改进（如果有的话）？是否仍存在异常安全问题？请解释。

这段代码试图用auto_ptr来“解决”问题。许多人认为像auto_ptr这样的智能指针是异常安全的万能药，是一种试金石或护身符，仅仅在附近存在就能帮助抵御编译器的消化不良。

并非如此。没有任何改变。示例21-1仍然不是异常安全的，原因与之前完全相同。

具体来说，问题在于资源只有在真正进入管理型auto_ptr时才是安全的，但之前已经指出的同样问题仍可能在任何auto_ptr构造函数被调用之前发生。这是因为之前提到的两种有问题的执行顺序仍然可能发生，只不过现在auto_ptr构造函数被附加在f()调用之前。举个例子：

- 1. 为T1分配内存
- 2. 构造T1
- 3. 为T2分配内存
- 4. 构造T2
- 5. 构造auto_ptr<T1>
- 6. 构造auto_ptr<T2>
- 7. 调用f()

9. 双关语，故意如此。

在上述情况中，如果步骤3或步骤4抛出异常，同样的问题仍然存在。同样：

- 1. 为T1分配内存
- 2. 为T2分配内存
- 3. 构造T1
- 4. 构造T2
- 5. 构造auto_ptr<T1>
- 6. 构造auto_ptr<T2>
- 7. 调用f()

同样，如果步骤3或步骤4抛出异常，同样的问题仍然存在。

不过，幸运的是，这并非auto_ptr的问题；只是auto_ptr的使用方式错误而已。稍后，我们将看到几种更好的使用方法。

## 旁注：一种非解决方案

请注意，以下不是一种解决方案：

```
// In some header file:
void f( auto_ptr<T1> = auto_ptr<T1>( new T1 ),
        auto_ptr<T2> = auto_ptr<T2>( new T2 ) );
```

```
// In some implementation file:
f();
```

为什么这段代码不是一种解决方案？因为在表达式求值方面，它与示例21-1完全相同。默认参数被认为是在函数调用表达式中创建的，尽管它们写在完全不同的地方（在函数声明中）。

## 一种有限的解决方案

- 2. 演示如何编写一个auto_ptr_new工具，以解决问题1中的安全问题，并可以如下调用：

```
// Example 21-2
//
// In some header file:
void f( auto_ptr<T1>, auto_ptr<T2> );
```

```
// In some implementation file:
f( auto_ptr_new<T1>( ), auto_ptr_new<T2>( ) );
```

最简单的解决方案是提供如下函数模板：

```
// Example 21-2(a): Partial solution
//
template<typename T>
auto_ptr<T> auto_ptr_new()
{
    return auto_ptr<T>( new T );
}
```

这解决了异常安全问题。没有任何生成的代码序列会导致资源泄漏，因为现在我们只有两个函数，并且我们知道一个必须在另一个完全执行之后才能执行。考虑以下求值顺序：

- 1. 调用auto_ptr_new<T1>()
- 2. 调用auto_ptr_new<T2>()

如果步骤1抛出异常，则没有泄漏，因为auto_ptr_new()模板本身是强异常安全的。

如果步骤2抛出异常，那么步骤1创建的临时auto_ptr<T1>是否保证会被清理？是的，会的。有人可能会问：这难道不与第20条示例20-2中相应情况创建的new T1对象几乎一样吗，那个对象没有被正确清理？不，这次不太一样，因为这里的auto_ptr<T1>实际上是一个临时对象，而临时对象的清理在标准中有正确规定。根据标准，在12.2/3中：

> 临时对象在求值包含其创建点（词法上）的完整表达式的最后一步被销毁。即使该求值以抛出异常结束，这也是成立的。

但是示例21-2(a)是一种有限的解决方案：它仅适用于默认构造函数，如果给定类型T没有默认构造函数，或者你不想使用它，则会失效。仍然需要一种更通用的解决方案。

## 推广auto_ptr_new()解决方案

正如Dave Abrahams所指出的，我们可以通过提供一组重载函数模板来扩展该解决方案，以支持非默认构造函数：

```
// Example 21-2(b): Improved solution
//
template<typename T>
auto_ptr<T> auto_ptr_new()
{
    return auto_ptr<T>( new T );
}

template<typename T, typename Arg1>
auto_ptr<T> auto_ptr_new( const Arg1& arg1 )
{
    return auto_ptr<T>( new T( arg1 ) );
}

template<typename T, typename Arg1, typename Arg2>
auto_ptr<T> auto_ptr_new( const Arg1& arg1,
                          const Arg2& arg2 )
{
    return auto_ptr<T>( new T( arg1, arg2 ) );
}

// etc.
```

现在auto_ptr_new()完全且自然地支持非默认构造。

## 更好的解决方案

虽然auto_ptr_new()不错，但有没有办法在不编写此类辅助函数的情况下避免所有异常安全问题？我们能否通过更好的编码规范来避免这些问题？可以，下面是一种可能的标准，它将消除该问题：永远不要在同一表达式中分配资源（例如，通过new）以及任何其他可能抛出异常的代码。即使通过new分配的资源将在同一表达式中立即被管理（例如，传递给auto_ptr构造函数），此规则也适用。

在示例21-1的代码中，满足此准则的方法是将其中一个临时auto_ptr移动到单独的命名变量中：

```
// Example 21-1(a): A solution
//
// In some header file:
void f( auto_ptr<T1>, auto_ptr<T2> );

// In some implementation file:

auto_ptr<T1> t1( new T1 );
f( t1, auto_ptr<T2>( new T2 ) );
```

这满足准则#1，因为，尽管我们仍在分配资源，但它不会因为异常而泄漏，因为它不是与任何其他可能抛出异常的代码在同一表达式中创建的。10

下面是另一种可能的编码标准，它更简单、更容易做对（在代码审查中也更容易发现问题）：在其自己的代码语句中执行每个显式资源分配（例如，new），该语句立即将通过new分配的资源交给管理器对象（例如，auto_ptr）。

10. 我故意稍微模糊一下，但仅限于此，因为虽然f()的函数体包含在表达式求值中，但我们不关心它是否抛出异常。

在示例21-1中，满足第二种替代准则的方法是将两个临时auto_ptr都移动到单独的命名变量中：

```
// Example 21-1(b): A simpler solution
//
// In some header file:
void f( auto_ptr<T1>, auto_ptr<T2> );
// In some implementation file:
{
    auto_ptr<T1> t1( new T1 );
    auto_ptr<T2> t2( new T2 );
    f( t1, t2 );
}
```

这满足准则#2，并且做对所需的思考少得多。每个新资源都在其自己的表达式中创建，并立即交给管理对象。

## 总结

我的建议是：

> **准则**
> 在其自己的代码语句中执行每个显式资源分配（例如，new），该语句立即将通过new分配的资源交给管理器对象（例如，auto_ptr）。

该准则易于理解和记忆，它巧妙地避免了原始问题中的所有异常安全问题，并且通过强制使用管理器对象，也有助于避免许多其他异常安全问题。该准则是纳入团队编码规范的一个很好的候选。

## 致谢

本条目源于comp.lang.c++.moderated上的一个讨论线程。该解决方案借鉴了James Kanze、Steve Clamage和Dave Abrahams在该线程及其他线程以及私人通信中提出的观察。





### 条目 22：异常安全类设计，第 1 部分：复制赋值

### 难度：7

是否可以使任何 C++ 类都强异常安全，例如，针对其复制赋值运算符？如果可以，如何实现？涉及哪些问题和后果？为了说明，本条目将解释并随后解决卡吉尔 Widget 示例。

- 1. 异常安全的三个常见级别是什么？简要解释每个级别及其重要性。

- 2. 强异常安全复制赋值的标准形式是什么？

- 3. 考虑以下类：

```cpp
// Example 22-1: The Cargill Widget Example

class Widget
{
public:
    Widget& operator=( const Widget& ); // ???
    // ...
private:
    T1 t1_;
    T2 t2_;
};
```

假设任何 T1 或 T2 操作都可能抛出异常。在不更改类结构的情况下，是否可以编写强异常安全的 `Widget::operator=( const Widget& )`？为什么或为什么不？得出结论。

- 4. 描述并演示一种适用于任何类的简单转换，以使该类的（近乎）强异常安全复制赋值成为可能且容易。我们在其他上下文中以前在哪里见过这种转换技术？

## 解决方案

本条目回答以下问题：

- - 任何任意类都可以变得异常安全吗——也就是说，不修改其结构？

- - 如果不行（也就是说，如果异常安全确实影响类的设计），是否有任何简单的更改始终有效，让我们能够使任何任意类变得异常安全？

- - 我们选择表达类之间关系的方式是否有异常安全后果？具体来说，是选择使用继承还是使用委托来表达关系是否重要？

## 回顾：异常安全标准形式

- 1. 异常安全的三个常见级别是什么？简要解释每个级别及其重要性。

标准的 Abrahams 保证如下。

- 基本保证：如果抛出异常，不会泄漏资源，对象保持在可析构和可用，但不一定可预测的状态。这是最弱的可用异常安全级别，适用于调用代码能够应对已对对象状态进行更改的失败操作的情况。

- 强保证：如果抛出异常，程序状态保持不变。此级别始终意味着提交或回滚语义，包括如果操作失败，容器中的引用或迭代器不会失效。

此外，某些函数必须提供更严格的保证，以使上述异常安全级别成为可能：

- 不抛异常保证：该函数在任何情况下都不会抛出异常。事实证明，除非某些函数保证不抛出异常（例如，析构函数、释放函数），否则有时不可能实现强保证甚至基本保证。如下文所示，标准 auto_ptr 的一个重要特性是没有任何 auto_ptr 操作会抛出异常。

- 2. 强异常安全复制赋值的标准形式是什么？

复制赋值的标准形式包含两个步骤。首先，提供一个不抛异常的 Swap() 函数，用于交换两个对象的内部状态：

```cpp
void T::Swap( T& other ) /* throw() */
{
    // ...Swap the guts of *this and other...
}
```

其次，使用“先创建临时对象再交换”惯用法实现 operator=()：

```cpp
T& T::operator=( const T& other )
{
    T temp( other ); // do all the work off to the side
    Swap( temp ); // then “commit” the work using
    return *this; // nonthrowing operations only
}
```

## 分析卡吉尔 Widget 示例

这将我们带到 Tom Cargill 提出的一个异常安全挑战：

- 3. 考虑以下类：

```cpp
// Example 22-1: The Cargill Widget Example
//

class Widget
{
public:
  Widget& operator=( const Widget& ); // ???
  // ...
private:
  T1 t1_;
  T2 t2_;
};
```

假设任何 T1 或 T2 操作都可能抛出异常。在不更改类结构的情况下，是否可以编写强异常安全的 Widget::operator=( const Widget& )？为什么或为什么不？得出结论。

简而言之：除非更改 Widget 的结构，否则通常无法实现异常安全。在示例 22-1 中，根本无法编写安全的 Widget::operator=()。我们无法保证 Widget 对象在抛出异常时甚至能处于一致的最终状态，因为我们无法原子地更改 t1_ 和 t2_ 两个成员的状态，甚至无法在出错时可靠地回滚到一致（相同或不同）的状态。假设我们的 Widget::operator=() 尝试更改 t1_，然后尝试更改 t2_（两个成员必须先后进行，此例中先后顺序并不重要）。问题有两个方面：

如果更改 t1_ 的尝试抛出异常，t1_ 必须保持不变。也就是说，要使 Widget::operator=() 异常安全，根本上依赖于 T1 提供的异常安全保证，即 T1::operator=()——或我们使用的任何变异函数——要么成功，要么不更改其目标。这几乎要求 T1::operator=() 提供强保证。同样的推理也适用于 T2::operator=()。

如果更改 t1_ 的尝试成功，但更改 t2_ 的尝试抛出异常，我们就进入了“中间”状态，通常无法回滚已对 t1_ 所做的更改。例如，如果我们尝试将 t1_ 重新赋为其原始值，或任何其他合理的值，也失败了怎么办？那么 Widget 对象甚至无法保证恢复到维护 Widget 不变式的一致状态。

因此，示例 22-1 中 Widget 的结构方式，其 operator=() 无法变得强异常安全。（参见伴随的侧边栏“一个更简单但仍然困难的 Widget”，了解一个更简单的示例，它具有上述问题的一个子集。）

我们的目标是编写一个强异常安全的 Widget::operator=()，而不对任何 T1 或 T2 操作的异常安全性做任何假设。这能做到吗？还是说一切都完了？

## 一个更简单但仍然困难的 Widget

请注意，卡吉尔的 Widget 示例与以下更简单的情况并无太大区别。

```cpp
class Widget2
{
// ...
private:
T1 t1_;
};
```

即使对于简化的 Widget2，主文本中的问题 #1 仍然存在。如果 T1::operator=() 可以以一种已经开始修改目标的方式抛出异常，那么除非 T1 通过其他函数提供合适的设施，否则无法编写强异常安全的 Widget2::operator=()。但如果 T1 能做到这一点，为什么它不为 T1::operator=() 做到呢？

## 一般技术：使用 Pimpl 惯用法

- 4. 描述并演示一种适用于任何类的简单转换，以使该类的（近乎）强异常安全复制赋值成为可能且容易。我们在其他上下文中以前在哪里见过这种转换技术？

好消息是，尽管 Widget::operator=() 在不更改 Widget 结构的情况下无法变得强异常安全，但以下简单转换始终有效，可以实现近乎强异常安全的赋值。通过指针而非值持有成员对象，最好全部通过单个指针使用 Pimpl 转换。（有关更多详细信息，包括使用 Pimpl 的成本分析以及如何尽量降低这些成本，请参阅《Exceptional C++》[Sutter00] 第 26 至 30 条。）

示例 22-2 说明了促进异常安全的一般转换（或者，pimpl_ 可以作为裸指针持有，或者你可以使用其他指针管理对象）：

```cpp
// Example 22-2: The general solution to
// Cargill's Widget Example
//
class Widget
{
public:
Widget(); // initializes pimpl_ with new WidgetImpl
~Widget(); // must be provided, because the implicit
// version causes usage problems
// (see Items 30 and 31)
```



```
Widget& operator=( const Widget& );

// ...

private:
class WidgetImpl;
auto_ptr<WidgetImpl> pimpl_;
// ... provide copy construction that works correctly, or suppress it ...
};
```

```
// Then, typically in a separate
// implementation file:
//
class Widget: public WidgetImpl
{
public:
// ...
T1 t1_;
T2 t2_;
};
```

旁注：请注意，如果你使用 `auto_ptr` 成员，那么：(a) 你必须要么随 `Widget` 的定义一起提供 `WidgetImpl` 的定义，要么如果你想继续隐藏 `WidgetImpl`，即使析构函数是平凡的，也必须为 `Widget` 编写自己的析构函数；11 并且 (b) 你还应该为 `Widget` 提供自己的拷贝构造和赋值，因为你通常不希望类成员具有所有权转移语义。如果你有其他类型的智能指针可用，请考虑使用它来代替 `auto_ptr`，但这里描述的原则仍然重要。

现在我们可以轻松实现一个不抛异常的 `Swap()`，这意味着我们可以轻松实现 *几乎* 满足强保证的异常安全拷贝赋值。首先，提供不抛异常的 `Swap()` 函数，用于交换两个对象的内部（状态）。请注意，该函数可以提供不抛异常保证，即在任何情况下都不会抛出异常，因为不允许任何 `auto_ptr` 操作抛出异常：12

```
void Widget::Swap( Widget& other ) throw()
{
auto_ptr<WidgetImpl> temp( pimpl_ );
pimpl_ = other.pimpl_;
other.pimpl_ = temp;
}
```

11. 如果你使用编译器自动生成的析构函数，该析构函数将在每个翻译单元中定义，因此 `WidgetImpl` 的定义必须在每个翻译单元中可见。

12. 请注意，将 `Swap()` 三行函数体替换为单行 "`swap( pimpl_, other.pimpl_ );`" 并不能保证正确工作，因为 `std::swap()` 不一定能正确处理 `auto_ptr`。

其次，使用“创建临时对象并交换”惯用法实现 operator=() 的常见异常安全形式：

```
Widget& Widget::operator=( const Widget& other )
{
    Widget temp( other ); // do all the work off to the side
    Swap( temp ); // then "commit" the work using
    return *this; // nonthrowing operations only
}
```

这几乎是强异常安全的。它不能完全保证，如果抛出异常，程序状态将完全保持不变。你明白为什么吗？这是因为，当我们创建临时 Widget 对象及其 pImpl 的 t1_ 和 t2_ 成员时，这些成员的创建（以及如果失败则销毁）可能会导致副作用，例如更改全局变量，而我们无法得知或控制这一点。

## 一个潜在的反对意见，以及它为何不合理

有些人可能会抓住这一点，激昂地呐喊：“啊哈，所以这证明异常安全通常是无法实现的，因为在不修改类的情况下，你无法解决使任何任意类强异常安全的一般问题。”我提出这一点是因为确实有人提出了这个反对意见。

这样的结论似乎不合理。Pimpl 转换，一种微小的结构更改，确实是解决一般问题的方法。与大多数实现目标一样，异常安全影响类的设计，毫无疑问。正如人们不会期望在不接受从必要基类继承这一微小更改的情况下使类以多态方式工作一样，人们也不会期望在不接受将成员保持在安全距离这一微小更改的情况下使类以异常安全的方式工作。为了说明，请考虑三个陈述：

- 不合理的陈述 #1：多态在 C++ 中不起作用，因为你无法在不修改类（以从 Base 派生）的情况下，使任意类可用于替代 Base&。
- 不合理的陈述 #2：STL 容器在 C++ 中不起作用，因为你无法在不修改类（以提供赋值运算符）的情况下，使任意类可用于 STL 容器。
- 不合理的陈述 #3：异常安全在 C++ 中不起作用，因为你无法在不修改类（将内部放入 Pimpl 类）的情况下，使任意类异常安全。

上述论点同样徒劳，Pimpl 转换确实是编写提供有用异常安全保证（实际上是近乎强保证）的类的一般解决方案，而无需了解类数据成员的安全性。

那么，我们学到了什么？

## 结论 1：异常安全影响类的设计

异常安全绝不是“仅仅是实现细节”。Pimpl 转换是一种直接的结构更改，但仍然是更改。

## 结论 2：你总是可以使你的代码（近乎）强异常安全

这里有一个重要原则：

> 仅仅因为你使用的一个类根本不具备异常安全性，并不是使用它的代码不能强异常安全的理由（副作用除外）。

任何人都可以使用缺乏强异常安全拷贝赋值运算符的类，并使其使用方式强异常安全，当然，如果 Widget 操作会导致副作用（例如更改全局变量），我们无法得知或控制它。换句话说，我们可以实现所谓的局部强保证：

- 局部强保证：如果抛出异常，相对于正在操作的对象，程序状态保持不变。此级别始终隐含局部提交或回滚语义，包括如果操作失败，容器中的任何引用或迭代器都不会失效。

“将细节隐藏在指针后面”的技术可以由 Widget 实现者或 Widget 用户同样出色地完成。但是，如果由 Widget 实现者完成，则始终是安全的，用户不必执行以下操作：

```
// Example 22-3: What the user has to do if
// the Widget author doesn’t
//
class MyClass
{
    auto_ptr<Widget> w_; // hold the unsafe-to-copy
                         // Widget at arm’s length
public:
    void swap( MyClass& other ) throw() //
    {
        auto_ptr<Widget> temp( w_ );
        w_ = other.w_;
        other.w_ = temp;
    }
}
```

```
MyClass& operator=( const MyClass& other )
{
 MyClass temp( other ); // do all the work off to the side
 Swap( temp ); // then "commit" the work using
 return *this; // nonthrowing operations only
}

// ... provide destruction, copy construction
// and assignment that work correctly, or
// suppress them ...
};
```

## 结论 3：审慎使用指针

Scott Meyers 写道 13：

当我就 EH 进行演讲时，我教人们两件事：

- 1. 指针是你的敌人，因为它们会导致 auto_ptr 旨在消除的那种问题。

具体来说，裸指针通常应由管理对象拥有，这些管理对象拥有所指向的资源并执行自动清理。然后 Scott 继续：

- 2. 指针是你的朋友，因为指针上的操作不会抛出异常。

然后我祝他们有美好的一天。

Scott 很好地抓住了根本的二分法。幸运的是，在实践中，你可以并且应该兼得两者。

- 使用指针，因为它们是你的朋友，因为指针上的操作不会抛出异常。
- 通过将它们封装在 auto_ptr 等管理对象中来保持它们友好，因为这保证了清理。这并不会损害指针的不抛异常优势，因为 auto_ptr 操作也永远不会抛出异常（并且你随时可以在需要时访问 auto_ptr 内部的真实指针——例如通过调用 auto_ptr::get()）。

通常，实现 Pimpl 惯用法的最佳方式如上面的 Example 22-2 所示，即使用指针（以利用不抛异常操作），同时仍将动态资源安全地封装在管理对象中（在此示例中为 auto_ptr）。只需记住，如果你确实使用 auto_ptr，你的类必须提供具有正确语义的自定义析构、拷贝构造和拷贝赋值，或者如果这些对类没有意义，可以禁用拷贝构造和赋值。





在下一条目中，我们将运用所学知识，利用上述内容分析表达常见类关系的最佳方式。

### 第 23 条：异常安全类设计，第 2 部分：继承

### 难度：6

Is-Implemented-In-Terms-Of 是什么意思？你可能会惊讶地发现，在继承和委托之间进行选择时，会有明确的异常安全后果。你能发现它们吗？

- 1. Is-Implemented-In-Terms-Of 是什么意思？

- 2. 在 C++ 中，Is-Implemented-In-Terms-Of 可以通过非公有继承或包含/委托来表达。也就是说，当编写一个以类 U 为基础实现的类 T 时，主要有两种选择：私有继承自 U，或包含一个 U 成员对象。

- 在这些技术之间进行选择是否有异常安全影响？请解释。（忽略与异常安全无关的任何问题。）

### 解答

### Is-Implemented-In-Terms-Of

通过创造 Has-A、Is-A 和 Uses-A 等表达，我们为描述多种代码关系开发了一种便捷的简写方式。

"Is-A"，或者更准确地说是 "Is-Substitutable-For"，必须遵循 Barbara Liskov 的可替换原则（LSP），她在其中定义了类型 S 可替换为类型 T 的含义：

> 如果对于类型 S 的每个对象 o1，都存在类型 T 的一个对象 o2，使得对于所有以 T 为基础定义的程序 P，当用 o1 替换 o2 时，P 的行为保持不变，那么 S 就是 T 的子类型。[Liskov88]

Is-A 通常用于描述符合 LSP 可替换性的公有继承，正如所有公有继承所应做的那样。例如，"D Is-A B" 意味着通过指针或引用接受基类 B 对象的代码可以无缝使用公有派生类 D 的对象代替。

然而，重要的是要记住，在 C++ 中表达 "Is-A" 的方式远不止继承所能想象的那些。Is-A 还可以描述（不通过继承相关）支持相同接口的类，因此可以在使用该公共接口的模板代码中互换使用。LSP 同样适用于这种可替换形式，如同适用于其他形式一样。在此语境下，例如，“X Is-A Y”——或者，“X Is-Substitutable-For-A Y”——表明接受类型 Y 对象的模板代码也将接受类型 X 的对象，因为 X 和 Y 都支持相同的接口。如需一篇关于可替换性的趣味论述，一个很好的起点是 Kelvin Henney 的文章“Substitutability” [Henney00]。

显然，两种可替换性都取决于对象实际使用的上下文，但要点是 Is-A 可以以不同方式实现。事实证明，Is-Implemented-In-Terms-Of 也是如此，我们将立即看到。

### 1. Is-Implemented-In-Terms-Of 的含义是什么？

另一种同样常见的代码关系是 Is-Implemented-In-Terms-Of，简称 IIITO。如果类型 T 在其实现中以某种形式使用类型 U，则称 T IIITO U。说“以某种形式使用”确实留下了很大的余地，这可以从 T 是 U 的适配器、代理或包装器，到 T 仅仅是偶然地使用 U 来实现 T 自身服务的一些细节，涵盖方方面面。

通常，“T IIITO U” 意味着 T Has-A U，如示例 23-1(a) 所示：

```
// Example 23-1(a): “T IIITO U” using Has-A
//
class T
{
  // ...
private:
  U* u_;    // or by value or by reference
};
```

或者 T 从 U 非公有派生，如示例 23-1(b) 所示：14

```
// Example 23-1(b): “T IIITO U” using derivation
//
class T : private U
{
  // ...
};
```

这引出了自然的问题：当我们有选择时，哪种实现 IIITO 的方式更好？有什么权衡？我们应该在什么情况下考虑使用每种方式？

### 如何实现 IIITO：继承还是委托？

2. 在 C++ 中，Is-Implemented-In-Terms-Of 可以通过非公有继承或包含/委托来表达。也就是说，当编写一个以类 U 为基础实现的类 T 时，主要有两种选择：私有继承自 U，或包含一个 U 成员对象。

正如我之前所论述的，继承经常被过度使用，即使是经验丰富的开发者也是如此。软件工程的一条合理原则是尽量减少耦合。如果一种关系可以用多种方式表达，应使用最实际的最弱关系。鉴于继承是我们在 C++ 中能表达的几乎最强的关系，仅次于友元，因此只有在没有等价的更弱替代方案时，它才真正合适。如果你可以仅使用委托来表达类关系，你应始终优先选择委托。

最小耦合原则显然会直接影响代码的健壮性（或脆弱性）、编译时间长短以及其他可观察的后果。有趣的是，为 IIITO 选择继承还是委托，结果会有异常安全影响。回过头来看，最小耦合原则也应与异常安全相关，这不足为奇，因为设计的耦合度直接影响其可能的异常安全性。

> 耦合原则指出：
> 
> 低耦合促进程序正确性（包括异常安全性），而紧耦合会降低程序可能达到的最大正确性（包括异常安全性）。

这很自然。毕竟，现实世界中物体之间的关联越松散，它们相互影响就越小。这就是为什么我们在建筑中设置防火墙，在船舶中设置隔舱。如果某个隔舱发生故障，隔舱之间隔离得越多，故障在事情重新得到控制之前扩散到其他隔舱的可能性就越小。

现在让我们回到示例 23-1(a) 和 23-1(b)，再次考虑一个 IIITO 另一种类型 U 的类 T。考虑复制赋值运算符：表达 IIITO 关系的选择如何影响我们编写 T::operator=() 的方式？

### 异常安全后果

在这些技术之间进行选择是否有异常安全影响？请解释。（忽略与异常安全无关的任何问题。）

15. 类 X 的友元具有最强的可能关系，因为它可以访问并依赖 X 的所有成员。从 X 派生的类只能访问并只能依赖 X 的公有和保护成员。

首先，考虑如果 IIITO 关系是通过 Has-A 表达的，我们将如何编写 T::operator=()。我们当然有良好的习惯，使用常见的“先在一旁完成所有工作，然后仅使用不抛出异常的操作来提交”的技术来最大限度地提高异常安全性，因此我们会编写类似下面的内容：

```
// Example 23-2(a): "T IIITO U" using Has-A
//
class T
{
  // ...
private:
  U* u_;
};

T& T::operator=( const T& other )
{
  U* temp = new U( *other.u_ ); // do all the work
                                // off to the side

  delete u_;                    // then "commit" the work using
  u_ = temp;                    // nonthrowing operations only
  return *this;
}
```

这相当不错。在不对 U 做任何假设的情况下，我们可以编写一个“几乎”强异常安全的 T::operator=()，但 U 可能的副作用除外。

即使 U 对象是按值而非按指针包含的，也可以轻松地转换为像上面那样按指针持有。U 对象也可以使用本条第一部分描述的转换放入 Pimpl 中。正是委托（Has-A）给予我们这种灵活性，才使我们能够在不对 U 做任何假设的情况下，轻松编写相当异常安全的 T::operator=()。

接下来，考虑一旦 T 和 U 之间的关系涉及任何形式的继承，问题会如何变化：

```
// Example 23-2(b): "T IIITO U" using derivation
//
class T : private U
{
  // ...
};

T& T::operator=( const T& other )
{
  U::operator=( other ); // ???
  return *this;
}
```




问题在于对 U::operator=() 的调用。如前所述，在条目 22 侧边栏中提及（说起类似情况），如果 U::operator=() 可能以一种已经开始修改目标的方式抛出异常，那么除非 U 通过其他某个函数提供合适的设施，否则无法编写强异常安全的 T::operator=()。（但如果 U 能做到这一点，为什么它不为 U::operator=() 这样做呢？）

换句话说，现在 T 为其自身成员函数 T::operator=() 提供异常安全保证的能力，隐式地取决于 U 自身的安全性和保证。再次问，这应该令人惊讶吗？不，因为示例 23-2(b) 使用了最紧密的可能关系，因此也是最高可能的耦合，来表达 T 和 U 之间的连接。

## 摘要

更松散的耦合促进程序正确性（包括异常安全性），而紧密耦合会降低可能的最大程序正确性（包括异常安全性）。

继承常被过度使用，即使是经验丰富的开发者也是如此。有关除异常安全性之外的许多其他原因，以及为何和如何在可能的地方使用委托而非继承的更多信息，请参阅《Exceptional C++》[Sutter00] 条目 24。始终尽量减少耦合。如果类关系可以用多种方式表达，请使用最实际的最弱关系。特别是，仅在单靠委托不足以胜任时才使用继承。

本页故意留空

## 继承与多态

没有少许继承和多态，面向对象编程算什么？虽然继承常被过度使用，但它仍然是一个重要的工具——这包括多重继承。多重继承尤其在现实世界中大显身手，当你常常发现自己需要尝试合并来自不同供应商的库时。本节展示了如何在合并来自不同供应商的基于继承的库时避免暹罗双胞胎问题。它还演示了纯虚函数的许多合法（以及一些不合法）用法、如何编写多重继承的替代方案，以及如何控制谁可以使用你的继承关系。

### 条目 24：为什么使用多重继承？难度：6

包括 SQL99 标准在内的一些语言，继续为是否支持单继承或多重继承这一问题而苦恼。本条目邀请你考虑这些问题。

- 1. 什么是多重继承（MI），允许 MI 为 C++ 引入了哪些额外的可能性或复杂性？

- 2. MI 是否有必要？如果是，请列出尽可能多的情况并论证为什么 MI 应该成为语言的一部分。如果不是，请论证为什么单继承（SI），可能结合 Java 风格的接口，是等同或更优的，以及为什么 MI 不应该成为语言的一部分。

## 解答

- 1. 什么是多重继承（MI），允许 MI 为 C++ 引入了哪些额外的可能性或复杂性？

简而言之，MI 意味着能够从多个直接基类继承的能力。

例如：

```
class Derived : public Base1, private Base2
{
    //...
};
```

允许 MI 引入了这样一种可能性：一个类可能有相同的（直接或间接）基类多次出现为祖先。一个简单的例子是图 4 所示的经典菱形继承图。

在这里，B 是 D 两次的间接基类，一次通过 C1，一次通过 C2。

这种情况引入了对 C++ 额外特性的需求：虚拟继承。关键问题是：程序员希望 D 有一个 B 基类子对象还是两个？如果答案是一个，那么 B 应该是虚拟基类，图 4 就变成了臭名昭著的“死亡菱形”。如果答案是两个，那么 B 应该是普通（非虚拟）基类。

最后，虚拟基类的主要复杂性在于它们必须由最派生类直接初始化。有关此及其他 MI 方面的更多信息，请参阅 [Stroustrup00] 或 [Meyers97] 条目 43。

![](img/f51baeab982efeb9138d200070538a86_170_0.png)

图 4：死亡菱形（如果从 B 继承是虚拟的）。

**准则**

避免从多个非协议类进行多重继承（协议类是指完全由纯虚函数组成且没有数据的抽象基类，即 ABC）。

## 2. MI 是否有必要？

简短回答：严格来说，没有任何功能是“必要”的，因为任何程序都可以用汇编语言（或更低级语言）编写。然而，正如大多数人宁愿不在纯 C 中自己编写虚函数机制一样，在某些情况下，没有 MI 会需要痛苦的变通方法。

那么，我们这里有一个名为 MI 的绝妙功能。问题是，或者说曾经是，这是一件好事吗？

简而言之，有些人认为 MI 只是一个应该不惜一切代价避免的坏主意。这不是真的。是的，如果使用不当，MI 可能会带来不必要的耦合和复杂性。但任何被滥用的继承也是如此（参见《Exceptional C++》[Sutter00] 条目 24），而且我想我们同意这并不能使继承成为一件坏事。是的，任何程序都可以在不诉诸 MI 的情况下编写，但同样，任何程序都可以完全不使用继承来编写。事实上，任何程序都可以用汇编语言编写。这并不意味着这必然是个好主意，甚至是你会乐于去做的事情。

如果是，请列出尽可能多的情况并论证为什么 MI 应该成为语言的一部分。如果不是，请论证为什么单继承（SI），可能结合 Java 风格的接口，是等同或更优的，以及为什么 MI 不应该成为语言的一部分。

那么，MI 在何时合适？简而言之，只有当每个继承单独来看都是合适时才合适。《Exceptional C++》条目 24 提供了一个相当详尽的何时使用继承的列表。大多数合适的现实世界 MI 用途属于以下三类之一。

- 1. 合并模块或库。我之所以首先引出这一点是有原因的，下面将再次说明。许多类被设计为基类——也就是说，使用它们的意图是让你从它们继承。自然而然的后果是这个问题：

1. 部分地，本条目的主题灵感来自 1998 年 6 月 SQL 标准会议上的事件，当时多重继承被从 ANSI SQL99 草案标准中移除。（对数据库感兴趣的各位，如果/当我们进展到那个阶段，可能会在 SQL4 中看到 MI 的修订形式重新出现。）这主要是因为所提议的多重继承规范存在技术困难，并且为了与不支持真正多重继承的语言（如 Java）保持一致。尽管如此，只是坐在那里听人们在如此相对较晚的阶段讨论多重继承的利弊，仍然很有趣。这是我们自 C++ 世界早期以来没怎么做过的事情，这让我不禁想起多年前（以及一些比那更近的时候）关于新闻组火焰战的回忆，主题行类似于“MI 是邪恶!!!”

如果你想编写一个扩展两个库的类，而每个库都要求你从它的一个类继承，该怎么办？

当你面临这种情况时，通常没有选择更改库代码以避免某些继承的选项。你可能是从第三方供应商处购买了该库，或者它可能是你公司内另一个项目团队生产的模块。无论哪种情况，你不仅无法更改代码，甚至可能根本没有代码！如果是这样，那么 MI 是必要的；没有其他（自然）的方法来完成你必须做的事情，使用 MI 是完全合理的。

在实践中，我发现了解如何使用 MI 来合并供应商库是一项基本技术，应该属于每个 C++ 程序员的工具箱。无论你最终是否频繁使用它，你都应该肯定了解它并理解它。

## 2. 协议类（接口类）。

在 C++ 中，MI 最好和最安全的用途是定义协议类——即仅由纯虚函数组成的类。基类中没有数据成员，避免了直接 MI 更著名的复杂性。

有趣的是，不同的语言/模型通过非继承机制支持这种 MI。两个例子是 Java 和 COM。严格来说，Java 有多重继承，但将实现继承限制为单继承。Java 类可以实现多个“接口”，其中接口非常类似于没有数据成员的 C++ 纯抽象基类。COM 本身不包含继承概念（尽管这是用 C++ 编写的 COM 对象的常用实现技术），但它同样有接口组合的概念，COM 接口类似于 Java 接口和 C++ 模板的组合。

## 3. 易于（多态）使用。

使用继承来让其他代码在期望基类的地方使用派生对象是一个强大的概念。在某些情况下，让同一个派生对象在多种基类的位置中使用非常有用，而 MI 正是为此而存在。有关此的一个好示例，请参见 [Stroustrup00] 第 14.2.2 节，它演示了一个基于 MI 的异常类设计，其中最派生的异常类可能与多个直接基类具有多态 Is-A 关系。

请注意，#3 与 #1 和 #2 重叠很大。同时执行 #3 和其中一项通常很有用，原因也相同。

还有一点需要考虑：不要忘记，有时不需要仅仅从两个不同的基类继承，而是需要出于不同原因分别继承每个基类。“多态 LSP Is-A 公有继承”并不是唯一的选择；使用继承还有许多其他可能的原因。例如，一个类可能需要私有继承基类 A 以访问类 A 的受保护成员，同时公有继承基类 B 以多态地实现类 B 的虚函数。





### 第 25 条：模拟多重继承

难度：5

如果你不能使用多重继承，该如何模拟它？这个练习将帮助你直观理解多重继承在 C++ 中之所以如此工作的某些原因。在你的回答中，不要忘记为调用代码模拟尽可能自然的语法。

考虑以下示例：

```cpp
class A
{
public:
    virtual ~A();
    string Name();
private:
    virtual string DoName();
};

class B1 : virtual public A
{
    string DoName();
};

class B2 : virtual public A
{
    string DoName();
};

A::~A() {}
string A::Name() { return DoName(); }
string A::DoName() { return "A"; }
string B1::DoName() { return "B1"; }
string B2::DoName() { return "B2"; }

class D : public B1, public B2
{
    string DoName() { return "D"; }
};
```

尽你所能找到最好的方法来“规避”不使用多重继承，编写一个等效（或尽可能接近）的类 D，且不使用 MI。你如何在对调用代码语法进行尽可能少的更改的情况下，为 D 获得相同的效果和可用性？

***

### 入门：

你可以先考虑以下测试程序中的情况。

```cpp
void f1( A& x ) { cout << "f1:" << x.Name() << endl; }
void f2( B1& x ) { cout << "f2:" << x.Name() << endl; }
void f3( B2& x ) { cout << "f3:" << x.Name() << endl; }

void g1( A x ) { cout << "g1:" << x.Name() << endl; }
void g2( B1 x ) { cout << "g2:" << x.Name() << endl; }
void g3( B2 x ) { cout << "g3:" << x.Name() << endl; }
```

```cpp
int main()
{
    D d;
    B1* pb1 = &d;     // D* -> B1* conversion
    B2* pb2 = &d;
    B1& rb1 = d;      // D& -> B1& conversion
    B2& rb2 = d;

    f1( d );
    f2( d );          // polymorphism
    f3( d );

    g1( d );          // slicing
    g2( d );
    g3( d );

    // dynamic_cast/RTTI
    cout << ( ( dynamic_cast<D*>(pb1) == 0 ) ? "ok " : "bad " );
    cout << ( ( dynamic_cast<D*>(pb2) == 0 ) ? "ok " : "bad " );

    try
    {
        dynamic_cast<D&>(rb1);
        cout << "ok ";
    }
    catch(...)
    {
        cout << "bad ";
    }

    try
    {
        dynamic_cast<D&>(rb2);
        cout << "ok ";
    }
    catch(...)
    {
        cout << "bad ";
    }
}
```

## 解答

```cpp
class D : public B1
{
public:
    class D2 : public B2
    {
    public:
        void Set ( D* d ) { d_ = d; }
    private:
        string DoName();
        D* d_;
    } d2_;

D()
    { d2_.Set( this ); }

D( const D& other ) : B1( other ), d2_( other.d2_ )
    { d2_.Set( this ); }

D& operator=( const D& other )
    {
    B1::operator=( other );
    d2_ = other.d2_;
    return *this;
    }

operator B2&()
    { return d2_; }

B2& AsB2()
    { return d2_; }

private:
    string DoName() { return "D"; }
};

string D::D2::DoName() { return d_->DoName(); }
```

尽你所能找到最好的方法来“规避”不使用多重继承，编写一个等效（或尽可能接近）的类 D，且不使用 MI。你如何在对调用代码语法进行尽可能少的更改的情况下，为 D 获得相同的效果和可用性？

有几种策略，各有其弱点，但这里有一种方法可以做得相当接近。

在继续阅读之前，花点时间考虑一下代码，思考每个类或函数的目的。

## 缺点

这个变通方法在实现 MI 方面做得相当不错，自动化了 MI 的大部分行为，并允许所有 MI 的可用性，只要你依赖编码纪律来填补那些不完全自动化的部分。特别是，这里有一些变通方法的缺点，显示了 MI 功能的哪些部分不完全自动化。

- 提供 `operator B2&()` 可以说给引用提供了特殊（不一致）的处理，优于指针。
- 调用代码必须显式调用 `D::AsB2()` 才能将 D 用作 B2（在测试命名中，这意味着将 "B2* pb2 = &d;" 改为 "B2* pb2 = &d.AsB2();"）。
- 从 `D*` 到 `B2*` 的 `dynamic_cast` 仍然不起作用（如果你愿意使用预处理器来重新定义 `dynamic_cast` 调用，可以规避这个问题，但那是一种极端的解决方案）。

有趣的是，你可能已经观察到，D 对象在内存中的布局与多重继承所给出的相似。这是因为我们在模拟 MI，但没有内置语言支持所提供的所有语法糖和便利。

你可能不需要经常使用 MI，但当你需要它时，你真的需要它。本条目旨在证明，为这种有用的功能提供所需的语言支持，远比尝试自己实现要好得多，即使你可以通过其他功能和编码纪律的组合来精确复制功能。

## 第 26 条：多重继承与暹罗双胞胎问题

只要你不试图覆盖两个基类中具有相同签名的虚函数，覆盖继承的虚函数就很容易。即使基类不来自不同供应商，也可能发生这种情况！分离这种“暹罗双胞胎”函数的最佳方法是什么？

考虑以下两个类：

```cpp
class BaseA
{
    virtual int ReadBuf( const char* );
    // ...
};

class BaseB
{
    virtual int ReadBuf( const char * );
};
// ...
```

BaseA 和 BaseB 显然都旨在用作基类，但除此之外毫无关联。它们的 ReadBuf() 函数旨在做不同的事情，并且这些类来自不同的库供应商。

演示如何编写一个类 Derived，它公开继承自 BaseA 和 BaseB，并独立覆盖两个 ReadBuf() 以做不同的事情。

## 解答

本条目的目的是向你展示 MI 可能出现的一个小陷阱，以及如何有效地处理它。假设你在同一个项目中使用两个供应商的库。供应商 A 提供以下基类 BaseA。

```cpp
class BaseA
{
public:
    virtual int ReadBuf( const char * );
    // ...
};
```

其理念是，你应该从 BaseA 继承，可能覆盖一些虚函数，因为供应商 A 库的其他部分是编写为期望可以多态地用作 BaseA 的对象。这是一种常见且正常的做法，尤其是对于可扩展的应用程序框架，这本身没有任何问题。

不幸的是，直到你开始使用供应商 B 的库，并惊讶地发现：

```cpp
class BaseB
{
public:
    virtual int ReadBuf( const char * );
    // ...
};
```

“你可能会想，这真是个巧合。”不仅供应商 B 也有一个你被期望继承的基类，而且它恰好有一个与 BaseA 中某个虚函数签名完全相同的虚函数。但 BaseB 的函数应该做完全不同的事情。这就是关键所在。

BaseA 和 BaseB 显然都旨在用作基类，但除此之外毫无关联。它们的 ReadBuf() 函数旨在做不同的事情，并且这些类来自不同的库供应商。

演示如何编写一个类 Derived，它公开继承自 BaseA 和 BaseB，并独立覆盖两个 ReadBuf() 以做不同的事情。

当你必须编写一个同时继承自 BaseA 和 BaseB 的类时，问题就变得清晰了，也许是因为你需要一个可以被两个供应商库中的函数多态地使用的对象。下面是对这样一个函数的天真尝试：

```cpp
// Example 26-1: Attempt #1, doesn't work
class Derived : public BaseA, public BaseB
{
    // ...
    int ReadBuf(const char *);
    // overrides both BaseA::ReadBuf()
    // and BaseB::ReadBuf()
};
```

这里 Derived::ReadBuf() 同时覆盖了 BaseA::ReadBuf() 和 BaseB::ReadBuf()。要看为什么这不足以满足我们的标准，请考虑以下代码：

```cpp
// Example 26-2(a): Counterexample,
// why attempt #1 doesn't work
//
Derived d;
BaseA* pba = &d;
BaseB* pbb = &d;
pba->ReadBuf( "sample buffer" );
// calls Derived::ReadBuf
pbb->ReadBuf( "sample buffer" );
// calls Derived::ReadBuf
```

你看到问题了吗？ReadBuf() 在两个接口中都是虚函数，并且像我们预期的那样多态地工作。但是，无论使用哪个接口，都会调用同一个函数 Derived::ReadBuf()。然而，BaseA::ReadBuf() 和 BaseB::ReadBuf() 具有不同的语义，应该做不同的事情，而不是同一件事。此外，Derived::ReadBuf() 无法判断它是通过 BaseA 接口还是 BaseB 接口被调用的（如果有的话），所以我们无法在 Derived::ReadBuf() 内部放置一个“if”来根据调用方式做不同的事情。这很糟糕，但我们只能这样。

“哦，得了吧，”你可能会想。“这是一个极其牵强的例子，不是吗？”其实不是。例如，微软的 John Kollins 报告说，创建一个同时从 IObject 和 IConnectionPoint COM 接口派生的类（将这些视为完全由公共虚函数组成的抽象基类）会变得有问题，因为 (a) 两个接口都有一个声明为 `virtual HRESULT Unadvise(unsigned long);` 的成员函数；(b) 通常你必须分别覆盖每个 Unadvise() 以做不同的事情。





停下来思考一下这个示例。你会如何解决这个问题？我们是否有办法分别重写这两个继承的 ReadBuf 函数，以便在每个函数中执行不同的操作，并且根据外部代码是通过 BaseA 还是 BaseB 接口调用来执行正确的操作？简而言之，我们如何将这对“连体类”分开？

## 如何分离连体类

幸运的是，有一个相当简洁的解决方案。问题的关键在于，这两个可重写的函数具有完全相同的名称和签名。因此，解决方案的关键必然在于至少更改一个函数的签名，而签名中最容易更改的部分是名称。

如何更改函数的名称？当然是通过继承！需要的是一个从基类派生的中间类，它声明一个新的虚函数，并重写继承的版本以调用新函数。继承层次结构如图 5 所示。

代码如下所示：

```cpp
// Example 26-2: Attempt #2, correct
//
class BaseA2 : public BaseA
{
public:
    virtual int BaseAReadBuf( const char* p ) = 0;
private:
    int ReadBuf( const char* p )     // override inherited
    {
        return BaseAReadBuf( p );    // to call new func
    }
};
```

![](img/f51baeab982efeb9138d200070538a86_179_0.png)

图 5：使用中间类重命名继承的虚函数。

```cpp
class BaseB2 : public BaseB
{
public:
    virtual int BaseBReadBuf( const char* p ) = 0;
private:
    int ReadBuf( const char* p ) // override inherited
    {
        return BaseBReadBuf( p ); // to call new func
    }
};
```

```cpp
class Derived : public BaseA2, public BaseB2
{
/* ... */
public:
// or "private:", depending whether other
// code should be able to call these directly
    int BaseAReadBuf( const char* );
// overrides BaseA::BaseAReadBuf indirectly
// via BaseA2::BaseAReadBuf
    int BaseBReadBuf( const char* );
// overrides BaseB::BaseBReadBuf indirectly
// via BaseB2::BaseBReadBuf
};
```

BaseA2 和 BaseB2 可能还需要复制 BaseA 和 BaseB 的构造函数，以便 Derived 可以调用它们。但仅此而已。（通常比在代码中复制构造函数更简单的方法是让 BaseA2 和 BaseB2 虚拟派生，这样 Derived 可以直接访问基类构造函数。）BaseA2 和 BaseB2 是抽象类，因此不需要复制任何其他 BaseA 或 BaseB 函数或运算符，例如赋值运算符。

现在一切都按预期工作了。

```cpp
// Example 26-2(a): Why attempt #2 works
Derived d;
BaseA* pba = d;
BaseB* pbe = d;
pba->ReadBuf( "sample buffer" );
// calls Derived::BaseAReadBuf
pbe->ReadBuf( "sample buffer" );
// calls Derived::BaseBReadBuf
```

进一步派生的类只需知道不得再次重写 ReadBuf 本身即可。如果这样做，将禁用我们在中间类中安装的重命名存根。

### 条目 27：（非）纯虚函数 难度：7

> 将函数声明为纯虚函数，但仍提供函数体，究竟有意义吗？

- 1. 什么是纯虚函数？举个例子。
- 2. 你可能出于什么原因声明一个纯虚函数并同时编写定义（函数体）？请尽可能列举多种原因或情况。

## 解答

### 1. 什么是纯虚函数？举个例子。

纯虚函数是你希望强制具体派生类重写的虚函数。如果一个类有任何未被重写的纯虚函数，它就是一个“抽象”类，你无法创建该类型的对象。

```cpp
// Example 27-1
//
class AbstractClass
{
    // declare a pure virtual function:
    // this class is now abstract
    virtual void f(int) = 0;
};

class StillAbstract : public AbstractClass
{
    // does not override f(int),
    // so this class is still abstract
};

class Concrete : public StillAbstract
{
public:
    // finally overrides f(int),
    // so this class is concrete
    void f(int) { /*...*/ }
};

AbstractClass a; // error, abstract class
StillAbstract b; // error, abstract class
Concrete c; // ok, concrete class
```

### 2. 你可能出于什么原因声明一个纯虚函数并同时编写定义（函数体）？请尽可能列举多种原因或情况。

让我们考虑一下你可能这样做的三个主要原因。在这三个原因中，#1 是常见的，#2 和 #3 有用但有些更少见，而 #4 是高级程序员在使用较弱编译器时偶尔使用的变通方法。（当然，在一个三个原因的列表中需要第四个条目，原因显而易见：没有第四项，三部曲就不完整。）

### 1. 纯虚析构函数

所有基类析构函数应当是虚函数且公有，或者非虚函数且保护。简而言之，理由如下：首先，请记住，你应当始终避免从具体类派生。假设已知基类因此不是具体类，因此不一定需要公有析构函数来供其独立实例化，那么你只面临两种情况之一。要么（a）你希望允许通过基类指针进行多态删除，这种情况下析构函数必须是虚函数且公有；要么（b）你不希望，这种情况下析构函数应当是非虚函数且保护，后者是为了防止不希望的用法。更多信息，请参见 [Sutter01]。

如果类应当是抽象的（你希望防止实例化它），但它没有其他纯虚函数且有一个公有析构函数，那么以下是一种常见的技术，用于将析构函数设为纯虚函数（它本来就应该如此）。

```cpp
// Example 27-2(a)
//
// file b.h
//
class B
{
public: /...*other stuff*.../
    virtual ~B() = 0; // pure virtual destructor
};
```

当然，任何派生类的析构函数都必须隐式调用基类的析构函数，因此析构函数仍然必须被定义（即使为空）。

```cpp
// Example 27-2(a), continued
//
// file b.cpp
//
B::~B() { /* possibly empty */ }
```

- 2. “我们的主要武器是出其不意。恐惧和出其不意是我们的两大武器。”（蒙蒂·派顿的飞行马戏团）

如果不提供此定义，你仍然可以从 B 派生其他类，但它们永远无法被实例化，因此不太有用。

**准则**
始终使基类析构函数是虚函数且公有，或者非虚函数且保护。

### 2. 强制有意识地接受默认行为

如果派生类不选择重写普通虚函数，它将默认继承基类版本的行为。如果你想提供默认行为，但不希望派生类就这样“默默地”继承它，你可以将其设为纯虚函数，并仍然提供一个默认实现，派生类作者如果想要它，必须显式调用。

```cpp
// Example 27-2(b)
//
class B
{
protected:
    virtual bool f() = 0;
};

bool B::f()
{
    return true; // this is a good default, but
                 // shouldn't be used blindly
}

class D : public B
{
    bool f()
    {
        return B::f(); // if D wants the default
                       // behaviour, it has to say so
    }
};
```

在“四人组”著作《设计模式》[Gamma95] 中，状态模式展示了这种技术可以很好地应用的一个示例。

### 3. 提供部分行为

向派生类提供部分行为，而由派生类来完成剩余部分，这通常很有用。其思想是，派生类在其自身实现中执行基类的实现：

```cpp
// Example 27-2(c)
class B
{
    // ...
protected:
    virtual bool f() = 0;
};
bool B::f()
{
    // do something general-purpose
}
class D : public B
{
    bool f()
    {
        // first, use the base class's implementation
        B::f();
        // ... now do more work ...
    }
};
```

再次提及 [Gamma95]，装饰器模式展示了这种技术的一个良好用例。

### 4. 绕过编译器诊断不佳的问题

存在一些情况，你可能会意外地调用纯虚函数（间接地从基类构造函数或析构函数中；有关示例，请参阅你喜欢的高级 C++ 书籍）。当然，编写良好的代码通常不会遇到这些问题，但没有人是完美的，偶尔也会发生。

不幸的是，并非所有编译器在出现此问题时都会告诉你。那些不告诉你的编译器可能会给你一些虚假的、不相关的错误，让你花很长时间来追踪。“啊，”你在几个小时后终于诊断出问题时尖叫道，“编译器为什么不直接告诉我我做了这件事呢？”（答案：因为这是“未定义行为”的一种表现。）

保护自己免于浪费调试时间的一种方法是，为那些绝不应被调用的纯虚函数提供定义，并在其中放入一些非常“邪恶”的代码，这样如果你意外调用它们，会立即知道。

例如：

3. 从技术上讲，捕获此类问题的是运行时环境。但我仍会说是编译器，因为通常应该由编译器插入代码来在运行时为你检查此问题。





```
// Example 27-2(d)
//
class B
{
public:
    bool f();     // possibly instrumented, calls do_f()
                // (Non-Virtual Interface pattern)
private:
    virtual bool do_f() = 0;
};

bool B::do_f() // this should NEVER be called
{
    if (PromptUser( "pure virtual B::f called -- "
                  "abort or ignore?" ) == Abort )
        DieDieDie();
}
```

在常见的 DieDieDie() 函数中，在你的系统上做任何必要的事情以进入调试器、转储堆栈跟踪或以其他方式获取诊断信息。以下是一些在大多数系统上都能让你进入调试器的常见方法。选择你最喜欢的一种。

```cpp
void DieDieDie() // a C way to scribble through a null
{
    memset( 0, 1, 1 ); // pointer... a proven crowd-pleaser
}

void DieDieDie() // another C-style method
{
    abort();
}

void DieDieDie() // a C++ way to scribble through a null
// data pointer
{
    static_cast<char *>(0) = 0;
}

void DieDieDie() // a C++ way to follow a null function
// pointer to code that doesn't exist
{
    static_cast<void(*)()>0();
}

void DieDieDie() // unwind back to last "catch(...)"
{
    class LocalClass {};
    throw LocalClass();
}

void DieDieDie() // an alternative for standardists
{
    throw std::logic_error();
}

void DieDieDie() // for standardists having good compilers
{
    throw 0;
}
```

你明白意思了。发挥创意。故意让程序崩溃的方法不在少数，但关键是要以一种方式来做，使你的运行时调试器能让你尽可能靠近故障点。通过空指针乱写内存是回报最稳妥的赌注之一。

### 条目 28：受控多态

Is-A 多态是面向对象建模中非常有用的工具。但是，有时，你可能希望限制哪些代码可以以多态方式使用某些类。本条目给出了一个示例，并展示如何达到预期效果。

考虑以下代码：

```cpp
class Base
{
public:
    virtual void VirtFunc();
    // ...
};

class Derived : public Base
{
public:
    void VirtFunc();
    // ...
};

void SomeFunc( const Base& );
```

还有另外两个函数。目标是允许 f1() 在期望 Base 的地方以多态方式使用 Derived 对象，但阻止所有其他函数（包括 f2()）这样做。

```cpp
void f1()
{
    Derived d;
    SomeFunc( d ); // works, OK
}

void f2()
{
    Derived d;
    SomeFunc( d ); // we want to prevent this
}
```

演示如何实现此效果。

### 解决方案

考虑以下代码：

```cpp
class Base
{
public:
    virtual void VirtFunc();
    // ...
};

class Derived : public Base
{
public:
    void VirtFunc();
    // ...
};

void SomeFunc( const Base& );
```

所有代码都能在期望 Base 的地方以多态方式使用 Derived 对象，原因是 Derived 公有继承自 Base（这并不意外）。如果 Derived 而是私有继承自 Base，那么几乎没有代码能将 Derived 对象以多态方式当作 Base 使用。之所以说“几乎”，是因为能够访问 Derived 私有部分的代码仍然可以访问 Derived 的私有基类，因此仍能将 Derived 对象以多态方式当作 Base 使用。通常，只有 Derived 的成员函数拥有此类访问权限。不过，我们可以使用 C++ 的友元函数，将类似的访问权限扩展到其他外部代码。

将各部分组合在一起，我们得到如下内容：

还有另外两个函数。目标是允许 f1() 在期望 Base 的地方以多态方式使用派生对象，但阻止所有其他函数（包括 f2()）这样做。

```cpp
void f1()
{
    Derived d;
    SomeFunc( d ); // works, OK
}

void f2()
{
    Derived d;
    SomeFunc( d ); // we want to prevent this
}
```

演示如何实现此效果。
答案是编写：

```cpp
class Derived : private Base
{
public:
    void VirtFunc();
    // ...
    friend void f1();
};
```

这干净利落地解决了问题，尽管它确实赋予了 f1() 比原始版本中更大的访问权限。

## 内存和资源管理

智能指针和 `std::auto_ptr` 是我们用于安全高效地管理内存和其他资源（包括磁盘文件和数据库事务锁等现实世界对象）的关键工具。我们如何安全地使用 `auto_ptr`，并利用常见设计模式对其进行适配，以避免常见陷阱？你可以将 `auto_ptr` 用作类成员吗？如果你选择这样做，必须绝对注意什么？最后，你能否通过做得更好，编写一个专门设计用于与成员对象保持距离的特殊用途智能指针来避免这个问题？确实可以。确实可以……

### 条目 29：使用 auto_ptr  难度：5

*本条目说明了使用 `auto_ptr` 时的一个常见陷阱。问题是什么，如何解决？*

- 1. 考虑以下函数，它说明了使用 `auto_ptr` 时的一个常见错误：

```cpp
template<typename T>
void f(size_t n) {
    auto_ptr<T> p1( new T );
    auto_ptr<T> p2( new T[n] );
    // ... more processing ...
}
```

- 2. 你将如何修复这个问题？考虑尽可能多的选项，包括适配器模式、有问题的结构的替代方案，以及 auto_ptr 的替代方案。

### 解决方案

### 问题：数组与 auto_ptr 不兼容

- 1. 考虑以下函数，它说明了使用 auto_ptr 时的一个常见错误：

```cpp
template<typename T>
void f(size_t n) {
    auto_ptr<T> p1( new T );
    auto_ptr<T> p2( new T[n] );
    // ... more processing ...
}
```

这段代码有什么问题？请解释。

每个 delete 必须与其 new 的形式匹配。如果使用单对象 new，则必须使用单对象 delete；如果使用数组形式的 new[]，则必须使用数组形式的 delete[]。否则会产生未定义行为，如以下稍作修改的代码所示。

```cpp
T* p1 = new T;
// delete[] p1; // error
delete p1; // ok - this is what auto_ptr does
```

```cpp
T* p2 = new T[10];
delete[] p2; // ok
// delete p2; // error - this is what auto_ptr does
```

p2 的问题在于 auto_ptr 旨在仅包含单个对象，因此它始终对其拥有的指针调用 delete 而非 delete[]。这意味着，使用普通 delete 时，p1 会被正确清理，但 p2 不会。

使用错误形式的 delete 时实际会发生什么取决于你的编译器。你最好能期望的是资源泄漏。更典型的结果是内存损坏，随后很快会发生核心转储。要观察此效果，请在你喜欢的编译器上尝试以下完整程序：

```cpp
#include <cstdlib>
#include <memory>
#include <string>
using namespace std;

int c = 0;
class X {
public:
  X() : s( "1234567890" ) { ++c; }
  ~X() { --c; }
  string s;
};

template<typename T>
void f( size_t n )
{
  {
    auto_ptr<T> p1( new T );
    auto_ptr<T> p2( new T[n] );
  }
  cout << c << " "; // report # of X objects
} // that currently exist

int main()
{
  while( true )
    f<X>(100);
}
```

该程序通常要么崩溃，要么输出泄漏的 X 对象数量的实时更新。（为了更有趣，请在另一个窗口中尝试运行显示系统总内存使用量的系统监控工具。如果程序没有立即崩溃，这将帮助你体会泄漏有多严重。）

### 旁注：非问题：零长度数组没问题

如果 f() 的参数为零（例如在调用 f<int>(0) 时），那么第二个 new 就变成了 new T[0]，程序员们常常会想：“嗯，这可以吗？我们可以有零长度数组吗？”

答案是肯定的。零长度数组完全没问题，合规且无负担。new T[0] 的结果只是一个指向零元素数组的指针，该指针的行为与任何其他 new T[n] 的结果一样，包括你不得尝试访问超过 n 个元素的事实。在这种情况下，你根本不得尝试访问任何元素，因为没有任何元素。

来自 5.3.4 [expr.new] 第 7 段：

> 当 direct-new-declarator 中表达式的值为零时，会调用分配函数来分配一个不含元素的数组。new 表达式返回的指针非空。[注：如果库



调用分配函数时，返回的指针与任何其他对象的指针都不同。

"如果你无法对长度为零的数组做任何事情（除了记住它们的地址），"你可能会想，"为什么要允许它们存在？"一个重要原因是，这样更容易编写进行动态数组分配的代码。例如，如果函数 f() 在执行 new T[n] 调用之前被迫检查其 n 参数的值，那么它就会变得不必要地复杂。

当然，回到主要问题，仅仅因为长度为零的数组是合法的，并不意味着我们可以让 auto_ptr 拥有它，这与我们无法让 auto_ptr 拥有任何其他长度的数组一样。我们不能。数组删除问题依然存在。

- 2. 你会如何修复这个问题？请考虑尽可能多的选项，包括适配器模式、有问题构造的替代方案以及 auto_ptr 的替代方案。

有几种选择（有些好，有些不好）。以下是四种：

### 选项 1：自行实现 auto_array

这听起来可能既容易又困难。

### 选项 1 (a)：... 通过从 auto_ptr 派生（得分：0 / 10）

主意不好。例如，你会发现复制所有所有权和辅助类语义非常有趣。这可能只有真正的大师才会尝试，但真正的大师永远不会尝试，因为有更简单的方法。

- 优点：很少。
- 缺点：数不胜数。

### 选项 1 (b)：... 通过克隆 auto_ptr 代码（得分：8 / 10）

这里的想法是，从你的库中 auto_ptr 的实现中获取代码，将其克隆（重命名为 auto_array 或类似的名称），并将 delete 语句更改为 delete[] 语句。

- 优点：
  - a) 实现容易（一次性）。我们不需要手动编写自己的 auto_array，并且会自动保留 auto_ptr 的所有语义，这有助于避免给已经熟悉 auto_ptr 的未来维护程序员带来意外。
  - b) 没有显著的空间或时间开销。

- 缺点：
  - a) 难以维护。当你升级到新的编译器/库版本或更换编译器/库供应商时，你可能会希望小心地使你的 auto_array 与你的库中的 auto_ptr 保持同步。

### 选项 2：使用适配器模式（得分：7 / 10）

这个选项源于我在一次演讲后与 C++ World 与会者 Henrik Nordberg 的讨论。Henrik 对问题代码的第一反应是，是否编写一个适配器来使标准 auto_ptr 正确工作，而不是重写 auto_ptr 或使用其他东西，会是最简单的方法。这个想法有一些真正的优点，尽管缺点不多，但值得分析。

这里是想法。不要编写

```
auto_ptr<T> p2( new T[n] );
```

我们编写

```
auto_ptr< ArrDelAdapter<T> >
p2( new ArrDelAdapter<T>(new T[n]) );
```

其中 ArrDelAdapter（数组删除适配器）有一个接受 T* 的构造函数和一个对该指针调用 delete[] 的析构函数：

```
template<typename T>
class ArrDelAdapter {
public:
    ArrDelAdapter( T* p ) : p_(p) { }
    ~ArrDelAdapter() { delete[] p_; }
    // operators like "->" and "T*" and other helpers
private:
    T* p_;
};
```

由于只有一个 ArrDelAdapter<T> 对象，~auto_ptr() 中的单对象 delete 语句是没问题的。因为 ~ArrDelAdapter<T> 正确地对数组调用 delete[]，所以原始问题已解决。

当然，这可能不是世界上最优雅、最美丽的方法，但至少我们不必手动编写自己的 auto_array 模板！

- 优点：
  - a) 实现容易（初期）。我们不需要编写 auto_array。事实上，我们会自动保留 auto_ptr 的所有语义，这有助于避免给已经熟悉 auto_ptr 的未来维护程序员带来意外。

- 缺点：
  - a) 难以阅读。这个解决方案相当冗长。
  - b) （可能）难以使用。f 中稍后使用 p2 auto_ptr 值的任何代码都需要语法更改，而额外的间接寻址通常会使这些更改更加繁琐。
  - c) 会产生空间和时间开销。这段代码需要额外的空间来为每个数组存储所需的适配器对象。它还需要额外的时间，因为它执行了两倍的内存分配次数（可以通过使用重载的 operator new 来缓解），并且每次调用代码访问包含的数组时都会进行一次额外的间接寻址。

说了这么多，尽管在这种情况下其他替代方案证明更好，但我很高兴看到人们立即想到使用适配器模式。适配器模式适用范围广泛，是每个程序员都应该了解的核心模式之一。

> **指导原则**
> *了解并使用设计模式。*

关于选项 2，最后值得指出的是，编写

```
auto_ptr< ArrDelAdapter<T> >
p2( new ArrDelAdapter<T>(new T[n]) );
```

与编写

```
auto_ptr< vector<T> > p2( new vector<T>(n) );
```

差别不大。想一想这一点。例如，问问自己，“通过动态分配 vector，我能得到什么，而如果我只写 vector p2(n) 就得不到？”然后参见选项 4。

### 选项 3：用手动编写的异常处理逻辑替换 auto_ptr（得分：1 / 10）

函数 f() 使用 auto_ptr 进行自动清理，可能也是为了异常安全。相反，我们可以为 p2 数组放弃 auto_ptr，并手动编写自己的异常处理逻辑。

也就是说，不要编写：

```
auto_ptr<T> p2( new T[n] );
//
// ... more processing ...
//
```

我们编写类似这样的内容：

```
T* p2 = new T[n];
try {
//
// ... more processing
}
delete[] p2;
```

- 优点：
  - a) 易于使用。这个解决方案对使用 p2 的“更多处理”代码影响很小；可能只需要删除所有出现的 .get()。
  - b) 没有显著的空间或时间开销。

- 缺点：
  - a) 难以实现。这个解决方案可能涉及比上述内容更多的代码更改。原因是，虽然 p1 的 auto_ptr 无论函数如何退出都会自动清理 new T，但为了清理 p2，我们现在必须沿着可能退出函数的每条代码路径编写清理代码。例如，考虑“更多处理”包含更多分支的情况，其中一些分支以“return;”结束。
  - b) 脆弱。参见 (a)：我们是否在所有代码路径上都放置了正确的清理代码？
  - c) 难以阅读。参见 (a)：额外的清理逻辑可能会掩盖函数的正常逻辑。

### 选项 4：使用 vector 而不是数组（得分：9.5 / 10）

我们遇到的大多数问题都是由于使用 C 风格数组造成的。如果合适，而且几乎总是合适，那么使用 vector 而不是 C 风格数组会更好。毕竟，vector 存在于标准库中的一个主要原因，就是为 C 风格数组提供一个更安全、更易于使用的替代品！

所以不要编写：

```
auto_ptr<T> p2( new T[n] );
```

我们编写：

```
vector<T> p2( n );
```

- 优点：
  - a) 实现容易（初期）。我们仍然不需要编写 auto_array。
  - b) 易于阅读。熟悉标准容器的人（到现在应该是每个人！）会立即理解发生了什么。
  - c) 不那么脆弱。由于我们将内存管理的细节下沉，我们的代码通常会进一步简化。我们不需要管理 T 对象的缓冲区——那是 vector<T> 对象的工作。
  - d) 没有显著的空间或时间开销。

- 缺点：
  - a) 语法更改。f 中稍后使用 p2 auto_ptr 值的任何代码都需要语法更改，尽管这些更改会相当简单，不像选项 2 要求的那样剧烈。
  - b) （有时）可用性更改。如果你的 T 对象不可复构造且不可赋值，则无法实例化任何标准容器（包括 vector）的 T 对象。大多数类型既可复构造又可赋值。但如果它们不是，这个解决方案就不起作用。

请注意，按值传递或返回 vector 比按值传递或返回 auto_ptr 更费事。然而，我认为这个反对意见有些牵强，因为这是不公平的比较。如果你想达到同样的效果，只需传递 vector 的指针或引用即可。

![](img/f51baeab982efeb9138d200070538a86_196_0.png)

### 第 30 条：智能指针成员，第 1 部分：auto_ptr 的问题
难度：5

大多数 C++ 程序员都知道，对于带有指针成员的类需要特别小心。但是带有 auto_ptr 成员的类呢？我们能否通过设计专门用于类成员的智能指针类，为自己和用户带来更安全的生活？

- 1. 考虑以下类：

```
// Example 30-1
//
class X1
{
  // ...
}
```





```
private:
    Y* y_;
};
```

如果 X1 对象拥有其所指向的 Y 对象，为什么 X1 的作者不能使用编译器生成的析构函数、拷贝构造函数和拷贝赋值运算符？

- 2. 以下方法有哪些优点和缺点？

```
// Example 30-2
//
class X2
{
    // ...
private:
    auto_ptr<Y> y_;
};
```

## 解答

## 回顾：指针成员的问题

- 1. 考虑以下类：

```
// Example 30-1
//
class X1
{
    // ...
private:
    Y* y_;
};
```

如果 X1 对象拥有其所指向的 Y 对象，为什么 X1 的作者不能使用编译器生成的析构函数、拷贝构造函数和拷贝赋值运算符？

如果 X1 拥有其所指向的 Y，编译器生成的版本会做错事。首先，请注意，某个函数（可能是 X1 构造函数）必须创建所拥有的 Y 对象，并且必须有另一个函数（可能是析构函数 X1::~X1()）来删除它：

```
// Example 30-1(a): Ownership semantics.
//
{
    X1 a; // allocates a new Y object and points at it

    // ...
} // as a goes out of scope and is destroyed, it
// deletes the pointed-at Y
```

然后，使用默认的成员逐个拷贝构造会导致多个 X1 对象指向同一个 Y 对象，这会导致奇怪的结果，因为修改一个 X1 对象会改变另一个的状态，并且还会导致重复删除：

```
// Example 30-1(b): Sharing, and double delete.
{
X1 a; // allocates a new Y object and points at it
X1 b( a ); // b now points at the same Y object as a
// ... manipulating a and b modifies
// the same Y object ...
} // as b goes out of scope and is destroyed, it
// deletes the pointed-at Y... and so does a, oops
```

使用默认的成员逐个拷贝赋值也会导致多个 X1 对象指向同一个 Y 对象，这会导致相同的状态共享、相同的重复删除，并且作为额外的“福利”，当某些对象根本不被删除时，还会导致内存泄漏：

```
// Example 30-1(c): Sharing, double delete, plus leak.
{
X1 a; // allocates a new Y object and points at it
X1 b; // allocates a new Y object and points at it
b = a; // b now points at the same Y object as a,
// and no one points at the Y object that
// was created by b
// ... manipulating a and b modifies
// the same Y object ...
} // as b goes out of scope and is destroyed, it
// deletes the pointed-at Y... and so does a, oops
// the Y object allocated by b is never deleted
```

在其他代码中，我们通常采用良好的做法，即将裸指针封装在拥有它们并简化清理工作的管理器对象中。如果 Y 成员由这样的管理器对象持有，而不是由一个光秃秃的指针持有，那情况会好转吗？这引出了以下关键问题。

## auto_ptr 成员怎么样？

- 2. 以下方法有哪些优点和缺点？

```
// Example 30-2
//
class X2
{
  // ...
  private:
  auto_ptr<Y> y_;
};
```

这有一些好处，但对解决自动生成的拷贝构造和拷贝赋值函数会做错事的问题帮助不大。它只是让它们做不同的错事。

首先，如果 X2 有用户编写的构造函数，使它们异常安全会更容易，因为如果在构造函数中抛出异常，auto_ptr 会自动执行清理工作。然而，X2 的编写者仍然被迫分配他自己的 Y 对象，并在 auto_ptr 对象接管所有权之前，哪怕只是短暂地，用一个光秃秃的指针持有它。

接下来，自动生成的析构函数现在确实做对了事情。当 X2 对象超出作用域并被销毁时，auto_ptr<Y> 析构函数会自动通过删除所拥有的 Y 对象来执行清理工作。即便如此，这里有一个微妙的注意事项，它已经让我吃过一次亏了：如果你依赖自动生成的析构函数，那么该析构函数将在每个使用 X2 的翻译单元中定义。这意味着 Y 的定义必须对几乎任何使用 X2 的人可见。例如，如果 Y 是一个 Pimpl，而整个重点就是向 X2 的客户端隐藏 Y 的定义，那这就不太好了。因此，你可以依赖自动生成的析构函数，但前提是 Y 的完整定义随 X2 一起提供（例如，如果 x2.h 包含 y.h）：

```
// Example 30-2(a): Y must be defined.
//
X2 a; // allocates a new Y object and points at it
//
...
} // as a goes out of scope and is destroyed, it
// deletes the pointed-at Y, and this can only
// happen if the full definition of Y is available
```

如果你不想提供 Y 的定义，就必须显式编写 X2 析构函数，即使它是空的。

接下来，自动生成的拷贝构造函数不再会有示例 30-1(b) 中描述的重复删除问题。这是好消息。不太好的消息是，自动生成的版本引入了另一个问题——大盗窃。正在构建的 X2 对象会夺走被拷贝的 X2 对象所属的 Y，包括关于 Y 对象的所有知识。

```
// Example 30-2(b): Grand theft pointer.
//
X2 a; // allocates a new Y object and points at it
X2 b( a ); // b rips away a's Y object, leaving a's
           // y_ member with a null auto_ptr

// if a attempts to use its y_ member, it won't
// work; if you're lucky, the problem will manifest
// as an immediate crash, otherwise it will likely
// manifest as a difficult-to-diagnose intermittent
// failure
}
```

关于大盗窃唯一值得称道的地方，而且也不算什么，就是至少自动生成的 X2 拷贝构造函数会给出一些公平的警告，表明盗窃行为可能即将发生。为什么？因为它的签名将是 X2::X2( X2& )。请注意，它以非 const 引用方式获取参数。毕竟，auto_ptr 的拷贝构造函数就是这样做的，因此 X2 的自动生成版本也必须效仿。不过，这相当微妙，但至少它防止从 const X2 进行拷贝。

最后，自动生成的拷贝赋值运算符不再会有示例 30-1(c) 中描述的重复删除问题或泄漏问题。这是好消息。唉，同样，又有一些不太好的消息。同样的大盗窃发生了：被赋值的 X2 对象会夺走被赋值来源 X2 对象所属的 Y，包括关于 Y 对象的所有知识，并且此外，它（可能过早地）删除了它原本拥有的 Y 对象。

```
// Example 30-2(c): More grand theft pointer.
//
X2 a; // allocates a new Y object and points at it
X2 b; // allocates a new Y object and points at it
b = a; // b deletes its pointed-at Y, rips away
       // a's Y, and leaves a with a null auto_ptr
       // again

// as in Example 30-2(b), any attempts by a to use its
// y_ member will be disastrous
}
```

同样，至少偷窃行为被暗示了，因为自动生成的函数将被声明为 X2& X2::operator=( X2& )，从而宣传（尽管是在细则中，而不是头版大标题）操作数可以被修改。

总之，auto_ptr 确实带来了一些好处，特别是通过自动化构造函数和析构函数的清理工作。然而，它本身并未解决本例中的主要原始问题——即我们必须为 X2 编写自己的拷贝构造和拷贝赋值，或者如果对该类来说拷贝没有意义，就禁用它们。为此，我们可以使用更专门的东西来做得更好。

## ValuePtr 主题的变体

这一系列条目的核心在于开发一系列不断改进的 ValuePtr 模板版本，它比 auto_ptr 更适合上述类型的用途。

关于异常规范的说明：出于我在此不赘述的原因，异常规范并不像你想象的那么有用。另一方面，了解函数可能抛出哪些异常很重要，尤其是当已知它根本不抛出异常时，这提供了不抛异常保证。你不需要异常规范来记录行为，因此我将断言以下内容：

> 对于这两个条目中展示的每个 ValuePtr<T> 版本，所有成员函数都提供不抛异常保证，但从 ValuePtr<U>（其中 U 可能是 T）进行构造或赋值可能会抛出来自 T 构造函数的异常。

现在让我们在条目 31 中深入探讨核心内容。

### 条目 31：智能指针成员，第 2 部分：迈向 ValuePtr

我们能否通过设计专门用于类成员的智能指针类，为自己和用户带来更安全的生活？

- 1. 编写一个合适的 ValuePtr 模板，其用法如下所示：

```
// Example 31-1
//
// class X
// {
//   ...
private:
  ValuePtr<Y> y_;
// };
```





## SOLUTION

## 一个简单的 ValuePtr：仅限严格所有权

- 1. 编写一个合适的 ValuePtr 模板，其用法如下所示：

```cpp
// Example 31-1
//
class X
{
    // ...
private:
    ValuePtr<Y> y_;
};
```

我们将考虑三种情况。在所有三种情况下，构造函数的优势仍然适用：清理工作是自动化的，X::X() 的编写者需要做的工作更少，以保证异常安全并避免构造函数失败导致的泄漏。² 同样，在所有三种情况下，析构函数的限制仍然适用：要么 Y 的完整定义必须随 X 一起提供，要么必须显式提供 X 的析构函数，即使它是空的。

以适应三种特定情况：

- a) 不允许复制和赋值 ValuePtr。

其实没什么复杂的：

```cpp
// Example 31-2(a): Simple case: ValuePtr without
// copying or assignment.
//
template<typename T>
```

- 2. 也有可能让 ValuePtr 本身执行所拥有的 Y 对象的构造，但出于清晰度考虑我将省略这一点，因为这基本上只是赋予 ValuePtr<Y> 与普通 Y 成员相同的值语义，从而引发一个问题：为什么不直接使用一个普通的旧式 Y 成员呢？

```cpp
class ValuePtr
{
public:
    explicit ValuePtr( T* p = 0 ) : p_( p ) { }
    ~ValuePtr() { delete p_; }
```

当然，必须有某种方式来访问指针，因此请添加类似以下的内容，它与 std::auto_ptr 类似：

```cpp
T& operator*() const { return *p_; }
T* operator->() const { return p_; }
```

我们还可能需要什么？对于许多智能指针类型，提供类似于 auto_ptr 的 reset() 和 release() 函数的额外设施是有意义的，以便用户可以随意更改 ValuePtr 所拥有的对象。乍一看，这样的设施似乎是个好主意，因为它们有助于 ValuePtr 作为类成员的预期目的和用法。例如，考虑条款 22 中的示例 22-2 和 22-3，其中类成员持有一个 Pimpl 指针，并且希望编写一个异常安全的赋值运算符。那么你需要一种在不复制所拥有对象的情况下交换 ValuePtr 的方法。但是，提供类似 reset() 和 release() 的函数不是正确的做法，因为它允许过多的操作。它将允许用户进行交换和异常安全所需的操作，但也会为许多其他（不需要的）选项敞开大门，这些选项不符合 ValuePtr 的目的，并且如果被滥用可能会引起问题。

那么该怎么办呢？与其提供过于通用的设施，不如充分了解你的需求，只提供你真正需要的设施：

```cpp
void Swap( ValuePtr& other ) { swap( p_, other.p_ ); }
private:
    T* p_;
// no copying
ValuePtr& operator=( const ValuePtr& );
};
```

我们获取指针的所有权，并在之后将其删除。我们处理空指针的情况，并且通过将复制和赋值声明为私有且不定义它们，以通常的方式专门禁用它们。构造函数是显式的，这是良好的做法，可以避免隐式转换，而 ValuePtr 的预期受众从不需要隐式转换。这部分相当直接，但接下来的步骤有一些微妙之处。

## 复制构造和复制赋值

- b) 允许复制和赋值 ValuePtr，并具有使用 Y 的复制构造函数创建所拥有的 Y 对象副本的语义。

以下是一种编写方法，它满足要求但不如它可能的那样通用。它与示例 31-2(a) 相同，但定义了复制构造和复制赋值：

```cpp
// Example 31-2(b): ValuePtr with copying and
// assignment, take 1.
//
template<typename T>
class ValuePtr
{
public:
    explicit ValuePtr( T* p = 0 ) : p_( p ) { }
    ~ValuePtr() { delete p_; }
    T& operator*() const { return *p_; }
    T* operator->() const { return p_; }
    void Swap( ValuePtr& other ) { swap( p_, other.p_ ); }
//--- new code begin ---------------------------------------
    ValuePtr( const ValuePtr& other )
    : p_( other.p_ ? new T( *other.p_ ) : 0 ) { }
```

请注意，检查 other 的指针是否为空很重要。但是，由于 operator=() 现在是通过复制构造实现的，我们只需要在一个地方放置检查。

```cpp
    ValuePtr& operator=( const ValuePtr& other )
    {
        ValuePtr temp( other );
        Swap( temp );
        return *this;
    }
//--- new code end ---------------------------------------
```

```cpp
private:
    T* p_;
};
```

这满足了所述要求，因为在预期用法中，没有一种情况是我们将从管理除 T 以外的任何类型的 ValuePtr 进行复制或赋值。如果我们只需要知道将来永远只需要这些，那也没问题。但是，每当我们设计一个类时，我们至少应该考虑为可扩展性进行设计，如果这不会带来太多额外工作，并且未来可能使用户更有用。

同时，我们需要将这种“为可重用性设计”与过度设计的危险平衡起来——即为简单问题提供过于复杂的解决方案。这引出了下一点。

## 模板化构造和模板化赋值

一个需要考虑的问题是：如果我们希望将来允许在不同类型的 ValuePtr 之间进行赋值，那么示例 31-2(b) 代码的影响是什么？也就是说，如果 X 可转换为 Y，我们希望能够将 ValuePtr<X> 复制或赋值给 ValuePtr<Y>。

结果表明，影响很小。复制构造函数和复制赋值运算符，只需在前面添加 template<typename U> 并接受类型为 ValuePtr<U>& 的参数，即可制作模板版本，如下所示：

```cpp
// Example 31-2(c): ValuePtr with copying and
// assignment, take 2.
//
template<typename T>
class ValuePtr
{
public:
    explicit ValuePtr( T* p = 0 ) : p_( p ) { }
    ~ValuePtr() { delete p_; }
    T& operator*() const { return *p_; }
    T* operator->() const { return p_; }
    void Swap( ValuePtr& other ) { swap( p_, other.p_ ); }
    ValuePtr( const ValuePtr& other )
    : p_( other.p_ ? new T( *other.p_ ) : 0 ) { }
    ValuePtr& operator=( const ValuePtr& other )
    {
        ValuePtr temp( other );
        Swap( temp );
        return *this;
    }
//--- new code begin ---------------------------------
    template<typename U>
    ValuePtr( const ValuePtr<U>& other )
    : p_( other.p_ ? new T( *other.p_ ) : 0 ) { }
    template<typename U>
    ValuePtr& operator=( const ValuePtr<U>& other )
    {
        ValuePtr temp( other );
        Swap( temp );
        return *this;
    }

private:
    template< typename U > friend class ValuePtr;
    //--- new code end ----------------------------------------

    T* p_;
};
```

你注意到我们避免的陷阱了吗？我们仍然需要编写非模板形式的复制和赋值，以抑制自动生成的版本，因为模板构造函数永远不是复制构造函数，模板赋值运算符永远不是复制赋值运算符。有关此问题的更多信息，请参见 _Exceptional C++_ [Sutter00] 第 5 条。

仍然有一个微妙的注意事项，但幸运的是这不是什么大问题。我认为这甚至不是我们作为 ValuePtr 作者的责任。注意事项如下：无论是模板化还是非模板化的复制和赋值函数，源对象 other 仍然可能持有指向派生类型的指针，在这种情况下我们会发生切片。例如：

```cpp
class A {};
class B : public A {};
class C : public B {};

ValuePtr<A> a1( new B );
ValuePtr<B> b1( new C );

// calls copy constructor, slices
ValuePtr<A> a2( a1 );

// calls templated constructor, slices
ValuePtr<A> a3( b1 );

// calls copy assignment, slices
a2 = a1;

// calls templated assignment, slices
a3 = b1;
```

我指出这一点，因为这是一种不应该忘记在 ValuePtr 文档中写出的事情，以警告用户，最好放在一个“不要这样做”的部分中。作为 ValuePtr 的作者，我们在代码中能做的来阻止这种滥用的事情不多。

那么问题 1(b) 的正确解决方案是什么，示例 31-2(b) 还是示例 31-2(c)？两者都是好的解决方案，这实际上是一个基于你在平衡设计可重用性和避免过度设计方面经验的判断。我设想，极简主义设计的拥护者会自动使用 2(b)，因为它足以 sat-



满足最低要求。我也可以想象这样的情况：ValuePtr 位于一个由某个团队编写并由多个不同团队共享的库中，而 (c) 最终将通过重用和防止重复造轮子来节省整体开发工作量。

## 使用 Traits 增加可扩展性

但如果 Y 有一个虚拟 Clone() 方法呢？它可能看起来是从工厂或某个派生类型的 new 表达式中获取的。正如我们已经看到的，在这种情况下，拥有的 Y 对象可能根本不是 Y 对象，而是 Y 的某个派生类型，将其当作 Y 类型来复制最好的情况会导致对象切片，最坏的情况会使其无法使用。处理此类情况的常用技术是让 Y 提供一个特殊的虚拟 Clone() 成员函数，即使不知道所指向对象的完整类型，也可以制作完整的副本。

如果有人想使用 ValuePtr 来持有这样的对象，而该对象只能使用非拷贝构造函数的函数来复制，那该怎么办？这就是我们最后一个问题的要点。

- c) 允许复制和赋值 ValuePtr，其语义是创建所拥有 Y 对象的副本，如果存在虚拟 Y::Clone() 方法则使用该方法，否则使用 Y 的拷贝构造函数。

在 ValuePtr 模板中，我们不知道所包含的 T 类型到底是什么；我们不知道它是否有一个虚拟 Clone() 函数。因此，我们不知道复制它的正确方法。或者说，我们真的不知道吗？

一个解决方案是应用 C++ 标准库本身广泛使用的一种技术，即 traits。（关于 traits 的更多信息，请参见第 4 条。）要实现基于 traits 的方法，让我们先稍微修改一下示例 31-2(c) 以消除一些冗余。你会注意到，模板构造函数和拷贝构造函数都需要检查源是否已满。让我们把所有这些工作放在一个地方，并创建一个单独的 CreateFrom() 函数来构建新的 T 对象。稍后，我们还会看到这样做的另一个原因。

```cpp
// Example 31-2(d): ValuePtr with copying and
// assignment, Example 31-2(c) with a little
// factoring.
//
template<typename T>
class ValuePtr
{
public:
    explicit ValuePtr( T* p = 0 ) : p_( p ) {}
    ~ValuePtr() { delete p_; }

    T& operator*() const { return *p_; }

    T* operator->() const { return p_; }

    void Swap( ValuePtr& other ) { swap( p_, other.p_ ); }

    ValuePtr( const ValuePtr& other )
        : p_( CreateFrom( other.p_ ) ) { } // changed

    ValuePtr& operator=( const ValuePtr& other )
    {
        ValuePtr temp( other );
        Swap( temp );
        return *this;
    }

    template<typename U>
    ValuePtr( const ValuePtr<U>& other )
        : p_( CreateFrom( other.p_ ) ) { } // changed

    template<typename U>
    ValuePtr& operator=( const ValuePtr<U>& other )
    {
        ValuePtr temp( other );
        Swap( temp );
        return *this;
    }

private:
    //--- new code begin ---------------------------
    template<typename U>
    T* CreateFrom( const U* p ) const
    {
        return p ? new T( *p ) : 0;
    }
    //--- new code end -----------------------------

    template<typename U> friend class ValuePtr;

    T* p_;
};
```

现在，CreateFrom() 为我们提供了一个很好的钩子，用于封装关于复制 T 的不同方式的所有知识。

## 应用 Traits

现在我们可以使用类似下面的方法来应用 traits 技术。请注意，这不是应用 traits 的唯一方式。除了 traits 之外，还有其他方法来处理复制 T 的不同方式。我选择使用一个带有单个静态 Clone() 成员的 traits 类模板，该成员调用执行实际克隆所需的任何内容，可以将其视为一个适配器。这遵循 char_traits 的风格，例如，basic_string 只是将定义字符处理策略的工作委托给 traits 类。（或者，例如，traits 类可以提供 typedef 和其他辅助工具，以便 ValuePtr 模板可以弄清楚该做什么，但仍然需要自己去做。我不喜欢那样，因为感觉像是不必要的责任划分。对于这么简单的事情，为什么要一个地方弄清楚该做什么，而另一个地方去实际做呢？）

```cpp
template<typename T>
class ValuePtr
{
  // ...
};

template<typename U>
T* CreateFrom( const U* p ) const
{
  // the "Do the Right Thing" fix... but how?
  return p ? VPTraits<U>::Clone( p ) : 0;
};
```

我们希望 VPTraits 是一个执行实际克隆工作的模板，其中主模板的 Clone() 实现使用 U 的拷贝构造函数。两点说明：首先，由于 ValuePtr 负责空指针检查，VPTraits::Clone() 不需要执行此操作；其次，如果 T 和 U 不同，此函数只有在 U* 可转换为 T* 时才能编译，以便在 T 为 Base 且 U 为 Derived 时正确处理多态情况。

```cpp
template<typename T>
class VPTraits
{
public:
  static T* Clone( const T* p ) { return new T( *p ); }
};
```

然后，对于任何不想使用拷贝构造的给定 Y，VPTraits 专门化如下。例如，假设某个 Y 有一个虚拟 Y* CloneMe() 函数，某个 Z 有一个虚拟 void CopyTo( Z& ) 函数。然后对 VPTraits<Y> 进行专门化，以让该函数执行克隆：

```cpp
// The most work any user has to do, and it only
// needs to be done once, in one place:
template<>
class VPTraits<Y>
{
public:
  static Y* Clone( const Y* p )
  { return p->CloneMe(); }
};
template<>
class VPTraits<Z>
{
public:
    static Z* Clone( const Z* p )
    { Z* z = new Z; p->CopyTo(*z); return z; }
};
```

这要好得多，因为设计是对修改关闭、对扩展开放的，并且它将适用于未来可能发明的任何风格和签名的 Clone()。Clone() 只需要以其认为合适的任何方式在底层创建对象，唯一可见的结果是指向新对象的指针——这是强封装的又一个好理由。

要将 ValuePtr 与一个在 ValuePtr 编写后几个世纪才发明、其作者早已化为尘土的全新类型 Y 一起使用，Y 的第四千年的用户（或作者）只需一次性专门化 VPTraits，然后在她的代码中随处使用 ValuePtr<T>。这非常简单。而且，如果 Y 没有虚拟 Clone() 函数，Y 的用户（或作者）甚至不需要做那件事，可以直接毫无代价地使用 ValuePtr。

简短的结语：既然 VPTraits 只有一个静态函数模板，为什么要把它做成类模板，而不是仅仅做成函数模板呢？主要动机是出于封装（特别是更好的名称管理）和可扩展性的考虑。我们希望避免用自由函数弄乱全局命名空间。函数模板可以放在 ValuePtr 本身所在的任何命名空间的命名空间作用域中。但即便如此，这也会将其与 ValuePtr 更紧密地耦合，而不是与该命名空间中的其他代码一起使用。Clone() 函数模板可能是我们今天需要的唯一一种 trait，但如果明天需要新的 trait 呢？如果额外的 traits 是函数，我们否则将不得不继续用额外的自由函数弄乱东西。但如果额外的 traits 是 typedef 甚至是类类型呢？VPTraits 为我们提供了一个封装所有这些内容的好地方。

## 带有 Traits 的 ValuePtr

下面是一个结合了克隆 traits 的 ValuePtr 的代码，以及问题 3.3 中的所有先前要求。请注意，与示例 31-2(d) 唯一的区别是一个

- 3. 或者，也可以选择将一个 traits 对象作为额外的 ValuePtr 模板参数 Traits 提供，它默认为 VPTraits<T>，方式与 std::basic_string 相同。

```cpp
template<typename T, typename Traits = VPTraits<T>>
class ValuePtr { ... };
```

这样用户甚至可以在同一个程序中以各种方式拥有不同的 ValuePtr<T> 对象。这种额外的灵活性在这种情况下似乎不太有意义，所以我没有这样做——但要意识到这是可能的。





对 ValuePtr 进行一次单行修改，并添加一个带有单个简单函数的新模板。考虑到我们刚刚获得的所有灵活性，这就是我所说的最小影响。

```
template<typename T>
class VPTraits
{
static T* Clone( const T* p ) { return new T( *p ); }
};
```

```
template<typename T>
class ValuePtr
{
public:
explicit ValuePtr( T* p = 0 ) : p_( p ) { }
~ValuePtr() { delete p_; }
T& operator*() const { return *p_; }
T* operator->() const { return p_; }
void Swap( ValuePtr& other ) { swap( p_, other.p_ ); }
ValuePtr( const ValuePtr& other )
: p_( CreateFrom( other.p_ ) ) { }
ValuePtr& operator=( const ValuePtr& other )
{
ValuePtr temp( other );
Swap( temp );
return *this;
}
template<typename U>
ValuePtr( const ValuePtr<U>& other )
: p_( CreateFrom( other.p_ ) ) { }
template<typename U>
ValuePtr& operator=( const ValuePtr<U>& other )
{
ValuePtr temp( other );
Swap( temp );
return *this;
}
private:
template<typename U>
T* CreateFrom( const U* p ) const
{
    // --- new code begin -------------------------------------------
    // return p ? VPTraits<U>::Clone( p ) : 0;
    // --- new code end ---------------------------------------------
}

template< typename U > friend class ValuePtr;

T* p_;
};
```

## A 用法示例

下面是一个示例，展示了使用我们最终版本的 ValuePtr 的类中主要函数（构造、析构、复制和赋值）的典型实现，忽略更详细的问题，例如析构函数是否应该存在（或内联），这取决于 Y 是否已定义。

```
// Example 31-3: Sample usage of ValuePtr.

class X
{
public:
    X() : y_( new Y( "...%" ) ) { }

    ~X() { }

    X( const X& other ) : y_( new Y( *other.y_ ) ) { }

    void Swap( X& other ) { y_.Swap( other.y_ ); }

    X& operator=( const X& other )
    {
        X temp( other );
        Swap( temp );
        return *this;
    }

private:
    ValuePtr<Y> y_;
};
```

## 总结

我希望你从本条款中得到的一个启示是，在设计时始终要意识到可扩展性。

> 准则
> 默认情况下，优先设计为可复用。

在避免过度设计陷阱的同时，始终要有长远的眼光。你随时可以决定拒绝它，但始终要意识到它，这样从长远来看，你可以为自己以及所有将在未来多年里愉快地用自己的新类复用你的代码的感激用户节省时间和精力。

本页故意留空

## 自由函数和宏

本书的其他部分侧重于 C++ 对泛型编程和面向对象编程的强大支持。尽管如此，老式函数，甚至继承（可以说）自 C 语言的宏设施，也有其存在的价值。

你是否使用过支持嵌套函数的语言？如果有，你可能会想知道在 C++ 中尝试获得相同效果是否可能或值得，你可以在第 33 条中找到答案。预处理器宏有什么用，尽管大多数时候它们可能十分有害？请转到第 34 条和第 35 条，了解这些答案及更多内容。

但首先，有一种类似“机器”的编程结构，在许多应用领域都非常有用，并且在现实世界的系统中频繁出现。从语言角度来看，这种结构往往使得编写返回指向自身的指针的函数变得可取！这种编程结构是什么，我们如何编写这种看起来奇怪的递归函数声明？请转到第 32 条了解答案。

### 第 32 条：递归声明 难度：6

> 你能编写一个返回自身指针的函数吗？如果可以，你为什么想这样做？

- 1. 什么是函数指针？如何使用它？
- 2. 假设可以编写一个能够返回自身指针的函数。该函数同样可以返回任何与其具有相同签名的函数的指针。这在什么情况下可能有用？请解释。
- 3. 是否可以编写一个返回自身指针的函数 F()？它应该能以以下自然方式使用：

```
// Example 32-3
//
// FuncPtr is a typedef for a pointer to a
// function with the same signature as f()
//
FuncPtr p = f(); // executes f()
(*p)(); // executes f()
```

如果可能，请演示如何实现。如果不可能，请解释原因。

## 解答

## 函数指针：回顾

### 1. 什么是函数指针？如何使用它？

正如指向对象的指针允许你动态地指向给定类型的对象一样，指向函数的指针允许你动态地指向具有给定签名的函数。例如：

```
// Example 32-1
//
// Create a typedef called FPDoubleInt for a function
// signature that takes a double and returns an int.
//
typedef int (*FPDoubleInt)( double );

// Use it.
int f( double ) { /* ... */ }
int g( double ) { /* ... */ }
int h( double ) { /* ... */ }

FPDoubleInt fp;
fp = f; // calls f()
fp( 1.1 ); // calls f()
fp = g; // calls g()
fp( 2.2 );
fp = h; // calls h()
fp( 3.14 ); // calls h()
```

当恰当地应用时，函数指针可以提供显著的运行时灵活性。例如，标准 C 函数 qsort() 接受一个指向具有给定签名的比较函数的指针，这允许调用代码通过提供自定义比较函数来扩展 qsort() 的行为。

## 状态机简述

2. 假设可以编写一个能够返回自身指针的函数。该函数同样可以返回任何与其具有相同签名的函数的指针。这在什么情况下可能有用？请解释。

脑海中浮现出许多情况，但一个常见的例子是在实现状态机时。

简而言之，状态机由一组可能的状态以及这些状态之间的一组合法转换组成。例如，一个简单的状态机可能如图 6 所示。

当我们处于 Start 状态时，如果收到输入 a，则转换到状态 S2；否则，如果收到输入 be，则转换到状态 Stop。在 Start 状态中，任何其他输入都是非法的。在 S2 状态中，如果收到输入 see，则转换到状态 Stop；在 S2 状态中，任何其他输入都是非法的。对于这个状态机，只有两个有效的输入流：be 和 asee。

要实现状态机，有时只需将每个状态作为一个函数即可。所有状态函数都具有相同的签名，并且每个函数都返回一个指向下一个要调用的函数（状态）的指针。例如，下面是一个过度简化的代码片段，用以说明这个想法。

```
// Example 32-2
//
StatePtr Start( const string& input );
StatePtr S2 ( const string& input );
StatePtr Stop( const string& input ); // error state
StatePtr Error( const string& input ); // error state
```

![](img/f51baeab982efeb9138d200070538a86_217_0.png)

图 6：一个示例状态机。

```
StatePtr Start( const string& input )
{
    if( input == "a" )
    {
        return S2;
    }
    else if( input == "be" )
    {
        return Stop;
    }
    else
    {
        return Error;
    }
}
```

有关状态机及其用途的更多信息，请参阅你喜欢的计算机科学教材。
当然，上述代码没有说明 StatePtr 是什么，并且不一定明显应该如何定义它。这自然引出了最后一个问题。

## 函数如何返回自身的指针？

3. 是否可以编写一个返回自身指针的函数 f()？它应该能以以下自然方式使用：

```
// Example 32-3
//
// FuncPtr is a typedef for a pointer to a
// function with the same signature as f()
//
FuncPtr p = f(); // executes f()
(*p)(); // executes f()
```

如果可能，请演示如何实现。如果不可能，请解释原因。

是的，这是可能的，但并不明显。

例如，有人可能会先尝试直接使用 typedef，编写如下所示的代码：

```
// Example 32-3(a): Naïve attempt (doesn't work)
//
typedef FuncPtr (*FuncPtr)(); // error
```

唉，这种递归 typedef 是不允许的。有些人认为类型系统只是碍事，试图通过向 void* 强制转换和从 void* 强制转换来绕过类型系统这个“麻烦”：

```
// Example 32-3(b): A nonstandard and nonportable hack
//
typedef void* (*FuncPtr)();

void* f() { return (void*)f; } // cast to void*
```





FuncPtr p = (FuncPtr)(f()); // cast from void*
p();

这不是一个解决方案，因为它不满足问题的标准。更糟的是，它很危险，因为它故意击破了类型系统；它很麻烦，因为它迫使 f() 的所有用户都写强制转换。最糟糕的是，示例 32-3(b) 不被标准支持。虽然 void* 被保证足够大以容纳任何对象指针的值，但它不被保证适合容纳函数指针。在某些平台上，函数指针比对象指针大。即使像示例 32-3(b) 这样的代码在你今天使用的编译器上碰巧能工作，它也不可移植，可能无法在另一个编译器上工作，甚至无法在你当前编译器的下一个版本上工作。

当然，绕过这个问题的一种方法是，与其转换为简单的 void*，不如转换为另一种函数指针类型，再转换回来：

```
// Example 32-3(c): Standard and portable,
// but nonetheless still a hack
//
typedef void (*VoidFuncPtr)();
typedef VoidFuncPtr (*FuncPtr)();

VoidFuncPtr f() { return (VoidFuncPtr)f; // cast to VoidFuncPtr }

FuncPtr p = (FuncPtr)f(); // cast from VoidFuncPtr
p();
```

这段代码在技术上是合法的，但它几乎拥有示例 32-3(b) 的所有主要缺点。它是一个危险的 hack，因为它故意击破了类型系统。它通过要求所有 f() 的用户写强制转换，给他们带来了不可接受的负担。而且，当然，它仍然根本不是一个真正的解决方案，因为它不满足问题的要求。

我们真的就不能做得更好吗？

## 一种正确且可移植的方法

幸运的是，我们可以以完全类型安全且可移植的方式，实现问题 #3 所要求的预期效果，而无需依赖非标准代码或类型不安全的强制转换。做到这一点的方法是，以代理类的形式添加一个间接层，该代理类接受所需的指针类型，并具有向该类型的隐式转换。

```
// Example 32-3(d): A correct solution
//
class FuncPtr_;
typedef FuncPtr_ (*FuncPtr)();

class FuncPtr_
{
public:
    FuncPtr_( FuncPtr p ) : p_( p ) {}
    operator FuncPtr() { return p_; }
private:
    FuncPtr p_;
};
```

现在我们可以自然地声明、定义和使用 f() 了：

```
FuncPtr_ f() { return f; } // natural return syntax

int main()
{
    FuncPtr p = f(); // natural usage syntax
    p();
}
```

这个解决方案有三个主要优点：

- 1. 它按要求解决了问题。更棒的是，它是类型安全且可移植的。
- 2. 其机制是透明的。你为调用者/用户获得自然语法，也为函数自身的 "return myname;" 语句获得自然语法。
- 3. 它可能几乎没有开销。在现代编译器上，带有存储和函数的代理类应该会内联并优化掉，什么都不剩。

## 尾声

通常，像这样的专用 FuncPtr_ 代理类（它包含某个旧对象，并不太在意其类型）就呼唤着被模板化为通用的 Holder 代理。不幸的是，你不能直接对上面的 FuncPtr_ 类进行模板化，因为那样的话 typedef 就得长成下面这样，

```
typedef Holder<FuncPtr> (*FuncPtr)();
```

这是自引用的。

### 条目 33：模拟嵌套函数 难度：5

C++ 有嵌套类，但没有嵌套函数。嵌套函数在什么情况下有用，并且可以在 C++ 中模拟吗？

- 1. 什么是嵌套类？为什么它可能有用？
- 2. 什么是局部类？为什么它可能有用？

- 3. C++ 不支持嵌套函数。也就是说，我们不能写类似下面这样的代码

```
// Example 33-3
// int f( int i )
// {
//     int j = i*2;
//
//     int g( int k ) // not valid C++
//     {
//         return j*k;
//     }
//
//     j += 4;
//
//     return g( 3 );
// }
```

演示如何在标准 C++ 中实现相同的效果，并展示如何将解决方案推广。

## 解答

## 回顾：嵌套类和局部类

C++ 提供了许多用于信息隐藏和依赖管理的有用工具。在回顾嵌套类和局部类时，不要过于纠结于语法和语义。相反，应关注这些特性如何用于编写健壮、可维护的代码，并表达良好的面向对象设计——即偏好弱耦合和强内聚的设计。

- 1. 什么是嵌套类？为什么它可能有用？

嵌套类是封装在另一个类作用域内的类。例如：

```
// Example 33-1: Nested class
//
// class OuterClass
// {
/*...public, protected, or private...*/
    class NestedClass
    { // ...
    };
// ...
};
```

### 2. 什么是局部类？为什么它可能有用？

局部类是在函数作用域内定义的类——任何函数，无论是成员函数还是自由函数。例如：

```
// Example 33-2: Local class
//
int f()
{
    class LocalClass
    {
        // ...
    }; // ...

    // ...
}
```

与嵌套类一样，局部类也可以是管理代码依赖的有用工具。在示例 33-2 中，只有 f() 本身的代码知道 LocalClass 并能够使用它。当 LocalClass 例如是 f() 的内部实现细节，绝不应向其他代码公开时，这很有用。

你可以在大多数可以使用非局部类的地方使用局部类，但有一个主要限制需要牢记。局部且未命名的类不能用作模板参数。来自 C++ 标准 [C++98] 第 14.3.1.2 节：

> 局部类型、无链接的类型、未命名的类型或由这些类型中的任何一种组合而成的类型，不得用作模板类型参数的模板实参。[示例：

```
template<class T>
class X { /* ... */ };
void f()
{
    struct S { /* ... */ };
    X<S> x3; // error: local type used as
             // template-argument
    X<S*> x4; // error: pointer to local type
}
} // used as template-argument
[-end example]
```

嵌套类和局部类都是 C++ 用于信息隐藏和依赖管理的众多有用工具之一。

## 嵌套函数：概述

一些语言（但不是 C++）允许嵌套函数，它们与嵌套类有相似之处。嵌套函数定义在另一个函数（“封闭函数”）内部，使得：

- 嵌套函数可以访问封闭函数的变量；并且
- 嵌套函数是封闭函数的局部——也就是说，除非封闭函数给你一个指向嵌套函数的指针，否则它不能从其他地方调用。

正如嵌套类因为有助于控制类的可见性而有用一样，嵌套函数因为有助于控制函数的可见性而有用。

C++ 没有嵌套函数。但我们能获得相同的效果吗？这引出了以下关键问题。

- 3. C++ 不支持嵌套函数。也就是说，我们不能写类似下面这样的代码

```
// Example 33-3
//
int f( int i )
{
    int j = i*2;

    int g( int k ) // not valid C++
    {
        return j*k;
    }

    j += 4;
    return g( 3 );
}
```

演示如何在标准 C++ 中实现相同的效果，并展示如何将解决方案推广。

是的，这是可能的，只需少量代码重组和一个小限制。

基本思路是将函数转换为函数对象。这次讨论，不出所料，也将很好地说明函数对象的一些强大之处。





## 在 C++ 中模拟嵌套函数的尝试

要解决类似问题 #3 的问题，大多数人首先会尝试如下做法：

```cpp
// Example 33-3(a): Naive "local function object"
// approach (doesn't work)
//
int f( int i )
{
    int j = i*2;

    class g_
    {
    public:
        int operator()( int k )
        {
            return j*k; // error: j isn't accessible
        }
    } g;

    j += 4;

    return g( 3 );
}
```

在示例 33-3(a) 中，想法是将函数封装在局部类中，并通过函数对象调用该函数。

这是个不错的想法，但出于一个简单的原因行不通：局部类对象无法访问封闭函数的变量。

“，”有人可能会说，“我们为什么不直接给局部类提供指向函数中所有变量的指针或引用呢？”的确，这通常是下一次尝试。

```cpp
// Example 33-3(b): Naive "local function object plus
// references to variables" approach (complex,
// fragile)
//
int f( int i )
{
    int j = i*2;

    class g_
    {
    public:
        g_( int& j ) : j_( j ) {}

        int operator()( int k )
        {
            return j_*k; // access j via a reference
        }

    private:
        int& j_;
    } g( j );
    j += 4;
    return g( 3 );
}
```

好吧，我不得不承认这“能用”——但也只能勉强算能用。这个解决方案很脆弱，难以扩展，完全可以被视为一种 hack。例如，仅仅为了添加一个新变量就需要进行四处更改：

- a) 添加变量；
- b) 为 g_ 添加相应的私有引用；
- c) 为 g_ 添加相应的构造函数参数，以及
- d) 为 g_::g_() 添加相应的初始化。

这不太易于维护。它也不容易扩展到多个局部函数。我们不能做得更好吗？

## 一个稍微改进的解决方案

我们可以通过将变量本身移入局部类来做得更好。

```cpp
// Example 33-3(c): A better solution
//
// f( int i )
{
    class g_
    {
    public:
        int j;

        int operator()( int k )
        {
            return j+k;
        }
    } g;

    g.j = i*2;
    g.j += 4;
    return g( 3 );
}
```

这是一个坚实的进步。现在 g_ 不需要指针或引用数据成员来指向外部数据；它不需要构造函数；而且一切都更加自然。还要注意，该技术现在可以扩展到任意数量的局部函数，所以让我们稍微疯狂一点，添加一些名为 x()、y() 和 z() 的局部函数，顺便，为什么不把 g_ 本身重命名为更能说明局部类实际作用的名称呢？

```cpp
// Example 33-3(d): Nearly there!
//
// f( int i )
{
    // Define a local class that wraps all
    // local data and functions.
    //
    // class Local_
    class Local_
    {
    public:
        int j;

        // All local functions go here:
        // int g( int k )
        int g( int k )
        {
            return j+k;
        }
        void x() { /* ... */ }
        void y() { /* ... */ }
        void z() { /* ... */ }
    } local;

    local.j = i*2;
    local.j += 4;

    local.x();
    local.y();
    local.z();

    return local.g( 3 );
}
```

这仍然存在一个问题：当你需要使用非默认初始化来初始化 j 时，你不得不向局部类添加一个笨拙的构造函数，仅仅是为了传递初始化值。原始问题试图将 j 初始化为 i*2 的值。在这里，我们不得不先创建 j 然后再赋值，这并不完全是一回事，对于更复杂的类型来说可能会很困难。

## 一个完整的解决方案

如果你不需要 f 本身是一个真正的函数（例如，如果你不获取其指针），你可以将整个东西转换为一个函数对象，并顺便优雅地支持非默认初始化。

```cpp
// Example 33-3(e): A complete and nicely
// extensible solution
// class f
{
  int retval; // f's "return value"
  int j;
  int g(int k) { return j + k; };
  void x() { /* ... */ }
  void y() { /* ... */ }
  void z() { /* ... */ }

public:
  f( int i ) : j( i*2 ) // original function, now a constructor
  {
    j += 4;
    x();
    y();
    z();
    retval = g( 3 );
  }
  operator int() const // returning the result
  {
    return retval;
  }
};
```

为了简洁，代码以内联形式显示，但所有私有成员也可以隐藏在 Pimpl 之后，从而获得与原始简单函数相同的接口与实现完全分离的效果。

请注意，这种方法很容易扩展到成员函数。例如，假设 f() 是一个成员函数而不是自由函数，我们希望在 f() 内部编写一个嵌套函数 g()，如下所示：

```cpp
// Example 33-4: This isn't legal C++, but it
// illustrates what we want: a local function
// inside a member function
class C
{
  int data_;
public:
  int f( int i )
  {
    // a hypothetical nested function
    int g( int i ) { return data_ + i; }
    return g( data_ + i*2 );
  }
};
```

我们可以通过将 f() 转换为一个类来表达这一点，如示例 33-3(e) 所示，不同之处在于，在示例 33-3(e) 中该类位于全局作用域，而现在它是一个嵌套类，并通过一个透传辅助函数访问。

```cpp
// Example 33-4(a): The complete and nicely
// extensible solution, now applied to a
// member function
//
class C
{
    int data_;
    friend class C_f;
public:
    int f( int i );
};

class C_f
{
    C* self;
    int retval;
    int g( int i ) { return self->data_ + i; }

public:
    C_f( C* c, int i ) : self( c )
    {
        retval = g( self->data_ + i*2 );
    }

    operator int() const { return retval; }
};

int C::f( int i ) { return C_f( this, i ); }
```

## 总结

上述示例 33-3(e) 和 33-4(a) 中说明的这种方法模拟了局部函数的大多数特性，并且可以轻松扩展到任意数量的局部函数。其主要弱点在于它要求所有变量都在“函数”开始处定义，并且不（轻松地）允许我们在靠近首次使用点的位置声明变量。它比编写局部函数更加繁琐，并且显然是对语言限制的一种变通方法。但归根结底，它还不错，并且展示了函数对象相对于普通函数所固有的某些能力。

本条目的目的不仅仅是了解在 C++ 中拥有局部函数可能有多好。目的，一如既往，是设定一个特定的设计问题，探索解决它的替代方法，并权衡解决方案以选择最佳工程选项。在此过程中，我们还尝试了各种 C++ 特性，并通过使用了解了函数对象有用之处。

在设计程序时，应尽可能追求简单和优雅。上述一些中间解决方案或许“能用”，但绝不应该出现在生产代码中。它们复杂、难以理解，因此难以维护且维护成本高昂。

> **准则**
> 追求清晰。避免复杂设计。杜绝晦涩。

更简单的设计更容易编码和测试。避免复杂的解决方案，它们几乎肯定脆弱且更难理解和维护。在小心避免过度设计陷阱的同时，要认识到，即使想出一个明智的简单设计需要花费一点额外的前期时间，长期的好处通常也会让这段时间物有所值。现在投入一点时间，通常意味着以后能节省更多时间。而且大多数人会同意，以后的“更多时间”最好是在小屋里和家人共度，而不是在炙热的键盘前苦苦挣扎，试图在一团乱麻的复杂代码中找出最后几个 bug。

### 条目 34：预处理器宏 难度：4

> *预处理器宏是 C++ 从 C 继承下来的遗产。本条目探讨它们在现代 C++ 体系中是否仍然相关。*

在有重载和类型安全模板等灵活特性可用的情况下，C++ 程序员为什么还要编写像“#define”这样的预处理器指令呢？

## 解决方案

C++ 特性通常，但并非总是，消除了使用 #define 的必要。例如，“const int c = 42;”优于“#define c 42”，因为它提供了类型安全，并避免了意外的预处理器编辑，等等。

然而，仍然有几个充分的理由来编写 #define。

### 1. 头文件保护

这是防止多次包含头文件的常用技巧。

```cpp
#ifndef MYPROG_X_H
#define MYPROG_X_H
```



```
// ... the rest of the header file x.h goes here...
#endif
```

## 2. 访问预处理器特性

在诊断代码中插入行号和构建宏之类的内容通常很有用。做到这一点的简单方法是使用预定义的标准宏，例如 __FILE__、__LINE__、__DATE__ 和 __TIME__。出于相同及其他原因，使用字符串化和令牌粘贴预处理器运算符（#和 ##）通常也很有用。

## 3. 在编译时选择代码（或特定于构建的代码）

这是预处理器的一个重要用途类别，尽管常被滥用。虽然我绝非预处理器魔法的拥护者，但有些事情用其他方式做得同样好，甚至根本做不到。

### a) 调试代码

有时，你希望构建带有某些“额外”代码片段（通常是调试信息）的系统，有时则不希望。

```
void f()
{
#ifdef MY_DEBUG
    cerr << "some trace logging" << endl;
#endif
    // ... the rest of f() goes here...
}
```

不过，这段代码的问题在于，我们实际上拥有的是两个不同的程序。当定义了 MY_DEBUG 进行编译时，我们得到包含向 cerr 输出的源代码，编译器也会检查该行的语法和语义。当未定义 MY_DEBUG 进行编译时，我们得到一个不包含向 cerr 输出的不同程序，编译器无法验证被排除代码的正确性。

通常，使用条件表达式比使用 #define 更好。

```
void f()
{
    if ( MY_DEBUG )
    {
        cerr << "some trace logging" << endl;
    }
}
```

```
// ... the rest of f() goes here...
}
```

这样，只需编译和测试一个程序，编译器可以验证所有代码，并且如果 MY_DEBUG 为假，编译器可以轻松消除不可达代码。

### b) 特定于平台的代码

通常，使用工厂模式处理特定于平台的代码是最好的，因为这种方法可以实现更好的代码组织和运行时灵活性。然而，有时差异太少，不足以证明工厂模式的合理性，而预处理器可以是切换可选代码的有用方式。

### c) 变体数据表示

常见的例子是，一个模块可能定义一组错误代码，外部用户应将其视为带注释的简单枚举，但模块内部应将其存储在映射中以便轻松查找。即：

```
// For outsiders
//
enum Error
{
    ERR_OK = 0,        // No error
    ERR_INVALID_PARAM = 1,  // <description>
    ...
};
```

```
// For the module's internal use
//
map<Error, const char*> lookup;
lookup.insert( make_pair( ERR_OK,
    (const char*)"No error" ) );
lookup.insert( make_pair( ERR_INVALID_PARAM,
    (const char*)"<description>" ) );
...
```

我们希望同时拥有这两种表示，而无需定义两次实际信息（代码/消息对）。借助宏魔法，我们可以简单地按如下方式编写错误列表，在编译时创建相应的结构：

```
ERR_ENTRY( ERR_OK,
    0, "No error" ),
ERR_ENTRY( ERR_INVALID_PARAM, 1, "<description>" ),
...
```

ERR_ENTRY 和相关宏的实现留给读者。

这是三个常见示例，但还有更多。可以肯定的是，尽管在许多地方应避免使用 C 预处理器，但它仍然拥有其有用的功能，当谨慎使用时，可以使编写 C++ 代码更容易、更安全。

> **准则**
> 避免使用预处理器宏：
> - 除 #include 保护外
> - 除在 .cpp 文件中（不在 .h 文件中！）用于可移植性或调试的条件编译外
> - 除用于禁用已知无害警告的 #pragma 外，但此类 #pragma 必须始终位于“用于可移植性的条件编译”保护内，以防止不理解它们的编译器发出警告

要了解 C++ 语言发明者对预处理器的看法，请查看 [Stroustrup94] 的第 18 节。

### **条目 35：#define** **难度：4**
*宏能做什么和不能做什么？并非所有编译器都同意。*

- 1. 演示如何编写一个简单的 max() 预处理器宏，它接受两个参数并使用常规 < 比较求值为较大的一个。编写此类宏时通常有哪些陷阱？
- 2. 预处理器宏不能创建什么？为什么？

> **解答**

### 常见宏陷阱

- 1. 演示如何编写一个简单的 max() 预处理器宏，它接受两个参数并使用常规 < 比较求值为较大的一个。编写此类宏时通常有哪些陷阱？

除了若干其他缺点外，还有四个主要陷阱。首先关注陷阱，以下是编写宏时常见的出错方式。

#### 1. 不要忘记为参数加上括号。

```
// Example 35-1(a): Paren pitfall #1: arguments
//
#define max(a,b) a < b ? b : a
```

这里的问题是，参数 a 和 b 的使用没有完全加上括号。宏只进行纯文本替换，因此可能导致一些意外结果。例如：

```
max( i += 3, j )
```

展开为

```
i += 3 ? j ? j : i += 3
```

由于运算符优先级和语言规则，这实际上意味着

```
i += ((3 < j) ? j : i += 3)
```

这可能导致漫长的调试会话。还有一个与序列点相关的问题，即在两个序列点之间两次尝试修改 i；稍后将详细说明。

#### 2. 不要忘记为整个展开式加上括号。

修复了第一个问题后，我们仍然会陷入另一个微妙之处。

```
// Example 35-1(b): Paren pitfall #2: expansion
//
#define max(a,b) (a) < (b) ? (b) : (a)
```

现在的问题是，整个展开式没有正确加括号。例如：

```
k = max( i, j ) + 42;
```

展开为

```
k = (i) < (j) ? (j) : (i) + 42;
```

由于运算符优先级，这实际上意味着

```
k = (((i) < (j)) ? (j) : ((i) + 42));
```

如果 i > j，k 被赋予 i+42 的值，如预期。但如果 i < j，k 被赋予 j 的值。

我们可以通过为整个宏展开式加括号来修复问题 #2，但这又留下了另一个问题：

#### 3. 注意多次求值参数。

考虑如果一个或两个表达式有副作用会发生什么：

```
// Example 35-1(c): Multiple argument evaluation
//
#define max(a,b) ((a) < (b) ? (b) : (a))

max( ++i, j )
```

如果 ++i 的结果 >= j，i 会被递增两次，这可能不是程序员的本意：

```
(((++i) < (j) ? (j) : (++i)))
```

同样，考虑

```
max( f(), pi )
```

它展开为

```
(((f()) < (pi) ? (f()) : (f())))
```

如果 f() 的结果 >= pi，f() 会被执行两次，这几乎肯定是低效的，而且通常是错误的。

尽管我们可以绕过前两个问题，但这个问题很棘手。只要 max 是宏，就没有解决方案。

#### 4. 名称覆盖。

最后，宏不关心作用域。（它们几乎不关心任何事情；参见 [GotW] #63。）它们只是执行文本替换，无论文本位于何处。这意味着，如果我们使用宏，就必须小心命名。特别是，max 宏最大的问题是它很可能干扰标准 max() 函数模板：

```
// Example 35-1(d): Name tromping
//
#define max(a,b) ((a) < (b) ? (b) : (a))

#include <algorithm> // oops!
```

问题是，在头文件 <algorithm> 内部，会有类似下面的内容：

```
template<typename T> const T&
max(const T& a, const T& b);
```

不幸的是，宏“乐意地”将其变成一团无法编译的混乱：

1. 可在线查阅 http://www.gotw.ca/gotw/063.htm。

```
template<typename T> const T&
((const T& a) < (const T& b) ? (const T& b) : (const T& a));
```

如果你认为通过将宏定义放在所有 #included 头文件之后就可以轻松避免（这确实是个好主意），那么想象一下宏对所有其他代码所做的事情，那些代码碰巧有名为 max 的变量或其他东西。

如果必须编写宏，请尝试给它一个不寻常且难以拼写的名称，这样不太可能覆盖其他名称。

### 其他宏缺点

宏无法做的另外几件大事：

#### 5. 宏不能递归。

我们可以编写递归函数，但不可能编写递归宏。正如 C++ 标准 [C++98] 在 16.3.4.2 中所述：

> 在扫描替换列表（不包括源文件其余部分的预处理标记）时，如果找到正在替换的宏的名称，则不予替换。此外，如果任何嵌套替换遇到正在替换的宏的名称，则不予替换。这些未被替换的宏名称预处理标记不再可用于进一步替换，即使它们后来在本应替换该宏名称预处理标记的上下文中被（重新）检查。

#### 6. 宏没有地址。

可以形成指向任何自由函数或成员函数的指针（例如，用作谓词），但无法形成指向宏的指针，因为宏没有地址。原因显而易见——宏不是代码。宏本身没有任何存在，因为它只是一个经过美化（并不特别光荣）的文本替换规则。

#### 7. 宏对调试器不友好。

除了宏在编译器有机会看到之前就更改了底层代码——因此可能会对变量名和其他名称造成混乱之外，宏在调试期间也无法逐语句进入。

你听说过那个关于科学家开始对律师而不是实验室宏进行实验的笑话吗？那是因为...



## 即使是宏也无法完成的某些事情

使用宏有正当理由（详情见第 34 条），但存在局限性。这引出了最后一个问题。

## 2. 预处理器宏不能创建什么？为什么不能？

在标准中，条款 2.1 定义了翻译阶段。预处理指令和宏展开发生在第 4 阶段。因此，在符合标准的编译器上，宏不可能创建以下任何内容：

- 三字母组（三字母组在第 1 阶段被替换）；
- 通用字符名（\uXXXX，在第 1 阶段被替换）；
- 行末行拼接反斜杠（在第 2 阶段被替换）；
- 注释（在第 3 阶段被替换）；
- 另一个宏或预处理指令（在第 4 阶段展开和执行）；或
- 通过字符串内的宏名称对字符字面量（例如，'x'）或字符串字面量（例如，"hello, world"）进行更改。

关于最后这一点，如 16.3/8 脚注 7 所述：

> 因为，在宏替换时，所有字符字面量和字符串字面量都是预处理标记，而非可能包含标识符类似子序列的序列（参见 2.1.1.2，翻译阶段），因此它们永远不会被扫描宏名称或参数。

一篇发表过的文章曾声称，宏可以按如下方式创建注释：

```
#define COMMENT SLASH(/)
#define SLASH(s) /##s
```

这不符合标准且不可移植，但这是一个可以理解的错误，因为它实际上在某些流行编译器上有效。为什么有效？因为那些编译器没有正确实现翻译阶段。

## 杂项主题

有些主题很重要，但不易简单归类。我们最后五条条款关注四个语言特性：初始化；前置声明；typedef；以及关于命名空间的一对结尾条款。特别是第 39 条和第 40 条，回答了关于现代 C++ 最常被问到的问题之一：究竟何时以及如何使用命名空间？请享受。

### 第 36 条：初始化

> 直接初始化和复制初始化有什么区别，它们分别在什么情况下使用？

- 1. 直接初始化和复制初始化有什么区别？
- 2. 以下哪些情况使用直接初始化，哪些使用复制初始化？

```
class T : public S
{
public:
    T() : S(1),
          x(2) {}        // base initialization
                         // member initialization
    X x;
};

T f(T t )
{
    return t;            // passing a function argument
                         // returning a value
}

S s;
T t;
S& r = t;
reinterpret_cast<S&>(t); // performing a reinterpret_cast
static_cast<S&>(t); // performing a static_cast
dynamic_cast<T&>(r); // performing a dynamic cast
const_cast<const T&>(t); // performing a const_cast

try
{
    throw T(); // throwing an exception
}
catch( T t ) // handling an exception
{
}

f( T(s) ); // functional-notation type conversion
S a[3] = { 1, 2, 3 }; // brace-enclosed initializers
S* p = new S(4); // new expression
```

## 解答

## 1. 直接初始化和复制初始化有什么区别？

直接初始化意味着对象使用单个（可能是转换）构造函数进行初始化，等效于形式 "T t(u);"：

```
U u;
T t(u); // calls T::T( U& ) or similar
```

复制初始化意味着在必要时先调用用户定义的转换，然后使用复制构造函数初始化对象，等效于形式 "T t = u;"：

```
T t2 = t1; // same type: calls T::T( T& ) or similar
T t3 = u; // different type: calls T::T( T(u) )
// or T::T( T::operator T() ) or similar
```

旁注：之所以用“或类似”这种模棱两可的说法，是因为复制构造函数和转换构造函数可能接受略有不同于普通引用的内容（该引用可以是 const 或 volatile，或两者皆是），而且用户定义的转换构造函数或运算符还可以接受或返回对象而非引用。此外，复制构造函数和转换构造函数可能还有额外的默认参数。

请注意，在最后一种情况（"T t3 = u;"）中，编译器可能会同时调用用户定义的转换（以创建临时对象）和 T 的复制构造函数（以从临时对象构造 t3），或者它可以选择省略临时对象并直接从 u 构造 t3（最终等效于 "T t3(u);"）。无论哪种情况，未优化的代码都必须合法。特别是，即使对复制构造函数的调用被优化掉，该构造函数仍必须可访问。

在 C++ 标准中，编译器省略临时对象的余地相比于标准化之前的时代有所限制。然而，对于此项优化和返回值优化，仍允许省略。有关更多详情，请参见 Exceptional C++ [Sutter00] 第 42 条（关于基础知识）和 Exceptional C++ 第 46 条（关于最终标准中的变更）。

指导原则

变量初始化时，优先使用形式 “T t(u)” 而非 “T t = u”。

## 2. 以下哪些情况使用直接初始化，哪些使用复制初始化？

在标准中，激动人心的第 8.5 节涵盖了其中大部分。还有三个技巧根本不涉及初始化。你发现了吗？

```
class T : public S
{
public:
T() : S(1),      // base initialization
    X(x) {}      // member initialization
X x;
};
```

基类初始化和成员初始化都使用直接初始化。

```
T f( T t )      // passing a function argument
{
    return t;   // returning a value
}
```

传递和返回值都使用复制初始化。

```
S s;
T t;
S& r = t;
```

```
reinterpret_cast<S&>(t);  // performing a reinterpret_cast
dynamic_cast<T&>(r);      // performing a dynamic_cast
const_cast<const T&>(t);  // performing a const_cast
```

技巧：这些情况不涉及新对象的初始化。仅创建引用。

```
static_cast<S>(t);   // performing a static_cast
```

static_cast 使用直接初始化。

```
try
{
    throw T();     // throwing an exception
}
catch( T t )     // handling an exception
{
}
```

抛出和捕获异常对象都使用复制初始化。
请注意，在这段特定代码中，有两次复制，总共三个 T 对象。
在抛出点会对抛出的对象进行一次复制。在此例中，因为处理程序按值捕获抛出的对象，所以会进行第二次复制。
不过，通常应优先按引用而非按值捕获异常，以避免产生额外的副本并消除潜在的对象切片问题。¹

```
f(T(s));     // functional-notation type conversion
```

这种函数式转换使用直接初始化。

```
S a[3] = { 1, 2, 3 };     // brace-enclosed initializers
```

花括号括起来的初始化器使用复制初始化。

```
S* p = new S(4);     // new expression
```

最后，new 表达式使用直接初始化。

### 第 37 条：前置声明 难度：3

> 前置声明是消除不必要的编译时依赖的绝佳方式。但
> 这里有一个前置声明陷阱的示例。你将如何避免？

- 1. 前置声明是非常有用的工具。在此例中，它们没有按程序员预期的方式工作。为什么标记的行是错误？

- 2. 在不包含任何其他文件的情况下，为上述 ostream 和 string 编写正确的前置声明。

```
// file f.h
//
class ostream;     // error
class string;     // error
string f( const ostream& );
```

## 解答

- 1. 前置声明是非常有用的工具。在此例中，它们没有按程序员预期的方式工作。为什么标记的行是错误？

```
// file f.h
//
class ostream; // error
class string; // error
string f(const ostream&);
```

唉，你不能这样前置声明 ostream 和 string，因为它们不是类。两者都是模板的 typedef。

（诚然，在标准化之前的 C++ 中，你曾经可以这样前置声明 ostream 和 string，但那是很多年前的事了。在标准语言中已不再可能。）

- 2. 在不包含任何其他文件的情况下，为上述 ostream 和 string 编写正确的前置声明。

简短回答：这是不可能的。事实上，不包含其他文件而前置声明 ostream 没有标准且可移植的方法，而且根本没有标准且可移植的方法来前置声明 string。

我们不能直接前置声明它们本身的原因是，标准明确规定我们不能向命名空间 std（ostream 和 string 所在的命名空间）编写自己的声明：

> 除非另有规定，否则 C++ 程序向命名空间 std 或命名空间 std 内的命名空间添加声明或定义的行为是未定义的。

此外，这条规则旨在让厂商提供标准库实现，这些实现对库模板的模板参数比标准要求的更多（当然，已适当设置默认值以保持兼容性）。即使我们被允许前置声明标准库模板和类，也无法可移植地完成，因为厂商被允许以不同于实现的方式扩展这些声明。

你所能做的最好办法（这并不是“不包含任何其他文件”这一问题的解决方案）如下：

```
#include <iosfwd>
#include <string>
```





iosfwd 头文件确实包含真正的前向声明。string 头文件则不包含。在保持可移植性的前提下，你只能做到这些。幸运的是，在实践中，前向声明 string 和 ostream 并不是什么大问题，因为它们通常都很小且广泛使用。大多数标准头文件也是如此。不过，要当心陷阱，不要被诱惑去开始前向声明模板，或任何其他属于命名空间 std 的东西。这是一项崇高而庄严的特权，专属于编译器和库的编写者，仅此而已。

准则：当前向声明足够时，绝不要 #include 一个头文件。当不需要流的完整定义时，优先只 #include <iosfwd>。

另请参阅《Exceptional C++》[Sutter00] 第 26 条。

### 第 38 条：typedef 难度：3

为什么使用 typedef？除了众多传统原因之外，我们还将探讨一些 typedef 技巧，这些技巧能让使用 C++ 标准库变得更安全、更容易。

- 1. 为什么使用 typedef？尽可能多地列举适用的情况/原因。
- 2. 在使用标准（STL）容器的代码中，为什么 typedef 是个如此好的主意？

### 解答

### Typedef：控制名称所代表的内容

回顾一下，编写 typedef 允许你为一种类型指定另一个等效的名称。例如，

```
typedef vector< vector<int> > IntMatrix;
```

这样你就可以使用更简单的 IntMatrix 来代替更冗长的 vector< vector<int> > 了。

- 1. 为什么使用 typedef？尽可能多地列举适用的情况/原因。

以下是几种“能力”。

### 输入便利性

更短的名称更容易输入。

### 可读性

typedef 可以让代码（尤其是冗长的模板类型名）更易读。举个简单的例子，某公共新闻组帖子曾询问以下代码的含义：

```
int (*t(int))(int *);
```

如果你习惯于像阅读维多利亚时代的英文小说一样阅读 C 语言声明（也就是说，晦涩冗长的散文，有时感觉像在踩过脚踝深的吸人的泥沼中跋涉），那你就知道答案，也没问题。如果你不习惯，typedef 真的很有帮助，即使 typedef 名称像 Func 这样毫无意义：

```
typedef int (*Func)(int *);
Func t(int );
```

现在更清楚了，这是一个函数声明，针对一个名为 t 的函数，它接受一个 int 并返回一个指向函数的指针，该函数接受一个 int * 并返回一个 int。（快速说三遍。）在这种情况下，typedef 比英文更易读。

typedef 还可以增加语义含义。例如，“PhoneBook”比“map< string, string>”容易理解得多，后者语义含量很少，几乎可以指代任何东西。

### 沟通

typedef 可以帮助传达意图。例如，与其在程序中到处使用裸露的 int，不如给类型命名，这样更清晰，尽管本质上它们仍然只是 int。对比一下：

```
int x;
int y;
y = x * 3; // might be okay -- who knows?
```

与这个对比：

```
typedef int Inches;
typedef int Dollars;
```

```
Inches x;
Dollars y;
y = x * 3; // hmmm...?
```

如果你是维护程序员，你更愿意阅读哪个？

### 可移植性

如果你为特定于平台或其他不可移植的名称使用 typedef 的名称，你会发现移植到新平台更容易。毕竟，编写这样的代码更容易：

```
#if defined USING_COMPILER_A
    typedef int32 Int32;
    typedef _int64 Int64;
#elif defined USING_COMPILER_B
    typedef int Int32;
    typedef long long Int64;
#endif
```

而不是在整个代码中查找替换某个特定于系统的名称。typedef 名称有助于将你的代码与简单的平台依赖隔离开来。（不过，出于不想为此目的使用 #define 的原因，请参见第 35 条。）

### 2. 在使用标准（STL）容器的代码中，为什么 typedef 是个如此好的主意？

### 灵活性

在一个地方更改 typedef 名称，比在整个代码中更改所有用法更容易。例如，考虑以下代码：

```
void f( vector<Customer>& custs )
{
    vector<Customer>::iterator i = custs.begin();
    ...
}
```

如果几个月后我们发现 vector 并不是合适的容器怎么办？如果我们存储大量的 Customer 对象，vector 的连续存储可能是个劣势，我们可能想改用 deque。或者，如果我们发现自己经常从中间插入/删除元素，我们可能想改用 list。

在上述代码中，我们必须在每个出现类型名 "vector<Customer>" 的地方做出更改。如果我们只写了以下代码，那该多容易啊：

```
typedef vector<Customer> Customers;
typedef Customers::iterator CustIter;
...
void f( Customers& custs )
{
    CustIter i = custs.begin();
} ...
```

并且只需要将 typedef 改为 list<Customer> 或 deque<Customer>！当然，事情并不总是这么简单——例如，我们的代码可能依赖于 Customers::iterator 是随机访问迭代器，而 list<Customers>::iterator 不是。但 typedef 仍然能让我们免于进行大量原本必要的繁琐更改。

### 特性化

traits 惯用法是将信息与类型关联的一种强大方式，如果你想自定义标准容器或算法，通常需要提供 traits。请参见本书泛型编程部分中关于 traits 的介绍，也可参考《Exceptional C++》[Sutter00] 第 2 条和第 3 条中不区分大小写的字符串示例，在那里我们定义了自己的 char_traits 替代品。

### 总结

大多数 typedef 的用途都属于上述类别之一。总的来说，typedef 通过那句著名的“额外的间接层”让代码更易于编写、更易于阅读、也更易于修改——在这里，仅仅是名称上的间接层依然同样美妙。

### 第 39 条：命名空间，第 1 部分：using-声明和 using-指令 难度：2

标准 C++ 支持命名空间，并通过 using-声明和 using-指令控制名称可见性。本条简要回顾，为下一条的实际应用奠定基础。

什么是 using-声明和 using-指令，它们如何使用？请举例说明。哪个依赖于顺序？

### 解答

尽管 C++ 在标准化过程中发生了很大变化，但委员会所做的更改中，很少有可能破坏现有代码的。然而，有一项更改会导致几乎所有早期 C++ 代码无法编译——即添加了命名空间，尤其是整个 C++ 标准库现在都位于命名空间 std 中。

如果你是 C++ 程序员，而这尚未困扰你，那么很快就会，因为大多数编译器的最新版本都已符合这一变化。当你开始升级到编译器的最新版本，或停止使用旧式（现在已非标准）的预命名空间头文件时，你的代码将被迫进行适应。

什么是 using-声明和 using-指令，它们如何使用？请举例说明。哪个依赖于顺序？

### Using-声明

一个 _using-声明_ 为实际在另一个命名空间中声明的名称创建一个本地同义词。就重载和名称解析而言，using-声明 就像任何声明一样工作。

```cpp
// Example 39-1(a)
//
namespace A
{
    int f( int );
    int i;
}

using A::f;

int f( int );

int main()
{
    f( 1 );    // ambiguous: A::f( ) or ::f( )?

    int i;
    using A::i; // error, double declaration (just as
    // writing "int i;" again would be)
}
```

using-声明 只引入其声明已经被看到的名称。例如：

```cpp
// Example 39-1(b)
//
namespace A
{
    class X {};
    int Y();
    int f( double );
}

using A::X;
using A::Y; // only function A::Y(), not class A::Y
using A::f; // only A::f(double), not A::f(int)

namespace A
{
    class Y {};
    int f( int );
}

int main()
{
    X x; // OK, X is a synonym for A::X

    Y y; // error, A::Y not visible because the
         // using-declaration preceded the
         // actual declaration that's wanted

    f( 1 ); // oops: this uses a silent implicit
            // conversion and calls A::f(double),
            // NOT A::f(int), because only the
            // first A::f() declaration had been
            // seen at the point of the using-
            // declaration for the name A::f
}
```

这一特性使得 using-声明 依赖于顺序，尤其是在使用跨多个头文件的命名空间中的名称时。头文件包含的顺序，具体来说是哪些头文件在 using-声明 之前和之后包含，会影响 using-声明 将哪些名称引入作用域。当然，命名空间 std 恰好符合“跨多个头文件的命名空间”这一描述。关于这一点，下一条将详细说明。

### Using-指令

using-指令 允许在 using-指令 的作用域中使用另一个命名空间中的所有名称。与 using-声明 不同，using-指令 会引入在 using-指令 之前和 _和_ 之后声明的名称。当然，名称的声明仍然必须在名称被使用之前被看到。例如：

```cpp
// Example 39-1(c)
//
namespace A
{
    class X {};
    int f( double );
}
```



```
void f()
{
    X x;    // OK, X is a synonym for A::X
    Y y;    // error, no Y has been seen yet
    f( 1 ); // OK, calls A::f(double) with parameter promotion
}
```

```
using namespace A;

namespace A
{
    class Y {};
    int f( int );
}

int main()
{
    X x;    // OK, X is a synonym for A::X
    Y y;    // OK, Y is a synonym for A::Y
    f( 1 ); // OK, calls A::f(int)
}
```

### 第 40 条：命名空间，第 2 部分：迁移到命名空间

Difficulty: 4

> 如何在避免陷阱和坑的同时，最好地使用 C++ 强大的命名空间管理设施？此外，将现有 C++ 代码最初迁移到支持命名空间的编译器和库的最有效方法是什么？

你正在参与一个 MLOC（百万行代码）项目，包含 1,000 多个 .h 和 .cpp 文件。项目团队正在升级到最新版本的编译器，该版本终于同时支持命名空间，并将所有标准库功能都放入了命名空间 std 中（或者你的编译器早已支持命名空间，但直到现在，你们团队一直在使用旧版的非命名空间头文件，如 <vector.h>）。不幸的是，这种符合标准的好处（或头文件迁移）的副作用是破坏了你当前的构建。和往常一样，分配的时间永远不足以完成详细的工作。你希望分析每个源文件并在每个文件中编写恰好必要的 using-声明，但目前这不现实。

处理这个问题的最有效方法是什么？讨论替代方案，并优先选择最快速、能完成工作且不牺牲未来安全性和可用性的方法。如何最好地将当前不必要的迁移工作推迟到未来，而不增加日后的整体迁移工作量？

## 解决方案

### 安全有效地迁移到命名空间

本问题描述的情况对于刚迁移到支持命名空间的编译器的项目，或刚摆脱旧版非命名空间头文件的项目来说都很典型。需要解决的主要问题是：现在标准库位于命名空间 std 中，因此项目代码中对 std:: 名称的未限定使用将无法编译。

例如，以前可以正常工作的代码，如下所示：

```
// Example 40-1: This used to work
//
// #include <iostream.h> // "legacy" pre-standard header

int main()
{
    cout << "hello, world" << endl;
}
```

现在要求你要么明确指出哪些名称在 std 中：

```
// Example 40-2(a): Option A, specify everything
//
// #include <iostream>

int main()
{
    std::cout << "hello, world" << std::endl;
}
```

或者编写 using-声明，将必要的 std 名称引入作用域：

```
// Example 40-2(b): Option B, write using-declarations
//
// #include <iostream>
using std::cout;
using std::endl;

int main()
{
    cout << "hello, world" << endl;
}
```

或者编写 using-指令，直接将所有 std 名称整体拖入作用域：

```
// Example 40-2(c): Option C, write using-directives
// #include <iostream>

int main()
{
    using namespace std; // or this can go at file scope
    cout << "hello, world" << endl;
}
```

或者上述方法的某种组合。

那么，从长远来看，使用命名空间的正确方式是什么？又如何才能在今天快速将大量现有代码迁移到新规则下，将当前不必要的迁移工作推迟到未来，而不增加日后的整体迁移工作量？本条目的其余部分将回答这些问题。

### 良好长期解决方案的准则

首先，从长远来看，使用命名空间的正确方式是什么？首先决定这一点很重要，因为了解长期答案将帮助我们在制定最佳短期迁移策略时确定目标。

简而言之，命名空间使用的良好长期解决方案应至少遵循以下规则：

### 命名空间规则 #1：永远不要在头文件中编写 using-指令。

规则 #1 的原因是，using-指令会通过引入潜在的大量名称（其中许多，通常是绝大多数，都是不必要的）而造成肆意的命名空间污染。这些不必要的名称的存在大大增加了意外名称冲突的可能性——不仅在头文件本身中，而且在每个 #include 该头文件的模块中都是如此。我发现，将头文件中的 using-指令视为一支所过之处肆意破坏的疯狂蛮军是有帮助的；仅凭其存在就可能导致“意外冲突”，即使你认为自己与它是盟友。

### 命名空间规则 #2：永远不要在头文件中编写命名空间 using-声明。

（请注意限定词“命名空间 using-声明”。当然，你可以随意编写类成员 using-声明，以按需引入基类名称。）

这一条可能会让你感到惊讶，因为规则 #2 比大多数流行建议走得更远。大多数作者建议，using-声明绝不应出现在共享头文件的文件作用域中。就其本身而言，这是好建议，因为在文件作用域中，using-声明会造成与 using-指令相同类型的命名空间污染，只是程度较轻。在我看来，上述“流行建议”还不够深入。你绝不应该在头文件中编写 using-声明，即使在命名空间作用域中也不例外。using-声明的含义可能会发生变化，这取决于在任何给定模块中，其他哪些头文件碰巧在它之前被 #include。这种不可预测性绝不应被允许，因为它不仅不好，而且可能使你的程序非法。请考虑仅这一种可能的情况：如果头文件中有函数 f() 的内联代码定义（例如，假设 f() 是一个模板，或是模板的一部分），而 f() 中的某些代码行的含义会随 #includes 的变化而改变，那么整个程序就是非法的，因为它违反了单一定义规则（ODR）。ODR 要求，任何给定实体（此处为 f()）的定义必须在使用它的每个翻译单元中都相同。由于它不相同，我们就被流放到了未定义行为之地。不过，即使不涉及 ODR 违规，不可预测性仍然是不好的，我将在稍后的示例 40-3(c) 中再次说明这个问题。

### 命名空间规则 #3：在实现文件中，永远不要在 #include 指令之前编写 using-声明或 using-指令。

所有 using-声明和 using-指令必须位于所有 #include 指令之后。否则，using 可能会通过引入意外名称来改变被 #include 头文件的语义。

除此之外，在你的实现文件中，你可以放心地使用任何合理的 using-声明和/或 using-指令组合，无论是在文件作用域还是函数作用域，都无需感到内疚。你的本地决定将由该特定文件中对你方便的事情驱动，并且不会对其他实现文件产生潜在的副作用。using-声明和 using-指令是为了你的方便而存在，而不是为了他们的方便。只要只影响你自己的翻译单元，而不影响任何其他人的头文件或翻译单元，就做合理的事（如果没有名称冲突，为什么不直接使用所有名称呢？）。

### “有点”命名空间规则 #4：使用新样式 #include <cheader> 而不是旧样式 #include <header.h> 来引入 C 头文件。

这一条在实践中其实并不是什么大事，但我提到它是为了理论上的完整性，并让标准派的“安全巡逻队”别来烦我。为了与 C 保持向后兼容性，C++ 仍然支持所有标准 C 头文件名称（例如，stdio.h），当你 #include 这些原始版本时，相关的 C 库函数和以前一样在全局命名空间中可见。但与此同时，C++ 也表示旧的头文件名称已被弃用，这向世界发出通知，它们可能在未来的 C++ 标准版本中被删除。因此，标准 C++ 强烈鼓励程序员优先使用 C 头文件的新版本



以“c”开头并舍弃“.h”扩展名（例如，cstdio）。当你使用新名称#include C头文件时，你会得到相同的C库函数，但现在它们位于命名空间std中。

那么，我为什么说这并非大事呢？首先，因为尽管“name.h”名称已被正式弃用，但你可以肯定它们永远不会真正消失。坦率地说，就咱们之间，就这四面墙之间，即使委员会在未来某个日期将其移除，标准库供应商也会永远将旧头文件作为扩展提供。为什么？因为你们这些客户，有大量使用它们的生产代码。当然，C++标准委员会也知道这一点，因为它部分由这些供应商组成。“废话不多说。其次，你可能有理由偏好“name.h”头文件，因为其他一些标准，例如Posix，要求向“name.h”头文件添加新名称。如果你使用此类扩展，从理论上讲，使用“name.h”风格对你更安全，尽管库供应商可能会在“cname”头文件中也提供相同名称，作为一种常见扩展，为了你的方便和一致性，尽管没有标准正式要求这样做。

## 长期方法：一个激励性示例

为了说明前述规则，请考虑以下示例模块以及将模块迁移到命名空间的两个良好长期方法。

```
// Example 40-3(a): Original namespace-free code
//
//---- file x.h ----
//
#include "y.h" // defines Y
#include <deque.h>
#include <iosfwd.h>

ostream& operator<<( ostream&, const Y& );
Y operator+( const Y&, int );
int f( const deque<int>& );
//
//---- file x.cpp ----
//
#include "x.h"
#include "z.h" // defines Z
#include <ostream.h>

ostream& operator<<( ostream& o, const Y& y )
{
// ... uses Z in the implementation ...
return o;
}

Y operator+( const Y& y, int i )
{
    // ... uses another operator+() in the implementation...
    return result;
}
int f( const deque<int>& d )
{
    // ...
}
```

我们如何最好地将上述代码迁移到尊重命名空间的编译器以及将标准名称放入命名空间std的库中？在继续阅读之前，请停下来片刻，思考一下你可能考虑的替代方案。哪些是好的？哪些不是？为什么？

你已经做出决定了吗？好的，那么。你可以采用几种方法，我将描述两种常见策略——其中只有一种是良好的做法。

### 一个良好的长期解决方案

一个良好的长期解决方案是在头文件（.h）中提到的每个标准名称都显式限定，并在每个源文件（.cpp）中仅编写所需的using声明以方便使用，因为这些名称在源文件中可能被广泛使用。

```
// Example 40-3(B): A good long-term solution
//
//--- file x.h ---
#include "y.h"        // defines Y
#include <deque>
#include <iosfwd>

std::ostream& operator<<( std::ostream&, const Y& );
Y operator+( const Y&, int i );
int f( const std::deque<int>& );

//--- file x.cpp ---
#include "x.h"
#include "z.h"        // defines Z
#include <ostream>
using std::deque;     // "using" appears AFTER all #includes
using std::ostream;
using std::operator+;
// or, "using namespace std;" if that suits you
```

```
ostream& operator<<( ostream& o, const Y& y )
{
    // ... uses Z in the implementation ...
    return o;
}

Y operator+( const Y& y, int i )
{
    // ... uses another operator+() in the implementation...
    return result;
}

int f( const deque<int>& d )
{ // ...
}
```

请注意，x.cpp中的using声明最好放在所有#include指令之后，否则它们可能会根据头文件的#include顺序，向其他头文件引入名称冲突。特别是，x.h的operator+()的使用可能会变得歧义，具体取决于哪些其他operator+()函数可见，而这取决于哪些标准头文件恰好在using声明之前或之后被包含。

我有时会遇到一些人，即使在他们的.cpp文件中，也喜欢完全避免使用"using"，并显式限定每个标准名称。我不建议这样做，因为这需要大量额外工作，通常不会带来任何实际优势。

### 一个不太好的长期解决方案

相比之下，一种常被提议的解决方案实际上是危险的。这个糟糕的长期“解决方案”建议将项目的所有代码放入其自己的命名空间（这本身并不可取，但并不像人们想象的那么有用），并在头文件中编写using声明或using指令（这无意中为潜在问题敞开了巨大的大门）。有些人提议这种方法的原因是，与其他一些命名空间迁移方法相比，它需要敲击的键更少：

```
// Example 40-3(c): Bad long-term solution
// (or, Why to never write using-declarations
// in headers, even within a namespace)
//
//--- file x.h ---
#include "y.h"        // defines MyProject::Y and adds
                     // using-declarations/directives
                     // in namespace MyProject
#include <deque>
#include <iosfwd>
```

```
namespace MyProject
{
    using std::deque;
    using std::ostream;
    // using namespace std;"

    ostream& operator<<( ostream&, const Y& );
    Y operator+( const Y&, int );
    int f( const deque<int>& );
}
```

```
//--- file x.cpp ---

//#include "x.h"
//#include "z.h"       // using-declarations/directives
//                     // in namespace MyProject
// // error: potential future name ambiguities in
// //     z.h's declarations, depending on what
// //     using-declarations exist in headers
// //     that happen to be #included before z.h
// //     in any given module (in this case,
// //     x.h or y.h may cause potential changes
// //     in meaning)
#include <ostream>
```

```
namespace MyProject
{
    using std::operator+;

    ostream& operator<<( ostream& o, const Y& y )
    {
        // ... uses Z in the implementation ...
        return o;
    }

    Y operator+( const Y& y, int i )
    {
        // ... uses another operator+() in the implementation...
        return result;
    }

    int f( const deque<int>& d )
    {
        // ...
    }
}
```

请注意高亮显示的错误。如前所述，头文件中using声明的含义可能会改变——即使using声明位于命名空间内而非文件作用域——这取决于客户端模块在其之前可能恰好#include的其他内容。例如，语句`using std::operator<<;`可能有非常不同的含义，`using std::operator+;`也是如此，这取决于迄今为止已包含哪些头文件（更不用说答案还会因标准库实现而异）。显然，编写任何可能根据头文件#include的顺序而悄然改变含义的代码，始终都是不良做法。

## 一个有效的短期解决方案

我之所以花时间解释理想的长期解决方案，并讨论一些不良方法，是因为了解我们最终想要实现的目标，将有助于我们选择一个更简单的短期解决方案，而不会影响我们的长期解决方案。那么，现在我们准备好解决短期问题了：将现有代码库迁移以处理命名空间std的最有效方法是什么？从实际角度来看，“升级到新编译器版本”任务只是产品发布周期中待办事项列表的一项。升级编译器和迁移到命名空间可能不是任务列表中最紧急的项目，而且你还有很多其他事情要做和产品功能需要添加。不仅如此，你可能还面临项目截止日期的压力，因此你应该选择最快速的命名空间迁移方法，在不影响未来安全性和可用性的前提下完成工作。你如何才能最好地将不必要的（目前）迁移工作推迟到未来，而不增加日后的整体迁移工作量？首先，考虑迁移头文件。

### 迁移步骤#1：在每个头文件中，在需要的地方添加“std::”限定符。

“你可能会问：到处添加std::真的有必要吗？”“难道不能就在头文件中添加using声明或using指令吗？”确实，添加using声明或using指令工作量最少，但当你实现正确的长期解决方案时，这些内容将不得不被撤销。本条目前面介绍的命名空间规则#1和#2已经拒绝了这种方法，我们已经看到了我希望你会同意的充分理由，不应走这条路。鉴于我们不能在头文件中添加using声明或using指令，头文件的唯一替代方案是在正确的位置添加“std::”。

你可以使用自动文本替换快速完成大部分工作——例如，使用工具将所有“*.h”文件中的“string”更改为“std::string”（以及vector和list等常见名称也是如此）。要小心，不要意外替换掉你正在使用的其他命名空间中也出现的常见名称，例如，如果你正在使用一个具有自己非标准string的第三方工具。此类名称将需要手动解决。





## 迁移步骤 #2：创建一个名为 myproject_last.h 的新头文件，其中包含 using namespace std; 指令。在每个实现文件中，在所有其他 #include 之后 #include myproject_last.h。

实现文件的情况好一些。我们可以在每个实现文件中简单地写一个 using-指令，只要这个 using-指令出现在所有 #include 语句之后即可。这并没有违背规则 #1 的精神，因为这个头文件很特殊。它不是一个用于稍后声明某些内容的普通头文件，而是一种在特定受控点向实现文件注入代码的机制。

这样做比直接将 "using namespace std;" 粘贴到所有实现文件中有一点小优势。在许多项目中，拥有这样的头文件是很常见的，因此你可能已经有类似 myproject_last.h 的文件了。如果是这样，你只需写一行代码就完成了。如果你还没有这样的头文件，以后可能会发现拥有一个很方便。无论如何，无论你是将 "using namespace std;" 这一行还是 "#include "myproject_last.h"" 这一行粘贴到每个文件中，所需的总工作量都是一样的。

最后，关于新的 <cheader> 头文件风格呢？幸运的是，这是可选的，所以在初始迁移过程中（或者说，其实根本不需要）不必执行。

下面是将我们的两步迁移策略应用于示例 40-3(a) 的结果：

```cpp
// Example 40-3(d): Good short-term solution,
// applying our two-step migration
//
//---- file x.h ----
//
#include "y.h" // defines Y
#include <deque>
#include <list>
std::ostream& operator<<( std::ostream&, const Y& );
Y operator+( const Y& y, int i );
int f( std::deque<deque<int>>& );
```

```cpp
//---- file x.cpp ----
//
#include "x.h"
#include "z.h" // defines Z
#include <ostream>
#include "myproject_last.h"
// AFTER all other #includes

ostream& operator<<( ostream& o, const Y& y )
{
 // ... uses Z in the implementation ...
 return o;
}

Y operator+( const Y& y, int i )
{
 // ... uses another operator+() in the implementation...
 return result;
}

int f( const deque<int>& d )
{
 // ...
}
```

```cpp
//--- common file myproject_last.h ---
//
// using namespace std;
```

这并不会损害长期解决方案，因为它不会做任何在长期解决方案中需要“撤销”的事情。同时，它比完整的长期解决方案更简单，所需的代码更改也更少。事实上，这种方法代表了我们可以采取的最少工作量，既能让我们的代码在支持命名空间的编译器上工作，又不需要日后回头撤销任何已完成的工作。

## 结论：迁移到长期解决方案

最后，在未来某个快乐且很可能只是想象中的时间点，当你暂时摆脱紧迫的项目截止日期时，你可以执行简单的迁移，转向示例 40-3(b) 中所示的完整长期解决方案。只需按照以下步骤操作。

- 1. 在 myproject_last.h 中，注释掉 using-指令。
- 2. 重新生成你的项目。看看什么导致编译失败。在每个实现文件中，添加正确的 using-声明和/或 using-指令，可以放在文件作用域（所有 #include 之后）或每个函数内部。根据需要酌情添加。
- 3. 可选地，在每个头文件或实现文件中，将 #include C 头文件的行更改为新的 <cheader> 风格。例如，将 #include <stdio.h> 更改为 #include <cstdio>。这通常可以使用自动文本替换工具快速完成。完全跳过此步骤可以更快完成。

如果你遵循此建议，那么即使面临迫在眉睫的项目截止日期，你也能快速有效地迁移到支持命名空间的编译器和库，同时不会损害你的长期解决方案。

## 后记

我希望你不仅享受了本书及其前作 *卓越 C++* 中的谜题和问题，也享受了所呈现的解决方案和技术。这些解决方案和技术大多经过精心设计，可以直接应用于你当前的生产代码中，并且很有用。我希望你在这里能找到即使只有几件在日常工作中立即有用的东西。如果有，那就算成功了。

和以前一样，我还要补充说，这还远不止这些。今天，在互联网上，新的 *每周大师* 问题正在新闻组 comp.lang.c++.moderated 上发布、讨论和辩论，并存档在官方网站 www.GotW.ca 上。这些话题和更多内容最终将被纳入 *卓越 C++* 丛书的第三卷也是最终卷 *卓越 C++ 风格* 中。以下是你可以期望在下一本书中看到的一小部分内容。

- 关于你在前两本书中已经见过的热门主题的更多新信息，包括泛型编程和模板技术；使用封装进行稳健的类设计，以及强制派生类规则的方法；效率和优化；标准库的有效使用，并分析当今流行平台上各种标准容器在实践中（而不仅仅是理论上）使用多少内存和资源；以及 *必不可少的* 异常安全问题和技术。这些内容超越了本书中第 1 到 8 项、第 12 到 23 项以及第 26 到 28 项，进一步深入。

- 关于现实世界问题的实用信息，例如编写可调试的代码、高效的数据格式以及压缩问题。

- 关于内存管理问题如何在不同现实世界平台上有所不同，并可能以不同方式影响你的代码的务实讨论，即使你在这些平台上都使用完全符合标准的编译器。

- 但最重要的是：一组现实世界的案例研究，解剖实际生产代码和已在印刷品中发表的代码，以展示 *卓越 C++* 丛书中贯穿推荐的卓越风格指南。

再次感谢所有对 *卓越 C++* 和本书表示关注和支持的人。我希望你觉得这些材料在日常工作中很有用，并在继续编写更快、更干净、更安全的 C++ 程序。

## 附录 A：并非优化（在多线程世界中）

### 简介

你今天在做多线程程序吗？很可能你正在做，或者你所在的小组里有其他人在做。多线程越来越流行，因为它可以使我们的程序在多处理器机器上更加响应迅速、更高效、更具可扩展性。但即使你只编写单线程程序，请继续阅读。如果你在一家公司（或共享库）中与其他多线程项目合作，你可能正在使用某些共享库的多线程安全构建或版本，而我即将讨论的内容很可能今天就影响到你。你关心性能和优化吗？同样，很可能你关心。无论我们的硬件多么快，性能都很重要。优化和多线程经常相关，因为我们使用多个线程来实现更高的性能，让等待不同资源的操作并行运行。

### 大惊小怪的是什么？

本附录的要点是，一些广泛使用的库优化在单线程模式下有效，但如果库是为可能的多线程用途构建的，实际上可能会降低性能。我指的是常见且流行的优化，你可能已经在使用它们，即使你不知道，因为它们深藏在一些流行供应商的库中。这里有更多坏消息：性能影响通常很严重，远比必要的要重，即使在当今一些最流行的商业库中也是如此。为什么？

因为使代码线程安全通常不止一种方法，一些库编写者选择始终有效但对其特定情况并非最高效的方法。某些流行库仍然使用通用构造，例如互斥量，而更高效的替代方案就足够了。这会带来巨大的差异。

而最糟糕的消息是：之前我写过，“如果库是为可能的多线程用途构建的。”这意味着即使你的程序恰好是单线程的，这种性能下降也可能影响到你。

在本次讨论中，我们将再次考虑一种通常是伪优化但常见于商业库的优化类型。我还将展示一种检测性能损失（如果有的话）的简单方法，以便你可以检查自己是否正在使用的库中受到类似的隐藏陷阱的影响。如果受到影响，你还将拥有向库供应商报告情况所需的信息，以便他们纠正问题。

我将用一个具体的例子来说明这个一般问题——在第 15 项和第 16 项中开发的 Optimized::String 类，它使用写时复制（COW）优化。但请注意：

- COW 不是唯一的罪魁祸首。我将讨论的一切都适用于任何透明优化，其中两个或多个对象在幕后共享信息或状态，而调用代码看不见。这包括但不限于共享实现或延迟复制优化，例如 COW。

- 字符串不是唯一的罪魁祸首。这样的优化可以并且已经被用于许多复制开销大的数据结构，包括集合和容器。

请注意，尽管我们的代码碰巧是用 C++ 编写的，但本次讨论适用于任何语言编写的代码。我撰写本主题的一个原因是，标准 C++ 字符串在某些圈子里获得了不配得上的“缓慢且低效”的声誉。诚然，当今市场上确实存在不必要的低效的 C++ 字符串设施实现。但我想强调“不必要的”这一点，指出也有高质量的实现，并向你展示如何区分它们，以便你可以避免前者。

### 回顾：普通的老式 Original::String（第 13 项）

首先，让我们考虑使用“普通老式字符串”的代码示例，例如第 13 项的 Original::String，它在幕下不执行任何写时复制（或其他共享信息）优化。每当你复制或赋值这种字符串时，它会立即执行深拷贝，因此一旦复制或赋值操作完成，你确实拥有两个独立的、相互独立的字符串对象，它们之间没有不可见的连接。

给定一个普通老式字符串，调用代码需要做什么才能在单线程和多线程程序中安全地使用它？





## 使用普通字符串：单线程

假设我们希望程序记录下遇到的最后一条错误消息，并自动为其添加生成消息的时间戳。我们可以使用全局字符串值，并配合获取和设置状态的辅助函数来实现：

```
// Example A-1: A simple error recording subsystem
//
String err;
int count = 0;
String GetError()
{
    return err;
}
String SetError( const String& msg )
{
    err = AsString( ++count ) + ": ";
    err += msg;
    err += " (" + TimeAsString() + ")";
    return err;
}
```

只要程序是单线程的，我们就不必担心 GetError() 或 SetError() 在不同线程上同时被调用，一切都没问题。例如，给定：

```
String newer = SetError( "A" );
newer += " (set by A)";
cout << newer << endl;
// ...later...
newer = SetError( "B" );
newer += " (set by B)";
cout << newer << endl;
```

输出将类似于：

- 1: A (12:01:09.65) (set by A)
- 2: B (12:01:09.125) (set by B)

## 使用普通字符串：多线程

即使你已经熟悉线程安全问题，并知道如何通过使用互斥锁序列化访问来安全地在线程间共享资源，也请浏览本节。它为后面更详细的示例奠定了基础。

简而言之，如果程序是多线程的，情况会有些不同。GetError() 和 SetError() 之类的函数可能会在不同线程上同时被调用。在这种情况下，对这些函数的调用可能会交错，它们将不再像上面最初编写的那样正常工作。例如，考虑如果以下两段代码可能同时执行会发生什么：

```
// thread A
String newerr = SetError( "A" );
newerr += " (set by A)";
cout << newerr << endl;
```

```
// thread B
String newerr = SetError( "B" );
newerr += " (set by B)";
cout << newerr << endl;
```

出错的方式有很多种。下面是一种情况：假设线程 A 正在运行，在 SetError( "A" ) 调用内部，它将 err 设置为 "1. "，此时操作系统决定抢占它并切换到线程 B。线程 B 完全执行；然后线程 A 被重新激活并运行至完成。输出将是

2: B (12:01:09.125) (set by B)
2: B (12:01:09.125A) (12:01:09.195) (set by A)

很容易编造出产生更奇怪输出的情况，1 但实际上，你能得到如此合理的结果已经算幸运了。因为线程的执行可能在任何地方被抢占，包括在 String 操作（例如 String::operator+() 本身）的中途，你更有可能只是看到间歇性崩溃，因为不同线程上的 String 成员函数试图同时更新同一个 String 对象。（如果你没有立即看到这个问题，试着编写这些 String 成员函数，看看如果它们的执行被交错会发生什么。）

1. 仅在线程的 SetError() 调用和随后的 cout 语句之间中断它，就可能影响输出的顺序（尽管不影响内容）。读者练习：与 cout 本身相关的线程安全问题有哪些，无论是在标准 iostreams 子系统内部，还是在调用代码中？首先考虑部分输出的顺序。

纠正此问题的方法是确保同一时间只有一个线程在操作共享资源。我们通过使用互斥锁或类似设备对函数进行“序列化”，以防止函数交错。但是，谁应该负责进行序列化？我们可以在两个层级上进行此操作。主要的权衡是：操作层级越低，需要进行的锁定就越多，往往是不必要的。这是因为较低层级不知道对于给定操作是否需要获取锁，因此它们每次都要执行，以防万一。过度锁定是一个主要问题，因为在大多数系统上，获取互斥锁通常是一项昂贵的操作，其成本接近或超过通用动态内存分配的成本。

- 1. [错误] 在 String 成员函数内进行锁定。这样一来，String 类本身将承担其所有对象线程安全的责任。这是一个糟糕的选择，原因有二（可能显而易见）。首先，它没有解决问题，因为粒度不正确。选项 1 只能确保 String 对象不会损坏。（也就是说，就 String 而言，它们仍然是有效的 String 对象。）但它无法解决 SetError() 函数的交错问题。（String 对象仍可能持有意外值，正如刚才所示，这意味着就 Error 模块而言，它们不是有效的错误消息。）其次，它会严重降低性能，因为锁定的频率远高于必要程度——至少每个变更 String 的操作都要锁定一次，甚至可能对非变更操作也进行锁定！

- 2. [正确] 在拥有/操作 String 对象的代码中进行锁定。这始终是正确的选择。锁定不仅在真正需要时才进行，而且始终在正确的粒度上进行。我们锁定“一个操作”，这里的操作不是低级的 String 成员函数，而是高级的 Error 模块消息格式化函数。此外，用于对错误字符串进行序列化的额外代码被隔离在 Error 模块中。

- 3. [有问题] 两者都做。在目前的示例中，仅选项 2 就足够了。选项 1 显然是一个糟糕的选择，你可能会奇怪我为什么要提及它。原因很简单：在后面的讨论中，我们将看到为什么写时复制“优化”迫使我们做出那个降低性能的选择，并在类内部进行所有锁定。但是，由于（如前所述）仅选项 1 并不能真正解决整个问题，我们最终可能不得不同时进行选项 1 和选项 2，而不是二选一。正如你所料，这纯粹是坏消息。

在我们的示例中，实现选项 2 意味着 Error 子系统应负责对其拥有的 String 对象的访问进行序列化。下面是一种典型的做法：

```
// Example A-2: A thread-safe error recording subsystem

String err;
int count = 0;
Mutex m; // to protect the err and count values

String GetError()
{
    Lock<Mutex> l(m); //---enter mutual exclusion block-----
    String ret = err;
    l.Unlock(); //---exit mutual exclusion block-----
    return ret;
}

String SetError( const String& msg )
{
    Lock<Mutex> l(m); //---enter mutual exclusion block-----
    err = AsString( ++count ) + ": ";
    err += msg;
    err += " (" + TimeAsString() + ")";
    String ret = err;
    l.Unlock(); //---exit mutual exclusion block-----
    return ret;
}
```

一切都没问题，因为就 err 和 count 而言，每个函数体现在都是原子的，不会发生交错。SetError() 调用会自动序列化，因此它们的函数体根本不会重叠。

有关线程、临界区、互斥锁、信号量、竞态条件、哲学家就餐问题以及许多有趣的相关主题的更多细节，请参考任何一本关于操作系统或多线程编程的优秀教材。从现在开始，我将假设你了解基础知识。

## 辅助锁管理器

假设示例 A-2 和此处显示的类似代码使用了一个辅助锁管理器类。该辅助类确保锁能够及时获取，并且随后恰好释放一次。将这些知识封装在管理器类中，可以让像示例 A-2 这样的代码更具异常安全性，避免出现诸如在 String 操作抛出异常时留下已获取却永不释放的锁等尴尬情况。

Lock 辅助类大致如下：

```
template<typename T>
class Lock
{
public:
    Lock( T& t )
    : t_(t)
    , locked_(true)
    {
        t_.Lock();
    }
    ~Lock()
    {
        Unlock();
    }
    void Unlock()
    {
        if( locked_ )
        {
            t_.Unlock();
            locked_ = false;
        }
    }
private:
    T& t_;
    bool locked_;
};
```





## 现在加入一种“优化”：写时复制（COW）

COW，一种使用引用计数字符串表示的延迟复制形式，可能是最著名的字符串优化。第14至16项介绍并描述了此优化。

COW不仅适用于字符串，但其动机很简单。复制或赋值普通旧字符串通常涉及通用动态内存分配，这通常是一项昂贵的操作（与函数调用相比），因此复制字符串必然成为一项昂贵的操作。同时，调用代码经常复制字符串对象，但随后从不实际修改副本。例如，调用代码可以复制一个字符串对象，执行一些只读操作（如将其打印出来或计算其长度），然后销毁副本。当这种情况发生时，似乎很浪费，因为创建了一个独立副本，后来才发现其实根本不需要。

那么，COW字符串（例如第14至16项中描述的Optimized::String）的不同之处在于，其拷贝构造函数最初仅执行浅拷贝，并尽可能推迟深拷贝。毕竟，对任一（源或目标）字符串的只读操作都不会在意。只有当对其中一个字符串尝试可能变异的操作时，字符串最终才会被迫进行深拷贝。2

COW值得吗？在单线程程序中，有时值得。它是否真的是一种优化，很大程度上取决于字符串对象的使用方式。有关COW在现实（但单线程）世界中的更多信息，请参阅Rob Murray在[Murray93]中的讨论和实证测量。

真正的乐趣开始于转移到（可能）多线程环境时。事实证明，如果线程安全很重要，使用COW可能会带来意外的性能惩罚，在一些流行（但不必要的低效）商业实现中，这种惩罚会很严重。

2. COW还可以扩展到共享子字符串，而不仅仅是整个字符串。（参见[Niec00]。）

## 使用COW字符串：多线程

现在让我们回到我们的老朋友，Error子系统。以下是有问题的调用代码：

```
// thread A
String newer = SetError( "A" );
newer += " (set A)";
cout << newer << endl;

// thread B
String newerr = SetError( "B" );
newerr += " (set by B)";
cout << newerr << endl;
```

与之前一样，问题在于必须进行某种序列化（例如使用互斥锁），以避免损坏Error模块的内部字符串并产生合理的输出。但谁应该负责进行序列化？再次考虑两个层次：

- 1. **在Optimized::String成员函数中执行锁定。** 与之前一样，这种方法有两个问题。它的粒度不正确，无法解决SetError()函数的交错问题，并且会严重降低性能，因为每个变异（甚至可能是非变异）String操作都会至少进行一次锁定。然而，与之前不同的是，这次选项1无论如何都是必要的（见下文）。

- 2. **在拥有/操作Optimized::String对象的代码中执行锁定。** 同样，这是必要的；否则我们就没有解决SetError()交错问题。

- 3. **[必要] 两者都做。** 这次情况不太乐观：选项2是必要的，但我们也必须执行选项1，因为拥有/操作写时复制*Optimized::String*的代码无法做到。仅靠调用代码永远无法以正确的方式锁定正确的字符串，因为它无法知道在任何给定时间哪些可见字符串对象可能正在共享表示。再次查看示例A-2中的线程安全Error子系统代码。它执行的锁定仍然是必要的，但现在不够了，因为尽管我们对内部err错误字符串对象的所有访问进行了序列化，但调用代码的线程正在获取并操作该对象的副本，这些副本可能共享表示。例如，线程A可能在其SetError()调用内安全地进行序列化，操作Error模块的err字符串，同时线程B（已经通过其安全序列化的SetError()）正在向其newerr字符串追加内容。请注意，B的newerr字符串最初是err字符串的副本。³ 内部err字符串和B的外部newerr字符串之间没有明显的关联。事实上，Error子系统无法知道任何newerr字符串是否存在，反之亦然。但如果两个字符串恰好共享表示（这不仅可能，而且在此示例中很可能），那么两个线程都可能尝试在同一字符串表示上执行String成员函数，*即使String本身之外的一切都已安全序列化*。⁴

3. 或者，等效地说，如果编译器未执行返回值优化，则是err字符串的副本的副本。

4. 当今某些流行的商业库存在此COW错误的变体，其中修改一个可见字符串也会错误地修改另一个可见字符串，因为库未能及时执行深拷贝。

这就是为什么Error子系统履行其通常的注意义务是不够的。对于COW字符串，Optimized::String对象还必须始终保护自己。这迫使字符串类承担一些开销。但如果实现造成不必要的低效，开销可能会灾难性地昂贵。

问题有多严重？一位开发者最近报告说，他有一个单线程测试程序，用于测试其（流行）供应商的基于COW的库功能。当库为多线程用途编译时，程序执行需要18至20秒；当库为单线程用途编译时，只需0.25秒。（差异比数字所暗示的更大，因为两次都包括程序启动。）这里需要注意的是，该开发者的测试程序仅是单线程，而非多线程。但由于库已为可能的多线程用途编译，问题仍然影响了他。如果20个程序共享一个库，且只有一个程序是多线程的，则库必须为多线程用途构建——任何问题都会影响所有20个程序。

## 轻微与严重的低效

因此，线程安全的COW实现始终需要承担序列化开销，但“必要”开销与“不可辩驳”开销之间仍有巨大差异。长话短说，事实证明，线程安全的COW实现可以这样编写：唯一需要序列化访问的数据就是引用计数本身。（有关此及其他COW方面和替代线程安全实现的详尽解释，请参见第14至16项。第16项包含一个测试框架，附带不少于七种有限String类实现的示例优化源代码——五种COW实现和两种非COW实现。本讨论总结并扩展了部分结果。）所以关键在于：由于唯一需要序列化的共享数据是引用计数——通常是一个单一整数——因此你可以比仅使用重量级通用线程安全解决方案高效得多。与使用互斥锁不同（在需要序列化对较大结构的访问时不可避免），如果你的系统支持，可以使用以下原子整数操作：原子递增、原子递减并测试、原子比较。这些原子整数操作仍然会带来开销，因为它们必然比普通整数操作慢，但它们仍然比互斥锁等更复杂的构造快得多。它们通常可以用单个本地汇编指令或一小段指令序列实现。

为了了解差异，请考虑基于C++的String类的一个成员的替代实现，即operator[]()的非const版本，它返回字符串中给定偏移量处字符的引用。5 对于一个普通

5. COW拥护者可能会抱怨，COW与非COW之间的差异在可能变异的函数（如operator[]()的非const版本）中最为明显。这是事实，但这是展示非COW与各种COW风格之间实现差异的最快、最清晰的示例函数。





(non-COW) 实现，看起来大概是这样，其中 buf_ 是指向 String 对象内部缓冲区的指针，用于存储其表示：

```
// Plain non-COW operator[] (non-const version).
//
char& String::operator[]( size_t n )
{
    return buf_[n];
}
```

COW 实现看起来也差不多，只是它必须首先确保表示未共享（在 operator[]() 的情况下，函数应返回非 const 引用的原因以及表示应标记为不可共享的原因也有其道理，但这与本节无直接关系，因此我将省略；有关更多细节，请参见第 16 条）：

```
// COW operator[] (non-const version).
//
const char& String::operator[]( size_t n )
{
    EnsureUnique();
    return data_->buf[n];
}
```

这一切的关键在于 EnsureUnique() 内部针对不同 COW 变体需要做什么。以下是简化的实现，忽略了“不可共享”标志和其他更复杂的操作。这里 data_ 指向内部（可能共享）的表示，其中包括引用计数（refs）：

```
// Thread-unsafe COW: no locks.
//
void String::EnsureUnique() const
{
    if (data_->refs > 1 )
    {
        StringBuf* newdata = new StringBuf( *data_ );
        --data_->refs; // now all the real work is
        data_ = newdata; // done, so take ownership
    }
}
```

```
// Thread-safe COW: atomic integer operations.
//
// Uses atomic integer calls to serialize access
// to data_->refs. Note that the IntAtomic* calls
// are not necessarily function calls, but can be
// as efficient as a native assembler instruction.
// They still introduce overhead, however, because
// EnsureUnique must be called by every possibly-
// mutating String function, and the IntAtomic*
// operations are slower than normal integer
// operations.
// void String::EnsureUnique() const
void String::EnsureUnique() const
{
    if (IntAtomicCompare( data_->refs, 1 ) > 0 )
    {
        StringBuf* newdata = new StringBuf( *data_ );
        if ( IntAtomicDecrement( data_->refs ) < 1 )
        {
            delete newdata; // just in case two threads
            data_->refs = 1; // are trying this at once
        }
        else
        { // now all the real work is
            data_ = newdata; // done, so take ownership
        }
    }
}
```

```
// Thread-safe COW: mutexes.
// Each data_ buffer contains a mutex object for
// serializing access to data_->refs.
// This method is needlessly inefficient, but it is
// used in some popular commercial string libraries.
// EnsureUnique still is called by every possibly-
// mutating String function, but the overhead is
// worse than with IntAtomic* functions.
void String::EnsureUnique() const
{
    Lock<Mutex> l(data_->m); // -------
    if ( data_->refs > 1 )
    {
        StringBuf* newdata = new StringBuf( *data_ );
        --data_->refs;
        data_ = newdata;
    }
    l.Unlock(); // -------
}
```

COW 始终会增加开销，尤其是当需要使其线程安全时。但这应表明，当仅靠原子整数操作就足够时，没有理由使用像互斥锁这样不可辩驳的低效方式。

## 实际数据

“必要”与“不可辩驳”的开销之间的差异可能非常显著。以下是第 16 条和附录 B 测试结果的一个示例（完整的测试框架源代码可通过本书网页上的链接下载：http://www.gotw.ca/publications/mxc++.htm，如果你想在自己的系统上尝试）。我在这里展示的测试在紧凑循环中复制 50 字符的字符串。三分之一的副本从未被修改（这是 COW 优化的经典案例，完全避免了深拷贝）；其余的复制字符串各被修改恰好一次。我展示了 String 类六种变体的结果：

- "Plain" 是普通的非 COW 字符串。
- "Plain_FastAlloc" 与 Plain 相同，但使用优化的内存分配器而不是默认的 operator new() 分配器（不过，在我的测试编译器平台上，后者本身也非常出色）。
- "COW_Unsafe" 是高效但线程不安全的 COW 字符串。
- "COW_AtomicInt" 是高效的线程安全 COW 字符串，使用原子整数操作来序列化对引用计数的访问。
- "COW_CritSec" 与 AtomicInt 相同，但使用 Win32 临界区锁而不是原子整数操作。
- "COW_Mutex" 与 AtomicInt 相同，但使用 Win32 互斥锁而不是原子整数操作。

以下是我在手头的一个编译器和 Windows 平台上得到的示例结果。请注意，其他编译器和平台上的结果可能会有所不同；有关更多结果数字以及可在自己的系统上编译和尝试的源代码链接，请参见附录 B。

| 字符串实现策略 | 耗时（数值越小越好） |
|---|---|
| Plain | 1530ms |
| Plain_FastAlloc | 390ms |
| COW_Unsafe | 1380ms |
| COW_AtomicInt | 1750ms |
| COW_AtomicInt2 | 1490ms |
| COW_CritSec | 7800ms |
| COW_Mutex | 23010ms |

当然，这只是一个场景，它可能与你的程序使用字符串的方式典型也可能不典型。我勾勒这些结果的主要目的是说明以下几点：

- 线程安全的 COW 必然比线程不安全的 COW 效率低。在此测试中，线程安全开销决定了 COW 是优化还是反优化。
- 实现不佳的线程安全 COW（具体来说是 COW_CritSec，它的实现方式与某个流行字符串库相同）会带来严重的性能惩罚。注意：如果你的平台缺乏原子整数操作，你别无选择，只能使用更重量级的方案。那么 COW 在几乎所有情况下都会成为严重的反优化。
- 想要优化并没有错，但更好的（也更简单）优化是优化内存分配，而不是深拷贝。还要注意，优化分配器没有线程安全影响。教训：不要猜测。进行测量。只有在测量出真正的瓶颈所在后再进行优化。（当然，你也可以选择同时进行两项优化。但开发时间永远不是无限的。哪一项在这里性价比更高？）
- 再次强调，这个测试框架是单线程的。无论你是否需要，只要使用为可能的多线程使用而构建的库，就要为开销买单。

如第 16 条所讨论，还有其他有趣的结果。其一是，在使用默认分配器相当高效的编译器上测试较大字符串时，COW 的优势不在于避免了内存分配的开销，而在于避免了复制字符串中字符的开销——这个结果你可能会觉得惊讶。

## 现实世界示例：C++ 的 basic_string

你可能会想这些错误的优化是否真的会影响你。答案很可能是肯定的。常见的例子是，如果你使用带有字符串类的面向对象语言，你很可能会受到影响。

从历史上看，COW 长期以来一直是许多库中针对各种数据结构（包括字符串）的流行优化。正因如此，标准 C++ basic_string 模板被有意地指定为允许供应商生成使用 COW 的符合标准的实现。也许不出所料，我所熟悉的所有早期实现都如此做了，尽管 COW 本身也会带来一些开销，更难编码，并且是微妙错误和交互的常见来源。

几年前，我们团队引入了某供应商的标准 C++ 库实现，并在单线程环境下进行了测试。随后我们开启多线程开关重新构建了库，却发现许多程序运行速度比之前慢了好几倍。“问题出在哪里？”我们挠着头纳闷。“在测试框架中看起来没问题。我们也对自己的代码做了一些更改；会是那个原因吗？我们是否比预期更频繁地在某些高级别互斥锁上阻塞？我们在哪里引入了低效？”

使用性能分析器进行一点调查工作定位了问题，但只让谜团更加深重。我们的程序将大部分执行时间都花在获取和



释放锁，远超我们自己的代码所执行的锁操作所能合理预期的程度。那么，所有的锁操作究竟来自哪里呢？

出于好奇，我们进一步调查，最终发现了问题所在。花几分钟时间查看该库的源代码后，我们发现，这个供应商（和许多其他供应商一样）在其 basic_string 的实现中使用了 COW 优化。当然，我们广泛使用标准 C++ 字符串，而不是 C 风格的 char*，几乎每个字符串操作都会导致获取并释放一个锁。

我们花了几分钟时间，编写了一个十行左右的示例程序，在定时循环中执行一些合理的字符串操作。在该库的多线程构建版本下运行，比单线程构建版本慢了 34 倍。我们报告了这个问题，但据我所知，该库至今仍在使用 COW——而且是一种不必要的低效 COW 实现。供应商的名字并不重要，因为直到最近，Windows 和其他平台上所有最流行的 basic_string 实现都使用了 COW。并非所有基于 COW 的实现都这么低效，但有些确实如此。

好消息是，在我于 2001 年撰写本文时，我终于可以报告，我们的整个行业似乎正在远离 basic_string 的 COW 实现。越来越多的新版本编译器随附的 C++ 标准库中仅包含非写时复制字符串。这是好消息，这主要是因为我们程序员越来越多地编写多线程应用程序，并注意到这些问题，撰写相关文章，而供应商也已经注意到了。为我们提供快速工具符合供应商的利益，这里的“快速”指的是“在我们使用它们的方式下快速”，而如今这已意味着在多线程环境中快速。

坏消息是，唉，并非所有供应商都已转向非 COW 字符串。因此，你自然而然的下一个问题应该是：

## “我是否受影响？”

如果你使用的是为可能的多线程用途构建的库，并且性能对你很重要，那么你可以并且应该做我们做过的同样事情。对你的代码进行性能分析，以确定你最常用的数据结构。按成员函数命中次数来进行，而不一定是按在函数中花费的时间。创建在循环中操作这些数据结构的示例程序，并计时这些程序在相应库的单线程和多线程版本下的运行情况。如果存在显著差异，请告知你的供应商，尤其是当你能从差异的大小判断出它是否不如必要时那么高效时。

库实现者通常是合理的人。当然，我遇到的所有人都是如此。向客户提供最高质量的代码是他们的职责。如果他们能相对于其他库供应商获得竞争优势，他们通常很乐意听取并提供。在大多数情况下，摆脱 COW 实现属于“好优化”类别（而通用库最关心的是“大多数情况”）。

那么，为什么 COW 和类似的“优化”在历史上如此普遍呢？可能最大的原因是惯性和岁月的重量。COW 在几十年里一直是一种常见的优化。即使在 1990 年代末，尽管关于多线程代码的行业报道量很大，但我们作为一个行业究竟在多大程度上真正编写多线程业务应用程序，远非显而易见。这终于在改变。现在，随着库供应商越来越清楚地认识到，其相当一部分客户正在使用其库的多线程构建版本，几家主要供应商已经决定放弃诸如写时复制之类的可能的虚假优化。在我看来，以及对许多人来说，这是一件好事。希望其余的供应商也能效仿。

COW 在多线程程序中造成的性能惩罚可能令人震惊。不过，请记住，问题不仅仅在于 COW。任何以某种方式“在内部”连接两个对象的共享信息优化，都会有相同的问题。

## 总结

优化复杂数据结构本身没有问题。坏消息是，一些非常常见的优化方法实际上并不总是优化，反而可能带来性能惩罚，随着越来越多的人编写多线程程序或与编写多线程程序的人共享库，这种惩罚会变得更加明显——尤其是当库因缺乏线程安全问题经验而被不必要地编写得低效时。

好消息是，其他优化可以产生相同的效果，但在多线程模式下不会产生性能影响。例如，在 C++ 中，通过自定义 operator new() 提供优化的自定义分配器，通常是处理内存分配性能问题的好方法。特别是对于字符串，小字符串优化（将小字符串存储在 String 对象本身中，而不是在单独的缓冲区中）一次又一次地提供了可靠的性能结果，完全避免了低于阈值大小的字符串的内存分配。

诀窍在于使用真正的优化，而不是一种常常无意中仅针对单线程使用优化库代码的虚假优化。

本页故意留空

## 附录 B：单线程与多线程安全字符串实现的测试结果

本附录包含第 16 条和附录 A 的补充详细信息。测试框架源代码可以通过本书网页 http://www.gotw.ca/publications/mxc++.htm 上的链接下载，如果你想在自己的系统上尝试的话。

### 方法

为了评估 COW，我对三种类型的函数进行了测量：

- 复制（COW 发光发热的地方，其存在的理由）
- 可能触发重新分配的修改操作（由 Append() 表示，它会逐渐增加长度；这是为了确保得出的任何结论都能考虑到正常字符串使用导致的定期重新分配开销）
- 可能发生修改但不足以触发重新分配的长度变化，或者根本不会实际修改字符串的操作（由 operator[]() 表示）

结果发现，最后两种操作每次操作都会产生恒定（且相互相差约 20%）的开销，可以大致合并在一起考虑。为简化起见，假设修改并扩展操作（如 Append()，开销 235ms）和可能发生修改的操作（如 operator[]()，开销 280ms）出现频率大致相同，那么在此实现中，COW_AtomicInt 对修改和可能发生修改操作的开销约为每 1,000,000 次操作 260ms。

最后，对于 2(a) 和 2(b) 中的每一种，我首先使用下面“原始测量”中显示的数据手动计算出预期相对性能的粗略预测，然后运行测试以检查实际性能。

### 情况 2(a) 的摘要：

### 预测

| COW_AtomicInt 开销 | 普通开销 |
|---|---|
| 1M 次浅拷贝和析构 400 | 1M 次深拷贝和析构 1600 |
| 667K 次修改 ??? | ??? |
| 667K 次深拷贝 1060 | |
| 667K 次深拷贝的额外开销 ??? | |
| 667K 次修改的额外开销 175 | |
| 1635+ | 1600+ |

### 测试

（在紧密循环中制作副本，并用单个 Append 修改其中 33%，用单个 op[] 修改另外 33% 的程序）

使用长度为 50 的字符串运行 1,000,000 次迭代：

- Plain_FastAlloc 642ms 副本: 1000000 分配: 1000007
- Plain 1726ms 副本: 1000000 分配: 1000007
- COW_Unsafe 1629ms 副本: 1000000 分配: 666682
- COW_AtomicInt 1949ms 副本: 1000000 分配: 666682
- COW_AtomicInt2 1925ms 副本: 1000000 分配: 666683
- COW_CritSec 10660ms 副本: 1000000 分配: 666682
- COW_Mutex 33298ms 副本: 1000000 分配: 666682

### 情况 2(b) 的摘要：

### 预测

| COW_AtomicInt 开销 | 普通开销 |
|---|---|
| 1M 次浅拷贝和析构 400 | 1M 次深拷贝和析构 1600 |
| 1.5M 次修改 ??? | ??? |
| 500K 次深拷贝 500K 次深拷贝的额外开销 800 | |
| 1.5M 次修改的额外开销 ??? | |
| 390 1590+ | 1600+ |





## 测试

(在紧密循环中制作副本的程序，并用三个 Append 修改其中的 25%，并用三个 operator[] 修改另外 25%)

```
Running 1000000 iterations with strings of length 50:
Plain_FastAlloc 683ms copies: 1000000 allocs: 1000007
Plain 1735ms copies: 1000000 allocs: 1000007
COW_Unsafe 1407ms copies: 1000000 allocs: 500007
COW_AtomicInt 1838ms copies: 1000000 allocs: 500007
COW_AtomicInt2 1700ms copies: 1000000 allocs: 500008
COW_CritSec 8507ms copies: 1000000 allocs: 500007
COW_Mutex 31911ms copies: 1000000 allocs: 500007
```

### 原始测量

### 测试常量复制和销毁：Cow 的目标案例

### 注意：

- COW_AtomicInt 创建和销毁常量副本的时间始终超过普通非线程安全 COW 的两倍。
- 对于每个随后被修改的字符串副本，COW_AtomicInt 都会增加恒定的不可恢复开销（每 1,000,000 次操作 400ms），不计及其他操作的开销。
- 对于小字符串，COW 的主要优势大部分可以通过使用更高效的分配器或小字符串优化在不使用 COW 的情况下获得（有关小字符串优化的更多信息，请参见附录 A）。当然，你也可以实现多种优化——将 COW 与高效分配器和/或小字符串优化结合使用。
- COW 对大字符串的主要优势不在于避免分配，而在于避免字符复制。

```
Running 1,000,000 iterations with strings of length 10:
Plain_FastAlloc 495ms copies: 1000000 allocs: 1000003
Plain 1368ms copies: 1000000 allocs: 1000003
COW_Unsafe 160ms copies: 1000000 allocs: 3
COW_AtomicInt 393ms copies: 1000000 allocs: 3
COW_AtomicInt2 433ms copies: 1000000 allocs: 4
COW_CritSec 428ms copies: 1000000 allocs: 3
COW_Mutex 14369ms copies: 1000000 allocs: 3
```

```
Running 1,000,000 iterations with strings of length 50:
Plain_FastAlloc 558ms copies: 1000000 allocs: 1000007
Plain 1598ms copies: 1000000 allocs: 1000007
COW_Unsafe 165ms copies: 1000000 allocs: 7
COW_AtomicInt 394ms copies: 1000000 allocs: 8
COW_AtomicInt2 412ms copies: 1000000 allocs: 8
COW_CritSec 413ms copies: 1000000 allocs: 7
COW_Mutex 1413ms copies: 1000000 allocs: 7
```

### 运行 1,000,000 次迭代，字符串长度为 100：

```
Plain_FastAlloc 708ms copies: 1000000 allocs: 1000008
Plain           1884ms copies: 1000000 allocs: 1000008
COW_Unsafe      171ms  copies: 1000000 allocs: 8
COW_AtomicInt   391ms  copies: 1000000 allocs: 9
COW_AtomicInt2  412ms  copies: 1000000 allocs: 9
COW_CritSec     434ms  copies: 1000000 allocs: 8
COW_Mutex       14129ms copies: 1000000 allocs: 8
```

### 运行 1,000,000 次迭代，字符串长度为 250：

```
Plain_FastAlloc 1164ms copies: 1000000 allocs: 1000011
Plain           5721ms copies: 1000000 allocs: 1000011 [*]
COW_Unsafe      176ms  copies: 1000000 allocs: 11
COW_AtomicInt   393ms  copies: 1000000 allocs: 11
COW_AtomicInt2  419ms  copies: 1000000 allocs: 12
COW_CritSec     443ms  copies: 1000000 allocs: 11
COW_Mutex       14118ms copies: 1000000 allocs: 11
```

### 运行 1,000,000 次迭代，字符串长度为 1,000：

```
Plain_FastAlloc 2865ms copies: 1000000 allocs: 1000014
Plain           4945ms copies: 1000000 allocs: 1000014
COW_Unsafe      173ms  copies: 1000000 allocs: 14
COW_AtomicInt   390ms  copies: 1000000 allocs: 14
COW_AtomicInt2  415ms  copies: 1000000 allocs: 15
COW_CritSec     439ms  copies: 1000000 allocs: 14
COW_Mutex       14059ms copies: 1000000 allocs: 14
```

### 运行 1,000,000 次迭代，字符串长度为 2,500：

```
Plain_FastAlloc 6244ms copies: 1000000 allocs: 1000016
Plain           8343ms copies: 1000000 allocs: 1000016
COW_Unsafe      179ms  copies: 1000000 allocs: 16
COW_AtomicInt   397ms  copies: 1000000 allocs: 16
COW_AtomicInt2  413ms  copies: 1000000 allocs: 17
COW_CritSec     446ms  copies: 1000000 allocs: 16
COW_Mutex       14070ms copies: 1000000 allocs: 16
```

### 测试 Append()：始终变化并定期重新分配的操作

### 注意：

- Plain 始终优于 COW。
- 与 Plain 相比，COW_AtomicInt 的开销随字符串长度变化不大，在每 1,000,000 次操作中大约保持恒定为 235ms。
- 与 COW_Unsafe 相比，COW_AtomicInt 的开销随字符串长度变化不大，在每 1,000,000 次操作中大约保持恒定为 110ms。
- 较长字符串的整体性能持续改善归因于分配策略（参见第 13 条），而非 COW 与 Plain 的问题。

| 标签 | 时间 | 副本 | 分配 |
|---|---|---|---|
| Plain_FastAlloc | 302ms | 0 | 272730 |
| Plain | 565ms | 0 | 272730 |
| COW_Unsafe | 683ms | 0 | 272730 |
| COW_AtomicInt | 844ms | 0 | 272730 |
| COW_AtomicInt2 | 844ms | 0 | 363640 |
| COW_CritSec | 825ms | 0 | 272730 |
| COW_Mutex | 8419ms | 0 | 272730 |

| 标签 | 时间 | 副本 | 分配 |
|---|---|---|---|
| Plain_FastAlloc | 218ms | 0 | 137262 |
| Plain | 354ms | 0 | 137262 |
| COW_Unsafe | 474ms | 0 | 137262 |
| COW_AtomicInt | 588ms | 0 | 137262 |
| COW_AtomicInt2 | 536ms | 0 | 156871 |
| COW_CritSec | 607ms | 0 | 137262 |
| COW_Mutex | 7614ms | 0 | 137262 |

| 标签 | 时间 | 副本 | 分配 |
|---|---|---|---|
| Plain_FastAlloc | 182ms | 0 | 79216 |
| Plain | 257ms | 0 | 79216 |
| COW_Unsafe | 382ms | 0 | 79216 |
| COW_AtomicInt | 492ms | 0 | 79216 |
| COW_AtomicInt2 | 420ms | 0 | 89118 |
| COW_CritSec | 535ms | 0 | 79216 |
| COW_Mutex | 7810ms | 0 | 79216 |

| 标签 | 时间 | 副本 | 分配 |
|---|---|---|---|
| Plain_FastAlloc | 152ms | 0 | 43839 |
| Plain | 210ms | 0 | 43839 |
| COW_Unsafe | 313ms | 0 | 43839 |
| COW_AtomicInt | 438ms | 0 | 43839 |
| COW_AtomicInt2 | 366ms | 0 | 47825 |
| COW_CritSec | 485ms | 0 | 43839 |
| COW_Mutex | 7358ms | 0 | 43839 |

| 标签 | 时间 | 副本 | 分配 |
|---|---|---|---|
| Plain_FastAlloc | 123ms | 0 | 14000 |
| Plain | 149ms | 0 | 14000 |
| COW_Unsafe | 275ms | 0 | 14000 |
| COW_AtomicInt | 384ms | 0 | 14000 |
| COW_AtomicInt2 | 299ms | 0 | 15000 |
| COW_CritSec | 421ms | 0 | 14000 |
| COW_Mutex | 7265ms | 0 | 14000 |

| 标签 | 时间 | 副本 | 分配 |
|---|---|---|---|
| Plain_FastAlloc | 122ms | 0 | 6416 |
| Plain | 148ms | 0 | 6416 |
| COW_Unsafe | 279ms | 0 | 6416 |
| COW_AtomicInt | 380ms | 0 | 6416 |
| COW_AtomicInt2 | 304ms | 0 | 6817 |
| COW_CritSec | 405ms | 0 | 6416 |
| COW_Mutex | 7281ms | 0 | 6416 |

### 测试 Operator[]()：可能发生变化但从不实际变化的操作

### 注意：

- Plain 始终远远优于 COW。
- 结果与字符串长度无关。
- 与 Plain 相比，COW_AtomicInt 的开销恒定，约为每 1,000,000 次操作 280ms。
- COW_AtomicInt2 在此测试用例中表现更好，但 COW_AtomicInt 总体表现更佳。因此，我将重点将其与 Plain 进行比较。

```
[10x iterations] Running 10000000 iterations with strings of length 10:
Plain_FastAlloc 3ms copies: 0 allocs: 3 [*]
Plain 2ms copies: 0 allocs: 3 [*]
COW_Unsafe 1698ms copies: 0 allocs: 3
COW_AtomicInt 2833ms copies: 0 allocs: 3
COW_AtomicInt2 2112ms copies: 0 allocs: 4
COW_CritSec 3587ms copies: 0 allocs: 3
COW_Mutex 71787ms copies: 0 allocs: 3
```

[*] 结果在测量误差范围内。两者均在 0ms 到 9ms 之间变化。

### 测试各种整数递增/递减操作

### 测试摘要：

- “plain” 在普通非易失性 int 上执行操作
- “volatile” 是唯一使用易失性 int 的情况
- “atomic_c” 使用 Win32 InterlockedXxx() 操作
- “atomic_asm” 使用内联 x86 汇编锁定整数操作

### 注意：

- ++atomic 的耗时仅为 ++volatile 和未优化的 ++plain 的三倍
- ++atomic 不会产生函数调用开销

```
[100x iterations] Running 100000000 iterations for integer operations:
++plain 2404ms, counter=1000000000
--plain 2399ms, counter=0
++volatile 2400ms, counter=1000000000
--volatile 2405ms, counter=0
++atomic 7480ms, counter=1000000000
--atomic 9340ms, counter=0
```





```
++atomic_asm 8881ms, counter=100000000
--atomic_asm 10964ms, counter=0
```

以下是关于各种 x86 汇编实现的 IntAtomicIncrement() 相对耗时的几点补充说明。耗时是在与上述相同条件下测得的，可以直接比较（即上文实际使用的那个）：

| 指令 | 耗时 |
|---|---|
| __asm mov eax, 1 __asm lock xadd i, eax __asm mov result, eax | ~11000ms |
| __asm mov eax, 1 __asm lock xadd i, eax | ~10400ms |
| __asm lock inc i | ~8900ms |

请注意，非原子版本要好得多，且直接对应“普通”耗时。

```
__asm inc i ~2400ms
```

结论：确实，x86 LOCK 指令会引入开销，即使在单 CPU 机器上也是如此。这很自然，也是可以预料到的，但我特别指出这一点，因为过去有些人曾声称没有区别。

最后，请注意，Win32 原子整数函数显然不会产生函数调用开销。切勿假设——要测量。

## 测试框架

我编写的测试框架和示例 String 实现可通过《更多卓越 C++》主页以电子形式获取，网址为 http://www.gotw.ca/publications/mxc++.htm。

本页故意留空

## 参考书目

- [Alexandrescu00a] A. Alexandrescu. “Traits on Steroids” (C++ Report 12(6), June 2000).
- [Alexandrescu00b] A. Alexandrescu. “Mappings Between Types and Values” (C/C++ Users Journal C++ Experts Forum, 18(10), October 2000). 可在线查阅：http://www.gotw.ca/publications/mxc++/aq_mappings.htm.
- [Alexandrescu01] A. Alexandrescu. Modern C++ Design (Addison-Wesley, 2001).
- [C++98] ISO/IEC 14882:1998(E), Programming Languages—C++ (ISO and ANSI C++ standard).
- [Gamma95] E. Gamma, R. Helm, R. Johnson, and J. Vlissides. Design Patterns: Elements of Reusable Object-Oriented Software (Addison-Wesley, 1995).
- [GotW] H. Sutter. Guru of the Week (http://www.gotw.ca/gotw).
- [Henney00] K. Henney. “From Mechanism to Method: Substitutability” (C++ Report, 12(5), May 2000). 可在线查阅：http://www.gotw.ca/publications/mxc++/kh_substitutability.htm.
- [Koenig99] A. Koenig. “Changing Containers Iteratively” (C++ Report, 11(2), February 1999).
- [Knuth97] D. Knuth. The Art of Computer Programming, Vol. 1, Fundamental Algorithms, 3rd Edition (Addison-Wesley, 1997).
- [Lippman98] S. Lippman and J. Lajoie, C++ Primer, 3rd Edition (Addison-Wesley, 1998).
- [Liskov88] B. Liskov. “Data Abstraction and Hierarchy” (SIGPLAN Notices, 23(5), May 1988).
- [Meyers96] S. Meyers. More Effective C++ (Addison-Wesley, 1996).
- [Meyers97] S. Meyers. Effective C++, 2nd Edition (Addison-Wesley, 1997).
- [Meyers99] S. Meyers. Effective C++ CD: 85 Specific Ways to Improve Your Programs and Designs (Addison-Wesley, 1999).
- [Meyers01] S. Meyers. Effective STL (Addison-Wesley, 2001).
- [Murray93] R. Murray. C++ Strategies and Tactics (Addison-Wesley, 1993), 第 70–72 页.
- [Niec00] T. Niec. “Optimizing Substring Operations in String Classes” (C/C++ Users Journal, 18(10), October 2000).
- [Stroustrup94] B. Stroustrup. The Design and Evolution of C++, 第 15.4.2 节 (Addison-Wesley, 1994).
- [Stroustrup00] B. Stroustrup. *C++程序设计语言 特别版* (Addison-Wesley, 2000).
- [StroustrupFAQ] B. Stroustrup. "C++ Style and Technique FAQ." 可在线查阅：http://www.gotw.ca/publications/mxc++/bs_constraints.htm.
- [Sutter00] H. Sutter. *卓越 C++* (Addison-Wesley, 2000).
- [Sutter01] H. Sutter. "Virtuality" (*C/C++ 用户期刊*, 19(9), September 2001).

## 索引

- #define, 参见 macros
- #pragma, 218

### A

- AboutToModify, 91–114
- Abrahams, David, 138, 140, 142
- accumulate, 77–78
- ACE, 104
- Adams, Douglas, 引用, 22
- Adaptor 模式, 179–180
- advance, 示例用法, 10
- Alexandrescu, Andrei, 25, 271
- Append, 86–103, 263–269
- array(s),
  - auto_ptr 和, 参见 auto_ptr, 数组和
  - vector, 和 参见 vector, C 数组和
  - 零长度, 177–178
- Array, 65–68
- 赋值, 模板化, 参见 template(s),
  - 赋值
- 关联容器, 参见 容器, 关联
- 原子整数操作, 107–114, 256–258, 269
- auto_array, 178–179
- auto_ptr, 135–148, 175–199
  - 数组和, 175–182
  - 示例用法, 93
  - 成员, 相关问题, 148, 182–187
  - Pimpl 惯用法 和, 参见 Pimpl 惯用法, auto_ptr
  - 和
  - swap 和, 145
  - vector 与, 181–182
- auto_ptr_new, 137–140

### B

- basic_ios, 3–4
  - rdbuf, 3–4
- basic_istream, 1–5
- basic_ostream, 1–5, 20
- basic_string, 20, 113, 195, 197
  - copy-on-write 和, 259–260
  - 另参见 copy-on-write
  - 引用计数, 不应得的, 113, 248
- bazooka, const_cast, 58
- Bester, Alfred, 55
- bitset, 41–43
- bitvector, 43
- bool,
  - vector 和, 参见 vector, vector<bool>
- bprd, 11–12
- 缓冲区增长策略, 参见 String, 增长策略

### C

- C 数组,
  - vector 和, 参见 vector, C 数组和
- C/C++ Users Journal, xii
- C++ 标准, 271
- C++ Report, xii
- capacity, 参见 vector, capacity
- Cargill Widget 示例, 141–149
- char_traits, 5, 20, 195
- <cheaders> 风格, 237–238
- ChooseRep, 71–73, 76
- ci_char_traits, 提及, 5
- cin, 2
- Clamage, Steve, xiv, 140
- class.
  - 局部, 207–209
  - 嵌套, 207–209
- Clone, 19–32, 193–199
- Cloneable, 19, 25–29
- ColorMatch, 77–79
- Colossal Cave adventure, 引用, 22
- Combination, 76
- concurrency, 参见 multithreading
- 能量守恒, 93
- const_cast, 53, 55, 57–58
- Constraints, 24–28
- constructor,
  - 异常, 参见 exception(s), constructor
  - 模板化, 参见 template(s), constructor
  - 用于包含要求强制代码, 22–23
- 容器要求, 36–45
- container(s),
  - 关联, 参见 set; map
  - 代理, 41–45
  - 取指针和引用, 38
  - vector<bool>, 参见 vector, vector<bool>
- containment, 参见 delegation
- conversion operators, conversion
- conversion operators, 参见 operator(s), conversion
- copy, 示例用法, 9, 87–88, 92–93
- copy initialization, 参见 initialization, direct versus copy
- copy,
  - copy, 参见 write.
  - copy_also String, Optimized::String
  - basic_string 和, 259–261
  - 历史上流行, 261
  - multithreading 和, 104–114, 248, 253–269
  - mutating or possibly-mutating operations 和, 251
  - 优化分配与 char 复制, 259
  - 性能, 111–114
  - 示例耗时, 263–269
- count, 79
- CountColor, 72, 74
- CountedPtr, 17–18
- CountPlace, 71, 73
- counting, 151–153
- cout, 2
- COW, 参见 copy-on-write
- crashes, 参见 intermittent crashes
- CreateFrom, 194–199
- Customer, 58
- debugger, 启动, 参见 DieDieDie
- declarations,
  - forward, 226–228
  - recursive, 201–206
- Decorator 模式, 170
- Decrement, 18
- deep copy, 108–109
  - 另参见 copy-on-write
- Del Rey, Lester, 55
- delete,
  - 数组形式和 auto_ptr, 176–182
- dependent names, 33
- deque, 1, 46–53
- deque<bool>, 45
- derivation, 参见 inheritance
- destructor(s),
  - 用于包含要求强制代码, 22–23
  - pre-destructor, 131
  - public versus virtual, 168–169
- Dewhurst, Steve, xiv
- direct initialization, 参见 initialization, direct versus copy
- DieDieDie
  - copy, 171–172
- Dining Philosophers Problem, 隐喻, 252
- distance 示例用法, 10
- distance, 示例, 184
- double delete, 示例, 184
- Dr. Dobb's Journal, xii
- Dreaded Diamond of Death, 156
- Dynamic_cast, 示例用法, 160–162
- thrown from base or member constructors, 116–126
- exception safety,
  - assignment 和, 142, 146
  - coupling 和, 151–153
  - design 和, 147–148
  - guarantees, 142
  - Swap 和, 142
- extensibility, 5–6

### F

- find, 43
- find_if, 12–17, 76
- FindCustomer, 47
- FlagThr, 7–9, 10, 15–17
- FlagWithImpl, 16–17
- flip, 42
- food, 参见 Dining Philosophers Problem
- for_each, 示例用法, 72
- forward declarations, 参见 declarations, forward
- forward iterators, 参见 iterator(s), forward
- FpDoubleInt, 202
- Friend, 滥用, xii, 3, 77, 77, 245
- friend
  - 使用 friend 控制虚函数可访问性, 172–174
- front, 42
- FuncPtr, 201–206
- function try blocks, 参见 try, function try blocks
- functions, nested, 参见 nested functions, simulating
- <cheader> 风格, 237–238
- Heinlein, Robert A., 55, 114
- Helm, Richard, 271
- Henney, Kevlin, xiv, 150, 271
- Hickin, John, 14
- "holy army", 125
- Holmes, Sherlock, 引用, 124
- Hyslop, Jim, xiv

### I

- ifstream, 示例用法, 3–4
- IITO, 参见 Is-Implemented-In-Terms-Of
- incrementing, 参见 operator(s), ++
- Increment, 18
- indigestion, compiler, 136
- inheritance,
  - delegation versus, 149–153
  - multiple, 155–158
  - simulating, 159–166
  - Siamese Twin Problem, 162–166
  - requiring, 19–32
  - testing for, 参见 Also IsDerivedFrom
  - unnecessary use of, 149–153
  - virtual, 136
- initialization
  - function, versus copy, 224–226
  - initializer lists
    - dangers of resource acquisition and, 123
- inline, 83–86
- inner_product, 77
- instantiated_type, 32–36
- instantiation of templates, 参见 template(s), instantiation
- interface classes, 158
- intermittent crashes, 250
- IntAtomic..., 参见 atomic integer operations
- integers,
  - manipulating atomically, 参见 atomic integer operations
- Is-A, 149–153
  - 另参见 Liskov Substitutability Principle (LSP)
- IsAnyElementGreaterThanFive, 12–13
- IsDerivedFrom, 25–29
- Is-Implemented-In-Terms-Of, 149–153
- IsOk, 118, 121
- Is-Substitutable-For-A, 149–153
  - 另参见 Liskov Substitutability Principle (LSP)
- istream, 参见 basic_istream
- istream_with_assign, 2




## I
- iterator_traits, 20
- 迭代器(s)
  - 距离和, 10
  - 前向, 示例用法, 6-10
  - 通过一个修改 set 或 map, 53-59
  - 指针与, 39
  - 随机访问, 10
  - 范围, 12
  - 特性, 10
  - 有效性, 62-64

## J
- 约翰逊, 拉尔夫, 271

## K
- 坎泽, 詹姆斯, 140
- 科隆, 约翰, 164
- 科尼格, 安德鲁, ix-xiv, 271
- 克努斯, 唐纳德, 271

## L
- 拉乔瓦, 乔塞, xii, 271
- 拉丁语, 滥用, 114, 212
- 长度, 95-114
- less, 54
- 生命周期
- 利普曼, 斯坦, xii, 271
- 利斯科夫, 芭芭拉, 149, 271
- 利斯科夫替换原则 (LSP), 149-153
- 局部类, 参见 类, 局部
- 锁, 251-252, 257
- 锁定, 参见 写时复制
- LSP, 参见 利斯科夫替换原则 (LSP)

## M
- 宏, 60, 215-222
- make_pair, 53, 56
- 曼奇尼, 德米斯, xiv
- map, 1, 53-59
  - 示例用法, 39
  - find, 43
  - 键和, 54-59
- 主密码, 69-81
- max, 218-222
- 成员模板, 参见 template(s), 成员模板
  - 实例化, 参见 template(s), 实例化
- 迈耶斯, 斯科特, xii, xiv, 148, 271
- MI, 参见 继承, 多重
- min, 79

## N
- 模态操作, 弱点, 130
- multimap, 参见 map
- 多重继承, 参见 继承, 多重
- multiset, 参见 set
- 多线程, 另见 String, 优化: String
  - 优化和, 103-114, 247-269
- 默里, 罗布, 271
- mutable, 56-57
- mutex, 107
- Mutex, 107-131, 251
- myproject_last.h, 243-244
- 命名空间(s), 231-244
  - 文件与函数作用域, xiii
  - 迁移至, 235-244
  - 限定, xiii
  - 使用, xiii
- 嵌套类, 参见 类, 嵌套
- 嵌套函数, 模拟, 206-215
- 尼克, 托迪, 271
- 尼文, 拉里, 55, 114
- 讷尔高, 亨里克, 179
- 空指针, 0
- numeric_limits, 20

## O
- 混淆, 3, 215
- 对象(s)
  - 生命周期, 116-119, 138
  - 对象切割, 192
  - 临时对象, 138
- ODR, 参见 唯一定义规则
- ofstream, 示例用法, 3
- omniORB, 104
- omnithread, 104
- 唯一定义规则, 237
- 运算符(s),
  - *, 18, 40, 189-199
  - &, 40
  - <, 54
  - ->, 18, 189-199
  - ++, 59-64
  - 优先级与后自增, 61
- O, 11-18, 32-36, 60, 72-74, 76
  - [], 38, 42, 94-114
- 转换, 78
- 优化, 83-86
  - 另见 多线程, 优化和
  - 内联和, 参见 inline
  - 过早优化, 43-45
- Optimized::String, 参见 String, Optimized::String
- 求值顺序, 132-140
- Original::String, 参见 String, Original::String
- ostream, 参见 basic_ostream
- 重载决议, 67-69
  - 另见 template(s), 重载
  - 优先非模板函数, 68

## P
- pair, 39, 54
- 括号, 宏和, 219
- 鹦鹉, 116-119
- Pimpl 惯用法, 120-121, 144-146, 189
  - auto_ptr 和, 185
  - ValuePtr 和, 187-199
- 粉红 Floyd, 119
- 指针(s), 指向字符串, 参见 operator(s), []
  - 迭代器与, 39
  - 空, 参见 空指针
  - 未初始化, 132-140
  - 通配符, 参见 野指针
- 多态的, 4
  - 使用模板, 4-5
  - 使用虚函数, 4-5
- pop_front, 49
- 后自增, 参见 operator(s), ++
- pred, 11-12
- 预析构函数, 131
- 谓词, 11-18
  - 二元, 11-14
  - 复制, 16-17
  - 应用于范围中元素的顺序未指定, 16-17
  - 引用计数和, 16-18
  - 状态和, 14-18
  - 一元, 11-14
- 前置条件, 参见 operator(s), ++
- 提示, 4-5
- 提示, 76
- 协议类, 158
- 代理容器, 参见 container(s), 代理
- 双关语, 不羁的, xiv
- 纯虚函数, 参见 虚函数, 纯
- push_front, 49

## Q
- qsort, 202

## R
- RAII 惯用法, 参见 资源获取即初始化惯用法
- rand, 示例用法, 71, 76
- rdbuf, 参见 basic_ios, rdbuf
- ReadBuf, 162-166
- 递归
  - 声明和, 参见 声明, 递归
  - 宏和, 221
- 引用, 42
- 引用计数, 写时复制 (COW) 和, 参见 写时复制
- 谓词和, 参见 谓词, 引用计数和
- 字符串, 参见 写时复制
- 引用(s), 指向字符串, 参见 operator(s), []
- 释放, 189
- remove, 6-10
- erase, 8
- 崩溃并非真正, 1
- remove-erase 技巧, 8
- remove_if, 7-10, 15-17
- remove_nth, 6-9, 10
- reserve, 参见 vector, reserve
- Reserve, 86-103, 108-109
- reset, 189
- 资源获取即初始化惯用法, 123, 139-140
  - 初始化列表和, 123
- return, 从构造函数 try 块处理器非法返回, 120
- 重用, 199
- 滚石乐队, 119
- 罗斯, 36

## S
- 施密特, 鲍比, 121
- 剪刀, 另见 迭代器(s), 有效性
  - 拿着剪刀奔跑, 迭代器有效性和, 62-64
- 序列点, 参见 求值顺序
- set, 1, 53-59
  - 键和, 54-59
- set_terminate, 125
- set_unexpected, 125
- SetError, 249-253
- 浅拷贝, 93
  - 另见 写时复制
- 副作用, 61-64
- 西克, 杰里米, 24
- sizeof
  - 数组大小和, 48
  - 有效滥用, 25-27
- sizeof, 36
- 小字符串优化, 261
- 暹罗双胞胎问题, 参见 继承, 多重, 暹罗双胞胎问题
- 切片, 参见 object(s), 切片
- 史密斯, E. E., 55
- 苏格拉底, xi
- sort, 示例用法, 65-66
- SQL 轶事, 157
- srand, 示例用法, 71, 76
- 标准 C++, 参见 C++ 标准, the
- 斯塔尼劳斯, 37
- 状态
  - 谓词, 另见 谓词, 状态和
  - 谓词, 202-204
- 状态模式, 169
- 无状态谓词, 参见 谓词, 状态和
- 无状态谓词, 参见 谓词, 状态和
- std::, 参见 命名空间(s), 限定
- 斯泰潘诺夫, 亚历克斯, 24
- 字符串, 参见 basic_string
- String,
  - 写时复制, 参见 String, Optimized::String
  - 增长策略, 88-90
  - Original::String, 86-90, 248
  - Optimized::String, 90-114, 248-254
  - 不安全性, 97-103
- StringBuf, 91-103, 256-257
- 字符串,
  - 小字符串优化, 261
- 斯特劳斯特鲁普, 比雅尼, xix, xiv, 24, 271
- swap, 51
  - auto_ptr 和, 145
- Swap, 142, 189-199
- 模板实例化, 参见 template(s), 实例化
- 模板方法模式, 171
- 模板(s),
  - 赋值, 191-193
  - 构造, 191-193
  - 实例化, 21
  - 成员模板, 示例用法, 9, 17
  - 重载, 67-69
    - 默认参数和, 67-68
  - 多态, 另见 多态, 使用模板
  - 选择替代实现, 29-32
  - 特化, 64-69
    - 显式, 65
    - 偏特化, 66
  - 特性模板, 参见 traits
  - 临时对象, 参见 object(s), 临时
  - terminate, 125, 127
  - 简洁代码, 2-3
  - 大盗, 186
  - 线程, 参见 多线程
  - 抛出,
    - 从构造函数 try 块处理器, 120
    - 流量, 另见 迭代器(s), 有效性
    - 在...中玩耍,
    - 迭代器有效性和, 62-64
  - 特性, 19-32
  - transform, 示例用法, 71-73
  - 三字符, 222
  - 三部曲, 必须包含四样东西, 168
  - try,
    - 函数 try 块, 116-119, 123
    - terminate 和, 125
- typedef, 228-231
  - 递归和, 204-205
  - typename 和, 35-36
- typename, xiii-xiv, 32-36
  - typedef 和, 35-36

## U
- Unadvise, 164
- unary_function, 12-14
- uncaught_exception, 126-131
- unexpected, 125
- 通用字符名, 222
- 不可共享字符串, 参见 String, 不可共享性
- URL 引用, 参见 Web 引用
- using-声明, 231-233
  - 不要在头文件中使用, 236-237
- using-指令, 233-234
  - 不要在头文件中使用, 236

## V
- ValidateRequirements, 23-24, 27
- value_type, 37-40
- ValuePtr, 187-199
  - 使用拷贝构造函数的深拷贝, 190-193
  - 使用特性的深拷贝, 193-199
  - 严格所有权, 188-189
- 范福特, A.E., 55
- 范温克尔, 扬·克里斯蒂安, xiv
- vector, 1, 36-53
  - bool 和, 参见 vector, vector<bool>
  - C 数组和, 46-47, 181-182
  - 容量, 49
  - 清除, 52-53
  - 连续性, 47-48
  - erase, 51
  - 增长策略, 88-90
  - reserve, 46, 48-51
  - 收缩以适应, 50
- vector<bool>, 40-45
  - 替代方案, 44-45
- 虚函数,
  - 使用 friend 的访问控制, 172-174
  - 多态和, 参见 多态, 使用虚函数
  - 纯, 167-172
  - 技术, 167-174
- 弗利西德斯, 约翰, 271
- volatile, 113
- VPTraits, 195-199

## W
- Web 引用, xiv
- 野指针, 314
- Woods 和 Crowther 的 Colossal Cave 冒险,
  - 引用, 22

## X
- X_base, 32-36
- XTraits, 13-32



## C++ 深入系列
Bjarne Stroustrup，系列编辑

![](img/f51baeab982efeb9138d200070538a86_294_0.png)

现代 C++ 设计
泛型编程与设计模式应用
著 Andrei Alexandrescu
0201704151
平装
352 页
© 2001

![](img/f51baeab982efeb9138d200070538a86_294_1.png)

加速 C++
通过示例进行实用编程
著 Andrew Koenig 和 Barbara E. Moo
020170353X
平装
352 页
© 2000

![](img/f51baeab982efeb9138d200070538a86_294_2.png)

C++ 精要
著 Stanley B. Lippman
0201485184
平装
304 页
© 2000

![](img/f51baeab982efeb9138d200070538a86_294_3.png)

C++ 网络编程，第 1 卷
掌握 ACE 与模式中的复杂性
著 Douglas C. Schmidt 和 Stephen D. Huston
0201604647
平装
398 页
© 2002

![](img/f51baeab982efeb9138d200070538a86_294_4.png)

Boost 图库
用户指南与参考手册
著 Jeremy G. Siek、Lie-Quan Lee 和 Andrew Lumsdaine
0201729148
平装
352 页
© 2002

![](img/f51baeab982efeb9138d200070538a86_294_5.png)

卓越 C++
47 个工程难题、编程问题与解答
著 Herb Sutter
0201615622
平装
240 页
© 2000

![](img/f51baeab982efeb9138d200070538a86_294_6.png)

更多卓越 C++
40 个新的工程难题、编程问题与解答
著 Herb Sutter
020170434X
平装
304 页
© 2002

![](img/f51baeab982efeb9138d200070538a86_294_7.png)

C++ 网络编程，第 2 卷
使用 ACE 与框架进行系统复用
著 Douglas C. Schmidt 和 Stephen D. Huston
0201795256
平装
384 页
© 2003

![](img/f51baeab982efeb9138d200070538a86_294_8.png)

实用 C++
构建更好软件的实用技术
著 Philip Romanik 和 Amy Muntz
0321108949
平装
352 页
© 2003

![](img/f51baeab982efeb9138d200070538a86_294_9.png)

卓越 C++ 风格
40 个新的工程难题、编程问题与解答
著 Herb Sutter
0201760428
平装
352 页
© 2005

![](img/f51baeab982efeb9138d200070538a86_294_10.png)

## 另可获得

C++ 程序设计语言，特别版
著 Bjarne Stroustrup
0201700735
精装 | 1,040 页 | © 2000

> 由 C++ 的创建者编写，这是最广泛阅读且最值得信赖的 C++ 图书。
