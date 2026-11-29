
To build this tree—and we do mean here to build the actual tree data structure because we need it in the second pass—we can use a straightforward fork-join computation:

- The overall goal is to produce the node for the range [0, n).
- To build the node for the range [x, y).
  - if x == y - 1 (or more generally y - x is below the sequential cutoff), produce a node holding input[x] (or more generally the sum of the range [x, y)) computed sequentially.
  - else recursively in parallel build the nodes for [x, (x + y)/2) and [(x + y)/2, y). Make these the left and right children of the result node. Add their answers together for the result node's sum.

In short, the result of the divide and conquer is a tree node, and the way we “combine results” is to use the two recursive results as the subtrees. So we build the tree “bottom-up,” creating larger subtrees as we return from each level of the recursion. Figure 7.9 shows an example of this bottom-up process, where each node stores the range it stores the sum for and the corresponding sum. The “fromleft” field is blank— we use it in the second pass.

Convince yourself this algorithm is $\Theta(n)$ work and $\Theta(\log n)$ span.

Now we are ready for the second pass called the “down” pass, where we use this tree to compute the prefix sum. The essential trick is that we process the tree from top to bottom, passing “down” as an argument the sum of the array indices to the left of the node. Figure 7.10 shows an example. Here are the details:

- The argument passed to the root is 0. This is because there are no numbers to the left of the range (0, n), so their sum is 0.
- The argument passed to a node’s left child is the same argument passed to the node. This is because the sum of the numbers to the left of the range [x, (x + y)/2) is the sum of the numbers to the left of the range [x, y).
- The argument passed to a node’s right child is the argument passed to the node plus the sum stored at the node’s left child. This is because the sum of the numbers to the left of the range [(x + y)/2, y) is the sum to the left of x plus the sum of the range [x, (x + y)/2). This is why we stored these sums in the up pass!

When we reach a leaf, we have exactly what we need: output[i] is input[i] plus the value passed down to leaf i. Convincing yourself this algorithm is correct will likely require working through Figure 7.10 in detail or creating your own short example while drawing the binary tree.

![](img/3a2b81c338fc85031426a5c50f88eb20_211_0.png)

![](img/3a2b81c338fc85031426a5c50f88eb20_211_1.png)

![](img/3a2b81c338fc85031426a5c50f88eb20_211_2.png)

![](img/3a2b81c338fc85031426a5c50f88eb20_211_3.png)

![](img/3a2b81c338fc85031426a5c50f88eb20_211_4.png)

## FIGURE 7.10

Example of the second pass of the parallel prefix-sum algorithm. Starting with the result of the first pass and a “fromleft” value at the root of 0, we proceed down the tree filling in fromleft fields in parallel, propagating the same fromleft value to the left-child and the fromleft value plus the left-child’s sum to the right child. At the leaves, the fromleft value plus the (1-element) sum is precisely the correct prefix-sum value. This pass is $\Theta(n)$ work and $\Theta(\log n)$ span.

This second pass is also amenable to a parallel fork-join computation. When we create a subproblem, we just need the value being passed down and the node it is being passed to. We just start with a value of 0 and the root of the tree. This pass, like the first one, is $\Theta(n)$ work and $\Theta(\log n)$ span. So the algorithm overall is $\Theta(n)$ work and $\Theta(\log n)$ span. It is asymptotically no more expensive than computing just the sum of the whole array! The parallel-prefix problem, surprisingly, has a solution with exponential parallelism!

Perhaps the prefix-sum problem is not particularly interesting. But just as our original sum-an-array problem exemplified the parallel-reducing pattern, the prefix-sum problem exemplifies the more general parallel-prefix pattern. Here are two other general problems that can be solved the same way as the prefix-sum problem (you can probably think of more):

- Let output[i] be the minimum (or maximum) of all elements to the left of i.
- Let output[i] be a count of how many elements to the left of i satisfy some property.

Moreover, many parallel algorithms for problems that are not “obviously parallel” use a parallel-prefix computation as a helper method. It seems to be “the trick” that comes up over and over again to make things parallel. Section 7.5.2 gives an example, developing an algorithm on top of parallel prefix sum. We will then use that algorithm to implement a parallel variant of quicksort.

## 7.5.2 PACK

This section develops a parallel algorithm for this problem: given an array input, produce an array output containing only those elements of input that satisfy some property, and in the same order they appear in input. For example, if the property is “greater than 10” and input is (17,4,6,8,11,5,13,19,0,24), then output is (17,11,13,19,24). Notice the length of output is unknown in advance but never longer than input. A $\Theta(n)$ sequential solution using our “greater than 10” example is as follows:

```
int greaterThanTen(int[] input) {
    int count = 0;
    for(int i=0; i < input.length; i++)
        if(input[i] > 10)
            count++;
    int[] output = new int[count];
    int index = 0;
    for(int i=0; i < input.length; i++)
        if(input[i] > 10)
            output[index++] = input[i];
    assert(index==count);
    return output;
}
```

Writing a generic version is really no more difficult; as in Section 7.3.5, it amounts to a judicious use of generics and higher-order programming. In general, let us call this pattern a *pack* operation, adding it to our patterns of maps, reduces, and prefixes. However, the term "pack" is not standard, nor is there a common term to the knowledge of the author. "Filter" is also descriptive, but underemphasizes that the order is preserved.

This problem looks difficult to solve with effective parallelism. Finding which elements should be part of the output is a trivial map operation, but knowing what output index to use for each element requires knowing how many elements to the left are also greater than 10. But that is exactly what a prefix computation can do!

We can describe an efficient parallel pack algorithm almost entirely in terms of helper methods using patterns we already know. For simplicity, we describe the algorithm in terms of three steps, each of which is \(\Theta(n)\) work and \(\Theta(\log n)\) span; in practice it is straightforward to do the first two steps together in one fork-join computation:

- Perform a parallel map to produce a bit vector where a 1 indicates the corresponding input element is greater than 10. So for [17,4,6,8,11,5,13,19,0,24], this step produces [1,0,0,0,1,0,1,1,0,1].
- Perform a parallel prefix sum on the bit vector produced in the previous step. Continuing our example produces [1,1,1,1,2,2,3,4,4,5].
- The array produced in the previous step provides the information that a final parallel map needs to produce the packed output array. In pseudocode, calling the result of step 1 bitvector and the result of step 2 bitsum, we have

```
int output_length = bitsum[bitsum.length-1];
int[] output = new int[output_length];
FORALL(int i=0; i < input.length; i++) {
  if(bitvector[i]==1)
    output[bitsum[i]-1] = input[i];
}
```

Note it is also possible to do step 3 using only bitsum and not bitvector, which would allow step 2 to do the prefix sum in place, updating the bitvector array. In either case, each iteration of the FORALL loop either does not write anything or writes to a different element of output than every other iteration.

Just as prefix sum was surprisingly useful for pack, pack turns out to be surprisingly useful for more important algorithms, including a parallel variant of quicksort.

## 7.5.3 PARALLEL QUICKSORT

Recall that sequential quicksort is an in-place sorting algorithm with \(O(n \log n)\) best-and expected-case running time. It works as follows:

- Pick a pivot element (\(O(1)\)).
- Partition the data into (\(O(n)\))
  - (a) elements less than the pivot
