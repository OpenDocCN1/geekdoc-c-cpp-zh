
### How do we supply comparison criteria for **Keys**?

- We can’t hardwire a comparison criterion into the container because the container can’t (in general) impose its needs on the element types. For example, by default, the **map** uses < for comparison, but not all **Keys** have a < that we would want to use.
- We can’t hardwire an ordering criterion into the **Key** type because (in general) there are many different ways of ordering elements based on a key. For example, one of the most common **Key** types is **string** and **string**s can be ordered based on a variety of criteria (e.g., case sensitive and case insensitive).

Consequently, a sorting criterion is not built into the container type or into the element type. In principle, the notion of sorting criteria for a **map** could be represented as:

- [1] A template value argument (a **pointer** to a comparison function)
- [2] A template type argument to the **map** template determining the type of a comparison object

At first glance, the first solution (pass a comparison object of a specific type) seems simpler. For example:

```cpp
template<typename Key, typename V, bool(*)(const Key&, const Key&)>
class map {
public:
    map();
    // ...
};
```

This **map** requires a user to supply the comparison as a function:

```cpp
bool insensitive(const string& x, const string& y)
{
    // compare case insensitively (e.g., "hello" equals "Hello")
}

map<string,int,insensitive> m;    // compare using insensitive()
```

However, this is not very flexible. In particular, the designer of **map** will have to decide whether to compare the (unknown) **Key** type using a pointer to function or a function object of some specific type. Also, because the argument types of the comparison operator must depend on the **Key** type, it can be hard to provide a default comparison criterion.

Consequently, the second alternative (pass the type of the comparison as a template type parameter) is the more common and the one used in the standard library. For example:

```cpp
template<typename Key, typename V, typename Compare = std::less<Key>>
class map {
public:
    map() { /* ... */ }                        // use the default comparison
    map(Compare c) :cmp(c) { /* ... */ }       // override the default
    // ...
    Compare cmp {};                            // default comparison
};
```

The most common case, comparing using less-than, is the default. If we want a different comparison criterion, we can supply it as a function object (§3.4.3):

```cpp
map<string,int> m1;                    // use the default comparison (less<string>)
map<string,int,std::greater<string>> m2; // compare using greater<string>()
```

Function objects can carry state. For example:

```cpp
Complex_compare f3 {"French"};          // make a comparison object (§25.2.5)
map<string,int,Complex_compare> m3 {f3}; // compare using f3()
```

We can also use pointers to functions, including lambdas that can convert to a pointer to function (§11.4.5). For example:

```cpp
using Cmp = bool(*)(const string&,const string&);
map<string,int,Cmp> m4 {insensitive};        // compare using a pointer to function

map<string,int,Cmp> m4 {[](const string& a, const string& b) { return a>b; }};
```

Passing the comparison operations as a function object has significant benefits compared to passing pointers to functions:

- A simple class member function defined in-class is trivial to inline, whereas inlining a call through a pointer to function requires exceptional attention from a compiler.
- A function object with no data members can be passed with no run-time cost.
- Several operations can be passed as a single object with no additional run-time cost.

The comparison criterion for a `map` is just an example. However, the technique used to pass it is general and very widely used to parameterize classes and functions with “policies.” Examples include actions for algorithms (§4.5.4, §32.4), allocators for containers (§31.4, §34.4), and deleters for `unique_ptr` (§34.3.1). We have the same design alternatives when we need to specify arguments for a function template, such as `sort()`, and the standard library chooses alternative [2] for those cases also (e.g., see §32.4).

If we had only one use of a comparison criterion in our program, it might make sense to use a lambda to express the function object version a bit more tersely:

```cpp
map<string,int,Cmp> c3 {[](const string& x, const string& y) { return x<y; }}; // error
```

Unfortunately, that doesn’t work because there is no conversion of a lambda to a function object type. We could name the lambda and then use that name:

```cpp
auto cmp = [](const string& x, const string& y) { return x<y; };
map<string,int,decltype(cmp)> c4 {cmp};
```

I find naming operations useful from a design and maintenance point of view. Also, anything named and declared nonlocally might find other uses.

### 25.2.4 Templates as Arguments

Sometimes it is useful to pass templates – rather than classes or values – as template arguments. For example:

```cpp
template<typename T, template<typename> class C>
class Xrefd {
    C<T> mems;
    C<T> refs;
    // ...
};
```

```cpp
template<typename T>
using My_vec = vector<T>;          // Use default allocator
```

```cpp
Xrefd<Entry,My_vec> x1;            // store cross references for Entries in a vector
```

```cpp
template<typename T>
class My_container {
    // ...
};
```

```cpp
Xrefd<Record,My_container> x2;     // store cross references for Records in a My_container
```

To declare a template as a template parameter, we must specify its required arguments. For example, we specify that Xrefd’s template parameter C is a template class that takes a single type argument. If we didn’t, we wouldn’t be able to use specializations of C. The point of using a template as a template parameter is usually that we want to instantiate it with a variety of argument types (such as T and T* in the previous example). That is, we want to express the member declarations of a template in terms of another template, but we want that other template to be a parameter so that it can be specified by users.

Only class templates can be template arguments.

The common case in which a template needs only a container or two is often better handled by passing the container types (§31.5.1). For example:

```cpp
template<typename C, typename C2>
class Xrefd2 {
    C mems;
    C2 refs;
    // ...
};
```

```cpp
Xrefd2<vector<Entry>,set<Entry>> x;
```

Here, the value types of C and C2 can be obtained by a simple type function (§28.2) for obtaining the type of elements of a container, for example, Value_type<C>. This is the technique used for the standard-library container adaptors, such as queue (§31.5.2).

### 25.2.5 Default Template Arguments

Explicitly specifying the comparison criterion for each use of map is tedious – especially as less<Key> is typically the best choice. We can specify less<Key> to be the default type for the Compare template argument, so that only uncommon comparison criteria have to be explicitly specified:

```cpp
template<typename Key, typename V, typename Compare = std::less<Key>>
class map {
 public:
  explicit map(const Compare& comp = {});
  // ...
};
```

```cpp
map<string,int> m1; // Will use less<string> for comparisons
map<string,int,less<string>> m2; // Same type as m1
```

```cpp
struct No_case {
 // define operator() to do case-insensitive string comparison
};

map<string,int,No_case> m3; // m3 is of a different type from m1 and m2
```

Note how the default `map` constructor creates a default comparison object, **Compare()**. That's the common case. If we want a more elaborate construction, we must do so explicitly. For example:

```cpp
map<string,int,Complex_compare> m (Complex_compare("French",3));
```

The semantic checking of a default argument for a template parameter is done only if that default argument is actually used. In particular, as long as we refrain from using the default template argument **less<Key>**, we can **compare()** values of a type **X** for which **less<X>** wouldn't compile. This point is crucial in the design of the standard containers (e.g., **std::map**), which rely on a template argument to specify default values (§31.4).

Just as for default function arguments (§12.2.5), the default template arguments can be specified and supplied for trailing arguments only:

```cpp
void f1(int x = 0, int y); // error: default argument not trailing
void f2(int x = 0, int y = 1); // OK
```

```cpp
f2(2,2); // syntax error
f2(2); // call f2(2,1);
```

```cpp
template<typename T1 = int, typename T2>
class X1 { // error: default argument not trailing
 // ...
};
```

```cpp
template<typename T1 = int, typename T2 = double>
class X2 { // OK
 // ...
};

X2<float> v1; // syntax error
X2<float> v2; // v2 is an X2<float,double>
```

Not allowing an “empty” argument to mean “use the default” was a deliberate tradeoff between flexibility and the opportunity for obscure errors.
