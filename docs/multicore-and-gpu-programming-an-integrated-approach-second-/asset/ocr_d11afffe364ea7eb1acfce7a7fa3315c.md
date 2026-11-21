# Table 6.7 An estimation of the shared memory needed per SM to provide conflict-free access during a histogram calculation of an image, assuming each counter is a 32-bit integer.

| Maximum gray levels | Compute Capability | Shared Memory Banks | Shared memory capacity | Memory requirements | Conflict-free Solution Feasible |
|---|---|---|---|---|---|
| 256 | 3.x, 5.x | 32 | 48KiB | 32768 | √ |
| 512 | | | | 65536 | X |
| 768 | | | | 98304 | X |
| 1024 | | | | 131072 | X |
| 256 | 7.0 | 32 | 96KiB | 32768 | √ |
| 512 | | | | 65536 | √ |
| 768 | | | | 98304 | √ |
| 1024 | | | | 131072 | X |
| 256 | 7.5 | 32 | 64KiB | 32768 | √ |
| 512 | | | | 65536 | √ |
| 768 | | | | 98304 | X |
| 1024 | | | | 131072 | X |
| 256 | 8.0 | 32 | 163KiB | 32768 | √ |
| 512 | | | | 65536 | √ |
| 768 | | | | 98304 | √ |
| 1024 | | | | 131072 | √ |
| 256 | 8.6 | 32 | 99KiB | 32768 | √ |
| 512 | | | | 65536 | √ |
| 768 | | | | 98304 | √ |
| 1024 | | | | 131072 | X |

thread at any time instance. The only way we can prevent conflicts from happening is to force each thread to use a different bank, which in turn means that we need a separate histogram count array for every thread in the active warp. This would raise the shared memory requirements by a warpSize factor! Depending on the number of our input image's maximum gray levels, we get the requirements listed in Table 6.7. The memory requirement calculations in Table 6.7 are based on the formula

```
sharedMemReq = numBanks * sizeof(int) * grayLevels.
```

A conflict-free solution mandates a staggered array allocation for each thread, in a manner similar to how input data are fetched from the global memory (see Fig. 6.10), guaranteeing that each thread has exclusive use of one bank. This arrangement is shown in Fig. 6.16.

The "trick" to restricting each thread to its own part of the localH array is to multiply the offset provided by a pixel's gray level by warpSize (or shift to the left by 5 bits for warpSize=32).

The resulting kernel is shown in Listing 6.23.