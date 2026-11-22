
```csharp
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char c01 = '\x002A'; // or it can be written as '\u002A';
            Console.WriteLine(c01);
            Console.ReadKey();
        }
    }
}
```

- 12. Write a program which requests a single character from a user and then prints the received character out.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char FirstChar;
            ConsoleKeyInfo cki;
            Console.Write("Enter a char please: ");
            cki = Console.ReadKey();
            FirstChar = cki.KeyChar;
            Console.WriteLine("\nThe character you entered is {0}.", FirstChar);
            Console.ReadKey();
        }
    }
}
```

- 13. Write a program which requests a single character from a user. Analyze the character and state whether it is a letter or not.
- Hint: Use the Char.IsLetter method.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char FirstChar;
            bool bisLetter = false;
            Console.WriteLine("Enter a char please: ");
            FirstChar = Console.ReadKey().KeyChar;
            // This style of appending methods is called "method chaining"
            bisLetter = Char.IsLetter(FirstChar);
            if (bisLetter == true)
                Console.WriteLine("The character you entered is indeed an alphabetic character");
            else
                Console.WriteLine("The character you entered is not an alphabetic character");
        }
    }
}
```

- 14. Have the user enter an alphabetic character. Determine and print out the case of the character and then print out the character in the opposite case to which it was originally entered. For example if an uppercase character is entered, print out the following: "It is uppercase. Its lowercase equivalent is <lower case equivalent>."

```csharp
using System;
namespace PracticeYourCSharp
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

- 15. Write a program which requests a character from a user. Analyze it and state to the user as to whether or not it is a numerical character.
- Hint: Use the Char.IsDigit method.

```csharp
using System;
namespace PracticeYourCSharp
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

- 16. Write a program which requests a character from a user. Analyze the character and inform the user as to whether or not it is an alphanumeric character.
- Hint: Use the Char.IsLetterOrDigit method.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char char01;
            bool BisAlphaNumeric = false;
            Console.WriteLine("Enter a char please: ");
            char01 = Console.ReadKey().KeyChar;
            BisAlphaNumeric = Char.IsLetterOrDigit(char01);
            if (BisAlphaNumeric == true)
            {
                Console.WriteLine("\nThe character you entered is indeed alphanumeric");
            }
            else
            {
                Console.WriteLine("\nThe character you entered is not alphanumeric");
            }
            Console.ReadKey();
        }
    }
}
```

- 17. Write a program which requests a character from a user. Analyze the character and inform the user as to whether or not it is a punctuation character.
- Hint: Use the Char.IsPunctuation method.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char char01;
            bool BisPunctuation = false;
            Console.Write("Enter a char please: ");
            char01 = Console.ReadKey().KeyChar;
            BisPunctuation = Char.IsPunctuation(char01);
            if (BisPunctuation == true)
            {
                Console.WriteLine("\nThe character you entered is indeed a punctuation character");
            }
            else
            {
                Console.WriteLine("\nThe character you entered is not a punctuation character");
            }
            Console.ReadKey();
        }
    }
}
```

- 18. Write a program which requests a character from a user. Analyze the character and inform the user as to whether or not it is a whitespace character.
- Hint: Use the Char.IsWhiteSpace method.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char char01;
            bool biswhiteSpace = false;
            Console.Write("Enter a char please: ");
            char01 = Console.ReadKey().KeyChar;
            biswhiteSpace = Char.IsWhiteSpace(char01);
            if (biswhiteSpace == true)
                Console.WriteLine("\nThe character you entered is indeed a whitespace character");
            else
                Console.WriteLine("\nThe character you entered is not a whitespace character");
            Console.ReadKey();
        }
    }
}
```

- 19. I have two char variables, c01 and c02 (for testing purposes hardcode values for them). Write a program which determines if they contain the same value and print out your findings as to whether or not they are equal.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char c01 = 'x';
            char c02 = 'x';
            if (c01 == c02)
                Console.WriteLine("They are equal!");
            else
                Console.WriteLine("They are not equal!");
        }
    }
}
```

Notes: Alternatively, to check for equality you can also use the <char>.Equals method and write: if(c01.Equals(c02)) instead of if(c01==c02)

## String/Char relationship

- 20. What is the relationship between the char type and the type string?

A string is a datatype that *has the appearance* of being a sequence/array of char, however the relationship is not so. Nonetheless, due to the clear natural relationship of char to string, the individual elements of a string can be accessed as if they are elements of type char in a contiguous sequence. Restating the above we are saying the following: a char[] is not equal to a string. There are however methods which convert between both types.

- 21. State what the difference between "x" and 'x' is.

"x" refers to a string object. 'x' refers to a char.

- 22. Write a program which converts the char 'x' to a string which you should then print out.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char c01 = 'x';
            string s01 = c01.ToString();
            Console.WriteLine(s01);
        }
    }
}
```
