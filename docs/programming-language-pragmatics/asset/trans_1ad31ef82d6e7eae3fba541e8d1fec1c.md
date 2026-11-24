

### EXAMPLE 9.26 使用命名参数的自文档化

命名参数表示法的优势在于能够为每个参数提供文档说明。对于参数数量非常多的子程序，很难记住每个参数分别代表什么。命名表示法使调用中的参数含义变得明确，如下面的假设示例所示：

```
format_page(columns >> 2,
    window_height >> 400, window_width >> 200,
    header_font >> Helvetica, body_font >> Times,
    title_font >> Times Bold, header_point_size >> 10,
    body_point_size >> 11, title_point_size >> 13,
    justification >> true, hyphenation >> false,
    page_num >> 3, paragraph_indent >> 18,
    background_color >> white);
```

## 可变数量的参数

包括 Lisp、C 及其后代语言，以及大多数脚本语言在内的多种语言，允许用户定义接受可变数量参数的子程序。此类子程序的示例可以在第 8.7.3 节中找到：C 标准 I/O 库中的 printf 和 scanf 函数。在 C 中，printf 可以声明如下：

```
int printf(char *format, ... ) {
    ...
}
```

函数头中的省略号 (...) 是语言语法的一部分。它表示在 format 之后还有其他参数，但这些参数的类型和数量未指定。由于 C 和 C++ 是静态类型语言，额外的参数不是类型安全的。然而，在 Common Lisp 和脚本语言中，由于动态类型，它们是类型安全的。

在具有可变长度参数列表的函数体中，C 或 C++ 程序员必须使用一组标准例程来访问额外的参数。这些例程最初定义为宏，其实现因机器而异，取决于参数如何传递给函数；如今，必要的支持通常已内置于编译器中。对于 printf，可变参数的用法如下（内置于 C 中）。

### EXAMPLE 9.27 C 中的可变参数数量

```
#include <stdarg.h> /* macros and type definitions */
int printf(char *format, ...) {
    va_list args;
    va_start(args, format);
    ...
    char cp = va_arg(args, char);
    ...
    double dp = va_arg(args, double);
    ...
    va_end(args);
}
```

这里 args 被定义为 va_list 类型的对象，这是一种特殊的（依赖于实现的）类型，用于枚举被省略的参数。va_start 例程将最后一个声明的参数（在此例中为 format）作为其第二个参数。它初始化其第一个参数（在此例中为 args），以便可以用来枚举调用者的其余实际参数。至少必须声明一个形式参数；它们不能全部被省略。

每次调用 va_arg 都会返回下一个被省略参数的值。上面出现了两个示例。每个示例都指定了参数的预期类型，并将结果赋给适当类型的变量。如果预期类型与实际参数的类型不同，可能会导致混乱。在 printf 中，格式字符串中的 %X 占位符用于确定类型：printf 包含一个大型 switch 语句，针对每个可能的 X 都有一个分支。%c 对应的分支包含对 va_arg(args, char) 的调用；%f 对应的分支包含对 va_arg(args, double) 的调用。所有 C 浮点类型在传递给子程序之前都会扩展为双精度，因此在 printf 内部不需要担心 float 和 double 之间的区别。另一方面，scanf 必须区分指向 float 的指针和指向 double 的指针。对 va_end 的调用允许实现执行任何必要的清理操作（例如，释放用于 va_list 的任何堆空间，或修复可能混淆尾声代码的任何栈帧更改）。

与 C 和 C++ 类似，C# 和较新版本的 Java 支持可变数量的参数，但与它们的父语言不同，它们以类型安全的方式实现这一点，要求所有尾随参数共享一个公共类型。例如，在 Java 中，可以编写

### EXAMPLE 9.28 Java 中的可变参数数量

```
static void print_lines(String foo, String... lines) {
    System.out.println("First argument is \"" + foo + "\".");
    System.out.println("There are " +
    lines.length + " additional arguments:");
    for (String str : lines) {
    System.out.println(str);
    }
}
...
print_lines("Hello, world", "This is a message", "from your sponsor.");
```

```
First argument is "Hello, world".
There are 2 additional arguments:
This is a message
from your sponsor.
```

同样，方法头中的省略号是语言语法的一部分。方法 print_lines 有两个参数。第一个 foo 是 String 类型；第二个 lines 是 String... 类型。在 print_lines 内部，lines 的行为就像它具有 String[] 类型（String 数组）一样。但是，调用者不需要将第二个及后续参数打包到显式数组中；编译器会自动完成此操作，程序打印

```
First argument is "Hello, world".
There are 2 additional arguments:
This is a message
from your sponsor.
```

### EXAMPLE 9.29 C# 中的可变参数数量

```
static void print_lines(String foo, params String[] lines) {
    Console.WriteLine("First argument is \"" + foo + "\"\n");
    Console.WriteLine("There are " +
        lines.Length + " additional arguments:");
    foreach (String line in lines) {
        Console.WriteLine(line);
    }
}
```

调用语法相同。

## 9.3.4 函数返回

函数指示要返回的值的语法差异很大。在像 Lisp、ML 和 Algol 68 这样的语言中，它们不区分表达式和语句，函数的值只是其函数体的值，而函数体本身也是一个表达式。

在几种早期的命令式语言中，包括 Algol 60、Fortran 和 Pascal，函数通过执行一个赋值语句来指定其返回值，该赋值语句的左侧是函数名。这种方法与通常的静态作用域规则（第 3.3.1 节）存在不幸的交互作用：编译器必须禁止任何会隐藏函数名的直接嵌套声明，因为否则函数将无法返回。在较新的命令式语言中，通过引入显式 return 语句来避免这种特殊情况：

### EXAMPLE 9.30 return 语句

```
return expression
```

除了指定一个值之外，return 还会导致子程序立即终止。一个已经知道要返回什么但暂时不想返回的函数，可以始终将返回值赋给一个临时变量，然后稍后再返回它：

```
rtn := expression
...
return rtn
```

Fortran 将子程序的终止与返回值的指定分开：它通过给函数名赋值来指定返回值，并有一个不带参数的 return 语句。

### EXAMPLE 9.31 返回值的增量计算

带参数的 return 语句和对函数名的赋值都迫使程序员在增量计算中使用临时变量。下面是一个 Ada 示例：

```
type int_array is array (integer range <>) of integer;
-- array of integers with unspecified integer bounds
function A_max(A : int_array) return integer is
rtn : integer;
begin
rtn := integer'first;
for i in A'first .. A'last loop
if A(i) > rtn then rtn := A(i); end if;
end loop;
return rtn;
end A_max;
```

这里 rtn 必须声明为变量，以便函数既可以读取它也可以写入它。由于 rtn 是局部变量，大多数编译器会将其分配在 A_max 的栈帧中。然后 return 语句必须将该变量的值复制到调用者分配的返回位置中。

有些语言通过允许函数结果本身拥有一个名称来消除对局部变量的需求。在 Go 中，可以编写

### EXAMPLE 9.32 Go 中显式命名的返回值

```
func A_max(A []int) (rtn int) {
rtn = A[0]
for i := 1; i < len(A); i++ {
if A[i] > rtn { rtn = A[i] }
}
return
}
```

这里 rtn 在其整个生命周期内都可以驻留在调用者分配的返回位置中。Eiffel 中也可以找到类似的设施，在 Eiffel 中，每个函数都包含一个名为 Result 的隐式声明对象。这个对象既可以读取也可以写入，并在函数返回时返回给调用者。

许多早期语言对可以从函数返回的对象类型施加了限制。在 Algol 60 和 Fortran 77 中，函数必须返回标量值。在 Pascal 和早期版本的 Modula-2 中，它可以返回标量或指针。大多数命令式语言更加灵活：Algol 68、Ada、C、Fortran 90 以及许多（非标准）Pascal 实现允许函数返回复合类型的值。ML、其后代语言以及几种脚本语言允许函数返回一个值的元组。例如，在 Python 中，我们可以编写

### EXAMPLE 9.33 多值返回

```
def foo():
return 2, 3
...
i, j = foo()
```

在函数式语言中，将子程序作为闭包返回是很常见的。许多命令式语言也允许这样做。C 没有闭包，但允许函数返回指向子程序的指针。

