constructor is invoked.

6. If a class has a member that is an object of another class and this member object's constructor requires arguments, you must pass these arguments using a constructor initializer:

```
SomeClass::SomeClass( ... )
{
    : memberObject(arg1, arg2)
    .
    .
    .
}
```

If there is no constructor initializer, the member object's default constructor is invoked.

7. To achieve dynamic binding of an operation to an object when passing class objects as arguments, you must

+   - Pass the object by reference, not by value.
+   - Declare the operation to be **virtual** in the base class declaration.

8. If a base class declares a virtual function, it must implement that function even if the body is empty.

9. A derived class cannot redefine the function return type of a virtual function.

# Summary

Object-oriented design (OOD) decomposes a problem into objects—self-contained entities in which data and operations are bound together. In OOD, data is treated as an active, rather than passive, quantity. Each object is responsible for one part of the solution, and the objects communicate by invoking one another's operations.

The OOD process begins by identifying potential objects and their operations. Brainstorming is used to produce a list of possible classes in the problem. Filtering reexamines the classes, looking for duplicate classes, unnecessary classes, and missing classes. CRC cards are then written for the classes that survive the filtering phase. Next, scenarios are examined to determine the responsibilities of the classes. Finally, algorithms are written to carry out the responsibilities and concrete data representations are chosen.

Object-oriented programming (OOP) is the process of implementing an object-oriented design by using language mechanisms for data abstraction, inheritance, and dynamic binding (polymorphism). Inheritance allows any