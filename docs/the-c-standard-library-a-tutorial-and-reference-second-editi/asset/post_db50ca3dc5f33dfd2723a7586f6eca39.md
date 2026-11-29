
| Trait | Effect |
| :--- | :--- |
| `remove_const<T>` | Corresponding type without const |
| `remove_volatile<T>` | Corresponding type without volatile |
| `remove_cv<T>` | Corresponding type without const and volatile |
| `add_const<T>` | Corresponding const type |
| `add_volatile<T>` | Corresponding volatile type |
| `add_cv<T>` | Corresponding const volatile type |
| `make_signed<T>` | Corresponding signed nonreference type |
| `make_unsigned<T>` | Corresponding unsigned nonreference type |
| `remove_reference<T>` | Corresponding nonreference type |
| `add_lvalue_reference<T>` | Corresponding lvalue reference type (rvalues become lvalues) |
| `add_rvalue_reference<T>` | Corresponding rvalue reference type (lvalues remain lvalues) |
| `remove_pointer<T>` | Referred type for pointers (same type otherwise) |
| `add_pointer<T>` | Type of pointer to corresponding nonreference type |

Table 5.16. Traits for Type Modifications

whereas type const int& might be reduced and/or extended:

```
typedef const int& T;
// const int&
add_const<T>::type // const int&
add_lvalue_reference<T>::type // const int& (yes, lvalue remains lvalue)
add_rvalue_reference<T>::type // const int&
make_signed<T>::type // undefined behavior
make_unsigned<T>::type // undefined behavior
remove_const<T>::type // const int
remove_reference<T>::type // const int
remove_pointer<T>::type // const int&
```

Note again that a reference to a constant type is not constant, so you can't remove constness. Note that add_pointer<> implies the application of remove_reference<>. However, make_signed<> and make_unsigned<> require that the arguments be either integral or enumeration types, except bool, so passing references results in undefined behavior.

Note that add_lvalue_reference<> converts an rvalue reference into an lvalue reference, whereas add_rvalue_reference<> does not convert an lvalue reference into an rvalue reference (the type remains as it was). Thus, to convert an lvalue into an rvalue reference, you have to call:

```
add_rvalue_reference<remove_reference<T>::type>::type
```

## Other Type Traits

Table 5.17 lists all remaining type traits. They query special properties, check type relations, or provide more complicated type transformations.

| Trait | Effect |
| :--- | :--- |
| `rank<T>` | Number of dimensions of an array type (or 0) |
| `extent<T, I=0>` | Extent of dimension I (or 0) |
| `remove_extent<T>` | Element types for arrays (same type otherwise) |
| `remove_all_extents<T>` | Element type for multidimensional arrays (same type otherwise) |
| `underlying_type<T>` | Underlying type of an enumeration type (see Section 3.1.13, page 32) |
| `decay<T>` | Transfers to corresponding "by-value" type |
| `enable_if<B, T=void>` | Yields type T only if bool B is true |
| `conditional<B, F, T>` | Yields type T if bool B is true and type F otherwise |
| `common_type<T1,...>` | Common type of all passed types |
| `result_of<F, ArgTypes>` | Type of calling F with argument types ArgTypes |
| `alignment_of<T>` | Equivalent to `alignof(T)` |
| `aligned_storage<Len>` | Type of Len bytes with default alignment |
| `aligned_storage<Len, Align>` | Type of Len bytes aligned according to a divisor of size_t Align |
| `aligned_union<Len, Types...>` | Type of Len bytes aligned for a union of Types... |

Table 5.17. Other Type Traits

The traits that deal with ranks and extents allow you to deal with (multidimensional) arrays.

For example:

```
rank<int>::value // 0
rank<int[1]>::value // 1
rank<int[5]>::value // 1
rank<int[1][7]>::value // 2
rank<int[5][7]>::value // 2
extent<int>::value // 0
extent<int[1]>::value // 0
extent<int[5]>::value // 5
extent<int[1][7]>::value // 0
extent<int[5][7]>::value // 5
extent<int[1][7], 1>::value // 7
extent<int[5][7], 1>::value // 7
extent<int[5][7], 2>::value // 0
remove_extent<int>::type // int
remove_extent<int[1]>::type // int
remove_extent<int[5]>::type // int
remove_extent<int[1][7]>::type // int[7]
remove_extent<int[5][7]>::type // int[7]
remove_all_extents<int>::type // int
remove_all_extents<int[]>::type // int
remove_all_extents<int[5]>::type // int
remove_all_extents<int[7]>::type // int
remove_all_extents<int[5][7]>::type // int
```

Trait `decay<>` provides the ability to convert a type T into its corresponding type when this is passed by value. Thus, it converts array and function types into pointers as well as lvalues into rvalues, including removing const and volatile. See Section 5.1.1, page 65, for an example of its use.

As introduced in Section 5.4.1, page 124, `common_type<>` provides a common type for all passed types (may be one, two, or more type arguments).

### 5.4.3 Reference Wrappers

Class `std::reference_wrapper`, declared in `<functional>`, is used primarily to “feed” references to function templates that take their parameter by value. For a given type T, this class provides `ref()` for an implicit conversion to `T&` and `cref()` for an implicit conversion to `const T&`, which usually allows function templates to work on references without specialization.

For example, after a declaration such as

```
template <typename T>
void foo (T val);
```

by calling

```
int x;
foo (std::ref(x));
```

T becomes `int&`, whereas by calling

```
int x;
foo (std::cref(x));
```

T becomes `const int&`.

This feature is used by the C++ standard library at various places. For example:

- `make_pair()` uses this to be able to create a pair<> of references (see Section 5.11.1, page 66).
- `make_tuple()` uses this to be able to create a tuple<> of references (see Section 5.1.2, page 70).
- Binders use this to be able to bind references (see Section 10.2.2, page 491).
- Threads use this to pass arguments by reference (see Section 18.2.2, page 971).

Note also that class `reference_wrapper` allows you to use references as first-class objects, such as element in arrays or STL containers:

```
std::vector<MyClass> coll; // Error
std::vector<std::reference_wrapper<MyClass>> coll; // OK
```

See Section 7.11, page 391, for details.

### 5.4.4 Function Type Wrappers

Class `std::function<>`, declared in `<functional>`, provides polymorphic wrappers that generalize the notion of a function pointer. This class allows you to use callable objects (functions, member functions, function objects, and lambdas; see Section 4.4, page 54) as first-class objects.

For example:

```
void func (int x, int y);
// initialize collections of tasks:
std::vector<std::function<void(int,int)>> tasks;
tasks.push_back(func);
tasks.push_back([](int x, int y) {
    ...
});
```

// call each task:

```
for (std::function<void(int,int)> f : tasks) {
    f(33,66);
}
```

When member functions are used, the object they are called for has to be the first argument:

```
class C {
public:
    void memfunc (int x, int y) const;
};
std::function<void(const C&,int,int)> mf;
mf = &C::memfunc;
C c(42,77);
```

Another application of this is to declare functions that return lambdas (see Section 3.1.10, page 31).

Note that performing a function call without having a target to call throws an exception of type `std::bad_function_call` (see Section 4.3.1, page 43):

```
std::function<void(int,int)> f;
f(33,66); // throws std::bad_function_call
```

## 5.5 Auxiliary Functions

The C++ standard library provides some small auxiliary functions that process minimum and maximum, swap values, or provide supplementary comparison operators.

### 5.5.1 Processing the Minimum and Maximum

Table 5.18 lists the utility functions `<algorithm>` provides to process the minimum and/or maximum of two or more values. All minmax() functions and all functions for initializer lists are provided since C++11.

| Operation | Effect |
|---|---|
| min(a, b) | Returns the minimum of a and b, comparing with < |
| min(a, b, cmp) | Returns the minimum of a and b, comparing with cmp |
| min(initlist) | Returns the minimum in initlist, comparing with < |
| min(initlist, cmp) | Returns the minimum in initlist, comparing with cmp |
| max(a, b) | Returns the maximum of a and b, comparing with < |
| max(a, b, cmp) | Returns the maximum of a and b, comparing with cmp |
| max(initlist) | Returns the maximum in initlist, comparing with < |
| max(initlist, cmp) | Returns the maximum in initlist, comparing with cmp |
| minmax(a, b) | Returns the minimum and maximum of a and b, comparing with < |
| minmax(a, b, cmp) | Returns the minimum and maximum of a and b, comparing with cmp |
| minmax(initlist) | Returns the minimum and maximum of initlist comparing with < |
| minmax(initlist, cmp) | Returns the minimum and maximum of initlist comparing with cmp |

Table 5.18. Operations to Process Minimum and Maximum

The function minmax() returns a pair<> (see Section 5.1.1, page 60), where the first value is the minimum, and the second value is the maximum.

For the versions with two arguments, min() and max() return the first element if both values are equal. For initializer lists, min() and max() return the first of multiple minimum or maximum elements. minmax() returns the pair of a and b for two equal arguments and the first minimum but the last maximum element for an initializer list. However, it is probably a good programming style not to rely on this.

Note that the versions taking two values return a reference; the versions taking initializer lists return copies of the values:

```
namespace std {
template <typename T>
const T& min (const T& a, const T& b);
template <typename T>
T min (initializer_list<T> initlist);
...
}
```
