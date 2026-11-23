
with get(id) =
    match id with
    | 1 -> "Ba-dump*"
    | 2 -> "Growl!"
    | 3 -> "Chomp chomp swallow"
    | 4 -> "Crackle crackle"
    | _ -> "*"

Note that for any given indexer property, named or otherwise, the get/set clauses must specify matching parameter lists for any given definition; in other words, the get clause parameter list must match that of the set clause.

## Methods

Conceptually, a method is not all that different from a function (see Chapter 13), in that both model some kind of behavior, and frequently the two are interchangeable. As working definitions, we define “behavior defined as part of a class” as a method, and “behavior defined outside of a class” as a function, though these definitions aren’t ironclad. In the interests of full disclosure, though, be aware that despite the conceptual similarities to a function and a method — both model behavior, both accept some number of parameters and yield a value, and so on — the F# language does treat the two as quite different creatures at times, so although both are frequently interchangeable, this isn’t always the case, and there are numbers of things a function can do that a method can’t, and vice versa.

The definition of a method on a class can take two forms: If the method is intended as an internal-only definition, it can be introduced via a let binding, whereas if it is intended as a public-facing definition, it is typically done via a member definition.

Defining a member method is not significantly different from defining a property, save that the parameters to the method are captured in an argument list in parentheses immediately after the method name, similar to the style seen in C#:

![](img/1a8325e3442402ea66a50047eacf6e46_143_0.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
```

Calling a method looks much like it does in any other .NET language, using the object reference, the dot-qualified name of the method, and the list of values to pass as arguments to the method:

```
p1.Greet(p2, "Howdy!")
```

The parameters in the method's parameter list can either be inferred or specified explicitly with type annotations, or a mix of both, as shown. The return type of the method is inferred from the last expression defined in the body of the method, without any explicit return type declared.

![](img/1a8325e3442402ea66a50047eacf6e46_144_0.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
```

So far, methods aren't all that different from their C# cousins.

However, methods may also be written in what F# refers to as “curried” form (because the format looks like what curried functions will look like when we discuss them in Chapter 13), where the arguments after the method may be listed after the method name without parentheses:

![](img/1a8325e3442402ea66a50047eacf6e46_144_1.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.CurriedGreet target message =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, target)
```

This is only accepted when the parameters are inferred; type descriptors cannot be present when working with this style. Stylistically, lots of F# methods are written this way, particularly because when done this way, methods can be curried just as functions can, whereas using the parenthesized style requires the complete set of parameters (excepting those marked as optional).

Because of the similarity of syntax between F# tuples and C# methods, it’s important to point out that these two methods are legal overloads because they represent two entirely different method signatures:

```
member p.Greet(target : Person, message) =
    System.Console.WriteLine("{0} says {1} to {2}",
        p.FullName, message, target.FullName)
// ...
member p.Greet(target : Person, message : string) =
    System.Console.WriteLine("{0} says {1} to {2}",
        p.FullName, message, target.FullName)
```

The first is a method taking a single argument, a two-argument tuple (of Person * string). The second is a method taking two arguments, one of Person and the other of string. In most direct invocation cases, F# can silently “convert” or accept either syntax, but it’s important to realize that the two are different: only the first form will be curried, whereas the second form will support method overloading (because the types of the tuple argument will be different). As a result, mixing the two styles inside a single class is highly discouraged.

> The above paragraph is slightly deceptive. While the F# language allows the developer to define overloaded methods that use both curried and tupled arguments, calling them is another matter. Attempts to write p1.Greet(p2), assuming p1 and p2 are Person objects, will result in the compiler disallowing the call, citing “One or more of the overloads of this method has curried arguments. Consider redesigning these members to take arguments in tupled form.” So, again, while it is theoretically possible to overload based on curried-vs-tupled style arguments, it’s really, really strongly discouraged.

## Overloaded Methods

Just as with other .NET languages, the F# environment supports overloaded methods: methods with the same name, whose signature differs either in the number of arguments (the arity of the method), the parameter types of the arguments, or both:

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.Greet(otherPerson : Person) =
        System.Console.WriteLine("{0} says 'Howdy!' to {1}",
            p.FullName, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
```

Code snippet Class.fs

Just as with C# or Visual Basic, F# does not permit overloading based on return type — the argument list to the overloaded method must somehow be different so that the right one can be selected based on what arguments are passed in the method invocation. In addition, F# has an extremely difficult time with overloaded methods and curried-style methods; so as a general rule, choose either the curried style for a given method name, or an overload style, but not both.

Because F# doesn't do as many implicit conversions (such as automatically widening an int to a float or double) as C# or Visual Basic does, F# developers looking to avoid having to do explicit widening casts will find overloading methods to be useful. However, in general, community F# code to date doesn't create quite as many overloaded methods as seen in C# or Visual Basic code, so new F# developers should exercise caution when creating lots of overloaded methods.

## Named Parameters

At the point of invocation, F# permits method parameters to be specified in an out-of-order style using named parameters, much as Visual Basic supports, for those methods where the order of the parameter invocation can be hard to remember:

![](img/1a8325e3442402ea66a50047eacf6e46_146_0.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.Greet(otherPerson : Person) =
        System.Console.WriteLine("{0} says 'Howdy!' to {1}",
            p.FullName, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.WhoWhatWhereWhenWhy(what,
        where,
        whenn : System.DateTime,
        why) =
        System.String.Format("({0} is doing {1} at {2} on {3} " +
            "because {4})",
            p.FullName, what, where, whenn, why)
```

Code snippet Class.fs
