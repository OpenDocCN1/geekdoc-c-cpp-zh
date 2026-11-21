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

# Figure 10-22 TestHashCode program

Although you can write an Equals() method for a class without overriding GetHashCode(), you receive a warning message. Additionally, if you overload == or != for a class, you will receive warning messages if you do not also override both the Equals() and GetHashCode() methods.

![](bbox=[0.313, 0.353, 0.663, 0.493])

# Figure 10-23 Output of the TestHashCode program

# Using the Object Class

+   1. The Object class contains a method named GetType() that returns an object's type, or class.
+   2. If you do not override the ToString() method for a class, it returns the value of all the strings within the class.
+   3. The Object class's Equals() method returns true if two objects have the same memory address—that is, if one object is a reference to the other and both are literally the same object.