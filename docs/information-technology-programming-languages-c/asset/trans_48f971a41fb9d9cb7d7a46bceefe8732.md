

```
template<class T1, class T2> class S<T1, const T2&> { }; // #3
S<int, const int&> s; // both #2 and #3 match; #3 is more specialized
template<class T, class... U> struct A { }; // #1
template<class T1, class T2, class... U> struct A<T1, T2, U...> { }; // #2
template<class T1, class T2> struct A<T1, T2> { }; // #3
template struct A<int, int>; // selects #2
— end example]
```

10 同样，如果 P 具有包含 (T) 的形式，则 P 的相应参数类型列表（11.3.5）的每个参数类型 P_i 都与 A 的相应参数类型列表的相应参数类型 A_i 进行比较。如果 P 和 A 是函数类型，源自获取函数模板地址（17.8.2.2）时的推导或从函数声明（17.8.2.6）推导模板实参，则 P_i 和 A_i 分别是 P 和 A 的顶层参数类型列表的参数。如果 P_i 是转发引用（17.8.2.1）且 A_i 是左值引用，则会调整 P_i，在这种情况下，P_i 的类型将更改为模板参数类型（即，T&& 更改为简单的 T）。[注：结果是，当 P_i 为 T&& 且 A_i 为 X& 时，调整后的 P_i 将为 T，导致 T 被推导为 X。—— 结束注] [示例：

```
template <class T> void f(T&&); // #1
template <> void f(int&) { } // #2
void g(int i)
{
    f(i); // calls f<int&>(int&), i.e., #1
    f(0); // calls f<int>(int&&), i.e., #2
}
— end example]
```

如果与 P_i 对应的参数声明是函数参数包，则其声明符-id 的类型将与 A 的参数类型列表中每个剩余参数类型进行比较。每次比较都会为函数参数包展开的模板参数包中的后续位置推导模板实参。在部分排序（17.8.2.4）期间，如果 A_i 原本是函数参数包：

- (10.1) — 如果 P 不包含与 A_i 对应的函数参数类型，则忽略 A_i；
- (10.2) — 否则，如果 P_i 不是函数参数包，则模板实参推导失败。

[示例：
```
template<class T, class... U> void f(T*, U...); { } // #1
template<class T> void f(T) { } // #2
template void f(int*); // selects #1
```
— 结束示例]

11 这些形式可以像 T 一样用于进一步组合类型。[示例：
`X<int> (*)(char[6])`
的形式为
`template-name<> (*) (type-id)`
这是
`type (*) (T)`
的一个变体，其中 type 为 `X<int>`，`T` 为 `char[6]`。—— 结束示例]

12 模板实参无法从涉及上述结构之外的构造的函数实参中推导。

13 当声明为依赖类型的非类型模板参数 P 对应的实参值从表达式中推导时，P 的类型中的模板参数将从该值的类型中推导。[示例：

```
template<long> struct A { };

template<typename T> struct C;
template<typename T, T n> struct C<&n> {
    using Q = T;
};
```

```
using R = long;        // OK; T was deduced to long from the
                       // template argument value in the type C<&>
using R = C<42>::Q;    // OK; T was deduced to long from the type C<&>
```

— 结束示例] 类型 T[N] 中的 N 的类型是 std::size_t。[示例：

```
template<typename T> struct S;

template<typename T, T n> struct S<int[n]> {
    using Q = T;
};
```

```
using V = decltype(sizeof 0);
using V = S<int[42]>::Q;    // OK; T was deduced to std::size_t from the type int[42]
```

— 结束示例]

14 [示例：
```
template<class T, T i> void f(int (ka)[i]);
int v[10];
void g() {
  f(v);        // OK: T is std::size_t
}
```
— 结束示例]

15 [注：除引用和指针类型外，主数组边界不是函数参数类型的一部分，也无法从实参中推导：
```
template<int i> void f1(int a[10][i]);
template<int i> void f2(int a[i][20]);
template<int i> void f3(int (aa)[i][20]);
void g() {
  int v[10][20];
  f1(v);        // OK: i deduced to be 20
  f1<20>(v);    // OK
  f2(v);        // error: cannot deduce template-argument i
  f2<10>(v);    // OK
  f3(v);        // OK: i deduced to be 10
}
```
— 结束注]

16 [注：如果在带有非类型模板参数的函数模板声明中，非类型模板参数用于函数参数列表中的子表达式，则该表达式是上述规定的非推导上下文。[示例：
```
template <int i> class A { /* ... */ };
template <int i> void g(A<i+1>);
template <int i> void f(A<i+1>, A<i+1>);
```

```
void k() {
  A<> a1;
  A<> a2;
  g(a1);        // error: deduction fails for expression i+1
  g<>(a1);      // OK
  f(a1, a2);    // OK
}
```
— 结束示例] — 结束注]

17 [注：如果模板参数仅用于非推导上下文，则它们不参与模板实参推导。例如，

```
template<int i, typename T>
  T deduce(typename A<T>::i::X x,   // T is not deduced here
           T t,                     // but T is deduced here
           typename B<>::Y y);      // i is not deduced here
A<> a;
B<77> b;
int x = deduce<77>(a.m, 62, b.ym);
// T is deduced to be int, a.m must be convertible to A<int>::X
// i is explicitly specified to be 77, b.ym must be convertible to B<77>::Y
```
— 结束注]

18 如果 P 具有包含 <i> 的形式，且 i 的类型与封闭 simple-template-id 所命名的模板的相应模板参数的类型不同，则推导失败。如果 P 具有包含 [i] 的形式，且 i 的类型不是整型，则推导失败。142 [示例：

```
template<int I> class A { /* ... */ };
template<short s> void f(A);
void k1() {
  A<> a;
  f(a);        // error: deduction fails for conversion from int to short
  f<1>(a);     // OK
}
```

```
template<const short cs> class B { };
template<short s> void g(B);
void k2() {
  B<> b;
  g(b);        // OK: cv-qualifiers are ignored on template parameter types
}
```
— 结束示例]

19 模板实参可以从函数、指向函数的指针或指向成员函数的指针类型中推导。

142) 虽然类型为 bool 的模板参数对应的模板实参可能从数组边界推导，但结果值始终为 true，因为数组边界将非零。

[示例：

```
template<class T> void f(void(*(T,int)));
template<class T> void foo(T,int);
void g(int,int);
void g(char,int);
void h(int,int,int);
void h(char,int);
int m() {
  f(g);   // error: ambiguous
  f(&h);   // OK: void h(char,int) is a unique match
  f(&foo); // error: type deduction fails because foo is a template
}
```

20 模板类型参数无法从函数默认实参的类型中推导。[示例：

```
template <class T> void f(T = 5, T = 7);
void g() {
  f();       // OK: f<int>(5,7)
  f();       // error: cannot deduce T
  f<int>();  // OK: call f<int>(5,7)
}
```

21 模板模板参数对应的模板实参是从函数调用实参列表中使用的类模板特化的模板实参的类型推导的。[示例：

```
template <template <class T> class X> struct A { };
template <template <class T> class X> void f(A<X> ) { }
template <class T> struct B { };
A<B> ab;
f(ab);   // calls f(A<B>)
```

22 [注：涉及参数包（17.5.3）的模板实参推导可以为每个参数包推导零个或多个实参。—— 结束注] [示例：

```
template <class> struct X { };
template <class R, class ... ArgTypes> struct X<R(int, ArgTypes ...)> { };
template <class ... Types> struct Y { };
template <class T, class ... Types> struct Y<T, Types& ... > { };

template <class ... Types> int f(void (*)(Types ...));
void g(int, float);

X<int> x1;        // uses primary template
X<int, float, double> x2; // uses partial specialization; ArgTypes contains float, double
X<int(float, int)> x3;    // uses primary template
Y<> y1;           // uses primary template; Types is empty
Y<int, float, double&> y2; // uses partial specialization; T is int&, Types contains float, double
Y<int, float, double> y3; // uses partial specialization; Types contains int, float, double
int fv = f(g);    // OK: Types contains int, float
```

## 17.8.2.6 从函数声明推导模板实参 [temp.deduct.decl]

1 在声明的声明符-id 指向函数模板特化的情况下，执行模板实参推导以识别声明所指的特化。具体而言，这适用于显式实例化（17.7.2）、显式特化（17.7.3）和某些友元声明（17.5.4）。这也用于确定函数模板特化的声明是否与配置 operator new（6.7.4.2, 8.3.4）匹配。在所有这些情况下，P 是被视为潜在匹配的函数模板的类型，A 要么是声明中的函数类型，要么是与 8.3.4 中描述的配置 operator new 匹配的释放函数的类型。推导按以下方式进行

