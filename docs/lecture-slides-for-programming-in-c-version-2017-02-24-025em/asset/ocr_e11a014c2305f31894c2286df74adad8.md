# Manually Building hello Program

+   - numerous ways in which `hello` program could be built
+   - often advantageous to compile each source file separately
+   - can compile and link as follows:
+     1. compile source code file `hello.cpp` to produce object file `hello.o`:
+        `g++ -c hello.cpp`
+     2. link object file `hello.o` to produce executable program `hello`:
+        `g++ -o hello hello.o`
+   - generally, manual building of program is quite tedious, especially when program consists of multiple source files and additional compiler options need to be specified
+   - in practice, we use tools to automate build process (e.g., CMake and Make)