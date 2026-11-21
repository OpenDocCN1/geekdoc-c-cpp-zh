You will learn about deriving classes in the chapter to Inheritance.

An assembly is a group of code modules compiled together to create an executable program. The .exe files you create after compiling a C# program are assemblies.

For now, you will use either the public or internal modifier with your classes. If you do not explicitly include an access specifier, class access is internal by default. Because most classes you create will have internal access, typing an access specifier is often unnecessary.

When you declare a class using a namespace, you only can declare it to be public or internal.

By convention, this book will declare application program classes that test or demonstrate other class instantiations to be public so they can be accessed from other assemblies, but this book will declare classes used to instantiate objects to be internal.

In addition to the class header, classes you create must have a class body enclosed between curly braces. Figure 9-1 shows a shell for an Employee class.

```
class Employee
{
 // Instance variables and methods go here
}
```

Figure 9-1 Employee class shell

# Creating Instance Variables and Methods

When you create a class, you define both its attributes and its methods. You declare the class's instance variables within the curly braces using the same syntax you use to declare other variables—you provide a type and an identifier. For example, within the Employee class, you can declare an integer ID number, and when you create Employee objects, each will have its own idNumber. You can define the ID number simply as int idNumber;. However, programmers frequently include an access modifier for each of the class fields and declare the idNumber as private int idNumber;. Figure 9-2 shows an Employee class that contains the private idNumber field.

```
class Employee
{
 private int idNumber;
}
```

Figure 9-2 Employee class containing idNumber field