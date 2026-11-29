
## 794 Metaprogramming

## Chapter 28

```cpp
return (i<2)?1:fac(i-1);
}
```

```cpp
constexpr int x6 = fac(6);
```

I find this clearer than the function template expression of the idea, but tastes vary and there are algorithms that are best expressed by separating the terminating case from the general case. The non-template version is marginally easier for a compiler to handle. The run-time performance will, of course, be identical.

The constexpr version can be used for both compile-time and run-time evaluation. The template (metaprogramming) version is for compile-time use only.

### 28.3.2.1 Recursion Using Classes

Iteration involving more complicated state or more elaborate parameterization can be handled using classes. For example, the factorial program becomes:

```cpp
template<int N>
struct Fac {
static const int value = N*Fac<N-1>::value;
};
```

```cpp
template<>
struct Fac<1> {
static const int value = 1;
};
```

```cpp
constexpr int x7 = Fac<7>::value;
```

For a more realistic example, see §28.5.2.

### 28.3.3 When to Use Metaprogramming

Using the control structures described here, you can compute absolutely everything at compile time (translation limits permitting). The question remains: Why would you want to? We should use these techniques if and when they yield cleaner, better-performing, and easier-to-maintain code than alternative techniques. The most obvious constraint on metaprogramming is that code depending on compiled uses of templates can be hard to read and very hard to debug. Nontrivial uses of templates can also impact compile times. If you have a hard time understanding what is going on in code requiring complicated patterns of instantiation, so might the compiler. Worse still, so may the programmer who gets to maintain your code.

Template metaprogramming attracts clever people:

- Partly, that's because metaprogramming allows us to express things that simply can't be done at the same level of type safety and run-time performance. When the improvements are significant and the code maintainable, these are good – sometimes even compelling – reasons.
- Partly, that's because metaprogramming allows us to show off our cleverness. Obviously, that is to be avoided.

How would you know that you have gone too far with metaprogramming? One warning sign that I use is an urge to use macros (§12.6) to hide “details” that have become too ugly to deal with directly. Consider:

```cpp
#define IF(c,x,y) typename std::conditional<(c),x,y>::type
```

Is this going too far? It allows us to write

```cpp
IF(cond,Cube,Square) z;
```

rather than

```cpp
typename std::conditional<(cond),Cube,Square>::type z;
```

I have biased the question by using the very short name IF and the long form std::conditional.

### Section 28.3.3 When to Use Metaprogramming

Similarly, a more complex condition would almost equalize the number of characters used. The fundamental difference is that I have to write typename and ::type to use the standard’s terminology.

That exposes the template implementation technique. I would like to hide that, and the macro does.

However, if many people need to collaborate and programs get large, a bit of verbosity is preferable to a divergence of notations.

Another serious argument against the IF macro is that its name is misleading: conditional is not a “drop-in replacement” for a conventional if. That ::type represents a significant difference: conditional selects between types; it does not directly alter control flow. Sometimes it is used to select a function and thus represent a branch in a computation; sometimes it is not. The IF macro hides an essential aspect of its function. Similar objections can be leveled at many other “sensible” macros: they are named for some programmer’s particular idea of their use, rather than reflecting fundamental functionality.

In this case, the problems of verbosity, of the implementation details leaking out, and of poor naming are easily handled by a type alias (**Conditional**; §28.2.1). In general, look hard for ways to clean up the syntax presented to users without inventing a private language. Prefer systematic techniques, such as specialization and the use of aliases, to macro hackery. Prefer **constexpr** functions to templates for compile-time computation and hide template metaprogramming implementation details in **constexpr** functions whenever feasible (§28.2.2).

Alternatively, we can look at the fundamental complexity of what we are trying to do:

- [1] Does it require explicit tests?
- [2] Does it require recursion?
- [3] Can we write concepts (§24.3) for our template arguments?

If the answer to question [1] or [2] is “yes” or the answer to question [3] is “no,” we should consider whether there may be maintenance problems. Maybe some form of encapsulation is possible?

Remember that complexities of a template implementation become visible to users (“leak out”) whenever an instantiation fails. Also, many programmers do look into header files where every detail of a metaprogram is immediately exposed.

### 28.4 Conditional Definition: Enable_if

When we write a template, we sometimes want to provide an operation for some template arguments, but not for others. For example:

```cpp
template<typename T>
class Smart_pointer {
// ...
T& operator*(); // return reference to whole object
T* operator->(); // select a member (for classes only)
// ...
}
```

If T is a class, we should provide operator->(), but if T is a built-in type, we simply cannot do so (with the usual semantics). Therefore, we want a language mechanism for saying, “If this type has this property, define the following.” We might try the obvious:

```cpp
template<typename T>
class Smart_pointer {
// ...
T& operator*(); // return reference to whole object
if (Is_class<T>()) T* operator->(); // syntax error
// ...
}
```

However, that does not work. C++ does not provide an if that can select among definitions based on a general condition. But, as with Conditional and Select (§28.3.1), there is a way. We can write a somewhat curious type function to make the definition of operator->() conditional. The standard library (in <type_traits>) provides enable_if for that. The Smart_pointer example becomes:

```cpp
template<typename T>
class Smart_pointer {
 // ...
 T& operator*(); // return reference to whole object
 Enable_if<Is_class<T>(),T>* operator->(); // select a member (for classes only)
 // ...
}
```

As usual, I have used type aliases and constexpr functions to simplify the notation:

```cpp
template<bool B, typename T>
using Enable_if = typename std::enable_if<B,T>::type;
template<typename T> bool Is_class()
{
 return std::is_class<T>::value;
}
```

If Enable_if's condition evaluates to true, its result is its second argument (here, T). If Enable_if's condition evaluates to false, the whole function declaration of which it is part is completely ignored. In this case, if T is a class, we get a definition of operator->() returning a T*, and if it is not, we don’t declare anything.

Given the definition of Smart_pointer using Enable_if, we get:

```cpp
void f(Smart_pointer<double> p, Smart_pointer<complex<double>> q)
{
auto d0 = *p; // OK
auto c0 = *q; // OK
auto d1 = q->real(); // OK
auto d2 = p->real(); // error : p doesn’t point to a class object
// ...
}
```

You may consider Smart_pointer and operator->() exotic, but providing (defining) operations conditionally is very common. The standard library provides many examples of conditional definition, such as Alloc::size_type (§34.4.2) and pair being movable if both of their elements are (§34.2.4.1).

The language itself defines -> only for pointers to class objects (§8.2).

### Section 28.4 Conditional Definition: Enable_if

In this case, the elaboration of the declaration of operator->() with Enable_if simply changes the kind of error we get from examples, such as
