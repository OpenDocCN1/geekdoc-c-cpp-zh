# 1.7.3 CREATING A DYNAMIC LIBRARY WITH CMAKE

The process for creating a dynamic library is almost the same as for a static library:

+   1. Preparation: As before, prepare your source files. We'll continue with `file1.cpp` and `file2.cpp`.

+   2. CMakeLists.txt: Your `CMakeLists.txt` should look something like this:

cmake:

```
cmake_minimum_required(VERSION 3.10)
project(MyDynamicLibrary)
add_library(my_dynamic_lib SHARED file1.cpp file2.cpp)
```

Here, `SHARED` tells CMake to create a dynamic library, instead of a static one.

+   3. Build: Build your library with the following commands:

bash:

```
mkdir build
cd build
cmake ..
```