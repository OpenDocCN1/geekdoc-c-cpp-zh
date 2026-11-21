# Understanding Class Concepts

+   1. C# classes always contain a Main() method.
+   2. An object is an instantiation of a class.
+   3. The data components of a class often are its instance variables.

The false statement is #1. C# applications always contain a Main() method, but some classes do not if they are not meant to be run as programs.

# Creating a Class from Which Objects Can Be Instantiated

When you create a class, you must assign a name to it and determine what data and methods will be part of the class. For example, suppose you decide to create a class named Employee. One instance variable of Employee might be an employee number, and one necessary method might display a welcome message to new employees. To begin, you create a class header or class definition that starts the class. It contains three parts:

+   1. An optional access modifier
+   2. The keyword class
+   3. Any legal identifier you choose for the name of your class; because each class represents a type of object, class names are usually singular nouns.

You will learn other optional components you can add to a class definition as you continue to study C#.

For example, a header for an Employee class is internal class Employee. The keyword internal is an example of a class access modifier. You can declare a class using any of the modifiers in Table 9-1.

| Class Access Modifier | Description |
| :--- | :--- |
| public | Access to the class is not limited. |
| protected | Access to the class is limited to the class and to any classes derived from the class. |
| internal | Access is limited to the assembly to which the class belongs. |
| private | Access is limited to another class to which the class belongs. In other words, a class can be private if it is contained within another class, and only the containing class should have access to the private class. |

Table 9-1 Class access modifiers