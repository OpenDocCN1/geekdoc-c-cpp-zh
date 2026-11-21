To explicitly declare a destructor, you use an identifier that consists of a tilde (~) followed by the class name. You cannot provide any parameters to a destructor; it must have an empty argument list. As a consequence, destructors cannot be overloaded; a class can have one destructor at most. Like a constructor, a destructor has no return type.

Figure 9-39 shows an Employee class that contains only one field (idNumber), a property, a constructor, and a (shaded) destructor. When you execute the Main() method in the DemoEmployeeDestructor class in Figure 9-40, you instantiate two Employee objects, each with its own idNumber value. When the Main() method ends, the two Employee objects go out of scope, and the destructor for each object is called. Figure 9-41 shows the output.

```
```csharp
class Employee
{
    public int idNumber {get; set;}
    public Employee(int empID)
    {
        IdNumber = empID;
        Console.WriteLine("Employee object {0} created", IdNumber);
    }
    ~Employee()
    {
        Console.WriteLine("Employee object {0} destroyed!", IdNumber);
    }
}
```
```

# Figure 9-39 Employee class with destructor

```
```csharp
using System;
public class DemoEmployeeDestructor
{
    public static void Main()
    {
        Employee aWorker = new Employee(101);
        Employee anotherWorker = new Employee(202);
    }
}
```
```

# Figure 9-40 DemoEmployeeDestructor program