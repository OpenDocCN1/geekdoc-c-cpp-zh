

```
typedef void F0;
// OK: equivalent to void fv();
F0 fv;
// ill-formed
void fv() { }
// OK: definition of fv
```

— end example] 一个函数类型的typedef，其声明符包含cv-限定符序列，应当用于为非静态成员函数声明函数类型，用于声明指向成员的指针所指向的函数类型，或用于声明另一个函数typedef声明的顶层函数类型。

```
[Example:
typedef int FIC(int) const;
FIC f; // ill-formed: does not declare a member function
struct S {
    FIC f; // OK
};
FIC S::*pm = &S::f; // OK
— end example ]
```

- 11 标识符可以可选地作为参数名提供；如果出现在函数定义（8.4）中，它命名一个参数（有时称为“形式参数”）。[注：特别是，参数名在函数定义中是可选的，不同声明和函数定义中用于参数的名称不必相同。如果参数名出现在不是定义的函数声明中，它不能在其函数声明符之外使用，因为那是其潜在作用域的范围（3.3.4）。— end note]

- 12 [ 示例：声明

```
int i,
*pi,
*f(),
*fpi(int),
(*pfi)(const char*, const char*),
(*pfi(int))(int);
```
]

声明一个整数 i，一个指向整数的指针 pi，一个不带参数并返回整数的函数 f，一个接受整数参数并返回指向整数的指针的函数 fpi，一个指向接受两个指向常量字符的指针并返回整数的函数的指针 pfi，一个接受整数参数并返回指向接受整数参数并返回整数的函数的指针的函数 pfip。比较 fpi 和 pfi 尤其有用。*fpi(int) 的绑定是 *(fpi(int))，因此声明暗示，且表达式中的相同结构要求，调用函数 fpi，然后通过（指针）结果进行间接寻址以产生一个整数。在声明符 (*pfi)(const char*, const char*) 中，额外的括号是必要的，以指示通过指向函数的指针进行间接寻址产生一个函数，然后调用它。— end example] [注：当函数的返回类型复杂时，typedef 和 后置返回类型 有时很方便。例如，上面的函数 pfip 可以声明为

```
typedef int IFUNC(int);
IFUNC* pfip(int);
```

或
```
auto fpif(int)->int(*)(int)
```

后置返回类型对于在声明符-id 之前指定会更复杂的类型最有用：

## § 8.3.5

```
template <class T, class U> auto add(T t, U u) -> decltype(t + u);
```

而不是

```
template <class T, class U> decltype((*(T*)0) + (*(U*)0)) add(T t, U u);
```

— end note]

- 13 包含省略号的声明符-id 或 抽象声明符 只能用于参数声明。这样的参数声明是一个参数包（14.5.3）。当它是参数声明子句的一部分时，参数包是一个函数参数包（14.5.3）。[注：否则，参数声明是模板参数列表的一部分，参数包是一个模板参数包；参见 14.1。— end note ] 函数参数包是一个包展开式（14.5.3）。[ 示例：

```
template<typename... T> void f(T (* ...)(int, int));

int add(int, int);
float subtract(int, int);

void g() {
f(add, subtract);
}
```

— end example]

- 14 当省略号出现在参数声明子句末尾且前面没有逗号时，存在语法歧义。在这种情况下，如果参数的类型命名了一个未展开的模板参数包，则省略号被解析为抽象声明符的一部分；否则，它被解析为参数声明子句的一部分。100)

## 8.3.6 默认参数 [dcl.fct.default]

- 1 如果在参数声明中指定了初始化子句，则该初始化子句用作默认参数。默认参数将在缺少尾随参数的调用中使用。

- 2 [ 示例：声明

```
void point(int = 3, int = 4);
```

声明一个可以用零个、一个或两个 int 类型参数调用的函数。它可以以以下任何方式调用：

```
point(1,2); point(1); point();
```

最后两次调用分别等价于 point(1,4) 和 point(3,4)。— end example]

- 3 默认参数只能在函数声明的参数声明子句中或在模板参数（14.1）中指定；在后一种情况下，初始化子句应当是一个赋值表达式。不得对为参数包指定默认参数。如果在参数声明子句中指定，它不得出现在参数声明的声明符或抽象声明符中。101)

100) 可以通过引入逗号（使省略号被解析为参数声明子句的一部分）或为参数引入名称（使省略号被解析为声明符-id 的一部分）来显式消除歧义。
101) 这意味着默认参数不能出现，例如，在指向函数的指针、对函数的引用或 typedef 声明的声明中。

- 4 对于非模板函数，默认参数可以在同一作用域中函数的后续声明中添加。不同作用域中的声明拥有完全不同的默认参数集。也就是说，内层作用域中的声明不会从外层作用域的声明获取默认参数，反之亦然。在给定的函数声明中，带有默认参数的参数之后的每个参数，应当在此或先前的声明中提供默认参数，或者应当是一个函数参数包。默认参数不得被后续声明重新定义（即使值相同）。[示例：

```
void g(int = 0, ...); // OK, ellipsis is not a parameter so it can follow
void f(int, int); // a parameter with a default argument
void f(int, int = 7);
void h() {
f(3); // OK, calls f(3, 7)
void f(int = 1, int); // error: does not use default
// from surrounding scope
}
void m() {
void f(int, int); // has no defaults
f(4); // error: wrong number of arguments
void f(int, int = 5); // OK
f(4); // OK, calls f(4, 5);
void f(int, int = 5); // error: cannot redefine, even to
// same value
}
void n() {
f(6); // OK, calls f(6, 7)
}
```

— end example] 对于在不同翻译单元中定义的给定内联函数，翻译单元末尾累积的默认参数集应当相同；参见 3.2。如果友元声明指定了默认参数表达式，该声明应当是一个定义，并且应当是翻译单元中该函数或函数模板的唯一声明。

- 5 默认参数会被隐式转换（第 4 章）为参数类型。默认参数具有与参数类型变量声明中的初始化器相同的语义约束，使用复制初始化语义（8.5）。默认参数中的名称在默认参数出现的位置绑定，语义约束在该位置检查。函数模板和类模板成员函数中默认参数的名称查找和语义约束检查按 14.7.1 中所述执行。[示例：在以下代码中，g 将以 f(2) 的值被调用：

```
int a = 1;
int f(int);
int g(int x = f(a)); // default argument: f(::a)

void h() {
a = 2;
{
int a = 3;
g(); // g(::a)
}
}
```

— end example] [注：在成员函数声明中，默认参数中的名称按 3.4.1 中所述进行查找。访问检查适用于默认参数中的名称，如第 11 章所述。— end note]

## § 8.3.6

- 6 除了类模板的成员函数外，出现在类定义之外的成员函数定义中的默认参数将添加到类定义中成员函数声明提供的默认参数集中。类模板成员函数的默认参数应当在类模板内成员函数的初始声明中指定。[示例：

```
class C {
  void f(int i = 3);
  void g(int i, int j = 99);
};

void C::f(int i = 3) { // error: default argument already
  } // specified in class scope
void C::g(int i = 88, int j) { // in this translation unit,
  } // C::g can be called with no argument
```
— end example]

- 7 局部变量不得在默认参数中使用。[示例：

```
void f() {
  int i;
  extern void g(int x = i); // error
} // ...
```
— end example]

- 8 关键字 this 不得在成员函数的默认参数中使用。[示例：

```
class A {
  void f(int* p = this) { // error
  };
};
```
— end example]

- 9 默认参数在每次调用函数时求值。函数参数的求值顺序未指定。因此，函数的参数不得在默认参数中使用，即使它们被求值。在默认参数之前声明的函数参数在作用域中，可以隐藏命名空间和类成员名称。[示例：

```
int a;
int f(int a, int b = a); // error: parameter a
  // used as default argument
typedef int I;
int g(float I, int b = I(2)); // error: parameter I found
int h(int a, int b = sizeof(a)); // error: parameter a used
  // in default argument
```
— end example] 同样，非静态成员不得在默认参数中使用，即使它未被求值，除非它作为类成员访问表达式（5.2.5）的 id-expression 出现，或用于形成指向成员的指针（5.3.1）。[示例：以下示例中 X::mem1() 的声明格式不正确，因为未为用作初始化器的非静态成员 X::a 提供对象。

```
int b;
class X {
  int a;
  int mem1(int i = a); // error: non-static member a
};
```

## § 8.3.6

