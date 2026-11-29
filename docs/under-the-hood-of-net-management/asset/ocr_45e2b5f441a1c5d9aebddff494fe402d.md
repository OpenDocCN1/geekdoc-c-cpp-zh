copied. The parameter for the method does not need to be initialized before the call, but it must be initialized within the body of the method. This causes the IncrementOut method to always return 1. Calling the out function with an initialized variable will cause that value to be discarded.

# Reference types

Reference types include class types, interface types, array types, and delegate types. They differ from value types in that reference types store references to their values, and require memory allocation on the managed heap. Individual variables can reference the same value or object, and perform operations that affect other variables that have the same reference.

```
var person = new Person { FirstName = "Thomas", LastName = "Jefferson" };
var other = person;
person.LastName = "Paine";
Assert.AreEqual("Paine", other.LastName);
```

Listing 4.4: Two reference values can refer to the same memory location.

In this previous example, the only thing copied during the assignment statement was the reference – the person and other variables both refer to the same memory location on the heap.

# Boxing and unboxing

Value types can be converted to reference types through a process known as boxing, and back into value types through unboxing. In C#, this is as simple as casting the value type to a corresponding base type: System.Enum for enum types, and both System.ValueType and System.Object work for all value types. Boxed nullable types will