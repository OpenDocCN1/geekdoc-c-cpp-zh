```
```c
int i;
cl_device_id *devices;
cl_uint devices_n;
clGetDeviceIDs(p1, CL_DEVICE_TYPE_ALL, 0, NULL, &devices_n);
cl_uint ret_st;
devices = (cl_device_id *)malloc(sizeof(cl_device_id) * devices_n);
clGetDeviceIDs(p1, CL_DEVICE_TYPE_ALL, devices_n, devices, &devices_n);
for (i = 0; i < devices_n; i++) {
    char ret[1024];
    printf("Platform %d \n", i);
    clGetDeviceInfo(devices[i], CL_DEVICE_NAME, 1024, ret, NULL);
    printf("CL_DEVICE_NAME: %s\n", ret);
    clGetDeviceInfo(devices[i], CL_DEVICE_VENDOR, 1024, ret, NULL);
    printf("CL_DEVICE_VENDOR: %s\n", ret);
    clGetDeviceInfo(devices[i], CL_DEVICE_MAX_COMPUTE_UNITS, sizeof(ret_st), &ret_st, NULL);
    printf("CL_DEVICE_MAX_COMPUTE_UNITS: %d\n", ret_st);
    clGetDeviceInfo(devices[i], CL_DEVICE_MAX_CLOCK_FREQUENCY, sizeof(ret_st), &ret_st, NULL);
    printf("CL_DEVICE_MAX_CLOCK_FREQUENCY: %d\n", ret_st);
    clGetDeviceInfo(devices[i], CL_DEVICE_LOCAL_MEM_SIZE, sizeof(ret_ul), &ret_ul,
    NULL);
    printf("CL_DEVICE_LOCAL_MEM_SIZE: %lu\n", (unsigned long int)ret_ul);
    clGetDeviceInfo(devices[i], CL_DEVICE_GLOBAL_MEM_SIZE, sizeof(ret_ul), &ret_ul,
    NULL);
    printf("CL_DEVICE_GLOBAL_MEM_SIZE: %lu\n", (unsigned long int)ret_ul);
}
free(devices);
```
```

Listing 2.5: Getting the list of available devices for a given platform and information about each of them – C code.

+   * `CL_DEVICE_TYPE_GPU` – lists only graphic cards. This device is most commonly used for OpenCL computation. These devices are well suited for massively parallel tasks. They may most also be able to accelerate 3D APIs such as OpenGL or DirectX. A GPU can be used for graphical filters and generation of some special effects, because OpenGL or DirectX can share buffers with OpenCL.
+   * `CL_DEVICE_TYPE_ACCELERATOR` – lists available accelerators. An accelerator is a device dedicated to OpenCL computations. It can be much more powerful than a GPU and is best suited for massively parallel tasks. An accelerator does not provide monitor output and cannot cooperate with graphic libraries.
+   * `CL_DEVICE_TYPE_CUSTOM` – Dedicated accelerators that do not support programs written in OpenCL C. This type of device was introduced in OpenCL version 1.2.
+   * `CL_DEVICE_TYPE_DEFAULT` – this allows the OpenCL platform to choose a default device. It can be of any type. This is a good starting point for prototyping.