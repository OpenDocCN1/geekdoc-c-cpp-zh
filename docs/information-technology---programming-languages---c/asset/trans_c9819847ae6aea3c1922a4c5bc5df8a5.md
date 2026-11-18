

## § 7.2

```
enum-specifier:
    enum-head { enumerator-list_opt }
    enum-head { enumerator-list , }
enum-head:
    enum-key attribute-specifier-seq_opt identifier_opt enum-base_opt
    enum-key attribute-specifier-seq_opt nested-name-specifier identifier
    enum-base_opt
opaque-enum-declaration:
    enum-key attribute-specifier-seq_opt identifier enum-base_opt ;
enum-key:
    enum
    enum class
    enum struct
enum-base:
    : type-specifier-seq
enumerator-list:
    enumerator-definition
    enumerator-list , enumerator-definition
enumerator-definition:
    enumerator
    enumerator = constant-expression
enumerator:
    identifier
```

enum-head 和 opaque-enum-declaration 中的可选 attribute-specifier-seq 归属于枚举；该 attribute-specifier-seq 中的属性在之后每次引用该枚举时均被视为枚举的属性。

2 仅使用 enum-key enum 声明的枚举类型为无作用域枚举，其枚举项为无作用域枚举项。enum-key enum class 和 enum struct 在语义上等价；使用其中任一者声明的枚举类型为有作用域枚举，其枚举项为有作用域枚举项。有作用域枚举的声明中不得省略可选标识符。enum-base 的 type-specifier-seq 应指定一个整型；任何 cv-限定符均被忽略。声明无作用域枚举的 opaque-enum-declaration 不得省略 enum-base。enumerator-list 中的标识符被声明为常量，并可出现在需要常量的任何位置。带有 = 的 enumerator-definition 将关联的枚举项设置为 constant-expression 指示的值。如果第一个枚举项没有初始化器，则对应常量的值为零。没有初始化器的 enumerator-definition 将枚举项的值设置为比前一个枚举项的值大一的值。

```
[ Example:
    enum { a, b, c=0 };
    enum { d, e, f=e+2 }; // defines a, c, and d to be zero, b and e to be 1, and f to be 3. — end example ]
```

3 opaque-enum-declaration 要么是当前作用域中枚举的重新声明，要么是新枚举的声明。[ Note: 由 opaque-enum-declaration 声明的枚举具有固定的底层类型且是完整类型。枚举项列表可以在以后使用 enum-specifier 的重新声明中提供。— end note ] 有作用域枚举不得稍后重新声明为无作用域或具有不同的底层类型。无作用域枚举不得稍后重新声明为有作用域，并且每次重新声明都应包含指定与原始声明相同底层类型的 enum-base。

4 如果 enum-key 后跟 nested-name-specifier，则 enum-specifier 应引用先前直接在 nested-name-specifier 所指的类或命名空间中声明的枚举（即，既不是继承的也不是由 using-declaration 引入的），并且 enum-specifier 应出现在包含先前声明的命名空间中。

5 每个枚举定义一个与所有其他类型不同的类型。每个枚举还具有底层类型。底层类型可以使用 enum-base 显式指定；如果未显式指定，则有作用域枚举类型的底层类型为 int。在这些情况下，底层类型被认为是固定的。在 enum-specifier 的右花括号之后，每个枚举项具有其枚举的类型。如果底层类型是固定的，则右花括号之前每个枚举项的类型为底层类型，并且 enumerator-definition 中的 constant-expression 应为底层类型的转换后常量表达式（5.19）；如果枚举项的初始化值无法由底层类型表示，则程序格式错误。如果底层类型不是固定的，则每个枚举项的类型为其初始化值的类型：

- 如果为枚举项指定了初始化器，则初始化值与表达式具有相同的类型，并且 constant-expression 应为整型常量表达式（5.19）。
- 如果未为第一个枚举项指定初始化器，则初始化值具有未指定的整型类型。
- 否则，初始化值的类型与前一个枚举项的初始化值的类型相同，除非递增后的值无法在该类型中表示，在这种情况下程序格式错误。

6 对于底层类型未固定的枚举，其底层类型是能够表示枚举中定义的所有枚举项值的整型。如果没有整型能够表示所有枚举项值，则枚举格式错误。用作底层类型的整型由实现定义，但底层类型不得大于 int，除非枚举项的值无法放入 int 或 unsigned int 中。如果 enumerator-list 为空，则底层类型就好像枚举只有一个值为 0 的枚举项。

7 对于底层类型固定的枚举，枚举的值为底层类型的值。否则，对于最小枚举项为 emin、最大枚举项为 emax 的枚举，枚举的值为 bmin 到 bmax 范围内的值，定义如下：对于二进制补码表示，K 为 1；对于一的补码或符号-数值表示，K 为 0。bmax 是大于或等于 max(|emin| − K, |emax|) 且等于 2^M − 1 的最小值，其中 M 是非负整数。如果 emin 非负，则 bmin 为零，否则为 −(bmax + K)。如果 bmin 为零，则能够容纳枚举类型所有值的最小位字段的大小为 max(M,1)，否则为 M + 1。可以定义具有其任何枚举项均未定义的值的枚举。如果 enumerator-list 为空，则枚举的值就好像枚举只有一个值为 0 的枚举项^93)

8 如果两个枚举类型具有相同的底层类型，则它们布局兼容。

9 无作用域枚举类型的枚举项或对象的值通过整型提升（4.5）转换为整数。[Example:

```
enum color { red, yellow, green=20, blue };
color col = red;
color* cp = &col;
if (*cp == blue) // ...
```

这使得 color 成为描述各种颜色的类型，然后将 col 声明为该类型的对象，将 cp 声明为指向该类型对象的指针。类型 color 的对象的可能值为 red、yellow、green、blue；这些值可以转换为整型值 0、1、20 和 21。由于枚举是不同的类型，类型 color 的对象只能被赋予类型 color 的值。

```cpp
color c = 1;        // error: type mismatch,
                      // no conversion from int to color

int i = yellow;       // OK: yellow converted to integral value 1
                      // integral promotion
```

请注意，这种从枚举到 int 的隐式转换不适用于有作用域枚举：

```cpp
enum class Col { red, yellow, green };
int x = Col::red;     // error: no Col to int conversion
Col y = Col::red;
if (y) {              // error: no Col to bool conversion
```

— end example]

93) 这组值用于定义枚举类型的提升和转换语义。它并不排除枚举类型的表达式具有超出此范围的值。

10 每个 enum-name 和每个无作用域枚举项都在紧包含 enum-specifier 的作用域中声明。每个有作用域枚举项都在枚举的作用域中声明。这些名称遵循在 (3.3) 和 (3.4) 中为所有名称定义的作用域规则。[Example:

```cpp
enum direction { left='l', right='r' };

void g() {
    direction d;
    d = left;         // OK
    d = direction::right; // OK
}
```

```cpp
enum class altitude { high='h', low='l' };

void h() {
    altitude a;       // OK
    a = high;         // error: high not in scope
    a = altitude::low;  // OK
}
```

— end example] 在类作用域中声明的枚举项可以使用类成员访问运算符（::、(. 点) 和 -> (箭头））引用，参见 5.2.5。[Example:

```cpp
struct X {
    enum direction { left='l', right='r' };
    int f(int i) { return i==left ? 0 : i==right ? 1 : 2; }
};

void g(X* p) {
    direction d;      // error: direction not in scope
    int i;
    i = p->f(left);   // error: left not in scope
    i = p->f(X::right); // OK
    i = p->f(p->left); // OK
    // ...
}
```
]

