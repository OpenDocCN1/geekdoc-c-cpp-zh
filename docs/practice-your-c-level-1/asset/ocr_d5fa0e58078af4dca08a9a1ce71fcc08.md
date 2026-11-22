```
Console.WriteLine("|{0,-10}|", b);
Console.WriteLine("|{0,-10}|", c);
Console.ReadKey();
}
}
```

145. Reprint the same numbers as above, right-justified, however.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 15, b = 155, c = 1555;
            Console.WriteLine("|{0,10}|", a);
            Console.WriteLine("|{0,10}|", b);
            Console.WriteLine("|{0,10}|", c);
            Console.ReadKey();
        }
    }
}
```

146. **(6.0)** Redo the preceding exercise, this time using string interpolation to output the results.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 15, b = 155, c = 1555;
            Console.WriteLine($"|{a,10}|");
            Console.WriteLine($"|{b,10}|");
            Console.WriteLine($"|{c,10}|");
            Console.ReadKey();
        }
    }
}
```

147. Print the numbers 15.01, 155.1 and 1555 on separate lines, right-justified, in a 10 character width field. This 10 character width field should be bounded on the left & right by the character '|'.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 15.01, b = 155.1, c = 1555;
            Console.WriteLine("|{0,10}|", a);
            Console.WriteLine("|{0,10}|", b);
            Console.WriteLine("|{0,10}|", c);
            Console.ReadKey();
        }
    }
}
```

Comments: The output is:
15.01
| 155.1|
| 1555|

148. Note the output of the preceding exercise. Now modify the code from the exercise above to output the same data in the

```
using System;
namespace PracticeYourCSharp
{
    class Program
```