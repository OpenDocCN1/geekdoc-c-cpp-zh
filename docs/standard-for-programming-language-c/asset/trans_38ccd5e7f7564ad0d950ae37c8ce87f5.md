

重新声明应包含一个 `enum-base`，指定与原始声明相同的底层类型。

4 如果 `enum-key` 后跟一个 `nested-name-specifier`，则 `enum-specifier` 应指向先前直接在 `nested-name-specifier` 所指的类或命名空间中声明的枚举（即，既未继承也未由 `using-declaration` 引入），并且 `enum-specifier` 应出现在先前声明所在的封闭命名空间中。

5 每个枚举都定义一个与所有其他类型不同的类型。每个枚举还具有一个 `underlying type`。底层类型可以使用 `enum-base` 显式指定。对于作用域枚举类型，如果未显式指定，则底层类型为 `int`。在这两种情况下，底层类型都称为 _固定_。在 `enum-specifier` 的右花括号之后，每个枚举常量都具有其枚举的类型。如果底层类型是固定的，则右花括号之前每个枚举常量的类型是底层类型，并且 `enumerator-definition` 中的 _常量表达式_ 应为底层类型的转换后常量表达式（5.20）。如果底层类型不是固定的，则右花括号之前每个枚举常量的类型按以下方式确定：

- (5.1) — 如果为枚举常量指定了初始化器，则 `constant-expression` 应为整型常量表达式（5.20）。如果表达式具有非作用域枚举类型，则枚举常量具有该枚举类型的底层类型，否则它与表达式具有相同的类型。

- (5.2) — 如果未为第一个枚举常量指定初始化器，则其类型为未指定的有符号整型类型。

- (5.3) — 否则，枚举常量的类型与前一个枚举常量的类型相同，除非递增后的值无法在该类型中表示，在这种情况下，类型为足以包含递增后值的未指定整型类型。如果不存在这样的类型，则程序格式不正确。

6 底层类型固定的枚举，从其声明点（3.3.2）到其 `enum-base`（如果有）之后立即为止为不完整类型，此时它成为完整类型。底层类型不固定的枚举，从其声明点到其 `enum-specifier` 的右花括号 `}` 之后立即为止为不完整类型，此时它成为完整类型。

7 对于底层类型不固定的枚举，底层类型是能够表示枚举中定义的所有枚举常量值的整型类型。如果没有整型类型能够表示所有枚举常量值，则枚举格式不正确。除非枚举常量的值无法放入 `int` 或 `unsigned int` 中，否则底层类型不应大于 `int`；使用哪种整型类型作为底层类型由实现定义。如果 `enum-list` 为空，则底层类型就好像枚举只有一个值为 0 的枚举常量。

8 对于底层类型固定的枚举，枚举的值即为底层类型的值。否则，对于 _e_min 为最小枚举常量且 _e_max 为最大枚举常量的枚举，枚举的值为 _b_min 到 _b_max 范围内的值，定义如下：对于二进制补码表示，令 _K_ 为 1；对于反码或符号-数值表示，令 _K_ 为 0。_b_max 是大于或等于 max(|_e_min| − _K_, |_e_max|) 且等于 2^M − 1 的最小值，其中 M 是非负整数。如果 _e_min 非负，则 _b_min 为零；否则为 −(_b_max + _K_)。如果 _b_min 为零，则能够容纳枚举类型所有值的最小位字段大小为 max(_M_,1)；否则为 _M_ + 1。可以定义一个由其任何枚举常量定义值的枚举。如果枚举常量列表为空，则枚举的值就好像枚举只有一个值为 0 的枚举常量。96)

9 如果两个枚举类型具有相同的底层类型，则它们是 _布局兼容的枚举_。

10 枚举常量的值或非作用域枚举类型对象的值通过整型提升（4.6）转换为整数。[示例：

```
enum color { red, yellow, green=20, blue };
```

```
color col = red;
color* cp = &col;
if (*cp == blue) // ...
```

这使得 color 成为描述各种可能颜色的类型，然后将 col 声明为该类型的对象，将 cp 声明为指向该类型对象的指针。类型 color 对象的可能值为 red、yellow、green、blue；这些值可以转换为整型值 0、1、20 和 21。由于枚举是不同的类型，类型 color 的对象只能被赋予类型 color 的值。

```
color c = 1; // error: type mismatch, no conversion from int to color
int i = yellow; // OK: yellow converted to integral value 1, integral promotion
```

请注意，这种隐式枚举到 int 的转换不适用于作用域枚举：

```
enum class Col { red, yellow, green };
int x = Col::red; // error: no Col to int conversion
Col y = Col::red; // ...
if (y) { } // error: no Col to bool conversion
```

[— 示例结束]

11 每个 enum-name 和每个非作用域枚举常量都在紧随其后的包含 enum-specifier 的作用域中声明。每个作用域枚举常量都在枚举的作用域中声明。这些名称遵循在 3.3 和 3.4 中为所有名称定义的作用域规则。[示例：

```
enum direction { left='l', right='r' };

void g() {
    direction d; // OK
    d = left; // OK
    d = direction::right; // OK
}
```

```
enum class altitude { high='h', low='l' };

void h() {
    altitude a; // OK
    a = high; // error: high not in scope
    a = altitude::low; // OK
}
```

[— 示例结束] 在类作用域中声明的枚举常量可以使用类成员访问运算符（::、.（点）和 ->（箭头））来引用，参见 5.2.5。[示例：

```
struct X {
    enum direction { left='l', right='r' };
    int f(int i) { return i==left ? 0 : i==right ? 1 : 2; }
};

void g(X* p) {
    direction d; // error: direction not in scope
    int i;
    i = p->f(left); // error: left not in scope
    i = p->f(X::right); // OK
    i = p->f(p->left); // OK
    ...
}
```

[— 示例结束]

12 如果 enum-head 包含 nested-name-specifier，则 enum-specifier 应指向先前直接在 nested-name-specifier 所指的类或命名空间中声明的枚举，或指向该命名空间内联命名空间集（7.3.1）的元素中的枚举（即，不仅仅是继承或由 using-declaration 引入），并且 enum-specifier 应出现在先前声明所在的封闭命名空间中。在这种情况下，定义中 enum-head 的 nested-name-specifier 不得以 decltype-specifier 开头。

## 7.3 命名空间

1 命名空间是一个可选命名的声明区域。命名空间的名称可用于访问在该命名空间中声明的实体；即，命名空间的成员。与其他声明区域不同，命名空间的定义可以分布在一个或多个翻译单元的多个部分中。

2 翻译单元的最外层声明区域是一个命名空间；参见 3.3.6。

### 7.3.1 命名空间定义

```
namespace-name:
  identifier
  namespace-alias

namespace-definition:
  named-namespace-definition
  unnamed-namespace-definition
  nested-namespace-definition

named-namespace-definition:
  inline_opt namespace attribute-specifier-seq_opt identifier { namespace-body }

unnamed-namespace-definition:
  inline_opt namespace attribute-specifier-seq_opt { namespace-body }

nested-namespace-definition:
  namespace enclosing-namespace-specifier :: identifier { namespace-body }

enclosing-namespace-specifier:
  identifier
  enclosing-namespace-specifier :: identifier

namespace-body:
  declaration-seq_opt
```

1 每个 namespace-definition 应出现在全局作用域或命名空间作用域中（3.3.6）。

2 在 named-namespace-definition 中，标识符是命名空间的名称。如果标识符在查找（3.4.1）时引用一个 namespace-name（但不是 namespace-alias），该名称是在 named-namespace-definition 出现的命名空间中引入的，或是在该命名空间的内联命名空间集的成员中引入的，则 namespace-definition 扩展先前声明的命名空间。否则，标识符作为 namespace-name 引入到 named-namespace-definition 出现的声明区域中。

3 因为 namespace-definition 在其 namespace-body 中包含声明，而 namespace-definition 本身也是一个声明，所以 namespace-definitions 可以嵌套。[示例：

```
namespace Outer {
  int i;
  namespace Inner {
    void f() { i++; } // Outer::i
    int i;
    void g() { i++; } // Inner::i
  }
}
```

