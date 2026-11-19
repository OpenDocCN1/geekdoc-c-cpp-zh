

```
}
return 1;
}
```

countInt 从文件中读取整数并统计文件中的整数个数。

```
// CH22:countInt.c
#include <stdio.h>
int countInteger(FILE * fptr)
{
    int numInt = 0; // how many integers
    int value;
    while (fscanf(fptr, "%d", &value) == 1)
        { numInt ++; }
    return numInt;
}
```

subsetSum 函数用于统计和为 k 的子集的数量。在此函数中，maxCode 是 2^n，n 是集合的大小，即 sizeA。

```
// CH22:sequential.c
#include "subsetsum.h"
int subsetSum(int * setA, int sizeA, int kval)
{
    unsigned int maxCode = 1;
    unsigned int ind;
    for (ind = 0; ind < sizeA; ind ++)
        { maxCode = maxCode * 2; }
    int total = 0;
    for (ind = 1; ind < maxCode; ind ++)
        { total += subsetEqual(setA, sizeA, kval, ind); }
    return total;
}
```

subsetEqual 函数用于判断特定子集的和是否等于 k：

```
// CH22:subsequential.c
#include <stdio.h>
int subsetEqual(int * setA, int sizeA, int kval, unsigned int code)
{
    int sum = 0;
    int ind = 0;
    unsigned int origcode = code;
    while ((ind < sizeA) && (code > 0))
    {
        if ((code % 2) == 1)
            { sum += setA[ind]; }
        ind ++;
        code >>= 1; // shift right by 1 means divided by 2
    }
    if (sum == kval)
    {
        printf("equal: sum = %d, code = %X\n", sum, origcode);
        return 1;
    }
    return 0;
}
```

## 22.3.2 多线程解法

要将顺序程序并行化，我们需要确定如何将工作均匀地分配到多个线程中。每个线程可以负责检查部分子集的和。假设一个集合有 n 个元素，并且使用 t 个线程来解决子集和问题（不包括主线程）。第一个线程检查 1 到 ⌊2n/t⌋ 之间的子集。这里，⌊x⌋ 是向下取整函数。它是等于 x（当 x 为整数时）或小于 x（当 x 不是整数时）的最大整数。例如，⌊9⌋ = 9 且 ⌊4.7⌋ = 4。第二个线程检查 ⌊2n/t⌋ + 1 到 2 × ⌊2n/t⌋ 之间的子集。需要谨慎处理最后一个线程。如果 t 不是 2n 的因子，则程序必须确保该线程包含最后一个集合（值为 2n − 1）。

- 1. 创建一个对象作为每个线程的参数。每个对象指定 (a) 要检查的子集范围，(b) 集合，(c) 集合的大小，(d) k 的值，以及 (e) 和等于 k 的子集数量。有必要向每个线程提供所有相关信息，因为共享变量是不正确的，如第 22.24 节后面所述。
- 2. 创建线程。每个线程检查一些子集并计算和等于 k 的子集数量。
- 3. 主线程等待每个线程完成，然后添加每个线程报告的数量。

checkRange 函数由每个线程使用，并且是 pthread_create 的参数。不同的线程检查不同的范围。这是一个 SIMD 程序，因为每个线程都使用相同的函数。

此头文件定义了每个线程所需的结构。

```
// CH22:threaddata.h
#ifndef THREADDATA_H
#define THREADDATA_H
typedef struct
{
    unsigned int minval; // min and max specify the range to check
    unsigned int maxval;
    int numSol; // number of solutions
    int * setA; // shared array, not changed by threads
    int sizeA; // number of elements in the set
    int kval;
} ThreadData;
#endif
```

以下是使用线程的 subsetSum 函数的代码清单：

```
// CH22:parallel.c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include "threadData.h"
#include "subsetSum.h"
#define NUMBER_THREAD 16
void * checkRange(void * range)
{
    ThreadData * thd = (ThreadData *) range;
    unsigned int minval = thd -> minval;
    unsigned int maxval = thd -> maxval;
    // printf("minval = %d, maxval = %d\n", minval, maxval);
    unsigned int ind;
    // caution: need to use <= for max
    int numSol = 0;
    for (ind = minval; ind <= maxval; ind ++)
    {
        numSol += subsetEqual(thd -> setA, thd -> sizeA, thd -> kval, ind);
    }
    thd -> numSol = numSol;
    return NULL;
}
int subsetSum(int * setA, int sizeA, int kval)
{
    // This function does not allocate memory (malloc)
    // No need to free memory if failure occurs
    pthread_t tid[NUMBER_THREAD];
    ThreadData thd[NUMBER_THREAD];
    // set the values for the thread data
    unsigned int maxCode = 1;
    unsigned int ind;
    for (ind = 0; ind < sizeA; ind ++) { maxCode *= 2; }
    int total = 0;
    unsigned int minval = 1;
    unsigned int size = maxCode / NUMBER_THREAD;
    unsigned int maxval = size;
    // prepare the data for each thread
    for (ind = 0; ind < NUMBER_THREAD - 1; ind ++)
    {
        thd[ind].minval = minval;
        thd[ind].maxval = maxval;
        thd[ind].numSol = 0;
        thd[ind].setA = setA;
        thd[ind].sizeA = sizeA;
        thd[ind].kval = kval;
        minval = maxval + 1;
        maxval += size;
    }
    // handle the last thread differently because
    // maxCode may not be a multiple of NUMBER_THREAD
    thd[ind].minval = minval;
    thd[ind].maxval = maxCode - 1; // remember -1
    thd[ind].numSol = 0;
    thd[ind].setA = setA;
    thd[ind].sizeA = sizeA;
    thd[ind].kval = kval;
    // create the threads
    for (ind = 0; ind < NUMBER_THREAD; ind ++)
    {
        int rtv;
        rtv = pthread_create(& thd[ind], NULL,
            checkRange, (void *) & thd[ind]);
        if (rtv != 0) { printf("ERROR: pthread_create() fail\n");}
    }
    // wait for the threads to complete
    for (ind = 0; ind < NUMBER_THREAD; ind ++)
    {
        int rtv;
        rtv = pthread_join(tid[ind], NULL);
        if (rtv != 0)
        {
            printf("ERROR: pthread_join() returns %d\n", rtv);
            return EXIT_FAILURE;
        }
        total += thd[ind].numSol; // add the number of solutions
    }
    return total;
}
```

有几个细节值得注意。首先，线程检查的范围必须互斥。如果一个子集被两个或多个线程检查，并且该子集的和恰好等于 k，那么该子集会被多次计算，总数就会错误。其次，所有线程合起来应该检查所有子集（不包括空集）。另外，checkRange 需要与 subsetSum 中分配的范围保持一致。特别是，如果 checkRange 使用 <= maxval，那么最后一个线程检查的最大值必须是 maxCode - 1，而不是 maxCode。线程的属性 setA 是指向数组的指针。这意味着每个线程使用同一块内存。这是可以接受的，因为线程不会修改数组。其他属性不共享，因为属性是 int 和 unsigned int（即，不是指针）。

这是用于测试并行程序和顺序程序的 Makefile：

```
// CC22:Makefile
SHELL = /bin/bash
GCC = gcc
CFLAGS = -g -Wall -Wshadow
LIBS = -lpthread
OBJS = countint.o isvalid.o subsetequal.o main.o

thread: thread.c
	$(GCC) $(CFLAGS) thread.c -o thread $(LIBS)
	./run-valgrind.sh ./thread

sequential: sequential.c $(OBJS)
	$(GCC) $(CFLAGS) sequential.c $(OBJS) -o sequential

parallel: parallel.c $(OBJS)
	$(GCC) $(CFLAGS) parallel.c $(OBJS) -o parallel $(LIBS)

sync: sync.c
	$(GCC) $(CFLAGS) sync.c -o sync $(LIBS)
	./sync

outsync: outsync.c
	$(GCC) $(CFLAGS) outsync.c -o outsync $(LIBS)
	./outsync

testall: parallel sequential testgen
	/bin/rm -f -r outputs
	mkdir outputs
	# go through all test cases stored in inputs/
	for case in inputs/*; do \
		# echo $case; \
		dirname $$case; \
		filename$$(basename $$case); \
		# echo $$filename; \
		./parallel $$case | sort > outputs/$$filename.p; \
		./sequential $$case | sort > outputs/$$filename.s; \
		diff outputs/$$filename.p outputs/$$filename.s; \
	done

testgen: testgen.c
	$(GCC) $(CFLAGS) testgen.c -o testgen
	/bin/rm -f -r inputs
	mkdir inputs
	# 1 1: valid input, subset sum: yes
	# 1 0: valid input, subset sum: no
	# 0 0: invalid input
	for case in 5 10 15 20 ; do \
		./testgen $$case 1 > inputs/validyes$$case; \
		./testgen $$case 1 0 > inputs/validno$$case; \
```

