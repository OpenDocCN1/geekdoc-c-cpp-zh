
## Existing Projects Using Functional Techniques

### WHAT'S IN THIS CHAPTER?

- The .NET Framework
- LINQ
- MapReduce implementations
- NUnit

Functional programming is not theoretical. It exists; it is out there. It is interesting how polarizing any discussion about these facts is. There are those programmers who think it's obvious how exciting functional programming is, and all their friends do it. There are those who have hardly ever met somebody who does functional programming, and who think it's rather academic and doesn't apply to their work. Of course, there are many somewhere in between these extremes.

As programmers on the .NET platform, you don't need to be shown places where classes and objects live. To provide a more complete overall perspective, this chapter attempts to point out some of the more popular places where functions are important.

## THE .NET FRAMEWORK

Since its first versions, the .NET Framework and its languages have had certain influences from functional programming. From the outside it's hard to judge whether somebody from the Framework team came up with the idea of creating a System.Delegate type, or whether that was set in motion by the language teams. However, this happened before the first version of the .NET Framework became publicly available, and it is a great improvement over the loosely typed function pointers available in many other, usually older, object oriented languages. In the same way, some patterns were implemented in a functional fashion from the get-go.

The `IEnumerable` and `IEnumerator` interfaces provide one example of a framework feature that allows for all the lazy evaluation goodness of sequences in functional languages, although the first version of C# only implemented the reading of such sequences with the `foreach` keyword. Programmers had to wait for C# 2.0 if they wanted an easy way to construct such sequences themselves, but when it came in the shape of iterators, it was another feature reminiscent of the approaches found in functional languages.

.NET version 2.0 was a larger release in terms of new framework features in the realm of functional approaches. Iterators, as mentioned, are a language feature. Generics, which are not strictly a framework feature but are of the type system, were introduced. Of course Framework support is required for generics — in the form of changes to the Reflection type information classes, for instance. Generics also had major influence on the Framework and can probably be described as the most important feature to come to the .NET platform after version 1.0.

> Generics is a term typically used in object oriented programming, and as such it is said to have been introduced first by the Ada programming language. But it goes back to the more general idea of type polymorphism, more specifically parametric polymorphism, which has been a staple of functional programming languages since the introduction of ML, and later influenced the designers of Ada. In .NET, generics were introduced at the initiative of Don Syme, who is also the architect and designer of the F# language.

Version 2.0 was an important one for functional programming in C# because anonymous methods were introduced. These are entirely a language feature, a strategy employed by Microsoft language teams quite a lot over the years. Introducing features on the language level makes it easier for them because they don't have to go through the process of agreeing with several other teams on more general changes and additions to the Framework or even the CLR.

A final interesting framework nugget in version 2.0 came in the form of a few methods on the `Array` and `List<T>` classes. `ConvertAll<T>` and `FindAll<T>` were the first standard framework implementations of `Map` and `Fold`, however crippled, because they worked only on the specific types they were implemented in. There was also `ForEach<T>`, which worked like a typical `Apply` function.

With packages like Windows Presentation Foundation (WPF), Windows Communication Foundation (WCF), Workflow Foundation (WF), and others, lots of new functionality was introduced to .NET in version 3.0. These platforms remain largely imperative in their architecture, which may be sensible given the nature of their applications involving user interaction and communication layers.

Version 3.5 was the next major step for functional ideas on .NET. The largest new block of framework functionality in that version was LINQ, and you can find the details on that in the next section of this chapter. Much of the LINQ functionality goes back to framework support, and there's a layer of language features on top, which makes the APIs much easier to use in C#. This includes features such as lambda expressions, expression trees, and extension methods.

Most recently, in .NET version 4.0, there is new functionally oriented functionality in the Parallel Extensions (PFX), which are also mentioned later in this chapter. Some of their syntax is based on higher order functions, and some on mechanisms of lazy evaluation. Functional purity is a great target if you would like to work with PFX easily.

Overall, there is quite a list of elements of the .NET Framework that have a functional nature or were at least visibly influenced by functional ideas. But .NET is meant to be largely a language agnostic platform, and the languages do most of the grunt work to implement their own paradigms. The central framework of functionality is often reason for compromises in the languages, but the functionality that has been introduced in C# over the years, as well as the official support for new languages like F#, show that .NET is at least open to a wide spectrum of different language paradigms.

## LINQ

LINQ is a functional API that is largely pure. It was introduced in .NET version 3.5, with Visual Studio 2008 and C# 3.0. Many of the new language features in C# 3.0 were originally introduced to support LINQ, and creative programmers have found many other applications since then. An in-depth look at LINQ is quite telling when trying to assess Microsoft's position regarding functional programming in the “old” .NET languages (that is, leaving F# out of the equation).

### LINQ to Objects

Many different features on both the language and the framework level play together for the experience provided by LINQ to Objects. The term LINQ to Objects usually describes the part of LINQ that works entirely within your application, that is, with native .NET objects as opposed to data that is queried from elsewhere. The latter scenario is also discussed later in this section, but for now the focus is what you can do with objects alone.

A very simple example of a LINQ query is this:

```
var values = new[] { 1, 2, 3, 4, 5, 6, 7, 8 };
var valuesGreater =
    from v in values
    where v > 5
    select v;
```

Starting from a simple array of integer values, the query selects those values that are greater than 5. It's important to understand that the query expression itself is just syntactic sugar, which is translated by the C# compiler into method calls. The API of LINQ is therefore language agnostic, and it could even be used from a .NET language that doesn't have any special LINQ syntax. Here's an equivalent of the preceding code, without using the LINQ Expression feature of C# 3.0:

```
var values = new[] { 1, 2, 3, 4, 5, 6, 7, 8 };
var valuesGreater =
    values.Where(v => v > 5).Select(v => v);
```

Where and Select are extension methods being called, threading through the values array, filtering, and then selecting. The Select call is not strictly necessary, and the compiler doesn't really generate it; it was just left in for completeness' sake. Of course the functionality itself could be written without LINQ — with the help of the Filter function as introduced in Chapter 12, for instance:

```
var values = new[] { 1, 2, 3, 4, 5, 6, 7, 8 };
var valuesGreater5 =
    Functional.Filter(v => v > 5, values);
```

If you really want the Select, the function Functional.Map() does the same thing:

```
var people = new[] {
    new Person() { Name = "Harry", Age = 22 },
    new Person() { Name = "Jodie", Age = 35 },
    new Person() { Name = "William", Age = 56 },
    new Person() { Name = "Susan", Age = 41 }
};
```

```
var agesGreater40 =
    from p in people
    where p.Age > 40
    select p.Age;
```

```
// or with Extension Methods
var agesGreater40_2 =
    people.Where(p => p.Age > 40).Select(p => p.Age);
```

```
// or with Functional
var agesGreater40_3 =
    Functional.Map(p => p.Age, Functional.Filter(p => p.Age > 40, people));
```

You know how Functional.Map() and Functional.Filter() work, their implementations were discussed in Chapter 12 in more detail. The LINQ functions Where() and Select() work the same way, with one important difference: they are extension methods, which allows you to use them in that nice chained way. This makes the API appear monadic in nature — the chaining of operations on a particular type is a monadic idea.

It is unfortunate that Microsoft decided to allow extension methods only with their first argument specifying the type that is being extended. The Functional functions don't have the collection itself as their first argument, to facilitate easier reuse for currying and partial application, which means they can't be used as extension methods in this case.

Looking at the extension method version of the preceding LINQ code, you notice that there are lambda expressions being passed to the Where() and Select() functions. These lambdas get constructed by the compiler automatically based on the criteria used in the LINQ expression. Finally, the compiler needs to be able to find the helper methods that make LINQ work, and these live in a class called Enumerable in the namespace System.Linq. As the following table shows, there are many other extension methods defined in that class, not all of which have a corresponding keyword on the language side of LINQ.
