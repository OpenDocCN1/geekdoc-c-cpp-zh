# ACTIVITY 6-1: BUILDING THE EXAMPLE APPLICATION

In this activity you build and run the Mandelbrot program.

+   1. Copy the source code in Listing 6-1 and place each script in a separate file.

+   2. Open an Intel Parallel Studio XE command prompt.

+   3. Build the program with the following command:

```
icl /O2 /Qipo wtime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-1.exe
```

+   4. Run the program you have just created and record the time taken.

```
6-1.exe
```

+   5. Examine the generated default.ppm file with a PPM viewer.

# Instructions for Linux Users

All the activities in this chapter can be carried out on a Linux platform, but you'll need to use the Linux compiler icc instead of icl. You will also need to find the equivalent Linux compiler options by following the instructions in the section “A Note for Linux Users.”

# SOURCING THE COMPILER AND AMPLIFIER XE

To make the Parallel Studio XE tools available from a shell, source the following scripts (or add the commands to your .bash_profile):

```
source /opt/intel/composerxe/bin/compilervars.sh intel64
source /opt/intel/vtune_amplifier_xe/amplxe-vars.sh
source /opt/intel/inspector_xe/inspxe-vars.sh
```

This assumes you've installed Parallel Studio XE in the default location.

# VIEWING THE PPM FILE

Your Linux systems should have a default PPM viewer installed, such as gthumb, eog, or gwenview.

# HOTSPOT ANALYSIS USING THE INTEL COMPILER

A well-kept secret is that the Intel compiler has its own profiler and viewer. These are different products from Amplifier XE and rely on the compiler instrumenting your code.