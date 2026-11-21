+   • modeFind reads from the pipe on lines 54–63, each time having a successful read (check on line 58) followed by an atomic update of the local counts elements (line 60).

+   • A critical aspect of modeFind’s operation is to determine when it is time to stop reading from the pipe. This is done by keeping a count of all the items accounted for in the total local memory variable. Once total reaches the input size n the pipe is empty.

+   • Lines 65–108 implement a reduction algorithm, where each work item selects the best candidate between the one it holds and the one held by another work item with a local ID at a step distance from its local ID (calculation of otherID at line 94). The step distance is incremented exponentially at the end of each step, until it covers the work group. The algorithm is covered in detail in Section 5.11.3. Lines 65–85 constitute the initialization of the best candidate for each work item, before the reduction takes place in the while loop starting at line 92. It should be stressed that all the work items execute all the while loop iterations, even if they are not part of the reduction process (lines 95–96 determine when a work item is “retired”). Otherwise the collective barrier of line 107 would block.

An illustration of the inner workings of Listing 7.10 is shown in Fig. 7.9.

A critical observation about OpenCL pipes is that the read and write operations (even the reserved ones) are not blocking. So if a work item is trying to read from a pipe that is empty, it will not block until a packet becomes available.

In order for the pipe to be functional in our example, we must ensure two things:

+   (1) The kernel that deposits packets in the pipe should have enough space to do so, even if the “consumer” kernel is not running, which would reduce the pipe’s memory requirements. So the pipe should be sufficiently big to fill all that could be produced from the “producer” work items.

+   (2) The kernel that removes packets from the pipe should know when to stop doing so, either by checking some universal condition, or knowing a priori the number of packets present or expected. The code in Listing 7.10 uses the former approach. An alternative would be to have freqCount deposit all the counts in the pipe, even the zero ones, which means that the exact number of packets would be known ahead of time to modeFind.

The first condition is satisfied by lines 178–180 below, where during the construction of the pipe the maximum possible number of packets is chosen for the size:

```
Listing 7.11: Host driver program for the kernels in Listing 7.10.
// File : pipe_mode.cpp
#include "cli_utility.h"
#include <CL/cl2.hpp>

static cl_context cont = 0; // initialize for cleanup check
static cl_command_queue q = 0;
static cl_program pr = 0;
static cl_kernel countKernel = 0, reducekernel;
```