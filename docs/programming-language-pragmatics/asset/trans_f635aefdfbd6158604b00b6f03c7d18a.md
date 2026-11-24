

- 7.30 多个近期项目试图通过向脚本语言添加可选类型声明来模糊静态类型和动态类型之间的界限。这些声明支持一种*渐进式类型*策略，程序员最初以传统脚本风格编写代码，然后逐步添加声明以提高可靠性或降低运行时开销。了解由 Google、Facebook 和 Microsoft 分别推广的 Dart、Hack 和 TypeScript 语言。你有什么印象？你认为在实践中，将声明添加到最初未包含声明的程序中有多容易？

- 7.31 研究 Standard ML、OCaml、Haskell 和 F# 的类型系统。主要区别是什么？语言设计者所做的不同选择有什么影响？

- 7.32 使用 C++ 或 Ada 编写一个程序，从同一模板/泛型中创建至少两个具体类型或子程序。将代码编译为汇编语言并查看结果。描述从源代码到目标代码的映射。

- 7.33 虽然 Haskell 不包含泛型（其参数多态是隐式的），但其类型类可以被视为类型约束的泛化。了解更多关于类型类的信息。讨论它们与多态函数的相关性，以及更一般的用途。你可能希望先阅读第 11.5.2 节中关于*单子*的讨论。

- 7.34 调查 Black 等人在 Emerald 编程语言 [BHL07] 中采用的*类型符合*概念。讨论符合性如何与 ML 的类型推断以及面向对象语言的基于类的类型系统相关联。

- 7.35 C++11 引入了所谓的*可变参数模板*，它们接受可变数量的泛型参数。了解这些模板的工作原理。展示如何使用它们来替代通常的格式化输出语法 `cout << expr1 << ... << exprn`，改用 `printf(expr1, ..., exprn)`，同时保留完全的静态类型检查。

- 7.36–7.38 深入探讨。

## 7.8 参考书目

本章提到的各种编程语言的一般信息参考文献可参见附录 A，以及第 1 章和第 6 章的参考书目。Welsh、Sneeringer 和 Hoare [WSH77] 对原始 Pascal 定义进行了批评，特别强调了其类型系统。Tenenbaum 对 Pascal 和 Algol 68 的比较也主要集中在类型上 [Tan78]。Cleaveland [Cle86] 对本章中许多问题进行了专著研究。Pierce [Pie02] 对该主题提供了正式且详细的现代覆盖。ACM 编程语言特别兴趣小组于 2003 年启动了关于语言设计与实现中的类型的双年研讨会。

我们所称的类型的表示模型起源于 Hoare [DDH72]。编程语言整体语义的表示式表述在第 4 章的参考书目中讨论。一套相关但不同的工作使用代数技术来形式化数据抽象；关键参考文献包括 Guttag [Gutt77] 和 Goguen 等人 [GTW78]，Milner 的原始论文 [Mil78] 是 ML 中类型推断的开创性参考文献。Maisano [Mai90] 证明，统一 ML 类型的代价是 O(2^n)，其中 n 是程序的长度。幸运的是，代价与程序类型表达式的大小呈线性关系，因此最坏情况仅出现在那些语义过于复杂、人类无论如何都无法理解的程序中。

Hoare [Hoa75] 在变量的引用模型下讨论了递归类型的定义。Cardelli 和 Wegner 调查了与多态、重载和抽象相关的问题 [CW85]。万维网字符模型标准对多语言字符集的微妙和复杂性提供了非常易读的介绍 [Wor05]。

Garcia 等人详细比较了 ML、C++、Haskell、Eiffel、Java 和 C# 中的泛型设施 [GLT+03]。C# 泛型设施由 Kennedy 和 Syme 描述 [KS01]。Java 泛型基于 Bracha 等人的工作 [BOSW98]。Erwin Unruh 因发现 C++ 模板可以欺骗编译器执行非平凡计算而受到赞誉。他的特定示例 (www.erwin-unruh.de/primorig.html) 未能编译，但导致编译器生成一系列 n 条错误消息，其中嵌入了前 n 个素数。Abrahams 和 Gurtovoy 对模板元编程进行了专著论述 [AG05]，该领域源于这一发现。

本页故意留空

## 复合类型

第 7 章介绍了类型的概念，作为组织计算机程序所操作的众多值和对象的一种方式。它还介绍了内置类型和*复合*类型的术语。如我们在第 7.1.4 节中所述，复合类型是通过使用*类型构造器*将一个或多个更简单的类型连接在一起形成的。从表示角度来看，构造器可以建模为集合上的操作，每个集合代表一种更简单的类型。

在本章中，我们将调查最重要的类型构造器：记录、数组、字符串、集合、指针、列表和文件。在记录部分，我们还将考虑变体（联合）和元组。在指针部分，我们将更详细地查看在第 6.1.2 节中介绍的变量的值模型和引用模型，以及在第 3.2 节中介绍的堆管理问题。文件部分（主要在配套网站上）将包括对输入和输出机制的讨论。

### 8.1 记录（结构体）

记录类型允许将异构类型的相关数据一起存储和操作。记录最初由 Cobol 引入，也出现在 Algol 68 中，后者将其称为*结构体*，并引入了关键字 `struct`。许多现代语言，包括 C 及其后代，都采用 Algol 术语。Fortran 90 简单地将其记录称为"类型"：它们是程序员定义类型的唯一形式，除了拥有自己特殊语法的数组之外。C++ 中的结构体被定义为*类*的一种特殊形式（默认情况下成员全局可见）。Java 没有*结构体*的特殊概念；其程序员在所有情况下都使用类。C# 和 Swift 对 `class` 类型的变量使用引用模型，对 `struct` 类型的变量使用值模型。在这些语言中，`structs` 不支持继承。为简单起见，我们在大部分讨论中将使用术语"记录"来指代所有这些语言中的相关构造。

### 8.1.1 语法和操作

在 C 中，一个简单的记录可以定义如下：

```
struct element {
    char name[2];
    int atomic_number;
    double atomic_weight;
    _Bool metallic;
};
```

记录的每个组件称为字段。要引用记录的给定字段，大多数语言使用“点”表示法：

```
element copper;
const double AN = 6.022e23;    /* # Avogadro's number */
...
copper.name[0] = 'C'; copper.name[1] = 'u';
double atoms = mass / copper.atomic_weight * AN;
```

在 Fortran 90 中，人们会说 copper%name 和 copper%atomic_weight。Cobol 颠倒了字段名和记录名的顺序：name of copper 和 atomic_weight of copper。在 Common Lisp 中，人们会说 (element-name copper) 和 (element-atomic-weight copper)。

大多数语言允许记录定义嵌套。再次在 C 中：

```
struct ore {
    char name[30];
    struct {
        char name[2];
        int atomic_number;
        double atomic_weight;
        _Bool metallic;
    } element_yielded;
};
```

或者，可以说：

```
struct ore {
    char name[30];
    struct element element_yielded;
};
```

在 Fortran 90 和 Common Lisp 中，只允许第二种替代方案：记录字段可以具有记录类型，但声明不能在词法上嵌套。嵌套记录的命名很简单：C 中的 malachite.element_yielded.atomic_number；Cobol 中的 atomic_number of element_yielded of malachite；Common Lisp 中的 (element-atomic_number (ore-element_yielded malachite))。

如示例 8.7 所示，ML 及其亲缘语言与大多数语言不同，它们规定记录字段的顺序无关紧要。OCaml 记录值 (name = "Cu"; atomic_number = 29; atomic_weight = 63.546; metallic = true) 与值 (atomic_number = 29; name = "Cu"; atomic_weight = 63.546; metallic = true) 相同——它们在相等性测试中都将返回 true。

我们在第 7.2.4 节中简要提到过，并将在第 11.4.3 节中再次讨论 OCaml 的元组，它们类似于字段有序但未命名的记录。在 SML 中，另一种主要的 ML 方言，这种相似性实际上是等价：元组被定义为字段名为小整数的记录的语法糖。值 ("Cu", 29)、(1 = "Cu", 2 = 29) 和 (2 = 29, 1 = "Cu") 在 SML 中都将在相等性测试中返回 true。

### 8.1.2 内存布局及其影响

记录的字段通常存储在内存中相邻的位置。在其符号表中，编译器跟踪每个记录类型中每个字段的偏移量。当需要访问字段时，编译器通常会生成带有位移寻址的加载或存储指令。对于局部对象，基寄存器通常是帧指针；位移则是记录相对于寄存器的偏移量与字段在记录中的偏移量之和。

我们的 element 类型在 32 位机器上的可能偏移量见图 8.1。由于 name 字段仅两个字符长，它在内存中占用两个字节。由于 atomic_number 是整数，并且（在大多数机器上）必须字对齐，因此 name 结束和 atomic_number 开始之间有一个两字节的"空洞"。同样，由于布尔变量（在大多数语言实现中）占用一个字节，因此 metallic 字段结束和下一个对齐位置之间有三个字节的空空间。在元素数组中，大多数编译器会为数组的每个成员分配 20 个字节。

### 设计与实现

### 8.1 C 和 C++ 中的结构标签和 typedef

C 类型系统的一个特殊之处在于，结构标签不完全是类型名。在示例 8.1 中，类型名是两个单词的短语 struct element。我们使用这个名称来声明示例 8.3 中第二个结构的 element_yielded 字段。要获得一个单词的名称，可以说 typedef struct element element_t，甚至 typedef struct element element；结构标签和 typedef 名称有独立的名称空间，因此相同的名称可以在每个中使用。C++ 通过允许在没有 struct 前缀的情况下将结构标签用作类型来消除这一特性；实际上，它隐式执行了 typedef。

