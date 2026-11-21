

```cpp
int deviceCount = 0;
cudaGetDeviceCount(&deviceCount);
if (deviceCount == 0)
    printf("No CUDA compatible GPU exists\n");
else
{
    cudaDeviceProp pr;
    for (int i = 0; i < deviceCount; i++)
    {
        cudaGetDeviceProperties(&pr, i);
        printf("Dev #%i is %s\n", i, pr.name);
    }
}
```

multiProcessorCount 字段可用于推导网格应由多少个块组成，以便使用 GPU 中的所有 SM。显然，我们需要的块数至少等于 SM 的数量，理想情况下是该数量的整数倍，以便在每个 SM 上获得多个驻留块。驻留块的数量取决于块大小以及每个块需要消耗多少资源（例如，寄存器和共享内存）。

如果块数无法达到 SM 的数量，另一个内核可能可以通过在单独的流上调度它来在剩余的 SM 上运行（参见第 6.7.5 节）。

围绕内核部署优化的一个神话是，最佳方法是最大化占用率（定义见公式 (6.1)）。这可能源于 NVIDIA 文档对该主题所赋予的重要性。然而，已被证明较低的占用率可以带来更好的性能 [60]。

这里的一个关键点是，在某些情况下，如果内核设计得当以充分利用每个线程可用的更多资源，较低的占用率和较少的每块线程数可以提供更好的性能。应遵循的一般准则总结如下：

- 每个线程执行更多并行工作。理想情况下，这应由可由 warp 调度器并发执行的项目组成。
- 网格应足够大，以便为每个 SM 提供多个（例如，三个或四个）块。
- 每块线程数应为 warp 大小的倍数，以避免在未充满的 warp 上浪费计算资源。最初选择 128 到 256 个线程是进行实验的一个好选择。
- 使用足够大的块以充分利用多个 warp 调度器。自引入计算能力 3.0 以来的所有设备每个 SM 都有四个 warp 调度器，这意味着我们应至少拥有 4 个 warp 大小的块。
- 每个线程使用更多寄存器以避免访问共享内存。这可能意味着，如果寄存器文件不够大（例如，64），线程数必须比上述建议的更小。这种矛盾可以通过测试来解决。

每块线程数可以从 `warpSize`、`maxThreadsPerBlock` 以及内核每个线程的寄存器和共享内存需求中推导出来，前提是给定 `cudaDeviceProp` 结构体的 `sharedMemPerBlock` 和 `regsPerBlock` 字段。

下面的公式结合了上述准则列表，可用于计算每块线程数的初步估计：

```
threadsPerBlock = min(numWarpSchedulers · warpSize, regsPerBlock / registersPerThread, sharedMem / sharedMemPerThread, maxThreadsPerSM) (6.3)
```

其中，第一行对应我们上面关于每个块 `numWarpSchedulers · warpSize` 的建议，第二行考虑寄存器限制，第三行结合了共享内存消耗所施加的限制。第四行是为了完整性而存在，因为结果绝不应超过目标设备对块大小的硬件限制。我们假设以下内容是给定/提供的：

- `numPer0Threads`: 需要执行的线程总数。
- `sharedPerThread`: 每个线程需要的共享内存总量（以字节为单位）。
- `registersPerThread`: 每个线程需要的寄存器总数。可以使用 `"nvcc -Xptxas -v"` 的输出来获取此信息。

其余内容通过在目标设备上调用 `cudaDeviceProperties()` 获取。

`threadsPerBlock` 可以通过简单计算转换为 `warpSize` 的倍数：

```
threadsPerBlock = warpSize · [ threadsPerBlock / warpSize ]. (6.4)
```

给定 `threadsPerBlock`，我们可以计算网格大小：

```
totalBlocks = [ numberOfThreads / threadsPerBlock ]. (6.5)
```

清单 6.13 显示了一个实现公式 (6.3)–(6.5) 的函数，试图自动化执行配置计算过程。然而，可能会得到参差不齐的结果。原因是最佳执行配置与内核结构紧密交织。对其中一个的微小变化可能会深刻影响另一个，因此实验仍然是优化的最终方法。

### 清单 6.13：计算内核执行配置的函数。

```cpp
// File : executionConfHcu.cu
//
// In : numberOfThreads, registersPerThread, sharedPerThread
// Out : bestThreadsPerBlock, bestTotalBlocks
void calcExecConf(int numberOfThreads, int registersPerThread, int sharedPerThread, int &bestThreadsPerBlock, int &bestTotalBlocks)
{
    cudaDeviceProp pr;
    cudaGetDeviceProperties(&pr, 0); // replace 0 with appropriate ID in case of a multi-GPU system
    int SMs = pr.multiProcessorCount;
    int warpSize = pr.warpSize;
    int warp = pr.warpSize;
    int sharedMem = pr.sharedMemPerBlock;
    int maxThreadsPerSM = pr.maxThreadsPerMultiProcessor;
    int totalBlocks;
    float imbalance, bestImbalance;
    int threadsPerBlock;
    int numwarpSchedulers = 4; // default for all CCs

    bestImbalance = SM;

    // Initially calculate the maximum possible threads per block.
    // Incorporate limits imposed by:
    // 1) SM hardware
    threadsPerBlock = maxThreadsPerSM;
    // 2) registers
    threadsPerBlock = min(threadsPerBlock, maxRegs / registersPerThread);
    // 3) shared memory size
    threadsPerBlock = min(threadsPerBlock, sharedMem / sharedPerThread);
    // make sure it is a multiple of warpSize
    int tmp = threadsPerBlock / warp;
    threadsPerBlock = (tmp + 1) * warp;

    for (; threadsPerBlock >= numwarpSchedulers * warp && bestImbalance >= 0; threadsPerBlock -= warp)
    {
        totalBlocks = (int) ceil((1.0 * numberOfThreads / threadsPerBlock));

        if ((totalBlocks % SM == 0))
            imbalance = 0;
        else
        {
            int blocksPerSM = totalBlocks / SM; // some SMs get this number and others get +1 block
            imbalance = (SM - (totalBlocks % SM)) / (blocksPerSM + 1.0);
        }
    }
    if (bestImbalance >= imbalance)
    {
        bestImbalance = imbalance;
        bestThreadsPerBlock = threadsPerBlock;
        bestTotalBlocks = totalBlocks;
    }
}
```

第 7-17 行收集目标设备的信息，并定义后续计算中使用的变量。

第 23-27 行使用公式 (6.3) 的第二行到第四行来获取可利用的每块线程数的上限。第 30 行和第 31 行确保找到的数字是 warpSize 的倍数，然后再测试不同的块大小（均为 warpSize 的倍数）。

函数 calcExecConf() 将 threadsPerBlock 计算与每个 SM 分配的块数（blocksPerSM）耦合。其理由是，我们应该为所有 SM 分配相同数量的块，以实现工作负载的完美平衡。因此，我们使用第 33-52 行的循环来测试多个配置，然后选择在负载分布中导致最少“失衡”的配置，即尽可能为所有 SM 提供相同工作量的配置。失衡由以下公式定义，

\[
imbalance = \begin{cases} 0 & \text{if } totalBlocks \text{ is a multiple of } SM, \\ \frac{SM - (totalBlocks \% SM)}{blocksPerSM + 1} & \text{otherwise,} \end{cases} \tag{6.6}
\]

其中 \(blockPerSM = \lfloor \frac{totalBlocks}{SM} \rfloor\) 是所有 SM 获得的块数，其中 \(totalBlocks \% SM\) 个块会多获得一个。这意味着，假设所有块的执行时间相同，\(SM - (totalBlocks \% SM)\) 个多处理器将在 \(\frac{totalBlocks}{blocksPerSM + 1}\) 百分比的总执行时间内保持空闲。因此，按定义的失衡转化为所有 SM 相对空闲时间的累积。显然，可以推导出其他指标来量化由块级甚至单个线程级工作负载分布不均引起的失衡。

第 33-52 行的循环在达到最小 \(numWarpSchedulers \cdot warpSize\) 或找到 0 失衡的配置时结束。

传递给 calcExecConf() 函数的奇怪输入，例如，线程数不是 warpSize 的倍数，可能会产生次优结果。与其试图推导一个万能函数，不如希望此函数能为任何编写其自身衍生函数的人提供一个起点。

