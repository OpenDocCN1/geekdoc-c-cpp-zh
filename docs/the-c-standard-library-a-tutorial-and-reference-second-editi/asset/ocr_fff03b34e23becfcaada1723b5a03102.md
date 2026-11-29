# 5.4.4 Function Type Wrappers

Class std::function<>, declared in <functional>, provides polymorphic wrappers that generalize the notion of a function pointer. This class allows you to use callable objects (functions, member functions, function objects, and lambdas; see Section 4.4, page 54) as first-class objects.

For example:

```
void func (int x, int y);
// initialize collections of tasks:
std::vector<std::function<void(int,int)>> tasks;
tasks.push_back(func);
tasks.push_back([](int x, int y) {
    ...
});
```

// call each task:

```
for (std::function<void(int,int)> f : tasks) {
    f(33,66);
}
```

When member functions are used, the object they are called for has to be the first argument:

```
class C {
public:
    void memfunc (int x, int y) const;
};
std::function<void(const C&,int,int)> mf;
mf = &C::memfunc;
C c(42,77);
```

Another application of this is to declare functions that return lambdas (see Section 3.1.10, page 31).

Note that performing a function call without having a target to call throws an exception of type std::bad_function_call (see Section 4.3.1, page 43):

```
std::function<void(int,int)> f;
f(33,66); // throws std::bad_function_call
```