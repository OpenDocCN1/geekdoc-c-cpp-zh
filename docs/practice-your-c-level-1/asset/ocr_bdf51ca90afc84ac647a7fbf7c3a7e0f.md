time of instantiation. Also, rewrite the output line in the foreach loop to use string interpolation. Also use using static to ensure that you avoid having to write Console.WriteLine in the code.

```
using System;
using static System.Console;
using System.Collections.Generic;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Dictionary<string, double> continents = new Dictionary<string, double>()
            {
                {"Europe", 1.018E8 },
                {"North America", 2.449E8 },
                {"Africa", 3.037E8 },
                {"Antarctica", 1.372E8 },
                {"Asia", 4.382E8 },
                {"Australia", 9.008E7 },
                {"South America", 1.78408E8 }
            };
            foreach (KeyValuePair<string, double> x in continents)
            {
                WriteLine($"{x.Key}: {x.Value} million square km.");
            }
        }
    }
}
```

21. Extend the solution to question 19 above by adding to it a SortedDictionary object named scotlands which should be directly initialized using the previously defined Dictionary object. Print out the contents of the SortedDictionary object to confirm that indeed the output has been sorted according to its keys.

Add the following code to the solution in question:

```
SortedDictionary<string, double> scotlands = new SortedDictionary<string, double>(continents);
foreach (KeyValuePair<string, double> x in scotlands)
{
    Console.WriteLine("{0}: {1} million square km.", x.Key, x.Value);
}
```

22. Write a program which, using a SortedDictionary, will print the continents out in ascending order of size. (Hint: use the size of the continents as the key.)

```
using System;
using static System.Console;
using System.Collections.Generic;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            SortedDictionary<double, string> continentsBySize = new SortedDictionary<double, string>();
            continentsBySize[1.018E8] = "Europe";
            continentsBySize[2.449E8] = "North America";
            continentsBySize[3.037E8] = "Africa";
            continentsBySize[4.382E8] = "Asia";
            continentsBySize[9.008E7] = "Australia";
            continentsBySize[1.78408E8] = "South America";
            continentsBySize[1.372E8] = "Antarctica";
            foreach (KeyValuePair<double, string> x in continentsBySize)
            {
                Console.WriteLine("{0,-14}: {1,12} million square km.", x.Value, x.Key);
            }
        }
    }
}
```