# 1.2.4 An algebraic-style structural notation (asn)

The first step in the creation of a classification scheme is the definition of a suitable notation. In order to differentiate between the computers described in this book, it should be more detailed than that of Flynn or Shore, and take explicit account of the successful pipelined designs. The notation is structural and based on a shorthand indicating the number of instruction, execution and memory units, and the manner of their interconnection and control. In this respect it is rather similar to a chemical formula, but the description of a computer is more complex: for example, in chemistry there is only one type of carbon atom,† whereas in a computer we must distinguish between many types of execution unit (integer, floating-point, pipelined, bit-serial, etc). An exact mathematical definition of the syntax of the notation is given in Backus Naur form (BNF) in Appendix 1. We give below a tutorial exposition with examples, and describe the semantics of the notation.

The notation regards a computer as a number of functional units that manipulate data, connected by data paths and operating under the control of instruction units. The simplest example of a von Neumann serial computer in the structural notation is

```
C = [I[E—M]]
```

which defines the computer C to be a single instruction processing unit I controlling the units in the brackets. These are a single execution unit E for performing arithmetic, connected by a single data path (the dash or so-called von Neumann bottleneck) to a single or unbanked memory unit M.

One can see from the above example that our notation is similar in intent to the pms (processor—memory—switch) level notation of Bell and Newell (1971); however it differs in some important ways that make it more suitable for our purpose. Our primary objective has been to allow concise one-line or few-line descriptions of the overall architecture in an algebraic style that lends itself to printing, typing and input to computer programs. In particular we desire a neat notation for arrays of processors of variable dimension and size, and are most interested in the numbers and type of data-manipulating units and how they are controlled.