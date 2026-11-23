Syntactically, defining a type extension looks something like a type definition, with some restrictions:

```
type Student with
    member s.FullDescription = s.Name + " " + s.Subject
```

Because the compiler is playing some syntactic games here, and not changing the basic definition of the type's internals, no new fields may be added to the type, whether as val declarations or let declarations.

# Type extensions can add constructors:

```
type Student with
    new() = Student("", "")
    member s.FullDescription = s.Name + " " + s.Subject
```

And although it doesn't make much sense to do so without the ability to define fields, it's possible to introduce constructors that take additional parameters beyond the constructors defined on the original type:

![](bbox=[0.03, 0.42, 0.08, 0.48])

```
type Student with
    new() = Student("", "")
    new(name, subject, school) =
        Student(name, subject)
    member s.FullDescription = s.Name + " " + s.Subject
```

Code snippet Class.fs

Static members (and, by extension, "operators") are also fair game, as are instance and static methods.

Because type extensions are not part of the type, the type extension has no additional access to private members as any other method or function of any other type would have — that is to say, it has none and attempts to reference private members will generate a compile-time error.

Because this functionality is effectively a product of the compiler, type extensions can operate on any type defined in the .NET environment, including those defined in the Base Class Library:

```
type System.String with
    member s.IsUpper =
        s.ToUpper() = s
```

However, in general, type extensions should be treated with care, because now functionality relating to a class is being "spread out" over several different locations, which contradicts the basic point of object-oriented development, to gather up all the concerns relating to a given type into a single location (the class). As with many language features, when used judiciously, type extensions can simplify code significantly, but when flagrantly tossed around, type extensions can render otherwise well-written code into a mess that not even a mother would love (or could read).