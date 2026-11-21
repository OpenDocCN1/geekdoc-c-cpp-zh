+   >>TWO TRUTHS AND A LIE: OVERLOADING METHODS
+   1. The following methods are overloaded:
+   public static void Method(int a)
+   public static void Method(double d)
+   2. The following methods are overloaded:
+   public static void Method(int a)
+   public static void Method(int a, int b)
+   3. The following methods are overloaded:
+   public static void Method(int a)
+   public static void Method(int a, int b, int c)
+   The false answer is 2. Overloaded methods must have the same name, but a different parameter list.

# AVOIDING AMBIGUOUS METHODS

When you overload a method, you run the risk of creating ambiguous methods—a situation in which the compiler cannot determine which method to use. Every time you call a method, the compiler decides whether a suitable method exists; if so, the method executes, and if not, you receive an error message.

For example, suppose you write two versions of a simple method, as in the program in Figure 6-34. The class contains two versions of a method named SimpleMethod()—one that takes a double and int, and one that takes an int and a double.

```
using System;
public class AmbiguousMethods
{
    public static void Main()
    {
        int iNum = 20;
        double dNum = 4.5;
        SimpleMethod(iNum, dNum); // calls first version
        SimpleMethod(dNum, iNum); // calls second version
        SimpleMethod(iNum, iNum); // error! Call is ambiguous.
    }
    public static void SimpleMethod(int i, double d)
    {
        Console.WriteLine("Method receives int and double");
    }
    public static void SimpleMethod(double d, int i)
    {
        Console.WriteLine("Method receives double and int");
    }
}
```

Figure 6-34 Program containing ambiguous method call