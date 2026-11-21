
## Attempt to Compare C-to-C and Java-to-Java Method Calling

![](img/81c9dc4f446215f3827ad5c523130d89_80_0.png)

### Figure 4-5. C-to-C and Java-to-Java Call Times

## 4.4 Calling from C to Java

This section has assumed that Java would be used as the manager and controller of compute methods that were implemented in C. It may be necessary to have the main program written in C and invoke Java as a “side-kick” that handles selected tasks. The developer can start a JVM from C using existing JNI methods. They can also invoke Java code from C using JNI.

There are a few resources for how C code can be written to do low-level JNI including Oracle’s Invocation API documentation 45 and IBM® developerWorks® tutorial 46. There were no tools, however, to simplify this (such as the way that BridJ simplifies calling C from Java). A tool was written to help start the JVM and to instantiate static public Java methods with simple arguments. The CShimToJava 47 tool has been released to the public domain for the benefit of others.

## 4.5 Summary of Tools and Libraries for Calling from Java to C

Five tools with their corresponding libraries were tested for making calls from Java to C; JNI, JNA, BridJ, SWIG, and HawtJNI.

45 Oracle, The Invocation API, < http://docs.oracle.com/javase/6/docs/technotes/guides/jni/spec/invocation.html >
46 IBM developerWorks, Java programming with JNI, < http://www.ibm.com/developerworks/java/tutorials/j-jni/section3.html >
47 C Shim To Java, < http://cshimtojava.sourceforge.net >

The fastest way to call C from Java is to manually code a JNI proxy class that accepts the Java call and mediates the call to the C method. JNA is well known to be slow and the findings here confirm that. HawtJNI performs better than JNA but not as well as BridJ and SWIG.

BridJ and SWIG are the fastest overall. BridJ is faster and is platform independent within the platforms supported by BridJ. SWIG is slower, and more difficult to learn and work with, but yields interfaces that can be compiled for any platform that has C. SWIG, however, has great potential for customization, which means that with sufficient work it could ultimately be faster than BridJ.

If an application is being developed on a platform supported by BridJ, the best strategy may be to generate the BridJ-based glue using JNAerator. If call times are too slow and if the data (either arrays or structs) is native, then the developer can modify the Java proxy to utilize BridJ's @Ptr mechanism.

If the platform is not supported by BridJ then there are two options. If the data is primarily array data, JNI can be used “by rote” which yields the ultimate in speed. If there are C structures involved, then SWIG facilitates working with those.

Table 4-2 summarizes the pros and cons of these technologies along with this investigator’s assessment of ease of use for working with array-based data.

### Table 4-2. Comparison of Bridging Tools

| | Pros | Cons | Investigator's Ranking of Ease of Use (1 = Easiest) |
|---|---|---|---|
| Manual JNI | • Gives complete control over what data is read-only and what is read/write | • C method arguments must be modified to implement JNI conventions or a proxy class must be manually written.<br>• JNI code must be recompiled and linked for every different target platform and O/S. | 4 |
| JNA | • Easiest to use<br>• Platform independent deployment | • Slowest | 1 |
| BridJ | • Allows data to be allocated natively.<br>• Utilizes existing .h files to generate a Java proxy class to the native API.<br>• Cleans up native data when the Java proxy is reclaimed.<br>• Fastest out-of-the-box behavior on a variety of tests. | • The automated way to generate the proxy API class with does not generate the fastest way to pass array data<br>• Supports a fixed set of operating systems and hardware platforms | 2 |
| SWIG | • Allows data to be allocated natively.<br>• Can generate interfaces for many languages in addition to Java<br>• Very fast | • Does not include C-side memory cleanup out-of-the-box.<br>• Requires a separate SWIG-unique interface definition file<br>• Generated C code must be compiled and linked for every different target platform and O/S. | 5 |

This page intentionally left blank.

## 5 Java, Graphics Processing Units, and OpenCL™

GPUs offer significant speed benefits for many types of computations. OpenCL⁴⁸ provides a versatile way to program a variety of vendor GPUs on a variety of hardware and operating system platforms. The specification for versions 1.0, 1.1, and 1.2 of the API can be found at the Khronos Group’s web site.⁴⁹ The power and availability of GPUs suggest that the GPU is not an option but is instead a critical part of the high performance computing toolbox.

OpenCL is not the only way to use GPUs but it is a key way. The reader may be interested in investigating projects such as Aparapi⁵⁰ and Rootbeer⁵¹ that simplify or eliminate explicit GPU kernel creation and invocation. These were not tested or evaluated in this study. This study is based on a more traditional use of OpenCL.

There are several Java libraries that provide access to OpenCL. Some just implement the C OpenCL API leaving the Java developer to worry about memory pointer details. Others provide greater abstraction and greater type safety. Table 5-1 and Table 5-2 identify four Java alternatives. The tables provides a brief summary of key aspects of each alternative.

Several of the alternatives use java.nio (NIO) direct data buffers to hold array data for OpenCL kernels natively. NIO does not provide a direct way to release native memory once it has been allocated. NIO buffers were designed so that the garbage collector could eventually reclaim the memory when there were no more references to them. However, since the garbage collector tends to wait until the Java heap is mostly full and since native memory is not on the heap, it may take a while for the garbage collector to reclaim unreferenced NIO buffers.

There appear to be ways to work around the NIO buffer deallocation problem⁵² by making direct calls into non-public Java classes. These may not work on all Java implementations. If NIO buffer storage is the only option for array data then the best approach is to allocate all the required buffers once and then reuse them throughout the life of the application. This is a good idea anyway to reduce memory fragmentation and to minimize garbage collector work.

48 OpenCL is a trademark of Apple, Inc. and is used under license by Khronos Group.
49 “OpenCL - The open standard for parallel programming of heterogenous systems.” <http://www.khronos.org/opencl/>
50 Aparapi converts Java bytecode to OpenCL at run time and executes it on the GPU. See <http://code.google.com/p/aparapi/>.
51 Rootbeer is a graphics processor unit (GPU) compiler that analyzes standard Java bytecode and produces Compute Unified Device Architecture (CUDA)-based GPU code. See <https://github.com/pcpratts/rootbeer1/>.
52 For ways to work around the inability to free NIO direct buffers see <http://stackoverflow.com/questions/8462200/examples-of-forcing-freeing-of-native-memory-direct-bytebuffer-has-allocated-us>.

| Library | Summary |
| :--- | :--- |
| **JOCL (jocl.org)** | * http://www.jocl.org/downloads/downloads.html<br>* OpenCL 1.1<br>* Implements the C OpenCL interface almost verbatim via a org.jocl.CL object that is directly backed by JNI.<br>* The developer must check error return codes as with native OpenCL.<br>* The developer stores array data using java.nio direct/native buffers. An org.jocl.Pointer object then wraps the nio buffer data and is used in the API to OpenCL (for example to pass to the clSetKernelArg() method).<br>* Platform binaries available for Win 64, Win 32, Mac x86_64, Linux x86, Linux x86_64. |
| **Java OpenCL (jogamp.org)** | * http://jogamp.org/jocl/www/<br>* OpenCL 1.1<br>* Implements an object-oriented abstraction of OpenCL that may simplify usage for developers not already familiar with OpenCL. Kernels are invoked via the com.jogamp.opencl.CLCommandQueue class using methods that are named a little differently than in the OpenCL spec.<br>* Checks OpenCL return error codes. Invokes a com.jogamp.opencl.CLErrorHandler that is coded and registered at run time by the developer.<br>* Has a parameterized com.jogamp.opencl.CLBuffer object that represents an OpenCL cl_mem buffer. A CLBuffer can be based on any of the java.nio buffer types, ByteBuffer, DoubleBuffer, ..., etc. The CLBuffer can move data from indirect NIO buffers to the native side. It can also use direct NIO buffers. The CLBuffer can be released but does not result in immediately freeing the associated native memory other than as is normally done by NIO.<br>* Platform-dependent versions for android, Linux x64, Linux ARMv7, Linux i586, MacOS X, Solaris x64, Solaris 586, Windows x64, Windows i586 |
