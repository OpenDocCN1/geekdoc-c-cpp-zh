```
// execution status of the
// kernel. (IN/OUT)
```

The clEnqueueNDRangeKernel call is asynchronous, i.e., it returns right after enqueuing the kernel, and does not wait for the device to complete execution. The issue of passing parameters to a kernel is discussed in Section 7.5, in conjunction with how memory is managed by OpenCL.

The last argument of the function provides a way to check when the kernel is complete by using an event. An event is a special OpenCL object that encapsulates the state of a command. It can be used to query information about a command or to force the host or another command to wait until an operation is complete. A more detailed discussion on events is presented in Section 7.9.

A number of built-in functions are available for querying the work item identifiers as well as other index space- and work group-related information. Their availability depends on the supported OpenCL specification. The ones introduced in OpenCL 2.0 are separated in the list below. The global IDs position a work item in the complete index space, while the local IDs position a work item within a work group.

```
uint get_work_dim(); // Returns the number of
// dimensions in use
size_t get_global_size(uint dim); // Returns the number of global
// work-items in the given
// dimension
size_t get_global_id(uint dim); // Returns the global work item
// position in the given
// dimension
size_t get_local_size(uint dim); // Returns the size of work group
// in the given dimension, if
// work-group size is uniform
size_t get_local_id(uint dim); // Returns the local work item ID
size_t get_num_groups(uint dim); // Returns the number of work
// groups in the given dimension
size_t get_group_id(uint dim); // Returns the work group ID in
// the given dimension
size_t get_global_offset(uint dim); // Returns the global offset for
// the specified dimension
// Introduced in OpenCL 2.0
size_t get_global_linear_id(); // Returns the work item's global
// ID, mapped to ID
size_t get_local_linear_id(); // Returns the work item's local
// ID, mapped to ID
size_t get_enqueued_local_size(uint dim); // Returns the number
// of local work items, even if
// work group size is non-uniform
```

Fig. 7.6 shows an example of what some of the above functions would return when invoked by a work item, given an index range and global offsets.