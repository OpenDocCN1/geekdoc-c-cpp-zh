10. **(6.0)** Redo the exercise above, using *string interpolation* to achieve the same output.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = "John";
            string lastName = "Doe";
            Console.WriteLine($"{firstName} {lastName}");
            Console.ReadKey();
        }
    }
}
```

11. I have two string variables defined as follows:
`string firstName = "John";`
`string lastName = "Doe";`
Concatenate these strings, with a space in-between them, putting the resulting concatenation into a single string variable named `fullName` and output the concatenated string to the console.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = "John";
            string lastName = "Doe";
            string fullName = firstName + " " + lastName;
            Console.WriteLine(fullName);
            Console.ReadKey();
        }
    }
}
```

# Console Input

12. What is the function of the method `Console.ReadLine`?
It waits for keyboard input from the user. When the user hits the return key (thus signifying the end of the input), whatever the user has typed so far is returned to the program for use as desired.
For example, if we have the line of code `string s1 = Console.ReadLine();` in our program, then whatever string that the user types in will be put into the string variable `s1`. Contrast this with the method `Console.ReadKey` which only takes a single keypress, does not require a return key press and stores its received data in a different kind of object.

13. Ask the user for their first name and then output to the console the following string:
Your first name is `<entered string>`

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            // Declare a string variable that will receive the value
            // that is entered from the console
            string firstName = "";
            Console.Write("What is your first name? ");
            firstName = Console.ReadLine();
            Console.WriteLine("Your first name is " + firstName);
            //alternate output lines using composite formatting and
            //string interpolation are shown commented out below.
            //Console.WriteLine("Your first name is {0}", firstName);
            //Console.WriteLine($"Your first name is {firstName}");
            Console.ReadKey();
        }
    }
}
```