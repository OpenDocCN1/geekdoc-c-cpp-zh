# Figure 2-5 RX600 Exception Sequence

![](bbox=[0.1, 0.18, 0.9, 0.75])

When an exception is accepted, hardware processing by the RX CPU is followed by vector access to acquire the address of the branch destination. A vector address is allocated to each exception. The branch destination address of the handler for the given exception is written to each vector address. The combination is referred to as a vector.