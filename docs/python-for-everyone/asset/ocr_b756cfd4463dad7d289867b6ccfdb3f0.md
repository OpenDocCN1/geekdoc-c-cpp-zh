running Python 3.2 on the Linux operating system. On another computer the actual numbers will look different, but the relationship between the numbers will be the same.

The graph in Figure 1 shows a plot of the measurements. As you can see, when you double the size of the data set, it takes about four times as long to sort it.

![](bbox=[0.08, 0.16, 0.22, 0.26])

+   5. Approximately how many seconds would it take to sort a data set of 80,000 values?

+   6. Look at the graph in Figure 1. What mathematical shape does it resemble?

Practice It Now you can try these exercises at the end of the chapter: P12.2, P12.5.

# 12.3 Analyzing the Performance of the Selection Sort Algorithm

Let us count the number of operations that the program must carry out to sort a list with the selection sort algorithm. We don't actually know how many machine operations are generated for each Python instruction, or which of those instructions are more time-consuming than others, but we can make a simplification. We will simply count how often a list element is visited. Each visit requires about the same amount of work by other operations, such as incrementing indexes and comparing values.

Let n be the size of the list. First, we must find the smallest of n numbers. To achieve that, we must visit n list elements. Then we swap the elements, which takes two visits. (You may argue that there is a certain probability that we don't need to swap the values. That is true, and one can refine the computation to reflect that observation. As we will soon see, doing so would not affect the overall conclusion.) In the next step, we need to visit only n - 1 elements to find the minimum. In the following step, n - 2 elements are visited to find the minimum. The last step visits two elements to find the minimum. Each step requires two visits to swap the elements. Therefore, the total number of visits is

```
n + 2 + (n - 1) + 2 + ... + 2 = 2
= (2 + ... + (n - 1) + n) + (n - 1) . 2
= n(n + 1) / 2 - 1 + (n - 1) . 2
```

because

```
1 + 2 + ... + (n - 1) + n = n(n + 1) / 2
```

After multiplying out and collecting terms of n, we find that the number of visits is

```
1/2 n^2 + 5/2 n - 3
```

We obtain a quadratic equation in n. That explains why the graph of Figure 1 looks approximately like a parabola.

Now simplify the analysis further. When you plug in a large value for n (for example, 1,000 or 2,000), then 1/2 n^2 is 500,000 or 2,000,000. The lower term, 5/2 n - 3, doesn't