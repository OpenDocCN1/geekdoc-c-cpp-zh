
A label is a *named point* within a piece of code which a **goto** statement can jump to.
goto means “go to somewhere” and that somewhere is a label. Therefore when you use **goto**, the usage of the **goto** statement is:
`goto <label>;`
The label is always terminated with a colon.
The naming convention for a label is simply any valid identifier (i.e. any name that is valid for a variable).
Note that you can put labels in code even if there is no **goto** that jumps to the label in question.

## 24. Describe the functioning of the goto statement.

The goto statement is a statement that allows you to transfer control from a given point in code to other *labeled points* in the code. The usage of the goto statement is as follows:
`goto <label>;`
The goto statement has the benefit of allowing you to move around in code in a non-sequential manner if so desired. The goto statement even gives you the ability to jump out of loops.
Note though that proper programming practice tries to discourage the use of the **goto** statement as much as possible.
Also note that the goto statement is not exclusively used in loops, but can be used in any other code.
The example below can be run in order to observe the functioning of the **goto** statement.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("1");
            goto POINT_A;
            Console.WriteLine("2");
            POINT_A: Console.WriteLine("3");
            Console.ReadKey();
        }
    }
}
```

As can be seen when this code is run, the output is as follows:
1
3
That is, the goto statement jumped to the point in code labelled **POINT_A**, thus skipping the line which was supposed to print out the string “2”.

## 25. I want to output the following pattern:

A1 A2 A3 A4 A5 A6 A7 A8 A9 A10
B1 B2 B3 B4 B5 B6 B7 B8 B9 B10
C1 C2 C3 C4

Write a program to print the pattern out using a nested for loop and a goto that breaks out of the loop to a label named my_breakout_point. At my_breakout_point, print out “\nJust saw a C#”.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char[] cArray01 = { 'A', 'B', 'C' };
            for (int i = 0; i < cArray01.Length; i++)
            {
                for (int j = 1; j < 10; j++)
                {
                    string sf01 = String.Format("{0}{1}", cArray01[i], j);
                    if (sf01.Equals("C5") == true) goto my_breakout_point;
                    Console.Write(sf01); Console.Write(" ");
                }
                Console.WriteLine();
            }
            my_breakout_point: Console.WriteLine("\nJust saw a C5");
            Console.ReadKey();
        }
    }
}
```

## 26. Describe the purpose of the break statement within the context of a loop.

The break statement within the context of a loop causes the loop to end processing immediately and for control to go to the statement immediately after the loop.

## 27. I want to output the following pattern:

A1 A2 A3 A4 A5 A6 A7 A8 A9 A10
B1 B2 B3 B4 B5 B6 B7 B8 B9 B10
C1 C2 C3 C4
D1 D2 D3 D4 D5 D6 D7 D8 D9 D10
E1 E2 E3 E4 E5 E6 E7 E8 E9 E10

Write a nested for loop to implement this.
Hint: Use a break statement within the inner loop when C5 is seen.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char[] CArray01 = { 'A', 'B', 'C', 'D', 'E' };
            for (int i = 0; i < CArray01.Length; i++)
            {
                for (int j = 1; j < 10; j++)
                {
                    string sf01 = String.Format("{0}{1}", CArray01[i], j);
                    if (sf01.Equals("C5") == true) break;
                    Console.Write(sf01); Console.Write(" ");
                }
                Console.WriteLine(); // that break statement jumps to this line
                Console.ReadKey();
            }
        }
    }
}
```

## 28. Given a matrix M of an unknown number of dimensions, write a code fragment with which to determine and print out the length of each dimension thereof.

Note: A matrix is just a multi-dimensional array.

```csharp
Console.WriteLine("# of dimensions = {0}", M.Rank);
for(int j=0; j < M.Rank; j++)
{
    Console.WriteLine("The length of dimension {0} = {1} ", j, M.GetLength(j));
}
```

## 29. Enhance/modify the code above, testing it against the following 2 x 3 integer matrix named matrix1:

matrix1
1 2 3
4 5 6

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[,] matrix1 = new int[,] { { 1, 2, 3 }, { 4, 5, 6 } };
            int rank = matrix1.Rank;
            for (int k = 0; k < rank; k++)
            {
                int length = matrix1.GetLength(k);
                Console.WriteLine("Length of dimension {0}={1}", k, matrix1.GetLength(k));
            }
            Console.ReadKey();
        }
    }
}
```

## 30. Write a program to print matrix1 from the preceding exercise out in the tabular form in which it appears in the question.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[,] matrix1 = new int[,] { { 1, 2, 3 }, { 4, 5, 6 } };
            int a, b; // These will be our loop counters
            // Now we are going to print these out row by row
            // for (a = 0; a < matrix1.GetLength(0); a++)
            for (b = 0; b < matrix1.GetLength(1); b++)
            {
                Console.Write( " {0} ", matrix1[a, b]);
            }
            Console.WriteLine();
            // We are writing row by row. This line moves us to the next line.
            Console.ReadKey();
        }
    }
}
```

## 31. Write a program which adds the following two 2 x 3 matrixes and prints out the resulting matrix in the same 2 x 3 format.

```
1   2   3
4   5   6
+
5   5   8
3   1   3
```

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[,] matrix1 = new int[,] { { 1, 2, 3 }, { 4, 5, 6 } };
            int[,] matrix2 = new int[,] { { 5, 5, 8 }, { 3, 1, 3 } };
            int[,] resultMatrix = new int[2, 3];
            for (int a = 0; a < matrix1.GetLength(0); a++)
            {
                for (int b = 0; b < matrix1.GetLength(1); b++)
                {
                    resultMatrix[a, b] = matrix1[a, b] + matrix2[a, b];
                    Console.Write("{0} ", resultMatrix[a, b]);
                }
                Console.WriteLine();
            }
            Console.ReadKey();
        }
    }
}
```

## 32. Using a string array with the following elements: Draw the following pattern:

o
oo
ooo
oooo
ooooo
oooooo
ooooooo
oooooooo
ooooooooo

o       o
oo     oo
ooo   ooo
oooo oooo
ooooooooo
ooooooooo
ooooooooooooooooo
ooooooooooooooooo
oooo   oooo
ooo   ooo
oo     oo
o       o
o       o

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
string[] patternArray = new string[] { "o", "oo", "ooo", "oooo", "ooooo", "oooooo", "ooooooooo", "oooooooooo",
"ooooooooo", "oooooooooo" };
int maxlength = 0;
foreach (string s in patternArray)
{
if (s.Length > maxlength) maxlength = s.Length;
}
int fieldWidth = maxlength;
for (int i = 0; i < patternArray.Length; i++)
{
string formatStr = "{0,-" + fieldWidth + "}" + "{0," + fieldWidth + "}";
string outputStr = String.Format(formatStr, patternArray[i]);
Console.WriteLine(outputStr);
}
// Now the lower part of the pattern
for (int i = (patternArray.Length - 2); i >= 0; i--)
{
string formatStr = "{0,-" + fieldWidth + "}" + "{0," + fieldWidth + "}";
string outputStr = String.Format(formatStr, patternArray[i]);
Console.WriteLine(outputStr);
}
Console.ReadKey();
}
}
}
```

| Exercise | Task |
| :--- | :--- |
| E1 | Using the same source pattern as the preceding exercise, write code to output the following pattern:<br><br>o             o<br>oo           oo<br>ooo         ooo<br>oooo       oooo<br>ooooo     ooooo<br>oooooo   oooooo<br>ooooooo ooooooo<br>oooooooo oooooooo<br>oooooooooooooooo<br>oooooooo oooooooo<br>ooooooo ooooooo<br>oooooo   oooooo<br>ooooo     ooooo<br>oooo       oooo<br>ooo         ooo<br>oo           oo<br>o             o |
| E2 | Using the same source pattern as above, write code to output the following pattern:<br><br>oooooooooooooooo<br>oooooooo oooooooo<br>ooooooo ooooooo<br>oooooo   oooooo<br>ooooo     ooooo<br>oooo       oooo<br>ooo         ooo<br>oo           oo<br>o             o<br>oo           oo<br>ooo         ooo<br>oooo       oooo<br>ooooo     ooooo<br>oooooo   oooooo<br>ooooooo ooooooo<br>oooooooo oooooooo<br>oooooooooooooooo |
| E3 | Write a program which adds two 3-dimensional matrices of the same dimensions. |
| E4 | Write a program to add two n x m matrices of the same dimensions. |
| E5 | I have an array of strings, each string therein of undetermined length.<br>Write out the array of strings, with the same width for each, bounding the strings left & right with the '\|' character.<br>Hint: determine the length of the longest string. That will be your field width. Then use a FormatString to output each line as appropriate. |
