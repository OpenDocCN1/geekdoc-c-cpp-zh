When you create a program that instantiates an Employee, a Dog, or a Cat, as in the DemoWorking program in Figure 8-33, each object type knows how to “Work()” appropriately. Figure 8-34 shows the output.

```
using System;
class DemoWorking
{
    public static void Main()
    {
        Employee bob = new Employee("Bob"); .
        Dog spot = new Dog("Spot");
        Cat puff = new Cat("Puff");
        Console.WriteLine(bob.Name + " says " + bob.Work());
        Console.WriteLine(spot.Name + " says " + spot.Work());
        Console.WriteLine(puff.Name + " says " + puff.Work());
    }
}
```

Figure 8-33 DemoWorking program

![](bbox=[0.195, 0.46, 0.515, 0.6])

Figure 8-34 Output of the DemoWorking program

Abstract classes and interfaces are similar in that you cannot instantiate concrete objects from either one. Abstract classes differ from interfaces in that abstract classes can contain nonabstract methods, but all methods within an interface must be abstract. A class can inherit from only one base class (whether abstract or not), but it can implement any number of interfaces. For example, if you want to create a Child that inherits from a Parent class and implements two interfaces, IWork and IPlay, you would define the class name and list the base class and interfaces separated by commas:

```
class Child : Parent, IWork, IPlay
```

You implement an existing interface because you want a class to be able to use a method that already exists in other applications. For example, suppose you have created a Payroll application that uses the Work() method in the interface class. Also suppose you create a new class named BusDriver. If BusDriver implements the IWork interface, then BusDriver objects can be used by the existing Payroll program. As another example, suppose you have written a game program that uses an IAttack interface with methods that determine how

NOTE You can think of an interface as a contract. A class that implements an interface must abide by the rules of the contract.