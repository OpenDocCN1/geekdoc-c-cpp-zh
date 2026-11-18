

在 17.8.2.5 中描述。

2 对于所考虑的函数模板集，在考虑部分排序后（17.5.6.2），如果没有匹配项或有多个匹配项，则推导失败，并且在声明情况下，程序格式不正确。

### 17.8.3 重载决议 [temp.over]

1 函数模板可以由同名的（非模板）函数或同名的其他函数模板重载。当以该名称写出调用时（显式地，或隐式地使用运算符表示法），会对每个函数模板执行模板参数推导（17.8.2）和任何显式模板参数的检查（17.3），以找到可用于该函数模板以实例化可用调用参数调用的函数模板特化的模板参数值（如果有）。对于每个函数模板，如果参数推导和检查成功，则使用模板参数（推导和/或显式）来合成单个函数模板特化的声明，并将其添加到用于重载决议的候选函数集中。如果对于给定的函数模板，参数推导失败或合成的函数模板特化将格式不正确，则不会将此类函数添加到该模板的候选函数集中。完整的候选函数集包括所有合成的声明和所有同名的非模板重载函数。合成的声明在重载决议的其余部分中被视为任何其他函数，除非在 16.3.3.143 中另有明确说明。

```
template<class T> T max(T a, T b) { return a>b?a:b; }
void f(int a, int b, char c, char d) {
    int m1 = max(a,b);        // max(int a, int b)
    char m2 = max(c,d);       // max(char a, char b)
    int m3 = max(a,c);        // error: cannot generate max(int,char)
}
```

将非模板函数 `int max(int,int);` 添加到上述示例中将解决第三个调用，因为它提供了一个可在对 `c` 使用 `char` 到 `int` 的标准转换后用于调用 `max(a,c)` 的函数。—— 示例结束

3 [示例：以下是一个涉及模板参数推导中函数参数转换的示例：
```
template<class T> struct B { /* ... */ };
template<class T> struct D : public B<T> { /* ... */ };
template<class T> void f(B<T>&);
void g(B<int>& bi, D<int>& di) {
    f(bi);        // f(B<int>)
    f(di);        // f((B<int>&)di)
}
```
—— 示例结束]

4 [示例：以下是一个涉及未参与模板参数推导的函数参数转换的示例：
```
template<class T> void f(T*, int);        // #1
template<class T> void f(T, char);        // #2

void h(int* pi, int i, char c) {
    f(pi,i);        // #1: f<int*>(pi,i)
    f(pi,c);        // #2: f<int*>(pi,c)

    f(i,c);         // #2: f<int>(i,c);
    f(i,i);         // #2: f<int>(i,char(i))
}
```
—— 示例结束]

只需要函数模板特化的签名才能将特化放入候选函数集中。因此，只需要函数模板声明即可解决模板特化是候选项的调用。[示例：
```
template<class T> void f(T);        // declaration

void g() {
    f("Annemarie");        // call of f<const char*>
}
```
即使模板 `f` 在调用点仅被声明而未定义，对 `f` 的调用也是格式正确的。除非在某个翻译单元中存在 `f<const char*>` 的特化（无论是隐式还是显式生成），否则程序将格式不正确。—— 示例结束]

### 17.9 推导指南

当 `template-name` 作为推导类类型的 `type-specifier` 出现时（10.1.7.5），使用推导指南。推导指南不会通过名称查找找到。相反，在执行类模板参数推导（16.3.1.8）时，会考虑为类模板声明的任何推导指南。

```
deduction-guide: explicit-opt template-name ( parameter-declaration-clause ) -> simple-template-id ;
```

2 [示例：
```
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
S x(A{});        // x is of type S<short, int>
```
—— 示例结束]

推导指南的 `parameter-declaration-clause` 适用与函数声明（11.3.5）相同的限制。`simple-template-id` 应命名一个类模板特化。`template-name` 应与 `simple-template-id` 的 `template-name` 相同标识符。`deduction-guide` 应在与相应类模板相同的作用域中声明，对于成员类模板，还应具有相同的访问权限。同一翻译单元中针对同一类模板的两个推导指南声明不应具有等效的 `parameter-declaration-clauses`。

## 18 异常处理 [except]

异常处理提供了一种从线程执行中的某个点将控制和信息传递到执行之前已通过的点所关联的异常处理程序的方式。只有在处理程序的 try 块或从处理程序的 try 块调用的函数中执行的代码抛出异常时，才会调用处理程序。

```
try-block:
  try compound-statement handler-seq
function-try-block:
  try ctor-initializer_opt compound-statement handler-seq
handler-seq:
  handler handler-seq_opt
handler:
  catch ( exception-declaration ) compound-statement
exception-declaration:
  attribute-specifier-seq_opt type-specifier-seq declarator
  attribute-specifier-seq_opt type-specifier-seq abstract-declarator_opt
  ...
```

`exception-declaration` 中的可选 `attribute-specifier-seq` 属于 catch 子句的参数（18.3）。

`try-block` 是一个语句（第 9 章）。[注意：在本章中，“try block”既指 `try-block` 也指 `function-try-block`。—— 说明结束]

不得使用 `goto` 或 `switch` 语句将控制转移到 try 块或处理程序中。[示例：
```
void f() {
  goto 11;        // ill-formed
  goto 12;        // ill-formed
  try {
    goto 11;      // OK
    goto 12;      // ill-formed
    11: ; ...     {
    12: ;
      goto 11;    // ill-formed
      goto 12;    // OK
    }
  }
}
```
—— 示例结束]

可以使用 `goto`、`break`、`return` 或 `continue` 语句将控制从 try 块或处理程序中转移出去。当这种情况发生时，try 块中声明的每个变量将在直接包含其声明的上下文中销毁。[示例：
```
lab: try {
  T1 t1;
  try {
    T2 t2;
    if (condition)
      goto lab;
  } catch(...) { /* handler 2 */ }
} catch(...) { /* handler 1 */ }
```

在这里，执行 `goto lab;` 将首先销毁 `t2`，然后销毁 `t1`，假设条件不声明变量。销毁 `t2` 时抛出的任何异常都将导致执行处理程序 2；销毁 `t1` 时抛出的任何异常都将导致执行处理程序 1。—— 示例结束]

4 `function-try-block` 将 `handler-seq` 与 `ctor-initializer`（如果存在）和 `compound-statement` 关联。在 `compound-statement` 的执行期间，或者对于构造函数和析构函数，在类的子对象的初始化或销毁期间抛出的异常，将控制转移到 `function-try-block` 中的处理程序，方式与在 `try-block` 的执行期间抛出的异常将控制转移到其他处理程序相同。[示例：
```
int f(int);
class C {
  int i;
  double d;
public:
  C(int, double);
};

C::C(int ii, double id)
  try : i(ii), d(id) {
    // constructor statements
  } catch (...) { }
  // handles exceptions thrown from the ctor-initializer and from the constructor statements
}
```
—— 示例结束]

5 在本节中，“before”和“after”指“sequenced before”关系（4.6）。

### 18.1 抛出异常 [except.throw]

1 抛出异常将控制转移到处理程序。[注意：异常可以从以下上下文之一抛出：throw-表达式（8.17）、分配函数（6.7.4.1）、`dynamic_cast`（8.2.7）、`typeid`（8.2.8）、new-表达式（8.3.4）和标准库函数（20.4.14）。—— 说明结束] 传递一个对象，该对象的类型决定哪些处理程序可以捕获它。[示例：
```
throw "Help!";
can be caught by a handler of const char* type:
try {
  // ...
} catch(const char* p) {
  // handle character string exceptions here
}
and
```
```
class Overflow {
public:
  Overflow(char,double,double);
};
```

```
void f(double x) {
  throw Overflow(*this, x, 3.45e107);
}
```

可以被 `Overflow` 类型异常的处理程序捕获：

