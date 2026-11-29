
“在不显式使用锁的情况下在任务之间传递信息，”这后来演化为 futures 和 async()（§5.3.5；Lawrence Crowl 和 Detlef Vollmann 完成了其中大部分工作。并发是一个领域，如果要完整而详细地列出谁做了什么以及为什么，需要一篇很长的论文。在这里，我甚至无法尝试。）

## 1.4.4.1 语言特性

为得到 C++11 而添加到 C++98 的语言特性和标准库设施列表见 §44.2。除并发支持外，对语言的每一项添加都可被视为“次要的”，但这样会不得要领：语言特性旨在组合使用，以编写更好的程序。我所说的“更好”是指更易读、更易写、更优雅、更少出错、更易维护、运行更快、消耗资源更少等。

以下是我认为最广泛有用的新“构建块”，它们影响 C++11 代码的风格，并附有正文引用和主要作者：

-   默认控制：=delete 和 =default：§3.3.4、§17.6.1、§17.6.4；Lawrence Crowl 和 Bjarne Stroustrup。
-   从初始化器推导对象类型，auto：§2.2.2、§6.3.6.1；Bjarne Stroustrup。我在 1983 年首次设计并实现 auto，但由于 C 兼容性问题不得不将其移除。
-   广义常量表达式求值（包括字面量类型），constexpr：§2.2.3、§10.4、§12.1.6；Gabriel Dos Reis 和 Bjarne Stroustrup [DosReis:2010]。
-   类内成员初始化器：§17.4.4；Michael Spertus 和 Bill Seymour。
-   继承构造函数：§20.3.5.1；Bjarne Stroustrup、Michael Wong 和 Michel Michaud。
-   Lambda 表达式，一种在表达式中的使用点隐式定义函数对象的方式：§3.4.3、§11.4；Jaakko Järvi。
-   移动语义，一种无需复制即可传递信息的方式：§3.3.2、§17.5.2；Howard Hinnant。
-   一种声明函数可能不抛出异常的方式 noexcept：§13.5.1.1；David Abrahams、Rani Sharoni 和 Doug Gregor。
-   空指针的正式名称，§7.2.2；Herb Sutter 和 Bjarne Stroustrup。
-   range-for 语句：§2.2.5、§9.5.1；Thorsten Ottosen 和 Bjarne Stroustrup。
-   覆盖控制：final 和 override：§20.3.4；Alisdair Meredith、Chris Uzdavinis 和 Ville Voutilainen。
-   类型别名，一种为类型或模板提供别名的机制。特别地，一种通过绑定另一个模板的某些参数来定义模板的方式：§3.4.5、§23.6；Bjarne Stroustrup 和 Gabriel Dos Reis。
-   带类型和作用域的枚举：enum class：§8.4.1；David E. Miller、Herb Sutter 和 Bjarne Stroustrup。
-   通用和统一初始化（包括初始化器长度的初始化列表以及对窄化的防护）：§2.2.2、§3.2.1.3、§6.3.5、§17.3.1、§17.3.4；Bjarne Stroustrup 和 Gabriel Dos Reis。
-   可变参数模板，一种向模板传递任意数量、任意类型参数机制：§3.4.4、§28.6；Doug Gregor 和 Jaakko Järvi。

还有许多人值得在此提及，但无法一一列出。提交给委员会的技术报告 [WG21] 和我的 C++11 FAQ [Stroustrup.2010a] 给出了许多名字。委员会各工作组的会议记录还提到了更多名字。我的名字之所以如此频繁出现，我希望不是出于虚荣，而只是因为我选择致力于我认为重要的事情。这些特性将在优秀代码中无处不在。它们的主要作用是充实 C++ 特性集，以更好地支持编程风格（§1.2.1）。它们是构成 C++11 的综合体的基础。

大量工作投入到一个最终未能进入标准的提案中。“Concepts”是一种用于指定和检查模板参数要求的设施（Gregor.2006），它基于先前的研究（例如 [Stroustrup.1994] [Siek.2000] [DosReis.2006]）以及委员会中大量的工作。它经过了设计、规范、实现和测试，但委员会以绝大多数票决定该提案尚未准备好。如果我们能够完善“Concepts”，它本可以成为 C++11 中最重要的单一特性（唯一能与之竞争这一称号的是并发支持）。然而，委员会以复杂性、使用难度和编译时性能为由否决了“Concepts”（Stroustrup.2010b）。我认为我们（委员会）在 C++11 中对“Concepts”的处理是正确的，但这个特性确实是“那个溜走的”。这目前是一个活跃的研究和设计领域 [Sutton.2011] [Stroustrup.2012a]。

## 1.4.4.2 标准库

成为 C++11 标准库的工作始于一份标准委员会技术报告（“TR1”）。最初，Matt Austern 是库工作组的负责人，后来 Howard Hinnant 接任，直到我们在 2011 年发布最终草案标准。

至于语言特性，我将只列出少数标准库组件，并附上正文引用以及与它们关系最密切的个人姓名。更详细的列表见 §44.2.2。有些组件，例如 unordered_map（哈希表），我们只是没能及时完成以赶上 C++98 标准。许多其他组件，例如 unique_ptr 和 function，是基于 Boost 库的技术报告（TR1）的一部分。Boost 是一个志愿者组织，旨在提供基于 STL 的有用库组件 [Boost]。

-   哈希容器，例如 unordered_map：§31.4.3；Matt Austern。
-   基本并发库组件，例如 thread、mutex 和 lock：§5.3、§42.2；Pete Becker、Peter Dimov、Howard Hinnant、William Kempf、Anthony Williams 等。
-   启动异步计算并返回结果，future、promise 和 async()：§5.3.5、§42.4.6；Detlef Vollmann、Lawrence Crowl、Bjarne Stroustrup 和 Herb Sutter。
-   垃圾回收接口：§34.5；Michael Spertus 和 Hans Boehm。
-   正则表达式库，regex：§5.5、第 37 章；John Maddock。
-   随机数库：§5.6.3、§40.7；Jens Maurer 和 Walter Brown。早就该有了。
-   我在 1980 年随“C with Classes”发布了第一个随机数库。

若干实用组件在 Boost 中进行了试验：

-   一种用于简单高效地传递资源的指针，unique_ptr：§5.2.1、§34.3.1；Howard E. Hinnant。它最初称为 move_ptr，如果我们知道如何在 C++98 中做到这一点，auto_ptr 本应是它。
-   一种用于表示共享所有权的指针，shared_ptr：§5.2.1、§34.3.2；Peter Dimov。它是 Greg Colvin 的 C++98 counted_ptr 提案的后继。
-   tuple 库；§5.4.3、§28.5、§34.2.4.2；Jaakko Jarvi 和 Gary Powell。他们感谢一长串贡献者，包括 Doug Gregor、David Abrahams 和 Jeremy Siek。
-   通用 bind()；§33.5.1；Peter Dimov。他的致谢名单堪称 Boost 名人录（包括 Doug Gregor、John Maddock、Dave Abrahams 和 Jaakko Jarvi）。
-   用于持有可调用对象的 function 类型：§35.3.3；Doug Gregor。他感谢 William Kempf 等人的贡献。

## 1.4.5 C++ 用于什么？

到现在（2013 年），C++ 几乎无处不在：它在你的计算机里、你的手机里、你的汽车里，甚至可能还在你的相机里。你通常看不到它。C++ 是一种系统编程语言，它最普遍的应用深藏于基础设施之中，而作为用户，我们从不关注这些。

数以百万计的程序员在几乎每一个应用领域使用 C++。目前已有数十亿（数千百万）行 C++ 代码被部署。这种大规模使用得到了六七个独立实现、数千个库、数百本教科书和数十个网站的支持。各种层次的培训和教育也广泛可得。

早期应用往往带有强烈的系统编程色彩。例如，若干早期操作系统是用 C++ 编写的：[Campbell,1987]（学术）、[Roizer,1988]（实时）、[Berg,1995]（高吞吐量 I/O）。许多当前系统（例如 Windows、Apple 的操作系统、Linux 以及大多数便携式设备操作系统）的关键部分也是用 C++ 完成的。你的手机和互联网路由器很可能也是用 C++ 编写的。我认为毫不妥协的低层效率对 C++ 至关重要。这使我们可以使用 C++ 编写设备驱动程序以及其他在实时约束下依赖直接操作硬件的软件。在这类代码中，性能的可预测性至少与原始速度同样重要。通常，生成系统的紧凑性也同样重要。C++ 的设计使得每个语言特性都可在严格的时空约束下使用（§1.2.4）[Stroustrup,1994,§4.5]。

当今一些最显眼、使用最广泛的系统，其关键部分是用 C++ 编写的。例子包括 Amadeus（航空票务）、Amazon（网络商务）、Bloomberg（金融信息）、Google（网络搜索）和 Facebook（社交媒体）。许多其他编程语言和技术在实现中严重依赖 C++ 的性能和可靠性。例子包括使用最广泛的 Java 虚拟机（例如 Oracle 的 HotSpot）、JavaScript 解释器（例如 Google 的 V8）、浏览器（例如 Microsoft 的 Internet Explorer、Mozilla 的 Firefox、Apple 的 Safari 和 Google 的 Chrome）以及应用程序框架（例如 Microsoft 的 .NET Web 服务框架）。我认为 C++ 在基础设施软件领域具有独特优势 [Stroustrup,2012a]。

大多数应用程序都有一些对可接受性能至关重要的代码部分。然而，最大量的代码并不在这些部分中。对于大多数代码而言，可维护性、易于扩展和易于测试是关键。C++ 对这些方面的支持使其在可靠性必须得到保证且需求随时间显著变化领域得到最广泛的应用。例子包括金融系统、电信、设备控制和军事应用。几十年来，美国长途电话系统的中央控制一直依赖 C++，每一个 800 电话（即接听方付费的电话）都由 C++ 程序路由 [Kamath,1993]。许多此类应用规模庞大且寿命长久。因此，稳定性、兼容性和可扩展性一直是 C++ 发展中的持续关注点。数百万行的 C++ 程序很常见。
