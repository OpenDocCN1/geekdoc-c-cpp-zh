
TABLE 2.2 Measured values of \( r_\infty \) and \( s_{1/2} \) when dyadic memory-to-memory operations are split between two CPUs on the CRAY X-MP22. The overhead is separately measured using TASKS, LOCKS, EVENTS and CAL code for synchronisation. The synchronisation overhead is \( t_0 = s_{1/2}/r_\infty \) in microseconds.

| Method | \( r_\infty \) (Mflop/s) | \( s_{1/2} \) (flop) | \( t_0 \) (\(\mu\)s) | \( \pi_0 = t_0^{-1} \) (k/s) |
|---|---|---|---|---|
| TASKS | 130 | 5700 | 45 | 22 |
| LOCKS | 140 | 4000 | 28 | 36 |
| EVENTS | 140 | 2000 | 14 | 71 |
| Simplified LOCKS | 110 | 220 | 2 | 500 |
| CAL code | | | | |

Note: results are deliberately rounded to two significant figures only. Greater precision would suggest spurious accuracy.

elemental operations (N/2 each) from the total of N operations. In this method the overhead of starting a new task occurs at every fork into a work segment that is divided between the two CPUs, and is therefore included in the measurement.

The measured time fits the formula

\( t = 45 + 3.2 s/400 \) \(\mu\)s

which leads to the values of \( r_\infty \) and \( s_{1/2} \) given in table 2.2. The next least expensive method of synchronisation proves to be the LOCKS method. In this case we observe (table 2.2) \( s_{1/2} = 4000 \), about 2/3 of the value found for the TASKS method. On the other hand, we find the EVENTS method half as expensive as the LOCKS method with \( s_{1/2} = 2000 \). In order to determine the least overhead possible, a simplified form of the LOCKS method has been programmed in CAL by John Larson of Cray Research Inc. The overhead is thereby reduced by a factor of ten to \( s_{1/2} = 220 \). An examination of the CAL code shows that there is no wasted time, and it is unlikely that synchronisation can be achieved on the CRAY X-MP with less overhead. However, it must be said that in the CAL code, one CPU waits for the other to finish by continually testing one of the synchronisation registers. This prevents the waiting CPU from doing any other work during this time, and hence this code would hardly be acceptable as a general method of synchronisation.

## 2.2.7 CRAY-2 and CRAY-3

Figure 2.9 is a striking view of the CRAY-2 computer and its coolant reservoir

![](img/e827a1dffa5276576313dc41ef4c7c70_163_0.png)

FIGURE 2.9 Overall view of the CRAY-2 computer, with the coolant reservoir in the background.

(Cray 1985). The mainframe in the foreground, which weighs nearly three tons, contains a foreground processor, four background processors, a large common memory of 256 Mword, and all power supplies and backwiring. This is all contained within a cylindrical cabinet 4 feet high and 4½ feet in diameter. The compression in size is remarkable — in effect a four-cpu CRAY X-MP plus its I/O system and solid state device have been shrunk to a third or a quarter of their present size, and placed in a single container. The power generation of 195 kW is little changed from that of the CRAY X-MP, but an entirely new cooling technology — liquid immersion cooling — is used to remove it. In this method all the circuit boards and power supplies are totally immersed in a bath of clear inert fluorocarbon liquid which is slowly circulated (about one inch per second) and passed through a chilled water heat exchanger to extract the heat. Cooling is particularly effective because the coolant, which has a high dielectric constant and good insulating properties, is in direct contact with the printed circuit boards and integrated circuit packages. Figure 2.10 shows a closer view of the coolant circulating past the boards. The cooling system is closed and valveless; the collection of columns at the rear of figure 2.9 is a reservoir for the 200 gallons of coolant. If a circuit board needs to be replaced all the coolant must be pumped to the reservoir before the circuit boards can be reached. This can be accomplished in a few minutes.

![](img/e827a1dffa5276576313dc41ef4c7c70_164_0.png)

FIGURE 2.10 Total immersion cooling technology of the CRAY-2. All circuit boards and backwiring are totally immersed in a bath of fluorocarbon coolant, which is seen bubbling past the boards. (Photograph courtesy of Cray Research Inc.)

The clock period on the CRAY-2 is 4.1 ns, and this necessitates short connecting wires between boards. This requirement has led to the development of three-dimensional pluggable modules, each comprising eight printed circuit boards rigidly held together as a unit with cross connections between the boards. Each module (see figure 2.11) forms an 8 x 8 x 12 array of integrated circuit packages giving approximately 250 chip positions. The module measures approximately 1 x 4 x 8 inches, weighs two pounds, and consumes 300 to 500 W of power. The 320 modules are mounted in 14 columns forming a 300° arc. There are 152 CPU modules and 128 memory modules, with approximately 240,000 chips, nearly 75,000 of which are memory. The logic chips use 16-gate arrays, as in the CRAY X-MP. As in the other CRAY computers, backwiring uses twisted pair wires between 2 inches and 25 inches in length. In all there are about 36,000 such connections with a total length of about six miles.

![](img/e827a1dffa5276576313dc41ef4c7c70_165_0.png)

FIGURE 2.11 A CRAY-2 module comprising eight circuit boards. (Photograph courtesy of Cray Research Inc.)

The overall architecture of the CRAY-2 is shown in figure 2.12, and can be described as four background processors accessing a large shared common memory, and under the control of a foreground processor. The common memory of 256 M 64-bit words is directly addressable by all the processors (32-bit addressing is used). It is arranged in four quadrants of 32 banks, giving a total of 128 banks with 2 Mword per bank. Dynamic MOS memory technology is used (256K bits per chip), which means that the access time (about 250 ns) is very long compared to the main ECL memory of the CRAY X-MP (38 ns). In this respect, the common memory is more correctly compared to the solid state device memory of an X-MP. Each memory bank has a functionally independent data path to each of four bidirectional memory ports, each of which connects to one background processor and one foreground communications channel. The total bandwidth to memory is therefore 1 Gword/s.

Access to common memory is phased, which means that each processor can have access to a particular quadrant only every four clock cycles when its phase for accessing that quadrant comes around. There are four phases, one assigned to each of the background processors. The 32 memory banks in a quadrant share a data path to each common memory port; however, because of the phased access scheme, only one bank accesses the path in a

Common memory
256 M word (64-bit) Four quadrants of 32 banks

Foreground processor

FIGURE 2.12 Overall architectural block diagram of the four-CPU CRAY-2.

given four-clock-period time slot. Therefore each bank, functionally, has an independent path to each of the four memory ports. The least significant two bits of the memory address select the quadrant, the next five bits select one of the 32 banks in a quadrant, and the remaining 25 bits of a 32-bit address specify the word within a bank (of course at present only 21 of these are needed to address the 2 Mword of a bank). Thus the elements of a contiguously stored vector are spread first across the quadrants, then across the banks, and finally across the words of a bank.

If references to successive elements of the vector occur every clock period, then a given quadrant is referenced every four clock periods, and a given bank every 128 clock periods (512 ns). The common memory access time of about 250 ns thereby avoids memory bank conflicts in this ideal case of reference to a contiguously stored vector. Bank conflicts will occur if the stride in memory address between successive elements is four or a larger power of two. In the worst case, when all the elements are stored in the same bank, the memory access rate is only 1/64 of the maximum for contiguous vectors. Consequently the performance of the CRAY-2 depends critically on the pattern of memory accesses to the common memory, and may vary widely for different jobs, and for differently programmed implementations of the same job.

The foreground processor supervises the background processors, common memory and peripheral controllers via four 4-Gbit/s communication channels. Each channel is a 16-bit data ring connecting one background processor, up to nine disc controllers, a front-end interface, a common memory port, and the foreground processor. The ring transfers a 16-bit data packet between stations every clock period. The foreground processor itself is a 32-bit integer computer with a 4 Kword (32-bit) local data memory and 32 Kbytes of instruction memory.

The architecture of a background processor is shown in figure 2.13, and can be described as a CRAY-1 architecture with the B and T intermediate registers replaced by 16 Kword of local memory. As in the CRAY-1, there is only a single bidirectional data path to the common memory, and there are eight 64-word vector registers and eight 64-bit scalar registers. The eight address registers have become 32-bit registers but there is no longer a data path directly from the common memory to the address registers. The functional units are also somewhat differently arranged, and reduced in number to nine. There is now no separate floating-point reciprocal approximation unit. This function now shares the floating-point multiply unit, which also provides the new function of hardware square root. The vector shift, population count, and integer arithmetic share a single vector integer unit, and the scalar integer add and population count are both performed in the scalar integer unit. Except for being 32-bit units, the address functional units are the same as on the CRAY-1. The 16 Kword local memory has an access time of four clock periods, and is intended for the temporary storage of scalars and vector segments during computation. The speed of this memory relative to the functional units is the same as the main memory of the CRAY X-MP, which of course is very much larger (up to 8 Mword).
