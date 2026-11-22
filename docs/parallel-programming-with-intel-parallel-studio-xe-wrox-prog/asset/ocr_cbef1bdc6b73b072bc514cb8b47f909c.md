This results in the loop being both vectorized and parallelized, with the following messages:
C:\Test.cpp(42) : (col. 4) remark: LOOP WAS AUTO-PARALLELIZED.
C:\Test.cpp(42) : (col. 4) remark: LOOP WAS VECTORIZED.

# Using #pragma noparallel

You can use the #pragma noparallel option immediately before a loop to stop it from being auto-parallelized.

Note that both #pragma parallel and #pragma noparallel are ignored unless the /Qparallel option is set.

# PROS AND CONS OF PROFILING WITH THE AUTO-PARALLELIZER

## Pros
- Easy to carry out
- Quickly helps you spot the right places to parallelize
- Auto-parallelized loop can be compared with your own manually implemented parallelism

## Cons
- Can easily be confounded by nontrivial code
- Difficult to identify loops when IPO is enabled

+   # ACTIVITY 6:3: USING THE AUTO-PARALLELIZER TO HELP FIND HOTSPOTS
+   
+   In this activity you enable the Intel compiler's auto-parallelizer and use the location of the successfully parallelized loops to add your own parallel code.
+   
+   1. Make sure you have carried out Activity 6-1. You will need the results of running the application to compare with the results in this activity.
+   
+   2. Rebuild the application, adding the /Qparallel option to enable auto-parallelism, and the /Qpar-report2 option to tell the compiler to generate a report:
+      ```
+      icl /Zi /O2 /Qipo qtime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-3.exe \
+      /Qparallel /Qpar-report2
+      ```
+   
+   3. Examine the messages from the compiler. You should find that one of the loops has been auto-parallelized.
+   
+   4. Run 6-3.exe. Calculate the speedup compared to 6-1.exe, which you created in Activity 6-1. The application should be faster.