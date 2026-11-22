} }
Output
477.88, 25.3 and 43.0 respectively.

# Formatting: Currency, Integer format specifier, Scientific Notation

152. Write a program to output the values 553.89 and -553.891 formatted as currency.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            decimal a = 553.89m, b = -553.891m;
            Console.WriteLine("{0:C}", a);
            Console.WriteLine("{0:C}", b);
            Console.ReadKey();
        }
    }
}
```

Output
$553.89
($553.89)
(It should be understood that the output style is dependent on what “Culture” is applied to the output (otherwise the default Culture is applied). The topic of Culture is not addressed in this book.)

153. Write a program to output the integer values 553 and -686 with the integer format specifier “D”.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 553, b = -686;
            Console.WriteLine("{0:D}", a);
            Console.WriteLine("{0:D}", b);
            Console.ReadKey();
        }
    }
}
```

Output
553 (In countries with Culture = en-US)
-686 (In countries with Culture = en-US)

154. Output the following numbers in scientific notation: 1.03, 17.89, 200.779, 299792458.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float a = 1.03f, b = 17.89f, c = 200.779f, d = 299792458f;
            Console.WriteLine("{0:E}", a);
            Console.WriteLine("{0:E}", b);
            Console.WriteLine("{0:E}", c);
            Console.WriteLine("{0:E}", d);
            Console.ReadKey();
        }
    }
}
```