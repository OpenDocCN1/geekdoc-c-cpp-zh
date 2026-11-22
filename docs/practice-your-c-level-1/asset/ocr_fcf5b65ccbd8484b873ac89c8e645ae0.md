```
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            int dayOfYear = DateTime.Now.DayOfYear;
            Console.WriteLine("Today is day {0} of the year.", dayOfYear);
            Console.ReadKey();
        }
    }
}
```
```

+   6. What will the date & time be exactly one month from now? Hint: <DateTime>.AddMonths

```
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            DateTime oneMonthFromNow = currentDateTime.AddMonths(1);
            Console.WriteLine("The date and time one month from now is {0}", oneMonthFromNow);
            Console.ReadKey();
        }
    }
}
```
```

+   7. What was the date & time exactly 2 months ago?

```
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            DateTime twoMonthsAgo = currentDateTime.AddMonths(-2);
            Console.WriteLine("The date and time two months ago was: {0}", twoMonthsAgo);
            Console.ReadKey();
        }
    }
}
```
```

+   8. What will the date & time be exactly 1 year from now?

```
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
```
```