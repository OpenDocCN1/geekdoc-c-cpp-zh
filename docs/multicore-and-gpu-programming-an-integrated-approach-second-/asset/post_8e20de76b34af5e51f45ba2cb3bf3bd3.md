
cout << "Average " << average.mass / average.groupNum << endl;
...

The application filter function filtFunc() guides QtConcurrent::blockingFilteredReduced() into the creation of a container with the NEO instances that satisfy the condition of line 14. Subsequently, the reduceFunc() function accumulates the mass of the two NEO instances passed to it and stores it in the first one. The groupNum field maintains the number of objects reduced (line 20). The accumulated values are returned as an NEO instance and copied to the average structure on line 27.

As mentioned in Section 9.4.2, Qt's reduction implementation suffers from being performed in a sequential manner. The programmer can control the order in which the individual operations are performed, but performance-wise this is clearly a problematic approach. In the following sections, we show how one can work around this problem via two case studies.

## 9.4.5 A case study: multi-threaded sorting

Searching and sorting are the most commonly used components for algorithm design. In this section we explore how concurrency can significantly speed up data sorting by using the high-level constructs of the QtConcurrent namespace.

Mergesort is an algorithm that can be easily extended to support concurrency, given that the algorithm examines disjoint parts of the input at different stages of its execution. Fig. 9.1 illustrates how the bottom-up, non-recursive version of mergesort processes N data items by merging disjoint neighboring blocks in Θ(lg(N)) phases.

Each of the merging operations during a phase of mergesort is independent of the others, making them candidates for concurrent execution. However, using a thread to only merge two items, as done during the first phase, would produce an extraordinary amount of housekeeping overhead. An easy adaptation that would eliminate this problem would be to start using threads for merging once the size of the blocks exceeds a certain threshold. An equivalent approach that would allow us to escape the obligation to come up with such a threshold would be to break the input into a predetermined number of blocks and merge these concurrently, after they are individually sorted.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_833_0.png)

FIGURE 9.1 An illustration of how mergesort operates in a bottom-up fashion, merging ever increasing adjacent blocks of data. Each new phase doubles the size of the blocks merged relative to the previous one.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_834_0.png)

FIGURE 9.2 An example of how mergesort can be run in parallel, with an initial phase where M disjoint blocks are sorting individually, followed by merging phases with exponentially increasing sizes. Colors in each phase indicate the maximum number of threads that can be utilized.

Conceptually, parallel mergesort can be implemented as a map-reduce operation: mapping would sort each block individually, and reduction would merge the blocks in a pairwise fashion, until the whole input is sorted. Fig. 9.2 shows the concept, which can be described by the following algorithm:

```
Algorithm 9.1 Parallel mergesort: sorting N data items by M threads.
1: Break the input into M blocks of size N/M.
2: Sort each of the M blocks by a separate thread, using any sequential sorting algorithm.
3: blockSize <- N/M
4: while blockSize < N do
5:   Use multiple threads to merge adjacent blocks of size blockSize
6:   blockSize <- blockSize * 2
```

Ideally, M should be twice the number of available cores in the execution platform, so that maximum CPU utilization can be achieved during the first merging phase, where N/M merge operations occur. It should be noted that there is no design characteristic that would prevent any number of blocks from being used up.

The implementation of the parallel mergesort is given below, broken up in separate listings to allow for easier exploration of the code. The main component of the shown solution is the ArrayRange class template that allows the description, sorting, and merging of data blocks (lines 9–121). Each instance of this class carries the starting and ending index of the block it represents (line 14), plus a pointer to the array containing the data (store, line 12) to be sorted. As the merging operation requires the transfer of the data to a temporary array, each `ArrayRange` also has a pointer to such a repository (temp, line 13).

In an attempt to minimize the copy operations mandated by merging, the `ArrayRange<>::merge()` method (lines 62–107) does not copy the sorted data from `*temp` back to the `*store` array. Instead, a switch of the pointers is performed (method `ArrayRange<>::switchPointers()`) called at line 106, defined at lines 44–50), so that this `*store` always points to the array that contains the valid data of the block with indices [`this->start`, `this->end`).

The only side effect of this optimization strategy is that we may reach a point where blocks residing in different arrays need to be merged (check of line 65). In that case, the smaller of the blocks is moved prior to the merging operation (lines 68–74) by utilizing the `ArrayRange<>::switchStore()` method.

When the merging is complete, the first of the two `ArrayRange` objects passed as parameters assumes responsibility of the merged data (lines 102 and 103). In every other way, the merging operation in `ArrayRange<>::merge()` is a textbook implementation.

## Listing 9.11: A parallel mergesort implementation based on the functionalities offered by `QThreadPool` and `QtConcurrent`: block management code.

```
// File : concurrent_mergesort.cpp

#include <QRunnable>
#include <QThreadPool>
#include <QtConcurrentRunMap>
#include <QVector>

//////////////////////////////////////////////////////////////////////////////

template < class T > class ArrayRange
{
private:
    T * store;        // where data reside
    T * temp;         // where they can be shifted for sorting
    int start, end;   // 'end' points 1 spot further than the last item.
public:
    ArrayRange ( T * x, T * y, int s, int e );
    static void merge ( ArrayRange * x, ArrayRange * y );
    static void sort ( ArrayRange * x );
    int size ( );
    T *getStore ( );
    void switchStore ( );
    void switchPointers ( );
};

//////////////////////////////////////////////////////////////////////////////

template < class T > int ArrayRange < T >::size ( )
{
    return end - start;
}

//
template < class T > void ArrayRange < T >::switchStore ()
{
    for (int i = start; i < end; i++)
        temp[i] = store[i];
    switchPointers ();
}

//
// Only swaps the pointers
template < class T > void ArrayRange < T >::switchPointers ()
{
    T *aux;
    aux = temp;
    temp = store;
    store = aux;
}

//
template < class T > ArrayRange < T >::ArrayRange (T * x, T * y, int s, int e)
{
    store = x;
    temp = y;
    start = s;
    end = e;
}

//
template < class T > void ArrayRange < T >::merge (ArrayRange * x, ArrayRange * y)
{
    // check if a copy is needed for input data to be in the same array
    if (x->store == y->store)
    {
        // determine which is smaller
        int xlen = x->end - x->start;
        int ylen = y->end - y->start;
        if (xlen > ylen)
            x->switchStore ();
        else
            y->switchStore ();
    }
    // now perform merge-list
    int idx1 = x->start, idx2 = y->start;
    int loc = min (idx1, idx2); // starting point in temp array

    while (idx1 != x->end && idx2 != y->end)
    {
        if (x->store[idx1] <= y->store[idx2])
        {
            x->temp[loc] = x->store[idx1];
            idx1++;
        }
        else
        {
            x->temp[loc] = x->store[idx2]; // same as y->store[idx2]
            idx2++;
        }
        loc++;
    }
    // copy the rest
    for (int i = idx1; i < x->end; i++)
        x->temp[loc++] = x->store[i];
    for (int i = idx2; i < y->end; i++)
        x->temp[loc++] = x->store[i];
    x->start = min (x->start, y->start);
    x->end = max (x->end, y->end);
    // the sorted "stuff" are in temp now, so swap store and temp
    x->switchPointers ();
}

int comp (const void *a, const void *b)
{
    int x = *((int *) a);
    int y = *((int *) b);
    return x - y;
}
// ----------------------------------------
template <class T> void ArrayRange < T >::sort (ArrayRange * x)
{
    qsort (x->store + x->start, x->end - x->start, sizeof (int), comp);
};
```

The stand-alone sorting of a block is supported by the `ArrayRange<>::sort()` method, which in turn calls the `qsort()` C standard library function (line 120). Thus, in the event that someone would like to adapt the code for sorting items of a different datatype `T`, the only changes/additions that would be required are:

- A function similar to `comp()` (lines 110–115), capable of comparing instances of `T`.
