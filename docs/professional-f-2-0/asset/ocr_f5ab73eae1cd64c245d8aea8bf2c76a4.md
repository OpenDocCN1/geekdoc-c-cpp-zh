the form of a new Tuple type in .NET 4.0. Consider the following F# member on the type defined in the previous section:

```
member this.MemberThatReturnsATuple() =
    ("Aaron", "Erickson", 37, new DateTime(2010, 3, 1))
```

From the point of view of a C# programmer, this member will return an object of type Tuple<string, string, int, DateTime>.

```
var someTuple = someSharpObject.MemberThatReturnsATuple();
    var firstValue = someTuple.Item1;
    var secondValue = someTuple.Item2;
    var thirdValue = someTuple.Item3;
    var lastValue = someTuple.Item4;
```

Tuples are very useful, but from the standpoint of C# programs, they are not terribly descriptive, especially outside the context of where they are used, as the names of the items of Item1, 2, 3, and so forth do not really describe much.

# Dealing with F# Records from C#

F# records generally come to C# as buckets that hold read-only properties. Consider the following simple record type defined in F#, and a member in FSharpLibrary that returns an instance of the record:

```
type PersonRecord = (FirstName:string;LastName:string;Age:int)
```

```
type FSharpLibrary() =
    member this.MemberReturnsARecord() =
        (FirstName="Aaron";LastName="Erickson";Age=37)
```

This is a common way for an F# program to return information to a C# program. This is especially true in the sense that it is not as common for F# to deal in objects, and hence, something that would be considered bad practice, the ever vilified “anemic domain” object, is just fine for moving information over an integration seam such as an F# API.

From the perspective of C#, the code is hardly unusual:

```
var someRecord = someSharpObject.MemberReturnsARecord();
    var firstName = someRecord.FirstName;
    var lastName = someRecord.LastName;
    var age = someRecord.Age;
```

Each of the properties in the record type works as expected. As we would expect, the properties of the F# object are immutable, just as they are on the F# side of the fence.

Creation of F# records from C# is simple as well:

```
//creation of a record (notice the generated ctor)
var aPerson = new PersonRecord("Matthew", "Erickson", 8);
```

It is notable that when F# compiles a record, it generates the appropriate constructor that does the initial population of the immutable values within the record. Records, used in this way, are not bad