
Thread.currentThread(), you can call other methods on that thread. The join is an example we saw previously. See the API for a complete listing. One pair that is worth mentioning are the setPriority and getPriority methods. Each thread has an integer priority associated with it. Higher-priority threads will be preferentially scheduled by the thread scheduler. If you have work that needs to happen in the background and is not critical or should not impact the function of the rest of the system you might consider making it a lower priority.

There are also a number of methods for java.lang.Thread that you can find in the API that are deprecated. This implies that they should no longer be used. This includes stop, suspend, and resume. These methods are fundamentally unsafe and should not be used. It might seem like a good idea to be able to tell a thread to stop. Indeed, the writers of the original Java library felt that was the case. However, experience showed them that this was actually a very bad thing to do. Forcibly stopping a thread from the outside will often leave things in unacceptable conditions. A simple example of this would be if you kill a thread while it is in the middle of writing to a file. This not only leaves the file open, it could very well leave the file in an inconsistent state that will make it unusable later.

Scala will give you warnings if you use deprecated library calls. You should pay attention to these, find them in your code, and look in the API to see how they should be handled. In the case of stopping threads, the proper technique is to have long running threads occasionally check Boolean flags that tell them if they should continue running. If the flag has been changed they should terminate in an appropriate manner.

## 21.3 Concurrency Library

Direct thread control gives you the power to do anything you want with multithreaded parallelism, but it is hard to do correctly and there can be a significant amount of code behind many common tasks. For this reason, the java.util.concurrent package was added in Java 5 to make many of the common tasks in parallel programming easier to do. In general, if you have detailed threading tasks that you can not do with the Scala libraries we will present later on, you will use elements from java.util.concurrent along with synchronized to accomplish what you want.

### 21.3.1 Executors and Executor Services

The process of creating new threads is expensive and is not abstract, meaning it can not be easily varied for different platforms. The java.util.concurrent package addresses this with the Executor and ExecutorService types. The Executor type is a very simple abstract type with a single method.6

```
def execute(command:Runnable):Unit
```

When this method is called, the run method of the command is called. What you do not know at this level is how that will be done. It is possible that a new thread will be created and it will run in that thread. However, it is also possible that it could be run in a thread that had been created earlier or even run in the current thread. Note that this last option implies that the current thread might not continue until after the command has finished.

The abstract type ExecutorService extends Executor and adds significantly more functionality to it. The following methods are significant for us. Look in the Java API for a full list.

- shutdown():Unit - Tells the service to start an orderly shutdown allowing current tasks to finish. New tasks will not be accepted.
- submit[T](task:Callable[T]):Future[T] - Submits the specified task for execution and returns a Future[T] object representing the computation.
- submit(task:Runnable):Future[_] - Submits the specified task for execution and returns a Future object representing the computation.

There are two new types presented in these methods: Callable[T] and Future[T].

### 21.3.2 Callable and Futures

With normal threads, the computation can only be submitted as a Runnable. Unfortunately, the run method in Runnable does not return a value. This is a significant limitation as we often want to get results from the threads. The Callable[T] type contains one method that has a return value.

```
def call[T]():T
```

The submitted task might take a while to finish, so the submit method can not return the T object as that would require blocking. Instead, it returns a Future[T] object that can be used to check on the computation (use isDone():Boolean) and get the result when it is complete (use get():T).

Both Executor and ExecutorService are abstract. The standard way to get a concrete instance is to call one of several methods on java.util.concurrent.Executors. The methods you are likely to use are newCachedThreadPool():ExecutorService and newFixedThreadPool(nThreads:Int):ExecutorService. A cached thread pool will make as many threads as there are active tasks. Once a task has completed, the thread is stored in a wait state so that it can be reused for a later task. A fixed thread pool only has the specified number of threads. If a new task is submitted when all the threads are filled, it will wait until one of the active threads has completed.

To demonstrate these things in action we will look at a version of factorial that uses BigInt and is multithreaded. Recall that a single threaded version of this can be written in the following way.

```
def fact(n:BigInt) = (BigInt(1) to n).product
```

If you call this for sufficiently large values of n, you will find that it can take a while to complete the calculation. That makes it a reasonable function of us to consider parallelizing. How should we go about doing that? We want a function that breaks the multiplications up across a number of threads using an executor service. So the question that so often comes up when creating parallel programs is, how do we break up the work?

One approach to this is to break all the numbers into groups. If n were divisible by nThreads this could be viewed as n! = 1 * ... * n/nThreads * (n/nThreads+1) * ... * 2*n/nThreads * (2*n/nThreads+1)*... When n is not divisible by nThreads, we need to make some of the groups bigger. Here is code that does that.

```
def parallelFactorial(n:BigInt, es:ExecutorService,nThreads:Int):BigInt = {
  val block = n/nThreads
  val rem = n%nThreads
  val i = BigInt(1)
  val futures = Array.tabulate(nThreads)(j => es.submit(new Callable[BigInt] {
    def call() : BigInt = {
      val start = i
      val end = start + block + (if(BigInt(j)<rem) 1 else 0)
      i = end
      (start until end).product
    }
  }))
}
futures.map(_.get).product
}
```

This function starts with calculations of the base size for each block as well as how many blocks need to be one bigger. It then creates a variable i that helps us keep track of where in the range we are. A call to Array.tabulate is used to submit the proper number of tasks to the ExecutorService. Each task uses i as the start value and adds an appropriate offset to get the end value. It then updates i and uses the standard product method to multiply the values in that chunk. The last thing this code does is map the various Future[BigInt] objects with get. This will block until they are done and give us a collection of the results. Another call to product produces the final result.

You can put this in a script or load it into the REPL to test it. When you do this, you probably want to start off with an import, then make your Executor Service.

```
import java.util.concurrent._
val es = Executors.newCachedThreadPool()
```

Now you can call the function and compare it to the non-parallel version above. Ideally you would specify the number of threads to be equal to the number of cores in your computer, but you can play with this to see how it impacts execution time. Either at the end of the script or before you exit the REPL you need to call es.shutdown().

This approach to breaking up the work is not the only option we have. One potential problem with this approach is that the different threads we created really do not have equal workloads. The way the BigInt works, dealing with large numbers is slower than dealing with small numbers. Given the way the work was broken up here, the first thread winds up with a much smaller value than the last one and, as such, has a smaller work load. An alternate approach would be to have each thread work with numbers spread out through the whole range. Specifically, the first thread does 1*(nThreads+1)*(2*nThreads+1)*... while the second thread does 2*(nThreads+2)*(2*nThreads+2)*... etc. The methods of Range types in Scala actually makes this version a lot shorter.

```
def parallelFactorial(n:BigInt, es:ExecutorService,nThreads:Int):BigInt = {
  val futures = Array.tabulate(nThreads)(j => es.submit(new Callable[BigInt] {
    def call() : BigInt =
      (BigInt(j+1) to n by nThreads).product
  }))
}
futures.map(_.get).product
}
```

[^6]: The signature of the method is really `void execute(Runnable command)` in Java form.
