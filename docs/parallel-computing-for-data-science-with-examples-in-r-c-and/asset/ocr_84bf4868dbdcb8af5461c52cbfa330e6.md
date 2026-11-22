in which a single machine instruction increments a shared sum, with the operation being atomic but not requiring lock variables. The latter aspect can substantially enhance performance.

The NVIDIA GPUs (except for the earliest models) do offer several atomic operations like this, such as the one we’ve used above.5 Others include atomicExch() (exchange the two operands), atomicCAS() (if the first operand equals the second, replace the first by the third), atomicMin(), atomicMax(), atomicAnd(), atomicOr(), and so on.

In compiling code with these operations, we must warn the compiler that it needs to produce an executable that runs on Model 1.1 and above:

```
% nvcc -o mutin Mutin.cu -arch=sm_11
```

These operations look good, but appearances can be deceiving, in this case masking the fact that these operations are extremely slow. For example, though a barrier could in principle be constructed from the atomic operations, its overhead would be quite high. In earlier models that delay was near a microsecond, and though that problem has been ameliorated in more recent models, implementing a barrier in this manner would not be not much faster than attaining interlock block synchronization by returning to the host and calling cudaThreadSynchronize() there. The latter is a possible way to implement a barrier, since global memory stays intact in between kernel calls, but again, it would be slow.

NVIDIA does offer barrier synchronization at the block level, via a call to __syncthreads(). This is reasonably efficient, but it still leaves us short of an efficient way to do a global barrier operation, across the entire GPU.

The overall outcome from all of this is that algorithms that rely heavily on barriers may not run well on GPUs.

# 6.6.1 Data in Global Memory Is Persistent

Data in global memory persists through the life of the program. In other words, if our program does

```
allocate space for an array dx in GPU global memory
copy a host array hx to dx
call some kernel that uses (and possibly modifies) dx
do some more computation
call some kernel that uses (and possibly modifies) dx
```

5Note that the first argument must be an address on the GPU, which it is here.