
## foreach loop

8. We have an integer array intArray01 which has 5 elements with the following content in the noted positions: [0] - 18 [1] - 42 [2] - 26 [3] - 44 [4] - 55 Using a foreach loop, print out the contents of the array (don't print out the index in this example, just print the values).

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
foreach (int item in intArray01)
{
Console.WriteLine("{0}", item);
}
Console.ReadKey();
}
}
}
```

Note: The foreach loop is more useful when you have to perform an action on each and every element in the array under consideration. Unlike the for and while loops, the foreach loop does not have an index.

9. Using the same loop as in the exercise above, use a foreach loop to print out the values contained in this array, in the following manner: intArray01[<index>] = <value>

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
int index = 0;
foreach (int item in intArray01)
{
Console.WriteLine("intArray01[{0}] ={1}", index, item);
index = index + 1;
}
Console.ReadKey();
}
}
}
```

Notes/Explanation: The foreach loop does not have an index; rather, in each iteration it gets the next item in the sequence/array under assessment into the variable that is present in its declaration statement (in this exercise for example, it sequentially puts the content that is in the array intArray01, element by element into the variable item). Therefore, we have to create our own index if we want to print an index out.

10. Using a foreach loop, print the values in the array of the preceding exercise in reverse, with the same output formatting as the above.

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
int index = 0;
Array.Reverse(intArray01);
foreach (int arrayValue in intArray01)
{
    Console.WriteLine("intArray01[{0}] ={1}", index, arrayValue);
    index = index + 1;
}
    Console.ReadKey();
}
}
}
```

Note/Explanation: There is no “reverse” equivalent of a foreach loop. To wit, you have to reverse the target array and apply the foreach to the reversed array (really you should copy the array to a new variable and reverse the copy of the array rather than reversing the original array).

11. With respect to the array in the exercise above, use a foreach loop to print out every 2nd value contained in this array, in the following format:
`intArray01[index] = <value>`
(This will print out information for array elements 0, 2, 4 only)

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
            int index = 0;
            foreach (int arrayItem in intArray01)
            {
                if (index % 2 == 0) // if index is an even number (that’s how we get every 2nd one)
                {
                    Console.WriteLine("intArray01[{0}] ={1}", index, arrayItem);
                }
                index = index + 1;
            }
            Console.ReadKey();
        }
    }
}
```

Explanation: Again, due to the nature of the foreach statement, it does not lend itself as smoothly as using any of the other loop constructs for this same scenario.

12. Repeat the preceding exercise, this time using a for loop.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
            for (int j = 0; j < intArray01.Length; j+=2)
            {
                Console.WriteLine("intArray01[{0}] ={1}", j, intArray01[j]);
                Console.ReadKey();
            }
        }
    }
}
```

Note: Note how the loop index was incremented by 2 to achieve the specified output effect of printing every 2nd entry.

### 13. Repeat the preceding exercise using a while loop.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
            int counter = 0; // We will be starting at the 0th index.
            int arrayLength = intArray01.Length;
            while (counter < intArray01.Length)
            {
                Console.WriteLine("intArray01[{0}]={1} ", counter, intArray01[counter]);
                counter = counter + 2;
            }
            Console.ReadKey();
        }
    }
}
```

### 14. Under what circumstances is a do/while loop a good candidate to use?

When you have something that must run at least once before loop conditions are checked. Think of this loop as: *you have to do first and then check conditions for potential subsequent actions*.

### 15. Using a do/while loop, calculate and print out the factorial of 10.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double iNumToCalculateFactorial = 10;
            long result = 1;
            int index = 1;
            do
            {
                result = result * index;
                index++;
            } while (index <= iNumToCalculateFactorial);
            Console.WriteLine("{0}! = {1}", iNumToCalculateFactorial, result);
            Console.ReadKey();
        }
    }
}
```

### 16. Using an infinite while loop, print the following string out indefinitely:
"Hello!"

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            while (true)
            {
                Console.WriteLine("Hello!");
            }
        }
    }
}
```

17. Repeat the preceding exercise using an infinite for loop.

```csharp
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

```csharp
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

Output:
(1,1) (1,2) (1,3) (1,4)
(2,1) (2,2) (2,3) (2,4)
(3,1) (3,2) (3,3) (3,4)
(4,1) (4,2) (4,3) (4,4)

Note: The objective of this exercise was to show the application of nested for loops in outputting matrices.

19. Write a program which will output the following pattern:
(A,1) (A,2) (A,3) (A,4)
(B,1) (B,2) (B,3) (B,4)
(C,1) (C,2) (C,3) (C,4)
(D,1) (D,2) (D,3) (D,4)
(E,1) (E,2) (E,3) (E,4)

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int j, k;

            String[] letters =
                new String[] { "A", "B", "C", "D", "E"};

            for (j = 0; j < letters.Length; j++)
            {
                for (k = 1; k < 5; k++)
                {
                    Console.Write("({0},{1}) ",
                        letters[j], k);
                }
                Console.WriteLine();
            }
            Console.ReadKey();
        }
    }
}
```

OR

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int j, k;
            int start = (int)'A';

            for (j = start; j < (start + 5); j++)
            {
                for (k = 1; k < 5; k++)
                {
                    Console.Write("({0},{1}) ",
                        (char)j, k);
                }
                Console.WriteLine();
            }
            Console.ReadKey();
        }
    }
}
```

Note: A char[] (we have not looked at the char type yet) instead of a String[] would work as well in this exercise.

Note: While indeed we have not yet formally studied the type char and its relationship to the unsigned integer type, we do present this solution as well.

## The continue, breaks, goto and label keywords

| Question | Answer |
| :--- | :--- |
| **20.** Write a for loop that can print out the values 1 to 1000 in a sequence; however, using a break statement halt the running of the loop when the value of the loop counter is 10. | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            for (int i = 1; i <= 1000; i++)<br>            {<br>                if (i == 10) break;<br>                Console.WriteLine(i);<br>            }<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| **21.** What does the continue operator do? | The continue operator is an operator which when present in a loop causes the code to immediately go back to the start of the loop. |
| **22.** Write a for loop which loops from 1 to 50, printing out each value; however, using a continue statement, skip every value that is divisible by 5. | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            for (int i = 0; i < 50; i++)<br>            {<br>                if (i % 5 == 0) continue;<br>                Console.WriteLine(i);<br>            }<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| **23.** What is a label in C# and how is it used? | |
