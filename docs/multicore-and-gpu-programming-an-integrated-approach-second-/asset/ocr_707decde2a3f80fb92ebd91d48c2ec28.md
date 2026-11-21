![](bbox=[0.22, 0.11, 0.84, 0.36])

By making the group offsets available, each work item has to only calculate its group-relative offset by using the `work_group_scan_exclusive_add` function on line 23. An example of an exclusive scan operation is shown in Fig. 7.10.

These two kernels are invoked by the following host program:

```
Listing 7.16: Host program for filtering the odd numbers from an input array. The error handling code is omitted for brevity.

// File : filter_reduction.cpp

static cl_context cont = 0; // initialize for cleanup check
static cl_command_queue q = 0;
static cl_program pr = 0;
static cl_kernel kernel1 = 0;
static cl_kernel kernel2 = 0;
static int *data=0;
static int *filteredData=0;
static int *groupCounts=0;

/////////////////////////////////
int main (int argc, char **argv)
{
    cl_int errNum;
    cl_device_id devID;
    cl_event countKernComplete, moveKernComplete;

    if (argc < 2)
    {
        printf ("%s #num_data\\n", argv[0]);
        return 0;
    }

    int N = atoi (argv[1]);

    // context and queue setup
```