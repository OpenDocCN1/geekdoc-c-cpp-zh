# TABLE 2.9 Performance of a selection from the Livermore and LINPACK benchmarks on the FPS-164, 264 and FPS-164/MAX. Figures are Mflop/s for 64-bit arithmetic.

| Problem | FPS-164 | FPS-264 | FPS-164/MAX |
| :--- | :--- | :--- | :--- |
| Theoretical peak performance | — | — | 33(1) |
| | — | — | 99(4) |
| | 11 | 38 | 341(15) |
| $(r_c, n_{1/2})$ FORTRAN §1.3.3 | (1.07, 5) | — | — |
| Livermore 3 inner product | 3.0* | — | — |
| Livermore 6 tridiagonal | 1.1* | — | — |
| Livermore 14 particle pusher | 1.5* | — | — |
| LINPACK* FORTRANb n = 100 | 1.4 | 4.7 | — |
| Assemblerc inner loop n = 100 | — | — | 6(1)* |
| Matrix-vectord best assembler n = 300 | — | — | 15(1)b |
| | | | 26(4)b |
| | 8.7 | 33 | — |

+   a Solution of linear equation using DGEFA and DGESL for matrices of order 100 (Dongarra et al 1979).
+   b All FORTRAN code (Dongarra 1985).
+   c BLAS routines optimised in assembler (Dongarra 1985).
+   d FORTRAN matrix-vector method of Dongarra and Eisenstat (1984). Matrix code 300. Best reported assembler (Dongarra 1985).
+   e Gustafson 1985.
+   f Number of MAX boards used in parentheses.
+   g FPS 1985b.
+   h Dongarra 1986.

to all the multipliers. The clock period of the MAX board is the same as the FPS-164 main cpu, namely 182 ns, hence each board has a peak performance of 22 Mflop/s. The logic of the FPS-164/MAX is implemented in cmos vlsi,