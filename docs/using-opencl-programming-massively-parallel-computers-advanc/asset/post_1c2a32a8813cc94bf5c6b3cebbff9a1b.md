
ing software when OpenCL program correctness, and not performance, need testing.

This bitfield is also used during context initialization; an example and a description for this process is described in section 2.5. There is also more detailed description of different device types.

```
cl_int clGetDeviceInfo ( cl_device_id device, cl_device_info param_name,
size_t param_value_size, void *param_value, size_t *param_value_size_ret );
Get information about an OpenCL device.
```

Each device is accompanied by a set of properties. This information can be obtained using clGetDeviceInfo. The example in listing 2.5 shows usage of this function. This information is intended for the OpenCL application to choose the best device for its purposes. This information can also be presented to the end user, allowing him to select manually the device he wants to use for computation.

The full example of querying platforms and devices is on the attached disk. Sample output for this program can be seen in listing 2.6. This example shows that the coexistence of two OpenCL platforms from different companies is possible. Listed is a CPU from AMD and a GPU from NVIDIA.

```
1 There are 2 platforms.
2
3 Platform 0
4 CL_PLATFORM_VENDOR: Advanced Micro Devices, Inc.
5 CL_PLATFORM_NAME: ATI Stream
6 CL_PLATFORM_VERSION: OpenCL 1.1 ATI-Stream-v2.3 (451)
7 CL_PLATFORM_PROFILE: FULL_PROFILE
8 CL_PLATFORM_EXTENSIONS: cl_khr_icd cl_amd_event_callback cl_amd_offline_devices
9 Platform 0, device 0
10 CL_DEVICE_NAME: AMD Phenom(tm) II X2 550 Processor
11 CL_DEVICE_VENDOR: AuthenticAMD
12 CL_DEVICE_MAX_COMPUTE_UNITS: 2
13 CL_DEVICE_MAX_CLOCK_FREQUENCY: 3100
14 CL_DEVICE_LOCAL_MEM_SIZE: 32768
15 CL_DEVICE_GLOBAL_MEM_SIZE: 1073741824
16
17 Platform 1
18 CL_PLATFORM_VENDOR: NVIDIA Corporation
19 CL_PLATFORM_NAME: NVIDIA CUDA
20 CL_PLATFORM_VERSION: OpenCL 1.0 CUDA 4.0.1
21 CL_PLATFORM_PROFILE: FULL_PROFILE
22 CL_PLATFORM_EXTENSIONS: cl_khr_byte_addressable_store cl_khr_icd cl_khr_gl_sharing cl_nv_compiler_options cl_nv_device_attribute_query cl_nv_pragma_unroll
23 Platform 1, device 0
24 CL_DEVICE_NAME: GeForce GT5 250
25 CL_DEVICE_VENDOR: NVIDIA Corporation
26 CL_DEVICE_MAX_COMPUTE_UNITS: 16
27 CL_DEVICE_MAX_CLOCK_FREQUENCY: 1836
28 CL_DEVICE_LOCAL_MEM_SIZE: 16384
29 CL_DEVICE_GLOBAL_MEM_SIZE: 536150916
```

## 2.4. OpenCL Platforms – C++

The examples in this section are analogous to the ones presented in section 2.3. The details related to the platform definition and some constant values are in section 2.3, so it will not be thoroughly described here.

In the OpenCL C++ API, the list of platforms can be obtained using the method cl::Platform::get(). This method sets the vector of cl::Platform to the list of available platforms. In listing 2.7, there is an example of the host code that displays the platforms count.

```
static cl_int cl::Platform::get ( VECTOR_CLASS<Platform>*platforms );
Retrieves the list of available platforms.
```

The information about each platform can be retrieved using the cl::Platform::getInfo method. This method is a template and returns information according to the template type name. The code in listing 2.8 prints platform details into standard output. Note that, contrary to the C version of this example (listing 2.4), the C++ code does not involve any helper variables – making the code even more clear.

```
cl_int cl::Platform::getInfo ( cl_platform_info name, STRING_CLASS *param );
Gets specific information about the OpenCL platform.
```

The list of available devices for a platform can be obtained using the method cl::Platform::getDevices(). This method selects the devices matching selected device class and puts them into the vector of cl::Device values. The vector is provided as a pointer. The example in listing 2.9 shows how to print the list of devices available in the platform with a short description of each. The variable p is an object of the class cl::Platform. This code selects devices of any type because of CL_DEVICE_TYPE_ALL. Then it displays the information returned by the method

```
std::vector < cl::Platform > platforms;
cl::Platform::get(&platforms);
std::cout << "There are " << platforms.size() << " platforms." << std::endl <<
std::endl;
```

Listing 2.7: Getting the list of available platforms – C++ code.

```
1 std::cout << "CL_PLATFORM_VENDOR: " <<
2 platforms[j].getInfo<CL_PLATFORM_VENDOR>() << std::endl;
3 std::cout << "CL_PLATFORM_NAME: " <<
4 platforms[j].getInfo < CL_PLATFORM_NAME > () << std::endl;
5 std::cout << "CL_PLATFORM_VERSION: " <<
6 platforms[j].getInfo < CL_PLATFORM_VERSION > () << std::endl;
7 std::cout << "CL_PLATFORM_PROFILE: " <<
8 platforms[j].getInfo < CL_PLATFORM_PROFILE > () << std::endl;
9 std::cout << "CL_PLATFORM_EXTENSIONS: " <<
10 platforms[j].getInfo < CL_PLATFORM_EXTENSIONS > () << std::endl;
```

Listing 2.8: Getting the information about platform – C++ example

**cl::Device::getInfo**. The template type name determines what information is obtained.

```
cl_int cl::Platform::getDevices ( cl_device_type type, VECTOR_CLASS<Device>
*devices );
Retrieves the list of available devices on the OpenCL platform.
```

```
template <typename T> cl_int cl::Device::getInfo ( cl_device_info name,
T *param );
Gets specific information about an OpenCL device.
```

## 2.5. OpenCL Context to Manage Devices

This section focuses on creation and management of OpenCL contexts. The OpenCL context provides consistent way for performing computations. The context can be seen as an abstraction for computation in heterogeneous environments. Every imaginable object necessary for computation is available. The OpenCL standard defines context as:

> **Context**
> 
> The environment within which the kernels execute and the domain in which synchronization and memory management are defined. The context includes a set of devices, the memory accessible to those devices, the corresponding properties and one or more command-queues used to schedule execution of a kernel(s) or operations on memory objects. [10]

Every device within a context can communicate with other devices in the same context via memory buffers. The buffers can be shared. There is no direct method for memory transfer between different contexts. The same kernel code can be compiled for any or all devices within a context. This construction allows for better-fitting

```
std::vector < cl::Device > devices;
p.getDevices(CL_DEVICE_TYPE_ALL, &devices);
if (devices.size() > 0) {
for (size_t j = 0; j < devices.size(); j++) {
std::cout << "Platform " << index << ", device " << j << std::endl;
std::cout << "CL_DEVICE_NAME: " << devices[j].getInfo<CL_DEVICE_NAME>() << std::endl;
std::endl;
std::cout << "CL_DEVICE_VENDOR: " << devices[j].getInfo<CL_DEVICE_VENDOR>() << std::endl;
std::cout << "CL_DEVICE_MAX_COMPUTE_UNITS: " << devices[j].getInfo<CL_DEVICE_MAX_COMPUTE_UNITS>() << std::endl;
std::cout << "CL_DEVICE_MAX_CLOCK_FREQUENCY: " << devices[j].getInfo<CL_DEVICE_MAX_CLOCK_FREQUENCY>() << std::endl;
std::cout << "CL_DEVICE_LOCAL_MEM_SIZE: " <<
devices[j].getInfo < CL_DEVICE_LOCAL_MEM_SIZE > () << std::endl;
std::cout << "CL_DEVICE_GLOBAL_MEM_SIZE: " <<
devices[j].getInfo < CL_DEVICE_GLOBAL_MEM_SIZE > () << std::endl;
}
}
```

Listing 2.9: Getting the list of available devices for each platform along with some basic description – C++ code.

computation into existing hardware – for example some algorithms execute faster on the CPU and others on the GPU. Figure 2.7 shows a graphical explanation of different OpenCL objects in context.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_55_0.png)

Figure 2.7: Multiple contexts defined on one host.

Even though buffers can be shared among different kinds of devices, the programmer has to be aware that there is the possibility that actual data will be transferred via PCI-E bus or system bus in order to deliver it to different devices. The OpenCL standard provides only an abstraction for this construct, and different implementations can provide different solutions for it.

Note that in the Figure 2.7 there are multiple contexts on one host. This construction is possible because the OpenCL standard does not limit the number of contexts created by the host program. This is most useful when there are multiple platforms available for different hardware.

### 2.5.1. Different Types of Devices

OpenCL defines enumerated type cl_device_type. This type is used for device classification and consists of the following values: CL_DEVICE_TYPE_CPU, CL_DEVICE_TYPE_GPU, CL_DEVICE_TYPE_ACCELERATOR, CL_DEVICE_TYPE_DEFAULT, CL_DEVICE_TYPE_CUSTOM and CL_DEVICE_TYPE_ALL.

Every kind of device matches the CL_DEVICE_TYPE_ALL. This is often used when there is need for selection of all devices. The CL_DEVICE_TYPE_DEFAULT is for selecting the default device in the system. It is used mostly for prototyping software. The OpenCL implementation decides which device is the default and, as such, should not be used in quality software.

### 2.5.2. CPU Device Type

The CL_DEVICE_TYPE_CPU corresponds to the central processing unit located in the host. The standard defines it as:

> An OpenCL device that is the host processor: The host processor runs the OpenCL implementations and is a single or multi-core CPU. [10]

This is the same device as the one executing the host code. It is able to execute the same kernels as any other OpenCL device, but it also provides a very convenient and efficient way for sharing memory buffers.

This device has direct access to the host memory. OpenCL buffers can use the host memory as storage that can be directly accessed from both the host and the device code.

The CPU device can even be used for ordinary sequential algorithms. In some circumstances, the code executed via the OpenCL CPU device can run faster than the same algorithm implemented as the host code. That is because the OpenCL compiler can tune the OpenCL program for given hardware. OpenCL implementation can be created by the same company that provides the CPU, so it can incorporate knowledge about some features unavailable in other CPUs for optimization. If no optimization is turned on in the host C compiler, then it is almost certain that the compiler embedded in the OpenCL implementation will produce faster code.
