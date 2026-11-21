# Partial Specialization

# 2. What is partial specialization? Give an example.

For class templates only, you can define partial specializations that don't have to fix all the primary (unspecialized) class template's parameters.

Here is an example from the C++ standard [C++98], in 14.5.4 [temp.class.spec]. The first template is the primary template class:

```
template<typename T1, typename T2, int I>
class A
{ };        // #1
```

We can specialize this for the case when T2 is a T1*:

```
template<typename T, int I>
class A<T, T*, I> { };        // #2
```

Or for the case when T1 is any pointer:

```
template<typename T1, typename T2, int I>
class A<T1*, T2, I> { };      // #3
```

Or for the case when T1 is int and T2 is any pointer and I is 5:

```
template<typename T>
class A<int, T*, 5> { };      // #4
```

Or for the case when T2 is any pointer:

```
template<typename T1, typename T2, int I>
class A<T1, T2*, I> { };      // #5
```

Declarations 2 through 5 declare partial specializations of the primary template. The compiler will then choose the appropriate template. From [C++98] section 14.5.4.1 comes the following:

```
A<int, int, 1> a1;     // uses #1
A<int, int*, 1> a2;    // uses #2,
                         // T is int,
                         // I is 1
A<int, char*, 5> a3;   // uses #4, T is char
A<int, char*, 1> a4;   // uses #5, T1 is int,
                         // T2 is char,
                         // I is 1
A<int*, int*, 2> a5;   // ambiguous:
                         // matches #3 and #5
```