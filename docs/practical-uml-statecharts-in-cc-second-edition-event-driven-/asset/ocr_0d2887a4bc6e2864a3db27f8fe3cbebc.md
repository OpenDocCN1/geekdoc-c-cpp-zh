```
32 0 382343694 382343546 9 0
1 382343546 308544589
4 0 382343546 308544589
....
33 382344192 382344044
37 528197 382344192 10 382344044
14 582808 10 382344044 0 0 0 5 5
33 382343860 382343712
37 528222 382343860 10 382343712
14 528234 10 382343712 0 0 0 5 5
42 528249 1 255
17 528262 10 382344044 0 0
28 528276 3 8
24 528287 382343384 9 9
14 528299 8 382344376 1 0 5 5
27 528312 8 382344376 1 1
28 528333 4 4
24 528343 382343384 8 8
26 528355 4 1
14 528367 4 382344210 1 1 5 5
14 528379 4 382344044 1 2 5 5
14 528391 4 382343878 1 3 5 5
14 528403 4 382343712 1 4 5 5
14 528415 4 382343546 1 5 5 5
....
```

The QSPY MATLAB file is stored in portable ASCII format for cross-platform portability, but is really not intended to be human-readable. The purpose of Listing 11.13 is simply to demonstrate that the data is mostly numerical, with the only exception of the “dictionary” entries, which actually are stored as MATLAB commands.

The MATLAB output file shown in Listing 11.13 contains all the trace records formatted for MATLAB. However, the various records at this stage are still in the same order as they were produced in the target and don’t yet form proper MATLAB matrices, which are the most natural way of representing data within MATLAB.

# 11.5.3 MATLAB Script qspy.m

The MATLAB script qspy.m, located in the directory <qp>/qpc/tools/qspy\matlab\, is designed to read the QSPY MATLAB file and sort the different records into various MATLAB matrices for subsequent analysis. In Section 11.5.1, I described how to invoke the script from MATLAB. Here I discuss the qspy.m script itself, which is shown in Listing 11.14.