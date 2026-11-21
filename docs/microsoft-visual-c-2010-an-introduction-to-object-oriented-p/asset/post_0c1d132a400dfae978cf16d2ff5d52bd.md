
In the shaded statement in the method, the Object parameter is cast to an Employee so the Employee's EmpNum can be compared. If you did not perform the cast and tried to make the comparison with o.EmpNum, the method would not compile because an Object does not have an EmpNum.

An even better alternative is to ensure that compared objects are the same type before making any other decisions. For example, the Equals() method in Figure 10-21 uses the GetType() method with both the this object and the parameter before proceeding. If compared objects are not the same type, then the Equals() method should return false.

```
public override bool Equals(Object e)
{
    bool equal;
    if(this.GetType() != e.GetType())
        equal = false;
    else
    {
        Employee temp = (Employee)e;
        if(EmpNum == temp.EmpNum)
            equal = true;
        else
            equal = false;
    }
    return equal;
}
```

### Figure 10-21 An Equals() method for the Employee class

## Using the Object Class's GetHashCode() Method

When you override the Equals() method, you should also override the GetHashCode() method, because Equals() uses GetHashCode() and two objects considered equal should have the same hash code. A hash code is a number that should uniquely identify an object; you might use hash codes in some advanced C# applications. For example, Figure 10-22 shows an application that declares two Employees from a class in which the GetHashCode() method has not been overridden. The output in Figure 10-23 shows a unique number for each object. (The number, however, is meaningless to you.) If you choose to override the GetHashCode() method, you should write this method so it returns a unique integer for every object—an Employee number, for example.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_474_0.png)

A hash code is sometimes called a “fingerprint” for an object because it uniquely identifies the object. In C#, the default implementation of the GetHashCode() method does not guarantee unique return values for different objects. However, if GetHashCode() is explicitly implemented in a derived class, it must return a unique hash code.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_474_1.png)

In cooking, hash is a dish that is created by combining ingredients. The term hash code derives from the fact that the code is sometimes created by mixing some of an object's data.

```
using System;
public class TestHashCode
{
   public static void Main()
   {
      Employee first = new Employee();
      Employee second = new Employee();
      Console.WriteLine(first.GetHashCode());
      Console.WriteLine(second.GetHashCode());
   }
}
```

### Figure 10-22 TestHashCode program

Although you can write an Equals() method for a class without overriding GetHashCode(), you receive a warning message. Additionally, if you overload == or != for a class, you will receive warning messages if you do not also override both the Equals() and GetHashCode() methods.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_475_0.png)

### Figure 10-23 Output of the TestHashCode program

## Using the Object Class

- 1. The Object class contains a method named GetType() that returns an object's type, or class.
- 2. If you do not override the ToString() method for a class, it returns the value of all the strings within the class.
- 3. The Object class's Equals() method returns true if two objects have the same memory address—that is, if one object is a reference to the other and both are literally the same object.

## Working with Base Class Constructors

When you create any object, you are calling a constructor that has the same name as the class itself. Consider the following example:
SomeClass anObject = new SomeClass();

When you instantiate an object that is a member of a derived class, you call both the constructor for the base class and the constructor for the extended, derived class. When you create any derived class object, the base class constructor must execute first; only then does the derived class constructor execute.

In the examples of inheritance you have seen so far in this chapter, each class contained default constructors, so their execution was transparent. However, you should realize that when you create a subclass instance, both the base and derived constructors execute. For example, consider the abbreviated Employee and CommissionEmployee classes in Figure 10-24. Employee contains just two fields and a constructor; CommissionEmployee descends from Employee and contains a constructor as well. The DemoSalesperson4 program in Figure 10-25 contains just one statement; it instantiates a CommissionEmployee. The output in Figure 10-26 shows that this one statement causes both constructors to execute.

> When you create any object, you call its constructor and the Object constructor because all classes are derived from Object. So, when you create a base class and a derived class, and instantiate a derived class object, you call three constructors: one from the Object class, one from the base class, and one from the derived class.

```
class Employee
{
   private int empNum;
   protected double empSal;
   public Employee()
   {
      Console.WriteLine("Employee constructed");
   }
}
class CommissionEmployee : Employee
{
   private double commissionRate;
   public CommissionEmployee()
   {
      Console.WriteLine("CommissionEmployee constructed");
   }
}
```

### Figure 10-24 Employee and CommissionEmployee classes with parameterless constructors

```
using System;
public class DemoSalesperson4
{
    public static void Main()
    {
        CommissionEmployee salesperson = new CommissionEmployee();
    }
}
```

### Figure 10-25 The DemoSalesperson4 program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_477_0.png)

### Figure 10-26 Output of the DemoSalesperson4 program

Of course, most constructors perform many more tasks than displaying a message to inform you that they exist. When constructors initialize variables, you usually want the base class constructor to initialize the data fields that originate in the base class. The derived class constructor needs to initialize only the data fields that are specific to the derived class.

## Using Base Class Constructors That Require Arguments

> Do not forget that a class can have many overloaded constructors. As soon as you create at least one constructor for a class, you can no longer use the automatic version.

When you create a class and do not provide a constructor, C# automatically supplies one that never requires arguments. When you write your own constructor for a class, you replace the automatically supplied version. Depending on your needs, the constructor you create for a class might require arguments. When you use a class as a base class and the class has a constructor that requires arguments, you must make sure that any derived classes provide the base class constructor with what it needs.

When a base class constructor requires arguments, you must include a constructor for each derived class you create. Your derived class constructor can contain any number of statements; however, within the header of the constructor, you must provide values for any arguments required by the base class constructor. Even if you have no other reason for creating a derived class constructor, you must write the derived class constructor so it can call its parent’s constructor.

The format of the portion of the constructor header that calls a base class constructor is base(list of arguments). The keyword base always refers to the superclass of the class in which you use it. For example, if you create an Employee class with a constructor that requires two arguments—an integer and a string—and you create a CommissionEmployee class that is a subclass of Employee, then the following code shows a valid constructor for CommissionEmployee:

```
public CommissionEmployee() : base(1234, "XXXX")
{
    // Other statements can go here
}
```

In this example, the CommissionEmployee constructor requires no arguments, but it passes two arguments to its base class constructor. Every CommissionEmployee instantiation passes 1234 and "XXXX" to the Employee constructor. A different CommissionEmployee constructor might require arguments; then it could pass the appropriate arguments on to the base class constructor, as in the following example:

```
public CommissionEmployee(int id, string name) : base(id, name)
{
    // Other statements can go here
}
```

Yet another CommissionEmployee constructor might require that some arguments be passed to the base class constructor, and that some be used within CommissionEmployee. Consider the following example:

```
public CommissionEmployee(int id, string name, double rate) :
    base(id, name) // two parameters passed to base constructor
{
    CommissionRate = rate;
    // rate is used within child constructor
    // Other statements can go here
}
```

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_478_0.png)

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_478_1.png)
