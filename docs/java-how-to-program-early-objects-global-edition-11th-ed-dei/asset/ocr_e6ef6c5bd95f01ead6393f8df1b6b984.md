The Callable interface (of package java.util.concurrent) fixes this limitation. The interface declares a single method named call which returns a value representing the result of the Callable’s task—such as the result of a long-running calculation.

An application that creates a Callable likely wants to run it concurrently with other Runnables and Callables. ExecutorService method submit executes its Callable argument and returns an object of type Future (of package java.util.concurrent), which represents the Callable’s future result. The Future interface get method blocks the calling thread, and waits for the Callable to complete and return its result. The interface also provides methods that enable you to cancel a Callable’s execution, determine whether the Callable was canceled and determine whether the Callable completed its task.

# Executing Asynchronous Tasks with CompletableFuture

Java SE 8 introduced class CompletableFuture (package java.util.concurrent), which implements the Future interface and enables you to asynchronously execute Runnables that perform tasks or Suppliers that return values. Interface Supplier, like interface Callable, is a functional interface with a single method (in this case, get) that receives no arguments and returns a result. Class CompletableFuture provides many additional capabilities for advanced programmers, such as creating CompletableFutures without executing them immediately, composing one or more CompletableFutures so that you can wait for any or all of them to complete, executing code after a CompletableFuture completes and more.

Figure 23.31 performs two long-running calculations sequentially, then performs them again asynchronously using CompletableFutures to demonstrate the performance improvement from asynchronous execution on a multi-core system. For demonstration purposes, our long-running calculation is performed by a recursive Fibonacci method (lines 69–76; similar to the one presented in Section 18.5). For larger Fibonacci values, the recursive implementation can require significant computation time—in practice, it’s much faster to calculate Fibonacci values using a loop.

```
// Fig. 23.31: FibonacciDemo.java
// Fibonacci calculations performed synchronously and asynchronously
import java.time.Duration;
import java.text.NumberFormat;
import java.time.Instant;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutionException;

// class that stores two Instants in time
class TimeData {
public Instant start;
public Instant end;

// return total time in seconds
public double timeInSeconds() {
return Duration.between(start, end).toMillis() / 1000.0;
}
}

```