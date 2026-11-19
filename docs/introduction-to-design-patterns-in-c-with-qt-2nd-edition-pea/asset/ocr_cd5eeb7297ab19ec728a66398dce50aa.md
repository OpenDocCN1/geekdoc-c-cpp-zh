language, so that it can be executed on a particular computer platform, is handled by a compiler.³

Widespread acknowledgment of the value of code reuse has steadily increased the demand for (and production of) code libraries that store useful, reusable, already compiled code so that programmers can exploit its functionality without having to handle any of its source code. A library module is reused when you #include its header file, which specifies its Application Programming Interface (API), in the appropriate source code module. You have already reused several of these from the Standard Library (e.g., iostream and string) and from Qt (e.g., QString, QTextStream, and QList). When you reuse an item from a library, it is the job of a linker, during the build process, to establish appropriate connections between the item references in your compiled code and the item definitions in the compiled library code. The resulting executable must find and dynamically link to the compiled libraries (called runtime libraries) at runtime. The compiled library code does not need to be incorporated into the executable file because it can be dynamically linked at runtime. This results in smaller executable files and more efficient use of memory.

A lib is a file that contains one or more compiled files (called object files) indexed to make it easy for the linker to locate symbols (e.g., names of classes, class members, functions, variables, etc.) and their definitions. Collecting several object files in a single lib expedites the linking process significantly.

C++ libraries can be packaged in a few different ways:

+   * Open source package
+   * dev package
+   * Runtime library

An open source package is usually distributed as a compressed archive containing all source code and header files plus build scripts and documentation. A dev package, sometimes referred to as a -devel package by Linux package managers, is usually distributed as an archive containing a lib plus its associated header files. This format enables you to distribute a library without its source code. Others can still compile their applications with it. A runtime library, consists of a lib file without its associated

3 The Java compiler produces platform-independent code by compiling Java code to an intermediate state called byte code, which gets translated to machine language by a platform-specific Java Virtual Machine. This arrangement buys the considerable advantage of platform independence at a significant cost in performance.