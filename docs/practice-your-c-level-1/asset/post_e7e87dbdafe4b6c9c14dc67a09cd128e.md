
Note: A single character, for example x is referred to in code as 'x', whereas a string of that same single character x is referred to in code as "x".

- 23. Write a program which converts the string "Xavier" to an array of type char. Loop through the resulting char array and write out each character one after the other.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char[] Carray01;
            string s01 = "Xavier";
            carray01 = s01.ToCharArray();
            for (int j = 0; j < carray01.Length; j++)
            Console.Write(carray01[j]);
            Console.ReadKey();
        }
    }
}
```

- 24. I have the following string: s1="Xavier". Copy the 2nd character in s1 to the char variable c01 and print c01 out to the console.
(This exercise shows how to access a string as if it is an array of char)

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char c01;
            string s01 = "Xavier";
            c01 = s01[1]; // The 2nd character.
            // Accessing a string as if it is an array of char.
            Console.WriteLine(c01);
            Console.ReadKey();
        }
    }
}
```

- 25. I have a string variable which contains the following: "Hello how are you?" Write a program which reverses this string and print out the result.
Hint: One way in which this can be done is to first convert the string to an array of char. Then loop through the array of char backwards, adding each character to the new string that represents the reversed string (you add a char to a string by first converting the char to a string using the ToString method of char). Another way is to use the Array.Reverse method.

### Solution #1

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string original = "Hello how are you?";
            string reversed = null;
            char[] cArray01 = original.ToCharArray();
            for (int index = cArray01.Length - 1; index >= 0; index--)
            {
                reversed += cArray01[index].ToString();
                Console.WriteLine(reversed);
                Console.ReadKey();
            }
        }
    }
}
```
//The above solution can be written more efficiently, but this suffices.

### Solution #2

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string original = "Hello how are you?";
            string reversed = null;
            char[] cArray01 = original.ToCharArray();
            Array.Reverse(cArray01);
            reversed = new string(cArray01);
            Console.WriteLine(reversed);
            Console.ReadKey();
        }
    }
}
```

- 26. Write a program to do the following: Have the user enter a string and then, loop through the string, indicating for each character therein what type of character it is, whether a number, letter, punctuation, white space or separator character. For any other type of character simply indicate that it is an unspecified character. Write the output as follows: <index# (starting from 1)>.<character><character type>

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter the string you want analyzed: ");
            string s01 = Console.ReadLine();
            if (s01.Length < 1)
            {
                Console.WriteLine("Nothing entered. Bye bye.");
                Console.ReadKey();
                return;
            }
            for (int index = 0; index < s01.Length; index++)
            {
                if (Char.IsLetter(s01, index))
                    Console.WriteLine("{0}. {1} is a letter", index + 1, s01[index]);
                else if (Char.IsNumber(s01, index))
                    Console.WriteLine("{0}. {1} is a number", index + 1, s01[index]);
                else if (Char.IsPunctuation(s01, index))
                    Console.WriteLine("{0}. {1} is punctuation", index + 1, s01[index]);
                else if (Char.IsWhiteSpace(s01, index))
                    Console.WriteLine("{0}. {1} is white space", index + 1, s01[index]);
                else if (Char.IsSeparator(s01, index))
                    Console.WriteLine("{0}. {1} is a separator", index + 1, s01[index]);
                else
                    Console.WriteLine("{0}. {1} is unspecified", index + 1, s01[index]);
                Console.ReadKey();
            }
        }
    }
}
```

- 27. We have the following string: >>>>>How are you<<<<<< Using the Trim method of class String, erase the extraneous characters bounding the phrase "How are you". Print the trimmed string out.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string s1 = ">>>>>how are you<<<<<<";
            char[] chaff = { '>', '<' };
            string s2 = s1.Trim(chaff);
            Console.WriteLine(s2);
            Console.ReadKey();
        }
    }
}
```

The reader is urged to work through Chapter 33 Character Encoding in order to get an even deeper understanding of characters and their interaction with the char type in C#.

## Chapter 12. Date/Time Handling & Measurement

An important part of any computer language is the ability to determine and measure time, including determination of the current date and time (and sub-elements thereof such as year, month, day, hour, minute, second), past or future dates and times, timezones, measurement of date and time differences, as well as the formatting of date/time output.

This chapter presents exercises on each of these topics. Also, introductory exercises on the measurement of the running time of code segments are presented.

Key classes utilized in this chapter include: DateTime, TimeSpan, TimeZone and Stopwatch.

- 1. Write a program which prints out the current date & time in the default format.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            Console.WriteLine("The current date & time is {0}", currentDateTime);
            Console.ReadKey();
        }
    }
}
```

- 2. Write a program which prints out the current UTC date & time in the default format.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTimeUTC = DateTime.UtcNow;
            Console.WriteLine("The current date & time in UTC is {0}", currentDateTimeUTC);
            Console.ReadKey();
        }
    }
}
```

- 3. Write a program which:
1. determines and prints out the difference in hours and minutes between your current time zone and UTC.
2. states whether your current time zone is UTC, behind UTC or ahead of UTC.
Hint: use the DateTime.Subtract method which returns a TimeSpan object.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            DateTime currentDateTimeUTC = DateTime.UtcNow;
            // Now we've gotten those 2 values, now find the difference
            TimeSpan timeDiff = currentDateTime.Subtract(currentDateTimeUTC);
            Console.WriteLine("The difference in time is {0} hrs {1} mins", timeDiff.Hours,
                timeDiff.Minutes);
            // Alright we want to state whether we are behind or ahead of UTC
            // this can be easily determined by noting the sign of the returned TimeSpan
            if ((Math.Sign(timeDiff.Hours) == -1) || (Math.Sign(timeDiff.Minutes) == -1))
            {
                Console.WriteLine("My current timezone is behind UTC");
            }
            else if (((timeDiff.Hours) == 0) && (timeDiff.Minutes == 0))
            {
                Console.WriteLine("My current timezone is UTC");
            }
            else
            {
                Console.WriteLine("My current timezone is ahead of UTC");
            }
            Console.ReadKey();
        }
    }
}
```

- 4. Printing the components of a DateTime object

Determine the current date and time and then print out the following components thereof: year, month, day, day of week, hour, minute, second, milliseconds.

```
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;

            int currentYear = currentDateTime.Year;
            int currentMonth = currentDateTime.Month;
            int currentDay = currentDateTime.Day;
            string currentDayOfWeek = currentDateTime.DayOfWeek.ToString();
            int currentHour = currentDateTime.Hour;
            int currentMinute = currentDateTime.Minute;
            int currentSec = currentDateTime.Second;
            int currentMilliseconds = currentDateTime.Millisecond;

            Console.WriteLine("The year is {0}", currentYear);
            Console.WriteLine("The month is {0}", currentMonth);
            Console.WriteLine("The day is {0}", currentDay);
            Console.WriteLine("The day of the week is {0}", currentDayOfWeek);
            Console.WriteLine("The hour is {0}", currentHour);
            Console.WriteLine("The minutes are {0}", currentMinute);
            Console.WriteLine("The seconds are {0}", currentSec);
            Console.WriteLine("The milliseconds are {0}", currentMilliseconds);
            Console.ReadKey();
        }
    }
}
```

- 5. Determine the current date and print out which day of the year it is.
