
Using this implementation, when you create a CommissionEmployee object and set its CommissionRate, 0 is sent to the set accessor for the Employee class EmpSal property. Because the value of the salary is less than 15,000, the salary is forced to 15,000 in the Employee class set accessor, even though you want it to be 0.

A possible alternative would be to rewrite the set accessor for the CommissionRate property in the CommissionEmployee class using the field empSal instead of the property EmpSal, as follows:

```
set
{
    commissionRate = value;
    empSal = 0;
}
```

In this set accessor, you bypass the parent class's EmpSal set accessor and directly use the empSal field. However, when you include this accessor in a program and compile it, you receive an error message: "Employee.empSal is inaccessible due to its protection level." In other words, Employee.empSal is private, and no other class can access it, even a child class of Employee. So, in summary:

- Using the public set accessor in the parent class does not work because of the minimum salary requirement.
- Using the private field in the parent class does not work because it is inaccessible.
- Making the parent class field public would work, but doing so would violate the principle of information hiding.

Fortunately, there is a fourth option. The solution is to create the empSal field using the specifier protected, which provides you with an intermediate level of security between public and private access. A protected data field or method can be used within its own class or in any classes extended from that class, but it cannot be used by "outside" classes. In other words, protected members can be used "within the family"—by a class and its descendents.

Figure 10-6 shows how you can declare empSal as protected within the Employee class so that it becomes legal to access it directly within the CommissionRate set accessor of the CommissionEmployee derived class. Figure 10-7 shows a program that instantiates a CommissionEmployee object, and Figure 10-8 shows the output. Notice that the CommissionEmployee's salary initially is set to 20,000 in the program, but the salary becomes 0 when the CommissionRate is set later.

Some sources say that private, public, and protected are access specifiers, while other class designations, such as static, are access modifiers. However, Microsoft developers, who created C#, use the terms interchangeably in their documentation.

```
class Employee
{
    private int empNum;
    protected double empSal;
    public int EmpNum
    {
        get
        {
            return empNum;
        }
        set
        {
            empNum = value;
        }
    }
    public double EmpSal
    {
        get
        {
            return empSal;
        }
        set
        {
            double MINIMUM = 15000;
            if(value < MINIMUM)
                empSal = MINIMUM;
            else
                empSal = value;
        }
    }
    public string GetGreeting()
    {
        string greeting = "Hello. I am employee #" + EmpNum;
        return greeting;
    }
}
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
}
```

The protected empSal field is accessible in the child class.

```
using System;
public class DemoSalesperson
{
    public static void Main()
    {
        CommissionEmployee salesperson = new CommissionEmployee();
        salesperson.EmpNum = 345;
        salesperson.EmpSal = 20000;
        salesperson.CommissionRate = 0.07;
        Console.WriteLine("Salesperson #{0} makes {1} per year",
            salesperson.EmpNum,
            salesperson.EmpSal.ToString("C"));
        Console.WriteLine("...plus {0} commission on all sales",
            salesperson.CommissionRate.ToString("P"));
    }
}
```

Figure 10-7 The DemoSalesperson program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_462_0.png)

Figure 10-8 Output of the DemoSalesperson program

> If you set the salesperson's CommissionRate first in the DemoSalesperson program, then set EmpSal to a nonzero value, empSal will not be reduced to 0. If your intention is to always create Commission Employees with salaries of 0, then the EmpSal property should also be overridden in the derived class.

Using the protected access specifier for a field can be convenient, and it also slightly improves program performance by using a field directly instead of “going through” property accessors. Also, using the protected access specifier is occasionally necessary. However, protected data members should be used sparingly. Whenever possible, the principle of information hiding should be observed, and even child classes should have to go through accessors to “get to” their parent’s private data. When child classes are allowed direct access to a parent’s fields, the likelihood of future errors increases.

> Classes that depend on field names from parent classes are said to be fragile because they are prone to errors—that is, they are easy to “break.”

## Using the protected Access Specifier

- A child class does not possess the private members of its parent.
- A child class cannot use the private members of its parent.
- A child class can use the protected members of its parent, but outside classes cannot.

The false statement is #1. A child class possesses the private members of its parent, but cannot use them directly.

## Overriding Base Class Methods

> You first learned the term polymorphism in Chapter 1.

When you create a derived class by extending an existing class, the new derived class contains data and methods that were defined in the original base class. Sometimes, the superclass fields, properties, and methods are not entirely appropriate for the subclass objects. Using the same method or property name to indicate different implementations is called polymorphism. The word polymorphism means “many forms”—it means that many forms of action take place, even though you use the same method name. The specific method executed depends on the object.

Everyday cases provide many examples of polymorphism:

- Although both are musical instruments and have a Play() method, a guitar is played differently than a drum.
- Although both are vehicles and have an Operate() method, a bicycle is operated differently than a truck.
- Although both are schools and have a SatisfyGraduationRequirements() method, a preschool's requirements are different from those of a college.

You understand each of these methods based on the context in which it is used. In a similar way, C# understands your use of the same method name based on the type of object associated with it.

For example, suppose you have created a Student class as shown in Figure 10-9. Students have names, credits for which they are enrolled, and tuition amounts. You can set a Student’s name and credits by using the set accessors in the Name and Credits properties, but you cannot set a Student’s tuition directly because there is no set accessor for the Tuition property. Instead, tuition is calculated based on a standard RATE (of $55.75) for each credit that the Student takes.

```
class Student
{
    private const double RATE = 55.75;
    private string name;
    protected int credits;
    protected double tuition;
    public string Name
    {
        get
        {
            return name;
        }
        set
        {
            name = value;
        }
    }
    public virtual int Credits
    {
        get
        {
            return credits;
        }
        set
        {
            credits = value;
            tuition = credits * RATE;
        }
    }
    public double Tuition
    {
        get
        {
            return tuition;
        }
    }
}
```

> In Figure 10-9, the Student fields that hold credits and tuition are declared as protected because a child class will use them.

Figure 10-9 The Student class

In Figure 10-9, Credits is declared to be virtual (see shading). A virtual method (or property) is one that can be overridden by a method with the same signature in a child class. Suppose you derive a subclass from Student called ScholarshipStudent, as shown in Figure 10-10. A ScholarshipStudent has a name, credits, and tuition, but the tuition is not calculated in the same way as it is for a Student; instead, tuition for a ScholarshipStudent should be set to 0. You want to use the Credits property to set a ScholarshipStudent's credits, but you want the property to behave differently than the parent class Student's Credits property. As a child of Student, a ScholarshipStudent
