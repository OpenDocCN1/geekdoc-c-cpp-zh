
## 3 DESIGN AND IMPLEMENTATION OF PROPOSED FLEXIBLE FFT ARCHITECTURE

From the view point of system design, the specific and regular computation burdens are favorable to be implemented in hardware manner. With the aid of these hardware blocks, the CPU can concentrate on the management tasks such as work allocation, data flow control, interrupt operation, etc. The hardware blocks own the advantages like high performance, low power consumption, and low area cost; however, they are usually not flexible to accelerate variable-length computations. To provide enough flexibility to a hardware block without weakening its good features, particular design efforts are required.

### A. Proposed flexible FFT architecture

Because the cache size of the cached-memory architecture grows exponentially as the radix number increases and we adopt a rather large radix size, i.e. radix-16, the cached-memory architecture is not suitable for this work. The pipeline architecture may be more proper; nevertheless, the hardware cost is too high, for long-length FFT computations. If we re-classify the FFT architectures according to the degree of time-multiplexing [2], the memory-based architecture (including the cached-memory architecture) and the pipeline architecture are located on the extremely two different ends. There are several extremely opposite features in these two architectures such as the data throughput rate, the area cost, the controller complexity, and the memory access. Therefore, this work proposes a new architecture which compromises the opposite features between the memory-based architecture and the pipeline architecture.

Such observation inspires us to develop a novel VLSI architecture which provides a bright trade-off between the pipeline architecture and the memory-based architecture. Fig. 2 illustrates the proposed FFT architecture that possesses a memory block, a flexible butterfly unit, a complex multiplication block, commutators, and a controller. The memory block exists for temporal input data storage, intermediate data storage, and data regulation. The proposed butterfly unit, a central computation unit of the proposed architecture, is designed as a reconfigurable pipeline data-path to implement the flexible computations in a cost-efficient way. The commutators regulate the data-flow of FFT computation. The controller sends proper signals to all components to finish the FFT computation seamlessly.

### B. High-efficient memory management

Besides reducing the memory access, we take advantage of the following two strategies to decrease the energy dissipation of this FFT processor:

- (1) Using dedicated multi-banks single-port SRAM organization
- (2) Adopting interleaved memory management

![](img/207b1156b3e1975e9436d1783250becc_327_0.png)

### Fig. 2. The proposed flexible FFT architecture

Because the proposed design adopts a two-way multi-radix butterfly unit which may read and write the main SRAM block simultaneously, it is straightforward to equip a two-bank dual-port SRAM block for this design. However, the power dissipation of the dual-port SRAM block is too large to be accepted. After replacing the dual-port SRAM block with the functional-equivalent main SRAM formed by single-port SRAM blocks, we find that 16% power consumption of the FFT processor is saved, which is consistent with the report [8]. The dedicated main memory block for the proposed work, composed of 16 single-port SRAM blocks. The multiplexer and the de-multiplexer direct the data flows in an interlaced way which enables the dedicated main memory block to behave as a functional-equivalent dual-port SRAM.

Furthermore, the interleaved memory can be read or written two samples in one access time. In order to make good use of this property, two rules of data management are listed as follows.

The first rule is to put the samples, which must be read or written simultaneously, in the same address number of each memory bank. By using this strategy, we can save one data access cycle in the two-way butterfly operations “A ± B” whenever the values of A and B are both read from memory.

The second rule is to release the memory space that will no longer be used again. The FFT can be divided into even number part and odd number part. Besides, we observe that the common shared terms of these two parts are independent. In other words, the common shared terms of even-part FFT outputs will not be used again in calculating odd-part FFT outputs. Therefore, the memory spaces of the common shared terms in computing the even-part FFT outputs can be released when the proposed design is calculating odd-part FFT outputs.

## 4 PERFORMANCE EVALUATION AND COMPARISON

The proposed low-memory-access flexible FFT design has been implemented by following the standard base-cell IC design flow, and coded in hardware description language (HDL) by following the RMM [7] coding rules. It has been verified through C behavioral simulation, _nLut_ HDL coding rule check, _VERILOG_ RTL simulation, logic synthesis, _VERILOG_ gate-level simulation, placement and routing, Design Rule Check (DRC), Layout Versus Schematic (LVS), and post-layout simulation by using _NANOSIM_. The proposed design has been synthesized using a 0.18-µm CMOS technology [1]. The chip microphotograph of the proposed FFT processor with a core size of 2.12×2.12 mm². The chip is packaged in a 160-pin CQFP package, where 34 pins are power pins and other 126 pins are signal pins. Among the signal pins, 25 pins are used for chip testing. Besides, numerous simulations illustrate that the supply voltage of the proposed design ranges between 1.8V and 0.7V. When targeting the FFT computation of DVB systems, the proposed design consumes only 17.8 mW, or 2.86 mW at 20 MHz operating frequency at 1.8V or 0.7V supply voltages, respectively. Under this operating condition, the execution time of this design for calculating the 32k-point FFT is 2642.6 µs which meets the DVB real-time performance requirement, i.e. 3584 µs.

## 5 CONCLUSION

Based on the proposed efficient and flexible hardware solution, this paper presents a flexible FFT architecture in which near 70% memory access is reduced. Considering over 40% power of a FFT processor is consumed by memory, such memory access reduction can save around 30% power dissipation of the whole FFT processor. Such hardware efficiency improvement is resulted from two novel approaches as compared to the existing designs. The first one is that the authors identified that memory consumes major energy dissipation of a FFT processor and proposed to reduce memory access through decreasing the number of FFT butterfly stages. The second one is that we adopt the design concept of programmable processors to provide the flexibility in dynamically configuring the hardware for computing variable-length FFT without sacrificing the hardware utilization as contrary to the feed-forward architecture. Through adopting the proposed low-memory-access algorithm and flexible architecture, 56% power dissipation of the whole FFT chip can be saved. Last but not least, the proposed architecture can be easily extended to compute any 2^n-point FFT due to the high regularity possessed by the proposed hardware architecture.

## REFERENCES

- 1. Artisan component, TSMC 0.18-µm process 1.8-volt SAGE-X standard cell library Databook, (2003)
- 2. A. P. Chandrakasan, and R. W. Brodersen, Low power digital CMOS design, Kluwer Academic Publishers, (1995)
- 3. L. F. Chen, L. C. Chien, Y. H. Ma, C. H. Lee, Y. W. Lin, C. C. Lin, H. Y. Lin, T. Y. Hsu, and C. Y. Lee, A 1.8V 250mW COFDM baseband receiver for DVB-T/H applications, in Proc. IEEE Int. Solid-State Circuits Conf., pp. 262-263, (2006)
- 4. J. W. Cooley, and J. W. Tukey, An algorithm for the machine calculation of complex Fourier series, Math. Compt., vol. 5, no. 5, pp. 87-109, (1965)
- 5. S. He, and M. Torkelson, Designing pipeline FFT processor for OFDM (de)modulation, Proc. IEEE Int. Sympo. Signals, Syst., Electronics, pp. 257-262, (1998)
- 6. S. J. Huang, and S. G. Chen, A high-throughput radix-16 FFT processor with parallel and normal input/output ordering for IEEE 802.15.3c systems, IEEE Trans. Circuits Syst.—I: Regular Papers, vol. 59, issue. 8, pp. 1752-1765, (2012)
- 7. M. Keating, and P. Bricaud, Reuse Methodology Manual for system-on-a-chip designs, third edition, Kluwer academic publishers.
- 8. Virtual silicon preliminary data sheet on single-port/dual-port/two-port SRAM compiler for UMC 0.18-µm (L180GII), pp. 1-3, (2004)
