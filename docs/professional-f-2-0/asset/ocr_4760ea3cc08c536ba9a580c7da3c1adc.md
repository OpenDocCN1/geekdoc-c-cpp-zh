things to pass through an API seam, especially for things that would take the role in C# of a data transfer object.

# Passing Functions to F# Functions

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

# Dealing with F# Discriminated Unions from C#

Discriminated unions, from the standpoint of the C# programmer, have the appearance of Enums, but do not quite match up with them. As a result of this, it is not terribly common for F# programmers to expose discriminated unions in APIs. However, if an API returns such a discriminated union, it is helpful to have a sense of what will happen. Consider the following: