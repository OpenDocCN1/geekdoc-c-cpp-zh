# # Aggregate Operations on Structs

In addition to accessing individual components of a **struct** variable, we can in some cases use **aggregate operations**. An aggregate operation is one that manipulates the **struct** as an entire unit.

> **Aggregate operation** An operation on a data structure as a whole, as opposed to an operation on an individual component of the data structure.

The following table summarizes the aggregate operations that C++ supports for **struct** variables:

| Aggregate Operation | Supported for Structs? |
| :--- | :--- |
| I/O | No |
| Assignment | Yes |
| Arithmetic | No |
| Comparison | No |
| Argument passage | Yes, by value or by reference |
| Return as a function's return value | Yes |

According to the table, one **struct** variable can be assigned to another. To do so, however, both variables must be declared to be of the same type. For example, given the declarations

```
StudentRec student;
StudentRec anotherStudent;
```

the statement