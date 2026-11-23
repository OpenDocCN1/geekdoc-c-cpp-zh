+   3. Run gprof on the log to produce results tables.

```
gprof ./my_program gmon.out > results.txt
```

+   4. Open results.txt in a text editor.

In the example output below, I have a profiled program that contains functions that call other functions, with some pointless loops to occupy time. The functions are called parent(), child(), grandchild(), and great_grandchild().

# The Flat Profile

The flat profile lists all the functions called in your program by the time spent in each, individually and cumulatively.

![](bbox=[0.283, 0.47, 0.833, 0.755])

Figure 5.1. We can see that great_grandchild() is by far our most expensive function with 91% of program time spent in it, and it was only called once.