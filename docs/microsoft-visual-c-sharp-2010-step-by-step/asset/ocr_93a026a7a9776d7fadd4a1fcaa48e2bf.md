![](bbox=[0.203, 0.078, 0.555, 0.386])

+   16. Return to the Graph Demo window, and click Plot Graph again. Note the value for the CPU usage in the Windows Task Manager. Repeat this action several times to get an average value.

+   17. Close the Graph Demo window, and minimize the Windows Task Manager.

You now have a baseline for the time the application takes to perform its calculations. However, it is clear from the CPU usage displayed by the Windows Task Manager that the application is not making full use of the processing resources available. On a dual-core machine, it is using just over half of the CPU power, and on a quad-core machine it is employing a little over a quarter of the CPU. This phenomenon occurs because the application is single-threaded, and in a Windows application, a single thread can occupy only a single core on a multicore processor. To spread the load over all the available cores, you need to divide the application into tasks and arrange for each task to be executed by a separate thread running on a different core.

# Modify the GraphDemo application to use parallel threads

+   1. Return to the Visual Studio 2010, and display the GraphWindow.xaml.cs file in the Code and Text Editor window if it is not already open.

+   2. Examine the generateGraphData method.