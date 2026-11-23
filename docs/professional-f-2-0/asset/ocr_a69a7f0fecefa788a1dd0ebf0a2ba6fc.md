These two functions can make the definition of custom relational operators (<, >, and so on) almost trivial.

```
<AbstractClass>}
type Person (fn, ln, a) =
    Inherit System.Object()
    override this.GetHashCode() =
        hash (fn, ln, a)
    override this.Equals(other) =
        compare this (other :?> Person) = 0
    member p.FirstName = fn
    member p.LastName = ln
    static p.op_Equality (l, r) = (compare l r) = 0
    static member op_LessThan (l, r) = (compare l r) < 0
    static member op_GreaterThan (l, r) = (compare l r) > 0
```

However, the definition of those operators (op_Equality, op_LessThan, and op_GreaterThan) are only necessary if this type is to be consumed from languages other than F#; so long as the type implements the IComparable interface, F# knows how to use it via standard operator definitions defined for =, <, >, and their brethren.

# INTERFACES

As developers familiar with C# and Visual Basic will already know, interfaces define a set of behavior (methods, properties, and so on) that any implementing class must provide or else be considered abstract and therefore uninstantiable. Within the .NET environment, interfaces are used to allow a type to belong to a group of related types without having to use up the (single) implementation inheritance slot because a type may inherit from any number of interfaces.

F# permits both interface implementation, meaning an F# type can incorporate an interface as part of its definition, and interface definition, meaning F# can define new interface types. The syntax for doing so is remarkably consistent with the definition of types, to the point where the F# developer can often ignore the details between classes and interfaces when defining them.

Again, this is in keeping with F#'s desire to let developers focus on the problem rather than the physical details of how code should be laid out. However, it can seem entirely too subtle to developers used to having full control over those details; fortunately, for those developers who want to have full control, F# again provides some constructs to make the design and implementation of interfaces more explicit.

# Implementation

Implementing an interface on an F# type is not much different from inheriting from a base class, though the syntax is slightly different. The results of implementing an interface, however, are strikingly different.