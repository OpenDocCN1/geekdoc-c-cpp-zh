# Tracing Examples

Let's determine the output of the following segment of code:

```
int i, j;
for (i=0; i<4; i++)
    for (j=0; j<4; j++)
        printf("%d ", i);
```

When i is 0, we run the WHOLE inner for loop. Notice that when we run it, we print out the value of i (which is currently 0) multiple times. In particular, we print it four times, so our output begins:

0 0 0 0

Next, we set i to 1, and repeat the inner for loop again. We know that this for loop will simply output the value of i (which is now 1), four times. After this iteration for i, the output is

0 0 0 0 1 1 1 1

Naturally, when we repeat this process for i equals 2 and i equals 3, our final output will be:

0 0 0 0 1 1 1 1 2 2 2 2 3 3 3 3

How would this output change if the inner loop ran five times?

```
int i, j;
for (i=0; i<4; i++)
    for (j=0; j<5; j++)
        printf("%d ", i);
```

In a nutshell, each time we printed i, we would be printing it 5 times not 4, so we would have:

0 0 0 0 0 1 1 1 1 1 2 2 2 2 2 3 3 3 3 3

Now, consider the following segment of code:

```
int i, j;
for (i=0; i<4; i++)
    for (j=0; j<4; j++)
        printf("%d ", j);
```

This time, instead of printing out the value i, we will be printing out the value of j. Notice that each time through, j goes from 0 to 4, inclusive. In fact, the value of i doesn't matter at all with respect to what gets printed out. Instead, i only controls how many times the sequence 0 1 2 3 4 gets printed. Thus, the output of this code segment is:

0 1 2 3 4 0 1 2 3 4 0 1 2 3 4 0 1 2 3 4