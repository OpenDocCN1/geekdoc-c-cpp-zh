time t, when FPS is used. All sample path quantities that are indexed by t are assumed to be right continuous and to have left hand limits.

# Definition of the FPS scheduling rule

(i) If a packet service is completed at time t, then the next service is initiated without any delay if there are packets waiting in the queue, and the next packet to be taken up for service will be from the packet class arg max_{i \in \rho_1(t)} Y_i(t) - W_i(NPS, H_i(t), t).

(ii) Packets within a class will be treated on FCFS basis, and once a service is initiated it will not be interrupted until the completion of the service.

The FPS rule is said to be work conserving, i.e., the switch does not idle when there is work to be done, non-anticipative, and non-preemptive, i.e., the service of a packet is not interrupted (Wolff[4]). Having defined the FPS rule, we analyze its performance with respect to departures from the system for just class 1 packets. In analyzing the performance, we use a second system, called the FCFS system. The original one is referred to as the FPS system. Only class 1 packets arrive to the FCFS system, and their arrival process is given by A_1(t), namely the same arrival process of class 1 packets to the FPS system. The service times of the nth packet in the FCFS system will be set to S_{1,n}/\theta_1, n = 1, 2, .... This slows down the FCFS system by a factor of \theta_1. Moreover if the \rho_i's were the loads brought in by the various packet classes, the load in the FCFS system will be \lambda_1 E[S_{1,1}]/\theta_1 = \rho_1 (\rho/\rho_1) = \rho, i.e., the total load on the FPS system.

# Theorem 6.2.2

We are given a FPS system, with C arbitrary packet arrival processes A_i(t), i = 1, 2, ..., C, i.i.d. service times for class i packets, (S_{i,n}, n = 1, 2, ...), that are uniformly bounded above by U and below by L_i, i = 1, 2, ..., C, a set of strictly positive numbers \lambda_i, i = 1, 2, ..., C, and that the system is operated under the FPS scheduling rule defined above. We are given another system (FCFS), which has only class 1 packets arriving as per A_1(t). The service time sequence in the FCFS system is given by {S_{1,n}/\theta_1, n = 1, 2, ...}, with \theta_1 = \lambda_1 E[S_{1,1}] / (\sum_{i=1}^C \lambda_i E[S_{i,1}]). Then |D_1(FCFS, t) - D_1(FPS, t)|^+ \le CU/L_1, t \ge 0 where U is the uniform upper bound on all service times and L_1 is the lower bound on class 1 service times.

# Proof

The proof will be given in two parts. In the first part, we will establish a sample pathwise inequality and conclude the proof using