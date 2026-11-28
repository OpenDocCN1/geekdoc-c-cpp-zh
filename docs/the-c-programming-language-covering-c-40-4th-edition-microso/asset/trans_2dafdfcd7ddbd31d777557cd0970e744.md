

> **埃里克·利佩特** 我通常同意上述注释，但想补充一点：当代码编写者试图传达“此变量的存储类型不重要；重要的是变量的含义，而非其实现细节”时，使用 var 效果很好。例如，我常写这样的代码：“var attributes = ParseMethodAttributes();”——我在这里想表达的是，返回的是 AttributeSyntax[] 还是 List<AttributeSyntax> 并不重要。重要的是属性集合已被解析。

> **比尔·瓦格纳** 我坦诚承认自己大量使用 var 有过错。事实上，我的习惯是，除了简单类型之外，几乎所有东西都使用隐式类型变量。我发现，对变量具有语义理解远比语法理解重要得多。在 Chris 的示例中，GetPerson() 在逻辑上会返回 Person、IPerson 或从 Person 派生的某个类型，或实现 IPerson 的某个类型。在这些情况下，我都能接受这种模糊性。我理解“表示某个人类事物的变量”这一概念，而无需知道其确切类型。

在局部变量声明中声明的局部变量的作用域是声明所在的块。在文本位置早于局部变量的局部变量声明符的位置引用该局部变量是错误的。在局部变量的作用域内，声明同名的另一个局部变量或常量是编译时错误。

声明多个变量的局部变量声明等同于声明多个具有相同类型的单个变量。此外，局部变量声明中的变量初始化器精确对应紧跟在声明之后插入的赋值语句。

示例

```
void F() {
    int x = 1, y, z = x * 2;
}
```

精确对应

```
void F() {
    int x; x = 1;
    int y;
    int z; z = x * 2;
}
```

在隐式类型局部变量声明中，正在声明的局部变量的类型被视为用于初始化该变量的表达式的类型。例如：

```
var i = 5;
var s = "Hello";
var d = 1.0;
var numbers = new int[] { 1, 2, 3 };
var orders = new Dictionary<int,Order>();
```

上述隐式类型局部变量声明精确等同于以下显式类型声明：

```
int i = 5;
string s = "Hello";
double d = 1.0;
int[] numbers = new int[] { 1, 2, 3 };
Dictionary<int,Order> orders = new Dictionary<int,Order>();
```

> **彼得·塞斯托夫** 虽然可以声明局部（编译时）常量，但在 C# 中不能声明只读局部变量或只读方法参数，这与 Standard ML 的 val、Scala 的 val、F# 的 let 和 Java 的 final 不同。作为一名老派函数式程序员，我对此感到有些遗憾；我常常只想给一个值命名，而不想声明一个可变变量。using 语句（§8.13）确实允许我声明不可变局部变量，但这很笨拙且不符合惯例（因此会让大多数 C# 开发者感到困惑），并且仅适用于局部变量，不适用于方法参数。

## 8.5.2 局部常量声明

局部常量声明声明一个或多个局部常量。

```
local-constant-declaration:
    const type-declarators

constant-declarators:
    constant-declarator
    constant-declarators , constant-declarator

constant-declarator:
    identifier = constant-expression
```

局部常量声明的类型指定声明所引入常量的类型。类型后跟一个常量声明符列表，每个声明符引入一个新常量。常量声明符由一个命名常量的标识符、一个“=”标记以及一个给出常量值的常量表达式（§7.19）组成。

局部常量声明的类型和常量表达式必须遵循与常量成员声明（§10.4）相同的规则。

局部常量的值在表达式中通过简单名称（§7.6.2）获得。

局部常量的作用域是声明所在的块。在文本位置早于其常量声明符的位置引用局部常量是错误的。在局部常量的作用域内，声明同名的另一个局部变量或常量是编译时错误。

声明多个常量的局部常量声明等同于声明多个具有相同类型的单个常量。

## 8.6 表达式语句

表达式语句求值给定的表达式。表达式计算出的值（如果有）会被丢弃。

```
expression-statement:
    statement-expression ;

statement-expression:
    invocation-expression
    object-creation-expression
    assignment
    post-increment-expression
    post-decrement-expression
    pre-increment-expression
    pre-decrement-expression
```

并非所有表达式都可用作语句。特别是，仅计算一个值（该值将被丢弃）的表达式，如 x + y 和 x == 1，不得用作语句。

执行表达式语句时，会先求值所包含的表达式，然后将控制权转移到表达式语句的终点。如果该表达式语句可达，则其终点可达。

> **乔恩·斯基特** 偶尔有人建议，应允许方法声明自身为永不结束；即它们永远不会正常返回。采用这种方案，方法终止的唯一方式是通过异常。这种方法的一个明显示例是单元测试库中的 `Assert.Fail`。
>
> 如果此类功能出现，调用此类方法的表达式语句的终点将不可达。偶尔，这种语法可以避免需要一个已知永远不会执行的 "dummy" return 或 throw 语句。我怀疑，额外的复杂性（无论是语言层面还是实现层面）都大于其带来的微小好处。

> **埃里克·利佩特** 标准化 ECMAScript 语言的委员会过去曾提出过一个 "never" 类型，其语义与 Jon 描述的相同。我同意在 C# 中拥有此类型会很好，但目前其成本可能大于相对较小的收益。

## 8.7 选择语句

选择语句根据某个表达式的值，从若干可能的语句中选择一个执行。

```
selection-statement:
    if-statement
    switch-statement
```

### 8.7.1 `if` 语句

`if` 语句根据布尔表达式的值选择一个语句执行。

```
if-statement:
    if ( boolean-expression ) embedded-statement
    if ( boolean-expression ) embedded-statement else embedded-statement
```

`else` 部分与语法允许的词法上最近的前一个 `if` 关联。因此，形式为
`if (x) if (y) f(); else g();`

的 `if` 语句等同于

```
if (x) {
    if (y) {
        F();
    }
} else {
    G();
}
}
```

if 语句的执行过程如下：

- 求值布尔表达式（§7.20）。
- 如果布尔表达式的结果为 true，则控制权转移到第一个嵌入语句。当且仅当控制权到达该语句的终点时，控制权才会转移到 `if` 语句的终点。
- 如果布尔表达式的结果为 false 且存在 `else` 部分，则控制权转移到第二个嵌入语句。当且仅当控制权到达该语句的终点时，控制权才会转移到 `if` 语句的终点。
- 如果布尔表达式的结果为 false 且不存在 `else` 部分，则控制权转移到 `if` 语句的终点。

如果 `if` 语句可达且布尔表达式的值不是常量 `false`，则 `if` 语句的第一个嵌入语句可达。

如果存在 `if` 语句的第二个嵌入语句，则当 `if` 语句可达且布尔表达式的值不是常量 `true` 时，该语句可达。

如果 `if` 语句的至少一个嵌入语句的终点可达，则 `if` 语句的终点可达。此外，如果 `if` 语句没有 `else` 部分，且该 `if` 语句可达且布尔表达式的值不是常量 `true`，则其终点可达。

### 8.7.2 `switch` 语句

`switch` 语句选择与 switch 表达式的值对应的带有关联 switch 标签的语句列表执行。

```
switch-statement:
    switch ( expression ) switch-block

switch-block:
    { switch-sections_opt }
```

