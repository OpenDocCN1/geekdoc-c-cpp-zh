```
std::cout << "CL_PLATFORM_EXTENSIONS: " <<
platform.getInfo < CL_PLATFORM_EXTENSIONS > () << std::endl;
```

Listing 3.4: Getting the list of available extensions for a given platform. The C++ code.

```
clGetDeviceInfo(device, CL_DEVICE_EXTENSIONS, 0, NULL, &extensions_size);
extensions = (char*)malloc(extensions_size);
clGetDeviceInfo(device, CL_DEVICE_EXTENSIONS, extensions_size, extensions, NULL);
printf("CL_DEVICE_EXTENSIONS: %s\n", extensions);
```

Listing 3.5: Getting the list of available extensions for a given device. The C code.

```
std::cout << "CL_DEVICE_EXTENSIONS: " <<
device.getInfo < CL_DEVICE_EXTENSIONS > () << std::endl;
```

Listing 3.6: Getting the list of available extensions for a given device. The C++ code.

CL_PLATFORM_EXTENSIONS returns the string that stores the list of extensions. Note that, contrary to the C version, memory is quietly allocated by the std::string.
Getting the list of available extensions for a particular device can be seen in listing 3.5. The list of available extensions is returned by the function clGetDeviceInfo with the CL_DEVICE_EXTENSIONS parameter. Memory for the output string is also allocated dynamically. This string will be at least as long as the extensions list on the platform level, because it contains every extension listed in the platform, and probably some device specific.
The C++ version of getting the list of available extensions for device can be seen in listing 3.6. This code is similar to the one getting the list of platform extensions. It uses the method cl::Device::getInfo template function parametrized with CL_PLATFORM_EXTENSIONS.

# Getting the Extensions List as Vector – C++

The code that gets the list of available extensions can be seen in listing 3.7. It presents function that returns the vector of available extensions for the device d. Line 5 gets the string representing the list of available extensions. The variable iss that is declared in line 3 and set up in line 6 is used to extract individual words from the string extensions. Then, using the while loop, the individual extension names are saved back into the results vector ret.

# 3.1.3. Using Runtime Extension Functions

API extensions can provide additional functions and constant definitions. It can also change the behavior of some functions, but only by extending its mode of opera-