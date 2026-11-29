
constructor. The problem is that I "forgot" to tell the compiler that the Iter type should be an iterator. However, that can be done:

```cpp
template<typename T>
class vector<T> {
public:
    vector(size_t n, const T& val); // n elements of type T with value val

    template<typename Iter, typename = Enable_if<is_input_iterator<Iter>>, Iter>
    // vector(Iter b, Iter e); // initialize from [b,e)
    // ...
};
```

That (unused) default template argument will be instantiated because we certainly can't deduce that unused template parameter. This implies that the declaration of vector<Iter> will fail unless Iter is an Input iterator (§24.4.4).

I introduced the Enable_if as a default template argument because that is the most general solution. It can be used for templates without arguments and/or without return types. However, in this case, we could alternatively apply it to the constructor argument type:

```cpp
template<typename T>
class vector<T> {
public:
    vector(size_t n, const T& val); // n elements of type T with value val

    template<typename Iter>
    vector(Enable_if<is_input_iterator<Iter>>, Iter> b, Iter e); // initialize from [b,e)
    // ...
};
};
```

The Enable_if techniques work for template functions (including member functions of class templates and specializations) only. The implementation and use of Enable_if rely on a detail in the rules for overloading function templates (§23.5.3.2). Consequently, it cannot be used to control declarations of classes, variables, or non-template functions. For example:

```cpp
Enable_if<version2_2_3<config>, M_struct> make_default()
{
    return new Mystruct();
}
```

```cpp
template<typename T>
void f(const T& x)
{
    Enable_if<!(20 < sizeof(T))> T tmp = x; // error: tmp is not a function
    Enable_if<!((20 < sizeof(T)), T)>& tmp = new T(x); // error: tmp is not a function
    // ...
}
```

For imp, using Holder (§28.2) would almost certainly be cleaner anyway: if you had managed to construct that free-store object, how would you delete it?

## 28.4.2 Implementing Enable_if

The implementation of Enable_if is almost trivial:

```cpp
template<bool B, typename T = void>
struct std::enable_if {
    typedef T type;
};
```

```cpp
template<typename T>
struct std::enable_if<false, T> { };    // no ::type if B==false
```

```cpp
template<bool B, typename T = void>
using Enable_if = typename std::enable_if<B,T>::type;
```

Note that we can leave out the type argument and get void by default.

For a language-technical explanation of how these simple declarations become useful as a fundamental construct see §23.5.3.2.

## 28.4.3 Enable_if and Concepts

We can use Enable_if for a wide variety of predicates, including many tests of type properties (§28.3.1.1). Concepts are among the most general and useful predicates we have. Ideally, we would like to overload based on concepts, but lacking language support for concepts, the best we can do is to use Enable_if to select based on constraints. For example:

```cpp
template<typename T>
Enable_if<Ordered<T>()> fct(T*, T*);    // optimized implementation
```

```cpp
template<typename T>
Enable_if<!Ordered<T>()> fct(T*, T*);    // nonoptimized implementation
```

Note that Enable_if defaults to void, so fct() is a void function. I’m not sure that using that default increases readability, but we can use fct() like this:

```cpp
void f(vector<int>& vi, vector<complex<int>>& vc)
{
    if (vi.size()==0 || vi.size()==0) throw runtime_error("bad fct arg");
    fct(&vi.front(),&vi.back());        // call optimized
    fct(&vc.front(),&vc.back());        // call nonoptimized
}
```

These calls are resolved as described because we can use < for an int but not for a complex<int>. Enable_if resolves to void if we don’t provide a type argument.

## 28.4.4 More Enable_if Examples

When using Enable_if, sooner or later we want to ask if a class has a member with a specific name and an appropriate type. For many of the standard operations, such as constructors and assignments, the standard library provides a type property predicate, such as is_copy_assignable and is_default_constructible (§35.4.1). However, we can build our own predicates. Consider the question "Can we call f(x) if x is of type X?" Defining has_f to answer that question gives an opportunity to demonstrate some of the techniques used and some of the scaffolding/boilerplate code provided internally in many template metaprogramming libraries (including parts of the standard library). First, define the usual class plus specialization to represent an alternative:

```cpp
struct substitution_failure { // to represent a failure to declare something
    template<typename T>
    struct substitution_succeeded : std::true_type
    {};
};
```

```cpp
template<>
struct substitution_succeeded<substitution_failure> : std::false_type
{};
```

Here, substitution_failure is used to represent a substitution failure (§23.5.3.2). We derive from std::true_type unless the argument type is substitution_failure. Obviously, std::true_type and std::false_type are types that represent the values true and false, respectively:

```
std::true_type::value == true
std::false_type::value == false
```

We use substitution_succeeded to define the type functions we really want. For example, we might be looking for a function f that we can call as f(x). For that, we can define has_f:

```cpp
template<typename T>
struct has_f
    : substitution_succeeded<typename get_f_result<T>::type>
{};
```

So, if get_f_result<T> yields a proper type (presumably the return type of a call of f), has_f::value is true_type::value, which is true. If get_f_result<T> doesn't compile, it returns substitution_failure and has_f::value is false.

So far, so good, but how do we get get_f_result<T> to be substitution_failure if somehow f(x) doesn't compile for a value x of type X? The definition that achieves that looks innocent enough:

```cpp
template<typename T>
struct get_f_result {
    private:
        template<typename X>
        static auto check(X const& x) -> decltype(f(x)); // can call f(x)
        static substitution_failure check(...); // cannot call f(x)
    public:
        using type = decltype(check(std::declval<T>()));
};
```

We simply declare a function check so that check(x) has the same return type as f(x). Obviously, that won't compile unless we can call f(x). So, that declaration of check fails if we can't call f(x). In that case, because substitution failure is not an error (SFINAE; §23.5.3.2), we get the second definition of check(), which has substitution_failure as its return type. And, yes, this elaborate piece of trickery fails if our function f was declared to return a substitution_failure.

Note that decltype() does not evaluate its operand.

We managed to turn what looked like a type error into the value false. It would have been simpler if the language had provided a primitive (built-in) operation for doing that conversion; for example,

```
is_valid()); // can f(x) be compiled?
```

However, a language cannot provide everything as a language primitive. Given the scaffolding code, we just have to provide conventional syntax:

```cpp
template<typename T>
constexpr bool Has_f()
{
    return has_f<T>::value;
}
```

Now, we can write:

```cpp
template<typename T>
class X {
    // ...
    Enable_if<Has_f<T>()> use_if(const T&)
    {
        // ...
        f();
        // ...
    }
    // ...
};
```

X<T> has a member use_if() if and only if f(t) can be called for a value t.

Note that we cannot simply write:

```
if (Has_f<decltype(D)>() && f(t));
```

The call f(t) will be type checked (and has fail type checking) even if Has_f<decltype(D)>() returns false.

Given the technique used to define Has_f, we can define Has_foo for any operation or member foo we can think of. The scaffolding is 14 lines of code for each foo. This can get repetitive but is not difficult.

This implies that Enable_if<> allows us to choose among overloaded templates based on just about any logical criteria for argument types. For example, we can define a Has_not_equals() type function to check if != is available and use it like this:

```cpp
template<typename Iter, typename Val>
Enable_if<Has_not_equals<Iter>(), Iter> find(Iter first, Iter last, Val v)
{
    while (first != last && *first == v)
        ++first;
    return first;
}
```
