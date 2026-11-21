Some built-in C# classes contain useful named constants, such as Math.PI, which contains the value of pi. You do not create a Math object to use PI; therefore, you know it is static.

from the class in Figure 9-13, each Carpet will have its own length, width, and area, but all Carpet objects will have the same MOTTO. The field MOTTO is preceded by the keyword const, meaning MOTTO is constant. That is, no program can change its value. Making a constant public does not violate information hiding in the way that making an object's data fields public would, because programs that use this class cannot change the constant's value.

When you define a named constant within a class, it is always static, even though you cannot use the keyword static as a modifier. In other words, the field belongs to the entire class, not to any particular instance of the class. When you create a static field, only one copy is stored for the entire class, no matter how many objects you instantiate. When you use a constant field in a client class, you use the class name and a dot rather than an object name, as in Carpet.MOTTO.

Throughout this book, you have been using static to describe the Main() method of a class. You do not need to create an object of any class that contains a Main() method to be able to use Main().

Figure 9-14 shows a program that instantiates and uses a Carpet object, and Figure 9-15 shows the results when the program executes. Notice that, although the output statements require an object to use the Width, Length, and Area properties, MOTTO is referenced using the class name only.

```
using System;
public class TestCarpet
{
   public static void Main()
   {
      Carpet aRug = new Carpet();
      aRug.Width = 12;
      aRug.Length = 14;
      Console.WriteLine("The {0} X {1} carpet ", aRug.Width, aRug.Length);
      Console.WriteLine("has an area of {0}", aRug.Area);
      Console.WriteLine("Our motto is: {0}", Carpet.MOTTO);
   }
}
```

# Figure 9-14 The TestCarpet class

![](bbox=[0.14, 0.83, 0.58, 0.95])

# Figure 9-15 Output of the TestCarpet program