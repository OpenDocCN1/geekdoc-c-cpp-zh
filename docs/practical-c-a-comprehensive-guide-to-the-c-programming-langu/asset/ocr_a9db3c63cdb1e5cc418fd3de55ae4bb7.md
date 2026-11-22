# 3.15.1 ENUMERATING OPENCL DEVICES

In this chapter, we will explore how to enumerate OpenCL devices using C. This is a crucial step in any OpenCL program as it allows us to identify the available devices that can be used for computation.

C:

```
// Include the OpenCL header file
#include <CL/cl.h>

// Include the standard I/O header file for printf
#include <stdio.h>

int main() {
    // Get the number of platforms
    cl_uint numPlatforms;
    clGetPlatformIDs(0, NULL, &numPlatforms);

    // Allocate memory for the platforms
    cl_platform_id *platforms = (cl_platform_id *)malloc(sizeof(cl_platform_id) * numPlatforms);

    // Get the platform IDs
    clGetPlatformIDs(numPlatforms, platforms, NULL);

    // Loop over each platform
    for (cl_uint i = 0; i < numPlatforms; i++) {
        // Get the number of devices in the platform
        cl_uint numDevices;
        clGetDeviceIDs(platforms[i], CL_DEVICE_TYPE_ALL, 0, NULL, &numDevices);
```