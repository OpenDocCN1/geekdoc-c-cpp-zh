+   +-include/ - QP platform-independent header files
+   | +-qsp.h - QS platform-independent header file (used by QSPY)
+   +-tools\ - Tools directory
+   | +-qspy\ - QSPY host application
+   | | +-include\ - platform-independent include
+   | | +-dict.h - dictionary class header file
+   | | +-getopt.h - command-line option parser
+   | | +-hal.h - Hardware Abstraction Layer header file
+   | | +-qspy.h - QSPY host header file
+   | | +-qpp\ - platform-independent sources (C++)
+   | |   | +-dict.cpp - dictionary class implementation
+   | |   | +-getopt.c - command-line option parser
+   | |   | +-main.cpp - main() entry point
+   | |   | +-qspy.cpp - QSPy parser
+   +-linux\ - Linux version of QSPY
+   | +-gnu\ - GNU compiler
+   | | +-dbg\ - debug build directory
+   | | +-rel\ - release build directory
+   | | +-com.cpp - serial port HAL for Linux
+   | | +-tcp.cpp - TCP/IP port HAL for Linux
+   | | +-Makefile - make file to build QSPY for Linux
+   +-win32\ - Win32 (Windows) version of QSPY
+   | +-mingw\ - MinGW compiler (GNU)
+   | | +-dbg\ - debug build directory
+   | | +-rel\ - release build directory
+   | | +-qspy.exe - QSPY executable
+   | | +-com.cpp - serial port HAL for Win32
+   | | +-tcp.cpp - TCP/IP port HAL for Win32
+   | | +-make.bat - Simple batch script to build QSPY
+   +-vc2005\ - Visual C++ 2005 toolset
+   | +-Debug\ - debug build directory
+   | +-Release\ - release build directory
+   |   | +-qspy.exe - QSPY executable
+   |   | +-com.cpp - serial port HAL for Win32
+   |   | +-tcp.cpp - TCP/IP port HAL for Win32
+   |   | +-qspy.sln - Visual C++ Solution to build QSPY for Win32
+   +-matlab\ - MATLAB scripts
+   | +-qspy.m - MATLAB script to import the QS data into MATLAB
+   | +-dpp.spy - Example of a QS binary file from DPP application
+   | +-philo_timing.m - example MATLAB script to generate timing diagrams
+   |   |             for the DPP example