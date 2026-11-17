```
Version vUnusedObjects;
for (int i = 0; i < iLimit; i++)
{
    vUnusedObjects = new Version();
}
}
}
```

In the previous code example, we generate 11,000 random objects to populate memory. GCSettings.LargeObjectHeapCompactionMode = GCLargeObjectHeapCompactionMode.CompactOnce; compacts the memory. The Common Language Runtime grows the large object heap incrementally via the VirtualAlloc method as the objects are allocated. For more information on the VirtualAlloc method, please refer to the end of this chapter. The large object heap is not a huge contiguous chunk of address space, so there is not really a way for these chunks to be merged. When run, the results may not show a big difference between the initial memory and the compacted memory obtained by the Garbage Collector's GetTotalMemory method. Figure 10.1 shows a dramatic difference.

![](bbox=[0.13, 0.52, 0.87, 0.85])

Figure 10.1: GCSettings.LargeObjectHeapCompactionMode