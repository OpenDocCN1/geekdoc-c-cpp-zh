
```cpp
template<typename C>
    auto begin(C& c) -> decltype(c.begin());
template<typename C>
    auto begin(const C& c) -> decltype(c.begin());
template<typename C>
    auto end(C& c) -> decltype(c.end());
template<typename C>
    auto end(const C& c) -> decltype(c.end());

template<typename T, size_t N>        // for built-in arrays
    auto begin(T (&array)[N]) -> T*;
template<typename T, size_t N>
    auto end(T (&array)[N]) -> T*;
```

These functions are used by the range-for-statement (§9.5.1) but can of course also be used directly by users. For example:

```cpp
template<typename Cont>
void print(Cont& c)
{
    for(auto p=begin(c); p!=end(c); ++p)
        cout << *p << '\n';
}

void f()
{
    vector<int> v {1,2,3,4,5};
    print(v);

    int a[] {1,2,3,4,5};
    print(a);
}
```

Had I said c.begin() and c.end(), the call print(a) would have failed.

A user-defined container with member begin() and end() automatically gets nonmember versions when <iterator> is #included. To provide nonmember begin() and end() for a container, My_container, that doesn't have them, I have to write something like:

```cpp
template<typename T>
iterator<My_container<T>> begin(My_container<T>& c)
{
    return iterator<My_container<T>>(&c[0]);        // iterator to first element
}

template<typename T>
iterator<My_container<T>> end(My_container<T>& c)
{
    return iterator<My_container<T>>(&c[0]+c.size());    // iterator to last element
}
```

Here, I assume that passing the address of the first element is a way to create an iterator to the first element of `My_container` and that `My_container` has a `size()`.

## 33.4 Function Objects

Many of the standard algorithms take function objects (or functions) as arguments to control the way they work. Common uses are comparison criteria, predicates (functions returning `bool`), and arithmetic operations. In `<functional>`, the standard library supplies a few common function objects:

| Predicates (§iso.20.8.5, §iso.20.8.6, §iso.20.8.7) | |
|---|---|
| `p=equal_to<T>(x,y)` | `p(x,y)` means `x==y` when `x` and `y` are of type `T` |
| `p=not_equal_to<T>(x,y)` | `p(x,y)` means `x!=y` when `x` and `y` are of type `T` |
| `p=greater<T>(x,y)` | `p(x,y)` means `x>y` when `x` and `y` are of type `T` |
| `p=less<T>(x,y)` | `p(x,y)` means `x<y` when `x` and `y` are of type `T` |
| `p=greater_equal<T>(x,y)` | `p(x,y)` means `x>=y` when `x` and `y` are of type `T` |
| `p=less_equal<T>(x,y)` | `p(x,y)` means `x<=y` when `x` and `y` are of type `T` |
| `p=logical_and<T>(x,y)` | `p(x,y)` means `x&&y` when `x` and `y` are of type `T` |
| `p=logical_or<T>(x,y)` | `p(x,y)` means `x||y` when `x` and `y` are of type `T` |
| `p=logical_not<T>(x)` | `p(x)` means `!x` when `x` is of type `T` |
| `p=bit_and<T>(x,y)` | `p(x,y)` means `x&y` when `x` and `y` are of type `T` |
| `p=bit_or<T>(x,y)` | `p(x,y)` means `x|y` when `x` and `y` are of type `T` |
| `p=bit_xor<T>(x,y)` | `p(x,y)` means `x^y` when `x` and `y` are of type `T` |

For example:

```cpp
vector<int> v;
// ...
sort(v.begin(),v.end(),greater<int>());        // sort v into decreasing order
```

Such predicates are roughly equivalent to simple lambdas. For example:

```cpp
vector<int> v;
// ...
sort(v.begin(),v.end(),[](int a, int b) { return a>b; });    // sort v into decreasing order
```

Note that `logical_and` and `logical_or` always evaluate both their arguments (`&&` and `||` do not).

| Arithmetic Operations (§iso.20.8.4) | |
|---|---|
| `f=plus<T>(x,y)` | `f(x,y)` means `x+y` when `x` and `y` are of type `T` |
| `f=minus<T>(x,y)` | `f(x,y)` means `x-y` when `x` and `y` are of type `T` |
| `f=multiplies<T>(x,y)` | `f(x,y)` means `x*y` when `x` and `y` are of type `T` |
| `f=divides<T>(x,y)` | `f(x,y)` means `x/y` when `x` and `y` are of type `T` |
| `f=modulus<T>(x,y)` | `f(x,y)` means `x%y` when `x` and `y` are of type `T` |
| `f=negate<T>(x)` | `f(x)` means `-x` when `x` is of type `T` |

## 33.5 Function Adaptors

A function adaptor takes a function as argument and returns a function object that can be used to invoke the original function.

| Adaptors (§iso.20.8.9, §iso.20.8.10, §iso.20.8.8) | |
|---|---|
| `g=bind(f,args)` | `g(args2)` is equivalent to `f(args3)` where `args3` is obtained by replacing placeholders in `args` with arguments from `args2` for the use of placeholders, such as `_1`, `_2`, and `_3` |
| `g=mem_fn(f)` | `g(p,args)` means `p->f(args)` if `p` is a pointer and `p.mf(args)` if `p` is not; `args` is a (possibly empty) list of arguments |
| `g=not1(f)` | `g(x)` means `!f(x)` |
| `g=not2(f)` | `g(x,y)` means `!f(x,y)` |

The `bind()` and `mem_fn()` adaptors do argument binding, also called *Currying* or *partial evaluation*. These binders, and their deprecated predecessors (such as `bind1st()`, `mem_fun()`, and `mem_fun_ref()`), were heavily used in the past, but most uses seem to be more easily expressed using lambdas (§11.4).

### 33.5.1 bind()

Given a function and a set of arguments, `bind()` produces a function object that can be called with “the remaining” arguments, if any, of the function. For example:

```cpp
double cube(double);

auto cube2 = bind(cube,2);
```

A call `cube2()` will invoke `cube` with the argument `2`, that is, `cube(2)`. We don’t have to bind every argument of a function. For example:

```cpp
using namespace placeholders;

void f(int,const string&);
auto g = bind(f,2,_1);        // bind f()'s first argument to 2
f(2,"hello");
g("hello");                   // also calls f(2,"hello");
```

The curious `_1` argument to the binder is a placeholder telling `bind()` where arguments to the resulting function object should go. In this case, `g()`’s first argument is used as `f()`’s second argument.

The placeholders are found in the (sub)namespace `std::placeholders` that is part of `<functional>`. The placeholder mechanism is very flexible. Consider:

```cpp
f2("hello");
bind(f2,"hello");             // also calls f2("hello");
bind(f, 1, 2)("hello");       // also calls f(2,"hello");
bind(f, _2, _1)("hello",2);   // reverse order of arguments: also calls f(2,"hello");

auto g = [](const string& s, int i) { f(s); }; // reverse order of arguments
g("hello",2);                 // also calls f(2,"hello");
```

To bind arguments for an overloaded function, we have to explicitly state which version of the function we want to bind:

```cpp
int pow(int,int);
double pow(double,double);    // pow() is overloaded

auto pow2 = bind(pow,_1,2);              // error: which pow()?
auto pow2 = bind((double(*)(double,double))pow,_1,2); // OK (but ugly)
```

Note that bind() takes ordinary expressions as arguments. This implies that references are dereferenced before bind() gets to see them. For example:

```cpp
void incr(int& i)
{
    ++i;
}

void user()
{
    int i = 1;
    incr(i);                    // i becomes 2
    auto inc = bind(incr,_1);   // i stays 2; inc(i) incremented a local copy of i
    inc(i);
}
```

To deal with that, the standard library provides yet another pair of adaptors:

| reference_wrapper<T> (§iso.20.8.3) | |
|---|---|
| r=ref(t) | r is a reference_wrapper for T&; noexcept |
| r=cref(t) | r is a reference_wrapper for a const T&; noexcept |

This solves the “reference problem” for bind():

```cpp
void user()
{
    int i = 1;
    incr(i);                    // i becomes 2
    auto inc = bind(incr,_1);   // i becomes 3
    incr(ref(i));
}
```

This ref() is needed to pass references as arguments to threads because thread constructors are variadic templates (§42.2.2).

So far, I either used the result of bind() immediately or assigned it to a variable declared using auto. This saves me the bother of specifying the return type of a call of bind(). That can be useful because the return type of bind() varies with the type of function to be called and the argument values stored. In particular, the returned function object is larger when it has to hold values of bound parameters. However, we sometimes want to be specific about the types of the arguments required and the type of result returned. If so, we can specify them for a function (§33.5.3).
