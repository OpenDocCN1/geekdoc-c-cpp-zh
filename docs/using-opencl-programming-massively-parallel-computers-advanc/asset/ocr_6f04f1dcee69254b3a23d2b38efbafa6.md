```
queue.enqueueNDRangeKernel(kernel, cl::NullRange, cl::NDRange(4), cl::NullRange);
```

# Listing 2.34: Enqueue of a kernel in the NDRange of size 4. The work group size is selected automatically. C++ programming language

```
kernel void sampleKernel() {
  size_t gid[] = { get_global_id(0), get_global_id(1) };
  size_t lid[] = { get_local_id(0), get_local_id(1) };

  // ... some computation goes here ...
}
```

# Listing 2.35: Example kernel.

2 or 3 parameters depending on the number of dimensions. There is also a predefined constant cl::NullRange, which is used to mark unspecified values.

Assuming that the system selects 2 as the size of a work-group, the work-items in the NDRange would have the IDs and sizes as shown in figure 2.10. There will be two work-groups with two elements each. All of these values are available from running a kernel. Each kernel instance will execute in one work-item and will have access to information about its coordinates.

![](bbox=[0.15, 0.52, 0.85, 0.7])

# Figure 2.10: One-dimensional NDRange of size 4 with work-group of size 2.

Consider the example kernel code in listing 2.35. This code part demonstrates how to get local and global coordinates. The function get_global_id returns the global ID on the given dimension. The get_local_id returns the local ID on the given dimension. The dimensions checked here are 0 and 1, but when executed by the code that can be seen in 2.33 or 2.34, only the axis of index 0 will contain coordinates different than 0. This is because for dimensions higher than the declared dimensions, these values are always 0.