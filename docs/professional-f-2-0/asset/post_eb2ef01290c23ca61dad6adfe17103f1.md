
with get() = age
and set(newAge) =
    match newAge with
    | newAge when newAge > 0 ->
        age <- newAge
    | _ ->
        failwith "Age cannot be 0 or less"
member p.FullName with get() = fullName
member p.NameAndAge
    with get() =
        System.String.Format("{0} ({1}) years old",
            p.FullName, p.Age)

Accessing properties is almost exactly identical to the form used in other .NET languages, through a dot-qualified use of the property name on an object reference:

```fsharp
let p1 = new Person("Ted", "Neward", 38)
let p2 = new Person("Aaron", "Erickson")
let p3 = new Person()
for p in [p1; p2; p3] do
    System.Console.WriteLine("{0} is ({1}) years old",
        p.FullName, p.Age)
```

If the property is writable, it is updated through (again) the use of the destructive update (left arrow) operator, like so:

```fsharp
p1.Age <- p1.Age+1
```

## Named Property Initialization

When constructing a new instance of an object, if the class has one or more properties defined on it, F# permits initialization of those properties in the constructor syntax:

```fsharp
let ted = new Person("Ted", "Neward", Age=38)
```

This permits a more expressive style of programming and cuts down on the number of assignment statements, effectively making the written code more functional in style, even if the class being instantiated is more of a traditional imperative type.

Using this style, a developer could allow for a highly flexible style of construction by providing a zero-argument constructor and a set of read/write properties:

```fsharp
[<Class>]
type FlexiPerson(fn, ln, a) =
    let mutable firstName = fn
    let mutable lastName = ln
    let mutable age = a
    new () = new Person("", "", 0)
    member fp.FirstName
with get() = firstName and set(n) = firstName <- n
member fp.LastName
with get() = lastName and set(n) = lastName <- n
member fp.Age
with get() = age and set(n) = age <- n
```

Code snippet Class.fs

This then allows the developer to select precisely which properties should be initialized during construction:

```fsharp
let p5 = new FlexiPerson()
let p6 = new FlexiPerson(FirstName="Ted")
let p7 = new FlexiPerson(LastName="Neward", Age=38)
```

However, doing this carries a few drawbacks, the first of which is that every property must be mutable and thus create potential thread-synchronization points, which can require additional coding and testing. The second drawback stems from the fact that the developer must make sure the object is visible for use regardless of which properties were or weren't set, which means considering the full permutation of all possible properties set during construction and testing each of those permutations.

Similar flexibility can be achieved using optional parameters, described later in this chapter (in the “Methods” section). In the constructor:

```fsharp
[<Class>]
type OptiPerson(?firstName, ?lastName, ?age) =
    member fp.FirstName
    with get() = firstName
    member fp.LastName
    with get() = lastName
    member fp.Age
    with get() = age
```

This permits similar flexibility in construction:

```fsharp
let op5 = new OptiPerson()
let op6 = new OptiPerson(firstName="Ted")
let op7 = new OptiPerson(firstName="Neward", age=38)
```

But the second drawback, that of making sure the class is still usable safely for all possible constructor permutations, remains.

In general, this property-based initialization syntax is used when constructing traditional imperative object-oriented types with large numbers of properties, such as the WinForms library.

## Indexer Properties

Within the CLR, it is common for a class to provide a kind of collection interface through a special kind of property called an indexer; in the C# language, this appears in the language using the square-bracket operators, whereas Visual Basic uses the round-bracket operators, both of which deliberately remind the programmer of accessing elements in an array in their respective syntaxes. (The `Dictionary<K, V>` type in the `System.Collections.Generic` namespace is one such class.)

In F#, creating an indexer can take one of several forms.

To duplicate the classic C# form in which the property can be accessed via the square-bracket syntax, define a property named `Item`, which is the conventional name for the indexer property across the CLR, and use this slightly altered form of the property syntax:

```fsharp
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    new () as this = Person("", "", 0) then
        System.Console.WriteLine(this)
    new (fn, ln) as this = Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p1.Age
        with get() = age
        and set(newAge) =
            match newAge with
            | newAge when newAge > 0 ->
                age <- newAge
            | _ ->
                failwith "Age cannot be 0 or less"
    member p1.FullName with get() = fullName
    member p1.NameAndAge
        with get() =
            System.String.Format("{0} ({1}) years old",
                p1.FullName, p1.Age)
    member p.AgeGracefully() =
        System.Console.WriteLine("I feel wiser!")
        p.Age <- p.Age + 1
    member p.Item
        with get(organ) =
            match organ with
            | "Heart" -> "Ba-dump"
            | "Stomach" -> "Growl"
            | "Mouth" -> "Chomp chomp swallow"
            | "Brain" -> "Crackle crackle"
            | _ -> ""
```

When accessing the indexer, the F# form looks just slightly different than that of C#, in that the square-bracket form is still considered a member of the class, and so must be dot-prefixed, as any other member access must be:

```fsharp
System.Console.WriteLine("{0}'s heart says {1}",
    p1.LastName, p1.["Heart"])
```

Just as properties can be defined either as read-only or read-write, indexer properties can also be defined either as read-only (such as the preceding code), read-write, or rarely, write-only. In the event that a writable indexer property is defined, its set clause must be defined as returning unit.

Multiple indexer properties may be defined, so long as the parameters to the get (and/or set) of the indexer are different in either type or number.

Alternatively, if the indexer needs only be accessible from F# (or from another language that allows access to indexed properties, such as Visual Basic), then any name can be used for the property name:

![](img/1a8325e3442402ea66a50047eacf6e46_141_0.png)

```fsharp
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    new () as this = Person("", "", 0) then
        System.Console.WriteLine(this)
    new (fn, ln) as this = Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age
        with get() = age
        and set(newAge) =
            match newAge with
            | nAge when nAge > 0 ->
                age <- nAge
            | _ ->
                failwith "Age cannot be 0 or less"
    member p.FullName with get() = fullName
    member p.NameAndAge
        with get() =
            System.String.Format("{0} ({1}) years old",
                p.FullName, p.Age)
    member p.AgeGracefully() =
        System.Console.WriteLine("I feel wiser!")
        p.Age <- p.Age + 1
    member p.Item
        with get(organ) =
            match organ with
            | "Stomach" -> "Ba-dump"
            | "Throat" -> "Growl"
            | "Mouth" -> "Chomp chomp swallow"
            | "Brain" -> "Crackle crackle"
            | _ -> ""
    member p.Organ with get(name) =
        match name with
        | "Stomach" -> "Ba-dump"
        | "Throat" -> "Growl"
        | "Mouth" -> "Chomp chomp swallow"
        | "Brain" -> "Crackle crackle"
        | _ -> ""
```

Using this named indexer property looks a bit awkward for those used to the square-bracket style of indexer, because now the property name must take a parameter, which makes it look more like a method call:

```fsharp
let p1 = new Person("Jason", "Mauer")
System.Console.WriteLine("{0}'s heart says {1}",
    p1.FullName, p1.Organ("Heart"))
```

As with any indexed property, named indexer properties can be defined either as read-only (such as the preceding code), read-write, or rarely, write-only. Named indexer properties can also be overloaded, so long as the parameters to the indexer property differ in either number and/or in type:

![](img/1a8325e3442402ea66a50047eacf6e46_142_0.png)

```fsharp
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    new () as this = Person("", "", 0) then
        System.Console.WriteLine(this)
    new (fn, ln) as this = Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p.IsPerson = true
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age
        with get() = age
        and set(newAge) =
            match newAge with
            | newAge when newAge > 0 ->
                age <- newAge
            | _ ->
                failwith "Age cannot be 0 or less"
    member p.FullName with get() = fullName
    member p.NameAndAge
        with get() =
            System.String.Format("{0} ({1}) years old",
                p.FullName, p.Age)
    member p.Organ
        with get() =
            match organ with
            | "Heart" -> "Ba-dump"
            | "Stomach" -> "Growl"
            | "Mouth" -> "Chomp chomp swallow"
            | "Brain" -> "Crackle crackle"
            | _ -> ""
    member p.Organ
        with get(name) =
            match name with
            | "Heart" -> "Ba-dump"
            | "Stomach" -> "Growl"
            | "Mouth" -> "Chomp chomp swallow"
            | "Brain" -> "Crackle crackle"
            | _ -> ""
    member p.Organ
