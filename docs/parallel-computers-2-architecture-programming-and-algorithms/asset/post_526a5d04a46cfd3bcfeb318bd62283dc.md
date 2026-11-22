
complexity, but for an effective system there must be a balance of load between communication and processing and, as indicated above, this load balancing is biased against communication as the degree of replication increases.

Generally the most efficient replicated systems either communicate data or programs between processors, whichever requires the least bandwidth. For example, if two processors need to enter into a sustained communication with each other, it may well be appropriate for the code of each processor to gravitate to each other, rather than for data to be passed between them. In simd machines of course it is only necessary to pass data.

### (iii) Control flow

Considering just control flow architectures, there is still a wide choice in the implementation of control strategy in a replicated system. For example, if we use a single central controller for all processors, then we have a simd machine. The 'alternative' is to make each processor obey its own instruction stream by giving it an autonomous controller. If this is the case, then we have the mimd machine in Flynn's categorisation. However, between these two extremes lies a whole range of control strategies.

Consider the following example: at one level of a given architecture we may find an array of processors under mimd control, but each 'processor' may also contain an array of processors under simd control. This structure has been proposed by a number of designers (Pease 1977, Jeshop 1986a, b, c, Lea 1986).

Alternatively, consider the case where we have a single central controller which provides most of each control word for a simd array, but where each of the processors may also provide local control information, depending on local conditions. Most simd computers provide at least a rudimentary amount of control at the processor level, although this is usually restricted to an on/off switch. In other arrays more control fields have been devolved to the processors, while maintaining overall synchronisation and sequencing centrally. If such an array has a significant amount of local control it is said to be adaptive. An example of an adaptive array is considered in §3.5.4.

The control of an array may also have a number of levels; indeed this technique is often used to combat complexity in control unit design. It is possible that at one level the array may be synchronised, under the control of a single instruction stream, but that at lower levels (microcode for example) different instruction sequences may be obeyed. Thus, depending on local state, the local microcontroller may take autonomous action, albeit in response to an identical broadcast instruction. Such a system was proposed by Pease (1977) and implemented in Baba (1987).

In reality these decisions related to control and illustrated by the examples above are merely engineering decisions based on the implementation technologies. Unlike the distinction between declarative and control flow, these decisions are not decisions of philosophy, for in practice any form of control may be simulated by any other. However, a penalty in efficiency will be paid if the control structure does not match the algorithm. Running simd programs on mimd machines is wasteful in hardware, and may pay a large penalty in synchronisation overhead, whereas the opposite would require the simd machine to run an interpreter, probably very inefficiently, which could then interpret a processor's data as instructions.

Whatever the choices then, decisions will be made based on technological restrictions and likely applications. For example, if implementing a replicated system to perform binary image processing, a single-bit serial processor would be a good choice of processor. However, a mimd construction of single-bit processors would not be efficiently implemented because of the large overhead added by the controller and program store. A simd machine would therefore be most appropriate. Unfortunately, when entering the realm of replicated systems, there is no universal solution, or at least one has not yet been discovered.

## 3.2.3 The distribution of processing power

One of the major and most controversial issues concerned with replication is the distribution of processing power. Designs have been produced in which the number of processors varies from a few tens to many thousands. Obviously for a given cost, the more complex the processor, the fewer can be combined in a single array. This is a classic trade-off problem, between the power of the individual processor and the size of the processor array. What then are the factors influencing this decision?

One major factor, which has already been discussed in Chapter 1, is the applicability of a parallel computer to a given set of problems. The more parallel a computer is, the more specialised it becomes. This is really an efficiency argument, for if the problem is less parallel than the computer, then the efficiency of the computer suffers. However, this argument may be countered for a large range of applications, as for these, parallel algorithms exist; see Chapter 5. Quantifying the amount of parallelism is obviously impossible, unless the size and type of the problem is known. However, for a large class of problems, the amount of parallelism which may be exploited is far greater than the largest arrays being built c. 1988. Moreover, the size of these problems is likely to increase with the processing power available and, for a processor of fixed complexity, this will vary with the amount of replication. However, for a certain class of problems a small amount of parallelism may be desirable and this need will be met by small arrays of very powerful processors, employing relatively expensive floating-point hardware, or indeed by pipelined vector computers. For other problems, parallelism is feasible on a large scale and other considerations may be taken into account.

The simplest of all processors use the bit-serial approach and many thousands of these may be combined very cheaply, by exploiting VLSI technologies. In this way the processing power is spread very thinly over a single bit slice of the data, which must be highly parallel. It can be seen that given the parallelism, this approach provides very efficient use of the hardware for all forms of data: boolean, character, integer and floating-point. It can also be shown that, for a given number of logic elements, this approach provides the maximum computational power at least for simple operations.

Consider as a simple problem the addition of a number of pairs of b-bit numbers (N say, where N >= b), given b 1-bit full adders with delay time \(\tau_{FA}\). Figure 3.2 gives the truth table for a full adder and also shows an implementation.

One solution to the problem is to link the full adders in a chain, which then adds all bits within a word. This is sometimes called a parallel adder

| A | B | Cin | P | G | S | Cout |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 | 1 | 1 | 1 |

![](img/e827a1dffa5276576313dc41ef4c7c70_270_0.png)

FIGURE 3.2 Truth table and circuit diagram for a full adder, constructed from exclusive-OR and NAND gates. The inputs are A, B and a carry-in signal Cin, and the outputs are S (the sum) and Cout the carry-out. The truth table also shows the signals P and G, functions of A and B only, indicating that a carry is propagated at this position or generated at this position.

![](img/e827a1dffa5276576313dc41ef4c7c70_271_0.png)

FIGURE 3.3 Parallel or ripple carry adder.

and is shown in figure 3.3. It can be seen however, that the process is not parallel at all, it is sequential. The carry out from the first 1-bit adder is only defined after time \(\tau_{FA}\) from A, B and \(C_{in}\) all being available, where \(\tau_{FA}\) is the delay introduced by two NAND gates and an exclusive or gate. This carry is then required as input to the second adder in the chain. A more apt description of this adder is given by its alternative name, the ripple carry adder. The total delay, \(t_r\), for the \(b\)-bit ripple addition is given by

\(t_r = \tau_{FA} + 2(b-1)\tau_d\) (3.1)

where \(\tau_d\) is the delay introduced by one NAND gate. Therefore, ignoring memory access time, the solution to our problem will be given by \(N\) times equation (3.1). We call this time \(T_r\):

\(T_r = N[\tau_{FA} + 2(b-1)\tau_d]\). (3.2)

The bit-slice approach uses each 1-bit adder as an independent unit, which adds pairs from different words in parallel. The carry out from one step must be held in a register, for input at the next step. This is illustrated in figure 3.4 and the time to add each bit slice, \(t_b\), is given simply by:

\(t_b = \tau_{FA} + \tau_r\) (3.3)
