```
```csharp
{
class Program
{
    static void Main(string[] args)
    {
        DateTime birthday = new DateTime(1970, 1, 1); // For one born on 1st Jan. 1970
        DateTime currentDateTime = DateTime.Now;
        TimeSpan age = currentDateTime.Subtract(birthday);
        double ageInDays = age.TotalDays;
        Console.WriteLine("My age is {0} days", ageInDays);
        Console.ReadKey();
    }
}
}
```
```

+   13. Express your age in hours.

```
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime birthday = new DateTime(1970, 1, 1); // For one born on 1st Jan. 1970
            DateTime currentDateTime = DateTime.Now;
            TimeSpan age = currentDateTime.Subtract(birthday);
            double ageInHours = age.TotalHours;
            Console.WriteLine("My age is {0} hours", ageInHours);
            Console.ReadKey();
        }
    }
}
```
```

+   14. Calculate how many days there are to your next birthday.

```
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime birthday = new DateTime(1970, 1, 1); // E.g one born on 1st Jan. 1970
            DateTime nextBirthday = new DateTime(DateTime.Today.Year, birthday.Month, birthday.Day);
            // This is my birthday this year. Let us see whether it has passed or not
            TimeSpan timeToNextBirthday = nextBirthday.Subtract(DateTime.Today);
            int numberOfDays = timeToNextBirthday.Days;
            if (numberOfDays < 0)
            {
                nextBirthday = nextBirthday.AddYears(1);
                timeToNextBirthday = nextBirthday.Subtract(DateTime.Today);
                numberOfDays = timeToNextBirthday.Days;
            }
            Console.WriteLine("Number of days to next birthday is {0}", numberOfDays);
            Console.ReadKey();
        }
    }
}
```
```

+   15. Write a program that determines whether your birthdate is before, after or on March 15, 1985.