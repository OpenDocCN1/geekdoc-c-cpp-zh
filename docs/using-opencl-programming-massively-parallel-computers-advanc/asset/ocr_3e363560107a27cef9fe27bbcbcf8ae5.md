# # Program Object

A program object encapsulates the following information:
* A reference to an associated context.
* A program source or binary.
* The latest successfully built program executable, the list of devices for which the program executable is built, the build options used and a build log.
* The number of kernel objects currently attached [10].

# ## Load program into memory

An example of loading an OpenCL program from a source can be seen in listings 2.46 and 2.47. In both versions, the source is loaded from a file named *fname*. The whole file is loaded into memory. This code even allows for very big files, because it dynamically allocates the memory. The C++ version is more compact because of the language features.

```
```c
cl_program clCreateProgramWithSource ( cl_context context, cl_uint count,
const char **strings, const size_t *lengths, cl_int *errcode_ret );
```
```

Creates a program object for a context and loads the source code specified by the text strings in the strings array into the program object.

```
```cpp
cl::Program::Program ( const Context& context, const Sources& sources,
cl_int *err = NULL );
```
```

This constructor creates an OpenCL program object for a context and loads the source code specified by the text strings in each element of the vector sources into the program object.

In the C version example that can be seen in listing 2.46, the program object is created using the function clCreateProgramWithSource. The program is created in a given context. The OpenCL program source can be in multiple memory regions. This is allowed by the third parameter (here, it is appsource), that is, an array of pointers to string buffers. The second parameter (here, it is 1) passes the number of program fragments. In the example, there is just a pointer to the array of characters because this code loads only one string array. The fourth parameter is an array of size_t values that determines the size of the corresponding string buffers. The last parameter is an error code.

C++ implementation (listing 2.47) also reads the whole file into a memory buffer, but this time the sizes and the strings are stored into a vector and inserted into a sources object; the OpenCL data type for sources is cl::Program::Sources. The program is created by the constructor cl::Program that takes the context and sources. It also produces the program object, which does not yet contain any kernels that can be executed. For the loading of binary program representation, please refer to section 2.12.3.