
(Burns 1985) and Modula 2 (Wirth 1981) embody this technique. Access to the data is only provided through the shared procedures. The encapsulation of data and access mechanisms in this way defines the object, and an objective language is one which enforces this regime by building an impenetrable fortress around these objects. This can be done at a high level, such as in OBJECTIVE C and ADA (Cox 1986), or at a very low level in the system, as found in SMALLTALK 80 (Goldberg and Robson 1983).

Having encapsulated a programmer's efforts in the creation of such constrained objects, a mechanism must be provided in order to evolve or enhance that object, without a full-scale assault on its defences. This is the second technique of objective languages—inheritance. Inheritance allows the programmer to create classes of objects, where those classes of objects may involve common access mechanisms or common data formats. For example, given a class of objects 'array', we may wish to use this type to implement a subclass of objects 'string', which are based on array objects but have access mechanisms specific to strings. Conversely, given a set of access mechanisms to an object, we may wish to extend the range of type of that object, but exploit the access mechanisms which already exist. These are examples of inheritance. The mechanism for implementing inheritance is to replace the function or procedure call to an object by a mechanism involving message passing between objects. The message provides a key by which the access mechanism can be selected. This is equivalent to a late or delayed building of an access mechanism to a function call or procedure. Thus only at run time, when a selection is made from a class, is the appropriate access mechanism or data type selected.

The notion of encapsulation can readily be distributed for, as is indicated above, implementations are often based on message passing. The notion of inheritance is not so easily distributed, as it is based on a class tree defining and extending objects. A distributed implementation of a class of objects would, if naively mapped onto a processor tree, become heavily saturated at the root. However, by exploiting the applications parallelism and replicating the class structure (program) where required, an efficient mapping can result. What is more, because of the underlying packet nature of communications, a dynamic load balancing may be readily implemented. Object-oriented languages can then be considered as prime candidates for the efficient exploitation of parallel systems, where 'efficient' implies both programmer and machine utilisation efficiency. The field is new, however, and little work has been published to date in this area. The interested reader is referred to the OOPSLA 1986 proceedings, published as a special issue of the SIGPLAN notices (Meyrowitz 1986).

Although we have briefly reviewed some modern language trends, this chapter (with the exception of CMLISP) follows the trends in the development of imperative languages, and the way they have evolved to deal with various aspects of hardware parallelism. Section 4.3 deals with parallelism which is introduced through structure, as found in the simd-like architectures. These languages are ideal for array processors, such as the ICL DAP, and vector processors, such as the CRAY-1. Section 4.4 covers the use of process or task parallelism that is found in mimd systems. However, the most common exploitation of parallelism is provided by the automatic vectorising compilers used for FORTRAN on most vector computers. This form of parallelism is extracted from loop structures within sequential code. It has the advantage (the only advantage perhaps) that existing sequential code for production applications can benefit from the speed-up obtained from vector instruction sets implemented on pipelined floating-point units. This approach and its potential disadvantages are discussed in detail in §4.2 below.

## 4.2 IMPLICIT PARALLELISM AND VECTORISATION

### 4.2.1 Introduction

The high-level language has been developed as a programming tool to express algorithms in a concise and machine-independent form. One of the most common languages, FORTRAN, has its roots in the 1950s and because of this, it reflects the structure of machines from that era: computers which perform sequences of operations on individual items of scalar data. Programming in these languages therefore requires the decomposition of an algorithm into a sequence of steps, each of which performs an operation on a scalar object. The resulting ordering of the calculation is often arbitrary, for example when adding two matrices together it is immaterial in which order the corresponding elements are combined, yet an ordering must be implied in a sequential programming language. This ordering not only adds verbosity to the algorithm but may prevent the algorithm from executing efficiently.

Consider for example the following FORTRAN code to add two matrices:

```
DO 10 J=1,N
DO 10 I=1,N
A(I,J) = A(I,J) + B(I,J)
10 CONTINUE
```

Here the elements of A and B are accessed in column major order, which is, by definition, the order in which they are stored. On many computers, if this order had been reversed, the program would not have executed as efficiently. In this example, because no ordering is required by the algorithm, it is unwise to encode an ordering in the program. If no ordering is encoded the compiler may choose the most efficient ordering for the target computer. Moreover should the target computer contain parallelism, then some or all of the operations may be performed concurrently, without analysis or ambiguity.

The language APL (Iverson 1962) was the first widely used language which expressed parallelism consistently, although its aim was for concise expression of problems rather than their parallel evaluation. Iverson took mathematical concepts and notations and based a programming language on them. However, the major difference between the mathematical description of an algorithm and a program to execute it is in the description and manipulation of the data structures. APL therefore contains powerful data manipulation facilities.

Chapters 2 and 3 have described new developments in computer architecture. These architectures embed parallelism of one form or another into the execution of instructions in the machine. Computing has arrived therefore (nearly two decades after Iverson) at the situation where there is a need to express the parallelism in an algorithm for parallel execution.

### 4.2.2 The ideal approach

To illustrate the need described above consider the development of code, from the stated problem, to its execution in machine code on the target machine. The following four stages can be recognised, where the figure in brackets indicates the degree of parallelism to be found at that stage:

- (a) choose a suitable algorithm for the problem (P);
- (b) express the algorithm in a high-level language (L);
- (c) compile the language into machine-readable object code (O);
- (d) execute the code on the target machine (M).

The degree of parallelism is the number of independent operations that may be performed simultaneously (see §5.1.2).

In the ideal situation the degree of parallelism should not increase through this development process. We call this the principle of conservation of parallelism, i.e.,

$P \geqslant L \geqslant O \geqslant M$.

Programming languages that embody this ideal allow the programmer to express the parallelism of implementations of algorithms in terms of explicit language constructions, without being constrained by the nature of the target hardware. Should this expression of the algorithm give cause for inefficiency, then a transformation must be applied to impose order on the calculation. It takes only a little thought to verify that this principle is desirable; to translate a parallel operation into a sequence of steps requires only an
