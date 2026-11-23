To be more formal, big-O notation specifies an algorithm's run time as a function of its input size, also known as the *complexity* of the algorithm. It's not as complicated as it sounds. For example, an algorithm could take twice as long to process twice as many elements. Thus, if it takes 1 second to process 200 elements, it will take 2 seconds to process 400 elements, and 4 seconds to process 800 elements. Figure 4.3 shows this graphically. It is said that the complexity of such an algorithm is a linear function of its input size, because, graphically, it is represented by a straight line.

![](bbox=[0.09, 0.24, 0.66, 0.48])

FIGURE 4.3

Big-O notation summarizes the algorithm's linear performance like this: _O(n)_. The _O_ just means that you're using big-O notation, while the _n_ represents the input size. _O(n)_ specifies that the algorithm speed is a direct linear function of the input size.

Of course, not all algorithms have performance that is linear with respect to their input size. The following table summarizes the common complexities, in order of their performance from best to worst:

| ALGORITHM COMPLEXITY | BIG-O NOTATION | EXPLANATION | EXAMPLE ALGORITHMS |
|---|---|---|---|
| Constant | O(1) | The running time is independent of the input size. | Accessing a single element in an array. |
| Logarithmic | O(log n) | The running time is a function of the logarithm base 2 of the input size. | Finding an element in a sorted list using binary search. |
| Linear | O(n) | The running time is directly proportional to the input size. | Finding an element in an unsorted list. |
| Linear Logarithmic | O(n log n) | The running time is a function of the linear times the logarithmic function of the input size. | Merge sort. |