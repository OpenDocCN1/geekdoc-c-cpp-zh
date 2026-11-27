

sizeof(char_t) 是实现定义的。77 — 注脚结束] [ 注：参见 1.7 了解 byte 的定义和 3.9 了解对象表示的定义。— 注脚结束]

2 当应用于引用或引用类型时，结果是被引用类型的大小。当应用于类时，结果是该类对象的字节数，包括为在数组中放置该类型对象所需的任何填充。最派生类的大小应大于零（1.8）。对基类子对象应用 sizeof 的结果是基类类型的大小。78 当应用于数组时，结果是数组中的总字节数。这意味着 n 个元素的数组的大小是元素大小的 n 倍。

3 sizeof 运算符可以应用于函数指针，但不得直接应用于函数。

4 左值到右值（4.1）、数组到指针（4.2）和函数到指针（4.3）的标准转换不应用于 sizeof 的操作数。如果操作数是 prvalue，则应用临时物化转换（4.4）。

5 sizeof... 表达式中的标识符应命名一个参数包。sizeof... 运算符返回为参数包标识符提供的参数数量。sizeof... 表达式是一个包展开（14.5.3）。[ 示例：

```
template<class... Types>
struct count {
static const std::size_t value = sizeof...(Types);
};
```
— 示例结束]

6 sizeof 和 sizeof... 的结果是类型为 std::size_t 的常量。[ 注：std::size_t 在标准头文件 <cstddef>（18.2.1, 18.2.4）中定义。— 注脚结束]

## 5.3.4 new [expr.new]

1 new 表达式尝试创建其应用的 type-id（8.1）或 new-type-id 的类型的对象。该对象的类型是分配类型。该类型应为完整对象类型，但不能是抽象类类型或其数组（1.8, 3.9, 10.4）。[ 注：因为引用不是对象，所以引用不能由 new 表达式创建。— 注脚结束 ] [ 注：type-id 可以是 cv 限定类型，在这种情况下，由 new 表达式创建的对象具有 cv 限定类型。— 注脚结束 ]

```
new-expression:
::opt new new-placementopt new-type-id new-initializeropt
::opt new new-placementopt ( type-id ) new-initializeropt
new-placement:
( expression-list )
new-type-id:
type-specifier-seq new-declaratoropt
new-declarator:
ptr-operator new-declaratoropt
noptr-new-declarator
noptr-new-declarator:
[ expression ] attribute-specifier-seqopt
noptr-new-declarator [ constant-expression ] attribute-specifier-seqopt
```

77) sizeof(bool) 不必等于 1。

78) 由于虚基类和对基类子对象较不严格的填充要求，基类子对象的实际大小可能小于对子对象应用 sizeof 的结果。

new-initializer:
 ( expression-list_opt )
 braced-init-list

由 new-initializer 创建的实体具有动态存储期（3.7.4）。[ 注：此类实体的生存期不一定局限于其创建所在的作用域。— 注脚结束 ] 如果该实体是非数组对象，则 new 表达式返回指向所创建对象的指针。如果它是数组，则 new 表达式返回指向数组首元素的指针。

2 如果占位符类型（7.1.7.4）出现在 new-expression 的 new-type-id 或 type-id 的 type-specifier-seq 中，则 new 表达式应包含形式为 ( assignment-expression ) 的 new-initializer。

分配类型从 new-initializer 推导如下：设 e 为 new-initializer 中的 assignment-expression，T 为 new-expression 的 new-type-id 或 type-id，则分配类型是虚构声明（7.1.7.4）中变量 x 推导出的类型：
T x(e);
[ 示例：
```
new auto(1); // allocated type is int
auto x = new auto('a'); // allocated type is char, x is of type char*
```
— 示例结束 ]

3 new-expression 中的 new-type-id 是尽可能长的 new-declarator 序列。[ 注：这防止了声明符运算符 &、&&、* 和 [] 与其表达式对应项之间的歧义。— 注脚结束 ] [ 示例：
```
new int * i; // syntax error: parsed as (new int*) i, not as (new int*)*i
```
* 是指针声明符，而不是乘法运算符。— 示例结束 ]

4 [ 注：new-expression 的 new-type-id 中的括号可能会产生意外效果。[ 示例：
```
new int(*(10))(); // error
```
因绑定为
```
(new int) (*(10))(); // error
```
而 ill-formed。相反，可以使用带显式括号的 new 运算符版本来创建复合类型（3.9.2）的对象：
```
new int (*(10))();
```
它分配一个由 10 个指向函数（不接受参数并返回 int）的指针组成的数组。— 示例结束 ] — 注脚结束 ]

5 当分配对象是数组时（即使用了 noptr-new-declarator 语法，或 new-type-id 或 type-id 表示数组类型），new 表达式返回数组首元素（如果有）的指针。[ 注：new int 和 new int[10] 的类型均为 int*，而 new int[1][10] 的类型为 int (*)[10] — 注脚结束 ] noptr-new-declarator 中的 attribute-specifier-seq 归属于关联的数组类型。

6 noptr-new-declarator 中的每个 constant-expression 应为类型为 std::size_t 的转换后常量表达式（5.20），且其值应为严格正值。noptr-new-declarator 中的表达式会隐式转换为 std::size_t。[ 示例：给定定义 int n = 42，new float[n][5] 是 well-formed 的（因为 n 是 noptr-new-declarator 的表达式），但 new float[5][n] 是 ill-formed 的（因为 n 不是 constant-new-expression）。— 示例结束 ]

7 如果满足以下条件，noptr-new-declarator 中的表达式是错误的：
- (7.1) — 表达式为非类类型，且其在转换为 std::size_t 之前的值小于零；
- (7.2) — 表达式为类类型，且其在应用第二个标准转换（13.3.3.1.2）79) 之前的值小于零；
- (7.3) — 其值会导致分配对象的大小超过实现定义的限制（附录 B）；或
- (7.4) — new-initializer 是 braced-init-list，且提供初始化器的数组元素数量（包括字符串字面量（2.13.5）中的终止 '\0'）超过要初始化的元素数量。

如果在转换为 std::size_t 后初始化仍然错误：

- (7.5) — 如果表达式是核心常量表达式，则程序 ill-formed；
- (7.6) — 否则，不会调用分配函数；而是

  - (7.6.1) — 如果本应被调用的分配函数具有非抛出异常规范（15.4），则 new 表达式的值为所需结果类型的空指针值；
  - (7.6.2) — 否则，new 表达式通过抛出与类型 std::bad_array_new_length（18.6.3.2）的处理程序（15.3）匹配的类型的异常来终止。

当表达式的值为零时，会调用分配函数来分配一个不含元素的数组。

8 new 表达式可以通过调用分配函数（3.7.4.1）为对象获取存储。如果 new 表达式通过抛出异常来终止，它可以通过调用释放函数（3.7.4.2）来释放存储。如果分配类型是非数组类型，则分配函数的名称为 operator new，释放函数的名称为 operator delete。如果分配类型是数组类型，则分配函数的名称为 operator new[]，释放函数的名称为 operator delete[]。[ 注：实现应为全局分配函数（3.7.4, 18.6.2.1, 18.6.2.2）提供默认定义。C++ 程序可以提供这些函数（17.5.4.6）和/或类特定版本（12.5）的替代定义。new 表达式可能调用的分配和释放函数集合可能包括不执行分配或释放的函数；例如，参见 18.6.2.3。— 注脚结束 ]

9 如果 new 表达式以一元 :: 运算符开头，则在全局作用域中查找分配函数的名称。否则，如果分配类型是类类型 T 或其数组，则在 T 的作用域中查找分配函数的名称。如果此查找未找到名称，或分配类型不是类类型，则在全局作用域中查找分配函数的名称。

10 实现可以省略对可替换全局分配函数（18.6.2.1, 18.6.2.2）的调用。在这种情况下，存储由实现提供，或通过扩展另一个 new 表达式的分配来提供。如果不扩展分配，则以下条件成立时，实现可以扩展 new 表达式 e1 的分配以提供 new 表达式 e2 的存储：

- (10.1) — e1 的求值在 e2 的求值之前排序，且
- (10.2) — 每当 e1 获得存储时，就会求值 e2，且
- (10.3) — e1 和 e2 都调用同一个可替换的全局分配函数，且
- (10.4) — 如果 e1 和 e2 调用的分配函数会抛出异常，则在求值 e1 或 e2 时抛出的任何异常都会首先在同一个处理程序中捕获，且
- (10.5) — e1 和 e2 生成的指针值是求值的 delete 表达式的操作数，且
- (10.6) — e2 的求值在以 e1 生成的指针值为操作数的 delete 表达式求值之前排序。

79) 如果转换函数返回有符号整数类型，则第二个标准转换将转换为无符号类型 std::size_t，从而挫败之后检测负值的任何尝试。

