At the heart of this discussion is whether the type being defined should be treated as an object — meaning it has an explicit sense of identity, and users will want to differentiate between two objects even if they have the same contents — or as a value — meaning only the contents of the instance are important, and if two objects have the same contents, then they are equivalent even if they are separate objects. Normally, developers use custom overrides of Object.Equals to define some kind of structural equivalence and/or comparison and rely on the default behavior of Object.Equals (or the static method Object.ReferenceEquals) to provide identity equality tests. But F#’s introduction of tuple types and discriminated unions throws that somewhat akimbo — if developers create a discriminated union, for example, they may want more control over how the F# language treats it for comparison and/or equality purposes.

The first two generate Equals() methods that will provide equality implementations similar to what .NET developers are used to for reference types (those that inherit from System.Object directly) and value types (those that inherit from System.ValueType, such as types using struct in C# or Structure in Visual Basic), respectively.

In other words, ReferenceEquality will generate an Equals method that will return true only if the two references point to the same object. (In fact, ReferenceEquality generates no new methods for Equals or GetHashCode, defaulting to those inherited from System.Object.)

Using StructuralEquality will force the F# compiler to generate an Equals method that will com‐ pare each of the fields in the type for equality, which implies that each of those fields must also have StructuralEquality semantics. If StructuralEquality is placed on a nonvalue type definition, the F# compiler will reject it.

If CustomEquality is used, then the compiler will enforce the presence of an Equals method on that type. If the F# developer provides a custom Equals method, implements the System.IEquatable or the System.Collections.IStructuralEquatable interfaces, the F# compiler will insist on having the CustomEquality attribute defined on that type.

NoEquality, as might be inferred, does nothing, but the compiler also takes note of this and fails the use of this type anywhere an “equality” type constraint is required. (Type constraints are described in more detail in Chapter 10.)

StructuralComparison, as its name infers, will generate an implementation of System.IComparable that “does the right thing,” meaning it compares each of the fields and returns –1, 0, or 1 based on the greater-or-lesser comparison of each of those fields, so that (for example) two tuples, when compared, behave as would be expected:

```
let t1 = (1, 1)
let t2 = (1, 1)
let t3 = (1, 2)
System.Console.WriteLine("*0", (t1 = t2)) // true
System.Console.WriteLine("*0", (t1 < t3)) // true
System.Console.WriteLine("*0", (t3 < t1)) // false
```

NoComparison generates nothing, and CustomComparison assumes (and enforces) that a custom implementation of the System.IComparable interface will be defined on the type.