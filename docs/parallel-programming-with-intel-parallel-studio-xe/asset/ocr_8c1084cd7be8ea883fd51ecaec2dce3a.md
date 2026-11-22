which are responsible for slowing down the program. These errors are caused by multiple threads reading and writing the same data variables simultaneously — always a potential cause of trouble.

# Checking for Errors

You can find data races and deadlocks by using Intel Parallel Inspector XE. It is recommended that you perform any error checking on the debug version of the program, not the Release version. Building in the Release version will carry out optimizations, including in-lining, which may accidentally hide an error. Using the debug build also means that the information reported by Inspector is more precise and more aligned with the actual code written.

Running an Inspector analysis is a lot slower than just running the program normally. As with Amplifier, you should reduce the running time by reducing loop counts and using small data sets.

To check for errors, follow these steps:

+   1. Change the solution configuration to be a debug version, but don't rebuild just yet.

+   2. Because Inspector is slow, reset VERYBIG to just 1000, and reduce the outer loop to be just 1:

```
// repeat experiment several times
for(int i=0; i++; )
for(int j=0; j++; )
```

Errors found in the first iteration of the loop will just be repeated in further loops, so there is no point in having more loops.

+   3. Add the dependency winmm.lib to the linker, as in the Release version, and set it for no optimization. Of course, for a debug build any optimizations will be ignored, even if their options are set.

+   4. Rebuild the application.

+   5. Launch Inspector XE from the toolbar, and select New Analysis (Figure 3-13).

![](bbox=[0.164, 0.631, 0.73, 0.817])

FIGURE 3-13: Selecting a new Inspector analysis

+   6. In Inspector's configuration window, select the analysis type Locate Deadlocks and Data Races (Figure 3-14).