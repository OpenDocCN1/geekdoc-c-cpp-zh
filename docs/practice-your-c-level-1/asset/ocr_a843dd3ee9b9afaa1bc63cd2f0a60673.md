83. Write a line of code each to show the implementation of the Coulomb's constant and the Rydberg constant as public constants.

```
```csharp
public const decimal coulombs = 8.9875517873681764e9m;
public const double rydberg = 1.09737315685397;
```
```

# Built-in mathematical methods, integer overflow, BigMul

84. Write a program which adds the following two integers, i=5; j=9; and prints the result out to the console.

```
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int i = 5; int j = 9;
            int result = i + j;
            Console.WriteLine("The sum is: {0}.", result);
        }
    }
}
```
```

85. Given two integers i=5; j=9; write a program which subtracts the latter from the former and prints the result out to the console.

```
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int i = 5; int j = 9;
            int result = i - j;
            Console.WriteLine("Result = {0}.", result);
        }
    }
}
```
```

86. Write a program to calculate and print out the remainder of 55 divided by 22.
Hint: Use the % operator

```
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int rem = 55 % 22;
            Console.WriteLine("The remainder is {0}.", rem);
        }
    }
}
```
```

87. Write a program to calculate and print out the square root of 81.39.

```
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float x = 81.39f;
            double result;
```
```