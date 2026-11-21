```
if (isError (errNum, "Failed to get the results"))
{
    cleanup ();
    return 1;
}

printf ("Mode %i with %i occur.\n", h_res[0], h_res[1]);
// release resources
cleanup ();
delete []h_data;
return 0;
}
```

The device setup and error checking/cleanup procedures in the above listing follow the design approach established in Section 7.4.1 and practised in the previous examples of this chapter.

The host allocates three device memory objects, a buffer for the input data (d_data, line 188), a buffer for the mode item and its frequency (d_mode, line 196), and a pipe of int2 packets (countsPipe, line 180).

The host assigns roughly 10 input numbers per work item on line 177 and uses a 1D index space for kernel freqCount. Both kernels also have 256-size work groups. The only difference is that modeFind is assigned only one work group (line 209). Both kernels are placed in the same device queue (lines 237 and 244), which means that they will run in sequence. Different queues can also be employed, as well as queues of different devices, e.g., run freqCount on a GPU and modeFind on a CPU. The context however has to be the same, as the pipe, in line with all memory objects, is associated with a specific context.

The memory transfer of line 254 completes the result collection by the host. Please note that the d_mode buffer object, which is of type int2, can be retrieved by using a two-element int array (line 253) or a cl_int2 variable.

# ## 7.6 Shared virtual memory

Shared virtual memory (SVM) is an addition to the standard as OpenCL 2.0 enables the unification of the virtual memory spaces of host and device. As such, a pointer to memory would be valid if it were used by either of them. The consequences of SVM are quite dramatic: not only host-to-device and vice versa transfers become irrelevant, but also complex pointer-based structures such as linked lists are readily available system-wide, including the host and any devices. Of course, one of the preconditions for SVM to work is that the host and the device(s) have the same endianness, i.e., data types are laid out in the same way in memory.

This is the ideal scenario, but it requires support both at the hardware and system software level. For this reason OpenCL provides three different levels of SVM support: