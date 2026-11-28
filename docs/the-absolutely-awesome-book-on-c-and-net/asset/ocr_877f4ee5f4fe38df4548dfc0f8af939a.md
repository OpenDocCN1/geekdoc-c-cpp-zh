# # Q21. How can dynamic binding be implemented in C#?

With static binding, the type of each expression is checked at compile time. If the code tries to access a non-existent member of a type, it will result in a compilation error. This behavior is the basis for type safety in a language.

```
var text = "String value";
var textLength = text.Length; // compiles - Length is a property of
string
var lengthString = text.Length.ToString(); // compiles - ToString()
is a method of int
var textMonth = text.Month; // doesn't compile - Month is not a
property of string
```

In contrast, with dynamic binding, the compiler does not do any type checking at compile time. It simply assumes that the code is valid, no matter which member it tries to access on the expression. All the checking is done at runtime, and an exception is thrown if the requested member does not exist on that expression.