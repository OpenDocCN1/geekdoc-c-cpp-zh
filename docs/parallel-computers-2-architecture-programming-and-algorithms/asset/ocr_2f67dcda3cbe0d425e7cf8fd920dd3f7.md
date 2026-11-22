systems or by shared memory, in larger numbers the inherent sequentiality of these communication methods produces bottlenecks. The designer is then forced to consider systems in which data is switched between processors. This switching can take place either in a fixed network, in which distances grow with the number of processors, or in a programmable connection network, in which the costs follow a square law. (The latter can also have considerable wiring problems.)

Figure 3.1 shows schematically a generic spatially replicated system. It is an attempt to distil the common features found in a wide variety of such systems, and in doing so perhaps reflects none. However, it does illustrate the major features of such architectures. These are: a parallel memory, from which many words may be accessed simultaneously; an array of processors; and the all-important switching circuits. The interprocessor switch provides a set of connections between ports on the processors, which may provide a small fixed set of permutations, or may indeed provide the complete set of all n! permutations. The processor-memory switch provides data paths between the various banks of memory and the processors. There are two sensible alternatives for this switch, one allows only the identity permutation and the other allows a given processor to access all memory banks. It should be noted that it may not be desirable to have an equal number of processors and memory banks in this latter case.

The differences between the many and diverse parallel architectures that may be found in the literature can be quantified by the following metrics:

+   (a) the first quantity is the size of the array and the power of the individual

![](bbox=[0.32, 0.6, 0.68, 0.83])

FIGURE 3.1 Diagram showing a generic spatially replicated system, where P1 to Pn are the processors and M1 to Mn are the memory modules.