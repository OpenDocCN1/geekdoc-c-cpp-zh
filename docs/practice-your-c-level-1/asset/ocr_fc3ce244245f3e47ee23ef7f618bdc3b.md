```
class Program
{
    static void Main(string[] args)
    {
        TimeZone tz = TimeZone.CurrentTimeZone;
        bool indST = tz.IsDaylightSavingTime(DateTime.Now);
        if (indST == true) Console.WriteLine("Yes we are currently in DST");
        else Console.WriteLine("We are not in DST");
    }
}
```

22. What is the Daylight Savings Time timezone name for the timezone that you are currently in? If your timezone doesn't support the concept of Daylight Savings Time, print this fact out.

```
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            TimeZone myTimeZone = TimeZone.CurrentTimeZone;
            string DSTName = myTimeZone.DaylightName;
            if (DSTName.Equals("") == false)
                Console.WriteLine("The DST Name of my current timezone = {0}", DSTName);
            else Console.WriteLine("This timezone doesn't have daylight savings time");
            Console.ReadKey();
        }
    }
}
```

# Date/Time Formatting

23. In utilizing composite formatting so far in our exercises you have used {<index>} to print out the desired data. Explain the components of the following composite formatting template. {<index>[,<:-/><fieldwidth>][:formatString]}

{<index>[,<:-/><fieldwidth>][:formatString]}
index is the position of the argument in the argument list to the formatting string.
,<:-/>\<fieldwidth> is an optional argument which indicates by the +/- whether the argument is to be left(-) aligned or right aligned (no sign required). fieldwidth indicates the width of the field in which the value in question is.
:formatString is an optional argument indicating the field type specific formatting that you want applied to this argument. For example, numbers can be displayed as currency, hexadecimal or decimal place specific. Another set of examples are the different format options possible for the different components of a date.
Note that the braces ({ and }) in the formatting template are not part of the formatting string and are only there to demarcate the different components of a composite formatting string for the purposes of this explanation.

24. I have the following DateTime object: DateTime dt01 = new DateTime(2015, 2, 1, 17, 6, 4, 512); Write a program to output all of the different ways in which each of the components of this object can be written with the custom DateTime format specifiers.

```
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime dt01 = new DateTime(2015, 2, 1, 17, 6, 4, 512);
```