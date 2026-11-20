# CMakeLists.txt

```
1 # Specify minimum required version of CMake.
2 cmake_minimum_required(VERSION 3.1 FATAL_ERROR)
3
4 # Specify project and enable the C++ language.
5 project(cgal_demo LANGUAGES CXX)
6
7 # Find the required CGAL package.
8 find_package(CGAL REQUIRED)
9
10 # Specify directories for header files.
11 include_directories(${CGAL_INCLUDE_DIRS})
12
13 # Specify libraries for linking.
14 link_libraries(${CGAL_LIBRARY} ${GMP_LIBRARIES})
15
16 # Add a program target called orient_test.
17 add_executable(orient_test orient_test.cpp)
```