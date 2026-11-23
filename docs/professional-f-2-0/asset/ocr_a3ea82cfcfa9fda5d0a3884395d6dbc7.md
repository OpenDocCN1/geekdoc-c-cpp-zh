```
inherit Person(fn, ln, a)
let gpa = 0.0
do System.Console.WriteLine("Whoo-hoo College!")
new() = Student(" * ", 0, "", "")
new(fn, ln, a) = Student(fn, ln, a, "", "")
member s.FormalName = s.FirstName + " " + s.LastName
member s.Subject = sub
member s.School = sch
override s.Work() =
    System.Console.WriteLine("Studying!")
override s.Salary =
    with set(v) = System.Console.WriteLine(v)
```

It's not often that splitting up the behavior of a property is necessary, but it's always comforting to know that such a solution is possible for those odd situations where it is needed.

> For the CLR-trivia-minded, the CLR actually supports an even deeper "split," in that IL allows for the definition of a property where a get is abstract/virtual and a set is not, or vice versa. Earlier versions of F# accidentally supported this, but this was removed in Beta 2.

# CASTING

Frequently, when using inheritance, it's important to know whether a given object instance is of a particular derived type; remember, in the .NET environment, a reference to an object isn't always pointing to the object that derived type, because, as described earlier, a derived type object can be passed anywhere a base type is expected:

```
[<Class>]
type Person(fn, ln, a) =
    // ... as above
```

```
[<Class>]
type Student(fn, ln, a, sub, sch) =
    // ... as above
```

```
let s = new Student("Ted", "Pattison", 50, "Beer",
```

```
let p = new Person("Ted", "Neward", 38)
```

```
p.Greet(s)
```

In this particular example, the method defined has no real idea what kind of object is passed in, other than that at some point in its inheritance chain, Person is involved. To discover more about the actual object passed in, F# permits several different kinds of casting operations, using different cast operators, depending on the exact kind of cast desired.