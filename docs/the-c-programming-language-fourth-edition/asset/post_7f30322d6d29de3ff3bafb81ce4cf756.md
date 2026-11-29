
```
p->real0():
```

If we unconditionally declare **operator->()**, we get a “-> used on a non-class pointer” error at instantiation time for the definition of **Smart_pointer<double>::operator->()**.

If we conditionally declare **operator->()** using **Enable_if**, if we use -> on a **smart_ptr<double>**, we get a “**Smart_ptr<double>::operator->()** not defined” error at the point of use of **Smart_ptr<double>::operator->()**.

In either case, we do not get an error unless we use -> on a **smart_ptr<T>** where **T** is not a class.

We have moved the error detection and reporting from the implementation of **smart_pointer<T>::operator->()** to its declaration. Depending on the compiler and especially on how deep in a nest of template instantiations the error happens, this can make a significant difference.

In general, it is preferable to specify templates precisely so as to detect errors early rather than relying on bad instantiations being caught. In this sense, we can see **Enable_if** as a variant of the idea of a concept (§24.3): it allows a more precise specification of the requirements of a template.

### 28.4.1 Use of Enable_if

For many uses, the functionality of **enable_if** is pretty ideal. However, the notation we have to use is often awkward. Consider:

```
Enable_if<Is_class<T>(),T>* operator->();
```

The implementation shows through rather dramatically. However, what is actually expressed is pretty close to the minimal ideal:

```
declare_if (Is_class<T>()) T* operator->(); // not C++
```

However, C++ does not have a declare_if construct for selecting declarations.

Using Enable_if to decorate the return type places it up front where you can see it and where it logically belongs, because it affects the whole declaration (not just the return type). However, some declarations do not have a return type. Consider two of vector's constructors:

```
template<typename T>
class vector {
public:
vector(size_t n, const T& val); // n elements of type T with value val
template<typename Iter>
vector(Iter b, Iter e); // initialize from [b:e)
// ...
};
```

This looks innocent enough, but the constructor taking a number of elements wrecks its usual havoc. Consider:

```
vector<int> v(10,20);
```

Is that 10 elements with the value 20 or an attempt to initialize from [10:20]? The standard requires the former, but the code above would naively pick the latter because an int-to-size_t conversion is required for the first constructor whereas the pair of ints is a perfect match for the template constructor. The problem is that I “forgot” to tell the compiler that the Iter type should be an iterator. However, that can be done:

```
template<typename T>
class vector {
public:
vector(size_t n, const T& val);
// n elements of type T with value val
template<typename Iter, typename = Enable_if<Input_iterator<Iter>(), Iter>>
vector(Iter b, Iter e);
// initialize from [b:e)
// ...
};
```

That (unused) default template argument will be instantiated because we certainly can’t deduce that unused template parameter. This implies that the declaration of vector(Iter,Iter) will fail unless Iter is an Input_iterator (§24.4.4).

I introduced the Enable_if as a default template argument because that is the most general solution. It can be used for templates without arguments and/or without return types. However, in this case, we could alternatively apply it to the constructor argument type:

```
template<typename T>
class vector {
public:
vector(size_t n, const T& val);
// n elements of type T with value val
template<typename Iter>
vector(Enable_if<Input_iterator<Iter>(), Iter> b, Iter e);
// initialize from [b:e)
// ...
};
```

The Enable_if techniques work for template functions (including member functions of class templates and specializations) only. The implementation and use of Enable_if rely on a detail in the rules for overloading function templates (§23.5.3.2). Consequently, it cannot be used to control declarations of classes, variables, or non-template functions. For example:

```
Enable_if<(version2_2_3<config),M_struct> * make_default() // error : not a template
{
return new Mystruct{};
}
```

```
template<typename T>
void f(const T& x)
{
Enable_if<(20<sizeof<T>),T> tmp = x;
// error : tmp is not a function
Enable_if<!(20<sizeof<T>),T&> tmp = *new T{x}; // error : tmp is not a function
// ...
}
```

For tmp, using Holder (§28.2) would almost certainly be cleaner anyway: if you had managed to construct that free-store object, how would you delete it?

798 Metaprogramming

Chapter 28

### Section 28.4.2 Implementing Enable_if

The implementation of Enable_if is almost trivial:

```
template<bool B, typename T = void>
struct std::enable_if {
typedef T type;
};
template<typename T>
struct std::enable_if<false, T> {};
// no ::type if B==false
```

```
template<bool B, typename T = void>
using Enable_if = typename std::enable_if<B,T>::type;
```

Note that we can leave out the type argument and get void by default.

For a language-technical explanation of how these simple declarations become useful as a fundamental construct see §23.5.3.2.

### 28.4.3 Enable_if and Concepts

We can use Enable_if for a wide variety of predicates, including many tests of type properties (§28.3.1.1). Concepts are among the most general and useful predicates we have. Ideally, we would like to overload based on concepts, but lacking language support for concepts, the best we can do is to use Enable_if to select based on constraints. For example:

```
template<typename T>
Enable_if<Ordered<T>()> fct(T*,T*); // optimized implementation
```

```
template<typename T>
Enable_if<!Ordered<T>()> fct(T*,T*); // nonoptimized implementation
```

Note that Enable_if defaults to void, so fct() is a void function. I'm not sure that using that default increases readability, but we can use fct() like this:

```
void f(vector<int>& vi, vector<complex<int>>& vc)
{
if (vi.size()==0 || vc.size()==0) throw runtime_error("bad fct arg");
fct(&vi.front(),&vi.back()); // call optimized
fct(&vc.front(),&vc.back()); // call nonoptimized
}
```

These calls are resolved as described because we can use < for an int but not for a complex<int>.

Enable_if resolves to void if we don't provide a type argument.

### 28.4.4 More Enable_if Examples

When using Enable_if, sooner or later we want to ask if a class has a member with a specific name and an appropriate type. For many of the standard operations, such as constructors and assignments, the standard library provides a type property predicate, such as is_copy_assignable and is_default_constructible (§35.4.1). However, we can build our own predicates. Consider the question “Can we call f(x) if x is of type X?” Defining has_f to answer that question gives an opportunity to demonstrate some of the techniques used and some of the scaffolding/boilerplate code provided internally in many template metaprogramming libraries (including parts of the standard library). First, define the usual class plus specialization to represent an alternative:

```
struct substitution_failure {}; // represent a failure to declare something

template<typename T>
struct substitution_succeeded : std::true_type
{};
template<>
struct substitution_succeeded<substitution_failure> : std::false_type
{};
```

Here, substitution_failure is used to represent a substitution failure (§23.5.3.2). We derive from std::true_type unless the argument type is substitution_failure.

800 Metaprogramming

Chapter 28

Obviously, `std::true_type` and `std::false_type` are types that represent the values `true` and `false`, respectively: `std::true_type::value == true`

`std::false_type::value == false`

We use `substitution_succeeded` to define the type functions we really want. For example, we might be looking for a function `f` that we can call as `f(x)`. For that, we can define `has_f`:

```
template<typename T>
struct has_f
: substitution_succeeded<typename get_f_result<T>::type>
{};
```

So, if `get_f_result<T>` yields a proper type (presumably the return type of a call of `f`), `has_f::value` is `true_type::value`, which is `true`. If `get_f_result<T>` doesn't compile, it returns `substitution_failure` and `has_f::value` is `false`.

So far, so good, but how do we get `get_f_result<T>` to be `substitution_failure` if somehow `f(x)` doesn't compile for a value `x` of type `X`? The definition that achieves that looks innocent enough:

```
template<typename T>
struct get_f_result {
private:
template<typename X>
static auto check(X const& x) -> decltype(f(x));
// can call f(x)
static substitution_failure check(...);
```
