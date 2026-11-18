
— 示例结束]

## 14.7.1 隐式实例化 [temp.inst]

4 对于给定的实参列表，已实例化的模板特化可以是隐式实例化（14.7.1）的，也可以是显式实例化（14.7.2）的。特化是一个类、函数或类成员，它要么被实例化，要么被显式特化（14.7.3）。

5 对于给定的模板和给定的 *模板实参* 集，

- 显式实例化定义在程序中最多出现一次，
- 显式特化在程序中最多定义一次（根据 3.2），并且
- 除非显式实例化紧跟在显式特化的声明之后，否则显式实例化和显式特化的声明不得同时出现在程序中。

实现不需要诊断违反此规则的情况。

6 从模板实例化的每个类模板特化都有其自身的任何静态成员副本。

[示例：

```
template<class T> class X {
    static T s;
};
template<class T> T X<T>::s = 0;
X<int> aa;
X<char*> bb;
```

X<int> 具有类型为 int 的静态成员 s，X<char*> 具有类型为 char* 的静态成员 s。— 示例结束]

1 除非类模板特化已被显式实例化（14.7.2）或显式特化（14.7.3），否则当特化在需要完全定义的对象类型的上下文中被引用，或当类类型的完整性影响程序语义时，类模板特化会被隐式实例化。类模板特化的隐式实例化会导致类成员函数、成员类、作用域成员枚举、静态数据成员和成员模板的声明（而非定义或默认参数）被隐式实例化；并且会导致无作用域成员枚举和成员匿名联合体的定义被隐式实例化。然而，为了根据 9.2 确定已实例化的重复声明是否有效，与模板中定义对应的声明被视为定义。[示例：

```
template<class T, class U>
struct Outer {
    template<class X, class Y> struct Inner;
    template<class X, class Y> struct Inner<T, Y>; // #1a
    template<class Y> struct Inner<int, Y> {}; // #1b; OK: valid redeclaration of #1a
    template<class Y> struct Inner<0, Y> {}; // #2
};
Outer<int, int> outer; // error at #2
```

Outer<int, int>::Inner<int, Y> 在 #1b 处被重复声明。（它未被定义，但被标记为与 Outer<T, U> 中的定义相关联。）#2 也是 #1a 的重复声明。它被标记为与定义相关联，因此是对同一偏特化的无效重复声明。— 示例结束]

除非类模板或成员模板的成员已被显式实例化或显式特化，否则当成员的特化在需要成员定义存在的上下文中被引用时，该成员的特化会被隐式实例化；特别是，静态数据成员的初始化（及任何相关的副作用）不会发生，除非静态数据成员本身以需要静态数据成员定义存在的方式被使用。

除非函数模板特化已被显式实例化或显式特化，否则当函数模板特化在需要函数定义存在的上下文中被引用时，该函数模板特化会被隐式实例化。除非调用的是函数模板显式特化或显式特化的类模板的成员函数，否则函数模板或类模板成员函数的默认参数会在函数在需要默认参数值的上下文中被调用时被隐式实例化。

[示例：

```
template<class T> struct Z {
  void f();
  void g();
};

void h() {
  Z<int> a;        // instantiation of class Z<int> required
  Z<char>* p;      // instantiation of class Z<char> not required
  Z<double>* q;    // instantiation of class Z<double> not required

  a.f();           // instantiation of Z<int>::f() required
  p->g();          // instantiation of class Z<char> required, and
                   // instantiation of Z<char>::g() required
}
```

本示例中不需要隐式实例化类 Z<double>、Z<int>::g() 或 Z<char>::f()。— 示例结束]

如果类类型在需要完全定义的对象类型的上下文中被使用，或者类类型的完整性可能影响程序的语义，则类模板特化会被隐式实例化。[注：特别是，如果表达式的语义取决于类模板特化的成员或基类列表，则会隐式生成类模板特化。例如，删除指向类类型的指针取决于类是否声明析构函数，而指向类类型的指针之间的转换取决于涉及的两个类之间的继承关系。— 注结束] [示例：

```
template<class T> class B { /* ... */ };
template<class T> class D : public B<T> { /* ... */ };

void f(void*);
void f(B<int>*);

void g(D<int>* p, D<char>* pp, D<double>* ppp) {
  f(p);            // instantiation of D<int> required: call f(B<int>*)
  B<char>* q = pp; // instantiation of D<char> required:
                   // convert D<char>* to B<char>*
  delete ppp;      // instantiation of D<double> required
}
```

— 示例结束]

6 如果重载解析过程可以在不实例化类模板定义的情况下确定要调用的正确函数，则该实例化是否实际发生是未指定的。[示例：

```cpp
template<class T> struct S {
operator int();
};

void f(int);
void f(int*);
void f(S<float>);
void g(S<int>& sr) {
f(sr); // instantiation of S<int> allowed but not required
// instantiation of S<float> allowed but not required
};
```
```

— 示例结束]

7 如果需要类模板特化的隐式实例化，但模板已声明而未定义，则程序格式错误。[示例：

```cpp
template<class T> class X;
X<char> ch; // error: definition of X required
```
```

— 示例结束]

8 类模板的隐式实例化不会导致该类的任何静态数据成员被隐式实例化。

9 如果函数模板或成员函数模板特化以涉及重载解析的方式使用，则该特化的声明会被隐式实例化（14.8.3）。

10 实现不得隐式实例化不需要实例化的函数模板、成员模板、非虚成员函数、成员类或类模板的静态数据成员。如果类模板的虚成员函数否则不会被实例化，则实现是否隐式实例化该虚成员函数是未指定的。在默认参数中使用模板特化不应导致模板被隐式实例化，除非需要类模板的完整类型来确定默认参数的正确性。在函数调用中使用默认参数会导致默认参数中的特化被隐式实例化。

11 隐式实例化的类和函数模板特化被放置在定义模板的命名空间中。类模板成员的隐式实例化特化被放置在封闭类模板定义所在的命名空间中。隐式实例化的成员模板被放置在封闭类或类模板定义所在的命名空间中。[示例：

```cpp
namespace N {
template<class T> class List {
public:
T* get();
};
}
template<class K, class V> class Map {
public:
N::List<V> lt;
};
```
