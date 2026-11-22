Atomic operations are much more efficient than using locks or critical sections.

# Using a reduction Clause

For an example of using an OpenMP reduction clause, see the section “Parallelizing Loops” in Chapter 7, “Implementing Parallelism.”

# Using TBB

By using the algorithms in TBB, you should be able to avoid concurrent access. TBB also provides a number of concurrent containers that you can use to avoid data races. The containers are very similar to the STL containers.

Listing 8-2 is an example of using the tbb::concurrent_queue. The queue is first filled with values from 0 to 99 using queue.push(). Two while loops, each embedded in its own lambda function, are then executed in parallel using parallel_invoke. Each parallel strand pops values off the queue until the queue is empty. The try_pop() function returns true if an item has been returned from the queue; otherwise, it returns false.

```
LISTING 8-2: Using a TBB container
1: #include <tbb/tbb.h>
2: #include <stdio.h>
3:
4: int main()
5: {
6:     int a,b;
7:     tbb::concurrent_queue<int> queue;
8:     for (int i = 0; i< 100; i++)
9:         queue.push(i);
10:    tbb::parallel_invoke(
11:    [&] {
12:        while(queue.try_pop(a)) {
13:            printf("%d ",a);
14:        }
15:    },
16:    [&] {
17:        while(queue.try_pop(b)) {
18:            printf("%d ",b);
19:        }
20:    });
21: }
22: }
```

On rare occasions, you may want to introduce mutual exclusion into your code to prevent some race condition or enforce some deterministic behavior into your code. You can use TBB mutexes and atomic operations to enforce mutual exclusion.