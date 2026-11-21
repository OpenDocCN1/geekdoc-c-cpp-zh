# 3.2.5 Parallelism Using the Javolution Library

The Javolution library is an open-source library developed for real-time and embedded systems. It was developed by Jean-Marie Dautelle to provide deterministic execution times. It has facilities for concurrent execution of code blocks and facilities to facilitate interfacing with C. It also provides Java structures such as Maps and Lists that were designed to minimize memory allocation, which should reduce garbage collector interruption.

An example using Parallel Java is shown in Listing 3-6. Benchmark performance is shown in Figure 3-14 and jitter in Figure 3-15. Normalized execution time is shown in Table 3-1. In this test, Javolution exhibited the smallest two-way crossover point making it better suited than alternative approaches for parallelizing small workloads.

# Listing 3-6. Example of Parallel Execution Using the Javolution Library

```
import javolution.context.ConcurrentContext;
public class JavolutionExample {
 void work(final int nThreads, final int length) throws InterruptedException {
 // This increment may be off a little for
 // the last thread but is good enough for this example
 final int increment = length/nThreads;
 ConcurrentContext.enter();
 try {
 int baseIndex = 0;
 for (int j = 0; j < nThreads; j++) {
 final int startIndex = baseIndex;
 ConcurrentContext.execute(new Runnable(){
 @Override
 public void run() {
 doWorkFragment(startIndex, increment);
 });
 }
 baseIndex += increment;
 }
 }
 finally {
 ConcurrentContext.exit();
 }
 }
 void doWorkFragment(int startIndex, int numberOfIterations) {
 // work done here
 }
}
```