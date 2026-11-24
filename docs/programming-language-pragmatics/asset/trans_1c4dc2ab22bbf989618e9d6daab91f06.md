

如果算术运算的结果被赋值给子范围类型的变量，则可能需要进行动态语义检查。为避免一些不必要的检查带来的开销，编译器可能会在编译时跟踪每个表达式的最大和最小可能值，本质上是在计算匿名类型。可以使用更复杂的技术来消除循环中的许多检查；我们将在 C.17.5.2 节中讨论这些技术。

### EXAMPLE 7.34 Type inference for sets

处理集合时也会出现带有类型影响的操作。例如，Pascal 和 Modula 支持对离散值集合进行并集（+）、交集（*）和差集（-）运算。如果集合操作数的元素具有相同的基类型 T，则认为它们具有兼容类型。集合操作的结果类型则为 set of T。与子范围类似，编译器可以通过跟踪集合表达式的最小和最大可能成员，在某些情况下避免运行时边界检查的需要。

### Declarations

Ada 是最早将 for 循环的索引变为仅在循环内可访问的新局部变量的语言之一。语言不要求程序员指定此变量的类型，而是隐式地将其赋予作为循环边界提供的表达式的基类型。

这一思想的扩展出现在几种较新的语言中，包括 Scala、C# 3.0、C++11、Go 和 Swift，它们都允许程序员在变量声明中省略类型信息，前提是声明的意图可以从上下文中推断出来。

### EXAMPLE 7.35 var declarations in C#

```
var i = 123; // equiv. to int i = 123;
var map = new Dictionary<string, int>(); // equiv. to
// Dictionary<string, int> map = new Dictionary<string, int>();
```

这里，赋值右侧（易于确定）的类型可用于推断变量的类型，从而免去了显式声明的需要。我们可以在 C++ 中使用 auto 关键字实现类似效果；在 Scala 中，声明已初始化的变量或常量时只需省略类型名即可。

### EXAMPLE 7.36 Avoiding messy declarations

随着声明变得复杂，推断的便利性会增加。例如，假设我们想对列表的元素执行数学家所说的归约——即使用某个二元函数将值“折叠在一起”。使用 C++ lambda 语法（3.6.4 节），我们可能会写

```
auto reduce = [] (list<int> L, int f(int, int), int s) {
    // the initial value of s should be the identity element for f
    for (auto e : L) {
        s = f(e, s);
    }
    return s;
};
...
int sum = reduce(my_list, [] (int a, int b) return a + b;, 0);
int product = reduce(my_list, [] (int a, int b) return a + b;, 1);
```

这里，auto 关键字允许我们省略原本会相当令人生畏的类型指示：

```
int (*reduce) (list<int>, int (*)(int, int), int) = ...
= [] (list<int> L, int f(int, int), int s) {
```

C++ 实际上更进一步，提供了 decltype 关键字，可用于匹配任何现有表达式的类型。decltype 关键字在模板中特别有用，因为有时无法提供合适的静态类型名。例如，考虑一个由操作数类型 A 和 B 参数化的泛型算术包：

```
template <typename A, typename B>
...
A a; B b;
decltype(a + b) sum;
```

这里，sum 的类型取决于 C++ 强制转换规则下 A 和 B 的类型。例如，如果 A 和 B 都是 int，则 sum 将是 int。如果 A 和 B 中一个是 double，另一个是 int，则 sum 将是 double。使用适当的（用户提供的）强制转换规则，sum 可能会被推断为具有复杂（实数 + 虚数）或任意精度（"bignum"）类型。

## 7.2.4 Type Checking in ML

最复杂的类型推断形式出现在 ML 函数式语言家族中，包括 Haskell、F# 以及 ML 本身的 OCaml 和 SML 方言。程序员可以选择在这些语言中声明对象的类型，在这种情况下，编译器的行为与更传统的静态类型语言的编译器非常相似。然而，正如我们在 7.1 节开头所指出的，程序员也可以选择不声明某些类型，在这种情况下，编译器将基于字面常量的已知类型、任何具有显式声明类型的对象以及程序的语法结构来推断这些类型。ML 风格的类型推断是该语言创建者 Robin Milner 的发明。⁴

推断机制的关键在于，每当类型系统规则规定两个表达式的类型必须相同时，就统一它们可用的（部分）类型信息。关于每个表达式已知的信息，随后也就关于另一个表达式已知。发现的任何不一致都被标识为静态语义错误。推断后类型仍未完全指定的任何表达式都会自动成为多态；这就是 7.1.2 节中提到的*隐式参数多态*。ML 家族语言还包含强大的运行时模式匹配设施以及几种非传统的结构化类型，包括有序元组、（无序）记录、列表、涵盖联合类型和递归类型的数据类型机制，以及带有继承（类型扩展）和显式参数多态（泛型）的丰富模块系统。我们将在 11.4 节中更详细地考虑 ML 类型。

以下是示例 6.87 中引入的尾递归 Fibonacci 函数的 OCaml 版本：

### EXAMPLE 7.38 Fibonacci function in OCaml

```
1. let fib n =
2.   let rec fib_helper n2 n1 i =
3.     if i = n then n2
4.     else fib_helper n2 (n1 + n2) (i + 1) in
5.   fib_helper 0 0 1;
```

内部 let 构造引入了嵌套作用域：函数 fib_helper 嵌套在 fib 内部。外部函数 fib 的主体是表达式 fib_helper 0 0 1。fib_helper 的主体是一个 if...then...else 表达式；它求值为 n2 或 fib_helper n2 (n1 + n2) (i + 1)，具体取决于传递给 fib_helper 的第三个参数是否为 n。关键字 rec 表示 fib_helper 是递归的，因此其名称应在其自身主体中可用——而不仅仅是在 let 的主体中。

基于此函数定义，OCaml 编译器的推理大致如下：fib_helper 的参数 i 必须是 int 类型，因为它在第 4 行与 1 相加。同样，fib 的参数 n 必须是 int 类型，因为它在第 3 行与 i 进行比较。在第 5 行对 fib_helper 的调用中，所有三个参数的类型都是 int，由于这是唯一的调用，n1 和 n2 的类型也是 int。此外，i 的类型与之前的推断一致，即 int，第 4 行递归调用的参数类型也同样一致。由于 fib_helper 在第 3 行返回 n2，第 5 行调用的结果将是 int。由于 fib 立即将此结果作为其自身结果返回，fib 的返回类型是 int。

### EXAMPLE 7.39 Checking with explicit types

当然，如果我们的任何函数或参数都已声明了显式类型，这些类型都会与所有其他证据进行一致性检查。例如，我们可能会以如下方式开始

```
let fib (n : int) : int = ...
```

以指示函数的参数和返回值都应为整数。从某种意义上说，OCaml 中的显式类型声明充当经过编译器检查的文档。

### EXAMPLE 7.40 Expression types

由于 OCaml 是函数式语言，每个构造都是表达式。编译器为每个对象和每个表达式推断类型。由于函数是头等值，它们也具有类型。上面 fib 的类型是 int -> int；即从整数到整数的函数。fib_helper 的类型是 int -> int -> int -> int；即接受三个整数参数并产生整数结果的函数。请注意，在多参数函数的声明和调用中通常省略括号。如果我们说过

```
let rec fib_helper (n1, n2, i) =
  if i = n then n2
  else fib_helper (n2, n1+n2, i+1) in ...
```

那么 fib_helper 将接受单个表达式——一个三元组——作为参数。³

ML 家族中的类型正确性相当于我们所说的类型一致性：如果类型检查算法能够为每个表达式推导出唯一类型，且没有矛盾和重载名称的歧义出现，则程序是类型正确的。如果程序员以不一致的方式使用对象，编译器会报错。在包含以下定义的程序中，

### EXAMPLE 7.41 Type inconsistency

```
let circum r = r *. 2.0 *. 3.14159;
```

编译器将推断 circum 的参数是 float 类型，因为它与浮点常量 2.0 和 3.14159 结合，使用 *，即浮点乘法运算符（这里点是运算符名称的一部分；有一个单独的整数乘法运算符 *）。如果我们尝试将 circum 应用于整数参数，编译器将生成类型冲突错误消息。

虽然该语言在生产环境中通常被编译，但标准 OCaml 发行版还包含一个交互式解释器。程序员可以“在线”与解释器交互，一次给它输入一行

