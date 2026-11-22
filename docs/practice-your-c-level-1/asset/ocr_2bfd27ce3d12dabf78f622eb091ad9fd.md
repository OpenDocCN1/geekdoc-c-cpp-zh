} Output: 1.0300000E+000 1.7890000E+001 1.0077950E+002 2.9979254E+008 Note that the exact style of the output is Culture dependant.

155. Modify the code from the answer to the exercise above so that the output has a precision of 4 decimal places.

```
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
```

156. Modify the code from the answer to the exercise above so that the output has a precision of 4 decimal places and does not have the excess zeros after the E.

```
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
```

Output: 1.0300e+0, 1.7890e+1, 2.0078e+2 and 2.9979e+8 respectively.

157. Modify the answer to the preceding exercise to ensure the following output: 1. The exponent is represented by an uppercase 'E' rather than lowercase 'e' and 2. There is no plus sign in the exponent.

```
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
```

158. Modify the answer to the

```
using System;
```