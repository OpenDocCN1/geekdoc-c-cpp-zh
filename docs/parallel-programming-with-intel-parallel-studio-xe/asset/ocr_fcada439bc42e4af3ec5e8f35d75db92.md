![](bbox=[0.15, 0.11, 0.75, 0.44])

FIGURE B-15: Revealing the offending code responsible for the P1 problem

![](bbox=[0.15, 0.49, 0.68, 0.76])

FIGURE B-16: Revealing the offending code responsible for the P2 problem

The memory leak problems are similarly caused by continuously reserving space within the heap space without freeing up any of it. Again, eventually all the heap space will be used up and the application will fail. This is clearly shown for problem P6 by the code snippet shown in Figure 8-17.