
This does not introduce any new overhead. Better yet, the standard-library swap() uses move semantics, so we may see a speedup (§35.5.2).

In this example, operator < is used for comparison. However, not every type has a < operator. This limits the use of this version of sort(), but the limitation is easily avoided by adding an argument (see §25.2.3). For example:

```
template<typename T, typename Compare = std::less<T>>
void sort(vector<T>& v)
    // Shell sort (Knuth, Vol. 3, pg. 84)
{
  Compare cmp;          // make a default Compare object
  const size_t n = v.size();

  for (int gap=n/2; 0<gap; gap/=2)
    for (int i=gap; i<n; ++i)
      for (int j=i-gap; 0<=j; j-=gap)
        if (cmp(v[j+gap],v[j]))
          swap(v[j],v[j+gap]);
}
```

We can now sort using the default comparison operation (<) or supply our own:

```
struct No_case {
  bool operator()(const string& a, const string& b) const; // compare case insensitive
};
```

```
void f(vector<int>& vi, vector<string>& vs)
{
  sort(vi);             // sort(vector<int>&)
  sort<int,std::greater<int>>(vi); // sort(vector<int>&) using greater

  sort(vs);             // sort(vector<string>&)
  sort<string,No_case>(vs);        // sort(vector<string>&) using No_case
}
```

Unfortunately, the rule that only trailing template arguments can be specified leads us to have to specify (rather than deduce) the element type when we specify the comparison operations.

The explicit specification of function template arguments is explained in §23.5.2.

## 23.5.1 Function Template Arguments

Function templates are essential for writing generic algorithms to be applied to a wide variety of container types (§3.4.2, §32.2). The ability to deduce template arguments for a call from the function arguments is crucial.

A compiler can deduce type and non-type arguments from a call, provided the function argument list uniquely identifies the set of template arguments. For example:

```
template<typename T, int max>
struct Buffer {
    T buf[max];
    public:
        ...
};
```

```
template<typename T, int max>
T& lookup(Buffer<T,max>& b, const char* p);
Record& f(Buffer<string,128>& buf, const char* p)
{
    return lookup(buf,p); // use the lookup() where T is string and i is 128
}
```

Here, lookup()'s T is deduced to be string and max is deduced to be 128.

Note that class template parameters are never deduced. The reason is that the flexibility provided by several constructors for a class would make such deduction impossible in many cases and obscure in many more. Instead, specialization (§25.3) provides a mechanism for implicitly choosing between alternative definitions of a template. If we need to create an object of a deduced type, we can often do that by calling a function to do the deduction (and creation). For example, consider a simple variant of the standard library's make_pair() (§34.2.4.1):

```
template<typename T1, typename T2>
pair<T1,T2> make_pair(T1 a, T2 b)
{
    return (a,b);
}
```

```
auto x = make_pair(1,2); // x is a pair<int,int>
auto y = make_pair("New York",7.7); // y is a pair<string,double>
```

If a template argument cannot be deduced from the function arguments (§23.5.2), we must specify it explicitly. This is done in the same way that template arguments are explicitly specified for a template class (§25.2, §25.3). For example:

```
template<typename T>
T* create(); // make a T and return a pointer to it
```

```
void f()
{
    vector<int> v; // class, template argument int
    int* p = create<int>(); // function, template argument int
    int q = create(); // error: can't deduce template argument
}
```

This use of explicit specification to provide a return type for a function template is very common. It allows us to define families of object creation functions (e.g., create()) and conversion functions (e.g., §27.2.2). The syntax for static_cast, dynamic_cast, etc. (§11.5.2, §22.2.1), matches the explicitly qualified function template syntax.

Default template arguments can be used to simplify explicit qualification in some cases (§25.2.5.1).

## 23.5.2 Function Template Argument Deduction

A compiler can deduce a type template argument, T or TT, and a non-type template argument, I, from a template function argument with a type composed of the following constructs (§iso.14.8.2.1):

| T | const T | volatile T |
|---|---|---|
| T* | T& | T[constant_expression] |
| type[] | class_template_name<T> | class_template_name<> |
| TT<T> | T<> | T<> |
| T type::* | T T::* | type T::* |
| T (*)(args) | T (T::*)(args) | T (type::*)(args) |
| type (type::*)(args_TI) | T (T::*)(args_TI) | type (T::*)(args_TI) |
| T (type::*)(args_TI) | type (*)(args_TI) | |

Here, args_TI is a parameter list from which a T or an I can be determined by recursive application of these rules, and args is a parameter list that does not allow deduction. If not all parameters can be deduced in this way, a call is ambiguous. For example:

```
template<typename T, typename U>
void f(const T*, U(*)(U));
```

```
int g(int);
```

```
void h(const char* p)
{
 f(p,g); // T is char, U is int
 f(h,p); // error: can't deduce U
}
```

Looking at the arguments of the first call of f(), we easily deduce the template arguments. Looking at the second call of f(), we see that h() doesn't match the pattern U(*)(U) because h()'s argument and return types differ.

If a template parameter can be deduced from more than one function argument, the same type must be the result of each deduction. Otherwise, the call is an error. For example:

```
template<typename T>
void f(T i, T* p);
```

```
void g(int i)
{
 f(i,&i); // OK
 f(i,"Remember!"); // error, ambiguous: T is int or T is const char?
}
```

### 23.5.2.1 Reference Deduction

It can be useful to have different actions taken for lvalues and rvalues. Consider a class for holding an (integer,pointer) pair:

```
template<typename T>
class Xref {
public:
    Xref(int i, T* p)     // store a pointer: Xref is the owner
        :index(i), elem(p), owner(true)
    {}
    Xref(int i, T& r)     // store a pointer to r, owned by someone else
        :index(i), elem(&r), owner(false)
    {}
    Xref(int i, T&& r)    // move r into Xref, Xref is the owner
        :index(i), elem(new T(move(r))), owner(true)
    {}
    ~Xref()
    {
        if(owned) delete elem;
        // ...
    }
private:
    int index;
    T* elem;
    bool owned;
};
```

So:

```
string x("There and back again");
Xref<string> r1 (7,"Here");   // r1 owns a copy of string("Here")
Xref<string> r2 (9,x);        // r2 just refers to x
Xref<string> r3 (3,new string("There")); // r3 owns the string("There")
```

Here, r1 picks Xref(int,string&&) because x is an rvalue. Similarly, r2 picks Xref(int,string&) because x is an lvalue.

Lvalues and rvalues are distinguished by template argument deduction: an lvalue of type X is deduced as an X& and an rvalue as X. This differs from the binding of values to non-template argument rvalue references (§12.2.1) but is especially useful for argument forwarding (§35.5.1). Consider writing a factory function that makes Xrefs on the free store and returns unique_ptrs to them.

```
template<typename T>
T&& std::forward(typename remove_reference<T>::type& t) noexcept;   // §35.5.1
template<typename T>
T&& std::forward(typename remove_reference<T>::type&& t) noexcept;
```

```
template<typename TT, typename A>
unique_ptr<TT> make_unique(int i, A&& a) // simple variant of make_shared (§34.3.2)
{
    return unique_ptr<TT>(new TT(forward<A>(a)));
}
```

We will make_unique<T>(arg) to construct a T from an arg without making any spurious copies. To do that, it is essential that the lvalue/rvalue distinction is maintained. Consider:

auto p1 = make_unique<X<string>>(7, "Here");

"Here" is an rvalue, so forward<string&&>() is called; passing along an rvalue, so Xref(int,string&&) is called to move from the string holding "Here".

The more interesting (subtle) case is:

```
auto p2 = make_unique<X<string>>(9, x);
```

Here, x is an lvalue, so forward(string&&) is called, passing along an lvalue: forward()'s T is deduced to string& so that the return value becomes string& &&, which means string& (§7.7.3). Thus, Xref(int,string&) is called for the lvalue x, so that x is copied.

Unfortunately, make_unique() is not part of the standard library, but it is widely supported nevertheless. Defining a make_unique that can take arbitrary arguments is relatively easy using a variadic template for forwarding (§28.6.3).

## 23.5.3 Function Template Overloading

We can declare several function templates with the same name and even declare a combination of function templates and ordinary functions with the same name. When an overloaded function is called, overload resolution is necessary to find the right function or function template to invoke. For example:

```
template<typename T>
    T sqr(T);
template<typename T>
    complex<T> sqr(complex<T>);
double sqr(double);
```

```
void f(complex<double> z)
{
    sqr(2); // sqr<int>(int)
    sqr(2.0); // sqr(double)
    sqr(z); // sqr<double>(complex<double>)
}
```

In the same way that a function template is a generalization of the notion of a function, the rules for resolution in the presence of function templates are generalizations of the function overload resolution rules. Basically, for each template we find the specialization that is best for the set of function arguments. Then, we apply the usual function overload resolution rules to these specializations and all ordinary functions (§iso.14.8.3):
