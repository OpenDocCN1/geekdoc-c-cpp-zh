# C++

The C++ Standard converts the controlling expression to type **bool** and expresses the termination condition in terms of true and false. The final effect is the same as in C.

# Other Languages

In many other languages the model of a *for* loop involves a counter being incremented (or decremented) from a start value to an end value, while the model of a *while* loop (or whatever it is called) being something that iterates until some condition is met. There is considerable overlap between these two models (it is always possible to rewrite one form of loop in terms of the other). The differences between the two kinds of loop are purely conceptual ones, created by developer loop classification models. Loop classification is often based on deciding whether a loop has the attributes needed to be considered a *for loop* (e.g., the number of iterations being known before the first iteration starts), all other loops being classified as *while loops*. Early versions of Fortran performed the loop termination test at the end of the loop. This meant that loops always iterated at least once, even if the test was false on the first iteration.

# Coding Guidelines

Some coding guideline documents recommend that loop termination only occur when the condition expressed in the controlling expression becomes equal to zero. A number of benefits are claimed to accrue from adhering to this recommendation. These include, readers being able to quickly find out the conditions under which the loop terminates (by looking at the loops controlling expression, which might only be a benefit for one form of reading) and the desire not to jump across the control flow. It is always possible to transform source code into a form where loop termination is decided purely by the control expression. However, is there a worthwhile cost/benefit to requiring such usage? The following example illustrates a commonly seen need to terminate a loop early:

```
```c
1 #define SPECIAL_VAL 999
2 #define NUM_ELEMS 10
3
4 extern int glob[];
5 static int arr[NUM_ELEMS];
6
7 void f_1(void)
8 {
9   for (int loop = 0; loop < NUM_ELEMS; loop++)
10  {
11    /* ... */
12    if (glob < NUM_ELEMS/2)
13    {
14      glob++;
15      if (arr[loop] == SPECIAL_VAL)
16        break;
17    }
18    else
19    {
20      arr[loop] = glob;
21      /* ... */
22    }
23  }
24
25 void f_2(void)
26 {
27  for (int loop = 0; loop < NUM_ELEMS; loop++)
28  {
29    /* ... */
30    if (glob < NUM_ELEMS/2)
31    {
32      glob++;
33      if (arr[loop] == SPECIAL_VAL)
34        loop = NUM_ELEMS;
```
```