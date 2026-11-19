```
public void GetPoint(out int x) {
    x = this.x;
}
int x;
class Test {
    public static void Main() {
        Point myPoint = new Point(10);
        int x;
        myPoint.GetPoint(out x);    //x = 10
    }
}
```

# 6.1.7 Base classes and constructors

C# takes after the C++ model for defining a parent class in the class header. Classes may inherit from one base class at most. The C# syntax for defining a base class and for calling the base class constructor might look like this:

```
class CalculatorStack: stack {
    public CalculatorStack(int n) :stack(n) {
        ...
    }
}
```

# 6.1.8 Constructor, destructor, and garbage collection

Like C++, if the programmer does not define a constructor, C# creates a default constructor for each class. This ensures that the member variables of the class are set to appropriate values, rather than pointing to random garbage. Multiple constructors can be overloaded for a class. Constructor header syntax includes the public modifier and the class name with zero or more parameters. Constructors are called automatically when the class object is instantiated and do not return a value.

In general, destructors release a reference, an object holds to other objects. In C++, the programmer is responsible for implementing a class destructor to deallocate heap memory after the object is no longer referenced. Without manual clean up, memory leaks may ultimately crash the system. C# avoids this potential problem with automatic object clean up and tracking of all memory allocation by the .Net Garbage Collector (GC). The GC is nondeterministic. It does not take up processor time by running constantly, and it only runs when heap memory is low. There are some cases when the C# programmer wants to release resources manually; for example, when working with nonobject resources like a database connection or window handle. To ensure deterministic finalization, the Object.Finalize method can be overridden. C# does not have a delete function. Other than that small difference, overriding Object.Finalize method has the same syntax and effect as using a C++ destructor, as shown in the code below:

```
public class DestructorExample{
    public DestructorExample() {
        Console.WriteLine("Whooo, object instantiated!");
    }
    ~DestructorExample() {
        Console.WriteLine("Yay, destructor called!");
    }
}
```