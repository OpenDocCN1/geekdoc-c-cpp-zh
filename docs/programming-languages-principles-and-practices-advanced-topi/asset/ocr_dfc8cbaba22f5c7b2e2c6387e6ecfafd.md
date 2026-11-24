# 1.2.5 Control: Structured Abstractions

Structured control abstractions divide a program into groups of instructions that are nested within tests that govern their execution. They, thus, help the programmer to express the logic of the primary control structures of sequencing, selection, and iteration (loops). At the machine level, the processor executes a sequence of instructions simply by advancing a program counter through the instructions' memory addresses. Selection and iteration are accomplished by the use of branch instructions to memory locations other than the next one. To illustrate these ideas, Figure 1.4 shows an LC-3 assembly language code segment that computes the sum of the absolute values of 10 integers in an array named LIST. Comments have been added to aid the reader.

![](bbox=[0.156, 0.313, 0.853, 0.592])

Figure 1.4 An array-based loop in assembly language

If the comments were not included, even a competent LC-3 programmer probably would not be able to tell at a glance what this algorithm does. Compare this assembly language code with the use of the structured if and for statements in the functionally equivalent C++ or Java code in Figure 1.5.

![](bbox=[0.156, 0.713, 0.853, 0.842])

Figure 1.5 An array-based loop in C++ or Java

Structured selection and loop mechanisms are studied in Chapter 9.