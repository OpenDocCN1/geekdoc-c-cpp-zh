

## 14.5.3

```
template<class ... Types> void f(Types ... rest);
template<class ... Types> void g(Types ... rest) {
  f(rest ...); // "rest ..." is a pack expansion; "rest" is its pattern
}
```

— end example]

5 参数包的名称若出现在参数包扩展的模式中，则由该参数包扩展展开。参数包名称的出现仅由最内层封闭的参数包扩展展开。参数包扩展的模式应当命名一个或多个未被嵌套参数包扩展展开的参数包；此类参数包在模式中称为 *未展开* 参数包。由参数包扩展展开的所有参数包应当指定相同数量的实参。未被展开的参数包名称出现是格式不正确的。[Example:

```
template<typename...> struct Tuple {};
template<typename T1, typename T2> struct Pair {};
template<class ... Args1> struct zip {
  template<class ... Args2> struct with {
    typedef Tuple<Pair<Args1, Args2> ... > type;
  };
};
typedef zip<short, int>::with<unsigned short, unsigned>::type T1;
// T1 is Tuple<Pair<short, unsigned short>, Pair<int, unsigned>>
typedef zip<short>::with<unsigned short, unsigned>::type T2;
// error: different number of arguments specified for Args1 and Args2
template<class ... Args>
void g(Args ... args) {
  f(const_cast<const Args*>(&args)...); // OK: Args is expanded by the function parameter pack args
  f(args...); // error: pattern "args" are expanded
  f(5, ...); // error: pattern does not contain any parameter packs
  f(args); // error: parameter pack "args" is not expanded
  f(h(args ...) + args ...); // OK: first "args" expanded within h, second
  // "args" expanded within f
}
```

— end example]

6 非 sizeof... 表达式的参数包扩展的实例化将产生一个列表 E1, E2, ..., EN，其中 N 是参数包扩展参数中的元素个数。每个 Ei 通过实例化模式并将每个参数包扩展参数替换为其第 i 个元素来生成。所有 Ei 都成为封闭列表中的元素。[Note: 列表的种类随上下文而异：表达式列表、基类说明符列表、模板实参列表等。— end note] 当 N 为零时，扩展的实例化将产生一个空列表。此类实例化不会改变封闭结构的语法解释，即使在完全省略列表否则将是格式不正确或会导致语法歧义的情况下也是如此。[Example:

```
template<class ... T> struct X : T ... { };
template<class ... T> void f(T ... values) {
  X<T...> x(values...);
}
template void f<>(); // OK: X<> has no base classes
// x is a variable of type X<> that is value-initialized
```

— end example]

7 sizeof... 表达式（5.3.3）的实例化将产生一个包含其展开的参数包中元素个数的整型常量。

## 14.5.4 Friends

1 类或类模板的友元可以是函数模板或类模板、函数模板或类模板的特化，也可以是普通（非模板）函数或类。对于不是模板声明的友元函数声明：

- 如果友元的名称是限定或非限定模板 ID，则友元声明指的是函数模板的一个特化，否则
- 如果友元的名称是限定 ID，且在指定的类或命名空间中找到匹配的非模板函数，则友元声明指的是该函数，否则，
- 如果友元的名称是限定 ID，且在指定的类或命名空间中找到匹配的函数模板，则友元声明指的是该函数模板的推导特化（14.8.2.6），否则，
- 名称应当是一个声明（或重新声明）普通（非模板）函数的非限定 ID。

[Example:

```
template<class T> class task;
template<class T> task<T>* preempt(task<T>*);

template<class T> class task {
  friend void next_time();
  friend void process(task<T>*);
  friend task<T>* preempt(task<T>*);
  template<class C> friend int func(C);
};

friend class task<int>;

template<class T> friend class frd;
```

在此，task 类模板的每个特化都将函数 next_time 作为友元；因为 process 没有显式模板实参，task 类模板的每个特化都有一个适当类型的函数 process 作为友元，且此友元不是函数模板特化；因为友元 preempt 有一个显式模板实参 <T>，task 类模板的每个特化都有函数模板 preempt 的适当特化作为友元；并且 task 类模板的每个特化都有函数模板 func 的所有特化作为友元。同样，task 类模板的每个特化都有类模板特化 task<int> 作为友元，并且有类模板 frd 的所有特化作为友元。— end example]

2 友元模板可以在类或类模板内声明。友元函数模板可以在类或类模板内定义，但友元类模板不能在类或类模板内定义。在这些情况下，友元类或友元函数模板的所有特化都是授予友元关系的类或类模板的友元。[Example:

```
class A {
  template<class T> friend class B;          // OK
  template<class T> friend void f(T){ /* ... */ } // OK
};
```

— end example]

3 模板友元声明指定该模板的所有特化（无论是隐式实例化（14.7.1）、偏特化（14.5.5）还是显式特化（14.7.3））都是包含该模板友元声明的类的友元。[Example:

```
class X {
  template<class T> friend struct A;
  class Y { };
};
```

```
template<class T> struct A { X::Y ab; };        // OK
template<class T> struct A<T*> { X::Y ab; };    // OK
```

— end example ]

4 当在类模板的友元函数声明中定义函数时，该函数在被 odr-使用时实例化。适用于非模板函数声明和定义的多重声明和定义的相同限制也适用于这些隐式定义。

5 类模板的成员可以被声明为非模板类的友元。在这种情况下，类模板每个特化的对应成员都是授予友元关系的类的友元。对于显式特化，对应成员是（如果有）与原本应生成的类模板实例化的成员具有相同名称、种类（类型、函数、类模板或函数模板）、模板参数和签名的成员。[Example:

```
template<class T> struct A {
  struct B { };
  void f();
  struct D {
    void g();
  };
};
```

```
template<> struct A<int> {
  struct B { };
  int f();
  struct D {
    void g();
  };
};
```

```
class C {
  template<class T> friend struct A<T>::B; // grants friendship to A<int>::B even though
                                           // it is not a specialization of A<int>::B
  template<class T> friend void A<T>::f(); // does not grant friendship to A<int>::f()
                                           // because its return type does not match
  template<class T> friend void A<T>::D::g(); // does not grant friendship to A<int>::D::g()
                                              // because A<int>::D is not a specialization of A<T>::D
};
```

— end example ]

6 [ Note: 友元声明可能首先声明封闭命名空间作用域（14.6.5）的一个成员。— end note ]

7 友元模板不得在局部类中声明。

8 友元声明不得声明偏特化。[ Example:

§ 14.5.4

