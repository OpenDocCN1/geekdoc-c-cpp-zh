# 5 Java, Graphics Processing Units, and OpenCL™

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