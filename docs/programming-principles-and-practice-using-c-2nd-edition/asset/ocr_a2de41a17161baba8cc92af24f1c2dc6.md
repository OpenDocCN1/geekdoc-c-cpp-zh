For overload resolution based on multiple arguments, we first find the best match for each argument. If one function is at least as good a match as all other functions for every argument and is a better match than all other functions for one argument, that function is chosen; otherwise the call is ambiguous. For example:

```
void f(int, const string&, double);
void f(int, const char*, int);
```

```
f(1,"hello",1);        // OK: call f(int, const char*, int)
f(1,string("hello"),1.0); // OK: call f(int, const string&, double)
f(1, "hello",1.0);     // error: ambiguous
```

In the last call, the "hello" matches const char* without a conversion and const string& only with a conversion. On the other hand, 1.0 matches double without a conversion, but int only with a conversion, so neither f() is a better match than the other.

If these simplified rules don't agree with what your compiler says and what you thought reasonable, please first consider if your code is more complicated than necessary. If so, simplify your code; if not, consult an expert-level reference.

# A.9.2 Default arguments

A general function sometimes needs more arguments than are needed for the most common cases. To handle that, a programmer may provide default arguments to be used if a caller of a function doesn't specify an argument. For example:

```
void f(int, int=0, int=0);
f(1,2,3);
f(1,2);        // calls f(1,2,0)
f(1);          // calls f(1,0,0)
```

Only trailing arguments can be defaulted and left out in a call. For example:

```
void g(int, int =7, int); // error: default for non-trailing argument
f(1,,1);        // error: second argument missing
```

Overloading can be an alternative to using default arguments (and vice versa).

# A.9.3 Unspecified arguments

It is possible to specify a function without specifying the number or types of its arguments. This is indicated by an ellipsis (. . .), meaning "and possibly more