which is required if we want to actually be able to see what is going on. The `Thread.sleep(millis:Long)` method causes the current execution to pause for the specified number of milliseconds. The number 20 was chosen to give 50 updates every second. This is slow enough you can see what is going on, but fast enough that you can sort a decent number of elements in a reasonable amount of time. We will talk much more about threads in chapter 21.

Now all that remains is to add some calls to `renderSort` in the sort algorithms. Putting them into the inner loop works best. For `minSort` you need to pass `i` and `min` as the marker values. The others do not need to draw the markers.

# 13.1.6 Order Analysis

We said previously that the sorts presented above are not the most efficient sorts. These sorts are presented first because they are fairly simple and straightforward. However, it is a reasonable question to ask how “fast” they really are. This is a challenging question to answer because speed can depend on many different things including the computer you are running on and exactly what you are sorting. To address this, algorithms are generally described in terms of their “order” in a particular operation. The order is a rough functional description of how the number of operations scales with the size of the input. We will talk in more detail about order in section 24.3. For now we will use the term fairly loosely.

So the idea of order analysis is to pick one or more operations that are particularly important to the algorithm and try to find a function that models how the number of those operations changes with the size of the input. In the case of sorts, there are two operations that are particularly significant, comparisons and assignments. Most of the time we worry about comparisons and for the code we have written here, that is appropriate.

So how many comparisons does the full `bubbleSort` do on an `Array` with `n` elements? The first pass through the loop does `n – 1` comparisons. The second pass does `n – 2`. The third does `n – 3` and so on. In math terms we can write the number of comparisons in this way:

C = \sum_{i=1}^{n-1} i = \frac{n(n-1)}{2} = \frac{1}{2}n^2 - \frac{1}{2}n.

This gives the exact number of comparisons between elements that will be done. It happens to be exactly the same for the selection sort. We typically refer to this as O(n^2). For order analysis we generally ignore coefficients and everything except the highest power. This does not provide a perfect picture of performance, but it works very well in general, especially when you talk about larger inputs.

The most important thing to note about an O(n^2) algorithm is that if you double the number of elements, there will be four times as many comparisons done. As a result, you can generally expect the sort to take four times longer on twice as much stuff. The nature of the scaling is just what we often care about the most. Different computers might be faster or slower, but just knowing this scaling and a runtime for a problem of a certain size gives you a good feel for what the runtime will be if you change the size of the problem.2

The number of comparisons in the selection sort and the bubble sort depends only on the size of the data set being sorted. It does not depend on the nature of the data. This is not the case for the flagged bubble sort or the insertion sort. These sorts can do very different numbers of comparisons depending on the data that is given to them. For example, if you