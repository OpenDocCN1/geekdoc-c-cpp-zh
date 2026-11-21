```
{
    int xCoord = random.Next(RADIUS);
    int yCoord = random.Next(RADIUS);
    double distanceFromOrigin = Math.Sqrt(xCoord * xCoord + yCoord * yCoord);
    pointsList.Add(distanceFromOrigin);
    dodditionalProcessing();
}
});
```

This construct is the parallel analog of the code in the for loop in the SerialPI method. The body of the original for loop is wrapped in a lambda expression. Remember that each iteration of the loop is performed by using a task, and tasks can run in parallel. The degree of parallelism depends on the number of processor cores and other resources available on your computer.

+   4. Add the following code shown in bold to the try block, after the Parallel.For statement. This code is the same as the corresponding statements in the SerialPI method.

```
try
{
    Parallel.For (... 
    {
        ...
    });
    foreach (double datum in pointslist)
    {
        if (datum <= RADIUS)
        {
            numPointsInCircle++;
        }
    }
    double pi = 4.0 * numPointsInCircle / NUMPOINTS;
    return pi;
}
```

+   5. In the Main method near the end of the Program.cs file, uncomment the code that calls the ParallelPI method and the Console.WriteLine statement that displays the results.

+   6. On the Debug menu, select Start Without Debugging.

The program runs. The following image shows the typical output. (Your timings might be different. I was using a quad-core processor)

```
Microsoft Visual Studio Debug Console

SerialPI complete. Duration: 40969 ms
Points in parallel: 100000000. Points within circle: 7853722
Geometric approximation of PI calculated serially: 3.1414888

ParallelPI complete. Duration: 18727 ms
Points in parallel: 95249599. Points within circle: 5968861
Geometric approximation of PI calculated in parallel: 3.8035444

C:\Users\student\Documents\Microsoft Press\Visual C#\Chapter 24\CalculatePI -
MPI.exe (process 9688) exited with code 0.
Press any key to close this window . . .
```