![](bbox=[0.095, 0.115, 0.625, 0.4])

FIGURE 8-17: Revealing the offending code responsible for the P12 problem

# ACTIVITY 8-4: DETECTING MEMORY ERRORS

In this activity you use Inspector XE to detect and analyze some memory errors.

# Building and Running the Program

+   1. Copy the source code in Listing 8-5 into a file named `MemoryErrors.cpp`.
+   2. Open an Intel Parallel Studio XE command prompt.
+   3. Build the program with the following command:

# WINDOWS

```
icl /Qd /Zi MemoryErrors.cpp -D_WINDOWS__ gdi32.lib -o 8-4.exe
```

# LINUX

```
icc -O0 -g MemoryErrors.cpp -o 8-4.exe
```

+   4. Run the program to make sure it works:
+   8-4.exe

# Detecting Memory Problems

+   5. Start the Inspector XE GUI from the command line:
+   inspxe-gui

+   6. Create a new project named Chapter 8-memory:
+   > Select File > New > Project.
+   > In the Project Properties dialog, fill in the application details.