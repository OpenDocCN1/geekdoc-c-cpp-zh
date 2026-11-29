comparison criterion, we can supply it as a function object (§3.4.3):

```
~~~cpp
map<string,int> m1;                    // use the default comparison (less<string>)
map<string,int,std::greater<string>> m2; // compare using greater<string>()
~~~
```

Function objects can carry state. For example:

```
~~~cpp
Complex_compare f3 {"French"};          // make a comparison object (§25.2.5)
map<string,int,Complex_compare> m3 {f3}; // compare using f3()
~~~
```

We can also use pointers to functions, including lambdas that can convert to a pointer to function (§11.4.5). For example:

```
~~~cpp
using Cmp = bool(*)(const string&,const string&);
map<string,int,Cmp> m4 {insensitive};        // compare using a pointer to function

map<string,int,Cmp> m4 {[](const string& a, const string& b) { return a>b; }};
~~~
```

Passing the comparison operations as a function object has significant benefits compared to passing pointers to functions:

+   - A simple class member function defined in-class is trivial to inline, whereas inlining a call through a pointer to function requires exceptional attention from a compiler.
+   - A function object with no data members can be passed with no run-time cost.
+   - Several operations can be passed as a single object with no additional run-time cost.

The comparison criterion for a `map` is just an example. However, the technique used to pass it is general and very widely used to parameterize classes and functions with “policies.” Examples include actions for algorithms (§4.5.4, §32.4), allocators for containers (§31.4, §34.4), and deleters for `unique_ptr` (§34.3.1). We have the same design alternatives when we need to specify arguments for a function template, such as `sort()`, and the standard library chooses alternative [2] for those cases also (e.g., see §32.4).

If we had only one use of a comparison criterion in our program, it might make sense to use a lambda to express the function object version a bit more tersely:

```
~~~cpp
map<string,int,Cmp> c3 {[](const string& x, const string& y) { return x<y; }}; // error
~~~
```

Unfortunately, that doesn’t work because there is no conversion of a lambda to a function object type. We could name the lambda and then use that name:

```
~~~cpp
auto cmp = [](const string& x, const string& y) { return x<y; };
map<string,int,decltype(cmp)> c4 {cmp};
~~~
```

I find naming operations useful from a design and maintenance point of view. Also, anything named and declared nonlocally might find other uses.

# ### 25.2.4 Templates as Arguments

Sometimes it is useful to pass templates – rather than classes or values – as template arguments. For example: