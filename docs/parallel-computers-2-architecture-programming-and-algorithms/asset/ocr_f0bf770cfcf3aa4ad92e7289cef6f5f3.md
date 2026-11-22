iteration and read only memories (roms), which supplied the first approximation.

The 48-bit word, used historically by Burroughs, has 36 bits of significant mantissa giving a precision of 10 - 11 decimal digits. An 11-bit binary exponent gives a range of ± 10^30. Double-length accumulators and registers permit the hardware implementation of double-precision arithmetic.

The parallel memory in the BSP array section contained 17 memory banks, with a cycle time of 160 ns. 17 is the next highest prime number greater than 16 (the number of processors). This arrangement when coupled with full connection networks provides conflict-free access to all linear vectors, provided that the increment between elements in memory is not a multiple of the prime number, 17. This access technique has been described in §3.3.8.

The connection networks used in the BSP were full crossbar switches and contained error detection and correction logic. These switches also had a cycle time of 160 ns.

Vector instructions processed by the array control unit could have from one to four operations (one to five sets of operands) producing a single vector or scalar result. The use of such high-level instructions enabled more optimisation in the use of the hardware, not only in register usage but in matching templates to maximise the overlap through the pipeline. It can be seen that an overall balance of the elements of the pipeline was achieved for triadic operations, e.g.

A = B op C op D.

Here the four memory references of 160 ns and two operations (+, - or *) at 320 ns can be fully overlapped. However, the input and output routing networks contain some slack, using only three and one of the four cycles respectively.

The BSP was designed as a high-level language processor (FORTRAN), which provided hardware optimisations and transformations of user code at run time. A complicated control processor was necessary to maintain a high loading of the pipeline network:

+   (a) fetch operands;
+   (b) align operands;
+   (c) perform operation;
+   (d) align results;
+   (e) store results.

From the FORTRAN language viewpoint, the construct most likely to optimise the use of multiple arithmetic units is a nested set of DO loops. In fact BSP vector operations are based on one or two nested DO loops.