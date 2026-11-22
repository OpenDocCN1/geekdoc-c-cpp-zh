```
{
    Console.WriteLine("what you entered was not a valid number");
    Console.ReadKey();
    return;
}
// Okay, now do the conversion
if ((tempScale.Equals("F"))
{
    Console.WriteLine("Equivalent temp = {0}C", (d01 - 32) * ((float)5 / (float)9));
}
else
{
    Console.WriteLine("Equivalent temp = {0}F", (d01 * (float)9 / (float)5) + 32);
    Console.ReadKey();
}
}
```

9. Using an infinite loop, repeatedly ask the user to enter any of the following data types: boolean, short integer, integer, long integer, float, double, decimal, big integer or string. Determine what type the data is and print the type out. When the user types “quit”, exit the program. Hint: use the <class name>.TryParse methods.

```
using System;
using System.Numerics;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool inputBool;
            short inputInt16;
            int inputInt32;
            long inputInt64;
            float inputFloat; // This is also known as single
            double inputDouble;
            decimal inputDecimal;
            BigInteger inputBigInt;

            while (true)
            {
                Console.Write("Enter any integer, float, double, BigInt,
                boolean or string item: ");
                string sInput = Console.ReadLine();

                if (Boolean.TryParse(sInput, out inputBool))
                    Console.WriteLine("You entered a boolean");
                else if (Int16.TryParse(sInput, out inputInt16))
                    Console.WriteLine("You entered a short integer ");
                else if (Int32.TryParse(sInput, out inputInt32))
                    Console.WriteLine("You entered an integer (4 bytes)");
                else if (Int64.TryParse(sInput, out inputInt64))
                    Console.WriteLine("You entered a long integer ");
                else if (BigInteger.TryParse(sInput, out inputBigInt))
                    Console.WriteLine("You entered a BigInteger");
                else if (float.TryParse(sInput, out inputFloat))
                    Console.WriteLine("You entered a float");
                else if (double.TryParse(sInput, out inputDouble))
                    Console.WriteLine("You entered a double");
                else if (Decimal.TryParse(sInput, out inputDecimal))
                    Console.WriteLine("You entered a decimal ");
                else
                    Console.WriteLine("the type you entered is a string");
            }
        }
    }
}
```