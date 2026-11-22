```
```csharp
using System;
namespace PracticeYourCsharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char char01;
            Console.WriteLine("Enter a char please: ");
            char01 = Console.ReadKey().KeyChar;
            if (Char.IsLetter(char01))
            {
                Console.WriteLine("\nThe character you entered is not an alphabetic character");
                return;
            }
            Console.WriteLine("\nThe character you entered is indeed an alphabetic character");
            // Okay now check for case.
            if (Char.IsUpper(char01))
            {
                Console.WriteLine("It is uppercase. Its lowercase equivalent is {0}.",
                Char.ToLower(char01));
            }
            if (Char.IsLower(char01))
            {
                Console.WriteLine("It is lowercase. Its uppercase equivalent is {0}.",
                Char.ToUpper(char01));
            }
            Console.ReadKey();
        }
    }
}
```
```

15. Write a program which requests a character from a user. Analyze it and state to the user as to whether or not it is a numerical character.
Hint: Use the Char.IsDigit method.

```
```csharp
using System;
namespace PracticeYourCsharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char FirstChar;
            bool bIsDigit = false;
            Console.WriteLine("Enter a char please: ");
            FirstChar = Console.ReadKey().KeyChar;
            bIsDigit = Char.IsDigit(FirstChar);
            if (bIsDigit == true)
            {
                Console.WriteLine("\nThe character you entered is indeed a digit");
            }
            else
            {
                Console.WriteLine("\nThe character you entered is not a digit");
            }
        }
    }
}
```
```

16. Write a program which requests a character from a user. Analyze the character and inform the user as to whether or not it is an alphanumeric character.
Hint: Use the Char.IsLetterOrDigit method.