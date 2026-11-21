# Using records with properties to implement lightweight structures

You create structures and classes to model entities. The fields in an entity represent the state of the entity. In many cases, this state may change over time. However, there will likely be situations where you want an entity to be immutable.

You've seen how you can create structures and classes with read-only and init-only properties to provide this immutability. However, the syntax for creating such a type can be a little long-winded. When you define an immutable object, you really just want to specify the names and types of its fields and get the compiler to generate the code that provides the implementation for you. Records, which were introduced in C# 9.0, provide this capability.

Think of a record as a lightweight structure. A record is a value type, with built-in capabilities to support immutability. Another feature of records is their notion of equality. When you compare two objects for equality, what are you actually doing? For classes, equality verifies that objects are actually references to the same item on the heap. For structures, equality is value-based: two structures are equal if they have fields that contain the same data. However, the default implementation of equality for a structure is through the Equals method inherited from ValueType. This implementation uses reflection to query the fields in the structures being compared and then performs a field-by-field check across the two structures.

This approach is very generalized, and although it works, it is not efficient. You can override the Equals method to provide your own version, but if you do so, you should also override the GetHashCode method. This method is called by various methods in the .NET libraries to ascertain the ID of an object, and no two instances of a structure should return the same value. The overall result is that an ostensibly simple structure can end up ballooning in size to provide the necessary coding infrastructure required to use the structure.

![](bbox=[0.14, 0.6, 0.18, 0.64])

> Note Structures created in Universal Windows Platform (UWP) applications and UWP class libraries aren't actually based on the ValueType base type. UWP apps use a different runtime that generates default implementations of these methods.

Returning to the student grades example from earlier, you could implement the Grade type as a structure, like this (some details have been omitted):

```
struct Grade
{
    public int StudentID { get; init; }
    public string Subject { get; init; }
    public char SubjectGrade { get; init; }
    public override bool Equals(object obj)
    {
        ...
    }
```