
Combining the results with a sequential `for` loop produces an $\Theta(n)$ algorithm, albeit with a smaller constant factor. To see the problem even more clearly, suppose we go to the extreme and use one-element chunks—now the results combining reimplements the original sequential algorithm. In short, we need a better way to combine results.

- 2. Java's threads were not designed for small tasks such as adding 1000 numbers. They will work and produce the correct answer, but the constant-factor overheads of creating a Java thread are far too large. A Java program that creates 100,000 threads on a small desktop computer is unlikely to run well at all—each thread just takes too much memory, and the scheduler is overburdened and provides no asymptotic run-time guarantee. In short, we need a different implementation of threads that is designed for this kind of fork-join programming.

## 7.3.3 DIVIDE-AND-CONQUER PARALLELISM

This section presents the idea of divide-and-conquer parallelism using Java's threads. Then Section 7.3.4 switches to using a library where this programming style is actually efficient. This progression shows that we can understand all the ideas using the basic notion of threads even though in practice we need a library that is designed for this kind of programming.

The key idea is to *change our algorithm* for summing the elements of an array to use recursive divide and conquer. To sum all the array elements in some range from `lo` to `hi`, do the following:

- 1. If the range contains only one element, return that element as the sum. Else in parallel
  - a. recursively sum the elements from `lo` to the middle of the range;
  - b. recursively sum the elements from the middle of the range to `hi`.
- 2. Add the two results from the previous step.

The essence of the recursion is that steps 1a and 1b will themselves use parallelism to divide the work of their halves in half again. It is the same divide-and-conquer recursive idea as you have seen in algorithms such as mergesort. For sequential algorithms for simple problems such as summing an array, such fanciness is overkill. But for parallel algorithms, it is ideal.

As a small example (too small to actually want to use parallelism), consider summing an array with 10 elements. The algorithm produces the following tree of recursion, where the range `[i..j)` includes `i` and excludes `j`:

```
Thread: sum range [0,10)
  Thread: sum range [0,5)
    Thread: sum range [0,2)
Thread: sum range [0,1) (return arr[0])
Thread: sum range [1,2) (return arr[1])
add results from two helper threads
Thread: sum range [2,5)
Thread: sum range [2,3) (return arr[2])
Thread: sum range [3,5)
Thread: sum range [3,4) (return arr[3])
Thread: sum range [4,5) (return arr[4])
add results from two helper threads
add results from two helper threads
add results from two helper threads
Thread: sum range [5,10)
Thread: sum range [5,7)
Thread: sum range [5,6) (return arr[5])
Thread: sum range [6,7) (return arr[6])
add results from two helper threads
Thread: sum range [7,10)
Thread: sum range [7,8) (return arr[7])
Thread: sum range [8,10)
Thread: sum range [8,9) (return arr[8])
Thread: sum range [9,10) (return arr[9])
add results from two helper threads
add results from two helper threads
add results from two helper threads
```

The total amount of work done by this algorithm is O(n) because we create approximately 2n threads and each thread either returns an array element or adds together results from two helper threads it created. Much more interestingly, if we have O(n) processors, then this algorithm can run in O(log n) time, which is exponentially faster than the sequential algorithm. The key reason for the improvement is that the algorithm is combining results in parallel. The recursion forms a binary tree for summing subranges, and the height of this tree is log n for a range of size n. See Figure 7.5, which shows the recursion in a more conventional tree form where the number of nodes is growing exponentially faster than the tree height. With enough processors, the total running time corresponds to the tree height, not the tree size; this is the fundamental running-time benefit of parallelism. Later sections will discuss why the problem of summing an array has such an efficient parallel algorithm; not every problem enjoys exponential improvement from parallelism.

Having described the algorithm in English, seen an example, and informally analyzed its running time, we now consider an actual implementation with Java threads and then modify it with two important improvements that affect only constant factors, but the constant factors are large. Then the next section will show the “final” version, where we use the improvements and use a different library for the threads.

![](img/3a2b81c338fc85031426a5c50f88eb20_189_0.png)

FIGURE 7.5
Recursion for summing an array where each node is a thread created by its parent. For example (see the shaded region), the thread responsible for summing the array elements from index 5 (inclusive) to index 10 (exclusive) creates two threads, one to sum the elements from index 5 to index 7 and the other to sum the elements from index 7 to index 10.

To start, here is the algorithm directly translated into Java, omitting some boilerplate such as putting the main sum method in a class and handling java.lang.InterruptedException.

```
class SumThread extends java.lang.Thread {
    int lo; // fields for communicating inputs
    int hi;
    int[] arr;
    int ans = 0; // for communicating result
    SumThread(int[] a, int l, int h) {arr=a; lo=l; hi=h; }
    public void run() {
        if(hi - lo == 1) {
            ans = arr[lo];
        } else {
            SumThread left = new SumThread(arr,lo,(hi+lo)/2);
            SumThread right = new SumThread(arr,(hi+lo)/2,hi);
            left.start();
            right.start();
            left.join();
            right.join();
            ans = left.ans + right.ans;
        }
    }
}
int sum(int[] arr) {
    SumThread t = new SumThread(arr,0,arr.length);
    t.run();
    return t.ans;
}
```

For the exception, you cannot declare that run throws this exception because it overrides a method in java.lang.Thread that does not have this declaration. Since this exception is not going to be raised, it is reasonable to insert a catch statement and ignore this exception. The Java Fork/Join framework introduced in Section 7.3.4 does not have this problem; its join method does not throw checked exceptions.

Notice how each thread creates two helper threads left and right and then waits for them to finish. Crucially, the calls to left.start and right.start precede the calls to left.join and right.join. If, for example, left.join() came before right.start(), then the algorithm would have no effective parallelism whatsoever. It would still produce the correct answer, but so would the original, much simpler sequential program.

As a minor but important coding point, notice that the “main” sum method calls the run method directly. As such, this is an ordinary method call like you have used since you started programming; the caller and callee are part of the same thread. The fact that the object is a subclass of java.lang.Thread is relevant only if you call the “magic” start method, which calls run in a new thread.

In practice, code such as this produces far too many threads to be efficient. To add up four numbers, does it really make sense to create six new threads? Therefore, implementations of fork-join algorithms invariably use a cutoff below which they switch over to a sequential algorithm. Because this cutoff is a constant, it has no effect on the asymptotic behavior of the algorithm. What it does is eliminate the vast majority of the threads created, while still preserving enough parallelism to balance the load among the processors.

Here is code using a cutoff of 1000. As you can see, using a cutoff does not really complicate the code.

```
class SumThread extends java.lang.Thread {
    static int SEQUENTIAL_CUTOFF = 1000;
    int lo; // fields for communicating inputs
    int hi;
    int[] arr;
    int ans = 0; // for communicating result
    SumThread(int[] a, int l, int h) { arr=a; lo=l; hi=h; }
```
