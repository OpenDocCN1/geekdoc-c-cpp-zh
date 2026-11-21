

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

