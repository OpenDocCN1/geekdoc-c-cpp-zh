```
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary had a little lamb");
            char[] c1 = new char[4];
            sb01.CopyTo(0, c1, 0, 4);
            Console.WriteLine(c1);
            Console.ReadKey();
        }
    }
}
```

# 11. String vs StringBuilder performance

We want to assess the performance of String vs StringBuilder.
To this end, write a program which does the following:

+   1. Creates an object sbTest of class StringBuilder. Using a for loop, the program appends the string "A" to it 25,000 times.
+   2. Using DateTime objects, measure how long it takes for the code to run and prints this time out to the console.
+   3. Creates a string sTest and appends the string "A" to it 25,000 times using a for loop.
+   4. Measures the running time as with the StringBuilder code and prints out the time out to the console.

Note the difference in times.
Next: increase the loop counter to 100,000 and note the difference in time again.

```
using System;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            // Testing StringBuilder concatenation time
            Console.WriteLine("\nStart: Testing StringBuilder concatenation time");
            StringBuilder sbTest = new StringBuilder("A");
            DateTime dt01 = DateTime.Now;

            for (int i = 0; i < 50000; i++)
                sbTest.Append("A");

            DateTime dt02 = DateTime.Now;
            Console.WriteLine("End : Testing StringBuilder concatenation time");
            Console.WriteLine("Time taken = {0}", (dt02 - dt01));
            Console.WriteLine("Stringbuilder length = {0}", sbTest.Length);

            // to check what was done.
            Console.WriteLine("Press any key to test string concatenation time");
            Console.ReadKey();

            // Testing string concatenation time
            Console.WriteLine("\nStart: Testing string concatenation time");
            string sTest = "A";
            DateTime dt03 = DateTime.Now;
            for (int i = 0; i < 50000; i++)
                sTest += "A";

            DateTime dt04 = DateTime.Now;
            Console.WriteLine("End : Testing string concatenation time");
            Console.WriteLine("Time taken = {0}", (dt04 - dt03));
        }
    }
}
```