$4.3; it is a processor array which uses many simple processors, but which can adapt its physical structure in a limited way to accommodate a variety of data structures. The RPA is designed to support structure processing over the widest range of data structures, consistent with the adaptable grid network used; however, this is not as restrictive as would be expected, as will be seen later, for it includes structures such as binary trees. The RPA was developed at Southampton University with funding from the UK's Alvey program (Jesshope 1985, Jesshope 1986a, b, c, Jesshope et al 1986, Rushton and Jesshope 1986, Jesshope 1987a, b). It is similar to the DAP and connection machine in that it is an array of single-bit synchronous processing elements with a common microcontroller. It is not a true simd machine, however, as local modification of an instruction is allowed by distributing some of the control word fields across the array. This allows the array to adapt to different situations. Figure 3.57 illustrates this concept for rectangular arrays.

It is well known that a synchronous structure such as a large simd machine is limited in the size to which it can be extended, as clock and control information must be distributed to synchronise the system. Any skew in distributing these signals will reduce the clock frequency. There is therefore an optimal size of RPA which will depend on the characteristics of the implementation and

![](bbox=[0.2, 0.51, 0.78, 0.55])

![](bbox=[0.2, 0.56, 0.45, 0.73])

![](bbox=[0.2, 0.76, 0.68, 0.85])

FIGURE 3.57 A diagram showing the RPA's ability to adapt to different rectangular structures.