definitions are recursive in nature. This also explains why we need to number the letters on the right-hand sides when they represent the same kind of construct. Each choice needs to be distinguished.

We note finally that the tokens in the grammar have been enclosed in quotation marks. This becomes an important point when we must distinguish between the symbol ‘1’ and the operation of addition on the integers, or 1, which it represents. Similarly, the symbol ‘3’ needs to be distinguished from its value, or the number 3.

We now survey the different formal semantic methods.

# 12.2 Operational Semantics

Operational semantics define the semantics of a programming language by specifying how an arbitrary program is to be executed on a machine whose operation is completely known.

We have noted in the introduction that there are many possibilities for the choice of a defining machine. The machine can be an actual computer, and the operational semantics can be specified by an actual translator for the language written in the machine code of the chosen machine. Such definitional interpreters or compilers have in the past been de facto language definitions (FORTRAN and C were originally examples). However, there are drawbacks to this method: The defining translator may not be available to a user, the operation of the underlying computer may not be completely specified, and the defining implementation may contain errors or other unexpected behavior.

By contrast, operational semantics can define the behavior of programs in terms of an abstract machine that does not need to exist anywhere in hardware, but that is simple enough to be completely understood and to be simulated by any user to answer questions about program behavior.

In principle, an abstract machine can be viewed as consisting of a program, a control, and a store or memory, as shown in Figure 12-4.

![](bbox=[0.29, 0.56, 0.71, 0.6])

Figure 12-4 Three parts of an abstract machine

An operational semantic specification of a programming language specifies how the control of this abstract machine reacts to an arbitrary program in the language to be defined, and in particular, how storage is changed during the execution of a program.

The particular form of abstract machine that we will present is that of a reduction machine, whose control operates directly on a program to reduce it to its semantic “value.” For example, given the expression (3 + 4) * 5, the control of the reduction machine will reduce it to its numeric value (which is its semantic content) using the following sequence of steps:

```
(3 + 4) * 5 => (7) * 5       — 3 and 4 are added to get 7
=> 7 * 5                     — the parentheses around 7 are dropped
=> 35                        — 7 and 5 are multiplied to get 35
```

In general, of course, the semantic content of a program will be more than just a numeric value, but as you will see, the semantic content of a program can be represented by a data value of some structured type, which operational semantic reductions will produce.