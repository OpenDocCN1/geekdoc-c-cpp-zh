

3 在模板声明、显式特例化或显式实例化中，声明中的初始化声明符列表最多只能包含一个声明符。当此类声明用于声明类模板时，不允许有声明符。

4 模板名称具有链接（3.5）。具有内部链接的模板的特例化（显式或隐式）与其他翻译单元中的所有特例化互不相同。模板、模板显式特例化（14.7.3）和类模板偏特例化不得具有 C 链接。除 "C" 或 "C++" 之外的任何链接规范与这些构造一起使用均为条件支持，语义由实现定义。模板定义应遵守单一定义规则（3.2）。[注：函数模板和类模板成员函数的默认参数在模板实例化（14.5）的目的下被视为定义，并且也必须遵守单一定义规则。——注结束]

5 类模板不得与同一作用域（3.3）中的任何其他模板、类、函数、变量、枚举、枚举常量、命名空间或类型具有相同的名称，但 14.5.5 中规定的情况除外。除函数模板可以由同名的非模板函数（8.3.5）或同名的其他函数模板（14.8.3）重载外，在命名空间作用域或类作用域中声明的模板名称在该作用域内应是唯一的。

6 模板实体是
- (6.1) — 模板，
- (6.2) — 在模板实体中定义（3.1）或创建（12.2）的实体，
- (6.3) — 模板实体的成员，
- (6.4) — 为模板实体的枚举定义的枚举常量，或
- (6.5) — 出现在模板实体声明中的 lambda 表达式（5.1.5）的闭包类型。
[注：在模板实体中定义的局部类、局部变量或友元函数是模板实体。——注结束]

7 函数模板、类模板的成员函数、变量模板或类模板的静态数据成员，应在其被隐式实例化（14.7.1）的每个翻译单元中定义，除非相应的特例化在某个翻译单元中被显式实例化（14.7.2）；无需诊断。

## 14.1 模板参数 [temp.param]

1 模板参数的语法为：
```
template-parameter:
    type-parameter
    parameter-declaration

type-parameter:
    type-parameter-key ...opt identifieropt
    type-parameter-key identifieropt = type-id
    template < template-parameter-list > type-parameter-key ...opt identifieropt
    template < template-parameter-list > type-parameter-key identifieropt = id-expression

type-parameter-key:
    class
    typename
```

> [注：类型参数的 template-parameter-list 后面的 > 标记可能是将 >> 标记替换为两个连续的 > 标记的产物（14.2）。——注结束]

2 在 type-parameter-key 中，class 和 typename 没有语义差异。typename 后跟 unqualified-id 命名一个模板类型参数。typename 后跟 qualified-id 表示非类型参数声明中的类型。形式为 class identifier 的 template-parameter 是一个类型参数。

[示例：
class T { /* ... */ };
int i;
template<class T, T i> void f(T t) {
    T t1 = i;       // template-parameters T and i
    ::T t2 = ::i;     // global namespace members T and i
}
]

在此处，模板 f 具有一个名为 T 的类型参数，而不是一个未命名的非类型模板参数，其类为 T。——示例结束] 在模板参数声明中不得指定存储类。不得在模板参数声明中定义类型。

3 标识符后不跟省略号的类型参数，在模板声明的作用域中将其标识符定义为 typedef-name（如果未用 template 声明）或 template-name（如果用 template 声明）。[注：模板实参可以是类模板或别名模板。例如，

```
template<class T> class myarray { /* ... */ };
template<class K, class V, template<class T> class C = myarray>
class Map {
    C<K> key;
    C<V> value;
};
— 注结束]

4 非类型模板参数应具有以下（可选 cv 限定）类型之一：

- (4.1) — 整型或枚举类型，
- (4.2) — 对象指针或函数指针，
- (4.3) — 对象的左值引用或函数的左值引用，
- (4.4) — 成员指针，
- (4.5) — std::nullptr_t，或
- (4.6) — 包含占位符类型（7.1.7.4）的类型。

5 [注：其他类型由模板实参形式的规则（14.3）明示或隐式禁止。——注结束] 在确定其类型时，忽略模板参数上的顶层 cv 限定符。

6 非类型非引用模板参数是一个 prvalue。不得对其赋值或以任何其他方式更改其值。非类型非引用模板参数不能取地址。当非类型非引用模板参数用作引用的初始化器时，始终使用临时量。[示例：

```
template<const X& x, int i> void f() {
    i++;          // error: change of template-parameter value
    &x;           // OK
    &i;           // error: address of non-reference template-parameter
    int& ri = i;  // error: non-const reference bound to temporary
    const int& cri = i; // OK: const reference bound to temporary
}
— 示例结束]

135) 由于模板模板参数和模板模板实参出于描述目的被视为类型，因此术语非类型参数和非类型实参用于指代非类型、非模板参数和实参。

7 非类型模板参数不得声明为浮点型、类类型或 void 类型。[ 示例：

```
template<double> class X; // error

template<double* pd> class Y; // OK

template<double& rd> class Z; // OK
```
— 示例结束]

8 类型为“T 的数组”或函数类型 T 的非类型模板参数将被调整为“指向 T 的指针”。[ 示例：

```
template<int* a> struct R { /* ... */ };

template<int b[5]> struct S { /* ... */ };

int p;
R<p>; // OK
S<p>; // OK due to parameter adjustment
int v[5]; // OK due to implicit argument conversion
R<v> y; // OK due to both adjustment and conversion
S<v> z;
```
— 示例结束]

9 默认模板实参是在模板参数中 = 之后指定的模板实参（14.3）。默认模板实参可以为任何不是模板参数包（14.5.3）的模板参数（类型、非类型、模板）指定。默认模板实参可以在模板声明中指定。不得在类模板成员定义的模板参数列表中指定默认模板实参，该定义出现在成员的类之外。不得在友元类模板声明中指定默认模板实参。如果友元函数模板声明指定了默认模板实参，则该声明应为定义，并且应是翻译单元中该函数模板的唯一声明。

10 可用的默认模板实参集是通过合并模板所有先前声明中的默认参数获得的，方式与默认函数参数相同（8.3.6）。[ 示例：

```
template<class T1, class T2 = int> class A;

template<class T1 = int, class T2> class A;

等价于

template<class T1 = int, class T2 = int> class A;
```
— 示例结束]

11 如果类模板、变量模板或别名模板的模板参数具有默认模板实参，则每个后续模板参数应提供默认模板实参或为模板参数包。如果主类模板、主变量模板或别名模板的模板参数是模板参数包，则它应是最后一个模板参数。函数模板的模板参数包后不得跟随另一个模板参数，除非该模板参数可以从函数模板的参数类型列表（8.3.5）中推导或具有默认参数（14.8.2）。推导指南模板（14.9）的没有默认参数的模板参数应能从推导指南模板的参数类型列表中推导。[ 示例：

```
template<class T1 = int, class T2> class B; // error

// U can be neither deduced from the parameter-type-list nor specified
template<class... T, class U> void f(T) { } // error
template<class... T, class U> void g() { } // error
```

