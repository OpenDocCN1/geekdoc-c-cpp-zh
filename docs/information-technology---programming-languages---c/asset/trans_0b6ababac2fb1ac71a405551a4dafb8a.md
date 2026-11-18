

struct S {
  int m;
};
int i = sizeof(S::m);        // OK
int j = sizeof(S::m + 42);   // OK
— end example ]

## 5.1.2 Lambda 表达式

[expr.prim.lambda]

1 Lambda 表达式提供了一种创建简单函数对象的简洁方式。[ 示例：

```
#include <algorithm>
#include <cmath>
void abs_sort(float *x, unsigned N) {
  std::sort(x, x + N,
    [](float a, float b) {
      return std::abs(a) < std::abs(b);
    });
}
```

— 示例结束 ]

```
lambda-expression:
  lambda-introducer lambda-declarator_opt compound-statement
lambda-introducer:
  [ lambda-capture_opt ]
lambda-capture:
  capture-default
  capture-list
  capture-default , capture-list
capture-default:
  &
  =
capture-list:
  capture ..._opt
  capture-list , capture ..._opt
capture:
  identifier
  & identifier
  this
lambda-declarator:
  ( parameter-declaration-clause ) mutable_opt
    exception-specification_opt attribute-specifier-seq_opt trailing-return-type_opt
```

2 Lambda 表达式的求值结果是一个 prvalue 临时对象（12.2）。这个临时对象称为闭包对象。Lambda 表达式不得出现在未求值的操作数中（第 5 章）。[ 注：闭包对象的行为类似于函数对象（20.8）。— 注释结束 ]

3 Lambda 表达式的类型（也是闭包对象的类型）是一个唯一的、未命名的非联合类类型——称为闭包类型——其属性如下所述。这个类类型不是聚合类型（5.5.1）。闭包类型在包含相应 Lambda 表达式的最小块作用域、类作用域或命名空间作用域中声明。[ 注：这决定了与闭包类型关联的命名空间和类的集合（3.4.2）。lambda-declarator 的参数类型不影响这些关联的命名空间和类。—— 注释结束 ] 实现可以以不同于下文所述的方式定义闭包类型，前提是这不会改变程序的可观察行为，除非通过更改：

- 闭包类型的大小和/或对齐方式，
- 闭包类型是否可平凡复制（第 9 章），
- 闭包类型是否为标准布局类（第 9 章），或
- 闭包类型是否为 POD 类（第 9 章）。

实现不得向闭包类型添加右值引用类型的成员。

4 如果 Lambda 表达式不包含 lambda-declarator，则仿佛 lambda-declarator 为 ()。如果 Lambda 表达式不包含 trailing-return-type，则仿佛 trailing-return-type 表示以下类型：

- 如果 compound-statement 采用以下形式

```
{ attribute-specifier-seq_opt return expression ; }
```

则为返回表达式在执行左值到右值转换（4.1）、数组到指针转换（4.2）和函数到指针转换（4.3）后的类型；

- 否则，为 void。

[示例：
auto x1 = [] (int i) { return i; }; // OK: return type is int
auto x2 = [] { return { 1, 2 }; }; // error: the return type is void (a
braced-init-list is not an expression)
// braced-init-list is not an expression)
— 示例结束]

5 Lambda 表达式的闭包类型具有一个公共内联函数调用运算符（13.5.4），其参数和返回类型分别由 Lambda 表达式的 parameter-declaration-clause 和 trailing-return-type 描述。当且仅当 Lambda 表达式的 parameter-declaration-clause 后未跟 mutable 时，该函数调用运算符被声明为 const（9.3.1）。它既不是虚函数，也未被声明为 volatile。默认实参（8.3.6）不得在 lambda-declarator 的 parameter-declaration-clause 中指定。Lambda 表达式上指定的任何 exception-specification 都适用于相应的函数调用运算符。lambda-declarator 中的 attribute-specifier-seq 所属于相应函数调用运算符的类型。[ 注：lambda-declarator 中引用的名称在出现 Lambda 表达式的上下文中查找。—— 注释结束 ]

6 对于没有 lambda-capture 的 Lambda 表达式，其闭包类型具有一个公共非虚非显式 const 转换函数，用于转换为指向函数的指针，该函数具有与闭包类型的函数调用运算符相同的参数和返回类型。该转换函数返回的值应为一个函数的地址，调用该函数的效果与调用闭包类型的函数调用运算符相同。

7 Lambda 表达式的 compound-statement 构成函数调用运算符的函数体（8.4），但就名称查找（3.4）、确定 this 的类型和值（9.3.2）以及将引用非静态类成员的 id-expression 转换为使用 (*this) 的类成员访问表达式（9.3.1）而言，compound-statement 被视为在 Lambda 表达式的上下文中。[示例：

```
struct S1 {
int x, y;
int operator()(int);
void f() {
[=] ()->int {
    return operator()(this->x + y); // equivalent to S1::operator()(this->x + (*this).y)
}; // this has type S1*
};
};
— 示例结束]

8 如果 lambda-capture 包含捕获默认值 &，则 lambda-capture 中的标识符不得前面带有 &。如果 lambda-capture 包含捕获默认值 =，则 lambda-capture 不得包含 this，且其包含的每个标识符都应前面带有 &。标识符或 this 在 lambda-capture 中不得出现多次。[示例：

```
struct S2 { void f(int i); };
void S2::f(int i) {
    [&, i] { // OK
    [&, i] {}; // error: i preceded by & when & is the default
    [=, this] {}; // error: this when = is the default
    [i, i] {}; // error: i repeated
    }
}
— 示例结束]

9 如果最小封闭作用域是块作用域（3.3.3），则该 Lambda 表达式为局部 Lambda 表达式；任何其他 Lambda 表达式的 lambda-introducer 中不得包含 capture-list。局部 Lambda 表达式的可达作用域是包括最内层封闭函数及其参数在内的一组封闭作用域。[ 注：此可达作用域包括任何中间的 Lambda 表达式。—— 注释结束 ]

10 capture-list 中的标识符使用常规的非限定名称查找规则（3.4.1）进行查找；每次此类查找都应找到在局部 Lambda 表达式的可达作用域中声明的具有自动存储期的变量。如果实体（即变量或 this）出现在 Lambda 表达式的 capture-list 中，则称其为显式捕获。

11 如果 Lambda 表达式具有关联的捕获默认值，且其 compound-statement odr-uses（3.2）this 或具有自动存储期的变量，并且被 odr-use 的实体未被显式捕获，则该被 odr-use 的实体称为被隐式捕获；此类实体应在 Lambda 表达式的可达作用域中声明。[ 注：嵌套 Lambda 表达式对实体的隐式捕获可能导致包含 Lambda 表达式对其隐式捕获（见下文）。对 this 的隐式 odr-use 可能导致隐式捕获。—— 注释结束 ]

12 如果实体被显式或隐式捕获，则称其为被捕获。被 Lambda 表达式捕获的实体在包含该 Lambda 表达式的作用域中被 odr-use（3.2）。如果 this 被局部 Lambda 表达式捕获，则其最近的封闭函数应为非静态成员函数。如果 Lambda 表达式 odr-use（3.2）来自其可达作用域的 this 或具有自动存储期的变量，则该实体应被该 Lambda 表达式捕获。如果 Lambda 表达式捕获一个实体，而该实体未在紧邻的封闭 Lambda 表达式或函数中定义或捕获，则程序形式错误。[示例：

```
void f(int i) {
    const int N = 20;
    auto m1 = [=];
    int const M = 30;
    auto m2 = [=];
    int x[N][M]; // OK: N and M are not odr-used
    x[0][0] = i; // OK: i is explicitly captured by m2
}
```

```
};
// and implicitly captured by m1
};
struct S1 {
  int f;
  void work(int n) {
    int m = m*n;
    int j = 40;
    auto m3 = [this,m] {
      auto m4 = [&,j] { // error: j not captured by m3
        error m = [&,j] { // error: m implicitly captured by m4
          int x = n; // but not captured by m3
          x += m; // OK: m implicitly captured by m4
          x += i; // OK: m explicitly captured by m3
          x += f; // error: i is outside of the reaching scope
          // OK: this captured implicitly by m4
          // and explicitly by m3
        };
      };
    };
  };
};
};
```

— 示例结束]

13 出现在默认实参中的 Lambda 表达式不得隐式或显式捕获任何实体。[示例：

```
void f2() {
  int i = 1;
  void g1(int = ([]{ return i; })()); // ill-formed
  void g2(int = ([]{ return 0; })()); // ill-formed
  void g3(int = ([]{ return i; })()); // ill-formed
  void g4(int = ([]{ return 0; })()); // OK
  void g5(int = ([]{ return sizeof i; })()); // OK
}
```

— 示例结束]

14 如果实体被隐式捕获且捕获默认值为 =，或被显式捕获且捕获不包含 &，则该实体按值捕获。对于每个按值捕获的实体，在闭包类型中声明一个未命名的非静态数据成员。这些成员的声明顺序未指定。此类数据成员的类型为被捕获实体的类型，如果该实体不是对象的引用，否则为被引用的类型。[ 注：如果被捕获的实体是函数的引用，则相应的数据成员也是函数的引用。—— 注释结束 ]

15 如果实体被隐式或显式捕获但未按值捕获，则称其为按引用捕获。对于按引用捕获的实体，是否在闭包类型中声明额外的未命名非静态数据成员未指定。

16 如果 Lambda 表达式 m2 捕获一个实体，而该实体被紧邻的封闭 Lambda 表达式 m1 捕获，则 m2 的捕获转换如下：

- 如果 m1 按值捕获该实体，则 m2 捕获 m1 闭包类型的相应非静态数据成员；
- 如果 m1 按引用捕获该实体，则 m2 捕获 m1 捕获的同一实体。

