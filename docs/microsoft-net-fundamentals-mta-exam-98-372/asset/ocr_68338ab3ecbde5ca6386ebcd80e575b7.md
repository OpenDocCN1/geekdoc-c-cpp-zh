# Using Collection Classes

The .NET Framework collection types provide data structures to store and manipulate a collection of items. These collection classes are defined as part of the System.Collections or System.Collections.Generic namespace.

The .NET Framework class libraries provide a variety of collection types as part of the System.Collections namespace. Some of these classes are ArrayList, Queue, Stack, and Hashtable. To make sure you choose the right collection type for your needs, it is important to understand the usage patterns that are expected from your collection. For example, some collections provide faster removal and insertions while some are designed for faster lookups.

# WORK WITH ARRAYLIST

# GET READY. To learn how to work with ArrayList, perform the following steps:

+   1. Add a new C# Console Application project to the Lesson02 solution. Name the project as UsingArrayList.

+   2. Replace the code in the Program file with the following code:

```
using System;
using System.Collections;
namespace UsingArrayList
{
    class Program
    {
        static void Main(string[] args)
        {
            ArrayList list = new ArrayList();
            list.Add("Monday");
            list.Add("Tuesday");
            list.Add("Wednesday");
            list.Add("Thursday");
            list.Add("Friday");
            list.Add("Saturday");
            list.Add("Sunday");
            Console.WriteLine("Original list:");
            foreach (var item in list)
            {
                Console.WriteLine(item);
            }
            list.Sort();
            Console.WriteLine("\nSorted list:");
            foreach (var item in list)
            {
                Console.WriteLine(item);
            }
            Console.WriteLine("\nItem Count: {0}", list.Count);
        }
    }
}
```

+   3. Run the project. A console window displays the output as shown in Figure 2-6.