You can calculate d as the square root of ((x * x) + (y * y)). If d is less than or equal to r, the radius of the circle, then the coordinates (x, y) specify a point within the circle, as shown in the following diagram:

![](bbox=[0.156, 0.153, 0.498, 0.436])

You can simplify matters further by generating only coordinates that lie in the upper right quadrant of the graph so that you only have to generate pairs of random numbers between 0 and r. This is the approach you will take in the exercises.

> **Note** The exercises in this chapter are intended to run on a computer with a multicore processor. If you have only a single-core CPU, you will not observe the same effects. Also, you should not start any additional programs or services between exercises because these might affect the results you see.

# Calculate Pi by using a single thread

+   1. Start Microsoft Visual Studio 2010 if it is not already running.
+   2. Open the CalculatePI solution, located in the \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 28\\CalculatePI folder in your Documents folder.
+   3. In Solution Explorer, double-click Program.cs to display the file in the Code and Text Editor window.

This is a console application. The skeleton structure of the application has already been created for you.