```
100 groupCounts[0] = 0;
101 for (int i = 0; i < numWorkGroups; i++)
102     groupCounts[i + 1] += groupCounts[i];
103 
104 //
105 // set parameters and call the second kernel
106 //
107 errNum = clSetKernelArgSVMPointer(kern2, 0, data);
108 errNum |= clSetKernelArg(kern2, 1, sizeof(int), (void *)&k);
109 errNum |= clSetKernelArgSVMPointer(kern2, 2, filteredData);
110 errNum |= clSetKernelArgSVMPointer(kern2, 3, groupCounts);
111 
112 errNum = clEnqueueNDRangeKernel(q, kern2, 1, NULL, idxSpace, <-
113     localWorkSize, 0, NULL, &moveKernComplete);
114 
115 // wait for the kernel to finish
116 cl_event evlist[2] = { moveKernComplete };
117 errNum = clWaitForEvents(1, evlist);
117 ..
```

The host program reads from the command-line the size of the array to be processed (line 51). In the spirit of keeping things simple and most importantly tractable, the input data array is initialized to a sequence of numbers (lines 72–73), making the check of the program output a trivial matter (it should be 1, 3, 5, ...).

The host allocates three arrays on SVM (lines 71, 75, and 78), in order to hold the input data, the filtered output, and the per-group counts that will be utilized for offset calculations. The filtered data array can also be allocated once the total number of odds is known (after the group counts are accumulated by the loop of lines 100–102), if trimming the array sizes down is a priority.

The SVM allocation means that no explicit data movement needs to take place. Instead, the host only has to wait for the called kernels to finish to ensure that memory is consistent across both host and device. The two synchronization points are lines 96 and 116, where we wait for the kernel termination events.

As we are assigning one work item per input array element, we can calculate the total number of work groups as the group size is fixed to 256 (line 77). The expression on line 77 is just the ceiling calculation ⌈N/256⌉, without the use of floating point arithmetic.

The host participates in the computation on lines 100–102, calculating the group offsets based on the outcome of the first kernel execution. The breakup of the overall operation into two kernels is certainly inefficient, but it is dictated by the absence of intergroup synchronization mechanisms; the offsets can only be calculated if all the group counts are known, and there is no way of knowing when they are, other than the end of the first kernel’s execution. If we relax the keeping-the-relative-order requirement for the filtered data, then the whole operation can be done with one kernel, without the interim contribution of the host. This is left as an exercise.