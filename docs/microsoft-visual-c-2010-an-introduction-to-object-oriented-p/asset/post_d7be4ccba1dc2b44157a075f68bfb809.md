
possesses all the attributes, properties, and methods of a Student, but its Credits property behaves differently.

```
class ScholarshipStudent : Student
{
    override public int Credits
    {
        set
        {
            credits = value;
            tuition = 0;
        }
    }
}
```

### Figure 10-10 The ScholarshipStudent class

In C#, you can use either new or override when defining a derived class member that has the same name as a base class member. When you write a statement such as ScholarshipStudent s1 = new ScholarshipStudent();, you will not notice the difference. However, if you use new when defining the derived class Credits property and write a statement such as Student s2 = new ScholarshipStudent(); (using Student as the type), then s2.Credits accesses the base class property. On the other hand, if you use override when defining Credits in the derived class, then s2.Credits uses the derived class property.

> If credits and tuition had been declared as private within the Student class, then ScholarshipStudent would not be able to use them.

In the child ScholarshipStudent class in Figure 10-10, the Credits property is declared with the override modifier (see shading) because it has the same header (that is, the same signature—the same name and parameter list) as a property in its parent class. The Credits property overrides and hides its counterpart in the parent class. (You could do the same thing with methods.) If you omit override, the program will still operate correctly, but you will receive a warning that you are hiding an inherited member with the same name in the base class. Using the keyword override eliminates the warning and makes your intentions clear. When you use the Name property with a ScholarshipStudent object, a program uses the parent class property Name; it is not hidden. However, when you use Credits to set a value for a ScholarshipStudent object, the program uses the new, overriding property from its own class.

> You are not required to override a virtual method in a derived class; a derived class can simply use the base class version. A base class member that is not hidden by the derived class is visible in the derived class.

Figure 10-11 shows a program that uses Student and ScholarshipStudent objects. Even though each object assigns the Credits property with the same number of credit hours (in the two shaded statements), the calculated tuition values are different because each object uses a different version of the Credits property. Figure 10-12 shows the execution of the program.

```
using System;
class DemoStudents
{
    public static void Main()
    {
        Student payingStudent = new Student();
        ScholarshipStudent freeStudent = new ScholarshipStudent();
        payingStudent.Name = "Megan";
        payingStudent.Credits = 15;
        freeStudent.Name = "Luke";
        freeStudent.Credits = 15;
        Console.WriteLine("{0}'s tuition is {1}",
            payingStudent.Name,
            payingStudent.Tuition.ToString("C"));
        Console.WriteLine("{0}'s tuition is {1}",
            freeStudent.Name,
            freeStudent.Tuition.ToString("C"));
    }
}
```

### Figure 10-11 The DemoStudents program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_466_0.png)

### Figure 10-12 Output of the DemoStudents program

If a base class and a derived class have methods with the same names but different parameter lists, then the derived class method does not override the base class method; instead, it overloads the base class method. For example, if a base class contains a method with the header public void Display(), and its child contains a method with the header public void Display(string s), then the child class would have access to both methods.

You learned about overloading methods in the chapter Advanced Method Concepts.

## Accessing Base Class Methods from a Derived Class

When a derived class contains a method that overrides a parent class method, you might have occasion to use the parent class version of the method within the subclass. If so, you can use the keyword base to access the parent class method.

For example, recall the `GetGreeting()` method that appears in the `Employee` class in Figure 10-6. If its child, `CommissionEmployee`, also contains a `GetGreeting()` method, as shown in Figure 10-13, then within the `CommissionEmployee` class you can call `base.GetGreeting()` to access the base class version of the method. Figure 10-14 shows an application that uses the method with a `CommissionEmployee` object. Figure 10-15 shows the output.

```
class CommissionEmployee : Employee
{
   private double commissionRate;
   public double CommissionRate
   {
      get
      {
         return commissionRate;
      }
      set
      {
         commissionRate = value;
         empSal = 0;
      }
   }

   new public string GetGreeting()
   {
      string greeting = base.GetGreeting();
      greeting += "\nI work on commission.";
      return greeting;
   }
}
```

### Figure 10-13 The CommissionEmployee class with a GetGreeting() method

```
using System;
public class DemoSalesperson2
{
   public static void Main()
   {
      CommissionEmployee salesperson = new CommissionEmployee();
      salesperson.EmpNum = 345;
      Console.WriteLine(salesperson.GetGreeting());
   }
}
```

### Figure 10-14 The DemoSalesperson2 program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_468_0.png)

### Figure 10-15 Output of the DemoSalesperson2 program

In Figure 10-13, the child class method uses the keyword new to eliminate a compiler warning. Then, within the GetGreeting() method, the parent's version is called. The returned string is stored in the greeting variable, and then an “I work on commission.” statement is added to it before the complete message is returned to the calling program. By overriding the base class method in the child class, the duplicate typing to create the first part of the message was eliminated. Additionally, if the first part of the message is altered in the future, it will be altered in only one place—in the base class.

Watch the video Handling Methods and Inheritance.

## TWO TRUTHS & A LIE

### Overriding Base Class Methods

- 1. When you override a parent class method in a child class, the methods have the same name.
- 2. When you override a parent class method in a child class, the methods have the same parameter list.
- 3. When you override a parent class method in a child class and then use the child class method, the parent class method executes first, followed by the child class method.

> The false statement is #3. When you override a parent class method in a child class and then use the child class method, the child class method executes instead of the parent class version.

## Understanding How a Derived Class Object “is an” Instance of the Base Class

C# also makes implicit conversions when casting one data type to another. For example, in the statement double money = 10; the value 10 is implicitly converted (or cast) to a double.

Every derived class object “is a” specific instance of both the derived class and the base class. In other words, myCar “is a” Car as well as a Vehicle, and myDog “is a” Dog as well as a Mammal. You can assign a derived class object to an object of any of its superclass types. When you do, C# makes an implicit conversion from derived class to base class.

When a derived class object is assigned to its ancestor's data type, the conversion can more specifically be called an implicit reference conversion. This term is more accurate because it emphasizes the difference between numerical conversions and reference objects. When you assign a derived class object to a base class type, the object is treated as though it had only the characteristics defined in the base class.

For example, when a CommissionEmployee class inherits from Employee, an object of either type can be passed to a method that accepts an Employee parameter. In Figure 10-16, an Employee is passed to DisplayGreeting() in the first shaded statement, and a CommissionEmployee is passed in the second shaded statement. Each is referred to as emp within the method, and each is used correctly, as shown in Figure 10-17.

```
using System;
public class DemoSalesperson3
{
    public static void Main()
    {
        Employee clerk = new Employee();
        CommissionEmployee salesperson = new CommissionEmployee();
        clerk.EmpNum = 234;
        salesperson.EmpNum = 345;
        DisplayGreeting(clerk);
        DisplayGreeting(salesperson);
    }
    internal static void DisplayGreeting(Employee emp)
    {
        Console.WriteLine("Hi there from #" + emp.EmpNum);
        Console.WriteLine(emp.GetGreeting());
    }
}
```

### Figure 10-16 The DemoSalesperson3 program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_469_0.png)

### Figure 10-17 Output of the DemoSalesperson3 program
