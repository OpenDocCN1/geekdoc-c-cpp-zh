

```
struct Y;

int X::* pmi = &X::a;
void (X::* pmf)(int) = &X::f;
double X::* pmd;
char Y::* pmc;
```

声明 pmi、pmf、pmd 和 pmc 分别为指向 X 类型 int 成员的指针、指向 X 类型 void(int) 成员的指针、指向 X 类型 double 成员的指针以及指向 Y 类型 char 成员的指针。即使 X 没有 double 类型的成员，pmd 的声明也是良构的。同样，即使 Y 是不完全类型，pmc 的声明也是良构的。pmi 和 pmf 可如下使用：

```
X obj;
// ...
obj.*pmi = 7; // assign 7 to an integer member of obj
(obj.*pmf)(7); // call a function member of obj with the argument 7
// end example
```

3 指向成员的指针不得指向类的静态成员（12.2.3）、引用类型的成员或 "cv void"。

[注：另参见 8.3 和 8.5。类型 "pointer to member" 与类型 "pointer" 不同，即，指向成员的指针仅由指向成员的声明符语法声明，而从不由指针声明符语法声明。C++ 中没有 "reference-to-member" 类型。- 结束注]

### 11.3.4 数组

1 在声明 T D 中，若 D 具有如下形式

```
D1 [ constant-expressionopt ] attribute-specifier-seqopt
```

且声明 T D1 中标识符的类型为 "derived-declarator-type-list T"，则标识符 D 的类型为数组类型；如果标识符 D 的类型包含 auto 类型说明符，则程序 ill-formed。T 称为数组元素类型；该类型不得是引用类型、cv void、函数类型或抽象类类型。如果常量表达式（8.20）存在，它应为类型 std::size_t 的转换后常量表达式，且其值应大于零。常量表达式指定数组的边界（数组中的元素个数）。如果常量表达式的值为 N，则数组具有编号为 0 至 N-1 的 N 个元素，且标识符 D 的类型为 "derived-declarator-type-list array of N T"。数组类型的对象包含一个连续分配的非空的 N 个类型 T 的子对象集合。除下文所述外，如果省略常量表达式，则标识符 D 的类型为 "derived-declarator-type-list array of unknown bound of T"，一种不完全对象类型。类型 "derived-declarator-type-list array of N T" 与类型 "derived-declarator-type-list array of unknown bound of T" 是不同的类型，参见 6.9.2。任何形式为 "cv-qualifier-seq array of N T" 的类型均调整为 "array of N cv-qualifier-seq T"，"array of unknown bound of T" 亦然。可选的 attribute-specifier-seq 归属于数组。[示例：

```
typedef int [5], AA[2][3]; // type is "array of 5 const int"
typedef const A CA;
typedef const AA CAA; // type is "array of 2 array of 3 const int"
```

- 结束示例 ] [注：具有 cv-限定类型的 N cv-qualified-seq T 数组具有 cv-限定类型；参见 6.9.3。- 结束注]

1 数组可由基本类型（void 除外）、指针、指向成员的指针、类、枚举类型或另一个数组构造。

2 当多个 "array of" 说明相邻时，将创建多维数组类型；仅可省略指定数组边界的常量表达式中的第一个。除了允许不完全对象类型的声明外，在函数参数声明（11.3.5）中，某些情况下也可省略数组边界。当声明符后跟初始化器（11.6）或静态数据成员的声明符后跟花括号或等号初始化器（12.2）时，也可省略数组边界。在这两种情况下，边界均由提供的初始元素个数（例如 N）计算得出（11.6.1），且标识符 D 的类型为 “array of N T”。此外，如果在指定边界的同一作用域中存在该实体的先前声明，则省略的数组边界视为与该先前声明相同，类定义中静态数据成员的定义亦然。

4 [示例：

```cpp
float fa[17], *afp[17];
```
声明一个 `float` 数字数组和一个指向 `float` 数字的指针数组。另示，
```cpp
static int x3d[3][5][7];
```
声明一个秩为 3 × 5 × 7 的静态三维整数数组。具体而言，`x3d` 是一个包含三个元素的数组；每个元素是一个包含五个数组的数组；后者每个数组是一个包含七个整数的数组。表达式 `x3d`、`x3d[1]`、`x3d[1][j]`、`x3d[1][j][k]` 中的任何一个都可以合理地出现在表达式中。最后，
```cpp
extern int x[10];
struct S {
static int y[10];
};
int x[]; // OK: bound is 10
int S::y[]; // OK: bound is 10
void f() {
extern int x[];
int i = sizeof(x); // error: incomplete object type
}
```
— 结束示例 ]

5 [注：影响数组类型表达式的转换在 7.2 中有描述。数组类型的对象不可修改，参见 6.10。— 结束注 ]

6 [注：除非为类声明过（16.5.5），否则下标运算符 [] 的解释方式使得 E1[E2] 与 *((E1)+(E2)) 相同（8.2.1）。由于适用于 + 的转换规则，如果 E1 是数组且 E2 是整数，则 E1[E2] 指向 E1 的第 E2 个成员。因此，尽管下标运算外观不对称，但它是一种交换运算。— 结束注 ]

7 [注：多维数组遵循一致的规则。如果 E 是秩为 i × j × ... × k 的 n 维数组，则在受数组到指针转换（7.2）约束的表达式中出现的 E 将转换为指向秩为 j × ... × k 的 (n − 1) 维数组的指针。如果将 * 运算符（无论是显式还是作为下标运算的隐式结果）应用于此指针，则结果是指向 (n − 1) 维数组的指针，该指针本身会立即转换为指针。[示例：考虑

```cpp
int x[3][5];
```
这里 x 是一个 3 × 5 的整数数组。当 x 出现在表达式中时，它将转换为指向（三个中的第一个）五元整数数组的指针。在表达式 x[i]（等价于 *(x+i)）中，x 首先按上述方式转换为指针；然后 *i 被转换为 x 的类型，这涉及将 i 乘以指针所指向对象的长度，即五个整数对象。将结果相加并应用间接运算，得到一个数组（五个整数），该数组又转换为指向第一个整数的指针。如果还有另一个下标，则同样的参数再次适用；这次结果是一个整数。— 结束示例 ] — 结束注 ]

8 [注：由此可知，C++ 中的数组按行存储（最后一个下标变化最快），且声明中的第一个下标有助于确定数组占用的存储量，但在下标计算中不发挥其他作用。— 结束注 ]

### 11.3.5 函数

1 在声明 T D 中，若 D 具有如下形式

D1 ( parameter-declaration-clause ) cv-qualifier-seq_opt
ref-qualifier_opt noexcept-specifier_opt attribute-specifier-seq_opt

且声明 T D1 中包含的 declarator-id 的类型为 “derived-declarator-type-list T”，则 D 中 declarator-id 的类型为 “derived-declarator-type-list noexcept_opt function of (parameter-declaration-clause) cv-qualifier-seq_opt ref-qualifier_opt returning T”，其中可选的 noexcept 当且仅当异常规范（18.4）为不抛出时存在。可选的 attribute-specifier-seq 归属于函数类型。

2 在声明 T D 中，若 D 具有如下形式

D1 ( parameter-declaration-clause ) cv-qualifier-seq_opt
ref-qualifier_opt noexcept-specifier_opt attribute-specifier-seq_opt trailing-return-type

且声明 T D1 中包含的 declarator-id 的类型为 “derived-declarator-type-list T”，则 T 应为唯一的类型说明符 auto。D 中 declarator-id 的类型为 “derived-declarator-type-list noexcept_opt function of (parameter-declaration-clause) cv-qualifier-seq_opt ref-qualifier_opt returning U”，其中 U 是 trailing-return-type 指定的类型，且可选的 noexcept 当且仅当异常规范为不抛出时存在。可选的 attribute-specifier-seq 归属于函数类型。

3 任一形式的类型均为函数类型。100)

parameter-declaration-clause:
parameter-declaration-list_opt ...opt
parameter-declaration-list , ...

parameter-declaration-list:
parameter-declaration
parameter-declaration-list , parameter-declaration

parameter-declaration:
attribute-specifier-seq_opt decl-specifier-seq declarator
attribute-specifier-seq_opt decl-specifier-seq declarator = initializer-clause
attribute-specifier-seq_opt decl-specifier-seq abstract-declarator_opt
attribute-specifier-seq_opt decl-specifier-seq abstract-declarator_opt = initializer-clause

parameter-declaration 中的可选 attribute-specifier-seq 归属于该参数。

4 parameter-declaration-clause 决定在调用函数时可以指定的参数及其处理方式。[注：parameter-declaration-clause 用于转换函数调用中指定的参数；参见 8.2.2。— 结束注] 如果 parameter-declaration-clause 为空，则函数不接受任何参数。由单个非依赖类型 void 的无名参数组成的参数列表等效于空参数列表。除此特殊情况外，参数不得具有类型 cv void。如果 parameter-declaration-clause 以省略号或函数参数包（17.5.3）结尾，则参数个数应等于或大于没有默认参数且不是函数参数包的参数个数。在语法正确且 “...” 不是 abstract-declarator 一部分的情况下，“, ...” 与 “...” 同义。[示例：声明

int print(const char *, ...);

声明一个可以以不同数量和类型的参数调用的函数。

print("hello world");
print("a"d "b"d"d", a, b);

然而，第一个参数必须是可以转换为 const char* 的类型 — 结束示例]

[注：标准头文件 <cstdarg> 包含用于访问使用...传递的参数的机制

100) 如语法所示，cv-限定符是函数返回类型的重要组成部分。

