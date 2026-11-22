# 3. Open a command prompt or shell:

+   On Windows, open an Intel compiler command prompt. The path to the command prompt will be similar to the following. (The exact names and menu items will vary, depending on which version of Parallel Studio and Visual Studio you have installed.) Start ▸ All Programs ▸ Intel Parallel Studio XE 2011 ▸ Command Prompt ▸ Intel64 Visual Studio Mode

+   On Linux, make sure the compiler variables have been sourced:
+   $ source /opt/intel/bin/compilervars.sh intel64
+   If you are running a 32-bit operating system, the parameter passed to the compilervars.sh file should be ia32.

# Building and Running the Program

# 4. Build the application intel.noopt.exe using the Intel compiler:

+   Linux
+   make clean
+   make TARGET=intel.noopt CFLAGS= -O0 (Note : this is a capital 'O' followed by zero)

+   Windows
+   nmake clean
+   nmake TARGET=intel.noopt CFLAGS=/Od

# 5. Run the program intel.noopt.exe and record the results. Use the lowest time as the benchmark figure.

Note that if your CPU supports Turbo Boost Technology Mode, you may want to disable it in the BIOS. See your PC's handbook for instructions.

# Step 2: Use General Optimizations

Table 4-3 describes four course-grained optimization switches: /O1, /O2, /O3, and /Ox. These switches are a good starting point for optimizing your code. Each option is progressively more aggressive at the optimizations it applies. The option /O1 generates smaller code than the other options. When you call the compiler without any switches, the compiler defaults to using /O2.

> It's always worth trying all the general options. Sometimes /O2 produces faster code than /O3, and occasionally even /O1 produces the fastest code.