# Class Types, Objects, and Object Expressions

You define class types by defining various *members* for them. Members can be *properties* or *methods*, similar to other .NET languages. Consider the following definition:

```
type Car(name: string, year: int) =
    member this.Name = name
    member this.Year = year
```

This defines a new class type called `Car` that has one constructor taking two arguments, and exposes those via two properties. Properties behave like method calls, except that they don't take arguments. This means that calling the same property multiple times will evaluate the body of the property every time. This is important to remember if you have state manipulation (for example, logging) in your property definitions. Also, note that all members are assumed to be public unless you otherwise specify by prefixing them with the appropriate access modifier.

```
member internal this.Year = year
```

# Inheritance

You can inherit from an existing type by adding the `inherit` clause. If you need to access the base instance, you can use the `base` keyword.

```
type BMW(model: string, year: int) =
    inherit Car("BMW", year)
    member this.Model = model
```

Inheritance is a less frequently used concept in F# programming. One of the many reasons is that inheritance is not a composable abstraction because it makes objects more complex and only conceivable up to a certain level, whereas functional programming aims to use simple (but powerful) composable building blocks such as higher-order functions.

# Interfaces

An alternative to implementation inheritance is using interfaces to define traits that can be supported without having to share a common object ancestry. Interfaces are abstract types, in the sense that they contain a “skeleton” or signature of a class type:

```
type ICar =
    abstract Name : string
    abstract Year : int
```

Note that interfaces can only describe instance member requirements, without having to name the instance itself in the signature. Also, they can't contain constructors or take arguments. Interfaces can also be inherited to create a *hierarchy of interface types*:

```
type ICarModel =
    inherit ICar
    abstract Model : string
```