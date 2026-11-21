```
cl_uint numEvents, // clEnqueueMapBuffer (IN)
// Number of events in the 'evList'
// array (IN)
const cl_event *evList, // Pointer to array of events that need
// to be complete before the operation
// can start (IN)
cl_event *event) // Event object that identifies
// the particular command object that can
// be used to query the status of the
// unmap. Can be set to NULL. (IN)
```

A typical sequence involves calling clEnqueueMapBuffer with clEnqueueUnmapMemObject. Fig. 7.8 shows a possible allocation and initialization sequence for a device memory object using mapping. The actual operations taking place are system-specific.

![](bbox=[0.234, 0.363, 0.703, 0.812])

FIGURE 7.8 Mapping a buffer object in the case of a discrete memory device. (a) Creation of an uninitialized device buffer. (b) Mapping device memory to host memory. (c) Initializing mapped buffer. (d) Update of device buffer and release of mapped region.