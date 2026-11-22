
using System;
class Program
{
    static void Main(string[] args)
    {
        string s = null;
        int int02 = s?.Length ?? 0;
        Console.WriteLine("Length={0} .", int02);
        Console.ReadKey();
    }
}

Output: Length=0.

In assigning a value to int02, we have used the null propagating operator and the null-coalescing operator together, with the result in this case being that the value 0 is assigned to the int int02.

## Chapter 19. The StringBuilder Class

This chapter presents exercises pertaining to the `StringBuilder` class, which is the mutable counterpart of the `String` class. Also exercises comparing the `String` class to the `StringBuilder` class are presented.

The key class presented in this chapter is the class `StringBuilder`.

| 1. | Describe the `StringBuilder` class and how it relates to and differs from the `String` class. |
|---|---|
| | The `StringBuilder` class is a class that supports the same content as the `String` class, however objects of class `StringBuilder` are mutable, as opposed to the `String` class whose objects are immutable (the immutability of string objects has been discussed in _Chapter 5. String: Basic Handling_). Due to this mutability, the `StringBuilder` class manipulates string data faster than the `String` class. |
| 2. | **String to StringBuilder** |
| | Convert the following string object to a `StringBuilder` object and print the contents of the resulting `StringBuilder` out to the console.<br>`string s01 = "Mary had a little lamb";`<br>`using System;`<br>`using System.Text; //StringBuilder is in here`<br>`namespace PracticeYourCSharp`<br>`{`<br>`    class Program`<br>`    {`<br>`        static void Main(string[] args)`<br>`        {`<br>`            string s01 = "Mary had a little lamb";`<br>`            StringBuilder sb01 = new StringBuilder();`<br>`            sb01 = sb01.Append(s01);`<br>`            Console.WriteLine(sb01);`<br>`            Console.ReadKey();`<br>`        }`<br>`    }`<br>`}` |
| | **Notes:** Or you can use another one of the `StringBuilder` constructors which takes a `string` directly as a parameter as follows: |
| | `StringBuilder sb01 = new StringBuilder(s01);` |
| 3. | Write a program which appends the line "_That was as white as snow_", preceded and followed by a newline to the `StringBuilder` instance in the preceding exercise. |
| | `using System;`<br>`using System.Text;`<br>`namespace PracticeYourCSharp`<br>`{`<br>`    class Program`<br>`    {`<br>`        static void Main(string[] args)`<br>`        {`<br>`            string s01 = "Mary had a little lamb";`<br>`            StringBuilder sb01 = new StringBuilder();`<br>`            sb01.AppendLine(s01);`<br>`            sb01.AppendLine("\nThat was as white as snow\n");`<br>`            Console.WriteLine(sb01);`<br>`            Console.ReadKey();`<br>`        }`<br>`    }`<br>`}` |

### 4. StringBuilder to String

Convert the following StringBuilder object to a string and then print the string out: `StringBuilder sb01 = new StringBuilder("Doe a deer, a female deer");`

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Doe a deer, a female deer");
            string s01 = sb01.ToString();
            Console.WriteLine(s01);
            Console.ReadKey();
        }
    }
}
```

### 5. I have a StringBuilder object, which contains the value “ACD”. Insert the letter B after the A. Print the modified StringBuilder out.

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("ACD");
            sb01.Insert(1, "B");
            Console.WriteLine(sb01);
            Console.ReadKey();
        }
    }
}
```

### 6. I have a StringBuilder object sb01, which contains the phrase “Mary a little lamb”. Insert the string “had” after the word “Mary” in sb01 and then print sb01 out to the console.

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary a little lamb");
            sb01.Insert(4, " had");
            Console.WriteLine(sb01);
            Console.ReadKey();
        }
    }
}
```

### 7. Given a StringBuilder object sb01 with the value “Mary had a little lamb”, empty sb01 of its contents.

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary had little lamb");
            sb01.Clear();
            Console.WriteLine(sb01);
            Console.ReadKey();
        }
    }
}
```

### 8. Given a StringBuilder object sb01 with the value “Mary had a little lamb”. Remove the substring “had” from it.

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary had a little lamb");
            sb01.Remove(4, 4); // Starting at position 5
            Console.WriteLine(sb01);
            Console.ReadKey();
        }
    }
}
```

### 9. Rewrite the solution to the preceding code in a generic manner.

Solution: The StringBuilder class does not have the equivalent of a <string>.IndexOf method. So in order to determine the index of the sought for string in the target string, we have to convert the StringBuilder to a string first in order to use the IndexOf method of class String.

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary had a little lamb");
            String substring = "had";
            int substringIndex = sb01.ToString().IndexOf(substring);
            if (substringIndex >= 0)
                sb01.Remove(4, substring.Length);
            Console.WriteLine(sb01);
            Console.ReadKey();
        }
    }
}
```

### 10. StringBuilder to Char array

Given a StringBuilder object sb01 with the value “Mary had a little lamb”, copy the first 4 letters in it to the first 4 elements of a char[] named c1. Print c1 out.

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary had a little lamb");
            char[] c1 = new char[4];
            sb01.CopyTo(0, c1, 0, 4);
            Console.WriteLine(c1);
            Console.ReadKey();
        }
    }
}
```

### 11. String vs StringBuilder performance

We want to assess the performance of String vs StringBuilder.
To this end, write a program which does the following:

- 1. Creates an object sbTest of class StringBuilder. Using a for loop, the program appends the string "A" to it 25,000 times.
- 2. Using DateTime objects, measure how long it takes for the code to run and prints this time out to the console.
- 3. Creates a string sTest and appends the string "A" to it 25,000 times using a for loop.
- 4. Measures the running time as with the StringBuilder code and prints out the time out to the console.

Note the difference in times.
Next: increase the loop counter to 100,000 and note the difference in time again.

```csharp
using System;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            // Testing StringBuilder concatenation time
            Console.WriteLine("\nStart: Testing StringBuilder concatenation time");
            StringBuilder sbTest = new StringBuilder("A");
            DateTime dt01 = DateTime.Now;

            for (int i = 0; i < 50000; i++)
                sbTest.Append("A");

            DateTime dt02 = DateTime.Now;
            Console.WriteLine("End : Testing StringBuilder concatenation time");
            Console.WriteLine("Time taken = {0}", (dt02 - dt01));
            Console.WriteLine("Stringbuilder length = {0}", sbTest.Length);

            // to check what was done.
            Console.WriteLine("Press any key to test string concatenation time");
            Console.ReadKey();

            // Testing string concatenation time
            Console.WriteLine("\nStart: Testing string concatenation time");
            string sTest = "A";
            DateTime dt03 = DateTime.Now;
            for (int i = 0; i < 50000; i++)
                sTest += "A";

            DateTime dt04 = DateTime.Now;
            Console.WriteLine("End : Testing string concatenation time");
            Console.WriteLine("Time taken = {0}", (dt04 - dt03));
        }
    }
}
```
