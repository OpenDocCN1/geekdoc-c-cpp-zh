because the compiler can infer this information from the context from which the lambda expression is invoked. A simplified form of the Find statement shown previously looks like this (which is much easier to read and understand):

```
Person match = personnes.Find(p => p.ID == 3);
```

> Note The Stack<T>, Queue<T>, and HashSet<T> collection classes do not support searching, although you can test for membership of an item in a hash set by using the Contains method.

# The forms of lambda expressions

Lambda expressions are very powerful constructs, and you’ll encounter them with increasing frequency as you delve deeper into C# programming. The expressions themselves can take some subtly different forms. Lambda expressions were originally part of a mathematical notation called lambda calculus, which provides a notation for describing functions. (You can think of a function as a method that returns a value.) Although C# has extended the syntax and semantics of lambda calculus in its implementation of lambda expressions, many of the original principles still apply. Here are some examples showing the different forms of lambda expressions available in C#:

```
x => x * x // A simple expression that returns the square of its parameter
// The type of parameter x is inferred from the context.

x => { return x * x ; } // Semantically the same as the preceding
// expression, but using a C# statement block as
// a body rather than a simple expression.

(int x) => x / 2 // A simple expression that returns the value of the
// parameter divided by 2.
// The type of parameter x is stated explicitly.

() => folder.StopFolding(0) // Calling a method
// The expression takes no parameters.
// The expression might or might not
// return a value.

(x, y) => { x++; return x / y; } // Multiple parameters; the compiler
// infers the parameter types.
// The parameter x is passed by value, so
// the effect of the ++ operation is
// local to the expression.

(ref int x, int y) => { x++; return x / y; } // Multiple parameters
// with explicit types.
// Parameter x is passed by
// reference, so the effect of
// the ++ operation is permanent.
```