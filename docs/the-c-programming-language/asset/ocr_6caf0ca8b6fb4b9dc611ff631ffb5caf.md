![](bbox=[0.35, 0.1, 0.65, 0.2])

In some cases, the compiler can optimize away a reference so that there is no object representing that reference at run time.

Initialization of a reference is trivial when the initializer is an lvalue (an object whose address you can take; see §6.4). The initializer for a "plain" `T` must be an lvalue of type `T`.
The initializer for a `const T` need not be an lvalue or even of type `T`. In such cases:

+   [1] First, implicit type conversion to `T` is applied if necessary (see §10.5).
+   [2] Then, the resulting value is placed in a temporary variable of type `T`.
+   [3] Finally, this temporary variable is used as the value of the initializer.

Consider,

```
double& dr = 1; // error: lvalue needed
const double& cdr {1}; // OK
```

The interpretation of this last initialization might be:

```
double temp = double(1); // first create a temporary with the right value
const double& cdr (temp); // then use the temporary as the initializer for cdr
```

A temporary created to hold a reference initializer persists until the end of its reference's scope.

References to variables and references to constants are distinguished because introducing a temporary for a variable would have been highly error-prone; an assignment to the variable would become an assignment to the -- soon-to-disappear -- temporary. No such problem exists for references to constants, and references to constants are often important as function arguments (§18.2.4).

A reference can be used to specify a function argument so that the function can change the value of an object passed to it. For example:

```
void increment(int& aa)
{
    ++aa;
}
```

```
void f()
{
    int x = 1;
    increment(x); // x == 2
}
```

The semantics of argument passing are defined to be those of initialization, so when called, increment's argument aa became another name for x. To keep a program readable, it is often best to avoid functions that modify their arguments. Instead, you can return a value from the function explicitly: