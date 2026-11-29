```
clGetPlatformInfo(platform, CL_PLATFORM_EXTENSIONS, 0, NULL, &extensions_size);
extensions = (char *)malloc(extensions_size);
clGetPlatformInfo(platform, CL_PLATFORM_EXTENSIONS, extensions_size, extensions,
NULL);
printf("CL_PLATFORM_EXTENSIONS: %s\n", extensions);
free(extensions);
```

Listing 3.3: Getting the list of available extensions for a given platform. The C code.

# 3.1.2. Detecting Available Extensions from API

The OpenCL platform can provide some sets of extensions. These extensions are available for every device within this platform.

The extensions list can be obtained using API functions called `clGetPlatformInfo` and `cl::Platform::getInfo` for C and C++, respectively. The property name that has to be passed for these functions is `CL_PLATFORM_EXTENSIONS`. The returned list of extensions is in the form of a character string with property names written as text and separated by a space. This list look like the one seen in listing 3.1. The application can parse it to check if some functionalities are available and adapt its internal procedures to the environment.

```
cl_khr_byte_addressable_store cl_khr_icd cl_khr_gl_sharing
```

Listing 3.1: Sample extensions list

It is possible that different devices provide different sets of additional extensions. For example some devices in the platform can support double precision arithmetics and others may not. To check what extensions are supported by a particular device, the function `clGetDeviceInfo` or `cl::Device::getInfo` can be used. The example extensions list can be seen in listing 3.2. Note that every device in the platform must provide at least the extensions listed on the platform layer.

```
cl_khr_byte_addressable_store cl_khr_icd cl_khr_gl_sharing cl_khr_fp64
```

Listing 3.2: Sample extensions list

The example C source code for getting the list of available extensions for platform can be seen in listing 3.3. The function `clGetPlatformInfo` with the parameter `CL_PLATFORM_EXTENSIONS` returns the null-terminated string containing the extensions list. In the example code, the memory is dynamically allocated because the extensions list can be very long on some platforms. This code sample prints the extensions list to the console, but in most cases this list would be parsed by the application.

The example C++ source code for getting the list of available extensions for a given platform can be seen in listing 3.4. The method `cl::Platform::getInfo` with