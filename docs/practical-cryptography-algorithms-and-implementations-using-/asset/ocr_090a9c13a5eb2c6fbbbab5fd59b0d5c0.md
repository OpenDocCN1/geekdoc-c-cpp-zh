```
std::cout << "Missing or incorrect argument";
std::cout << std::endl;
return 1;
}
```

After the initialization of size, it can in turn be used to initialize the vectors to hold the input and output values of the computation:

```
std::vector<cl_int> array_in(size);
std::vector<cl_int> array_out(size);
for(int i = 0; i<size; i++) array_in[i] = i;
for(auto &n : array_in) std::cout << n << " ";
std::cout << std::endl;
```

Now, we need to set up the OpenCL computing platform. The following boilerplate code performs all the necessary operations using the introspection capabilities of the OpenCL runtime:

```
try {
std::vector<Platform> platforms;
std::vector<Device> devices;
Platform::get(platforms);
platforms[0].getDevices(CL_DEVICE_TYPE_CPU, &devices);
Context ctx(devices);
CommandQueue cmdQ(ctx, devices[0], 0);
```

Specifically, invoking the Platform::get method yields all the available OpenCL platforms, i.e., the different runtimes from different vendors. For this simple example, we will only use the first available platform, and get the list of devices (i.e., the actual OpenCL-enabled hardware devices).

We then create a Context and a CommandQueue for it. The Context provides all the necessary information for building OpenCL-C kernels, and the CommandQueue will be used to actually interact with the devices. First, we need to allocate the memory buffers used for the kernel execution, as well as for communicating data from the host to the device, and vice versa:

```
const int in_flags = CL_MEM_READ_ONLY |
CL_MEM_COPY_HOST_PTR;
const int out_flags = CL_MEM_WRITE_ONLY |
CL_MEM_USE_HOST_PTR;
```