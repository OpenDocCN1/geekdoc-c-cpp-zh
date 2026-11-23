theme throughout the F# language, and if the need for mutable elements is necessary, F# permits it via the mutable keyword modifier on the let binding declaration:

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " * " + ln
    let constructionDate = System.DateTime.Now
    let leapYearBaby =
        if constructionDate.Month = 2 &&
            constructionDate.Day = 29
        then true
        else false
    do
        if constructionDate = System.DateTime.Now then age <- age+1
        (!) if as this = Person(*, **, *, 0) then
            System.Console.WriteLine(this)
        new (fn, ln) as this = Person(fn, ln, 0) then
            System.Console.WriteLine(this)
```

Code snippet Class.fs

While the declared element is still internal to the class, it can now be modified, usually through a method call or property setter (described next).

Regarding the difference between using let versus val declarations, it is important to note that val always introduces a field, whereas a let binding can introduce either a method or a field, with the compiler determining which is more appropriate. For this reason, F# developers may find themselves occasionally reaching for val in those situations when they need to ensure a field is introduced, as opposed to a property or a method that returns a constant value.

# Creating

After the type is defined, creating an instance of the type is strikingly similar to the process in C# or Visual Basic: The new keyword, followed by the type name, followed by values intended for the constructor's parameter set, cause the CLR to create an instance of that type and invoke its constructor:

```
let p1 = new Person("Ted", "Neward", 38)
```

Any of the constructors defined on the type are available for use, and each returns a new object, as expected:

```
let p1 = new Person("Ted", "Neward", 38)
let p2 = new Person("Aaron", "Erickson")
let p3 = new Person()
```

In classic CLR tradition, each of these is a garbage-collected, reference-tracked object and will only be destroyed when the last reference to the object goes out of scope, which in this case will be when the method exits.