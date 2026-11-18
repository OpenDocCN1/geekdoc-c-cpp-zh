![](bbox=[0.2, 0.07, 0.78, 0.41])

Fig. 2. The message flow diagram of the proposed ORT scheme.

# 4 Performance Testing

The performances of FMIPv6 and our proposed ORT scheme are compared using the ns-2 simulator [15]. In the experimental environment, the FTP source agent is connected to the correspondence node (CN) and the sink agent is attached to MN. The wireless coverage range of PAR and NAR is set to 50m, and the overlapped area of PAR's and NAR's coverage network is set to 10m. The packet size is set to 512 bytes. MN start from PAR's domain at the 10th second, and MN then moves linearly towards NAR's domain with the moving speed of 5 m/s.

Figure 3 depicts the packet receiving time, which is observed at MN. The packet receiving time means the timing of which packets arrived at MN. The handover time of the proposed ORT and the reactive mode of the FMIPv6 are about 16.158 and 16.18 seconds respectively. When L2 trigger occurs, our proposed ORT starts the handover procedure more quickly than FMIPv6. It is because that MN must wait for message exchanging of HI/Hack between PAR and NAR in FMIPv6.

Figure 4 depicts the average handover preparation time of FMIPv6 and our proposed method. FMIPv6-2, FMIPv6-4, and FMIPv6-6 are tested under 2, 4, and 6 hop counts between PAR and NAR in FMIPv6 respectively; ORT-2, ORT-4, and ORT-6 are tested under 2, 4, and 6 hop counts between PAR and NAR in our proposed ORT scheme respectively.

In FMIPv6, the handover preparation starts from the time that MN sends a Rt-SolPr message to the time that MN receives a FBack message. As the hop number between PAR and NAR increases, the handover preparation time will be longer because