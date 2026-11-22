(shared_var) as in Line 58. There is only one instance of this variable shared among all threads and the modifications made by one thread are visible to others. Methods get() and put() are used to read and write the value of a shared variable. We must take into account that we must synchronize accesses to this shared variable in order to avoid race conditions. This is solved in this code with the barrier() in Line 66 to guarantee that memory has been allocated before other threads want to write in outImage.

Between Lines 69 and 72 each thread calculates the number of iterations for its associated pixels and initially saves the results in a local array myImage. Then, the partial images are copied to the corresponding position of outImage with one busy copy() method per thread. Once all threads have copied their partial results (barrier() in Line 80), Thread 0 prints the output (Line 83) and frees the memory previously allocated in its subspace for outImage (Line 85).

In this approach all threads analyze the same number of rows. Since the computational cost of the rows varies, this could lead to an unbalanced workload. Looking at the function of Listing 10.13, we can see that points that do belong to the Mandelbrot set must repeat the execution maxIter times. Otherwise, only iterations to find the convergence level are needed. There exist scenarios where one thread analyzes more points that belong to the Mandelbrot set than others, and thus its workload would be lower. This leads to a lower utilization of parallel resources as some threads finish their computation (and are idle) while others are still working.

We solve this problem using a master-slave approach where Thread 0 (master) distributes the work among other threads (slaves). It initially assigns one row to each slave. Once a slave finishes its computation, the master assigns another row to it until the whole set has been computed. Listing 10.15 shows the master-slave variant of the parallel computation of Mandelbrot sets. The beginning of the code is similar to the previous version (initialization and parameter checking). The main difference is that we need to create a function that analyzes one row, that will be remotely invoked from the master in the slaves with async(). This function is mandelRow (Lines 9–23). Those arrays and variables that are used within this function must be declared globally outside the main() function. On the one hand, outImage is declared as in the previous version. On the other hand, we create a shared array busyTh in Line 7 to identify which thread is busy. Once one thread finishes the computation of the assigned row, it indicates that it is idle (Line 22).

```
#include <upcxx.h>
// Output array
upcxx::shared_var<upcxx::global_ptr<int>> outImage;
// Array to know the busy threads
upcxx::shared_array<bool> busyTh;
void mandelRow(int iterRow, int th rows, int cols,
            int maxIter){
    int rowRes[cols];

    for(int j=0; j<cols; j++){
        rowRes[j] = mandel(iterRow, j, rows, cols, maxIter);
    }
}
```