

— 示例结束]

- 6 如果函数形参类型中不包含参与模板实参推断的模板形参，则会对函数实参执行隐式转换（第 4 款），以将其转换为对应函数形参的类型。[注：如果模板形参被显式指定，则不参与模板实参推断。例如，

```
template<class T> void f(T);
```

```
class Complex {
Complex(double);
};
```

```
void g() {
f<Complex>(1); // OK, means f<Complex>(Complex(1))
}
```

— 结束注]

- 7 [注：因为显式模板实参列表紧跟在函数模板名称之后，而且转换成员函数模板和构造函数成员模板是在不使用函数名的情况下调用的，因此无法为这些函数模板提供显式模板实参列表。— 结束注]

- 8 [注：对于简单函数名，即使函数名在调用作用域内不可见，参数相关查找（3.4.2）仍然适用。这是因为调用仍然具有函数调用的语法形式（3.4.1）。但是，当使用带有显式模板实参的函数模板时，除非在调用点可见具有该名称的函数模板，否则调用不具有正确的语法形式。如果没有可见这样的名称，则调用在语法上不构造正确，参数相关查找不适用。如果某个名称可见，则参数相关查找适用，并且可能在其他命名空间中找到其他函数模板。[示例：

```
namespace A {
struct B {};
template<class T> void f(B);
}
```

```
namespace C {
template<class T> void f(T t);
}
```

```
void g(A::B b) {
f<>(b); // ill-formed: not a function call
f<C>(b); // well-formed,
C::f<>(b); // ill-formed: argument dependent lookup
// applies only to unqualified names
using C::f;
f<>(b); // well-formed because C::f is visible; then
// A::f is found by argument dependent lookup
}
```

— 示例结束] — 结束注]

- 9 模板实参推断可以扩展与模板形参包对应的模板实参序列，即使该序列包含显式指定的模板实参。[示例：

```
template<class ... Types> void f(Types ... values);
```

```
void g() {
f<int*, float*>(0, 0, 0); // Types is deduced to the sequence int*, float*, int
}
```

— 示例结束]

## 14.8.2 模板实参推断 [temp.deduct]

- 1 当引用函数模板特化时，所有模板实参都应具有值。这些值可以显式指定，或者在某些情况下从使用中推断，或从默认模板实参获得。[示例：

```
void f(Array<dcomplex>& cv, Array<int>& ci) {
    sort(cv);        // calls sort(Array<dcomplex>&)
    sort(ci);        // calls sort(Array<int>&)
}
```

和

```
void g(double d) {
    int i = convert<int>(d);   // calls convert<int,double>(double)
    char c = convert<char>(d); // calls convert<char,double>(double)
}
```

— 示例结束]

- 2 当指定显式模板实参列表时，模板实参必须与模板形参列表兼容，并且必须产生下文所述的有效函数类型；否则类型推断失败。具体来说，在针对给定函数模板评估显式指定的模板实参列表时，将执行以下步骤：

- (2.1) 指定的模板实参必须在种类上与模板形参匹配（即，类型、非类型、模板）。除非至少有一个形参是模板形参包，否则实参数量不得多于形参数量，并且每个非包形参都应有对应的实参。否则，类型推断失败。

- (2.2) 非类型实参必须与对应的非类型模板形参的类型匹配，或者必须可以按照 14.3.2 中规定转换为对应的非类型形参的类型，否则类型推断失败。

- (2.3) 指定的模板实参值将按下文所述替换为对应的模板形参。

- 3 执行此替换后，将执行 8.3.5 中描述的函数形参类型调整。[示例：形参类型“void (const int, int [5])”变为“void(*)(int, int*)”。— 示例结束] [注：函数形参声明中的顶层限定符不影响函数类型，但仍然影响函数内函数形参变量的类型。— 结束注] [示例：

```
template <class T> void f(T t);
template <class T> void g(const T* x);
template <class Z> void h(Z, Z*);

int main() {
    // #1: function type is f(int), t is non const
    f<int>(1);

    // #2: function type is f(int), t is const
    f<const int>(1);

    // #3: function type is g(int), x is const
    g<int>(1);

    // #4: function type is g(int), x is const
    g<const int>(1);
}

// #5: function type is h(int, const int*)
h<const int>(1,0);
}
```

- 4 [注：f<int>(1) 和 f<const int>(1) 调用不同的函数，即使被调用的两个函数具有相同的函数类型。— 结束注]

- 5 生成的替换并调整后的函数类型用作模板实参推断的函数模板类型。如果某个模板实参未被推断，且其对应的模板形参具有默认实参，则通过将先前模板形参确定的模板实参替换到默认实参中来确定该模板实参。如果替换导致无效类型（如上文所述），则类型推断失败。[示例：

```
template <class T, class U = double>
void f(T t = 0, U u = 0);

void g() {
  f(1, 'c');       // f<int,char>(1,'c')
  f(1);            // f<int,double>(1,0)
  f();             // error: T cannot be deduced
  f<int>();        // f<int,double>(0,0)
  f<int,char>();   // f<int,char>(0,0)
}
```

— 示例结束]
当所有模板实参都已推断或从默认模板实参获得时，模板和函数类型的模板形参列表中所有模板形参的使用都将替换为对应的推断或默认实参值。如果替换导致无效类型（如上文所述），则类型推断失败。

- 6 在模板实参推断过程的某些点，需要获取使用模板形参的函数类型，并将这些模板形参替换为对应的模板实参。这在模板实参推断开始时执行，此时将任何显式指定的模板实参替换到函数类型中，并在模板实参推断结束时再次执行，此时将任何已推断和从默认实参获得的模板实参替换。

- 7 替换发生在函数类型和模板形参声明中使用的所有类型和表达式中。表达式不仅包括出现在数组边界或作为非类型模板实参中的常量表达式，还包括 sizeof、decltype 以及其他允许非常量表达式的上下文中的一般表达式（即，非常量表达式）。替换按词法顺序进行，并在遇到导致推断失败的条件时停止。[注：异常规范中的等效替换仅在 noexcept 说明符实例化时执行，此时如果替换导致无效类型或表达式，则程序构造错误。— 结束注] [示例：

```
template <class T> struct A { using X = typename T::X; };
template <class T> typename T::X f(X = typename A<T>::X);
template <class T> void f(...) { }
template <class T> auto g(typename A<T>::X) -> typename T::X;
template <class T> void g(...) { }

void h() {
  f<int>(0); // OK, substituting return type causes deduction to fail
}
```

