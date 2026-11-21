# Listing 7.2: A "Hello World" program in OpenCL.

```
// File : hello.cpp

.string kernelSource = " \
kernel void hello() { \
int ID = get_global_id(0); \
int grID = get_group_id(0); \
printf("^Work item %d from group %d says hello!\\n", ID, grID); \
}";

//======================================================
void cleanup (cl_context c, cl_command_queue q, cl_program p, ->
cl_kernel k)
{
if (k != 0)
clReleaseKernel (k);

if (p != 0)
clReleaseProgram (p);

if (q != 0)
clReleaseCommandQueue (q);

if (c != 0)
clReleaseContext (c);
}
//======================================================
int main ()
{
cl_int errNum;
cl_uint numPlatforms;
cl_platform_id firstPlatformId;
cl_device_id deviceID[MAXNUMDEV];
cl_context context = 0;
cl_command_queue q = 0; // initialize to 0 for cleanup check
cl_program pr = 0;
cl_kernel kernel = 0;

// Get platform and device IDs
. . .

cl_context_properties prop[] = {
CL_CONTEXT_PLATFORM,
(cl_context_properties) firstPlatformId,
0 // termination
};

cont = clCreateContext (prop, numDev, devID, NULL, // no ->
callback NULL, // no data for callback
```