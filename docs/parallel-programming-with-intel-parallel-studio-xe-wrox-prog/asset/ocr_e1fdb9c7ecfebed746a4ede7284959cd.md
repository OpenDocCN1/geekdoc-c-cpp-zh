# PARALLELIZING THE TRACK-FITTING CODE

In the case study, a serial version of a track-fitting benchmark was parallelized using ArBB.

# Adding Array Building Blocks to Existing Code

Figure 15-8 shows the steps to convert a serial program into a parallel ArBB program:

+   1. The kernel signature (that is, function prototype) of the entry point to the ArBB code is established. The code in the diagram is cut down, but you can see that the parameters to the function have new types.
+   
+   2. ArBB containers and variables are defined. Some of these will need to be associated with variables and structures that exist in the coexisting C++ code. The association is done either with `arb::bind(...)` or by employing an ArBB range.
+   
+   3. A call to the kernel signature that was constructed in step 1 is inserted in the appropriate place in the source code. The kernel is called using `arb::call(...)`.
+   
+   4. The contents of the kernel are converted to ArBB.

![](bbox=[0.05, 0.45, 0.65, 0.82])

FIGURE 15-8: Converting a serial program to a parallel ArBB program

In the “Hands-On Project” section later in this chapter, you apply these steps to the filter driver code.