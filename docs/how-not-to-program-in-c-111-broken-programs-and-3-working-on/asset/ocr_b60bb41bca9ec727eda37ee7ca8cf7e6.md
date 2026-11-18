# Program 67: Let's Play "Hide the Problem"

The following program dumps core with a floating-point divide error on UNIX. This is puzzling because we do no floating-point operations.

In order to find the problem, we've put in a few printf statements and discovered that it's happening somewhere before the function call. We can tell this because we never see the "starting" message.

```
```c
1 /**********************************************************************
2  * Compute a simple average. Because this
3  * takes a long time (?) we output some
4  * chatter as we progress through the system.
5  ***********************************************************************/
6 #include <stdio.h>
7
8 /**********************************************************************
9  * average -- Compute the average given the
10  *     total of the series and the number
11  *     of items in the series.
12  *
13  * Returns:
14  *
15  *     The average.
16 ***********************************************************************/
17 int average(
18     const int total,// The total of the series
19     const int count // The number of items
20 )
21 {
22     return (total/count);
23 }
24
25 int main()
26 {
27     int ave; // Average of the number
28
29     printf("Starting...");
30     ave = average(32, 0);
31     printf("...done\n");
32     printf("The answer is %d\n", ave);
```
```