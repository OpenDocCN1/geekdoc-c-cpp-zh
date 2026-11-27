

## 14.5.4 友元 [temp.friend]

1 类或类模板的友元可以是函数模板或类模板、函数模板或类模板的特化，也可以是非模板函数或类。对于不是模板声明的友元函数声明：

- (1.1) — 如果友元的名称是限定或非限定的 template-id，则友元声明指的是函数模板的一个特化，否则，
- (1.2) — 如果友元的名称是限定-id，并且在指定的类或命名空间中找到匹配的非模板函数，则友元声明指的是该函数，否则，
- (1.3) — 如果友元的名称是限定-id，并且在指定的类或命名空间中找到匹配的函数模板，则友元声明指的是该函数模板的推导特化（14.8.2.6），否则，
- (1.4) — 名称应为声明（或重新声明）非模板函数的非限定-id。

```
[Example:
template<class T> class task;
template<class T> task<T>* preempt(task<T>*);
template<class T> class task {
friend void next_time();
friend void process(task<T>*);
friend task<T>* preempt<T>(task<T>*);
template<class C> friend int func(C);
friend class C;
template<class P> friend class frd;
};
```

在此，task 类模板的每个特化都将函数 next_time 作为友元；因为 process 没有显式模板实参，task 类模板的每个特化都有一个适当类型的函数 process 作为友元，且该友元不是函数模板特化；因为友元 preempt 具有显式模板实参 T，task 类模板的每个特化都有函数模板 preempt 的相应特化作为友元；并且 task 类模板的每个特化都有函数模板 func 的所有特化作为友元。同样，task 类模板的每个特化都有类模板特化 task<int> 作为友元，并拥有类模板 frd 的所有特化作为友元。— end example]

2 友元模板可以在类或类模板内声明。友元函数模板可以在类或类模板内定义，但友元类模板不能在类或类模板内定义。在这些情况下，友元类或友元函数模板的所有特化都是授予友元关系的类或类模板的友元。[Example:
```
class A {
template<class T> friend class B; // OK
template<class T> friend void f(T)(/* ... */); // OK
};
```
— end example]

3 模板友元声明指定该模板的所有特化（无论是隐式实例化（14.7.1）、部分特化（14.5.5）还是显式特化（14.7.3））都是包含该模板友元声明的类的友元。[Example:
```
class X {
template<class T> friend struct A;
class Y { };
};
template<class T> struct A { X::Y ab; }; // OK
template<class T> struct A<T*> { X::Y ab; }; // OK
```
— end example]

4 当在类模板的友元声明中定义函数时，该函数在被 odr-used（3.2）时实例化。适用于非模板函数声明和定义的多重声明和定义的相同限制也适用于这些隐式定义。

5 类模板的成员可以被声明为非模板类的友元。在这种情况下，主类模板及其类模板部分特化的每个特化的对应成员都是授予友元关系的类的友元。对于显式特化和部分特化的特化，对应成员是（如果有）与原本会被生成的类模板实例化的成员具有相同名称、种类（类型、函数、类模板或函数模板）、模板参数和签名的成员。[Example:
```
template<class T> struct A {
  struct B { };
  void f();
  struct D {
    void g();
  };
};
template<> struct A<int> {
  struct B { };
  int f();
  struct D {
    void g();
  };
};
class C {
  template<class T> friend struct A<T>::B; // grants friendship to A<int>::B even though
  // it is not a specialization of A<T>::B
  template<class T> friend void A<T>::f(); // does not grant friendship to A<int>::f()
  // because its return type does not match
  template<class T> friend void A<T>::D::g(); // does not grant friendship to A<int>::D::g()
  // because A<int>::D is not a specialization of A<T>::D
};
```
— end example]

6 [注：友元声明可以首先声明封闭命名空间作用域中的成员（14.6.5）。— end note]

7 友元模板不得在局部类中声明。

8 友元声明不得声明部分特化。[Example:
```
template<class T> class A { };
class X {
  template<class T> friend class A<T*>; // error
};
```
— end example]

9 当友元声明引用函数模板的一个特化时，函数参数声明不得包含默认实参，也不得在该声明中使用 inline 说明符。

## 14.5.5 类模板部分特化 [temp.class.spec]

主类模板声明是指类模板名称为标识符的声明。类模板名称为 simple-template-id 的模板声明是 simple-template-id 所命名的类模板的一个部分特化。类模板的部分特化为模板提供了一个替代定义，当特化中的实参与部分特化中给出的实参匹配时，将使用该替代定义而非主定义（14.5.5.1）。主模板应在该模板的任何特化之前声明。部分特化应在每个发生此类使用的翻译单元中，在首次使用会因隐式或显式实例化而使用该部分特化的类模板特化之前声明；无需诊断。

每个类模板部分特化都是一个独立的模板，并且必须为模板部分特化的成员提供定义（14.5.5.3）。

[Example:
template<class T1, class T2, int I> class A { };
template<class T, int I> class A<T*, T, I> { };
template<class T1, class T2, int I> class A<T1*, T2, I*> { };
template<class T> class A<int, T, 5*> { };
template<class T1, class T2, int I> class A<T1, T2*, I*> { };
第一个声明声明主（未特化）类模板。第二个及后续声明声明主模板的部分特化。— end example]

模板参数在紧随关键字 template 之后的尖括号括起来的列表中指定。对于部分特化，模板实参列表显式地写在类模板名称后面。对于主模板，此列表由模板参数列表隐式描述。具体而言，[模板实参的顺序是它们在模板参数列表中出现的顺序。[示例：上述示例中主模板的模板实参列表为 <T1, T2, I>。— end example] [注：模板实参列表不得在主模板声明中指定。例如，
template<class T1, class T2, int I> class A<T1, T2, I> { }; // error
— end note]

类模板部分特化可以在相应主模板可以定义的任何命名空间作用域中声明或重新声明（7.3.1.2 和 14.5.2）。[Example:
template<class T> struct A {
struct C {
template<class T2> struct B { };
};
};
// partial specialization of A<T>::C::B<T2>
template<class T> template<class T2> struct A<T>::C::B<T2>
struct A<T>::C::B<T2> { };
A<short>::C::B<int> abisp; // uses partial specialization
— end example]

部分特化声明本身不会通过名称查找找到。相反，当使用主模板名称时，也会考虑主模板之前声明的任何部分特化。一个后果是，引用类模板的 using-声明不会限制通过 using-声明可能找到的部分特化集合。[Example:
namespace N {
template<class T1, class T2> class A { }; // primary template

