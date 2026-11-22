```
Hint: DateTime.Compare
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 DateTime birthday = new DateTime(1970, 1, 1, 0, 0, 0); // birthday = 1st Jan. 1970
 DateTime otherDate = new DateTime(1985, 3, 15, 0, 0, 0); // March 15th 1985
 int earlier = DateTime.Compare(birthday, otherDate);
 if (earlier == -1) Console.WriteLine("My birthday is earlier than March 15, 1985");
 else if (earlier == 1) Console.WriteLine("My birthday is later than March 15, 1985");
 else Console.WriteLine("My birthday is actually March 15, 1985");
 Console.ReadKey();
 }
 }
}
```

16. How many days were there in the month of February 2008?

```
Hint: static method DateTime.DaysInMonth
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 int daysInFeb2008 = DateTime.DaysInMonth(2008, 2);
 Console.WriteLine("The number of days in Feb 2008 = {0} days", daysInFeb2008);
 Console.ReadKey();
 }
 }
}
```

17. Write a program which determines whether the year 2032 is a leap year. If it is, state so, otherwise state that it is not a leap year.

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 bool is2032LeapYear = DateTime.IsLeapYear(2032);
 if (is2032LeapYear == true)
 Console.WriteLine("2032 is indeed a leap year");
 else
 Console.WriteLine("2032 is not a leap year");
 Console.ReadKey();
 }
 }
}
```

18. Print out the latest possible date that can be represented in C#.

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
```