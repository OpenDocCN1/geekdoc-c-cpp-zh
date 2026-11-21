Or:

```
$ nvcc hello.cu --gencode arch=compute_52,code="compute_52,sm_52" -> \\
```

+   Targeting a Turing device:

```
$ nvcc hello.cu --arch=sm_75
```

Which is shorthand for:

```
$ nvcc hello.cu --arch=compute_75 --code=compute_75,sm_75
```

+   Same as the previous example, without a cubin generation (only PTX):

```
nvcc hello.cu --arch=compute_75 --code=compute_75
```

On Linux platforms, nvcc defaults to using the GNU C/C++ compiler (gcc, or g++). On Windows it defaults to using the command-line version of the Visual Studio C/C++ compiler (cl). The compiler program should be in the executable path. Alternative compilers can be tested with the -compiler-bindir option.

# 6.5 Putting together a CUDA project

The CUDA SDK provides a wealth of sample projects for someone to study CUDA and its application in a large array of domains. Starting a new CUDA project under Linux can be as easy as calling the CUDA C/C++ Project wizard in the Eclipse IDE. Starting with SDK 11, CUDA support can be installed in Eclipse using the SDK-bundled plugin, instead of the previously provided Night IDE (an Eclipse derivative). The process is documented in the ${CUDA}/doc/pdf/Nsight Eclipse Plugins Installation Guide.pdf file, or at https://docs.nvidia.com/cuda/nsighttee-plugins-install-guide/index.html. Windows users can also use Microsoft Visual Studio for working with CUDA.

With the latest CUDA plugin, Eclipse can import an existing CUDA sample project inside a newly created one, allowing for easy experimentation. The process to do this is shown in Fig. 6.6.

For programmers with a more hands-on approach, there is also the possibility of working with a makefile, an arrangement that makes it easier to integrate together a multitude of tools (e.g., MPI, threads, etc.) without the explicit support of an IDE. In this section we will explore this option, as it also enables a closer understanding of the process of building a CUDA application.