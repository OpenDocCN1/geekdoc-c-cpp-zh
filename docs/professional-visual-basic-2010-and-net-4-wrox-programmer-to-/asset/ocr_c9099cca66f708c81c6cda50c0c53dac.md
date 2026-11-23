# Creating a Subclass

To implement inheritance, you need to add a new class to your project. Use the Project  Add Class menu option and add a new class named Employee.vb. Begin with the following code:

```
Public Class Employee
Public Property HireDate() As Date
Public Property Salary() As Double
End Class
```

This is a regular standalone class with no explicit inheritance. It can be represented by the class diagram shown in Figure 3-3.

Again, you can see the class name, its list of instance variables, and the properties it includes as part of its interface. It turns out that, behind the scenes, this class inherits some capabilities from System.Object. In fact, every class in the entire .NET platform ultimately inherits from System.Object either implicitly or explicitly. This is why all .NET objects have a basic set of common functionality, including, most notably, the GetType method, which is discussed in detail later in the chapter.

While having an Employee object with a hire date and salary is useful, it should also have Name and BirthDate properties, just as you implemented in the Person class. Without inheritance, you would probably just copy and paste the code from Person directly into the new Employee class, but with inheritance, you can directly reuse the code from the Person class. Let’s make the new class inherit from Person.

![](bbox=[0.66, 0.27, 0.93, 0.49])

# The Inherits Keyword

To make Employee a subclass of Person, add a single line of code:

```
Public Class Employee
Inherits Person
```

The Inherits keyword indicates that a class should derive from an existing class, inheriting the interface and behavior from that class. You can inherit from almost any class in your project, from the .NET system class library, or from other assemblies. It is also possible to prevent inheritance, which is covered later in the chapter. When using the Inherits keyword to inherit from classes outside the current project, you need to either specify the namespace that contains that class or place an Imports statement at the top of the class to import that namespace for your use.

The diagram in Figure 3-4 illustrates the fact that the Employee class is now a subclass of Person.

The line running from Employee back up to Person ends in an open triangle, which is the symbol for inheritance when using the Class Designer in Visual Studio. It is this line that indicates that the Employee class includes all the functionality, as well as the interface, of Person.

This means that an object created based on the Employee class has not only the methods HireDate and Salary, but also Name and BirthDate. To test this, bring up the designer for Form1

![](bbox=[0.66, 0.73, 0.93, 0.91])