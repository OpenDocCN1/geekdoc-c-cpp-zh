# # ACTIVITY 15-6: IMPLEMENTING THE KERNEL

In this activity you adapt the driver code to use ArBB. It is important that you have first completed Activity 15-5. Note that you are now editing the fitTracksArBB-Entry function.

+   1. In the driver_cpp file, add the call to the Kalman filter:
+      > Delete the #if 0 ... #endif clause (and its contents) in the fitTracks-ArBBEntry function.
+      > Copy lines 174 to 187 of Listing 15-7 into the end of the fitTracks-ArBBEntry function.
+   2. Extrapolate the track starting points by copying lines 188 to 217 of Listing 15-7 into the end of the fitTracksArBBEntry function.
+   3. Load the new values back into the C structures by copying lines 218 to 244 of Listing 15-7 into the end of the fitTracksArBBEntry function.
+   4. Build the project:
+      nmake -f Makefile-WIN32

There should be no errors, and everything should run. Congratulations!

You are now ready to build and run the application, which should produce the output shown in Figure 15-20.

![](bbox=[0.15, 0.62, 0.58, 0.81])

FIGURE 15-20: Results of running the ArBB version of track-fitting software

As before, after outputting some setup information involving magnetic fields and the number of stations and tracks, the timing information is given between the dashed lines. Compared to the serial timings (refer to Figure 15-17), the ArBB version is 42 times faster.