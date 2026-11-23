
Additionally, a fourth type of clause, the wildcard pattern, serves the case where the exception instance isn't needed and the F# programmer desires a "catch-all" case. The wildcard pattern is given by the _ character.

Notice that, as shown in the preceding example, the try...with construct is an expression, and as such yields a value. This means that, like the if construct described earlier, the various "branches" of the try...with must all yield a value that is type-compatible; in the preceding case, both the body of the try block and each of the with clauses return a string (which is then returned as the result of the whole expression).

## try...finally

The try...finally form of the exception-handling behavior is similar to try...with, with the difference that the finally clause has no exception instance specified, because it will be executed regardless of how the guarded block is exited. Note that, like its sister language C#, the finally clause does not handle the exception if one is thrown from within the guarded block, but simply executes and then proceeds to allow the exception to circulate further back up the call stack.

```
let results =
    try
        12 / 0
    finally
        System.Console.WriteLine("In finally block")
```

Again, like the try...with form, the try...finally form is an expression, meaning it yields a return value; however, because the finally clause itself isn't an actual result but merely a way in which to provide cleanup, "returning" a value out of the finally clause will have no effect on the code. In other words, this version of the previous example

```
let results =
    try
        12 / 0
    finally
        System.Console.WriteLine("In finally block")
        5
```

will not yield the value 5 but will still circulate the exception to higher stack frames because the exception has not yet been caught.

It is also possible to rethrow an exception that has been thrown and caught in a catch block, using rethrow.

As with all .NET languages, rethrowing an exception causes the runtime to immediately begin looking for catch handlers above the current stack frame — there is no difference between a thrown exception and a rethrow exception.

## Raising and Throwing Exceptions

Raising an exception in F# is accomplished via raise, as demonstrated here:

```
try
    raise (new System.Exception("I don't wanna!"))
finally
    System.Console.WriteLine("In finally block")
```

Raising an exception in F# is effectively the same behavior as using `throw` in C# or `Throw` in Visual Basic, constructing an `exception` instance (capturing a snapshot of the thread stack at the time) and immediately beginning the stack-frame-exiting to find an appropriate exception handler.

## Defining New Exception Types

Although the entire range of .NET exception types are available to the F# programmer for raising, in general it is considered bad form to throw an exception type that isn't particular to that library; in other words, when designing a new component, F# programmers should take care to define exception types that are specific to that component, so that programmers catching exceptions can discriminate exceptions thrown by different components and handle them accordingly.

F# provides two mechanisms by which new exception types can be defined: One that provides maximum compatibility with the rest of the .NET ecosystem, and one that requires a near-trivial amount of work. The first, which is to define a new class type, in a manner reminiscent of C# or Visual Basic, is discussed in more detail in Chapter 8: simply create a new class that derives (either directly or indirectly) from System.Exception.

The second involves the F# `exception` keyword, and at its simplest, defines an exception type that inherits from the F# base exception class `exn`:

```
exception MyException
```

The `MyException` type, defined like this, defines a new .NET class type that looks like the following, if it were to be written in C#:

```
public class MyExceptionException : Exception
{
    public MyExceptionException() { ... }
    public int CompareTo(Exception ex) { ... }
    public int CompareTo(object o) { ... }
    public bool Equals(Exception ex) { ... }
    public bool Equals(object o) { ... }
    public int GetHashCode() { ... }
    public int GetStructuralHashCode() { ... }
}
```

Note the name of the class — the F# compiler has silently appended the suffix `Exception` to the name of the exception type defined in F#, because it is a .NET convention that all exception type names be so named. Inside of F#, this will have no effect, but when calling F# code from other languages, it will need to be taken into account.

## SUMMARY

The control handling primitives of F# are, for the most part, identical to control primitives of other languages, with the difference that functions (described in Chapter 13) will often step in to take over some of the flow-control behaviors C# and Visual Basic programmers are used to using other language constructs to handle. For example, much of the imperative looping (while/do and the simple `for` expression) will be instead written to use recursion and pattern-matching. Much of the flow-control constructs in F# can be rewritten entirely using pattern-matching constructs, as discussed in more detail in Chapter 6.

## Composite Types

### WHAT'S IN THIS CHAPTER?

- Understanding option types
- Working with tuples
- Using arrays, lists and sequences
- Creating and using maps and sets

Like many other .NET languages, F# provides not only a set of primitive types for describing the basic atoms of data (strings, integers, and so on), but also a set of types for gathering those atoms into larger structures. These _composite types_ are also built into the language, and in some cases directly mirror capabilities found within the .NET Base Class Library or the CLR.

In many cases, F# developers will find that these composite types can serve where normally developers in other languages would have to create a complete class type. For example, as with many functional languages, F# developers can find that a collection of functions plus a tuple type instance or list instance can be sufficient to model the problem domain, without having to create a standalone class to represent the data. Much of the F# library is built in precisely this manner, wrapped into a module (see Chapter 11 for lexical scoping).

### OPTION TYPES

The simplest composite type to understand is the _option type_, which is effectively an either/or type similar in some ways to the Boolean data type, but with an entirely different purpose and use.

Options are similar to Booleans in that there are only two acceptable values for a given option, _None_, indicating an absence of value, and _Some_, which indicates a value. As can be easily inferred from the description here, options are used as a replacement for the null-checking that object-oriented languages traditionally use to determine the difference between “nothing” and “something”:

```
let nothing : string option = None
let something : string option = Some("Ted Neward")
System.Console.WriteLine("nothing = {0}", nothing)
System.Console.WriteLine("something = {0}", something.Value)
```

As is demonstrated here, options are tied to another type, the actual type “carried” as part of the Some value, which in this case, is a string. (The Option type is a generic type, which should be familiar to .NET developers, generics in F# are discussed in Chapter 10). F# allows us two different ways to specify an option type, one using the T option syntax (as shown here), or to use a more .NET/BCL-like syntax, which may seem more comfortable to the C# crowd:

```
let nothing : Option<string> = None
let something : Option<string> = Some("Ted Neward")
System.Console.WriteLine("nothing = {0}", nothing)
System.Console.WriteLine("something = {0}", something.Value)
```

It’s important to note that the two syntaxes are entirely equivalent and produce exactly the same IL; the former is preferred among functional-language programmers, but the latter may be more comfortable for object-oriented developers until the functional style becomes more intuitive. (We’ll see similar kinds of syntax when looking at list declarations later in this chapter.)

The option type serves as a simple type designed to differentiate between (as its name implies) “some” data and “no” data. Pragmatically, Option acts as a measure to avoid developers having to worry about null-object values and the inevitable NullReferenceException that gets thrown when forgetting to test for null before dereferencing the possibly-null value. Because None is an object instance just as any other object is, “None is perfectly acceptable as a target for comparisons and method calls:

```
let possibleValue =
    if (System.DateTime.Now.Millisecond % 2) = 0 then
        None
    else
        Some("Have a happy day!")
    if possibleValue.IsSome then
        System.Console.WriteLine("Ah, we got a good value. Good!")
        System.Console.WriteLine(possibleValue.Value)
```

This makes the use of Option vastly superior to the use of null and goes a long way toward removing a significant source of exceptions thrown at runtime. (Consider this a prescriptive piece of advice: Prefer Option to null as a return type indicating a lack of data or response.)

As is shown in the preceding code, testing an option value for Some-ness can be done several different ways. The Option type has several properties defined on it directly, such as the IsSome property already shown, which returns true if the underlying Option is a Some of some value, just as IsNone returns true if the underlying Option instance is set to None. Accessing the value of a Some is done through the Value property, but it is important to note that for None, Value will return null, so only access it when IsSome is true.

Technically, this isn’t true — the None value is, in truth, null under the covers (for optimization reasons), but many of the F# APIs are written specifically to handle the null-ness silently. This lends the idea that None is a “real” object value.
