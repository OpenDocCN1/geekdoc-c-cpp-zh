
```cpp
auto temp(F f, A a) -> Result_of<F(A)>
{
    // ...
}
```

```cpp
void f4()
{
    temp(ff, 1);
    temp(fx, 'a');
    temp(Fct(), "Ulysses");
}
```

Note that the function ff is converted to a pointer function in the call, so the reliance on pointers to functions in Result_of isn't as odd as it may seem at first.

```cpp
declval() (§iso.20.2.4)
```

```cpp
declval<T>()
```

Returns an rvalue for T: `typename add_r_value_reference<T>::type`; never use a return value of `declval`

The `declval()` type function is unusual in the standard library because it is actually a function (without users needing to wrap it). It returns a value that must never be used. The intent is to use `declval<X>` as a type where the type of a variable of type X is needed. For example: `template<typename T, size_t N>`

```cpp
void array<T,N>::swap(array& y)
noexcept(noexcept(swap(declval<T&>(), declval<T&>())))
{
    for (int i=0; i<y.size(); ++i)
        swap((*this)[i], y[i]);
}
```

See also the definition of `common_type`.

## 35.5 Minor Utilities

These utilities are minor in size, but not in importance. They don’t fit into a larger grouping.

### 35.5.1 move() and forward()

In `<utility>`, we find some of the most useful small functions: Other Transformations (§iso.20.9.7.6)

- `x2=forward(x)` : x2 is an rvalue; x may not be an lvalue; noexcept
- `x2=move(x)` : x2 is an rvalue; noexcept
- `x2=move_if_noexcept(x)` : If x can be moved, x2=move(x); otherwise x2=x; noexcept

A `move()` is simply a cast to an rvalue:

```cpp
template<typename T>
Remove_reference<T>&& move(T&& t) noexcept
{
    return static_cast<Remove_reference<T>&&>(t);
}
```

In my opinion, `move()` should have been called `rvalue()`, because it doesn't actually move anything.

Instead, it produces an rvalue for its argument, so that the object referred to can be moved from.

A `move()` is used to tell the compiler that an object will not be used anymore in a context, so that its value can be moved and an empty object left behind. The simplest example is the implementation of `swap()` (§35.5.2).

A `forward()` produces an rvalue from an rvalue only:

```cpp
template<typename T>
T&& forward(Remove_reference<T>&& t) noexcept
{
    return static_cast<T&&>(t);
}
```

```cpp
template<typename T>
T&& forward(Remove_reference<T>&& t) noexcept;
{
    static_assert(!Is_lvalue_reference<T>, "forward of lvalue");
    return static_cast<T&&>(t);
}
```

This pair of `forward()` functions are meant always to be available together, and selection between them should be done by overload resolution. In that case, any lvalue goes to the first version and every rvalue to the second. For example:

```cpp
int i = 7;
forward(i); // call first version
forward(7); // call second version
```

The assert is there for programmers who are too clever for their own good and call the second version with an explicit template argument and an lvalue.

The archetypical use of `forward()` is for “perfect forwarding” of an argument from one function to another (§23.5.2.1, §28.6.3). The standard-library `make_shared<T>(x)` (§34.3.2) is a good example.

Use `move()` when the intent is to “steal the representation” of an object with a move operation, and use `forward()` for forwarding. Thus, `forward(x)` is safe, whereas `move(x)` marks x for destruction so that `move(x)` should be used with care. The only safe use of an x after a `move(x)` is destruction or as a target for an assignment. Obviously a particular type could provide further guarantees, and ideally the class’s invariant is left intact. However, don’t rely on that unless you really know.

### 35.5.2 swap()

In `<utility>`, the standard library provides a general `swap()` and a specialization for built-in arrays: Other Transformations (§iso.20.2.2)

- `swap(x, y)` : Exchange the values of x and y; x and y are passed as non-const references; noexcept if x’s and y’s copy operations are noexcept
- `swap(a1n, a2n)` : a1n and a2n are passed as references to arrays: `T(&)[N]`; noexcept if `*a1n` and `*a2n`’s copy operations are noexcept

The relatively obvious implementation of `swap()` is:

```cpp
template<typename T>
void swap(T& a, T& b) noexcept(Is_nothrow_move_constructible<T>() && Is_nothrow_move_assignable<T>())
{
    T tmp {move(a)};
    a = move(b);
    b = move(tmp);
}
```

This implies that `swap()` cannot be used to exchange rvalues:

```cpp
vector<int> v1 {1, 2, 3, 4};
swap(v, vector<int>{}); // error: second argument is an rvalue
v.clear(); // clearer (less obscure)
```

### 35.5.3 Relational Operators

In `<utility>`, we find relational operators for arbitrary types in a sub-namespace `rel_ops`: Relational Operators in `std::rel_ops` (§iso.20.2.1)

- `x != y` : `!(x == y)`
- `x > y` : `y < x`
- `x <= y` : `!(y < x)`
- `x >= y` : `!(x < y)`

This requires that the programmer has made sure that `x == y` and `x < y` work.

For example:

```cpp
struct Val {
    double d;
    bool operator==(Val v) const { return v.d == d; }
};

void my_algo(vector<Val>& vv)
{
    using namespace std::rel_ops;
    for (int i=0; i<vv.size(); ++i)
        if (0 > vv[i]) vv[i] = abs(vv[i]); // OK: > from rel_ops
}
```

It can be hard to use `rel_ops` without polluting a namespace. In particular:

```cpp
namespace Mine {
struct Val {
    double d;
    bool operator==(Val v) const { return v.d == d; }
};
using namespace std::rel_ops;
}
```

This could expose the perfectly general templates from `rel_ops` to be found by argument-dependent lookup (§14.2.4) and applied to types for which they may be inappropriate. A safer approach is to place using-directives in local scopes.

### 35.5.4 Comparing and Hashing type_info

In `<typeindex>`, the standard library provides support for comparing and hashing `type_index`es. A `type_index` is created from a `type_info` (§22.5), specifically to allow such comparison and hashing.

**type_index Operations (§iso.20.13)**

- `type_index ti {tinf};` : ti represents the `type_info` tinf; noexcept
- `ti == ti2` : ti and ti2 represent the same `type_info` (`*ti.tip == *ti2.tip`); noexcept
- `ti != ti2` : `!(ti == ti2)`; noexcept
- `ti < ti2` : `ti.tip->before(ti2.tip)`; noexcept
- `ti <= ti2` : `!ti2.tip->before(ti.tip)`; noexcept
- `ti > ti2` : `ti2.tip->before(ti.tip)`; noexcept
- `ti >= ti2` : `!ti.tip->before(ti2.tip)`; noexcept
- `n = ti.hash_code()` : `n = ti.tip->hash_code()`
- `p = ti.name()` : `p = ti.tip->name()`
- `hash<type_index>` : A specialization of `hash` (§31.4.3.4)

For example:

```cpp
unordered_map<type_index, type_info*> types;
// ...
types[type_index{something}] = &typeid(something);
```

## 35.6 Advice

1. Use `<chrono>` facilities, such as `steady_clock`, `duration`, and `time_point` for timing; §35.2.
2. Prefer `<clock>` facilities over `<ctime>` facilities; §35.2.
3. Use `duration_cast` to get durations in known units of time; §35.2.1.
4. Use `system_clock::now()` to get the current time; §35.2.3.
5. You can inquire about properties of types at compile time; §35.4.1.
6. Use `move(obj)` only when the value of obj cannot be used again; §35.5.1.
7. Use `forward()` for forwarding; §35.5.1.

# 36 Strings

> Prefer the standard to the offbeat.
> – Strunk & White

- Introduction
- Character Classification
  - Classification Functions
  - Character Traits
- Strings
  - string vs. C-Style Strings
  - Constructors
  - Fundamental Operations
  - String I/O
  - Numeric Conversions
  - STL-like Operations
  - The find Family
  - Substrings
- Advice

## 36.1 Introduction

The standard library offers character classification operations in `<cctype>` (§36.2), strings with associated operations in `<string>` (§36.3), regular expression matching in `<regex>` (Chapter 37), and support for C-style strings in `<cstring>` (§43.4). Handling of different character sets, encodings, and conventions (locales) is discussed in Chapter 39.

A simplified string implementation is presented in §19.3.

## 36.2 Character Classification

The standard library provides classification functions to help users to manipulate strings (and other character sequences) and traits specifying properties of a character type to help implementers of operations on strings.

### 36.2.1 Classification Functions

In `<cctype>`, the standard library provides functions to classify the characters from the basic execution character set:

**Character Classification**
