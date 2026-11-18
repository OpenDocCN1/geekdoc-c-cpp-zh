# TABLE II MEMORY ACCESS REQUIRED FOR LONG LENGTH 2^N-POINT FFT OPERATIONS BASED ON THE HIGH RADIX-FIRST ALGORITHM AND REDUCTION COMPARED WITH PURE RADIX-2 ALGORITHM

| FFT size | Radix-2 | Radix-4 | Radix-8 | Radix-16 | Summation | Pure radix-2 | Reduction (%) |
|---|---|---|---|---|---|---|---|
| 256 | 0 | 0 | 0 | 512 | 512 | 2048 | 75.0 |
| 512 | 512 | 0 | 0 | 1024 | 1536 | 4608 | 66.7 |
| 1024 | 0 | 1024 | 0 | 2048 | 3072 | 10240 | 70.0 |
| 2048 | 0 | 0 | 2048 | 4096 | 6144 | 22528 | 72.7 |
| 4096 | 0 | 0 | 0 | 12288 | 12288 | 49152 | 75.0 |
| 8192 | 8192 | 0 | 0 | 24576 | 32768 | 106496 | 69.2 |
| 16384 | 0 | 16384 | 0 | 49152 | 65536 | 229376 | 71.4 |
| 32768 | 0 | 0 | 32768 | 98304 | 131072 | 491520 | 73.3 |
| 65536 | 0 | 0 | 0 | 262144 | 262144 | 1048576 | 75.0 |

![](bbox=[0.155, 0.505, 0.845, 0.795])

Fig. 1. Analysis of hardware cost versus FFT radix