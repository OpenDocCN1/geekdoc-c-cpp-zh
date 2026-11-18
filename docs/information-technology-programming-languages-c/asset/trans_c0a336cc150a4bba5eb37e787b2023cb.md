

第二个标准转换序列将用户定义转换的结果转换为序列的目标类型。由于隐式转换序列是一种初始化，因此在为用户定义转换序列选择最佳用户定义转换时，适用用户定义转换初始化的特殊规则（参见 16.3.3 和 16.3.3.1）。

如果用户定义转换由转换函数模板的特化指定，则第二个标准转换序列应具有精确匹配等级。

将类类型的表达式转换为同一类类型被赋予精确匹配等级，将类类型的表达式转换为该类型的基类被赋予转换等级，尽管在这些情况下会调用构造函数（即用户定义转换函数）。

## 16.3.3.1.3 省略号转换序列 [over.ics.ellipsis]

当函数调用中的实参与被调用函数的省略号参数规范匹配时，会发生省略号转换序列（参见 8.2.2）。

## 16.3.3.1.4 引用绑定 [over.ics.ref]

当引用类型的参数直接绑定（11.6.3）到实参表达式时，隐式转换序列是恒等转换，除非实参表达式的类型是参数类型的派生类，在这种情况下，隐式转换序列是派生到基类的转换（16.3.3.1）。[示例：

```cpp
struct A {};
struct B : public A {};
int f(A&);
int f(B&);
int f(B&&);
int i = f(b);   // calls f(B&), an exact match, rather than f(A&), a conversion
```
— 示例结束] 如果参数直接绑定到对实参表达式应用转换函数的结果，则隐式转换序列是用户定义转换序列（16.3.3.1.2），第二个标准转换序列要么是恒等转换，要么是，如果转换函数返回的实体类型是参数类型的派生类，则是派生到基类的转换。

当引用类型的参数不直接绑定到实参表达式时，转换序列是根据 16.3.3.1 将实参表达式转换为引用类型所需的转换序列。从概念上讲，此转换序列对应于使用实参表达式对引用类型的临时对象进行副本初始化。顶层 cv 限定的任何差异都由初始化本身包含，不构成转换。

除了隐式对象参数（参见 16.3.1）之外，如果标准转换序列需要将非非易失性 const 类型引用以外的左值引用绑定到右值，或将右值引用绑定到非函数左值以外的左值，则无法形成标准转换序列。[注：这意味着，例如，如果候选函数具有非 const 左值引用参数（隐式对象参数除外），而相应的实参需要创建临时对象来初始化左值引用（参见 11.6.3），则该候选函数不能是可行函数。—— 结束注]

然而，基于引用和实参类型以外的因素对将引用绑定到特定实参的其他限制不影响标准转换序列的形成。[示例：即使相应的实参是 int 位字段，具有“左值引用到 int”参数的函数也可以是可行候选函数。隐式转换序列的形成将 int 位字段视为 int 左值，并与参数找到精确匹配。如果函数被重载解析选中，调用仍然会因禁止将非 const 左值引用绑定到位字段（11.6.3）而格式错误。—— 结束示例]

## 16.3.3.1.5 列表初始化序列

- 1 当实参是初始化器列表（11.6.4）时，它不是表达式，并且将其转换为参数类型时适用特殊规则。

- 2 如果参数类型是聚合类 X，且初始化器列表有一个类型为 cv U 的单个元素，其中 U 是 X 或从 X 派生的类，则隐式转换序列是将该元素转换为参数类型所需的转换序列。

- 3 否则，如果参数类型是字符数组[133]，且初始化器列表有一个适当类型的字符串字面量（11.6.2）作为单个元素，则隐式转换序列是恒等转换。

- 4 否则，如果参数类型是 std::initializer_list<X> 且初始化器列表的所有元素都可以隐式转换为 X，则隐式转换序列是将列表中的元素转换为 X 所需的最差转换，或者如果初始化器列表没有元素，则是恒等转换。即使在调用初始化器列表构造函数的上下文中，此转换也可以是用户定义转换。[示例：

```cpp
void f(std::initializer_list<int>);
f({ }); // OK: (initializer_list<int>) identity conversion
f({ 1,2,3 }); // OK: (initializer_list<int>) identity conversion
f({ 'a','b' }); // OK: (initializer_list<int>) integral promotion
f({ 1.0 }); // error: narrowing
```

```cpp
struct A {
  A(std::initializer_list<double>); // #1
  A(std::initializer_list<complex<double>>); // #2
  A(std::initializer_list<std::string>); // #3
};
A a { 1.0,2.0 }; // OK, uses #1
void g(A);
g({ "foo", "bar" }); // OK, uses #3
typedef int IA3;
void h(const IA3&);
h({ 1, 2, 3 }); // OK: identity conversion
```

— 示例结束]

- 5 否则，如果参数类型是“N 个 X 的数组”，且数组中每个元素都存在从初始化器列表中对应元素（如果没有这样的元素，则从 {}）的隐式转换序列，则隐式转换序列是最差的此类隐式转换序列。

- 6 否则，如果参数是非聚合类 X，且根据 16.3.1.7 的重载解析选择 X 的单个最佳构造函数 C 来执行从实参初始化器列表初始化类型为 X 的对象：

- (6.1) — 如果 C 不是初始化器列表构造函数，且初始化器列表有一个类型为 cv U 的单个元素，其中 U 是 X 或从 X 派生的类，则如果 U 是 X，隐式转换序列具有精确匹配等级，如果 U 从 X 派生，则具有转换等级。

- (6.2) — 否则，隐式转换序列是用户定义转换序列，其第二个标准转换序列是恒等转换。

如果多个构造函数均可行但没有一个比其他更好，则隐式转换序列是歧义转换序列。除 16.3.3.1 中注明的情况外，允许使用用户定义转换将初始化器列表元素转换为构造函数参数类型。[示例：

```cpp
struct A {
  std::initializer_list<int>;
};
```

133) 由于不存在数组类型的参数，这只会作为引用参数的引用类型出现。

```cpp
};
void f(A);
f( {'a', 'b'} ); // OK: f(A(std::initializer_list<int>)) user-defined conversion

struct B {
    B(int, double);
};
void g(B);
g( {'a', 'b'} ); // OK: g(B(int, double)) user-defined conversion
g( {1.0, 1.0} ); // error: narrowing

void f(B);
f( {'a', 'b'} ); // error: ambiguous f(A) or f(B)

struct C {
    C(std::string);
};
void h(C);
h({"foo"}); // OK: h(C(std::string("foo")))

struct D {
    D(A, C);
};
void i(D);
i({ {1, 2}, {"bar"} }); // OK: i(D(A(std::initializer_list<int>{1,2}), C(std::string("bar"))))
— end example]
```

- 7 否则，如果参数具有聚合类型，且可以根据聚合初始化规则（11.6.1）从初始化器列表进行初始化，则隐式转换序列是用户定义转换序列，其第二个标准转换序列是恒等转换。[示例：

```cpp
struct A {
    int m1;
    double m2;
};

void f(A);
f( {'a', 'b'} ); // OK: f(A(int, double)) user-defined conversion
f( {1.0} ); // error: narrowing

— end example]
```

- 8 否则，如果参数是引用，请参见 16.3.3.1.4。[注：本节中的规则将应用于为引用初始化底层临时对象。—— 结束注] [示例：

```cpp
struct A {
    int m1;
    double m2;
};

void f(const A&);
f( {'a', 'b'} ); // OK: f(A(int, double)) user-defined conversion
f( {1.0} ); // error: narrowing

void g(const double &);
g({1}); // same conversion as int to double

— end example]
```

