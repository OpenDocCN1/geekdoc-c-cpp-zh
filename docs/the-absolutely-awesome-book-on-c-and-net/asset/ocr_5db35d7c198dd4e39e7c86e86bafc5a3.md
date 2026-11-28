![](bbox=[0.1, 0.06, 0.9, 0.13])

Figure 1: Invalid placeholder warning in Visual Studio 2017

Since C# 6, interpolated strings can be used instead:

```
```csharp
var name = "John";
var formatted = $"Hello, {name}!" // = "Hello, John!"
```
```

An interpolated string is indicated by the special $ character in front of the opening quote. The values to be injected into the format string are specified with the expressions embedded directly inside it. This prevents potential errors caused by an incorrect index used in the format string for the string.Format and similar methods.

Although the expressions are inside the string, they are checked at compile time and Visual Studio provides full syntax highlighting and IntelliSense support:

![](bbox=[0.1, 0.42, 0.9, 0.53])

Figure 2: IntelliSense for the expression inside the interpolated string

Of course, any expression can be used, not only simple symbols from local scope:

```
```csharp
var a = 4;
var b = 2;
var formatted = $"{a} + {b} = {a + b}"; // = "4 + 2 = 6"
```
```

Since braces denote embedded expressions, a double brace must be used when a brace should become a part of the resulting formatted string:

```
```csharp
var A = new[] { 1, 2, 3, 4, 5 };
var formatted = $"{nameof(A)} = {{ { string.Join(", ", A) } }}"; // =
"A = { 1, 2, 3, 4, 5 }"
```
```

Other escape sequences, such as new line, can be used the same way as in ordinary strings: