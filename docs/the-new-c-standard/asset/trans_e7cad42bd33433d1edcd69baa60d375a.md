

1634 也就是说，在以下声明中：

```
typedef T type_ident;
type_ident D;
```

type_ident 被定义为具有由 T 中的声明说明符指定的类型（即 T）的 typedef 名称，而 D 中的标识符具有类型‘derived-declarator-type-list T’，其中 derived-declarator-type-list 由声明符 D 指定。

### 注释

形式为 type_ident D; 的声明是预处理后源代码中两个标识符标记相邻的唯一情况。

### C++

本示例及其相关术语定义未在 C++ 标准中给出。

1635 typedef 名称与在普通声明符中声明的其他标识符共享相同的名称空间。

### 注释

此问题在其他地方讨论。

1636 示例 1 在

```
typedef int MILES, KLICKSP();
typedef struct { double hi, lo; } range;
```

之后

```
MILES distance;
extern KLICKSP *metricp;
range x;
range z, *zp;
```

的构造都是有效的声明。distance 的类型是 int，metricp 的类型是指向无参数说明且返回 int 的函数的指针，x 和 z 的类型是指定的结构；zp 是指向该结构的指针。对象 distance 具有与任何其他 int 对象兼容的类型。

### 编码准则

typedef 名称中使用大写字母的问题在其他地方讨论。

1637 示例 2 在声明

```
typedef struct s1 { int x; } t1, *tp1;
typedef struct s2 { int x; } t2, *tp2;
```

之后

类型 t1 与 tp1 所指向的类型兼容。类型 t1 也与类型 struct s1 兼容，但与类型 struct s2、t2、tp2 所指向的类型或 int 不兼容。

### 编码准则

不同结构类型声明具有相同标识符拼写的成员的问题在其他地方讨论。

1638 示例 3 以下晦涩的构造

```
typedef signed int t;
typedef int plain;
struct tag {
    unsigned t:4;
    const t:5;
    plain r:5;
};
```

声明一个带有类型 `signed int` 的 typedef 名称 `t`，一个带有类型 `int` 的 typedef 名称 `plain`，以及一个带有三个位段成员的结构，其中一个名为 `t`，其值范围为 [0, 15]，一个未命名的 const 限定位段（如果可以访问）其值范围为 [-15, +15] 或 [-16, +15]，还有一个名为 `r`，其值范围为 [0, 31]、[-15, +15] 或 [-16, +15] 之一。（范围的选择由实现定义。）前两个位段声明的区别在于 `unsigned` 是一个类型说明符（它强制 `t` 为结构成员的名称），而 `const` 是一个类型限定符（它修改 `t`，而 `t` 仍然作为 typedef 名称可见）。如果这些声明在内部作用域之后由

```
t f(t (*));
long t;
```

跟随，则声明一个类型为“返回 `signed int` 的函数，具有一个未命名参数，其类型为指向返回 `signed int` 且具有一个未命名参数（类型为 `signed int`）的函数的指针”的函数 `f`，以及一个类型为 `long int` 的标识符 `t`。

### 编码准则

关于标识符重用的准则建议在此适用。

### 示例 4

另一方面，typedef 名称可用于提高代码可读性。以下三个 `signal` 函数的声明指定完全相同的类型，第一个不使用任何 typedef 名称。

```
typedef void fv(int), (*pfv)(int);
void (*(signal(int, void (*)(int))))(int);
fv *vsignal(int, fv *);
pfv vsignal(int, pfv);
```

### 注释

用于在抽象声明符中定位省略标识符的算法，可用于在复杂声明中定位由声明符声明的标识符。

### 示例 5

如果 typedef 名称表示可变长度数组类型，则数组长度在定义 typedef 名称时固定，而不是在每次使用时固定：

```
void copy(int n)
{
    typedef int B[n]; // B is n ints, n evaluated now
    n += 1; // a is n ints, without ++ 1
    B a; // a and B are different sizes
    for (int i = 1; i < n; i++)
        a[i-1] = b[i];
}
```

### 其他语言

某些语言（例如 Ada）支持参数化 typedef，允许在实例化类型时（即使用它声明对象时）显式指定诸如数组大小之类的信息。

### 编码准则

在撰写本文时，关于可变长度数组类型的使用缺乏足够的经验，无法知道是否值得就修改用于 typedef 名称声明中的对象的值（例如上述示例中的 `n`）提出准则建议。

## 6.7.8 初始化

```
initializer:
  assignment-expression
  { initializer-list }
  { initializer-list , }
initializer-list:
  designation_opt initializer
  initializer-list , designation_opt initializer
designation:
  designator-list =
designator-list:
  designator
  designator-list designator
designator:
  [ constant-expression ]
  . identifier
```

### 注释

术语“designated initializer”有时在委员会成员的讨论中使用。但是，C 标准不使用或定义此术语，它使用“designation initializer”这一术语。

> C99 的新特性：指定初始化器提供了一种用于初始化稀疏数组的机制，这是数值编程中常见的做法。它们增加了 Fortran 中已有的有用功能，以便迁移到 C 的程序员不必失去节省程序文本的记号特性。

> 此功能还允许初始化系统编程中常见的稀疏结构，并允许通过任何成员初始化联合，无论它是否为第一个成员。

### C90

初始化器中对 designators 的支持是 C99 中的新特性。

### C++

初始化器中对 designators 的支持是 C99 中的新特性，且未在 C++ 标准中指定。

### 其他语言

Ada 支持用单个值初始化多个对象。

```
1 Total_val,
2 Total_average : INTEGER := 0;
```

Ada（和 Extended Pascal）不要求成员名称以 . 标记为前缀，而是使用 => 标记（Extended Pascal 使用 ; ），而不是 =。

Extended Pascal 支持在类型定义中指定默认初始值（这些值随后应用于定义为具有该类型的对象）。

Fortran DATA 语句在程序启动前执行一次，并允许初始化多个对象（使用足够的值来初始化每个对象，由作者负责确保每个值用于初始化预期的对象）。

```
CHARACTER*5 NAME
INTEGER I, J, K
DATA NAME, I, J, K / 'DEREK', 1, 2, 3/
```

Ada、Extended Pascal 和 Fortran（自 1966 标准起）都提供了一种指定一系列数组元素的方法，这些元素将用某个值进行初始化。

Algol 68 使用 = 标记指定声明的标识符是常量，使用 := 指定声明的标识符是带有初始值的变量。例如：

```
INT c = 5; # constant #
INT d = c + 1; # constant #
INT e := d; # initialized variable #
```

BCPL 支持并行声明，例如：

```
LET a, b, c = x, y, z; // declare a, b, and c, and then in some order assign x to a, y to b, and z to c
```

### 常见实现

某些预标准实现（例如 pcc）自底向上解析初始化器，而不是自顶向下（如标准所要求）。少数现代实现提供一个选项来指定自底向上解析（例如，Diab Data C 编译器[359] 支持 -Xbottom-up-init 选项）。例如，在：

```
struct T { int a, b; };
struct {
    struct T c[2];
    struct T d[2];
} x = {
    (1, 2),
    (3, 4)
};
```

中，x 的初始化等效于：

```
{ (1, 2), (0, 0) },
{ (3, 4), (0, 0) };
```

执行自底向上解析的实现将其视为等效于：

```
{ (1, 2), (3, 4) },
{ (0, 0), (0, 0) };
```

gcc 支持在数组初始化器 designator 中使用范围表示法。例如：

```
int my_array[100] = { (0 ... 99) = 1 };
int my_parts[PART_1 + PART_2] = { (0 ... PART_1-1) = 1,
(PART_1 ... PART_1+PART_2-1) = 2 };
```

### 编码准则

常量值经常出现在初始化器列表中。这种出现可能是源代码中该常量值的唯一实例，或者列表中出现的值之间可能存在语义或数学关联。在这些情况下，给常量命名的准则建议可能没有多大益处。

