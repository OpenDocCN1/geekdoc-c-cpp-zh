operations of different lengths. In figure 3.42 the pipeline was artificially flushed before and after a single vector operation. It can be seen that an n_1/2 of 150 is exhibited due to the start-up time associated with the ring network pipeline. However in normal use, succeeding vector operations are overlapped using template descriptors. The effects of this are shown in figure 3.44, where it can be seen that n_1/2 has been reduced to 25.

# 3.4.4 The Denelcor HEP

The Denelcor Heterogeneous Element Processor (HEP) was designed by Burton Smith (1978). Although it was discontinued in 1985, due to the financial problems of the company, the architecture (like the BSP) is of sufficient interest to warrant a detailed discussion in this chapter. At the outermost level (figure 3.45) the HEP comprises up to 16 process execution modules (PEMs) connected via a packet-switched network to up to 128 data memory modules (DMMs). The 16 PEMs execute separate programs but all may access data in any of the 128 DMMs, which together form a large shared memory. Each DMM contains up to one million 64 bit words, with an access

![](bbox=[0.29, 0.535, 0.71, 0.795])

FIGURE 3.43 Measurements of n_12 and r_x for the BSP in the steady state, with successive vector operations being overlapped; n_12 = 25, r_x = 48 Mflop/s. (Timings courtesy of Burroughs Corporation.)