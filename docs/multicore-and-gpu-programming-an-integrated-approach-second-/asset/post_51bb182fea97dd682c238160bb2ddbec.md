
MPI_Recv (imgPart.get(), workItemPixelsPerSide *
    workItemPixelsPerSide, MPI_INT, MPI_ANY_SOURCE,
    MPI_ANY_TAG, MPI_COMM_WORLD, &status);
int workerID = status.MPI_SOURCE;
int tag = status.MPI_TAG;
int assignedPart[workItemPixelsPerSide];
assignPart(&assignedPart[0], workerID);
MPI_Isend (&v[i][0], 1, workItemType, workerID,
    WORKITEMTAG, MPI_COMM_WORLD, &request);
if (tag == RESULTTAG)
{
    savePixels (img, imgPart.get(), w[widx].imageX, w[widx]
        .imageY, workItemPixelsPerSide,
        workItemPixelsPerSide);
}
// now send termination messages
for (int i = 1; i < N; i++)
{
    MPI_Recv (imgPart.get(), workItemPixelsPerSide *
    workItemPixelsPerSide, MPI_INT, MPI_ANY_SOURCE,
    MPI_ANY_TAG, MPI_COMM_WORLD, &status);
    int workerID = status.MPI_SOURCE;
    int tag = status.MPI_TAG;
    if (tag == RESULTTAG)
    {
        int widx = assignedPart[workerID];
        savePixels (img, imgPart.get(), w[widx].imageX, w[widx]
            .imageY, workItemPixelsPerSide,
            workItemPixelsPerSide);
    }
    assignedPart[workerID] = -1;
    MPI_Isend (NULL, 0, workItemType, workerID, ENDTAG,
        MPI_COMM_WORLD, &request);
}
img->save ("mandel.png", "PNG", 0); // save the resulting image
delete img;
end_time = MPI_Wtime ();
cout << "Total time : " << end_time - start_time << endl;
}

The worker nodes first establish communication with the master on line 231. This can be considered as an implicit availability message: “We are here waiting for your commands!” This is preferable to having the master just assign work items in order of rank, for the simple reason that during program initialization not all MPI processes start at the same time instance, as they are affected by network traffic and system loads. By having the “faster starting” workers receive work earlier, performance can be boosted.

```
else // worker code
{
    MandelCompute c;
    MPI_Send(NULL, 0, MPI_INT, 0, NULLRESULTTAG, MPI_COMM_WORLD);
    // establish communication with master
    while (1)
    {
        WorkItem w;
        MPI_Recv (&w, 1, workItemType, 0, MPI_ANY_TAG, &status); // get a new work item
        int tag = status.MPI_TAG;
        if (tag == ENDTAG)
            break;
        c.init (&w);
        c.compute ();
        MPI_Send (c.img.get(), w.pixelsX * w.pixelsY, MPI_INT, 0, RESULTTAG, MPI_COMM_WORLD); // return the results
    }
}
MPI_Finalize ();
return 0;
}
```

## 5.25.2 A multi-threaded master–worker setup

In this section we improve on the master–worker code of Listing 5.38 in two major ways:

- Each worker spawns a number of threads with the aim to more effectively utilize multicore execution platforms.
- A separate thread (the main one) in each worker is responsible for the communication with the master node, making sure that communication and computation overlap as much as possible.

In order for the code presented in this section to work properly, your MPI implementation must be compiled with threading support enabled (see Section 5.19).

The overall architecture of the code that follows is shown in Fig. 5.30. Two individual FIFO queues are used inside each worker process:

- *inqueue: for holding work items arriving from the master node.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_391_0.png)

FIGURE 5.30 An overview of the software architecture used in Listing 5.40. Circled numbers indicate event order.

- *outqueue: for holding results that are produced from the threads and are waiting to be forwarded to the master.

The sequence of events that leads to the transformation of a work item into a partial result, as shown in Fig. 5.30, is the following:

- ①: The master node distributes work items (represented by instances of class MandelWorkItem) to the worker processes.
- ②: The main thread in each worker process deposits the received work items in queue *inqueue.
- ③: When a worker thread is done with a work item, it collects the next available one from *inqueue.
- ④: When a work item is complete, the result (represented by an instance of class MandelResult) is deposited in queue *outqueue.
- ⑤: The main thread reads any available results from outqueue and sends them to the master process.
- ⑥: The master process consolidates the partial results as they arrive.

Due to the size of the code, we proceed to discuss the individual building blocks separately. The two queues are central to the proper coordination of the threads in a worker process, so we begin discussing this component. Both queues are instances of the class template QueueMonitor shown in Listing 5.39. As they are shared by the worker threads, QueueMonitor is a monitor-based class (see Section 3.9 for a discussion on monitors), with methods protected by a mutex. QueueMonitor offers a FIFO interface with a twist: both enqueue and dequeue operations are two-step affairs.

This design was prompted by the need to eliminate memory allocation overhead. Work item and result structures are preallocated and managed by the queues, which maintain two lists: one for the structures currently being populated (queue, defined on line 8) and one for the structures being free (freeList, defined on line 7). A preallocated array of structures is passed as a parameter to the constructor of the class (lines 22–26) and its elements are used to populate the freeList.

## Listing 5.39: A monitor-based class template that implements a FIFO interface, with two-stage enqueue and dequeue operations. A header file is used for this class, as C++ templates do not generate code unless they are instantiated.

```
// File: mandelbrot_mt/shared.Que.h
template <typename T>
class QueueMonitor
{
private:
    list<T> freeList;
    list<T> queue;

    mutex m;
    condition_variable full, empty;

public:
    QueueMonitor(int s, T prealloc);
    T reserve(); // reserve an item for management. reserve and enqueue are supposed to be used in tandem
    void dequeue(); // dequeue and release are supposed to be used in tandem
    void release(T); // returns an item to the free list
    int availItems();
};

template <typename T> QueueMonitor<T>::QueueMonitor(int s, T prealloc)
{
    for(int i = 0; i < s; i++)
        freeList.push_back(prealloc++);
}
```

When a thread wishes to deposit an item in a `QueueMonitor` instance, it should (a) reserve one of the items managed by the object by calling the `reserve` method, (b) populate the item with the needed data, and (c) deposit the item by calling the `enqueue` method.

```
// reserves an item so that its fields can be populated before it is enqueued
template<typename T> T QueueMonitor<T>::reserve()
{
    unique_lock<mutex> ul(m);
    while(freeList.empty())
        full.wait(ul);
    T tmp = freeList.front();
    freeList.pop_front();
    return tmp;
}

// this is non-blocking because the item has been reserved before
template<typename T> void QueueMonitor<T>::enqueue(T item)
{
    lock_guard<mutex> lg(m);
    queue.push_back(item);
    empty.notify_one();
}
```

When a thread wishes to withdraw an item from a `QueueMonitor` instance, it should (a) reserve one of the available items managed by the object by calling the `dequeue` method, (b) extract the information required from the item, and (c) release the acquired item back to the object by calling the `release` method.

```
template<typename T> T QueueMonitor<T>::dequeue()
{
    unique_lock<mutex> ul(m);
    while(queue.empty())
        empty.wait(ul);
    T tmp = queue.front();
    queue.pop_front();
    return tmp;
}
template<typename T> void QueueMonitor<T>::release(T item)
{
    lock_guard<mutex> lg(m);
    freeList.push_back(item);
    full.notify_one();
}
```

```
template <typename T> int QueueMonitor<T>::availItems()
{
    lock_guard<mutex> lg(m);
    return queue.size();
}
```

The main file of the program holds the classes that describe the work items and result sets. The MandelWorkItem class encapsulates the data describing a work item. It also provides MPI registration for the successful communication of class instances between the master and worker processes. The static init method needs to be called for a derived datatype to be created and registered.

## Listing 5.40: A multi-threaded master-worker implementation of a Mandelbrot fractal set calculator.

```
// File: mandelbrot_mt/mandelbrot_mt.cpp
//**************************************************************
class MandelWorkItem
{
public:
    double upperX, upperY, lowerX, lowerY;
    int imageX, imageY, pixelsX, pixelsY;
    static MPI_Datatype type;
    static void initType();
};
MPI_Datatype MandelWorkItem::type;
//**************************************************************
void MandelWorkItem::initType()
{
    MandelWorkItem sample;

    int bklen[2];
    MPI_Aint disp[2], off, base;
    MPI_Datatype types[2];

    bklen[0] = 4;
    bklen[1] = 4;

    types[0] = MPI_DOUBLE;
    types[1] = MPI_INT;

    disp[0] = 0;
    MPI_Get_address(&(sample.upperX), &base);
    MPI_Get_address(&(sample.imageX), &off);
    disp[1] = off - base;

    MPI_Type_create_struct (2, bklen, disp, types, &type);
    MPI_Type_commit (&type);
}
```
