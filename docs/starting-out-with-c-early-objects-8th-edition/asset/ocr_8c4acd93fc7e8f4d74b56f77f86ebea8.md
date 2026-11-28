# 7.4 Creating and Using Objects

**CONCEPT:** Objects are instances of a class. They are created with a definition statement after the class has been declared.

A class declaration is similar to the blueprint for a house. The blueprint itself is not a house, but is a detailed description of a house. When we use the blueprint to build an actual house, we could say we are constructing an instance of the house described by the blueprint. If we wish, we can construct several identical houses from the same blueprint. Each house is a separate instance of the house described by the blueprint. This idea is illustrated in Figure 7-3.

# Figure 7-3

![](bbox=[0.231, 0.372, 0.762, 0.701])

A class declaration serves a similar purpose. It describes what the objects created from the class will look like when they are constructed. Each object created from it is called an instance of the class, and defining a class object is called instantiating the class.

Class objects for classes you define are created with simple definition statements, just like objects of classes defined in header files and just like variables. For example, the following statement defines circle1 and circle2 to be two objects of the circle class:

```
Circle circle1,
circle2;
```

They are two distinct instances of the circle class, with different memory assigned to hold the values stored in their member variables.