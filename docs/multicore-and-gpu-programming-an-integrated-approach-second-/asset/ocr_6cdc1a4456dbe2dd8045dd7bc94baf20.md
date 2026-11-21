![](bbox=[0.172, 0.122, 0.768, 0.453])

# **FIGURE 6.31** A sample screenshot of Nvidia's Visual Profiler in action.

```
$ nsys profile -c cudaProfilerApi -o log ./fooProg sample.pgm
# Or for full program profiling
$ nsys profile -o log ./fooProg sample.pgm
```

The outcome is a .log.qdrep file that can be inspected as shown in Fig. 6.33. The benefit of using the GUI front-end is that it can automatically run the application multiple times and collect statistics.

# ## 6.14 CUDA and MPI

A GPU can be a formidable tool for speeding up a computation. So, it is only natural to expect that we could do more and we could go further by employing multiple GPUs. Nvidia's NVLink and NVSwitch technologies allow up to 16 GPUs to be interlinked in a fully connected topology. CUDA allows the transfer of data directly between the memories of NVLink-connected GPUs (see Section 6.7.4.2 on unified memory) and cooperative groups allow kernel launches across multiple devices.

If, on the other hand, someone desires to use the GPUs in a multi-GPU system individually, the cudaSetDevice() function can be used to specify the target device: