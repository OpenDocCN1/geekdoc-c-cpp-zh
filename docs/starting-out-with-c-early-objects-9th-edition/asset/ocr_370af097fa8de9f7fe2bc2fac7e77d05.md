# Introduction to Object-Oriented Analysis and Design

CONCEPT: Object-oriented analysis determines the requirements for a system to clarify what it must be able to do, what classes are needed, and how those classes are related. Object-oriented design then designs the classes and specifies how they will carry out their responsibilities.

So far you have learned the basics of writing a class, creating an object from the class, and using the object to perform operations. This knowledge is necessary to create an object-oriented application, but it is not the first step in designing the application. First, a programmer or an analyst must carefully analyze the problem to be solved to determine exactly what the program must be able to do. In OOP terminology, this phase of program development is known as the object-oriented analysis phase. During this time it is determined what classes are needed.

The process of object-oriented analysis typically includes the following steps:

+   1. Identify the classes and objects to be used in the program.
+   2. Define the attributes for each class.
+   3. Define the behaviors for each class.
+   3. Define the relationships between classes.

Let's look at each step more closely.

# 1. Identify the Classes and Objects.

Remember, a class is a package that consists of data and procedures that perform operations on the data. In order to determine the classes that will appear in a program, the programmer should think of the major data elements and decide what procedures or actions are required for each class. For example, consider a restaurant that uses an object-oriented program to enter customer orders. A customer order is a list of menu items with their respective prices. The restaurant uses this list to charge the customer, so a class could be created to model it. Also, the restaurant's menu has several main entrees, appetizers, side dishes, and beverages to choose from. A class could be designed to represent menu items as well.

Classes can be easily designed to model real-world objects, such as customer orders and a restaurant's menu items. Here are some other types of items that may be candidates for classes in a program:

+   • User-interface components, such as windows, menus, and dialog boxes
+   • Input/output devices, such as the keyboard, mouse, display, and printer
+   • Physical objects, such as vehicles, machines, or manufactured products
+   • Recordkeeping items, such as customer histories, and payroll records
+   • A role played by a human (employee, client, teacher, student, and so forth)

# 2. Define Each Class's Attributes.

A class's attributes are the data elements used to describe an object instantiated from the class. They are the values needed for the object to function properly in the program.