# C# 基于模型的软件测试与分析





本页故意留空

**Jonathan Jacky** 是华盛顿大学西雅图分校的研究科学家。他有嵌入式控制系统、安全关键系统、信号处理和科学计算方面的经验。他曾在埃弗格林州立学院任教，并曾是微软研究院的访问研究员。他是 _The Way of Z: Practical Programming with Formal Methods_ 的作者。

**Margus Veanes** 是微软研究院软件工程基础（FSE）小组的研究员。他的研究兴趣包括基于模型的软件开发、验证和测试。

**Colin Campbell** 多年来一直在工业界从事基于模型的测试和分析技术工作，服务过的公司包括微软研究院。他是西雅图 Modeled Computation LLC 咨询公司的主事人（www.modeled-computation.com）。他目前的兴趣包括设计分析、反应式和分布式系统的建模，以及大型系统中组件的集成。

**Wolfram Schulte** 是微软研究院的研究领域经理，管理 FSE 小组、编程语言与方法（PLM）小组以及软件设计与实现（SDI）小组。

## 前言

本书教授用于指定、分析和测试软件的新方法。它们是基于模型的分析和基于模型的测试的示例，使用描述程序应如何行为的模型。这些方法为表达和分析规格与设计、生成测试用例以及检查测试运行结果的问题提供了新颖的解决方案。这些方法提高了每项活动的自动化程度，因此它们可以更加及时、更加彻底，（我们期望）更加有效。这些方法整合了在学术界和工业界研究实验室中多年研究的概念，并将其应用于工业规模的商业软件开发。特别关注使这些方法被在职软件开发人员接受。它们基于熟悉的编程语言，由经过精心设计的技术支持，并且学习曲线平缓。

这些方法提供的测试自动化比目前大多数流行的测试工具更多，后者只自动化测试执行和报告，但仍要求测试人员为每个测试用例编写代码，并为每个测试用例编写一个用于检查结果的测试神谕。此外，我们的方法有时可以在更短的测试时间内比手工编写的测试实现更好的覆盖率。

测试（即执行代码）不是唯一的保证方法。某些软件故障是由源于规格说明或设计的深层错误引起的。模型程序可以表示规格说明和设计，我们的方法可以揭示其中的问题。它们可以帮助您可视化系统行为的各个方面。它们可以执行安全性分析，以检查系统是否可以到达禁止状态，以及活性分析，以识别无法从中到达目标的死状态，包括死锁（程序似乎停止）和活锁（程序无休止地循环而不取得进展）。分析使用与测试相同的模型程序和大部分相同的技术。

本书面向专业软件开发人员（包括测试人员）以及计算机科学专业的大学生。它可以作为软件工程、测试等本科课程的教材或补充阅读材料。





规范，或形式化方法的应用。风格通俗易懂，侧重实用，但本书包含足够的信息，可作为底层理论的有用入门。这些方法和技术在 Microsoft Research 开发，并由 Microsoft 产品组使用，但本书强调的是与特定技术和供应商无关的原则。

这些方法基于我们称之为模型程序的可执行规范。要使用本书教授的方法，你需要编写一个模型程序，代表你希望指定、分析或测试的实现的相关行为。你使用 C# 编写模型程序，并辅以数据类型和自定义特性的库。执行模型程序即对实现进行模拟（有时称为动画）。你可以使用一种称为探索的技术进行更彻底的分析，该技术可实现多次模拟运行的效果。探索类似于模型检查，可以检查安全性、活性和其他属性。你可以将探索结果可视化为状态转换图。你可以使用模型程序自动生成测试用例。运行测试时，模型可以充当 oracle（正确性标准），自动检查被测程序是否按预期行为。你可以预先生成测试用例，然后按常规方式稍后运行测试。或者，当你需要长时间运行的测试，或者必须测试响应环境中事件的响应式程序时，可以进行即时测试，即在测试运行执行过程中根据事件生成测试用例。你可以使用模型组合，通过组合更简单的模型程序来构建复杂的模型程序，或将探索和测试集中在有趣的场景上。

在本书中，我们使用一个名为 NModel 的框架来演示这些方法，该框架基于 C# 语言和 .NET（被建模和测试的实现不必用 C# 编写，也不需要在 .NET 上运行）。NModel 框架包括一个用于在 C# 中编写模型程序的库、一个可视化和分析工具 mpv（Model Program Viewer）、一个测试生成工具 otg（Offline Test Generator）和一个测试运行工具 ct（Conformance Tester）。该库还公开了 mpv、otg、ct 等功能，因此你可以编写更贴合自身环境或提供其他功能的自定义工具。

要使用此技术，你必须用 C# 编写引用 NModel 库的模型程序。然后，你可以使用 mpv 工具可视化和分析模型程序的行为，以确认其行为符合你的意图，并检查其中的设计错误。要使用测试运行工具 ct 执行测试，你必须用 C# 编写一个测试驱动程序，将你的实现与该工具耦合。你可以使用测试生成工具 otg 从模型程序预先生成测试，也可以让 ct 在测试运行执行过程中从模型程序即时生成测试。如果需要，你可以用 C# 编写一个自定义策略，供 ct 用于根据你定义的标准最大化覆盖率。

要使用 NModel 库和工具，你需要的唯一额外软件是 .NET Framework Redistributable Package（以及任何能够运行它的 Windows 操作系统）。NModel 框架以及 .NET 均可免费下载。

本书并非对 Microsoft Research（或其他机构）开发的基于模型的测试和分析工具进行全面的调查或比较。相反，我们专注于精选的概念和技术，我们认为这些是该领域初学者最重要的学习内容，并能构成一本有说服力（且相当简短）的入门读物。我们创建 NModel 库和工具是为了支持本书（以及进一步的研究）。我们相信，这项技术的简单性、多功能性和透明性使其成为学习这些方法并探索其可能性的良好平台。然而，本书也适用于使用其他工具的读者，包括 Spec Explorer，它同样来自 Microsoft Research 并正在积极开发中。其他工具支持我们在此描述的许多相同方法，以及一些我们未讨论的方法。本书通过解释所有工具共有的概念和方法、提供附有详细解释的案例研究，以及展示建模和测试框架支持我们在此选定教授的技术的一种方式（众多可能方式之一），来补充其他工具的文档。

本书是建模、规范、分析和测试的自包含入门读物。读者无需事先接触这些主题。读者应对 Java、C++ 或 C# 等面向对象编程语言有一定了解，这可以通过一年的入门计算机科学课程获得。学生读者无需修读过数据结构与算法、计算理论、编程语言语义或软件工程等课程。本书涉及这些主题，但提供了自包含的解释。它还解释了书中使用的、在其他流行语言中不存在的 C# 语言特性，例如特性和事件。

尽管本书对学生来说易于理解，但也将对经验丰富的专业人士和研究人员有所裨益。它以新颖的方式应用了一些熟悉的想法，并描述了一些尚未广泛使用的新技术，例如即时测试和模型组合。

与 NModel 框架配合使用时，C# 可以表达与许多形式化规范语言（包括 Alloy、ASMs、B、Promela、TLA、Unity、VDM 和 Z）相同类型的基于状态的模型，也可以表达一些图形化表示法，包括 Statecharts 和 UML 的状态图。探索与 Spin 和 SMV 等模型检查器执行的分析类似。我们对其中几种表示法和工具有经验，并相信建模和分析不必是晦涩难懂的主题。我们发现，使用熟悉的编程语言表达模型，使大多数参与软件生产技术方面的人都能掌握。我们还发现，将测试作为建模的主要目的之一，能提供开发人员和测试人员所欣赏的动机、方向和实用侧重。

本书分为四个部分。每个部分的末尾都是一个退出点；读者若在此停止，将掌握该复杂度水平的建模、分析和测试的理解和工具。第 III 部分之前的内容按顺序呈现，每个章节和部分都是后续所有章节和部分的先决条件。第 IV 部分的章节相互独立；读者可以按任意顺序阅读其中的一章、几章或全部章节。

本书提供了大量实用示例、案例研究和练习，并包含详尽的参考书目，包括相关研究论文和报告的引用。

## 致谢

本书部分内容在 Microsoft Research 编写。NModel 框架由 Colin Campbell 和 Margus Veanes 在 Microsoft Research 设计和实现，图形查看功能由 Lev Nachmanson 提供。

本书中的想法在 1999 年至 2007 年期间于 Microsoft Research 的软件工程基础小组中开发并付诸实践。贡献者包括 Mike Barnett、Nikolaj Bjørner、Colin Campbell、Wolfgang Grieskamp、Yuri Gurevich、Lev Nachmanson、Wolfram Schulte、Nikolai Tillman、Margus Veanes，以及许多实习生（尤其是 Juhan Ernits）、访问者、大学合作者和 Microsoft 产品组的同事。具体贡献在每个部分末尾的“进一步阅读”章节中引用。

Jonathan Jacky 特别感谢 Colin Campbell，是他将他引入该小组；Yuri Gurevich，他受邀担任 Microsoft 的访问研究员；以及 Wolfram Schulte，他在编写本书期间安排了支持和资源。Jonathan 还感谢华盛顿大学的 John Sides 和 Joseph Garbini，他们批准他休假前往 Microsoft Research。Jonathan 感谢他的妻子 Noreen，在整个项目中给予了理解和鼓励。Jonathan 最衷心的感谢归于他的合著者 Colin、Margus 和 Wolfram，不仅感谢这些页面，还感谢多年的准备工作和思考。每个人都做出了独特且绝对不可或缺的个人贡献，没有这些贡献，本书将无法存在。

Margus Veanes 感谢软件工程基础小组的成员，尤其是 Yuri Gurevich，为他大部分工作奠定的数学基础，以及 Colin Campbell，感谢他作为出色的研究伙伴。最后，Margus 感谢他的妻子 Katrine 和儿子 Margus 与 Jaan，感谢他们的爱与支持。

Colin Campbell 想感谢 Jim Kajiya 在近十年的时间里为本项目提供的技术远见和坚定支持。Colin 还向 Yuri Gurevich 表示深深的感激，感谢他教导自己如何理解离散系统



作为演化代数，以及向Roberta Leibovitz致谢，她异常敏锐的洞察力在白天黑夜随时都受到欢迎。

Wolfram Schulte感谢Wolfgang Grieskamp和Nikolai Tillmann，他们设计并实现了Abstract State Machine Language以及Spec Explorer 2004的大部分内容；这两种工具是本文所述工作的前身。他还想向微软的众多测试人员、开发人员和架构师表示感谢。如果没有他们尝试新研究想法的意愿、推动基于模型的测试和分析极限的热情，以及对他和其合著者能力的坚定信任，这本书就不会存在——谢谢。

# 第一部分

## 概述

## I 描述、分析、测试

创建软件是一项臭名昭著的容易出错的活动。如果错误可能会产生严重后果，我们必须以某种系统的方式检查产品。每个项目都使用测试：通过执行代码来检查代码。有些项目还会检查代码，或使用静态分析工具在不执行代码的情况下检查代码。在这些保证方法中找到最佳平衡，并为每种方法找到最佳技术和工具，是活跃的研究和争议领域。每种方法都有其自身的优势和劣势。¹

测试的独特优势在于，它实际上在与代码将被使用的环境相似的环境中执行代码，因此它检查开发人员关于操作环境和开发工具所做的所有假设。

但测试总是不完整的，因此我们也必须使用其他保证方法。除了代码之外，还有其他重要的开发产品。为了确保代码解决的是正确的问题，我们必须有一个描述我们希望程序做什么的规范。为了确保代码单元能够协同工作，我们需要一个描述程序如何从各个部分构建以及各部分如何通信的设计。如果规范或设计被证明是错误的，代码可能需要重写或丢弃，因此许多项目会进行评审或检查，让人们检查规范和设计。这些通常以自然语言和手绘图表等非正式表示法表达，无法自动分析，因此评审和检查耗时、主观且容易出错。

在本书中，我们教授解决这些问题的新方法：表达和检查规范与设计、生成测试用例以及检查测试运行结果。我们描述的方法提高了这些活动中各项工作的自动化程度，因此它们可以更及时、更彻底，（我们期望）更有效。

¹ 首次出现时以斜体印刷的术语定义收录在术语表（附录C）中。

我们还教授一种实现这些解决方案的技术：NModel建模和测试框架，这是一个基于C#语言和.NET构建的库和多种工具（应用程序）。然而，这项技术不仅适用于.NET应用程序。我们可以使用它来分析和测试在.NET之外运行的程序，在任何计算机上，在任何操作系统下。此外，概念和方法与这项特定技术无关，因此即使您使用不同的语言和工具，本书也应该有用。

在以下各节中，我们将简要描述该技术可以做什么。关于它的工作原理的解释将在本书后面部分介绍。

### I.1 模型程序

我们通过编写另一个我们称之为模型程序的更简单的程序来表达我们希望程序做什么——即规范。我们也可以编写模型程序来描述程序单元或组件——在这种情况下，它表达设计的一部分。模型程序所描述的程序、组件或系统称为实现。单个模型程序可以表示由许多计算机组成的分布式系统、许多程序同时运行的并发系统，或者响应其环境中事件的响应式程序。

模型程序可以充当可执行文档。与典型文档不同，它可以自动执行和分析。它可以作为原型。借助分析工具，它可以检查规范和设计是否实际产生预期的行为。借助测试工具，它可以生成测试用例，并可以充当检查实现是否通过测试的神谕。

在NModel框架中，模型程序使用C#编写，并由属性和数据类型库增强。模型程序中的方法表示实现的行为（行为单元）。模型程序中的变量表示实现的状态（存储的信息）。模型程序中变量的每个不同值组合都表示实现的特定状态（情况或条件）。

在模型程序中，我们可以识别独立的特性（相关变量和方法的组）。然后，我们可以将分析或测试限制在特定特性或特性组合上。

我们可以编写独立的模型程序，然后使用组合将它们合并。组合是一种程序转换技术，由我们的分析和测试工具自动执行，然后可以从组合后的程序进行分析或测试。组合的定义（以及工具的实现）使得指定交互特性、将分析和测试限制在特定场景中，或在分析期间描述要检查的时序属性变得方便。

要了解如何编写模型程序，我们可以参考传统的非正式规范和设计文档。有时已经有一个我们可以检查或实验的实现。有时设计师会先编写模型程序，直接从想法进入代码。没有推导模型程序的算法或自动化方法——我们必须运用判断和直觉。但是，有验证模型程序的系统方法——检查它是否按我们预期的方式运行。

编写模型程序并不意味着编写两次实现。模型程序应该比实现小得多且简单得多。为了实现这一点，我们通常只选择实现功能的一个子集进行建模。大型实现可以由几个表示不同功能子集的小型模型程序覆盖。在每个子集中，我们选择一个抽象级别，在其中识别实现中必须出现在模型中的基本元素。模型中可以省略或大大简化其他实现细节。我们可以忽略效率，编写产生所需行为的最简单模型程序，而不考虑性能。多亏了所有这些，模型程序比实现要容易得多地编写，我们可以更彻底地分析它。“规范的大小及其构建所需的精力与被指定对象的大小不成正比。通过分析一个更小的工件——即模拟其行为某个方面的规范——可以获得关于大型程序的有用且重要的结果。”2

我们使用“初步分析”这一术语来指代这种准备活动，即选择要包含的功能子集，识别我们将表示的状态和操作，并选择抽象级别。

编写模型程序本身就是一项有用的活动。当我们（作者）编写模型程序时，我们通常会发现提供给我们的源材料——非正式规范和设计文档——是含糊不清且不完整的。我们总是可以为架构师和设计师列出一份问题清单。在解决这些问题的过程中，源材料会被修订。会进行澄清；避免与开发人员和客户未来的误解。潜在问题和明显错误通常会被暴露并纠正。

### I.2 基于模型的分析

基于模型的分析使用模型程序来调试和改进规范与设计，包括架构描述和协议。基于模型的分析还可以帮助验证模型程序本身：以证明它们实际上


能够按预期运行。模型程序以正式表示法（一种编程语言）表达，因此可以自动分析。分析使用相同的模型程序和大部分与测试相同的技术。

模型程序的运行是模拟（或动画），可以通过揭示非预期或意外行为来暴露问题。要执行模拟，只需编写一个 main 方法或单元测试，按你希望看到的场景顺序调用模型程序中的方法。然后执行它并观察结果。

我们可以通过一种称为探索（exploration）的技术更彻底地分析模型程序，这能达到多次模拟运行的效果。这是我们分析模型程序的主要技术。探索会自动执行模型程序的方法，以系统的方式选择方法，以最大限度地覆盖模型程序的行为，执行尽可能多的不同方法调用（带有不同参数），达到尽可能多的不同状态。探索记录它调用的每个方法调用和访问的每个状态，构建一个由方法调用链接的状态数据结构，该结构表示有限状态机（FSM）。

探索与另一种称为模型检查（model checking）的分析技术类似。

mpv（模型程序查看器）工具执行探索，并将结果显示为状态转换图，其中状态显示为气泡，它们之间的转换（方法调用）显示为箭头，有趣的状态和转换会被突出显示（例如，参见第 3 章，图 3.8–3.11）。

mpv 的输入是一个或多个要探索的模型程序。如果有多个，mpv 会形成它们的组合并探索组合后的程序。组合可用于将探索限制在特定感兴趣的场景，或用于制定要分析的时序属性。

即使你没有提出精确的问题，查看探索结果也可能很有帮助，因为它可能揭示模型程序的行为不符合你的意图。例如，你可能会看到比预期多得多或少得多的状态和转换，或者看到你未预料到的死端或循环。

探索还可以回答精确表述的问题。它可以执行安全性分析，识别不安全（禁止）状态，或者执行活性分析，识别无法从中达到目标的死状态。为准备安全性分析，你必须编写一个仅在不安全状态下为真的布尔表达式。探索将搜索这些不安全状态。为准备活性分析，你必须编写一个仅在允许程序停止的接受状态中为真的布尔表达式（即程序目标已实现的状态）。探索将搜索死状态，从中无法到达接受状态。死状态表示死锁（程序似乎停止运行并停止响应事件）或活锁（程序继续运行但无法取得进展）。mpv 工具可以突出显示不安全状态或死状态。

有限模型程序（其中每个状态和转换都可以被探索）与更常见的“无限”模型程序（定义了太多无法全部探索的状态和转换）之间存在重要区别。请记住，状态是对程序变量的特定值赋值。有限程序通常具有少量具有有限域的变量：布尔值、枚举或小整数。“无限”模型程序的变量具有“无限”域：数字、字符串或更丰富的数据类型。

要探索“无限”模型程序，我们必须诉诸有限化：执行我们判断为特定分析目的具有代表性的有限方法调用子集（包括参数）。带有有限化的探索生成一个 FSM，它是表示模型程序所有可能行为的巨大真实 FSM 的近似。虽然近似不完整，但它可以比没有这种自动化程度通常能实现的要彻底得多。与抽象和选择特征子集一起，近似使分析大型复杂系统成为可能。

我们提供多种通过剪枝或采样实现有限化的技术，分析师可以定义规则来限制探索。分析师技能的很大部分涉及选择一种能实现有意义覆盖或探测特定问题的有限化技术。

### I.3 基于模型的测试

基于模型的测试是基于描述程序应如何行为的模型进行的测试。该模型用于自动生成测试用例，也可用作检查被测试实现（IUT）是否通过测试的判据。

我们区分离线或事先测试（在执行前生成测试用例）和在线或即时测试（在测试执行过程中生成测试用例）。测试用例是一次运行，由一系列方法调用组成的行为样本。在两种技术中，测试用例都是通过探索模型程序生成的。在使用 otg 工具（离线测试生成器）进行离线测试时，探索生成一个 FSM，遍历 FSM 以生成场景，场景保存在文件中，随后 ct 工具（一致性测试器）通过运行场景来执行测试。在在线测试中，ct 在测试运行期间即时创建场景。ct 工具以同步方式执行模型程序和 IUT；IUT 执行其方法，同时探索在模型程序中执行相应的方法，模型程序充当判据来检查 IUT。

要使用 ct，你必须提供一个或多个模型程序，并编写一个将你的 IUT 与工具耦合的测试驱动程序。如果提供多个模型程序，ct 会将它们组合并探索你的组合。在此上下文中，组合通常用于将探索限制在特定场景。如果你愿意，可以用 C# 编写自定义策略，ct 将使用该策略根据你定义的标准最大化测试覆盖率。

我们区分 IUT 的可控操作（测试工具可按需执行）和 IUT 的可观察操作（测试工具只能监控）。方法调用是可控操作，而事件（包括消息到达和用户输入，如按键和鼠标单击）是可观察操作。可观察操作通常是非确定性的：测试人员无法预测几种可能的可观察操作中哪一种会先发生。我们可以根据系统的可控性和确定性对系统进行分类。封闭系统是完全可控且确定性的。响应式系统既有可控操作也有可观察操作。有些系统不可控，只有可观察操作；日志文件就是这样一个系统的简单示例。

有些测试工具只能处理封闭系统。此类工具可以通过创建沙箱来测试响应式系统，在沙箱中，通常可观察的操作由测试驱动程序变为可控（测试驱动程序可以按需生成消息或事件）。但沙箱不现实，且并非总是技术上可行。ct 工具可以处理可观察事件，这意味着，例如，它可以测试网络连接一端的 IUT。即时测试对响应式系统效果很好，因为它可以高效地处理非确定性。

### I.4 软件开发过程中的模型程序

模型程序可以改变我们开发软件的方式。我们可以在项目早期就开始检查和测试开发产品。

要了解此过程，将软件项目活动和进度表示在 V 图（图 1.1）中很有帮助。水平轴表示时间，从左侧的项目概念开始，到右侧的产品交付结束。垂直轴表示集成级别，顶部是整个产品，底部是软件中最小的有意义单元（C# 中的类和其他类型）。传统项目从左上角的产品概念开始，然后沿 V 的左侧向下，创建描述产品应做什么的规格说明，以及描述产品应如何从单元构建的设计。在 V 的底部，开发人员编码和测试单个单元。然后项目沿右侧向上，集成和测试更大的单元集合，直到交付完整产品。（在频繁发布的项目中，每个版本可以有一个 V 图。）




![](img/7e12713effe728945bb223d2587b52e8_26_0.png)

图 1.1. 显示传统软件项目活动和进度的 V 形图。

V 形图展示了每种测试活动（右侧）应如何检查同一水平（左侧）的一种开发产品。这揭示了传统顺序开发的问题：最先产生的产品（规格说明和高级系统设计）最后才被测试（通过对集成系统的测试，使用客户或其在开发人员中的代表所建议的场景）。因此，这些早期产品中的缺陷可能要到很久以后才会被发现，此时代码已经根据它们编写完成。该图显示，随着缺陷在项目后期被发现，返工成本会急剧上升。

如果能在每个产品产生后立即进行检查，会更好。我们希望在沿 V 形图左侧向下进行时，在编写单元之前，就检查并纠正规格说明和设计。然后，单元测试通过后不久，集成系统就应该能够正常工作——几乎不会出现不愉快的意外。

类似的方法已经在单元层面（V 形图的底部）尝试。在测试驱动开发中，开发人员在编写代码之前先编写每个单元测试用例，并在编码时执行它。当每个单元的代码完成时，它已经通过了其单元测试。

现在，可以将即时反馈的相同原则应用于其他开发产品。使用模型程序进行分析可以检查规格说明和设计，很像单元测试检查代码一样，因此问题可以被立即检测和修复（图 1.2）。

在许多工程分支中，分析和测试模型是常见的做法，在这些领域中，构建者不能依赖于测试最终产品来暴露重大缺陷。没有人计划让飞机坠毁或让桥梁倒塌！相反，工程师创建数学模型——例如用于电路和控制系统的框图，或用于结构的有限元模型——甚至构建物理模型（以便在风洞中测试等）。我们的模型程序类似于其他工程分支中使用的模型。

基于模型的分析和测试各自都有用。一个项目可能只使用其中一种，也可能两者都使用。图 1.2 显示了使用它们的几个机会，但特定的项目可能只采用一两个。我们知道有些项目，架构师在项目早期仅使用模型程序来调试协议，而测试则以常规方式进行。我们知道其他一些项目，测试人员编写模型程序仅用于测试那些以常规方式指定和设计的组件。此外，我们可以对规格说明进行建模（通过建模用户可见的系统行为），或对设计进行建模（通过建模仅对开发人员可见的组件行为），或两者都进行（如图 1.2 所示）。没有必要对所有内容进行建模；项目通常将其建模工作集中在最新颖、关键或复杂的系统行为或组件上。

虽然模型程序在规格说明和设计阶段可能有所帮助，但本书强调基于模型的测试。我们的许多示例假设实现已经完成或正在进行中，因此模型是基于实现（而不是反过来）。我们通常建模大约适合测试人员工作分配（一个典型的测试套件）大小的功能子集。我们通常选择一个抽象级别，其中模型中的动作与实现中易于观察和插桩的动作相对应（例如对其 API 中方法的调用）。

此外，我们相信测试人员的观点对于使模型保持现实性尤其有帮助。为了执行一致性测试（涉及模型与实现的同步执行），测试人员必须编写一个测试驱动程序，通过测试工具将实现与模型耦合。这个测试驱动程序使模型与实现之间的对应关系完全明确。编写这个驱动程序，以及随后的同步执行本身，完成了从模型回到实现的闭环。它以一种在不使用模型进行测试的项目中不容易实现的彻底程度来验证模型。

### I.5 大纲

本书教授如何编写和分析模型程序，以及如何使用它们来测试实现。以下是即将介绍的主题的简要摘要。

本书分为四个部分。每个部分的结束都是一个退出点；在此停止的读者将对建模、分析和测试具有连贯的理解和工具，直到该复杂度级别。第三部分之前的内容是按顺序呈现的，每个章节和部分都是后续所有章节和部分的先决条件。第四部分的章节是独立的；读者可以按任何顺序阅读一个、一些或全部章节。每个部分都以进一步阅读指南结束，包括相关文献（包括研究论文）的注释书目。

第一部分展示了基于模型的测试和分析能够做什么；本书的其余部分展示了如何做到。

第 1 章（本章）是本书其余部分主题的预览。

第 2 章演示了为什么需要基于模型的测试。我们展示了一个典型单元测试无法检测到的软件缺陷，但该缺陷仅通过执行更贴近实际应用程序运行的真实场景才会暴露出来。我们预览了我们的测试技术，并展示了它们如何检测单元测试遗漏的缺陷。

第 3 章演示了为什么需要基于模型的分析。我们展示了一个包含设计错误的程序，这些错误会导致安全违规（程序到达禁止状态）、死锁（程序似乎停止运行并停止响应事件）和活锁（程序继续运行但无法取得进展）。我们预览了我们的分析和可视化技术，并展示了它们如何在开始任何测试之前揭示设计错误。

第二部分解释了使用可以穷举分析的有限模型进行建模、分析和测试。（被建模的系统本身不需要是有限的。）

第 5 章介绍建模库并解释如何编写模型程序。

第 6 章介绍我们的主要基于模型的分析技术：探索。我们介绍了分析和可视化工具 mppv（模型程序查看器），并解释了它如何揭示如第 3 章所讨论的错误。

第 7 章介绍特性和模型组合，它们用于通过组合更简单的模型来构建复杂的模型程序，将探索和测试集中在有趣的场景上，并在分析期间表达要检查的时序属性。

第 8 章介绍封闭系统（完全可控且无非确定性的系统）的基于模型的测试。我们展示了如何使用 otg（离线测试生成器）工具生成测试套件。我们展示了如何为实现编写测试驱动程序，以及如何使用我们的测试运行器工具 ect（一致性测试器）执行生成的测试套件。我们讨论了测试覆盖率。

第三部分将我们的方法扩展到无法穷举分析的“无限”模型。

第 10 章描述了使用具有“无限”域的数据类型（如数字和字符串）以及集合类型（如集合、多集、序列和映射）进行建模，这些类型提供了丰富的数据结构。

第 11 章关于分析具有复杂状态的系统。它讨论了用于对“无限”状态空间进行剪枝或有限化的技术。

第 12 章介绍了即时测试，其中测试场景在测试执行过程中创建，作为测试具有“无限”状态空间系统的一种策略。

第四部分讨论了几个高级主题。与前几部分不同，这里的呈现不是按顺序的，因此您可以按任何顺序阅读这些章节。

第 14 章讨论了组合作为从简单模型构建复杂模型的一种技术。

第 15 章讨论了使用对象进行建模。我们解释了对象引入的复杂性，并描述了库和工具提供的解决方案。

第 16 章讨论了包含测试人员无法控制的可观察动作的响应式系统。我们讨论了即时测试作为处理非确定性的一种策略。

有几个附录。

附录 A 描述了建模库提供的属性和类，用于编写模型程序。

附录 B 描述了 mpv（模型程序查看器）、otg（离线测试生成器）和 ect（一致性测试器）的命令行选项。

附录 C 是一个术语表，为首次出现时以斜体印刷的所有术语提供定义。

本书还提供了参考书目和索引。





## 2 为什么需要基于模型的测试

本章通过一个小而完整的工作示例，演示了为什么需要基于模型的测试。我们展示了一个典型单元测试无法检测到的软件缺陷，只有执行更贴近实际应用程序运行的真实场景才能暴露它。我们得出结论，为了生成和检查彻底测试所需的真实场景，我们需要比流行单元测试工具提供的更多自动化。我们预览了我们的测试技术，并展示了它们如何检测出单元测试遗漏的缺陷。

本章涉及测试方法。我们还有分析方法，可以检测在规格说明或设计过程中产生的错误。我们在第 3 章中展示了一个激励我们分析方法的示例。

在本章中，我们还回顾了所使用技术的一些特性：C# 语言、.NET 框架和 NUnit 测试工具。

### 2.1 客户端和服务器

假设我们正在开发一个实验室仪器系统，该系统包括连接到嵌入式计算机的温度传感器、一个网络，以及另一台用于数据存储和分析的计算机（图 2.1）。这是一个客户端/服务器系统。服务器（温度监控程序）运行在嵌入式计算机上。客户端（数据记录程序）运行在另一台计算机上。程序使用 TCP/IP 协议进行通信，因此客户端可以使用 Internet 连接到远程工厂或气象站的服务器。

首先，我们在嵌入式计算机上输入命令来启动服务器程序 Monitor。

```
Monitor 128.95.165.121 8023 1
```

命令行参数是服务器应使用的 IP 地址和端口号，以及在退出前应接受的连续客户端连接数量。

![](img/7e12713effe728945bb223d2587b52e8_31_0.png)

图 2.1. 远程仪器，一个客户端/服务器系统。

在数据存储计算机上，我们调用客户端程序 Logger：

```
Logger 128.95.165.121 8023 3 10 F
```

这里的命令行参数是服务器主机 IP 地址和端口号、在退出前要获取的温度样本数量、样本之间的时间间隔（秒），以及表示样本的单位（摄氏度或华氏度）。Logger 随后获取样本，并将它们连同时间戳和服务器信息一起写入控制台。

```
2006-10-26 13:12:42Z Temperature server at port 8023 reports 72.2 F
2006-10-26 13:12:52Z Temperature server at port 8023 reports 72.4 F
2006-10-26 13:13:02Z Temperature server at port 8023 reports 72.5 F
```

Monitor 还在嵌入式计算机的控制台上写入关于客户端连接的消息。

```
2006-10-26 13:12:42Z Temperature server binds port 8023
2006-10-26 13:12:42Z Temperature server accepts connection
2006-10-26 13:13:22Z Temperature server connection closed
2006-10-26 13:13:22Z Temperature server exits
```

对于这样一个简单的系统，似乎不太可能出什么问题。但我们已经遇到了故障，有些故障是间歇性的且难以复现。因此，我们决心彻底测试和分析系统，发现其可能的各种故障方式，以便为纠正缺陷或设计更健壮的系统做好准备。

在描述我们的测试和分析之前，我们必须先多解释一些程序的工作原理。

### 2.2 协议

我们的两个程序实现了一个协议，即关于如何协同工作的约定。协议由形成消息的规则和约束消息顺序的规则定义。在本示例中，协议中的“消息”是开发人员编写的方法调用，而不是在网络上传输的实际消息。在此协议中，服务器先启动，并等待客户端的连接。客户端连接到服务器并发送一个命令：字符串 `t10` 以请求温度测量。服务器通过发回温度来响应，温度表示为类似 `72.1` 的字符串。然后客户端可以发送另一个命令，或者关闭连接并退出。如果客户端关闭，服务器可以等待另一个客户端连接，或者也可以退出。服务器一次只能容纳一个客户端连接。

### 2.3 套接字

我们使用 *套接字* 实现协议，套接字是用于通过 TCP/IP 网络进行通信的应用程序编程接口（API）。套接字 API 是互联网的基础技术之一，许多开发人员都很熟悉。.NET 框架在 `System.Net.Sockets` 命名空间的 `Socket` 类中提供了此 API 的实现。

建立连接需要几个步骤，每个合作方按照特定顺序调用套接字 API 中的方法（图 2.2）。在服务器中，`Socket` 创建一个 *监听套接字*，`Bind` 将其与 IP 地址和端口号关联，`Listen` 为连接做准备。`Accept` 建立连接并创建一个 `connection socket` 以用于该连接。在客户端中，`Socket` 创建一个套接字，`Connect` 建立连接。连接建立后，双方都调用 `Send` 和 `Receive` 来交换消息。在我们的协议中，客户端先发送。双方都调用 `Close` 来结束连接。在我们的协议中，客户端先关闭。最后，服务器在其监听套接字上调用 `Close`。

### 2.4 库

像大多数应用程序一样，我们的 `Monitor` 和 `Logger` 程序使用库。它们不直接调用 .NET 套接字 API。相反，它们调用我们编写的 `Client` 和 `Server` 类中的方法（图 2.3–2.5）。这些类是 .NET 套接字的 *包装器*，提供了一个类似但简化的 API，专门用于远程仪器应用程序。每个包装器方法 `Socket`、`Bind` 等，都会调用同名的 .NET 套接字方法，但使用更少的参数或更方便的参数。例如，客户端的 `Receive` 和服务器的 `Send` 方法处理浮点数（温度样本），而不是像 .NET 套接字 API 那样处理字节数组。虽然这些类比 .NET `Socket` 类更专业化，但它们仍然支持本文所述以外的其他应用程序和协议（练习 1）。

服务器

客户端

![](img/7e12713effe728945bb223d2587b52e8_33_0.png)

图 2.2. 客户端/服务器协议的套接字 API 调用。

```
using System;
using System.Net;
using System.Net.Sockets;

namespace ClientServerImpl
{
    // Wrapper for .NET server socket

    public class Server
    {
        Socket listenerSocket;     // assigned by Socket
        Socket connectionSocket;   // assigned by Accept, used by Send etc.

        const int BUFLEN = 40;
        Byte[] receiveBuf = new byte[BUFLEN];

        // method Client.Socket assigns instance of System.Net.Sockets.Socket
        public void Socket()
        {
            listenerSocket = new Socket(AddressFamily.InterNetwork,
                                        SocketType.Stream, ProtocolType.Tcp);
        }

        public void Bind(string ipAddr, int port)
        {
            listenerSocket.Bind(new IPEndPoint(IPAddress.Parse(ipAddr), port));
        }

        public void Listen()
        {
            const int backlog = 0;
            listenerSocket.Listen(backlog);
        }

        // Socket.Accept returns connectionSocket used by Send, Receive, etc.
        public void Accept()
        {
            connectionSocket = listenerSocket.Accept();
        }

        // to be continued ...
```

图 2.3. 远程仪器服务器类（1）。

我们将简要介绍如何在 .NET 框架中构建库。我们将每个类（Client 和 Server）分别放在自己的文件 Client.cs 和 Server.cs 中。这是一种常见的约定，但不是必须的。此命令调用 C# 编译器 csc 来编译客户端库。

```
csc /target:library Client.cs
```





```
// ... continued

public string Receive()
{
    int nbytes = connectionSocket.Receive(receiveBuf);
    string command =
        System.Text.Encoding.ASCII.GetString(receiveBuf, 0, nbytes);
    return command; // command.Length = 0 means connection closed
}

public void Send(double datum)
{
    string response = String.Format("{0:F1}*", datum); // 1 decimal digit
    byte[] sendBuf = System.Text.Encoding.ASCII.GetBytes(response);
    connectionSocket.Send(sendBuf);
}

public void CloseConnection()
{
    connectionSocket.Close();
}

public void Close()
{
    listenerSocket.Close();
}
}
}
```

图 2.4. 远程仪器服务器类（2）。

在 .NET 框架中，一起编译（在一个 csc 命令中）的代码集合称为源程序。在这个简单示例中，源程序是单个文件中的单个类。通常，库的源程序包含多个文件中的多个类或其他类型。编译源程序会创建一个称为程序集的二进制文件。程序集是 .NET 框架的软件组件。库是供应用程序（或其他库）使用的程序集；它没有主方法。库的文件类型为 .dll。

我们为服务器类创建另一个库。我们为温度传感器类 Temperature（图 2.6）创建第三个库。该类提供一个 Sample 方法，用于从温度传感器获取一个样本，以及一个 ConvertToCelsius 方法，用于将温度样本从华氏度转换为摄氏度。这个版本的 Temperature 是一个模拟器；它提供一个存根 Sample 方法，不需要实际传感器硬件，因此你可以在任何提供 .NET 框架的计算机上使用它。

```
using System;
using System.Net;
using System.Net.Sockets;
using System.Threading; // Thread.Sleep

namespace ClientServerImpl
{
    // Wrapper for .NET client socket
    public class Client
    {
        Socket socket;

        const int BUFLEN = 4;
        byte[] receiveBuf = new byte[BUFLEN];

        // method Client.Socket assigns instance of System.Net.Sockets.Socket
        public void Socket()
        {
            socket = new Socket(AddressFamily.InterNetwork,
                SocketType.Stream, ProtocolType.Tcp);
        }

        public void Connect(string ipAddr, int port)
        {
            socket.Connect(new IPEndPoint(IPAddress.Parse(ipAddr), port));
        }

        public void Send(string command)
        {
            byte[] sendBuf = System.Text.Encoding.ASCII.GetBytes(command);
            socket.Send(sendBuf);
        }

        public double Receive()
        {
            int nbytes = socket.Receive(receiveBuf);
            string response = System.Text.Encoding.ASCII.GetString(receiveBuf, 0, nbytes);
            return Double.Parse(response);
        }

        public void Close()
        {
            socket.Close();
        }

        public void Sleep(int seconds)
        {
            Thread.Sleep(1000*seconds); // convert seconds to milliseconds
        }
    }
}
```

图 2.5. 远程仪器客户端类。

```
namespace ClientServerImpl
{
    // Temperature sensor simulator

    public class Temperature
    {
        static int i = 0; // Index for cycling through simulated data
        static double[] temperature = { 71.2, 71.3, 71.4 }; // simulated data

        // Simulate acquiring sample from sensor, substitute for real sensor
        public double Sample()
        {
            return temperature[i++ % temperature.Length]; // cycle through data
        }

        public static double ConvertToCelsius(double temperature)
        {
            return 5*(temperature - 32.0)/9;
        }
    }
}
```

图 2.6. 远程仪器温度传感器类。

我们的每个源文件都以命名空间声明开头：

```
namespace ClientServerImpl
```

每个类（或其他类型）都有一个由其声明中出现的 _简单名称_ 和其所在的命名空间组成的 **完全限定名**。例如，Server 是一个简单名称；我们服务器类的完全限定名是 ClientServerImpl.Server。命名空间和完全限定名使得可以避免名称冲突，即其他程序使用相同的简单名称（Server 等）。命名空间声明是可选的，但应在预期将集成到更大系统中的代码中使用。`using` 语句标识源程序中使用的其他类型的命名空间，因此我们可以使用它们的简单名称（例如 `Socket`），而不是它们的完全限定名（例如 `System.Net.Sockets.Socket`）。在开发过程中，通常（但不是必须）将声明不同命名空间的文件放在不同的目录中。这使得可以使用（简短的）简单名称作为文件名，而无需担心创建文件名冲突。

## 2.5 应用程序

我们的两个应用程序 `Monitor` 和 `Logger`（图 2.7 和 图 2.8）各包含一个主方法，用于调用我们库中的方法。这些应用程序提供了

```
using System;
using System.Net; // Dns and IPHostEntry

namespace ClientServerImpl
{ // Remote instrument standalone server program, works with Logger client
    class Monitor
    { #region usage method, writes help text (code not shown)
        static void Main(string[] args)
        { string host = "127.0.0.1";
            int port = 8000;
            int sessions = Int32.MaxValue; // unlimited, in effect
            IPHostEntry iphe; // for checking host address string
            string command;
            double temperature;
            #region Check and process command line arguments (code not shown)
            Server server = new Server();
            Temperature sensor = new Temperature();
            server.Socket();
            server.Bind(host, port);
            Console.WriteLine("{0:u} Temperature server at {1} binds port {2}",
                DateTime.Now, host, port);
            server.Listen();
            for (int i = 0; i < sessions; i++)
            { server.Accept();
                Console.WriteLine("{0:u} Temperature server accepts connection",
                    DateTime.Now);
                do
                { command = server.Receive();
                    if (command.Length > 0) { // command contents don't matter
                        temperature = sensor.Sample();
                        server.Send(temperature);
                    }
                } while (command.Length > 0); // 0 indicates connection closed
                server.CloseConnection();
                Console.WriteLine("{0:u} Temperature server connection closed",
                    DateTime.Now);
            }
            server.Close();
            Console.WriteLine("{0:u} Temperature server exits", DateTime.Now);
        } }
}
```

图 2.7. 温度监视器，一个服务器应用程序。

```
using System;
using System.Net; // Dns and IPHostEntry

namespace ClientServerImpl
{
    // Remote instrument standalone client program, works with Monitor server.

    class Logger
    {
        #region usage method, writes help text (code not shown)

        static void Main(string[] args)
        {
            string host = "127.0.0.1";
            int port = 8000;
            int nsamples = Int32.MaxValue; // unlimited, in effect
            int interval = 1;
            string command = "T"; // get temperature sample
            string units = "F";

            double temperature;
            IPHostEntry iphe; // for checking host address string

            #region Check and process command line arguments (code not shown)

            Client client = new Client();
            client.Socket();
            client.Connect(host, port);
            for (int i = 0; i < nsamples; i++)
            {
                client.Send(command);
                temperature = client.Receive();
                if (units == "C")
                    temperature = Temperature.ConvertToCelsius(temperature);
                Console.WriteLine("{0:u} Temperature server at {1} = " +
                    "port {2} reports {3:F5} {4}",
                    DateTime.Now, host, port, temperature, units);
                client.Sleep(interval);
            }
            client.Close();
        }
    }
}
```

图 2.8. 温度记录器，一个客户端应用程序。





控制结构（序列、循环和条件语句）实现我们的协议，并提供库使用的数据（例如 IP 地址和端口号）。

编译应用程序时，它会引用所使用的库：编译器会查询库程序集以获取所需信息。此命令编译 Monitor 应用程序，该应用程序使用 Server 和 Temperature 库。

```
csc /target:exe /reference:Server.dll,Temperature.dll Monitor.cs
```

在 .NET 框架中，应用程序是包含主方法的程序集。其文件类型为 .exe。应用程序程序集不包含其使用的库的已编译代码。相反，它在执行时加载这些库程序集。引用的库在编译应用程序时以及执行时都必须可用。¹

至此，我们对远程仪器软件的描述结束。现在可以描述我们的测试和分析了。

## 2.6 单元测试

我们从单元测试开始测试和分析。测试通过执行软件来检查软件。被测试的软件称为待测实现（IUT）。不同种类的测试可以根据 IUT 中包含的软件量来区分。系统测试执行整个应用程序，例如我们的 Logger 或 Monitor 程序。单元测试执行构成应用程序的某些部分或单元。在 C# 中，单元是类或其他类型。在 .NET 框架中进行单元测试时，IUT 是一个库（或多个库），例如我们的 Client 和 Server 库。创建和运行单元测试需要熟悉源代码，并能够访问开发人员使用的相同文件和工具。通常，单元测试由编写代码的同一批开发人员完成。

在本示例中，我们使用 NUnit 测试工具，它是 xUnit 家族的 .NET 成员，该家族还包括 JUnit（用于 Java）、CppUnit（用于 C++）等其他工具。² NUnit 提供一个用于编写测试的库，该库定义了多个特性和断言。NUnit 还提供测试运行器应用程序，用于执行测试并报告结果。

¹ 定位库有许多选项：库可以与应用程序在同一目录中，也可以在名为全局程序集缓存（GAC）的特殊 .NET 目录中，或者在由 .NET .config 文件之一标识的目录中。

² 某些版本的 Microsoft Visual Studio 包含类似的单元测试工具。

using System;
using NUnit.Framework;

namespace Sample.ClientServerImpl
{
    // Test fixture for remote instrument Server, Client, Temperature classes

    [TestFixture]
    public class Tests
    {
        #region [SetUp], [TearDown] methods (code not shown)

        // Check Fahrenheit to Celsius conversion, one data point
        [Test]
        [Category("Convert")]
        public void Convert32()
        {
            Assert.AreEqual(Temperature.ConvertToCelsius(32), 0);
        }

        // Check Fahrenheit to Celsius conversion, several data points
        [Test]
        [Category("*Convert*")]
        public void ConvertMany()
        {
            Assert.AreEqual(Temperature.ConvertToCelsius(32), 0);
            Assert.AreEqual(Temperature.ConvertToCelsius(98.6), 37);
            Assert.AreEqual(Temperature.ConvertToCelsius(212), 100);
            Assert.AreEqual(Temperature.ConvertToCelsius(212), 101); //Fail!
        }

        #region Other tests (code not shown)
    }
}
```

![](img/7e12713effe728945bb223d2587b52e8_41_0.png)

要为 NUnit 编写单元测试，请编写一个具有 *测试方法* 的 *测试夹具类*。分别使用 NUnit 的 `[TestFixture]` 和 `[Test]` 特性对其进行标记。每个测试方法都封装了一个可以通过或失败的单个测试；它会调用 IUT（待测库或库）中的一个方法（或多个方法）并检查结果。调用 NUnit 断言，例如 `Assert.AreEqual`，以检查每个测试的结果。我们的 `Tests` 类是用于测试我们的远程仪器库的 NUnit 测试夹具（图 2.9）。

*特性* 提供关于类型或成员的程序员定义的信息，这些信息存储在程序集中，可由其他程序检索。NUnit 库中定义的 `[TestFixture]` 和 `[Test]` 特性由 NUnit 测试运行器应用程序使用，以识别程序集中的测试类和测试方法。特性可以有参数：特性 `[Category("Convert")]` 指示以下方法属于名为 `Convert` 的类别；可以命令测试运行器仅执行属于特定类别的测试。

断言检查测试是否通过或失败。在 NUnit 中，断言是对其 `Assert` 类中方法的调用，例如出现在我们 `Tests` 类中的对 `Assert.AreEqual` 的调用。每个断言都检查一个条件。如果条件为假，断言会抛出一个由测试运行器捕获的异常，测试运行器会报告测试 `失败`。

要构建测试，请编译测试类，同时引用正在测试的库（IUT）和 NUnit 库。这将创建另一个包含测试的库。

```
csc /target:library /reference:Client.dll,Server.dll,Temperature.dll ^
/reference:"%PROGRAMFILES%\\NUnit-Net-2.0 2.2.8\\bin\\nunit.framework.dll" ^
Tests.cs
```

要执行测试，请运行其中一个 NUnit 测试运行器应用程序，在命令行或 GUI 中标识您的测试库。此命令运行命令行测试运行器。

```
nunit-console /include:Convert Tests.dll
```

测试结果显示在控制台上：

```
Included categories: Convert
..F
Tests run: 2, Failures: 1, Not run: 0, Time: 0.501 seconds

Failures:
1) ClientServerImpl.Tests.ConvertMany :
   expected: <100>
   but was: <101>
   at ClientServerImpl.Tests.ConvertMany()
```

此报告表明运行了两个测试，其中一个失败，并提供了一些关于失败的信息。在下一节中，我们将更仔细地查看这些测试。

## 2.7 一些简单场景

我们的 `Tests` 类包含两个测试方法，`Convert` 和 `ConvertMany`，用于测试我们 `Temperature` 类中的 `ConvertToCelsius` 方法（图 2.9）。NUnit 测试方法必须是没有参数的 `public void` 方法，并且必须标记有 `[Test]` 特性。我们还使用可选的 `[Category("Convert")]` 特性对它们进行了标记，以便可以命令测试运行器仅运行这些测试。

每个测试方法都测试一个 _运行_，即由一系列方法调用和其他语句组成的程序行为样本。Convert32 测试一个非常简短的运行，仅包含单个方法调用。其主体是一行：

```
Assert.AreEqual(Temperature.ConvertToCelsius(32), 0);
```

我们恰好知道 32°F（水的冰点）对应 0°C；此测试方法检查 `ConvertToCelsius` 方法是否正确计算了此情况的转换。此处的断言充当 _测试神谕_，即提供正确结果以确定测试是否通过或失败的权威。

测试方法可以进行多个方法调用并检查多个断言，因此可以测试比单个方法调用更长的运行。我们的 `ConvertMany` 方法检查其他一些众所周知的转换。其主体是几行：

```
Assert.AreEqual(Temperature.ConvertToCelsius(32), 0);
Assert.AreEqual(Temperature.ConvertToCelsius(98.6), 37);
Assert.AreEqual(Temperature.ConvertToCelsius(212), 100);
Assert.AreEqual(Temperature.ConvertToCelsius(212), 101); // Fail!
```

如果测试方法中的任何断言失败，测试运行器会将该测试视为失败。这里我们故意在测试末尾放置了一个不正确的断言，以演示 NUnit 如何指示测试失败。这是我们在上一节中观察到的测试失败的原因。它还说明，测试失败并不一定表示 IUT 有缺陷。可能是测试本身有缺陷！

`ConvertToCelsius` 方法是单元测试的理想对象，因为它从其参数（华氏温度）中获取所需的所有信息，并在其返回值（摄氏温度）中提供计算出的所有信息。它不使用任何存储的信息，并且不会计算必须从一个方法调用存储到下一个方法调用的新信息。相同的输入始终产生相同的输出，因此每个方法调用都独立于所有其他调用；之前调用的历史记录无关紧要。存储的信息称为 _状态_，因此具有这些属性的方法被称为 _无状态_。它的行为类似于数学函数，因此也被称为 _函数式_。

无状态方法是单元测试的理想对象。其行为不依赖于上下文，因此测试可以非常简短。而且，从这个意义上说，每个测试都是确定性的：在任何上下文中，使用相同的参数调用时，该方法的行为始终与测试中完全一致。测试无状态方法的唯一问题是选择能够实现良好覆盖的参数。





```
// Client requests one temperature sample, server responds
[Test]
[Category("ClientServer")]
public void LogOneSample()
{
    const int port = 8000;
    const string host = "127.0.0.1"; // localhost
    string received, command = "r"; // get temperature sample
    double temperature = 212;
    double response;

    Client client = new Client();
    Server server = new Server();
    server.Socket();
    server.Bind(host, port);
    server.Listen();
    client.Socket();
    client.Connect(host, port); // Connect before Accept is OK
    server.Accept(); // Accept after Connect does not block
    client.Send(command);
    received = server.Receive();
    server.Send(temperature);
    response = client.Receive();
    Assert.AreEqual(command, received);
    Console.WriteLine("Server sent {0:F1}, client received {0:F1}", temperature, response);
    Assert.AreEqual(temperature, response);
    client.Close();
    server.CloseConnection();
    server.Close();
} // LogOneSample
```

图 2.10. 客户端/服务器场景的测试方法。

method's behavior. But many methods are not state-independent. This introduces complications, as we shall now see.

## 2.8 A more complex scenario

We would like to write tests that exercise more of the behavior exhibited by the applications. Our test method LogOneSample tests the smallest realistic run: the client requests one temperature sample and the server responds (Figure 2.10).

A realistic test of a client/server system tests one end at a time, the client or the server. From the point of view of each end, the other end is *nondeterministic*: its behavior cannot be predicted. This poses practical problems for coding tests. Here we avoid these problems by creating a *sandbox*, a testing environment where we remove the nondeterminism by controlling both client and server. Both can run on the same computer, and use the localhost IP address. In fact, we can call both client and server methods from the same test method. We call the methods in a single thread, taking care to interleave the method calls in an order that conforms to the protocol (Figure 2.2). This test exercises most of the methods in the `Client` and `Server` classes. However, it omits the `Temperature` class and assigns a temperature value in the test code instead. The assertions check that the command sent by the client is received by the server, and the temperature sent by the server is received by the client. The test also writes a progress message to the console, which is displayed by the test runner.

Here is a test run.

```
nunit-console /include=ClientServer.Tests.dll

...

Included categories: ClientServer
Server sent 212.0, client received 212.0

Tests run: 1, Failures: 0, Not run: 0, Time: 0.230 seconds
```

The test succeeds and the expected progress message appears. Can we conclude from this that the applications will work?

## 2.9 Failures in the field

One day we connect up our measurement system (as in Figure 2.1), start the server and the client, and leave them running. All goes well until the temperature reaches 100°. At the client, we see:

```
2006-11-07 16:07:01 Temperature server at port 8023 reports 99.8 F
2006-11-07 16:07:11 Temperature server at port 8023 reports 99.9 F
2006-11-07 16:07:21 Temperature server at port 8023 reports 100.0 F
2006-11-07 16:07:31 Temperature server at port 8023 reports 0.0 F
2006-11-07 16:07:41 Temperature server at port 8023 reports 99.9 F
2006-11-07 16:07:51 Temperature server at port 8023 reports 99.8 F
```

That 0.0 sample right after 100.0 looks suspicious. Perhaps there is a poor connection at the sensor? But a few minutes later we see:

```
2006-11-07 16:10:21Z Temperature server at port 8023 reports 99.8 F
2006-11-07 16:10:31Z Temperature server at port 8023 reports 99.9 F
2006-11-07 16:10:41 Temperature server at port 8023 reports 100.0 F
2006-11-07 16:10:51Z Temperature server at port 8023 reports 99.0 F
2006-11-07 16:11:01Z Temperature server at port 8023 reports 999.0 F
2006-11-07 16:11:11Z Temperature server at port 8023 reports 899.0 F
```

That doesn't look like a bad connection. Investigating at the embedded computer confirms that the sensor and server program are working correctly.

It seems significant that troubles appear after the temperature reaches 100. But our unit test for 212 passed. What could be wrong?

## 2.10 Failures explained

After some investigation we discover the defect: the incorrect code that caused the failures.3 The client’s receive buffer is only four bytes long (BUFLEN in the Client class, Figure 2.5). We intended 40, not 4: a typographical error that was not caught by the compiler, by inspection, or by unit testing. When the server sends more than four characters, for example, 100.0, the client only reads the first four, 100., here, and then finds the remaining character(s) in the buffer the next time it calls Receive. In this way, a single sample can cause the client to become unsynchronized with the server, resulting in incorrect readings on one or more subsequent samples.4 The unit test of Section 2.8 passed because the client Receive method uses Double.Parse to convert the buffer contents to a floating point number. This returns the same result when trailing zeroes are omitted, so the assertion did not detect that the final character was missing from the sample. This test only acquired one sample; subsequent samples that would have caused the assertion to fail were not requested.

You might object that this example is naive and unrealistic. In fact, it is a simplified account of a real experience that was too complicated to describe here in full detail.

## 2.11 Lessons learned

Some defects can only be revealed by realistic scenarios that resemble actual application program runs (as in Section 2.9), where we execute long sequences of different methods from several classes, and observe the effects of each method. In this example, we had to execute several methods in the correct sequence to set up the client/server connection before we could execute the defective code. Even then, executing the defective code did not cause a failure immediately. The defective code affected storage (or state), so the failure did not occur until later. Such defects cannot be exposed by typical unit tests (as in Section 2.6), where we only execute a short sequence of method calls (perhaps just one) and check a single result.

It is possible to call more realistic runs in unit tests, as we attempted in Section 2.8, but this requires a great deal of effort. Unit test tools only automate test execution and logging test results; they still require the tester to code every run and each assertion. Some unit testing guides recommend writing as much or more test code as implementation code.³ Our barely realistic unit test (Figure 2.10) is almost as long as the main methods in our applications (Figures 2.7 and 2.8). It is still too short; it did not detect the defect.

We need more automation to generate and check realistic runs for testing. Simply calling methods at random would not work; we need meaningful sequences of method calls.

## 2.12 Model-based testing reveals the defect

Our methods automate test generation and checking, in addition to test execution and logging. The tester must describe the ordering constraints on methods and the intended results of methods by writing a model program. Our technology can then use the model program to automatically generate and check realistic runs of any desired length. Moreover, our methods can handle nondeterminism, so we can run more realistic tests where we only control one end of the client/server pair.

We develop a model program for analyzing and testing this system in Chapter 5. We automatically generate tests from this model program in Chapter 8. Here is a test run that reveals the defect:

```
TestResult(0, Verdict("Failure"),
    "Action 'ClientReceive_Finish(double \"99.9\")' not enabled in the model",
    Unexpected return value of finish action expected:
    ClientReceive_Finish(double "99.9"))
Trace(
    Test(0),
    ServerSocket(),
    ServerBind(),
    ServerListen(),
```

5 For example, see Rainsberger (2005, p. 79).





```
ClientSocket(),
ClientConnect(),
ServerAccept(),
ServerSend(double("100")),
ClientReceive_Start(),
ClientReceive_Finish(double("100")),
ServerSend(double("99.99")),
ClientReceive_Start(),
ClientReceive_Finish(double("99"))
)
)
```

该消息表明该测试失败，因为客户端接收方法返回的值 99 与模型程序自动计算的预期返回值 99.9 不一致。该工具以易于理解但与 C# 语法不同的语法报告自动生成的测试运行执行情况。这种语法将方法调用和返回的工具内部表示表示为称为术语的数据结构，我们将在后续章节中解释其优势。请放心，您将使用普通 C# 编写模型程序并对工具进行编程。

本章描述了代码中微小缺陷（仅仅是一个拼写错误）的影响。我们还拥有分析方法，可以检测规格说明或设计过程中产生的更深层错误，如下一章所示。

### 2.13 练习

- 1. (库，应用程序)。编写新的服务器和客户端程序 Probe 和 Sampler，分别使用我们的 Server 和 Client 类。在此协议中，服务器先启动，并等待客户端的连接。服务器通过立即发回温度来响应，然后关闭连接。客户端读取温度，然后退出。服务器可以等待另一个客户端连接，也可以退出。
- 2. (库)。考虑为 Server.Send 的 datum 参数和 Client.Receive 的返回类型选择 double 类型。这种选择是否导致了故障（第 2.9 节）？还可以选择哪些替代方案？讨论库设计对单元测试的影响。
- 3. (单元测试的替代方案)。本章讨论的缺陷未被单元测试暴露，但故障证据出现在应用程序输出中（第 2.9 节）。你能编写软件自动检测此类故障吗？讨论单元测试与分析日志文件相比，在检测缺陷方面的优缺点。

## 3 为什么需要基于模型的分析

本章演示了为什么需要基于模型的分析。我们展示了一个存在设计错误的程序，这些错误会导致安全违规（程序到达禁止状态）、死锁（程序似乎停止运行并停止响应事件）和活锁（程序无休止地循环但无法取得进展）。我们预览了分析和可视化技术，并展示它们如何在开始任何测试之前揭示设计错误。

### 3.1 响应式系统

假设我们正在开发一个运行在连接传感器、定时器和监督程序的嵌入式计算机上的进程控制程序（图 3.1）。第 2 章讨论的温度监视器可能是该系统的一个组件；在这里我们考虑更高级别的集成。这是一个响应环境中事件的响应式系统。在本章中，我们只考虑其一个特性：温度校准因子。受控过程取决于温度。为了准确控制过程，控制程序必须从传感器获取温度读数，并使用它来计算校准因子。然后，校准因子用于后续的过程控制计算（此处不予讨论）。

过程中的温度可能会连续变化，因此控制程序必须频繁采样温度。控制程序经常轮询传感器（请求一个样本）。传感器通常会响应一条包含最近测得温度的消息。我们区分程序发出的可控操作和源自连接设备的可观察操作。对于可观察操作，程序所能做的就是等待它们（并观察它们）。轮询是可控操作，消息到达是可观察操作。在图 3.1 中，可观察操作前面带有问号 ?。任何包含可观察操作的系统都是响应式系统。有时响应式系统也被称为 *事件驱动系统*。响应式系统包括嵌入式控制系统、操作系统和大多数用户界面。响应式系统与 *闭环系统* 形成对比，在闭环系统中，所有操作都是可控的。

![](img/7e12713effe728945bb223d2587b52e8_50_0.png)

图 3.1. 进程控制器，一个响应式系统。

监督程序按照自己的计划，经常命令控制程序计算校准因子。控制程序通过使用最近获得的温度样本计算校准来响应。校准命令的到达是另一个可观察操作。控制程序无法预测下一个可观察操作是什么，也无法预测它何时发生。可观察操作是 *非确定性* 的。

控制程序通过启动定时器（一个可控操作）来安排每个轮询操作；当定时器超时（一个可观察操作）时，程序轮询传感器（可控）并开始等待消息。当消息到达（可观察）时，程序再次启动定时器，循环重新开始。定时器在超时前等待的间隔决定了轮询发生的近似频率。不要求轮询严格周期性。

控制程序应在传感器偶尔出现故障行为的情况下继续工作。传感器在被轮询时可能不响应。为了防止无限期等待无响应的传感器，程序每次轮询时都会再次启动定时器（一个可控操作）。过一段时间后，要么消息到达（一个可观察操作），要么定时器超时（另一个可观察操作）；这是非确定性的另一个示例。如果发生超时，控制程序命令传感器重置，这可能会清除问题。如果传感器这样做，它会发回一条包含温度样本的消息。

故障传感器可能会报告错误的温度。控制程序试图检测这种情况。温度可能在很宽的范围内变化，因此简单检查温度是否在该范围内是不可靠的；错误的温度可能会被接受。相反，我们依赖于这样一个事实：该系统中的温度变化不能太快。我们要求每个温度样本与前一个样本接近。如果某个样本与前一个样本的差异超过特定容差，则该传感器被视为故障，不再请求样本。相反，控制程序命令传感器重置。如果传感器通过发回一个可接受的温度来响应，该温度与最后一个良好样本接近，则该传感器被视为再次正常工作，控制程序恢复轮询。控制程序不得使用被视为错误的温度样本计算校准因子，因为这将导致使用错误的校准因子控制过程，可能会产生严重后果。我们有一个安全要求，规定控制器不得做任何坏事：程序不得使用错误的温度样本计算校准因子。我们还有一个活性要求，规定控制器必须做一些好事：控制器必须响应命令计算校准因子（除非这会违反安全要求）。

### 3.2 实现

我们的控制程序采用实现响应式程序的典型策略（图 3.2–3.6）。可观察操作由事件实现，可控操作由称为处理程序的方法实现。程序等待可观察操作。当发生一个时，程序执行分发程序（选择处理程序的代码），然后执行分发程序选择的处理程序。当处理程序返回时，程序再次等待下一个可观察操作。

我们将控制程序分为两个类。Controller 类是一个包含分发程序和处理程序的库（图 3.2–3.4）。它在很大程度上独立于任何操作系统或框架。我们还提供一个模拟器应用程序，因此我们可以在任何提供 .NET 框架的计算机上试验控制程序设计。模拟器替代了实际控制程序所需的更复杂的支持（包括设备驱动程序等）。模拟器类是一个生成实现我们可观察操作的事件的应用程序（图 3.5 和 3.6）。它还提供一个简单的用户界面，以便我们可以通过单击表单上的按钮来触发事件。

我们的模拟器使用 C# 事件和 .NET 框架，特别是 System.Windows.Forms 命名空间提供的事件机制。例如，在我们的 Simulator 类中，c_timer 是 .NET 定时器，c_timer.Tick 是其 Tick 事件（图 3.5）。语句

```
c_timer.Tick += new EventHandler(timer_Tick);
```





```csharp
namespace ReactiveImpl
{
    using System;

    public enum ControlEvent { Timeout, Message, Command, Exit }

    public enum WaitFor { Timeout, Message }

    public enum Sensor { OK, Error }

    public class Controller
    {
        public const int MessageTimeout = 3000; // msec, plenty of time
        public const int PollingInterval = 3000; // msec

        ControlEvent cevent;
        WaitFor waitFor = WaitFor.Timeout; // enable Reset
        Sensor sensor = Sensor.Error; // enable Reset
        string buffer;
        double previous = Double.MaxValue; // missing value flag

        public System.Windows.Forms.Timer timer =
            new System.Windows.Forms.Timer();

        public void ReceiveEvent(ControlEvent cevent, string buffer)
        {
            bool msgcev = (cevent == ControlEvent.Message);
            Console.WriteLine("?{0}[{1}, {2}, {3}]",
                cevent, msgcev ? " *"+buffer+"*" : "",
                waitFor, sensor == Sensor.OK ? " *"+buffer+"*" : "");
            this.cevent = cevent;
            if (msgcev) this.buffer = buffer; // else ignore buffer arg.
        }

        public void DispatchHandler()
        {
            if (ResetEnabled()) Reset();
            else if (PollEnabled()) Poll();
            else if (CheckMessageEnabled()) CheckMessage();
            else if (ReportLostMessageEnabled()) ReportLostMessage();
            else if (CalibrateEnabled()) Calibrate();
        }

        // to be continued ...
    }
}
```

图 3.2. 带有调度程序和处理程序的进程控制器类 (1).

```cpp
// ... continued
bool ResetEnabled()
{
    return (cevent == ControlEvent.Timeout && waitFor == WaitFor.Timeout
            && sensor == Sensor.Error);
}

void Reset()
{
    Console.WriteLine(" Reset");
    ResetSensor();    // send reset command to sensor
    StartTimer(MessageTimeout); // wait for response from sensor
    waitFor = WaitFor.Message;
}

bool PollEnabled()
{
    return (cevent == ControlEvent.Timeout && waitFor == WaitFor.Timeout
            && sensor == Sensor.OK);
}

void Poll()
{
    Console.WriteLine(" Poll");
    PollSensor();    // send poll command to sensor
    StartTimer(MessageTimeout); // wait for response from sensor
    waitFor = WaitFor.Message;
}

bool CalibrateEnabled()
{
    return (cevent == ControlEvent.Command && waitFor == WaitFor.Timeout
            && sensor == Sensor.OK);
}

void Calibrate()
{
    Console.WriteLine(" Calibrate '{0}'", buffer);
    double data = Double.Parse(buffer);
    // compute with data (not shown)
}

// to be continued ...
```

```csharp
// ... continued

bool CheckMessageEnabled()
{
    return (cevent == ControlEvent.Message && waitFor == WaitFor.Message);
}

void CheckMessage()
{
    double tol = 5.0;
    Console.Write("CheckMessage '{0}'", buffer);
    try
    {
        double data = Double.Parse(buffer);
        if (previous == Double.MaxValue) previous = data; // initialize
        Console.Write("*, compare to '{0}', previous = ", previous);
        if (Math.Abs(data - previous) < tol) {
            previous = data;
            sensor = Sensor.OK;
        }
        else sensor = Sensor.Error; // retain old previous
        Console.WriteLine("*, {0}*", sensor);
    }
    catch {
        sensor = Sensor.Error;
        Console.WriteLine("*, Error*");
    }
    CancelTimer(); // cancel MessageTimeout
    StartTimer(PollingInterval); // wait for next time to poll
    waitFor = WaitFor.Timeout;
}

bool ReportLostMessageEnabled()
{
    return (cevent == ControlEvent.Timeout && waitFor == WaitFor.Message
        && sensor == Sensor.OK);
}

void ReportLostMessage()
{
    Console.WriteLine("ReportLostMessage*");
    // sensor = Sensor.Error; NOT! Doesn't change sensor
    StartTimer(PollingInterval); // wait for next time to poll
    waitFor = WaitFor.Timeout;
}

void PollSensor() { }
void ResetSensor() { }
void CancelTimer() { timer.Enabled = false; }
void StartTimer(int interval) { timer.Interval = interval; timer.Enabled = true; }

}
```

图 3.4. 带有调度程序和处理程序的进程控制器类 (3).

```csharp
namespace ReactiveImpl
{
    using System;
    using System.Drawing;
    using System.Windows.Forms;

    public class Simulator : Form
    {
        Controller c;

        Button btnMessageOK, btnMessageBad, btnCommand, btnExit;

        public Simulator()
        {
            // Controller

            c = new Controller();
            c.timer.Interval = Controller.PollingInterval;
            c.timer.Enabled = true;
            c.timer.Tick += new EventHandler(timer_Tick);

            // Panel

            Text = "Process Controller"; // caption

            btnMessageOK = new Button();
            btnMessageOK.Location = new Point(10, 10);
            btnMessageOK.Size = new Size(200, 50);
            btnMessageOK.Text = "MessageOK";
            btnMessageOK.Click +=
                new EventHandler(btnMessageOK_Click);

            #region Other buttons (code not shown)

            AutoScaleBaseSize = new Size(5, 13);
            ClientSize = new Size(220, 250);

            Controls.Add(btnMessageOK);
            #region Add other buttons (code not shown)
        }

        // to be continued ...
    }
}
```

图 3.5. 带有事件的进程控制模拟器应用程序 (1).

```csharp
// ... continued

// Handlers

protected void timer_Tick(object sender, EventArgs e)
{
    c.timer.Enabled = false; // Controller must restart timer
    c.ReceiveEvent(ControlEvent.Timeout, null);
    c.DispatchHandler();
}

#region Handlers for other buttons (code not shown)

protected void btnExit_Click(object sender, EventArgs e)
{
    c.ReceiveEvent(ControlEvent.Exit, null);
    Application.Exit();
}

// Run the simulation
public static void Main()
{
    Application.Run(new Simulator());
}
}
}
```

图 3.6. 带有事件的进程控制模拟器应用程序 (2).

将我们的方法 timer.Tick（图 3.6）注册为此事件的处理程序。当计时器超时时，它会引发其 Tick 事件，从而导致我们的处理程序方法 timer.Tick 执行。这种机制还确保事件一次一个地传递到我们的控制器，以便在传递下一个事件之前处理每个事件。

在 Controller 类中，DispatchHandler 方法是调度程序，用于在事件发生后选择要运行的处理程序。它包含控制器的核心逻辑：

```csharp
public void DispatchHandler()
{
    if (ResetEnabled()) Reset();
    else if (PollEnabled()) Poll();
    else if (CheckMessageEnabled()) CheckMessage();
    else if (ReportLostMessageEnabled()) ReportLostMessage();
    else if (CalibrateEnabled()) Calibrate();
}
```

调度程序是一组 if 语句。在第一个 if 语句中，Reset() 是对处理程序的调用，ResetEnabled() 是守卫，即处理程序被调用时必须为 true 的布尔表达式。守卫为 true 的处理程序被称为已启用。第 3.1 节中描述的控制器设计逻辑是通过编写守卫和处理程序主体来实现的。例如，以下是 Reset 处理程序的守卫：

```csharp
bool ResetEnabled()
{
    return (cevent == ControlEvent.Timeout
        && waitFor == WaitFor.Timeout && sensor == Sensor.Error);
}
```

当发生超时事件时，此守卫会导致程序调用 Reset 处理程序，前提是控制程序正在等待超时且传感器被认为是错误的。相比之下，以下是 Poll 处理程序的守卫：

```csharp
bool PollEnabled()
{
    return (cevent == ControlEvent.Timeout
        && waitFor == WaitFor.Timeout && sensor == Sensor.OK);
}
```

此守卫与前一个守卫相似，但当传感器被认为工作正常时，它会在超时事件后调用 Poll（而不是 Reset）。请注意，在同一事件后可能会调用不同的处理程序，具体取决于其他变量的值。这就是为什么我们必须提供调度程序，而不是简单地将每个处理程序与事件关联。

每个处理程序都会分配守卫测试的某些变量。这里 Reset 分配 waitFor 以指示程序现在正在等待消息（而不是超时）。

```csharp
void Reset()
{
    Console.WriteLine(" Reset");
    ResetSensor(); // send reset command to sensor
    StartTimer(MessageTimeout); // wait for response from sensor
    waitFor = WaitFor.Message;
}
```

另外，调用 ResetSensor 命令传感器重置，这很快应该会导致另一条消息事件。但如果没有消息到达——如果传感器不




```
// Typical trouble-free scenario
[Test]
[Category("Typical")]
public void Typical()
{
    Controller c = new Controller();
    c.ReceiveEvent(ControlEvent.Timeout, null);
    c.DispatchHandler(); // Reset expected
    c.ReceiveEvent(ControlEvent.Message, "99.9");
    c.DispatchHandler(); // CheckMessage
    c.ReceiveEvent(ControlEvent.Timeout, null);
    c.DispatchHandler(); // Poll
    c.ReceiveEvent(ControlEvent.Message, "100.0");
    c.DispatchHandler(); // CheckMessage
    // Command before Timeout scheduled by second CheckMessage
    c.ReceiveEvent(ControlEvent.Command, null);
    c.DispatchHandler(); // Calibrate
    // Exit before Timeout scheduled by second CheckMessage
    c.ReceiveEvent(ControlEvent.Exit, null);
}

Console.Write("Did the expected handlers run? [y/n] ");
string answer = Console.ReadLine();
Assert.IsTrue(answer[0] == 'y' || answer[0] == 'Y');
}
```

图 3.7. 典型控制器运行的测试方法。

响应重置命令 – 对 StartTimer 的调用确保将发生超时事件。这将启用 ReportLostMessage 处理程序。

同样，其他守卫和处理程序也都经过编码，以协同工作，生成第 3.1 节中描述的行为。要启动控制器，Simulator 应用程序的构造函数启动计时器，Controller 中的变量都已初始化，以便在发生超时时启用 Reset 处理程序。

## 3.3 单元测试

控制器逻辑复杂，因此我们怀疑它可能存在缺陷。我们决定进行一些测试，以验证控制器是否按我们预期的方式运行。我们可以在沙盒中测试响应式程序，该沙盒用可控事件替换可观察事件。在我们的控制器中，可以通过直接从测试代码调用控制器的 ReceiveEvent 方法来实现这一点，而不是从事件处理程序调用它。

图 3.7 显示了一个 NUnit 测试方法，用于检查典型运行，其中控制器成功重置，然后轮询，然后计算校准因子。在此测试中，我们不仅检查最后的结果，还检查整个运行——事件和处理程序调用的完整序列——是否符合我们的预期。不清楚如何使用 NUnit 断言来实现这一点，因此我们编写测试方法来询问测试人员（人类用户）。测试人员必须查看测试输出并判断测试是否成功或失败，因此此测试不是完全自动化的。

在 nunit-console 中执行此测试会产生以下输出。以问号 ? 开头的行由 ReceiveEvent 编写；它们报告发生的事件类型、控制器预期的事件类型（waiter 变量）以及传感器是否被视为错误（sensor 变量）。缩进的行由处理程序方法编写；它们指示哪个处理程序运行，以及处理程序使用的数据。此测试成功。在收到有效消息后，传感器状态从 Error 变为 OK。之后，控制器执行计算校准因子的命令。

```
> nunit-console /include=Typical.Tests.dll
...
Included categories: Brief
..?Timeout, Timeout, Error
Reset
?Message '99.9', Message, Error
CheckMessage '99.9', compare to 99.9, OK
?Timeout, Timeout, OK
Poll
?Message '100.0', Message, OK
CheckMessage '100.0', compare to 99.9, OK
?Command, Timeout, OK
Calibrate '100.0'
?Exit, Timeout, OK
Did the expected handlers run? [y/n] y
Tests run: 1, Failures: 0, Not run: 0, Time: 2.353 seconds
```

我们编写了一个类似的测试方法，其中报告的温度与上一个样本相差太大。控制器不应计算校准因子，而应重置传感器。此测试也成功。在带有超出范围温度的消息之后，不执行校准命令；相反，没有处理程序运行。但随后控制器重置传感器，在收到更合理的温度后，控制器恢复执行校准命令。

```
> nunit-console /include=OutOfRangeMessage.Tests.dll
...
Included categories: OutOfRangeMessage
.?Timeout, Timeout, Error
Reset
?Message '99.9', Message, Error
CheckMessage '99.9', compare to 99.9, OK
?Timeout, Timeout, OK
Poll
?Message '999.9', Message, OK
CheckMessage '999.9', compare to 99.9, Error
?Command, Timeout, Error
?Timeout, Timeout, Error
Reset
?Message '100.1', Message, Error
CheckMessage '100.1', compare to 99.9, OK
?Timeout, Timeout, OK
Poll
?Message '101.5', Message, OK
CheckMessage '101.5', compare to 100.1, OK
?Command, Timeout, OK
Calibrate '101.5'
?Exit, Timeout, OK
Did the expected handlers run? [y/n] y
Tests run: 1, Failures: 0, Not run: 0, Time: 7.440 seconds
```

我们编写了另一个测试方法，用于检查控制器是否报告丢失的消息。此测试也成功。在 Timeout 事件之后跟随 Poll 处理程序，ReportLostMessage 处理程序运行。传感器状态保持 OK，因此控制器仍然执行校准命令。

```
> nunit-console /include=LostMessage.Tests.dll
...
Included categories: LostMessage
.?Timeout, Timeout, Error
Reset
?Message '99.9', Message, Error
CheckMessage '99.9', compare to 99.9, OK
?Timeout, Timeout, OK
Poll
?Timeout, Message, OK
ReportLostMessage
?Command, Timeout, OK
Calibrate '99.9'
?Timeout, Timeout, OK
Poll
?Message '99.9', Message, OK
CheckMessage '99.9', compare to 99.9, OK
?Command, Timeout, OK
Calibrate '99.9'
?Exit, Timeout, OK

Did the expected handlers run? [y/n] y

Tests run: 1, Failures: 0, Not run: 0, Time: 8.606 seconds
```

这些测试确认控制器在这些运行中按预期工作。我们能否由此得出结论，控制器将始终工作？

## 3.4 模拟中的故障

我们对模拟器进行实验，发现控制器并不总是按我们预期的方式运行。请回顾，我们预计如果传感器的最新样本在范围内，将执行校准命令，但如果最新样本超出范围，则不会执行。我们还预计控制器不应出现任何通用故障，例如程序崩溃（.NET 中未处理的异常）、死锁或无进展的无限循环。尽管有我们的预期，我们观察到所有这些情况的示例（我们可以通过编写单元测试来重现）。

在此运行中，CommandWhenWaiting，尽管传感器状态为 OK，校准命令仍被忽略。当控制器正在等待消息时，命令到达；没有处理程序运行。

```
?Timeout, Timeout, Error
Reset
?Message '99.9', Message, Error
CheckMessage '99.9', compare to 99.9, OK
?Timeout, Timeout, OK
Poll
?Command, Message, OK
?Message '100.0', Message, OK
CheckMessage '100.0', compare to 99.9, OK
```

在此运行中，OutOfRangeMessageWhenIdle，控制器使用超出范围的温度值执行校准命令。携带此值的消息延迟了；它在超时过期后到达，未被检查。

```
?Timeout, Timeout, Error
Reset
?Message '99.9', Message, Error
CheckMessage '99.9', compare to 99.9, OK
?Timeout, Timeout, OK
Poll
?Timeout, Message, OK
ReportLostMessage
?Message '999.9', Timeout, OK
?Command, Timeout, OK
Calibrate '999.9'
```

在此运行中，LostMessageWhenIdle，控制器进入死锁。传感器未响应初始重置命令。控制器未重新启动计时器；轮询永远不会开始。传感器状态永远不会变为 OK，因此永远不会执行校准命令。

```
?Timeout, Timeout, Error
Reset
?Timeout, Message, Error
?Command, Message, Error
?Command, Message, Error
```

在此运行中，InitialOutOfRangeMessage，控制器在没有进展的情况下循环。它不断发送重置命令，但传感器状态永远不会变为 OK。对初始重置命令的第一个响应消息超出范围，因此随后的范围内消息永远不会被接受，校准命令永远无法执行。

```
?Timeout, Timeout, Error
Reset
?Message '999.9', Message, Error
CheckMessage '999.9', compare to 999.9, OK
?Timeout, Timeout, OK
Poll
?Message '99.9', Message, OK




```
CheckMessage '99.9', compare to 999.9, Error
?Timeout, Timeout, Error
Reset
?Message '100.1', Message, Error
CheckMessage '100.1', compare to 999.9, Error
?Timeout, Timeout, Error
Reset
?Message '101.5', Message, Error
CheckMessage '101.5', compare to 999.9, Error
?Timeout, Timeout, Error
Reset
?Message '102.3', Message, Error
CheckMessage '102.3', compare to 999.9, Error
```

## 3.5 设计缺陷

导致这些故障的缺陷比第2章讨论的编码缺陷更深层。我们认为这些是设计错误。回顾一下，设计描述了系统是如何由各部分构建的，以及各部分如何通信。在这里，控制器是由事件和处理程序构建的，它们通过变量和定时器进行通信。设计由守卫表达式来表达，这些表达式测试变量以确定运行哪个处理程序，以及处理程序中分配这些变量并启动或取消定时器的语句。每个故障都源于与程序中的其他测试和分配结合时，无法产生预期行为的测试或分配。所有测试和分配都协同工作以产生行为，有必要全部考虑它们才能理解故障。

第3.4节所示的所有故障都可以用这种方式理解。CommandWhenWaiting 运行失败，因为当控制器正在等待消息时，没有针对 Command 事件的处理程序被启用。OutOfRangeMessageWhenIdle 运行失败，因为当控制器正在等待超时时，没有针对 Message 事件的处理程序被启用。LostMessageWhenIdle 运行在消息丢失后进入死锁，因为当控制器正在等待消息且传感器被视为出错时，没有针对 Timeout 事件的处理程序被启用，并且没有前一个处理程序请求另一条消息或安排另一个超时。InitialOutOfRangeMessage 运行无休止地循环，因为没有任何启用的处理程序能通过将传感器状态分配为 OK 来取得进展。

我们通过考虑一些典型运行并编写测试和分配来设计控制器，以使它们正常工作。但可能的运行远比我们考虑和测试的要多，因此我们的设计是有缺陷的。我们对使用模拟器进行实验感到厌倦。通过试错发现缺陷无法让我们有信心正在趋向于一个正确的设计。控制器可能还有更多失败的方式。我们如何确定已经考虑了足够多的运行？我们需要一种系统的方法来彻底检查设计。

## 3.6 评审与检查，静态分析

检测设计缺陷的传统方法是进行评审或检查，由人员检查设计文档和代码，通常同时参考可能错误的清单。这些保证技术与我们这样的程序很匹配，因为它们具有简单、规则的结构。控制程序主要由两种方法构建：守卫和处理程序，并具有由 `DispatchHandler` 方法表达的简单控制结构。这使得表达和检查代码应遵守的设计规则变得容易。设计应该是 *完整的*：每个状态下的每个事件都应该有一个启用的处理程序。设计应该是 *确定的*：每个状态下的每个事件只能有一个启用的处理程序。设计应该取得 *进展*：每个处理程序都应该执行使控制器更接近目标的语句，通常是通过启用不同的处理程序。第3.4节描述的每个故障都是由违反这些规则的缺陷引起的。

根据我们的设计规则来考虑，这个小程序中的缺陷是显而易见的。但一般来说，评审和检查耗时、主观且不可靠。这个小示例基于我们与一个具有大约一百个处理程序和一百个变量的程序的经验，在那里缺陷并不那么明显。

可以创建一个程序来自动化人类评审者执行的部分设计规则检查，从而消除繁琐和主观性。这种对源代码的自动化检查称为 *静态分析*，可以被视为编译器和样式检查器已经执行的检查的扩展。静态分析是一个有前途的研究领域，但这不是本书教授的方法。

## 3.7 基于模型的分析揭示设计错误

基于模型的分析揭示了我们控制器程序中的设计错误。我们编写一个表达设计的模型程序，然后使用我们的 `mpv`（模型程序查看器）工具来探索、搜索和显示表达模型程序行为的有限状态机（FSM）（图3.8）。（现在不需要阅读此图中的细节。）阅读 `mpv` 写入的消息，或在使用 `mpv` 高亮显示感兴趣特征时检查此显示，可以揭示每个缺陷。如何做到这一点将在后面的章节中解释（特别是第5章和第6章）。目前，我们只是展示可以做什么。

![](img/7e12713effe728945bb223d2587b52e8_65_0.png)

图3.8. 显示不安全状态的控制器FSM。

图3.8显示了我们模型程序的完整FSM。图3.9–3.11显示了FSM的部分，这些部分显示了通往有趣状态的路径。FSM中的每条路径都是系统的一个可能运行。FSM代表了该系统的所有可能运行。共有121个状态和239个状态之间的转换。模型程序必须有一些额外的方法和变量（这些在实现中不出现），用于表示控制器运行的环境，包括定时器和传感器。因此，图中的操作包括一些在控制器实现中不出现的操作。例如，我们实现中的 `Timeout` 事件必须在这里由 `Timeout`、`TimeoutMsgGate` 和 `TimeoutMsgLost` 表示。我们还需要一个 `NoHandler` 操作来表示当没有处理程序被启用时会发生什么。

对于安全性分析，mpv工具搜索不安全状态，即控制器在温度样本超出范围时尝试计算校准因子的状态。图3.8显示了完整的FSM；填充的椭圆是不安全状态。（不需要在图中直观搜索来找出是否存在不安全状态；该工具会写入消息报告它找到了四个。）图3.9显示了FSM的部分，该部分包括OutOfRangeMessageWhenIdle运行遍历的通往不安全状态的路径。

![](img/7e12713effe728945bb223d2587b52e8_66_0.png)

图3.9. 显示通往不安全状态路径的控制器FSM部分。

![](img/7e12713effe728945bb223d2587b52e8_67_0.png)

图3.10. 显示死锁的控制器FSM部分。

对于活性分析，该工具可以搜索死状态，即控制器无法到达任何已实现程序目标的接受状态的状态。最明显的死状态是死锁状态：程序停止，如LostMessageWhenIdle运行所示（图3.10）。这里的死锁由交替的Command和NoHandler操作的循环表示，无法逃脱。监督者始终可以命令控制器，因此Command操作始终被启用。但控制器无所作为：请记住，NoHandler是一个虚拟操作，表示没有处理程序被启用。其他死状态属于活锁，其中程序循环而不取得进展。在这个FSM中，我们找到了与InitialOutOfRangeMessage运行中发现的相同的无法逃脱的操作循环：Timeout、Reset、Message、CheckMessage（图3.11）。

![](img/7e12713effe728945bb223d2587b52e8_68_0.png)

图3.11. 显示活锁的控制器FSM部分。

这个FSM表达了控制器的所有可能行为，因此这里的分析是完整和确定的。之所以可能，是因为我们的控制程序只有少数变量，每个变量只有少数值，因此可以穷举（完全）探索。我们的技术也可以应用于无法穷举探索的系统。我们可以配置探索以达到一定程度的覆盖，虽然不完整，但仍能揭示许多缺陷（第11章）。

## 3.8 练习

- 1. 编写另一个可由控制器代码执行的运行，该运行违反第3.1节开头给出的安全要求。你的运行必须与第3.4节中的运行OutOfRangeMessageWhenIdle以及第3.7节中工具找到的最短路径运行都不同。通过编写单元测试或在模拟器中执行来确认你的运行。

- 2. 编写一个导致控制器崩溃（抛出未处理异常）的运行。通过编写单元测试或在模拟器中执行来确认你的运行。提示：参见 CheckMessage。

- 3. 展示如何修订Controller.cs，使控制器满足第3.1节末尾给出的安全性和活性要求。展示每个差异（必须添加、删除或更改的每个语句的内容和位置）。提示：使用第3.6节给出的设计规则。保留你修订后的程序，以供后面章节中的练习使用。





## 4 进一步阅读

本书介绍的概念基于数学和理论计算机科学的思想。读者当然不需要理解这些理论方面，才能使用我们介绍的技术。然而，有些读者可能有兴趣深入探讨这些主题，对于这些读者，我们可以指向以下信息来源。

本书贯穿始终介绍的模型程序的核心思想，基于尤里·古雷维奇（Yuri Gurevich）在20世纪80年代构思的抽象状态机（ASM）理论。ASM是描述算法步骤的一种正式方式。它提供了对程序状态的数学视角（包括面向对象科学家和具有复杂结构的系统的状态）。关于该主题已有大量成熟的科学文献。有兴趣了解ASM的读者可以参考密歇根大学维护的ASM网页（ASM, 2006）。特别值得关注的是“利帕里指南”（Gurevich, 1995）。

我们还借鉴了有限自动机、数理逻辑和集合论的思想。用于语言交集的自动机组合是一个核心概念。描述有限自动机及其性质的经典文献是Hopcroft和Ullman（1979）。关于逻辑和集合论的有用且实用的入门材料见Lipschutz（1998）。

Peled（2001）的著作中对包括建模、测试和静态分析在内的保证方法进行了数学严谨的综述。

本书中的思想是在1999年至2006年期间，在微软研究院的软件工程基础小组（FSE, 2006）中开发并付诸实践的。

基于模型的测试的其他观点见Utting和Legeard（2006）以及Broy等人（2005）的著作。这是一个活跃的研究领域，新方法和工具频繁涌现。作为示例，请参见Tretmans（1999）和Hartman及Nagin（2004）的论文，以及其中引用的参考文献。

关于建模、测试和分析特定方面的其他工作，在后续的进一步阅读章节（第9、13和17章）中进行了讨论和引用。

关于C#的标准参考文献是Hejlsberg等人（2006）的著作。

关于.NET框架最有用的文献实际上是关于公共语言基础结构（CLI，标准化子集）的。标准参考文献是Miller和Ragsdale（2004）的著作。Stutz等人（2003）著作的第一章是CLI及其动机的良好入门。

套接字API在Stevens（1990）的著作中有所讨论。

XUnit测试框架是Hamill（2004）著作的主题。

“模型程序”一词由Beizer（1995）使用，指编写用于充当神谕的程序。

我们已努力使我们的术语与IEEE标准（1983）、Beizer（1990, 1995）和Binder（1999）的术语表保持一致。

# Part II

## 具有有限模型的系统

## 5 模型程序

本章介绍模型程序。我们展示如何使用建模库中的属性以及一些编码约定，来编写可与工具协同工作的模型程序。

本章还解释了编写模型程序的过程：你必须经历的步骤，以理解实现并设计模型程序。编写模型程序并不意味着编写两次实现。通过关注模型的目的，你可以编写一个比实现小得多、更简单的模型程序，但它仍然表达了你想要测试或分析的功能。

在第二部分中，我们解释了使用可以穷举（完全）分析的有限模型程序进行建模、分析和测试。我们在此建模的程序和系统是“无限”的——也许在数学上并非无限，但太大而无法穷举分析。本章的一个主题是如何将“无限”系统的模型有限化（变为有限）。从第三部分开始，模型程序也是“无限”的；我们则对分析进行有限化。

本章我们将开发并解释三个模型程序：newreader用户界面、第2章的客户端/服务器系统以及第3章的反应式新闻广播。我们将在第6章对反应式系统模型进行安全性和活性分析。我们将在第8章使用客户端/服务器模型生成并检查实现的测试。

### 5.1 状态、动作和行为

首先，我们必须定义一些基本概念和术语。我们将在后续章节中演示这些概念。

模型程序是描述另一个程序或系统（称为实现）的行为的程序。这里我们说系统，是因为实现不必是单个程序。单个模型程序可以表示由多个程序组成的并发系统，或包括通过网络连接的多台计算机的分布式系统。模型程序还可以表示实现运行的环境，包括网络计算机之间传输中的消息，或源自连接硬件的事件。

动作是行为的单位。在许多类型的系统中，包括计算机系统，行为由离散的、不连续的步骤组成。每个步骤是一个动作。动作可以由几个较小的活动组成，但动作是*原子的*：一旦开始，它就会运行到完成，而不会被另一个动作中断或抢占。对于实现中的每种动作，模型程序中都有一个方法。当模型程序运行时，每个方法调用都代表实现中的一个动作。¹

状态是程序或系统在某一时刻存储的信息。状态的概念捕捉了我们对“情况”或“事态”的直觉：系统在某一时刻的重要属性。实现的状态由模型程序的变量表示。模型程序中变量的每个特定值分配都代表实现的一个特定状态（情况）。模型程序中表示实现状态的变量称为*状态变量*（以将其与模型程序的局部变量、参数等区分开来）。模型程序中的状态变量不必精确对应实现中的程序变量；它们可能表示未存储在实现变量中的信息（例如传输中的消息）。

每个程序或系统都从*初始状态*启动。初始状态通常是空闲或空状态。行为持续进行，直到系统达到*接受状态*。接受状态通常是程序目标已实现、某个工作单元已完成的状态。系统可能在接受状态停止；或者，它可能继续，开始新工作。从初始状态开始并在接受状态结束的一系列动作称为*运行*或*跟踪*。运行不能以非接受状态结束（如果模型程序未识别任何接受状态，运行可以以任何状态结束）。模型程序的运行是方法调用（及返回）的序列。

程序或系统的行为是它可以执行的所有运行的完整集合。*契约模型程序*是一个*规范*，它描述其实现的所有允许行为：它描述其实现必须做什么、可能做什么，以及必须*不*做什么。契约模型程序可以执行的每个运行都代表其实现必须能够执行的运行。契约模型程序不能执行其实现被禁止执行的任何运行。契约模型程序通常拥有大量的运行；

¹ 这是一种简化；实现中的动作与模型程序中的方法之间的关系并不总是一对一。后续章节和附录A将讲述完整的故事。





![](img/7e12713effe728945bb223d2587b52e8_76_0.png)

图 5.1. Withtext 模式下的新闻阅读器主题页面。

有时，数量可能是无限的。场景是与某个特定情况或目的相关的一组运行，例如测试套件。场景模型程序定义一个场景；它可以执行场景中的所有运行，但不执行其他运行。场景模型程序通常只有一小组运行；有时，只有一个。通常，模型程序只对实现的功能子集或切片进行建模。通常，模型程序在抽象层级上表示实现，其中许多细节被省略或简化。

## 5.2 案例研究：用户界面

我们将第一个模型程序做得非常简单，以便能详细解释编写过程，并说明每个步骤的原因。在后面的示例中，我们会加快节奏。

对于我们的第一个模型程序，我们对基于 Web 的新闻阅读器的用户界面进行建模，用户可以选择一个“组”（关于特定主题的新闻），然后可以阅读和发布关于该组中主题的消息。

当用户首次选择一个组时，他们会看到一条消息摘要列表，每条都带有指示主题的标题行（图 5.1）。单击“仅查看标题”链接，他们可以选择一个仅显示主题列表的备用页面（这样更多主题可以显示在屏幕上，图 5.2）。首次查看时，主题按该主题最新消息的日期排序。用户可以单击按日期排序的链接

comp.software.testing
关于测试计算机系统的所有方面

| 主题 | 日期 |
| --- | --- |
| 性能测试聊天应用程序 | 下午 2:18 |
| DSN-2006 征稿 | 下午 1:51 |
| 在没有需求的情况下进行测试 ???? | 下午 1:16 |
| 软件测试 | 8 月 7 日 |
| 使用捕获和回放进行 GUI 测试 | 8 月 7 日 |
| 如何在测试用例中跟踪已修复的错误？ | 8 月 6 日 |
| 如何在软件测试中报告错误？ | 8 月 6 日 |
| 需要性能测试方面的帮助 | 8 月 5 日 |
| 有人能给我解释一下吗 | 8 月 5 日 |
| QA 播客 | 8 月 4 日 |
| 测试方法 | 8 月 3 日 |
| 如果查询哪些类型的错误会发生 | 8 月 2 日 |
| 自动化测试脚本 | 8 月 2 日 |

图 5.2. TitlesOnly 模式下的新闻阅读器主题页面。

comp.software.testing 中的主题
在没有需求的情况下进行测试 ????

**Benny Profane 7 月 28 日 下午 2:19**

有人是否有过类似经历，就像我的一些测试人员在政府工作中遇到的那样？

情况是这样的。他们被要求测试这个和那个软件产品，但没有给出测试政策或需求。

这些可怜的人应该测试什么？他们认为重要的是什么？

我采取的方法是这样的：

一些技术负责人和架构师在履行职责方面有所疏忽，未能为他们要求的任务提供适当的需求规格、政策和其他指导

图 5.3. 新闻阅读器消息页面。

改为按该顺序对主题进行排序的第一条消息。从这些页面中的任何一个，用户可以单击主题标题以查看该主题的消息列表（图 5.3；此图仅显示第一条消息，当用户向下滚动时，其他消息会出现）。从消息列表中，用户可以单击组名称链接返回主题列表。当他们这样做时，主题列表与上次看到时相同；之前关于消息摘要和排序顺序的任何选择仍然有效。

## 5.3 初步分析

编写模型程序总是从初步分析开始，在此过程中我们决定模型的目的，选择要在模型中包含的功能，选择抽象级别，识别操作，编写一些示例跟踪，并识别状态变量。

在初步分析期间，我们研究实现。根据可用的内容，我们可能会研究实现的需求和设计文档，或检查其 API 或代码。在本示例中，我们只是观察其行为。

### 5.3.1 确定目的

建模是一项目标导向的活动；每个模型程序都有一个目的。我们编写模型程序是为了回答关于实现的一些问题（通过测试或分析）。在我们能够看到如何编写模型程序之前，必须先制定这些问题。

在本示例中，我们的问题源于这样一个观察：新闻阅读器呈现几种可以以各种样式格式化的页面，以及几种选择页面和样式的选项。我们的问题是：当显示特定页面和样式时，有哪些选项可用？当用户选择特定选项时，会出现哪个页面和样式？

我们的问题指导测试和分析。要创建测试套件，我们这样表述问题：每个特定页面和样式是否都提供了预期的选项？选择每个特定选项时，预期的页面和样式是否会出现？要执行活性分析，我们问：每个选项是否都可用（在某个页面上）？是否可以通过选择某个选项序列来使每个页面和样式出现？是否存在任何死锁（没有选项的页面）或活锁（无法从中到达其他页面的页面）？要执行安全性分析，我们问：每个页面上可用的选项是否应该是那些选项？是否可以请求某些不合理的页面和样式组合？

### 5.3.2 选择功能

我们通常不会用单个模型程序来对大型系统进行建模。相反，我们选择一组相关的功能，这些功能构成一个自包含的功能包。大型实现可以由几个小型模型程序覆盖，它们代表不同的功能子集。选择一个合理的工作分配的功能子集。例如，测试人员会选择一组由典型测试套件覆盖的功能。所选的功能子集有时被称为切片（实现完整功能集的一个切片）。

在本示例中，我们选择了一个非常小的新闻阅读器功能子集：第 5.2 节中描述的屏幕、样式和选项。这是一个模型程序中异常小的功能集合，我们选择它是为了使本示例简短。

### 5.3.3 选择抽象级别

即使我们将自己限制在功能子集内，我们也不会考虑该子集中的每一个实现细节。我们必须决定哪些细节要包含在模型程序中；其他细节可以省略或大大简化。这称为抽象；我们选择包含哪些细节定义了抽象级别。较低级别显示更多细节，并导致更大、更复杂的模型程序。较高级别显示较少细节，并导致更小、更简单的模型程序。在较高抽象级别工作更容易，因为需要处理的信息更少。你应该始终在实现目的的最高抽象级别编写模型程序（即能够回答你所制定的问题的级别）。建模技能的很大一部分在于理解可以省略什么，以便达到正确的抽象级别。

我们使用三种抽象。数据抽象处理变量。较高级别的数据抽象使用更少的变量、这些变量的更少值以及更简单的数据类型。数据抽象是我们使模型有限化的主要技术：我们用一个（通常较小的）有限集合替换潜在的“无限”值集合。行为抽象处理语句和方法。较高级别的行为抽象使用更少的语句或方法，其中模型程序中的每个语句或方法代表实现中的更多行为。环境抽象处理控制结构。较高级别的环境抽象移除控制结构，将其留给工具或环境在运行时选择执行哪些方法。换句话说，环境抽象用非确定性替换控制结构。

在本示例中，我们选择了一个高级别的数据抽象，其中变量仅表示显示的页面类型及其样式。我们不表示页面内容（主题和消息）。我们选择了一个高级别的行为抽象，其中模型程序中的每个操作代表大量的实现行为。每个操作既代表导致新页面（或不同页面样式）出现的选项的选择，也代表该页面的出现。

在每个模型程序中，我们都使用相同的高级别环境抽象。没有 main 方法，也没有任何其他确定操作发生顺序（调用方法）的控制结构。相反，模型程序具有启用



条件，这些条件允许由执行模型程序的工具或模型程序运行的环境在运行时选择方法调用的顺序。

### 5.3.4 Select the actions

通常先选择操作往往更容易，因为我们可以通过简单地观察行为来识别它们。请记住，我们选择了高级别的行为抽象，其中每个操作都是选择一个会导致新屏幕出现的选项。我们选择这些操作：

SelectMessages 和 SelectTopics 操作选择那些页面；这些操作分别在用户单击主题标题或组名称时发生。ShowTitles 和 ShowText 显示主题页面上显示的详细信息。SortByFirst 和 SortByMostRecent 在仅显示标题时选择主题页面的排序顺序。

操作的名称称为操作符号。模型程序使用的所有操作符号的集合称为其操作词汇表或简称词汇表。

### 5.3.5 Write sample traces

既然我们已经识别了操作，就可以描述行为了。根据我们对系统应如何行为的观察和理解，我们写下一些系统可以执行且模型程序也必须能够执行的跟踪。每个跟踪只是我们识别的词汇表中（部分）操作的序列。以下是一个示例跟踪：

```
ShowTitles(); SortByFirst(); SortByMostRecent(); ShowText();
```

并非所有序列都是允许的，因为并非所有操作在每个状态中都可用或启用。写下一些模型程序不应该能够执行的跟踪也很有用。例如：

```
ShowTitles(); SortByFirst(); SortByFirst(); ShowText();
```

系统无法执行此跟踪，因为有两个连续的 SortByFirst 操作。在第一个之后，此操作不再启用。

在继续初步分析然后编码模型程序时，参考这些示例跟踪很有帮助。在此阶段，制作一个总结许多跟踪的表格或图表也很有帮助，如第 6 章所示。

### 5.3.6 Select the state variables

现在我们可以选择状态变量了。这有点更困难，因为我们不能简单地观察它们。我们必须从行为中推断它们；特别是，从我们写下的示例跟踪中推断。（在此示例中，我们无法访问任何源代码或文档。）

模型程序中的状态变量仅服务于三个目的：首先，通过选择每个状态中启用的操作来确定哪些运行是可能的；其次，通过存储操作的参数和返回值来确定运行期间出现的数据；第三，通过描述安全状态和接受状态来支持安全性和活性分析。

我们选择这些状态变量：`page` 变量指示显示哪种页面，`Topics` 或 `Messages`。`style` 变量指示主题页面上条目的外观。`WithText` 或 `TitlesOnly`。`sort` 变量指示仅显示标题时主题页面的排序顺序：`ByFirst` 或 `ByMostRecent`。

决定操作排序的存储信息称为 `control state`；其他存储信息是 `data state`。我们所有的状态变量都存储 `control state`。在此示例中，我们选择了高级别的数据抽象，忽略页面内容（标题和消息）。我们的操作没有参数或返回值。因此，此模型程序没有数据状态，除了控制状态中已存储的内容之外。

通过将状态变量限制为控制状态，我们确保模型程序是有限的。事实上，它相当小。程序的 `state space` 是它可以到达的所有状态的集合。这里我们只有三个状态变量，每个只有两个值，因此该程序的状态空间中最多可以有 2 x 2 x 2 或八个状态。实现的状态空间是“无限”的，因为它包括主题和消息，这些包括字符串，一种具有“无限”数量值的数据类型。我们对状态变量的选择有限化了模型程序。这是数据抽象的一个示例。

## 5.4 Coding the model program

既然我们已经选择了操作和状态变量，就可以编码模型程序了（图 5.4 和 5.5）。建模库和工具支持以几种特定样式编码的程序。为了与工具配合使用，模型程序必须以其中一种样式编码。在本章中，我们介绍本书中大多数示例所使用的样式。以这种样式编写模型程序的完整参考出现在附录 A 中。其他样式在第 7 章第 7.3.2 节中介绍。

```
using NModel;
using NModel.Attributes;
using NModel.Execution;

namespace NewsReader
{
    static class NewsReaderUI
    {
        // Types for each state variable
        enum Page { Topics, Messages };
        enum Style { WithText, TitlesOnly };
        enum Sort { ByFirst, ByMostRecent };

        // State variables, initial state
        static Page page = Page.Topics;
        static Style style = Style.WithText;
        static Sort sort = Sort.ByMostRecent;

        // Actions: enabling condition, then action method
        static bool SelectMessagesEnabled()
        {
            return (page == Page.Topics);
        }

        [Action]
        static void SelectMessages()
        {
            page = Page.Messages;
        }

        static bool SelectTopicsEnabled()
        {
            return (page == Page.Messages);
        }

        [Action]
        static void SelectTopics()
        {
            page = Page.Topics;
        }

        // to be continued ...
    }
}
```

图 5.4. 基于 Web 的新闻阅读器：模型程序（第 1 部分）。

```
static bool ShowTitlesEnabled()
{
    return (page == Page.Topics && style == Style.WithText);
}

[Action]
static void ShowTitles()
{
    style = Style.TitlesOnly;
}

static bool ShowTextEnabled()
{
    return (page == Page.Topics && style == Style.TitlesOnly);
}

[Action]
static void ShowText()
{
    style = Style.WithText;
}

static bool SortByFirstEnabled()
{
    return (page == Page.Topics && style == Style.TitlesOnly
        && sort == Sort.ByMostRecent);
}

[Action]
static void SortByFirst()
{
    sort = Sort.ByFirst;
}

static bool SortByMostRecentEnabled()
{
    return (page == Page.Topics && style == Style.TitlesOnly
        && sort == Sort.ByFirst);
}

[Action]
static void SortByMostRecent()
{
    sort = Sort.ByMostRecent;
}
}
}
```

图 5.5. 基于 Web 的新闻阅读器：模型程序（第 2 部分）。

### 5.4.1 Program structure

模型程序必须包含 `using` 语句以使用建模库 `NModel.dll` 的命名空间。典型的模型程序使用 `NModel`、`NModel.Attributes` 和 `NModel.Execution` 命名空间。所有这些都由库 `NModel.dll` 提供。模型程序被编译为库，例如，通过类似这样的命令（其中 `DEVPATH` 是存储包含库的目录路径的环境变量，例如 `C:\Program Files\NModel\bin`）：

```
csc /t:library /r:"%DEVPATH%\NModel.dll" NewsReaderUI.cs
```

我们为每个模型程序在其自己的命名空间中编码。模型程序由其命名空间中声明的类型定义的操作和变量组成。命名空间名称是模型程序名称：本示例中的 `NewsReader`。模型程序可以包含多个类（或其他类型）；这个简单的示例只有一个类。

`NewsReader` 声明一些变量来存储状态，一些方法来实现操作，以及一些方法来测试每个操作何时启用。这就是模型程序的全部内容。模型程序没有 main 方法或任何其他用于调用操作的控制结构。

我们建议不带访问修饰符地编码模型程序，因此大多数类型和成员都具有默认的私有访问权限。工具可以访问私有类型和成员（使用我们将在第 6 章中描述的机制）。

### 5.4.2 State variables

模型程序的状态变量是在模型程序命名空间中声明的静态字段和实例字段。包括公共和非公共字段。包括从基类（模型命名空间之外）继承的字段。

在我们的示例中，只有三个状态变量。每个只有少数几个值，因此我们为每个声明一个枚举类型。

```
enum Page { Topics, Messages };
enum Style { WithText, TitlesOnly };
enum Sort { ByFirst, ByMostRecent };
```

在我们的示例中，所有状态变量都是静态变量。我们声明所有三个，并在声明中分配初始状态。

```
static Page page = Page.Topics;
static Style style = Style.WithText;
static Sort sort = Sort.ByMostRecent;
```





模型程序中的参数和局部变量不是状态变量（本示例中没有状态变量）。

有时出于调试或其他目的，从状态中排除一个字段很有用。可以使用 `[ExcludeFromState]` 特性来注释不应成为状态一部分的字段。从状态变量集合中排除的字段不得对模型的行为产生任何影响。

## 5.4.3 动作方法

模型程序的动作是带有 `[Action]` 特性的方法。我们将这些方法称为 *动作方法*。

每个动作方法都必须表达该动作如何更改状态（或保持不变）。通常，动作方法的主体通过分配一个或多个状态变量，从当前状态计算下一个状态。这些分配有时称为 *更新*，动作方法有时也称为 *更新规则*。

以下是本示例中的 `ShowTitles` 动作方法。它通过将 `style` 状态变量设置为 `TitlesOnly`，使得标题仅在 `Topics` 页面上显示。

```
[Action]
static void ShowTitles()
{
    style = Style.TitlesOnly;
}
```

此外，动作方法可以消耗输入或生成输出。动作方法返回一个值通常很有用，但这不是必需的。动作方法可以有参数。（在本示例中，没有任何动作方法执行输入或输出、返回值或具有参数。）

动作方法可以是静态方法或实例方法（第 15 章）。（在本示例中，它们都是静态的。）

动作方法不能重载；每个动作方法必须具有不同的名称。

动作方法必须全部位于 *顶层*：模型程序仅定义它们；它不能调用它们。

模型程序还可以包含不表示动作的 *辅助方法*。模型程序中的任何代码都可以调用辅助方法。（本示例中没有辅助方法。）

## 5.4.4 启用条件

除了动作方法外，模型程序还有用于检查每个动作方法何时被 *启用*（允许被调用）的方法。这些方法称为 *启用条件、前置条件或守护条件*。启用条件是模型程序的控制结构。编写启用条件是控制模型程序执行时可能发生的动作序列的唯一方法。在编写启用条件时，参考初步分析期间编写的示例跟踪会很有帮助。

启用条件是一个返回 `bool` 值的布尔方法（布尔方法有时称为 `predicate`）。动作方法的启用条件与动作方法同名，并添加后缀 `Enabled`。没有启用条件的动作方法始终处于启用状态（就好像它有一个始终返回 `true` 的启用条件）。

启用条件描述了一组状态：即它返回 `true` 的所有状态。在本示例中，之前描述的 `ShowTitles` 动作方法的启用条件是 `ShowTitlesEnabled`。它表示，在页面为 `Topics` 页面且 `style` 为 `WithText` 的所有状态中，`ShowTitles` 均处于启用状态。在此模型程序中，存在两个这样的状态，其中第三个状态变量 `sort` 采用其两个可能值中的每一个。

```
static bool ShowTitlesEnabled()
{
    return (page == Page.Topics && style == Style.WithText);
}
```

启用条件可以有参数，这些参数对应于其动作方法的参数。两个方法中的参数按顺序匹配，因此每个方法中的第一个参数必须具有相同的类型（等等），并且它们始终使用相同的参数调用（工具确保这一点）。启用条件的参数可以少于其动作方法的参数。启用条件可以使用其参数以及状态变量来计算其返回值。

动作方法可以通过重载拥有多个启用条件（它们名称相同但参数不同）。所有启用条件都必须为 true 才能启用该动作。静态启用条件方法可用于基于实例的动作方法（第 15 章）。

启用条件必须是一个 `pure` 方法：它只能返回 `true` 或 `false`；不得具有任何更新状态变量或参数的 `side effects`。启用条件可以包含对辅助方法的调用，前提是这些方法也是纯函数的。

你可以编写多个动作方法的启用条件，使得在某些状态中多个动作处于启用状态。例如，在我们的初始状态中，`SelectMessages` 和 `ShowTitles` 都处于启用状态。这很典型。我们的模型程序表现出 `nondeterminism`：无法从模型程序本身预测将调用哪个启用的动作。执行模型程序的工具可以在运行时选择任何启用的动作。表现出

```
[Test]
[Category("*AllowedRun*")]
public void AllowedRun()
{
    Assert.IsTrue(NewsReaderUI.ShowTitlesEnabled());
    NewsReaderUI.ShowTitles();
    Assert.IsTrue(NewsReaderUI.SortByFirstEnabled());
    NewsReaderUI.SortByFirst();

    Assert.IsTrue(NewsReaderUI.SortByMostRecentEnabled());
    NewsReaderUI.SortByMostRecent();
    Assert.IsTrue(NewsReaderUI.ShowTextEnabled());
    NewsReaderUI.ShowText();
}
```

图 5.6. 作为 NUnit 测试编码的新闻阅读器模型程序的仿真运行。

nondeterminism 可以执行许多不同的运行，其中动作以不同的顺序发生。这就是我们所说的环境抽象。

在任何启用条件为 false 的状态中调用动作方法是错误的。不同的工具以不同方式处理（或防止）此错误。在仿真期间（第 5.5 节），启用条件充当运行时检查：如果即将在启用条件为 false 时调用动作方法，工具会报告失败。在探索期间（第 6 章），启用条件为 false 的动作方法根本不会被选中执行。

## 5.5 仿真

既然有了模型程序，我们就可以开始一些基于模型的分析。我们从仿真开始：运行模型程序并看看会发生什么（我们应该对应该发生的事情有一些预期）。模型程序的每次运行都模拟实现的一次运行。使用模型程序进行仿真有时称为动画。

可以通过编写调用其方法的应用程序或测试夹具来执行模型程序，而无需使用任何工具。（我们不推荐这样做，使用 mprv (模型程序查看器) 工具方便得多，但这里我们展示如何做到这一点，以证明模型程序只是一个程序。）图 5.6 显示了一个执行仿真运行的 NUnit 测试方法。为了使其工作，我们必须生成一个模型程序版本，将其方法声明为 public，这与图 5.4 和 5.5 不同，也违背了我们通常建议使用默认 private 访问权限的做法。此版本还会打印每个动作方法的进度消息。在调用每个动作方法之前，测试方法会调用 NUnit 的 `IsTrue` 断言来检查启用条件。这些检查确保，只有当运行执行的动作序列是模型程序允许的时，运行才会成功。如果它试图执行被禁止的序列，则会失败。

图 5.6 中显示的测试方法编程了模型程序应该能够执行的运行。它编码了以下动作序列：

```
ShowTitles(); SortByFirst(); SortByMostRecent(); ShowText();
```

此运行成功。它生成以下输出：

```
Included categories: AllowedRun
.Topics, WithText, ByMostRecent: ShowTitles
Topics, TitlesOnly, ByMostRecent: SortByFirst
Topics, TitlesOnly, ByFirst: SortByMostRecent
Topics, TitlesOnly, ByMostRecent: ShowText
```

```
Tests run: 1, Failures: 0, Not run: 0, Time: 0.080 seconds
```

我们还编码了模型程序 *不* 应该能够执行的运行：

```
ShowTitles(); SortByFirst(); SortByFirst(); ShowText();
```

模型程序不应该能够执行此运行，因为有两个连续的 SortByFirst 动作。其中第二个未启用（在实现中，此选项在此状态下不可用）。运行失败，确认模型程序无法执行此运行：

```
Included categories: ForbiddenRun
.Topics, WithText, ByMostRecent: ShowTitles
Topics, TitlesOnly, ByMostRecent: SortByFirst
F
```

```
Tests run: 1, Failures: 1, Not run: 0, Time: 0.080 seconds
```

### 失败：
+   1) NewsReader.Tests.ForbiddenRun :
+   at NewsReader.Tests.ForbiddenRun()

此测试失败并不表示模型程序不正确。我们在这里并不是在测试模型程序；我们正在执行模型程序以模拟实现。我们只使用测试工具，因为编写两个测试比编写两个应用程序更方便。这里的失败表明



该方法中编码的动作序列不被模型程序允许。这意味着实现无法执行此序列。仿真是最受限且最费力的基于模型的分析技术，因为它一次只考虑一个运行。要进行更彻底的分析——例如检测第3章讨论的设计错误——我们需要考虑许多不同的运行。为此，我们使用一种称为 _探索_ 的更强大的分析技术，我们将在第6章中讨论。

我们建议在开发模型程序的同时对其进行仿真和探索，以便经常检查其行为是否符合您的意图。无需先完成模型程序；只要编写了几个动作，就可以开始分析。`mprv` 工具使此变得容易，如我们在第6章中将看到的那样。但首先，我们将介绍第1部分中两个实现的模型程序。

## 5.6 案例研究：客户端/服务器

在本节中，我们对第2章讨论的客户端/服务器系统进行建模。在此示例中，我们可以使用可用的实现来帮助进行初步分析和编码。

此示例展示了单个模型程序如何表示一个分布式系统，其中程序在通过网络连接的两台计算机上运行。

### 5.6.1 初步分析

编写模型程序的第一项活动始终是初步分析。回顾在初步分析中，我们决定模型的目的，选择要包含的功能，并通过识别要在模型中表示的动作和状态变量来选择抽象级别。

#### 目的

此模型的目的是自动生成和检查测试运行，以检测类似于第2章第2.9节和第2.10节中描述的缺陷。

我们将在与第2章第2.8节中描述的单元测试执行配置相似的配置中执行这些测试：一个沙箱，其中客户端和服务器均由测试运行器控制，并且都在单个线程中执行，以符合其协议（第2章，图2.2）的顺序交错其方法调用。

我们希望一个契约模型能够生成客户端和服务器在沙箱中可以成功执行的所有运行。所谓“运行”，是指客户端和服务器创建套接字、可能交换一些消息，然后关闭其套接字的会话。所谓“成功执行”，是指每个方法调用都返回，且未抛出任何异常。因此，某些方法调用序列是被禁止的。如果客户端在服务器监听其套接字之前尝试连接，客户端将抛出异常。如果一方在另一方发送之前尝试接收，接收方法将阻塞且永不返回。模型程序不得生成此类运行。

实现可以执行的运行取决于其配置。如果客户端和服务器在单独的线程中运行，那么一方可能在另一方发送之前调用其接收方法。需要一个不同的模型程序来建模该配置。选择配置可能是初步分析中的重要步骤。

本示例的挑战在于编写一个模型程序，它生成我们想要的所有运行但不生成任何被禁止的运行，并且生成足够多不同的温度以暴露缺陷，同时保持模型有限。

#### 功能

我们将建模实现客户端和服务器类的所有功能（第2章，第2.4节）。通常，模型程序只表示实现的一些功能。但对于本示例，我们选择了一个非常小的实现，因此我们可以展示完整的实现并编写完整的模型程序。

#### 动作

我们计划生成调用实现方法的测试运行，因此模型中必须为实现中的每个公共方法都有一个动作。客户端和服务器动作是不同的；客户端的发送与服务器的发送是不同的动作，因此我们有 ClientSend 和 ServerSend 等动作。

#### 轨迹

我们编写一些示例轨迹，以确保我们选择的动作可以表达我们希望建模的行为。第2章中有许多示例。例如，第2.8节中讨论的运行（在图2.10的测试方法中编码）由以下轨迹表示：

```
ServerSocket();
ServerBind();
ServerListen();
ClientSocket();
ClientConnect();
ServerAccept();
ClientSend();
ServerReceive();
ServerSend(212.0);
ClientReceive(); // should return 212.0
ClientClose();
ServerCloseConnection();
ServerClose();
```

在此处，实现中的 server.Socket 由模型程序中的 ServerSocket 建模，依此类推。实现中 Bind、Connect 和客户端 Send 的参数在模型程序中不需要。我们使用注释来指示此轨迹中 ClientReceive 的预期返回值。我们将在第8章第8.2节中解释 NModel 框架如何处理返回值。

#### 状态变量

在实现中，有客户端和服务器的类，特定的客户端和服务器是实例。任何带有实例的程序都可能是“无限”的，因为它可以创建无限数量的实例。我们必须使我们的模型程序有限。在我们的测试中，我们只会有一个客户端和一个服务器，因此不需要实例。在我们的模型程序中，状态变量是建模仅一个客户端和一个服务器所需的静态变量。这是数据抽象的一个示例。所有变量都是静态的模型程序可以建模带有实例的实现，并可以与该实现一起在测试装置中连接（第8章）。

回顾状态变量可以存储确定动作序列的控制状态。在本示例中，该序列有两种约束。套接字必须按照第2章图2.2中显示的协议进行创建、连接和关闭。并且，发送和接收动作必须交替进行，始终以发送动作开始。因此，我们有三个用于控制状态的状态变量。两个跟踪每个方在协议中的步骤：clientSocket 和 serverSocket。第三个同步发送和接收动作：phase。这三个变量与实现中的任何变量都不密切对应。在实现中，方法调用的顺序是在调用它们的应用程序中编码的。

回顾状态变量可以存储动作的参数和返回值的数据状态。在本示例中，数据状态是最近获取的温度。我们将数据状态存储在单个状态变量中。结果发现，使用客户端的接收缓冲区 clientBuffer 最为方便。

温度是一个数字。所有数值类型都是“无限”的：不是数学上的无限，而是太大以至于无法存储每个值。任何使用数字的程序都可能是“无限”的（即，它具有“无限”状态空间）。为了使我们的模型有限，我们必须将其限制为有限的温度集合；越小越好。我们决定只使用两个。我们怀疑实现中可能存在对位数敏感的缺陷，因此我们选择 99.9 和 100.0。这些特定值并不重要；我们假设任何其他具有相同位数的数字都会表现相同。将温度限制为仅两个值是数据抽象的一个示例。

将温度限制为两个值有几种方法。我们可以用枚举类型替换数值类型。我们甚至可以用两个无参数方法替换单个 ServerSend 方法（其中温度是参数），每个方法都编码了一个特定温度。如果模型和实现中的方法和参数相似，测试会更方便，因此我们保留带有数值参数的单个方法，但使用 Domain 属性限制参数值的数量，我们将在下一节中描述该属性。

我们选择的动作和状态变量决定了此模型程序的抽象级别。许多实现细节被省略。我们不需要任何实际的网络机制（IP地址、端口号、套接字等），因为我们在单个模型程序中建模客户端、服务器和网络。其他简化成为可能，因为模型程序可以使用实现中单独的客户端和服务器程序无法使用的全局信息。这将在下一节中变得清晰。

### 5.6.2 代码

客户端/服务器模型程序出现在图5.7–5.11中。将其与第2章图2.3–2.5中的实现代码进行比较。通常，模型程序比实现代码短得多。这里不是这种情况，因为实现非常简单（它实际上只是围绕 .NET 套接字类中的一些方法的包装器）。模型中的大部分代码是启用条件，它们描述了任何使用实现的应用程序中必须存在的控制结构（例如 Monitor 和 Logger，第2章第2.5节）。此模型程序的结构，如同所有模型程序一样，与第一个相似（第5.4节，图5.4和5.5）。以下段落解释了一些可能不明显的特性。

与实现不同，这里的客户端和服务器不是实例。客户端和服务器的状态都是一个静态类中的静态变量，两者的动作都是该类中的静态方法。因此，我们使用 C# 静态类。编译器检查静态类中的所有变量和方法都声明为 static。

客户端和服务器的动作有不同的方法，名称也不同。这里的 ClientSocket 和 ServerSocket 动作方法建模了实现中客户端和服务器类的套接字方法，依此类推。模型（在模型命名空间中）中的所有动作方法必须具有不同的名称。模型中可以有多个类，但即便如此



```csharp
using NModel;
using NModel.Attributes;
using NModel.Execution;

namespace ClientServer
{
    public enum Socket { None, Created, Bound, Listening, Connecting,
                         Connected, Disconnected, Closed }

    public enum Phase { Send, ServerReceive, ClientReceive }

    public static class ClientServer
    {
        const double EmptyBuffer = double.MaxValue;
        const double Temp2 = 99.9; // Temperature, 2 digits
        const double Temp3 = 100.0; // Temperature, 3 digits

        // Control state
        public static Socket serverSocket = Socket.None;
        public static Socket clientSocket = Socket.None;
        public static Phase phase = Phase.Send;

        // Data state
        public static double clientBuffer = EmptyBuffer;

        // Server enabling conditions and actions
        public static bool ServerSocketEnabled()
        {
            return (serverSocket == Socket.None);
        }

        [Action]
        public static void ServerSocket()
        {
            serverSocket = Socket.Created;
        }

        public static bool ServerBindEnabled()
        {
            return (serverSocket == Socket.Created);
        }

        [Action]
        public static void ServerBind()
        {
            serverSocket = Socket.Bound;
        }
    }
}
```

图 5.7. 远程仪器客户端/服务器：模型程序（第 1 部分）。

```csharp
// ... continued

public static bool ServerListenEnabled()
{
    return (serverSocket == Socket.Bound);
}

[Action]
public static void ServerListen()
{
    serverSocket = Socket.Listening;
}

public static bool ServerAcceptEnabled()
{
    return (serverSocket == Socket.Listening
        && clientSocket == Socket.Connecting);
}

[Action]
public static void ServerAccept()
{
    serverSocket = Socket.Connected; clientSocket = Socket.Connected;
}

public static bool ServerReceiveEnabled()
{
    return (serverSocket == Socket.Connected
        && phase == Phase.ServerReceive);
}

// No parameter needed here, client always sends same thing
[Action]
public static void ServerReceive()
{
    phase = Phase.Send;
}

// continued ...
```

图 5.8. 远程仪器客户端/服务器：模型程序（第 2 部分）。

```csharp
// ... continued
public static bool ServerSendEnabled()
{
    return (serverSocket == Socket.Connected
        && phase == Phase.Send);
}

// Parameter here, server can send different temperatures
[Action]
public static void ServerSend([Domain("Temperatures")] double datum)
{
    clientBuffer = datum;
    phase = Phase.ClientReceive;
}

// Domain for ServerSend parameter t
static Set<double> Temperatures()
{
    return new Set<double>(Temp2, Temp3);
}

public static bool ServerCloseConnectionEnabled()
{
    return (serverSocket == Socket.Connected);
}

[Action]
public static void ServerCloseConnection()
{
    serverSocket = Socket.Disconnected;
}

public static bool ServerCloseEnabled()
{
    return (serverSocket != Socket.None
        && serverSocket != Socket.Connected
        && serverSocket != Socket.Closed);
}

[Action]
public static void ServerClose()
{
    serverSocket = Socket.Closed;
}

// continued ...
```

```csharp
// ... continued

// Client enabling conditions and actions

public static bool ClientSocketEnabled()
{
    return (clientSocket == Socket.None);
}

[Action]
public static void ClientSocket()
{
    clientSocket = Socket.Created;
}

public static bool ClientConnectEnabled()
{
    return (clientSocket == Socket.Created
        && serverSocket == Socket.Listening);
}

[Action]
public static void ClientConnect()
{
    clientSocket = Socket.Connecting;
}

public static bool ClientSendEnabled()
{
    return (clientSocket == Socket.Connected
        && phase == Phase.Send);
}

// No parameter needed here, client always sends the same thing
[Action]
public static void ClientSend()
{
    phase = Phase.ServerReceive;
}

// continued ...
```

图 5.10. 远程仪器客户端/服务器：模型程序（第 4 部分）。

```csharp
// ... continued

public static bool ClientReceiveEnabled()
{
    return (clientSocket == Socket.Connected
        && phase == Phase.ClientReceive);
}

// Return value needed here, server sends different values
[Action]
public static double ClientReceive()
{
    double t = clientBuffer;
    clientBuffer = EmptyBuffer;
    phase = Phase.Send;
    return t;
}

public static bool ClientCloseEnabled()
{
    return (clientSocket == Socket.Created
        || clientSocket == Socket.Connected);
}

[Action] public static void ClientClose()
{
    clientSocket = Socket.Closed;
}

}
```

## 图 5.11. 远程仪器客户端/服务器：模型程序（第 5 部分）。

所有操作方法名称必须不同（不能使用类名来区分它们）。

Socket 类型枚举了两个控制状态变量 serverSocket 和 clientSocket 的值。它们表示第 2 章、图 2.2 中所示协议的步骤。Socket 类型提供了两个套接字所需的所有值，尽管每个套接字只使用其中一些。两个变量都初始化为 None，以表示未分配任何套接字，并且旨在在每次运行结束时达到 Closed。

Phase 类型枚举了控制状态变量 phase 的值。它们表示发送和接收操作的交替。初始化确保发送操作先发生。phase 变量由双方的发送和接收操作更新。在实现中这是不可能的，因为客户端和服务器执行独立的程序，没有共享数据。

可能的操作序列由启用条件决定，启用条件是测试控制状态变量值的布尔方法。有些启用条件测试双方的状态，这在实现中是不可能的。例如，ClientConnectEnable 和 ServerAcceptEnable 确保 ClientConnect 在 ServerListen 之后且在 ServerAccept 之前发生。它们防止会导致客户端实现崩溃（如果在服务器监听之前接受）或导致服务器实现阻塞（如果在客户端连接之前接受）的序列。

在大多数状态下，多个操作处于启用状态，因此有许多不同的运行可能。例如，在 phase == Phase.Send 的状态下，ClientSend 和 ServerSend 都处于启用状态，因此双方中的任何一方都可以发送第一条消息。

与实现不同，这里客户端的发送方法没有命令参数，服务器也没有接收缓冲区。在我们希望建模的运行中，这些项始终具有相同的值（τ 命令），因此它们不为状态添加任何信息。它们仅用于同步。在模型中，同步由 phase 变量实现。

与实现类似，这里服务器的发送方法有一个参数，一个表示服务器获取的温度的数字。在模型中，服务器的发送方法只是将此数字分配给客户端的接收缓冲区。这模拟了跨网络传输的效果。

在模型中，接收缓冲区是一个数字（C# double），而不是像实现中那样是字符串。为了模拟实现中此缓冲区为空的情况，我们将其设置为名为 EmptyBuffer 的特殊数值常量 double.MaxValue。

我们将接收缓冲区限制为仅两个温度值，即我们称之为 Temp2 和 Temp3 的常量。我们通过限制 ServerSend 方法可以分配给接收缓冲区的温度来实现这一点。我们通过使用 Domain 属性将该方法的 datum 参数限制为这两个值：

```csharp
public static void ServerSend([Domain("*Temperatures*")] double datum)
{
    ...
}
```

要分析模型或生成测试用例，每个操作方法的每个操作的参数必须来自称为域的有限集合。布尔类型或枚举类型的参数始终具有有限域。其他参数必须标记有 Domain 属性。属性的参数（此处为 "Temperatures"）是一个字符串，用于命名同一类中返回



the set of argument values for the parameter. When a tool executes the action method, it will choose one element from this set to assign to that parameter. A domain can also be a field or a property. The domain can depend on the state (it can return different sets of values in different states).

```
static Set<double> Temperatures()
{
    return new Set<double>(Temp1, Temp2);
}
```

Here the domain method always returns the same set. A domain method can return a set that is computed from the state. Set is a C# generic collection type that is provided by the modeling library (Chapter 10). Here <double> identifies the type of the elements of the set, which must match the type of the parameter in the action method.

In this example we code the domain method in the model. In Chapter 7 we show how to code the domain separately from the model (which makes it easier to use different domains with the same model).

Now that we have a model program, we must validate it. Since we intend to use it for testing, we must show that it behaves as the implementation is supposed to behave. We can do a few simulation runs as we did in Section 5.5, simulating the test run of Chapter 2, Section 2.8, for example. We will analyze this model program more thoroughly in Chapter 6 and use it to generate and check tests in Chapter 8. But first we present another model program.

## 5.7 案例研究：响应式程序

In this section we model the reactive system discussed in Chapter 3. This example shows how a single model program can represent a reactive program interacting with its environment.

### 5.7.1 Preliminary analysis

### Purpose

The purpose of this model program is to be the subject of a design analysis that can reveal the design errors that we discovered by testing in Chapter 3, Sections 3.4 and 3.5.

We also plan to use this model program for testing. After the design errors are corrected in the model program, we will be able to use the corrected model program to generate and check tests for the revised implementation (which still might have defects).

### Features

We will model all of the features of the implementation Controller class (Chapter 3, Section 3.1).

We must also model the controller's environment: the timer, sensor, and supervisor (Chapter 3, Figure 3.1). This is necessary in order to model events realistically. In our sandbox implementation, simulated events were generated by the user (through the Simulator class, Figures 3.5 and 3.6) or by the test fixture (Figure 3.7). In the model, we cannot use a .NET timer as we did in the simulator, because the time-out events must be scheduled by the tools.

### Actions

There is an action in the model program for every event handler in the implementation's Controller class: Reset, Poll, and so on. The enabling conditions for these actions are the same as the guards in the implementation: ResetEnabled, PollEnabled, and so on. There is no action in the model corresponding to the implementation's DispatchHandler method; its control structure is implicit in the enabling conditions.

There is also an action for each kind of event that the reactive program handles. In the implementation, there is a single method ReceiveEvent with a cevent parameter that indicates what kind of event occurred. Our several event actions correspond to different invocations of ReceiveEvent with different values for cevent. In the model, it turns out to be simpler to define a different action for each type of event, because each has a different enabling condition and makes different updates to the model state. In fact, there are more of these action methods than event types. For the Timeout event, we have the actions Timeout, TimeoutMsgLost, and TimeoutMsgLate. The additional code in our several event actions (compared to ReceiveEvent) is necessary because the model program must model the environment that generates events, in addition to the controller.

The model program alternates between executing an event action and a handler action. We have to define a no-doing handler NoHandler to model what happens when no handler is enabled in the implementation.

### Traces

We write some sample traces to show how behaviors discussed in Chapter 3 are expressed in the action vocabulary we chose. The run coded in the test method named Typical (section 3.3) is expressed by this trace:

```
Timeout();
    Reset();
    Message("99.99");
    CheckMessage();
```

```
Timeout ();
Poll ();
Message ("100.0*");
CheckMessage ();
Command ();
Calibrate ();
```

Compare this trace to the test method (Figure 3.7) and the test output (Section 3.3). The calls to ReceiveEvent in the test method are modeled by different actions for each kind of event: Timeout, Message, and Command (the Exit event is not modeled). The calls to DispatchHandler are modeled by the actions for each handler: Reset, Poll, and calibrate. The simulation in Section 3.4 that shows an unsafe run, labeled OutOfRangeMessageWhenIdle, is expressed by this trace:

```
Timeout ();
Reset ();
Message ("99.9*");
CheckMessage ();
Timeout ();
Poll ();
TimeoutMsgLate ();
ReportLostMessage ();
Message ("999.9*");
NoHandler ();
Command ();
Calibrate ();
```

In this trace, two different time-out actions appear: Timeout and TimeoutMsgLate. The NoHandler action here indicates that no handlers are enabled after the second message.

### State variables

In this example, the parts of the model program that model the Controller class are similar to implementation. The model program has these control state variables, which also occur in the implementation: cevent, the most recent event; waiter, the kind of event the controller is waiting for; and sensor, the inferred sensor status.

The model program has additional control state variables that are not in the implementation. TimeoutScheduled and MessageRequested model timer and the sensor to ensure that events are modeled realistically. They are tested by the enabling conditions for the event actions, and are updated by the event actions. Finally, the phase variable controls the alternation of events and handlers.

The model program has two data state variables, which also appear in the implementation: buffer and previous, the most recent temperature sample and the preceding temperature sample. These are numbers, so they could generate an “infinite” state space. To finitize our model, we limit both variables to just two values that represent temperatures that are within-range and out-of-range (by the criteria explained in Chapter 3, Section 3.6: the out-of-range value differs too much from the in-range value).

### 5.7.2 Code

The reactive system model program appears in Figures 5.12–5.18. Compare this to the implementation code in Chapter 3, Figures 3.2–3.4. The model program includes code that models the environment (timer, sensor, and supervisor), which does not correspond to any code in the implementation Controller class. The following paragraphs explain some features that might not be obvious.

Both data state variables represent numbers, but buffer is a string and previous is a double. The conversion is performed by the CheckMessage action method.

The particular values of the two temperature values InRange and outOfRange do not matter, but they must differ by more than tol in CheckMessage.

There are two kinds of action methods in the model program. The action methods that handle events appear first. They also appear in the implementation. The other action methods raise events. They do not appear in the implementation. The two kinds of actions alternate, using the phase control state variable. The events are enabled when phase == Phase.WaitForEvent and assign phase = Phase.HandleEvent. The handlers are enabled when phase == Phase.HandleEvent and assign phase = Phase.WaitForEvent.

There must be a dummy handler NoHandler to model what happens in the implementation when no handler is enabled. This handler’s enabling condition NoHandlerEnabled returns true in states where every other handler’s enabling condition returns false. The handler itself does nothing but assigns phase.

The two control state variables TimeoutScheduled and MessageRequested, which do not appear in the implementation, model the timer and the sensor. TimeoutScheduled is in the enabling condition for every time-out event and MessageRequested is in the enabling condition for the message event.

There is only one Timeout event in the implementation, but there are three time-out event action methods in the model. Timeout models a time-out that arrives when the controller is not waiting for a message; !MessageRequested appears in its enabling condition. TimeoutMsgLost, and TimeoutMsgLate model time-outs that arrive when a message is expected; MessageRequested appears in their enabling conditions. TimeoutMsgLost models what happens in the implementation when the message is lost; it assigns MessageRequested = false so the message will never be



```
using System; // Math for Abs in CheckMessage
using NModel;
using NModel.Attributes;
using NModel.Execution;

namespace Reactive
{
    static class Controller
    {
        // Types from implementation
        enum ControlEvent { Timeout, Message, Command, Exit }
        enum WaitFor { Timeout, Message }
        enum Sensor { OK, Error }

        // Types added for model
        enum Phase { WaitForEvent, HandleEvent }

        // Control state from implementation
        static ControlEvent cevent = ControlEvent.Timeout;
        static WaitFor waitfor = WaitFor.Timeout; // enable Reset
        static Sensor sensor = Sensor.Error; // enable Reset

        // Control state added for model

        // Alternate between waiting for events and handling events
        static Phase phase = Phase.WaitForEvent;

        // Model the timer and the sensor
        static bool TimeoutScheduled = true;
        static bool MessageRequested = false;

        // Data state from implementation
        static string buffer = OutOfRange;
        static double previous = Uninitialized;

        // Constants
        const string InRange = "99.9"; // for buffer
        const string OutOfRange = "999.9"; // for buffer
        const double Uninitialized = double.MaxValue; // for previous

        // continued ...
```

图 5.12. 响应式系统：模型程序（第 1 部分）。

```
```
// ... Reactive system model program, continued
```

```
// Actions and enabling conditions for Controller, from implementation
```

```
static bool ResetEnabled()
{
    return (cevent == ControlEvent.Timeout
        && waitfor == WaitFor.Timeout
        && sensor == Sensor.Error
        && phase == Phase.HandleEvent);
}
```

[动作]

```
static void Reset()
{
    ResetSensor(); // send reset command to sensor
    StartTimer(); // wait for message from sensor
    waitfor = WaitFor.Message;
    phase = Phase.WaitForEvent;
}
```

```
static bool PollEnabled()
{
    return (cevent == ControlEvent.Timeout
        && waitfor == WaitFor.Timeout
        && sensor == Sensor.OK
        && phase == Phase.HandleEvent);
}
```

[动作]

```
static void Poll()
{
    PollSensor(); // send poll command to sensor
    StartTimer(); // wait for message from sensor
    waitfor = WaitFor.Message;
    phase = Phase.WaitForEvent;
}
```

```
// continued ...
```

图 5.13. 响应式系统：模型程序（第 2 部分）。

```
```
// ... Reactive system model program, continued

static bool CalibrateEnabled()
{
    return (cevent == ControlEvent.Command
        && waitfor == WaitFor.Timeout
        && sensor == Sensor.OK
        && phase == Phase.HandleEvent);
}

[Action]
static void Calibrate()
{
    double data = double.Parse(buffer);
    phase = Phase.WaitForEvent;
}

static bool CheckMessageEnabled()
{
    return (cevent == ControlEvent.Message
        && waitfor == WaitFor.Message
        && phase == Phase.HandleEvent);
}

[Action]
static void CheckMessage()
{
    double tol = 5.0;
    try {
        double data = double.Parse(buffer);
        if (previous == double.MaxValue) previous = data; // initialize
        if (Math.Abs(data - previous) < tol) {
            previous = data;
            sensor = Sensor.OK;
        }
        else sensor = Sensor.Error; // retain old previous
    }
    catch {
        sensor = Sensor.Error;
    }
    CancelTimer(); // cancel messageTimeout
    StartTimer(); // wait for next time to poll
    waitfor = WaitFor.Timeout;
    phase = Phase.WaitForEvent;
}

// continued ...
```

图 5.14. 响应式系统：模型程序（第 3 部分）。

```
```
// ... Reactive system model program, continued

static bool ReportLostMessageEnabled()
{
    return (cevent == ControlEvent.Timeout
        && waitfor == WaitFor.Message
        && sensor == Sensor.OK
        && phase == Phase.HandleEvent);
}

[Action]
static void ReportLostMessage()
{
    StartTimer(); // wait for next time to poll
    waitfor = WaitFor.Timeout;
    phase = Phase.WaitForEvent;
}

// NoHandler is enabled when no other handler is enabled
static bool NoHandlerEnabled()
{
    return (phase == Phase.HandleEvent
        && !ResetEnabled()
        && !PollEnabled()
        && !CalibrateEnabled()
        && !CheckMessageEnabled()
        && !ReportLostMessageEnabled());
}

[Action]
static void NoHandler()
{
    phase = Phase.WaitForEvent;
}

// continued ...
```

图 5.15. 响应式系统：模型程序（第 4 部分）。

```
```
// ... Reactive system model program, continued

// Actions and enabling conditions for environment, added for model

static bool TimeoutEnabled()
{
    return (!MessageRequested
        && TimeoutScheduled
        && phase == Phase.WaitForEvent);
}

[Action]
static void Timeout()
{
    cevent = ControlEvent.Timeout;
    TimeoutScheduled = false;
    phase = Phase.HandleEvent;
}

static bool TimeoutMsgLostEnabled()
{
    return (MessageRequested
        && TimeoutScheduled
        && phase == Phase.WaitForEvent);
}

[Action]
static void TimeoutMsgLost()
{
    cevent = ControlEvent.Timeout;
    TimeoutScheduled = false;
    phase = Phase.HandleEvent;
    MessageRequested = false;
}

// continued ...
```

图 5.16. 响应式系统：模型程序（第 5 部分）。

```
```
// ... Reactive system model program, continued

static bool TimeoutMsgLateEnabled()
{
    return (MessageRequested
        && TimeoutScheduled
        && phase == Phase.WaitForEvent);
}

[Action]
static void TimeoutMsgLate()
{
    cevent = ControlEvent.Timeout;
    TimeoutScheduled = false;
    phase = Phase.HandleEvent;
    // MessageRequested remains true, message will arrive later
}

static bool MessageEnabled()
{
    return (MessageRequested
        && phase == Phase.WaitForEvent);
}

// This action has a parameter, must have Domain
[Action]
static void Message([Domain("Messages")] string message)
{
    cevent = ControlEvent.Message;
    buffer = message;
    MessageRequested = false;
    phase = Phase.HandleEvent;
}

static Set<string> Messages()
{
    return new Set<string>(InRange, OutOfRange);
}

// continued ...
```

图 5.17. 响应式系统：模型程序（第 6 部分）。

```
```
// ... Reactive system model program, continued

static bool CommandEnabled()
{
    return (phase == Phase.WaitForEvent);
}

[Action]
static void Command()
{
    cevent = ControlEvent.Command;
    phase = Phase.HandleEvent;
}

// Helpers for enabling events

static void PollSensor() { MessageRequested = true; }
static void ResetSensor() { MessageRequested = true; }
static void StartTimer() { TimeoutScheduled = true; }
static void CancelTimer() { TimeoutScheduled = false; }
}
```

图 5.18. 响应式系统：模型程序（第 7 部分）。

delivered. TimeoutMsgLate models what happens when the message is delayed; it leaves MessageRequested == true so the message can be delivered later.

The Message event has a Domain attribute for the Messages method that returns the set containing the two message values, InRange and OutOfRange. This ensures that the buffer and previous data state variables can have only those two values.

The four helper methods PollSensor, ResetSensor, StartTimer, and CancelTimer are called by the handlers. They model commands to the sensor and timer by assigning MessageRequested and TimeoutRequested.

## 5.8 其他语言和工具

本章教授的概念在许多基于模型的测试和分析系统中都很常见，而不仅仅是我们使用的库和工具。模型存储状态并执行动作。模型通过切片和抽象来简化，并且在分析之前通常被有限化。模型是通过编写带有启用条件的动作方法来编写的。但其他系统通常为这些概念使用不同的词汇。例如，动作方法可能被称为 *更新规则*，启用条件是 *守卫* 或 *前置条件*，动作方法与其启用条件的组合是 *守护更新规则*，而以这种风格编写的模型程序是 *守护更新程序*。其他系统还使用不同的编程语言（或同一语言中的不同编码约定）来编写模型程序。

## 5.9 练习

- 1. 编写第 5.4 节新闻阅读器模型程序的一个简单实现。您的实现不需要提供任何用户界面，只需提供一个为每个动作提供方法的 API。描述您如何实现启用条件，并解释您的理由。

- 2. 为您的实现编写并执行单元测试，以执行第 5.5 节中模拟的运行。您的实现如何处理第二个运行，其中最后一个动作未启用？

- 3. 创建您的新闻阅读器实现的一个版本，其中包含启用条件（您对启用条件的实现）中的缺陷。编写一个暴露该缺陷的单元测试。

- 4. 创建您的新闻阅读器实现的一个版本，其中包含动作方法（您对动作方法的实现）中的缺陷。编写一个暴露该缺陷的单元测试。

- 5. 修订第 5.7 节的响应式系统模型程序以纠正设计错误。此版本不应有不安全状态和死状态。换句话说，建模您在第 3 章练习 3 中编写的实现。提示：使用第 3.6 节给出的设计规则。

保存您为这些练习编写的程序，以供后续章节的练习使用。





## 6 探索和分析有限模型程序

在本章中，我们介绍 *探索*，这是分析模型程序的主要技术。探索从模型程序生成一个 *有限状态机*（FSM）。然后可以使用 FSM 进行可视化、分析和离线测试生成。

在本章中，我们展示基于模型的分析如何揭示我们在第 3 章中讨论的响应式系统中的设计错误，方法是探索我们在第 5 章第 5.7 节中开发的模型程序。我们解释并演示 *安全性分析*，它识别 *不安全*（禁止）状态，以及 *活性分析*，它识别 *死状态*（即无法从中达到目标的状态）。死状态表明 *死锁*（程序似乎停止运行但不再响应事件）或 *活锁*（程序继续运行但无法取得进展）。

在本章中，我们还介绍了 *mpv*（模型程序查看器）工具，用于可视化和分析，并解释如何使用支持分析的建模库功能。

### 6.1 有限状态机

在本节中，我们将阐述并解释 FSM。仿真是最受限且最费力的基于模型的分析技术，因为它一次只考虑一个运行（第 5 章，第 5.5 节）。要进行更彻底的分析——例如，检测第 3 章中讨论的设计错误——我们需要考虑许多不同的运行。显而易见的方法是编写大量运行，但这不是一个实用的解决方案。为了获得对程序行为的良好覆盖，我们通常需要编写非常多的运行，并且有些运行会非常长。但是，运行集合会是冗余的。相同的动作序列会在不同的运行中反复出现，甚至在单个运行中也是如此。我们使用一种更好的行为表示，它消除了冗余，以紧凑的方式表示大量运行：即 FSM。探索会自动从模型程序生成 FSM。

| 当前状态 | 动作（调用） | 下一状态 |
|---|---|---|
| Topics, WithText, ByMostRecent | ShowTitles() | Topics, TitlesOnly, ByMostRecent |
| Topics, TitlesOnly, ByMostRecent | SortByFirst() | Topics, TitlesOnly, ByFirst |
| Topics, TitlesOnly, ByFirst | SortByMostRecent() | Topics, TitlesOnly, ByMostRecent |
| Topics, TitlesOnly, ByMostRecent | ShowText() | Topics, WithText, ByMostRecent |

要描述模型程序的一个运行，我们只需显示动作（动作方法调用）。更彻底的分析还必须使用状态。当我们将状态和动作一起考虑时，我们会发现动作通常会导致状态的变化：即 *状态转换*。FSM 是由状态转换构建而成的，而不仅仅是动作。

要完全描述每个状态转换，我们必须识别转换前的 *当前状态*、转换后的 *下一状态*（也称为 *目标状态*）以及动作。要完全描述每个动作，我们必须显示完整的 *调用*（动作名称及其所有参数）和返回值（如果有的话）。

FSM 只是以这种方式描述的有限状态转换集合，并附带对每个运行开始处的 *初始状态* 的标识，以及可选的 *接受状态*（运行允许在其中结束；如果未标识任何接受状态，运行可以在任何状态结束）。运行是状态转换的序列，因此任何运行都可以定义一个 FSM。但是，运行是有序集合，而 FSM 是无序的。没有必要对 FSM 进行排序，因为每个转换都标识其当前状态和下一状态。

FSM 可以用状态转换表或状态转换图表示。表 6.1 显示了表示第 5 章第 5.5 节中成功仿真运行的 FSM 的状态转换表：

```
ShowTitles(); SortByFirst(); SortByMostRecent(); ShowText();
```

我们只需在表中为运行中的每个转换输入一行，填写来自运行输出的状态和方法调用。FSM 是一个无序集合，因此我们可以按任何喜欢的顺序排列行。在我们的表中，我们始终将以初始状态开始的转换放在表顶部的单独部分中，并用双线分隔。之后，我们将所有以相同状态开始的转换放在表中同一位置。这些只是使表易于阅读的惯例；任何其他顺序都会表达相同的 FSM。通常，我们表中的行出现的顺序与转换在示例运行中出现的顺序不同。

![](img/7e12713effe728945bb223d2587b52e8_113_0.png)

图 6.1. 新闻阅读器场景 FSM：状态转换图。

图 6.1 显示了同一运行的状态转换图。这是表示与表 6.1 中相同 FSM 的另一种方式。该图是一种称为图的数据结构的图片，其中称为节点（或顶点）的气泡由称为链接（或弧或边）的箭头连接。在状态转换图中，节点表示状态。链接表示状态转换。每个链接都标记有其动作（一个方法调用）。该图显示一个有向图，因为每个链接都指向一个方向，从当前状态指向下一状态。我们可以通过跟随链接从图中重建运行。在我们的图中，初始状态通常通过阴影来区分。

重要的是要理解，动作的效果仅取决于当前状态。要计算（或预测）效果（下一状态），无需跟踪导致当前状态的历史记录。

FSM 以紧凑的方式表示行为，因为每个转换在 FSM 中只出现一次，无论它在运行中出现多少次。在状态转换图中，每个状态也只出现一次。如果运行多次到达同一状态，则图中包含称为循环的回路。在本示例中，所有状态都有循环。

### 6.1.1 运行和场景

我们从模型程序的一个运行生成了我们的 FSM（表 6.1，图 6.1）。也可以从 FSM 生成运行。这就是我们进行离线测试生成的方式。

每个 FSM 描述了可以通过在其图中遍历节点和链接周围的路径获得的每个运行。以下是生成一个运行的算法的非正式描述。从初始状态开始。在具有指向下一状态的转换的状态中，任意选择一个。例如，图 6.1 中的中间节点有两个出站转换，因此有两个选择可用。如果我们到达没有出站转换的状态，则运行在该状态结束。或者，如果该状态已被指定为接受状态，我们可以选择在该状态结束运行。在本示例中，我们未指定任何接受状态，因此每个状态都被视为接受状态；运行可以在任何状态结束。

我们通常用动作而不是转换来描述这个过程。如果动作允许在某个状态中开始，则该动作在该状态中是启用的；否则，它在该状态中是禁用的。从某个状态出发的每个转换都标记有在该状态中启用的动作之一。例如，在图 6.1 的中间节点中，有两个启用的动作：SortByFirst 和 ShowText。遍历算法的核心可以表述为：在每个状态中，选择一个启用的动作并执行它。

通过此算法，我们还可以获得用于定义此 FSM 的原始运行（来自第 5 章，第 5.5 节）。我们还可以从同一个 FSM 获得许多其他运行，方法是选择其他转换（其他启用的动作），遍历图中链接周围的不同路径（可能多次重复每个循环）。例如，图 6.1 中图的链接描述了许多以以下开头的运行：

```
ShowTitles(); SortByFirst(); SortByMostRecent(); ShowText(); ...
```

还有更多以以下开头的运行：

```
ShowTitles(); ShowText(); ShowTitles(); SortByFirst(); ...
```

等等。通过遍历图获得的运行有时称为遍历或展开。一组相关运行称为场景。从 FSM 生成的所有运行的完整集合称为该 FSM 定义的场景。

遍历从模型程序生成的探索所得 FSM 是我们的离线测试生成技术。不同的遍历算法可以实现不同的行为覆盖度量（第 8 章）。

### 6.1.2 场景 FSM 和真实 FSM

其目的是定义场景的 FSM 称为场景 FSM。可以为任何模型程序定义许多不同的场景 FSM；每个不同的场景 FSM 定义不同的运行集合。有一个 FSM 可以生成模型程序的所有运行：即其真实 FSM。

当模型程序具有少量状态和动作时，可以写下其真实 FSM。表 6.2 和图 6.2 分别显示了我们新闻阅读器模型程序（第 5 章，图 5.4 和 5.5）的真实 FSM 的状态转换表和状态转换图。请注意，图 6.1 中的状态和转换也出现在图 6.2 中（两个图中初始状态都有阴影）。在表 6.2 中，我们使用比表 6.1 更紧凑的格式。我们通过使用 X 表示当前状态中的“不关心”值（其中特定变量的任何值都以相同方式处理，或直接忽略）以及使用短划线（–）表示下一状态中的“不更改”值（其中特定变量的值与当前状态相同），将多个转换合并到每一行中。结果表明，这里这种压缩为每个动作只产生一行。请注意，表 6.1 中的每一行也在表 6.2 中表示（以压缩格式）。





Table 6.2. 新闻阅读器真实有限状态机：状态转换表

| 当前状态 | 操作 | 下一状态 |
| :--- | :--- | :--- |
| Topics, X, X | SelectMessages | Messages, -, - |
| Messages, X, X | SelectTopics | Topics, -, - |
| Topics, WithText, X | ShowTitles | -, TitlesOnly, - |
| Topics, TitlesOnly, X | ShowText | -, WithText, - |
| Topics, TitlesOnly, ByMostRecent | SortByFirst | -, -, ByFirst |
| Topics, TitlesOnly, ByFirst | SortByMostRecent | -, -, ByMostRecent |

X 表示当前状态中“任意”值，即任何值均可 – 表示下一状态中“不变”值，即该值与当前状态相同。变量按以下顺序显示：page、style、sort。初始状态为 Topics、WithText、ByMostRecent

![](img/7e12713effe728945bb223d2587b52e8_115_0.png)

Figure 6.2. 新闻阅读器真实有限状态机：状态转换图。

将状态转换表（表 6.2）与模型程序（第 5 章，图 5.4 和 5.5）进行比较。请注意，表中每个操作对应一行，并注意表中的当前状态和下一状态条目分别对应程序中的启用条件和操作方法。事实上，我们先编写了状态转换表，然后根据它编码了模型程序。这通常是设计和编码状态和操作数量较少的模型程序的有效方法。

模型程序不必拥有少量的状态和操作。状态变量可以是数字、字符串、对象或其他可以有大量值的数据类型。操作可以是带参数的方法调用，这些参数也可以有大量值。在这种情况下，模型程序定义的状态和转换数量实际上是“无限”的：太大，无法写下来，甚至无法在计算机中存储。那么，就不可能完全探索真实的 FSM。我们将在第 III 部分编写和分析此类无限模型程序。在第 11 章中，我们将展示如何配置对无限模型程序的非穷尽探索，以执行不完整但仍有用的分析（我们将对分析进行有限化，而不是对模型）。但在这里在第 II 部分，我们只考虑可以完全探索真实 FSM 的模型程序。这就是为什么我们在第 5 章中强调对模型程序进行有限化。

## 6.2 探索

回顾一下，探索会从模型程序自动生成一个 FSM。然后可以使用该 FSM 进行可视化、分析和离线测试生成。在以下小节中，我们将解释如何使用库和工具来探索模型程序。

### 6.2.1 访问模型程序

要使用库或由其创建的任何工具（包括 mpg、otg 或 ct），模型程序必须提供一个工厂方法，该方法从编译后的模型程序程序集中创建一个 LibraryModelProgram 对象。所有工具都通过调用此对象的方法来间接访问模型程序。

我们建议将工厂方法放在其自己的工厂类中。工厂类始终具有相同的形式；对于每个特定的模型程序，只需更改少数几个标识符。图 6.3 显示了我们新闻阅读器模型程序中的工厂类。

工厂类出现在与模型程序相同的命名空间中，并且必须在同一个程序集中编译。例如，图 6.3 中的代码出现在与第 5 章图 5.4 和 5.5 中的代码相同的 NewsReader 命名空间中。工厂类必须声明为 public static。（包含模型程序状态变量和操作方法的类或类不必是 public；我们建议它们使用默认的 private 访问权限。）我们通常将工厂类命名为 Factory，将工厂方法命名为 Create，但这不是强制要求。在工厂方法的主体中，在 LibraryModelProgram 构造函数中，typeof 运算符的参数必须是同一个类，即此处的 Factory。第二个参数

```csharp
public static class Factory
{
    public static ModelProgram Create()
    {
        return new LibraryModelProgram(typeof(Factory).Assembly, "NewsReader");
    }
}
```

是一个包含模型程序命名空间名称的字符串，此处为 NewsReader。

要在模型程序上调用工具，请引用包含编译后模型程序的程序集，并提供该程序集中工厂方法的完全限定名称。此命令在 NewsReader 模型程序上调用 mpv。1

```
mpv /r:NewsReaderUI.dll NewsReader.Factory.Create
```

### 6.2.2 穷尽探索与可视化

当在有限模型程序上调用 mpv 工具时，它会穷尽探索模型程序，生成其真实 FSM，并显示其状态转换图。例如，在 NewsReader 上调用 mpv（如之前的命令所示）将显示图 6.4 中的图。

mpv 生成的图与图 6.2 类似，但不完全相同。在图 6.2 中，每个节点都由该状态中所有状态变量的值标记。这不适用于许多状态变量，因此 mpv 只是用一个数字标记每个节点。初始状态始终是编号零，但其他数字是任意的。mpv 工具提供一个状态查看器面板，显示所选节点中的所有状态变量及其值。这使得 mpv 可以作为一种调试器，用于可向前或向后运行的模型程序。2

1 mpv 和其他工具的完整命令参考见附录 B。

2 在 mpv 中，单击节点以选中它。然后使用 n 键向前步进，使用 p 键向后步进。

![](img/7e12713effe728945bb223d2587b52e8_118_0.png)

Figure 6.4. 新闻阅读器真实有限状态机：由 mpv 工具绘制的状态转换图。

即使您没有具体问题，查看探索生成的图也可能很有帮助，因为它可能揭示模型程序的行为不符合您的意图。例如，您可能会看到比预期多得多或少得多的状态和转换，或者看到您未预料到的死端或循环。

我们建议您在开发模型程序的过程中探索和查看它，以便经常检查其行为是否符合您的意图。无需先完成模型程序；只要编写了几个操作，就可以开始探索。

### 6.2.3 交互式探索与模拟

mpv 工具还可以进行交互式探索，在用户控制下一次执行和显示几个转换。这比在第 5 章第 5.5 节中编写和执行 main 方法或单元测试模拟特定运行提供了一种更方便的方式。

图 6.5 和 6.6 显示了我们在第 5 章中测试的第一个运行的交互式探索。起初，只有初始状态出现。根据我们的命令，mpv 显示初始状态中启用的所有操作。我们通过选择其下一状态来选择 ShowTitles（图 6.5）。然后我们命令 mpv 显示该状态中启用的所有转换，

![](img/7e12713effe728945bb223d2587b52e8_119_0.png)

Figure 6.5. 通过交互式探索进行模拟（1）。

![](img/7e12713effe728945bb223d2587b52e8_119_1.png)

Figure 6.6. 通过交互式探索进行模拟（2）。

并通过选择其下一状态来选择 SortByFirst（图 6.5）。以此方式，我们可以模拟整个运行。3 交互式探索还可以显示某个运行是不允许的。如果我们尝试探索在第 5 章中测试的第二个运行，我们会发现第一个 SortByFirst 转换后，第二个 SortByFirst 转换未启用，因此无法执行该运行。并不总是明显某个特定运行（您可能会写下来的运行）是否被模型程序允许。如我们在这里所示，交互式探索是确定这一点的一种方法。但是，像任何交互式过程一样，它不是完全自动化的，因此可能耗时且难以重复。在第 7 章中，我们将描述另一种，

3 在 mpv 中，使用鼠标选择初始节点，按 Delete 键隐藏所有其他状态和转换，按 Enter 显示启用的转换，按 n（下一个）和 p（上一个）选择另一个节点，依此类推。





## 6.2.4 探索算法

在本小节中，我们通过介绍一个探索算法来解释探索的工作原理。你不需要理解该算法即可使用 mpg 工具分析有限模型程序。但要分析无限模型程序，你必须提供额外信息来指导探索（第 11 章）。此时，有必要了解探索的工作原理。我们现在通过考虑最简单的情况——穷举探索，为此做准备。

探索从模型程序生成一个有限状态机（FSM）。它执行模型程序，自动选择要执行的操作，监控并记录发生的每个状态转换，构建一个包含状态转换表或图中所示所有信息的数据结构（表 6.2，图 6.2）。

请回顾，我们通过提供一个工厂方法来为探索做准备，该方法从编译后的模型程序程序集创建一个 Library.ModelProgram 对象（第 6.2.1 节，图 6.3）。探索通过调用该对象的方法间接执行模型程序。

Library.ModelProgram 类派生自 ModelProgram 基类。我们现在提供这个类的简化描述，省略了许多细节。此简化描述中的类型和方法的名称及成员等与实际库中的不相同。为避免与实际建模库混淆，我们在此将该类称为 ModelProgramSimple。它使用以下类型（这些类型也与实际建模库中的不完全相同）：

- State 模型程序的状态，由一个字典表示，该字典将每个状态变量名与其值关联。
- Action 操作的调用，包括操作方法名称及其所有参数。
- Transition 状态转换，带有构造函数 Transition(State current, Action a, State next)

我们的 ModelProgramSimple 类提供以下属性和方法：

- State InitialState 返回模型程序初始状态的属性
- Set<Action> GetActions(State s) 返回在状态 s 中启用的操作集合的方法
- State GetTargetState(State s, Action a) 返回在当前状态 s 中执行操作 a 所到达的下一个状态的方法

```
ModelProgramSimple m = ModelName.Factory.Create(); // factory method
Sequence<State> frontier = new Sequence<State>(m.InitialState);
Sequence<State> explored = new Sequence<State>(); // empty
Set<Transition> transitions = new Set<Transition>(); // empty
while (!frontier.IsEmpty) {
    State current = frontier.Head; // choose first element of frontier
    frontier = frontier.Tail; // all but first element of frontier
    explored = explored.AddLast(current); // append current to explored
    foreach (Action a in m.GetActions(current)) {
        State next = m.GetNextState(current, a);
        if (!frontier.Contains(next) && !explored.Contains(next)) {
            frontier = frontier.AddLast(next); // append for breadth-first
        }
        transitions = transitions.Add(Transition(current, a, next));
    }
}
```

图 6.7. 穷举探索算法。

探索算法还使用以下类型，这些类型在建模库中定义（第 10 章）：

Set<T> 类型 T 元素的无序集合，带有构造函数 Set<T>()、Set<T>(x,y,z) 等等，以及方法 Add，其中 s.Add(x) 返回一个新集合，包含集合 s 的所有元素和元素 x。

Sequence<T> 类型 T 元素的有序集合，带有属性 Head（第一个元素）、Tail（除第一个元素外的所有元素）以及方法 AddFirst（将元素压入头部）和 AddLast（将元素追加到末尾）。

图 6.7 显示了一个穷举探索算法。（此简化版本不是 mvp 工具使用的实际代码。）前沿是已到达但其启用的转换尚未执行的状态集合。（在图 6.5 中，状态 1 和 2 在前沿上；在图 6.6 中，状态 1、3 和 4 在前沿上。）当探索开始时，只有初始状态在前沿上。探索通过执行前沿上启用的转换来进行。执行时，如果转换到达一个尚未到达的状态，则将该状态添加到前沿。当一个状态中所有启用的转换都已执行后，该状态将从前沿中移除并添加到已探索状态集合中。（在图 6.5 中，状态 0 已被探索；在图 6.6 中，状态 0 和 2 已被探索。）当前沿为空时，算法终止。

如果模型程序是有限的，此算法总是会终止。终止时，转换集合即为真实的 FSM。存在变体。在图 6.7 中，前沿是一个序列，新状态被追加到尾部。这导致对 FSM 图进行广度优先探索。如果新状态被压入头部，则会改为发生深度优先探索。当探索是穷举的（如本例）时，最终结果相同；否则，两种策略探索真实 FSM 的不同子集。

交互式探索的工作方式几乎相同。与按顺序处理前沿直到其为空不同，交互式探索允许用户以任何顺序从前沿中选择元素，并随时退出。穷举探索具有如下结构：

```
while (!frontier.IsEmpty)
{
    State current = frontier.Head; // choose first element of frontier
    frontier = frontier.Tail; // all but first element of frontier
    ...
}
```

交互式探索具有类似如下结构：

```
while (!frontier.IsEmpty && still_interested)
{
    State current = frontier.Choose(i); // choose an element of frontier
    frontier = frontier.Remove(current); // remove that element
    ...
}
```

此同一算法可以轻松扩展以探索无限模型程序，因为它是惰性的：它会推迟计算每个下一个状态，直到需要时才计算，在前沿上逐步增长 FSM，始终将真实 FSM 的不完整子集添加进去。要限制探索，只需添加一个停止规则，在前沿为空之前退出即可。事实上，mpv 工具已经提供了一个停止规则：在找到一定数量的转换（MaxTransitions）后，探索停止。可以这样编写：

```
while (!frontier.IsEmpty && transitions.Count < MaxTransitions)
    ...
```

在 mpv 中，MaxTransitions 可以在命令行、配置文件或图形用户界面中设置。

在此简化描述中，我们未讨论参数生成，它为操作方法的参数分配值。请回顾，参数值来自一个称为 *域* 的集合。在每个状态中，探索会反复执行每个操作方法，尽可能使用其所有参数域中的不同值。每个参数值组合定义一个不同的操作，因此更大的域会导致更多操作和更多转换。启用条件可能取决于参数以及状态变量，因此必须检查每个参数值组合；某些组合在某些状态中可能未启用。

## 6.3 分析

仅查看 FSM 的图可能有所帮助，但调查特定问题更有用。探索可以回答几种特定问题。

探索期间会计算多种统计信息，包括找到的状态和转换数量（这在图 6.7 的算法中未显示）。这些统计信息可以提供有用的诊断信息。例如，它们揭示探索是否确实生成了真实的 FSM。限制 `MaxTransitions` 的默认值非常小，仅为 100。如果探索达到此限制，它不会生成真实的 FSM，而只生成其中的一部分。发生这种情况时，找到的转换数量等于 `MaxTransitions`。你还可能注意到图中出现意外的死胡同。在这种情况下，你应该增加 `MaxTransitions` 并再次探索。

许多分析问题可以用 *安全* 或 *活性* 来表达。在以下小节中，我们将使用安全性和活性分析来揭示我们在第 3 章中讨论的反应系统（其模型程序在第 5 章第 5.7 节中开发）中的设计错误。

### 6.3.1 安全性

*安全性分析* 检查是否会发生任何不好的事情。它搜索违反安全性要求的不安全状态。我们通过编写一个称为 *不变式* 的布尔表达式来表达 *安全性要求*，该表达式应在每个可到达的状态中为真。*不安全状态* 是不变式为假的状态。对于工具，不变式是标记有 `[StateInvariant]` 属性的布尔字段、属性或方法。

安全性分析依赖于编写一个表达我们希望检查的安全性属性的不变式。我们必须考虑哪些状态是允许的（使不变式为真），哪些是禁止的（使不变式为假）。识别安全状态需要判断力和对程序目的的理解。

请回顾，我们反应系统的目的是使用有效的温度样本进行校准。使用无效的温度样本进行校准将是不好的。这里的不好的事情是一个操作（执行校准），但



```
[StateInvariant]
public static bool CalibrateInRange()
{
    return (!CalibrateEnabled()
        || buffer == InRange);
}
```

图 6.8. 响应式系统：安全分析的状态不变式。

安全分析要求我们识别状态。我们通过描述启用操作的状态（而非操作本身）来解决此问题。在不安全状态中，校准操作已启用但温度无效。此布尔表达式在不安全状态下为真：

```
CalibrateEnabled() && buffer != InRange // unsafe states
```

像我们在这里所做的那样，首先描述不安全状态通常更容易。对不安全状态的表达式取否定以获得安全条件。⁴

```
!CalibrateEnabled() || buffer == InRange // safety condition
```

我们将此表达式封装在静态方法中，用 `[StateInvariant]` 特性对其进行标记，并将其放置在 `Reactive` 模型程序命名空间的 `Controller` 类中（图 6.8）。

既然我们已定义状态不变式，勘探就可以在生成的有限状态机中找到所有不安全状态。我们命令 `mpv` 工具勘探响应式系统模型程序，并统计和显示不安全状态：

```
mpv /r:Controller.dll Reactive.Factory.Create /safetyChecksOn ...
```

图 6.9 显示了生成的有限状态机。我们必须将 `MaxTransitions` 增加到 300 才能生成真实的有限状态机。`mpv` 工具找到 239 个转换和 121 个状态，其中包括 4 个不安全状态。不安全状态已标记，但在图 6.9 中难以找到。在 `mpv` 会话中更容易找到它们，我们可以在那里放大和滚动图形。

为检查勘探发现的不安全状态是否包含我们预期的状态，我们进行交互式勘探。我们重现了通过实验实现（第 3 章，第 3.4 节）发现的 `OutOfRangeMessageWhenIdle` 运行。我们生成的有限状态机显示通往某个不安全状态的路径（图 6.10）。此有限状态机包含我们在第 5 章，第 5.7.1 节中编写的第二个轨迹。不安全状态是图表底部附近标记为 105 的状态，其中 `Calibrate` 已启用。

⁴ 这里我们应用德·摩根定律，该定律展示了如何对涉及“与”和“或”的表达式取否定：`!(p && q) == !p || !q`

![](img/7e12713effe728945bb223d2587b52e8_125_0.png)

图 6.9. 响应式系统：显示不安全状态的真实有限状态机。

此示例确认，基于模型的分析揭示了我们最初通过执行实现发现的设计错误之一。

## 6.3.2 活性

活性分析检查是否会发生好事。它搜索无法从中到达目标的死状态。我们通过识别*接受状态*（目标已在其中达到）来表达*活性需求*。我们通过编写*接受状态条件*（一种在每个接受状态中应为真的布尔表达式）来定义接受状态。*死状态*是无法从中到达接受状态的状态。对于工具，接受状态条件是标记有 `[AcceptingStateCondition]` 特性的布尔字段、属性或方法。

![](img/7e12713effe728945bb223d2587b52e8_126_0.png)

图 6.10. 响应式系统：显示通往不安全状态路径的交互式勘探。

活性分析依赖于编写表达我们希望程序实现的目标的接受状态条件。接受状态通常被定义为程序被允许停止的状态。但是，包括嵌入式控制器（如本示例中的控制器）在内的许多程序本不应停止。为了在这样的系统中使用活性分析，我们必须扩展定义。我

```
[AcceptingStateCondition]
public static bool SafeCalibrateEnabled()
{
    return (CalibrateEnabled()
        && buffer == InRange
        && previous == double.Parse(InRange));
}
```

图 6.11. 响应式系统：活性分析的接受状态条件。

现在说，*接受状态*是程序目标已实现、某个工作单元已完成、没有未完成的工作部分、某个任务已完成且没有未完成任务的状态。需要对程序目的有一定的判断和理解，才能识别其接受状态。

请记住，我们的响应式系统的目的是使用有效温度样本执行校准。同样请记住，当温度样本与前一个样本差异不大时，即被视为有效。因此，当连续采样了两个在范围内的温度，并且发生 Calibration 操作时，程序的目标已实现。活性分析要求我们用状态而非操作来表达这一点，因此我们再次用操作的启用条件替代操作本身。接受状态条件是

```
CalibrateEnabled() && buffer == InRange
&& previous == double.Parse(InRange)
```

我们将此表达式封装在静态方法中，用 `[AcceptingStateCondition]` 特性对其进行标记，并将其放置在 `Reactive` 模型程序命名空间的 `Controller` 类中（图 6.11）。

既然我们已定义接受状态条件，勘探就可以在生成的有限状态机中找到所有接受状态和死状态。我们命令 `mpv` 工具勘探响应式系统模型程序，并统计和显示不安全状态：

```
mpv /r:Controller.dll Reactive.Factory.Create /livenessCheckIsOn+ ...
```

图 6.12 显示了生成的有限状态机。我们必须将 `MaxTransitions` 增加到 300 才能生成真实的有限状态机。`mpv` 工具找到 239 个转换和 121 个状态，其中包括 2 个接受状态和 61 个死状态。接受状态已标记，但在图 6.12 中难以找到。在 `mpv` 会话中更容易找到它们，我们可以在那里放大和滚动图形。

死状态更容易找到，因为它们数量众多。在初始状态附近，有限状态机分为两个区域，每个区域都有许多内部链接，但没有

![](img/7e12713effe728945bb223d2587b52e8_128_0.png)

图 6.12. 响应式系统：显示接受状态和死状态的真实有限状态机。

连接到外部的链接（图 6.12 的左下角和右下角）。这表明，取决于启动时的前几个操作，程序会永久进入两种模式中的一种。在这些模式中的一种中，所有状态都是死状态（图 6.12 的左下角）。仔细检查有限状态机（在 mpv 中放大和滚动）显示，当第一个温度样本超出范围时，程序会进入这种模式。之后程序无法逃脱。这与我们通过实验实现发现的 InitialOutOfRangeMessage 运行中观察到的行为相同，其中启动时的超出范围温度样本之后是活锁，程序无休止地重置而没有取得进展（第 3 章，第 3.4 节）。进行交互式勘探，我们重现 InitialOutOfRangeMessage 运行（图 6.13）。包含 Reset 操作的循环出现在图表的右下角。勘探发现，此图表左下角边界上的所有状态也都是死状态。它们没有出路；它们只会导致更长的循环。

![](img/7e12713effe728945bb223d2587b52e8_129_0.png)

图 6.13. 响应式系统：显示通往活锁路径的交互式勘探。

![](img/7e12713effe728945bb223d2587b52e8_130_0.png)

图 6.14. 响应式系统：显示通往死锁路径的交互式勘探。

我们还重现了 `LostMessageWhenIdle` 运行，其中程序达到死锁（图 6.14）。死锁由交替的 `Command` 和 `NoHandler` 操作的循环指示，从该循环无法逃脱。此处的死锁是一个循环而非死胡同。监督者始终可以命令控制器，因此 `Command` 操作始终启用。但控制器无能为力；请记住，`NoHandler` 是一个虚拟操作，指示没有启用任何处理程序。

这些示例确认，基于模型的分析揭示了我们最初通过执行实现发现的设计错误。

在第 7 章中，我们将讨论另一种分析。该分析不是搜索不安全状态或死状态，而是检查由操作序列定义的 `temporal properties`。





## 6.4 练习

- 1. 使用 mpv 探索一个程序，将 MaxTransitions 设置得足够低，使得 FSM 未被完全探索。尝试几个不同的 MaxTransitions 值。mpv 是否似乎以深度优先、广度优先或其他方式探索 FSM？

## 7 使用特性和组合构建模型程序

在本章中，我们描述了两种大规模构建模型程序的机制：*特性*和*组合*。每种机制都提供了一种组合模型程序的方法，以创建新的模型程序，或者将模型程序编写为由若干部分组成的集合，这些部分本身就是完整（或近乎完整）的模型程序。

这两种机制都非常灵活，可以以多种方式使用。在第 14 章中，我们使用它们来建模交互特性。在本章中，我们使用它们将分析和测试限制在特定感兴趣的场景中。我们还展示了如何在分析中使用组合来检查由动作序列定义的*时序属性*。

### 7.1 场景控制

将分析和测试限制在特定感兴趣运行的问题称为*场景控制*。场景控制是必要的，因为我们通常编写模型程序作为规范或*契约*，因此它描述了实现必须执行、可能执行和不得执行的所有内容。因此，模型程序通常描述大量运行。在分析时，尤其是在测试时，我们通常不希望考虑所有这些运行。我们希望将考虑范围限制在特定的*场景*中：与某个问题相关的运行集合（可能只有一个）。

这里有一个例子说明为什么我们需要场景控制。图 7.1 显示了我们通过探索在第 5 章第 5.6 节中开发的客户端/服务器模型程序所获得的真实 FSM。这个 FSM 有许多路径；每条路径描述一个不同的运行。但是，考虑每个运行是否有用？换句话说，每个运行是否都有不同的效果？让我们仔细看一下。图 7.2 显示了所有运行的前几个转换，其中客户端和服务器各自执行第 2 章图 2.2 中所示协议的初始动作：服务器执行 `Socket`、`Bind`，

![](img/7e12713effe728945bb223d2587b52e8_133_0.png)

图 7.1. 客户端/服务器：真实 FSM。

and Listen，客户端执行 socket。有几个运行中，客户端 socket 动作穿插在不同的服务器动作之间。我们知道所有这些运行都必须是等价的，因为客户端和服务器直到客户端的 connect 动作才开始交互。在此之前，客户端和服务器动作的交错顺序不会产生任何影响。事实上，所有这些运行都到达相同的状态。还有几个其他运行，其中服务器在客户端连接之前执行 Close。之后不会发生任何有趣的事情，因此这些运行以死状态结束。在通常情况下，如果我们想查看客户端和服务器连接后发生的情况，我们可以用单个运行替换图 7.2 中的所有运行，而不会丢失任何有用信息。

![](img/7e12713effe728945bb223d2587b52e8_134_0.png)

图 7.2. 客户端/服务器：所有运行的前几个转换。

这个例子表明，我们通常在事先——在任何探索或测试之前——就知道不想考虑某些运行。我们需要一种方法在自动化分析和测试中使用这种事先知识——或其他偏好。但我们不想将限制放入模型程序本身。我们希望将描述所有允许行为的契约模型程序与场景控制（我们引入的用于关注有趣运行的限制）分开。然后，我们可以使用同一个契约模型程序来分析或测试许多不同的场景。特性和组合使这成为可能。

### 7.2 特性

特性是一组相关的状态变量和动作，可以选择性地包含在模型程序中或从中排除。特性使得可以在单个源程序文件（或文件集合）中为模型程序定义不同的配置，这些配置包含不同的特性子集。此外，特性可以组合用于场景控制。

#### 7.2.1 定义特性

要定义特性，请在类中声明其状态变量、动作方法和启用方法。特性名称是类名。使用 `[Feature]` 特性标记该类。

每个特性都可以选择性地包含在模型程序中或从中排除。未标记 `[Feature]` 特性的类始终包含。在特性中声明的状态变量应仅由该特性使用。由多个特性使用的状态变量应声明在不是特性的类中，因此它们始终会被包含。

图 7.3 显示了客户端/服务器模型程序的一个版本的摘录，其中客户端和服务器是独立的特性（与第 5 章图 5.7–5.10 中的原始版本相比）。所有状态变量都由客户端和服务器使用，因此它们保留在不是特性的 `ClientServer` 类中。状态变量声明为 `internal` 以便在特性类中可访问。客户端和服务器的动作方法和启用条件声明在新的 `Client` 和 `server` 类中，这些类是特性。

#### 7.2.2 包含或排除特性

特性通过在 `LibraryModelProgram` 构造函数（第 6 章，第 6.2.1 节）中命名它们来包含在模型程序中。此构造函数有一个可选的第三个参数，即一组命名要包含的特性的字符串。如果省略此参数，则包含所有特性。您可以编写多个工厂方法，每个方法命名特定的特性组合。调用工具时，使用命名您要包含的特性的工厂方法。

在图 7.3 中，工厂方法 `createServerOnly` 命名了服务器特性但未命名客户端。此命令在仅包含服务器特性的客户端/服务器模型程序上运行 `mpv`。

```
mpv /r:ClientServer.dll ClientServer.Factory.CreateServerOnly
```

图 7.4 显示了 `mpv` 显示的图表。客户端特性已从模型程序中排除，因此只有少数服务器动作被启用（即不涉及与客户端通信的那些动作）。

#### 7.2.3 组合特性

特性可以组合以建模实现中的交互特性，或实现场景控制。要组合特性，请将其中一些动作方法命名为相同的名称。非特性类（始终包含在模型程序中）中的动作方法也可以具有相同的名称。所有名称相同的动作方法都是同一动作的部分；它们一起执行。仅当所有启用条件都满足时，组合动作才被启用。

```csharp
namespace ClientServer
{
    ...
    static class ClientServer
    {
        // State variables used by all features
        internal static Socket serverSocket = Socket.None;
        ...
    }
    [Feature]
    static class Server
    {
        // Server action methods and enabling conditions
        ...
        public static bool ServerSocketEnabled()
        ...
        [Action]
        public static void ServerSocket()
        ...
    }
    [Feature]
    class Client
    {
        // Client action methods and enabling conditions
        ...
    }
    // Factory class, several factory methods select different features
    public static class Factory
    {
        // No features argument in constructor, include all features
        public static ModelProgram Create()
        {
            return new LibraryModelProgram(typeof(Factory).Assembly,
                "ClientServer");
        }
        // Features argument in constructor, include just that feature
        public static ModelProgram CreateServerOnly()
        {
            return new LibraryModelProgram(typeof(Factory).Assembly,
                "ClientServer",
                new Set<string>{"Server"}); //feature
        }
    }
}
```

图 7.3. 客户端/服务器：带有特性的模型程序（摘录）。





![](img/7e12713effe728945bb223d2587b52e8_137_0.png)

图 7.4. 客户端/服务器：包含服务器特性，未包含客户端特性。

其所有操作方法均为 true（在所有包含的特性和其他类中）。在探索过程中，组合操作在每个状态中反复执行，使用在所有特性中均启用的每个参数值组合。当组合操作执行时，该操作的所有操作方法都会执行，仿佛是并行的（实际上，顺序不可预测）。只有在执行所有操作方法后的下一个状态对于任何执行顺序都相同时，这才有意义。如果没有任何操作方法分配同一操作中其他操作方法所使用的状态变量，则可以保证这一点。

这里我们展示如何组合特性来控制参数生成，这是场景控制的一个方面。请回顾，每个操作方法的每个参数都必须提供一个域，即该参数的参数值集合。在每个状态中，探索会反复执行每个操作方法，尽可能使用其所有参数域中的不同值，因此更大的域会导致更多的转换和更多的运行。因此，选择域可以限制或筛选运行。在第 5 章的示例中，每个域都直接编码到契约模型程序中。在客户端/服务器示例中，特定域 Temperatures 始终用于 ServerSend 操作方法的 datum 参数：

```
[Action]
static void ServerSend([Domain("Temperatures")] double datum)
...
static Set<double> Temperatures()
...
```

此代码缺乏灵活性。通常更好的做是将域与契约模型程序分离，以便同一模型程序可以针对不同场景配置不同的域。图 7.5 展示了如何使用特性来实现这一点。在契约模型程序中，编写不带域的操作方法。然后，在特性中，编写同名的操作方法，但包含该域。将此操作方法的主体留空。要选择该域，请包含该特性。当组合操作执行时，将使用所选特性中的域，契约模型程序中操作方法的主体将使用来自该域的参数值执行。（在此示例中，特性没有启用条件；契约模型程序中的条件已足够。）创建使用不同域的不同特性，并包含生成所需场景的那个特性。必须包含这些特性之一；如果存在没有域的参数，则无法探索模型程序（不可探索）。

### 7.3 组合

组合将独立的模型程序合并为一个称为乘积的新模型程序。由模型程序 M1 和 M2 组合而成的乘积记作 M1 × M2 或 M1||M2。当命令行中指定多个模型程序时，分析和测试工具会自动执行组合；工具随后可以基于乘积进行分析或测试。你也可以通过调用库在自己编写的程序中执行组合。组合可用于通过组合更简单的模型程序来构建复杂的模型程序（如第 14 章所示）。在本章中，我们将其用于场景控制。

下一节将解释如何执行组合。再下一节将描述一些用于编码模型程序的额外风格，这些风格使编写用于组合的场景变得容易。在第 7.3.3 节中，我们将回到使用组合进行场景控制。

### 7.3.1 理解组合

请回顾，特性是同一模型程序（同一命名空间）中的类，它们可以使用相同的状态变量，并编译到同一程序集中。相比之下，我们组合的是独立的模型程序，它们可以位于不同的命名空间中，并可编译到独立的程序集。所有工具都接受任意数量的模型程序；它们会形成所有这些程序的乘积。无需特殊编码即可为组合准备模型程序（无需属性等）。任何两个（或更多）模型程序都可以组合（当然，乘积并不总是有用）。两个或多个模型程序的乘积包含每个组合程序的所有状态变量和所有操作。组合的关键思想是

```
namespace ClientServer
{
    ...
    static class ClientServer
    {
        // State variables, methods used by all features
        ..
        [Action]
        static void ServerSend(double datum) // No [Domain], use features instead
        ...
    }

    [Feature]
    static class TemperatureX2
    {
        readonly static Set<double> Temperatures = new Set<double>(99.9, 100.0);

        [Action]
        static void ServerSend([Domain("Temperatures")] double datum) {}
    }

    [Feature]
    static class TemperatureX4
    {
        readonly static Set<double> Temperatures =
            new Set<double>(98.8, 99.9, 100.0, 101.1);

        [Action]
        static void ServerSend([Domain("Temperatures")] double datum) {}
    }

    // Factory class, factory methods select features with different domains
    public static class Factory
    {
        public static ModelProgram CreateWithTemperatureX2()
        {
            return new LibraryModelProgram(typeof(Factory).Assembly,
                "ClientServer",
                new Set<string>("TemperatureX2"));
        }

        public static ModelProgram CreateWithTemperatureX4()
        {
            ...
        }
    }
}
```

图 7.5. 客户端/服务器：带有选择域的特性的模型程序（摘录）。

![](img/7e12713effe728945bb223d2587b52e8_140_0.png)

图 7.6. 模型程序 M1。

*共享操作*是指在两个或多个组合程序中具有相同名称的操作，在乘积中它们是一个操作。它们一起执行，并且只有在各自程序中所有操作同时启用时才能执行。

组合中要求共享操作在出现的每个组合程序中同时启用，这通常会限制行为，消除某些运行。这就是组合对场景控制有用的原因。组合将行为限制为每个组合程序的运行的交集。换句话说，乘积的运行是每个组合程序都允许的运行。¹

但是，有一个重要的例外：未共享的操作可以在乘积中以任何顺序交错，并且可以在其自身程序中启用时随时执行。如果你希望抑制这种交错，必须将这些操作添加到其他模型程序中（因此不再有未共享的操作），并在其他模型程序的每个状态中禁用这些操作。

总结：在组合下，模型程序为共享操作同步步骤，并交错不在其共同操作词汇中的操作。

下面是一个小示例。M1 和 M2 是模型程序；为了便于讨论，最有帮助的是展示每个程序的有限状态机（FSM）。M1 具有操作 A() 和 B(2)，它们从初始状态 0 到状态 1 再到接受状态 2 进行转换（图 7.6）。M2 具有操作 B() 和 C()，它们从状态 0 到状态 1 然后再返回；在这里，状态 0 既是初始状态也是接受状态（图 7.7）。它们的乘积 M1 × M2 显示在图 7.8 中。所有三个操作都出现在乘积中。

¹ 模型程序的组合是构建正则语言交集的有限自动机的一种推广。例如，参见 Hopcroft 和 Ullman (1979) 第 59-60 页定理 3.3 之后的讨论。

![](img/7e12713effe728945bb223d2587b52e8_141_0.png)

图 7.7. 模型程序 M2。

![](img/7e12713effe728945bb223d2587b52e8_141_1.png)

图 7.8. 模型程序 M1 × M2，M1 和 M2 的乘积。

让我们解释图 7.8 中乘积 M1 × M2 的有限状态机是如何精确获得的。有一种生成两个模型程序乘积的系统方法。首先，识别每个程序的操作词汇以及来自另一个程序的未共享操作。对于 M1，操作词汇是 a、b，有一个未共享操作 c；对于 M2，操作词汇是 b、c，未共享操作是 a。然后，形成每个程序的循环扩展：在每个状态中，为每个未共享操作添加一个自环转换。现在两个循环扩展具有相同的操作词汇。此外，在循环扩展中，具有相同操作符号的操作通过用下划线（_）表示的占位符参数进行扩展，以使它们具有相同的元数（参数数量）。这里，M2 中的操作 b() 在 M2 的循环扩展中变为 b(_)，因此它与 M1 中的 B(2) 具有相同的元数。图 7.9 和 7.10 分别显示了 M1 和 M2 的循环扩展。乘积是从这些循环扩展生成的。





![](img/7e12713effe728945bb223d2587b52e8_142_0.png)

图 7.9. 模型程序 M1 的循环扩展。

![](img/7e12713effe728945bb223d2587b52e8_142_1.png)

图 7.10. 模型程序 M2 的循环扩展。

乘积中的每个状态都是由 M1 中的一个状态和 M2 中的一个状态组成的配对状态（图 7.11）。从 M1 和 M2 的初始状态形成初始配对状态 (0, 0)。通过从初始配对状态开始探索，生成乘积的其余部分。在配对状态中启用的每个动作，必须在两个程序的循环扩展中的对应状态中都启用。在这里，动作 A() 是两个程序初始状态中唯一启用的动作；C() 和 B() 分别仅在 M1 和 M2 中启用。执行动作 A() 会在 M1 中转移到状态 1，并在 M2 中进行自环转移回状态 0，因此在乘积中，A() 会转移到配对状态 (1, 0)。在这个状态中，B(2) 在 M1 中启用，B() 在 M2 中启用。这两个动作匹配，因为它们的名称相同，且占位符匹配任何参数；在这里，B() 中的占位符匹配 B(2) 中的参数。这些动作分别在 M1 和 M2 中转移到状态 2 和 1，从而在乘积中得到配对状态 (2, 1)。出现在乘积中的动作是 B(2)，而不是带有占位符的动作 B()。在配对状态 (2, 1) 中，C() 在两个程序中都启用，在乘积中进行最终转移到配对状态 (2, 0)。在那个配对状态中，没有动作在两个程序中都启用，因此探索停止；乘积完成。配对状态 (2, 0) 是乘积中的接受状态，因为配对中的两个状态在各自的程序中都是接受状态。

表 7.1. M1 x M2 中的配对状态、启用动作和匹配动作

| 配对状态 | M1 启用动作 | M2 启用动作 |
|---|---|---|
| (0, 0) | A(), C() | A(), B() |
| (1, 0) | B(2), C() | A(), B(_) |
| (2, 1) | C() | A(), C() |
| (2, 0) | C() | A(), B(_) |

![](img/7e12713effe728945bb223d2587b52e8_143_0.png)

图 7.11. 模型程序 M1 x M2，显示配对状态和匹配动作。

表 7.1 总结了此过程。对于每个配对状态，它显示每个循环扩展中启用的动作，匹配的动作以粗体打印。接受状态也以粗体打印。

在这个简单示例中未出现的几个额外复杂情况涉及动作的参数。当动作名称相同但参数不同（占位符除外）时，它们不匹配。例如，如果本示例中的 M2 具有动作 B(3) 而不是 B(_)，它将不匹配 M1 中的 B(2)，且乘积中不会出现任何 B 动作。此外，可以定义在任何位置都有占位符的动作，因此一个程序中的动作 D(_, 4) 将匹配另一个程序中的 D(3, _)，从而在乘积中得到 D(3, 4)。更复杂的示例和组合说明出现在第 14 章，尤其是第 14.3 节。

有时，将乘积投影到组合程序之一上很有用。图 7.12 显示了乘积 M1 x M2 到 M2 的投影。投影是通过探索乘积生成的。每次乘积执行 M2 的一个动作时，该转移就会添加到到 M2 的投影中。在这个示例中，M1 x M2 到 M2 的投影看起来像原始 M2（图 7.7），只是来自 M2 的动作 B() 被乘积中的动作 B(2) 替换。有时，投影的转移比原始程序少。当组合用于分析时（第 7.5 节），这一点很重要。

![](img/7e12713effe728945bb223d2587b52e8_144_0.png)

图 7.12. M1 x M2 投影到 M2。

```
FSM(0, AcceptingStates(), Transitions(t(0,A(),1), t(1,B(2),2)))
```

图 7.13. M1 作为 FSM 文本文件。

## 7.3.2 用于场景控制的 FSM

我们经常编写场景模型程序，以与合同模型程序组合用于场景控制。将场景模型程序表示为 FSM 通常很方便。库和工具支持几种编码模型程序的样式。到目前为止，所有示例都只使用了其中一种样式，即第 5 章介绍并在附录 A 中描述的样式。在本节中，我们介绍另外两种样式，它们使编写用于场景控制的 FSM 更加容易。

首先，我们展示如何以熟悉的样式编写 FSM。图 7.13 显示了第 7.3.1 节中的程序 M1，以 C# 编写，与我们见过的其他模型程序采用相同的样式。只有一个状态变量，它对应于图 7.6 中状态气泡所示的状态编号。我们称以这种样式编写的程序为库模型程序。有一个工厂方法，它调用 LibraryModelProgram 类的构造函数，该类派生自 ModelProgram 基类。要显示 FSM，请编译程序并调用 mpg：

```
mpg /r:M1.dll M1.Factory.Create
```

要组合并显示两个模型程序，例如 M1 和 M2（如图 7.8 所示），请同时调用 mpg：

```
mpg /r:M1.dll /r:M2.dll M1.Factory.Create M2.Factory.Create
```

现在我们介绍另一种样式，即 FSM 模型程序。图 7.12 显示了以这种样式编写的 M1。它也使用 C#，但我们不编写状态变量和动作方法，而是将 FSM 编码为字符串数组，其中每个字符串描述一个转移，格式为 "t(current state, action, next state)"。第一个转移中的当前状态是初始状态。在工厂方法中，字符串数组传递给 Fsm.Create 方法，该方法返回 FSM 类的一个实例。该类中的另一个方法可用于标识接受状态（如果有）。FSM 实例传递给 FsmModelProgram 类的构造函数，该类也派生自 ModelProgram。FSM 模型程序的编译和显示方式与库模型程序完全相同。

现在我们介绍第三种样式，即 FSM 文本文件，这是最紧凑的（图 7.13）。这种样式摒弃了 C#，完全组装在一起，只将 FSM 放在文本文件中，使用带括号的格式。外部括号内的第一个元素是初始状态。第二个元素是接受状态序列（这里留空，表示没有接受状态）。不需要编译 FSM 文件。要显示文件中的 FSM，请使用 /fsm 选项调用 mpv 并指定文件名：

```
mpv /fsm:M1.txt
```

在实践中，我们很少编写 FSM 模型程序，而是直接编写 FSM 文本文件。当你使用 /fsm 选项调用工具时，它从文件中读取 FSM，并以与图 7.12 中所示类似的方式构建 FsmModelProgram 实例。工具确实要求你为库模型程序编写工厂方法（而不是自动调用构造函数），因为这是你标识要包含的功能的地方。

工具不依赖于模型程序的源形式。它们通过 ModelProgram 类的实例以统一的方式访问每个模型程序，该类始终提供某些属性和方法，包括 InitialState、GetActions、GetTargetState 等。（第 6 章，第 6.2.4 节）。结果，每种样式的模型程序都可以以相同的方式进行组合、探索、查看和用于测试。从工具的角度来看，模型程序样式之间的差异由 LibraryModelProgram 和 FsmModelProgram 等派生类隐藏。可以通过编写从 ModelProgram 派生的其他类型来支持以其他样式和语言编写的模型程序。例如，你可以支持以图表而非文本形式表示的模型程序。

## 7.3.3 场景模型程序

现在我们理解了组合，并知道如何轻松编写场景模型程序，我们准备使用组合进行场景控制。

回顾，场景控制的目的是消除合同模型程序允许但与我们希望分析或测试的特定问题无关的运行。可以通过将合同模型程序与编码我们希望看到的运行的场景模型程序组合来消除不需要的运行。将场景模型程序编码为 FSM 通常很方便。回顾，组合的效果是仅选择两个组合程序都允许的运行。如果你希望在乘积中看到特定的动作序列，请将该序列放入场景模型程序中。如果你希望允许其他动作在乘积中交错，请不要在场景模型程序中提及这些动作。如果你希望从乘积中消除某些动作，请将这些动作包含在场景模型程序的词汇中，但不要编写任何使用它们的转移。这会使这些动作在所有状态中都被禁用。

有一个我们经常希望用于测试的典型场景：首先，一系列设置动作，然后是多个（或许多）交错的测试动作，最后是一系列清理动作。图 7.14 显示了从客户端/服务器模型程序生成此类场景的模型程序。将其与合同模型程序的真实 FSM 进行比较（图 7.1 和 7.2）。场景模型程序中的设置和清理序列在合同模型程序允许的众多路径中选择一个运行。场景模型程序未提及发送和接收动作；这些是允许交错的测试动作。

```
mpv /fsm:Scenario.txt /r:ClientServer.dll ClientServer.Factory.Create
```

图 7.15 显示了结果。场景模型程序中的设置和清理序列也出现在乘积中。图表中间的循环表示测试动作（发送和接收）的交错。我们将在第 8 章使用此乘积来生成和检查揭示我们在第 2 章中讨论的缺陷的测试。

## 7.4 场景控制选项的选择

有三种方法可以控制模型程序的场景：启用条件、功能或组合。我们建议模型程序应为规范或合同，因此其启用条件应允许所有允许的运行，而不仅仅是特定场景。场景控制应通过功能或组合分离出来，以便同一合同模型程序可以分析或测试不同的场景。功能可以访问模型程序状态，因此使用功能用于



![](img/7e12713effe728945bb223d2587b52e8_147_0.png)

图 7.14. 客户端/服务器：测试场景。

![](img/7e12713effe728945bb223d2587b52e8_148_0.png)

图 7.15. 客户端/服务器：与合约模型程序组合的测试场景。

与状态相关的参数生成，或者当使能条件必须以其他方式依赖于合约模型程序状态时。组合程序不能共享状态，因此当你可以用动作序列来描述所需场景，而无需引用合约模型程序状态时，请使用组合。特别是，当场景可以表示为有限状态机（FSM）时，请使用组合。

## 7.5 用于分析的组合

我们现在展示如何使用组合进行分析。回顾第6章讨论的分析方法要求你编写布尔表达式，以识别不安全状态（用于安全性分析）或接受状态（用于活性分析）。但有时，用动作而非状态来表达需求更容易。例如，在反应式系统中，我们可以这样表达安全性需求：calibrate 动作不应跟随包含超出范围温度的消息的到达。而活性需求是：calibrate 动作应跟随命令的到达。以这种方式（通过描述动作的顺序）表达的属性是时序属性。

场景模型程序可以表达时序属性，组合可以检查它们。将合约模型程序与表达该属性的场景模型程序进行组合。检查产品在场景上的投影。如果投影是完整的（它包含原始场景模型程序的所有转换），那么合约模型程序可以执行该场景，你将能够在产品中找到该场景的运行。如果投影是不完整的（如果缺少某些转换），那么合约模型程序无法执行该场景，你将在产品中找不到该场景的任何运行。

请注意，这种组合用法与场景控制不同，在场景控制中，我们编写希望合约模型程序执行的场景，并假设它可以执行。对于分析，我们编写合约模型程序可能无法执行的场景；这正是我们想要找出的内容。

让我们看一些示例。首先，我们考虑一个场景模型程序描述恰好一个运行的示例。分析告诉我们合约模型程序是否可以执行该运行；它提供与模拟（第5章，第5.5节）或交互式探索（第6章，第6.2.3节）相同的信息，但可能更容易设置和重复。

为了便于理解，我们回到简单的新闻阅读器示例。让我们看看当合约模型程序无法执行场景时会发生什么。我们选择在第5章中模拟的运行：

```
ShowTitles(); SortByFirst(); SortByFirst(); ShowText();
```

我们将此运行编码为一个FSM文本文件中的场景，内容如下：

```
FSM(0, AcceptingStates(), Transitions {
t(0,ShowTitles(),1), t(1,SortByFirst(),2), t(2,SortByFirst(),3),
t(3,ShowText(),4),
Vocabulary ("ShowTitles", "ShowText", "SelectMessages", "SelectTopics",
"SortByFirst", "SortByMostRecent"))
```

此FSM文本文件在末尾包含一个条目，用于定义场景机器的词汇表，即所有动作的名称。如果省略此条目，则词汇表被理解为出现在转换中的动作。在这里，我们需要列出词汇表，因为它包括不出现在此特定场景的任何转换中的动作。当我们使用组合来检查合约模型程序是否可以执行特定运行时，必须将合约模型程序的完整词汇表包含在场景模型程序中。在产品中，任何不出现在场景词汇表中的合约模型程序动作都可能在场景动作之间的任何位置交错。像我们在这里那样定义场景词汇表，可以防止这些不需要的交错使分析混淆。图 7.16 显示了此场景的FSM。我们将其与合约模型程序（其FSM在第6章，图 6.2 中显示）进行组合。图 7.17 显示了产品在场景上的投影。投影是不完整的；它仅包含场景的前两个转换。这表明合约模型程序无法执行此场景，因为场景的第三个转换在合约模型程序中未启用。正是在这一点上，模拟失败了（第5章，第5.5节）。产品的FSM显示相同的内容，但产品有时包含额外的转换，使其更难以解释，因此我们建议为此分析检查投影。

![](img/7e12713effe728945bb223d2587b52e8_150_0.png)

图 7.16. 用于组合分析的新闻阅读器场景FSM。

![](img/7e12713effe728945bb223d2587b52e8_150_1.png)

图 7.17. 新闻阅读器场景FSM，组合后的不完整投影。

![](img/7e12713effe728945bb223d2587b52e8_151_0.png)

图 7.18. 反应式系统：用于安全性分析的场景FSM。

前面的示例类似于模拟或交互式探索，仅检查一个运行。但场景模型程序可以描述多个运行。在下一个示例中，我们利用这一点来揭示反应式系统中的安全性违规，我们之前在第6章，第6.3.1节中使用另一种技术暴露了这些违规。回顾我们曾经编写布尔表达式来描述安全状态。现在我们将用动作而非状态来描述安全性违规。

如果程序在收到包含超出范围温度的消息后执行校准，则发生安全性违规。为了启用校准，程序必须先收到一个在范围内的温度。安全性违规可以由仅包含这三个动作的场景来描述：

```
FSM(0, AcceptingStates(), Transitions{
 t(0, Message("99.9"), 1),
 t(1, Message("999.9"), 2),
 t(2, Calibrate(), 3)))
```

无需在场景中包含任何其他动作，因为当我们将场景与合约模型程序组合时，它们将通过交错来填充。回顾，场景模型程序词汇表中未明确包含的任何动作在组合时都可以在其动作之间交错。在这里，我们利用这一事实来完成运行。可能存在许多交错，因此此场景描述了许多运行。

我们将此场景机器（其FSM出现在图 7.18 中）与合约模型程序（其FSM，带有突出显示的不安全状态，出现在第6章的图 6.9 中）进行组合。产品在场景上的投影类似于图 7.18；它包含场景的所有转换。这表明合约模型程序可以执行该场景；存在一些不安全的运行。产品在合约模型程序上的投影出现在图 7.19 中（产品本身类似，但包含一些令人分心的复杂性）。场景机器描述的许多运行出现在投影中，包括第6章图 6.10 中显示的不安全运行。（我们可以通过放大和检查图形，或通过交互式探索来确认这一点。）

![](img/7e12713effe728945bb223d2587b52e8_152_0.png)

图 7.19. 反应式系统：用于安全性分析的组合后投影。

重要的是要理解，在这里我们不需要识别任何不安全状态来执行此分析；我们只需编写场景。此外，我们不需要在场景中完整描述任何路径，我们只需识别不安全运行的共同点：几个动作及其顺序。

此分析对安全性的看法与第6章的分析有些不同。在这里，如果运行包含我们场景的动作（按该顺序），则该运行是不安全的；在第6章中，如果运行到达不安全状态（违反由布尔表达式定义的不变量），则该运行是不安全的。为了比较两种分析，在图 7.19 中，我们突出显示了根据第6章分析不安全的状态。

在第6章中识别的四个不安全状态中，有两个出现在此处的投影中。这两个状态在合约模型程序FSM的右叶中突出显示（第6章的图 6.9）。请注意，该合约FSM的部分内容在此处的投影FSM中出现。合约FSM的左叶未出现在投影中，因为在通往该叶的所有路径中，报告温度999.9的超出范围消息排除了任何报告99.9的在范围内消息（参见第6章的图 6.12及相关讨论）。因此，这些路径与我们的场景不匹配，并从产品中排除。该叶中有两个不安全状态，因此它们无法通过我们指定的场景到达。

两种分析产生相似但不完全相同的结果。对于我们在此执行的时序分析，我们选择了一个比第6章中执行的基于状态的分析更具选择性（认为更少的运行是不安全的）的场景。

## 7.6 练习

- 1. 我们说希望保持合约模型程序不受旨在减少运行数量的限制的影响。第5章中的客户端/服务器模型程序是否完全不受此类限制的影响？如果不是，请展示此类限制的示例。

- 2. 在第7.3.1节的示例中，产品的真实FSM包含了所组合的每个程序的真实FSM的所有状态和动作。这是否总是成立？如果不是，请提供一个反例。





## 8 测试封闭系统

在本章中，我们介绍基于模型的测试。我们测试在第2章中描述的客户端/服务器实现，并揭示我们在那里讨论的缺陷。我们使用在第5章第5.6节中开发的模型程序生成测试套件并检查结果。我们介绍测试生成器工具otg和测试运行器工具etc，并展示如何编写测试驱动程序，将实现连接到etc工具。

在本章中，我们描述离线测试生成，即在运行测试之前生成测试套件。离线测试生成最适合可以完全探索的有限模型程序。在第12章中，我们介绍即时测试，即在测试执行过程中生成测试用例。即时测试是针对无法完全探索的“无限”模型程序的一个有吸引力的替代方案。

在本章中，我们测试封闭系统，其中测试人员控制每个操作。在第16章中，我们测试反应式系统，其中某些操作由环境调用。

### 8.1 离线测试生成

离线测试生成器otg探索模型程序以创建有限状态机（FSM），遍历FSM中的路径，并将路径保存到文件中以便稍后使用。路径定义了一组程序运行。该集合称为测试套件；集合中的每个运行是一个测试用例。稍后，实现可以在测试运行器的控制下执行测试套件。1

otg工具内置一个遍历算法。该算法消除所有通向死态的路径，然后使用邮差路线遍历剩余路径，该路线以最少步数覆盖FSM的整个图，至少访问每个状态并执行每个转换一次。

1 otg的完整命令参考见附录B.2。

与在此解释遍历算法不同，我们只展示结果。2 图8.1显示了由otg从第5章第5.6节开发的客户端/服务器契约模型程序生成的测试套件，其真实FSM在第7章图7.1中显示。此测试套件通过以下命令生成并存储在文件ContractTest.txt中：

```
otg /r:ClientServer.dll ClientServer.Factory.Create ^
/file:ContractTest.txt
```

此测试套件本身就是一个FSM；事实上，图8.1是由此mpv命令创建的：

```
mpv /testSuite:ContractTest.txt
```

从图8.1可以清楚地看出，测试套件描述了一组六个序列。每个序列是一个测试用例。etc工具可以解释测试套件文件的内容，并且当连接到实现时，可以执行和检查所有测试用例。

图8.1中的测试套件描述了许多相似的运行，因为它是从契约模型程序的真实FSM生成的，未使用任何场景控制。出于第7章第7.1节解释的原因，较小的测试套件在检测缺陷方面可能同样有效。

我们可以通过使用场景控制生成较小的测试套件。让我们从与第7章第7.3.3节开发的场景机组合的客户端/服务器契约模型程序生成一个测试套件。组合后的FSM如图7.15所示。此命令生成测试套件。

```
otg /r:ClientServer.dll ClientServer.Factory.Create ^
/fem:Scenario.txt ^
/file:ScenarioTest.txt
```

图8.2显示了生成的测试套件。只有一个运行，因为组合的FSM中的所有状态和转换都可以通过从初始状态到接受状态遍历单一路径来访问，包括FSM中间的每个循环（第7章图7.15）。

其他遍历算法也是可能的。除了邮差路线之外，基于模型的离线测试生成器有时还提供随机遍历、覆盖到接受状态（或其他有趣状态）的最短路径的遍历，或实现转换覆盖但对每个测试用例长度设置上限的遍历（与邮差路线相比，这会生成更多运行，但运行更短）。在撰写本文时，otg工具不提供其中任何功能，但可以使用建模库来编写自定义离线测试生成器。

![](img/7e12713effe728945bb223d2587b52e8_156_0.png)

图8.1. 客户端/服务器：从契约模型程序生成的测试套件。

### 8.2 轨迹和术语

为了编写将实现连接到测试运行器的测试驱动程序，您必须了解测试生成器编写的文件中如何表示测试套件。

![](img/7e12713effe728945bb223d2587b52e8_157_0.png)

图8.2. 客户端/服务器：使用场景控制生成的测试套件。

```
TestSuite(
  TestCase(
    ServerSocket(),
    ServerBind(),
    ServerListen(),
    ClientSocket(),
    ClientConnect(),
    ServerAccept(),
    ServerSend(double(*100)),
    ClientReceive_Start(),
    ClientReceive_Finish(double(*100)),
    ServerSend(double(*99.9)),
    ClientReceive_Start(),
    ClientReceive_Finish(double(*99.9)),
    ClientSend(),
    ServerReceive(),
    ClientClose(),
    ServerCloseConnection(),
    ServerClose()
  )
)
```

图8.3. 客户端/服务器：测试套件文件内容，显示带有术语的轨迹。

otg工具将测试套件保存在文本文件中。图8.3显示了ScenarioTest.txt的内容，它描述了具有一个测试用例的测试套件，其FSM在图8.2中显示。测试套件文件中的每个测试用例都是一个轨迹，即表示程序运行的文本。轨迹不是用C#代码表示的，尽管它类似于代码（将图8.3中的轨迹与第2章图2.10中的单元测试以及第5章第5.6.1节中我们编写的轨迹进行比较）。轨迹是一系列操作。每个操作都表示为一个术语，即工具用于表示操作的数据结构。术语的语法易于理解，但与C#方法调用的语法不同。工具使用术语是因为它们比程序文本更易于处理。您必须在测试驱动程序代码中使用术语。

操作与方法调用不完全相同。图8.3中的大多数操作对应于方法调用，但并非全部。例如，每个客户端Receive方法调用对应于两个操作：

```
ClientReceive_Start(),
ClientReceive_Finish(double(*100)),
```

第一个操作称为启动操作，即方法调用。第二个操作称为完成操作，即方法返回，包括模型程序计算的预期返回值，该值出现在术语的括号中。这对操作称为拆分操作。任何具有输出（返回值或C# out或byref参数）的操作方法都必须建模为拆分操作。您不需要在模型程序中编码这两个操作；工具会自动从每个具有输出的操作方法创建拆分操作（使用mpv选项combineActions以显示每对中的两个操作）。

有必要分别建模这两个操作，因为实现可能不会执行完成操作。启动操作是可控的；测试驱动程序始终可以导致实现执行方法调用。但是完成操作是可观察的；测试驱动程序只能等待方法返回。如果实现崩溃或挂起，方法将不会返回，完成操作也不会发生。测试运行器将这些指示为失败。

没有输出且不是拆分操作的操作称为原子操作。操作与方法调用不完全相同，并且（例如，使用拆分操作时）方法调用和操作之间不总是存在一对一的关系。因此，我们必须区分方法名和操作符号，即操作的名称。库和工具的默认行为是自动从方法名推导操作符号，但您也可以在操作属性中分配自己的操作符号（附录A）。模型程序使用的整个操作符号集合称为其操作词汇表或简称词汇表。

### 8.3 测试驱动程序

测试驱动程序是使测试运行器能够执行实现的代码。您必须为每个实现编写测试驱动程序。图8.4和8.5显示了将客户端/服务器实现连接到etc工具的测试驱动程序。实现出现在第2章，图2.3–2.5。

您可以编写驱动程序以适应模型和实现之间的差异。图8.4和8.5中的驱动程序驱动一个套接字为对象的实现，但在模型中它们是静态变量。尽管库和工具使用.NET，但您可以为不使用.NET的实现编写驱动程序。

在与实现相同的命名空间中编写测试驱动程序。测试驱动程序实现建模库的IStepper接口，因此我们经常将测试驱动程序称为步进器；它“逐步”使实现通过每个测试用例的操作。要实现IStepper接口，您必须编写两个方法，Reset和DoAction。步进器还必须提供一个返回步进器对象的工厂方法。

Reset方法在每个测试用例后执行，以将实现重置为其初始状态。





using System;
using NModel.Conformance;
using NModel.Terms;

namespace ClientServerImpl
{
    public class Stepper : IStepper
    {
        const int port = 8000;
        const string host = "127.0.0.1"; // localhost

        Server s = new Server();
        Client c = new Client();

        public Action DoAction(Action action)
        {
            switch (action.Name)
            {
                case("Testes"): return null; // first action in test seq.

                case("ServerSocket"):
                    s.Socket(); return null;
                case("ServerBind"):
                    s.Bind(host, port); return null;
                case("ServerListen"):
                    s.Listen(); return null;
                case("ServerAccept"):
                    s.Accept(); return null;
                case("ServerReceive"):
                    s.Receive(); return null;

                case("ServerSend"):
                    // s.Send sends a double, not a string
                    s.Send((double)action[0]);
                    return null;
                case("ServerCloseConnection"):
                    s.CloseConnection(); return null;
                case("ServerClose"):
                    s.Close(); return null;
            }
            // continued ...
        }
    }
}

图 8.4. 客户端/服务器：测试驱动程序（步进器）（1）。

// ... continued

case("*ClientSocket*"):
    c.Socket(); return null;
    case("*ClientConnect*"):
    c.Connect(host,port); return null;
    case("*ClientSend*"):
    c.Send("T"); return null;
    case("*ClientReceive_start*"):
    // c.Receive returns a double, not a string
    return Action.Create("*ClientReceive_Finish*", c.Receive());
    case("*ClientClose*"):
    c.Close(); return null;

    default: throw new Exception("Unexpected action " + action);
    }
}

public void Reset()
{
    s = new Server();
    c = new Client();
}

// Factory method
public static IStepper Create()
{
    return new Stepper();
}
}
}

图 8.5. 客户端/服务器：测试驱动程序（步进器）（2）。

DoAction 方法是测试驱动程序的核心。它调用实现的可控操作，监控实现的可观察操作，收集实现的输出，并根据模型检查实现。

要调用每个可控操作，测试运行器向 DoAction 传递表示该操作的术语。DoAction 中为每个操作符号都有一个 case 分支。case 分支中的代码会调用实现中的相应方法。在操作没有输出的简单情况下，DoAction 返回 null。

图 8.4 中的一个示例是 `DoAction` 处理服务器 `Bind` 操作的情况。在此处，套接字 `s` 以及 `host` 和 `port` 已在步进器中声明并赋值。

```
case("ServerBind"):
    s.Bind(host, port);
    return null;
```

这是一个更复杂的案例，`DoAction` 在其中处理服务器的 `Send` 操作。此代码使用索引器表达式 `a[0]` 从操作术语中提取参数，将其强制转换为 `double`，并将其传递给实现。建模库通过 `C# indexer` 提供操作参数，该索引器通过下标访问元素。（附录 A.3 解释了这一点以及用于处理操作术语的其他设施。）

```
case("ServerSend"):
    // s.Send sends a double, not a string
    s.Send((double) action[0]);
    return null;
```

最复杂的情况出现在存在拆分操作（即具有输出）时。测试运行器向 `DoAction` 传递表示启动操作的术语。`DoAction` 调用实现中的相应方法。当该方法返回时，`DoAction` 收集输出，使用 `Action.Create` 构建表示完成操作的术语，并将完成操作返回给测试运行器。下面是一个示例，即 `DoAction` 处理客户端 `Receive` 操作的情况：

```
case("ClientReceive_Start"):
    // c.Receive returns a double, not a string
    return Action.Create("ClientReceive_Finish", c.Receive());
```

`DoAction` 代码还可以读取实现状态变量，并将它们的值包含在完成操作的术语中。要利用此信息，模型的相应操作方法必须通过 `out` 参数返回模型状态变量的值。

如果 `DoAction` 返回的完成操作与模型程序生成的完成操作不匹配，测试运行器会指示测试失败（例如，如果实现返回的值与模型程序计算的值不同）。也就是说，模型程序充当测试判据。

如果 `DoAction` 抛出异常，测试运行器也会指示测试失败。因此，`DoAction` 通常不处理由实现抛出的异常。

将步进器编译为库。在编译中引用实现：

```
csc -t:library -out:Stepper.dll ^
/r:Server.dll /r:Client.dll ^
/r:"%DEVPATH%\\Model.dll" ^
Stepper.cs
```

## 8.4 测试执行

要执行测试套件，请调用测试运行器工具 ct，指定步进器和测试套件。无需命名模型程序；从模型程序所需的所有信息已在测试套件中表示。此命令执行从契约模型程序生成的测试套件（图 8.1）。³

```
ct /r:Stepper.dll
/iut:ClientServerImpl.Stepper.Create /testSuite:ContractTest.txt
```

执行此命令时，所有测试均成功：

```
TestResult(0, Verdict("Success"), "",
Trace(
    Test(0,
        ServerSocket(),
        ... etc.
        ClientClose()
    )
)
...
...
TestResult(5, Verdict("Success"), "",
...
)
```

接下来，我们执行由客户端/服务器契约模型程序与场景机组合生成的测试套件（图 8.2）：

```
ct /r:Stepper.dll /iut:ClientServerImpl.Stepper.Create ^
/testSuite:ScenarioTest.txt
```

执行此命令时，测试失败：

```
TestResult(0, Verdict("Failure"),
"Action 'ClientReceive_Finish(double (\"99\"))' not enabled in the model",
Unexpected return value of finish action expected:
ClientReceive_Finish(double "99.9")
Trace{
Test(0),
ServerSocket(),
ServerBind(),
ServerListen(),
ClientSocket(),
ClientConnect(),
ClientConnect(),
ServerAccept(),
ServerSend(double ("100")),
ClientReceive_Start(),
ClientReceive_Finish(double ("100")),
ServerSend(double ("99.9")),
ClientReceive_Start(),
ClientReceive_Finish(double ("99"))
}
)
```

输出显示了实际测试运行中经过失败操作的跟踪（与图 8.3 中测试用例的跟踪进行比较）。该消息表明，此测试失败是因为最后一个完成操作中的返回值 99 与模型程序计算并存储在测试用例中的预期返回值 99.9 不相同。

## 8.5 离线测试的局限性

第一个测试套件中的五个测试用例均通过；它们未揭示我们在第 2 章第 2.10 节中讨论过的实现缺陷。请回顾，该缺陷会在服务器向客户端发送超过四个字符（例如 "100.0"）后导致失败，但只有当客户端在接收到第一个包含四个字符的消息后接收到消息时才会失败。至少必须发送和接收两条消息才能暴露缺陷（其中第一条消息包含超过四个字符）。第一个测试套件中的每个测试用例仅发送和接收一条消息，因此无法暴露缺陷。

第二个测试套件中的单个测试用例确实暴露了缺陷，因为发送和接收了两条消息，且第一条消息包含超过四个字符。

![](img/7e12713effe728945bb223d2587b52e8_165_0.png)

图 8.6. 转换覆盖率与路径覆盖率。

每个测试用例发送的消息数量是离线测试生成器工具 otg 所使用的遍历算法的结果。邮差路线算法实现了完全的 _转换覆盖率_：FSM 中的每个转换至少被遍历一次。邮差路线是 _最小的_：测试套件中的转换总数是实现转换覆盖率所需的最小值；如果可能，该算法避免多次遍历同一转换。这解释了图 8.1 和 8.2 中显示的测试套件的形状。（在第二个测试套件中，较长的消息恰好先被发送纯属运气。）

这些示例证实，最小转换覆盖率不足以暴露某些缺陷。请考虑图 8.6 中的简单示例。最小转换覆盖率将生成两个测试用例：A(), B(), C() 和 A(), D()。假设是模型状态确实决定了行为；无需覆盖每条路径；D() 不会受到其前面 B() 的影响。如果实现具有模型中未表示的 _隐藏状态_，则此假设可能是错误的。在这种情况下，我们还应尝试一定程度的路径覆盖，同时测试路径 A(), B(), D()，甚至可能是 A(), B(), B(), D()。在我们的客户端/服务器实现中，隐藏状态是客户端的接收缓冲区。

这些是最小转换覆盖率的局限性，但离线测试生成的普遍局限性。我们可以想象一个具有更彻底遍历算法的离线测试生成器。但是，离线测试要求必须预先计算整个测试套件，这一要求不利于彻底的覆盖。此外，根本无法探索许多“无限”模型程序的真实 FSM。而且，当实现表现出非确定性时，计算可能永远不会被遍历的路径是浪费的。出于这些原因，工具强调即时测试，即在测试执行过程中计算测试。与 otg 工具内置的有限遍历算法选择（编写时只有一个）形成对比，ct 工具为测试人员提供了丰富的机会来编程他们自己的即时测试策略，我们将在第 12 章和第 16 章中看到。

## 8.6 练习

- 1. 为你在第 5 章问题中编写的三个新闻阅读器实现编写一个步进器。从新闻阅读器模型程序生成一个测试套件



在第5章中，并在所有三个实现上执行它（正确的一个和两个有缺陷的）。

- 2. 为新闻读者编写另一个模型程序、实现和步进器，其中每个操作在退出时返回页面状态变量的值。编写步进器以检查返回值。制作带有与第5章练习3和4中相同两个缺陷的此实现版本。从模型程序生成测试套件。在所有三个实现上执行测试套件。缺陷是否在测试套件执行过程中更早被揭示？

- 3. 为新闻读者编写另一个模型程序、实现和步进器，其中每个操作在退出时将所有三个状态变量的值作为 C# out 参数返回。编写步进器以检查 out 参数。制作带有与第5章练习3和4中相同两个缺陷的此实现版本。从模型程序生成测试套件。在所有三个实现上执行测试套件。缺陷是否在测试套件执行过程中更早被揭示？

- 4. 从你为第5章练习5编写的反应系统模型程序的修订版本（不含不安全状态或死状态）生成测试套件。在来自第3章的实现（含不安全状态和死状态）以及你为第3章练习3编写的修订实现（不含不安全状态和死状态）上执行此测试套件。

- 5. 你能将 ct 用作单元测试工具，作为 NUnit 的替代品吗？如何操作？什么将对应于测试和测试夹具？

## 9 进一步阅读

基于守护更新规则（或类似事物）的建模语言有很多，包括 Alloy（Jackson，2006）、ASMs（Gurevich，1995；Börger 和 Stärk，2003）、B（Abrial，1996）、Promela（Holzmann，2004）、TLA（Lamport，2002）、Unity（Chandy 和 Misra，1988）、VDM（Fitzgerald 和 Larsen，1998）以及 Z（Woodcock 和 Loomes，1989；Spivey，1992；Davies 和 Woodcock，1996；Jacky，1997）。这些语言中的案例研究展示了如何以类似于我们的建模风格描述不同类型的系统。

本书中描述的建模库和工具的直接前身是 AsmL 语言和 AsmL-T 工具（Barnett 等人，2003），最近则是 Spec# 语言和 Spec Explorer 工具（Veanes 等人，即将出版；Campbell 等人，2005a）。Spec Explorer 的开发仍在继续。

Peled（2001）介绍了一种与我们类似的穷尽探索算法。Grieskamp 等人（2002）描述了一种更复杂的探索算法。

探索与模型检查有一些相似之处，模型检查也会生成并探索有限状态机（FSM），但通常强调验证（或提供反例）以时态逻辑公式表示的属性。这与我们对时态属性的检查相似，但我们使用 FSM 而不是公式来表示它们。模型检查最初由 Clarke 等人（1986）在一篇经典论文中描述，后来在一篇综述文章（Clarke 等人，1994）和一本书（Clarke 等人，1999）中描述。Peled（2001）和 Holzmann（2004）的书中描述了一些其他模型检查器。

模型程序的组合是构建正则语言交集的有限自动机的推广。例如，参见 Hopcroft 和 Ullman（1979）第 59–60 页定理 3.3 之后的讨论。

关于测试的经典著作由 Myers（1979）、Myers 等人（2004）和 Beizer（1984, 1990）编写。Preston（1996）调查并收集了一些早期论文，这些论文涉及我们现在称为基于模型的测试的内容。Binder（1999）为面向对象程序增加了特别考虑。Kaner 等人（1993）强调桌面应用程序测试的实践性，包括业务考虑。Peled（2001）也讨论了测试。所有这些书籍都有截至其出版日期的详尽参考书目。

Lee 和 Yannakakis（1996）的综述文章讨论了从 FSM 生成测试，包括邮差路线。Peled（2001）也讨论了邮差路线。Thimbleby（2003）介绍了邮差路线的完整实现。

# 第三部分

## 具有复杂状态的系统

## 10 建模具有结构化状态的系统

在前面的章节中，我们看到可以将模型程序穷尽探索为其对应的有限状态机。在本章中，我们将展示模型程序的概念如何覆盖更大的、甚至无限的状态和转换数量。

### 10.1 “无限”模型程序

要理解这一点，我们可以将整数和字符串等数据类型引入我们的模型程序。与到目前为止我们考虑过的数据类型不同，数字和字符串来自非常大的，甚至无限的域。

```
namespace Counter1
{
    static class Contract
    {
        static int counter = 0;

        [Action]
        static void Increment() { counter = counter + 1; }

        [Action]
        static void Decrement() { counter = counter - 1; }
    }
}
```

这里有趣的是，即使只有两个操作且没有参数，状态的数量也可能无限增长，或者至少没有计算上可行的限制。

这种模型程序是 *有限分支* 的。换句话说，每个状态中只有有限数量的可用转换。如示例所示，即使是有限分支模型也可能具有计算上不可行的状态数量。我们将在第11章中展示如何调整我们的分析技术以适应这种情况。在本章中，我们将重点介绍如何编写能够从更丰富的结构化数据类型的描述能力中受益的模型程序。

也有可能编写不是有限分支的模型程序。令人惊讶的是，这不一定意味着状态数量是无界的。例如，这里是一个只有五个状态但具有（计算上）无限分支的模型程序：

```
namespace Counter2
{
    static class Contract
    {
        static int counter = 0;

        [Action]
        static void ModularIncrement(int x)
        {
            counter = (counter + x) % 5;
        }
    }
}
```

此模型程序是无限分支的，因为在每个状态中，参数 x 都有“无限”（非常大）数量的整数值。只有五个状态，因为本示例中的模运算符 % 将计数器限制为五个值。

前两个示例说明了模型程序与有限状态机（FSM）之间的主要区别之一。FSM 始终具有有限数量的状态和转换，而模型程序可能表示具有无界数量的状态和转换的系统。

你可以通过类比来理解这一区别。考虑字符串数组类型 `string[]` 与字符串枚举器 `IEnumerable<string>` 之间的关系。从概念上讲，这两种类型相似，但字符串数组是一种有限类型，提供 `Length` 操作和随机索引访问。另一方面，枚举器具有更有限的接口，不支持查询元素数量或随机访问。相反，枚举器允许你获取枚举中的第一个元素，然后依次获取每个后续元素。枚举器中的元素数量没有必须是有限的要求。

同样，FSM 的数据结构提供允许你查询状态和转换数量的操作。相比之下，模型程序具有更有限的接口。模型程序允许你获取初始状态并生成带你进入后续状态的转换。与枚举器一样，你无法在不逐步探索的情况下找出模型程序有多少个状态。

具有大量状态和转换的模型程序不仅仅是理论上的好奇心。使用具有大域的值（如字符串和整数）被证明对于建模现实世界系统非常有用。int 和 string 等数据类型提供了描述能力。我们将在本章后面通过一个示例看到这一点。目前，让我们回顾一下编写模型程序时可以使用的数据类型。

### 10.2 模型程序的类型

你只能在与我们描述的工具配合使用的模型程序中，为状态变量和操作参数使用某些类型。这是必要的，因为使用这些工具进行探索只能在状态变量属于这些类型时才能确定两个状态是否相等。

以下 .NET 提供的类型可用于状态变量和操作参数：bool、byte、char、double、float、int、long、short、string 以及模型程序定义的任何枚举类型。

除这些内置类型外，你还可以使用本章其余部分描述的结构化类型和集合类型，以及我们将在后面第 15.2 节中介绍的对象类型。

### 10.3 复合值

用字符串和整数扩展我们的模型程序不会改变我们进行状态比较的方式。与前面的章节一样，如果两个状态的变量包含相同的值，则它们相等。字符串数据类型与此种相等性兼容：如果两个字符串包含相同的字符，则它们相等。两个字符串是否共享内存中的同一位置在询问它们是否相等时无关紧要。这种相等性称为结构相等性。它是状态比较中重要的相等性类型。

1 出于本章的目的，我们使用模型程序一词来指代用 C# 源代码编写、编译为 .NET 程序集并作为 LibraryModelProgram 数据类型加载的模型程序。MOnkey 包允许扩展者实现其他无需依赖 .NET 类型进行内部状态的模型程序。

2 建模框架提供了一个名为 TabstractValue 的接口，用于扩展模型程序中允许的类型范围。这在 MOnkey 包中有文档记录。大多数用户不需要进行这种扩展。创建 CompoundValue 的子类是添加数据类型的最简单方法。





结构相等性可以与*引用相等性*相对比，当两个对象占据计算机内存中的同一位置时，它们被视为相等。在面向对象编程语言中，引用相等性是默认行为。然而，结构相等性可以由实现显式提供。例如，.NET 语言中的 `string` 类型提供结构相等性。

有时我们希望使用超出内置值类型范围的数据结构。³ 我们可以通过自定义数据类型来实现这一点。但为了保持状态比较这一可取属性，我们需要使用具有结构相等性的自定义数据类型。

C# 语言提供了一个关键字 `struct`，可用于声明具有结构相等性的数据类型。这里存在一些技术限制——例如，C# 结构体在内存中必须具有固定长度。NModel 框架使用类而不是结构体来实现结构数据类型。

为了使状态相等性定义明确，我们使用*复合值*。复合值是通过其使用结构相等性以及处理可变长度和树形结构数据（而不仅仅是固定大小记录）的能力来区分的数据类型。

NModel 建模框架包含一种机制，使使用名为 `CompoundValue` 的内置基类定义自定义结构类型变得容易。这种数据类型是构建多种结构化数据值的有用基础模块。

For example, a binary tree of integers could be defined in this way:

```
class IntTree : CompoundValue
{
    public readonly int value;
    public readonly IntTree left;
    public readonly IntTree right;

    public IntTree(int value, IntTree left, IntTree right)
    {
        this.value = value;
        this.left = left;
        this.right = right;
    }
}
```

派生自 `CompoundValue` 的类型的所有字段都必须标记为 `readonly`。这是因为结构数据类型是不可变值，类似于字符串和整数。

³ 从 .NET 术语的严格意义上讲，字符串类型并不是值类型，但为简化起见，我们将使用该术语，因为字符串是不可变的且使用结构相等性。我们忽略值是否在堆栈上分配的问题。

值的数据字段不是像典型类类型实例那样的可变内存位置。

请注意，复合值虽然可以是树形结构，但按构造不允许包含循环引用。

`CompoundValue` 基类提供结构相等性、哈希编码以及建模框架所需的几项其他服务所需的必要支持。

NModel 框架将多种复合值系列作为内置类型包含在内。这些类型在附录 A 和 NModel 包本身中有文档记录。这些类型在软件模型中经常使用。在以下章节中，我们将描述这些用于集合、映射、序列、多重集、对和三元组的内置类型。所有这些内置类型都是不可变值类型，类似于字符串类型。如果你能使用字符串进行编程，你应该能够掌握建模集合类型。

#### 10.3.1 集合

集合是不同元素的无序集合。集合是不可变值，但你可以通过并集和交集等操作构建新集合，就像你可以通过连接构建 .NET 字符串值一样。附录 A.2.2 提供了 NModel 库提供的集合操作列表。

你会发现，在许多建模示例中，无序的集合优于有序序列，因为它们减少了设计分析和测试必须考虑的状态数量。使用集合的状态比使用序列等有序数据结构的状态更抽象。

包含相同元素的两个集合是相等的，无论其元素添加的顺序如何。另一方面，如果序列的元素出现顺序不同，则它们不相等。

例如，考虑一个网络模型，其中有些客户端正在与服务器通信。客户端可以随时加入和离开会话。如果服务器状态模型使用集合来跟踪活动客户端，那么客户端到达的顺序将无关紧要。这是一个有用的抽象，尤其是当系统的任何操作都不依赖于客户端进入的顺序时。

```csharp
static Set<string> clients = Set<string>.EmptySet;

[Action]
static void AddClient(string client)
{
    clients = clients.Add(client);
}

[Action]
static void RemoveClient(string client)
{
    clients = clients.Remove(client);
}
```

此模型程序展示了集合的基本操作。表达式 `Set<string>.EmptySet` 是表示空字符串集合的一种方式。这类似于 .NET 框架提供的返回空字符串的表达式 `string.Empty`。我们说“the”空字符串，因为所有空字符串都相等。4 认为只有一个空字符串值是有用的，就像 0 或 1 只有一个值一样。同样，也只有一个空字符串集合。

我们应该指出，在 NModel 提供的集合实现中，值 `Set<string>.EmptySet` 和 `Set<int>.EmptySet` 不相等。你可以将每个集合视为基于尖括号内类型参数的一个子集。即使对于子类型也是如此：类型 `Set<object>` 和 `Set<int>` 的值永远不相等，即使它们包含相同的元素。

另一个需要指出的是，Add 和 Remove 操作返回新的集合值。这是因为集合值（如 .NET 字符串）是不可变的。无法更改它们的值。但是，我们可以使用添加或删除元素后产生的新值来更新状态变量：

```
clients = clients.Add(client);
```

如果你探索上面所示的客户端/服务器系统模型程序，你会注意到以下两个跟踪导致相同的最终状态：

| 跟踪 1 | 跟踪 2 |
|---------|---------|
| AddClient("alice") | AddClient("bob") |
| AddClient("bob") | AddClient("alice") |

建模复杂状态通常需要像集合这样的数学数据结构。在顺序无关紧要时使用集合，可以大幅减少设计分析和测试必须考虑的状态数量。集合是经验丰富的软件建模师的基本工具。它们出现非常频繁。

### 创建集合

创建集合的最简单方法是在构造函数中列出其元素。参数出现的顺序无关紧要，重复项将被忽略：

4 当我们使用“相等”一词时，是指 Object.Equals 方法意义上的相等。

```
Set<string> cities = new Set<string>("Athens", "Rome", "Athens",
"Paris", "New York", "Seattle");
Assert.AreEqual(cities.Count, 5);
```

你也可以从 IEnumerable 对象创建集合。许多 .NET 数据类型通过 IEnumerable 支持枚举，这可以充当建模使用的数据类型与系统数据类型之间的接口。以下是一个示例：

```
static Set<string> ConvertToSet(IEnumerable<string> list)
{
    return new Set<string>(list);
}
```

枚举中元素的顺序无关紧要，重复元素将被忽略。
请注意，集合本身实现了 IEnumerable 接口，因此可以迭代使用：

```
static int CountOdd(Set<int> s)
{
    int result = 0;
    foreach (int i in s)
    if (i % 2 == 1) result += 1;
    return result;
}
```

你可以预期对集合的迭代将以任意顺序进行。

### 集合属性和查询

为集合定义了几个属性。你可以使用 IsEmpty 来确定集合是否没有元素。Count 属性返回集合中包含的元素数量。

你可以使用 Contains 方法来查看给定元素是否在集合中。

```
Set<string> cities = new Set<string>("Athens", "Rome", "Athens");
Assert.IsFalse(cities.IsEmpty);
Assert.AreEqual(cities.Count, 2);
Assert.IsTrue(cities.Contains("Rome"));
Assert.IsFalse(cities.Contains("New York"));
```





## 并集、交集和差集

任何相同类型的两个集合都可以通过并集、交集和差集进行组合。并集生成包含所有元素的集合。交集是两个集合共享的元素的集合。差集是第一个集合中而第二个集合中不存在的元素的集合。

```
Set<int> s1 = new Set<int>(1, 2, 3, 4, 5, 6);
Set<int> s2 = new Set<int>(1, 3, 5, 7, 9, 11);
Set<int> s3 = s1.Union(s2);
Set<int> s4 = s1.Intersect(s2);
Set<int> s5 = s1.Difference(s2);
Assert.AreEqual(s3, new Set<int>(1, 2, 3, 4, 5, 6, 7, 9, 11));
Assert.AreEqual(s4, new Set<int>(1, 3, 5));
Assert.AreEqual(s5, new Set<int>(2, 4, 6));
```

你可以将并集写作 +，交集写作 *，差集写作 -。

```
Set<int> s1 = new Set<int>(1, 2, 3, 4, 5, 6);
Set<int> s2 = new Set<int>(1, 3, 5, 7, 9, 11);
Set<int> s3 = s1 + s2;
Set<int> s4 = s1 * s2;
Set<int> s5 = s1 - s2;
Assert.AreEqual(s3, new Set<int>(11, 3, 2, 9, 6, 5, 7, 4, 1));
Assert.AreEqual(s4, new Set<int>(3, 1, 5));
Assert.AreEqual(s5, new Set<int>(6, 4, 2));
```

### 10.3.2 映射

映射将唯一键与值关联。这与 .NET Dictionary 类型类似，不同之处在于映射是不可变值。添加和删除元素的操作会生成新映射，而不是对作为参数传入的映射进行更改。

映射与 .NET 字典类型之间的另一个区别是结构相等性。如果两个相同类型的映射包含相同的键/值对，则它们相等。.NET 中的字典使用引用相等性而非结构相等性。

此外，与 .NET 字典类型不同，null 值可以用作映射中的键。

附录 A.2.3 提供了 NModel 库提供的映射操作列表。映射常出现于具有结构化状态的模型中。映射可用于表示动态函数，或系统运行期间演变的键/值关系。例如，服务器可能有一个操作，为其活动客户端分配整数优先级：

```
static Map<string, int> priority = Map<string, int>.EmptyMap;
```

```
[Action]
static void SetPriority(string client, int p)
{
    priority = priority.Override(client, p);
}
```

Override 方法通过替换键/值对生成一个新映射。如果作为参数传入的键不在映射中，则会添加一个新的键/值对。在此示例中，我们将变量 priority 设置为包含新映射的值。

### 创建映射

如果你的映射包含五个或更少的键/值对，可以使用一个接受键和值作为参数的映射构造函数：

```
Map<string, int> cityId = new Map<string, int>("Athens", 1, "Rome", 2,
    "Paris", 3, "New York", 4);
Assert.AreEqual(cityId["Paris"], 3);
```

构建映射的常见方法是从空映射开始，以编程方式添加元素：

```
Map<int, string> idCity = Map<int, string>.EmptyMap;
string[] cities =
    new string[] { "Athens", "Rome", "Paris", "New York" };
for (int i = 0; i < cities.Length; i += 1)
    idCity = idCity.Add(i + 100, cities[i]);
Assert.AreEqual(idCity[102], "Paris");
```

### 映射查找操作

映射的查找操作与 .NET 字典的查找操作非常相似。
如果你需要查找键的值，可以使用 C# 索引器语法：

```
Map<string, string> cityState =
    new Map<string, string> { "Athens", "GA", "Paris", "TX" };
Assert.AreEqual(cityState["Paris"], "TX");
```

如果请求的键不在映射中，将抛出异常。通常，你会希望在查找之前使用 ContainsKey 方法检查键是否在映射中。

你可以使用 TryGetValue 将 ContainsKey 检查和查找合并为单个操作。

```
static string LookupState(string city)
{
    Map<string, string> cityState =
        new Map<string, string>("Athens", "GA", "Paris", "TX");
    string state;
    return (cityState.TryGetValue(city, out state) ? state
        : "Unknown state");
}
```

### 遍历映射

映射支持通过键、值或键/值对进行迭代：

```
Map<string, int> cityLength =
    new Map<string, int>("Athens", 6, "Paris", 5);

foreach(string city in cityLength.Keys) /* ... */

foreach(int length in cityLength.Values) /* ... */

foreach(Pair<string, int> keyValuePair in cityLength) /* ... */
```

Keys 和 Values 属性返回集合。这意味着在遍历映射的值时，与多个键关联的值只会遇到一次。Pair 数据类型在 10.3.6 节中描述。

## 10.3.3 序列

序列是（可能重复）元素的有序集合。这与 .NET List 类型类似，不同之处在于序列是不可变值。添加和删除元素的操作会生成新序列，而不是对作为参数传入的序列进行更改。

序列与 .NET 列表类型之间的另一个区别是结构相等性。如果两个序列包含相同的元素且顺序相同，则它们相等。.NET 中的列表使用引用相等性而非结构相等性。

附录 A.2.4 提供了 NModel 库提供的序列操作参考。

序列出现在基于顺序区分元素很重要的模型中。例如，你可以使用序列来模拟带有 Push 和 Pop 操作的可变长度栈（LIFO）：

```
static class Stack
{
    static Sequence<int> contents = Sequence<int>.EmptySequence;

    [Action]
    static void Push(int value)
    {
        contents = contents.AddFirst(value);
    }

    static bool PopEnabled() { return !contents.IsEmpty; }

    [Action]
    static int Pop()
    {
        int result = contents.Head;
        contents = contents.Tail;
        return result;
    }
}
```

在此示例中，顺序很重要：Pop 必须生成最近一次 Push 操作给出的值。

### 创建序列

你可以通过将元素作为参数列给构造函数来创建序列：

```
Sequence<string> ratings = new Sequence<string>("Poor", "Average",
"Excellent")
```

你也可以从空序列开始，以编程方式向开头或结尾添加元素：

```
Sequence<int> squares = Sequence<int>.EmptySequence;
for(int i = 0; i < 5; i++)
    squares = squares.AddLast(i * i);
```

你可以从任何支持 IEnumerable 的值构造序列：

```
static Sequence<string> ConvertToSequence(IEnumerable<string> list)
{
    return new Sequence<string>(list);
}
```

### 序列查询

你可以使用 Head 和 Last 属性访问序列的第一个和最后一个元素。

除第一个元素外的所有元素的子序列是 Tail。除最后一个元素外的所有元素的子序列是序列的 Front。

```
Sequence<int> squares = new Sequence<int>(0, 1, 4, 9, 16, 25, 36);
Assert.AreEqual(squares.Head, 0);
Assert.AreEqual(squares.Last, 36);
Assert.AreEqual(squares.Tail.Head, 1);
Assert.AreEqual(squares.Front.Last, 25);
Assert.AreEqual(squares.Tail.Tail.Head, 4);
```

序列还支持使用 C# 索引器进行随机访问。但是，如果你的主要访问模式是随机访问，则应考虑使用 ValueArray 类型而不是序列。

## 10.3.4 值数组

值数组是（可能重复）元素的有序集合。它与 .NET Array 类型类似，不同之处在于值数组是不可变的。与 .NET 数组不同，值数组使用结构相等性。

序列和值数组的相似之处，类似于 .NET 列表和数组的相似之处。换句话说，序列最适合列表式的迭代构建和访问。当随机访问是最常见的访问形式且不常增量添加元素时，值数组效果最好。

在大多数模型中，序列出现的频率高于值数组，尤其是在涉及少量元素时。值数组适用于需要大量随机访问的较大数据集。大多数模型不需要它们。

附录 A.2.5 列出了 NModel 库提供的值数组操作。

值数组是从 .NET 数组创建的：

```
string[] ratingsArr = new string[] { "Poor", "Average", "Excellent" };
ValueArray<string> ratings = new ValueArray<string>(ratingsArr);
Assert.AreEqual(ratings[2], "Excellent");
```

通过 C# 索引器支持随机访问。





### 10.3.5 包或多重集

包（或称多重集）是可能包含重复元素的无序集合。与集合不同，一个元素可以在包中出现多次。包是不可变值，但你可以通过并集和交集等操作构造新包。

附录 A.2.6 列出了 NModel 库提供的包操作。与集合一样，包是无序的。如果两个包包含相同元素且出现次数相同，则它们相等。给定元素的出现次数称为其重数。

包作为一种抽象序列顺序的方式很有用，同时仍允许重复值。

例如，你可以使用包来建模引用计数。在引用计数中，操作会根据引用数量跟踪元素是否可以被删除。

```
static class ReferenceCounting
{
    static Bag<string> references = Bag<string>.EmptyBag;
    static Set<string> allocated = Set<string>.EmptySet;

[Action]
static void AddReference(string obj)
{
    references = references.Add(obj);
    allocated = allocated.Add(obj);
}

static bool RemoveReferenceEnabled(string obj)
{
    return references.Contains(obj);
}

[Action]
static void RemoveReference(string obj)
{
    references = references.Remove(obj);
}

static bool DeleteObjectEnabled(string obj)
{
    return allocated.Contains(obj) && !references.Contains(obj);
}

[Action]
static void DeleteObject(string obj)
{
    references = references.Remove(obj);
}
}
```

如果你探索这个模型程序，会发现以下两个跟踪会导致相同的最终状态：

| 跟踪 1 | 跟踪 2 |
|---|---|
| AddReference("objA") | AddReference("objA") |
| RemoveReference("objA") | AddReference("objA") |
| AddReference("objA") | RemoveReference("objA") |
| RemoveReference("objA") | RemoveReference("objA") |
| DeleteObject("objA") | DeleteObject("objA") |

### 创建包

创建新包的最简单方法是在构造函数中列出元素。参数出现的顺序无关紧要，重复项将按其出现次数使用：

```
Bag<string> cities = new Bag<string>("Athens", "Rome", "Athens",
"Paris", "New York", "Seattle");
Assert.AreEqual(cities.Count, 6);
```

你也可以从 IEnumerable 对象创建包：

```
static Bag<string> ConvertToBag(IEnumerable<string> list)
{
    return new Bag<string>(list);
}
```

与集合一样，包实现了 IEnumerable 接口，因此可以进行迭代。如果一个元素在包中出现多次，迭代将多次包含它。如果你想访问包中找到的唯一值，可以使用 Keys 属性。

对包的迭代按任意顺序进行。

### 包属性和查询

包支持所有集合操作。这些操作的行为与集合类似，只是会尊重重数。例如，包的 `Union` 操作会将每个元素的重数相加。

包有一些集合上没有的操作。例如，你可以使用 `CountItem` 方法查找包中元素的重数。你可以使用 `CountUnique` 属性查找包中不同元素的数量。`Count` 属性返回元素总数，包括重复项。

### 10.3.6 对和三元组

_对_ 是包含两个元素的数据记录。对是具有结构相等性的不可变值。

```
Pair<int, string> nameId = new Pair<int, string>(1, "Alice");
Assert.AreEqual(nameId.First, 1);
Assert.AreEqual(nameId.Second, "Alice");
```

对的构造函数将配对值作为其参数。属性 `First` 和 `Second` 提供对对内容的访问。

_三元组_ 是包含三个元素的数据记录。与对一样，三元组是具有结构相等性的不可变值。

```
Triple<int, string, double> nameIdPay =
    new Triple<int, string, double>(1, "Alice", 2000.0);
Assert.AreEqual(nameIdPay.First, 1);
Assert.AreEqual(nameIdPay.Second, "Alice");
Assert.AreEqual(nameIdPay.Third, 2000.0);
```

三元组的构造函数将三个值作为其参数。属性 `First`、`Second` 和 `Third` 提供对数据记录内容的访问。

对和三元组与集合、映射、序列和包配合良好。例如，一组对表示一个 _二元关系_。二元关系在实体之间具有动态关系的系统中经常出现。

### 10.4 案例研究：修订控制系统

本节介绍了一个修订控制系统的案例研究，该系统使用了前几节中介绍的一些数据类型。

_修订控制系统_ 是一种分布式软件应用程序，帮助程序员在共同的代码基础上协作。每个用户编辑仓库中源文件的 _本地副本_。对本地副本所做的更改仅在用户提交更改时才会影响源代码的全局仓库。更改始终作为原子事务应用。

修订控制系统的一个重要功能是处理冲突，即两个用户对同一源文件进行了同时更新的情况。系统提供识别冲突并允许用户选择如何解决它们的操作。

在我们的案例研究中，我们没有模拟任何特定的修订控制系统；相反，我们抽象了典型修订控制系统中常见的功能。如果你想将模型与实现进行比较，你可能想查看作为开源提供的 Subversion 修订控制系统。

### 10.4.1 动作词汇

我们将修订控制系统视为具有以下用户动作词汇的模型程序：

- Synchronize 将给定客户端的本地副本更新为包含全局仓库中的最新修订。但是，更改的文件不会被覆盖；相反，它们将被标记为在提交前需要解决的冲突。
- Edit 表示客户端对仓库本地视图中的文件更改。
- Revert 撤销先前的编辑，将文件状态恢复为上次 Synchronize 操作的版本。
- Commit 将本地文件更改传播到全局仓库。
- Resolve 调和文件本地版本与另一用户对全局仓库所做的并行更改之间的冲突。在一组更改可以传播到全局仓库之前，必须解决所有带有冲突的文件。

服务器有两个动作，表示服务器对客户端提交更改请求的可能响应：

- MustResolve 在针对具有未解决文件冲突的客户端的 Commit 动作后发生。不会对全局仓库进行任何更改。
- CommitComplete 在更改已成功传播到仓库时发生。

以下是两个客户端示例会话的跟踪。

```
Synchronize("alice")
Edit("alice", "file1", Op("Add"))
Commit("alice")
CommitComplete("alice", 1)
Synchronize("bob")
Edit("bob", "file1", Op("Change"))
Edit("alice", "file1", Op("Change"))
Commit("alice")
CommitComplete("alice", 2)
Commit("bob")
MustResolve("bob", Set<string>("file1"))
Resolve("bob", "file1")
Commit("bob")
CommitComplete("bob", 3)
```

此跟踪显示了一个场景，其中客户端 alice 将名为 file1 的文件添加到仓库并提交她的更改。客户端 bob 与仓库同步并开始编辑 file1。与此同时，Alice 编辑 file1 并提交她的更改。

当客户端 bob 提交时，系统会告诉他有一个需要解决的冲突。他使用 Resolve 动作解决冲突并再次提交。系统用 CommitComplete 响应，表明更改已合并到仓库。仓库递增其全局修订号，并在 CommitComplete 动作中报告它。

### 10.4.2 状态和派生状态

我们引入了足够的状态，以准确确定系统的哪些跟踪是可能的，哪些不是。为了便于理解，我们可以将状态分为仓库的状态和仓库用户的状态。

### 全局版本

```
namespace RevisionControl
{
    partial static class Repository
    {
        public static int currentRevision = 0;
    }
}
```

在 C# 中，关键字 partial 可用于将类定义拆分为多个块。我们在此使用它来指示，由解释文本分隔的代码块都属于同一个类。

修订控制系统的状态包括全局版本号 currentRevision。这表示任何更改已提交到仓库的次数。





## 修订数据类型

在以下代码片段中，为简洁起见，我们将省略定义模型范围的 RevisionControl 命名空间声明，但可以假设其存在。

```
enum Op { Add, Delete, Change }

class Revision : CompoundValue
{
    public readonly Op op;
    public readonly int revisionNumber;

    public Revision(Op op, int revisionNumber)
    {
        this.op = op;
        this.revisionNumber = revisionNumber;
    }
}
```

枚举 Op 定义了修订控制系统提供的编辑操作类型。编辑可能包括添加文件、更改现有文件的内容或删除文件。

我们定义了一种新的复合值类型 Revision，它是一对值：一个操作和一个修订号，后者说明更改出现在仓库的哪个版本中。这使得仓库能够保留关于所有先前版本的准确信息。

## 仓库文件状态

仓库维护每个已进行修订的每文件记录。我们可以将更改列表建模为修订序列。更改数据库是一个将文件名关联到更改列表的映射。

```
partial static class Repository
{
    static Map<string, Sequence<Revision>> db =
        Map<string, Sequence<Revision>>.EmptyMap;
}
```

更改日志的第一个元素是最近的修订。

## 客户端状态

修订控制系统的客户端具有多个状态元素。由于这些是按客户端基础发生的，我们可以使用键为客户端名称的映射。

```
partial static class User
{
    static Map<string, int> version
        = Map<string, int>.EmptyMap;

    static Map<string, Map<string, Op>> revisions
        = Map<string, Map<string, Op>>.EmptyMap;

    static Map<string, Set<string>> conflicts
        = Map<string, Set<string>>.EmptyMap;

    static Set<string> commitPending = Set<string>.EmptySet;
}
```

version 状态变量记录与最近提交操作对应的全局仓库版本。这是一个按客户端的状态元素，因为客户端可能在不同时间与全局仓库同步。客户端获取仓库状态快照的能力是修订控制系统的重要功能。

revisions 状态变量记录每个客户端哪些文件包含该客户端的待处理编辑。值是文件名到当前编辑操作的映射。

conflicts 状态变量在将更改提交到数据库时使用。它包含具有版本冲突的文件集。此类文件必须在更改提交到仓库之前得到解决。

commitPending 状态变量记录客户端是否正在执行提交操作。当存在待处理的提交操作时，客户端操作被禁用。

## 派生状态

C# 模型程序包含多个派生状态元素。这些是查询状态但不更改状态的方法或属性。

```
partial static class User
{
    static bool CommitPending(string user)
    { return commitPending.Contains(user); }

    static bool IsUser(string user)
    {
        return version.ContainsKey(user);
    }

    static bool CanStep(string user)
    {
        return IsUser(user) && !CommitPending(user);
    }

    static Set<string> Users()
    {
        return version.Keys;
    }
}
```

CommitPending 方法说明给定用户是否正在等待 Commit 操作响应。

IsUser 方法确定作为其参数给出的字符串是否至少出现在一次 Synchronize 操作中。

CanStep 方法说明是否可以执行客户端操作 Commit、Resolve、Edit 和 Revert。如果用户已执行至少一次 checkout 操作且未等待待处理的提交操作，则为 true。

## Synchronize 操作

Synchronize 操作使客户端对仓库的视图与服务器保持同步。其实际效果是将客户端的版本号设置为等于仓库的修订号。

```
partial static class User
{
    static bool SynchronizeEnabled(string user)
    {
        return !CommitPending(user);
    }

    [Action]
    static void Synchronize(string user)
    {
        int newVersion = Repository.currentRevision;

        if (IsUser(user))
        {
            IdentifyConflicts(user, version[user]);
            version = version.Override(user, newVersion);
        }
        else
        {
            version = version.Add(user, newVersion);
            revisions = revisions.Add(user, Map<string, Op>.EmptyMap);
            conflicts = conflicts.Add(user, Set<string>.EmptySet);
        }
    }
}
```

Synchronize 可以在任何时间发生，除非给定用户存在待处理的提交操作。也可以为新用户使用 Synchronize。

Synchronize 操作可能在某些文件已被编辑但尚未提交到仓库后发生。如果仓库中文件的版本比已修改的版本更新（即更大），则会发生冲突。以下方法检查此类冲突。

```
partial static class User
{
    static void IdentifyConflicts(string user, int currentVersion)
    {
        Set<string> userConflicts = conflicts[user];
        foreach (Pair<string, Op> revision in revisions[user])
        {
            string file = revision.First;
            Op op = revision.Second;

            if (!userConflicts.Contains(file) &&
                currentVersion < Repository.FileVersion(file) &&
                Repository.FileExists(file, currentVersion) &&
                op != Op.Delete)
                userConflicts.Add(file);
        }
        conflicts = conflicts.Override(user, userConflicts);
    }
}
```

在检查冲突时，使用两个辅助方法来检测仓库是否已看到与客户端当前编辑版本冲突的更新。

FileVersion 方法返回给定文件最近一次检入的版本号：

```
partial static class Repository
{
    public static int FileVersion(string file)
    {
        Sequence<Revision> revisions;
        return (db.TryGetValue(file, out revisions) ?
            revisions.Head.revisionNumber : -1);
    }
}
```

FileExists 方法检查给定文件是否在仓库中，如果是，则检查该文件的最后操作是 Add 还是 Change。

```
partial static class Repository
{
    public static bool FileExists(string file, int version)
    {
        Sequence<Revision> revisions;
        if (db.TryGetValue(file, out revisions))
            foreach (Revision r in revisions)
                if (r.revisionNumber < version)
                    return (r.op == Op.Delete);
        return false;
    }
}
```

## Edit 操作

Edit 操作表示在客户端上创建的本地待处理更改。在发生 Commit 操作之前，编辑不会影响仓库的状态。

```
partial static class User
{
    static bool EditEnabled(string user, string file, Op op)
    {
        return (CanStep(user) &&
        !revisions[user].ContainsKey(file) &&
        (Repository.FileExists(file, version[user]) ?
        op != Op.Add : op == Op.Add));
    }

    [Action]
    static void Edit([Domain("Users")] string user, string file, Op op)
    {
        Map<string, Op> userRevisions = revisions[user];
        revisions = revisions.Override(user, userRevisions.Add(file,
         (op == Op.Delete ? Op.Delete : Op.Add)));
    }
}
```

## Revert 操作

可以使用 Revert 操作撤销编辑。这将客户端对给定文件的视图恢复为与最后一次更新（checkout）操作一致。

```
partial static class User
{
    static bool RevertEnabled(string user, string file)
    {
        return CanStep(user) && revisions[user].ContainsKey(file);
    }

    [Action]
    static void Revert([Domain("Users")] string user, string file)
    {
        revisions = revisions.Override(user,
        revisions[user].RemoveKey(file));
    }
}
```

## Commit 操作

Commit 操作开始记录客户端在全局仓库中所做编辑的过程。

```
partial static class User
{
    static bool CommitEnabled(string user)
    {
        return CanStep(user);
    }

    [Action]
    static void Commit([Domain("Users")] string user)
    {
        commitPending = commitPending.Add(user);
    }
}
```





IdentifyConflicts(user, version[user]);
    version = version.Override(user, Repository.currentRevision);
}
}

Commit 操作会检查更新冲突，并将用户标记为“pending”。这将允许两种可能的操作之一完成：MustResolve 和 CommitComplete。

## MustResolve 操作

客户端提交更改的请求只有在没有冲突时才能传播到仓库。

```
partial static class User
{
    static Set<Set<string>> ResolveSets()
    {
        Set<Set<string>> result = Set<Set<string>>.EmptySet;
        foreach (string user in Users())
        {
            if (commitPending.Contains(user))
            {
                Set<string> fileConflicts = FileConflicts(user);
                if (!fileConflicts.IsEmpty)
                    result = result.Add(fileConflicts);
            }
        }
        return result;
    }

    static Set<string> FileConflicts(string user)
    {
        Set<string> result = conflicts[user];

        foreach (Pair<string, Op> revision in revisions[user])
        {
            string file = revision.First;
            Op op = revision.Second;

            if (version[user] < Repository.FileVersion(file) &&
                Repository.FileExists(file) &&
                op != Op.Delete)
                result = result.Add(file);
        }
    }
}
return result;
}

static bool MustResolveEnabled(string user, Set<string> files)
{
    return IsUser(user) && CommitPending(user) &&
        !files.IsEmpty && Object.Equals(files,
            FileConflicts(user));
}

[Action]
static void MustResolve([Domain("Users")] string user,
    [Domain("ResolveSets")] Set<string> files)
{
    commitPending = commitPending.Remove(user);
    IdentifyConflicts(user, version(user));
    version = version.Override(user, Repository.currentRevision);
}
}
```

## Resolve 操作

Resolve 操作用于协调本地编辑的文件版本与服务器上并行更新之间的差异。当然，在模型中我们不处理文件的实际内容；相反，我们检查必须发生的条件，以便 resolve 操作能够执行。

```
partial static class User
{
    static bool ResolveEnabled(string user, string file)
    {
        return (CanStep(user) && conflicts[user].Contains(file));
    }

    [Action]
    static void Resolve([Domain("Users")] string user, string file)
    {
        Set<string> remainingFiles = conflicts[user].Remove(file);
        conflicts = conflicts.Override(user, remainingFiles);
    }
}
```

## CommitComplete 操作

如果 Commit 操作正在挂起且没有冲突，则仓库可以合并提议的更改。成功的更新由 CommitComplete 操作表示。

```
partial static class User
{
    static Set<int> NextVersion()
    {
        return new Set<int>(Repository.currentRevision,
            Repository.currentRevision + 1);
    }

    static bool CommitCompleteEnabled(string user, int newVersion)
    {
        return IsUser(user) && CommitPending(user)
            && conflicts(user).IsEmpty
            && newVersion == (revisions[user].IsEmpty
            ? Repository.currentRevision
            : (Repository.currentRevision + 1));
    }

    [Action]
    static void CommitComplete([Domain("Users*")] string user,
        [Domain("NextVersion*")] int newVersion)
    {
        Map<string, Op> userRevisions = revisions[user];

        version = version.Override(user, newVersion);
        revisions = revisions.Override(user, Map<string, Op>.EmptyMap);
        commitPending = commitPending.Remove(user);
        Repository.Commit(user, "Check in", userRevisions);
    }
}
```

在后续章节中，我们将展示如何使用修订控制系统的模型来预测行为。目前，让我们仅考虑一个场景。

如果你查看上面第 10.4.1 节中给出的场景，可能会注意到用户 bob 有其他解决冲突的方式。我们可以使用模型来枚举可能出现的结果。这些结果在图 10.1 中显示。该

![](img/7e12713effe728945bb223d2587b52e8_198_0.png)

图 10.1. 修订控制系统：解决。

图以场景中的 CommitComplete("alice", 2) 操作开始，并显示用户 bob 的所有可能完成情况。

## 10.5 练习

- 1. .NET 数组与 Sequence 有何不同之处？

- 2. 对象图是由值之间的关系产生的有向图，可能包含环。例如，面向对象程序中对象的实例字段表示一个对象图。如何使用本章描述的数据类型表示循环对象图？

- 3. 扩展仓库控制系统以考虑分支。分支将仓库的源文件划分为独立更新的分支。

## 11 分析具有复杂状态的系统

在第 6 章中，我们了解到一种称为探索的技术可以枚举有限模型程序的可能状态和转换。我们了解到探索如何将模型程序“展开”为相应的有限状态机。我们展示了有限状态机如何用于安全性和活性分析，以及用于生成覆盖所有模型行为的测试用例。

在第 7 章中，我们展示了将探索限制在感兴趣场景中的技术。这使我们可以选择要探索的行为方面，而不必始终考虑完整的可能性空间。

在本章中，我们将展示这些思想如何应用于具有更多（甚至无限）状态和转换数量的模型程序。我们还将介绍一些处理大型搜索空间的其他技术。阅读这些技术后，您甚至可能受到启发，发明一些属于自己的技术。

### 11.1 可探索的模型程序

如果每个操作参数的域都是“可枚举的”（可行地枚举所有值），则我们称模型程序是*可探索的*。¹ 您可能记得从第 10.1 节，模型程序可能以多种方式“庞大”。状态数量可能很大，或者转换数量可能很大，或者两者皆然。

考虑使用模块算法递增计数器的模型程序：

```
namespace Counter
{
    static class Contract
```
{
    static int counter = 0;

    [Action]
    static void ModularIncrement(int x)
    {
        counter = (counter + x) % 5;
    }
}
```

这个模型程序不可探索，因为参数 x 可能采取“无限”（非常大）数量的值。我们有时将这样的模型程序称为契约模型程序，因为它定义了系统的所有可能行为，即使这些行为太复杂，无法编码为有限状态机。事实上，许多契约模型程序都不可探索。

思考问题后，我们可能会说，仅使用五个输入值 0、1、2、3 和 4 来探索 Counter 模型程序就足够了。我们可以这样证明：这些值代表典型输入，并且在检查逻辑后，我们发现其他值不会产生额外的状态。

如果我们愿意以这种方式限制分析范围，则可以使用在第 81 页介绍的 Domain 特性来创建一个分支有限的模型程序：

```
namespace Counter
{
    static class Contract
    {
        static int counter = 0;

        static readonly Set<int> inputs = new Set<int>(0, 1, 2, 3, 4);

        [Action]
        static void ModularIncrement([Domain("inputs")] int x)
        {
            counter = (counter + x) % 5;
        }
    }
}
```

添加 Domain 特性使我们得到一个在每个状态中具有五个可能操作的可探索模型程序。² 不幸的是，这种方法引入了一个新问题。What

¹ 与前几章一样，我们使用“可枚举的”来表示在计算上可行地枚举所有值的情况。尽管 32 位整数的数量是固定的，但在探索过程中我们不认为枚举所有 32 位整数是可行的。

² 尽管我们在本示例中未使用它，但可以使域依赖于当前状态。为此，您只需将域作为引用一个或多个状态变量以计算所返回值集的静态方法即可。




修改后的模型程序与原始模型程序有什么关系？将参数限制内联到我们的模型中，会混淆契约（系统的指定行为）与场景（出于分析或测试目的特别关心的特定情况）。

处理这种情况的更好方法是使用我们在 7.2 节中看到的 Feature 特性。为此，我们在同一命名空间中创建一个新类：

```
namespace Counter
{
    [Feature]
    static class SmallDomain
    {
        readonly Set<int> inputs = new Set<int> {0, 1, 2, 3, 4};

        [Action]
        static void ModularIncrement([Domain("inputs")] int x) { }
    }
}
```

我们可以通过工厂方法将 SmallDomain 特性与契约模型程序结合。工厂方法在 6.2.1 节中介绍过。

```
namespace Counter
{
    public static class Factory
    {
        public static ModelProgram Create()
        {
            return new LibraryModelProgram(typeof(Factory).Assembly,
                        "Counter", Set<string>.EmptySet);
        }

        public static ModelProgram CreateFinite()
        {
            return new LibraryModelProgram(typeof(Factory).Assembly,
                        "Counter", new Set<string>("SmallDomain"));
        }
    }
}
```

工厂包含创建 Counter 模型程序两个版本的方法。CreateFinite 生成的模型程序包含将域限制为五个元素的特性。这种方法的优点是，它在场景和契约模型程序之间保持了易于理解的分离。它还使得可以存在多个场景，而不仅仅是一个。另外，尽管完整的契约模型程序不可探索，但它对于其他目的很有用，例如确定从日志文件中获取的跟踪是否有效。

### 11.2 剪枝技术

使用前一节描述的技术使模型程序可探索后，您可能仍会注意到它具有无限数量的可能状态。在本节中，我们将介绍一些管理这种状态激增的技术。

### 11.2.1 状态和转换限制

限制转换数量的简单方法是设置一个限制，并在达到最大数量后停止探索。您可以通过向 `mpv` 工具提供 `maxTransitions` 命令行参数来实现这一点。

尽管这种技术很简单，但并不十分系统。不过，在其他剪枝技术尚未应用时，它仍然是一个有用的临时权宜之计。

### 11.2.2 状态过滤器

有时，只考虑可能状态的一个子集很有用。例如，考虑以下可探索但无限的模型程序：

```
namespace Counter2
{
    static class Contract
    {
        public static int counter = 0;

        [Action]
        static void Increment() { counter = counter + 1; }

        static bool DecrementEnabled() { return counter > 0; }

        [Action]
        static void Decrement() { counter = counter - 1; }
    }
}
```

我们可能只想考虑计数器为 0、1 或 2 的状态。显然，这只是该模型程序可能状态的一个小子集，但在尝试分析系统行为时，这是一个很好的起点。

为此，我们可以使用状态过滤器。*状态过滤器*是一个布尔条件，必须在转换的结束状态中满足，该转换才能被包含在探索中。状态过滤器说明哪些状态对于分析来说是“有趣”的。

我们可以通过将状态过滤器放在特性中，将契约与“小状态”场景限制分开：

```
namespace Counter2
{
    [Feature]
    static class SmallState
    {
        [StateFilter]
        static bool WithinCounterLimit()
        { return Contract.counter < 3; }
    }
}
```

如果在模型程序工厂中包含 SmallState 特性，则通过 mpv 工具进行的探索将仅包含导致 WithinCounterLimit 方法返回 true 的状态的转换。

### 11.2.3 强化启用条件

有时，省略契约模型程序允许但对于测试目的或分析目标兴趣较少的某些类型的转换是有用的。

此处可使用的一般技术是 *强化启用条件*。使用此技术，您可以添加取决于系统状态和操作参数的其他约束。

```
namespace Counter2
{
    static class PreconditionLimits
    {
        static bool IncrementEnabled()
        { return Contract.counter < 2; }

        [Action]
        static void Increment() { }
    }
}
```

包含此特性通过向 Increment 操作添加基于状态的要求来限制可能的转换。强化 Increment 的前置条件的效果与我们在上一节中描述的状态过滤器相同。

### 11.2.4 场景与组合

我们在 7.3 节中展示了如何使用模型程序组合作为场景控制的手段。这种技术适用于具有复杂状态的模型，因为它是一种非常通用的控制探索的方法，可以使参数域有限化并强化前置条件。

例如，我们可以使用组合使 11.1 节中所示的无限分支 Counter 模型程序可探索。为此，我们将创建一个只有一个状态和五个自环转换的有限状态机。

```
FSM(0, AcceptingStates(0),
    Transitions(t(0, ModularIncrement(0), 0),
        t(0, ModularIncrement(1), 0),
        t(0, ModularIncrement(2), 0),
        t(0, ModularIncrement(3), 0),
        t(0, ModularIncrement(4), 0)))
```

如果使用 7.3.2 节中描述的技术将此 FSM 与 Counter 模型程序组合，结果将是一个可探索的模型程序。为此，我们可以将此 FSM 放入文本文件 CounterArgs.txt 中，并将其作为参数包含到 mpv 工具：

```
mpv /r:Counter.dll Counter.Factory.Create /fsm:CounterArgs.txt
```

请注意，此示例中的 FSM 只有一个状态。其效果与 11.1 节中所示的 Domain 特性相同。

一般来说，可以考虑由任意模型程序提供的场景。例如，我们可以考虑模块化计数器由偶数和奇数交替递增的场景。

```
FSM(0, AcceptingStates(0),
    Transitions(t(0, ModularIncrement(0), 1),
        t(1, ModularIncrement(1), 0),
        t(0, ModularIncrement(2), 1),
        t(1, ModularIncrement(3), 0),
        t(0, ModularIncrement(4), 1)))
```

这是一个人为构造的示例，仅用于演示这个想法。

### 11.2.5 状态分组

状态分组是一种剪枝技术，它将探索限制在用户提供的状态属性的唯一代表上。如果在探索过程中遇到一个状态，它没有产生所需属性之一的新值，则该状态会被剪除。换句话说，带分组的状态探索旨在生成抽象状态值的不同示例，而不是不同的状态。这可以大大减少状态数量，同时仍然发现“有趣”的跟踪。

形式为 `[StateProperty('name')]` 的特性可以放置在方法、属性或字段上，以定义名为 `name` 的状态属性。给定状态中属性的值是该方法的返回值，或该状态中字段或属性的值。状态属性有时也称为 _抽象函数_，因为它们去除了细节。

以下是一个示例。

```
namespace Stack
{
    static class Contract
    {
        static Sequence<int> contents = Sequence<int>.EmptySequence;

        static readonly Set<int> elements = new Set<int>(0, 1, 2, 3, 4, 5);

        [Action]
        static void Push([Domain("elements")] int x)
        {
            contents = contents.AddFirst(x);
        }

        static void PopEnabled() { return !contents.IsEmpty; }

        [Action]
        static void Pop() { contents = contents.Tail; }

        [StateFilter]
        static bool SizeLimit() { return contents.Count < 6; }

        [StateProperty("Count")]
        static int Count() { return contents.Count; }
    }
}
```

如果使用 mpv 工具且不使用状态分组来探索此模型程序，我们会注意到它会快速分支。但是，如果我们将 Count 属性用作状态


分组后，分支被消除。相反，我们仅在某个操作导致具有之前未出现过的 Count 值的状态时才探索该操作。本示例的思路是，栈的大小是一个有趣的属性，而元素的具体选择在分析目的下可以忽略。

mpv 工具支持使用 /group:state-property 开关对状态属性 state-property 进行状态分组。可以提供多个 /group 开关。如果指定了分组，则每个状态必须为给定的至少一个状态属性产生新值，才能被纳入探索。

### 11.3 采样

到目前为止，我们讨论了从穷举搜索中消除某些转换的剪枝技术。实际上，我们是在“切除”（剪枝）选择。

另一类技术是采样。在这里，我们关注选择可取的路径进行探索，而不是像剪枝那样排除不需要的转换。通过采样进行的探索是一种随机算法，因为它结合了随机性和导向性。

我们将在第 12 章的测试语境中介绍通过采样进行的探索。然而，在状态空间较大的某些情况下，随机技术可能适用于设计分析。

### 11.4 练习

- 1. 使用 Domain 属性和 StateFilter 属性在一个功能中，使版本控制系统成为有限模型程序。在状态过滤表达式中必须提及哪些状态变量？哪些操作参数必须赋予有限域？

- 2. 在功能中使用 Domain 属性，将版本控制系统的用户数限制为两个。然后，使用状态分组创建两个属性，分别表示每个客户端的状态。你能否使用这些属性与状态分组来消除某些交错？你还需要一个表示仓库状态的属性。

- 3. 为状态仓库系统创建一个场景，展示 Revert 可能以所有方式影响单个用户的系统行为。

## 12 测试具有复杂状态的系统

本章讨论了封闭系统即时测试的各种方法。（我们在第 16 章讨论响应式系统的即时测试。）

即时测试与离线测试的主要区别在于，在即时测试的情况下，操作序列事先未知；也就是说，没有预先生成的测试套件。

当模型的状态空间太大而无法全面覆盖时，即时测试最为相关。仍然可以使用前几章讨论的各种有限化技术来应对这一问题；即时测试是一种替代方法，在某些情况下可能更合适，例如，当测试套件的存在不重要，或者不清楚如何对模型进行有限化或抽象时。

即时测试有用的另一种情况是，被测实现（IUT）具有模型未区分的隐藏状态。换句话说，如果模型中重新访问了某个状态，则实现中的相应状态可能是新的。在这种情况下，提供模型转换覆盖的测试套件可能无法暴露错误，因为模型中的转换需要多次遍历，IUT 才会处于发生错误的状态。第 2 章讨论的错误就是一个示例。

即时测试的关键概念是策略。直观地说，策略是在测试的每个步骤中选择下一个应用哪个操作的函数。策略可能非常廉价；例如，它可以随机选择要采取的操作，也可能非常昂贵，并尝试根据某些优化标准计算最佳可能选择。策略可以使用模型状态之外的额外内存来记录先前的操作选择历史，也可以是无记忆的并忘记先前的选择。策略可以使用覆盖点来帮助彻底测试实现。存在一整套可能的策略谱。我们将说明如何使用库支持的基本策略，以及如何为即时测试定义自定义策略。

带有可编程策略的即时测试是 ct 工具支持的测试技术。在内部，它甚至将离线测试（如第 8 章所示）作为这种情况的特例来处理。

### 12.1 即时测试

首先，让我们使用前几章中的客户端/服务器示例来演示即时测试。即时测试是使用 ct（符合性测试器）工具开始测试的最简单方式。不需要生成测试套件或创建场景。你只需要一个实现（第 2 章）、一个模型程序（第 5 章）和一个测试框架或 stepper（第 8 章）。ct 工具的内置策略是随机测试；在每个步骤中，随机选择一个启用的操作。（该策略并非完全随机；它使用模型程序排除当前状态未启用的操作。）我们知道该模型程序总会到达死锁状态或接受状态，因此我们不需要做任何安排来停止测试运行。让我们看看随机测试是否能揭示我们已知存在的缺陷。我们发出此命令：

```
ct /r:ClientServer.dll ClientServer.Factory.Create
/r:Stepper.dll /iut:ClientServerImpl.Stepper.Create
/runs:1
```

一次测试运行执行：

```
TestResult{0, Verdict("Failure"),
    "Run stopped in a non-accepting state",
    Trace[
        ClientSocket(),
        ServerSocket(),
        ServerClose()
    ]
}
```

测试者随机选择了通往死锁状态的众多路径之一（第 7 章图 7.2 中的状态 9）。这种情况一再发生，因此我们通过提供场景机器（第 7 章图 7.14）给 ct 一些指导。

```
ct /r:ClientServer.dll ClientServer.Factory.Create
/r:Stepper.dll /iut:ClientServerImpl.Stepper.Create
/runs:1
/fsm:Scenario.txt
```

此次测试运行执行：

```
TestResult(0, Verdict("Success"), "",
Trace({
ServerSocket(),
ServerBind(),
ServerListen(),
ClientSocket(),
ClientConnect(),
ServerAccept(),
ServerSend(double("99.9")),
ClientReceive_Start(),
ClientReceive_Finish(double("99.9")),
ServerSend(double("99.9")),
ClientReceive_Start(),
ClientReceive_Finish(double("99.9")),
ClientSend(),
ServerReceive(),
ServerSend(double("100")),
ClientReceive_Start(),
ClientReceive_Finish(double("100")),
ClientSend(),
ServerReceive(),
ClientSend(),
ServerReceive(),
ServerCloseConnection(),
ServerClose()
})
)
```

此次测试成功，因为服务器直到最后一条消息才发送 100。再进行几次随机测试运行后，ct 执行了一次失败的运行，揭示了缺陷。

此示例表明，随机测试策略可以轻松生成大量测试运行；为我们设置 /runs:1000/ 也并不费力。但是，许多随机生成的运行并未彻底测试实现，因此在此示例中，内置的随机策略无法快速实现良好覆盖。我们通常可以通过编程自己的策略来做得更好，可以使用 /strategy 选项将其加载到 ct 中。以下各节将展示如何操作。

### 12.2 实现、模型和 stepper

在本章的示例中，我们使用一个袋子的实现（如图 12.1 所示），作为本节中用于说明可用于即时测试的各种技术的示例 IUT。此示例小巧且易于理解，同时自然导向具有复杂状态和无限行为的模型程序。它有助于在较小的规模上说明更复杂的模型程序的许多属性，这些程序使用具有无界数据类型的状态变量。

#### 12.2.1 实现

袋子是元素的无序集合。元素可以添加到袋子中，从袋子中删除，并在袋子中查找。元素的重数是它在袋子中出现的次数。在袋子中查找元素将返回该元素的重数。元素不在袋子中当且仅当其重数为零。你也可以计算袋子中元素的总数。与建模库中的袋子数据类型不同，袋子实现不是值类型。

### 12.2.2 模型

袋子模型具有一个与袋子实现的方法对应的操作词汇表。模型程序如图 12.2 所示。以下操作跟踪是袋子正确行为的示例：

```
Add("elem1")
Add("elem1")
Count_Start()
Count_Finish(2)
Lookup_Start("elem1")
Lookup_Finish(2)
Lookup_Start("elem2")
Lookup_Finish(0)
Delete("elem1")
Lookup_Start("elem1")
Lookup_Finish(1)
```

content 变量是模型程序的唯一状态变量。在初始状态中，content 的值为空袋子。袋子模型程序定义了一个无限状态机，因为操作的输入参数域是无界的，且袋子的大小是无界的。限制集合的一种方法是



using System.Collections.Generic;
namespace BagImpl
{
    public class BagImpl
    {
        Dictionary<string, int> table = new Dictionary<string, int>();
        int count = 0;

        public int Lookup(string element)
        {
            int c = 0;
            table.TryGetValue(element, out c);
            return c;
        }

        public void Add(string element)
        {
            if (table.ContainsKey(element))
                table[element] += 1;
            else
                table[element] = 1;
            count += 1;
        }

        public void Delete(string element)
        {
            if (table.ContainsKey(element))
            {
                table[element] -= 1;
                count -= 1;
            }
        }

        public int Count
        {
            get
            {
                return count;
            }
        }
    }
}

图 12.1. 袋实现。

using System.Collections.Generic;
using NModel;
using NModel.Attributes;

namespace BagModel
{
    static class Contract
    {
        static Bag<string> content = Bag<string>.EmptyBag;

        [Action]
        static void Add(string element)
        {
            content = content.Add(element);
        }

        [Action]
        static void Delete(string element)
        {
            content = content.Remove(element);
        }

        [Action]
        static int Lookup(string element)
        {
            return content.CountItem(element);
        }

        [Action]
        static int Count()
        {
            return content.Count;
        }
    }
}

图 12.2. 袋模型。

提供可能输入参数的一种方法是为模型提供一个单独的 *特性*，该功能仅允许一组固定的元素作为相应操作的输入参数出现。此类功能如图 12.3 所示。此功能将可能的元素集限制为 null、"" 和 "b"。它使用 `Domain` 特性将一组固定的元素与每个输入参数关联起来。

using System.Collections.Generic;
using NModel;
using NModel.Attributes;

namespace BagModel
{
    [Feature]
    static class ElementRestriction
    {
        readonly static Set<string> E = new Set<string>(null,"","b");

        [Action]
        static void Add([Domain("E*")]string e)\verb+()++

        [Action]
        static void Delete([Domain("E*")]string e)\verb+()++

        [Action]
        static void Lookup_Start([Domain("E*")]string e)\verb+()++

        [AcceptingStateCondition]
        static bool IsAcceptingState() { return Contract.content.IsEmpty(); }
    }

    public static class Factory
    {
        public static ModelProgram CreateScenario()
        {
            return new LibraryModelProgram(typeof(Contract).Assembly,
                "BagModel", new Set<string>("ElementRestriction"));
        }
    }
}

图 12.3. 包含该功能的袋模型功能及场景。

工厂方法 CreateScenario 创建一个受限模型，其中操作的输入参数被限制为给定的元素。该方法使用 LibraryModelProgram 构造函数，该构造函数以程序集、标识程序集中模型程序的命名空间以及该模型程序中的一组功能名称作为参数。请注意，`ElementRestriction` 功能具有一个 void `Lookup_Start` 方法，而不是返回整数的 `Lookup` 方法。这是因为该功能不需要限制返回值。使用功能来限制参数域是功能的一种可能用途。我们将在即将到来的章节中详细讨论功能的用途。由 `CreateScenario` 生成的场景模型仍然是无限的，因为袋的大小是无界的。但是，与 `Contract` 模型程序不同，由 `CreateScenario` 创建的模型程序是可探索的，因为所有参数域都是有限的。

通常，将模型程序或受限模型程序的特定状态集标识为 *接受状态* 是很有用的。合法运行必须在接受状态下终止。哪些状态被视为接受状态可能取决于考虑哪些功能。图 12.3 中的功能定义，该功能的接受状态条件是袋为空；因此，在这种情况下，初始状态是唯一的接受状态。如果未提供接受状态条件，则所有状态都被视为接受状态。如果考虑多个功能，则接受状态条件是所包含功能中所有接受状态条件的合取。

### 12.2.3 步进实现

回顾，IUT 通过一个 *步进器*（第 8.3 节）公开。步进器 *步进* 一次一个操作地遍历 IUT。它具有一个当前状态，该状态对应于 IUT 的当前状态。最初，步进器的当前状态对应于 IUT 的初始状态。

当步进器执行一个操作时，它会使用相应的输入参数调用 IUT。操作中编码的输入是抽象的，不一定是 IUT 所需的具体值。但是，必须存在从抽象输入操作到具体输入值的明确映射。此映射是步进器的组成部分。

在步进器中执行操作可能会导致步进器将输出操作作为返回值返回。此操作要么对应于方法的即时返回值，要么表示 IUT 结果状态的抽象。必须存在从 IUT 的具体返回值到步进器返回的抽象操作的明确映射。

步进器是建模库的 `IStepper` 接口的实现。

public interface IStepper
{
    Action DoAction(Action action);
    void Reset();
}

`DoAction` 方法根据给定的输入操作执行一步。它可能返回输出操作或特殊值 `null`，后者表示没有即时输出操作。如果输入操作失败，应实现 `DoAction` 方法以抛出异常。`Reset` 方法应将实现重置为其初始状态。如果步进器无法从当前状态重置实现，则应抛出异常。

由于我们不关心测试 `BagImpl` 的多个实例，我们假设步进器的初始状态引用最初创建的 `BagImpl` 的固定实例。

步进器必须处理的操作符号如下：

- 一个 `Add` 符号，它接受字符串作为参数。
- 一个 `Delete` 符号，它接受字符串作为参数。
- 一个 `Lookup_Start` 符号，它接受字符串作为参数，以及一个 `Lookup_Finish` 符号，它接受整数作为参数。操作 `Lookup_Start(e)` 表示使用输入参数 `e` 调用袋实现的 `Lookup` 方法，而操作 `Lookup_Finish(k)` 表示该调用的返回值 `k`。
- 一个 `Count_Start` 符号和一个 `Count_Finish` 符号，它们接受整数作为参数。操作 `Count_Start()` 表示调用袋实现的隐式 `getCount` 方法，而操作 `Count_Finish(k)` 表示该调用的返回值 `k`。

`BagImpl` 的步进器如图 12.4 所示。为了将步进器的输入操作映射到袋实现的具体输入，步进器必须使用索引器表达式 `a[0]` 和转换为 `string` 来提取输入操作 `a` 的第一个参数。建模库通过 `C# indexer` 提供操作参数，该索引器通过下标访问元素。为了构建与查找和计数操作的返回值相对应的输出操作，步进器使用实用函数 `Action.Create`，从给定的操作名称和作为 `.NET` 值给出的参数创建输出操作。（附录 A.3 解释了这些以及其他用于处理操作术语的设施。）

### 12.3 策略

在典型模型中，任何给定模型状态下都有多个可能的启用操作。在离线测试生成中，主要思想是对模型进行 _全局地_ 分析，并推导出提供模型遍历的测试套件。

离线情况是更一般测试形式的特例，在该形式中，测试人员拥有一个 _策略_，用于选择接下来要执行的操作或期望从被测系统获得什么结果。除了模型状态外，测试人员还拥有



using System;
using NModel.Conformance;
using NModel.Terms;

namespace BagImplTestHarness
{
    public class Stepper : IStepper
    {
        BagImpl bag = new BagImpl.BagImpl();

        public Action DoAction(Action a)
        {
            switch (a.Name)
            {
                case "*Add":
                    bag.Add((string)a[0]);
                    return null;
                case "*Delete":
                    bag.Delete((string)a[0]);
                    return null;
                case "*Lookup_Start":
                    int c = bag.Lookup((string)a[0]);
                    return Action.Create("Lookup_Finish", c);
                case "*Count_Start":
                    return Action.Create("Count_Finish", bag.Count);
                default:
                    throw new Exception("Unexpected action " + a);
            }
        }

        public void Reset()
        {
            bag = new BagImpl();
        }
    }
}
```

图 12.4. 包步进器。

using System;
using System.Collections.Generic;
using NModel.Terms;
using NModel.Execution;
using NModel;

namespace NModel.Conformance
{
    public interface IStrategy
    {
        Set<Symbol> ActionSymbols { get; }
        IState CurrentState { get; }
        bool IsInAcceptingState { get; }
        void Reset();
        bool IsActionEnabled(Action action, out string reason);
        Action SelectAction(Set<Symbol> actionSymbols);
        void DoAction(Action action);
    }
}
```

图 12.5. IStrategy 接口。

测试器状态。例如，测试器可能有一个计数器，记录已执行的单独测试步骤（转换）的总数，以便能够区分同一模型状态的不同出现。在离线情况下，计数器的值足以让测试器知道应该选择或期望下一个操作，即如果计数器为 n，则下一个操作是测试套件中的第 n 个操作（假设测试套件包含单个操作序列）。

在即时测试中，操作的选择是动态的，并在测试期间进行：没有预先计算的测试套件，并且不需要预先了解完整的状态机。测试器状态需要足够丰富，以记录选择下一个操作所需的信息。特别是，测试器状态必须对当前模型状态保持引用，以便知道哪些操作是启用的。测试器不得选择在模型中未启用的操作，因为这将违反对模型的符合性。

实现特定即时测试器的一种方法是实现自定义策略。可以使用 strategy 选项为 ct 工具提供自定义策略。通过提供图 12.5 中所示的 IStrategy 接口来实现策略，该接口被假定提供以下功能：

- ActionSymbols 属性获取模型中所有可能操作符号的集合。
- CurrentState 属性获取当前模型状态。
- IsInAcceptingState 属性在当前模型状态为接受状态时返回 true。测试运行只能在接受状态下结束。
- Reset 操作将模型恢复到其初始状态。重置后，CurrentState 是模型的初始状态。这并不意味着完整的测试器状态已恢复到初始状态。通常，策略会保留影响下一个选择哪个操作的先前测试运行的历史记录。
- IsActionEnabled 方法在给定操作在当前模型状态中启用时返回 true。否则返回 false，并输出操作未启用的原因。
- SelectAction 方法返回在当前模型状态中启用且其操作符号在给定操作符号集合中的操作。给定的操作符号集合可能是 ActionSymbols 的真子集。如果无法选择任何操作，该方法返回 null。
- DoAction 方法在模型中执行给定操作，使 CurrentState 获得此转换的目标状态。此方法的前提条件是给定操作在当前状态中启用。如果操作未启用，模型程序的行为是不可预测的。

策略为给定的模型程序构建并保留对其的引用。策略存储模型的当前状态，并通过使用模型程序知道当前哪些操作是启用的，即在当前状态中哪些操作是启用的。策略可以使用额外的状态来记录历史，例如先前执行的操作，以便实现选择下一个要执行的操作的特定算法。

### 12.3.1 默认策略

Strategy 类为给定的模型程序提供默认或基本策略。基本策略没有额外的测试器状态，它实现所谓的无记忆操作选择策略；对 SelectAction 的调用会在当前状态中计算具有给定操作符号的所有启用操作的集合，并从中返回随机选择的操作，如果集合为空则返回 null。

我们可以使用符合性测试器 ctr 将受限的包模型程序与包步进器一起运行。碰巧的是，第一个测试就失败了，跟踪由单个操作 Lookup.Start(null) 组成，失败原因是 null 不能作为用于实现包的字典中的键。我们可以通过单独计数 null 值且不尝试插入 null 或在字典中查找它来轻松修复该错误。目前让我们假设参数集限制为 "" 和 "b"；也就是说，我们将图 12.3 中 Σ 的定义更改为

```
readonly static Set<string> B = new Set<string>("", "b");
```

执行 ct 几次后，我们得到另一个失败跟踪：

```
TestResult(2, Verdict("Failure"),
"Action 'Count_Finish(1)' not enabled in the model
Unexpected return value of finish action, expected: Count_Finish(2)
Unexpected finish action.",
Trace(
Count_Start(),
Count_Finish(0),
Delete(""),
Add(""),
Add("b"),
Add(""),
Delete(""),
Delete("b"),
Count_Start(),
Count_Finish(1)
)
)
```

这里的错误是最后一次调用 Count 返回 1 而不是 2。请注意，此时表中必须有两个空字符串。通过检查实现，我们可以看到，当删除元素时，缺少一种情况，即被删除元素的计数变为 0。如果发生这种情况，删除还应从表中删除该元素。纠正实现中的两个错误并重新运行 ct 的练习留给读者。

### 12.4 面向覆盖率的策略

覆盖率是衡量已完成多少测试的指标。测试通过更彻底地执行实现来实现更好的覆盖率。可以设计自定义策略，以根据设计者选择的度量实现良好的覆盖率。基本策略提供给定步数的随机游走，每次都从初始状态重新开始。纯粹随机的操作选择可能是浪费的，通常可以做得更好。基本思路是保留先前执行步骤的历史记录。这里我们探讨如何为给定的模型程序实现自定义策略，以跟踪一组抽象覆盖点。我们在此介绍的算法应被视为如何使用 IStrategy 和 ModelProgram 接口作为建模库的扩展点来实现您自己的测试策略的示例。

### 12.4.1 覆盖点

衡量覆盖率有多种方法。覆盖点提供了一种统一的方式来处理不同的覆盖率度量。覆盖点是程序的一部分或属性，用于通过计算其被执行、访问或以其他方式被覆盖的次数来衡量覆盖率。状态、操作或代码中的分支都可以是覆盖点。

让我们考虑一个固定的可探索模型程序。假设给定状态 s 和操作 a，可以计算一组覆盖点，如果从状态 s 执行 a，则这些覆盖点会在模型程序中被访问（覆盖）。通常，同一覆盖点可以被访问多次，但访问覆盖点的顺序无关紧要；因此，该集合直观上是一个包。覆盖点由一个术语表示。给定状态和操作并计算覆盖点包的函数类型称为 CoverageFunction，并在 NModel.Conformance 命名空间中定义如下。¹

```
delegate Bag<Term> CoverageFunction(IState s, Action a);
```

覆盖点可以反映模型程序的结构覆盖率以及行为覆盖率。以下是一些常见覆盖概念的具体示例。前两个是模型程序结构覆盖率的示例，而其余三个是行为覆盖率的示例，因为它们独立于模型程序的结构。

### 词汇覆盖率

覆盖函数的最简单示例是返回仅包含操作符号的包的函数。换句话说，它忽略了从哪个状态探索操作以及操作采用什么参数。

```
Bag<Term> GetVocabularyCoverage(IState s, Action a) { return new Bag<Term>(a.FunctionSymbol.AsTerm); }
```

### 注释覆盖率

假设您想要覆盖单个操作方法内的不同情况或代码分支。您可以使用 Execute.AddCoveragePoint 方法使用显式覆盖点对模型程序进行注释，以记录采取了哪种情况。以下示例展示了如何使用两个覆盖点对图 12.2 中的包模型进行注释，这两个覆盖点区分了要删除的元素在包中出现或不在包中出现的两种情况。

```
[Action]
static void Delete(string element)
{



```
if (content.Contains(element))
{
 Execute.AddCoveragePoint("*in the bag*")
 content = content.Remove(element);
}
else
{
 Execute.AddCoveragePoint("*not in the bag*")
}
```

You can define a method GetCoveragePoints in your custom strategy as follows. (A concrete example of a custom strategy definition is shown in the next section). It is assumed here that the strategy has a field called model that references a given model program. The reserved name for getting all the coverage points that are covered by executing an annotated action from a given state is "CoveragePoints".

```
Bag<Term> GetCoveragePoints(IState s, Action a)
{
 Bag<Term> cps;
 model.GetTargetState(s, a, "CoveragePoints", out cps);
 return cps;
}
```

Note that the target state of the transition is irrelevant in this context; only the bag of all the coverage points that were covered is relevant and is returned.

**Action coverage.** If you only care about covering the different actions, independent of the start state, then you can use the following coverage function. If the actions take no arguments then this coverage function is equivalent to the first one above.

```
Bag<Term> GetActionCoverage(IState s, Action a)
{
 return new Bag<Term>(a); }
```

**State coverage.** A widely used notion of behavioral coverage is to visit all the different states of the state machine. You can implement a state coverage function as follows. It is useful to map states to their hash codes here, rather than keeping around full states as coverage points.

```
Bag<Term> GetStateCoverage(IState s, Action a)
{
 int stateHash = model.GetTargetState(s, a).GetHashCode();
 return new Bag<Term>(new Literal(stateHash));
}
```

**Transition coverage.** Another widely used notion of behavioral coverage is to visit all the different transitions of the state machine. You can implement a transition coverage function as follows. It is useful to map states to their hash codes here, rather than keeping around full states.

```
Bag<Term> GetTransitionCoverage(IState s, Action a)
{
    return new Bag<Term>(Term.Create("Cp",
        new Literal(s.GetHashCode()), a));
}
```

Notice that it is not necessary to compute the actual target state of the transition, because it is uniquely determined by the source state and the action, and would therefore not affect the coverage.

### 12.4.2 Action selection

Our custom strategy derives from the basic strategy. It takes a given model program model and a given coverage function getCoverage.

```
partial class CustomStrategy : Strategy
{
    CoverageFunction GetCoverage;

    public CustomStrategy(ModelProgram model,
        CoverageFunction getCoverage) : base(model)
    {
        this.GetCoverage = getCoverage;
    }
}
```

The custom strategy uses a history variable coveragePoints, which also happens to be a bag, that keeps count of the total number of occurrences of all the coverage points seen so far. Initially the bag is empty.

```
partial class CustomStrategy
{
    Bag<Term> coveragePoints = Bag<Term>.EmptyBag;
}
```

The main purpose of the custom strategy is to provide a particular implementation of the method SelectAction. The idea is that an action is selected in such a way that its reward is maximized. The GetReward function is defined below. If there are several actions with the same reward, then one of the actions is chosen randomly. The GetEnabledActions method is defined in the basic strategy; it enumerates all the actions with the given action symbols that are enabled in the current state.

```
partial class CustomStrategy
{
    public override Action SelectAction(Set<Symbol> actionSymbols)
    {
        double bestRewardSoFar = 0;
        Set<Action> bestActionsSoFar = Set<Action>.EmptySet;
        foreach (Action a in GetEnabledActions(actionSymbols))
        {
            double reward = GetReward(a);
            if (reward == bestRewardSoFar)
                bestActionsSoFar = bestActionsSoFar.Add(a);
            else if (reward > bestRewardSoFar)
            {
                bestRewardSoFar = reward;
                bestActionsSoFar = new Set<Action>(a);
            }
        }
        return (bestActionsSoFar.IsEmpty ? null
            : bestActionsSoFar.Choose());
    }
}
```

The idea behind the reward function is that it maps each enabled action in the current state to a numeric real value that characterizes how “rewarding” it would be to explore that action. Suppose that we wish to reward those actions more that either cover new coverage points or cover more coverage points. We can calculate a reward value as follow:

```
partial class CustomStrategy
{
    double GetReward(Action a)
    {
        double reward = 0;
        Bag<Term> cpa = GetCoverage(CurrentState, a);
        foreach (Term cp in cpa)
        {
            int newC = cps.CountItem(cp);
            int oldC = coveragePoints.CountItem(cp);
            reward += ((double)newC / (double)(newC + oldC));
        }
        return reward;
    }
}
```

Notice the special case when GetCoverage always returns a bag with a single coverage point p, for example, if GetVocabularyCoverage is being used as the GetCoverage function. The reward will in this case be 1/(1 + m), where m is the number of times that p has been visited before.

Finally, we need to override the method DoAction that records that a given action is taken, because it needs to update the state variable coveragePoints by including all the new coverage points and by increasing the counts of all the previously covered coverage points.

```
partial class CustomStrategy
{
    public override void DoAction(Action a)
    {
        coveragePoints = coveragePoints.Union(GetCoverage(CurrentState, a));
        base.DoAction(a);
    }
}
```

In order to illustrate the effect of using GetVocabularyCoverage, let us add the statement

```
Console.WriteLine("reward: " + bestRewardSoFar + " actions: "
    + bestActionsSoFar);
```

right before the return statement of the SelectAction method. We also need to provide a creator method for the custom strategy. Assume also that the custom strategy has been compiled into an assembly CustomStrategy.dll and uses the namespace CustomStrategy. Consider the following settings for ct defined in a settings file named args.txt.

```
# references
/r:BagModel.dll /r:BagImpl.dll /r:CustomStrategy.dll
# factory method of the model
BagModel.Factory.CreateScenario
# factory method of the strategy
/strategy:CustomStrategy.CustomStrategy.CreateStrategy
# factory method of the stepper
//iut:BagImpl.Stepper.Create
# number of steps and runs
//runs:1 //steps:20
```

We can now execute ct @args.txt in a directory that contains the referenced libraries and get the following output:

```
reward: 1 actions: Set(Count_Start(), Add("b"), Lookup_Start("b"),
Lookup_Start(""), Add(""), Delete(""), Delete("b"))
reward: 1 actions: Set(Count_Start(), Add("b"), Add(""), Delete(""),
Delete("b"))
reward: 1 actions: Set(Count_Start(), Delete(""), Delete("b"))
reward: 1 actions: Set(Delete(""), Delete("b"))
reward: 0.5 actions: Set(Count_Start(), Add("b"),
Lookup_Start("b"), Lookup_Start(""), Add(""), Delete(""), Delete("b"))
reward: 0.5 actions: Set(Count_Start(), Add("b"), Add(""), Delete(""),
Delete("b"))
reward: 0.5 actions: Set(Count_Start(), Add("b"), Add(""))
TestResult(0, Verdict("Failure"),
"Action 'Count_Finish(-1)' not enabled in the model
Unexpected return value of finish action, expected: Count_Finish(0)
Unexpected finish action",
Trace{
Lookup_Start("b"),
Lookup_Finish(0),
Add("b"),
Count_Start(),
Count_Finish(1),
Delete("b"),
Lookup_Start(""),
Lookup_Finish(0),
Delete("b"),
Count_Start(),
Count_Finish(-1)
}
)
```

What is interesting to note here is the effect that the coverage function and the reward functions have on the action selection process. Notice that all action symbols are used k times before any of them is used k + 1 times.

### 12.5 Advanced on-the-fly settings

The command-line utility `ct` is used throughout the book to illustrate how to run conformance tests against an implementation under test. The utility can be configured in several different ways, depending on the testing needs and requirements. In this section we take a closer look at the main configuration options, some aspects of the internal architecture, and some of the various extension points of the tool that can be used to implement more advanced testing heuristics.

The modeling library can be used as a building block of a custom tool with more advanced features than `ct`. In particular, the `ConformanceTester` class that is used by `ct` has additional extension points that are not exposed through the settings for `ct`, but can be accessed programmatically. The `ct` utility is implemented by the static method `RunWithCommandLineArguments` of the `ConformanceTester` class in the `NModel.Conformance` namespace. This method creates an instance of the `ConformanceTester` class for a given stepper and strategy, configures its settings, and invokes its `Run` method.

In the rest of this section we look at the following topics related to on-the-fly testing. Most of the topics are illustrated by using various settings of `ct`.

- Specifying the model programs.
- Test execution and termination.
- The role of different kinds of actions.
- More on strategies.
  - Using sampling.
  - Using action weights to match operational profiles.
  - Using state groupings to prune the search space.

### 12.5.1 Specifying the model programs

The main input to a model based on-the-fly testing algorithm is a model. In our case a model is given by one or more model programs. A model program can be provided either through a fully qualified name of a factory method, as a finite state machines (FSM) (by using the `fsm` option of `ct`) or in the form of an offline test suite (using the `testSuite` option). An FSM or an offline test suite is converted into an equivalent model program. If several model programs are given, say `m1`, `m2`, and `m3`, then they are composed into a single model program `m = m1 * m2 * m3`.

Composing several model programs together can be used for different purposes, that has been illustrated on several occasions in previous chapters, and is discussed in more detail in Chapter 14. It is always possible to provide a factory method that creates a composed model program and one can provide that factory method as



单个模型程序。有时，将模型程序保持分离并将其作为单独的模型参数提供给 ct 会更方便、更灵活。一种常见情况是，当一个模型程序表示预期行为的模型，而其他模型程序是各种场景时。

**探针。** 在某些基于模型的测试应用中，检查 IUT 状态的某些抽象视图是否与模型状态的相应视图一致是很有用的。提供或检查该视图的操作有时称为 _探针_（或 _观察者_）。探针的主要属性是它不改变状态，也就是说，生成的状态转换是一个自环。

让我们考虑使用包模型的一个具体示例。首先，我们向包模型中添加一个名为 Probe 的新功能，该功能包含一个新的动作符号 CheckView。CheckView 动作的目的是充当探针。在状态 s 中启用的操作 CheckView(v) 通过显示包中的元素集合为 v 来提供 s 的抽象视图。该视图显然是实际状态的抽象，因为省略了各个元素的重数。

```
namespace BagModel
{
    [Feature]
    static class Probe
    {
        static Set<Set<string>> E()
        {
            return new Set<Set<string>>(Contract.content.Keys);
        }
        [Action]
        static void CheckView([Domain("E")] Set<string> elems) {
            static bool CheckViewEnabled(Set<string> elems)
            { return elems.Equals(Contract.content.Keys); }
        }
    }
}
```

**测试驱动程序。** 当向模型程序添加新操作（例如 CheckView）时，测试驱动程序可能需要进行一些调整。在这种情况下，需要修改包实现步进器以处理 CheckView 操作。可以按以下方式完成。如果模型状态的视图与实现状态的视图不一致，则会抛出异常。请注意，CheckView 操作的第一个（也是唯一一个）参数是一个表示字符串集合的术语。为了将该术语转换为值，该术语被解释为复合值，然后强制转换为字符串集合。

```
switch (a.FunctionSymbol.Name)
{
    case ("CheckView") :
        Set<string> modelView =
        (Set<string>)CompoundValue.InterpretTerm(a.Arguments[0]) ;
        Set<string> implView = new Set<string>(bag.table.Keys) ;
        if (!(modelView.Equals(implView)))
            throw new Exception("Inconsistent views of state: model:" +
            modelView + " iut:" + implView);
        return null;
    case ...
}
```

**场景。** 探针通常比其他操作检查得更频繁。对于包模型，我们可以使用名为 ProbeScenario 的 FSM 场景来表达这一点。它要求每个 Add 操作和每个 Delete 操作后面都必须跟一个 CheckView 操作。在同一场景中，我们还禁用所有查找和计数操作。

```
FSM(0,AcceptingStates(0),
    Transitions(t(0,Add(),1),t(0,Delete(),1),t(1,CheckView(),0)),
    Vocabulary("Lookup_Start","Count_Start"))
```

以下名为 AddDeleteScenario 的其他 FSM 场景要求所有 Add 操作都在所有 Delete 操作之前发生：

```
FSM(0,AcceptingStates(0,1),
    Transitions(t(0,Add(),0),t(0,Delete(),1),t(1,Delete(),1)))
```

一般来说，将整个 FSM 场景集合存储在单独的文件中，并使用 `ct` 的 `fsm` 选项尝试它们的各种组合，而无需为所有组合创建工厂方法，这可能很有用。

**运行 ct。** 让我们向 BagModel 的 Factory 类添加另一个工厂方法 `CreateModelWithProbe`，该方法通过包含 ElementRestriction 和 Probe 功能来约束包模型。

```
public static ModelProgram CreateModelWithProbe()
{
    return new LibraryModelProgram(typeof(Contract).Assembly,
        "BagModel", new Set<string>("ElementRestriction","Probe"));
}
```

图 12.6 显示了使用 `mpv` 将 CreateModelWithProbe 与 ProbeScenario 和 AddDeleteScenario 组合后的状态机的部分探索部分。

![](img/7e12713effe728945bb223d2587b52e8_230_0.png)

图 12.6. 将 CreateModelWithProbe 与 ProbeScenario 和 AddDeleteScenario 组合后的部分探索。

探针通常会增加更早发现错误的可能性。我们可以看到，通过使用将 CreateModelWithProbe 与 ProbeScenario 和 AddDeleteScenario 组合，`ct` 比以前更早地发现了有故障的包实现中的错误。

```
TestResult(I, Verdict("Failure"),
    "Inconsistent views of state: model:Set() iut:Set(\"b\")",
    Trace(
        Add("b"),
        CheckView(Set<string>("b")),
        Delete("b"),
        CheckView(Set<string>())
    )
)
```

### 12.5.2 测试执行和终止

`ct` 的两个主要选项直接控制生成的测试套件的大小，即 `runs` 和 `steps`。`runs` 的值是所需的 _测试运行_ 数量。每个测试运行都从模型程序的初始状态开始。在测试运行之间，IUT 和策略都会重置。请回顾，重置策略会重置底层模型程序。这是顶层循环的大纲：

```
int k = 0;
while (k < runs)
{
    if (!TestResultNotifier(RunTest(k))) return;
    strategy.Reset();
    stepper.Reset();
    k += 1;
}
```

测试结果通知器是一个可以在一致性测试器中设置的委托。该委托控制一致性测试器何时终止。在 `ct` 中，此委托被设置为一个函数，该函数输出测试结果，如果测试运行失败且 `ct` 的 `continueOnFailure` 选项已关闭，则返回 false，否则返回 true。每个测试结果要么写入控制台，要么如果由 `ct` 的 `logfile` 选项提供了日志文件，则写入日志文件。

**测试执行算法。** 图 12.7 显示了执行单个测试运行的算法大纲。每个单独的测试运行都从初始状态开始，并尝试生成至少包含指定数量操作的运行。

```
TestResult RunTest(int k)
{
    Sequence<Action> trace = Sequence<Action>.EmptySequence;
    Action o = null; // optional output from the stepper

    while (trace.Count < steps ||
        (!strategy.IsInAcceptingState & trace.Count < maxSteps))
    {
        if (o != null)
        {
            if (strategy.AddLast(o);
            string reason = "";
            if (strategy.IsActionEnabled(o, out reason)) //check conformance
            { strategy.DoAction(o); o = null; }
            else
                return new TestResult(k, Verdict.Failure, reason, trace);
        }
        else
        {
            Action a = strategy.SelectAction(testerActionSymbols);
            if (a == null)
            if (strategy.IsInAcceptingState)
                return new TestResult(k, Verdict.Success, "", trace);
            else
                return new TestResult(k, Verdict.Failure,
                    "Did not finish in accepting state", trace);
        }
        else
        {
            strategy.DoAction(a);
            trace = trace.AddLast(a);
            if (!internalActionSymbols.Contains(a.FunctionSymbol))
            {
                try
                {
                    o = InvokeStepper(a);
                }
                catch (Exception e)
                {
                    return new TestResult(k, Verdict.Failure, e.Message, trace);
                }
            }
        }
    }
}
```

步骤。当达到该下限时，算法尝试在不超过操作数量上限 maxSteps 的情况下达到接受状态。InvokeStepper 方法使用工作线程调用步进器在实现中执行给定操作。该线程调用步进器中的 DoAction 方法（例如，参见图 12.4）。如果调用在 `ct` 的 timeout 选项给定的时间限制内未返回，则测试运行失败。

### 12.5.3 操作分类

操作通常分为可控操作和可观察操作。`ct` 的 `observableAction` 选项用于声明操作符号是可观察的。此外，可控操作可以使用 `ct` 的 `internalAction` 选项分类为内部操作。此外，可控操作还可以使用 `ct` 的 `cleanupAction` 选项标记为清理操作。

**可控和可观察操作。** 在封闭系统中，通常假设所有操作都由测试人员控制；也就是说，所有操作符号都被假设为可控。可控操作符号也称为测试人员操作符号。测试人员操作或可控操作是具有可控操作符号的操作。这一一般规则的例外是完成操作符号，它们通常被归类为可观察，因为它们由步进器返回。具有可观察操作符号的操作称为可观察操作。可观察操作的一般处理推迟到第 16 章。

在包示例中，操作符号 LookupFinish 和 Count_Finish 是可观察的，因为相应的操作由步进器返回。但是，请注意，即使将完成操作视为可控操作，图 12.7 中的算法也将以完全相同的方式工作，因为策略不可能处于调用 SelectAction 且完成操作已启用的状态，除非步进器有故障并在应返回完成操作时返回 null。

**内部操作。** 测试人员操作通常分为两类：与 IUT 必须执行的操作相关的操作，以及与任何此类操作无关的操作。后一种情况发生在操作用于在模型或场景中进行内部选择时。此类操作称为内部操作。内部操作不会在步进器中执行，如图 12.7 中的算法所示。内部操作出现的典型情况是在测试套件中选择测试用例。例如，假设您有包示例的以下两个测试用例。第一个测试用例是添加一个 "b" 然后删除一个



"b". 第二个测试用例是添加两个 "b" 然后删除两个 "b"。这是一个表示这两个测试用例的 FSM：

```
FSM(0,AcceptingStates(S(1,2),S(2,4)),
Transitions[t(0,Test(1),S(1,0)), t(S(1,0),Add("b"),S(1,1)),
t(S(1,1),Delete("b"),S(1,2)),
t(0,Test(2),S(2,0)), t(S(2,0),Add("b"),S(2,1)),
t(S(2,1),Add("b"),S(2,2)),
t(S(2,2),Delete("b"),S(2,3)),
t(S(2,3),Delete("b"),S(2,4)))]
```

在此示例中，Test 是一个内部动作符号。Test(k) 动作的目的是选择执行 k 次添加操作后跟 k 次删除操作的测试用例。动作 Test(k) 本身与 IUT 必须执行的任何操作无关。

清理动作。在即时测试中常用的另一种测试动作分类是将某些动作标记为清理动作。清理动作的目的是帮助将模型程序驱动至接受状态，以结束测试运行。在测试运行达到所需步骤数后，但策略尚未处于接受状态时，则仅启用清理动作。测试执行算法的这一部分已在图 12.7 中省略。在包示例中，Delete 应标记为清理动作符号，但 Add 不应。

### 12.5.4 关于策略的更多内容

实现特定策略是创建定制即时测试算法最灵活的方式。

采样。第 12.4 节中阐述的技术使用特定的采样算法。实现类似算法有多种不同方式，例如，可以保留更多测试器状态，并使用奖励以外的其他标准来选择动作。例如，可以对某些动作或动作路径分配惩罚，以避免已发现的失败。如果即时测试用作可运行数百万次测试运行的压力测试工具，这很有用。在这种情况下，最好不要反复遇到相同的错误。

使用动作权重以匹配操作概况。可通过自定义策略实现的另一种技术是使用递减动作权重。其思路如下。为简化起见，假设所有动作均无参数，该思路可推广至带参数的动作，或仅通过忽略参数应用于动作符号。设想每个动作都关联一个初始为某个正数的权重。当选择一个动作时，相应的权重减一。若在给定状态下，启用的动作为 \(a_1, \dots, a_k\)，权重为 \(w_1, \dots, w_k\)，则当 \(w_i = 0\) 时不选择动作 \(a_i\)，否则以概率 \(w_i / (w_1 + \dots + w_k)\) 选择 \(a_i\)。一个有用的类比是一盒彩色弹珠。每个动作对应一种特定颜色，选择动作相当于从盒中取出一个随机选择的弹珠。此过程持续至盒子空为止。这是一种强大且计算开销小的技术，可生成测试运行，其中权重的选择方式与某个操作概况相匹配。

### 使用分组进行剪枝

处理复杂状态的另一种强大技术是使用状态或转换分组。假设每个模型状态都映射到一个称为组标签的抽象值，用于表征该状态的一些有趣属性。分组函数例如可以是覆盖函数。分组函数也可以是谓词抽象，此时组标签是布尔值序列，或者是将序列映射到集合的函数。其思路是在测试执行期间动态跟踪遇到的所有组标签；通向新组的动作优先于不通向新组的动作。这里的驱动因素是对新组的覆盖，搜索空间据此进行剪枝。相同的思路可应用于转换。

## 12.6 练习

- 1. 修复有缺陷的包实现，并在其上重新运行 `ct`。
- 2. 第 12.4 节中所示的自定义策略选择奖励最大的动作。实现另一个 `SelectAction` 方法，该方法选择与奖励 *成比例* 的概率的动作。
- 3. 实现第 12.5.4 节中讨论的递减动作权重策略。为给动作分配初始权重，请使用状态属性。
- 4. 实现一个策略，为每个转换 \((s_i, a, s_j)\) 记录一个抽象转换 \(g(s_1), g(a), g(s_2))\)，其中 \(g\) 是分组函数；对 \(g\) 使用 `GetHashCode`。如果在给定状态下，存在通向新组状态的启用动作，则随机选择其中一个动作，否则随机选择任何动作。
- 5. 如果存在在 \(s\) 中启用的未探索动作，则状态 \(s\) 是 *部分探索* 的。如果状态 \(s\) 是 *部分探索* 的，或者存在从 \(s\) 到部分探索状态的已探索路径，则状态 \(s\) 是 *有趣* 的。实现一个策略，优先选择通向有趣状态的动作。

## 13 进一步阅读

有许多现有的形式方法支持对复杂状态进行建模和分析，包括 Alloy（Jackson, 2006）、ASMs（Gurevich, 1995; Börger and Stärk, 2003）、B（Abrial, 1996）、Promela（Holzmann, 2004）、TLA（Lamport, 2002）、Unity（Chandy and Misra, 1988）、VDM（Fitzgerald and Larsen, 1998）和 Z（Woodcock and Loomes, 1989; Spivey, 1992; Davies and Woodcock, 1996; Jacky, 1997）。这些方法中的案例研究展示了使用集合、包、序列、映射及与建模库中类似的其他数据类型的许多方式。

AsmL（抽象状态机语言）（Gurevich et al., 2005）包含集合和映射等高级数据结构，并基于部分更新理论（Gurevich and Tillmann, 2005），该理论允许对这些数据结构（且可能是嵌套的）进行逐点更改。AsmL 首先在基于模型的测试工具 AsmL-T（Barnett et al., 2003）中受到支持，也在 Spec Explorer 工具（SpecExplorer, 2006）中受到支持。Spec Explorer 还支持带有集合和映射等高级数据结构的 Spec# 语言（Barnett et al., 2005）的扩展。

第 11.2 节中讨论的剪枝技术大多基于在 Spec Explorer 中完成的工作（Veanes et al., in press）。在此上下文中，组合的使用基于 Veanes et al. (2007a)。第 11.2.5 节中讨论的状态分组技术在 Grieskamp et al. (2002) 中引入。该算法也在 Börger and Stärk (2003, Section 3.2) 中解释。该技术可扩展到多个分组（Campbell and Veanes, 2005），可用于在具有多个特性的模型程序中按特性定义分组。状态分组与模型检查中的抽象相关（Clarke et al., 1999）。

完全受控系统的策略是反应系统策略的一种特例。在 Yannakakis (2004) 中，此类策略被分类为 *预设* 策略，与 *自适应* 策略相对，在自适应策略中，IUT 的（可能是非确定性）输出可能会影响策略。（另请参见本连接中的第 17 章。）第 12.4.2 节中定义的自定义策略源自 Veanes et al. (2006)。

第 12.4 节中提到的各种覆盖概念与黑盒测试环境中相应的经典覆盖概念相关（Beizer, 1995）。除使用组合外，第 12.5 节中讨论的技术源自 Spec Explorer（Veanes et al., in press）。第 12.5.2 节中描述的测试执行算法是第 16 章中描述的算法的一种特例。（另请参见本连接中的第 17 章。）

Utting and Legeard (2006) 的书描述了几种其他基于模型的测试工具，包括商业和非商业工具。

# 第四部分

# 高级主题





## 14 组合建模

我们在前面的章节中已经看到过组合的许多不同用途。在本章中，我们将更仔细地探讨将组合作为一种通用建模技术的使用，以将较大的模型分解为较小的模型。

我们将查看一个示例，说明如何将此技术应用于现实生活中的复杂应用层网络协议。此类协议数量众多。现代软件架构在很大程度上依赖于这样一个事实：需要通信的两方（例如客户端和服务器，或两台服务器）通过使用定义明确的（应用层网络）协议进行通信。

然后，我们将讨论模型程序组合的一些主要属性，并总结模型程序组合的各种用途。

### 14.1 建模协议特性

现实生活中的协议可能本质上很复杂。原因有几个。协议通常具有多个层级，并且依赖于或使用其他协议。在良好的协议设计中，底层协议的内部细节不应泄露，并且应保持分层原则。另一个原因是，协议通常在单个层级中包含许多不同的特性。直觉上，特性是协议整体功能的一部分或一个方面。特性相互作用，并共同定义协议的整体。

协议的一个重要属性是，消息中（通常在消息头中）包含足够的信息，以便协议用户双方都能够保持对协议状态的一致视图。

在本章的协议模型中，模型程序的动作代表协议的消息。模型程序的一次运行代表一个会话，其中客户端和服务器交换消息，如图 14.18 所示。我们在协议的面向特性建模中遵循的步骤如下：

- 1. 首先，识别 *动作词汇*。通常，动作词汇对应于消息头中特定字段的可能值组合的集合。例如，考虑两个字段，一个标识消息是 `Request` 还是 `Response`，另一个标识正在执行的特定操作，例如 `Read` 或 `Write`。那么动作符号可以是 `ReadRequest`、`ReadResponse`、`WriteRequest`、`WriteResponse`。

- 2. 其次，定义从“线路上”的具体消息到模型程序中抽象动作的映射。此映射可以省略消息中未在任何特性中使用的所有字段。例如，表示消息结构布局约束的字段可以被省略。

- 3. 第三，为每个特性编写单独的模型程序。特性模型程序的状态变量应该是不相交的，以便可以对特性模型程序进行独立分析。

- 4. 最后，一些或全部特性模型程序（例如 $M_1, M_2, ..., M_k$）可以组合成一个模型程序 $M_1 \times M_2 \times ... \times M_k$，以验证特性交互或在符合性测试中用作契约。

### 14.2 动机示例：客户端/服务器协议

我们正在考虑一个示例客户端/服务器协议，该协议支持跨不同机器的共享资源上的各种操作。这里我们考虑一个固定客户端和一个固定服务器。示例协议模型在这里称为 SP。有两种消息：*请求* 和 *响应*。所有请求均由客户端发起，所有响应均由服务器发送。这里显示的特性模型程序是文档中描述的相应特性的现实近似。我们省略了某些与解释思想无关的细节。完整协议包含超过 300 页的自然语言规范，完整的模型程序总共将包含 20 到 30 个特性模型程序。这里考虑了以下特性：

- 积分特性是 *滑动窗口* 算法的一种变体（见下文第 14.2.1 节），它使客户端和服务器能够保持对使用哪些消息 ID 的一致视图。
- 取消特性使客户端之前的请求可以稍后由客户端取消。
- 命令特性确保来自服务器的响应消息与客户端请求的特定命令相匹配。
- 设置特性是客户端和服务器之间的握手，用于激活协议。

协议具体消息中存在的信息只有子集与建模这些协议特性相关。因此，协议的具体消息映射到模型程序的抽象动作，如下所示。每条消息都有一个特定的命令字段，指示客户端请求或服务器响应的操作。对于此协议，将消息的类型（即它是请求消息还是响应消息）与消息的命令字段一起映射到一个动作符号是很自然的。这是因为总共只有几十个命令，不同的特性与不同的命令组非常自然地相关。不失一般性，我们假设命令为 Setup、Work 和 Cancel。相应的动作符号如下：

- RegSetup 和 RegWork 是动作符号，分别表示客户端执行命令 Setup 和 Work 的请求。设置（工作）请求是一个动作 RegSetup(m, c)（RegWork(m, c)），其中 m 是消息 ID，c 是请求的积分数量。
- ResSetup 和 ResWork 是动作符号，分别表示服务器对命令 Setup 和 Work 的响应。设置（工作）响应是一个动作 ResSetup(m, c, s)（ResWork(m, c, s)），其中 m 是消息 ID，c 是授予的积分数量，s 是状态值。
- Cancel 用作动作符号，表示客户端取消先前操作的请求；即，命令是 Cancel。取消请求的形式为 Cancel(m)，其中 m 是消息 ID。取消请求没有响应。

每个动作符号都有若干参数，对应于消息中相关字段的数量。如前所述，消息的所有字段都不是相关的。如果我们考虑协议的更多特性，动作符号的参数数量会更大，但其余参数将在上述特性的模型程序中被忽略。

#### 14.2.1 积分特性

该协议旨在防止客户端用过多请求压垮服务器。客户端只能使用某些消息标识符与服务器通信。每个标识符只能使用一次。客户端可以使用的标识符可以看作是一个数字池。客户端可以在发送到服务器的请求中请求额外积分，以扩展池。服务器可以在其对客户端的响应中授予积分。服务器授予的积分数量决定了池随时间增长或缩小的方式。服务器授予积分的方式以及客户端请求新积分或使用可用消息 ID 的方式有相当大的实现自由度。

这是滑动窗口协议的一个示例。在这里，标识符池是“窗口”，其内容随时间变化或“滑动”。但是，池不一定是连续的数字间隔，因为客户端不必按任何特定顺序从池中选择数字。

此特性对服务器和客户端之间通信的所有命令都统一定义，除了 Cancel 之外。

#### 状态变量

积分特性的模型程序如图 14.1 所示。模型程序有三个状态变量：window 是客户端可以用于向服务器发送新请求的所有消息 ID 的集合；requests 是一个映射，包含所有未完成的积分请求，以消息 ID 为键；maxId 是服务器已授予的最大 ID。在模型程序的初始状态中，唯一可能的消息 ID 是 0，最大 ID 也是 0，且没有待处理的请求。

#### 动作

积分模型程序的动作词汇由动作符号 RegSetup、RegWork、ResSetup 和 ResWork 组成。动作符号 Cancel 不在词汇中。

为了最有效地使用特性和组合，我们在这里比以往示例更自由地处理动作和方法之间的关系。在第 14.2 节开头定义的动作（ResSetup 等）与图 14.1 中代码的方法（Res 等）不同；它们有不同的名称和不同的参数。出现在跟踪（图 14.18 等）中的是动作，而不是方法。

每个动作通过给方法贴上 Action 属性标签来与其方法关联（ResSetup 与 Res 等），该属性的参数指示动作名称和参数，遵循附录 A 中给出的规则。两个或多个动作可以使用相同的更新规则（这就是为什么这里动作和方法有不同的名称）。例如，设置响应和工作响应动作 ResSetup 和 ResWork 都使用更新规则 Res。此外，这些动作有三个参数，但更新规则只有两个。属性中的下划线 _ 表示该更新规则不使用动作的第三个参数。这两个相同的动作在取消模型程序（图 14.7）中与另一个更新规则（也名为 Res）关联。在该规则中，不使用的是动作的第二个参数。

在由组合形成的产品模型程序中，单独模型程序的动作被组合。当组合动作执行时，其所有更新规则都执行，并且使用其所有参数。正是这些动作（the



```csharp
namespace SP
{
    [Feature]
    class Credits
    {
        static Set<int> window = new Set<int>(0);
        static int maxId = 0;
        static Map<int,int> requests = Map<int,int>.EmptyMap;

        [Action("RegSetup(m,c)")]
        [Action("RegWork(m,c)")]
        static void Reg(int m, int c)
        {
            requests = requests.Add(m, c);
            window = window.Remove(m);
        }

        [Requirement("Section ... : Message IDs must not be repeated")]
        static bool RegEnabled(int m) { return window.Contains(m); }

        [Requirement("Section ... : Requested credits must be > 0.")]
        static bool RegEnabled(int m, int c) { return c > 0; }

        [Action("ResSetup(m,c)")]
        [Action("ResWork(m,c)")]
        public static void Res(int m, int c)
        {
            for (int i = 1; i <= c; i++) window = window.Add(maxId + i);
            requests = requests.RemoveKey(m);
            maxId = maxId + c;
        }

        [Requirement("Section ... : Must be a pending credit request")]
        static bool ResEnabled(int m) { return requests.ContainsKey(m); }

        [Requirement("Section ... : Must not grant more credits than requested")]
        static bool ResEnabled(int m, int c) { return requests[m] >= c; }

        [AcceptingStateCondition]
        static bool IsAcceptingState() { return requests.IsEmpty(); }

        [StateInvariant("Section ... : Client must have enough credits")]
        static bool ClientHasEnoughCredits()
        {
            if (requests.Count == 0) return window.Count > 0;
            else return true;
        }
    }
}
```

terms) 在组合动作时被考虑，而不是方法（C# 代码）。第 14.3 节（下文）详细解释了动作是如何组合的。

动作 RegSetup(m, c)，其中 m 是消息 ID，c 是请求的信用数，其更新规则由方法 Reg 给出，该规则在状态变量 requests 中记录 m 有未决的 c 信用请求，并从窗口中移除 m。该更新规则的守护由两个名为 RegEnabled 的谓词（布尔方法）的合取定义（回顾，动作方法仅在所有启用条件为真时才启用）。第一个谓词要求 m 出现在窗口中，第二个谓词要求 c 为正。

与每个谓词关联的 Requirement 特性在模型程序与自然语言文档中的相应章节或段落之间建立了联系，并激励将启用条件拆分为两个谓词，而不是仅一个谓词。

动作 ResSetup(m, c)，其中 m 是消息 ID，c 是授予的信用数，其更新规则由动作方法 Res 给出。它向窗口添加新 ID 集合 {maxId + 1, ..., maxId + c}，如果 c 为零则该集合为空，记录新的最大 ID 为 maxId + c，并从待处理请求映射中移除 m。如果 m 是未决请求，且授予的信用数不超过请求的信用数，则该动作启用。

### 接受状态

识别没有待处理请求的状态很有用。从客户端的角度来看，这些是服务器稳定的状态；也就是说，服务器未在处理请求。信用模型程序的所有接受轨迹都必须以接受状态结束。

### 状态不变式

信用算法的一个重要属性是客户端不得饿死。换句话说，绝不应该出现客户端信用耗尽且无法发送进一步请求的情况。这并不意味着服务器在每个响应中都必须向客户端授予至少一个信用。可能客户端有待处理请求，这些请求最终会向客户端授予更多信用。因此，状态不变式是：如果没有待处理请求，则窗口必须非空。

### 探索

这里自然会产生一个问题：图 14.1 中的模型程序是否存在不安全状态，即从初始状态可达且违反状态不变式的状态。如果是这种情况，则应修改模型程序。

为了探索信用模型程序，我们使用一个有限状态机（FSM）模型程序，它将信用模型程序限制为有限状态集（参见

```
FSM(0, AcceptingStates(0),
Transitions t([0, RegSetup(0, 0, 0), 0), t(0, RegSetup(0, 1), 0),
t(0, ResSetup(0, 0), 0), t(0, ResSetup(0, 1), 0)),
Vocabulary ("ReqWork", "ReqWork"))
```

图 14.2. 信用模型的参数限制场景。

![](img/7e12713effe728945bb223d2587b52e8_246_0.png)

图 14.3. 图 14.1 和 14.2 中模型程序的组合。状态 2 违反图 14.1 中的状态不变式。

图 14.2）。FSM 禁用所有工作动作，并为 Setup 动作中的消息 ID 和信用提供具体参数域。我们可以将信用模型程序与 FSM 组合。生成的有限状态机如图 14.3 所示。我们可以看到状态 2 是不安全的，因为从状态 1 的动作 ResSetup(0, 0) 的更新规则会移除所有待处理请求且不添加任何信用，因此客户端无法发送进一步请求。

我们需要加强响应动作的启用条件，使得如果没有待处理请求且窗口为空，则授予的信用数必须至少为一。我们通过向信用模型添加额外的启用条件来实现这一点。

```
[Requirement("Section ... : Client must have enough credits")]
static bool ResEnabled1(int m, int c)
{
return requests.Count > 1 || window.Count > 0 || c > 0;
}
```

请注意，如果窗口为空且未授予任何信用，则在检查此启用条件时必须至少有两个待处理请求，因为响应动作的更新规则将移除其中一个请求。

```
FSM(0, AcceptingStates(0),
Transitions (t(0, ReqSetup(0, 2), 0), t(0, ReqSetup(1, 2), 0),
t(0, ResSetup(0, 0), 0), t(0, ResSetup(0, 1), 0), t(0, ResSetup(0, 2), 0),
t(0, ResSetup(1, 0), 0), t(0, ResSetup(1, 1), 0), t(0, ResSetup(1, 2), 0)),
Vocabulary("ReqWork", "ResWork")))
```

图 14.4. 信用模型程序的另一个场景 CreditsScenario2。消息 ID 为 0 和 1。请求请求两个信用。响应最多授予两个信用。

![](img/7e12713effe728945bb223d2587b52e8_247_0.png)

图 14.5. 图 14.4 中场景与修改后的信用模型程序的组合。

让我们考虑另一个场景，该场景允许使用两个消息 ID，并假设客户端始终请求两个信用，而服务器最多授予两个信用（参见图 14.4）。该场景与修改后的信用模型程序组合的完整探索如图 14.5 所示。

### 14.2.2 消息参数

识别那些可从模型程序状态推导出有限域的动作参数域很有用。这些域可用于使模型程序可探索。回顾，要使模型程序可探索，所有动作参数都必须具有有限域。例如，查看信用模型程序，我们可以看到服务器的所有响应都必须具有存在于 `requests` 映射中的消息标识符。此外，服务器授予的所有信用必须介于零和客户端请求的最大信用之间。我们将这些派生参数域作为另一个特性模型程序添加到 SP（参见图 14.6）。

请注意，此特性没有自己的状态变量。它是信用特性模型程序的*依赖特性*。我们也可以直接在图 14.1 的信用特性模型程序中添加注释，但将依赖特性保持分开对于可读性以及以后在组合中使用很有用。在某些情况下，不需要依赖特性，可以省略。

```
namespace SP
{
	[Feature]
	class MessageParameters
	{
		[Action("ReqSetup(m,c,_)")]
		[Action("ReqWork(m,_,_)")]
		static void Req([Domain("*")]int m, [Domain("*")]int c) {}
		static Set<int> M() { return Credits.requests.Keys; }
		static Set<int> C()
		{
			if (Credits.requests.Values.IsEmpty)
				return Set<int>.EmptySet;
			else
			{
				int maxCredits = Credits.requests.Values.Minimum();
				Set<int> res = Set<int>.EmptySet;
				for (int c = 0; c <= maxCredits; c++) res = res.Add(c);
				return res;
			}
		}

		[Action("ReqSetup(m,_)")]
		[Action("ReqWork(m,_,_)")]
		static void Req([Domain("Req*")]int m) {}
		static Set<int> ReqM() { return Credits.window; }

		[Action]
		static void Cancel([Domain("Cancel*")]int m) { }
		static Set<int> CancelM() { return Credits.requests.Keys; }
	}
}
```

图 14.6. 消息参数。

## 14.2.3 取消特性

协议的取消特性使客户端能够取消已发送到服务器的请求。为了取消之前发送的消息 ID 为 k 的请求，客户端向服务器发送一个 Cancel 请求，该请求通过在消息中包含 ID k 来标识要取消的请求。取消请求是一种“元”请求，因为它不触发其自身的响应，除了 k 之外没有单独的 ID，



并且它不被视为积分功能的一部分；也就是说，客户端不能使用 `Cancel` 请求来获取更多积分。取消功能的模型程序如图 14.7 所示。

### 状态变量

取消模型程序有一个状态变量 `mode`，其值是待处理请求 ID 的映射，记录每个条目是否已由客户端发送或取消。最初没有请求被发送或取消，因此 `mode` 的值为空映射。

### 操作

取消模型程序的操作词汇包含上面列出的所有操作符号。所有操作中都忽略 credits 字段。

`Setup` 或 `Work` 请求的更新规则会更新该请求 ID 的 mode，以指示请求已发送到服务器。启用条件是相同 ID 的请求未处于待处理状态。

`Cancel` 请求对所有请求都启用。这是为了避免客户端和服务器之间的竞争条件。除被取消的请求实际上已发送到服务器且尚未取消或完成外，`Cancel` 请求不得对服务器的行为产生任何影响。

响应操作的更新规则会移除待处理请求。响应操作的第三个参数是 status 字段。status 字段的值指示请求的操作是否已由服务器取消或完成。如果响应的 status 为 `Cancelled`，则必须是客户端发送了相应请求的取消。请注意，客户端可能尝试取消请求，但取消到达服务器时已太晚，服务器已经完成了该请求。因此，对于客户端已取消的请求的响应，其 status 可能是 `Cancelled` 或 `Completed`。

### 探索

让我们来看取消模型程序的一个特定场景。首先请注意，模型程序对所有消息 ID 的行为一致，且不同消息 ID 的操作之间没有交互或依赖。因此，只需固定一个消息 ID，例如 2。一种方便的方法是使用图 14.8 中显示的 FSM 场景。请注意，该场景通过将操作包含在 FSM 的词汇中来禁用所有工作操作。图 14.8 的场景与取消模型程序的组合如图 14.9 所示。

为了进行目视检查和验证，选择一小组参数很重要。例如，如果我们将另一个消息 ID 3 添加到图 14.8 的场景中，也就是说，我们考虑图 14.10 中的 FSM 并将其与

```
namespace SP
{
    enum Mode { Sent, CancelRequested }
    enum Status { Cancelled, Completed }

    [Feature]
    class Cancellation
    {
        static Map<int, Mode> mode = Map<int, Mode>.EmptyMap;

        [Action("*ReqSetup(m___,s__)")]
        [Action("*ReqWork(m___,s__)")]
        static void Req(int m) { mode = mode.Add(m, Mode.Sent); }
        static bool ReqEnabled(int m) { return !mode.ContainsKey(m); }

        [Action]
        static void Cancel(int m)
        {
            if (mode.ContainsKey(m) && mode[m] == Mode.Sent)
                mode = mode.Override(m, Mode.CancelRequested);
        }

        [Action("*ResSetup(m___,s__)")]
        [Action("*ResWork(m___,s__)")]
        public static void Res(int m, Status s)
        {
            mode = mode.RemoveKey(m);
        }

        public static bool ResEnabled(int m, Status s)
        {
            return mode.ContainsKey(m) &&
                   (s == Status.Cancelled || mode[m] == Mode.CancelRequested);
        }

        [AcceptingStateCondition]
        static bool IsAcceptingState() { return mode.IsEmpty; }
    }
}
```

图 14.7. 取消功能模型程序。

```
FSM(0, AcceptingStates(0),
 Transitions (t(0, Cancel(2, 0)), t(0, ReqSetup(2, 0)), t(0, ResSetup(2, 0))),
 Vocabulary("ResWork", "ReqWork"))
```

图 14.8. 用于限制取消模型程序的场景。

![](img/7e12713effe728945bb223d2587b52e8_251_0.png)

图 14.9. 图 14.7 中的取消模型程序与图 14.8 中的场景的组合。状态上的标签显示 mode 的值。

```
FSM(0, AcceptingStates(0),
 Transitions (t(0, Cancel(2, 0)), t(0, ReqSetup(2, 0)), t(0, ResSetup(2, 0)),
 t(0, Cancel(3, 0)), t(0, ReqSetup(3, 0)), t(0, ResSetup(3, 0))),
 Vocabulary("ResWork", "ReqWork"))
```

图 14.10. 另一个用于限制取消模型程序的场景。

取消模型程序，那么复杂度随状态数呈二次增长（与状态数的平方成正比），如图 14.11 所示，因为不同消息 ID 的 mode 是独立的。

## 14.2.4 命令功能

我们考虑的第三个协议功能规定，如果请求和响应消息具有相同的消息标识符，则命令字段也必须相同（参见图 14.12）。该模型程序的操作词汇包括除 Cancel 之外的所有操作符号。

![](img/7e12713effe728945bb223d2587b52e8_252_0.png)

图 14.11. 图 14.7 中的取消模型程序与图 14.10 中的场景的组合。转换上的标签由操作符号缩写。

### 状态变量

该模型程序使用命令枚举 `cmd`。`cmd` 的每个元素 `x` 用于将 `x` 请求与 `x` 响应关联起来。状态变量 `cmd` 将消息 ID 映射到命令。

### 操作

每个操作都有单独的更新规则。当客户端发出带有命令 `X` 和消息 ID `m` 的请求时，更新规则使用 `cmd` 变量记录该请求。仅当请求未处于待处理状态时，请求才启用。当服务器使用消息 ID `m` 响应时，该响应中的命令必须是 `cmd` (`m`)。请注意，此模型程序中同时忽略 credits 和 status 字段。

### 探索

在这种情况下，该模型程序相当简单。可视化此模型程序的场景仍然很有用。我们使用图 14.13 中的 FSM。此 FSM 与命令模型程序的组合如图 14.14 所示。

## 14.2.5 设置功能

我们在此建模的第四个也是最后一个协议功能是协议的初始设置阶段。在协议初始化之前，客户端必须向服务器发出设置请求，服务器必须响应设置已完成。一旦协议初始化，`Setup` 命令将不再可发出。我们可以将此功能建模为图 14.15 所示的 FSM。

请注意，在此模型程序中，设置响应中除 status 字段外的所有字段都被忽略。设置模型程序的词汇中不包括 `Cancel`。

```
namespace SP
{
 enum CMD { Setup, Work }
 [Feature]
 public class Commands
 {
     static Map<int, CMD> cmd = Map<int, CMD>.EmptyMap;

     [Action("ReqSetup(m,_)")]
     static void ReqSetup(int m) { cmd = cmd.Add(m, CMD.Setup); }
     static bool ReqSetupEnabled(int m) { return !cmd.ContainsKey(m); }

     [Action("ResSetup(m,_)")]
     static void ResSetup(int m) { cmd = cmd.RemoveKey(m); }
     static bool ResSetupEnabled(int m)
     {
         return cmd.ContainsKey(m) && cmd[m] == CMD.Setup;
     }

     [Action("ReqWork(m,_)")]
     static void ReqWork(int m) { cmd = cmd.Add(m, CMD.Work); }
     static bool ReqWorkEnabled(int m) { return !cmd.ContainsKey(m); }

     [Action("ResWork(m,_)")]
     static void ResWork(int m) { cmd = cmd.RemoveKey(m); }
     static bool ResWorkEnabled(int m)
     {
         return cmd.ContainsKey(m) && cmd[m] == CMD.Work;
     }

     [AcceptingStateCondition]
     static bool IsAcceptingState() { return cmd.IsEmpty(); }
 }
}
```

图 14.12. 命令功能模型程序。

```
FSM(0, AcceptingStates(0),
 Transitions(t(0,ReqSetup(3),0), t(0,ReqWork(4),0),
             t(0,ResSetup(3),0), t(0,ResWork(4),0)))
```

图 14.13. 用于限制命令模型程序的场景。





![](img/7e12713effe728945bb223d2587b52e8_254_0.png)

图 14.14. 图 14.12 中命令模型程序与图 14.13 中有限状态机的组合。状态上的标签显示 cmd 的值。

![](img/7e12713effe728945bb223d2587b52e8_254_1.png)

```
FSM("Inactive", AcceptingStates ("Active"),
Transitions(t ("Inactive",ReqSetup(),"Activating"),
t ("Activating",ResSetup(____,STATUS("Cancelled")),"Inactive"),
t ("Activating",ResSetup(____,STATUS("Completed")),"Active"),
t ("Active",ReqWork(),"Active"),
t ("Active",ResWork(),"Active"))
```

图 14.15. 设置模型程序。

## 14.2.6 组合特性

让我们现在考虑所有特性的组合。我们还需要一些场景来限制参数域，以便组合的模型程序可被探索。我们考虑图 14.16 中所示的两个场景。

场景 `CreditScenario` 描述了一个客户端，它始终使用最小可用请求 ID，并在发送请求时申请两个信用额度。该场景还将请求数量限制为三个。此外，该场景描述了一个“慷慨”的服务器，它始终向客户端授予最大数量的信用额度。请注意，此场景模型程序是信用模型程序的依赖特性，因此不能独立于它进行探索。

第二个场景，称为 `CancelScenario`，描述了一个客户端，它仅取消最后发送的请求，并且仅当有多个请求待处理时才取消。此场景也是示例协议模型的依赖特性，因为它引用了取消模型程序的状态。

图 14.16 中所有特性与场景组合的示例协议模型的完整探索如图 14.17 所示。注意特性如何通过同步对共享符号的操作进行交互。组合模型程序的允许操作轨迹属于各个模型程序轨迹的交集。

有效操作轨迹如图 14.18 所示。在此轨迹中，所有请求均已完成，尽管请求 1 已由客户端取消。响应操作中的状态字段来自取消模型程序，而允许的消息 ID 来自信用模型程序。设置必须先于工作的事实是由于设置模型程序。在状态 2 中，信用模型程序的窗口是集合 {3, 4, 5, 6}，所有映射值状态变量均为空映射。如果我们删除服务器始终授予最大信用额度的限制，我们将获得一个表示给定客户端行为下所有有效服务器行为的状态转换图。该状态图将有 24 个状态和 62 个转换。每个有效轨迹的最终状态将具有等于 {3}、{3, 4}、{3, 4, 5} 或 {3, 4, 5, 6} 中某个集合的信用窗口，具体取决于服务器在响应中实际授予的信用额度数量。

为了对行为进行可视验证，将探索的状态空间大小限制在完整状态空间的一小部分是有用的。但是，如果客户端由测试人员控制且服务器仅由测试人员观察，则不应限制服务器的行为，以便将组合用作测试 oracle。限制组合中的可观察行为可能导致测试期间出现假阴性。使用可观察操作进行测试是第 16 章的主题。

```
namespace SP
{
    [Feature]
    public static class CreditScenario
    {
        static readonly Set<int> C = new Set<int>(2);
        static Set<int> M()
        {
            if (Credits.window.IsEmpty)
                return Set<int>.EmptySet;
            else
                return new Set<int>(Credits.window.Minimum());
        }

        [Action("*RegSetup(m, c)")]
        [Action("*ReqWork(m, c)")]
        static void Reg([Domain("M*")]int m, [Domain("*C")]int c) { }
        static bool RegEnabled(int m) { return m < 3; }

        [Action("*ResSetup(m, c)")]
        [Action("*ReqWork(m, c)")]
        static void Res(int m, int c) {}
        static bool ResEnabled(int m, int c)
        {
            return Credits.requests.ContainsKey(m) &&
                   Credits.requests[m] == c;
        }
    }

    [Feature]
    public static class CancelScenario
    {
        static Set<int> M()
        {
            if (Cancellation.mode.Keys.Count < 2)
                return Set<int>.EmptySet;
            else
                return new Set<int>(Cancellation.mode.Keys.Minimum());
        }

        [Action]
        static void Cancel([Domain("M*")]int m) { }
        static bool CancelEnabled(int m)
        {
            return Cancellation.mode[m] == Mode.Sent;
        }
    }
}
```

图 14.16. 用于与协议特性组合的两个场景。

![](img/7e12713effe728945bb223d2587b52e8_257_0.png)

图 14.17. 包含图 14.16 中场景的示例协议模型的完整探索。

![](img/7e12713effe728945bb223d2587b52e8_257_1.png)

图 14.18. 图 14.17 中的有效操作轨迹。

### 14.3 模型程序组合的属性

回顾第 7.3 节，在组合下，模型程序为共享操作同步步骤，并交错不在其共同操作词汇表中的操作。我们现在更详细地描述操作是如何组合的，同时考虑操作符号和参数，包括占位符 _（下划线）。请记住，在组合操作时考虑的是操作（术语），而不是操作方法（C# 代码）。

当组合模型程序的操作词汇表相同时，有时更容易推理组合的属性。为此，我们使用一个简单的转换。非共享操作的交错效果是通过将不在词汇表中的操作视为自环来实现的。我们将模型程序 M 相对于一组操作符号 a1, ..., ak 转换为称为 M 对 a1, ..., ak 的循环扩展的新模型程序，如下所示。对于 M 的操作词汇表中不在其中的每个操作符号 a1，添加一个针对 a1 的平凡守护更新规则，其启用条件为 true，且其更新规则不产生任何状态更新，即，每个符号为 a1 的操作在 M 的所有状态中都产生一个自环。实际上，此转换并未显式执行，而是内置于模型程序的乘积操作中。

例如，考虑图 14.15 中的设置模型程序。设置模型程序对 Cancel 的循环扩展，称为 SetupC，具有额外的循环转换：

```
t("Inactive", Cancel(), "Inactive")
t("Activating", Cancel(), "Activating")
t("Active", Cancel(), "Active")
```

操作（符号）的元数是它所采用的参数或参数数量。在描述模型程序时，通常方便省略其守护更新规则未引用的操作的尾随参数。例如，在示例协议模型中，取消操作的元数为一，请求操作的元数为二，响应操作的元数为三。给定元数为 k 的操作符号 f，我们经常使用缩写形式 f(i1,...,ii)（其中 0 ≤ i ≤ k）来表示术语 f(i1,...,ii, _, ..., _)，其中带有 k − i 个尾随下划线（称为占位符）。例如，Cancel() 表示 Cancel(_)。带有占位符的操作实例是将其中一些（或没有）占位符替换为具体值的结果。带有占位符的轨迹是带有占位符的操作序列，而带有占位符的轨迹的实例是其中一些占位符的实例化。我们经常说轨迹，意指可能包含占位符的轨迹。当操作或轨迹没有占位符时，我们说它是 *具体*。如果模型程序的轨迹有占位符，那么它的任何实例也是该模型程序的轨迹，因为占位符表明相应的参数相对于此模型程序没有行为意义。

1 从形式上讲，每个占位符的出现都表示一个新的逻辑变量。没有逻辑变量的术语称为“基项”。

```
ReqSetup(), ResSetup(__,STATUS("Completed")), ReqWork()
```

是设置模型程序的轨迹，而

```
ReqSetup(), ResSetup(), ReqWork()
```

则不是，因为它的以下实例不是设置模型程序的轨迹。

```
ReqSetup(), ResSetup(__,STATUS("Cancelled")), ReqWork()
```

两个轨迹 *匹配* 如果它们有一个共同实例。请注意，两个没有占位符的轨迹当且仅当它们相等时才匹配。例如，轨迹

```
ReqSetup(1,2), ResSetup(1,_,STATUS("Completed")), ReqWork(_,3)
```

是轨迹

```
ReqSetup(1), ResSetup(__,STATUS("Completed")), ReqWork()
```

的实例²，也是轨迹

```
ReqSetup(_,2), ResSetup(1), ReqWork(_,3)
```

的实例。请注意，上述轨迹都不是 *具体*。

### 14.3.1 轨迹交集

M1 × M2 的一个所需属性是，M1 × M2 的所有轨迹集合是 M1 对 A2 的循环扩展（称为 M1′）的所有轨迹集合与 M2 对 A1 的循环扩展（称为 M2′）的轨迹集合的交集。此属性之所以重要，是因为它使得可以在以下意义上对轨迹进行组合推理。如果 M1′ 的所有轨迹都满足属性 p，且 M2′ 的所有轨迹都满足属性 q，那么 M1 × M2 的所有轨迹都同时满足属性 p 和 q。轨迹交集属性成立的一个充分条件是 M1 和 M2 不共享任何状态变量。

让 M1 成为图 14.15 中的设置模型程序，让 M2 成为图 14.7 中的取消模型程序。首先，让我们看看模型程序 M1 × M2 是如何构建的。M1 × M2 的状态变量是 M1 和 M2 的状态变量的并集。让我们称 M1 的状态变量为 setMode；它可以取三个值之一

² 事实上，它是两个轨迹的 *最一般公共实例*；即，两个轨迹的任何其他实例也是最一般公共实例的实例。





值为 "Inactive"、"Activating" 或 "Active"。setupMode 的初始值为 "Inactive"。M = M1 × M2 中 ResSetup 的受保护更新规则可以表示为

```csharp
[Action("ResSetup(m_,_s)")]
public static void ResSetup(int m, Status s)
{
    mode = mode.RemoveKey(m);
    if (s == Status.Cancelled)
        setupMode = "Inactive";
    else
        setupMode = "Active";
}

public static bool ResSetupEnabled(int m, Status s)
{
    return
        setupMode == "Activating" &&
        mode.ContainsKey(m) &&
        (s == Status.Cancelled || mode[m] == Mode.CancelRequested);
}
```

M1 × M2 中 ReWork 的受保护更新规则可以表示为

```csharp
[Action("ReWork(m_,_s)")]
public static void ReWork(int m, Status s)
{
    mode = mode.RemoveKey(m);
}

public static bool ReWorkEnabled(int m, Status s)
{
    return
        setupMode == "Active" &&
        mode.ContainsKey(m) &&
        (s == Status.Cancelled || mode[m] == Mode.CancelRequested);
}
```

在 M1 × M2 中，Cancel 的受保护更新规则与 M2 中相同，因为在 M1 中 Cancel 是一个自环。以下是 M1 × M2 的一个轨迹：

```
ReqSetup(3)
ResSetup(3,_,STATUS ("Completed"))
ReWork(7)
Cancel(7)
ReWork(7,_,STATUS ("Completed"))
```

它显然也是 $M_2$ 的一个轨迹。它也是 `SetupC` 的一个轨迹，因为它是以下轨迹的一个实例：

```
ReqSetup()
ResSetup(__,STATUS("Completed"))
ReWork()
Cancel()
ReWork()
```

### 14.3.2 横切关注点

为不同的功能编写单独的模型程序，并使用产品构造来创建产品，通常比直接创建产品更容易。直接创建产品时，必须考虑不同功能的状态变量的所有可能组合。此外，可以通过添加更多功能模型程序来逐步开发完整的模型程序，而无需更改现有程序。

创建单独模型程序的另一个优势是，它有助于通过使用不同的状态变量来分离横切关注点，从而简化组合推理。例如，想象一个包含 SP 所有功能的单功能模型程序。这样做时，自然会引入一个单一状态变量，将请求 ID 映射到复合 "请求信息" 值。请求信息描述了给定状态下待处理请求的相关信息，即与其关联的命令、请求模式和请求的信用点数量。现在对功能进行单独分析需要相当复杂的分析技术，因为不同功能的状态信息存储在共享状态变量中。

### 14.3.3 轨迹包含

对于场景控制，有时引用模型程序中某个功能的状态变量以便为其编写场景很有用。换句话说，给定一个模型程序 $M$，其中功能 $F_1$ 是契约，而 $M$ 的一个依赖功能 $F_2$ 可以读取 $F_1$ 的状态变量，但不能更改这些变量的值。在这种情况下保持的一个属性是，$M[F_1]$ 的轨迹集是 $M[F_1, F_2]$ 的轨迹集的超集。这种功能的使用通常是安全的，因为不会产生新的轨迹。

依赖功能用于场景控制的两个典型用途是状态依赖的参数生成和启用条件强化。本章前面已通过图 14.16 中的 `CreditScenario` 场景说明了这两种用法。

## 14.4 使用组合和功能的建模技术

组合和功能可用于多种不同目的。本书已通过大量示例对此进行了说明。本节将根据以下主题简要总结这些技术：

- 功能导向建模
- 场景控制
- 参数生成
- 属性检查
- 状态细化

### 14.4.1 功能导向建模

这是本章的主题。其思想是将大型系统划分为独立的功能。每个功能有一个模型程序。所有功能模型程序的组合是整个系统的模型程序。这有助于分离关注点，并有助于保持各个功能模型程序的可管理大小。当功能使用不相交的状态变量时，是引入单独的模型程序（使用不同的命名空间）还是使用单个模型程序（使用单个命名空间）并配合多个 Feature 类，是一种风格问题。

### 14.4.2 场景控制

场景控制最常见的风格是编写一个 FSM 模型程序，描述特定的动作模式。这种模式通常是一个正则表达式（另请参见本节的练习 4）。对于测试，通常有一个启动阶段，由特定的动作序列组成，将被测系统驱动到特定状态，接着是一个探索阶段，允许大多数动作被穷举探索，最后是一个最终化阶段，再次由特定的动作序列组成，导致被测系统被清理，以便可以启动新的测试运行。

对于场景控制，还可以使用模型程序的依赖功能来进行状态依赖的启用条件强化。

### 14.4.3 参数生成

FSM 模型程序的典型用途是限制契约模型程序中动作的参数域，以便契约模型程序与 FSM 场景的组合是可探索的。

### 14.4.4 属性检查

可以编写一个模型程序来描述时态属性，该属性描述契约的“坏”行为。例如，某个动作模式会导致一个状态，其中属性模型程序中的安全条件被违反。契约模型程序与属性模型程序的组合可以用于安全性分析探索（如我们在第 7 章第 7.5 节中演示的那样）。

还可以在单独的功能中编写一个状态依赖条件，该条件读取多个功能的状态变量，并定义跨越这些功能的全局安全条件。这里假设功能模型程序使用不同的状态变量，因此安全条件不特定于任何单个功能模型程序。

### 14.4.5 状态细化

可以使用组合来抽象子行为的细节。其思想如下。假设你有一个模型程序 `A`，包含两个动作 `StartB()` 和 `FinishB()`。还有另一个模型程序 `B`，描述 `B` 的行为。`A` 和 `B` 共有的唯一动作符号是 `StartB()` 和 `FinishB()`。当 `A` 单独探索时，`StartB()` 会导致一个状态 "`B-Is-Working`"，其中唯一启用的动作是 `FinishB()`。`B` 中最初启用的唯一动作是 `StartB()`，`B` 的最后一个动作是 `FinishB()`。`A` 和 `B` 的组合提供了状态 "`B-Is-Working`" 的细化，其中包含了 `B` 的所有行为。

### 14.5 练习

- 1. 完成在第 14.3.1 节中为所有动作开始的 $M_1 \times M_2$ 的模型程序 $M$。使用 mcv 使自己相信 $M$ 的轨迹与 $M_1 \times M_2$ 的轨迹相同。
- 2. 将上一个练习扩展为还包括信用点模型程序和命令模型程序。
- 3. 编写一个具有两个功能 $F_1$ 和 $F_2$ 的模型程序 $M$，使得 $F_1$ 和 $F_2$ 共享状态变量并使用相同的动作 $A$ 和 $B$，且 $M$ 的轨迹集 *不是* $M$ 限制到 $F_1$ 的轨迹集与 $M$ 限制到 $F_2$ 的轨迹集的交集。使用 mcv 检查结果。
- 4. 编写一个实用程序，给定动作上的正则表达式（可能包括占位符），生成相应的 FSM。

## 15 建模对象

在前面的章节中，我们展示了模型程序的状态变量如何表示为在给定 C# 命名空间中声明的类的字段。到目前为止，在我们的介绍中，这些字段都是全局的，即使用 `C# static` 关键字声明。在本章中，我们展示了如何编写模型程序以使用基于结构的字段作为状态变量。这有时称为 _面向对象_ 的建模风格。

我们还将展示如何将 C# 类的实例（“对象”）视为抽象标识符。在探索模型时，像对象 ID 这样的抽象值可以被视为等价类。忽略那些在对象 ID 选择上与先前状态结构相同的状态，可以使探索更高效。

面向对象的建模风格并无根本之处；等价行为也可以使用第 10 章中介绍的基于结构的风格来表达。使用对象的动机主要是方便。许多程序员熟悉面向对象风格，以这种风格编写模型有时可以提高其可读性。

### 15.1 将实例变量作为字段映射

像映射这样的结构可以用于编码“按实例”出现的状态。例如，我们可以使用映射来建模工资系统：

```csharp
namespace Payroll1
{
    class Employee : CompoundValue
    {
        public readonly int id;
        public Employee(int id) { this.id = id; }
    }
}
```



```
static class Contract
{
    static Map<Employee, int> salary = Map<Employee, int>.EmptyMap;
    // ...
}
}
```

在这个示例中，每个员工都有一个薪水。有一个名为 `salary` 的状态变量，它将 `Employee` 值映射到表示员工薪酬率的整数。值 `Employee(1)` 可能与薪水 200 相关联。`salary` 字段是一个 *字段映射* 的示例，即将对象标识符与关联数据值关联的表。字段映射是一种在单个状态变量中对按实例出现的状态元素进行编码的方式。请注意，`salary` 字段本身是全局的（C# 中的 `static`）。

引入像 `Employee` 这样的标识符类是一种建模惯用法，它允许我们构建任意对象图，并具有可独立更新的字段。例如，我们使用字段映射将薪水视为单独的状态元素。类型 `Employee` 为 `salary` 字段映射提供键。`Employee` 类仅包含建立标识的字段。其他类型的数据被排除在外。

当我们希望对可能包含循环引用的 *对象图* 进行编码时，字段映射惯用法尤其有用。例如，员工可能有一个“备份联系人”，在员工缺席时处理工作。备份联系人可能在对象图中引入循环引用。（A 将 B 作为备份联系人，反之亦然。）

请注意，不可能向像 `Employee` 类这样的复合值类型添加“备份联系人”字段。您可能还记得，在第 10.3 节中，像 `Employee` 这样的复合值是具有结构相等性的不可变类型。此类类型的字段之间不可能存在循环引用。

由于按实例独立更新字段的惯用法很常见，像 C# 这样的面向对象语言为实例字段提供了内置支持。NModel 框架通过一个在后台实现字段映射的特殊类来支持实例字段。这个类称为 `LabeledInstance<T>`。您必须使用此类（或其子类）在 NModel 中对对象进行编程。以下是一个示例：

```
namespace Payroll2
{
    class Employee : LabeledInstance<Employee>
    {
        int salary;

        public override void Initialize() { this.salary = 0; }
// ...
}
}
```

模型程序 Payroll1 和 Payroll2 行为相似。在面向对象的 Payroll2 中，NModel 框架会自动为薪水创建字段映射。字段映射将记录类 Employee 的每个可达实例的关联值。如果对象出现在全局状态变量中，或者出现在可达对象的实例字段中，则该对象是可达的。可达性将在第 15.2 节中更详细地讨论。

当被类型 τ 继承时，LabeledInstance<T> 类提供以下功能：

- 如上所述，τ 的实例字段的隐式字段映射。
- τ 的每个实例的序列化术语标签。例如，类 Employee 的第一个实例可能在动作参数中显示为术语 Employee(1)。术语标签在组合中的作用在第 15.3 节中讨论。术语标签在测试构架中的作用在第 15.4 节中讨论。
- 名为 new 的类型 τ 的参数生成器。您可以在动作参数上使用特性 [Domain("new")]，以便在需要新对象时出现。这在第 15.2 节中介绍。
- 一个名为 Create 的静态工厂方法。当需要在方法中创建 τ 的实例时，此工厂方法用于替代 C# 的 new 运算符。这是一个高级功能；大多数模型程序将使用参数生成器 [Domain("new")] 作为引入新对象的方式，而不是使用 Create 工厂方法。
- 一个虚方法 Initialize。模型程序应为类型 τ 重写此方法，并将所有实例字段重置为其初始状态。

在以下各节中，我们将介绍一些与使用 LabeledInstance<T> 进行面向对象建模相关的主题。

### 15.2 创建实例

每当您对对象进行建模时，都必须处理实例化问题。实例如何产生？它们如何被删除？

例如，我们可以扩展员工示例，添加向系统中添加和删除员工的动作。这里我们以面向对象的风格进行编程，但不使用 LabeledInstance，而是在代码中显式管理 ID 和字段映射。

```
namespace Payroll
{
    class Employee : CompoundValue
    {
        public readonly int id;
        public Employee(int id) { this.id = id; }
    }

    static class Contract
    {
        static int nextId = 1;
        static Set<Employee> allEmployees = Set<Employee>.EmptySet;
        static Map<Employee, int> salary = Map<Employee, int>.EmptyMap;

        static Set<Employee> NextEmployee()
        {
            return new Set<Employee>(new Employee(nextId));
        }

        [Action]
        static void CreateEmployee( [Domain("NextEmployee")] Employee emp)
        {
            nextId = nextId + 1;
            allEmployees = allEmployees.Add(emp);
            salary = salary.Add(emp, 0); // default salary
        }

        [Action]
        static void DeleteEmployee( [Domain("allEmployees")] Employee emp)
        {
            allEmployees = allEmployees.Remove(emp);
            salary = salary.RemoveKey(emp);
        }

        [Action]
        static void SetSalary( [Domain("allEmployees")] Employee emp, int x)
        {
            salary = salary.Override(emp, x);
        }
    }
}
```

此示例展示了维护字段映射的基础知识。有一个名为 CreateEmployee 的动作用于实例化新对象。DeleteEmployee 动作从状态中删除先前创建的员工。SetSalary 动作更改给定员工的薪水（override 是 Map 上的一个方法）。

| Trace 1 | Trace 2 |
|---|---|
| CreateEmployee(Employee(1)) | CreateEmployee(Employee(1)) |
| SetSalary(Employee(1), 200) | CreateEmployee(Employee(2)) |
| CreateEmployee(Employee(2)) | DeleteEmployee(Employee(1)) |
| SetSalary(Employee(2), 400) | SetSalary(Employee(2), 400) |
| DeleteEmployee(Employee(1)) | |

Trace 1 和 Trace 2 产生相同的最终状态。在此状态下，状态变量的值为

- nextId = 3
- allEmployees = Set<Employee>(Employee(2))
- salary = Map<Employee, int>(Employee(2), 400)

此示例表明，您可以仅使用前几章介绍的功能来对实例进行建模。

现在，让我们使用 C# 实例字段展示这个相同的示例。这是在 NModel 中进行面向对象编程的一个示例。

```
namespace Payroll2
{
    class Employee : LabeledInstance<Employee>
    {
        static Set<Employee> allEmployees = Set<Employee>.EmptySet;
        int salary;

        [Action]
        static void CreateEmployee([Domain("new")] Employee emp)
        { allEmployees = allEmployees.Add(emp); }

        [Action]
        [Domain("allEmployees*")]
        void DeleteEmployee()
        { allEmployees = allEmployees.Remove(this); }

        [Action]
        [Domain("allEmployees*")]
        void SetSalary(int x)
        { this.salary = x; }

        public override void Initialize()
        { this.salary = 0; }
    }
}
```

如果您将此版本与前面的示例进行比较，会注意到我们为薪水引入了一个 C# 实例字段。此外，实例方法替换了一些用于动作的静态方法。

实例创建的方法也有所不同。为 `CreateEmployee` 提供参数值的 `Domain` 特性将字符串 `"new"` 作为其参数。NModel 框架为每个继承 `LabeledInstance<T>` 的类提供一个参数生成器函数。

此示例的两个版本具有完全相同的可能轨迹。例如，`Payroll1` 和 `Payroll2` 都可能具有以下轨迹：

```
CreateEmployee (Employee (1))
SetSalary (Employee (1), 200)
CreateEmployee (Employee (2))
SetSalary (Employee (2), 400)
DeleteEmployee (Employee (1))
```

如果您检查状态，会发现建模工具为您维护了薪水字段的字段映射。它还维护了下一个要分配的对象 ID 的状态。

为实例字段创建的字段映射的键包含该类的所有可达实例。在上面所示的示例轨迹结束时，只有一个可达对象，即 `Employee (2)`。像 `DeleteEmployee (Employee (1))` 这样的动作可以消除薪水字段映射中的一个元素，因为当 `Employee (1)` 从 `allEmployees` 字段中移除时，它就变得不可达了。

请注意，模型程序的动作可以是实例方法。在这种情况下，`this` 参数成为动作的第一个参数。附录 A.1.3 更详细地描述了 C# 方法的参数如何对应模型程序动作的参数。

此外，模型程序的动作词汇由不同的符号组成。不支持动作名称的重载。动作名称应选择得易于理解且无歧义。例如，我们使用了 `CreateEmployee`，而不是较短的名称 `Create`，因为后者更容易与其他数据类型关联的动作名称冲突。





## 15.3 对象 ID 与组合

无论模型程序是否采用面向对象风格编写，在组合过程中均不可见。各种类型的模型程序均可组合。本节将解释其工作原理。

当类 \(\tau\) 继承 `LabeledInstance<T>` 基类时，它会为 \(\tau\) 的实例获得一个内置的术语标签。默认情况下，术语标签使用类 \(\tau\) 的名称作为术语的函数符号，并使用整数值作为术语的参数。例如，在模型程序 `Payroll12` 中，`Employee` 类的实例具有类似 `Employee(1)`、`Employee(2)` 等标签。

当类型 \(\tau\) 的对象作为操作的参数出现时，将使用该对象的术语标签。在参数中使用术语提供了一层语法隔离。这使我们能够组合任意模型程序，无论它们是采用面向对象风格编写，还是使用复合值类型或作为有限状态机编写。

例如，假设我们有以下作为有限状态机描述的场景：

```
FSM(0, AcceptingStates(2), Transitions{
    t(0, CreateEmployee(Employee(1)), 1),
    t(1, CreateEmployee(Employee(2)), 2),
    t(2, SetSalary_( 0, 2), 2),
    t(2, SetSalary_( 200, 2)),
    Vocabulary("CreateEmployee", "SetSalary", "DeleteEmployee"))
```

此场景 FSM 允许创建两名员工。随后，它允许任意数量的 `SetSalary` 操作，使用 `0` 或 `200` 作为薪资参数。它明确禁止任何 `DeleteEmployee` 操作。图 15.1 以图形方式显示了此内容。

此 FSM 可与模型程序 `Payroll12` 组合。图 15.2 显示了组合的结果。

请注意，FSM 未定义对象或 .NET 类型。只需 FSM 与 `Payroll12` 模型程序在术语词汇（如 `Employee(1)`、`Employee(2)` 等）上达成一致即可。当模型程序 `Payroll12` 看到类似 `Employee(1)` 的术语时，它知道将此术语解释为其上下文中 `Employee` 类的一个实例。

NModel 框架允许您通过 `[Sort]` 属性选择除类型名称以外的符号。例如，如果我们希望标签采用 `Emp(1)`、`Emp(2)` 等形式，可以将 `[Sort("Emp")]` 注释添加到类 `Employee`。

甚至可以使用派生类编程您自己的 `ModelProgram` 类型。只要为操作和数据元素选择相同的词汇，就可以与任何其他 `ModelProgram` 类型进行组合。

![](img/7e12713effe728945bb223d2587b52e8_271_0.png)

![](img/7e12713effe728945bb223d2587b52e8_271_1.png)

## 15.4 针对对象的测试框架注意事项

前一节中描述的术语标签也用于测试框架。换句话说，无论模型程序是否采用面向对象风格表达，测试框架方法都将相同。图 15.3 显示了这一点。

```
namespace PayrollImpl
{
	class XyzEmployee
	{
		int salary = 0;
		bool active = true;

		public void SetSalary(int x) { this.salary = x; }
		public void Delete() { this.active = false; }
		static public XyzEmployee Create() { return new XyzEmployee(); }
	}

	class Stepper : IStepper
	{
		static Dictionary<IComparable, XyzEmployee> employees =
			new Dictionary<IComparable, XyzEmployee>();

		public CompoundTerm DoAction(CompoundTerm action)
		{
		switch (action.Name)
		{
		case "CreateEmployee":
			XyzEmployee emp = XyzEmployee.Create();
			employees.Add(action[0], emp);
			return null;

		case "DeleteEmployee":
			XyzEmployee emp2 = employees[action[0]];
			emp2.Delete();
			return null;

		case "SetSalary":
			XyzEmployee emp3 = employees[action[0]];
			int value = (int) action[1];
			emp3.SetSalary(value);
			return null;

		default:
			throw new Exception("Unknown action");
		}
		}

		public void Reset() { employees.Clear(); }
	}
}
```

图 15.3. Payroll2 的实现和测试框架。

测试框架最重要的部分是由测试框架维护的字典。该字典跟踪实现对象与模型程序术语标签之间的对应关系。

## 15.5 抽象值与同构状态

有时，将某些值视为抽象值很有用。在此意义上，抽象值是其唯一操作是相等性的值。例如，在本章的 Payroll 模型程序中，我们可以将 Employee 类型的值视为抽象值。

在枚举模型程序的可能状态时，排除那些在结构上与先前见过的状态相同，仅在抽象值的术语标签选择上有所不同的状态通常很有用。我们称任何两个这样的状态为同构状态。同构概念来自数学，指结构保持变换。

让我们看一个示例。如果您检查图 15.2 的状态，您会发现状态 3 如下：

```
nextId   = 3
allEmployees = Set<Employee><Employee(1), Employee(2)>
salary   = Map<Employee, int->(Employee(1), 200, Employee(2), 0)
```

状态 4 为：

```
nextId   = 3
allEmployees = Set<Employee><Employee(1), Employee(2)>
salary   = Map<Employee, int->(Employee(1), 0, Employee(2), 200)
```

您可能已经注意到，状态 3 和状态 4 很相似。两者都包含一名薪资为 0 的员工和另一名薪资为 200 的员工。如果您通过将 Employee (1) 重命名为 Employee (2) 反之亦然来转换状态 4，那么您将得到状态 3。如果 Employee 值是抽象的，那么状态 3 和状态 4 是同构状态。换句话说，如果存在一种抽象值替换使两个状态相等，则这两个状态是同构的。

在 NModel 中，我们可以通过用属性注释类型声明来将数据类型的值标记为抽象：

```
namespace Payroll
{
    [Abstract]
    class Employee : CompoundValue
    {
```

![](img/7e12713effe728945bb223d2587b52e8_274_0.png)

图 15.4. 与 Payroll11 组合的场景 FSM，带有同构归约。

```
public readonly int id;
public Employee(int id) { this.id = id; }
}
}
```

图 15.4 显示了在探索 Payroll11 与图 15.1 的 FSM 场景的组合时消除同构状态的结果。此图是通过使用 mpv 工具的 /ExcludeIsomorphicStates 和 /CollapseExcludedIsomorphicStates 选项生成的。

您还可以将 [Abstract] 属性用于枚举类型，而不仅仅是类。

对于 `LabeledInstance<T>` 的任何子类型 `T` 产生的术语标签都被视为抽象。换句话说，如果您以剪除同构状态的模式运行探索工具，则仅在对象 ID 选择上有所不同的状态将被消除。例如，将 `Payroll12`（带有实例字段）替换为 `Payroll11`（带有标记为抽象的复合值类型 `Employee`）将产生相同的探索图。

## 15.6 练习

- 1. 重写第 10.4 节中描述的修订控制系统，采用为 File 和 User 数据类型使用 CompoundValues 的风格。显式维护字段映射。

将 File 和 User 标记为 [Abstract] 属性会产生什么效果？这与原始模型有何不同？

- 2. 重写第 10.4 节中描述的修订控制系统，采用使用 LabeledInstance<T> 的面向对象风格。

- 3. 使用两种颜色为三角形的边着色有多少种不同的方法？假设三角形的每条边最初均未着色，并且假设颜色和三角形边均为抽象值。通过编写模型程序并使用 mpv 的同构归约功能来检查您的答案。

## 16 响应式系统

本章讨论响应式系统的测试。响应式系统既接收输入，也以自发反应的形式提供输出。响应式系统的行为（尤其是分布式或多线程系统）可能是非确定性的。因此，与封闭系统测试相比，主要区别在于被测试实现（IUT）的某些输出可能不在测试人员的控制之下；也就是说，测试人员无法预测测试期间的确切输出。可能存在多种可能的输出，随后的测试人员输入可能取决于这些输出。

许多软件系统都是响应式的，例如许多应用层网络协议和多线程 API 都是响应式的。此类系统可能会产生自发输出，例如异步事件。线程调度等因素并不完全受测试人员控制，但可能影响可观察行为。在这些情况下，离线生成的测试套件可能不可行，因为所有可观察行为都必须事先编码为决策树，而此类决策树的大小可能非常大。

本章的主要主题是响应式系统的即时测试。本材料的大部分内容基于第 12 章讨论的封闭系统即时测试。在响应式系统中，操作词汇分为可控和可观察的操作符号。此术语是为了匹配测试人员的观点而定制的。符号为可控的操作受测试人员控制，符号为可观察的操作受 IUT 控制。

### 16.1 可观察操作

每个模型程序的操作词汇都可以分为两组操作符号：可控操作符号和可观察操作符号。操作符号是可控还是可观察，通常取决于正在测试系统的哪个部分，以及



其行为的哪部分正在受到控制。因此，这一区别主要在生成和执行测试的上下文中相关。对于 \(\epsilon\)，用于声明动作符号可观察的选项是可观察的（或简称 \(\epsilon\)）。

可观察动作的典型示例是客户端/服务器协议模型中来自服务器的响应，假设正在测试服务器的符合性，并且客户端的行为由测试者控制。例如，考虑第 14 章中的模型程序 SP，并假设你想测试服务器是否符合 SP。在这种情况下，来自服务器的所有响应都是可观察动作；也就是说，动作符号为 ResSetup 或 ResWork 的动作。

### 16.1.1 符合性关系

给定模型程序 MP 和待测试实现 IUT，待考虑的问题是 IUT 是否符合 MP。这意味着什么？回答这个问题有两种方式。第一种是声明式的；解释用动作轨迹来表述。第二种是操作式的；解释用在 MP 和 IUT 中执行动作来表述。

**声明式视图。** 这一视图背后的直觉在于什么构成失败或符合性违反的证据。如果存在一条在 MP 和 IUT 中都允许的动作轨迹，并且在 MP 和 IUT 中执行该轨迹后，要么存在 MP 中允许但 IUT 中不允许的可控动作，要么存在 IUT 中允许但 MP 中不允许的可观察动作，则 MP 和 IUT 不符合。换句话说，在 MP 和 IUT 都认同的一系列动作之后，要么存在导致 IUT 抛出异常的可控动作，要么存在 IUT 输出的导致 MP 中启用条件违反的可观察动作。

**操作式视图。** 这一视图背后的直觉是如何实现一个符合性测试器来检测上述意义上的失败。令 \(S_{MP}\) 表示 MP 的当前状态，令 \(S_{IUT}\) 表示 IUT 的当前状态。如果以下两个条件成立，则说 MP 和 IUT 从 \(S_{MP}\) 和 \(S_{IUT}\) 符合：

- 如果在 \(S_{MP}\) 中存在允许的可控动作 \(a\)，则 \(a\) 必须在 \(S_{IUT}\) 中允许，并且 MP 和 IUT 必须从执行 \(a\) 后的状态符合。

- 如果在 \(S_{IUT}\) 中存在允许的可观察动作 \(a\)，则 \(a\) 必须在 \(S_{MP}\) 中允许，并且 MP 和 IUT 必须从执行 \(a\) 后的状态符合。

如果 MP 和 IUT 从初始状态符合，则 MP 和 IUT 符合。

**示例。** 考虑第 14 章中的模型程序 SP 和一个可能有时向客户端授予过少积分的服务器实现。在第 16.3 节中，说明了带有此类错误的服务器模拟实现。考虑以下轨迹

![](img/7e12713effe728945bb223d2587b52e8_278_0.png)

图 16.1. 说明 SP 中符合性失败的一条动作轨迹。可观察动作从服务器发送到客户端。

图 16.1. 前七个动作之后，`SP` 中 `window` 的值为空集，唯一仍待处理的请求是 3。然后实现输出响应 `ResWork (3, 0, Status ("Completed"))`。这会导致符合性失败，因为该动作在 `SP[Credits]`（包含 `Credits` 特性的模型程序 `SP`）中未启用。

### 16.2 非确定性

这里的非确定性是指，在给定的模型程序状态中可能启用多个可能的可观察动作。尽管本章主要关注反应式系统，但非确定性行为也可能由于反应式行为以外的原因产生。

非确定性的一个常见原因是，模型程序的编写抽象级别远高于被建模的系统。这通常意味着，一个模型程序状态可能对应多个可能的 IUT 状态，因此在给定的模型程序状态中 IUT 的确切行为是未知的。通常模型程序需要更抽象，因为它是一个合同，可能有多个符合该合同的可能实现。

被建模的实现也可能表现出随机行为。这也会导致模型程序中的非确定性。与由于抽象导致的非确定性相比，模型程序可能与 IUT 处于大致相同的抽象级别。

一般来说，反应式行为会导致来自 IUT 的自发反应，这些反应需要由符合性测试器排队为可观察动作。这导致异步步进，这是第 16.3 节的主题。接下来讨论的一种重要的非确定性特例不需要异步

```
namespace BagModel
{
    [Feature]
    static class Draw
    {
        static Bag<string> B { get { return Contract.content; } }
        static bool drawing = false;

        [Action]
        static void Draw_Start() { drawing = true; }
        static bool Draw_StartEnabled() { return !drawing && B.IsEmpty; }

        [Action]
        static void Draw_Finish([Domain("B*")]string e)
        {
            drawing = false; Contract.content = B.Remove(e); }
        static bool Draw_FinishEnabled(string e)
        {
            return drawing && B.Contains(e); }

        [Action("Add*"), Action("Delete*")]
        [Action("Lookup_Start*"), Action("Lookup_Finish*")]
        [Action("Count_Start*"), Action("Count_Finish*")]
        static void Other() { }
        static bool OtherEnabled() { return !drawing; }
    }
}
```

图 16.2. 图 12.2 中 BagModel 的依赖 Draw 特性。

步进。换句话说，不需要排队可观察动作。在这种情况下，非确定性在发生时立即得到解决。如第 12.2.3 节所述，同步步进则是驾驭 IUT 进行测试的充分解决方案。

**浅层非确定性。** 在某些情况下，非确定性仅由于某些输入有多个可能的输出而产生。特别是，模型程序的所有状态要么是状态中所有启用的动作都是可控的，要么是状态中所有启用的动作都是可观察的。在第一种情况下，称状态为 _主动_，在第二种情况下称为 _被动_。此外，从被动状态的转换会导致主动状态。

为了用具体示例说明这种情况，请回顾第 12 章中的袋示例。假设向袋模型程序添加了一个名为 `Draw` 的依赖特性，该特性允许从袋中选择和移除（抽取）元素（参见图 16.2）。

![](img/7e12713effe728945bb223d2587b52e8_280_0.png)

图 16.3. BagModel [Draw] 的部分探索。在 (b) 中，被动状态被隐藏。

模型程序有两个新动作 Draw.Start() 和 Draw.Finish(e)，其中第一个动作表示抽取请求，第二个动作表示被抽取的特定元素 e。该动作是非确定性的，因为袋中的任何元素都可能被抽取（域 a 中的任何元素都可能被选中）。状态变量 drawing 用于在抽取操作完成之前禁用 Draw.Finish 以外的所有动作。

使用 mpg 对 BagModel [Draw] 的部分探索在图 16.3 中说明。所有被动状态在图 16.3(a) 中显示为菱形。（mpv 工具可以交互式生成部分探索，如第 6 章第 6.2.3 节所述。）非确定性由图 16.3(a) 中从状态 6 退出的两个 Draw.Finish 转换以及图 16.3(b) 中从状态 3 退出的两个 Draw 转换指示。

## 16.3 异步步进

请回顾，测试需要一个名为 *步进器* 的测试框架（第 8.3 节和第 12.2.3 节）。为了测试反应式 IUT，IUT 必须支持在 `NModel.Conformance` 命名空间中声明的 *异步步进器* 接口 `IAsyncStepper`。该接口派生自 `IStepper` 接口（参见第 12.2.3 节），并有一个名为 `SetObserver` 的附加方法。符合性测试器最初调用 `SetObserver` 方法来设置一个回调函数，该函数将可观察动作放入 *观察队列*。在测试执行期间，符合性测试器监控观察队列，如第 16.5 节所述。

```
namespace NModel.Conformance
{
    public delegate void ObserverDelegate(Action action);

    public interface IAsyncStepper : IStepper
    {
        void SetObserver(ObserverDelegate observer);
    }
}
```

在实现（异步）步进器时，基本步进功能未发生变化。区别在于，步进器现在还可以实现一个机制，将 IUT 产生的异步或自发事件定向到符合性测试器。换句话说，步进器的工作是将这些事件映射为模型程序理解的可观察动作，并调用观察者。通过调用观察者，可观察动作被放入观察队列，以供符合性测试器处理。

考虑第 14 章中的 SP 协议。图 16.4 显示了 SP 服务器的模拟实现。服务器具有一个名为 `Request` 的方法，用于开始处理请求，并具有一个名为 `ResponseEvent` 的事件，该事件会向事件订阅者反馈已完成请求的信息。服务器还具有一个名为 `IsBusy` 的布尔属性，如果服务器不空闲则返回 true。处理请求时，服务器只是启动一个工作线程，在短暂的随机延迟后生成一个响应，其中授予的积分数量是一个不超过请求积分数量的随机数。此服务器有缺陷，因为即使客户端没有待处理的请求且没有更多未使用的消息 ID，它也可能不向客户端授予任何积分。

服务器的异步步进器如图 16.5 所示。使用观察者委托调用 `SetObserver` 会将响应处理程序（响应者）订阅到服务器的响应事件。响应者将服务器的具体响应映射为可观察动作，并调用观察者委托，该委托将入队



```csharp
namespace SPImpl
{
public enum Status { Cancelled, Completed }
public delegate void ResponseEventDelegate(string cmd, int id,
    int credits, Status s);

public class Server
{
    Random rnd = new Random();
    int activeRequests = 0;
    public event ResponseEventDelegate ResponseEvent;

    public bool IsBusy { get { return activeRequests > 0; } }

    public void Request(string cmd, int id, int credits)
    {
        activeRequests += 1;
        new Thread(Req).Start(new IComparable[] { cmd, id, credits });
    }

    void Req(object data)
    {
        IComparable[] args = (IComparable[])data;
        Thread.Sleep(rnd.Next(100));
        if (ResponseEvent != null)
            ResponseEvent((string)args[0], (int)args[1],
                rnd.Next((int)args[2]), Status.Completed);
        activeRequests -= 1;
    }
}
}
```

图 16.4. SP 服务器的模拟实现。

将它们放入符合性测试器的观察队列中。步进器识别的唯一可控操作是设置操作和工作操作。步进器将请求操作映射到实际请求数据，并调用服务器来处理请求。

## 16.4 部分可探索性

回顾，如果所有操作的所有参数在所有状态中都具有有限域，则模型程序是可探索的。需要此条件才能探索模型程序的状态空间，并例如使用 mcv 对其进行可视化。该

```csharp
namespace SPImpl
{
    public class Stepper : IAsyncStepper
    {
        ObserverDelegate Respond;
        Server server = new Server();

        public void SetObserver(ObserverDelegate obs)
        {
            Respond = obs;
            server.ResponseEvent += new ResponseEventDelegate(Responder);
        }

        void Responder(string cmd, int id, int credits, Status status)
        {
            Action response = Action.Create("Res" + cmd, id, credits, status);
            Respond(response);
        }

        public Action DoAction(Action a)
        {
            switch (a.Name)
            {
                case ("ReqSetup"):
                    server.Request("Setup", (int)a[0], (int)a[1]);
                    return null;
                case ("ReqWork"):
                    server.Request("Work", (int)a[0], (int)a[1]);
                    return null;
                default: throw new Exception("Unknown action: " + a);
            }
        }

        public void Reset()
        { if (server.IsBusy) throw new Exception("Server is busy"); }

        public static IAsyncStepper Make() { return new Stepper(); }
    }
}
```

图 16.5. SP 服务器的异步步进器。

当模型程序用于带有可观察操作的即时测试时，可以放宽此条件。

给定一组动作符号 \( A \)，如果 \( A \) 中所有操作的参数在所有状态中都具有有限域，则模型程序对于 \( A \) 是*可探索*的。对于带有可观察操作的即时测试，模型程序不需要对可观察操作是可探索的。原因是可观察操作的参数由步进器提供。回顾，模型程序探索的基本属性是它是*惰性*的。在即时测试期间，只有当可观察操作在实现中发生后，才会在模型程序中执行该操作，此时所有参数都已提供。

考虑包含第 14 章中三个已包含特性的模型程序 \(\text{SP}[\text{Credits}, \text{Commands}, \text{Setup}]\)。请注意，\(\text{Cancel}\) 不在该模型程序的动作词汇表中。让我们向 \(\text{SP}\) 添加另一个特性，以限制所有请求操作的参数，使每个请求请求 3 个积分，并且请求使用允许消息 ID 窗口中的 ID。

```csharp
namespace SP
{
    [Feature]
    public static class ReqParams
    {
        readonly static Set<int> C = new Set<int>(3);
        readonly static Set<int> M() { return Credits.window; }

        [Action("ReqSetup(m, c)")]
        [Action("ReqWork(m, c)")]
        static void Req[Domain("M*")] int m, [Domain("C*")] int c() { }
    }
}
```

模型程序 \(\text{SP}[\text{Credits}, \text{Commands}, \text{SetupModel}, \text{ReqParams}]\) 对可控操作是可探索的，但对可观察操作不是。尽管如此，可以使用以下选项运行 `ct`，其中 \(\text{SP.OTFTest.Make}\) 是该模型程序的工厂方法。

/r:SPImpl.dll /r:SP.dll SP.OTFTest.Make /iut:SPImpl.Stepper.Make
/o:ResWork /o:ResSetup

以下是示例输出，显示与图 16.1 中所示类似的符合性失败。请注意，失败中的原因已从第 14.2.1 节的 `ResEnabled1` 条件的要求属性中提取，该属性引用自然语言文档中指定客户端不得饥饿的条件的部分。

```
TestResult(7, Verdict("Failure"),
"Action 'ResWork(1, 0, Status("Completed"))' not enabled in the model
Section ... Client must have enough credits",
Trace(
ReqSetup(0, 3),
ResSetup(0, 1, Status("Completed")),
ReqWork(1, 3),
ResWork(1, 0, Status("Completed"))
)
)
```

## 16.5 自适应即时测试

回顾第 12.5.2 节的测试执行算法。自适应版本算法的顶层循环保持不变。这里扩展了执行单次测试运行的算法 RunFest，以处理可观察操作的存在。算法的轮廓如图 16.6 所示，并与 NModel 中的实际实现非常接近。图 16.6 中强调的扩展仅影响代码中的少数几个位置。

在符合性测试器中，布尔变量 isAsync 指示操作模式是否为异步。还有一个名为 obs 的附加变量，它是观察队列或可观察操作队列。观察队列的类型为 TimedQueue<Action>，定义在 NModel.Algorithms 命名空间中。为给定的异步步进器创建符合性测试器时，会使用 SetObserver(obs.Enqueue) 调用步进器，以用将操作入队到观察队列的方法初始化步进器中的观察者。

当观察队列非空时，从中出队下一个观察项，并使用策略验证对模型程序的符合性。如果观察队列为空，则使用策略选择一个可控（测试器）操作。如果在策略的当前状态中没有启用任何测试器操作，则符合性测试器等待可观察操作在 obsTimeout 毫秒的时间限制内到达。

### 16.5.1 等待和超时操作

当符合性测试器在异步模式下执行时，它使用两个辅助操作。等待操作是一种内部操作，用于没有

```csharp
TestResult RunTest(int k)
{
    Sequence<Action> trace = Sequence<Action>.EmptySequence;
    Action o = null;
    while (trace.Count < steps ||
        (!strategy.IsInAcceptingState && trace.Count < maxSteps))
    {
        if (isAsync && o == null && !obs.IsEmpty()) o = obs.Dequeue();
        if (o == null)
        {
            trace = trace.AddLast(o);
            string reason = "";
            if (strategy.IsActionEnabled(o, out reason))
                strategy.DoAction(o); o = null;
            else return new TestResult(k, Verdict.Failure, reason, trace);
        }
        else
        {
            Action a = strategy.SelectAction(testerActionSymbols);
            if (a == null)
            {
                if (isAsync)
                {
                    Action w = strategy.SelectAction(new Set<Symbol>(waitAction));
                    int obsTimeout = (w == null ? 0 : int(w));
                    if (w == null) trace = trace.Add(w);
                    if (w == TryDequeue.trace || w == strategy.DoAction(w))
                        if (strategy.IsInAcceptingState(o))
                            return new TestResult(k, Verdict.Success, "", trace);
                        else o = timeoutAction;
                }
                else
                {
                    if (strategy.IsInAcceptingState)
                        return new TestResult(k, Verdict.Success, "", trace);
                    else
                        return new TestResult(k, Verdict.Failure,
                            "Did not finish in accepting state", trace);
                }
            }
            else
            {
                strategy.DoAction(a);
                trace = trace.AddLast(a);
                if (internalActionSymbols.Contains(a.FunctionSymbol))
                {
                    try
                    {
                        o = InvokeStepper(a);
                    }
                    catch (Exception e)
                    {
                        return new TestResult(k, Verdict.Failure, e.Message, trace);
                    }
                }
            }
        }
    }
    if (strategy.IsInAcceptingState)
        return new TestResult(k, Verdict.Success, "", trace);
    else
        return new TestResult(k, Verdict.Failure,
            "Did not finish in accepting state", trace);
}
```

图 16.6. 带有可观察操作的图 12.7 算法的扩展。




tester actions enabled and when the observation queue is empty. The default name of a wait action is "Wait", which can be customized using the waitAction option of ct. A wait action takes one integer argument that specifies the amount of time in milliseconds, called an observation time-out. The conformance tester uses the observation time-out to wait for an observable action to arrive.

The simplest way to define a state independent wait action is to use a finite state machine (FSM) model program and to compose it with the main model program. The following FSM, say Wait20, specifies a 20-ms observation time-out:

```
FSM(0,AcceptingStates(0),Transitions(t(0,Wait(20),0)))
```

The time-out action is an observable action without arguments. It happens if the observation queue is empty after executing a wait action. This results in a conformance failure, unless the time-out action is enabled in the model program. The default name of the time-out action is "Timeout", which can be customized using the timeoutAction option of ct.

To see the effect of the wait and time-out actions, execute ct with the above arguments and add the option /fsm:Wait20 in order to compose the main model program with Wait20. The following is a possible output from this execution:

```
TestResult(0, Verdict("Failure"),
    "Action symbol 'Timeout' not enabled in the model",
    Trace(
        ReqSetup(0, 3),
        Wait(20),
        Time-Out()
    )
)
Reset failed.
```

The specified observation timeout is too small. After the first test case fails, reset also fails because the implementation is still busy. (See the definition of Reset in Figure 16.5.)

### 16.5.2 Adaptive strategies

Recall the discussion on strategies from Chapter 12. All the techniques discussed there apply in the presence of observable actions as well. For example, execution of ct in the previous section used the default strategy that selects controllable actions randomly.

With observable actions one can do more. Note that each time an observable action is consumed in the algorithm in Figure 16.6 the strategy is told to execute that action. When executing an action, the strategy may record history. The selection of actions is always performed on controllable actions, because the strategy is really the tester strategy. By knowing that certain actions are observable, the strategy can learn from the behavior of the IUT and use that knowledge to improve its selection of controllable actions. The following two situations are particularly interesting.

### **IUT is deterministic.**

A typical situation is that the behavior of the IUT is known to be deterministic. This means that if an observable action happens in a certain state, then the same observable action will happen again when that same state is visited. Assume that the model program is written in such a way that its states correspond to the states of the IUT so that there are no “hidden” states. The model program may still allow multiple choices, because it is not known what the particular implementation is, only that it is deterministic. Suppose also that all states of the model program are either passive or active.

The strategy can record in a map P for each reached passive state the observable action that occurred in that state. Say that a state is partially explored if it is active and there exists an unexplored controllable action that is enabled in that state. Suppose that the goal of the strategy is to maximize transition coverage. When computing what controllable action to select, a possible algorithm could be to select an action that has not been explored or to select an action that takes the strategy closer to a partially explored state. Such an algorithm should be incremental. In this calculation, P is used to determine what transitions take place from passive states.

Suppose, for example, that the bag implementation in Figure 12.1 is extended so that it implements the draw operation deterministically by picking the lexicographically least element from the bag. This would imply that, during test execution, each time state 6 is visited in Figure 16.3, the observable action is Draw_Finish(“a”).

### **IUT is random.**

Another situation is that the behavior of the IUT is random. In this case the notion of partially explored states can be applied to all states, including passive states. If the probabilities of the different observable actions are known, the strategy can select a controllable action that is either unexplored or leads, with high probability, closer to a partially explored state.

Suppose, for example, that the bag implementation in Figure 12.1 is extended so that it implements the draw operation in such a way that each element in the bag is equally likely to be drawn. This would imply that, during test execution, each time state 6 is visited in Figure 16.3(a), both Draw_Finish(“a”) and Draw_Finish(“b”) are equally likely to occur. If state 6 is visited multiple times, it is very unlikely that the same element is chosen each time. In fact, it follows under the given assumptions that the probability that both “a” and “b” were chosen at least once at some point grows exponentially in the number of times that state 6 is visited.

### 16.5.3 Passive testing

An important special case of adaptive on-the-fly testing occurs when all the actions are observable. In that case the role of the strategy reduces to checking conformance without ever needing to select tester actions. Passive testing can be used, for example, to validate existing logs of events of a concurrent system. In that case each log represents a sequence of events produced by a single agent. Multiple per-agent event logs can be merged into a single log, for example by using the multiplexing technique discussed below.

## 16.6 Partially ordered runs

This section discusses the problem of producing a sequence of events of a reactive system, such that the sequence respects an underlying partial order of those events.

If the IUT is sequential, such as a single-threaded program, events can be enqueued in the order they are observed by the stepper. This is, for example, the case with the bag example above. If the IUT is concurrent, such as a multithreaded program or a distributed system, the problem is that the chronological order in which the events are observed by the stepper and enqueued into the observation queue may differ from the chronological order in which they actually happened, due to buffering and communication delays. This may render the testing process incorrect.

Dependencies between agents, where agents are either threads or processes, usually impose a partial order on the events. For example, send events happen before corresponding receive events in communicating systems. In multithreaded programs, a partial order of events is defined by access to shared resources. An example of a shared resource is a lock.

Suppose that each shared resource R is associated with a usage count uCR that is initially 0. View R as a unary function symbol, and assume that each access (e.g. read or write) to R generates a resource usage event R(uCR) and causes the usage count uCR to be incremented by one.

Now suppose that there are multiple agents and each Agent A generates a sequence of events (e1^A, e2^A, ...). Say that an event ei^A happens immediately before an event ej^B, if one of the following two conditions holds:

- 1. A and B are the same agent and j = i + 1.
- 2. A and B are distinct agents, ei^A is a resource usage event R(k), and ej^B is a resource usage event R(k + 1) for some shared resource R.

Figure 16.7 illustrates events of a concurrent system with two agents A1 and A2. The sequence of events of an agent is shown as labeled dots along the corresponding horizontal line. An arrow from event x to event y indicates that x happens immediately before y.

![](img/7e12713effe728945bb223d2587b52e8_290_0.png)

Figure 16.7. Example of a partial order of events of two agents A1 and A2.

An event x happens before an event z if either x happens immediately before z or if there is an event y such that x happens before y and y happens before z. The happens-before relation is a strict partial order of events. Two events x and y are incomparable with respect to the happens-before order if neither x happens before y nor y happens before x.

For example, c happens before d in Figure 16.7. The order is clearly partial; for example, c and e are incomparable, even though both c and e happen before d.

A sequence of events is a linearization of a given happens-before order of events if for all events x and y such that x occurs before y in the sequence, either x happens before y or x and y are incomparable.

For example,

(a, R(0), b, R(1), c, e, R(2), f, R(3), g, R(4), d)

is a linearization of the partial order of events depicted in Figure 16.7.

### 16.6.1 Multiplexing

Multiplexing is a technique that produces a single sequence of events generated by multiple agents that is a linearization of the happens-before relation. It relies on additional assumptions about the IUT. In particular, this technique assumes an instrumentation of the IUT in such a way that all shared resource usage events are observed.

The multiplexing algorithm (or multiplexer) works as follows. It consumes events from multiple incoming event queues, one queue per agent, and outputs the events in an order that is consistent with the happens-before relation. It is assumed that all events from an agent are enqueued into the event queue of that agent in the same order the events occur in that agent. For each shared resource R the multiplexer records the expected usage count kR that is initially 0. An event E is dequeued from some event queue, if

- 1. E is not a resource usage event, or
- 2. E is a resource usage event R(k) for some shared resource R, and k = kR. In this case, kR is incremented by one.




步进器消耗多路复用器产生的事件，过滤掉资源使用事件，并将所有其他事件映射为入队到符合性测试器观察队列中的可观察动作。

考虑图 16.7 中所示的两个代理 A1 和 A2 的示例。输入到观察队列的可能事件序列为

(a, e, b, c, f, g, d)

异步步进器可以使用多路复用器将事件入队到符合性测试器的观察队列中。例如，在图 16.5 所示的 SP 服务器的步进器中，如果发送到服务器的不同请求始终启动可能共享资源的不同线程，并且服务器支持每线程响应处理程序，则基于线程的事件的多路复用可以集成到响应器中。

## 16.7 练习

- 1. 考虑第 10 章中的版本控制系统模型程序。哪些动作是可控的，哪些动作是可观察的？说明理由。
- 2. 扩展示例 SP 服务器和步进器以处理取消操作，并运行 ct 进行实验。
- 3. 定义一个接受闭包 Timeout()* 的有限状态机，并将其与第 16.5.1 节中定义的模型程序 SP[Credits, Commands, Setup] 和 Wait20 进行组合。当你在其上运行 ct 时，你期望得到什么样的测试结果？
- 4. 编写一种自适应策略，尝试覆盖部分探索过的状态，如第 16.5.2 节所述，假设 IUT 是确定性的。
- 5. 实现第 16.6.1 节中讨论的多路复用算法。
- 6. 实现一个被动测试器（如第 16.5.3 节所述），它对来自多个日志文件的事件进行多路复用。

## 17 进一步阅读

本书这一部分讨论的领域已经进行了大量研究。我们提到了一些与讨论主题相关的著作，并可以从中找到更多相关工作。所选作品远非详尽。讨论遵循本书这一部分的结构。

### 组合式建模

第 14.1 节中提到的协议设计和分层原则在 Comer (2000) 中进行了深入讨论。特性概念和特性交互主题一直集中在电信软件上。有一系列书籍（例如，Reiff-Marganiec 和 Ryan, 2005）讨论了在该上下文中缓解该问题的方法。第 14.2 节中使用的示例协议 sp，虽然是抽象的，但与现实生活中的应用层网络协议相关，例如 Herts (2003) 中讨论的协议。

第 14.3 节中讨论的模型程序组合属性在 Veanes et al. (2007a) 中进行了正式分析，其中本书所处理的组合称为并行组合。模型程序的组合实际上是一种程序转换，当它在现有语义基础上正式建立并具有有用的代数属性时最为有趣。在具有丰富背景的状态中执行动作的语义基于抽象状态机或 ASM（Gurevich, 1995; Bross and Gurevich, 2000）。确定模型程序组合时产生的动作轨迹以及保留的轨迹属性，基于将模型程序视为带标签的转换系统或 LTS（Keller, 1976; Lynch and Tuttle, 1987）的观点。模型程序的组合也与经典自动机的乘积（Hopcroft and Ullman, 1979）相关。在考虑需要在动作以外的元素上进行同步或通信的模型程序交互时，模型程序的组合可能过于有限。更一般的组合概念可以基于交互式 ASM 理论（Bross and Gurevich, 2006）。

第 14.3.2 节的主题与面向方面编程中关注点横切的概念相关（Elrad et al., 2001; Dounce et al., 2004）。

使用 AsmL 编写的模型程序进行场景风格建模的方法（例如，Gurevich et al., 2005）在 Grieskamp et al. (2004) 中进行了详细阐述。为了满足 Spec Explorer (SpecExplorer, 2006) 用户的实际需求，通过 _场景动作_ 向 Spec Explorer 工具添加了有限的面向场景建模支持。在 Spec Explorer 中，用户可以使用 AsmL (Gurevich et al., 2005) 或 Spec# (Barnett et al., 2005) 编写模型。为了处理其他形式的场景控制和参数生成，对一般组合概念的需求已在多个来源中讨论（Campbell et al., 2005a; Veanes et al., 2005, 2007a）。在此上下文中，已提出 _动作机_ 作为符号标签转换系统的变体，用于组合部分行为描述（Grieskamp et al., 2006）。

以 _实时序列图_ 形式使用场景被讨论为一种使用 Play-Engine 对反应系统进行建模和编程的方法（Harel and Marelly, 2003）。

使用模型程序组合进行属性检查的想法（参见第 14.4.4 节）与模型检查的自动机理论方法相关，其中与要检查的属性的否定对应的自动机与模型进行组合（Clarke et al., 1999; Holzmann, 2004）。

### 对象建模

对象的正式处理基于 ASM 理论中的保留元素概念（Gurevich, 1995）。特别是，创建新对象对应于导入保留元素。对象建模支持在 AsmL-T 工具（Barnett et al., 2003）中已得到支持，该工具是 Spec Explorer 的前身。动态对象图支持也存在于 Aegis 工具（Hartman and Nagin, 2004）中。

第 15.5 节中讨论的状态同构问题在无序数据结构和对象组合时出现，其难度与图同构问题相当（Ullmann, 1976; McKay, 1981）。该问题出现非常频繁。标准 Spec Explorer 示例（即聊天系统）已经使用对象以及集合和映射；有关此示例的详细阐述，请参见 Utting and Legeard (2006, 第 6.5 节)。Spec Explorer 中未解决状态同构问题。

如果不使用对象，则状态同构归约为状态相等，可以在线性时间内检查。之所以可能，是因为所有数据结构的内部表示都可以规范化。如果使用对象但所有数据结构都是有序的，则同样的论点也成立。然后状态同构归约为模型检查上下文中的堆规范化，并可以在线性时间内实现（Josif, 2004; Musuvathi and Dill, 2005）。_Bogor_ (Robby et al., 2006) 是一个可定制的软件模型检查引擎，它使用 Josif (2004) 的方法基于对象 ID 的顺序执行堆规范化。_Korat_ (Boyapati et al., 2002) 是一个基于 Java 规范的自动化测试生成工具。它也使用堆同构概念。_Symstra_ (Xie et al., 2005) 使用一种将堆线性化为整数序列的技术，将检查堆同构归约为仅比较整数序列相等性。Miller et al. (2006) 给出了时序逻辑模型检查中对称性归约的综述。Veanes et al. (2007b) 讨论了一般状态同构问题及更多相关工作。

### 反应式系统

即时测试的想法在带标签的转换系统上下文中使用 IOCO 理论（Tretmans and Belinfante, 1999; Brinksma and Tretmans, 2001; van der Bijl et al., 2004）率先提出，并已在 TorX (Tretmans and Brinksma, 2003) 和 TGV (Jard and Jéron, 2005) 等工具中实现。IOCO 理论是一种基于具有输入动作和输出动作的 LTS 的正式测试理论，其中输入动作对应可控动作，输出动作对应第 16.1 节中讨论的可观察动作。IOCO 理论与接口自动机细化（de Alfaro and Henzinger, 2001; de Alfaro, 2004）密切相关，后者基于交替细化概念（Alur et al., 1998）。接口自动机细化支持将测试视为测试器与 IUT 之间的博弈的观点，并被用作 Spec Explorer 工具中实现的符合性关系的基础（Veanes et al., 2005）。在即时（或在线）测试期间使用强化学习的想法在 Veanes et al. (2006) 中讨论。IOCO 与接口自动机细化之间的关系在 Veanes et al. (2005) 中简要讨论。第 16.1.1 节中当 IUT 接受所有输入时符合性关系的声明式观点与 IOCO 密切相关，而同一节中讨论的操作式观点与接口自动机细化密切相关。使用游戏进行测试率先由 Alur et al. (1995) 提出。Yannakakis (2004) 提供了测试中使用游戏的最新概述。第 16 章的主要重点是即时测试、非确定性系统的离线测试生成，相关工作在 Nachmanson et al. (2004) 和 Blass et al. (2005) 中讨论。将测试视为游戏的观点也与马尔可夫决策过程（Puterman, 1994; Filar and Vrieze, 1996）相关。使用模型检查理论对实时嵌入式系统进行即时测试已在 Uppaal-Tron 工具（Larsen et al., 2005）中实现。

第 16.6.1 节中讨论的多路复用技术基于 Campbell et al. (2005b)。使用完全顺序时间作为理解分布式系统运行的方式的不足之处最早由 Lamport (1978) 讨论。Campbell et al. (2005b) 中提出的观点与 Lamport 对部分有序分布式运行的表述一致。与多路复用相关的其他工作在 Campbell et al. (2005b) 中讨论。





# 第五部分

# 附录

## A 建模库参考

A model program created from C# source consists of actions and variables defined by the types declared in a single namespace. The namespace name is the model program name. For example,

```
namespace MyModelProgram
{
    static class Contract
    {
        static bool MyStateVariable1 = true;

        [Action]
        static void Reset() { /* ... */ }
    }

    class Client : LabeledInstance<Client>
    {
        bool isEntered = false;
        // ...
    }
}
```

The model program named MyModelProgram has two state variables, MyStateVariable1 and isEntered, as well as one action named Reset. The isEntered state variable can be seen as a field map of Client object IDs to Boolean values, since it has a value for each instance of the class.

The tools require you to provide a factory method as a command-line argument. The factory method should be a static public method with return type ModelProgram. For example,

```
namespace MyModelProgram
{
    public static class Factory
    {
        public static ModelProgram Create()
        {
            return new LibraryModelProgram(typeof(Factory).Assembly,
                "MyModelProgram");
        }
    }
}
```

The Create method in this example instantiates a ModelProgram object from the definitions for the MyModelProgram namespace found in the current assembly.

The rest of this appendix describes the attributes and classes provided by the modeling library. The attributes label types, members, and parameters in model program source files. The classes define structural and collection data types for model programs. As described in Section 10.2, a model program must use these classes (instead of the usual .NET collection types) in order to work with the tools.

The final section of this appendix describes how to construct and access the terms used to represent actions, particularly when writing test harnesses.

### A.1 属性

#### A.1.1 特性

Classes defined within a model program may be labeled as belonging to named feature sets using the [Feature] attribute. A feature is a cluster of related state variables and actions. Only classes may have the [Feature] attribute. More than one [Feature] attribute may be used on a given class.

Feature attributes may appear in either of two forms: [Feature] and [Feature ("name")]. If no name is given, then the class name is used as the feature name.

The modeling tools provide a way to selectively load all classes tagged with a given feature name. A typical use of features is to strengthen enabling conditions of the model for scenario control. Another use might be to model slices of functionality in a way that does not require explicit composition of separate model programs.

The following example shows a case of an enabling condition based on the state of other model elements. Note that feature interaction may occur if state defined within one feature is referenced outside of that feature.

```
namespace MyModelProgram
{
    [Feature]
    static class CreditsRestriction
    {
        static int nMag = 0;

        static bool ResetEnabled()
        {
            return (nMag < 10 && Contract.MyStateVariable1);
        }

        [Action]
        static void Reset()
        {
            nMag += 1;
        }
    }
}
```

The factory method to instantiate this feature is the following:

```
namespace MyModelProgram
{
    public static class Factory
    {
        public static ModelProgram Create()
        {
            return new LibraryModelProgram(typeof(Factory).Assembly,
                "MyModelProgram",
                new Set<string>("CreditsRestriction"));
        }
    }
}
```

The features to be loaded are included as a Set-valued argument to the constructor. All classes in the given assembly and namespace that contain a matching feature attribute will be loaded as part of the model.

### A.1.2 状态变量

The state vocabulary of a model program consists of all fields declared within the model program's namespace. Both instance and static fields are included. Public and nonpublic fields are included. Fields inherited from base classes (even those outside of the model namespace) are included.

Sometimes it is useful to exclude a field from state. This might arise for debugging or other purposes, including the implementation of the modeling tool itself. The [ExcludeFromState] attribute can be used to annotate fields that should not be part of state. This attribute may only be applied to fields.

Fields excluded from the set of state variables must have no behavior affect on the model, or unpredictable results will occur.

```
namespace MyModelProgram
{
    static class Operations
    {
        [ExcludeFromState]
        static int debugCount = 0;

        // ...
    }
}
```

### A.1.3 操作

The action vocabulary of the model is given by the [Action] attribute. The [Action] attribute applies only to methods.

There are three forms:

```
[Action]
[Action("label")]
[Action(Start="label", Finish="label")]
```

where label is a string in the form

```
label ::= action-name [ "(" [ arg { "," arg } * ")" ] ]
action-name ::= id
arg ::= "this" | "result" | "" | id
id ::= ( letterOrDigit | '_' ) { letterOrDigit | '.' } * // lexical
letterOrDigit ::= ... as defined by Char.IsLetterOrDigit method in .NET
```

The simple form of the [Action] attribute indicates that a default action label should be used.

- If the target method has no outputs (i.e., it has a void return value and does not have any byref or out parameters), then a single action with the same name and arguments as the target method is produced. For example,

```
[Action] static void Foo(int x) { /* ... */ }
```

produces an action label in the form Foo(x). The action is atomic.

- If the method has outputs, then the default vocabulary is a start action (whose arguments are the inputs) and a finish action (whose arguments are the outputs). In that case, the default action names are methodName.Start and methodName.Finish, respectively. For example,

```
[Action] static bool Foo(int x, byref string s, out int val) { /* ... */ }
```

produces a start action label with the input parameters

```
Foo_Start(x, s)
```

and a finish action label whose arguments are the outputs with result first and the remaining out or byref arguments in the order they appear in the target method.

```
Foo_Finish(result, s, val)
```

Note that byref argument s appears in both input and output labels.

If a name (without parentheses) is given in the action attribute, then the same default behavior occurs as above, except that the user-provided action name is used instead of the method name. For example,

```
[Action("Bar")] static bool Foo(int x, byref string s, out int val) { /* ... */ }
```

produces labels Bar_Start(x, s) and Bar_Finish(result, s, val).

The symbol this is used for the implicit first argument of an instance method. By default, the parameter this appears as the first input action parameter for an action whose target method is instance-based.

The symbol result is used to denote the return value of the method. By default, the parameter result appears as the first output action parameter.

The extended forms of the [Action] attribute give the user control over the action names, order of parameters, and the possibility of adding placeholder parameters. The idea is that in cases when you need to give more detail, you can use a form of the [Action] attribute that lets you define the action vocabulary more explicitly.

"Don't care" parameters. Sometimes (especially when composition is involved, but also for certain test harnessing requirements) you want to include a placeholder parameter in an action's signature. In this case, you would indicate the placeholder with an underscore, _, in the signature.

```
[Action("Foo(_: x)")] static void
MyFoo(int x) { _ }
```

The action label takes two parameters, but the first parameter is ignored.

### 参数重新排序

Overriding the default action label lets you specify a different order of arguments for the action label than is provided by the method being attributed. For example,

```
[Action("Foo(y: x)")]
static void MyFoo(int x, int y) { /* ... */ }
```

In this example the order of x and y are swapped. Note that all of the input parameters of the method must be mentioned in the action label. No output parameter may be mentioned in the input action label.

Similarly, the order of outputs may be customized:

```
[Action(Start="Foo_Start(s, x)",
 Finish="Foo_Finish(s, result)")]
static bool Foo(int x, byref string s, out int val) { /* ... */ }
```

In this example the order of result and s are swapped in the label for the output action. It is possible to omit some output parameters of the target method from the output action label if desired. Also, input parameters may appear in the output label.

### "拆分"操作

Sometimes (especially in describing scenarios) it is necessary to say that a method that produces no outputs should be split into start and finish actions. In this case the start and finish actions can be given explicitly.

```
[Action(Start="Foo_Start(x)", Finish="Foo_Finish()")]
static void Foo(int x) { /* ... */ }
```

### 每个方法多个属性

More than one action attribute may appear for a given method. This is interpreted as separate actions that share a common update rule.

```
[Action("Foo(_: x)")]
[Action("Bar(x)")]
static void MyFoo(int x) { /* ... */ }
```




上面的示例定义了两个具有不同签名的操作，它们共享一个共同的启用条件和更新。在示例中，MyFoo 方法是 Foo 操作和 Bar 操作的实现。（这种情况出现在对功能切片进行建模时。）

**每个操作多个方法。** 相同的操作属性（带有用户提供的标签）可能出现在跨功能拆分的方法前面。这被解释为定义单个操作，其前置条件和更新被组合。（这种情况出现在对功能切片进行建模时。）

```
[Feature ("Feature1")]
static class C1
{
    [Action ("Foo (y, x)")]
    static void MyFoo(int x, int y) { /* ... */ }
}
```

```
[Feature ("Feature2")]
static class C2
{
    [Action ("Foo (_, z)")]
    static void MyBar(int z) { /* ... */ }
}
```

在此示例中，定义了一个具有两个参数的单个操作。操作 Foo 的启用条件是 MyFoo 和 MyBar 方法体中给出的启用条件的合取。操作 Foo 的更新是以任意顺序调用 MyFoo 和 MyBar 所产生的状态更改（模型必须编写为部分操作方法的更新顺序无关紧要）。

## A.1.4 启用条件

操作由名为*启用条件*、*前置条件*或*守卫*的布尔值方法启用。

按照惯例，操作方法的启用条件与操作方法同名，后加 Enabled，可能后跟一个或多个十进制数字。例如，

```
static void FooEnabled() { return mode == Mode.Start; }
static void FooEnabled(int x) { return x > 0; }
static void FooEnabled2(int x) { return x < 100; }
```

```
[Action]
static void Foo(int x)
{
    mode = Mode.Running;
}
```

在此示例中，方法 FooEnabled()、FooEnabled(int) 和 FooEnabled2(int) 是操作 Foo 的启用条件。

请注意，操作方法可以通过重载拥有多个启用条件。启用条件方法的参数可以少于（但不能多于）其关联操作方法的参数。启用条件方法中每个参数的类型必须与操作方法中对应参数的类型匹配。

静态启用条件方法可用于基于实例的操作方法。如果静态启用条件方法带有参数，则第一个参数必须表示 this 参数：

```
class Bar
{
    static void FooEnabled(Bar obj)
    {
        return obj != null && obj.mode == Mode.Start;
    }

    static void FooEnabled(Bar obj, int x)
    {
        return x > 0;
    }
}
```

```
[Action]
void Foo(int x)
{
    this.mode = Mode.Running;
}
```

## A.1.5 参数域

模型程序可以为探索赋予有限域。这是通过将 [Domain] 属性应用于方法参数来完成的。域属性的形式是

```
[Domain("name")]
```

其中 name 是包含类中方法、属性或字段的名称字符串。其用法示例是

```
[Action]
static void Foo([Domain("SomeInts")] int x)
{
    /* ... */
}
```

```
static readonly Set<int> SomeInts = new Set<int>(1, 2, 3, 4);
```

如果将方法名作为域名且操作方法为静态，则域方法也必须为静态。对于基于实例的操作方法，域方法可以是静态或基于实例的。域方法不得带有参数。其返回类型必须为 `Set<T>`，其中 `T` 是被标记参数的类型。

只有具有有限域的类型才有默认域。这包括 `System.Boolean` 和所有 `enum` 类型。

域属性可应用于实例方法，以给出实例方法的隐式 `this` 参数的可能值。

## A.1.6 接受状态条件

模型程序的运行只能在接受状态下终止。确定给定状态是否为接受状态的谓词由 `[AcceptingStateCondition]` 属性给出。该属性的目标可以是方法、字段或属性。

该属性的用法示例是

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;

        [AcceptingStateCondition]
        static bool NoPendingRequests()
        {
            return pendingRequests.IsEmpty;
        }
    }
}
```

如果 [AcceptingStateCondition] 属性的目标是方法，则该方法可以是静态方法或实例方法。对于实例方法，如果条件对类的所有可达实例都成立，则状态为接受状态。返回类型必须为 System.Boolean。

## A.1.7 状态不变式

可以指示称为状态不变式的条件，这些条件必须在每个状态下都成立。任何状态不变式的失败都表示建模错误。

[StateInvariant] 属性表示目标方法、字段或属性必须在每个状态下都成立。

该属性的用法示例是

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;
        static int nPendingRequests = 0;

        [StateInvariant]
        static bool IsConsistent()
        {
            return pendingRequests.Count == nPendingRequests;
        }
    }
}
```

如果 [StateInvariant] 属性的目标是方法，则该方法可以是静态方法或实例方法。对于实例方法，如果返回值对类的所有可达实例都为 true，则认为状态不变式成立。返回类型必须为 System.Boolean。

## A.1.8 状态过滤器

状态过滤器是一个布尔条件，表示虽然状态有效，但应从探索中排除。[StateFilter] 属性表示其目标方法、属性或字段是状态过滤器。true 值表示状态将被包含；false 表示从探索中排除。

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;

        [StateFilter]
        static bool LimitNumberOfRequests()
        {
            return pendingRequests.Count < 4;
        }
    }
}
```

状态过滤器通常与 [Feature] 属性配合使用，以便可以选择性地应用。

## A.1.9 状态属性

[StateProperty] 属性表示探索算法在决定探索哪些状态时可能使用的附加信息。它可以应用于方法、属性或字段。属性是有名称的。如果在属性中未给出名称，则属性名称默认为目标名称。

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;

        [StateProperty("NumberOfRequests")]
        static int RequestCount()
        {
            return pendingRequests.Count;
        }
    }
}
```

## A.1.10 需求

有时记录模型程序元素与自然语言需求文档之间的链接很有用。我们为此目的使用形式为 [Requirement("string")] 的属性。该字符串提供回溯到外部需求源的可追溯性。

需求字符串会在符合性失败和状态不变式违反等错误上下文中打印。它们还可用于检查需求覆盖率。

[Requirement] 属性可以应用于任何 .NET 可特性元素。一个实体可以提供多个 [Requirement] 属性。

```
static class Bar
{
    [Requirement("*XYZ spec 3.2.4: Foo parameter must be nonnegative*")]
    static void FooEnabled(int x)
    {
        return x > 0;
    }

    [Action]
    static void Foo(int x) { /* ... */ }
}
```

### A.2 数据类型

## A.2.1 复合值

CompoundValue

具有结构相等性的数据记录的基类。

### 语法

```
public abstract class CompoundValue : AbstractValue, IComparable
```

### 方法

- **CompareTo(Object)**
  术语顺序。比较基于类型，并递归地基于字段。

- **ContainsObjectIds()**
  确定此值是否具有对象 ID（即为 LabeledInstance 类型）或具有带有对象 ID 的子树（例如，一组实例）。

- **Equality(CompoundValue, CompoundValue)**
  术语相等。

- **FieldValues()**
  以固定顺序返回此复合值的所有（只读）字段值的枚举。




GreaterThan(CompoundValue, CompoundValue)
项大于。

GreaterThanOrEqual(CompoundValue, CompoundValue)
项大于或等于。

Inequality(CompoundValue, CompoundValue)
项的不等式。

LessThan(CompoundValue, CompoundValue)
项小于。

LessThanOrEqual(CompoundValue, CompoundValue)
项小于或等于。

## 属性

- AsTerm
  返回此值的项表示。

- Sort
  返回此值的排序（抽象类型）。

## 注释

A `CompoundValue` 类似于 .NET `struct`，但与 `struct` 不同，`CompoundValue` 的子类型可以实现树结构。按构造，此类值可以是递归的，但必须没有循环。（从数学逻辑的角度来看，此类型的值可以被视为一个项，其函数符号是类型，其参数是字段值。）

`CompoundValues` 常用于建模抽象状态。只要实际可行，就应该使用它们而不是可变类，因为它们可以减少比较两个程序状态是否相等时所需的分析量。它们还倾向于促进清晰的风格，因为它们是只读数据结构。因此可以避免别名更新。

不变量：所有字段值（由 `FieldValues` 方法返回）必须具有固定顺序，并包含满足谓词 `IsAbstractValue(Object)` 的 `IComparable` 类型元素。此类的所有子类型的字段必须是 `readonly`。此不变量适用于 `CompoundValue` 的子类型，例如下面描述的集合类型。集合类型的类型参数 `T` 必须支持接口 `IComparable`。

### A.2.2 集合

`Set<T>`

不同值的无序集合。此类型是不可变的，并使用结构相等性。Add/remove 操作返回一个新集合。

### 语法

```
public sealed class Set<T> : CollectionValue<T>
```

### 构造函数

Set<T>()
构造一个类型 T 的空集合。应使用静态字段 Set<T>.EmptySet 而不是此构造函数。

Set<T>(IEnumerable<T>)
构造一个包含所有枚举元素的集合。

Set<T>(T[])
从参数列表中给定的元素构造一个集合。

### 方法

以下条目描述了此类型的一些方法。库文档中描述了更多方法。

Add(T)
返回一个集合，包含当前集合的所有元素，加上作为参数给出的值。

BigIntersect(Set<Set<T>>)
（静态方法。）分布式交集。返回参数值中包含的所有集合的交集；即，结果包含所有集合中共享的元素。

BigUnion(Set<Set<T>>)
（静态方法。）分布式集合并集。返回一个包含参数值中每个集合的所有元素的集合。

Choose()
使用内部选择从当前集合中选择一个任意值。

Contains(T)
测试给定元素是否在集合中。

Difference(Set<T>)
集合差集。与运算符 - 相同。

Exists(Predicate<T>)
存在量化。如果谓词对当前集合中至少一个元素成立，则返回 true。

ExistsOne(Predicate<T>)
唯一量化。如果谓词对集合中恰好一个元素成立，则返回 true，否则返回 false。

Forall(Predicate<T>)
全称量化。如果谓词对集合中所有元素成立，则返回 true，否则返回 false。

Intersect(Set<T>)
集合交集。与运算符 * 相同。这是当前集合和作为参数给出的集合共享的所有元素的集合。

IsProperSubsetOf(Set<T>)
真超集关系。

IsProperSupersetOf(Set<T>)
真子集关系。

IsSubsetOf(Set<T>)
子集关系。

IsSupersetOf(Set<T>)
超集关系。

Maximum()
返回在由 Compare-Values(Object, Object) 定义的项顺序下集合中的最大值。

Minimum()
返回在由 Compare-Values(Object, Object) 定义的项顺序下集合中的最小值。

Reduce<>(Reducer<T, S>, S)
迭代应用归约函数将集合映射为单个汇总值。

Remove(T)
返回一个包含此集合中除参数给出的值以外的每个元素的集合。如果值不在此集合中，则返回此集合。

Union(Set<T>)
与运算符 +（集合并集）相同。

等等...

库文档中描述了更多方法。

### 属性

以下条目描述了此类型的一些属性。库文档中描述了更多属性。

#### Count

返回集合中的元素数量（也称为集合的基数）。

IsEmpty
如果集合没有元素，则返回 true。否则返回 false。

等等...

### 字段

EmptySet
（静态。）排序 τ 的空集。

### 注释

Set 是不可变类型。Add/remove 操作返回一个新集合。相等性比较使用 Object.Equals。

正式地说，此数据类型表示一个对 (elementType, untyped set of values)，其中元素类型由类型参数 τ 给出。因此，集合仅在具有相同的排序（元素类型）并包含相同元素时才相等。例如，Set<int>.EmptySet != Set<string>.EmptySet。

## A.2.3 映射

Map<T, S>
键到值的有限映射。此类型是不可变的，并使用结构相等性。Add/remove 操作返回一个新映射。

### 语法

```
public sealed class Map<T, S> : CollectionValue<Pair<T, S>>
```

### 构造函数

以下条目描述了此类型的一些构造函数。库文档中描述了更多构造函数。

- Map<T, S>()
  默认构造函数。首选静态字段 Map<T, S>.EmptyMap，并应使用它而不是此构造函数。

- Map<T, S>(T, S)
  从作为参数给出的键和值创建一个映射。

- Map<T, S>(IEnumerable<Pair<T, S>>)
  从键值对创建一个映射。

- Map<T, S>(Pair<T, S>[])
  使用键/值对的参数数组创建一个映射。

等等...

### 方法

以下条目描述了此类型的一些方法。库文档中描述了更多方法。

- Add(T, S)
  生成一个映射，包含当前映射的所有键/值对，加上给定的键/值对。

- Add(Pair<T, S>)
  生成一个映射，包含当前映射的所有键/值对，加上给定的键/值对。

- Contains(Pair<T, S>)
  测试给定的键/值对是否在当前映射中。如果要检查给定键是否在映射中，请改用 ContainsKey(T)。

- ContainsKey(T)
  如果映射包含给定键，则返回 true，否则返回 false。

- Difference(Map<T, S>)
  映射差集。返回当前映射中不在作为参数给出的映射中的所有键/值对。如果两个映射共享键，则对应的值必须相同，否则将引发异常。这与 C# 中缀运算符 - 相同。

- Override(T, S)
  映射覆盖。返回一个与当前映射具有相同键/值对的映射，加上参数给出的键/值对。如果键在当前映射中存在，则结果中该键的值将是此方法第二个参数的值。

- Override(Map<T, S>)
  映射覆盖。返回包含作为参数给出的映射 s 的所有键/值对以及当前映射中在 s 中没有对应键的那些键/值对的映射。换句话说，此操作以给予 s 优先级的方式组合当前映射和 s。

- Override(Pair<T, S>)
  映射覆盖。返回包含当前映射的所有键/值对以及作为参数给出的键/值对 a 的映射，但如果 a 的键在当前映射中，则 a 的值将替换（即覆盖）结果中来自当前映射的对应值。

- Remove(Pair<T, S>)
  返回一个与当前映射具有相同键/值对的映射，但不包括作为参数给出的键/值对。如果键在当前映射中存在但关联了不同的值，则将引发异常。





### RemoveKey(T)

返回与当前映射具有相同键/值对的映射，但不包括键为给定参数的那个键/值对。

### RestrictKeys (IEnumerable<T>)

返回由当前映射中键*不*在给定参数集合中的元素组成的映射。

### RestrictValues (IEnumerable<S>)

返回由当前映射中值*不*在给定值集合中的元素组成的映射。

etc.

库文档中描述了更多方法。

## 属性

以下条目描述了此类型的一些属性。库文档中还描述了更多属性。

Count

映射中包含的键/值对的数量。

EmptyMap

类型为 <T, S> 的空映射。

IsEmpty

如果映射没有元素，则返回 true；否则返回 false。

Keys

映射中的键集合（即映射的定义域）。

Values

映射中的值集合（即映射的值域）。

etc.

## 备注

映射将键与值关联。映射类似于 .NET Dictionary 对象，但它们是不可变的，并使用结构相等性。添加/删除操作返回新映射。

## A.2.4 序列

### Sequence<T>

（可能重复的）值的有序集合。此类型是不可变的，并使用结构相等性。添加/删除操作返回一个新序列。

### Syntax

```
public sealed class Sequence<T> : CollectionValue<T>
```

### 构造函数

Sequence<T>()

构造一个空序列。优先使用静态字段 Sequence<T>.EmptySequence，而不是此构造函数。

Sequence<T>(IEnumerable<T>)

从集合中的元素构造一个序列。

Sequence<T>(params T[])

从 params 参数构造一个序列。

### 方法

以下条目描述了此类型的一些方法。库文档中描述了更多方法。

AddFirst(T)

返回一个序列，其 Head 为给定参数元素，其 Tail 等于当前序列。

AddLast(T)

返回一个序列，其 Front 等于当前序列，其 Last 为给定参数元素。

BigConcatenate(IEnumerable<Sequence<T>>)

（静态方法。）分布式串联。按顺序串联序列集合中的每个序列，返回形成的序列。如果给定参数的集合为空，则返回空序列。

Concatenate(Sequence<T>)

序列串联。返回由当前序列的元素后跟给定参数序列的元素组成的序列。这与 C# 中缀运算符 + 相同。

Contains(T)

测试给定元素是否存在于序列中。

IndexOf(T)

返回给定元素在序列中首次出现的基于零的索引，如果未出现则返回 -1。

IsPrefixOf(Sequence<T>)

如果当前序列的元素是给定参数序列的首个元素，则返回 true；否则返回 false。

LastIndexOf(T)

返回给定对象在序列中最后一次出现的基于零的索引，如果未出现则返回 -1。

Remove(T)

返回与当前序列相同但不包含给定参数元素首次出现的序列。

Reverse()

返回一个序列，其元素与当前序列相同，但顺序相反。

Unzip<T2>(Sequence<Pair<T, T2>>)

（静态方法。）返回一对序列，其元素取自一对序列。

Zip<T2>(Sequence<T>, Sequence<T2>)

（静态方法。）返回由给定参数序列中的元素组成的对序列。

etc.

库文档中描述了更多方法。

### 属性

以下条目描述了此类型的一些属性。库文档中还描述了更多属性。

Count

获取序列中包含的元素数量。

Front

返回当前序列中删除最后一个元素后的子序列。

Head

返回序列的第一个元素。如果序列为空，则引发异常。

IsEmpty

如果序列没有元素，则返回 true；否则返回 false。

Item[int]

获取指定索引处的元素。这是 C# 索引器运算符。注意：这是一种线性时间查找，仅在序列仅包含少量元素或访问较大序列开头或结尾附近的元素时才提供便利。数据类型 ValueArray<T> 更适合需要频繁随机访问但很少添加或删除元素的大量元素。数据类型 `Sequence<T>` 更适合通过 `Head` 和 `Tail` 操作进行频繁添加或删除以及递归细分。

### Last

返回当前序列的最后一个元素。

### Tail

返回当前序列中删除第一个元素后的子序列。如果序列为空，则引发异常。

etc.

库文档中描述了更多属性。

### 字段

### EmptySequence

类型为 `T` 的空序列。

### 备注

序列包含可索引的元素。序列类似于 ArrayList，但与 ArrayList 不同，它们是不可变的。序列实现为双向链表（在开头或结尾串联是常数时间）。查找是线性时间；如果可能，调用者应使用 `foreach (T val in sequence) ...` 而不是 `for (int i = 0; i < sequence.Count; i += 1) ... sequence[i]...`

## A.2.5 值数组

### ValueArray<T>

为数组提供结构相等性的不可变类型。

### Syntax

```
public sealed class ValueArray<T> : CollectionValue<T>
```

### Constructors

```
ValueArray<T>(T[])
```

### 方法

库文档描述了此类型的方法。它们与其他 NModel 集合类型的方法相似。

### 属性

以下条目描述了此类型的一些属性。库文档中还描述了更多属性。

Count

返回值数组中的元素数量。

IsEmpty

如果值数组没有元素，则返回 true；否则返回 false。

Item(int)

Length

etc...

## A.2.6 包

### Bag<T>

可能重复元素的无序集合。这也称为多重集。该类型是不可变的；添加/删除方法返回一个新包。

### Syntax

```
public sealed class Bag<T> : CollectionValue<T>
```

### 构造函数

Bag<T>()

构造一个空包。优先使用静态字段 Bag<T>.EmptyBag，而不是使用此构造函数形式。

Bag<T>(IEnumerable<T>)

从集合中获取元素构造一个包。生成的包的 Count 将与给定参数集合中的值数量相同。

Bag<T>(params T[])

使用作为 params 参数给定的元素构造一个包。包的 Count 将与构造函数的参数数量相同。

Bag<T>(IEnumerable<Pair<T, int>>)

使用作为对枚举给定的元素及其对应的重数构造一个包。

Bag<T>(Pair<T, int>[])

使用作为元素及其对应重数对的 params 参数构造一个包。

### 方法

以下条目描述了此类型的一些方法。库文档中描述了更多方法。

### Add(T)

创建一个与当前包相同的包，但给定参数值的重数大一。

### CountItem(T)

返回给定参数值在此包中出现的次数。该数字称为项的重数。

### Difference(Bag<T>)

创建一个包，其中每个元素的重数是当前包与给定参数包中的重数之差；也就是说，它返回一个包，其中此包的所有元素都已从当前包中移除。这与 C# 中缀运算符 - 相同。

### Intersection(Bag<T>)

包交集。返回包含当前包与给定参数包共享的元素的包。结果的重数是参数重数的两两最小值。这与 C# 中缀运算符 * 相同。

### Remove(T)

创建一个与当前包具有相同元素的包，但给定参数元素 x 的重数减一。如果 x 的重数为零，则此操作返回当前包。

### RemoveAll(T)

创建一个与此包具有相同元素的包，但省略给定参数元素的所有出现。

### Union(Bag<T>)

创建一个包，其中每个元素的重数是当前包与给定参数包中元素重数之和。

etc.

库文档中描述了更多方法。

### 属性

以下条目描述了此类型的一些属性。库文档中还描述了更多属性。

### Count

返回包中的元素数量。这是此包中唯一元素的所有重数之和。

### CountUnique

返回此包中唯一元素的数量。（注意：如果包中某些元素出现多次，则此数字小于 Count 给出的元素数量。）





### IsEmpty

如果袋中没有元素，则返回 true；否则返回 false。

### Keys

返回所有重数大于零的元素的集合。

etc.

库文档中还描述了更多属性。

### Fields

`EmptyBag`
（静态字段。）类型 T 的不包含任何元素的袋。

### Remarks

对于任意值 x，x 的重数是 x 在袋中出现的次数，如果 x 不在袋中则为零。

该数据类型是不可变的；添加/删除操作返回一个新袋。

相等性是结构性的。如果两个袋包含相同的元素且重数相同，则它们相等。顺序不影响相等性。

### A.2.7 Pair

`Pair<T, S>`
具有结构相等性的二元元组。

### Syntax

```
public struct Pair<T, S> : IAbstractValue, IComparable
```

### Constructors

`Pair<T, S>(T, S)`
使用给定参数初始化对的新实例。

### Methods

`Equality(Pair<T, S>, Pair<T, S>)`
对 Pair 进行深度结构相等性比较。

etc.

### Properties

`First`
第一个值。

`Second`
第二个值。

etc.

### A.2.8 Triple

`Triple<T, S, R>`
具有结构相等性的三元组。

### Syntax

```
public struct Triple<T, S, R> : IAbstractValue, IComparable
```

### Constructors

```
Triple<T, S, R>(T, S, R)
```

使用给定参数初始化三元组的新实例。

### Methods

```
Equality(Triple<T, S, R>, Triple<T, S, R>)
```

结构相等性。

etc.

### Properties

- First
  第一个值。
- Second
  第二个值。
- Third
  第三个值。
- 等等。

### A.2.9 Labeled instance

`LabeledInstance<T>`
以实例字段作为状态变量的类型的基类。每个包含充当模型程序状态变量的实例字段的类型 τ 必须继承基类 LabeledInstance<T>。

### Syntax

```
public class LabeledInstance<T> : LabeledInstance
```

### Constructors

```
LabeledInstance<T>()
```

`LabeledInstance<T>` 的每个子类型 τ 必须提供一个公共默认构造函数。此构造函数不得更改状态。

### Methods

- CompareTo(Object)
- ContainsObjectIds()
  返回 true。

```
Create()
```

（静态方法。）分配新对象的工厂方法。必须在模型中使用此工厂，而不是公共构造函数。大多数模型将通过应用于操作参数的 `Domain("new")` 属性而不是此工厂方法来创建实例。`Create` 方法只能在操作方法的上下文中调用。

```
GetSort()
```

τ 的排序（抽象类型）。排序用于跨模型程序匹配类型。

```
Initialize()
```

`LabeledInstance<T>` 的每个子类型 τ 必须重写 `Initialize` 方法。此方法将当前对象的所有实例字段重置为其初始值。

### Properties

```
AsTerm
```

返回此值的术语表示。

```
Label
```

```
Sort
```

返回此值的排序（抽象类型）。

### Remarks

必须使用 `LabeledInstance<T>` 的子类型 τ 才能在 NModel 中使用对象进行编程。参见第 15 章。

### A.3 Action terms

本节解释如何构造和访问用于表示操作的术语。Action 数据类型派生自基础数据类型 CompoundTerm，而 CompoundTerm 派生自 Term。它表示一种不可变类型，其值为操作。

用于使用和创建可访问操作的主要方法如下。相同的方法也可用于 CompoundTerm 类型，但在操作操作时最为相关。

### Create(string, params IComparable[])

使用给定字符串名称和 .NET 值数组创建操作的静态方法。非术语值将转换为术语。

例如，Action.Create("A", 5, new Set<string>({"c", "b"})) 创建操作 A(5,Set<string>({"c", "b"})).

### Parse(string)

将给定字符串解析为操作的静态方法。

例如，Action.Parse("A(5,Set<string>({"c","b"})")) 创建操作 A(5,Set<string>({"c", "b"})).

### Name

返回操作的名称（函数符号）。

例如，给定上述操作 a，a.Name 是字符串 "A"。

### this[int]

操作具有一个索引器，对于操作 a 的每个有效参数位置 k，它获取 a 的第 k 个子项并将其作为 IComparable 返回底层 .NET 值。如果 a 的第 k 个子项没有作为 .NET 值的有效、上下文无关的解释，则返回的值是该项本身。

例如，给定上述 a，(int)a[0] 是整数 5，(Set<string>)a[1] 是包含字符串 "c" 和 "b" 的集合，a[2] 抛出 InvalidOperationException。

另一个示例，设 a 为操作 Foo(bar(3), "baz")，则 (Term)a[0] 是项 bar(3)，(string)a[1] 是字符串 "baz"。

## B 命令参考

本附录描述了可视化和分析工具 mpv（模型程序查看器）、测试生成器工具 otg（离线测试生成器）和测试运行器工具 ct（符合性测试器）的命令行选项。

### B.1 模型程序查看器，mpv

### B.1.1 用法

```
mpv [/reference:<string>]* [/initialTransitions:<int>]*
[/transitionLabels:[None|ActionSymbol|Action]]*
[/nodeLabelsVisible:[+|-]]* /[initialStateColor:<string>]*
[/hoverColor:<string>]* /[selectionColor:<string>]*
[/deadStateColor:<string>]* /[deadStatesVisible:[+|-]]*
[/unsafeStateColor:<string>]* /[maxTransitions:<int>]*
[/loopsVisible:[+|-]]* /[mergeLabels:[+|-]]*
[/acceptingStatesMarked:[+|-]]*
[/stateShape:{Box|Circle|Diamond|Ellipse|Octagon|Plaintext}]*
[/direction:{TopToBottom|LeftToRight|RightToLeft|BottomToTop}]*
[/combineActions:[+|-]]* /[livenessCheckIsOn:[+|-]]*
[/safetyCheckIsOn:[+|-]]* /[testSuite:<string>]* /[fsm:<string>]*
[/startTestAction:<string>]* /[group:<string>]* <model> @<file>
```

### B.1.2 示例

```
mpv @mpv_args.txt
mpv /fsm:M1.txt /fsm:M2.txt
mpv /testSuite:ContractTest.txt
mpv /r:NewsReaderUI.dll NewsReader.Factory.Create
mpv /r:Controller.dll Reactive.Factory.Create /safetyCheckIsOn+
```

### B.1.3 选项

/?, /help
显示用法信息并退出。

[/reference:<string>]*
引用的程序集。（短形式：/r）

[/initialTransitions:<int>]*
最初探索的转换数量，上限为 maxTransitions。负值表示无上限。默认值：'-1'。

[/transitionLabels:None|ActionSymbol|Action]*
确定显示为转换标签的内容。默认值：'Action'。

[/nodeLabelsVisible:[+|-]]*
节点标签的可见性。默认值：'+'。

[/initialStateColor:<string>]*
初始状态的背景颜色。默认值：'LightGray'。

[/hoverColor:<string>]*
悬停在边或节点上时使用的线条和操作标签颜色。默认值：'Lime'。

[/selectionColor:<string>]*
选择节点时使用的背景颜色。默认值：'Blue'。

[/deadStateColor:<string>]*
死状态的背景颜色。死状态是无法到达任何接受状态的状态。默认值：'Yellow'。

[/deadStatesVisible:[+|-]]*
死状态的可见性。默认值：'+'。

[/unsafeStateColor:<string>]*
违反安全条件（状态不变量）的状态的背景颜色。默认值：'Red'。

[/maxTransitions:<int>]*
图中绘制的最大转换数量。默认值：'100'。

[/loopsVisible:[+|-]]*
起始状态和结束状态相同的转换的可见性。默认值：'+'。

[/mergeLabels:[+|-]]*
相同起始和结束状态之间的多个转换显示为带有合并标签的一个转换。默认值：'+'。

[/acceptingStatesMarked:[+|-]]*
用粗略边框标记接受状态。默认值：'+'。

[/stateShape:Box|Circle|Diamond|Ellipse|Octagon|Plaintext]*
状态形状。默认值：'Ellipse'。

[/direction:TopToBottom|LeftToRight|RightToLeft|BottomToTop]*
图布局方向。默认值：'TopToBottom'。

[/combineActions:[+|-]]*
是否通过单个标签查看匹配的开始和结束操作。默认值：'-'。

[/livenessCheckIsOn:[+|-]]*
标记当前视图中无法到达任何接受状态的状态。默认值：'-'。

[/safetyCheckIsOn:[+|-]]*
标记违反安全条件（状态不变量）的状态。默认值：'-'。

/testSuite:<string>*
包含要查看的操作序列（测试用例）序列的文件名。

[/fsm:<string>]*
包含 fsm（FSM 类型对象）的术语表示 fsm.ToTerm() 的文件名。多个 FSM 将组合成一个乘积。

[/group:<string>]*
用作分组抽象函数的状态属性名称，如第 11.2.5 节所述。

[/startTestAction:<string>]*
测试用例的启动操作名称。仅在提供 testSuite 时使用此值。默认值：'Test'。

<model>*
返回 ModelProgram 实例对象的工厂方法的完全限定名称。多个模型程序将组合成一个乘积。

@<file>
读取响应文件以获取更多选项。





## B.2 离线测试生成器，otg

### B.2.1 用法

```
otg [/reference:<string>]* [/file:<string>]* [/append[+|-]]* [/fsm:<string>]* <model>* @<file>
```

### B.2.2 示例

```
otg @otg_args.txt
otg /r:ClientServer.dll ClientServer.Factory.Create /fsm:Scenario.txt
otg /r:ClientServer.dll ClientServer.Factory.Create /file:Test.txt
```

### B.2.3 选项

/?, /help

显示用法信息并退出。

[/reference:<string>]*
引用的程序集。（短形式：/r）

[/file:<string>]*
保存测试套件的文件。如果未提供文件，则使用控制台。（短形式：/f）

[/append[+|-]]*
如果为 false，则覆盖文件；否则，生成的测试套件将追加到文件末尾。默认值："."。（短形式：/a）。

[/fsm:<string>]*
包含 fsm（FSM 类型的对象）的术语表示 fsm.ToTerm() 的文件的文件名。多个 FSM 将组合成一个乘积。

<model>*
返回 ModelProgram 实例的工厂方法的完全限定名。多个模型将组合成一个乘积。

@<file>
读取响应文件以获取更多选项。

## B.3 一致性测试器，ct

### B.3.1 用法

```
ct /iut:<string> [/modelStepper:<string>] /reference:<string>+
[/coverage:<string>]* [/steps:<int>] [/maxSteps:<int>]*
[/runs:<int>]* [/observableAction:<string>]*
[/cleanupAction:<string>]* [/internalAction:<string>]*
[/waitAction:<string>]* [/timeoutAction:<string>]* [/timeout:<int>]*
[/continueOnFailure[+|-]]* [/logFile:<string>]* [/randomSeed:<int>]*
[/overwriteLog[+|-]]* [/testSuite:<string>]* [/fsm:<string>]*
[/startTestAction:<string>]* <model>* @<file>
```

### B.3.2 示例

```
ct @ct_args.txt
ct /r:Stepper.dll /iut:ClientServerImpl.Stepper.Create
/testSuite:ContractTest.txt
ct /r:ClientServer.dll ClientServer.Factory.Create /r:Stepper.dll
/iut:ClientServerImpl.Stepper.Create /fsm:Scenario.txt /runs:1
```

### B.3.3 选项

/?, /help

显示用法信息并退出。

/iut:<string>

待测实现，返回实现 IStepper 的对象的工厂方法的完全限定名。

[/strategy:<string>]

接受参数 (ModelProgram modelProgram, string[] coverage) 并返回实现 IStrategy 的对象的创建器方法的完全限定名。如果未指定，则使用默认模型步进器，该步进器忽略覆盖点名称（如果有）。（如果提供了 testSuite，则忽略此选项。）

/reference:<string>+

引用的程序集。（短形式：/r）

[/coverage:<string>]*

模型步进器使用的覆盖点名称。（如果提供了 testSuite，则忽略此选项。）

[/steps:<int>]*

单个测试运行应具有的所需步骤数。达到该数字后，仅使用清理测试器操作，测试运行继续直到到达接受状态或步骤数达到 MaxSteps（以先发生者为准），0 表示无界，测试用例将执行直到发生一致性失败或不再启用任何操作。（如果提供了 testSuite，则此值设置为 0。）默认值：'0'。

[/maxSteps:<int>]*
单个测试运行可以具有的最大步骤数。此值必须为 0（表示无界）或大于或等于 steps。默认值：'0'。

[/runs:<int>]*
所需的测试运行次数。达到此数字后测试停止。负值或 0 表示无界。（如果提供了 testSuite，则此值设置为测试套件中的测试用例数量。）默认值：'0'。

[/observableAction:<strings>]*
由实现控制的操作的操作符号。其他操作由测试器控制。（短形式：/o）

[/cleanupAction:<string>]*
在清理阶段用于结束测试运行的操作的操作符号。在清理阶段省略其他操作。（短形式：/c）

[/internalAction:<string>]*
测试器操作的操作符号，这些操作与实现不共享且不用于一致性评估。其他测试器操作将传递给实现步进器。（短形式：/i）

[/waitAction:<string>]*
用于在未启用任何可控操作的状态下等待可观察操作的操作的名称。等待操作是可控且内部的，并且必须接受一个整数参数，该参数确定以毫秒为单位的等待时间，在此期间预期会发生可观察操作。

[/timeoutAction:<string>]*
当等待操作已执行且在等待操作提供的时间限制内未发生可观察操作时发生的操作的名称。超时操作是可观察的且不接受参数。

[/timeout:<int>]*
测试器操作传递给实现步进器后必须返回的时间量（以毫秒为单位）。默认值：'10000'。

[/continueOnFailure[+|-]]*
发生一致性失败时继续测试。默认值：'+'。

[/logFile:<string>]*
记录测试结果的文件名。如果未提供日志文件，则使用控制台。

[/randomSeed:<int>]*
用于计算全局选择控制器用于选择测试器操作的伪随机数序列起始值的数字。如果指定了负数，则使用其绝对值。如果未指定或提供 0，则生成随机数作为种子。默认值：'0'。（短形式：/seed）

[/overwriteLog[+|-]]*
如果为 true，则覆盖日志文件；否则，测试结果将追加到日志文件。默认值：'+'。

[/testSuite:<string>]*
包含用作测试套件的操作序列序列的文件的文件名。

[/fsm:<string>]*
包含 fsm（FSM 类型的对象）的术语表示 fsm.ToTerm() 的文件的文件名。多个 FSM 将组合成一个乘积。

[/startTestAction:<string>]*
测试用例的启动操作名称。仅在提供 testSuite 时使用此值。默认 "Test" 操作符号被视为内部测试操作符号。如果提供了其他操作符号，则默认情况下不将其视为内部操作符号。默认值：'Test'。

<model>*
返回 ModelProgram 子类的对象的工厂方法的完全限定名。多个模型将组合成一个乘积。

@<file>
读取响应文件以获取更多选项。

## C 术语表

### 未定义的术语

以下技术术语被使用但未在此术语表中定义。我们假设它们来自计算机科学或 C# 的通常含义。
代理, 算法, 分配, 参数, 布尔值, 回调函数, 代码, 代码分支, 编译, 编译器, 数据结构, 数据类型, 声明, 递减, 开发者, 目录, 元素, 执行, 执行, 表达式, 字段, 文件, 文件类型, 框架, 全局变量, 输入, 实例变量, 交错, 键, 局部变量, 主方法, 方法, 内存, 内存泄漏, 多线程, 取反, 对象, 对象 ID, 输出, 重载, 程序, 编程语言, 参数, 返回, 返回值, 软件, 语句, 静态方法, 静态变量, 同步, 系统, 文本文件, 类型, 值, 变量

### 定义

先验测试。离线测试。

抽象值。其唯一操作是相等性的值。抽象值可用于消除同构状态。NModel 认为对象 ID 的术语标签是抽象值。

抽象。考虑某些细节并忽略其余部分。选择抽象级别。我们区分数据抽象、行为抽象和环境抽象。

抽象函数。状态属性。

接受状态。允许运行停止的状态。通常，在达到某些目标或完成某些工作时选择接受状态。

接受状态条件。定义接受状态的谓词。

操作。所选抽象级别下行为的最小单位。一个离散的、不连续的、原子的执行步骤。执行操作会导致状态转换。在反应式系统中，我们区分可控操作和可观察操作。在模型程序中，操作是操作方法的调用。在 NModel 框架中，操作由术语表示。

操作方法。模型程序中与操作关联的方法。与辅助方法相对。

操作符号。操作的名称。操作符号通常与相应操作方法的名称相同，但不总是如此。

操作词汇表。模型程序使用的操作符号集合。

活动状态。所有启用操作均为可控操作的状态。

自适应。记住先前操作选择历史的策略。自适应策略被认为能够学习。与无记忆策略相对。

分析。参见基于模型的分析、初步分析、安全分析、活性分析、静态分析。

动画。仿真。

API。应用程序编程接口。

应用程序。用户可以启动以执行某些活动的软件。在 .NET 中，应用程序是带有主方法的程序集，通常具有 .exe 文件类型。应用程序可以使用库。

应用程序编程接口 (API)。库提供的设施。在 C# 中，即其公共类和方法。

近似。包含另一个更大的 FSM 的某些但不是所有状态和转换的 FSM。非穷尽但使用采样或修剪的探索生成真实 FSM 的近似。

弧。链接。

元数。操作的参数数量。

程序集。在 .NET 中，编译源程序的输出。程序集是 .NET 框架的组件。程序集可以是应用程序或库。

断言。执行到达时应为真的谓词。在 xUnit 测试框架中，断言用作神谕以确定测试是否通过或失败。断言可用于运行时检查。

赋值。用新值替换变量的先前值。也称为更新。为状态变量赋值会导致转换。





**保证方法**。一种用于暴露软件中*缺陷*或收集有关软件其他信息的技术，目的是提高其质量。*测试*、*检查*和*静态分析*是保证方法。

**异步步进器**。用于测试*响应式系统*的*步进器*。异步步进器维护一个观察*队列*。

**原子的**。一种运行至完成、不会被其他活动中断或抢占的活动。动作必须是原子的。

**原子动作**。与没有返回值或带有*out*或*byref*参数的动作*方法*的调用和返回相关联的单个动作。与*拆分动作*相对。

**特性**。在 C# 中，应用于声明的标签，存储在*程序集*中，并在程序运行时可访问。NModel 库定义了用于标记*动作*和*模型程序*其他部分的特性。

**包**。可能包含重复元素的无序集合。也称为*多重集*。在 NModel 库中，*包*是*复合值*。

**行为**。程序或系统可以执行的所有*运行*的完整集合。

**行为抽象**。应用于语句和方法的*抽象*。更高级别的行为抽象使用更少的语句或方法，其中*模型程序*中的每个语句或方法代表*实现*中的更多行为。

**行为覆盖率**。衡量行为方面的*覆盖率*，例如*状态覆盖率*或*转换覆盖率*。与*结构覆盖率*相对。

**二元关系**。*对*的*集合*。

**缺陷**。一个有时用于指代*缺陷*、有时用于指代*失败*的词——这是两个不同的概念！

**中国邮差巡回**。*邮差巡回*。

**清理动作**。在*即时测试*期间，为完成*测试运行*而朝*接受状态*取得*进展*的动作。关闭文件是清理动作的一个示例。

**封闭系统**。所有动作均为*可控*的系统。与*响应式系统*相对。

**组件**。可以独立部署的软件单元。*程序集*是 .NET 框架的组件。

**组合**。将独立的*模型程序*合并为称为*产品*的新模型程序的操作。在组合下，模型程序为*共享动作*同步步骤，并交错其共同*动作词汇*中未包含的动作。

**复合值**。NModel 数据类型，一种可以处理树形结构和可变长度数据的值类型。NModel 数据类型 set、map、sequence、值数组和 bag 派生自复合值。

**并发系统**。同一时间运行多个程序的系统。多线程程序和分布式系统是并发系统的示例。

**符合**。处于符合状态。

**符合性**。实现与模型程序之间的一致性。

**合取**。包含 and 运算符的表达式，在 C# 中为 &&。与*析取*相对。

**契约模型程序**。旨在充当规范的模型程序。与*场景模型程序*相对。

**控制状态**。确定哪些动作处于启用状态的状态部分。出现在启用条件中的状态变量。与*数据状态*相对。

**控制结构**。控制执行哪些语句以及执行顺序的代码。在模型程序中，控制结构由启用条件替代。

**可控动作**。可以在测试驱动程序控制下调用的动作。也称为测试人员动作。与*可观察动作*相对。

**覆盖**。通过执行程序的某些部分或属性来访问覆盖点。

**覆盖率**。衡量已进行多少测试的指标。

**覆盖点**。程序中用于衡量覆盖率的部分或属性，通过计算其被执行、访问或以其他方式被使用的次数来衡量。状态、动作或代码中的分支都可以是覆盖点。策略可以使用覆盖点。在 NModel 框架中，覆盖点由术语表示。

**当前状态**。转换之前的状态。

**循环**。图中的环路。FSM 中的循环表示重复行为，可能指示活锁。

**数据抽象**。应用于变量的*抽象*。更高级别的数据抽象使用更少的变量、更少的变量值和更简单的数据类型。

**数据状态**。不确定控制流的状态部分。与*控制状态*相对。

**死状态**。无法到达*接受状态*的状态。达到死状态的系统会发生活性失败。死状态指示死锁或活锁。

**死锁**。程序到达没有启用动作的状态而停止执行的活性失败。

**递减动作权重**。在某类*策略*中，与*动作*关联并决定其选择概率的数字。权重最初被赋予某个值，并在每次执行动作时递减。

**德·摩根定律**。描述如何否定涉及*and*和*or*的表达式：! (p && q) == !p || !q。

**缺陷**。可能导致*失败*的错误代码或缺失代码。也称为*故障*或*缺陷*。

**委托**。在 C# 中，其实例为方法的类型。在*异步步进器*中，*观察者*被分配给委托。

**依赖特性**。没有自身*状态变量*的*特性*。依赖特性常用于*场景控制*。

**派生状态**。查询*状态*但不更改它的方法或属性。

**设计**。描述系统或程序如何由各部分构建以及各部分如何通信。与*规范*相对。

**确定性**。一种*响应式系统*，其中如果*可观察动作*在某个*状态*中发生，那么当再次访问相同状态时，相同的可观察动作会再次发生。这一事实可被*自适应策略*利用。

**差集**。包含一个集合中但不在第二个集合中出现的元素的*集合*。或者，对两个集合进行返回其差集的操作。

**有向图**。每个*链接*都有方向的*图*。*FSM*可以由有向图表示，其中节点表示*状态*，链接表示*转换*，每个链接都从*当前状态*指向*下一个状态*。

**禁用**。未*启用*。

**析取**。包含*or*运算符的表达式，在 C# 中为 `||`。与*合取*相对。

**分布式系统**。拥有多台计算机的系统。分布式系统也是*并发系统*。

**域**。在*探索*期间，*动作*参数值取自的集合。为了*可探索*，*模型*程序中每个动作的每个参数都必须具有有限域。

**动态函数**。系统*运行*期间演变的键/值关系。动态函数可以由*映射*表示。

**边**。*链接*。

**启用**。当*动作*可以发生、允许被调用或其*启用条件*为真时，该动作处于启用状态。

**启用条件**。与*动作*关联的谓词。当其*启用条件*为真时，动作处于启用状态。启用条件控制*模型程序*执行时动作的顺序。启用条件也称为*前置条件*或*守卫*。

**结束状态**。下一个*状态*。

**环境抽象**。应用于控制结构的*抽象*。更高级别的环境抽象用*非确定性*替代控制结构。

**事件驱动系统**。响应式*系统*。

**穷尽的**。考虑每种可能性的分析。例如，穷尽探索生成真正的*FSM*。对“无限”程序进行穷尽分析是不可行的。

**可探索的**。每个参数都具有有限*域*的*模型程序*。

**探索**。从*模型程序*生成*FSM*的分析技术。

**工厂方法**。返回对象的方法。在 NModel 框架中，工厂方法应用于*库模型程序*、*FSM 模型程序*或*FSM 文本文件*，以创建可用于*探索*或*测试*的 *ModelProgram* 类的实例。

**失败**。对于*断言*，求值为 false。对于程序，发生*失败*。对于测试用例，导致程序发生*失败*。

**失败**。程序不满足其*规范*或违反*符合性*的情况。某些失败是由*缺陷*引起的。

**故障**。缺陷。

**特性**。可能包含在*模型程序*中或从中排除的相关*状态变量*和*动作*组。

**面向特性的建模**。通过组合独立的*特性*来构建*模型程序*。

**字段映射**。将对象标识符与关联数据值相关联的表。NModel 框架使用字段映射来支持*面向对象建模*。

**完成动作**。*拆分动作*中的第二个动作，与*动作方法*的返回相关联。

**有限状态机 (FSM)**。*状态转换*的有限集合，以及对*初始状态*和任何*接受状态*的标识。FSM 可以表达*场景*。探索从*模型程序*生成*FSM*。

**有限分支**。在每个状态中只有有限数量的*转换*处于启用状态的*模型程序*。有限分支模型程序是*可探索*的。与*无限分支*相对。





**finitize.** 编写一个有限模型程序来模拟“无限的”系统，或将对“无限的”模型程序的探索限制为生成有限状态机。剪枝和采样是有限化探索的方法。

**formal.** 用可自动分析的表示法表达，例如编程语言。与 _非正式的_ 相对。

**frontier.** 在探索过程中，已到达但其启用的转换尚未执行的状态。

**functional.** _状态无关的._

**FSM.** _有限状态机._

**FSM model program.** 用 C# 编码的模型程序，由表示 _有限状态机_ 转换的 _术语_ 序列组成。

**FSM text file.** 在文本文件中编码的模型程序，由表示 _有限状态机_ 的 _术语_ 组成。

**fully qualified name.** 在 C# 中，加在 _简单名称_ 前面的命名空间名。完全限定名应当是唯一的。

**GAC.** _全局程序集缓存._

**generic failure.** 不需要 _神谕_ 即可检测的故障，例如崩溃（未处理的异常）、内存泄漏或 _死锁_。

**Global Assembly Cache (GAC).** 在 .NET 中，存储已安装软件程序集的特殊目录。程序集也可能位于其他位置。

**graph.** 由 _节点_ 通过 _链接_ 连接而成的数据结构。_有限状态机_ 可以用有向图表示。

**group label.** _状态属性._

**grouping.** _状态分组._

**guard.** _启用条件._

**guarded update program.** 由守卫更新规则组成的程序。我们的模型程序是守卫更新程序。

**guarded update rule.** 一个操作及其 _启用条件_。

**helper method.** _模型程序_ 中不是 _操作方法_ 的方法。

**hidden state.** _实现_ 中未在 _模型程序_ 中表示的状态。

**immutable.** 值不能被更改的数据类型。对不可变值的操作必须构造该类型的一个新值。在 C# 中，string 类型是不可变的。NModel 库中定义的数据类型都是不可变的。

**implementation.** 由 _规范_ 或 _模型程序_ 描述的程序、系统或组件。

**implementation under test (IUT).** 测试的对象，即在测试运行期间执行的实现。

**indexer.** 在 C# 中，使用索引访问数据结构的构造，就像访问数组一样。NModel 库通过索引器提供对操作术语参数的访问。

**“infinite.”** 也许在数学上并非无限的，但太大以至于无法存储每个元素，或无法逐个考虑每个元素。对“无限的”程序进行穷举分析是不可行的；分析必须进行有限化。

**infinitely branching.** 某些状态中启用了“无限的”数量转换的模型程序，因为操作具有“无限的”域。无限分支的模型程序不可探索，但可以通过适当的参数生成使其可探索。

**informal.** 用无法自动分析的表示法表达，例如自然语言或手绘图表。与 形式化的 相对。

**initial state.** 运行开始的状态。有必要识别有限状态机的初始状态。

**inspection.** 人们检查文档或代码以查找错误的保证方法。非正式文档可以接受检查。

**interesting.** 部分探索的状态，或具有通往部分探索状态的路径的状态。策略可能会优先选择通往值得关注的状态的操作。

**internal action.** 模型程序中没有对应于实现中操作且不由步进器执行的操作。内部操作通常用于在测试套件中选择测试用例。

**intersection.** 包含两个集合共享元素的集合。或，对两个集合返回其交集的操作。在组合中，产品的允许迹属于各个模型程序的循环扩展的迹的交集。

**invariant.** 应在每个可达状态中为真的谓词。不变式表达安全性要求。

**invocation.** 方法调用，包括方法名称及其所有参数。或，该方法调用的执行。操作方法的调用是一个操作。

**isomorphic states.** 存在使其相等的抽象值替换的状态。同构意味着“形状相同”。例如，如果状态存储的数据结构形状相同且存储相同的值（对象 ID 除外），则它们是同构的。排除同构状态可以大大减少探索期间必须考虑的状态数量。

**IUT.** 测试中的实现。

**lazy.** 直到需要时才计算元素的算法。本书讨论的探索算法是惰性的。

**learn.** 自适应策略据说会做的事情。

**level of abstraction.** 模型程序中表示的来自实现的细节量。较低的抽象级别表示更多细节；较高级别表示较少细节。

**level of integration.** 用于测试或其他项目活动的组装程序单元数量的定性度量，范围从单元级别（仅一个或几个单元）到系统级别（所有单元）。

**library.** 提供可由应用程序或其他库使用的 API 的组件。在 .NET 中，库是没有主方法的程序集，通常具有文件类型 .dll。

**library model program.** 通过编译带有状态变量、操作方法和启用条件的 C# 模型程序而创建的库。

**link.** 图中两个节点之间的连接。也称为边或弧。在有限状态机中，链接表示转换。

**livelock.** 执行无休止地继续，永远不会到达接受状态的活性失败。

**liveness.** 某些好事将会发生的属性：执行将到达接受状态并避免死状态、死锁和活锁。或，给定的场景将被执行。与 安全性 相对。

**liveness analysis.** 通过搜索死状态或尝试执行给定场景来检查活性。

**lockstep execution.** 在基于模型的测试中，模型程序和实现的操作同时执行。锁步执行由名为步进器的测试框架支持。

**loop extension.** 在组合中，通过为其他模型程序中非共享操作的每个操作添加自环而形成的模型程序。

**map.** 将唯一键与值关联的集合。在 NModel 库中，map 是复合值。

**match.** 确定在组合中将被合并的独立模型程序中的哪些操作。匹配同时考虑操作符号和参数值。

**memoryless.** 不记住先前操作选择历史的策略。与 自适应的 相对。

**model checking.** 类似于探索的分析技术，通常检查表示为时序逻辑公式的属性。

**model program.** 描述称为实现的另一个程序、系统或组件行为的程序。模型程序可以作为规范或设计。我们区分契约模型程序和场景模型程序。

**model-based analysis.** 使用模型程序来调试和改进规范和设计。模拟、探索和组合是基于模型的分析技术。它们可用于安全性分析或活性分析。

**model-based testing.** 使用模型程序生成测试用例或充当神谕。基于模型的测试包括离线测试和即时测试。

**multiplexing.** 生成由并发系统中的多个代理生成的单个事件序列的技术。多路复用必须考虑部分顺序。

**multiplicity.** 元素在集合中出现的次数，特别是多重集。

**multiset.** 多重集。多重集。

**namespace.** 在 C# 中，应用于一组类型声明的名称。命名空间标识该组，并加在组内的简单名称前面以形成完全限定名。

**next state.** 转换后的状态。也称为目标状态或结束状态。

**node.** 图中由链接连接的元素之一。在有限状态机中，节点表示状态。

**nondeterminism.** 不可预测性。当存在多个替代方案且无法预测将采取哪个替代方案时，就会发生非确定性。

**object-oriented modeling.** 使用实例变量作为状态变量。

**observer.** 在模型程序中，一个探针。在异步步进器中，将可观察操作放入观察队列的回调函数。

**observable action.** 测试框架无法调用的操作；它只能被等待和观察。具有可观察操作的系统是响应式系统。与 可控操作 相对。

**observation queue.** 由异步步进器管理的测试运行期间观察到的可观察操作队列。

**offline testing.** 在运行测试之前生成测试套件的测试。与 即时测试 相对。

**on-the-fly testing.** 在测试运行期间生成每个测试用例的测试。与 离线测试 相对。

**online testing.** 即时测试。





**oracle.** 预言机。为 *测试用例* 提供正确结果的权威，用于判断测试 *通过* 或失败。一个 *模型程序* 可以充当预言机。

**pair.** 对。包含两个按顺序排列的元素的数据记录。一组对表示二元关系。NModel 库中的对数据类型是 *值类型*。

**parameter generation.** 参数生成。在 *探索* 期间指定 *域* 并从这些域中选择参数值。参数生成是 *场景控制* 的一个方面。

**partial order.** 部分序。一种关系，其中某些但不是所有元素对按顺序出现。部分序出现在 *并发系统* 中，在这些系统中并不总是能知道一个程序中的事件是在另一个程序中的事件之前还是之后发生。在 *多路复用* 中必须考虑部分序。

**partially explored.** 部分探索。存在 *启用* 的未探索动作的状态。

**pass.** 通过。对于测试用例，指不失败。

**passive state.** 被动状态。所有 *启用动作* 都可观察的状态。

**passive testing.** 被动测试。一种 *即时测试* 的特殊情况，其中所有动作都可观察。例如，可使用被动测试来检查日志文件的 *符合性*。

**path coverage.** 路径覆盖。衡量已执行的执行路径数量的指标。可能的路径数量通常是“无限”的，因此完全路径覆盖很少可行。与 *转换覆盖* 相对。

**placeholder.** 占位符。在 *组合* 匹配动作期间匹配任何值的动作参数。

**postman tour.** 邮差巡回。一种用于 *离线测试* 的算法，通过遍历从 *FSM* 生成 *测试套件*。邮差巡回生成的测试套件具有最小的 *转换覆盖*。也称为中国邮差巡回。

**precondition.** 前置条件。启用条件。

**predicate.** 谓词。没有 *副作用* 的布尔表达式或方法。

**preliminary analysis.** 初步分析。为编写 *模型程序* 做准备，包括选择要包含的 *特征*、选择 *抽象* 级别、识别 *状态* 和 *动作*，以及编写一些示例 *轨迹*。

**probe.** 探测。检查 *状态* 的动作，通常用于测试目的。探测不会更改状态；生成的转换是 *自环*。

**product.** 产品。由两个或多个模型程序 *组合* 得到的 *模型程序*。

**progress.** 进展。更接近目标，例如 *接受状态*。不取得进展的程序会发生 *活性失败*。

**protocol.** 协议。关于两个或多个代理如何协同工作的协议。协议由形成消息的规则和约束消息顺序的规则定义。在建模协议时，消息是动作。

**pruning.** 剪枝。通过系统地排除某些转换来限制探索。剪枝技术示例包括状态过滤器、加强启用条件、状态分组和停止规则。剪枝是有限化的一种方式。与 *采样* 相对。

**pure.** 纯净。没有副作用的语句或表达式。启用条件或任何其他谓词必须是纯净的。

**random.** 随机。一种简单策略，随机选择要执行的下一个启用动作。

**reachable.** 可达。对于状态，指被某个可能的运行访问的状态。可达状态可能在探索期间被访问。对于对象，指出现在全局状态变量中，或出现在可达对象的实例字段中的对象。字段映射的键包含此类的所有可达实例。

**reactive system.** 响应式系统。响应其环境的系统。在响应式系统中，某些动作是可观察的。与封闭系统相对。

**reference equality.** 引用相等。当两个变量占据内存中的同一位置时，它们相等。在 C# 中，这是对象的默认相等。与结构相等相对。

**restricted model.** 受限模型。通过限制合同模型程序（尤其是限制域）创建的场景模型程序。

**review.** 审查。检查。

**reward.** 奖励。策略试图最大化的数量，通过在每个状态中选择最佳动作。

**run.** 运行。动作序列。运行从初始状态开始，应在接受状态停止；否则，被视为活性失败。

**run-time check.** 运行时检查。执行断言以检查程序或其环境是否按预期行为。

**safety.** 安全性。不会发生不良事情的属性：执行不会到达违反安全性要求的任何不安全状态。或者，不会执行任何不安全场景。与 *活性* 相对。

**safety analysis.** 安全性分析。通过搜索不安全状态或尝试执行场景来检查安全性。

**safety requirement.** 安全性需求。不变式。

**sampling.** 采样。通过选择要探索的理想路径来限制探索，而不是像剪枝那样排除不想要的转换。采样是有限化的一种方式。

**sandbox.** 沙箱。一种测试架，其中通常可观察的动作变为可控，因此通常响应式系统可以作为封闭系统进行测试。

**scenario.** 场景。相关运行的集合（也许只有一个）。场景可以由场景模型程序表示。

**scenario control.** 场景控制。将分析和测试限制在特定感兴趣的运行上。

**self-loop.** 自环。没有状态更改的转换；当前状态和下一个状态相同。之所以这样命名，是因为它在状态转换图中的外观。

**sequence.** 序列。（可能重复的）元素的有序集合。在 NModel 库中，序列是复合值。

**set.** 集合。不同元素的无序集合。在 NModel 库中，集合是复合值。

**scenario FSM.** 场景 FSM。表示为 FSM 的场景模型程序。

**scenario model program.** 场景模型程序。定义场景的模型程序，通常用于场景控制。与合同模型程序相对。

**shared action.** 共享动作。其动作符号出现在两个或多个程序的动作词汇表中的动作。在组合下，模型程序为共享动作同步步骤。

**side effect.** 副作用。计算表达式或执行语句的任何效果，计算值除外。更新变量、分配存储或执行输入或输出是副作用的示例。

**signature.** 签名。方法的名称和参数，或动作的动作符号和参数。

**simple name.** 简单名称。在 C# 中，不包括命名空间的名称。简单名称不必是唯一的。与完全限定名称相对。

**simulation.** 仿真。一种基于模型的分析技术，其中观察模型程序的运行。模型程序的每个运行都是对实现的某些行为的仿真。仿真可以包括运行时检查。有时称为动画。与 *探索* 相比。

**slice.** 切片。特征的集合。

**sliding window.** 滑动窗口。一种使用资源池（“窗口”）的协议，其内容随时间推移而变化（“滑动”）。

**source program.** 源程序。在 C# 中，编译以生成程序集的源代码文件集合（也许只有一个）。

**specification.** 规格说明。对程序、组件或系统应该做什么的描述。规格说明应该是行为的完整描述，描述系统必须做、可能做和不得做的一切。模型程序可以充当规格说明。与设计相对。

**split action.** 分割动作。一对动作，即启动动作和完成动作，与具有返回值和/或 out 或 byref 参数的单个动作方法的调用和返回相关联。与原子动作相对。

**start action.** 启动动作。分割动作中的第一个动作，与动作方法的调用相关联。

**state.** 状态。系统在某一时间点存储的信息。在模型程序中，状态是所有状态变量及其值的集合。

**state filter.** 状态过滤器。必须在转换的下一个状态中满足的谓词，该转换才能包含在探索中。状态过滤器是一种剪枝技术。

**state grouping.** 状态分组。对某个状态属性具有相同值的状态集合。在探索中，剪枝技术可以排除不为属性之一提供新值的状态。在测试中，自适应策略可以选择导致尚未访问过的状态分组的动作。

**state-independent.** 与状态无关。不读取或更新任何状态的方法。它只读取其参数并返回一个值。

**state property.** 状态属性。从状态计算出的值。属性具有相同值的所有状态都属于同一状态分组。也称为抽象函数或分组标签。

**state transition.** 状态转换。转换。

**state transition diagram.** 状态转换图。表示 FSM 的有向图的图片，其中气泡表示状态，箭头表示转换，箭头上的标签表示动作。

**state transition table.** 状态转换表。表示 FSM 的表，每个转换（或具有“不关心”或“不更改”值的转换组）一行。

**state variable.** 状态变量。模型程序中存储状态的变量。在 NModel 框架中，静态变量和实例变量是状态变量，但参数和局部变量不是。

**static analysis.** 静态分析。不执行代码即检查代码的分析。与测试相对。

**static class.** 静态类。在 C# 中，标记有 static 修饰符的类。静态类只能具有静态变量和静态方法。

**step.** 步骤。动作的执行。

**stepper.** 步进器。与 NModel 框架一起使用的测试架，支持同步执行。

**stochastic.** 随机。结合随机和定向方面的算法。某些策略和采样算法是随机的。





**停止规则。** 会导致 *探索* 停止的规则，可能在生成 *真实 FSM* 之前就停止。例如，当探索了特定数量的 *转换* 时，规则可能会停止探索。停止规则是最简单的剪枝策略。

**策略。** 在 *即时测试* 的每个步骤中选择下一步执行哪个 *动作* 的函数。策略可以设计为实现良好的 *覆盖率*。策略可以是随机的、无记忆的或自适应的。

**加强。** 添加约束，通常通过 *合取* 实现。加强 *使能条件* 是一种剪枝技术。与 *减弱* 相对。

**结构覆盖率。** 测量 *模型程序* 部分执行情况的覆盖率，例如方法覆盖率或代码分支覆盖率。与 *行为覆盖率* 相对。

**结构相等。** 当两个变量包含相同值时，它们相等。状态比较需要结构相等。建模库中定义的数据类型使用结构相等。与 *引用相等* 相对。

**系统测试。** 执行整个 *应用程序* 或更大规模的 *集成* 的测试。与 *单元测试* 相对。

**目标状态。** 下一状态。

**时序属性。** 由 *场景* 定义而非 *状态* 集合定义的属性。时序属性可以通过 *组合* 进行检查。

**术语。** NModel 框架中用于表示 *动作*、*转换*、*FSM*、*覆盖点*、*术语标签* 等的数据结构。

**术语标签。** 对象 ID 的 *术语* 表示。

**测试。** （名词）*测试用例*，尤其在 xUnit 中。

**测试用例。** 用于 *测试* 的一次运行。

**测试驱动开发。** 开发者在编写代码之前先编写 *测试用例*。

**测试夹具。** 在 xUnit 框架中，包含 *测试方法* 的类，充当 *测试带具*。

**测试带具。** 使 *测试运行器* 能够执行 *实现* 的代码。NModel 框架的测试带具称为 *步进器*。

**测试方法。** 在 xUnit 框架中，执行 *测试用例* 的方法。

**测试运行。** *测试用例*。

**测试运行器。** 执行 *测试用例* 并报告结果的应用程序。

**测试套件。** 相关 *测试用例* 的集合。

**测试者动作。** *可控动作*。

**测试。** 一种通过执行软件来检查软件的 *保证方法*。本书讨论 *基于模型的测试*。

**超时动作。** 如果观察队列为空，在等待动作后发生的可观察动作。超时动作通常被视为一致性失败。

**跟踪。** 对一次运行的描述。

**转换。** 执行动作的效果。转换由动作、转换前的当前状态和转换后的下一状态唯一标识。

**转换覆盖率。** 一种行为覆盖率度量，用于测量已执行的转换数量。邮差路线实现给定 FSM 的完全转换覆盖率。与路径覆盖率相对。

**遍历。** 通过跟踪 FSM 中的转换路径生成的一次运行。

**三元组。** 按顺序包含三个元素的数据记录。NModel 库中的三元组数据类型是值类型。

**真实 FSM。** 描述模型程序所有运行的 FSM。通过穷举探索从模型程序生成的 FSM。为“无限”模型程序生成真实 FSM 不可行；我们只能生成一个近似值。与 *场景 FSM* 相对。

**并集。** 包含另外两个集合所有元素的集合。或者，对两个集合进行运算并返回其并集的操作。

**单元。** 合理测试的最小软件量。在 C# 中，单元通常是类（或其他类型）。

**单元测试。** 执行构成程序的某些（可能只有一个）单元的测试。与 *系统测试* 相对。

**更新。** 一个赋值，或多个。

**更新规则。** 动作方法。

**不安全状态。** 违反不变式的状态。

**展开。** 从更紧凑的表示生成不那么紧凑但可能更有用的表示。例如，探索模型程序以生成 FSM，或遍历 FSM 以生成测试套件。

**验证。** 证明规范或模型程序表达了预期行为。

**值数组。** NModel 库中的一种数据类型，类似于 C# 数组，但是不可变且使用结构相等。值数组是复合值。

**值类型。** 使用结构相等且不可变的数据类型。NModel 库中的数据类型都是值类型，因为比较状态需要值类型。

**顶点。** （复数 vertices）节点。

**等待动作。** 测试反应式系统时，在没有测试者动作启用且观察队列为空时调用的内部动作。等待动作后可能跟随一个超时动作。

**减弱。** 放宽约束，通常通过析取实现。与 *加强* 相对。

**包装器。** 调用另一个方法但提供不同（通常更短或更简单）参数列表的方法。或者，由包装器方法组成的 API。

## Bibliography

- J.-R. Abrial. *B 语言：为程序赋予含义*. Cambridge University Press, 1996. ASM. 抽象状态机, 2006. URL: http://www.eecs.umich.edu/~gasm/.

- R. Alur, C. Courcoubetis, 和 M. Yannakakis. 面向非确定性和概率机器的区分测试. 在 *STOC '95：第二十七届年度 ACM 计算理论研讨会论文集* 中，第 363–372 页，ACM Press, New York, NY, 1995.

- R. Alur, T. A. Henzinger, O. Kupferman, 和 M. Vardi. 交替细化关系. 在 *第九届并发理论国际会议（CONCUR '98）论文集* 中，*计算机科学讲义* 第 1466 卷，第 163–178 页。Springer, 1998.

- M. Barnett, W. Grieskamp, L. Nachmanson, W. Schulte, N. Tillmann, 和 M. Veanes. 面向使用 AsmL 的基于模型的测试工具环境. 在 A. Petrenko 和 A. Ulrich 编辑，*软件测试形式方法，FATES 2003* 中，*计算机科学讲义* 第 2931 卷，第 264–280 页。Springer, 2003.

- M. Barnett, R. Leino, 和 W. Schulte. Spec# 编程系统：概述. 在 M. Huisman 编辑，*安全、可靠和互操作智能设备的构建与分析：国际研讨会，CASSIS 2004* 中，*计算机科学讲义* 第 3362 卷，第 49–69 页。Springer, 2005.

- B. Beizer. *软件系统测试与质量保证*. Van Nostrand Reinhold, New York, 1984.

- B. Beizer. *软件测试技术*，第 2 版. Van Nostrand Reinhold, New York, 1990.

- B. Beizer. *黑盒测试：软件和系统功能测试技术*. John Wiley & Sons, 1995.

- R. V. Binder. *面向对象系统测试：模型、模式和工具*. Addison-Wesley, 1999.

- A. Blass 和 Y. Gurevich. 背景、预备和 Gandy 机器. 在 EACSL 计算机科学逻辑第 14 届年会论文集中，第 1–17 页。Springer-Verlag, London, 2000.

- A. Blass 和 Y. Gurevich. 普通交互小步算法. I. ACM 计算逻辑事务, 7(2):363–419, 2006 年 4 月.

- A. Blass, Y. Gurevich, L. Nachmanson, 和 M. Veanes. 玩以测试. 在 W. Grieskamp 和 C. Weise 编辑，FATES，计算机科学讲义第 3997 卷，第 32–46 页。Springer, 2005.

- E. Börger 和 R. Stärk. 抽象状态机：高层系统设计与分析方法. Springer, 2003.

- C. Boyapati, S. Khurshid, 和 D. Marinov. Korat：基于 Java 谓词的自动化测试. SIGSOFT 软件工程笔记, 27(4):123–133, 2002.

- E. Brinksma 和 J. Tretmans. 测试转换系统：一份注释参考文献. 在 MOVEP’2K 夏季学校——并行过程建模与验证中，计算机科学讲义第 2067 卷，第 187–193 页。Springer, 2001.

- M. Broy, B. Jonsson, J.-P. Katoen, M. Leucker, 和 A. Pretschner 编辑. 响应系统基于模型的测试，计算机科学讲义第 3472 卷。Springer, 2005.

- C. Campbell, W. Grieskamp, L. Nachmanson, W. Schulte, N. Tillmann, 和 M. Veanes. 使用 Spec Explorer 测试并发面向对象系统（扩展摘要）. 在 FM 2005：形式方法中，计算机科学讲义第 3582 卷，第 542–547 页。Springer, 2005a.

- C. Campbell 和 M. Veanes. 带有多个状态分组的状态探索. 在 D. Beauquier, E. Börger, 和 A. Slissenko 编辑，第 12 届抽象状态机国际研讨会，ASM’05，2005 年 3 月 8–11 日，巴黎 12 大—马恩河谷大学算法、复杂性和逻辑实验室，克雷特伊，法国，第 119–130 页，2005.

- C. Campbell, M. Veanes, J. Huo, 和 A. Petrenko. 部分有序事件的多路复用. 在 F. Khendek 和 R. Dssouli 编辑，第 17 届 IFIP 通信系统测试国际会议，TestCom 2005，计算机科学讲义第 3502 卷，第 97–110 页。Springer, 2005b.

- K. M. Chandy 和 J. Misra. 并行程序设计：基础. Addison-Wesley, 1988.

- E. M. Clarke, E. A. Emerson, 和 A. P. Sistla. 使用时序逻辑规范自动验证有限状态并发系统. ACM 编程语言与系统事务, 8(2):244–263, 1986 年 4 月.

- E. M. Clarke, O. Grumberg, 和 D. Long. 有限状态并发系统验证工具. 在 J. W. De Bakker, W.-P. De Roever, 和 G. Rozenberg 编辑，并发十年：回顾与展望，计算机科学讲义第 803 卷。Springer, 1994.




E. M. 克拉克, O. 格伦伯格, and D. A. 皮勒德. 模型检查. MIT出版社, 1999年.

D. E. 科默. TCP/IP互联互通：原理、协议与架构, 第4版. 普伦蒂斯霍尔, 2000年.

J. 戴维斯 and J. 伍德科克. 使用Z：规范、细化与证明. 普伦蒂斯霍尔, 1996年.

L. 德·阿尔法罗. 开放系统的博弈模型. 在 N. 德肖维茨, 编, 验证：理论与实践. 献给佐哈尔·曼纳64岁生日的论文集, 计算机科学讲义第2772卷, 第269–289页. 施普林格, 2004年.

L. 德·阿尔法罗 and T. A. 恩辛格. 接口自动机. 在 第8次欧洲软件工程会议 / 第9次ACM SIGSOFT软件工程基础国际研讨会论文集, ACM SIGSOFT软件工程笔记第26(5)卷, 第109–120页. ACM出版社, 2001年.

R. 杜安斯, P. 弗拉代, and M. 南德霍尔特. 面向方面的软件开发. 艾迪生-韦斯利, 2004年9月.

T. 埃尔拉德, M. 阿克西特, G. 奇扎勒斯, K. 利伯赫尔, and H. 奥舍. 讨论AOP的方面. ACM通讯, 44(10):33–38, 2001年.

J. 菲拉 and K. 弗里泽. 竞争性马尔可夫决策过程. 施普林格-维尔格, 纽约, 1996年.

J. 菲茨杰拉德 and P. G. 拉森. 建模系统：软件开发的实用工具与技术. 剑桥大学出版社, 1998年.

FSE. 软件工程基础, 2006年. URL: http://research.microsoft.com/fse/.

W. 格里斯坎普, Y. 古列维奇, W. 舒尔特, and M. 维安内斯. 从抽象状态机生成有限状态机. 在 P. G. 弗兰克尔, 编, ACM SIGSOFT 2002软件测试与分析国际研讨会(ISSTA-02)论文集, 软件工程笔记第27卷, 第112–122页. ACM, 2002年.

W. 格里斯坎普, N. 基奇洛夫, and N. 蒂尔曼. 动作机器：编码与组合部分行为的框架. 软件与知识工程国际期刊, 16(5):705–726, 2006年.

W. 格里斯坎普, N. 蒂尔曼, and M. 维安内斯. 在模型驱动开发环境中插装场景. 信息与软件技术, 46(15):1027–1036, 2004年.

Y. 古列维奇. 演化代数1993：利帕里指南. 在 E. 伯格尔, 编, 规范与验证方法, 第9–36页. 牛津大学出版社, 1995年.

Y. 古列维奇, B. 罗斯曼, and W. 舒尔特. AsmL的语义本质. 理论计算机科学, 343(3):370–412, 2005年.

Y. 古列维奇 and N. 蒂尔曼. 部分更新. 理论计算机科学, 336:311–342, 2005年5月.

P. 哈米尔. 单元测试框架. O'Reilly, 2004年.

D. 哈雷尔 and R. 马雷利. *来吧，让我们玩：使用LSC和游戏引擎的基于场景的编程*. 施普林格, 2003年.

A. 哈特曼 and K. 纳金. 用于基于模型测试的AGEDIS工具. 在 G. S. 阿夫鲁宁 and G. 罗瑟梅尔, 编, *ACM/SIGSOFT软件测试与分析国际研讨会, ISSTA 2004论文集*, 第129–132页. ACM, 2004年.

A. 海尔斯伯格, S. 威尔塔穆斯, and P. 戈尔德. *C#编程语言*, 第2版. 艾迪生-韦斯利, 2006年.

C. 赫特尔. *实现CIFS：通用Internet文件系统*. 普伦蒂斯霍尔, 2003年.

G. J. 霍尔兹曼. *Spin模型检查器：入门与参考手册*. 艾迪生-韦斯利, 2004年.

J. E. 霍普克罗夫特 and J. D. 乌尔曼. *自动机理论、语言与计算导论*. 艾迪生-韦斯利, 1979年.

IEEE（电气和电子工程师学会）. *软件工程术语标准词汇表*, 1983年.

R. 伊奥西夫. 并发动态软件模型检查的对称性约简. *STTT*, 6(4):302–319, 2004年.

D. 杰克逊. *软件抽象：逻辑、语言与分析*. MIT出版社, 2006年.

D. 杰克逊 and C. A. 戴蒙. 风格要素：使用反例检测器分析软件设计特性. *IEEE软件工程事务*, 22(7):484–495, 1996年7月.

J. 杰基. *Z的方法：使用形式化方法的实用编程*. 剑桥大学出版社, 1997年.

C. 贾尔 and T. 杰龙. TGV：非确定性反应系统一致性测试用例自动合成的理论、原理与算法. *软件技术转移国际期刊*, 7(4):297–315, 2005年.

C. 卡纳, H. Q. 阮, and J. L. 福克. *计算机软件测试*. John Wiley & Sons, Inc., 1993年.

R. 凯勒. 并行程序的形式化验证. *ACM通讯*, 371–384, 1976年7月.

L. 拉姆波特. 分布式系统中的时间、时钟与事件排序. *ACM通讯*, 21(7):558–565, 1978年.

L. 拉姆波特. *系统规范：面向硬件和软件工程师的TLA+语言与工具*. 艾迪生-韦斯利, 2002年.

K. G. 拉森, M. 米库乔尼斯, B. 尼尔森, and A. 斯考. 使用UPPAAL-TRON测试实时嵌入式软件：一个工业案例研究. 在 *EMSOFT '05：第5次ACM嵌入式软件国际会议论文集*, 第299–306页. ACM出版社, 纽约, 2005年.

D. 李 and M. 扬纳基斯. 有限状态机测试的原理与方法——一项综述. *IEEE论文集*, 84(8):1090–1123, 1996年8月.

S. 利普舒茨. *集合论及相关主题，沙姆大纲系列*. 麦格罗希尔, 1998年.

N. 林奇 and M. 塔特尔. 分布式算法的层次正确性证明. 在 *第六届年度ACM分布式计算原理研讨会论文集*, 第137–151页. ACM出版社, 纽约, 1987年.

B. D. 麦凯. 实用图同构. *Congressus Numerantium*, 30:45–87, 1981年.

A. 米勒, A. 唐纳德森, and M. 卡尔德. 时序逻辑模型检查中的对称性. *ACM计算机调查*, 38(3):8, 2006年.

J. S. 米勒 and S. 拉格斯代尔. *公共语言基础设施注释标准*. 艾迪生-韦斯利, 2004年.

M. 姆苏瓦西 and D. L. 迪尔. 增量堆规范化算法. 在 P. 戈德弗罗伊, 编, *SPIN*, *计算机科学讲义*第3639卷, 第28–42页. 施普林格, 2005年.

G. J. 迈尔斯. *软件测试的艺术*. John Wiley & Sons, 纽约, 1979年.

G. J. 迈尔斯, T. 巴杰特, T. M. 托马斯, and C. 桑德勒. *软件测试的艺术*, 第2版. John Wiley & Sons, 纽约, 2004年.

L. 纳赫马森, M. 维安内斯, W. 舒尔特, N. 蒂尔曼, and W. 格里斯坎普. 非确定性系统测试的最优策略. 在 *ISSTA '04*, 第55–64页, 2004年.

D. 皮勒德. *软件可靠性方法*. 施普林格, 2001年.

R. M. 波斯顿. *基于规范的软件测试自动化*. IEEE计算机学会出版社, 1996年.

M. L. 普特曼. *马尔可夫决策过程：离散随机动态规划*. Wiley-Interscience, 纽约, 1994年.

J. B. 雷恩斯伯格. *JUnit食谱*. Manning出版公司, 2005年.

S. 莱夫-马甘耶茨 and M.D. 瑞安, 编. *电信与软件系统中的特性交互 VIII*. IOS出版社, 2005年6月.

M. 罗比, B. 德怀尔, and J. 哈特克利夫. 使用Bogor框架的领域特定模型检查. 在 *ASE '06：第21次IEEE自动化软件工程国际会议(ASE'06)论文集*, 第369–370页. IEEE计算机学会, 华盛顿特区, 2006年.

Spec Explorer 2006. URL: http://research.microsoft.com/specexplorer, 2005年1月发布，2006年9月更新版.

M. 斯皮维. *Z符号：参考手册*, 第2版, 普伦蒂斯霍尔, 1992年.

W. R. 史蒂文斯. *Unix网络编程*. 艾迪生-韦斯利, 1990年.

D. 斯图茨, T. 纽阿德, and G. 希林. *共享源代码CLI要点*. O'Reilly, 2003年3月.

H. 森布利. 有向中国邮递员问题. *软件实践与经验*, 33(11):1081–1096, 2003年.

J. 特雷特曼斯. 并发系统测试：一种形式化方法. 在 J. C. M. 巴滕 and S. 考, 编, CONCUR ’99, Lecture Notes in Computer Science第1664卷, 第46–65页. 施普林格, 1999年.

J. 特雷特曼斯 and A. 贝林凡特. 使用形式化方法的自动化测试. 在 Euro STAR ’99：第7次欧洲软件测试、分析与评审国际会议, 巴塞罗那, 西班牙, 1999年11月8–12日. EuroStar会议, 戈尔韦, 爱尔兰.

J. 特雷特曼斯 and E. 布林克斯马. TorX：自动化基于模型的测试. 在 第1次欧洲模型驱动软件工程会议, 纽伦堡, 德国, 第31–43页, 2003年12月.

J. R. 乌尔曼. 子图同构算法. ACM期刊, 23(1):31–42, 1976年.

M. 乌廷 and B. 莱加尔. 实用基于模型的测试：一种工具方法. Morgan Kaufmann, 2006年.

M. 范·德·拜尔, A. 伦辛克, and J. 特雷特曼斯. 使用ioco的组合测试. 在 A. 彼得连科 and A. 乌尔里希, 编, 软件测试形式化方法：第三次国际研讨会, FATES 2003, Lecture Notes in Computer Science第2931卷, 第86–100页. 施普林格, 2004年.

M. 维安内斯, C. 坎贝尔, W. 格里斯坎普, L. 纳赫马森, W. 舒尔特, and N. 蒂尔曼. 使用Spec Explorer进行面向对象反应系统的基于模型的测试. 在 R. 赫伦斯, J. P. 博温, and M. 哈曼, 编, 形式化方法与测试, 施普林格, 即将出版.

M. 维安内斯, C. 坎贝尔, and W. 舒尔特. 模型程序的组合. 在 J. 德里克 and J. 维恩, 编, 第27次面向网络和分布式系统的形式化方法国际会议, FORTE ’07, 爱沙尼亚塔林, 2007年6月, Lecture Notes in Computer Science第4574卷. 施普林格, 2007a.

M. 维安内斯, J. 埃尔尼茨, and C. 坎贝尔. 带抽象数据结构的模型程序中的状态同构. 在 J. 德里克 and J. 维恩, 编, 第27次面向网络和分布式系统的形式化方法国际会议, FORTE ’07, 爱沙尼亚塔林, 2007年6月, Lecture Notes in Computer Science第4574卷. 施普林格, 2007b.

M. 维安内斯, C. 坎贝尔, W. 舒尔特, and N. 蒂尔曼. 使用模型程序的在线测试. 在 ESEC/FSE-13：第10次欧洲软件工程会议与第13次ACM SIGSOFT软件工程基础国际研讨会联合举办论文集, 第273–282页. ACM出版社, 纽约, 2005年.

M. 维安内斯, P. 罗伊, and C. 坎贝尔. 使用强化学习的在线测试. 在 K. 哈弗伦德, M. 努涅斯, G. 罗苏, and B. 沃尔夫, 编, FATES/RV, Lecture Notes in Computer Science第4262卷, 第240–253页. 施普林格, 2006年.




J. Woodcock 和 M. Loomes. 《软件工程数学》. Addison-Wesley, 1989.

T. Xie, D. Marinov, W. Schulte, 和 D. Notkin. Symstra: 使用符号执行生成面向对象单元测试的框架. 在 N. Halbwachs 和 L. D. Zuck (编), TACAS, Lecture Notes in Computer Science 第 3440 卷, 第 365–381 页. Springer, 2005 年 4 月.

M. Yannakakis. 测试、优化和博弈. 在 LICS'04: 第 19 届 IEEE 计算机科学逻辑年会论文集 (LICS'04), 第 78–88 页. IEEE 计算机学会, 华盛顿特区, 2004.

## 索引

- 先验测试. 参见 离线测试
- 抽象, 256–257. 另见 属性, NModel
- 抽象状态机 (ASM), 53, 150, 275
- 抽象值, 247, 256–257, 315. 另见 对象 ID
- 抽象, 5, 62, 211, 315
  - 行为的, 62–63, 317
  - 数据的, 62, 64, 74–75, 318
  - 环境的, 62, 70, 320
  - 抽象层次, 5, 59, 62–63, 75, 323
- 抽象函数. 参见 状态属性
- 接受状态, 6, 50, 58, 95, 108–110, 198, 228, 315
- 接受状态条件, 108–110, 289–290, 315
- AcceptingStateCondition, 108, 289–290. 另见 属性, NModel
- 访问修饰符
  - private, 67, 70, 99
  - public, 26, 67, 70, 73, 99, 281, 283
- 动作, 4, 58, 63, 73, 83, 141–142, 170, 216–217, 226–228, 232, 235, 252, 284–287, 316
  - 原子的, 142, 317
  - 清理的, 217, 317
  - 可控的, 8, 33, 142, 216, 318
  - 完成的, 141, 216, 320
  - 内部的, 216, 322
  - 可观测的, 8, 33, 142, 216, 259–261, 268, 324
  - 共享的, 123, 241, 327
  - 拆分的, 142, 286, 328
  - 启动的, 141, 328
  - 测试动作. 参见 可控动作
  - 超时的, 268–270, 330
  - 非共享的, 123–124, 241
  - 等待的, 268–270, 331
- Action, 68, 284–287. 另见 属性, NModel
- 动作方法, 68, 316
- 动作符号, 63, 142, 316
- 动作词汇, 63, 142, 170, 202, 242, 252, 316
- 活动状态, 262, 316
- 自适应策略, 270–271, 316
- Agedis, 276. 另见 测试工具
- 算法
  - 探索, 103–106
  - 猛犸象巡回, 137, 148, 151, 325
  - 测试执行, 214–217, 268–270
- Alloy, 150, 219. 另见 建模语言
- 交替细化, 277
- 分析
  - 活性, 6, 50–51, 94, 108–113, 323
  - 基于模型的, 5–7, 10, 47–52, 106–113, 131–136, 228–230, 232–240, 308–310, 324
  - 初步的, 5, 61–62, 72–75, 82–85, 325
  - 安全性, 6, 48–49, 94, 106–108, 326
  - 静态的, 3, 47, 328
- 动画. 参见 模拟
- API. 参见 应用程序编程接口
- 应用程序, 15, 20–23, 316. 另见 程序集
- 应用程序编程接口 (API), 15, 316
- 近似, 7, 316
- 弧. 参见 链接
- 目数, 124, 241, 316
- ASM. 参见 抽象状态机
- AsmL, 150, 219, 276. 另见 建模语言
- AsmL-T, 150, 219, 276. 另见 测试工具
- 面向切面编程, 275
- 程序集, 18, 23–25, 99–100, 121, 157, 197, 283, 316. 另见 应用程序, .csc, 组件, 全局程序集缓存 (GAC), 库, .NET framework, 源程序
- 断言, 24–26, 316
- 赋值, 58, 68, 316. 参见 更新
- 保证方法, 3, 317
- 异步步进器, 264–265, 274, 317
- 原子的, 58, 317
- 原子动作, 142, 317
- 属性, 24–26, 317
- 属性, NModel
  - Abstract, 256–257
  - AcceptingStateCondition, 108, 289–290. 另见 属性, NModel
  - Action, 68, 284–287. 另见 属性, NModel
  - Domain, 75, 288–289
  - Feature, 118, 282–283
  - Requirement, 228, 291–292
  - StateFilter, 187, 290–291
  - StateInvariant, 106, 290
  - StateProperty, 189, 291
- 属性, NUnit
  - Category, 25
  - Test, 24
  - TestFixture, 24
- B, 150, 219. 另见 建模语言
- 包, 167–169, 302–304, 317. 另见 数据类型
  - 用于覆盖点, 204–208
- 包 (案例研究), 194–217, 262–263
- 行为, 58, 317
- 行为抽象, 62–63, 317
- 行为覆盖, 97, 204, 317
- 二元关系, 169, 317
- Bogor, 276. 另见 模型检查
- 错误, 29, 317
- C#, 4, 8, 17, 23, 34, 54. 另见 .csc, .NET framework
  - 委托, 204, 214, 264
  - 枚举器, 156–157
  - 事件, 34, 39, 264
  - 完全限定名, 20, 321
  - 索引器, 145, 199, 322
  - 命名空间, 20, 67, 247, 324
  - 重载, 69
  - 部分类, 171
  - 简单名, 20, 327
  - 静态类, 75, 328
  - 字符串, 156–159
- C# 编译器. 参见 csc
- 回调, 264
- Category, 25. 另见 属性, NUnit
- 案例研究
  - 包, 194–217, 262–263
  - 客户端/服务器 (温度监视器), 13–31, 33, 72–82, 115–121, 127–131, 134–136, 138–147, 192–193
  - 工资单, 247–257
  - 响应式系统 (进程控制器), 32–52, 82–92, 106–113, 134–136
  - 版本控制系统, 169–182
  - 示例协议 (客户端/服务器), 224–244, 260–261, 264–268
  - 用户界面 (新闻阅读器), 59–72, 95–103, 132–133
- 中国邮差巡回
- 循环引用, 248. 另见 对象图
- 清理动作, 217, 317
- CLI. 参见 公共语言基础结构
- 客户端/服务器 (温度监视器案例研究), 13–31, 33, 72–82, 115–121, 127–131, 134–136, 138–147, 192–193. 另见 示例协议
- 封闭系统, 8, 33, 137, 317
- 公共语言基础结构 (CLI), 54. 另见 .NET framework
- 编译器. 参见 csc
- 完备的, 47
- 组件, 4, 18, 317. 另见 程序集
- 组件测试, 9–10
- 组成, 4, 103, 115, 121–129, 131–136, 188, 223–246, 253–254, 275–276, 317
- 复合值, 158–159, 172, 292–293, 318. 另见 数据类型
- 集合类型, 157–169, 292–305. 另见 数据类型
- 并发系统, 4, 272, 318
- 符合, 260, 318
- 符合关系, 260–261, 318
- 符合性测试器 (工具). 参见 cct
- 合取, 198, 228, 318
- 契约模型程序, 58, 117, 184, 318
- 控制状态, 64, 74, 80–81, 84–85, 318
- 控制结构, 23, 47, 62, 67, 69, 75, 83, 318
- 可控动作, 8, 33, 142, 216, 318
- 覆盖, 318
- 覆盖率, 193, 203–209, 318
- 覆盖点, 191, 204–209, 318
- CppUnit, 23. 另见 测试工具
- 横切, 244. 另见 切面设计
- csc (C# 编译器), 17–18, 23. 另见 程序集. C#, .NET framework
- cct (符合性测试器工具), 7–8, 137, 146–148, 192–193, 201, 208–210, 212–217, 267–270, 312–314
- 当前状态, 95, 318
- 循环, 96, 318
- 循环的, 182
- 数据抽象, 62, 64, 74–75, 318
- 数据状态, 64, 74, 85, 92, 318
- 数据类型, 157–169, 248–257, 292–307
  - 包, 167–169, 302–304, 317
  - 复合值, 158–159, 172, 292–293, 318
  - 枚举器, 156–157
  - 标记实例, 248–253, 257, 305–306
  - 映射, 162–164, 172–173, 247–248, 296–298, 323
  - 对, 169, 304–305, 325
  - 序列, 164–166, 172, 298–301, 327
  - 集合, 159–162, 173, 293–296, 327
  - 字符串, 156–159
  - 三元组, 169, 305, 330
  - 值数组, 166, 301–302, 330
- 死状态, 6, 50, 94, 108–111, 138, 318
- 死锁, 6, 50, 94, 112–113, 318
- 递减动作权重, 217–218, 319
- 德摩根定律, 107, 319
- 默认, 29–31, 46–47, 319
- 委托, 204, 214, 264. 另见 C#
- 依赖特性, 230, 319
- 派生状态, 173, 319
- 设计, 3, 4, 8–10, 46–47, 319. 另见 横切
- 确定性的, 47, 271, 319
- 差集, 162, 319
- 有向图, 96, 319
- 禁用的, 97, 173, 319
- 析取, 319
- 调度器, 34
- 分布式系统, 4, 58, 72, 272, 277, 319
- 域, 75, 81–82, 106, 120–121, 183–186, 230, 252, 288–289, 319
- 领域模型, 258–289. 另见 属性, NModel
- 动态函数, 162, 319
- 边. 参见 链接
- 效率, 5
- 嵌入式计算机, 14, 32, 277
- 启用的, 40, 46–48, 63–64, 68–69, 81, 83–85, 96–97, 101–104, 107–113, 118–120, 123–126, 192, 199, 201–202, 207, 216–218, 228, 261–262, 268–271, 319
- 使能条件, 62–63, 68–70, 187–188, 229, 287–288, 320. 另见 增强
- 结束状态. 参见 下一状态
- 工程, 9–10
- 枚举器, 156–157. 另见 C#, 数据类型
- 环境抽象, 62, 70, 320
- 事件, 8, 34–43, 46–48, 83–85, 259, 264, 272–274
  - C#, 34, 39, 264
- 事件驱动系统. 参见 响应式系统
- 可穷尽的, 52, 57, 100, 320
- 可探索的, 121, 183–186, 230, 267, 320
- 探索, 6, 94–114, 150, 183–190, 228–230, 232–234, 235, 238, 245, 320
  - 算法, 103–106
  - 穷尽的, 52, 100
  - 交互式的, 101–102, 105, 107, 111, 132, 263
  - 部分的, 263
- 工厂方法, 99–100, 103, 118, 127–128, 142, 185, 210, 212, 249, 267, 281–282, 320
- 失败, 24–25, 320
- 故障, 28–29, 44–46, 320
- 故障. 参见 缺陷
- 特性, 4, 61–62, 73, 83, 115, 117–121, 196, 223, 244, 282–283, 320
- Feature, 118, 282–283. 另见 属性, NModel
- 面向特性建模, 223–246, 320
- 字段映射, 247–249, 320
- 终结, 245
- 完成动作, 141, 216, 320
- 有限自动机, 123, 150, 276
- 有限状态机 (FSM), 6, 47–52, 94–114, 127–135, 150, 156–157, 320
- 有限分支的, 156, 320
- 有限化, 7, 57, 321
- 形式的, 6, 321
- 窗体, 34. 另见 .NET framework
- 边界, 104–105, 111, 321
- 软件工程基础小组 (FSE), 53
- 函数的. 参见 与状态无关
- FSE. 参见 软件工程基础小组
- FSM. 参见 有限状态机
- FSM 模型程序, 128, 321
- FSM 文本文件, 128, 321
- 完全限定名, 20, 321. 另见 C#, 命名空间
- GAC. 参见 全局程序集缓存
- 游戏 (用于测试), 277
- 通用故障, 44, 321
- 全局程序集缓存 (GAC), 23, 321. 另见 程序集. .NET framework
- 图, 96, 321
- 组标签. 参见 状态属性
- 分组. 参见 状态控制
- 守卫, 40, 93, 321. 另见 使能条件
- 守护更新规则, 93, 321
- 守护更新程序, 93, 321
- 处理程序, 34
- 辅助方法, 68, 321
- 隐藏状态, 148, 191, 271, 321
- 不可变的, 158–160, 162, 164, 167, 169, 248, 321
- 实现, 4, 57, 137, 142, 321
- 待测实现 (IUT), 7–8, 23–26, 191, 198, 211, 214–219, 259–262, 264, 271–273, 277, 322
- 索引器, 145, 199, 322. 另见 C#
- "无限", 7, 57, 64, 74, 99, 155–157, 322
- 无限分支的, 156, 322
- 形式的, 3, 322
- 初始状态, 58, 95, 322
- 检查, 3, 47, 322
- 交互式探索, 101–102, 105, 107, 111, 132, 263
- 接口自动机, 277
- 有趣状态, 218, 322
- 交错, 116, 123, 129
- 内部动作, 216, 322
- 交集, 123, 150, 242, 322
- 语言, 53, 123, 150
  - 运行, 轨迹, 123, 238, 242, 322
  - 集合, 包, 159, 162, 167, 322
- 不变式, 106–107, 228, 290, 322. 另见 安全性需求
- 调用, 95, 96, 103, 199, 322





### ICO 理论, 277

### 同构状态, 256–257, 276–277, 322

### IUT. 参见 待测实现

### Java, 276

### JUnit, 23. 另参见 测试工具

### Korat, 276. 另参见 测试工具

### 标记实例, 248–253, 257, 305–306. 另参见 数据类型, 对象

### 标记迁移系统 (LTS), 275, 277

### 惰性, 105, 267, 323

### 学习, 271, 323

### 抽象级别, 5, 59, 62–63, 75, 323

### 集成级别, 8, 323

### 库. 参见 程序集

### .NET, 15–20, 23–25, 323

### NModel, 4, 57, 67, 103–104, 157–169, 281–307

### 库模型程序, 99, 118, 127–128, 157, 323

### 链接, 96, 323

### 活锁, 7, 50, 94, 111–112, 323

### 活性, 108, 323. 另参见 安全性

### 活性分析, 6, 50–51, 94, 108–113, 323

### 活性需求, 34, 108

### 同步执行, 7, 323

### 循环扩展, 124–125, 241, 323

### LTS. 参见 标记迁移系统

### 映射, 162–164, 172–173, 247–248, 296–298, 323. 另参见 数据类型

### 匹配
- 动作, 125–126, 284–287, 323
- 迹, 242

### 无记忆策略, 202, 323

### 微软研究院, 53

### 模型 (工程), 9–10

### 模型检测, 6, 150, 219, 276–277, 324
- Bogor, 276
- Uppaal-Tron, 277

### 模型程序, 4–5, 8–11, 57–93, 281–282, 324

### 模型程序查看器 (工具). 参见 mpgv

### 基于模型的分析, 5–7, 10, 47–52, 106–113, 131–136, 228–230, 232–240, 308–310, 324

### 基于模型的测试, 7–8, 10, 137–149, 191–218, 259–274, 311–314, 324

### 建模语言, 150, 209, 276. 另参见 NModel
- Alloy, 150, 219
- AsmL, 150, 219, 276
- B, 150, 219
- Promela, 150, 219
- Spec#, 150, 219, 276
- TLA, 150, 219
- Unity, 159, 219
- VDM, 150, 219
- Z, 150, 219

### mpgv (模型程序查看器工具), 6, 47–52, 94, 99–114, 127–129, 308–310

### 多路复用, 272–274, 277, 324

### 多重度, 167, 324

### 多重集. 参见 包

### 命名空间, 20, 67, 247, 324. 另参见 C#, 完全限定名, 简单名

### .NET 框架, 4, 15–23, 34–40, 54. 另参见 程序集, C#, CLI, csc
- 数据类型, 157–166
- 窗体, 34
- 全局程序集缓存 (GAC), 23, 321
- 计时器, 34, 39, 83

### 新闻阅读器 (案例研究). 参见 用户界面

### 下一状态, 95, 324

### NModel 框架, 4, 67, 281–314. 另参见 ctl, mpgv, ctsg
- 属性, 282–292
- 命令, 308–314
- 数据类型, 157–169, 248–257, 292–307
- 库, 4, 281–307
- 程序结构, 67, 281–282

### 节点, 95, 324

### 非确定性, 8, 28, 33, 62, 69–70, 261–263, 324

### NUnit, 23–25. 另参见 测试工具, 单元测试

### 对象, 99, 142, 157, 247. 另参见 标记实例

### 对象索引, 182, 248. 另参见 可达对象 ID, 247, 253. 另参见 抽象值

### 面向对象建模, 247–258, 276–277, 324

### 观察者模型程序, 211, 324. 另参见 探针

### 异步步进器, 264, 324

### 可观察动作, 8, 33, 142, 216, 259–261, 268, 324

### 观察队列, 268–270, 324

### 脱机测试, 7, 137–149, 191, 324

### 脱机测试生成器 (工具). 参见 otg

### 即时测试, 7, 137, 191–218, 259–274, 277, 324

### 在线测试. 参见 即时测试

### 操作概况, 218

### 判定机, 4, 7, 26, 54, 145, 238, 325

### otg (脱机测试生成器工具), 7, 137–141, 148, 311

### 重载, 69. 另参见 C#

### 对, 169, 304–305, 325. 另参见 数据类型

### 对状态, 125–126

### 参数生成, 105–106, 120–121, 183–186, 229, 245–246, 325

### 部分类, 171. 另参见 C#

### 部分探索, 263. 另参见 交互式探索

### 部分序, 272, 325

### 部分探索状态, 271, 325

### 通过, 4, 7, 24–26, 325

### 被动状态, 262, 325

### 被动测试, 272, 325

### 路径覆盖, 148, 325

### 工资单 (案例研究), 247–257

### 占位符, 124, 241, 286, 325

### 邮差路线, 137, 148, 151, 325. 另参见 算法, 遍历

### 前置条件. 参见 使能条件

### 谓词, 228, 325

### 初步分析, 5, 61–64, 72–75, 82–85, 325

### 私有访问, 67, 70, 99

### 公有访问, 26, 67, 70, 73, 99, 281, 283

### Promela, 150, 219. 另参见 建模语言

### 探针, 211–212, 325

### 进程. 参见 软件过程

### 进程控制器 (案例研究). 参见 响应式系统

### 项目. 参见 软件过程

### 投影, 126–127, 132–136

### 产品, 121, 325

### 程序结构, 67, 281–282

### 进展, 7, 32, 47, 325

### 协议, 14–16, 223–226, 326

### 属性检测, 246. 另参见 时序属性

### 剪枝, 7, 186–190, 218, 326

### 纯, 69, 326

### 目的, 61, 72–73, 82

### 随机策略, 191–193, 202–203, 326

### 可达对象, 249, 252, 290, 326. 另参见 对象图

### 状态, 4, 26, 58, 136, 171, 228, 249, 326, 328. 另参见 状态变量
- 接受, 6, 50, 58, 95, 108–110, 198, 228, 315
- 活动, 262, 316
- 控制, 64, 74, 80–81, 84–85, 318
- 当前, 95, 318
- 数据, 64, 74, 85, 92, 318
- 死, 6, 50, 94, 108–111, 138, 318
- 派生, 173, 319
- 结束. 参见 下一状态
- 隐藏, 148, 191, 271, 321
- 初始, 58, 95, 322
- 同构, 256–257, 276–277, 322
- 下一, 95, 324
- 对, 125–126
- 部分探索, 271, 325
- 被动, 262, 325
- 可达, 136, 228, 249, 326
- 目标. 参见 下一状态
- 不安全, 6, 48–49, 94, 106–108, 228–229, 330

### 响应式系统, 4, 8, 32, 137, 259–274, 277, 326

### 响应式系统 (进程控制器案例研究), 32–52, 82–92, 106–113, 134–136, 326

### 引用 (程序集), 23

### 引用相等, 158, 326

### 细化, 246, 277

### 正则语言, 123, 150

### 需求, 61, 228–229, 267, 291–292

### 需求, 228, 291–292. 另参见 属性: NModel

### 受限模型, 197, 326

### 评审. 参见 检查

### 版本控制系统 (案例研究), 169–182

### 评审, 206–209, 217, 218, 326

### 运行, 7, 58, 96–97, 326. 另参见 迹

### 运行时检查, 70, 326

### 安全性, 106, 326. 另参见 活性

### 安全性分析, 6, 48–49, 94, 106–108, 326

### 安全性条件. 参见 安全性需求

### 安全性需求, 34, 106–107, 246, 326. 另参见 不变式

### 示例协议. 参见 案例研究

### 示例服务器 (客户端/服务器案例研究), 224–244, 260–261, 264–268

### 采样, 7, 190, 217, 326

### 沙箱, 8, 28, 41, 327

### 场景, 6–9, 25–27, 59, 96–97, 115, 212, 327

### 场景控制, 115–123, 127–132, 138, 188, 244–245, 271, 276, 282, 327

### 场景有限状态机, 97, 133–134, 253, 254, 257, 327

### 场景模型程序, 59, 127–129, 132–134, 327–328

### 自环, 124, 241, 327

### 序列, 164–166, 172, 298–301, 327. 另参见 数据类型

### 集合, 159–162, 173, 293–296, 327. 另参见 数据类型

### 共享动作, 123, 241, 327

### 副作用, 69, 327

### 签名, 286, 287, 327

### 仿真, 6, 44–46, 70–72, 327

### 模拟器, 34, 38–41

### 简单名, 20, 327. 另参见 C#, 命名空间

### 切片, 59, 62, 327

### 滑动窗口, 224–226, 327. 另参见 协议

### 套接字, 15–16, 54, 75

### 软件过程, 8–11

### 源程序, 18, 327. 另参见 程序集, csc

### Spec#, 150, 219, 276. 另参见 建模语言

### Spec# Explorer, 150, 219–220, 276. 另参见 测试工具

### 规范, 3, 4–8, 10–58, 327

### 分割动作, 142, 286, 328

### 启动动作, 141, 328

### 启动, 245

### 状态过滤器, 186–187, 290–291, 328

### 状态分组器, 189–190, 328

### 与状态无关, 26, 328

### 状态属性, 189–190, 291, 328

### 状态空间, 64, 191

### 状态迁移, 95, 328

### 状态迁移图, 6, 95, 328

### 状态迁移表, 95, 328

### 状态变量, 58, 64, 67–68, 74–75, 84–85, 171–173, 226, 323, 235, 244, 283–284, 328. 另参见 状态

### StateFilter, 187, 290–291. 另参见 属性, NModel

### StateInvariant, 106, 290. 另参见 属性, NModel

### StateProperty, 189, 291. 另参见 属性, NModel

### 静态分析, 3, 47, 328

### 静态类, 75, 328. 另参见 C#

### 步骤, 53, 58, 328. 另参见 动作

### 步进器, 142–146, 192, 198–200, 211–212, 328. 另参见 测试架构

### 随机的, 190, 328

### 停止规则, 105, 329

### 策略, 8, 191, 199–209, 217–218, 329
- 自适应, 270–271, 316
- 无记忆, 202, 323
- 随机, 191–193, 202–203, 326

### 加强, 187–188, 229, 239. 另参见 使能条件

### 字符串, 156–159. 另参见 C#, 数据类型

### 结构覆盖, 204, 329

### 结构相等, 157, 248, 329

### Symstra, 276. 另参见 测试工具

### 系统测试, 9–10, 23, 329

### TCP/IP (互联网协议), 13, 15

### 目标状态. 参见 下一状态

### 温度校准 (案例研究). 参见 响应式系统

### 温度监视器 (案例研究). 参见 客户端/服务器

### 时序逻辑, 150, 277

### 时序属性, 4, 6, 113, 115, 132, 150, 246, 329

### 项, 141, 144–145, 211–212, 306–307, 329

### 项标签, 249, 253–254, 329

### 测试 (NUnit), 23–25, 329

### Test24, 24. 另参见 属性, NUnit

### 测试用例, 137, 329

### 测试驱动开发, 9, 329

### 测试执行, 214–217, 268–270. 另参见 算法

### 测试夹具, 24, 329

### 测试架构, 8, 142, 211, 254–256, 329. 另参见 步进器

### 测试方法, 24, 329

### 测试运行, 217, 329

### 测试运行器, 23, 329

### 测试套件, 137, 329

### TestFixture, 24. 另参见 属性, NUnit

### 测试人员动作. 参见 可控动作

### 测试, 3, 23, 329
- 事先. 参见 脱机测试
- 组件, 9–10
- 基于模型的, 7–8, 10, 137–149, 191–218, 259–274, 311–314, 324
- 脱机, 7, 137–149, 191, 324
- 即时, 7, 137, 191–218, 259–274, 277, 324
- 在线. 参见 即时测试
- 被动, 272, 325
- 系统, 9–10, 23, 329
- 单元, 9–10, 23–30, 40–44, 70–72, 330

### 测试工具. 参见 ct, otg
- Agedis, 276
- AsmL-T, 150, 219, 276
- CppUnit, 23
- JUnit, 23
- Korat, 276
- NUnit, 23–25
- Spec Explorer, 150, 219–220, 276
- TorX, 277
- TGV, 277
- Uppaal-Tron, 277
- xUnit, 23, 54

### TGV, 277. 另参见 测试工具

### 超时动作, 268–270, 330

### 计时器, 33–41, 83–85, 92. 另参见 .NET 框架

### TLA, 150, 219. 另参见 建模语言

### 顶层, 68

### TorX, 277. 另参见 测试工具

### 迹, 58, 63, 73–74, 83–84, 141, 147, 170–171, 238–244, 261, 330. 另参见 运行

### 迁移, 6, 330

### 迁移覆盖, 148, 330

### 遍历, 7, 96–97, 330. 另参见 邮差路线

### 三元组, 169, 305, 330. 另参见 数据类型

### 真有限状态机, 7, 97, 115–116, 330

### 类型. 参见 数据类型

### 并集, 159, 162, 330

### 单元, 4, 8, 23, 330

### 单元测试, 9–10, 23–30, 40–44, 70–72, 330

### Unity, 150, 219. 另参见 建模语言

### 更新, 68, 330. 另参见 受保护更新

### 更新规则, 68, 93. 另参见 动作方法, 受保护更新规则

### 展开, 330. 另参见 遍历

### 不安全状态, 6, 48–49, 94, 106–108, 228–229, 330




- 未共享操作，123–124，241
- Uppaal-Tron，277。另见 模型检查，测试工具
- 用户界面（新读者案例研究），59–72，95–103，132–133
- V图，8–10
- 验证，5，11，82，224，330
- 值数组，166，301–302，330。另见 数据类型
- 值类型，158–159，172，194，248，253，330
- VDM，150，219。另见 建模语言
- 顶点。另见 节点
- 可视化，94，100，308
- 词汇。另见 动作词汇
- 等待操作，268–270，331
- 削弱，331
- 包装器，15，75，331
- xUnit，23，54。另见 测试工具
- Z，150，219。另见 建模语言
