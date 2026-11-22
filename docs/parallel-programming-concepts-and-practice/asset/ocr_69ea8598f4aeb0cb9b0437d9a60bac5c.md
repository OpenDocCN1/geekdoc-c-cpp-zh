```
for (index_t streamID=0; streamID<num_streams; streamID++)
    cudaStreamDestroy(streams[gpu][streamID]); CUERR
}
}
```

Listing 8.11: Main function of Newton's iteration using multiple GPUs and streams.

When executed on two Pascal-based Titan X GPUs, we measure the following runtimes depending on the number of used streams per GPU:

| Streams per GPU | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---|---|---|---|---|---|---|
| Time in ms | 1020 | 930 | 880 | 770 | 710 | 690 | 670 |

We can reduce the overall runtime of the non-streamed single GPU version of 2000 ms to merely 670 ms which corresponds to approximately half of the plain execution time of the single GPU kernel (1300 ms). Note that even the single stream variant (1020 ms) performs better than the naive non-streamed multi-GPU version (1400 ms). As a result, the use of streams is highly advisable when utilizing several GPUs.

Finally, let us mention a useful tool for monitoring and debugging of CUDA applications. The NVIDIA visual profiler (nvp) is a comprehensive application that allows for the investigation of stream scheduling on multiple GPUs and other important performance metrics in a user-friendly GUI. It can be used to analyze and improve the workflow of your application.

# ## 8.3 OUTLOOK

At this point, we have finished our journey. As you might have observed, CUDA is a mighty framework that allows for the massively parallel computation of huge data sets in short time. Notably, we can often outperform state-of-the-art multi-core CPUs as seen in Section 7.4 where we gain an additional speedup of roughly six over a dual socket Xeon CPU harnessing up to 32 hardware threads. However, speed comes with complexity: we have to properly access the attached memory, exploit local caches and employ sophisticated techniques such as warp intrinsics, atomics, and streams in order to yield reasonable performance. Although we have covered a significant fraction of CUDA's features, there are still some useful techniques left which cannot be discussed in detail within the scope of this book.

# ## UNIFIED MEMORY

With the release of CUDA 8, NVIDIA introduced a Unified Virtual Memory (UVM) layer which treats the address spaces of host memory and device memory as one: UVM allows to design completely new distribution patterns especially when dealing with multiple GPUs. In the foreseeable future, we will see novel approaches such as lock-free hash maps distributed over multiple GPUs using system-wide atomics. However, this reduced complexity of source code might result in programs that are hard to analyze since the programmer has to pinpoint memory bottlenecks which are completely hidden behind syntactic sugar. As an example, the following code is a valid CUDA 8 program executed on the GPU despite the lack of explicit memory transfers: