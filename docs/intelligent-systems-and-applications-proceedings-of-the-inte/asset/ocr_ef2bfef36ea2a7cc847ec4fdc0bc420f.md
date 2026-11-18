1 - \frac{N \log_k^N}{N \log_r^N} = 1 - \frac{1}{k} (3)

Table I and Table II respectively show the required butterfly stages and memory access for certain long length FFTs based on the high radix-first algorithm. Table II also gives the reduction of memory access by the high radix-first algorithm compared with using pure radix-2 algorithm.

From Table II, we know that using the high radix-first algorithm saves obvious (almost 70%) memory access compared with using pure radix-2 algorithm. From (3), the reduction shall be 75% which can be found in 256-, 4096-, and 65536-point FFTs. The reduction is slightly lower in FFTs which need one more stage of radix other than 16 to finish the remaining computations. Considering over 40% power of a FFT processor is consumed by memory, such memory access reduction can save around 30% power dissipation of the whole FFT processor. Moreover, considering the hardware cost versus FFT radix as shown in Fig. 1, the hardware cost resulted by registers increases dramatically when radix-32/64 algorithms are adopted compared to that when radix-16 algorithm is adopted. Therefore, we tend to adopt radix-16 algorithm for targeting high hardware efficiency.

# TABLE I BUTTERFLY OPERATIONS REQUIRED FOR LONG LENGTH 2^n-POINT FFT OPERATIONS BASED ON THE HIGH RADIX-FIRST ALGORITHM

| FFT size | Radix-2 | Radix-4 | Radix-8 | Radix-16 |
|---|---|---|---|---|
| 256 | 0 | 0 | 0 | 32 |
| 512 | 256 | 0 | 0 | 64 |
| 1024 | 0 | 256 | 0 | 128 |
| 2048 | 0 | 0 | 256 | 256 |
| 4096 | 0 | 0 | 0 | 768 |
| 8192 | 4096 | 0 | 0 | 1536 |
| 16384 | 0 | 4096 | 0 | 3072 |
| 32768 | 0 | 0 | 4096 | 6144 |
| 65536 | 0 | 0 | 0 | 16384 |