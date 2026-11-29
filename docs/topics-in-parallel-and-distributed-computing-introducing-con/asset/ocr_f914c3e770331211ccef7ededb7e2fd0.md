```
SumArray left = new SumArray(arr,lo,(hi+lo)/2);
SumArray right = new SumArray(arr,(hi+lo)/2,hi);
left.fork();
right.compute();
left.join();
ans = left.ans + right.ans;
}
}
class Main {
static final ForkJoinPool fjPool = new ForkJoinPool();
static int sumArray(int[] array) {
SumArray t = new SumArray(array,0,array.length);
fjPool.invoke(t);
return t.ans;
}
}
```

While there are many differences compared with using Java's threads, the overall structure of the algorithm should look similar. Furthermore, most of the changes are just different names for classes and methods:

+   - Subclass java.util.concurrent.RecursiveAction instead of java.lang.Thread.
+   - The method that "magically" creates parallelism is called fork instead of start.
+   - The method that starts executing when a new thread begins is called compute instead of run. Recall these methods can also be called normally.
+   - (The method join is still called join.)

The small additions involve creating a ForkJoinPool and using the invoke method on it. These are just some details because the library is not built into the Java language, so we have to do a little extra to initialize the library and start using it. Here is all you really need to know:

+   - The entire program should have exactly one ForkJoinPool, so it makes sense to store it in a static field and use it for all the parallel algorithms in your program.
+   - Inside a subclass of RecursiveAction, you use fork, compute, and join just like we previously used start, run, and join. But outside such classes, you cannot use these methods, because if you use them, then the library will not work correctly. To "get the parallel started," you instead use the invoke method of the ForkJoinPool. You pass to invoke a subclass of RecursiveAction, and that object's compute method will be called. Basically, you invoke once to start the algorithm and then fork or compute for the recursive calls. Conversely, do not use invoke from "inside" the library—that is, in compute or any helper methods it uses.

We will present one final version of our array-summing program to demonstrate one more class of the ForkJoin framework that you should use as a matter of style.