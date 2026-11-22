```
Console.WriteLine("Hello!");
        }
    }
}
```

17. Repeat the preceding exercise using an infinite for loop.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            for ( ; ; )
            {
                Console.WriteLine("Hello!");
            }
        }
    }
}
```

18. What is the output of the following code?

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int j, k;
            for (j = 1; j < 5; j++)
            {
                for (k = 1; k < 5; k++)
                {
                    Console.Write("({0},{1}) ", j, k);
                }
                Console.WriteLine();
            }
            Console.ReadKey();
        }
    }
}
```

```
Output:
(1,1) (1,2) (1,3) (1,4)
(2,1) (2,2) (2,3) (2,4)
(3,1) (3,2) (3,3) (3,4)
(4,1) (4,2) (4,3) (4,4)
```

Note: The objective of this exercise was to show the application of nested for loops in outputting matrices.

```
19. Write a program which will output the following pattern:
(A,1) (A,2) (A,3) (A,4)
(B,1) (B,2) (B,3) (B,4)
(C,1) (C,2) (C,3) (C,4)
(D,1) (D,2) (D,3) (D,4)
(E,1) (E,2) (E,3) (E,4)
using System;
namespace PracticeYourCSharp
{
    class Program
    {
```

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
```