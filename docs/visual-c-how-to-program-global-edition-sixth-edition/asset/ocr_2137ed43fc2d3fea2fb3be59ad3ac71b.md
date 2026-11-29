```
var filtered =
    from value in values // data source is values
    where value > 4
    select value;
```

can be written as

```
var filtered = values.Where(value => value > 4);
```

Figure 21.8 demonstrates simple functional programming techniques using a list of integers.

```
1 // Fig. 21.8: FunctionalProgramming.cs
2 // Functional programming with LINQ extension methods and lambdas.
3 using System;
4 using System.Collections.Generic;
5 using System.Linq;
6
7 namespace FilterMapReduce
8 {
9 class FunctionalProgramming
10 {
11 static void Main()
12 {
13 var values = new List<int> { 3, 10, 6, 1, 4, 8, 2, 5, 9, 7 };
14
15 Console.Write("Original values: ");
16 values.Display(); // call Display extension method
17
18 // display the Min, Max, Sum and Average
19 Console.WriteLine("\nMin: {0}", values.Min());
20 Console.WriteLine("Max: {0}", values.Max());
21 Console.WriteLine("Sum: {0}", values.Sum());
22 Console.WriteLine("Average: {0}", values.Average());
23
24 // sum of values via Aggregate
25 Console.WriteLine("\nSum via Aggregate method: " +
26 values.Aggregate(0, (x, y) => x + y));
27
28 // sum of squares of values via Aggregate
29 Console.WriteLine("Sum of squares via Aggregate method: " +
30 values.Aggregate(0, (x, y) => x + y * y));
31
32 // product of values via Aggregate
33 Console.WriteLine("Product via Aggregate method: " +
34 values.Aggregate(1, (x, y) => x * y));
35
36 // even values displayed in sorted order
37 Console.Write("\nEven values displayed in sorted order: ");
38 values.Where(value => value % 2 == 0) // find even integers
39 .OrderBy(value => value) // sort remaining values
40 .Display(); // show results
41 }
```