

```
typedef int N;
};
struct D {
typedef int TT;
};

int main() {
// Deduction fails in each of these cases:
f<>(0); // A does not contain a member Y
f<B>(0); // The Y member of B is not a type
g<>(0); // The N member of G is not a non-type
h<D>(0); // The TT member of D is not a template
}
— end example]
```

- (8.5) — 尝试创建指向引用类型的指针。
- (8.6) — 尝试创建指向 void 的引用。
- (8.7) — 当 T 不是类类型时，尝试创建“指向 T 成员的指针”。[ 示例：
```
template <class T> int f(int T::*);
int i = f<int>(0);
```
— 示例结束]
- (8.8) — 尝试为非类型模板参数提供无效类型。[ 示例：
```
template <class T, T> struct S {};
template <class T> int f(S<T, T>*);
struct X {};
int x = f<X>(0);
```
— 示例结束]
- (8.9) — 尝试在模板实参表达式或用于函数声明的表达式中执行无效转换。[ 示例：
```
template <class T, T> int f(int);
int i2 = f<int,1>(0); // can't conv 1 to int*
```
— 示例结束]
- (8.10) — 尝试创建一个函数类型，其中参数的类型为 void，或返回类型为函数类型或数组类型。
- (8.11) — 尝试创建一个函数类型，其中参数类型或返回类型为抽象类类型（13.4）。
— 注结束]

9 [ 示例：在以下示例中，假设 signed char 无法表示值 1000，则需要进行缩窄转换（11.6.4）才能将类型为 int 的模板实参转换为 signed char，因此对第二个模板（17.3.2）的替换失败。
```
template <int> int f(int);
template <signed char> int f(int);
int i1 = f<1000>(0); // OK
int i2 = f<1'0>(0); // ambiguous; not narrowing
```
— 示例结束]

## 17.8.2.1 从函数调用解码模板实参 [temp.deduct.call]

模板实参推导是通过比较每个包含参与模板实参推导的模板参数的函数模板参数类型（称其为 P）与调用中对应实参的类型（称其为 A）来完成的，具体如下所述。如果从 P 中删除引用和 cv-限定符后得到 std::initializer_list<P'> 或 P'[N]（对于某些 P' 和 N），且实参为非空初始化器列表（11.6.4），则改为对初始化器列表中的每个元素执行推导，将 P' 作为函数模板参数类型，将初始化器元素作为其实参；在 P'[N] 的情况下，如果 N 是非类型模板参数，则从初始化器列表的长度推导 N。否则，初始化器列表实参会导致该参数被视为非推导上下文（17.8.2.5）。[ 示例：

```
template<class T> void f(std::initializer_list<T>);
f({1,2,3}); // T deduced to int
f({"a","asdf"}); // error: T deduced to both int and const char*
template<class T> void g(T);
g({1,2,3}); // error: no argument deduced for T
template<class T, int N> void h(T const (&)[N]);
h({1,2,3}); // T deduced to int, N deduced to 3
template<class T> void j(T const(&)[3]);
j({42}); // T deduced to int, array bound not considered
struct Aggr { int i; int j; };
template<int N> void k(Aggr const(&)[N]);
k({1,2,3}); // error: deduction fails, no conversion from int to Aggr
k({{1},{2},{3}}); // OK, N deduced to 3
template<int N, int N2> void m(int const(&)[N][N2]);
m({1,(2),{3},{4}}); // N and N both deduced to 2
```
— 示例结束] 对于出现在参数声明列表末尾的函数参数包，对调用中的每个剩余实参执行推导，将函数参数包的声明符-id 的类型 P 作为对应的函数模板参数类型。每次推导都会为由函数参数包展开的模板参数包中的后续位置推导模板实参。当函数参数包出现在非推导上下文（17.8.2.5）中时，该参数包的类型永远不会被推导。[ 示例：

```
template<class ... Types> void f(Types& ...);
template<class T1, class ... Types> void g(T1, Types ...);
template<class T1, class ... Types> void g1(Types ... , T1);
void h(int x, float& y) {
  const int z = x;
  f(x, y, z); // Types is deduced to int, float, const int
  g(x, y, z); // T1 is deduced to int; Types is deduced to float, int
  g1(x, y, z); // error: Types is not deduced
  g1<int, int, int>(x, y, z); // OK, no deduction occurs
}
```
— 示例结束]

2 如果 P 不是引用类型：

- (2.1) — 如果 A 是数组类型，则使用由数组到指针的标准转换（7.2）生成的指针类型代替 A 进行类型推导；否则，
- (2.2) — 如果 A 是函数类型，则使用由函数到指针的标准转换（7.3）生成的指针类型代替 A 进行类型推导；否则，
- (2.3) — 如果 A 是 cv-限定类型，则在类型推导时忽略 A 的类型的顶层 cv-限定符。

3 如果 P 是 cv-限定类型，则在类型推导时忽略 P 的类型的顶层 cv-限定符。如果 P 是引用类型，则使用 P 所引用的类型进行类型推导。[ 示例：

```
template <class T> int f(const T&);
int n1 = f(5);        // calls f<int>(const int&)
const int i = 0;
int n2 = f(i);        // calls f<int>(const int&)
template <class T> int g(volatile T&);
int n3 = g(i);        // calls g<const int>(const volatile int&)
```
— 示例结束] 转发引用是指向 cv-非限定模板参数的右值引用，该模板参数不代表类模板的模板参数（在类模板实参推导期间（16.3.1.8））。如果 P 是转发引用且实参是左值，则使用类型“左值引用到 A”代替 A 进行类型推导。[ 示例：

```
template <class T> int f(T&& heisenreference);
template <class T> int g(const T&&);
int i;
int n1 = f(i);        // calls f<int&>(int&)
int n2 = f(0);        // calls f<int>(int&&)
int n3 = g(i);        // error: would call g<int>(const int&&), which
                      // would bind an rvalue reference to an lvalue
template <class T> struct A {
  template <class U>
  A(T&&, U&&, int*);   // #1: T&& is not a forwarding reference.
                       //      U&& is a forwarding reference.
  A(T&&, int*);        // #2
};
template <class T> A(T&&, int*) -> A<T>;   // #3: T&& is a forwarding reference.
int *ip;
A a1(0, ip);          // error: cannot deduce from #1
A a0(0, 0, ip);       // uses #1 to deduce A<int> and #1 to initialize
A a2(0, ip);          // uses #3 to deduce A<int&> and #2 to initialize
— 示例结束]

4 一般来说，推导过程试图找到模板实参值，使得推导出的 A 与 A 相同（在对类型 A 按上述方式转换后）。但是，有三种情况允许存在差异：

- (4.1) — 如果原始 P 是引用类型，则推导出的 A（即引用所引用的类型）可以比转换后的 A 具有更多的 cv-限定。
- (4.2) — 转换后的 A 可以是另一种指针或指向成员的类型，该类型可以通过函数指针转换（7.13）和/或限定符转换（7.5）转换为推导出的 A。
- (4.3) — 如果 P 是类且 P 具有 simple-template-id 形式，则转换后的 A 可以是推导出的 A 的派生类。同样，如果 P 是指向 simple-template-id 形式的类的指针，则转换后的 A 可以是指向推导出的 A 所指向的派生类的指针。

5 仅当类型推导否则会失败时，才会考虑这些替代方案。如果它们产生多个可能的推导出的 A，则类型推导失败。[ 注：如果模板参数未用于函数模板的任何函数参数，或仅用于非推导上下文，则其对应的模板实参无法从函数调用中推导，并且必须显式指定模板实参。— 注结束]

6 当 P 是函数类型、函数指针类型或指向成员函数的类型时：

- (6.1) — 如果实参是包含一个或多个函数模板的重载集，则该参数被视为非推导上下文。
- (6.2) — 如果实参是重载集（不包含函数模板），则尝试使用集合中的每个成员进行试探性实参推导。如果仅对重载集中的一个成员推导成功，则该成员用作推导的实参值。如果对重载集中的多个成员推导成功，则该参数被视为非推导上下文。

7 [ 示例：
// 重载集中只有一个函数与调用匹配，因此函数参数是推导上下文。
template <class T> int f(T (*p)(T));
int g(int);
int g(char);
int i = f(g); // calls f(int (*)(int))
— 示例结束]

8 [ 示例：
// 歧义推导导致第二个函数参数成为非推导上下文。
template <class T> int f(T, T (*p)(T));
int g(int);
char g(char);
int i = f(1, g); // calls f(int, int (*)(int))
— 示例结束]

9 [ 示例：
// 重载集包含模板，导致第二个函数参数成为非推导上下文。
template <class T> int f(T, T (*p)(T));
char g(char);
template <class T> T g(T);
int i = f(1, g); // calls f(int, int (*)(int))
— 示例结束]

10 如果对所有包含参与模板实参推导的模板参数的参数推导均成功，并且所有模板实参均已显式指定、推导或从默认模板实参获得，然后将剩余参数与对应实参进行比较。对于每个在替换任何显式指定的模板实参之前类型为非推导的剩余参数 P，如果对应实参 A 不能隐式转换为 P，则推导失败。[ 注：在模板实参推导中没有模板参数参与的依赖类型的参数，以及由于替换显式指定的模板实参而变为非依赖的参数，将在重载解决期间进行检查。— 注结束] [ 示例：
template <class T> struct Z {
typedef typename T::xx x;
};
template <class T> typename Z<T>::xx f(void *, T); // #1
template <class T> void f(int, T); // #2
struct A { a };

