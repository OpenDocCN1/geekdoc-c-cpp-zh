
- 5. Rafael Hassin. Approximation schemes for the restricted shortest path problem. Mathematics of Operations Research, 17(1):36–42, 1992.
- 6. Wendi Rabiner Heinzelman, Anantha Chandrakasan, and Hari Balakrishnan. Energy-efficient communication protocol for wireless microsensor networks. In HICSS, 2000.
- 7. Farhana Jabeen and Alvaro A. A. Fernandes. An algorithmic strategy for in-network distributed spatial analysis in wireless sensor networks. J. Parallel Distrib. Comput., 72(12):1628–1653, December 2012.
- 8. Donald E. Kirk. Optimal Control Theory: An Introduction. Dover Publications, April 2004.
- 9. H. S. Swanson and R. E. D. Woolsey. A pert-cpm tutorial. SIGMAP Bull., (16):54–62, April 1974.

## A Data Migration Approach for L1 Cache Design with SRAM and Volatile STT-RAM

Wei-Kai Cheng 1) and Yen-Heng Ciou

Department of Information and Computer Engineering Chung Yuan Christian University Chung Li, Taiwan

* ) Email: wkceng@cycu.edu.tw

### Abstract

Spin-Transfer Torque RAM (STT-RAM) has the advantages of circuit density and ignorable leakage power. However, it suffers from the bad write latency and poor write power consumption. Relaxing the retention time of STT-RAM cell can improve the write performance, but volatile STT-RAM would dissipate extra energy due to frequent refresh operations. In this paper, we propose a methodology for L1 cache design with integrated SRAM and volatile STT-RAM architecture. Data block is mapped to SRAM firstly to reduce write latency, and is moved to volatile STT-RAM to reduce leakage power consumption. After a time period when there is no access of a data block in the volatile STT-RAM, we then stop its refresh operations to further reduce power consumption. Experimental results show that we get better energy consumption than fully SRAM based cache design because of less leakage energy, and also we have better memory access latency than fully STT-RAM cache architecture because of compatible write performance with SRAM.

### Keywords

STT-RAM, leakage power, volatile memory, data refresh

### 1 Introduction

Non-volatile memory [3][8] has the advantages of non-volatility, high circuit density, and ignorable leakage power. On the other hand, it suffers from the bad write latency and large write energy problems. Therefore, it is difficult for non-volatile memory to totally replace the current memory hierarchy. In recent research, usually PCRAM is used to co-work with DRAM as the main memory [6][7], and STT-RAM is used to replace SRAM in outer level of cache memory hierarchy [9]. Table 1 shows the latency and energy of SRAM and STT-RAM with different data retention time obtained from the simulation result of research [2].

Some research [1][2] was proposed to improve the write performance of STT-RAM through relaxing the retention time of STT-RAM cell. However, refresh operations of volatile STT-RAM would dissipate extra energy and conflict with normal read/write operations.

Table 1. Comparison of 32KB SRAM and STT-RAM [2]

| | SRAM | High retention time STT-RAM | Low retention time STT-RAM |
|---|---|---|---|
| Cell size(F) | 125 | 23 | 27.3 |
| Retention time | ***** | 4.27 years | 26.5us |
| MTJ sw time(ns) | ***** | 10 | 1.5 |
| Read latency(ns) | 1.113 | 0.802 | 0.843 |
| Write latency(ns) | 1.082 | 10.378 | 1.912 |
| Read power(uJ) | 0.075 | 0.083 | 0.035 |
| Write power(uJ) | 0.059 | 0.958 | 0.187 |
| Leakage power(mW) | 57.7 | 1.82 | 1.98 |

The side effect of this refresh problem can be reduced by stopping the refresh operations when there is no data access for a period of time. In research [2], they proposed to use low retention time STT-RAM as the L1 cache coupled with a dynamic refresh scheme; while the LLC is partitioned into regions with different retention characteristics of STT-RAM, and a data migration scheme was proposed to move data between these partitions. In research [4], a cache coherence protocol was proposed to resolve the cache coherence problem when this volatile STT-RAM architecture and refresh mechanism was applied not in the L1 cache.

In this paper, we propose an adaptive refresh methodology for L1 cache design with integrated SRAM and volatile STT-RAM architecture. Data block is mapped to SRAM firstly to reduce write latency, and then is moved to volatile STT-RAM when it would be replaced to reduce leakage power consumption. After a time period when there is no access of a data block in the volatile STT-RAM, we then stop its refresh operations to further reduce power consumption.

The rest of this paper is organized as follows. Section 2 shows our motivation for hybrid SRAM and low retention time STT-RAM architecture for the L1 cache design. In section 3, we propose a methodology for data block migration from SRAM to low retention time STT-RAM coupled with a refresh scheme. Section 4 shows the experimental results of our methodology in terms of latency and energy. Finally, we draw the concluding remarks in section 5.

### 2 Motivation

We illustrate our motivation with the example shown in Fig. 1. Suppose the cache architecture is 4-way set associative mapping, we compare three different set configurations: 4-way SRAM, 4-way low retention time STT-RAM, and integrated 2-way SRAM and 2-way low retention time STT-RAM. In this example, we suppose data blocks A, B, C, D, E are all mapped to the same cache set and applying the LRU replacement policy, the refresh time interval of low retention time STT-RAM is 26.5us, and after two refresh time intervals (53us), a data block in the low retention time STT-RAM stopping the refresh operation and release its cache block space. In our integrated SRAM and low retention time STT-RAM cache design, a data block is firstly mapped to the SRAM region when it is fetched from lower level cache. After the SRAM region is full and a data block is to be replaced, it is moved to the STT-RAM region instead of write back to lower level cache directly. If a data block in the low-retention time STT-RAM is not accessed for a long time, we stop refreshing the data block. In the example shown in Fig. 1, when data block C is firstly accessed, data block A is replaced and moved to the low retention STT-RAM region, the same data block migration process also applies to data blocks B and C when they are to be replaced in the SRAM region.

![](img/207b1156b3e1975e9436d1783250becc_280_0.png)

Fig. 1. A motivation example with 26.5us retention. N-refresh (N=2) schema.

Table 2 compares the three L1 cache architectures of Fig. 1 in terms of latency and energy, parameters of latency and energy are the same with that shown in Table 1, leakage energy are calculated as the product of leakage power and the whole time intervals (238.5us). From Table 2, we see that low retention time STT-RAM has the worst write latency and write energy, but with the least leakage energy. For our method, because most of read/write occurs on the time when a data block is load into the L1 cache and we firstly mapping a data block to the SRAM region, we only have a little overhead on write latency and write energy in comparison with the SRAM architecture,

Table 2. Comparison results of the example in Fig. 1

| | SRAM | STT-RAM | Our method |
|---|---|---|---|
| Write latency (ns) | 162386.56 | 287014.14 | 179078.34 |
| Read latency (ns) | 222600 | 168600 | 178793.42 |
| Total latency (ns) | 384986.56 | 455614.14 | 357871.76 |
| Write energy (nJ) | 8854.72 | 28070.94 | 11423.70 |
| Read energy (nJ) | 15000 | 7000 | 10303.6 |
| Write + Read energy (nJ) | 23854.72 | 35070.94 | 21727.3 |
| Leakage energy (nJ) | 13761.45 | 472.23 | 7116.84 |
| Total energy (nJ) | 37816.17 | 35543.17 | 28844.14 |
| Size | 125 | 27.3 | 76.15 |

but we have much less leakage energy because only half of the data blocks are kept in the SRAM region. And although we have more leakage energy in comparison with the low retention time STT-RAM architecture, we have better write latency and write energy. Therefore, we get much better performance in terms of total energy and almost the same performance in terms of total latency in comparison with the SRAM architecture; while in comparison with the low retention time architecture, we get better performance in terms of total latency and almost the same performance in terms of total energy.

### 3 Methodology

The data movement procedure is shown in Fig. 2. Because of data locality and time locality, usually there is a large amount of read/write operations for a cache block on the time immediately when it is load into the L1 cache. Therefore, when there is cache miss and a data block is read from LLC, it is first load into SRAM region to reduce read/write latency. After the SRAM region is full and a LRU block is to be replaced, we move it to the low retention time STT-RAM region to reduce leakage power consumption, and stop refresh operation when no data access to it after a criteria time. Each low retention time STT-RAM block is associated with a refresh counter, and set the counter to the initial value whenever a data block is moved to the STT-RAM region. Each time after a refresh operation, the counter value is reduced by one. Whenever there is a read/write access on the STT-RAM block, its counter value is reset to the initial value. After the counter value is reduced to zero, we stop refresh operation and write back the block to LLC if necessary. By this way, we take both the advantage of low read/write latency of SRAM and low leakage power of STT-RAM, and cache miss rate is almost the same with the SRAM cache architecture.
