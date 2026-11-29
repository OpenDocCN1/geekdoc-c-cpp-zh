
erry) is used in such cases. A static variable or property represents classwide information—all objects of the class share the same piece of data. The declaration of a static variable or property begins with the keyword static.

Let's motivate static data with an example. Suppose that we have a video game with Martians and other space creatures. Each Martian tends to be brave and willing to attack other space creatures when it's aware that there are at least four other Martians present. If fewer than five Martians are present, each Martian becomes cowardly. Thus each Martian needs to know the martianCount. We could endow class Martian with martianCount as an instance variable (or a property, but we'll use an instance variable for discussion purposes here). If we do this, every Martian will have a separate copy of the instance variable, and every time we create a new Martian, we'll have to update the instance variable martianCount in every Martian. This wastes space on redundant copies, wastes time updating the separate copies and is error prone. Instead, we declare martianCount to be static, making martianCount classwide data. Every Martian can access the martianCount, but only one copy of the static martianCount is maintained. This saves space. We save time by having the Martian constructor increment the static martianCount—there's only one copy, so we do not have to increment separate copies of martianCount for each Martian object.

> **Software Engineering Observation 10.10**
> Use a static variable when all objects of a class must share the same copy of the variable.

## static Variable Scope

The scope of a static variable is the body of its class. A class's public static members can be accessed by qualifying the member name with the class name and the member access (.) operator, as in Math.PI. A class's private static class members can be accessed only through the class's methods and properties. To access a private static member from outside its class, a public static method or property can be provided.

> **Common Programming Error 10.2**
> It's a compilation error to access or invoke a static member by referencing it through an instance of the class, like a non-static member.

> **Software Engineering Observation 10.11**
> static variables, methods and properties exist, and can be used, even if no objects of that class have been instantiated. static members are available as soon as the class is loaded into memory at execution time.

## static Methods and Non-static Class Members

A static method (or property) cannot access non-static class members directly, because a static method (or property) can be called even when no objects of the class exist. For the same reason, this cannot be used in a static method—the this reference always refers to a specific object of the class. When a static method is called, it does not know which object to manipulate and there might not be any objects of its class in memory.

## Class Employee

Our next app contains classes Employee (Fig. 10.10) and EmployeeTest (Fig. 10.11). Class Employee declares private static auto-implemented property Count to maintain a count of the number of Employee objects that have been created. We declare Count's set accessor private, because only class Employee should be able to modify Count's value. Count is a static auto-implemented property, so the compiler creates a corresponding private static variable that Count manages. When you declare a static variable and do not initialize it, the compiler initializes it to the type's default value (in this case, 0).

When Employee objects exist, Count can be used in any method or property of class Employee—this example increments Count in the constructor (line 19). Client code can access the Count with the expression Employee.Count, which evaluates to the number of Employee objects that have been created.

```csharp
// Fig. 10.10: Employee.cs
// static property used to maintain a count of the number of
// Employee objects that have been created.
using System;

public class Employee
{
   public static int Count { get; private set; } // objects in memory

   public string FirstName { get; }
   public string LastName { get; }

   // initialize employee, add 1 to static Count and
   // output string indicating that constructor was called
   public Employee(string firstName, string lastName)
   {
      FirstName = firstName;
      LastName = lastName;
      ++Count; // increment static count of employees
      Console.WriteLine("Employee constructor: " +
         $"{FirstName} {LastName}; Count = {Count}");
   }
}
```

Fig. 10.10 | static property used to maintain a count of the number of Employee objects that have been created.

## Class EmployeeTest

EmployeeTest method Main (Fig. 10.11) instantiates two Employee objects (lines 14–15). When each object's constructor is invoked, lines 17–18 of Fig. 10.10 assign the Employee's first name and last name to properties FirstName and LastName. These two statements do not make copies of the original string arguments.

> **Software Engineering Observation 10.12**
> Actually, string objects in C# are immutable—they cannot be modified after they're created. Therefore, it's safe to have many references to one string. This is not normally the case for objects of most other classes. If string objects are immutable, you might wonder why we're able to use operator + and += to concatenate strings. String-concatenation operations actually result in a new string object containing the concatenated values. The original string objects are not modified.

```csharp
// Fig. 10.11: EmployeeTest.cs
// static member demonstration.
using System;

class EmployeeTest
{
    static void Main()
    {
        // show that Count is 0 before creating Employees
        Console.WriteLine(
            $"Employees before instantiation: {Employee.Count}");

        // create two Employees; Count should become 2
        var e1 = new Employee("Susan", "Baker");
        var e2 = new Employee("Bob", "Blue");

        // show that Count is 2 after creating two Employees
        Console.WriteLine(
            $"\nEmployees after instantiation: {Employee.Count}");

        // get names of Employees
        Console.WriteLine($"\nEmployee 1: {e1.FirstName} {e1.LastName}");
        Console.WriteLine($"Employee 2: {e2.FirstName} {e2.LastName}");

        // in this example, there is only one reference to each Employee,
        // so the following statements cause the CLR to mark each
        // Employee object as being eligible for garbage collection
        e1 = null; // mark object referenced by e1 as no longer needed
        e2 = null; // mark object referenced by e2 as no longer needed
    }
}
```

```
Employees before instantiation: 0
Employee constructor: Susan Baker; Count = 1
Employee constructor: Bob Blue; Count = 2
Employees after instantiation: 2

Employee 1: Susan Baker
Employee 2: Bob Blue
```

Fig. 10.11 | static member demonstration.

Lines 18–19 of Fig. 10.11 display the updated Count. When Main has finished using the two Employee objects, references e1 and e2 are set to null at lines 28–29, so they no longer refer to the objects that were instantiated in lines 14–15. The objects become eligible for destruction because there are no more references to them. After the objects' destructors are called, the objects become eligible for garbage collection. (Note that we did not need to set e1 and e2 to null here as they're local variables—when a local variable of a reference type goes out of scope, the object's reference count is decremented automatically.)

Eventually, the garbage collector might reclaim the memory for these objects (or the operating system will reclaim it when the app terminates). C# does not guarantee when, or even whether, the garbage collector will execute. When the garbage collector does run, it's possible that no objects or only a subset of the eligible objects will be collected.

## 10.10 readonly Instance Variables

The principle of least privilege is fundamental to good software engineering. In the context of an app, the principle states that code should be granted the amount of privilege and access needed to accomplish its designated task, but no more. Let's see how this principle applies to instance variables.

Some instance variables need to be modifiable, and some do not. In Section 8.4, we used keyword const to declare a constant, which must be initialized in its declaration—all objects of the class have the same value for that constant. Suppose, however, we want a constant that can have a different value for each object of a class. For this purpose, C# provides keyword readonly to specify that an instance variable of an object is not modifiable and that any attempt to modify it after the object is constructed is an error. For example,

```csharp
private readonly int Increment;
```

declares readonly instance variable Increment of type int. Like a constant, a readonly variable's identifier uses Pascal Case by convention. Although readonly instance variables can be initialized when they're declared, this isn't required. A readonly variable should be initialized by each of the class's constructors or in the variable's declaration. Each constructor can assign values to a readonly instance variable multiple times—the variable doesn't become unmodifiable until after the constructor completes execution. If a constructor does not initialize the readonly variable, the variable uses the same default value as any other instance variable (0 for numeric simple types, false for bool type and null for reference types)—these values actually are set before a constructor executes and can be overwritten by the called constructor.

> **Software Engineering Observation 10.13**
> Declaring an instance variable as readonly helps enforce the principle of least privilege. If an instance variable should not be modified after the object is constructed, declare it to be readonly to prevent modification.

const members must be assigned values at compile time. Therefore, const members can be initialized only with other constant values, such as integers, string literals, characters and other const members. Constant members with values that cannot be determined at compile time—such as constants that are initialized with the result of a method call—must be declared with keyword readonly, so they can be initialized at execution time. Variables that are readonly can be initialized with more complex expressions, such as an array initializer or a method call that returns a value or a reference to an object.

> **Common Programming Error 10.3**
> Attempting to modify a readonly variable anywhere but in its declaration or the object's constructors is a compilation error.

> **Error-Prevention Tip 10.1**
> Attempts to modify a readonly variable are caught at compilation time rather than causing execution-time errors. It's always preferable to get bugs out at compile time, if possible, rather than allowing them to slip through to execution time (where studies have found that repairing bugs is often much more costly).
