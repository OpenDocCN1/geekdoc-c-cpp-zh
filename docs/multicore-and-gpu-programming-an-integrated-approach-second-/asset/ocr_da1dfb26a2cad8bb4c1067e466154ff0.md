```
}
if (bestImbalance >= imbalance)
{
    bestImbalance = imbalance;
    bestThreadsPerBlock = threadsPerBlock;
    bestTotalBlocks = totalBlocks;
}
}
```

Lines 7-17 collect information about the target device and define the variables used in the subsequent calculations.

Lines 23-27 use the second to fourth line of Eq. (6.3) to get an upper bound on the number of threads per block that can be utilized. Lines 30 and 31 then make sure that the number found is a multiple of the warpSize, before different block sizes (all multiples of the warpSize) are tested.

Function calcExecConf() couples the threadsPerBlock calculation to the number of blocks that will be distributed per SM (blocksPerSM). The rationale is that we should assign the same number of blocks to all SMs to achieve a perfect balance of the workload. For this reason we use the loop of lines 33-52 to test a number of configurations before setting into the one that causes the least amount of "imbalance" in the load distribution, i.e., the one that gives to all SMs the same amount of work if possible. The imbalance is defined by the formula,

\(imbalance = \begin{cases} 0 & \text{if } totalBlocks \text{ is a multiple of } SM, \\ \frac{SM - (totalBlocks \% SM)}{blocksPerSM + 1} & \text{otherwise,} \end{cases}\) (6.6)

where \(blockPerSM = \lfloor \frac{totalBlocks}{SM} \rfloor\) is the number of blocks all SMs get, with \(totalBlocks \% SM\) of them getting one more. This means that \(SM - (totalBlocks \% SM)\) multiprocessors remain idle for \(\frac{totalBlocks}{blocksPerSM + 1}\) percent of the total execution time, assuming that all blocks have the same execution time. So the imbalance, as defined, translates to the accumulation of relative idle time of all SMs. Obviously, other metrics could be derived to quantify the imbalance caused by uneven workload distribution at the block or even individual thread level.

The loop of lines 33-52 ends either when the minimum \(numWarpSchedulers \cdot warpSize\) is reached or a configuration with 0 imbalance is found.

Odd inputs to the calcExecConf() function, like, e.g., a number of threads which is not a multiple of the warpSize, can produce suboptimal results. Instead of trying to derive a do-all function, we hope that this function will serve as a starting point to anyone writing his/her own derivative.