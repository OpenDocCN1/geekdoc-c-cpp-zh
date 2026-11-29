using the ForkJoin framework even if it may not be entirely easy to implement more sophisticated techniques.

# 7.5.1 PARALLEL PREFIX SUM

Consider this problem: given an array of n integers input, produce an array of n integers output, where output[i] is the sum of the first i elements of input. In other words, we are computing the sum of every prefix of the input array and returning all the results. This is called the prefix-sum problem. Figure 7.8 shows an example input and output. A Θ(n) sequential solution is trivial:

```
int[] prefix_sum(int[] input) {
    int[] output = new int[input.length];
    output[0] = input[0];
    for(int i=1; i < input.length; i++)
        output[i] = output[i-1] + input[i];
    return output;
}
```

It is not at all obvious that a good parallel algorithm—say, one with Θ(log n) span—exists. After all, it seems we need output[i-1] to compute output[i]. If so, the span will be Θ(n). Just as a parallel reduction uses a totally different algorithm than the straightforward sequential approach, there is also an efficient parallel algorithm for the prefix-sum problem. Like many clever data structures and algorithms, it is not something most people are likely to discover on their own, but it is a useful technique to know.

The algorithm works in two passes. We will call the first pass the “up” pass because it builds a binary tree from bottom to top. We first describe the resulting

![](bbox=[0.3, 0.64, 0.74, 0.76])

# FIGURE 7.8 Example input and output for computing a prefix sum. Notice the sum of the first five elements is 52.

6It is common to distinguish the inclusive sum (the first i elements) from the exclusive sum (the first i - 1 elements); we will assume inclusive sums are desired.