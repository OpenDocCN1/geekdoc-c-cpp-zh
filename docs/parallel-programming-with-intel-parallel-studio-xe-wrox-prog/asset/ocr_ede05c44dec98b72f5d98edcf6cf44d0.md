Note that within all the project files, the following type definitions have been used:

```
typedef float ftype; // set ftype to be single precision data
typedef f32 FTYPE; // set FTYPE to be ArBB single precision data
```

# ACTIVITY 15-3: IDENTIFYING THE KERNEL

In this activity you adapt the driver code to use ArBB. It is important that you have first completed Activity 15-2.

+   1. Open the driver.cpp file.

+   2. Rename fitTracks to fitTracksArBB.

+   3. Disable the contents of the new fitTracksArBB function with a #if 0:
+   void fitTracksArBBEntry(...)
+   {
+   ... #if 0
+   ...
+   #endif
+   }

+   4. Create a new fitTrackArBBEntry function:
+   void fitTracksArBBEntry( I32 vSize, TracksArBB<FTYPE> vTracksArBB,
+   StationsArBB<FTYPE> vStationsArBB,
+   dense< array<FTYPE, 6> > fVtV,
+   dense< array<FTYPE, 15> > aVtC )
+   { }

+   5. Replace the function prototypes in driver.cpp with the function prototypes found in lines 10–29 of Listing 15-7.

+   6. Move the contents of fitTracksArBB into fitTracksArBBEntry (that is, everything you disabled in step 2, including the #if 0 ... #endif statements).

+   7. Add two new header files:
+   #include "classes.h" // Main Kalman filter classes
+   #include "arbb_classes.h" // Added classes for parallel driver
+   #include "arbb.hpp" // Added for ArBB namespace data

+   8. Build the project:
+   nmake -f Makefile=WIN32

There should be no errors. You should be able to run the executable, but it will print out only the introductory information.

# Allocating and Binding

Each of the new ArBB classes now needs to be instantiating, and the original data bound to this new instantiation. This binding is carried out in driver.cpp, in the function fitTracksArBB. You can try out the allocating and binding for yourself in Activity 15-4.