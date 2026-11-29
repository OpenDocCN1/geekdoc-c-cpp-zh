being passed to. We just start with a value of 0 and the root of the tree. This pass, like the first one, is $\Theta(n)$ work and $\Theta(\log n)$ span. So the algorithm overall is $\Theta(n)$ work and $\Theta(\log n)$ span. It is asymptotically no more expensive than computing just the sum of the whole array! The parallel-prefix problem, surprisingly, has a solution with exponential parallelism!

Perhaps the prefix-sum problem is not particularly interesting. But just as our original sum-an-array problem exemplified the parallel-reducing pattern, the prefix-sum problem exemplifies the more general parallel-prefix pattern. Here are two other general problems that can be solved the same way as the prefix-sum problem (you can probably think of more):

+   - Let output[i] be the minimum (or maximum) of all elements to the left of i.
+   - Let output[i] be a count of how many elements to the left of i satisfy some property.

Moreover, many parallel algorithms for problems that are not “obviously parallel” use a parallel-prefix computation as a helper method. It seems to be “the trick” that comes up over and over again to make things parallel. Section 7.5.2 gives an example, developing an algorithm on top of parallel prefix sum. We will then use that algorithm to implement a parallel variant of quicksort.

# 7.5.2 PACK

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

Writing a generic version is really no more difficult; as in Section 7.3.5, it amounts to a judicious use of generics and higher-order programming. In general, let us call this pattern a *pack* operation, adding it to our patterns of maps, reduces, and