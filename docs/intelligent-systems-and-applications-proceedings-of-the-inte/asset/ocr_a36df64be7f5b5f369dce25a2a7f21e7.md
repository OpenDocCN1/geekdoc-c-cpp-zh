# A Data Migration Approach for L1 Cache Design with SRAM and Volatile STT-RAM

Wei-Kai Cheng 1) and Yen-Heng Ciou

Department of Information and Computer Engineering Chung Yuan Christian University Chung Li, Taiwan

* ) Email: wkceng@cycu.edu.tw

**Abstract.** Spin-Transfer Torque RAM (STT-RAM) has the advantages of circuit density and ignorable leakage power. However, it suffers from the bad write latency and poor write power consumption. Relaxing the retention time of STT-RAM cell can improve the write performance, but volatile STT-RAM would dissipate extra energy due to frequent refresh operations. In this paper, we propose a methodology for L1 cache design with integrated SRAM and volatile STT-RAM architecture. Data block is mapped to SRAM firstly to reduce write latency, and is moved to volatile STT-RAM to reduce leakage power consumption. After a time period when there is no access of a data block in the volatile STT-RAM, we then stop its refresh operations to further reduce power consumption. Experimental results show that we get better energy consumption than fully SRAM based cache design because of less leakage energy, and also we have better memory access latency than fully STT-RAM cache architecture because of compatible write performance with SRAM.

**Keywords:** STT-RAM, leakage power, volatile memory, data refresh

# 1 Introduction

Non-volatile memory [3][8] has the advantages of non-volatility, high circuit density, and ignorable leakage power. On the other hand, it suffers from the bad write latency and large write energy problems. Therefore, it is difficult for non-volatile memory to totally replace the current memory hierarchy. In recent research, usually PCRAM is used to co-work with DRAM as the main memory [6][7], and STT-RAM is used to replace SRAM in outer level of cache memory hierarchy [9]. Table 1 shows the latency and energy of SRAM and STT-RAM with different data retention time obtained from the simulation result of research [2].