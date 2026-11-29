# Value types

Value types consist of simple types, enum types, struct types, and nullable types. Value types do not support user-defined inheritance, but they do have an inheritance chain as follows:

+   - Enums inherit from System.Enum, which inherits from System.ValueType
+   - nullable types are structs, and structs inherit from System.ValueType, which inherits from System.Object.

Variables of these types maintain their own copies of their data so, when a value is assigned from one variable to another, the data stored in the memory at one location (i.e. the memory allocated to the initial variable) is copied into the memory allocated for the new variable.

```
int x = 8;
int y = x;
Assert.AreEqual(y, 8);
Assert.AreNotSame(x, y);
```

Listing 4.2: Even if value types have the same value they may, in fact, refer to different locations.

The values may be equal, but modifying the value of y (e.g. with the ++ operator) will not affect the x variable. This is often the source of bugs when developers forget that changes to a value type parameter will not carry over to the calling method.

The exception to the One variable, one memory location rule is usage of the ref and out keywords, which we can see in Listing 4.3.