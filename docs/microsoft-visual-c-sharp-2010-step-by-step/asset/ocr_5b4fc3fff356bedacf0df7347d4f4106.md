> Note The application was run on a computer with 2 GB of memory and an Intel® Core 2 Duo Desktop Processor E6600 running at 2.40 GHz. Your times might vary if you are using a different processor or a different amount of memory. Additionally, you might notice that it seems to take longer initially to display the graph than the reported time. This is because of the time taken to initialize the data structures required to actually display the graph as part of the WritePixels method of the graphBitmap control rather than the time taken to calculate the data for the graph. Subsequent runs do not have this overhead.

![](bbox=[0.23, 0.24, 0.8, 0.48])

+   11. Click Plot Graph again, and take note of the time taken. Repeat this action several times to get an average value.

+   12. On the desktop, right-click an empty area of the taskbar, and then in the pop-up menu click Start Task Manager.

> Note Under Windows Vista, the command in the pop-up menu is called Task Manager.

+   13. In the Windows Task Manager, click the Performance tab.

+   14. Return to the Graph Demo window and then click Plot Graph.

+   15. In the Windows Task Manager, note the maximum value for the CPU usage while the graph is being generated. Your results will vary, but on a dual-core processor the CPU utilization will probably be somewhere around 50–55 percent, as shown in the following image. On a quad-core machine, the CPU utilization will likely be below 30 percent.