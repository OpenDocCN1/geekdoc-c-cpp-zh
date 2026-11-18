
成员模板名称应由关键字 template 前缀。[ 示例：

```
struct X {
    template<std::size_t> X* alloc();
    template<std::size_t> static X* adjust();
};
template<class T> void f(T* p) {
    T* p1 = p->template alloc<200>(); // ill-formed: < means less than
    T* p2 = p->template alloc<200>(); // OK: < starts template argument list
    T::adjust<100>(); // ill-formed: < means less than
    T::template adjust<100>(); // OK: < starts template argument list
}
```

— 示例结束]

- 由关键字 template 前缀的名称应为模板 ID，或者该名称应指向一个类模板或别名模板。[注：关键字 template 不得应用于类模板的非模板成员。— 结束注] [注：与 typename 前缀的情况相同，在并非严格必要的情况下允许使用 template 前缀；即，当嵌套名称说明符或 -> 或 . 左侧的表达式不依赖于模板参数，或该使用不出现在模板的作用域内时。— 结束注] [示例：

```
template <class T> struct A {
    void f(int);
    template <class U> void f(U);
};

template <class T> void f(T t) {
    A<T> a;
    a.template f<>(t); // OK: calls template
    a.template f(t); // error: not a template-id
}

template <class T> struct B {
    template <class T2> struct C { };
};

// OK: T::template C names a class template:
// template <class T, template <class X> class TT = T::template C> struct D { };
D<int> > db;
— 示例结束]

- 指向类模板特化的简单模板 ID 是一个类名称（第 12 章）。

- 指向别名模板特化的模板 ID 是一个类型名称。

## 17.3 模板实参

- 模板实参有三种形式，分别对应三种模板参数形式：类型、非类型和模板。在模板 ID 中指定的每个模板实参的类型和形式，应与模板在其模板参数列表中为相应参数声明的类型和形式相匹配。当模板声明的参数是模板参数包（17.5.3）时，它将对应零个或多个模板实参。[示例：

```
template <class T> class Array {
    T* v;
    int sz;
public:
    explicit Array(int);
    T& operator[](int);
    T& elem(int i) { return v[i]; }
};
```

```
Array<int> v1(20);
typedef std::complex<double> dcomplex; // std::complex is a standard library template
Array<dcomplex> v2(30);
Array<dcomplex> v3(40);
void bar() {
v1[3] = 7;
v2[3] = v3.elem(4) = dcomplex(7,8);
}
— 示例结束]

- 在模板实参中，类型 ID 与表达式之间的歧义被解析为类型 ID，无论相应模板参数的形式如何。137 [ 示例：

```
template<class T> void f();
template<int I> void f();
void g() {
f<int>()(); // int() is a type-id: call the first f()
}
— 示例结束]

- 模板实参的名称在作为模板实参使用的位置应当可访问。

[ 注：如果模板实参的名称在作为模板实参使用的位置可访问，则在使用相应模板参数名称的生成实例化中，不存在进一步的访问限制。— 结束注 ] [ 示例：

```
template<class T> class X {
static T t;
};
```

```
class Y {
private:
struct S { /* ... */ };
X<S> x; // OK: S is accessible
// X<Y>::S has a static member of type Y::S
// OK: even though Y::S is private
};
```

X<Y>::S y; // error: S not accessible

— 示例结束 ] 对于作为类类型或类模板的模板实参，模板定义对模板实参的成员没有特殊的访问权限。[ 示例：

```
template <class TT> class A {
typename TT<int>::S s;
};
```

```
template <class U> class B {
private:
struct S { /* ... */ };
};
A<B> b; // ill-formed: A has no access to B::S
```

137) 在默认模板实参中不存在此类歧义，因为模板参数的形式决定了模板实参的允许形式。

- 当使用模板参数包或默认模板实参时，模板实参列表可以为空。在这种情况下，空的 <> 方括号仍应作为模板实参列表使用。[示例：

```
template<class T = char> class String;
String<> p; // OK: String<char>
String* q; // syntax error
template<class ... Elements> class Tuple;
Tuple<> t; // OK: Elements is empty
Tuple* u; // syntax error
— 示例结束]

- 对于具有类模板特化类型的对象，显式析构函数调用（15.4）可以显式指定模板实参。[示例：

```
template<class T> struct A {
~A();
};
void f(A<int>* p, A<int>* q) {
p->A<int>::~A(); // OK: destructor call
q->A<int>::~A<int>(); // OK: destructor call
}
— 示例结束]

- 如果模板实参的使用导致模板特化实例化中出现格式错误的结构，则程序格式错误。

- 当模板 ID 中的模板是重载函数模板时，重载集中的非模板函数以及模板实参与模板参数不匹配的函数模板均被忽略。如果没有函数模板具有匹配的模板参数，则程序格式错误。

- 当简单模板 ID 不指向函数时，当需要该默认参数的值时，默认模板实参会被隐式实例化（17.7.1）。[示例：

```
template<typename T, typename U = int> struct S {};
S<bool>* p; // the type of p is S<bool, int>*
The default argument for U is instantiated to form the type S<bool, int>* — end example]
```

- 后跟省略号的模板实参是一个包展开（17.5.3）。

### 17.3.1 模板类型实参

- 对于类型模板参数，模板实参应为类型 ID。

- [ 示例：

```
template <class T> class X {};
template <class T> void f(T t) {}
struct {} unnamed_obj;
void f() {
struct A {};
enum { e1 };
typedef struct { } B;
B b;
X<> x1; // OK
X<4> x2; // OK
X<> x3; // OK
f(e1); // OK
f(unnamed_obj); // OK
f(b); // OK
}
```

— 示例结束 ] [注：模板类型实参可以是不完全类型（6.9）。— 结束注]

### 17.3.2 模板非类型实参 [temp.arg.nontype]

- 如果模板参数的类型包含占位符类型（10.1.7.4, 17.1），则推断的参数类型由模板实参的类型通过占位符类型推断（10.1.7.4.1）确定。如果推断的参数类型不允许用于模板参数声明（17.1），则程序格式错误。

- 对于非类型模板参数，模板实参应为模板参数类型的转换后常量表达式（8.20）。对于引用或指针类型的非类型模板参数，常量表达式的值不得引用（或对于指针类型，不得是以下内容的地址）：

  - 子对象（4.5），
  - 临时对象（15.2），
  - 字符串字面量（5.13.5），
  - typeid 表达式的结果（8.2.8），或
  - 预定义的 __func__ 变量（11.4.1）。

> [注：如果模板实参表示一组重载函数（或指向此类函数的指针或成员指针），则从该组中选择匹配的函数（16.4）。— 结束注]

- [ 示例：

```
template<const int* pci> struct X { /* ... */ };
int ai[10];
X<ai> xi; // array to pointer and qualification conversions
struct Y { /* ... */ };
template<const Y& b> struct Z { /* ... */ };
Y y;
Z<> z; // no conversion, but note extra cv-qualification
Z<> z2;
template<int (&pa)[5]> struct W { /* ... */ };
int b[5];
W<> w; // no conversion
void f(char);
void f(int);
template<void (*pf)(int)> struct A { /* ... */ };
A<&f> a; // selects f(int)
template<auto n> struct B { /* ... */ };
B<> b1; // OK: template parameter type is int
B<'a'> b2; // OK: template parameter type is char
B<2.5> b3; // error: template parameter type cannot be double
```
