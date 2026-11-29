```
var plinqStart = DateTime.Now; // get time before method calls
var plinqMin = values.AsParallel().Min();
var plinqMax = values.AsParallel().Max();
var plinqAverage = values.AsParallel().Average();
var plinqEnd = DateTime.Now; // get time after method calls

// display results and total time in milliseconds
var plinqTime = plinqEnd.Subtract(plingStart).TotalMilliseconds;
DisplayResults(plingMin, plinqMax, plinqAverage, plinqTime);

// display time difference as a percentage
Console.WriteLine("PLINQ took " +
    $"{(100 - (plingTime / linqTime) * 100):P0}" +
    " less time than LINQ");
}

// displays results and total time in milliseconds
static void DisplayResults(
    int min, int max, double average, double time)
{
    Console.WriteLine($"Min: {min}\nMax: {max}\n" +
    $"Average: {average:F}\nTotal time in milliseconds: {time:F}");
}
```

Min, Max and Average with LINQ to Objects using a single core
Min: 1
Max: 999
Average: 499.96
Total time in milliseconds: 179.03

Min, Max and Average with PLINQ using multiple cores
Min: 1
Max: 999
Average: 499.96
Total time in milliseconds: 80.99

PLINQ took 55 % less time than LINQ

Min, Max and Average with LINQ to Objects using a single core
Min: 1
Max: 999
Average: 500.07
Total time in milliseconds: 152.13

Min, Max and Average with PLINQ using multiple cores
Min: 1
Max: 999
Average: 500.07
Total time in milliseconds: 89.05

PLINQ took 41 % less time than LINQ

Fig. 21.19 | Comparing performance of LINQ and PLINQ Min, Max and Average methods. (Part 2 of 2).