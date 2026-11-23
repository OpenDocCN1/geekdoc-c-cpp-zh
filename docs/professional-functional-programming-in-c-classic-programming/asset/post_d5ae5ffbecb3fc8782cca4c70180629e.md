
operator, which appears as =>. There are several steps that can be taken to shorten the code further. First, you can drop the types of the parameters because these can be inferred by the compiler from the declaration of the delegate type:

```
Bubblesorter.IsAGreaterThanBDelegate compareInt2 =
(a, b) => { return (int) a > (int) b; };
```

Next, because the function doesn't do anything but return a value, you can convert the body of the function into an expression body and benefit from an implicit return:

```
Bubblesorter.IsAGreaterThanBDelegate compareInt3 =
(a, b) => (int) a > (int) b;
```

Expression bodies are useful because they allow for a concise implementation of the particular behavior that functional programming asks for in a function: accept parameters, then return a value. Expression bodies can't contain any code that is not related to the computation of the return value (that is, as long as they have a return value; unfortunately it is possible to use expressions without return values in expression bodies).

Since .NET 3.5 and C# 3.0, there is a feature called expression trees. This is a framework feature that allows runtime storage of functions in a non-compiled format, coupled with a language feature that can translate lambda expressions into the storage format. Up to C# version 4.0, only lambda expressions with expression bodies are supported by the translation feature. The C# team has indicated that future language versions may support translation to expression trees more fully, but until that happens, expression bodies are important for certain widely used features of the .NET Framework that are based on expression trees.

> Expression trees are explained in a little more detail in Chapter 7, but are rarely used in this book.

Previous examples in this chapter have included custom delegate types declared for the functions that were stored and passed as parameters. In .NET 3.5, several new standard delegate types were added to the framework, meaning it's no longer necessary to create custom delegates every time a function is used that has an as yet unknown signature, that is, one that hasn't a delegate created so far. These delegate types are generic — more information on generics in Chapter 4. There is still a point to custom delegates: their explicit names give an indication of their purpose, which may help programmers who use an API you created.

The preceding example could look like this using one of the generic delegate types:

```
Func<object, object, bool> compareInt4 =
(a, b) => ((int) a) > ((int) b);
```

This delegate takes two object type parameters and returns a bool. It is an additional advantage of the generic delegate types that they make the types easier to see because they are mentioned explicitly in the delegate type and the compiler infers them for the lambda expression.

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

## EXTENSION METHODS

In C# 3.0, Microsoft introduced a new feature called extension methods. .NET 3.5, which became available at the same time, includes LINQ as a new feature, which makes heavy use of extension methods.

Extension methods are static methods in static classes that are marked up specially. Here is an example:

```
namespace CompanyWideTools {
    public static class StringHelpers {
        public static string Concat(this string[] strings, string separator) {
            bool first = true;
            var builder = new StringBuilder();
            foreach (var s in strings) {
                if (!first) {
                    builder.Append(separator);
                } else {
                    first = false;
                }
                builder.Append(s);
            }
            return builder.ToString();
        }
    }
}
```

The markup that makes Concat an extension method is the little keyword this used in front of the parameter strings in the parameter list of the method. This keyword is specific to C#, and it instructs the compiler to add the ExtensionMethodAttribute to the method. Other .NET languages may or may not have a similar keyword, but as long as they support attributes, they are able to utilize extension methods.

The extension method can be called just like any other static method:

```
string[] strings = new[] {
    "to", "be", "or", "not", "to", "be"
};
Console.WriteLine(StringHelpers.Concat(strings, " "));
```

However, because it is an extension method, it can also be called like this:

```
Console.WriteLine(strings.Concat(" *"));
```

The syntax of the call is more concise when taking advantage of the extension method. Discoverability of the helper function Concat is increased, because Visual Studio IntelliSense shows the method Concat in the popup list in the editor as soon as you type the dot after strings. You don't have to know that there is a StringHelpers class, instead Visual Studio helps you find the functionality. The one thing that is required for the compiler (and Visual Studio) to find the method is a using statement for the namespace in which the class with the extension method lives:

```
using CompanyWideTools;
```

Every extension method has a specific type that it extends: the type of the first parameter, the one that gets marked with `this`. This is only allowed for the first parameter, not for any of the others. The type in the previous example is `string`[], so the extension method is available for `string`[] as well as all types derived therefrom (of which there are none, because it is impossible to derive from `string`[]).

You can write extension methods where the first parameter is of a base class type, or an interface, or even `System.Object`. Extension methods can also be generic, and they can extend generic types (more details on those in Chapter 4). Here are a few additional examples of creating and using extension methods:

```
public static class OtherHelpers {
    public static void PrintType(this object thing) {
        Console.WriteLine(thing.GetType().FullName);
    }

    public static int Square(this int x) {
        return x * x;
    }

    public static T SecondElement<T>(this IList<T> collection) {
        return collection[1];
    }
}

...

"*String".PrintType();
var intVal = 42;
intVal.PrintType();

Console.WriteLine(52.Square());
int[] ints = new[] { 10, 20, 30, 40, 50 };
Console.WriteLine(ints.SecondElement());
```

You can see that it is possible to call an extension method on literals of a supported type just as well as on variables of that type. The method `SecondElement` even extends a generic interface type, which is implemented by the `int` array that is passed in the example code — but the same interface is implemented by many other collection types, making the function widely applicable. Using a parameter type that opens a function for a wide group of types is just good practice, but with extension methods such a helper becomes readily, and obviously, available.

In later chapters of this book, you will see further interesting details of how extension methods form the basis of standard .NET mechanisms, and many standard extension methods will be mentioned and explained.
