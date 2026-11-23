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