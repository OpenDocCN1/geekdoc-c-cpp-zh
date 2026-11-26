```
Inserting {10, 5, -1, 20} into the priority queue
Deleting 4 elements
Deleting topmost element -1
Deleting topmost element 5
Deleting topmost element 10
Deleting topmost element 20
```

# Analysis

Most of the code and all the values supplied to the priority queue in this example are intentionally the same as those in Listing 24.6. However, the output shows how the two queues behave differently. These elements in the priority queue are compared using the predicate `greater<int>` in Line 8. As a result of this predicate, the integer with the lowest magnitude is evaluated as greater than others and is therefore placed at the top position. So, the function `top()` used in Line 19 to displays the smallest integer number in the priority queue, and it is deleted soon after using by a `pop()` operation in Line 20. Thus, when elements are popped, this priority queue pops the integers in order of increasing magnitude.

# Summary

This lesson explained the use of the three key adaptive containers—the STL `stack`, `queue`, and `priority_queue` containers. These classes adapt sequential containers for their internal storage requirements, but via their member functions they present the behavioral characteristics that make stacks and queues so unique.

# Q&A

Q. Can an element in the middle of a stack be modified?

A. No, it cannot be modified because modification would contradict the purpose of a stack, which is supposed to be a last-in, first-out container.

Q. Can I iterate through all the elements of a queue?

A. A queue does not feature iterators, and elements in a queue can be accessed only at the ends by using the member methods `front()` and `back()`.

Q. Can STL algorithms work with adaptive containers?

A. STL algorithms work with iterators. Because neither the `stack` class nor the `queue` class supplies iterators that mark the ends of the ranges, the use of STL algorithms with these containers is not possible.

# Workshop

The Workshop provides quiz questions to help you solidify your understanding of the material covered and exercises to provide you with experience using what you've learned. Try to