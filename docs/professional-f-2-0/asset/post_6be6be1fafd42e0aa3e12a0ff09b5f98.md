
Notice that the declaration of the method is no different than any other method on the class; the F# compiler will effectively “reorder” the order of parameter invocation to line up correctly with the method being invoked:

```
let pl = new Person("Meredith", "Solomon", 28)
    let window =
        pl.WhoWhatWhereWhenWhy(
            whenever=System.DateTime.Now,
            where="in the sitting room",
            what="relaxing",
            whys="because I'm tired")
    System.Console.WriteLine(window)
```

The method being invoked need not be written in F#; any method written in any .NET language can be invoked using named parameters:

```
System.Console.WriteLine(args=[||], format="This is a message")
```

This facility is available to any .NET assembly called by F# because the CLR requires languages to capture the parameter names as part of the compilation information and store them in the assembly for later use. This is particularly useful when invoking methods on assemblies written to assume a named-argument language facility, such as that provided in Visual Basic. (By far, the most common scenario for this is when invoking Microsoft Office assemblies, which were written to assume a Visual Basic client.)

## Optional Parameters

Some methods may have a varying “set” of parameters that can be passed individually, in groups, or as a complete set; in other words, a given method may have up to four potential parameters, and if F# supported only method overloading, 24 different method overloads would need to be written to support all of the possible permutations.

Because F# recognizes that sometimes a method simply doesn’t need some or all the parameters to a method, F# allows method arguments to be marked in their definitions as optional, using the ?:

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable a = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.Greet(otherPerson : Person) =
        System.Console.WriteLine("{0} says \"Howdy\" to {1}",
            p.FullName, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.WhoWhatWhereWhenWhy(what,
        where,
        whenn : System.DateTime,
        why) =
    System.String.Format("{0} is doing {1} at {2} on {3} " +
    "because {4}",
    p.FullName, what, where, whenn, why)
member p.Alibi(?what : string,
    ?where : string,
    ?whenn : System.DateTime,
    ?why : string) =
()
```

When a parameter is marked this way, it changes its type declaration slightly, to an Option instance of the declared or inferred type. Thus, in the preceding example, each of the string parameters is now implicitly declared as a string option, and the same is true of the DateTime instance.

Calling the method can be done using either traditional placement syntax, or named-argument syntax, or even a combination of the two:

```
let alibi1 = p1.Alibi("relaxing", "in the sitting room",
System.DateTime.Now, "because I'm tired")
let alibi2 = p1.Alibi("relaxing", "in the sitting room",
why="because I'm tired",
whenn=System.DateTime.Now)
```

Because of all the Option instances, implementing the body of this method can be tricky using traditional if/else constructs; by the way, this is another place where pattern-matching can be incredibly useful:

```
member p.Alibi(?what : string,
?where : string,
?whenn : System.DateTime,
?why : string) =
match (what, where, whenn, why) with
| (Some(wht), Some(whr), Some(whn), Some(why)) ->
System.String.Format("{0} did {1} {2} on {3} because {4}",
p.FullName, wht, whr, whn, why)
| (None, None, None, None) ->
System.String.Format("{0} has no alibi at all",
p.FullName)
| _ ->
System.String.Format("{0} has no alibi at all",
p.FullName)
```

See Chapter 6 for more details on pattern-matching.

Optional arguments must come after any nonoptional arguments in the parameter list. Optional arguments are also only available to members, not functions declared via let bindings inside the class.

F# does not provide for any sort of default parameter value, such as we find in languages such as C++, but much the same effect can be had via the use of a defaultArg function defined somewhere where the member method can find it:

```
member p.AnotherAlibi(what : string, ?when : string,
    ?why : string) =
    let when = System.DateTime.Now
    let defaultArg x y = match x with None -> y | Some(v) -> v
    let wht = defaultArg what "nothing"
    let whn = defaultArg when System.DateTime.Now
    let why = defaultArg why "of no reason"
    System.String.Format("{0} did {1} '{2}' because '{3}'",
        p.FullName, wht, whn, why)
```

![](img/1a8325e3442402ea66a50047eacf6e46_149_0.png)

When invoking optional arguments by name, the Option value (Some(x) or None) can be explicitly passed by prefixing the named optional argument with a ?, just as it is declared:

```
let alibi3 = p.Alibi("relaxing", "in the sitting room",
    ?why=Some("because I'm tired"),
    when=System.DateTime.Now)
```

Note that, of course, method parameters can also be explicitly declared as Option types, without resorting to the preceding syntax. In general, F# developers will again want to choose one of the two syntaxes and be consistent, at least within a single class, module, or assembly.

## STATIC MEMBERS

Declaring a member to be static (that is, a member that is not associated with any particular instance of that type) is strikingly similar to how it is done in other languages: a modifier, static, appears before the member definition. No self-identifier prefix is placed on the member definition, because the member is not associated with an instance of the type and therefore needs no identification.

Properties can be declared as static, as can methods:

```
[<Class>]
type Skynet() =
    static member CreateTerminator() =
        new Person("T", "800", 0)
    static member AfterJudgmentDay
        with get() =
            let jd = new System.DateTime(1997, 8, 29)
            System.DateTime.Now.ToBinary() > jd.ToBinary()
```

Accessing a static property is just as it is for most other .NET languages, prefixing the method or property with the type name:

```
let T800 =
    if Skynet.AfterJudgmentDay then
        Skynet.CreateTerminator()
    else
        new Person("Arnold", "Schwarzenegger", 50)
```

Fields can also be declared as static, using val-based syntax similar to that seen for instance fields, with all the usual dire warnings about shared state and recommendations to avoid it:

```
[<Class>]
type Skynet() =
    [<DefaultValue>]
    static val mutable private terminatorsBuilt : int64
    static member CreateTerminator() =
        static val mutable terminatorsBuilt <- Skynet.terminatorsBuilt+1L
        new Person("T", "800", 0)
    static member AfterJudgmentDay =
        with
            let jd = new System.DateTime(1997, 8, 29)
            System.DateTime.Now.ToBinary() > jd.ToBinary()
    static let humansKilled = 3000000000L
```

Code snippet Class.fs

The static let creates an immutable, private field, unless prefixed with the mutable keyword, as described in the discussion about let-declared fields earlier in this chapter. Note that just as with the val-declared static field, let-declared fields also need to be prefixed with the type name when referenced, even within the type itself.

## Operator Overloading

F# permits the definition of methods whose name is actually a set of non-alphanumeric symbols, frequently known as operator overloading in other languages. Technically, that term is inappropriate here, because F# not only allows the definition of methods whose name matches that of traditional operators (+, -, and so on) but also to define new operators that have never been defined before.

Defining an operator is similar to defining a static method, except that the operator symbol is used instead of an alphanumeric name and wrapped in parentheses:

```
[<Class>]
type Munchkin() =
    let mutable lv = 1
    let mutable armor : Item =
