```
cmake_minimum_required(VERSION 3.10)
project(MyApplication)

# Add the directory with the .h files to the include path
include_directories(path/to/headers)

add_executable(my_app main.cpp)

# Add the directory with the .so or .dll files to the linker path
link_directories(path/to/library/files)

target_link_libraries(my_app my_dynamic_lib)
```

# 3. Build: Build your application with the following commands:

bash:

```
mkdir build
cd build
cmake ..
make
```

Your application, `my_app`, is now built and linked with `my_dynamic_lib`.

That's all there is to creating and using static and dynamic libraries with CMake. Experiment with these concepts to deepen your understanding.