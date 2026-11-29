```
public class ThreadedPrimes {
  public static int pCount;
  static class PrimeFinder implements Runnable {
    private long from;
    private long to;
    //constructor that takes values for from and to
    public void run() {
      for (long i = from; i < to; i+=2)
        if (isPrime(i))
          pCount++;
    }
  }
  public static void main(String args[]) throws InterruptedException {
    pCount = 1; // //starting with 2)
    Thread t1 = new Thread(new PrimeFinder(3, 1000000));
    Thread t2 = new Thread(new PrimeFinder(1000001, 2000000));
    t1.start();
    t2.start();
    System.out.println(pCount + "_primes_found");
  }
}
```

# FIGURE 4.4 The first multithreaded prime counter in Java (broken). This code also appears in [1].

without an active exception.” In all cases, the problem is that the program creates and starts the threads, but fails to wait for them to finish before printing the result and exiting. Waiting for thread completion is called *joining*, a term that captures the idea of the computation that has been distributed over several threads joining together. A single call waits for a single thread. Thus, we need to add

```
pthread_join(t1, NULL);
pthread_join(t2, NULL);
```

to the C version of our program,

```
first.join();
second.join();
```

to the C++ version, or

```
t1.join();
t2.join();
```

to the Java version. These calls should be added after both threads have started—that is, after the calls to pthread_create, the declaration of the std::thread objects, or the calls to Thread.start.