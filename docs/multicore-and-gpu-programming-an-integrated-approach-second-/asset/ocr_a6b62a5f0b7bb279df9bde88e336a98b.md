| Device back-end | THRUST_DEVICE_SYSTEM value | Other compiler switches |
|---|---|---|
| CUDA | THRUST_DEVICE_SYSTEM_CUDA | N/A |
| OpenMP | THRUST_DEVICE_SYSTEM_OMP | -Xcompiler -fopenmp -lgomp |
| TBB | THRUST_DEVICE_SYSTEM_TBB | -ltbb |
| C++ | THRUST_DEVICE_SYSTEM_CPP | N/A |

The difference in performance is immediately apparent between the different back-ends. For instance, calculating the histogram of 10^8 values on a system equipped with an AMD Ryzen 9 3900X processor and a GTX 2060 Super GPU card produced the following execution times^5 with the GCC 7.5 compiler optimizations set to "-O3," and the CUDA 10.2 SDK:

```
$ time ./histogram_cuda 100000000
Hist: 5000401 4998014 4998156 5001567 4999178 5000646 5004777 ↪
5000649 5003735 4998608 5000312 4995903 4997914 4995985 4998512 ↪
5003050 5000494 5001308 5000523 5000068

real 0m.970s
user 0m.638s
sys 0m.289s

$ time ./histogram_omp 100000000
Hist: 4998990 5002218 4998932 5003450 5001763 5004416 4999207 ↪
4996477 5004299 4998787 5000989 4999075 4997855 4998525 4999643 ↪
4999431 4997868 4999067 4998010 5000998

real 0m.379s
user 0m.993s
sys 0m.408s

$ time ./histogram_std 100000000
Hist: 4997651 5000146 4999079 5000462 4999694 4996387 4998252 ↪
4996115 5001821 4999503 5000113 5003083 4999648 5000785 5003284 ↪
5000553 5000514 5003098 5000413 4995799

real 0m.222s
user 0m.973s
sys 0m.248s
```

The above times are not indicative of how well a particular back-end will perform under any and all circumstances (especially given the very small execution time that would exaggerate any difference in back-end initialization time). Compiler choice (e.g., gcc versus icc) and program design can have a big influence on the outcome. For example, if the test was performed for 10^7 values, the CUDA version would be the slowest.