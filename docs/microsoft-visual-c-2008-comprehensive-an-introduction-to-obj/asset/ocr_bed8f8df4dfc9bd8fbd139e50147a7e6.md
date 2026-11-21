# TWO TRUTHS AND A LIE: DECLARING AN ARRAY OF OBJECTS

Assume a working program contains the following declaration: BankAccount[] acctArray = new BankAccount[500];

+   1. This statement reserves enough computer memory for 500 BankAccount objects.
+   2. This statement constructs 500 BankAccount objects.
+   3. The valid subscripts for acctArray are 0 through 499.

# UNDERSTANDING DESTRUCTORS

NOTE You learned about an object's scope in Chapter 6.

A destructor contains the actions you require when an instance of a class is destroyed. Most often, an instance of a class is destroyed when it goes out of scope. As with constructors, if you do not explicitly create a destructor for a class, C# automatically provides one.

To explicitly declare a destructor, you use an identifier that consists of a tilde (~) followed by the class name. You cannot provide any parameters to a destructor; it must have an empty argument list. As a consequence, destructors cannot be overloaded; a class can have at most one destructor. Like a constructor, a destructor has no return type.

Figure 7-42 shows an Employee class that contains only one property (IdNumber), a constructor, and a (shaded) destructor. When you execute the Main() method in the DemoEmployeeDestructor class in Figure 7-43, you instantiate two Employee objects, each with its own IdNumber value. When the Main() method ends, the two Employee objects go out of scope, and the destructor for each object is called. Figure 7-44 shows the output.

```
class Employee
{
   public int IdNumber {get; set;}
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

Figure 7-42 Employee class with destructor