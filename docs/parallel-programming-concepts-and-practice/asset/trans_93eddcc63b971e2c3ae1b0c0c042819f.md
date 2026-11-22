

![](img/060e94bd0995d0022741c9074160fafb_370_0.png)

## 图 10.3 UPC++ 中数组的不同示例。

template parameters. For instance, array a has 18 elements, divided into three contiguous elements per block. The first three elements are allocated in the part of the global memory with affinity to Thread 0; the fourth, fifth, and sixth elements in the part with affinity to Thread 1, and so on. The assignment is round-robin, i.e., after allocating one block in the part with affinity to the last thread, the next block is allocated in the portion of memory local to the first thread. The default block factor is one, i.e., pure cyclic distribution of data, as used in array c in Line 12. Note that when working with shared arrays no data is replicated and all threads can use the same pointer to access the same array.

Thanks to shared arrays we can easily work with distributed data as we only need to know the global pointer. On the contrary, in MPI we need to know in which private memory the data resides and translate from global to local indices. Furthermore, in UPC++ all threads can directly access any part of the array to implement remote memory accesses. Fig. 10.4 illustrates the UPC++ behavior to access shared arrays. The complexity of remote accesses is hidden to the users, which simplifies the programming task.

Before we study the example for this section, we want to remark that we can also use traditional C++ pointers to access local data allocated in a shared array. An example is the pointer privC in Listing 10.2. Each thread has its own copy of privC accessing different parts of the shared array c. For instance, Thread 0's privC is initialized to c[0], while for Thread 1 it points to c[1]. This private pointer iterates only through the data stored in the part of the global address space with affinity to the thread owner. For instance, the next element pointed by privC in Thread 0 is c[4] (privC[1] == c[4]) instead of c[1] (it has affinity to Thread 1). The mechanism of using traditional C++ pointers to access data of shared arrays is called privatization. We must be careful and not initialize private pointers to parts of global memory without affinity (e.g., privC = c[0] in all threads). Privatization forces us to pay attention to data with affinities and to work with local indices (similarly to MPI), increasing programming complexity. However, as C++ pointers do not need to save information about block factor and memory affinities, pointer arithmetic is simpler and performance usually increases.

![](img/060e94bd0995d0022741c9074160fafb_371_0.png)

## 图 10.4 UPC++ 访问共享数组的行为。

We use vector update (sometimes called AXPY) in this section as the example to show how to exploit global address space to distribute data and workload among threads. This numerical routine receives as input two vectors x and y of length n, as well as a scalar value α, and it updates all the elements i of vector y (0 ≤ i < n) as follows:

```
for (i=0; i<n; i++) y[i] = alpha * x[i] + y[i];
```

As the computation cost of each element i is the same, the workload can be distributed among threads so that each one processes the same number of elements. Even though different types of distribution could be used, it is important to maximize memory affinity. For example, consider a block-cyclic distribution where each block has two elements and the vector length is a multiple of two. Fig. 10.5 illustrates an example with three threads, arrays of length 10, and each thread computing the elements with affinity.

As previously mentioned, UPC++ shared arrays are useful structures to represent distributed data, as blocks are allocated into different memory parts. Listing 10.3 shows the initialization of the shared arrays used for the AXPY routine. This code starts with the initialization of the UPC++ environment (Line 6), the extraction of the number of threads and the id (Lines 7 and 8), and the parameter checking (Lines 10 to 35). The two shared arrays are created in Lines 38 and 39 by specifying that blocks have two floats (in the template) and the total size of the array (in parenthesis) is n, previously received as parameter. In the loop between Lines 47 and 52 each thread initializes the elements with affinity within the arrays.

![](img/060e94bd0995d0022741c9074160fafb_372_0.png)

## 图 10.5

Abstraction of a block-cyclic workload distribution with block factor 2 when AXPY is executed with three threads and the vector length is 10.

```
#include <upcxx.h>
#include <Timer.h>

int main (int argc, char *argv[]){
// Initialize UPC++
upcxx::init(argc, &argv);
int n = upcxx::rank();
int myid = upcxx::myrank();

if(argc < 3){
// Only the first process prints the output message
if(!myid)
std::cout << "ERROR: The syntax of the program is
./axpy n alpha" << std::endl;
exit(1);
}

int n = atoi(argv[1]);
float alpha = atof(argv[2]);

if(n < 1){
// Only the first process prints the output message
if(!myid)
std::cout << "ERROR: 'n' must be higher than 0"
<< std::endl;
exit(1);
}

if(n%2){
// Only the first process prints the output message
if(!myid)
std::cout << "ERROR: The blocks (of size 2) must
be complete" << std::endl;
exit(1);
}

// Declare the shared arrays
upcxx::shared_array<float, 2> x(n);
upcxx::shared_array<float, 2> y(n);

// To measure time
upcxx::timer t;
upcxx::barrier();
t.start();

// Initialize arrays
for(int i=2*myid; i<n; i+=2*numT){
    x[i] = i;
    y[i] = numT;
    x[i+1] = i+1;
    y[i+1] = numT;
}
}
```

## 清单 10.3: AXPY 向量的初始化。

This code also introduces the UPC++ class to measure time: timer. It is included in the file timer.h and provides the methods start(), stop() and reset() to control the timer, as well as methods to output the measured time in different units (from seconds to nanoseconds). In order to correctly measure performance we need to synchronize all threads before starting the timer (Line 44). This is done in Line 43 by barrier(), a simple UPC++ collective. More UPC++ collectives will be presented in the next section.

Once the vectors are initialized, the computation of the AXPY routine itself shown in Listing 10.4 is straightforward. Threads do not need to calculate their local indices as they can directly traverse the whole shared vector with a simple for-loop (Line 54). Each thread starts discarding those elements with affinity to previous threads and pointing to the first element with affinity (2 *myid). In each iteration it calculates the values for two elements and then proceeds to the next block that belongs to it by jumping over the blocks of the other threads (stride 2 * numT). The program finishes by stopping the timer (Line 60) after the corresponding barrier and with one thread writing the output into a file and printing

```
// Compute AXPY with block factor 2
for(int i=2*myid; i<n; i+=2*numT){
    y[i] += alpha*x[i];
    y[i+1] += alpha*x[i+1];
}

upcxx::barrier();
t.stop();

if(myid){
    std::cout << " Time with " << numT << " processes: "
              << t.secs() << " seconds" << std::endl;
}
printOutput(n, y);
```

## 清单 10.4: AXPY 的数值计算。

Note that all memory accesses during the iterations of the loop (Lines 55 and 56) are performed to local memory or memory with affinity. This is beneficial in terms of performance as we can guarantee

![](img/060e94bd0995d0022741c9074160fafb_374_0.png)

## 图 10.6 AXPY 在三个线程上执行且向量长度为 10 时，低效工作负载分布的抽象。数组的块因子为 2，而工作负载使用纯循环方法（块因子 1）进行分布。远程访问在椭圆中突出显示。

that threads are mapped to cores with direct access to these memory addresses. Nevertheless, the variation of the main loop presented in Listing 10.5 is completely valid although it requires several remote accesses. In this case the workload among threads (Line 54) follows a pure cyclic distribution (block factor 1), which is different from the data distribution of the shared array (block factor 2). Although the vector y written into the output file (function printOutput() ) is the same in Listings 10.4 and 10.5, the latter will be slower because threads might require network communication to access these remote data. Fig. 10.6 illustrates the problem of using different distributions for data and workload, where three of the ten calculations require two remote accesses. As an example, we have executed these two versions in a cluster with InfiniBand network using only two nodes and one UPC++ thread per node and the second version is almost two times slower.

```
```cpp
// Compute AXPY with block factor 1
for(int i=myid; i<n; i+=numT){
  y[i] += alpha*x[i];
}

upcxx::barrier();
t.stop();
if(!myid){
  std::cout << " Time with " << numT << " processes: "
            << t.secs() << " seconds" << std::endl;
  printOutput(n, y);
}
```
```

## 清单 10.5: 使用多次远程访问的 AXPY 数值计算。

Listing 10.6 shows a similar computation but using private pointers to access the memory fragment with affinity. As the shared arrays are declared with block factor 2, the private pointers initially point at position 2 * myid, i.e., the first element with affinity (see Lines 54 and 55). Then each thread only has to consecutively access all the elements within its local memory with the loop of Line 58. Private pointers will never access addresses without affinity. Additionally, performance increases thanks to the lower complexity of C++ traditional pointers compared to shared arrays. In fact, in the previously mentioned scenario with two nodes and one thread per node the code with privatization (Listing 10.6) is five times faster than the original AXPY version (Listing 10.4).

