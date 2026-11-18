

```
friend void fr(B*,D1*,D2*);
void mem(B*,D1*);
};
```

```
void fr(B* pb, D1* p1, D2* p2) {
pb->i = 1;        // ill-formed
p1->i = 2;        // ill-formed
p2->i = 3;        // OK (access through a D2)
p2->B::i = 4;     // OK (access through a D2, even though
                  // naming class is B)
int B::* pmi_B = &B::i;   // ill-formed
int B::* pmi_B2 = &D2::i; // OK (type of &D2::i is int B::*)
B::j = 5;         // OK (because refers to static member)
D2::j = 6;        // OK (because refers to static member)
}
```

```
void D2::mem(B* pb, D1* p1) {
pb->i = 1;        // ill-formed
p1->i = 2;        // ill-formed
i = 3;            // OK (access through this)
B::i = 4;         // OK (access through this, qualification ignored)
int B::* pmi_B = &B::i;   // ill-formed
int B::* pmi_B2 = &D2::i; // OK
j = 5;            // OK (because j refers to static member)
B::j = 6;         // OK (because B::j refers to static member)
}
```

```
void g(B* pb, D1* p1, D2* p2) {
pb->i = 1;        // ill-formed
p1->i = 2;        // ill-formed
p2->i = 3;        // ill-formed
}
```
— end example]

## 11.5 访问虚函数

- 1 虚函数的访问规则（第 11 章）由其声明确定，不受稍后覆盖它的函数规则的影响。[示例：

```
class B {
public:
virtual int f();
};
```

```
class D : public B {
private:
int f();
};
```

```
void f() {
D d;
B* pb = &d;
D* pd = &d;
pb->f();        // OK: B::f() is public,
pd->f();        // D::f() is invoked
}                // error: D::f() is private
```
— 示例结束]

- 2 访问权限在调用点使用表示被调用成员函数的对象的表达式的类型（上述示例中的 B*）进行检查。在定义该成员函数的类（上述示例中的 D）中，该成员函数的访问权限通常是未知的。

## 11.6 多重访问

[class.paths]

- 1 如果一个名称可以通过多重继承图中的多条路径访问到，则访问权限为提供最多访问权限的那条路径的访问权限。[示例：

```
class W { public: void f() {} };
class A : public virtual W { };
class B : public virtual W { };
class C : public A, public B {
    void f() { W::f(); }   // OK
};
```
— 示例结束]

- 2 由于 W::f() 可通过 B 的公共路径供 C::f() 使用，因此允许访问。—— 示例结束]

## 11.7 嵌套类

[class.access.nest]

- 1 嵌套类是一个成员，因此与其他任何成员具有相同的访问权限。封闭类的成员对嵌套类的成员没有特殊访问权限；应遵循通常的访问规则（第 11 章）。[示例：

```
class E {
    int x;
    class B { };
    class I {
        B b;        // OK: E::I can access E::B
        int y;
        void f(E* p, int i) {
            p->x = i;   // OK: E::I can access E::x
        }
    };
    int g(I* p) {
        return p->y;   // error: I::y is private
    }
};
```
— 示例结束]

## 12 特殊成员函数 [special]

- 1 默认构造函数（12.1）、拷贝构造函数和拷贝赋值运算符（12.8）、移动构造函数和移动赋值运算符（12.8）以及析构函数（12.4）是特殊成员函数。[注：当程序未显式声明这些成员函数时，实现会为某些类类型隐式声明这些成员函数。如果它们被 odr-used（3.2），实现会隐式定义它们。参见 12.1、12.4 和 12.8。—— 注结束] 程序不得定义隐式声明的特殊成员函数。

- 2 程序可以显式引用隐式声明的特殊成员函数。[示例：程序可以显式调用、取地址或形成指向隐式声明的特殊成员函数的成员指针。

```
struct A { }; // implicitly declared A::operator=
struct B : A {
  B& operator=(const B&);
};
B& B::operator=(const B& s) {
  this->A::operator=(s); // well formed
  return *this;
}
```
- 示例结束]

- 3 [注：特殊成员函数影响类类型对象的创建、拷贝、移动和销毁方式，以及值如何转换为其他类型的值。此类特殊成员函数通常被隐式调用。—— 注结束]

- 4 特殊成员函数遵循通常的访问规则（第 11 章）。[示例：将构造函数声明为 protected 可确保只有派生类和友元可以使用它创建对象。—— 示例结束]

## 12.1 构造函数 [class.ctor]

- 1 构造函数没有名称。使用特殊的声明语法来声明或定义构造函数。该语法使用：

  - 一个可选的 decl-specifier-seq，其中每个 decl-specifier 要么是 function-specifier，要么是 constexpr，
  - 构造函数的类名，以及
  - 参数列表

按此顺序。在此类声明中，构造函数类名周围的可选括号被忽略。[示例：

```
struct S {
  S(); // declares the constructor
};
S::S() {} // defines the constructor
```
- 示例结束]

- 2 构造函数用于初始化其类类型的对象。由于构造函数没有名称，它们在名称查找期间永远不会被找到；但是，使用函数式表示法（5.2.3）进行显式类型转换会导致调用构造函数来初始化对象。[注：有关类类型对象的初始化，参见 12.6。—— 注结束]

- 3 在构造函数声明的 declarator-id 中不得使用 typedef-name 作为 class-name。

- 4 构造函数不得声明为 virtual（10.3）或 static（9.4）。构造函数可以用于 const、volatile 或 const volatile 对象。构造函数不得声明为 const、volatile 或 const volatile（9.3.2）。const 和 volatile 语义（7.1.6.1）不应用于构造中的对象。它们在最派生对象（1.8）的构造函数结束时生效。构造函数不得带有 ref-qualifier 声明。

- 5 类 X 的默认构造函数是类 X 的一种构造函数，可以不带实参调用。如果类 X 没有用户声明的构造函数，则一个没有参数的构造函数会被隐式声明为默认（8.4）。隐式声明的默认构造函数是其类的 inline public 成员。类 X 的默认默认构造函数在以下情况下被定义为 deleted：

  - X 是具有非平凡默认构造函数的变体成员的 union-like 类，
  - 任何没有 brace-or-equal-initializer 的非静态数据成员是引用类型，
  - 任何没有 brace-or-equal-initializer 的非变体非静态数据成员（如果是 const 限定类型或其数组）没有用户提供的默认构造函数，
  - X 是 union 且其所有变体成员都是 const 限定类型（或其数组），
  - X 是非 union 类且任何匿名 union 成员的所有成员都是 const 限定类型（或其数组），
  - 任何直接或虚拟基类，或没有 brace-or-equal-initializer 的非静态数据成员具有类类型 M（或其数组），且 M 没有默认构造函数，或者对 M 的默认构造函数应用重载决议（13.3）会导致歧义，或导致从默认默认构造函数无法访问的 deleted 函数，或者
  - 任何直接或虚拟基类或非静态数据成员具有类型，其析构函数从默认默认构造函数无法访问或为 deleted。

如果默认构造函数不是用户提供的，并且满足以下条件，则它是平凡的：

  - 其类没有虚函数（10.3）且没有虚拟基类（10.1），并且
  - 其类没有任何非静态数据成员具有 brace-or-equal-initializer，并且
  - 其类的所有直接基类都有平凡默认构造函数，并且
  - 对于其类的所有类类型（或其数组）的非静态数据成员，每个此类类都有平凡默认构造函数。

否则，默认构造函数是非平凡的。

- 6 一个默认且未定义为 deleted 的默认构造函数，在被 odr-used（3.2）以创建其类类型的对象（1.8）时，或在其首次声明后被显式默认时，会被隐式定义。隐式定义的默认构造函数执行该类的初始化集合，这些初始化将由该类的无 ctor-initializer（12.6.2）和空复合语句的用户编写默认构造函数执行。如果该用户编写的默认构造函数将是不正确的，则程序是不正确的。如果该用户编写的默认构造函数将满足 constexpr 构造函数（7.1.5）的要求，则隐式定义的默认构造函数是 constexpr。在默认默认构造函数之前为 a

