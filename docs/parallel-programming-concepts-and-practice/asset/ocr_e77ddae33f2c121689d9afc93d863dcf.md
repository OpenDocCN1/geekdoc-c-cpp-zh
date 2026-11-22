```
<< seq_pack_yang << std::endl;
pack_t par_pack;
TIMERSTART(false_sharing_increment.increment)
false_sharing_increment(par_pack);
TIMERSTOP(false_sharing_increment.increment)
std::cout << par_pack.ying << " - "
          << par_pack.yang << std::endl;
}
```

Listing 4.12: Minimal example for false sharing.

The output of the corresponding program reveals a significant increase of the runtime when using false sharing:

```
# elapsed time (sequential_increment): 0.542641s
1073741824 1073741824
# elapsed time (parallel_increment): 3.26746s
1073741824 1073741824
```

Concluding, make sure that you avoid excessive updates of entries stored in the same cache line when using more than one thread in parallel. Moreover, try to cache intermediate results in registers in order to reduce the update frequency to cached entities as demonstrated with the auxiliary variable accum in the cyclic and block closure.

# BLOCK-CYCLIC DISTRIBUTION OF THREADS

Block distributions and cyclic distributions can be combined to a so-called block-cyclic distribution. This approach assigns a fixed block of c tasks to each of the p threads which are processed sequentially by each thread. Doing so, we initially assign s := p * c tasks to be processed in parallel. If we cannot exhaust the overall number of m tasks in the first round, i.e. m > s, we simply repeat the described procedure with a stride of s. Loosely speaking, we employ a cyclic distribution on the blocks of fixed length c (see Fig. 4.5). Pure block and cyclic distributions can be seen as special cases of the block-cyclic variant. If we choose one element per block then the block-cyclic distribution with c = 1 corresponds to a pure cyclic distribution. In contrast, the choice c = ⌊m/p⌋ realizes a pure block distribution.

The parameter c can be used to adjust the desired properties of your distribution. A small value for c is beneficial in the case of many heterogeneous tasks that have to be implicitly load-balanced as demonstrated in the next section. However, if we choose c too small then the resulting memory access pattern might exhibit suboptimal caching behavior or even false sharing. In contrast, high values of c correspond to cache-friendly access patterns but could lead to load-imbalance for heterogeneous tasks with heavily varying execution times. A reasonable trade-off is the following: we choose c to cover a complete cache line, i.e. c = 16 for 32 bit data types and c = 8 for 64 bit data types. As a result, we can guarantee cache-friendly access patterns while providing a high granularity of parallelism in order to avoid potential load-imbalance. The corresponding implementation of block-cyclic DMV is shown in Listing 4.13.