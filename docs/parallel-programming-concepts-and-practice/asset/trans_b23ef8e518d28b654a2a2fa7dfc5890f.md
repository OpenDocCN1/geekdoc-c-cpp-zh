

```cpp
void DTW_wavefront_kernel(
    value_t * Query, // pointer to the query
    value_t * Subject, // pointer to the database
    value_t * Dist, // pointer to the distance
    index_t num_entries, // number of time series (m)
    index_t num_features) // number of time ticks (n)
{
    // compute block and local thread identifier
    const index_t blid = blockIdx.x;
    const index_t thid = threadIdx.x;

    // calculate lane length and time series offset
    const index_t lane = num_features;
    const index_t base = blid * num_features;

    // define score matrix in shared memory
    extern __shared__ value_t cache[];
    value_t * penalty = cache;

    // initialization score matrix with infinity
    for (index_t l = thid; l < lane; l += blockDim.x) {
        penalty[0 * lane + l] = INFINITY;
        penalty[1 * lane + l] = INFINITY;
        penalty[2 * lane + l] = INFINITY;
    }

    // upper left corner set to zero
    penalty[0 * lane + 0] = 0;

    // force all threads within a block to synchronize
    __syncthreads();
}
```

清单 7.28: 利用共享内存初始化波前DTW内核。

此时，我们可以开始放松得分矩阵。2*(n + 1) – 1 条对角线车道使用索引 k 进行枚举。接下来，需要计算循环车道索引：当前车道 k%3 表示为 target_row，前一行 (k – 1)%3 表示为 source_row，再前一行 (k – 2)%3 表示为 before_row。建议使用三元条件语句（ ? ）( : ），因为它减少了取模运算的次数，并且可以轻松由编译器优化。通过将 target_row 的初始化移到外层循环之外，可以进一步减少昂贵的取模运算次数。第 47 行的内层循环使用长度为 blockDim.x 的块循环分布，以索引 l 枚举单元。循环体包含四个步骤。首先，在第 50–51 行计算传统索引 (j, j')，以便在后续阶段访问时间序列条目。其次，确定索引组合 (k, l) 是否对应得分矩阵中的有效位置 (j, j')（参见第 54 行）。第三，如果单元位于得分矩阵内部，则确定索引组合 (j, j') 的残差值；否则将其设置为无穷大。第四，对角线内的单元使用图 7.18 所示的访问模式并发更新。第 73 行的块屏障确保在进入下一条对角线之前，车道内的所有单元都已更新。最后，我们将得分矩阵右下角单元中存储的结果写下来（参见第 77 行）。

```cpp
// relax diagonals
for (index_t k = 2; k < 2 * lane - 1; k++) {
  // compute cyclic lane indices
  const index_t target_row = k % 3;
  const index_t before_row = target_row == 2 ? 0 :
                             target_row + 1;
  const index_t source_row = before_row == 2 ? 0 :
                             before_row + 1;

  // each thread updates one cell
  for (index_t l = thid; l < lane; l += blockDim.x) {
    // compute traditional indices (j, j') from (k, l)
    const index_t j = k - l;
    const index_t jp = l;

    // determine if indices are outside of score matrix
    const bool outside = k < l || j == 0 || j >= lane;

    // compute the residue Q(.,l-1) - S'((i,l)) - j'(-1)
    const value_t residue = outside ? INFINITY :
                            Query[j - 1] - Subject[base + j - 1];

    // concurrently relax the cell
    const index_t bfr_off = before_row * lane;
    const index_t src_off = source_row * lane;
    const index_t trg_off = target_row * lane;

    penalty[trg_off + l] = outside ? INFINITY :
                           residue + min(penalty[bfr_off + l - 1],
                                         min(penalty[src_off + l - 1],
                                               penalty[src_off + l]));
  }

  // force all threads within a block to synchronize
  __syncthreads();
}

const index_t last_diag = (2 * num_features) % 3;
dist[blid] = penalty[last_diag * lane + num_features - 1];
}
```

清单 7.29: 利用共享内存的波前DTW内核中的主计算。

内核调用需要修改，为每个数据库条目生成一个线程块。此外，我们还需要调整共享内存大小。

```cpp
uint64_t threads = 32;
uint64_t sh_mem = 3 * (num_features + 1) * sizeof(float);
DTW_wavefront_kernel<<<num_entries, threads, sh_mem>>>
    (Data, Data, Dist, num_entries, num_features);
```

由于放松单元的数量增加，940 ms 的执行时间高于朴素内核的 630 ms。然而，该内核现在可以处理长度为 n = 4095 的时间序列，而朴素内核的最大长度限制为 n = 191。

## 并发调度与银行冲突

在对波前内核进行进一步优化之前，让我们简要分析一下测得的执行时间。尽管波前内核更新的单元数量是双倍，但它仅比使用共享内存的朴素内核慢 1.5 倍。通常，很难确定导致预估运行时间偏差的一个明确原因，因为现代 GPU 是复杂的动态系统，无法用简单的性能模型来描述。然而，我们可以根据频繁的观察做出合理的推测。

例如，我们知道，如果块调度器提供了足够的执行资源，它可能会将多个线程块分配到同一个 SM 上。朴素内核需要大约 33 KB 的共享内存来存储每个处理的 32 个时间序列的两条长度为 129 的车道。因此，共享内存少于 66 KB 的 SM 无法同时处理两个块。Pascal 架构每个 SM 仅具有 64 KB 的共享内存，而某些 Maxwell GPU（例如 GM200）则提供高达 96 KB。因此，如果超过物理提供内存的一半，我们可能会遇到大约两倍的性能损失。可以通过以下方式验证这个理论模型。从一个完全不使用共享内存的内核开始，我们通过 extern __shared__ dummy[] 在内核中定义一个共享内存数组。现在我们可以测量不同共享内存大小下内核的执行时间。如果增加暂存内存的数量，内核的性能将单调下降。波前内核占用的共享内存少于 2 KB，允许在同一个 SM 上并发执行多达 24 个块。由于这种更高的并行度，我们预计运行时间会减少。

适当的内存访问模式是共享内存性能的另一个方面。自 Fermi 架构发布以来，暂存内存被组织为 32 个内存银行，以块循环方式分配给其条目，即，对位置 k 处存储的四字节字的读写由内存银行 k%32 处理。因此，如果 warp 中两个或多个线程访问同一个银行，内存访问将被串行化，导致性能下降。例外情况是 warp 中所有线程都访问同一个共享内存地址，这通过广播高效处理。例如，考虑使用四字节银行宽度处理存储在共享内存中的八字节字（例如 int64_t 或 double）的情况。线程 0 从内存银行零加载低四字节，从内存银行一加载高位部分。类似地，线程 1 从内存银行二和三加载，依此类推。在同一个 warp 中，线程 16 也使用内存银行零和一，从而导致所谓的银行冲突。幸运的是，从 Kepler 架构开始，我们可以通过 cudaDeviceSetSharedMemConfig() 在整个设备上或通过 cudaFuncSetSharedMemConfig() 在每个内核基础上重新配置内存银行的宽度为四或八，使用以下参数：

- cudaSharedMemBankSizeDefault (使用设备默认值)
- cudaSharedMemBankSizeFourByte (4 B)
- cudaSharedMemBankSizeEightByte (8 B)

