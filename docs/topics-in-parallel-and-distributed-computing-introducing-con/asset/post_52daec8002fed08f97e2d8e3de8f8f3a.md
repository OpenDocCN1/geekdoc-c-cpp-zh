
The RecursiveAction class is best only when the subcomputations do not produce a result, whereas in our example they do: the sum of the range. It is quite common not to produce a result—for example, a parallel program that increments every element of an array. So far, the way we have "returned" results is via a field, which we called ans.

Instead, we can subclass RecursiveTask instead of RecursiveAction. However, RecursiveTask is a generic class with one type parameter: the type of value that compute should return. Here is the full version of the code using this more convenient and less error-prone class, followed by an explanation:

Final, better version:

```java
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveTask;

class SumArray extends RecursiveTask<Integer> {
    static int SEQUENTIAL_THRESHOLD = 1000;

    int lo;
    int hi;
    int[] arr;

    SumArray(int[] a, int lo, int hi) { lo=lo; hi=hi; arr=a; }

    public Integer compute() {
        if(hi - lo <= SEQUENTIAL_THRESHOLD) {
            int ans = 0;
            for(int i=lo; i < hi; ++i)
                ans += arr[i];
            return ans;
        } else {
            SumArray left = new SumArray(arr,lo,(hi+lo)/2);
            SumArray right = new SumArray(arr,(hi+lo)/2,hi);
            left.fork();
            int rightAns = right.compute();
            int leftAns = left.join();
            return leftAns + rightAns;
        }
    }
}

class Main {
    static final ForkJoinPool fjPool = new ForkJoinPool();
    static int sumArray(int[] array) {
        return fjPool.invoke(new SumArray(array,0,array.length));
    }
}
```

Here are the differences from the version that subclasses RecursiveAction:

- compute returns an object of whatever (object) type we want. Because int is not an object type, we write Integer instead. Java implicitly converts an int to/from an Integer in all the places it is needed in this program.
- The join method also returns the value returned by compute in the thread that is being joined. Therefore, we do not need an ans field; we write int leftAns = left.join() to get the value that the thread bound to left returned from its compute method.
- The invoke method works similarly when passed a subclass of a RecursiveAction class: It returns the value of the compute method that is called.
- The class declaration of SumArray indicates that it extends RecursiveTask<Integer>. More generally, always put the same type between the angle brackets as the return type of compute.
- Because Java expressions are always evaluated from left to right, we could replace the last three lines of the else branch in compute with just return right.compute() + left.join(). But this is rather subtle—left.join() + right.compute() would destroy the parallelism—so we do not advise writing this shorter but less clear code.

If you are familiar with Java's generic types, this use of them should not be particularly perplexing. The library is also using static overloading for the invoke method. But as users of the library, it suffices just to follow the pattern in the example above.

Why is there RecursiveAction and RecursiveTask? The former is better style when there really is nothing to return; otherwise RecursiveTask is better. Both are actually implemented in terms of the same superclass inside the library. You can use that class directly, but it is less convenient.

Given the convenience of not needing a field for returning values, why not also provide the convenience of not needing fields to pass arguments (arr, lo, and hi)? That would be nice, but there just is not a particularly pleasant way to write such a library in Java. The ForkJoin framework is just a library; it cannot make any changes/extensions to the Java language. It uses some advanced Java features to be as convenient as it can be.

## 7.3.5 REDUCTIONS AND MAPS

It may seem that given all the work we did to implement something as conceptually simple as summing an array that fork-join programming is too complicated. To the contrary, many problems can be solved very much like we solved this one. Just as regular for loops took some getting used to when you started programming but now you can recognize exactly what kind of loop you need for all sorts of problems, divide-and-conquer parallelism often follows a small number of patterns. Once you know the patterns, most of your programs are largely the same.

For example, here are several problems for which efficient parallel algorithms look almost identical to summing an array:

- Count how many array elements satisfy some property (e.g., how many elements are the number 42).
- Find the maximum or minimum element of an array.
- Given an array of strings, compute the sum (or max, or min) of all their lengths.
- Find the leftmost array index that has an element satisfying some property.

Compared with summing an array, all that changes is the base case for the recursion and how we combine results. For example, to find the index of the leftmost 42 in an array of length n, we can do the following (where a final result of n means the array does not hold a 42):

- For the base case, return lo if arr[lo] holds 42 and n otherwise.
- To combine results, return the smaller number.

Implement one or two of these problems to convince yourself they are not any harder than what we have already done. Or come up with additional problems that can be solved the same way.

Problems that have this form are so common that there is a name for them: reductions, which you can remember by realizing that we take a collection of data items (in an array) and reduce the information down to a single result. As we have seen, the way reductions can work in parallel is to compute answers for the two halves recursively and in parallel and then merge these to produce a result.

However, we should be clear that not every problem over an array of data can be solved with a simple parallel reduction. To avoid getting into arcane problems, let us just describe a general situation. Suppose you have sequential code like the following:

```java
interface BinaryOperation<T> {
    T m(T x, T y);
}

class CCT<T> {
    T fold(T[] arr, BinaryOperation<T> binop, T initialValue) {
        T ans = initialValue;
        for(int i=0; i < arr.length; ++i)
            ans = binop.m(ans,arr[i]);
        return ans;
    }
}
```

The name fold is conventional for this sort of algorithm. The idea is to start with initialValue and keep updating the “answer so far” by applying some binary function m to the current answer and the next element of the array.

Without any additional information about what m computes, this algorithm cannot be effectively parallelized since we cannot process arr[i] until we know the answer from the first i-1 iterations of the for loop. A more humorous example of a procedure that cannot be sped up given additional resources is 9 women cannot make a baby in 1 month.

So what do we have to know about the BinaryOperation above in order to use a parallel reduction? All we need is that the operation is associative, meaning for all a, b, and c, m(a,m(b,c)) is the same as m(m(a,b),c). Our array-summing algorithm is correct because a + (b + c) = (a + b) + c. Our find-the-leftmost-index-holding 42 algorithm is correct because min is also an associative operator.

Because reductions using associative operators are so common, we could write one generic algorithm that took the operator, and what to do for a base case, as arguments. This is an example of higher-order programming, and the fork-join framework has several classes providing this sort of functionality. Higher-order programming has many, many advantages (see the end of this section for a popular one), but when first learning parallel programming, it is often useful to “code it up yourself” a few times. For that reason, we encourage writing your parallel reductions manually in order to see the parallel divide and conquer, even though they all really look the same.

Parallel reductions are not the only common pattern in parallel programming. An even simpler one, which we did not start with because it is just so easy, is a parallel map. A map performs an operation on each input element independently: given an array of inputs, it produces an array of outputs of the same length. A simple example is multiplying every element of an array by 2. An example using two inputs and producing a separate output is vector addition. Using pseudocode, we could write

```
int[] add(int[] arr1, int[] arr2) {
    assert(arr1.length == arr2.length);
    int[] ans = new int[arr1.length];
    FORALL(int i=0; i < arr1.length; i++)
        ans[i] = arr1[i] + arr2[i];
    return ans;
}
```

Coding up this algorithm in the ForkJoin framework is straightforward: Have the main thread create the ans array and pass it before starting the parallel divide and conquer. Each thread object will have a reference to this array but will write to different portions of it. Because there are no other results to be combined, subclassing RecursiveAction is appropriate. Using a sequential cutoff and creating only one new thread for each recursive subdivision of the problem remain important—these ideas are more general than the particular programming pattern of a map or a reduce.

Recognizing problems that are fundamentally maps and/or reduces over large data collections is a valuable skill that allows efficient parallelization. In fact, it is one of the key ideas behind Google’s MapReduce framework and the open-source variant Hadoop. In these systems, the programmer just writes the operations that describe how to map data (e.g., “multiply by 2”) and reduce data (e.g., “take the
