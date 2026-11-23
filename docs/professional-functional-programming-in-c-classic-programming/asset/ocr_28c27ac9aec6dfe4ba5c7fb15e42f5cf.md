Of course, this approach makes tail recursion impossible because each return value has to be handled separately right after it has been returned. Theoretically it would be possible for the C# compiler to unravel all this and convert it into a single working iterator, but there is no support for this.

As a final note on the topic of the PointSequence implementation, it is possible to create such a sequence using ranges (either those described in Chapter 13, or even the ones returned by Enumerable.Range) and Functional.Map or the Select method of LINQ. The discussion here isn't meant to be exhaustive — as always, there are many ways of doing the same thing.

Returning to the CalcArea implementation, the second function used there is CalcPoint. Here it is:

```
private static PointResult CalcPoint(Point point, CalcInfo calcInfo) {
    var iterations = Iterator(calcInfo.XStart + point.X * calcInfo.XStep,
        calcInfo.YStart + point.Y * calcInfo.YStep);
    return new PointResult(point, ColorFromIterations(iterations));
}
```

This function is simple. It uses the Iterator function to calculate the mathematical result for the given point, then calls ColorFromIterations to map the result to a color, and returns a nicely packaged block of result information in a PointResult instance.

Iterator is the final interesting function in this class:

```
private static int Iterator(double x, double y) {
    double tx = 0, ty = 0;
    int iteration = 0;
    while ((tx * tx + ty * ty) < (2 * 2) &&
        iteration < MAX_ITERATION) {
        double ttx = tx * tx - ty * ty + x;
        ty = 2 * tx * ty + y;
        tx = ttx;
        iteration++;
    }
    return iteration;
}
```

You will recognize this piece of code from the initial example; it corresponds exactly to the inner loop used there. In the refactoring efforts in this project, the choice was made to stop at this point and leave the per-point calculation in its original format. That means that the loop in this function is the smallest element that can be parallelized (in the sense that several loops, for different x and y values, can run in parallel, not different iterations of the same loop). This is a conscious decision because with parallelization it is not just important to achieve the largest possible number of chunks. It is also important to keep the size of each chunk to a certain minimum because at some point the overhead through generation and management of a huge number of chunks of work can grow too large if the work done in each chunk is comparatively insignificant. Finally, even if the decision hadn't been made to define one pixel as the smallest unit to consider for parallelization, I would have noticed next that in the iteration itself, each run depends on the previous run — it's not called an iteration for nothing!