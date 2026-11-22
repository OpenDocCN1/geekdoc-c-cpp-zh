```
101| upcxx::barrier();
102|
103| // Examine the local image
104| for(int i=0; i<blockRows*cols; i++){
105| // Close the lock to access the shared array
106| l.lock();
107|
108| histogram[myImage[i]] = histogram[myImage[i]]+1;
109|
110| // Open the lock again
111| l.unlock();
112| }
113|
114| // All threads must have finished their local computation
115| upcxx::barrier();
116|
117| if(!myId){
118| printHistogram(histogram);
119| // Deallocate the local memory
120| // Deallocate the local memory
121| upcxx::deallocate_inf(<p[myId]);
122| // Terminate UPC++
123| upcxx::finalize();
124| return 0;
125| }
126| }
```

# Listing 10.11: Parallel UPC++ histogramming.

The proper parallel histogramming starts in Line 87, with the privatization of the distributed image so that each thread uses a standard C++ pointer myImage to access the local fragment of the input. After checking that the memory is really local with the is_local() method in Line 91, the shared array of 256 elements that holds the histogram is declared in Line 96 and initialized to 0 in the loop of Lines 97 and 98. The loop that traverses the partial image for histogramming is between Lines 104 and 112. Each thread examines its own pixels and increments the corresponding histogram index every time the corresponding pixel value is found. The problem is, however, that two of the threads may find the same pixel value locally and attempt to increment the same element of the histogram at the same time, which creates a race condition. Thus the result from one of those operations may be lost. Therefore the lock l is used to protect the update of the histogram, with the corresponding call to the lock() and unlock() methods before and after the variable update.

The barrier() in Line 101 is necessary so assure that the histogram has been completely initialized to 0 before starting to update its values. In this example we use a cyclic array (i.e. a block factor of 1) for the histogram array. As accesses depend on the values of the image, there is no block factor that guarantees obtaining higher percentage of local accesses for any image.

This implementation suffers from a simple but serious problem. There is only one lock and it has to be used by all threads, even if two threads are trying to update different entries in the histogram, despite the fact that these two operations could have been performed in parallel. To resolve this problem and enable a higher degree of parallelism, we could use as many locks as the number of entries in the histogram. Thus each histogram entry is controlled individually.