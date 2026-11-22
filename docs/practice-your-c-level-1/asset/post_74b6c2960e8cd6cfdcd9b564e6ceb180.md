
} }
Output
477.88, 25.3 and 43.0 respectively.

## Formatting: Currency, Integer format specifier, Scientific Notation

### 152. Write a program to output the values 553.89 and -553.891 formatted as currency.

```csharp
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

### 153. Write a program to output the integer values 553 and -686 with the integer format specifier “D”.

```csharp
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

### 154. Output the following numbers in scientific notation: 1.03, 17.89, 200.779, 299792458.

```csharp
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

Output: 1.0300000E+000 1.7890000E+001 1.0077950E+002 2.9979254E+008 Note that the exact style of the output is Culture dependant.

### 155. Modify the code from the answer to the exercise above so that the output has a precision of 4 decimal places.

```csharp
using System;
namespace PracticeYourCsharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float a = 1.03f, b = 17.89f, c = 200.779f, d = 299792458f;
            Console.WriteLine("{0:E4}", a);
            Console.WriteLine("{0:E4}", b);
            Console.WriteLine("{0:E4}", c);
            Console.WriteLine("{0:E4}", d);
            Console.ReadKey();
        }
    }
}
```

### 156. Modify the code from the answer to the exercise above so that the output has a precision of 4 decimal places and does not have the excess zeros after the E.

```csharp
using System;
namespace PracticeYourCsharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 1.03, b = 17.89, c = 200.779, d = 299792458;
            Console.WriteLine("{0:#.0000E+0}", a);
            Console.WriteLine("{0:#.0000E+0}", b);
            Console.WriteLine("{0:#.0000E+0}", c);
            Console.WriteLine("{0:#.0000E+0}", d);
            Console.ReadKey();
        }
    }
}
```

Output: 1.0300e+0, 1.7890e+1, 2.0078e+2 and 2.9979e+8 respectively.

### 157. Modify the answer to the preceding exercise to ensure the following output: 1. The exponent is represented by an uppercase 'E' rather than lowercase 'e' and 2. There is no plus sign in the exponent.

```csharp
using System;
namespace PracticeYourCsharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 1.03, b = 17.89, c = 200.779, d = 299792458;
            Console.WriteLine("{0:#.0000E0}", a);
            Console.WriteLine("{0:#.0000E0}", b);
            Console.WriteLine("{0:#.0000E0}", c);
            Console.WriteLine("{0:#.0000E0}", d);
        }
    }
}
```

### 158. Modify the answer to the preceding exercise to ensure that the exponent in the output is represented by a lowercase 'e'.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 1.03, b = 17.89, c = 200.779,
                d = 299792458;
            Console.WriteLine("{0:e4}", a);
            Console.WriteLine("{0:e4}", b);
            Console.WriteLine("{0:e4}", c);
            Console.WriteLine("{0:e4}", d);
        }
    }
}
```

### 159. Print out the values 1.03, 17.89, 200.779, 299792458, 2.99792458e8 and 3.3e15 in whichever is more compact of fixed-point or scientific notation.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 1.03, b = 17.89, c = 200.779,
                d = 299792458, e = 2.99792458e8, f = 3.3e15;
            Console.WriteLine("{0:G}", a);
            Console.WriteLine("{0:G}", b);
            Console.WriteLine("{0:G}", c);
            Console.WriteLine("{0:G}", d);
            Console.WriteLine("{0:G}", e);
            Console.WriteLine("{0:G}", f);
        }
    }
}
```

Output: 1.03, 17.89, 200.779, 299792458, 299792458 and 3.3E+15 respectively.

### 160. Reprint the numbers from the preceding exercise, this time using the number format "N". Analyze and comment on the difference between this output and the output when using the number format "G".

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 1.03, b = 17.89, c = 200.779, d = 299792458, e = 2.99792458e8, f = 3.3e15;
            Console.WriteLine("{0:N}", a);
            Console.WriteLine("{0:N}", b);
            Console.WriteLine("{0:N}", c);
            Console.WriteLine("{0:N}", d);
            Console.WriteLine("{0:N}", e);
            Console.WriteLine("{0:N}", f);
        }
    }
}
```

Output: 1.03 17.89 200.779 299,792,458.00 299,792,458.00 and 3,300,000,000,000,000.00 respectively.

The main difference between the G format and the N format is that the G format adds Culture specific separators to the numbers and the G format also by default ensures that each number has two decimal places (try using the G format with an integer to observe this for integers as well).

### 161. Explain what the number format “P” is for and how it functions.

The P number format is used to express percentages. It takes the value given, multiplies it by 100 and prints the resulting number with the percentage sign appended. For example, if I want to output the string 83.5%, then I have to print the value .835 with the P identifier.

### 162. Using the “P” number format, print out the values 200.43%, 77.89% and 1.5%

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 2.0043, b = .7789, c = 0.015;
            Console.WriteLine("{0:P}", a);
            Console.WriteLine("{0:P}", b);
            Console.WriteLine("{0:P}", c);
        }
    }
}
```

### 163. Using the same numbers from the preceding exercise, print out the same percentages to just one decimal point of precision.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 2.0043, b = .7789, c = 0.015;
            Console.WriteLine("{0:P1}", a);
            Console.WriteLine("{0:P1}", b);
            Console.WriteLine("{0:P1}", c);
            Console.ReadKey();
        }
    }
}
```

## Formatting: Hexadecimal Output

### 164. Print the following integers out in hexadecimal: 2000, 350 and 65536.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 2000, b = 350, c = 65536;
            Console.WriteLine("{0:X}", a);
            Console.WriteLine("{0:X}", b);
            Console.WriteLine("{0:X}", c);
        }
    }
}
```

### 165. Reprint the numbers from the preceding exercise, in hexadecimal, this time ensuring that they are output right-justified in an 8-character width field.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 2000, b = 350, c = 65536;
            Console.WriteLine("{0,8:X}", a);
```
