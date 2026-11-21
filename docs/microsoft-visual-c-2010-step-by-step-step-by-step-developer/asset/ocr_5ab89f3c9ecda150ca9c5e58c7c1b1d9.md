The program runs and displays its approximation of PI, as shown in the following image. (It took just over 46 seconds on my computer, so be prepared to wait for a little while.) The time taken to calculate the result is also displayed. (You can ignore the results from the ParallelPI method because you have not written the code for this method yet.)

![](bbox=[0.2, 0.19, 0.77, 0.43])

> Note Apart from the timing, your results should be the same unless you have changed the NUM_POINTS, RADIUS, or SEED constants.

+   10. Close the console window, and return to Visual Studio.

In the SerialPI method, the code in the for loop that generates the points and calculates their distance from the origin is an obvious area that can parallelized. This is what you will do in the next exercise.

# Calculate PI by using parallel tasks

+   1. In Solution Explorer, double-click Program.cs to display the file in the Code and Text Editor window if it is not already open.

+   2. Locate the ParallelPI method. It contains exactly the same code as the initial version of the SerialPI method before you added the code to the try block to calculate PI.

+   3. In the try block, delete the comment and remove the return statement. Add the Parallel.For statement shown next in bold to the try block:

```
try
{
    Parallel.For (0, NUM_POINTS, (x) =>
    {
        int xCoord = random.Next(RADIUS);
        int yCoord = random.Next(RADIUS);
        double distanceFromOrigin = Math.Sqrt(xCoord * xCoord + yCoord * yCoord);
```