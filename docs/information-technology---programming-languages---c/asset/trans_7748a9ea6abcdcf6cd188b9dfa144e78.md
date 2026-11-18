

17 如果在带有非类型模板参数的函数模板声明中，非类型模板参数用于函数参数列表中的表达式，并且如果相应的模板实参被推导，则模板实参类型应与模板参数类型完全匹配，但从数组边界推导的模板实参可以是任何整型。144) [示例：

```
template<int i> class A { /* ... */ };
template<short> void f(A<&i>);
void k1()
{
    int n;
    A<1> a;       // error: deduction fails for conversion from int to short
    f<(a)>;       // OK
}
```

```
template<const short c> class B { };
template<short> void g(B<&c>);
void k2()
{
    B<1> b;
    g(b);         // OK: cv-qualifiers are ignored on template parameter types
}
```

[示例结束]

18 模板实参可以从函数、函数指针或成员函数指针类型推导。

[示例：

```
template<class T> void f(void(*)(T,int));
template<class T> void foo(T,int);
void g(int,int);
void g(char,int);
void h(int,int,int);
void h(char,int,int);
int m()
{
    f(g);         // error: ambiguous
    f(h);         // OK: void h(char,int) is a unique match
    f(foo);       // error: type deduction fails because foo is a template
}
```

[示例结束]

19 模板参数不能从函数默认参数的类型推导。[示例：

```
template<class T> void f(T = 5, T = 7);
void g()
{
    f(1);         // OK: call f<int>(1,7)
    f();          // error: cannot deduce T
    f<int>();     // OK: call f<int>(5,7)
}
```

[示例结束]

20 与模板模板参数对应的模板实参是从用于函数调用实参列表中的类模板特化的模板实参类型推导的。[示例：

144) 虽然与类型为 bool 的模板参数对应的模板实参可以从数组边界推导，但结果值始终为 true，因为数组边界将非零。

§ 14.8.2.5

```
template <template <class T> class X> struct A {};
template<class T> class X { };
void f(A<X>) {}
template<class T2> struct B { };
A<B> ab;
f(ab); // calls f(A<B>)
```

— [示例结束]

21 [注：涉及参数包（14.5.3）的模板实参推导可以为每个参数包推导零个或多个实参。—— 注 ] [示例：

```
template<class> struct X {};
template<class R, class ... ArgTypes> struct X<R( int, ArgTypes ... )> { };
template<class ... Types> struct Y { };
template<class T, class ... Types> struct Y<T, Types& ... > { };
template<class ... Types> int f(void (*)(Types ...));
void g(int, float);
X<int> x1; // uses primary template
X<int(int, float, double)> x2; // uses partial specialization; ArgTypes contains float, double
X<int(float, int)> x3; // uses primary template
Y<> y1; // uses primary template; Types is empty
Y<int, float&, double&> y2; // uses partial specialization; T is int&, Types contains float, double
Y<int, float, double> y3; // uses primary template; Types contains int, float, double
int fv = f(g); // OK; Types contains int, float
```

— [示例结束]

## 14.8.2.6 从函数声明推导模板实参 [temp.deduct.decl]

1 在其声明符-id 指向函数模板特化的声明中，执行模板实参推导以识别声明所指的特化。具体而言，这适用于显式实例化（14.7.2）、显式特化（14.7.3）和某些友元声明（14.5.4）。这也用于确定函数模板特化的声明是否与定位运算符 new（3.7.4.2、5.3.4）匹配。在所有这些情况下，P 是被视为潜在匹配的函数模板的类型，A 要么是声明中的函数类型，要么是与 5.3.4 中描述的定位运算符 new 匹配的释放函数的类型。推导按 14.8.2.5 中所述进行。

2 如果对于所考虑的函数模板集合，在考虑部分排序（14.5.6.2）后没有匹配项或有多个匹配项，则推导失败，在声明情况下，程序格式错误。

## 14.8.3 重载决议 [temp.over]

1 函数模板可以由同名的（非模板）函数或同名的其他函数模板重载。当对该名称进行调用时（显式调用，或隐式使用运算符表示法），会对每个函数模板执行模板实参推导（14.8.2）和任何显式模板实参的检查（14.3），以找到可用于该函数模板实例化可用调用参数调用的函数模板特化的模板实参值（如果有）。对于每个函数模板，如果参数推导和检查成功，则使用模板实参（推导和/或显式）来合成单个函数模板特化的声明，并将其添加到用于重载决议的候选函数集合中。如果对于给定的函数模板，参数推导失败，则不会将此类函数添加到该模板的候选函数集合中。候选函数的完整集合包括所有合成的声明和所有同名的非模板重载函数。合成的声明在重载决议的其余部分中被视为任何其他函数，除非在 13.3.3 中另有明确说明。

[示例：

```
template<class T> T max(T a, T b) { return a>b?a:b; }

void f(int a, int b, char c, char d) {
    int m1 = max(a,b);        // max(int a, int b)
    char m2 = max(c,d);       // max(char a, char b)
    int m3 = max(a,c);        // error: cannot generate max(int,char)
}
```

- 2 向上述示例中添加非模板函数

```
int max(int,int);
```

将解决第三个调用，通过提供一个可用于 max(a,c) 的函数，在对 c 使用 char 到 int 的标准转换之后。

- 3 以下示例涉及模板实参推导中涉及的函数参数上的转换：

```
template<class T> struct B { /* ... */ };
template<class T> struct D : public B<T> { /* ... */ };
template<class T> void f(B<T>&);   /* ... */

void g(B<int>& bi, D<int>& di) {
    f(bi);        // f(B<int>&)
    f(di);        // f((B<int>&)di)
}
```

- 4 以下示例涉及未参与模板参数推导的函数参数上的转换：

```
template<class T> void f(T*, int);   // #1
template<class T> void f(T,char);    // #2

void h(int* pi, int i, char c) {
    f(pi,i);        // #1: f<int*>(pi,i)
    f(pi,c);        // #2: f<int*>(pi,c)

    f(i,c);         // #2: f<int>(i,c);
    f(i,i);         // #2: f<int>(i,char(i))
}
```

— [示例结束]

- 5 只需要函数模板特化的签名即可将特化加入候选函数集合。因此，只需要函数模板声明即可解决以模板特化为候选项的调用。[示例：

```
template<class T> void f(T);        // declaration
void g() {
  f("Annemarie");                   // call of f<const char*>
}
```

6 即使在调用点时模板 f 仅被声明而未定义，对 f 的调用也是格式正确的。除非在某个翻译单元中存在 f<const char*> 的特化（无论是隐式生成还是显式生成），否则程序将格式错误。—— [示例结束]

145) 函数模板特化的参数不包含模板参数类型。允许对推导参数进行的转换集合是有限的，因为参数推导过程生成的函数模板具有参数，这些参数既不与调用参数完全匹配，也不以仅可通过允许的有限转换来弥补的方式不同。未推导参数允许完整的转换范围。还要注意，13.3.3 规定，如果两个函数在重载匹配中否则都是同样好的候选项，则非模板函数将优先于模板特化。

§ 14.8.3

