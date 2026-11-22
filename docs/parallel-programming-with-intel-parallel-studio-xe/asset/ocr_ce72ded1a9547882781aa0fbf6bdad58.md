Table 6-3 shows the results of profiling the Mandelbrot program x1.exe with inlining enabled. The biggest hotspots are the three loops at the top of the table. Time refers to the time the loop takes including any function calls. Self time refers to the time the loop takes without including any called functions.

The first loop at mandelbrot.cpp:19 is reported as being in the main function, but this is not true. The cause of the apparent error is that the function in which the loop resides has been inlined. Using the options /Qopt-report-phase ipo_inl and /Qopt-report-routine:main shows that the nested function calls to CalcMandelbrot(), SetZ(), and Mandelbrot() have all been inlined:

```
-> INLINE: ?mandelbrot@YAXXZZ(2905) (isz = 71) (sz = 74 (31+43))
 -> INLINE: ?SetZ@YAXHHM@Z(2906) (isz = 51) (sz = 62 (19+43))
 -> INLINE: ?CalcMandelbrot@YAXMM@Z(2907) (isz = 26) (sz = 36 (17+19))
```

+   4. Rebuilding the application with inlining disabled (using the /Ob0 option) improves visibility but has a huge impact on the WriteMandelbrot() function. Instead of taking fewer than 4 seconds to complete, it now takes more than 40 seconds. Table 6-4 shows the loop analysis with inlining disabled.

+   5. The next thing to decide is which loop should be made parallel. Two criteria are important:
+   > There should be a decent number of iterations of the loop.
+   > The individual loops should do a reasonable amount of work.

As shown in Table 6-4, two loops have a large number of iterations, ppnt.cpp:12 and mandelbrot.cpp:32. Both have a self time of around 1 percent, which translates to about a third of a second — this is plenty of work to consider making parallel. You can view the exact value in the loopprofileviewer.

There are other considerations, such as loop dependencies, to take into account when it comes to implementing the parallelism. At this stage, however, the only task is to identify the hotspots.

# Overhead Introduced by Profiling

Using the profiling option of the compiler adds an overhead to the run time. Table 6-5 records the time taken for each type of profiling. On the Mandelbrot program, with all the profiling options enabled, the program runs twice as slow as when no profiling is carried out.

| TYPE OF PROFILING | TIME | SPEEDUP |
|---|---|---|
| No profiling | 5.638 | 1 |
| Functions | 7.953 | 0.71 |
| Functions and outer loops (time) | 10.68 | 0.53 |
| Functions and outer loops (time and count) | 10.86 | 0.52 |
| Functions and all loops (time) | 10.98 | 0.51 |
| Functions and all loops (time and count) | 11.25 | 0.50 |