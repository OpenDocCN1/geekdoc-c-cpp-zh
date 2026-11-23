# MEMBERS

Much of the time, simply providing constructors to a type is not sufficient to make it useful — classes also generally want to have means by which to access the data passed in during construction (or derived from that data), and/or provide behavior that users of the class may want to use. For these situations, F# allows the provision of members to the class, typically using the member keyword, followed by a self-identifier prefix and then the name by which a member wants to be known; an example of such a member has already been demonstrated so far:

![](bbox=[0.031, 0.263, 0.081, 0.343])

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let fullName = fn + " " + ln
    let constructionDate = System.DateTime.Now
    let leapYearBaby =
        if constructionDate.Month = 2 &&
            constructionDate.Day = 29
        then true
        else false
    new () as Person("", "", 0) then
        System.Console.WriteLine(p)
    new (fn, ln) as this as Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p.IsPerson = true
```

Code snippet Class.fs

In general, the F# compiler infers the type of the member — a method or property — based on the definition after the member name. In the preceding case, because the IsPerson member simply returns a constant value, F# infers the IsPerson member to be a read-only Boolean property.

# Properties

Defining additional properties on the type can often take the same form as the one previously demonstrated, often providing access to the data passed in during construction:

![](bbox=[0.031, 0.723, 0.081, 0.803])

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let fullName = fn + " " + ln
    let constructionDate = System.DateTime.Now
    let leapYearBaby =
        if constructionDate.Month = 2 &&
            constructionDate.Day = 29
        then true
        else false
    new () as Person("", "", 0) then
        System.Console.WriteLine(p)
    new (fn, ln) as this as Person(fn, ln, 0) then
        System.Console.WriteLine(this)
    member p.IsPerson = true
    member p.FirstName = fn
```