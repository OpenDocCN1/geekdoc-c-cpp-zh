```
int zz=10;
switch(zz)
{
    case 5:
    Console.WriteLine("zz is equal to 5");
    break; // means end of this particular block. You exit the case (& thus the switch block)
    // at break statements.
    case 6:
    case 7:
    Console.WriteLine("zz is equal to 6 or 7");
    // See that we can combine multiple cases in one block.
    break;
    case 8: case 9: case 10:
    Console.WriteLine("zz is equal to 8, 9 or 10");
    break;
    default:
    Console.WriteLine("Default covers anything not covered by a case!");
    break;
}
```

13. Have the user enter the first three letters of the month, then print out to the user how many days the month in question has. Implement this using a switch statement.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter the month for which you want to know the number of days: ");
            string month = Console.ReadLine();
            if (month.Length < 3)
            {
                Console.WriteLine("The length of the month should be at least 3 characters");
                Console.WriteLine("exiting....");
                return;
            }
            month = month.ToLower(); // For uniform processing
            month = month.Substring(0, 3); // 3-leftmost characters
            switch (month)
            {
                case "jan": case "mar": case "may": case "jul": case "aug": case "oct": case "dec":
                Console.WriteLine("This month has 31 days");
                break;
                case "apr": case "jun": case "sep": case "nov":
                Console.WriteLine("This month has 30 days");
                break;
                case "feb":
                Console.WriteLine("This month has 28 days");
                break;
                default:
                Console.WriteLine("Invalid month. Enter at least the first 3 letters of a month");
                break;
            }
            Console.ReadKey();
        }
    }
}
```

14. At our hotel, we have a reward card for frequent guests. There are three card levels, namely gold, silver and bronze, with bronze being the lowest level. The benefits of each of the levels is as follows: