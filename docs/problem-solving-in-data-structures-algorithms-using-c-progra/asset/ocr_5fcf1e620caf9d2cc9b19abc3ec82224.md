then dequeue size- 1 elements from the queue and again enqueue to the same queue. At last, dequeue the next element and return it. Push operation is O(1) and Pop operation is O(n)

Solution 3: In the above solutions the push is efficient and pop is un efficient can we make pop efficient O(1) and push infficient O(n)
Push : enqueue new elements to queue2. Then enqueue all the elements of queue 1 to queue 2. Then switch names of queue1 and queue 2.
Pop: dequeue from queue1
Push operation is O(n) and Pop operation is O(1)

# Reverse a stack

Reverse a stack using a queue
Solution:
a) Pop all the elements of stack and enqueue them into a queue.
b) Then dequeue all the elements of the queue into stack
c) We have the elements of the stack reversed.

# Reverse a queue

Reverse a queue using a stack
Solution:
a) Dequeue all the elements of the queue into stack
b) Then pop all the elements of stack and enqueue them into a queue.
c) We have the elements of the queue reversed.

# Breadth-First Search with a Queue

In breadth-first search, we explore all the nearest nodes first by finding all possible successors and enqueue them to a queue.
a) Create a queue
b) Create a start point
c) Enqueue the start point onto the queue
d) while (value searching not found and the queue is not empty)
o Dequeue from the queue