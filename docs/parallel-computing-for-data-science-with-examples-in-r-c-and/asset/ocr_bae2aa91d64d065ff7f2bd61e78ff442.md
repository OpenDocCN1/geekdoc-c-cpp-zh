+   11.3.1 A Log-Based Method . . . . . . . . . . . . . . . . . . . . 235

+   11.3.2 Another Way . . . . . . . . . . . . . . . . . . . . . . . . 237

+   11.4 Implementations of Parallel Prefix Scan . . . . . . . . . . . 238

+   11.5 Parallel cumsum() with OpenMP . . . . . . . . . . . . . . . 239

+   11.5.1 Stack Size Limitations . . . . . . . . . . . . . . . . . . 241

+   11.5.2 Let's Try It Out . . . . . . . . . . . . . . . . . . . . . 241

+   11.6 Example: Moving Average . . . . . . . . . . . . . . . . . . 242

+   11.6.1 Rth Code . . . . . . . . . . . . . . . . . . . . . . . . . 243

+   11.6.2 Algorithm . . . . . . . . . . . . . . . . . . . . . . . . 244

+   11.6.3 Performance . . . . . . . . . . . . . . . . . . . . . . . 245

+   11.6.4 Use of Lambda Functions . . . . . . . . . . . . . . . . . 247

# 12 Parallel Matrix Operations . . . . . . . . . . . . . . . . . . 251

+   12.1 Tiled Matrices . . . . . . . . . . . . . . . . . . . . . . . 252

+   12.2 Example: Snoodoop Approach . . . . . . . . . . . . . . . . 253

+   12.3 Parallel Matrix Multiplication . . . . . . . . . . . . . . . 254

+   12.3.1 Multiplication on Message-Passing Systems . . . . . . . . 255

+   12.3.1.1 Distributed Storage . . . . . . . . . . . . . . . . . . 255

+   12.3.1.2 Fox's Algorithm . . . . . . . . . . . . . . . . . . . . 255

+   12.3.1.3 Overhead Issues . . . . . . . . . . . . . . . . . . . . 256

+   12.3.2 Multiplication on Multicore Machines . . . . . . . . . . . 257

+   12.3.2.1 Overhead Issues . . . . . . . . . . . . . . . . . . . . 257

+   12.3.3 Matrix Multiplication on GPUs . . . . . . . . . . . . . . 258

+   12.3.3.1 Overhead Issues . . . . . . . . . . . . . . . . . . . . 259

+   12.4 BLAS Libraries . . . . . . . . . . . . . . . . . . . . . . . 260

+   12.4.1 Overview . . . . . . . . . . . . . . . . . . . . . . . . . 260

+   12.5 Example: Performance of OpenBLAS . . . . . . . . . . . . . . 261