
The is_nothrow_move_assignable type trait can be used to figure out whether a certain type can be move assigned without throwing exceptions. For class types, this means to check if the type has a move assignment operator that is marked with noexcept. Here is the entire implementation of move_assign_if_noexcept():

```cpp
template <typename T>
constexpr conditional_t<is_nothrow_move_assignable_v<T>, T&&, const T&>::type
move_assign_if_noexcept(T& t) noexcept
{
    return move(t);
}
```

The Standard Library defines alias templates for traits that have a type member, such as conditional. These have the same name as the trait, but are appended with _t. For example, the conditional_t<B,T,F> alias template for conditional<B,T,F>::type is defined by the Standard Library as follows:

```cpp
template <bool B, class T, class F>
using conditional_t = typename conditional<B,T,F>::type;
```

So, instead of writing this:

```cpp
conditional_t<is_nothrow_move_assignable_v<T>, T&&, const T&>::type
```

you can write this:

```cpp
conditional_t<is_nothrow_move_assignable_v<T>, T&&, const T&>
```

The move_assign_if_noexcept() function template can be tested as follows:

```cpp
class MoveAssignable
{
    public:
    MoveAssignable& operator=(const MoveAssignable&) {
        printIn("copy assign"); return *this;
    }
    MoveAssignable& operator=(MoveAssignable&&) {
        printIn("move assign"); return *this;
    }
};

class MoveAssignableNoexcept
{
    public:
    MoveAssignableNoexcept& operator=(const MoveAssignableNoexcept&) {
        printIn("copy assign"); return *this;
    }
    MoveAssignableNoexcept& operator=(MoveAssignableNoexcept&&) noexcept {
        printIn("move assign"); return *this;
    }
};

int main()
{
    MoveAssignable a, b;
    a = move_assign_if_noexcept(b);
    MoveAssignableNoexcept c, d;
    c = move_assign_if_noexcept(d);
}
```

This outputs the following:

```
copy assign
move assign
```

## Using Type Modification Type Traits

A number of type traits modify a given type. For example, the add_const type trait adds const to a given type, the remove_pointer type trait removes the pointer from a type, and so on. Here's an example:

```cpp
printIn(is_same_v<string, remove_pointer_t<string*>>);
```

The output is true.

Implementing such type modification traits yourself is not that hard. Here is an implementation of a my_remove_pointer type trait (slightly simplified):

```cpp
// my_remove_pointer class template
template <typename T> struct my_remove_pointer { using type = T; };
// Partial specialization for pointer types.
template <typename T> struct my_remove_pointer<T*> { using type = T; };
// Partial specialization for const pointer types.
template <typename T> struct my_remove_pointer<T* const> { using type = T; };
// Alias template for ease of use.
template <typename T> using my_remove_pointer_t = typename my_remove_pointer<T>::type;

int main()
{
    printIn(is_same_v<string, my_remove_pointer_t<string*>>);
}
```

## Using enable_if

The use of enable_if is based on a principle called substitution failure is not an error (SFINAE), an advanced feature of C++11. That principle states that a failure to specialize a function template for a given set of template parameters should not be seen as a compilation error. Instead, such specializations should just be removed from the function overload set. This section explains only the basics of SFINAE.

If you have a set of overloaded functions, you can use enable_if to selectively disable certain overloads based on some type traits. The enable_if trait is often used on the return types of your set of overloads, or with unnamed non-type template parameters. enable_if accepts two template parameters. The first is a Boolean, and the second is a type. If the Boolean is true, then the enable_if class template has a type alias that you can access using ::type. The type of this type alias is the type given as the second template parameter. If the Boolean is false, then there is no such type alias. Here is the implementation of this trait:

```cpp
template <bool B, class T = void> struct enable_if {};
```

```cpp
template <class T> struct enable_if<true, T> { typedef T type; };
```

The `same()` function template from an earlier section can be rewritten into overloaded `checkType()` function templates by using `enable_if` as follows. In this implementation, the `checkType()` functions return `true` or `false` depending on whether the types of the given values are the same. If you don't want to return anything from `checkType()`, you can remove the return statements and remove the second template argument for `enable_if`.

```cpp
template <typename T1, typename T2>
enable_if_t<is_same_v<T1, T2>, bool>
checkType(const T1& t1, const T2& t2)
{
    printIn("'{0}' and '{1}' are the same types.", t1, t2);
    return true;
}

template <typename T1, typename T2>
enable_if_t<!is_same_v<T1, T2>, bool>
checkType(const T1& t1, const T2& t2)
{
    printIn("'{0}' and '{1}' are different types.", t1, t2);
    return false;
}

int main()
{
    checkType(1, 32);
    checkType(1, 3.01);
    checkType("Test"s);
}
```

The output is the same as before:

```
'1' and '32' are the same types.
'1' and '3.01' are different types.
'3.01' and 'Test' are different types.
```

The code defines two overloads for `checkType()`. It uses `is_same_v` to check whether two types are the same. The result is given to `enable_if_t`. When the first argument to `enable_if_t` is true, `enable_if_t` has type `bool`; otherwise, there is no type. This is where SFINAE comes into play.

When the compiler starts to compile the first statement in `main()`, it tries to find a function `checkType()` that accepts two integer values. It finds the first `checkType()` function template overload and deduces that it can use an instance of this function template by making `T1` and `T2` both integers. It then tries to figure out the return type. Because both arguments are integers and thus the same types, `is_same_v<T1, T2>` is true, which causes `enable_if_t` to return `bool` to be type `bool`. With this instantiation, everything is fine, and thus the compiler adds this overload to the set of candidates. When it sees the second overload of `checkType()`, it again deduces that it can use an instance of this function template by making `T1` and `T2` both integers. However, when trying to figure out the return type, it finds out that `is_same_v<T1, T2>` is false. Because of this, `enable_if_t<false, bool>` does not represent a type, leaving that overload of `checkType()` without a return type. The compiler notices this error but does not yet generate a real compilation error because of SFINAE. It simply does not add this overload to the set of candidates. Thus, with the first statement in `main()`, the overload set contains one candidate `checkType()` function, so it’s clear which one the compiler will use.

When the compiler tries to compile the second statement in main(), it again tries to find a suitable checkType() function. It starts with the first checkType() and decides it can use that overload by setting T1 to type int and T2 to type double. It then tries to figure out the return type. This time, T1 and T2 are different types, which means that is_same_v<T1, T2> is false. Because of this, enable_if_t<false, bool> does not represent a type, leaving the function checkType() without a return type. The compiler notices this error but does not yet generate a real compilation error because of SFINAE. Instead, the compiler simply does not add this overload to the set of candidates. When the compiler sees the second checkType() function, it figures out that one works out fine because T1 and T2 are of different types, so is_same_v<T1, T2> is true, and thus enable_if_t<true, bool> is type bool. In the end, the overload set for the second statement in main() again contains only one overload, so it's clear which one the compiler will use.

If you don't want to clutter your return types with enable_if, then another option is to use enable_if with extra non-type template parameters. This makes the code easier to read. For example:

```cpp
template <typename T1, typename T2, enable_if_t<is_same_v<T1, T2>>* = nullptr>
bool checkType(const T1& t1, const T2& t2)
{
    println("'{}' and '{}' are the same types.", t1, t2);
    return true;
}
```

```cpp
template <typename T1, typename T2, enable_if_t<!is_same_v<T1, T2>>* = nullptr>
bool checkType(const T1& t1, const T2& t2)
{
    println("'{}' and '{}' are different types.", t1, t2);
    return false;
}
```

If you want to use enable_if on a set of constructors, you can't use it with the return type because constructors don't have a return type. In that case, you must use it with non-type template parameters, as shown earlier.

The enable_if syntax explained in this section was the state of the art prior to C++20. Since C++20, you should prefer to use concepts, discussed in Chapter 12. Notice the syntactic similarity between the earlier enable_if code and the following example using concepts. However, it's clear that the version using concepts is more readable.

```cpp
template <typename T1, typename T2> requires is_same_v<T1, T2>
bool checkType(const T1& t1, const T2& t2)
{
    println("'{}' and '{}' are the same types.", t1, t2);
    return true;
}
```

```cpp
template <typename T1, typename T2> requires !is_same_v<T1, T2>
bool checkType(const T1& t1, const T2& t2)
{
    println("'{}' and '{}' are different types.", t1, t2);
    return false;
}
```
