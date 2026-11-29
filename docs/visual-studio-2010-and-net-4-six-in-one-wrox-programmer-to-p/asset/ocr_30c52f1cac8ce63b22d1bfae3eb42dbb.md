# Object Expressions

You can instantiate interfaces using *object expressions*:

```
let audi2000 =
    ( new ICar with
        member this.Name = "Audi"
        member this.Year = 2000 )
```

Object expressions are used for implementing interfaces on-the-fly. Any given object expression must give the implementation for all interface members:

```
let bmw525i2004 =
    ( new ICarModel with
        member this.Name = "BMW"
        member this.Year = 2004
        member this.Model = "525i" )
```

You can also define new class types that implement interfaces, as many as you prefer:

```
type Citroen(model: string, year: int) =
    interface ICar with
        member this.Name = "Citroen"
        member this.Year = year
        member this.Model = model
```

# Objects

Ordinary class types can be instantiated using their constructors and the optional new keyword.

```
let audi2000 = Car("Audi", 2000)
let bmw525i2004 = new BMW("525i", 2004)
```

# Object State via let Bindings

Now that you have seen how to define class types and interfaces, how object expressions work, and you can instantiate both to make objects, there are a few additional details you should be aware of.

Foremost, you can add construction-time state to your objects using let bindings in the class definition:

```
type Rectangle(height, width) =
    let area = height*width
    let diagonal = Math.Sqrt(height**2.0 + width**2.0)
    member this.Area = area
    member this.Diagonal = diagonal
```

These let bindings, similar to the type/constructor arguments, are visible in the entire type definition, and they are computed only once as the object is being constructed. They need to be placed before the members; otherwise, you will get a compiler error.