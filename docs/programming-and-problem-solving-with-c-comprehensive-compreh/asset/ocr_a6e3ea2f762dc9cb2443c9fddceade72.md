![](bbox=[0.12, 0.08, 0.88, 0.4])

FIGURE 12.3 Conceptual View of Two Objects

Be sure you are clear about the difference between the terms *object* and *member*. Figure 12.3 depicts two objects of the **TimeOfDay** class, and each object has nine members.

# Built-in Operations on Objects

In many ways, programmer-defined classes are like built-in types. For example, you can declare as many objects of a class as you like. You can pass objects as arguments to functions and return them as function values. Like any variable, an object can be automatic (that is, it is created each time control reaches its declaration and destroyed when control exits its surrounding block) or static (that is, it is created once when control reaches its declaration and destroyed when the program terminates).

In other ways, C++ treats structs and classes differently from built-in types. Most of the built-in operations do not apply to structs or classes. For example, you cannot use the + operator to add two **TimeOfDay** objects, nor can you use the == operator to compare two **TimeOfDay** objects for equality.

Two built-in operations that are valid for struct and class objects are member selection (.) and assignment (=). As with structs, you select an individual member of a class by using dot notation. That is, you write the name of the class object, then a dot, then the member name. The statement **TimeOfDay time3 =**