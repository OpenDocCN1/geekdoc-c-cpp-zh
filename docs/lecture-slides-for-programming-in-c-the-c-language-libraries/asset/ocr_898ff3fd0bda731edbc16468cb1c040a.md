# CMakeLists.txt

```
1 cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
2 project(boost_example LANGUAGES CXX)
3 
4 # Find the required libraries (i.e., POSIX threads and Boost).
5 set(Boost_USE_MULTITHREADED ON)
6 find_package(Threads REQUIRED)
7 find_package(Boost 1.54.0 REQUIRED COMPONENTS log)
8 
9 # Define a program target called my_app.
10 add_executable(my_app main.cpp)
11 
12 # Set the includes, defines, and libraries for the my_app target.
13 target_include_directories(my_app PUBLIC ${Boost_INCLUDE_DIRS})
14 target_compile_definitions(my_app PUBLIC "-DBOOST_LOG_DYN_LINK")
15 target_link_libraries(my_app ${Boost_LIBRARIES}
16  ${CMAKE_THREAD_LIBS_INIT})
```