# Swapping the Order of the State and Covariance Matrices

The order of the two-dimensional state and covariance matrices T and C also need to be swapped.
These are empty arrays at this point, so no actual data needs to be transferred. However, you should
create new matrices of the correct order and bind them to appropriate ArBB containers. For
example, the T state matrix has a new matrix, TBuf, which is bound to the container vtT:

```
// define a state array of 6 pointers
ARBB_CPP_ALIGN(ftype *Tbuf[6]);
// reserve array space for each, size number of tracks
for(int i = 0; i < 6; i++ )
{
    Tbuf[i] = (ftype * )arbb::aligned_malloc( sizeof( ftype ) * nT );
}
// define array of 6 dense containers for state matrix
dense_array<FTYPE, 6> > vtT;
// bind to state matrix
bind(vtT, Tbuf[0], Tbuf[1], Tbuf[2], Tbuf[3], Tbuf[4], Tbuf[5]);
```

You should repeat this with the 15-component covariance matrix C, where a new matrix, CBuf,
needs to be created and bound with a new container, vtC.

# ACTIVITY 15-4: ALLOCATING AND BINDING

In this activity you adapt the driver code to use ArBB. It is important that you have
first completed Activity 15-3.

+   1. In the driver.cpp file, bind the track and station variables with their ArBB
+   equivalents by copying lines 91 to 126 of Listing 15-7 into the fitTracksArBB
+   function.
+   
+   2. To swap the order of the covariance and state matrices, copy lines 62 to 90 of
+   Listing 15-7 into the start of fitTracksArBB function.
+   
+   3. To swap the order of the track data, copy lines 40 to 61 of Listing 15-7 into
+   the start of fitTracksArBB function.
+   
+   4. Build the project:
+   nmake -f Makefile-WIN32

There should be no errors. You should be able to run the executable, although it
will print out only the introductory information.

# Invoking the Kernel

The kernel is invoked through a call operation. This new function is passed the ArBB-style data
containers, as follows: