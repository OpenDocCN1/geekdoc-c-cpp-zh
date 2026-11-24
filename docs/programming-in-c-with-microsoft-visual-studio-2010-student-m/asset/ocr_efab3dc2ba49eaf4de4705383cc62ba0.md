A lambda expression can take more than one parameter, in which case you specify a parameter list that is enclosed in parentheses, as the following code example shows.

```
```csharp
delegate int AddDelegate(int a, int b)
...
AddDelegate myAddDelegate = null;
myAddDelegate += (x, y) => x + y;
```
```

A lambda expression can also take zero parameters. In this case, specify an empty parameter list. The following code examples show many of the different forms of lambda expression available in Visual C#.

```
```csharp
// A simple expression that returns the square of its parameter.
// The type of parameter x is inferred from the context.
x => x * x

// Semantically the same as the preceding
// expression, but using a Visual C# statement block as
// a body rather than a simple expression.
x => { return x * x; }

// A simple expression that returns the value of the
// parameter divided by 2.
// The type of parameter x is stated explicitly.
(int x) => x / 2

// Calling a method.
// The expression takes no parameters.
// The expression may or may not
// return a value.
() => myObject.MyMethod(0)

// Multiple parameters; the compiler
// infers the parameter types.
// The parameter x is passed by value, so
// the effect of the ++ operation is
// local to the expression.
(x, y) => { x++; return x / y; }

// Multiple parameters
// with explicit types.
// Parameter x is passed by
// reference, so the effect of
// the ++ operation is permanent.
(ref int x, int y) { x++; return x / y; }
```
```