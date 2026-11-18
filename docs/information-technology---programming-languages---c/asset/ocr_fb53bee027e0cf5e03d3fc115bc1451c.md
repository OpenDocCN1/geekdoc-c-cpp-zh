declares three function templates. The subscript function might be defined like this:

```
```cpp
template<class T> T& Array<T>::operator[](int i) {
    if (i < 0 || sz <= i) error("Array: range error");
    return v[i];
}
```
```

— end example]

2 The template-arguments for a member function of a class template are determined by the template-arguments of the type of the object for which the member function is called. [Example: the template-argument for Array<T>::operator[] will be determined by the Array to which the subscripting operation is applied.

```
```cpp
Array<int> v1(20);
Array<complex> v2(30);

v1[3] = 7;            // Array<int>::operator[]()
v2[3] = dcomplex(7,8); // Array<dcomplex>::operator[]()
```
```

— end example]

# 14.5.1.2 Member classes of class templates [temp.mem.class]

1 A class member of a class template may be defined outside the class template definition in which it is declared. [Note: The class member must be defined before its first use that requires an instantiation (14.7.1). For example,

```
```cpp
template<class T> struct A {
    class B;
};
A<int>::B b1;        // OK: requires A to be defined but not A::B
template<> class A<char>::B {}; // OK: requires A::B to be defined
A<int>::B b2;        // OK: requires A::B to be defined
```
```

— end note]

# 14.5.1.3 Static data members of class templates [temp.static]

1 A definition for a static data member may be provided in a namespace scope enclosing the definition of the static member's class template. [Example:

```
```cpp
template<class T> class X {
    static T s;
};
template<class T> T X<T>::s = 0;
```
```

— end example]

2 An explicit specialization of a static data member declared as an array of unknown bound can have a different bound from its definition, if any. [Example:

```
```cpp
template <class T> struct A {
    static int i[];
};
template <class T> int A<T>::i[4]; // 4 elements
template <> int A<int>::i[1] = { 1 }; // OK: 1 element
```
```