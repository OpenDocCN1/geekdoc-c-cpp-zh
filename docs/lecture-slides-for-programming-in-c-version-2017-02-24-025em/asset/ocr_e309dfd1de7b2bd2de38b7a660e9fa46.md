# CMakeLists.txt

```
1 cmake_minimum_required(VERSION 3.1 FATAL_ERROR)
2 project(opengl_example LANGUAGES CXX C)
3
4 # Find the required libraries (i.e., OpenGL and GLUT).
5 find_package(OpenGL REQUIRED)
6 find_package(GLUT REQUIRED)
7
8 # Hack needed for some systems.
9 if (NOT GLUT_Xmu_LIBRARY OR NOT GLUT_Xmi_LIBRARY)
10     if (NOT GLUT_Xmu_LIBRARY)
11         set(GLUT_Xmu_LIBRARY "")
12     endif()
13     if (NOT GLUT_Xmi_LIBRARY)
14         set(GLUT_Xmi_LIBRARY "")
15     endif()
16     set(GLUT_LIBRARIES "${GLUT_glut_LIBRARY}")
17 endif()
18
19 # Set include directories and libraries.
20 include_directories(${GLUT_INCLUDE_DIR}
21 ${OPENGL_INCLUDE_DIR})
22 link_libraries(${GLUT_LIBRARIES} ${OPENGL_LIBRARIES})
23
24 # Define program target.
25 add_executable(trivial trivial.cpp)
```