It's not unusual to nest for loops so that an inner loop executes once completely for each iteration of an outer loop. This approach is typically employed to loop through every element in a rectangular multidimensional array. The outermost loop loops through every row, and the inner loop loops through every column in a particular row. The following code displays rows of numbers. It also uses another Console method, Console.Write, which does the same thing as Console.WriteLine but doesn't send a carriage return to the output (code file ForLoop/Program.cs):

```
using System;
namespace Wrox
{
    class Program
    {
        static void Main()
        {
            // This Loop iterates through rows
            for (int i = 0; i < 100; i+=10)
            {
                // This Loop iterates through columns
                for (int j = i; j < i + 10; j++)
                {
                    Console.Write(" {0}", j);
                }
                Console.WriteLine();
            }
        }
    }
}
```

Although j is an integer, it is automatically converted to a string so that the concatenation can take place.

The preceding sample results in this output:

0 1 2 3 4 5 6 7 8 9
10 11 12 13 14 15 16 17 18 19
20 21 22 23 24 25 26 27 28 29
30 31 32 33 34 35 36 37 38 39
40 41 42 43 44 45 46 47 48 49
50 51 52 53 54 55 56 57 58 59
60 61 62 63 64 65 66 67 68 69
70 71 72 73 74 75 76 77 78 79
80 81 82 83 84 85 86 87 88 89
90 91 92 93 94 95 96 97 98 99

It is technically possible to evaluate something other than a counter variable in a for loop's test condition, but it is certainly not typical. It is also possible to omit one (or even all) of the expressions in the for loop. In such situations, however, you should consider using the while loop.

# The while Loop

Like the for loop, while is a pretest loop. The syntax is similar, but while loops take only one expression:

```
while (condition)
statement(s);
```

Unlike the for loop, the while loop is most often used to repeat a statement or a block of statements for a number of times that is not known before the loop begins. Usually, a statement inside the while loop's body will set a Boolean flag to false on a certain iteration, triggering the end of the loop, as in the following example:

```
bool condition = false;
while (condition)
```