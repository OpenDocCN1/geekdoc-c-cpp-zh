```
```csharp
QueryStringLINQ.Program
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.IO;

namespace QueryStringLINQ
{
    class Program
    {
        static void Main(string[] args)
        {
            string sArray = "ABCDE99FP-174-12-89A";
            // Select only those characters that are numbers
            IEnumerable<char> stringQuery = from ch in sArray
                                            where Char.IsDigit(ch)
                                            select ch;

            // Execute the query
            foreach (char c in stringQuery)
                Console.Write(c + " ");

            // Call the Count method on the existing query.
            int count = stringQuery.Count();
            Console.WriteLine("Count = {0}", count);

            // Select all characters before the first '1'.
            IEnumerable<char> stringQuery2 = sArray.TakeWhile(c => c != '1');

            // Execute the second query
            foreach (char c in stringQuery2)
                Console.Write(c);

            Console.WriteLine();
            Console.WriteLine(System.Environment.NewLine + "Press any key to exit");
            Console.ReadKey();
        }
    }
}
```
```

Figure 4.24 Coding for the example project QueryStringLINQ.

H. The purpose of these two coding lines is to allow users to run this project in a Debugging mode.

Now you can run the project in Debugging mode by clicking Debug/Start Debugging menu item, and the running result of this project is:

```
```
9 9 7 4 1 2 8 9 Count = 8
ABCDE99FP
```
```

A complete C# Console project named QueryStringLINQ can be found from the folder DBProjects/Chapter 4 that is located at the accompanying ftp site (see Chapter 1).

Our first example is successful, and let's have a look at the second example.

# ## 4.4.2.2 Sort Lines of Structured Text by Any Field in Line

This example shows readers how to sort lines of structured text, such as comma-separated values, by any field in the line. The field may be dynamically specified at runtime. Assume that the fields in a sample text file scores.csv represent a student's ID number, followed by a series of four test scores.