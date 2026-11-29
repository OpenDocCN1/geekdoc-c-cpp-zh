map<string,int,Cmp> m4 {][(const string& a, const string b) { return a>b; } }; Passing the comparison operations as a function object has significant benefits compared to passing pointers to functions:

+   -

A simple class member function defined in-class is trivial to inline, whereas inlining a call through a pointer to function requires exceptional attention from a compiler.

+   -

A function object with no data members can be passed with no run-time cost.

+   -

Several operations can be passed as a single object with no additional run-time cost.

The comparison criterion for a map is just an example. However, the technique used to pass it is general and very widely used to parameterize classes and functions with “policies.” Examples include actions for algorithms (§4.5.4, §32.4), allocators for containers (§31.4, §34.4), and deleters for unique_ptr (§34.3.1). We hav e the same design alternatives when we need to specify arguments for a function template, such as sort(), and the standard library chooses alternative [2] for those cases also (e.g., see §32.4).

If we had only one use of a comparison criterion in our program, it might make sense to use a lambda to express the function object version a bit more tersely:

ptg10564057

```
map<string,int,Cmp> c3 {][(const string& x, const string& y) const {
return x<y; }; // error Unfortunately, that doesn’t work because there is no
```