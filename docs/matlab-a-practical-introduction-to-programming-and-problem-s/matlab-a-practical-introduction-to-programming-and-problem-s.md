# Matlab 编程与问题求解入门指南 第二版





![](img/bc8d48fdf2085fada03ec857f02d9145_2_0.png)

本书献给我的丈夫，Ted de Winter。

## 前言

### 动机

本书的目的是教授使用 MATLAB® 作为工具进行基本问题求解所需的编程概念和技能基础。MATLAB 是一个功能强大的软件包，具有内置函数，可完成从数学运算到三维成像等各种任务。此外，MATLAB 拥有一整套编程结构，允许用户根据自己的规格自定义程序。

介绍 MATLAB 的许多书籍大致分为两类：一类是演示 MATLAB 内置函数的使用，并附有一两章编程概念；另一类仅涵盖编程结构，而不提及许多使 MATLAB 使用高效的内置函数。只学习内置函数的人将能够使用 MATLAB，但不会理解基本编程概念。那个人将无法在不参加另一门入门课程或阅读另一本编程概念书籍的情况下，学习 C++ 或 Java 等语言。相反，任何只先学习编程概念（使用任何语言）的人都倾向于使用控制语句编写效率极低的代码来解决问题，没有意识到在许多情况下，MATLAB 中并不需要这些语句。

本书采用混合方法，同时介绍编程和高效用法。对学生的挑战在于，几乎不可能预测他们是否以后确实需要知道编程概念，或者像 MATLAB 这样的软件包是否足以满足他们的职业需求。因此，对初学者来说，最好的方法是给他们两者：编程概念和高效内置函数。由于 MATLAB 非常易于使用，它是教授编程和问题求解的完美平台。

由于编程概念对本书至关重要，重点不放在每个新版 MATLAB 随之发展的节省时间功能上。例如，在当前版本的 MATLAB 中，变量的统计信息是



在工作区窗口中随时可用。本书未对此作详细说明，因为该功能是否可用取决于软件版本，并且出于在书中解释概念的意愿。

## 第二版中的修改

本书第二版的变更包括：

- 将向量化代码单独成章，以强调高效使用MATLAB的重要性。
- 以下内容的示例已扩展：
  - 低级文件输入函数
  - 图表
  - 图形用户界面
  - 向量化代码，包括函数 diff、meshgrid、tic 和 toc
- 使用MATLAB版本 R2011a
- 图像处理中使用的概念，例如三维矩阵和无符号整数，现在在第1章中较早介绍。
- 修改后的和新的章末练习。
- 句柄图形的介绍已移至第11章，高级绘图技术。
- 符号数学的讨论已移至第15章，高级数学。
- 改进了图表的标记。
- 改进了变量名和文档的标准。
- 在所有函数的末尾添加了 end。

## 主要特性

### 编程概念与内置函数并行

本书最重要、最独特的特性是它将编程概念与MATLAB内置函数的使用并行教授。它从变量、赋值、输入/输出、选择和循环语句等基本编程概念开始。然后在书的其余部分，多次引入问题，并同时使用“编程概念”和“高效方法”来解决问题。这并非在每种情况下都会做到令人厌烦的程度，而只是足以传达这些思想。

### 系统方法

另一个关键特性是本书采用非常系统、循序渐进的方法，在全书中构建概念。在MATLAB教材中，很诱人早期展示内置函数或功能，并附注“我们稍后再讲”。本版中不会发生这种情况；所有函数在用于示例之前都会讲解。此外，基本编程概念将被仔细且系统地解释。一些非常基本的概念，例如用于计算求和的循环、在条件循环中计数以及错误检查，在许多教材中找不到，但将在此处涵盖。

### 文件输入/输出

工程和科学领域的许多应用涉及操作存储在外部文件中的大型数据集。大多数MATLAB教材至少提到 save 和 load 函数，在某些情况下还会提到选定的低级文件输入/输出函数。由于文件输入/输出对许多应用如此基本，本书将涵盖几个低级文件输入/输出函数，以及读取和写入电子表格文件。后续章节还将处理音频和图像文件。这些文件输入/输出概念是逐步介绍的：首先在第2章中介绍 load 和 save，然后在第9章中介绍低级函数，最后在第14章中介绍声音和图像。

### 用户定义函数

用户定义函数是一个非常重要的编程概念，但函数类型、函数调用与函数标题等概念之间的细微差别和区别往往会让初学者程序员感到非常困惑。因此，这些概念是逐步介绍的。首先，在第2章中演示了计算并返回单个值的函数——可以说是最容易理解的函数类型。后来，在第6章中介绍了不返回值的函数和返回多个值的函数。最后，在第10章中展示了高级函数特性。

### 高级编程概念

除了基础知识之外，还涵盖了一些高级编程概念，例如字符串操作、数据结构（如结构体和单元数组）、递归、匿名函数以及函数的可变数量参数。还涉及排序、搜索和索引。所有这些都再次以系统的方法进行处理；例如，单元数组在用于文件输入函数和作为饼图标签之前会先进行讲解。

### 问题求解工具

除了编程概念之外，还将介绍解决许多问题所需的一些基本数学。这些将包括统计函数、求解线性代数方程组以及将曲线拟合到数据。还将介绍复数的使用和一些微积分（积分和微分）。基本数学将被解释，并将描述用于执行这些任务的MATLAB内置函数。

### 图表、成像和图形用户界面

简单的二维图表在第2章中非常早地介绍，以便全书可以使用图表示例。第11章随后展示更多图表类型，并演示如何自定义图表以及MATLAB中如何处理图形属性。本章使用字符串和单元数组来自定义标签。此外，第14章还介绍了图像处理以及理解编程图形用户界面（GUI）所需的基础知识。

### 向量化代码

全书演示了高效使用MATLAB内置运算符和函数的功能。然而，为了强调高效使用MATLAB的重要性，向量化代码在单独的章节中进行处理。预分配向量和使用逻辑向量等技术得到了重点介绍，以及确定代码效率的方法。

## 文本布局

本书分为两部分。第一部分涵盖编程结构，并演示编程方法与高效使用内置函数来解决问题的对比。第二部分涵盖用于基本问题求解的工具，包括绘图、图像处理以及求解线性代数方程组、拟合数据和执行基本统计分析的数学技术。前六章涵盖MATLAB和编程的基础知识，是本书其余部分的所有先决条件。之后，问题求解部分中的许多章节可以根据需要引入，以产生书中定制的主题流。这在一定程度上是正确的，尽管章节的顺序已被仔细选择，以确保覆盖是系统的。

此处描述了各个章节，以及每个章节所需的主题。第一部分，使用MATLAB进行编程入门，包括以下章节。

# 第1章：MATLAB入门

涵盖表达式、运算符、字符、变量和赋值语句。标量、向量和矩阵都得到了介绍，以及许多操作它们的内置函数。

# 第2章：MATLAB编程入门

介绍算法和脚本的概念。这包括简单的输入和输出以及注释。然后使用脚本来创建和自定义简单的图表，并执行文件输入和输出。最后，介绍了用户定义函数的概念，仅限于计算并返回单个值的函数类型。

# 第3章：选择语句

介绍关系表达式及其在if语句中的使用，带有else和elseif子句。还演示了switch语句，以及从菜单中选择的概念。此外，还介绍了返回逻辑真或假的函数。

# 第4章：循环语句

介绍计数（for）和条件（while）循环的概念。涵盖了许多常见用途，例如求和和计数。还介绍了嵌套循环。还涵盖了一些更复杂的循环用途，例如错误检查和将循环与选择语句结合使用。

假设读者在本书其余部分中了解前五章中介绍的概念。

# 第5章：向量化代码

介绍了“向量化”代码的概念，这基本上意味着重写使用循环的代码，以更高效地利用内置函数，并且在MATLAB中可以对向量和矩阵进行操作。本章强调了在向量化代码中有用的函数。还介绍了用于计时代码速度的函数。

# 第6章：MATLAB程序

涵盖了更多关于脚本和用户定义函数的内容。介绍了返回多个值以及不返回任何值的用户定义函数。通过示例演示了MATLAB中程序的概念，该程序由调用用户定义函数的脚本组成。作为参考，展示了一个更长的菜单驱动程序，但可以省略。还介绍了子函数和变量作用域，以及一些调试技术。

此程序概念在本书其余部分中使用。

# 第7章：字符串操作

涵盖了许多内置字符串操作函数以及字符串和数字类型之间的转换。几个示例包括在图表标签和输入提示中使用自定义字符串。

# 第8章：数据结构：单元数组和结构体

介绍了两种主要数据结构：单元数组和结构体。在介绍完结构体后，还介绍了更复杂的数据结构，例如嵌套结构体和结构体向量。单元数组在后续章节的多个应用中使用，例如第9章中的文件输入、第10章中的可变数量函数参数以及第11章中的图表标签，因此被认为很重要并首先介绍。本章其余关于结构体的部分可以省略。

# 第9章：高级文件输入和输出

涵盖需要打开和关闭文件的低级文件输入/输出语句。介绍了可以一次读取整个文件以及需要逐行读取的函数，并展示了演示其使用差异的示例。此外，读取和写入电子表格



介绍了文件以及存储MATLAB变量的.mat文件。本章广泛使用了单元数组和字符串函数。

Chapter 10: Advanced Functions covers more advanced features of and types of functions such as anonymous functions, nested functions, and recursive functions. Function handles and their use both with anonymous functions and function functions are introduced. The concept of having a variable number of input and/or output arguments to a function is introduced; this is implemented using cell arrays. String functions are also used in several examples in this chapter. The section on recursive functions is at the end and may be omitted.

第10章：高级函数涵盖了更高级的函数特性和类型，例如匿名函数、嵌套函数和递归函数。介绍了函数句柄及其与匿名函数和函数函数的用法。介绍了函数可具有可变数量的输入和/或输出参数的概念；这通过单元数组实现。本章多个示例中也使用了字符串函数。关于递归函数的章节位于末尾，可以省略。

Part II, Advanced Topics for Problem Solving with MATLAB, contains the following chapters.

第二部分：使用MATLAB进行问题求解的高级主题，包含以下章节。

Chapter 11: Advanced Plotting Techniques continues with more on the plot functions introduced in Chapter 2. Various two-dimensional plot types, such as pie charts and histograms, are introduced, as is customizing plots using cell arrays and string functions. Three-dimensional plot functions as well as selected functions that create the coordinates for specified objects are demonstrated. The notion of Handle Graphics® is covered, and selected graphics properties, such as line width and color, are introduced. Applications that involve reading data from files and then plotting using both cell arrays and string functions.

第11章：高级绘图技术延续了第2章中介绍的绘图函数的更多内容。介绍了各种二维绘图类型，例如饼图和直方图，以及使用单元数组和字符串函数自定义绘图。演示了三维绘图函数以及为指定对象创建坐标的选定函数。介绍了句柄图形®的概念，并介绍了选定的图形属性，例如线宽和颜色。涉及从文件读取数据，然后使用单元数组和字符串函数进行绘图的应用。

Chapter 12: Matrix Representation of Linear Algebraic Equations introduces a basic method that can be used in MATLAB to solve systems of equations using a matrix representation. First, matrix and vector operations and matrix definitions are described. This section can be covered at any point after Chapter 5. Then, matrix solutions using the Gauss-Jordan and Gauss-Jordan elimination methods are described. This section includes mathematical techniques and also the MATLAB functions that implement them.

第12章：线性代数方程的矩阵表示介绍了一种可以在MATLAB中使用矩阵表示求解方程组的基本方法。首先，描述了矩阵和向量运算以及矩阵定义。本节可在第5章之后的任何时间讲解。然后，描述了使用高斯-约当和高斯-约当消元法的矩阵求解。本节包括数学技术以及实现它们的MATLAB函数。

Chapter 13: Basic Statistics, Sets, Sorting, and Indexing starts with some of the built-in statistical and set operations in MATLAB. Since some of these require a sorted data set, methods of sorting are described. Finally, the concepts of indexing into a vector and searching a vector are introduced. Sorting a vector of structures and indexing into a vector of structures are described, but these sections can be omitted. A recursive binary search function is in the end and may be omitted.

第13章：基本统计、集合、排序和索引从MATLAB中的一些内置统计和集合操作开始。由于其中一些操作需要排序后的数据集，因此描述了排序方法。最后，介绍了向量索引和向量搜索的概念。描述了结构体向量的排序和结构体向量的索引，但这些章节可以省略。递归二分查找函数位于末尾，可以省略。

Chapter 14: Sights and Sounds briefly discusses sound files and introduces image processing. An introduction to programming graphical user interfaces is also given, including the creation of a button group. Nested functions are used in the GUI examples. A patch function example uses a structure.

第14章：视觉与声音简要讨论了声音文件，并介绍了图像处理。还介绍了图形用户界面编程，包括创建按钮组。GUI示例中使用了嵌套函数。补丁函数示例使用了结构体。

Chapter 15: Advanced Mathematics covers three basic topics: curve fitting, complex numbers, and integration and differentiation in calculus. Finally, some of the Symbolic Math Toolbox functions are shown, including those that solve equations. This method returns a structure as a result.

第15章：高级数学涵盖三个基本主题：曲线拟合、复数以及微积分中的积分和微分。最后，展示了符号数学工具箱的一些函数，包括求解方程的函数。该方法以结构体作为结果返回。

## Pedagogical Features

## 教学特色

There are several pedagogical tools that are used throughout this book that are intended to make it easier to learn the material. A list of Key Terms covered in each chapter, in sequence, is on the first page.

本书贯穿使用了多种教学工具，旨在使学习材料更加容易。每章按顺序涵盖的关键术语列表在首页。

First, the book takes a conversational tone with sections called Quick Question! These are designed to stimulate thought about the material that has just been covered. A question is posed, and then the answer is given. It will be most beneficial to the reader to try to think about the question before reading the answer! In any case, these sections should not be skipped over as the answers often contain very useful information.

首先，本书采用对话式语气，设有名为“快速问题！”的章节。这些章节旨在激发对刚刚学习材料的思考。先提出一个问题，然后给出答案。读者最好在阅读答案之前先尝试思考问题！无论如何，这些章节不应跳过，因为答案通常包含非常有用的信息。

Practice problems are given throughout the chapters. These are very simple problems that serve as drills of the material just covered.

各章中都给出了练习题。这些是非常简单的问题，用于对刚刚学习的材料进行练习。

When certain problems are introduced, they are solved both using The Programming Concept and The Efficient Method. This facilitates understanding the built-in functions and operators in MATLAB as well as the underlying programming concepts. The Efficient Method boxes highlight methods that will save time for the programmer, and in many cases are faster to execute in MATLAB, as well.

引入某些问题时，既使用“编程概念”也使用“高效方法”来求解。这有助于理解MATLAB中的内置函数和运算符以及底层编程概念。“高效方法”框突出显示能为程序员节省时间的方法，在许多情况下在MATLAB中执行速度也更快。

Additionally, to aid the reader:

此外，为了帮助读者：

- Identifier names (variables and user-defined functions) are shown in *italics* (as are filenames and file extensions).
- MATLAB function names are shown in **bold**.
- Reserved words are shown in **bold and underline**.
- Key important terms are shown in **bold and italic**.

- 标识符名称（变量和用户定义的函数）以*斜体*显示（文件名和文件扩展名亦然）。
- MATLAB函数名称以**粗体**显示。
- 保留字以**粗体和下划线**显示。
- 重要关键术语以**粗体和斜体**显示。

The end-of-chapter summary contains, where applicable, several sections:

章末摘要包含（如适用）几个部分：

- **Common Pitfalls**: A list of common mistakes that are made, and how to avoid them.
- **Programming Style Guidelines**: To encourage the creation of “good” programs that others can actually understand, the programming chapters have guidelines that make programs easier to read and understand, and therefore easier to work with and to modify.
- **MATLAB Reserved Words**: A list of the reserved key words in MATLAB. Throughout the text, these are shown in bold, underlined type.
- **MATLAB Functions and Commands**: A boxed list of the MATLAB built-in functions and commands covered in the chapter, in the order covered. Throughout the text, these are shown in bold type.
- **MATLAB Operators**: A boxed list of the MATLAB operators covered in the chapter in the order covered.
- **Exercises**: A comprehensive set of exercises, ranging from the rote to more engaging applications.

- **常见陷阱**：列出常见错误及如何避免。
- **编程风格指南**：为了鼓励创建他人可以真正理解的“好”程序，编程章节包含使程序更易于阅读和理解（因此也更易于使用和修改）的指南。
- **MATLAB保留字**：MATLAB保留关键字列表。在全文中，这些以粗体下划线类型显示。
- **MATLAB函数和命令**：本章涵盖的MATLAB内置函数和命令的框选列表，按涵盖顺序排列。在全文中，这些以粗体显示。
- **MATLAB运算符**：本章涵盖的MATLAB运算符的框选列表，按涵盖顺序排列。
- **练习**：一套全面的练习，从机械练习到更具吸引力的应用。

## Additional Book Resources

## 其他图书资源

A companion web site is available with downloadable .m files for all examples in the text, at www.elsevierdirect.com/9780123850812. Other book-related resources will also be posted on the web site from time to time.

配套网站提供文中所有示例的可下载.m文件，网址为www.elsevierdirect.com/9780123850812。其他与图书相关的资源也将不定期发布在该网站上。

Additional teaching resources are available for faculty using this book as a text for their course(s). Please visit www.textbooks.elsevier.com to register for access to:

为将本书用作课程教材的教师提供额外教学资源。请访问www.textbooks.elsevier.com注册以获取以下资源：

- Instructor solutions manual for end-of-chapter problems
- Electronic figures from the text for creation of lecture slides
- Downloadable M-files for all examples in the text

- 章末问题的教师解答手册
- 用于创建讲义幻灯片的文中电子图表
- 文中所有示例的可下载M文件

## Acknowledgments

## 致谢

I am indebted to many, many family members, colleagues, mentors, and to numerous students.

我向众多家人、同事、导师以及无数学生表示感谢。

Throughout the last 24 years of coordinating and teaching the basic computation courses for the College of Engineering at Boston University, I have been blessed with many fabulous students as well as graduate teaching fellows and undergraduate teaching assistants. There have been hundreds of teaching assistants over the years, too many to name individually, but I thank them all for their support.

在过去24年中，担任波士顿大学工程学院基础计算课程的协调和教学工作期间，我有幸遇到许多优秀的学生，以及研究生助教和本科生助教。多年来有数百名助教，人数太多无法一一列举，但我感谢他们所有人的支持。

In particular, the following teaching assistants were very helpful in reviewing drafts of the original manuscript and suggesting examples: Edy Tan, Megan Smith, Brandon Phillips, Carly Sherwood, Ashmit Randhawa, Mike Green, Kevin Ryan, and Brian Hsu. For this Second Edition, Brian Hsu and Paul Vermiglio suggested several revisions. Brian Hsu, Jake Herrmann, and Ben Duong contributed exercises. Kevin Ryan created the script to produce the cover illustrations.

特别是，以下助教在审阅原稿草稿和建议示例方面提供了很大帮助：Edy Tan、Megan Smith、Brandon Phillips、Carly Sherwood、Ashmit Randhawa、Mike Green、Kevin Ryan和Brian Hsu。对于第二版，Brian Hsu和Paul Vermiglio提出了若干修订建议。Brian Hsu、Jake Herrmann和Ben Duong贡献了练习题。Kevin Ryan创建了制作封面插图的脚本。

A number of colleagues have been very encouraging through the years. I would especially like to thank my former and current department chairs, Tom Bifano and Ron Roy, for their support and motivation, and Tom for his GUI example suggestions. I am also indebted to my mentors at Boston University, Bill Henneman of the Computer Science Department, and Merrill Ebner of the Department of Manufacturing Engineering, as well as to Bob Cannon from the University of South Carolina.

多年来，许多同事给予了我很大鼓励。我特别感谢我以前和现在的系主任Tom Bifano和Ron Roy，感谢他们的支持和激励，也感谢Tom对GUI示例的建议。我还感谢我在波士顿大学的导师：计算机科学系的Bill Henneman和制造工程系的Merrill Ebner，以及南卡罗来纳大学的Bob Cannon。

I would like to thank all the reviewers of the proposal and drafts of this book. Their comments have been extremely helpful and I hope I have incorporated their suggestions to their satisfaction. In addition to several anonymous reviewers, the reviewers for this edition include:

我要感谢本书提案和草稿的所有评审人。他们的意见非常有帮助，希望我已按他们的意愿采纳了他们的建议。除了几位匿名评审人外，本版的评审人包括：

- Peter Bernard, University of Maryland
- Sanjukta Bhowmick, Pennsylvania State University
- Chris Brown, University of Rochester
- Steven Brown, University of Delaware

- Peter Bernard，马里兰大学
- Sanjukta Bhowmick，宾夕法尼亚州立大学
- Chris Brown，罗切斯特大学
- Steven Brown，特拉华大学





- 安东尼·马斯卡特，亚利桑那大学
- 查尔斯·里德塞尔，内布拉斯加大学林肯分校
- 杰夫·里嫩贝格，密歇根大学
- 理查德·乌尔里希，阿肯色大学

此外，我要感谢艾尔夫维尔为使本书出版付出努力的人员，包括约瑟夫·海顿，出版商；菲奥娜·盖拉蒂，编辑项目经理；玛丽琳·拉什，项目经理；埃里克·德奇科，封面设计师/插画师；以及蒂姆·皮茨，艾尔夫维尔英国的一位出版商。

最后，感谢我家庭的所有成员，尤其是我的父母罗伊·阿特韦和简·康克林，他们从小就鼓励我阅读和写作。还要感谢我的丈夫特德·德温特，在他做这个项目期间，他不仅给予鼓励，还好脾气地承担了周末的家务活！

图像处理部分中特德钓鱼的照片由韦斯·卡格尔拍摄。

# MATLAB简介

### 关键术语

- 提示符
- 程序
- 脚本文件
- 变量
- 赋值语句
- 赋值运算符
- 用户
- 初始化
- 递增
- 递减
- 标识符名
- 保留字
- 关键字
- 助记符
- 默认
- 一元
- 操作数
- 二元
- 科学计数法
- 指数记数法
- 优先级
- 结合性
- 嵌套
- 调用函数
- 参数
- 返回值
- 常量
- 类型
- 类
- 双精度
- 浮点
- 无符号
- 字符
- 字符串
- 类型转换
- 饱和运算
- 随机数
- 种子
- 伪随机
- 字符编码
- 字符集
- 向量
- 矩阵
- 行向量
- 列向量
- 标量
- 元素
- 数组
- 数组运算
- 迭代
- 步长值
- 连接
- 索引
- 下标
- 索引向量
- 转置
- 下标索引
- 矩阵展开
- 线性索引
- 变量向量
- 空向量
- 删除元素
- 三维矩阵

### 目录

| 章节 | 标题 | 页码 |
|---------|-------|------|
| 1.1 | 进入MATLAB | 4 |
| 1.2 | MATLAB桌面环境 | 5 |
| 1.3 | 变量和赋值语句 | 6 |
| 1.4 | 表达式 | 10 |
| 1.5 | 字符和编码 | 19 |
| 1.6 | 向量和矩阵 | 21 |

MATLAB®是一个功能非常强大的软件包，拥有许多用于求解问题和开发图形插图的内置工具。使用MATLAB产品最简单的方法是交互式使用：用户输入一个表达式，MATLAB立即返回结果。也可以在MATLAB中编写脚本和程序，它们本质上是按顺序执行的一组命令。

本章将重点介绍基础知识，包括可用于交互式表达式的许多运算符和内置函数。还将介绍存储值的方法，包括向量和矩阵。

## 1.1 进入MATLAB

MATLAB是一个具有数值、图形和编程功能的数学和图形软件包。它具有执行许多操作的内置函数，并且可以添加工具箱来扩展这些功能（例如，用于信号处理）。有适用于不同硬件平台的版本，包括专业版和学生版。

启动MATLAB软件时，会打开一个窗口，其主部分是命令窗口（参见图1.1）。在命令窗口中，你应该看到：

```
>>
```

>>称为提示符。在学生版中，提示符改为：

```
EDU>>
```

在命令窗口中，可以交互式使用MATLAB。在提示符处，可以输入任何MATLAB命令或表达式，MATLAB将立即返回结果。

也可以在MATLAB中编写包含在脚本文件或M文件中的程序。程序将在第2章中介绍。

以下命令可作为MATLAB的入门，并允许你获取帮助：

- info将显示产品的联系信息。
- demo包含MATLAB某些功能的演示。
- help将解释任何命令；help help将解释help的工作原理。
- helpbrowser打开帮助窗口。
- lookfor在帮助中搜索特定单词或短语。（注意：这可能需要很长时间。）

要退出MATLAB，可以在提示符处输入quit，或者从菜单中选择“文件”，然后选择“退出MATLAB”。

![](img/bc8d48fdf2085fada03ec857f02d9145_19_0.png)

**图1.1 MATLAB命令窗口**

## 1.2 MATLAB桌面环境

除了命令窗口外，还有几个其他窗口可以打开，并且可能默认打开。这里描述的是R2011a版本中这些窗口的默认布局，尽管还有其他可能的配置。不同版本的MATLAB可能默认显示其他配置，布局始终可以自定义。因此，这里将简要描述主要功能。

在命令窗口正上方，有一个当前文件夹的下拉菜单。设置为当前文件夹的文件夹是保存文件的位置。

命令窗口右侧上方是工作区窗口，下方是命令历史记录窗口。命令历史记录窗口显示已输入的命令，不仅包括当前会话（当前命令窗口）中的命令，还包括之前的命令。（工作区窗口将在下一节中描述。）命令窗口左侧是当前文件夹窗口。这显示存储在当前文件夹中的文件。这些文件可以按类型分组，并按名称排序。如果选中了一个文件，底部将显示该文件的信息。

可以通过单击Desktop，或使用每个窗口右上角的图标来更改此默认配置。这些图标包括一个“x”，用于关闭特定窗口，以及一个卷曲箭头，在其初始状态指向右上角，允许取消停靠该窗口。取消停靠后，单击指向右下角的卷曲箭头将重新停靠窗口。

## 1.3 变量和赋值语句

在MATLAB会话或程序中存储值时，使用一个_变量_。工作区窗口显示已创建的变量。创建变量的一种简单方法是使用**赋值语句**。赋值语句的格式是

```
variablename = expression
```

变量始终位于左侧，后跟=符号，即**赋值运算符**（与数学不同，单个等号_不_表示相等），后跟一个表达式。表达式被求值，然后该值存储在变量中。例如，它在命令窗口中显示的方式如下：

```
>> mynum = 6
mynum =
     6
>>
```

这里，**用户**（在MATLAB中工作的人）在提示符处输入了"mynum = 6"，MATLAB将整数6存储在名为_mynum_的变量中，然后显示结果，后跟再次出现的提示符。由于等号是赋值运算符，不表示相等，因此该语句应读作"mynum获得值6"（不"mynum等于6"）。

请注意，变量名必须始终在左侧，表达式在右侧。如果颠倒，将发生错误。

```
>> 6 = mynum
??? 6 = mynum
|
Error: The expression to the left of the equals sign is not a valid
target for an assignment.
>>
```

在语句末尾加上分号会抑制输出。例如，

```
>> res = 9 - 2;
>>
```

这将把右侧表达式的结果值7赋给变量res；它只是不显示该结果。相反，会立即出现另一个提示符。但是，此时在工作区窗口中可以看到变量mynum和res及其值。

语句或表达式中的空格不影响结果，但使其更易于阅读。下面的没有空格的语句将完成与前面的语句完全相同的事情：

```
>> res=9-2;
```

如果在提示符处输入表达式且未将其分配给变量，MATLAB将使用名为ans的默认变量。例如，表达式6 + 3的结果存储在变量ans中。

```
>> 6 + 3
ans =
   9
```

任何在提示符处仅输入表达式时，都会重用此默认变量。

重新输入命令的快捷方法是按向上箭头[symbol]，它将返回之前输入的命令。例如，如果你决定将表达式6 + 3的结果分配给变量"result"而不是使用默认变量ans，则可以按向上箭头，然后按向左箭头来修改命令，而不是重新输入整个语句。

```
>> result = 6 + 3
result =
   9
```

这非常有用，特别是当输入带有错误的长表达式并希望返回以更正它时。

要更改变量，可以使用另一个赋值语句，将不同表达式的值赋给它。例如，考虑以下语句序列：

> **注意**
> 
> 在本文其余部分中，结果后出现的提示符将不再显示。





```
>> mynum = 3
mynum =
3
```

```
>> mynum = 4 + 2
mynum =
6
```

```
>> mynum = mynum + 1
mynum =
7
```

在第一个赋值语句中，值 3 被赋给变量 mynum。在下一个赋值语句中，mynum 被更改为表达式 4 + 2 的值，即 6。在第三个赋值语句中，mynum 再次更改，为表达式 mynum + 1 的结果。由于此时 mynum 的值为 6，该表达式的值为 6 + 1，即 7。

此时，如果输入表达式 mynum + 3，则会使用默认变量 ans，因为该表达式的结果未赋给任何变量。因此，ans 的值变为 10，但 mynum 保持不变（仍为 7）。请注意，只需键入变量名即可显示其值。

```
>> mynum + 3
ans =
10
```

```
>> mynum
mynum =
7
```

### 1.3.1 初始化、递增和递减

变量的值经常会发生变化。将第一个或初始值放入变量中称为初始化变量。

向变量中添加值称为递增。例如，语句

```
mynum = mynum + 1
```

将变量 mynum 递增 1。

### 快速问题！

如何从名为 num 的变量的值中减去 1？这称为递减变量。

答案：

```
num = num - 1
```

### 1.3.2 变量名

变量名是标识符名的一个示例。我们将在后续章节中看到其他标识符名的示例，例如文件名。标识符名的规则是：

- 名称必须以字母开头。之后，名称可以包含字母、数字和下划线字符（例如，value_1），但不能包含空格。

- 名称长度有限制；内置函数 namelengthmax 告诉这个最大长度是多少。

- MATLAB 区分大小写，这意味着大写和小写字母有区别。因此，名为 mynum、MYNUM 和 Mynum 的变量都不同（尽管这会令人困惑，不应这样做）。

- 虽然下划线字符在名称中是有效的，但使用它们可能会导致与 MATLAB 交互的一些程序出现问题，因此一些程序员改用混合大小写（例如，partWeights 而不是 part_weights）

- 有一些称为保留字或关键字的字，不能用作变量名。

- 内置函数的名称可以但不应用作变量名。

此外，变量名应始终具有助记意义，即它们应该有一定的含义。例如，如果变量存储圆的半径，那么 radius 这样的名称是有意义的；x 可能就没有意义。

工作区窗口显示当前命令窗口中创建的变量及其值。

以下命令与变量相关：

- who 显示在此命令窗口中定义的变量（这仅显示变量名）

- whos 显示在此命令窗口中定义的变量（这显示更多关于变量的信息，类似于工作区窗口中的内容）

- clear 清除所有变量，使其不再存在

- clear variablename 清除特定变量

- clear variablename1 variablename2 ... 清除一系列变量（注意：用空格分隔名称）

如果输入 who 或 whos 时没有任何内容显示，则表示没有变量！例如，在 MATLAB 会话开始时，可以创建变量，然后有选择地清除它们（请记住，分号会抑制输出）。

```
>> who
>> mynum = 3;
>> mynum + 5;

>> who
Your variables are:
ans   mynum

>> clear mynum
>> who
Your variables are:
ans
```

## 1.4 表达式

表达式可以使用值、已创建的变量、运算符、内置函数和括号来创建。对于数字，这些可以包括乘法等运算符和三角函数等函数。这样的表达式示例是：

```
>> 2 * sin(1.4)
ans =
 1.9709
```

### 1.4.1 format 函数和省略号

MATLAB 的 **默认** 设置是显示带有小数点的数字，保留四位小数，如上一个示例所示。（默认意味着如果您不另行指定，这就是您得到的结果。）format 命令可用于指定表达式的输出格式。

有许多选项，包括将格式设置为 **短格式**（默认）或 **长格式**。例如，将格式更改为 **长格式** 将导致显示 15 位小数。这将一直有效，直到格式更改回 **短格式**，如下所示。

```
>> format long
>> 2 * sin(1.4)
ans =
 1.970899459796920

>> format short
>> 2 * sin(1.4)
ans =
 1.9709
```

**format** 命令还可用于控制 MATLAB 命令或表达式与结果之间的间距；它可以是 **松散格式**（默认）或 **紧凑格式**。

```
>> format loose
>> 5 * 33
ans =

165
```

```
>> format compact
>> 5 * 33
ans =
165
```

特别长的表达式可以通过输入三个（或更多）句点来延续到下一行，这是续行运算符，即省略号。为此，输入表达式的一部分，后跟一个省略号，然后按 Enter 键，并在下一行继续输入表达式。

```
>> 3 + 55 - 62 + 4 - 5 ...
+ 22 - 1
ans =
16
```

### 1.4.2 运算符

通常有两种运算符：一元运算符，作用于单个值或操作数；二元运算符，作用于两个值或操作数。例如，符号 "-" 既是一元求反运算符，也是二元减法运算符。

以下是可用于数值表达式的一些常见运算符：

- + 加法

- - 求反，减法

- * 乘法

- / 除法（除以，例如，10/5 是 2）

- \ 除法（被除于，例如，5\10 是 2）

- ^ 乘幂（例如，5^2 是 25）

除了显示带小数点的数字外，数字还可以使用科学计数法或指数表示法显示。这使用 e 表示 10 的幂次指数。例如，2 * 10^4 可以写成两种方式：

```
>> 2 * 10^4
ans =
20000
```

```
>> 2e4
ans =
20000
```

### 运算符优先级规则

某些运算符的优先级高于其他运算符。例如，在表达式 4 + 5 * 3 中，乘法优先于加法，因此先将 5 乘以 3，然后将 4 加到结果上。使用括号可以更改表达式中的优先级：

```
>> 4 + 5 * 3
ans =
19

>> (4 + 5) * 3
ans =
27
```

在给定的优先级别中，表达式从左到右求值（这称为结合性）。

嵌套括号是括号内的括号；内层括号中的表达式首先求值。例如，在表达式 5-(6 * (4 + 2)) 中，先执行加法，然后执行乘法，最后执行减法，结果为 -31。括号也可以简单地用于使表达式更清晰。例如，在表达式 ((4 + (3 * 5))-1) 中，括号不是必需的，但用于显示表达式各部分将被求值的顺序。

对于迄今为止介绍的运算符，以下是优先级（从高到低）：

| 符号 | 说明 |
| --- | --- |
| () | 括号 |
| ^ | 乘幂 |
| - | 求反 |
| *, /, \\ | 所有乘法和除法 |
| +, - | 加法和减法 |

### 练习 1.1

考虑以下表达式的结果会是什么，然后输入它们以验证您的答案：

- 4 ^ 2 - 1
- 4 ^ (2 - 1)
- 2 \ 3
- 4 * 2 - 9/3
- 5 - - 3

### 1.4.3 内置函数和帮助

MATLAB 中有许多内置函数。help 命令可用于识别 MATLAB 函数，以及如何使用它们。例如，在命令窗口的提示符下键入 help 将显示帮助主题列表，这些主题是相关函数的组。这是一个非常长的列表；最基本的帮助主题出现在开头。

例如，其中一个列为 `matlab\elfun`；它包括基本数学函数。第一个帮助主题中的另一个是 `matlab\ops`，它显示可用于表达式的运算符。

要查看特定帮助主题中包含的函数列表，请键入 help 后跟主题名称。例如，

```
>> help elfun
```

将显示基本数学函数列表。这是一个非常长的列表，它分为三角函数（默认使用弧度，但有等效函数使用角度）、指数函数、复数函数以及舍入和余数函数。

要了解特定函数的作用以及如何调用它，请键入 help 后跟函数名称。例如，

```
>> help sin
```

将给出 sin 函数的描述。

要调用函数，请给出函数名，后跟在括号中传递给函数的参数。大多数函数随后返回值。例如，要查找 -4 的绝对值，将输入以下表达式：

```
>> abs(-4)
```

这是对函数 abs 的调用。括号中的数字 -4 是参数。值 4 将作为结果返回。

### 快速问题！

如果将函数名（例如 sin）用作变量名，会发生什么？

答案：MATLAB 中允许这样做，但随后在变量被清除之前，sin 无法用作内置函数。例如，检查以下序列：

```
>> sin(3.1)
ans =
0.0416

>> sin = 45
sin =
45
```





## QUICK QUESTION!—CON'D

```
>> sin(3.1)
??? Subscript indices must either be real
positive integers or logicals.
>> who
Your variables are:
ans
>> sin(3.1)
ans =
0.0416
>> clear sin

>> who
Your variables are:
ans
>> sin(3.1)
ans =
0.0416
```

除了三角函数之外，elfun 帮助主题中还包含一些非常有用的舍入和余数函数。其中包括 fix、floor、ceil、round、rem 和 sign。

rem 函数返回除法的余数；例如，13 除以 5 等于 2 余 3，因此该表达式的结果是 3：

```
>> rem(13,5)
ans =
   3
```

## QUICK QUESTION!

如果不小心颠倒了顺序，键入以下内容会发生什么：
rem (5,13)

**答：** rem 函数是一个向其传递两个参数的函数示例。在某些情况下，传递参数的顺序无关紧要，但对于 rem 函数来说，顺序很重要。rem 函数用第一个参数除以第二个参数。在此示例中，第二个参数 13 除以第一个参数 5 等于 0 余 5，因此结果将返回 5。

elfun 帮助主题中的另一个函数是 sign，如果参数为正则返回 1，如果为 0 则返回 0，如果为负则返回 –1。例如，

```
>> sign(-5)
ans =
–1

>> sign(3)
ans =
1
```

## PRACTICE 1.2

使用 help 函数确定舍入函数 fix、floor、ceil 和 round 的功能。通过向函数传递不同值来进行实验，包括一些负值、一些正值，以及一些小于 0.5 和一些大于 0.5 的小数部分。测试函数时，尝试不同类型的参数进行彻底测试非常重要！

## 1.4.4 Constants

变量用于存储可能更改的值，或预先未知值的值。大多数语言也能够存储常量，即预先已知且不可能更改的值。常量值的示例是 pi 或 τ，其值为 3.14159 ...。在 MATLAB 中，有返回某些常量值的函数，其中包括：

- pi: 3.14159...
- i: √-1
- j: √-1
- inf: 无穷大 ∞
- NaN: 代表“不是数字”，例如 0/0 的结果

## QUICK QUESTION!

MATLAB 中没有 e（2.718）的内置常量，那么如何获取该值？
>> exp(1)
ans =
   2.7183
答：使用指数函数 exp，e 或 e^1 等同于 exp(1)。

## 1.4.5 Types

每个表达式或变量都有一个关联的类型。MATLAB 支持许多类型，称为类。类本质上是一种类型与可对该类型值执行的操作的组合。

例如，有用于存储不同种类数字的类型。对于浮点数或实数，换句话说带有小数位的数字（例如，5.3），有两种基本类型：single 和 double。double 类型名称是 double precision 的缩写；它存储的数字比 single 类型更大。MATLAB 对这些数字使用浮点表示法。

有许多整数类型，例如 int8、int16、int32 和 int64。名称中的数字表示存储该类型值所使用的位数。

例如，类型 `int8` 总共使用八位来存储整数及其符号。由于一位用于符号，这意味着七位用于存储实际数字（0 或 1）。还有 *无符号* 整数类型 `uint8`、`uint16`、`uint32` 和 `uint64`。对于这些类型，不存储符号，这意味着整数只能为正数（或 0）。

例如，类型 `uint8` 存储 2^8 或 256 个整数，范围从 0 到 255。另一方面，`int8` 可存储的值范围是从 -128 到 +127。可以通过将类型名称作为字符串（即用单引号括起来）传递给函数 `intmin` 和 `intmax` 来找到任何类型的范围。例如，

```
>> intmin('int8')
ans =
-128
>> intmax('int8')
ans =
127
```

类型名称中的数字越大，可以存储的数字就越大。在大部分需要整数类型的情况下，我们将使用类型 `int32`。

类型 `char` 用于存储单个 *字符*（例如，'x'）或 *字符串*（即字符序列，例如，'cat'）。字符和字符串都用单引号括起来。

类型 `logical` 用于存储 true/false 值。这将在第 3 章中详细说明。

在命令行窗口中创建的变量可以在工作区窗口中查看。在该窗口中，可以看到每个变量的变量名、值和类（本质上是其类型）。工作区窗口中还可以查看变量的其他属性。默认可见的属性取决于 MATLAB 的版本。但是，选择工作区窗口后，单击 视图 可让用户选择要显示的属性。

默认情况下，MATLAB 中的数字存储为类型 `double`。但是，有许多函数可以将值从一种类型转换为另一种类型。这些函数的名称与本节中显示的类型名称相同。这些名称可以用作函数来将值转换为该类型。这称为将值转换为不同类型，或 *类型转换*。例如，要将值从默认类型 `double` 转换为类型 `int32`，将使用函数 `int32`。输入赋值语句

```
>> val = 6 + 3
```

这将导致数字 9 存储在变量 `val` 中，默认类型为 `double`，可以在工作区窗口中看到。随后，赋值语句

```
>> val = int32(val);
```

这将把变量的类型更改为 int32，但不会更改其值。以下是使用两个不同变量的另一个示例。

```
>> num = 6 + 3;
>> numi = int32(num);
>> who

| 名称 | 大小 | 字节 | 类 | 属性 |
|------|------|-------|-------|------------|
| num | 1x1 | 8 | double | |
| numi | 1x1 | 4 | int32 | |
```

为变量使用整数类型的一个原因是节省内存空间。

## QUICK QUESTION!

如果超出特定类型的范围会发生什么？例如，int8 可存储的最大整数是 127，那么如果将较大的整数类型转换为 int8 会发生什么？>> int8(200)

范围中的最低值，其值将为 –128。这称为饱和算法的一个示例

```
>> int8(200)
ans =
127
>> int8(-130)
ans =
-128
```

**答：** 值将是范围中的最大值，在此例中为 127。如果我们改用比...更小的负数

## PRACTICE 1.3

- 计算可以在类型 uint16 和 int16 中存储的整数范围。使用 intmin 和 intmax 验证结果。
- 输入赋值语句并在工作区窗口中查看变量类型。然后，更改其类型并再次查看。

## 1.4.6 Random numbers

在编写用于处理数据的程序且数据尚未可用时，通常首先将数据变量初始化为随机数来测试程序非常有用。MATLAB 有几个生成随机数的内置函数，本节将说明其中一些函数。

随机数生成器或函数并非真正随机。基本上，其工作原理是进程从一个数字开始，该数字称为种子。初始种子通常是预定义的值，或从计算机的内置时钟获取。然后，基于此种子，进程确定下一个“随机数”。下次使用该数字作为种子，生成另一个随机数，以此类推。这些实际上称为 **伪随机**——它们不是真正随机的，因为每次都有一个过程来确定下一个值。

函数 **rand** 可用于生成均匀分布的随机实数；调用它会生成范围从 0 到 1 的一个随机实数。在最简单的形式中，**rand** 函数不传递任何参数。以下是调用 **rand** 函数的两个示例：

```
>> rand
ans =
   0.9501

>> rand
ans =
   0.2311
```

**rand** 函数的种子在每次启动 MATLAB 时都相同，除非更改了初始种子。在较新版本的 MATLAB 中，这是通过 **rng** 函数完成的：

```
>> rng('shuffle')
```

> 注意：在任何给定的 MATLAB 会话中，这只需执行一次以设置种子；然后可以按所示多次使用 **rand** 函数来生成随机数。对于较早版本的 MATLAB，可以改用以下内容：

```
>> rand('state',sum(100*clock))
```

这使用内置 clock 函数返回的当前日期和时间来设置种子。

由于 **rand** 返回范围从 0 到 1 的实数，将结果乘以整数 N 将返回范围从 0 到 N 的随机实数。例如，乘以 10 返回范围从 0 到 10 的实数，因此表达式

`rand*10`

将返回范围从 0 到 10 的结果。

要生成范围从 **low** 到 **high** 的随机实数，首先创建变量 **low** 和 **high**。然后，使用表达式 **rand*(high-low)+low**。例如，序列

```
>> low = 3;
>> high = 5;
>> rand * (high-low) + low
```




将生成一个范围从 3 到 5 的随机实数。

函数 randn 用于生成服从正态分布的随机实数。

### 生成随机整数

由于 rand 函数返回一个实数，可以对其进行四舍五入以生成随机整数。例如，

```
>> round(rand * 10)
```

这将生成一个范围从 0 到 10 的随机整数（rand * 10 将生成一个范围从 0 到 10 的随机实数；对其四舍五入将返回一个整数）。或者，可以生成一个指定范围内的随机整数：

```
>> low = 2;
>> high = 6;
>> round(rand * (high-low) + low)
```

这将生成一个范围从 2 到 6 的随机整数。

> 注意
> 在某些版本的 MATLAB 中，还有一个专门用于生成随机整数的内置函数：在某些情况下是 randint，在其他情况下是 randi。

### 练习 1.4

生成一个随机

- 范围从 0 到 1 的随机实数
- 范围从 0 到 50 的随机实数
- 范围从 10 到 20 的随机实数
- 范围从 1 到 10 的随机整数

## 1.5 字符与编码

MATLAB 中的字符使用单引号表示（例如，‘a’ 或 ‘x’）。引号是表示字符所必需的；没有它们，字母将被解释为变量名。字符使用所谓的字符编码进行排序。在字符编码中，计算机字符集中的所有字符都被放置在一个序列中，并赋予等效的整数值。字符集包括字母表中的所有字母、数字和标点符号；基本上，键盘上的所有键都是字符。特殊字符（例如回车键）也包括在内。因此，‘x’、‘;’ 和 ‘3’ 都是字符。带引号时，‘3’ 是一个字符，而不是数字。

最常见的字符编码是美国信息交换标准代码，即 ASCII。标准 ASCII 有 128 个字符，其等效整数值范围从 0 到 127。前 32 个（整数值 0 到 31）是不可打印字符。字母表中的字母按顺序排列，这意味着 ‘a’ 在 ‘b’ 之前，然后是 ‘c’，依此类推。

可以使用数值函数将字符转换为其等效的数值（例如，double 将转换为双精度值，int32 将使用 32 位转换为整数值）。例如，要将字符 'a' 转换为其数值等效值，可以使用以下语句：

```
>> numequiv = double('a')
numequiv =
   97
```

这将双精度值 97 存储在变量 numequiv 中，这表明字符 'a' 是字符编码中的第 98 个字符（因为等效数字从 0 开始）。用于转换 'a' 的数值类型无关紧要；例如，

```
>> numequiv = int32('a')
```

这也会将整数值 97 存储在变量 numequiv 中。两者之间的唯一区别在于结果变量的类型（第一种情况为 double，第二种情况为 int32）。

函数 char 执行相反的操作；它将任何数字转换为等效字符：

```
>> char(97)
ans =
a
```

注意 显示字符时不会显示引号。

由于字母表中的字母按顺序排列，字符 'b' 的等效值为 98，'c' 为 99，依此类推。可以对字符进行数学运算。例如，要获取字符编码中的下一个字符，可以将 1 加到整数或字符上：

```
>> numequiv = double('a');
>> char(numequiv + 1)
ans =
b
>> 'a' + 2
ans =
   99
```

注意 显示数字与显示字符时格式（缩进）的区别：

```
>> var = 3
var =
   3
>> var = '3'
ans =
   3
```

MATLAB 还处理字符串，即单引号中的字符序列。例如，在字符串上使用 double 函数将显示字符串中所有字符的等效数值：

```
>> double('abcd')
ans =
97 98 99 100
```

要将字符串中的字符在字符编码中“上移”，可以将整数值加到字符串上。例如，以下表达式将移位 1：

```
>> char('abcd' + 1)
ans =
bcde
```

### 练习 1.5

- 查找字符 't' 的数值等效值。
- 查找 112 的字符等效值。

## 1.6 向量和矩阵

向量和矩阵用于存储一组值，所有值的类型都相同。向量可以是行向量或列向量。矩阵可以被视为一个值的表格。矩阵的维度为 r × c，其中 r 是行数，c 是列数。这读作“r 乘以 c”。如果向量有 n 个元素，行向量的维度为 1 × n，列向量的维度为 n × 1。

标量（一个值）的维度为 1 × 1。因此，向量和标量实际上只是矩阵的特殊情况。以下是一些图表，从左到右分别显示了标量、列向量、行向量和矩阵。

![](img/bc8d48fdf2085fada03ec857f02d9145_35_0.png)

标量为 1 × 1，列向量为 3 × 1（三行一列），行向量为 1 × 4（一行四列），矩阵为 2 × 3（两行三列）。这些矩阵中的所有值都存储在所谓的元素中。

MATLAB 是为使用矩阵而编写的；MATLAB 这个名字是“matrix laboratory”的缩写。由于 MATLAB 是为使用矩阵而编写的，因此创建向量和矩阵变量非常容易，并且有许多可用于向量和矩阵的操作和函数。

MATLAB 中的向量相当于其他语言中所谓的一维数组。矩阵相当于二维数组。通常，即使在 MATLAB 中，可对向量或矩阵执行的某些操作也被称为数组操作。术语“数组”也经常用于泛指向量或矩阵。

### 1.6.1 创建行向量

有几种方法可以创建行向量变量。最直接的方法是将想要在向量中的值放在方括号内，并用空格或逗号分隔。例如，这两个赋值语句都创建相同的向量 v：

```
>> v = [1 2 3 4]
v =
1 2 3 4
```

```
>> v = [1,2,3,4]
v =
1 2 3 4
```

这两者都创建一个包含四个元素的行向量变量；每个值都存储在向量的单独元素中。

### 冒号运算符和 linspace 函数

如前面的示例所示，如果向量中的值是等间距的，可以使用冒号运算符遍历这些值。例如，1:5 将生成从 1 到 5 的所有整数：

```
>> vec = 1:5
vec =
1 2 3 4 5
```

注意 在这种情况下，定义向量不需要方括号 [ ]。

使用冒号运算符时，还可以用另一个冒号指定步长值，形式为 (first:step:last)。例如，要创建一个包含从 1 到 9 的所有整数且步长为 2 的向量：

```
>> nv = 1:2:9
nv =
1 3 5 7 9
```

### 快速问题！

如果添加步长值会超过 last 指定的范围，会发生什么情况，例如 1:2:6

答案：这将创建一个包含 1、3 和 5 的向量。将 2 加到 5 上会超过 6，因此向量在 5 处停止；结果将是 1 3 5

### 快速问题！

如何使用冒号运算符生成以下向量？
9 7 5 3 1

**答案：**
9:-2:1

步长运算符可以是负数，因此生成的序列是降序排列。

同样，linspace 函数创建一个线性间距的向量。linspace(x,y,n) 创建一个包含 n 个值的向量，范围从 x 到 y（包含两端）。例如，以下内容创建一个包含五个值的向量，这些值在 3 和 15 之间线性间距（包括 3 和 15）：

```
>> ls = linspace(3,15,5)
ls =
3 6 9 12 15
```

也可以使用现有变量创建向量变量。例如，这里创建了一个新向量，首先包含 nv 的所有值，然后是 ls 的所有值：

```
>> newvec = [nv ls]
newvec =
1 3 5 7 9 3 6 9 12 15
```

这样将两个向量合并在一起以创建一个新向量称为向量连接。

### 引用和修改元素

向量中的元素按顺序编号；每个元素编号称为索引或下标。在 MATLAB 中，索引从 1 开始。通常，向量和矩阵的图表会显示索引。例如，对于先前创建的变量 newvec，元素的索引 1 到 10 显示在向量上方：

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 5 | 7 | 9 | 3 | 6 | 9 | 12 | 15 |

访问向量中的特定元素使用向量变量名和括号中的索引或下标。例如，向量 newvec 中的第五个元素是 9：

```
>> newvec(5)
ans =
9
```




表达式 `newvec(5)` 将被读作 "newvec sub 5"，其中 sub 是下标的缩写。向量的子集（其本身也是一个向量）也可以使用冒号运算符获取。例如，以下语句将获取向量 `newvec` 的第四个到第六个元素，并将结果存储在向量变量 `b` 中：

```
>> b = newvec(4:6)
b =
  7   9   3
```

任何向量都可以用作另一个向量的索引，而不仅仅是使用冒号运算符创建的向量。例如：以下将获取向量 `newvec` 的第一个、第五个和第十个元素：

```
>> newvec([1 5 10])
ans =
  1   9   15
```

向量 [1 5 10] 称为 `index vector`；它指定了被引用的原始向量中的索引。

通过指定索引或下标，可以更改向量元素中存储的值。例如，将前面的向量 `b` 的第二个元素从 9 改为现在存储值 11：

```
>> b(2) = 11
b =
  7   11   3
```

通过引用尚不存在的索引，也可以扩展向量。例如，以下创建一个具有三个元素的向量。

```
>> rv = [3 55 11]
rv =
  3   55   11
```

```
>> rv(4) = 2
rv =
  3   55   11   2
```

如果向量末尾与指定元素之间存在间隙，则用 0 填充。例如，以下再次扩展变量 `rv`：

```
>> rv(6) = 13
rv =
  3   55   11   2   0   13
```

稍后我们将看到，这实际上效率不高，因为可能会花费额外的时间。

### 练习 1.6

思考以下语句和表达式序列将产生什么结果，然后输入它们以验证你的答案：

```
pv = 2:2:8
pv(4) = 33
pv(6) = 11
prac = pv([3:5])
linspace(4,12,3)
```

## 1.6.2 创建列向量

创建列向量的一种方法是将值显式地放在方括号中，并用分号（而不是逗号或空格）分隔：

```
>> c = [1; 2; 3; 4]
c =
1
2
3
4
```

没有直接的方法可以使用冒号运算符来获取列向量。但是，使用任何方法创建的任何行向量都可以 *转置* 以得到列向量。一般来说，矩阵的转置是一个新矩阵，其中行和列互换。对于向量，转置行向量会得到列向量，转置列向量会得到行向量。在 MATLAB 中，内置运算符撇号可用于转置。

```
>> r = 1:3;
>> c = r'
c =
1
2
3
```

## 1.6.3 创建矩阵变量

创建矩阵变量只是创建行向量和列向量变量的推广。也就是说，行内的值由空格或逗号分隔，不同的行由分号分隔。例如，矩阵变量 *mat* 是通过显式键入值创建的：

```
>> mat = [4 3 1 ; 2 5 6]
mat =
4 3 1
2 5 6
```

每行中的值的数量必须始终相同。如果尝试创建一个行中值的数量不同的矩阵，结果将是一条错误消息，例如以下所示：

```
>> mat = [3 5 7; 1 2]
??? Error using ==> vertcat
CAT arguments dimensions are not consistent.
```

也可以使用冒号运算符为行中的值使用迭代器。例如：

```
>> mat = [2:4; 3:5]
mat =
 2   3   4
 3   4   5
```

输入矩阵值时，也可以在每行后按 Enter 键而不是键入分号来指定矩阵中的不同行，例如：

```
>> newmat = [2 6 88
33 5 2]
newmat =
 2    6   88
 33   5    2
```

可以使用 rand 函数创建随机数矩阵。如果向 rand 传递一个单值 n，将创建一个 n×n 矩阵，或者传递两个参数将指定行数和列数：

```
>> rand(2)
ans =
 0.2311    0.4860
 0.6068    0.8913
```

```
>> rand(1,3)
ans =
 0.7621    0.4565    0.0185
```

可以使用 round 生成随机整数矩阵，如前所示：

```
>> round(rand(2,2)*10)
ans =
 1   9
 4   8
```

MATLAB 还具有几个创建特殊矩阵的函数。例如，zeros 函数创建一个全零矩阵，ones 函数创建一个全一矩阵。与 rand 类似，可以传递一个参数（它既是行数也是列数），或两个参数（先是行数，然后是列数）。

```
>> zeros(3)
ans =
0 0 0
0 0 0
0 0 0
```

```
>> ones(2,4)
ans =
1 1 1 1
1 1 1 1
```

其他特殊矩阵函数的示例出现在第 12 章。

## 引用和修改矩阵元素

要引用矩阵元素，请在括号中给出行然后列的下标（始终先行后列）。例如，这创建一个矩阵变量 mat，然后引用 mat 中第二行第三列的值：

```
>> mat = [2:4; 3:5]
mat =
2 3 4
3 4 5
```

```
>> mat(2,3)
ans =
5
```

这称为下标索引；它使用行和列下标。也可以引用矩阵的一个子集。例如，这引用第一和第二行，第二和第三列：

```
>> mat(1:2,2:3)
ans =
3 4
4 5
```

将冒号用于行下标表示所有行（无论有多少行），将冒号用于列下标表示所有列。例如，这引用第一行中的所有列，换句话说就是整个第一行：

```
>> mat(1,:)
ans =
2 3 4
```

这引用整个第二列：

```
>> mat(:, 2)
ans =
 3
 4
```

如果对矩阵使用单个索引，MATLAB 将 **按列展开** 矩阵。例如，对于这里创建的矩阵 intmat，前两个元素来自第一列，最后两个元素来自第二列：

```
>> intmat = [100 77; 28 14]
intmat =
 100   77
  28   14
```

```
>> intmat(1)
ans =
 100
```

```
>> intmat(2)
ans =
 28
```

```
>> intmat(3)
ans =
 77
```

```
>> intmat(4)
ans =
 14
```

这称为 **线性索引**。在处理矩阵时，通常使用下标索引是更好的风格。

可以通过向矩阵元素赋新值来修改单个元素。

```
>> mat = [2:4; 3:5];
>> mat(1,2) = 11
mat =
 2   11   4
 3    4   5
```

也可以更改整行或整列。例如，以下使用向量中的值替换整个第二行。

```
>> mat(2,:) = 5:7
mat =
 2   11   4
 5    6   7
```

> **注意**
> 由于正在修改整行，必须赋予一个长度正确的向量。

要扩展矩阵，不能添加单个元素，因为这意味着每行不再具有相同数量的值。但是，可以添加整行或整列。例如，以下将向矩阵添加第四列。

```
>> mat(:,4) = [9 2]'
mat =
  2   11   4   9
  5    6   7   2
```

就像我们看到的向量一样，如果当前矩阵与正在添加的行或列之间存在间隙，MATLAB 将用零填充。

```
>> mat(4,:) = 2:2:8
mat =
  2   11   4   9
  5    6   7   2
  0   0   0   0
  2   4   6   8
```

## 1.6.4 维度

MATLAB 中的 length 和 size 函数用于查找向量和矩阵的维度。length 函数返回向量中的元素数量。size 函数返回向量或矩阵中的行数和列数。例如，以下向量 vec 有四个元素，因此其长度为 4。它是一个行向量，因此大小为 1×4。

```
>> vec = -2:1
vec =
 -2  -1   0   1
```

```
>> length(vec)
ans =
  4
```

```
>> size(vec)
ans =
  1   4
```

要创建以下矩阵变量 mat，对两行使用迭代器，然后转置矩阵，使其具有三行两列，换句话说，大小为 3×2。

```
>> mat = [1:3; 5:7]'
mat =
  1   5
  2   6
  3   7
```





size 函数先返回行数，再返回列数，因此要将这些值分别存储在独立变量中，我们在赋值语句左侧放置一个包含两个变量的向量。变量 r 存储返回的第一个值，即行数，c 存储列数。

```matlab
>> [r c] = size(mat)
r =
3
c =
2
```

注意
此示例演示了 MATLAB 中一个非常重要且独特的概念：能够在赋值语句左侧使用变量向量。

如果将其作为表达式调用，size 函数会将两个值都返回在一个向量中：

```matlab
>> size(mat)
ans =
3 2
```

对于矩阵，length 函数将返回行数或列数中的较大值（在此例中为行数，3）。

```matlab
>> length(mat)
ans =
3
```

## 快速问题！

如何创建一个与另一个矩阵大小相同的零矩阵？
答案：对于矩阵变量 mat，以下表达式可以实现此目的：
zeros(size(mat))

size 函数返回矩阵的大小，然后将其传递给 zeros 函数，zeros 函数随后返回一个与 mat 大小相同的零矩阵。在此情况下，无需将 size 函数返回的值存储在变量中。

MATLAB 还有一个 numel 函数，用于返回任何数组（向量或矩阵）中的元素总数：

```matlab
>> vec = 9:-2:1
vec =
9 7 5 3 1
```

```matlab
>> numel(vec)
ans =
5
```

```matlab
>> mat = [3:2:7; 9 33 11]
mat = 
 3   5   7 
 9  33  11
```

```matlab
>> numel(mat)
ans = 
 6
```

对于向量，这等同于向量的长度。对于矩阵，它是行数与列数的乘积。

MATLAB 还有一个内置表达式 end，可用于引用向量中的最后一个元素；例如，v(end) 等同于 v(length(v))。对于矩阵，它可以引用最后一行或最后一列。因此，例如，将 end 用于行索引将引用最后一行。

在此情况下，所引用的元素位于最后一行的第一列：

```matlab
>> mat = [1:3; 4:6]'
mat =
 1   4
 2   5
 3   6
```

```matlab
>> mat(end,1)
ans =
 3
```

将 end 用于列索引将引用最后一列（例如，第二行的最后一列）：

```matlab
>> mat(2,end)
ans =
 5
```

这只能用作索引。

## 更改维度

除了转置运算符外，MATLAB 还有几个内置函数可更改矩阵的维度或配置，包括 reshape、fliplr、flipud 和 rot90。

reshape 函数更改矩阵的维度。以下矩阵变量 mat 为 3 x 4；换句话说，它有 12 个元素。

```matlab
>> mat = round(rand(3,4)*100)
 14   61   2   94
 21   28   75   47
 20   20   45   42
```

> **重要**
> 在编程应用中，最好不要假设向量或矩阵的维度是已知的。相反，为了通用起见，应使用 length 或 numel 函数来确定向量中的元素数量，并对矩阵使用 size（并将结果存储在两个变量中）。

这 12 个值也可以排列为 2 x 6 矩阵、6 x 2、4 x 3、1 x 12 或 12 x 1。reshape 函数按列遍历矩阵。例如，在将 mat 重塑为 2 x 6 矩阵时，首先使用原始矩阵第一列中的值（14、21 和 20），然后使用第二列中的值（61、28、20），依此类推。

```matlab
>> reshape(mat,2,6)
ans =
   14   20   28    2   45   47
   21   61   20   75   94   42
```

请注意，在这些示例中 mat 保持不变；相反，结果每次都存储在默认变量 ans 中。

fliplr 函数将矩阵从左到右“翻转”（换句话说，最左侧的列，即第一列，变为最后一列，依此类推），而 flipud 函数将矩阵从上到下翻转。

```matlab
>> mat
mat =
   14   61    2   94
   21   28   75   47
   20   20   45   42
```

```matlab
>> fliplr(mat)
ans =
   94    2   61   14
   47   75   28   21
   42   45   20   20
```

```matlab
>> mat
mat =
   14   61    2   94
   21   28   75   47
   20   20   45   42
```

```matlab
>> flipud(mat)
ans =
   20   20   45   42
   21   28   75   47
   14   61    2   94
```

rot90 函数将矩阵逆时针旋转 90 度，因此例如，右上角的值变为左上角，最后一列变为第一行。

```matlab
>> mat
mat =
  14   61    2   94
  21   28   75   47
  20   20   45   42
```

```matlab
>> rot90(mat)
ans =
  94   47   42
   2   75   45
  61   28   20
  14   21   20
```

## 快速问题！

是否有 rot180 函数？是否有 rot-90 函数（用于顺时针旋转）？
答案：不完全是，但可以向 rot90 函数传递第二个参数，即一个整数 n，函数将旋转 90 * n 度。该整数可以是正数或负数。例如，如果传递 2，函数将旋转矩阵 180 度（因此，这相当于将 rot90 的结果再旋转 90 度）。

```matlab
>> mat
mat =
  14   61    2   94
  21   28   75   47
  20   20   45   42
```

```matlab
>> rot90(mat,2)
ans =
  42   45   20   20
  47   75   28   21
  94    2   61   14
```

如果为 n 传递负数，旋转方向将相反，即顺时针。

```matlab
>> mat
mat =
  14   61    2   94
  21   28   75   47
  20   20   45   42
>> rot90(mat,-1)
ans =
  20   21   14
  20   28   61
  45   75    2
  42   47   94
```

repmat 函数可用于创建矩阵；repmat(mat,m,n) 创建一个更大的矩阵，该矩阵由 mat 的 m x n 副本组成。例如，这是一个 2 x 2 随机矩阵：

```matlab
>> Intmat = round(rand(2) * 100)
Intmat =
  50   34
  96   59
```

将此矩阵作为 3 x 2 矩阵复制六次，将生成 intmat 的以下形式的副本：

| intmat | intmat |
| --- | --- |
| intmat | intmat |
| intmat | intmat |

```matlab
>> repmat(intmat,3,2)
ans =
   50   34   50   34   50   34
   96   59   96   59   96   59
   50   34   50   34   50   34
   96   59   96   59   96   59
   50   34   50   34   50   34
   96   59   96   59   96   59
```

## 1.6.5 将函数与向量和矩阵一起使用

由于 MATLAB 是为处理向量和矩阵而编写的，整个向量或矩阵可以作为参数传递给函数。MATLAB 将对每个元素求值，并返回一个与原始向量或矩阵维度相同的向量或矩阵作为结果。例如，我们可以将以下向量 vec 传递给 abs 函数以获取每个元素的绝对值。

```matlab
>> vec = -3:4
vec =
   -3   -2   -1    0    1    2    3    4

>> abs(vec)
ans =
    3    2    1    0    1    2    3    4
```

原始向量 vec 有八个元素，由于 abs 函数对每个元素求值，因此结果向量也有八个元素。

矩阵也是如此；结果将与输入大小相同：

```matlab
>> mat = round(rand(2,3)*10-5)
mat =
   -3   -2    2
    3    0    4

>> abs(mat)
ans =
    3    2    2
    3    0    4
```

## 1.6.6 空向量

可以使用空方括号创建空向量（即不存储任何值的向量）：

```matlab
>> evec = []
evec =
 []
```

```matlab
>> length(evec)
ans =
 0
```

然后可以通过将值连接或添加到现有向量来向空向量添加值。以下语句获取 evec 中当前的内容（即空），并向其中添加 4。

```matlab
>> evec = [evec 4]
evec =
 4
```

> 注意
> 拥有空向量变量与根本没有该变量是有区别的。

以下语句获取 evec 中当前的内容（即 4），并向其中添加 11。

```matlab
>> evec = [evec 11]
evec =
 4   11
```

可以按需重复此过程多次，从无到有构建向量。有时这是必要的，但通常如果可以避免，这样做不是个好主意，因为这可能非常耗时。

空向量也可用于从向量中删除元素。例如，要从向量中删除第三个元素，可将空向量赋值给它：

```matlab
>> vec = 1:5
vec =
 1   2   3   4   5
```

```matlab
>> vec(3) = []
vec =
 1   2   4   5
```

此向量中的元素现在编号为 1 到 4。

也可以删除向量的子集。例如，

```matlab
>> vec = 1:8
vec =
 1   2   3   4   5   6   7   8
```





>> vec(2:4) = []
vec =
1 5 6 7 8

不能从矩阵中删除单个元素，因为矩阵的每一行必须始终具有相同数量的元素。

>> mat = [7 9 8; 4 6 5]
mat =
7 9 8
4 6 5

>> mat(1,2) = [];
??? Indexed empty matrix assignment is not allowed.

但是，可以从矩阵中删除整行或整列。例如，要删除第二列：

>> mat(:,2) = []
mat =
7 8
4 5

另外，如果使用线性索引与矩阵一起删除元素，矩阵将被重塑为向量。

>> mat = [7 9 8; 4 6 5]
mat =
7 9 8
4 6 5

>> mat(3) = []
mat =
7 4 6 8 5

### 练习 1.7

思考以下语句和表达式序列将产生什么结果，然后输入它们以验证你的答案。

m = [1:4; 3 11 7 2]
m(2,3)
m(:,3)
m(4)
size(m)

numel(m)
reshape(m,1,numel(m))
vec = m(:);
vec(2) = 5
vec(3) = []
vec(5) = 8
vec = [ vec 11]

## 1.6.7 三维矩阵

目前为止显示的矩阵都是二维的；这些矩阵有行和列。然而，MATLAB 中的矩阵并不局限于二维。事实上，在第 14 章中，我们将看到使用三维矩阵的图像应用。对于三维矩阵，可以想象一个二维矩阵平放在页面上，然后第三维由其上方的更多页面组成（因此，它们相互堆叠）。

下面是创建三维矩阵的示例。首先，创建一个二维矩阵 mat。通过上下翻转和左右翻转对其进行修改。这个新矩阵 newm 通过扩展作为原矩阵的第三维。请注意，最终得到的矩阵有两层，每层的大小为 3 x 5。生成的三维矩阵尺寸为 3 x 5 x 2。

>> mat = reshape(1:15,3,5)
mat =
  1   4   7  10  13
  2   5   8  11  14
  3   6   9  12  15

>> newm = fliplr(flipud(mat))
newm =
 15  12   9   6   3
 14  11   8   5   2
 13  10   7   4   1

>> mat(:,:,2) = newm
mat(:,:,1) =
  1   4   7  10  13
  2   5   8  11  14
  3   6   9  12  15

mat(:,:,2) =
    15   12    9    6    3
    14   11    8    5    2
    13   10    7    4    1

>> size(mat)

ans =
     3     5     2

三维矩阵也可以通过一开始就指定三个维度来使用 zeros、ones 和 rand 函数创建（例如，zeros(3,5,2)）。除非另有说明，在本书的其余部分中，“矩阵”将被假定为二维。

## 摘要

## 常见陷阱

学习编程时，出现简单的拼写错误和混淆必要的标点符号是很常见的。下面给出了一些非常常见的错误示例。其中包括：

- 在变量名中加入空格
- 混淆赋值语句的格式，将其写为 `expression = variablename` 而不是 `variablename = expression`
- 变量名必须始终位于左侧。
- 将内置函数名用作变量名，然后尝试使用该函数
- 混淆两个除法运算符 `/` 和 `\`
- 忘记运算符优先级规则
- 混淆传递给函数的参数顺序——例如，要计算 10 除以 3 的余数，使用 rem(3,10) 而不是 rem(10,3)
- 测试函数时不使用不同类型的参数
- 尝试创建每行值数量不相同的矩阵
- 忘记使用括号将参数传递给函数（例如，使用 “fix 2.3” 而不是 “fix(2.3)”）。犯此错误时，MATLAB 会返回每个字符的 ASCII 等效值。（发生的情况是，它被解释为字符串的函数，“fix(2.3)”。）

## 编程风格指南

遵循这些指南将使您的代码更易于阅读和理解，因此也更易于使用和修改。

- 使用助记符变量名（有意义的名称，例如使用 radius 而不是 xyz）。
- 虽然名为 result 和 RESULT 的变量不同，但为不同变量使用相同的单词会令人困惑。
- 不要使用内置函数名作为变量名。
- 如果需要不同的随机数集，请设置 rand 函数的种子。
- 如果可能，请尽量不要扩展向量或矩阵，因为这效率不高。
- 引用矩阵中的元素时，不要只使用单个索引；而是同时使用行索引和列索引（使用下标索引而不是线性索引）。
- 一般来说，绝不要假设已知任何数组（向量或矩阵）的维度。相反，请使用函数 length 或 numel 来确定向量中的元素数量，并使用函数 size 来处理矩阵。

len = length(vec);

[r c] = size(mat);

| MATLAB 函数和命令 | | |
|---|---|---|
| info | i | rand |
| demo | j | rng |
| help | inf | clock |
| lookfor | NaN | randint |
| quit | exp | randi |
| namelengthmax | single | randn |
| who | double | linspace |
| whos | int8 | zeros |
| clear | int16 | ones |
| format | int32 | length |
| sin | int64 | size |
| abs | uint8 | numel |
| fix | uint16 | end |
| floor | uint32 | reshape |
| cell | uint64 | fliplr |
| round | intmax | flipud |
| rem | intmin | rot90 |
| sign | char | repmat |
| pi | logical | |

| MATLAB 运算符 | | |
|---|---|---|
| 赋值 = | 乘法 * | 取负 - |
| 省略号 ... | 幂运算 ^ | 冒号 : |
| 续行 ... | 除以 / | 转置 ' |
| 加法 + | 左除 \ | |
| 减法 - | 括号 ( ) | |

## 练习

- 1. 创建一个变量来存储硅的原子量（28.085）。
- 2. 创建一个变量 myage 并将你的年龄存储在其中。从变量的值中减去 1。向变量的值中加上 2。
- 3. 使用内置函数 namelengthmax 来查找在你的 MATLAB 版本中，标识符名称最多可以有多少个字符。
- 4. 更详细地探索 format 命令。使用 help format 查找选项。尝试使用 format bank 来显示美元金额。

- 5. 找到一个 format 选项，使其产生以下输出格式：

>> 5/16 + 2/7
ans =
67/112

- 6. 思考以下表达式的结果，然后输入它们以验证你的答案。

25 / 4 * 4
3 + 4 ^ 2
4 \ 12 + 4
3 ^ 2
(5 - 2) * 3

- 7. 三个并联电阻 R_1、R_2 和 R_3 的合电阻 R_T 由以下公式给出

$$R_T = \frac{1}{\frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3}}$$

为三个电阻创建变量并为每个变量存储值，然后计算合电阻。

随着世界变得更加“扁平”，工程师和科学家能够与世界其他地区的同事合作变得越来越重要。将数据从一个单位系统正确转换到另一个单位系统（例如，从公制系统转换到美制系统或反之）至关重要。

- 8. 创建一个变量 pounds 来存储磅重。将其转换为千克并将结果赋给变量 kilos。转换系数是 1 千克 = 2.2 磅。
- 9. 创建一个变量 tempf 来存储华氏温度（F）。将其转换为摄氏温度（C）并将结果存储在变量 tempc 中。转换系数是 C = (F – 32) * 5/9。
- 10. 找到另一个可在单位系统之间转换的量。
- 11. 函数 sin 计算并返回弧度角的正弦值。使用 help elfun 查找返回角度正弦值的函数名称。验证调用该函数并向其传递 90 度的结果是否为 1。
- 12. 向量可以由其直角坐标 x 和 y 表示，也可以由其极坐标 r 和 θ 表示。它们之间的关系由以下方程给出：



x = r * cos (theta)
y = r * sin (theta)

将极坐标的值赋给变量 r 和 theta。然后，使用这些值，将相应的直角坐标赋给变量 x 和 y。

13. 风常常会让空气感觉比实际温度更冷。风寒指数（WCF）衡量在给定气温 T（华氏度）和风速 V（英里/小时）下感觉有多冷。WCF 的一个公式是：

```
WCF = 35.7 + 0.6 T - 35.7 (V^0.16) + 0.43 T (V^0.16)
```

- 创建温度 T 和风速 V 的变量，然后使用此公式计算 WCF

14. 使用 help elfun 或通过实验来回答以下问题：

- fix(3.5) 是否与 floor(3.5) 相同？
- fix(3.4) 是否与 fix(-3.4) 相同？
- fix(3.2) 是否与 floor(3.2) 相同？
- fix(-3.2) 是否与 floor(-3.2) 相同？
- fix(-3.2) 是否与 ceil(-3.2) 相同？

15. 为以下内容编写 MATLAB 表达式：

```
sqrt(19)
3^12
tan(pi)
```

16. 使用 intmin 和 intmax 确定可以存储在 uint32 和 uint64 类型中的值的范围。

17. 对于实数类型，是否有 intmin 和 intmax 的等价函数？使用 help 查找。

18. 将带有小数位的数字存储在 double 变量（默认类型）中。将该变量转换为 int32 类型，并将结果存储在新变量中。

19. 生成一个随机

- 0 到 1 之间的实数
- 0 到 20 之间的实数
- 20 到 50 之间的实数
- 0 到 10 之间的整数
- 0 到 11 之间的整数
- 50 到 100 之间的整数

20. 打开一个新的命令行窗口，输入 rand 以获取一个随机实数。记下该数字。然后，退出 MATLAB 并重复此操作，再次记下随机数；它应该与之前相同。最后，退出 MATLAB 并再次打开一个新的命令行窗口。这次，在生成随机数之前更改种子；它应该与之前不同。

21. 在 ASCII 字符编码中，字母按顺序排列；例如，‘a’ 在 ‘b’ 之前，‘A’ 也在 ‘B’ 之前。然而，小写字母和大写字母哪个在前？

22. 将字符串 ‘xyz’ 在字符编码中向上移动两个字符。

23. 使用冒号运算符，创建以下行向量：

3 4 5 6

1.0000 1.5000 2.0000 2.5000 3.0000

5 4 3 2

24. 使用 linspace 函数，创建以下行向量：

4 6 8

-3 -6 -9 -12 -15

9 7 5

25. 使用 linspace 和冒号运算符分别两次创建以下行向量：

1 2 3 4 5 6 7 8 9 10

2 7 12

26. 创建一个变量 myend，存储 8 到 12 之间的随机整数。

27. 使用冒号运算符，创建一个从 1 到 myend、步长为 3 的向量。

28. 使用冒号运算符和转置运算符，创建一个列向量，其值从 -1 到 1，步长为 0.2。

29. 编写一个表达式，仅引用向量中奇数编号的元素，无论向量长度如何。在同时包含奇数个和偶数个元素的向量上测试您的表达式。

30. 创建一个向量变量 vec；它可以是任意长度。然后，编写赋值语句，将向量的前半部分存储在一个变量中，将后半部分存储在另一个变量中。确保您的赋值语句是通用的，无论 vec 包含偶数个还是奇数个元素都适用。（提示：使用诸如 fix 之类的舍入函数。）

- 0 到 1 之间的实数，每个
- 0 到 10 之间的实数，每个
- 5 到 20 之间的整数，每个

31. 创建一个变量 rows，其值为 1 到 5 之间的随机整数。创建一个变量 cols，其值为 1 到 5 之间的随机整数。创建一个全零矩阵，其维度由 rows 和 cols 的值给定。

**32.** 找到一种 *高效* 的方法来生成以下矩阵：

```
mat =
  7   8   9  10
 12  10   8   6
```

然后，针对矩阵 *mat*，给出以下表达式：
- 引用第一行第三列的元素
- 引用整个第二行
- 引用前两列

**33.** 创建一个 \(2 \times 3\) 矩阵变量 *mymat*。将此矩阵变量传递给以下每个函数，并确保您理解结果：*fliplr*、*flipud* 和 *rot90*。您可以以多少种不同的方式 **重塑** 它？

**34.** 创建一个 \(4 \times 2\) 的全零矩阵并将其存储在变量中。然后，将矩阵中的第二行替换为由 3 和 6 组成的向量。

**35.** 创建一个向量 *x*，包含从 \(-\pi\) 到 \(+\pi\) 范围内的 20 个等间距点。创建一个 y 向量，其值为 sin(x)。

**36.** 创建一个 \(3 \times 5\) 的随机整数矩阵，每个元素在 -5 到 5 之间。获取每个元素的 *sign*。

**37.** 创建一个 \(4 \times 6\) 的随机整数矩阵，每个元素在 -5 到 5 之间；将其存储在变量中。创建另一个矩阵，存储原始矩阵中每个对应元素的绝对值。

**38.** 创建一个 \(3 \times 5\) 的随机实数矩阵。删除第三行。

**39.** 创建一个向量变量 *vec*。找出尽可能多的表达式来引用向量中的最后一个元素，而不假设您知道它有多少个元素（即，使您的表达式具有通用性）。

**40.** 创建一个矩阵变量 *mat*。找出尽可能多的表达式来引用矩阵中的最后一个元素，而不假设您知道它有多少个元素、行或列（即，使您的表达式具有通用性）。

**41.** 创建一个三维矩阵并获取其 *size*。

**42.** 内置函数 *clock* 返回一个包含六个元素的向量：前三个元素是当前日期（年、月、日），最后三个元素表示当前时间（小时、分钟、秒）。秒是实数，但其他所有元素都是整数。将 *clock* 的结果存储在名为 *myc* 的变量中。然后，将该变量的前三个元素存储在变量 *today* 中，将最后三个元素存储在变量 *now* 中。对向量变量 *now* 使用 *fix* 函数，以获取当前时间的整数部分。

# MATLAB 编程入门

| 计算机程序 | 脚本文件 | 标记 |
|---|---|---|
| 脚本 | 文档 | 线型 |
| 算法 | 注释 | 切换 |
| 自顶向下设计 | 输入/输出（I/O） | 模式 |
| 外部文件 | 用户 | 追加 |
| 默认输入设备 | 空字符串 | 用户定义函数 |
| 提示 | 错误消息 | 控制 |
| 默认输出设备 | 格式 | 函数头 |
| 执行/运行 | 格式字符串 | 输出参数 |
| 高级语言 | 占位符 | 输入参数 |
| 机器语言 | 转换字符 | 函数体 |
| 可执行文件 | 换行符 | 函数定义 |
| 编译器 | 字段宽度 | 程序 |
| 源代码 | 前导空格 | 局部变量 |
| 目标代码 | 尾随零 | |

- 2.1 算法 ..... 46
- 2.2 MATLAB 脚本 ..... 47
- 2.3 输入和输出 ..... 49
- 2.4 带有输入和输出的脚本 ..... 57
- 2.5 生成和自定义简单图形的脚本：58
- 2.6 文件输入/输出简介（加载和保存）... 63
- 2.7 返回单个值的用户定义函数..... 68

我们现在已在命令行窗口中交互式使用了 MATLAB® 产品。当只需要进行简单计算时，这已经足够。然而，在许多情况下，在获得最终结果之前需要进行相当多的步骤。在这些情况下，将语句组合在一起形成所谓的计算机程序会更方便。

在本章中，我们将介绍最简单的 MATLAB 程序，称为脚本。用于自定义简单图形的脚本示例将阐释这一概念。将介绍输入，包括来自文件和来自用户的输入。

还将介绍向文件和屏幕的输出。最后，将描述计算并返回值的用户定义函数。这些主题作为编程的入门，将在第 6 章中进一步展开。

### 2.1 算法

在编写任何计算机程序之前，首先概述所需步骤是有用的。算法是解决问题所需的步骤序列。在模块化编程方法中，问题的解决方案被分解为独立的步骤，然后每个步骤进一步细化，直到生成的步骤足够小，成为可管理的任务。这称为自顶向下设计方法。

作为一个简单示例，考虑计算圆面积的问题。首先，有必要确定解决问题所需的信息，在此例中即圆的半径。接下来，给定圆的半径，即可计算圆的面积。最后，计算出面积后，必须以某种方式显示它。基本算法则为三个步骤：

- 获取输入：半径
- 计算结果：面积
- 显示输出

即使是如此简单的算法，也可以进一步细化每个步骤。当编写程序来实现此算法时，步骤如下：

- 输入来自哪里？两种可能的选择是：来自磁盘上的外部文件，或来自用户（运行程序的人），通过从键盘输入数字。对于每个系统，其中一种将是默认输入设备（这意味着，除非另有说明，输入就来自这里！）。如果用户需要输入半径，则必须告诉用户输入半径（以及单位）。告诉用户输入什么称为提示。因此，输入步骤实际上变为两个步骤：提示用户输入半径，然后将其读入程序。
- 要计算面积，需要公式。在此例中，圆的面积是 π 乘以半径的平方。因此，程序中需要 π 常数的值。
- 输出发往何处？有两种可能性：（1）发往外部文件或（2）发往屏幕。取决于系统，其中一种将是默认输出设备。在显示程序输出时，应尽可能提供信息。换句话说，不应只打印面积（仅数字），而应以友好的句子格式打印。此外，为了使输出更加清晰，还应打印输入。例如，输出可能是句子：“对于半径为 1 英寸的圆，面积为 3.1416 平方英寸。”




## 2.2 MATLAB 脚本

对于大多数程序，基本算法由前面概述的三个步骤组成：

- 1. 获取输入
- 2. 计算结果
- 3. 显示结果

由此可见，即使是最简单的问题解决方案，此后也可以进一步改进。

一旦问题已被分析，且其解决方案的算法已被编写和改进，问题便会用特定的编程语言来编写。计算机程序是一系列用特定语言编写的、用于完成任务的指令。执行或运行程序，就是让计算机实际按顺序遵循这些指令。

高级语言具有类似英语的命令和函数，例如“打印此内容”或“如果 i < 5，执行某操作”。然而，计算机只能解释用其机器语言编写的命令。因此，用高级语言编写的程序必须在计算机实际执行程序中的指令序列之前被翻译成机器语言。执行从高级语言到可执行文件这种翻译的程序称为编译器。原始程序称为源代码，生成的可执行程序称为目标代码。

相比之下，解释器会逐行检查代码，并在过程中执行每个命令。MATLAB 使用所谓的脚本文件或 M 文件（之所以这样命名是因为文件名的扩展名是 .m）。这些脚本文件是被解释而非编译的。因此，正确的术语是这些是脚本，而不是程序。然而，许多人对这些术语的使用比较宽松，MATLAB 自身的文档也将脚本称为程序。在本书中，我们将保留“program”一词，用于指一组脚本和函数，如第 2.7 节简要描述，随后在第 6 章详细说明。

脚本是存储在 M 文件中并保存的一系列 MATLAB 指令。脚本的内容可以使用 type 命令在命令窗口中显示。只需输入文件名（不带 .m 扩展名）即可执行或运行脚本。

在创建脚本之前，请确保当前文件夹（早期版本中称为“当前目录”）已设置为要保存文件的文件夹。

要创建脚本，请单击“文件”，然后单击“新建”，再单击“脚本”。（在早期版本的 MATLAB 中，单击“文件”，然后单击“新建”，再单击“M 文件”。）将出现一个名为“编辑器”的新窗口。要创建新脚本，只需输入语句序列（请注意，行号将出现在左侧）。

完成后，使用“文件”然后“保存”来保存文件。确保文件名带有 .m 扩展名（这应为默认设置）。文件名的规则与变量相同（必须以字母开头，之后可以是字母、数字或下划线）。例如，我们现在将创建一个名为 script1.m 的脚本，用于计算圆的面积。它为半径赋值，然后根据该半径计算面积。

在本文中，脚本将显示在一个框中，框顶部是 M 文件的名称。

```
script1.m

radius = 5
area = pi * (radius^2)
```

在命令窗口中，可以显示和执行脚本的内容。type 命令显示名为 script1.m 的文件的内容；请注意，不包括 .m。

```
>> type script1
radius = 5
area = pi * (radius^2)
```

脚本编写完成后，有两种查看方式：要么打开编辑器窗口查看，要么像这里所示使用 type 命令在命令窗口中显示它。

要实际运行或执行脚本，请在提示符处输入文件名（同样不带 .m）。执行时，将显示两个赋值语句的结果，因为两条语句的输出均未被抑制。

```
>> script1
radius =
    5
area =
   78.5398
```

脚本执行后，您可能会发现想对其进行更改（尤其是如果有错误的话！）。要编辑现有文件，有几种打开方法。最简单的是：

- 单击“文件”，然后单击“打开”，再单击文件名。
- 在“当前文件夹”窗口中，双击文件列表中的文件名。

### 2.2.1 文档

非常重要的是所有脚本都要**文档化**得当，以便人们可以了解脚本的作用及其完成任务的方式。文档化脚本的一种方法是在其中插入**注释**。在 MATLAB 中，注释是从 % 符号到该行末尾的任何内容。执行脚本时，注释会被完全忽略。要插入注释，只需在行首输入 % 符号，或选择注释行，然后单击“文本”，再单击“注释”，编辑器就会为注释插入 % 符号。

例如，之前计算圆面积的脚本可以修改为包含注释：

```
script1b.m

% This script calculates the area of a circle

% First the radius is assigned
radius = 5
% The area is calculated based on the radius
area = pi * (radius^2)
```

脚本开头的第一个注释描述了脚本的作用。然后，在整个脚本中，注释描述脚本的不同部分（不过，通常不是每一行都有一个注释！）。注释不影响脚本的功能，因此此脚本的输出将与之前版本相同。

MATLAB 中的 **help** 命令既适用于脚本，也适用于内置函数。将显示第一个注释块（定义为开头的连续行）。例如，对于 *script1b*：

```
>> help script1b

This script calculates the area of a circle
```

在脚本的前两个注释之间插入空行的原因是，否则两者都会被解释为一个连续注释，并且两行都会用 **help** 显示。第一个注释行称为“H1 行”；函数 *lookfor* 搜索的就是它。

### 实践 2.1

编写一个脚本来计算矩形的面积。请务必为脚本添加注释。

## 2.3 输入和输出

如果之前的脚本更通用，将更有用；例如，如果半径值可以从外部源读取，而不是在脚本中赋值。此外，最好让脚本以友好且信息丰富的方式打印输出。完成这些任务的语句称为*输入/输出*语句，简称 I/O。虽然为了简单起见，这里将从命令窗口显示输入和输出语句的示例，但这些语句在脚本中最有意义。

### 2.3.1 输入函数

输入语句从默认或标准输入设备读取值。在大多数系统中，默认输入设备是键盘，因此输入语句读取由*用户*（即运行脚本的人）输入的值。为了让用户知道应该输入什么，脚本必须先提示用户输入指定的值。

MATLAB 中最简单的输入函数称为 *input*。*input* 函数用于赋值语句中。要调用它，传递一个字符串作为将在屏幕上出现的提示，用户输入的任何内容都将存储在赋值语句左侧命名的变量中。为了方便阅读提示，在提示后加上冒号和一个空格很有用。例如，

```
>> rad = input('Enter the radius: ')
Enter the radius: 5
rad =
   5
```

如果需要字符或字符串输入，必须将 's' 作为第二个参数添加到 *input 函数*中：

```
>> letter = input('Enter a char: ','s')
Enter a char: g
letter =
g
```

如果用户在按 Enter 键前只输入空格或制表符，则它们会被忽略，并且*空字符串*将存储在变量中：

```
>> mychar = input('Enter a character: ','s')
Enter a character:
mychar =
''
```

但是，如果在其他字符之前输入空格，则它们会包含在字符串中。在下一个示例中，用户在输入 "go" 之前按了四次空格键。*length* 函数返回字符串中的字符数。

```
>> mystr = input('Enter a string: ','s')
Enter a string:    go
mystr =
go
```

```
>> length(mystr)
ans =
   6
```

注意：虽然通常字符或字符串周围有引号，但在这里显示引号是为了演示字符串内部没有内容。




### 快速问题！

如果用户在其他字符后输入空格，结果会怎样？例如，这里用户输入了 "xyz "（四个空格）：

```
>> mychar = input('Enter char: ', 's')
Enter char: xyz
mychar =
xyz
```

```
>> length(mychar)
ans =
7
```

可以通过在命令窗口中使用鼠标选中变量的值来查看长度。xyz 和四个空格都会被选中。

答案：空格字符会被存储在字符串变量中。在之前的示例中很难看出，但从字符串的长度可以清楚地看出。

用户也可以在字符串周围输入引号，而不是在调用 input 函数时包含第二个参数 's'。

```
>> name = input('Enter your name: ')
Enter your name: 'Stormy'
name =
Stormy
```

但是，这假设用户知道这样做，因此最好在 input 函数本身中指明需要字符输入。另外，如果指定了 's' 且用户输入了引号，这些引号将成为字符串的一部分。

```
>> name = input('Enter your name: ', 's')
Enter your name: 'Stormy'
name =
'Stormy'
>> length(name)
ans =
8
```

注意如果未指定字符串输入，但用户输入了字母而不是数字，会发生什么。

```
>> num = input('Enter a number: ')
Enter a number: t
??? Error using ==> input
Undefined function or variable 't'.
Enter a number: 3
num =
3
```

MATLAB 给出了一个 **错误消息** 并重复了提示。但是，如果 `t` 是变量的名称，MATLAB 将使用其值作为输入。

```
>> t = 11;
>> num = input('Enter a number: ')
Enter a number: t
num =
    11
```

如果需要多个输入，则需要分离的输入语句。例如，

```
>> x = input('Enter the x coordinate: ');
>> y = input('Enter the y coordinate: ');
```

通常，通过在赋值语句末尾加上分号来抑制输入语句的结果。

## 练习 2.2

创建一个脚本，提示用户输入温度，然后输入 'F' 或 'C'，并将两个输入都存储在变量中。例如，执行时会是这样（假设用户输入 85 然后输入 F）：

```
Enter the temperature: 85
Is that F or C?: F
```

## 2.3.2 输出语句：disp 和 fprintf

输出语句显示字符串和/或表达式的结果，并可以允许 **格式化**，即自定义显示方式。MATLAB 中最简单的输出函数是 **disp**，用于显示表达式或字符串的结果，而不向默认变量 **ans** 赋任何值。但是，**disp** 不允许格式化。例如，

```
>> disp('Hello')
Hello
```

```
>> disp(4^3)
64
```

可以使用 **fprintf** 函数将格式化输出打印到屏幕上。例如，

```
>> fprintf('The value is %d, for sure!\n',4^3)
The value is 64, for sure!
>>
```

对于 **fprintf** 函数，首先传递一个字符串（称为 **格式字符串**），其中包含要打印的任何文本以及要打印的表达式的格式化信息。在此示例中，%d 是格式信息的一个示例。

%d 有时被称为占位符，因为它指定了字符串后面的表达式的值将打印在哪里。占位符中的字符称为转换字符，它指定正在打印的值的类型。还有其他占位符，但以下是简单占位符的列表：

- %d 整数（实际上代表十进制整数）
- %f 浮点数（实数）
- %c 单个字符
- %s 字符串

字符串末尾的字符 '\n' 是一个称为换行符的特殊字符。打印时，随后的输出会移到下一行。

### 快速问题！

如果 fprintf 语句末尾省略了换行符，你认为会发生什么？

答案：如果没有它，下一个提示将出现在输出的同一行上。它仍然是一个提示，因此可以输入表达式，但看起来很乱，如下所示。

```
>> fprintf('The value is %d, surely!', ...
4^3)
The value is 64, surely!>> 5 + 3
ans = 8
```

但是，请注意，使用 disp 函数时，提示始终会出现在下一行：

```
>> disp('Hi')
Hi
>>
```

另外，请注意，省略号可以用在字符串后面，但不能用在中间。

### 快速问题！

如何在输出中获得一个空行？

答案：连续使用两个换行符。

```
>> fprintf('The value is %d\n\nOK!\n', 4^3)
```

The value is 64
OK!

请注意，换行符也可以用在输入语句的提示中。例如，

```
>> x = input('Enter the \nx coordinate: ');
Enter the
x coordinate: 4
```

但是，这是输入语句提示中允许的唯一格式字符。

这也指出，换行符可以出现在字符串的任何位置；打印时，输出会移到下一行。

要打印两个值，格式字符串中会有两个占位符，格式字符串后面会有两个表达式。表达式按顺序填充占位符。

```
>> fprintf('The int is %d and the char is %c\n', ...
33 - 2, 'x')
The int is 31 and the char is x
```

注意：如果字段宽度大于必要，则会打印前导空格；如果指定的小数位数多于必要，则会打印尾随零。

在 fprintf 的占位符中还可以包含字段宽度，它指定打印时总共使用多少个字符。例如，%5d 表示打印整数时的字段宽度为 5，%10d 表示打印字符串时的字段宽度为 10。对于浮点数，还可以指定小数位数；例如，%6.2f 表示字段宽度为 6（包括小数点和两个小数位），并带有两个小数位。对于浮点数，也可以只指定小数位数；例如，%3f 表示三个小数位，无论字段宽度如何。

```
>> fprintf('The int is %3d and the float is %6.2f\n', 5, 4.9)
The int is   5 and the float is   4.90
```

### 快速问题！

如果你尝试在字段宽度为 3 且带有两个小数位的情况下打印 1234.5678（使用以下语句），你认为会发生什么？

```
>> fprintf('%3.2f\n', 1234.5678)
```

答案：它会打印完整的 1234，但将小数四舍五入到两位，即，

1234.57

如果字段宽度不足以打印数字，字段宽度会增加。基本上，截断数字会产生误导性结果，但四舍五入小数位数不会对数字造成太大变化。

### 快速问题！

如果你使用 %d 转换字符，但试图打印一个实数，会发生什么？

答案：MATLAB 将使用指数表示法显示结果。

```
>> fprintf('%d\n', 1234567.89)
1.234568e+006
```

注意：如果你想要指数表示法，这不是正确的方法；相反，有可用的转换字符。使用帮助浏览器查看此选项以及许多其他选项！

格式字符串有许多其他选项。例如，被打印的值可以在字段宽度内使用减号左对齐。以下示例显示了使用 %5d 和使用 %-5d 打印整数 3 之间的区别。下面的 x 用于显示间距。

```
>> fprintf('The integer is xx%5dxx and xx=%-5dxx\n',3,3)
The integer is xx   3xx and xx=3   xx
```

另外，可以通过指定“小数位数”来截断字符串：

```
>> fprintf('The string is %s or %.2s\n', 'street', 'street')
The string is street or st
```

除了换行符之外，还可以在格式字符串中打印几个特殊字符。要打印斜杠，使用两个连续的斜杠；同样，要打印单引号，使用两个连续的单引号。此外，\t 是制表符。

```
>> fprintf('Try this out: tab\t quote '' slash \\ slash \\\n')
Try this out: tab quote slash\
```

## 打印向量和矩阵

对于向量，如果格式字符串中包含转换字符和换行符，则无论向量本身是行向量还是列向量，它都将按列打印。

```
>> vec = 2:5;
>> fprintf('%d\n', vec)
2
3
4
5
```

如果没有换行符，它将按行打印，但下一个提示将出现在同一行上：

```
>> fprintf('%d', vec)
2345>>
```

但是，在脚本中，可以打印一个单独的换行符来避免此问题。将数字用空格分隔也是更好的做法。

```
% This demonstrates printing a vector
vec = 2:5;
fprintf('%d ', vec)
fprintf('\n')
```

```
>> printvec
2 3 4 5
>>
```

如果已知向量中的元素数量，可以指定那么多个转换字符，然后加上换行符：

```
>> fprintf('%d %d %d %d\n', vec)
2 3 4 5
```





然而，这并不十分通用，因此并不推荐。

对于矩阵，MATLAB 会按列展开矩阵。例如，请考虑下面这个随机的 2 x 3 矩阵：

```
>> mat = [5 9 8; 4 1 10]
mat =
     5     9     8
     4     1    10
```

指定一个转换字符，然后是换行符，将按列打印矩阵中的元素。首先打印的是第一列的值，然后是第二列，依此类推。

```
>> fprintf('%d\n', mat)
5
4
9
1
8
10
```

如果指定三个 %d 转换字符，fprintf 将在每行输出中横向打印三个数字，但矩阵仍按列展开。它首先打印第一列的两个数字（横跨第一行输出），然后是第二列的第一个值，依此类推。

```
>> fprintf('%d %d %d\n', mat)
5 4 9
1 8 10
```

不过，如果使用三个 %d 转换字符打印矩阵的转置，矩阵将按创建时的形式打印。

```
>> fprintf('%d %d %d\n', mat') % Note the transpose
5 9 8
4 1 10
```

对于向量和矩阵，即使无法指定格式，disp 函数通常也比 fprintf 更易于使用，因为它以直观的方式显示结果。例如，

```
>> mat = [15 11 14; 7 10 13]
mat =
    15    11    14
     7    10    13

>> disp(mat)
    15    11    14
     7    10    13
```

```
>> vec = 2:5
vec =
 2   3   4   5
>> disp(vec)
 2   3   4   5
```

## 2.4 带输入和输出的脚本

现在将所有这些结合起来，我们可以实现本章开头的算法。以下脚本计算并打印圆的面积。它首先提示用户输入半径，读取半径，然后根据该半径计算并打印圆的面积。

```
script2.m
% This script calculates the area of a circle
% It prompts the user for the radius
% Prompt the user for the radius and calculate
% the area based on that radius
fprintf('Note: the units will be inches.\n')
radius = input('Please enter the radius: ');
area = pi * (radius^2);
% Print all variables in a sentence format
fprintf('For a circle with a radius of %.2f inches,\n', ...
    radius)
fprintf('the area is %.2f inches squared\n',area)
```

执行脚本会产生以下输出：

```
>> script2
Note: The units will be inches.
Please enter the radius: 3.9
For a circle with a radius of 3.90 inches,
the area is 47.78 inches squared
```

请注意，前两个赋值语句（包括输入）的输出通过在末尾加上分号来抑制。在脚本中通常这样做，以便程序显示的内容的精确格式由 fprintf 函数控制。

## 练习 2.3

编写一个脚本，分别提示用户输入一个字符和一个数字，并以字段宽度为 4 打印字符，将数字左对齐在字段宽度为 5 且保留两位小数的格式中打印。通过输入不同宽度的数字来测试此功能。

## 2.5 生成和自定义简单图表的脚本

MATLAB 具有许多绘图功能。通常希望自定义图表，而创建脚本比在命令行窗口中逐条输入命令更容易实现这一点。因此，本章将介绍MATLAB编程中的简单图表及其自定义方法。

输入 help 将显示包含图形函数的帮助主题，包括 graph2d 和 graph3d。输入 help graph2d 将显示一些二维图形函数，以及用于操作坐标轴和在图表上添加标签和标题的函数。

### 2.5.1 plot 函数

目前，我们将使用 plot 函数从一个非常简单的单点图开始。

以下脚本 plotonepoint 绘制一个点。为此，首先在单独的变量中给出点的 x 和 y 坐标值。该点使用红色星号（*）绘制。然后通过指定 x 轴和 y 轴的最小值和最大值来自定义图表。然后使用 xlabel、ylabel 和 title 函数在 x 轴、y 轴和图表本身上添加标签。

所有这些都可以从命令行窗口完成，但使用脚本要容易得多。以下显示了完成此任务的脚本 plotonepoint 的内容。x 坐标表示一天中的时间（例如，上午 11 点），y 坐标表示该时间的华氏温度。

```
plotonepoint.m
% This is a really simple plot of just one point!
% Create coordinate variables and plot a red ‘*’
x = 11;
y = 48;
plot(x,y,'r*')
% Change the axes and label them
axis([ 9 12 35 55 ])
xlabel('Time')
ylabel('Temperature')
% Put a title on the plot
title('Time and Temp')
```

在调用 axis 函数时，传递一个向量。前两个值是 x 轴的最小值和最大值，最后两个值是 y 轴的最小值和最大值。执行此脚本将弹出一个带有图表的 Figure 窗口（参见图 2.1）。

为了更通用，脚本可以提示用户输入时间和温度，而不仅仅是赋值。然后，可以根据 x 和 y 的任何值使用 axis 函数，如下例所示：

```
axis( [ x-2 x+2 y-10 y+10 ] )
```

此外，尽管它们是点的 x 和 y 坐标，但名为 time 和 temp 的变量可能比 x 和 y 更易于记忆。

![](img/bc8d48fdf2085fada03ec857f02d9145_72_0.png)

图 2.1 单个数据点图

## 练习 2.4

修改脚本 plotonepoint，提示用户输入时间和温度，并根据这些值设置坐标轴。

要绘制多个点，将创建 x 和 y 向量来存储 (x,y) 点的值。例如，要绘制以下点：

- (1,1)
- (2, 5)
- (3, 3)
- (4, 9)
- (5, 11)
- (6, 8)

首先创建一个包含 x 值的 x 向量（由于它们从 1 到 6，步长为 1，可以使用冒号运算符），然后创建一个包含 y 值的 y 向量。以下将在命令行窗口中创建 x 和 y 向量，然后绘制它们（参见图 2.2）。

```
>> x = 1:6;
>> y = [1 5 3 9 11 8];
>> plot(x,y)
```

请注意，点之间用直线连接。此外，坐标轴根据数据设置；例如，x 值范围从 1 到 6，y 值范围从 1 到 11，因此坐标轴是这样设置的。

![](img/bc8d48fdf2085fada03ec857f02d9145_73_0.png)

图 2.2 从向量绘制的数据点图

还要注意，在这种情况下，x 值是 y 向量的索引（y 向量有六个值，因此索引从 1 迭代到 6）。在这种情况下，不需要创建 x 向量。例如，>> plot(y) 将在不使用 x 向量的情况下绘制完全相同的图形。

### 自定义图表：颜色、线条类型、标记类型

如这里所示，如果图表非常简单，可以在命令行窗口中绘制。但是，很多时候希望用标签、标题等自定义图表，因此在脚本中这样做更合理。使用 plot 的 help 函数将显示许多选项，例如线条类型和颜色。

在之前的脚本 plotonepoint 中，字符串 'r*' 指定了点类型为红色星号。可能的颜色有：

- b 蓝色
- c 青色
- g 绿色
- k 黑色
- m 品红色
- r 红色
- y 黄色

可使用的图表符号或标记有：

- o 圆形
- d 菱形
- h 六角星
- p 五角星
- + 加号
- . 点
- s 正方形
- * 星号
- v 向下三角形
- < 向左三角形
- > 向右三角形
- ^ 向上三角形
- x x 形标记

线条类型也可以按以下方式指定：

- -- 虚线
- -. 点划线
- : 点线
- - 实线

如果未指定线条类型，则点之间绘制实线，如上一个示例所示。

### 2.5.2 简单相关图表函数

其他有助于自定义图表的函数包括 clf、figure、hold、legend 和 grid。这里简要介绍了这些函数；使用 help 了解更多信息：

clf 通过删除 Figure 窗口中的所有内容来清除它。

figure 在不带任何参数调用时创建一个新的空 Figure 窗口。以 figure(n) 的形式调用它（其中 n 为整数）是创建和维护多个 Figure 窗口以及单独引用每个窗口的一种方法。

hold 是一个切换开关，它会冻结 Figure 窗口中的当前图形，以便新图形会叠加在当前图形上。单独使用 hold 是一个切换开关，因此调用一次此函数会打开 hold，下次则会关闭它。或者，可以使用命令 hold on 和 hold off。

legend 将传递给它的字符串按 Figure 窗口中图表的顺序显示在图例框中。

grid 在图表上显示网格线。单独调用时，它是一个切换开关，用于打开和关闭网格线。或者，可以使用命令 grid on 和 grid off。

还有许多其他图表类型。我们将在第 11 章中看到更多，但另一种简单的图表类型是条形图。

例如，以下 bar 脚本创建两个独立的 Figure 窗口。首先，它清除 Figure 窗口。然后，它创建一个 x 向量和两个不同的 y 向量（y1 和 y2）。在第一个 Figure 窗口中，它使用条形图绘制 y1 值。在第二个 Figure 窗口中，它将 y1 值绘制为黑色线条，打开 hold 以便下一个图形会叠加，并将 y2 值绘制为黑色圆圈。它还在此图表上添加图例并使用网格。由于这是通用数据，因此省略了标签和标题。





plot2figs.m
% This creates 2 different plots, in 2 different
% Figure Windows, to demonstrate some plot features
clf
x = 1:5; % Not necessary
y1 = [ 2 11 6 9 3] ;
y2 = [ 4 5 8 6 2] ;
% Put a bar chart in Figure 1
figure(1)
bar(x,y1)
% Put plots using different y values on one plot
% with a legend
figure(2)
plot (x,y1,'k')
hold on
plot (x,y2,'ko')
grid on
legend ('y1','y2')

Running this script will produce two separate Figure Windows. If there are no other active Figure Windows, the first, which is the bar chart, will be in the one titled “Figure 1” in MATLAB. The second will be in “Figure 2.” See Figure 2.3 for both plots.

Note that the first and last points are on the axes, which makes them difficult to see. That is why the axis function is frequently used, as it creates space around the points so that they are all visible.

![](img/bc8d48fdf2085fada03ec857f02d9145_75_0.png)

FIGURE 2.3 (a) Bar chart produced by script. (b) Plot produced by script, with a grid and legend.

## PRACTICE 2.5

Modify the script using the axis function so that all points are easily seen.

The ability to pass a vector to a function and have the function evaluate every element of the vector can be very useful in creating plots. For example, the following script graphically displays the difference between the sin and cos functions:

```
sin_cos.m
% This script plots sin(x) and cos(x) in the same Figure Window
% for values of x ranging from 0 to 2*pi
clf
x = 0: 2*pi/40: 2*pi;
y = sin(x);
plot(x,y,'r-o')
hold on
y = cos(x);
plot(x,y,'b+')
legend('sin', 'cos')
xlabel('x')
ylabel('sin(x) or cos(x)')
title('sin and cos on one graph')
```

The script creates an x vector, iterating through all of the values from 0 to 2*pi in steps of 2*pi/40 gives enough points to get a good graph. It then finds the sine of each x value, and plots these points using red circles. The command hold on freezes this in the Figure Window so the next plot will be superimposed.

Next, it finds the cosine of each x value and plots these points using blue plus symbols (+). The legend function creates a legend; the first string is paired with the first plot, and the second string with the second plot. Running this script produces the plot seen in Figure 2.4.

## PRACTICE 2.6

Write a script that plots exp(x) and log(x) for values of x ranging from 0.5 to 2.5.

## 2.6 INTRODUCTION TO FILE INPUT/OUTPUT (LOAD AND SAVE)

In many cases, input to a script will come from a data file that has been created by another source. Also, it is useful to be able to store output in an external file that can be manipulated and/or printed later. In this section,

![](img/bc8d48fdf2085fada03ec857f02d9145_77_0.png)

### FIGURE 2.4 Plot of sin and cos in one Figure Window with a legend

we will demonstrate which are the simplest methods used to read from an external data file and also to write to an external data file.

There are basically three different operations, or modes, on files. Files can be:

- read from
- written to
- appended to

Writing to a file means writing to a file, from the beginning. Appending to a file is also writing, but starting at the end of the file rather than the beginning. In other words, appending to a file means adding to what was already there.

There are many different file types, which use different filename extensions. For now, we will keep it simple and just work with .dat or .txt files when working with data, or text, files. There are several methods for reading from files and writing to files; we will for now use the load function to read and the save function to write to files. More file types and functions for manipulating them will be discussed in Chapter 9.

> **Note**
> If the file already exists, the save function will overwrite the file. Remember that save always begins writing from the beginning of a file.

### 2.6.1 Writing data to a file

The save function can be used to write data from a matrix to a data file, or to append to a data file. The format is:

```
save filename matrixvariablename -ascii
```

The "-ascii" qualifier is used when creating a text or a data file. Use the following to create a matrix and then saved the values of the matrix variable to a data file called testfile.dat:

```
>> mymat = rand(2,3)
mymat =
   0.4565   0.8214   0.6154
   0.0185   0.4447   0.7919
```

```
>> save testfile.dat mymat -ascii
```

This creates a file called testfile.dat that stores the numbers:

```
0.4565   0.8214   0.6154
0.0185   0.4447   0.7919
```

The type command can be used to display the contents of the file; note that scientific notation is used:

```
>> type testfile.dat
4.5646767e-001 8.2140716e-001 6.1543235e-001
1.8503643e-002 4.4470336e-001 7.9193704e-001
```

### 2.6.2 Appending data to a data file

Once a text file exists, data can be appended to it. The format is the same as the preceding, with the addition of the qualifier “-append.” For example, the following creates a new random matrix and appends it to the file that was just created:

```
>> mat2 = rand(3,3)
mat2 =
0.9218 0.4057 0.4103
0.7382 0.9355 0.8936
0.1763 0.9169 0.0579
>> save testfile.dat mat2 -ascii -append
```

This results in the file testfile.dat containing the following:

```
0.4565 0.8214 0.6154
0.0185 0.4447 0.7919
0.9218 0.4057 0.4103
0.7382 0.9355 0.8936
0.1763 0.9169 0.0579
```

> **Note**
> Although technically any size matrix could be appended to this data file, to be able to read it back into a matrix later there would have to be the same number of values in every row (or, in other words, the same number of columns).

## PRACTICE 2.7

Prompt the user for the number of rows and columns of a matrix, create a matrix with that many rows and columns of random numbers, and write it to a file.

### 2.6.3 Reading from a file

Once a file has been created (as in the preceding), it can be read into a matrix variable. If the file is a data file, the load function will read from the file filename.ext (e.g., the extension might be .dat) and create a matrix with the same name as the file. For example, if the data file testfile.dat had been created as shown in the previous section, this would read from it, and store the result in a matrix variable called testfile:

```
>> clear
>> load testfile.dat
>> who
Your variables are:
testfile
>> testfile
testfile =
 0.4565   0.8214   0.6154
 0.0185   0.4447   0.7919
 0.9218 0.4057 0.4103
 0.7382 0.9355 0.8936
 0.1763 0.9169 0.0579
```

The load command works only if there are the same number of values in each line, so that the data can be stored in a matrix, and the save command only writes from a matrix to a file. If this is not the case, lower-level file I/O functions must be used; these will be discussed in Chapter 9.

### Example: Load from a file and plot the data

As an example, a file called `timtemp.dat` stores two lines of data. The first line is the times of day, the second line is the recorded temperature at each of those times. The first value of 0 for the time represents midnight. For example, the contents of the file might be:

| 0 | 3 | 6 | 9 | 12 | 15 | 18 | 21 |
|---|---|---|---|---|---|---|---|
| 55.5 | 52.4 | 52.6 | 55.7 | 75.6 | 77.7 | 70.3 | 66.6 |

The following script loads the data from the file into a matrix called `timtemp`. It then separates the matrix into vectors for the time and temperature, and then plots the data using black star (*) symbols.

```
timtemp.m
% This reads time and temperature data for an afternoon
% from a file and plots the data

load timtemp.dat

% The times are in the first row, temps in the second row
time = timtemp(1,:);
temp = timtemp(2,:);

% Plot the data and label the plot
plot(time,temp,'k*')
xlabel('Time')
ylabel('Temperature')
title('Temperatures one afternoon')
```

Running the script produces the plot seen in Figure 2.5.

To create the data file, the Editor in MATLAB can be used; it is not necessary to create a matrix and save it to a file. Instead, just enter the numbers in a new file, and Save As `timtemp.dat`.





![](img/bc8d48fdf2085fada03ec857f02d9145_80_0.png)

图 2.5 来自文件的温度数据图

注意：由于时间点 0 的数据点落在 y 轴上，因此难以看清。可以使用 axis 函数更改此处显示的默认坐标轴。

## 练习 2.8

XYZ 公司两个独立部门在 2010 年四个季度的销售额（单位：十亿）存储在名为 salesfigs.dat 的文件中：

```
1.2 1.4 1.8 1.3
2.2 2.5 1.7 2.9
```

- 首先，创建此文件（在编辑器中输入数字，然后另存为 salesfigs.dat）
- 将文件中的数据加载到矩阵中。
- 然后，编写一个脚本，该脚本将
  - 将数据分离为两个向量
  - 创建图 2.6 中所示的该矩阵（该图使用圆圈和星号作为绘图符号）。

![](img/bc8d48fdf2085fada03ec857f02d9145_80_1.png)

图 2.6 来自文件的销售数据图

## 快速问题！

有时文件不符合所需格式。例如，已创建一个名为 `expresults.dat` 的文件，其中包含一些实验结果，但文件中的值顺序是颠倒的：

```
4   53.4
3   44.3
2   90.0
1   55.5
```

我们如何创建一个反转顺序的新文件？

**答案：** 我们可以从该文件加载数据到矩阵，使用 flipud 函数将矩阵“上下翻转”，然后将此矩阵保存到新文件：

```
>> load expresults.dat
```

```
>> expresults
expresults =
  4.0000   53.4000
  3.0000   44.3000
  2.0000   90.0000
  1.0000   55.5000
```

```
>> correctorder = flipud(expresults)
correctorder =
  1.0000   55.5000
  2.0000   90.0000
  3.0000   44.3000
  4.0000   53.4000
>> save neworder.dat correctorder -ascii
```

## 2.7 返回单个值的用户定义函数

我们已经在 MATLAB 中见过许多函数的使用。我们已使用过许多内置函数，例如 `sin`、`fix`、`abs` 和 `double`。在本节中，将介绍 **用户定义函数**。这些函数由程序员定义，然后在命令行窗口或脚本中使用。

函数有几种不同类型。目前，我们将专注于计算并返回单个结果的函数，类似于内置函数 `sin` 和 `abs`。其他类型的函数将在第 6 章中介绍。

首先，让我们回顾一下我们已知的关于函数的一些内容，包括内置函数的使用。虽然到目前为止，这些函数的使用很简单，但这里将详细说明，以便与用户定义函数的使用进行比较和对比。

`length` 函数是一个计算单个值的内置函数示例；它返回向量的长度。例如，

```
length(vec)
```

是一个表示向量 `vec` 中元素个数的表达式。此表达式可用于命令行窗口或脚本中。通常，从此表达式返回的值可能会赋给一个变量：

```
>> vec = 1:3:10;
>> lv = length(vec)
lv =
  4
```

或者，可以打印向量的长度：

```
>> fprintf('The length of the vector is %d\n', length(vec))
The length of the vector is 4
```

对 length 函数的调用包括函数名，后跟括号中的参数。函数将参数作为输入，并返回一个结果。当遇到对函数的调用时，控制权将传递给函数本身（即，函数开始执行）。参数也将传递给函数。

函数执行其语句并执行其操作（内置函数的实际内容通常不为程序员所知或可见）以确定向量中的元素个数。由于函数计算的是单个值，因此将返回此结果，并使其成为表达式的值。控制权也将传回最初调用它的表达式，然后继续执行（例如，在第一个示例中，该值将赋给变量 lv，在第二个示例中，该值被打印）。

### 2.7.1 函数定义

组织脚本和函数有不同的方法，但目前，我们编写的每个函数都将存储在单独的 M 文件中，这就是它们通常被称为“M 文件函数”的原因。虽然在 MATLAB 中可以在编辑器中选择“文件”，然后“新建”，再选择“函数”来输入函数，但目前，通过选择“文件”，然后“新建”，再选择“脚本”来输入函数会更容易（在旧版本中没有选择；对于脚本和函数，都是“文件”，然后“新建”，再选择“M 文件”）。

MATLAB 中返回单个结果的函数包含以下内容：

- 函数标题（第一行），包括：
  - 保留字 **function**
  - 由于函数返回结果，输出参数名后跟赋值运算符 =
  - 函数名（重要：这应与存储此函数的 M 文件名相同，以避免混淆。）
  - 括号中的输入参数，它们对应于在函数调用中传递给函数的参数
  - 描述函数功能的注释（使用 help 时会打印此注释）
  - 函数体，包括所有语句，最终必须向输出参数赋值
  - 函数末尾的 end。（注意：在许多情况下，这不是必需的。）

计算并返回一个值的函数的 *函数定义* 一般形式如下：

```
functionname.m

function outputargument = functionname( input arguments)
% Comment describing the function

Statements here; these must include putting a value in
the output argument

end % of the function
```

例如，以下是一个名为 *calcarea* 的函数，用于计算并返回圆的面积；它存储在名为 *calcarea.m* 的文件中。

```
calcarea.m

function area = calcarea(rad)
% calcarea calculates the area of a circle
% Format of call: calcarea (radius)
% Returns the area

area = pi * rad * rad;
end
```

圆的半径作为输入参数 *rad* 传递给函数；函数计算该圆的面积并将其存储在输出参数 *area* 中。

在函数标题中，我们有保留字 **function**，然后是输出参数 *area* 后跟赋值运算符 =，然后是函数名（与 M 文件名相同），然后是输入参数 *rad*，即半径。由于函数标题中有输出参数，因此在函数体的某处必须向此输出参数赋值。这就是从函数返回值的方式。在此示例中，函数很简单，我们只需将内置常数 pi 乘以输入参数 *rad* 的平方的值赋给输出参数 *area*。

可以使用 type 命令在命令行窗口中显示函数。

```
>> type calcarea

function area = calcarea(rad)
% calcarea calculates the area of a circle
% Format of call: calcarea (radius)
% Returns the area

area = pi * rad * rad;
end
```

注意 MATLAB 中的许多函数都实现为 M 文件函数；这些函数也可以使用 type 显示。

### 2.7.2 调用函数

以下是调用此函数的示例，其中返回值存储在默认变量 ans 中：

```
>> calcarea(4)
ans =
   50.2655
```

从技术上讲，调用函数是使用函数所在的文件名。为了避免混淆，最简单的方法是将函数命名为与文件名相同，因此本书将按此方式介绍。在此示例中，函数名为 calcarea，文件名为 calcarea.m。从此函数返回的结果也可以存储在赋值语句中的变量中；名称可以与函数本身中的输出参数名相同，但这不是必需的。因此，例如，以下任一赋值都可以：

```
>> area = calcarea(5)
area =
   78.5398
```

```
>> myarea = calcarea(6)
myarea =
   113.0973
```

来自 calcarea 函数的返回值也可以使用 disp 或 fprintf 打印：

```
>> disp(calcarea(4))
   50.2655
>> fprintf('The area is %.1f\n', calcarea(4))
The area is 50.3
```

对函数使用 help 将显示函数标题下的连续注释块。在此块注释中放置函数调用的格式很有用：

```
>> help calcarea
calcarea calculates the area of a circle
Format of call: calcarea(radius)
Returns the area
```

许多组织都有标准，规定函数块注释中应包含哪些信息。这些信息可以包括：

- 函数名
- 函数功能描述
- 函数调用格式
- 输入参数描述
- 输出参数描述

> **注意**
> 打印并非在函数本身中完成；相反，函数返回面积，然后输出语句可以打印或显示它。





- 函数中使用的变量说明
- 程序员姓名和编写日期
- 修订信息

虽然这是极佳的编程风格，但在这本书中，为了节省篇幅，大部分情况下这些元素都会被省略。另外，MATLAB 的文档建议在块注释开头将函数名全部大写。然而，这可能有些误导，因为 MATLAB 区分大小写，实际函数名通常使用小写字母。

### 2.7.3 从脚本中调用用户定义的函数

现在，我们将修改提示用户输入半径并计算圆面积的脚本，改为调用我们的函数 calcarea 来计算圆的面积，而不是在脚本中直接完成。

```
script3.m
% This script calculates the area of a circle
% It prompts the user for the radius
radius = input('Please enter the radius: ');
% It then calls our function to calculate the
% area and then prints the result
area = calcarea(radius);
fprintf('For a circle with a radius of %.2f, ', radius)
fprintf(' the area is %.2f\n', area)
```

运行此脚本将产生以下结果：

```
>> script3
Please enter the radius: 5
For a circle with a radius of 5.00, the area is 78.54
```

![](img/bc8d48fdf2085fada03ec857f02d9145_85_0.png)

### 简单程序

在这本书中，调用函数的脚本被称为 MATLAB 程序。在前面的示例中，该程序由脚本 script3 和它调用的函数 calcarea 组成。由调用函数来计算并返回值的脚本组成的简单程序的一般形式如图 2.7 所示。函数也可以调用另一个函数（无论是内置函数还是用户定义函数）。

### 2.7.4 传递多个参数

在许多情况下，需要向函数传递多个参数。例如，圆锥的体积由以下公式给出：

V = \frac{1}{3} \pi r^2 h

其中 $r$ 是圆形底面的半径，$h$ 是圆锥的高度。因此，计算圆锥体积的函数需要同时提供半径和高度：

```
conevol.m
function outarg = conevol( radius, height)
% conevol calculates the volume of a cone
% Format of call: conevol( radius, height)
% Returns the volume
outarg = (pi/3) * radius ^ 2 * height;
end
```

由于函数头中有两个输入参数，因此在调用函数时必须传递两个值。顺序很重要。传递给函数的第一个值存储在第一个输入参数中（在此例中为 radius），函数调用中的第二个参数传递给函数头中的第二个输入参数。

这一点非常重要：函数调用中的参数必须与函数头中的输入参数一一对应。以下是调用此函数的示例。函数返回的结果简单地存储在默认变量 ans 中。

```
>> conevol(4,6.1)
ans =
   102.2065
```

在下一个示例中，结果以两位小数的格式打印。

```
>> fprintf('The cone volume is %.2f\n',conevol(3, 5.5))
The cone volume is 51.84
```

### PRACTICE 2.9

编写一个脚本，提示用户输入半径和高度，调用函数 conevol 计算圆锥体积，并以简洁的句子格式打印结果。因此，该程序将由脚本及其调用的 conevol 函数组成。

### PRACTICE 2.10

对于一个项目，我们需要一些材料来形成一个矩形。编写一个函数 calcrectarea，它将以英寸为单位接收矩形的长和宽作为输入参数，并返回矩形的面积。例如，该函数可以如下调用，其中结果存储在变量中，然后打印所需材料的数量，向上取整到最近的平方英寸。

```
>> ra = calcrectarea(3.1, 4.4)
ra =
   13.6400
>> fprintf('need %d sq in', ...
     ceil(ra))
need 14 sq in
```

### 2.7.5 具有局部变量的函数

迄今讨论的函数都非常简单。然而，在许多情况下，函数中的计算更为复杂，可能需要在函数内部使用额外的变量；这些变量称为局部变量。

例如，正在构建一个封闭圆柱，所用材料每平方英尺的成本为一定金额。我们将编写一个函数，计算并返回给定半径和高度的圆柱所需材料的成本，向上取整到最近的平方英尺。封闭圆柱的总表面积为

SA = 2 πrh + 2 πr²

对于半径为 32 英寸、高度为 73 英寸、材料每平方英尺成本为 $4.50 的圆柱，计算将由以下算法给出：

- 计算表面积 SA = 2 * pi * 32 * 73 + 2 * pi * 32 * 32 平方英寸。
- 将 SA 从平方英寸转换为平方英尺 = SA/144。
- 计算总成本 = 平方英尺的 SA * 每平方英尺成本。

该函数包含局部变量以存储中间结果。

```
function outcost = cylcost(radius, height, cost)
% cylcost calculates the cost of constructing a closed
% cylinder
% Format of call: cylcost (radius, height, cost)
% Returns the total cost

% The radius and height are in inches
% The cost is per square foot

% Calculate surface area in square inches
surf_area = 2 * pi * radius * height + 2 * pi * radius ^ 2;
% Convert surface area in square feet and round up
surf_areaf = ceil(surf_area/144);
% Calculate cost
outcost = surf_areaf * cost;
end
```

以下显示了调用该函数的示例：

```
>> cylcost(32,73,4.50)
ans =
  661.5000

>> fprintf('The cost would be $%.2f\n', cylcost(32,73,4.50))
The cost would be $661.50
```

## 摘要

### 常见陷阱

- 在脚本或函数的不同位置以不同方式拼写变量名。
- 当需要字符输入时，忘记向 input 函数添加第二个 's' 参数。
- 打印时未使用正确的转换字符。
- 混淆 fprintf 和 disp。请记住，只有 fprintf 可以格式化。

### 编程风格指南

- 特别是对于较长的脚本和函数，先编写算法。
- 使用注释来记录脚本和函数，如下所示：
  - 脚本顶部的一块连续注释，用于描述脚本
  - 函数头下方的一块连续注释，用于函数
  - 任何 M 文件（脚本或函数）中的注释，用于描述每个部分
- 确保 "H1" 注释行包含有用信息。
- 对于块注释，使用您组织的标准风格指南。
- 为变量名和文件名使用助记符标识符名称（有意义的名称，例如使用 radius 而不是 xyz）。
- 使所有输出都易于阅读且信息丰富。
- 在 fprintf 打印的每个字符串末尾放置换行符，以便下一个输出或提示符出现在下一行。
- 在所有图表的 x 轴和 y 轴上放置信息丰富的标签，并添加标题。
- 保持函数简短——通常不超过一页长度。
- 抑制函数中所有赋值语句的输出。
- 返回值的函数通常不会打印该值；它应简单地由函数返回。

| MATLAB 保留字 | | |
| --- | --- | --- |
| function | end | |

| MATLAB 函数和命令 | | |
| --- | --- | --- |
| type | ylabel | legend |
| input | title | grid |
| disp | axis | bar |
| fprintf | clf | load |
| plot | figure | save |
| xlabel | hold | |

| MATLAB 运算符 | | |
| --- | --- | --- |
| 注释 % | | |

## 练习

- 1. 编写一个简单的脚本，计算中空球体的体积，\(\frac{4\pi}{3}(r_o^3 - r_i^3)\)，其中 \(r_i\) 是内半径，\(r_o\) 是外半径。为内半径赋值给一个变量，也为外半径赋值给另一个变量。然后，使用这些变量，将体积赋值给第三个变量。在脚本中包含注释。

- 2. 原子量是一摩尔化学元素原子的重量。例如，氧的原子量为 15.9994，氢的原子量为 1.0079。编写一个脚本，计算过氧化氢的分子量，它由两个氢原子和两个氧原子组成。在脚本中包含注释。使用 help 查看脚本中的注释。

- 3. 编写一个输入语句，提示用户以字符串形式输入化学元素的名称。然后，查找字符串的长度。

- 4. 编写一个输入语句，提示用户输入一个实数，并将其存储在变量中。然后，使用 fprintf 函数以两位小数打印该变量的值。

- 5. input 函数可用于输入向量，例如：

```
>> vec = input('Enter a vector: ')
Enter a vector: 4:7
vec =
 4   5   6   7
```

尝试此操作，并确定用户如何输入矩阵。





- 6. 在命令行窗口中，尝试使用 `fprintf` 函数处理实数。记录每种情况下发生的情况。使用 `fprintf` 打印实数 12345.6789
  - 不指定任何字段宽度
  - 在字段宽度为 10 且保留四位小数的情况下
  - 在字段宽度为 10 且保留两位小数的情况下
  - 在字段宽度为 6 且保留四位小数的情况下
  - 在字段宽度为 2 且保留四位小数的情况下

- 7. 在命令行窗口中，尝试使用 `fprintf` 函数处理整数。记录每种情况下发生的情况。使用 `fprintf` 打印整数 12345
  - 不指定任何字段宽度
  - 在字段宽度为 5 的情况下
  - 在字段宽度为 8 的情况下
  - 在字段宽度为 3 的情况下

- 8. 创建以下变量：

```
x = 12.34;
y = 4.56;
```

然后，使用这些变量填写 `fprintf` 语句，以完成以下操作：

```
>> fprintf(
>> x is 12.340
>> ) fprintf(
>> x is 12
>> ) fprintf(
>> y is 4.6
>> ) fprintf(
>> y is 4.6 !
```

- 9. 编写一个脚本，提示用户输入矩形的长和宽，并以两位小数打印其面积。在脚本中添加注释。

- 10. 编写一个名为 `echoname` 的脚本，提示用户输入姓名，然后按以下格式在句子中回显姓名（使用 %s 打印）：

```
>> echoname
What is your name? Susan
Wow, your name is Susan!
```

- 11. 编写一个名为 `echostring` 的脚本，提示用户输入字符串，并带引号回显打印该字符串：

```
>> echostring
Enter your string: hi there
Your string was: 'hi there'
```

- 12. 在公制系统中，流体流量以每秒立方米（m^3/s）为单位。每秒立方英尺（ft^3/s）相当于 0.028 m^3/s。编写一个名为 `flowrate` 的脚本，提示用户输入每秒立方米的流量，并打印相当于每秒立方英尺的流量。以下是运行脚本的示例。你的脚本输出格式必须与此完全相同：

```
>> flowrate
Enter the flow in m^3/s: 15.2
A flow rate of 15.200 meters per sec
is equivalent to 542.857 feet per sec
```

- 13. 平均而言，某地区的人们将 8% 到 10% 的收入用于食品。编写一个脚本，提示用户输入年收入。然后打印通常每年用于食品的范围。同时，打印每月范围。

- 14. 机翼载荷（飞机重量除以机翼面积）是航空工程中的重要设计因素。编写一个脚本，提示用户输入飞机重量（千克）和机翼面积（平方米），然后计算并以每平方米千克为单位打印飞机的机翼载荷。

- 15. 编写一个脚本，为点的 x 坐标和 y 坐标赋值，然后使用绿色 + 绘制该点。

- 16. 绘制 exp(x)，x 从 -2 到 2，步长为 0.1。为图表添加适当的标题，并标记坐标轴。

- 17. 创建一个向量 x，其值从 1 到 100，步长为 5。创建一个向量 y，为 x 中每个值的平方根。绘制这些点。接下来，使用 bar 函数代替 plot 来获取柱状图。

- 18. 创建一个向量 y，存储 1 到 100 范围内的随机整数。创建一个 x 向量，从 1 迭代到 y 向量的长度。使用 plot 函数尝试不同的颜色、线型和绘图符号。

- 19. 绘制 sin(x)，x 从 0 到 pi（在单独的图形窗口中）
  - 在此范围内使用 10 个点
  - 在此范围内使用 100 个点

- 20. 大气特性（如温度、空气密度和气压）在航空中很重要。创建一个文件，存储不同高度下的开尔文温度。高度在第一列，温度在第二列。例如，它可能如下所示：

| 高度 | 温度 |
|----------|-------------|
| 1000 | 288 |
| 2000 | 281 |
| 3000 | 269 |
| 5000 | 256 |
| 10000 | 223 |

编写一个脚本，将这些数据加载到矩阵中，将其分离为向量，然后使用适当的坐标轴标签和标题绘制数据。

- 21. 创建一个 3 x 6 的随机整数矩阵，每个数在 50 到 100 范围内。将其写入名为 randfile.dat 的文件。然后，创建一个新的随机整数矩阵，这次将其设为 2 x 6 的随机整数矩阵，每个数在 50 到 100 范围内。将此矩阵追加到原始文件中。然后，读取该文件（将读入名为 randfile 的变量），以确保其正常工作！

- 22. 创建一个名为 testtan.dat 的文件，包含两行，每行三个实数（有些为负，有些为正，范围在 -1 到 3 之间）。该文件可以从编辑器创建，或从矩阵保存。然后，将文件加载到矩阵中，并计算结果矩阵中每个元素的正切值。

- 23. 编写一个名为 calcrectarea 的函数，用于计算并返回矩形的面积。将长和宽作为输入参数传递给函数。

- 24. 编写一个名为 fn 的函数，用于计算 y 作为 x 的函数，如下所示：
y = x^3 – 4x^2 + sin(x)
以下是使用该函数的两个示例：

```
>> help fn
Calculates y as a function of x
>> y = fn(7)
y =
147.6570
```

Renewable energy sources, such as biomass, are gaining increasing attention. Biomass energy units include megawatt hours (MWh) and gigajoules (GJ). One MWh is equivalent to 3.6 GJ. For example, one cubic meter of wood chips produces 1 MWh.

- 25. 编写一个名为 mwh_to_gj 的函数，用于将 MWh 转换为 GJ。以下是使用该函数的一些示例：

```
>> gj = mwh_to_gj (mwh)
gj =
11.8800
>> disp (mwh_to_gj (1.1))
3.9600
>> help mwh_to_gj
Converts from MWh to GJ
```

- 26. 飞机的速度通常以英里/小时或米/秒为单位。编写一个函数，接收一个输入参数（以英里/小时为单位的飞机速度），并返回以米/秒为单位的速度。相关换算系数为：1 小时 = 3600 秒，1 英里 = 5280 英尺，1 英尺 = 0.3048 米。

- 27. 如果将一定金额的钱（称为本金 P）投资于银行账户，并以年利率 i 按年复利计息，则 n 年后账户中的总金额 Tn 由以下公式给出：

T_n = P(1 + i)^n

编写一个函数，接收 P、i 和 n 的输入参数，并返回总金额 Tn。同时，给出调用该函数的示例。

- 28. 列出脚本与函数之间的一些区别。

- 29. 流动流体的速度可以通过计算总压 $P_t$ 和静压 $P_s$ 的差值来求得。对于水，其公式为

V = 1.06\sqrt{P_t - P_s}

编写一个函数，接收总压和静压作为输入参数，并返回水的速度。

- 30. 为一个项目，一些生物医学工程学生正在设计一种设备，用于监测人在跑步机上的心率。该设备会在达到目标心率时通知受试者。对于中等活跃的人，目标心率（THR）的简单计算如下：

THR = (220 - A) * .6

其中 A 是该人的年龄。编写一个函数，用于计算并返回 THR。

- 31. 阶乘的近似值可以使用斯特林公式求得：

n! \approx \sqrt{2\pi n} (\frac{n}{e})^n

编写一个函数来实现此功能，将 n 的值作为参数传递。

- 32. 在工厂中制造 n 个单位（n 为整数）的特定产品的成本由方程 C(n) = 5n^2 - 44n + 11 给出。

编写一个脚本 mfcost，它将
  - 提示用户输入单位数量 n
  - 调用一个名为 costn 的函数，用于计算并返回制造 n 个单位的成本
  - 打印结果（格式必须与下面所示完全一致）

接下来，编写函数 costn，它仅接收 n 的值作为输入参数，并计算并返回制造 n 个单位的成本。以下是执行脚本的示例：

```
>> mfcost
Enter the number of units: 100
The cost for 100 units will be $45611.00
>>
```

- 33. 所需的转换取决于温度和其他因素，但近似认为 1 英寸的雨量相当于 6.5 英寸的雪量。编写一个脚本，提示用户输入英寸雨量，调用一个函数返回等效的雪量，并打印此结果。同时编写该函数！

- 34. 正四面体的体积 V 由 V = \frac{1}{12} \sqrt{2} s^3 给出，其中 s 是构成四面体面的等边三角形的边长。编写一个程序来计算此类体积。该程序将由一个脚本和一个函数组成。函数将接收一个输入参数，即边长，并返回四面体的体积。脚本将提示用户输入边长，调用函数计算体积，并以简洁的句子格式打印结果。为简单起见，我们将忽略单位。





35. 编写一个名为 `pickone` 的函数，它将接收一个输入参数 `x`，该参数是一个向量，并将从向量中返回一个随机元素。例如，

```
>> pickone (4:7)
ans =
5
```

```
>> help pickone
pickone (x) returns a random element from vector x
```

36. 函数可以返回向量作为结果。编写一个函数 `vecout`，它将接收一个整数参数，并将返回一个向量，该向量从输入参数的值递增到其值加 5，使用冒号运算符。例如。

```
>> vecout(4)
ans =
4 5 6 7 8 9
```

37. 如果已知三角形两边的长度及其夹角，则可以计算第三边的长度。给定三角形两边（`b` 和 `c`）的长度以及它们之间的角度 `x`（以度为单位），第三边 `a` 的计算方法如下：

$a^2 = b^2 + c^2 - 2 b c \cos(x)$

编写一个脚本：`thirdside`，它将提示用户并读取 `b`、`c` 和 `x`（以度为单位）的值，然后计算并打印 `a` 的值，保留三位小数。（注意：要将角度从度转换为弧度，请将角度乘以 `pi/180`。）脚本的输出格式应完全如下所示：

```
>> thirdside
Enter the first side: 2.2
Enter the second side: 4.4
Enter the angle between them: 50

The third side is 3.429
```

为了进一步练习，编写一个计算第三边的函数，以便脚本将调用此函数。

38. 正在车床上车削一个零件。零件的直径应为 20.000 mm。每 10 分钟测量一次直径，结果存储在名为 `partdiam.dat` 的文件中。创建一个数据文件来模拟此过程。该文件将存储分钟数和每个时间点的直径。绘制数据图。

39. 已创建一个名为 `floatnums.dat` 的文件用于实验。但是，它包含浮点（实）数，而需要的是整数。此外，文件格式不完全正确；值是按列存储而不是按行存储。例如，如果文件包含以下内容：

```
90.5792 27.8498 97.0593
12.6987 54.6882 95.7167
91.3376 95.7507 48.5376
63.2359 96.4889 80.0280
9.7540 15.7613 14.1886
```

实际需要的是：

```
91 13 91 63 10
28 55 96 96 16
97 96 49 80 14
```

按指定格式创建数据文件。编写一个脚本，从文件 `floatnums.dat` 读取数据到矩阵中，对数字进行四舍五入，并以所需格式将矩阵写入名为 `intnums.dat` 的新文件。

40. 名为 `costsales.dat` 的文件存储了公司最近 n 个季度的成本和销售数据（n 未预先定义）。成本在第一列，销售在第二列。例如，如果表示五个季度，文件中将有五行，可能如下所示：

![](img/bc8d48fdf2085fada03ec857f02d9145_95_0.png)

```
1100 800
1233 650
1111 1001
1222 1300
999 1221
```

编写一个名为 `salescosts` 的脚本，将从该文件读取数据到矩阵中。执行脚本时，它将执行三项操作。首先，它将打印文件中表示了多少个季度，例如：

```
>> salescosts
There were 5 quarters in
the file
```

接下来，它将在 Figure 窗口中使用黑色圆圈绘制成本，使用黑色星号（*）绘制销售，并带有图例（使用默认坐标轴），如图 2.8 所示。

### 图 2.8 成本和销售数据图

最后，脚本将以不同的顺序将数据写入名为 `newfile.dat` 的新文件。销售将在第一行，成本在第二行。例如，如果文件如之前所示，则生成的文件将存储以下内容：

```
800 650 1001 1300 1221
1100 1233 1111 1222 999
```

> **注意**
> 不应假设文件中的行数是已知的。

# 选择语句

- 关键术语
- 选择语句
- 分支语句
- 条件
- 关系表达式
- 布尔表达式
- 逻辑表达式
- 关系运算符
- 逻辑运算符
- 真值表
- 操作
- 临时变量
- 错误检查
- 嵌套语句
- 级联 if-else
- "is" 函数

- 目录
- 3.1 关系表达式 ... 83
- 3.2 if 语句 ... 87
- 3.3 if-else 语句 ... 91
- 3.4 嵌套 if-else 语句 ... 93
- 3.5 switch 语句 ... 98
- 3.6 menu 函数 ... 100
- 3.7 MATLAB 中的 "is" 函数 ... 102

在迄今所见的脚本和函数中，每条语句都按顺序执行。这并不总是可取的，在本节中，我们将看到如何决定是否执行语句，以及如何在语句之间或之中进行选择。完成此任务的语句称为选择语句或分支语句。

MATLAB® 软件有两种允许选择的基本语句：if 语句和 switch 语句。if 语句带有可选的 else 和 elseif 子句用于分支。if 语句使用逻辑上为真或假的表达式。这些表达式使用关系运算符和逻辑运算符。MATLAB 还具有 "is" 函数，用于询问某事是否为真或假；这些函数将在本章末尾介绍。

### 3.1 关系表达式

if 语句中的条件使用概念上为真或假的表达式。这些表达式称为关系表达式；它们有时也被称为布尔表达式或逻辑表达式。这些表达式既可以使用关系运算符（用于关联两个兼容类型的表达式），也可以使用逻辑运算符（用于对逻辑操作数进行操作）。

MATLAB 中的关系运算符如下：

| 运算符 | 含义 |
|---|---|
| > | 大于 |
| < | 小于 |
| >= | 大于或等于 |
| <= | 小于或等于 |
| == | 等于 |
| ~= | 不等于 |

所有概念都应该很熟悉，尽管使用的运算符可能与其他编程语言或数学课程中使用的不同。特别是，需要注意的是，等于运算符是两个连续的等号，而不是单个等号（因为单个等号已用作赋值运算符）。

对于数值操作数，这些运算符的使用很简单。例如，3 < 5 表示“3 小于 5”，在概念上是一个真表达式。在 MATLAB 中，如同大多数编程语言一样，“真”由逻辑值 1 表示，“假”由逻辑值 0 表示。因此，表达式 3 < 5 在 MATLAB 中实际上会显示命令行窗口值 1（逻辑）。在命令行窗口中显示此类表达式的结果可以演示表达式的值。

```
>> 3 < 5
ans =
1
```

```
>> 2 > 9
ans =
0
```

结果类型为逻辑。MATLAB 还具有内置的 true 和 false。换句话说，true 等同于 logical(1)，false 等同于 logical(0)。（在某些 MATLAB 版本中，这些表达式结果在工作区窗口中显示的值为 true 或 false。）虽然这些是逻辑值，但可以对结果的 1 或 0 进行数学运算。

```
>> 5 < 7
ans =
1
```

```
>> ans + 3
ans =
4
```

比较字符（例如，'a' < 'c'）也是可能的。字符使用字符编码中的 ASCII 等效值进行比较。因此，'a' < 'c' 是一个真表达式，因为字符 'a' 在字符 'c' 之前。

```
>> 'a' < 'c'
ans =
  1
```

逻辑运算符如下：

| 运算符 | 含义 |
|---|---|
| \| \| | 或（用于标量） |
| && | 与（用于标量） |
| ~ | 非 |

注意 矩阵的逻辑运算符将在第 5 章中介绍。

所有逻辑运算符都作用于逻辑或布尔操作数。非运算符是一元运算符；其他的是二元运算符。非运算符将获取一个逻辑表达式（为真或假），并给出相反的值。例如，~(3 < 5) 为假，因为 (3 < 5) 为真。或运算符有两个逻辑表达式作为操作数。如果一个或两个操作数为真，则结果为真；仅当两个操作数都为假时，结果才为假。与运算符也作用于两个逻辑操作数。与表达式的结果仅当两个操作数都为真时才为真；如果一个或两个操作数为假，则结果为假。

除了这些逻辑运算符外，MATLAB 还有一个名为 xor 的函数，即异或函数。如果且仅当一个参数为真时，它返回逻辑真：例如，在以下情况中，仅第一个参数为真，因此结果为真：

```
>> xor(3 < 5, 'a' < 'c')
ans =
  1
```

在此示例中，两个参数都为真，因此结果为假：

```
>> xor(3 < 5, 'a' < 'c')
ans =
  0
```

给定变量 x 和 y 中的逻辑值 true 和 false，真值表（参见表 3.1）显示了逻辑运算符对所有组合的工作方式。注意，逻辑运算符满足交换律（例如，x | y 与 y | x 相同）。





| x | y | ~x | x \|\| y | x && y | xor(x,y) |
|---|---|---|---|---|---|
| 真 | 真 | 假 | 真 | 真 | 假 |
| 真 | 假 | 假 | 真 | 假 | 真 |
| 假 | 假 | 真 | 假 | 假 | 假 |

与数值运算符一样，了解运算符优先级规则很重要。表 3.2 列出了迄今为止介绍过的运算符的规则，按优先级排序。

| 运算符 | 优先级 |
|---|---|
| 括号: ( ) | 最高 |
| 转置和幂 ', ^ | |
| 一元: 取反 (~), 非 (~) | |
| 乘法, 除法 */ | |
| 加法, 减法 +, - | |
| 冒号运算符 : | |
| 关系 <, <=, >, >=, ==, ~= | |
| 与 && | |
| 或 \|\| | |
| 赋值 = | 最低 |

## 快速问题！

假设存在一个已初始化的变量 x。如果 x 的值为 47，表达式 3 < x < 5 的值是多少？如果 x 的值为 7 呢？答：无论变量 x 的值如何，该表达式的值始终为逻辑真，即 1。表达式从左到右求值。因此，首先会对表达式 3 < x 求值。只有两种可能性：要么为真，要么为假，这意味着表达式的值要么是 1，要么是 0。然后，对表达式的其余部分求值，结果要么是 1 < 5，要么是 0 < 5。这两个表达式均为真。因此，x 的值无关紧要。无论变量 x 的值如何，表达式 3 < x < 5 均为真。这是一个逻辑错误；它无法强制执行所需的范围。如果我们希望只有当 x 在 3 到 5 的范围内时表达式才为逻辑真，可以编写 3 < x && x < 5。

## 练习 3.1

考虑以下表达式会产生什么结果，然后输入它们以验证你的答案。

```
4 > 3 + 1
'a' == 'd' + 1
3 < 9 - 2
(3 < 9) - 2
4 == 3 + 1 + 66 'd' > 'c'
3 > 2 || 'x' == 'y'
xor (3 > 2, 'x' == 'y')
xor (3 > 2, 'x' ~= 'y')
```

## 3.2 IF 语句

if 语句选择是否执行另一条语句或一组语句。if 语句的一般形式如下：

```
if condition
    action
end
```

条件是一个关系表达式，在概念上或逻辑上为真或假。动作是一条语句或一组语句，如果条件为真，则会执行该动作。执行 if 语句时，首先对条件求值。如果条件的值为真，则执行动作；否则，不执行动作。动作可以是任意数量的语句，直到保留字 end。动作自然地由保留字 if 和 end 括起来。（注意：这与用作向量或矩阵索引的 end 不同。）动作通常会缩进，以便更容易看到。

例如，以下 if 语句检查变量的值是否为负数。如果是，则使用绝对值函数将其更改为正数；否则，不做任何更改。

```
if num < 0
    num = abs(num)
end
```

if 语句可以在命令行窗口中输入，尽管它们通常在脚本或函数中更有意义。在命令行窗口中，会先输入 if 行，然后按 Enter 键，接着输入动作，再按 Enter 键，最后输入 end 和 Enter。结果会立即显示。例如，前面的 if 语句在这里显示了两次。

```
>> num = -4;
>> if num < 0
    num = abs(num)
end
num =
    4

>> num = 5;
>> if num < 0
    num = abs(num)
end
>>
```

请注意，赋值的输出未被抑制，因此如果执行了动作，将显示动作的结果。第一次变量的值为负数，因此执行动作并修改变量，但在第二种情况下变量为正数，因此跳过动作。

例如，可以使用此方法确保不在负数上使用平方根函数。以下脚本提示用户输入一个数字，并打印其平方根。如果用户输入负数，if 语句会在计算平方根之前将其更改为正数。

```
sqrtifexamp.m
% Prompt the user for a number and print its sqrt
num = input('Please enter a number: ');
% If the user entered a negative number, change it
if num < 0
    num = abs(num);
end
fprintf('The sqrt of %.1f is %.1f\n',num,sqrt(num))
```

以下是运行此脚本的两个示例：

```
>> sqrtifexamp
Please enter a number: -4.2
The sqrt of 4.2 is 2.0

>> sqrtifexamp
Please enter a number: 1.44
The sqrt of 1.4 is 1.2
```

请注意，在脚本中，赋值语句的输出被抑制了。在这种情况下，if 语句的动作是单个赋值语句。动作可以是任意数量的有效语句。例如，我们可能希望向用户打印一条说明，指出输入的数字正在被更改。

```
sqrtifexample.m
% Prompt the user for a number and print its sqrt
num = input('Please enter a number: ');
% If the user entered a negative number, tell
% the user and change it
if num < 0
disp('Ok, we'll use the absolute value')
num = abs(num);
end
fprintf('The sqrt of %.1f is %.1f\n',num,sqrt(num))
```

>> sqrtifexample
请输入一个数字：-25
好的，我们将使用绝对值
25.0 的平方根是 5.0

### 注意

如这里所示，disp 语句中的两个单引号用于打印一个单引号。

## 练习 3.2

编写一个 if 语句，如果变量 hours 的值小于 40，则打印 “你没有加班费！”。分别在 hours 小于和大于 40 时测试该 if 语句。

## 快速问题！

假设我们想要创建一个从 mymin 到 mymax 的递增整数值向量。我们将编写一个名为 createvec 的函数，它接收两个输入参数 mymin 和 mymax，并返回一个从 mymin 到 mymax 且步长为一的向量。首先，我们需要确保 mymin 的值小于 mymax 的值。如果不是，则在创建向量之前需要交换它们的值。我们该如何实现？

如果这样做，则 a 的值会丢失！相反，我们需要先将 a 的值赋给一个临时变量，以免丢失该值。算法如下：

- 1. 将 a 的值赋给 temp。
- 2. 将 b 的值赋给 a
- 3. 将 temp 的值赋给 b

答：交换值需要一个临时变量。例如，假设我们有两个变量 a 和 b，存储以下值：
a = 3;
b = 5;
要交换值，我们不能只将 b 的值赋给 a
a = b;

```
>> temp = a;
a =
5
>> b = temp
b =
3
```

## 快速问题！—续

现在来看函数。使用 if 语句来确定是否需要交换。

```
createvec.m
% function createvec = createvec(mymin, mymax)
% createvec creates a vector that iterates from a
% specified minimum to a maximum
% Format of call: createvec(minimum, maximum)
% Returns a vector

% If the "minimum" isn't smaller than the "maximum",
% exchange the values using a temporary variable
if mymin > mymax
    temp = mymin;
    mymin = mymax;
    mymax = temp;
end

% Use the colon operator to create the vector
outvec = mymin:mymax;
end
```

调用该函数的示例如下：

```
>> createvec(4,6)
ans =
  4     5     6

>> createvec(7,3)
ans =
  3     4     5     6     7
```

### 3.2.1 表示逻辑真和假

已经说明，概念上为真的表达式具有逻辑值 1，而概念上为假的表达式具有逻辑值 0。在 MATLAB 中表示逻辑真和假的概念略有不同。假的概念由值 0 表示，但真的概念可以由任何非零值表示（不仅仅是 1）。这可能导致一些奇怪的逻辑表达式。例如，考虑以下 if 语句：

```
>> if 5
    disp('Yes, this is true!')
end
Yes, this is true!
```




由于 5 是非零值，条件为 **真**。因此，当此 **逻辑** 表达式被求值时，它将为 **真**，所以 **disp** 函数将被执行，并显示“是的，这是真的！”。当然，这是一个非常奇怪的 **if** 语句，希望永远不会遇到！

然而，表达式中的一个简单错误可能导致类似结果。例如，假设用户被提示为是/否问题输入‘Y’或‘N’的选择。

```
letter = input('Choice (Y/N) : ', 's');
```

在脚本中，如果用户响应了‘Y’，我们可能希望执行特定操作。大多数脚本都允许用户输入小写或大写；例如，输入‘y’或‘Y’均表示“yes”。如果“letter”的值为‘y’或‘Y’，则返回 **真** 的正确表达式为

```
letter == 'y' || letter == 'Y'
```

然而，如果错误地写成

```
letter == 'y' || 'Y'
```

此表达式将始终为 **真**，无论变量 **letter** 的值如何。这是因为‘Y’是非零值，因此它是一个 **真** 表达式。表达式的第一部分可能为 **假**，但由于第二个表达式为 **真**，整个表达式将为 **真**。

## 3.3 IF-ELSE 语句

**if** 语句选择是否执行某个操作。在两个操作之间选择，或从多个操作中选择，是通过使用 **if-else**、嵌套 **if** 和 **switch** 语句来完成的。

**if-else** 语句用于在两个语句或语句组之间进行选择。其一般形式为：

```
if condition
    action1
else
    action2
end
```

首先，求值 **条件**。如果它为 **真**，则执行指定为“action1”的语句组，然后 **if-else** 语句结束。如果条件为 **假**，则执行指定为“action2”的第二组语句，然后 **if-else** 语句结束。第一组语句（“action1”）称为 **if** 子句的操作；它是在表达式为 **真** 时执行的内容。第二组语句（“action2”）称为 **else** 子句的操作；它是在表达式为 **假** 时执行的内容。这些操作中只会执行一个，且只能执行一个——执行哪个取决于条件的值。

例如，要判断并打印 0 到 1 范围内的随机数是否小于 0.5，可以使用 if-else 语句：

```
if rand < 0.5
    disp('It was less than .5')
else
    disp('It was not less than .5')
end
```

### 练习 3.3

编写一个名为 printsindegrad 的脚本，它将：

- 1. 提示用户输入一个角度
- 2. 提示用户输入 (r)adians 或 (d)egrees，默认值为弧度。
- 3. 如果用户输入 'd'，则将使用 sin 函数来获取角度（以度为单位）的正弦值；否则，将使用 sin 函数。使用哪个正弦函数完全取决于用户是否输入 'd'。'd' 表示度数，因此使用 sind；否则，对于任何其他字符，默认假设为弧度，因此使用 sin。
- 4. 打印结果。

运行脚本的示例如下：

```
>> printsindegrad
Enter the angle: 45
(r)adians (the default) or (d)egrees: d
The sin is 0.71

>> printsindegrad
Enter the angle: pi
(r)adians (the default) or (d)egrees: r
The sin is 0.00
```

if-else 语句的一个应用是检查脚本输入中的错误（这称为错误检查）。例如，之前的一个脚本提示用户输入半径，然后用它来计算圆的面积。但是，它没有检查半径是否有效（例如，正数）。下面是一个检查半径的修改脚本：

```
checkradius.m
% This script calculates the area of a circle
% It error-checks the user's radius
radius = input('Please enter the radius: ');
if radius < 0
    fprintf('Sorry: %.2f is not a valid radius\n', radius)
else
    area = calcarea(radius);
    fprintf('For a circle with a radius of %.2f', radius)
    fprintf(' the area is %.2f\n',area)
end
```

当用户输入无效半径和有效半径时运行此脚本的示例如下：

```
>> checkradius
Please enter the radius: -4
Sorry: -4.00 is not a valid radius
>> checkradius
Please enter the radius: 5.5
For a circle with a radius of 5.50, the area is 95.03
```

本示例中的 `if-else` 语句在两个操作之间进行选择：打印错误消息，或使用半径计算面积然后打印结果。请注意，`if` 子句的操作是单个语句，而 `else` 子句的操作是三个语句的组。

## 3.4 嵌套 IF-ELSE 语句

`if-else` 语句用于在两个操作之间进行选择。要从多于两个操作中选择，可以 *嵌套* `if-else` 语句，即将一条语句放在另一条语句内。例如，考虑实现以下连续数学函数 y = f(x)：

| 条件 | y |
|------|---|
| x < -1 | 1 |
| -1 <= x <= 2 | x^2 |
| x > 2 | 4 |

y 的值取决于 x 的值，x 可能位于三个可能范围中的一个。选择哪个范围可以使用三个独立的 if 语句来完成，如下所示：

```
if x < -1
    y = 1;
end
if x >= -1 & x <= 2
    y = x^2;
end
if x > 2
    y = 4;
end
```

由于这三种可能性是互斥的，可以使用三个独立的 if 语句来确定 y 的值。然而，这不是很高效的代码：无论 x 落在哪个范围，都必须求值所有三个逻辑表达式。例如，如果 x 小于 -1，则第一个表达式为真，1 将被赋给 y。然而，接下来两个 if 语句中的两个表达式仍然会被求值。与以前的写法不同，可以将表达式 *嵌套*，以便在发现表达式为真时结束语句：

```
if x < -1
  y = 1;
else % We are here, x must be >= -1
  % Use an if-else statement to choose
  % between the two remaining ranges
  if x <= 2
    y = x^2;
  else % No need to check
    % If we are here, x must be > 2
    y = 4;
  end
end
```

通过使用嵌套 if-else 从三种可能性中进行选择，不必像前面的示例那样测试所有条件。在这种情况下，如果 x 小于 -1，则执行将 1 赋给 y 的语句，if-else 语句完成，因此不会测试其他条件。但是，如果 x 不小于 -1，则执行 else 子句。如果执行了 else 子句，则我们已经知道 x 大于或等于 -1，因此不需要再测试该部分。

相反，只剩下两种可能性：要么 x 小于或等于 2，要么 x 大于 2。使用 if-else 语句在这两种可能性之间进行选择。因此，else 子句的操作是另一个 if-else 语句。虽然它很长，但这是一个 if-else 语句，即嵌套 if-else 语句。操作被缩进以显示语句的结构。以这种方式嵌套 if-else 语句可以用于从 3、4、5、6 等中进行选择。可能性几乎是无穷无尽的！

这实际上是一种特殊的嵌套 if-else 语句的示例，称为 *级联 if-else* 语句。这是一种嵌套 if-else 语句，其中条件和操作以阶梯状模式级联（类似于瀑布）。

### 3.4.1 elseif 子句

### 编程概念

在大多数编程语言中，从多个选项中选择意味着使用嵌套 if-else 语句。但是，MATLAB 还有另一种使用 elseif 子句来完成此操作的方法。

### 高效方法

要从多于两个操作中选择，请使用 elseif 子句。例如，如果有 n 个选择（在此示例中 n > 3），则将使用以下一般形式：

```
if condition1
    action1
elseif condition2
    action2
elseif condition3
    action3
% etc. there can be many of these
else
    actionn % the nth action
end
```

if、elseif 和 else 子句的操作自然地由保留字 if、elseif、else 和 end 括起来。例如，前面的示例可以使用 elseif 子句而不是嵌套 if-else 语句来编写：

```
if x < -1
    y = 1;
elseif x <= 2
    y = x^2;
else
    y = 4;
end
```

请注意，在此示例中只需要一个 end。因此，完成此任务有三种方法：使用三个独立的 if 语句、使用嵌套 if-else 语句，以及使用带有 elseif 子句的 if 语句（这是最简单的方法）。这可以实现为一个函数，接收 x 的值并返回相应的 y 值。

```
calcy.m
function y = calcy(x)
% calcy calculates y as a function of x
% Format of call: calcy(x)
% y = 1   if   x < -1
% y = x^2  if  -1 <= x <= 2
% y = 4   if   x > 2

if x < -1
    y = 1;
elseif x <= 2
    y = x^2;
else
    y = 4;
end
end
```




>> x = 1.1;
>> y = calc(x)
y =
   1.2100

## 快速问题！

如何编写一个函数来判断输入参数是标量、向量还是矩阵？

答：为此，可以使用 size 函数来查找输入参数的维度。如果行数和列数都等于 1，则输入参数是标量。另一方面，如果只有一个维度是 1，则输入参数是向量（行向量或列向量）。如果两个维度都不是 1，则输入参数是矩阵。可以使用嵌套 if-else 语句来测试这三种情况。在此示例中，函数返回单词 'scalar'、'vector' 或 'matrix'。

```
findargtype.m
function outtype = findargtype(inputarg)
% findargtype determines whether the input
% argument is a scalar, vector, or matrix
% Format of call: findargtype(inputArgument)
% Returns a string

[r c] = size(inputarg);
if r == 1 && c == 1
    outtype = 'scalar';
elseif r == 1 || c == 1
    outtype = 'vector';
else
    outtype = 'matrix';
end
end
```

调用此函数的示例如下：

```
>> findargtype(33)
ans =
scalar
```

```
>> findargtype([2:5])
ans =
vector
```

```
>> findargtype(zeros(2,3))
ans =
matrix
```

> 注意：无需检查最后一种情况：如果输入参数既不是标量也不是向量，那它必定是矩阵！

### 练习 3.4

修改函数 findargtype，使其根据输入参数返回 'scalar'、'row vector'、'column vector' 或 'matrix'。

另一个示例演示了从多个选项中进行选择。以下函数接收一个整数测验成绩，该成绩应在 0 到 10 的范围内。然后函数根据以下方案返回相应的字母等级：9 或 10 为 'A'，8 为 'B'，7 为 'C'，6 为 'D'，其他任何情况均为 'F'。由于这些可能性是互斥的，我们可以使用独立的 if 语句来实现评分方案。然而，使用一个带有多个 elseif 子句的 if-else 语句更高效。此外，如果测验成绩无效，函数将返回值 'X'。该函数假设输入为整数。

```
letgrade.m
function grade = letgrade (quiz)
% letgrade returns the letter grade corresponding
% to the integer quiz grade argument
% Format of call: letgrade (integerquiz)
% Returns a character

% First, error-check
if quiz < 0 || quiz > 10
    grade = 'X';
end

% If here, it is valid so figure out the
% corresponding letter grade
elseif quiz == 9 || quiz == 10
    grade = 'A';
elseif quiz == 8
    grade = 'B';
elseif quiz == 7
    grade = 'C';
elseif quiz == 6
    grade = 'D';
else
    grade = 'F';
end
end
```

调用此函数的三个示例如下：

```
>> quiz = 8;
>> lettergrade = letgrade (quiz)
lettergrade =
B

>> quiz = 4;
>> letgrade (quiz)
ans =
F

>> lg = letgrade(22)
lg =
X
```

在此 if 语句中选择要返回的适当字母等级的部分，所有逻辑表达式都在测试变量 quiz 的值，以查看它是否等于几个可能的值，按顺序（先是 9 或 10，然后是 8，然后是 7，等等）。此部分可以替换为 switch 语句。

## 3.5 switch 语句

switch 语句通常可以替代嵌套 if-else 或带有多个 elseif 子句的 if 语句。当需要测试一个表达式是否等于几个可能值之一时，使用 switch 语句。

switch 语句的一般形式如下：

```
switch switch_expression
   case caseexp1
      action1
   case caseexp2
      action2
   case caseexp3
      action3
   % etc: there can be many of these
   otherwise
      actionn
end
```

switch 语句以保留字 switch 开头，以保留字 end 结尾。switch_expression 会依次与各个 case 表达式（caseexp1、caseexp2 等）进行比较。例如，如果 switch_expression 的值与 caseexp1 匹配，则执行 action1 并且 switch 语句结束。如果值与 caseexp3 匹配，则执行 action3；一般而言，如果值与 caseexp 匹配（其中 i 可以是 1 到 n 之间的任何整数），则执行 actioni。如果 switch_expression 的值与任何 case 表达式都不匹配，则执行 otherwise 关键字后面的操作（即第 n 个操作 actionn）。

对于前面的示例，switch 语句可以如下使用：

```
switchletgrade.m
function grade = switchletgrade(quiz)
% switchletgrade returns the letter grade corresponding
% to the integer quiz grade argument using switch
% Format of call: switchletgrade(integerQuiz)
% Returns a character
```

注意：假设用户将输入一个整数值。如果用户没有这样做，将打印错误消息或返回错误结果。第 4 章将讨论补救方法。

```
% First, error-check
if quiz < 0 || quiz > 10
    grade = 'X';
else
    % If here, it is valid so figure out the
    % corresponding letter grade using a switch
    switch quiz
        case 10
            grade = 'A';
        case 9
            grade = 'A';
        case 8
            grade = 'B';
        case 7
            grade = 'C';
        case 6
            grade = 'D';
        otherwise
            grade = 'F';
    end
end
end
```

调用此函数的两个示例如下：

```
>> quiz = 22;
>> lg = switchletgrade(quiz)
lg =
X
>> switchletgrade(9)
ans =
A
```

由于希望为多个等级执行相同的打印 'A' 操作，可以将它们合并如下：

```
switch quiz
    case {10, 9}
        grade = 'A';
    case 8
        grade = 'B';
    % etc.
```

围绕 case 表达式 10 和 9 的花括号是必需的。

在此示例中，我们首先使用 if-else 语句进行错误检查。然后，如果成绩在有效范围内，就使用 switch 语句来查找相应的字母等级。

有时，**otherwise** 子句用于错误消息。例如，如果用户只应输入 1、3 或 5，则脚本可以按以下方式组织：

```
switcherror.m
% Example of otherwise for error message
choice = input('Enter a 1, 3, or 5: ');
switch choice
    case 1
        disp('It's a one!!!')
    case 3
        disp('It's a three!!!')
    case 5
        disp('It's a five!!!')
    otherwise
        disp('Follow directions next time!!!')
end
```

在此示例中，如果用户正确输入了有效选项之一，则会执行相应操作。如果用户没有这样做，则由 **otherwise** 子句处理打印错误消息。请注意字符串中使用两个单引号来打印一个单引号。

```
>> switcherror
Enter a 1, 3, or 5: 4
Follow directions next time!!!
```

## 3.6 menu 函数

MATLAB 有一个名为 **menu** 的内置函数，它将显示一个带有选项按钮的 Figure 窗口。传递给 menu 函数的第一个字符串是标题（一条指令），其余的是出现在按钮上的标签。该函数返回被按下的按钮的编号。例如，

```
>> mypick = menu('Pick a pizza', 'Cheese', 'Shroom', 'Sausage');
```

这将显示图 3.1 中的 Figure 窗口，并将用户按钮操作的结果存储在变量 **mypick** 中。

![](img/bc8d48fdf2085fada03ec857f02d9145_113_0.png)

**图 3.1** Figure 窗口中的菜单

有三个按钮，其对应值分别为 1、2 和 3。例如，如果用户按下“Sausage”按钮，**mypick** 的值将为 3：

```
>> mypick
mypick =
     3
```

请注意，字符串‘Cheese’、‘Shroom’和‘Sausage’只是按钮上的标签。在此示例中，按钮操作的实际值将是 1、2 或 3。

使用此 menu 函数的脚本随后将使用 if-else 语句或 switch 语句，根据按下的按钮采取相应操作。例如，以下脚本仅使用 switch 语句打印要订购的披萨类型。

```
pickpizza.m
%This script asks the user for a type of pizza
% and prints which type to order using a switch
mypick = menu('Pick a pizza', 'Cheese', 'Shroom', 'Sausage');
switch mypick
  case 1
    disp('Order a cheese pizza')
  case 2
    disp('Order a mushroom pizza')
  case 3
    disp('Order a sausage pizza')
  otherwise
    disp('No pizza for us today')
end
```

运行此脚本并单击“Sausage”按钮的示例如下：

```
>> pickpizza
Order a sausage pizza
```

## 快速问题！

如何在此 switch 语句中触发 otherwise 操作？答：如果用户单击菜单框右上角的红色“X”而不是三个按钮之一，则 menu 函数返回的值将为 0，这将导致执行 otherwise 子句。这也可以通过使用 case 0 标签而不是 otherwise 来实现。

在此脚本中，与其使用 switch 语句，不如使用带有 elseif 子句的 if-else 语句作为替代方法。

```
pickpizzaelseif.m
%This script asks the user for a type of pizza
% and prints which type to order using if-else
mypick = menu('Pick a pizza', 'Cheese', 'Shroom', 'Sausage');
if mypick == 1
  disp('Order a cheese pizza')
```





```matlab
elseif mypick == 2
    disp('Order a mushroom pizza')
elseif mypick == 3
    disp('Order a sausage pizza')
else
    disp('No pizza for us today')
end
```

## 练习 3.5

编写一个函数，该函数将接收一个数字作为输入参数。它将使用 `menu` 函数显示“Choose a function”，并带有标记为‘fix’、‘floor’和‘abs’的按钮。使用 `switch` 语句，该函数将计算并返回请求的函数（例如，如果选择‘abs’，该函数将返回输入参数的绝对值。如果用户点击红色的‘X’而不是按按钮，则选择第四个函数返回。

## 3.7 MATLAB 中的“IS”函数

MATLAB 中有许多内置函数用于测试某件事是否为真；这些函数的名称以单词“is”开头。由于这些函数经常用于 `if` 语句，因此在本章中介绍。例如，名为 `isletter` 的函数：如果字符参数是字母表中的字母，则返回逻辑 1，否则返回 0：

```
>> isletter('h')
ans =
    1

>> isletter('4')
ans =
    0
```

`isletter` 函数将返回逻辑真或假，以便可以在 `if` 语句的条件中使用。例如，以下代码会提示用户输入一个字符，然后打印它是否是字母：

```
mychar = input('Please enter a char: ', 's');
if isletter(mychar)
    disp('Is a letter')
else
    disp('Not a letter')
end
```

在 `if` 语句中使用时，无需测试值以查看 `isletter` 的结果是否等于 1 或 0；这是多余的。换句话说，在 `if` 语句的条件中。

```
isletter(mychar)
```

和

```
isletter(mychar) == 1
```

将产生相同的结果。

## 快速问题！

我们如何编写自己的函数 `myisletter` 以实现与 `isletter` 相同的结果？

答案：该函数将比较字符在字符编码中的位置。

```
myisletter.m
function outlog = myisletter(inchar)
% myisletter returns true if the input argument
% is a letter of the alphabet or false if not
% Format of call: myisletter(inputCharacter)
% Returns logical 1 or 0

if inchar >= 'a' && inchar <= 'z' ...
    || inchar >= 'A' && inchar <= 'Z'
    outlog = logical(1);
else
    outlog = logical(0);
end
end
```

请记住，有必要同时检查小写和大写字母。此外，该函数必须返回逻辑 1 或 0。

如果变量为空，`isempty` 函数返回逻辑真；如果变量有值，则返回逻辑假；如果变量不存在，则返回错误消息。因此，可以用它来确定变量是否已有值。例如，

```
>> clear
>> isempty(evcc)
??? Undefined function or variable 'evcc'.
```

```
>> evcc = [];
>> isempty(evcc)
ans =
 1

>> evcc = [evcc 11];
>> isempty(evcc)
ans =
 0
```

`isempty` 函数还可以确定字符串变量是否为空。例如，以下内容可用于确定用户在 `input` 函数中是否输入了字符串：

```
>> istr = input('Please enter a string: ', 's');
Please enter a string:
>> isempty(istr)
ans =
 1
```

## 练习 3.6

提示用户输入一个字符串，然后打印用户输入的字符串，或者如果用户未输入字符串，则打印错误消息。

`iskeyword` 函数将确定一个名称是否是 MATLAB 中的关键字，因此不能用作标识符名称。单独使用（无参数），它将返回所有关键字的列表。请注意，像“sin”这样的函数名称不是关键字，因此如果用作标识符名称，它们的值可以被覆盖。

```
>> iskeyword('sin')
ans =
 0
```

```
>> iskeyword('switch')
ans =
 1
```

```
>> iskeyword
ans =
'break'
'case'
'catch'
% etc.
```

还有许多其他“is”函数；它们的列表可以在 Help 浏览器中找到。

## 总结

### 常见陷阱

- 使用 = 而不是 == 来判断相等
- 在将字符串变量与字符串进行比较时未使用引号，例如在 `letter == y` 中而不是 `letter == 'y'`
- 混淆 `&&` 和 `||`
- 混淆 `||` 和 `xor`
- 在双字符运算符中加入空格（例如，键入 "< =" 而不是 "<="）。
- 未拼写出完整的逻辑表达式。例如，键入 `radius || height <= 0` 而不是 `radius <= 0 || height <= 0`，或键入 `letter == 'y' || 'Y'` 而不是 `letter == 'y' || letter == 'Y'`。请注意，这些在逻辑上是不正确的，但不会导致错误消息。另请注意，表达式 `letter == 'y' || 'Y'` 无论变量 `letter` 的值如何，始终为真，因为 'Y' 是非零值，因此是真表达式。
- 编写比必要更复杂的条件，例如 `if (x <= 5) == 1` 而不是仅 `if (x <= 5)`
- 在错误检查中使用 `if` 语句而不是 `if-else` 语句：例如，`if error occurs print error message end continue rest of code` 而不是

```
if error occurs
    print error message
else
    continue rest of code
end
```

在第一个示例中，将打印错误消息，但程序仍会继续运行。

### 编程风格指南

- 使用缩进来显示脚本或函数的结构。特别是，`if` 语句中的操作应缩进。
- 当不需要 `else` 子句时，应使用 `if` 语句而不是 `if-else` 语句。以下不是示例：

```
if unit == 'i'
    len = len * 2.54;
else
    len = len; % this does nothing so skip it!
end
```

相反，只需使用：

```
if unit == 'i'
    len = len * 2.54;
end
```

- 不要在 `else` 或 `elseif` 子句中添加不必要的条件。例如，以下代码如果变量“number”的值等于 5，则打印一件事；否则打印另一件事。

```
if number == 5
    disp('It is a 5')
elseif number ~= 5
    disp('It is not a 5')
end
```

然而，第二个条件不是必需的。值要么是 5，要么不是，因此只需 `else` 即可处理此情况：

```
if number == 5
    disp('It is a 5')
else
    disp('It is not a 5')
end
```

- 使用 `menu` 函数时，确保程序能处理用户点击菜单框上的红色‘X’而不是按按钮的情况。

| MATLAB 保留字 | |
| --- | --- |
| if | case |
| else | otherwise |
| switch | elseif |

| MATLAB 函数和命令 | |
| --- | --- |
| true | menu |
| false | isletter |
| xor | isempty |
| sind | iskeyword |

| MATLAB 运算符 | |
| --- | --- |
| 小于 < | 不等于 ~= |
| 大于 > | 标量或 || |
| 小于或等于 <= | 标量与 && |
| 大于或等于 >= | 非 ~ |
| 相等 == | |

## 练习

- 1. 以下表达式的结果是什么？
- `'b' >= 'c' - 1`
- `3 == 2 + 1`
- `(3 == 2) + 1`
- `xor(5 < 6, 8 > 4)`

- 2. 编写一个脚本来测试用户是否能遵循指令。它提示用户输入一个 'X'。如果用户输入的不是 'x'，则打印错误消息；否则，脚本不执行任何操作。

- 3. 编写一个函数 `nexthour`，它接收一个整数参数（即一天中的小时），并返回下一个小时。这假设使用 12 小时制，因此，例如，12 之后的下一个小时是 1。以下是调用此函数的两个示例。

```
>> fprintf('The next hour will be %d.\n',nexthour(3))
The next hour will be 4.
>> fprintf('The next hour will be %d.\n',nexthour(12))
The next hour will be 1.
```

- 4. 编写一个脚本来计算金字塔的体积，体积为 1/3 * 底面积 * 高度，其中底面积 = 长 * 宽。提示用户输入长度、宽度和高度的值，然后计算金字塔的体积。当用户输入每个值时，还会提示输入 'f' 表示英寸或 'c' 表示厘米。（注：2.54 厘米 = 1 英寸。）脚本应以三位小数打印以立方英寸为单位的体积。例如，输出格式如下：

本程序将计算金字塔的体积。
输入底面长度：50
是 i 还是 c？i
输入底面宽度：6
是 i 还是 c？c
输入高度：4
是 i 还是 c？i

金字塔的体积为 xxx.xxx 立方英寸。

- 5. 编写一个脚本来提示用户输入一个字符，然后打印它是字母表中的字母，或者不是。

- 6. 编写一个脚本，提示用户输入分数的分子和分母。如果分母为 0，则打印错误消息，指出无法除以 0。如果分母不为 0，则打印分数的结果。

- 7. 椭圆的离心率定义为 \(\sqrt{1 - \frac{b^2}{a^2}}\)，其中 \(a\) 是椭圆的长半轴，\(b\) 是椭圆的短半轴。脚本提示用户输入 \(a\) 和 \(b\) 的值。由于除以 0 不可能，如果 \(a\) 的值为 0，脚本将打印错误消息（不过它会忽略任何其他错误）。如果 \(a\) 不为 0，脚本将调用一个函数来计算并返回离心率，然后脚本打印结果。编写脚本和函数。

- 8. 收缩压和舒张压分别在心脏泵血和心脏休息时测得。一项生物医学实验仅针对血压最佳的受试者进行。最佳血压定义为收缩压小于 120 且舒张压小于 80。编写一个脚本，提示输入某人的收缩压和舒张压，并打印该人是否是该实验的候选者。

- 9. 流体力学中，稳态流体通过截面积变化的流管时的连续性方程，将两个点处的密度、速度和面积的乘积相等。对于不可压缩流动，密度为常数，因此方程为 \(A_1V_1 = A_2V_2\)。如果已知面积和 \(V_1\)，则可以通过 \(\frac{A_1}{A_2}V_1\) 求得 \(V_2\)。因此，第二点处的速度是增加还是减少取决于两个点的面积。编写一个脚本，提示用户输入两个面积（单位：平方英尺），并打印第二点处的速度相对于第一点处是增加、减少还是保持不变。





- 10. 在化学中，水溶液的 pH 值是衡量其酸碱度的指标。pH 刻度范围为 0 到 14（包含 0 和 14）。pH 值为 7 的溶液称为中性，pH 值大于 7 的溶液为碱性，pH 值小于 7 的溶液为酸性。编写一个脚本，提示用户输入溶液的 pH 值，并打印它是中性、碱性还是酸性。如果用户输入了无效的 pH 值，将打印一条错误消息。

- 11. 编写一个函数 createvecMtoN，它将创建并返回一个从 m 到 n 的整数向量（其中 m 是第一个输入参数，n 是第二个），无论 m 是小于 n 还是大于 n。如果 m 等于 n，则该‘向量’将只是 1 x 1 或一个标量。

- 12. 编写一个函数 flipvec，它将接收一个输入参数。如果输入参数是行向量，函数将反转顺序并返回一个新的行向量。如果输入参数是列向量，函数将反转顺序并返回一个新的列向量。如果输入参数是矩阵或标量，函数将原样返回输入参数。

- 13. 在脚本中，用户应在响应提示时输入 ‘y’ 或 ‘n’。用户的输入将被读入一个名为 ‘letter’ 的字符变量。如果用户输入 ‘y’ 或 ‘Y’，脚本将打印 ‘OK, continuing!’；如果用户输入 ‘n’ 或 ‘N’，将打印 ‘OK, halting!’；如果用户输入其他任何内容，将打印 ‘Error’。首先将此语句放入脚本中：

```
letter = input('Enter your answer: ', 's');
```

使用单个嵌套 if-else 语句编写脚本（允许使用 elseif 子句）。

- 14. 使用 switch 语句而不是上一题的脚本编写该脚本。

- 15. 在空气动力学中，马赫数是一个关键量。它定义为物体（例如飞机）的速度与声速之比。如果马赫数小于 1，则流动为亚音速；如果马赫数等于 1，则流动为跨音速；如果马赫数大于 1，则流动为超音速。编写一个脚本，提示用户输入飞机的速度和飞机当前高度处的声速，并打印状态是亚音速、跨音速还是超音速。

- 16. 编写一个脚本，提示用户输入摄氏度温度，然后输入 ‘F’ 表示华氏度或 ‘K’ 表示开尔文。脚本将打印用户指定的温标下的相应温度。例如，输出可能如下所示：

```
Enter the temp in degrees C: 29.3
Do you want K or F? F
The temp in degrees F is 84.7
```

输出格式应严格按照指定。转换公式如下：

```
F = 9/5 C + 32
K = C + 273.15
```

- 17. 编写一个脚本，生成一个随机整数，并打印该随机整数是偶数还是奇数。（提示：偶数能被 2 整除，而奇数不能，因此检查除以 2 后的余数。）

- 18. 编写一个函数 `isdivby4`，它将接收一个整数输入参数，如果输入参数能被 4 整除，则返回逻辑值 1 表示 `true`，否则返回 `logical false`。

- 19. 编写一个函数 `isint`，它将接收一个数值输入参数 `innum`，如果该数字是整数，则返回 1 表示 `true`，否则返回 0 表示 `false`。利用这样一个事实：如果 `innum` 是整数，则它应等于 `int32(innum)`。不幸的是，由于舍入误差，应当注意，如果输入参数接近整数，则可能得到逻辑值 1 表示 `true`。因此，输出可能不是你所期望的，如下所示。

>> `isint(4)`
ans =
    1

>> `isint(4.9999)`
ans =
    0

>> `isint(4.999999999999999999999999999999)`
ans =
    1

- 20. 毕达哥拉斯三元组是一组正整数 (a,b,c)，满足 a^2 + b^2 = c^2。编写一个函数 `ispythag`，它将接收三个正整数（按顺序 a、b、c），如果它们构成毕达哥拉斯三元组，则返回逻辑值 1 表示 `true`，否则返回 0 表示 `false`。

- 21. 在流体动力学中，雷诺数 Re 是一个无量纲数，用于确定流体流动的性质。对于内部流动（例如，水流过管道），流动可分类如下：

| Re <= 2300 | 层流区 |
| --- | --- |
| 2300 < Re <= 4000 | 过渡区 |
| Re > 4000 | 湍流区 |

编写一个脚本，提示用户输入流动的雷诺数，并打印流动所在的区域。运行脚本的示例如下：

>> `Reynolds`
Enter a Reynolds number: 3500
The flow is in transition region

使用 `switch` 编写选择语句是个好主意吗？为什么或为什么不？

- 22. 菱形的面积 A 定义为 A = d1*d2 / 2，其中 d1 和 d2 是两条对角线的长度。编写一个脚本 `rhombus`，首先提示用户输入两条对角线的长度。如果其中任何一个是负数或零，脚本将打印一条错误消息。否则，如果两者均为正数，它将调用函数 `rhombusarea` 来返回菱形的面积，并打印结果。也要编写该函数！对角线的长度（可假设单位为英寸）将传递给 `rhombusarea` 函数。

全球温度变化已导致世界许多地区出现新的风暴模式。追踪风速和各种风暴类别对于理解这些温度变化的影响至关重要。处理风暴数据的程序将使用选择语句来确定风暴的严重程度，并根据数据做出决策。

- 23. 风暴是热带低气压、热带风暴还是飓风，取决于平均持续风速。以英里每小时为单位，如果风速小于 38 mph，则风暴为热带低气压；如果风速在 39 到 73 mph 之间，则为热带风暴；如果风速 ≥ 74 mph，则为飓风。编写一个脚本，提示用户输入风暴的风速，并打印是什么类型的风暴。

- 24. 飓风根据风速进行分类。下表显示了不同风速范围的飓风类别编号以及风暴潮高度（以正常水面以上英尺为单位）。

| 类别 | 风速 | 风暴潮 |
|---|---|---|
| 1 | 74–95 | 4–5 |
| 2 | 96–110 | 6–8 |
| 3 | 111–130 | 9–12 |
| 4 | 131–155 | 13–18 |
| 5 | >155 | >18 |

编写一个脚本，提示用户输入风速，并打印飓风类别编号和典型的风暴潮。

- 25. Beaufort 风力等级用于表征风力强度。该等级使用整数值，从力级 0（无风）到 12（飓风）。下面的脚本首先生成一个随机力级值。然后，它使用 switch 语句打印关于风力代表什么类型的消息。你需要将此 switch 语句重写为一个嵌套 if-else 语句，以实现完全相同的功能。你可以使用 else 和/或 elseif 子句。

```
ranforce = round(rand*12);

switch ranforce
    case 0
        disp('There is no wind')
    case [1, 2, 3, 4, 5, 6]
        disp('There is a breeze')
    case [7, 8, 9]
        disp('This is a gale')
    case [10, 11]
        disp('It is a storm')
    case 12
        disp('Hello, Hurricane!')
end
```

- 26. 云通常被分类为高层、中层或低层。云的高度是决定因素，但范围因温度而异。例如，在热带地区，分类可能基于以下高度范围（单位为英尺）：

| 低层 | 0-6500 |
|---|---|
| 中层 | 6500-20,000 |
| 高层 | >20,000 |

编写一个脚本，提示用户输入英尺单位的云高，并打印分类。

- 27. 将以下 **switch** 语句重写为一个嵌套 **if-else** 语句（可以使用 **elseif** 子句）。假设存在一个变量 **letter**，并且它已被初始化。

```
switch letter
    case 'x'
        disp('Hello')
    case {'y', 'Y'}
        disp('Yes')
    case 'Q'
        disp('Quit')
    otherwise
        disp('Error')
end
```

- 28. 将以下嵌套 **if-else** 语句重写为一个 **switch** 语句，以实现完全相同的功能。假设 **num** 是一个已初始化的整数变量，并且存在函数 **f1**、**f2**、**f3** 和 **f4**。在 **switch** 语句的操作中不要使用任何 **if** 或 **if-else** 语句；仅使用对这四个函数的调用。

```
if num < -2 || num > 4
    f1(num)
else
    if num <= 2
        if num >= 0
            f2(num)
        else
            f3(num)
        end
    else
        f4(num)
    end
end
```





29. 编写一个名为 areaMenu 的脚本，它将打印一个包含“cylinder”、“circle”和“rectangle”的列表。它会提示用户选择一个，然后提示用户输入相应的数量（例如，圆的半径），然后打印其面积。如果用户输入无效选择，脚本只需打印一条错误消息。脚本应使用嵌套 if-else 语句来完成此操作。以下是运行它的两个示例（单位假设为英寸）。

>> areaMenu
菜单
1. 圆柱体
2. 圆
3. 矩形
请选择一个：2
请输入圆的半径：4.1
面积是 52.81
>> areaMenu
菜单
1. 圆柱体
2. 圆
3. 矩形
请选择一个：3
请输入长度：4
请输入宽度：6
面积是 24.00

30. 修改 areaMenu 脚本，使用 switch 语句来决定计算哪个面积。

31. 修改 areaMenu 脚本（任一版本），使用内置的 menu 函数来代替打印菜单选项。

32. 编写一个脚本，提示用户输入变量 x 的值。然后，它使用 menu 函数在“sin(x)”、“cos(x)”和“tan(x)”之间提供选择。脚本将打印用户选择的 x 的函数。使用 if-else 语句来完成此操作。

33. 修改上述脚本，改用 switch 语句。

34. 编写一个函数，接收一个数字作为输入参数。它将使用 menu 函数显示“Choose a function”，并带有标记为“ceil”、“round”和“sign”的按钮。使用 switch 语句，函数将计算并返回请求的函数（例如，如果选择“round”，函数将返回输入参数的四舍五入值）。

35. 修改问题 34 中的函数，改用嵌套 if-else 语句。

### 36. 简化此语句：

```
if num < 0
   num = abs(num);
else
   num = num;
end
```

### 37. 简化此语句：

```
if val >= 4
   disp('OK')
elseif val < 4
   disp('smaller')
end
```

# 循环语句

| 循环语句 | 运行和 | 外层循环 |
| 计数循环 | 运行积 | 内层循环 |
| 条件循环 | 阶乘 | 无限循环 |
| 动作 | 预分配 | 计数 |
| 迭代 | 回显打印 | 错误检查 |
| 循环或迭代变量 | 嵌套循环 | |

| 4.1 for 循环 | 116 |
| 4.2 嵌套 for 循环 | 128 |
| 4.3 while 循环 | 139 |

考虑计算半径为 0.3 厘米的圆面积的问题。显然不需要 MATLAB 程序来完成此操作；你可以使用计算器，输入 $\pi * 0.3^2$。但是，如果需要一张圆面积表，半径从 0.1 厘米到 100 厘米，步长为 0.05（例如，0.1、0.15、0.2 等），使用计算器并全部写下来将非常繁琐。像 MATLAB 这样的计算机程序的一大用途就是能够重复此类过程。

本章将介绍 MATLAB 中允许重复其他语句的语句。执行此操作的语句称为 *looping statements*，或 *loops*。编程中有两种基本的循环类型：*counted loops* 和 *conditional loops*。计数循环是指重复语句指定次数的循环（因此，事先已知语句将重复多少次）。例如，在计数循环中，你可以说“重复这些语句 10 次”。条件循环也会重复语句，但事先不知道语句需要重复 *how many* 次。例如，使用条件循环时，你可以说“重复这些语句，直到此条件变为假”。任何循环中重复的语句称为循环的 *action*。

MATLAB 中有两种不同的循环语句：**for** 语句和 **while** 语句。在实践中，**for** 语句通常用作计数循环，而 **while** 用作条件循环。为了简单起见，这里将按此方式介绍。

## 4.1 THE FOR LOOP

**for** 语句，或 **for** 循环，用于在脚本或函数中需要重复语句，并且事先已知语句将重复多少次时。被重复的语句称为循环的动作。例如，可能已知循环的动作将重复五次。使用的术语是我们 **iterate** 循环动作五次。

用于迭代值的变量称为 **loop variable**，或 **iterator variable**。例如，该变量可能遍历 1 到 5 的整数（例如，1、2、3、4，然后是 5）。虽然变量名通常应具有助记性，但迭代变量通常命名为 i（如果需要多个迭代变量，则为 i、j、k、l 等）。这是历史原因，因为 Fortran 中整数变量的命名方式。但是，在 MATLAB 中，i 和 j 都是 √-1 的内置值，因此将其中任何一个用作循环变量都会覆盖该值。如果这不是问题，那么可以使用 i 作为循环变量。

**for** 循环的一般形式是

```
for loopvar = range
    action
end
```

其中 *loopvar* 是循环变量，“range”是循环变量要迭代的值范围，循环动作由直到 **end** 的所有语句组成。与 if 语句一样，动作被缩进以便更容易查看。范围可以使用任何向量来指定，但通常指定值范围的最简单方法是使用冒号运算符。

例如，以下内容打印从 1 到 5 的数字列：

```
for i = 1:5
    fprintf('%d\n',i)
end
```

此循环可以在命令窗口中输入，但与 if 和 switch 语句一样，循环在脚本和函数中更有意义。在命令窗口中，结果将在 **for** 循环之后出现：

```
>> for i = 1:5
    fprintf('%d\n',i)
end
```

- 1
- 2
- 3
- 4
- 5

**for** 语句完成的操作是，对于从 1 到 5（步长为 1）的每个 $i$ 值，打印 $i$ 的值，然后打印换行符。首先发生的是 $i$ 被初始化为值 1。然后，执行循环动作，即 **fprintf** 语句，它打印值 1（**i**），然后打印换行符以将光标向下移动。然后，$i$ 递增为值 2。

接下来，执行循环动作，打印 2 和换行符。然后，$i$ 递增到 3 并打印，接着 $i$ 递增到 4 并打印，最后 $i$ 递增到 5 并打印。$i$ 的最终值为 5；循环结束后可以使用此值。

### QUICK QUESTION!

如何打印以下整数列？

- 0
- 50
- 100
- 150
- 200

**答：** 在循环中，你可以从 0 开始打印这些值，每次递增 50，直到 200 结束。每个值都使用字段宽度 3 进行打印。

```
>> for i = 0:50:200
    fprintf('%3d\n', i)
end
```

## 4.1.1 求和与求积

**for** 循环的一个非常常见的应用是计算和与积。例如，我们不仅可以打印 1 到 5 的整数，还可以计算 1 到 5 的整数之和（或者，更一般地，1 到 $n$ 的和，其中 $n$ 是任意正整数）。基本上，我们想要实现

\(\sum_{i=1}^{n} i\)

或计算和 $1 + 2 + 3 + ... + n$。

为此，我们需要将每个值添加到 **running sum** 中。运行和会不断变化，因为我们不断向其中添加值。首先，和必须初始化为 0，然后在此示例中会变为 1（0 + 1），接着是 3（0 + 1 + 2），然后是 6（0 + 1 + 2 + 3），以此类推。

在计算和的函数中，我们需要一个循环或迭代变量 $i$，与之前一样，还需要一个变量来存储运行和。在此示例中，我们将使用输出参数 `runsum` 作为运行和。每次循环时，


i 的下一个值被加到 runsum 的值中。该函数将返回最终结果，即从 1 到输入参数 n 的所有整数之和，结果存储在输出参数 runsum 中。

```
sum1ToN.m
function runsum = sum1ToN(n)
% sum1ToN returns the sum of integers from 1 to n
% Format of call: sum1ToN(n)

runsum = 0;
for i = 1:n
    runsum = runsum + i;
end
```

例如，如果将 5 传递为输入参数 n 的值，该函数将计算并返回 1 + 2 + 3 + 4 + 5，即 15：

```
>> sum1ToN(5)
ans =
15
```

> 注意
> 在将和初始化为 0 以及在循环过程中对其进行加法时，输出被抑制了。

## 练习 4.1

编写一个名为 sumMtoN 的函数，它与前一个函数类似，但将计算从 m 到 n 的整数之和。例如，如果将整数 4 和 7 传递给该函数，它将计算 4 + 5 + 6 + 7：

```
>> sumMtoN(4,7)
ans =
22
```

for 循环的另一个非常常见的应用是查找累积乘积。例如，与其查找 1 到 n 的整数之和，不如查找 1 到 n 的整数之积。基本上，我们想要实现

![](img/bc8d48fdf2085fada03ec857f02d9145_131_0.png)

或计算乘积 1 * 2 * 3 * 4 * ... * n，这称为 n 的阶乘，写作 n!。

## 编程概念

基本算法与查找和类似，只不过我们需要将循环变量的每个值乘到累积乘积中。区别在于，虽然累积和变量初始化为 0，但累积乘积变量必须初始化为 1。因此，第一次将值乘以它时，不会改变原始值。

```
myfact.m
function runprod = myfact(n)
% myfact returns n!
% Format of call: myfact(n)
runprod = 1;
for i = 1:n
runprod = runprod * i;
end
end
```

任何正整数参数都可以传递给此函数，它将计算该数字的阶乘。例如，如果传递 5，该函数将计算并返回 1 * 2 * 3 * 4 * 5，即 120。

```
>> myfact(5)
ans =
120
```

## 高效方法

MATLAB 有一个内置函数 factorial，可用于查找整数 n 的阶乘。

```
>> factorial(5)
ans =
120
```

## 向量的求和与求积

之前的示例查找了固定间隔值的和或积，例如从 1 到整数 n。然而，我们经常希望查找向量中元素的和和/或积，而不论这些值是什么。例如，我们将编写一个函数来求向量中所有元素的和。

## 编程概念

向量作为参数传递给函数。函数遍历向量的所有元素，从 1 到向量的长度，将它们全部加到累积和中。

```
myvecsum.m
function outarg = myvecsum(vec)
% myvecsum returns the sum of the elements in a
% vector
% Format of call: myvecsum(vector)

outarg = 0;
for i = 1:length(vec)
    outarg = outarg + vec(i);
end
```

任何向量都可以传递给此函数；例如，我们可以直接在方括号中指定元素的值：

```
>> myvecsum([5 9 4])
ans =
   18
```

## 高效方法

MATLAB 有一个内置函数 sum，可用于求向量中所有值的和。同样，任何向量都可以传递给 sum 函数：

```
>> sum([5 9 4])
ans =
   18
```

函数 myvecsum 说明了一个非常重要的概念：遍历向量中的所有元素，对每个元素执行某些操作。在此示例中，我们将向量中的每个元素加到累积和中，该和存储在输出参数 outarg 中。请注意，循环变量 i 用作向量的索引。

第一次循环时，当 i 的值为 1，vec(1)（即 5）的值被加到 outarg 的值中（即 0 + 5，或 5）。第二次循环时，当 i 的值为 2，vec(2)（即 9）被加到 outarg 中（现在存储 5 + 9，或 14）。然后，第三次也是最后一次循环时，vec(3)（即 4）被加进去，因此 outarg 现在存储 0 + 5 + 9 + 4，即 18。

这实际上是将值存储在向量中的一个原因。向量中的值通常代表“同一事物”，因此在程序中通常会对每个元素执行相同的操作。实现此目的的 for 循环一般形式为

```
for i = 1:length(vectorvariable)
    do something with vectorvariable(i)
end
```

循环变量遍历向量中的所有元素，从 1 到末尾（由 length(vectorvariable) 给出），对每个元素执行某些操作，指定为 vectorvariable(i)。

作为另一个示例，我们将编写一个函数来查找向量中所有元素的乘积。

## 编程概念

向量作为参数传递给函数。函数遍历向量的所有元素，从 1 到向量的长度，将它们全部乘以累积乘积。

```
myvecprod.m
function outarg = myvecprod(vec)
% myvecprod returns the product of
% the elements in a vector
% Format of call: myvecprod(vector)

outarg = 1;
for i = 1:length(vec)
    outarg = outarg* vec(i);
end
end
```

```
>> myvecprod([5 9 4])
ans =
   180
```

## 高效方法

MATLAB 有一个内置函数 prod，可返回向量中所有值的乘积。

```
>> prod([5 9 4])
ans =
   180
```

## 快速问题！

我们如何编写一个函数 prodMToN 来计算并返回整数 m 到 n 的乘积，而不假设参数的特定顺序？换句话说，函数调用 prodMToN(3,6) 和 prodMToN(6,3) 都将返回 3*4*5*6 或 360 的结果。

答案在以下方框中。

## 编程概念

要从较小的值循环到较大的值，我们首先需要比较它们的值，并在必要时交换它们。

```
prodMToN.m
function prodn = prodMToN(m,n)
% prodMToN returns the product of m:n
% using a loop
% Format: prodMToN(m,n) or prodMToN(n,m)

% Make sure m is less than n
if m > n
    temp = m;
    m = n;
    n = temp;
end

% Loop to calculate the running product
runprod = 1;
for i = m:n
    runprod = runprod * i;
end
end
```

## 高效方法

与其交换 m 和 n 的值，不如使用步长为 +1 或 -1 的冒号运算符来创建向量。此外，与其循环计算累积乘积，不如使用 prod 函数。

```
prodMToNii.m
function output = prodMToNii(m,n)
% prodMToNii returns the product of m:n
% using : and prod
% Format: prodMToNii(m,n) or prodMToNii(n,m)

if m < n
    output = prod(m:n);
else
    output = prod(m:-1:n);
end
end
```

此外，MATLAB 具有 cumsum 和 cumprod 函数，它们返回累积和或累积乘积的向量。例如，对于以下向量，第一个值是 5，因此它是 cumsum 返回的向量中的第一个值。然后下一个值是 9，所以 5 + 9 是 14，最后 14 + 4 是 18。

```
>> vec = [5 9 4];
>> cumsum(vec)
ans =

 5  14  18
```

由于 vec 是行向量，结果也是行向量；将列向量传递给 cumsum 将得到列向量。累积乘积函数 cumprod 则计算 5，然后是 5 * 9，最后是 5 * 9 * 4：

```
>> cumprod(vec)
ans =

 5  45  180
```

cumsum 和 cumprod 函数将返回与输入向量具有相同维度的向量。

## 预分配向量

基本上有两种编程方法可用于模拟 cumsum 函数。一种方法是从空向量开始，将每个累积和值连接到向量中。然而，扩展向量效率很低。更好的方法是将向量预分配到正确的大小，然后将每个元素的值更改为连续的累积和。这里将展示这两种方法。

在以下函数中，输出参数初始化为空向量 []。然后，每次将向量中的下一个元素加到累积和时，这个新和会连接到向量的末尾。

```
function outvec = myveccumsum(vec)
% myveccumsum simulates cumsum for a vector
% Format: myveccumsum(vector)

outvec = [];
runsum = 0;
for i = 1:length(vec)
    runsum = runsum + vec(i);
    outvec = [outvec runsum];
end
end




调用该函数的示例如下：

```
>> myveccumsum([5 9 4])
ans =  5  14  18
```

循环的第一次，outvec 将是 [5]。然后，第二次运行 runsum 将是 14，outvec 将存储 [5 14]。最后，runsum 将是 18，outvec 将存储 [5 14 18]。

虽然之前的方法可行，但效率低下。情况是，每次扩展向量时，都必须找到一块足够大的新“内存块”来容纳新向量，并将所有值从内存中的原始位置复制到新位置。这可能需要很长时间才能执行。

更好的方法涉及引用输出向量中的每个索引，并将每个部分和放入输出向量的下一个元素中。随着 vec(i) 的每个值被添加到运行和中，这个新和将存储在 outvec(i) 中。

```
myveccumsumi.m
function outvec = myveccumsumi(vec)
% myveccumsumi imitates cumsum for a vector
% It preallocates the output vector
% Format: myveccumsumi(vector)

outvec = zeros(size(vec));
runsum = 0;
for i = 1:length(vec)
    runsum = runsum + vec(i);
    outvec(i) = runsum;
end
end
```

虽然将输出向量 outvec 初始化为全零并非严格必要，但它大大提高了函数的效率。将此向量初始化为与输入参数相同大小的全零，会为 outvec 预分配那么多内存。然后，循环中每个元素都会更改为其正确的值。

MATLAB 有许多其他可用于向量的函数。其中许多具有统计性质的函数将在第 13 章中介绍。

## 实践 4.2

编写一个模仿 cumprod 函数的函数。使用预分配输出向量的方法。

## 4.1.2 将 for 循环与 if 语句结合使用

在向量上的另一个常见应用示例是查找向量中的最小值和/或最大值。

### 编程概念

例如，查找向量中最小值的算法如下：

- 1. 工作最小值（迄今为止找到的最小值）最初是向量中的第一个元素。
- 2. 遍历向量的其余部分（从第二个元素到末尾）：
  - 如果任何元素小于工作最小值，则该元素即为迄今为止的新最小值。

以下函数实现了此算法，并返回向量中找到的最小值。

```
myminvec.m

function outmin = myminvec(vec)
% myminvec returns the minimum value in a vector
% Format: myminvec(vector)

outmin = vec(1);
for i = 2:length(vec)
    if vec(i) < outmin
        outmin = vec(i);
    end
end
end

>> vec = [3 8 99 -1];
>> myminvec(vec)
ans =
-1

>> vec = [3 8 9 11];
>> myminvec(vec)
ans =
 3
```

> **注意**
> 循环中使用的是 `if` 语句，而不是 `if-else` 语句。如果向量中下一个元素的值小于 `outmin`，则 `outmin` 的值会被更改；否则，无需执行任何操作。

### 高效方法

MATLAB 具有 `min` 和 `max` 函数，用于查找向量中的最小值和最大值。

```
>> vec = [5 9 4];
>> min(vec)
ans =
 4
```

## 实践 4.3

编写一个函数，查找并返回向量中的最大值。

## 4.1.3 在操作中不使用迭代变量的 for 循环

在迄今讨论的所有示例中，循环变量的值都以某种方式在 for 循环的操作中被使用：我们打印了 i 的值，或将其加到一个和中，或将其乘以一个运行乘积，或将其用作向量的索引。然而，并不总是需要实际使用循环变量的值。有时，变量仅用于迭代，或重复一个操作指定的次数。例如，

```
for i = 1:3
    fprintf('I will not chew gum.\n')
end
```

产生以下输出：

```
I will not chew gum
I will not chew gum
I will not chew gum
```

变量 i 是重复该操作三次所必需的，即使 i 的值在循环的操作中未被使用。

### 快速问题！

以下 for 循环的结果会是什么？
for i = 4:2:8
fprintf('I will not chew gum.\n')
end
答案：与上面完全相同的输出！循环变量遍历 4、然后 6、然后 8 的值，而不是 1、2、3，这并不重要。由于循环变量在操作中未被使用，这只是指定操作应重复三次的另一种方式。当然，使用 1:3 更合理！

## 4.1.4 for 循环中的输入

以下脚本重复提示用户输入一个数字，并回显打印该数字（即简单地将其打印出来）的过程。for 循环指定此过程发生的次数。这是另一个示例，其中循环变量在操作中未被使用，而是仅用于指定重复操作的次数。

```
forecho.m
% This script loops to repeat the action of
% prompting the user for a number and echo printing it

for iv = 1:3
    inputnum = input('Enter a number: ');
    fprintf('You entered %.1f\n',inputnum)
end
```

```
>> forecho
Enter a number: 33
You entered 33.0
Enter a number: 1.1
You entered 1.1
Enter a number: 55
You entered 55.0
```

在此示例中，循环变量 iv 遍历 1 到 3 的值，因此该操作重复三次。该操作包括提示用户输入一个数字，并以一位小数回显打印它。

## 实践 4.4

修改 forecho 脚本，以对用户输入的数字求和并打印结果。

与简单地回显打印数字相比，通常有必要将它们存储在向量中。实现此目的的一种方法是先预分配向量，然后将值放入每个元素中，就像我们在之前的示例中看到的那样。以下是一个执行此操作并返回结果向量的函数。该函数接收一个输入参数 n，并重复该过程 n 次。

```
forinputvec.m
function numvec = forinputvec(n)
% forinputvec returns a vector of length n
% It Prompts the user and puts n numbers into a vector
% Format: forinputvec(n)

numvec = zeros(1,n);
for iv = 1:n
    inputnum = input('Enter a number: ');
    numvec(iv) = inputnum;
end
end
```

接下来是调用此函数并将结果向量存储在名为 myvec 的变量中的示例。

```
>> myvec = forinputvec(3)
Enter a number: 44
Enter a number: 2.3
Enter a number: 11
myvec =
   44.0000    2.3000   11.0000
```

### 快速问题！

如果您只需要打印用户输入的数字的和或平均值，是否需要将它们存储在向量变量中？答案：不需要。您可以在循环中读取每个数字时，直接将其加到一个运行和中。

### 快速问题！

如果您想计算用户输入的数字中有多少个大于平均值，会怎样？答案：是的，那么您需要将它们存储在向量中，因为您需要再次遍历它们来计算有多少个大于平均值（或者，您也可以返回并要求用户再次输入它们！）。

## 4.2 嵌套 for 循环

循环的操作可以是任何有效的语句。当循环的操作是另一个循环时，这称为 *嵌套循环*。

嵌套 for 循环的一般形式如下：

```
for loopvarone = rangeone  <- outer loop
    % actionone includes the inner loop
    for loopvartwo = rangetwo  <- inner loop
        actiontwo
    end
end
```

第一个 for 循环称为 *外层循环*；第二个 for 循环称为 *内层循环*。外层循环的操作（部分）由整个内层循环组成（可能还有其他语句）。

作为示例，将在一个脚本中演示嵌套 for 循环，该脚本将打印一个星号（*）框。脚本中的变量将指定要打印的行数和列数。例如，如果 rows 的值为 3，columns 的值为 5，则输出将如下：

*****
*****
*****
*****

由于输出行由打印换行符控制，基本算法如下：

- 对于输出的每一行，
  - 打印所需数量的星号
  - 将光标移动到下一行（打印 `\n`）

```
printstars.m
% Prints a box of stars
% How many will be specified by 2 variables
% for the number of rows and columns

rows = 3;
columns = 5;
% loop over the rows
for i = 1:rows
    % for every row loop to print * s and then one \n
    for j = 1:columns
        fprintf('*')
    end
    fprintf ('\n')
end
```

运行脚本显示以下输出：

```
>> printstars
*****
*****
*****
```

变量 rows 指定要打印的行数，变量 columns 指定每行要打印的星号数量。有两个循环变量。i 是行的循环变量，j 是列的循环变量。由于行数已知且列数已知（由变量 rows 和 columns 给出），因此使用 for 循环。有一个循环用于遍历行，另一个循环用于打印所需数量的星号。

循环变量的值在循环内未被使用，而仅用于正确迭代指定的次数。第一个 for 循环指定该操作将重复“rows”次。该循环的操作是打印星号，然后打印换行符。具体来说，该操作是循环打印 columns 个星号（例如，五个星号）在一行上。然后，在打印完所有五个星号后打印换行符，以将光标移动到下一行。

在此示例中，外层循环遍历行，内层循环遍历列。外层循环必须遍历行，因为脚本正在打印一个


输出一定数量的行。对于每一行，都需要一个循环来打印所需数量的星号；这就是内层 **for** 循环。

执行此脚本时，首先将外层循环变量 `i` 初始化为 1。然后执行该操作。该操作包括内层循环，然后打印换行符。因此，当外层循环变量的值为 1 时，内层循环变量 `j` 遍历其所有值。由于 `columns` 的值为 5，内层循环将打印五次星号。然后打印换行符，接着将外层循环变量 `i` 递增到 2。然后再次执行外层循环的操作，这意味着内层循环将打印五颗星号，然后打印换行符。此过程持续进行，总的来说，外层循环的操作将执行 `rows` 次。

请注意，外层循环的操作包含两条语句（**for** 循环和一条 **fprintf** 语句）。然而，内层循环的操作只包含一条 **fprintf** 语句。

用于打印换行符的 **fprintf** 语句必须与打印星号字符的另一条 **fprintf** 语句分开。如果我们只是有

```
fprintf('*\n');
```

作为内层循环的操作，这将打印一个包含 15 颗星号的长列，而不是一个方框。

## 快速问题！

如何修改此脚本以打印星号三角形而不是方框，如下所示？

```
*
**
***
```

**答案：** 在这种情况下，每行要打印的星号数量与行号相同（例如，第 1 行打印一颗星号，第 2 行打印两颗星号，依此类推）。内层 **for** 循环不是循环到 columns，而是循环到行循环变量的值（因此我们不需要变量 `columns`）：

```
% Prints a triangle of stars
% How many will be specified by a variable
% for the number of rows
rows = 3;
for i=1:rows
    % inner loop just iterates to the value of i
    for j=1:i
        fprintf('*')
    end
    fprintf('\n')
end
```

>> printtristars
*
**

在之前的示例中，循环变量仅用于指定操作重复的次数。在下一个示例中，将打印循环变量的实际值。

```
printloopvars.m
% Displays the loop variables
for i = 1:3
    for j = 1:2
        fprintf('i=%d, j=%d\n',i,j)
    end
    fprintf('\n')
end
```

执行此脚本将在每次执行内层循环的操作时，在同一行上打印 i 和 j 的值。外层循环的操作包括内层循环和打印换行符，因此外层循环操作之间有分隔：

```
>> printloopvars
i=1, j=1
i=1, j=2

i=2, j=1
i=2, j=2

i=3, j=1
i=3, j=2
```

现在，我们不仅可以打印循环变量，还可以通过将循环变量的值相乘来生成乘法表。

以下函数 multtable 计算并返回一个乘法表矩阵。向函数传递两个参数，分别是该矩阵的行数和列数。

```
multtable.m
function outmat = multtable (rows, columns)
% multtable returns a matrix which is a
% multiplication table
% Format: multtable(nRows, nColumns)

% Preallocate the matrix
outmat = zeros (rows,columns);
for i = 1:rows
    for j = 1:columns
        outmat (i,j) = i * j;
    end
end
end
```

在调用此函数的以下示例中，生成的矩阵有三行五列：

```
>> multtable(3,5)
ans =
   1   2   3   4   5
   2   4   6   8  10
   3   6   9  12  15
```

请注意，这是一个返回矩阵的函数；它不打印任何内容。它将矩阵预分配为零，然后替换每个元素。由于行数和列数已知，因此使用 for 循环。外层循环遍历行，内层循环遍历列。嵌套循环的操作计算 i 和 j 的所有值的 i * j。

首先，当 i 的值为 1 时，j 遍历 1 到 5 的值，因此我们首先计算 1 * 1，然后是 1 * 2，然后是 1 * 3，然后是 1 * 4，最后是 1 * 5。这些是第一行的值（第一个元素 (1,1)，然后是 (1,2)，然后是 (1,3)，然后是 (1,4)，最后是 (1,5)）。然后，当 i 的值为 2 时，计算输出矩阵第二行中的元素，因为 j 又遍历 1 到 5 的值。最后，当 i 的值为 3 时，计算第三行中的值（3 * 1、3 * 2、3 * 3、3 * 4 和 3 * 5）。

此函数可用于一个脚本，该脚本提示用户输入行数和列数，调用此函数返回乘法表，并将生成的矩阵写入文件：

```
creatmulttab.m
% Prompt the user for rows and columns and
% create a multiplication table to store in
% a file "mymulttable.dat"
num_rows = input('Enter the number of rows: ');
num_cols = input('Enter the number of columns: ');
multmatrix = multtable(num_rows, num_cols);
save mymulttable.dat multmatrix -ascii
```

以下是运行此脚本的示例，然后从文件加载到矩阵中以验证文件是否已创建：

```
>> creatmulttab
Enter the number of rows: 6
Enter the number of columns: 4
>> load mymulttable.dat
>> mymulttable
mymulttable =
```

| 1 | 2 | 3 | 4 |
|---|---|---|---|
| 2 | 4 | 6 | 8 |
| 3 | 6 | 9 | 12 |
| 4 | 8 | 12 | 16 |
| 5 | 10 | 15 | 20 |
| 6 | 12 | 18 | 24 |

## 练习 4.5

对于以下每个（它们是分开的），确定将打印什么。然后，通过在 MATLAB 中尝试来检查您的答案。

```
mat = [2 4; 8 2 5];
( r c ) = size ( mat );
for i = 1:r
fprintf('The sum is %d\n', sum(mat(i,:)))
end
```

```
for i = 1:3
fprintf('%d ', i)
for j = 1:2
fprintf('%d ', j)
end
fprintf('\n')
end
```

## 4.2.1 嵌套循环和矩阵

当需要遍历矩阵的所有元素时，通常会使用嵌套循环。例如，我们将计算矩阵中元素的总和。

## 编程概念

矩阵作为输入参数传递给函数。然后函数使用 size 函数来确定矩阵的行数和列数。然后它通过使用嵌套循环遍历矩阵中的所有元素：一个循环遍历行，另一个循环遍历列，将每个元素添加到累积和中。请注意，循环变量 i 和 j 用作矩阵的索引：首先是行索引，然后是列索引。

mymatsum.m

```
function outsum = mymatsum(mat)
% mymatsum returns the overall sum of the elements
% in a matrix
% Format: mymatsum(matrix)
[row col] = size(mat);
outsum = 0;
% The outer loop is over the rows
for i = 1:row
    for j = 1:col
        outsum = outsum + mat(i,j);
    end
end
end
```

>> mat = [3:5; 2 5 7]
mat =
  3   4   5
  2   5   7

>> mymatsum(mat)
ans =
   26

## 高效方法

正如我们所见，MATLAB 有一个内置函数 sum。对于矩阵，像许多内置函数一样，sum 函数按列操作，这意味着它将返回每一列的和。

```
>> mat
mat =
  3   4   5
  2   5   7

>> sum(mat)
ans =
  5   9   12
```

因此，要获得总和，有必要对列求和进行求和！

```
>> sum(sum(mat))
ans =
   26
```

在当前示例中，外层循环遍历行，内层循环遍历列。但是，此顺序很容易切换，使外层循环遍历列，内层循环遍历行：

mymatsumb.m

```
function outsum = mymatsumb (mat)
% mymatsumb returns the overall sum of the elements
% in a matrix, with outer loop over columns
% Format: mymatsumb(matrix)
[row col] = size(mat);
outsum = 0;
% The outer loop is over the columns
for i = 1:col
    for j = 1:row
        outsum = outsum + mat(j,i);
    end
end
end
```

```
>> mat = [3:5; 2 5 7]
mat =
  3   4   5
  2   5   7

>> mymatsumb(mat)
ans =
  26
```

在此示例中，循环的顺序无关紧要，因为只需要将每个元素添加到总和中。

> 注意
> 引用矩阵中的元素时，无论循环顺序如何，始终先给出行索引，然后给出列索引。

## 快速问题！

我们如何对每个单独的列求和，而不仅仅是获得总和？

答案：编程方法将需要一个嵌套循环，其中外层循环遍历列。例如，我们将修改前一个函数以对每个列求和，并返回包含结果的行向量，如下一页所示。




## 快速问题！—续

```
matcolsum.m
function outsum = matcolsum(mat)
% matcolsum finds the sum of every column in a matrix
% Returns a vector of the column sums
% Format: matcolsum(matrix)
[row col] = size(mat);

% Preallocate the vector to the number of columns
outsum = zeros(1,col);

% Every column is being summed so the outer loop
% has to be over the columns
for i = 1:col
    % Initialize the running sum to 0 for every column
    runsum = 0;
    for j = 1:row
        runsum = runsum + mat(j,i);
    end
    outsum(i) = runsum;
end
```

请注意，输出参数将是一个行向量，其列数与输入参数矩阵相同。此外，由于该函数正在为每一列计算总和，runsum 变量必须为每一列初始化为 0，因此它在外层循环中初始化。

```
>> matcolsum(mat)
ans =
     5   9  12
```

当然，MATLAB 中内置的 sum 函数也能完成同样的事情，正如我们之前所见。

```
>> mat = [3:5; 2 5 7]
mat =
     3   4   5
     2   5   7
```

## 练习 4.6

修改函数 matcolsum。创建一个函数 matrowsum，用于计算并返回所有行总和的向量，而不是列总和。例如，调用它并传递 mat 变量将产生以下结果：

```
>> matrowsum(mat)
ans =
     12   14
```

请注意，由于内置的 sum 函数对每一列求和，使用 sum 查找每一行总和的一种方法是转置矩阵，如下所示：

```
>> sum(mat.')
ans =
12 14
```

对于矩阵，cumsum 函数返回一个矩阵，该矩阵由矩阵参数的第一行组成，然后是第一行和第二行中值的总和（适用于具有两行的矩阵）。

```
>> cumsum(mat)
ans =
3 4 5
5 9 12
```

函数 min 和 max 也按列操作；这些函数查找每一列中的最小值或最大值。

```
>> mat
mat =
3 4 5
2 5 7
```

```
>> max(mat)
ans =
3 5 7
```

## 4.2.2 结合嵌套 for 循环和 if 语句

嵌套循环内部的语句可以是任何有效语句，包括任何选择语句。例如，循环中可以将 if 或 if-else 语句作为操作或操作的一部分。

例如，假设有一个名为 datavals.dat 的文件，包含从实验中记录的结果。但是，有些记录有误。所有数字都应该是正数。下面的脚本从该文件读取数据到矩阵中。它打印每一行中仅正数的总和。我们将假设文件包含整数，但不会假设文件中有多少行，也不会假设每行有多少个数字。

```
sumonlypos.m
% Sums only positive numbers from file
% Reads from the file into a matrix and then
% calculates and prints the sum of only the
% positive numbers from each row
load datavals.dat
[ r c ] = size(datavals);
for i = 1:r
    sumrow = 0;
    for j = 1:c
        if datavals(i,j) >= 0
            sumrow = sumrow + datavals(i,j);
        end
    end
    fprintf('The sum for row %d is %d\n',i,sumrow)
end
```

例如，如果文件包含：

| 33 | -11 | 2 |
| 4 | 5 | 9 |
| 22 | 5 | -7 |
| 2 | 11 | 3 |

程序的输出将如下所示：

```
>> sumonlypos
The sum for row 1 is 35
The sum for row 2 is 18
The sum for row 3 is 27
The sum for row 4 is 16
```

加载文件并将数据存储在矩阵变量中。脚本查找矩阵的维度，然后使用嵌套循环遍历矩阵中的所有元素；外层循环遍历行，内层循环遍历列。对于每个元素，if-else 语句确定该元素是否为正数。它仅将正值添加到行总和中。由于对每一行求和，sumrow 变量在每一行都初始化为 0，即在外层循环中初始化。

## 快速问题！

在这个示例中，如果循环顺序颠倒，即外层循环遍历列而内层循环遍历行，会有影响吗？

答案：是的，因为我们想要每一行的总和，所以外层循环必须遍历行。

## 练习 4.7

编写一个函数 mymatmin，用于查找矩阵参数中每一列的最小值，并返回列最小值向量。调用该函数的示例如下。

```
>> mat = round(rand(3,4)*19+1)
mat =
   15   19   17    5
    6   14   13   13
    9    5    3   13

>> mymatmin(mat)
ans =
    6    5    3    5
```

> **快速问题！**
> 
> 练习 4.7 中的函数 mymatmin 对于向量参数也适用吗？
> 
> **答案：** 是的，应该适用，因为向量只是矩阵的一个子集。在这种情况下，循环操作之一只会执行一次（如果是行向量，则针对行；如果是列向量，则针对列）。

## 4.3 WHILE 循环

**while** 语句在 MATLAB 中用作条件循环；当预先**_不知道_**操作将重复多少次时，它用于重复执行操作。**while** 语句的一般形式为：

```
while condition
   action
end
```

操作（由任意数量的语句组成）会一直执行，只要条件为真。

其工作原理是先对条件求值。如果逻辑上为**真**，则执行操作。因此，起初，**while** 语句就像 **if** 语句一样。然而，此时会再次对条件求值。如果它仍然为**真**，则再次执行操作。然后，再次对条件求值。如果它仍然为**真**，则再次执行操作。然后，条件是……最终，这必须停止！最终，操作中的某些内容必须改变条件中的某些内容，使其变为**假**。条件必须最终变为**假**，以避免**无限循环**。（如果发生这种情况，Ctrl-C 将退出循环。）

作为条件循环的示例，我们将编写一个函数，用于查找大于输入参数 **high** 的第一个阶乘。以前，我们编写了一个函数来计算特定的阶乘。例如，要计算 5!，我们计算了乘积 1 * 2 * 3 * 4 * 5。在那种情况下使用了 **for** 循环，因为已知循环将重复五次。现在，我们不知道循环将重复多少次。

基本算法是拥有两个变量，一个遍历 1、2、3 等值，另一个存储每个步骤中迭代器的阶乘。我们从 1 和 1 的阶乘（即 1）开始。然后，我们检查阶乘。如果它不大于 *high*，则迭代器变量将递增到 2，并查找其阶乘（2）。如果这不大于 *high*，则迭代器将递增到 3，函数将查找其阶乘（6）。这将持续下去，直到找到大于 *high* 的第一个阶乘。

因此，递增变量并查找其阶乘的过程会重复，直到找到大于 **high** 的第一个值。这是使用 **while** 循环实现的：

```
factgthigh.m
function factgt = factgthigh(high)
% factgthigh returns the first factorial > input
% Format: factgthigh(inputInteger)

i=0;
fac=1;
while fac <= high
   i=i+1;
   fac = fac * i;
end
factgt = fac;
end
```

调用该函数并将输入参数 *high* 的值传递为 5000 的示例如下：

```
>> factgthigh(5000)
ans =
   5040
```

迭代器变量 *i* 初始化为 0，运行乘积变量 *fac*（将存储 *i* 的每个值的阶乘）初始化为 1。第一次执行 **while** 循环时，条件为真：1 小于或等于 5000。因此，执行循环的操作，即将 *i* 递增到 1，*fac* 变为 1（1 * 1）。

执行循环操作后，会再次对条件求值。由于它仍然为**真**，因此执行操作：*i* 递增到 2，*fac* 将获得值 2（1 * 2）。值 2 仍然 ≤5000，因此将再次执行操作：*i* 将递增到 3，*fac* 将获得值 6（2 * 3）。这将持续下去，直到找到大于 5000 的第一个 *fac* 值。一旦 *fac* 达到这个值，条件将变为**假**，**while** 循环将结束。此时，阶乘被赋给输出参数，从而返回该值。





i初始化为0而不是1的原因是，第一次执行循环操作时，i变为1，fac变为1，这样我们就有1和1!，即1。

## 4.3.1 while循环中的多个条件

在facthigh函数中，while循环的条件由一个表达式组成，用于测试变量fac是否小于或等于变量high。然而，在许多情况下，条件会比这更复杂，可能使用或运算符||或与运算符&&。例如，可能希望只要变量x在某个特定范围内就保持在while循环中：

```
while x >= 0 && x <= 100
```

另一个例子是，只要两个变量中至少有一个在指定范围内，就可能希望继续循环操作：

```
while x < 50 || y < 100
```

## 4.3.2 在while循环中从文件读取

以下示例说明了如何使用while循环从数据文件中读取。实验数据已记录在名为expd.dat的文件中。文件中有一些数字，后跟一个-99，然后是更多数字，全部在同一行上。然而，我们感兴趣的数据值仅是-99之前的那些。

脚本的算法如下：

- 1. 将文件中的数据读入向量。
- 2. 创建一个新向量变量newvec，仅包含直到但不包括-99的数据值。
- 3. 绘制新向量的值，使用黑色圆圈。

例如，如果文件包含以下内容：

```
3.1 11 5.2 8.9 -99 4.4 62
```

生成的图表将如图4.1所示。

为简单起见，我们将假设文件格式符合指定要求。使用load将创建一个名为expd的向量，其中包含文件中的值。此外，由于这是通用数据，我们将为简单起见省略图表标签。

![](img/bc8d48fdf2085fada03ec857f02d9145_154_0.png)

图4.1 文件中部分（但不是全部）数据的图表

## 编程概念

使用编程方法，我们将遍历向量直到找到–99，通过将expd中的每个元素存储在向量newvec中来创建新向量。

```
findvalwhile.m
% Reads data from a file, but only plots the numbers
% up to a flag of -99. Uses a while loop.

load expd.dat

i = 1;
while expd(i) ~= -99
    newvec(i) = expd(i);
    i = i + 1;
end

plot (newvec, 'ko')
title('Valid data')
```

## 高效方法

下一章将展示使用内置函数的更高效方法。

## 4.3.3 while循环中的输入

有时，while循环用于处理用户输入，只要用户以正确格式输入数据。以下脚本重复提示用户、读取正数并回显打印的过程，只要用户在提示时正确输入正数。一旦用户输入负数，程序将打印“OK”并结束。

```
whileposnum.m
% Prompts the user and echo prints the numbers entered
% until the user enters a negative number

inputnum=input('Enter a positive number: ');
while inputnum >= 0
    fprintf('You entered a %d.\n\n',inputnum)
    inputnum = input('Enter a positive number: ');
end
fprintf('OK!\n')
```

执行脚本时，输入/输出可能如下所示：

```
>> whileposnum
Enter a positive number: 6
You entered a 6.

Enter a positive number: -2
OK!
```

请注意，脚本中提示语重复出现：一次在循环之前，然后在操作结束时再次出现。这样做是为了每次评估条件时，都有一个新的inputnum值可供检查。如果用户第一次就输入负数，则不会回显打印任何值：

```
>> whileposnum
Enter a positive number: -33
OK!
```

> 注意 此示例说明了while循环的一个非常重要的特性：如果条件在第一次评估时为假，则操作可能根本不会执行。

如前所述，如果输入字符而不是数字，MATLAB将给出错误消息。

```
>> whileposnum
Enter a positive number: a
??? Error using ==> input
Undefined function or variable 'a'.

Enter a positive number: -4
OK!
```

但是，如果字符实际上是变量名，它将使用该变量的值作为输入。例如：

```
>> a=5;
>> whileposnum
Enter a positive number: a
You entered a 5.

Enter a positive number: -4
OK!
```

## 4.3.4 while循环中的计数

虽然当事先不知道操作将重复多少次时使用while循环，但了解操作实际上重复了多少次通常很有用。在这种情况下，有必要统计操作执行的次数。以下是前一个脚本的变体，用于统计用户成功输入的正数个数。

```
countposnum.m
% Prompts the user for positive numbers and echo prints as
% long as the user enters positive numbers
% Counts the positive numbers entered by the user
counter=0;
inputnum=input('Enter a positive number: ');
while inputnum >= 0
    fprintf('You entered a %d\n\n',inputnum)
    counter = counter + 1;
    inputnum = input('Enter a positive number: ');
end
fprintf('Thanks, you entered %d positive numbers.\n',counter)
```

脚本将变量counter初始化为0。然后，在while循环操作中，每次用户成功输入一个数字时，脚本都会递增counter变量。在脚本结束时，它打印输入的正数个数。

```
>> countposnum
Enter a positive number: 4
You entered a 4.

Enter a positive number: 8
You entered a 8.

Enter a positive number: 11
You entered a 11.

Enter a positive number: -4
Thanks, you entered 3 positive numbers.
```

## 练习4.8

编写一个名为aveposnum的脚本，重复提示用户输入正数的过程，直到用户输入负数，如刚才所示。但是，脚本不会回显打印它们，而是打印正数的平均值。如果没有输入正数，脚本将打印错误消息而不是平均值。执行此脚本的示例如下。

```
>> aveposnum
Enter a positive number: -5
No positive numbers to average.
```

```
>> aveposnum
Enter a positive number: 8
Enter a positive number: 3
Enter a positive number: 4
Enter a positive number: -6
The average was 5.00.
```

## 4.3.5 while循环中对用户输入进行错误检查

在大多数应用程序中，当提示用户输入内容时，存在有效值范围。如果用户输入了错误值，程序不应继续使用错误值，也不应仅打印错误消息，而应重复提示。程序应不断提示用户、读取值并检查它，直到用户输入正确范围内的值。这是条件循环的一个非常常见的应用：循环直到用户在程序中正确输入一个值。这称为错误检查。

例如，以下脚本提示用户输入正数，并循环打印错误消息并重复提示，直到用户最终输入正数。

```
% Loop until the user enters a positive number
inputnum=input( 'Enter a positive number: ' );
while inputnum < 0
    inputnum = input( 'Invalid! Enter a positive number: ' );
end
fprintf( 'Thanks, you entered a %f.\n', inputnum)
```

运行此脚本的示例如下：

```
>> readonenum
Enter a positive number: -5
Invalid! Enter a positive number: -2.2
Invalid! Enter a positive number: c
??? Error using ==> input
Undefined function or variable 'c'.

Invalid! Enter a positive number: 44
Thanks, you entered a 44.0
```

> **注意**
> MATLAB本身会捕获字符输入，当输入c时打印错误消息并重复提示。

## 快速问题！

我们如何修改前面的示例，使脚本要求用户输入n次正数，其中n是定义为3的整数

直到输入有效正数为止。通过将错误检查放在重复n次的for循环中，用户最终被迫输入三个正数，如下所示

答案：每次用户输入值时，脚本都会检查，并在while循环中不断告诉用户它是



## 快速问题！—续

```
readnums.m
% Loop until the user enters n positive numbers
n = 3;
fprintf('Please enter %d positive numbers\n', n)
for i = 1:n
    inputnum = input('Enter a positive number: ');
    while inputnum <= 0
        inputnum = input('Invalid! Enter a positive number: ');
    end
end
fprintf('Thanks, you entered a %.1f\n', inputnum)
end
```

>> readnums
请输入 3 个正数
输入一个正数：5.2
谢谢，您输入了 5.2

输入一个正数：6
谢谢，您输入了 6.0
输入一个正数：-7.7
无效！输入一个正数：5
谢谢，您输入了 5.0

## 整数的错误检查

由于 MATLAB 默认对所有值都使用 double 类型，因此要检查用户是否输入了整数，程序必须将输入值转换为整数类型（例如 int32），然后检查它是否等于原始输入。以下示例说明了这一概念。

如果变量 num 的值是实数，将其转换为 int32 类型会对其进行四舍五入，因此结果与原始值不同。

```
>> num = 3.3;
>> inum = int32(num)
inum =
    3
```

```
>> num == inum
ans =
     0
```

另一方面，如果变量 num 的值是整数，将其转换为整数类型不会改变其值。

```
>> num = 4;
>> inum = int32(num)
inum =
     4
```

```
>> num == inum
ans =
     1
```

以下脚本利用这一思想对整数数据进行错误检查；它会循环，直到用户正确输入一个整数。

```
readoneint.m
```

```
% Error-check until the user enters an integer
inputnum = input('Enter an integer: ');
num2 = int32(inputnum);
while num2 ~= inputnum
    inputnum = input('Invalid! Enter an integer: ');
    num2 = int32(inputnum);
end
fprintf('Thanks, you entered a %d\n', inputnum)
```

运行此脚本的示例如下：

```
>> readoneint
Enter an integer: 9.5
Invalid! Enter an integer: 3.6
Invalid! Enter an integer: -11
Thanks, you entered a -11
```

```
>> readoneint
Enter an integer: 5
Thanks, you entered a 5
```

将这些思想结合起来，以下脚本会循环，直到用户正确输入一个正整数。条件有两部分，因为该值必须为正且必须是整数。

```
readoneposint.m
```

```
% Error-checks until the user enters a positive integer
inputnum = input('Enter a positive integer: ');
num2 = int32(inputnum);
while num2 ~= inputnum || num2 < 0
    inputnum = input('Invalid! Enter a positive integer: ');
    num2 = int32(inputnum);
end
fprintf('Thanks, you entered a %d\n', inputnum)
```

```
>> readoneposint
Enter a positive integer: 5.5
Invalid! Enter a positive integer: -4
Invalid! Enter a positive integer: 11
Thanks, you entered a 11
```

## 练习 4.9

修改前面的脚本，以读取 n 个正整数，而不仅仅是一个

## 总结

### 常见陷阱

- 忘记将运行求和或计数变量初始化为 0
- 忘记将运行乘积变量初始化为 1
- 在需要循环的情况下，没有意识到如果某个操作需要对矩阵的每一行执行，则外层循环必须遍历行（如果某个操作需要对每一列执行，则外层循环必须遍历列）
- 没有意识到 while 循环的操作可能根本不会被执行
- 未能对程序的输入进行错误检查

### 编程风格指南

- 仅在必要时才使用循环进行重复：
  - for 语句作为计数循环
  - while 语句作为条件循环
  - 如果希望使用内置常量 i 和 j，请不要将 i 或 j 用作迭代器变量名
- 缩进循环的操作
- 如果循环变量仅用于指定循环操作要执行的次数，请使用冒号运算符 1:n，其中 n 是操作要执行的次数
- 尽可能预分配向量和矩阵（在事先知道大小时）
- 在循环中读取数据时，只有在需要再次访问单个数据值时才将其存储在数组中

| MATLAB 保留字 |
| :--- |
| while end |
| for |

| MATLAB 函数和命令 |
| :--- |
| factorial cumprod |
| sum min |
| prod max |
| cumsum |

## 练习

1. 编写一个 `for` 循环，打印从 1.5 到 3.1、步长为 0.2 的实数列。

2. 编写一个函数 `sumsteps2`，计算并返回从 1 到 n、步长为 2 的和，其中 n 是传递给函数的参数。例如，如果传递 11，它将返回 1 + 3 + 5 + 7 + 9 + 11。请使用 `for` 循环完成。调用函数的形式如下：

```
>>> sumsteps2(11)
ans =
36
```

3. 编写一个函数 `proby2`，接收一个正整数 n 的值，并计算并返回从 1 到 n（如果 n 是偶数，则从 1 到 n - 1）的奇数整数的乘积。

4. 提示用户输入一个整数 n，并打印“I love this stuff!” n 次。

5. 在命令行窗口中，编写一个 `for` 循环，遍历从 32 到 255 的整数。对于每个整数，显示字符编码中的对应字符。

6. 在命令行窗口中，编写一个 `for` 循环，以句子格式打印向量变量的元素。例如，如果向量如下：

```
>> vec = [5.5 11 3.45];
```

则结果应为：

```
Element 1 is 5.50.
Element 2 is 11.00.
Element 3 is 3.45.
```

无论向量中有多少个元素，`for` 循环都应正常工作。

7. 编写一个脚本，将：
- 生成一个 2 到 5 之间的随机整数
- 循环那么多次
- 提示用户输入一个数字
- 打印迄今输入的数字之和，保留一位小数

信号处理应用有很多。电压、电流和声音都是在生物医学工程、声学和电信等多个学科中研究的信号示例。从连续信号中采样离散数据点是一个重要概念

8. 一名声音工程师从麦克风录制了一个声音信号。该声音信号被“采样”，即记录了离散间隔的值（而不是连续声音信号）。每个数据样本的单位是伏特。然而，麦克风并非始终开启，因此低于某个阈值的数据样本被视为麦克风未开启时采样的数据值，因此不是有效数据样本。声音工程师想知道声音信号的平均电压。

编写一个脚本，提示用户输入阈值和数据样本的数量，然后输入各个数据样本。程序将打印平均值和 *有效* 数据样本的计数，或者如果没有有效数据样本，则打印错误消息。命令行窗口中输入和输出的示例如下所示。

```
Please enter the threshold below which samples will be considered to be invalid: 3.0
Please enter the number of data samples to enter: 7
Please enter a data sample: 0.4
Please enter a data sample: 5.5
Please enter a data sample: 5.0
Please enter a data sample: 2.1
Please enter a data sample: 6.2
Please enter a data sample: 0.3
Please enter a data sample: 5.4
```

### 注意
在没有有效数据样本的情况下，程序将打印错误消息，而不是右侧显示的最后一行。

4 个有效数据样本的平均值为 5.53 伏特。

9. 编写一个脚本，将数据从文件加载到矩阵中。先创建数据文件，并确保文件中每行的值数量相同，以便可以将其加载到矩阵中。使用 **for** 循环，它将创建与矩阵行数相同数量的 Figure 窗口，并在单独的 Figure 窗口中绘制每一行的数字。

10. 一台机器切割 N 根管子。每次切割后，每根管子都会被称重并测量长度；这两个值随后存储在名为 *pipedat* 的文件中（文件的每行先存储重量，然后存储长度）。不考虑单位，重量应在 2.1 到 2.3 之间（包含），长度应在 10.3 到 10.4 之间（包含）。以下只是将用于处理这些数据的长脚本的开头。目前，脚本只会计算有多少个废品。废品是指重量和/或长度无效的任何管子。举个简单的例子——如果 N 是 3（即文件中有三行），文件存储

```
2.14 10.30
2.32 10.36
2.20 10.35
```

则只有一个废品，即第二个，因为它太重了。脚本将打印：

```
There were 1 rejects.
```

11. 改进前一个问题的输出。如果只有一个废品，应打印 "There was 1 reject."，否则，对于 n 个废品，应打印 "There were n rejects."。





- 12. 什么情况下 **for** 循环中包含 `for i = 1:4` 与 `for i = [3 5 2 6]` 会有区别，什么情况下不会有区别？

- 13. 创建一个包含五个随机整数的向量，每个整数在 -10 到 10 范围内。使用循环（如有需要可使用 **if** 语句）执行以下每项操作：
  - 从每个元素中减去 3
  - 统计有多少个是正数
  - 获取每个元素的绝对值
  - 找出最大值

- 14. 编写一个函数，接收矩阵作为输入参数，计算并返回矩阵中所有数字的总平均值。使用循环，而非内置函数，来计算平均值。

- 15. 我们已经看到，默认情况下，在矩阵上使用 `sum` 和 `prod` 等内置函数时，MATLAB 会对每一列执行该函数。调用这些函数时也可以指定维度。MATLAB 将列称为维度 1，将行称为维度 2，如下所示：
```
>> sum(mat, 1)
>> sum(mat, 2)
```
创建一个矩阵，并使用 `prod` 找出每一行和每一列的乘积。

- 16. 创建一个 3 x 5 矩阵。使用循环（如有需要可使用 **if** 语句）执行以下每项操作：
  - 找出每一列的最大值
  - 找出每一行的最大值
  - 找出整个矩阵的最大值

- 17. 对于矩阵，什么情况下：
  - 外层循环遍历行？
  - 外层循环遍历列？
  - 哪个是外层循环都无所谓？

- 18. 假设你有一个整数矩阵 `mat`。补全 `fprintf` 语句的其余部分，以便按以下格式打印矩阵中每一行的乘积：
```
The product of row 1 is 162
The product of row 2 is 320
etc.
```
```
[row col] = size(mat);
for i = 1:row
    fprintf('The product of row %d is %d\n', ...
end
```

- 19. 编写一个名为 `beautyofmath` 的脚本，生成以下输出。脚本应从 1 迭代到 9 以生成左侧的表达式，执行指定运算以得到右侧显示的结果，并严格按照下一页所示的格式打印。
```
>> beautyofmath
1 x 8 + 1 = 9
12 x 8 + 2 = 98
123 x 8 + 3 = 987
1234 x 8 + 4 = 9876
12345 x 8 + 5 = 98765
123456 x 8 + 6 = 987654
1234567 x 8 + 7 = 9876543
12345678 x 8 + 8 = 98765432
123456789 x 8 + 9 = 987654321
```

- 20. 编写一个脚本，打印以下乘法表：

| 1 | | | | |
|---|---|---|---|---|
| 2 | 4 | | | |
| 3 | 6 | 9 | | |
| 4 | 8 | 12 | 16 | |
| 5 | 10 | 15 | 20 | 25 |

- 21. 风寒指数（WCF）衡量在给定气温 T（华氏度）和风速 V（英里/小时）下感觉有多冷。WCF 的一个公式为
WCF = 35.7 + 0.6 T - 35.7(V^0.16) + 0.43 T(V^0.16)
编写一个函数，接收温度和风速作为输入参数，并返回 WCF。使用循环，打印一个表格，显示气温从 -20 到 55（步长为 5）和风速从 0 到 55（步长为 5）的风寒指数。

- 22. 不要打印上一题中的风寒指数，而是创建一个风寒指数矩阵并将其写入文件。

- 23. 数学常数 e 的倒数可以近似如下：
1/e ≈ (1 - 1/n)^n
编写一个脚本，循环遍历 n 的值，直到近似值与实际值的差小于 0.0001。然后脚本应打印 e^3 的内置值和近似值（保留四位小数），并打印达到此精度所需的 n 值。

- 24. 给定以下循环：
while x < 10
    action
end
变量 x 取什么值时，循环体会被完全跳过？如果变量 x 在循环前初始化为 5，那么循环体必须包含什么才能避免无限循环？

- 25. 编写一个脚本，提示用户输入圆锥的半径和高度，对半径和高度的输入进行错误检查，然后计算并打印圆锥的体积（体积 = πr²h）。

- 26. 编写一个脚本（例如名为 findmine），提示用户输入最小整数和最大整数，然后再输入一个在最小值到最大值范围内的用户选择整数。随后脚本将在最小值到最大值范围内生成随机整数，直到生成与用户选择匹配的数。脚本将打印生成了多少个随机整数才找到与用户选择匹配的数。例如，运行此脚本可能会产生以下输出：
```
>>> findmine
Please enter your minimum value: -2
Please enter your maximum value: 3
Now enter your choice in this range: 0
It took 3 tries to generate your number
```

- 27. 编写一个脚本，提示用户输入 N 个整数，然后将正数（≥0）写入名为 pos.dat 的 ASCII 文件，将负数写入名为 neg.dat 的 ASCII 文件。进行错误检查以确保用户输入 N 个整数。

- 28. 在热力学中，卡诺效率是两个不同温度热源之间运行的热机可能达到的最大效率。卡诺效率公式为
\(\eta = 1 - \frac{T_C}{T_H}\)
其中 \(T_C\) 和 \(T_H\) 分别是冷源和热源的绝对温度。编写一个脚本，提示用户输入两个热源的温度（开尔文），并打印相应的卡诺效率，保留三位小数。脚本应对用户输入进行错误检查，因为绝对温度不能小于或等于零。如果 \(T_H\) 小于 \(T_C\)，脚本还应交换温度值。

- 29. 编写一个脚本，持续提示用户输入正数，并将其存储在向量变量中，直到用户输入负数为止。

- 30. 编写一个名为 echoletters 的脚本，提示用户输入字母表中的字母并回显打印，直到用户输入一个不是字母表字母的字符。此时，脚本将打印该非字母字符，以及输入的字母数量。以下是运行此脚本的示例：
```
>>> echoletters
Enter a letter: T
Thanks, you entered a T
Enter a letter: a
Thanks, you entered a a
Enter a letter: 8
8 is not a letter
You entered 2 letters
```

```
>>> echoletters
Enter a letter: !
! is not a letter
You entered 0 letters
```

> **注意**
> 格式必须与代码中所示完全一致。

- 31. 编写一个脚本，使用 **menu** 函数向用户呈现 "fix"、"floor" 和 "ceil" 函数的选择。通过循环显示菜单进行错误检查，直到用户点击其中一个按钮（如果用户点击菜单框上的 "X" 而不是按钮，可能会发生错误）。然后，生成一个随机数，并打印用户所选函数对该数字的结果（例如，**fix**(5)）。

- 32. 编写一个名为 **pretemps** 的脚本，提示用户输入 -16 到 20 范围内的最大摄氏度值，并进行错误检查以确保其在该范围内。然后，打印一个表格，显示华氏度和摄氏度，直到达到此最大值。第一个超过最大值的值不应打印。表格应从 0 华氏度开始，以 5 华氏度递增，直到达到最大值（摄氏度）。两个温度都应以字段宽度 6 和一位小数打印。公式为 C = 5/9 (F - 32)。例如，脚本的执行可能如下所示（格式应与此完全一致）：
```
>> pretemps
When prompted, enter a temp in degrees C in range -16 to 20.
Enter a maximum Temp: 30
Error! Enter a maximum temp: 9

F       C
0.0   -17.8
5.0   -15.0
.
.
.
40.0    4.4
45.0    7.2
```

- 33. 创建一个包含 1 到 10 整数的 x 向量，并将 y 向量设置为等于 x。绘制这条直线。现在，通过创建一个新的 y2 向量来给数据点添加噪声，该向量存储 y 加减 0.25 的值。绘制直线以及这些带噪声的点。

- 34. 暴风雪是一场大规模的暴风雪。定义各不相同，但就我们的目的而言，我们假设暴风雪的特征是风速达到 30 英里/小时或更高，且吹雪导致能见度降至 0.5 英里或以下，持续至少四小时。某天的一场风暴数据已存储在文件 **stormtrack.dat** 中。文件中有 24 行，每行对应一天中的一个小时。文件中的每一行都包含某位置的风速和能见度。创建一个示例数据文件。从文件中读取这些数据，并确定当天是否满足暴风雪条件。





# 向量化代码

### 关键术语
- 向量化数组操作 逻辑索引
- 标量操作 逻辑向量

### 内容
- 5.1 向量和矩阵的循环...155
- 5.2 向量和矩阵的操作...156
- 5.3 作为函数参数的向量和矩阵...159
- 5.4 逻辑向量...160
- 5.5 向量化代码...166
- 5.6 计时...171

虽然循环在大多数编程应用中非常有用，并且在许多语言中是必需的，但在 MATLAB® 软件中，它们通常不是必需的，尤其是在处理向量或矩阵时。本章将介绍*向量化*的概念，这是 MATLAB 中用于重写使用传统编程语言中的循环等结构编写的代码，而改为利用 MATLAB 数组操作的术语。向量化代码对程序员来说编写更快更容易，在许多情况下，MATLAB 执行也更快。

## 5.1 向量和矩阵的循环

在大多数编程语言中，对向量执行操作时，会使用 *for* 循环遍历整个向量，并将循环变量作为向量的索引。通常，在 MATLAB 中，假设存在向量变量 *vec*，索引范围从 1 到向量的长度：

```matlab
for i = 1:length(vec)
    % do something with vec(i)
end
```

例如，假设我们想将向量 *v* 的每个元素乘以 3，并将结果存回 *v*，其中 *v* 初始化如下：

```matlab
>> v = [3 7 2 1];
```

### 编程概念

为实现此目的，我们可以遍历向量中的所有元素，并将每个元素乘以 3。在以下示例中，循环中的输出被抑制，然后显示结果向量：

```matlab
>> for i = 1:length(v)
    v(i) = v(i) * 3;
end
>> v
v =
 9  21  6  3
```

同样，对于矩阵操作，需要嵌套循环，行和列上的循环变量用作矩阵的下标。通常，假设存在矩阵变量 mat，我们使用 size 分别返回行数和列数，并在 for 循环中使用这些变量：

```matlab
[r c] = size(mat);
for row = 1:r
    for col = 1:c
        % do something with mat(row, col)
    end
end
```

通常，在 MATLAB 中这并非必需！！

## 5.2 向量和矩阵的操作

可以对整个向量或矩阵执行数值操作。例如，假设我们想将向量 v 的每个元素乘以 3，如上一节所示。

### 高效方法

在 MATLAB 中，我们可以简单地将 v 乘以 3，并在赋值语句中将结果存回 v：

```matlab
>> v = v*3
v =
 9  21  6  3
```

另一个示例，我们可以将每个元素除以 2：

```matlab
>> v = [3 7 2 1];
>> v/2
ans =
 1.5000   3.5000   1.0000   0.5000
```

对于矩阵，也可以对每个元素执行数值操作。例如，在大多数语言中，将矩阵中的每个元素乘以 2 需要嵌套循环，但在 MATLAB 中这是自动的。

```matlab
>> mat = [4:6; 3:-1:1]
mat =
 4   5   6
 3   2   1
```

```matlab
>> mat * 2
ans =
  8   10   12
  6    4    2
```

这些是标量操作；我们将向量或矩阵中的每个元素乘以一个标量，或将向量或矩阵中的每个元素除以一个标量。

数组操作是对向量或矩阵逐项或逐元素执行的操作。这意味着两个数组（向量或矩阵）一开始必须大小相同。以下示例演示了数组加法和减法运算符。

```matlab
>> v1 = 2:5
v1 =
  2   3   4   5
```

```matlab
>> v2 = [33 11 5 1]
v2 =
  33   11    5    1
```

```matlab
>> v1 + v2
ans =
  35   14    9    6
```

```matlab
>> mata = [5:8; 9:-2:3]
mata =
  5   6   7   8
  9   7   5   3
```

```matlab
>> matb = reshape(1:8,2,4)
matb =
  1   3   5   7
  2   4   6   8
```

```matlab
>> mata - matb
ans =
  4   3   2   1
  7   3  -1  -5
```

然而，对于基于乘法的任何操作（即乘法、除法和幂运算），数组操作的运算符前必须加上点。例如，在处理向量和矩阵时，必须使用幂运算符 .^，而不仅仅是 ^ 运算符。例如，对向量求平方意味着将每个元素乘以其自身，因此必须使用 .^ 运算符。

```matlab
>> v = [3 7 2 1];
>> v ^ 2
??? Error using ==> mpower
Inputs must be a scalar and a square matrix.
To compute elementwise POWER, use POWER (.^) instead.
>> v .^ 2
ans =
  9  49   4   1
```

同样，数组乘法必须使用 .* 运算符，数组除法必须使用 ./ 或 .\ 运算符。以下示例演示了数组乘法和数组除法。

```matlab
>> v1 = 2:5
v1 =
  2   3   4   5
>> v2 = [33 11 5 1]
v2 =
  33  11   5   1
>> v1 .* v2
ans =
  66  33  20   5
```

```matlab
>> mata = [5:8; 9:-2:3]
mata =
  5   6   7   8
  9   7   5   3
```

```matlab
>> matb = reshape(1:8, 2, 4)
matb =
  1   3   5   7
  2   4   6   8
```

```matlab
>> mata ./ matb
ans =
  5.0000   2.0000   1.4000   1.1429
  4.5000   1.7500   0.8333   0.3750
```

运算符 ^、.*、./ 和 .\ 被称为数组运算符，用于对大小相同的向量或矩阵逐项相乘或相除。

**注意**
矩阵乘法是一种非常不同的操作，将在第 12 章中介绍。

### 练习 5.1

- 1. 创建一个向量变量，并向其中每个元素加 2。
- 2. 创建一个矩阵变量，并将每个元素除以 3。
- 3. 创建一个矩阵变量，并对每个元素求平方。

## 5.3 作为函数参数的向量和矩阵

使用大多数编程语言时，如果希望对向量或矩阵中的每个元素求函数值，则需要循环来完成此操作。然而，如我们已经看到的，在 MATLAB 中，可以将整个向量或矩阵作为参数传递给函数；函数将对每个元素求值。这意味着结果将与输入参数大小相同。

例如，让我们求向量 `vec` 中每个元素的弧度正弦值。`sin` 函数将自动返回每个单独元素的正弦值，结果将是一个与输入向量长度相同的向量。

```matlab
>> vec = -2:1
vec =
 -2  -1   0   1
```

```matlab
>> sinevec = sin(vec)
sinevec =
 -0.9093  -0.8415   0   0.8415
```

对于矩阵，结果矩阵将与输入参数矩阵大小相同。例如，`sign` 函数将查找矩阵中每个元素的符号：

```matlab
>> mat = [0 4 -3; -1 0 2]
mat =
 0   4  -3
-1   0   2
```

```matlab
>> sign(mat)
ans =
 0   1  -1
-1   0   1
```

向量或矩阵也可以传递给用户定义的函数，只要函数中使用的运算符正确即可。例如，我们之前定义了一个计算圆面积的函数：

```matlab
>> type calcarea

function area = calcarea(rad)
% calcarea calculates the area of a circle
% Format of call: calcarea(radius)
% Returns the area

area = pi * rad * rad;
end
```

之前的函数是假设参数是标量编写的，因此用向量调用它会产生错误消息：

```matlab
>> calcarea(1:3)
??? Error using ==> mtimes
Inner matrix dimensions must agree.
Error in ==> calcarea at 6
area = pi * rad * rad;
```

这是因为函数中使用了 * 进行乘法，但乘以向量时必须逐项相乘。更改函数中的此内容将允许向此函数传递标量或向量：

```matlab
calcareai.m
function area = calcareai(rad)
% calcarea returns the area of a circle
% The input argument can be a vector of radii
% Format: calcareai(rad (Vector))
area = pi * rad .* rad;
end
```

```matlab
>> calcareai(1:3)
ans =
3.1416 12.5664 28.2743
>> calcareai(4)
ans =
50.2655
```

请注意，* 运算符仅在将半径向量乘以其自身时才需要。乘以 pi 是标量乘法，因此不需要 .* 运算符。我们也可以使用

```matlab
area = pi * rad .^ 2;
```

## 5.4 逻辑向量

关系运算符也可用于向量和矩阵。例如，假设存在向量 vec，我们想将向量中的每个元素与 5 进行比较，以确定它是否大于 5。结果将是一个向量（与原向量长度相同），包含逻辑真或假值。

```matlab
>> vec = [5 9 3 4 6 11];
```

![](img/bc8d48fdf2085fada03ec857f02d9145_173_0.png)





## 高效方法

在 MATLAB 中，只需使用关系运算符 > 即可自动完成此操作。

```
>> isg = vec > 5
isg =
0 1 0 0 1 1
```

请注意，使用关系运算符会创建一个由逻辑 true 或 false 值组成的向量。虽然当前示例是一个由 1 和 0 组成的向量，并且可以对向量 isg 进行数值运算，但其类型是 logical 而非 double。

```
>> doubres = isg + 5
ans =
5 6 5 5 6 6
```

| 名称 | 大小 | 字节 | 类 |
| :--- | :--- | :--- | :--- |
| doubres | 1x6 | 48 | double 数组 |
| isg | 1x6 | 6 | logical 数组 |
| vec | 1x6 | 48 | double 数组 |

要确定向量 vec 中有多少个元素大于 5，可以对结果向量 isg 使用 sum 函数：

```
>> sum(isg)
ans =
3
```

我们所做的是创建一个 *逻辑向量* isg。这个逻辑向量可用于对原始向量进行索引。例如，如果只需要向量中大于 5 的元素：

```
>> vec(isg)
ans =
9 6 11
```

这称为 *逻辑索引*。仅返回向量 vec 中对应的逻辑向量 isg 元素为逻辑 *true* 的元素。

要预分配一个全为逻辑 1 或 0 的向量或矩阵，可以使用函数 ones 和 zeros，然后将其转换为 logical 类型：

```
>> logical(zeros(2))
ans =
 0  0
 0  0
```

```
>> logical(ones(1,5))
ans =
 1  1  1  1  1
```

但是，MATLAB 还具有函数 true 和 false，它们可以完成此操作，并且比使用 logical 与 zeros 或 ones 更快、内存管理更高效：

```
>> false(2)
ans =
 0  0
 0  0
```

```
>> true(1,5)
ans =
 1  1  1  1  1
```

如何编写一个函数，该函数接收一个向量和一个整数，并返回一个逻辑向量，仅对向量中大于该整数的元素存储逻辑 true？

## 编程概念

该函数接收两个输入参数：向量和一个用于比较的整数 n（因此比使用 5 更通用一些）。它遍历输入向量中的每个元素，并根据 vec(i) > n 是 true 还是 false，在结果向量中存储 1 或 0。

```
testvecgtn.m
function outvec = testvecgtn(vec,n)
% testvecgtn tests whether elements in vector
% are greater than n or not
% Format: testvecgtn(vector, n)

% Preallocate the vector to logical false
outvec = false(size(vec));
for i = 1:length(vec)
    % Each element in the output vector stores 1 or 0
    if vec(i) > n
        outvec(i) = 1;
    else
        outvec(i) = 0;
    end
end
end
```

## 高效方法

```
testvecgtni.m
function outvec = testvecgtni(vec,n)
% testvecgtni tests whether elements in vector
% are greater than n or not with no loop
% Format: testvecgtni(vector, n)
outvec = vec > n;
```

### 5.4.1 逻辑内置函数

MATLAB 中有一些内置函数，可与逻辑向量或矩阵配合使用；其中两个是函数 any 和 all。函数 any 如果向量中有任何元素非零，则返回逻辑 true，否则返回 false。函数 all 仅当所有元素都非零时才返回逻辑 true。以下是一些示例。对于变量 vec1，所有元素都非零，因此 any 和 all 都返回 true。（回顾一下，任何非零值都可用于表示 true 的概念，而不仅仅是逻辑 1。）

```
>> vec1 = [1 3 1 2];
>> any(vec1)
ans =
  1
```

```
>> all(vec1)
ans =
  1
```

对于 vec2，有些但不是所有元素都非零；因此，any 返回 true，但 all 返回 false。

```
>> vec2 = [1 1 0 1]
vec2 =
  1   1   0   1
```

```
>> any(vec2)
ans =
1
```

```
>> all(vec2)
ans =
0
```

函数 find 返回满足给定条件的向量的索引。例如，要查找向量中所有大于 5 的元素：

```
>> vec = [5 3 6 7 2]
vec =
5 3 6 7 2
```

```
>> find(vec > 5)
ans =
3 4
```

作为使用此函数的示例，在前一章中，我们使用 while 循环解决了以下问题，但现在可以使用 find 更高效地解决它。某实验的数据已记录在名为 expdat.dat 的文件中。该文件包含一些数字，后跟一个 -99，然后是更多数字，全部在同一行上。然而，我们感兴趣的数据值仅是 -99 之前的那些值。脚本的算法如下：

- 将数据从文件读入向量。
- 创建一个新向量变量 newvec，仅包含直到但不包括 -99 的数据值。
- 使用黑色圆圈绘制新向量的值。

## 高效方法

使用 find 函数，我们可以定位存储 -99 的元素的索引。然后，新向量包含原始向量从第一个元素到存储 -99 的元素索引之前的索引的所有元素。

```
findval.m
% Reads data from a file, but only plots the numbers
% up to a flag of -99. Uses find and the colon operator
load expdat.dat
where = find(expdat == -99);
newvec = expdat(1:where-1);
plot(newvec, 'ko')
```

对于矩阵，find 函数在返回满足指定条件的索引时会使用线性索引。例如：

```
>> mata
mata =
  5   6   7   8
  9   7   5   3
```

```
>> find(mata == 5)
ans =
  1
  6
```

对于向量和矩阵，如果没有元素匹配条件，将返回一个空向量。

函数 isequal 在比较向量时很有用。在 MATLAB 中，对数组使用相等运算符会对每个元素返回 1 或 0；然后可以对结果数组使用 all 函数来确定所有元素是否相等。内置函数 isequal 也能完成此操作：

```
>> vec1 = [1 3 -4 2 99];
>> vec2 = [1 2 -4 3 99];
>> vec1 == vec2
ans =
  1   0   1   0   1
```

```
>> all(vec1 == vec2)
ans =
  0
```

```
>> isequal(vec1,vec2)
ans =
  0
```

MATLAB 还具有 or 和 and 运算符，它们对矩阵逐元素工作：

| 运算符 | 含义 |
| :--- | :--- |
| `\|` | 矩阵的逐元素 or |
| `&` | 矩阵的逐元素 and |

这些运算符将比较任意两个向量或矩阵，只要它们大小相同，就逐元素比较并返回一个相同大小的逻辑 1 和 0 组成的向量或矩阵。运算符 \|\| 和 && 仅用于标量，而不用于矩阵。例如：

```
>> v1 = [3 0 5 1];
>> v2 = [0 0 2 0];
```

```
>> v1 & v2
ans =
     0     0     1     0

>> v1 | v2
ans =
     1     0     1     1

>> v1 && v2
??? Operands to the || and && operators must be convertible to logical scalar values.
```

与数值运算符一样，了解运算符优先级规则很重要。表 5.1 显示了迄今为止介绍的运算符的规则，按优先级顺序排列。

| 运算符 | 优先级 |
|:---|:---|
| `()` 括号 | 最高 |
| 转置和幂 `'`, `.^`, `^` | |
| 一元：求负 `-`, 非 `~` | |
| 乘法、除法、`/`, `\`, `.*`, `./`, `.\` | |
| 加法、减法 `+`, `-` | |
| 冒号运算符 `:` | |
| 关系运算符 `<`, `<=`, `>`, `>=`, `==`, `~=` | |
| 逐元素 and `&` | |
| 逐元素 or `\|` | |
| and `&&` | |
| `\|\|` | |
| 赋值 `=` | 最低 |

## 5.5 向量化代码

向量化代码的术语基本上是指重写低效编写的代码（可能是用另一种语言编写的），以利用 MATLAB 的内置函数和操作。在许多情况下，这意味着使用这些内置函数和运算符，而不是编写循环和选择语句。

例如，函数 signum 如下：

```
signum.m

function outmat = signum(mat)
% signum imitates the sign function
% Format: signum(matrix)
```

```
[r c] = size(mat);
for i = 1:r
    for j = 1:c
        if mat(i, j) > 0
            outmat(i, j) = 1;
        elseif mat(i, j) == 0
            outmat(i, j) = 0;
        else
            outmat(i, j) = -1;
        end
    end
end
end
```

要测试此函数，我们将创建一个矩阵并将其传递给该函数。以下是使用此函数的示例：

```
>> mat = [0 4 -3; -1 0 2]
mat =
     0     4    -3
    -1     0     2

>> signum(mat)
ans =
     0     1    -1
    -1     0     1
```

仔细检查会发现，该函数完成的任务与内置 sign 函数相同！因此，在 MATLAB 中不需要像 signum 这样的函数。

## 快速问题！

确定以下函数完成什么任务：

```
xxx.m
function logresult = xxx(vec)
% QQ for you - what does this do?

logresult = logical(0);
i = 1;
while i <= length(vec) && logresult == 0
    if vec(i) ~= 0
        logresult = logical(1);
    end
    i = i + 1;
end
end
```

答案：该函数产生的输出与 any 函数相同。





## 快速问题！

确定以下函数的功能：

```matlab
function logresult = yyy(vec)
% Q3 for you - what does this do?
count = 0;
for i = 1:length(vec)
    if vec(i) ~= 0
        count = count + 1;
    end
end
if count == length(vec)
    logresult = logical(1);
else
    logresult = logical(0);
end
end
```

```matlab
>> yyy([1 1 1])
ans =
1
>> vec1 = 1:5;
>> yyy(vec1)
ans =
1
>> vec2 = [1 0 1 1] ;
>> yyy(vec2)
ans =
0
```

答案：该函数产生的输出与 all 函数相同。

要在 MATLAB 中向量化代码，需要牢记以下几个重要特性：

- 标量和数组运算
- 逻辑向量
- 内置函数
- 向量预分配

MATLAB 中有许多函数可以用来替代使用循环和选择语句的代码。这些函数之前已经演示过，但值得重复一遍以强调它们的实用性：

- **sum 和 prod**：查找向量中每个元素或矩阵中每一列的和或积。
- **cumsum 和 cumprod**：返回累积（运行）和或积的向量或矩阵。
- **min 和 max**：查找向量中的最小值，或矩阵中每一列的最小值。
- **any、all、find**：处理逻辑表达式。
- 诸如 isletter 和 isequal 之类的 **"is" 函数**：返回逻辑值。

## 练习 5.2

将以下内容向量化：

```matlab
i = 0;
for inc = 0: 0.5: 3
    i = i + 1;
    myvec(i) = sqrt(inc);
end
---------------------------------------
[r c] = size(mat);
newmat = zeros(r,c);
for i = 1:r
    for j = 1:c
        newmat(i,j) = sign(mat(i,j));
    end
end
```

## 快速问题！

如果向量 vec 错误地存储了负值，如何消除这些负值？答案：一种方法是确定它们的位置并删除这些元素：

```matlab
>> vec = [11 -5 33 2 8 -4 25];
>> neg = find(vec < 0)
neg =
  2   6
```

```matlab
>> vec(neg) = []
vec =
  11  33   2   8  25
```

或者，我们可以直接使用逻辑向量，而不是使用 find：

```matlab
>> vec = [11 -5 33 2 8 -4 25];
>> vec(vec < 0) = []
vec =
  11  33   2   8  25
```

## 练习 5.3

修改前一个快速问题中看到的结果。不要删除“坏”元素，而只保留“好”元素。（提示：用两种方法，使用 find 和使用逻辑向量及表达式 vec > 0）

在向量化代码时，还有几个其他有用的函数，包括 diff 和 meshgrid。函数 diff 返回向量中相邻元素之间的差值。示例如下：

```matlab
>> diff([4 7 15 32])
ans =
  3   8  17
```

```matlab
>> diff([4 7 2 32])
ans =
3 -5 30
```

对于长度为 n 的向量 v，diff(v) 的长度将为 n - 1。

例如，存储信号的向量可以包含正值和负值。（为简单起见，我们假设没有零值。）在许多应用中，查找零交叉点（即信号从正变负或从负变正的位置）很有用。这可以使用向量化代码来完成，使用函数 sign、diff 和 find。

```matlab
>> vec = [0.2 -0.1 -0.2 -0.1 0.1 0.3 -0.2];
>> sv = sign(vec)
sv =
1 -1 -1 -1 1 1 -1
```

```matlab
>> dsv = diff(sv)
dsv =
-2 0 0 2 0 -2
```

```matlab
>> find(dsv)
ans =
1 4 6
```

这表明信号交叉发生在第 1 和 2 个元素之间、第 4 和 5 个元素之间，以及第 6 和 7 个元素之间。

meshgrid 函数接收两个向量作为输入参数，并返回两个矩阵作为输出参数，这些矩阵可以指定图像中点的 x 和 y 坐标，或者可用于计算两个变量 x 和 y 上的函数。例如，2 x 3 图像的 x 和 y 坐标将由以下坐标指定：

```
(1,1) (2,1) (3,1)
(1,2) (2,2) (3,2)
```

分别指定坐标的矩阵由 meshgrid 函数创建：

```matlab
>> [x y] = meshgrid(1:3,1:2)
x =
1 2 3
1 2 3
y =
1 1 1
2 2 2
```

例如，假设我们想要计算两个变量 x 和 y 的函数 f：

f(x, y) = 2*x + y

其中 x 的范围是 1 到 4，y 的范围是 1 到 3。我们可以使用嵌套 for 循环来完成此操作。但是，使用 meshgrid，我们可以使用向量化代码而不是嵌套循环：

```matlab
>> [x y] = meshgrid(1:4,1:3)
x =
     1     2     3     4
     1     2     3     4
     1     2     3     4
y =
     1     1     1     1
     2     2     2     2
     3     3     3     3
```

```matlab
>> f = 2*x + y
f =
     3     5     7     9
     4     6     8    10
     5     7     9    11
```

## 5.6 计时

MATLAB 具有内置函数，用于确定代码执行所需的时间。一组相关函数是 tic/toc。这些函数放置在代码周围，并将打印代码执行所需的时间。函数 tic 本质上打开计时器，然后 toc 计算计时器并打印结果。以下脚本说明了这些函数。

```matlab
fortictoc.m
tic
mysum = 0;
for i = 1:1:2000000
    mysum = mysum + i;
end
toc
```

```matlab
>> fortictoc
Elapsed time is 0.088591 seconds.
```

以下是一个脚本示例，演示预分配向量能多大程度地加快代码速度。

> 注意
> 使用 tic/toc 等计时函数时，请注意后台运行的其他进程（例如任何 Web 浏览器）都会影响代码的运行速度。

```matlab
tictocprealloc.m
% This shows the timing difference between
% preallocating a vector vs. not
clear
disp('No preallocation')
tic
for i = 1:10000
    x(i) = sqrt(i);
end
toc
disp('Preallocation')
tic
y = zeros(1,10000);
for i = 1:10000
    y(i) = sqrt(i);
end
toc
```

```matlab
>> tictocprealloc
No preallocation
Elapsed time is 0.070526 seconds.
Preallocation
Elapsed time is 0.001177 seconds.
```

## 快速问题！

预分配可以加快代码速度，但要预分配，必须知道所需的大小。如果你不知道向量（或矩阵）的最终大小，该怎么办？这是否意味着你必须扩展它而不是预分配？答案：如果你知道它可能达到的最大大小，你可以预分配一个比需要更大的大小，然后删除“未使用”的元素。为此，你需要计算实际使用的元素数量。例如，如果你有一个已预分配的向量 vec，以及一个存储实际使用的元素数量的变量 count，这将修剪不必要的元素：

```matlab
vec = vec(1:count)
```

## 总结

## 常见陷阱

- 尝试使用双精度 1 和 0 的数组来索引数组（必须使用逻辑数组）。
- 忘记在基于乘法的数组运算中，运算符必须使用点。换句话说，对于逐元素相乘、除以、被除或乘幂，运算符分别是 .*、./、.\ 和 .^。
- 尝试将 | 或 && 与数组一起使用。使用数组时，始终使用 | 和 &；|| 和 && 仅用于标量。

## 编程风格指南

- 尽可能向量化代码。如果在 MATLAB 中不需要使用循环，就不要使用！
- 在函数中使用数组运算符 .^、.*、./、.\ 和 .^，以便输入参数可以是数组而不仅仅是标量。
- 使用 true 代替 logical(1)，使用 false 代替 logical(0)，尤其是在创建向量或矩阵时。

| any | isequal | tic |
| --- | --- | --- |
| all | diff | toc |
| find | meshgrid | |

| 数组运算符 .^、.*、./、.\（逐元素或用于矩阵） | 逐元素和用于矩阵 & |
| --- | --- |

## 练习

- 1. 以下代码是由不熟悉如何高效使用 MATLAB 的人编写的。将其重写为单个语句，以便对矩阵变量 mat 完成完全相同的操作（例如，向量化此代码）：

```matlab
[r c] = size(mat);
for i = 1:r
    for j = 1:c
        mat(i,j) = mat(i,j) * 2;
    end
end
```

- 2. 向量化此代码！编写一个赋值语句，以完成与给定代码完全相同的操作（假设变量 vec 已初始化）：

```matlab
result = 0;
for i = 1:length(vec)
    result = result + vec(i);
end
```

- 3. 向量化此代码！编写一个赋值语句，以完成与给定代码完全相同的操作（假设变量 vec 已初始化）：



```
newv = zeros(size(vec));
myprod = 1;
for i = 1:length(vec)
    myprod = myprod * vec(i);
    newv(i) = myprod;
end
% Note: this is just to display the value
```

4. 创建一个 1×6 的随机整数向量，每个整数的范围从 1 到 20。使用内置函数找出向量中的最小值和最大值。另外，使用 cumsum 创建一个累积和向量。

5. 为向量变量编写一个关系表达式，用于验证由 cumsum 创建的向量中的最后一个值是否与 sum 返回的结果相同。

6. 创建一个包含五个随机整数的向量，每个整数的范围从 -10 到 10。仅使用向量化代码执行以下每项操作：

- 从每个元素中减去 3
- 统计有多少个元素为正数
- 获取每个元素的绝对值
- 找出最大值。
- 找出最小值。

7. 创建一个 3×5 矩阵。仅使用向量化代码执行以下每项操作：

- 找出每一列中的最大值
- 找出每一行中的最大值
- 找出整个矩阵中的最大值

8. 编写一个名为 geosser 的函数，接收 r 和 n 的值，计算并返回等比数列的和：

1 + r + r^2 + r^3 + r^4 + ... + r^n

以下对该函数的调用示例说明了结果应为：

```
>> geosser(1,5)
ans =
6

>> disp(geosser(2,4))
31
```

9. 生成一个随机整数 n，创建一个从 1 到 n、步长为 2 的整数向量，对其平方，并绘制平方图。

10. 向量 v 存储了 Green Fuel Cells Corporation 几名员工一周的工作时数，随后是每名员工的时薪。例如，如果变量存储

```
>> v
v =
10.5000   40.0000   18.0000   20.0000   7.5000
```

这意味着第一名员工工作了 33 小时，时薪为 10.50 美元，第二名员工工作了 40 小时，时薪为 18 美元，依此类推。编写代码将其分为两个向量，一个存储工作时数，另一个存储时薪。然后，使用数组乘法运算符创建一个向量，在新向量中存储每位员工的总薪酬。

11. 编写一个名为 repvec 的函数，接收一个向量以及每个元素要重复的次数。函数应返回生成的向量。此题仅使用内置函数。以下是调用该函数的示例：

```
>> repvec(5:-1:2)
ans =
 5  5  4  4  3  3  2  2  1  1

>> repvec([1 0 1 0], 3)
ans =
 0  0  0  1  1 1 0 0 0
```

12. 数学家欧拉证明了以下结论：

$$\frac{\pi^2}{6} = 1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + ...$$

与其寻找数学证明，不如尝试验证这一猜想是否似乎成立。（注：处理此问题的两种基本方法是选择要相加的项数，或循环直到和接近 $\pi^2/6$。）

在处理图像时，通常需要将一张图像“裁剪”以匹配另一张图像的大小。在 MATLAB 中，图像被简单地表示为数字矩阵。然而，这些矩阵非常大。取决于分辨率，行数和列数很容易达到数千。因此，在处理图像矩阵时，向量化代码至关重要。

13. 编写一个脚本，从文件 oldfile.dat 读取数据到矩阵中。它将通过根据需要删除行或列来创建一个方阵（行数和列数相同），然后将这个新方阵写入名为 squarefile.dat 的新文件。例如，如果原始矩阵是 4×6，则新矩阵将通过删除第五和第六列来创建，结果为 4×4 矩阵。另一个示例：如果原始矩阵是 3×2，则将删除第三行，结果为 2×2 矩阵。该脚本应具有通用性，无论原始文件的大小如何都能工作，且不得使用任何循环或 if 语句。先生成数据文件。

14. 有一个名为 hightemp.dat 的文件是早些时候创建的，每一行存储一个年份，后跟该年每个月在特定地点的最高温度。例如，文件可能如下所示：

```
89 42 49 55 72 63 68 77 82 76 67
90 45 50 56 59 62 68 75 77 75 66
91 44 43 60 60 60 65 69 74 70 70
etc.
```

可以看出，年份仅使用了两位数字（在上个世纪很常见）。编写一个脚本，将此文件读入矩阵，创建一个将年份正确存储为 19xx 的新矩阵，然后将其写入名为 y2ktemp.dat 的新文件。（提示：将 1900 加到矩阵的整个第一列。）这样的文件示例如下：

```
1989 42 49 55 72 63 68 77 82 76 67
1990 45 50 56 59 62 68 75 77 75 66
1991 44 43 60 60 60 65 69 74 70 70
etc.
```

15. 编写一个脚本，提示用户输入测验成绩并进行错误检查，直到用户输入有效的测验成绩。然后脚本将回显打印该成绩。在此情况下，有效成绩的范围是 0 到 10，步长为 0.5。通过创建一个有效成绩向量，并在 while 循环的条件中使用 any 或 all 来实现此功能。

16. 使用 false 和使用 logical(0) 来预分配全逻辑零矩阵，哪个更快？编写一个脚本来测试这一点。

17. 使用 switch 语句和使用嵌套 if-else，哪个更快？编写一个脚本来测试这一点。

18. 向量化以下代码：

```
n = 3;
x = zeros(n);
y = x;
for i = 1:n
    for j = 1:n
        x(i, i) = 1;
        y(i, i) = 1;
    end
end
```

19. 一家公司正在校准一些测量仪器，并分别 10 次测量了一个圆柱的半径和高度；测量值存储在向量变量 r 和 h 中。使用向量化代码计算每次试验的体积，体积公式为 pi*r^2*h。此外，首先使用逻辑索引确保所有测量值均有效（> 0）。

# MATLAB 程序

- 返回多个值的函数
- 不返回任何值的函数
- 副作用
- 值传递
- 模块化程序
- 主程序
- 主函数
- 子函数
- 菜单驱动程序
- 变量作用域
- 基础工作区
- 局部变量
- 全局变量
- 持久变量
- 错误
- 调试
- 语法错误
- 运行时错误
- 逻辑错误
- 跟踪
- 断点
- 函数桩

| 节 | 标题 | 页码 |
|---------|-------|------|
| 6.1 | 用户定义函数的更多类型 | 177 |
| 6.2 | MATLAB 程序组织 | 186 |
| 6.3 | 应用：菜单驱动模块化程序 | 191 |
| 6.4 | 变量作用域 | 197 |
| 6.5 | 调试技术 | 202 |

第 2 章介绍了脚本和用户定义函数。在该章中，我们了解了如何编写脚本文件，即存储在 M 文件中并随后执行的语句序列。我们还了解了如何编写用户定义函数，同样存储在 M 文件中，用于计算并返回单个值。在本章中，我们将扩展这些概念，并介绍其他类型的用户定义函数。我们将展示 MATLAB® 程序如何由脚本和用户定义函数组合而成。将探讨 M 文件和命令行窗口中变量交互的机制。最后，将回顾查找和修复程序中错误的技术。

### 6.1 用户定义函数的更多类型

我们已经了解了如何编写存储在 M 文件中、计算并返回一个值的用户定义函数。这只是一种函数类型。函数也可以返回多个值，也可以不返回任何值。我们将按以下方式对函数进行分类：

- 计算并返回一个值的函数
- 计算并返回多个值的函数
- 仅完成任务（例如打印）而不返回任何值的函数

因此，尽管许多函数计算并返回值，但有些函数不返回值。有些函数只是完成一项任务。以这种方式对函数进行分类在一定程度上是武断的，但这三种函数类型之间存在差异，包括函数标头的格式以及函数的调用方式。无论函数是什么类型，都必须定义函数，且所有函数定义都包含标头和主体。此外，必须调用函数才能使用它。

一般来说，MATLAB 中的任何函数都包含以下内容：

- 函数标头（第一行），包含保留字 function。（如果函数返回值，则是输出参数的名称，后跟赋值运算符 =。）函数的名称。（重要：这应与存储该函数的 M 文件的名称相同，以避免混淆。）
- 圆括号中的输入参数（如果有的话；如果有多个，则用逗号分隔。）
- 描述函数功能的注释（使用 help 时会打印此注释）
- 函数主体，包含所有语句，包括为所有输出参数赋值（如果有的话）
- 函数末尾的 end

### 6.1.1 返回多个值的函数

返回一个值的函数具有一个输出参数，如第 2.7 节所示。返回多个值的函数必须在函数标头的方括号中包含多个输出参数。这意味着在函数主体中，必须为函数标头中列出的所有输出参数赋值。计算并返回多个值的函数定义的一般形式如下：

```
functionname.m
function[output arguments] = functionname(input arguments)
% Comment describing the function
Statements here; these must include putting values in all of the
output arguments listed in the header
end
```





在输出参数向量中，输出参数名称通常以逗号分隔。在较新版本的 MATLAB 中，选择“文件” > “新建” > “函数”（而不是“文件” > “新建” > “脚本”）会在编辑器中打开一个模板，然后可以填写：

```
function [ output_args ] = Untitled2( input_args )
%UNTITLED2 Summary of this function goes here
%   Detailed explanation goes here

end
```

例如，这里有一个函数，用于计算两个值，即圆的面积和周长；该函数存储在名为 `areacirc.m` 的文件中：

```
areacirc.m
function [area, circum] = areacirc(rad)
% areacirc returns the area and
% the circumference of a circle
% Format: areacirc(radius)

area = pi * rad .* rad;
circum = 2 * pi * rad;
end
```

由于该函数计算两个值，函数标题中有两个输出参数（`area` 和 `circum`），它们放在方括号 `[]` 中。因此，在函数体的某处，必须为两者都赋值。由于函数返回两个值，在调用函数时，重要的是将这些值分别捕获并存储在不同的变量中。在此示例中，返回的第一个值（圆的面积）存储在变量 `a` 中，返回的第二个值存储在变量 `c` 中。

```
>> [a c] = areacirc(4)
a =
   50.2655
c =
   25.1327
```

如果不这样做，只保留返回的第一个值——在此示例中，即面积：

```
>> disp(areacirc(4))
   50.2655
```

请注意，在捕获值时，顺序很重要。在此示例中，函数先返回面积，然后返回圆的周长。但是，在函数内部为输出参数赋值的顺序并不重要。

### 快速问题！

如果将半径向量传递给函数，会发生什么？

```
>> [a c] = areacirc(1:4)
a =
  3.1416   12.5664   28.2743   50.2655
c =
  6.2832   12.5664   18.8496   25.1327
```

答案：由于函数中使用 `*` 运算符对 rad 进行平方运算，因此可以将向量传递给输入参数 rad。因此，结果也将是向量，所以赋值运算符左侧的变量将变成面积和周长的向量。

help 函数显示函数标题下列出的注释：

```
>> help areacirc
areacirc calculates the area and
the circumference of a circle
Format: areacirc(radius)
```

areacirc 函数可以像这里所示一样从命令行窗口调用，也可以从脚本调用。下面是一个脚本，它会提示用户输入一个圆的半径，调用 areacirc 函数来计算并返回圆的面积和周长，并打印结果：

```
calcareacirc.m
% This script prompts the user for the radius of a circle,
% calls a function to calculate and return both the area
% and the circumference, and prints the results
% It ignores units and error-checking for simplicity

radius = input('Please enter the radius of the circle: ');
[area circ] = areacirc(radius);
fprintf('For a circle with a radius of %.1f\n', radius)
fprintf('the area is %.1f and the circumference is %.1f\n', ...
    area, circ)
```

```
>> calcareacirc
Please enter the radius of the circle: 5.2
For a circle with a radius of 5.2,
the area is 84.9 and the circumference is 32.7
```

## 练习 6.1

编写一个名为 perimeterarea 的函数，用于计算并返回矩形的周长和面积。将矩形的长和宽作为输入参数传递。例如，该函数可能从以下脚本调用：

```
calcareaprim.m
% Prompt the user for the length and width of a rectangle,
% call a function to calculate and return the perimeter
% and area, and print the result
% For simplicity it ignores units and error-checking
length = input('Please enter the length of the rectangle: ');
width = input('Please enter the width of the rectangle: ');
[perim area] = perimarea(length, width);
fprintf('For a rectangle with a length of %.1f and a width of %.1f,\n', length, width)
fprintf('the perimeter is %.1f,\n', perim)
fprintf(' and the area is %.1f.\n', area)
```

另一个示例是，考虑一个计算并返回三个输出参数的函数。该函数接收一个表示总秒数的输入参数，并返回它所代表的小时数、分钟数和剩余秒数。例如，7515 秒等于 2 小时、5 分钟和 15 秒，因为 7515 = 3600 * 2 + 60 * 5 + 15。

算法如下：

- 将总秒数除以 3600（即一小时的秒数）。例如，7515/3600 等于 2.0875。整数部分是小时数（例如，2）。
- 总秒数除以 3600 的余数是剩余的秒数；将其存储在局部变量中很有用。
- 分钟数是剩余秒数除以 60（同样取整数部分）。
- 秒数是除法的余数。

```
breaktime.m
function [hours, minutes, secs] = breaktime(totseconds)
% breaktime breaks a total number of seconds into
% hours, minutes, and remaining seconds
% Format: breaktime(totSeconds)
hours = floor(totseconds/3600);
remsecs = rem(totseconds, 3600);
minutes = floor(remsecs/60);
secs = rem(remsecs, 60);
end
```

调用此函数的示例是

```
>> [h m s] = breaktime(7515)
h =
2
m =
5
s =
15
```

与之前一样，将函数返回的所有值分别存储在不同的变量中很重要。

### 6.1.2 不返回值的函数

许多函数不计算值，而是完成诸如打印格式化输出之类的任务。由于这些函数不返回任何值，函数标题中没有输出参数。

*不返回任何值的函数* 的函数定义一般形式如下：

```
functionname.m
function functionname(input arguments)
% Comment describing the function
% Statements here
end
```

请注意函数标题中缺少什么：没有输出参数，也没有赋值运算符。

例如，以下函数只是以句子格式打印传递给它的数字参数：

```
printem.m
function printem(a,b)
% printem prints two numbers in a sentence format
% Format: printem(num1, num2)
fprintf ('The first number is %.1f and the second is %.1f\n',a,b)
end
```

由于该函数不执行任何计算，函数标题中没有输出参数，也没有等号 (=)。调用 *printem* 函数的示例是

```
>> printem(3.3, 2)
The first number is 3.3 and the second is 2.0
```

请注意，由于该函数不返回值，它不能从赋值语句中调用。任何尝试这样做都会导致错误，例如：

```
>> x = printem(3, 5) % Error!!
??? Error using ==> printem
Too many output arguments.
```

因此，我们可以将不返回值的函数调用视为一条独立的语句，即函数调用不能嵌入到其他语句中，例如赋值语句或输出语句。

不返回任何值的函数所完成的任务（例如，fprintf 语句的输出或图）有时被称为副作用。一些函数注释标准包括将副作用放在块注释中。

## 练习 6.2

编写一个函数，接收一个向量作为输入参数，并以句子格式打印向量中的元素。

```
>> printveclems([5.9 33 11])
Element 1 is 5.9
Element 2 is 33.0
Element 3 is 11.0
```

### 6.1.3 返回值的函数与打印

一个计算并返回值（通过输出参数）的函数通常不会同时打印它们；这留给调用脚本或函数。将这些任务分开是良好的编程实践。

如果函数只是打印一个值，而不是返回它，那么该值无法在后续计算中使用。例如，这里有一个仅打印圆周长的函数：

```
calccircum.m
function calccircum(radius)
% calccircum displays the circumference of a circle
% but does not return the value
% Format: calccircum(radius)

disp(2 * pi * radius)
end
```

调用此函数会打印周长，但无法存储该值以便在后续计算中使用：

```
>> calccircum(3.3)
20.7345
```

由于函数不返回任何值，尝试将值存储在变量中会导致错误：

```
>> c = calccircum(3.3)
??? Error using ==> calccircum
Too many output arguments.
```





相比之下，以下函数计算并返回圆周长，以便可以将其存储并在其他计算中使用。例如，如果圆是圆柱的底面，我们希望计算圆柱的表面积，则需要将 `calccircum2` 函数的结果乘以圆柱的高度。

calccircum2.m

```matlab
function circle_circum = calccircum2(radius)
% calccircum2 calculates and returns the
% circumference of a circle
% Format: calccircum2(radius)

circle_circum = 2 * pi * radius;
end
```

```matlab
>> circumference = calccircum2(3.3)
circumference =
   20.7345

>> height = 4;
>> surf_area = circumference * height
surf_area =
   82.9380
```

### 6.1.4 向函数传递参数

在迄今为止展示的所有函数示例中，函数调用中至少传递了一个参数，作为函数标题中相应输入参数的值。将参数值传递给函数中输入参数的方法称为 **按值传递** 方法。

但是，在某些情况下，不需要向函数传递任何参数。例如，考虑一个仅打印带有两位小数的随机实数的函数：

printrand.m

```matlab
function printrand()
% printrand prints one random number
% Format: printrand or printrand()

fprintf('The random # is %.2f\n', rand)
end
```

以下是调用此函数的示例：

```matlab
>> printrand()
The random # is 0.94
```

由于没有向函数传递任何内容，函数调用的括号中没有参数，函数标题中也没有参数。事实上，函数和函数调用中甚至都不需要括号。以下也同样有效：

printandnp.m

```matlab
function printandnp
% printandnp prints one random number
% Format: printandnp or printandnp()
fprintf('The random # is %.2f\n',rand)
end
```

```matlab
>> printandnp
The random # is 0.52
```

事实上，函数标题中可以带空括号调用函数，也可以不带。这是一个既不接收任何输入参数也不返回任何输出参数的函数示例；它只是完成了一项任务。

以下是另一个不接收任何输入参数的函数示例，但在这种情况下它确实返回一个值。该函数提示用户输入一个字符串并返回输入的值。

stringprompt.m

```matlab
function outstr = stringprompt
% stringprompt prompts for a string and returns it
% Format stringprompt or stringprompt()
disp('When prompted, enter a string of any length. ')
outstr = input('Enter the string here: ', 's');
end
```

```matlab
>> mystring = stringprompt
When prompted, enter a string of any length.
Enter the string here: Hi there
mystring =
Hi there
```

### 练习 6.3

编写一个函数，提示用户输入一个正数，循环进行错误检查以确保该数为正数，并返回该正数。

### 快速问题！

重要的是，函数调用中的参数数量必须与函数标题中的输入参数数量相同，即使该数量为零。此外，如果函数返回多个值，则重要的是在赋值语句左侧的向量中拥有等量的变量来“捕获”所有值。虽然变量不足不是错误，但返回的一些值将丢失。以下问题旨在突出这一点。

```matlab
function [outa, outb] = qgl(x, y, z)
```

以下对该函数的拟议调用中哪些是有效的？

a) [ var1 var2] = qgl( a, b, c) ;

b) answer = qgl( 3, y, q1) ;

c) { a b } = myfun( x, y, z) ;

d) [ outa outb] = qgl( x, z) ;

**答案：** 第一个拟议的函数调用 (a) 是有效的。有三个参数被传递给函数标题中的三个输入参数，函数名为 `qgl`，并且赋值语句中有两个变量来存储函数返回的两个值。函数调用 (b) 是有效的，尽管只有函数返回的第一个值会存储在 `answer` 中；第二个值将丢失。函数调用 (c) 是无效的，因为函数名给定不正确。函数调用 (d) 是无效的，因为只向函数传递了两个输入参数，但函数标题中有三个输入参数。

## 6.2 MATLAB 程序组织

MATLAB 程序通常由一个调用函数来执行实际工作的脚本组成。

### 6.2.1 模块化程序

*模块化程序* 是将解决方案分解为模块的程序，每个模块都实现为一个函数。调用这些函数的脚本通常称为 *主程序*。

为了演示这一概念，我们将使用计算圆面积的非常简单的示例。在第 6.3 节中将给出一个更长、更现实的示例。对于此示例，计算圆面积的算法有三个步骤：

- 获取输入（半径）
- 计算面积
- 显示结果

在模块化程序中，将有一个主脚本调用三个独立的函数来完成这些任务：

- 一个提示用户并读取半径的函数
- 一个计算并返回圆面积的函数
- 一个显示结果的函数

由于脚本和函数都存储在 M 文件中，因此此程序总共有四个独立的 M 文件：一个 M 文件脚本和三个 M 文件函数，如下所示：

calcandprintarea.m

```matlab
% This is the main script to calculate the
% area of a circle
% It calls 3 functions to accomplish this
radius = readradius;
area = calcarea(radius);
printarea(radius, area)
```

readradius.m

```matlab
function radius = readradius
% readradius prompts the user and reads the radius
% Format: readradius or readradius()
disp('When prompted, please enter the radius in inches. ')
radius = input('Enter the radius: ');
end
```

calcarea.m

```matlab
function area = calcarea(rad)
% calcarea returns the area of a circle
% Format: calcarea(radius)
area = pi * rad .* rad;
end
```

printarea.m

```matlab
function printarea(rad, area)
% printarea prints the radius and area
% Format: printarea(radius, area)
fprintf('For a circle with a radius of %.2f inches.\n',rad)
fprintf('The area is %.2f inches squared.\n',area)
end
```

执行程序时，将发生以下步骤：

- 脚本 calcandprintarea 开始执行。
- calcandprintarea 调用 readradius 函数。
  - readradius 执行并返回半径。
- calcandprintarea 恢复执行并调用 calcarea 函数，将半径传递给它。
  - calcarea 执行并返回面积。
- calcandprintarea 恢复执行并调用 printarea 函数，将半径和面积都传递给它。
  - printarea 执行并打印。
- 脚本执行完毕。

运行程序只需键入脚本名称；这将调用其他函数：

```matlab
>> calcandprintarea
When prompted, please enter the radius in inches.
Enter the radius: 5.3
For a circle with a radius of 5.30 inches,
the area is 88.25 inches squared.
```

请注意函数调用和函数标题如何匹配。例如：

readradius 函数：

function call: radius = readradius;
function header: function radius = readradius

在函数调用中，没有传递参数，因此函数标题中没有输入参数。该函数返回一个输出参数，因此将其存储在一个变量中。

calcarea 函数：

function call: area = calcarea(radius);
function header: function area = calcarea(rad)

在函数调用中，括号内传递了一个参数，因此函数标题中有一个输入参数。该函数返回一个输出参数，因此将其存储在一个变量中。

printarea 函数：

function call: printarea(radius,area)
function header: function printarea(rad, area)

在函数调用中，传递了两个参数，因此函数标题中有两个输入参数。该函数不返回任何内容，因此函数调用本身就是一条语句；它不在赋值语句或输出语句中。

当然，readradius 函数应该对用户的输入进行错误检查。

### 练习 6.4

修改 readradius 函数以对用户的输入进行错误检查，以确保半径有效。该函数应通过循环打印错误消息，直到用户输入有效半径，从而确保半径为正数。





### 6.2.2 子函数

至此，每个函数都存储在单独的 M 文件中。但是，在给定的 M 文件中可以包含多个函数。例如，如果一个函数调用另一个函数，第一个（调用）函数将是 *主函数*，而被调用的函数是 *子函数*。这些函数都将存储在同一个 M 文件中，先是主函数，然后是子函数。M 文件的名称将与主函数的名称相同，以避免混淆。

为了演示这一点，这里展示了一个与前一个程序类似但计算并打印矩形面积的程序。脚本（或主程序）首先调用一个读取矩形长度和宽度的函数，然后调用一个打印结果的函数。这个函数调用一个子函数来计算面积。

```
rectangle.m

% This program calculates & prints the area of a rectangle
% Call a fn to prompt the user & read the length and width
[length, width] = readlenwid;
% Call a fn to calculate and print the area
printrectarea(length, width)
```

```
readlenwid.m

function [l,w] = readlenwid
% readlenwid reads & returns the length and width
% Format: readlenwid or readlenwid()
l = input('Please enter the length: ');
w = input('Please enter the width: ');
end
```

```
printrectarea.m

function printrectarea(len, wid)
% printrectarea prints the rectangle area
% Format: printrectarea(length, width)
% It calls a subfunction to calculate the area
area = calcrectarea(len,wid);
fprintf('For a rectangle with a length of %.2f\n',len)
fprintf('and a width of %.2f, the area is %.2f\n', ...
    wid, area);
end
function area = calcrectarea(len, wid)
% calcrectarea returns the rectangle area
% Format: calcrectarea(length, width)
area = len * wid;
end
```

运行此程序的示例如下：

```
>> rectarea
Please enter the length: 6
Please enter the width: 3
For a rectangle with a length of 6.00
and a width of 3.00, the area is 18.00
```

注意函数调用和函数头如何匹配。例如：

### readlenwid 函数：

```
function call: [length, width] = readlenwid;
function header: function [l, w] = readlenwid
```

在函数调用中，未传递参数，因此函数头中没有输入参数。该函数返回两个输出参数，因此在调用函数的赋值语句左侧有一个包含两个变量的向量。

### printrectarea 函数：

```
function call: printrectarea(length, width)
function header: function printrectarea(len, wid)
```

在函数调用中，传递了两个参数，因此函数头中有两个输入参数。该函数不返回任何内容，因此函数调用本身是一条语句；它不在赋值语句或输出语句中。

### calcrectarea 子函数：

```
function call: area = calcrectarea(len, wid);
function header: function area = calcrectarea(len, wid)
```

在函数调用中，括号内传递了两个参数，因此函数头中有两个输入参数。该函数返回一个输出参数，因此存储在一个变量中。

help 命令可用于脚本 rectarea、函数 readlenwid 以及主函数 printrectarea。要查看子函数中的第一个注释，由于它包含在 printrectarea.m 文件中，使用运算符 > 来同时指定主函数和子函数：

```
>> help rectarea
This program calculates & prints the area of a rectangle
>> help printrectarea
printrectarea prints the rectangle area
Format: printrectarea (length, width)
```

```
>> help printrectarea>calcrectarea
calcrectarea returns the rectangle area
Formula: calcrectarea (length, width)
```

## 实践 6.5

对于直角三角形，其边为 a、b 和 c，其中 c 是斜边，\(\theta\) 是边 a 和边 c 之间的角，边 a 和 b 的长度由以下公式给出：

```
a = c * cos(\(\theta\))
b = c * sin(\(\theta\))
```

编写一个名为 righttri 的脚本，它调用一个函数来提示用户并读取斜边和角度（弧度制）的值，然后调用一个函数来计算并返回边 a 和 b 的长度，并调用一个函数以句子格式打印所有值。为简单起见，忽略单位。以下是运行该脚本的示例；输出格式应与这里显示的完全一致：

```
>> righttri
Enter the hypotenuse: 5
Enter the angle: .7854
For a right triangle with hypotenuse 5.0
and an angle 0.79 between side a and the hypotenuse,
side a is 3.54 and side b is 3.54
```

为额外练习，使用两种不同的程序组织来完成此任务：

- 一个调用三个独立函数的脚本
- 一个调用两个函数的脚本；计算边长的函数将是一个负责打印的子函数

## 6.3 应用：菜单驱动的模块化程序

许多与用户交互的更长、更复杂的程序都是菜单驱动的，这意味着程序会打印一个选择菜单，然后继续循环打印选择菜单，直到用户选择结束程序。模块化菜单驱动程序通常会有一个显示菜单并获取用户选择的函数，以及实现每个选择操作的函数。这些函数可能包含子函数。此外，这些函数会对所有用户输入进行错误检查。

作为这种菜单驱动程序的示例，我们将编写一个探索常数 e 的程序。

常数 e，称为自然指数底数，在数学和工程中被广泛使用。这个常数有许多不同的应用。常数 e 的值约为 2.718... 将 e 升到 x 次方，即 e^x，非常常见，因此这被称为指数函数。在 MATLAB 中，如我们所见，有一个用于此的函数，即 exp。

确定 $e$ 值的一种方法是求极限：

$$e = \lim_{n \to \infty} (1 + \frac{1}{n})^n$$

随着 $n$ 的值趋向于无穷大，该表达式的结果趋近于 $e$ 的值。

可以使用所谓的 Maclaurin 级数来找到指数函数的近似值：

$$e^x \approx 1 + \frac{x^1}{1!} + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots$$

我们将编写一个程序来探究 $e$ 的值和指数函数。它将是菜单驱动的。菜单选项将是：

- 打印 $e$ 的说明。
- 提示用户输入 $n$ 的值，然后使用表达式 $(1 + 1/n)^n$ 找到 $e$ 的近似值。
- 提示用户输入 $x$ 的值。使用内置函数打印 exp(x) 的值。使用刚才给出的 Maclaurin 级数找到 $e^x$ 的近似值。
- 退出程序。

脚本主程序的算法如下：

- 调用函数 *选项* 以显示菜单并返回用户的选择。
- 循环直到用户选择退出程序。如果用户未选择退出，则循环的操作是：
  - 根据用户的选择，执行以下操作之一：
    - 调用函数 *说明* 以打印 $e$ 的说明。
    - 调用函数 *极限*，它将提示用户输入 $n$ 并计算 $e$ 的近似值。
    - 提示用户输入 $x$ 并调用函数 *expfn*，它将同时打印 $e^x$ 的近似值和内置函数 exp(x) 的值。注意，因为任何 $x$ 值都是可接受的，程序不需要对该值进行错误检查。
  - 调用函数 *选项* 以显示菜单并再次返回用户的选择。

*选项* 函数的算法如下：

- 使用 **菜单** 函数显示四个选项。
- 通过循环显示菜单直到用户按下其中一个按钮来进行错误检查（如果用户单击菜单框上的“X”而不是按下四个按钮之一，就会发生错误）。
- 返回与按钮按下对应的整数值。





`explain` 函数的算法如下：

- 打印关于 e、exp 函数以及如何求近似值的说明。

`limit` 函数的算法如下：

- 调用子函数 `askforn` 提示用户输入一个整数 n。
- 使用 n 计算并打印 e 的近似值。

子函数 `askforn` 的算法如下：

- 提示用户为 n 输入一个正整数。
- 循环打印错误消息并重新提示，直到用户输入一个正整数。
- 返回正整数 n。

`expfn` 函数的算法如下：

- 将 x 的值作为输入参数接收。
- 打印 exp(x) 的值。
- 为项数 n 分配一个任意值（另一种方法是提示用户输入此值）。
- 调用子函数 `apex`，使用包含 n 项的级数求 exp(x) 的近似值。
- 打印此近似值。

子函数 `apex` 的算法如下：

- 将 x 和 n 作为输入参数接收。
- 初始化一个用于级数项累加和的变量（第一项为 1）和一个用于分母阶乘的累积乘积变量。
- 循环将 n 项加到累加和中。
- 返回得到的和。

整个程序由以下 M 文件脚本和四个 M 文件函数组成：

```matlab
application.m
% This script explores e and the exponential function
% Call a function to display a menu and get a choice
choice = eoption;
% Choice 4 is to exit the program
while choice ~= 4
    switch choice
    case 1
        % Explain e
        explain;
case 2
    % Approximate e using a limit
    limit;
case 3
    % Approximate exp(x) and compare to exp
    x = input('Please enter a value for x: ');
    expfn(x);
end
% Display menu again and get user's choice
choice = eoption;
end
```

```matlab
eoption.m
% Function choice = eoption
% eoption prints the menu of options and error-checks
% until the user pushes one of the buttons
% Format: eoption or eoption()
choice = menu('Choose an e option', 'Explanation', ...
    'Limit', 'Exponential function', 'Exit Program');
% If the user closes the menu box rather than
% pushing one of the buttons, choice will be 0
while choice == 0
    disp('Error - please choose one of the options.')
    choice = menu('Choose an e option', 'Explanation', ...
        'Limit', 'Exponential function', 'Exit Program');
end
end
```

```matlab
explain.m
% Function explain
% explain explains a little bit about e
% Format: explain or explain()
fprintf('The constant e is called the natural')
fprintf(' exponential base.\n')
fprintf('It is used extensively in mathematics and')
fprintf(' engineering.\n')
fprintf('The value of the constant e is ~ 2.718\n')
fprintf('Raising e to the power of x is so common that\n')
fprintf('This is called the exponential function.\n')
fprintf('An approximation for e is found using a limit.\n')
fprintf('An approximation for the exponential function\n')
fprintf('can be found using a series.\n')
end
```

```matlab
limit.m
function limit
% limit returns an approximate of e using a limit
% Format: limit or limit()
% Call a subfunction to prompt user for n
n = askforn;
fprintf('An approximation of e with n = %d is %.2f\n', ...
    n, (1 + 1/n)^n)
end

function outn = askforn
% askforn prompts the user for n
% Format: askforn or askforn()
% It error-checks to make sure n is a positive integer

inputnum = input('Enter a positive integer for n: ');
num2 = int32(inputnum);
while num2 ~= inputnum || num2 < 0
    inputnum = input('Invalid! Enter a positive integer: ');
    num2 = int32(inputnum);
end
outn = inputnum;
end
```

```matlab
expfn.m
function expfn(x)
% expfn compares the built-in function exp(x)
% and a series approximation and prints
% Format: expfn(x)

fprintf('Value of built-in exp(x) is %.2f\n', exp(x))

% n is arbitrary number of terms
n = 10;
fprintf('Approximate exp(x) is %.2f\n', apex(x,n))
end

function outval = apex(x,n)
% apex approximates e to the x power using terms up to
% x to the nth power
% Format: apex(x,n)

% Initialize the running sum in the output argument
% outval to 1 (for the first term)
outval = 1;
% runprod is the factorial in the denominator
runprod = 1;

for i = 1:n
    runprod = runprod * i;
    outval = outval + (x^i)/runprod;
end
end
```

![](img/bc8d48fdf2085fada03ec857f02d9145_209_0.png)

图 6.1 应用程序的菜单窗口

运行脚本将弹出图 6.1 中所示的菜单。

随后发生的情况将取决于用户按下哪个按钮。每次用户按下按钮时，都会调用相应的函数，然后此菜单会再次出现。此过程将持续到用户按下“退出程序”按钮。将给出运行脚本的示例，涉及不同的按钮按压序列。

在以下示例中，用户：

- 关闭了导致错误消息并弹出新菜单的菜单窗口
- 选择了“解释”
- 选择了“退出程序”

```
>> application
Error - please choose one of the options.
The constant e is called the natural exponential base.
It is used extensively in mathematics and engineering.
The value of the constant e is ~ 2.718
Raising e to the power of x is so common that
this is called the exponential function.
An approximation for e is found using a limit.
An approximation for the exponential function
can be found using a series.
```

在以下示例中，用户：

- 选择了“极限”
  - 在提示输入 n 时，先后输入了两个无效值，最终输入了一个有效的正整数。
- 选择了“退出程序”

```
>> application
Enter a positive integer for n: -4
Invalid! Enter a positive integer: 5.5
Invalid! Enter a positive integer: 10
An approximation of e with n = 10 is 2.59
```

为了查看 n 增大时 e 近似值的差异，用户在以下示例中反复选择“极限”，并每次输入越来越大的值：

```
>> application
Enter a positive integer for n: 4
An approximation of e with n = 4 is 2.44
Enter a positive integer for n: 10
An approximation of e with n = 10 is 2.59
Enter a positive integer for n: 30
An approximation of e with n = 30 is 2.67
Enter a positive integer for n: 100
An approximation of e with n = 100 is 2.70
```

在以下示例中，用户：

- 选择了“指数函数”
  - 提示时，输入了 4.6 作为 x
- 再次选择了“指数函数”
  - 提示时，输入了 -2.3 作为 x
- 选择了“退出程序”

```
>> application
Please enter a value for x: 4.6
Value of built-in exp(x) is 99.48
Approximate exp(x) is 98.71
Please enter a value for x: -2.3
Value of built-in exp(x) is 0.10
Approximate exp(x) is 0.10
```

## 6.4 变量作用域

任何变量的**作用域**是其有效的工作区。在命令行窗口中创建的工作区称为**基础工作区**。

如前所述，如果在任何函数中定义了变量，则它是该函数的**局部变量**，这意味着它仅在该函数内部被知晓和使用。局部变量仅在函数执行期间存在；函数停止执行时，它们将不再存在。例如，在以下计算向量元素之和的函数中，有一个局部循环变量 `i`。

```matlab
mysum.m
function runsum = mysum(vec)
% mysum returns the sum of a vector
% Format: mysum(vector)
runsum = 0;
for i=1:length(vec)
    runsum = runsum + vec(i);
end
end
```

运行此函数不会向基础工作区添加任何变量，如以下所示：

```
>> clear
>> who
>> disp(mysum([5 9 1]))
15
>> who
>>
```

此外，在命令行窗口中定义的变量不能在函数中使用。

然而，脚本（与函数不同）确实会与命令行窗口中定义的变量进行交互。例如，将函数更改为脚本 mysumscript。

```matlab
mysumscript.m
% This script sums a vector
vec = 1:5;
runsum = 0;
for i=1:length(vec)
    runsum = runsum + vec(i);
end
disp(runsum)
```

脚本中定义的变量确实会成为基础工作区的一部分：

```
>> clear
>>
>> who
>> mysumscript
15
>> who
Your variables are:

runsum vec
```

在命令行窗口中定义的变量可以在脚本中使用，但不能在函数中使用。例如，向量 vec 可以在命令行窗口中定义（而不是在脚本中），然后在脚本中使用：

```matlab
mysumscriptii.m
% This script sums a vector from the Command Window
runsum = 0;
for i=1:length(vec)
    runsum = runsum + vec(i);
end
```

```
>> clear
>> vec = 1:7;
>> who
Your variables are:

vec
>> mysumscriptii
Your variables are:

i   runsum vec
>> runsum
runsum =
28
```

### 注意

**然而，这种编程风格非常糟糕。** 将向量 vec 传递给函数要好得多。





由于在脚本和命令行窗口中创建的变量都使用基础工作区，许多程序员在脚本开头使用清除命令，以消除可能已在其他地方创建的变量（无论是在命令行窗口还是在另一个脚本中）。

与程序由一个调用其他函数来完成工作的脚本组成不同，在某些情况下，程序员会编写一个“主函数”来调用其他函数。因此，程序由所有函数组成，而不是一个脚本和其余函数。这样做的原因同样是因为脚本和命令行窗口都使用基础工作区。

在MATLAB以及其他语言中，都可以拥有全局变量，这些变量可以由函数共享而无需传递。尽管在某些情况下使用全局变量是高效的，但它通常被视为不良的编程风格，因此此处不予解释。

### 6.4.1 持久变量

通常，当函数停止执行时，其中的局部变量会被清除。这意味着每次调用函数时，在函数执行期间会分配和使用内存，但在函数结束时会释放内存。然而，对于声明为持久变量的变量，其值不会被清除，因此下次调用函数时，该变量仍然存在并保留其先前的值。

下面的程序演示了这一点。脚本调用函数func1，该函数将变量count初始化为0，然后将其递增，接着打印该值。每次调用此函数时，变量都会被创建，初始化为0，更改为1，然后在函数退出时被清除。接着脚本调用函数func2，该函数首先声明一个持久变量count。如果变量尚未初始化（即函数第一次被调用时的情况），则将其初始化为0。然后，与第一个函数一样，变量被递增并打印其值。然而，对于第二个函数，变量在函数退出时仍保留其值，因此下次调用函数时，该变量会再次递增。

```
persistex.m
% This script demonstrates persistent variables
% The first function has a variable "count"
fprintf('This is what happens with a "normal" variable:\n')
func1
func1
% The second fn has a persistent variable "count"
fprintf('\nThis is what happens with a persistent variable:\n')
func2
```

```
func1.m
function func1
% func1 increments a normal variable "count"
% Format: func1 or func1()
count = 0;
count = count + 1;
fprintf('The value of count is %d\n', count)
end
```

```
func2.m
function func2
% func2 increments a persistent variable "count"
% Format: func2 or func2()
persistent count
if isempty(count)
    count = 0;
end
count = count + 1;
fprintf('The value of count is %d\n', count)
end
```

如所示，函数可以从脚本或命令行窗口中调用。例如，函数首先从脚本中调用。使用持久变量时，count的值会被递增。然后，func1从命令行窗口中被调用，func2也从命令行窗口中被调用。由于持久变量的值为2，这次它被递增到3。

```
>> persistex
This is what happens with a "normal" variable:
The value of count is 1
The value of count is 1

This is what happens with a persistent variable:
The value of count is 1
The value of count is 2

>> func1
The value of count is 1

>> func2
The value of count is 3
```

由此可见，每次调用函数func1时，无论是从persistex还是从命令行窗口，都会打印值1。然而，对于func2，变量count在每次调用时都会递增。在本示例中，它首先从persistex被调用两次，因此count先是1，然后是2。接着，当从命令行窗口调用时，它被递增到3。

重新启动持久变量的方法是使用clear函数。命令

```
>> clear functions
```

将重新初始化所有持久变量（有关更多选项，请参阅help clear）。

## 练习 6.6

下面的函数posnum提示用户输入一个正数，并循环进行错误检查。它返回用户输入的正数。它在循环中调用一个子函数来打印错误消息。该子函数是一个持久变量，用于计算错误发生的次数。以下是调用该函数的示例：

```
>> entervalue = posnum
Enter a positive number: -5
Error! ... Follow instructions!
Enter a positive number: -33
Error # 2 ... Look like a positive number to you?
Enter a positive number: -33
Error # 2 ... Follow instructions!
Does -33.00 look like a positive number to you?
Enter a positive number: 6
entervalue =
6
```

请填写下面的子函数以实现此功能。

```
posnum.m
function num = posnum
% Prompt user and error-check until the
% user enters a positive number
num = input('Enter a positive number: ');
while num < 0
    errorsubfn(num)
    num = input('Enter a positive number: ');
end
function errorsubfn(num)
```

当然，如果在不先清除的情况下再次执行该函数，错误消息的编号将继续。

## 6.5 调试技术

计算机程序中的任何错误都称为*错误*。据信该术语可以追溯到20世纪40年代，当时发现早期计算机的一个问题是由计算机电路中的一只飞蛾引起的！查找程序中的错误并纠正它们的过程仍然称为*调试*。

### 6.5.1 错误类型

程序中可能发生几种不同类型的错误，它们分为*语法错误*、*运行时错误*和*逻辑错误*三类。

语法错误是使用语言时的错误。语法错误的示例包括缺少逗号或引号，或拼写错误。MATLAB本身会标记语法错误并给出错误消息。例如，以下字符串缺少结束引号：

```
>> mystr = 'how are you;
??? mystr = 'how are you;
|
Error: A MATLAB string constant is not terminated properly.
```

如果在使用编辑器编写脚本或函数时输入此类错误，编辑器会将其标记出来。

另一个常见的错误是拼写错误变量名；MATLAB也会捕获此错误。

```
>> value = 5;
>> newvalue = valu + 3;
??? Undefined function or variable 'valu'.
```

运行时（或执行时）错误是在脚本或函数执行时发现的。在大多数语言中，运行时错误的示例是尝试除以零。然而，在MATLAB中，这会生成一条警告消息。另一个示例是尝试引用数组中不存在的元素。

```
runtimeEx.m
% This script shows an execution-time error
vec = 3:5;
for i = 1:4
    disp(vec(i))
end
```

前面的脚本初始化了一个包含三个元素的向量，但随后尝试引用第四个元素。运行它会打印向量中的三个元素，然后在尝试引用第四个元素时生成错误消息。请注意，脚本会给出错误的说明，并给出脚本中发生错误的行号。

```
>> runtimeEx
3
4
5
??? Attempted to access vec(4); index out of bounds because
numel(vec) = 3.
Error in ==> runtimeEx at 6
disp(vec(i))
```

逻辑错误更难定位，因为它们不会产生任何错误消息。逻辑错误是程序员推理上的错误，而不是编程语言上的错误。逻辑错误的示例是将英寸转换为厘米时除以2.54而不是乘以2.54。打印或返回的结果将是错误的，但这可能并不明显。

所有程序都应该是健壮的，并且应尽可能预见潜在错误并防范它们。例如，无论程序是否有输入，程序都应该进行错误检查，确保输入在正确的值范围内。此外，在除法之前，应检查任何分母以确保其不为零。

尽管采取了最好的预防措施，程序中仍难免会有错误。

### 6.5.2 跟踪

很多时候，当程序包含循环和/或选择语句且运行不正常时，在调试过程中知道确切执行了哪些语句非常有用。例如，以下是一个函数，它尝试在传递给它的参数在3到6范围内时显示“在范围中间”，否则显示“超出范围”。

```
testfalse.m
function testfalse(x)
% testfalse will test the debugger
% Format: testfalse(Number)
if 3 < x < 6
    disp('In middle of range')
else
    disp('Out of range')
end
end
```





然而，似乎对于 x 的所有值都会打印“In middle of range”：

```
>> testifelse(4)
In middle of range
>> testifelse(7)
In middle of range
>> testifelse(-2)
In middle of range
```

跟踪函数流程的一种方法，即对其进行 *跟踪*，是使用 echo 函数。echo 函数是一个切换开关，它会在执行每条语句时显示该语句，以及代码的结果。对于脚本，只需键入 echo 即可，但对于函数，必须指定函数名。例如，一般形式是

```
echo functionname on/off
```

```
>> echo testifelse on
>> testifelse(-2)
% This function will test the debugger
if x < 6
    disp( 'In middle of range' )
In middle of range
end
```

从这个结果可以看出，if 子句的操作已被执行。

### 6.5.3 编辑器/调试器

MATLAB 有许多有用的调试函数，调试也可以通过其编辑器进行，该编辑器更准确地称为编辑器/调试器。

在命令行窗口的提示符处键入 help debug 将显示一些调试函数。另外，在帮助浏览器中，单击“搜索”选项卡，然后键入“debugging”将显示关于调试过程的基本信息。

从前面的示例可以看出，if 子句的操作已被执行并打印了“In middle of range”，但仅凭此无法确定发生这种情况的原因。在文件（脚本或函数）中设置断点有几种方法，以便可以检查变量或表达式。这些操作可以从编辑器/调试器中完成，也可以从命令行窗口键入命令。例如，以下 dbstop 命令将在此函数的第五行（即 if 子句的操作）设置断点，从而允许在执行的该点检查变量和/或表达式的值。函数 dbcont 可用于继续执行，dbquit 可用于退出调试模式。请注意，调试模式下的提示符变为 K>>。

```
>> dbstop testifelse 5
>> testifelse(-2)
5
K>> disp('In middle of range')
x =
-2
K>> 3 < x
ans =
0
K>> 3 < x < 6
ans =
1
K>> dbcont
In middle of range
end
>>
```

通过键入表达式 3 < x 然后 3 < x < 6，我们可以确定表达式 3 < x 将返回 0 或 1。0 和 1 都小于 6，因此该表达式始终为真，无论 x 的值如何！

### 6.5.4 函数存根

另一种常见的调试技术是，当有一个调用许多函数的脚本主程序时，使用函数存根。函数存根是一个占位符，用于即使特定函数尚未编写，脚本也能工作。例如，程序员可能从一个脚本主程序开始，该程序由调用三个完成所有任务的函数组成。

```
mainscript.m
% This program gets values for x and y, and
% calculates and prints z
[x, y] = getvals;
z = calcz(x,y);
printall(x,y,z)
```

然而，这三个函数尚未执行，因此放置了函数存根，以便脚本可以执行和测试。函数存根由正确的函数标题组成，后跟对函数最终将执行操作的模拟。例如，前两个函数为输出参数放置任意值，最后一个函数执行打印操作。

```
getvals.m
function [x y] = getvals
x = 33;
y = 11;
```

```
calcz.m
function z = calcz(x, y)
z = 2.2;
```

```
printall.m
function printall (x,y,z)
disp(x, y, z)
```

然后，可以逐个编写和调试函数。使用这种方法编写可工作的程序比试图一次性编写所有内容要容易得多——然后，当发生错误时，不总是容易确定问题出在哪里！

## 摘要

### 常见陷阱

- 函数调用中的参数与函数标题中的输入参数不匹配。
- 赋值语句中的变量不足以存储函数通过输出参数返回的所有值。
- 尝试从赋值语句或输出语句中调用不返回值的函数。
- 函数与存储它的文件不使用相同的名称。
- 未针对所有可能的输入和输出彻底测试函数。
- 忘记持久变量在声明它们的函数被调用时每次都会更新——无论是从脚本还是从命令行窗口。

### 编程风格指南

- 如果函数计算一个或多个值，请通过将它们赋给输出变量，从函数返回这些值。
- 为函数和存储它的文件使用相同的名称。
- 函数标题和函数调用必须对应。传递给函数的参数数量必须与函数标题中的输入参数数量相同。如果函数返回值，赋值语句左侧的变量数量应与函数返回的输出参数数量匹配。
- 如果在函数调用中向函数传递参数，请勿在函数本身中使用 input 替换这些值。
- 计算并返回值的函数通常不会同时打印它们。
- 函数通常不应超过一页长度。
- 请勿在命令行窗口中声明变量，然后在脚本中使用它们，反之亦然。
- 将所有要在函数中使用的值传递给函数的输入参数。
- 编写包含许多函数的大型程序时，请从主程序脚本开始，并使用函数存根，在调试时一次填充一个函数。

| MATLAB 保留字 | |
|---|---|
| global | persistent |

| MATLAB 函数和命令 | |
|---|---|
| echo | dbcont |
| dbstop | dbquit |

## 练习

1. 编写一个函数，它将以华氏温度作为输入参数，并返回摄氏温度和开尔文温度。转换系数为 C = (F - 32) * 5/9 和 K = C + 273.15。
2. 编写一个函数，它将以公里数（K）作为输入参数。该函数将把公里转换为英里和美国海里，并返回两个结果。转换关系为 1 K = 0.621 英里，1 美国海里 = 1.852 K。
3. 向量可以由其直角坐标 x 和 y 表示，也可以由其极坐标 r 和 theta 表示。对于 x 和 y 的正值，在 0 到 2 pi 范围内，从直角坐标到极坐标的转换为 r = sqrt(x^2 + y^2) 和 theta = arctan(y/x)。arctan 的函数为 atan。编写一个函数 recpol，接收直角坐标作为输入参数，并返回相应的极坐标。
4. 向量可以由其直角坐标 x 和 y 表示，也可以由其极坐标 r 和 theta 表示。对于 x 和 y 的正值，在 0 到 2 pi 范围内，从直角坐标到极坐标的转换为 r = sqrt(x^2 + y^2) 和 theta = arctan(y/x)。编写一个函数，接收直角坐标作为输入参数，并返回相应的极坐标。
5. 编写一个函数来计算空心圆柱的体积和表面积。它接收圆柱底面半径和圆柱高度作为输入参数。体积由 \(\pi r^2 h\) 给出，表面积为 \(2 \pi r h\)。
6. 编写一个函数，它将接收圆的半径，并以句子格式打印圆的半径和直径。该函数不返回任何值；它仅打印。
7. 编写一个函数，它将以英寸为单位接收长度作为输入参数，并以句子格式打印英寸和厘米（1 in. = 2.54 cm）中的长度。注意，该函数不返回任何值。
8. 编写一个函数，它将接收一个整数 n 和一个字符作为输入参数，并打印该字符 n 次。
9. 将第 4 章中的 printstars 脚本转换为一个函数，该函数接收行数和列数作为输入，并打印带有指定行数和列数的星号框。
10. 将第 4 章中的 multable 函数转换为一个函数，该函数接收行数和列数作为输入参数，并打印乘法表（而不是返回矩阵）。
11. 编写一个函数，它将接收一个矩阵作为输入参数，并以表格格式打印它。
12. 编写一个函数，它接收一个矩阵作为输入参数，并打印矩阵中的一行随机行。
13. 编写一个函数，它接收一个计数作为输入参数，并以句子格式打印计数的值，如果计数值为 1，则读作 "It happened 1 time!"，如果计数值（x）大于 1，则读作 "It happened x times."。
14. 编写一个函数，它将打印温度转换的说明。该函数不接收任何输入参数；它仅打印。
15. 编写一个函数，它接收一个 x 向量、一个最小值和一个最大值，并从指定最小值到指定最大值绘制 sin(x)。
16. 编写一个函数，它提示用户输入整数 n 的值，并返回 n 的值。不向此函数传递输入参数。
17. 编写一个函数，它提示用户输入整数 n 的值，并返回从 1 到 n 的值向量。该函数应进行错误检查，以确保用户输入整数。不向此函数传递输入参数。
18. 编写一个脚本，它将：
    - 调用一个函数，提示用户输入以度为单位的角度。
    - 调用一个函数，计算并返回以弧度为单位的角度。（注意：\(\pi\) 弧度 = 180°。）
    - 调用一个函数，打印结果。
    还要编写所有函数。注意，此问题的解决方案涉及四个 M 文件：一个充当主程序（脚本），另外三个用于函数。





19. 修改练习18中的程序，使计算角度的函数成为打印函数的子函数。

20. 编写一个程序来计算并打印圆的面积和周长。完成此任务应包含一个脚本和三个函数（一个用于提示输入半径，一个用于计算面积和周长，一个用于打印）。

21. 当贷款利息按年复利计算时，需一次性支付的金额 $ 由 S = P (1 + i)^n 给出，其中 P 为投资本金，i 为利率，n 为年数。编写一个程序，绘制金额 S 随年份从 1 到 n 增加的变化图。主脚本将调用一个函数来提示用户输入年份（并进行错误检查，确保用户输入正整数）。然后脚本将调用一个函数来绘制第 1 年至第 n 年的 S。利率将使用 0.05，P 将使用 $10000。

22. 以下脚本 `printfn` 将循环执行：
- 调用一个函数来提示用户输入英尺长度。
- 调用一个函数将长度转换为英寸。
- 调用一个函数打印两者。

```matlab
for i = 1:3
    lenf = lenprompt();
    leni = convert_f_to_i(lenf);
    printlen(lenf, leni)
end
```

编写所有函数。

23. 编写一个程序，将长度换算图表写入文件。它将把英尺长度（从 1 到用户指定的整数）打印在第一列，并将对应的米长度（1 英尺 = 0.3048 米）打印在第二列。主脚本将调用一个函数来提示用户输入英尺的最大长度；该函数必须进行错误检查，以确保用户输入有效的正整数。然后脚本将调用一个函数将长度写入文件。

24. 对于底面为 n 边形、高为 h 的棱柱，体积 V 和表面积 A 由以下公式给出：

\( V = \frac{n}{4} h S^2 \cot \frac{\pi}{n} \)
\( A = \frac{n}{2} S^2 \cot \frac{\pi}{n} + nSh \)

其中 S 是多边形的边长。编写一个脚本，调用函数 `getprism` 来提示用户输入边数 n、高 h 和边长 S，并返回这三个值。然后它调用函数 `calc_v_a` 来计算并返回体积和表面积，最后调用函数 `printv_a` 来打印结果。MATLAB 中余切的内置函数是 `cot`。

25. 导体的电阻 R（单位：欧姆）由 R = E/I 给出，其中 E 是伏特中的电势，I 是安培中的电流。编写一个脚本，将：

- 调用一个函数来提示用户输入电势和电流。
- 调用一个函数来打印电阻；该函数将调用一个子函数来计算并返回电阻。
- 编写这些函数。

26. 瓦特中的功率由 P = EI 给出。修改练习 25 中的程序，以计算并打印电阻和功率。修改子函数，使其计算并返回这两个值。

27. 任意两点 (x1,y1) 和 (x2,y2) 之间的距离由以下公式给出：

distance = \sqrt{(x1 - x2)^2 + (y1 - y2)^2}

三角形的面积为：

area = \sqrt{s(s - a)*(s - b)*(s - c)}

其中 a、b 和 c 是三角形三边的长度，s 等于三边长度之和的一半。编写一个脚本，提示用户输入确定三角形的三个点的坐标（例如，每个点的 x 和 y 坐标）。然后脚本将计算并打印三角形的面积。它将调用一个函数来计算三角形的面积。该函数将调用一个子函数，用于计算任意两点形成的边的长度（即它们之间的距离）。

卫星导航系统已无处不在。基于空间的导航系统（如全球定位系统 GPS）可以将数据发送到手持个人设备。用于表示位置的坐标系以多种格式呈现这些数据：

28. 地理坐标系用于用纬度和经度值的组合表示地球上的任何位置。这些值是角度，可以写成十进制度数（DD）形式，或像时间一样写成度分秒（DMS）形式。例如，24.5° 等于 24°30'0"。编写一个脚本，提示用户输入 DD 形式的角度，并以句子格式打印相同角度的 DMS 形式。脚本应对无效用户输入进行错误检查。角度转换应通过在脚本中调用一个单独的函数来完成。运行脚本的示例如下：

```
>> DMSscript
Enter an angle in decimal degrees form: 24.5588
24.56 degrees is equivalent to 24 degrees, 33 minutes, 31.68 seconds
```

29. 编写一个程序，将温度转换图表写入文件。主脚本将：

- 调用一个函数来解释程序将做什么。
- 调用一个函数来提示用户输入华氏度的最低和最高温度，并返回这两个值。该函数检查以确保最低温度低于最高温度，如果不是，则调用一个子函数来交换这两个值。
- 调用一个函数将温度写入文件：一列为从最低到最高的华氏度温度，另一列为对应的摄氏度温度。转换公式为 C = (F - 32) * 5/9。

30. bar 是压力单位。聚乙烯水管按压力等级制造，这些等级指示管道在标准温度下能承受的水压（以 bar 为单位）。以下脚本 printpressures 打印一些常见的压力等级，以及等效的 atm（标准大气压）和 psi（每平方英寸磅）压力。换算关系为：

1 bar = 0.9869 atm = 14.504 psi

该脚本调用一个函数将 bar 转换为 atm 和 psi，并调用另一个函数打印结果。可以假设 bar 的值为整数。

`printpressures.m`

```matlab
% prints common water pipe pressure grades
commonbar = [4 6 10];
for bar = commonbar
    [atm, psi] = convertbar(bar);
    printpress(bar,atm,psi);
end
```

31. 以下脚本（名为 circscript.m）将循环 n 次来提示用户输入圆的周长（其中 n 是一个随机整数）。为了专注于程序中的函数，忽略了错误检查。对于每个周长，它调用一个函数来计算该圆的半径和面积，然后调用另一个函数打印这些值。公式为 r = c/(2π) 和 a = πr^2，其中 r 是半径，c 是周长，a 是面积。编写这两个函数。

`circscript.m`

```matlab
n = round(rand*4) + 1;
for i = 1:n
    circ = input('Enter the circumference of the circle: ');
    [rad area] = radarea(circ);
    disp(rad, area)
end
```

32. 编写一个脚本，询问用户选择他或她最喜欢的科学课程，并打印关于该课程的消息。它将调用一个函数来显示选择菜单（使用 menu 函数）；该函数将进行错误检查，以确保用户按下其中一个按钮。该函数将返回与用户选择对应的编号。然后脚本将打印一条消息。

33. 编写一个菜单驱动程序，将秒数转换为其他单位（分钟、小时等）。主脚本将循环，直到用户选择退出。在循环的每次迭代中，脚本将生成一个随机的秒数，调用一个函数来显示选项菜单，并打印转换后的时间。转换必须由单独的函数完成（例如，一个用于将秒转换为分钟）。所有用户输入都必须进行错误检查。

34. 编写一个菜单驱动程序来探究常数 \(\pi\)。参照探究常数 \(e\) 的程序来建模。圆周率（\(\pi\)）是圆周长与直径的比值。许多数学家已经找到了近似 \(\pi\) 的方法。例如，马钦公式为

\(\frac{\pi}{4} = 4 \arctan \left(\frac{1}{5}\right) - \arctan \left(\frac{1}{239}\right)\)

莱布尼茨发现 \(\pi\) 可以通过以下公式近似：

\(\pi = 4 - \frac{4}{3} + \frac{4}{5} - \frac{4}{7} + \frac{4}{9} - \frac{4}{11} + \dots\)

这称为级数求和。该级数中显示了七项。第一项是 4，第二项是 -4/3，第三项是 4/5，依此类推。例如，菜单驱动程序可能有以下选项：

- 打印马钦公式的结果。
- 打印使用莱布尼茨公式的近似值，允许用户指定要使用的项数。
- 打印使用莱布尼茨公式的近似值，循环直到找到一个"良好"的近似值。
- 退出程序。

35. 修改第 6.4.1 节中带有 **persistent** 变量 count 的函数 func2。不要让函数打印 count 的值，而应返回该值。

36. 编写一个函数 per2，它接收一个数字作为输入参数。该函数有一个 **persistent** 变量，用于累加传递给它的值。以下是该函数的前两次调用：

```
>> per2(4)
ans =
   4
```

```
>> per2(6)
ans =
  10
```

37. 以下程序的输出会是什么？思考一下，写下你的答案，然后输入以验证。

`testscope.m`

```matlab
answer = 5;
fprintf('Answer is %d\n', answer)
pracfn
pracfn
fprintf('Answer is %d\n', answer)
printstuff
fprintf('Answer is %d\n', answer)
```





```
pracfn.m
function pracfn
persistent count
if isempty(count)
    count = 0;
end
count = count + 1;
fprintf('This function has been called %d times.\n',count)
```

```
printstuff.m
function printstuff
answer = 33;
fprintf('Answer is %d\n',answer)
fprintf('Answer is %d\n',answer)
```

38. 假设存在一个矩阵变量 mat，如下示例所示：

```
mat =
4 2 4 3 2
1 3 1 0 5
2 4 4 0 2
```

以下 for 循环：

```
[ r c ] = size( mat ) ;
for i = 1:r
    sumprint( mat( i,: ) )
end
```

打印以下结果：

```
The sum is now 15
The sum is now 25
The sum is now 37
```

编写函数 sumprint。

# 字符串操作

| 关键术语 | | |
| :--- | :--- | :--- |
| 字符串 | 前导空格 | 字符串连接 |
| 子字符串 | 尾随空格 | 分隔符 |
| 控制字符 | 字符向量 | 标记 |
| 空白字符 | 空字符串 | |

- **目录**
- 7.1 创建字符串变量 .....215
- 7.2 字符串操作 .....218
- 7.3 字符串的“Is”函数 .....234
- 7.4 字符串与数字类型之间的转换 .....234

MATLAB® 软件中的 **字符串** 由任意数量的字符组成，并包含在单引号中。实际上，字符串是向量，其中每个元素都是一个单字符，这意味着我们已经看到的许多向量操作和函数都适用于字符串。

MATLAB 还拥有许多专门用于操作字符串的内置函数。在某些情况下，字符串包含数字，将字符串转换为数字或反之亦然很有用；MATLAB 也有相应的函数来完成此操作。

字符串有许多应用场景，即使在以数值为主的领域也是如此。例如，当数据文件由数字和字符的组合构成时，通常需要将文件中的每一行读取为字符串，将字符串拆分为若干部分，并将包含数字的部分转换为可用于计算的数值变量。本章将介绍为此所需的字符串操作技术，并在第 9 章中演示文件输入/输出的应用。

## 7.1 创建字符串变量

字符串由任意数量的字符组成（可能不包含任何字符）。以下是字符串示例：

```
''
'x'
'cat'
'Hello there'
'123'
```

子字符串是字符串的子集或部分。例如，'there' 是字符串 'Hello there' 中的一个子字符串。

字符包括字母、数字、标点符号、空白字符和控制字符。控制字符是不可打印但可完成特定任务的字符（例如，退格或制表符）。空白字符包括空格、制表符、换行符（将光标移至下一行）和回车符（将光标移至当前行开头）。前导空格是字符串开头的空格，例如 ' hello'，而尾随空格是字符串末尾的空格。

创建字符串变量有多种方法。一种是使用赋值语句：

```
>>> word = 'cat';
```

另一种方法是读取到字符串变量中。回顾一下，使用 input 函数读取到字符串变量时，必须包含第二个参数 's'：

```
>>> strvar = input('Enter a string: ', 's')
Enter a string: xyzabc
strvar =
xyzabc
```

如果用户输入了前导或尾随空格，这些空格将存储在字符串中。例如，在下面的情况中，用户输入了四个空格，然后输入了 'xyz'：

```
>>> s = input('Enter a string: ', 's')
Enter a string:  xyz
s =
xyz
```

### 7.1.1 作为向量的字符串

字符串被视为字符向量，换句话说，就是每个元素都是单个字符的向量，因此可以执行许多向量操作。例如，可以使用 length 函数查找字符串中的字符数量：

注意
空字符串（长度为 0）与仅包含一个空格的字符串（长度为 1）之间存在区别。

```
>>> length('cat')
ans =
3
```

```
>>> length(' ')
ans =
1
```

```
>> length('')
ans =
0
```

表达式可以引用单个元素（字符串中的一个字符）、字符串的子集或字符串的转置：

```
>> mystr = 'Hi'
>> mystr(1)
ans =
H
```

```
>> mystr'
ans =
H
i
```

```
>> sent = 'Hello there';
>> length(sent)
ans =
11
```

```
>> sent(4:8)
ans =
lo th
```

可以创建一个字符矩阵，其中每一行都包含字符串。它被创建为字符串的列向量，但最终结果是一个每个元素都是字符的矩阵：

```
>> wordmat = ['Hello'; 'Howdy']
wordmat =
Hello
Howdy
```

```
>> size(wordmat)
ans =
2   5
```

这创建了一个 2 x 5 的字符矩阵。

使用字符矩阵，可以引用单个元素（即一个字符）或单个行（即其中一个字符串）：

```
>> wordmat(2,4)
ans =
d
```

```
>> wordmat(1,:)
ans =
Hello
```

注意
字符串中的空格是字符串中的有效字符。

由于矩阵中的行必须始终具有相同的长度，较短的字符串必须用空格填充，以便所有字符串长度相同；否则将发生错误。

```
>> greetmat = ['Hello '; 'Goodbye']
??? Error using ==> vertcat
CAT arguments dimensions are not consistent.

>> greetmat = ['Hello ', 'Goodbye']
greetmat =
Hello
Goodbye
>> size(greetmat)
ans =
     2     7
```

### 练习 7.1

提示用户输入一个字符串，打印字符串的长度以及字符串中的最后一个字符。确保无论用户输入什么，此功能都能正常工作。

## 7.2 字符串操作

MATLAB 拥有许多用于处理字符串的内置函数。这里将描述一些执行最常见操作的字符串操作函数。

### 7.2.1 连接

字符串连接是指将字符串连接在一起。当然，由于字符串只是字符向量，连接向量的方法也适用于字符串。例如，要从两个字符串创建一个长字符串，可以将它们放在方括号中来连接：

```
>> first = 'Bird';
>> last = 'house';
>> [first last]
ans =
Birdhouse
```

函数 strcat 执行水平连接，即从输入创建一个更长的字符串。

```
>> first = 'Bird';
>> last = 'house';
>> strcat(first,last)
ans =
Birdhouse
```

然而，如果字符串中存在前导或尾随空格，这两种连接方法之间存在区别。使用方括号的方法会连接字符串，包括所有前导和尾随空格。

```
>> str1 = 'xxx ';
>> str2 = ' yyy';
>> [str1 str2]
ans =
xxx   yyy
>> length(ans)
ans =
12
```

然而，strcat 函数会在连接前从字符串中删除尾随空格（但不删除前导空格）。请注意，在这些示例中，str1 的尾随空格被删除，但 str2 的前导空格未被删除。

```
>> strcat(str1,str2)
ans =
xxx   yyy
>> length(ans)
ans =
9
>> strcat(str2,str1)
ans =
yyyxxx
>> length(ans)
ans =
9
```

函数 strcat 会执行垂直连接，即创建字符串的列向量（换句话说，就是字符矩阵）。

```
>> strvcat(first,last)
ans =
Bird
house
>> size(ans)
ans =
2   5
```

请注意，strvcat 会自动用额外的尾随空格填充，在此示例中是为了使两个字符串长度均为 5。

我们已经看到，char 函数可用于将 ASCII 码转换为字符，如下示例所示：

```
>> char(97)
ans =
a
```

char 函数也可用于创建字符矩阵。使用 char 函数创建矩阵时，它会根据需要自动在行内的字符串末尾填充空格，使它们长度相同，这与 strvcat 类似。

```
>> clear greetmat
>> greetmat = char('Hello', 'Goodbye')
greetmat =
Hello
Goodbye
>> size(greetmat)
ans =
2   7
```

### 练习 7.2

创建以下字符串变量：

```
v1 = 'Mechanical';
v2 = 'Engineering';
```

然后，获取每个字符串的长度。创建一个新变量 v3，它是 v2 的子集，仅存储 'Engineer'。创建一个由 v1 和 v2 的值分别占据不同行的矩阵。

### 7.2.2 创建自定义字符串

有几个内置函数可用于创建自定义字符串，包括 blanks 和 sprintf。

blanks 函数将创建一个由 n 个空格字符组成的字符串（这些空格有点难以看见!!）。但是，在 MATLAB 中，如果将鼠标移动到 ans 结果上以突出显示，就可以看到空格。

```
>> blanks(4)
ans =
```

```
>> length(ans)
ans =
4
```

此函数通常在连接字符串且希望中间插入若干空格时最有用。例如，这将在单词之间插入五个空格：



```matlab
>> [first blanks(5) last]
ans =
Bird       house
```

显示 blanks 函数的转置也可用于将光标向下移动。在命令行窗口中，它看起来像这样：

```matlab
>> disp([blanks(4) ''])

>>
```

在脚本或函数中，这很有用，可以在输出中创建空间，本质上相当于四次打印换行符。

sprintf 函数的工作方式与 fprintf 函数完全相同，但它不是打印输出，而是创建一个字符串。以下是几个示例，其中输出未被抑制，因此会显示字符串变量的值：

```matlab
>> sent1 = sprintf('The value of pi is %.2f', pi)
sent1 =
The value of pi is 3.14
```

```matlab
>> sent2 = sprintf('Some numbers: %5d, %2d', 33, 6)
sent2 =
Some numbers: 33, 6
```

```matlab
>> length(sent2)
ans =
23
```

另一方面，在以下示例中，赋值的输出被抑制，因此创建了包含随机整数的字符串并将其存储在字符串变量中。然后，一些感叹号被连接到该字符串。

```matlab
>> phrase = sprintf('A random integer is %d', ...
round(rand*5+5));
>> strcat(phrase, '!!!!')
ans =
A random integer is 7!!!!
```

fprintf 函数中可用的所有格式选项也都可以在 sprintf 函数中使用。

## 自定义字符串的应用：提示、标签、函数参数

sprintf 函数一个非常有用的应用是将数字包含在用于图表标题和轴标签的字符串中。例如，假设文件 expnoanddata.dat 存储一个实验编号，后跟实验数据。在此示例中，实验编号为“123”，其余文件包含实际数据。

123 4 4.5 6 2.5 7.2 4.6 5.3

以下脚本将加载这些数据并绘制它们，标题中包含实验编号。

```matlab
% plotexpo.m
% This script loads a file that stores an experiment number
% followed by the actual data. It plots the data and puts
% the experiment # in the plot title

load expnoanddata.dat
experNo = expnoanddata(1);
data = expnoanddata(2:end);
plot(data, 'ko')
xlabel('Sample #')
ylabel('Weight')
title(sprintf('Data from experiment %d', experNo))
```

该脚本将文件中的所有数字加载到一个行向量中。然后它将向量分开；将第一个元素（即实验编号）存储在变量 `experNo` 中，将向量的其余部分（从第二个元素到末尾）存储在变量 `data` 中。然后它绘制数据，使用 `sprintf` 创建标题，标题中包含实验编号，如图 7.1 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_234_0.png)

图 7.1 使用 sprintf 自定义图表标题

## 实践 7.3

在循环中，为文件编号 1 到 5 创建并打印文件名为 file1.dat、file2.dat 等的字符串。

## 快速问题！

我们如何在自定义 input 函数的提示中使用 sprintf 函数？

答案：例如，如果希望将字符串变量的内容打印在提示中，可以使用 sprintf。

```matlab
>> username = input('Please enter your name: ', 's');
Please enter your name: Bart
>> prompt = sprintf('%s, Enter your id #: ',username);
>> id_no = input(prompt)
Bart, Enter your id #: 177
id_no =
 177
```

在脚本或函数中实现此目的的另一种方法是：

```matlab
fprintf('%s, Enter your id #: ',username);
id_no = input(' ');
```

> 注意：sprintf 和 fprintf 函数的调用基本相同，区别在于 fprintf 会打印输出（因此 input 函数中不需要提示），而 sprintf 创建一个字符串，随后可由 input 函数显示。在这种情况下，使用 sprintf 似乎比使用 fprintf 然后在 input 中传入空字符串作为提示更简洁。

作为另一个示例，以下程序提示用户输入线段的端点 (x1, y1) 和 (x2, y2)，并计算线段的中点，即点 (xm, ym)。中点的坐标计算如下：

xm = 1/2(x1 + x2)   ym = 1/2(y1 + y2)

脚本 midpoint 调用函数 entercoords 分别提示用户输入两个端点的 x 和 y 坐标，调用函数 findmid 两次分别计算中点的 x 和 y 坐标，然后打印该中点。程序执行时，输出如下：

```matlab
>> midpoint
Enter the x coord of the first endpoint: 2
Enter the y coord of the first endpoint: 4
Enter the x coord of the second endpoint: 3
Enter the y coord of the second endpoint: 8
The midpoint is (2.5, 6.0)
```

在此示例中，单词 ‘first’ 或 ‘second’ 会被传递给 entercoords 函数，以便它可以在提示中使用传递的任何单词。展示了两种方法来自定义此提示：使用 sprintf 为提示创建字符串，以及使用 fprintf 然后传入空提示（仅为了展示差异，没有其他原因）。

```matlab
midpoint.m
% This program finds the midpoint of a line segment
[x1, y1] = entercoords('first');
[x2, y2] = entercoords('second');
midx = findmid(x1,x2);
midy = findmid(y1,y2);
fprintf('The midpoint is (%f, %f)\n',midx,midy)
```

```matlab
entercoords.m
function [xpt, ypt] = entercoords(word)
% entercoords reads in & returns the coordinates of
% the specified endpoint of a line segment
% Format: entercoords(word) where word is 'first'
% or 'second'
% Two different methods are used to customize the
% prompt to show the difference
fprintf('Enter the x coord of the %s endpoint: ', word)
xpt = input(' ');
prompt = sprintf('Enter the y coord of the %s endpoint: ', ...
word);
ypt = input(prompt);
end
```

```matlab
findmid.m
function mid = findmid(pt1,pt2)
% findmid calculates a coordinate (x or y) of the
% midpoint of a line segment
% Format: findmid(coord1, coord2)
mid = 0.5 * (pt1 + pt2);
end
```

### 7.2.3 删除空白字符

MATLAB 具有从字符串末尾删除尾随空格和/或从字符串开头删除前导空格的函数。

deblank 函数将删除字符串末尾的空格。例如，如果在字符矩阵中对某些字符串进行填充以使它们长度相同，则通常希望随后删除这些额外的空格，以便以原始形式使用字符串。

```matlab
>> names = char('Sue', 'Cathy', 'Xavier')
names =
Sue
Cathy
Xavier
>> name1 = names(1,:)
name1 =
Sue
>> length(name1)
ans =
6
>> name1 = deblank(name1);
>> length(name1)
ans =
3
```

> **注意**
> deblank 函数仅删除字符串末尾的空格，不删除开头的空格。

strtrim 函数将删除字符串开头和结尾的空格，但不删除字符串中间的空格。在以下示例中，开头的三个空格和结尾的四个空格被删除，但中间的两个空格未被删除。在命令行窗口中用鼠标选中结果将显示空格。

```matlab
>> strvar = [blanks(3) 'xx' blanks(2) 'yy' blanks(4)]
strvar =
xx yy
>> length(strvar)
ans =
13
>> strtrim(strvar)
ans =
xx yy
>> length(ans)
ans =
6
```

### 7.2.4 更改大小写

MATLAB 有两个函数可将字符串转换为全大写或全小写，分别称为 upper 和 lower。

```matlab
>> mystring = 'AbCDEfgh';
>> lower(mystring)
ans =
abcdefgh
```

```matlab
>> upper(ans)
ans =
ABCDEFGH
```

## 实践 7.4

假设这些表达式在命令行窗口中依次输入。思考一下，写下你认为的结果，然后通过实际输入来验证你的答案。

```matlab
wxyzstring = '123456789012345';
longstring = ' abc de f '

length(longstring)

shortstring = strtrim(longstring)

length(shortstring)

upper(shortstring)

news = sprintf('The first part is %s', ...
shortstring(1:3))
```

### 7.2.5 比较字符串

有几个函数用于比较字符串，如果字符串相等则返回逻辑真，否则返回逻辑假。函数 strcmp 按字符比较字符串。如果字符串完全相同（这也意味着它们必须长度相同），则返回逻辑真；如果字符串长度不同或任何对应字符不相同，则返回逻辑假。请注意，对于字符串，这些函数用于确定字符串是否相等，而不是使用相等运算符 ==。以下是这些比较的一些示例：

```matlab
>> word1 = 'cat',
>> word2 = 'car',
>> word3 = 'cathedral',
>> word4 = 'CAR',
>> strcmp(word1,word2)
ans =
0

>> strcmp(word1,word3)
ans =
0
```



```matlab
>> strcmp(word1, word1)
ans =
1
```

```matlab
>> strcmp(word2, word4)
ans =
0
```

函数 strncmp 仅比较字符串的前 n 个字符，其余部分被忽略。前两个参数是要比较的字符串，第三个参数是要比较的字符数（即 n 的值）。

```matlab
>> strncmp(word1, word3, 3)
ans =
1
```

```matlab
>> strncmp(word1, word3, 4)
ans =
0
```

### 快速问题！

如何比较字符串，同时忽略字符串中字符的大小写？
答案：请参见以下编程概念和高效方法。

### 编程概念

比较字符串时忽略大小写，可以通过将字符串中的所有字符转换为大写或小写来实现，例如，在 MATLAB 中使用 upper 或 lower 函数：

```matlab
>> strcmp(upper(word2), upper(word4))
ans =
1
```

注意
这些函数在 MATLAB 中用于测试字符串是否相等，而不是使用 == 运算符。

### 高效方法

函数 strcmpi 比较字符串，但忽略字符的大小写。

```matlab
>> strcmpi(word2, word4)
ans =
1
```

还有一个函数 strncmpi，它比较 n 个字符，同时忽略大小写。

### 7.2.6 查找、替换和分隔字符串

有函数可以查找和替换其他字符串中的字符串或字符串的一部分，也有函数可以将字符串分隔为子字符串。

函数 findstr 接受两个字符串作为输入参数。它在较长的字符串中查找较短字符串的所有出现位置，并返回出现位置的起始下标。使用 findstr 时字符串的顺序无关紧要；它总是在较长的字符串中查找较短的字符串，无论哪个是较长的。较短的字符串可以由一个字符或任意数量的字符组成。如果较短的字符串在较长的字符串中出现多次，findstr 返回一个包含所有索引的向量。请注意，返回的是较短字符串起始位置的索引。

```matlab
>> findstr('abcde', 'd')
ans =
 4

>> findstr('d', 'abcde')
ans =
 4

>> findstr('abcde', 'bc')
ans =
 2

>> findstr('abcdeabcde', 'd')
ans =
 4  9
```

函数 strfind 基本上做同样的事情，只不过参数的顺序会产生影响。其一般形式为 strfind(string, substring)；它在字符串中查找子字符串的所有出现位置，并返回下标。

```matlab
>> strfind('abcdeabcde', 'e')
ans =
 5  10
```

对于 strfind 和 findstr，如果没有出现位置，则返回空向量。

```matlab
>> strfind('abcdeabcde', 'ef')
ans =
 []
```

### 快速问题！

如何查找字符串中有多少个空格（例如 'how are you?'）？

答案：strfind 函数会为字符串中子字符串的每次出现返回一个索引，因此结果是一个索引向量。该索引向量的长度即为出现次数。例如，以下代码查找变量 phrase 中的空格数量：

```matlab
>> phrase = 'Hello, and how are you doing?';
>> length(strfind(phrase,' '))
ans =
     5
```

如果希望先去除任何前导和尾随空格（以防有的话），则应先使用 strtrim 函数。

```matlab
>> phrase = ' Well, hello there! ';
>> length(strfind(strtrim(phrase),' '))
ans =
     2
```

让我们扩展一下，编写一个脚本，创建一个由短语组成的字符串向量。输出不被抑制，以便在执行脚本时可以看到字符串。它遍历此向量，并将每个字符串传递给函数 countblanks。该函数计算字符串中的空格数量，不包括任何前导或尾随空格。

```matlab
phraseblanks.m

% This script creates a column vector of phrases
% It loops to call a function to count the number
% of blanks in each one and prints that

phrasemat = char('Hello and how are you', ...
    'Hi there everyone!', 'How is it going?', 'Whazzup?')
[r c] = size(phrasemat);

for i = 1:r
    % Pass each row (each string) to countblanks function
    howmany = countblanks(phrasemat(i,:));
    fprintf('Phrase %d had %d blanks\n',i,howmany)
end
```

```matlab
countblanks.m

function num = countblanks(phrase)
% countblanks returns the # of blanks in a trimmed string
% Format: countblanks(string)

num = length(strfind(strtrim(phrase), ' '));
end
```

例如，运行此脚本的结果如下：

```matlab
phrasemat =
Hello and how are you
Hi there everyone!
How is it going?
Whazzup?
Phrase 1 had 4 blanks
Phrase 2 had 2 blanks
Phrase 3 had 3 blanks
Phrase 4 had 0 blanks
```

函数 strrep 查找字符串中子字符串的所有出现位置，并将它们替换为新的子字符串。参数的顺序很重要。格式为

```matlab
strrep (string, oldsubstring, newsubstring)
```

以下示例将子字符串 'e' 的所有出现位置替换为子字符串 'x'：

```matlab
>> strrep ('abcdeabcde', 'e', 'x')
ans =
abcdxabcdx
```

所有字符串可以是任意长度，旧子字符串和新子字符串的长度不必相同。

除了查找和替换字符串的函数之外，还有一个函数可以将字符串分隔为两个子字符串。strtok 函数将字符串分成两部分；它可以以多种方式调用。该函数接收一个字符串作为输入参数。它查找第一个分隔符，即字符串中充当分隔符的字符或一组字符。

默认情况下，分隔符是任何空白字符。该函数返回一个标记，即字符串的开头部分，直到（但不包括）第一个分隔符。它还返回字符串的其余部分，其中包括分隔符。将返回值赋给两个变量的向量可以同时捕获这两部分。格式为

```matlab
[ token rest ] = strtok (string)
```

其中 token 和 rest 是变量名。例如，

```matlab
>> sentence1 = 'Hello there';
>> [word rest] = strtok (sentence1)
word =
Hello
rest =
there
>> length (word)
ans =
5
```

```matlab
>> length(rest)
ans =
6
```

请注意，字符串的其余部分包括空白分隔符。

默认情况下，标记的分隔符是空白字符（这意味着标记定义为空白字符之前的所有内容），但也可以定义备用分隔符。格式

```matlab
[ token rest ] = strtok(string, delimiters)
```

返回一个标记，即字符串的开头部分，直到分隔符字符串中包含的第一个字符，以及字符串的其余部分。在以下示例中，分隔符是字符 'l'。

```matlab
>> [word rest] = strtok(sentence1,'l')
word =
He
rest =
llo there
```

无论是默认空白还是指定的分隔符，前导分隔符字符都会被忽略。例如，此处忽略了前导空格：

```matlab
>> [firstpart lastpart] = strtok(' materials science')
firstpart =
materials
lastpart =
science
```

### 快速问题！

你认为如果分隔符不在字符串中，strtok 会返回什么？

答案：返回的第一个结果将是整个字符串，第二个结果将是空字符串。

```matlab
>> [first rest] = strtok('ABCDE')
```

```matlab
first =
ABCDE
rest =
Empty string: 1x0 char
```

### 练习 7.5

考虑以下表达式和语句序列将返回什么，然后将它们输入 MATLAB 以验证结果。

```matlab
strcmp('hello', 'height')
strcmp('hello', 'height',2)
```

```matlab
strncmpi('yes', 'YES', 1)
name = "Smith, Carly";
ind = findstr(name, ',');
first = name(1:ind-1)
last = name(ind+2:end)
[f rest] = strtok(name, ',')
l = rest(3:end)
```

### 快速问题！

函数 date 将当前日期作为字符串返回（例如，07-Feb-2011）。我们如何编写一个函数，将日期、月份和年份作为单独的输出参数返回？

答案：我们可以使用 strrep 将 '-' 字符替换为空格，然后使用 strtok 以空格作为默认分隔符来拆分字符串（两次），或者更简单地，我们可以直接使用 strtok 并将 '-' 字符指定为分隔符。

```matlab
separatedate.m
function [today, todaymo, todayyr] = separatedate
% separatedate separates the current date into day,
% month, and year
% Format: separatedate or separatedate()
[today rest] = strtok(date, '-');
[todaymo todayyr] = strtok(rest, '-');
todayyr = todayyr(2:end);
end
```

由于我们需要将字符串分隔为三部分，因此需要使用 strtok 函数两次。第一次使用 strtok 将字符串分隔为 '07' 和 'Feb-2011'。然后，再次使用 strtok 将第二个字符串分隔为 'Feb' 和 '2011'（由于前导分隔符被忽略，第二个 '-' 在 'Feb-2011' 中被识别为分隔符）。最后，我们需要从字符串 '2011' 中删除 '-'；这可以通过从第二个字符索引到字符串末尾来完成。

注意：没有输入参数传递给 separatedate 函数；相反，date 函数将当前日期作为字符串返回。还要注意，所有三个输出参数都是字符串。

调用此函数的示例如下：

```matlab
>> [d m y] = separatedate
d =
07
m =
Feb
y =
2011
```




### 7.2.7 对字符串求值

函数 eval 用于对字符串求值。如果字符串包含对某个函数的调用，则会执行该函数调用。例如，在下面的示例中，字符串 plot(x) 被求值为对 plot 函数的调用，并生成图 7.2 所示的图表。

```
>> x = [2 6 8 3];
>> eval('plot(x)')
```

如果用户输入了要使用的图表类型名称，这将很有用。在此示例中，用户选择用于某些测验成绩的图表类型。用户输入的字符串（在此例中为 'bar'）与字符串 ('x') 连接，以创建字符串 'bar(x)'；然后将其求值为对 bar 函数的调用，如图 7.3 所示。图表类型的名称也用于标题中。

```
>> x = [9 7 10 9];
>> whattype = input('What type of plot?: ', 's');
What type of plot?: bar
What type of plot?: bar
>> eval([whattype '(x)'])
>> title(whattype)
>> xlabel('Student #')
>> ylabel('Quiz Grade')
```

### 实践 7.6

创建一个 x 向量。提示用户输入 'sin'、'cos' 或 'tan'，并创建包含该函数作用于 x 的字符串（例如 sin(x) 或 cos(x)）。使用 eval 根据指定函数创建 y 向量。

![](img/bc8d48fdf2085fada03ec857f02d9145_245_0.png)

图 7.2 传递给 eval 函数的图表类型

![](img/bc8d48fdf2085fada03ec857f02d9145_245_1.png)

图 7.3 用户输入的图表类型

## 7.3 字符串的“IS”函数

字符串有几个“is”函数，它们返回逻辑真或假。函数 isletter 如果字符串中的每个字符都是字母表中的字母，则返回逻辑真。函数 isspace 如果字符是空白字符，则返回逻辑真。如果将字符串传递给这些函数，它们将对每个元素（换句话说，每个字符）返回逻辑真或假。

```
>> isletter('EK127')
ans =
 1 1 0 0 0
>> isspace('a b')
ans =
 0 1 0 0
```

如果向量参数是字符向量（换句话说，是字符串），函数 ischar 将返回逻辑真；否则返回逻辑假。

```
>> vec = 'EK127';
>> ischar(vec)
ans =
 1
>> vec = 3:5;
>> ischar(vec)
ans =
 0
```

## 7.4 字符串与数字类型之间的转换

MATLAB 有几个函数可将数字转换为字符串，其中每个字符元素是一个单独的数字，反之亦然。

要将数字转换为字符串，MATLAB 提供了用于整数的函数 int2str 和用于实数的函数 num2str（num2str 也适用于整数）。例如，函数 int2str 将整数 4 转换为字符串 4。

```
>> num = 38;
num =
 38
>> s1 = int2str(num)
s1 =
 38
>> length(num)
ans =
 1
```

```
>> length(s1)
ans =
2
```

变量 num 是一个存储一个数字的标量，而 s1 是一个存储两个字符（3 和 8）的字符串。尽管前两个赋值的结果都是 "38"，但请注意，命令行窗口中数字和字符串的缩进不同。

用于转换实数的函数 num2str 可以以多种方式调用。如果只将实数传递给 num2str 函数，它将创建一个带有四位小数的字符串，这是 MATLAB 显示实数的默认值。也可以指定精度（即位数），还可以传递格式字符串，如下所示：

```
>> str2 = num2str(3.456789)
str2 =
3.4568
```

```
>> length(str2)
ans =
6
```

```
>> str3 = num2str(3.456789,3)
str3 =
3.46
```

```
>> str = num2str(3.456789, '%6.2f')
str =
3.46
```

请注意，在最后一个示例中，MATLAB 删除了字符串中的前导空格。

函数 str2num 执行相反的操作；它获取存储数字的字符串并将其转换为 double 类型：

```
>> num = str2num('123.456')
num =
123.4560
```

如果存在一个由空格分隔的数字的字符串，str2num 函数将把它转换为一个数字向量（默认类型为 double）。例如，

```
>> mystr = '66 2 111',
>> numvec = str2num(mystr)
numvec =
66 2 111
```

注意：这些与 char 和 double 等函数不同，后者用于在字符与 ASCII 等效值之间相互转换。

```
>> sum(numvec)
ans =
179
```

### 实践 7.7

思考以下表达式和语句序列将返回什么，然后将它们输入 MATLAB 以验证您的结果。

```
isletter('?')
isspace('Oh no!')
str = '12 33';
ischar(str)
v = str2num(str)
ischar(v)
sum(v)
num = 234;
size(num)
num = int2str(num);
size(num)
```

### 快速问题！

假设我们有一个字符串，由一个角度后跟 d（表示角度）或 r（表示弧度）组成。例如，它可能是用户输入的字符串。

```
degrad = input('Enter angle and d/r: ', 's');
```

```
Enter angle and d/r: 54r
```

我们如何将此字符串分离为角度和字符，然后根据需要使用 sin 或 sind 获取该角度的正弦值（sin 用于弧度，sind 用于角度）？

**答案：** 首先，我们可以将此字符串分为两部分：

```
>> angle = degrad(1:end-1)
angle =
54
```

```
>> dorr = degrad(end)
dorr =
r
```

然后，使用 if-else 语句，我们将根据变量 dorr 的值决定使用 sin 还是 sind 函数。假设该值为 'r'，因此我们想要使用 sin。

变量 angle 是一个字符串，因此以下方法行不通：

```
>> sin(angle)
??? Function 'sin' is not defined for values
of class 'char'.
>>
```

### 快速问题—续

相反，我们可以使用 str2num 将字符串转换为数字，或者使用连接来创建字符串 'sin(54)'（或变量 angle 的任何值）并将其传递给 eval 函数。

```
-0.5588
>> sin(str2num(angle))
ans = -0.5588
```

完成此任务的完整脚本如下所示的代码框中所示。

```
% Prompt the user for angle and 'd' for degrees
% or 'r' for radians; print the sine of the angle

% Read in the response as a string and then
% separate the angle and character
degrad = input('Enter angle and d/r: ', 's');
angle = degrad(1:end-1);
dorr = degrad(end);

% Error-check to make sure that user enters 'd' or 'r'
while dorr ~= 'd' && dorr ~= 'r'
    disp ('Error! Enter d or r with the angle.')
    degrad = input('Enter angle and d/r: ', 's');
    angle = degrad(1:end-1);
    dorr = degrad(end);
end

% Convert angle to number
anglenum = str2num(angle);
fprintf('The sine of %1.f ', anglenum)
% Choose sin or sind function
if dorr == 'd'
    fprintf('degrees is %3.f\n', sind(anglenum))
else
    fprintf('radians is %3.f\n', sin(anglenum))
end
```

```
>> angleDorR
Enter angle and d/r: 3.1r
The sine of 3.1 radians is 0.042.
```

```
>> angleDorR
Enter angle and d/r: 53t
Error: Enter d or r with the angle.
Enter angle and d/r: 53d
The sine of 53.0 degrees is 0.799.
```

## 摘要

### 常见陷阱

- 将参数传递给 strfind 时顺序错误（strfind 中顺序很重要，但 findstr 中不重要）。
- 混淆 sprintf 和 fprintf。语法相同，但 sprintf 创建字符串，而 fprintf 打印。
- 尝试创建长度不一的字符串向量（最简单的方法是使用 strvcat 或 char，它们会自动用额外空格填充）。
- 使用 strtok 时忘记返回的第二个参数（字符串的“其余部分”）包含分隔符。
- 将字符串拆分为片段时，忘记将字符串中的数字转换为可用于计算的实际数字。

### 编程风格指南

- 在使用前修剪存储在矩阵中的字符串的尾随空格。
- 确保使用正确的字符串比较函数；例如，如果希望忽略大小写，请使用 strcmpi。

| strcat | strcmp | date |
| strvcat | strncmp | eval |
| blanks | strcmpi | isspace |
| sprintf | strncmpi | ischar |
| deblank | findstr | int2str |
| strtrim | strfind | num2str |
| upper | strtok | str2num |
| lower | strrep | |

## 练习

- 1. 编写一个函数，接收名称和部门作为独立字符串，并创建并返回一个代码，该代码由名称的前两个字母和部门的后两个字母组成。代码应为大写字母。例如，
  >> namedept('Robert', 'Mechanical')
  ans =
  ROAL
- 2. 编写一个函数，生成两个随机整数，每个在 10 到 30 的范围内。然后它将返回一个由这两个整数连接而成的字符串；例如，如果随机整数是 11 和 29，则返回的字符串将是 '1129'。
- 3. 编写一个函数 ranlowlet，返回字母表中的一个随机小写字母。不要内置任何字符的 ASCII 等效值；相反，使用内置函数来确定它们（例如，您可能知道 'a' 的 ASCII 等效值是 97，但不要

不要在函数中使用 97；改用一个内置函数来返回该值)。

```
>> let = randomlet
let
a
>> fprintf('The random letter is %c\n', randomlet)
The random letter is y
```

- 4. 编写一个函数，分别提示用户输入名和姓，并创建并返回形式为 'last, first' 的字符串。

- 5. 编写一个函数，分别提示用户输入文件名和扩展名，并创建并返回形式为 'filename.ext' 的字符串。

- 6. 编写一个脚本，在循环中提示用户输入四个课程编号。每个编号都是长度为 5 的字符串，形式为 'CS101'。这些字符串将存储在字符矩阵中。

- 7. 以下脚本调用函数 getstr，该函数提示用户输入一个字符串，并进行错误检查，直到用户输入内容（如果用户直接按回车键而不输入任何其他字符，就会发生错误）。然后脚本打印字符串的长度。编写 getstr 函数。

```
thestring = getstr();
fprintf('Thank you, your string is %d characters long\n', ...
        length(thestring))
```

- 8. 编写一个函数，接收一个输入参数，即整数 n。该函数将提示用户输入 1 到 n 之间的数字（提示中应打印 n 的实际值）并返回用户输入。该函数应进行错误检查，以确保用户输入在正确范围内。

- 9. 编写一个脚本，创建 x 和 y 向量。然后，它将询问用户颜色（红色、蓝色或绿色）和绘图样式（圆点或星号）。接着，它将创建一个包含颜色和绘图样式的字符串 pstr，以便对 plot 函数的调用为 plot(x,y,pstr)。例如，如果用户输入 "blue" 和 star (*)，则变量 pstr 将包含 'b*'。

- 10. 编写一个脚本，生成一个随机整数，询问用户字段宽度，并按指定宽度打印该随机整数。脚本将使用 sprintf 创建类似 'The is %4d\n' 的字符串（例如，如果用户输入 4 作为字段宽度），然后将其传递给 fprintf 函数。要打印（或使用 sprintf 创建字符串）% 或 \ 字符，必须连续出现两个。

- 11. 当向 blanks 函数传递 0 时，它返回什么？负数呢？编写一个函数 myblanks，其功能与 blanks 函数完全相同。以下是调用示例：

```
>> fprintf('Here is the result: %s\n', myblanks(0))
```

这里是结果！：

```
>> fprintf('Here is the result: %s\n', myblanks(7))
Here is the result: 
```

- 12. 编写一个函数，接收两个字符串作为输入参数，并返回一个字符矩阵，其中两个字符串分别位于不同的行。不要使用 char 函数来完成此操作，而是根据需要用额外空格填充，并使用方括号创建矩阵。

- 13. 用于给图表的 x 轴和 y 轴以及标题加标签的函数期望字符串参数。这些参数可以是字符串变量。编写一个脚本，提示用户输入一个整数 n，创建一个包含 1 到 n 整数值的 x 向量，一个为 x^2 的 y 向量，然后绘制图表，标题为 'x^2 with n values'，其中 n 为标题中实际显示的数值。

- 14. 在循环中加载名为 file1.dat、file2.dat 等的文件。为此，请先在当前文件夹中仅创建这两个同名文件进行测试。

- 15. 编写一个函数，接收两个输入参数：一个是字符串列向量的字符矩阵，另一个是一个字符串。它将循环在字符矩阵中查找该字符串。如果在字符矩阵中找到该字符串，函数将返回其所在的行号；否则返回空向量。

- 16. 如果传递给 strfind 或 findstr 的字符串长度相同，可能返回的只有哪两种结果？

- 17. 在脚本或命令行窗口中，创建一个字符串变量，存储数字由字符 'x' 分隔的字符串，例如 '12x3x45x2'。创建一个数字向量，然后求和（例如，对于给定的示例，结果为 62，但解法应具有通用性）。

- 18. 汇编语言指令通常以表示运算符的单词开头，然后是用逗号分隔的操作数。例如，字符串 'ADD n,m' 是一条执行 n + m 的指令。编写一个名为 assembly_add 的函数，接收这种形式的字符串并返回 n + m 的和。例如，

```
>> assembly_add('ADD 10,11')
ans =
21
```

- 19. 在密码学中，预期消息有时由字符串中每个单词的首字母组成。编写一个名为 crypt 的函数，接收加密消息字符串并返回消息。

```
>> estring = 'The early songbird tweets';
>> m = crypt(estring)
m
Test
```

- 20. 编写函数 char 和 double，可以移位字符。例如，可以通过从字符代码中减去 32 来将小写转换为大写：

```
>> orig = 'ape';
>> new = char(double(orig)-32)
new =
APE
```

```
>> char(double(new)+32)
ans =
ape
```

我们通过更改字符代码对一个字符串进行了“加密”。找出原始字符串。尝试添加和减去不同的值（在循环中执行此操作），直到解密它：

```
JmkyvIh$mx$xay$x} ixC
```

- 21. 编写一个函数 rid_multiple_blanks，接收一个字符串作为输入参数。该字符串包含一个句子，其中一些单词之间有多个空格。该函数将返回单词之间仅有一个空格的字符串。例如，

```
>> mystr = 'Hello and how are you?';
>> rid_multiple_blanks(mystr)
ans =
Hello and how are you?
```

- 22. 名为 mysent 的句子变量（仅是一个字符串变量）中的单词由右斜杠 (/) 而不是空格分隔。例如，mysent 可能具有以下值：

> 'This/is/not/quite/right'

编写一个函数 slashtoblank，接收这种形式的字符串并返回一个字符串，其中单词由空格分隔。这应具有通用性，无论参数值如何均可工作。该函数中不允许使用循环；必须使用内置字符串函数。

```
>> mysent = 'This/is/not/quite/right';
>> newsent = slashtoblank(mysent)
newsent =
This is not quite right
```

- 23. 创建以下两个变量：

```
>> var1 = 123;
>> var2 = '123';
```

然后，向每个变量加 1。有什么区别？

- 24. 文件名应采用 filename.ext 的形式。编写一个函数，判断字符串是否为“文件名 + 点 + 三字符扩展名”的形式。如果是，函数返回逻辑真 1；否则返回逻辑假 0。

- 25. 内置 clock 函数返回一个包含六个元素的向量，分别表示年、月、日、小时、分钟和秒。前五个元素是整数，最后一个是双精度值，但使用 fix 调用它会将所有元素转换为整数。内置 date 函数以字符串形式返回日、月和年。例如：

```
>> fix(clock)
ans =
  2011    4   25   14   25   49
```

```
>> date
ans =
25-Apr-2011
```

编写一个脚本，调用这两个内置函数，然后比较结果以确保年份相同。脚本需要将其中一个从字符串转换为数字，或将另一个从数字转换为字符串以进行比较。

- 26. 了解如何将整数向量传递给 int2str 或将实数传递给 num2str。

- 27. 编写一个函数 wordscramble，接收一个字符串中的单词作为输入参数。它将随机打乱字母并返回结果。以下是调用该函数的示例：

```
>> wordscramble('fantastic')
ans =
saftntcait
>> sc = wordscramble('hello')
sc =
hleol
```

- 28. 两个变量存储由字母、空格和数字组成的字符串（形式为 'R 14.3'）。编写一个脚本来初始化两个这样的变量。然后，使用字符串操作函数从字符串中提取数字并将它们相加。

- 29. 编写一个脚本，首先初始化一个字符串变量，以 'x 3.1 y 6.4' 的形式存储点的 x 和 y 坐标。然后，使用字符串操作函数提取坐标并绘制它们。




30. 将练习 29 中的脚本修改得更通用一些：字符串可以按任意顺序存储坐标，例如，它可以存储 'y 6.4 x 3.1'。

31. 编写一个温度转换器脚本。脚本提示用户输入华氏温度，然后使用菜单函数让用户选择是将温度转换为摄氏温度还是开尔文温度。用户的温度应显示在菜单标题中。然后脚本将打印转换后的温度。转换公式为 C = (F – 32) * 5/9 和 K = C + 273.15。

32. 编写一个名为 readthem 的函数，提示用户输入一个由紧跟在数字后面的字母组成的字符串。该函数进行错误检查，以确保字符串的第一部分确实是数字，并且最后一个字符确实是字母表中的一个字母。该函数将数字和字母作为单独的输出参数返回。注意：如果字符串 'S' 不是数字，str2num(S) 将返回空向量。调用该函数的示例如下：

```
>> [num let] = readthem
Please enter a number immediately followed
by a letter of the alphabet
Enter a # and a letter: 3.34
Error: Enter a # and a letter: xyz4.5t
Error: Enter a # and a letter: 3.21f

num =
3.2100

let =
f
```

33. 假设你有以下函数，且该函数尚未被调用。

```
strfunc.m
function mystrfunc(instr)
persistent mystr
if isempty(mystr)
mystr = ' ';
end
mystr = strcat(instr,mystr);
fprintf('The string is \n%s\n',mystr)
end
```

以下连续表达式的结果是什么？

```
strfunc('hi')
strfunc('hello')
```

34. 用文字说明以下函数的功能（不是逐步说明，而是最终结果是什么）。

```
function out = dostr(inp)
persistent str
[w r] = strtok(inp);
str = strcat(str,w);
out = strcat(str,r);
end
```

35. 将第 4 章，练习 19 中描述的 beautymath 脚本编写为字符串问题。

# 数据结构：单元数组和结构体

- 数据结构
- 单元数组
- 结构体
- 字段
- 数据库
- 记录
- 内容索引
- 单元索引
- 逗号分隔列表
- 结构体向量
- 嵌套结构体

| 节 | 页码 |
|------|------|
| 8.1. 单元数组 | 246 |
| 8.2. 结构体 | 252 |

数据结构是存储多个值的变量。要使在变量中存储多个值有意义，这些值应当以某种方式在逻辑上相关。有多种不同类型的数据结构。我们已经使用过一种，即数组（例如，向量和矩阵）。数组是一种数据结构，其中所有值在逻辑上相关，因为它们属于同一类型，并在某种意义上表示“同一事物”。到目前为止，我们使用过的向量和矩阵都是如此。当我们希望能够遍历它们（或本质上使用向量化代码为我们完成此操作）时，我们会使用向量和矩阵。

单元数组是一种存储不同类型值的数据结构。单元数组可以是向量或矩阵；不同的值被称为数组的元素。单元数组的一个非常常见用途是存储长度不同的字符串。单元数组实际上存储指向存储数据的指针。

结构体是将逻辑上相关但并非同一事物且不一定是同一类型的值分组在一起的数据结构。不同的值存储在结构体的独立字段中。

结构体的一种用途是建立信息**数据库**的。例如，教授可能希望为班级中的每个学生存储学生姓名、大学 ID 号、所有作业和测验的成绩等等。在许多编程语言和数据库程序中，术语是：在数据库文件中，每个学生会有一条信息**记录**；每条独立的信息（姓名、测验 1 分数等）将被称为记录的一个**字段**。在 MATLAB® 软件中，这些记录称为结构体。

单元数组和结构体都可以用于在单个变量中存储不同类型的值。两者的主要区别在于，单元数组是索引的，因此可以与循环或向量化代码一起使用。而结构体则不是索引的；值是使用字段名称来引用的，这可能比索引更容易记忆。

## 8.1 单元数组

MATLAB 具有一种在许多编程语言中找不到的数据结构类型，即**单元数组**。MATLAB 中的单元数组是一个数组，但与我们迄今使用过的向量和矩阵不同，单元数组中的元素是可以存储不同类型值的单元。

### 8.1.1 创建单元数组

有多种方法可以创建单元数组。例如，我们将创建一个单元数组，其中一个元素存储整数，一个元素存储字符数组，一个元素存储向量，一个元素存储字符串。就像我们迄今看到的数组一样，这可以是一个 \( 1 \times 4 \) 行向量、一个 \( 4 \times 1 \) 列向量或一个 \( 2 \times 2 \) 矩阵。创建向量和矩阵的语法与之前相同。行内的值由空格或逗号分隔，行由分号分隔。但是，对于单元数组，使用花括号而不是方括号。例如，以下创建一个包含四种值类型的行向量单元数组：

```
>> cellrowvec = {23, 'a', 1:2:9, 'hello'}
cellrowvec =
[23] 'a' [1 x 5 double] 'hello'
```

要创建列向量单元数组，值由分号分隔：

```
>> cellcolvec = {23; 'a'; 1:2:9; 'hello'}
cellcolvec =
'a'
[1 x 5 double]
'hello'
```

此方法创建一个 2 x 2 单元数组矩阵：

```
>> cellmat = {23 'a'; 1:2:9 'hello'}
cellmat =
  [ 23]    'a'
  [1x 5 double]    'hello'
```

创建单元数组的另一种方法是简单地将值分配给特定的数组元素，并逐个元素构建。但是，如前所述，逐个元素扩展数组是一种非常低效且耗时的方法。

如果事先知道大小，预分配数组要高效得多。对于单元数组，这是使用 cell 函数完成的。例如，要将变量 mycellmat 预分配为 2 x 2 单元数组，可以按以下方式调用 cell 函数：

```
>> mycellmat = cell(2,2)
mycellmat =
  []    []
  []    []
```

请注意，这是一个函数调用，因此函数的参数在括号中；创建了一个所有元素均为空向量的矩阵。然后，每个元素都可以替换为所需的值。如何引用每个元素以完成此操作将在下一部分说明。

### 8.1.2 引用和显示单元数组元素及属性

就像我们迄今看到的其他向量一样，我们可以引用单元数组的单个元素。但是，对于单元数组，有两种不同的方法来做到这一点。单元数组中的元素是单元。这些单元可以包含不同类型的值。使用单元数组时，您可以引用单元，也可以引用单元的内容。

对下标使用花括号将引用单元的内容；这称为内容索引。例如，这引用单元数组 cellrowvec 中第二个元素的内容；ans 的类型将为 char：

```
>> cellrowvec{2}
ans =
a
```

行和列下标用于引用矩阵中元素的内容（同样使用花括号）：

```
>> cellmat{1,1}
ans =
23
```

可以将值分配给单元数组元素。例如，在前一节中预分配变量 mycellmat 之后，可以初始化元素：

```
>> mycellmat{1,1} = 23
mycellmat =
  [23]  []
  []    []
```

对下标使用括号引用单元；这称为单元索引。例如，这引用单元数组 cellrowvec 中的第二个单元；ans 将是一个 1 x 1 单元数组：

```
>> cellcolvec(2)
ans =
 'a'
```

当单元数组的元素本身是一个数据结构时，显示单元时只显示元素的类型。例如，在前面的单元数组中，向量仅显示为 "1 x 5 double"（这是单元数组的高级视图）。这就是使用单元索引时会显示的内容；内容索引将显示其内容：

```
>> cellmat(2,1)
ans =
 [1x5 double]
```

```
>> cellmat{2,1}
ans =
  1   3   5   7   9
```

由于此元素是一个向量，使用括号来引用其元素。例如，前面向量的第四个元素是：

```
>> cellmat{2,1}(4)
ans =
  7
```

请注意，单元数组的索引在花括号中给出，然后使用括号来引用向量的元素。

还可以引用单元数组的子集，例如：

```
>> cellcolvec{2:3}
ans =
  a
```

```
ans =
  1   3   5   7   9
```

但是请注意，MATLAB 将 cellcolvec{2} 存储在默认变量 ans 中，然后用 cellcolvec{3} 的值替换了它。使用内容索引将返回



将它们作为逗号分隔的列表。然而，它们可以通过在赋值语句左侧使用变量向量，存储在两个独立的变量中：

```matlab
>> [c1 c2] = cellcolvec(2:3)
c1 =

a

c2 =
 1   3   5   7   9
```

使用元胞索引，这两个单元格将被放入一个新的元胞数组中（在此例中，存储在 ans 中）：

```matlab
>> cellcolvec(2:3)
ans =

'a'

[1x5 double]
```

显示元胞数组有多种方法。celldisp 函数显示元胞数组中所有元素的内容：

```matlab
>> celldisp(cellrowvec)
cellrowvec{1} =

23
```

```matlab
cellrowvec(2) =

a
```

```matlab
cellrowvec(3) =

 1   3   5   7   9
```

```matlab
cellrowvec(4) =

hello
```

cellplot 函数将元胞数组的图形显示放入 Figure 窗口；不过，它是一个高级视图，基本上只是显示与键入变量名相同的信息（例如，它不会显示前一个示例中向量的内容）。换句话说，它显示的是单元格，而不是它们的内容。

我们之前看到的许多数组函数和操作也适用于元胞数组。例如，以下是一些与维度相关的操作：

```matlab
>> length(cellrowvec)
ans =

 4
```

```matlab
>> size(cellcolvec)
ans =

 4   1
```

```matlab
>> cellrowvec(end)
ans =
hello
```

要从向量元胞数组中删除一个元素，请使用元胞索引：

```matlab
>> cellrowvec
mycell =
[23]    'a'    [1x5 double]    'hello'
```

```matlab
>> length(cellrowvec)
ans =
     4
```

```matlab
>> cellrowvec(2) = []
cellrowvec =
[23]    [1x5 double]    'hello'
```

```matlab
>> length(cellrowvec)
ans =
     3
```

对于矩阵，可以使用元胞索引删除整行或整列：

```matlab
>> cellmat
mycellmat =
[23]    'a'
[1x5 double]    'hello'
```

```matlab
>> cellmat(1,:) = []
mycellmat =
[1x5 double]    'hello'
```

### 8.1.3 在元胞数组中存储字符串

元胞数组的一个良好应用是存储长度不同的字符串。由于元胞数组可以在元素中存储不同类型的值，这意味着不同长度的字符串可以存储在元素中。

```matlab
>> names = ('Sue', 'Cathy', 'Xavier')
names =
'Sue'    'Cathy'    'Xavier'
```

这非常有用，因为与使用 char 或 strvcat 创建的字符串向量不同，这些字符串没有额外的尾随空格。可以使用 for 循环遍历元胞数组的元素来显示每个字符串的长度：

```matlab
>> for i = 1:length(names)
   disp(length(names(i)))
end
3
5
6
```

可以在字符串元胞数组和字符数组之间进行转换，反之亦然。MATLAB 有几个函数可以促进此过程。例如，cellstr 函数将带空格填充的字符数组转换为已删除尾随空格的元胞数组。

```matlab
>> greetmat = char('Hello', 'Goodbye');
>> cellgreetts = cellstr(greetmat)
cellgreetts =
'Hello'
'Goodbye'
```

char 函数可以将元胞数组转换为字符矩阵：

```matlab
>> names = {'Sue', 'Cathy', 'Xavier'};
>> cnames = char(names)
cnames =
Sue
Cathy
Xavier
>> size(cnames)
ans =
   3   6
```

iscellstr 函数如果元胞数组是全字符串元胞数组，则返回逻辑真，否则返回逻辑假。

```matlab
>> iscellstr(names)
ans =
   1
>> iscellstr(cellcolvec)
ans =
   0
```

在后续章节中，我们将看到多个包含不同长度字符串的元胞数组示例，包括高级文件输入函数和自定义图表。

## 练习 8.1

编写一个表达式，从元胞数组中显示一个随机元素（不假设已知元胞数组中的元素数量）。创建两个不同的元胞数组，并在它们上尝试该表达式以确保其正确。

为了进一步练习，编写一个函数，该函数接收一个元胞数组作为输入参数，并从中显示一个随机元素。

## 8.2 结构体

结构体是将逻辑相关的值分组到结构体字段中的数据结构。结构体的一个优点是字段有名称，这有助于明确结构体中存储了哪些值。但是，结构体变量不是数组。它们没有可索引的元素，因此无法遍历结构体中的值。

### 8.2.1 创建和修改结构体变量

可以通过使用赋值语句将值存储在字段中，或者使用 struct 函数来创建结构体变量。

在我们的第一个示例中，假设本地计算机超级商店想要存储其销售的软件包的信息。对于每个软件包，它们将存储以下内容：

- 项目编号
- 商店成本
- 客户价格
- 指示软件类型的字符代码

给定软件包的单个结构体变量可能如下所示：

package

| 项目编号 | 成本 | 价格 | 代码 |
|---|---|---|---|
| 123 | 19.99 | 39.95 | g |

> **注意**
> 一些程序员使用以大写字母开头的名称作为结构体变量名（例如，Package），以便轻松区分。

结构体变量的名称是 package；它有四个字段：item_no、cost、price 和 code。

初始化结构体变量的一种方法是使用 struct 函数，该函数预先分配结构体。字段名作为字符串传递；每个字段名后跟该字段的值（即，将字段名和值的对传递给 struct）。

```matlab
>> package = struct('item_no',123,'cost',19.99,...
'price',39.95,'code','g')
```

```matlab
package =
item_no: 123
cost: 19.9900
price: 39.9500
code: 'g'
```

请注意，在工作区窗口中，变量 package 被列为 1 x 1 结构体。由于 MATLAB 是为使用数组而编写的，它假设数组格式。就像单个数字被视为 1 x 1 双精度数一样，单个结构体被视为 1 x 1 结构体。本章后面我们将看到如何更一般地处理结构体向量。

创建此结构的另一种方法（效率不如前一种）是使用点运算符来引用结构体中的字段。结构体变量名后跟一个点（或句号），然后是该结构体中字段的名称。可以使用赋值语句为字段赋值。

```matlab
>> package.item_no = 123;
>> package.cost = 19.99;
>> package.price = 39.95;
>> package.code = 'g';
```

通过在第一个赋值语句中使用点运算符，创建了带有 item_no 字段的结构体变量。接下来的三个赋值语句向结构体变量添加更多字段。同样，以这种方式扩展结构体不如使用 struct 高效。

稍后向结构体添加字段的方法如下所示，即使用赋值语句。

可以将整个结构体变量赋值给另一个。例如，如果两个结构体有一些共同值，这样做是有意义的。在此示例中，一个结构体的值被复制到另一个结构体中，然后有选择地更改两个字段。

```matlab
>> newpack = package;
>> newpack.item_no = 111;
>> newpack.price = 34.95
newpack =
  item_no: 111
    cost: 19.9900
   price: 34.9500
   code: 'g'
```

要从结构体打印，disp 函数将显示整个结构体或单个字段。

```matlab
>> disp(package)
item_no: 123
cost: 19.9900
price: 39.9500
code: 'g'
```

```matlab
>> disp(package.cost)
19.9900
```

但是，使用 fprintf 时只能打印单个字段；无法打印整个结构体。

```matlab
>> fprintf('%d \n', package.item_no, package.code)
123 g
```

rmfield 函数从结构体中删除一个字段。它返回一个删除该字段的新结构体，但不修改原始结构体（除非将返回的结构体赋值给该变量）。例如，以下操作将从 newpack 结构体中删除 code 字段，但将生成的结构体存储在默认变量 ans 中。newpack 的值保持不变。

```matlab
>> rmfield(newpack, 'code')
ans =
  item_no: 111
  cost: 19.9900
  price: 34.9500
```

```matlab
>> newpack
newpack =
  item_no: 111
  cost: 19.9900
  price: 34.9500
  code: 'g'
```

要更改 newpack 的值，必须将调用 rmfield 所得的结构体赋值给 newpack。

```matlab
>> newpack = rmfield(newpack, 'code')
newpack =
  item_no: 111
  cost: 19.9900
  price: 34.9500
```

## 练习 8.2

一家硅晶圆制造商为其库存中的每个零件存储零件编号、工厂中的数量以及每个零件的成本。

onepart

| 零件编号 | 数量 | 单位成本 |
|---|---|---|
| 123 | 4 | 33 |

使用 struct 创建此结构体变量。以 $xx.xx 的形式打印成本。





### 8.2.2 将结构体传递给函数

整个结构体可以传递给函数，也可以单独传递字段。例如，这里有两个不同版本的函数，用于计算软件包的利润。利润定义为价格减去成本。

在第一个版本中，整个结构体变量被传递给函数，因此函数必须使用点运算符来引用输入参数的价格和成本字段。

```matlab
calcprof.m
function profit = calcprof(packstruct)
% calcprofit calculates the profit for a
% software package
% Format: calcprof (structure w/ price & cost fields)
profit = packstruct.price - packstruct.cost;
end
```

```matlab
>> calcprof(package)
ans =
   19.9600
```

在第二个版本中，仅在函数调用中使用点运算符将价格和成本字段传递给函数。这些字段作为两个标量输入参数传递给函数标题，因此函数本身中没有引用结构体变量，且函数中不需要点运算符。

```matlab
calcprof2.m
function profit = calcprof2(oneprice, onecost)
% Calculates the profit for a software package
% Format: calcprof2(price, cost)
profit = oneprice - onecost;
end
```

```matlab
>> calcprof2(package.price, package.cost)
ans =
   19.9600
```

与所有函数一样，重要的是要确保函数调用中的参数与函数标题中的输入参数一一对应。对于 calcprof，结构体变量被传递给一个输入参数，该参数是一个结构体。对于第二个函数 calcprof2，两个单独的字段（双精度值）被传递给两个双精度输入参数。

### 8.2.3 相关结构体函数

MATLAB 中有几个可用于结构体的函数。isstruct 函数如果变量参数是结构体变量则返回逻辑 1（真），否则返回 0。isfield 函数如果字段名（作为字符串）是结构体参数中的字段，则返回逻辑真，否则返回逻辑假。

```matlab
>> isstruct(package)
ans =
   1
```

```matlab
>> isfield(package,'cost')
ans =
   1
```

fieldnames 函数将返回结构体变量中包含的字段名。

```matlab
>> pack_fields = fieldnames(package)
pack_fields =
   'item_no'
   'cost'
   'price'
   'code'
```

由于字段名长度不一，fieldnames 函数返回一个包含字段名的单元数组。

由于 pack_fields 是单元数组，使用花括号来引用元素。例如，我们可以引用某个字段名的长度：

```matlab
>> length(pack_fields{2})
ans =
   4
```

### 快速问题！

我们如何询问用户结构体中的某个字段，并打印其值或报错（如果它实际上不是字段）？答案：可以使用 isfield 函数来确定它是否是结构体的字段。然后，将该字段名与结构体变量和点号连接起来，并将整个字符串传递给 eval，该表达式将被求值为结构体中的实际字段。以下是

```matlab
inputfield = input('Which field would you like to see: ','s');
if isfield(package, inputfield)
    fprintf('The value of the %s field is: %c\n', ...
    inputfield, eval(['package.' inputfield]))
else
    fprintf('Error: %s is not a valid field\n', inputfield)
end
```

这将产生以下输出（假设 package 变量已按前面所示初始化）：
你想查看哪个字段：code
code 字段的值是：g

## 练习 8.3

修改前面快速问题中的代码，使用 `spread` 而不是 `eval`。

### 8.2.4 结构体向量

在许多应用程序中，包括数据库应用程序，信息通常存储在*结构体向量*中，而不是单独的结构体变量中。例如，如果计算机超级商店正在存储其销售的所有软件包的信息。它可能存储在如下所示的结构体向量中：

| item_no | cost | price | code |
|---|---|---|---|
| 123 | 19.99 | 39.95 | g |
| 456 | 5.99 | 49.99 | l |
| 587 | 11.11 | 33.33 | w |

在此示例中，*packages* 是一个包含三个元素的向量。它显示为一个*列*向量。每个元素是一个由四个字段组成的结构：*item_no*、*cost*、*price* 和 *code*。它看起来像一个具有行和列的矩阵，但实际上是一个结构体向量。

可以通过多种方式创建此结构体向量。一种方法是（如前所示）创建一个结构体变量，用于存储一个软件包的信息。

然后可以将其扩展为结构体向量。

```matlab
>> packages = struct('item_no',123,'cost',19.99,...
'price',39.95,'code','g');
>> packages(2) = struct('item_no',456,'cost', 5.99,...
'price',49.99,'code','l');
>> packages(3) = struct('item_no',587,'cost',11.11,...
'price',33.33,'code','w');
```

此处显示的第一个赋值语句在结构体向量中创建第一个结构，下一个创建第二个结构，依此类推。这实际上创建了一个 1 x 3 行向量。

或者，第一个结构可从一开始就被视为向量，例如，

```matlab
>> packages(1) = struct('item_no',123,'cost',19.99,...
     'price',39.95,'code','g');
>> packages(2) = struct('item_no',456,'cost',5.99,...
     'price',49.99,'code','l');
>> packages(3) = struct('item_no',587,'cost',11.11,...
     'price',33.33,'code','w');
```

然而，这两种方法都涉及扩展向量。如我们已见，在 MATLAB 中预分配任何向量比扩展它更高效。预分配向量有几种方法。从最后一个元素开始，MATLAB 将创建具有相应元素数量的向量。然后，可以初始化从 1 到 end-1 的元素。例如，对于具有三个元素的结构体向量，从第三个元素开始。

```matlab
>> packages(3) = struct('item_no',587,'cost',11.11,...
     'price',33.33,'code','w');
>> packages(1) = struct('item_no',123,'cost',19.99,...
     'price',39.95,'code','g');
>> packages(2) = struct('item_no',456,'cost',5.99,...
     'price',49.99,'code','l');
```

另一种方法是使用一个结构体的值创建一个元素，并使用 repmat 将其复制到所需大小。然后可以修改其余元素。以下先创建一个结构体，然后将其复制为一个 1 x 3 矩阵。

```matlab
>> packages = repmat(struct('item_no',123,'cost',19.99,...
     'price',39.95,'code','g'),1,3);
>> packages(2) = struct('item_no',456,'cost',5.99,...
     'price',49.99,'code','l');
>> packages(3) = struct('item_no',587,'cost',11.11,...
     'price',33.33,'code','w');
```

输入变量名将仅显示结构体向量的大小和字段名：

```matlab
>> packages
packages =
  1x3 struct array with fields:
    item_no
    cost
    price
    code
```

变量 packages 现在是一个结构体向量，因此向量中的每个元素都是一个结构。要显示向量中的一个元素（一个结构），需要指定向量的索引。例如，要引用第二个元素：

```matlab
>> packages (2)
ans =
  item_no: 456
  cost: 5.9900
  price: 49.9900
  code: 'l'
```

要引用字段，需要先引用特定的结构，然后引用其中的字段。这意味着使用向量的索引来引用结构，然后使用点运算符来引用字段。例如：

```matlab
>> packages (1) .code
ans =
g
```

因此，这种数据结构本质上有三个层次。变量 packages 是最高层，是一个结构体向量。它的每个元素都是一个单独的结构。这些单独结构中的字段是最低层。以下循环显示 packages 向量中的每个元素：

```matlab
>> for i = 1:length (packages)
>   disp (packages (i))
end

item_no:123
    cost: 19.9900
    price: 39.9500
    code: 'g'

item_no:456
    cost: 5.9900
    price: 49.9900
    code: 'l'

item_no:587
    cost: 11.1100
    price: 33.3300
    code: 'w'
```

要引用所有结构中的某个特定字段，在大多数编程语言中，需要遍历向量中的所有元素，并使用点运算符来引用每个元素的字段。然而，在 MATLAB 中情况并非如此。





## 编程概念

例如，要打印所有费用，可以使用 for 循环：

```
>> for i=1:3
fprintf('%f\n',packages(i).cost)
end
19.990000
5.990000
11.110000
```

## 高效方法

然而，在 MATLAB 中，fprintf 会自动完成此操作：

```
>> fprintf('%f\n',packages.cost)
19.990000
5.990000
11.110000
```

以这种方式使用点运算符来引用字段的所有值，会导致这些值依次存储在默认变量 ans 中，因为此方法会生成逗号分隔的列表：

```
>> packages.cost
ans =
19.9900

ans =
5.9900

ans =
11.1100
```

然而，这些值都可以存储在一个向量中：

```
>> pc = [packages.cost]
pc =
19.9900 5.9900 11.1100
```

使用此方法，MATLAB 允许对结构体向量中所有相同字段使用函数。例如，要对所有三个 cost 字段求和，将 cost 字段向量传递给 sum 函数：

```
>> sum([packages.cost])
ans =
37.0900
```

对于结构体向量，可以将整个向量（例如 packages）传递给函数，也可以只传递一个元素（例如 packages(1)），它将是一个结构体，或者结构体中的一个字段（例如 packages(2).price）。

以下是一个函数示例，该函数将整个结构体向量作为输入参数，并以漂亮的表格格式打印所有内容。

```
printpackages.m

function printpackages(packstruct)
% printpackages prints a table showing all
% values from a vector of packages' structures
% Format: printpackages (package structure)

fprintf ('\nItem # Cost Price Code\n\n')
no_packs = length(packstruct);
for i = 1:no_packs
    fprintf ('%6d %6.2f %6.2f %3c\n', ...
        packstruct(i).itemno,
        packstruct(i).cost, ...
        packstruct(i).price, ...
        packstruct(i).code)
end
end
```

该函数遍历向量中的所有元素，每个元素都是一个结构体，并使用点运算符引用和打印每个字段。调用该函数的示例如下：

```
>> printpackages(packages)

Item #   Cost   Price   Code

123      19.99  39.95   g
456      5.99   49.99   1
587      11.11  33.33   w
```

## 练习 8.4

一家硅晶圆制造商为库存中的每个零件存储零件编号、工厂中的数量以及每个零件的成本。首先，创建一个名为 parts 的结构体向量，使其显示时具有以下值：

```
>> parts
parts =
1 x 3 struct array with fields:
    partno
    quantity
    costper
```

```
>> parts(1)
ans =
partno: 123
quantity: 4
costper: 33
>> parts(2)
ans =
partno: 142
quantity: 1
costper: 150
>> parts(3)
ans =
partno: 106
quantity: 20
costper: 7.5000
```

接下来，编写通用代码，对于变量 parts 中的任何值和任何数量的结构体，以列格式打印零件编号和总成本（零件数量乘以每个零件的成本）。

例如，如果变量 parts 存储了前面的值，结果将是：

```
123 132.00
142 150.00
106 150.00
```

前一个示例涉及结构体向量。在下一个示例中，将介绍一种稍微复杂的数据结构：一个结构体向量，其中某些字段本身就是向量。该示例是教授可能为她的班级存储的信息数据库。这将作为结构体向量实现。该向量将存储所有班级信息。

向量中的每个元素将是一个结构体，代表特定学生的所有信息。对于每个学生，教授想要存储（目前如此，以后将扩展）：

- name（字符串）
- 大学 ID 号
- 测验分数（四个测验分数的向量）

向量变量 student 可能如下所示：

| | 姓名 | ID 号 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|
| 1 | C. Joe | 999 | 10.0 | 9.5 | 0.0 | 10.0 |
| 2 | Hernandez, Pete | 784 | 10.0 | 10.0 | 9.0 | 10.0 |
| 3 | Brownnose, Violet | 332 | 7.5 | 6.0 | 8.5 | 7.5 |

向量中的每个元素都是一个带有三个字段（name、id_no、quiz）的结构体。quiz 字段是一个成绩向量。name 字段是一个字符串。

该数据结构可以定义如下：

```
>> student(3) = struct('name','Brownnose,Violet',...
'id_no',332,'quiz',[7.5 6.8 7.5]);
>> student(1) = struct('name','C, Joe',...
'id_no',999,'quiz',[10 9.5 0 10]);
>> student(2) = struct('name','Hernandez, Pete',...
'id_no',784,'quiz',[10 10 9 10]);
```

初始化该数据结构后，在 MATLAB 中可以引用它的不同部分。变量 student 是整个数组；MATLAB 仅显示字段名。

```
>> student
student =
1x3 struct array with fields:
    name
    id_no
    quiz
```

要查看实际值，需要引用单个结构体和/或字段。

```
>> student(1)
ans =
    name: 'C, Joe'
    id_no: 999
    quiz: [10 9.5000 0 10]
```

```
>> student(1).quiz
ans =
10.0000 9.5000 0 10.0000
```

```
>> student(1).quiz(2)
ans =
9.5000
```

```
>> student(3).name(1)
ans =
B
```

使用像这样的更复杂的数据结构时，理解变量的不同部分非常重要。以下是引用此数据结构不同部分的表达式示例：

- student 是整个数据结构，即结构体向量
- student(1) 是向量中的一个元素，即单个结构体
- student(1).quiz 是结构体中的 quiz 字段，即双精度向量
- student(1).quiz(2) 是单个双精度测验成绩
- student(3).name(1) 是第三个学生姓名的第一个字母

使用此数据结构的一个示例是计算并打印每个学生的测验平均分。以下函数完成此任务。如前所述，student 结构体将传递给此函数。函数中的算法如下：

- 打印列标题
- 遍历各个学生。对于每个学生，
  - 求和测验成绩
  - 计算平均值
  - 打印学生姓名和测验平均分

使用编程方法，需要第二个（嵌套）循环来计算测验成绩的累积和。但是，正如我们所见，可以使用 sum 函数来求和每个学生的所有测验成绩向量。

函数定义如下：

```
printAves.m
function printAves(student)
% This function prints the average quiz grade
% for each student in the vector of structs

fprintf('%-20s %-10s\n', 'Name', 'Average')
for i = 1:length(student)
    qsum = sum(student(i).quiz);
    no_quizzes = length(student(i).quiz);
    ave = qsum / no_quizzes;
    fprintf('%-20s %11f\n', student(i).name, ave);
end
```

调用该函数的示例如下：

```
>> printAves(student)
             Name      Average
C, Joe      7.4
Hernandez, Pete   9.8
Brownnose, Violet 7.4
```

### 8.2.5 嵌套结构体

嵌套结构体是指至少有一个成员本身是结构体的结构体。例如，表示线段的结构体可能包含表示线段两端点的字段。这些点中的每一个都将表示为包含 x 和 y 坐标的结构体。

| | 端点1 | | 端点2 |
|---|---|---|---|
| x | y | x | y |
| 2 | 4 | 1 | 6 |

这显示了一个名为 lineseg 的结构体变量，它有两个字段 endpoint1 和 endpoint2。其中每个字段都是一个包含 x 和 y 两个字段的结构体。

定义此结构体的一种方法是嵌套调用 struct 函数：

```
>> lineseg = struct('endpoint1',struct('x',2,'y',4), ...
'endpoint2',struct('x',1,'y',6))
```

此方法效率最高。

另一种方法是先为点创建结构体变量，然后在 struct 函数中将这些变量用作字段（而不是再次使用 struct 函数）。

```
>> pointone = struct('x', 5, 'y', 11);
>> pointtwo = struct('x', 7, 'y', 9);
>> lineseg = struct('endpoint1', pointone,...
'endpoint2', pointtwo);
```

第三种方法（效率最低）是一次构建一个字段来创建嵌套结构体。由于这是一个结构体中嵌套另一个结构体，因此必须在这里两次使用点运算符才能访问实际的 x 和 y 坐标。

```
>> lineseg.endpoint1.x = 2;
>> lineseg.endpoint1.y = 4;
>> lineseg.endpoint2.x = 1;
>> lineseg.endpoint2.y = 6;
```

创建嵌套结构体后，可以引用变量 lineseg 的不同部分。仅键入变量名只显示它是一个包含两个字段 endpoint1 和 endpoint2 的结构体，其中每个字段都是一个结构体。

```
>> lineseg
lineseg =
  endpoint1: [1x1 struct]
  endpoint2: [1x1 struct]
```

键入其中一个嵌套结构体的名称将显示该结构体中的字段名和值：

```
>> lineseg.endpoint1
ans =
  x: 2
  y: 4
```



使用两次点运算符将引用单个坐标，如以下示例所示：

```
>> lineSeg.endpoint1.x
ans =
    2
```

## 快速问题！

我们如何编写一个函数 `strpoint`，它返回包含 x 和 y 坐标的字符串 "(x,y)"？例如，它可以分别被调用以创建两个端点的字符串，然后如下所示打印。

```
>> fprintf('The line segment consists of %s and %s\n',...
strpoint(lineSeg.endpoint1), ...
strpoint(lineSeg.endpoint2))
The line segment consists of (1, 6)
strpoint.m
```

答：由于端点结构体被传递给函数中的输入参数，因此在函数内部再次使用点运算符来引用 x 和 y 坐标。`sprintf` 函数用于创建返回的字符串。

```
function ptastr = strpoint (ptstruct)
% strpoint receives a struct containing x and y
% coordinates and returns a string "(x,y)"
% Format: strpoint(structure with x and y fields)
ptastr = sprintf(' (%d, %d)', ptstruct.x, ptstruct.y);
end
```

### 8.2.6 嵌套结构体的向量

将向量和嵌套结构体相结合，可以拥有一个结构体向量，其中某些字段本身也是结构体。这里有一个示例：一家公司为工业用途制造不同材料的圆柱体。关于它们的信息存储在程序中的数据结构中。

变量 `cyls` 是一个结构体向量，每个结构体都有字段 `code`、`dimensions` 和 `weight`。`dimensions` 字段本身也是一个结构体，包含字段 `rad` 和 `height`，分别表示每个圆柱体的半径和高度。

| | 代码 | 半径 | 高度 | 重量 |
|---|---|---|---|---|
| 1 | x | 3 | 6 | 7 |
| 2 | a | 4 | 2 | 5 |
| 3 | c | 3 | 6 | 9 |

以下是通过预分配初始化此数据结构的示例：

```
>> cyls(3) = struct('code', 'c', 'dimensions',...
struct('rad', 3, 'height', 6, 'weight', 9);
>> cyls(1) = struct('code', 'x', 'dimensions',...
struct('rad', 3, 'height', 6, 'weight', 7);
>> cyls(2) = struct('code', 'a', 'dimensions',...
struct('rad', 4, 'height', 2, 'weight', 5);
```

或者，可以使用点运算符进行初始化（效率不如前者）：

```
>> cyls(3).code = 'c';
>> cyls(3).dimensions.rad = 3;
>> cyls(3).dimensions.height = 6;
>> cyls(3).weight = 9;
>> cyls(1).code = 'x';
>> cyls(1).dimensions.rad = 3;
>> cyls(1).dimensions.height = 6;
>> cyls(1).weight = 7;
>> cyls(2).code = 'a';
>> cyls(2).dimensions.rad = 4;
>> cyls(2).dimensions.height = 2;
>> cyls(2).weight = 5;
```

此变量有几个层级。例如，

- `cyls` 是整个数据结构，是一个结构体向量
- `cyls(1)` 是向量中的单个元素，是一个结构体
- `cyls(2).code` 是结构体 `cyls(2)` 中的 code 字段；它是一个字符
- `cyls(3).dimensions` 是结构体 `cyls(3)` 中的 dimensions 字段；它本身也是一个结构体
- `cyls(1).dimensions.rad` 是来自结构体 `cyls(1).dimensions` 的 rad 字段；它是一个双精度数

对于这些圆柱体，所需的计算之一可能是每个圆柱体的体积，定义为 π * r^2 * h，其中 r 是半径，h 是高度。以下函数 printcylvols 打印每个圆柱体的体积，并附带其代码以供识别。它调用一个子函数来计算每个体积。

```
printcylvols.m
function printcylvols(cyls)
% printcylvols prints the volumes of each cylinder
% in a specialized structure
% Format: printcylvols(cylinder structure)
% It calls a subfunction to calculate each volume
for i = 1:length(cyls)
   vol = cylvol (cyls(i).dimensions);
   fprintf('Cylinder %c has a volume of %.1f in^3\n', ...
      cyls(i).code, vol)
end
end

function cvol = cylvol(dims)
% cylvol calculates the volume of a cylinder
% Format:  cylvol(dimensions struct w/ fields 'rad',
%             'height')
cvol = pi * dims.rad^2 * dims.height;
end
```

以下是调用此函数的示例：

```
>> printcylvols(cyls)
Cylinder x has a volume of 169.6 in^3
Cylinder a has a volume of 100.5 in^3
Cylinder c has a volume of 169.6 in^3
```

请注意，整个数据结构 cyls 被传递给函数。函数遍历每个元素，每个元素都是一个结构体。它打印每个元素的 code 字段，由 cyls(i).code 给出。要计算每个圆柱体的体积，只需要半径和高度，因此不必将整个结构体传递给子函数 cylvol（那将是 cyls(i)），而只需传递 dimensions 字段（cyls(i).dimensions）。然后函数将 dimensions 结构体作为输入参数接收，并使用点运算符引用其中的 rad 和 height 字段。

## 练习 8.5

修改函数 cylvol，以在计算体积的同时计算圆柱体的表面积。

## 总结

## 常见陷阱

- 混淆使用圆括号（单元数组索引）与花括号（内容索引）用于单元数组
- 忘记使用圆括号对向量进行索引，或使用点运算符引用结构体的字段

## 编程风格指南

- 当值为相同类型且在某种意义上代表同一事物时，使用数组。
- 当值在逻辑上相关但类型不同或不是同一事物时，使用单元数组或结构体。
- 存储不同长度的字符串时，使用单元数组而非字符矩阵。
- 当希望遍历值或向量化代码时，使用单元数组而非结构体。
- 当希望使用名称而非索引来引用不同值时，使用结构体而非单元数组。

| cell | iscellstr | isfield |
| --- | --- | --- |
| celldisp | struct | fieldnames |
| cellplot | rmfield | |
| cellstr | isstruct | |

| 单元数组 { } |
| --- |
| 结构体的点运算符 . |

## 练习

1. 创建一个存储短语的单元数组，例如：
   `exclaimcell = {'Bravo', 'Fantastic job'};`
   随机选择一个短语进行打印。

2. 创建以下单元数组：
   `>> ca = {'abc', 11, 3:2:9, zeros(2)}`
   使用 reshape 函数将其变为 2 x 2 矩阵。然后，编写一个表达式，仅引用该单元数组的最后一列。

3. 使用 cell 函数预分配并向各个元素赋值来创建一个 2 x 2 单元数组。然后，在中间插入一行，使单元数组变为 3 x 2。

4. 创建三个单元数组变量，分别存储人名、动词和名词。例如：
   `names = {'Harry', 'Xavier', 'Sue'};`
   `verbs = {'loves', 'eats'};`
   `nouns = {'baseballs', 'rocks', 'sushi'};`
   编写一个脚本来初始化这些单元数组，然后使用每个单元数组中的一个随机元素打印句子（例如，Xavier eats sushi!）。

5. 编写一个脚本，提示用户输入字符串并读取，将其存储在单元数组中（在循环中），然后将其打印出来。

6. 创建一个行向量单元数组，存储字符串 'xyz'、数字 33.3、向量 2:6 和“逻辑表达式” 'a' < 'c'。使用转置运算符将其变为列向量，并使用 reshape 将其变为 2 x 2 矩阵。使用 celldisp 显示所有元素。

7. 编写一个函数 convstrs，它接收一个字符串单元数组和一个字符 'u' 或 'l'。如果字符是 'u'，它将返回一个新单元数组，其中所有字符串均为大写。如果字符是 'l'，它将返回一个新单元数组，其中所有字符串均为小写。如果字符既不是 'u' 也不是 'l'，或者单元数组不全是字符串，则返回的单元数组将与输入单元数组相同。

8. 编写一个函数 buildstr，它接收一个字符和一个正整数 n。它将创建并返回一个单元数组，包含长度递增的字符串，从 1 到整数 n。它将使用 ASCII 编码中的连续字符构建字符串。

```
>> buildstr('a',4)
ans =
'a' 'ab' 'abc' 'abcd'
```

```
>> buildstr('F', 5)
ans =
'F' 'FG' 'FGH' 'FGHI' 'FGHIJ'
```

9. 编写一个脚本，创建并显示一个单元数组，循环存储长度为 1、2、3 和 4 的字符串。脚本将提示用户输入字符串。它将进行错误检查，如果用户输入长度不正确的字符串，则打印错误消息并重复提示。

10. 编写一个脚本，循环三次，每次提示用户输入一个向量，并将向量存储在单元数组的元素中。然后它将循环打印单元数组中向量的长度。

11. 创建一个单元数组变量，存储学生的姓名、大学 ID 号和 GPA。打印此信息。

12. 创建一个结构体变量，存储学生的姓名、大学 ID 号和 GPA。打印此信息。

注意 这只是一个结构体练习；MATLAB 可以自动处理复数，如第 15 章所示。

13. 复数是形式为 a + ib 的数，其中 a 称为实部，b 称为虚部，i = sqrt(-1)。编写一个脚本，分别提示用户输入实部和虚部的值，并将它们存储在结构体变量中。然后它以 a + ib 的形式打印复数。脚本应仅打印 a 的值，然后打印字符串 '+ i'，再打印 b 的值。例如，如果脚本名为 compmstruct，运行它将产生以下结果：



>> compnumstruct
输入实部：2.1
输入虚部：3.3
复数为 2.1 + i3.3

14. 修改前面的脚本，调用一个函数来提示用户输入复数的实部和虚部，并调用另一个函数来打印复数。

15. 给定由以下语句定义的结构体向量：

```
kit(2).sub.id = 123;
kit(2).sub.wt = 4.4;
kit(2).sub.name = 'a';
kit(2).name = "xyz";
kit(2).lens = [4 7];
kit(2).lens = {'rest'};
kit(1).lens = 5.6;
kit(1).sub.id = 33;
kit(1).sub.wt = 11.11;
kit(1).sub.code = 'q';
```

以下哪些表达式是有效的？如果表达式有效，给出其值。如果无效，请解释原因。

- kit(1).sub
- kit(2).lens
- kit(1).code
- kit(2).sub.id == kit(1).sub.id
- strfind(kit(1).name, 's')

16. 创建一个名为experiments的结构体向量，用于存储实验中受试者的信息。每个结构体有四个字段：num、name、weights和height。字段num是整数，name是字符串，weights是包含两个值的向量（均为双精度值），height是一个结构体，包含字段feet和inches（均为整数）。以下是格式示例。

### experiments

| | 编号 | 姓名 | 重量 | | 身高 | |
|---|---|---|---|---|---|---|
| | | | 1 | 2 | 英尺 | 英寸 |
| 1 | 33 | 乔 | 200.34 | 202.45 | 5 | 6 |
| 2 | 11 | 萨莉 | 111.45 | 111.11 | 7 | 2 |

编写一个函数*printths*，它接收这种格式的向量，并以英寸打印每个受试者的身高。该函数调用另一个函数*howhigh*，该函数接收一个身高结构体并返回总身高（英寸）。该函数也可以单独调用。以下是调用*printths*函数的示例（假设前面的数据），它会调用*howhigh*函数：

```
>> printths(experiments)
Joe is 66 inches tall
Sally is 86 inches tall
```

以下是仅调用*howhigh*函数的示例：

```
>> howhigh(experiments(2).height)
ans =
86
```

17. 创建一个数据结构来存储元素周期表中元素的信息。对于每个元素，存储名称、原子序数、化学符号、类别、原子量以及一个七元素向量，用于表示每个电子层中的电子数。创建一个结构体变量来存储信息。锂的示例如下：

```
Lithium 3 Li alkali_metal 6.94 2 1 0 0 0 0 0
```

18. 在化学中，水溶液的pH值是其酸碱度的度量。pH值为7的溶液称为中性，pH值大于7的溶液称为*碱性*，pH值小于7的溶液称为*酸性*。创建一个包含各种溶液及其pH值的结构体向量。编写一个函数来确定酸碱性。为每个结构体添加另一个字段来存储此信息。

19. 一支工程师团队正在设计一座跨越Podunk河的桥梁。作为设计过程的一部分，必须分析当地的洪水数据。过去40年中记录的每场风暴的以下信息存储在一个文件中：数据源位置的代码、降雨量（英寸）和风暴持续时间（小时），按此顺序排列。例如，文件可能如下所示：

```
321 2.4 1.5
111 3.3 12.1
etc.
```

- 创建一个数据文件。编写程序的第一部分：设计一个数据结构来存储文件中的风暴数据，以及每场风暴的强度。强度是降雨量除以持续时间。编写一个函数从文件中读取数据（使用*load*），将数据从矩阵复制到结构体向量中，然后计算强度。编写另一个函数以整齐组织的表格打印所有信息。

- 向程序中添加一个函数，用于计算风暴的平均强度。

向程序中添加一个函数，打印最强风暴的所有信息。为此函数使用一个子函数，该子函数将返回最强风暴的索引。

20. 一个脚本在名为subjects的结构体向量中存储实验潜在受试者的信息。以下显示其内容可能的示例：

```
>> subjects
subjects =
1x3 struct array with fields:
  name
  sub_id
  height
  weight
>> subjects(1)
ans =
  name: 'Joey'
  sub_id: 111
  height: 6.7000
  weight: 222.2000
```

对于这个特定实验，只有身高或体重低于所有受试者平均身高或平均体重的受试者才符合条件。脚本将打印符合条件者的姓名。在脚本中创建一个带有示例数据的向量，然后编写代码来实现此功能。不要假设向量的长度已知；代码应具有通用性。

21. 一个班级的测验数据存储在一个文件中。文件中的每一行都有学生ID号（整数），后跟该学生的测验分数。例如，如果有四名学生，每人三次测验，文件可能如下所示：

```
44   7   7.5   8
33   5.5 6   6.5
37   8   8   8
24   6   7   8
```

首先创建数据文件，然后在脚本中将数据存储在结构体向量中。向量中的每个元素将是一个结构体，包含两个成员：整数学生ID号和一个测验分数向量。结构体如下所示：

| | ID号 | 测验1 | 测验2 | 测验3 |
|---|---|---|---|---|
| 1 | 44 | 7 | 7.5 | 8 |
| 2 | 33 | 5.5 | 6 | 6.5 |
| 3 | 37 | 8 | 8 | 8 |
| 4 | 24 | 6 | 7 | 8 |

要实现此功能，首先使用load函数将文件中的所有信息读入矩阵。然后，使用嵌套循环将数据复制到指定的结构体向量中。然后，脚本将计算并打印每个学生的测验平均分。例如，对于前面的文件：

| 学生 | 测验平均分 |
|---|---|
| 44 | 7.50 |
| 33 | 6.00 |
| 37 | 8.00 |
| 24 | 7.00 |

- 22. 创建一个嵌套结构体来存储一个人的姓名、地址和电话号码。该结构体应有三个字段：姓名、地址和电话。地址字段和电话字段将是结构体。

- 23. 为一家火箭设计公司设计一个嵌套结构体来存储星座信息。每个结构体应存储星座名称以及星座中恒星的信息。恒星信息结构体应包括恒星名称、核心温度、距太阳的距离以及是否为双星。为您的数据结构创建变量和示例数据。

为了保持竞争力，每个制造企业都必须保持严格的质量控制措施。必须将新机器和产品的广泛测试纳入设计周期。一旦制造完成，对缺陷的严格测试和文档记录是下一轮设计周期反馈循环的重要组成部分。

- 24. 质量控制涉及保存产品质量的统计数据。一家公司跟踪其产品及任何发生的故障。对于每个不合格部件，都会保存一条记录，包括部件号、字符代码、描述故障的字符串以及修复该部件的人工和材料成本。创建一个结构体向量，并为该公司创建示例数据。编写一个脚本，以易于读取的格式打印数据结构中的信息。

- 25. 一家制造商正在测试一台用于铣削零件的新机器。对每个零件进行多次试运行，并称量制造出的零件。一个文件存储了每个零件的零件识别号、零件的理想重量，以及铣削该零件五次试运行的重量。创建这种格式的文件。编写一个脚本来读取此信息并将其存储在结构体向量中。对于每个零件，打印试运行重量的平均值是小于、大于还是等于理想重量。

- 26. 创建一个数据结构来存储太阳系中行星的信息。对于每个行星，存储其名称、距太阳的距离，以及它是内行星还是外行星。

- 27. 编写一个脚本，创建一个线段向量（每个线段都是本章所示的嵌套结构体）。使用任意方法初始化向量。打印一个显示值的表格，如下所示：



| 行 | 来自 | 到 |
| --- | --- | --- |
| 1 | (3, 5) | (4, 7) |
| 2 | (5, 6) | (2, 10) |
| 等等 | | |

- 28. 调查内置函数 **cell2struct**，它将单元数组转换为结构体向量。
- 29. 调查内置函数 **struct2cell**，它将结构体转换为单元数组。

# 高级文件输入和输出

- 文件输入和输出
- 文件类型
- 低级文件I/O函数
- 打开文件
- 关闭文件
- 文件标识符
- 权限字符串
- 文件末尾

- 9.1 低级文件I/O函数....278
- 9.2 读写电子表格文件.....291
- 9.3 使用MAT文件存储变量 ....293

本章扩展了在第2章中介绍的输入和输出概念。在该章中，我们了解了如何使用input函数读取用户输入的值，以及使用disp和fprintf输出函数在屏幕窗口中显示信息。对于文件输入和输出（文件I/O），我们使用了load和save函数，它们可以从数据文件读取数据到矩阵中，并从矩阵写入数据文件。我们还了解到，对文件可以执行三种不同的操作：从文件读取、写入文件（意味着写入文件开头）以及追加到文件（写入文件末尾）。

存在多种不同的文件类型，它们使用不同的文件扩展名。迄今为止，使用load和save，我们已处理ASCII格式的文件，这些文件通常使用.dat或.txt扩展名。load命令仅在每行的值数量相同且值的类型相同时才有效，以便数据可以存储在矩阵中，而save命令仅将矩阵写入文件。如果要写入的数据或要读取的文件采用不同格式，则必须使用低级文件I/O函数。

MATLAB软件具有可以读取和写入不同文件类型（例如电子表格）中数据的函数；通常，Excel电子表格的文件扩展名为.xls。Excel还具有自己的二进制文件类型，使用.mat扩展名。这些通常称为MAT文件，可用于存储在MATLAB中创建的变量。

在本章中，我们将介绍低级文件输入和输出函数，以及用于处理不同文件类型的函数。

## 9.1 低级文件I/O函数

从数据文件读取时，只要文件中的数据是“规则的”——换句话说，每行的数据类型相同且每行的格式相同——load函数就可以工作，以便数据可以读入矩阵。但是，数据文件并不总是以这种方式设置。当无法使用load时，MATLAB具有所谓的低级文件输入函数可供使用。必须先打开文件，这涉及查找或创建文件，并将指示器定位在文件开头。在读取文件时，该指示器会在文件中移动。读取完成后，必须关闭文件。

同样，save函数可以将矩阵写入文件或追加到文件，但如果输出不是简单的矩阵，则有低级函数可用于写入文件。同样，必须先打开文件，并在写入完成后关闭文件。

通常，涉及的步骤如下：

- 打开文件
- 从文件读取、向文件写入或向文件追加
- 关闭文件

首先，将描述打开和关闭文件所涉及的步骤。随后将描述执行中间步骤（即从文件读取或向文件写入）的几个函数。

### 9.1.1 打开和关闭文件

文件使用fopen函数打开。默认情况下，fopen函数以读取模式打开文件。如果需要其他模式，则使用“权限字符串”来指定模式，例如用于写入或追加。如果fopen函数未成功打开文件，则返回-1；如果成功，则返回一个整数值，该值成为文件标识符。在调用其他文件I/O函数时，将使用此文件标识符来引用文件。一般形式为

```
fid = fopen('filename', 'permission string');
```

其中fid是一个变量（可以任意命名），权限字符串包括：

- r：读取（这是默认值）
- w：写入
- a：追加

有关其他权限字符串，请参见help fopen。

尝试fopen后，应测试返回值以确保文件已成功打开。例如，如果尝试打开文件进行读取但文件不存在，fopen将不成功。由于fopen函数在找不到文件时返回-1，因此可以测试此值以决定是打印错误消息还是继续使用文件。例如，如果要从文件samp.dat读取：

```
fid = fopen('samp.dat');
if fid == -1
    disp('File open not successful')
else
    % carry on and use the file!
end
```

当程序完成对文件的读取、写入或追加后，应关闭文件。完成此操作的函数是fclose函数，如果文件关闭成功则返回0，否则返回-1。可以通过指定文件标识符来关闭单个文件，或者如果打开了多个文件，可以将字符串'all'传递给fclose函数来关闭所有打开的文件。一般形式为：

```
closeresult = fclose(fid);
closeresult = fclose('all');
```

还应使用if-else语句检查fclose函数，以确保其成功，因此代码大纲将为：

```
fid = fopen('filename', 'permission string');
if fid == -1
    disp('File open not successful')
else
    % do something with the file!

    closeresult = fclose(fid);
    if closeresult == 0
        disp('File close successful')
    else
        disp('File close not successful')
    end
end
```

### 9.1.2 从文件读取

有几个低级函数可用于从文件读取。fscanf函数使用转换格式（例如，%d用于整数，%s用于字符串，%f用于浮点数（双精度值））将格式化数据读入矩阵。textscan函数从文件读取文本数据并将数据存储在单元数组中；它也使用转换格式。fgetl和fgets函数都一次读取文件中的一行字符串；区别在于，如果行末有换行符，fgets会保留它，而fgetl函数会删除它。所有这些函数都需要先打开文件，然后在完成时关闭文件。

由于fgetl和fgets函数一次读取一行，这些函数通常位于某种循环中。fscanf和textscan函数可以将整个数据文件读入一个数据结构。就级别而言，这两个函数介于load函数和fgetl等低级函数之间。必须先使用fopen打开文件，并在读取数据后使用fclose关闭文件。但是，不需要循环；它们会自动将整个文件读入数据结构。

我们将首先专注于fgetl函数，它一次从文件读取一行字符串。与其他输入函数相比，fgetl函数对数据的读取方式提供了更多控制。fgetl函数将文件中的一行数据读入字符串；然后可以使用字符串函数来操作数据。由于fgetl只读取一行，它通常放置在一个循环中，该循环一直持续到到达文件末尾。如果已到达文件末尾，feof函数返回逻辑真。函数调用feof(fid)如果由fid标识的文件已到达文件末尾，则返回逻辑真，否则返回逻辑假。

将数据从文件读入字符串的一般算法如下：

- 尝试打开文件。
  - 检查以确保文件打开成功。
- 如果已打开，则循环直到到达文件末尾。
  - 对于文件中的每一行，
    - 将其读入字符串
    - 操作数据
- 尝试关闭文件。
  - 检查以确保文件关闭成功。

以下是完成这些任务的通用代码：

```
fid = fopen('filename');
if fid == -1
    disp('File open not successful')
else
    while feof(fid) == 0
        % Read one line into a string variable
        aline = fgetl(fid);
        % Use string functions to extract numbers, strings,
        % etc. from the line
        % Do something with the data!
    end
    closeresult = fclose(fid);
```





if closeresult == 0
   disp('File close successful')
else
   disp('File close not successful')
end
end

权限字符串可以包含在对 fopen 函数的调用中。例如：

```
fid = fopen('filename', 'r');
```

但是 'r' 不是必需的，因为读取是默认操作。while 循环的条件可以理解为“当文件末尾为假时”。另一种写法是

```
while ~feof(fid)
```

这可以类似地理解为“当我们未到达文件末尾时”。

例如，假设存在一个数据文件 subjexp.dat，每行包含一个数字、一个空格和一个字符代码。可以使用 type 函数显示此文件的内容（由于该文件没有默认扩展名 .m，文件名中必须包含扩展名）。

```
>> type subjexp.dat
5.3 a
2.2 b
3.3 a
4.4 a
1.1 b
```

load 函数无法将其读入矩阵，因为它同时包含数字和文本。相反，可以使用 fgetl 函数将每行读取为字符串，然后使用字符串函数分离数字和字符。例如，以下代码仅读取每行并打印带两位小数的数字，然后打印字符串的其余部分：

```
fileex.m
% Reads from a file one line at a time using fgetl
% Each line has a number and a character
% The script separates and prints them

% Open the file and check for success
fid = fopen('subjexp.dat');
if fid == -1
   disp('File open not successful')
else
   while feof(fid) == 0
      aline = fgetl(fid);
% Separate each line into the number and character
% code and convert to a number before printing
[ num charcode ] = strtok(aline);
fprintf( '%.2f %s\n', str2num(num), charcode)
end
% Check the file close for success
closeresult = fclose(fid);
if closeresult == 0
    disp('File close successful')
else
    disp('File close not successful')
end
end
```

以下是执行前一个脚本的示例：

```
>> fileex
5.30 a
2.20 b
3.30 a
4.40 a
1.10 b
File close successful
```

在此示例中，循环中每次 fgetl 函数都将一行读入字符串变量。然后使用字符串函数 strtok 将数字和字符存储在单独的变量中，这两个变量都是字符串变量（第二个变量实际上存储空格和字母）。如果希望使用数字进行计算，则会使用函数 str2num 将存储在字符串变量中的数字转换为双精度值。

## PRACTICE 9.1

修改脚本 fileex 以求和文件中的数字。首先按此格式创建自己的文件。

与使用 fgetl 函数一次读取一行不同，打开文件后可以使用 fscanf 函数直接从该文件读取数据到矩阵中。但是，必须对矩阵进行一些处理才能将其恢复为文件中的原始形式。使用该函数的格式是：

```
mat = fscanf(fid, 'format', [dimensions])
```

fscanf 从由 fid 标识的文件中按列读取数据到矩阵变量 mat。'format' 包含类似于 fprintf 函数中使用的转换字符。dimensions 指定 mat 的所需维度；如果文件中的值的数量未知，可以对第二个维度使用 inf。例如，以下代码将读取刚才指定的同一文件；每行包含一个数字，后跟一个空格，然后是一个字符。

```
>> fid = fopen('subjexp.dat');
```

```
>> mat = fscanf(fid, '%f %c', [2 inf])
mat =
    5.3000   2.2000   3.3000   4.4000   1.1000
   97.0000  98.0000  97.0000  97.0000  98.0000
```

```
>> fclose(fid);
```

fopen 以读取方式打开文件。然后 fscanf 从每行读取一个双精度数和一个字符，并将每对放在矩阵的单独列中（换句话说，文件中的每行都变成矩阵中的一列）。请注意，格式字符串中的空格很重要：'%f %c' 指定有一个浮点数、一个空格和一个字符。dimensions 指定矩阵应有两行，列数根据需要确定（等于文件中的行数）。由于矩阵存储的值类型全部相同，字符将作为字符编码中的 ASCII 等效值存储（例如，'a' 是 97）。

创建此矩阵后，将行分离为向量变量并将第二行转换回字符可能更有用，可以按以下方式完成：

```
>> nums = mat(1, :);
```

```
>> charcodes = char(mat(2, :))
charcodes =
abbaab
```

当然，应检查 fopen 和 fclose 的结果，但此处为简化起见省略了。

## PRACTICE 9.2

编写一个脚本，使用 fscanf 读取此文件并求和数字。

## QUICK QUESTION！

与在 fscanf 函数中使用维度 [2 inf] 不同，我们能否使用 [inf 2]？答案：不能。[inf 2] 不行。因为 fscanf 将文件中的每行读入矩阵中的一列，因此生成的矩阵的行数是已知的，但列数是未知的。

## QUICK QUESTION！

转换字符串 '%f %c' 中的空格为什么很重要？以下代码也能行吗？

```
>> mat = fscanf(fid, '%f%c', [2 inf])
```

答案：不能，它不会工作。转换字符串 '%f %c' 指定有一个实数，然后是一个空格，然后是一个字符。如果没有转换字符串中的空格，它将指定一个紧跟在实数后面的字符（这将是文件中的空格）。然后，下次它将尝试读取下一个实数，但文件位置指示器将指向第一行上的字符，该错误会导致 fscanf 函数停止。最终结果如下：

```
>> fid = fopen('subjexp.dat');
>> mat = fscanf(fid, '%f%c', [2 inf])
mat =
5.3000
32.0000
```

32 是空格字符 ' ' 的数值等价物，如下所示。

```
>> double(' ')
ans =
32
```

从文件读取数据的另一种选择是使用 textscan 函数。textscan 函数从文件读取文本数据并将数据存储在单元数组中。textscan 函数以最简单的形式调用，如下所示：

```
cellarray = textscan(fid, 'format');
```

其中 'format' 包含类似于 fprintf 函数中使用的转换字符。例如，要读取文件 subjexp.dat，可以执行以下操作（同样为简化起见，省略了对 fopen 和 fclose 的错误检查）：

```
>> fid = fopen('subjexp.dat');
>> subjdata = textscan(fid, '%f %c');
>> fclose(fid)
```

格式字符串 '%f %c' 指定每行有一个双精度值，后跟一个空格，然后是一个字符。这将创建一个名为 subjdata 的 1 x 2 单元数组变量。该单元数组中的第一个元素是双精度列向量（文件中的第一列）；第二个元素是字符列向量（文件中的第二列），如下所示：

```
>> subjdata
subjdata =
[5 x 1 double] (5 x 1 char)
>> subjdata{1}
ans =
5.3000
2.2000
3.3000
4.4000
1.1000
```

```
>> subjdata(2)
ans =
 a
 b
 a
 a
 b
```

要引用向量中的单个值，需要使用花括号索引单元数组，然后使用括号索引向量。例如，要引用单元数组第一个元素中的第三个数字：

```
>> subjdata{1}(3)
ans =
 3.3000
```

读取这些数据并回显打印的脚本如下所示：

```
textscanex.m
% Reads data from a file using textscan
fid = fopen('subjexp.dat');
if fid == -1
    disp('File open not successful')
else
    % Reads numbers and characters into separate elements
    % in a cell array
    subjdata = textscan(fid, '%f %c');
    len = length(subjdata{1});
    for i=1:len
        fprintf('%i %f %c\n',subjdata{1}(i),subjdata{2}(i))
    end

    closeresult = fclose(fid);
    if closeresult == 0
        disp('File close successful')
    else
        disp('File close not successful')
    end
end
```

执行此脚本将产生以下结果：

```
>> textscanex
5.3 a
2.2 b
3.3 a
4.4 a
1.1 b
File close successful





## PRACTICE 9.3

修改脚本 textscanex 以计算数字列的平均值。

## Comparison of input file functions

要比较这些输入文件函数的用法，请考虑一个名为 xypoints.dat 的文件示例，该文件按以下格式存储某些数据点的 x 和 y 坐标：

```
>> type xypoints.dat
x2.3y4.56
x7.7y11.11
x12.5y5.5
```

我们希望能够将 x 和 y 坐标存储在向量中，以便绘制这些点。该文件中的行是字符和数字的组合，因此无法使用 load 函数。有必要将字符与数字分开，以便我们可以创建向量。以下是完成此任务的脚本大纲：

```
fileInpCompare.m
fid = fopen('xypoints.dat');
if fid == -1
    disp('File open not successful')
else
    % Create x and y vectors for the data points
    % This part will be filled in using different methods

    % Plot the points
    plot(x,y,'k*')
    xlabel('x')
    ylabel('y')

    % Close the file
    closeresult = fclose(fid);
    if closeresult == 0
        disp('File close successful')
    else
        disp('File close not successful')
    end
end
```

我们将使用四种不同的方法完成此脚本的中间部分：fgetl、fscanf（两种方式）和 textscan。

要使用 fgetl 函数，需要循环直到到达文件末尾，将每行读取为字符串，并将字符串解析为各个组件，将包含实际 x 和 y 坐标的字符串转换为数字。可以按以下方式完成：

```
% using fgetl
x = [];
y = [];
while ~feof(fid)
    aline = fgetl(fid);
    aline = aline(2:end);
    [xstr rest] = strtok(aline,'y');
    x = [x str2num(xstr)];
    ystr = rest(2:end);
    y = [y str2num(ystr)];
end
```

要改用 fscanf 函数，需要指定文件中每行的格式为：一个字符、一个数字、一个字符、一个数字和换行符。由于创建的矩阵将把文件中的每行存储在单独的列中，因此维度将为 4 x n，其中 n 是文件中的行数（由于我们不知道 n，因此改用 inf 指定）。x 字符将位于矩阵的第一行（每个元素中 'x' 的 ASCII 等效值），x 坐标将位于第二行，'y' 的 ASCII 等效值将位于第三行，第四行将存储 y 坐标。代码如下：

```
% using fscanf
mat = fscanf(fid, '%c%f%c%f\n', [4 inf]);
x = mat(2,:);
y = mat(4,:);
```

请注意，格式字符串中的换行符是必需的。数据文件本身是通过在 MATLAB Editor/Debugger 中输入创建的，要移到下一行使用了 Enter 键，这相当于换行符。它是文件中每行末尾的一个实际字符。重要的是要注意，如果 fscanf 函数正在查找数字，它会跳过空白字符（包括空格和换行符）。但是，如果它正在查找字符，则会读取一个空白字符。

在这种情况下，在从文件第一行读取 'x2.3y4.56' 之后，如果格式字符串为 '%c%f%c%f'（不带 '\n'），它将尝试再次使用 '%c%f%c%f' 进行读取，但第一个 '%c' 读取的下一个字符将是换行符——然后它会为 '%f' 找到第二行上的 'x'——这不是我们想要的！（这与前面示例的区别在于，之前我们每行读取一个数字后跟一个字符。因此，在查找下一个数字时，它会跳过换行符。）

由于我们知道文件中的每行都包含 'x' 和 'y'，而不仅仅是任何随机字符，我们可以将此构建到格式字符串中：

```
% using fscanf method 2

mat = fscanf(fid, '*x%f*y\n', [2 inf]);
x = mat(1, :);
y = mat(2, :);
```

在这种情况下，字符 'x' 和 'y' 不会被读入矩阵，因此矩阵只有 x 坐标（第一行）和 y 坐标（第二行）。

最后，要使用 textscan 函数，我们可以在格式字符串中为 'x' 和 'y' 字符放入 '%c'，或者像 fscanf 那样将它们构建进去。如果我们将它们构建进去，格式字符串本质上指定文件中有四列，但它只会将包含数字的列读入单元数组 xydat 中的单元向量。换行符不是必需的原因是 textscan。格式字符串指定文件中列的外观，而使用 fscanf 时，它指定文件中每行的格式。因此，这是一种略有不同的查看文件格式的方式。

```
% using textscan

xydat = textscan(fid, '*x%f*y%f');
x = xydat{1};
y = xydat{2};
```

总结一下，我们现在已经了解了从文件读取的四种方法。load 函数只有在文件中的值都是同一类型且每行的值数量相同时才能工作，这样才能将它们读入矩阵。如果不是这种情况，必须使用较低级别的函数。要使用这些函数，必须先打开文件，然后在读取完成后关闭它。

fscanf 函数将读入矩阵，将字符转换为其 ASCII 等效值。textscan 函数则会读入单元数组，该数组将文件中的每列存储为单元数组中的单独列向量。最后，fgetl 函数可以在循环中用于将文件中的每行作为单独的字符串读取，然后必须使用操作函数将字符串拆分为片段并转换为数字。

## QUICK QUESTION!

如果数据文件采用以下格式，可以使用哪个文件输入函数来读取它？

```
48 25 23 23
12 45 1 31
31 39 42 40
```

答案：任何文件输入函数都可以使用，但由于文件仅包含数字，load 函数将是最简单的。

### 9.1.3 写入文件

有几个较低级别的函数可以写入文件。我们将重点介绍 fprintf 函数，它可以用于写入文件，也可以用于向文件追加内容。

要一次写入一行到文件，可以使用 fprintf 函数。像其他低级函数一样，文件必须先打开以进行写入（或追加），并在写入完成后关闭。当然，我们一直在使用 fprintf 向屏幕写入。屏幕是默认输出设备，因此如果未指定文件标识符，输出将发送到屏幕；否则，它将发送到指定的文件。屏幕的默认文件标识符号是 1。一般形式是

```
fprintf(fid, 'format', variable(s));
```

fprintf 函数实际上返回写入文件的字节数，因此如果不想看到该数字，应使用分号抑制输出，如下所示。

以下是写入名为 tryit.txt 的文件的示例：

```
>> fid = fopen('tryit.txt', 'w');
>> for i = 1:3
    fprintf(fid,'The loop variable is %d\n', i);
end
>> fclose(fid);
```

fopen 函数调用中的权限字符串指定文件是打开以进行写入。就像从文件读取时一样，应该真正检查 fopen 和 fclose 的结果，以确保它们成功。fopen 尝试打开文件以进行写入。如果文件已存在，则内容将被擦除，就好像文件不存在一样。如果文件当前不存在（这是常态），则会创建一个新文件。fopen 可能会失败，例如，如果没有空间创建这个新文件。

> 注意
> 向屏幕写入时，fprintf 返回的值不可见，但可以存储在变量中。

要查看写入文件的内容，我们可以打开它（用于读取）并循环使用 fgetl 读取每一行：

```
>> fid = fopen('tryit.txt');
>> while ~feof(fid)
    aline = fgetl(fid)
end
```

```
aline =
The loop variable is 1
aline =
The loop variable is 2
aline =
The loop variable is 3
>> fclose(fid);
```

当然，我们也可以直接使用 type 显示内容。

这里是另一个示例，将矩阵写入文件。首先创建一个 2 x 4 矩阵，然后使用格式字符串 '%d %d %d %d' 将其写入文件，这意味着矩阵中的每列将作为文件中的单独一行写入。

```
>> mat = [20 14 19 12; 8 12 17 5]
mat =
    20    14    19    12
     8    12    17     5
```

```
>> fid = fopen('randmat.dat', 'w');
>> fprintf(fid, '%d %d %d %d', mat);
>> fclose(fid);
```

由于这是一个矩阵，可以使用 load 函数将其读入。

```
>> load randmat.dat
>> randmat
randmat =
    20     8
    14    12
    19    17
    12     5
```

```
>> randmat'
ans =
    20    14    19    12
     8    12    17     5
```





转置矩阵将以原始矩阵的形式显示。如果一开始就希望如此，矩阵变量 *mat* 可以在使用 **fprintf** 写入文件之前进行转置。（当然，在这种情况下，直接使用 **save** 会简单得多！）

### 练习 9.4

创建一个 3 x 5 的随机整数矩阵，每个整数范围为 1 到 100。使用 **fprintf** 将其以 3 x 5 格式写入名为 *myrandmat.dat* 的文件，使文件与原始矩阵完全相同。加载文件以确认其创建正确。

### 9.1.4 向文件追加

**fprintf** 函数也可用于向现有文件追加内容。权限字符串为 **'a'**，因此 **fopen** 的一般形式为：

```
fid = fopen('filename', 'a');
```

然后，使用 **fprintf**（通常在循环中），我们将从文件末尾开始向文件写入内容。随后使用 **fclose** 关闭文件。追加时，写入文件末尾的内容不必与文件中已有内容的格式相同。

## 9.2 写入和读取电子表格文件

MATLAB 具有函数 **xlswrite** 和 **xlsread**，可用于写入和读取扩展名为 *.xls* 的 Excel 电子表格文件。（注意：前提是已加载 Excel，此功能在 Windows 环境下可用。在其他环境下，如果 Excel 无法作为 COM 服务器加载，可能会遇到问题。）例如，以下代码将创建一个 5 x 3 的随机整数矩阵，然后将其写入一个包含五行三列的电子表格文件 *ranexcel.xls*：

```
>> randmat = round(rand(5,3) * 100)
randmat =

   96    77    62
   24    46    80
   61     2    93
   49    83    74
   90    45    18
```

```
>> xlswrite('ranexcel', randmat)
```

**xlsread** 函数将从电子表格文件读取数据。例如，使用以下代码从文件 *ranexcel.xls* 读取：

```
>> ssnums = xlsread('ranexcel')
ssnums =
   96   77   62
   24   46   80
   61    2   93
   49   83    74
   90   45   18
```

在两种情况下，文件名上的 .xls 扩展名均为默认值，因此可以省略。

这些展示了最基本的形式，即矩阵和/或电子表格仅包含数字，并且读取整个电子表格或写入矩阵。然而，这些函数有许多可用的限定符。例如，以下代码将从包含以下内容的电子表格文件 testtext.xls 读取：

| | | |
|---|---|---|
| a | 123 | Cindy |
| b | 333 | Suzanne |
| c | 432 | David |
| d | 987 | Burt |

```
>> [nums, txt] = xlsread('testtext.xls')
nums =
  123
  333
  432
  987
txt =
  'a'   ''   'Cindy'
  'b'   ''   'Suzanne'
  'c'   ''   'David'
  'd'   ''   'Burt'
```

这将数字读入双精度向量变量 nums，将文本读入单元数组 txt（xlsread 函数始终先返回数字，然后返回文本）。该单元数组为 4 x 3。它有三列，因为文件有三列，但由于中间列包含数字（已被提取并存储在向量 nums 中），单元数组 txt 的中间列由空字符串组成。

随后可以使用循环以原始格式回显打印电子表格中的值：

```
>> for i = 1:length(nums)
  fprintf('%c %d %s\n', txt(i,1), ...
      nums(i), txt(i,3))
end
```

```
a 123 Cindy
b 333 Suzanne
c 432 David
d 987 Burt
```

## 9.3 使用 MAT 文件存储变量

除了操作数据文件的函数外，MATLAB 还具有允许从文件读取变量并将变量保存到文件的函数。这些文件称为 MAT 文件（因为文件名的扩展名为 .mat），它们存储变量的名称和内容。变量可以写入 MAT 文件、追加到 MAT 文件，并从中读取。（注意：MAT 文件与我们迄今使用的数据文件非常不同。MAT 文件不仅存储数据，还存储变量名称及其值。这些文件通常仅在 MATLAB 内部使用，不用于与其他程序共享数据。）

### 9.3.1 将变量写入文件

save 命令可用于将变量写入 MAT 文件，或将变量追加到 MAT 文件。默认情况下，save 函数将写入 MAT 文件。它可以保存整个当前工作区（所有已创建的变量），也可以保存工作区的子集（例如，仅保存一个变量）。save 函数会将 MAT 文件保存到当前文件夹，因此首先正确设置当前文件夹非常重要。

要将所有工作区变量保存到文件中，命令为：

```
save filename
```

.mat 扩展名会自动添加到文件名。可以使用带 -file 限定符的 who 显示文件内容：

```
who -file filename
```

例如，在命令行窗口的以下会话中，创建了三个变量；然后使用 who 显示它们。接着，将变量保存到名为 sess1.mat 的文件中。然后使用 who 函数显示该文件中存储的变量。

```
>> mymat = rand(3,5);
>> x = 1:6;
>> y = x .^ 2;
>> who
Your variables are:
mymat   x   y
```

```
>> save sess1
>> who -file sess1
Your variables are:
mymat   x   y
```

要将仅一个变量保存到文件中，格式为：

```
save filename variablename
```

例如，仅将矩阵变量 `mymat` 保存到名为 `sess2` 的文件中：

```
>> save sess2 mymat
>> who -file sess2
Your variables are:
mymat
```

### 9.3.2 将变量追加到 MAT 文件

向文件追加内容会在文件中已保存的内容基础上添加数据，并使用 `-append` 选项实现。例如，假设变量 `mymat` 已如刚才所示存储在文件 `sess2.mat` 中，则这将把变量 `x` 追加到文件：

```
>> save -append sess2 x
>> who -file sess2
Your variables are:
mymat   x
```

如果不指定变量，仅 `save -append` 会将命令行窗口中的所有变量添加到文件中。发生这种情况时，如果变量不在文件中，则将其追加。如果文件中存在同名变量，则将其替换为命令行窗口中的当前值。

### 9.3.3 从 MAT 文件读取

load 函数可用于从不同类型的文件读取数据。与 save 函数类似，默认情况下文件将被视为 MAT 文件，load 可以从文件加载所有变量或仅加载子集。例如，在新的命令行窗口会话中（尚未创建任何变量），load 函数可以加载上一节中创建的文件：

```
>> who
>> load sess2
>> who
Your variables are:
mymat   x
```

可以通过以下形式指定变量来加载文件中的变量子集：

```
load filename variable list
```

## 摘要

### 常见陷阱

- 文件名拼写错误，导致文件打开失败
- 使用较低级别的文件 I/O 函数，而本可使用 `load` 或 `save`
- 忘记 `fscanf` 按列读取到矩阵中，因此文件中的每一行都会读入结果矩阵的一列
- 忘记 `fscanf` 将字符转换为其 ASCII 等效值
- 忘记 `textscan` 读取到单元数组中（因此索引时需要花括号）
- 忘记对追加到文件使用权限字符串 'a'（这意味着如果使用了 'w'，文件中已有的数据将丢失！）

### 编程风格指南

- 当文件中每行包含相同类型的数据且格式相同时，请使用 `load`。
- 始终关闭已打开的文件。
- 始终检查以确保文件已成功打开和关闭。
- 确保从文件中读取所有数据；例如，使用条件循环一直循环到文件末尾，而不是使用 `for` 循环。
- 使用 `fscanf` 或 `textscan` 时，请务必使用正确的格式字符串。
- 将相关变量组分别存储在不同的 MAT 文件中。

| MATLAB 函数和命令 | | |
|---|---|---|
| fopen | fgetl | xlswrite |
| fclose | fgets | xlsread |
| fscanf | feof | |
| textscan | fprintf | |

## 练习

1. 编写一个脚本，以以下格式从文件中读取 x 和 y 数据点：

```
x 0 y 1
x 1.3 y 2.2
x 2.2 y 6
x 3.4 y 7.4
```

文件中每一行的格式为字母 'x'、一个空格、x 值、空格、字母 'y'、空格，以及 y 值。首先，按此格式创建包含 10 行的数据文件。为此，请使用编辑器/调试器，然后选择“文件” > “另存为” xyp1ts.dat。脚本将尝试打开数据文件并进行错误检查以确保其已打开。如果是，它将使用 for 循环和 fgetl 将每一行读取为字符串。在循环中，它


为数据点创建 x 和 y 向量。循环结束后，它会绘制这些点并尝试关闭文件。脚本应打印文件是否成功关闭。

- 2. 修改上一题中的脚本。假设数据文件的格式完全如此，但不要假设文件中的行数已知。不要使用 for 循环，而是循环直到到达文件末尾。不过，点的数量应放在图表标题中。

医疗机构存储了大量关于患者的非常个人的信息。迫切需要改进存储、共享和加密这些医疗记录的方法。能够读取和写入数据文件只是第一步。

- 3. 对于一项生物医学实验，一些患者的姓名和体重已存储在名为 patdatwts.dat 的文件中。例如，文件可能如下所示：

```
Darby George 166.2
Helen Dee 143.5
Giovanni Lupa 192.4
Cat Donovan 215.1
```

首先创建此数据文件。然后，编写一个名为 readpatwts 的脚本，它将首先尝试打开文件。如果文件打开不成功，应打印错误消息。如果成功，脚本将逐行将数据读入字符串。为每个人打印姓名（格式为 'last,first'），后跟体重。还要计算并打印平均体重。最后，打印文件关闭是否成功。例如，运行脚本的结果如下所示：

```
>> readpatwts
George, Darby 166.2
Dee, Helen 143.5
Lupa, Giovanni 192.4
Donovan, Cat 215.1
The ave weight is 179.30
File close successful
```

- 4. 创建一个数据文件，用于为生物医学研究公司存储献血者信息。对于每个献血者，存储该人的姓名、血型、Rh 因子和血压信息。血型为 A、B、AB 或 O。Rh 因子为 + 或 -。血压由两个读数组成：收缩压和舒张压（均为双精度数字）。编写一个脚本，从文件中读取信息到数据结构中，并打印文件中的信息。

- 5. 创建一个名为 parts_inv.dat 的文件，每行按以下格式存储零件编号、成本和库存数量：

```
123 5.99 52
456 3.97 100
333 2.22 567
```

使用 `fscanf` 读取此信息，并打印库存的总金额（每个零件的成本乘以数量的总和）。

- 6. 一个名为 `mathfile.dat` 的数据文件每行存储三个字符：一个操作数（一位数字）、一个运算符（一个字符运算符，例如 +、-、/、*、^），然后是另一个操作数（一位数字）。例如，它可能如下所示：

```
>> type mathfile.dat
5+2
4-3
8/1
3+3
```

你要编写一个脚本，使用 `fgetl` 从文件中逐行读取，执行指定的操作，并打印结果。

- 7. 创建一个文件，每行存储一个字母、一个空格和一个实数。例如，它可能如下所示：

```
e 5.4
f 3.3
c 2.2
f 1.1
c 2.2
```

编写一个使用 `textscan` 从该文件读取的脚本。它将打印文件中数字的总和。脚本应对文件打开和关闭进行错误检查，并在必要时打印错误消息。

- 8. 创建一个名为 `phonenos.dat` 的文件，包含以下形式的电话号码：

```
6012425932
6178987654
8034562468
```

从文件中读取电话号码，并按以下形式打印：

```
601-242-5932
```

使用 `load` 读取电话号码。

- 9. 如练习 8 所示创建文件 `phonenos.dat`。使用 `textscan` 读取电话号码，然后按先前的格式打印它们。

- 10. 如练习 8 所示创建文件 `phonenos.dat`。使用 `fgetl` 在循环中读取电话号码，然后按先前的格式打印它们。

- 11. 修改之前的任何脚本，将电话号码以新格式写入新文件。

- 12. 编写一个脚本，提示用户输入要读取的文件名。循环进行错误检查，直到用户输入可以打开的有效文件名。（注意：这将是更长程序的一部分，该程序实际上会对文件执行某些操作，但对于此问题，你只需进行错误检查，直到用户输入可以读取的有效文件名。）

- 13. 编写一个脚本，从具有以下格式的文件中读取公司的部门代码和销售额：

```
A 4.2
B 3.9
```

打印销售额最高的部门。

- 14. 假设名为 testread.dat 的文件存储以下内容：

```
110x0.123y5.67z8.45
120x0.543y6.77z11.56
```

假设依次键入以下内容。值将是多少？

```
fid = fopen('testread.dat')
fileline = fgetl(fid)
[beg endline] = strtok(fileline,'y')
length(beg)
feof(fid)
```

- 15. 创建一个数据文件来存储飓风信息。文件中的每行应包含飓风名称、每小时英里数的风速以及英里数的眼径。然后，编写一个脚本从文件中读取此信息并创建一个结构体向量来存储它。为每个飓风打印名称和眼面积。

- 16. 编写一个脚本，循环提示用户输入 n 个圆的半径。脚本将调用一个函数来计算每个圆的面积，并以句子形式将结果写入文件。

- 17. 风寒指数（WCF）衡量在给定空气温度（T，华氏度）和风速（V，英里/小时）下感觉有多冷。WCF 的一个公式如下：

```
WCF = 35.7 + 0.6 T - 35.7 (V^0.16) + 0.43 T (V^0.16)
```

创建一个表格，显示温度从 -20 到 55（步长为 5）和风速从 0 到 55（步长为 5）的 WCF 值。将此写入名为 wcftable.dat 的文件。

- 18. 创建一个数据文件，将三维空间中的点按以下格式存储：

```
x 2.2 y 5.3 z 1.8
```

通过创建 x、y 和 z 向量，然后使用 fprintf 按指定格式创建文件。

- 19. 创建一个包含大学院系名称和入学人数的文件。例如，它可能如下所示：

```
Aerospace 201
Civil 45
Mechanical 66
```

编写一个脚本，从该文件中读取信息并创建一个新文件，该文件仅包含院系名称的前四个字符，后跟入学人数。

新文件将采用以下形式：

```
Aero 201
Civl 45
Mech 66
```

- 20. 一个软件包以包含每行花括号和用逗号分隔值的格式将数据写入文件。例如，数据文件 mm.dat 可能如下所示：

```
{33, 2, 11}
{45, 9, 3}
```

在循环中使用 fgetl 函数读取这些数据。创建一个仅存储数字的矩阵，并将矩阵写入新文件。假设原始文件中的每行包含相同数量的数字。

- 21. 一个文件按季度存储销售数据（以百万为单位）。例如，格式可能如下所示：

```
2007Q1 4.5
2007Q2 5.2
```

创建所述文件，然后将下一季度的数据追加到其中。

- 22. 创建一个电子表格，每行包含一个整数学生身份证号，后跟该学生的三个测验成绩。将该信息从电子表格读入矩阵，并打印每个学生的平均测验分数。

- 23. xlswrite 函数可以将单元格数组的内容写入电子表格。一家制造商在单元格数组中存储选定零件的重量信息。每行存储零件标识符代码，后跟某些样本零件的重量。为了模拟此操作，请创建以下单元格数组。

```
>> parts = {'A221', 4.41 4.44 4.39 4.39
          '229', 8.88 8.95 8.84 8.92}
```

然后，将单元格数组写入电子表格文件。

- 24. 电子表格 popdata.xls 存储了一个经历过繁荣然后衰落的小镇每 20 年的人口。创建此电子表格（包括标题


行) 然后将标题读入单元数组，将数字读入矩阵。使用标题字符串作为坐标轴标签绘制数据。

| 年份 | 人口 |
|------|------------|
| 1920 | 4021 |
| 1940 | 8053 |
| 1960 | 14994 |
| 1980 | 9942 |
| 2000 | 3385 |

- 25. 创建一个乘法表并将其写入电子表格。
- 26. 从任何电子表格文件中读取数字，并将变量写入 MAT 文件。

- 27. 清除命令行窗口中的任何变量。创建一个矩阵变量和两个向量变量。
  - 确保已设置当前文件夹。
  - 将所有变量存储到 MAT 文件中。
  - 将仅两个向量变量存储到另一个 MAT 文件中。
  - 使用 who 验证文件的内容。

- 28. 创建一组带有描述性名称（例如 ran2by2int、ran3bydouble 等）的随机矩阵变量，用于测试矩阵函数。将所有这些存储在一个 MAT 文件中。

- 29. 数据文件作为字符矩阵创建，然后保存到文件中。例如：

```
>> cmat = char('hello', 'ciao', 'goodbye')
cmat =
hello
ciao
goodbye
>> save stringsfile.dat cmat -ascii
```

可以使用 load 函数读取此数据吗？textscan 呢？

- 30. 创建一个字符串文件，如练习 29 所示，但通过打开一个新的 M 文件，输入字符串，然后将其保存为数据文件。可以使用 load 函数读取此数据吗？textscan 呢？

- 31. 环境工程师正在试图确定某地区的地下含水层是否正在被该地区一家新的泉水公司抽干。该地区多个地点每年都会收集井深数据。创建一个数据文件，每行存储年份、表示位置的字母数字代码以及当年的测量井深。编写一个脚本，从文件中读取数据并确定平均井深是否下降。

# 高级函数

### 关键术语
- 匿名函数 递归函数 内部函数
- 函数句柄 可变数量的参数 递归
- 函数 函数参数 外部函数
- 嵌套函数 无限递归

### 内容
- 10.1 匿名函数 ........ 301
- 10.2 函数句柄的用途 ........ 303
- 10.3 可变数量的参数 ........ 306
- 10.4 嵌套函数 ........ 312
- 10.5 递归函数 ........ 313

函数在第 2 章中介绍，并在第 6 章中进一步展开。本章将描述函数的几种高级特性和函数类型。匿名函数是简单的单行函数，通过其函数句柄调用。还将演示函数句柄的其他用途，包括函数函数。迄今为止我们看到的所有函数都有明确定义的输入和输出参数数量，但我们将看到参数数量可以变化。还将介绍嵌套函数，即包含在其他函数中的函数。最后，递归函数是调用自身的函数。递归函数可以返回一个值，也可以简单地完成诸如打印之类的任务。

## 10.1 匿名函数

匿名函数是一个非常简单的单行函数。匿名函数的优点是它不必存储在 M 文件中。这可以大大简化程序，因为计算通常非常简单，使用匿名函数减少了程序所需的 M 文件数量。匿名函数可以在命令行窗口或任何脚本中创建。匿名函数的语法如下：

```
fhandle = @(arguments) functionbody;
```

其中 fhandle 存储 *函数句柄*；它本质上是引用函数的一种方式。句柄使用 @ 运算符分配给变量名。括号中的参数对应于传递给函数的参数，就像任何其他类型的函数一样。*functionbody* 是函数的主体，可以是任何有效的 MATLAB® 表达式。例如，这里有一个计算并返回圆面积的匿名函数：

```
>> ciarea = @(radius) pi * radius .^ 2;
```

函数句柄名为 ciarea。一个参数被传递给输入参数 radius。函数体是表达式 pi * radius .^ 2。使用 ^ 运算符，以便可以将半径向量传递给函数。

然后使用句柄并向其传递参数来调用该函数。使用函数句柄的函数调用看起来就像使用函数名的函数调用一样：

```
>> ciarea(4)
ans =
   50.2655
```

```
>> ciarea(1:4)
ans =
   3.1416  12.5664  28.2743  50.2655
```

与存储在 M 文件中的函数不同，如果没有参数传递给匿名函数，函数定义和函数调用中仍然必须有括号。例如，以下是一个打印带有两位小数的随机实数的匿名函数，以及对该函数的调用：

```
>> ptran = @() fprintf('%.2f\n',rand);
>> ptran()
0.95
```

只输入函数句柄的名称将显示其内容，即函数定义。

```
>> ptran
ptran =
  @() fprintf('%.2f\n',rand)
```

这就是为什么即使没有传递参数，也必须使用括号来调用函数。

匿名函数可以保存到 MAT 文件中，然后在需要时加载。

```
>> ciarea = @(radius) pi * radius .^ 2;
>> save anonfns ciarea
>> clear
>> load anonfns
```

```
>> who
Your variables are:
ciarea

>> ciarea
ciarea =
  @(radius) pi * radius .^ 2
```

其他匿名函数可以追加到此 MAT 文件中。尽管匿名函数的一个优点是它们不必保存在单独的 M 文件中，但将一组相关的匿名函数保存在单个 MAT 文件中通常很有用。经常使用的匿名函数可以保存在 MAT 文件中，然后在每个 MATLAB 命令行窗口中从此 MAT 文件加载。

### 练习 10.1

创建自己的匿名函数来计算圆、矩形和其他东西（由你决定！）的面积。将这些匿名函数存储在名为 myareas.mat 的文件中。

## 10.2 函数句柄的用途

函数句柄也可以为匿名函数以外的函数创建，包括内置函数和用户定义的函数。例如，以下内容将为内置阶乘函数创建一个函数句柄：

```
>> facth = @factorial;
```

@ 运算符获取函数的句柄，然后将其存储在变量 facth 中。

然后可以使用句柄来调用函数，就像匿名函数的句柄一样，例如：

```
>> facth(5)
ans =
   120
```

使用函数句柄调用函数而不是使用函数名本身并不能证明其有用性，因此一个显而易见的问题是，为什么除了匿名函数之外的函数也需要函数句柄。

### 10.2.1 函数函数

使用函数句柄的一个原因是能够将函数传递给其他函数——这些被称为函数函数。例如，假设我们有一个创建 x 向量的函数。y 向量是通过在每个 x 点上求值函数来创建的，然后绘制这些点。

fnfnexamp.m

```
function fnfnexamp(funh)
% fnfnexamp receives the handle of a function
% and plots that function of x (which is 1:25:6)
% Format: fnfnexamp(function handle)
x = 1:25:6;
y = funh(x);
plot(x,y,'ko')
xlabel('x')
ylabel('fcn(x)')
title(func2str(funh))
end
```

我们想要做的是将一个函数作为输入参数 funh 的值传递，例如 sin、cos 或 tan。仅仅传递函数名是不行的：

```
>> fnfnexamp(sin)
??? Error using ==> sin
Not enough input arguments.
```

相反，我们必须传递函数的句柄：

```
>> fnfnexamp(@sin)
```

这将创建 y 向量为 sin(x)，然后显示如图 10.1 所示的图。函数 func2str 将函数句柄转换为字符串；这用于标题。

![](img/bc8d48fdf2085fada03ec857f02d9145_315_0.png)

图 10.1 通过传递函数句柄创建的 sin 图





将句柄传递给 cos 函数，则会绘制余弦而非正弦：

```
>> fnfnexamp(@cos)
```

我们也可以将任何用户定义或匿名函数的句柄传递给 fplot 函数。

还有一个内置函数 str2func，可将字符串转换为函数句柄。包含函数名的字符串可以作为输入参数传递，然后转换为函数句柄。

```
fstrfn2.m
function fstrfn2(funstr)
% fstrfn2 receives the name of a function as a string
% it converts this to a function handle and
% then plots the function of x (which is 1:25:6)
% Format: fstrfn2(function name as string)
x = 1:.25:6;
funn = str2func(funstr) ;
y = funn(x);
plot(x,y,'ko')
xlabel(' x ')
ylabel(' f(x) ')
title(funstr)
end
```

通过向函数传递字符串来调用它，将生成相同的图表：

```
>> fstrfn2('sin')
```

## PRACTICE 10.2

编写一个函数，接收 x 向量和函数句柄作为输入参数，生成向量 y（y 是 x 的函数，无论传递哪个函数句柄），并使用函数名作为标题绘制 x 和 y 向量的数据。

MATLAB 有一些内置的函数函数。其中一个内置函数函数是 fplot，用于在指定的限制之间绘制函数。调用 fplot 的形式为

```
fplot(fnhandle, [xmin xmax] )
```

例如，要将 sin 函数传递给 fplot，需传递其句柄（结果见图 10.2）：

```
>> fplot(@sin, [-pi pi])
```

fplot 函数是一个很好的快捷方式——无需创建 x 和 y 向量，它绘制的是连续曲线而非离散点。

![](img/bc8d48fdf2085fada03ec857f02d9145_317_0.png)

图 10.2 使用 fplot 创建的 sin 图

函数 feval 将计算函数句柄并为指定参数执行函数。例如，以下内容等同于 sin(3.2)：
>> feval(@sin, 3.2)
ans = -0.0584

## 10.3 可变数量的参数

迄今为止我们编写的函数包含固定数量的输入和输出参数。例如，在我们之前定义的以下函数中，有一个输入参数和两个输出参数：

```
areacirc.m
function [area, circum] = areacirc(rad)
% areacirc returns the area and
% the circumference of a circle
% Format: areacirc(radius)
area = pi * rad .* rad;
circum = 2 * pi * rad;
end
```

然而，情况并非总是如此。可以有可变数量的参数，包括输入参数和输出参数。内置单元数组 varargin 可用于存储可变数量的输入参数，内置单元数组 varargout 可用于存储可变数量的输出参数。之所以是单元数组，是因为参数可能是不同类型，只有单元数组才能在各个元素中存储不同种类的值。函数 nargin 返回传递给函数的输入参数数量，函数 nargout 确定从函数返回的预期输出参数数量。

### 10.3.1 可变数量的输入参数

例如，以下函数 areafori 具有可变数量的输入参数，可以是一个或两个。函数名称代表“面积，英尺或英寸”。如果只向函数传递一个参数，则表示英尺半径。如果传递两个参数，第二个可以是字符 'i'，表示结果应以英寸为单位（对于任何其他字符，默认假设为英尺）。

该函数使用内置单元数组 varargin，用于存储任意数量的输入参数。函数 nargin 返回传递给函数的输入参数数量。在此例中，半径是传递的第一个参数，因此存储在 varargin 的第一个元素中。如果传递了第二个参数（即 nargin 为 2），则它是指定单位的字符。

```
function area = areafori(varargin)
% areafori returns the area of a circle in feet
% The radius is passed, and potentially the unit of
% inches is also passed, in which case the result will be
% given in inches instead of feet
% Format: areafori(radius) or areafori(radius, 'i')

n = nargin; % number of input arguments
radius = varargin{1}; % Given in feet by default

if n == 2
    unit = varargin{2};
    if unit == 'i' % if inches is specified, convert the radius
        radius = radius * 12;
    end
end

area = pi * radius .^ 2;
end
```

> 注 花括号用于引用单元数组 varargin 中的元素。

以下是调用此函数的一些示例：

```
>> areafori(3)
ans =
   28.2743

>> areafori(1,'i')
ans =
   452.3893
```

在此例中，假设半径始终会传递给函数。因此可以修改函数标题，以指示将传递半径，然后传递可变数量的其余输入参数（无或一个）：

```
function area = areafori2(radius, varargin)
% areafori2 returns the area of a circle in feet
% The radius is passed, and potentially the unit of
% inches is also passed, in which case the result will be
% given in inches instead of feet
% Format: areafori(radius) or areafori(radius, 'i')
n = nargin; % number of input arguments

if n == 2
   unit = varargin{1} ;
   % If inches is specified, convert the radius
   if unit == 'i'
      radius = radius * 12;
   end
end
area = pi* radius .^ 2;
end
```

```
>> areafori2(2,'i')
ans =
   452.3893

>> areafori2(3)
ans =
   28.2743
```

请注意，nargin 返回输入参数的总数，而不仅仅是单元数组 varargin 中的参数数量。

带有可变数量输入参数的函数标题基本上有两种格式。对于具有一个输出参数的函数，选项如下：

```
function outarg = fname(varargin)

function outarg = fname(input arguments, varargin)
```

要么某些输入参数内置于函数标题中，varargin 存储传递的其他任何内容，要么所有输入参数都放入 varargin 中。

## PRACTICE 10.3

等比数列的和由以下公式给出：
1 + r + r^2 + r^3 + r^4 + ... + r^n

编写一个名为 geosum 的函数，接收 r 的值并计算并返回等比数列的和。如果向函数传递第二个参数，则它是 n 的值；否则，函数为 n 生成一个随机整数（范围从 5 到 30）。请注意，完成此操作不需要循环。以下对此函数的调用示例说明了结果应为：

```
>> geosum(1.5) % 1 + 1^1 + 1^2 + 1^3 + 1^4 + 1^5
ans =
   6
```

```
>> g = geometer(2,4) % 1 + 2^1 + 2^2 + 2^3 + 2^4
g =
   31

>> geometer(1) % 1 + 1^1 + 1^2 + 1^3 ... ?
ans =
   12
```

请注意，在最后一个示例中，为 n 生成了一个随机整数（必定为 11）。为函数使用以下标题，并填写其余部分：

```
function sgs = geometer(r, varargin)
```

### 10.3.2 可变数量的输出参数

也可以指定可变数量的输出参数。例如，向以下函数 `typesize` 传递一个输入参数。该函数始终返回一个字符，指定输入参数是标量 ('s')、向量 ('v') 还是矩阵 ('m')。该字符通过输出参数 `arrtype` 返回。

此外，如果输入参数是向量，则函数返回向量的长度；如果输入参数是矩阵，则函数返回矩阵的行数和列数。使用输出参数 `varargout`，它是一个单元数组。因此，对于向量，长度通过 `varargout` 返回；对于矩阵数组，行数和列数均通过 `varargout` 返回。

```
typesize.m
function [arrtype, varargout] = typesize(inputval)
% typesize returns a character 's' for scalar, 'v'
% for vector, or 'm' for matrix input argument
% also returns length of a vector or dimensions of matrix
% Format: typesize(InputArgument)

[r c] = size(inputval);

if r==1 && c==1
    arrtype = 's';
elseif r==1 || c==1
    arrtype = 'v';
    varargout{1} = length(inputval);
else
    arrtype = 'm';
    varargout{1} = r;
    varargout{2} = c;
end
end





>> typesize(5)
ans =
s
```

>> [arrtype, len] = typesize(4:6)
arrtype =
v
len =
3
```

>> [arrtype, r, c] = typesize(4:6:3:5)
arrtype =
m
r =
2
c =
3
```

在此示例中，用户必须实际了解参数的类型，以确定赋值语句左侧应有多少个变量。如果变量太多，将会出错。

>> [arrtype, r, c] = typesize(4:6)
Error in ==> typesize at 7
[r c] = size(inputval);
??? Output argument "varargout{2}" (and maybe others) not
assigned during call to "C:\path\typesize.m>typesize".

函数 nargout 可以被调用，以确定调用函数时使用了多少个输出参数。例如，在以下函数 mysize 中，将一个矩阵传递给该函数。该函数的行为类似于内置函数 size，即返回行数和列数。但是，如果使用三个变量来存储调用此函数的结果，它还将返回元素总数：

mysize.m
function [row col varargout] = mysize(mat)
% mysize returns dimensions of input argument
% and possibly also total # of elements
% Format: mysize(inputArgument)
[row col] = size(mat);
if nargout == 3
    varargout{1} = row*col;
end
end
```

>> [r c] = mysize(eye(3))
r =
   3
c =
   3
```

>> [r c elem] = mysize(eye(3))
r =
   3
c =
   3
elem =
   9
```

在前一个示例中对 `mysize` 函数的第一次调用中，`nargout` 的值为 2，因此该函数仅返回输出参数 `row` 和 `col`。在第二次调用中，由于赋值语句左侧有三个变量，`nargout` 的值为 3；因此，该函数还返回了元素总数。

带有可变数量输出参数的函数标题基本上有两种格式：

function varargout = fname(input args)
```

function [output args, varargout] = fname(input args)
```

要么某些输出参数内置于函数标题中，而 `varargout` 存储返回的其他任何内容，要么所有内容都进入 `varargout`。函数的调用方式如下：

[ variables ] = fname(input args) ;
```

**注意** 函数 `nargout` 返回的不是函数标题中的输出参数数量，而是从函数中预期的输出参数数量（即，调用函数时赋值语句左侧向量中的变量数量）。

## 快速问题！

将一个以摄氏度为单位的温度传递给名为 `converttemp` 的函数。我们该如何编写此函数，使其根据输出参数的数量，将此温度转换为华氏度，并可能也转换为开尔文？转换公式如下：

- F = 9/5 C + 32
- K = C + 273.15

以下是该函数的可能调用：

>> df = converttemp(17)
df =
   62.6000
>> [df dk] = converttemp(17)
df =
   62.6000
dk =
   290.1500
```

**答案：** 我们可以用两种不同的方式编写此函数：一种是函数标题中只有 `varargout`，另一种是函数标题中既有华氏度 `F` 的输出参数，也有 `varargout`。

## 快速问题！—续

converttemp.m
function [degreesF, varargout] = converttemp(degreesC)
% converttemp converts temperature in degrees C
%   to degrees F and maybe also K
% Format: converttemp(C temperature)
degreesF = 9/5*degreesC + 32;
n = nargout;
if n == 2
    varargout{1} = degreesC + 273.15;
end
end
```

converttemp1.m
function varargout = converttemp1(degreesC)
% converttemp1 converts temperature in degrees C
%   to degrees F and maybe also K
% Format: converttemp1(C temperature)
n = nargout;
varargout{1} = 9/5*degreesC + 32;
if n == 2
    varargout{2} = degreesC + 273.15;
end
end
```

## 10.4 嵌套函数

正如我们所见，循环可以嵌套，即一个循环包含在另一个循环中，函数也可以嵌套。嵌套函数的术语是，外部函数内部可以包含内部函数。当函数嵌套时，每个函数都必须有 end 语句（类似于循环）。嵌套函数的一般格式如下：

outer function header
body of outer function
inner function header
body of inner function
end % inner function
more body of outer function
end % outer function
```

内部函数可以位于外部函数主体的任何部分，因此外部函数主体可能在内部函数之前和之后都有部分内容。可以有多个内部函数。

任何变量的作用域是定义和使用它的最外层函数的工作区。这意味着，在外部函数中定义的变量可以在内部函数中使用（无需传递它）。在内部函数中定义的变量*可能*在外部函数中使用，但如果它未在外部函数中使用，则其作用域仅限于内部函数。

例如，以下函数计算并返回立方体的体积。向其传递三个参数，即立方体底面的长和宽以及高度。外部函数调用一个嵌套函数，该函数计算并返回立方体底面的面积。

nestedvolume.m
function outvol = nestedvolume(len, wid, ht)
% nestedvolume receives the length, width, and
% height of a cube and returns the volume; it calls
% a nested function that returns the area of the base
% Format: nestedvolume(length,width,height)

outvol = base * ht;

    function outbase = base
    % returns the area of the base
    outbase = len * wid;
    end % base function
end % nestedvolume function
```

**注意** 无需将长和宽传递给内部函数，因为这些变量的作用域包括内部函数。

调用此函数的示例如下：

>> v = nestedvolume(3,5,7)
v =
105
```

输出参数与变量不同。输出参数的作用域仅限于嵌套函数；它不能在外部函数中使用。在此示例中，*outbase* 只能在 *base* 函数中使用；例如，其值无法从 *nestedvolume* 中打印。嵌套函数的示例将在图形用户界面部分中使用。

## 10.5 递归函数

递归是指某事物以其自身来定义的情况。在编程中，*递归函数*是指调用自身的函数。递归在编程中非常常用，尽管许多简单示例（包括本节中显示的一些示例）实际上效率不高，可以用迭代方法（循环，或 MATLAB 中的向量化代码）来替代。非平凡示例超出了本书的范围，因此这里仅介绍递归的概念。

第一个示例将是阶乘。通常，整数 n 的阶乘是迭代定义的：

n! = 1 * 2 * 3 * ... * n
```

例如，4! = 1 * 2 * 3 * 4，即 24。

另一种递归定义是

n! = n * (n - 1)!   general case
```

1! = 1           base case
```

此定义是递归的，因为阶乘是以另一个阶乘来定义的。任何递归定义都有两部分：一般（或归纳）情况和基础情况。我们说，一般来说，n 的阶乘定义为 n 乘以 (n - 1) 的阶乘，但基础情况是 1 的阶乘就是 1。基础情况停止递归。

例如，

3! = 3 * 2!
2! = 2 * 1!
         1! = 1
= 2
= 6
```

其工作原理是，3! 定义为另一个阶乘，即 3 * 2!。此表达式尚无法求值，因为首先必须找到 2! 的值。因此，在尝试求值表达式 3 * 2! 时，我们被递归定义打断了。根据定义，2! 是 2 * 1!。

同样，表达式 2 * 1! 尚无法求值，因为首先必须找到 1! 的值。根据定义，1! 是 1。既然我们现在知道 1! 是什么，就可以继续求值刚才正在计算的表达式；现在我们知道 2 * 1! 是 2 * 1，即 2。因此，我们现在可以完成刚才正在计算的先前表达式；我们知道 3 * 2! 是 3 * 2，即 6。

递归的工作原理始终如此。在递归中，表达式会因递归定义的一般情况被打断而搁置。这种情况会不断发生，直到递归定义的基础情况适用。这最终停止了递归，然后按逆序求值搁置的表达式。在此示例中，首先完成了 2 * 1! 的求值，然后是 3 * 2!。

必须始终有一个基础情况来结束递归，并且必须在某个时刻到达基础情况。否则，将发生无限递归（理论上，尽管 MATLAB 最终会停止递归）。





我们已经看到MATLAB中的内置函数factorial用于计算阶乘，并且我们已经看到如何使用运行乘积实现迭代定义。现在我们将改为编写一个名为fact的递归函数。该函数将接收一个整数n，为简单起见，我们假设它是正整数，并将使用之前给出的递归定义来计算n!。

```
function facn = fact(n)
% function recursively finds n!
% Format: fact (n)
if n == 1
    facn = 1;
else
    facn = n * fact(n - 1);
end
end
```

该函数计算一个值，使用if-else语句在基本情况和一般情况之间进行选择。如果传递给函数的值是1，则函数返回1，因为1!等于1。否则，适用一般情况。根据定义，该函数正在计算的n的阶乘定义为n乘以(n - 1)的阶乘。因此，该函数将n * fact(n - 1)赋给输出参数。

这是如何工作的？与上面为3!描绘的示例完全相同。让我们跟踪一下如果将整数3传递给函数会发生什么：

- fact(3) 尝试赋值 3 * fact(2)
- fact(2) 尝试赋值 2 * fact(1)
- fact(1) 赋值 1
- fact(2) 赋值 2
- fact(3) 赋值 6

当函数首次被调用时，3不等于1，因此执行语句

```
facn = n * fact(n - 1);
```

这将尝试将3 * fact(2)的值赋给facn，但此表达式尚未可以求值，因此暂时无法赋值，因为首先必须找到fact(2)的值。

因此，赋值语句被对fact函数的递归调用中断。对函数fact(2)的调用导致尝试赋值2 * fact(1)，但同样，此表达式尚未可以求值。接下来，对函数fact(1)的调用导致赋值语句完整执行，因为它只赋值1。一旦达到基本情况，中断的赋值语句就可以按逆序求值了。

调用该函数产生与内置factorial函数相同的结果，如下所示：

```
>> fact(5)
ans =
 120

>> factorial(5)
ans =
 120
```

递归阶乘函数是递归函数的一个非常常见的示例。然而，这有点是个糟糕的示例，因为计算阶乘不需要递归。在编程中，也可以同样好地使用for循环（或者，当然，MATLAB中的内置函数）。

另一个更好的示例是一个不返回任何内容，而只是打印的递归函数。以下函数prtwords接收一个句子，并按逆序打印句子中的单词。prtwords函数的算法如下：

- 将一个句子作为输入参数接收。
- 使用strtok将句子分解为第一个单词和句子的其余部分。
- 如果句子的其余部分不为空（即，如果还有更多内容），则递归调用prtwords函数并将句子的其余部分传递给它。
- 打印单词。

函数定义如下：

```
prtwords.m
function prtwords(sent)
% prtwords recursively prints the words in a string
% in reverse order
% Format: prtwords(string)

[word, rest] = strtok(sent);
if ~isempty(rest)
    prtwords(rest)
end
disp(word)
end
```

以下是调用该函数并传递句子“what does this do”的示例：

```
>> prtwords('what does this do')
do
this
does
what
```

调用函数时发生情况的大纲如下：

```
The function receives 'what does this do'
It breaks it into word = 'what', rest = ' does this do'
Since "rest" is not empty, calls prtwords, passing "rest"
    The function receives ' does this do'
    It breaks it into word = 'does', rest = ' this do'
    Since "rest" is not empty, calls prtwords, passing "rest"
        The function receives ' this do'
        It breaks it into word = 'this', rest = ' do'
        Since "rest" is not empty, calls prtwords, passing "rest"
            The function receives ' do'
            It breaks it into word = 'do', rest = ''
            "rest" is empty so no recursive call
            Print 'do'
    Print 'this do'
Print 'does'
Print 'what'
```

在此示例中，基本情况是字符串的其余部分为空——换句话说，已到达原始句子的末尾。每次调用函数时，函数的执行都会被对该函数的递归调用中断，直到达到基本情况。当达到基本情况时，整个函数都可以执行，包括打印单词（在基本情况下，单词为"do"）。

一旦该函数的执行完成，程序将返回到单词为"this"的先前版本的函数，并完成

## 练习 10.4

对于以下函数，

```
function outvar = recurfn(num)
% Format: recurfn(number)
if num < 0
    outvar = 4;
else
    outvar = 3 + recurfn(num - 1);
end
end
```

调用函数recurfn(2,3)将返回什么？思考一下，然后输入该函数并测试它。

通过打印单词“this”来完成执行。此过程继续；函数的各个版本按逆序完成，因此程序最终按逆序打印句子中的单词。

## 总结

## 常见陷阱

- 尝试仅将函数名传递给一个函数；相反，必须传递函数句柄
- 认为nargin是varargin中的元素数量（可能是，但不一定；nargin是输入参数的总数）
- 忘记递归函数的基本情况

## 编程风格指南

- 当函数体仅由一个简单表达式组成时，使用匿名函数。
- 将相关的匿名函数一起存储在一个MAT文件中。
- 如果某些输入和/或输出始终会传递到/从函数，则为它们使用标准输入参数/输出参数。只有在事先不知道是否需要其他输入/输出参数时，才使用varargin和varargout。
- 尽可能使用迭代而非递归。

| MATLAB 保留字 | |
| :--- | :--- |
| end（用于函数） | |

| MATLAB 函数和命令 | |
| :--- | :--- |
| func2str | varargin |
| str2func | varargout |
| fplot | nargin |
| feval | nargout |

| MATLAB 运算符 | |
| :--- | :--- |
| 匿名函数句柄 @ | |

## 练习

1. 可以使用斯特林公式来近似阶乘：

$n! \approx \sqrt{2 \pi n} (\frac{n}{e})^n$

编写一个匿名函数来实现此功能。

2. 空气中声速为每秒49.2 \(\sqrt{T}\)英尺，其中T是华氏绝对温度（度Rankine）。编写一个匿名函数来计算此值。将一个参数（以度R为单位的空气温度）传递给该函数，它将返回声速。

3. 参数x的双曲正弦定义为

hyperbolicsine(x) = (e^x - e^-x)/2

编写一个匿名函数来实现此功能。将您的结果与内置函数sinh进行比较。

4. 在狭义相对论中，洛伦兹因子是一个数字，用于描述当速度相对于光速显著时，速度对各种物理性质的影响。从数学上讲，洛伦兹因子给出为

\(\gamma = \frac{1}{\sqrt{1 - \frac{v^2}{c^2}}}\)

编写一个匿名函数gamma，它将接收速度v并计算洛伦兹因子。使用3 x 10^8 m/s作为光速c。

5. 创建一组用于长度转换的匿名函数，并将它们存储在名为lenconv.mat的文件中。为每个函数起一个描述性名称，例如cmtoinch，用于从厘米转换为英寸。

6. 编写一个函数，它将以x和y向量的形式接收数据，以及一个绘图函数的句柄，并生成图形。例如，对该函数的调用将类似于 wsfun(@x, y, @bar)。

7. 编写一个函数plot2fnhand，它将接收两个函数句柄作为输入参数，并在两个Figure窗口中显示这些函数的图表，标题中包含函数名。该函数将创建一个从1到n的x向量（其中n是4到10之间的随机整数）。例如，如果函数如下调用：

>> plot2fnhand(@sqrt, @exp)

且随机整数为5，则Figure窗口1将显示x = 1:5的sqrt函数，第二个Figure窗口将显示x = 1:5的exp(x)。

8. 编写一个匿名函数来实现以下二次函数：3x^2 - 2x + 5。然后，使用fplot在-6到6的范围内绘制该函数的图像。

9. 使用feval作为完成以下函数调用的替代方法：

abs (-4)
size(zeros(4))

对于第二个，使用feval两次！

10. 有一个名为cellfun的内置函数，它为单元数组中的每个元素求值。创建一个单元数组，然后调用cellfun函数，传递length函数的句柄和单元数组，以确定单元数组中每个元素的长度。





- 11. 编写一个函数，用于打印一个随机整数。如果未向函数传递任何参数，则它将打印1到100范围内的整数。如果传递一个参数，则它为最大值，整数将在1到max的范围内。如果传递两个参数，它们分别表示最小值和最大值，函数将打印min到max范围内的整数。

- 12. 空气中声速为49.02 √T英尺/秒，其中T为空气温度（度Rankine）。编写一个函数来实现此功能。如果只向函数传递一个参数，则假设其为空气温度（度Rankine）。然而，如果传递两个参数，则第一个参数为空气温度，第二个参数为字符‘F’（表示华氏度）或‘C’（表示摄氏度）（因此需要将其转换为Rankine）。注意：度R = 度F + 459.67。度F = 9/5 × 度C + 32。

- 13. 编写一个名为areaPerim的函数，用于计算多边形的面积和周长。半径r将作为参数传递给函数。如果向函数传递第二个参数，则它表示边数n。然而，如果只传递一个参数，函数将为n生成一个随机值（3到8范围内的整数）。对于内接于半径为r的圆的n边多边形，其面积a和周长p可通过以下公式计算：a = 1/2 nr² sin(2π/n)，p = 2πr sin(π/n)

- 14. 编写一个函数，接收可变数量的输入参数：矩形的长和宽，以及可能的以该矩形为底的盒子的高。如果只传递长和宽，函数应返回矩形面积；如果也传递了高，则还应返回体积。

- 15. 编写一个函数，接收球体的半径r。它将计算并返回球体的体积（4/3 π r³）。如果函数调用期望两个输出参数，函数还将返回表面积（4 π r²）。

- 16. 数据存储的基本单位是字节（B）。1个字节等于8位。1个半字节（nibble）等于4位。编写一个函数，接收字节数，并返回位数。如果期望两个输出参数，它还将返回半字节数。

- 17. 编写一个函数arcSector，接收圆扇形的半径和弧度制角度。该函数将返回扇形的面积，并且如果在调用函数时使用两个输出参数，还将返回扇形的圆弧长度。扇形面积公式为A = 1/2 r²θ，圆弧长度公式为l = rθ。

以下是调用函数的示例：

```
>> arcSector(5,pi/4)
ans =
   9.8175
>> [a l] = arcSector(3,pi/4)
a =
   3.5343
l =
   2.3562
```

- 18. 在量子力学中，普朗克常数（记为h）定义为h = 6.626 × 10^-34 焦耳-秒。狄拉克常数hbar用普朗克常数表示如下：

\(\hbar = \frac{h}{2\pi}\)

编写一个函数planck，用于返回普朗克常数。如果期望两个输出参数，它还将返回狄拉克常数。

- 19. n个并联电阻的总电阻公式为

\(R_T = \left( \frac{1}{R_1} + \frac{1}{R_2} + \dots + \frac{1}{R_n} \right)^{-1}\)

编写一个函数Req，接收可变数量的电阻值，并返回电阻网络的等效电阻。以下是调用函数的示例：

```
>> Req(100,100)
ans =
   50
>> Req(100, 330, 1000)
ans =
  71.2743
```

- 20. 编写一个函数unwind，接收一个矩阵作为输入参数。它将返回一个按列从矩阵元素创建的行向量。如果期望的输出参数数量为两个，它还将返回一个列向量。

- 21. 脚本ftocmenu使用menu函数提示用户在输出到屏幕和输出到文件之间进行选择。输出是一个温度转换列表，将Fahrenheit转换为Celsius，F的取值范围为32到62，步长为10。如果用户选择File，脚本将打开一个文件用于写入，调用函数tempcon将结果写入文件（传递文件标识符），然后关闭文件。否则，它调用函数tempcon且不传递参数，由其写入屏幕。无论哪种情况，函数tempcon都由脚本调用。如果向此函数传递文件标识符，则它写入文件；否则，如果未传递参数，则它写入屏幕。函数tempcon调用一个子函数，使用公式C = (F-32) * 5/9将华氏度转换为摄氏度。以下是执行脚本的示例；在此例中，用户选择了Screen按钮：

```
>> ftocmenu
32F is 0.0C
42F is 5.6C
52F is 11.1C
62F is 16.7C
>>
ftocmenu.m
choice = menu('Choose output mode','Screen','File');
if choice == 2
    fid = fopen('yourfilename.dat','w');
    tempcon(fid)
    fclose(fid);
else
    tempcon
end
```

编写函数tempcon及其子函数。

- 22. 内置函数clock返回一个包含六个元素的向量，按顺序表示年、月、日、小时、分钟和秒。编写一个函数whatday（使用clock函数），它将始终返回当前日期。如果函数调用期望两个输出参数，它还将返回月份。如果函数调用期望三个输出参数，它还将返回年份。

- 23. 内置函数date返回一个包含日期、月份和年份的字符串。编写一个函数（使用date函数），它将始终返回当前日期。如果函数调用期望两个输出参数，它还将返回月份。如果函数调用期望三个输出参数，它还将返回年份。

- 24. 编写一个函数来计算圆锥体积。体积公式为V = AH，其中A是圆形底面的面积（A = πr²，r为半径），H是高度。使用嵌套函数来计算A。

- 25. 一元二次方程ax² + bx + c = 0（a不为零）的两个实根由以下公式给出

\(\frac{-b \pm \sqrt{D}}{2 * a}\)

其中判别式D = b² - 4 * a * c。编写一个函数来计算并返回一元二次方程的根。将a、b和c的值传递给函数。使用嵌套函数来计算判别式。

- 26. a^n（a为整数，n为非负整数）的递归定义如下：

a^n = 1 当 n == 0
= a * a^(n-1) 当 n > 0

编写一个名为mypower的递归函数，接收a和n，通过实现上述定义返回a^n的值。注意：程序中任何地方都不应使用^运算符；这应通过递归来完成！测试该函数。

- 27. 以下函数的作用是什么？

```
function outvar = mystery(x,y)
if y == 1
outvar = x;
else
outvar = x + mystery(x, y-1);
end
```

用一个词描述该函数对其两个参数所做的操作。

斐波那契数是一串数字：0, 1, 1, 2, 3, 5, 8, 13, 21, 34... 序列从0和1开始。所有其他斐波那契数都是通过将前两个斐波那契数相加得到的。在序列中越往后，一个斐波那契数除以前一个数的比值就越接近黄金分割率。斐波那契数在自然界中有大量惊人的例子。例如，向日葵花瓣的排列。

- 28. 斐波那契数是一串数字F_i：

0 1 1 2 3 5 8 13 21 34 ...

其中F_0为0，F_1为1，F_2为1，F_3为2，依此类推。递归定义如下：

```
F_0 = 0
F_1 = 1
F_n = F_{n-2} + F_{n-1}   if n > 1
```

编写一个递归函数来实现此定义。该函数接收一个整数参数n，并返回一个整数值，即第n个斐波那契数。请注意，此定义有一般情况但有两个基本情况。然后，通过打印前20个斐波那契数来测试该函数。

- 29. 使用fgets从文件读取字符串并递归地逆序打印它们。

- 30. 组合系数可以递归定义如下：

```
C(n,m) = 1   if m = 0 or m = n
       = C(n-1, m-1) + C(n-1, m)   otherwise
```

编写一个递归函数来实现此定义。





# 高级绘图技术

| 直方图 | 图形属性 | 父/子对象 |
| --- | --- | --- |
| 茎图 | 对象 | 核心对象 |
| 饼图 | 对象句柄 | 文本框 |
| 区域图 | 图形基元 | 雨量图 |
| 箱 | 面向对象 | 反函数 |
| 动画 | 编程 | |

- 11.1 绘图函数 ......... 327
- 11.2 动画 .............. 334
- 11.3 三维图 ......... 335
- 11.4 自定义图 ............ 339
- 11.5 句柄图形和图形属性 ......... 341
- 11.6 绘图应用 ............ 351

在第 2 章中，我们介绍了如何在 MATLAB® 软件中使用 plot 函数，以获取由两个向量 x 和 y 表示的 x 和 y 点的简单二维（2D）图。我们还见过一些允许自定义这些图的函数。在本章中，我们将探讨其他类型的图、自定义图的方法，以及一些将绘图与函数和文件输入相结合的应用。此外，还将介绍动画、三维（3D）图和图形属性。

## 11.1 绘图函数

到目前为止，我们已使用 plot 创建二维图，使用 bar 创建柱状图。我们已了解如何使用 clf 清除 Figure 窗口，以及如何使用 figure 创建和编号 Figure 窗口。图的标注已通过 xlabel、ylabel、title 和 legend 完成，我们还了解了如何使用 sprintf 自定义传递给这些函数的字符串。axis 函数将坐标轴从从 x 和 y 向量中的数据获取的默认值更改为指定的值。最后，grid 和 hold 切换函数用于打印网格或不打印，或在 Figure 窗口中锁定当前图，以便下一个图将被叠加。

### 11.1.1 图矩阵

另一个对所有类型的图都非常有用的函数是 subplot，它在当前 Figure 窗口中创建一个图矩阵。以 subplot(r,c,n) 的形式向其传递三个参数；其中 r 和 c 是矩阵的维度，n 是该矩阵中特定图的编号。图按行从左上角开始编号。在许多情况下，在 for 循环中创建 subplot 很有用，以便循环变量可以遍历 1 到 n 的整数。

在循环中调用 subplot 函数时，前两个参数始终相同，因为它们给出了矩阵的维度。第三个参数将遍历分配给矩阵元素的编号。调用 subplot 函数时，它会将指定元素设为“活动”图；然后，可以在元素内使用任何绘图函数，并包含轴标注和标题等格式。

例如，以下 subplot 在一个 Figure 窗口中显示了使用 10 个点和 20 个点在 0 到 2 * pi 之间绘制 sin(x) 的区别。subplot 函数在 Figure 窗口中创建一个 1 x 2 行向量的图，因此两个图并排显示。循环变量 i 遍历值 1 和 2。

第一次循环时，当 i 的值为 1 时，使用 10 * 1 或 10 个点，subplot 函数第三个参数的值为 1。第二次循环时，使用 20 个点，subplot 的第三个参数为 2。请注意，sprintf 用于在 subplot 标题中打印使用了多少个点。包含两个图的结果 Figure 窗口如图 11.1.1 所示。

subplotex.m

```
% Demonstrates subplot using a for loop
for i = 1:2
    x = linspace(0,2*pi,10 * i);
    y = sin(x);
    subplot(1,2,i)
    plot(x,y,'ko')
    xlabel('x')
    ylabel('sin(x)')
    title(sprintf('%d Points',10 * i))
end
```

### 快速问题！

绘制多个图有一些什么选项？答：有几种方法，具体取决于您是希望它们在单个 Figure 窗口中叠加（使用 hold on），在单个 Figure 窗口的矩阵中（使用 subplot），还是在多个 Figure 窗口中（使用 figure(n)）。

![](img/bc8d48fdf2085fada03ec857f02d9145_337_0.png)

图 11.1 使用 10 个点和 20 个点演示绘图的 subplot

### 11.1.2 图类型

除了 plot 和 bar 之外，还有许多其他图类型，例如直方图、茎图和饼图，以及用于自定义图的其他函数。

本节将介绍一些其他绘图函数。函数 bar、barh、area 和 stem 基本上以不同的形式显示与 plot 函数相同的数据。bar 函数绘制柱状图（如前所述），barh 绘制水平柱状图，area 将图绘制为连续曲线并填充曲线下方区域，stem 绘制茎图。

例如，以下脚本创建一个 Figure 窗口，使用 2 x 2 subplot 来演示这四种图类型，使用相同的数据点（见图 11.2）。

```
subplottypes.m
% Subplot to show plot types
year = 2007:2011;
pop = [0.9 1.4 1.7 1.3 1.8];
subplot(2,2,1)
bar(year,pop)
```

注意：调用 subplot 函数时的第三个参数是 Figure 窗口中创建的矩阵的单个索引；编号是按行进行的（这与 MATLAB 用于矩阵的正常按列展开形成对比）。

```
title('bar')
xlabel('Year')
ylabel('Population')
subplot(2,2,2)
barh(year,pop)
title('barh')
xlabel('Year')
ylabel('Population')
subplot(2,2,3)
area(year,pop)
title('area')
xlabel('Year')
ylabel('Population')
subplot(2,2,4)
stem(year,pop)
title('stem')
xlabel('Year')
ylabel('Population')
```

![](img/bc8d48fdf2085fada03ec857f02d9145_338_0.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_338_1.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_338_2.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_338_3.png)

图 11.2 显示 bar、barh、area 和 stem 图的 subplot

### 快速问题！

能否使用循环生成前面的 subplot？

答：可以，我们可以将图的名称存储在单元数组中。这些名称被放入标题，还与字符串 '(x,y)' 连接并传递给 eval 函数以求值该函数。

```
loopsupplot.m

% Demonstrates evaluating plot type names in order to
% use the plot functions and put the names in titles

year = 2007:2011;
pop = [0.9 1.4 1.7 1.3 1.8];
titles = {'bar', 'barh', 'area', 'stem'};
for i = 1:4
    subplot(2,2,i)
    eval(titles{i} '(year,pop)')
    title(titles{i})
    xlabel('Year')
    ylabel('Population')
end
```

对于矩阵，bar 和 barh 函数将对每行中的值进行分组。例如：

```
>> groupages = [8 19 43 25; 35 44 30 45]
groupages =
     8    19    43    25
    35    44    30    45
>> bar(groupages)
>> xlabel('Group')
>> ylabel('Ages')
```

生成图 11.3 所示的图。

请注意，MATLAB 先对第一行中的值进行分组，然后对第二行中的值进行分组。它会循环使用颜色来区分柱子。'stack' 选项将对值进行堆叠而不是分组，因此柱子顶部表示的 y 值是该行中各值之和（如图 11.4 所示）。

```
>> bar(groupages, 'stack')
>> xlabel('Group')
>> ylabel('Ages')
```

直方图是一种特殊的柱状图，用于显示向量中值出现的频率。直方图使用所谓的箱（bins）来收集给定范围内的值。MATLAB 有一个用于创建直方图的函数 hist。以 hist(vec) 形式调用该函数时，默认情况下会将向量 vec 中的值放入 10 个箱中（或者，hist(vec,n) 会将它们放入 n 个箱中）并绘制此图，如图 11.5 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_340_0.png)

图 11.3 柱状图中的矩阵数据

![](img/bc8d48fdf2085fada03ec857f02d9145_340_1.png)

图 11.4 矩阵数据的堆叠柱状图

### 练习 11.1

创建一个文件，包含两行，每行有 n 个数字。使用 load 将其读入矩阵。然后，使用 subplot 并排显示柱状图和堆叠柱状图。





![](img/bc8d48fdf2085fada03ec857f02d9145_341_0.png)

### 图 11.5 数据直方图

```
>>> quizzes = [0 8 5 10 10 6 9 7 8 10 1 8];
>>> hist(quizzes)
>>> xlabel('Grade')
>>> ylabel('#')
>>> title('Quiz Grades')
```

在此示例中，向量中的数字范围从 1 到 10，且在 1 到 10 的范围内有 10 个桶。桶的高度表示落入该特定桶内的值的数量。hist 函数实际上会返回值；第一个返回值是一个向量，显示原始向量中有多少个值落入每个桶中：

```
>>> c = hist(quizzes)
c =
  1   0   0   0   0   1   1   1   3   1   4
```

直方图中的桶不一定都具有相同的宽度。直方图用于数据的统计分析；更多统计内容将在第 13 章中介绍。

MATLAB 有一个名为 pie 的函数，可用于创建饼图。以 pie(vec) 形式调用该函数会绘制一个饼图，使用向量 vec 中每个元素占整体（总和）的百分比。这些百分比从圆圈顶部开始，按逆时针方向依次显示。例如，在向量 [11 14 8 3 1] 中，第一个值 11 占总和的 30%，14 占总和的 38%，依此类推，如图 11.6 所示。

```
>> pie([11 14 8 3 1])
```

![](img/bc8d48fdf2085fada03ec857f02d9145_342_0.png)

还可以将标签的单元数组传递给 pie 函数；这些标签将显示在百分比的位置（如图 11.7 所示）。

```
>> pie([11 14 8 3 1], {'A','B','C','D','E','F'})
```

### 图 11.6 显示百分比的饼图

## 练习 11.2

一位化学教授教授三个班级。课程号和注册人数如下：

| CH 101 | 111 |
| CH 105 | 52 |
| CH 555 | 12 |

使用 subplot 通过饼图显示此信息：左侧的饼图应显示每个课程中学生的百分比，右侧显示课程号。为它们添加适当的标题。

![](img/bc8d48fdf2085fada03ec857f02d9145_342_1.png)

## 11.2 动画

在本节中，我们将探讨几种为图表制作动画的方法。这些是可视化内容，因此这里无法真正展示结果；需要将这些代码输入 MATLAB 才能查看结果。

我们将从使用以下向量对 sin(x) 图表制作动画开始：

```
>> x = -2*pi : 1/100 : 2*pi;
>> y = sin(x);
```

这会产生足够多的点，以便我们可以使用内置的 comet 函数查看结果。该函数先显示点 (x(1), y(1))，然后移动到点 (x(2), y(2))，依此类推，留下所有先前点的轨迹（像彗星一样！）。

```
>> comet(x,y)
```

### 图 11.7 来自单元数组的标签的饼图

最终结果看起来与 plot(x,y) 的结果相似。

另一种制作动画的方法是使用内置函数 movie，它显示录制的电影帧。帧在循环中使用内置函数 getframe 捕获，并存储在矩阵中。例如，以下脚本再次对 sin 函数制作动画。使用 axis 函数是为了让 MATLAB 对所有帧使用同一组坐标轴，并且对数据向量 x 和 y 使用 min 和 max 函数将允许我们看到所有点。它在 for 循环中显示一次“电影”，然后在调用 movie 函数时再次显示。

```
sinmovie.m
% Shows a movie of the sin function
clear
x = -2*pi: 1/5 : 2*pi;
y = sin(x);
n = length(x);
for i = 1:n
    plot(x(i), y(i), '*r* ')
    axis([min(x)-1 max(x)+1 min(y)-1 max(y)+1])
    M(i) = getframe;
end
movie(M)
```

## 11.3 三维图

MATLAB 拥有可显示 3D 图表的函数。其中许多函数的名称与相应的 2D 图表函数相同，只是末尾加了一个“3”。例如，3D 线图函数称为 plot3。其他函数包括 bar3、bar3h、pie3、comet3 和 stem3。

表示 x、y 和 z 坐标的向量会被传递给 plot3 和 stem3 函数。这些函数在 3D 空间中显示点。单击“旋转 3D”图标，然后单击图表，即可使用户从不同角度旋转查看图表。此外，使用 grid 函数可使可视化更加容易，如图 11.8 所示。

```
>> x = 1:5;
>> y = [0 -2 4 11 3];
>> z = 2:2:10;
>> plot3(x,y,z, '*k*')
>> grid
>> xlabel('*x*')
>> ylabel('*y*')
>> zlabel('*z*')
>> title('3D Plot')
```

对于 bar3 和 bar3h 函数，传递 y 和 z 向量，函数会显示 3D 柱状图，例如 bar3 在图 11.9 中所示。

### 图 11.8 带有网格的 3D 图

```
>> y = 1:6;
>> z = [33 11 5 9 22 30];
>> bar3(y,z)
>> xlabel('x*')
>> ylabel('y*')
>> zlabel('z*')
>> title('3D Bar')
```

![](img/bc8d48fdf2085fada03ec857f02d9145_344_1.png)

### 图 11.9 3D 柱状图

还可以传递矩阵，例如 5 x 5 螺旋矩阵（它将整数 1 到 25“螺旋”排列，或者更一般地，对于 spiral(n) 则从 1 到 n^2），如图 11.10 所示。

```
>> mat = spiral(5)
mat =
```

| 21 | 22 | 23 | 24 | 25 |
|----|----|----|----|----|
| 20 | 7 | 8 | 9 | 10 |
| 19 | 6 | 1 | 2 | 11 |
| 18 | 5 | 4 | 3 | 12 |
| 17 | 16 | 15 | 14 | 13 |

```
>> bar3(mat)
>> title('3D Spiral')
>> xlabel('x*')
>> ylabel('y*')
>> zlabel('z*')
```

![](img/bc8d48fdf2085fada03ec857f02d9145_345_0.png)

### 图 11.10 螺旋矩阵的 3D 图

同样，pie3 函数将向量中的数据显示为 3D 饼图，如图 11.11 所示。

```
>> pie3([3 10 5 2])
```

以三维显示动画图表的结果很有趣。例如，尝试使用 comet3 函数执行以下操作：

```
>> t = 0:0.001:12*pi;
>> comet3(cos(t), sin(t), t)
```

其他有趣的 3D 图表类型包括 mesh 和 surf。mesh 函数绘制 3D 点的线框网格，而 surf 函数使用颜色显示由点定义的参数曲面。MATLAB 有几个函数可用于为指定形状（例如球体和圆柱体）创建用于 (x,y,z) 坐标的矩阵。

例如，将整数 n 传递给 sphere 函数会为 x、y 和 z 矩阵创建 n + 1 x n + 1 的矩阵，然后可以将它们传递给 mesh 函数（图 11.12）或 surf 函数（图 11.13）。

![](img/bc8d48fdf2085fada03ec857f02d9145_345_1.png)

### 图 11.11 3D 饼图

### 球体的网格

![](img/bc8d48fdf2085fada03ec857f02d9145_346_0.png)

### 图 11.12 球体的网格图

### 球体的曲面图

![](img/bc8d48fdf2085fada03ec857f02d9145_346_1.png)

### 图 11.13 球体的曲面图

```
>> [x,y,z] = sphere(15);
>> size(x)
ans =
   16   16
>> mesh(x,y,z)
>> title('Mesh of sphere')
```

此外，colorbar 函数在图表右侧显示一个颜色条，显示颜色范围。

注意：颜色选项将在第 14 章中介绍。

```
>> [x,y,z] = sphere(15);
>> surf(x,y,z)
>> title('Surf of sphere')
>> colorbar
```

## 11.4 自定义图表

在 Figure 窗口中自定义图形有多种方法。单击“图表工具”图标将打开属性编辑器和图表浏览器，提供许多修改当前图表的选项。此外，还可以修改图表函数默认值中的图表属性。将函数名与帮助功能一起使用将显示该特定图表函数的所有选项。

例如，bar 和 barh 函数默认在柱状图之间设置 0.8 的“宽度”。当以 bar(x,y) 调用时，使用 0.8 的宽度。如果传递第三个参数，则它是宽度，例如 bar(x,y,width)。以下脚本使用 subplot 显示宽度的变化。宽度为 0.6 会导致柱状图之间有更多空间。宽度为 1 会使柱状图相互接触，而宽度大于 1 时，柱状图实际上会重叠。结果如图 11.14 所示。

```
barwidths.m
% Subplot to show varying bar widths
year = 2007:2011;
pop = [0.9 1.4 1.7 1.3 1.8];

for i = 1:4
    subplot(1,4,i)
    % width will be 0.6, 0.8, 1, 1.2
    barh(year, pop, 0.4 + i*.2)
    title(sprintf('Width = %.1f',0.4 + i*.2))
    xlabel('Population')
    ylabel('Year')
end
```



![](img/bc8d48fdf2085fada03ec857f02d9145_348_0.png)

**图 11.14 子图展示了柱状图中不同宽度**

![](img/bc8d48fdf2085fada03ec857f02d9145_348_1.png)

**图 11.15 爆炸饼图**

## 实践 11.3

使用帮助区域来了解如何更改面积图的基准级别（默认值为 0）。

作为自定义图表的另一个示例，饼图的部分可以从其余部分“爆炸”出来。在此示例中，两个向量被传递给 pie 函数：首先是数据向量，然后是逻辑向量，对于逻辑向量为 true 的元素将从饼图中爆炸出来（与饼图分开）。

还可以传递第三个参数——即标签的单元数组。结果如图 11.15 所示。

```
>> gradenums = [11 4 8 3 1];
>> which = gradenums == max(gradenums)
which =
     0     1     0     0     0
>> pie(gradenums,which,...
{'A','B','C','D','F'})
>> title('Largest Fraction of Grades')
```

## 11.5 句柄图形和图表属性

MATLAB 在其所有图形中使用所谓的句柄图形®。所有图形都由不同的对象组成，每个对象都分配有一个句柄。对象句柄是一个唯一的实数，用于引用该对象。

对象包括线条和文本等图形原语，以及用于定位对象的坐标轴。对象以层次结构组织，每个对象都有关联的属性。这是面向对象编程的基础：对象以层次结构组织（例如，在层次结构中，父对象在子对象之前），并且此层次结构在属性方面有影响；通常子对象从父对象继承属性。

MATLAB 中的层次结构（如帮助中的“图形对象组织”所示）可以总结如下：

![](img/bc8d48fdf2085fada03ec857f02d9145_349_0.png)

换句话说，Figure 窗口包括坐标轴，坐标轴用于定位核心对象（如 line、rectangle、text 等原语）和图表对象（用于生成不同图表类型，如柱状图和面积图）。

### 11.5.1 图表对象和属性

各种图表函数返回图表对象的句柄，然后可以将其存储在变量中。在以下示例中，plot 函数在 Figure 窗口中绘制正弦函数（如图 11.16 所示）并返回一个实数，即对象句柄。（不要试图理解用于句柄的实际数字！）

只要对象存在，此句柄将保持有效。

```
>> x = -2*pi: 1/50 : 2*pi;
>> y = sin(x);
>> hl = plot(x,y)
hl =
159.0142
>> xlabel('x')
>> ylabel('sin(x)')
```

> 注意
> 不应关闭 Figure 窗口，因为这会使对象句柄无效，因为对象不再存在！

可以使用 get 函数显示对象属性，如以下代码行所示。这将显示 Color、LineStyle、LineWidth 等属性（还有许多你可能不理解的属性——不用担心！）。

![](img/bc8d48fdf2085fada03ec857f02d9145_350_0.png)

**图 11.16 使用默认属性的正弦函数图**

```
>> get(hl)
        DisplayName: ''
        Annotation: [1 x 1 hg.Annotation]
        Color: [0 0 1]
        EraseMode: 'normal'
        LineStyle: '-'
        LineWidth: 0.5000
        Marker: 'none'
        MarkerSize: 6
        MarkerEdgeColor: 'auto'
        MarkerFaceColor: 'none'
        XData: [1 x 63 double]
        YData: [1 x 63 double]
        ZData: [1 x 0 double]
        BeingDeleted: 'off'
        ButtonDownFcn: []
        Children: [0 x 1 double]
        Clipping: 'on'
        CreateFcn: []
        DeleteFcn: []
        BusyAction: 'queue'
        HandleVisibility: 'on'
        HitTest: 'on'
        Interruptible: 'on'
        Selected: 'off'
        SelectionHighlight: 'on'
        Tag: ''
        Type: 'line'
        UIContextMenu: []
        UserData: []
        Visible: 'on'
        Parent: 158.0131
        XDataMode: 'manual'
        XDataSource: ''
        YDataSource: ''
        ZDataSource: ''
```

也可以显示特定属性。例如，要确定线宽：

```
>> get(hl,'LineWidth')
ans =
0.5000
```

可以在 MATLAB 帮助中找到对象、其属性、属性含义以及有效值。在“内容”选项卡下，单击“句柄图形属性浏览器”。然后，单击“图表对象”；可以看到几个选项。单击 Lineseries（用于使用 plot 函数创建图形），以查看属性名称列表及每个属性的简要说明。

例如，Color 属性是一个向量，按顺序存储线条颜色的红色、绿色和蓝色强度三个单独值。每个值的范围为 0（表示没有该颜色）到 1。在前面的示例中，Color 为 [0 0 1]，表示无红色、无绿色，但全蓝色——换句话说，为正弦函数绘制的线条是蓝色。Color 向量的可能值更多示例如下：

- [1 0 0] 是红色
- [0 1 0] 是绿色
- [0 0 1] 是蓝色
- [1 1 1] 是白色
- [0 0 0] 是黑色
- [0.5 0.5 0.5] 是一种灰色

get 列出的所有属性都可以使用 set 函数更改。set 函数的调用格式为

```
set(objhandle, 'PropertyName', property value)
```

例如，要将线宽从默认值 0.5 更改为 1.5：

```
>> set(hl, 'LineWidth', 2.5)
```

只要 Figure 窗口仍然打开且该对象句柄仍然有效，线条宽度就会增加。

属性也可以在原始函数调用中设置。例如，以下代码将从一开始就将线宽设置为 2.5，如图 11.17 所示。

```
>> hl = plot(x,y, 'LineWidth', 2.5);
```

![](img/bc8d48fdf2085fada03ec857f02d9145_352_0.png)

**图 11.17 线宽增加的正弦函数图**

### 实践 11.4

创建 x 和 y 向量，并使用 plot 函数绘制这些向量表示的数据点。将句柄存储在变量中，不要关闭 Figure 窗口！使用 get 检查属性，然后使用 set 更改线宽和颜色。

### 11.5.2 核心对象

MATLAB 中的核心对象是非常基本的图形原语。描述可以在 MATLAB 帮助中找到。在“内容”选项卡下，单击“句柄图形对象”，然后单击“核心图形对象”。核心对象包括：

- line（线）
- text（文本）
- rectangle（矩形）
- patch（补丁）
- image（图像）

这些都是内置函数；可以使用 help 了解每个函数的用法。

线是核心图形对象，由 plot 函数生成。以下是创建线对象、修改一些属性并将句柄保存在变量 hl 中的示例：

```
>> x = -2*pi: 1/5 : 2*pi;
>> y = sin(x) ;
>> hl = line(x,y,'LineWidth', 6, 'Color', [0.5 0.5 0.5])
hl =
   159.0405
```

如图 11.18 所示，这为正弦函数绘制了一条相当粗的灰色线。与之前一样，只要不关闭 Figure 窗口，句柄就会保持有效。该对象的一些属性如下：

```
>> get(hl)
   Color = [0.5 0.5 0.5]
   EraseMode = normal
   LineStyle = -
   LineWidth = [6]
   Marker = none
   MarkerSize = [6]
   MarkerEdgeColor = auto
   MarkerFaceColor = none
   XData = [1x63] double array
   YData = [1x63] double array
   ZData = []
   etc.
```

text 图形函数允许在 Figure 窗口中打印文本，包括使用 \speccchar 打印的特殊字符，其中 "speccchar" 是特殊字符的实际名称。对 text 函数的调用格式为

```
text(x,y,'text string')
```

![](img/bc8d48fdf2085fada03ec857f02d9145_353_0.png)

**图 11.18 修改了线宽和颜色的线对象**

![](img/bc8d48fdf2085fada03ec857f02d9145_354_0.png)

**图 11.19 带有文本框的线对象**

其中 x 和 y 是文本字符串出现的文本框左下角在图上的坐标。

要查看特殊字符的选项，在帮助的“内容”选项卡下，单击“句柄图形属性浏览器”，然后单击“核心对象”，再选择 Text。特殊字符显示在 String 属性下的表中。特殊字符包括希腊字母、箭头以及方程中常用的字符。例如，图 11.19 在文本框中显示了表示 pi 的希腊符号和一个右箭头。

```
>> x = -4:0.2:4;
>> y = sin(x);
>> hp = line(x,y,'LineWidth',3);
>> thand = text(2,0,'Sin(\pi) \rightarrow')
```

使用 get 将显示文本框的属性，例如：

```
>> get(thand)
  BackgroundColor = none
  Color = [0 0 0]
  EdgeColor = none
  EraseMode = normal
  Editing = off
  Extent = [1.95862 -0.0670554 0.901149 0.110787]
  FontAngle = normal
  FontName = Helvetica
```





```
FontSize = [10]
FontUnits = points
FontWeight = normal
HorizontalAlignment = left
LineStyle = --
LineWidth = [0.5]
Margin = [2]
Position = [2 0 0]
Rotation = [0]
String = Sin(pi*pi)
Units = data
Interpreter = tex
VerticalAlignment = middle
etc.
```

虽然指定的 Position 为 (2,0)，但 Extent 是文本框的实际范围，由于未指定 BackgroundColor 和 EdgeColor，因此不可见。可以使用 set 进行更改。例如，以下代码生成图 11.20 所示的结果：

```
>> set(thand,'BackgroundColor',[0.8 0.8 0.8],...
   'EdgeColor',[1 0 0])
```

当 Units 属性的值为 "data"（如前所示为默认值）时，文本框的 Extent 由向量 [x y width height] 给出，其中 x 和 y 是文本框左下角的坐标。

![](img/bc8d48fdf2085fada03ec857f02d9145_355_0.png)

图 11.20 修改了边缘颜色和背景颜色的文本框

![](img/bc8d48fdf2085fada03ec857f02d9145_356_0.png)

图 11.21 矩形对象

另一个核心图形对象是 rectangle，它可以添加曲率（!!）。不带任何参数调用 rectangle 函数会弹出一个 Figure 窗口（如图 11.21 所示），乍一看似乎里面没有任何内容：

```
>> rectangle = rectangle;
```

使用 get 函数将显示属性，其中一些摘录如下：

```
>> get (rectangle)
Curvature = [0 0]
FaceColor = none
EdgeColor = [0 0 0]
LineStyle = -
LineWidth = 0.5
Position = [0 0 1 1]
Type = rectangle
```

矩形的 Position 为 [x y w h]，其中 x 和 y 是左下角点的坐标，w 是宽度，h 是高度。默认矩形的 Position 为 [0 0 1 1]。默认 Curvature 为 [0 0]，表示无曲率。取值范围从 [0 0]（无曲率）到 [1 1]（椭圆）。图 11.22 显示了一个更有趣的矩形对象。

注意：属性可以在调用 rectangle 函数时设置，也可以随后使用 set 函数设置，如下所示：

```
>> rh = rectangle('Position', [0.2, 0.2, 0.5, 0.8],...
'Curvature', [0.5, 0.5]);
>> axis([0 1.2 0 1.2])
>> set(rh,'Linewidth',3,'LineStyle','-')
```

patch 函数用于创建 patch 图形对象，该对象由二维多边形组成。二维空间中的简单 patch 通过指定三个点的坐标来定义，如图 11.23 所示；在此示例中，为多边形指定了红色。

```
>> x = [0 0 0.5];
>> y = [0 0 1];
>> patch(x,y,'r')
```

patch 也可以在三维空间中定义。patch 对象由连接这些顶点的多边形的顶点和面共同定义。调用此函数的一种方式是 patch(fv)，其中 fv 是一个结构变量，包含名为 vertices 和 faces 的字段。例如，考虑一个在三维空间中有四个顶点的 patch，其坐标如下：

- (1) (0, 0, 0)
- (2) (1, 0, 0)
- (3) (0, 1, 0)
- (4) (0.5, 0.5, 1)

![](img/bc8d48fdf2085fada03ec857f02d9145_357_0.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_357_1.png)

给出点的顺序很重要，因为面描述了顶点是如何连接的。要在 MATLAB 中创建这些顶点并定义连接它们的面，我们使用一个结构变量，然后将其传递给 patch 函数。

```matlab
polyhedron.vertices = [...]
0 0 0
1 0 0
0 1 0
0.5 0.5 1];
```

```matlab
polyhedron.faces = [...
1 2 3
1 2 4
1 3 4
2 3 4];
```

```matlab
pobj = patch(polyhedron, ...
'FaceColor',[0.8 0.8 0.8], ...
'EdgeColor','black');
```

polyhedron.vertices 字段是一个矩阵，每一行表示 (x,y,z) 坐标。字段 polyhedron.faces 定义面；例如，矩阵的第一行指定从顶点 1 到顶点 2 再到顶点 3 绘制线条以形成第一个面。面颜色设置为灰色，边缘颜色设置为黑色。如图 11.24 所示，该图仅显示两个面。使用 Figure 窗口上的旋转图标，可以旋转图形以查看其他边缘，如图 11.25 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_358_0.png)

图 11.24 Patch 对象

![](img/bc8d48fdf2085fada03ec857f02d9145_359_0.png)

图 11.25 旋转后的 Patch 对象

## 11.6 绘图应用

在本节中，我们将展示一些示例，这些示例整合了图以及本书迄今介绍的许多其他概念。例如，我们将有一个函数，它接收一个 x 向量、用于创建 y 向量的函数的函数句柄，以及一个作为字符串的绘图类型单元数组，并生成图；我们还将展示从文件读取数据并绘制它们的示例。

### 11.6.1 从函数绘图

下面的函数生成一个 Figure 窗口（如图 11.26 所示），显示相同数据的不同类型的图。数据作为输入参数（作为 x 向量和创建 y 向量的函数的句柄）传递给该函数，还有一个包含图类型名称的单元数组。该函数使用包含图类型名称的单元数组生成 Figure 窗口。它为每个图类型使用 str2func 函数创建一个函数句柄。

```
plotwithcell.m
function plotxwithcell(x, fnhan, rca)
% plotxywithcell receives an x vector, the handle
% of a function (used to create a y vector), and
% a cell array with plot type names; it creates
% a subplot to show all of these plot types
% Format: plotxywithcell (x,fn handle, cell array)
lenrca = length (rca);
y = fnhan (x);
for i = 1:lenrca
    subplot (1,lenrca,i)
    funh = str2func (rca {i} );
    fnh (x,y)
    title (upper (rca {i} ))
    xlabel ('x')
    ylabel (func2str (fnhan))
end
end
```

例如，该函数可以如下调用：

```
>> anfn = @ (x) x .^ 3;
>> x = 1:2:9;
>> rca = {'bar', 'area', 'plot'};
>> plotxywithcell (x, anfn, rca)
```

该函数是通用的，适用于单元数组中存储的任意数量的图类型。

![](img/bc8d48fdf2085fada03ec857f02d9145_360_0.png)

图 11.28 子图显示不同文件类型，标题为其名称

### 11.6.2 绘制文件数据

通常需要从文件读取数据并绘制它们。通常，这需要知道文件的格式。例如，假设一家公司有两个部门 A 和 B。假设文件 ab11.dat 包含四行，分别是 2011 年每个季度两个部门的销售额（单位：百万）。例如，文件可能如下所示（格式将完全如此）：

```
A5.2B6.4
A3.2B5.5
A4.4B4.3
A4.5B2.2
```

以下脚本读取数据，并在一个 Figure 窗口中将数据绘制为柱状图。如果文件打开不成功或文件关闭不成功，脚本将打印错误消息。axis 命令用于强制 x 轴范围从 0 到 3，y 轴范围从 0 到 8，这将产生这里所示的坐标轴。默认情况下，数字 1 和 2 会显示在 x 轴上，而不是部门标签 A 和 B。set 函数更改 XTickLabel 属性，以使用单元数组 labels 中的字符串作为 x 轴刻度上的标签；gca 返回当前 Figure 中坐标轴的句柄（它代表“获取当前坐标轴”）。

```
plotdivab.m
% Reads data figures for 2 divisions of a company one
% line at a time as strings, and plots the data

fid = fopen('ab11.dat');
if fid == -1
    disp('File open not successful')
else
    for i = 1:4
        % Every line is of the form A#B#; this separates
        % the characters and converts the #'s to actual
        % numbers
        aline = fgetl(fid);
        aline = aline(2:length(aline));
        [compa rest] = strtok(aline, 'B');
        compa = str2num(compa);
        compb = rest(2:length(rest));
        compb = str2num(compb);

        % Data from every line is in a separate subplot
        subplot(1,4,i)
        bar([compa, compb])
        set(gca, 'XTickLabel', {'A', 'B'})
        axis([0 3 0 8])
        ylabel('Sales (millions)')
```



```matlab
title(sprintf('Quarter %d',i))
end
closeresult = fclose(fid);
if closeresult ~= 0
    disp('File close not successful')
end
end
```

运行此代码会生成图 11.27 所示的子图。

另一个示例是，名为 `compsales.dat` 的数据文件存储了公司各部门的销售数据（单位：百万）。文件中的每一行存储销售数字，后跟部门名称的缩写，格式如下：

- 5.2 X
- 3.3 A
- 5.8 E
- 2.9 O

图 11.28 之后的脚本使用 `textscan` 函数将此信息读入单元数组，然后使用 subplot 生成一个 Figure 窗口，以条形图和饼图的形式显示信息。

![](img/bc8d48fdf2085fada03ec857f02d9145_362_0.png)

图 11.27 具有自定义 x 轴刻度标签的子图

![](img/bc8d48fdf2085fada03ec857f02d9145_363_0.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_363_1.png)

图 11.28 来自文件数据的带标签条形图和饼图

```matlab
compsalesbarpie.m
% Reads sales figures and plots as a bar chart and a pie chart
fid = fopen('compsales.dat');

if fid == -1
    disp('File open not successful')
else
    % Use textscan to read the numbers and division codes
    % into separate elements in a cell array
    filecell = textscan(fid, '%f %s');
    % plot the bar chart with the division codes on the x ticks
    subplot(1,2,1)
    bar(filecell{1})
    xlabel('Division')
    ylabel('Sales (millions)')
    set(gca, 'XTickLabel', filecell{2})
    % plot the pie chart with the division codes as labels
    subplot(1,2,2)
    pie(filecell{1}, filecell{2})
    title('Sales in millions by division')

    closeresult = fclose(fid);
    if closeresult ~= 0
        disp('File close not successful')
    end
end
```

## 摘要

### 常见陷阱

- 忘记 subplot 按行而非按列对图进行编号
- 未意识到 subplot 函数仅在 Figure 窗口中创建一个矩阵。然后必须使用任何类型的绘图函数将该矩阵的每个部分填充为图
- 过早关闭 Figure 窗口——仅当 Figure 窗口仍然打开时才能设置属性！

### 编程风格指南

- 始终为图添加标签
- 谨慎选择图表类型以突出显示最相关的信息

| subplot | plot3 | sphere |
|---|---|---|
| barh | bar3 | cylinder |
| area | bar3h | colorbar |
| stem | pie3 | line |
| hist | comet3 | rectangle |
| pie | stem3 | text |
| comet | spiral | get set |
| movie | mesh | patch |
| getframe | surf | image |

### 练习

- 1. 创建一个包含 10 个数字的数据文件。编写一个脚本，从文件加载向量，并使用 subplot 在同一个 Figure 窗口中使用这些数据绘制面积图和茎图。（注：不需要循环。）提示用户为每个图输入标题。

- 2. 使用 subplot 显示 sin 和 cos 函数之间的差异。创建一个在 -2π 到 2π 范围内包含 100 个线性间距点的 x 向量，然后创建两个用于 sin(x) 和 cos(x) 的 y 向量。在 2 x 1 的 subplot 中，使用 plot 函数显示它们，并添加适当的标题。

- 3. 生物医学工程师正在为糖尿病患者开发胰岛素泵。为此，了解餐后胰岛素如何从体内清除非常重要。任意时刻 t 的胰岛素浓度由以下方程描述：

$C = C_0 e^{-30t/m}$

其中 C_0 为胰岛素的初始浓度，t 为时间（分钟），m 为人的体重（千克）。编写一个脚本，以图形方式显示人的体重如何影响胰岛素从体内清除所需的时间。

该脚本将在 2 x 1 的 subplot 中显示两个受试者的胰岛素浓度——一名体重 120 磅，另一名体重 300 磅。对于两者，时间应从 0 分钟以 0.1 分钟的步长递增到 4 分钟，初始浓度应为 85。每个 subplot 中将显示随时间变化的浓度，且人的体重应包含在标题中。换算系数为 1 lb = 0.4536 kg。为便于比较，两个图应使用一致的坐标轴。

- 4. 编写一个函数 `subfnfn`，它接收两个函数句柄作为输入参数，并在一个 Figure 窗口中显示这两个函数的图，标题中包含函数名。使用默认坐标轴。该函数将创建一个从 1 到 n 的 x 向量（其中 n 是 4 到 10 范围内的随机整数）。例如，如果函数如下调用：

```
>> subfnfn (@sqrt, @exp)
```

且 n 的随机整数为 9，则 Figure 窗口将如图 11.29 所示的图像所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_365_0.png)

图 11.29 使用函数句柄的 subplot

已积累并存储在文件中的海量温度数据。为了能够筛选这些数据并了解全球温度变化，可视化信息通常很有用。

- 5. 名为 avehighs.dat 的文件存储了三个地点一年中每个月的平均最高温度（四舍五入为整数）。文件中有三行；每行存储地点编号，后跟 12 个温度（可假设此格式）：

```
432 33 37 42 45 53 72 82 79 65 55 46 41
777 29 33 41 46 52 66 77 88 86 85 48 39
567 55 62 68 72 75 79 83 89 85 80 77 65
```

编写一个脚本，读取这些数据并在一个 Figure 窗口中分别绘制三个地点的温度。必须使用 for 循环来完成此操作。例如，如果数据如上一数据块所示，Figure 窗口将如图 11.30 所示。坐标轴标签和标题应如图所示。

- 6. 2006 年四个季度两个不同部门的销售额（单位：百万）存储在向量变量中，例如如下所示：

```
div1 = [4.2 3.8 3.7 3.8] ;
div2 = [2.5 2.7 3.1 3.3] ;
```

![](img/bc8d48fdf2085fada03ec857f02d9145_366_0.png)

图 11.30 使用 for 循环显示文件数据的 subplot

使用 subplot 并排显示两个部门的销售数据。哪种图表以最佳方式显示此内容？为什么？在一个图中比较两个部门。哪种图表以最佳方式显示此内容？为什么？

- 7. 创建一个在 -2π 到 2π 范围内包含 30 个线性间距点的 x 向量，然后令 y 为 sin(x)。对这些点进行茎图绘制，并将句柄存储在变量中。使用 get 查看茎图的属性，然后使用 set 更改标记的面色。

- 8. 当初始温度为 T 的物体放入温度为 S 的物质中时，根据牛顿冷却定律，t 分钟后其温度 Tt 将由公式 Tt = S + (T - S) e^(-k*t) 给出，其中 k 是取决于物体性质的常数。对于初始温度 100 和 k = 0.6，以图形方式显示 1 到 10 分钟内两种不同环境温度（50 和 20）下的结果温度。使用 plot 函数为这些环境温度绘制两条不同的线，并将句柄存储在变量中。请注意，实际会返回并存储两个函数句柄在一个向量中。使用 set 更改其中一条线的线宽。

- 9. 编写一个脚本，在 x = 2 到 x = 5 之间绘制直线 y = x，线宽为 1 到 10 之间的随机值。

- 10. 在水文学中，雨量图用于显示风暴期间的降雨强度。强度可以是每小时的降雨量，记录 24 小时期间每小时一次。创建自己的数据文件，存储 24 小时内每小时的降雨强度（单位：英寸/小时）。使用条形图显示强度。

- 11. 编写一个脚本，从文件读取 x 和 y 数据点，并使用这些点创建面积图。文件中每一行的格式为字母 'x'、空格、x 值、空格、字母 'y'、空格、y 值。必须假设数据文件严格遵循此格式，但不能假设文件中的行数已知。点的数量将出现在图标题中。脚本将循环直到到达文件末尾，使用 fgetl 将每行读取为字符串。例如，如果文件包含以下行，

```
x 0 y 1
x 1.3 y 2.2
x 2.2 y 6
x 3.4 y 7.4
```

- 12. 文件 houseafford.dat 的三行分别存储某城市的年份、中位数收入和中位数房价：美元金额以千为单位。例如，它可能如下所示：

```
2004 2005 2006 2008 2009 2010 2011
72 74 74 77 80 83 89 93
250 270 300 310 350 390 410 380
```

创建此格式的文件，然后将信息加载到矩阵中。创建一个水平堆叠条形图来显示以下信息，并添加适当的标题。注意：使用 'XData' 属性将年份放在坐标轴上，如图 11.32 所示。





图 11.31 从文件读取为字符串的 x、y 数据生成的面积图

![](img/bc8d48fdf2085fada03ec857f02d9145_368_0.png)

图 11.32 中位数收入和房价的水平堆叠条形图

![](img/bc8d48fdf2085fada03ec857f02d9145_368_1.png)

- 13. 文件 `houseafford.dat` 的三行分别存储某城市的年份、中位数收入和中位数房价。美元金额以千为单位。例如，它可能如下所示：

| 年份 | 2004 | 2005 | 2006 | 2007 | 2008 | 2009 | 2010 | 2011 |
|------|------|------|------|------|------|------|------|------|
| 中位数收入 | 72 | 74 | 74 | 77 | 80 | 83 | 89 | 93 |
| 中位数房价 | 250 | 270 | 300 | 310 | 350 | 390 | 410 | 380 |

按此格式创建文件，然后将信息加载到矩阵中。房价与收入之比称为“住房可负担性指数”。计算每一年的该指数并绘制图表。x 轴应显示年份（例如 2004 至 2011）。将图表句柄存储在变量中，并使用 get 查看属性，使用 set 至少更改一个属性。

- 14. 快速调查你的朋友，找出谁喜欢奶酪披萨、意大利香肠披萨或蘑菇披萨（没有其他可能性：每个人必须从这三种中选一种）。绘制一个饼图来显示每种披萨的偏好百分比！给这个披萨图的每一块加上标签！

- 15. 某工学院各系的教职员工人数如下：

| 系别 | 教职员工人数 |
|------------|-----------------|
| ME | 22 |
| BME | 45 |
| CE | 23 |
| EE | 33 |

尝试至少三种不同的图表类型以图形方式展示这些信息。确保你的图表有适当的标题、标签和图例。哪种类型效果最好，为什么？

- 16. 某架飞机主要部件的重量是飞机设计中的重要考量因素。部件至少包括机翼、尾部、机身和起落架。创建一个包含这些重量值的数据文件。从文件加载数据并创建一个饼图，显示每个部件的重量百分比。

- 17. 创建一个 x 向量，然后基于 x 创建两个不同的向量（y 和 z）。带图例绘制它们。使用 help legend 了解如何在图表上定位图例本身，并尝试不同的位置。

- 18. 风寒指数（WCF）衡量在给定空气温度（T，华氏度）和风速（V，英里/小时）下感觉有多冷。WCF 的一个公式是

```
WCF = 35.7 + 0.6 T - 35.7 (V^0.16) + 0.43 T (V^0.16)
```

尝试不同的图表类型来显示不同风速和温度下的 WCF。

- 19. 编写一个脚本，在一个 Figure 窗口中三次绘制 sin 函数，使用红色、绿色和蓝色。

- 20. 尝试 comet 函数。输入 help comet 时尝试给出的示例，然后使用 comet 动画化你自己的函数。

- 21. 尝试 comet3 函数。输入 help comet3 时尝试给出的示例，然后使用 comet3 动画化你自己的函数。

- 22. 研究 scatter 和 scatter3 函数。

- 23. 指数函数和自然对数函数是反函数。这在函数图像方面意味着什么？在一个 Figure 窗口中显示这两个函数并将它们区分开来。

- 24. 风力涡轮机每年产生的电量存储在一个文件中。发电量由多种因素决定，其中包括涡轮机叶片直径（英尺）和风速（mph）。文件的每一行存储叶片直径、风速和当年的近似发电量。例如，

| 叶片直径 | 风速 | 年发电量 |
|----------------|---------------|-----------------------|
| 5 | 5 | 406 |
| 5 | 10 | 3250 |
| 5 | 15 | 10970 |
| 5 | 20 | 26000 |
| 10 | 5 | 1625 |
| 10 | 10 | 13000 |
| 10 | 15 | 43875 |
| 10 | 20 | 104005 |
| 20 | 5 | 6500 |
| 20 | 10 | 52000 |
| 20 | 15 | 175500 |
| 20 | 20 | 461000 |

- 25. 创建此文件，并确定如何以图形方式显示这些数据。在 MATLAB 帮助中，在“内容”选项卡下，单击“按类别分类的函数”，然后是“图形”，然后是“句柄图形”，然后是 text，以获取 text 函数的 MATLAB 函数参考（这比单纯输入 "help text" 有用得多）。通读此内容，然后在最底部单击“文本属性”以获取属性描述。创建一个图表，然后使用 text 函数在其中添加一些文本，包括一些 \specchar 命令来增大字体大小并打印一些希腊字母和符号。

- 26. 生产小部件的成本包括初始设置成本加上每个小部件的额外成本，因此每个小部件的总生产成本随生产数量的增加而降低。总收入是每个售出小部件的固定美元金额，因此收入随销售数量的增加而增加。盈亏平衡点是生产并销售的小部件数量，此时总生产成本等于总收入。生产成本可能是 5000 美元加上每个小部件 3.55 美元，小部件每个售价 10 美元。编写一个脚本，使用 solve（见第 15 章）找到盈亏平衡点，然后在 1 到 1000 个小部件的一个图表上绘制生产成本和收入函数。使用 text 在图表上打印盈亏平衡点。

- 27. 创建一个矩形对象，并使用 axis 函数更改坐标轴，以便轻松查看矩形。更改 Position、CurveColor、LineStyle 和 LineWidth。尝试 Curvature 的不同值。

- 28. 编写一个函数，为从 $-\pi$ 到 $\pi$、步长为 0.1 的 x 值绘制 cos(x)，使用黑色星号（*）。它将在一个 Figure 窗口中横向这样做三次，使用不同的线宽。（注意 即使单独绘制点而不是实线，线宽属性也会改变这些点的大小。）如果未向函数传递参数，线宽将为 1、2 和 3。否则，如果向函数传递了一个参数，它是这些值的乘数（例如，如果传递 3，线宽将为 3、6 和 9）。线宽将打印在图表的标题中。

- 29. 编写一个脚本，创建图 11.33 所示的矩形，其内部有一个圆角矩形，圆角矩形内部有文本。Figure 窗口的坐标轴和尺寸应如图所示（你应根据图中显示的坐标轴近似位置）。字符串的字体大小为 20。内部矩形的圆角程度为 [0.5, 0.5]。

- 30. 编写一个脚本，显示具有不同圆角程度和线宽的矩形，如图 11.34 所示。该脚本将在循环中创建一个 $2 \times 2$ 子图来显示矩形。在所有子图中，x 轴和 y 轴均从 0 到 1.4。同样，在所有子图中，矩形的左下角位于 (0.2, 0.2)，长度和宽度均为 1。线宽 1 显示在每个图的标题中。第一个图的圆角程度为 [0.2, 0.2]，然后是 [0.4, 0.4]、[0.6, 0.6]，最后是 [0.8, 0.8]。请回顾，subplot 函数按行对元素编号。

![](img/bc8d48fdf2085fada03ec857f02d9145_371_0.png)

图 11.33 带文本框的嵌套矩形

![](img/bc8d48fdf2085fada03ec857f02d9145_372_0.png)

- 31. 编写一个脚本，从圆角矩形开始。将 x 轴和 y 轴从默认值更改为 0 到 3。在 for 循环中，10 次向位置向量的所有元素添加 0.1（这将每次更改矩形的位置和大小）。创建一个由生成的矩形组成的电影。最终结果应类似于图 11.35 所示的图表。

![](img/bc8d48fdf2085fada03ec857f02d9145_372_1.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_373_0.png)

图 11.36 带黑色边缘的补片对象

- 32. 编写一个脚本，创建一个仅具有三个顶点和一个连接它们的面的二维补片对象。三个顶点的 x 和 y 坐标将是 0 到 1 范围内的随机实数。用于边缘的线条应为黑色，宽度为 3，面应为灰色。坐标轴（x 轴和 y 轴）应从 0 到 1。例如，根据随机数的不同，Figure 窗口可能类似于图 11.36。

- 33. 使用 patch 函数，创建一个单位尺寸的黑色盒子（因此将有八个顶点和六个面）。将边缘颜色设置为白色，以便在旋转图形时可以看到边缘。

- 34. 编写一个名为 drawpatch 的函数，接收三个点的 x 和 y 坐标作为输入参数。如果这些点不全在同一条直线上，则使用这三个点绘制一个三角形；如果它们全在同一条直线上，则修改其中一个点的坐标，然后绘制生成的补片。为此，它使用两个子函数。它两次调用子函数 findlin，先求点 1 与点 2 之间直线的斜率和 y 截距，再求点 2 与点 3 之间直线的斜率和 y 截距（例如，y = mx + b 形式中的 m 和 b 值）。然后它调用子函数 issamelin 来判断这两条直线是否相同。如果相同，则修改点 3。接着它绘制一个面为绿色、边为红色的补片。两个子函数都使用结构体（用于点和直线）（图 11.37）。例如，

```
>> drawpatch(2,2,4,4,6,5,1)
```



![](img/bc8d48fdf2085fada03ec857f02d9145_374_0.png)

图 11.37 带红色边缘的补丁

![](img/bc8d48fdf2085fada03ec857f02d9145_374_1.png)

图 11.38 曲棍球场

- 35. 曲棍球场看起来像一个带有曲率的矩形。如图 11.38 所示，绘制一个曲棍球场。
- 36. 使用 cylinder 函数创建 x、y 和 z 矩阵，并将它们传递给 surf 函数以获取曲面图。尝试不同的 cylinder 参数。
- 37. 打开帮助，学习如何绘制等高线图。

# 线性代数方程的矩阵表示

- 线性代数方程
- 符号数学
- 矩阵相等
- 方阵
- 主对角线
- 对角矩阵
- 迹
- 单位矩阵
- 带状矩阵
- 三对角矩阵
- 下三角矩阵
- 上三角矩阵
- 对称矩阵
- 数组运算
- 矩阵加法
- 矩阵减法
- 标量乘法
- 数组乘法
- 矩阵乘法
- 内维度
- 外维度
- 矩阵逆
- 矩阵增广
- 点积
- 叉积或外积
- 系数
- 未知数
- 解集
- 代入法
- 行列式
- 高斯消元法
- 高斯-约当消元法
- 消元
- 初等行变换
- 前向消元
- 回代
- 约化行阶梯形
- 反对称

- 12.1 矩阵定义 ............ 368
- 12.2 线性代数方程组的矩阵解 ............ 381

线性代数方程是形式为

```
a₁x₁ + a₂x₂ + a₃x₃ + ... + aₙxₙ = b
```

这种形式的方程组的解在许多应用中都很重要。在 MATLAB® 产品中，求解方程组基本有两种方法：

- 使用矩阵表示
- 使用 solve 函数（属于 Symbolic Math Toolbox™ 的一部分）

在本章中，我们首先探讨矩阵和向量运算，然后利用这些运算求解线性代数方程。*符号数学* 的使用（包括 solve 函数）将在第 15 章中介绍。

## 12.1 矩阵定义

如前所述，*矩阵*可以看作是一个既有行又有列的值表。矩阵 A（有时写作 [A]）的一般形式如下：

```
A = [ d11 d12 ... d1n
      d21 d22 ... d2n
      .   .       .
      .   .       .
      .   .       .
      dm1 dm2 ... dmn ] = aij i = 1, ..., m; j = 1, ..., n
```

该矩阵有 m 行 n 列，因此大小为 m × n。

向量是矩阵的一种特殊情况，其中一个维度（m 或 n）为 1。*行向量*是一个 1 × n 矩阵。*列向量*是一个 m × 1 矩阵。*标量*是矩阵的一种特殊情况，其中 m 和 n 均为 1，因此它是一个单值或一个 1 × 1 矩阵。

### 12.1.1 矩阵属性

在本节中，我们将定义矩阵的一些特殊属性。

只有当所有对应元素都相等时，两个矩阵才被认为相互*相等*。为此，它们的大小也必须相同。定义为：若对所有 i, j 均有 aij = bij，则 [A] = [B]。

### 编程概念

要测试两个矩阵是否相等，可将两个矩阵传递给一个函数：如果相同则返回逻辑真（1），如果不同或大小不相同则返回逻辑假（0）。编写自定义函数时，首先将标志设置为 1，表示*逻辑真*。如果两个矩阵大小不同，则将标志设置为 0，表示*假*。否则，使用嵌套的 *for* 循环，将第一个矩阵参数 *mata* 中的每个元素与 *matb* 中的对应元素进行比较；如果不同，则将标志设置为 0，表示*假*。

```
mysequal.m
function mflag = mysequal(mata,matb)
% mysequal receives two matrices and returns
% logical 1 if they are equal or 0 if not
% Format: mysequal(matrix1, matrix2)

% Assume true until & unless found to be false
myflag = logical(1);
[r c] = size(mata);
if all(size(mata) ~= size(matb))
    myflag = logical(0);
else
    for i=1:r
        for j=1:c
            if mata(i,j) ~= matb(i,j)
                myflag = logical(0);
            end
        end
    end
end
end

>> mata = [2 5 8; 1 3];
>> matb = [2 3 8; 1 2 3];
>> myisequal(mata,matb)
ans =
  1
```

### 高效方法

在 MATLAB 中，如前所述，isequal 函数也可以完成此操作：

```
>> isequal(mata,matb)
ans =
  1
```

此外，如果两个矩阵大小不同，isequal 函数将返回逻辑假（0）。

### 12.1.2 方阵

如果矩阵的行数和列数相同（例如，m == n），则该矩阵为方阵。本节后面的定义仅适用于方阵。

方阵的主对角线是行索引和列索引相同的元素 a_ii 的集合，即从左上角元素到右下角元素。例如，对于以下矩阵，该数字集为 1、6、11 和 16。

```
[ 1  2  3  4 ]
[ 5  6  7  8 ]
[ 9 10 11 12 ]
[13 14 15 16 ]
```

这有时简称为*对角线*。

如果不在对角线上的所有值均为 0，则方阵是*对角矩阵*。然而，对角线上的数字不必全部非零，尽管通常如此。数学上，这表示为 $i \neq j$ 时 $a_{i,j} = 0$。以下是对角矩阵的示例：

```
[ 4  0  0 ]
[ 0  9  0 ]
[ 0  0  5 ]
```

MATLAB 具有 `diag` 函数，可将矩阵的对角线作为列向量返回；转置则会得到行向量。

```
>> mymat = reshape(1:16,4,4)'
mymat =
   1   2   3   4
   5   6   7   8
   9  10 11 12
  13 14 15 16

>> diag(mymat)'
ans =
   1   6  11  16
```

`diag` 函数还可用于获取长度为 $n$ 的向量，并创建一个 $n \times n$ 方阵对角矩阵，将向量中的值放在对角线上：

```
>> v = 1:4;
>> diag(v)
ans =
   1   0   0   0
   0   2   0   0
   0   0   3   0
   0   0   0   4
```

因此，`diag` 函数有两种用法：（1）传递一个矩阵，它返回一个向量；（2）传递一个向量，它返回一个矩阵！

### 练习 12.1

编写一个名为 `isdiagonal` 的函数，如果方阵是对角矩阵则返回逻辑真（1），否则返回逻辑假（0）。

方阵的**迹**是对角线上所有元素之和。例如，使用 *v* 创建的对角矩阵的迹为 1 + 2 + 3 + 4，即 10。

### 快速问题！

如何计算方阵的迹？答案：请参见以下编程概念和高效方法。

### 编程概念

要计算方阵的迹，只需要一个循环，因为我们所指的矩阵元素仅具有下标 (i, i)。确定大小后，循环变量可以从 1 迭代到行数，也可以从 1 迭代到列数（两者无关紧要，因为它们的值相同）。以下函数计算并返回方阵的迹；如果矩阵参数不是方阵，则返回空向量。

```
mytrace.m
function outsum = mytrace(mymat)
% mytrace calculates the trace of a square matrix
% or an empty vector if the matrix is not square
% Format: mytrace (matrix)

[r c] = size (mymat);
if r == c
    outsum = [];
else
    outsum = 0;
    for i = 1:r
        outsum = outsum + mymat (i,i);
    end
end
end

>> mymat = reshape(1:16,4,4)'
mymat =
 1  2  3  4
 5  6  7  8
 9 10 11 12
13 14 15 16

>> mytrace(mymat)
ans =
 34
```

### 高效方法

在 MATLAB 中，有内置函数 trace 可用于计算方阵的迹：

```
>> trace(mymat)
ans =
34
```

> **注意**
> i 是 MATLAB 中内置的 -1 的平方根，因此创建单位矩阵的函数使用另一个名称：eye，其发音类似 "i"（...明白吗？）。

如果对 i == j 有 a_ij = 1，对 i ~= j 有 a_ij = 0，则方阵是**单位矩阵**，记为 [I]。换句话说，对角线上的所有数字均为 1，其余均为 0。以下是一个 3 × 3 单位矩阵：

![](img/bc8d48fdf2085fada03ec857f02d9145_380_0.png)

请注意，任何单位矩阵都是对角矩阵的一种特殊情况。

单位矩阵非常重要且有用。MATLAB 有内置函数 eye，可根据 n 的值创建一个 n × n 单位矩阵：

```
>> eye(5)
ans =
 1 0 0 0 0
 0 1 0 0 0
 0 0 1 0 0
 0 0 0 1 0
 0 0 0 0 1
```

几种特殊情况的矩阵与对角矩阵相关。

**带状矩阵**是除主对角线及其相邻（上方和下方）其他对角线外全为 0 的矩阵。例如，以下矩阵除三条对角线组成的带外全为 0；这是一种特殊的带状矩阵，称为三对角矩阵。

![](img/bc8d48fdf2085fada03ec857f02d9145_380_1.png)

**下三角矩阵**在主对角线以上全为 0。例如，

![](img/bc8d48fdf2085fada03ec857f02d9145_380_2.png)




上三角矩阵在主对角线下方全为 0。例如，

```
[ 1 2 3 4 ]
[ 0 6 7 8 ]
[ 0 0 11 12 ]
[ 0 0 0 16 ]
```

对角线和下半部分或上半部分可以有 0，但仍可分别称为下三角矩阵或上三角矩阵。

## 高效方法

MATLAB 提供了 triu 和 tril 函数，可将矩阵转换为上三角矩阵或下三角矩阵，方法是将相应元素替换为 0。

```
>> mymat
mymat =
   1   2   3   4
   5   6   7   8
   9  10  11  12
  13  14  15  16

>> triu(mymat)
ans =
   1   2   3   4
   0   6   7   8
   0   0  11  12
   0   0   0  16

>> tril(mymat)
ans =
   1   0   0   0
   5   6   0   0
   9  10  11  0
  13  14  15  16
```

## 编程概念

如果不使用 triu 或 tril，则需要使用嵌套循环来完成此操作。

如果对所有 i, j 都有 a_ij = a_ji，则方阵是对称矩阵。换句话说，对角线两侧相对的所有值必须相互相等。在此示例中，对角线两侧有三对值，且均相等（即 2、9 和 4）。

[ 1 2 9 ]
[ 2 5 4 ]
[ 9 4 6 ]

## 练习 12.2

对于以下矩阵：

```
A       B       C
[4 3]   [1 2 3] [ 1 4 2 ]
[0 1]   [4 5 6] [ 0 1 3 ]
        [       ] [ 2 3 6 ]
```

哪些相等？哪些是方阵？

对于所有方阵：

- 计算迹。
- 哪些是对称矩阵？
- 哪些是对角矩阵？
- 哪些是下三角矩阵？
- 哪些是上三角矩阵？

### 12.1.3 数组运算

如第 5 章所示，按项或按元素应用的运算符（意味着矩阵大小必须相同）有时称为数组运算。这些运算包括加法、减法、乘法、除法和幂运算。

**矩阵加法**是指按元素逐个相加两个矩阵，这意味着它们必须大小相同。在数学上，这表示为 c_ij = a_ij + b_ij。在 MATLAB 中，这是通过 + 运算符完成的。类似于矩阵加法，矩阵减法是指按项逐个相减，因此在数学上，c_ij = a_ij - b_ij。这在大多数语言中也可以使用嵌套 for 循环完成，或在 MATLAB 中使用 -（减）运算符完成。

**标量乘法**是指将每个元素乘以一个标量（一个数）。这在大多数语言中也可以使用嵌套 for 循环完成，或在 MATLAB 中使用 * 运算符完成。

在 MATLAB 中，若要按元素逐个相乘矩阵（这*不是*矩阵乘法！），则使用 .* 运算符，且矩阵必须具有相同的维度。这称为数组乘法，因为它是一种数组运算（按项逐个）。

```
>> A = [1:3:4 6];
>> B = [100 10 1; 10 100 1];
>> C = A .* B
C =
   100   20   3
   40  500   6
```

### 12.1.4 矩阵乘法

矩阵乘法不表示按项逐个相乘；它不是数组运算。矩阵乘法有非常具体的含义。首先，要将矩阵 A 与矩阵 B 相乘得到矩阵 C，A 的列数必须与 B 的行数相同。如果矩阵 A 的维度为 m x n，则意味着矩阵 B 的维度必须为 n x 某个值；我们将其称为 p。

我们说内维度必须相同。结果矩阵 C 的行数与 A 相同，列数与 B 相同（即外维度 m x p）。在数学记法中，

[A]_{m x n}[B]_{n x p} = [C]_{m x p}

这仅定义了 C 的大小。

矩阵 C 的元素定义为 A 的行与 B 的列中对应元素的乘积之和，换句话说，

c_{ij} = \sum_{k=1}^{n} a_{ik} b_{kj}

在以下示例中，A 是 2 x 3，B 是 3 x 4；内维度均为 3，因此可以进行矩阵乘法。C 的大小为外维度 2 x 4。C 中的元素是使用刚才描述的求和得到的。C 的第一行是使用 A 的第一行和 B 的列依次得到的。例如，C(1,1) 为 3*1 + 8*4 + 0*0，即 35。C(1,2) 为 3*2 + 8*5 + 0*2，即 46。

![](img/bc8d48fdf2085fada03ec857f02d9145_383_0.png)

## 编程概念

要将两个矩阵相乘，需要三个嵌套 for 循环。两个外层循环遍历 C（即 m x p）的行和列。对于 C 中的每个元素（c_ij），内层循环对 k 从 1 到 N 的值求和 a_ik * b_kj。以下脚本将完成此操作：

```
mymatmult.m
% This script demonstrates matrix multiplication
A = [3 8 0; 1 2 5];
B = [1 2 3 1; 4 5 1 2; 0 2 3 0];
[m n] = size(A);
[nb p] = size(B);
if n ~= nb
   disp('Cannot perform this matrix multiplication')
else
   % Preallocate C
   C = zeros(m,p);
   % Outer 2 loops iterate through the elements in C
   % which has dimensions m by p
   for i = 1:m
      for j = 1:p
         % Inner loop performs the sum for each
         % element in C
         mysum = 0;
         for k = 1:n
            mysum = mysum + A(i,k) * B(k,j);
         end
         C(i,j) = mysum;
      end
   end
   % display C
   C
end
```

```
>> mymatmult
C =
   35   46   17   19
    9   22   20    5
```

## 高效方法

在 MATLAB 中，* 运算符将执行此矩阵乘法：

```
>> A = [3 8 0; 1 2 5];
>> B = [1 2 3 1; 4 5 1 2; 0 2 3 0];
>> C = A * B
C =
   35   46   17   19
    9   22   20    5
```

## 快速问题！

如果矩阵 M 与单位矩阵（适当大小）相乘会发生什么？

答案：为了使大小合适，单位矩阵的维度应与 M 的列数相同。乘法结果始终是原始矩阵 M（因此，这类似于将标量乘以 1）。

```
>> A = [3 8 0; 1 2 5]
```

```
A =
3   8   0
1   2   5
```

```
>> A * eye(3)
```

```
ans =
3   8   0
1   2   5
```

```
>> B = [1 2 3 1; 4 5 1 2; 0 2 3 0]
```

```
B =
1   2   3   1
4   5   1   2
0   2   3   0
```

```
>> [x c] = size(B);
```

```
>> B * eye(c)
```

```
ans =
1   2   3   1
4   5   1   2
0   2   3   0
```

## 练习 12.3

手动计算这两个矩阵的乘积，然后在 MATLAB 中验证结果。

```
A = [1 3; 4 2]      B = [2 1; -1 3]
```

### 12.1.5 矩阵运算

矩阵有几种常见运算，其中一些我们已经见过。这些包括矩阵转置、矩阵增广和数组运算。

矩阵转置交换矩阵的行和列。对于矩阵 A，其转置记为 Aᵀ。例如，如果

```
A = [1 2 3; 4 5 6]
```

那么

```
Aᵀ = [1 4; 2 5; 3 6]
```

在 MATLAB 中，如我们所见，有一个内置转置运算符——撇号。

如果将矩阵 A 与另一个矩阵相乘的结果是单位矩阵 I，则第二个矩阵是矩阵 A 的**逆**。矩阵 A 的逆记为 A⁻¹，因此

[A][A⁻¹] = [I]

实际上手动计算矩阵的逆 A⁻¹ 并不容易。不过，MATLAB 有一个 inv 函数来计算矩阵逆。例如，这里创建了一个矩阵，求出其逆，然后将其与原始矩阵相乘以验证乘积确实是单位矩阵：

```
>> a = [1 2; 2 2]
a =
  1   2
  2   2

>> aInv = inv(a)
aInv =
-1.0000   1.0000
 1.0000  -0.5000

>> a * aInv
ans =
  1     0
  0     1
```

**矩阵增广**是指在原始矩阵中添加列。例如，矩阵 A

| 1 | 3 | 7 |
|---|---|---|
| 2 | 5 | 4 |
| 9 | 8 | 6 |

可能与 3 x 3 单位矩阵增广：

| 1 | 3 | 7 | 1 | 0 | 0 |
|---|---|---|---|---|---|
| 2 | 5 | 4 | 0 | 1 | 0 |
| 9 | 8 | 6 | 0 | 0 | 1 |

有时在数学中会显示竖线以指示矩阵已被增广。在 MATLAB 中，矩阵增广可以使用方括号连接两个矩阵来完成。方阵 a 与具有与矩阵 a 相同大小的单位矩阵连接：

```
>> a = [1 3 7; 2 5 4; 9 8 6]
a =
  1   3   7
  2   5   4
  9   8   6
```




```
>> [a eye(size(a))]
ans =
  1   3   7   1   0   0
  2   5   4   0   1   0
  9   8   6   0   0   1
```

当然，正如我们已经看到的，一开始就将矩阵预分配到正确的维度更高效。特别是对于大型矩阵，以这种方式增大矩阵效率低下。

### 12.1.6 向量运算

由于向量只是矩阵的特殊情况，之前描述的矩阵运算（加法、减法、标量乘法、乘法、转置）同样适用于向量，只要维度正确即可。

对于向量，我们已经看到，行向量的转置是列向量，列向量的转置是行向量。

要相乘向量，它们必须具有相同数量的元素，但一个必须是行向量，另一个必须是列向量。例如，对于列向量 c 和行向量 r：

```
c = [5; 3; 7; 1]   r = [6 2 3 4]
```

请注意，r 是 1 x 4，c 是 4 x 1。回顾一下，要相乘两个矩阵，

```
[A]_{m x n} [B]_{n x p} = [C]_{m x p}
```

所以

```
[r]_{1 x 4} [c]_{4 x 1} = [s]_{1 x 1}
```

或者，换句话说，一个标量：

```
[6 2 3 4] [5; 3; 7; 1] = 6 * 5 + 2 * 3 + 3 * 7 + 4 * 1 = 61
```

而 [c]_{4 x 1} [r]_{1 x 4} = [M]_{4 x 4}，或者说，一个 4 x 4 矩阵：

```
[5; 3; 7; 1] [6 2 3 4] = [30 10 15 20; 18 6 9 12; 42 14 21 28; 6 2 3 4]
```

在 MATLAB 中，这些运算使用 `*` 运算符来完成，它是矩阵乘法运算符。首先，创建列向量 `c` 和行向量 `r`。

```
>> c = [5 3 7 1]';
>> r = [6 2 3 4];
>> r * c
```

ans =
   61

```
>> c * r
```

ans =
   30   10   15   20
   18    6    9   12
   42   14   21   28
    6    2    3    4

### 点积和叉积

还有专门针对向量的运算：点积和叉积。两个向量 a 和 b 的点积，或内积，写作 a·b，定义为

$a_1b_1 + a_2b_2 + a_3b_3 + ... + a_nb_n = \sum_{i=1}^n a_ib_i$

换句话说，这就像将行向量 a 与列向量 b 进行矩阵乘法一样；结果是一个标量。可以使用 `*` 运算符并转置第二个向量来完成，也可以在 MATLAB 中使用 dot 函数：

```
>> vec1 = [4 2 5 1];
>> vec2 = [3 6 1 2];
>> vec1 * vec2'
```

ans =
   31

```
>> dot(vec1,vec2)
```

ans =
   31

两个向量 a 和 b 的叉积或外积 a × b 仅在 a 和 b 都是三维空间中的向量时才有定义，这意味着两者都必须有三个元素。它可以定义为将 a 的元素以特定方式组成的矩阵与列向量 b 进行矩阵乘法，如下所示：

$a \times b = \begin{bmatrix} 0 & -a_3 & a_2 \\ a_3 & 0 & -a_1 \\ -a_2 & a_1 & 0 \end{bmatrix} \begin{bmatrix} b_1 \\ b_2 \\ b_3 \end{bmatrix} = [a_2b_3 - a_3b_2, a_3b_1 - a_1b_3, a_1b_2 - a_2b_1]$

MATLAB 有内置函数 cross 来完成此操作。

```
>> vec1 = [4 2 5];
>> vec2 = [3 6 1];
>> cross(vec1,vec2)
ans =
-28  11  18
```

## 12.2 线性代数方程组的矩阵解

线性代数方程是形式如下的方程

a₁x₁ + a₂x₂ + a₃x₃ + ... + aₙxₙ = b

其中 a 为常数系数，x 为未知数，b 为常数。解是满足方程的一组数字。例如，

4x₁ + 5x₂ - 2x₃ = 16

这是一个包含三个未知数 x₁、x₂ 和 x₃ 的方程。该方程的一个解是 x₁ = 3、x₂ = 4、x₃ = 8，因为 4 * 3 + 5 * 4 - 2 * 8 等于 16。

线性代数方程组是形式如下的一组方程：

a₁₁x₁ + a₁₂x₂ + a₁₃x₃ + ... + a₁ₙxₙ = b₁
a₂₁x₁ + a₂₂x₂ + a₂₃x₃ + ... + a₂ₙxₙ = b₂
a₃₁x₁ + a₃₂x₂ + a₃₃x₃ + ... + a₃ₙxₙ = b₃
:
:
:
aₘ₁x₁ + aₘ₂x₂ + aₘ₃x₃ + ... + aₘₙxₙ = bₘ

这称为 m x n 方程组；有 m 个方程和 n 个未知数。

由于矩阵乘法的工作方式，这些方程可以表示为矩阵形式 A x = b，其中 A 是系数矩阵，x 是未知数的列向量，b 是方程右侧常数的列向量：

```
A [ a₁₁ a₁₂ a₁₃ ... a₁ₙ ]   [ x₁ ]   [ b₁ ]
  [ a₂₁ a₂₂ a₂₃ ... a₂ₙ ]   [ x₂ ]   [ b₂ ]
  [ a₃₁ a₃₂ a₃₃ ... a₃ₙ ]   [ x₃ ] = [ b₃ ]
  [ ...  ...  ... ... ... ]   [ ...]   [ ...]
  [ aₘ₁ aₘ₂ aₘ₃ ... aₘₙ ]   [ xₙ ]   [ bₘ ]
```

解集是方程组所有可能解的集合（求解方程的所有未知数取值集合）。所有线性方程组都有以下情况之一：

- 无解
- 唯一解
- 无穷多解

*线性代数*学科的主要概念之一是求解（或尝试求解）线性代数方程组的不同方法。MATLAB 有许多函数可以协助此过程。

一旦方程组写成矩阵形式，我们想要做的就是求解关于未知数 *x* 的方程 *Ax = b*。为此，我们需要将 *x* 隔离在等式的一侧。如果我们使用标量，则需要将等式两边都除以 *A*。事实上，使用 MATLAB 我们可以使用 **左除** 运算符来做到这一点。但是，大多数语言无法对矩阵这样做，因此我们改为将等式两边乘以系数矩阵 *A* 的逆：

```
A⁻¹ A x = A⁻¹ b
```

然后，因为将矩阵与其逆相乘得到单位矩阵 *I*，并且将任何矩阵与 *I* 相乘得到原始矩阵，我们有：

```
I x = A⁻¹b
```

或

```
x = A⁻¹b
```

这意味着未知数的列向量 *x* 可以通过矩阵 *A* 的逆乘以列向量 *b* 得到。因此，如果我们能找到 *A* 的逆，就可以求解 *x* 中的未知数。

例如，考虑以下带有三个未知数（*x₁*、*x₂* 和 *x₃*）的方程：

```
4x₁ - 2x₂ + 1x₃ = 7
1x₁ + 1x₂ + 5x₃ = 10
-2x₁ + 3x₂ - 1x₃ = 2
```

我们将其写成 *Ax = b* 的形式，其中 *A* 是系数矩阵，*x* 是未知数 *xₙ* 的列向量，*b* 是方程右侧值的列向量：

```
      A           x           b
[ 4  -2   1 ] [x₁]       [ 7 ]
[ 1   1   5 ] [x₂]  =   [10 ]
[-2   3  -1 ] [x₃]       [ 2 ]
```

解则为 *x = A⁻¹b*。在 MATLAB 中有两种简单的方法来求解此问题。可以使用内置函数 *inv* 获取 *A* 的逆，然后将其乘以 *b*，或者可以使用左除运算符。

```
>> A = [4 -2 1; 1 1 5; -2 3 -1];
>> b = [7;10;2];
>> x = inv(A) * b
x =
   3.0244
   2.9512
   0.8049
>> x = A\b
x =
   3.0244
   2.9512
   0.8049
```

### 12.2.1 求解 2 x 2 方程组

虽然在 MATLAB 中这可能看起来很简单，但一般来说，求解方程组的解并不容易。然而，2 x 2 方程组相当直接，并且有几种求解这些方程组的方法，MATLAB 为这些方法提供了内置函数。

考虑以下 2 x 2 方程组：

```
x1 + 2x2 = 2
2x1 + 2x2 = 6
```

首先，为了可视化解，我们将两个方程都改写为直线方程，形式为 y = mx + b（将 x1 改为 x，x2 改为 y）：

| x + 2y = 2 | -> 2y = -x + 2 | -> y = -0.5x + 1 |
| --- | --- | --- |
| 2x + 2y = 6 | -> 2y = -2x + 6 | -> y = -x + 3 |

在 MATLAB 中，我们可以使用脚本绘制这些直线；结果如图 12.1 所示。

```
% Plot a 2 by 2 system as straight lines
x = -2:5;
y1 = -0.5 * x + 1;
y2 = -x + 3;
plot(x,y1,x,y2)
axis([-2 5 -4 6])
xlabel('x')
ylabel('y')
title('Visualize 2 x 2 system')
```

直线的交点是 (4, -1)。换句话说，x = 4 且 y = -1。换回 x1 和 x2，我们有 x1 = 4 且 x2 = -1。这使我们能够可视化解。

![](img/bc8d48fdf2085fada03ec857f02d9145_392_0.png)

**图 12.1** 将 $2 \times 2$ 方程组可视化为直线

该方程组的矩阵形式为：

$$ \begin{bmatrix} 1 & 2 \\ 2 & 2 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 2 \\ 6 \end{bmatrix} $$

我们已经知道解是 $x = A^{-1} b$，因此如果我们能找到 A 的逆，就可以求解这个方程组。求解 $2 \times 2$ 矩阵逆的一种方法涉及计算 *行列式* D。

对于 $2 \times 2$ 矩阵

$$ A = \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{bmatrix} $$

行列式 D 定义为：

$$ D = \begin{vmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{vmatrix} = a_{11}a_{22} - a_{12}a_{21} $$

它使用矩阵系数周围的竖线书写，定义为对角线上数值的乘积减去另外两个数的乘积。

对于 $2 \times 2$ 矩阵，矩阵逆用 D 定义为

$$ A^{-1} = \frac{1}{D} \begin{bmatrix} a_{22} & -a_{12} \\ -a_{21} & a_{11} \end{bmatrix} $$

**注意**

如果行列式 D 为 0，则无法找到矩阵 A 的逆。

因此，逆是将标量 1/D 乘以前一个矩阵中的每个元素的结果。请注意，这不是矩阵 A，而是使用 A 的元素以以下方式确定：对角线上的值互换，并对另外两个值使用求反运算。

对于我们的系数矩阵，

$$ A = \begin{bmatrix} 1 & 2 \\ 2 & 2 \end{bmatrix}, \quad D = \begin{vmatrix} 1 & 2 \\ 2 & 2 \end{vmatrix} = 1 * 2 - 2 * 2 \text{ or } -2 $$

所以

$$ A^{-1} = \frac{1}{1 * 2 - 2 * 2} \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix} = \frac{1}{-2} \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix} = \begin{bmatrix} -1 & 1 \\ 1 & -1/2 \end{bmatrix} $$

并且

$$ \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} -1 & 1 \\ 1 & -1/2 \end{bmatrix} \begin{bmatrix} 2 \\ 6 \end{bmatrix} $$



未知数是通过执行此矩阵乘法求得的。因此，

```
x1 = -1 * 2 + 1 * 6 = 4
x2 = 1 * 2 + (-1/2) * 6 = -1
```

当然，这与通过两条直线的交点求得的解相同。

在 MATLAB 中执行此操作时，我们首先会创建系数矩阵变量 a 和列向量 b。

```
>> a = [1 2; 2 2];
>> b = [2; 6];
```

## 编程概念

对于 2 x 2 矩阵，行列式和逆矩阵是使用简单表达式求得的。

```
>> deta = a(1,1) * a(2,2) - a(1,2) * a(2,1)
deta =
-2
```

```
>> inva = (1/deta) * [a(2,2) -a(1,2); -a(2,1) a(1,1)]
inva =
-1.0000 1.0000
1.0000 -0.5000
```

## 高效方法

我们已经看到，MATLAB 有一个内置函数 inv，用于求矩阵逆。它还有一个内置函数 det，用于求行列式：

```
>> det(a)
ans =
-2
```

```
>> inv(a)
ans =
-1.0000 1.0000
1.0000 -0.5000
```

## 练习 12.4

对于以下 2 x 2 方程组：

```
x1 + 3x2 = 2
2x1 + 4x2 = 5
```

在纸上做以下操作：

- 将方程写成矩阵形式 Ax = b
- 通过求逆矩阵 A^-1，然后 x = A^-1 b 来求解

现在，进入 MATLAB 检查你的答案。

## 12.2.2 高斯和高斯-约当消元法

对于 2 x 2 方程组，存在定义明确且简单的求解方法。然而，对于更大的方程组，求解通常不那么直接。

这里将描述两种求解线性方程组的相关方法：高斯消元法（Gauss elimination）和高斯-约当消元法（Gauss-Jordan elimination）。它们都基于以下观察：如果方程组具有相同的解集，则它们是等价的。此外，对矩阵行执行简单操作（称为初等行变换，EROs）会产生等价系统。这些操作分为三类：

- 1. 缩放：通过将行乘以非零标量来改变该行 r_i → r_i。
- 2. 互换行：例如，互换行 r1 和 ri 写作 r1 <-> ri
- 3. 替换：通过向某行加上（或从中减去）另一行的倍数来替换该行。对于给定行 ri，这写作 ri + -srj -> ri

注意，在替换行 ri 时，没有任何东西乘以它。相反，行 ri 乘以一个标量 s（可能是分数），然后将其加到 ri 上或从 ri 中减去。例如，对于矩阵

![](img/bc8d48fdf2085fada03ec857f02d9145_394_0.png)

互换行的一个示例是 r1 <-> r3，这将产生：

![](img/bc8d48fdf2085fada03ec857f02d9145_394_1.png)

现在，从这个矩阵开始，缩放的一个示例是 2r2 -> r2，这意味着第 2 行的所有元素都乘以 2。这将产生：

![](img/bc8d48fdf2085fada03ec857f02d9145_394_2.png)

现在，从这个矩阵开始，替换的一个示例是 \( r_3 - 2r_2 \to r_3 \)。逐元素地，第 3 行被第 3 行的元素减去第 2 行对应元素的 2 倍所替换。这将产生：

\(\begin{bmatrix} 2 & 5 & 3 \\ 4 & 8 & 0 \\ 2 & 4 & 3 \end{bmatrix} r_3 - 2r_2 \to r_3 \begin{bmatrix} 2 & 5 & 3 \\ 2 & 8 & 0 \\ 0 & -14 & 3 \end{bmatrix}\)

## 练习 12.5

显示以下每个 ERO 的结果：

- \(\begin{bmatrix} 4 & 2 & 3 \\ 1 & 4 & 0 \\ 2 & 5 & 3 \end{bmatrix} r_1 \longleftrightarrow r_2\)
- \(\begin{bmatrix} 4 & 2 & 3 \\ 1 & 4 & 0 \\ 2 & 5 & 3 \end{bmatrix} r_2 - \frac{1}{4}r_1 \to r_2\)
- \(\begin{bmatrix} 4 & 2 & 3 \\ 1 & 4 & 0 \\ 2 & 5 & 3 \end{bmatrix} \frac{1}{2}r_1 \to r_1\)

高斯法和高斯-约当法都从方程组的矩阵形式 Ax = b 开始，然后将系数矩阵 A 与列向量 b 扩充。

### 高斯消元法

高斯消元法包括：

- 创建扩充矩阵 A|b
- 对此扩充矩阵应用 EROs 以得到上三角形式（这称为 **前向消元**）
- 回代求解

例如，对于一个 \( 2 \times 2 \) 系统，扩充矩阵将是：

\(\begin{bmatrix} a_{11} & a_{12} & b_1 \\ a_{21} & a_{22} & b_2 \end{bmatrix}\)

然后，应用初等行变换将扩充矩阵变为上三角形式（即，矩阵左侧的方阵部分处于上三角形式）：

$$
\begin{bmatrix}
a'_{11} & a'_{12} & b'_1 \\
0 & a'_{22} & b'_2
\end{bmatrix}
$$

因此，目标只是将 \(a_{21}\) 替换为 0。这里，素数表示值（可能）已更改。

将其代回方程形式得到

$$
\begin{bmatrix}
a'_{11} & a'_{12} \\
0 & a'_{22}
\end{bmatrix}
\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} =
\begin{bmatrix} b'_1 \\ b'_2 \end{bmatrix}
$$

对每一行执行此矩阵乘法得到：

\(a'_{11} x_1 + a'_{12} x_2 = b'_1\)
\(a'_{22} x_2 = b'_2\)

因此，解是

\(x_2 = b'_2 / a'_{22}\)
\(x_1 = (b'_1 - a'_{12} x_2) / a'_{11}\)

类似地，对于一个 \(3 \times 3\) 系统，扩充矩阵被化简为上三角形式：

$$
\begin{bmatrix}
a_{11} & a_{12} & a_{13} & b_1 \\
a_{21} & a_{22} & a_{23} & b_2 \\
a_{31} & a_{32} & a_{33} & b_3
\end{bmatrix}
\rightarrow
\begin{bmatrix}
a'_{11} & a'_{12} & a'_{13} & b'_1 \\
0 & a'_{22} & a'_{23} & b'_2 \\
0 & 0 & a'_{33} & b'_3
\end{bmatrix}
$$

（这将通过首先在 \(a_{21}\) 位置得到 0，然后是 \(a_{31}\)，最后是 \(a_{32}\) 来系统地完成）。然后，解将是：

\(x_3 = b'_3 / a'_{33}\)
\(x_2 = (b'_2 - a'_{23} x_3) / a'_{22}\)
\(x_1 = (b'_1 - a'_{13} x_3 - a'_{12} x_2) / a'_{11}\)

注意，我们先求得了最后一个未知数 \(x_3\)，然后是第二个未知数，最后是第一个未知数。这就是为什么它被称为回代。

作为示例，考虑以下 \(2 \times 2\) 方程组：

\(x_1 + 2x_2 = 2\)
\(2x_1 + 2x_2 = 6\)

作为矩阵方程 \(Ax = b\)，这是：

$$
\begin{bmatrix}
1 & 2 \\
2 & 2
\end{bmatrix}
\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} =
\begin{bmatrix} 2 \\ 6 \end{bmatrix}
$$

第一步是将系数矩阵 A 与 b 扩充以得到扩充矩阵 [A|b]：

![](img/bc8d48fdf2085fada03ec857f02d9145_397_0.png)

对于前向消元，我们希望在 \(a_{21}\) 位置得到 0。为了实现这一点，我们可以通过从第二行中减去第一行的 2 倍来修改矩阵的第二行。

我们将以这种方式写出此 ERO：

![](img/bc8d48fdf2085fada03ec857f02d9145_397_1.png)

现在，将其代回矩阵方程形式：

![](img/bc8d48fdf2085fada03ec857f02d9145_397_2.png)

这表明第二个方程现在是 \(-2x_2 = 2\)，所以 \(x_2 = -1\)。代入第一个方程，

\(x_1 + 2(-1) = 2\)，所以 \(x_1 = 4\)

这就是回代。

### 高斯-约当消元法

高斯-约当消元法的开始方式与高斯消元法相同，但随后不是进行回代，而是继续消元。高斯-约当法包括：

- 创建扩充矩阵 [A|b]
- 通过应用 EROs 进行前向消元以得到上三角形式
- 进行回代消元以得到产生解的对角形式

对于一个 \(2 \times 2\) 系统，此方法将产生

![](img/bc8d48fdf2085fada03ec857f02d9145_397_3.png)

对于一个 \(3 \times 3\) 系统，

![](img/bc8d48fdf2085fada03ec857f02d9145_397_4.png)

注意，得到的对角形式不包括最右侧的列。例如，对于 \(2 \times 2\) 系统，前向消元产生了矩阵：

![](img/bc8d48fdf2085fada03ec857f02d9145_397_5.png)

现在，要继续进行回代消元，我们需要在 $a_{12}$ 位置得到 0：

![](img/bc8d48fdf2085fada03ec857f02d9145_398_0.png)

因此，解是 $x_1 = 4; -2x_2 = 2$ 或 $x_2 = -1$。

以下是一个 $3 \times 3$ 系统的示例：

```
x₁ + 3x₂ = 1
2x₁ + x₂ + 3x₃ = 6
4x₁ + 2x₂ + 3x₃ = 3
```

在矩阵形式中，扩充矩阵 [A|b] 是

![](img/bc8d48fdf2085fada03ec857f02d9145_398_1.png)

对于前向消元（通过首先在 $a_{21}$ 位置得到 0，然后是 $a_{31}$，最后是 $a_{32}$ 来系统地完成）：

![](img/bc8d48fdf2085fada03ec857f02d9145_398_2.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_398_3.png)

对于高斯法，随后进行回代：

```
-3x₃ = -9
x₃ = 3
-5x₂ + 3(3) = 4
-5x₂ = -5
x₂ = 1
x₁ + 3(1) = 1
x₁ = -2
```

对于高斯-约当法，随后进行回代消元：

![](img/bc8d48fdf2085fada03ec857f02d9145_398_4.png)





因此，

```
x1 = -2
-5x2 = -5
x2 = 1
-3x3 = -9
x3 = 3
```

以下是使用 MATLAB 执行这些替换的示例：

```
>> a = [1 3 0 ; 2 1 3 ; 4 2 3]
a =
   1   3   0
   2   1   3
   4   2   3
>> b = [1 6 3] '
b =
   1
   6
   3
>> ab = [a b]
ab =
   1   3   0   1
   2   1   3   6
   4   2   3   3
>> ab(2,:) = ab(2,:) - 2 * ab(1,:)
ab =
   1   3   0   1
   0  -5   3   4
   4   2   3   3
>> ab(3,:) = ab(3,:) - 4 * ab(1,:)
ab =
   1   3   0   1
   0  -5   3   4
   0 -10   3  -1
>> ab(3,:) = ab(3,:) - 2 * ab(2,:)
ab =
   1   3   0   1
   0  -5   3   4
   0   0  -3  -9
>> ab(2,:) = ab(2,:) + ab(3,:)
ab =
   1   3   0   1
   0  -5   0  -5
   0   0  -3  -9
```

```
>> ab(1,:) = ab(1,:) + 3/5 * ab(2,:);
```

```
ab =
 1   0   0  -2
 0  -5   0  -5
 0   0  -3  -9
```

## 12.2.3 简化行阶梯形

高斯-约旦方法得到对角形式；例如，对于 3 x 3 系统：

![](img/bc8d48fdf2085fada03ec857f02d9145_400_0.png)

简化行阶梯形进一步将结果变为全 1 而非 a，因此 b 列即为解。要实现这一点，只需对每一行进行缩放。

![](img/bc8d48fdf2085fada03ec857f02d9145_400_1.png)

换句话说，我们将 [A|b] 简化为 [I|b']。MATLAB 有一个内置函数可实现此功能，称为 rref。例如，对于前面的示例：

```
>> a = [1 3 0; 2 1 3; 4 2 3];
>> b = [1 6 3]';
>> ab = [a b];
>> rref(ab)
```

```
ans =
 1   0   0  -2
 0   1   0   1
 0   0   1   3
```

解来自最后一列，因此 x1 = -2，x2 = 1，x3 = 3。要在 MATLAB 中将其作为列向量获取：

```
>> x = ans(:,end)
```

```
x =
 -2
  1
  3
```

## 12.2.4 通过简化增广矩阵求矩阵逆

对于大于 2 x 2 系统的方程组，在数学上求矩阵 A 逆的一种方法是将矩阵与相同大小的单位矩阵增广，然后对其进行简化。算法如下：

- 将矩阵与 I 增广：[A|I]。
- 将其简化为 [I|X] 的形式；X 即为 A^-1。

例如，在 MATLAB 中，我们可以从一个矩阵开始，将其与单位矩阵增广，然后使用 rref 函数对其进行简化。

```
>> a = [1 3 0; 2 1 3; 4 2 3];
>> rref([a eye(size(a))])
ans =
  1.0000         0         0   -0.2000   -0.6000    0.6000
       0    1.0000         0    0.4000    0.2000   -0.2000
       0         0    1.0000         0    0.6667   -0.3333
```

在 MATLAB 中，可以使用 inv 函数验证结果。

```
>> inv(a)
ans =
 -0.6000  -0.6000    0.6000
  0.2000    0.2000   -0.2000
  0.4000         0    0.6667   -0.3333
```

## SUMMARY

### 常见陷阱

- 混淆矩阵乘法和数组乘法。数组运算（包括乘法、除法和幂运算）是逐项执行的（因此数组必须具有相同的大小）；运算符为 .*、./、.\ 和 .^。要进行矩阵乘法，内部维度必须匹配，运算符为 *。

- 忘记将一个矩阵与另一个矩阵增广时，每个矩阵的行数必须相同。

### 编程风格指南

- 执行矩阵运算时使用向量化代码。

### MATLAB 函数和命令

| diag | tril | det |
|---|---|---|
| trace | inv | rref |
| eye | dot | magic |
| triu | cross | pascal |

### MATLAB 运算符

| * | 矩阵乘法 |
|---|---|
| \ | 矩阵除法 |

## 练习

1. 对于以下矩阵 A、B 和 C：

```
A = [1 4; 3 2]   B = [2 1 3; 1 5 6; 3 6 0]   C = [3 2 5; 4 1 2]
```

- 哪些是对称矩阵？
- 对于所有方阵，给出它们的迹。
- 给出 3 * A 的结果。
- 给出 A * C 的结果。
- 是否还有其他可以进行的矩阵乘法？如果有，请列出。

2. 对于以下向量和矩阵 A、B 和 C：

```
A = [4 1 -1; 2 3 0]   B = [1 4]   C = [2; 3]
```

如果可能，执行以下操作。如果不可能，只说无法完成！

- A * B
- B * C
- C * B
- B + C^T

3. 给定以下矩阵：

```
A = [3 2 1; 0 5 2; 1 0 3]   B = [2; 1; 3]   I = [1 0 0; 0 1 0; 0 0 1]
```

如果可能，执行以下 MATLAB 操作。如果不可能，请解释原因。

- A + B
- B + A
- I + A
- A .* I
- trace(A)

4. 编写一个函数 issquare，接收一个数组参数，如果是方阵则返回逻辑 1（真），否则返回逻辑 0（假）。

5. n x n 单位矩阵的迹值是多少？

6. 编写一个函数 mymatdiag，接收一个矩阵参数，返回由主对角线组成的向量（不使用内置的 diag 函数）。注意：只有当参数为方阵时才可能，因此函数应首先通过调用练习 4 中的 issquare 函数进行检查。如果参数是方阵，函数将返回对角线；否则，返回空向量。

7. 编写一个函数，接收一个方阵作为输入参数，并返回包含矩阵对角线的行向量。如果在赋值语句左侧使用两个变量调用该函数，则函数还将返回矩阵的迹。（注意：只有当赋值语句左侧有两个变量时，才会返回迹。）可以假设矩阵是方阵。函数必须将对角线向量预分配为正确大小。

8. 编写一个函数 randdiag，返回一个 n x n 对角矩阵，对角线上的随机整数范围从 Low 到 high。按以下顺序向函数传递三个参数：n 的值、low 和 high。

9. 编写一个函数 myeye，返回一个 n x n 单位矩阵（不使用 eye）。

10. 编写一个函数 myupp，接收一个整数参数 n，并返回一个 n x n 上三角矩阵，其中包含随机整数。

11. 使用高斯消元法求解一组代数方程时，当相应矩阵为上三角形式时，可以通过回代求解。编写一个函数 istriu，接收一个矩阵变量，如果矩阵是上三角形式则返回逻辑 1，否则返回逻辑 0。以两种方式完成此问题：使用循环和使用内置函数。

12. 编写一个函数来判断方阵是否为对角矩阵。如果是，该函数返回逻辑 1（真），否则返回逻辑 0。

13. 编写一个函数 mymatsub，接收两个矩阵参数，并返回一个矩阵中元素减去另一个矩阵中元素的结果（通过循环逐项相减）。如果无法相减，返回空矩阵。

14. 编写一个函数，接收一个矩阵并返回其转置（为了更多编程练习，不要使用内置的转置运算符）。

15. 我们已经见过 zeros 函数，它返回一个全 0 矩阵。同样，有一个函数 ones 返回一个全 1 矩阵。（注意：不，没有名为 twos、threes、fifteens 的函数——只有 ones 和 zeros！）但是，编写一个 fives 函数，接收两个参数（行数和列数），并返回该大小的全 5 矩阵。

16. 函数 magic(n) 返回一个 n x n 魔方矩阵，即所有行、列和对角线之和相同的矩阵。研究这个内置函数。

17. 函数 pascal(n) 返回一个由帕斯卡三角形构成的 n x n 矩阵。研究这个内置函数，然后编写自己的实现。

18. 将以下方程组改写为矩阵形式：
4x1 - x2 + 3x4 = 10
-2x1 + 3x2 + x3 - 5x4 = -3
x1 + x2 - x4 + 2x4 = 2
3x1 + 2x2 - 4x3 = 4

在 MATLAB 中设置并使用任何方法求解。

### 19. 对于以下 $2 \times 2$ 方程组：

-3x_1 + x_2 = -4
6x_1 + 2x_2 = 4

- 在 MATLAB 中，将方程改写为直线方程并绘图以找到交点。
- 求解一个未知数，然后代入另一个方程求解另一个未知数。
- 求行列式 D。
- 解的数量是多少？一个？没有？无穷多？

### 20. 对于以下 $2 \times 2$ 方程组：

-3x_1 + x_2 = 2
-6x_1 + 2x_2 = 4

- 将方程改写为直线方程并绘图以找到交点。
- 求解一个未知数，然后代入另一个方程求解另一个未知数。
- 求行列式 D。
- 解的数量是多少？一个？没有？无穷多？

### 21. 编写一个函数来返回 $2 \times 2$ 矩阵的行列式。

### 22. 对于 $2 \times 2$ 方程组。克莱姆法则指出未知数 x 是行列式的分数。分子是通过将未知数的系数列替换为常数 b 得到的。因此，

$$x_1 = \frac{\begin{vmatrix} b_1 & a_{12} \\ b_2 & a_{22} \end{vmatrix}}{D} \quad \text{and} \quad x_2 = \frac{\begin{vmatrix} a_{11} & b_1 \\ a_{21} & b_2 \end{vmatrix}}{D}$$

使用克莱姆法则求解以下 $2 \times 2$ 方程组：

-3x_1 + 2x_2 = -1
4x_1 - 2x_2 = -2

### 23. 编写一个函数来实现克莱姆法则（参见练习 22）。

### 24. 编写一个函数来返回 $2 \times 2$ 矩阵的逆。

### 25. 给定以下 $2 \times 2$ 方程组：

3x_1 + x_2 = 2
2x_1 = 4

使用文中介绍的所有方法求解，并可视化解。所有数学计算均手动完成，然后也使用 MATLAB。





### 26. ERO 练习：显示以下每个 ERO 的结果：

```
[4 2 3]       [4 2 3]       [4 2 3]
[1 4 0]  ->   [1 4 0]  <->   [1 4 0]
[2 5 3]       [2 5 3]       [2 5 3]
 R1 -> R1     R2 <-> R3     R3 - 2R2 -> R3
```

### 27. 对于以下 2 x 2 方程组：

3x1 + 2x2 = 4
x2 = 2

- 将其写成矩阵形式。
- 使用 2 x 2 系统的方法，求行列式 D。
- 使用 D 求 A 的逆矩阵。
- 使用高斯消元法求解。
- 使用高斯-约旦法求解。
- 在 MATLAB 中检查你的工作。

### 28. 对于以下方程组：

2x1 + 2x2 + x3 = 2
2x2 + x3 = 1
x1 + x2 + 3x3 = 3

- 将方程组放入增广矩阵 [A|b] 中。
- 使用高斯法求解。
- 使用高斯-约旦法求解。
- 在 MATLAB 中，创建矩阵 A 和列向量 b。求 A 的逆矩阵和行列式。求解 x。

### 29. 给定以下方程组：

x1 - 2x2 + x3 = 2
2x1 - 3x2 + 3x3 = 6
x1 + 2x2 + 3x3 = 4
2x1 + 3x3 = 6

将其写成矩阵形式，并使用高斯法或高斯-约旦法求解。使用 MATLAB 检查你的答案。

### 30. 编写一个函数，将矩阵与适当维度的单位矩阵增广，不得使用任何内置函数（size 除外）。该函数将接收一个矩阵参数，并返回增广矩阵。

### 31. 编写一个函数 myrefinv，接收方阵 A 作为参数，并返回 A 的逆矩阵。该函数不能使用内置的 inv 函数；相反，它必须将矩阵与 I 增广，并使用 ref 将其化简为 [I|A^-1] 的形式。调用示例如下：

```
>> a = [4 3 2; 1 5 3]
a =
  4   3   2
  1   5   3
  1   2   3
>> inv(a)
ans =
  0.3000   -0.1667   -0.0333
           0    0.3333   -0.3333
 -0.1000   -0.1667    0.5667
>> disp(myrefinv(a))
  0.3000   -0.1667   -0.0333
           0    0.3333   -0.3333
 -0.1000   -0.1667    0.5667
```

### 32. 对于以下方程组：

```
2x1 + 2x2 + x3 = 2
x1 + x2 + 2x3 = 1
x1 + x2 + 3x3 = 3
```

- 在 MATLAB 中，创建系数矩阵 A 和向量 b。使用逆矩阵求解 x，使用内置函数。
- 创建增广矩阵 [A|b] 并使用 ref 函数求解。

### 33. 分析电路可以通过求解方程组来完成。对于特定电路，电压 V1、V2 和 V3 通过以下系统求得：

```
V1 = 5
-6V1 + 10V2 - 3V3 = 0
-V2 + 5V3 = 0
```

将这些方程写成矩阵形式并在 MATLAB 中求解。

如果将矩阵（尤其是非常大的矩阵）分块，某些操作会更容易进行。分块还允许利用网格计算或并行计算，其中操作分布在计算机网格上。例如，如果

```
A = \begin{bmatrix} 1 & -3 & 2 & 4 \\ 2 & 5 & 0 & 1 \\ -2 & 1 & 5 & -3 \\ 1 & 3 & 1 & 2 \end{bmatrix}
```

它可以分块为

```
\begin{bmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{bmatrix}
```

其中

```
A_{11} = \begin{bmatrix} 1 & -3 \\ 2 & 5 \end{bmatrix}, A_{12} = \begin{bmatrix} 2 & 4 \\ 0 & 1 \end{bmatrix}, A_{21} = \begin{bmatrix} -2 & -1 \\ -1 & 3 \end{bmatrix}, A_{22} = \begin{bmatrix} 5 & -3 \\ 1 & 2 \end{bmatrix}
```

如果 B 大小相同，

```
B = \begin{bmatrix} 2 & 1 & -3 & 0 \\ 1 & 4 & 2 & -1 \\ 0 & -1 & 5 & -2 \\ 1 & 0 & 3 & 2 \end{bmatrix}
```

将其分块为

```
\begin{bmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{bmatrix}
```

### 34. 在 MATLAB 中创建矩阵 A 和 B 并对其分块。证明矩阵加法、矩阵减法和标量乘法可以逐块进行，并拼接得到整体结果。

### 35. 对于矩阵乘法，使用以下分块：

```
A * B = \begin{bmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{bmatrix} \begin{bmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{bmatrix} = \begin{bmatrix} A_{11}B_{11} + A_{12}B_{21} & A_{11}B_{12} + A_{12}B_{22} \\ A_{21}B_{11} + A_{22}B_{21} & A_{21}B_{12} + A_{22}B_{22} \end{bmatrix}
```

在 MATLAB 中对给定矩阵执行此操作。

### 36. 我们已经看到，如果对所有 i, j 都有 a_ij = a_ji，则方阵是对称的。我们说，如果对所有 i, j 都有 a_ij = -a_ji，则方阵是斜对称的。请注意，这意味着对角线上的所有值都必须为 0。编写一个函数，接收方阵作为输入参数，如果矩阵是斜对称的则返回逻辑 1（真），否则返回逻辑 0（假）。

# 基础统计、集合、排序和索引

### 关键术语

- 均值
- 排序
- 索引向量
- 搜索
- 算术平均值
- 平均值
- 异常值
- 调和平均数
- 几何平均数
- 标准差
- 方差
- 众数
- 中位数
- 集合运算
- 升序
- 降序
- 选择排序
- 顺序搜索
- 键
- 二分查找

### 目录

| 章节 | 页码 |
|------|------|
| 13.1 统计函数 | 402 |
| 13.2 集合运算 | 408 |
| 13.3 排序 | 412 |
| 13.4 索引向量 | 419 |
| 13.5 搜索 | 422 |

可以对数据集进行大量统计分析。在 MATLAB® 软件中，统计函数位于名为 datafun 的数据分析帮助主题中。

通常，我们将 n 个值的数据集写为

```
x = [x₁, x₂, x₃, x₄, ..., xₙ]
```

在 MATLAB 中，这通常表示为名为 x 的行向量。

统计学可用于表征数据集的属性。例如，考虑一组考试成绩 {33, 75, 77, 82, 83, 85, 85, 91, 100}。什么是“正常”、“预期”或“平均”考试成绩？这有几种解释方式。最常见的可能是平均成绩，即将成绩相加并除以数量（结果为 79）。另一种解释是出现次数最多的成绩，即 85。此外，列表中间的值 83 也可以使用。另一个有用的属性是数据集中数据值的分散程度。

本节将介绍一些简单的统计方法，以及可对数据集执行的集合运算。某些统计函数要求数据集必须 *排序*，因此也将介绍排序。使用 *索引向量* 是在不实际对数据集进行排序的情况下按顺序表示数据的方法。最后，在数据集或数据库中 *搜索* 值很有用，因此将解释一些基本搜索技术。

## 13.1 统计函数

MATLAB 为许多统计量提供了内置函数；我们已经见过最简单的（例如，**min** 和 **max** 用于查找数据集中的最小值或最大值）。

```
>> x = [9 10 10 9 8 7 3 10 9 8 5 10];
>> min(x)
ans =
     3
```

```
>> max(x)
ans =
    10
```

这两个函数还返回最小值或最大值的索引；如果有多个出现，则返回第一个。例如，在以下数据集中，10 是最大值；它在向量的三个元素中出现，但返回的索引是首次出现的元素（即 2）：

```
>> x = [9 10 10 9 8 7 3 10 9 8 5 10];
>> [maxval, maxind] = max(x)
maxval =
    10
maxind =
    2
```

对于矩阵，**min** 和 **max** 函数默认按列操作：

```
>> mat = [9 10 17 5; 19 9 11 14]
mat =
   9  10  17   5
  19   9  11  14
```

```
>> [minval, minind] = min(mat)
minval =
   9   9  11   5

minind =
   1   2   2   1
```

要查找每行的最小值（或最大值），可以将维度 2（MATLAB 称为行）指定为 min（或 max）函数的第三个参数。第二个参数 *必须* 是空向量：

```
>> min(mat,[],2)
ans =
5
9
```

这些函数还可以比较向量或矩阵（维度相同），并返回对应元素中的最小值（或最大值）。例如，以下代码遍历两个向量中的所有元素，比较对应元素，并返回每个元素的最小值：

```
>> x = [3 5 8 2 11];
>> y = [2 6 4 5 10];
>> min(x,y)
ans =
2 5 4 2 10
```

datafun 帮助主题中已描述的其他函数包括 sum、prod、cumsum、cumprod 和 hist。本节其余部分将介绍其他统计运算以及在 MATLAB 中执行它们的函数。

### 13.1.1 均值

数据集的算术平均值通常称为值的 *平均值*，即数据集中所有值之和除以值的个数。从数学上讲，我们可以这样写

![](img/bc8d48fdf2085fada03ec857f02d9145_410_0.png)

#### 编程概念

计算平均值通常被理解为遍历向量的元素，将它们相加，然后除以元素个数：

```
mymean.m
function out = mymean(vec)
% mymean returns the mean of a vector
% Format: mymean(vector)
mysum = 0;
```





## 编程概念——续

```
for i = 1:length(vec)
   mysum = mysum + vec(i);
end
outv = mysum/length(vec);
end
```

```
>> x = [9 10 10 9 8 7 3 10 9 8 5 10];
>> mymean(x)
ans =
   8.1667
```

## 高效方法

MATLAB 中有一个内置函数 mean，可用于完成此操作：

```
>> mean(x)
ans =
   8.1667
```

对于矩阵，mean 函数按列操作。若要计算每行的均值，需将维度 2 作为第二个参数传递给该函数，sum、prod、cumsum 和 cumprod 函数也是如此（对于这些函数，中间参数 [] 并非必需，而这与 min 和 max 不同）。

```
>> mat = [8 9 3; 10 2 3; 6 10 9]
mat =
   8   9   3
  10   2   3
   6  10   9
```

```
>> mean(mat)
ans =
   8   7   5
```

```
>> mean(mat,2)
ans =
   6.6667
   5.0000
   8.3333
```

有时，数据中某个远大于或远小于其余数据的值（称为*异常值*）会影响均值。例如，在下面的数据集中，除中间的 100 之外，所有数字都在 3 到 10 的范围内。由于这个异常值，该向量中数值的均值实际上大于向量中的任何其他值。

```
>> xwithbig = [9 10 10 9 8 100 7 3 10 9 8 5 10];
>> mean(xwithbig)
ans =
   15.2308
```

通常，这样的异常值代表某种错误，可能发生在数据收集过程中。为处理此问题，有时在计算均值前会丢弃数据集中的最小值和最大值。在此示例中，使用一个逻辑向量来指示哪些元素既不是最大值也不是最小值，从而对原始数据集进行索引，进而移除最小值和最大值。

```
>> xwithbig = [9 10 10 9 8 100 7 3 10 9 8 5 10];
>> length(xwithbig)
ans =
   13

>> newx = xwithbig(xwithbig ~= min(xwithbig) & ...
                       xwithbig ~= max(xwithbig))
newx =
   9  10  10  9  8  7  10  9  8  5  10

>> length(newx)
ans =
   11
```

与仅移除最小值和最大值不同，有时会移除最大和最小的 1% 或 2% 的值，尤其是在数据集非常大时。

还可以计算其他几种均值。向量或数据集 $x$ 中 $n$ 个值的*调和平均数*定义为

![](img/bc8d48fdf2085fada03ec857f02d9145_412_0.png)

这可以使用内置 sum 函数在匿名函数中实现。例如，以下匿名函数计算此值，并将句柄存储在名为 *harmhand* 的变量中。

```
>> harmhand = @(x) length(x) / sum(1 ./ x);
>> x = [9 10 9 8 7 3 10 9 8 5 10];
>> harmhand(x)
ans =
   7.2310
```

**注意**
Statistics Toolbox™ 为这些均值提供了名为 harmmean 和 geomean 的函数，以及一个名为 trimmean 的函数，用于剔除最高和最低 2% 的数据值。

向量 $x$ 中 $n$ 个值的*几何平均数*定义为数据值乘积的 $n$ 次方根。

$$\sqrt[n]{x_1 * x_2 * x_3 * ... * x_n}$$

以下匿名函数使用 `prod` 实现此定义：

```matlab
>> geomeand = @(x) prod(x) ^ (1/length(x));
>> geomeand(x)
ans =
7.7775
```

### 13.1.2 方差和标准差

*标准差*和*方差*是确定数据离散程度的方法。方差通常基于算术平均数定义为：

$$var = \frac{\sum_{i=1}^n (x_i - mean)^2}{n - 1}$$

有时，分母定义为 $n$ 而非 $n - 1$。MATLAB 的默认定义将分母设为 $n - 1$，因此此处我们将采用该定义。

例如，对于向量 [8, 7, 5, 4, 6]，共有 $n = 5$ 个值，因此 $n - 1$ 为 4。此外，该数据集的均值为 6。方差将为

$$var = \frac{(8-6)^2 + (7-6)^2 + (5-6)^2 + (4-6)^2 + (6-6)^2}{4}$$ $$= \frac{4 + 1 + 1 + 4 + 0}{4} = 2.5$$

计算方差的内置函数名为 `var`：

```matlab
>> xvals = [8 7 5 4 6];
>> myvar = var(xvals)
myvar =
2.5000
```

标准差是方差的平方根：

$$sd = \sqrt{var}$$

MATLAB 中用于计算标准差的内置函数名为 `std`；标准差可以通过方差的 `sqrt` 得到，也可以直接使用 `std`：

```matlab
>> shortx = [2 5 1 4];
>> myvar = var(shortx)
myvar =
3.3333
```

```
>> sqrt(myvar)
ans =
1.8257
```

```
>> std(shortx)
ans =
1.8257
```

数值越集中，标准差就越小，因为它是确定数据离散程度的方法。同样，数值越分散，标准差就越大。例如，以下两个数据集的值的个数相同，均值也相同，但标准差差异很大：

```
>> x1 = [9 10 9 4 9 6];
>> mean(x1)
ans =
9.5000
>> std(x1)
ans =
0.4163
```

```
>> x2 = [2 17 -1.5 20.5];
>> mean(x2)
ans =
9.5000
>> std(x2)
ans =
10.8704
```

### 13.1.3 众数

数据集的众数是出现频率最高的值。MATLAB 中用于此目的的内置函数称为 mode。

```
>> x = [9 10 10 9 8 7 3 10 9 8 5 10];
>> mode(x)
ans =
10
```

如果存在多个具有相同（最高）频率的值，则较小的值为众数。在以下情况中，由于 3 和 8 在向量中各出现两次，较小的值（3）为众数：

```
>> x = [3 8 5 3 4 1 8];
>> mode(x)
ans =
3
```

因此，如果没有任何值的出现频率高于其他值，则向量中的最小值将是该向量的众数。

### 13.1.4 中位数

**中位数**仅定义于先*排序*的数据集，即数值按顺序排列。已排序的 *n* 个数据值的中位数定义为：如果 *n* 为奇数，则为中间的值；如果 *n* 为偶数，则为中间两个值的平均值。例如，对于向量 [ 1 4 5 9 12 ]，中间值为 5。MATLAB 中的函数称为 **median**：

```
>> median([1 4 5 9 12])
ans =
5
```

对于向量 [ 1 4 5 9 12 33 ]，中位数是中间值 5 和 9 的平均值：

```
>> median([1 4 5 9 12 33])
ans =
7
```

如果向量一开始不是排序顺序，**median** 函数仍会返回正确结果（它会自动对向量进行排序）。例如，将第一个示例中数值的顺序打乱后，中位数仍为 5。

```
>> median([9 4 1 5 12])
ans =
5
```

## 练习 13.1

对于向量 [ 1 1 3 6 9 ]，求：

- 最小值
- 最大值
- 算术平均数
- 几何平均数
- 调和平均数
- 方差
- 标准差
- 众数
- 中位数

## 13.2 集合运算

MATLAB 拥有多个用于向量执行*集合运算*的内置函数。这些函数包括 **union**、**intersect**、**unique**、**setdiff** 和 **setxor**。处理数据集时，所有这些函数都很有用，并且它们都返回从低到高排序（升序）的向量。此外，还有两个用于集合的“是”函数：ismember 和 issorted。

例如，给定以下向量：

```
>> v1 = 6:-1:2
v1 =
 6  5  4  3  2
```

```
>> v2 = 1:2:7
v2 =
 1  3  5  7
```

union 函数返回一个向量，包含两个输入参数向量中的所有值，且不重复任何值。

```
>> union(v1,v2)
ans =
 1  2  3  4  5  6  7
```

intersect 函数则返回同时存在于两个输入参数向量中的所有值。

```
>> intersect(v1,v2)
ans =
 3  5
```

setdiff 函数接收两个向量作为输入参数，并返回一个向量，该向量包含第一个向量参数中包含但第二个向量参数中不包含的所有值。因此，两个输入参数的顺序很重要。

```
>> setdiff(v1,v2)
ans =
 2  4  6
```

```
>> setdiff(v2,v1)
ans =
 1  7
```

setxor 函数接收两个向量作为输入参数，并返回一个向量，该向量包含两个向量中不在它们交集中的所有值。换句话说，它是使用 setdiff 获得的两个向量的并集，方式与之前以不同顺序传递向量相同。

```
>> setxor(v1,v2)
ans =
 1  2  4  6  7
```

```
>> union(setdiff(v1,v2), setdiff(v2,v1))
ans =
 1  2  4  6  7
```





集合函数 `unique` 返回集合参数中的所有唯一值：

```
>> v3 = [1:5 3:6]
v3 =
 1  2  3  4  5  3  4  5  6
```

```
>> unique(v3)
ans =
 1  2  3  4  5  6
```

许多集合函数返回可用作可选输出参数的向量，这些向量可以用于索引原始向量。例如，之前定义的两个向量 `v1` 和 `v2` 如下：

```
>> v1
v1 =
 6  5  4  3  2
```

```
>> v2
v2 =
 1  3  5  7
```

`intersect` 函数除了返回包含 `v1` 和 `v2` 交集中值的向量外，还返回一个指向 `v1` 的索引向量和一个指向 `v2` 的索引向量，使得 `outvec` 与 `v1(index1)` 相同，也与 `v2(index2)` 相同。

```
>> [outvec, index1, index2] = intersect(v1,v2)
outvec =
 3  5
```

```
index1 =
 4
 2
```

```
index2 =
 3
```

使用这些向量对 `v1` 和 `v2` 进行索引将返回交集中的值。例如，此表达式返回 `v1` 的第二个和第四个元素（它将它们按升序排列）：

```
>> v1(index1)
ans =
 3  5
```

这将返回 `v2` 的第二个和第三个元素：

```
>> v2(index2)
ans =
 3  5
```

函数 `ismember` 接收两个向量作为输入参数，并返回一个与第一个参数长度相同的逻辑向量，如果第一个向量中的元素也在第二个向量中，则包含逻辑 1（真），否则包含逻辑 0（假）。参数的顺序对该函数很重要。

```
>> v1
v1 =
 6  5  4  3  2

>> v2
v2 =
 1  3  5  7

>> ismember(v1,v2)
ans =
 0  1  0  1  0

>> ismember(v2,v1)
ans =
 0  1  1  0
```

将 `ismember` 函数的结果用作第一个向量参数的索引，将返回与 `intersect` 函数相同的值（尽管不一定是排序后的）。

```
>> logv = ismember(v1,v2)
logv =
 0  1  0  1  0

>> v1(logv)
ans =
 5  3

>> logv = ismember(v2,v1)
logv =
 0  1  1  0

>> v2(logv)
ans =
 3  5
```

如果参数按升序（从低到高）排序，函数 `issorted` 将返回逻辑 1（真），否则返回逻辑 0（假）。

```
>> v3 = [1:5 3:6]
v3 =
 1  2  3  4  5  3  4  5  6
```

```
>> issorted(v3)
ans =
     0

>> issorted(v2)
ans =
     1

>> issorted(v1)
ans =
     0
```

在下一节中，我们将看到如何对向量进行排序。

## 练习 13.2

创建两个向量变量 `vec1` 和 `vec2`，每个包含 1 到 20 范围内的七个随机整数。先手动执行以下每个操作，然后在 MATLAB 中检查：

- union
- intersection
- setdiff
- setxor
- unique（针对每个）

## 13.3 排序

排序是将列表按顺序排列的过程——可以是降序（从高到低）或升序（从低到高）。例如，这里是一个 n 个整数的列表，可视化为列向量。

| 1 | 85 |
| 2 | 70 |
| 3 | 100 |
| 4 | 95 |
| 5 | 80 |
| 6 | 91 |

目标是将此向量原地按升序排列——通过重新排列该向量，而不是创建另一个。以下是一个基本算法：

- 遍历向量以找到最小的数字，然后将其放入向量的第一个元素中。怎么做？通过将其与当前在第一个元素中的数字交换。
- 然后，扫描向量的其余部分（从第二个元素向下），查找下一个最小的数（或向量其余部分中最小的数）。找到后，将其放入向量其余部分的第一个元素中（同样，通过交换）。
- 对向量的其余部分继续此操作。一旦倒数第二个数字被放置在向量的正确位置，默认情况下最后一个数字也已就位。

在每次遍历向量时，重要的是不是知道最小值是什么，而是知道它在哪里，以便可以进行交换。

此表显示了演进过程。最左列显示原始向量。从左数第二列显示，最小的数字 70 现在位于向量的第一个元素中。它是通过与原本在第一个元素中的 85 交换而放置在那里的。此过程逐个元素继续，直到向量排序完成。

| 85 | 70 | 70 | 70 | 70 | 70 |
| 70 | 85 | 80 | 80 | 80 | 80 |
| 100 | 100 | 100 | 85 | 85 | 85 |
| 95 | 95 | 95 | 95 | 91 | 91 |
| 80 | 80 | 85 | 100 | 100 | 95 |
| 91 | 91 | 91 | 91 | 95 | 100 |

这称为 *选择排序*；它是许多不同排序算法中的一种。

## 编程概念

以下函数实现了选择排序以对向量进行排序：

```
mysort.m
function outv = mysort(vec)
% mysort sorts a vector using the selection sort
% Format: mysort(vector)
% Loop through the elements in the vector to end-1
for i = 1:length(vec)-1
    low = i; % stores the index of the smallest
    %Select the smallest number in the rest of the vector
    for j = i+1:length(vec)
        if vec(j) < vec(low)
            low = j;
        end
    end
    % Exchange elements
    temp = vec(i);
    vec(i) = vec(low);
    vec(low) = temp;
end
outv = vec;
end
```

```
>> vec = [85 70 100 95 80 91];
>> vec = mysort(vec)
vec =
  70  80  85  91  95  100
```

## 高效方法

MATLAB 有一个内置函数 `sort`，可按升序对向量进行排序。

```
>> vec = [85 70 100 95 80 91];
>> vec = sort(vec)
vec =
  70  80  85  91  95  100
```

也可以指定降序。例如，

```
>> sort(vec,'descend')
ans =
  100  95  91  85  80  70
```

对于矩阵，`sort` 函数默认按每列排序。要按行排序，请指定维度 2。例如，

```
>> mat
mat =
  4   6   2
  8   3   7
  9   7   1

>> sort(mat)  % sorts by column
ans =
  4   3   1
  8   6   2
  9   7   7
```

```
>> sort(mat,2) % sorts by row
ans =
     2   4   6
     3   7   8
     1   7   9
```

### 13.3.1 对结构体向量进行排序

使用结构体向量时，通常根据结构体中的某个字段进行排序。例如，回顾在第 8 章中创建的用于存储不同软件包信息的结构体向量。

packages

| | item_no | cost | price | code |
|---|---|---|---|---|
| 1 | 123 | 19.99 | 39.95 | g |
| 2 | 456 | 5.99 | 49.99 | 1 |
| 3 | 587 | 11.11 | 33.33 | w |

以下函数根据 `price` 字段按升序对该结构体向量进行排序。

```
mystructsort.m

function outv = mystructsort(structarr)
% mystructsort sorts a vector of structs on the price field
% Format: mystructsort(structure vector)

for i = 1:length(structarr)-1
    low = i;
    for j = i + 1:length(structarr)
        if structarr(j).price < structarr(low).price
            low = j;
        end
    end
    % Exchange elements
    temp = structarr(i);
    structarr(i) = structarr(low);
    structarr(low) = temp;
end
outv = structarr;
end
```

请注意，排序算法中只比较 `price` 字段，但会交换整个结构体。因此，向量中的每个元素（即关于特定软件包的信息结构体）都保持完整。

请记住，我们在第 8 章中还创建了一个名为 `printpackages` 的函数，用于以漂亮的表格格式打印信息。调用 `mystructsort` 函数和打印函数将演示这一点：

```
>> printpackages (packages)

Item #   Cost   Price   Code

123   19.99   39.95   g
456    5.99   49.99    1
587   11.11   33.33    w
```

```
>> packByPrice = mystructsort (packages) ;
>> printpackages (packByPrice)

Item #   Cost   Price   Code

587   11.11   33.33    w
123   19.99   39.95    g
456    5.99   49.99    1
```

此函数仅根据 `price` 字段对结构体进行排序。以下显示了一个更通用的函数，它接收一个字符串，即字段名。该函数首先检查传递的字符串是否为结构体的有效字段名。如果是，则根据该字段排序；如果不是，则返回一个空向量。

创建的字符串由向量变量名、包含元素编号的括号、句点以及最后的字段名组成。字符串使用方括号连接各部分创建，并使用 `int2str` 函数将元素编号转换为字符串。然后，使用 `eval` 函数比较向量元素以确定最小值。

```
generalPackSort.m

function outv = generalPackSort(inputarg, fname)
% generalPackSort sorts a vector of structs
% based on the field name passed as an input argument

if isfield(inputarg, fname)
    for i = 1:length(inputarg)-1
        low = i;
        for j = i + 1:length(inputarg)
            if eval(['inputarg(' int2str(j) ').' fname]) < ...
                eval(['inputarg(' int2str(low) ').' fname])
                low = j;
            end
        end
    end
% Exchange elements
```



```
temp = inputarg(i);
inputarg(i) = inputarg(low);
inputarg(low) = temp;
end
outv = inputarg;
else
outv = [];
end
end
```

以下是调用该函数的示例：

```
>> packByPrice = generalPackSort(packages,'price');
>> printpackages(packByPrice)

Item #   Cost   Price   Code
587      11.11  33.33   w
123      19.99  39.95   g
456      5.99   49.99   1

>> packByCost = generalPackSort(packages,'cost');
>> printpackages(packByCost)

Item #   Cost   Price   Code
456      5.99   49.99   1
587      11.11  33.33   w
123      19.99  39.95   g

>> packByProfit = generalPackSort(packages,'profit')
packByProfit =
[]
```

## 快速问题！

这个 generalPackSort 函数真的是通用的吗？它是否适用于任何结构体向量，而不仅仅是像 packages 那样配置的向量？答案：它相当通用。它适用于任何结构体向量。但是，比较仅适用于数值或字符字段。因此，只要字段是数字或字符，该函数就适用于任何结构体向量。如果字段本身是一个向量（包括字符串），则不会工作。

### 13.3.2 对字符串进行排序

对于字符串矩阵，sort 函数的工作方式与之前对数字所示的完全相同。例如，

```
>> words = char('Hello', 'Howdy', 'Hi', 'Goodbye', 'Ciao')
words =
Hello
Howdy
Hi
Goodbye
Ciao
```

以下按列对字符的 ASCII 等效值进行排序。从结果可以看出，在字符编码中，空格字符排在字母表字母之前：

```
>> sort(words)
ans =
Ce
Glad
Hlldb
Hoolo
Howyye
```

要按行排序，必须指定第二个维度。

```
>> sort(words,2)
ans =
Hello
Hdowy
Hi
Gboeocy
Caio
```

可以看出，在字符编码中，空格排在字母表字母之前，且大写字母排在小写字母之前。

如何按字母顺序对字符串进行排序？MATLAB 有一个名为 sortrows 的函数可以实现此功能。其工作原理是从左到右逐列检查字符串。如果能确定哪个字母排在前面，它就会提取整个字符串并将其放在第一行。在此示例中，前两个字符串根据首字符 C 和 G 进行排序。对于其他三个字符串，它们都以 H 开头，因此会检查下一列。在这种情况下，字符串根据第二个字符 e、i、o 进行排序。

```
>> sortrows(words)
ans =
Ciao
Goodbye
Hello
Hi
Howdy
```

sortrows 函数将每行作为一个块或组进行排序，也适用于数字。在此示例中，以 3 和 4 开头的行首先排序。然后，对于以 5 开头的行，第二列的值（6 和 7）决定顺序。

```
>> mat = [5 7 2; 4 6 7; 3 4 1; 5 6 2]
mat =
  5   7   2
  4   6   7
  3   4   1
  5   6   2
```

```
>> sortrows(mat)
ans =
  3   4   1
  4   6   7
  5   6   2
  5   7   2
```

要对字符串单元数组进行排序，可以使用 sort 函数。例如，

```
>> engcellnames = {'Chemical','Mechanical',...
>> 'Biomedical','Electrical','Industrial'};
>> sort(engcellnames')
ans =
  'Biomedical'
  'Chemical'
  'Electrical'
  'Industrial'
  'Mechanical'
```

## 13.4 索引向量

使用索引向量是对向量进行排序的一种替代方法。使用索引时，向量保持其原始顺序。索引向量用于按所需顺序“指向”原始向量中的值。

例如，以下是一个考试成绩向量：

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 成绩 | 85 | 70 | 100 | 95 | 80 | 91 |

按升序排列，最低成绩在第 2 个元素，次低成绩在第 5 个元素，依此类推。索引向量 grade_index 给出了如下顺序。

![](img/bc8d48fdf2085fada03ec857f02d9145_427_0.png)

**注意**
这是一种特殊的索引向量，其中原始向量的所有索引都按所需顺序出现。

然后将索引向量用作原始向量的索引。要按升序获取 grades 向量，使用的索引将是 grades(2)、grades(5) 等。使用索引向量实现此目的，grades(grade_index(1)) 将是最低成绩 70，grades(grade_index(2)) 将是第二低的成绩。一般来说，grades(grade_index(1)) 将是第 i 低的成绩。

```
>> grades = [85 70 100 95 80 91];
>> grade_index = [2 5 1 6 4 3];
>> grades(grade_index)
ans =
  70  80  85  91  95 100
```

一般来说，不像这里所示手动创建索引向量，初始化索引向量的过程是使用 sort 函数。以下是算法：

- 将索引向量中的值初始化为原始向量长度的索引 1、2、3、...
- 使用任何排序算法，但使用索引向量对原始向量中的元素进行比较（例如，使用 grades(grade_index(i))，如前所示）。
- 当排序算法要求交换值时，交换索引向量中的元素，而不是原始向量中的元素。

以下是实现此算法的函数：

```
createind.m
function indexvec = createind(vec)
% createind returns an index vector for the
% input vector in ascending order
% Format: createind(inputVector)

% Initialize the index vector
len = length(vec);
indexvec = 1:len;

for i = 1:len-1
    low = i;
    for j = i + 1:len
% Compare values in the original vector
if vec(indexvec(j)) < vec(indexvec(low))
    low = j;
end
% Exchange elements in the index vector
temp = indexvec(i);
indexvec(i) = indexvec(low);
indexvec(low) = temp;
end
end
```

例如，对于刚才给出的 grades 向量：

```
>> clear grade_index
>> grade_index = createind(grades)
grade_index =
     2     5     1     6     4     3
>> grades(grade_index)
ans =
   70    80    85    91    95   100
```

### 13.4.1 对结构体向量进行索引

通常，当数据结构是结构体向量时，需要按不同字段的顺序遍历向量。例如，对于之前定义的 packages 向量，可能需要按 cost 或 price 字段的顺序进行遍历。

与根据这些字段对整个结构体向量进行排序相比，根据这些字段对向量进行索引可能更高效；例如，可以有一个基于 cost 的索引向量和另一个基于 price 的索引向量。

**packages**

| item_no | cost | price | code |
|---|---|---|---|
| 123 | 19.99 | 39.95 | g |
| 456 | 5.99 | 49.99 | 1 |
| 587 | 11.11 | 33.33 | w |

**cost_ind**

| cost_ind |
|---|
| 2 |
| 3 |
| 1 |

**price_ind**

| price_ind |
|---|
| 3 |
| 1 |
| 2 |

这些索引向量将像之前一样创建，比较字段但交换整个结构体。创建索引向量后，可以使用它们按所需顺序遍历 packages 向量。例如，打印 packages 信息的函数已被修改，除了结构体向量外，还传递索引向量，并且函数使用该索引向量进行迭代。

```
printpackind.m
function printpackind(packstruct, indvec)
% printpackind prints a table showing all
% values from a vector of packages structures
% using an index vector for the order
% Format: printpackind(vector of packages, index vector)
fprintf('Item # Cost Price Code\n')
no_packs = length(packstruct);
for i = 1:no_packs
fprintf('%6d %6.2f %5.2f %3c\n', ...
packstruct(indvec(i)).item_no, ...
packstruct(indvec(i)).cost, ...
packstruct(indvec(i)).price, ...
packstruct(indvec(i)).code)
end
end
```

```
>> printpackind(packages,cost_ind)
Item # Cost Price Code
456 5.99 49.99 1
587 11.11 33.33 w
123 19.99 39.95 g
```

```
>> printpackind(packages,price_ind)
Item # Cost Price Code
587 11.11 33.33 w
123 19.99 39.95 g
456 5.99 49.99 1
```

## 练习 13.3

修改 createind 函数以创建 cost_ind 索引向量。

## 13.5 搜索

搜索意味着在列表或向量中查找一个值（键）。我们已经看到，MATLAB 有一个名为 find 的函数，它将返回数组中满足条件的索引。为了考察编程方法，本节将考察两种搜索算法：

- 顺序搜索
- 二分搜索





### 13.5.1 顺序查找

顺序查找通过从开头开始逐个遍历向量元素来完成，以查找键。通常返回找到键所在元素的索引。例如，下面是一个函数，它会在向量中搜索键，如果未找到键则返回索引或值 0：

```
seqsearch.m

function index = seqsearch(vec, key)
% seqsearch performs an inefficient sequential search
% through a vector looking for a key; returns the index
% Format: seqsearch(vector, key)

len = length(vec);
index = 0;

for i = 1:len
    if vec(i) == key
        index = i;
    end
end
end
```

下面是调用此函数的两个示例：

```
>> values = [85 70 100 95 80 91];
>> key = 95;
>> seqsearch(values, key)
ans =
    4

>> seqsearch(values, 77)
ans =
    0
```

此示例假设键仅在向量的一个元素中找到。此外，虽然它可行，但不是非常高效的算法。如果向量很大，且键位于开头，它仍会遍历向量的其余部分。改进版本会在找到键或搜索完整个向量时停止循环。换句话说，使用 while 循环而不是 for 循环；条件包含两部分。

```
smartseqsearch.m

function index = smartseqsearch(vec, key)
% Smarter sequential search; searches a vector
% for a key but ends when it is found
% Format: smartseqsearch(vector, key)

len = length(vec);
index = 0;
i = 1;

while i < len && vec(i) ~= key
  i = i + 1;
end

if vec(i) == key
  index = i;
end
end
```

### 13.5.2 二分查找

二分查找假设向量已预先排序。该算法类似于在电话目录（按字母顺序排序）中查找姓名的方式。要查找键的值：

- 查看中间的元素：
  - 如果那是键，则已找到索引。
  - 如果不是键，则决定搜索此位置之前还是之后的元素，并调整搜索所在的值范围，然后重新开始此过程。

要实现此功能，我们将使用变量 low 和 high 来指定搜索的值范围。开始时，low 的值为 1，high 的值为向量的长度。变量 mid 将是 low 到 high 范围中间元素的索引。如果在 mid 未找到键，则有两种调整范围的方法。如果键小于 mid 处的值，则将 high 改为 mid - 1。如果键大于 mid 处的值，则将 low 改为 mid + 1。

示例是在向量中搜索键 91：

| 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|
| 70 | 80 | 85 | 91 | 95 | 100 |

下表显示此搜索算法每次迭代的情况。

| 迭代 | 低 | 高 | 中 | 是否找到 | 操作 |
|---|---|---|---|---|---|
| 1 | 1 | 6 | 3 | 否 | 将 low 移至 mid + 1 |
| 2 | 4 | 6 | 5 | 否 | 将 high 移至 mid - 1 |
| 3 | 4 | 4 | 4 | 是 | 完成！索引是 mid |

键在向量的第四个元素中找到。

另一个示例：搜索键 82。

| 迭代 | 低 | 高 | 中 | 是否找到 | 操作 |
|---|---|---|---|---|---|
| 1 | 1 | 6 | 3 | 否 | 将 high 移至 mid - 1 |
| 2 | 1 | 2 | 1 | 否 | 将 low 移至 mid + 1 |
| 3 | 2 | 2 | 2 | 否 | 将 low 移至 mid + 1 |
| 4 | 3 | 2 | 结束！ | | |

low 的值不能大于 high；这意味着键不在向量中。因此，算法会重复，直到找到键或 low > high，这意味着键不存在。

下面的函数实现了此二分查找算法。该函数接收两个参数：排序后的向量和一个键（或者，该函数也可以对向量进行排序）。low 和 high 的值初始化为向量中的第一个和最后一个索引。输出参数 outind 初始化为 0，即如果未找到键，函数将返回的值。函数会循环，直到 low 大于 high 或找到键为止。

### binsearch.m

```
function outind = binsearch( vec, key )
% binsearch searches through a sorted vector
%  looking for a key using a binary search
%  Format: binsearch( sorted vector, key )

low = 1;
high = length( vec );
outind = 0;

while low <= high && outind == 0
    mid = floor( (low + high) / 2 );
    if vec( mid ) == key
        outind = mid;
    elseif key < vec( mid )
        high = mid - 1;
    else
        low = mid + 1;
    end
end
end
```

下面是调用此函数的示例：

```
>> vec = round( rand( 1, 7 ) * 29 + 1 )
vec =
  2  11  25  1  5  7  6

>> svec = sort(vec)
svec =
 1  2  5  6  7 11 25

>> binsearch(svec, 4)
ans =
 0

>> binsearch(svec, 25)
ans =
 7

>> binsearch(svec, 5)
ans =
 3
```

二分查找也可以实现为递归函数。下面的递归函数实现了此二分查找算法。该函数接收四个参数：排序后的向量、要搜索的键，以及 low 和 high 的值（开始时分别为 1 和向量的长度）。如果键不在向量中，它将返回 0；否则返回找到的元素的索引。算法中的基本情况是 low > high，这意味着键不在向量中，或者已找到键。否则，一般情况是调整范围并再次调用二分查找函数。

```
recbinsearch.m

function outind = recbinsearch (vec, key, low, high)
% recbinsearch recursively searches through a vector
% for a key; uses a binary search function
% The min and max of the range are also passed
% Format: recbinsearch (vector, key, rangemin, rangemax)

mid = floor((low + high)/2);

if low > high
    outind = 0;
elseif vec(mid) == key
    outind = mid;
elseif key < vec(mid)
    outind = recbinsearch (vec, key, low, mid-1);
else
    outind = recbinsearch (vec, key, mid+1, high);
end
end
```

调用此函数的示例如下：

```
>> recbinsearch(svec, 5,1,length(svec))
ans =
 3

>> recbinsearch(svec, 25,1,length(svec))
ans =
7

>> recbinsearch(svec, 4,1,length(svec))
ans =
0
```

## 摘要

### 常见陷阱

- 忘记 max 和 min 仅返回最大值或最小值第一次出现的索引。
- 未意识到数据集中存在可能极大改变统计函数结果的异常值。
- 按字段对结构体向量进行排序时，忘记虽然排序算法中只比较相关字段，但必须交换整个结构体。
- 忘记在使用二分查找前必须先对数据集进行排序。

### 编程风格指南

- 在进行统计分析之前，从大型数据集中删除最大值和最小值，以处理异常值问题。
- 使用 sortrows 按字母顺序对存储在矩阵中的字符串进行排序；对于单元数组，可以使用 sort。
- 当需要根据多个不同字段按顺序遍历结构体向量时，基于这些字段创建索引向量可能比多次对结构体向量进行排序更高效。

| mean | union | ismember |
| var | intersect | issorted |
| std | unique | sort |
| mode | setdiff | sortrows |
| median | setxor | |

## 练习

- 1. 实验数据值存储在文件中。创建一个以矩阵形式包含随机值的文件用于测试。编写一个脚本来加载数据，然后确定文件中最大数和最小数之间的差值。

- 2. 数据集的 *范围* 是最大值与最小值之差。名为 *tensile.dat* 的数据文件存储了一些铝样品的抗拉强度。创建一个测试数据文件；读取抗拉强度并打印最小值、最大值和范围。

**注意**
该函数接收的不是向量；相反，所有值都是单独的参数。

- 3. 编写一个函数 *mymin*，它将接收任意数量的参数并返回最小值。例如，

```
>> mymin( 3, 6, 77, 2, 99)
ans =
2
```

- 4. 在弹珠制造厂，质量控制工程师从两条生产线中各随机选取八颗弹珠，并以毫米为单位测量每颗弹珠的直径。对于这里的每个数据集，使用内置函数确定均值、中位数、众数和标准差。

```
Prod. line A: 15.94 15.98 15.94 16.16 15.86 15.86 15.90 15.88
Prod. line B: 15.96 15.94 16.10 16.10 15.92 16.00 15.96 16.02
```

假设弹珠所需的直径为 16 mm。根据你得到的结果，哪条生产线在满足规格方面更好？*(提示：考虑均值和标准差。)*

- 5. 游泳池的化学平衡对游泳者的安全很重要。池水的 pH 值每天都在测量，结果存储在文件中。创建一个数据文件来模拟这些测量；数值应为 7 到 8 之间的随机数。从文件中读取 pH 值并计算 pH 值的均值和标准差。

- 6. 一批 500 欧姆电阻正在由质量工程师进行测试。名为 *testresist.dat* 的文件存储了一些已测量电阻的电阻值。电阻值在文件中每行存储一个。创建这种格式的数据文件。然后，加载信息并计算并打印电阻值的均值、中位数、众数和标准差。另外，计算有多少个电阻在 500 欧姆的 1% 范围内。

- 7. 编写一个函数 *calvals*，它将根据调用函数时使用的输出参数数量来计算向量的最大值、最小值和均值。以下是函数调用示例：

```
>> vec=[4 9 5 6 2 7 1 6 0];
>> [mmax, mmin, mmean]= calvals(vec)
mmax =
16
mmin =
0
mmean =
6
>> [mmax, mmin]= calvals(vec)
```





```
rmax=
16
rmin=
0
>> rmax = calcvals(vec)
rmax=
16
```

- 8. 编写一个脚本，完成以下任务。创建两个向量，每个向量包含 20 个随机整数；其中一个向量的整数范围应为 1 到 5，另一个为 1 到 500。对于每个向量，你期望其均值和中位数大约相同吗？你期望两个向量的标准差大约相同吗？回答这些问题，然后使用内置函数找出每个向量的最小值、最大值、均值、中位数、标准差和众数。在子图中为每个向量绘制直方图。多次运行脚本以观察变化情况。

- 9. 编写一个函数，返回向量中数值的均值，但不包括最小值和最大值。假设向量中的值都是唯一的。可以使用内置 mean 函数。为测试此功能，创建一个包含 10 个随机整数的向量，每个整数范围为 0 到 50，并将此向量传递给该函数。

- 10. 数据集 x = (x1, x2, x3, x4, ..., xn) 的移动平均值定义为原始数据集子集的平均值集合。例如，每两项的移动平均值为 1/2 * (x1 + x2, x2 + x3, x3 + x4, x4 + x5, ..., xn-1 + xn)。编写一个函数，接收向量作为输入参数，计算并返回每两个元素的移动平均值。

- 11. 编写一个名为 mymedian 的函数，接收向量作为输入参数，对向量进行排序并返回中位数。可以使用任何内置函数，但 median 函数除外。不得使用循环。

- 12. 在统计分析中，四分位数是将有序数据集划分为四组的点。第二四分位数 Q2 是数据集的中位数。它将数据集分为两半。第一四分位数 Q1 将数据集的下半部分分为两半。Q3 将数据集的上半部分分为两半。四分位距定义为 Q3 – Q1。编写一个函数，接收作为向量的数据集，并返回四分位距。

消除或减少噪声是任何信号处理的重要方面。例如，在图像处理中，噪声会模糊图像。处理此问题的一种方法称为中值滤波。

- 13. 向量上的中值滤波器有一个大小；例如，大小为 3 表示计算向量中每三个值的中位数。第一个和最后一个元素保持不变。从第二个元素到倒数第二个元素，向量 vec(i) 的每个元素都被 [vec(i – 1) vec(i) vec(i + 1)] 的中位数替换。例如，如果信号向量为

```
signal = [5 11 4 2 6 8 5 9]
```

则大小为 3 的中值滤波器为

```
medianFilter3=[5 5 4 4 6 6 8 9]
```

编写一个函数，接收原始信号向量并返回中值滤波后的向量。

- 14. 修改练习 13 中的函数，使滤波器的大小也作为输入参数传递。

- 15. 如果数据集中只有两个值，其均值和中位数有什么区别？

- 16. 一名学生错过了四门考试中的一门，教授决定用其他三门成绩的“平均值”作为错过考试的成绩。如果记录的三门成绩为 99、88 和 95，对学生来说，均值和中位数哪个更好？如果成绩为 99、70 和 77 呢？

- 17. 当数据值有不同权重时，使用加权平均值。对于给定的数据集 x = { X1, X2, X3, X4, ..., Xn } 及其对应的每个 Xn 的权重 w = { W1, W2, W3, W4, ..., Wn }，加权平均值为

![](img/bc8d48fdf2085fada03ec857f02d9145_437_0.png)

例如，假设在一门经济学课程中有三次小测验和两次考试，考试的权重是小测验的两倍。如果小测验得分为 95、70 和 80，考试得分为 85 和 90，则加权平均值为：

```
\frac{95 * 1 + 70 * 1 + 80 * 1 + 85 * 2 + 90 * 2}{1 + 1 + 1 + 2 + 2} = \frac{595}{7} = 85
```

编写一个函数，接收两个向量作为输入参数：一个用于数据值，一个用于权重，并返回加权平均值。

- 18. 一家生产设施正在生产一些直径应为 0.15 英寸的钉子。在五个不同的时间点，测量了 10 个样本钉子；它们的直径存储在一个文件中，该文件有五行，每行 10 个值。首先，创建一个数据文件来模拟这些数据。然后，编写一个脚本来打印每组五个样本钉子的均值和标准差。

- 19. 当比较均值差异较大的数据集时，变异系数很有用。公式为 CV = (标准差/均值) * 100%。一门历史课程有两个不同的班级；他们的期末考试成绩存储在文件的两个单独行中。例如，

```
99 100 95 92 98 89 72 95 100 100
83 85 77 62 68 84 91 59 60
```

创建数据文件，将数据读入向量，然后使用 CV 比较这门课程的两个班级。

- 20. 编写一个名为 allparts 的函数，读取两个工厂生产的零件编号列表。这些列表包含在名为 xyparts.dat 和 qzparts.dat 的数据文件中。该函数将返回所有生产的零件向量，按排序顺序排列（无重复）。例如，如果文件 xyparts.dat 包含

123 145 111 333 456 102

而文件 qzparts.dat 包含

876 333 102 456 903 111

调用该函数将返回以下内容：

```
>> partslist = allparts
partslist =
102 111 123 145 333 456 876 903
```

- 21. 集合函数可用于字符串单元数组。创建两个单元数组来存储（作为字符串）两名学生修读的课程编号。例如，

s1 = {'EC 101', 'CH 100', 'MA 115'};
s2 = {'CH 100', 'MA 112', 'BI 101'};

使用集合函数确定学生共有哪些课程。

- 22. 向量 v 应该存储唯一的随机数。使用集合函数来确定这是否为真。

- 23. 函数 generatevec 生成一个包含 n 个随机整数的向量（n 为正整数），每个整数范围为 1 到 100，但向量中的所有数字必须互不相同（无重复）。因此，它使用 rand 生成向量，然后使用另一个函数 alldiff，如果向量中的所有数字都不同，则返回逻辑 1（真），否则返回逻辑 0（假）以进行检查。generatevec 函数会不断循环，直到生成包含 n 个不重复整数的向量。它还会统计生成向量的次数，直到生成包含 n 个不重复整数的向量，并返回向量和计数。编写 alldiff 函数。

```
function [outvec, count] = generatevec(n)
trialvec = round(rand*99)+1;
count = 1;
while ~alldiff(trialvec)
    trialvec = round(rand*99)+1;
    count = count + 1;
end
outvec = trialvec;
end
```

- 24. 编写一个函数 `mydsort`，将向量按降序排序（使用循环，而不是内置 sort 函数）。

- 25. 在产品设计中，了解不同产品功能对潜在客户的重要性很有用。确定哪些功能最重要的一种方法是进行调查，在展示多个功能时询问人们“此功能对您重要吗？”然后统计回答“是”的潜在客户数量。例如，一家公司对 10 个不同的功能进行了此类调查，200 人参与了调查。数据收集到一个文件中，可能如下所示：

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| 30 | 83 | 167 | 21 | 45 | 56 | 55 | 129 | 69 | 55 |

帕累托图是一种柱状图，其中柱子按递减值排列。帕累托图左侧的柱子表示最重要的功能。创建一个数据文件，然后创建一个子图，左侧按问题组织的柱状图显示数据，右侧为帕累托图。

- 26. DNA 是一种双链螺旋聚合物，以核苷酸碱基的模式形式包含基本遗传信息。碱基分子 A、T、C 和 G 的模式编码遗传信息。构建一个单元数组来存储一些 DNA 序列作为字符串，例如

```
TACGGCAT
ACCGTCAC
```

然后按字母顺序对这些序列进行排序。接下来，构建一个矩阵来存储一些长度相同的 DNA 序列，然后按字母顺序对它们进行排序。

- 27. 编写一个函数 `matsort`，对矩阵中的所有值进行排序（决定排序后的值是按行还是按列存储）。它将接收一个矩阵参数并返回一个排序后的矩阵。不得使用循环，使用内置函数 `sort` 和 `reshape`。例如：

```
>> mat
mat =
 4  5  2
 1  3  6
 7  8  4
 9  1  5

>> matsort(mat)
ans =
 1  4  6
 1  4  7
 2  5  8
 3  5  9
```

- 28. 编写一个函数，接收两个参数：一个向量和一个字符（'a' 或 'd'），并按字符指定的顺序（升序或降序）对向量进行排序。





- 29. 编写一个函数，该函数接收一个向量并返回两个索引向量：一个用于升序，一个用于降序。通过编写脚本来检查该函数，该脚本将调用该函数，然后使用索引向量按升序和降序打印原始向量。
- 30. 编写一个名为 myfind 的函数，它将在向量中搜索键并返回键的所有出现位置的索引，类似于内置的 find 函数。它将接收两个参数——向量和键——并返回一个索引向量（如果未找到键，则返回空向量 []）。

# 视觉与声音

### 关键术语

- 声音信号
- 采样
- 频率
- 音频文件格式
- 像素
- 真彩色
- RGB
- 颜色映射
- 图形用户界面
- 事件
- 回调函数

### 内容

- 14.1 声音文件.....435
- 14.2 图像处理.....437
- 14.3 图形用户界面简介.....446

MATLAB® 产品具有处理音频或声音文件以及图像的函数。本章将首先简要介绍一些声音处理函数。将介绍图像处理函数，并解释图像中表示颜色的两种基本方法。最后，本章将从编程角度介绍图形用户界面主题。

## 14.1 声音文件

声音信号是连续信号的一个示例，该信号经过采样以产生离散信号。在此情况下，通过空气传播的声波被记录为一组测量值，然后可以用于尽可能接近地重建原始声音信号。采样率或采样频率是每个时间单位（例如每秒）采集的样本数量。声音信号通常以赫兹（Hz）为单位进行测量。

在 MATLAB 中，离散声音信号由向量表示，频率以赫兹为单位进行测量。MATLAB 有几个 MAT 文件，用于为各种声音将信号向量存储在变量 y 中，将频率存储在变量 Fs 中。这些 MAT 文件包括 chirp、gong、laughter、splat、train 和 handel。有一个内置函数 sound，它将把声音信号发送到扬声器等输出设备。

以下函数调用：

```
>> sound(y,Fs)
```

将以频率 Fs 播放由向量 y 表示的声音。例如，要听 gong 声音，请从 MAT 文件加载变量，然后使用 sound 函数播放声音：

```
>> load gong
>> sound(y,Fs)
```

声音是一种波；振幅是存储在声音信号变量 y 中的内容。这些值应在 –1 到 1 的范围内。可以使用 plot 函数显示数据。例如，以下脚本创建一个子图，显示来自 chirp 和 train 的信号，如图 14.1 所示。

```
chirptrain.m
% Display the sound signals from chirp and train
load chirp
subplot (2,1,1)
plot (y)
ylabel('Amplitude')
title ('Chirp')
subplot (2,1,2)
ylabel('Amplitude')
title ('Train')
```

![](img/bc8d48fdf2085fada03ec857f02d9145_442_0.png)

图 14.1 来自 chirp 和 train 的振幅

sound 函数的第一个参数可以是用于立体声的 n × 2 矩阵。此外，调用 sound 函数时可以省略第二个参数，在这种情况下将使用默认采样频率 8192 Hz。这是内置声音 MAT 文件中存储的频率。

```
>> load train
Fs
Fs =
8192
```

### 练习 14.1

如果你有扬声器，尝试加载其中一个声音 MAT 文件，并使用 sound 函数播放声音。然后，更改频率——例如，将变量 Fs 乘以 2 和 0.5——并再次播放声音。

```
>> load train
>> sound(y, Fs)
>> sound(y, Fs * 2)
>> sound(y, Fs * .5)
```

MATLAB 还有几个其他函数用于读取声音或音频文件并播放它们。在音频文件中，存储了每个音频通道的采样数据。不同计算机平台的行业中使用了多种音频文件格式。扩展名为 .au 的音频文件由 Sun Microsystems 开发，通常与 Java 和 Unix 一起使用，而 Windows PC 通常使用由 Microsoft 开发的 .wav 文件。

MATLAB 具有函数 wavread 用于读取 .wav 文件，wavrecord 用于录制，wavwrite 用于写入声音文件，以及 wavplay 用于播放。这些函数的默认频率为 11,025 Hz。对于 .au 文件，有函数 auread 用于读取和 auwrite 用于以此格式写入。

## 14.2 图像处理

图像表示为图元（称为像素）的网格或矩阵。在 MATLAB 中，图像通常表示为矩阵，其中每个元素对应图像中的一个像素。表示特定像素的每个元素存储该像素的颜色。颜色有两种基本表示方式：

- 真彩色，或 RGB，其中存储三个颜色分量（红、绿、蓝，按此顺序）
- 索引到颜色映射，其中存储的值是指向名为颜色映射的矩阵中某一行的整数。颜色映射在三个单独的列中存储红、绿和蓝分量。

对于具有 $m \times n$ 个像素的图像，真彩色矩阵将是一个大小为 $m \times n \times 3$ 的三维（3D）矩阵。前两个维度表示像素的坐标。第三个索引是颜色分量：`(:, :, 1)` 是红色，`(:, :, 2)` 是绿色，`(:, :, 3)` 是蓝色。

索引表示则是一个 $m \times n$ 的整数矩阵，每个整数都是颜色映射中的一个索引，颜色映射的大小为 $p \times 3$（其中 $p$ 是该特定颜色映射中可用的颜色数量）。颜色映射中的每一行都有三个数字，表示一种颜色：首先是红色，然后是绿色，最后是蓝色分量。

### 14.2.1 颜色映射

当使用颜色映射表示图像时，有两个矩阵：

- 颜色映射矩阵，其维度为 $p \times 3$，其中 $p$ 是可用颜色的数量。每一行存储 0 到 1 范围内的三个实数，表示颜色的红、绿和蓝分量。
- 图像矩阵，维度为 $m \times n$。每个元素都是颜色映射中的一个索引，这意味着它是 1 到 $p$ 范围内的整数。

![](img/bc8d48fdf2085fada03ec857f02d9145_444_0.png)

MATLAB 有几个命名的内置颜色映射；可以使用内置函数 `colormap` 查看和设置它们。`colormap` 的参考页显示了它们。不带任何参数调用函数 `colormap` 将返回当前颜色映射，默认名为 `jet`。

以下内容将当前颜色映射存储在变量 `map` 中，获取矩阵的大小（即该矩阵的行数，换句话说，颜色数量，乘以三列），并显示此颜色映射中的前五行。如果当前颜色映射是默认的 `jet`，则结果如下：

```
>> map = colormap;
>> [r c] = size(map)
r =
 64
c =
 3
>> map(1:5, :)
ans =
     0         0    0.5625
     0         0    0.6250
     0         0    0.6875
     0         0    0.7500
     0         0    0.8125
```

这表明此特定颜色映射中有 64 行，换句话说，有 64 种颜色。它还表明前五种颜色是蓝色的色调。

调用 image 函数的格式为

```
image(mat)
```

其中矩阵 mat 表示 m x n 图像中的颜色（图像中有 m x n 个像素）。如果矩阵的大小为 m x n，则每个元素都是当前颜色映射中的一个索引。

显示 jet 颜色映射（包含 64 种颜色）中颜色的一种方法是创建一个存储 1 到 64 值的矩阵，并将其传递给 image 函数，如图 14.2 所示。当矩阵传递给 image 函数时，矩阵中每个元素的值将用作颜色映射中的索引。

例如，cmap(1,2) 中的值为 9，因此图像中位置 (1,2) 显示的颜色将是颜色映射中第 9 行表示的颜色。通过使用 1 到 64 的数字，我们可以看到此颜色映射中的所有颜色。图显示，第一种颜色是蓝色的色调，最后一种颜色是红色的色调，中间是青色、绿色、黄色和橙色的色调。

```
>> cmap = reshape(1:64, 8, 8)
cmap =
```

| 1 | 9 | 17 | 25 | 33 | 41 | 49 | 57 |
|---|---|---|---|---|---|---|---|
| 2 | 10 | 18 | 26 | 34 | 42 | 50 | 58 |
| 3 | 11 | 19 | 27 | 35 | 43 | 51 | 59 |
| 4 | 12 | 20 | 28 | 36 | 44 | 52 | 60 |
| 5 | 13 | 21 | 29 | 37 | 45 | 53 | 61 |
| 6 | 14 | 22 | 30 | 38 | 46 | 54 | 62 |
| 7 | 15 | 23 | 31 | 39 | 47 | 55 | 63 |
| 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 |

```
>> image(cmap)
```



![](img/bc8d48fdf2085fada03ec857f02d9145_446_0.png)

**图 14.2** jet 颜色映射中的 64 种颜色的彩色显示

另一个示例创建一个 5×5 的随机整数矩阵，范围从 1 到颜色数量（存储在变量 r 中）：生成的图像如图 14.3 所示。

```
>> mat = round(rand(5) * (r - 1) + 1)
mat =
  54   33   13   45   32
   2   46   44   25   58
  44   28   20   56   53
  25   20   35   55   42
  54   13   10   38   53

>> image(mat)
```

当然，这些“图像”相当粗糙；表示像素颜色的元素是相当大的块。更大的矩阵会产生更接近图像的效果，如图 14.4 所示。

```
>> mat = round(rand(500) * (r - 1) + 1);
>> image(mat)
```

虽然 MATLAB 有内置的颜色映射，但也可以使用任何颜色组合创建其他颜色映射。例如，以下代码创建一个仅包含三种颜色（黑色、白色和红色）的自定义颜色映射。然后通过将颜色映射矩阵传递给 colormap 函数，将其设置为当前颜色映射。接着，创建一个 40×40 的随机整数矩阵，范围为 1 到 3（因为只有三种颜色），并将其传递给 image 函数；结果如图 14.5 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_447_0.png)

图 14.3 来自 jet 颜色映射的 5×5 随机颜色显示

![](img/bc8d48fdf2085fada03ec857f02d9145_447_1.png)

图 14.4 500×500 随机颜色显示

![](img/bc8d48fdf2085fada03ec857f02d9145_448_0.png)

**图 14.5** 来自自定义颜色映射的随机颜色

```
>> mycolormap = [0 0 0; 1 1 1; 1 0 0]
mycolormap =
     0     0     0
     1     1     1
     1     0     0

>> colormap(mycolormap)
>> mat = round(rand(40)*(3-1)+1);
>> image(mat)
```

颜色映射中的数字不必是整数；实数表示不同的色调，如默认颜色映射 jet 所示。例如，以下颜色映射让我们可视化不同深浅的红色，如图 14.6 所示。

```
>> colora = [0 0 0; 0.2 0 0; 0.4 0 0; ...
   0.6 0 0; 0.8 0 0; 1 0 0];
>> colormap(colora)
>> vec = 1:length(colora);
>> image(vec)
```

![](img/bc8d48fdf2085fada03ec857f02d9145_449_0.png)

图 14.6 红色的不同深浅

## 练习 14.2

给定以下颜色映射，“绘制”图 14.7 所示的场景。（_提示：_ 预分配图像矩阵。颜色映射中的第一种颜色是白色，这使得此操作更容易。）

```
>> mycolors = [1 1 1; 0 1 0; 0 0.5 0; ...
   0 0.1 0; 0 0 0.5; 0.3 0 0];
```

![](img/bc8d48fdf2085fada03ec857f02d9145_449_1.png)

图 14.7 绘制这棵带有草地和天空的树

### 14.2.2 真彩色矩阵

真彩色矩阵是表示图像的另一种方式。真彩色矩阵是 3D 矩阵。前两个坐标是像素的坐标。第三个索引是颜色分量：(i, :, 1) 是红色，(i, :, 2) 是绿色，(i, :, 3) 是蓝色分量。矩阵中的每个元素的类型为 uint8，这是一种无符号整数类型，存储 0 到 255 之间的值。最小值 0 表示可用的最深色调，因此全 0 会产生黑色像素。最大值 255 表示最亮的色调。例如，对于给定的像素坐标 px 和 py，如果 (px, py, 1) 是 255，(px, py, 2) 是 0，(px, py, 3) 是 0，则该像素将是亮红色。全 255 会产生白色像素。

![](img/bc8d48fdf2085fada03ec857f02d9145_450_0.png)

image 函数将 3D 矩阵中的信息显示为图像。例如，以下代码创建一个 2×2 图像，如图 14.8 所示。该矩阵为 2×2×3，其中第三维是颜色。位置 (1,1) 的像素是红色，位置 (1,2) 的像素是蓝色，位置 (2,1) 的像素是绿色，位置 (2,2) 的像素是黑色。有必要将矩阵转换为 uint8 类型。

```
>> mat(1,1,1) = 255;
>> mat(1,1,2) = 0;
>> mat(1,1,3) = 0;
>> mat(1,2,1) = 0;
>> mat(1,2,2) = 0;
>> mat(1,2,3) = 0;
>> mat(2,1,1) = 255;
>> mat(2,1,2) = 0;
>> mat(2,1,3) = 0;
>> mat(2,2,1) = 255;
>> mat(2,2,2) = 0;
>> mat(2,2,3) = 0;
>> mat = uint8(mat);
>> image(mat)
```

imread 函数可以读取图像文件，例如 JPEG (.jpg) 文件。该函数将彩色图像读入 3D 矩阵。

```
>> myimage = imread('Fishing_1.JPG');
>> size(myimage)
ans =
1536   2048     3
```

在这种情况下，图像表示为真彩色矩阵。这表明图像有 1536×2048 个像素。image 函数将此 3D 矩阵中的信息显示为图像，如图 14.9 所示。

```
>> image(myimage)
```

![](img/bc8d48fdf2085fada03ec857f02d9145_451_0.png)

**图 14.9** 使用 image 显示的来自 JPEG 文件的图像

可以通过操作矩阵中的数字来更改图像。例如，将每个数字乘以 0.75 会使值范围从 0 到 255 变为 0 到 191。由于较大的数字更亮，这会使像素中的色调变暗，如图 14.10 所示。

```
>> dimmer = 0.75*myimage;
>> image(dimmer)
```

![](img/bc8d48fdf2085fada03ec857f02d9145_451_1.png)

**图 14.10** 通过操作矩阵变暗的图像

![](img/bc8d48fdf2085fada03ec857f02d9145_452_0.png)

图 14.11 创建此真彩色矩阵

## 练习 14.3

创建图 14.11 所示的 3×3（×3）真彩色矩阵（轴为默认值）。

## 14.3 图形用户界面简介

图形用户界面，或 GUI，本质上是允许用户使用图形界面（如推按钮、滑块、单选按钮、切换按钮、弹出菜单等）进行输入的对象。GUI 是面向对象编程的一个示例，其中存在层次结构。例如，父对象可以是 Figure 窗口，其子对象将是推按钮和文本框等图形对象。

父用户界面对象可以是 figure、uipanel 或 uibuttongroup。figure 是由 figure 函数创建的 Figure 窗口。uipanel 是将用户界面对象分组在一起的一种方式（“ui”代表 user interface）。uibuttongroup 是将按钮（包括单选按钮和切换按钮）分组在一起的一种方式。

在 MATLAB 中，创建 GUI 有两种基本方法：从头开始编写 GUI 程序，或使用内置的图形用户界面开发环境 (GUIDE)。GUIDE 允许用户以图形方式布局 GUI，MATLAB 会自动为其生成代码。但是，要理解和修改此代码，了解底层编程概念很重要。因此，本节将侧重于编程方法论。

Figure 窗口是任何 GUI 的父对象。只需调用 figure 函数就会弹出一个空白 Figure 窗口。将此 Figure 窗口的句柄赋值给变量，然后使用 get 函数将显示默认属性。这些属性（例如窗口的颜色、屏幕上的位置等）可以使用 set 函数或在最初调用 figure 函数时进行更改。例如，

```
>> f = figure;
```

这会在屏幕顶部附近弹出一个灰色的 figure 框，如图 14.12 所示。

其部分属性摘录如下：

```
>> get(f)
    Color = [0.8 0.8 0.8]
    Colormap = (64 by 3) double array
    Position = [360 502 560 420]
    Units = pixels
    Children = []
    Visible = on
```

![](img/bc8d48fdf2085fada03ec857f02d9145_453_0.png)

图 14.12 屏幕中 figure 的位置

位置向量指定 [left bottom width height]。前两个数字（left 和 bottom）是 figure 框左下角距离显示器屏幕左下角的距离（先从左，再从下）。最后两个数字是 figure 框本身的宽度和高度。所有这些都以默认单位像素为单位。

‘Visible’ 属性 ‘on’ 表示可以看到 Figure 窗口。但是，在创建 GUI 时，常规做法是创建父 Figure 窗口但将其设为不可见。然后，将所有用户界面对象添加到其中并设置属性。完成所有操作后，使 GUI 可见。

大多数用户界面对象使用 uicontrol 函数创建。‘Style’ 属性定义对象的类型，作为字符串。例如，‘text’ 是静态文本框的 Style，通常用作 GUI 中其他对象的标签或用于说明。

以下示例创建一个仅包含 Figure 窗口中静态文本框的 GUI。首先创建 figure 但将其设为不可见。颜色为白色，并给定一个位置。将此 figure 的句柄存储在变量中，允许脚本稍后引用它，例如设置属性。使用 uicontrol 函数创建文本框，定位它（向量指定 Figure 窗口内部的 [left bottom width height]），并在其中放入一个字符串。

请注意，位置是在 Figure 窗口内，而不是在屏幕内。在 figure 顶部放置一个名称。movegui 函数将 GUI（figure）移动到屏幕中央。最后，完成所有操作后，使 GUI 可见。

```
simpleGui.m
function simpleGui
% simpleGui creates a simple GUI with just a static text box
% Format: simpleGui or simpleGui()

% Create the GUI but make it invisible for now while
% It is being initialized
f = figure('Visible', 'off', 'Color', 'white', 'Position', ...
           [300, 400, 450, 250]);

htext = uicontrol('Style', 'text', 'Position', ...
                  [200, 50, 100, 25], 'String', 'My First GUI string');

% Put a name on it and move to the center of the screen
set(f, 'Name', 'Simple GUI')
movegui(f, 'center')

% Now the GUI is made visible
set(f, 'Visible', 'on');
end


如图 14.13 所示的 Figure 窗口将出现在屏幕中央。静态文本框无需与用户交互。

在下一个示例中，我们将允许用户在可编辑文本框中输入字符串，然后 GUI 会以红色显示用户的字符串。在本示例中，将有用户交互。首先用户必须输入一个字符串，一旦发生这种情况，用户在可编辑文本框中的输入将不再显示，而是用户输入的字符串将以较大的红色字体显示在静态文本框中。当用户的操作（称为 *事件*）引起响应时，会发生的是调用（或触发）一个 *回调函数*。这是 GUI 函数中的一个 *嵌套函数*。本示例的算法如下：

- 创建 Figure 窗口，但将其设为不可见。
- 将 Figure 的颜色设为白色，添加标题，并将其移至屏幕中心。
- 创建一个带有输入字符串说明的静态文本框。
- 创建一个可编辑文本框。
  - 其样式为 'edit'。
  - 必须指定回调函数，因为用户输入字符串需要响应（使用嵌套函数的函数句柄）。
- 使 GUI 可见，以便用户可以看到说明并输入字符串。
- 输入字符串时，将调用回调函数 *callbackfn*。请注意，在函数标题中，有两个输入参数，*source* 和 *eventdata*。输入参数 *source* 指的是调用它的 *uicontrol* 对象的句柄；*eventdata* 可以在结构体中存储用户执行操作的信息（例如，按键）。
- 嵌套函数 *callbackfn* 的算法如下：
  - 将之前的 GUI 对象设为不可见。
  - 获取用户输入的字符串。（注：可以使用 *source* 或函数句柄名称 *htext* 来引用输入字符串的对象。）
  - 创建一个静态文本框，以较大字体以红色打印字符串。
  - 使这个新对象可见。

![](img/bc8d48fdf2085fada03ec857f02d9145_455_0.png)

## 图 14.13 带有静态文本框的简单 GUI

```
guiWithEditbox.m
function guiWithEditbox
% guiWithEditbox has an editable text box
% and a callback function that prints the user's
% string in red
% Format: guiWithEditbox or guiWithEditbox()

% Create the GUI but make it invisible for now
f = figure ('Visible', 'off','Color','white','Position',...
    [360, 500, 800, 600] );
% Put a name on it and move it to the center of the screen
set(f, 'Name', 'GUI with editable text')
movegui (f,'center')

% Create two objects: a box where the user can type and
% edit a string and also a text title for the edit box
hstext = uicontrol ('Style','text',...
    'BackgroundColor', 'white',...
    'Position',[100,425,400, 55] ...
    'String', 'Enter your string here');
huitext = uicontrol ('Style','edit',...
    'Position',[100, 400, 400, 40] ...
    'Callback','@callbackfn');

% Now the GUI is made visible
set (f, 'Visible', 'on');

% Call back function
function callbackfn(source,eventdata)
    % callbackfn is called by the 'Callback' property
    % in the editable text box
    set ([hstext huitext],'Visible','off');
    % Get the string that the user entered and print
    % it in big red letters
    printstr = get (huitext,'String');
    hstr = uicontrol ('Style','text',...
        'BackgroundColor', 'white',...
        'Position',[100,400,400,55] ...
        'String',printstr,...
        'ForegroundColor','Red','FontSize',30 );
    set (hstr,'Visible','on')
end
end
```

首次使 Figure 窗口可见时，将显示静态文本和可编辑文本框。在此示例中，用户输入了“hi and how are you？”请注意，要输入字符串，用户必须先在可编辑文本框中单击鼠标。用户输入的字符串如图 14.14 所示。

用户输入字符串并按下 Enter 键后，将执行回调函数；结果如图 14.15 所示。

现在，我们将向 GUI 添加一个推按钮。这次，用户将输入一个字符串，但回调函数将在推按钮被按下时调用。

![](img/bc8d48fdf2085fada03ec857f02d9145_457_0.png)

## 图 14.14 用户在可编辑文本框中输入的字符串

![](img/bc8d48fdf2085fada03ec857f02d9145_457_1.png)

## 图 14.15 回调函数的结果

```
guiWithPushbutton.m
function guiWithPushbutton
% guiWithPushbutton has an editable text box and a pushbutton
% Format: guiWithPushbutton or guiWithPushbutton()

% Create the GUI but make it invisible for now while
% it is being initialized
f = figure('Visible', 'off', 'Color', 'white', 'Position', ...
    [360, 500, 800, 600] )
hstext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [100, 425, 400, 55] , ...
    'String', 'Enter your string here' );
huitext = uicontrol('Style', 'edit', 'Position', [100, 400, 400, 40] );
set( f, 'Name', 'GUI with pushbutton' )
movegui( f, 'center' )

% Create a pushbutton that says "Push me!"
hbutton = uicontrol( 'Style', 'pushbutton', 'String', ...
    'Push me!!', 'Position', [600, 50, 150, 50] , ...
    'Callback', @callbackfn );

% Now the GUI is made visible
set( f, 'Visible', 'on' );

% Call back function
function callbackfn( source, eventdata )
% callbackfn is called by the 'Callback' property
% in the pushbutton
set( [hstext huitext hbutton], 'Visible', 'off' );
printstr = get( huitext, 'String' );
hstr = uicontrol( 'Style', 'text', 'BackgroundColor', ...
    'white', 'Position', [100, 400, 400, 55] , ...
    'String', printstr, ...
    'ForegroundColor', 'Red', 'FontSize', 30 );
set( hstr, 'Visible', 'on' )
end
end
```

在此示例中，用户将字符串输入到编辑框中。但是，按下 Enter 键不会导致调用回调函数；相反，用户必须用鼠标单击按钮。回调与推按钮对象关联。因此，单击按钮将以较大的红色字体显示字符串。带有推按钮的初始配置如图 14.16 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_459_0.png)

## 图 14.16 带有推按钮的 GUI

## 练习 14.4

创建一个可将长度从英寸转换为厘米的 GUI。GUI 应包含一个可编辑文本框，用户在其中输入英寸长度，以及一个显示 'Convert me!' 的推按钮。单击按钮会导致 GUI 计算厘米长度并显示结果。实现此功能的回调函数应保持所有对象可见。这意味着用户可以继续转换长度，直到关闭 Figure 窗口。GUI 应最初显示一个默认长度（例如，1 英寸）。例如，调用该函数可能会显示图 14.17 所示的 Figure 窗口。

然后，当用户输入长度（例如，5.2 英寸）并单击按钮时，Figure 窗口将显示新计算的厘米长度（如图 14.18 所示）。

![](img/bc8d48fdf2085fada03ec857f02d9145_460_0.png)

## 图 14.17 带有推按钮的长度转换 GUI

![](img/bc8d48fdf2085fada03ec857f02d9145_460_1.png)

## 图 14.18 转换 GUI 的结果

另一种可创建的 GUI 对象是滑块。滑块对象具有一个数值，可以通过单击箭头将值上移或下移，或用鼠标拖动条来控制。默认情况下，数值范围为 0 到 1，但可以使用 'Min' 和 'Max' 属性修改这些值。

函数 guislider 在 Figure 窗口中创建一个滑块，其最小值为 0，最大值为 5。它使用文本框显示最小值和最大值，以及滑块的当前值。

```
guislider.m
function guislider
% guislider is a GUI with a slider

f = figure('Visible', 'off','Color','white','Position',...
   [360, 500, 300, 300]);

% Minimum and maximum values for slider
minval = 0;
maxval = 5;

% Create the slider object
slhan = uicontrol('Style','slider','Position',[80,170,100, 50], ...
   'Min', minval, 'Max', maxval,'Callback', @callbackfn);

% Text boxes to show the minimum and maximum values
hmintext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
   'Position', [40, 175, 30, 30], 'String', num2str(minval));
hmaxtext = uicontrol('Style', 'text', 'BackgroundColor', 'white',...
   'Position', [190, 175, 30,30], 'String', num2str(maxval));

% Text box to show the current value (off for now)
```





```
hstext = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[120,100,40,40],'Visible','off');
set(f,'Name','Slider Example')
movegui(f,'center')
set(f,'Visible','on');
% Call back function displays the current slider value
function callbackfn(source,eventdata)
    % callbackfn is called by the 'Callback' property
    % in the slider
    num=get(slhan,'Value');
    set(hstext,'Visible','on','String',num2str(num))
end
end
```

调用该函数会显示图 14.19 中所示的初始配置。
然后，当用户通过滑动条或点击箭头进行交互时，滑块的当前值会显示在其下方，如图 14.20 所示。

## 练习 14.5

使用帮助浏览器查找控制滑块增量值的属性，并修改 guiSlider 函数，使其以 0.5 的增量移动，无论是使用箭头还是滑块。

可以让多个对象调用或触发同一个回调函数。例如，函数 guiMultiplierF 包含两个可编辑的文本框（用于输入要相乘的数字）以及一个显示“乘我！”的推按钮，如图 14.21 所示。三个静态文本框分别显示‘x’、‘=’和乘法结果。回调函数同时关联到推按钮和第二个可编辑文本框。回调函数使用输入参数 source 来确定是哪个对象调用了它；如果由可编辑文本框调用，则以红色显示乘法结果；如果由推按钮调用，则以绿色显示乘法结果。

![](img/bc8d48fdf2085fada03ec857f02d9145_461_0.png)

图 14.19 带滑块的 GUI
图 14.20 显示滑块结果的 GUI
图 14.21 乘法器 GUI

```
guiMultiplierF.m

function guiMultiplierF
% guiMultiplierF has 2 edit boxes for numbers and
% multiplies them
% Format: guiMultiplierF or guiMultiplierF()

f = figure('Visible', 'off','Color','white','Position',...
    [360, 500, 300, 300]);
firstnum = 0;
secondnum = 0;
product = 0;

hstext = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[120,150,40,40], 'String','X');
hstext2 = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[200,150,40,40], 'String','=');
hstext3 = uicontrol('Style','text','BackgroundColor','white',...
    'Position',[240,150,40,40], 'Visible','off');
huitext = uicontrol('Style','edit','Position',[80,170,40,40],...
    'String',num2str(firstnum));
huitext2 = uicontrol('Style','edit','Position',[160,170,40,40],...
    'String',num2str(secondnum),...
    'Callback',@callbackfn);

set(f,'Name','GUI Multiplier')
movegui(f,'center')

hbutton = uicontrol('Style','pushbutton',...
    'String', 'Multiply me!',...
    'Position',[100,50,100,50], 'Callback',@callbackfn);

set(f,'Visible','on');

function callbackfn(source,eventdata)
% callbackfn is called by the 'Callback' property
% in either the second edit box or the pushbutton

firstnum=str2num(get(huitext,'String'));
secondnum=str2num(get(huitext2,'String'));
set(hstext3,'Visible','on',...
'String',num2str(firstnum*secondnum))
if source == hbutton
set(hstext3,'ForegroundColor','g')
else
set(hstext3,'ForegroundColor','r')
end
end
```

GUI 函数也可以有多个回调函数。在示例 guiWithTwoPushbuttons 中，有两个可点击的按钮（见图 14.22）。每个按钮都关联一个唯一的回调函数。如果点击顶部按钮，其回调函数会打印红色感叹号（如图 14.23 所示）。如果点击底部按钮，其回调函数会打印蓝色星号。

![](img/bc8d48fdf2085fada03ec857f02d9145_463_0.png)

图 14.22 带有两个推按钮和两个回调函数的 GUI

![](img/bc8d48fdf2085fada03ec857f02d9145_463_1.png)

图 14.23 第一个回调函数的结果

```
function guiWithTwoPushbuttons.m
function guiWithTwoPushbuttons
% guiWithTwoPushbuttons has two pushbuttons, each
% of which has a separate callback function
% Format: guiWithTwoPushbuttons

% Create the GUI but make it invisible for now while
% it is being initialized
f = figure('Visible', 'off','Color','white',...
    'Position', [360, 500, 400, 400] );
set(f,'Name','GUI with 2 pushbuttons')
movegui( f, 'center')

% Create a pushbutton that says "Push me!!"
hbutton1 = uicontrol('Style','pushbutton','String',...
    'Push me!!', 'Position',[150,275,100,50], ...
    'Callback',@callbackfn1);

% Create a pushbutton that says "No, Push me!!"
hbutton2 = uicontrol('Style','pushbutton','String',...
    'No, Push me!!', 'Position',[150,175,100,50], ...
    'Callback',@callbackfn2);
% Now the GUI is made visible
set(f,'Visible','on');

% Call back function for first button
function callbackfn1(source,eventdata)
% callbackfn is called by the 'Callback' property
% in the first pushbutton
    set([hbutton1 hbutton2],'Visible','off');
    hstr = uicontrol('Style','text',...
        'BackgroundColor','white','Position',...
        [150,200,100,100],'String','!!!!!',...
        'ForegroundColor','Red','FontSize',30);
    set(hstr,'Visible','on');
end

% Call back function for second button
function callbackfn2(source,eventdata)
% callbackfn is called by the 'Callback' property
% in the second pushbutton
    set([hbutton1 hbutton2],'Visible','off');
    hstr = uicontrol('Style','text',...
        'BackgroundColor','white',...
        'Position',[150,200,100,100],...
        'String','****', ...
        'ForegroundColor', 'Blue', 'FontSize', 30);
    set(hstr, 'Visible', 'on')
end
end
```

如果点击第一个按钮，将调用第一个回调函数，从而生成图 14.23 中的图像。

图表和图像可以嵌入 GUI 中。在下一个示例中，guiSliderPlot 显示从 0 到滑块条值的 sin(x) 图表。坐标轴定位在 Figure 窗口内，然后当滑块移动时，回调函数会绘制图表。请注意 'Units' 属性的用法：当设置为 'normalized' 时，Figure 窗口可以调整大小，所有对象都会相应调整大小。

```
function guiSliderPlot.m
function guiSliderPlot
% guiSliderPlot has a slider
% It plots sin(x) from 0 to the value of the slider
% Format: guisliderPlot
f = figure('Visible', 'off', 'Position',...
    [360, 500, 400, 400] );
% Minimum and maximum values for slider
minval = 0;
maxval = 4*pi;
% Create the slider object
slhan = uicontrol('Style','slider','Position',[140,280,100, 50], ...
    'Min', minval, 'Max', maxval,'Callback', @callbackfn);
% Text boxes to show the min and max values and slider value
htmintext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [90, 285, 40,15], 'String', num2str(minval));
htmaxtext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [250, 285, 40,15], 'String', num2str(maxval));
hstext = uicontrol('Style', 'text', 'BackgroundColor', 'white', ...
    'Position', [170, 340, 40,15], 'Visible', 'off');
% Create axes handle for plot
axhan = axes('Units','Pixels','Position', [100,50,200,200] );
set(f, 'Name', 'Slider Example with sin plot')
movegui(f, 'center')
set([slhan,htmintext,htmaxtext,hstext,axhan], 'Units', 'normalized')
set(f, 'Visible', 'on')
% Call back function displays the current slider value & plots sin
function callbackfn(source,eventdata)
% callbackfn is called by the 'Callback' property
% in the slider
num=get(slhan,'Value');
set(hstext,'Visible','on','String',num2str(num))
x = 0:num/50:num;
y = sin(x);
plot(x,y);
end
end
```

图 14.24 显示了窗口的初始配置，其中包含滑块条、左右两侧显示最小值和最大值的静态文本框，以及位于下方的坐标轴。

滑块条移动后，回调函数会绘制从 0 到滑块条位置的 sin(x)，如图 14.25 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_466_0.png)

图 14.24 坐标轴定位在 GUI 中





![](img/bc8d48fdf2085fada03ec857f02d9145_467_0.png)

**FIGURE 14.25** GUI 图形窗口中显示的图表

下一个示例说明了多个功能：单选按钮、将对象分组（在此例中为按钮组），以及在设置位置时使用归一化单位。GUI 使用两个单选按钮向用户提供颜色选择，同一时间只能按下其中一个。GUI 在单选按钮右侧以所选颜色打印一个字符串。

函数 uibuttongroup 创建了一种用于将按钮分组的机制。由于同一时间只能选择一个按钮，因此存在一种名为 SelectionChangeFcn 的回调函数，在选择按钮时会调用该函数。

该函数通过 'SelectedObject' 属性从按钮组中获取所选按钮。然后根据此选择颜色。该属性最初设置为空向量，因此两个按钮均未被选中；默认情况下将选择第一个按钮。

对象的 'Units' 属性设置为 'Normalized'，这意味着位置不是以像素指定，而是作为图形窗口的百分比。这允许调整图形窗口的大小。

```
guiWithButtongroup.m
function guiWithButtongroup
% guiWithButtongroup has a button group with 2 radio buttons
% Format: guiWithButtongroup

% Create the GUI but make it invisible for now while
% it is being initialized
f = figure('Visible', 'off', 'Color', 'white', 'Position', ...
    [360, 500, 400, 400]);

% Create a button group
group = uibuttongroup('Parent', f, 'Units', 'Normalized', ...
    'Position', [.2 .5 .4 .4], 'Title', 'Choose Color', ...
    'SelectionChangeFcn', @whatodo);

% Put two radio buttons in the group
toph = uicontrol(group, 'Style', 'radiobutton', ...
    'String', 'Blue', 'Units', 'Normalized', ...
    'Position', [.2 .7 .4 .2]);

both = uicontrol(group, 'Style', 'radiobutton', ...
    'String', 'Green', 'Units', 'Normalized', ...
    'Position', [.2 .4 .4 .2]);

% Put a static text box to the right
texth = uicontrol('Style', 'text', 'Units', 'Normalized', ...
    'Position', [.6 .5 .3 .3], 'String', 'Hello', ...
    'Visible', 'off', 'BackgroundColor', 'white');

set(group, 'SelectedObject', []) % No button selected yet

set(f, 'Name', 'GUI with button group')
movegui(f, 'center')
% Now the GUI is made visible
set(f, 'Visible', 'on')

function whatodo(source, eventdata)
% whatodo is called by the 'SelectionChangeFcn' property
% in the button group

which = get(group, 'SelectedObject');

if which == toph
    set(texth, 'ForegroundColor', 'blue')
else
    set(texth, 'ForegroundColor', 'green')
end

set(texth, 'Visible', 'on')

end
```

![](img/bc8d48fdf2085fada03ec857f02d9145_469_0.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_469_1.png)

图 14.26 显示了 GUI 的初始配置：按钮组已就位，按钮也已就位（但均未被选中）。

一旦选择了单选按钮，SelectionChangeFcn 就会为字符串选择颜色，该字符串将如图 14.27 所示在右侧的静态文本框中打印。

uibuttongroup 函数专门用于将按钮分组；其他按钮组也可以使用 uipanel 函数以类似方式进行分组。

## 摘要

## 常见陷阱

- 混淆真彩色图像和颜色映射图像。
- 忘记 uicontrol 对象的位置在图形窗口内，而不是在屏幕内。

## 编程风格指南

- 在创建 GUI 时使其不可见，以便所有内容一次性变得可见。

## MATLAB 函数和命令

| chirp | laughter | train |
|---|---|---|
| gong | splat | handel |

| sound | colormap | uibuttongroup |
|---|---|---|
| wavread | jet | uicontrol |
| wavrecord | image | movegui |
| wavwrite | imread | |
| wavplay | uipanel | |

## 练习

- 1. 加载两个内置 MAT 文件声音文件（例如 `gong` 和 `chirp`）。将声音向量存储在两个单独的变量中。确定如何连接这些声音，以便 `sound` 函数会立即依次播放它们；在此处填空：`sound( , 8192)`

- 2. 以下函数 `playsound` 播放一个内置声音。该函数有一个存储名称的单元数组。调用函数时，会传递一个整数，它是该单元数组的索引，指示要播放的声音。默认值为 'train'，因此如果用户传递无效索引，则使用默认值。将加载相应的 MAT 文件。如果用户传递第二个参数，则它是应播放声音的频率（否则使用默认频率）。该函数打印即将播放的声音及其频率，然后实际播放该声音。你需要填写以下函数的其余部分。以下是调用示例（此处无法听到，但会播放声音！）。

```
>> playsound(-4)
You are about to hear train at frequency 8192.0
>> playsound(2)
You are about to hear gong at frequency 8192.0
>> playsound(3, 8000)
You are about to hear laughter at frequency 8000.0
```

```
function playsound(caind, varargin)
%This function plays a sound

soundarray = { 'chirp', 'gong', 'laughter', 'splat', 'train' };
if caind < 1 || caind > length(soundarray)
    caind = length(soundarray);
end
mysound = soundarray{ caind };
eval(['load ' mysound])
% Fill in the rest
```

- 3. 编写一个脚本，使用颜色映射创建图 14.28 中所示的图像。

![](img/bc8d48fdf2085fada03ec857f02d9145_471_0.png)

FIGURE 14.28 使用自定义颜色映射显示四种颜色的图像

- 4. 编写一个脚本，使用 3D 真彩色矩阵创建与练习 3 中相同的图像。

- 5. 编写一个脚本，生成一个 50 x 50 像素的图像。下三角部分（包括对角线）将全为白色。上三角部分的每个元素将随机为红色或绿色，如图 14.29 所示。

- 6. 脚本 randcolors 在图形窗口中显示随机颜色，如图 14.30 所示。它从变量 nColors 开始，即要显示的随机颜色数量（例如，下面是 10）。然后它创建一个颜色映射变量 mycolormap，其中包含那么多随机颜色，这意味着所有三个颜色分量（红色、绿色和蓝色）都是 0 到 1 范围内的随机实数。例如，如果未抑制输出，该变量可能存储以下值：

```
>> randcolors
mycolormap =
   0.3804    0.0119    0.6892
   0.5678    0.3371    0.7482
   0.0759    0.1622    0.4505
   0.0540    0.7943    0.0838
   0.5308    0.3112    0.2290
   0.7792    0.5285    0.9133
   0.9340    0.1656    0.1524
   0.1299    0.6020    0.8258
   0.5688    0.2630    0.5383
   0.4694    0.6541    0.9961
```

然后该脚本在图形窗口中的图像中显示这些颜色。

![](img/bc8d48fdf2085fada03ec857f02d9145_472_0.png)

FIGURE 14.29 随机红绿三角图像

![](img/bc8d48fdf2085fada03ec857f02d9145_472_1.png)

注意：忽略图 14.30 中 y 轴上的数字（它们是默认值）。

FIGURE 14.30 随机颜色的彩虹

![](img/bc8d48fdf2085fada03ec857f02d9145_473_0.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_473_1.png)

**FIGURE 14.31** 亮度感知的描绘

- 7. 人眼有时难以正确感知物体的亮度。例如，在图 14.31 中，两幅图像的中间颜色相同，但由于周围颜色的影响，左侧看起来比右侧更亮。

编写一个脚本生成类似的图形窗口。创建了两个 3 x 3 矩阵。使用默认颜色映射，两者的中间元素都被赋值为 12。对于左侧图像，所有其他元素被赋值为 1，而对于右侧图像，所有其他元素被赋值为 32。使用 subplot 将两幅图像并排显示（此处显示的坐标轴为默认值）。

![](img/bc8d48fdf2085fada03ec857f02d9145_473_2.png)

**FIGURE 14.32** 棋盘格

- 8. 编写一个脚本生成图 14.32 中所示的输出。使用 eye 和 repmat 高效生成所需的矩阵。此外，使用 axis image 纠正纵横比。

在随机游走中，每次采取 '步' 时，都会随机选择一个方向。将随机游走作为图像来观察其演变过程非常有趣。然而，随机游走实际上有非常实际的应用；它们可以用于模拟多种事件，例如森林火灾的蔓延或树枝状晶体的生长。

- 9. 以下函数模拟 '随机游走'，使用矩阵存储随机游走的进展。最初，所有元素都初始化为 1。然后，



“中间”元素被选为随机游走的起点；在该元素中放置一个 2。（注：这些数字最终将代表颜色。）然后，从该起点开始，随机选择当前元素旁边的另一个元素，并将该元素中存储的颜色递增；此过程重复，直到到达矩阵的某条边缘。每次为下一个元素选择元素时，都是通过对每个坐标（x 和 y）随机加 1 或减 1，或者保持不变来完成的。返回的结果矩阵是一个 n × n 矩阵。

```
function randomwalk = randomwalk(n)
walkmat = ones(n);
x = floor(n/2);
y = floor(n/2);
color = 2;
walkmat(x,y) = color;
while x ~= 1 && x ~= n && y ~= 1 && y ~= n
    x = x + randint(1,1,[-1 1]);
    y = y + randint(1,1,[-1 1]);
    color = color + 1;
    walkmat(x,y) = mod(color,65);
end
```

你需要编写一个脚本，调用该函数两次（一次传入 8，一次传入 100），并将生成的矩阵作为图像并排显示。你的脚本必须创建一个包含 65 种颜色的自定义颜色映射；第一种是白色，其余来自颜色映射 jet。例如，结果可能如图 14.33 所示。（注：对于 8 × 8 矩阵，颜色不太可能超出蓝色范围，但对于 \( 100 \times 100 \)，它会多次循环所有颜色，直到到达边缘。）

![](img/bc8d48fdf2085fada03ec857f02d9145_474_0.png)

- 10. 脚本 colorguess 运行一个猜谜游戏。它创建一个 \( n \times n \) 矩阵，并在矩阵中随机选取一个元素。它提示用户猜测该元素（即行索引和列索引）。每次用户猜测时，该元素显示为红色。当用户正确猜中随机选取的元素时，该元素显示为蓝色，脚本结束。以下是运行脚本的示例（随机选取的元素是 [8,4]）。图 14.34 中仅显示了 Figure 窗口的最后一个版本。

```
>> colorguess
Enter the row #: 4
Enter the col #: 5
Enter the row #: 10
Enter the col #: 2
Enter the row #: 8
Enter the row #: 8
Enter the col #: 4
```

![](img/bc8d48fdf2085fada03ec857f02d9145_475_0.png)

- 11. 编写一个脚本，创建一个包含九种颜色的颜色映射：红色、绿色和蓝色各三种深浅。然后，它创建一个 \( 25 \times 25 \) 图像矩阵，其中每个元素都是 1 到 9 之间的随机整数。接下来，它创建一个新的图像矩阵，其中任何特定颜色深浅的像素都被替换为该颜色。图像并排显示，如图 14.35 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_475_1.png)

- 12. 将一个 JPEG 文件放入你的当前文件夹，并使用 imread 将其加载到矩阵中。分别计算并打印矩阵中红色、绿色和蓝色分量的均值，以及每个分量的标准差。

- 13. 某些图像采集系统不够准确，结果会产生噪点图像。要观察此效果，将一个 JPEG 文件放入你的当前文件夹，并使用 imread 加载它。然后，通过随机向该矩阵中每个元素加上或减去一个值 n 来创建一个新的图像矩阵。尝试不同的 n 值。编写一个脚本，使用 subplot 将两幅图像并排显示，并使用 imshow 而不是 image。

- 14. 图像的动态范围是图像中颜色的范围（从最小值到最大值）。将一个 JPEG 文件放入你的当前文件夹。将图像读入矩阵。使用内置函数 min 和 max 确定动态范围，并打印该范围。注意，如果图像是真彩色图像，矩阵将是 3D 的；因此，需要三次嵌套这些函数才能得到总体最小值和最大值。

- 15. 图像的一部分由一个 n × n 矩阵表示。在执行数据压缩然后数据重建技术后，生成的矩阵值接近但不完全等于原始矩阵。例如，下面的 4 × 4 矩阵变量 orig_im 表示真彩色图像的一小部分，fin_im 表示经过数据压缩然后重建后的矩阵。

```
orig_im =
156   44   129   87
18   158   118   102
80   62   138   78
155   150   241   105

fin_im =
153   43   130   92
16   152   118   102
73   66   143   75
152   155   247   114
```

编写一个脚本来模拟此过程，创建一个随机整数的方阵，每个整数在 0 到 255 之间。然后，通过从原始矩阵的每个元素随机加上或减去一个随机数（在一个相对较小的范围内，例如 0 到 10）来修改它以创建新矩阵。然后，计算两个矩阵之间的平均差异。

- 16. 将一个 JPEG 文件放入你的当前文件夹。使用你自己的 JPEG 文件名输入以下脚本。

```
I = imread('xxx.jpg');
[r c h] = size(I);
newc(:,:,:) = I(:,c:-1:1,:);
figure(1)
subplot(2,1,1)
image(I);
subplot(2,1,2)
image(newc);
```

确定脚本的功能。在脚本中添加注释，逐步解释它。另外，尝试使用 `imshow` 而不是 `image`。

- 17. 将两个不同的 JPEG 文件放入你的当前文件夹。将两者读入矩阵变量。要叠加图像，如果矩阵大小相同，元素可以简单地逐元素相加。但是，如果它们大小不同，一种处理方法是将较大的矩阵裁剪为与较小的矩阵相同的大小，然后将它们相加。编写一个脚本来实现此功能。

- 18. 编写一个函数，在 Figure 窗口中间附近创建一个带有一个静态文本框的简单 GUI。在字符串中放入你的名字，并将文本框的背景颜色设置为白色。

- 19. 编写一个函数，在 Figure 窗口中间附近创建一个带有一个可编辑文本框的 GUI。在字符串中放入你的名字。GUI 应该有一个回调函数，将用户的字符串打印两次，上下排列。

- 20. 编写一个函数，创建一个计算矩形面积的 GUI。它应该有用于长度和宽度的可编辑文本框，以及一个推按钮，用于计算面积并在静态文本框中打印结果。

- 21. 编写一个函数，创建一个带有 GUI 的简单计算器。GUI 应该有两个可编辑文本框，用户在其中输入数字。应该有四个推按钮，分别显示四种运算（+、-、*、/）。当按下四个推按钮之一时，运算类型应显示在两个可编辑文本框之间的静态文本框中，运算结果应显示在一个静态文本框中。如果用户尝试除以零，应在静态文本框中显示错误消息。

- 22. 编写一个函数，创建一个带有 cos(x) 图的 GUI。应该有两个可编辑文本框，用户可以在其中输入 x 的范围。

- 23. 编写一个函数，创建一个带有图的 GUI。使用按钮组允许用户在多个要绘制的函数中进行选择。

- 24. 修改本章中任何示例 GUI，以使用归一化单位而不是像素。

- 25. 修改任何示例 GUI，以使用 'HorizontalAlignment' 属性将可编辑文本框中的文本左对齐。

- 26. 修改文本中的 gui_slider 示例，在回调函数中包含一个持久计数变量，用于计算滑块被移动的次数。此计数应显示在右上角的静态文本框中，如图 14.36 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_477_0.png)

图 14.36 带计数的滑块

- 27. 风寒指数（WCF）衡量在给定气温（T，华氏度）和风速（V，英里/小时）下感觉有多冷。公式大约为 WCF = 35.7 + 0.6 T - 35.7 (V^0.16) + 0.43 T (V^0.16)。编写一个 GUI 函数，为温度和风速显示滑块。GUI 将为给定值计算 WCF，并在文本框中显示结果。为两个滑块选择适当的最小值和最大值。




# 高级数学

- 曲线拟合
- 最佳拟合
- 符号数学
- 多项式
- 次数
- 阶
- 离散
- 连续
- 数据采样
- 插值
- 外推
- 最小二乘法
- 回归
- 复数
- 实部
- 虚部
- 纯虚数
- 共轭复数
- 模
- 复平面

- 15.1 将曲线拟合到数据 ......473
- 15.2 复数 ...481
- 15.3 符号数学 ...488
- 15.4 微积分：积分与微分 .........495

在本章中，介绍了 MATLAB® 软件中选定的高级数学及相关内置函数。在许多应用中，数据被采样，从而得到离散数据点。通常希望将曲线拟合到数据上。曲线拟合是指找到最能拟合数据的曲线。

本章首先探讨将简单多项式拟合到数据。其他主题包括复数以及微积分中微分和积分的简要介绍。符号数学是指对符号进行数学运算。还介绍了一些符号数学函数，它们都位于 MATLAB 的 Symbolic Math Toolbox 中，包括用于求解方程的 solve 函数。（请注意，这是一个工具箱，因此可能并非普遍可用。）

## 15.1 将曲线拟合到数据

MATLAB 拥有多个曲线拟合函数；Curve Fitting Toolbox 拥有更多此类函数。最简单的一些曲线是不同次数的多项式，将在下文介绍。

### 15.1.1 多项式

简单曲线是不同次数或阶数的多项式。次数是表达式中最高指数的整数。例如：

- 一条直线是形式为 ax + b（或更明确地 ax^1 + b）的一阶（或次数为 1）多项式。
- 二次项是形式为 ax^2 + bx + c 的二阶（或次数为 2）多项式。
- 三次项（次数为 3）的形式为 ax^3 + bx^2 + cx + d。

MATLAB 将多项式表示为系数的行向量。例如，多项式 x^4 + 2x^3 - 4x + 3 将由向量 [1 2 -4 3] 表示。多项式 2x^4 - x^2 + 5 将由 [2 0 -1 0 5] 表示；注意 x^3 和 x^1 的零项。

内置函数 sym2poly 和 poly2sym 在符号表达式与多项式向量之间进行转换。例如：

```
>> mypoly = [1 2 -4 3];
>> poly2sym(mypoly)
ans =
x^3 + 2*x^2 - 4 * x + 3
>> mypoly = [2 0 -1 0 5];
>> poly2sym(mypoly)
ans =
2 * x^4 - x^2 + 5
>> sym2poly(ans)
ans =
2 0 -1 0 5
```

注意：这是一个数学表达式，不是 MATLAB！

MATLAB 中的 roots 函数可用于查找由多项式表示的方程的根。例如，对于数学函数 f(x) = x^4 - 2x^2 - 8x + 3

求解方程 f(x) = 0：

```
>> roots([4 -2 -8 3])
ans =
-1.3660
1.5000
0.3660
```

函数 polyval 将在 x 处计算多项式 p 的值；形式为 polyval(p,x)。例如，多项式 -2x^2 + x + 4 在 x = 3 处求值，结果为 -2 * 9 + 3 + 4，即 -11：

```
>> p = [-2 1 4];
>> polyval(p,3)
ans =
-11
```

参数 x 可以是向量：
```
>> polyval(p,1:3)
ans =
3 -2 -11
>> polyval(p, [5 7])
ans =
-41 -87
```

### 15.1.2 曲线拟合

数据可以是离散的（例如，一组物体重量）或连续的。在许多应用中，连续属性被采样，例如：

- 每小时记录的温度
- 每十分之一英里记录的汽车速度
- 放射性材料衰变时每秒记录的质量
- 声音波形转换为数字音频文件时的音频

采样以 (x,y) 点的形式提供数据，然后可以绘制图形。例如，假设某日下午 2 点到 6 点每小时记录一次温度；向量可能如下：

```
>> x = 2:6;
>> y = [65 67 72 71 63];
```

然后图表可能如图 15.1 所示。

### 15.1.3 插值与外推

在许多情况下，希望估计采样数据点以外的值。例如，我们可能想要估计下午 2:30 或下午 1 点的温度。插值是指估计记录数据点之间的值。外推是指估计记录数据范围之外的值。实现此目的的一种方法是将曲线拟合到数据，并使用该曲线进行估计。曲线拟合是找到“最能拟合”数据的曲线。

如前所述，简单曲线是不同次数的多项式。因此，曲线拟合涉及找到最能拟合数据的最佳多项式——例如，对于二次项

![](img/bc8d48fdf2085fada03ec857f02d9145_480_0.png)

图 15.1 每小时采样温度的图表

形式为 ax^2 + bx + c 的多项式，意味着找到产生最佳拟合的 a、b 和 c 的值。找到穿过数据的最佳直线意味着找到方程 ax + b 中 a 和 b 的值。

MATLAB 有一个名为 polyfit 的函数来执行此操作。函数 polyfit 使用最小二乘算法找到最能拟合数据的指定次数多项式的系数。传递给该函数的有三个参数：表示数据的向量和所需多项式的次数。例如，要拟合表示温度的点的一条直线（次数 1），对 polyfit 函数的调用将是

```
>> polyfit(x,y,1)
ans =
   0.0000   67.6000
```

这表示最佳直线的形式为 0x + 67.6。

然而，从图中（如图 15.2 所示），二次项似乎是一个更好的拟合。以下将创建向量，然后通过数据点拟合一个次数为 2 的多项式，并将值存储在名为 coeffs 的向量中。

```
>> x = 2:6;
>> y = [65 67 72 71 63];
>> coeffs = polyfit(x,y,2)
coeffs =
-1.8571   14.8571   41.6000
```

![](img/bc8d48fdf2085fada03ec857f02d9145_481_0.png)

图 15.2 带有直线拟合的采样温度

这表明 MATLAB 已确定最能拟合这些数据点的二次项为 -1.8571x^2 + 14.8571x + 41.6。因此，变量 coeffs 现在存储表示该多项式的系数向量。

然后可以使用函数 polyval 在指定值处计算多项式。例如，我们可以在 x 向量中的每个值处求值：

```
>> curve = polyval(coeffs,x)
curve =
63.8857 69.4571 71.3143 69.4571 63.8857
```

这将为 x 向量中的每个点生成 y 值，并将其存储在名为 curve 的向量中。将所有这些结合起来，以下名为 polytemp 的脚本创建 x 和 y 向量，通过这些点拟合一个二阶多项式，并在同一图上绘制点和曲线。调用它将生成图 15.3 中看到的图表。曲线在此图上看起来不够平滑，但这是因为 x 向量中只有五个点。

```
polytemp.m
% Fits a quadratic curve to temperature data
x = 2:6;
y = [65 67 72 71 63] ;
coeffs = polyfit(x,y,2) ;
curve = polyval(coeffs,x);
plot( x,y, 'ro',x,curve)
xlabel( 'Time')
ylabel( 'Temperatures')
title( 'Temperatures one afternoon')
axis([1 7 60 75] )
```

### 练习 15.1

要使曲线更平滑，请修改脚本 polytemp 以创建一个用于绘制曲线的新 x 向量，该向量包含更多点。请注意，数据点的原始 x 向量必须保持不变：

要估计不同时间的温度，可以对离散 x 点使用 polyval；不必与整个 x 向量一起使用。例如，要在给定数据点之间进行插值并估计下午 2:30 的温度，将使用 2.5。

```
>> polyval(coeffs,2.5)
ans =
67.1357
```

![](img/bc8d48fdf2085fada03ec857f02d9145_482_0.png)

图 15.3 带有二次曲线的采样温度

此外，polyval 可以用于超出给定数据点进行外推。例如，要估计下午 1 点的温度：

```
>> polyval(coeffs,1)
ans =
54.6000
```

曲线拟合越好，这些插值和外推值就越精确。

使用 subplot 函数，我们可以循环显示将次数为 1、2 和 3 的曲线拟合到某些数据之间的差异。例如，以下脚本将为温度数据完成此操作。（注意：变量 morex 存储 100 个点，因此图表将平滑。）

```
polytempsubplot.m
% Fits curves of degrees 1–3 to temperature
% data and plots in a subplot
x = 2:6;
y = [65 67 72 71 63];
morex = linspace(min(x), max(x));
for pd = 1:3
    coefs = polyfit(x, y, pd);
    curve = polyval(coefs, morex);
    subplot(1, 3, pd)
    plot(x, y, 'ro', morex, curve)
    xlabel('Time')
    ylabel('Temperatures')
    title(sprintf('Degree %d', pd))
    axis([1.7 60 70])
end
```

执行脚本

```
>> polytempsubplot
```

创建图 15.4 中所示的 Figure 窗口。

### 15.1.4 最小二乘法

polyfit 函数使用最小二乘回归方法。要找到使用最小二乘回归最能拟合的直线 y = mx + b 的方程，m 和 b 的方程为：

m = \(\frac{n\sum x_i y_i - \sum x_i \sum y_i}{n\sum x_i^2 - (\sum x_i)^2}\)
b = \(\bar{y} - m\bar{x}\)

其中 n 是 x 和 y 中的点数，所有求和均从 i = 1 到 n，ȳ 和 x̄ 分别表示向量 y 和 x 的均值。这些方程将不


![](img/bc8d48fdf2085fada03ec857f02d9145_484_0.png)

图 15.4 用于显示带有 1、2 和 3 次曲线的温度的子图

此处可推导；可通过在 MATLAB 帮助浏览器中搜索“least squares”找到推导过程。

最小二乘回归在以下函数 mylinfit 中实现，该函数接收两个向量 x 和 y，并返回 m 和 b 的值。这是 polyfit 函数用于 1 次多项式所用的相同算法，因此返回相同的值。

```
mylinfit.m

function [m,b] = mylinfit(x,y)
% mylinfit implements a least squares regression for a
% straight line of the form y = mx+b
% Format: mylinfit(x,y)

n = length(x); % Assume y has same length
numerator = n * sum(x .* y) - sum(x)*sum(y);
denom = n * sum(x .^ 2) - (sum(x))^2;
m = numerator/denom;
b = mean(y) - m*mean(x);
end
```

![](img/bc8d48fdf2085fada03ec857f02d9145_485_0.png)

图 15.5 直线 y = x 和三个数据点

```
>> x = [-1 1 2];
>> y = [-1 0 3];
>> [m,b] = mylinfit(x,y)
m =
    1.2143
b =
   -0.1429
>> polyfit(x,y,1)
ans =
    1.2143   -0.1429
```

最小二乘拟合最小化实际数据与直线预测数据之间差值的平方和。在此情况下，被识别为“最佳”直线的是 y = 1.2143x – 0.1429。

如果我们不知道那是最佳直线，可能会猜测最贴合数据的直线是 y = x。该图如图 15.5 所示。

这条直线穿过其中一个点，但“分割”了另外两个点，即一个点在直线下方一个单位，另一个点在直线上方。因此，它似乎拟合数据良好。然而，我们将把它与 polyfit 和函数 mylinfit 找到的直线进行比较。

表 15.1 显示原始点的 x 坐标、y 坐标、直线 y = x 预测的 y 坐标以及差值（数据 – 预测）。

差值的平方和为 0 + 1 + 1，即 2。然而，根据最小二乘算法，使用直线 y = 1.2143x – 0.1429 的值如表 15.2 所示。这些差值的平方和为 1.7857，优于（即小于）上述直线所得差值的平方和。事实上，polyfit 最小化差值的平方和。

| x | 数据 y | 预测 y | 差值 |
|---|---|---|---|
| -1 | -1 | -1 | 0 |
| 1 | 0 | 1 | -1 |
| 2 | 3 | 2 | 1 |

| x | 数据 y | 预测 y | 差值 |
|---|---|---|---|
| -1 | -1 | -1.3571 | 0.3571 |
| 1 | 0 | 1.0714 | -1.0714 |
| 2 | 3 | 2.2857 | 0.7143 |

例如，对于前面的时间和温度向量：

```
>> x = 2:6;
>> y = [65 67 72 71 63];
```

interp1 函数可用于在点之间进行插值；例如，

```
>> interp1(x,y,3.5)
ans =
   69.5000
```

```
>> interp1(x,y,2.5)
ans =
   66
```

要使用线性插值方法（即默认方法）进行外推，还需传递字符串 'linear' 和 'extrap'。

```
>> interp1(x,y,1,'linear','extrap')
ans =
   63
```

```
>> interp1(x,y,7,'linear','extrap')
ans =
   55
```

## 15.2 复数

复数通常写成形式
z = a + bi

其中 a 称为复数 z 的实部，b 是 z 的虚部，i 是 \(\sqrt{-1}\)。

我们已经看到，在 MATLAB 中，i 和 j 都是返回 \(\sqrt{-1}\) 的内置函数（因此，它们可以被视为内置常数）。可以使用 i 或 j 创建复数，例如 "5 + 2i" 或 "3 - 4j"。虚部的值与常数 i 或 j 之间不需要乘法运算符。

> 注意
> 这是数学家通常书写复数的方式；在工程中，它通常写作 a + bj，其中 j = \(\sqrt{-1}\)。如果复数形式为 z = bi（换句话说，如果 a 为 0），则它是纯虚数。

### 快速问题！

表达式 "3i" 的值是否与 "3 * i" 相同？

答案：这取决于 i 是否已被用作变量名。如果 i 已被用作变量（例如，for 循环中的迭代变量），则表达式 "3 * i" 将使用变量的定义值，结果不会是复数。因此，在处理复数时，使用 ii 或 jj 而非仅 i 或 j 是个好主意。无论 i 和 j 是否已被用作变量，表达式 ii 和 jj 始终会产生复数。

```
>> i = 5;
>> i
i =
   5
>> 3i
ans =
   0 + 3.0000i
```

MATLAB 还有一个函数 **complex** 将返回一个复数。它接收两个数字，按顺序为实部和虚部，或者只接收一个数字，即实部（因此虚部为 0）。以下是在 MATLAB 中创建复数的示例：

```
>> z1 = 4 + 2i
z1 =
  4.0000 + 2.0000i

>> z2 = sqrt(-5)
z2 =
  0 + 2.2361i

>> z3 = complex(3,-3)
z3 =
  3.0000 - 3.0000i

>> z4 = 2 + 3j
z4 =
  2.0000 + 3.0000i

>> z5 = (-4) ^ (1/2)
ans =
  0.0000 + 2.0000i

>> myz = input('Enter a complex number: ')
Enter a complex number: 3 + 4i
myz =
  3.0000 + 4.0000i
```

请注意，即使在表达式中使用 j，结果中也会使用 i。MATLAB 在工作区窗口（或使用 **who**）中显示此处创建的变量类型为 **double (complex)**。MATLAB 有函数 **real** 和 **imag**，分别返回复数的实部和虚部。

```
>> real(z1)
ans =
  4
```

```
>> imag(z3)
ans =
  -3
```

为了打印复数，disp 函数会自动显示两部分：

```
>> disp(z1)
  4.0000 + 2.0000i
```

fprintf 函数仅打印实部，除非两部分分别打印：

```
>> fprintf('%f\n', z1)
4.000000
>> fprintf('%f %f\n', real(z1), imag(z1))
4.000000 2.000000
>> fprintf('%f + %fi\n', real(z1), imag(z1))
4.000000 + 2.000000
```

isreal 函数如果参数没有虚部则返回逻辑 1（真），如果参数有虚部（即使为 0）则返回逻辑 0（假）。例如，

```
>> isreal(z1)
ans =
0
>> z6 = complex(3)
z6 =
  3
>> isreal(z6)
ans =
0
>> isreal(3.3)
ans =
1
```

对于前面的变量 z6，尽管它显示答案为 3，但它实际上存储为 3 + 0i，并且在工作区窗口中也是这样显示的。因此，isreal 返回逻辑假，因为它存储为复数。

### 15.2.1 复数相等

如果两个复数的实部和虚部都相等，则它们相等。在 MATLAB 中，可以使用相等运算符。

```
>> z1 == z2
ans =
0
```

```
>> complex(0,4) == sqrt(-16)
ans =
1
```

### 15.2.2 复数加减

对于两个复数 z1 = a + bi 和 z2 = c + di，

```
z1 + z2 = (a + c) + (b + d)i
```

```
z1 - z2 = (a - c) + (b - d)i
```

例如，我们将在 MATLAB 中编写一个函数来加两个复数并返回结果复数。

### 编程概念

在大多数情况下，要加两个复数，必须分离实部和虚部，分别相加以返回结果。

```
addcomp.m

function outc = addcomp( z1, z2)
% addcomp adds two complex numbers z1 and z2 &
% returns the result
% Adds the real and Imaginary parts separately
% Format: addcomp(z1,z2)

realpart = real( z1) + real( z2);
imagpart = imag( z1) + imag( z2);
outc = realpart + imagpart * 1i;
end
```

```
>> addcomp(3 + 4i, 2 - 3j)

ans =
5.0000 + 1.0000i
```

### 高效方法

MATLAB 自动执行此操作来加两个复数（或相减）。

```
addcomp2.m

function outc = addcomp2( z1, z2)
% addcomp2 adds two complex numbers z1 and z2 &
% returns the result
% Format: addcomp2( z1,z2)

outc = z1 + z2;
end
```

```
>> addcomp2(3 + 4i, 2 - 3j)

ans =
5.0000 + 1.0000i
```





### 15.2.3 复数乘法

对于两个复数 z1 = a + bi 和 z2 = c + di，

```
z1 * z2 = (a + bi) * (c + di)

= a * c + a * di + c * bi + bi * di

= a * c + a * di + c * bi - b * d

= (a * c - b * d) + (a * d + c * b) * i
```

例如，对于复数

```
z1 = 3 + 4i
z2 = 1 - 2i
```

乘法结果在数学上定义为

```
z1 * z2 = (3 * 1 - -8) + (3 * -2 + 4 * 1) * i = 11 - 2i
```

当然，在 MATLAB 中这是自动的：

```
>> z1 * z2
ans =
 11.0000 - 2.0000i
```

### 15.2.4 复共轭与绝对值

复数 z = a + bi 的复共轭是 \bar{z} = a - bi。复数 z 的模（或绝对值）是 |z| = √(a² + b²)。在 MATLAB 中，有内置函数 conj 用于复共轭，abs 函数返回绝对值。

```
>> z1 = 3 + 4i
z1 =
 3.0000 + 4.0000i

>> conj(z1)
ans =
 3.0000 - 4.0000i

>> abs(z1)
ans =
 5
```

### 15.2.5 表示为多项式的复数方程

我们已经看到，MATLAB 将多项式表示为系数的行向量；当表达式或方程涉及复数时，这也适用。例如，多项式 x² + x - 3 + 2i 将由向量 [1 1 -3 + 2i] 表示。MATLAB 中的 roots 函数可用于查找由多项式表示的方程的根。例如，求解方程 z^2 + z - 3 + 2i = 0：

```
>> roots([1 1 -3 + 2i])

ans =

-2.3796 + 0.5320i
1.3796 - 0.5320i
```

polyval 函数也可以用于此多项式。例如：

```
>> cp = [1 1 -3 + 2i]
cp =
1.0000 1.0000 -3.0000 + 2.0000i

>> polyval(cp, 3)
ans =
9.0000 + 2.0000i
```

### 15.2.6 极坐标形式

任何复数 z = a + bi 都可以看作复平面上的一个点 (a,b) 或向量，其中水平轴是 z 的实部，垂直轴是 z 的虚部。因此，a 和 b 是笛卡尔或直角坐标。由于向量可以用其直角坐标或极坐标表示，复数也可以用其极坐标 r 和 theta 给出，其中 r 是向量的模，theta 是一个角度。

从极坐标转换为直角坐标：
a = r cos theta
b = r sin theta

从直角坐标转换为极坐标：
r = |z| = sqrt(a^2 + b^2)
theta = arctan(b/a)

因此，复数 z = a + bi 可以写成 r cos theta + (r sin theta)i，或者
z = r (cos theta + i sin theta)

由于 \( e^{i\theta} = \cos \theta + i \sin \theta \)，复数也可以写成 \( z = re^{i\theta} \)。在 MATLAB 中，r 可以使用 abs 函数求得，而有一个内置函数用于求 \( \theta \)，称为 angle。

```
>> z1 = 3 + 4i;
r = abs(z1)
r =
 5
>> theta = angle(z1)
theta =
 0.9273
>> r * exp(i * theta)
ans =
 3.0000 + 4.0000i
```

### 15.2.7 绘图

绘制复数数据通常使用以下几种方法：

- 使用 plot 将实部与虚部进行绘图。
- 使用 plot 仅绘制实部。
- 使用 plot 在一个图中绘制实部和虚部，并带有图例。
- 使用 polar 绘制模和角。

对单个复数或复数向量使用 plot 函数将绘制实部与虚部；例如，plot(z) 与 plot(real(z), imag(z)) 相同。另一个示例：对于复数 z1 = 3 + 4i，这将绘制点 (3,4)（使用大星号以便我们可以看到它！），如图 15.6 所示。

```
>> z1 = 3 + 4i;
>> plot(z1, '*', 'MarkerSize', 12)
>> xlabel('Real part')
>> ylabel('Imaginary part')
>> title('Complex number')
```

## 练习 15.2

创建以下复数变量：

```
c1 = complex(0,2);
c2 = 3 + 2i;
c3 = sqrt(-4);
```

然后，执行以下操作：

- 获取 c2 的实部和虚部。
- 使用 disp 打印 c1 的值。
- 以 'a + bi' 的形式打印 c2 的值。
- 确定是否有任何变量彼此相等。
- 用 c1 减去 c2。
- 将 c2 乘以 c3。
- 获取 c2 的复共轭和模。
- 将 c1 转换为极坐标形式。
- 绘制 c2 的实部与虚部。

![](img/bc8d48fdf2085fada03ec857f02d9145_493_0.png)

图 15.6 复数图

## 15.3 符号数学

符号数学意味着对符号（而不是数字！）进行数学运算。例如，a + a 是 2a。符号数学函数位于 MATLAB 的符号数学工具箱中。工具箱包含相关函数，是 MATLAB 的附加组件。（因此，这可能是也可能不是您自己的系统的一部分。）符号数学工具箱包含一种求解方程的替代方法，因此在本章中介绍。

要了解符号函数，可以使用 help：

```
help toolbox\symbolic
```

### 15.3.1 符号变量和表达式

MATLAB 有一种称为 sym 的类型用于符号变量和表达式；这些与字符串一起使用。例如，要创建符号变量 a 并执行刚才描述的加法，首先通过将字符串 'a' 传递给 sym 函数来创建符号变量：

```
>> a = sym('a');
>> a + a
ans =
2 * a
```

符号变量也可以存储表达式。例如，变量 b 和 c 存储符号表达式：

```
>> b = sym('x^2') ;
>> c = sym('x^4') ;
```

可以对符号变量和表达式执行所有基本数学运算（例如，加、减、乘、除、乘幂等）。以下是示例：

```
>> c/b
ans =
x^2
```

```
>> b^3
ans =
x^6
```

```
>> c*b
ans =
x^6
```

```
>> b = sym('x^2 + 4 * x^2')
ans =
5 * x^2
```

从最后一个示例可以看出，MATLAB 会在这些表达式中合并同类项，将 x^2 和 4x^2 相加得到 5x^2。

以下通过传递字符串创建符号表达式，但不会自动合并项：

```
>> sym('z^3 + 2 * z^3')
ans =
z^3 + 2 * z^3
```

另一方面，如果 z 最初就是一个符号变量，则表达式周围不需要引号，并且项会自动合并：

```
>> z = sym('z');
>> z^3 + 2 + z^3
ans =
2 * z^3 + 2
```

如果希望使用多个变量作为符号变量名，syms 函数是一种快捷方式，而不是反复使用 sym。例如，

```
>> syms x y z
does the same thing as
>> x = sym('x');
>> y = sym('y');
>> z = sym('z');
```

### 15.3.2 简化函数

有几个函数用于处理表达式并简化项。并非所有表达式都可以简化，但 simplify 函数会尽其所能简化表达式，包括合并同类项。例如，

```
>> x = sym('x');
>> myexpr = cos(x)^2 + sin(x)^2
myexpr =
cos(x)^2 + sin(x)^2
>> simplify(myexpr)
ans =
1
```

函数 collect、expand 和 factor 用于多项式表达式。collect 函数收集系数，例如：

```
>> x = sym('x');
>> collect(x^2 + 4 * x^3 + 3 * x^2)
ans =
4 * x^2 + 4 * x^3
```

expand 函数会展开项，而 factor 则执行相反操作：

```
>> expand((x + 2) * (x - 1))
ans =
x^2 + x - 2

>> factor(ans)
ans =
(x + 2)*(x - 1)
```

如果参数不可因式分解，则原始输入参数将不做修改地返回。

subs 函数将在表达式中替换符号变量的值。例如，

```
>> myexp = x^3 + 3 * x^2 - 2
myexp =
x^3 + 3 * x^2 - 2
>> subs(myexp,3)
ans =
52
```

如果表达式中有多个变量，则默认会选择一个变量进行替换（在此例中为 x），或者可以指定要替换的变量：

```
>> syms a b x
>> varexp = a * x^2 + b * x;
>> subs(varexp,3)
ans =
9 * a + 3 * b
```

```
>> subs(varexp,'a',3)
ans =
3 * x^2 + b * x
```

使用符号数学时，MATLAB 默认使用有理数，这意味着结果保持为分数形式。例如，执行加法 1/3 + 1/2 通常会得到一个双精度值：

```
>> 1/3 + 1/2
ans =
0.8333
```

但是，通过使表达式符号化，结果也是符号的。任何数值函数（例如，double）都可以更改这一点：

```
>> sym(1/3 + 1/2)
ans =
5/6
>> double(ans)
ans =
0.8333
```

numden 函数将分别返回符号表达式的分子和分母：

```
>> sym(1/3 + 1/2)
ans =
5/6
```





>> [n, d] = numden(ans)
n =
5
d =
6

>> [n, d] = numden((x^3 + x^2)/x)
n =
x^2 * (x + 1)
d =
x

### 15.3.3 显示表达式

pretty 函数将使用指数显示这些表达式。例如：

```
>> b = sym('1/x^2')
b =
1/x^2
```

```
>> pretty(b)
  2
  x
```

MATLAB 中有几个名称以“ez”开头的绘图函数，它们执行从符号表达式到数字的必要转换并绘制它们。例如，函数 ezplot 将在 x 范围从 –2π 到 2π 处绘制二维图，并将表达式作为标题。表达式

```
>> ezplot('x^3 + 3 * x^2 - 2')
```

![](img/bc8d48fdf2085fada03ec857f02d9145_497_0.png)

生成的图形如图 15.7 所示。ezplot 函数的定义域也可以指定；例如，要将 x 轴更改为 0 到 π 的范围，可将其指定为向量。结果如图 15.8 所示。

```
>> ezplot('cos(x)', [0 pi])
```

图 15.7 使用 ezplot 生成的图

![](img/bc8d48fdf2085fada03ec857f02d9145_498_0.png)

### 图 15.8 使用自定义 x 轴的 ezplot 结果

### 15.3.4 求解方程

我们已经使用矩阵表示法见过几种求解联立线性方程组的方法。MATLAB 还可以使用符号数学求解方程组。

solve 函数求解方程，并将解作为符号表达式返回。解可以使用任何数值函数（例如 double）转换为数字：

```
>> x = sym('x');
>> solve('1/2 * x^2+x = 6')
ans =
3/2
-2
```

```
>> double(ans)
ans =
1.5000
-2.0000
```

如果将表达式而非方程传递给 solve 函数，它将把表达式设为 0 并求解得到的方程。例如，以下将求解 3x^2 + x = 0：

```
>> solve('3 * x^2 + x')
ans =
0
-1/3
```

如果有多个变量，MATLAB 会选择求解哪个变量。在以下示例中，求解方程 ax^2 + bx = 0。有三个变量。从结果可以看出，结果用 a 和 b 表示，方程是求解 x 的。MATLAB 内置了规则，指定如何选择求解哪个变量。例如，如果 x 在方程或表达式中，它将始终是首选。

```
>> solve('a * x^2 + b * x')
ans =
0
-b/a
```

但是，可以指定求解哪个变量：

```
>> solve('a * x^2 + b * x','b')
ans =
-a * x
```

MATLAB 还可以求解方程组。在此示例中，x、y 和 z 的解作为包含 x、y 和 z 字段的结构返回。各个解是存储在结构字段中的符号表达式。

```
>> solve('4 * x - 2 * y + z = 7', 'x + y + 5 * z = 10', '-2 * x + 3 * y - z = 2')
ans =
x: [1 x 1 sym]
y: [1 x 1 sym]
z: [1 x 1 sym]
```

要引用结构字段中的各个解，使用点运算符。

```
>> x = ans.x
x =
124/41
```

```
>> y = ans.y
y =
121/41
```

```
>> z = ans.z
z =
33/41
```

然后可以使用 double 函数将符号表达式转换为数字，并将三个未知数的结果存储在向量中。

```
>> double([x y z])
ans =
3.0244   2.9512   0.8049
```

## 15.4 微积分：积分与微分

MATLAB 具有对数学函数 f(x) 执行常见微积分运算（如积分和微分）的函数。

### 15.4.1 积分与梯形法则

函数 f(x) 在 x = a 到 x = b 的极限之间的积分写作

\(\int_a^b f(x)dx\)

并定义为从 a 到 b 曲线 f(x) 下方的面积，只要函数位于 x 轴上方。数值积分技术涉及对此进行近似。

近似曲线下方面积的一种简单方法是从 f(a) 到 f(b) 画一条直线，并计算所得梯形的面积为

\((b - a) \frac{f(a) + f(b)}{2}\)

在 MATLAB 中，这可以作为函数实现。

### 编程概念

这是一个将函数句柄和极限 a 和 b 传递给它的函数：

```
trapint.m
function int = trapint(fnh, a, b)
% trapint approximates area under a curve f(x)
% from a to b using a trapezoid
% Format: trapint (handle of f, a, b)
int = (b-a) * (fnh(a) + fnh(b)) / 2;
end
```

例如，要为函数 f(x) = 3x^2 - 1 调用它，定义一个匿名函数并将其句柄传递给 trapint 函数。

```
>> f = @(x) 3 * x .^ 2 - 1;
approxint = trapint(f, 2, 4)
approxint =
58
```

### 高效方法

MATLAB 有一个内置函数 trapz，它将实现梯形法则。将包含 x 值和 y = f(x) 的向量传递给它。例如，使用先前定义的匿名函数：

```
>> x = [2 4];
>> y = f(x);
>> trapz(x,y)
ans =
58
```

对此的改进是将 a 到 b 的范围划分为 n 个间隔，对每个间隔应用梯形法则，然后求和。例如，在前面的情况中，如果有两个间隔，你将从 f(a) 到 f((a+b)/2) 画一条直线，然后从 f((a+b)/2) 到 f(b) 画一条直线。

### 编程概念

以下是对先前函数的修改，将函数句柄、极限和间隔数传递给它：

```
trapint.m
function intsum = trapint(fnh, lowrange,highrange, n)
% trapint approximates area under a curve f(x) from
% a to b using a trapezoid with n intervals
% Format: trapint(handle of f, a, b, n)
intsum = 0;
incr = (highrange - lowrange)/n;
for a = lowrange: incr : highrange - incr
    b = a + incr;
    intsum = intsum + (b-a) * (fnh(a) + fnh(b))/2;
end
end
```

例如：这近似了先前给出的带有两个间隔的函数的积分：

```
>> trapint(f,2,4,2)
ans =
55
```

### 高效方法

要使用内置函数 trapz 完成同样的事情，创建包含值 2、3 和 4 的 x 向量：

```
>> x = 2:4;
>> y = f(x)
>> trapz(x,y)
ans =
55
```

在这些示例中，使用了直线（即一阶多项式）。其他方法涉及高阶多项式。内置函数 quad 使用 Simpson 方法。通常向其传递三个参数：函数的句柄和极限 a 和 b。例如，对于先前的函数：

```
>> quad(f,2,4)
ans =
54
```

### 15.4.2 微分

函数 y = f(x) 的导数写作 df/dx（或 f'(x)），定义为因变量 y 相对于 x 的变化率。导数是给定点处函数切线的斜率。

MATLAB 有一个 polyder 函数，用于求多项式的导数。例如，对于多项式 x^3 + 2x^2 - 4x + 3（由向量 [1 2 -4 3] 表示），其导数通过以下方式求得：

```
>> origp = [1 2 -4 3];
>> diffp = polyder(origp)
diffp =
3   4   -4
```

这表明导数是多项式 3x^2 + 4x - 4。然后可以使用 polyval 函数求某些 x 值的导数，例如 x = 1、2 和 3：

```
>> polyval(diffp, 1:3)
ans =
3   16   35
```

导数可以写作极限

![](img/bc8d48fdf2085fada03ec857f02d9145_502_0.png)

并可以用差分方程近似。

请回顾，MATLAB 有一个内置函数 diff，它返回向量中相邻元素之间的差值。对于函数 y = f(x)（其中 x 为向量），f '(x) 的值可以近似为 diff(y) 除以 diff(x)。例如，方程 x ^ 3 + 2x ^ 2 - 4x + 3 可以写成匿名函数。可以看出，近似导数与使用 polyder 和 polyval 得到的值很接近。

```
>> f = @(x) x .^ 3 + 2 * x .^ 2 - 4 * x + 3;
>> x = 0.5 : 3.5
x =
    0.5000    1.5000    2.5000    3.5000
>> y = f(x)
y =
    1.6250    4.8750   21.1250   56.3750
>> diff(y)
ans =
    3.2500   16.2500   35.2500
>> diff(x)
ans =
    1     1     1
>> diff(y) ./ diff(x)
ans =
    3.2500   16.2500   35.2500
```

### 15.4.3 Symbolic Math Toolbox 中的微积分

Symbolic Math Toolbox 中有几个函数可以执行符号微积分运算（例如，diff 用于微分，int 用于积分）。例如，要了解 int 函数，可在命令行窗口中：

```
>> help sym/int
```

例如，要查找函数 f(x) = 3x^2 - 1 的不定积分：

```
>> syms x
>> int(3 * x ^ 2 - 1)
ans =
x ^ 3 - x
```

要查找该函数从 x = 2 到 x = 4 的定积分：

```
>> int(3 * x ^ 2 - 1, 2, 4)
ans =
54
```

可以使用 limit 函数求极限。例如，对于先前描述的差分方程：

```
>> syms x h
>> f
f =
  @(x) x .^ 3 + 2 * x .^ 2 - 4 * x + 3
>> limit((f(x+h) - f(x)) / h, h, 0)
ans =
3 * x ^ 2 - 4 + 4 * x
```





为了求导，我们不再使用匿名函数，而是以符号形式编写它：

```
>> syms x f
>> f = x^3 + 2 * x^2 - 4 * x + 3
f =
x^3 + 2*x^2 - 4*x + 3
>> diff(f)
ans =
3 * x^2 - 4 + 4 * x
```

## 练习 15.3

对于函数 2x^2 - 5x + 3：

- 求该函数的不定积分。
- 求该函数从 x = 2 到 x = 5 的定积分。
- 近似计算从 x = 2 到 x = 5 曲线下的面积。
- 求其导数。
- 近似求导数。

## 总结

### 常见陷阱

- 忘记 fprintf 函数默认仅打印复数的实部
- 将外推过远，超出数据集范围

### 编程风格指南

- 曲线拟合越好，插值和外推值就越精确。
- 处理符号表达式时，通常最好一开始就将所有变量设为符号变量。

| sym2poly | conj | numden |
|---|---|---|
| poly2sym | angle | pretty |
| roots | polar | ezplot |
| polyval | sym | solve |
| polyfit | syms | trapz |
| interp1 | simplify | quad |
| complex | collect | polyder |
| real | expand | int |
| imag | factor | limit |
| isreal | subs | |

## 练习

- 1. 将以下多项式表示为系数行向量：

  2x^1 - 3x^2 + x = 5
  3x^4 + x^2 - 2x + 4

- 2. 求以下函数方程 f(x) = 0 的根。另外，创建 x 和 y 向量，并在 -3 到 3 的范围内绘制该函数图像，以可视化解。

  f(x) = 3x^2 - 2x - 5

- 3. 在 x = 4、x = 6 和 x = 8 处求多项式表达式 3x^4 + 4x^2 + 2x - 2 的值。

- 4. 有时多项式方程的根是复数。例如，创建多项式行向量变量 pol：

  >> pol = [1 3 6 5];

  使用 roots 函数求根。另外，使用 ezplot(poly2sym(pol)) 查看图像。然后，将 pol 中的最后一个数字从 5 改为 -7，再次求根并查看图像。

- 5. 创建一个包含 1 到 20 整数的向量 x。创建一个向量 y，存储 20 个随机整数，每个在 -2 到 +2 的范围内。通过这些点拟合一条直线。在同一张图上绘制数据点和直线。

- 6. 肺的顺应性或弹性定义为：

  Compliance = \frac{\Delta Volume}{\Delta Pressure}

  在生物医学工程生理学实验室中，使用肺活量计测量给定压力下的肺容积，压力由压力传感器测量。收集了以下数据：

  | 压力 | 容积 |
  |---|---|
  | 0 cm H2O | 1.750 L |
  | 5 cm H2O | 2.500 L |
  | 10 cm H2O | 3.750 L |
  | 15 cm H2O | 4.000 L |
  | 20 cm H2O | 4.750 L |

  编写一个脚本来创建表示这些数据的向量。接着，脚本将找到最能拟合数据的直线，并在同一张图上将数据绘制为圆圈并绘制直线。这条直线的斜率即为肺和胸壁的实际顺应性。为坐标轴加上标签并添加标题。

- 7. 在不同时间测得电路中的电压，如下所示：

  time: 1 2 3 4 5 6 7
  voltage: 1.1 1.9 3.3 3.4 3.1 3.3 7.1

  通过数据点拟合一条直线，然后将这条直线与样本电压一起绘制。根据你的直线，确定电压为 5 时的时间。

- 8. 编写一个脚本，生成一个包含 10 个随机整数的向量，每个整数在 0 到 100 的范围内。如果这些整数在此范围内均匀分布，则按从低到高排序后，它们应该落在一条直线上。为验证这一点，通过这些点拟合一条直线，并用图例同时绘制点和直线。例如，测试时随机整数可能为

  ```
  95 23 61 49 89 76 46 2 82 44
  ```

  图表可能类似于图 15.9 中所示。

  ![](img/bc8d48fdf2085fada03ec857f02d9145_506_0.png)

  图 15.9 随机整数的直线曲线拟合

- 9. 编写一个函数，接收以 x 和 y 向量形式表示的数据点。如果向量长度不相同，则它们无法表示数据点，因此应打印错误消息。否则，函数将通过这些点拟合一个随机次数的多项式，并绘制点和生成的曲线，标题中指定多项式的次数。多项式次数必须小于数据点数 n，因此函数必须生成 1 到 n - 1 范围内的随机整数作为多项式次数。

- 10. 每小时进行一次温度读数（从下午 1 点开始，但结束时间可能不同），并存储在名为 readings 的向量中。编写一个名为 halftime 的函数，接收该向量作为参数，并使用二次插值（二阶）来确定实际记录温度之间每半小时的温度。然后，函数在同一张图上绘制原始温度读数（用圆圈表示点）、半小时处的插值温度（用 + 表示这些点）以及用于插值的二次曲线。在图表上放置图例以区分曲线。不能假设原始向量使用的小时数。例如，函数可能如下调用：

  ```
  >> readings = [33, 40, 42, 41, 39, 32];
  >> halffit(readings)
  ```

  ![](img/bc8d48fdf2085fada03ec857f02d9145_507_0.png)

  图 15.10 每半小时插值一次的温度

- 11. 已创建一些数据点，其中 y 值先上升到峰值然后再下降。然而，不是通过这些点拟合一条二次曲线，而是希望通过这些点拟合两条直线：一条从起始点经过 y 值最大的点，另一条从 y 值最大的点开始到最后一个点。编写一个函数 fscurve，接收 x 和 y 向量作为输入参数，并将原始点绘制为红色星号（*），两条直线使用默认颜色、线宽等。图 15.11 显示了调用函数示例产生的图形窗口。

  ```
  >> y = [2 4.3 6.5 11.11 8.8 4.4 3.1];
  >> x = 1:length(y);
  >> fscurve(x, y)
  ```

  ![](img/bc8d48fdf2085fada03ec857f02d9145_508_0.png)

  图 15.11 两条直线

  不能假设你了解数据的任何信息，只能假设它们确实先上升到峰值然后再下降。

- 12. 已创建向量 x 和 y 来表示 x 和 y 点。向量长度相同（设为 n）。编写一个名为 fitsubs 的函数，接收这些向量并在图形上显示将次数为 1、2、3 ... n - 1 的多项式拟合到数据之间的差异。例如，如果数据如下所示，图形窗口将类似于图 15.12。

  ```
  >> x = 1:4;
  >> y = [23 35 46 39];
  >> fitsubs (x,y)
  ```

- 13. 为四个点创建向量。通过这些点拟合一条直线，也拟合一个二次曲线。在同一张图上绘制这两条曲线和这些点，并添加图例。

- 14. 创建一个存储数据点的数据文件（x 值在一列，y 值在第二列）。编写一个脚本来执行以下操作：

  - 读取数据点。
  - 将直线拟合到这些点。
  - 创建一个向量 diff，存储每个 x 值对应的实际 y 值与直线预测 y 值之间的差。
  - 求并打印向量 diff 的标准差。
  - 绘制原始数据点和直线
  - 打印实际 y 值大于预测值的个数。
  - 打印实际数据 y 值在预测 y 值 1（正负）范围内的个数。

  ![](img/bc8d48fdf2085fada03ec857f02d9145_509_0.png)

  图 15.12 用于演示次数递增曲线的子图

- 15. 某地点一天中每三小时记录一次温度（华氏度）。使用 24 小时制（午夜为 0），例如，数据可能如下：

  | 时间 | 0 | 3 | 6 | 9 | 12 | 15 | 18 | 21 |
  |---|---|---|---|---|---|---|---|---|
  | 温度 | 55.5 | 52.4 | 52.6 | 55.7 | 75.6 | 77.7 | 70.3 | 66.6 |

  - 为数据创建向量。
  - 绘制数据。
  - 找到拟合数据的曲线。
  - 是什么时候温度为 60 度？65 度？

  河流和溪流中水流量的数据对设计桥梁的土木工程师以及关注洪水等灾难性事件环境影响的环境工程师来说非常重要。

- 16. 某日神秘河流的水流速率如图 15.13 及其后表所示。时间以小时为单位，水流速率以立方英尺每秒为单位。编写一个脚本，将 3 次和 4 次多项式拟合到数据，并为两个多项式创建子图。在两个图中还要以黑色圆圈绘制原始数据。子图标题应包含拟合多项式的次数。此外，为图表添加适当的 x 和 y 标签。





![](img/bc8d48fdf2085fada03ec857f02d9145_510_0.png)

### 图 15.13 神秘河流流量

| 时间 | 0 | 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 |
|---|---|---|---|---|---|---|---|---|---|
| 流量 | 800 | 980 | 1090 | 1520 | 1920 | 1670 | 1440 | 1380 | 1300 |

### 17. 编写一个函数，接收表示数据点的 x 和 y 向量。你可以假设向量长度相同，且 x 向量中的值均为正数，尽管不一定是整数。该函数将对这些点拟合二次和三次多项式。它将用黑色星号（*）绘制原始数据点，同时也绘制曲线（在 x 向量给定的范围内每条曲线各取 100 个点，使曲线看起来非常平滑）。它还将生成一个随机整数 x 值，并使用曲线在该 x 值处进行插值。随机整数的范围必须在原始 x 向量的范围内，以便是插值而非外推（例如，在下面的示例中，x 值范围从 0.5 到 5.5，因此生成的随机整数在 1 到 5 的范围内）。插值结果应使用红色星号（*）绘制，两者的平均值应使用红色圆圈绘制（不过，曲线的坐标轴和颜色为默认值）。例如，图 15.14 中的图是通过调用该函数并传入 x 和 y 向量生成的（随机整数为 4）。

![](img/bc8d48fdf2085fada03ec857f02d9145_511_0.png)

### 图 15.14 随机插值

### 18. 汽车在高速公路多个点上的距离（英里）和速度（英里/小时）被测量，并将存储在文件中，然后读入名为 tripdata 的变量。例如，tripdata 可能包含：

| 1 | 44 |
|---|---|
| 10 | 45 |
| 50 | 65 |
| 100 | 60 |
| 150 | 55 |

可以假设有两列；第一列是距离，第二列是速度。不能假设行数已知。算法如下：

- 创建数据文件并将其加载到矩阵变量中，然后将数据分离为两个向量。
- 将直线拟合到数据上。
- 在同一张图上绘制数据点和直线，并在坐标轴上添加适当的标签（而不仅仅是 'x' 和 'y'）。

### 19. 编写一个函数，接收表示数据点的 x 和 y 向量。该函数将在一个图形窗口中创建一个图，显示这些数据点为圆圈，并在上半部分显示对这些点拟合得最好的二次多项式，在下半部分显示三次多项式。上半部分图的线宽为 3，颜色为灰色。下半部分图为蓝色，线宽为 2。例如，图形窗口可能如图 15.15 所示。

![](img/bc8d48fdf2085fada03ec857f02d9145_512_0.png)
![](img/bc8d48fdf2085fada03ec857f02d9145_512_1.png)

### 图 15.15 具有不同线条属性的二次和三次多项式子图

坐标轴为默认值。请注意，更改线宽也会改变数据点圆圈的大小。无需使用循环。

### 20. 自积雪开始堆积以来，在一个非常寒冷的地点每周测量一次雪深（英寸）。此时季节已变，天气变暖，雪堆开始消融但尚未完全消失。每周记录的雪深存储在名为 `snowdat.dat` 的文件中。例如，文件可能包含以下内容：

```
8 20 31 42 55 65 77 88 95 97 89 72 68 53 44
```

编写一个脚本，通过拟合数据点的二次曲线来预测雪将在哪一周完全消失。这将被称为“雪完全消失的周数”，并将向上取整。例如，如果数据如之前所示，雪将在第 18 周消失。脚本将生成图 15.16 所示格式的图，显示文件中的原始数据点以及从第 1 周到雪消失周的曲线。雪消失周数也将打印在标题中。x 轴范围应从 0 到雪消失周数，y 轴范围应从 0 到最大积雪深度。

### 21. 名为 `acme.dat` 的数据文件存储了 Acme Products Corporation 去年每个季度的成本和销售额。文件中有四行，每行包含该季度的成本

![](img/bc8d48fdf2085fada03ec857f02d9145_513_0.png)

### 图 15.16 雪融化预测

随后是销售额。例如，文件可能包含以下内容：

```
2.2   4.4
4     3.8
6.5   6.5
11.1  10.5
```

编写一个脚本，将其加载到矩阵中，然后将成本和销售额分离为向量。创建一个图形窗口，显示四个季度的成本、销售额和利润的柱状图。接下来，外推以确定下一季度的成本可能是多少（假设呈线性增长）。

### 22. 将以下复数存储在变量中，并以 a + bi 的形式打印它们。

```
\frac{3 - 2i}{\sqrt{3}}
```

### 23. 创建以下复数变量：

```
c1 = 2 - 4i;
```

```
c2 = 5 + 3i;
```

对变量执行以下操作：

- 相加。
- 相乘。
- 获取每个的共轭复数和模。
- 将其表示为极坐标形式。

### 24. 将表达式 \(z^3 - 2z^2 + 3 - 5i\) 表示为系数行向量，并将其存储在变量 `compoly` 中。使用 `roots` 函数求解 \(z^3 - 2z^2 + 3 - 5i = 0\)。另外，使用 `polyval` 求当 \(z = 2\) 时 `compoly` 的值。

### 25. 确定如何使用 `polar` 函数以极坐标形式绘制复数的模和相位角。

### 26. 复数的实部和虚部分别存储在不同的变量中。例如：
```
>> rp = [1 1 3 6];
>> ip = [2 0 3 4 9];
```
确定如何使用 `complex` 函数将这些分开的部分组合成复数，例如：
`1.1000 + 2.0000i 3.0000 + 0.3000i 6.0000 + 4.9000i`

### 27. 使用 `solve` 求解联立方程 x - y = 2 和 x^2 + y = 0。在同一张图上绘制相应的函数 y = x - 2 和 y = -x^2，x 范围从 -5 到 5。

### 28. 对于以下方程组，
```
2x_1 + 2x_2 + x_3 = 2
x_3 + 2x_2 = 1
x_1 + x_2 + 3x_3 = 3
```
用符号形式写出并使用 `solve` 函数求解。从符号解中，创建一个数值（**双精度**）等价向量。

### 29. 对于以下方程组，
```
4x_1 - x_2 - x_3 + 3x_4 = 10
-2x_1 + 3x_2 + x_3 - 5x_4 = -3
x_1 + x_2 - x_3 + 2x_4 = 2
3x_1 + 2x_2 - 4x_3 = 4
```
使用 `solve` 函数求解。使用任何其他方法（在 MATLAB 中！）验证答案。

### 30. 生物医学工程师正在为糖尿病患者开发胰岛素泵。为此，了解餐后胰岛素如何从体内清除非常重要。任意时刻 t 的胰岛素浓度由以下方程描述
\(C = C_0 e^{-30t/m}\)

其中 C0 是胰岛素的初始浓度，t 是时间（分钟），m 是人的质量（千克）。使用 solve 确定，对于质量为 65 kg 的人，初始浓度为 90 降至 10 需要多长时间。使用 double 以分钟为单位获取结果。

### 31. 分析电路时，通常需要求解联立方程。为了求解节点 a、b、c 上的电压 Va、Vb 和 Vc，方程如下：

```
2(Va - Vb) + 5(Va - Vc) - e^-t = 0
2(Vb - Va) + 2Vb + 3(Vb - Vc) = 0
Vc = 2sin(t)
```

找出如何使用 solve 函数求解 Va、Vb 和 Vc，使得解以 t 的形式返回。

### 32. 细菌菌落中细胞的繁殖对许多环境工程应用（如废水处理）很重要。公式

```
log(N) = log(N0) + t/T log(2)
```

可用于模拟此过程，其中 N0 是原始种群，N 是时间 t 时的种群，T 是种群数量翻倍所需的时间。使用 solve 函数确定以下内容：如果 N0 = 10^2，N = 10^8，且 t = 8 小时，则翻倍时间 T 是多少？使用 double 以小时为单位获取结果。

### 33. 使用符号函数 int，求函数 4x^2 + 3 的不定积分，以及该函数从 x = -1 到 x = 3 的定积分。另外，使用 trapz 函数对其进行近似。

### 34. 使用 quad 函数近似曲线 4x^2 + 3 从 -1 到 3 下方的面积。首先，创建一个匿名函数并将其句柄传递给 quad 函数。

### 35. 使用 polyder 函数求 2x^3 - x^2 + 4x - 5 的导数。





## Index

### A

- abs, 34

- 绝对值, 复数, 485

- 动作, 87

- 算法, 46

- all, 163, 165

- and, 85

- 角度, 487

- 动画, 图形, 334–335

- 匿名函数
  - 函数句柄, 301–302
  - 保存, 303

- any, 7, 8

- any, 163

- 追加, 64, 65

- 区域, 329, 330f, 340

- 函数参数, 69, 72–73, 178–179, 184–185
  - 可变数量的参数, 306–311

- 数组
  - 创建, 374–375

- 数组操作, 158–159

- 数组, 22, 245

- ASCII, 19

- 赋值运算符, 6

- 赋值语句, 6–10

- 结合律, 12

- 音频文件, 参见 声音文件

- 增广矩阵, 化简, 388

- 平均值, 参见 均值

- 轴, 59, 62–63, 327

- axis, 327

### B

- 回代, 390, 416

- 回代, 高斯消元, 387, 388, 389, 390

- 带状矩阵, 372

- bar, 61, 352, 329, 330f, 339–340, 354–355

- bar3, 335–336

- barh, 329, 330f

- bar3h, 335–336

- 基础工作区, 197

- 箱, 331–333

- 二元运算符, 11

- 二分查找, 424–427

- 空白, 16

- 块分区, 398

- 布尔表达式, 83

- 分支语句, 83

- 断点, 204–205

- 错误, 202

- 内置函数, 13–15

### C

- 微积分
  - 微分, 497–498
  - 积分和梯形法则, 495–497
  - 符号数学, 498–499
  - 梯形法则, 495–497

- 回调函数, 449, 450–454, 451f

- 按值调用方法, 184

- 调用, 函数, 13

- 级联 if-else, 94

- 类型转换, 16–17

- cell, 14

- cell, 246

- 单元数组, 246
  - 列向量单元数组, 246–247
  - 创建, 246–247
  - 元素和属性
    - 单元索引, 248, 249, 250
    - 单元绘图, 列表, 248–249
    - 内容寻址, 247
    - 字符串存储, 250–252
    - 2 × 2 矩阵, 247
    - 引用和显示元素及属性, 247–250
  - 行向量单元数组, 字符串存储, 246

- celldisp, 249

- 单元索引, 248, 249, 250

- cellplot, 249

- cellstr, 251

- char, 16, 20, 220, 235

- 字符, 19, 215

- 字符代码, 19

- 字符集, 19

- char 字符串, 250–251

- char 类型, 16

- chirp, 435, 436–437, 436f

- 类, 15

- 类, 15

- clear, 9

- clf, 命令, 199

- clf, 61, 327

- clock, 18

- 关闭文件, 280

- collect, 490

- 冒号运算符, 22–23

- colormap, 438–443

- 列向量, 21, 25

注：页数后跟 b 表示方框，f 表示图形，t 表示表格。

- comet, 334

- comet3, 337

- 命令历史记录窗口, 6

- 命令窗口, 4, 5f, 84

- 命令行编辑, 248–249, 260

- 注释, 49

- 复数, 49

- complex, 481–488

- 复数, 481–488
  - 绝对值, 485
  - 加法和减法, 484
  - 复共轭, 485–486
  - 指数, 483
  - 乘法, 485
  - 乘法运算符, 481–482
  - 绘图, 487–488
  - 极形式, 486–487
  - 多项式表示, 485–486
  - 实部和虚部, 482

- 计算机程序, 45, 47
  - 字符串, 218–220
  - 向量, 23

- 条件, 83, 87

- 条件循环, 115

- cond, 485

- 常量, 15

- 轮廓索引, 247, 248–249

- 控制字符, 216

- 转换字符, 53

- cos, 63, 64f

- 计数循环, 115

- 计数, 143–144

- cross, 580–581

- 叉积, 向量, 380–381

- cumprod, 124, 168, 403–405

- cumsum, 137, 168, 403–405

- 当前文件夹, 5

- 当前文件夹, 5, 6, 47

- 曲线拟合, 475
  - 离散/连续数据, 475
  - 插值和外推, 475
  - polyfit, 478–481
  - 多项式, 476
  - 样本数据, 475

- 圆柱函数, 366

### D

- 数据库, 246

- 结构体, 246

- 数据结构, 参见 结构体

- 数据库, 223

- dbquit, 204–205

- dbquit, 204–205

- dbstop, 204–205

- deblank, 224–225

- 调试, 204–205

- 编辑器/调试器, 204–205

- 错误类型, 202–203

- 函数函数, 205–206

- 输入, 203–204

- 递减, 变量, 8

- 默认输入设备, 46

- 默认输出设备, 46

- 分隔符, 230

- demo, 4

- det, 385

- 行列式, 矩阵, 384

- diag, 370

- 对角矩阵, 370

- diff, 497–498

- 微分, 微积分, 497–498

- 矩阵维度, 29–34

- disp, 52, 53, 89, 253–254, 277, 482–483

- 除法, 11

- 除法, 11, 39, 382–383

- 文档, 49

- dot, 380

- 点运算符, 253

- 点积, 向量, 380–381

- double, 15, 16–17, 20–21, 255, 264, 279–280, 491, 493–495

- 双精度, 15

### E

- echo, 204

- 回显打印, 120, 126–127

- 编辑器/调试器, 204–205

- 元素, 行操作 (EROs), 386

- 元素, 21

- 矩阵元素级运算符, 165

- 省略号, 11

- else, 83, 91, 93, 94, 95

- elseif 子句, 94–98
  - 逻辑表达式, 98

- 空矩阵, 50, 216

- 空向量, 35–37

- end, 31, 87, 116, 139, 312–313

- 文件结束, 280

- 相等, 84

- 相等矩阵, 368–369

- 错误检查, 146–148
  - fprintf, 145–148
  - while 循环, 145–148

- 错误消息, 52

- 错误, 类型, 202–203

- eval, 233, 233f, 236, 256, 331

- eventdata, 449

- Excel 电子表格文件读写, 291–293

- 执行, 47

- 执行, 47

- exp(x), 15, 192, 193

- expand, 490

- 指数计数法, 54

- 幂运算, 11

- 外推, 475–478, 481

- eye, 372

- exp, 492, 492f

### F

- factor, 490

- 阶乘, 118

- factorial, 118, 303

- false, 16, 83, 84–85, 87, 90–91, 102–103, 139, 140, 160–161, 161–162, 164, 226–227, 234, 411, 483

- fclose, 279, 280, 283–284, 289

- feof, 280

- feof(fid), 280

- fgetl, 306

- fgets, 279–280, 282, 290

- field, 279–280

- fieldnames, 252

- 文件名, 256

- 字段宽度, 54

- figure, 61, 327, 446, 447f

- 文件
  - 追加数据, 65
  - 关闭, 278–279
  - 数据写入, 64–65
  - 输入和输出, 63–67, 277
  - 底层函数, 66, 277, 278–291
  - 模式, 64
  - 打开, 278–279
  - 读取, 65–67, 279–280
  - 电子表格文件读写, 291–293
  - 写入, 291–293

- 文件标识符, 278–279

- 文件输入和输出
  - 文件类型, 277
  - 底层文件 I/O 函数, 参见 底层文件 I/O
  - MAT 文件, 293–294
  - 写入和读取电子表格文件, 291–293

- find, 164

- findstr, 228–229, 238

- fix, 14

- flipdim, 31, 32

- fliplr, 31, 32, 68

- 浮点数表示, 15

- floor, 14

- fopen, 278–279, 281, 283–284, 289

- for 循环, 116–128
  - 与 if 语句结合, 125–126
  - 输入, 126–128
  - 嵌套循环, 128–139
  - 在操作中不使用迭代变量, 126
  - 预分配向量, 123–124
  - 求和和乘积, 117–124
  - 向量求和和乘积, 119–123

- format, 10–11

- format (计算机), 10–11

- format long, 10–11

- format loose, 10–11

- format short, 10

- 格式字符串, 52–53

- 格式化, 52

- for 循环消除, 387, 389

- fplot, 305

- fprintf, 52–53, 54, 56, 130, 221, 223, 238–244, 254, 277, 282–283, 289, 291, 483, 499

- fscanf, 279–280, 282–283, 284, 295

- fprintf, 304

- 函数, 69–70, 177–178, 182
  - 匿名函数, 301–303
  - 调用, 71–72
  - 函数句柄, 303–306
  - 头部, 69, 70, 71, 73, 178–179, 180, 182, 184, 185, 188, 190, 255, 307–308, 311, 449
  - 局部变量, 74–75
  - 嵌套函数, 312–313
  - 传递多个参数, 72–74
  - 传递无参数, 184–185
  - 递归函数, 313–318, 426
    - 调用, 316–317
    - 无限递归, 314
  - 返回多个值, 178–182
  - 不返回任何值, 177–178
  - 返回值, 13, 45–46, 178, 183–184
  - 用户定义函数, 68, 177–185
  - 可变数量的参数
    - 输入参数, 306–309
    - 输出参数, 309–311

- function, 69, 177–178

- 函数函数, 303–306

- 函数句柄, 301–302

- 函数函数, 303–306

- 函数桩, 205–206

### G

- 高斯消元, 386–392

- 高斯-约当消元, 386–392

- gca, 353–354

- 几何平均数, 406

- get, 341–343

- getframe, 334–335

- 全局变量, 199

- 图形用户界面开发环境 (GUIDE), 446–447

- 图形用户界面 (GUI), 446–463
  - 回调函数, 449–454, 451f, 457–459, 457f
  - 定义, 454–455
  - 事件, 449–450
  - 图形窗口位置, 447, 447f
  - 图形窗口, uipanel 和 uibuttongroup 对象, 446
  - 嵌套函数, 449–450
  - 对象
    - 按钮组, 461, 463, 463f
    - 可编辑文本框, 450, 451f
    - 归一化单位, 461
    - 推按钮, 452–454, 453f
    - 单选按钮, 463, 463f
    - 滑块, 435–471, 454, 455, 455f
    - 静态文本框, 449, 449f
  - 绘图, 460, 461f
  - 位置向量, 448
  - 'SelectedObject' 属性, 461
  - Style 属性, 448
  - 'Units' 属性, 461–463
  - 'Visible' 属性, 448

- 图形
  - 核心对象, 344–351
  - 属性, 341
  - 属性, 341–351

- 大于, 84

- grid, 61, 327, 335, 336f

- GUI, 参见 图形用户界面

### H

- H 线, 49

- 句柄图形和绘图属性
  - 颜色属性, 343
  - 核心对象, 343
  - 边缘颜色, 347, 347f
  - 线对象, 344–345, 345f, 346, 346f
  - patch 函数, 349, 349f, 350
  - 矩形对象, 348, 348f, 349f
  - 散点图, 345–346
  - set 和 set 和 faces, 349–351
  - 获取, 341–343
  - 图形基元, 341
  - 设置, 343

- 调和平均数, 405

- help, 4, 13–15

- helpdesk, 4

- help 函数, 184

- help 主题, 13, 14, 58, 401, 403

- hist, 331–333, 403

- 直方图, 331–333

- hold, 61, 327

### I

- I, 15

- 标识符名称, 9, 104

- 单位矩阵, 372, 378, 392–393

- if 语句, 87–91
  - 赋值语句, 89–90
  - 调用函数, 90
  - 命令窗口, 88
  - 逻辑真和假的表示, 90–91

- if-else 语句, 91–93, 117–124
  - 嵌套, 94

- if-elseif-else 语句, 93–98

- image, 48f

- image, 439, 440–442




## I
- 图像处理，437–446
  - 颜色映射
  - 定义，437
  - jet，438–439, 440f
  - 像素，437–438
  - 真彩色，437
  - 矩阵，443–446
- 图像处理工具箱，441
- 递增变量，8
- 索引，419–422
  - 单元格，248, 249, 250
  - 内容，247, 248–249
  - 线性，28, 36–37, 165
  - 行和列，247
  - 标量扩展，27, 28
  - 结构体向量，421–422
- 索引向量，24, 402, 419–422
  - 算法，420
  - 结构体向量，421–422
- 不等式，84, 107f
- inf，15, 39, 282–283, 287
- 无穷大，139
- 下确界递归，314
- info，4
- 初始化变量，8
- 内部函数，312–313
- 内循环，128
- 内层括号，12
- 内积，向量，380
- input，49–52, 216
- 输入参数，69
- 输入/输出语句，49–57
- int，498
- 整数
  - 类型，15–16, 17
  - 赋值，15–16, 443–444
  - 无符号，480, 481
- 插值，475, 480, 481
- 插值器，47
- intersect，408–409, 410, 411
- int8, int16, int32, int64，15–16
- intmax，16
- intmin，16
- inv，264
- invstr，234–235, 416
- inv，378, 382–383, 385, 393
- is，102–104
- iscellstr，251
- ischar，234
- isequal，103–104
- isequal，165, 168, 369
- isfield，256
- iskeyword，104
- isletter，102–103, 168, 234
- ismember，408–409, 411
- isreal，483
- issorted，408–409, 411–412
- isspace，234
- isstrprop，256
- isstruct，256
- 迭代器变量，116, 126

## J
- J，15
- jet，438–439, 440f

## K
- 关键字，9, 104

## L
- 前导空格，216, 219, 224, 231–233, 235
- 最小二乘回归，478–481
- legend，61, 63, 327, 487
- length，83, 30, 31, 50–51, 68–69
- 小于，84, 107f
- limit，498–499
- 线，344
- 线性代数方程，367, 381
  - 线性方程组的矩阵解
    - 增广矩阵化简，392–393
    - 2 x 2方程组，383–386
    - 高斯消元法，386, 387–389
    - 高斯-约当消元法，386, 389–391
    - 概述，381–393
    - 行最简形，392
    - 符号数学与求解联立线性方程，492
- 线性索引，28, 36–37, 165
- 线对象，344–345, 345f
- 线型，60, 61
- linspace，25
- load，64, 65–66, 277, 278, 280, 281–282, 286, 289, 290–291, 294
- 局部变量，74–75, 197
- logical，16, 84–85, 90–91, 102, 162, 165–166, 411–412, 483
- 逻辑错误，202, 203
- 逻辑表达式，83, 85, 98, 168
- 逻辑假，90–91, 102–103, 160–161, 226–227, 234, 251, 256, 280, 483
- 逻辑运算符，83, 85
- 逻辑真，85, 90–91, 102–103, 160–161, 226–227, 234, 251, 256, 280
- 逻辑值，160–166, 168, 340, 405, 411
- lookfor，4, 49
- 循环语句，115, 116
  - 动作，115
  - 条件循环，115, 116, 139, 145
  - 计数循环，115, 116
  - for循环，116–117
    - 与if语句结合，125–126, 137–139
    - 输入，126–128
    - 循环变量，116
    - 嵌套循环，128–139
      - 定义，128
      - 内循环，128
      - 外循环，131
      - 动作中不使用迭代器变量，116, 126
      - 预分配向量，123–124
      - 求和与乘积，117–124
        - 阶乘，118
        - 累积乘积，118
        - 累积和，117
      - 向量化，119–123
    - 嵌套循环与矩阵，133–137
    - 向量化，参见 向量化
  - while循环，139, 140, 141
    - 计数，143–144
    - 控制用户输入，145–146
    - 文件读取，141–142
    - 输入，142–143
    - 多重条件，141
- lower，225–226
- 低级文件I/O函数，66, 277, 278–291
  - 追加到文件，291
  - 文件打开与关闭，278–279
  - 从文件读取
    - 数据与回显打印，285
    - 通用代码，280–281
    - 低级函数，279–280
  - 写入文件，289–291
- 下三角矩阵，372

## M
- 机器语言，47
- magic，393
- 主对角线，方阵，369–370
- 主程序，186, 189–190, 192, 205
- MATLAB图，60–61
- MAT文件
  - 追加到文件，294
  - 读取，294
  - 声音文件，435, 436, 437
  - 变量，293–294
  - 写入文件，293–294
- 矩阵
  - 数组，364–365, 374–375
  - 赋值，377, 378–379
  - 配置，31
  - 维度，29–34
  - 元素修改，27–29
  - 线性代数方程
    - 冒号运算符，38
    - 左除运算符，382
    - 初等行变换，386
    - 高斯消元法，386, 387–389
    - 高斯-约当消元法，386, 389–392
    - 矩阵逆，增广矩阵化简，392–393
    - 行最简形，392
    - 解集，381–382
    - 求解2 x 2方程组，383–385
  - 矩阵乘法，375–377
  - 矩阵运算，377–379
  - 矩阵转置，375–377
  - 乘法，375–377
  - 嵌套循环与矩阵，133–137
  - 运算，377–379
  - 打印，55–57
  - 属性，368–369
  - 线性方程组的解，386–392
  - 方阵，369–374
    - 带状矩阵，372
    - 对角矩阵，370
    - 单位矩阵，372
    - 下三角矩阵，372
    - 主对角线，369–370
    - 对称矩阵，373–374
  - 迹，371–372
  - 三对角矩阵，372
  - 上三角矩阵，373
  - 三维，37–38
  - 转置运算，25–29
  - 向量，368
  - 向量运算，379–381
- 矩阵加法，374
- 矩阵增广，378
- 矩阵转置，377
- max，125, 168, 334–335, 402–403, 404–405
- 均值，404–405
  - 几何平均数，406
  - 调和平均数，405
  - mean，404–405
- 中位数，408
- menu，100–102, 192
- 菜单，100–102, 191–197
- mesh，337–339, 338f
- meshgrid，169–171
- min，125, 193–196, 301–302, 303
- min，125, 334–335, 335–402, 403, 404–405
- 助记数据类型，9
- 模式，文件名，407
- 模式，文件，4–65
- 模块化程序，186–188
  - M文件，187
    - 程序执行，187–188
    - 程序运行，188
- movegui，444
- movie，334–335
- 乘法，111
  - 数组，58, 374–375
  - 矩阵，374–377, 380–381, 388

## N
- namelengthmax，9
- NaN，15
- nargin，306, 307, 308
- nargout，306, 310–311
- 嵌套函数，301, 312–313, 484–490
- 嵌套循环，93–98
  - 与if语句结合，137–139
  - for循环，128–139
  - 矩阵，133–137
- 嵌套括号，368
- 嵌套结构体，204–266
- 换行符，53
- not，85
- numden，491–492
- numel，30–31
- num2str，234–235

## O
- 目标代码，47
- 对象句柄，306, 341, 343
- 面向对象子类，341
- ones，26–27, 162
- 打开文件，278–279
- 操作数，11
- 运算符，85
  - 布尔，85
  - 逻辑，83, 85, 86
  - 优先级规则，12, 86, 166
  - 关系，83, 84, 160–161
  - 类型，11
- or，85
- otherwise，98
- 输出函数，312–313
- 外循环，128
- 输出积，向量，380–381
- 异常值，405
- 输出参数，69, 70, 71

## P
- pascal，395
- patch，349–350, 349f
- 排列字符串，278–279, 281, 289, 291
- 持久变量，199–201
- pi，15, 160, 346
- pic，333–334, 340, 354–356
- pics，353, 337
- 像素，437–438
- 图句柄，53, 54, 205
- 图
  - 动画，334–335
  - 应用，351–355
  - 文件数据绘图，353–355
  - 从函数绘图，351–352
  - 颜色，60
  - 命令，486–488
  - 自定义，339–340, 340f
  - 文件数据绘图，353–355
  - 函数
    - axis，59, 59f
    - 颜色、线型和标记类型，60–61
    - 数据点，向量，59, 60f
  - 句柄图形，参见 句柄图形和图属性
  - 图标注，327
  - 线型，60, 61
  - mesh，327, 327f
  - 矩阵，328, 329f
  - 图矩阵，328
  - 从函数绘图，351–352
  - 属性，341–351
  - 脚本自定义，58–63
  - 简单函数，61–63
  - 符号，60–61
  - 三维图，335–339
    - colorbar函数，339
    - 3D条形图，335–336, 336f
    - 3D饼图，337, 337f
    - 3D空间，335
    - 螺旋矩阵，336–337, 337f
    - 球面surf图，337–339, 338f
  - 类型，329–334
    - bar, barh, area, 和 stem 函数，329–330, 330f, 331
    - 条形图，331, 332f
    - barh，331–333
    - hist函数，331–333f
    - 直方图，329, 331–333, 333f
    - 饼图，329, 333–334, 334f
    - 堆叠条形图，331, 332f
    - stem图，329
- plot，58, 60, 233, 327–334, 344–345, 436–437
- plot3，335–337
- polar，337
- 极坐标，复数，486
- polyder，497–498
- polyfit，476, 478–480
- 多项式，474–475
  - 计算表示，485–486
  - poly2sym，474
  - polyval，474–475, 477–478, 486, 497–498
- 预分配，向量，123–124
- 优先级规则，12, 86
- pretty，492
- 主函数，189, 190–191
- print，168, 403–405, 406
- 程序组织，186–191
- 提示符，4, 46, 50
- 伪随机数，17–18

## Q
- quad，497
- quit，4

## R
- rand，18, 19, 26–27, 38
- randi，19
- randint，19
- randn，19
- 随机数，17–19
- real，482
- 实部，复数，481
- realmax，341, 348
- 矩形对象，348, 348f, 349f
- 递归函数，313–318
- 行最简形，392
- 回归，478–480
- 关系表达式，83–87
- 关系运算符，83, 84, 160–161
- rem，14
- 删除，33–34, 258
- repmat，474
- reshape，31–32
- 返回值，13
- RGB颜色，437
- rmfield，254–255
- roots，474, 485–486
- rot90，31, 32–33
- 舍入，14, 26
- 行，22, 25, 368
- rref，392, 393
- 运行，47
- 累积乘积，118
- 累积和，117
- 运行时错误，202

## S
- 采样，475
- 饱和运算，17
- save，63–67, 277, 278, 293, 294
- 标量，21, 368
- 标量乘法，374
- 标量运算，157
- 科学计数法，65
- 作用域，197–201, 313–314
- 脚本
  - 文档，49
  - 文件创建，47–49
  - 输入和输出，57
  - 图自定义，58–63
- 脚本文件，4, 47, 177
- 搜索，422–423
  - 二分查找，424–427
  - 线性查找，422–424
  - 顺序查找，423–424
- SelectionChangeFcn，461
- SelectionChangedFcn，463
- 选择排序，413–414
- 选择语句，83, 105–114
  - if-else语句，91–93
  - if语句，87–91
  - 逻辑真假表示，90–91
  - "is"函数，102–104
  - 逻辑运算符，85
  - 逻辑真和假，84–85
  - menu函数，100–102
  - 嵌套if-else语句，93–94
  - case语句 if-elseif，94
  - elseif子句，参见 elseif子句
  - 逻辑表达式，93–94
  - 运算符优先级规则，86–87
  - 关系表达式，83–87
  - 关系运算符，84, 84f
  - switch语句，98–100
  - 真值表，85, 86f
- 顺序查找，423–424
- set，343
- setdiff，408–410
- 集合运算，向量，408–412
- setxor，408–410
- 副作用，83
- sign，14–15
- signify，490
- sin，63, 64, 233, 304f, 306f, 342f, 344f
- sind，236
- single，15
- single和double类型，15
- size，29, 96
- 滑块，454
- solve，362, 367, 368
- solver，414–415, 417–418
- 排序，412–419
  - 算法，412–413
  - 索引，419–422
  - 结构体向量，421–422
  - 选择排序，413–414
  - sort，414–415




字符串, 417–419
结构体向量, 415–417
sortrows, 418–419
sound, 435, 436, 437

### 声音
- 音频文件格式, 437
- .wav 文件, 437
- chirp 和 train 信号, 436–437, 436f
- MAT 文件, 435, 436
- 采样频率, 435
- 声音信号, 435
- .wav 文件, 437

- 源代码, 455–457
- 源文件, 47
- 球体, 337–339, 338f
- 螺旋线, 336–337, 337f
- 电子表格文件, 291–293
- sprintf, 220, 221–222, 222f, 224, 238, 239, 257, 327, 327f
- sqrt, 318–329
- 方阵, 370

### 统计函数
- mean
  - 算术平均数, 403–404
  - 几何平均数, 406
  - 调和平均数, 405
  - 异常值, 405
- median, 408
- mode, 407
- 方差和标准差, 406–407
- std, 406–407

- stem, 329, 330f
- stem3, 335
- 步长值, 22–23
- strcat, 218–219
- strcmp, 226–227
- strcmpi, 227, 228
- strfind, 228–229, 238b
- str2func, 305, 351–352
- 字符串, 20–21, 215

### 字符串, 228–252
- 操作
  - 更改大小写, 225–226
  - 比较字符串, 226–227
  - 连接, 218–220
  - 自定义, 220–224
  - 求值字符串, 233
  - 查找、复制和分隔字符串, 228–252
  - 空白字符删除, 224–225
- 排序, 417–419
- 单元数组中的排序, 250–252
- 字符串和数字类型，转换, 234–237
- 方差, 215–218

- strcmpi, 227
- str2num, 235–238, 282
- strrep, 230, 232
- strtok, 230, 231, 232, 282
- strvcat, 230, 239
- str2mat, 252–253, 265

### 结构体
- 字段, 252
- 结构体向量的索引, 421–422
- 嵌套结构体, 264–266
- 点运算符, 266, 267
- 传递给函数, 255
- 删除字段, 256–257
- 结构体向量排序, 415–417
- 变量创建和修改, 252–254
- 结构体向量, 257
- 点运算符, 259–260
- 关系运算符, 266–268
- repmat 预分配, 258
- strvcat, 219, 220, 250–251

- 子函数, 189–191
- subplot, 328–329, 331, 332, 339–340, 478, 479f
- subs, 491
- 下标, 23, 24, 27, 28, 247–248
- 下标索引, 27, 28
- 子字符串, 216
- 减法, 11
- sum, 260–261, 264, 403–405
- surf, 337–339, 338f
- switch, 98–100
- sym, 480

### 符号数学
- 微积分, 495–499
- 显示表达式, 492
- 概述, 488–494
- 简化函数, 490–492
- 求解线性方程组, 492–494
- 符号变量和表达式, 489–490

- 对称矩阵, 373–374
- sym2poly, 474
- syms, 490
- 语法错误, 202

## T
- 临时变量, 89–90
- text, 345–346
- textcat, 289–290, 283–284, 286, 288, 354–356
- 三维矩阵, 37–38
- 三维图, 335–339
- tic/toc, 171
- 计时代码, 171–172
- title, 58, 327
- 标记化数据, 231
- 工具栏设计, 46
- trace, 371–372
- 迹，方阵, 371–372
- 跟踪, 203–204
- 尾随空格, 216
- 尾随零, 54
- train, 435, 436–437, 436f
- 转置，向量, 25
- 转置, 495–497
- trapz, 495
- trapz, 496, 497
- 三对角矩阵, 372
- tril, 373
- triu, 373
- true, 103, 83–85, 87, 90–91, 93–94, 102, 139, 140, 160–161, 162, 163–164, 340, 411, 483
- 真彩色, 437
- 真彩色矩阵, 443–446, 444f
- 真值表，逻辑运算符, 86f
- 二维图, 58–63
- type, 327–334, 339–340
- 15, 47, 62
- 类型转换, 16–17

## U
- uibuttongroup, 446, 461, 463
- uicontrol, 448
- uint8, uint16, uint32, uint64, 15–16
- uipanel, 446, 463
- 一元运算符, 11
- union, 408–409
- unique, 408–409, 410
- 无符号整数, 15–16, 443–444
- 无符号整数类型, 15–16
- 无序, 28, 56
- upper, 225–226
- 上三角矩阵, 373
- 用户, 6, 50

### 用户定义函数, 68–75, 177–185
- 函数体, 178
- end, 178
- 头部, 178
- help, 178
- M 文件, 177–178
- 向函数传递参数, 184–185
- 返回多个值, 178–182
- 不返回值, 182–183
- 返回一个值, 177–178
- 返回值与打印, 183–184

## V
- var, 406
- varargin, 306, 307, 308
- varargout, 306, 309–310

### 变量
- 创建, 6
- 递减, 8
- 递增, 8
- 初始化, 8
- 局部, 197
- MAT 文件
  - 追加到文件, 291
- 名称, 8
- 持久, 199–201
- 作用域, 197–201
- 持久变量, 199–201
- 结构体
  - 创建和修改, 252–254
  - 写入文件, 289–291

### 可变数量的参数, 306–311
- 输入参数, 306–309
- 输出参数, 309–311

- 方差, 406–407

### 向量
- 列向量创建, 25
- 元素修改, 23–25
- 空向量, 35–37
- 函数, 34–35
- 结构体向量的索引, 421–422
- for
  - 预分配向量, 123–124
  - 求和和乘积, 117–124
- 操作, 379–381
- 预分配, 123–124
- 打印, 55–57
- 行向量创建, 22–25
- 集合操作, 408–412
- 结构体向量排序, 415–417
- 作为字符串, 216–218
- 结构体, 257–264
  - 嵌套结构体, 264–266
- 类型, 21–38, 368–381

### 向量化
- diff, 169
- 特性, MATLAB, 168
- “is” 函数, 168
- 逻辑向量
  - any 和 all 函数, 163
- 运算符优先级规则, 166, 166f
- or 和 and 运算符, 165, 165f
- 性能概念, 160b, 162b
- 关系运算符, 160–161
- 脚本算法, 164–165
- 循环和选择语句, 168–169
- meshgrid, 170–171
- 计时, 171–172
- 向量
  - 向量-矩阵函数参数, 159–160
  - 循环, 155–156
  - 操作, 156–158

### 向量化
- 输入, 142–143
- 逻辑向量, 160–166
- 多个条件, 141

## W
### while 循环
- 计数, 143–144
- 错误检查用户输入, 145–148
- 文件读取, 141–142
- While
- whos, 9–10, 293–294, 216, 224–225
- who, 9–10, 482
- 工作区窗口, 6, 7, 9, 16–17, 253, 482, 483

## X
- xlabel, 58, 327
- xlsread, 291–292
- xlswrite, 291
- xor, 85

## Y
- ylabel, 58, 327

## Z
- zeros, 26–27, 162

