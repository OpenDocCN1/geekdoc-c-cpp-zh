

以下重写为两个函数模板，与P对应的函数模板至少与A对应的函数模板一样专门化，依据函数模板的部分序规则（14.5.6.2）。给定一个虚构的类模板X，其模板参数列表为A的模板参数列表（包括默认参数）：

- (4.1) — 两个函数模板分别具有与P或A相同的模板参数。

- (4.2) — 每个函数模板具有一个函数参数，其类型是X的特例化，模板实参分别对应各自函数模板的模板参数；对于函数模板模板参数列表中的每个模板参数PP，都会形成一个对应的模板实参AA。如果PP声明了一个参数包，则AA是参数包展开PP...（14.5.3）；否则，AA是id表达式PP。

如果重写产生无效类型，则P不至少与A一样专门化。

## 14.4 类型等价 [temp.type]

如果两个template-id指向同一个类、函数或变量，则满足以下条件：

- (1.1) — 它们的template-names、operator-function-ids或literal-operator-ids指向同一个模板，并且

- (1.2) — 它们对应的类型模板实参是相同的类型，并且

- (1.3) — 它们对应的整型或枚举类型的非类型模板实参具有相同的值，并且

- (1.4) — 它们对应的指针类型的非类型模板实参指向同一个对象或函数，或者都是空指针值，并且

- (1.5) — 它们对应的成员指针类型的非类型模板实参指向同一个类成员，或者都是空成员指针值，并且

- (1.6) — 它们对应的引用类型的非类型模板实参指向同一个对象或函数，并且

- (1.7) — 它们对应的模板模板实参指向同一个模板。

[ 示例:

```
template<class E, int size> class buffer { /* ... */ };
buffer<char,2*512> x;
buffer<char,1024> y;
```

声明x和y为相同的类型，并且

```
template<class T, void(err_fct)()> class list { /* ... */ };
list<int,&error_handler1> x1;
list<int,&error_handler1> x2;
list<int,&error_handler2> x3;
list<char,&error_handler2> x4;
```

声明x2和x3为相同的类型。它们的类型与x1和x4的类型不同。

```
template<class T> struct X {};
template<class> struct Y {};
template<class T> using Z = Y<T>;
X<int> x, y;
X<Z<int> > z;
```

声明y和z为相同的类型。— 示例结束]

2 如果表达式e是类型相关的（14.6.2.2），则decltype(e)表示一个唯一的依赖类型。只有当这两个decltype说明符的表达式等价时（14.5.6.1），它们才指向同一个类型。[注：然而，这样的类型可能被别名，例如，通过typedef-name。— 注结束]

## 14.5 模板声明

1 template-id（即模板名后跟模板实参列表）不得在主模板声明中指定。[ 示例:

```
template<class T1, class T2, int I> class X<T1, T2, I> {}; // error
template<class T1, int I> void sort(T1 data[I]); // error
```

— 示例结束] [注：然而，这种语法在类模板偏特化（14.5.5）中是允许的。— 注结束]

2 为名称查找和实例化的目的，函数模板的默认参数和noexcept说明符以及类模板成员函数的默认参数和noexcept说明符被视为定义；每个默认参数或noexcept说明符都是一个独立的定义，与函数模板定义或任何其他默认参数或noexcept说明符无关。为实例化的目的，constexpr if语句（6.4.1）的子语句被视为定义。

3 因为别名声明不能声明template-id，所以不可能部分或显式特例化别名模板。

### 14.5.1 类模板

1 类模板为一组无界的相关类型定义布局和操作。

2 [ 示例: 单个类模板List可能提供一组无界的类定义：对于每种类型T，一个类List<T>，每个类都描述了类型T元素的链表。同样，描述连续动态数组的类模板Array可以这样定义：

```
template<class T> class Array {
  T* v;
  int sz;
public:
  explicit Array(int);
  T& operator[](int);
  T& elem(int i) { return v[i]; }
};
```

前缀template<class T>指定正在声明一个模板，并且类型名T可以在声明中使用。换句话说，Array是一个以T为参数的参数化类型。— 示例结束]

3 当类模板的成员函数、成员类、成员枚举、静态数据成员或成员模板在类模板定义之外定义时，成员定义被定义为一个模板定义，其中的模板参数是类模板的模板参数。在成员定义中使用的模板参数名称可以与类模板定义中使用的模板参数名称不同。成员定义中类模板名称后的模板实参列表应按与成员模板参数列表中使用的相同顺序命名参数。每个模板参数包都应在模板实参列表中用省略号展开。[ 示例:

```
template<class T1, class T2> struct A {
  void f1();
  void f2();
};
template<class T2, class T1> void A<T2,T1>::f1() { } // OK
template<class T2, class T1> void A<T1,T2>::f2() { } // error
template<class ... Types> struct B {
  void f3();
  void f4();
};
template<class ... Types> void B<Types ...>::f3() { } // OK
template<class ... Types> void B<Types>::f4() { } // error
```
— 示例结束]

### 14.5.1.1 类模板的成员函数 [temp.mem.func]

- 1 类模板的成员函数可以在其声明所在的类模板定义之外定义。[ 示例:

```
template<class T> class Array {
  T* v;
  int sz;
public:
  explicit Array(int);
  T& operator[](int);
  T& elem(int i) { return v[i]; }
};
```

声明三个函数模板。下标函数可以这样定义：

```
template<class T> T& Array<T>::operator[](int i) {
  if (i<0 || sz<=i) error("Array: range error");
  return v[i];
}
```

— 示例结束]

- 2 类模板成员函数的模板实参由调用该成员函数的对象的类型的模板实参确定。[ 示例: Array<T>::operator[]()的模板实参将由应用下标操作的Array确定。

```
Array<int> v1(20);
Array<dcomplex> v2(30);
v1[3] = 7; // Array<int>::operator[]()
v2[3] = dcomplex(7,8); // Array<dcomplex>::operator[]()
```

— 示例结束]

### 14.5.1.2 类模板的成员类 [temp.mem.class]

- 1 类模板的成员类可以在其声明所在的类模板定义之外定义。[注：成员类必须在其第一个需要实例化的使用之前定义（14.7.1）。例如，

```
template<class T> struct A {
  class B;
};
A<int>::B* b1; // OK: requires A to be defined but not A::B
template<class T> class A<T>::B { }; // OK: requires A::B to be defined
A<int>::B b2;
```

— 注结束]

### 14.5.1.3 类模板的静态数据成员 [temp.static]

1 静态数据成员或静态数据成员模板的定义可以在包含静态成员类模板定义的命名空间作用域中提供。[ 示例:

```
template<class T> class X {
    static T s;
};
template<class T> T X<T>::s = 0;

struct limits {
    template<class T>
    static const T min;    // declaration
};

template<class T>
const T limits<T>::min = { };    // definition
— 示例结束]

2 静态数据成员的显式特例化声明为未知边界的数组，如果有定义，其边界可以与其定义不同。[ 示例:

```
template<> struct A {
    static int i[];
};
template <class T> int A<T>::i[4];    // 4 elements
template <> int A<int>::i[1] = { 1 };    // OK: 1 element
— 示例结束]

### 14.5.1.4 类模板的枚举成员 [temp.mem.enum]

1 类模板的枚举成员可以在类模板定义之外定义。[ 示例:

```
template<class T> struct A {
    enum E : T;
};
A<int> a;
template<class T> enum A<T>::E : T { e1, e2 };
A<int>::E e = A<int>::e1;
— 示例结束]

### 14.5.2 成员模板 [temp.mem]

1 模板可以在类或类模板内声明；这样的模板称为成员模板。成员模板可以在其类定义或类模板定义之内或之外定义。在类模板定义之外定义的类模板的成员模板，应使用类模板的模板参数后跟成员模板的模板参数来指定。[ 示例:

```
template<class T> struct string {
    template<class T2> int compare(const T2&);
    template<class T2> string(const string<T2>& s) { /* ... */ }
};

template<class T> template<class T2> int string<T>::compare(const T2& s) {
}
— 示例结束]

