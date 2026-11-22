lack of function prototypes, and missing return types in the function definitions. All of these problems have to be fixed before the code can be successfully compiled.

In the next two parallelization attempts, the C++ version of the benchmark is used, first using OpenMP and then using Cilk Plus.

# ACTIVITY 16-4: BUILDING THE C++ VERSION OF DHRYSTONE

In this activity you perform a system-wide analysis to see how well the programs are running on your machine. You can run this activity on Linux or Windows.

+   1. Navigate to the 16-4-CPPFILES folder:
+      cd 16-4-CPPFILES

+   2. Repeat steps 2 to 6 of Activity 16-1.

# Attempt Three: Wrapping the Application in a C++ Class

Moving to C++ means that it becomes relatively easy to wrap the whole Dhrystone application in a single class and then instantiate multiple instances of the class in its own thread. By doing this, fewer code changes should be needed. The steps are as follows (see Figure 16-12):

+   1. A class is declared in dhry_1.cpp that encapsulates the complete source code.

+   2. dhry_2.cpp is incorporated into dhry_1.cpp by way of an #include statement.

+   3. A new file, driver.cpp, is written that pulls in dhry_1.cpp via an #include statement.

+   4. Within an OpenMP for loop, multiple instances of the new class are created. The loop is designed to iterate the same amount of times as the number of threads available.

+   5. The dhystone::main() method is called with each iteration of the loop.

![](bbox=[0.13, 0.67, 0.68, 0.91])

FIGURE 16-12 The steps to wrap the application