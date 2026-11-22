+   - CPRUN Start CPFORTRAN program running on CP.
+   - EXPUT Start data transfer from host to FPS-5000.
+   - EXGET Start data transfer from FPS-5000 to host.
+   - APWAIT Wait for data transfer and cp program to stop.
+   - APWD Wait for data transfer to stop.
+   - APWR Wait for cp program to stop.

# (ii) Synchronisation of the acs by the cp

The following routines run on the cp, and control the acs.

+   - XPSEL Select the XP-32 for subsequent XPWAIT.
+   - XPRUN Start program running in selected XP-32.
+   - XPWAIT Wait for selected XP-32 to finish.
+   - XPSTAT Obtain status of XP-32.

# (iii) Data transfer to and from scm

The following routines run on the XP-32s, and transfer data prior to and after calculation.

+   - XPDMAR Transfer data between scm and lmd.
+   - XTMDMA Transfer data between scm and tcm.
+   - rx = 2 Mop/s
+   - XPISNC Wait for transfer (or arithmetic) to finish.

# (iv) Arithmetic within the XP-32

The following XPMLIB routines run on the XP-32 and perform arithmetic on data in the lmd of the XP-32.

+   - ZVMUL(IA, IB, IC, N) Element-by-element vector dyadic multiply of A*B to C, N elements (rx = 4 Mflop/s, n112 = 33).
+   - ZVDIV(IA, IB, IC, N) Element-by-element vector divide (rx = 0.5 Mflop/s, n112 = 9).
+   - ZVSASM(IA, IB, ID, IC, N) One-vector triad, vector scalar add scalar multiply: C = (A + b)*d (rx = 12 Mflop/s, n112 = 56).