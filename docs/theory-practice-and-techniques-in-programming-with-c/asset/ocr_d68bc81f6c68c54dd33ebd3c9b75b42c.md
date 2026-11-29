# 4.3.CLASSES, OBJECTS, AND MEMORY

# Key Notes

Once a class is defined, it can be used to create variables of its type known as objects. The relation between an object and a class is the same as that of a variable and its data type.

The syntax for declaring an object is

```
class_name = object_list;
```

where,

+   - class_name = the name of the class
+   - object_list = a comma-separated list of objects

# Memory Allocation for Objects

Before using a member of a class, it is necessary to allocate the required memory space to that member. The way the memory space for data members and member functions is allocated is different regardless of the fact that both data members and member functions belong to the same class.

# Learning Objectives

+   - How memory allocation is done in C++ for objects and classes?
+   - Write a program to declare objects and display their contents.

# Definition

We have probably given you the impression that each object created from a class contains separate copies of that class's data and member functions. This is a good first approximation, since it emphasizes that objects are complete, self-contained entities, designed using the class definition. The mental image here is of cars (objects) rolling off an assembly line, each one made according to a blueprint.

Actually, things are not quite so simple. It is true that each object has its own separate data items. On the other hand, contrary to what you may have been led to believe, all the objects in a given class use the same member functions. The member functions are created and placed in memory only once when they are defined in the class definition. This makes sense; there is really no point in duplicating all the member functions in a class every time you create another object of that class, since the functions for each object are identical. The data items, however, will hold different values, so there must be a separate instance