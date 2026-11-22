+   #include <mmsystem.h>, because it holds the prototype of the library function timeGetTime().

+   const long int VERYBIG 100000, which sets a constant that is used to control the number of times the main work loop will repeat. This is the controlling variable, which you can alter to vary the amount of work to be carried out, and therefore the length of time taken. This is shown as 100000.

# Running the Serial Example Program

Before you undertake any parallelism, it is a good idea to build and run the existing serial version of the program. This gives a benchmark for the application and also shows what the output should look like. After parallelization, you should always check that the output of the program remains the same as for the serial version.

# Creating the Project

To create a new project in Microsoft Visual Studio, perform the following steps:

+   1. Create a new project in Microsoft Visual Studio; it should be an empty console application project with no precompiled headers. Add a new C++ code file and paste the code from Listing 3-1.
+   
+   2. Select the Release version of the project in the drop-down box at the top of the screen (Figure 3-2).
+   
+   3. Add an additional library so that timeGetTime() can be used. Select Project Properties and add the library name winmm.lib to the Additional Dependencies fields of the Linker Input category (Figure 3-3).
+   
+   4. Select Project Properties and make sure Optimization is set to Maximum Speed (Figure 3-4).

> To avoid compilation errors from being produced when Cilk Plus reducers are used later in this chapter, it is important that the file extension is .cpp, not .c.

![](bbox=[0.2, 0.75, 0.73, 0.88])

FIGURE 3-2: Selecting the Release configuration