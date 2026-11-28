# 7.2 Object-Oriented Programming

CONCEPT: Object-oriented programming is centered around objects that encapsulate both data and the functions that operate on them.

There are two common programming methods in practice today: procedural programming and object-oriented programming (OOP). Up to this chapter, you have learned to write procedural programs.

Procedural programming is a method of writing software centered on the procedures, or functions, that carry out the actions of the program. The program's data, typically stored in variables, is separate from these procedures. So you must pass the variables to the functions that need to work with them. Object-oriented programming, on the other hand, is centered on objects.

Procedural programming has worked well for software developers for many years. However, as programs become larger and more complex, the separation of a program's data from the code that operates on it can lead to problems. For example, quite often a program's specifications change, resulting in the need to change the format of the data or the design of a data structure. When the structure of the data changes, the code that operates on the data must also be changed to accept the new format. Finding all the code that needs changing results in additional work for programmers and an opportunity for bugs to be introduced into the code.

This problem has helped influence the shift from procedural programming to object-oriented programming. OOP is centered on creating and using objects. An object is a software entry that combines both data and the procedures that work with it in a single unit. An object's data items, also referred to as its attributes, are stored in member variables. The procedures that an object performs are called its member functions. This bundling of an object's data and procedures together is called encapsulation.

> NOTE: In some object-oriented programming languages, the procedures that an object performs are called methods.

Figure 7-1 shows a representation of what a Circle object might look like. It has just one member variable to hold data and two member functions. The Circle object's member variable is radius. Its setRadius member function sets the radius, and its calcArea member function calculates and returns the area.

# Figure 7-1

| Circle |
| :--- |
| Member variables (Attributes) double radius; |
| Member functions void setRadius(double r) double calcArea() |