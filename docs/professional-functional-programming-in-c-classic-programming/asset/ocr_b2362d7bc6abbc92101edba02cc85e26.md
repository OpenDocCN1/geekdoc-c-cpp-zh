An important detail to keep in mind when working with lambda expressions is that type inference only works as long as all types are specified, according to several complicated rules. Compilers don't always infer types correctly, so if all types are specified, the compiler is satisfied:

```
Func<int, int, int> add = (x, y) => x + y;
```

You cannot use the var keyword with this lambda expression. In C#, the compiler must be able to infer the types at the point of declaration, which is impossible with a statement like this:

```
var add = (x, y) => x + y;
```

The functional language Haskell has a construct called type classes, where a type can define things like “this is an element that can be added to another element.” In the preceding case, Haskell would be able to infer the types of x and y by simply assuming they belong to the type class that allows elements to be added — a bit like an interface, but not quite the same thing. Other functional languages support other mechanisms to resolve this situation, but in C# it just renders a compiler error.

Look at this statement:

```
var add = (int x, int y) => x + y;
```

You would think this could work, but it doesn’t. The reasoning on the side of the language team was that it’s because the compiler can’t decide whether add is going to be a Func<int, int, int> or perhaps an Expression<Func<int, int, int>> (this nested generic type would be used to support expression trees). There is also the problem that delegate types with the same signature are not compatible. For instance, the following code doesn’t compile:

```
private static void DeclaringLambdas() {
    Func<int, int, int> add = (x, y) => x + y;

    // Failure here, because the delegate types are incompatible
    TakeMethod((IntIntDelegate) add);
}

delegate int IntIntDelegate(int x, int y);

private static void TakeMethod(IntIntDelegate del) {
}
```

Some C# programmers regard it as unfortunate that the language has been designed with the requirement for this degree of explicitness in all type inference scenarios. They argue it would have been possible to pick meaningful defaults in many of the cases, which would cover a large enough portion of use cases to save developers considerable time. It remains a fact that when you’re trying to work with constructs like the preceding and they don’t appear to work as they should, it’s possible that you are simply failing to explain yourself well enough to the compiler.