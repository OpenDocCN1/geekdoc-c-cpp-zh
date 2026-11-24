The destructor is called at the end of the output statement: the temporary object behaves as if its scope were just the line shown here.

In a similar vein, the following entails not only two calls to the default string constructor (to initialize `a` and `b`) and a call to `string::operator*()`, but also a constructor call to initialize the temporary object returned by `operator*()`—the object whose length is then queried by the caller:

```
string a, b;
...
(a + b).length();
```

As is customary for values returned from functions, the space for the temporary object is likely to be allocated (at a statically known offset) in the stack frame of the caller—that is, in the routine that calls both `operator+()` and `length()`.

# EXAMPLE 10.30 Return value optimization

Now consider the code for some function `f`, returning a value of class type `foo`. If instances of `foo` are too big to fit in a register, the compiler will arrange for `f`'s caller to pass an extra, hidden parameter that specifies the location into which `f` should construct the return value. If the return statement itself creates a temporary object—

```
return foo( args )
```

—that object can easily be constructed at the caller-specified address. But suppose `f`'s source looks more like this:

```
foo rtn;        // complex code to initialize the fields of rtn
...
return rtn;
```

Because we have used a named, non-temporary variable, the compiler may need to invoke a copy constructor to copy `rtn` into the location in the caller's frame.4 It is also permitted, however (if other return statements don't have conflicting needs), to construct `rtn` itself at the caller-specified location from the outset, and to elide the copy operation. This option is known as return value optimization. It turns out to significantly improve the performance of many C++ programs.

In Example 10.29, the value `a + b` was passed immediately to `length()`, allowing the compiler to use the same temporary object in the caller's frame as both the return value from `operator*()` and this argument for `length()`. In other programs the compiler may need to invoke a copy constructor after a function returns:

```
foo c;
...
c = f( args );
```