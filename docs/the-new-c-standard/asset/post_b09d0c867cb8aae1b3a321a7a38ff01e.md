
![](img/6ea6e31db55f4232776e312caa41a33e_33_0.png)

Figure 0.4: Monthly unit sales of microprocessors having a given bus width. Adapted from Turley[1462] (using data supplied by Turley).

given market, although the boundaries are blurred at times. It is not just the applications that are executed on certain kinds of processors. Often translator vendors target their products at specific kinds of processors. For instance, a translator vendor may establish itself within the embedded systems market. The processor architectures can have a dramatic effect on the kinds of problems that machine code generators and optimizers need to concern themselves with. Sometimes the relative performance of programs written in C, compared to handwritten assembler, can be low enough to question the use of C at all.

- *General purpose processors.* These are intended to be capable of running a wide range of applications. The processor is a significant, but not dominant, cost in the complete computing platform. The growing importance of multimedia applications has led many vendors to extend existing architectures to include instructions that would have previously only been found in DSP processors.[1279] The market size can vary from tens of millions (e.g., Intel x86[1361]) to hundreds of millions (e.g., ARM[1365]).

- *Embedded processors.* These are used in situations where the cost of the processor and its supporting chip set needs to be minimized. Processor costs can be reduced by reducing chip pin-out (which reduces the width of the data bus) and by reducing the number of transistors used to build the processor. The consequences of these cost savings are that instructions are often implemented using slower techniques and there may not be any performance enhancers such as branch prediction or caches (or even multiply and divide instructions, which have to be emulated in software). Some vendors offer a range of different processors, others a range of options within a single family, using the same instruction set (i.e., the price of an Intel i960 can vary by an order of magnitude, along with significant differentiation in its performance, packaging, and level of integration). The total market size is measured in billions of processors per year (see Figure 0.4).

## DSP processors

- *Digital Signal Processors (DSP).* As the name suggests, these processors are designed for manipulating digital signals—for instance, decoding MPEG data streams, sending/receiving data via phone lines, and digital filtering types of applications. These processors are specialized to perform this particular kind of application very well; it is not intended that nondigital signal-processing applications ever execute on them. Traditionally DSPs have been used in applications where dataflow is the dominating factor[119] making the provision of handcrafted library routines crucial. Recently new markets, such as telecoms and the automobile industry have started to use DSPs in a big way, and their applications have tended to be dominated by control flow, reducing the importance of libraries. Aradjo[136] contains an up-to-date discussion on generating machine code for DSPs. The total worldwide market in 1999 was 0.6 billion processors;[1365] individual vendors expect to sell hundreds of millions of units.

![](img/6ea6e31db55f4232776e312caa41a33e_34_0.png)

Figure 0.5: Dynamic/static frequency of call instructions. Adapted from Davidson [330].

- Application Specific Instruction-set Processors (ASIP). Note that the acronym ASIC is often heard, this refers to an Application Specific Integrated Circuit—a chip that may or may not contain an instruction-set processor. These processors are designed to execute a specific program. The general architecture of the processor is fixed, but the systems developer gets to make some of the performance/resource usage (transistors) trade-off decisions. These decisions can involve selecting the word length, number of registers, and selecting between various possible instructions.[89] The cost of retargeting a translator to such program-specific ASIPs has to be very low to make it worthwhile. Processor description driven code generators are starting to appear.[897] which take the description used to specify the processor characteristics and build a translator for it. While the market for ASICs exceeds $10 billion a year, the ASIP market is relatively small (but growing).

- Number crunchers. The quest for ever-better performance has led to a variety of designs that attempt to spread the load over more than one processor. Technical problems associated with finding sufficient work, in excess source code (which tends to have a serial rather than parallel form) to spread over more than one processor has limited the commercial viability of such designs. They have only proven cost effective in certain, application-specific domains where the computations have a natural mapping to multiple processors. The cost of the processor is often a significant percentage of the complete computing device. The market is small and the customers are likely to be individually known to the vendor.[1389] The use of clusters of low-price processors, as used in Beowulf, could see the demise of processors specifically designed for this market.[108]

There are differences in processor characteristics within the domains just described. Processor design evolves over time and different vendors make different choices about the best way to use available resources (on chip transistors). For a detailed analysis of the issues involved for the Sun ULTRASPARC processor, see [1532].

The profile of the kinds of instructions generated for different processors can differ in both their static and dynamic characteristics, even within the same domain. This was shown quite dramatically in Davidson, Rabung, and Whalley[330] who measured static and dynamic instruction frequencies for nine different processors using the same translator (generating code for the different processors) on the same source files (see Figure 0.5). For a comparison of RISC processor instruction counts, based on the SPEC benchmarks, see McMahon and Lee [935].

The following are the lessons to be learned from the later discussions on processor details:

- Source code that makes the best use of one particular processor is unlikely to make the best use of any other processor.

- Making the best use of a particular processor requires knowledge of how it works and measurements of the program running on it. Without the feedback provided by the measurement of dynamic program behavior, it is almost impossible to tune a program to any host.

## 5 Execution environment

![](img/6ea6e31db55f4232776e312caa41a33e_35_0.png)

### 5.1.1 Overcoming performance bottlenecks

There continues to be a market for processors that execute programs more quickly than those currently available. There is a commercial incentive to build higher-performance processors. Processor design has reached the stage where simply increasing the processor clock rate does not increase rate of program execution.[1197] A processor contains a variety of units, any one of which could be the bottleneck that prevents other units from delivering full performance. Some of these bottlenecks, and their solutions, can have implications at the source code level (less than perfect branch predictions[206]) and others don't (the possibility of there being insufficient pins to support the data bandwidth required; pin count has only been increasing at 16% per year[182]).

Data and instructions have to be delivered to the processor, from storage, to keep up with the rate it handles them. Using faster memory chips to keep up with the faster processors is not usually cost effective. Figure 0.6 shows how processor performance has outstripped that of DRAM (the most common kind of storage used). See Dietz and Mattox[361] for measurements of access times to elements of arrays of various sizes, for 13 different Intel x86 compatible processors whose clock rates ranged from 100 MHz to 1700 MHz.

A detailed analysis by Agarwal, Hrishikesh, Klecker, and Burger[5] found that delays caused by the time taken for signals to travel through on-chip wires (12–32 cycles to travel the length of a chip using 35mm CMOS technology, clocked at 10GHz), rather than transistor switching speed, was likely to be a major performance factor in future processors. Various methods have been proposed[1007] to get around this problem, but until such processor designs become available in commercially significant quantities they are not considered further here.

### Cache

A commonly used technique for bridging the significant performance difference between a processor and its storage is to place a small amount of faster storage, a cache, between them. Caching works because of locality of reference, i.e., having accessed storage location X, a program is very likely to access a location close to X in the very near future. Research has shown[570] that even with a relatively small cache (e.g., a few thousand bytes) it is possible to obtain significant reductions in accesses to main storage. Dreyper[375] contains a detailed discussion of the characteristics of RAM storage used in PC-like computers.

Modern, performance-based processors have two or more caches. A level 1 cache (called the $L1$ cache), which can respond within a few clock cycles (two on the Pentium 4, four on the ULTRASPARC III), but is relatively small (8 K on the Pentium 4, 64 K on the ULTRASPARC III), and a level 2 cache (called the $L2$ cache) which is larger but not as quick (256 K/7 clocks on the Pentium 4). Only a few processors have further levels of cache. Main storage is significantly larger, but its contents are likely to be more than 250 clock cycles away.

Developer optimization of memory access performance is simplest when targeting processors that contain a cache, because the hardware handles most of the details. However, there are still cases where developers
