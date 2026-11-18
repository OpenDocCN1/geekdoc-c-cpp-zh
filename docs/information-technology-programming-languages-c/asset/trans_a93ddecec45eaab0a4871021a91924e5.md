

struct X : B {
    using B::i; B::i;
};
    // error: double member declaration
```
— 示例结束]

11 [注：对于使用声明，若其嵌套名称说明符指定一个命名空间，则在使用声明之后添加到该命名空间的成员不在被引入的声明集合中，因此在使用该名称时不会考虑它们。因此，在使用声明之后添加的额外重载被忽略，但默认函数实参（11.3.6）、默认模板实参（17.1）和模板特例化（17.5.5, 17.7.3）会被考虑。— 结束注] [示例：

```
namespace A {
    void f(int);
}
```

```
using A::f;    // f is a synonym for A::f; that is, for A::f(int).
```

```
namespace A {
    void f(char);
}
```

```
void foo() {
    f('a');    // calls f(int), even though f(char) exists.
}
```

```
void bar() {
    using A::f;    // f is a synonym for A::f; that is, for A::f(int) and A::f(char).
    f('a');    // calls f(char)
}
```

— 示例结束]

12 [注：类模板的偏特例化通过查找主类模板，然后考虑该模板的所有偏特例化来查找。如果使用声明命名一个类模板，则在使用声明之后引入的偏特例化实际上是可见的，因为主模板是可见的（17.5.5）。— 结束注]

13 由于使用声明是一种声明，同一声明区域中相同名称的声明的限制（6.3）也适用于使用声明。[示例：

```
namespace A {
    int x;
}
```

```
namespace B {
    int i;
    struct g {};
    struct x {};
    void f(int);
    void f(double);
    void f(char);    // OK: hides struct g
}
```

```
void func() {
    int i;
    using B::i;    // error: i declared twice
    void f(char);
    using B::f;    // OK: each f is a function
    f(3.5); // calls B::f(double)
    using B::g;
    g('a'); // calls B::g(char)
    struct g gl; // gl has class type B::g
    using B::x;
    using A::x; // OK: hides struct B::x
    x = 99; // assigns to A::x
    struct x x1; // x1 has class type B::x
}
```

— 示例结束]

14 如果命名空间作用域或块作用域中的函数声明与使用声明引入的函数具有相同的名称和相同的参数类型列表（11.3.5），且这些声明不声明同一个函数，则程序格式错误。如果命名空间作用域中的函数模板声明与使用声明引入的函数模板具有相同的名称、参数类型列表、返回类型和模板参数列表，则程序格式错误。[注：两个使用声明可以引入具有相同名称和相同参数类型列表的函数。如果对非限定函数名的调用，函数重载解析选择了由这些使用声明引入的函数，则该函数调用格式错误。— 结束注]

```
[Example:
namespace B {
void f(int);
void f(double);
}
namespace C {
void f(int);
void f(char);
}
void h() {
using B::f; // B::f(int) and B::f(double)
using C::f; // C::f(int), C::f(double), and C::f(char)
f('h'); // calls C::f(char)
f(1); // error: ambiguous: B::f(int) or C::f(int)?
void f(int); // error: f(int) conflicts with C::f(int) and B::f(int)
}
— 示例结束] — 结束注]
```

15 当使用声明将基类中的声明带入派生类时，派生类中的成员函数和成员函数模板会重写和/或隐藏基类中具有相同名称、参数类型列表（11.3.5）、cv-限定和 ref-限定（如果有）的成员函数和成员函数模板（而不是与之冲突）。此类隐藏或被重写的声明被排除在使用声明引入的声明集合之外。[示例：

```
struct B {
virtual void f(int);
virtual void f(char);
void g(int);
void h(int);
};
struct D : B {
using B::f;
void f(int); // OK: D::f(int) overrides B::f(int);
};
using B::g;
void g(char);             // OK

using B::h;
void h(int);              // OK; D::h(int) hides B::h(int)
};

void k(D* p)
{
  p->f(1);                // calls D::f(int)
  p->f('a');              // calls B::f(char)
  p->g(1);                // calls B::g(char)
  p->g('a');              // calls D::g(char)
}

struct B1 {
  B1(int);
};

struct B2 {
  B2(int);
};

struct D1 : B1, B2 {
  using B1::B1;
  using B2::B2;
};
D1 d1(0);                 // ill-formed: ambiguous

struct D2 : B1, B2 {
  using B1::B1;
  using B2::B2;           // OK: D2::D2(int) hides B1::B1(int) and B2::B2(int)
};
D2 d2(0);                 // calls D2::D2(int)
```
— 示例结束 ]

16 出于重载解析的目的，由使用声明引入到派生类中的函数被视为派生类的成员。特别是，隐式 this 形参应被视为指向派生类而非基类的指针。这不影响函数的类型，在其他所有方面，该函数仍然是基类的成员。同样，由使用声明引入的构造函数在查找派生类的构造函数（6.4.3.1）或形成重载候选集（16.3.1.3, 16.3.1.4, 16.3.1.7）时，被视为派生类的构造函数。如果选择这样的构造函数来执行类类型对象的初始化，则除构造函数所源自的基类之外的所有子对象都会被隐式初始化（15.6.3）。

17 在不命名构造函数的使用声明说明符中，被引入声明集合的所有成员都应可访问。在命名构造函数的使用声明说明符中，不执行访问检查。特别是，如果派生类使用使用声明说明符来访问基类的成员，则该成员名称应可访问。如果名称是重载成员函数的名称，则所有命名的函数都应可访问。使用声明说明符提及的基类成员应在使用声明说明符所指定的类的至少一个直接基类的作用域中可见。

18 [注：因为使用声明说明符指定的是基类成员（而不是基类子对象的成员子对象或基类子对象的成员函数），所以使用声明说明符不能用于解决继承成员的歧义。[示例：

```
struct A { int x(); };
struct B : A { };
struct C : A {
  using A::x;
  int x(int);
};
struct D : B, C {
  using C::x;
  int x(double);
};
int f(D* d) {
  return d->x();  // error: overload resolution selects A::x, but A is an ambiguous base class
}
```

— 示例结束] — 结束注]

19 由使用声明创建的同义词具有成员声明的通常可访问性。命名构造函数的使用声明说明符不创建同义词；相反，如果在用于构造相应基类对象时这些构造函数是可访问的，则这些额外构造函数是可访问的，且使用声明的可访问性被忽略。[示例：

```
class A {
  private:
    void f(char);
  public:
    void f(int);
  protected:
    void g();
};
class B : public A {
  using A::f;      // error: A::f(char) is inaccessible
  public:
    using A::g;    // B::g is a public synonym for A::g
};
```

— 示例结束]

20 如果使用声明使用关键字 typename 并指定一个依赖名称（17.6.2），则由使用声明引入的名称被视为 typedef 名称（10.1.3）。

## 10.3.4 使用指令

```
[namespace.udir]
using-directive:
  attribute-specifier-seq_opt using namespace nested-name-specifier_opt namespace-name ;
```

1 使用指令不得出现在类作用域中，但可以出现在命名空间作用域或块作用域中。[注：在使用指令中查找命名空间名称时，只考虑命名空间名称，参见 6.4.6。— 结束注] 可选的 attribute-specifier-seq 归属于使用指令。

2 使用指令指定，被指定命名空间中的名称可以在使用指令出现后的使用指令所在的作用域中使用。在非限定名称查找（6.4.1）期间，这些名称仿佛是在同时包含使用指令和被指定命名空间的最近封闭命名空间中声明的一样。[注：在此上下文中，“包含”意味着“直接或间接包含”。— 结束注]

