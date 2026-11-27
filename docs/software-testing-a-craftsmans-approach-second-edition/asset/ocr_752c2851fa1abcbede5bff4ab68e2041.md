![](bbox=[0.26, 0.06, 0.69, 0.35])

# Figure 15.6 Two EDPN threads.

which threads 1 and 2 may possibly interact. Notice that the external inputs and outputs of the composed threads are the sets EI1 U EI2 and EO1 U EO2. External events will always be preserved as external, but external data may not. It is possible for output data of one thread to be input data to another thread. (This happens in the call forwarding loop.)

We can formalize this process into another definition. Let T1 and T2 be two EDPN threads in which synonym places have been resolved, and with external input and output sets EI1, EI2, EO1, and EO2. Furthermore, let T be the composition of threads T1 and T2, where EI = EI1 ∩ EI2 and EO = EO1 ∩ EO2 are the external input and output sets of the composed thread T.

![](bbox=[0.26, 0.61, 0.69, 0.9])

# Figure 15.7 Composition of EDPN threads.