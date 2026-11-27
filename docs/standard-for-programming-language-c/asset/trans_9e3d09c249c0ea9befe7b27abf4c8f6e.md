

```cpp
template<class T> void foo(T,int);
void g(int,int);
void g(char,int);

void h(int,int,int);
void h(char,int,int);
int n() {
    f(g);     // error: ambiguous
    f(h);    // OK: void h(char,int) is a unique match
    f(foo);   // error: type deduction fails because foo is a template
}
```

- 20. 模板类型形参不能从函数默认参数的类型中推导。[ 示例：
```cpp
template <class T> void f(T = 5, T = 7);
void g() {
    f();      // OK: call f<int>(1,7)
    f(1);     // error: cannot deduce T
    f<int>(); // OK: call f<int>(5,7)
}
```
— 示例结束]

- 21. 与模板模板形参对应的模板实参是从用于函数调用实参列表中的类模板特化的模板实参的类型中推导的。[ 示例：
```cpp
template <template <class T> class X> struct A { };
template <class T> class Y { void f(int) { } }
template <class T2> struct B { };
A<B> ab;
f(ab);        // calls f(A<B>)
```
— 示例结束]

- 22. [ 注：涉及参数包（14.5.3）的模板实参推导可以为每个参数包推导零个或多个实参。— 注结束 ] [ 示例：
```cpp
template<class> struct X { };
template<class R, class ... ArgTypes> struct R<R(int, ArgTypes ...)> { };
template<class ... Types> struct Y { };
template<class T, class ... Types> struct Y<T, Types& ... > { };

template<class ... Types> int f(void (*)(Types ...));
void g(int, float);

K<int> x1;        // uses primary template
K<int, float, double> x2; // uses partial specialization; ArgTypes contains float, double
K<int>(float, int)> x3;   // uses primary template
Y<> y1;            // uses primary template; Types is empty
Y<int, float&, double&> y2; // uses partial specialization; T is int, Types contains float, double
Y<int, float, double> y3;   // uses primary template; Types contains int, float, double
int fv = f(g);    // OK, Types contains int, float
```
— 示例结束]

## 14.8.2.6 从函数声明推导模板实参 [temp.deduct.decl]

- 1. 在其声明符-id 指向函数模板特化的声明中，执行模板实参推导以识别声明所指的特化。具体而言，这适用于显式实例化（14.7.2）、显式特化（14.7.3）以及某些友元声明（14.5.4）。这也用于确定释放函数模板特化是否与定位运算符 new（3.7.4.2，5.3.4）匹配。在所有这些情况下，P 是被视为潜在匹配的函数模板的类型，A 是声明中的函数类型或与定位运算符 new 匹配的释放函数的类型（如 5.3.4 所述）。推导按 14.8.2.5 中所述进行。

- 2. 如果对于所考虑的函数模板集，在考虑部分排序（14.5.6.2）后既没有匹配项又有多个匹配项，则推导失败，并且在声明情况下，程序格式错误。

## 14.8.3 重载决议 [temp.over]

- 1. 函数模板可以由同名的（非模板）函数或同名的其他函数模板重载。当以该名称写出调用时（显式地，或隐式地使用运算符表示法），会对每个函数模板执行模板实参推导（14.8.2）和任何显式模板实参（14.3）的检查，以找到可用于该函数模板以实例化可用调用参数调用的函数模板特化的模板实参值（如果有）。对于每个函数模板，如果参数推导和检查成功，则使用模板实参（推导和/或显式）来合成单个函数模板特化的声明，并将其添加到用于重载决议的候选函数集中。如果对于给定的函数模板，参数推导失败或合成的函数模板特化将格式错误，则不会将此类函数添加到该模板的候选函数集中。完整的候选函数集包括所有合成的声明和所有同名的非模板重载函数。合成的声明在重载决议的其余部分中被视为任何其他函数，除非在 13.3.3 中另有明确说明。143

- 2. [ 示例：
```cpp
template<class T> T max(T a, T b) { return a>b?a:b; }
void f(int a, int b, char c, char d) {
int m1 = max(a,b); // max(int a, int b)
char m2 = max(c,d); // max(char a, char b)
int m3 = max(a,c); // error: cannot generate max(int,char)
}
```
向上述示例添加非模板函数
```cpp
int max(int,int);
```
将解决第三个调用，通过提供一个可用于 max(a,c) 的函数，在对 c 使用 char 到 int 的标准转换后。— 示例结束]

- 3. [ 示例：以下是一个涉及模板实参推导中函数参数转换的示例：
```cpp
template<class T> struct B { /* ... */ };
template<class T> struct D : public B<T> { /* ... */ };
template<class T> void f(B<T>b);
void g(B<int>& bi, D<int>& di) {
f(bi); // f(bi)
f(di); // f((B<int>))di
}
```
— 示例结束]

143) 函数模板特化的参数不包含模板参数类型。对推导参数允许的转换集是有限的，因为参数推导过程生成的函数模板的参数要么与调用参数完全匹配，要么仅以可通过允许的有限转换弥补的方式不同。未推导的参数允许完整的转换范围。还要注意，13.3.3 规定，如果两个函数在重载匹配中否则都是同样好的候选项，则非模板函数优先于模板特化。

- 4. [ 示例：以下是一个涉及未参与 *模板参数* 推导的函数参数转换的示例：
```cpp
template<class T> void f(T*, int); // #1
template<class T> void f(T, char); // #2

void h(int* pi, int i, char c) {
  f(pi, i); // #1: f<int*>(pi, i)
  f(pi, c); // #2: f<int*>(pi, c)

  f(1, c); // #2: f<int*>(1, c);
  f(1, 1); // #2: f<int>(i, char(i))
}
```
— 示例结束]

- 5. 只需函数模板特化的签名即可将特化加入候选函数集。因此，只需函数模板声明即可解析模板特化为候选项的调用。[ 示例：
```cpp
template<class T> void f(T); // declaration

void g() {
  f("Annemarie"); // call of f<const char*>
}
```
即使模板 f 在调用点仅被声明而未定义，对 f 的调用也是格式正确的。除非在某个翻译单元中存在 f<const char*> 的特化（无论是隐式还是显式生成），否则程序将格式错误。— 示例结束]

## 14.9 推导指南 [temp.deduct.guide]

- 1. 当 *模板名称* 作为推导类类型的类型说明符出现（7.1.7.5）时，使用推导指南。推导指南不会通过名称查找找到。相反，在执行类模板实参推导（13.3.1.8）时，会考虑为类模板声明的任何推导指南。

```
deduction-guide:
  explicit-opt template-name ( parameter-declaration-clause ) -> simple-template-id ;
```

- 2. [ 示例：
```cpp
template<class T, class D = int>
struct S {
  T data;
};
template<class U>
S(U) -> S<typename U::type>;

struct A {
  using type = short;
  operator type();
};
S x(A()); // x is of type S<short, int>
```
— 示例结束]

- 3. 函数声明（8.3.5）中适用的相同限制也适用于推导指南的参数声明子句。简单模板-id 应命名类模板特化。模板名称应与简单模板-id 的模板名称相同标识符。推导指南应在与相应类模板相同的作用域中声明。

