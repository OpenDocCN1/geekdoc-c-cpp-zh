```
type IGlutton =
    inherit IDrinker
    inherit IEater
    abstract EatAndDrink : unit -> unit
```

Any type that implements the IGlutton interface must now provide definitions for the members of IDrinker, IEater, and the new method introduced in IGlutton.

# OBJECT EXPRESSIONS

At times, an F# developer wants to create an implementation of an interface or derived type, but the implementation of this type is used so rarely its definition doesn't seem worth creating a named type for it. In those scenarios, F# permits the creation of an object expression, essentially an anonymously named type that implements a given interface or inherits from a base class and provides, at the point of its creation, the necessary implementation:

```
let p = { new IDrinker with
    member this.Drink() =
        System.Console.WriteLine("Sip")
    member this.FavoriteDrink =
        "Macallan 25" }
p.Drink ()
```

The reference returned from an object expression is the type specified after the new keyword. Object expressions can also work with any type, abstract or otherwise:

```
let p2 = { new Person ("Ted", "Neward", 38) with
    member this.DoTheCloneThing() = null
    member this.Work() =
        System.Console.WriteLine("Writing a book!") }
p2.Work ()
```

As demonstrated, any constructor parameters to the object expression follow the typename, as with any other construction statement. The curly-braces around the expression are also required; they cannot be omitted.

# SUMMARY

As has already been noted, F# supports the full range of object-oriented features, meaning that F# can do everything that any other object-oriented language can do, including implementation inheritance and the ability to define and consume interfaces. F# is a “fully-loaded” object-oriented language.

But at times the desire isn’t to add variability through inheritance. Instead, the necessary design stroke is to create classes that can vary a particular type or set of types used throughout the class definition. This is known as parametric polymorphism, and more colloquially as generics, and is the subject of the next chapter.