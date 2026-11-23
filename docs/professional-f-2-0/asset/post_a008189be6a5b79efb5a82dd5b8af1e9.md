
things to pass through an API seam, especially for things that would take the role in C# of a data transfer object.

## Passing Functions to F# Functions

As understood from previous chapters where function composition is discussed, it is common for F# programs to accept functions as parameters. Consider the following F# member:

```
member this.MemberThatTakesAFunction a b func =
    func a b
```

This member is a simplistic member that applies func to a and b. Simple enough in F#, but this kind of thing becomes painful to use from C#:

```
//<calling a member that takes a function as a parameter
var uglyFunc = FuncConvert.ToFSharpFunc<int, FSharpFunc<int, int>>(
    a => FuncConvert.ToFSharpFunc<int, int>(b => a + b)
);
var operation = someFSharpObject.MemberThatTakesAFunction(2, 2, uglyFunc);
```

In the preceding example, few would disagree that the preceding uglyFunc, is misnamed. Not only does it require a reference to FSharp.Core to make the code at all (almost always a bad sign), but it also forces construction of the function in an unintuitive manner. Although it does reveal how the F# composes functions, there is no simple mapping from a more intuitive Func<int, int, int> you would use in C# to the int->int->int that F# is expecting. As a result, it forces the programmer to go through the F# mechanics of composition in C#, and as a result, writing a lot of unidiomatic and confusing C# code in the process.

A better way to allow C# to pass functions to F# code is to use the Func<> or Action<> types, as appropriate:

```
member this.IsBetterForCSharpInterop(a,b,func:Func<int,int,int>) =
    func.Invoke(a, b)
```

which can be called from C# and other .NET languages more idiomatically:

```
var betterResult =
    someFSharpObject.IsBetterForCSharpInterop(2, 2, (a, b) => a + b);
```

As a general rule, you should use natural F# functions when operating with other F# code, but when designing an API that will likely be called from other CLR languages, use Func<> or Action<> with those outside APIs.

## Dealing with F# Discriminated Unions from C#

Discriminated unions, from the standpoint of the C# programmer, have the appearance of Enums, but do not quite match up with them. As a result of this, it is not terribly common for F# programmers to expose discriminated unions in APIs. However, if an API returns such a discriminated union, it is helpful to have a sense of what will happen. Consider the following:

```
type CoolColors = Green | Blue | Purple
type FSharpLibrary() =
    member this.ReturnADiscriminatedUnion() =
        Blue
```

The preceding code is simple F# code that returns CoolColors.Blue, which is part of the CoolColors discriminated union. The following is perfectly good C# code that utilizes this:

```
var shouldBeBlue = someSharpObject.ReturnADiscriminatedUnion();
var shouldBeTrue = shouldBeBlue == CoolColors.Blue;
```

As can be seen, it is almost like working with an enumeration. However, unlike an enumeration, there is no ability to use the discriminated union in a switch statement, or do anything nearly as powerful as an F# match construct. One of the reasons discriminated unions are not recommended for use in APIs is that they tend to cause a number of ugly constructs in languages that are not suited for using them, such as:

![](img/1a8325e3442402ea66a50047eacf6e46_287_0.png)

```
if (shouldBeBlue == CoolColors.Blue)
{
    // do blue stuff
}
else if (shouldBeBlue == CoolColors.Green)
{
    // do green stuff
}
else if (shouldBeBlue == CoolColors.Plaid)
{
    // do crazy stuff
}
```

Code snippet CSharpLibraryUsedWithFSharp.cs

The preceding example is exactly the kind of C# code that most programmers want to get away from, especially given that anything that is making a decision like that in C# code based on a discriminated union could probably do so with much more clarity inside the F# library. Although it may be necessary in a case where you deal with third-party libraries, it is generally better to deal with discriminated unions in the world of F# rather than in C#.

## Working with F# Option Types from C#

F# option types are another one of those cases that may sometimes leak outside of the F# world but probably should remain in the F# world at least until there is a clean mapping in the CLR from F# to the rest of the CLR languages. Consider an API written in F# containing something like the following that uses an option int as a return value:

```
member this.ReturnAnOption() =
    if DateTime.Now.Hour = 6 then
        Some(6)
    else
        None
```

The poor C# user who uses this API is going to need to not only reference FSharp.Core (which has the type definition for options), but will also need to do something like the following to convert the option into a more appropriate type for C#:

```
//getting back an option
var mightHaveSomething = someFSharpObject.ReturnAnOption();
var someNullable =
    mightHaveSomething == FSharpOption<int>.None
    ? new int()
    : mightHaveSomething.Value;
```

Of course, there are some key differences between Nullable and F# options. Nullable applies only to structs, whereas FSharpOption applies to any kind of object. The F# programming is also more explicit in that it can differentiate between a null object and None — though truth be told, in practice, most of the time null and None have the same semantic meaning from the perspective of the C# programmer.

## RULES OF THUMB FOR WRITING F# APIS

In this chapter so far, various means of dealing with what C# programmers might call “F# oddities” have been covered. Over time, it is likely that many of these concepts from F# that are not easily expressed in the CLR will find their way in, much like Tuple<> has become a core part of the .NET framework. However, until something is in that core, it is far safer to write APIs that conform to things that map easily to other languages as they are currently defined.

To help write APIs that will interoperate nicely with other languages, consider the following rules of thumb:

- Avoid using `Tuple` as return types from APIs. Even though the concepts are supported in C# and other CLR languages in .NET 4.0, code that works with Tuple<> is often hard to read outside the context where the Tuple is defined.

- Avoid `FSharpOption` unless you are confident your API consumer can take a dependency on FSharp.Core. The FSharpOption<> type is, arguably, a better Nullable than a Nullable, something that can help C# programmers move away from using null as a sentinel value meaning None. However, the drawback of forcing the direct dependency to FSharp.Core is an important consideration, as is the complexity of dealing with a legacy codebase where Nullable and FSharpOption might end up getting mixed together, creating even more confusion than you started with.

- Record types are all good — use them at will. F# Record types allow a programmer to do in one line of F# code what often takes many lines of C#, expressing the concept of an immutable holder of data (that is, for transfer between systems) very cleanly.

- Avoid use of discriminated unions in public APIs. These are great for internal F# code, but to C# code, the language constructs for dealing with them in a way idiomatic to good C# simply are not present.

- Do not use F# native functions as parameter types in public APIs. Prefer Func<> and Action<> over native F# functions in APIs that pass functions around, as there is a great deal of pain involved for languages other than F# to create proper F# functional constructs.

- Use each language for its purpose. For the same reason C# is likely better than F# for expressing hardcore OO concepts, F# is better than C# for doing things like functional composition. Within those areas of strength, it is best to stick with the language at hand. Don't try to use F# to compose functions written in C#, and don't try to use F# in some elaborate C# inheritance chain. In an API where one interoperates with the other, select concepts that are cleanly expressed in both languages when working over the seam.

## SUMMARY

There are great reasons for being a polyglot — that is, proficient in multiple languages in a manner that allows the programmer to use each language where it is best suited. Many enterprise solutions have aspects that are best expressed in functions, such as business intelligence and complex calculations, where other aspects are best expressed in objects. By knowing not only how to use both languages, but also how to use them together, the .NET programmer is well suited to not only get the best of both worlds, but also to do so in a way that does not make both F# and C# code bases difficult to maintain.
