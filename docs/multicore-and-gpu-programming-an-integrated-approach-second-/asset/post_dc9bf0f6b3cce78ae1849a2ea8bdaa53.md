
```cpp
double SolveImageQuery_NPort_ST(
    long &L, // Workload (IN/OUT)
    long b, // Comm. model parameters
    double d); //
// Solves the partitioning problem for a single installment, N-port <-> communications, and returns the execution time. L is passed by <-> reference to allow resident load rebalancing
```

```cpp
double SolveImageQuery_NPort(
    long &L, // Workload (IN/OUT)
    long b, // Comm. model parameters
    double d); //
// Solves the partitioning problem for a single installment, 1-port <-> communications, and returns the execution time. L is passed by <-> reference to allow resident load rebalancing
```

```cpp
double SolveImageQuery(
    long &L, // Workload (IN/OUT)
    long b, // Comm. model parameters
    double d,
    bool blocktype = true, // Selects block- (default) or stream-type computation
    bool firstcall = false, // Set to true to indicate the first image run
    bool equalload = true); // If true, causes the load to be equally partitioned. // This is reserved for runs following the first one.
```

```cpp
// Simplified version of method SolveImageQuery, for homogeneous <-> platforms
double SolveImageQueryHomogeneous(
    long &L, // Workload (IN/OUT)
    long b, // Comm. model parameters
    double d,
    bool firstcall); // If true, causes the load to be equally partitioned. This is // reserved for runs following the first one.
```

### 6.2 DLTlib files

Table G.3 contains a list of the files that make up the library. These can reside either within the directory of the project that uses them or at a system-wide centralized location (e.g., /usr/include and /usr/lib) for all users to access.

### Table G.3 A list of the files that make up the DLTlib library.

| File | Description |
| :--- | :--- |
| dltlib.cpp | Contains the source code of all the required methods. This is the only file that needs to be included if the library is compiled as part of another source code file. |
| dltlib.h | Only file that needs to be included if dltlib.cpp is compiled separately. |
| node_que.cpp | Contains a Queue class definition which is used for Node management. |
| random.c | Contains a number of pseudorandom number generation functions. The file is included directly in dltlib.cpp. |
| random.h | Header file for random.c. This file needs to be included only if a program needs to use the supplied functions directly. |

## Index

### A

- Accelerated Processing Unit (APU), 7, 390
- AccountMonitor class, 130
- Accumulate operation, 309
- Accumulated overhead, 156
- Acquire operation, 648
- Address Translation Services (ATS), 474
- Addressable memory, 11, 618
- Advanced Encryption Standard (AES), 355, 551, 577
- Aerospace applications, 5
- Agent thread, 132, 135
- Allocated
  - buffers, 612
  - memory, 471, 476, 565, 610
  - memory blocks, 844
- Allocating
  - device memory, 562
  - memory, 543
- AMD GPUs, 755
- AMD Radeon devices, 425
- Application
  - code, 469
  - context, 101
  - domains, 157, 203
  - logic, 54
  - programmers, 242, 539
  - requirements, 940
  - scenarios, 914
  - sequential, 23, 25, 29
  - software, 6, 12
- Application file (application), 240, 241, 572, 574, 939
- Application Program Interface (API), 684
- Array class (see Array (AMD)), 684
- ArrayRange class, 822, 823
- ArrayRange class template, 817
- ArrayRange objects, 823
- Arrays
  - backOffset, 280
  - communication, 289
  - device, 424
  - memory, 430
  - semaphores, 107, 111
  - temporary, 822
- arraySizes parameter, 425
- Artificial intelligence (AI), 10
- Associated message, 300
- Associator memory, 889
- Asynchronous
  - memory copy, 510
  - threads, 152, 871
- Atomic
  - Boolean, 119, 124, 160
  - changes, 214
  - classes, 647
  - counters, 227
  - data types, 117, 645
  - functions, 648
  - increment, 635
  - integer, 121, 196, 203, 218
  - methods, 117, 209
  - object, 117, 82, 136, 189, 199, 203, 208, 421
  - operations, 459, 460, 462, 643-646, 648, 745, 772
  - pointer, 119, 204, 205
  - step, 203
  - types, 119, 646, 648
  - update, 636
  - variable, 123, 648
  - variable operations, 124
- atomic class template, 117
- atomic operations, 124
- Automated loop parallelization, 684
- Availability message, 368

### B

- Barrier threads, 106, 107, 111
- barrierChair semaphores, 111
- Barrier
  - collective, 636
  - directive, 741, 742, 745
  - function, 618, 645
  - placement, 644
  - statement, 644
- Barrier statement, 345
- Basic
  - codes, 396
  - executable code, 585
  - executable file, 402
  - files, 402, 806
  - library files, 336
  - operation, 82
  - semaphores, 82, 83, 88, 90, 718, 719, 728
- Biometrical applications, 9
- Block
  - arrangement, 413, 546, 580
  - cipher, 552
  - cipher exponent, 473, 551
  - code, 335, 724, 740, 760, 771
  - counts, 446, 777
  - counts, 508, 517
  - debug, 433
  - index, 508
  - local memory, 310
  - maximums, 463, 444, 515
  - memory, 463
  - offsets, 508
  - parallel, 693, 697, 698, 701, 725
  - parent, 524
  - representations, 822
  - sequential, 698
  - size, 339, 435, 436, 438, 440, 441, 443, 444, 446, 458-460, 464
  - termination, 698
  - threads, 166, 432, 514, 580, 649
  - threads per, 434-436, 438, 564, 572, 575
- BlockDim.x structure, 670, 675
- BlockIdx.y, 306
- Blocked
  - program, 167
  - threads, 83, 128, 129, 138
- BlockIdx, 396, 501
- BlockIdx.x
  - calls, 479, 794
  - commands, 590
  - function, 811
  - operation, 246, 475
  - send operation, 245
  - send, 252
  - size, 136
  - STREAMSIZE, 460
- BLOCKSIZE elements, 324
- BlocksPerSM, 438
- Blurring operation, 626
- Buffer
  - fiber library, 166
  - library, 336, 337
  - performance, 415, 468, 844
- Boost.MPI wrapper library, 233, 336
- Boundary pixels, 34
- Broadcast operation, 257
- BrookGPU
- Bucket sort, 281, 285
- Bucket sort, 22, 278, 280, 321, 387, 825
  - algorithm, 277
  - implementation, 312, 315
  - parallel, 280, 385, 833
- Buffer
  - allocated, 612
  - contents, 616
  - copies overhead, 366
  - elements, 142
  - free, 142
  - initialization, 141
  - level, 643
  - locations, 92
  - manipulation, 138
  - memory, 174
  - MPI, 245, 252, 382
  - objects, 609, 621, 640, 642
  - overflows, 246
  - terminology, 390
- Buffered
  - communications, 246
  - send, 246, 248
- BufferOverhead, 468
- buffers, overlap, 98
- Butterfly communication
  - pattern, 272, 273, 282
  - schema, 386
- Byte buffer, 299, 355

### C

- cache lines, 778
- Cache memory, 11, 360, 415, 426, 778, 780
- GPUs, 418
- in CPUs, 418
- Cached constant memory, 557
- Caching
  - global memory, 463
  - local memory, 463
- Callable object, 158, 166
- Caller
  - memory, 307
  - thread, 154
- Callback
  - process, 302
  - thread, 129, 129, 184, 505, 670, 808
- CenterOfMass instances, 347
- Child
  - kernel, 590
  - threads, 70, 77, 156, 686, 696
- ciph, 355
- Circular queue, 142, 149, 160
- CLang compiler, 755
- Class
  - CustomThreadPool, 157, 158, 161
  - instances, 168, 361, 373, 843
  - invariants, 98, 105
  - MandelResult, 370
  - MandelWorkItem, 374, 384
  - MandelWorkItem instances, 370
  - Monitor, 135, 141, 144
  - Mutex, 48
  - Dialogue, 165
- template, 74, 83, 88, 95, 110, 182, 189, 199, 336, 808, 823, 838, 840, 841, 848
- templateQueryMonitor, 371
- thread, 70, 74, 156, 177
- ThreadBlockTile, 75, 76
- WorkItem, 34
- clCreateKernel function, 657
- clCreateBuffer, 619
- clCreateKernel, call, 602
- clEnqueueFillBuffer function, 611, 647
- clEnqueueMapBuffer, 616
- clEnqueueMapBuffer function, 616
- clEnqueueMapImage function, 630
- clEnqueueNDRangeKernel call, 598
- clEnqueueNDRangeKernel call, 598
- clEnqueueReadBuffer, 616
- clEnqueueReadBuffer function, 611
- clEnqueueReadBuffer function, 622
- clEnqueueReadImage function, 622
- clEnqueueSVMMap, 642
- clEnqueueSVMMap functions, 642
- clEnqueueUnmapMemObject, 617
- clEnqueueUnmapMemObject function, 616, 630
- clEnqueueWriteBuffer, 611
- clEnqueueWriteBuffer, 621
- clGetDeviceIDs, 586, 588
- clGetDeviceInfo call, 589
- clGetDeviceInfo function, 618, 644, 656, 666
- clGetPlatformID function, 602
- CLI profiles, 532
- clReleaseMemObject, 12
- clReleaseMemObject, 631
- clSetKernelArg, 657
- clSetKernelArg calls, 615
- clSetKernelArg function, 612
- clSetKernelArgSWPointer, 657
- Consistency
  - group functionality, 509
  - group reduction, 509
  - memory access, 464, 467
  - threads, 517
- Consuming memory accesses, 419
- Code
  - analysis, 330
  - application, 469
  - bases, 226
  - block, 333, 724, 740, 760, 771
  - blocks list, 736
  - clocks, 764
  - consumer, 674
  - consumer, 722
  - CPUs, 418, 926
  - CUDA, 391, 565
  - device, 402, 404, 407, 543, 586, 590, 602, 622, 705, 961
  - entry, 705
  - generation, 404
  - GPUs, 530, 543, 575, 926
  - instrumentation, 330
  - kernel, 417, 504, 527, 528
  - library, 514
  - OpenCL, 586, 588, 677, 963
  - OpenMP 797, 799
  - parallel, 46
  - PTX, 402, 404, 405
  - requirements, 404
  - sections, 217, 466
  - segments, 259, 466
  - size, 299
  - structure, 126
- Collapsed loops, 712
- Collective
  - barrier, 636
  - communication operations, 286, 317, 353
  - communication operations, 231
  - MPI operations, 258
  - operations, 257, 259, 282-284, 287, 310, 315, 318, 337, 345, 644, 649
- columnsPerProcess items, 296
- Communication
  - blocking, 590
  - device, 433
  - queue, 593, 622, 630
  - sequence, 245, 958
- Communicating objects, 289, 342
- Communicating work items, 562
- Communication
  - arrays, 289
  - calls, 239
  - completion, 360
  - configuration, 901
  - cost, 50, 61, 255, 289
  - cost, 50, 61, 255, 289, 361, 892, 896-898, 903, 907, 913, 967, 970, 971
  - delays, 330
  - demands, 897
  - infrastructure, 257, 386
  - links, 254, 255, 386, 888, 899, 904
  - memory, 386
  - network, 257
  - operations, 34, 35, 61, 234, 251
  - operations sequence, 306
  - overhead, 32, 42, 61, 281, 361, 591, 565, 578, 887, 906
  - paradigms
  - patterns, 53, 306, 330, 386
  - primitives, 243, 249, 336
  - progress, 340
  - routing, 300
  - scheme, 272
  - setup, 801, 809, 973
  - startup delay, 42
  - startup latency, 42
