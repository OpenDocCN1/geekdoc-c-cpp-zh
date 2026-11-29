
Given these definitions, we can define Vectors like this:

```cpp
Vector<char> vc(200);        // vector of 200 characters
Vector<string> vs(17);       // vector of 17 strings
Vector<list<int>> vli;       // vector of lists of integers
```

The >> in Vector<list<int>> terminates the nested template arguments; it is not a misplaced input operator. It is not (as in C++98) necessary to place a space between the two >s.

We can use Vectors like this:

```cpp
void write(const Vector<string>& vs)        // Vector of some strings
{
    for (int i = 0; i<vs.size(); ++i)
        cout << vs[i] << '\n';
}
```

To support the range-for loop for our Vector, we must define suitable begin() and end() functions:

```cpp
template<typename T>
T* begin(Vector<T>& x)
{
    return &x[0];        // pointer to first element
}
```

```cpp
template<typename T>
T* end(Vector<T>& x)
{
    return x.begin()+x.size();    // pointer to one-past-last element
}
```

Given those, we can write:

```cpp
void f2(const Vector<string>& vs)        // Vector of some strings
{
    for (auto& s : vs)
        cout << s << '\n';
}
```

Similarly, we can define lists, vectors, maps (that is, associative arrays), etc., as templates (§4.4, §23.2, Chapter 31).

Templates are a compile-time mechanism, so their use incurs no run-time overhead compared to “handwritten code” (§23.2.2).

## 3.4.2 Function Templates

Templates have many more uses than simply parameterizing a container with an element type. In particular, they are extensively used for parameterization of both types and algorithms in the standard library (§4.4.5, §4.5.5). For example, we can write a function that calculates the sum of the element values of any container like this:

```cpp
template<typename Container, typename Value>
Value sum(const Container& c, Value v)
{
    for (auto x : c)
        v+=x;
    return v;
}
```

The Value template argument and the function argument v are there to allow the caller to specify the type and initial value of the accumulator (the variable in which to accumulate the sum):

```cpp
void user(Vector<int>& vi, std::list<double>& ld, std::vector<complex<double>>& vc)
{
    int x = sum(vi,0); // the sum of a vector of ints (add ints)
    double d = sum(vi,0.0); // the sum of a vector of ints (add doubles)
    double dd = sum(ld,0.0); // the sum of a list of doubles
    auto z = sum(vc,complex<double>()); // the sum of a vector of complex<double>
    // the initial value is (0,0,0)
}
```

The point of adding ints in a double would be gracefully handle a number larger than the largest int. Note how the types of the template arguments for sum<T,V> are deduced from the function arguments. Fortunately, we do not need to explicitly specify those types. This sum() is a simplified version of the standard-library accumulate() (§40.6).

## 3.4.3 Function Objects

One particularly useful kind of template is the function object (sometimes called a functor), which is used to define objects that can be called like functions. For example:

```cpp
template<typename T>
class Less_than {
    const T val; // value to compare against
public:
    Less_than(const T& v) :val(v) {}
    bool operator()(const T& x) const { return x<val; } // call operator
};
```

The function called operator() implements the “function call,” “call,” or “application” operator ().

We can define named variables of type Less_than for some argument type:

- Less_than<int> lti (42); // lti(i) will compare i to 42 using < (<42)
- Less_than<string> lts ("Backus"); // lts(s) will compare s to "Backus" using < ("s<Backus")

We can call such an object, just as we call a function:

```cpp
void fct(int n, const string& s)
{
    bool b1 = lti(n); // true if n<42
    bool b2 = lts(s); // true if s<"Backus"
    // ...
}
```

Such function objects are widely used as arguments to algorithms. For example, we can count the occurrences of values for which a predicate returns true:

```cpp
template<typename C, typename P>
int count(const C& c, P pred)
{
    int cnt = 0;
    for (const auto& x : c)
        if (pred(x))
            ++cnt;
    return cnt;
}
```

A predicate is something that we can invoke to return true or false. For example:

```cpp
void f(const Vector<int>& vec, const list<string>& lst, int x, const string& s)
{
    cout << "number of values less than " << x
         << ": " << count(vec,Less_than<int>(x))
         << '\n';
    cout << "number of values less than " << s
         << ": " << count(lst,Less_than<string>(s))
         << '\n';
}
```

Here, Less_than<int>(x) constructs an object for which the call operator compares to the int called x; Less_than<string>(s) constructs an object that compares to the string called s. The beauty of these function objects is that they carry the value to be compared against with them. We don't have to write a separate function for each value (and each type), and we don't have to introduce nasty global variables to hold values. Also, for a simple function object like Less_than inlining is simple, so that a call of Less_than is far more efficient than an indirect function call. The ability to carry data plus their efficiency make function objects particularly useful as arguments to algorithms.

Function objects used to specify the meaning of key operations of a general algorithm (such as Less_than for count()) are often referred to as policy objects.

We have to define Less_than separately from its use. That could be seen as inconvenient. Consequently, there is a notation for implicitly generating function objects:

```cpp
void f(const Vector<int>& vec, const list<string>& lst, int x, const string& s)
{
    cout << "number of values less than " << x
         << ": " << count(vec,[&](int a){ return a<x; })
         << '\n';
    cout << "number of values less than " << s
         << ": " << count(lst,[&](const string& a){ return a<s; })
         << '\n';
}
```

The notation [&](int a){ return a<x; } is called a lambda expression (§11.4). It generates a function object exactly like Less_than<int>(x). The [&] is a capture list specifying that local names used (such as x) will be passed by reference. Had we wanted to “capture” only x, we could have said so: [&&x]. Had we wanted to give the generated object a copy of x, we could have said so: [x]. Capturing nothing is [], capture all local names used by reference is [&], and capture all local names used by value is [=].

Using lambdas can be convenient and terse, but also obscure. For nontrivial actions (say, more than a simple expression), I prefer to name the operation so as to more clearly state its purpose and to make it available for use in several places in a program.

In §3.2.4, we noticed the annoyance of having to write many functions to perform operations on elements of vector of pointers and unique_ptr, such as draw_all() and rotate_all(). Function objects (in particular, lambdas) can help by allowing us to separate the traversal of the container from the specification of what is to be done with each element.

First, we need a function that applies an operation to each object pointed to by the elements of a container of pointers:

```cpp
template<class C, class Op>
void for_all(C& c, Op op)
{
    for (auto& x : c)  // assume that C is a container of pointers
        op(*x);        // pass op() a reference to each element pointed to
}
```

Now, we can write a version of user() from §3.2.4 without writing a set of _all functions:

```cpp
void user()
{
    vector<unique_ptr<Shape>> v;
    while (cin)
        v.push_back(read_shape(cin));
    for_all(v, [](Shape& s) { s.draw(0); });  // draw_all()
    for_all(v, [](Shape& s) { s.rotate(45); });  // rotate_all(45)
}
```

I pass a reference to Shape to a lambda so that the lambda doesn't have to care exactly how the objects are stored in the container. In particular, those for_all() calls would still work if I changed v to a vector<Shape*>.

## 3.4.4 Variadic Templates

A template can be defined to accept an arbitrary number of arguments of arbitrary types. Such a template is called a variadic template. For example:

```cpp
template<typename T, typename... Tail>
void f(T head, Tail... tail)
{
    g(head);  // do something to head
    f(tail...);  // try again with tail
}

void f() {}  // do nothing
```

The key to implementing a variadic template is to note that when you pass a list of arguments to it,
