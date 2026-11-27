
the following rewrite to two function templates, the function template corresponding to P is at least as specialized as the function template corresponding to A according to the partial ordering rules for function templates (14.5.6.2). Given an invented class template X with the template parameter list of A (including default arguments):

- (4.1) — Each of the two function templates has the same template parameters, respectively, as P or A.

- (4.2) — Each function template has a single function parameter whose type is a specialization of X with template arguments corresponding to the template parameters from the respective function template where, for each template parameter PP in the template parameter list of the function template, a corresponding template argument AA is formed. If PP declares a parameter pack, then AA is the pack expansion PP... (14.5.3); otherwise, AA is the id-expression PP.

If the rewrite produces an invalid type, then P is not at least as specialized as A.

## 14.4 Type equivalence [temp.type]

Two template-ids refer to the same class, function, or variable if

- (1.1) — their template-names, operator-function-ids, or literal-operator-ids refer to the same template and

- (1.2) — their corresponding type template-arguments are the same type and

- (1.3) — their corresponding non-type template arguments of integral or enumeration type have identical values and

- (1.4) — their corresponding non-type template-arguments of pointer type refer to the same object or function or are both the null pointer value and

- (1.5) — their corresponding non-type template-arguments of pointer-to-member type refer to the same class member or are both the null member pointer value and

- (1.6) — their corresponding non-type template-arguments of reference type refer to the same object or function and

- (1.7) — their corresponding template template-arguments refer to the same template.

[ Example:

```
template<class E, int size> class buffer { /* ... */ };
buffer<char,2*512> x;
buffer<char,1024> y;
```

declares x and y to be of the same type, and

```
template<class T, void(err_fct)()> class list { /* ... */ };
list<int,&error_handler1> x1;
list<int,&error_handler1> x2;
list<int,&error_handler2> x3;
list<char,&error_handler2> x4;
```

declares x2 and x3 to be of the same type. Their type differs from the types of x1 and x4.

```
template<class T> struct X {};
template<class> struct Y {};
template<class T> using Z = Y<T>;
X<int> x, y;
X<Z<int> > z;
```

declares y and z to be of the same type. — end example]

2 If an expression e is type-dependent (14.6.2.2), decltype(e) denotes a unique dependent type. Two such decltype-specifiers refer to the same type only if their expressions are equivalent (14.5.6.1). [Note: However, such a type may be aliased, e.g., by a typedef-name. — end note]

## 14.5 Template declarations

1 A template-id, that is, the template-name followed by a template-argument-list shall not be specified in the declaration of a primary template declaration. [ Example:

```
template<class T1, class T2, int I> class X<T1, T2, I> {}; // error
template<class T1, int I> void sort(T1 data[I]); // error
```

— end example] [Note: However, this syntax is allowed in class template partial specializations (14.5.5). — end note]

2 For purposes of name lookup and instantiation, default arguments and noexcept-specifiers of function templates and default arguments and noexcept-specifiers of member functions of class templates are considered definitions; each default argument or noexcept-specifier is a separate definition which is unrelated to the function template definition or to any other default arguments or noexcept-specifiers. For the purpose of instantiation, the substatements of a constexpr if statement (6.4.1) are considered definitions.

3 Because an alias-declaration cannot declare a template-id, it is not possible to partially or explicitly specialize an alias template.

### 14.5.1 Class templates

1 A class template defines the layout and operations for an unbounded set of related types.

2 [ Example: A single class template List might provide an unbounded set of class definitions: one class List<T> for every type T, each describing a linked list of elements of type T. Similarly, a class template Array describing a contiguous, dynamic array might be defined like this:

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

The prefix template<class T> specifies that a template is being declared and that a type-name T may be used in the declaration. In other words, Array is a parameterized type with T as its parameter. — end example]

3 When a member function, a member class, a member enumeration, a static data member or a member template of a class template is defined outside of the class template definition, the member definition is defined as a template definition in which the template-parameters are those of the class template. The names of the template parameters used in the definition of the member may be different from the template parameter names used in the class template definition. The template argument list following the class template name in the member definition shall name the parameters in the same order as the one used in the template parameter list of the member. Each template parameter pack shall be expanded with an ellipsis in the template argument list. [ Example:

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
— end example]

### 14.5.1.1 Member functions of class templates [temp.mem.func]

- 1 A member function of a class template may be defined outside of the class template definition in which it is declared. [ Example:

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

declares three function templates. The subscript function might be defined like this:

```
template<class T> T& Array<T>::operator[](int i) {
  if (i<0 || sz<=i) error("Array: range error");
  return v[i];
}
```

— end example]

- 2 The template-arguments for a member function of a class template are determined by the template-arguments of the type of the object for which the member function is called. [ Example: The template-argument for Array<T>::operator[]() will be determined by the Array to which the subscripting operation is applied.

```
Array<int> v1(20);
Array<dcomplex> v2(30);
v1[3] = 7; // Array<int>::operator[]()
v2[3] = dcomplex(7,8); // Array<dcomplex>::operator[]()
```

— end example]

### 14.5.1.2 Member classes of class templates [temp.mem.class]

- 1 A member class of a class template may be defined outside of the class template definition in which it is declared. [Note: The member class must be defined before its first use that requires an instantiation (14.7.1). For example,

```
template<class T> struct A {
  class B;
};
A<int>::B* b1; // OK: requires A to be defined but not A::B
template<class T> class A<T>::B { }; // OK: requires A::B to be defined
A<int>::B b2;
```

— end note]

### 14.5.1.3 Static data members of class templates [temp.static]

1 A definition for a static data member or static data member template may be provided in a namespace scope enclosing the definition of the static member's class template. [ Example:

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
— end example]

2 An explicit specialization of a static data member declared as an array of unknown bound can have a different bound from its definition, if any. [ Example:

```
template<> struct A {
    static int i[];
};
template <class T> int A<T>::i[4];    // 4 elements
template <> int A<int>::i[1] = { 1 };    // OK: 1 element
— end example]

### 14.5.1.4 Enumeration members of class templates [temp.mem.enum]

1 An enumeration member of a class template may be defined outside the class template definition. [ Example:

```
template<class T> struct A {
    enum E : T;
};
A<int> a;
template<class T> enum A<T>::E : T { e1, e2 };
A<int>::E e = A<int>::e1;
— end example]

### 14.5.2 Member templates [temp.mem]

1 A template can be declared within a class or class template; such a template is called a member template. A member template can be defined within or outside its class definition or class template definition. A member template of a class template that is defined outside of its class template definition shall be specified with the template-parameters of the class template followed by the template-parameters of the member template. [ Example:

```
template<class T> struct string {
    template<class T2> int compare(const T2&);
    template<class T2> string(const string<T2>& s) { /* ... */ }
};

template<class T> template<class T2> int string<T>::compare(const T2& s) {
}
— end example]
