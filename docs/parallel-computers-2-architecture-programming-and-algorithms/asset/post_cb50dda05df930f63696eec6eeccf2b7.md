
including those on irregular data structures. For example, other topologies, such as trees and graphs, may be efficiently implemented, although not with the dynamic flexibility of using a packet-based communications system. However, the mechanisms can also be exploited to provide reasonably efficient software implementations of packet routing over the RPA, as will be shown later.

The RPA approach to virtual structure parallelism allows a single code to be executed on different physical realisations of replicated systems, without any recoding; moreover, this is true at the low level, as microcode routines can adapt to different configurations of array size and structure by parametrisation.

### (ii) The RPA implementation

The RPA array is constructed from a very flexible processing element in a two-dimensional, four-connected lattice, with wrap-around at both edges. A single RPA system is illustrated in figure 3.58. The array of RPA PEs has

![](img/e827a1dffa5276576313dc41ef4c7c70_353_0.png)

FIGURE 3.58 The RPA computer system, showing the array, the controller and host, with the interaction between the three components.

been designed to act as a pool of virtual processors, connected according to the structure being processed. To achieve this, each PE must be considered as a bit slice of a larger processing unit, which will support a wide range of common microprocessor operations. The composite processing unit supports binary operations, a wide range of shift operations and bit-parallel arithmetic operations. These processing units can be configured, dynamically if required, from any connected path of RPA PEs. The most usual configurations are closed subgraphs of the RPA array, as these support cyclic and double-length shift operations in a single microcycle and also greatly simplify serial arithmetic when applied to words of data stored in processing units. For example, performing 16-bit arithmetic serially using four-bit processing units, the carry bit from one four-bit addition at the most significant bit will be adjacent to the least significant bit, where it will be required on the following cycle. If multi-bit processors are configured as closed loops of PEs, then the configurations will support the following operations:

- (1) all bitwise logical operations on two operands (two independently programmed operations can be performed in a single cycle);
- (2) single-length cyclic and planar (arithmetic) shifts;
- (3) double-length cyclic and planar (arithmetic) shifts;
- (4) broadcast of one bit to all other bits within a processor;
- (5) ripple-carry arithmetic with fast Manchester carry chain, performed in multiple 'byte' operations, with automatic handling of carry between sub-operations;
- (6) multiplication with full double-length result, using multiple ripple-carry adds (5), double-length shifts (3) and broadcast of bit data within 'bytes' (4).

The PE or bit slice has a four-bus structure, as shown in figure 3.59, with

![](img/e827a1dffa5276576313dc41ef4c7c70_354_0.png)

FIGURE 3.59 The RPA processing element (bit-slice).

two operand and two result buses. The ALU provides logical and bit-serial operations, using local operands only and the neighbour-select provides a means of transferring data from one PE to another. Bit-parallel arithmetic is made possible by the use of both ALU and neighbour-select, which together form a fast Manchester carry-chain adder. The key to the flexibility of the array lies in the use of three preset control fields, which are provided in each PE in the array, R in figure 3.59. These control fields determine switch settings and edge effects in arithmetic and shift operations.

Two of these fields, each of two bits, specify the control of the nearest-neighbour switch (left and right shifts). The reconfiguration register also contains a further two-bit field, which codes the significance of the PE in the larger processing unit. The codes used are for most significant bit, least significant bit and any other bit. The remaining code is used for a very powerful feature which allows the inputs from the switch to be connected directly to the outputs. This allows the distributed control of communications such as the row and column highways found in the ICL DAP and GEC GRID. However, it does this in a much more flexible manner, as the combination of direction and significance codes can be used to bus together any connected string of PEs. These bus connections may either be used to distribute data to all PEs so connected, or indeed be used to bypass PEs in order to implement connection structures that would not otherwise be possible, containing long-range connections.

The storage provided in each PE is stack-based. There is a bit stack and an activity stack, for storing single bits of data in a PE. Each comprises eight bits of data and both are identical, with the exception that the top bit of the activity stack can be used to conditionally disable the operation of the PE. Storage is also provided for words of data in the PE. These are arranged as a stack of eight-bit words with parallel-to-serial and serial-to-parallel conversion provided by a pair of shift registers. This structure allows bit-serial (or word-serial) arithmetic to be performed, without the awkward bit reversal encountered using stacks. Finally, a single-bit I/O port allows up to 64K bits of external storage to be connected to each PE.

The internal RAM has dual control mechanisms which allow stack or random access to the bytes of a word with local or global control of either. For example, the stack can be conditionally pushed or popped, depending on the value of the activity stack. The store structure also contains a full n-place shift, which is locally controlled, and comparator circuits between the two shift registers providing serial-parallel conversion. These facilities provide much enhanced floating-point capability within the array. For a given cycle time and array size, the floating-point performance of the RPA can be a factor of ten above that of the ICL DAP architecture. The price paid for this is a more complex processing element. At the time of writing, a test chip containing a single PE has been fabricated. It uses a 3 $\mu$m n-well CMOS process and occupies a little under 4 mm$^2$. We anticipate going into production with a 16-PE, which will occupy about 0.8 cm$^2$. Figure 3.60 shows the RPA test chip.

![](img/e827a1dffa5276576313dc41ef4c7c70_356_0.png)

FIGURE 3.60 A microphotograph of the RPA test chip showing one PE and additional test structures. This chip was fabricated at Southampton University.

### (iii) The RPA control system

Processor arrays, such as the DAP and connection machine, generally use a single controller to control all processors in the array. This gives a very cost effective machine by sharing a complex control mechanism between many processors. The RPA, however, departs from this control structure in two ways.

At one level the RPA can be considered as a MIMD system, with each 'processor' containing an array of processors under SIMD control. This structure (mimsimd) has also been proposed by a number of other designers (Lea 1986) and allows the exploitation of all forms of parallelism within applications. The synchronous component can exploit the parallelism found in structure, such as arrays, strings, lists and trees, and the event-synchronised MIMD layer can exploit the irregular or independent parallelism also found in many algorithms.

Although a single RPA/transputer system can be considered as a conventional SIMD array, each PE may, under locally determined conditions, store or generate some or all of its control word for use in subsequent operations. This adaptive modification of SIMD control allows each processor some autonomy of action. Most SIMD computers provide minimal control at the processor level, being usually restricted to a data-dependent on/off switch. This structure maintains the advantage of fine grain synchronisation while allowing a limited adaptability to differing processing requirements in the array.

Figure 3.58 shows the control structure of a single RPA. Two major control loops can be identified. The first is between the array and its microsequencer. This is conventional; the controller supplies microcontrol words and addresses to the array (a wide word data path) and receives condition signals from the array and possibly from the other devices in the system. The second control loop involves data from the array memory, which can be accessed by processes executing on the host system. This loop allows a coarser grain synchronisation that may involve events from other transputer/RPA systems. The use of this loop involves the initiation by the host of some action in the array, which will set data in the array memory; this data will subsequently be retrieved by the host and used to determine subsequent actions.

One of the major design goals of the RPA system has been to map this second control loop into an OCCAM programming model in such a way that the programmer can trade real and virtual concurrency in an application. This will allow for applications code to be ported between different transputer/RPA configurations.

The implementation alternatives in mapping the RPA control structure into OCCAM are determined by the granularity of processes running on the array. Should array processes be complete programs, running concurrently and perhaps communicating with the host? Or should they be considered as indivisible extensions to the host instruction set? It is the communications required between host and array which provide the discrimination between these two alternatives. If we define a basic array process as being an indivisible unit of computation, so far as communication between host and array is concerned, such that the order may be modelled by the following OCCAM fragment

```
-HOST PERCEPTION OF ARRAY ORDER
ARRAY! SOMETHING
ARRAY.PROCESS
ARRAY?SOMETHING.ELSE
```
