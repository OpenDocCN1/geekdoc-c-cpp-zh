+   1. -∞ + ∞
+   2. ∞ / ∞
+   3. -∞ / -∞
+   4. ∞ / 0
+   5. -∞ / 0

Hint: The constants float.PositiveInfinity, float.NegativeInfinity

```
class Program
{
    static void Main(string[] args)
    {
        float a = float.PositiveInfinity;
        float b = float.NegativeInfinity;
        Console.WriteLine("({0}+{1})={2}", b, a, b + a);
        Console.WriteLine("({0}/({1})={2}", b, a, b / a);
        Console.WriteLine("({0}/({1})={2}", a, b, a / b);
        Console.WriteLine("({0})/({1})={2}", a, 0, a / 0);
        Console.WriteLine("({0})/({1})={2}", b, 0, b / 0);
        Console.ReadKey();
    }
}
```

+   Results
+   1. -Infinity + Infinity = NaN
+   2. -Infinity / Infinity = NaN
+   3. Infinity / -Infinity = NaN
+   4. Infinity / 0 = Infinity
+   5. -Infinity / 0 = -Infinity

# Complex Numbers

120. I have the following complex numbers:
a = 10 + 5i
b = 24 + 8i
Write a program which does the following:
1. Assigns the complex numbers indicated above to the variables a & b respectively.
2. Prints a and b out individually.
3. Prints the phase and magnitude of a.
4. Prints out the sum of a and b.
5. Prints out the result of a/b.
Hint: class Complex

Note: you might have to ensure that the assembly reference System.Numerics is included in your project assembly references list in order to do this exercise. This is achieved in both Microsoft Visual Studio 2015 and 2013 through the menu option: PROJECT -> Add Reference

```
using System;
using System.Numerics; //class Complex is in here
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Complex a, b, c, d;
            a = new Complex(10, 5);
            b = new Complex(24, 8);
            Console.WriteLine("a={0}", a);
            Console.WriteLine("b={0}", b);
            Console.WriteLine("The phase of a={0} radians", a.Phase);
            Console.WriteLine("The magnitude of a={0}", a.Magnitude);
            c = new Complex();
            // Now add them as per the question
            c = a + b; // Overloaded operator + (we discuss operator overloading in a later chapter)
            d = a / b;
            Console.WriteLine("a + b = {0}", c);
            Console.WriteLine("a / b = {0}", d);
            Console.ReadKey();
        }
    }
}
```

# Increment, decrement and shorthand operators

+   121. Given the following initialized variable: 3
+   int i=2;
+   State what its value is after the statement: i++;
+   The increment operator(++) simply means that the value of the variable in question should be incremented by 1.
+   
+   122. Given the following variable: 9.46
+   double i=8.46;
+   State what its value is after the statement: i++;
+   The increment operator also works on floating point numbers, incrementing the value of the variable in question by 1.