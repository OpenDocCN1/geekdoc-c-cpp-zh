
## 7. Examine the code for the generateGraphData method:

```csharp
private void generateGraphData(byte[] data)
{
    int a = pixelWidth / 2;
    int b = a * a;
    int c = pixelHeight / 2;

    for (int x = 0; x < a; x++)
    {
        int s = x * x;
        double p = Math.Sqrt(b - s);
        for (double i = -p; i < p; i += 3)
        {
            double r = Math.Sqrt(s + i * i) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = i / 3 + (q * c);
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

This method performs a series of calculations to plot the points for a rather complex graph. (The actual calculation is unimportant—it just generates a graph that looks attractive.) As it calculates each point, it calls the plotXY method to set the appropriate bytes in the data array that correspond to these points. The points for the graph are reflected across the X axis, so the plotXY method is called twice for each calculation: once for the positive value of the X coordinate, and once for the negative value.

## 8. Examine the plotXY method:

```csharp
private void plotXY(byte[] data, int x, int y)
{
    data[x + y * pixelWidth] = 0xFF;
}
```

This is a simple method that sets the appropriate byte in the data array that corresponds to X and Y coordinates passed in as parameters. The value 0xFF indicates that the corresponding pixel should be set to white when the graph is rendered. Any pixels left unset are displayed as black.

- 9. On the Debug menu, click Start Without Debugging to build and run the application.

- 10. When the Graph Demo window appears, click Plot Graph, and wait.

Please be patient. The application takes several seconds to generate and display the graph. The following image shows the graph. Note the value in the Duration (ms) label in the following figure. In this case, the application took 4478 milliseconds (ms) to plot the graph.

> Note The application was run on a computer with 2 GB of memory and an Intel® Core 2 Duo Desktop Processor E6600 running at 2.40 GHz. Your times might vary if you are using a different processor or a different amount of memory. Additionally, you might notice that it seems to take longer initially to display the graph than the reported time. This is because of the time taken to initialize the data structures required to actually display the graph as part of the WritePixels method of the graphBitmap control rather than the time taken to calculate the data for the graph. Subsequent runs do not have this overhead.

![](img/463ad6792591f4a313df4fe3bda5f9d3_643_0.png)

- 11. Click Plot Graph again, and take note of the time taken. Repeat this action several times to get an average value.

- 12. On the desktop, right-click an empty area of the taskbar, and then in the pop-up menu click Start Task Manager.

> Note Under Windows Vista, the command in the pop-up menu is called Task Manager.

- 13. In the Windows Task Manager, click the Performance tab.

- 14. Return to the Graph Demo window and then click Plot Graph.

- 15. In the Windows Task Manager, note the maximum value for the CPU usage while the graph is being generated. Your results will vary, but on a dual-core processor the CPU utilization will probably be somewhere around 50–55 percent, as shown in the following image. On a quad-core machine, the CPU utilization will likely be below 30 percent.

![](img/463ad6792591f4a313df4fe3bda5f9d3_644_0.png)

- 16. Return to the Graph Demo window, and click Plot Graph again. Note the value for the CPU usage in the Windows Task Manager. Repeat this action several times to get an average value.

- 17. Close the Graph Demo window, and minimize the Windows Task Manager.

You now have a baseline for the time the application takes to perform its calculations. However, it is clear from the CPU usage displayed by the Windows Task Manager that the application is not making full use of the processing resources available. On a dual-core machine, it is using just over half of the CPU power, and on a quad-core machine it is employing a little over a quarter of the CPU. This phenomenon occurs because the application is single-threaded, and in a Windows application, a single thread can occupy only a single core on a multicore processor. To spread the load over all the available cores, you need to divide the application into tasks and arrange for each task to be executed by a separate thread running on a different core.

## Modify the GraphDemo application to use parallel threads

- 1. Return to the Visual Studio 2010, and display the GraphWindow.xaml.cs file in the Code and Text Editor window if it is not already open.

- 2. Examine the generateGraphData method.

If you think about it carefully, the purpose of this method is to populate the items in the data array. It iterates through the array by using the outer for loop based on the x loop control variable, highlighted in bold here:

```csharp
private void generateGraphData(byte[] data)
{
    int a = pixelWidth / 2;
    int b = a * a;
    int c = pixelHeight / 2;

    for (int x = 0; x < a; x++)
    {
        int s = x * x;
        double p = Math.Sqrt(b - s);
        for (double i = -p; i < p; i += 3)
        {
            double r = Math.Sqrt(s + i * i) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = i / 3 + (q * c);
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

The calculation performed by one iteration of this loop is independent of the calculations performed by the other iterations. Therefore, it makes sense to partition the work performed by this loop and run different iterations on a separate processor.

- 3. Modify the definition of the generateGraphData method to take two additional int parameters called partitionStart and partitionEnd, as shown in bold here:

```csharp
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd)
{
    ...
}
```

- 4. In the generateGraphData method, change the outer for loop to iterate between the values of partitionStart and partitionEnd, as shown in bold here:

```csharp
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd)
{
    ...
    for (int x = partitionStart; x < partitionEnd; x++)
    {
        ...
    }
}
```

- 5. In the Code and Text Editor window, add the following using statement to the list at the top of the GraphWindow.xaml.cs file:

```csharp
using System.Threading.Tasks;
```

- 6. In the plotButton_Click method, comment out the statement that calls the generateGraphData method and add the statement shown next in bold that creates a Task object by using the default TaskFactory object and starts it running:

```csharp
...
Stopwatch watch = Stopwatch.StartNew();
// generateGraphData(data);
Task first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 4));
...
```

The task runs the code specified by the lambda expression. The values for the partitionStart and partitionEnd parameters indicate that the Task object calculates the data for the first half of the graph. (The data for the complete graph consists of points plotted for the values between 0 and pixelWidth / 2)

- 7. Add another statement that creates and runs a second Task object on another thread, as shown in bold here:

```csharp
...
Task first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 4));
Task second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4, pixelWidth / 2));
...
```

This Task object invokes the generateGraph method and calculates the data for the values between pixelWidth / 4 and pixelWidth / 2.

- 8. Add the following statement that waits for both Task objects to complete their work before continuing:

```csharp
Task.WaitAll(first, second);
```

- 9. On the Debug menu, click Start Without Debugging to build and run the application.

- 10. Display the Windows Task Manager, and click the Performance tab if it is not currently displayed.

- 11. Return to the Graph Demo window, and click Plot Graph. In the Windows Task Manager, note the maximum value for the CPU usage while the graph is being generated. When the graph appears in the Graph Demo window, record the time taken to generate the graph. Repeat this action several times to get an average value.

- 12. Close the Graph Demo window, and minimize the Windows Task Manager.

This time you should see that the application runs significantly quicker than previously. On my computer, the time dropped to 2682 milliseconds—a reduction in time of about 40 percent. Additionally, you should see that the application uses more cores of
