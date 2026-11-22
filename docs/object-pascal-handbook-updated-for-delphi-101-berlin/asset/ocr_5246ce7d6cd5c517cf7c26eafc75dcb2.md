```
var
  mic: TMyIntegerClass;
  n: Integer;
begin
  ...
  mic.Number := 10; // Error: E2036 Variable required
  mic.Number := n;
```

While not a feature you'd regularly use, this is a rather advanced way of thinking about a property that lets you initialize or alter the value assigned to it. This can lead to extremely odd code like:

```
  n := 10;
  mic.Number := n;
  mic.Number := n;
  Show(mic.Number.ToString);
```

The two consecutive, identical assignments look rather odd, but they do produce a side effect, turning the actual number into 12. Probably the most convoluted and nonsensical way to obtain that result...

# The published Access Specifier

Along with the public, protected, and private access directives (and the less-commonly used strict private and strict protected), the Object Pascal language has another very peculiar one, called published. A published property (or field or method) is not only available at run time like a public one, but it generates extended run-time information (RTTI) that can be queried.

In a compiled language, in fact, the compiled symbols are processed by the compiler and can be used by the debugger while testing the application, but generally leave no track at runtime. In other words (at least in the early times of Object Pascal) if a class has a property called Name you can use it in your code to interact with the class, but you have no way to figure out if a class has a property matching a given string, “Name”.

> note Both the Java and the C# languages are compiled languages that take advantage of a complex virtual execution environment and for this reason they have extensive runtime information, generally called reflection. The Object Pascal language introduced reflection (also called extended RTTI) after some years, so it still has both some basic RTTI tied to the published keyword and explored in this chapter and a more comprehensive form of reflection covered in Chapter 16.

Why is this extra information about a class required? It is one of the foundations of the component model and visual programming model the Object Pascal libraries