# 现代 Fortran：风格与用法






![](img/6fd72f2226bfc648ef068589e52545cd_0_0.png)



Norman S. Clerman 目前是一名私人顾问。他曾任 Opcon Design Associates, LLC 的首席计算机科学家，这是一家从事透镜设计的小公司。

Walter Spector 自 1984 年起一直受雇于 Silicon Graphics International 的 Professional Services 组织（原 Cray Research Inc.）。

原件

## 初步报告

Programming Research Group
Applied Science Division
International Business Machines Corporation

1964年11月10日

Specifications for
The IBM Mathematical FORmula TRANslating System，

## FORTRAN




![](img/6fd72f2226bfc648ef068589e52545cd_3_0.png)



致 Miriam，感谢她的所有爱与无尽鼓励。
Norman S. Clerman

致 Irene、Nyssa、Simon 和 Sammy，满怀爱意。
Walter Spector

## 前言

### 读者对象

我们编写此书面向所有使用 Fortran 编写程序的人。我们认为本书对以下类别的程序员将有所帮助：

- 那些从零开始学习 Fortran 并希望起步正确的人。
- 那些熟悉预现代 FORTRAN（直至 FORTRAN 77）并希望了解现代 Fortran（Fortran 90 至 Fortran 2008）的一些新概念和新技术的人。
- 那些拥有 Fortran 高级知识、尝试过各种风格，并乐于采用新方法改进其程序的人。
- 那些有其他语言经验、了解良好编码风格重要性，并希望将其应用于其 Fortran 代码的人。
- 那些希望为程序员团队制定编码准则，或为项目建立良好风格的人。

## 一般注意事项

Fortran 标准过去四次修订包括交替的主修订和次修订，其中 Fortran 90 和 Fortran 2003 属于前者，Fortran 95 和 Fortran 2008 属于后者。本书主要集中讨论 Fortran 2003。我们介绍 Fortran 90/95 方法，并指出 Fortran 2003 的技术和方法取代它们的地方。Fortran 2008 的功能也有所描述，但程度较轻。

每位程序员将根据自身经验和需求评估语言新特性的重要性。新的 C 互操作性对于经常需要构建同时使用两种语言编写的应用程序的程序员来说可能非常重要。对另一些人来说，新的面向对象特性可能更重要，而对第三类人来说，Fortran 2008 中的新并行编程特性将非常有价值。

本书既不是教科书，也不是语言的详尽指南。对于那些需求，除了标准本身之外，我们将读者引向参考文献 [55] 和 [1]，两者都有悠久的出版历史。相反，本书是一本准则或规则书，读者在编写代码时可能希望采用这些准则或规则。我们试图解释我们认为良好的编码技术。其中一些是通用的——适用于所有语言——另一些则特定于 Fortran。我们专注于语言的特性，尤其是 Fortran 2003 的那些特性，我们认为这些特性需要仔细详细地解释。其他特性我们仅简要讨论或根本不讨论。我们力求以清晰简洁的方式撰写每条准则，简洁性是一个关键目标。我们主张严格遵守某些规则。例如，在每个程序单元中不包含 *隐式无* 语句没有任何作用，而这样做的优势是巨大的。然而，我们对其他规则的方法更多是建议编码或风格准则，而不是强制规定，在某些情况下，仅仅是提供替代方案。在每条规则中，我们频繁引用其他规则，同时努力使每条规则独立，以便读者不必不断在规则之间跳转。尽管如此，那些介绍语言新特性及相当复杂方面的准则，出于必要，需要更多空间。我们采用了“排版许可”，在一定程度上违反了我们自己的格式规则。例如，我们在代码中使用的行尾注释比我们推荐的要多。

下一节概述了本书的组织结构，列出了每章涵盖的主题。早期章节涵盖适用于所有语言的基本主题；后期章节则更具体地涉及 Fortran。在示例和示例代码中，并没有从简单到更复杂代码的自然进展。假设读者至少对 Fortran 有些了解。本书包含使用书中后面解释的新语言特性的代码。我们相信，对其他章节和其他规则的交叉引用足以使这些内容清晰。

## 组织结构

第 1 章定义了本书中使用的排版约定。接下来的几章采用“自顶向下”的方法来组织和编写 Fortran 应用程序。第 2 章介绍了构成编写优秀代码目标的几个设计目标。

第 3 章讨论源代码形式和布局。第 4 章专门讨论各种实体的命名。第 5 章讨论注释和内部程序文档。

第 6 章开始讨论使用模块作为组织代码的关键、使用派生类型以及过程及其参数列表的组织等具体内容。第 7 章更详细地讨论数据以及通过过程的控制流。第 8 章介绍输入/输出（I/O）。第 9 章提供了更多关于模块和程序单元的组织及其在文件中的打包内容。其最后一节介绍了面向大型程序的重要新 Fortran 2008 特性——子模块。子模块为众所周知的“编译级联”问题提供了解决方案。

其余章节是特殊主题的集合。第 10 章解释了编写泛型代码的几种技术。第 11 章是面向对象编程的入门，这是 Fortran 2003 的一大特性。

第 12 章是程序中常见的几种并行处理形式的入门。第 13 章包含关于程序员在编写执行浮点数值运算的代码时必须考虑的问题的准则。第 14 章是 C 互操作性的入门。

最后一章，第 15 章，包含关于更新早于 Fortran 90 的程序的建议。

这些为感兴趣的程序员提供了起点。大多数主题都有更广泛、更详细的参考资料可用（参考文献 [1]、[55] 和 [39]）。

附录 A 包含程序 Type_bound_demo 和 Unlimited_demo 的源代码清单，这是两个完整的程序，在书中多个不同章节中被引用，附录 B 将所有规则收集在一个列表中，并附有其位置的页码引用。

对 Fortran 标准的引用指的是 Fortran 2003，除非另有规定（参见参考文献 [39]）。





## 简介

### 1.1 致谢

作者们感谢数值算法集团有限公司（NAG）提供了他们优秀的编译器副本，我们用它来测试代码。特别感谢 Malcolm Cohen 先生、Rob Holmes 先生、Ian Hounam 先生、Rob Meyer 先生、Mike Modica 先生和 John Morrissey 先生。

波特兰集团提供了他们编译器的副本。特别感谢 Laura Gibbon 女士安排此事。

我们感谢 Art Lazanoff 先生为我们的 CVS 仓库提供了他的网络服务器系统。

我们感谢 Dan Nagle 先生提出了尖锐的批评和一些好的建议。

以下人员审阅了手稿；我们向他们表示感谢：Greg Brown 博士、Charles Crawford 博士、Ryan O’Kuinghttons 先生和 James Hlavka 博士。

感谢 IBM 公司档案馆的 Stacy L. Castillo 女士安排使用前言插图材料的许可。

与剑桥大学出版社的编辑合作是一件令人愉快的事：Heather Bergman 女士、Lauren Cowles 女士和 David Jou 先生。

### 1.2 排版约定

本书使用以下排版约定：

- 中等粗细衬线字体 - 正文 本句使用正文所用的字体书写。
- **粗体斜体衬线字体** - 规则
- 中等粗细无衬线字体 - 计算机代码
- **粗体无衬线字体** - Fortran 关键字 示例是规则 74 中的单词“null”、“associated”和“save”。请注意，关键字和计算机代码中的名称所用的字体在正文中使用，而不仅仅是在代码段中。
- *中等粗细斜体衬线字体* - 来自 Fortran 2003 或 Fortran 2008 标准的术语，参考文献 [39] 和 [43]

在源代码清单中，省略号 (...) 用于指示缺失的代码——为简洁和清晰而省略的非必要代码。

### 1.3 源代码清单

本书中的代码示例大部分是简短的代码段。因此，它们无法编译。然而，在某些情况下，完整的程序会以带编号的清单形式呈现。在这两种情况下，解释关键点的注释都嵌入在代码中，并在文中引用。这些注释在两处都用 "*Cmnt-i" 标记和编号，其中 i 是注释编号。下面是一个这样的注释及其后两行代码的示例，然后是文中对其的解释：

```
! *Cmnt-1: Check arguments for sanity
select case (direction)
case ( 'forward', 'FORWARD', 'reverse ', 'REVERSE' )
```

使用规则 63，第一个参数检查（“Cmnt-1 可以完全消除...

## 2. 一般原则

> “计算的目的不是数字。计算的目的是理解。”
> —— Hamming

### 1. 编写对读者和编译器都清晰的程序。

编程的第一也是最重要的一般原则是清晰性。从清晰性中，获得了测试、重用和审计的能力。一个简单的测试是，你是否相信自己一年后再次查看代码时仍能理解它。

当然，你编写程序是为了让计算机为你计算某些东西，并且你知道必须精确地告诉计算机要计算什么。你的程序必须完整且正确地指定要计算的内容。

如果你在进行数值计算，你可能会考虑计算的效率。获得效率的最佳方法是首先选择一个高效的算法，然后编写简单、清晰且逻辑严密的代码来实现它。与更复杂的代码相比，这种代码更容易理解，也更容易让编译器优化。

除了为计算机编写代码外，你也是为人类（包括你自己）编写代码。计算的目的以及使用的方法必须清晰。

为实现这些目标，请编写尽可能简单的代码。使用空格来帮助你的眼睛跟随源代码指定的计算。对代码本身无法理解的部分添加注释。本书中的规则源于这些理念。使用它们将促进视觉布局、文档、编程逻辑和程序实体命名的一致性。这种一致性反过来又增加了清晰度；无论程序员是否熟悉该程序，是否有经验，该程序对程序员来说都是清晰的。此外，对于负责学习和修改该程序的程序员来说，以一致的方式编写的程序可以减少“上手”所需的时间。

第 5 章介绍了记录程序的方法。“自文档化”这一术语常用于描述无需过多注释即可传达其设计的代码。变量和命名常量的名称都应指示它们代表的内容。程序中使用的算法

应为任何为编写该程序的领域接受过教育的人所熟悉。我们推荐第 4 章中的命名约定。

简单性和使用语言定义的结构化构造（例如，而不是使用 go to 语句）来实现程序流程，有助于编译器的清晰度。过度分支，尤其是在 do 循环内部，往往会阻碍优化。

避免“花哨的技巧”。它们常出现在可能符合标准但利用了内部数据表示等非标准化事物的代码中。这些技巧有两个问题：它们既让编译器也让你自己难以理解你试图计算什么，而且它们很可能不可移植，即使在同一硬件上的不同编译器之间也是如此。许多内置函数 transfer 和位操作内置函数的用法都属于此类。

判断程序单元是否表达清晰的一个简单测试是电话测试（参见参考文献 [45]）。如果程序可以通过电话读出，并且听众能完全理解，那么它很可能是清晰的。

### 2. 编写可高效测试的程序。

程序在提供有效输入时必须产生正确结果。关键是在开发和测试过程中尽早强调错误检测和纠正。问题被发现得越早，修复成本就越低。

可以使用多种技术来帮助生成高质量代码并缩短调试时间。首先，编写代码时，应利用允许编译器在编译时检测错误的现代特性。对 Fortran 程序员来说，两个关键特性是使用 implicit none 以避免拼写错误，以及使用模块进行封装并确保接口检查。强烈建议所有代码都使用这两个特性。

其次，最好将单个算法模块化并编码为过程，以便它们可以独立测试和验证。独立于整个应用程序测试过程称为“单元测试”，单个测试称为“单元测试”。单元测试是验证过程的基本工具（参见参考文献 [47]）。

为了便于进行单元测试，过程应尽量少使用其局部作用域之外的变量。然后可以编写一个测试驱动程序，向目标过程提供不同的参数组合，并将实际返回结果与已知良好结果进行比较。

每个测试驱动程序都应以某种方式（例如在日志文件中）指示其运行的每个测试，以及 PASS 或 FAIL 标志。然后可以编写简单的脚本来运行每个单元测试驱动程序，并汇总结果。

回归（即以前可用但在做出某些更改后不再可用的代码）可以被快速发现和修复。

可靠性的第三个方面是拒绝无效输入。例如，通常可以包含对输入参数有效性的非耗时测试，例如确保数组具有兼容的大小。然后，例程可以向调用者返回错误代码，而不是产生错误结果。这在第 6.4 节中有更详细的讨论。通过返回错误代码而不是中止，可以编写单元测试来测试错误输入和良好输入。

最后，一旦应用程序的各个组件经过测试，就可以对完整问题进行测试以验证整个应用程序。可以提供代表典型最终用户问题的输入，这些输入会产生已知良好的结果。测试应涵盖允许输入的完整范围。数值算法的测试应包括非常大和非常小的值；决策算法应尽可能多地测试各种组合，例如真或假条件。对于在非常大的参数下会失效的数值算法，例如计算 cos(10^10)，文档应指定其经过测试的程度以及测试结果。随着应用程序的开发和维护，测试基础提供了一个有价值的反馈机制来查找回归问题。

### 3. 编写可适应不同问题规模的程序。

可扩展性是程序适应广泛问题规模的属性。换句话说，程序应能够使用最少的计算机资源处理小型测试用例，并且理想情况下，它还应该能够在不更改任何源代码的情况下处理给定机器能够处理的最大问题。数组和其他数据结构应能够自行调整到任何合理的问题规模。这还可以通过更好地使用缓存内存来提高效率。

自 Fortran 90 以来，Fortran 支持多种技术——指针、可分配变量、假定形状数组和自动数组——用于根据问题大小动态分配内存。在数组大小可能变化的任何地方，都应该使用这些技术，而不是固定维度（而不是早期的硬编码最大大小的做法）。

可扩展性也常用于描述程序多大程度上利用多处理器和现代处理器的多核。Fortran 社区已经实现了许多并行执行代码部分的方案，包括 OpenMP 和 MPI。第 12.2.2 节更详细地介绍了 OpenMP；第 12.2.3 节对 MPI 也是如此。Fortran 2008 引入了用于共享内存并行性的 do 构造的 do concurrent 变体（即，所有处理器共享一个公共内存地址空间）。它还引入了共享数组，允许多个程序副本



在共享内存和分布式内存环境中均可运行。第 12.3 节将更详细地介绍这些内容。

### 4. 编写可复用的代码

人力成本高昂。相比之下，计算机硬件和软件成本较低。因此，以可在新应用程序和新环境中以最小更改复用的方式编写代码是有利的。

一些有助于复用的知名技术包括：

- 遵循当前 Fortran 标准：标准是编译器编写者与应用程序开发者之间的契约。当使用非标准代码时，无法保证代码能在未来的硬件或软件上运行。
- 最大限度地使用局部变量。通常，低级过程应通过子程序的虚拟参数列表和函数返回值来接受输入并返回结果。使用过程局部作用域之外的变量通常会创建特定于应用程序的依赖关系，这可能会限制复用。
- 使用派生类型及其类型绑定过程和过程组件。这些允许使用面向对象技术复用甚至扩展代码。对象中的组件可以被添加、更改或删除，同时将现有代码中更改的范围限制在实际使用更改组件的位置。

### 5. 记录所有代码更改，保留所有代码修订的历史记录

可审计性主要指代码中的注释及其修订历史。了解特定区域如何以及为何更改，并验证正在使用的例程的正确版本，这非常有用。在某些环境中，例如需要符合萨班斯-奥克斯利标准（参见参考文献 [68]）的组织中，保留修订历史至关重要。程序在用户要求时能够指示其自身版本也很有用。

源代码控制系统对于按文件将版本号插入源代码非常有用。例如，在其中一个系统 CVS（参见参考文献 [16]）中，可以将字符串 $Id: $ 嵌入到源代码的注释行中：

```
! File version: $Id: $
```

哨兵 "Id" 是一个关键字。当 CVS 遇到被美元符号包围的它时，它会在提取源文件时通过添加标题来扩展该行。前一行将扩展为类似：

```
! File version: $Id: version_mod.f90, v 1.4 2009/02/02
! 02:55:10 wws Exp $
```

此外，通过源代码控制系统对文件的每次更改都允许插入描述更改的注释。该文本将保留以供将来审查。

还应为整个程序或库维护一个版本编号方案。通常，这些版本号将使用由句点分隔的数字来表示主版本、次版本和错误修复级别。主版本是指新功能如此重要，以至于用户使用代码的方式可能发生变化。次版本可能表示已添加对现有使用影响较小的功能，并且已修复大量错误。有时，开发者会发布极少量的更改，纯粹是为了修复自上一个主版本或次版本以来发现的特定错误。

常见的约定是允许用户在命令行上指定一个选项，例如 -V 或 --version，这会导致程序打印其版本。程序也可能将其版本打印到某个输出文件或屏幕上。请注意，程序可以使用 get_command_argument 内置过程从命令行读取参数。

```
$ prog1 --version
prog1 (Elements utilities) 3.1.4 $
```

此外，尤其是在多个应用程序使用的库的情况下，在库中维护一个包含版本字符串的模块变量很有用。可以编写一个模块过程来返回该字符串，以便调用者可以确定正在使用的库的版本。同样，CVS Id 可以打包成一个字符串，可以使用 Unix strings 命令等工具提取。通过这样做，可以确保源文件和目标文件匹配。

```
! www Exp $
module Version_mod
implicit none
private
public :: Check_version_option , Get_version
! Because of space requirements, literal constant
! CVS_ID is shown on 2 lines. CVS will write it on
! one line.
character(*), parameter :: CVS_ID = &
' $Id: ProgForAuditability.tex, v 1.16 2010-12-18 &
&23:26:02 clerman Exp $'
character(*), parameter :: VERSION_STRING = '3.1.4'
contains
```

```
fortran
function Get_version () result (return_value)
character(len(VERSION_STRING)) :: return_value

return_value = VERSION_STRING
end function Get_version

subroutine Check_version_option ()
character(128) :: arg_string
integer :: i

do i = 1, command_argument_count()
call get_command_argument(number=i, &
value=arg_string)
if (arg_string == '--version') then
print *, 'Version: ', Get_version()
exit
end if
end do
end subroutine Check_version_option
end module Version_mod
```

## 3. 格式约定

### 3.1 源代码形式

- 6. 始终使用自由源代码形式。

Fortran 90 引入了自由源代码形式。我们建议在新代码中始终使用它。与较旧的固定源代码形式相比，自由源代码形式具有许多优势：

- 自由源代码形式比固定形式更兼容现代交互式输入设备。最大行长为 132 个字符，而旧限制为 72 个字符。这减少了文本超过限制的可能性，否则可能导致编译器误解名称。
- 自由形式中的行续行通过使用尾部与字符 & 来执行，而不是在下一行的第 6 列输入字符。作为额外的视觉提醒和保障，允许将前导与字符 & 放置在任何列中，以引导其余源代码。
- 在固定源代码形式中，前六列保留用于语句标签，第 1 列也用于指示注释行。在使用结构化控制语句的现代代码中，语句标签很少见。因此，前五列被浪费了，因为它们很少使用。这些最后两个特性，加上下一个特性，在布局代码方面提供了更大的灵活性。
- 在自由源代码形式中，任何语句都可以从第 1 列开始。自由源代码形式始终使用“内联”注释样式，由感叹号表示。内联注释可以从任何列开始。以下是固定格式和自由格式中的相同代码：

```
C FIXED SOURCE FORM COMMENT
    DO 10, I = 1, SIZE (DTARR)
10 CONTINUE
```

```
! Free format comment
do i = 1, size (dtarr) ! comments begin in any column
...
end do
```

使用自由源代码形式时，引入了“重要空格”的概念。在固定源代码形式中，在大多数上下文中空格都不重要。这可能导致代码非常难以阅读。例如，语句或变量名可能会跨行续行拆分。通过要求自由形式代码中的空格很重要，代码变得更加统一和易读，从而提高清晰度和可靠性。以下是固定形式语句的示例，显示了现在被视为重要空格的内容，随后是一个不带空格的等效语句：

```
DO ITER = 1, MAX ITERS
...
DO ITER = 1, MAXITERS
```

### 3.2 大小写

- 7. 采用并使用一套一致的大小写规则。

在讨论 Fortran 中的大小写时，必须强调它是一种不区分大小写的语言。以下变体都表示同一个变量：VORTICITY、vorticity、Vorticity、VortiCity。作为可选功能允许仅根据大小写区分实体的编译器不是标准的；您不应使用此选项。

严格来说，在 Fortran 90 之前，符合标准的代码必须用大写字母编写。旧标准中描述的 Fortran 字符集仅指定了 26 个大写字母。

从 Fortran 90 开始，小写字母已被正式允许，所有已知的编译器供应商都支持它们。但是，由于大量旧代码仍在使用，因此仍然很常见地遇到符合原始限制的代码。以下是 LINPACK 用户指南（参见参考文献 [20]）中的一段代码：

```
20 M = MOD (N, 4)
    IF (M .EQ. 0) GO TO 40
DO 30 I = 1, M
    DY(I) = DY(I) + DA * DX(I)
30 CONTINUE
IF (N .LT. 4) RETURN
40 MP1 = M + 1
```

如今，程序员可以使用小写字母，下划线也是字符集的一部分。用于形成名称的最大字符数已从原来的 6 个增长到 Fortran 90/95 中的 31 个，再到 Fortran 2003 中的 63 个。现在常见的变量如 molecular_weight。

尽管该语言不区分大小写，但您经常会看到程序（尤其是大型程序）是使用特定的大小写约定编写的。使用不同的大小写组合，例如对某些类型的程序实体使用一种大小写，对其他类型使用相反的大小写，对某些类型的实体进行大写，或使用一组一致的大写字母和下划线组合，


有助于区分不同类型的实体。另一方面，现代文本编辑器在很大程度上消除了这一需求：它们会自动识别不同类型的实体，程序员可以配置编辑器，通过使用不同的字体和颜色（包括前景色和背景色）以及下划线来突出显示它们。此外，如第 4 章所述，对所有实体进行仔细命名，减少了为不同程序实体使用不同大小写规则的需要。

关于此主题存在广泛的意见。对专业文献的调查显示，存在许多不同的约定。与其严格规定一套特定的大小写规则，不如在此通过几条子规则提出一些替代方案。它们只是众多可能性中的少数。重要的是，无论你选择哪条规则，都应始终如一地使用。

#### 3.2.1 全程使用小写

如前所述，仅使用小写字符编写所有实体正在被广泛采用。拼写为全小写字母的单词通常比仅使用大写字母拼写的单词更易读。此外，将字母 "i" 与数字 "1"、字母 "B" 与数字 "8" 等混淆的可能性很小，而这在某些字体中可能是一个问题。

由于大小写不用于区分程序实体的类型，因此如第 4 章所述，使用清晰的命名方案的重要性日益凸显。它还鼓励在名称中使用下划线，而有些程序员更倾向于不使用下划线。如果使用下划线，则不应将编辑器配置为下划线显示包含下划线的实体；否则下划线将难以看清。本书中的大部分（但并非全部）实体都使用小写字母编写。

#### 3.2.2 将所有用户编写的过程名大写

将所有子程序和函数名称的首字符大写，可使其在代码中突出显示。对于子程序来说，这大多不是问题，因为它们通常由关键字 call 引导。然而，它们的名称可以作为参数传递给过程。对于函数，大写名称更有用：它有助于将其与表达式中的数组引用区分开来。因此，在以下两行代码中，第一行是对函数的引用，第二行是对数组元素的引用：

```
a.name = Employee.name (i)
```

```
items = item.list (i, j)
```

你可能更倾向于不使用下划线。如果是这样，请考虑使用通常称为 UpperCamelCase 的方式编写函数名，即每个单词的首字母大写，如下所示：

```
a.name = EmployeeName (i)
```

大写过程名称的额外优势是有助于区分派生类型组件中作为数据对象的组件和使用 Fortran 2003 引入的表示法引用的函数。

以下是两段代码：在第一段中，赋值语句针对派生类型 cell_t 的组件 protein_codes 的一个元素，可通过小写组件名 protein_codes 识别；第二段是对类型绑定函数 Next 的函数引用，可通过大写函数名 Next 识别，其第一个参数是类型 cell_t 的数据对象（参见第 11.3 节）：

```
type cell_t
   integer, allocatable :: protein_codes(:)
   type (cell_t), pointer :: neighbor => null ()
   contains
   procedure :: Next => Next.neighbor
end type cell_t

type (cell_t) :: this, next_cell
integer :: protein

! component reference
protein = this%neighbor%protein_codes(i.p)
...
! function reference
next_cell = this%neighbor%Next ()
```

你可以使用另外两种方案来强调名称是函数：一种是使用动词命名函数。因此，函数 Employee_name 的更好名称是 Get_employee_name。第二种方法，如示例所示，是在函数名与左括号之间加一个空格，并在引用数组时也这样做。在本书中，我们将所有过程名大写。我们还在过程名与左括号之间至少加一个空格。（另参见规则 26 和 16。）

#### 3.2.3 所有命名常数均使用大写字母

命名常数（使用 parameter 声明的实体）如果使用全大写字符编写，会在代码中突出显示。使用全大写字符可将其与（例如）从文件读取的变量区分开来。本书在编写命名常数时的代码中均使用全大写字符：

```
integer, parameter :: MAX_ELEMENTS = 200
...
read (unit=10, fmt=*) max_elements
```

#### 3.2.4 所有数据实体名均以小写字母开头

为了将数据实体与迄今讨论的其他实体区分开来，请以小写字母开头。如果使用下划线，整个名称可以全小写，例如：loop_voltage；或者，如果不使用下划线，请使用 lowerCamelCase 编写名称，例如：loopVoltage。在本书中，我们在编写数据实体时使用全小写字符，并使用下划线分隔单词。

### 3.3 缩进

- 8. 缩进代码时使用一致的空格数。

接下来的几条规则讨论代码缩进：建议使用两个或三个空格。保持一致。单个空格不足以保证清晰度。超过三个空格可能会导致在嵌套各种代码结构时代码被推向右侧，例如，if-else-end if 结构嵌套在 do-end do 结构中，而该结构又嵌套在模块过程的内部子程序的 case 语句中。如果在这种情况下使用四空格缩进并遵循本章中的指南，则最内层语句将从第 20 列开始。

- 9. 每当数据作用域发生变化时，增加源代码的缩进。

这种缩进的典型示例是将模块中的模块过程和内部子程序相对于其宿主进行缩进，如下所示：

```
module Element.mod

  ! indent all entities whose scope is module.
  type element_t
    real :: drag_vector(3)
    ... more components
  end type element_t

  integer , parameter :: MAX_ELEMENTS = 10000
contains

  ! indent module procedures after the contains
  ! statement.
  pure subroutine Compute_drag_vector (this , error_flag)

    ! indent code within procedures.
    type (element_t), intent (in out) :: this
    integer, intent (out) :: error_flag
    error_flag = NO_ERROR
    vorticity = Compute_vorticity (this)
  contains

    ! indent internal subprograms that follow the
    ! contains statement.
```

```fortran
pure function Compute_vorticity (this) &
   result (ret.val)
   type (element_t), intent (in) :: this
   real (WORKING_PREC) :: ret.val
   ...
end function Compute_vorticity
end subroutine Compute_drag_vector
end module Element_mod
```

- 10. 缩进所有控制结构内的代码语句块。

结构化控制结构由一个初始语句和一个终止语句组成，两者之间是一个可执行语句块。有些还可能包含后跟语句的中间语句。它们可能包括 do、if、select case、select type、associate 和 forall 结构。在 Fortran 2008 中，块结构的内部也可以缩进。对齐定义块边界的语句并缩进内部语句：

```fortran
i.code = bisect.first_entry
try_bisect: do i = 1, MAX_ITERS
   call Bisect (z, zst, zf, i.code)
   x = z
   if (i.code == BISECT_EVAL_REQD) then
      if (func1 (x) > 0.0) then
         i.code = BISECT_POS_EVAL
      else
         i.code = BISECT_NEG_EVAL
      end if
   else if try_bisect
      exit
   end if
   end do try_bisect
```

```fortran
type (element_t) :: elems(:, :)
...
```

```fortran
hilite : where (Get.temp (elems) >= melt_pt)
   call Highlight (elems, RED)
else where (Get.temp (elems) >= plastic_pt) hilite
   call Highlight (elems, MAGENTA)
else where hilite
   call Highlight (elems, GREEN)
end where hilite
```

```fortran
choose_shape : select case (shape)
case (SHP_CIRCLE) choose_shape
   x.dist = 2.0 * dimensions(1)
```




y_dist = x_dist
case (SHP.RECTANGLE, SHP.SQUARE) choose.shape
    x_dist = dimensions(1)
    y_dist = dimensions(2)
case default choose.shape
    x_dist = 0.0
    y_dist = 0.0
end select choose.shape

#### 11. 缩进命名构造之后的所有代码，使名称突出。

对于短名称，保持初始构造语句与名称在同一行，并将所有其他块构造语句与初始语句的首字母对齐：

```
each.pt: do i = 1, max.points
    ...
    if (x <= 0.0) cycle each.pt
    ...
    if (x > x.max) exit each.pt
end do each.pt
```

为了避免使用较长名称时缩进过度，请将块标签视为构造的一部分：

```
until.converged: do i = 1, max.points
    ...
    if (x <= 0.0) cycle until.converged
    ...
    if (x > x.max) exit until.converged
    ...
end do until.converged
```

#### 12. 考虑为块构造和语句续行使用不同的缩进。

您可以通过为每种使用不同数量的空格，来区分块构造中包含的代码和续行行。一个简单的规则是续行行采用双倍缩进，即如果常规缩进分别为两个或三个空格，则其缩进为四个或六个空格。在以下代码中，if-else-end if 块构造使用两个空格，单行 if 语句使用四个空格：

```
if ( present ( arg_1 ) ) then
    arg_1.local = arg_1
else
    arg_1.local = DEFAULT.ARG_1
end if
...
```

```
if ( present ( return_stat ) ) &
   return_stat = return_stat.local
```

#### 13. 主要文档块左对齐；短注释与其描述的代码缩进相同，或缩进一个额外级别。

您可以选择使用以下指南来缩进注释：

参考文献 [53] 强烈建议将注释与其描述的代码缩进到同一级别，而不左对齐。通常，缩进到代码级别更清晰。但是，对于主要文档块，例如规则 43 为每个文件单元和过程规定的文档块，左对齐该块可能更有意义。它清楚地将文档与代码分开，并且您可以将整个块提取出来以包含在程序用户指南中。以下是该规则示例的开头：

```
subroutine Bisect ( x, xP, xN, mode, max.attempts , &
   zero_crit )
   real (WORKING.PREC), &
   intent (in out) :: x, xP, xN
   integer, intent (in out) :: mode
   integer, intent (in), optional :: max.attempts
   real (WORKING.PREC), &
   intent (in), optional :: zero_crit
```

```
! Purpose: determine the next point at which a function
! should be evaluated by bisecting xN and xP.

! Author: N. S. Clerman, Dec. 1983
```

以下代码展示了缩进短注释的三种形式：（1）缩进到代码级别。（2）缩进到一个额外级别。（3）缩进到一个额外级别且后面没有空行。最后一种形式在垂直方向上压缩了所有代码，并可能使代码逻辑更易于跟踪：

```
! indentation form 1: at the code level.
! start timing
call cpu.time (t1)
```

```
! indentation form 2: one additional level.
! start timing
call cpu.time (t1)
```

| 使用 | 代替 | 使用 | 代替 |
|---|---|---|---|
| block data | blockdata | double precision | doubleprecision |
| else if | elseif | else where | elsewhere |
| end associate | endassociate | end block data | endblockdata |
| end do | enddo | end enum | endenum |
| end file | endfile | end forall | endforall |
| end function | endfunction | end if | endif |
| end interface | endinterface | end module | endmodule |
| end procedure | endprocedure | end program | endprogram |
| end select | endselect | end subroutine | endsubroutine |
| end type | endtype | end where | endwhere |
| go to | goto | in out | inout |
| select case | selectcase | select type | selecttype |

```
! indentation form 3: one additional level
! without blank line.
! start timing
call cpu_time (t1)
```

### 3.4 空白字符

- 14. 在关键字中使用所有可选空白字符。

Fortran 标准允许某些关键字之间有可选空格；您应该利用这一点来提高可读性。例如，endif 和 elseif 语句可以在 if 之前有一个空格：

```
if ( flag == ITERATE) then
    do, i = 1, MAX.COUNT
    ...
end do
else if ( flag == COMPUTE) then
...
else
...
end if
```

表 3.1 显示了可以使用分隔空格以提高可读性的语句和关键字。

- 15. 对齐相似代码。

通过关注代码的对齐方式，可以使程序更易于阅读。为帮助做到这一点，在声明过程的虚拟参数时，请始终按以下顺序指定其属性，以便它们可以对齐。首先，指定参数的类型（内置或派生）和种类。其次，指示参数的意图（intent）。虚拟参数的意图在其声明中不是必需的。如果您不指定它，默认值为 intent (in out)，只要实际参数是可定义的（参见规则 50）。但您应始终包含它，以便编译器可以检查正确用法并提供额外文档。随后跟上仅在需要时才需要的参数。这些是数组的 dimension 属性，以及 target、pointer、allocatable 和 optional 属性。始终以一致的顺序放置这些属性，以便如下所示对齐：

```
subroutine Sub_a (arg_1 , arg_2 , arg_3 , error_flag)
   real , intent (in) , pointer :: arg_1
   integer , intent (in out) , dimension (:) :: arg_2
   real , intent (out) :: arg_3
   logical , intent (out) , optional :: error_flag
   ...
end subroutine Sub_a
```

在某些情况下，参数的类型说明长度可能差异很大，严格遵守此规则可能会将代码推向远右并造成长空白。参数 arg_3 就是这种情况。您可能更喜欢这种格式：

```
integer , intent (in out) :: arg_2( )
real , intent (out) :: arg_3
logical , intent (out) , optional :: error_flag
```

同样，对齐所有具有开始和结束关键字的构造、程序单元和其他代码元素的开始和结束关键字。以下是一个示例：

```
type, public :: node.t
   type (node.t) , pointer :: pt_next => null ()
   ...
end type node.t
```

在下一个示例中，associate 构造中使用的符号 => 已对齐，赋值语句中的等号也已对齐：

```
associate (cv => this%elements (elem_num)%curv , &
   cc => this%elements (elem_num)%con , &
   ht => ray (ray_number)%sy_height )
   y2 = ht * ht
   ecc = 1.0 + cc
   cv2 = cv * cv
   ...
end associate
```

以下示例显示了关系和逻辑运算符的对齐。请注意，if 语句的关键字 then 被放在单独一行上，以便清楚地指示这个特别长语句的结束：

```
if ( .or. Get.velocity (element) > velocity_limit & .and. Graph.is_active (graph_id) & .and. Highlighting.is_on () ) & then call Graph.element (element, graph.id) ... end if
```

规则 21 建议不要在行尾放置注释，除非在有限数量的条件下。以下是该规则中的三行代码。在这种情况下，如果按所示对齐注释，多行实例中的代码和注释将更清晰：

```
read (rep_unit, *, iostat=io_error) ! skip title
read (rep_unit, *, iostat=io_error.1) ! skip col. title
read (rep_unit, *, iostat=io_error.2) ! skip hyphens
```

#### 16. 考虑使用空白字符来区分用于在子程序调用中括起参数列表的括号与用于括起数组索引列表的括号。

为了使代码更清晰，您或您的程序团队可能希望采用一种与数组一起使用括号的形式，以及一种与子程序调用不同的形式。在此示例中，过程名称末尾与左括号之间放置一个空格，数组名称后不放置空格：

```
call Calc.luminosity (trace.result, viewport, & error.flag)
x(i, j, k) = coefs(i, j, k) * Calc.density (elems, & i, j, k)
```

区分过程调用的另一种方法是在左括号和第一个参数之间放置空格，并在最后一个参数末尾与右括号之间留出空格：

```
call Calc.luminosity( trace.result, viewport, & error.flag )
```

#### 17. 在所有逗号后放置一个空格。

在 Fortran 中，有许多地方用逗号分隔实体列表。在每个逗号后放置一个空格可以使列表更易于阅读：

```
use element_m, only : add_elem, create_elem, real_var_1
subroutine Bisect (x, xp, xn, mode, max.tries, & zero.crit)
```



#### 18. 不要使用“硬”制表符。

制表符（即“tabs”）可以通过一次按键在源代码中插入多列空白，是一种便捷的方式。然而，Fortran 标准并未规定制表符的使用。不同的环境和编辑器以不同方式显示和编译制表符。在一个编辑器中看起来排版良好的代码，在另一个编辑器中可能显示歪斜。有些编译器可能将制表符视为单个字符，而另一些编译器可能将其视为多个空白字符。在计算行长度限制以及制表符出现在字符常量中时，这会成为问题。请使用空格代替制表符，或设置编辑器在按下制表键时用等效数量的空格替换制表符。

### 3.5 语句和表达式

#### 19. 考虑使用前置和号（&）标记延续行。

一些程序员可能更喜欢在延续行上放置可选的前置和号；这样做在沿左边缘向下阅读时会突出显示它们。作者所知的至少一个文本编辑器在换行代码行时会自动放置前置和号：

```
character(len=20), parameter :: line_strings(3) = &
& "first line of text", &
& "second line of text", &
& "third line of text "
```

使用前置和号的一种情况是，当你必须在旧的固定格式代码和更现代的自由格式代码中包含相同文本时。此时，前置和号允许你将新代码嵌入旧的固定格式代码中，可以直接嵌入，也可以使用 include 语句。将前置和号放在第 6 列，将后置和号放在第 72 列之后，如下所示：

```
character(len=20), parameter :: LINE_STRS(3) = ...&
& "first line of text", ...&
& "second line of text ", ...&
& "third line of text "
```

省略号（...）的点表示直到第 72 列的空白。此代码既可作为固定源形式编译，也可作为自由源形式代码编译。

你还应该注意，在将长字符常量拆分为多行时，需要使用前置和号：

```
error_message = "The velocity exceeds the turbulence&
& limit on the following blade sections :"
```

后置和号之后的空格以及前置和号之前的空格均不属于字符常量的一部分。在两个示例中，“turbulence”和“limit”两词之间只有一个空格。

作为替代方案，你可以使用连接运算符（//）：
```
error_message = "The velocity exceeds the turbulence" &
// " limit on the following blade sections"
```

#### 20. 将每个程序语句单独放在一行上。

现在可以通过分号将多行代码放在同一行上。通常不推荐这样做。将每个编码语句（尤其是可执行语句）单独放在一行，有助于查看代码逻辑。在同一行上放置多个语句会使代码修改更加困难。在数据结构（如矩阵）的情况下，你可以做例外处理：将多行代码用分号放在同一行，反而能提高清晰度，如下面的旋转矩阵所示：

```
real , dimension(2 , 2) :: a, an
! ...
a(1 , 1) = cos(an) ; a(1 , 2) = -sin(an)
a(2 , 1) = sin(an) ; a(2 , 2) = cos(an)
```

#### 21. 通常，避免在包含源代码的行末尾放置注释。

通常，注释的最佳位置是紧跟在所描述代码的前面。行末注释在编辑器中可能不可见，或者在打印代码时可能导致换行，从而破坏代码的逻辑排版布局。即使只标注一行，放在行末的注释有时也会构成一组同样注释的行的一部分，如下所示：

```
real (kind=double) , intent (in) :: real1 ! input args
character (len=*) , intent (in) :: char1 ! will not be
integer , intent (in) , optional :: int1 ! modified.
integer , intent (in out) :: int2 ! input arg
! will be
! modified.
```

如果参数 int1 或 int2 的意图发生更改，行末注释需要移动。

然而，对于需要简短注释的非常短的代码行，将注释放在行末可能是合适的。例如，在规则 109 中，代码包含以下三行。即使这三行需要作为一个块移动，这三个行末注释在逻辑上也会随之移动：

```
read (rep_unit , * , iostat=io_error) ! skip title
read (rep_unit , * , iostat=io_error_1) ! skip col , title
read (rep_unit , * , iostat=io_error_2) ! skip hyphens
```

### 3.6 符号和数字

#### 22. 使用符号关系运算符，<, <=, /=, ==, >=, >，

在数学和科学的计算机语言中，使用表达数字之间关系的符号来取代由点分隔的旧式字母缩写是合适的。这样代码更接近数学表达。请使用此处的第一组三行代码，而不是第二组三行：

```
if (a <= b) ...
first_quad = x > 0.0 .and. y > 0.0
near_axis = abs (z) <= EPSILON
...
if (a .le. b) ...
first_quad = x .gt. 0.0 .and. y .gt. 0.0
near_axis = abs (z) .le. EPSILON
```

但是，请注意，逻辑数据类型的正确关系运算符是 .eqv. 和 .neqv。这些运算符在 FORTRAN 77 之前不存在。因此，发现一些编译器扩展了 .eq. 和 .ne. 在逻辑数据上的使用（通常通过将逻辑值视为整数）并不罕见。结果是程序无意中使用了错误的运算符。这可能导致可移植性问题，因为 .true. 和 .false. 对 .true. 和 .false. 的值使用不同的内部表示：

```
logical :: a, b, c
...
c = a .eqv. b
if (a .neqv. c) ...
```

#### 23. 对于数组构造函数，使用 Fortran 2003 引入的方括号表示法 [ ]。

在 Fortran 中，圆括号用于多种目的。例如，它们用于括起过程的参数列表；用于括起格式说明；并用于数组、字符和类型的声明。它们还用作数组构造函数表示法的一部分。

在 Fortran 2003 中，可以使用方括号来指定数组构造函数。请使用前两个赋值语句，而不是最后两个：

```
integer, parameter :: NO_OF_ELEMS = 3
integer, dimension(NO_OF_ELEMS) :: array_a, array_b
integer :: i
! Use these two assignments instead of the last two
array_a = [0, 1, 5]
array_b = [i, i=1, size(array_b)]
...
array_a = (/ 0, 1, 5 /)
array_b = (/ (i, i=1, size(array_b)) /)
```

使用方括号数组构造函数可以通过减少多次使用圆括号的情况来增加代码的清晰度。从视觉上看，这使代码更易于阅读。但是，请注意，Fortran 2008 中的共数组数据实体也将方括号作为其表示法的一部分（参见规则 169）。

#### 24. 浮点数字面量常量的小数点两侧至少各写一位数字。

```
real , save :: a = 0.0
```

优点是小数点会被看见，且不会与任何其他标记混淆，例如与运算符混淆。

## 4. 命名约定

### 4.1 模块、过程和类型

#### 25. 对作用域为全局的数据对象使用详细名称，对作用域为模块的数据对象使用不太详细的名称，对作用域为单个过程的数据对象使用简单但清晰的名称。

符号名称在许多地方使用。在最外层是模块、主程序和外部过程程序单元的名称。在程序单元范围内是派生类型定义、命名常量和变量。此外，还有内部过程和接口块。

在单个过程内，有用于控制流和 I/O 目的的语句标签。

一般来说，名称越全局，就应该越长、越具描述性。同样，名称的作用域越有限，就应该越短。例如，模块名称应指示其包含的定义和相关过程的用途，例如：Triangular_solver.mod，而简单的循环索引变量可以称为 i 或 j。

#### 26. 使用动词命名用户编写的过程。

几乎所有过程都执行某项任务。使用一个或多个简洁描述所执行操作的动词来命名它们。如果合适，在每个动词后跟一个描述所使用对象的特定名词。在命名函数时，这种方法尤其有用；它有助于将函数与数组区分开。（另见规则 7.2 和 16。）

```
subroutine Perform_alpha_sort (list)
```

```
function Calc_dir_cosines (ray) result (dir_cosines)
```

尽可能具体，但不要使函数名称过长。并且要注意，针对特定数据类型的过程有特定名称。编写：

```
subroutine Read_temperature_data (input_port)
```

同样，对于泛型过程或可能在扩展类型中使用的类型绑定过程，应使用更通用的名称（参见规则 149）：

```
subroutine Read_data (input_port)
```



### 27. 在整个程序中使用一致的动词集来命名常见过程。

程序中广泛使用了多种子程序类别。以下子规则为其中一些子程序提出了命名指南。

#### 27.1 使用动词“Set”或“Put”以及动词“Get”后跟组件名称来命名访问器过程。

在以下示例中，定义了一个参数化派生类型；两个访问器过程是类型绑定的。

```fortran
module Polynomial.mod
use Kinds.mod, only: WORK.PREC
implicit none
private
type, public :: poly_t (degree)
    integer, len :: degree = 2
    real (WORK.PREC) :: coefs(degree) = 0.0_WORK.PREC
contains
    procedure :: Get_coef
    procedure :: Set_coef
end type poly_t
contains
elemental function Get_coef (this, power) &
    result (return_value)
    class (poly_t), intent (in) :: this
    integer (kind (this%degree)), &
    intent (in) :: power
    real (kind (this%coefs)) :: return_value
    return_value = 0.0
    if (0 < power .and. power <= this%degree) &
    return_value = this%coefs(power)
end function Get_coef
subroutine Set_coef (this, power, coef)
    class (poly_t), intent (in out) :: this
    integer (kind (this%degree)), &
    intent (in) :: power
    real (kind (this%coefs)), intent (in) :: coef
    if (0 < power .and. power <= this%degree) &
    this%coefs(power) = coef
end subroutine Set_coef
end module Polynomial.mod
```

#### 27.2 使用常用动词（如“Next”、“Previous”、“Pop”、“Push”等）来命名遍历数据结构的过程。

如果在命名操作数据结构的过程时使用诸如此类的名称，任何阅读代码的人都会觉得代码更清晰：

```fortran
function Next_element (this) result (return_value)
function Previous_element (this) result (return_value)
function Pop_node (this) result (return_value)
```

#### 27.3 对所有终止过程使用相同的动词，后跟派生类型的名称。

为清晰起见，对所有终止例程使用诸如“Finalize”、“Destroy”、“Remove”或“Clean”之类的动词（参见规则 147）。无论选择哪个词，都应在整个程序中始终只使用该词，以免造成混淆。

```fortran
module Node.mod
implicit none
private
type, public :: node_t
   integer :: id
   type (node_t), pointer :: next_node => null()
contains
   final :: Clean => Clean_node
end type node_t
contains
subroutine Clean_node (this)
   type (node_t), intent (in out) :: this
   integer :: alloc_stat
   if (associated (this%next_node)) &
   & deallocate (this%next_node, stat=alloc_stat)
end subroutine Clean_node
end module Node.mod
```

#### 27.4 使用诸如“Is”或“Has”之类的动词来命名返回逻辑结果的函数。

```fortran
module Data_packet.mod
implicit none
private
type, public :: data_packet_t
private
   logical :: init = .false.
   ... more components
contains
  procedure :: Is_initialized
end type data_packet_t

contains
  function Is_initialized (this) result (ret_val)
    class (data_packet_t), intent (in) :: this
    logical :: ret_val

    ret_val = this%init == .true.
  end function Is_initialized
  ...
end module Data_packet.mod
```

### 4.2 补充标记法

本节提出了为数据对象名称添加前缀和后缀的指南，以帮助阅读代码的人识别对象的类型及其功能。其动机在于，读者一眼就能做到这一点；他或她不必参考模块或过程开头的数据声明，也不必搜索其他程序单元来确定其特性。

- 28. 为所有模块名称添加标识标记。

模块名称仅在少数几种上下文中使用。一种是模块及其括号化的 end module 语句；另一种是在 use 语句中。它们很少成为混淆的来源。另一方面，如果你遵循本规则以及下一条（即为派生类型名称添加标记）的规则，一种可能的命名系统是：将 .mod 作为后缀追加到模块名称，将 t 作为类型名称，然后使用基本名称来命名派生类型的对象。在以下代码大纲中，子程序 Calculate_evaporation 中的局部变量 element 就是此类对象。

```fortran
module Element_mod
  implicit none
  private

type, public :: element_t
  . . . components
contains
  procedure :: Calculate_evaporation
  . . . other type-bound procedures
end type element_t

contains
  subroutine Calculate_evaporation (this , temperature)
    class (element_t), intent (in out) :: this
    real , intent (in) :: temperature
    type (element_t) :: element

    ! copy to temp. variable in the event of an
    ! exception.
    element = this
    ... code calculating the evaporation for element.
    end subroutine Calculate_evaporation
end module Element_mod
```

#### 29. 为所有派生类型名称添加标识标记。

类型名称在程序中出现在多种不同的上下文中。在某些上下文中，它们是派生类型这一事实很明显，因为语句中出现了关键字 **类型**。一个示例是类型的定义；第二个示例是声明一个派生类型的虚拟参数。在这里，毫无疑问 particle 是派生类型的名称。

```fortran
type particle
    real (WORKING.PREC) :: weight , momentum
end type particle
```

```fortran
elemental function Calc_force (this)
    result (return_value)
    type (particle), intent (in) :: this
    real (WORKING.PREC) :: return_value
end function Calc_force
```

然而，在其他情况下，这可能并不清楚。例如，结构构造函数与函数具有相同的外观。以下是一个赋值：

```fortran
new_command = command (init=.false. , no_of_pars=0)
```

仅通过阅读这一行，无法知道它是普通函数调用，还是使用结构构造函数初始化派生类型 command 的变量。通过添加后缀来形成名称，可以使这一点变得清晰。

```fortran
new_command = command_t (init=.false. , no_of_pars=0)
```

另一种使用类型名称不明显且添加后缀有助于识别的情况是，它们被包含在 use 语句中 **仅** 选项后面的对象列表中。

```fortran
use element_mod, only : Add, element_t , Print
```

扩展派生数据类型提供了另一个示例，其中添加后缀可以澄清代码。以下是两个派生类型：

```fortran
type, public :: plane_point_t
    real (WORKING.PREC) :: x, y
end type plane_point_t
```

```fortran
type, public :: extends (plane_point_t) :: space_point_t
real (WORKING_PREC) :: z
end type space_point_t
```

你可以通过以下方式引用派生类型 space_point_t 对象的继承 x 组件：

```fortran
type (space_point_t) :: rotation_pt
...
rotation_pt%x = 3.2_WORKING_PREC
```

它也可以通过以下方式引用：

```fortran
rotation_pt%plane_point_t%x = 3.2_WORKING_PREC
```

尽管后者更长，但你可能更喜欢使用这种命名法。中间组件 plane_point_t 的存在（通过其 _t 后缀可识别为类型）会提醒你注意：变量 rotation_pt 是从类型 plane_point_t 扩展的派生类型，且组件 x 是从它继承的（规则 149）。

#### 30. 考虑为所有指针添加标识标记。

当作为指针的数据对象出现在指针赋值中时，不会产生混淆。

```fortran
real , target :: matrix ( : , : )
real , pointer :: row ( : )
...
row => matrix ( i , : )
```

然而，这也是一个有效的赋值：

```fortran
real , pointer :: row ( : )
...
row = matrix ( i , : )
```

在第一种情况中，指针 row 指向 matrix 的一行，作为其别名；它不需要事先分配。第二种情况则相反——数据被复制。为了立即识别上下文，并强调变量 row 是指针而不是数组，使用后缀来命名指针会有所帮助。

```fortran
real , pointer :: row_p ( : )
...
row_p = matrix ( i , : )
```

这种补充标记法在指示 allocate 语句中是否正在分配指针或可分配对象时也可能有所帮助。




### 4.3 数据对象

- 31. 使用复数名词来区分数组和标量。

使用单数名词命名单个对象

```
type (atom_t) :: carbon
```

并使用复数名词命名数组

```
type (atom_t) :: carbons(4)
```

此规则的一个例外是：使用通常与聚合体相关的术语（如“vector”和“matrix”）来命名数组。

```
real (WORKING_PREC) :: velocity_vector(3)
```

这种命名对象的方式尤其有用：当你仅通过名称引用整个数组时。下面是一个过程调用示例，其中传递了一个单独的氧原子以及碳和氢原子的数组作为参数：

```
call Combine_atoms (oxygen, carbons, hydrogens, &
           return_val)
```

- 32. 在定义派生类型的模块中，所有类型绑定过程和过程指针分量的传递参数，以及所有模块过程中的该类型虚拟参数，请统一使用名称“this”或“self”。

在许多面向对象编程语言中，过程内部会使用“this”和“self”这样的名称来引用调用该过程的对象。这些名称甚至可能为此目的而被保留。

在 Fortran 中，传递给类型绑定过程的对象是具有 pass 属性的参数。默认情况下，这是第一个参数。（参见规则 142。）没有默认的命名要求。但是，如果你使用“this”或“self”，对于不熟悉 Fortran 但精通其他语言的人来说，你的代码会更清晰。下面是一个设置类型分量的访问子程序示例：

```
module Node_mod
use Numeric_kinds_mod , only : WORKING_PREC
implicit none

private
type, public :: node_t
real (WORKING_PREC) :: temperature
contains
procedure :: Set_temp => Set_temp_node
end type node_t

contains
subroutine Set_temp_node (this , temperature)
class (node_t), intent (in out) :: this
real (kind (this%temperature)), &
intent (in) :: temp
this%temperature = temperature
end subroutine Set_temp_node
end module Node_mod
```

- 33. 在需要澄清代码的情况下，建立逻辑命名常量对，以替换 .true. 和 .false. 的值。

在代码中使用逻辑值 .true. 和 .false. 有时会导致歧义。例如，在以下代码中，关闭了 Fortran 浮点异常处理停止模式，执行了一次除法，随后测试了 Fortran 下溢标志。如果发生了下溢，则将结果设置为 0.0。最后，重置该标志：

```
use, intrinsic :: IEEE_Exceptions
use, intrinsic :: IEEE_Features, only : &
IEEE_invalid_flag , IEEE_underflow_flag
```

```
logical :: flag
real :: x, a, b
```

```
call IEEE_Set_halting_mode (IEEE_UNDERFLOW, &
halting = .false.)
x = a / b
call IEEE_Get_flag (IEEE_UNDERFLOW, flag)
if (flag) x = 0.0
call IEEE_Set_flag (IEEE_UNDERFLOW, &
flag_value = .false.)
```

有人可能会质疑最后一行是将标志设置为信号还是静默（其两个可能值）。这里定义并使用了四个逻辑命名常量：

```
use, intrinsic :: IEEE_Exceptions
use, intrinsic :: IEEE_Features, only : &
IEEE_invalid_flag , IEEE_underflow_flag
```

```fortran
logical :: flag
real :: x, a, b
logical , parameter :: SIGNALING = .true. , &
QUIET = .false.
logical , parameter :: ON = .true. , OFF = .false.
call IEEE_Set_halting_mode (IEEE_UNDERFLOW, &
halting = OFF)
x = a / b
call IEEE_Get_flag (IEEE_UNDERFLOW, flag)
if (flag == SIGNALING) x = 0.0
call IEEE_Set_flag (IEEE_UNDERFLOW, flag_value = QUIET)
```

- 34. 考虑在整个程序中使用一个唯一名称或有限数量的名称作为函数返回值的名称。

在包含数百甚至数千个函数的大型程序中，你或你的编程团队可能会发现，在结果子句中始终使用单一名称或仅几个名称来命名结果变量非常有用。这有助于在审查自己的代码或同事的代码时，尤其是在长过程中，立即识别返回的对象。无论类型是内置还是派生，或返回值的种类如何，都使用该术语。（这样做的一个明显缺点是，名称可能不如所期望的那样具有描述性 [参见规则 129]。）

```fortran
function Calc_vorticity (this , method_flag) &
result (return_value)
type (element_t), intent (in) :: this
integer, intent (in), optional :: method_flag
real (WORKING_PREC) :: return_value
...
end function Calc_vorticity
```

```fortran
function State_is_active () result (return_value)
logical :: return_value
end function State_is_active
```

```fortran
function Get_employee (employee_name) &
result (return_value)
character (*), intent (in) :: employee_name
type (employee_t) :: return_value
...
end function Get_employee
```

返回数组时，考虑使用像 return_values 这样的复数名称。

```
function Get_salaried_employees (this) &
    result (return_values)
    type (employee_t), intent(in) :: this(:)
    type (employee_t), allocatable :: return_values(:)
    ...
end function Get_salaried_employees
```

第三个建议是从函数名称中删除动词，例如 salaried_employees 或 vorticity。

- 35. 为代表公认的数学、科学和工程术语的变量使用常用名称。拼写出那些符号不属于 Fortran 字符集的量的名称。

遵循此规则，具有相应专业知识的程序员将更容易阅读你的代码。那些对该主题不太熟悉的人在参考参考资料时也将更容易跟上代码。

例如，在结构工程中，受载梁上某一点的应力 σ 为

![](img/6fd72f2226bfc648ef068589e52545cd_54_0.png)

其中 M 是弯矩，z 是距中性轴的距离，I 是相对于该轴的惯性矩（参见参考文献 [65]）。在 Fortran 中将其写为

```
sigma = M * z / I
```

请记住，你不想尝试通过大小写来区分名称。这里弯矩的符号 M 大写，因为这是结构工程中使用的标准表示法。

- 36. 考虑让所有 do 变量、索引变量和下标变量的名称以字母“i”到“n”开头。

Fortran 程序员通常会让 do 变量的名称以字母“i”到“n”开头。对于用于编写科学和工程软件的语言来说，这是合理的。数学中许多运算（如求和）使用的下标都用这些字母表示，这些下标在循环中就变成了 do 变量。

作为早期 Fortran 的遗留，如果程序单元中没有 implicit none 语句，则实体的类型由所谓的“隐式类型”确定。在这种方法中，所有以字母“i”到“n”开头的实体均为默认整型；其他所有实体均为默认实型。

如规则 72 所述，你编写的每个程序单元都应包含 **implicit none** 语句。在模块中，在模块开头放置一个 **implicit none** 即可满足其中包含的过程的要求。

从 Fortran 2003 开始，如规则 194 所述，do 循环变量不能是 **real** 或 **double precision** 类型。如果你将编译器配置为符合标准，它应该检测出任何不符合的情况。如果未这样配置，编译器可能不会报告这一点。无论如何，如果你让所有 do 变量都以字母“i”到“n”开头，即使忽略我们关于 **implicit none** 的建议，你的程序也始终是正确的。因此，不要编写：

```
do col = 1, ubound ( element_grid , dim=2)
    do row = 1, ubound ( element_grid , dim=1)
        call Calc_average_temp ( element_grid (row , col ) )
    end do
end do
```

编写：

```
do j_column = 1, ubound ( element_grid , dim=2)
    do i_row = 1, ubound ( element_grid , dim=1)
        call Calc_average_temp ( element_grid (i_row , j_column ) )
    end do
end do
```

### 4.4 构造块

- 37. **为所有可执行构造块命名，名称应描述构造的目的。**

对于超过几行长度的所有允许命名的块构造，都应添加名称。这些构造包括 **associate**、**select case**、**do**、**if**、**select type**、**forall** 和 **where**。这对于嵌套的 **do** 构造尤其重要。如果你希望使用 **exit do-construct-name** 语句退出特定的 **do** 构造，或使用 **cycle do-construct-name** 语句循环到其开头，则这些名称是必需的。此外，Fortran 2008 允许退出 **do** 构造以外的块构造。与你提供的任何名称一样，使用名称向读者传达关于程序的一些信息。选择一个描述构造目的的名称，就像选择过程名称来描述过程目的一样（参见规则 11）。

```
each_column: do k_column = 1, column_limit
    each_row: do i_row = 1, row_limit
        call Precl (i_row, kerr)
    if ( kerr < 0 ) then
        exit each_column
    else if ( kerr > 0 ) then
```


```
cycle each_column
else
...
end if
end do each_row
end do each_column
```

另外，当结构可以嵌套时，如果在结构末尾出现结构名称，编译器可以提供更好的诊断信息。

#### 38. 结束语句上始终使用可选名称。

除了结构之外，几种 Fortran 语法形式还允许在最终语句上作为选项使用名称。例如，你可以在 end type 语句末尾写上类型名称，当有许多组件时，这样做能更好地界定它们。

```
type, extends (genus_t), public :: specie_t
! ... components
end type specie_t
```

#### 39. 大量使用 associate 构造。

在包含大量数据和过程组件的代码段中，你可以通过使用 associate 构造为它们分配单字名称，从而大大澄清你的代码。例如，如果你有以下类型定义

```
type, public :: pt2d_t
real :: x, y
contains
procedure :: Get => Get_x_coordinate
end type pt2d_t
```

并且你有一个子程序中的长代码段，其接口如下

```
subroutine Calculate_val (this)
type (pt2d_t), intent (in) :: this
end subroutine Calculate_val
```

如果有一长段代码多次引用参数 this 的 x 和 y 组件，那么将代码封装在 associate 构造块中会让代码读起来好得多，即，

```
a = this%x + b
e = this%y + d
... many more references
```

```
comp_assign: associate (x=>this%x, y=>this%y)
a = x + b
e = y + d
... many more references
end associate comp_assign
```

在面向对象代码中（参见第 11 章），此规则更加适用。这里有一个新类型 pt3d_t 扩展了类型 pt2d_t

```
type, public, extends(pt2d_t) :: pt3d_t
   real :: z
end type pt3d_t
```

在变量 this 为 pt3d_t 类型的代码中，你很容易会遇到调用类型 pt2d_t 的类型绑定过程 Get 的代码，其形式如下：

```
coords = this%pt2d_t%Get()
```

这尤其令人困惑。实体 this 是 pt3d_t 类型的变量；因为类型 pt3d_t 扩展自类型 pt2d_t，实体 pt2d_t 是 this 的一个组件；而 Get 是一个类型绑定过程。即使 this 只使用一次，以下命名方式也能让代码更清晰：

```
associate (comp_2d => this%pt2d_t)
   coords = comp_2d%Get()
end associate
```

以下代码片段摘自一个操作棋盘上棋子的程序，有利地使用了 associate 构造：

```
comp_assoc: associate (row => this%row, &
   column => this%column)
   if (row == test%row) then
      return_value = .true.
   else
      ! test diagonals.
      column_difference = test%column - column
      if (row + column_difference == test%row .or. &
         row - column_difference == test%row) &
         return_value = .true.
      end if
      ! this queen cannot attack a queen at test%row /
      ! test%column; investigate if its neighbor can.
      if (.not. return_value) then
         neighbor_pointer => this%neighbor
         if (.associated(neighbor_pointer)) &
            return_value = neighbor_pointer%Can_attack(test%row, test%column)
      end if
   end associate comp_assoc
```

在标准中，别名的规范是

```
associate-name=>selector
```

要特别注意的是，尽管 => 运算符既用于 associate 语句也用于指针赋值，但所赋予的名称不是指针；相反，它是一个别名。

选择器可以是变量或表达式，例如函数。它可以是数组。它不能是子程序的名称。此外，选择器可以是可分配的，但在这种情况下，associate 名称不是可分配的。如果选择器是指针，也适用同样的规则；associate-name 不会获得指针属性。这意味着，如果你有以下派生类型：

```
type, public :: element_t
    real, allocatable :: real_array(:)
end type element_t
```

你可以使用以下 associate 构造：

```
type (element_t) :: object
...
associate (real_item => object%real_array(i))
... code using real_item
end associate
```

但以下代码无效，因为 real_item 不是可分配的：

```
type (element_t) :: object
...
associate (real_item => object%real_array(i))
    if (allocated(real_item)) then
    ... code using real_item
    end if
end associate
```

## 文档约定

### 40. 编写自文档化代码。

编写良好的代码，即遵循第 4 章规则编写的代码，本身就是自文档化的。阅读它的人可以在很少或无需补充代码文档的情况下理解代码执行的操作。它还通过了“电话测试”。（参见规则 1。）

有一个有教益的示例，它使用了一个旧的图形标准，即 1980 年代用于创建二维图形的图形内核系统（GKS）（参见参考文献 [34]）。它展示了如何通过对数据实体和过程进行适当命名来生成自文档化代码。GKS 的原始语言绑定是 FORTRAN 77。创建它的标准委员会成员，受限于 FORTRAN 标准的局限性，被迫开发一组长度为六个字符或更少的过程名称。进一步的限制是，所有过程的首字母必须是字母“G”，第二个字母代表特定操作。例如，字母“S”用于设置实体值的过程。

以下是一段简短的代码。

```
CALL GSWN (TRNUMX,XMINW,YPOSW+8.0,XMIN,WINDOW,
+ YPOSW+8.0)
CALL GSPV (TRNNUM,XMINVP,XMAXVP,YMINVP,YMAXVP)
CALL GSELNT (TRNNUM)
CALL GSTXI (TXTIDX)
CALL GSCHH (0.8 x CHH)
CALL GSTXP (RGTXP)
CALL GSCHUP (CHUX,CHUY)
CALL GSPLI (LINIDX)
```

只有熟悉 GKS 或经常查阅 GKS 手册的人才能在没有注释形式的补充文档的情况下理解这段代码。

如果在编写标准时有现代 Fortran 可用，代码可能会如下所示：

```
call GKS_Set_window ( transform_num , window_limit_data )
call GKS_Set_viewport (transform_num, wvport_limit_data)
call GKS_Set_element_trans_matrix (transform_num)
call GKS_Set_text_index (text_index)
call GKS_Set_char_height (0.8*char_height)
call GKS_Set_text_path (TEXT_PATH_RIGHT)
call GKS_Set_char_up_vector (char_up_vector)
call GKS_Set_polyline_index (line_index)
```

其中 window_limit_data 和 wvport_limit_data 是以下类型的数据对象：

```
type GKS_limit
  real :: x_min, x_max, y_min, y_max
end type GKS_limit
```

char_up_vector 是以下类型之一：

```
type GKS_vector
  real :: delta_x, delta_y
end type GKS_vector
```

更长的名称澄清了代码的目的。此外，GKS 前缀清楚地表明派生类型和调用是用于 GKS 库的。

### 41. 为代码添加注释，以便其他程序员理解其目的。尤其要解释源文本本身无法读取的内容；

遵循前一条规则的准则编写代码可以使其操作清晰。然而，它不一定解释代码的目的；为此，你需要添加补充文档。以下是一个代码示例：

```
y_sqrd = y_ht ** 2
eccen = 1.0 + this%con_const
curv_sqrd = (this%curv)**2
dis = 1.0 - eccen * y_sqrd * curv_sqrd
if (dis < 0.0) then
  max_radius = sqrt(1.0 / (eccen * curv_sqrd))
  sag_data = sag_values_t(y_ht, max_radius, 0.0, &
                          0.0, 0.0, SAG_Ytgr)
else
```

```
denom = 1.0_DP + sqrt(dis)
sag = this%curv * y_sqrd / denom
denom = 1.0_DP - this%curv * eccen * sag
sag1By = Divide(this%curv, denom)
sag_prime = sag1By * y_ht
sag_doub_prime = sag1By * &
                (1.0_DP + sag**2 * eccen)
```

```
max_radius = HUGE_DP
sag_data = sag_values_t ( y_ht , max_radius , sag , &
sag_prime , sag_doub_prime , SAG_SUCCESS )
end if
```

阅读这段代码的人可能觉得清晰，也可能不清晰——这取决于他或她对程序的熟悉程度。以下是添加了解释性注释的相同代码。

```
! determine the perpendicular distance from the
! tangent plane to the conic surface at y_ht from the
! tangent point. (this%con_const = 0 for sphere)
y_sqrd = y_ht * y_ht
eccen = 1.0 + this%con_const
curv_sqrd = (this%curv) ** 2
dis = 1.0 - eccen * y_sqrd * curv_sqrd

! two possibilities:
! SAG_YgtR: y_ht > maximum height at which there is an
! intersection – set the sag and the first
! and second derivatives to 0.0
! SAG_SUCCESS: otherwise.
if (dis < 0.0) then
max_radius = sqrt ( 1.0 / ( eccen * curv_sqrd ) )
sag_data = sag_values_t ( y_ht , max_radius , 0.0 , &
0.0 , 0.0 , SAG_YgtR)

else

! compute distance (sag) and 1st & 2nd derivatives
! (sag_prime , sag_doub_prime)
! (use lib. function Divide to trap floating-point
! problems.)
denom = 1.0 + sqrt ( dis)
sag = this%curv * y_sqrd / denom
denom = 1.0 - this%curv * eccen * sag
sag1By = Divide (this%curv , denom)
sag_prime = sag1By * y_ht
sag_doub_prime = sag1By * ( 1.0 + sag**2 * eccen)
max_radius = HUGE_DP
sag_data = sag_values_t ( y_ht , HUGE_DP , sag , &
sag_prime , sag_doub_prime , SAG_SUCCESS )
end if
```



### 42. 始终使文档与代码保持同步。

当你对代码进行更改时，一项重要甚至至关重要的任务是更新描述代码的任何解释性注释。与代码不一致，甚至更糟的是与代码相矛盾的注释，会造成极大的混淆。

### 43. 为每个程序单元编写文档块。

你应该为每个程序、模块、子模块和子程序包含一个通用文档部分。它应至少包含以下项目：

- 该单元功能的简要描述。最多几句话，描述该单元的目的。
- 作者。
- 日期。
- 带日期的代码修订及其作者的简要说明列表。

此说明应为通用说明。如有必要，更具体的描述最好嵌入代码中。

你还可能希望包含以下项目：

- 对子程序接口的描述。
- 如果你为参数选择了良好的名称，则无需列出它们；它们是自文档化的。由于参数的类型和种类可能会更改，分配给它们的其他属性（如 intent、optional 或 pointer）也可能更改，因此无需在此处记录这些内容。让它们精心排列的声明充当文档。
- 版本号。
- 此数字将是你或你的项目团队采用的版本号。
- 用于维护文件更新的版本控制系统使用的编号。此数字将是你正在使用的程序（如 CVS，如果有的话）分配的版本号，用于同步和管理对代码的更改。你可能希望将其作为修订列表的一部分（参见规则 5）。
- 任何参考文献的名称。
- 此处提及你用作代码基础的任何文本、论文或文章。这些可能是你使用的算法、工程或科学计算或数据结构的来源。如适用，此处列出章节或节，但将对特定方程或计算的引用嵌入代码中。

以下是示例：

```
subroutine Bisect (x, xP, xN, mode, max_tries, &
zero_crit)
real (WORK_PREC), intent (in out) :: x, xP, xN
integer, intent (in out) :: mode
integer, intent (in), optional :: max_tries
real (WORK_PREC), intent (in), optional :: zero_crit
! Purpose: determine the next point at which a function should be evaluated by bisecting xN and xP.
! Author: N. S. Clerman, Dec. 1983
! Revisions:
! 1) N. S. Clerman, Nov. 1984: error logging added
! 2) C. R. Crawford, June 1987: add arguments
! max_tries and zero_crit. save i. Add the necessary
! code.
! Release: 52.4.3.int
! Line wrapped because of space limitations. CVS will write it on one line.
! File Version: $Id: Bisect.f90,v 1.26 2008/12/22 03:01:42 clerman Exp $
! Args:
! x - on input: the current point at which the function was evaluated.
!     on output: the next point at which the function should be evaluated.
! xP,xN - x-values where the function is positive and negative, respectively. set to x on entry based on the value of mode.
! mode - control value
!     on input:
!     mode = BISECT_FIRST_ENTRY
!     mode = BISECT_NEG_EVAL
!     - the function at x was negative.
!     mode = BISECT_POS_EVAL
!     - the function at x was positive.
!     on output:
!     mode = BISECT_FAILS
!     - max. number of iterations exceeded.
!     mode = BISECT_EVAL_REQD
!     - evaluate function at x.
!
! mode = BISECT_FINISHED
! - convergence
!
! ... type declaration and specification statements
! ... executable statements
end subroutine Bisect
```

## 6. 编程原则

### 6.1 标准符合性

#### 44. 始终编写符合标准的代码。

本书中没有其他准则比遵循这一条更能使你的代码更具可移植性。多年来，编译器供应商和其他人为语言添加了大量非标准扩展。不能保证每个编译器都会支持它们，或者任何给定的编译器将来会继续支持。

当你编写符合标准的代码时，你可以期望并要求“符合标准的”编译器成功编译它。如果不能，这很好地表明要么你的代码有误，要么它不符合标准，要么编译器本身存在问题。大多数编译器在遇到非标准代码时可以提供警告消息。如果可能，请不要将单个编译器作为参考。通过几个不同供应商的编译器编译代码通常可以暴露更多错误。（另请参见规则 4 和第 15.3 节。）

#### 45. 不要依赖更改代码语义的编译器开关。

许多编译器供应商已在其编译器指令中添加开关，这些开关提供了程序员否则必须通过编写代码来提供的功能。例如，有些编译器有一个开关，可以自动初始化所有变量或更改变量的默认种类。其他编译器有开关，消除了在每个程序单元中显式包含 `implicit none` 语句的必要性。你不应该使用这些开关；它们会使你的代码不可移植。

### 6.2 模块设计

#### 46. 以固定且一致的方式排序模块中的语句。

标准规定了所有程序单元中语句的特定顺序。（另请参见参考文献 [39]。）为保持一致性，最好进一步安排各元素的顺序。一般方案如下：

```
module module-name
alphabetic sequence of use statements of the following form:
use module-name, only : only-list
implicit none
private
protected :: access-id-list
public :: access-id-list
declaration of named constants
derived type definitions
interfaces
variables whose scope is the entire module
contains
alphabetical ordering of all module procedures, both public and private.
end module module-name
```

以下是示例：

```
module Rect
  use Object_mod, only : object_t
  use Point_mod, only : point_t
  use Sys_kinds_mod

implicit none
private
public :: Comp_area, Init_calls

type, extends (object_t), public :: rect_t
  private
  real (WORKING_PREC) :: dimensions(2)
  type (point_t) :: center
contains
  procedure :: Comp_area => Comp_area_rect
end type rect_t

interface Init_Calls
  module procedure Init_calls_rect
end interface

! monitor the number of calls.
integer, protected :: number_of_area_calls = 0

contains
  elemental function Comp_area_rect (this) &
  result (return_value)
    class (rect_t), intent (in) :: this
    real (WORKING_PREC) :: return_value
    return_value = this%dimensions(1) * &
    this%dimensions(2)
    number_of_area_calls = number_of_area_calls + 1
  end function Comp_area_rect
subroutine Init_calls_rect ()
    number_of_area_calls = 0
end subroutine Init_calls_rect
end module Rect
```

#### 47. 将需要全局可访问性的数据对象放在模块中。

模块作用域变量默认具有 `public` 属性。模块的任何用户都可以读取和更新它们。虽然方便，但可能会导致许多问题。这些变量在模块外可见，从而违反了“信息隐藏”的概念。名称可能与其他模块中的名称冲突。最后，模块变量的错误用户可能会以意外方式更新它，可能导致意外的程序行为。或者，可以给变量赋予 `private` 属性，并编写公共访问器过程，类似于允许访问公共派生类型私有组件的过程（参见规则 135）。

使用 `protected` 属性，你可以为模块变量提供公共“只读”访问权限，仅允许模块内的过程实际更新变量。可以编写公共访问器过程，以提供分配值、验证数据正确性和记录更新以供调试等统一服务。以下是一个用于设置程序调试状态变量的模块：

```
module Debug_state
    use state_mod, only : FAILURE, FATAL, INFO, &
                          NO_LEVEL, OFF, ON, SUCCESS, WARN
    implicit none
    private
    public :: Set_debug_state

    integer, protected :: debug_state = OFF, &
                          debug_level = NO_LEVEL

contains
    subroutine Set_debug_state (new_state, return_stat)
        integer, intent (in) :: new_state
        integer, intent (out) :: return_stat

        if (new_state == ON .or. new_state == OFF) then
            debug_state = new_state
            return_stat = SUCCESS
        else
            return_stat = FAILURE
        end if
    end subroutine Set_debug_state
    ...
end module Debug_state
```





请注意，`save` 属性未被显式指定；变量 `debug_state` 和 `debug_level` 都因在其声明中被初始化而默认拥有该属性。

标准中关于模块的一项规定是，当没有任何使用其所在模块的模块或过程处于活动状态（例如，通过 `use` 语句）时，模块中的模块作用域变量允许变为未定义状态。为确保此类模块的内容不会意外超出作用域，该模块应在主程序中被使用，或者应为整个模块指定 `save` 属性，这可通过简单的 `save` 语句实现。Fortran 2008 标准规定模块作用域变量默认拥有 `save` 属性（参见规则 75）。

#### 48. 在所有模块的说明部分中包含默认的 `private` 语句。按需为模块实体提供 `public` 或 `read-only` 访问权限。

模块中实体的默认访问权限为 `public`。最好通过使用关联仅限制其他程序单元需要的项目的访问权限。这可以通过将它们列在 `public` 或 `protected` 语句中，或在派生类型定义等定义中指定这两个属性之一来实现。仅向在模块中定义的实体提供此访问权限。这减少了与其他模块中的项目发生命名冲突的可能性。使用此规则和使用 `only` 选项的规则，以对所有模块实体的访问保持严格控制（参见规则 49 和 135）。

以下是三个模块的骨架大纲：

```
module A_mod
  implicit none
  private
  public :: Proc_a1
  contains
    subroutine Proc_a1 (arg_a1)
      real, intent (in out) :: arg_a1
      ...
    end subroutine Proc_a1
    ...
end module A_mod
```

```
module B_mod
  use A_mod, only : Proc_a1
  implicit none
  private
  public :: Proc_b1
  contains
    subroutine Proc_b1 (arg_b1)
      real, intent (in out) :: arg_b1
      ...
      call Proc_a1 (arg_b1)
...
end subroutine Proc_b1
end module B_mod
```

```
module C_mod
  use B_mod, only : Proc_b1
  implicit none
  private
  public :: Proc_c1
contains
  subroutine Proc_c1 (arg_c1, arg_c2)
    integer, intent (in out) :: arg_c1
    real,    intent (out)    :: arg_c2
    ...
    call Proc_b1 (arg_c2)
    ...
  end subroutine Proc_c1
end module C_mod
```

请注意，子程序 Proc_a1 在模块 B_mod 中未被设为公开。如果在模块 C_mod 中需要从子程序 Proc_c1 调用它，C_mod 应像这里所示那样显式使用它：

```
module C_mod
  use A_mod, only : Proc_a1
  use B_mod, only : Proc_b1
  implicit none
  private
  public :: Proc_c1
contains
  subroutine Proc_c1 (arg_c1, arg_c2)
    integer, intent (in out) :: arg_c1
    real,    intent (out)    :: arg_c2
    ...
    call Proc_b1 (arg_c2)
    ...
    call Proc_a1 (arg_c2)
    ...
  end subroutine Proc_c1
end module C_mod
```

某些类别模块的内容使得包含 private 语句成为可选。一个示例是仅包含命名常量的模块。程序无法修改命名常量的值，因此允许此类模块中的所有项目都具有默认的 public 属性是合理的。

```
module Global_par_mod
  implicit none
  integer, parameter :: MAX_EMPLOYEES = 20000
  real, parameter :: MAX_PAY_RATE = 75.00
end module Global_par_mod
```

第二类是唯一目的是为过程提供接口的模块，如本示例所示（参见规则 122）：

```
module Interface_mod
   implicit none
   interface
      subroutine Sub_a (arg_a1, arg_a2, arg_a3)
         real, intent (in)   :: arg_a1
         real, intent (in out) :: arg_a2
         logical, intent (in)   , optional :: arg_a3
      end subroutine Sub_a

      function Func_b (arg_b1) result (return_value)
         integer, intent (in) :: arg_b1
         integer :: return_value
      end function Func_b
   end interface
end module Interface_mod
```

在这种情况下，模块的目的是向需要它的程序单元提供接口信息，没有理由将其中任何信息设为私有。但是，请记住，在使用此类模块的程序单元中可能会出现命名冲突。在这种情况下，如果模块中所有实体的可访问性均为 public，则可能只能使用 only 选项，或者必须重命名公共实体。

```
use interface_mod, Comp_Func_b => Func_b
```

#### 49. 在 use 语句中使用 only 选项。

如规则 48 所述，将本准则与 private 属性的使用相结合，可以完全控制对模块实体的访问。随后，每个模块都有一个目录，列出了对其他模块中实体的引用及其位置。除了可能的命名冲突之外，没有理由对默认访问权限为 public 的模块使用 only 选项。如规则 48 所述，这些模块是仅包含命名常量或接口的模块。

应用此规则的一个缺点是，其使用可能会增加维护程序所涉及的工作量。这里有一个 use 语句，它在 B_mod 中提供对模块 A_mod 中实体 var_a 的访问。如果出于某种原因，你需要将模块 A_mod 中的变量 var_a 设为私有，那么程序中像这样的每个 use 语句都需要更改：

```
module B_mod
...
use A_mod, only : var_a
...
end module B_mod
```

### 6.3 过程参数

#### 50. 指示所有虚拟参数的意图。

指示过程所有虚拟参数的意图有助于编译器发现程序中的错误。编译器可以验证不会将值赋给具有 intent (in) 属性的参数。此外，如果带有 intent (in) 的虚拟参数用作另一个子程序的实际参数，并且代码提供对该子程序接口的访问，如果被调用过程中的相应虚拟参数也不是 intent (in)，编译器可以发出错误消息。同样，如果没有为 intent (out) 的虚拟参数赋值，或者调用过程将常量值、表达式结果或过程引用作为实际参数传递，编译器可以发出警告。

当虚拟参数具有 intent (out) 属性且为派生类型时，程序将根据类型定义初始化所有分量。请注意，在调用过程时，如果实际参数是存在终结过程的派生类型，则在调用前会对其实际参数进行终结。同样，如果实际参数是可分配变量或包含可分配分量的派生类型，则在调用过程前会释放可分配实体（参见规则 53、136 和 147 以及第 7.2.1 节）。

当未指定虚拟参数的 intent 属性时，其隐含意图类似于 intent (in out)，但有一个重要区别：当指定 intent (in out) 时，实际参数必须是“可定义的”，即它可以出现在赋值语句的左侧。下面的程序演示了这一点。在模块 Mod_a_mod 中，子程序 Set_all_good_calls 位置“Cmnt-1”处，对参数 calls 有替代声明，一个带有 intent (out)，另一个不带，后者也赋予了 intent (in out) 属性。主程序 Intent_exp_imp 中在位置“Cmnt-2”处对该子程序有一个调用。实际参数是对函数 Get_good_calls 的引用；它不是可定义的。

### 清单 6.1：程序 Intent_exp_imp

```
module Mod_a_mod
implicit none
private
public :: Set_all_good_calls
integer :: all_good_calls = 0

contains
subroutine Set_all_good_calls (calls)
  ! *Cmt-1
  ! with intent: the actual argument must be
  ! definable.
! integer, intent (in out) :: calls
  ! without intent: the actual argument need not be
  ! definable.
integer :: calls

all_good_calls = all_good_calls + calls
calls = 0
end subroutine Set_all_good_calls
end module Mod_a_mod
```

```
module Mod_b_mod
implicit none
private
public :: Get_probe_reading , Get_good_calls

enum, bind(C)
enumerator :: GOOD_PROBE=0, BAD_PROBE
end enum

integer, save :: series_good_calls

contains
subroutine Get_probe_reading (probe_reading , &
new_series)
real , intent (out) :: probe_reading
logical , intent (in) :: new_series

integer :: i_stat = GOOD_PROBE

! for demonstration, return a fixed number.
if (new_series) &
series_good_calls = 0
probe_reading = 6.5
if (i_stat == GOOD_PROBE) &
series_good_calls = series_good_calls + 1
end subroutine Get_probe_reading

function Get_good_calls () result (ret_val)
integer :: ret_val
ret_val = series_good_calls
end function Get_good_calls
end module Mod_b_mod
```



```
program Intent_exp_imp
  use Mod.a_mod, only: Set_all_good_calls
  use Mod.b_mod, only: Get_probe_reading , Get_good_calls
  implicit none
  ! for demonstration , set a fixed number of calls
  integer, parameter :: NUMBER_OF_CALLS = 5
  integer :: i_tot_cnt
  real :: probe_reading

  call Get_probe_reading (probe_reading , .true.)
  do i_tot_cnt = 2, NUMBER_OF_CALLS
    call Get_probe_reading (probe_reading , .false.)
  end do
  ! *Cmt=2
  ! actual argument is undefinable
  call Set_all_good_calls (Get_good_calls () )
  write (*, "(2(A, I0))" "Good calls: ", &
    Get_good_calls () , " total calls: ", i_tot_cnt - 1)
end program Intent_exp_imp
```

优秀的编译器会发现这些差异。例如，数值算法集团（NAG）编译器5.3版本在显式指定intent时会生成以下错误消息：

```
Error: intent_exp_imp.f90, line 68: Argument Calls (no. 1)
of SET_ALL_GOOD_CALLS is INTENT(OUT) or INTENT(INOUT) but
is not a variable
```

当未显式指定intent时，编译器会构建程序，而不发出任何错误消息，但在执行时会生成以下运行时错误消息：

```
Runtime Error: intent_exp_imp.f90, line 18: Dummy argument
CALLS is associated with an expression – cannot assign Program
terminated by fatal error
```

另一个问题出现在以下示例中，与可定义对象有关：当你在简单变量、常量值或命名常量周围加上括号时，你正在创建一个表达式；因此，它不可定义。在最简单的形式中，你可以在括号内放置一个单个变量。以下是对子程序的两次调用。在第一次中，参数是名为int.arg的变量；在第二次中，参数是一个表达式。

```
call Sub.c ( int.arg )
...
call Sub.c ( ( int.arg ) )
```

第一次对Sub.c的调用是正确的。如果过程Sub.c的接口可用，并且分配给虚拟参数的intent为intent(in out)，优秀的编译器会将第二次调用标记为错误，这符合标准。如果接口未指定intent，标准指出对Sub.c的调用是正确的。但是，如果过程试图重新定义参数，运行时很可能会发生错误。

请注意，与Fortran 90和Fortran 95不同，Fortran 2003允许为指针类型的虚拟参数指定intent属性（参见规则55）。intent指的是指针的关联状态，而不是其目标。关于intent的最后一点是，如果参数是带有指针分量的派生类型，则intent适用于类型对象本身，而不是指针的目标。也就是说，例如，如果使用intent(in)，则可以修改指针所指向的数据区域：

```
module Mytype.mod
implicit none
type mytype.t
   integer , pointer :: int_p(:)
   contains
   procedure :: Sub => Mytype_sub
end type mytype.t
contains
subroutine Mytype_sub (this)
   class (mytype.t), intent(in) :: this
   ! Legal assignment to pointer target , even though
   ! intent(in) was specified .
   this%int_p = 42
end subroutine Mytype_sub
end module Mytype.mod
```

```
program Mytype
   use Mytype.mod
   implicit none
type(mytype.t) :: my_mytype
integer :: a_stat
allocate (integer :: my_mytype%int_p (100) , &
   stat=a_stat)
call my_mytype%Sub ()
end program Mytype
```

尽管不是必需的，但在前面的示例这样的情况下，最好声明intent(in out)，以向读者指示正在进行数据修改。

#### 51. 在函数中，指定所有虚拟参数的intent为intent(in)。

Fortran函数的目的是根据其参数的值（如果有的话）返回一个值。函数不应通过修改参数值来引起副作用。你可以通过声明所有虚拟参数为intent(in)来确保不会发生这种情况。如果需要修改参数，请使用子程序而不是函数。标准规定，必须将纯函数的所有虚拟参数声明为intent(in)。否则，符合标准的编译器将不会编译它（参见第6.6节和规则52）。以下是一个违反此规则的例程示例。它调用一个函数，该函数在其参数之一中返回一个值。以下是调用该函数的代码：

```
module Calc_mod
implicit none
private
public :: Calc_result , CALL_FOO1, CALL_FOO2, &
CALL_FUNC1, CALL_FUNC2, TERMINATE

integer , parameter :: CALL_FOO1 = 1, &
CALL_FOO2 = -1, CALL_FUNC1 = 1, &
CALL_FUNC2 = -1, TERMINATE = 0

contains
function Calc_result (i_state , a) &
result (return_value)
integer , intent (in out) :: i_state
real , intent (in) :: a
real :: return_value
real :: old_a
real , parameter :: EPS = 5.0 * tiny (1.0)

old_a = a
if (i_state == CALL_FOO1) then
return_value = Foo1 (a)
else if (i_state == CALL_FOO2) then
return_value = Foo2 (a)
end if

if (abs (old_a - return_value) < EPS) then
i_state = TERMINATE
else if ( (return_value > 0.0 .and. old_a > 0.0) &
.or. (return_value < 0.0 .and. old_a < 0.0))
then
i_state = CALL_FUNC2
else
i_state = CALL_FUNC1
end if
end function Calc_result
end module Calc_mod
...
```

```
use Calc_mod, only : Calc_result, CALL_FOO1, &
                     CALL_FOO2, CALL_FUNC1, CALL_FUNC2

integer , parameter :: NO_OF_VALS = 10
real    :: new_val, x(NO_OF_VALS)
integer :: i_flag , j_iter

x = 0.0
each_val: do j_iter = 1, NO_OF_VALS
    new_val = 0.0
    i_flag = CALL_FOO1

    make_val: do
        new_val = Calc_result (x(j_iter) , i_flag)
        select case (i_flag)
        case (CALL_FUNC1)
            x(j_iter) = Func1 (new_val)
            i_flag = CALL_FOO1
        case (CALL_FUNC2)
            x(j_iter) = Func2 (new_val)
            i_flag = CALL_FOO2
        case default
            exit each_val
        end select
    end do make_val
end do each_val
```

不应这样做。可以使用两种可能的方法来更改这一点：第一种是将函数Calc_result更改为子程序。其接口和调用将如下：

```
subroutine Calc_result (i_state , a, new_a)
    integer , intent (in out) :: i_state
    real   , intent (in)      :: a
    real   , intent (out)     :: new_a
end subroutine Calc_result
...
call Calc_result (i_state , x(j_iter) , new_val)
```

如果你希望保留使用函数调用（这非常适合与forall和where语句及构造一起使用），你可以定义一个包含返回值和标志的派生数据类型（参见规则59）：

```
type result_t
    real    :: new_a
    integer :: i_state
end type result_t
```

过程Calc_result的接口以及调用过程中的代码将如下：

```
function Calc_result (a) result (return_value)
  real, intent (in) :: a
  type (result_t) :: return_value
end function Calc_result
...
type (result_t) :: new_res
new_res = Calc_result (x(j_iter))
! branch based on the value returned in
! new_res%i_state
```

#### 52. 尽可能编写可以添加pure前缀的过程。

Fortran 95标准引入了可以附加到子程序的pure前缀（参见参考文献[42]）。附加到纯子程序的约束确保子程序不会产生副作用。它们通过要求所有函数虚拟参数的intent为intent(in)（参见规则51）；规定纯子程序不得对任何其作用域不是子程序本身的实体进行赋值（但可以通过host或use关联访问，无论是直接还是通过指针或带有指针分量的参数）；以及规定子程序不得执行任何外部输入/输出操作或stop操作来实现这一点。此外，标准还指出局部变量不应具有save属性（参见规则128）。（元素过程是纯过程的特殊情况（参见规则128）。）以下是一个计算两点之间距离的纯函数示例：

```
type point_t
  real :: x, y
end type point_t

pure function Calc_dist (pt1, pt2) &
  result (return_value)
  type (point_t), intent (in) :: pt1, pt2
  real (kind (pt1%x)) :: return_value

  return_value = sqrt ( (pt2%y - pt1%y) ** 2 + &
                        (pt2%x - pt1%x) ** 2 )
end function Calc_dist
```

许多编译器提供优化开关，可优化你的代码或允许其在多个处理器和具有多个处理核心的处理器上并行运行。pure属性可协助编译器完成此操作。这在forall语句和构造中尤其如此。在以下代码片段中，知道函数Calc_dist是纯函数将允许编译器将赋值分配给多个处理器或处理器核心。

```
integer, parameter :: NO_OF_POINTS = 20
type (point_t) :: pt_array(NO_OF_POINTS), base_point
real :: dists(NO_OF_POINTS)
```


integer :: i

forall (i = 1: ubound (pt%array , dim(1)) &
dists(i) = Calc%dist (base%point , pt%array(i)))

在 Fortran 2008 中，纯子程序在 **do concurrent** 构造中变得特别有用。该构造专为并行处理而设计，与 **forall** 类似：它专门允许程序以任意顺序执行循环，但增加了限制，其中之一是构造内的所有过程引用都必须指向纯过程（参见参考文献 [43] 和规则 168）。

Fortran 2008 标准引入了非纯子程序，放宽了它们必须为纯的限制。在如此定义的子程序中，允许输入和输出。在子程序规范中使用关键字 **impure**。

#### 53. 在指定带有意图 (out) 属性的派生类型虚拟参数时需谨慎。

如果在类型定义中初始化了派生类型分量，并且该类型的虚拟参数被指定为具有 **意图 (out)** 属性，则在进入过程时会初始化派生类型的非指针分量。相反，如果在分量定义中未指定此类初始化，则具有 **意图 (out)** 属性的虚拟参数的分量不会被初始化；在进入过程时它们将变为未定义。如果不小心，这两种情况都可能导致问题。

下面是构成投资组合程序一部分的两个模块和一个主程序，形式已大幅简化：

### 清单 6.2：程序 Intent_out_test

```
module Equity_mod
implicit none
private
public :: Calculate , Get_active , Get_quote , Print
type , public :: equity_t
! active: indicate if stock is volatile .
logical :: active = .false.
real :: current_price = 1.0
integer :: no_of_shares = 0
end type equity_t
interface Calculate
module procedure Calc_equity
end interface Calculate
interface Print
  module procedure Print_equity
end interface Print
contains
```

```
elemental function Calc_equity (this) &
  result (return_val)
  type (equity_t), intent (in) :: this
  real :: return_val

  return_val = this%current_price * this%no_of_shares
end function Calc_equity
```

```
elemental function Get_active (this) &
  result (return_val)
  type (equity_t), intent (in) :: this
  logical :: return_val

  return_val = this%active
end function Get_active
```

```
subroutine Get_quote (this)
  ! call code to obtain online quotation.
  ! set active true if no. of shares traded exceeds a
  ! threshold.

  type (equity_t), intent (out) :: this

  ! simplified code to show intent (out) problem
  this%active = .true.
  this%current_price = 10.0
end subroutine Get_quote
```

```
subroutine Print_equity (this)
  type (equity_t), intent (in) :: this

  write (*, "(A L1)") " Active is ", this%active
end subroutine Print_equity
end module Equity_mod
```

```
module Account_mod
  use equity_mod, only : Calculate, equity_t, Get_quote
  implicit none
  private
  public :: Calc_account, Get_quotes

  integer, parameter :: MAX_EQUITIES = 3

  type, public :: account_t
  type (equity_t) :: equities(MAX_EQUITIES)
  ! ... components with other account information
  end type account_t
contains
subroutine Calc_account (this)
! intent (out) causes problems.
type (account_t), intent (out) :: this
real :: temp_value
integer :: i_equity
do i_equity = 1, size (this%equities)
temp_value = Calculate (this%equities(i_equity) )
end do
end subroutine Calc_account
subroutine Get_quotes (this)
type (account_t), intent (in out) :: this
integer :: i_equity
do i_equity = 1, size (this%equities)
call Get_quote (this%equities(i_equity) )
end do
end subroutine Get_quotes
end module Account_mod
```

```
program Intent_out_test
use account_mod, only : account_t, Calc_account, &
Get_quotes
use Equity_mod, only : Get_active , Print
implicit none
type (account_t) :: account
integer :: i_equity
call Get_quotes (account)
do i_equity = 1, size (account%equities)
if (Get_active (account%equities(i_equity) ) ) &
call Print (account%equities(i_equity) )
end do
! does not work.
call Calc_account (account)
do i_equity = 1, size (account%equities)
if (Get_active (account%equities(i_equity) ) ) &
call Print (account%equities(i_equity) )
end do
end program Intent_out_test
```

在主程序中，对函数 Calculate 的引用后面的循环将无法正确工作。以下是程序的输出：

```
Active is T
Active is T
Active is T
```

仅显示第一个循环的值，而不显示第二个循环的值。罪魁祸首是 Account_mod 中子程序 Calc_account 的意图 (out)。该属性强制 account%equities 分量数组中所有元素的分量 active 获得其初始值 .false.。

程序员很可能很容易发现此错误，因为程序根本无法按要求运行。如果派生类型实体 t 的类型声明中未初始化分量 active，则可能发生更隐蔽的错误。在这种情况下，根据标准，在调用 Calculate 时分量 active 将变为未定义，你无法依赖它在第二组循环中保持正确值。但是，它很可能保留在 Get_quotes 中设置的值；编译器不会生成更改它的代码，因此子程序 Print 将按预期被调用。但这可能不适用于所有编译器，或者对于特定编译器，行为可能会根据设置的编译器选项而有所不同。避免此类问题的最简单方法是将虚拟参数的意图 (in out) 属性替换为意图 (out)（参见参考文献 [17] 和规则 86）。

#### 54. 在适当时，为虚拟参数指定 value 属性，以允许它们的值改变而不影响实际参数的值。

value 属性强制编译器按值传递实际参数，而不是像 Fortran 中通常所做的那样“仿佛按引用传递”。添加此功能的主要动机是为了与 C 互操作（参见第 14 章）。然而，此功能也可以有效地用于其他目的。以下代码是一个简单示例。它是将切削工具移动到零件的子程序的骨架。用于移动工具的是虚拟参数 inc，实际参数的值不应改变。这是通过使用 value 属性实现的。

```
module Tool_mod
use Error_codes_mod, only : SUCCESS, FAIL
use Part_mod, only : part_t
implicit none
private

type, public :: tool_t
   real :: location(3) = 0.0
   integer :: move_status = FAIL
contains
   procedure :: Move_tool_to_part
   procedure :: Move_tool
end type tool_t
contains

subroutine Move_tool_to_part (this, part, inc, tol, &
                               max_iters)
   class (tool_t), intent (in out) :: this
   type (part_t), intent (in)      :: part
   real, intent (in), value        :: inc(3)
   real, intent (in)               :: tol
   integer, intent (in)            :: max_iters

   ! iter <- iteration counter
   ! distance <- current distance of tool from the
   ! part tool <- working copy of this
   integer :: iter
   real :: distance(3)
   real :: hypot_sqrd, total_dist
   type (tool_t) :: tool

interface
   subroutine Change_inc (inc, distance)
      real, intent (in out), value :: inc(3)
      real, intent (in) :: distance(3)
   end subroutine Change_inc
end interface

tool%location = this%location
loop_to_solution: do iter = 1, max_iters
   call Move_tool (this, inc)

   distance = Calc_tool_part_distance (tool, part)
   hypot_sqrd = dot_product (distance, distance)
   total_dist = sqrt (hypot_sqrd)
   if (abs (total_dist) <= tol) then
      this%move_status = SUCCESS
      tool%location = tool%location
      exit loop_to_solution
   else if (iter >= max_iters) then
      this%move_status = FAIL
      exit loop_to_solution
   end if

call Change_inc (inc, distance)
end do loop_to_solution
end subroutine Move_tool_to_part
subroutine Move_tool (this, inc)
class (tool_t), intent (in out) :: this
real, intent (in) :: inc(3)
this%location = this%location + inc
end subroutine Move_tool
end module Tool_mod
```

#### 55. 注意关于具有指针或 target 属性的参数的特定标准规范。

使用具有指针或 target 属性的虚拟参数和实际参数可能会令人困惑。为了澄清它们的用法，此规则解释了当虚拟参数具有指针或 target 属性时的程序行为，而规则 56 详细说明了当它具有 target 属性时的行为。

解释首先分为两个主要部分：第一部分是虚拟参数具有指针属性的情况，第二部分是该属性仅分配给实际参数的情况。在多个情况下，标准为指针参数规定的行为也适用于可分配参数。文中已对此进行说明。简短的代码部分提供了示例。

#### 虚拟指针参数

如果子程序的一个或多个参数是指针或具有可分配属性，则必须为其提供显式接口。实际参数也必须是指针，且其所有非延迟类型参数和秩必须与虚拟参数的相一致。

在以下代码中，定义了一个参数化派生类型（参见规则 125）；声明了该类型的两个指针；并给出了两个子程序的接口，每个子程序都有两个此类型的虚拟指针参数。显式接口使用接口块指定。但是，通常更希望显式接口规范直接来自过程本身——要么与调用者位于同一模块中，要么通过从另一个模块“使用关联”获得。展示了对这些例程的三次调用，代码中的注释说明哪些是合法调用，哪些不是。

```
integer, parameter :: MAX_LEN = 100
type, public :: my_typ_t (arr_len)
integer, len :: arr_len = MAX_LEN
integer :: int_array(arr_len)
end type my_typ_t
! define three variables of type my_typ_t. one with a
! deferred type parameter and two without.
type (my_typ_t, arr_len=:), pointer :: def_var
```




```
type (my_typ_t, arr_len=50), pointer :: non_def.var_50
type (my_typ_t, arr_len=20), pointer :: non_def.var_20

interface
  subroutine Sub_a (arg_a1, arg_a2)
    import :: my_typ_t
    type (my_typ_t, arr_len=50), intent (in out), &
      pointer :: arg_a1
    type (my_typ_t, arr_len=), intent (in out), &
      pointer :: arg_a2
  end subroutine Sub_a
end interface
```

```
! this call is legal:
! the type parameter of the first actual argument
! is not deferred and it agrees with that of the dummy
! argument. the second actual argument has a deferred
! type parameter, as does the dummy argument.
call Sub_a (non_def.var_50, def.var)

! this call is illegal:
! the first actual argument has a deferred type
! parameter but the first dummy argument does not,
! and the second actual argument does not have a
! deferred type parameter but the second dummy
! argument does.
call Sub_a (def.var, non_def.var_50)

! this call is illegal:
! the non-deferred type parameter of the first
! actual argument does not agree with the type
! parameter of the first dummy argument.
call Sub_a (non_def.var_20, def.var)
```

当虚拟参数为指针时，必须注意其意图（intent），因为意图会影响行为，如接下来三个部分所述，分别涵盖 intent (out)、intent (in) 和 intent (in out)。

- intent (out)

如果虚拟参数具有此属性，则在调用过程时，实际参数的指针关联状态将变为未定义。过程完成后，实际参数的关联状态将获得虚拟参数在过程执行期间所具有的状态（参见规则 53）。调用时的行为是内存泄漏的潜在来源，即程序在未释放内存的情况下失去对内存的访问，因此在这种情况下必须谨慎。以下是带有此类虚拟参数的子程序接口：

```
! on invocation of this procedure, the actual
! argument associated with dummy argument
! int_arg1 acquires a status of undefined. To use
! it, the procedure first needs to allocate it
! (or it may be nullified).
interface
subroutine Sub_a (int_arg1)
integer, intent (out), pointer :: int_arg1(:)
end subroutine Sub_a
end interface
```

以下是包含对该过程调用的代码，它会导致内存泄漏。

```
integer :: int_ptr(:)
integer :: alloc_stat, num_elems
! allocate memory for the integer pointer
allocate (integer :: int_ptr(num_elems), &
stat = alloc_stat)
! If the allocation is successful, call Sub_a.
! access to the memory just allocated is lost.
if (alloc_stat == 0) call Sub_a (int_ptr)
```

将指针虚拟参数进行赋值，可以作为将指针作为函数结果返回的替代方案。例如，您可能有一个派生类型的链表，并希望在列表中创建一个新节点（类型 my_type_t 的定义未显示）。

```
type node_t
type (my_type_t) :: my_type_value
type (node_t), pointer :: next_node_ptr
end type node_t
```

```
subroutine Create_node (this, my_type_object)
type (node_t), intent (out), pointer :: this
type (my_type_t), intent (in) :: my_type_object
integer :: alloc_stat
! the nullified status of this on return
! indicates an error.
nullify (this)
! check values of the components of this;
! proceed if correct.
if (Check_components (my_type_object) == 0) then
allocate (node_t :: this, stat=alloc_stat)
if (alloc_stat == 0) then
this%my_type_value = my_type_object
else
! ... handle error condition
end if
end if
end subroutine Create_node
```

“悬空”指针是指在不直接使用指针本身的情况下释放了指针目标的结果。为了防止前一个调用过程中出现悬空指针，您需要确保与参数 this 对应的实际参数尚未与某个目标关联。（在 Create_node 中这样做已为时过晚，因为实际参数在进入时已获得未定义状态。）在本示例代码中，这是通过调用名为 Destroy 的过程（未显示）来完成的。

```
type (my_type_t) :: my_type_object
type (node_t), pointer :: new_node
nullify (new_node)
! code to set components of my_type_object.
! code that possibly could allocate , assign ,
! and use new_node.
if (associated (new_node) ) call Destroy (new_node)
call Create_node (new_node , my_type_object)
```

- intent (in)

过程在执行期间不能更改指针与其目标的关联。但是，它可以更改指针目标的值。以下是一个示例：

```
subroutine Calc_temp (this, temp_pointer)
type (temp_t), intent (in out) :: this
real , intent (in) , pointer :: temp_pointer
real , target :: local_target
! The following code is legal:
temp_pointer = 5.2
! but the following two lines of code are not:
nullify (temp_pointer)
temp_pointer => local_target
end subroutine Calc_temp
```

这不仅适用于为指针的虚拟参数，也适用于不是指针但具有指针分量的派生类型虚拟参数。

```
type, public :: element_t
   real, pointer :: intensity
end type element_t
```

```
subroutine Process_element (this)
   type (element_t), intent(in) :: this

   ! The following code is correct:
   if (associated (this%intensity) ) &
      !this%intensity = 0.0

   ! but this is not:
   if (associated (this%intensity) ) &
      nullify (this%intensity)
end subroutine Process_element
```

进一步的限制是，在调用过程时，如果对应的虚拟参数是带有 intent (in)（或 intent (in out)）的指针，则实际参数必须是指针，而不是返回指针的函数调用的结果。以下代码片段显示了两个调用的接口，随后是对该结果的非法引用：

```
interface
   function Clone_element (this) result (return_value)
      type (element_t), intent (in) :: this
      type (element_t), pointer :: return_value
   end function Clone_element
end interface
```

...

```
interface
   subroutine Assemble_element (this)
      type (element_t), pointer, intent (in out) :: this
   end subroutine Assemble_element
end interface
```

...

```
type (element_t) :: element_1

   ! illegal call!!
   call Assemble_element (Clone_element (element_1))
```

- intent (in out) 当指针虚拟参数的意图为 intent (in out) 时，虚拟参数的值和关联都可以更改。进入被调用子程序时，如果实际指针参数有目标，则虚拟指针参数将与实际指针参数的目标关联。如果虚拟指针在执行期间与不同的目标关联，则在控制返回到调用例程时，实际目标将与其关联。但是，如果虚拟参数与在退出时不再存在的局部目标关联，则必须小心。在这种情况下，当执行返回到调用例程时，实际参数为未定义。

以下程序演示了此工作原理。它包含一个带有两个 intent (in out) 指针参数的子程序的模块。其中，参数 i_arg_a 与具有 save 属性的模块变量关联。第二个虚拟参数 int_arg_b 与子程序局部且不具有此属性的变量关联。以下主程序中的代码显示了对子程序 Point_arg 的调用。代码中嵌入的注释指出了程序行为。

### 清单 6.3：程序 Point_intent_in_out

```
module Proc_mod
implicit none
private
public :: Point_arg

integer , target , save :: module_saved_int
contains
subroutine Point_arg ( i_arg_a , int_arg_b )
integer , intent ( in out ), pointer :: i_arg_a
integer , intent ( in out ), pointer :: int_arg_b

integer , target :: local_non_saved_int

module_saved_int = 50
local_non_saved_int = 60
i_arg_a => module_saved_int
int_arg_b => local_non_saved_int
end subroutine Point_arg
end module Proc_mod

program Point_intent_in_out
use Proc_mod, only : Point_arg
implicit none

integer , target :: int_a , int_b
integer , pointer :: int_point_a , int_point_b

int_a = 5
int_b = 8
```




int_point_a => int_a
int_point_b => int_b
call Point_arg (int_point_a , int_point_b)
! int_point_a 现在与保存的模块关联
! 变量 module_saved_int 在模块 proc_mod 中。
! 其值为 50（int_a 的值仍为 5）。
if (associated (int_point_a )) print *, &
    "int_point_a = ", int_point_b
! 尽管 int_point_b 看起来已关联，
! 但其目标未定义；对它的任何引用都是
! 非法的。
if (associated (int_point_b )) print *, &
    "int_point_b = ", int_point_b
end program Point_intent_in_out

使用 Numerical Algorithm Group 编译器 5.3 版构建此程序时，执行该程序的结果如下：

```
int_point_a: 50
Runtime Error: point_intent_in_out.P.f90, line 42: Dangling
pointer INT_POINT_B used as argument to intrinsic function
ASSOCIATED Target was RETURNed from procedure
PROC_MOD::POINT_ARG
Program terminated by fatal error
```

### 实际指针参数

即使虚拟参数不是指针，实际参数也可以是指针。在这种情况下，在过程引用之前必须分配实际参数；您可以将其视为关联目标是实际参数而非指针。（如果虚拟参数也没有可分配属性，则具有可分配属性的实际参数也必须分配。）在以下代码中，对 Sub_a 的两次调用对 int_ptr 和 int_targ 的值有相同的影响；两者均可使用。

```
integer, pointer :: int_ptr
integer, target :: int_targ

interface Sub_a (int_arg)
    integer, intent(in out) :: int_arg
end interface Sub_a
```

```
int_targ = 5.2
int_ptr => int_targ

! 以下两次调用中的任意一次均可进行。
call Sub_a (int_ptr)
call Sub_a (int_targ)
```

#### 规则 56

请注意关于具有 target 属性的参数的特定标准规范；不要依赖与具有此属性的虚拟参数关联的指针来保留其值或关联状态。

此规则解释了当虚拟参数、实际参数或两者都具有 target 属性时程序的行为（参见规则 55）。

如果一个或多个虚拟参数是 target，则必须提供带有子程序的显式接口。与虚拟指针参数不同，对应于虚拟 target 参数的实际参数可以是指针也可以不是，可以是 target 也可以不是。此外，实际参数可以是 target，即使其对应的虚拟参数不是。

当实际参数和虚拟参数都是 target 时，理解与它们指针关联的指针的行为非常重要。以下各节将解释这一点。在每一节中，都假设虚拟参数具有 target 属性；每一节都根据实际参数或虚拟参数的特征讨论行为。所有情况中共同的一种行为是，当虚拟参数同时具有 value 属性和 target 属性时。在这种情况下，任何分配给虚拟参数的指针在程序执行退出被调用过程时都会变为未定义。在以下例程中，指针 int_point_a 在过程退出时变为未定义（参见规则 54）。

```
subroutine Targ_a (int_targ)
    integer, intent(in out), target, value :: int_targ
    integer, pointer :: int_point

...
int_point_a => int_targ
end subroutine Targ_a
```

#### 实际参数：既不是指针也不是目标

如果一个实体既不是 target 也不是 pointer，则没有指针可以与其关联。标准明确规定，如果在被引用的子程序中任何指针与虚拟 target 参数关联，则在返回到调用例程时它们会变为未定义；它们不能与实际参数关联（参见参考文献 [39]）。无论虚拟参数的 intent 如何，以及任何与 target 参数关联的指针是否具有 save 属性，此情况均成立。此行为与上述虚拟参数被赋予 value 属性时的行为相同。

以下骨架代码显示了一个带有子程序 Sub_a 的模块，该子程序有一个 target 整型参数。调用时，它将作用域为整个模块的指针与其关联。该指针由模块中的另外两个子程序引用。当程序退出 Sub_a 时，模块 Sample_mod 中的指针 data_ptr 变为未定义，因为变量 int_1（实际参数）不是 target。

```
```
```fortran
Sample_mod
implicit none
public
public :: Sub_a

integer, pointer, save :: data_ptr

contains

subroutine Sub_a (i_targ)
integer, intent(in out), target :: i_targ
...
data_ptr => i_targ

call Sub_b()
call Sub_c()
end subroutine Sub_a

subroutine Sub_b()
! code that accesses data_ptr
end subroutine Sub_b

subroutine Sub_c()
! code that accesses data_ptr
end subroutine Sub_c
end module Sample_mod
```
```

以下是调用 Sub_a 的代码：

```
```fortran
...
use Sample_mod
implicit none
integer :: i
integer, parameter :: ARR_SIZE = 1000
...
integer :: int_1(ARR_SIZE)
int_1 = [(i, i=1, size(int_1))]
call Sub_a(i=1)
```
```

#### 实际参数：目标

就与实际参数关联的指针和与虚拟参数关联的指针而言，当两个参数都具有 target 属性时，这种情况对程序员来说最为困难。可能性如下：

- 虚拟参数是标量或假定形状数组

调用过程时，与 target 实际参数关联的指针会与 target 虚拟参数关联。当控制返回到调用过程时，任何与 target 虚拟参数关联的指针都会与实际 target 参数关联，但前提是这些指针在被调用子程序完成时不会变为未定义（例如，局部于子程序且没有 save 属性的指针）。

以下是带有标量和假定形状 target 虚拟参数的子程序接口。其中任何与虚拟参数关联且不变为未定义的指针都会与实际 target 参数关联。

```
interface
  subroutine Targ_b (scalar_targ, assume_shape_targ)
    integer, intent(in out), target :: scalar_targ
    integer, intent(in out), target :: &
      assume_shape_targ(:)
  end subroutine Targ_b
end interface
```

如果实际参数是带有向量下标的数组截面，则上述内容均不适用。在这种情况下，标准规定，任何与 target 虚拟参数关联的指针在子程序退出时都会变为未定义。以下代码显示一个示例：

```
integer :: vect_sub(3)
integer :: array_1(100, 100)

interface
  subroutine Sub_a (int_targ)
    integer, intent(in), target :: int_targ(:)
  end subroutine Sub_a
end interface
```

```
vect_sub = [10, 20, 30]
  ! 如果任何指针与子程序 Sub_a 中的虚拟参数
  ! int_targ 关联，则在以下调用退出后它们将变为
  ! 未定义。
  call Sub_a (array_1(: vect_sub))
```

- 虚拟参数是显式形状数组或假定大小数组

标准规定，在这种情况下，与实际参数关联的指针是否与 target 虚拟参数关联取决于处理器，并且，从子程序返回时，任何与 target 虚拟参数关联的指针的关联状态也取决于处理器。这里所示子程序接口中的两个参数均属此情况。

```
interface
  subroutine Target_a (exp_targ, assume_size_targ, &
    targ_a_size)
    integer, intent(in out), target :: &
      exp_targ(20, 40)
    integer, intent(in out), target ::
      assume_size_targ(targ_a_size, *)
    integer, intent(in) :: targ_a_size
  end subroutine Target_a
end interface
```

先前针对标量或假定形状 target 虚拟参数所提及的关于带有向量下标的数组截面实际参数的相同限制也适用于此：任何与它们指针关联的指针在退出时都会变为未定义。

当存在一个不是 target 的虚拟参数，它与一个是 target 的实际参数关联，并且该虚拟参数又作为实际参数传递给一个其虚拟参数具有 target 属性的例程时，会出现进一步的复杂情况。以下所示即为这种情况：

```
subroutine Targ_a
integer, target :: targ
...
call Sub_b(targ)
end subroutine Targ_a
```

```
subroutine Sub_b (int_arg_b)
integer, intent(in out) :: int_arg_b
...
call Targ_c(int_arg_b)
end subroutine Sub_b
```

```
subroutine Targ_c (targ_arg_c)
integer, intent(in out), target :: targ_arg_c
integer, pointer :: int_point_c
...
int_point_c => targ_arg_c
end subroutine Targ_c
```

标准规定，子程序 Targ_c 中的 int_point_c 与子程序 Targ_a 中的变量 targ_a 的关联取决于处理器。

如此众多的可能性使得与具有 target 属性的虚拟参数关联的指针的使用变得有问题。以下代码演示了潜在困难之一。这一点尤其糟糕，因为在某些情况下，一次调用的行为取决于前一次调用的参数特征。

```
module Proc_mod
implicit none
```



private

public :: Target_arg

! saved_int_ptr has the save attribute because
! it is initialized in its declaration;
! non_saved_int_ptr does not.
! Fortran 2008 stipulates that module variables
! have the save attribute.
integer, pointer :: saved_int_ptr => null()
integer, pointer :: non_saved_int_ptr
contains
subroutine Target_arg (i_targ)
integer, intent (in out), target :: i_targ
! loc_saved_ptr has the save attribute because
! it is initialized in its declaration;
! loc_non_saved_ptr does not.
integer, pointer :: loc_saved_ptr => null()
integer, pointer :: loc_non_saved_ptr
! In the first call to Target_arg, these
! references to the intrinsic function
! associated will work because both
! loc_saved_ptr and saved_int_ptr are
! initialized in the declarations as nullified.
! On subsequent calls, the references will not
! work if the actual argument of the most recent
! call did not have the target attribute.
if (associated (loc_saved_ptr)) then
print *, "loc_saved_ptr is ", loc_saved_ptr
else
print *, "loc_saved_ptr is not associated"
end if
if (associated (saved_int_ptr)) then
print *, "saved_int_ptr is ", loc_saved_ptr
else
print *, "saved_int_ptr is not associated"
end if
! this call to intrinsic function associated
! will always cause a problem. The variable
! loc_non_saved_ptr has a processor-dependent
! state on entry and, therefore, its use is
! unreliable.
if (associated (loc_non_saved_ptr)) then
  print *, "loc_non_saved_ptr is ", &
  loc_non_saved_ptr
else
  print *, "loc_non_saved_ptr is not associated"
end if

! this reference to associated will cause a
! problem in the first call to Target_arg
! because it is not initialized in its
! declaration.

! variable non_saved_int_ptr does not possess
! the save attribute, but it is a module
! variable.
! Subsequent calls to associated will cause
! a problem if it becomes undefined, by,
! for example, going out of scope, or if
! the actual argument in the most recent
! call did not possess the target
! attribute.

if (associated (non_saved_int_ptr)) then
  print *, "non_saved_int_ptr is ", loc_saved_ptr
else
  print *, "non_saved_int_ptr is not associated"
end if

saved_int_ptr => i_targ
non_saved_int_ptr => i_targ

i_targ = 98

loc_saved_ptr => i_targ
loc_non_saved_ptr => i_targ
end subroutine Target_arg
end module Proc_mod

#### 57. 始终按以下顺序放置子程序参数：传递参数、intent (in out) 参数、intent (in) 参数、intent (out) 参数、可选参数。

默认情况下，过程指针分量和类型绑定过程的第一个参数都是一个类的对象。传递的实际参数必须是该类的类型之一，可以是基类型或从其扩展的类型（参见规则 149）。因此，将此类参数尽可能放在第一位是合理的（参见规则 152）。以下是结构梁模块的部分代码：

```
module Beam_mod
type beam_t
... components describing geometry, structural
... properties, material, etc.
contains
procedure :: Compute_deflection
end type beam_t
```

```
subroutine Compute_deflection (this, load, deflection)
class (beam_t), intent (in) :: this
type (load_t), intent (in) :: load
type (deflection_t), intent (out) :: deflection
! ...code to compute beam deflection.
end subroutine Compute_deflection
end module Beam_mod
```

第一个参数 this 默认具有传递属性。类型绑定过程 Compute_deflection 的调用方式如下所示代码：

```
type (beam_t) :: a_beam
type (load_t) :: load_1
type (deflection_t) :: deflection_1
call a_beam%Compute_deflection (load_1, deflection_1)
```

关于将可选参数放在末尾，带有一个可选参数的子程序接口如下：

```
subroutine Put_a (r_arg, i_arg1, i_arg_op)
real, intent (in out) :: r_arg
integer, intent (in) :: i_arg1
integer, intent (in), optional :: i_arg_op
end subroutine Put_a
```

对该子程序的调用（无论是否带有可选参数）将如下所示：

```
integer :: int1, int2
real :: real1
call Put_a (real1, int1)
...
call Put_a (r_arg=real1, i_arg1=int1, i_arg_op=int2)
```

如果在程序开发过程中需要向参数列表添加可选参数，应将其添加到末尾。这样，只有需要传递新参数的调用才需要修改。

```
subroutine Put_a (r_arg, i_arg1, i_arg_op, k_arg_op)
real, intent (in out) :: r_arg
integer, intent (in) :: i_arg1
integer, intent (in), optional :: i_arg_op, k_arg_op
end subroutine Put_a
```

! a new call to Put_a
call Put_a (r_arg=real1, i_arg1=int1, k_arg_op=int3)

! an old call to Put_a, which still works
call Put_a (real1, int1)

请注意，如果在所有过程调用中始终对所有可选参数使用关键字，则新的可选参数可以放置在非可选参数之后的任何位置。但是，如果存在不使用关键字的情况，则实际参数可能会被错误地传递给非预期的虚拟参数。如果之前的新调用未使用关键字编写，则参数 int3 会错误地传递给虚拟参数 i_arg_op：

```
call Put_a (real1, int1, int3)
```

以下代码片段摘自地球系统建模框架（ESMF）（参见参考文献 [23]），展示了一种可帮助避免此问题的技术。第一段代码显示了在实用模块中定义的具有公共访问权限的派生类型：

```
module ESMF_UtilMod
...
! define a derived type of public access
type ESMF_KeywordEnforcer
    private :: quiet
    integer :: keyword
end type ESMF_KeywordEnforcer
...
end module ESMF_UtilMod
```

在所有包含可选参数的子程序中，此类型的一个虚拟参数将必需参数与可选参数分隔开。下一段展示了此类子程序的接口：

```
use ESMF_UtilMod
...
subroutine ESMF_FieldRedistStore (srcField, dstField, &
    routehandle, factor, keywordEnforcer, &
    srcToDstTransposeMap, rc)
```

```
! input arguments
type (ESMF_Field), intent (in) :: srcField
type (ESMF_Field), intent (inout) :: dstField
type (ESMF_RouteHandle), intent (inout) ::
    routehandle
integer (ESMF_KIND_14), intent (in) :: factor
```

```
! must use keywords below
type (ESMF_KeywordEnforcer), optional :: &
    keywordEnforcer
integer, intent (in), optional :: &
    srcToDstTransposeMap (:)
integer, intent (out), optional :: rc
end subroutine ESMF_FieldRedistStore
```

尽管可以声明并传递 ESMF_KeywordEnforcer 类型的变量给此例程（因为该类型具有公共属性），但作为政策，从不这样做，因此，必须对接口中 keywordEnforcer 参数之后的所有参数使用关键字。以下是其中一个调用示例：

```
call ESMF_FieldRedistStore (src_field, dst_field, &
    route_handle, factor, &
    srcToDstTransposeMap = transpose_map, rc = rc_out)
```

#### 58. 为所有具有可选属性的虚拟参数分配默认值。

与使用内置过程 present 来测试子程序是否存在具有 intent (in) 或 intent (in out) 属性的可选参数不同，应声明一个与其类型和种类兼容的局部变量。然后，在过程开始时，如果可选参数存在则赋予其值，否则赋予默认值，并在例程的其余部分使用该局部变量代替。

```
function Calc_val (this, arg_1, o_flg_1) &
    result (ret_val)
    type (object_t), intent (in) :: this
    real,
        intent (in) :: arg_1
    integer,
        intent (in), optional :: o_flg_1
    real :: ret_val
    integer (kind (o_flg_1)), parameter :: &
        DEFAULT_FLAG_1 = 0
    integer (kind (o_flg_1)) :: local_flag_1
    if (present (o_flg_1)) then
        local_flag_1 = o_flg_1
    else
        local_flag_1 = DEFAULT_FLAG_1
    end if
    !... code that may use local_flag_1
end function Calc_val
```

如果这是一个子程序而不是函数，并且参数 o_flg_1 的意图被赋予 in out 而不是 in，则还需要测试



为其在函数退出时的存在性，并将其值设置为局部变量，如下文针对 intent (out) 情况所解释。

对于可选的 intent (out) 虚拟参数，在子程序开始时声明一个局部变量并将其设置为默认值。在派生类型对象的情况下，可以使用组件初始化来自动执行此操作。在整个过程中根据需要设置局部变量，然后在程序退出时设置可选参数（如果存在）（参见规则 127）。

```
subroutine Sub_a (this, arg1, error_flag)
  type (object_t), intent (in out) :: this
  real, intent (in) :: arg1
  intent (out), optional :: error_flag
  integer, parameter :: DEFAULT_ERROR_FLAG = 0
  integer :: local_error_flag
  local_error_flag = DEFAULT_ERROR_FLAG
  ... code that may set local_error_flag
  if (present (error_flag)) &
    error_flag = local_error_flag
end subroutine Sub_a
```

#### 59. 通过将参数放置在派生类型中来减少长参数列表。

在 Fortran 90 引入派生类型之前，你经常会看到参数列表很长的过程。这使得它们难以维护和测试。随着需要维护的新信息出现，必须向每个相关例程添加额外参数——这是一项乏味且容易出错的工作。或者，可能会使用公用块，但这也对可测试性和可重用性产生了负面影响。当派生类型对象在过程之间传递时，可以在派生类型对象中包含额外信息，而无需修改传递该对象的过程。

下面是图形内核系统（GKS）中子程序 GSV（SET VIEWPORT）的接口，作为一个简单示例。Fortran 语言绑定是针对 FORTRAN 77 的（参见参考文献 [34]）。

```
SUBROUTINE GSV (TRNUM, XMIN, XMAX, YMIN, YMAX)
INTEGER TRNUM
REAL XMIN, XMAX, YMIN, YMAX
END
```

参数 TRNUM 是变换编号，参数 XMIN、XMAX、YMIN 和 YMAX 是归一化设备坐标中的视口限制。它们都是输入参数。在 C 语言绑定的 GKS 规范中，相同函数的原型为：

```
void gset_vp (Gint tran_num, const Glimit *vp);
```

其中 Glimit 定义如下：

```
typedef struct {
  Gfloat xmin;
  Gfloat xmax;
  Gfloat ymin;
  Gfloat ymax;
} Glimit;
```

（参见参考文献 [36]。）

如果你正在编写 GKS 的 Fortran 2003 版本，你很可能会使用派生类型来模仿 C 结构体，并为该例程创建一个新接口：

```
type glimit_t
  real :: xmin, xmax, ymin, ymax
end type glimit_t
...
```

```
subroutine GKS_svp (trnum, vp)
  integer (kind=g_int), intent (in) :: trnum
  type (glimit_t), intent (in) :: vp
end subroutine GKS_svp
```

在适当的地方，以这种方式组织所有过程的参数。当参数是数组时，此规则尤其相关。例如，如果 FORTRAN 77 中的原始接口是这样写的：

```
SUBROUTINE GSVP (TRNUM, XLIM, YLIM)
  INTEGER TRNUM
  REAL XLIM(2), YLIM(2)
END
```

按原样编写的子程序不能加上 elemental 前缀（尽管可以将其设为 pure）。但是，当使用派生类型 glimit_t 的参数 vp 重写它时，它可以是一个 elemental 例程，因为所有参数都是标量（参见规则 128）。

#### 60. 在所有对子程序的调用中，对所有可选参数使用 dummy-argument-name = actual-argument-name 形式。

对所有可选参数使用关键字可以清楚地区分必需参数和可选参数。然而，严格来说，可选参数只在两种情况下需要关键字：在过程引用中，如果未将可选参数按符合过程接口的顺序排列；或者在调用时跳过了一些可选参数。在以下示例中，对子程序 Calc_energy 的第一个调用需要关键字，因为可选实际参数顺序不正确；第二个调用需要关键字，因为跳过了第一个可选虚拟参数 o_flg_1，即没有相应的实际参数。第三个调用不需要关键字；它们被包含在内以区分必需参数和可选参数（参见规则 57）。

```
subroutine Calc_energy (this, arg_1, arg_2, o_flg_1, &
    op_err_2)
    type(object_t), intent (in out) :: this
    real, intent (in) :: arg_1
    real, intent (out) :: arg_2
    integer, intent (in), optional :: o_flg_1
    integer, intent (out), optional :: op_err_2
end subroutine Calc_energy
```

```
call Calc_energy (a_object, in_arg, out_arg, &
    op_err_2=err_ind, o_flg_1=switch)
```

```
call Calc_energy (a_object, in_arg, out_arg, &
    op_err_2=err_ind)
```

```
call Calc_energy (a_object, in_arg, out_arg, &
    o_flg_1=switch, op_err_2=err_ind)
```

使用关键字还带来一些额外的好处：它们增强了代码的清晰度；当你为虚拟参数选择良好的名称时，读者可以快速确定将各种变量传递给过程的目的。使用关键字还迫使编译器查找被调用例程的显式接口，当存在可选参数时，标准要求如此。接口的可用性可以通过其他模块中公共过程的 use 关联，通过指向外部子程序的显式接口块，或通过与唯一目的是提供接口信息的模块进行 use 关联来实现（参见规则 48）。

最后，随着过程随时间添加参数，关键字可以防止你意外地将实际参数传递给非预期的虚拟参数。考虑到这一点，对于外部子程序的引用（但不一定是模块过程），你可能希望采用一条更严格的规则：始终为参数指定关键字，无论它们是否可选，从而迫使编译器要求访问显式接口。

#### 61. 在子程序中将假定形状数组用作虚拟数组参数。

Fortran 90 标准（参见参考文献 [40]）引入了假定形状数组，作为向子程序传递不同形状数组的新方法，改进并取代了显式形状数组和假定大小数组。传递数组的首选方法是使用这些假定形状数组。对于具有假定形状数组虚拟参数的子程序，必须提供显式接口。它们必须是带有 public 属性的模块子程序，或者必须为调用例程提供接口块。这些假定形状数组有助于防止在使用旧式数组传递方法时，当实际数组形状与虚拟参数数组边界不匹配而导致的数组违规。但是，你应该注意，在与大小未指定的 C 数组进行互操作时，需要使用假定大小数组（参见第 14 章）。以下是一个带有假定大小数组虚拟参数的子程序示例：

```
subroutine Process_array (array_dum)
    real, intent (in out) :: array_dum(:, :)
    ...
end subroutine Process_array
```

在这种情况下，任何默认内在类型 real 的秩 2 数组都可以传递给子程序 Process_array，虚拟数组的形状将采用实际数组参数的形状。例如：

```
real :: array_act_1(15, 22)
...
call Process_array (array_act_1)
```

请注意，如果出于某种原因，你需要在被调用子程序中保持实际数组参数的下界和上界，则可以在被调用子程序中显式指定下界，或将其作为参数传递给它。否则，它默认为 1。例如，在此调用中：

```
real :: array_act_2(-15: 15, 22)
...
call Process_array (array_act_2, lbound(array_act_2, &
    dim=1))
```

array_dum 的第一维下界和上界将分别为 1 和 31。但是，如果 Process_array 的接口及其调用按此处所示进行修改，则 array_dum 的第一维下界和上界将分别为 -15 和 15（参见规则 84）。





#### 62. 使用假定长度或推迟长度可分配字符型虚拟参数

传递字符参数时，使用允许可变长度字符串的两种方法之一远比声明一个“足够大”的固定长度值要好。一种方法是为内在类型为字符的子程序声明假定长度参数，如本示例所示：

```
subroutine Process_array (string)
  character (len=*), intent (in) :: string
```

这样做时，任何长度（包括长度为 0）的实际字符参数都可以传递给子程序，虚拟参数将采用实际参数的长度。在子程序中，如有必要，可以将虚拟参数传递给所有内在字符函数。如有需要，可使用内在函数 len 来确定虚拟参数字符变量的长度。

另一种可能性是为参数指定可分配属性，并使用推迟长度参数规范 len=。在这种情况下，字符串长度可以在例程内通过使用 allocate 语句或赋值来更改。与任何可分配参数一样，调用过程中的实际参数也必须具有可分配属性：

```
subroutine Process_array (str)
  character (len=:), intent (in out), allocatable :: str
  ...
  str = "Fortran"
  ! If not previously allocated with an allocate
  ! statement, str now has a length of 7.
  deallocate (str)
  allocate (character(5) :: str)
  ! str now has a length of 5.
```

### 6.4 参数验证

#### 63. 在过程开头提供简单的运行时参数检查

使用显式接口可提供大量编译时检查，以确保以正确数量和类型的实际参数调用过程。然而，过程仍可能以错误的方式被调用。这些情况包括但不限于：传递大小不兼容的数组、提供错误的参数值、指定不兼容的可选参数等。在过程入口处执行简单的参数检查，可确保参数有效。

在数组大小方面，大多数 Fortran 编译器都提供检查数组边界的选项。这是调试代码的非常有用的选项，但会显著减慢生产代码的运行速度。在过程开头进行一次快速测试通常就足够了，并且可以提供更针对特定问题的错误消息。

作为参数验证的示例，以下代码实现了带可选工作数组的快速傅里叶变换（FFT）。它检查 direction 参数的有效性。如果调用者提供工作数组以避免分配和释放内部工作空间的开销，则该数组必须具有特定的最小大小。代码包含一个执行速度快的简单检查，并将立即检测到问题（*Cmnt-1）。

#### 清单 6.4：程序 Arg_par.test

```
module FFT_mod
implicit none
private
public :: FFT_ALLOC_ERR, FFT_BAD_WRKSPACE, &
FFT_SUCCESS, FFT_UNKNOWN_DIR, FFT_1d
enum, bind(C)
enumerator :: FFT_SUCCESS = 0, FFT_UNKNOWN_DIR, &
FFT_BAD_WRKSPACE, FFT_ALLOC_ERR
end enum
contains
subroutine FFT_1d (sig_data, direction, &
work, ret_stat)
complex, intent(in out) :: sig_data()
character(*), intent(in) :: direction
real, intent(in), optional, target :: work(:)
integer, intent(out), optional :: ret_stat
integer :: alloc_stat, min_size, i_exit, err_flg
real, allocatable, target :: work_local(:)
real, pointer :: workp()
integer, parameter :: MAX_FACTORS = 256
err_flg = FFT_SUCCESS
! Single-pass loop provides structured error exit
! (Alternative: use F2008 checks: block statement)
checks: do i_exit = 1, 1
! *Cmnt-1: Check arguments for sanity.
select case (direction)
case ('forward', 'FORWARD', 'reverse', 'REVERSE')
case default
print *, "invalid direction"
err_flg = FFT_UNKNOWN_DIR
exit checks
end select

min_size = 2 * size (sig_data) + MAX_FACTORS
if (present (work)) then
if (size (work) >= min_size) then
workp => work
else
err_flg = FFT_BAD_WRKSPACE
print *, "insufficient workspace"
exit checks
end if
else
allocate (real :: work_local(min_size), &
stat=alloc_stat)
if (alloc_stat == 0) then
workp => work_local
else
err_flg = FFT_ALLOC_ERR
print *, "allocation problem"
exit checks
end if
end if
end if
! (Alternative: use F2008 end block checks
! statement)
end do checks

if (err_flg /= FFT_SUCCESS) then
if (present (ret_stat)) then
ret_stat = err_flg
return
else
stop 1
end if
end if

! compute FFT using workp for scratch space.
print *, "Computing FFT"
end subroutine FFT_1d
end module FFT_mod
```

```
program Arg_par_test
use FFT_mod, only : FFT_1d
implicit none
integer, parameter :: ARR_SIZ = 3, &
WORKSPACE_SIZE = 300
complex :: dat_arr(ARR_SIZ)
real :: work_space(WORKSPACE_SIZE)
integer :: call_stat
dat_arr = [(2.0, 3.0), (3.0, 4.0), (4.0, 5.0)]
call FFT_1d (dat_arr, "forward", work_space, &
call_stat)
call FFT_1d (dat_arr, "backward", work_space, &
call_stat)
end program Arg_par_test
```

运行此程序的结果为：

```
Computing FFT
invalid direction
```

#### 64. 创建私有“参数形参”类型以更好地进行有效值的编译时检查

创建私有派生类型专门用于提供更好的编译时诊断并避免编写运行时有效性检查，这通常很有用。这种情况的一个例子是：过程有一个虚拟参数，用于指示需要执行几个选项中的哪一个。我们在规则 63（即 FFT 示例）中见过这种情况，涉及参数 direction。

为防止调用者输入错误的参数值，派生类型本身被设为私有，但该类型的命名常量可以是公有的。例程的调用者使用过程合法的参数化值。由于类型本身是私有的，调用者无法定义参数的新变体。

使用规则 63 中的程序，如果向模块 FFT_mod 添加以下代码，则可以完全消除第一个参数检查（*Cmnt-1）：

```
integer, parameter :: LEN_DIRECTION = 7
type FFT_dir_t
character(len=LEN_DIRECTION) :: direction
end type FFT_dir_t
```

```
type (FFT_dir_t), public, parameter :: &
DIR_FOR = FFT_dir_t ("FORWARD") , &
DIR_REV = FFT_dir_t ("REVERSE")
```

主程序 Arg_par_test 改写如下：

```
program Arg_par_test
   use FFT_mod, only : DIR_FORWARD, DIR_REVERSE, FFT_1d
   implicit none

   integer, parameter :: ARR_SIZ = 3, &
                        WORKSPACE_SIZE = 300

   complex :: dat_arr(ARR_SIZ)
   real    :: work_space(WORKSPACE_SIZE)
   integer :: call_stat

   dat_arr = [(2.0, 3.0), (3.0, 4.0), (4.0, 5.0)]
   call FFT_1d (dat_arr, DIR_FORWARD, work_space, &
                call_stat)
end program Arg_par_test
```

任何对子程序 FFT_1d 的调用，如果其第二个实际参数不是 use 语句中提供的命名常量之一，编译器都会将其标记为错误，而不是要求在运行时检测（另请参见程序 Type_bound.demo 中的 *Cmnt-1，清单 A.1）。

### 6.5 递归过程设计

递归过程（参见参考文献 [66]）类似于数学归纳法。在数学归纳法中，定义了易于指定的初始情况的结果。然后，对于较大的问题，定义一条规则将问题分解为两部分——一个简单情况和一个较小的剩余问题。后一条规则被反复应用，直到问题结束。

在递归过程中，遵循类似于数学归纳法的步骤；然而，步骤也可以逆向应用。可以反复应用该规则，直到找到简单的结束情况，并且在过程展开自身时可以执行额外步骤。

在使用比简单数组更复杂的数据结构（如列表和树）时，通常使用递归在处理元素的同时遍历结构。通过抽象掉一些本地数据管理并专注于解决问题所需的步骤，可以实现清晰度（另请参见清单 A.2 中程序 Unlimited_demo 的 *Cmnt-1）。

#### 65. 编写递归过程，使其有开头、中间和结尾

以下代码说明了编写简单阶乘函数的一种方法。函数 Factorial 为调用者提供公共接口，并执行



对错误输入进行合理性检查。然后它调用私有函数 Factorial_worker 来应用规则解决问题。

```
module Math_function_mod
implicit none
private
public :: Factorial
contains
function Factorial (n) result (res)
integer, intent(in) :: n
integer :: res
! Initial sanity check.
if (n <= 0) then
res = 0
return
else
res = Factorial_worker (n)
end if
end function Factorial
```

在工作子程序中，会进行一次测试，以确定是否到了终止递归并展开其实例的时候，或者是否应应用规则并再次调用自身。

```
recursive function Factorial_worker (n) result (res)
! Worker function implements the recursive
! algorithm
integer, intent(in) :: n
integer :: res
! Define the processing step for this case,
! also identify case that ends the recursion.
if (n == 1) then
res = 1
else
res = n * Factorial_worker (n-1)
end if
end function Factorial_worker
end module Math_function_mod
```

#### 66. 使用递归简化局部作用域数据。

递归过程的每次调用都会提供一组全新的自动数据对象。这使得处理步骤得以简化，因为存储管理在很大程度上可以自动化。在原本可能需要声明和分配数组或执行其他数据管理任务的代码中，使用递归时，这部分工作大多可以作为过程调用机制的一部分自动完成。

一个示例是读取包含未知数量数据的文件。这里描述的程序使用递归来创建链表以存储数据。

```
type data_list_t
   character(len=:), allocatable :: data_string
   type (data_list_t), pointer :: next => null()
end type data_list_t
...
contains
subroutine Read_file_list (this, unit_num)
   type(data_list_t), intent(in out) :: this
   integer, intent(in) :: unit_num
   logical :: is_opened
   logical :: i_am_last
   inquire (unit_num, opened=is_opened)
   if (.not. is_opened) then
      this%next => null()
      return
   else
      call Read_worker (this, unit_num, i_am_last)
   end if
end subroutine Read_file_list
recursive subroutine Read_worker (this, unit_num, &
   i_am_last)
   type (data_list_t), intent (in out) :: this
   integer, intent (in) :: unit_num
   logical, intent (out) :: i_am_last
   integer, parameter :: MAX_DATA_LENGTH = 80
   integer :: alloc_stat, iorerr, i_one_pass
   character(MAX_DATA_LENGTH), save :: data_string
   ! (F2008 Alternative: use routine : block statement)
   routine: do i_one_pass = 1, 1
      i_am_last = false.
      read (unit_num, '(a)', iostat=iorerr) data_string
      if (iorerr /= 0) then
         i_am_last = true.
         exit routine
      else
         this%data_string = data_string
      end if
      allocate (data_list_t :: this%next, &
         stat=alloc_stat)
      if (alloc_stat /= 0) then
         i_am_last = true.
         exit routine
      end if
      call Read_worker (this%next, unit_num, i_am_last)
      if (i_am_last) then
         deallocate (this%next, stat=alloc_stat)
         this%next => null()
      end if
      ! (F2008 Alternative : end block routine statement)
   end do routine
end subroutine Read_worker
```

不需要为 data_string 的每个实例准备单独的副本：一旦它被赋值给 this%data_string，就不再需要了。只需要递归调用链中特定调用当前的副本，这通过赋予其 save 属性来实现。此外，一个标志会从过程的最终实例传递到前一个调用，以允许释放没有附加数据的节点。请注意，stat = 选项用于所有 allocate 和 deallocate 语句的引用。在前两个实例中，程序会将读取语句在 iostat = 选项中返回非零答复的情况视为分配问题，从而终止递归。在最后一种情况下，递归已终止；stat = 选项已包含但未处理，因此即使释放存在问题，程序也不会异常终止（参见规则 95）。

#### 67. 尽可能利用尾递归。

随着递归深度增加，活动实例使用的内存可能会累积到相当大的数量。此外，过程调用机制在时间上比简单 do 循环中的分支更昂贵。一些编译器可以识别一种称为“尾递归”的优化，它允许生成迭代循环，而不是递归循环。

尾递归过程是指过程中唯一对自身的调用是过程中的最后一条语句。由于调用后没有修改局部存储，因此可以安全地将代码编译为像简单分支到过程顶部一样。每个实例都重用由第一个实例分配的内存。

以下是阶乘函数的尾递归版本。添加了第二个参数 current_product 来跟踪累积乘积：

```
recursive function Factorial_worker &
(n, current_product) result (ret_value)
integer, intent(in) :: n, current_product
integer :: ret_value
if (n == 1) then
    ret_value = 1
    return
end if
ret_value = Factorial_worker (n-1, n*current_product)
end function Factorial_worker
```

### 6.6 状态、副作用和线程安全

过程的一个特征是它是否维护可见的内部“状态”。给定一组输入，过程每次是否返回完全相同的结果，还是结果会因调用而异？无状态过程的一个简单示例是内置三角函数 sin。它可以以许多不同的参数值被多次调用。然而，给定相同的输入值，结果始终是一致且相同的。

维护可见状态的常见子程序示例是伪随机数生成器，例如内置子程序 random_number。每次子程序返回一个值时，它都会更新其内部状态，以便下次调用返回不同的值。

#### 68. 编写避免副作用的代码。

当过程修改全局变量时，可能会发生副作用，例如模块作用域中的变量（或旧代码中的公用块），当变量具有 save 属性时，以及在函数的情况下，当函数修改其参数时。

请考虑以下代码的第一行，其中单个表达式内存在多个函数调用和实际参数的使用。没有使用括号来控制求值顺序，且 Fortran 未规定表达式的严格从左到右求值。操作顺序仅限于运算符优先级；例如，乘法将在加法之前执行。已知该函数是可见无状态的（例如，pure）且没有其他副作用，编译器可能会将此代码优化为以下两个语句之一：

```
return_value = My_func (arg) * My_func (arg) + arg + 2
! two possible optimizations:
return_value = (My_func (arg) ** 2) + (arg + 2)
return_value = (arg + 2) + (My_func (arg) ** 2)
```

从语义上讲，编译器只生成一次对该函数的调用。并且因为它知道 arg 不会被调用更改，程序可以在调用之前或之后计算 arg + 2。此类优化通常是内联的结果，内联完全消除了调用，随后进行公共子表达式消除优化。

根据 Fortran 标准，如果函数调用中的实际参数被函数修改，并且在同一表达式中还被其他地方使用，则结果是未定义的。如果函数 My_func 更改了与实际参数 arg 对应的虚拟参数的值，就会发生这种情况。因此，编写此类代码是错误的。

使用具有 pure 属性的过程是确保不会产生副作用的好方法。纯过程是编写有一组特定限制来保证这一点的（参见规则 52）。

#### 69. 将初始化与计算分离以保持计算纯度。

某些过程需要初始化，并需要跟踪它们是否已初始化。例如，过程可能需要从文件读取一些数据并填充查找表。这只需完成一次，之后数据在运行剩余期间可用。但这足以使过程不再是纯的。以下代码就是这种情况，其中 save 属性禁止将函数指定为 pure 属性。

```
module Trig_function_mod
implicit none
private
public :: Trig_compute
contains
...
function Trig_compute (arg) result (ret_values)
real, intent(in) :: arg(:)
real :: ret_values(size(arg))
...
real, allocatable, save :: data_table(:)
logical :: initialized = .false.
if (.not. initialized) then
! Initialize data_table here
initialized = .true.
end if
! Calculate function here
end function Trig_compute
...
end module Trig_function_mod
```

为避免此问题，可以使用单独的初始化调用，结合模块作用域状态变量；或者可以在派生类型对象中携带状态。

第一种技术是使用单独的调用进行初始化，之所以可行，是因为纯过程被允许访问模块作用域数据；它们



简单来说，绝对不能修改它。在这个示例中，状态隐式地维护在可分配数组 data_table 的分配状态中：

```
module Trig_function_mod
implicit none
private
public :: Trig_compute, Trig_function_init

real, allocatable, save :: data_table(:)
contains
subroutine Trig_function_init (data_file)
   character(*), intent(in) :: data_file

   integer :: data_unit, table_size, alloc_stat

   if (allocated (data_table) &
      & deallocate (data_table, stat=alloc_stat)

   ! Use F2008 newunit to assign temporary
   ! unit number
   open (newunit=data_unit, file=data_file, &
      & status='old', access='read', form='unformatted')
   read (data_unit) table_size
   allocate (real :: data_table(table_size), &
      & stat=alloc_stat)
   read (data_unit) data_table
   close (data_unit)
end subroutine Trig_function_init

pure function Trig_compute (arg) &
   & result (ret_values)
   real, intent(in) :: arg(:)
   real :: ret_values(size (arg))
   ...
end function Trig_compute
end module Trig_function_mod
```

你需要先调用 Trig_function_init。然后可以调用 Trig_compute。

```
call Trig_function_init (file='data1.dat')
...
r = Trig_compute (a)
```

第二种技术涉及使用派生类型对象来维护其自身的状态数据。考虑这种情况：需要多次调用 Trig_compute，但每次可能需要不同的初始化设置。

```
module Trig_function_mod
implicit none
private
type, public :: trig_state_t
   real, allocatable :: data_table(:)
contains
   procedure :: Init => Trig_function_init
   procedure :: Compute => Trig_compute
end type trig_state_t
contains
subroutine Trig_function_init (this, data_file)
   class(trig_state_t), intent(in out) :: this
   character(*), intent(in) :: data_file

   integer :: alloc_stat

   if (allocated (this%data_table)) &
      deallocate (this%data_table, stat=alloc_stat)
   ... ! Initialize data_table from the file
end subroutine Trig_function_init

pure function Trig_compute (this, arg) &
   result (ret_values)
   class(trig_state_t), intent(in) :: this
   real, intent(in) :: arg(:)
   real :: ret_values(size(arg))
   ...
end function Trig_compute

end module trig_function_mod
```

此代码的调用者需要为每个需要跟踪的情况创建一个 trig_state_t 对象。每个对象可根据需要使用其自身状态进行初始化。使用类型绑定过程名称来简化调用（参见第 11.3 节）。

```
type (trig_state_t) :: trig_1, trig_2
   real, dimension(:) :: a, b, r, s

call trig_1%Init (data_file='data1.dat')
call trig_2%Init (data_file='data2.dat')

r = trig_1%Compute (a)
s = trig_2%Compute (b)
```

#### 70. 通过参数列表返回结果时，应使用子程序而非函数。

当函数以这种方式编写，即必须通过参数列表返回值时，几乎总是最好改用子程序。这可以避免在单个表达式中使用多次调用和输出变量时出现歧义情况。请考虑以下示例，请记住加法满足结合律，且 Fortran 不强制要求按从左到右的顺序处理表达式：

```
return_value = Trig_compute (x) + x + Trig_compute (x)
```

如果实际参数 x 在 Trig_compute 例程中被修改，则上述语句的结果未定义。如果该函数被记录为子程序，那么问题从一开始就不会存在。修订后的接口和调用代码如下所示。如果函数确实需要返回多个值，请考虑将其编码为返回一个派生类型，该类型包含所有需要返回的数据项，如规则 59 中所述。

```
subroutine Trig_compute (arg, ret_val)
    real, intent(in out) :: arg(:)
    real, intent(out) :: ret_val
end subroutine Trig_compute
```

```
call Trig_compute (x, ret_val=temp)
return_value = x + temp
call Trig_compute (x, ret_val=temp)
return_val_true = return_value + temp
```

#### 71. 避免意外别名。

别名是指单个数据项以多个符号名称（称为别名）为人所知的情况。Fortran 仅在程序员明确说明可能时才允许别名，例如使用指向对象的指针、target 属性、associate 构造以及在旧程序中使用 equivalence 语句时。否则，编译器可以假设不存在别名。虽然这听起来可能显而易见，但这是允许 Fortran 编译器优化代码（使其执行速度快于大多数其他计算机语言编写的代码）的关键假设之一。请考虑以下简单过程。请注意，程序员未为虚拟参数指定 intent 属性：

```
subroutine Compute_42 (a, b, d)
    real :: a (:)
    real :: b (:)
    real :: d (:)
    integer :: i

do i = 1, size (a)
  b(i) = a(i) + 42.0
  d(i) = a(i) - 42.0
end do
end subroutine Compute_42
```

优化能力有限的编译器，或者优化功能被禁用的更高级编译器，可能会按原样编译循环，即变量 a(i) 在每次循环迭代中从内存加载两次。然而，在大多数计算机上，与算术运算相比，内存引用可能代价高昂。通过利用 Fortran 的别名规则，优秀的编译器可能会执行一种称为公共子表达式消除的优化，并将上述循环编译为使用高速处理器寄存器，以避免第二次从内存加载 a(i)：

```
do i = 1, size (a)
  register_temp = a(i)
  b(i) = register_temp + 42.0
  d(i) = register_temp - 42.0
end do
```

如果上述例程的调用者恰好将同一数组用于输入和输出参数，从而创建了非法但可能未被诊断的别名情况，那么根据所使用的特定编译器，甚至优化级别，您可能会得到不同的结果。

许多其他语言要求编译器假设别名始终可能，除非另有说明。编译器将被要求从内存重新加载 a(i)，代码的运行速度将不如用 Fortran 编写的程序快。

可以构造许多非法别名的情况，这些情况是非预期的，并且编译器未诊断出来。仅举一例，下面是一种情况：过程通过参数列表读取变量，但通过使用关联，同一变量也在模块作用域下使用的名称下被修改。

```
module Compute_mod
  implicit none
  private
  public :: Compute_42, d
  real, allocatable :: d(:)
contains
  subroutine Compute_42 (a, b)
    real, intent(in) :: a(:)
    real, intent(out) :: b(:)

integer :: i

do i = 1, size (a)
    b(i) = a(i) + 42.0
    d(i) = a(i) - 42.0 ! updates module scope data
end do
end subroutine Compute_42
end module Compute_mod
```

```
program Main
    use Compute_mod, only : d, Compute_42
    implicit none

    real, allocatable :: b(:)
    ...
    ! ILLEGAL
    call Compute_42 (a=d, b=b)
    ...
end program Main
```

如果要求在程序执行期间严格保持特定变量的完整性，可以使用 volatile 属性。标准指出，具有此属性的对象可以通过程序未指定的方式被引用、定义或变为未定义。当面对具有此属性的对象时，编译器应生成保证其值和状态的代码。此类要求可能出现在以下情况：例如，共享内存并行处理构造依赖于线程之间以连贯方式进行内存引用。

```
subroutine Spin_wait (shared_lock)
    integer, volatile :: shared_lock

    ! Loop until some other process changes the lock
    ! value.
    do
        if (shared_lock) exit
    end do
end subroutine Spin_wait
```

在这个示例中，如果不使用 volatile，编译器可能会执行多种优化，导致代码出现问题。

volatile 属性通常非常必要，因为它适用于 Fortran 标准未定义的情况。很可能，使用它会降低程序的速度。target 和 asynchronous 属性涵盖标准中定义的情况。因为它们涵盖已定义的情况，所以它们



可以以比 **易变的** 更弱的方式实现，从而可能带来更好的性能。它们的使用还记录了变量的预期用途。对于要与一个或多个指针关联的变量，需要 **目标** 属性。对于用作异步 I/O 一部分的缓冲区，需要 **异步的** 属性（参见规则 111）。

## 编程约定

### 7.1 数据对象的声明与初始化

本节包含适用于所有类型数据对象的准则，包括内在类型和派生类型。第 11.2 节保留用于同一主题，但适用于派生类型对象。

- **72. 声明所有变量。** 为强制执行此规则，*始终* 在 *所有* 程序单元中包含语句 `implicit none`。

最初的 FORTRAN 隐式数据类型方案（即名称以 I 到 N 字母开头的被视为整数，其余均被视为实数）已被证明是错误的主要来源（参见规则 36）。所有变量都应显式声明。

当程序单元中存在 `implicit none` 语句时，编译器将要求对每个数据实体的类型和种类进行显式声明。在模块中，最方便的做法是在模块作用域中仅放置一次 `implicit none` 语句。

请注意，在接口块中定义的过程规范需要它们自己的 `implicit none` 语句。默认情况下，它们不会从周围的模块或过程导入任何内容。当需要访问周围作用域中的实体时，可以使用 `import` 语句。

```
module My_mod
  ! use statements precede implicit none
  use Kinds_mod, only : WORK_PREC
  implicit none

interface
  subroutine Sub_1 (a)
    import :: WORK_PREC
    implicit none
    real (WORK_PREC), intent (in out) :: a
  end subroutine Sub_1
end interface
contains
  ...
end module My_mod
```

- **73. 在声明数据对象的同一语句中为其分配属性。**

可分配给变量或常量的大多数属性都可以在其声明或定义中指定。以下是几个示例：

```
integer, private, save :: int_1
real, public, allocatable :: real_1(:)
integer, public, parameter :: IPAR_1 = 5
complex, private, pointer :: pt_1(:) => null()
integer, public, target :: int_2(IPAR_1)
character(64), dimension(100) :: input_buffer, &
output_buffer
```

```
type, public :: a_type_t
! ... components
end type a_type_t
```

作为一种替代方案，并且为了与旧代码兼容，Fortran 允许使用单独的语句为数据对象分配属性。但是，为了清晰和简单，始终使用前一种形式，以便将对象的所有信息保存在同一位置。

在处理 dimension 属性时，我们通常使用传统的表示法，即将数组规范作为变量名的后缀。但是，在某些位置，当在同一语句中声明多个形状相同的变量时，使用显式 dimension 属性可以使代码更清晰。

- **74. 使用内在函数 null() 将所有指针初始化为初始关联状态为未关联。**

除非在声明中初始化指针，否则其初始关联状态是未定义的。在这种未定义状态下，无法使用内在函数 associated 可靠地查询其状态。同样，指针在被空置或通过 allocate 语句或指针赋值 => 与目标关联之前，不能可靠地引用。以下是使用 null() 初始化指向数组的指针的示例，以及在类型定义中类似地初始化派生数据类型的指针组件的示例（参见规则 136 和 144）：

```
real, pointer :: array_ptr(:) => null()
type node_type_t
type (node_type_t), pointer :: next_ptr => null()
end type node_type_t
```

请注意，第一个示例会导致程序将 save 属性分配给变量 array_ptr。被保存的是指针的关联状态，而不是其值。这可能会产生严重后果。用户不能依赖指针所指针赋值的目标的值会被保留。更糟糕的是，目标可能会被释放，指针变成悬空指针。

标准不允许对作为指针的虚拟参数或返回指针的函数进行这种类型的初始化。还有其他情况，例如递归过程中的局部指针，在这种情况下可能不希望具有此 save 属性。在所有这些情况下，应在过程的初始阶段以如下方式对指针进行空置：

```
integer, pointer :: array_ptr(:)
...
nullify(array_ptr)
! Alternative
array_ptr => null()
```

- **75. 除非必要，否则不要在声明中初始化变量。**

在声明中初始化的变量会获得 save 属性。如果按照以下代码第一行所示初始化 r_array，它将获得 save 属性，并且程序必须在整个执行期间保留其值，或者在指针的情况下，保留其关联状态。对于局部变量，这会浪费内存并可能导致低效，因此应避免。（在 Fortran 2008 中，作用域为模块的所有变量默认都获得 save 属性。）但是，变量初始化可能有用的一个示例是过程中的计数器（参见规则 74 和第 6.6 节）。

```
real :: r_array(MAX_ELEMENTS) = 0.0

subroutine Calc_x(x, y)
    real, intent(in out) :: x
    real, intent(in) :: y

    integer :: i_counter = 0

    i_counter = i_counter + 1
    ... code to calculate x
end subroutine Calc_x
```

第二个示例可能是在模块中声明的状态变量，如以下代码所示：

```
module System_state_mod
    implicit none
    private
    public :: Is_system_Inited, Init_system

    logical :: system_inited = .false.
contains

subroutine Init_system()
    system_inited = .true.
    ! ... other initialization operations
end subroutine Init_system
end module System_state_mod
```

- **76. 声明内在类型字符的命名常量时，使用假定长度字符表示法。**

为了避免手动计数字符，请使用如下声明来声明内在类型字符的标量命名常量。在以下语句中，编译器将根据其赋值的字面常量的长度为命名常量 ST 分配长度：

```
character(len=*), parameter :: ST = "string1"
```

在声明为数组的命名常量时，可以使用假定长度字符表示法。如果元素长度不同，数组构造函数要求指定特定的字符串长度。该长度必须等于或大于最长元素的长度。

```
integer, parameter :: NO_OF_CMNDS = 3
character(len=*), parameter :: CMND_NAMES(NO_OF_CMNDS) = &
[character(len=8) :: "REPLACE", "CONTINUE", "QUIT"]
```

- **77. 使用命名常量代替“魔法数字”和频繁使用的字符串。**

良好的编程实践鼓励为固定值和字符串使用命名常量。这些可以是科学常数、数组边界、字符串长度等等。例如，物体单位面积辐射的能量由斯特凡-玻尔兹曼方程表示，

```
P / A = σεT⁴ (7.1)
```

其中 e 是物体的发射率，σ 是斯特凡常数，当以 W m−2 K−4 为单位表示时，其值为 5.6703 × 10−8，T 是绝对温度。在程序中，将常数指定为参数（参见规则 35）：

```
real, parameter :: STEFAN_CONST = 5.6703E-8
```

```
P = e * STEFAN_CONST * A * T**4
```

只要可能，请使用已定义的命名常量来定义新常量。这适用于整数常数，其中没有丢失精度的可能性（参见规则 78）。例如：

```
integer, parameter :: MAX_HORIZ_PIXELS = 1600, &
MAX_VERT_PIXELS = 900, &
MAX_TOTAL_PIXELS = MAX_HORIZ_PIXELS * MAX_VERT_PIXELS
```

以下是用作数组上界的命名常量示例（参见规则 92）：

```
integer, parameter :: MAX_SAMPLING_UNITS = 5000
real :: pop_densities(MAX_SAMPLING_UNITS)
```



内在类型 character 的命名常量也可用于格式说明。例如，如果程序经常打印一个字符串后跟一个整数，请为格式说明创建一个命名良好的命名常量，并在整个程序中使用它。

```fortran
character (len=*), parameter :: FRMT_STR_INT = "( a, i0 )"
integer, allocatable :: atoms(:)
write ( *, FRMT_STR_INT ) atoms = ", size ( atoms, dim=1 )
```

请注意，使用命名常量比使用格式语句更灵活。命名常量可以放置在模块作用域，因此可以被许多客户端共享。

#### 78. 使用已知精确值设置数学常量。

从可信来源获取数学常量的值，而不是使用内在函数的结果。

例如，在 CRC 手册（参考文献 [78]）中查找 π，而不是使用 4.0 * tan⁻¹(1) 这样的表达式。通过在字面量中使用比变量精度多两位的数字，可以保证“最后一位”匹配，需取决于编译器的舍入模式。

```fortran
real (DBL_K), parameter :: PI = 3.14159265358979324_DBL_K
```

### 7.2 可分配和指针属性

可分配数组在 Fortran 90 中引入。增强其功能的需求是技术报告 TR 15581（参考文献 [31]）的推动力。该报告增加了将可分配属性赋予派生类型分量、函数结果和虚拟参数的能力。Fortran 2003 吸收了这些功能并增加了一些额外功能。

本节包含两个小节：第一小节包含可分配数组和标量的特性列表及相应说明，在大多数情况下，这些特性使其在行为和内存管理能力方面都优于指针。有些情况下必须使用指针或指针很有用；这些情况在第二小节中列出，并附带一些关于使用指针注意事项的规则。

#### 7.2.1 可分配数据对象

可分配变量的分配只有一个所有者——声明该变量的过程或模块。当分配空间的所有者超出作用域时，分配会自动释放。与指针的关联不会改变所有权。事实上，试图通过指向它的指针释放可分配变量是非法的。分配空间的所有权可以通过 move_alloc 内在子程序更改。在这种情况下，只有新所有者可以显式释放空间。

##### 79. 尽可能使用可分配变量而非数据指针。

##### 局部可分配变量的自动释放

子程序局部的可分配变量在程序退出子程序时会自动释放，除非该变量具有 save 属性。这可防止“内存泄漏”。以下是一个类型定义，其分量表示粒子的初始条件：

```fortran
type, public :: start_conds_t
    real, dimension(3) :: coords, dir_cosines
end type start_conds_t
```

在以下代码中，程序分配了 start_conds_t 类型的可分配数组以及 real 变量的可分配数组 random_nums。程序用随机数填充后者，然后调用一个名为 Init_particles（未显示）的函数来初始化粒子数组的分量。当程序退出函数时，它会自动释放这两个可分配变量。

```fortran
function Comp_disp (no_of_particles) &
    result (return_value)
    integer, intent (in) :: no_of_particles
    real :: return_value

    type(start_conds_t), allocatable :: particles(:)
    real, allocatable :: random_nums(:, :)
    integer :: alloc_stat
    integer, parameter :: RAND_NUMS_PER_TYPE = 6

    allocate (start_conds_t :: &
        particles (no_of_particles), stat=alloc_stat)
    alloc1: if (alloc_stat == 0) then
        allocate (real :: random_nums(RAND_NUMS_PER_TYPE, &
            no_of_particles), stat=alloc_stat)
        alloc_check: if (alloc_stat == 0) then
            call random_seed ()
            call random_number (random_nums)
            particles = Init_particles (random_nums)
        else alloc_check
            ! ... code to handle allocation error
        end if alloc_check
    else alloc1
        ! ... code to handle allocation error
    end if alloc1
    ! ... code to compute return_value
! arrays, particles, and random_nums automatically
! deallocate on procedure exit.
end function Comp_disp
```

作用域为整个模块的可分配变量，即其声明位于将说明部分与模块过程分开的 contains 语句之前，当模块超出作用域时不一定以这种方式释放。标准规定此行为取决于处理器（参见参考文献 [39]）。如果希望如此，程序员有责任确保该数组在超出作用域时被释放。一个示例可能是被模块中多个子程序使用的可分配模块变量。在 Fortran 2008 中，所有此类变量默认都获得 save 属性。

在下一个示例中，一个模块包含一个派生类型的可分配数组，其中包含员工信息。它可能由模块的一个子程序填充，由第二个子程序排序，并由第三个子程序从中计算统计信息。模块的相关部分可能如下所示：

```fortran
module Employee_mod
implicit none
private
public :: ! ... list of public entities

integer, parameter :: MAX_NAME_LEN = 100

type, public :: employee_t
   character (MAX_NAME_LEN) :: full_name
   integer :: id_num
   real :: salary
end type employee_t

type (employee_t), save, allocatable :: work_data(:)
contains
   ... subprograms that reference work_data
end module Employee_mod
```

##### 可分配派生类型分量的自动释放

在 Fortran 90 和 Fortran 95 中，动态调整派生类型分量大小的唯一方法是使用指针。随着 TR 15581（参见参考文献 [31]）的开发及其纳入 Fortran 2003，派生类型分量也可以声明为可分配。

可分配分量享有可分配变量的常规优势。也就是说，当你释放派生类型的可分配变量，且该类型在任何层级包含可分配分量时，所有此类分量都会自动释放。因此，如果你有一个当前已分配的 screen_t 类型可分配数组，以下程序在释放数组时也会释放 pixels 分量。

```fortran
type, public :: pixel_t
  private
  integer :: rgb(3) = 0.0
  ! ... other components
contains
  ! ... type-bound procedures
end type pixel_t
```

```fortran
type, public :: screen_t
  type (pixel_t), allocatable :: pixels(:, :)
  integer :: resolutions(2) = [1024, 768]
  real :: dimensions(2) = [0.1, 0.1]
contains
  ! ... type-bound procedures
end type screen_t
```

```fortran
type (screen_t), allocatable :: screens(:)
integer :: alloc_stat, num_screens

allocate (screen_t :: screens(num_screens), &
  stat=alloc_stat)
if (alloc_stat == 0) &
  allocate (pixel_t :: &
    screens%pixels(vert_resol, horiz_resol), &
    stat=alloc_stat)
! ... Code operating on variable screens and
! ... its components
! ... Then deallocate screens, which also deallocates
! ... screens%pixels.
deallocate (screens, stat=alloc_stat)
```

##### 可分配标量和字符串长度

标量变量可以声明为可分配。可分配标量对于标量派生类型变量很有用，这些变量可能只在部分时间使用，但会占用大量内存。

```fortran
type (huge_type_t), allocatable :: scalar_huge_obj
```

字符串长度也可以是可分配的（参见规则 80）。在前一个示例中使用的 employee_t 派生类型中，可以对 full_name 分量使用以下声明以消除固定长度限制：

```fortran
type, public :: employee_t
  character(len=:), allocatable :: full_name
  ...
end type employee_t
```





#### 可分配函数结果

Fortran 2003 允许将函数结果声明为可分配。在发生函数引用的表达式执行后，任何分配都会自动释放。例如，在以下代码中，程序从仪器端口检索温度样本的数量。

```
type, public :: port_t
    integer :: port_number
    real    :: avg_temp
    ... other components
contains
    procedure Get_port_temps
end type port_t
contains

pure function Get_port_temps (this) result (ret_vals)
    class (port_t), intent (in) :: this
    real, allocatable :: ret_vals(:)
    integer :: num_samps, alloc_stat

    associate (port_no => this%port_number)
    num_samps = Get_no_of_samples (port_no)
    allocate (real :: ret_vals(num_samps), &
        stat=alloc_stat)
    if (alloc_stat == 0) then
        ret_vals = Get_temp_samples (port_no)
    else
        ... code handling the allocation error
    end if
end associate
end function Get_port_temps
```

下一个示例展示了调用纯函数 Calc_avg_temp（代码未显示）的代码，该函数计算端口的平均温度。通过调用函数 Get_port_temps 创建的可分配数组是调用中的第二个实际参数。首先是函数 Calc_avg_temp 的接口，接着是同时调用它和函数 Get_port_temps 的代码。当此代码执行时，将对函数 Get_port_temps 进行 no_of_calls 次调用，并因此产生 no_of_ports 次分配。forall 语句完成后，所有这些分配都将自动释放。

##### 接口

```
pure function Calc_avg_temp (this, temps) &
    result (ret_val)
    implicit none
    import :: port_t
    type (port_t), intent (in) :: this
    real, intent (in) :: temps(:)
    real (kind (temps)) :: ret_val
end function Calc_avg_temp
end interface

type (port_t) :: ports(no_of_ports)
real :: temps(no_of_ports)
integer :: i_port

forall (i_port = 1 : no_of_ports) &
    temps(i_port) = Calc_avg_temp(ports(i_port), &
    ports(i_port)%Get_ptr_temps())
```

##### 临时表达式的自动释放

在计算中间临时表达式期间对可分配变量进行的分配会自动释放。

在以下示例中，函数 Get_probe_temps 和 Calc_wts 都是返回默认类型 real 的秩 2 可分配数组的函数。

```
real, allocatable :: crnt_tmps(:, :)
real :: amb_temp
integer :: grid_bnds(2), plate_no

grid_bnds = Get_bnds(plate_no)
crnt_tmps = amb_temp + Calc_wts(plate_no, grid_bnds) &
    * Get_probe_temps(plate_no, grid_bnds)
```

程序将形成一个临时变量来保存乘法的结果，并在计算数组 crnt_tmps 后自动释放它。

##### 可分配数组的连续存储

可分配数组的存储在内存中是连续的，而指针目标可能连续也可能不连续。在操作中使用指针时，编译器在生成可执行代码时不能假设数据存储在连续内存中。这里，指针指向秩 2 数组第 i 行中每隔一个元素。

```
real, pointer :: ptr_row(:)
ptr_row => real_array(i, 1:n_cols:2)
```

如果改用可分配数组，程序将以连续方式存储它，在大多数情况下会产生更高效的代码（参见规则 97）。

##### 赋值中可分配数组大小的自动调整

当左侧引用整个数组时，可分配变量会在赋值中自动调整大小。这既包括可分配变量，也包括包含可分配组件的派生类型变量。以下是一个包含可分配组件的派生类型，接着是两个 screen_t 类型的变量，其中一个赋值给另一个：

```
type, public :: screen_t
   type (pixel_t), allocatable :: pixels(:, :)
   integer :: resolutions(2) = [1024, 768]
   real :: dimensions(2) = [0.1, 0.1]
end type screen_t
...
type (screen_t) :: screen_a, screen_b
...
! reallocation of pixels component may occur
screen_a = screen_b
! no reallocation of pixels
screen_a%pixels(:) = screen_b%pixels(:)
```

当程序执行赋值时，如果变量 screen_a 的可分配组件 pixels 已分配，则将其释放。然后，如果 screen_b 的 pixels 组件已分配，screen_a 的 pixels 组件将分配为与 screen_b 的 pixels 相同的形状，并进行复制。另一方面，如果 screen_b 的 pixels 组件当前未分配，则 screen_a 的同一组件将获得当前未分配的状态。

Fortran 2003 对派生类型的所有嵌套级别都使用此过程，并且在赋值可分配变量时使用相同的机制，而不仅仅是包含可分配组件的派生类型变量。

这里我们只提到了表达式的形状。然而，不仅在分配或重新分配变量时，变量的形状会设置为表达式的形状；变量的下界也会设置为与表达式相等，而且，延迟类型参数也会设置为符合表达式的值。类型参数必须是延迟的。以下可分配内在变量可以出现在赋值语句的左侧（参见规则 125）：

```
character(len=:), allocatable :: temp_var(:)
```

参数化派生类型变量的长度类型参数也可以延迟。以下是带有长度类型参数的派生类型：

```
type temp_grid_t(rows, cols)
   integer, len :: rows, cols
   real :: nodes(rows, cols)
...
end type temp_grid_t
```

以下是 temp_grid_t 类型的可分配变量声明，其中长度类型参数 rows 和 cols 被延迟，如冒号所示：

```
type (temp_grid_t(rows=:, cols=:)), allocatable :: plate
```

变量 plate 可以出现在内在赋值语句的左侧。在赋值中，如果 plate 已分配，程序将释放它。该变量将被分配，类型参数 rows 和 cols 的值将设置为表达式的值。在以下赋值中，plate 中的 rows 和 cols 的值都将设置为 20。

```
type (temp_grid_t(rows=20, cols=20)) :: template_plate
plate = template_plate
```

##### 对应于 intent(out) 虚参数的可分配实际参数的自动释放

调用过程时，如果变量是具有 intent(out) 属性的虚参数的实际参数，则可分配变量和派生类型变量的可分配组件将自动释放。被调用的过程必须将可分配虚参数重新分配到所需大小。

在以下代码中，变量 hd_screen 和 crt_screen 是前一个程序中定义的派生类型 screen_t。在调用过程 Clone（其接口如下所示）之前，如果变量 crt_screen 的组件 pixels 已分配，程序将释放它（参见规则 53）。

```
subroutine Clone (screen_in, screen_out)
  type (screen_t), intent (in) :: screen_in
  type (screen_t), intent (out), allocatable :: &
  screen_out
end subroutine Clone
type (screen_t), allocatable :: hd_screen, crt_screen
...
call Clone (hd_screen, crt_screen)
```

##### 使用 move_alloc 内在子程序进行重新分配

内在子程序 move_alloc 提供了一种使用可分配数组进行重新分配和内存管理的简单功能。Fortran 2003 引入此子程序作为将分配所有权从一个可分配变量转移到另一个可分配变量的简单方法。其一般形式是：

```
subroutine move_alloc(from, to)
```

其中，参数 from 是可分配的，可以是任何类型，并且具有 in out 意图；参数 to 与参数 from 具有相同的类型和秩，也是可分配的，并且具有 out 意图。执行后，程序会释放与虚参数 from 对应的实际参数。

此子程序在更改分配大小时最有用，如以下示例所示。变量 node_id 的分配更改为 n_rows 乘以 n_cols。执行 move_alloc 后，大小


变量 node_id 将为 n_rows 乘以 n_cols，可分配数组 hold_id 将自动释放。

```
integer, allocatable :: node_id(:, :), hold_id(:, :)
integer :: n_rows, n_cols, num_move_rows, &
    num_move_cols
integer :: alloc_stat
```

! ... 分配 node_id 及其元素的代码 ... ! ... 赋值的代码 ... ! ... 为 n_rows 和 n_cols 赋值的代码

```
num_move_rows = min(n_rows, ubound(node_id, dim=1))
num_move_cols = min(n_cols, ubound(node_id, dim=2))
```

```
allocate (integer :: hold_id(n_rows, n_cols), &
    stat=alloc_stat)
if (alloc_stat == 0) then
    hold_id(1:num_move_rows, 1:num_move_cols) = node_id
    call move_alloc(from=hold_id, to=node_id)
else
    ! ... code to handle the allocation error
end if
```

#### 变量的来源分配

对于变量，来源分配在分配过程中提供了一种将一个对象的值复制到可分配对象的简单方法。可分配对象可以是可分配变量或指针。当程序执行来源分配时，它会进行所有必要的分配，并将数据从源变量复制到已分配的变量。语句形式可见以下代码。（在此，可分配对象和源对象均为多态变量；这并非来源分配的要求。）

```
subroutine Compute_density (crt_elems, ...)
    class (elem_t), intent (in) :: crt_elems(:)
    class (elem_t), allocatable :: tmp_elems(:)
    integer :: alloc_stat
    ! allocate the temporary array for the computation.
    allocate (tmp_elems, source=crt_elems, &
        stat=alloc_stat)
    ... ! code to process alloc_stat
end subroutine Compute_density
```

Fortran 2008 为来源分配添加了一些额外特性：首先，被分配对象的边界被设置为源表达式的边界。在 Fortran 2003 中，你必须显式设置这一点。其次，如果你希望在不执行复制的情况下分配，可以使用关键字 mold 代替 source（参见规则 153）：

```
allocate (tmp_elems, mold=crt_elems, stat=alloc_stat)
```

#### 80. 尽可能使用可分配延迟长度字符串。

Fortran 2003 允许将可分配字符串的长度规范推迟到赋值时。这使它们本质上成为可变长度字符串。要指定这一点，请使用长度参数规范 len=: 并为字符串赋予可分配属性。在以下示例中，第一次赋值后，变量 error_message 的长度将为 18，第二次赋值后为 43。不需要 allocatable 语句。此外，在退出时，如果 error_message 是子程序中的局部变量且不具有 save 属性，程序将自动释放它。这些可分配字符也可用作派生类型的组件（参见规则 62）。

```
character(len=:), allocatable :: error_message
```

```
error_message = "allocation failure"
```

```
error_message = "file unit number is already allocated."
```

函数可以使用相同的机制返回可变长度字符串。下面是一个演示此功能的短程序：

#### 清单 7-1：程序 Return_string

```
module String_utils_mod
implicit none
private
public :: ASCII_BLANK, Extract_printables

integer, parameter :: ASCII_BLANK = iachar(" ") &
    ASCII_LOWERZ = iachar("z")

contains
function Extract_printables(string) &
    result(new_string)
    character(*), intent(in) :: string
    character(:), allocatable :: new_string

    character :: c
    character(len(string)) :: string_temp
    integer :: i, new_len
```

```
    new_len = 0
    do i = 1, len_trim(string)
        c = string(i:i)
        if (ASCII_BLANK <= iachar(c) &
            .and. iachar(c) <= ASCII_LOWERZ) then
            new_len = new_len + 1
            string_temp(new_len:new_len) = c
        end if
    end do
    string = string_temp(:new_len)
end function Extract_printables
end module String_utils_mod
```

```
program Return_string
    use String_utils_mod, only : ASCII_BLANK, &
        Extract_printables
    implicit none

    character(len=:), allocatable :: test_str, &
        print_string

    test_str = char(ASCII_BLANK - 1) // "12.bB45)"
    print *, "test_str length: ", len(test_str)
    print *, "new string: " // Extract_printables(test_str)
    print *, "new string: " // print_string // &
        " , length: ", len(print_string)
end program Return_string
```

程序输出为：

```
test_str length:   9
new string: 12.bB45), length:   8
```

将字符变量作为整体赋值可能会导致长度改变；然而，对变量子串赋值不会。对字符数组的单个元素赋值也不会。在以下代码中，字符变量 text 通过内在赋值被分配长度为 6。接下来的两行将分别替换变量中的第 2 至第 4 个字符和第 1 至第 4 个字符，但两者都不会重新分配长度，长度将保持为 6。

```
character(:), allocatable :: text

text = "123456" ! length becomes 6.
text(2:4) = "pqr" ! length does not change.
text(:) = "mnop" ! length does not change.
```

存在延迟长度字符串不会自动分配的情况：read 语句；Fortran 2003 引入到许多 I/O 例程（如 open、close 等）中的 iomsg 字符串；以及内部 write 语句。字符串的长度必须预先指定，可以在声明中指定，也可以预先赋值给一个字符串，或者在 allocate 语句中指定。以下示例使用一个固定长度字符串，其长度设置为“足够大”以供 read 语句使用，然后仅将所需字符复制到最终结果字符串中。

```
integer, parameter :: STR_LEN = 64
character(STR_LEN) :: io_string
character(:), allocatable :: final_string
integer :: ierr
...
read (*, (a), iostat=ioerr) io_string
if (ioerr /= 0) then
    ! ... code to handle the I/O error
else
    final_string = trim(io_string)
end if
```

#### 81. 使用带有可分配组件的派生类型创建简单数据结构。

Fortran 2008 通过允许使用包含可分配组件（而非指针）的派生类型来构建自引用数据结构，扩展了可分配组件相对于指针的优势。这样做提供了可分配变量的优势：数组是连续的，除非赋予 target 属性，否则不存在别名危险，也不存在内存泄漏的危险。

以下代码显示了零件采购订单堆栈中节点的派生类型：

```
type order_t
    integer :: purchase_order_number = 0, part_number = 0
end type order_t

type node_t
    type (order_t) :: purchase_order
    type (node_t), allocatable :: next_node
end type node_t
```

一个堆栈、一个将节点压入堆栈的子程序以及执行此操作的调用如下：

```
type (node_t), allocatable :: orders_stack

subroutine Push_node(this, pur_order)
    type (node_t), intent(in out), allocatable :: this
    type (order_t), intent(in) :: pur_order
    type (node_t), allocatable :: new_node

    new_node = node_t(pur_order, new_node)
    call move_alloc(from=this, to=new_node%next_node)
    call move_alloc(from=new_node, to=this)
end subroutine Push_node

type (order_t) :: order_obj

call Push_node(orders_stack, order_obj)
```

此处需要一个谨慎的提示：子程序 Push_node 中的三行可执行代码本可以按以下方式编写：

```
this = node_t(pur_order, this)
```

此处的危险在于程序可能会执行所谓的“深拷贝”。这意味着赋值将复制堆栈上的每个节点，而不仅仅是顶部节点。这可能会极其耗时。过程中的代码使用一个类型为 node_t 的单个节点，然后通过两次 move_alloc 调用将其放置在顶部。

对于更复杂的数据结构，例如需要遍历结构的结构，最好使用指针；否则，将不得不执行许多耗时的复制操作。

#### 7.2.2 指针

指针用于多种目的，其中一些将在接下来的几条规则中展示。指针将名称与“目标”关联，并且通常多个指针可以指向同一个目标。因此，目标数据的“所有权”可以由程序员自行决定转移。指针还可以指向步进数据，例如数组中的每隔一个元素或矩阵的对角线。指针还允许使用简单名称，而无需指定深度嵌套派生类型的组件。最后，指针是与用 C 编写的代码进行互操作时的关键要求（参见第 14 章）。

由于指针是一种非常通用的机制，它们可能给程序员带来管理负担。特别是，存在内存“泄漏”问题，即丢失目标数据的所有权且数据永远不会被释放。第二个问题是“悬空指针”，即指针可能指向状态未知的内存区域。随着 Fortran 的发展，指针的几种原始用途已被更安全的语言特性所取代，例如越来越多的可使用可分配数组的位置，以及 associate 构造（参见第 7.2.1 节）。




#### 82. 使用指针创建动态数据结构.

您应使用指针创建标准的、可能是自引用的动态数据结构，例如链表、树和队列。以下是可用于创建整数链表的两个派生类型示例（参见规则 85）：

```
type, private :: int_node_t
   integer :: int_value
   type (int_node_t), pointer :: ptr_next_node => null()
end type int_node_t

type, public :: int_linked_list_t
   private
   type (int_node_t), pointer :: first_node => null()
end type int_linked_list_t
```

#### 83. 使用指针访问数组节并形成嵌套派生类型的组件数组.

众多数值方法使用数组节进行代数运算。您可能会发现使用指针指向这些节很有用。以下是使用高斯消元法求解线性方程组的部分代码（参见参考文献 [77]）。此处未显示所有代码，也未显示您可能希望包含的检查。

```
subroutine Gauss_solve (c_mat, rhs, x)
   real, intent(in) :: c_mat(:, :)
   real, intent(in) :: rhs(:)
   real, intent(out) :: x(:)
   integer :: n_eqns, i_piv, j_targ
   real :: factor
   real (kind=kind (c_mat)), pointer :: piv_ptr(:), &
      targ_ptr(:)

   n_eqns = ubound (c_mat, dim=1)
   ! loop through the pivot equations
   eqn_loop: do i_piv = 1, n_eqns - 1
      ! for all rows below the pivot equation:
      ! 1) determine the multiplication factor.
      ! 2) point at a section of pivot row
      !    and a section of the target row.
      ! 3) subtract.
      do j_targ = i_piv + 1, n_eqns
         factor = c_mat(j_targ, i_piv) / c_mat(i_piv , &
            i_piv)
         piv_ptr => c_mat(i_piv , i_piv + 1: n_eqns)
         targ_ptr => c_mat(j_targ , i_piv + 1: n_eqns)
         targ_ptr = targ_ptr - factor * piv_ptr
         rhs(j_targ) = rhs(j_targ) - factor * rhs(i_piv)
      end do
   end do eqn_loop
end subroutine Gauss_solve
```

指针还可用于创建指向派生类型组件的快捷方式，尤其是当它们嵌套较深时。以下是一段代码，其中指向整数邮政编码数组的指针被格式化：

```
subroutine Sort_mailing (employees)
   type (employee_t), intent(in), target :: employees(:)
   integer, pointer :: codes_ptr(:)
   ...
   codes_ptr => employees%address%post_code
   ...
end subroutine Sort_mailing
```

请注意，也可以使用 associate 构造（参见规则 39）。

#### 84. 当需要保持实际参数的数组边界时，使用指向数组的虚拟参数.

将数组作为参数传递给子程序时，除非下界为 1，否则调用中不会保持实际参数的上界和下界。但是，传递指针时，会保持下界和上界。以下代码显示了子程序的接口及其引用；子程序中虚拟参数 array_1 的下界和上界将分别为 1 和 21。

```
interface
   subroutine Sub_a (this, array_1)
      type (element_t), intent(in out) :: this
      real, dimension(:), intent(in) :: array_1
   end subroutine Sub_a
end interface
...
type (element_t) :: elem_1
real :: velocities(-10: 10)
call Sub_a (elem_1, velocities)
```

如果将 Sub.a 的接口更改为第二个参数是指向数组的指针，则代码和引用如下：

```
interface
   subroutine Sub_a (this, array_1)
      type (element_t), intent(in out) :: this
      real, pointer, intent(in) :: array_1(:)
   end subroutine Sub_a
end interface
...
```

```
type (element_t) :: elem_1
real, target :: velocities(-10: 10)
real, pointer :: velocities_ptr
velocities_ptr => velocities
call Sub_a(elem_1, velocities_ptr)
```

虚拟参数 array_1 将保留实际变量 velocities_ptr 的边界，即下界为 -10，上界为 10（参见规则 61）。

#### 85. 如有需要，通过定义带有单个组件的补充派生类型来创建指针数组.

在某些类型的数据结构中，例如树结构，如果使用指针数组，可以更高效地执行操作。Fortran 不具备创建此类数组的能力；您只能像以下语句一样声明指向数组的指针：

```
integer, pointer :: ptr_int(:)
```

要创建指针数组，请定义一个包含您希望指向的类型的单个组件的派生类型。以下是可用于二叉树的派生类型：

```
type, public :: node_t
   type (node_t), pointer :: left_child => null()
   type (node_t), pointer :: right_child => null()
   type (node_t), pointer :: parent => null()
end type node_t
```

要创建 node_t 类型的指针数组，首先定义一个新类型。然后按以下方式定义 node_t 类型的指针数组：

```
type, public :: p_node
   type (node_t), pointer :: a_node
end type p_node
...
type (p_node) :: node_ptr_array(NUM_OF_ARRAYS)
```

#### 86. 避免为包含指针组件的派生类型虚拟参数分配 intent (out) 属性.

此规则是规则 53 的更严格形式。这是因为，将 intent (out) 分配给包含任何级别指针组件的派生类型虚拟参数，如果在组件定义中将指针组件置空，很容易导致内存泄漏。

以下代码概述了两个派生类型，各自位于自己的模块中。第一个定义了 photograph_t，其组件是包含照片的文件名以及用于执行名称定义赋值的类型绑定过程。第二个是描述动物的模块。

其一个组件是指向 photograph_t 类型对象的指针。它还包含用于执行照片文件名定义赋值的类型绑定过程（参见第 11.3 节）。

```
module Photograph_mod
implicit none
private

type, public :: photograph_t
private
   character(len=:), allocatable :: file_name
contains
   procedure :: Photo_assign_name
   generic :: assignment(=) => Photo_assign_name
end type photograph_t

contains
subroutine Photo_assign_name (this, file_name)
   class (photograph_t), intent(out) :: this
   character(len=*), intent(in) :: file_name

   this%file_name = file_name
end subroutine Photo_assign_name
end module Photograph_mod
```

```
module Organism_mod
use Photograph_mod, only : photograph_t
implicit none
private

type, public :: organism_t
private
   real :: average_life = 0.0
   real :: average_mass = 0.0
   logical :: can_move = true.
   logical :: is_extinct = false.
   character(*), allocatable :: name_organism
   type(photograph_t), pointer :: image => null()
contains
   procedure :: Organism_assign_name
   generic :: assignment(=) => Organism_assign_name
end type organism_t
contains
subroutine Organism_assign_name (this, file_name)
   class (organism_t), intent(out) :: this
   character(len=*), intent(in) :: file_name
   integer :: alloc_stat

   if (.not. associated (this%image)) then
      allocate (photograph_t :: this%image, &
                stat=alloc_stat)
      if (alloc_stat == 0) then
         this%image = file_name
      else
         print *, "allocation problem"
      end if
   end if
end subroutine Organism_assign_name
end module Organism_mod
```

以下代码片段将导致调用 Organism_assign_name。

```
type (organism_t) :: aardvark
aardvark = "aardvark_bmp"
```

问题代码是子程序 Organism_assign_name 中分配给虚拟参数的 intent (out) 属性。程序将在赋值语句中调用此过程。如果这不是变量 aardvark 的第一次此类调用，执行此赋值将导致内存泄漏。进入子程序 Organism_assign_name 时，指针组件 image 将根据类型 organism_t 的定义被置空，因为意图参数是 intent (out)。如果没有其他指针与进入时 image 关联的 photograph_t 对象相关联，则对它的所有引用都将丢失。为避免此问题，意图需要设置为 intent (in out)。

更好的技术是编写一个最终过程，自动释放指针组件。如果虚拟参数具有 intent (out) 属性，并且子程序的相应实际参数是带有最终子程序的派生类型变量，则最终子程序将在调用子程序之前执行（参见规则 147）。

#### 87. 不要对指针赋值使用定义赋值.

可以使用定义赋值来覆盖指针赋值（=>）。以下代码是前一条规则代码的轻微修改。在此，我们展示差异。

在子程序 Photo_assign_name 中，参数 file_name 的意图为 intent (in out)，符合前一条准则。

```
subroutine Photo_assign_name (this, file_name)
   class (photograph_t), intent(in out) :: this
   character(len=*), intent(in) :: file_name
   this%file_name = file_name
end subroutine Photo_assign_name





过程 Organism_assign_name 已重写为 Organism_assign_image。其第二个虚拟参数现在为 photograph.t 类型。

```
subroutine Organism_assign_image (this, image)
    type (organism.t), intent(in out) :: this
    type (photograph.t), intent(in), target :: image

    this%image => image
end subroutine Organism_assign_image
...
```

```
end module Organism.mod
```

在以下代码中，使用结构构造函数创建了一个 photograph.t 对象 aardvark_photo。执行第二个赋值语句将调用子程序 Organism_assign_image。

```
type (photograph.t) :: aardvark_photo
type (organism.t) :: aardvark

aardvark_photo = photograph.t("aardvark.bmp")
aardvark = aardvark_photo
```

这里的潜在问题是使用了赋值运算符。Fortran 标准规定，赋值语句的右侧只需在调用期间存在（参见参考文献 [39]）。因此，按当前写法，aardvark%image 可能指向一个临时对象，该对象会在程序转到下一条可执行语句时立即消失。在这种情况下，其与 aardvark_photo 的预期关联未能建立。与其使用赋值，不如调用子程序。

```
call Organism_assign_image (aardvark, aardvark_photo)
```

- **88. 在包含可分配分量的派生类型层次结构中，从父类型的分量开始分配，并按层次结构顺序进行；释放时按逆序进行。**

以下代码勾勒出三个模块的轮廓。第一个模块 Widget.mod 定义了名为 widget.t 的类型；第二个模块 Widget.list.mod 通过定义派生类型 widget.node.t 创建了 widget.t 对象的链表；最后一个模块 assembly.mod 定义了类型 assembly.t，其分量之一是此类链表的可分配数组。

```
module Widget.mod
    implicit none
    private

type, public :: widget.t
    private
    character(len=:), allocatable :: widget_name
```

```
... other components
contains
! ... procedure binding statements
end type widget_t
...
```

```
contains
! module procedures
end module Widget.mod
```

```
module Widget_list_mod
use Widget.mod, only : widget_t
implicit none
private
```

```
type, public :: widget.node.t
private
type (widget.t) :: widget
type (widget.node.t), pointer :: &
next.widget.ptr => null()
! ... other components
contains
! ... procedure binding statements
end type widget.node.t
...
```

```
contains
! module procedures
end module Widget.list.mod
```

```
module Assembly.mod
use Widget.list.mod, only : widget.node.t
implicit none
private
```

```
type, public :: assembly_t
private
type (widget.node.t), allocatable :: widget.lists (:)
! ... other components
contains
procedure :: Get_no_of.lists
! ... other procedure binding statements
end type assembly_t
...
```

```
contains
elemental function Get_no_of.lists (this) &
result (ret_val)
class (assembly.t), intent (in) :: this
```

```
integer :: ret_val
   ...
end function Get_no_of.lists

! other module procedures
end module Assembly.mod
```

当希望填充 widget.t 对象的链表并将其赋给类型 assembly.t 的分量 widget.lists 的某个元素时，需要从最包容的分量开始分配组件，在此例中即分量 widget.lists，并逐步分配到最不包容的分量，此处即类型 widget.node.t 的分量 next.widget.ptr。因此，第一次分配必须为：

```
type (assembly_t) :: wing
   ...
allocate (widget.node.t :: &
   wing%widget.lists(wing%Get_no_of.lists()), &
   stat=alloc_stat)
```

现在，在以下代码中，已分配的 widget.lists 数组的第一个元素被填充为包含两个小部件（aileron 和 flap）的列表。这里可以看到第二个、内部的分配，即小部件列表中下一个节点的指针。

```
type (widget.t) :: aileron, flap
associate (crnt_list => wing%widget.lists(1))
   crnt_list%widget = aileron
   allocate (widget.node.t :: &
      crnt_list%next.widget.ptr, stat=alloc_stat)
   if (alloc_stat == 0) &
      crnt_list%next.widget.ptr%widget = flap
end associate
```

释放时，需要按逆序进行：首先，释放对象 wing 的可分配数组 widget.lists 中每个元素的所有节点，然后释放数组本身。

如果可以使用可分配变量来构建此数据结构，则一条针对最包容对象的简单释放语句将释放层次结构中的所有组件。因此，如果类型 Widget.t 和 assembly.t 的指针组件可以更改为可分配数组，则变量 wing 的所有组件将由以下语句中的最后一条释放：

```
type, public :: widget_list_t
   ...
type (widget.t), allocatable :: widgets(:)
   ...
```

```
end type widget_list_t

type, public :: assembly_t
...
type (widget_list_t), allocatable :: widget.lists(:)
...
end type assembly_t

deallocate (wing, stat=alloc_stat)
```

- **89. 为跟踪指针目标的所有者建立约定。**

多个指针可以关联到同一个指针目标。如果指针目标最初是通过 allocate 语句分配的，标准未指定任何“引用计数”或其他机制，以确保当所有指针都取消关联时，目标内存会被释放。Fortran 中没有“垃圾回收”。为了避免内存泄漏，程序员必须建立约定，明确代码的哪个部分负责释放目标。

在目标生命周期较短的代码区域中，例如在几行代码之内，目标可能通过同一个指针同时分配和释放，这非常明显。所有权很清晰。

相比之下，常见的情况是：目标在某个子程序中分配，然后沿调用链传递给另一个例程。目标的所有权可能被视为拥有对目标访问权限的最外层指针。

```
real, pointer :: input_data(:)
...
call read_routine (input_data)
call compute_routine (input_data)
deallocate (input_data, stat=alloc_stat)
```

处理更复杂情况的一种可能性是：当确实有多个指针同时关联到一个目标时，可以将目标设为私有模块变量，并定义一个伴随的模块变量来跟踪关联到目标的指针数量。然后，有纪律地使用用户编写的例程可以用于控制关联。

#### 列表 7.2：模块 Global_target_mod

```
module Global_target.mod
implicit none
private
public :: Deallocate, Nullify, Pnt_at_glob_targ
! target & association counter. Neither public.
```

```
integer, pointer :: glob_targ(:) => null()
integer, protected :: i.ref_cnt = 0
```

```
interface Deallocate
module procedure Deallocate_ptr
end interface
```

```
interface Nullify
module procedure Nullify_ptr
end interface
```

```
contains
subroutine Deallocate_ptr (ptrnt_to_targ, return_stat)
integer (kind=kind (glob_targ())), intent (in out), &
pointer :: ptrnt_to_targ (:)
integer, intent (out) :: return_stat
enum, bind(C)
enumerator :: DEALLOC_ERR = 1, NO_ASSOC, BAD_ASSOC
end enum
integer :: alloc_stat, i_one_pass
return_stat = 0
! (Alternative : F2008, one_pass: block statement)
one_pass: do i_one_pass = 1, 1
! check association
if (i.ref_cnt == 0 .or. &
.not. associated (glob_targ)) then
return_stat = NO_ASSOC
exit one_pass
else if (.not. associated (ptrnt_to_targ, &
glob_targ)) then
return_stat = BAD_ASSOC
exit one_pass
end if
if (i.ref_cnt > 1) then
! further associations remain, only nullify
call Nullify (ptrnt_to_targ)
else if (i.ref_cnt == 1) then
! final association
call nullify (ptrnt_to_targ)
deallocate (glob_targ, stat=alloc_stat)
if (alloc_stat /= 0) return_stat = DEALLOC_ERR
end if
! (Alternative : F2008, end block one_pass statement)
```



```
end do one_pass
end subroutine Deallocate_ptr
subroutine Nullify_ptr (ptrn_to_targ)
   integer (kind=kind (glob_targ)), intent (in out), &
      pointer :: ptrn_to_targ (:)
   nullify (ptrn_to_targ)
   i_ref_cnt = i_ref_cnt - 1
end subroutine Nullify_ptr
function Pnt_at_glob_targ () result (ptrn_to_targ)
   integer (kind=kind (glob_targ)), pointer :: &
      ptrn_to_targ (:)
   i_ref_cnt = i_ref_cnt + 1
   ptrn_to_targ => glob_targ
end function Pnt_at_glob_targ
end module Global_target_mod
```

#### 90. 使用过程指针调用具有相同接口的不同子程序

Beginning with Fortran 2003, programmers can use procedure pointers. You use them to choose between two or more subprograms that have identical interfaces. In this rule, we discuss general procedure pointers and reserve that for derived-type procedure pointer components to Rule 144.

自 Fortran 2003 起，程序员可以使用过程指针。您可以使用它们在两个或多个具有相同接口的子程序之间进行选择。在本规则中，我们讨论一般过程指针，并将派生类型过程指针组件留给规则 144。

The language has long possessed a restrictive and unchecked method for accomplishing this task: You could pass the name of subprogram as an actual argument and then invoke the dummy argument in the called procedure. In the following snippet of code, written in FORTRAN 77 style, SUB1 and SUB2 are two different subroutines with the same interface, a single REAL dummy argument. The name of the subroutine passed as an argument to subroutine CALPRC depends of the value of an integer variable ICALL. Subroutine CALPRC invokes the subroutine whose name was passed to it in dummy argument SUBARG.

该语言长期以来一直拥有一种限制性且未经检查的方法来完成此任务：您可以将子程序名称作为实际参数传递，然后在被调用过程中调用虚拟参数。在以下用 FORTRAN 77 风格编写的代码片段中，SUB1 和 SUB2 是两个具有相同接口的不同子程序，具有一个 REAL 类型的虚拟参数。传递给子程序 CALPRC 作为参数的子程序名称取决于整数变量 ICALL 的值。子程序 CALPRC 调用通过虚拟参数 SUBARG 传递给它的子程序。

```
SUBROUTINE TOPPRC (ICALL)
   IMPLICIT NONE
   INTEGER ICALL
   EXTERNAL SUB1, SUB2
   IF (ICALL .LT. 0) THEN
      CALL CALPRC (SUB1)
   ELSE
      CALL CALPRC (SUB2)
   ENDIF
END
```

```
SUBROUTINE CALPRC (SUBARG)
    IMPLICIT NONE
    EXTERNAL SUBARG

    REAL A
    ...
    CALL SUBARG(A)
    ...
END
```

In the following code, procedure pointers are used to choose between two possible versions of a subprogram based on the value of a state variable debug_on. The standard permits the use of optional arguments in the interface; hence, the calls can be different even though the interfaces must be identical, and this is demonstrated.

在以下代码中，过程指针用于根据状态变量 debug_on 的值在子程序的两个可能版本之间进行选择。标准允许在接口中使用可选参数；因此，尽管接口必须相同，调用可以不同，这一点已得到演示。

#### Listing 7.3: Program Proc_point_test

#### 清单 7.3：程序 Proc_point_test

```
module Calc_mod
implicit none
private
public :: Calc_debug , Calc_normal , Calc_proc

! set up an interface to be used by the procedure
! statement that declares the procedure pointers.
interface
    function Calc_proc (real_arg , opt_format) &
        result (ret_val)
        real , intent (in) :: real_arg
        character (*) , intent (in) , optional :: opt_format
        real :: ret_val
    end function Calc_proc
end interface

contains

! two functions whose interfaces conform to the
! interface to Calc_proc.
function Calc_debug (arg1 , opt_format) &
    result (ret_val)
    real , intent (in) :: arg1
    character (*) , intent (in) , optional :: opt_format
    real :: ret_val
    ret_val = 0.0
    print * , "with debug"
    ...
end function Calc_debug
```

```
function Calc_normal (arg1, opt_format) &
result (ret_val)
real, intent (in) :: arg1

! not used, but must be present.
character (*), intent (in), optional :: opt_format
real :: ret_val
ret_val = 0.0
print *, "normal"
...
end function Calc_normal
end module Calc_mod
```

```
program Proc_point_test
use Calc_mod, only : Calc_debug, Calc_normal, &
Calc_proc
implicit none

! declare procedure pointer that points to
! procedures whose interface conforms to the
! interface of Calc_proc.
procedure (Calc_proc), pointer :: &
calc_func_ptr => null ()
real :: func_value = 0.0, real_arg = 0.0
integer :: i_two_pass
logical :: debug_on = .false.

do i_two_pass = 1, 2
if (debug_on) then
calc_func_ptr => Calc_debug
else
calc_func_ptr => Calc_normal
end if
select case (i_two_pass)
case (1)
func_value = calc_func_ptr (real_arg)
debug_on = .not. debug_on
case (2)
func_value = calc_func_ptr (real_arg, "(G15.8)")
end select
end do
end program Proc_point_test
```

The program output is:

normal
with debug

程序输出为：

normal
with debug

### 7.3 Dynamic Data Attributes

### 7.3 动态数据属性

#### 91. Where possible and appropriate, use the intrinsic function kind in conjunction with the intrinsic conversion functions int , real , and cmplx when converting types.

#### 91. 在可能且适当的情况下，转换类型时将内置函数 kind 与内置转换函数 int、real 和 cmplx 结合使用。

Several situations exist where it may be useful to use the kind intrinsic function in conjunction with intrinsic functions such as int , real , and cmplx . This can help clarify potential portability, scalability, or accuracy problems inherent in the default type conversion rules.

存在几种情况，将 kind 内置函数与 int、real 和 cmplx 等内置函数结合使用可能很有用。这有助于澄清默认类型转换规则中固有的潜在可移植性、可扩展性或准确性问题。

In arithmetic expressions involving mixed data types, the basic rule is that less precise types, meaning those with less precision or those requiring fewer storage units, are converted to the more precise type; they are “promoted.” The following code assumes that both the default integer kind and default real kind occupy four bytes of memory. The code defines two named constants using the intrinsic functions selected_int_kind and selected_real_kind . The integer kind corresponds to a single-byte integer; the real kind to double precision, requiring eight bytes of storage. The declaration of four variables, two integers, and two reals follow.

在涉及混合数据类型的算术表达式中，基本规则是精度较低的类型（即精度较低或所需存储单元较少的类型）会转换为更精确的类型；它们会被“提升”。以下代码假设默认整数类型和默认实数类型均占用四个字节的内存。代码使用内置函数 selected_int_kind 和 selected_real_kind 定义了两个命名常量。整数类型对应单字节整数；实数类型对应双精度，需要八个字节的存储空间。以下是四个变量（两个整数和两个实数）的声明。

```
! establish named constants for two non-default integers
! and one non-default real.

integer , parameter :: BYTE_1INT = selected_int_kind (2)
integer , parameter :: D_PREC = &
selected_real_kind (15, 307)

real :: x_def_real
real (D_PREC) :: y_doub
integer :: i_def_int
integer (BYTE_1INT) :: j_byte_int
```

The next section of code presents four mixed arithmetic expressions, with comments describing the promotions.

代码的下一部分展示了四个混合算术表达式，注释描述了提升过程。

```
! Promote i_def_int to default real
x_def_real + i_def_int

! Promote j_byte_int to default integer
j_byte_int * i_def_int

! Two expressions, each in parentheses,
! Promote result of the second to default real.
(x_def_real + i_def_int) * (i_def_int - j_byte_int)

! Promote result from default real to D_PREC.
y_doub = x_def_real + i_def_int
```

When kind type parameters were introduced in Fortran 90, an optional kind argument was introduced to the intrinsic functions that convert data types. It is possible to think of the conversions the program is performing in the previous expressions as implicit use of these conversion functions. Using them, the last expression would be:

当 Fortran 90 引入种类类型参数时，可选的 kind 参数被引入到转换数据类型的内置函数中。可以将前面表达式中程序执行的转换视为这些转换函数的隐式使用。使用它们，最后一个表达式将是：

```
y_doub = real (x_def_real +
&    real (i_def_int , kind=kind (x_def_real) ), &
&    kind=kind (y_doub))
```

You can override the default conversion behavior by using these conversion functions; when you do, use the kind function. Here, for example, the requirement is to add the truncated value of a real number to whole number m_int.

您可以通过使用这些转换函数来覆盖默认转换行为；这样做时，请使用 kind 函数。例如，这里的要求是将实数的截断值加到整数 m_int 上。

```
! No change required if kind of m_int is changed.
i_def_int = m_int + int (x_def_real , kind (m_int) )
```

There exists one type of conversion where you do not use the kind function. You may need to convert the type or the kind of an actual subprogram argument. In the following two lines, the real kinds WORK_PREC and SING_PREC are not the same:

存在一种转换情况不需要使用 kind 函数。您可能需要转换实际子程序参数的类型或种类。在以下两行中，实数种类 WORK_PREC 和 SING_PREC 不相同：

```
real (WORK_PREC) :: temperature
...
call Sub_1 ( real (temperature , kind=SING_PREC ) )
```

Another opportunity for using the kind function occurs in the case construct. Here is an example where the execution branches based on the type of line being processed.

使用 kind 函数的另一个机会出现在 case 构造中。以下是一个示例，其中执行根据正在处理的行的类型进行分支。

```
subroutine Process_line (this)
...
type (line_t), intent (in) :: this
...
select case (this%line_type)
case (SOLID)
...
case (DASHED)
...
case default
...
end select
...
end subroutine Process_line
```

Here, line_type is an integer component of type line_t, and SOLID and DASHED are named constants. The standard requires that all the case-selector entities, such as SOLID, be of the same type and kind as the case-expression, this%line_type. To ensure this, the case construct may be written:

在这里，line_type 是类型 line_t 的整数分量，SOLID 和 DASHED 是命名常量。标准要求所有 case 选择器实体（例如 SOLID）必须与 case 表达式 this%line_type 具有相同的类型和种类。为确保这一点，case 构造可以写成：

```
select case (this%line_type , kind=kind (SOLID))
   case (int (SOLID))
   ...
   case (int (DASHED))
   ...
   case default
end select
```

which allows for subsequent changes in the kind of the component line_type without requiring modification to the statements of the construct.

这样可以在以后更改分量 line_type 的种类，而无需修改构造中的语句。

There are several situations where explicitly using the conversion functions, even though they are not required, are worthwhile because they mark potential problem spots.

存在几种情况，即使不需要，显式使用转换函数也是有价值的，因为它们标记了潜在的问题点。

The first occurs when the program converts from a higher precision number to a lower precision one, that is, the data is “narrowed.” With floating-point numbers, the danger is, at best, a loss of precision; at worst, the generation of a floating-point overflow exception. Using the variables x_def_real and y_doub that were declared in the previous code, the following code will generate such an exception (see Section 13.3):

第一种情况发生在程序将高精度数字转换为低精度数字时，即数据被“收窄”。对于浮点数，危险最轻是精度损失；最严重是生成浮点溢出异常。使用前面代码中声明的变量 x_def_real 和 y_doub，以下代码将生成此类异常（参见第 13.3 节）：

```
real (D_PREC), parameter :: HUGE_DP = huge &
   (1.0_D_PREC)
y_doub = HUGE_DP
x_def_real = y_doub
```

It is best to signal to the reader that the program is executing a mixed-precision operation requiring converting a floating-point number, with the danger of raising an exception or losing precision, and to explicitly use the conversion function with the kind argument.

最好向读者表明程序正在执行需要转换浮点数的混合精度操作，存在引发异常或丢失精度的危险，并应显式使用带 kind 参数的转换函数。

```
x_def_real = real (y_doub , kind (x_def_real) )
```

A more egregious problem can occur when converting integer values. Using the variable j_byte_int that uses one byte of storage, the following code will not work, meaning the expected assignment will not be correct because the number on the right-hand side is too large to be expressed by a single-byte integer.

转换整数值时可能会出现更严重的问题。使用占用一个字节存储空间的变量 j_byte_int，以下代码将无法工作，这意味着预期的赋值将不正确，因为右侧的数字太大，无法由单字节整数表示。

```
i_def_int = 20000
...
j_byte_int = i_def_int
```

Making the problem worse, Fortran is silent with integers; no warning will be issued or exception raised, but the number will not be correct. To point out the potential problem, write this using the conversion function using the kind argument.

更糟糕的是，Fortran 对整数保持沉默；不会发出警告或引发异常，但数字将不正确。为指出潜在问题，请使用带 kind 参数的转换函数来编写此代码。

```
j_byte_int = int (i_def_int , kind (j_byte_int) )
```



使用带可选 kind 参数的转换函数来澄清代码的第二种情况，是所有返回数组大小或数组元素索引信息的内部函数，这些函数以默认整数返回。这些函数包括 size、ubound、maxloc 等等。如果数组的大小超过了默认整数能存储的值，使用这些函数可能会返回错误的值。这尤其适用于大型多维数组。因此，如果以下数组 my_array 的大小超过了默认整数能存储的最大数，以下代码的第一行会产生错误结果；第二行至少指出了潜在问题。

```
i_def.int = size ( my_array )
i_def.int = int ( size ( my_array ), kind ( i_def.int ) )
```

最后一种情况涉及数值内部函数 real（将数字转换为实型）和 cmplx（将一个或两个实数转换为复数）。这里的问题是，这些函数始终返回默认 kind 的数字，无论输入参数的 kind 如何。这可能导致静默的精度损失或浮点异常。要覆盖此行为，必须指定结果的 kind，如以下代码中的第二个赋值所示：

```
! WORK_PREC is not default real.
integer, parameter :: WORK_PREC = &
selected_real_kind (14, 300)
complex (kind=WORK_PREC) :: c_complex
real (kind=WORK_PREC) :: x, y
...
c_complex = cmplx (x, y)
...
c_complex = cmplx (x, y, kind=WORK_PREC)
```

#### 92. 使用 Fortran 内部函数 lbound 和 ubound 确定使用 do 构造进行迭代的上下限，以及使用 forall 和 where 语句及 forall 和 where 构造进行数组赋值的上下限。

如果遵循此规则，对数组的维度和边界的更改只需对代码进行微小修改。它还有助于避免无意中引用越界数组元素，并使循环更加自包含。在已知下界为 1 的情况下，也可以使用 size 内部函数作为上界。

在下一个第一个示例中，对三维体元素数组进行循环，其一个组件（未全部显示）是元素中心的流体流速向量。程序调用一个计算元素雷诺数的函数，如果其值超过某个限制，则会高亮显示该部分。第二个示例显示了一个使用 `forall` 语句的赋值：

```
type, public :: vo_element_t
  real :: velocity(3)
  ...
    other components
contains
  procedure :: Comp_rey_no
  procedure :: Highlight_section
end type vo_element_t

integer :: jstrm, jxstrm, jdepth

! loop surface to bottom, left bank to right bank,
! upstream to downstream
do jdepth = lbound(vols, dim=3), ubound(vols, dim=3)
  do jxstrm = lbound(vols, dim=2), ubound(vols, dim=2)
    do jstrm = lbound(vols, dim=1), ubound(vols, dim=1)
      if (vols(jstrm, jxstrm, jdepth)%Comp_rey_no() &
        >= turb_lim) call vols(jstrm, jxstrm, &
        jdepth)%Highlight_section()
    end do
  end do
end do

forall (i = lbound(amps, dim=1): ubound(amps, dim=1), &
  j = lbound(amps, dim=2): ubound(amps, dim=2), &
  amps(i, j) /= 0.0) &
  y(i, j) = 1.0 / amps(i, j)
```

#### 93. 初始化秩为 2 或更高的数组时，使用内部函数 shape 和 reshape。

以下示例说明如何从向量赋值一个 2x2 数组：

```
real :: bounds(2, 2)
bounds = reshape ([10.0, -10.0, 20.0, -20.0], &
  shape (bounds))
```

#### 94. 在指定子程序虚拟参数和函数结果的 kind 时，利用 Fortran 知道数据类型 kind 这一事实。

`kind` 函数允许你确定数据类型的 kind。在声明虚拟参数和函数结果的 kind 时，可以利用这一点。在编写设置和获取组件值的访问子程序时，这尤其有用。如果需要将 real_a 的 kind 更改为不同精度的实数，则无需修改以下两个子程序。

```
module Mod_a
  implicit none
  private
  type, public :: typea_t
    real (selected_real_kind (15, 307)), private :: &
      real_a
  contains
    procedure :: Get_real_a
    procedure :: Set_real_a
  end type typea_t
  contains
  function Get_real_a (this, result (return_value))
    class (typea_t), intent (in) :: this
    real (kind (this%real_a)) :: return_value
    return_value = this%real_a
  end function Get_real_a
  subroutine Set_real_a (this, set_value)
    class (typea_t), intent (in out) :: this
    real (kind (this%real_a)), intent (in) :: set_value
    this%real_a = set_value
  end subroutine Set_real_a
end module Mod_a
```

### 7.4 控制流

#### 95. 在所有 allocate 和 deallocate 语句中始终包含 stat = 选项；始终检查其值。

标准规定，如果在使用 allocate 语句为指针或可分配数据实体分配内存，或使用 deallocate 语句释放内存时，语句中未包含 stat = 选项，程序将在遇到问题时停止。从用户角度来看，这与程序崩溃相同。使用 stat = 选项可以优雅地失败。从 Fortran 2003 开始，还可以在这两个语句中使用 errmsg = 选项，以便在发生错误时获取说明性消息。

```
use iso_fortran_env, only : ERROR_UNIT
integer, parameter :: ERR_MSG_LEN = 200
character(*), parameter :: PROC_NAME = "Calc_temp: "
integer, allocatable :: int_ary(:)
character (ERR_MSG_LEN) :: alloc_err_msg
integer :: alloc_stat, ary_size
...
ary_size = 10
if (.not. allocated(int_ary)) then
   allocate (integer :: int_ary(ary_size), &
   stat=alloc_stat, errmsg=alloc_err_msg)
if (alloc_stat /= 0) then
   write (ERROR_UNIT, "(A)") PROC_NAME // &
   trim (alloc_err_msg)
   ... code handling the failed allocation
end if
end if
```

处理错误情况并将控制权连同错误状态指示返回给调用者，在编写单元测试时也有帮助，以便可以测试正常和错误情况。

#### 96. 在分配或释放可分配实体之前，使用 allocated 内部函数检查其状态。

为已分配的可分配实体分配内存或为未分配的实体释放内存是错误的。使用 allocated 函数可以通过测试变量的分配状态来避免此错误（另见规则 79、80 和 95）。

```
integer, allocatable :: flow_grid(:, :)
integer :: alloc_stat
...
if (allocated(flow_grid)) then
   deallocate(flow_grid, stat=alloc_stat)
...
end if
```

#### 97. 编写所有索引秩为 2 或更高的数组的循环，使最内层（第一）秩首先变化，然后是下一层循环，依此类推。

为了执行计算，数据在计算机主存储器和中央处理器（CPU）之间传输。处理器的工作速度远快于内存与 CPU 之间的数据传输速率，快两个数量级或更多。为了缓解此问题，缓存内存单元被放置在 CPU 和主内存之间的数据通道中。它们与 CPU 之间的数据传输速率比从主内存更快；如果数据可以保留在缓存内存中，整体计算速度会提高。实现这一点的一种方法是传输连续数据，即占据连续内存地址的数据（参见规则 98）。Fortran 在内存中存储数组，使得第一个下标遍历其所有可能值，然后是第二个、第三个，依此类推。这是



与C/C++相反。对于秩2数组，这是列序。为了避免内存引用中的大跳跃（这会导致缓存内存使用不佳，并伴随执行时间增加），请按示例所示的适当顺序安排循环以变化索引：

```
do j_col = 1, ubound (a, dim=2)
   do i_row = 1, ubound (a, dim=1)
      a(i_row, j_col) = i_row * a(i_row, j_col) + j_col
   end do
end do
```

#### 98. 尽可能将连续属性赋给假形数组和数组指针以提高性能。

连续属性（Fortran 2008新增）允许程序员协助编译器（参见参考文献[43]）。赋予此属性的假形数组虚拟参数可以与连续实际参数进行参数关联，而赋予此属性的指针只能与连续目标进行指针关联。

连续数组在内存中占据连续位置。如果编译器知道数组是连续的，它可以生成优化代码，并在调用子程序时避免不必要的数据复制。因此，尽可能按如下所示赋予此属性：

```
real , intent (in) , contiguous :: contig_array_arg (:)
integer , pointer , contiguous :: int_ptr (:)
```

例如，您可以创建两个子程序，除了接口外完全相同：第一个将使用前一个示例中显示的参数contig_array_arg；第二个将使用不具有连续属性的参数。

```
subroutine Calc_vort_fast (vort , contig_array_arg)
   real , intent (in out) :: vort(:)
   real , intent (in) , contiguous :: contig_array_arg (:)
end subroutine Calc_vort_fast
```

```
subroutine Calc_vort_slow (vort , non_contig_array_arg)
   real , intent (out) :: vort(:)
   real , intent (in) :: non_contig_array_arg (:)
end subroutine Calc_vort_slow
```

您将使用连续数组调用第一个子程序，使用非连续数组调用第二个子程序。这可以使用Fortran 2008新增的内置函数is_contiguous轻松确定，该函数返回一个逻辑标量，指示数组是否连续：

```
if (is_contiguous (array_1)) then
   call Calc_vort_fast (vort_vals , array_1)
else
  call Calc_vort_slow ( array_1 , vort_vals )
end if
```

#### 99. 对构成if结构的标量逻辑表达式的所有逻辑测试进行编码，以确保它们始终能够成功执行。

与C等其他一些语言不同，Fortran在if结构和语句中测试逻辑表达式时不需要“短路”。在某些情况下，这需要嵌套if块。包含以下代码的程序（带有第一个if块结构）在调用Sub_a且未提供可选参数时很可能会崩溃。if结构需要像嵌套块中所示那样分为两个。

```
subroutine Sub_a ( arg_1 , switch )
  real , intent (in out) :: arg_1
  integer , intent (in) , optional :: switch
  ! Incorrect code:
  if ( present ( switch ) .and. switch > 0 ) then
    ...
  end if
  ! Correct code:
  if ( present ( switch ) ) then
    if ( switch > 0 ) then
      ...
    end if
  end if
```

在下一个示例中，两个数之差的平方根在同一个逻辑表达式中被测试，同时也测试差的符号以查看其是否为正。这也需要分离为嵌套块：

```
real :: a , b
! Incorrect
if ( a > b .and. sqrt ( a - b ) > 1.0 ) then
! Correct
if ( a > b ) then
  if ( sqrt ( a - b ) > 1.0 ) then
```

#### 100. 使用单遍循环以避免深层嵌套结构。

经常会出现需要执行一系列检查的情况。在每个步骤中，存在两种条件之一：没有错误，执行可以继续；或者存在某种错误条件，程序的执行流程从正常的无错误流程分支出来。这可能导致代码在骨架形式上如下所示：

```
if (error.flag1 /= 0) then
    call Log_error (error.table , error.flag1)
else
    ...
    if (error.flag2 /= 0) then
        call Log_error (error.table , error.flag2)
    else
        ...
        if (error.flag3 /= 0) then
            call Log_error (error.table , error.flag3)
        else
            ! normal error-free program flow
        end if
    end if
end if
```

这会导致过多的缩进，逻辑变得复杂。一种可能的替代方案是使用仅迭代一次的标记循环，并使用exit语句从中分支出来：

```
this_block: do i = 1, 1
    if (error.flag1 /= 0) then
        call Log_error (error.table , error.flag1)
        exit this_block
    end if

    if ... (error.flag2 /= 0) then
        call Log_error (error.table , error.flag2)
        exit this_block
    end if

    if ... (error.flag3 /= 0) then
        call Log_error (error.table , error.flag3)
        exit this_block
    end if

    ! normal program flow
end do this_block
```

Fortran 2008引入了理想的解决方案，即块结构，为程序员提供了更优雅的替代方案：不要使用单遍循环来包围上述代码，而是使用块结构。变量也可以在块结构内声明，在这种情况下，它们的作用域仅限于该结构。

```
this_block : block
    ! scope of i_stage limited to block
    integer :: i_stage
    ...   ! code with multiple exit points
    exit this_block
    ...   ! normal program flow
end block this_block
```

### 7.5 字符串表达式

#### 101. 为了可移植性，使用词汇比较函数lle、llt、lge和lgt来比较字符串。

如果您的程序有可能在多个平台上使用，而这些平台的默认字符集可能与程序开发所用的字符集不同，请编写：

```
if ( lle ( string1, string2 ) ) ...
```

而不是像下面这样使用关系运算符<：

```
if ( string1 < string2 ) ...
```

原因在于，“排序序列”（字母、数字和特殊字符的顺序）在不同字符集之间有所不同，但标准要求“字母顺序”，因此A < B ... < Z。关系运算符使用本机字符集的顺序。当该顺序发生变化时，例如，在使用ASCII字符集的机器上开发的程序在使用EBCDIC字符集的机器上运行时，程序的结果可能与预期结果不同。

char和ichar内置函数也存在相同的问题。这些函数将字符转换为机器默认字符集的数字序数，并反过来转换。由于序数在不同字符集之间可能有所不同，因此通常最好直接以ASCII字符集的术语来指定它们。achar和iachar内置函数用于在ASCII数值和当前使用的任何字符集之间进行内部转换。

以下是一个将字符串转换为小写的简单函数。它是以ASCII字符集的术语编写的。为了可移植性，它使用achar和iachar来确保它可以在其他字符集上工作。

#### 列表7.4：函数To_lower

```
elemental function To_lower ( string ) result &
    (return_string)
    character (len=*), intent (in) :: string
    character (len=len (string)) :: return_string

integer , parameter :: UPPER_A = iachar ('A'), &
UPPER_Z = iachar ('Z')
integer , parameter :: DELTA_LOWER_UPPER = &
iachar ('a') - iachar ('A')

integer :: c
integer :: i

do i = 1, len (string)
c = iachar (string(i:i))
if (c >= UPPER_A .and. c <= UPPER_Z) &
c = c + DELTA_LOWER_UPPER
return_string(i:i) = achar (c)
end do
end function to_lower
```

需要注意的是，虽然编写本文时大多数计算机使用ASCII字符集，但较新的编码（如Unicode）正在开发中。Fortran允许非默认字符种类。与数值种类一样，对非默认种类的支持因编译器而异。

```
character(kind=UNICODE_K, len=:), allocatable :: &
unicode_string
```





## 输入和输出

读取数据和写入结果是几乎所有程序中都有的基本操作。Fortran 提供了一组内置的输入/输出（I/O）语句。这些语句通常用于操作位于磁盘驱动器上的数据文件，以及键盘和控制台显示器等设备，操作系统可以以文件方式将这些设备呈现给程序。不同设备具有不同的功能，并非所有操作在每个设备上都受支持。可执行的 I/O 语句分为两组，如表 8.1 所示。

Fortran 一直围绕 read 和 write 语句构建其 I/O 功能。这些语句操作 Fortran "单元"，单元由称为"单元号"的简单基数表示。一个连接到数据文件的单元通常会从连接时起，直到文件关闭，直到使用 close 语句断开连接时止，占用系统资源（如缓冲区和文件描述符）。

### 8.1 一般 I/O 操作

#### 102. 使用内置模块 iso_fortran.env 中的命名常量。

内置模块 iso_fortran.env 提供命名常量，以帮助使应用程序可移植。这些命名常量包括标准输入、输出和错误单元号的值，例如 INPUT_UNIT、OUTPUT_UNIT，以及 iostat 说明符返回的各种值，例如 IOSTAT_END，这是许多 I/O 语句中常见的参数，用于返回一个整数以指示 I/O 操作是成功还是失败（参见规则 104 和 105）。

应始终使用这些命名常量，而不是对 5 和 6 等单元号进行硬编码。

```fortran
use iso_fortran.env

read_points: do
   read (INPUT_UNIT, *, iostat=ioerror) x, y, z
   select case (ioerror)
   case (IOSTAT_END)
      exit
   case default
      write (ERROR_UNIT, *) "input error encountered"
```

| 语句 | 用途 |
|---|---|
| | 主要语句 |
| close | 从单元号释放文件 |
| inquire | 获取文件和单元的信息 |
| open | 将文件与单元号关联 |
| print | 将格式化数据写入默认输出单元 |
| read | 从单元读取格式化和非格式化数据 |
| write | 将格式化和非格式化数据写入单元 |
| | 辅助语句 |
| backspace | 将顺序访问单元定位回一条记录 |
| endfile | 写入顺序“文件结束”记录（已废弃） |
| flush | 确保任何缓冲与单元之间的一致性 |
| rewind | 将顺序访问单元定位到其开头 |
| wait | 等待异步 I/O 操作完成 |

```fortran
stop 1
end select
...
end do read_points
```

#### 103. 将单元号作为资源进行管理。

所有用户定义的单元号都应集中管理。模块是为此目的的便利场所。至少，应为每个单元号提供命名常量，例如 GRID_UNIT、TEMP_UNIT 等，如下列模块 Lun_mod 的开头所示。Fortran 处理器通常预定义 5 和 6 等个位数单元号，且实现各不相同。因此，代码从单元 10 开始以避免它们：

#### 清单 8.1：模块 Lun_mod

```fortran
module Lun_mod
  implicit none

  ! Use enumerators to provide unique ordinals.
  enum, bind (C)
    enumerator :: NO_UNIT = -1, &
      GRID_UNIT = 10, TEMP_UNIT, PRESSURE_UNIT, &
      LU_LOWER, LU_UPPER = 99
  end enum

  private
  public :: GRID_UNIT, Get_LUN, PRESSURE_UNIT, TEMP_UNIT

  integer, parameter :: PRESET_ERROR = 1
```

```fortran
contains
subroutine GetLUN (lun, io_stat)
    integer, intent (out) :: lun
    integer, intent (out) :: io_stat

    integer :: i
    logical :: is_open

    ! Preset error condition.
    io_stat = PRESET_ERROR
    lun = NO_UNIT
    do i = LU_LOWER, LU_UPPER
        inquire (unit=i, opened=is_open)
        if (.not. is_open) exit
    end do

    if (i <= LU_UPPER) then
        ! Found an unused unit.
        io_stat = 0
        lun = i
    end if

end subroutine GetLUN
end module Lun_mod
```

在许多单元号被打开和关闭的应用程序中，或者在可能与任意数量的应用程序混合使用的库例程中，最好开发一个按需分配单元号的例程。在 `open` 语句之前，可以调用一个例程来搜索一系列单元号，找出当前未使用的一个。可使用 `inquire` 语句为此目的。前一个模块中的子程序 `GetLUN` 执行此任务。

此代码存在两个潜在问题：命名常量可能需要针对不同的处理器进行调整；并且 `GetLUN` 不是原子的，可能在诸如 OpenMP 之类的并发编程环境中失败。

为了至少部分解决后一个问题，`GetLUN` 过程需要记住它已分配哪些单元号，或许可以通过模块作用域中的私有数组实现。需要配套的 `Free_LUN` 例程，在使用 `close` 语句后将单元号标记为未使用。

为了彻底避免这些问题，Fortran 2008 允许 `open` 语句分配一个唯一的单元号，并将其返回以供后续 I/O 语句（如 `read` 和 `write`）使用。此功能通过 `newunit` 说明符指定。返回的单元号为负值，以避免与用户定义的单元号冲突，用户定义的单元号必须是非负整数。

```fortran
open (newunit=elev_unit, file='elevation_data.txt', ...)
read (unit=elev_unit, iostat=ierr) elevations
```

#### 104. 在所有输入/输出语句中使用可选的 iostat= 说明符，以验证操作是否成功并控制程序流程。

始终考虑检查输入/输出（I/O）操作的成功或失败。read、write、open、close、backspace、endfile、rewind 和 inquire 语句均接受可选的 iostat= 说明符。替代方案是让程序在出错时中止，这可能妨碍适当的单元测试。它也无法实现“用户友好”的应用程序（参见规则 118）。

通常，open 语句以及单元上的第一个 read 或 write 语句最容易发生文件访问错误。read 语句特别容易受到其他程序创建的错误输入文件的影响。在输出方面，检查 iostat= 对小文件可能不太重要。但是，在写入大量输出时，操作可能受可用磁盘空间或其他设备限制的影响，因此应进行检查。

iso_fortran.env 内置模块包含两个命名常量，可与 iostat= 说明符配合使用。它们是 IOSTAT_END（遇到文件结束条件时 iostat 返回的值）和 IOSTAT_EOR（遇到记录结束条件时的值）。（IOSTAT_EOR 用于使用 advance="no" 进行部分记录处理。）此外，可以使用 iomsg= 说明符获取与 iostat= 值关联的错误消息（参见规则 102）。

下面是一个示例，演示如何在读取包含未知数量记录的文件时，将这些命名常量和 iomsg= 与 read 语句配合使用。可以使用 iostat= 说明符返回的值来终止读取（参见规则 80）。

```fortran
use iso_fortran.env, only : IOSTAT_END, IOSTAT_EOR

integer, parameter :: READ_UNIT = 10, IOMSG_LEN = 200, &
   NAME_LEN = 50
character (len=IOMSG_LEN) :: io_msg
character (len=NAME_LEN) :: emp_name
integer :: io_stat, emp_id, no_recs
real :: salary

! read and count input records.
no_recs = 0
read_input: do
   read (unit=READ_UNIT, fmt="(i9, a, f10.3)", &
      iostat=io_stat, iomsg=io_msg) emp_id, &
      emp_name, salary
   ! input read: (end-of-record constitutes an error)
   select case (io_stat)
      case (-1, IOSTAT_EOR)
         call Process_err (READ_UNIT, io_stat, io_msg)
      case (IOSTAT_END)
         call Process_end_of_input (no_recs)
      case default
   end select

   ! have a record, so count it and process it.
   no_recs = no_recs + 1
   call Process_name (emp_id, trim(emp_name), salary, &
                      no_recs)
end do read_input
```

#### 105. 对所有数据文件使用 open 和 close 语句。

所有数据文件都应有关联的 open 语句来动态打开文件。open 语句还用于记录文件、其访问方式和用法。应避免重新连接的单元号，INPUT_UNIT、OUTPUT_UNIT 和 ERROR_UNIT 除外，原因有二：它们不具备自文档化特性，且不同 Fortran 环境之间的实现差异很大。虽然 open 语句中唯一必需的说明符是用于单元号的 unit，但应使用更多说明符以发挥其文档价值。特别推荐所有文件使用以下说明符：

- file（文件名）
- access（“sequential”、“direct”、“stream”）
- status（“new”、“old”、“unknown”、“replace”、“scratch”）
- action（“read”、“write”、“readwrite”）
- iostat（用于处理错误）
- iomsg（用于提供错误消息文本）

status 和 action 说明符允许运行时库尽早检查文件的预期状态。

下面是演示打开文件并从中读取的代码。它使用了 iomsg 和 Fortran 2008 newunit 说明符，以及先前描述的一些常见说明符。

#### 清单 8.2：子程序 Process_elev_file

```fortran
subroutine Process_elev_file ()
   use iso_fortran.env, only : ERROR_UNIT
   integer, parameter :: IOMSG_LEN = 200
   character (*), parameter :: ELEV_FILE = 'elev_data.txt'
   character (len=IOMSG_LEN) :: iotext
   integer :: ioerr, elev_unit

   open (newunit=elev_unit, file=ELEV_FILE, &
```



```
status='old', action='read' , iostat=ioerr , &
iomsg=io_txt)
if (ioerr /= 0) then
write (ERROR_UNIT, *) 'problem opening: ' , &
ELEV_FILE, 'for reading.'
write (ERROR_UNIT, *) 'message : ' , &
trim (io_txt)
stop ! Or return an error to the caller.
end if
do
read (elev_unit , *, iostat=ioerr, iomsg=io_txt) &
height , temperature , pressure
if (ioerr /= 0) exit
end do
if (ioerr /= IOSTAT_END) then
write (ERROR_UNIT, *) 'problem reading: ', ELEV_FILE
write (ERROR_UNIT, *) 'message : ' , &
trim (io_txt)
stop 2 ! Or return an error to the caller.
end if
end subroutine Process_elev_file
```

#### 106. 使用 inquire 语句计算直接访问记录长度。

直接访问文件具有固定长度的记录。记录大小必须在 open 语句中使用 recl 说明符指定。recl 说明符中使用的单位称为文件存储单元或 FSU。FSU 的度量方式由实现定义。通常它要么是字符的大小（例如，8 位字节），要么是数值存储单元 NSU 的大小（例如，许多现代计算机上通常为 32 位）。当 I/O 列表由不同数据类型组成，每种类型都有特定的对齐要求时，也常难以可靠地计算总记录大小。编译器对机器和环境特定的填充要求也会有所不同。

为了以可移植的方式计算记录的大小，应使用 inquire 语句。在这种模式下，inquire 语句的写法很像文件的 read 或 write 语句，因为它有一个 I/O 列表。给定 I/O 列表的记录长度通过 recl 值返回。

```
character (len=DESCRIPTION_LEN) :: fil_txt
real :: x_pos, y_pos, z_pos
integer :: point_recl, i_rec, ioerr, point_unit
character (len=IOMSG_LEN) :: msg_txt
...
inquire (recl=point_recl) fil_txt, x_pos, y_pos, z_pos
open (unit=point_unit , file='points_file' , &
access='direct' , recl=point_recl , status='old' , &
action='read' , iostat=ioerr , iomsg=msg_txt)
...
read ( point_unit , rec=i_rec , iostat=ioerr , &
iomsg=msg_txt) fil_txt , x_pos , y_pos , z_pos
```

#### 107. 读写数组时，仅在需要更改默认存储顺序时才使用隐含循环。

读写整个数组时，在 I/O 列表中应使用数组名，而非隐含 do 循环。隐含 do 循环可能难以阅读。此外，有些编译器已知会按元素逐个调用其内部 I/O 库，这可能在大文件上导致隐藏的性能问题。只需简单地写出数组名，代码就清晰且执行迅速。以下有两个示例：一个展示完整矩阵，第二个展示数组节（参见规则 31）：

```
integer :: my_data(:,:)
integer :: io_err
character (len=IOMSG_LEN) :: msg_txt
...
write (unit=data_unit, iostat=io_err , &
iomsg=msg_txt) my_data
```

```
integer :: my_data(:,:)
integer :: i1 , i2 , j1 , j2
...
write ( unit=data_unit ) my_data(i1:i2 , j1:j2)
```

隐含 do 应保留用于不需要正常 Fortran 列优先存储顺序的情况。以下代码构建运行时格式，然后按行写出矩阵：

```
real :: result_table(:,:)
character(FRMT_LEN) :: fmt
integer :: i , j
! Print the table in human readable form.
write (fmt , '(a , i0 , a)' ) '(' , &
ubound (result_table , dim=2) , 'f8.4')'
do i = 1 , ubound (result_table , dim=1)
write (*, fmt) (result_table(i , j) , &
j=1 , ubound (result_table , dim=2) )
end do
```

#### 108. 写入和读回数据文件时使用相同的格式和 I/O 列表。

程序将中间数据写入文件，然后在稍后读回结果，这是常见的情况。读取程序可以是写入文件的同一程序，也可能是由不同作者编写的不同程序。

write 语句中的 I/O 列表应与相应的 read 语句中的 I/O 列表相同。这确保写出的数据项和记录长度与读回数据时预期的一致。例如：

```
write (temp_unit, iostat=io_error) i, j, k, r, s, t
...
read (temp_unit, iostat=io_error) i, j, k, r, s, t
```

有时 I/O 列表会有细微差别，但仍可以尽可能地排列得肉眼相近。此示例在写出数组本身之前先写出数组的大小。读取程序预期先读取数组的大小，为它们分配空间，然后再读取数组。

```
write (temp_unit, iostat=io_error) size (arr1) &
write (temp_unit, iostat=io_error) arr1, arr2
...
rewind (temp_unit, iostat=io_error)
read (temp_unit, iostat=io_error) arr1_len, arr2_len
allocate (arr1 (arr1_len), stat=alloc_error)
allocate (arr2 (arr2_len), stat=alloc_error)
read (temp_unit, iostat=io_error) arr1, arr2
```

使用格式化 I/O 时，命名字符常量和一般字符串可以作为传统格式语句的替代方案。这些方法的优点在于它们可以位于模块作用域，以便在过程之间使用通用定义。当写为命名常量时，编译器通常会像检查格式语句一样彻底地检查格式中的错误。

#### 109. 每个数据传输语句只读写单个数据记录。

在格式化 I/O 中，如果在一个 write 语句中执行多个操作，格式规范可能会变得相当复杂。建议每个数据传输语句只写入或读取单个记录，以使代码更易于理解。在读取时，如果需要跳过记录，可以作例外。发生这种情况时，应插入注释说明正在跳过的内容，如下所示（"Cmnt-1"）：

```
write (rep_unit, *, iostat=io_err) 'Output table:'
write (rep_unit, *, iostat=io_err) &
'index description values'
write (rep_unit, *, iostat=io_err) &
do i = 1, ubound (objects)
write (rep_unit, fmt='(i0, a, f10.4)', &
iostat=io_err) i, objects(i)%description , &
objects(i)%num_value
end do
...
rewind (rep_unit, iostat=io_err)
! *Cmnt-1: comment skipping
read (rep_unit, *, iostat=io_err) ! skip title
read (rep_unit, *, iostat=io_err) ! skip col. title
read (rep_unit, *, iostat=io_err) ! skip hyphens
do i = 1, ubound (objects)
read (rep_unit, '(i0, a, f10.4)', iostat=io_err) &
i, objects(i)%description , objects(i)%num_value
if (io_err /= 0) exit
end do
```

#### 110. 为每个派生类型编写 I/O 例程时，考虑使用定义的派生类型 I/O。

派生类型通常与处理该类型基本操作的过程一起封装在模块中。所有派生类型都应为该类型的对象提供 I/O 例程，至少包括一个用于打印调试信息的例程（参见规则 133）。也可以实现用于写入文件和从输入文件读取的例程。在 Fortran 2003 之前，一组有限的默认规则管辖派生类型的 I/O。从 Fortran 2003 开始，可以使用派生类型 I/O（DTIO）设施，通过指定用户提供的例程来执行类型的 I/O，从而覆盖默认规则。用户提供的 DTIO 例程在类型声明的类型绑定过程部分中指定。它们有一个由 Fortran 标准定义的特定虚拟参数列表。在格式化 I/O 中，DTIO 设施通过在 read 和 write 语句的格式中使用 "DT" 编辑描述符来调用。列表定向和名单列表形式的格式化 I/O 也受支持（参见规则 112）。以下是一个示例：

#### 列表 8.3: 程序 DTIO_demo

```
module My_type_mod
implicit none
private
type, public :: my_type_t
integer :: i, j, k
real :: r, s, t

contains
procedure :: Debug_print
generic :: Print => Debug_print

! DTIO routine
generic :: write (formatted) => Debug_print
end type my_type_t
contains

subroutine Debug_print (this, unit, iotype, v_list, &
iostat, iomsg)
use iso_fortran_env, only : ERROR_UNIT
class(my_type_t), intent(in) :: this
integer, intent(in) :: unit

! iotype is either 'DT' with a user-supplied suffix ,
! 'NAMELIST', or 'LISTDIRECTED'.
! v_list(1...) v_list(6) contain field widths for
! each of the six derived type components,
! Not used in this example.

character(len=*), intent (in) :: iotype
integer, intent (in) :: v_list(:)
integer, intent (out) :: iostat
character(len=*), intent (in out) :: iomsg
integer :: i_pass

iostat = 0
iomsg = ""
! single-pass loop provides exit point.
!(F2008 Alternative: this_block: block)
this_block: do i_pass = 1, 1
write (unit, *, iostat=iostat, iomsg=iomsg) &
my_type_t:
if (iostat /= 0) exit this_block
if ((iotype(1:2) == 'DT' .and. len(iotype) > 2) &
write (unit, *, iostat=iostat, iomsg=iomsg) &
iotype(3:)
if (iotype(3:)
write (unit, *, iostat=iostat, iomsg=iomsg) &
components i, j, k: '%', this%i, &
if (iostat /= 0) exit this_block
write (unit, *, iostat=iostat, iomsg=iomsg) &
r, s, t: '%', this%r, this%s, this%t
end !(F2008 Alternative: end block this_block)
end do this_block
```





```fortran
if ( iostat /= 0 ) then
    write ( ERROR_UNIT, "(A)" ) " print error: " // &
    trim ( iomsg )
    write ( ERROR_UNIT, "(A, I0)" ) " iostat: " , &
    iostat
end if
end subroutine Debug_print
end module My_type_mod
```

```fortran
program DTIO_demo
use My_type_mod
implicit none
type(my_type_t) :: my_object
my_object = my_type_t ( i=4, j=5, k=6, r=42.0, &
    s=43.0, t=44.0 )
write ( *,'(dt = my_object)' ) my_object
write ( *,'(dt )' ) my_object
end program DTIO_demo
```

DTIO的非格式化版本与格式化版本类似。主要区别在于省略了iotype和v_list虚拟参数（参见参考文献[38]和规则117）。

#### 111. 考虑使用异步I/O来提高数据传输速度。

I/O操作通常涉及操作系统的干预。在某些情况下，这些I/O操作可能需要花费大量时间才能完成。以磁盘驱动器等机电设备为例，访问数据的时间可能以毫秒计，而与之相比，中央处理器的操作可能以纳秒的几分之一计。对于键盘等需要人工干预的设备，或者可能定期产生结果的实验室实验，则涉及更长的时间段。

操作系统和运行时库使用各种技术来缓解由I/O设备相对缓慢引起的问题。例如，一种称为“读前”（read ahead）的技术，即从设备获取的数据多于实际需要的数据，将未使用的数据放入“缓冲区”（buffer），希望这些额外数据最终会被用到。这样，后续请求的数据可以直接从内存中获取，而无需等待缓慢的设备再次运行。同样，在写入操作中，使用一种称为“写后”（write behind）的技术配合缓冲，以推迟将数据放置到设备上，直到能够形成一个大请求。这些技术通常对程序员不可见。

然而，有时显式编程I/O操作更高效。其思路是发出一个耗时的读取或写入操作，并在操作完成前重新获得控制权。然后其他有用的工作可以并行进行。在某个时刻，程序可以使用*询问*语句轮询I/O操作，以探测其是否已完成。或者，*等待*和*询问*语句都可以阻塞程序执行，直到操作完成。文件定位语句，如*回绕*，也可以阻塞程序执行，直到I/O操作终止。

任何使用异步I/O的程序都需要解决以下几个关键领域：

- 确保操作系统为该文件支持异步I/O。
- 确保请求足够大，以使额外的编码复杂度带来收益。
- 使用*异步*属性记录并考虑副作用。
- 在发出I/O请求时检查错误。
- 尽可能确保操作完成。
- 在I/O请求完成时检查错误。

当为异步I/O打开文件时，通过在*打开*语句中使用*异步='yes'*说明符，应检查*iostat*参数返回的结果。如果无法在异步模式下正确连接文件，可能需要提供替代代码来执行正常的同步请求。

设备的两个关键性能参数是其延迟，即典型最小请求开始所需的时间，以及其带宽，即操作开始后设备与计算机内存之间传输额外数据的速度。这些规格可以通过查看制造商的数据表和使用*lmd*等基准测试工具来确定（参见参考文献[48]）。

在撰写本文时，典型的磁盘驱动器以7200 RPM旋转，最大旋转延迟约为8毫秒。忽略操作系统和硬件缓冲，大数据传输速率约为每秒150兆字节。要对一个大型三维数组（例如1000x1000x128个数据点，每个数据点8字节）进行检查点，所需时间很容易计算。它将需要：

0.008 + 1.024e9/1.50e8 = 6.835 seconds

如果需要多次执行此操作，则使用异步I/O将数据分割到多个磁盘驱动器上可能会有好处。

在声明变量时，*异步*属性用于指示同步操作I/O列表中的数据对象。该属性表示对象可能发生副作用，因此编译器在优化代码时会保守处理。从这个意义上说，该属性类似于*易失*属性。但是，*异步*比*易失*要弱，因为编译器只需考虑读取或写入操作发出与相应等待或其他阻塞操作之间的代码。然后编译器可以自由地在边界之外完全优化数据访问（参见规则71）。

在读写语句带有*异步='是'*说明符的程序单元中，I/O列表变量会自动具有*异步*属性。但是，在可能被带有活跃异步操作的参数调用的过程中，虚拟参数也必须具有*异步*属性。否则，编译器可能会不恰当地优化涉及该变量的代码。即使在执行异步I/O操作的过程中，显式使用*异步*属性来记录其使用也是有用的。

一旦异步操作已启动，可以使用*询问*语句来探测操作是否仍处于活动状态、“挂起”状态或已完成。在某个时刻，可以使用*等待*语句阻塞程序的进一步执行，直到操作完成。

通常，*询问*和*等待*语句针对整个单元进行操作，而不是针对单个请求。因为可能在一个单元上发出多个异步操作，所以可以在读写语句中使用*id*说明符。该说明符提供一个变量，由Fortran运行时库用唯一值填充以标识每个I/O操作。稍后，该变量可以在*询问*和*等待*语句的*id*说明符中用于探测或等待单个请求。

```fortran
real, asynchronous :: buf_io(:, :, :)
integer :: io_id

...
read (AIO_UNIT, asynchronous='yes', id=io_id , &
      iomsg=io_msg, iostat=ioerr) buf_io
...
inquire (AIO_UNIT, id=io_id , pending=io_pending)
...
wait (AIO_UNIT, id=io_id , iomsg=io_msg , &
      iostat=ioerr)
```

以下是双缓冲的示例。其思路是在文件中顺序读前，同时将处理与当前缓冲区中的数据重叠进行。定义了两个缓冲区，并使用指针指向包含用于处理的连贯数据的缓冲区。一旦遇到文件结束情况并退出循环，就会处理最终缓冲区。

#### 清单8.4：程序Dbuf示例

```fortran
module Compute_mod
implicit none

private
public :: Compute

contains
subroutine Compute (buf)
 real, intent(in) :: buf()
 print *, 'buf(1) =', buf(1)
end subroutine Compute
end module Compute_mod
```

```fortran
program Dbuf_example

! Demonstrate double buffer I/O with overlapping
! computations.

use Compute_mod, only : Compute
use ISO_Fortran_env, only : IOSTAT_END
implicit none

character(*), parameter :: AIO_FILE='datafile1'
integer, parameter :: AIO_UNIT=11, IO_MSG_LEN=128, &
 BUF_SIZE=1000

real, dimension(BUF_SIZE), target, asynchronous ::
 buf1, buf2
real, pointer :: buf_compute(:)
integer :: id1, id2, ios11, ios12, ios21, ios22, &
 io_err
character(IO_MSG_LEN) :: iomsg11, iomsg12
character(IO_MSG_LEN) :: iomsg21, iomsg22
integer :: read_number
logical :: pending1, pending2

iomsg11 = ''
open (AIO_UNIT, file=AIO_FILE, action='read', &
 status='old', asynchronous='yes', &
 form='unformatted', iostat=ios11, iomsg=iomsg11)

if (ios11 /= 0) then
 print *, 'cannot open file: ', AIO_FILE
 print *, 'msg =', trim (iomsg11)
 stop 1
end if

! Initial read on buffer 1 to get things going.

read_number = 1
print *, 'issuing read.no', read_number
```





read (AIO_UNIT, asynchronous='yes', id=id1, &
     iomsg=iomsg11, iostat=ios11) buf1

IO_loop: do
   ! Issue read on buffer 2, then compute with
   ! buffer 1.
   read_number = read_number + 1
   print *, 'issuing read no.', read_number
   read (AIO_UNIT, asynchronous='yes', id=id2, &
        iomsg=iomsg21, iostat=ios21) buf2

   iomsg11 = ''
   inquire (AIO_UNIT, id=id1, pending=pending1, &
        iomsg=iomsg11)
   if (.not. pending1 .and. ios11 == IOSTAT_END) then
      print *, 'inquiry 1 msg = ', trim (iomsg11)
      buf.compute => null ()
      exit IO_loop
   end if

   iomsg12 = ''
   wait (AIO_UNIT, id=id1, iomsg=iomsg12, iostat=ios12)
   if (ios12 == IOSTAT_END) then
      print *, 'waiting 1 msg = ', trim (iomsg12)
      buf.compute => buf2
      exit IO_loop
   end if

   buf.compute => buf1
   call compute (buf.compute)

   ! Issue read on buffer 1, then compute with
   ! buffer 2.
   read_number = read_number + 1
   print *, 'issuing read no.', read_number
   read (AIO_UNIT, asynchronous='yes', id=id1, &
        iomsg=iomsg11, iostat=ios11) buf1

   inquire (AIO_UNIT, id=id2, pending=pending2, &
        iomsg=iomsg21)
   if (.not. pending2 .and. ios21 == IOSTAT_END) then
      print *, 'inquiry 2 msg = ', trim (iomsg21)
      buf.compute => null ()
      exit IO_loop
   end if
iomsg22 = ""
wait (AIO_UNIT, id=id2, iomsg=iomsg22, iostat=ios22)
if (ios22 == IOSTAT_END) then
    print *, 'waiting 2 msg = ', trim (iomsg22)
    buf.compute => buf1
    exit IO_loop
end if

buf.compute => buf2
call compute (buf.compute)
end do IO_loop

! Final compute portion.
if (associated (buf.compute)) &
    call compute (buf.compute)

iomsg11 = ""
close (AIO_UNIT, iostat=io_err, iomsg=iomsg11)
if (io_err /= 0) &
    print *, 'problem closing ' // trim (iomsg11)
end program Dubf_example

A limitation in the Fortran implementation of asynchronous I/O is that there is no way to program a “time-out” or otherwise cancel the request once a request is issued.

### 8.2 Formatted, Unformatted, and Stream I/O

#### 112. Use formatted I/O for human-readable files.

Formatted I/O involves the reading and writing of files containing text and character data that can be read and are understandable in a context in which they are used in the program. They can be created with a text editor, viewed and manipulated with various operating system tools such as a sort utility, and printed on printers.

In all formatted I/O transfers, when numeric variables are read and written, a conversion process must be performed. There are two steps to the process: First, the specified format must be interpreted in order to define how each I/O list item will be converted. The second step is to process each I/O list item according to the desired conversion. These steps require work by the central processor, and so may be time-consuming when used with large data files.

Because of the conversion process, floating-point data can suffer loss of precision when used with formatted I/O. For example, a 64-bit IEEE floating-point variable can represent about 17 decimal digits. If the formats specify fewer digits on an output file, accuracy could be lost when the file is read back in.

For such data, when storing intermediate results for future reuse, it may be better to use unformatted I/O (see Rule 117).

Formatted I/O comes in several forms: The most common is specified by a format string or format statement in conjunction with the fmt specifier in read or write statements (see Rules 113 and 114).

```
read (point_data_unit, fmt='(3I0)') i, j, k
...
write (output_unit, fmt=100) x, y, z
100 format (' The answers are: ', f38.3)
```

A second form, called “list-directed” I/O, is specified by using an asterisk with the fmt specifier. List-directed I/O uses Fortran-defined rules for performing a reasonable, but not always desirable set of conversions. This is especially the case with floating-point variable output. The full conversion of each numeric item may involve dozens of digits, quickly leading to output that is difficult to read.

```
write (unit=*, fmt=*) 'x, y, z = ', x, y, z
```

A third form is called “namelist” I/O. As with list-directed I/O, namelist I/O uses a predefined set of rules for performing conversions. It also moves the I/O list away from the individual read and write statements, and into special namelist statements that define namelist group names. These namelist group names are then used as needed. If derived types are to be printed with namelist, consider using the sequence statement in the derived-type definition so the namelist output will not be rearranged (see Rule 110).

```
namelist /elev/ height, temperature, pressure
...
read (ELEV_UNIT, nml=elev, iostat=ioerr, iomsg=msgtxt)
```

Data records within a namelist file contain the namelist group name, the individual variable names and their values in name=value form. Each record is terminated with a slash character. Because of the name=value form, on input, the variable names may be in any order. A value may even be omitted, which leaves the original value of the variable unchanged.

```
&elev height=500,
temperature=65.79 !pressure is unchanged
/
&elev height=1000, pressure=12.4, temperature=60.5
/
```

#### 113. Use named character constants for frequently used format specifications.

If a format specification is used in I/O statements throughout a module, create a named character constant whose scope is the entire module, and if the specification is used throughout your program, consider placing it in a separate module (see Rules 47, 48, 108, and 114). Traditional format statements are not allowed at module scope. So, for example, you could use the following named character constant:

```
character(*), parameter :: &
NOD-REC-FMT = "a , i0 , a , g14.7 , a")
```

...

```
write (unit = *, fmt=NOD-REC-FMT) &
"Node " , node.id , " Temp: " , node.temp , " deg."
```

#### 114. For infrequently used format specifications, use character literals directly in I/O statements.

If a particular format specification is used in only a few locations, the clearest manner to specify it is to embed a character literal in the I/O statement that employs it. In this example, the frequency, response, and phase shift of a transfer function is printed in tabular form (see Rule 113).

```
write (unit=WRITE-UNIT, &
fmt="(t2 , f12.5 , t20 , g14.4 , t40 , g14.7)") &
freq , response , shift
```

#### 115. Use internal read and write statement for converting between character strings and numeric items.

A very common requirement when building or interpreting character strings is to convert between decimal digits and their numeric equivalents. Since the formatted I/O statements must perform this task for file I/O, the same statements and conversion capabilities are also available for character strings. The syntax is identical except that the unit number is replaced by a character string (see Rule 199).

```
integer, parameter :: STRING_LEN = 32
character(STRING_LEN) :: string
real :: temperature
...
read (string, fmt='(f8.3)') temperature
```

This example reads character string records from a data file. Based on the first few characters of each record, different conversions are made depending on record type:

#### Listing 8.5: Program Read_sensor_file

```
module Pres_mod
implicit none
private
public :: Pressure_process
contains
subroutine Pressure_process(pres, time_stamp)

real, intent(in out) :: pres
character(*), intent(in) :: time_stamp

print *, "Pressure process " // trim(time_stamp)
end subroutine Pressure_process

end module Pres_mod
```

```
module Temp_mod
implicit none
private
public :: Temperature_process

contains

subroutine Temperature_process(temp, time_stamp)
integer, intent(in out) :: temp
character(*), intent(in) :: time_stamp

print *, "Temperature process " // trim(time_stamp)
end subroutine Temperature_process

end module Temp_mod
```

```
program Read_sensor_file
use iso_fortran_env, only : ERROR_UNIT
use Pres_mod, only: Pressure_process
use Temp_mod, only: Temperature_process
implicit none

integer, parameter :: RECORD_LEN = 128, &
MSG_LEN = 200, TIMESTAMP_LEN = 8, &
SEN_UNIT = 10
character(*), parameter ::
SENSOR_FILE='sensor.data.txt'

character(MSG_LEN) :: io_msg
character(RECORD_LEN) :: record
character(TIMESTAMP_LEN) :: timestamp
real :: pressure
integer :: temperature, ioerr, idx_pressure, &
idx_temp

open(unit=SEN_UNIT, file=SENSOR_FILE, &
status='old', action='read', &
iomsg=io_msg, iostat=ioerr)
open_ok: if (ioerr == 0) then
read_record: do
read (SEN_UNIT, fmt='(a)', &
iostat=ioerr, iomsg=io_msg) record
```



if (ioerr /= 0) exit read_record
record = adjustl (record)

action_switch: select case (record (1:8))
case ('comment')
    ! Do nothing.

case ('pressure') action_switch
    index%pressure = index%pressure + 1
    read (record (9:), fmt='(A8, F8.3)', &
        iostat=ioerr, iomsg=io_msg) &
        timestamp, pressure
    call Pressure%process (pressure, timestamp)

case ('temp') action_switch
    index%temp = index%temp + 1
    read (record (9:), fmt='(A8, i5)', &
        iostat=ioerr, iomsg=io_msg) &
        timestamp, temperature
    call Temperature%process (temperature, &
        timestamp)

case default action_switch
    write (ERROR_UNIT, *, iostat=ioerr) &
        'unknown record ignored: ', trim (record)
    end select action_switch
end do read_record
close (SEN_UNIT, iostat=ioerr, iomsg=io_msg)
else open_ok
    write (ERROR_UNIT, *) 'problem opening', &
        SENSOR_FILE
end if open_ok
end program Read_sensor_file

#### 116. 尽可能使用格式回退来简化格式语句

Fortran 提供了一种方法，使得简单的格式语句可以用于包含比格式列表中的编辑描述符更多元素的 I/O 列表。这称为格式回退，几个示例最能说明其用法。这里，形状为 [4, 4] 的数组每行打印一行：

```
real :: rot_array(4, 4)
print "(4f12.5)", (rot_array (irow, j_col), &
    j_col = 1, 4, i_row = 1, 4)
```

尽管有 16 个数组元素需要打印，但您只需指定一条记录的格式；它将用于其余三条记录。

以下示例展示了用于读取记录的相同技术。假设您有一个文件，其中包含关于股票的历史和实时信息。每条记录包含股票代码、当前价格、当前成交量、市盈率和股票的市值。一条记录可能如下所示：

```
NCC 16.1114025776.6410.03E9
```

对于实时显示，您可能只需要前三个信息。如果您预先知道要读取的记录的确切数量，可以通过使用以下单个 I/O 语句来实现：

```
read (unit = READ_UNIT, fmt = "(a, f6.2, i9)", &
iostat = ios) (symbol(i), price(i), &
i = 1, NO_OF_RECORDS)
```

当带有括号的编辑描述符嵌套且发生格式回退时，最内层带括号的编辑描述符将被重复。以下示例演示了如何在单个打印语句中打印标题和一些列数据：

```
print "(a /(i5, f8.3))", " index value", &
(i, values(i), i=1, size (values))
```

在 Fortran 2008 中，可以使用星号来表示无限重复的编辑描述符。借助此功能，前面的代码可以更清晰地表述为：

```
print "(a, *(/i5, f8.3))", " index value", &
(i, values(i), i=1, size (values))
```

#### 117. 当需要保持完全数值精度时，使用非格式化 I/O

非格式化文件相比格式化文件具有多种优势。数据在内部缓冲区和 I/O 列表项之间直接复制，不进行任何转换。因此，数据可以以非常高的速度移动。而且，由于没有转换，数值数据不会遭受任何精度损失。

非格式化 I/O 通过在 open 语句中使用 form="unformatted"，并在 read 和 write 语句中省略 fmt 说明符来指示。

```
complex, allocatable :: sigs, sigs%inverted(:)
...
open (newunit=sig_unit, file='signal_file.dat', &
form='unformatted', &
iostat=io_err, iomsg=io_msg)
write (sig_unit, iostat=io_err) sigs, sigs%inverted
...
rewind (sig_unit, iostat=io_err)
read (sig_unit, iostat=io_err) sigs, sigs%inverted
```

每条非格式化 write 语句将由 I/O 列表变量的值组成的记录写入文件。在顺序文件中，记录可能长度不一，也就是说，每条 `write` 语句可能具有不同类型的数据、不同形状的数组等不同的 I/O 项目。为了区分一条记录和下一条记录，Fortran 运行时库通常会在文件中每条记录之间放置某种记录标记。记录标记通常包含记录长度的计数。此计数支持在顺序文件上跳过记录而不将其数据传输到 I/O 列表项，方法是使用没有 I/O 列表的 `read` 语句。同样，计数也支持 `backspace` 语句，该语句允许定位到上一条记录，以便重新读取或覆盖它。请注意，记录标记是实现定义的，因此，非格式化文件在不同环境之间可能不可移植。此外，浮点数和字节序文件可能会进一步复杂化可移植性。

当不需要跳转和回退时，允许使用流式选项。流式通过在 `open` 语句中使用 `access='stream'` 说明符来指定。流式不将数据组织成记录。数据根据给定的 I/O 列表进行传输。这消除了文件中记录标记的需求，从而消除了在与非 Fortran 文件（例如由其他语言或硬件设备编写的文件）交互时的实现依赖问题。在以下程序中，四个数据实体被写入文件 METER_FILE。它将模拟一个以连续数据流提供此数据的设备。要控制设备，只需要压力；所有数据都作为流读入，并且只使用压力。

#### 列表 8.6：程序 Stream_demo

```fortran
program Stream_demo
implicit none

integer , parameter :: TIME_MARK_LEN = 5, &
NO_OF_SAMPLES = 3, METER_UNIT = 20, &
IO_MSG_LEN = 100
character (len=*), parameter :: &
METER_FILE = "meter.dat"

character (len=TIME_MARK_LEN) :: &
time_marks(NO_OF_SAMPLES) = ["14:01", "14:02", &
"14:03"]
character (len=IO_MSG_LEN) :: msg_text
real, dimension(NO_OF_SAMPLES) :: pres, temp, vel
integer :: i_samp, io_err, j_one_pass

do i_samp = 1, NO_OF_SAMPLES
pres(i_samp) = i_samp * 10.0
temp(i_samp) = i_samp + 20.0
vel(i_samp) = i_samp * 50.0 + 600.0
end do

! open for stream I/O.
open (unit=METER_UNIT, file=METER_FILE, &
status="replace", access="stream", &
iostat=io_err, iomsg=msg_text)
! single-pass loop for error exit.
! (F2008 Alternative: io_block1: block)
io_block1: do i_one_pass = 1, 1
if (io_err /= 0) exit io_block1
! establish data source, stream I/O.
do i_sample = 1, NO_OF_SAMPLES
write (METER_UNIT, iostat=io_err, iomsg=msg_text) &
time_marks(i_sample)
if (io_err /= 0) exit io_block1
write (METER_UNIT, iostat=io_err, iomsg=msg_text) &
pres(i_sample), temp(i_sample), vel(i_sample)
if (io_err /= 0) exit io_block1
end do
rewind (METER_UNIT, iostat=io_err, iomsg=msg_text)
if (io_err /= 0) exit io_block1
! read data back in, stream I/O.
do i_sample = 1, NO_OF_SAMPLES
read (METER_UNIT, iostat=io_err, iomsg=msg_text) &
time_marks(i_sample)
if (io_err /= 0) exit io_block1
read (METER_UNIT, iostat=io_err, iomsg=msg_text) &
pres(i_sample), temp(i_sample), vel(i_sample)
if (io_err /= 0) then
exit io_block1
else
! use pressure () only for feedback:
write (*, "(A, I0)") "sample no: ", i_sample
write (*, "(A, G8.3)") "pressure: ", &
pres(i_sample)
end if
if (io_err /= 0) exit io_block1
end do
if (io_err /= 0) &
write (*, "(A, I0, A)") "Error no.: ", io_err, &
msg_text
close (METER_UNIT, iostat = io_err)
! (F2008 Alternative: end block io_block1)
end do io_block1
end program Stream_demo
```

程序输出为：

```
sample no: 1
pressure: 10.0
sample no: 2
pressure: 20.0
sample no: 3
pressure: 30.0
```

### 8.3 消息

#### 118. 发出有意义的错误消息

错误消息的目的是向用户告知程序无法处理的情况。良好的错误消息将帮助用户更正输入，以符合所需的任何要求。

对最终用户来说，最好的错误消息与用户可控制的项目相关。它们使用用户熟悉的术语编写。例如：

```
ERROR: Attempted to connect element 73 edge 2 to unknown
element 7463. Please correct geometry in file:
problem_23/Widget_geometry.dat
```

此错误消息描述了遇到的情况，并指向修复方向。它甚至告诉问题可能出在哪里。错误消息也可以面向程序维护人员。例如，程序可以将所有程序消息记录到文件中。对于这类消息，要定位代码中问题的源头，应指示错误位置，包括文件中的模块名和包含的过程。

```
Angular_formulae_mod::XYZ_Computation:
ERROR: Input value was 76.5, but must be
greater than 0.0 and less than pi.
```

#### 119. 对于错误终止，使用有意义的 stop 语句

终止 Fortran 程序的常规方法是执行 stop 语句，或遇到主程序单元的 end 语句。在必须提前结束处理的情况下（例如出现错误情况），应指示发生此情况的原因。

Fortran 2008 标准已采用 POSIX 标准，在程序终止时发出“退出状态”。这是通过指定一个



一到五位数字的系列，配合 stop 语句使用。成功终止的默认退出状态为数字“0”。这允许 shell 脚本检测不同的终止情况并采取相应措施。

以下是一段显示错误终止的代码。其后是一个符合 POSIX 标准的 shell 脚本，展示如何通过问号（?）环境变量访问进程的退出状态：

```fortran
use ISO_FORTRAN_ENV, only : ERROR_UNIT

...

open (MYDATA_UNIT, file=DATA_FILE_NAME, status='old', &
     access='read', iostat=ioerr, iomsg=msgxt)
if (ioerr /= 0) then
   write (ERROR_UNIT,*) &
      'Error encountered opening: ', DATA_FILE_NAME
   write (ERROR_UNIT,*) ' message: ', trim (msgxt)
   stop 1
end if
```

```sh
### sh shell script to run the program
meltdown.sim
if [ $? = 0 ]; then
   echo Successful execution;
else
   echo Exit status was: $?;
fi
```

通常，将错误状态返回给过程的调用者，比中止程序更好。这允许调用者决定采取适当的措施。它还使过程更容易进行单元测试。示例：

```fortran
if ( present ( error_status ) ) then
   error_status = ERROR_CODE
   return
else
   write (ERROR_UNIT, *) "Procedure xyz: Error ..."
   stop 1
end if
```

## 打包规范

### 9.1 文件

- 120. 将每个程序单元放在单独的文件中。

Fortran 中的程序单元包括主程序、外部子程序、模块和子模块。将每个单元放在单独的文件中，可以使程序更易于维护。较短的文件通常编译速度更快。你可以更容易地在文件中定位不同的程序组件。当程序员团队协作开发项目时，较小的文件可以减少一个程序员的工作与其他程序员工作冲突的可能性。

将子模块放在与其父模块分开的文件中至关重要。这样做可以防止“编译级联”，即子模块实现的更改不必要地导致其他程序单元重新编译的现象（参见规则 124）。

- 121. 尽可能使用模块名、类型名、子程序名或程序名作为文件名。

此规则使程序更易于维护。如果你遵循规则 133 进行编码，并将每个派生类型放在其自己的模块中，同时在命名派生类型和包含它们的模块时选择使用附加到公共基名前缀或后缀，则这一点尤其适用。在这种情况下，根据基准名命名文件。例如，你可能有一个名为 pixel_t 的类型，定义在模块 pixel_mod 中，你可以将文件命名为 pixel_t.f03（参见第 4.2 节）。

### 9.2 外部过程

外部过程是指不驻留在模块中或是主程序内的内部过程的过程。除非使用接口块创建显式接口，否则不会定义显式接口。外部过程的示例包括较旧的 FORTRAN 77 代码以及用其他语言（如 C）编写的代码。

- 122. 将所有用户定义外部过程的接口块分组到一个或多个模块中。在引用这些外部过程的所有过程中使用这些模块。

使用此规则可以轻松更改接口。假设你有一个包含在其自身文件中的外部子程序：

```fortran
subroutine Sub_a (argi, argr)
    implicit none
    integer, intent (in) :: argi
    real, intent (in out) :: argr
    ... code to calculate argr
end subroutine Sub_a
```

在程序中调用 Sub_a 的每个位置（无论是从模块子程序还是从另一个外部过程调用），都应提供接口。一种方法是在调用单元的说明部分中包含一个接口块。

```fortran
subroutine Sub_b
    implicit none
    integer :: int1
    real :: real1
    interface
        subroutine Sub_a (argi, argr)
            integer, intent (in) :: argi
            real, intent (in out) :: argr
        end subroutine Sub_a
    end interface
    ...
    call Sub_a (int1, real1)
    ...
end subroutine Sub_b
```

如果接口更改，所有此类接口块都必须相应更改。更好的方法是将所有此类接口块收集到模块中，并在需要时使用这些模块。模块将如下面的代码所示。这是打包外部过程库的首选方式。源代码放置在一个或多个文件中，并提供一个包含所有过程接口的模块。

```fortran
module Interface_mod
    implicit none
    interface
        subroutine Sub_a (argi, argr)
            integer, intent (in) :: argi
            real, intent (in out) :: argr
        end subroutine Sub_a
    ... additional blocks for other procedures
    end interface
end module Interface_mod
```

```fortran
subroutine Sub_b
    implicit none
    integer :: int1
    real :: real1
    use Interface_mod
    ...
    call Sub_a (int1, real1)
    ...
end subroutine Sub_b
```

- 123. 将外部过程的虚拟参数声明放在单独的文件中，然后使用 include 行将其包含在包含该过程的文件以及包含其接口块的每个文件中。

遵循此规则将防止你在修改过程本身的接口后，无意中忘记更改外部过程的接口块。

以下是一个包含在其自身文件 sub_a_args.f90 中的外部过程，随后是包含文件的内容：

```fortran
subroutine Sub_a (arg_1, arg_2)
    implicit none
    include "sub_a_args.f90"
    ...
end subroutine Sub_a
```

```fortran
! contents of file sub_a_args.f90
complex, intent (out) :: arg_1
real, intent (in), optional :: arg_2
```

提供接口的模块如下所示：

```fortran
module Interface_mod
    implicit none
    interface
        subroutine Sub_a (arg_1, arg_2)
            include "sub_a_args.f90"
        end subroutine Sub_a
        ... additional blocks for other procedures
    end interface
end module Interface_mod
```

### 9.3 子模块

模块是现代 Fortran 中用于分组高度相关的定义、全局可用变量和过程的基本特性。然而，在大型应用程序中会出现问题，因为模块为外部世界定义的接口与该接口的内部实现之间没有清晰的分隔。

一个问题是“编译级联”，即低级模块中不影响其过程接口的更改会触发许多依赖于该模块接口的程序单元的不必要的重新编译。更改可能只是修复注释行中的拼写错误，但仍可能发生大规模重新编译。

第二个问题是，有时希望以源代码形式分发接口，但将实际过程代码单独维护为外部过程。在这种情况下，为过程定义接口块。这里的问题是，接口块与实际过程之间没有关联。因此，接口在至少两个位置定义。开发人员必须警惕地保持多个文件同步，或以某种方式使用包含文件（参见第 9.2 节）。

ISO/IEC 技术报告 TR 17667，增强模块设施（参见参考文献 [32]）通过开发“子模块”解决了该问题。该 TR 作为 Fortran 2008 的一部分被纳入。子模块提供了一种清晰分离模块过程接口与其实现的方法。

- 124. 使用子模块分离模块过程的接口与其实现。仅在父模块中指定接口。

以下是一个定义数据类型 vector.t 并为该类型定义函数的接口块的模块：其后是包含函数 Comp.components 实际实现的子模块：

```fortran
module Vector_mod
implicit none
private
public :: Comp.components , UNIT.VECTORS, vector.t

type , public :: vector.t
real , dimension(3) :: origin = 0.0, &
dir.cos = [1.0, 0.0, 0.0], vec.len = 0.0
end type vector.t

interface
function Comp.components (this) result (ret.vals)
import :: vector.t
implicit none
type (vector.t), intent (in) :: this
real :: ret.vals(3)
end function Comp.components
end interface

type (vector.t), parameter, dimension(3) :: &
UNIT.VECTORS = &
[vector.t (vec.len=1.0), &
vector.t (dir.cos=[0.0, 1.0, 0.0], vec.len=1.0), &
vector.t (dir.cos=[0.0, 0.0, 1.0], vec.len=1.0)]
end module Vector_mod
```





## 10. 泛型编程

编写代码时的一个常见需求是能够为不同的数据类型使用相同或几乎相同的代码。例如，在公共领域 LAPACK 线性代数库（参见参考文献 [5]）中，过程对实型、双精度和复数数据类型支持基本相同的操作集。例如，矩阵操作例程的实数版本可能与复数版本相同，除了少数细节，主要是：

- 虚拟参数的数据类型。
- 函数返回值的数据类型。
- 局部临时变量的数据类型。
- 数值常数（例如，1.0 与 (1.0,0.0)）。

除了数据类型外，参数的种类和秩也可能不同。处理实数数据的例程可能与其双精度对应例程相同，从而使种类不同。而且，接受标量参数的例程通常可能需要扩展以接受数组参数。

使用多种技术，使泛型编程的工作比简单地复制和手动编辑代码更容易且更不易出错。这些技术可以分为三种一般方法论：减少复制代码的需求、减少复制代码所需的代码更改数量，最后，自动化代码复制。我们讨论的具体技术是：

- 使用参数化派生类型以避免基于 kind 和 len 的复制。
- 使用接口块为过程创建和使用通用名称。
- 使用可选参数以避免额外复制的需求。
- 使用元素过程实现秩独立性。
- 使用 result 子句为函数结果命名。
- 为内置过程使用通用名称。
- 使用预处理器实现代码的自动复制和条件操作处理。
- 使用 generic 关键字为两个或多个类型绑定过程创建和使用通用规范。
- 使用多态虚拟参数。

本章的准则涵盖了所有这些要点，最后两个除外：它们更自然地属于第 11 章“面向对象编程”，你可以在那里找到解释它们的准则（参见规则 143 和 154）。

### 10.1 泛型代码技术

#### 125. 使用参数化派生类型创建泛型代码。

参数化派生类型是 Fortran 2003 中的新特性，为派生类型增加了泛型能力。它们使程序员能够使用单个派生类型定义作为各种种类和长度的组件的派生类型。以下是一个示例定义；它基于规则 170 中使用的类型。种类类型参数是 pixelKind 和 colorKind。它们分别设置组件 pixelIntensity 和 iColors 的种类，并由关键字 kind 标识。长度类型参数是 colorLen；它设置秩 1 数组 iColors 的维度，并由关键字 len 标识。长度参数也可用于字符串长度（参见规则 137）。所有类型参数均为整数。

```
type pixel_t (pixel_kind, color_kind , color_len)
   integer, kind :: pixelKind , colorKind
   integer, len :: colorLen
   real (real_kind) :: pixel_intensity = 0.0
   integer (color_kind) :: i_colors(color_len) = NO_COLOR
end type pixel_t
```

你必须指定种类类型参数，使其能在编译期间确定。长度类型参数可以变化。以下是像素假定形状数组的示例声明，其中 SMALL_INT 是一个命名常量，number_of_colors 是一个变量：

```
type (pixel_t (pixel_kind=selected_real_kind (6, 37), &
   color_kind=SMALL_INT, &
   color_len=number_of_colors)) :: pixels(:, :)
```

广泛使用参数化派生类型可以消除为不同种类的内置数据类型编写单独代码的必要性。例如，以下是默认整数简单链表的代码：

```
module Int_Linked_List_mod
   implicit none
   private
   type, public :: int_node_t
      integer :: int_value
      type (int_node_t), pointer :: next_node => null()
   contains
      procedure :: Get_next_node
      procedure :: Insert_node
! other type-bound procedures
end type int_node_t
```

声明链表的代码如下：

```
type (int_node_t), pointer :: def_int_list
```

如果需要为第二种整数创建链表，你可以创建一个单独的模块，并为第二种类型复制默认类型的代码。然后可以使用规则 126 中描述的技术使过程变为泛型。另一种方法是将此类型设为参数化派生类型，如下所示：

```
type, public :: int_node_t ( int_kind )
integer, kind :: int_kind = int_kind ( 1 )
integer ( int_kind ) :: int_value
type ( int_node_t ), pointer :: next_node => null()
contains
procedure :: Get_next_node
procedure :: Insert_node
! other type-bound procedures
end type int_node_t
```

以下是包含扩展范围整数值的列表的声明：

```
type (int_node_t (int_kind = selected_int_kind(15))), &
pointer :: ext_int_list
```

#### 126. 为相关特定过程创建通用名称。

当存在多个执行相同或几乎相同操作的过程时，可以使用接口块为它们创建一个单一的通用名称。在编译时，当编译器遇到对通用名称的调用时，它将检查调用中的每个实际参数，并尝试根据参数的类型、种类和秩将其与某个特定过程匹配。Fortran 2008 还区分了 allocatable 和 pointer 属性。每个过程都将编码为处理其自身的特定参数。对通用命名过程的调用者的优势在于，只要编译器能找到要调用的合适特定版本的例程，特定例程名称就无关紧要。为两个或多个不同派生类型以这种方式创建泛型过程，在面向对象术语中称为“重载”。此处所示的方法


你可以在 Fortran 95 中使用的那个。在 Fortran 2003 中，推荐的方式是编写类型绑定过程（参见第 11 章）。

```fortran
module Polysort_mod
use Kinds_module

implicit none
private
public :: Polysort

interface Polysort
    module procedure Polysort_real
    module procedure Polysort_dp
    module procedure Polysort_char
end interface Polysort

contains

subroutine Polysort_real(input, direction, output, &
    return_stat)
    real, intent(in) :: input(:)
    character(*), intent(in) :: direction
    real, intent(out) :: output(:)
    integer, intent(out), optional :: return_stat
    ...
end subroutine Polysort_real

subroutine Polysort_dp(input, direction, output, &
    return_stat)
    real(DP_K), intent(in) :: input(:)
    character(*), intent(in) :: direction
    real(DP_K), intent(out) :: output(:)
    integer, intent(out), optional :: return_stat
    ...
end subroutine Polysort_dp

subroutine Polysort_char(input, direction, output, &
    return_stat)
    character(*), intent(in) :: input(:)
    character(*), intent(in) :: direction
    character(*), intent(out) :: output(:)
    integer, intent(out), optional :: return_stat
    ...
end subroutine Polysort_char
end module Polysort_mod
```

对于函数，只有参数列表会被匹配以找到正确的特定过程。函数结果类型不应用于匹配。例如，以下代码是不正确的；编译器不会区分这两个函数：

```fortran
interface Calc_value
  module procedure Calc_value_real
  module procedure Calc_value_int
end interface
```

```fortran
function Calc_value_real(this) result(return_value)
  type(object_t), intent(in) :: this
  real :: return_value
end function Calc_value_real
```

```fortran
function Calc_value_int(this) result(return_value)
  type(object_t), intent(in) :: this
  integer :: return_value
end function Calc_value_int
```

解决此问题的一种方法是传递一个额外参数，以便编译器能够区分这两个例程。

```fortran
function Calc_value_real(this, type_mold) &
  result(return_value)
  type(object_t), intent(in) :: this
  real, intent(in) :: type_mold
  real :: return_value
end function Calc_value_real
```

```fortran
function Calc_value_int(this, type_mold) &
  result(return_value)
  type(object_t), intent(in) :: this
  integer, intent(in) :: type_mold
  integer :: return_value
end function Calc_value_int
```

不止一个模块可以拥有相同的通用过程名称。以下是使用两个派生类型的示例：

```fortran
module Node_mod
  implicit none
  private
  public :: node_t, Print_data

  type node_t
    real :: points(3)
  end type node_t

  interface Print_data
    module procedure Print_node
  end interface Print_data

contains

subroutine Print_node(this)
    type(node_t), intent(in) :: this
    ! ... code to print the components of a type
    ! ... node_t object
end subroutine Print_node
end module Node_mod
```

```fortran
module Element_mod
    use Node_mod, only : node_t, Print_data
    implicit none
    private
    public :: element_t, Print_data

    type element_t
        integer :: id
        type(node_t), allocatable :: nodes(:)
    end type element_t

    interface Print_data
        module procedure Print_element
    end interface Print_data

contains

    subroutine Print_element(this)
        type(element_t), intent(in) :: this
        integer :: i_node

        ! ... code to print this%id
        if (allocated(this%nodes)) then
            do i_node = 1, size(this%nodes)
                call Print_data(this%nodes(i_node))
            end do
        end if
    end subroutine Print_element
end module Element_mod
```

#### 127. 使用可选参数以避免复制。

使用可选参数允许用一组基本参数调用过程，然后，随着需要更多功能，过程可以扩展以容纳它们（参见规则 57 和 58）。

在以下示例中，两个可选参数提供了指定禁用任一组件打印的功能。否则，所有组件都将打印。

#### 清单 10.1: 模块 My_type.mod

```fortran
module My_type_mod
implicit none
private
public :: my_type_print

integer, parameter :: NAMELEN = 50

type, public :: my_type_t
character(NAMELEN) :: name_comp
real, allocatable :: vals(:)
integer, allocatable :: locs(:)
end type my_type_t

contains
subroutine My_type_print(this, prt_vals, prt_locs)
type(my_type_t), intent(in) :: this
logical, intent(in), optional :: prt_vals, prt_locs
logical :: local_prt_vals, local_prt_locs
! default: print both components vals and locs
local_prt_vals = .true.
local_prt_locs = .true.
print *, 'my_type_t dump: ', this%name_comp
if (present(prt_vals)) local_prt_vals = prt_vals
if (local_prt_vals) print *, ' vals = ', this%vals
if (present(prt_locs)) local_prt_locs = prt_locs
if (local_prt_locs) print *, ' locs = ', this%locs
end subroutine My_type_print
end module My_type_mod
```

### 128. 使用元素过程创建与秩无关的代码。

使用数组时，通常需要为每个秩复制过程。因为 Fortran 支持最多 15 维的数组，加上标量，每个参数可能多达 16 种秩组合。例如，支持两种实数类型和两种复数类型所需的过程数量将达到 64 个。通过使用元素过程，你可能只需四个过程即可完成此示例（参见规则 59）。

元素过程的所有虚拟参数均为标量。当用数组实际参数调用时，编译器会自动为每个数组元素调用该过程。元素过程是纯过程的特例。因此，在评估候选项时，请记住它们不得引入副作用（参见规则 52）。

这样的子程序的典型示例是一个访问器函数，用于获取派生类型中某个组件的值。

```fortran
type obj_t
real :: r_comp
end type obj_t
```

```fortran
elemental function Get_comp(this) result(ret_val)
type(obj_t), intent(in) :: this
real(kind(this%r_comp)) :: ret_val
ret_val = this%r_comp
end function Get_comp
```

以下代码中对 Get_comp 的三个引用均可正常工作。该函数将返回标量或与实际参数一致的数组。

```fortran
integer, parameter :: MAX1 = 10, MAX2 = 20, MAX3 = 5
type(obj_t) :: obj_s, obj_1(MAX1), obj_2(MAX2, MAX3)
real :: r_s, r_1(MAX1), r_2(MAX2, MAX3)
r_s = Get_comp(obj_s)
r_1 = Get_comp(obj_1)
r_2 = Get_comp(obj_2)
```

元素函数存在一个问题：元素函数的所有实际参数都必须是标量。编译器将拒绝以下函数接口，因为参数 x_lim 和 y_lim 是数组：

```fortran
elemental function Is_out_of_bounds(this, &
x_lim, y_lim) result(return_value)
type(point_t), intent(in) :: this
real, dimension(2), intent(in) :: x_lim, y_lim
logical :: return_value
end function Is_out_of_bounds
```

将其改为元素函数的一种方法是将两个数组组织为派生类型并重新定义接口：

```fortran
type, public :: limit_t
real, dimension(2) :: x_lim, y_lim
end type limit_t
...
```

```fortran
elemental function Is_out_of_bounds(this, limit_pair) &
result(return_value)
type(point_t), intent(in) :: this
type(limit_t), intent(in) :: limit_pair
logical :: return_value
end function Is_out_of_bounds
```

### 129. 对函数返回值使用 result 子句。

Fortran 要求为函数返回值使用符号名称。默认情况下，名称与函数本身相同。在复杂的函数中，

| 特定名称 | 通用名称 | 参数类型 |
|---|---|---|
| csqrt | sqrt | 默认复数 |
| dsqrt | sqrt | 双精度实数 |
| sqrt | sqrt | 默认实数 |

该名称可能在许多地方被赋值和使用。当复制函数以创建特定版本时，这些地方中的每一个都需要修改。为了消除仅更改返回值名称的需求，可以使用 result 子句来定义非默认名称。

```fortran
function Distance_real(a, b) result(return_val)
real, intent(in) :: a, b
! Generic name for result
real :: return_val
! This line need not be changed during replication.
return_val = abs(a-b)
end function Distance_real
```

### 130. 使用内在函数的通用形式。

对于许多通用内在函数，Fortran 历史上为程序员提供了一组特定函数名称。每个函数都有一个特定名称，该名称对应传递给它的参数的类型和种类，以及返回结果的类型和种类。例如，Fortran 标准指定了表 10.1 中的一组函数来计算数字的平方根。内在函数的通用版本将以与特定过程相同的方式工作，并且应始终使用。

```fortran
complex :: hypot
real :: comp_len
...
comp_len = sqrt(real(hypot)**2.0 + aimag(hypot)**2.0)
```

多年来，编译器供应商还添加了他们自己的函数和扩展。使用它们会增加你无法将代码从一个计算平台移植到另一个平台的可能性。出于这个原因，你应该避免使用它们。

### 10.2 预处理器复制

预处理器是一种工具，它读取要编译的文件，对其执行一组转换，然后将结果输出到编译器以供


编译。预处理 Fortran 不是编译过程的标准阶段；它通常在工具（如 make 实用程序）使用的规范文件中指定，以自动化构建过程。

虽然 Fortran 本身的改进使得某些预处理器用途已过时，但使用它们复制代码仍然很普遍。预处理减少了手动编辑复制代码时可能出现的错误。从负面来看，代码乍一看可能更难理解。更严重的问题是，错误消息和诊断有时会指向预处理后代码中的位置，而不是原始代码。预处理还带来了预测并创建所有所需特定过程的挑战。当有大量不同类型、种类和秩的虚拟参数组合时，这可能导致特定例程数量激增。必须小心设计例程以尽量减少此问题。

常用的两种预处理器是：C 语言预处理器和 Fortran CoCo（条件编译）预处理器。我们描述后者，并举例说明前者。

#### 131. 通过 CoCo 使用预处理器自动生成泛型代码。

从 Fortran 95 标准开始，就有可选预处理器的规范可用。预处理器规范主要是为条件编译而设计的，即针对需要针对不同环境以不同方式编译的代码段。例如，处理 Unix 和 Windows 文件命名约定之间差异的机器相关代码，可以使用类似 Fortran 的语法编写。在编译时，可以指示预处理器向编译器提供适当的代码版本。标准定义的预处理器通常称为 CoCo（发音为“cocoa”）。

CoCo 的增强版本可公开获取（参见参考文献 [19]）。这个扩展版本允许通过宏设施进行文本替换，这使其适用于执行泛型代码复制。它的用法与下一条规则中描述的 C 处理器类似，详情请参阅参考文献。

#### 132. 通过 C 语言预处理器使用预处理器自动生成泛型代码。

C 语言预处理器通常用于条件编译、名称替换和代码复制（参见参考文献 [46]）。编译器供应商有时会提供 Fortran 特定的变体，因为 Fortran 和 C 共有的一些语法在含义上存在冲突。例如，// 是 Fortran 中字符串连接的运算符，但在 C99 中它开始一个行内注释。该变体略微限制了预处理器，以使其对 Fortran 代码更友好。某些 C 预处理器接受“传统”选项，这比严格的 ANSI C 模式对 Fortran 代码也更友好。

C 预处理器基于宏替换运行。它区分大小写。约定是对预处理器需要通过宏替换替换的单词使用大写。首先，要替换的代码放在其自己的文件中。以下是示例。该文件称为 scan-generic.inc：

```
function SPECIFIC_NAME (array) result (res)
   SPECIFIC_TYPEKIND, intent (in) :: array (:)
   SPECIFIC_TYPEKIND :: res(size (array, dim=1))

SPECIFIC_TYPEKIND, parameter :: zero = 0

integer :: i
   SPECIFIC_TYPEKIND :: carry
logical :: flip

carry = array(1)
res(1) = carry
do i = 2, size (array, dim=1)
   carry = SPECIFIC_OPERATOR(array(i), carry)
   res(i) = carry
end do
end function SPECIFIC_NAME
```

然后创建一个模块，可以通过预处理器运行。它使用 #define 指令为每个特定过程设置正确的名称、类型和种类以及操作来创建宏。泛型代码通过 #include 指令插入到每个特定例程中。然后使用 #undef 指令清除名称，以便可以为下一个特定例程重新定义它。泛型接口声明允许编译器在编译时选择正确的特定版本。

#### 列表 10.2：模块 Scan_mod

```
module Kinds_mod
   implicit none
   integer, parameter :: DP = selected_real_kind (15, 300)
end module Kinds_mod

module Scan_mod
   use Kinds_mod
   implicit none

interface Scan_plus
   module procedure Scan_plus_real
   module procedure Scan_plus_dp
end interface

interface Scan_product
   module procedure Scan_product_real
   module procedure Scan_product_dp
end interface Scan_product
contains

! Plus scan
#define SPECIFIC_OPERATOR(a,b) (a + b)

#define SPECIFIC_NAME Scan_plus_real
#define SPECIFIC_TYPEKIND real
#include "scan_generic.inc"
#undef SPECIFIC_NAME
#undef SPECIFIC_TYPEKIND

#define SPECIFIC_NAME Scan_plus_dp
#define SPECIFIC_TYPEKIND real(DP)
#include "scan_generic.inc"
#undef SPECIFIC_NAME
#undef SPECIFIC_TYPEKIND

! Product scan
#define SPECIFIC_OPERATOR(a,b) (a * b)

#define SPECIFIC_NAME Scan_product_real
#define SPECIFIC_TYPEKIND real
#include "scan_generic.inc"
#undef SPECIFIC_NAME
#undef SPECIFIC_TYPEKIND

#define SPECIFIC_NAME Scan_product_dp
#define SPECIFIC_TYPEKIND real(DP)
#include "scan_generic.inc"
#undef SPECIFIC_NAME
#undef SPECIFIC_TYPEKIND

end module Scan_mod
```

## 面向对象

在现代 Fortran 出现之前，该语言可被归类为严格的过程式语言，由子程序和函数构成。过程式程序可以被视为对这些过程的一系列调用，在其中执行所需的计算。另一方面，面向对象编程可以被视为独立实体之间的交互，其中计算是通过绑定到实体的过程（方法）发送和接收消息来执行的（参见参考文献 [8]）。

面向对象编程（OOP）是一种编程范式，强调构建对象以对相关数据进行分组。对象与相关过程分组并放入程序单元（模块）中，该模块从 Fortran 90 开始。Fortran 90 提供了有限的 OOP 功能，通常称为“基于对象”的编程。Fortran 2003 提供了额外功能，允许程序员使用面向对象技术进行编程。OOP 的一些关键特性是（a）实体构建为对象。所有对象都是通常称为“类”的东西的“实例”，Fortran 90 将其引入为“派生类型”。这些类型为类型数据及其过程定义模板。将数据放入派生类型称为“封装”。（b）过程称为“方法”。程序的执行是通过对象相互调用彼此的方法来进行通信。此过程称为“发送和接收消息”。在 Fortran 90 中，方法是通过编写模块过程创建的。Fortran 2003 通过引入类型绑定过程和过程组件（绑定到特定派生类型的方法）扩展了此功能。

Fortran 2003 引入语言的另外两种 OOP 技术，现在允许程序员编写符合 OOP 范式的代码，即“继承”和“多态”。通过继承，派生类型可以组织成类型层次结构。在 Fortran 中，这是通过从现有类型创建“扩展派生类型”或“后代”来完成的，后者称为“父类型”或“祖先”。这个新类型继承现有类型的数据和方法，并可以添加自己的数据和方法。多态是通过将对象声明为“类”来实现的。这样的对象可以采用其声明类型或该类型的任何后代的特性。

面向对象编程增加了创建可重用代码的可能性。Fortran 程序员习惯于将常用



将算法转化为过程，然后将过程分组到库中，以便代码可以重用。在第10章中，我们已经看到可以编写通用代码的工具，这些代码以单一方式编写，但可以由编译器或预处理器扩展，以处理各种输入参数秩、数据类型、种类等。现在，借助Fortran 2003提供的完整面向对象编程能力，程序员创建易于维护和扩展的可重用代码的能力得到了进一步增强。

本章余下部分包含五个节：第一节介绍设计派生类型的一些基本规则；这些规则同样适用于仅遵循Fortran 95标准编写的派生类型以及为Fortran 2003编写的类型。第二节包含派生类型的创建、构造、初始化和赋值的指导原则。这里，重点在于不涉及面向对象的类型方面。最后三节构成一个组：第三节介绍类型绑定过程和第四节继承。在这两节中的第一节中，解释了这些过程的用法。该节再次讨论创建、构造等，重点介绍需要类型绑定过程的特性和功能。在本节中，介绍了必须作为类型绑定过程编写的终结过程。在继承一节中，其余指导原则解释了类型绑定过程如何实现面向对象方法的继承。常规多态和无限多态均在最后一节中解释（参见参考文献[12]）。

### 11.1 类型和类设计

本节中的规则是通用规则，同样适用于所有派生类型；它们适用于符合Fortran 95标准编写的代码。

#### 133. 在其自身模块中定义每个派生类型，并附带其类型特定过程。

为便于维护，每个主要派生类型应定义在独立的模块中。这样一来，一种类型的数据对象可以轻松地成为另一种类型或多种类型的组件（参见规则120）。

通常需要的类型特定过程（包括类型绑定过程）也应与其类型定义一起打包。应考虑的最小过程集包括：

- 初始化过程 – 超出默认初始化所能实现的范围（参见第7.1节）
- 终结过程 – 当派生类型对象控制需要在对象不再存在时进行特殊处理的资源时（参见规则147）
- 访问器过程 – 允许其他程序单元按需访问派生类型对象的各个私有组件（参见规则135）
- 定义的运算符 – 如赋值、相等和不相等
- 打印过程 – 用于调试类型（参见规则110和145）
- 模块特定错误处理程序 – 用于统一处理错误

#### 134. 为每个派生类型使用唯一名称。

为派生类型始终选择唯一名称。符合标准的编译器*不应*编译以下代码，因为两个不同的模块Name1_mod和Name2_mod都定义了名为same_name_t的类型，各自不同，并且都在主程序中使用，从而产生歧义。

```
module Name1_mod
  implicit none
  private
  public :: same_name_t

  type same_name_t
    integer :: int_a = 0
    real    :: real_a = 1.0
  end type same_name_t
  ...
contains
  ... module procedures
end module Name1_mod

module Name2_mod
  implicit none
  private
  public :: same_name_t

  type same_name_t
    integer :: int_a = 0
    real    :: real_a = 1.0
  end type same_name_t
  ...
contains
  ... module procedures
end module Name2_mod

program Same_name
  use Name1_mod, only : same_name_t
  use Name2_mod, only : same_name_t
  implicit none

  type (same_name_t) :: name_var

  name_var%int_a = 1.0
  ...
end program Same_name
```

如果两个类型定义都包含sequence语句，则适用例外，从而使它们成为序列类型。这些类型的物理存储和顺序是固定的，从而允许数据块的存储关联。它们服务于其目的，例如访问外部遥测数据，其中数据按特定顺序排列，但其使用受到限制（参见参考文献[38]和规则112）。这里类型same_name_t是一个序列类型：

```
type same_name_t
sequence
integer :: int_a = 0
real :: real_a = 1.0
end type same_name_t
```

#### 135. 将不需要用于计算密集型计算的派生类型的任何数据组件声明为私有。使用类型绑定访问器过程提供对其声明的组件的访问。

使用面向对象编程技术的良好编程实践建议隐藏派生类型的组件。程序通过对象的方法完成与具体对象的所有交互。这称为“封装”。在Fortran中，封装的单位是模块。模块中几乎所有实体在模块内均可公开访问，无论它们是否具有public或private属性。其他模块通过使用use语句获得对模块公共实体的访问权限。这授予它们使用访问权限。它们可以进一步使用only选项和重命名功能来限制和修改访问（参见规则48和49）。此规则适用于通过use关联访问其他模块的模块。

默认情况下，所有派生类型组件都具有public属性。您可以将private属性分配给所有组件，或者，从Fortran 2003开始，您可以按组件逐个分配这两个属性之一。要公开访问私有组件，您需要编写访问器例程。在紧随其后的示例中，子程序Set_rgb是私有组件数组rgb的访问器过程，作为类型绑定过程编写。

```
module Pixel_mod
implicit none
private
public :: NO_OF_PRIM_COLS

integer, parameter :: NO_OF_PRIM_COLS = 3

type, public :: pixel_t
private
integer :: rgb(NO_OF_PRIM_COLS) = 0
... other components
contains
```

```
procedure :: Set_colors => Set_rgb
... other procedures
end type pixel_t
```

```
contains
subroutine Set_rgb(this, colors)
class(pixel_t), intent(in out) :: this
integer, intent(in) :: colors(NO_OF_PRIM_COLS)
this%rgb = colors
end subroutine Set_rgb
```

```
end module Pixel_mod
```

以下是调用Set_colors的一段代码。

```
type(pixel_t) :: pixel_grid(GRID_SIZE, GRID_SIZE)
call pixel_grid(ir, ic)%Set_colors(&
[WHITE, i = 1, NO_OF_PRIM_COLS])
```

但是，如果某个组件在耗时计算中反复使用，可以将其保留为公开并在计算中直接使用。在下一个示例中，一块板被分割成一个元素网格，每个元素具有不同的初始温度。这些元素是派生类型grid_t，在以下Grid_mod模块中定义。最终温度通过反复调用模块后面的代码来确定，通过对相邻元素的温度进行平均来迭代求解。如果调用次数很多，这可能会很耗时，因为会反复调用一个函数来获取每个元素的温度。

```
module Grid_mod
implicit none
private
type, public :: grid_t
real :: temp = 0.0
... other components
end type grid_t
...
end module Grid_mod
```

```
use grid_mod, only : grid_t
integer, parameter :: GRID_SIZE = 10000
integer :: ir, ic
type(grid_t), dimension(GRID_SIZE, GRID_SIZE) :: plate_elems, new_plate_elems
```

```
... code to initialize temperatures
loop_rows: do ic = 2, size(plate_elems, dim=2) - 1
loop_cols: do ir = 2, size(plate_elems, dim=1) - 1
! ... interior elements
! ... compute temperature from surrounding elements.
new_plate_elems(ir, ic)%temp = 0.25 * &
(plate_elems(ir-1, ic)%temp + &
plate_elems(ir+1, ic)%temp + &
plate_elems(ir, ic-1)%temp + &
plate_elems(ir, ic+1)%temp)
end do loop_cols
end do loop_rows
... similar code for boundary elements
```

作为直接访问的替代方案，可以使用返回指针的访问器快速访问其值。在当前示例中，类型grid_t将这样编写：

```
module Grid_mod
implicit none
private
type, public :: grid_t
real, private :: temp = 0.0
... other components
contains
procedure :: Get_temp_ptr
! ... other get-bound procedures
end type grid_t
...
contains
function Get_temp_ptr(this) result(return_ptr)
class(grid_t), intent(in), target :: this
real, pointer :: return_ptr
! quick; no copy involved
return_ptr => this%temp
end function Get_temp_ptr
end module Grid_mod
```

进行此修改后，前面代码中循环体将如下所示：

```
new_plate_elems(ir, ic)%temp = 0.25 * &
(plate_elems(ir - 1, ic)%Get_temp_ptr() + &
plate_elems(ir + 1, ic)%Get_temp_ptr() + &
plate_elems(ir, ic - 1)%Get_temp_ptr() + &
plate_elems(ir, ic + 1)%Get_temp_ptr())
```





这是少数几个函数可以安全返回指针的情况之一。没有可能导致内存问题的所有权问题。

### 11.2 创建、构造、初始化和赋值

#### 创建

对象可以以多种方式创建。第 7.1 节包含同样适用于内置类型和派生类型对象的规则。在本节中，我们将重点放在派生类型对象上。创建对象的最基本方法是简单的标量或数组声明。

```
type(object_t) :: object_1, obj_vector(100)
type(object_t), target :: obj_tar, obj_mat3tar(:, :)
! object is created by an assignment or an allocation
type(object_t), allocatable :: object2, obj_mat2(:, :)
! object may be created by an allocation (but may
! be associated with a previously created object)
type(object_t), pointer :: obj_p, obj_mat_row_p(:, :)
```

对象也可能以不明显的方式创建。函数的返回值可以是派生类型。带有 intent (out) 的过程参数也会创建对象。同样，涉及对象的表达式也可以创建临时对象。

#### 构造

与其他面向对象语言不同，Fortran 不支持用户定义的构造函数，即在以任何方式创建派生类型对象时自动执行的过程。派生类型规范中组件的可选默认初始化是自动初始化对象的唯一途径。Fortran 确实有所谓的“结构构造函数”。这些将在下一节关于初始化的内容中解释。尽管它们被称为构造函数，但从严格的面向对象意义上讲，它们并不是真正的构造函数，因为它们不会在每次创建对象时自动执行；相反，必须在需要执行的每个位置将其显式写入代码中。

#### 初始化，第 1 部分：组件初始化

以下规则适用于在定义中初始化派生类型的组件：

- 136. 尽可能在定义中初始化派生类型的组件。始终将指针组件初始化为 null()。

每当派生类型变量进入作用域，即被创建时，其组件将采用其定义中可选指定的值（参见规则 137）。例如，如果子程序有一个派生类型的虚拟参数，其 intent 为 intent (out)，并且该类型的任何组件在

```
type vector_t
 ! set all components of origin = 0.0
 real, dimension(3) :: origin = 0.0, &
  dir_cosines = [1.0, 0.0, 0.0]
 real :: vec_len = 0.0
end type vector_t
```

中初始化，则在带有以下接口的程序入口时，虚拟参数 ret_value 的组件值将按定义中指定的方式初始化：

```
subroutine Init_vector (origin, components, ret_value)
 real, dimension(3), intent (in) :: origin, components
 type (vector_t), intent (out) :: ret_value
end subroutine Init_vector
```

#### 137. 在参数化派生类型的定义中初始化所有派生类型参数。

在定义参数化派生类型时，初始化长度和 kind 类型参数。下面是一个包含文本标签的类型示例。类型参数和组件都已初始化（参见规则 136）。

```
integer, parameter :: MAX_LENGTH = 80
type, public :: label_t (text_j, text_k, loc_k)
 integer, len :: text_j = MAX_LENGTH
 integer, kind :: text_k = kind ("a"), &
  loc_k = selected_int_kind(3)
 character (len=text_j, kind=text_k) :: text = ""
 integer (kind=loc_k) :: location (2) = 0
end type label_t
```

#### 初始化，第 2 部分：结构构造函数

结构构造函数可用于在声明中初始化变量，并在表达式中创建无名对象。但是，与第 1 部分中描述的行为不同，结构构造函数仅在它们（即构造函数）在代码中显式指定时才初始化派生类型组件。

下面是两个使用结构构造函数初始化数据的示例：第一个是名为 blood_cells 的 cell_t 类型数组，第二个是名为 us_flag_colors 的 color_t 类型变量。赋值语句右侧的每个无名表达式，例如 cell_t ("red") 和 colors_t ("red")，也都是结构构造函数。

```
! initialization in a declaration.
type(cell_t) :: blood_cells(2) = &
[cell_t("red"), cell_t("white")]

! initialization in an assignment.
type(colors_t), allocatable :: us_flag_colors(:)
...
us_flag_colors = [colors_t("red"), &
colors_t("white"), colors_t("blue")]
```

#### 138. 始终在结构构造函数中使用关键字。

在派生类型结构构造函数中使用关键字，可以覆盖类型定义中给组件的初始值。它允许派生类型定义在程序开发和维护过程中发生变化，包括其内容（组件）及其顺序，而不会影响现有代码。下面是一个包含多态派生类型（参见第 11.5 节）的简短程序。首先，定义两个类型，各自在自己的模块中。随后是一个使用结构构造函数的简短程序：

#### 示例 11.1：程序 Comp_name

```
module Position_mod
implicit none
private

type, public :: pos_t
real :: xy_coords(2) = 0.0
contains
procedure :: Get_coords
end type pos_t

contains

function Get_coords(this) result (ret_vals)
class(pos_t), intent(in) :: this
real (kind(this%xy_coords)) :: ret_vals(2)

ret_vals = this%xy_coords
end function Get_coords
end module Position_mod

module Pixel_mod
use Position_mod, only : pos_t
implicit none
private
public :: BLACK, GRAY, WHITE
```

```fortran
integer, parameter :: &
MAX_LEVEL = 256, GRAY_LEVEL = MAX_LEVEL / 2
integer, parameter :: &
BLACK = 0, GRAY = GRAY_LEVEL, WHITE = MAX_LEVEL

type, public, extends (pos_t) :: pixel_t
integer :: rgb(3) = BLACK
contains
procedure :: Get_rgb
end type pixel_t
```

```fortran
contains
function Get_rgb (this result (ret_vals))
class (pixel_t), intent (in) :: this
integer (kind=kind (this%rgb)) :: &
ret_vals(size (this%rgb))
ret_vals = this%rgb
end function Get_rgb
end module Pixel_mod
```

```fortran
program Comp_name
use Position_mod, only : pos_t
use Pixel_mod, only : GRAY, pixel_t
implicit none

integer, parameter :: I_ROWS = 10, I_COLS = 10
type (pixel_t), allocatable :: pixels(:, :)
type (pos_t) :: loc
integer :: alloc_stat

allocate (pixel_t :: pixels(I_ROWS, I_COLS), &
stat=alloc_stat)
if (alloc_stat == 0) then

! two structure constructors with keywords:
! use name of the parent type in pixel_t.
! override default rgb component.
loc = pos_t (xy_coords=[5.3, -4.2])
pixels = pixel_t (rgb=GRAY, pos_t=loc)

print *, "rgb = ", pixels(1, 1)%rgb
print *, "xy_coords = ", pixels(1, 1)%xy_coords
else
print *, "allocation problem"
stop
end if

end program Comp_name
```

#### 139. 在声明参数化派生类型以及使用结构构造函数初始化它们时，始终使用关键字指定类型参数的值。

Fortran 2003 标准规定了声明派生类型时使用的类型参数顺序。对于非扩展类型，该顺序为定义中类型参数的顺序。对于扩展类型，顺序首先是父类型的类型参数，然后是子类型的类型参数，两者均按其各自定义中指定的顺序排列。为避免混淆，请使用关键字指定值。下面是这样的类型 temp_grid_t 的定义：

```fortran
integer , parameter :: SP = selected_real_kind(6, 37)
integer , parameter :: DP = selected_real_kind(15, 307)
integer , parameter :: DEF_COLS = 20, DEF_ROWS = 20
```

```fortran
type temp_grid_t (prec , cols , rows)
    integer , kind :: prec = SP
    integer , len :: cols = DEF_COLS, rows = DEF_ROWS
    real (kind=prec) :: temperatures(rows , cols) = 1.0
end type temp_grid_t
```

当 temp_grid_t 类型的数据对象通过进入作用域来初始化时，其组件和类型参数将采用类型定义中指定的默认值。可以覆盖长度类型参数（仅限长度）的默认值，可以在声明中或使用结构构造函数来实现，如下面的两个示例所示：

```fortran
! declaration
type (temp_grid_t (cols=40, rows=40)) :: temp_grid_1
...
! structure constructor
type (temp_grid_t) :: temp_grid_2
temp_grid_2 = temp_grid_t (cols=40, rows=40) &
       (temperatures = 100.0)
```

#### 140. 对于需要大量初始化的派生类型，考虑使用用户定义的结构构造函数。

Fortran 2003 引入了为需要更广泛初始化的对象覆盖默认结构构造函数的功能。例如，对象可能需要从数据文件中读取一些元素，因此可以编写一个过程并在对象创建后显式调用它。这是通过创建一个名称与派生类型相同但接口与默认构造函数的接口明确不同的通用函数来完成的。

例如，下面是一段代码。它包含一个需要由子程序初始化的类型。与显式调用例程不同，一个逻辑


组件指示该类型的变量是否已初始化，结构构造函数的重写会导致初始化发生。

```
module Mesh_mod
implicit none
private

type, public :: mesh_t
   character(:), allocatable :: filename
   integer, allocatable :: pts(:, :)
   integer, allocatable :: connects(:, :)
   logical :: init = .false.
end type mesh_t

! create structure constructor override by interface
! whose name is the type.
interface mesh_t
   module procedure Mesh_t_const
end interface

contains
! procedure called when using constructor override.
function Mesh_t_const (mesh_file) &
   result (return_value)
   character(*), intent (in) :: mesh_file
   type (mesh_t) :: return_value
   call Mesh_init (return_value, mesh_file)
end function Mesh_t_const

subroutine Mesh_init (this, mesh_file)
   type(mesh_t), intent (in out) :: this
   character(*), intent (in) :: mesh_file

   integer :: io_stat

   ! ... code to open, read, and close the file,
   ! ... setting io_stat at each stage.
   if (io_stat == 0) this%init = .true.
end subroutine Mesh_init

end module Mesh_mod
```

以下构造函数将触发对用户定义构造函数的调用：

```
type (mesh_t), intent (in out) :: mesh
...
if (.not. mesh%init) &
   (mesh = mesh_t (mesh_file="data_dir/mesh.def"))
```

在此处，构造函数重写的接口与默认构造函数有明确区别。因此，以下构造函数将触发普通结构构造函数，而非用户定义的构造函数：

```
mesh = mesh_t ( filename="data_dir/mesh.def", &
pts=null(), connects=null(), init=.false. )
```

在可能存在歧义的情况下，可以通过将组件的可访问性指定为 private，来确保仅从模块外部调用用户编写的重写构造函数，而非默认构造函数。如果无法做到这一点，则始终在重写中指定与组件名称不同的参数名，并根据需要使用关键字来调用默认构造函数或重写构造函数。如果重写的函数语句接口如下所示：

```
function Mesh_t_const (mesh_file, pts, con) &
result (return_value)
```

以下两条语句中，第一条调用默认构造函数，第二条调用重写构造函数：

```
! dummy argument keyword is component name: default
! constructor
mesh_t (filename = "data_dir/mesh.def", &
       pts = null(), connects = null() )
...
! dummy argument keyword is argument name of override:
! override constructor
mesh_t (mesh_file = "data_dir/mesh.def", &
       pts = null(), cons = null() )
```

用户定义结构构造函数的一项重要限制是，它们不能用于变量声明中的初始化表达式。

赋值。本节讨论使用定义的赋值进行广泛的派生类型初始化。

#### 141. 对于需要大量初始化的派生类型，考虑使用定义的赋值。

实现规则140中描述的扩展初始化的另一种方法是使用定义的赋值。定义的赋值操作由用户编写的子程序执行，这些子程序被分配给通用说明符 assignment(=)。这是赋值运算符的重载。以下是实现此目的的代码：

```
module Mesh_mod
implicit none
private
public :: assignment (=)

type, public :: mesh_t
    character(:), allocatable :: filename
    integer, allocatable :: pts(:)
    integer, allocatable :: connects(:, :)
    logical :: init = .false.
end type mesh_t

interface assignment (=)
    module procedure Mesh_t_assign
end interface

contains

subroutine Mesh_t_assign (a, b)
    type (mesh_t), intent (out) :: a
    type (mesh_t), intent (in) :: b

    ! assign on a component-by-component basis.
    ! (a = b, itself an assignment, generates an
    ! illegal and endless recursive call.)
    if (b%init) then
        a%filename = b%filename
        a%pts = b%pts
        a%connects = b%connects
        a%init = b%init
    else
        call Mesh_init (a, mesh_file=b%filename)
    end if
end subroutine Mesh_t_assign

subroutine Mesh_init (this, mesh_file)
    type (mesh_t), intent (in out) :: this
    character(*), intent (in) :: mesh_file

    integer :: io_stat

    ! ... code to open, read, and close the file,
    ! ... setting io_stat at each stage.
    if (io_stat == 0) this%init = .true.
end subroutine Mesh_init

end module Mesh_mod
```

与规则140中的代码相比，有了此代码后，mesh_t 对象可以通过在赋值中简单地使用结构构造函数来触发初始化：

```
! Assignment invokes call to Mesh_t_assign
! with default constructor on r.h.s. of =
mesh = mesh_t (filename="data_dir/mesh.def")
```

还需注意，由于使用了可分配数组组件，因此无法在类型定义中指定其默认初始化，它们将在结构构造函数中初始化为未分配状态。这是 Fortran 2008 特性。对于 Fortran 2003 编译器，需要显式使用内置函数 null() 才能达到相同目的：

```
mesh = mesh_t ( filename="data_dir/mesh.def", &
pts=null(), connects=null() )
```

对此有一个注意事项：编写此特定赋值时假设 mesh_t 的数据组件是 public 的；否则，你无法从模块外部访问它们。如果数据组件是 private 的，如规则135对大多数情况所建议的那样，仍然可以使用定义的赋值。一种方法是编写一个公共模块函数，返回目标类型（示例中的 mesh_t）的变量，其虚拟参数对应 filename 组件：

```
function Build_mesh_t ( filename ) result (return_mesh_t)
character(*), intent (in) :: filename
type (mesh_t) :: return_mesh_t
return_mesh_t%filename = filename
end function Build_mesh_t
```

如果定义的赋值按如下方式编写，则将正常工作：

```
mesh_object=Build_mesh_t ( filename="data_dir/mesh.def" )
```

### 11.3 类型绑定过程和过程指针组件

类型绑定过程在 Fortran 2003 中引入，与类型设计和面向对象编程密切相关。本节讨论其一般功能。第一条规则解释其语法、可访问性和调用；第二条解释如何使用通用语句从两个或多个此类过程创建通用名称。第三条转向一个相关且类似的特性，即过程指针组件，也简称为过程组件。

#### 142. 编写类型绑定过程以实现继承和多态。

在面向对象术语中，绑定到特定类型对象的过程称为方法；调用该过程称为“向对象发送消息”。对象的创建称为“实例化”。在 Fortran 2003 中，你通过编写类型绑定过程来创建方法。

类型绑定过程是继承中不可或缺的工具。它们的使用大大减少了重写代码的需求，但你不必将其使用限制在扩展类型上；你可以对所有派生类型使用它们。

本准则接下来将对类型绑定过程进行基本描述：用于声明它们的语法，以及决定它们如何在定义它们的程序单元之外的程序单元中可访问和被调用的属性。

**基本语法** 类型绑定过程在派生类型定义中，由关键字 contains 标记的单独部分中指定。

```
module Pt2d_mod
  implicit none
  private
  public
  type, public :: pt2d_t
    private
    real :: x = 0.0, y = 0.0
  contains
    ! binding-name => [procedure-name]
    ! no procedure name if it is the same as the
    ! binding name
    procedure :: Add_points
    procedure :: Get_length => Comp_dist
    ! more process binding statements.
  end type pt2d_t
  ...
contains
  ! ... code for procedure Add_points
  function Comp_dist (pt1, pt2) result (ret_val)
    ! class must be used for the passed argument.
    class (pt2d_t), intent (in) :: pt1, pt2
    real ( kind = pt1%x ) :: ret_val
    real ( kind = pt1%x ) :: x_dist , y_dist
    ! executable code
  end function Comp_dist
  ...
end module Pt2d_mod
```

**可访问性：** public 和 private。前面代码的一个重要特点是，类型绑定过程未列在模块作用域的 public 语句中。它们的可访问性与模块过程及其他具有模块作用域的实体不同。




关于类型绑定过程可访问性的具体特征如下：

- 除非在派生类型定义中使用 private 关键字专门声明为私有，否则类型绑定过程是公有的。此外，即使特定过程被赋予私有属性，当它们被指定为泛型时，与其绑定的泛型过程、赋值或用户定义运算符也可以被赋予公有属性。

- 要使类型绑定过程具有公有可访问性，即使模块的默认可访问性是私有，类型绑定过程也无需在 public 语句中专门赋予公有属性。但是，该类型必须是公有的。

- 即使绑定名称未列在 use 语句的 only 选项后的实体中，类型绑定过程也可通过模块关联来访问。但是，它绑定的类型必须可访问。用于获取此访问权限的 use 语句示例如下：

```
use Pt2d_mod, only : pt2d_t
```

调用：pass 和 nopass 下面是调用绑定 Get_length 的代码，这会导致对特定过程 Comp_dist 的引用。

```
type (pt2d_t) :: point_a, point_b
real :: distance
```

```
! Invoke binding name
distance = point_a%Get_length (point_b)
```

每个类型绑定过程和过程组件默认都具有 pass 属性。这意味着对象作为实际参数传递，而该参数同样默认对应特定过程接口的第一个虚拟参数。对于子程序 Comp_dist，数据引用是 point_a。

pass 属性的替代方案是 pass (arg-name) 和 nopass。第一种提供了一种方法，用于指定除第一个以外的虚拟参数作为要传递的对象。在这里，过程 Comp_dist 的第二个参数是被传递的参数：

```
procedure, pass (point_2) :: Get_length => Comp_dist
distance = point_b%Get_length (point_a)
```

如果赋予 nopass 属性，则根本不传递对象。此功能对于对整个类而非特定对象进行操作的过程很有用。但是请注意，调用该过程所使用的语法与具有 pass 属性的过程相同（参见规则 144）。

```
procedure, nopass :: Calc
...
call obj%Calc ()
```

#### 143. 为执行类似任务但具有不同虚拟参数的类型绑定过程创建泛型规范。

使用 generic 关键字创建泛型绑定，可以使两个或多个类型绑定过程变为泛型，也就是说，可以使用一个通用名称来调用它们。这使得泛型说明符（即通用名称）以与规则 126 中解释的泛型接口块相同的意义成为泛型，且适用于那里的相同规则也适用于泛型绑定。以下类型定义展示了此工作原理：

```
module Simple_mod
  type, public :: simple_t
    integer :: int_comp
    real :: real_comp
  contains
    ! no public access to procedures
    private
    procedure :: Set_int_comp
    procedure :: Set_real_comp
    ! public access to generic binding
    generic, public :: Set => Set_int_comp
    generic, public :: Set => Set_real_comp
  end type simple_t
  contains
    ...
    subroutine Set_int_comp (this , passed_int)
      class (simple_t), intent (in out) :: this
      integer, intent (in) :: passed_int
      this%int_comp = passed_int
    end subroutine Set_int_comp
    ... similar code for set_real_comp .
  end module Simple_mod
```

泛型说明符是 Set。以下是对它的两次调用——第一次设置整数组件的值，第二次设置实数组件的值：

```
type (simple_t) :: simple_obj
  integer :: int_val
  ...
  call simple_obj%Set (int_val)
  call simple_obj%Set (4.52)
```

#### 144. 使用过程指针组件调用具有相同接口的不同子程序。

在规则 90 中，我们介绍了过程指针。在这里，我们介绍过程指针组件，它们也是此类指针。它们与类型绑定过程有许多共同之处：可以赋予它们的属性、用于调用它们的语法以及用于管理其行为的规则。下一个示例是一个名为 Transaction 的完整程序，演示了这些类型的组件。在必要时，代码中的注释指出了过程组件的一些特征。关键字 procedure 后面括号中的术语被指定为 *接口说明符*。它可以是抽象接口的名称，也可以是具有显式接口的特定过程的名称。过程组件与类型绑定过程共享 pass 和 nopass 属性，且该属性的特性对两者相同。

#### 清单 11.2: 程序 Transaction

```
module Transaction_mod
implicit none
private
public :: BUY, Execute_op, Print_report, SELL

enum, bind(C)
   enumerator :: NO_OP = 0, BUY, SELL
   enumerator :: BRIEF = 1, DETAIL
end enum

type, public :: transaction_t
   integer :: trans_id, i_op
   character(len=*), allocatable :: trans_name, comment
   real :: amount, price
! procedure component declared with data components,
! not with type-bound procedures.
procedure (Print_type), pointer, private :: &
   Print_ptr => null ()
end type transaction_t

abstract interface
   subroutine Print_type (this)
      import :: transaction_t
      class (transaction_t), intent (in) :: this
   end subroutine Print_type
end interface
```

```
integer , parameter :: NO_OF_OPS = 3, MAX_TRANS = 1000
integer :: id_op = 0, index_current = 0, &
   j_report_level = BRIEF
character (len=*), parameter :: &
   OP_NAMES(0: NO_OF_OPS - 1) = &
   [character(len=5) :: "NO_OP", "BUY", "SELL"]
type (transaction_t), save :: transactions(MAX_TRANS)
contains
function Execute_op (op_name, i_op, op_amount, &
   op_price, op_comment) result (return_id)
character (len=*), intent (in) :: op_name
integer , intent (in) :: i_op
real , intent (in) :: op_amount, op_price
character (len=*), intent (in), optional ::
   op_comment
integer :: return_id
type (transaction_t) :: transaction
return_id = 0
id_op = id_op + 1
transaction = transaction_t (trans_id=id_op, &
   i_op=i_op, trans_name=trim (op_name), &
   comment=null (), &
   amount=op_amount, price=op_price)
if (present (op_comment)) &
   transaction%comment = trim (op_comment)
index_current = index_current + 1
transactions(index_current) = transaction
return_id = id_op
end function Execute_op
subroutine Print_brief (this)
class (transaction_t), intent (in) :: this
write (*, "(A, I0, A)") "id: ", this%trans_id, &
   " name: " // trim (this%trans_name), &
   " operation: " // OP_NAMES(this%i_op)
write (*, "(2(A, F0.3))") " shares: ", this%amount, &
   " price: ", this%price
end subroutine Print_brief
subroutine Print_detail (this)
class (transaction_t), intent (in) :: this
write (*, "(A, I0, A)") "id: ", this%trans_id, &
   " name: " // trim (this%trans_name), &
   " operation: " // OP_NAMES(this%i_op)
write (*, "(2(A, F0.3))") " shares: ", this%amount, &
   " price: ", this%price
if (allocated (this%comment)) &
   write (*, "(A)") "comment: " // trim (this%comment)
end subroutine Print_detail
subroutine Print_report
integer :: j_op
! point procedure component to the appropriate
! procedure.
select case (j_report_level)
case (BRIEF)
forall (j_op=1: index_current) &
   transactions(j_op)%Print_ptr => Print_brief
case (DETAIL)
forall (j_op=1: index_current) &
   transactions(j_op)%Print_ptr => Print_detail
case default
end select
do j_op = 1, index_current
   call transactions(j_op)%Print_ptr ()
end do
end subroutine Print_report
end module Transaction_mod
```

```
program Transaction_demo
use Transaction_mod, only : BUY, Execute_op, &
   Print_report, transaction_t, SELL
implicit none
integer :: id_op
id_op = Execute_op ("AJAX", BUY, 25.2, 3.53)
id_op = Execute_op ("ACME", SELL, 33.3, 8.54, &
   "short sale")
call Print_report
end program Transaction_demo
```

以下是程序输出：

```
id: 1 name: AJAX
operation: BUY
shares: 25.200 price: 3.530
id: 2 name: ACME
operation: SELL
shares: 33.300 price: 8.540
```





Fortran 2008 的一项新功能适用于过程组件初始化，而 Fortran 2003 将其限制为 null() 内在函数。使用 Fortran 2008，您可以通过编写 transaction.t 的派生类型定义来初始化绑定，如下所示：

```
procedure (Print_type), pointer, private :: &
Print_ptr => Print_brief
```

#### 145. 出于调试目的，为每个派生类型编写一个打印其组件的类型绑定过程。

您应该为每个派生类型编写一个打印其组件值的过程。Fortran 2003 引入了定义的派生类型输入/输出（DTIO），可用于编写打印派生类型组件的输出例程（参见规则 110）。

#### 146. 为定义的赋值编写类型绑定子程序。

类型绑定过程的可访问性特征，以及绑定到它们的通用运算符或赋值（参见规则 142），使它们在定义的赋值中特别有用且更安全。它们应替代使用模块过程编写的用户定义结构构造函数（参见规则 140）。这些特征意味着，如果定义的赋值是类型绑定过程，则总会执行；如果两者都是相同的派生类型，几乎不可能发生变量对表达式的内在赋值。

本规则回到规则 141。在该规则中，定义的赋值是使用模块过程创建的。现在它是使用类型绑定过程创建的。类型 mesh.t 的定义现在如下：

```
module Mesh.mod
implicit none
private
type, public :: mesh.t
character (:), allocatable :: filename
integer, dimension (:), allocatable ::
pts, connects
logical :: init = .false.
contains
! no public access to the procedure.
private
procedure :: Mesh.t.assign
! public access to the assignment
generic, public :: assignment (=>) => Mesh.t.assign
end type mesh.t
```

有了这段代码，就可以编写如下赋值：

```
type (mesh.t) :: mesh.a, mesh.b
...
mesh.a = mesh.b
```

#### 147. 为所有具有指针组件或在不再存在时需要特殊处理的派生类型提供终止子程序。

如章节介绍中所述，虽然 Fortran 不支持自动析构函数，但它支持用户定义的终止过程，在其他语言中通常称为析构函数。这些是类型绑定过程，程序会在派生类型对象不再存在时调用它们。终止过程允许您干净利落地处理具有非简单组件（如指向其他对象的指针、引用计数以及保留了打开数据文件等资源的对象）的对象。

当派生类型对象不再存在时，程序会自动调用类型绑定的终止子程序。为了防止内存泄漏和悬空指针，您应该编写一个处理所有派生类型指针组件的子程序。此外，需要特殊处理的组件（如表示需要关闭的打开文件的文件单元号）也应进行处理，以正确释放其资源。

引用规则 146 中展示模块 mesh.mod 和派生类型 mesh.t 的代码，我们为文件对象添加一个单元号组件。

```
type, public :: mesh.t
   integer :: unit_number = INVALID_UNIT
   character(*), allocatable :: filename
   integer, dimension(:,:), pointer :: pts, connects
   logical :: init = .false.
contains
   private
   ...
end type mesh.t
```

现在，当 mesh.t 类型的变量超出作用域且不再存在时，需要正确关闭文件。此外，还有两个指针组件需要处理。如果 mesh.t 类型的对象是可分配的，则在分配对象时只有 filename 会自动释放。以下代码会导致 filename 以及 mesh.t 被释放：但是，文件不会自动关闭，指针也不会自动释放。

```
type, allocatable :: mesh.t
...
deallocate (mesh.t, stat=alloc_stat)
```

在以下子程序 Mesh_generate 中，当变量 temp_mesh 在子程序退出时超出作用域时，temp_mesh 的任何组件都不会被释放，因为没有启动释放过程。

```
subroutine Mesh_generate (this)
    type (mesh.t), intent (in out) :: this
    type (mesh.t) :: temp_mesh
    ! code that allocates all components of variable
    ! ... temp_mesh and copies it on exit to argument this if
    ! ... there are no errors.
end subroutine Mesh_generate
```

为了确保文件始终关闭且组件被释放，您需要编写如下所示的终止器：

```
type, public :: mesh.t
    integer :: unit_number = INVALID_UNIT
    character (:), allocatable :: filename
    integer, dimension (:,:), pointer :: pts, connects
    logical :: init = .false.
contains
    private
    procedure :: Mesh.t.assign
    generic, public :: assignment (=) => Mesh.t.assign
    final, public :: Finalize => Final_mesh
end type mesh.t
```

```
contains
! finalizer
subroutine Final_mesh (this)
    type (mesh.t), intent(in out) :: this
    integer, parameter :: IO_MESSAGE_LEN = 80
    logical :: file_opened
    integer :: io_stat, dealloc_stat
    character (IO_MESSAGE_LEN) :: io_message
    if (associated (this%pts) ) &
        deallocate (this%pts, stat=dealloc_stat)
    if (associated (this%connects) ) &
        deallocate (this%connects, stat=dealloc_stat)
    inquire (unit=this%unit_number, opened=file_opened, &
        iostat=io_stat, iomsg=io_message)
    if (file_opened) close (this%unit_number, &
        iostat=io_stat, iomsg=io_message)
end subroutine Final_mesh
```

#### 148. 了解发生终止的情况。

正如对象可能以不明显的方式创建一样，终止器也可能以不明显的方式被调用。标准列出了发生终止的七种情况以及两种发生情况取决于处理器的附加情况（参见参考文献 [399]）。

为了避免意外行为，程序员需要了解发生终止的三种较为不寻常的情况：

- 如果指针的目标具有终止器，则在释放指针时会终止目标。

```
type (mesh.t), target :: obj_mesh_t
type (mesh.t), pointer :: mesh_ptr
...
mesh_ptr => obj_mesh_t
...
deallocate (mesh_ptr, stat=alloc_stat)
```

- 如果派生类型对象具有终止器，并且它是具有 intent (out) 属性的子程序虚参对应的实际参数，则在进入子程序时会终止该对象。

在这里，规则 147 中子程序 mesh_generate 的参数 this 的意图被更改为 intent (out)。对 mesh_generate 的调用将引用对象 mesh_1 的终止器，如果文件 mesh_1%unit_number 已打开，则将其关闭：

```
subroutine Mesh_generate (this)
type (mesh.t), intent (out) :: this
end subroutine Mesh_generate
...
type (mesh.t) :: mesh_1
...
call mesh_generate (mesh_1)
...
```

- 另一种情况是内在赋值。在以下代码片段中，变量 obj_mesh_t 是 mesh.t 类型。虚参将在赋值之前被终止：

```
subroutine Mesh_generate (this)
type (mesh.t), intent (in out) :: this
...
type (mesh.t) :: obj_mesh_t
...
this = obj_mesh_t
end subroutine Mesh_generate
```

需要注意的是，当通过执行 stop 语句或遇到主程序单元的末尾来结束程序时，活动对象的终止不会发生。因此，如果对象需要终止，应显式调用终止过程。

### 11.4 继承

#### 149. 对 Has-A 关系使用类型包含，对 Is-A 关系使用类型扩展。

从其他对象构建对象时，有两种基本技术：类型包含和类型扩展。第一种，类型包含，自 Fortran 90 起即可用，是其“基于对象”编程模型的一个特性。第二种，类型扩展，是 Fortran 2003 引入的一个更强大的特性。

**[类型包含]** 当对象嵌套在派生类型中时，会发生类型包含。类型包含代表从包含对象的角度来看的“有一个”关系。包含的对象是派生类型的组件。下一个代码中定义的两个类型，photograph.t 和 organism.t，演示了这一点：

```
module Photograph.mod
implicit none
private

type, public :: photograph.t
  character(:), allocatable :: mesh_file
contains
  procedure, private :: Photograph_t_print
  generic :: Print => Photograph_t_print
end type photograph.t

contains
  subroutine Photograph_t_print (this)
    class (photograph.t), intent (in) :: this

    print * , "Photo in file: " // trim (this%mesh_file)
  end subroutine Photograph_t_print
end module Photograph.mod
```

```
module Organism.mod
use Photograph.mod , only : photograph.t
implicit none
private
```



#### 类型扩展

类型扩展表示一种“是一种”关系。在 Fortran 2003 中，这是通过 extends 属性实现的。当现有对象需要扩展为更专门的类型时，使用这种关系。扩展后的对象仍然拥有原始基对象的所有属性，包括复用基对象的数据组件、过程组件和类型绑定过程。新对象可以添加可能与父对象无关的额外组件和类型绑定过程。

类型扩展是一种非常强大的技术，因为它允许复用父对象的所有类型绑定过程。在定义多个专门但相关的类型时，这可以大幅减少重复代码的数量。父类型包含各种专门类型共有的组件和类型绑定过程。专门类型随后可以根据需要自由实现新的组件和过程。以下是一个基于原始派生类型 organism_t 的扩展派生类型，它包含关于动物的专门信息：

```
type, public :: organism_t
private
real :: average_life = 0.0
real :: average_mass = 0.0
character(:), allocatable :: latin_name
! has a photograph of the object
type(photograph_t), pointer :: image => null()
contains
procedure :: Organism_t_print
generic :: Print => Organism_t_print
end type organism_t
```

```
contains
subroutine Organism_t_print (this)
class(organism_t), intent(in) :: this
print *, 'organism_t', trim(this%latin_name)
print *, 'avg life:', this%average_life
print *, 'avg mass:', this%average_mass
if (associated(this%image)) call this%image%Print
end subroutine Organism_t_print
...
end module Organism_mod
```

```
type, extends(organism_t) :: animal_t
integer :: no_of_eyes = 2
integer :: no_of_legs = 4
logical :: warm_blooded = .true.
end type animal_t
```

使用扩展类型的应用程序引用原始类型中的组件，仿佛没有发生扩展一样。也就是说，如果我们有一个名为 animal_array 的 animal_t 类型数组，其父类型为 organism_t，那么引用其元素平均质量的两种语法正确的方式是：

```
animal_array(j)%average_mass
...
animal_array(j)%organism_t%average_mass
```

#### 150. 为应用程序提供抽象基对象类型。

应用程序范围的基对象类型是所有其他类型的父类型，也就是说，所有其他对象都是从它扩展而来的。在某些面向对象语言中，所有对象都自动拥有预定义的基对象。例如，在 Java 中有一个名为 Object 的基类型。要在 Fortran 中实现这一点，你必须定义自己的基类型，然后将所有类型从它扩展而来。这样的基对象类型可以非常简单，只包含少量高频使用的组件和类型绑定过程。它甚至可以是空的。为此，包含延迟类型绑定过程的抽象派生类型很有用。抽象类型就是如此。你不能声明一个数据对象为抽象类型，尽管多态变量可以是（参见规则 152）。你可以将其仅用作其他类型的父类型。接口中的关键字 abstract 与关键字 deferred 结合，意味着该接口是一个模板，并且必须为抽象类型的直接后代的特定数据类型编写与延迟过程接口完全匹配的特定过程。以下是一个示例基对象的模块：

```
module Base_object_mod

! Purpose: A module defining an abstract type that every
! derived type is extended from.

implicit none

private

type, abstract, public :: base_object_t

contains

procedure (Print_type), deferred :: Print

end type base_object_t

abstract interface

subroutine Print_type(this)

! Purpose: Interface for type-bound procedure to print
! type components. All immediate descendants must
! possess this procedure with the identical interface.
```

```
implicit none
import :: base_object_t
class(base_object_t), intent(in) :: this
end subroutine Print_type
end interface
end module Base_object_mod
```

#### 151. 为应用程序提供具体基对象类型。

本指南延续规则 150。起点是抽象派生类型 base_object_t。类型 base_object_t 是一个简单类型；它不包含数据或过程指针组件，只有一个延迟的类型绑定过程 Print。如果这对于应用程序来说足够，那么它很可能作为基对象就足够了，所有其他类型都从它扩展而来。如果抽象类型即使稍微多一些组件和延迟过程，那么将此对象立即扩展为非抽象（即具体）类型，并从中扩展所有其他类型可能更有利。以下代码和说明展示了这样做的原因。

假设只向类型添加了两个组件，以及一组伴随的延迟类型绑定过程。

```
type, abstract, public :: base_object_t
  character(:), allocatable :: name
  integer :: err_flg
contains
  procedure (Print_type), deferred :: Print
  procedure (Clear_err_flg), deferred :: Clear_error
  procedure (Get_err_flg), deferred :: Get_error
  procedure (Get_name), deferred :: Get_object_name
  procedure (Set_err_flg), deferred :: Set_error
  procedure (Set_name), deferred :: Set_object_name
end type base_object_t
```

以下是过程接口 Get_err_flg 的抽象接口。其他过程执行类似任务。它们是访问器过程，用于设置或检索适当的组件。

```
abstract interface
  function Get_err_flg(this) result(return_err_flg)
    import :: base_object_t
    class(base_object_t), intent(in out) :: this
    integer(kind(this%err_flg)) :: return_err_flg
  end function Get_err_flg
end interface
```

每个直接从抽象类型 base_object_t 扩展的派生类型都必须为抽象类型中的每个过程提供特定的类型绑定过程。如果应用程序有许多直接从 base_object_t 扩展的派生类型，你将不得不反复复制代码。为了避免这种情况，你应该首先将抽象基对象扩展为非抽象类型：

```
module Concrete_base_object_mod
...
type, public, extends(base_object_t) ::
    concrete_base_object_t
contains
    ! non_overridable: always execute this module's
    ! procedure.
    procedure, non_overridable ::
        Clear_error => Clear_flag
    procedure, non_overridable ::
        Get_error => Get_flag
    procedure, non_overridable ::
        Get_object_name => Get_obj_name
    ! overridable: each child may provide its
    ! own procedure.
    procedure :: Print_flag =>
    procedure, non_overridable :: Set_error => Set_flag
    procedure, non_overridable :: Set_object_name &
        => Set_obj_name
end type concrete_base_object_t
contains
function Get_flag(this) result(return_err_flg)
    class(concrete_base_object_t), intent(in out) ::
        this
    integer :: return_err_flg
    return_err_flg = this%err_flg
end function Get_flag
...
end module Concrete_base_object_mod
```

其中，作为示例，展示了五个所需特定过程中的一个。使用 concrete_base_object_t 作为所有进一步派生类型扩展的起点，无需编写五个不可覆盖过程的代码。

### 11.5 多态性

在讨论面向对象编程中的“多态性”术语时，参考文献 [8] 列出了程序员所指的四种不同的编程能力和技术。其中之一是 ad hoc 重载，即为许多函数分配单个名称的能力，这已在通用编码技术部分讨论过（参见规则 126）。另一种是模板，这是 Fortran 中不可用的能力，除非是参数化派生类型的意义上。这些类型也在通用编码技术部分解释（参见规则 125）。

在本节中，我们将注意力转向多态性的另外两种能力：能够将单个变量动态分配为各种类型之一（可能是用户定义的派生类型或内在类型），以及在继承上下文中，根据过程调用中使用的变量类型调用不同过程（方法）的能力。

本节后续小节中的若干指南引用了两个模块 Pt2d_mod 和 Pt3d_mod 以及一个程序 Type_bound_demo，其源代码可在附录 A.1 中找到。主程序分为两个主要部分：第一部分包含两组测试并演示继承；第二部分包含四组测试并演示多态性。

#### 152. 不要混淆派生数据类型（关键字 type）与多态变量（关键字 class）的含义。

许多面向对象语言将可继承对象称为类。这是 C++、Java、Python、C# 以及 Borland 的 Delphi™ 产品中使用的对象 Pascal 语言所使用的关键字。Fortran 使用关键字 type。在 Fortran 中，使用关键字 class 声明的实体是多态的，它可以是派生数据类型或其任何后代。类实体必须是虚拟参数、可分配变量或指针。

```
class(base_t), intent(in) :: this
class(base_t), allocatable :: class_var
class(base_t), pointer :: class_ptr(:)
```

#### 153. 使用来源分配来分配多态变量。

在规则 79 中，来源分配是在可分配变量的优势类别下讨论的，并且提到这种分配类型同样可以与指针和可分配变量一起使用。然而，来源分配对于多态变量至关重要，因为此类变量不能出现在内在赋值语句的左侧。

给定下一个可扩展类型 pt2d_t 的数组 temp_pts(:) 声明，随后的赋值语句是不正确的；必须使用所示的来源分配。

```
class(pt2d_t), allocatable :: temp_pts(:)
! INCORRECT CODE.
temp_pts = passed_pts
! Correct sourced allocation.
allocate(temp_pts, source=passed_pts, stat=alloc_stat)
```



Fortran 2008 已移除此限制；前面代码中的以下代码是正确的：

```
temp.pts = passed.pts
```

程序 Type_bound_demo 包含多个源分配（sourced allocation）的示例（"Cmnt-6、"Cmnt-7）（另参见附录 A.2 中程序 Unlimited.demo 的 "Cmnt-3）。例如，最后两组输出显示了多态可分配变量的源分配。此组输出如下：

```
Callee: Module pt2d.mod: Print_pt: x: 1.00 y: 2.00
Callee: Module pt3d.mod: Print_pt
Callee: Module pt2d.mod: Print_pt: x: 11.0 y: 12.0
Callee: Module pt3d.mod: Print_pt: z: 13.0
```

#### 154. 利用继承和多态虚拟参数编写通用代码。

派生类型的类型绑定过程的传递对象虚拟参数必须使用关键字 class 声明为多态，且其声明类型必须为其绑定的类型。这允许对该例程进行多态调用。也就是说，当派生类型被扩展时，扩展派生类型的用户可以使用父类型中定义的过程。这样一来，该过程就变成了通用过程（参见第 10 章和规则 142）。

例如，在模块 Pt3d_mod 中，没有与模块 Pt2d_mod 中的 Get_xy_coordinate_pair 对应的类型绑定过程。主程序中对该函数有一个调用，其通用绑定为 Get，传递一个类型为 Pt3d_t 的变量（参见 "Cmnt-8）。

```
point_pair = pt_3d%Get ()
```

此特定测试的程序输出（显示调用了模块 Pt2d_mod 中的 Get_xy_coord_pair）如下：

```
Callee: Module pt2d.mod: Get_xy_coord_pair
Result: point_pair (pt_2d) x/y: 11.000000 12.000000
```

#### 155. 使用 select type 构造将多态数据对象动态调度到适当的类型绑定过程。

当确实需要覆盖类型绑定过程时，通常需要使用 Fortran 2003 的 select type 构造来正确调度调用。模块 Pt2d.mod 和 Pt3d.mod 中的类型绑定 Get_coord 演示了这一点。它们的任务是返回第二个虚拟参数 mold 中分量 coord 的值所指示的 x、y 或 z 分量的值。

在模块 Pt3d_mod 中，Get_coord 的代码包含一个 select type 构造（*Cmnt-2）。该构造基于数据对象的类型或类分支到相应的代码（参见规则 156）。主程序的第一部分包含对该例程的多次调用。相关程序输出如下：

```
Callee: Module pt2d_mod: Get_coord
Result: coordinate_value 2.000000
Callee: Module pt2d_mod: Get_coord
Result: coordinate_value 0.000000
Callee: Module pt2d_mod: Get_coord
Result: coordinate_value 12.000000
Callee: Module pt3d_mod: Get_coord
Result: coordinate_value 13.000000
Callee: Module pt2d_mod: Get_coord
Result: coordinate_value 12.000000
```

#### 156. 使用无限多态变量创建包含异构数据类型的数据结构。

除了声明类型的多态变量外，还可以使用 class (*) 表示法将实体声明为无限多态（参见附录 A.2 中程序 Unlimited-demo 的模块 Base_node.mod 中的 "Cmnt- 2）。此类变量可以动态关联到任何内置或用户定义的派生类型。

许多应用程序定义了所谓的“容器过程”，即将对象聚合到堆栈和链表等数据结构中的过程。将容器过程编写为针对应用程序范围内的基类型进行操作通常很有用。能够与每种类型关联使得无限多态变量非常适合创建保存异构数据集合的容器数据结构。由于应用程序中的所有派生类型都可以是基类型的扩展，因此只需编写一组容器例程来处理所有对象。附录 A.2 包含演示此类结构的完整程序。

## 12. 并行处理

在科学和工程计算领域，应用程序通常必须充分利用系统所能提供的所有处理能力。随着多核低成本计算机的出现，编写采用并行处理的程序已变得普遍。

现代计算机在数字域运行，但用户希望模拟或控制通常是连续的或模拟的物理过程。两个域之间的转换必然不精确。数字过程越能紧密模拟现实世界过程，结果就越好。

数值模型必须足够精细以准确模拟过程，但又不能过于精细，否则 CPU 利用率和主内存空间等资源需求将超出限制。通常必须在结果精度和在合理时间内（如果可能的话）产生结果的能力之间做出实际选择。

面对加速计算的需求时，自然会考虑将并行处理作为解决方案。Fortran 诞生之初是基于标量处理器模型设计的。也就是说，只存在单个控制线程，代码以串行方式执行。然而，随着计算机的发展，许多可以并行执行的特性已被添加到语言中。这些并行功能是内置的。它们的使用取决于可用的硬件和编译器。对程序员来说，无论硬件和软件环境如何，使用这些功能都是语言的一部分。此外，Fortran 常被用作基于语言扩展或库方法的并行计算的基础。

本章由三个部分组成。第一部分侧重于在将程序转换为并行运行之前应考虑的目标应用程序以及硬件和软件环境的特性。第二部分接着讨论程序，并在其三个小节“数据并行性”中，介绍可以并行执行的语言内置特性，以及用于与 Fortran 一起创建并行执行应用程序的两种广泛使用的技术：OpenMP 应用程序编程接口（API）和消息传递接口（MPI）库。最后一部分介绍了专为并行处理设计的 Fortran 2008 的两个新特性：do concurrent 构造和 coarrays。

### 12.1 初步考虑

### 157. 在重写程序以进行并行处理之前，先调优程序使其作为在单处理器上运行的单线程程序正确运行，并尽可能快速高效地运行。

在着手探讨如何并行化应用程序之前，应完成两个基本步骤：第一步是彻底验证程序在未优化时是否运行正确并产生正确结果。第二步是将其调优为在单处理器上运行的单线程程序，使其尽可能快速运行。这样，你就建立了一个基准，一个参考点，用于衡量后续通过将代码转换为并行运行所实现的改进。而且，由于调优的初步步骤之一是定位最耗时的代码，调优有助于确定在转换时应将注意力集中在何处。调优包括（但不限于）算法设计和使用编译器进行代码优化（参见参考文献 [22]、[53] 和 [61]）。通常，调优还包括为计算选择最合适的公开可用库。

分析代码性能的常用工具是性能分析器（profiler）。这是一个提供应用程序在每个代码部分花费时间的指示的程序。许多编译器厂商提供某种形式的性能分析器，在 Unix 和 Linux 上，常见的性能分析器是 prof 和 gprof 程序（参见参考文献 [76]）。商业编译器厂商通常提供扩展 gprof 功能的性能分析器，并还提供用于优化代码的其他工具。以下是一个示例 shell 脚本：

```
$ gfortran -pg my-program.f90
$ a.out
$ gprof
```

### 158. 估计使用并行编程方法可以实现的性能改进。

首先要问的问题之一是“我能从并行处理中期望多少性能改进？”估计预期的改进可能会得出结论，认为不值得付出努力，并且使用内置 Fortran 数据并行功能和编译器优化所能获得的速度改进就足够了。）为了模拟应用程序的预期加速比，Gene Amdahl 博士发表了他著名的方程，即 Amdahl 定律（参见参考文献 [6]）：

speedup = 1 / ((1 - P) + P / Np)

其中：
P = 可以并行运行的计算所占比例
Np = 并行处理单元数量
(1 - P) 项表示计算的标量部分，P/Np 项表示并行部分。





例如，如果 50%（P = 0.5）的计算可并行化，那么在无限数量的处理器上，最大可能的加速比是串行速度的两倍。在拥有，比如说，十六个处理器（Np = 16）的机器上，预期的加速比将是：
= 1/((1 – 0.5) + 0.5/16)
= 1/(0.5 + 0.031)
= 1.89

同样，如果计算中花费时间的 95% 可以并行完成，那么最大加速比是串行速度的二十倍。使用十六个处理器时，估计的加速比变为：
= 1/((1 – 0.95) + 0.95/16)
= 1/(0.05 + 0.059)
= 9.14

显然，随着处理器数量的增加，标量项将变得占主导地位。这表明，要有效利用大量处理器，必须有大比例的计算是可并行化的。

Amdahl 定律（Amdahl's Law）最初制定时，忽略了并行处理中的一个重要问题，即通信开销。通信开销包含两个主要组成部分：同步开销，即使处理器协同工作所需的开销；以及数据移动，或数据通信开销，即当一个并行任务需要访问与另一个任务相关联的数据时所产生的开销。

根据所使用的并行处理模型和实际硬件，通信开销可能会导致基于 Amdahl 定律计算的预期加速比出现下降。在评估计算时，了解通信如何随问题规模和并行任务数量进行扩展非常重要。对于所谓的 '极易并行'（embarrassingly parallel）问题，通信可能仅限于分发少量初始输入数据，因此通信开销可能会随处理器数量的增加而扩展。在这种情况下，通信可能不是问题。

另一个示例可能是数据对象分布在处理线程中的情况，例如天气模型沿纬度和经度边界划分进程。邻居之间的边界信息必须进行通信。因此，随着问题规模的增加，将需要相对更多的通信。

最后，在某些情况下，已知并行计算会表现出“超线性”（super-linear）加速比。这些情况是指涉及分布式对象的计算在更多数量的处理器上运行速度快于预期，其快速程度不能仅由处理器数量的增加来解释。通常，原因是随着处理器数量的增加且问题规模保持不变，分布式对象的各个部分开始更好地适应各级内存缓存层次结构（参见规则 97 和参考文献 [51]）。

#### 159. 确定应用程序将运行的硬件配置。

并行架构的常见分类（参见参考文献 [51]）将其分为四类，其中三类适用于我们的讨论：

#### 单指令流、单数据流（SISD）

这就是所谓的经典冯·诺依曼模型，即程序由单一指令流处理单一数据流。

#### 单指令流、多数据流（SIMD）

在 SIMD 计算中，运行一个单一程序，并行指令被“扇出”到各个并行计算单元。该架构在多个数据上执行单一指令。通常是编译器对代码进行并行化。Fortran 的许多数据并行功能都是 SIMD（参见第 12.2.1 节）。

#### 多指令流、多数据流（MIMD）

在 MIMD 计算中，可能存在单个程序内执行的多个控制线程，或并发执行的多个程序。大多数现代并行架构都属于此类。每个处理单元在其自身数据上处理自己的指令流。

在继续之前，我们介绍两个并行计算中使用的术语：第一个是处理环境（Processing Environment，PE）。这是一个硬件术语，指处理器、其内存、通信接口以及可能的 I/O 设备的组合。

第二个术语是线程（thread），这是一个软件术语，用于在单个程序镜像中运行多个处理器的情况，但它们不一定像 SIMD 代码那样同步运行。

最后一类 MIMD 可进一步细分为共享内存和分布式内存架构。还存在结合两者的混合系统。

共享内存机器支持多个处理器共享单个内存系统。单独来看，每个处理器都能以相同的高速度访问内存中的数据。这种编程风格易于理解，因为使用普通的 Fortran 构造来布置数据并访问数据。然而，当多个处理器同时运行时，内存系统必须设计得足够健壮以处理所有处理器请求的总和，否则将出现性能下降。每个处理器的缓存内存可以帮助缓解性能问题，但到了某个点可能会发生严重的性能下降，从而限制程序的可扩展性。

分布式内存机器以模块化方式构建。基本组件是节点。每个节点包含一个本地内存系统，以及一个或少量处理器。节点中的每个处理器都是一个 PE。这些节点随后通过特殊的通信结构或网络互连。通信结构具有一种拓扑，即一种顺序，允许节点之间进行并行通信。拓扑可以从简单的（例如环形，每个节点有两个连接用于左侧和右侧邻居）到网格（有四个连接：上、下、左、右），再到立方体及更复杂的结构。混合系统是分布式内存机器，其中每个节点有多个处理单元，可以是多个处理器、多核处理器或两者兼有。在评估各种并行处理架构时，通信成本可能极其重要。始终有益于选择开销尽可能低的技术和机器，以提供最大的可扩展性。然而，当从中等规模扩展到非常高的处理器数量时，提供共享内存解决方案既困难又昂贵。

### 12.2 并行程序模式

在 Fortran 中用于构建并行计算源代码的三种常见模式是循环并行、fork/join 和多指令流、多数据流（MIMD）（参见参考文献 [51]）。第一种专注于将串行方式一个接一个执行的耗时循环的迭代转换为并行执行的迭代。使用 fork/join 模式时，一个执行单元会生成一组并行执行的执行单元（UE），然后重新汇合并作为单个 UE 继续。当为 MIMD 结构化时，每个并行 UE 处理一组指令，每个指令都有自己的数据集。

#### 数据并行

许多计算机厂商在其 Fortran 编译器中引入了数组语法扩展，用于各种并行处理方案，通常称为数据并行计算（参见参考文献 71）。数组语法通常允许用单个赋值语句替换一个小循环。数组语法足够成功，以至于被纳入 Fortran 90，并且此后一直在扩展。数组语法通常用于共享内存环境，尤其适用于 SIMD 计算机，尽管不需要 SIMD 指令。通过数据放置扩展，它也可以用于分布式内存环境。

在 20 世纪 90 年代中期，开发了高性能 Fortran（HPF）规范。HPF 通过添加数据放置指令、超过 Fortran 90 的额外并行构造以及一组有用的内置过程，扩展了数据并行概念。然而，HPF 的某些方面比预期更难以实现，因此 HPF 没有被广泛采用。尽管如此，一些 HPF 概念被纳入了 Fortran 95。还有其他概念在以数据并行风格编写代码时值得牢记（参见参考文献 [48]）。

#### Fork/Join

许多编译器都支持“基于指令的”语法，用于指定可并行化的代码区域，特别是 do 循环。对应用程序开发人员来说，问题是不同的编译器使用不同的指令来表示类似的概念。作为回应，在 20 世纪 90 年代中期，一个联盟



编译器厂商决定发布一份通用规范。这被称为 OpenMP。它是一种用于并行计算的 fork/join 方法。

OpenMP 已在共享内存机器上广泛实现。但由于它允许线程间共享数据访问，因此在分布式内存环境中的实现是一项挑战（参见参考文献 [62]、[11] 和 [13]）。

**MIMD** 消息传递是一种计算风格，其中多个程序作为一个团队执行以解决问题。当它们需要相互传递数据时，会使用对特殊消息传递子程序的显式调用。它代表了一种 MIMD 并行计算形式。

由于程序之间的所有通信都通过显式调用完成，每个程序只能访问其自己的私有低级内存。这允许程序在共享内存环境中运行，其中数据块可以通过简单的共享内存复制在程序之间移动，也可以在分布式内存环境中运行，其中数据块由特殊通信硬件移动。

当前使用最广泛的消息传递库是名副其实的消息传递接口 MPI。MPI 是一个庞大的库，包含超过 100 个用于传递数据、执行某些需要消息传递的低级计算、同步甚至并行 I/O 的调用（参见参考文献 [58]、[50] 和 [26]）。

在接下来的三个小节中，我们将扩展对这些模式的讨论。

#### 12.2.1 数据并行编程

#### 160. 使用 Fortran 内置数据并行性替换可并行执行的简单循环。

许多处理器，从20世纪60年代的一些最早的并行机到最新的微处理器，都提供 SIMD 功能，即能够同时对多个数组元素执行单条指令。借助此功能，Fortran 执行的串行特性得以保持，但每条指令会导致多个数据项被处理。这种并行处理方案通常称为“数据并行”计算（参见参考文献 [72]）。

在数据并行环境中，通常有用地将数据数组的每个元素视为与其自身的处理元素和私有内存相关联。在此模型中，当一个处理器关联的数据需要用于另一个处理器上的计算时，就会发生数据通信。由于数组元素的放置是为了“拥有”处理器的最优访问，因此这可能以其他处理器的非最优访问为代价。例如，在处理 matmul 内置函数时，每个处理器可能需要读取与其关联的行和列中的数据。如果我们将处理器想象成放置在二维网格中，每个处理器都需要向其左右以及上下的邻居请求数据。

以下各节描述了语言的一部分工具，如果使用了适当的硬件和编译器，这些工具将并行执行。在每个部分中，我们都会提出涉及通信的任何问题。

#### 广播

广播操作是一对多操作，其中单个标量值被赋给整个数组或数组节。标量值被扇出到每个处理器，然后每个处理器初始化其部分的数据数组。虽然广播是一种通信形式，但此类标量的广播通常会非常快。一个平凡的例子是：

```
real , dimension (MAX_ELEMS) :: b
b = 0.0
```

#### 并行赋值

Fortran 提供数组表达式，允许程序员以数据并行方式直接声明并行计算。在以下代码中，定义了三个形状相同的数组 a、b 和 d。数组语法用于指示在加法和赋值中使用并行操作：

```
real , dimension(128 , 128 , 128) :: a , b , d
...
a = b + d
```

这些操作被称为“元素操作”。每个数组元素在方程中与其他关联的数组元素一对一地进行操作，不与其邻居交互。重要的是，也没有隐含哪些元素按什么顺序处理。

使用数组语法通常会导致使用临时数据数组，而与 do 循环代码相比，后者可能使用标量临时变量。编译器通常可以将多个语句合并在一起并消除临时数组的使用，尽管程序员被迫在代码中包含它。但是，语句通常需要分组在一起，以便编译器容易分析其用法。

一种替代方案是使用 Fortran 2008 do concurrent 循环功能。临时变量可以写成标量。然后编译器需要分析的内容更少，以生成最优代码（参见规则 168）。

除了整个数组之外，还可以使用数组节表示法处理数组节。假设对于三个数组 a、b 和 d，要处理一个 20 x 20 x 20 的数组节。以下保持数组元素之间的关系。不发生通信：

```
a (:20 , :20 , :20) = b (:20 , :20 , :20) + d (:20 , :20 , :20)
```

但是，当数据元素从其原始位置移动时，会出现通信问题：

```
a(11:30, 11:30, 11:30) = b(:,20,:,20,:,20) &
+ d(6:25,6:25,:,20)
```

数组 a、b 和 d 可能都已对齐，使得每个数组的第一个元素都与同一处理器相关联。随着数组表达式中不同变量之间关系的变化，在某个时刻，数据可能未以最优方式放置，以便需要访问它的处理器能够最快地访问。

#### forall 语句和构造

forall 语句和构造按元素逐个指定，在赋值语句或以标量形式编写的一组赋值语句中，哪些元素将被并行处理。

forall 的一个示例是稀疏矩阵的处理。此示例假设 indices 数组中的每个元素都是唯一的，并且表达式可以按任何顺序求值。

```
forall (i=1:size (indices))
    a(indices (i)) = a(indices (i)) + b(i)
end forall
```

类似这样的代码通常用于构建直方图。对于直方图，indices 数组可能会有许多重复值，这会使并行处理变得困难。对于这种情况，应该使用标量 do 循环。这是一种情况，程序员必须了解其数据用法，以确定赋值语句应以何种方式编写。以下是使用 forall 将字符串解包为单个字符的示例：

```
character(len=), allocatable :: string
character(len=1), allocatable :: char_array(:)
...
allocate (char_array(len (string)), stat = alloc_stat)
forall (i=1:size (indices) &
    char_array(i) = string(i:i)
```

不幸的是，forall 构造在实践中已被证明对编译器来说难以优化。因此，如果分析显示特定的 forall 语句是“热点”，那么使用带有 OpenMP 指令或 Fortran 2008 do concurrent 构造的显式循环可能更好。（参见第 12.3 节和第 12.2.2 节）。

#### 内置元素函数

除了常见的算术和逻辑运算符之外，许多内置函数被归类为“元素函数”。这些函数接受任何秩和形状的参数，并返回相同秩和形状的数组结果，同样是一对一且不隐含顺序。这些函数包括常见的数学内置函数，如 sin、sqrt 和 mod。

```
b = cos (sqrt (a))
```

#### 转换性内置过程

转换性内置函数要么以非元素方式处理其输入数组，要么创建形状可能与输入数组不同的结果。我们之前讨论过为什么按列访问数组元素比按行访问更快（参见规则 97）。编译器通常负责以最优方式安排数据移动。

cshift 和 eoshift 内置函数以循环或“末端截断”方式通过邻居移动数据。在过去的分布式内存 SIMD 机器上，这些内置函数直接映射到节点之间的通信指令，以将数组元素放置到更优的位置。以下示例将二维数组节移动到矩阵的原点。它使用 eoshift 以便可以清楚地看到数据移动：

#### 清单 12.1: 程序 Shift.demo

```
program Shift.demo
implicit none

integer :: a(4, 4) = reshape ( source = [ &
11, 12, 13, 14, &
21, 22, 23, 24, &
31, 32, 33, 34, &
41, 42, 43, 44 &
], shape = shape ( a), order = [2, 1])

call Print_matrix (a, 'initial configuration')

a = eoshift (array=a, shift=2, dim=1)
call Print_matrix (a, 'after dimension 1 shift ')

a = eoshift (array = a, shift = 2, dim=2)
call Print_matrix (a, 'after dimension 2 shift ')

contains
subroutine Print_matrix (matrix, text)
integer, intent(in) :: matrix(:,:)
character(*), intent(in) :: text

integer :: i
logical :: first_time = .true.

if (.not. first_time) &
print *
first_time = .false.
```





print *, text
do i = 1, size (a, dim=1)
   print *, a(i,:)
end do
end subroutine Print_matrix
end program Shift_demo

运行此程序时，输出如下：

```
initial configuration
11 12 13 14
21 22 23 24
31 32 33 34
41 42 43 44
after dimension 1 shift
31 32 33 34
41 42 43 44
0 0 0 0
0 0 0 0
after dimension 2 shift
33 34 0 0
43 44 0 0
0 0 0 0
0 0 0 0
```

**转置** 内置过程将二维矩阵沿其对角线翻转。由于转置必须以列优先和行优先两种模式处理数组元素，因此它可以代表计算机内存和通信系统的极端情况。“双分带宽”一词涉及机器一半与另一半交换数据的能力。双分带宽通常是衡量机器扩展能力的关键指标。

**重塑** 内置函数用于将数组元素从一个维度重新排列到另一个维度。我们之前看到，**重塑** 用于在初始化表达式中将一维数组转换为二维数组。一维数组按行优先排列，以便于阅读，使其看起来像教科书中的矩阵表示。**重塑** 内置函数用于从中正确创建二维矩阵（参见规则 93）。

**点积** 和 **矩阵乘法** 内置函数是变换，因为对于输入矩阵中的每个点，都同时使用了行优先和列优先访问。

#### 用户定义的元素函数

用户定义的元素过程也适用于数据并行模型（参见规则 128）。此类过程的编写方式仿佛它们接受标量参数并返回标量结果。然后，编译器可以在任何秩和形状的数组表达式中使用它们。例如，这里是一个返回圆锥体体积的简单元素函数，随后是对它的调用：

```
elemental function Compute_cone_volume (radius, height) &
    result (volume)
    real, intent(in) :: radius, height
    real :: volume
    volume = 1.0/3.0 * PI * radius**2 * height
end function Compute_cone_volume
```

```
real, dimension(NO_OF_CONES) :: volumes, radii, heights
...
volumes = Compute_cone_volume (radii, heights)
```

#### 条件操作

merge 内置函数非常适合实现“无分支”条件代码。前两个参数是可供选择的两个表达式。第三个参数是一个逻辑表达式，用于指示使用哪个选项。由于 merge 是元素过程，选择过程是逐元素执行的。输入参数必须具有相同的形状，结果也将与输入具有相同的形状。merge 内置函数中的所有三个参数在选择过程之前都会被求值；以这种方式执行时，生成的无分支代码可以被大多数编译器高度优化。

```
a = merge (b, d, b > PI)
```

where 语句和构造也提供了一种有条件地处理数组数据的方法。先对条件表达式求值。对于为真的元素，对其余数组表达式求值。在语句形式中，执行单个赋值。在构造形式中，可以有多个块，如下面两个示例所示：

```
where (abs (b) > 0.0) d = a / b
```

```
where (0.0 <= b .and. b <= PI)
    a = b
else where (PI < b .and. b <= 2*PI)
    a = -(2*PI - b)
else where
    a = d
end where
```

这些条件操作通常通过处理所有计算（无论是否需要），然后分配所需结果并丢弃其余部分来实现。对于高并行度和相对较小的表达式，这种编程风格可以非常快。

然而，当存在需要花费一些时间来计算的复杂表达式时，计算结果然后丢弃它们似乎很浪费。因此，一种替代方法是将所需的输入数据元素压缩到更短的数组中，使用此数据子集运行表达式，然后将数据恢复到其原始形状。pack 和 unpack 内置函数用于此任务。

```
real :: raw_data(:)
logical :: non_zeros(size(raw_data))
real, allocatable :: short_data(:)
integer :: alloc_stat
...
non_zeros = abs(raw_data) > 0.0
allocate(real :: short_data(count(non_zeros)), &
stat=alloc_stat)
short_data = pack(array=raw_data, mask=non_zeros)
...
raw_data = unpack(vector=short_data, mask=non_zeros, &
field=raw_data)
```

元素方法用于条件操作，当真值与假值的比率较高且条件表达式相当简单时效果最好。当数据变得稀疏，或条件表达式复杂时，压缩技术通常是最佳选择。

#### 归约操作

归约操作是一种多对一操作。最常见的是求和，由 sum 和 count 内置函数表示。其他结合操作，由 product、minval、maxval、all 和 any 内置函数表示，也执行归约操作。

```
real, allocatable :: a(:)
real :: total
logical, allocatable :: valid_cases(:)
integer :: n_valid
...
total = sum ( a )
n_valid = count ( valid_cases )
```

与广播一样，归约是一种通信操作。但是，存在用于并行执行归约操作的快速算法。其中一种是并行执行 Np 个部分归约，然后在 log(Np) 步骤中合并部分归约以获得单个结果。

特别是对于浮点求和，并行结果在数值上可能与等效标量 do 循环代码获得的结果略有不同。这是由于中间计算的舍入不同，而这种差异是由计算顺序不同造成的。通常可以忽略这种差异，因为由于浮点算术的性质，在没有了解正在归约的数据及其在数组中的顺序的情况下，很难说哪个结果“更正确”。

### 12.2.2 OpenMP

#### 161. 使用 OpenMP API 创建并行执行的代码段。

OpenMP 应用程序编程接口（API）是一组指令和过程，允许程序员将代码段定位为并行执行。当遇到由 OpenMP 编译器指令定义的并行代码段时，在并行区域期间会创建一个并行线程团队。因此，它是 fork/join 模型的一个示例；单个线程在执行的一部分中分叉为一个并行线程团队。每个线程可以在不同的处理元素上执行。完成后，线程重新连接以再次形成单个执行线程。每个线程可以访问共享数据（对所有 OpenMP 线程可见）和私有数据（为每个线程复制）。OpenMP 定位特定代码段的能力与消息传递模型不同，后者通常在编写或重写任何代码之前需要进行大量规划。当使用自由源代码形式时，指令使用哨兵“!$omp”作为前缀。当你编译包含此类指令的代码时，编译器通常会因为前导感叹号而将这些指令读取为注释语句。要激活指令，需要设置或指定编译器标志，编译器将处理指令并生成用于并行执行的程序。要指示代码的并行区域，使用 parallel 指令：

```
! ... serial region of code
!$omp parallel
   ! ... parallel region of code
!$omp end parallel
! ... serial region of code
```

并行区域上的子句指示区域内的变量是共享的（即，所有线程共享每个变量的单个副本）还是私有的（即，变量被复制，以便每个线程都有自己的副本）。作为特殊情况，还可以指示用作归约操作一部分的变量。

可以在并行区域内使用 do“工作共享”指令并行处理循环。然后将循环的迭代划分给并行线程：



!$omp parallel
... code runs Np times - once per thread
!$omp do
do i=1, N
... code runs N times.
end do
!$omp end do
... code runs Np times - once per thread.
!$omp end parallel

由于并行处理循环是如此常见的情况，OpenMP 允许将 **并行** 指令与工作共享 **do** 子句组合使用，以便于使用：

```
!$omp parallel do
do i=1, N
...
end do
!$omp end parallel do
```

由于数据通常在分叉线程之间共享，OpenMP 最适合于共享内存系统。通信成本可能变得重要。在共享内存系统中，通常与给定处理器相关联的数据很可能位于该处理器的缓存内存中。当不同的处理器需要访问它时，如 **并行** 指令中的 **共享** 子句所示，可能需要额外的内存操作来呈现一致的视图。这种情况的一个严重案例是，当多个处理器试图更新同一缓存行中的值时。为了避免多个线程同时更新内存中同一位置的情况，使用了 **临界** 部分。同一时间只允许一个线程处于临界部分中。

以下是使用 OpenMP 并行处理的循环的简短示例。这被称为归约操作。将执行一组计算，并将每个计算的结果相加以形成最终答案。

归约变量是共享数据的一种特殊情况。将这些用于结合运算，主要是求和，其中每个线程都需要维护归约变量的私有副本，并在并行区结束时，将各个结果合并以创建单个共享结果。

该示例取自照明光学领域。一组光线被追踪通过透镜，并在表面计算能量或辐照度。透镜数据——透镜元素的数量、形状、间距、光学玻璃等——包含在派生类型 lens_t 中。光线的数据——其坐标和方向余弦——包含在第二个派生类型 ray_t 中。这里没有显示这两者。

```
type(lens_t) :: lens
type(ray_t), allocatable :: rays(:, :)
real(WORKING_PREC) :: irradiance, total_irradiance
integer :: i_row, j_col

! ... code to allocate rays.

!$omp parallel do default(none) &
!$omp shared(rays) &
!$omp private(i_row, j_col, irradiance) &
!$omp reduction(+:total_irradiance)

total_irradiance = 0.0_WORKING_PREC
row_loop: do j_col = 1, size(rays, dim=2)
col_loop: do i_row = 1, size(rays, dim=1)
call Trace_ray(lens = rays(i_row, j_col), &
irradiance)
total_irradiance = total_irradiance + irradiance
end do col_loop
end do row_loop

!$omp end parallel do
```

子程序 Trace_ray 的接口如下：

```
pure subroutine Trace_ray(lens, ray, irradiance)
type(lens_t), intent(in) :: lens
type(ray_t), intent(in) :: ray
real(WORKING_PREC), intent(out) :: irradiance
end subroutine Trace_ray
```

parallel do 指令表示一段可以由线程团并行执行的代码的开始；end parallel do 指令终止它。在 parallel do 指令中，子句 default(none) 表示用户必须明确说明并行区内变量的可见性。默认情况下，该部分中的所有变量都可以由线程共享，但这不推荐（参见规则 162）。shared(rays) 子句表示线程之间共享的数据；也就是说，数据只有一个副本。子句 private(i_row, j_col, irradiance) 表示未共享的数据；每个线程都有一个私有副本。而 reduction(+:total_irradiance) 子句表示这是一个求和，变量 total_irradiance 将存储总和。

当设置适当的 OpenMP 编译标志时，编译器可以生成代码，将其编译为在多个处理单元上并行执行。请注意，子程序 Trace_ray 是 pure 过程，表明其执行期间不会发生副作用。这一特性对于创建能够正确执行的并行程序至关重要。

#### 162. 对所有并行区使用 default (none)

默认情况下，并行区内的大多数变量都设置为共享。然而，访问尤其是更新共享数据可能会限制代码的可扩展性。最坏的情况下，线程之间对共享变量的意外交互甚至可能导致错误结果。为确保所有变量都已正确划分为共享和私有，请使用 default(none) 子句。编译器随后将要求所有变量都明确设置所需的作用域。

#### 163. 尽量减少共享变量的锁定和使用以获得最佳可扩展性

共享数据访问很快，但如果不同线程需要更新内存中的同一位置，则需要一些互锁来维护数据的一致性。OpenMP critical 和 end critical 指令常用于串行化代码块。考虑一个使用临界部分编写的构建直方图的循环：

```
histogram = 0.0
!$omp parallel do default(none) &
!$omp shared(histogram, indices) &
!$omp private(i, temp)
    do i=1, size(indices)
        temp = ...
!$omp critical
    histogram(indices(i)) = histogram(indices(i)) + temp
!$omp end critical
end do
!$omp end parallel do
```

该循环可能无法很好地扩展，因为线程将花费大部分时间等待进入临界部分。稍好一点的做法是使用 OpenMP atomic 指令，它本质上是一个微型临界部分，仅用于单行代码中直方图变量的更新：

```
histogram = 0.0
!$omp parallel do default(none) &
!$omp shared(histogram, indices) &
!$omp private(i, temp)
    do i=1, size(indices)
        temp = ...
!$omp atomic
    histogram(indices(i)) = histogram(indices(i)) + temp
end do
!$omp end parallel do
```

然而，解决此问题的最佳方法是使用私有数组构建私有直方图，每个直方图包含一个部分结果。然后合并最终结果，使用临界部分来维护一致性：

```
histogram = 0.0
!$omp parallel default(none) &
!$omp shared(histogram, indices) &
!$omp private(histo_private, i, temp)

! Build a private histogram in each thread.
histo_private = 0.0
!$omp do
do i=1, size(indices)
    temp = ...
    histo_private(indices(i)) = &
    histo_private(indices(i)) + temp
end do
!$omp end do

!Merge the private histograms into the shared histogram.
!$omp critical
histogram = histogram + histo_private
!$omp end critical
!$omp end parallel
```

通常可以对共享数据上的计算进行安排，以至于根本不需要临界部分或其他同步指令。

此示例是一个 parallel do 循环，它为矩阵的每一列反复调用 FFT 库例程 Cfft1d。FFT 例程需要对子程序 Cfft1di 进行初始化调用，以设置 FFT 大小的系数数组。系数数组的大小必须为 N+FFT_FACTOR_MAX，因此它是可分配的。通过将其设为私有，每个线程都有自己的系数数组副本。矩阵数据是共享的，但由于循环的每次迭代都在不同的列上操作，因此不需要临界部分锁定。

```
subroutine Compute_ffts(matrix, direction)
use fft_mod, only: Cfft1d, Cfft1di

complex, intent(in out) :: matrix(:, :)
integer, intent(in) :: direction

complex, allocatable :: coeff_array(:)
integer :: mat_size, j, alloc_stat

mat_size = size(matrix, dim=1)

!$omp parallel default(none) &
!$omp shared(matrix, direction, mat_size) &
!$omp private(coeff_array, j)
allocate(complex :: &
  coeff_array(mat_size + FFT_FACTOR_MAX), &
  stat=alloc_stat)
call Cfft1di(col_size=mat_size, coeff=coeff_array)
!$omp do
  do j=1, size(matrix, dim=2)
    call Cfft1d(sign=direction, &
      col_size=mat_size, col_array=matrix(:,j), &
      coeff=coeff_array)
  end do
!$omp end do
!$omp end parallel
end subroutine Compute_ffts
```

### 12.2.3 MPI

#### 164. 使用 MPI 创建并行执行的多指令多数据流程序

消息传递接口（MPI）是多指令多数据流（MIMD）计算的一个示例。一个或多个程序的副本由特殊的 MPI 执行程序（通常是 mpixexec 或 mpirun）一起启动。每个 MPI 进程中的所有数据都是私有的，进程之间的控制流可能非常不同。在进程之间传输数据的唯一方法是通过调用特殊的消息传递库例程。MPI 库使用各种数据通信机制实现，包括专用硬件和共享内存。由于这种灵活性，MPI 通常可用于在共享内存和分布式内存环境中并行化应用程序。这种区别对调用方是隐藏的，除非在通信成本方面。

MPI 库包含 100 多个入口点，并提供许多功能和特性。Fortran 绑定的设计旨在与 FORTRAN 77 兼容。这里将仅描述其中一组基本功能，即入门所需的功能。为清晰起见，我们将使用与 MPI C 绑定相同的大小写风格。

在分布式内存系统上，通信成本可能比共享内存系统高得多。这是因为通信中涉及的额外硬件和距离会给传输增加额外的延迟。例如，非缓存共享内存访问可能需要 200 纳秒，而在配备非常高速互连的分布式内存机器上，同样的访问可能需要几个微秒。显然，如果可能，应避免通信。

以下是一个小型“hello, world”程序，其中每个 MPI 进程打印其唯一标识和 MPI 进程的总数。非正式地，我们将把每个 MPI 进程称为处理环境（PE），以表明



它是一个运行在自己的处理器和内存上的程序，可能位于分布式内存系统的不同节点上：

#### 清单 12.2: 程序 MPI_hello

```
program MPI_hello
use mpi, only: MPI_Init, MPI_Finalize
use mpi, only: MPI_Comm_rank, MPI_Comm_size, &
MPI_COMM_WORLD
implicit none

integer :: me, npes, mpi_error

call MPI_Init (ierror=mpi_error)

call MPI_Comm_rank (comm=MPI_COMM_WORLD, rank=me, &
ierror=mpi_error)
call MPI_Comm_size (comm=MPI_COMM_WORLD, size=npes, &
ierror=mpi_error)
print *, 'hello, world - from PE ', me, ', NPES =', npes

call MPI_Finalize (ierror=mpi_error)

end program MPI_hello
```

use mpi 语句中指定的 mpi 模块定义为 MPI-2 标准的一部分。它定义了 MPI 中使用的命名常量和函数返回类型。所有版本的 MPI 也都要求有一个名为 mpi.h 的 FORTRAN 77 兼容包含文件，该文件定义相同的值和类型。MPI-2 还允许 mpi 模块为所有 MPI 例程提供显式接口。应尽可能始终使用此功能，以确保对参数列表进行编译时检查。它还允许使用关键字-值样式的实际参数以提高清晰度（参见规则 60）。此处所示示例使用此类实现。如果您的 MPI 版本不提供显式接口，则必须在程序中放弃使用这些功能及其优势，或编写自己的 MPI 模块（参见规则 165）。

MPI_Init 例程在程序开始时调用一次，MPI_Finalize 在程序结束时调用一次。这两者界定了 MPI 的使用范围。

要识别 MPI 进程的数量并允许每个进程标识自身，使用 MPI_Comm_rank 和 MPI_Comm_size 调用。comm 参数指的是 MPI 中的“通信域”概念。通信域是指 MPI 定义的通信域 MPI_COMM_WORLD 所提供的所有进程，或与进程子集关联的用户定义通信域。这些调用返回与通信域关联的大小（MPI 进程数量）——在此例中为 MPI_COMM_WORLD，以及每个进程在其中的唯一等级。

几乎所有 MPI 库调用都将错误代码作为最后一个参数返回。正常完成时返回错误值 MPI_SUCCESS。为简洁起见，我们的示例中省略了错误处理。

使用四个进程运行时，程序的输出可能类似于以下内容。请注意，等级序号从零开始编号。还请注意，输出是无序的，应被视为非确定性的，并且顺序可能会因运行而异：

```
$ mpirun -np 4 hello
hello, world! - from PE      0 , NPES =      4
hello, world! - from PE      3 , NPES =      4
hello, world! - from PE      1 , NPES =      4
hello, world! - from PE      2 , NPES =      4
```

在 MPI 进程之间通信数据有多种方式。最基本的是调用 MPI 例程 MPI_Send 和 MPI_Recv。这些实现了一种“双向”通信模型，其中发送者显式地将消息发送到特定接收者。接收者随后接受数据。

这两个调用的接口相似：

```
call MPI_Send (buf, count, datatype, & dest, tag, comm, ierror)
```

```
call MPI_Recv (buf, count, datatype, & source, tag, comm, status, ierror)
```

前三个参数 buf、count 和 datatype 构成了在整个 MPI 中使用的参数三元组。参数 buf 是数据缓冲区，参数 count 指定缓冲区中的元素数量，参数 datatype 指定元素的数据类型。数据类型是命名常量，定义在 mpi 模块和 mpi.h 包含文件中。

dest 和 source 参数指定 MPI_Send 将消息发送到的 PE，同样，MPI_Recv 将从中接收消息的 PE。tag 参数允许发送者唯一标识消息，因此如果发送了多条消息，接收者可以选择它想要的消息。

MPI_Recv 中的 status 参数是一个大小为 MPI_STATUS_SIZE 的小整数数组，包含消息来自哪个发送者和标签的信息。这与 MPI_Recv 支持的“通配符”接收功能一起使用。

最后，指定所需的通信域，在此例中为 MPI_COMM_WORLD，以及始终存在的错误返回参数。

MPI_Send 和 MPI_Recv 调用被称为“阻塞”操作。这些调用在数据安全地从缓冲区复制出去或复制进去之前，不会返回给调用者。特别是接收调用，如果发送者在发送数据时延迟，可能会等待很长时间。

另一种基本的同步工具称为“屏障”，由 MPI_Barrier 调用表示。屏障只是一个点，每个 PE 都会在此等待，直到所有进程到达。一旦到达，屏障打开，PE 继续运行。其接口为：

```
call MPI_Barrier (comm, ierror)
```

这是一个演示简单通信和同步的示例。每个 PE 将一个表示某些用户定义计算的随机数发送给其下一个更高等级的邻居。同样，每个 PE 从其下一个更低等级的邻居接收随机数。通信中存在环绕，即最高等级的 PE 将其随机数发送给等级 0，同样，等级 0 从最高等级的 PE 接收它。然后使用一个带有屏障的循环，使每个 PE 能够按顺序打印其随机数。（为简洁起见，程序不进行错误检查。）

#### 清单 12.3: 程序 Comm_random

```
program Comm_random
use iso_fortran_env, only : OUTPUT_UNIT
use mpi, only: MPI_Init, MPI_Finalize, MPI_Barrier
use mpi, only: MPI_Comm_rank, MPI_Comm_size
use mpi, only: MPI_Send, MPI_Recv
use mpi, only: MPI_COMM_WORLD, MPI_REAL
implicit none

! buf argument requires arrays.
real, allocatable :: random_mine(1), random_neighbor(1)
integer, allocatable :: seed_values(:)
integer :: alloc_stat, me, npes, neighbor, mpi_error, &
i, seed_size, stat(MPI_STATUS_SIZE)

call MPI_Init (ierror=mpi_error)
call MPI_Comm_rank (comm=MPI_COMM_WORLD, rank=me, &
ierror=mpi_error)
call MPI_Comm_size (comm=MPI_COMM_WORLD, size=npes, &
ierror=mpi_error)

! Seed different random numbers on each PE.
call random_seed (size=seed_size)
allocate (integer :: seed_values(seed_size), &
stat=alloc_stat)
seed_values = me
call random_seed (put=random_values)

! Send my random number to my next higher neighbor.
call random_number (random_mine)
random_mine = random_mine * (me+1)

neighbor = mod (me+1, npes)
call MPI_Send (buf=random_mine, count=1, &
datatype=MPI_REAL, dest=neighbor, tag=1, &
comm=MPI_COMM_WORLD, ierror=mpi_error)

! Receive from my lower neighbor.
if (me /= 0) then
neighbor = me - 1
else
neighbor = npes - 1
end if

call MPI_Recv (buf=random_neighbor, count=1, &
datatype=MPI_REAL, source=neighbor, tag=1, &
comm=MPI_COMM_WORLD, status=stat, ierror=mpi_error)

! Print results.
call MPI_Barrier (comm=MPI_COMM_WORLD, &
ierror=mpi_error)

do i=0, npes-1
if (i == me) then
write (OUTPUT_UNIT, *) 'PE', me, &
, 'original no.:', random_mine, &
'neighbors no.:', random_neighbor
flush (OUTPUT_UNIT)
end if
call MPI_Barrier (comm=MPI_COMM_WORLD, &
ierror=mpi_error)
end do

call MPI_Finalize (ierror=mpi_error)
end program Comm_random
```

这是在四个 PE 上运行此程序时生成的示例输出。请注意，不同编译器具有不同的随机数算法，因此您获得的值会有所不同。重要的是，正确的值已传输到邻居 PE 并按正确顺序打印：

```
$ mpirun -np 4
PE 0 : original no. : 0.717690945, neighbors no. : 2.87076378
PE 1 : original no. : 1.43538189, neighbors no. : 0.717690945
PE 2 : original no. : 2.15307283, neighbors no. : 1.43538189
PE 3 : original no. : 2.87076378, neighbors no. : 2.15307283
```

MPI 像大多数并行模型一样，支持多对一归约和一对多广播。这些是“集体”通信的示例：

```
call MPI_Reduce (sendbuf, recvbuf, count, datatype, &
& op, root, comm, ierror)
call MPI_Bcast (buffer, count, datatype, root, comm, &
ierror)
```

像大多数通信数据的 MPI 例程一样，需要 buffer/count/datatype 参数三元组形式。MPI_Reduce 有两个缓冲区，一个是被归约的源缓冲区，一个是接收最终结果的接收缓冲区。op 参数用于指定执行哪个操作。通常，这是求和 MPI_SUM，但其他结合运算符如 MPI_PROD 和 MPI_MAX 也可用。

root 参数指定放置归约结果的处理器的等级。同样，它指定要广播到其他进程的值的位置。最后，指定通信域和错误返回参数。例如，我们可以将以下行附加到示例中以求和每个 PE 的随机数：

```
! Reduce (sum) values to PE 0.
call MPI_Reduce (sendbuf=random_mine, &
recvbuf=random_sum, count=1, datatype=MPI_REAL, &
op=MPI_SUM, root=0, comm=MPI_COMM_WORLD, &
ierror=mpi_error)
```

```
! Broadcast the sum back out to everyone.
call MPI_Bcast (buffer=random_sum, count=1, &
datatype=MPI_REAL, root=0, comm=MPI_COMM_WORLD, &
ierror=mpi_error)
print *, ' sum = ', random_sum
```

#### 165. 编写 MPI 通信域模块以根据应用程序定制其使用。

编写一个将应用程序与“裸 MPI”隔离开来的模块非常有用，原因有几点。MPI 是以 FORTRAN 77 为目标开发的。它对较新版本的 Fortran 了解不多。特别是，参数列表往往很长、令人困惑且容易出错。常见情况并不简单；无法指定可选参数。并且传递对象非常



由于MPI不了解派生类型，因此显得笨拙。需要一组复杂的库调用来定义聚合对象并将其用于通信。

当MPI-2模块可用，并且包含应用程序所需的所有接口块时，它可以通过使用关键字-值参数风格来帮助增强代码的可读性和清晰度。一如既往，当显式接口可用时，编译器可以更好地检查参数。然而，对于许多MPI例程，在标准Fortran中编写接口块很困难，因为缓冲区参数可以是任何数据类型，实际类型在单独的datatype参数中指定。（MPI将这些参数称为“选择缓冲区”。）编写模块的一种方法可能是定义通用过程名称，并使用预处理器为应用程序所需的每个“选择”参数的每种类型/种类/秩复制特定的模块过程（参见第10.2节）。

出于这些原因，通常最好编写一个通信模块来隔离对MPI库的实际调用，并为应用程序的其余部分提供更友好、更不易出错的通信接口。只需定义应用程序实际使用的特定例程，尽管这是一个高度可重用的模块，会随时间不断添加内容。

让我们定义一个包含默认通信子的派生类型，并为其定义一些类型绑定过程：

#### 清单12.4：模块Comm_mod

```fortran
module Comm_mod
  use mpi
  implicit none
  private
  type, public :: comm.t
    integer :: comm_w = MPI_COMM_WORLD
    contains
    procedure :: Barrier => Comm_barrier
    procedure, nopass :: Init => Comm_init, &
      Final_comm => Comm_final
    procedure :: Send => Comm_send, Recv => Comm_recv
  end type comm.t
  logical, private, save :: comm_initialized = .false.
  contains
  subroutine Comm_barrier (this)
    class(comm.t), intent(in) :: this
    integer :: mpi_error

    call MPI_Barrier (comm=this%comm_w, ierror=mpi_error)
  end subroutine Comm_barrier

  subroutine Comm_init (me, npes)
    integer, intent(out) :: me
    integer, intent(out) :: npes

    integer :: mpi_error

    if (.not. comm_initialized) then
      call MPI_Init (ierror=mpi_error)
      comm_initialized = .true.
    end if

    call MPI_Comm_rank (comm=MPI_COMM_WORLD, &
        rank=me, ierror=mpi_error)
    call MPI_Comm_size (comm=MPI_COMM_WORLD, &
        size=npes, ierror=mpi_error)
  end subroutine Comm_init

  subroutine Comm_recv (this, buff, i_source, i_tag)
    class(comm.t), intent(in) :: this
    real, intent(out) :: buff(:)
    integer, intent(in) :: i_source
    integer, intent(in) :: i_tag

    integer :: mpi_status(MPI_STATUS_SIZE)
    integer :: mpi_error

    call MPI_Recv (buf=buff, count=size (buff), &
        datatype=MPI_REAL, source=i_source, tag=i_tag, &
        comm=this%comm_w, status=mpi_status, &
        ierror=mpi_error)
  end subroutine Comm_recv

  subroutine Comm_send (this, buff, i_dest, i_tag)
    class(comm.t), intent(in) :: this
    real, intent(in) :: buff(:)
    integer, intent(in) :: i_dest
    integer, intent(in) :: i_tag

    integer :: mpi_error

    call MPI_Send (buf=buff, count=size (buff), &
        datatype=MPI_REAL, dest=i_dest, tag=i_tag, &
        comm=this%comm_w, ierror=mpi_error)
  end subroutine Comm_send

end module Comm_mod
```

使用此模块，随机数示例程序中的通信调用简化为：

```fortran
program Comm_random
use Comm_mod, only: comm.t
implicit none
...
type(comm.t) :: my_comm
...
call my_comm%init (me=me, npes=npes)
...
call my_comm%send ( buff=random_mine, i_dest=neighbor)
call my_comm%recv ( buff=random_neighbor, &
i_source=neighbor)
...
call my_comm%barrier ()
...
call my_comm%final_comm ()
```

通信子的详细信息以及任何需要维护的其他内容都可以封装在comm.t对象中。要传递的消息的大小和类型也由编译器自动确定。例如，如果应用程序还需要发送和接收调用的二维整数版本，则可以在模块中轻松创建它们的版本并使名称通用。或者，如果需要使用MPI_COMM_WORLD以外的通信子，则只需存储备用通信子即可。

#### 166. 尽量减少通信和屏障的使用。

将数据从一个MPI进程传输到另一个进程所需的时间在很大程度上取决于底层硬件。与OpenMP等共享内存模型相比，速度可能慢10倍、100倍或更多。即使在共享内存系统上运行，库调用本身也有开销。

传递消息的成本分为两个组成部分：启动传输的初始延迟，以及传输启动后的通信速率。例如，如果启动通信的延迟为五微秒，启动后移动每个额外数据项的成本为100纳秒，那么显然，一次性移动多个数据项比为每个数据项启动新传输要高效得多。

同样的考虑也适用于同步。通常，所需的唯一同步是利用接收调用的阻塞特性。屏障对于调试很有用。正如我们在确定性I/O循环中所见，屏障对于在进程之间获得正确的顺序很有用。但除此之外，为了获得最佳性能，应尽可能少地使用屏障。

#### 167. 避免条件性使用同步。

MPI库不知道代码中从哪个位置发出了屏障调用。当MPI进程开始遇到屏障时，它们会乖乖等待，直到所有进程都遇到屏障。如果程序的控制流在进程之间不同，代码很容易“死锁”，永远等待所有进程为通信子调用屏障，而这种情况可能永远不会发生。

```fortran
if (.some_condition.) then
...
call MPI_Barrier (comm=MPI_COMM_WORLD, &
ierror=mpi_error)
...
end if
```

仔细将屏障放在条件结构之外，有助于确保所有进程最终都会遇到相同的屏障。同样的准则也适用于循环，尽管我们的确定性I/O循环展示了一个案例，其中循环内的屏障对于使代码按预期工作至关重要。

### 12.3 Fortran 2008并行处理

#### 168. 使用do concurrent语句编写并行执行的循环。

do concurrent语句是一种明确的方式，用于指示特定的do循环的迭代可以并行执行。从这个意义上说，它是OpenMP parallel do指令的简化版本，用于指示相同的任务。它最适用于共享内存系统，在增强现有do循环时，当数组语法会导致创建临时数组时，或者作为forall构造的替代方案。

以下是do concurrent构造的示例。该代码执行相同的任务，即通过透镜追踪一组光线以计算表面上的辐照度，这在规则161中有所描述。

```fortran
type (lens.t) :: lens
type (ray.t), allocatable :: rays(:, :)
real (WORKING_PREC), allocatable :: irradiance(:, :)
real (WORKING_PREC) :: total_irradiance
integer :: i_row, j_col
! code to allocate rays and irradiance to the
! same shape.
total_irradiance = 0.0_WORKING_PREC
col_loop: do concurrent j_col = 1, size (rays, dim = 2)
  row_loop: do i_row = 1, size (rays, dim = 1)
    call Trace.ray (lens, rays(i_row, j_col), &
        irradiance(i_row, j_col))
  end do row_loop
  total_irradiance = total_irradiance + &
      sum (irradiance(:, j_col))
end do col_loop
```

其中子程序Trace.ray的接口如下：

```fortran
pure subroutine Trace.ray (lens, ray, irradiance)
    type (lens_t), intent (in) :: lens
    type (ray_t), intent (in) :: ray
    real (WORKING_PREC), intent (out) :: irradiance
end subroutine Trace.ray
```

将此与规则161中的代码进行比较时，您会发现变量irradiance已从标量更改为可分配数组。还要注意，do concurrent循环遍历光线网格的列，并且在每列之后，使用Fortran内置函数sum计算临时总和。

#### 169. 使用共享数组编写并行执行的程序。

共享数组是Fortran 2008引入的新功能。使用它们的程序是SPMD，即单程序多数据，单个程序被复制为多个“映像”。映像可以被视为我们迄今所称的进程环境（PE）。共享数组，如将很快解释，最好被视为MPI的简化和集成替代方案。共享数组模型支持共享内存和分布式内存硬件。

与消息传递程序一样，每个共享数组映像以通常的方式执行本地内存访问。但是，特定数组可以被指定为“共享数组”。这些是可以由任何映像访问的数据数组。共享数组中的数据使用普通的Fortran表达式和赋值语句访问。但是，当特定映像需要引用另一个映像的数据时，会使用特殊表示法来指示所引用的远程进程。

共享数组数据访问是“单边”的，因为它只需访问远程数据，而不需要远程映像及其处理器采取任何操作。这可以显著减少映像同步的开销，并与消息传递中常用的“双边”技术相比，允许代码获得更大的加速，在“双边”技术中，一个线程必须显式发送数据，另一个线程必须显式接收数据。

标准规定了共享数组声明的格式、一组语句和一组函数。在声明中，使用方括号表示共享数组。可以添加关键字codimension。以下是一些示例声明：



real, codimension [*] :: ambient_temperature
real, dimension(GRID_SIZE, GRID_SIZE) :: temper_grid [*]

请注意，方括号中的共数组维度是星号 [*]；这类似于假定大小常规数组的规范。默认下界为 1，而不是像 MPI 中那样为 0。

变量 ambient_temperature 是标量共数组。每个映像中存在一个标量值。数组 temper_grid 是数组共数组。每个映像都有自己的值数组。与 MPI_Barrier 过程最对应的语句是 sync all。两个更有用的内置函数返回映像总数和特定映像的唯一识别号：num_images() 和 this_image()。除了标准本身（参见参考文献 [43]）之外。参考文献 [64] 是了解此新功能的良好起点。

以下程序是第 12.2.3 节中程序 Comm_random 的共数组版本。在这里，它被称为 Coarray_random。

### 12.5 清单：程序 Coarray_random

```
program Coarray_random
use iso_fortran_env, only : OUTPUT_UNIT
implicit none
integer, parameter :: RANDOM_ARRAY_SIZE = 1
integer :: image_number, number_of_images
integer :: neighbor, i, alloc_stat
! coarray entities: each image has it's own set of
! seed_values, which is an array. Use [:] for
! allocatable coarrays.
integer, allocatable, codimension [:] :: seed_values(:)
integer :: seed_size
! use asterisk for non-allocatable coarrays.
real, codimension [*] :: random_mine, random_neighbor
! Verify the number of images running.
number_of_images = num_images()
if (number_of_images <= 2) &
stop "insufficient images"
image_number = this_image()
if (image_number == 1) &
write (OUTPUT_UNIT, "(A, I0)") &
"the number of images is ", number_of_images

! Set up the random number generator on each image.
! Initialize the seed to the image number.
! Wait until all the initial values have been set
! before proceeding.
call random_seed(size=seed_size)

! asterisk must be specified.
allocate(integer :: seed_values(seed_size)[*], &
          stat=alloc_stat)

! color must be specified.
seed_values(:) = image_number
call random_seed(put=seed_values)
call random_number(random_mine)
random_mine = random_mine * image_number
sync all

! Set the higher neighbor to this images random
! number: (2 <- 1; 3 <-2; ... 1 <- 4).
! This accomplishes both the send and receive of the
! MPI program.
neighbor = mod(image_number, number_of_images) + 1
random_neighbor[neighbor] = random_mine

! Print the results in image order after all the
! images have reached this point.
sync all
do i = 1, number_of_images
   if (i == image_number) then
      write(OUTPUT_UNIT, "(A, I0, 2(A, G14.7))") &
           "image: ", image_number, " : original no.: ", &
           random_mine, " , neighbors no.: ", &
           random_neighbor
   flush(OUTPUT_UNIT)
   end if
   sync all
end do
end program Coarray_random
```

使用四个映像的输出如下：

```
the number of images is 4
im1: orig. no.: 0.3920868E-06, neighbors no.: 0.1568347E-05
im2: orig. no.: 0.7841736E-06, neighbors no.: 0.3920868E-06
im3: orig. no.: 0.1176260E-05, neighbors no.: 0.7841736E-06
im4: orig. no.: 0.1568347E-05, neighbors no.: 0.1176260E-05
```

请注意几个特定细节：共数组可以是可分配的，就像数组共数组 seed values 那样。但是，在这种情况下，共维使用延迟形状表示法指定：冒号。在分配此类实体时，必须在括号中指定星号：

```
allocate(integer :: seed_values(seed_size)[*], & stat=alloc_stat)
```

此外，在引用整个数组共数组时，必须在括号中包含冒号，就像程序中所做的那样：

```
seed_values(:) = image_number
```

此表示法的简洁性非常重要。以下显示跨映像通信的单个语句替换了 MPI 程序中的 MPI_send 和 MPI_recv 调用：

```
random_neighbor[neighbor] = random_mine
```

## 13. 数值类型、种类和运算

本章的第一节解释了 Fortran 中“种类”的概念。第二节介绍了在执行数值计算时使用浮点数的几条准则，该表示本质上是不精确的。第三节介绍了现代 Fortran 中现在包含的浮点异常处理的一些方面。最后，在第四节中，我们介绍了一些位操作特性。

### 13.1 KIND 的概念

现代 Fortran 将整数、浮点数和其他数据类型的大小和特征描述为不同的种类，并通过种类类型参数值对其进行参数化。例如，Fortran 处理器几乎肯定会提供一个与四字节实数对应的种类类型参数。对于一个 Fortran 处理器，种类类型参数值可能是 4，对应字节数；但对于第二个处理器，它可能是 1，对应可用的最低精度。处理器还可能提供与单字节、两字节和八字节整数对应的种类类型参数。

标准要求处理器至少提供一种整数类型。同样，必须提供两种实数种类。默认实数种类是两者中精度较低的一种。通常，默认实数对应“单精度”，而额外要求的种类对应“双精度”。因此，处理器可能支持多种大小的整数，每种都有不同的种类类型参数值，实数也是如此。由于每个整数和实数的大小不同，每个都有不同的数值限制：整数的可表示位数，或实数和复数浮点数的可表示精度和范围。

只需要一种字符种类，但标准为国际字符集做了规定。默认逻辑类型参数（唯一要求的参数）对应与默认实数和默认整数长度相同的逻辑，以便与等价性和公用块进行存储关联。许多厂商提供占用内存较少的逻辑种类；对于拥有大型逻辑数组的应用程序，它们在存储方面可能更高效。

##### 170. 根据应用程序的数值要求，并使用 selected_int_kind 和 selected_real_kind 等 Fortran 内置函数，建立一组与所需种类类型参数对应的整数命名常量。将它们全部放在一个模块中，并在程序数据对象的定义中使用这些常量。

每个应用程序都有其特定的浮点数精度和数量级范围要求。它还将对整数值的数量级范围有要求。您应该使用这些要求来指定用于定义程序数据对象的特定实数和整数种类。

从 Fortran 90 开始，该语言为程序员提供了内置函数，这些函数返回与整数所需范围以及实数所需范围和精度对应的种类类型参数值。这些函数返回的值可用于设置整数命名常量的值，而这些常量反过来可用于程序数据对象的声明中。

您应该使用 Fortran 内置函数 selected_real_kind 和 selected_int_kind 为程序定义用作种类类型参数的命名常量。然后将它们放在一个模块中。Fortran 处理器将使用满足所请求值的精度最低、范围最小的种类。

例如，假设所需的浮点精度为 15 位十进制精度，范围在 10⁻³⁰⁸ 到 10³⁰⁸ 之间。这通常是双精度精度。此外，假设有一组整数的要求，其范围在 0 到 64,000 之间，即最高 10⁵ 的值。此外，还有一个要求，即整数值范围可从 −10² 到 10²。该程序还将拥有一个元素少于 100 个的数组。

```
module App_kinds_mod
implicit none

integer, parameter :: WORKING_PREC = &
                         selected_real_kind(15, 307)
integer, parameter :: COLOR_INT  = selected_int_kind(5)
integer, parameter :: PIXEL_INT  = selected_int_kind(9)
integer, parameter :: INT_100    = selected_int_kind(2)
end module App_kinds_mod
```

这里使用这些常量来定义程序数据对象：



```
module Pixel_color_mod
use App_kinds.mod
implicit none

enum, bind (C)
   enumerator :: NO_COLOR = 0, RED, GREEN, BLUE
end enum

integer (kind (BLUE)), parameter :: MAX_COLOR = BLUE
integer (PIXEL_INT), parameter ::
   MAX_PIXEL = 1000000
integer (INT=100), parameter :: MAX_CONFIGS = 10

type pixel_t
   real (WORKING_PREC) :: intensity = 0.0
   integer (COLOR_INT) :: colors(MAX_COLOR) = NO_COLOR
end type pixel_t

type (pixel_t), parameter :: &
   INITIAL_PIXEL = pixel_t (intensity = 0.0, &
   colors = NO_COLOR)

type color_config_t
   integer (INT=100) :: configuration_number = 0
   type (pixel_t) :: pixels(MAX_PIXEL) = INITIAL_PIXEL
end type color_config_t

type (color_config_t) :: configurations(MAX_CONFIGS)
contains
   ! ... module procedures.
end module Pixel_color_mod
```

通过严格指定种类类型参数值，您的程序将产生一致的结果，并且可以轻松地从一个Fortran处理器移植到另一个（参见规则193）。在Fortran 2008中，内在模块iso_fortran_env提供了可帮助选择内在类型种类的常量。例如，对于类型real，常量REAL_KINDS是一个整数数组，其大小等于编译器支持的real种类数量，其元素等于种类值。命名常量REAL32、REAL64和REAL128是存储大小为32、64和128位的real的种类值的整数。（参见参考文献[43]。）

### 13.2 浮点运算

浮点运算对几乎所有科学应用都至关重要。本节中的规则故意设得比较一般。比这里所能呈现的更详细的信息可在教科书和论文中找到。关于浮点算术及其问题的优秀入门资料是参考文献25。

#### 171. 永远不要编写依赖于浮点相等性的代码。

由于浮点数并不总能精确表示一个值，您不应在运算符为精确相等（==）的关系表达式中使用它们。最简单地说，这意味着您不应编写如下代码：

```
real :: a, b

test_number : if ( a == b ) then
...
end if test_number
```

考虑到对于任何特定的real种类，可以精确表示的浮点值数量是固定的，两个数字具有完全相同值的机会很小。

测试语句应编写为

```
if (abs (a-b) < epsilon) then
```

其中epsilon是一个非常小的、由用户提供的数字。下一个清单中函数Near0_dp的代码展示了当用户未提供epsilon值时使用内在函数接近零的方法。使用它，测试语句将编写为：

```
if ( Near0_dp (abs (a-b))) then
```

这是您的应用程序中需要确定一个浮点值是否本质上与另一个相同的情况，承认它们很可能不会完全相同。您想知道一个数字是否本质上为零。与其测试精确比较，不如使用此处显示的函数Near0_dp中的代码：

#### 清单13.1：函数Near0_dp

```
module Kinds_mod
implicit none

integer , parameter ::
DP = selected_real_kind (15 , 307)
real (DP), parameter :: TINY_DP = tiny (1.0_DP) , &
TINY_FACTOR = 5.0
end module Kinds_mod

elemental function Near0_dp (test_number , epsilon ) &
result (return_value)
! Purpose: To test if a number is near 0.
use Kinds_mod
implicit none
real (DP), intent (in) :: test_number
real (DP), intent (in), optional :: epsilon
logical :: return_value
real (kind (epsilon) ) :: local_epsilon
local_epsilon = TINY_FACTOR * TINY_DP
if ( present (epsilon) ) then
    if ( abs (epsilon) >= TINY(DP) ) then
        local_epsilon = abs (epsilon)
    end if
end if
return_value = abs (test_number) < local_epsilon
end function Near0_dp
```

在代码中捕获特定条件的另一个示例是使用哨兵。永远不要将浮点数量用作哨兵值。例如，在从文件读取浮点值时，您可能会考虑使用数字-999.999来标志文件中一组数据的结束。然后您会编写如下测试以退出读取操作。对于哨兵值，请使用整数、字符或逻辑值。

```
integer , parameter :: NUMBER_PER_RECORD = 3
real , parameter :: STOP_SENTINEL = -999.999
... :: data_row (NUMBER_PER_RECORD)
do
read (UNIT_NUMBER, data_frmt) data_row
! BAD, Do not use floating-point numbers as a sentinel.
if ( any (data_row == STOP_SENTINEL) ) exit
! ... normal processing
end do
```

#### 172. 编写以减少舍入错误的方式执行浮点运算的代码。

每次程序执行浮点计算且结果不产生浮点异常时，结果很可能不会表示精确的正确答案；它将是所使用的特定类型参数可表示的最近数字。随着一系列计算的执行，此错误可能会累积并变得显著；代码应编写为尽可能保持错误最小。

以下是一个示例。建立了一个循环，以增量方式遍历一系列值，并在每次迭代时调用一个函数。

```
function Func_call (delta, initial_val, final_val) &
    result (ret_val)
    real, intent(in) :: delta, initial_val, final_val
    real :: ret_val

    real (kind (initial_val)) :: tmp_val
    real, allocatable :: dat_ary(:), reduct_dat(:)
    integer :: i_stp

tmp_val = initial_val
i_stp = 1
do
    if (tmp_val > final_val) then
        exit
    else
        call Calc_val (tmp_val, dat_ary, reduct_dat(i_stp))
    end if
    i_stp = i_stp + 1
    tmp_val = tmp_val + delta
end do
ret_val = tmp_val
end function Func_call
```

子程序Calc_val的接口如下：

```
interface
    subroutine Calc_val (comp_value, dat_ary, return_val)
        real, intent (in) :: comp_value
        real, intent (in out) :: dat_ary(:)
        real, intent (out) :: return_val
    end subroutine
end interface
```

此代码的问题是，随着迭代的进行，变量tmp_val的值会累积舍入错误。以下是通过消除求和来避免该问题的代码：

```
i_stp = 1
do
    tmp_val = initial_val + (i_stp - 1) * delta
    if (tmp_val > final_val) then
        exit
    else
        call Calc_val (tmp_val, dat_ary, reduct_dat(i_stp))
    end if
    i_stp = i_stp + 1
end do
```

#### 173. 避免执行涉及数量级相差悬殊的数字的浮点运算。

使用数量级相差悬殊的浮点数进行运算可能会产生意外结果。以下是两个默认类型real数字（此处假设为单精度，具有八位十进制精度）相加的示例。

```
real :: a, b, d

a = 1.687e8
b = 2.4e-6
d = a + b
```

此操作将为变量d产生一个等于变量a的值。正在执行以下加法：

| 168700000.0 |
|---|
| + 0.0000024 |
| 168700000.0000024 |

结果将是168700000.0，因为数字的精度不超过八位有效数字，而此处有效数字的范围跨越了10^14的数量级。

### 13.3 浮点异常

#### 174. 使用内在模块IEEE_exceptions、IEEE_arithmetic和IEEE_features的功能来捕获浮点异常。

**背景** 2001年参考文献[30]的出版标志着向Fortran添加浮点异常处理的重要性。它指定的功能以及一些其他功能现在已成为语言标准的一部分。

**IEEE内在模块** 参考文献[33]，通常称为“IEEE算术、异常和过程”，是二进制算术的国际标准。Fortran 2003特性支持该标准，即IEEE算术，但并未完全实现它。然而，它们确实将工具放在程序员手中，使编写健壮的数值代码成为可能。编译器通过三个内在模块IEEE_features、IEEE_arithmetic和IEEE_exceptions提供对这些工具的访问。IEEE_arithmetic包含对最后一个模块的use语句。以下段落是对这些模块的简要描述。





#### IEEE.features

模块 IEEE.features 仅包含命名常量。每个命名常量对应对 IEEE 算术特定特性的支持。例如，命名常量 IEEE_HALTING 指定对至少一种实数类型和至少一个异常标志的 IEEE 停止支持。

#### IEEE.arithmetic

模块 IEEE.arithmetic 包含命名常量和函数。函数分为两组：第一组是纯询问函数。你可以使用它们来确定支持哪些算术特性。例如，函数 IEEE_support_datatype (x) 返回一个逻辑结果，指示编译器是否支持参数 x 所表示的实数变量类型的 IEEE 算术。第二组函数全都是元素函数。有些是询问函数；其他则执行操作。例如，函数 IEEE_is_finite (x) 返回一个逻辑值，指示 x 是否为有限数。作为该模块中执行操作的函数示例，函数 IEEE_rint (x) 返回 x 的舍入整数值。

该模块的命名常量也分为两组：第一组是诸如 IEEE_POSITIVE_INF 之类的常量，表示正无穷大的数值。第二组描述舍入模式。例如，常量 IEEE_NEAREST 指定将数值的精确值舍入到最近的可表示值。

#### IEEE.exceptions

模块 IEEE.exceptions 用于处理异常。因此，我们比另外两个模块更详细地解释其属性。模块中定义了五个异常，每个异常由一个标志指定。这些异常包括：溢出、除以零、无效操作、下溢，以及产生非精确数结果的操作（即无法精确表示，因此必须舍入的数值）。在程序执行期间，异常标志可以是 signaling（表示已发生异常）或 quiet。该模块包含与这些异常对应的五个命名常量。它还包含纯询问函数，以及允许你处理这些异常的元素子程序和非元素子程序。命名常量的派生类型为 IEEE_flag_type。例如，如果你想捕获溢出条件，将使用常量 IEEE_OVERFLOW 作为对元素子程序 IEEE_get_flag (IEEE_OVERFLOW, flag_value) 调用的第一个参数，以确定标志是否正在指示发生了溢出异常。

该模块包含两个纯询问函数：IEEE_support_flag (FLAG, [x]) 和 IEEE_support_halting (FLAG)。前者如果处理器支持对 x 所表示的数据类型（如果 x 缺失，则为所有实数类型）的异常 FLAG 进行检测，则返回 true；否则返回 false。第二个函数返回一个值，指示程序是否支持对 FLAG 的停止控制。如果支持，你可以使用该模块中的函数来控制程序在 FLAG 表示的异常发生时是否终止；否则，你无法控制停止。

该模块中的两个元素子程序是 IEEE_get_flag (FLAG, flag-value) 和 IEEE_get_halting_mode (FLAG, halting)，分别允许你获取 FLAG 的标志值和停止模式。

两个非元素子程序允许你设置标志值和停止模式：子程序 IEEE_set_flag (FLAG, flag-value) 和 IEEE_set_halting_mode (FLAG, halting)。

#### 示例

元素函数 Divide_DP 演示了如何在代码中加入异常处理。这是一个程序可以调用的元素函数，用于执行“安全”除法。利用 Fortran 中现有的浮点异常处理功能，它捕获三个严重异常：溢出、除以零和无效除法，并返回可用于后续计算的数值。

首先，创建一个包含一些命名常量的模块。这些常量在例程的注释语句中定义。

#### 列表 13.2：函数 Divide_DP

```
module IEEE_params
implicit none

! DP – double precision
! HUGE_DP – the largest representable double
! precision number.

integer , parameter :: &
DP = selected_real_kind (15, 307)
real (DP), parameter :: HUGE_DP = huge (1.0_DP)

! enumeration corresponding to the IEEE exception flags.
! the indices correspond to the IEEE of the each flag
! in the named constant array IEEE_USUAL.

enum, bind (C)
enumerator :: OVERFLOW_INDEX = 1, &
DIVIDE_BY_ZERO_INDEX, INVALID_INDEX
end enum

! synonyms for .true. and .false.
logical , parameter :: QUIET = .false., &
SIGNAL = .true., ON = .true., OFF = .false.

end module IEEE_params
```

```
elemental function Divide_DP (numen, denom, nan_result)&
   result (return_value)
   use IEEE_params
   use, intrinsic :: IEEE_exceptions
   use, intrinsic :: IEEE_features, only : &
      IEEE_INVALID_FLAG, IEEE_DATATYPE, IEEE_HALTING
   implicit none

   ! numen – the numerator
   ! denom – the denominator
   ! nan_result – action to be returned for an undefined
   !            operation such as 0.0/0.0
   real (DP), intent(in) :: numen, denom, nan_result
   real (DP) :: return_value

   logical :: flag_values(size (IEEE_USUAL))

   ! first attempt to divide normally
   return_value = numen / denom

   ! Now check the flags and set the result accordingly
   ! If an overflow, a divide–by–zero or an invalid
   ! operation are signaling.

   call IEEE_get_flag ( IEEE_USUAL, &
      flag_values(OVERFLOW_INDEX: INVALID_INDEX) )

   flag_test: if (any (flag_values)) then
      if (any ( flag_values(OVERFLOW_INDEX: &
         DIVIDE_BY_ZERO_INDEX) )) then
         return_value = HUGE_DP
      else if (flag_values(INVALID_INDEX)) then
         return_value = nan_result
      end if
   end if

   ! set the sign.
   return_value = return_value * sign ( 1.0e0_DP, &
      ( sign (1.0e0_DP, numen) *
         sign (1.0e0_DP, denom) ) )
   end if flag_test
end function Divide_DP
```

在代码中每个需要进行危险除法的位置，都可以使用此函数。在以下代码中，由于除以 0.0，该函数将返回 HUGE_DP 的值。

```
real (kind=DP) :: a, b, d
b = 5.0
d = 0.0
a = Divide_DP (b, d, 0.0_DP)
```

关于此函数有几点说明：模块 IEEE_exceptions 中使用了两个命名常量。常量 IEEE_USUAL 是三个异常的数组：[IEEE_OVERFLOW, IEEE_DIVIDE, IEEE_INVALID]。同样，命名常量 IEEE_ALL 是数组 [IEEE_OVERFLOW, IEEE_DIVIDE, IEEE_INVALID, IEEE_UNDERFLOW, IEEE_INEXACT]。

此函数的正确运行取决于满足多个条件。它假设所有异常的停止模式已关闭；否则，程序在发生异常时将停止。程序启动时，可以使用前一个模块 IEEE_Params 中定义的命名参数 OFF，为每个异常标志进行以下调用：

```
call IEEE_set_halting_mode (FLAG, OFF)
```

必须为每个异常标志单独进行此调用，因为该子程序不是元素子程序。对于将使用许多不同 Fortran 处理器构建的程序（这些处理器对浮点异常处理的支持程度可能不同），应首先通过调用以下纯函数来检查停止控制支持：

```
IEEE_support_halting (FLAG)
```

同样需要检查是否支持该异常；这通过调用上述纯函数来完成：

```
IEEE_support_flag (FLAG[, X])
```

如前所述编写的过程 Divide_DP 假设所有这些必要条件都存在。这样一来，如果除法不引发异常，它就可以快速执行：执行除法，仅在将控制权返回给调用过程之前检查异常标志即可。一个更通用但耗时的过程将包括调用 IEEE_support_datatype (x)，如果它返回 .true.，则为正在检查的三个异常调用 IEEE_support_halting (FLAG)。如果这些调用中有任何一个返回 .false.，则将执行替代代码（未显示）以在潜在异常发生前将其捕获。

请注意，进入过程时不会调用函数 IEEE_set_flag 来将标志设置为 quiet。当引用 Divide_DP 时，调用过程中可能有一个或多个标志处于 signaling 状态。标准规定，进入所有过程时，处于 signaling 状态的标志将被设置为 quiet。返回时，进入时处于 signaling 状态的标志将重置为 signaling；any



flags that began signaling an exception in the procedure will remain signaling on return.

### 13.4 Bit Manipulation

Fortran provides a set of intrinsic procedures to allow the manipulation of individual bits within data items. Generally, bit manipulation centers around the packing of multiple small fields of data into a larger data item, and the extraction of the fields when needed. This is often needed when interfacing with external data layouts and hardware devices that are not directly supported by the compiler in use. A programmer might even recognize bit-oriented shortcuts to use instead of more time-consuming operations. For example, certain integer division operations can be performed by using simple bit shifts, thereby avoiding the need for using a more expensive general division algorithm in time critical code.

However, by their nature, bit manipulation operations introduce portability and code clarity problems. Therefore, their use should be as isolated and well documented as possible. In particular, named constants should be used wherever possible to identify bit field sizes and positions.

#### 175. Use high-level bit manipulation.

The fundamental tools for bit manipulation on integers are the “shifting and masking” intrinsic functions. These include ishft (end-off shift), ishftc (circular shift), iand (logical product), ior (logical sum or inclusive OR), ieor (logical difference or exclusive-OR), and not (bit inversion). By combining these operations in various ways, any bit manipulation may be performed. However, there are additional intrinsic functions that can simplify code. Depending on the hardware in use, some may even directly translate into more efficient machine instruction sequences.

It is important to note that specifying a positive value for the second argument in ishft and ishftc, the shift count, indicates a “left shift.” Likewise, a negative value specifies a “right shift.” With an end-off shift, vacated bit positions are filled with zero bits. With a circular shift, bits are “wrapped around.”

The ibits intrinsic function extracts a field of bits without explicitly coding the shift and mask operation. This is equivalent to shifting to the desired bit field to the right-hand side of the integer, and then extracting the field with an OR operation:

```
! instead of:
my_new_bits = iand (i=ishft (i=my_data , shift =-12), &
j=b'111111')
```

```
! use:
integer , parameter :: FIELD_POS = 12
integer , parameter :: FIELD_WIDTH = 6
...
my_new_bits = ibits (i=my_data , pos=FIELD_POS , &
                     len=FIELD_WIDTH)
```

The mvbits intrinsic subroutine allows insertion of bits into a bit field without explicitly coding multiple shift and mask operations.

```
! instead of:
integer , parameter :: MY_FIELD_MASK = b'111111'
...
! Eliminate unwanted bits
temp1 = iand (i=my_new_bits , j=MY_FIELD_MASK)
! Rotate zeros to low order bits
temp2 = ishftc (i=my_data , shift=-12)
! Eliminate unwanted bits
temp2 = iand (i=temp2 , j=not (MY_FIELD_MASK))
! Insert field and rotate back to correct position
my_data = ishftc (i=ior (i=temp2 , j=temp1) , shift=12)
```

```
! use:
integer , parameter :: FIELD_POS = 12
integer , parameter :: FIELD_WIDTH = 6
...
call mvbits (from=my_new_bits , frompos=0 , &
             length=FIELD_WIDTH , to=my_data , topos=FIELD_POS)
```

Likewise, the ibset, ibclr, and ibtest intrinsic functions allow setting, clearing, and testing of individual bits without explicitly coding multiple shift and mask operations.

#### 176. Avoid unwanted data conversion problems.

The bit intrinsic functions in Fortran 2003 operate on normal signed integer variables. When widening from one integer kind to a different kind via simple integer assignment, the sign bit can become a problem. When widening to a larger kind, the sign bit will be “extended” to maintain the representation of the number. Likewise, when narrowing to a smaller kind, the sign will also be maintained, thereby eliminating a possibly desired bit. One solution is to use the transfer intrinsic. Another is to use mvbits.

```
! instead of:
integer(kind=selected_int_kind (8)) :: bits32
integer(kind=selected_int_kind (14)) :: result64
...
! Possibly bad due to sign extension
result64 = bits32
```

```
! use:
result64 = transfer (bits32 , mold=result64)
! or use:
result64 = 0
call mvbits (from=bits32, frompos=0, &
             length=32, to=result64, topos=0)
```

Problems can also occur when attempting to compare bit fields. Since the usual comparison operators assume signed integers, bit fields that include the sign bit may be incorrectly compared. The exclusive-OR intrinsic, ieor, is often used to compare fields. It is especially useful when the bit pattern for –0 is confused with the bit pattern for +0. The Fortran standard requires that comparison be performed as if +0 and –0 are equivalent.

```
! instead of:
integer(kind=selected_int_kind (8)) :: bits_a , bits_b
bits_a = 0
bits_b = z'80000000'
...
! Possibly bad due to sign extension
if (bits_a /= bits_b) then ...
! use:
logical :: is_same
...
do i=bit_size (bits_a)-1, 0, -1
   if (btest (bits_a, i) .neqv. btest (bits_b , i)) exit
   end do
if (i < bit_size (bits_a)) then ...
```

With Fortran 2008, the above loop may then be replaced with the ieor intrinsic function, and then you can use the new popcnt intrinsic function to detect differences.

```
! in F2008, use:
if (popcnt (ieor (bits_a , bits_b)) /= 0) then
```

Worse problems occur when converting between integer and real data types. During conversion, the bits are rearranged and sometimes eliminated. Again, the transfer intrinsic must be used to properly copy the bits without reinterpretation.

```
! instead of:
real(selected_real_kind (6)) :: real_value
integer(selected_int_kind (8)) :: bits
...
! Bad due to data conversion
bits = real_value
```

```
! use:
bits = transfer (real_value , mold=bits)
```

As a further aid to avoid these problems, Fortran 2008 has many additional versions of the intrinsic functions. They still only accept integers, so transfer is still needed to perform bitwise moves between the various data types.

## C Interoperability

#### 177. Use Fortran's C interoperability capabilities to interact with C programs.

Due to the enormous popularity of the C programming language (References [46], [38], and [28]), many Fortran programmers need to be able call routines written in C, or written to conform to C calling conventions. Likewise, it is often useful for C programmers to call routines written in Fortran. Beginning with Fortran 2003, there is a new and standard mechanism to allow easier and more portable interfacing between Fortran and C.

Here are some of the topics that must be considered when code written in Fortran accesses that written in C and vice versa:

- The mapping of built-in data types between Fortran and C.
- The mapping of pointers.
- The mapping between Fortran derived types and C structs.
- The mapping of global variables.
- The internal calling sequence mechanisms for passing actual arguments and function return values during procedure calls.
- The mapping of external names between Fortran and C and invocation of functions and procedures.

The next sections present details of these various points. The first deals with the mapping of the basic data types. Using these types, the second section presents the calling mechanism between the two, including mapping of external names; we present a short example. The sections that follow continue presenting the mapping of other types of entities, pointers, global data, and so on, also with short examples.

Two entities are key to C interoperability: the intrinsic module iso_c_binding , and the bind attribute. The first contains named constants, derived types, and module procedures that must be used; the bind attribute allows variables to inter-operate with C.

### Mapping Intrinsic and Basic Data Types

Each of the named constants defined in module iso_c_binding specifies a kind value that corresponds to a particular basic type in C. Here are two examples:

```
use iso_c_binding , only : C_FLOAT, C_INT
...
integer (kind=C_INT) :: fort_int_value
```





```
real(kind=C_FLOAT) :: fort_float_value
```

### 调用序列

调用序列定义了从调用过程向被调用过程传递实际参数，并从后者向前者返回值所使用的内部机制。要使用的机器寄存器以及任何基于栈或其他内存分配的操作等内部细节，必须兼容。Fortran 2003 通过要求与 Fortran 编译器一起使用“配套” C 编译器来解决这些问题。一旦编译器开发人员本身满足了这一要求，程序员通常不需要关心这些低级问题。

### 映射外部名称 – 从 Fortran 调用 C

考虑一个在 POSIX 兼容系统（如 Linux）上运行的程序。在某个时刻，程序希望调用 getpid 系统调用，该调用返回程序的进程 ID 号。C 原型如下：

```
#include <unistd.h>
pid_t getpid ( void );
```

类型 pid_t 使用 typedef 关键字别名为 C 基本类型 int：

```
typedef int pid_t;
```

要映射外部名称，可以在接口块中的过程定义中使用 bind(C) 语句。该语句指定将使用 C 语言，并可选地提供 C 兼容名称。下面是一个包含该系统调用接口块的 Fortran 程序，用于打印进程 ID：

#### 14.1 清单：程序 Pid_printer

```
program Pid_printer
implicit none

interface
function getpid () bind (C, name='getpid')
! mimic C typedef: rename C_INT pid_t
use iso_c_binding, only: pid_t => C_INT
implicit none
integer(kind=pid_t) :: getpid
end function getpid
end interface

print *, 'pid is:', getpid ()
end program Pid_printer
```

### 映射外部名称 – 从 C 调用 Fortran

以类似的方式，Fortran 代码可与 C 实现互操作。下面是一个由 C 调用的子程序 Fortran_FFT、需要提供给 C 程序的原型，以及 C 程序本身：

#### 14.2 清单：子程序 Fortran_FFT

```
subroutine Fortran_FFT ( data_array , array_size , &
                             direction ) bind ( C, name='Fortran_FFT' )
   use iso_c_binding , only : C_DOUBLE_COMPLEX, C_INT, &
                                  C_CHAR
   implicit none
   ! assumed size array (0:*) whose lower bound is 0
   ! must be used with C.
   complex(kind=C_DOUBLE_COMPLEX), intent(in out), :: &
      data_array (0:*)
   integer(kind=C_INT), intent(in) :: array_size
   character(kind=C_CHAR), intent(in) :: direction
   ! ... compute FFT
   print *, "first element: ", data_array(1)
end subroutine Fortran_FFT
```

```
#if !defined (FORTRAN_FFT_H)
#define FORTRAN_FFT_H

void Fortran_FFT ( double _Complex *data_array ,
                       int *array_size , char *direction);

#endif
```

```
#include "Fortran_FFT.h"
#include <complex.h>

#define N 1024

int main () {
   double _Complex my_data[N];
   int array_size = N;
   char forward = 'f';
```

```
for (int i=0; i<N; i++)
    my_data[i] = (float) i + I * (float) i /100.f;

Fortran_FFT (my_data, &array_size, &forward);
}
```

该程序的输出为：

```
first element: (0.00000000000000,0.00000000000000)
```

#### 映射指针

Fortran 指针是数据类型，而 C 指针是地址。首先在 Fortran 代码中将 C 指针声明为 iso_c_binding 中定义的派生类型 C_PTR，然后通过调用也在 iso_c_binding 中定义的指针转换过程来转换这些指针。以下 C 和 Fortran 代码展示了一个示例：

```
#include <stdlib.h>
#include <c_allocate.h>
{
int *ptr, i;
ptr = (int *)malloc(n*sizeof(int));
for (i=0; i<n; i++)
    ptr[i] = i;
printf("c_allocate: n = %d\n", n);
return ptr;
}
```

#### 14.3 清单：程序 c_f_pointer_test

```
program c_f_pointer_test
use, intrinsic :: iso_c_binding, &
    only : c_f_pointer, C_INT, C_PTR
implicit none

interface
    function c_allocate(n) bind(C, name="c_allocate")
        import :: C_PTR, C_INT
        implicit none
        type(C_PTR) :: c_allocate
        integer(C_INT), value :: n
    end function c_allocate
end interface

integer, parameter :: ROWS=16, COLS=24
integer(C_INT), pointer, contiguous :: fort_ptr(:,:)
type(C_PTR) :: cptr
integer(C_INT) :: grid_size

grid_size = ROWS * COLS
cptr = c_allocate (grid_size)

! establish pointer association.
call c_f_pointer (cptr, fort_ptr, [ROWS, COLS])
print *, " size = ", size (fort_ptr, dim=1), &
         size (fort_ptr, dim=2)
print *, " second column, first row: ", fort_ptr(1, 2)
end program c_f_pointer_test
```

输出如下：

```
c_allocate: n = 384
size = 16 24
second column, first row: 16
```

请记住，对于秩大于 1 的数组，Fortran 中最左下标先变化（秩 2 时为列优先存储），而 C 中最右下标先变化（秩 2 时为行优先存储）（参见规则 97）。

### 映射派生类型和结构体

需要与配套 C 编译器中的 C 结构体兼容的 Fortran 派生类型，在定义派生类型时通过指定 bind(C) 属性来定义。下面是一个 C 结构体和派生类型的示例：

```
typedef struct {
   char plant_name[70];
   Bool deciduous;
   char genus[32];
} plant_t;
```

```
use iso_c_binding , only: C_CHAR, C_BOOL
...
type, bind(C) :: plant_t
   character(kind=C_CHAR) :: plant_name(70)
   logical(kind=C_BOOL) :: deciduous
   character(kind=C_CHAR) :: genus(32)
end type plant_t
```

### 映射全局数据

bind(C) 属性允许 Fortran 中的模块变量与 C 中的变量实现互操作。在一个位置更改变量的值会更改另一个位置的值。下面是一个示例：

```
! specify the name for all mixed-case variable names.
integer(C_INT), bind(C, name="GridSize") :: GridSize
```

```
int GridSize;
```

#### 178. 将 Fortran 字符参数作为长度为 1 的字符数组传递给 C，其最后一个元素为 C_NULL_CHAR。

C 不支持字符串。相反，它只支持单字符数组，其最后一个元素是常量 NULL。可以通过将 Fortran 字符数据类型声明为 kind C_CHAR，并在字符串末尾放置 C_NULL_CHAR，将其映射到 C char 数据类型。命名常量 C_CHAR 和 C_NULL_CHAR 可在 iso_c_binding 模块中使用。下面是一个简短的程序，演示了此过程：

#### 14.4 清单：程序 Char_test

```
program Char_test
use iso_c_binding , only: C_CHAR, C_NULL_CHAR
implicit none

interface
  subroutine c_routine (string) &
    bind (C, name='c_routine')
    import C_CHAR
    implicit none
    character(kind=C_CHAR), intent(in) :: string(*)
  end subroutine c_routine
end interface

integer :: fstring_len, alloc_stat, i_char
character(len=:), allocatable :: fstring
character(kind=C_CHAR, len=:), allocatable :: cstring(:)

! Convert a character string into an array of
! characters, terminated with a null sentinel
! character.

fstring = " hello C world"
fstring_len = len_trim (fstring)
allocate (character(kind=C_CHAR, len=1) :: &
  cstring(fstring_len + 1), stat=alloc_stat)
forall (i_char = 1: fstring_len) &
  cstring(i_char) = fstring(i_char: i_char)
end forall
cstring(fstring_len + 1) = C_NULL_CHAR
```

call c_routine (cstring)
end program Char_test

```
#include <stdio.h>
#include <string.h>

void c_routine (char *string) {
    printf ("c_routine: length = %i\n",
           (int) strlen (string));
    printf ("c_routine: text = %s\n", string);
}
```

#### 179. 使用 C 互操作性时按值传递标量参数。

C 支持“按值调用”调用序列，其中标量参数的副本被传递给被调用过程（参见规则 54）。在规则 177 的示例中，该示例展示了用 C 编写的程序调用用 Fortran 编写的子程序，Fortran 代码生成并传递指向 data_array、array_size 和 direction 的指针作为按值调用的参数。在 C 端，代码需要解引用这些指针。对于简单的标量参数，可能希望传递值本身，而不是指针。Fortran 支持 value 属性以允许此操作。下面是使用值参数的 Fortran 接口和 C 原型：

```
subroutine Fortran_FFT (data_array , array_size , &
                   direction) bind (C, name='Fortran_FFT')
    use iso_c_binding, only: C_DOUBLE_COMPLEX, &
                 C_INT, C_CHAR
    implicit none
    ! assumed size array (*) must be used with C
    complex(kind=C_DOUBLE_COMPLEX), intent(in out), :: &
                 data_array(*)
    integer(kind=C_INT), intent(in), value :: &
                 array_size
    character(kind=C_CHAR), intent(in), value :: direction
end subroutine Fortran_FFT
```

在原型中，array_size 和 direction 参数将不是指针。

```
void Fortran_FFT (double _Complex *data_array,
                   int array_size, char direction);
```

此方法有两个优点：简单性 – 不需要生成指针，且无需解引用；安全性 – 被调用过程仅在其自身的参数副本上操作。它不会修改调用者的参数。





#### 180. 设计以避免潜在的“缓冲区溢出”问题。

使用 C 互操作性时，数组参数必须声明为假定大小；不能使用假定形状数组。没有内置机制来传递数组中的元素个数。如果数组具有 intent(out) 或 intent(in out) 属性，即将向其元素赋值的数组，在不知道数组确切大小的情况下依赖一个“足够大”的数组可能会出现问题。程序可能会无意中写入最后一个元素之后，这一事件称为“缓冲区溢出”。为避免此问题，始终通过单独的参数传递数组的大小。这样，你可以编写代码来防止这种情况发生。这里是一个具有 bind(C) 属性的接口。数组参数 buffer 的元素将在 readstring 中赋值。buffer 的长度通过参数 buflen 传递，以便可以在 readstring 中编写监视对 buffer 元素赋值的代码。

```
subroutine readstring(buffer, buflen, at.end) &
    bind(C, name=readstring)
    use iso_c_binding, only : CCHAR, CINT, CBOOL
    implicit none
    character(kind=CCHAR), intent(in out) :: buffer(*)
    integer(kind=CINT), intent(in), value :: buflen
    logical(kind=CBOOL), intent(out), value :: at.end
end subroutine readstring
end interface
```

#### 181. 在 C++ 文件中使用 extern “C” 以允许与 Fortran 互操作。

C++ 编程语言（参考文献 [73]）大部分是 C 的超集。它支持许多高级特性，包括完全的面向对象功能、异常处理和模板（一种编写泛型代码的方法）。Fortran 仅支持与 C++ 的 C 子集进行互操作。但是，存在限制，C++ 与 Fortran 之间的互操作是可能的。

由于 C++ 的特性以及为过程分配名称的系统（称为“名称修饰”），你应该使用 extern “C” 保留字来指定，与其关联的代码块中的外部命名采用 C 风格。

协助该过程的第二个标准特性是预处理器中内置的 __cplusplus 宏。通过使用此宏，C++ 编译可以使用 C++ extern “C” 功能，而 C 编译则会忽略它。这允许一个头文件同时服务于两种编译风格：

```
#if !defined(FORTRAN_FFT_H)
#define FORTRAN_FFT_H

#if defined(__cplusplus)
extern "C" {
#endif
void Fortran_FFT(double _Complex *array, &
                 int array_size, char direction);
#if defined(__cplusplus)
}
#endif
```

#### 182. 不要通过 Fortran 过程抛出 C++ 异常。

使用 C 互操作性时，不应使用 C++ 异常处理功能。虽然在 C++ 代码本身的范围内可能可以使用异常处理，但抛出需要通过 Fortran 编译的例程展开调用栈的异常可能会导致问题。特别是，自动数组和可分配数组可能不会被释放，最终过程可能不会被调用。（C 代码中的 setjmp 和 longjmp 存在类似情况。）

## 15. 更新旧程序

多年来，Fortran 标准委员会一直致力于使每个新标准与之前的版本向后兼容。Fortran 是最古老的高级语言之一；大量旧代码仍在使用。委员会取得了可喜的成功，程序员们知道他们可以继续编写包含旧特性的程序，并且可以在方便、有用或合适时向新标准添加特性。每个新标准仅将少数特性标记为“过时”，定义为“被认为冗余但仍在频繁使用的特性”。在一个标准中如此标记的特性可能在后续标准中被“删除”。标准将“删除”的特性描述为“之前 Fortran 标准中被认为冗余且大多未使用的特性”。本章描述了许多这些旧特性以及现代 Fortran 标准（即 Fortran 90 及以后）提供的可用于替换它们的新特性。我们注明了每个旧特性的状态。有关详细信息，请参阅相应的语言标准：Fortran 90，参考文献 [40]；Fortran 95：参考文献 [42]；Fortran 2003，参考文献 [39]；以及 Fortran 2008，参考文献 [43]。

### 15.1 语句

#### 183. 使用模块替代公用块。

在 FORTRAN 66 和 FORTRAN 77 中，程序员将全局数据存储在公用块中。一个程序可以有一个未命名的公用块和任意数量的命名块。后者的示例如下：

```
INTEGER NNODES
PARAMETER (NNODES = 100)
DOUBLE PRECISION DPOS(NNODES)
INTEGER NODEID(NNODES)
COMMON /NODES/ DPOS, NODEID
SAVE /NODES/
```

为便于维护，常见做法是将此类代码放在单独的文件中，然后使用 include 语句将其嵌入到所有需要访问它的程序单元中。由于 include 直到 Fortran 90 才被标准化，因此通常对不支持它的编译器使用预处理。如果之前的代码在名为 NODECOM.COM 的文件中，你会在程序单元中看到诸如以下的语句：

```
INCLUDE 'NODECOM.COM'
```

空白公用块由两个连续的正斜杠（//）或没有斜杠表示：

```
COMMON // A, B, D
...
COMMON A, B, D
```

从 Fortran 90 开始，所有公用块都应替换为模块。以下是公用块 NODES 中数据的等效模块。你在每个需要访问变量的程序单元中通过 use 语句访问此模块。

```
module node_common_mod
implicit none

integer, parameter :: NNODES = 100
integer, parameter :: WORKPREC = &
selected_real_kind(15, 307)
integer, save :: node_id(NNODES)
real(WORKPREC), save :: d_pos(NNODES)
end module node_common_mod
```

如果你负责更新包含公用块的旧程序，第一步是确保每个公用块的所有出现在每个程序单元中都是相同的。为实现此目标，将每个公用块放在单独的文件中，删除代码中明确输入公用块的所有情况，并用 include 语句替换所有此类情况。认识到公用块可以放在模块内，下一步是将每个命名公用块复制到其自己的模块中。然后在使用公用块的每个程序单元中使用此模块，并消除相应的 include 语句。

```
module node_common_mod
implicit none

INTEGER NNODES
PARAMETER (NNODES = 100)
DOUBLE PRECISION D_POS(NNODES)
INTEGER NODE_ID(NNODES)
COMMON /NODES/ D_POS, NODE_ID
SAVE /NODES/
end module node_common_mod
```

最后的步骤是从模块中删除 common 和 save 语句，然后按之前所示重写代码。

#### 184. 删除块数据程序单元。对模块作用域数据使用初始化器。

要初始化公用块中的变量，你会使用块数据程序单元（参见规则 183）。

```
BLOCK DATA EC
   INTEGER NOCOEF
   PARAMETER (NOCOEF = 14)
   REAL ECOEFS(NOCOEF)
   COMMON /COEFS/ ECOEFS
   DATA ECOEFS /NOCOEF * 0.0/
END BLOCK DATA EC
```

当变量在模块作用域中定义时，可以使用常规初始化器，从而使块数据变得不必要：

```
module coefs_mod
   implicit none
   integer, parameter :: NUM_COEFFICIENTS = 14
   real :: coefs(NUM_COEFFICIENTS) = 0.0
end module coefs_mod
```

#### 185. 使用可共享数据作用域的独立模块过程替代多入口点过程。

entry 语句顾名思义，为过程提供了替代入口点。如果你使用两个或多个独立子程序，而不是一个带有入口点的子程序，你很可能需要多次定义数据实体。在子程序中使用 entry 语句时，你只需定义一次局部变量和可能的虚拟参数等实体。所有代码都可以访问具有 save 属性的任何实体。过程中的代码段可以共享，而其他代码段在执行期间可以跳过。

在以下示例中，如果你需要检查参数 NEWDAT 的大小并调用子程序 DATCHK（未显示），则会调用子程序 CALSLO；否则，你会调用入口点 CALFST。子程序 PDAT（未显示）处理数据。

#### 列表 15.1: 子程序 CALSLO

```
SUBROUTINE CALSLO(NEWdat, N, RETERR)
   IMPLICIT NONE
   INTEGER N
   REAL NEWDAT(N)
```






INTEGER RETERR

INTEGER MAXDAT
PARAMETER (MAXDAT = 200)
LOGICAL DATOK
REAL HISDAT(MAXDAT)
SAVE HISDAT

RETERR = 0

C CHECK INPUT
IF (N .GT. MAXDAT) THEN
   RETERR = 1
   GO TO 90
END IF

C CHECK AGAINST HISDAT.
CALL DATCHK (NEWDAT, N, HISDAT, DATOK)
IF (.NOT. DATOK) THEN
   RETERR = 2
   GO TO 90
END IF
GO TO 10

ENTRY CALFST (NEWDAT, N)
C PROCESS NEWDAT
10 CALL PDAT (NEWDAT, HISDAT)
CONTINUE
END SUBROUTINE

要替换 ENTRY 语句，可以创建一个模块。在 contains 语句之前声明具有 save 属性的变量。这使得它们的作用域为整个模块，如下一个示例所示。转换代码的一种方法是编写两个不同的模块子程序：

#### 列表 15.2：模块 data_mod

```
module Data_mod
   implicit none

   integer, parameter :: MAXDAT = 200
   real, save :: hisdat(MAXDAT)

   ! return codes.
   enum, bind(C)
   enumerator :: CALSLO_SUCCESS = 0, CALSLO_BAD_SIZE, &
   CALSLO_BAD_DATA
end enum

! Declare a generic interface to both routines.
interface Calc_dat
module procedure Calslo , Calfst
end interface Calc_dat

contains

subroutine Calslo (newdat, retrr)
   real , intent (in out) :: newdat(:)
   integer , intent (out) :: retrr

logical :: datok

retrr = CALSLO_SUCCESS
! check array size; process and report errors.
if (size (newdat) > MAXDAT) then
   retrr = CALSLO_BAD_SIZE
else
   call Datchk (newdat, datok)
   if (.not. datok) then
      retrr = CALSLO_BAD_DATA
   else
      call Calfst(newdat)
   end if
end if
end subroutine Calslo

subroutine Calfst (newdat)
   real , intent (in out) :: newdat(:)

   call Pdat (newdat, hisdat)
end subroutine Calfst

end module Data_mod
```

作为将过程拆分为两个独立过程的替代方案，可以使用单个过程，向其参数列表添加一个变量，并根据其值分支到相应的代码。

Fortran 2008 标准将 ENTRY 语句降级为即将废弃的特性。

#### 186. 使用结构化代码替换备用返回。

备用返回特性允许你指定，从子程序返回时，程序执行分支到特定的带标签语句，而不是正常继续执行下一条顺序可执行语句。你可以通过在子程序调用中将带星号前缀的标签作为实际参数来实现这一点。在被调用的过程中，与标签对应的虚拟参数用星号指示。你使用 return 语句后跟一个整数来指定返回时所需分支的标签，该整数表示备用返回的序数位置，即语句 return 1 导致程序分支到第一个备用返回标签，return 2 分支到第二个，以此类推。例如，以下是带备用返回参数的子程序调用的轮廓形式：

```
CALL INTSCT (ORIG, VECT, PLANE, INTPNT,
     + *100, *200)
     GO TO 500

100 CONTINUE
     CALL LOGERR ("Intersect: parallel")
     GO TO 500

200 CONTINUE
     CALL LOGERR ("Intersect: no intersect")

C CONTINUING NORMAL EXECUTION
500 CONTINUE

SUBROUTINE INTSCT (PT, VEC, PLANE, INTER, *, *)
     REAL PT(3), VEC(3), PLANE (3, 3), INTER(3)
     INTEGER CALSTA

     CALL PARLEL (PT, VEC, PLANE, CALSTA)

C     ! RETURN AND BRANCH TO LABEL 100
     IF (CALSTA /= 0) RETURN 1

C     CALL CALINT (PT, VEC, PLANE, CALSTA)
C     ! RETURN AND BRANCH TO LABEL 200
     IF (CALSTA /= 0) RETURN 2

C     ! RETURN TO NORMAL EXECUTION
     RETURN
END SUBROUTINE
```

你可以轻松地通过从被调用子程序返回一个整数变量，然后使用 select case 构造来执行所需代码，从而替换备用返回：

```
enum, bind(C)
     enumerator :: PARAL = 1, NO_INTERSECT
end enum

call Intersect (orig, vect, plane, intpnt, return_stat)
select case (return_stat)
case (PARALLEL)
   call Log_error ("Intersect: parallel")
case (NO_INTERSECT)
   call Log_error ("Intersect: no intersect")
case default
   ... normal execution
end select
```

备用返回特性最早在 Fortran 90 中被指定为即将废弃的特性，并在 Fortran 2003 和 Fortran 2008 中继续保留此状态。

#### 187. 使用 case 或块 if 构造替换算术 if 语句。

算术 if 语句为程序执行的继续指定了三个不同的分支。它通过三个语句标签来实现这一点，这些标签分别对应当数值表达式的值小于、等于或大于 0 时程序将分支到的位置。

```
10 IF (INT (x)) 10, 20, 30
   PRINT *, " left hemisphere"
   GO TO 40
20 PRINT *, " near axis"
   GO TO 40
30 PRINT *, " RIGHT HEMISPHERE"
40 CONTINUE
```

改用 if –elseif–else–endif 或 select case 构造

```
if (abs (x) < epsilon) then
   print *, "near axis"
else if (x < 0.0) then
   print *, " left hemisphere"
else
   print *, "right hemisphere"
end if
```

Fortran 90 标准将算术 if 语句声明为过时特性；Fortran 2003 和 Fortran 2008 标准也继续如此。

#### 188. 使用 case 构造替换计算 GOTO 语句。

你可以使用计算 GOTO 语句根据整数表达式的值分支到程序的不同部分。

```
DO 100 I = 1, NELEMS
   NCOLOR = INT ( ( TEMP(I)/MAXTMP ) * 3.0 ) + 1
NCOLOR = MIN0 (MAX0 (NCOLOR, 1), 3)
GO TO (10, 30, 50), NCOLOR
10 COLOR(I) = BLACK
GO TO 100
30 COLOR(I) = GREEN
GO TO 100
50 COLOR(I) = RED
GO TO 100
100 CONTINUE
```

替换此特性最合理的方法是使用 select case 构造。

```
do i = 1, number_of_elements
 ncolor = int ( (temp(i) / maxtemp) * 3.0 ) + 1
 ncolor = min (max (ncolor , 1), 3)
 select case (ncolor)
 case (1)
 color(i) = BLACK
 case (2)
 color(i) = GREEN
 case (3)
 color(i) = RED
 case default
 end select
 end do
```

此特性最早在 Fortran 95 标准中被声明为即将废弃的特性，并在 Fortran 2003 和 Fortran 2008 标准中继续保留此状态。

#### 189. 使用结构化构造替换赋值 GOTO。

赋值 GOTO 语句允许你将标签号赋给整数变量，然后从特定形式的 GOTO 语句分支到该标签。

```
INTEGER ISTAGE, FAIL_PHASE_1, FAIL_PHASE_2,
+ SUCCESS
 PARAMETER (FAIL_PHASE_1=20, FAIL_PHASE_2=30,
+ SUCCESS=100)
 ASSIGN SUCCESS TO ISTAGE
 CALL PHASE1 (N, DAT, RETVAL)
 IF (RETVAL .NE. 0) THEN
 ASSIGN FAIL_PHASE_1 TO ISTAGE
 GO TO 10
 END IF
 CALL PHASE2 (N, DAT, RETVAL)
 IF (RETVAL .NE. 0) THEN
 ASSIGN FAIL_PHASE_2 TO ISTAGE
 GO TO 10
 END IF

10 GO TO ISTAGE (FAIL_PHASE_1, FAIL_PHASE_2,
+ SUCCESS)
20 PRINT *, "PHASE1 failed"
PRINT *, "no recovery"
GO TO 100
30 PRINT *, "PHASE2 failed"
PRINT *, "use PHAS3A"
CALL PHAS3A (N, DAT)
GO TO 100
100 CONTINUE
```

如以下简短示例所示，你可以使用 select case 构造来替代此特性。

```
enum, bind(C)
enumerator :: FAIL_PHASE_1 = 1, FAIL_PHASE_2
end enum
istage = 0
call Phase1 (n, dat, retval)
if (retval /= 0) then
istage = FAIL_PHASE_1
else
call Phase2 (n, dat, retval)
if (retval /= 0) istage = FAIL_PHASE_2
end if

select case (istage)
case (FAIL_PHASE_1)
print *, "Phase1 failed"
print *, "no recovery"
case (FAIL_PHASE_2)
print *, "Phase2 failed"
print *, "use Phas3a"
call Phas3a (n, dat)
case default
end select
```

在将赋值 GOTO 用于模拟内部过程的情况下，只需使用内部过程即可。

Fortran 90 标准将此特性声明为过时特性；从 Fortran 95 开始，它已成为已删除特性。

#### 190. 使用内部过程替换语句函数。

语句函数是单行代码，是一种接受参数、执行计算并返回值的赋值语句。你需要将它们放在程序单元的说明语句之后、可执行语句之前。

以下是示例代码，用于计算曲线的局部曲率，已知其 y 坐标相对于 x 坐标的一阶和二阶导数：

```
CURV (YP, YPP) = YPP / ((1.0 + YP * YP) *
+ SQRT (1.0 + YP * YP) )
```

在整个程序单元中，你可以按以下方式引用该函数：

```
LCURV = CURV (DER1, DER2)
```

要替换语句函数，请编写一个内部函数。

```
subroutine Some_subroutine ()
...
lcurv = ... curv (der1, der2)
...
contains
function curv (yp, ypp) result (ret_val)
real, intent (in) :: yp, ypp
real :: ret_val
ret_val = ypp / ((1.0 + yp * yp) * &
sqrt (1.0 + yp * yp) )
end function curv
end subroutine Some_subroutine
```

从 Fortran 95 标准开始，语句函数一直是即将废弃的特性。

#### 191. 使用普通 I/O 和 stop 语句替换 PAUSE 语句。

你可以使用 PAUSE 语句暂停程序的执行。然后它会以处理器定义的方式等待操作员干预。

```
PAUSE 'REMOVE TAPE 1, MOUNT TAPE 2'
```

此功能很少使用。标准委员会从 FORTRAN 77 开始将其声明为即将废弃的特性，并从 Fortran 95 开始将其删除。如果需要，你可以通过向标准输出写入语句并从标准输入读取来实现相同目的：

```
character (len=1) :: temp_char
write (*, "(a)", advance = "no") &
"Terminate operation? (Y/N): "
read (*, *) temp_char






#### 192. 使用字符（长度选择器）形式声明所有字符变量、数组和命名常量。

声明内在类型字符的变量、数组或命名常量存在两种旧形式。你可以通过在关键字 CHARACTER 或变量本身后附加星号和数字来指定字符数量：

```
CHARACTER*80 FILE_LINE , ERROR_MESSAGE*40
```

相反，请按如下方式声明字符数据对象：

```
character (len=80) :: file_line
character (len=40) :: error_message
```

#### 193. 使用 kind 规范替换双精度或任何其他明确指定存储大小的类型声明。

标准要求处理器提供两种不同的浮点内在数据类型。一种对应于 real 规范；第二种精度更高，你可以使用 double precision 规范来指定它。还有一种方式是用指数字母 D 替换指数字母 E，以表达相应精度的字面常量。例如 1.0D0。通常，real 类型占用四个八位字节的内存，而 double precision 类型占用两倍（参见第 13.1 节）。

除了这一规范（过去和现在都是标准的一部分）之外，编译器供应商通常还会通过在类型规范后附加星号和字节数来添加声明浮点、整数和逻辑数据对象类型的功能。此方法不是标准，但得到广泛支持。以下是两字节整数、一字节逻辑和双精度实数变量的声明示例：

```
INTEGER*2 ICOUNT
LOGICAL*1 GOODNO
REAL*8 VELOC
```

你不应使用这些语句来声明数据对象。规则 170 包含了使用内在函数 selected_real_kind 和 selected_int_kind 建立数据对象精度的规则。

#### 194. 不要使用实数或双精度 do 变量。

FORTRAN 77 允许将浮点变量用作 do 循环中的 do 变量。

```
REAL A, TURB, MAT(100,20)
DO 100 A = 0.0, 1.0, 0.000001
CALL CALTUR (MAT, INP ,A, TURB)
100 CONTINUE
```

舍入错误可能导致执行非预期次数的迭代。

此代码现在应编写如下：

```
real :: a, turb, mat(100,20)
integer :: i
do i = 0, 1000000
   a = real (i * 0.000001, kind (a))
   call CalTurb (mat, inp, a, turb)
end do
```

标准委员会在 Fortran 90 中将将浮点变量用作 do 变量定为过时特性。

### 15.2 技术

#### 195. 将 Hollerith 常量替换为字符数据类型。

在 FORTRAN 77 之前，不存在字符数据类型。数值变量（通常是整数）被用于存储字符字段。Hollerith 常量是“无类型”常量，可用于 DATA 语句中以字符初始化数值变量。由于不同计算机系统上整数大小的差异，数值变量可容纳两到十个字符不等。这导致了可移植性问题。以下示例假设每个整数包含四个字符：

```
INTEGER HELLO(3)
DATA HELLO/4HHELL,4H WO,4HRLD./
...
WRITE (6,100) HELLO
100 FORMAT (3A4)
```

将其替换为：

```
character (12) :: hello = 'hello world .'
...
write (*, '(a)') hello
```

Hollerith 常量也允许作为过程调用中的实际参数。

```
CALL PRINTR (3, 12HHHELLO WORLD.)
```

```
SUBROUTINE PRINTR (NWORDS, STRING)
INTEGER NWORDS, STRING(NWORDS)
```

将其替换为：

```
call printer ('hello world')
```

```
subroutine printer (string)
character(*), intent(in) :: string
```

前一个示例说明，在较大的程序中，当包含 Hollerith 数据的整数变量在过程之间传递（例如通过参数列表或公用块）时，接口正在发生变化。因此，代码转换必须采用逐步方法。建议首先将所有过程放入模块中，并将公用块转换为模块形式（参见规则 183）。然后，随着变量转换为字符，编译器在检查子过程接口时将能够快速发现任何问题区域。

#### 196. 将 Hollerith、H 编辑描述符替换为带引号的字符串。

在 Fortran 77 之前，H 编辑描述符是描述字符串的唯一方法。以下是格式语句中的示例：

```
WRITE (6, 10100) ATOM
10100 FORMAT (5X, 5HATOM.. 1X, A4, A2)
```

此技术在 FORTRAN 77 中已被声明为过时特性，而 H 格式描述符自 Fortran 95 起已成为删除特性。请使用单引号或双引号作为字符串的描述符。

```
write (*, "(5x, 2a)") 'Atom: ', atom
```

#### 197. 不要从块外部分支到 end if 语句。

以下带有分支到标记 end if 语句的代码在 Fortran 77 中是允许的：

```
IF (SHADE) THEN
...
IF (HIDDEN (X, Y)) GO TO 100
GO TO 50
END IF
50 IF (XMIN .LE. X .AND. X .LE. XMAX) THEN
IF (YMIN .LE. Y .AND. Y .LE. YMAX)
+ CALL SHADING (X, Y)
100 END IF
```

你可以通过在 end if 后立即添加一个标记的 continue 语句并分支到它来轻松替换此代码（另见规则 100）。

此技术在 Fortran 90 中被声明为过时，并进一步降级为自 Fortran 95 起的删除特性。

#### 198. 将非块 do 构造替换为块版本。

非块 do 构造是指与另一个 do 构造共享终止语句，或以动作语句而非 continue 语句终止的 do 构造。以下是两个示例，每种类型各一个：

```
DO 50 J = 1, NCOLS
DO 50 I = 1, NCOLS
A(I, J) = A(I, J) * B(I)
50 CONTINUE

SUM = 0
DO 50 I = 1, NNODES
50 SUM = SUM + A(I)
```

自 Fortran 90 标准以来，此技术已过时。请使用带有配对 do 和 end do 语句的块 do 构造来替代非块形式。

### 15.3 非标准特性

本小节描述了特定编译器供应商为克服早期 Fortran 版本的局限性而引入的几种功能。它们从未成为任何标准的一部分。遇到时，应将其替换为符合标准的代码。

#### 199. 将所有 decode 和 encode 语句替换为使用内部文件的 read 和 write 语句。

encode 语句将数据从内部（即二进制）形式转换为字符形式。decode 语句则执行相反操作。以下是后者的示例：

```
CHARACTER*8 CH
REAL X,Y
DATA CH/'12.513.3'/
DECODE(8, 900, CH) X, Y
PRINT (*, 910) 'X = ', X, ', Y = ', Y
900 FORMAT(2F4.1)
910 FORMAT(2(A, F4.1))
```

DECODE 语句中的第一个参数（此处为 8）是第三个参数 CH 中的字符数。FORMAT 语句的标签 900 是第二个参数。数据从字符变量转移到两个实数变量，如 FORMAT 语句所指定。程序执行 DECODE 语句后，变量 X 和 Y 的值将分别为 12.5 和 13.3；因此，它将打印：

X = 12.5 , Y = 13.3

使用带有内部文件的 read 语句来传输数据：

```
character (len=8) :: ch
real :: x, y
...
```

```
ch = "12.513.3"
read (ch, "(2F4.1)") x, y
```

以下是 encode 语句的示例：

```
INTEGER I, J, ISAVE, JSAVE
CHARACTER*8 ICH
ENCODE (8, 900, ICH) ISAVE, ' . ', JSAVE
WRITE (*, 910) 'NEG. ELEMENT, ROW, COL:', ICH
```

```
900 FORMAT (I3, A1, I3)
910 FORMAT (23A, 8A)
```

ENCODE 的第一个参数是要传输的字节数。此处为 8，表示两个四字节整数。第二个参数是格式标签，第三个参数是数据传输的接收者。典型的输出行将如下所示：

```
NEG. ELEMENT, ROW, COL:140,130
```

使用带有内部文件的 write 语句来传输数据。此处，之前使用 encode 语句的代码已被替换为写入内部文件的 write 语句。

```
integer :: i, j
character(len=4) :: ich(2)
write (ich(1), "(i3)") i
write (ich(2), "(i3)") j
write (*, "(a)") "Neg. element, row, col: " // &
    adjustr (ich(1)) // ", col: " // adjustr (ich(2))
```

#### 200. 将 BYTE 数据声明替换为适当的整数 kind。

非标准的 BYTE 数据类型可用于定义单字节整数。取而代之，请使用 selected_int_kind 内在函数为此类数据声明一个命名常量（参见规则 170）：

```
! old byte data type
BYTE INT_BYTE
! use instead
integer, parameter ::
    BYTE_INTEGER = selected_int_kind (2)
...
integer (kind=BYTE_INTEGER) :: int_byte





#### 201. 将结构体、记录、联合体和映射替换为派生类型.

STRUCTUREs 和 RECORDs，以及 UNIONs 和 MAPs，构成了一种非标准的数据结构形式，通过该形式可以按名称引用和操作异构数据类型。结构体和记录可以嵌套。典型的结构体可能如下所示：

```
C DEFINE STRUCTURE EMPLOYEE
    STRUCTURE /EMPLOYEE/
        CHARACTER*20 LASTNAME, FIRSTNAME
        INTEGER SSNUMBER
        LOGICAL SALARIED
    END STRUCTURE
    ...
C     ARRAY OF EMPLOYEES
    RECORD /EMPLOYEE/ EMPLOYEES(1000), WORKER
C
C     REFER TO EMPLOYEE LAST NAME
        I = 20
        WORKER = EMPLOYEES(I)
        WRITE (*, 100) NO.:, I, 'NAME: ', WORKER.LASTNAME
100     FORMAT (A, I5, A, A20)
```

应使用派生类型代替结构体：

```
type employee.t
    character(:), allocatable :: last_name , first_name
    integer :: ss_number
    logical :: salaried
end type employee.t
...
type (employee.t) :: employees(1000)
    i = 20
    write (*, "(A, I0, A)") 'no.: ', i, "name: ", &
        employees(i)%last_name
```

包含映射的联合体创建了一个特定的数据区域，如前所述，可以按名称引用。但是，联合体中的映射区域会相互“叠加”以节省存储。从这个意义上说，联合体很像等价。例如，在下面的示例中，分量 REAL.1 与 INT.1 叠加，REAL.2 与 INT.2 叠加：

```
STRUCTURE REALINT
    UNION
    MAP
        REAL REAL_1, REAL_2
    END MAP
    MAP
    MAP
        INTEGER INT_1, INT_2
END MAP
END UNION
END STRUCTURE
```

联合体没有直接的替代方案。在转换为标准派生类型时，一种可能性是简单地不重叠数据分量。第二种可能性是定义和使用扩展类型：

```
type realint_t
end type realint_t

type, extends(realint_t) :: realint_real_t
real :: real1, real2
end type realint_real_t

type, extends(realint_t) :: realint_int_t
integer :: integer1, integer2
end type realint_int_t
```

#### 202. 将整数指针替换为可分配数组.

整数指针是一种非标准技术，用于将数组基址设置为用户指定的内存区域。指针语句包含两部分数据：一个用于设置数组基址的“指针”名称，以及与之关联的“被指向”数组。

整数指针通常与非标准分配过程一起使用，仅为了提供动态内存分配能力。在许多情况下，可以修改代码以使用可分配数组，并配合 allocate 语句。例如，下面的示例使用了一个名为“MALLOC”的非标准分配器。在下面的声明中，PARRAY 是指针并包含一个整数地址；秩-1 数组 ARRAY 是被指向数组：

```
REAL ARRAY(1)
POINTER (PARRAY, ARRAY)
EXTERNAL MALLOC
INTEGER MALLOC
...
PARRAY = MALLOC (1234*4)
```

在现代 Fortran 中，应使用 Fortran 可分配数组：

```
real , allocatable :: array(:)
...
allocate (array(1234))
```

当需要 Fortran 标准之外的分配机制时，例如需要引用共享内存区域中的数据，内在模块 iso_c_binding 中的 c_f_pointer 内在子程序可能很有用（参见规则 177）。

## 附录 A

### 源代码

### A.1 Type_bound.demo

#### 清单 1.1: 程序 Type_bound.demo

```
module Pt2d.mod

! Purpose: Module for type Pt2d.t

implicit none
private
public :: operator (==)

type, public :: pt2d.t
   private
   real :: x = 0.0, y = 0.0
contains
   procedure :: Get.len => Comp.dist
   procedure :: Get.coord
   procedure :: Get.xy.coord.pair
   procedure :: Print.pt
   procedure :: Set => Set.coords

generic :: Get => Get.xy.coord.pair , Get.coord
generic :: Print => Print.pt
end type pt2d.t

! *Cmt=1- Argument parameter for calls to
! Get.coord,
type, public :: coord_spec.t
   integer :: coord
end type coord_spec.t

type (coord_spec.t), public, parameter :: &
   X.COORD = coord_spec.t (1), &
   Y.COORD = coord_spec.t (2)

interface operator (==)
   module procedure Coord.spec.eq
end interface

character(*), parameter :: &
MOD.HEAD = " Callee: Module pt2d.mod : ", FA = "(A)"
contains

function Coord.spec.eq (this, that) result (ret.eq1)
type (coord.spec.t), intent (in) :: this, that
logical :: ret.eq1

ret.eq1 = this%coord == that%coord
end function Coord.spec.eq

function Comp.dist (pt.1, pt.2) result (ret.val)
! *Cmnt-4: overridden for some instances in
! module pt3d.mod. See *Cmnt-5
class (pt2d.t), intent (in) :: pt.1, pt.2
real ( kind (pt.1%x) ) :: ret.val
real ( kind (pt.1%x) ) :: x.dist, y.dist

write ( *, FA) MOD.HEAD // "Comp.dist"
x.dist = pt.1%x - pt.2%x
y.dist = pt.1%y - pt.2%y
ret.val = sqrt ( (x.dist ** 2) + (y.dist ** 2))
end function Comp.dist

function Get.coord (this, mold) result (ret.val)
class (pt2d.t), intent (in) :: this
type (coord.spec.t), intent (in) :: mold
real ( kind (this%x) ) :: ret.val

write ( *, FA) MOD.HEAD // "Get.coord"

! *Cmnt-3 select case cannot be used with derived
! types. see *Cmnt-2 for alternative.
select case (mold%coord)
case (1)
ret.val = this%x
case (2)
ret.val = this%y
case default
ret.val = 0.0
end select
end function Get.coord

function Get.xy.coord.pair (this) result (ret.val)
class (pt2d.t), intent (in) :: this
real ( kind (this%x) ) :: ret.val(2)

write (*, FA) MOD.HEAD // "Get_xy_coord_pair"
ret.val = [this%x, this%y]
end function Get.xy.coord.pair

subroutine Print.pt (this)
class (pt2d.t), intent (in) :: this
write (*, FA, advance="no") MOD.HEAD // " Print.pt:"
write (*, "(2(A, G8.3))" " x: ", this%x, "y: ", &
this%y
end subroutine Print.pt

subroutine Set.coords (this , coords)
class (pt2d.t), intent (in out) :: this
real (kind (this%x)), intent (in) :: coords(:)
write (*, FA) MOD.HEAD // " Set.coords"
this%x = coords(1)
this%y = coords(2)
end subroutine Set.coords

end module Pt2d.mod
```

```
module Pt3d.mod
! Purpose: Module for type pt3d.t
use Pt2d_mod, only : coord_spec.t, pt2d.t, &
X.COORD, Y.COORD, operator (==)
implicit none
private

type, public, extends(pt2d.t) :: pt3d.t
private
real :: z = 0.0
contains
procedure :: Get.coord
procedure :: Get.len => Comp.dist
procedure :: Print.pt
procedure :: Set => Set.coords
end type pt3d.t

type (coord_spec.t), public, parameter :: &
Z.COORD = coord.spec.t (3)

character(*), parameter :: &
MOD.HEAD = "Callee: Module pt3d.mod: ", FA = "(A)"

contains

function Comp.dist (pt.1, pt.2) result (ret.val)
    ! *Cmnt-5: overrides some cases in module
    ! Pt2d.mod.
    ! See *Cmnt-4
    class (pt3d.t), intent (in) :: pt.1
    class (pt2d.t), intent (in) :: pt.2
    real ( kind (pt.1%z) ) :: ret.val
    real ( kind (pt.1%z) ) :: x.dist , y.dist , z.dist
    write (*, FA) MOD.HEAD // "Comp.dist"
    select type (pt.1)
    type is (pt3d.t)
    select type (pt.2)
    type is (pt3d.t)
    associate (pt1 => pt.1%pt2d.t, &
    pt2 => pt.2%pt2d.t)
    x.dist = pt1%Get (X.COORD) - pt2%Get (X.COORD)
    y.dist = pt1%Get (Y.COORD) - pt2%Get (Y.COORD)
    z.dist = pt.1%z - pt.2%z
    end associate
    end select
    end select
    ret.val = sqrt ((x.dist ** 2) + (y.dist ** 2) + &
    (z.dist ** 2))
    end function Comp.dist

function Get.coord (this, mold) result (ret.val)
    class (pt3d.t), intent (in) :: this
    type (coord_spec.t), intent (in) :: mold
    real ( kind (this%z) ) :: ret.val
    write (*, FA) MOD.HEAD // "Get.coord"
    select type (this)
    ! *Cmnt-2: alternative to select case. See *Cmnt-3
    type is (pt3d.t)
    if (mold == X.COORD .or. mold == Y.COORD) then
    associate (pt2d => this%pt2d.t)
    ret.val = pt2d%Get (mold)
    end associate
    else if (mold == Z.COORD) then
    ret.val = this%z
    end if
    end select
end function Get.coord

subroutine Print.pt (this)
    class (pt3d.t), intent (in) :: this

    write (*, FA) MOD.HEAD // " Print.pt"
    select type (this)
    type is (pt3d.t)
        associate (pt2d => this%pt2d.t)
            call pt2d%Print.pt ()
        end associate
    end select
end subroutine Print.pt

subroutine Set.coords (this, coords)
    class (pt3d.t), intent (in out) :: this
    real ( kind (this%z) ), intent (in) :: coords(:)

    write (*, FA) MOD.HEAD // " Set.coords"
    select type (this)
    type is (pt3d.t)
        associate (pt2d => this%pt2d.t)
            call pt2d%Set (coords)
            this%z = coords(3)
        end associate
    end select
end subroutine Set.coords

end module Pt3d.mod
```

```
program Type.bound.demo
    use Pt2d.mod, only : pt2d_t, Y_COORD
    use Pt3d.mod, only : pt3d_t, Z_COORD
    implicit none

    type (pt2d_t), target :: pt_2d
    type (pt3d_t), target :: pt_3d
    class (pt2d_t), pointer :: poly_pntr
    class (pt2d_t), allocatable :: poly_alloc_var

    integer :: alloc_stat
    real, allocatable :: point_pair(:)
    real :: coordinate_value
```





character (*), parameter :: FA = "(A)", &
FG14_BLANK = "(A, 2G14.7, /, A)"

! 第1部分：继承

call pt_2d%Set ( [1.0, 2.0] )
point_pair = pt_2d%Get ()
write (*, FG14_BLANK) &
"Result: point_pair (pt_2d) x/y: ", point_pair, ""

call pt_3d%Set ( [11.0, 12.0, 13.0] )

! *Cmnt-8：泛型调用。
point_pair = pt_3d%Get ()
write (*, FG14_BLANK) &
"Result: point_pair (pt_2d) x/y: ", point_pair, ""

coordinate_value = pt_2d%Get (Y_COORD)
write (*, FG14_BLANK) &
"Result: coordinate_value", coordinate_value, ""
coordinate_value = pt_2d%Get (Z_COORD)
write (*, FG14_BLANK) &
"Result: coordinate_value", coordinate_value, ""

coordinate_value = pt_3d%Get (Y_COORD)
write (*, FG14_BLANK) &
"Result: coordinate_value", coordinate_value, ""
coordinate_value = pt_3d%Get (Z_COORD)
write (*, FG14_BLANK) &
"Result: coordinate_value", coordinate_value, ""
coordinate_value = pt_3d%pt_2d%Get (Y_COORD)
write (*, FG14_BLANK) &
"Result: coordinate_value", coordinate_value, ""

! 第II部分：多态

poly_pntr => pt_2d
call poly_pntr%Print
write (*, FA) ""
nullify (poly_pntr)

poly_pntr => pt_3d
call poly_pntr%Print
write (*, FA) ""
nullify (poly_pntr)

! *Cmnt-6：基于源的分配

allocate ( poly_alloc_var , source=pt_2d , &
   stat=alloc_stat )
if ( alloc_stat /= 0 ) then
   stop "allocation problem"
else
   call poly_alloc_var%Print
   write ( *, FA ) ""
   deallocate ( poly_alloc_var , stat=alloc_stat )
   if ( alloc_stat /= 0 ) &
      stop "deallocation problem, Demo "
end if

! *Cmnt-7：基于源的分配
allocate ( poly_alloc_var , source=pt_3d , &
   stat=alloc_stat )
if ( alloc_stat /= 0 ) then
   stop "allocation problem"
else
   call poly_alloc_var%Print
   write ( *, FA ) ""
   deallocate ( poly_alloc_var , stat=alloc_stat )
   if ( alloc_stat /= 0 ) &
      stop "deallocation problem, Demo "
end if
end program Type_bound_demo

### A.2 Unlimited.demo

#### 清单 1.2: 程序 Unlimited.demo

module Base_object_mod
! 目的：定义一个抽象类型的模块，该
! 每个派生类型都从中扩展。
implicit none
private
type, abstract , public :: base_object_t
   contains
   procedure ( Print_type ), deferred :: Print
end type base_object_t
abstract interface
   subroutine Print_type (this)

import :: base_object_t
class (base_object_t), intent (in) :: this
end subroutine Print_type
end interface
end module Base_object_mod

module Base_node_mod
use Base_object_mod, only : base_object_t
implicit none
private

type, extends (base_object_t), public :: base_node_t
! *Cmnt-2：无限多态实体
class (*), allocatable :: object
type (base_node_t), pointer :: next_node => null ()
contains
procedure :: Get => Get_object
procedure :: Print => Print_object
procedure :: Put => Put_object
end type base_node_t
contains

subroutine Get_object (this, object)
! 目的：检索对象组件。

class (base_node_t), intent (in) :: this
class (*), intent (out), allocatable :: object
integer :: alloc_stat

allocate (object, source=this%object, &
stat=alloc_stat)
end subroutine Get_object

subroutine Print_object (this)
use Base_object_mod, only : base_object_t
class (base_node_t), intent (in) :: this

! 不能使用可分配的延长字符类型
! 因为文本用于内部写入
! （参见 *Cmnt-4）
character (80) :: text
character (*), parameter :: FA = "(A)"
logical :: print_txt

! 需要 obj，因为 this%object 是一个组件
! 而不是变量
! *Cmnt-5：同时选择派生类型和内在类型
print_txt = .true.
select type (obj => this%object)
class is (base_object_t)
call obj%Print
print_txt = .false.
! 标准要求的不是所有内在类型都
! 列出
type is (real)
! *Cmnt-4：向固定长度
! 字符变量 text 进行内部写入。
write (text, "(A, F0.8)") "real: ", obj
type is (integer)
write (text, "(A, I0)") "integer: ", obj
type is (complex)
write (text, "(A, 2(F0.8, 1x))") "complex: ", obj
type is (character(*))
write (text, "(A)") "character: "// trim(obj)
class default
write (text, FA) "indeterminate type"
end select
if (print_txt) write (*, FA) trim (text)
end subroutine Print_object

subroutine Put_object (this, object)
class (base_node_t), intent (in out) :: this
class (*), intent (in) :: object
integer :: alloc_stat
! *Cmnt-3：Fortran 2008：this%object = object
allocate (this%object, source=object, &
stat=alloc_stat)
end subroutine Put_object

end module Base_node_mod

module Base_stack_mod
! 目的：一个栈数据结构。
! 注意
! ======
! 作为单链表实现。

! 组件 top 是列表的开头。
! 组件 bottom 是列表的末尾。
! 项目被压入和弹出栈顶
! 栈。

use Base_node_mod, only : base_node_t
use Base_object_mod, only : base_object_t

implicit none
private
public :: BASE_OP_SUCCESS

type, public, extends (base_object_t) :: base_stack_t
private
integer :: number_of_nodes = 0
character (:), allocatable :: name
type (base_node_t), pointer :: top => null (), &
bottom => null ()
contains
procedure :: Count_stack_no
procedure :: Count_stack_str
procedure :: Empty => Empty_stack
procedure :: Get => Get_stack
procedure :: Pop => Pop_stack
procedure :: Print => Print_stack
procedure :: Print_stack_status
procedure :: Push => Push_stack
generic :: Count => Count_stack_no, Count_stack_str
final :: Destroy
end type base_stack_t

enum, bind(C)
enumerator :: BASE_OP_SUCCESS = 0, BASE_OP_FAIL, &
BASE_ALLOC_ERROR, BASE_BAD_DATA
end enum

character (*), parameter :: FA = "(A)", &
F_TXT_BLANK = "(A, /, A)"

contains
function Count_stack_no (this , mold)
result (ret_no_of_nodes)
class (base_stack_t), intent (in) :: this
integer, intent (in) :: mold
integer :: ret_no_of_nodes

ret_no_of_nodes = this%number_of_nodes

end function Count_stack_no

function Count_stack_str (this, mold) result (ret_str)
    class (base_stack_t), intent (in) :: this
    character, intent (in) :: mold
    character (:), allocatable :: ret_str

    character (len=80) :: local_str
    write (local_str, "(I10)") this%Count(1)
    ret_str = trim (local_str)
end function Count_stack_str

subroutine Destroy (this)

    ! *Cmnt-1：终结器，使用递归。

    type (base_stack_t), intent (in out) :: this

    type (base_node_t), pointer :: traverse_ptr
    integer :: call_stat

    call_stat = BASE_OP_SUCCESS

    if (.not. this%Empty()) then

        ! 启动节点的递归销毁
        traverse_ptr => this%top
        call Destroy_worker (traverse_ptr, call_stat)

    else
        write (*, F_TXT_BLANK) "Stack is empty.", ""
    end if

    ! 清理

    if (call_stat == BASE_OP_SUCCESS) then
        this%number_of_nodes = 0
        nullify (this%top)
        nullify (this%bottom)
    end if

contains

recursive subroutine Destroy_worker (current_ptr, &
    return_stat)

    ! 注意 return_stat 是 intent (in out)，以
    ! 允许保留任何调用中的失败。

    type (base_node_t), intent (in out), pointer :: &
    current_ptr

integer, intent (in out) :: return_stat
integer :: dealloc_stat
logical :: last_node

! 递归调用到栈底
if (associated (current_ptr%next_node)) then
   last_node = .false.
   call Destroy_worker (current_ptr%next_node, &
                        return_stat)
else

! 释放栈底
last_node = .true.
deallocate (current_ptr, stat=dealloc_stat)
if (dealloc_stat /= 0) then
   return_stat = BASE_ALLOC_ERROR
else
   return_stat = BASE_OP_SUCCESS
end if
end if

! 在递归调用回退时释放
if (.not. last_node) then
   deallocate (current_ptr, stat=dealloc_stat)
   if (dealloc_stat /= 0) then
      return_stat = BASE_ALLOC_ERROR
   else
      return_stat = BASE_OP_SUCCESS
   end if
end if
end subroutine Destroy_worker
end subroutine Destroy

function Empty_stack (this) result (return_value)
   class (base_stack_t), intent (in) :: this
   logical :: return_value

return_value = .not. associated (this%top)
end function Empty_stack

subroutine Get_stack (this, object)

! 目的：返回列表中的第一个项目（不是节点），
! 而不删除它。

class (base_stack_t), intent (in) :: this
class (*), intent (out), allocatable :: object





```
if (.not. this%Empty()) then
   call this%top%Get(object)
else
   write (*, F_TEXT_BLANK) " Stack is empty", ""
end if
end subroutine Get_stack
```

```
subroutine Pop_stack (this, return.object, &
   return_stat)

! Purpose: Get the top of the stack and remove it.

class (base_stack_t), intent (in out) :: this
class (*), intent (out), allocatable :: &
   return.object
integer, intent (out) :: return.stat

integer :: alloc_stat

type (base_node_t), pointer :: node_ptr

return.stat = BASE_OP.SUCCESS
stack_status: if (.not. this%Empty()) then

   ! Get the object. Reassociate top pointer and
   ! deallocate. Decrement node count.
   call this%top%Get(return.object)
   node_ptr => this%top%next_node
   deallocate (this%top, stat=alloc_stat)
   if (alloc_stat == 0) then
      this%top => node_ptr
      this%number_of_nodes = this%number_of_nodes - 1
   else
      return.stat = BASE_ALLOC.ERROR
   end if
else
   write (*, F_TEXT_BLANK) " Stack is empty.", ""
end if stack_status
end subroutine Pop_stack
```

```
subroutine Print_stack (this)
class (Base_stack_t), intent (in) :: this
type (base_node_t), pointer :: traverse.ptr

integer, parameter :: NODE.CHAR.WID = 15

character (len=NODE.CHAR.WID) :: node.num

integer :: i_nod

call this%Print_stack_status
stack_status: if (.not. this%Empty()) then
   traverse_ptr => this%top
   i_nod = 0
   do
      i_nod = i_nod + 1
      write (node.num, "(A, I0)") "Node ", i_nod
      write (*, FA) trim (node.num) // " "
      call traverse_ptr%Print
      traverse_ptr => traverse_ptr%next_node
      if (associated (traverse_ptr, this%bottom)) then
         write (node.num, "(A, I0)") "Node ", &
            i_nod + 1
         write (*, FA) trim (node.num) // " "
         call traverse_ptr%Print
         exit
      end if
   end do
else stack_status
   write (*, F_TEXT_BLANK) "Stack is empty", ","
end if stack_status
end subroutine Print_stack

subroutine Print_stack_status (this)
   class (base_stack_t), intent (in) :: this
   character (80) :: text

   write (*, F_TEXT_BLANK) "Stack status", "============"
   if (this%Empty()) then
      write (text, FA) "Stack is empty"
   else
      write (text, "(A)") " The stack has " // &
         this%Count(1) // " nodes."
   end if

   write (*, F_TEXT_BLANK) trim (text), ""
end subroutine Print_stack_status

subroutine Push_stack (this, object, return_stat)
   class (base_stack_t), intent (in out) :: this
   class (*), intent (in) :: object
   integer, intent (out) :: return_stat

   integer :: alloc_stat, call_stat
   type (base_node_t), pointer :: node_ptr

   call_stat = 0
   return_stat = BASE_OP.SUCCESS
   if (this%Empty()) then
      ! Empty stack, use top.
      allocate (base_node_t :: this%top, &
         stat=alloc_stat)
      if (alloc_stat == 0) then
         this%bottom => this%top
         nullify (this%bottom%next_node)
         call this%top%Put(object)
         call this%top%Print()
      else
         return_stat = BASE_ALLOC.ERROR
      end if
   else
      ! use temporary storage node.
      allocate (base_node_t :: node_ptr, &
         stat=alloc_stat)
      if (alloc_stat == 0) then
         call node_ptr%Put(object)
         node_ptr%next_node => this%top
         this%top => node_ptr
         nullify (this%bottom%next_node)
         call this%top%Print()
      else
         return_stat = BASE_ALLOC.ERROR
      end if
   end if
   ! Increment number of nodes.
   if (return_stat == BASE_OP.SUCCESS) &
      this%number_of_nodes = this%number_of_nodes + 1
end subroutine Push_stack
end module Base_stack_mod
```

```
module Key_mod
use Base_object_mod, only : base_object_t
implicit none
private

type, public, extends(base_object_t) :: key_t
   integer :: key = 0
   character (:), allocatable :: key_name
contains
   procedure :: Print => Print_key_t
end type key_t

character (*), parameter :: FA = "(A)", &
   F_TEXT_BLANK = "(A, /, A)"

contains

subroutine Print_key_t (this)
class (key_t), intent (in) :: this
character (80) :: text

write (*, F_TEXT_BLANK) "key_t", "======="
write (*, "(A, I0)") "key: ", this%key
if (allocated (this%key_name)) then
   write (text, FA) "key-name: " // &
      trim (this%key_name)
else
   write (text, FA) "key-name: unassigned"
end if
write (*, F_TEXT_BLANK) trim (text), ""
end subroutine Print_key_t
end module Key_mod
```

```
module Simple_mod
use Base_object_mod, only : base_object_t
implicit none
private

type, public, extends(base_object_t) :: simple_t
   real :: real_comp = 0.0
   integer :: integer_comp = 0
contains
   procedure :: Print => Print_simple_t
end type simple_t

character (*), parameter :: FA = "(A)", &
   F_TEXT_BLANK = "(A, /, A)"

contains

subroutine Print_simple_t (this)
class (simple_t), intent (in) :: this
character (80) :: text

write (*, F_TEXT_BLANK) "simple_t", "========"
write (text, "(A, T16, F0.8)") "real_comp: ", &
   this%real_comp
write (*, FA) trim (text)
write (text, "(A, T16, I0)") "integer_comp: ", &
   this%integer_comp
write (*, F_TEXT_BLANK) trim (text), ""
end subroutine Print_simple_t
end module Simple_mod
```

```
! Main program

program Unlimited_demo
use Base_object_mod, only : base_object_t
use Base_stack_mod, only : base_stack_t
use Key_mod, only : key_t
use Simple_mod, only : simple_t
implicit none

type (simple_t) :: simple
type (key_t) :: key
type (base_stack_t) :: stack
integer :: call_stat, i_node, integer_value
real :: real_value
complex :: cmplx_val
class (*), allocatable :: object
character (80) :: text
character (len=:), allocatable :: char_string

integer_value = 23
real_value = 14.5
cmplx_val = cmplx(10.5, -8.1)
char_string = "hello world"
call stack%Push(simple, call_stat)
call stack%Push(integer_value, call_stat)
call stack%Push(key, call_stat)
call stack%Push(real_value, call_stat)
call stack%Push(char_string, call_stat)
call stack%Push(cmplx_val, call_stat)
call stack%Print

do i_node = 1, stack%Count(1)
   call stack%Pop(object, call_stat)
   call Print_obj(object)
end do
call stack%Print_stack_status
contains

subroutine Print_obj (obj)
class (*), intent (in), allocatable :: obj

character (*), parameter :: FA = "(A)", &
   F_TEXT_BLANK = "(A, /, A)"
logical :: print_txt

print_txt = .true.
select type (obj)
class is (base_object_t)
   call obj%Print
   print_txt = .false.

type is (real)
   write (text, "(A, F0.8)") "real: ", obj
type is (integer)
   write (text, "(A, I0)") "integer: ", obj
type is (complex)
   write (text, "(A, 2(F0.8, 1x))") "complex: ", obj
type is (character(*))
   write (text, FA) "character: "// trim (obj)
class default
   write (text, FA) "Indeterminate type"

end select
if (.print_txt) write (*, F_TEXT_BLANK) trim (text), &
   ""
end subroutine Print_obj
end program Unlimited_demo
```

```
simple_t
========
real_comp: .00000000
integer_comp: 0

integer: 23
key_t
===
key: 0
key_name: unassigned

real: 14.50000000
character: hello world
complex: 10.50000000 -8.10000038
Stack status
============
```

```
The stack has 6 nodes.
```

```
Node 1:
complex: 10.5000000 -8.10000038
Node 2:
character: hello world
Node 3:
real: 14.5000000
Node 4:
key_t
=======
key: 0
key_name: unassigned
Node 5:
integer: 23
Node 6:
simple_t
=======
real_comp: .00000000
integer_comp: 0
complex: 10.5000000 -8.10000038
character: hello world
real: 14.5000000
key_t
key: 0
key_name: unassigned
integer: 23
simple_t
=======
real_comp: .00000000
integer_comp: 0
```

### 栈状态

栈为空

## 附录 B 规则列表

本附录为用户提供了本书中包含的所有准则的完整列表。它们按出现顺序列出，并按章节分组。每条规则所在的页码在规则后的括号中给出。

### 第 2 章 一般原则

- 1. 编写对读者和编译器都清晰的程序。(3)
- 2. 编写可以高效测试的程序。(4)
- 3. 编写可以适应不同问题规模的程序。(5)
- 4. 编写可重用的代码。(6)
- 5. 记录所有代码更改，保留所有代码修订的历史记录。(6)

### 第 3 章 格式约定

- 6. 始终使用自由源代码格式。(9)
- 7. 采用并使用一致的大小写规则。(10)
    - 7.1 全程使用小写。(11)
    - 7.2 将所有用户编写的过程名大写。(11)
    - 7.3 所有命名常数均使用大写字母。(12)
    - 7.4 所有数据实体的名称均以小写字母开头。(12)
- 8. 缩进代码时使用一致的空格数。(13)
- 9. 每次数据作用域变化时，增加源代码的缩进。(13)
- 10. 缩进所有控制结构内的代码语句块。(14)
- 11. 缩进命名结构后的所有代码，使名称突出。(15)
- 12. 考虑对块结构使用一种缩进，对语句续行使用另一种缩进。(15)





- 13. 主要文档块左对齐；缩进与其描述的代码相同，或多缩进一级。(16)

- 14. 在关键字中使用所有可选空白。(17)

- 15. 对齐相似代码。(17)

- 16. 考虑使用空白来区分子程序调用中用于括起参数列表的圆括号与用于括起数组索引列表的圆括号。(19)

- 17. 在所有逗号后放置一个空格。(19)

- 18. 不要使用"硬"制表符。(20)

- 19. 考虑使用前导&符号标记续行。(20)

- 20. 将每个程序语句放在其自身的行上。(21)

- 21. 一般来说，避免在包含源代码的行末尾放置注释。(21)

- 22. 使用符号关系运算符，<, <=, /=, ==, >=, >。(22)

- 23. 对于数组构造函数，使用在Fortran 2003中引入的方括号表示法，[ ]。(22)

- 24. 浮点数字面量常数的小数点两侧至少各写一位数字。(23)

### 第4章 命名规范

- 25. 对作用域为全局的数据对象使用详细名称，对作用域为模块的使用不太详细的名称，对作用域为单个过程的使用简单但清晰的名称。(24)

- 26. 使用动词命名用户编写的过程。(24)

- 27. 在整个程序中使用一组一致的动词来命名常见过程。(25)

- 27.1 使用动词“设置”或“放置”以及动词“获取”后跟组件名称来命名访问器过程。(25)

- 27.2 使用常用动词 - "Next"、"Previous"、"Pop"、"Push" 等 - 来命名遍历数据结构的过程。(26)

- 27.3 对所有最终过程使用相同的动词，后跟派生类型的名称。(26)

- 27.4. 使用诸如“是”或“具有”之类的动词命名返回逻辑结果的函数。(26)

- 28. 为所有模块名称添加标识标记。(27)

- 29. 为所有派生类型名称添加标识标记。(28)

- 30. 考虑为所有指针添加标识标记。(29)

- 31. 使用复数名词来区分数组和标量。(30)

- 32. 在定义派生类型的模块中，对所有类型绑定过程和过程指针组件中的传递参数以及所有模块过程中的该类型虚拟参数，使用名称"this"或名称"self"。(30)

- 33. 建立逻辑命名常数对，在这样做能澄清代码的情况下替换 .true. 和 .false. 的值。(31)

- 34. 考虑在整个程序中使用唯一名称或有限数量的名称作为函数返回值的名称。(32)

- 35. 对表示公认数学、科学和工程术语的变量使用常用名称。拼写出其符号不属于Fortran字符集的量的名称。(33)

- 36. 考虑将所有do、索引和下标变量的名称以字母"i"至"n"开头。(33)

- 37. 为所有可执行构造块命名，名称描述构造的目的。(34)

- 38. 在end语句上始终使用可选名称。(35)

- 39. 大量使用associate构造。(35)

### 第5章 文档规范

- 40. 编写自文档化代码。(38)

- 41. 在代码中添加注释，以便其他程序员理解其目的。尤其重要的是解释源代码本身无法读取的内容。(39)

- 42. 始终使文档与代码保持同步。(41)

- 43. 为每个程序单元编写文档块。(41)

### 第6章 编程原则

- 44. 始终编写符合标准的代码。(44)

- 45. 不要依赖更改代码语义的编译器开关。(44)

- 46. 以固定且一致的方式对模块中的语句进行排序。(44)

- 47. 将需要全局可访问性的数据对象放在模块中。(46)

- 48. 在所有模块的说明部分中包含默认private语句。按需为模块实体提供public或只读访问权限。(47)

- 49. 在use语句中使用only选项。(49)

- 50. 指示所有虚拟参数的意图。(50)

- 51. 在函数中，将所有虚拟参数的意图指定为intent (in)。(53)

- 52. 尽可能编写过程，使其可以加上pure前缀。(56)

- 53. 指定带有intent (out)属性的派生类型虚拟参数时要谨慎。(57)

- 54. 适当时，将value属性分配给虚拟参数，以允许其值更改而不影响实际参数的值。(60)

- 55. 注意关于同时具有pointer或target属性的参数的特定标准规范。(62)

- 56. 注意关于具有target属性的参数的特定标准规范；不要依赖与具有此属性的虚拟参数关联的指针来保留其值或关联状态。(69)

- 57. 始终按以下顺序放置子程序参数：传递参数、intent (in out)参数、intent (in)参数、intent (out)参数、可选参数。(74)

- 58. 为所有具有可选属性的虚拟参数分配默认值。(77)

- 59. 通过将参数放在派生类型中来减少长参数列表。(78)

- 60. 在所有子程序调用中，对所有可选参数使用形式 dummy-argument-name = actual-argument-name。(79)

- 61. 在子程序中使用假定形状数组作为虚拟数组参数。(80)

- 62. 使用假定长度或延迟长度可分配字符虚拟参数。(82)

- 63. 在过程开始时提供简单的运行时参数检查。(82)

- 64. 创建私有“参数参数”类型以更好地在编译时检查有效值。(85)

- 65. 编写递归过程，使其有开头、中间和结尾。(86)

- 66. 使用递归来简化局部作用域数据。(87)

- 67. 尽可能利用尾递归。(89)

- 68. 编写避免副作用的代码。(90)

- 69. 将初始化与计算分开以保持计算纯度。(91)

- 70. 通过参数列表返回结果时，使用子程序而不是函数。(94)

- 71. 避免意外别名。(94)

### 第7章 编程规范

- 72. 声明所有变量。为强制执行此规则，始终在所有程序单元中包含语句 implicit none。(98)

- 73. 在声明数据对象的同一语句上分配数据对象属性。(99)

- 74. 使用内在函数null将所有指针初始化为初始关联状态为disassociated。(99)

- 75. 除非必要，否则不要在声明中初始化变量。(100)

- 76. 声明内在类型character的命名常量时，使用假定长度字符表示法。(101)

- 77. 使用命名常量代替“魔术数字”，并经常使用字符串。(101)

- 78. 使用已知精确值设置数学常数。(102)

- 79. 尽可能使用可分配变量而非数据指针。(103)

- 80. 尽可能使用可分配延迟长度字符串。(111)

- 81. 使用带有可分配组件的派生类型创建简单数据结构。(113)

- 82. 使用指针创建动态数据结构。(115)

- 83. 使用指针访问数组节并形成嵌套派生类型组件的数组。(115)

- 84. 当需要保持实际参数的数组边界时，使用指向数组的指针作为虚拟参数。(116)

- 85. 如有需要，通过定义带有单个组件的补充派生类型来创建指针数组。(117)

- 86. 避免将intent (out)属性分配给包含指针组件的派生类型虚拟参数。(117)

- 87. 不要使用定义的赋值进行指针赋值。(119)

- 88. 在包含可分配组件的派生类型层次结构中，从父类型的组件开始分配并逐层进行；按逆序释放。(120)

- 89. 建立跟踪指针目标所有者的约定。(123)

- 90. 使用过程指针调用具有相同接口的不同子程序。(125)

- 91. 尽可能且适当时，在转换类型时将内在函数kind与内在转换函数int、real和cmplx结合使用。(128)

- 92. 使用内在函数lbound和ubound来确定使用do构造进行的迭代的下限和上限，以及使用forall和where语句及forall和where构造完成的数组赋值的下限和上限。(131)

- 93. 初始化秩为2或更大的数组时，使用内在函数shape和reshape。(132)





- 94. 在指定子程序虚拟参数和函数结果的kind时，利用Fortran知道数据类型kind的事实。(132)

- 95. 在所有allocate和deallocate语句中始终包含stat = 选项；始终检查其值。(133)

- 96. 在分配或释放可分配实体之前，使用allocated内置函数检查其状态。(134)

- 97. 编写所有对秩为2或更高数组进行索引的循环，使最内层（第一）秩先变化，然后是下一层更内层的循环，以此类推。(134)

- 98. 尽可能将contiguous属性赋给假形数组和数组指针以提高性能。(135)

- 99. 对构成if构造中标量逻辑表达式的所有逻辑测试进行编码，使它们始终能够成功执行。(136)

- 100. 使用单遍循环以避免深层嵌套构造。(136)

- 101. 为保证可移植性，使用词法比较函数ll、le、lge和lgt来比较字符串。(138)

### Chapter 8. Input and Output

- 102. 使用内置模块iso_fortran_env中的命名常量。(140)

- 103. 将单元号作为资源进行管理。(141)

- 104. 在所有输入/输出语句中使用可选的iostat = 说明符，以验证操作是否成功并控制程序流程。(143)

- 105. 对所有数据文件使用open和close语句。(144)

- 106. 使用inquire语句计算直接访问记录长度。(145)

- 107. 读写数组时，仅在需要更改默认存储顺序时才使用隐含循环。(146)

- 108. 写入和读回数据文件时使用相同的格式和I/O列表。(146)

- 109. 在每个数据传输语句中仅读写单个数据记录。(147)

- 110. 为每个派生类型编写I/O例程时，考虑使用定义的派生类型I/O。(148)

- 111. 考虑使用异步I/O以提高数据传输速度。(150)

- 112. 对人类可读文件使用格式化I/O。(155)

- 113. 对常用格式说明使用命名字符常量。(156)

- 114. 对不常用格式说明，直接在I/O语句中使用字符字面量。(157)

- 115. 使用内部read和write语句在字符串和数值项之间进行转换。(157)

- 116. 尽可能使用格式回退以简化格式语句。(159)

- 117. 当需要保持完全数值精度时，使用非格式化I/O。(160)

- 118. 发出有意义的错误消息。(163)

- 119. 对错误终止使用有意义的stop语句。(163)

### Chapter 9. Packaging Conventions

- 120. 将每个程序单元放在单独的文件中。(165)

- 121. 尽可能使用模块名、类型名、子程序名或程序名作为文件名。(165)

- 122. 将所有用户定义外部过程的接口块分组到一个或多个模块中。在引用这些外部过程的所有过程中使用这些模块。(165)

- 123. 将外部过程虚拟参数的声明放在单独的文件中，然后使用include行将其包含在包含该过程的文件及其每个包含其接口块的文件中。(167)

- 124. 使用子模块将模块过程的接口与其实现分离。仅在父模块中指定接口。(168)

### Chapter 10. Generic Programming

- 125. 使用参数化派生类型创建泛型代码。(172)

- 126. 为相关特定过程创建泛型名称。(173)

- 127. 使用可选参数以避免复制。(176)

- 128. 使用元素过程创建与秩无关的代码。(177)

- 129. 对函数返回值使用result子句。(178)

- 130. 使用内置函数的泛型形式。(179)

- 131. 使用预处理器通过CoCo自动生成泛型代码。(180)

- 132. 使用预处理器通过C语言预处理器自动生成泛型代码。(180)

### Chapter 11. Object Orientation

- 133. 在其自身模块中定义每个派生类型，并包含其类型特定过程。(184)

- 134. 为每个派生类型使用唯一名称。(185)

- 135. 将派生类型中不需要用于计算密集型计算的任何数据组件声明为private。使用类型绑定访问器过程提供对其已如此声明的组件的访问。(186)

- 136. 尽可能在派生类型定义中初始化其组件。始终将指针组件初始化为null()。(189)

- 137. 在参数化派生类型的定义中初始化所有派生类型参数。(190)

- 138. 在结构构造函数中始终使用关键字。(191)

- 139. 在声明参数化派生类型以及使用结构构造函数初始化它们时，始终使用关键字指定类型参数的值。(193)

- 140. 对于需要大量初始化的派生类型，考虑使用用户定义的结构构造函数。(193)

- 141. 对于需要大量初始化的派生类型，考虑使用定义的赋值。(195)

- 142. 编写类型绑定过程以实现继承和多态。(197)

- 143. 为执行类似任务但具有不同虚拟参数的类型绑定过程创建泛型说明。(200)

- 144. 使用过程指针组件调用具有相同接口的不同子程序。(201)

- 145. 为调试目的，为每个派生类型编写一个打印其组件的类型绑定过程。(204)

- 146. 为定义的赋值编写类型绑定子程序。(204)

- 147. 为所有具有指针组件或在不再存在时需要特殊处理的派生类型提供终止子程序。(205)

- 148. 了解发生终止的情况。(207)

- 149. 对Has-A关系使用类型包含，对Is-A关系使用类型扩展。(208)

- 150. 为应用程序提供抽象基对象类型。(210)

- 151. 为应用程序提供具体基对象类型。(211)

- 152. 不要混淆派生数据类型（关键字type）的含义与多态变量（关键字class）的含义。(213)

- 153. 使用源分配来分配多态变量。(213)

- 154. 利用继承和多态虚拟参数编写泛型代码。(214)

- 155. 使用select type构造动态将多态数据对象分派到相应的类型绑定过程。(214)

- 156. 使用无限多态变量创建包含异构数据类型的数据结构。(215)

### Chapter 12. Parallel Processing

- 157. 在重写程序以进行并行处理之前，先调优程序，使其作为在单处理器上运行的单线程程序正确且尽可能快速高效地运行。(217)

- 158. 估计使用并行编程方法可以实现的性能改进。(217)

- 159. 确定应用程序将运行的硬件配置。(219)

- 160. 使用Fortran内置数据并行性替换可并行执行的简单循环。(221)

- 161. 使用OpenMP API创建并行执行的代码段。(228)

- 162. 对所有并行区域使用default (none)。(231)

- 163. 尽量减少共享变量的锁定和使用，以获得最佳可扩展性。(231)

- 164. 使用MPI创建并行执行的多指令多数据程序。(233)

- 165. 编写MPI通信子模块以根据应用程序定制其用法。(238)

- 166. 尽量减少通信和屏障的使用。(241)

- 167. 避免条件性使用同步。(242)

- 168. 使用do concurrent语句编写并行执行的循环。(242)

- 169. 使用共享数组编写并行执行的程序。(243)

### Chapter 13. Data Types, Numerical Operations, and Floating-Point Numbers

- 170. 基于应用程序数值要求，并使用Fortran内置函数如*选择整数kind*和*选择实数kind*，建立一组与所需kind类型参数对应的整数命名常量。将它们全部放在一个模块中，并在程序数据对象的定义中使用这些常量。(248)

- 171. 永远不要编写依赖于浮点相等性的代码。(250)

- 172. 编写以减少舍入误差的方式执行浮点运算的代码。(251)

- 173. 避免执行涉及数量级相差悬殊的数字的浮点运算。(253)

- 174. 使用内置模块*IEEE异常*、*IEEE算术*和*IEEE特性*的功能来捕获浮点异常。(253)

- 175. 使用高级位操作。(258)

- 176. 避免不需要的数据转换问题。(259)





### 第 14 章。C 互操作性

- 177. 使用 Fortran 的 C 互操作性功能与 C 程序交互。 (262)
- 178. 将 Fortran 字符参数作为长度为 1、末尾元素为 C.CHAR.NULL 的字符数组传递给 C。 (267)
- 179. 使用 C 互操作性时，按值传递标量参数。 (268)
- 180. 在设计阶段消除潜在的“缓冲区溢出”问题。 (269)
- 181. 在 C++ 文件中使用 extern “C” 以允许与 Fortran 互操作。 (269)
- 182. 不要通过 Fortran 过程抛出 C++ 异常。 (270)

## 第 15 章。更新旧程序

- 183. 用模块替换公用块。 (271)
- 184. 删除块数据程序单元。使用与模块作用域数据一起的初始化器。 (273)
- 185. 用可共享数据作用域的独立模块过程替换多入口点过程。 (273)
- 186. 用结构化代码替换备用返回。 (275)
- 187. 用 CASE 或块 IF 构造替换带语句的算术 IF。 (277)
- 188. 用 CASE 构造替换计算 GOTO 语句。 (277)
- 189. 用结构化构造替换赋值 GOTO。 (278)
- 190. 用内部过程替换语句函数。 (280)
- 191. 用普通 I/O 和 STOP 语句替换 PAUSE 语句。 (280)
- 192. 使用字符（长度选择器）形式声明所有字符变量、数组和命名常量。 (281)
- 193. 用种类规范替换双精度或任何其他显式指定存储大小的类型声明。 (281)
- 194. 不要使用实型或双精度变量。 (281)
- 195. 用字符数据类型替换 Hollerith 常量。 (282)
- 196. 用带引号的字符串替换 Hollerith、H 编辑描述符。 (283)
- 197. 不要从其块外部分支到 END IF 语句。 (283)
- 198. 用块版本替换非块 DO 构造。 (283)
- 199. 使用内部文件的 READ 和 WRITE 语句替换所有 DECODE 和 ENCODE 语句。 (284)
- 200. 用适当的整型种类替换 BYTE 数据声明。 (285)
- 201. 用派生类型替换结构、记录、联合和映射。 (286)
- 202. 用可分配数组替换整型指针。 (287)

## 参考文献

- [1] Adams, Jeanne C., Walter S. Brainerd, Richard A. Hendrickson, Richard E. Maine, Jeanne T. Martin, and Brian T. Smith. *Fortran 2003 手册：完整语法、特性与过程*. Springer, 2009.
- [2] Adams, Jeanne C., Walter S. Brainerd, Jeanne T. Martin, Brian T. Smith, and Jerrold L. Wagener. *Fortran 95 手册：完整 ISO/ANSI 参考*. Cambridge, MA: The MIT Press, 1997.
- [3] Adams, Jeanne C., Walter S. Brainerd, Jeanne T. Martin, Brian T. Smith, and Jerrold L. Wagener. *Fortran 90 手册：完整 ISO/ANSI 参考*. New York: Intertext Publications, The McGraw Hill Book Company, 1992.
- [4] Akin, Ed. *通过 Fortran 90/95 进行面向对象编程*. Cambridge, United Kingdom: Cambridge University Press, 2003.
- [5] Anderson, E., Z. Bai, C. Bischof, J. Demmel, J. Dongarra, J. Du Croz, A. Greenbaum, S. Hammarling, A. McKenney, S. Ostrouchov, and D. Sorensen. *LAPACK 用户指南*. 第 2 版. Philadelphia: Society for Industrial and Applied Mathematics, 1995.
- [6] Amdahl, Gene. “实现大规模计算能力的单处理器方法的有效性.” AFIPS Conference Proceedings, no. 30 (1967): 483–485.
- [7] Blelloch, Guy E. *数据并行计算的向量模型*. Cambridge, MA: MIT Press, 1990.
- [8] Budd, Timothy. *面向对象编程导论*. 第 3 版. Boston: Pearson Education, Inc., 2002.
- [9] Baldwin, Kenneth, Andrew Gray, and Trevor Misfeldt. *C# 风格要素*. New York: Cambridge University Press, 2006.
- [10] Brainerd, Walter S., Charles H. Goldberg, and Jeanne C. Adams. *Fortran 90 程序员指南*. 第 3 版. New York: Springer-Verlag, 1996.
- [11] Chandra, Rohit, Dagum Leonardo, Dave Kohr, Dror Maydan, Jeff McDonald, and Ramesh Menon. *OpenMP 并行编程*. San Diego, CA: Academic Press, 2001.
- [12] Chapman, Stephen J. *面向科学家和工程师的 Fortran 95/2003*. 第 3 版. New York: McGraw-Hill, 2008.
- [13] Chapman, Barbara, Gabriele Jost, and Ruud Van Der Pas. *使用 OpenMP：可移植共享内存并行编程*. Cambridge, MA: MIT Press, 2008.
- [14] Clerman, Norman S. “Fortran 90‘陷阱’（主题变体）.” Fortran Forum, Association for Computing Machinery, 18, no. 3, December 1999.
- [15] Clerman, Norman S. “创建过程指针数组的笔记.” Fortran Forum, Association for Computing Machinery, 28, no. 1, April 2009.
- [16] 并发版本系统. http://www.nongnu.org/cvs.
- [17] Decyk, Victor K., Charles D. Norton, and Boleslaw K. Szymanski. “Fortran 90‘陷阱’（第 1 部分）.” Fortran Forum, Association for Computing Machinery, 18, no. 2, August 1999.
- [18] Decyk, Victor K., and Charles D. Norton. “Fortran 90‘陷阱’（第 3 部分）.” Fortran Forum, Association for Computing Machinery, 19, no. 1, April 2000.
- [19] coco 程序. Purple Sage Computing, Inc., http://users.erols.com/dnagle/coco.html.
- [20] Dongarra, J. J., C. B. Moler, J. R. Bunch, and G. W. Stewart. *LINPACK：用户指南*. Philadelphia, PA: Society for Industrial and Applied Mathematics, 1979.
- [21] Dorn, William S., and Daniel D. McCracken. *带 Fortran IV 案例研究的数值方法*. New York: John Wiley & Sons, Inc., 1972.
- [22] Dowd, Kevin, and Charles Severance. *高性能计算*. 第 2 版. Sebastopol, CA: O’Reilly & Associates, Inc., 1998.
- [23] 地球系统建模框架, http://www.earthsystemmodeling.org. ESMF.KeywordEnforcer 参数基于 Naval Research Laboratories 的 Alan Wallcraft 的建议。
- [24] Ellis, T. M. R., and Ivor R. Phillips. *F 语言编程*. Harlow, England: Addison Wesley Longman, Limited, 1998.
- [25] Goldberg, David. “每个计算机科学家都应了解的浮点运算知识.” ACM Computing Surveys, 23, no. 1 (1991): 5–48.
- [26] Gropp, William, Ewing Lusk, and Rajeev Thakur. *使用 MPI-2：基于消息传递接口的可移植并行编程*. Cambridge, MA: MIT Press, 1999.
- [27] Gropp, William, Ewing Lusk, and Anthony Skjellum. *使用 MPI-2：基于消息传递接口的可移植并行编程*. 第 2 版. Cambridge, MA: MIT Press, 1999.
- [28] Harbison, Samuel P., and Guy L. Steele Jr. *C 语言参考手册*. 第 5 版. Upper Saddle River, NJ: Prentice Hall, 2002.
- [29] Hughes, Charles E., Charles P. Pfleeger, and Lawrence L. Rose. 高级编程技术：使用 FORTRAN 编程的第二门课程. New York: John Wiley & Sons, 1978.
- [30] ISO/IEC TR 15580-2001(E). 信息技术 – 编程语言 – Fortran – 浮点异常处理. ISO/IEC JTC 1/SC 22/WG 5, 2001.
- [31] ISO/IEC/JTC1/SC 22 ISO/IEC TR 15581:1999(E). 信息技术 – 编程语言 – Fortran – 增强的数据类型设施. 第 2 版. 2000.
- [32] ISO/IEC/JTC/SC 22 ISO/IEC TR 19767:2005, 信息技术 – 编程语言 – Fortran – 增强的模块设施. 2005.
- [33] 微处理器系统的二进制浮点运算. IEC 60609 (1989–01).
- [34] ISO/IEC 7942-1: 信息技术 – 计算机图形学和图像处理 – 图形内核系统 (GKS) – 第 1 部分：功能描述. 第 2 版. 1994.
- [35] ISO 8651-1 信息处理系统 – 计算机图形学 – 图形内核系统 (GKS) 语言绑定 – 第 1 部分：FORTRAN. 1988.
- [36] ISO/IEC 8651-4 信息技术 – 计算机图形学 – 图形内核系统 (GKS) 语言绑定 – 第 4 部分：C. 第 2 版. 1995.
- [37] ISO 9241 – 人机系统交互的人体工程学. Geneva, Switzerland: International Standards Organization.
- [38] ISO/IEC 8999:1999 (C99). Geneva, Switzerland: International Standards Organization.
- [39] ISO/IEC 1539-1:2004 信息技术 – 编程语言 – Fortran – 第 1 部分：基础语言. 第 2 版. 2004.
- [40] ISO/IEC 1539:1991 信息技术 – 编程语言 – Fortran. 第 2 版. 1991.
- [41] f90gl, OpenGL 的 Fortran 绑定. http://math.nist.gov/f90gl.
- [42] ISO/IEC 1539-1:1997 信息技术 – 编程语言 – Fortran – 第 1 部分：基础语言. 1997.
- [43] ISO/IEC JTC1/SC22/WG5/N1723 J3/08-007r2 2008 年 3 月.
- [44] Hatton, Les, 用于地球物理开发的 Fortran、C 或 C++. Journal of Seismic Exploration, January 1992.
- [45] Kernighan, B., and P. Plauger. *编程风格要素*. 第 2 版. New York: McGraw-Hill, 1978.
- [46] Kernighan, Brian W., and Dennis M. Ritchie. C 程序设计语言. 第 2 版. Englewood Cliffs, NJ: Prentice-Hall, 1988.





- [47] Kit, Edward. *现实世界中的软件测试：改进流程*. ACM Press, 1995.
- [48] Koelbel, Charles H., David B. Loveman, Robert S. Schreiber, Guy L. Steele Jr., and Mary E. Zosel. *高性能Fortran手册*. Cambridge, MA: MIT Press, 1994.
- [49] McVoy, Larry, and Carl Staelin. http://www.bitmover.com/lmbench.
- [50] LAM/MPI并行计算. http://www.lam-mpi.org/.
- [51] Mattson, Timothy G., Beverly A. Sanders, and Berna L. Massingill. *并行编程模式*. Boston, MA: Pearson Education, Inc., 2005.
- [52] McConnell, Steve. *代码完整*. Redmond, WA: Microsoft Press, 1993.
- [53] McConnell, Steve. *代码完整*. 第2版. Redmond, WA: Microsoft Press, 2004.
- [54] Metcalf, Michael, and John Reid. *F编程语言*. New York: Oxford University Press, 1996.
- [55] Metcalf, Michael, John Reid, and Malcolm Cohen. *Fortran 95/2003详解*. Oxford, United Kingdom: Oxford University Press, 2004.
- [56] Metcalf, Michael. *高效FORTRAN 77*. Oxford, United Kingdom: Oxford University Press, 修订重印版, 1986.
- [57] Misfeldt, Trevor, Gregory Bumgardner, and Andrew Gray. *C++风格要素*. New York: Cambridge University Press, 2004.
- [58] MPICH – MPI的可移植实现. http://www-unix.mcs.anl.gov/mpi/mpich.
- [59] netcdf，一种网络通用数据格式. http://www.unidata.ucar.edu/software/netcdf.
- [60] 田纳西大学和橡树岭国家实验室Netlib存储库. http://www.netlib.org.
- [61] Oliveira, Suely, and David Stewart. *编写科学软件：良好风格指南*. New York: Cambridge University Press, 2006.
- [62] OpenMP：简单、可移植、可扩展的SMP编程. http://www.openmp.org.
- [63] *IEEE Std 1003.9-1992 IEEE信息技术标准 – POSIX FORTRAN 77语言接口 – 第1部分：系统应用程序接口(API)绑定*. 电气和电子工程师学会, Inc., 1992.
- [64] Reid, John. 下一代Fortran标准中的共数组. ISO/IEC JTC1/SC22/WG5 N1747, 2008年10月31日.
- [65] Roark, Raymond J., and Warren C. Young. *应力与应变公式*. 第5版. New York: McGraw-Hill, 1975.
- [66] Roberts, Eric. *递归思维*. New York: John Wiley & Sons, 1984.
- [67] Sale, A. H. J. FORTRAN语句的分类. *计算机杂志* 14, no. 1.
- [68] 美国公法107–204, *2002年萨班斯-奥克斯利法案*.
- [69] Shonkwiler, Ronald W., and Lew Lefon. *并行和向量科学计算导论*. New York: Cambridge University Press, 2006.
- [70] Siever, Ellen, Stephen Figgins, and Aaron Weber. *Linux宝典：桌面快速参考*. 第4版. Sebastopol, CA: O’Reilly Press & Associated, Inc., 2003.
- [71] Smith, Alan Jay. *缓存存储器*. ACM计算机调查, 1982年9月.
- [72] Steele Jr., Guy L., and W. Daniel Hillis. *数据并行算法*. ACM通讯, 1986年12月.
- [73] Stroustrup, Bjarne. *C++程序设计语言*. 第3版. Upper Saddle River, NJ: Addison-Wesley, 1997.
- [74] Apache Subversion, http://subversion.apache.org/.
- [75] Vermeulen, Allan, Scott W. Ambler, Greg Bumgardner, Eldon Metz, Trevor Misfeldt, Jim Shur, and Patrick Thompson. *Java风格要素*. New York: Cambridge University Press, 2000.
- [76] von Hagen, William. *GCC权威指南*. 第2版. Berkeley, CA: Apress, 2006.
- [77] Vowels, R. A. *F和Fortran中的算法与数据结构*. Tucson, AZ: Unicomp, 1998.
- [78] Zwillinger, Daniel. *标准数学表和公式*. 第31版. Boca Raton, FL: Chapman and Hall/CRC Press LLC, 2003.

## Index

- 抽象派生类型, 210
- **访问** = 规格, 161
- 访问器过程, 25, 46, 132, 177, 186
- 动作规格, 144
- 别名, 94
- all内置过程, 227
- 可分配的
  - 数组, 103
  - 字符, 111
  - 共维, 246
  - 多态变量, 213
  - 标量, 111
- 可分配属性, 18, 99, 102, 120, 123, 205, 246
- 分配语句, 29, 111, 120, 123, 133
- allocated内置过程, 134
- 备用返回, 275
- Amdahl定律, 217
- any内置过程, 227
- 参数类型, 85
- 参数, 78
  - 实际参数, 62, 63, 69, 74, 79
  - 虚拟参数, 41, 50, 53, 56, 57, 62, 69, 77, 82, 116, 117, 167, 197, 213
  - 可选参数, 74, 77, 79, 171, 176
  - 传递对象虚拟参数, 199, 201, 214
  - 参数传递, 82
  - 过程参数, 125
  - 验证, 5
- 算术IF语句, 277
- 数组
  - 可分配的, 103
  - 截面, 222
- 数组构造器, 22
- 指针数组, 117
- 数组截面, 115
- ASCII, 138
- 赋值GO TO语句, 278
- 关联构造, 14, 34, 35, 94
- associated内置过程, 99
- 假定长度字符, 82, 101
- 假定形状数组, 71, 80
- 假定大小数组, 71, 80
- 异步属性, 96, 151
- 异步I/O等待, 150
- 属性
  - 可分配的, 18, 99, 102, 120, 123, 205, 246
  - 异步的, 96, 151
  - 绑定, 264
  - 类, 110, 213, 214
  - 共维, 243
  - 连续的, 135
  - 维, 18, 99
  - 扩展, 28, 209
  - 外部的, 165
  - 意图, 50, 53, 57, 74, 117
  - 不可覆盖的, 212
  - 不传递, 201
  - 可选的, 18, 74, 77, 79
  - 参数, 99, 101
  - 传递, 74, 201
  - 指针, 18, 29, 62, 65, 99, 103, 115, 116, 117, 119, 125, 205, 213
  - 私有的, 47, 48, 49, 99, 186, 198, 212
  - 受保护的, 46, 47
  - 公有的, 47, 49, 80, 99, 186, 187, 198
  - 保存的, 46, 47, 56, 89, 99, 100, 103, 104, 111
  - 目标, 18, 62, 94, 99
  - 值, 60
  - 易变的, 96, 151
- 属性, 99
- 回退语句, 143, 160
- 基对象, 210, 211
- bind(C)语句, 263
- 绑定属性, 264
- 绑定语句, 262
- 二分带宽, 225
- bit_size内置过程, 260
- 空白公用块, 271
- 块, 34
- 块构造, 137
- 广播, 222
- 字节, 285
- C
  - 配套编译器, 263
  - 互操作性, 81, 263
  - 预处理器, 180
- c_f_pointer内置过程, 287
- 缓存, 134, 218
- 情况, 10
- CASE构造, 129
- 中央处理器, 134
- 字符内置类型, 82, 101, 111, 281
- 字符语句, 111
- 字符集, 10, 33
- 类属性, 110, 213, 214
- CLASS IS语句, 214
- CLASS关键字, 183, 213, 214
- 关闭语句, 141, 143, 144
- cmplx内置过程, 128
- 共数组, 5, 23, 243
- 共数组, 216
- CoCo预处理器, 180
- 代码
  - 格式, 20
- 代码块, 14
- 共维属性, 243
- 公用块, 271, 273
- 编译级联, 165, 167
- 组件
  - 过程指针, 126
- 计算GO TO语句, 277
- 条件编译, 180
- 构造
  - 关联, 14, 34, 35, 94
  - 块, 137
  - 情况, 129
  - DO CONCURRENT, 5, 57, 216, 222
  - DO, 14, 34, 281, 284
  - FORALL, 14, 34, 55, 131, 223
  - IF, 14, 34, 136, 277, 283
  - SELECT CASE, 14, 34, 276, 278, 279
  - SELECT TYPE, 214
  - WHERE, 14, 34, 55, 131, 226
- 构造, 14, 15, 34, 136
  - 命名的, 34, 35
- 容器处理器, 211, 215, 295
- CONTAINS语句, 104, 198
- 连续属性, 135
- 续行
  - 行, 15, 20
  - 标记, 20
- CONTINUE语句, 136, 283
- count内置过程, 227
- CPU, 134
- Cray指针, 287
- cshift内置过程, 224
- CVS, 41
- CYCLE语句, 34
- 数据并行计算, 220, 221
- 死锁, 242
- 释放语句, 133
- 调试, 204
- 解码, 284
- 深拷贝, 114
- 推迟的类绑定过程, 210
- 定义的赋值, 119, 195, 204
- 派生类型, 28, 50, 78, 102, 120, 123, 184, 185, 189, 204, 213
- 派生类型I/O (DTIO), 148, 204
- 派生类型参数, 190, 193
- 维属性, 18, 99
- 分布式内存, 219
- DO CONCURRENT构造, 5, 57, 216, 222
- DO构造, 14, 34, 131, 281, 284
- DO变量, 33, 281
- 双精度, 281
- 虚拟参数, 53, 57, 116, 117
- 动态数据结构, 113, 115
- EBCDIC, 138
- 编辑
  - 描述符, 282, 283
- 元素过程, 79, 171, 177, 222
- 元素操作, 222
- 封装, 183, 186
- 编码, 284
- END = 规格, 143
- ENDFILE语句, 143
- ENTRY语句, 273
- eoshift内置过程, 224
- EQUIVALENCE语句, 94
- ERR = 规格, 143
- ERMSG = 选项, 133
- 错误消息, 163
- ERROR_UNIT内置命名常量, 141
- EXIT语句, 34
- 显式形状数组, 71
- 显式形状数组, 80
- 扩展属性, 28, 209
- 外部属性, 165
- EXTERNAL语句, 125
- 外部子程序, 80, 165, 167
- 文件, 165
- 文件规格, 144
- 文件存储单元, 145
- FINAL语句, 26, 205
- FINAL子程序, 26, 119, 205, 207
- 终结, 26, 205, 207
- 浮点
  - 异常处理, 253
  - 字面量, 23
- 浮点相等, 250
- FMT = 规格, 155, 160
- FORALL构造, 14, 34, 55, 131, 223
- FORALL语句, 55, 56, 131, 223
- 分叉/合并, 220
- FORM = 规格, 160
- 格式
  - 回退, 146, 159
  - 规格, 156, 157
- FORMAT语句, 146, 155, 159
- 自由源代码形式, 9
- 函数, 53
- 垃圾回收, 123
- 泛型绑定, 171, 200
- 泛型接口块, 171, 173
- 泛型过程, 171
- get_command_arg内置过程, 7
- 全局变量, 46, 271, 273
- GO TO语句, 136
- gprof, 217
- 图形内核系统, 78
- 高性能Fortran, 220
- 混合系统, 220





- 输入/输出
- 异步, 150
- 格式化的, 155
- 列表, 146, 159
- 列表定向, 148, 156
- 名单列表, 148, 156
- 顺序访问, 160
- 流访问, 161
- 非格式化的, 160
- 内置过程, 258
- ibclr 内置过程, 259
- ibits 内置过程, 258
- ibset 内置过程, 259
- IEEE_arithmetic 内置模块, 253
- IEEE_exceptions 内置模块, 253
- IEEE_features 内置模块, 253
- ieor 内置过程, 258
- if 构造, 14, 34, 136, 277, 283
- implicit none 语句, 34, 44, 98
- 隐式类型, 33, 98
- import 语句, 98
- 非纯过程, 57
- include 行, 20, 167, 271
- 缩进, 13
- 继承, 173, 183
- 输入/输出语句, 143
- INPUT_UNIT 内置命名常量, 141
- inquire 语句, 142, 143, 145
- 实例化, 183, 197
- int 内置过程, 128
- intent 属性, 50, 53, 57, 74, 117
- 接口, 168
- 接口块, 80, 98, 165, 167
- 内部文件, 284
- 内部过程, 13
- 与 C 的互操作性, 81, 263
- 内置模块
    - iso_c_binding, 262, 287

    - iso_fortran_env, 140, 143
- 内置命名常量
    - ERROR_UNIT, 141
    - INPUT_UNIT, 141
    - IOSTAT_END, 143
    - IOSTAT_EOR, 143
    - OUTPUT_UNIT, 141
- 内置过程
    - allocated, 134
    - all, 227
    - any, 227
    - associated, 99
    - bit_size, 260
    - c_f_pointer, 287
    - cmplx, 128
    - count, 227
    - cshift, 224
    - eoshift, 224
    - get_command_arg, 7
    - iand, 258
    - ibclr, 259
    - ibits, 258
    - ibset, 259
    - ieor, 258, 260
    - int, 128
    - ior, 258
    - is_contiguous, 135
    - ishftc, 258
    - ishft, 258
    - kind, 128, 132, 281
    - len, 82
    - lge, 138
    - lgt, 138
    - lle, 138
    - llt, 138
    - maxval, 227
    - merge, 226
    - minval, 227
    - move_alloc, 109
    - mvbits, 259

- not, 258
- nullify, 100
- null, 57, 99, 117, 189, 204
- pack, 227
- popcnt, 260
- present, 77
- product, 227
- real, 128
- reshape, 132, 225
- selected_int_kind, 128, 248, 281
- selected_real_kind, 128, 248, 281
- shape, 132
- sum, 227
- transfer, 260
- transpose, 225
- ubound, 131
- unpack, 227
- 内置类型
    - character, 82, 101, 111, 281
    - 内置元素函数, 223
    - 内置函数, 179
    - 内置模块
        - IEEE_arithmetic, 253
        - IEEE_exceptions, 253
        - IEEE_features, 253
        - iso_c_binding, 262
        - iso_fortran_env, 249
    - 内置类型, 248
- iomsg = 规范, 143
- iomsg 规范, 144
- ior 内置过程, 258
- IOSTAT_END 内置命名常量, 143
- IOSTAT_EOR 内置命名常量, 143
- iostat = 规范, 143
- iostat 规范, 140, 144
- is_contiguous 内置过程, 135
- ishft 内置过程, 258
- ishftc 内置过程, 258

- iso_c_binding 内置模块, 262, 287
- iso_fortran_env 内置模块, 140, 143
- iso_fortran_env 内置模块, 141, 143
- Java, 210
- 关键字, 17, 18, 191, 193, 213
    - 参数, 79
- 关键字
    - class, 183, 213, 214
- kind 内置过程, 128, 132, 281
- 标签, 15
- 延迟, 241
- len 内置过程, 82
    - 词法比较函数, 138
- lge 内置过程, 138
- llt 内置过程, 138
- lle 内置过程, 138
- llt 内置过程, 138
- lmd, 151
- loc, 287
- 逻辑单元号, 140, 141
- 循环并行, 220
- lowerCamelCase, 12
- 魔数, 101
- make, 170, 179
- Maps, 286
- maxval 内置过程, 227
- 内存
    - 分布式, 219
    - 泄漏, 63, 103, 123
    - 共享, 219
- merge 内置过程, 226
- 消息传递, 183, 221
- 方法, 183, 197
- MIMD, 219
- minval 内置过程, 227

- 模块, 44, 271, 273
- 名称, 24
- move_alloc 内置过程, 109
- MPI, 5, 216, 221, 233, 243
    - barrier, 236, 242
    - broadcasts, 238
    - communicator, 234, 239
    - 进程环境, 233, 243
    - reductions, 238
    - 同步, 235
- mvbits 内置过程, 259
- 命名公用块, 271
- 命名常量, 99, 101, 156, 248
- newunit 规范, 142
- 非可覆盖属性, 212
- 非阻塞 do, 281, 283
- nopass 属性, 201
- not 内置过程, 258
- null 内置过程, 57, 99, 117, 189, 204
- nullify 内置过程, 100
- 数值算法集团, 52, 68
- 数值存储单元, 145
- 面向对象编程
    - 继承, 173
    - 重载, 173
- only 选项, 47, 49, 198
- open 语句, 143, 144, 160
- OpenMP 5, 216, 220, 221, 228
- 选项
    - errmsg =, 133
    - stat =, 133
- 可选属性, 18, 74, 77, 79
- OUTPUT_UNIT 内置命名常量, 141
- 重载, 173
- pack 内置过程, 227
- parameter 属性, 99, 101

- 参数化派生类型, 171, 172, 190, 193
- pass 属性, 74, 201
- 传递对象虚拟参数, 199, 201, 214
- pause 语句, 280
- 指针, 120, 123
    - 悬空, 65
- 指针属性, 18, 29, 62, 65, 99, 103, 115, 116, 117, 119, 125, 205, 213
- 多态性, 110, 183, 213, 295
- popcnt 内置过程, 260
- POSIX, 163, 263
- 预连接, 141
- present 内置过程, 77
- 私有属性, 47, 48, 49, 99, 186, 198, 212
- 过程
    - 访问器, 25, 46, 132, 177, 186
    - 名称, 24, 25, 26
    - 过程语句, 126
    - 过程分量, 125, 201
    - 过程指针, 74, 125, 201
    - 处理元素, 219
- product 内置过程, 227
- prof, 217
- 分析器, 217
- 程序单元, 18, 41, 44, 165, 273
- 受保护属性, 46, 47
- 公有属性, 47, 49, 80, 99, 186, 187, 198
- pure 前缀, 56
- 纯过程, 53, 178, 230
- read 语句, 141, 143, 145, 156, 160, 284
- real 内置过程, 128
- real 语句, 281
- Records, 286
- 递归, 86, 295
- 归约操作, 227, 229, 238
- 关系运算符, 22

- reshape 内置过程, 132, 225
- result 子句, 32, 178
- return 语句, 275
- rewind 语句, 143
- Sarbanes-Oxley, 6
- save 属性, 46, 47, 56, 89, 99, 100, 103, 104, 111
- save 语句, 47
- 作用域, 13, 47
- select case 构造, 14, 34, 276, 278, 279
- select type 构造, 214
- selected_int_kind 内置过程, 128, 248, 281
- selected_real_kind 内置过程, 128, 248, 281
- sequence 语句, 156, 185
- 序列类型, 185
- shape 内置过程, 132
- 共享内存, 219
- 副作用, 53, 56, 90, 230
- 有效空格, 9
- SIMD, 219
- SISD, 219
- 源代码文件, 165
- 源代码控制, 6
- 源代码形式, 9, 228
- 源分配, 110, 213, 295
- 规范
    - access =, 161
    - action, 144
    - end =, 143
    - err =, 143
    - file, 144
    - fmt =, 155, 160
    - form =, 160
    - iomsg =, 143
    - iomsg, 144
    - iostat =, 143

    - iostat, 140, 144
    - newunit, 142
    - status, 144
- SPMD, 220, 243
- 方括号, 22
- 标准输入, 141
- 标准输出, 141
- stat = 选项, 133
- 语句
    - allocate, 29, 111, 120, 123, 133
    - 算术 if, 277
    - 赋值 goto, 278
    - backspace, 143, 160
    - bind(C), 263
    - bind, 262
    - character, 111
    - class is, 214
    - close, 141, 143, 144
    - 计算 goto, 277
    - contains, 104, 198
    - continue, 136, 283
    - cycle, 34
    - deallocate, 133
    - endfile, 143
    - entry, 273
    - equivalence, 94
    - exit, 34
    - external, 125
    - final, 26, 205
    - forall, 55, 56, 131, 223
    - format, 146, 155, 159
    - go to, 136
    - implicit none, 34, 44, 98
    - import, 98
    - inquire, 142, 143, 145
    - open, 143, 144, 160
    - pause, 280
    - procedure, 126
    - read, 141, 143, 155, 160, 284
    - real, 281
    - return, 275
    - rewind, 143
    - save, 47
    - sequence, 156, 185
    - stop, 56, 163
    - type is, 214
    - use, 49, 186, 272
    - where, 55, 131, 226
    - write, 141, 143, 155, 160, 284
- 语句函数, 280
- status 规范, 144
- stop 语句, 163
- stop 语句, 56, 163
- 结构构造函数, 28, 189, 191, 193
- Structures, 286
- 子模块, 168
- 子程序, 82
- sum 内置过程, 227
- 制表符, 20
- 尾递归, 89
- target 属性, 18, 62, 94, 99
- 电话测试, 4
- transfer 内置过程, 260
- 转换型内置过程, 224
- transpose 内置过程, 225
- 类型, 213, 317

- 类型绑定过程, 12, 74, 93, 197, 204
- 类型扩展, 183, 208
- 类型包含, 208
- type is 语句, 214
- ubound 内置过程, 131
- Unicode, 139
- Unions, 286
- 执行单元, 219
- 单元测试, 4
- 无限多态实体, 215, 295
- 未命名公用块, 271
- unpack 内置过程, 227
- UpperCamelCase, 11
- use 关联, 47, 186
- use 语句, 49, 186, 272
- value 属性, 60
- 变量
    - 全局, 46, 271, 273
- 版本控制系统, 41
- volatile 属性, 96, 151
- von Neumann, 219
- where 构造, 14, 34, 55, 131, 226
- where 语句, 55, 131, 226
- write 语句, 141, 143, 155, 160, 284

