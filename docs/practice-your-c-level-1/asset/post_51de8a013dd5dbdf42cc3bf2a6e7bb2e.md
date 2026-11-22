
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeline = "Mary had a little lamb";
            int letterPosition = rhymeline.IndexOf('i'); // note single quotes for the single letter
            Console.WriteLine("The position of the letter 'i' is: {0}.", letterPosition);
            Console.ReadKey();
        }
    }
}
```

Note: a single character literal is referred to using single quotes, not double quotes; as seen in this example when we look for the index of 'i' using the IndexOf method.

### Solution #2

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeline = "Mary had a little lamb";
            Console.WriteLine("The position of the letter 'i' is {0}", rhymeline.IndexOf('i'));
            Console.ReadKey();
        }
    }
}
```

Note: In this variant of the answer, we simply call the IndexOf method directly within the parameter section of the Console.WriteLine method.

### Solution #3

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int letterPosition = "Mary had a little lamb".IndexOf('i');
            Console.WriteLine("The position of the letter 'i' is {0}", letterPosition);
            Console.ReadKey();
        }
    }
}
```

Note: Note carefully how in this solution we show how we can apply a string method directly to the literal string without declaring a variable to hold the string itself.

### Solution #4

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("The position of the letter 'a' is {0}",
"Mary had a little lamb".IndexOf('i'));
            Console.ReadKey();
        }
    }
}
```

Note(s): In this variant of the answer, note how no variables are declared at all; we just apply the IndexOf method directly to the string in the parameter section of the Console.WriteLine method.

### 17. Given the string “Mary had a little lamb”, what is the position of the 2nd letter “a” in this string?
Hint: the overloaded String.IndexOf().

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhyme = "Mary had a little lamb";
            int positionOfFirstOccurrence = rhyme.IndexOf('a');
            // Now, that we have the position of the 1st letter 'a' we start looking for
            // the very next letter 'a' after that.
            int positionOfSecondOccurrence = rhyme.IndexOf('a', (positionOfFirstOccurrence + 1));
            Console.WriteLine("The position of the 2nd letter 'a' is {0}", positionOfSecondOccurrence);
            Console.ReadKey();
        }
    }
}
```

### 18. Given the string “Mary had a little lamb, little lamb, little lamb, Mary had a little lamb that was as white as snow”, write a program which will determine and output to the console the position of the 2nd occurrence of the word “little” in the string.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhyme = "Mary had a little lamb, little lamb, little lamb, Mary had a little lamb that was as white as snow";
            // So what we have to do is first look for the 1st occurrence of the word "little",
            // and then start searching after that 1st occurrence.
            int iFirstAppearancePosition = rhyme.IndexOf("little");
            int iSearchStartPosition = iFirstAppearancePosition + "little".Length;
            // See that we start searching at the end of the 1st instance of the word "little"
            int iSecondAppearancePosition = rhyme.IndexOf("little", iSearchStartPosition);
            Console.WriteLine("The 2nd occurrence of \"little\" is at position: {0}", iSecondAppearancePosition);
            Console.ReadKey();
        }
    }
}
```

### 19. Given the string “Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow”, write a program to determine and print out the position of the last occurrence of the word “little” in the string.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            String rhymeLine = "Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow";
            int wordPosition = rhymeLine.LastIndexOf("little");
            Console.WriteLine("The position of the word \"little\" is {0}", wordPosition);
            Console.ReadKey();
        }
    }
}
```

### 20. Given the string “Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow”, write a program to determine and print out the position of the last occurrence of the letter ‘w’. Hint: String method LastIndexOf(char)

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeLine = "Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow";
            int letterPosition = rhymeLine.LastIndexOf('w');
            Console.WriteLine("The last position of the letter 'w' is {0}", letterPosition);
            Console.ReadKey();
        }
    }
}
```

### 21. I have the following string, “Basketball”. Print out its length, without declaring any variables.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("The length is {0}", "Basketball!".Length);
        }
    }
}
```

### 22. Given a C# string that contains the rhyme “Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow”, write code to replace the word “little” with the phrase “big big” ( to keep the rhyme 😊) everywhere the word “little” appears. Hint: String method Replace

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeLine = "Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow";
            String newRhymeLine = rhymeLine.Replace("little", "big big");
            Console.WriteLine("The new rhyme is:\n{0}", newRhymeLine);
            Console.ReadKey();
        }
    }
}
```

### 23. Given the rhyme "Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow", write a program which removes the word "little" wherever it appears in the rhyme. Print out the resulting string.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeLine = "Mary had a little lamb,\nlittle lamb,\nlittle lamb,\nMary had a little lamb that was as white as snow";
            string newRhymeLine = rhymeLine.Replace("little", "");
            // "little" is replaced with a blank string. The double-quotes with nothing
            // in-between is a blank string.
            Console.WriteLine("The new rhyme is:\n{0}", newRhymeLine);
            Console.ReadKey();
        }
    }
}
```

### 24. We have a phone number given as the string 111-222-3333, of which the first 3 digits are the area code. Extract and print out the area code.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string phoneNumber = "111-222-3333";
            int startPosition = 0; // We are starting at the beginning of the string
            int numberOfCharacters = 3;
            string areaCode = phoneNumber.Substring(startPosition, numberOfCharacters);
            Console.Write("The area code is :{0}.", areaCode);
            Console.ReadKey();
        }
    }
}
```

### 25. We have a phone number given as the string 111-222-3333, of which the last 7 digits are the subscriber number. Extract the subscriber number, that is, the substring 222-3333.

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string phoneNumber = "111-222-3333";
            int startPosition = 4;
            // We are starting after the first dash. Remember start counting at 0.
            string SubscriberNum = phoneNumber.Substring(startPosition);
            // Extracts to the end of the string
            Console.Write("The subscriber number is :{0} ", SubscriberNum);
        }
    }
}
