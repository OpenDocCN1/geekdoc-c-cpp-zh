
}
— 示例结束]

7 非类型模板形参不得被声明为浮点型、类类型或 void 类型。[示例：
```
template<double> class X; // error
template<double>* pd> class Y; // OK
template<double>& rd> class Z; // OK
```
— 示例结束]

8 类型为“T 的数组”或函数类型 T 的非类型模板形参将被调整为“指向 T 的指针”类型。[示例：
```
template<int* a> struct R { /* ... */ };
template<int b[5]> struct S { /* ... */ };
int p;
R<p>; // OK
S<p>; // OK due to parameter adjustment
int v[5];
R<v>; // OK due to implicit argument conversion
S<v>; // OK due to both adjustment and conversion
```
— 示例结束]

9 默认模板实参是在模板形参中在 = 之后指定的模板实参（17.3）。默认模板实参可以为任何不是模板参数包（17.5.3）的模板形参（类型、非类型、模板）指定。默认模板实参可以在模板声明中指定。不得在类模板成员定义的模板形参列表中指定默认模板实参，该成员定义出现在该成员的类之外。不得在友元类模板声明中指定默认模板实参。如果友元函数模板声明指定了默认模板实参，则该声明应当是定义，并且应当是翻译单元中该函数模板的唯一声明。

10 可用的默认模板实参集是通过以与默认函数实参相同的方式（11.3.6）合并模板所有先前声明中的默认实参获得的。[示例：
```
template<class T1, class T2 = int> class A;
template<class T1 = int, class T2> class A;
is equivalent to
template<class T1 = int, class T2 = int> class A;
```
— 示例结束]

11 如果类模板、变量模板或别名模板的某个模板形参具有默认模板实参，则每个后续模板形参要么应提供默认模板实参，要么应为模板参数包。如果主类模板、主变量模板或别名模板的某个模板形参是模板参数包，则它应为最后一个模板形参。函数模板的模板参数包后面不得跟随另一个模板形参，除非该模板形参可以从函数模板的参数类型列表（11.3.5）中推导，或具有默认实参（17.8.2）。推导指南模板（17.9）的没有默认实参的模板形参应能从推导指南模板的参数类型列表中推导。[示例：
```
template<class T1 = int, class T2> class B; // error
// U can neither be deduced from the parameter-type-list nor specified
template<class... T, class... U> void f() { } // error
template<class... T, class D> void g() { } // error]
```

同一作用域中的模板形参不得由两个不同的声明提供默认实参。[示例：
```
template<class T = int> class X;
template<class T = int> class X { /* ... */ }; // error
```
— 示例结束]

在解析非类型模板形参的默认模板实参时，第一个非嵌套的 > 被视为模板形参列表的结束，而不是大于运算符。[示例：
```
template<int i = 3 > 4 >
class X { /* ... */ }; // syntax error

template<int i = (3 > 4) >
class Y { /* ... */ }; // OK
```
— 示例结束]

模板模板形参的模板形参允许具有默认模板实参。当指定此类默认实参时，它们适用于模板模板形参作用域中的模板模板形参。[示例：
```
template <class T = float> struct B {};
template <class TT = float> class T> struct A {
inline void f();
inline void g();
};
template <class TT> class TT> void A<TT>::f() {
T> t; // error - TT has no default template argument
}
template <template <class TT = char> class T> void A<T>::g() {
T> t; // OK - T<char>
}
```
— 示例结束]

如果模板形参是在其可选标识符之前带有省略号的类型形参，或是声明参数包（11.3.5）的参数声明，则该模板形参是模板参数包（17.5.3）。作为参数声明且其类型包含一个或多个未展开参数包的模板参数包是参数包展开。同样，作为类型形参且其模板形参列表包含一个或多个未展开参数包的模板参数包是参数包展开。作为参数包展开的模板参数包不得展开在同一模板形参列表中声明的参数包。[示例：
```
template <class... Types> class Tuple; // Types is a template type parameter pack
template <class T, int... Dims> struct multi_array; // Dims is a non-type template parameter pack
template <class... T> struct value_holder { // but not a pack expansion
template <T... Values> struct apply {}; // Values is a non-type template parameter pack
}; // and a pack expansion
template <class... T, T... Values> struct static_array; // error: Values expands template type parameter pack T within the same template parameter list
```
— 示例结束]

## 17.2 模板特化的名称

1 模板特化（17.7）可以通过 *模板-id* 来引用：

simple-template-id:
  template-name < template-argument-list_opt >
template-id:
  simple-template-id
  operator-function-id < template-argument-list_opt >
  literal-operator-id < template-argument-list_opt >
template-name:
  identifier
template-argument-list:
  template-argument ... opt
  template-argument-list , template-argument ... opt
template-argument:
  constant-expression
  type-id
  id-expression

> [注：名称查找规则（6.4）用于将名称的使用与模板声明关联；即，将名称识别为 *模板名称*。—— 结束注]

2 要使 *模板名称* 被模板实参显式限定，该名称必须已知指代一个模板。

3 在名称查找（6.4）确定一个名称是 *模板名称*，或者 *运算符函数-id* 或 *字面运算符-id* 指向一组重载函数（其中任何一个成员都是函数模板）之后，如果其后跟随一个 <，则该 < 始终被视为 *模板实参列表* 的分隔符，而绝不被视为小于运算符。在解析 *模板实参列表* 时，第一个非嵌套的 >[136] 被视为结束分隔符，而不是大于运算符。同样，第一个非嵌套的 >> 被视为两个连续但不同的 > 标记，其中第一个被视为 *模板实参列表* 的结束并完成 *模板-id*。[注：此替换规则产生的第二个 > 标记可能终止封闭的 template-id 构造，也可能是不同构造的一部分（例如强制转换）。—— 结束注] [示例：

```
template<int I> class X { /* ... */ };

I > I2 > x1;    // syntax error
X<(1>2) > x2;   // OK

template<class T> class Y { /* ... */ };
Y<X<1>> x3;     // OK, same as Y<X<1> > x3;
Y<X<1>> > x4;   // syntax error
Y<X<(6>1)>> x5; // OK

— 示例结束 ]
```

4 如果关键字 *template* 出现在 *模板实参列表* 或 *decltype 说明符* 之外，则称其在 *限定-id* 中出现在顶层。在 *声明符-id* 的 *限定-id* 中，或由 *类头名称*（第 12 章）或 *枚举头名称*（10.2）形成的 *限定-id* 中，关键字 *template* 不得出现在顶层。在用作 *类型名称说明符*（17.6）、*详细类型说明符*（10.1.7.3）、*使用声明*（10.3.3）或 *类或 decltype*（第 13 章）中的名称的 *限定-id* 中，出现在顶层的可选关键字 *template* 将被忽略。在这些上下文中，< 始终被假定引入 *模板实参列表*。在所有其他上下文中，当为未知特化（17.6.2.1）的成员命名模板特化时，

136 用于封装 *dynamic_cast*、*static_cast*、*reinterpret_cast* 或 *const_cast* 的 *type-id* 的 >，或用于封装后续 *template-id* 的 *template-arguments* 的 >，在本描述目的下被视为嵌套。
