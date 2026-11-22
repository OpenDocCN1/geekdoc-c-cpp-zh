# Optimization life cycle

The construction of an efficient application should perform the following development process:

+   1. Design. At first, the algorithms and data structures are designed in such a way that make sense for the application logic, and that is reasonably efficient, but without considering optimization. Where a data structure of wide usage is to be defined, whose optimal implementation is not obvious (for example, it is arguable if it is better to use an array or a linked list), an abstract structure is defined, whose implementation may be changed at the optimization stage.

+   2. Implementation. Then the code that implements the designed algorithms is written, following the guidelines that allow to avoid some inefficient operations, and to encapsulate the operations that will probably require optimization.

+   3. Functional testing. Then the resulting software is tested, to increase the probability that it doesn't have crippling defects.

+   4. Optimization (Tuning). After having completed the development of a correctly working application, the optimization stage begins, having the following sub-stages:
+   a. Performance testing. The commands with inadequate performance are spotted, that is the commands that, when processing typical data, require more time or more storage space than what it is specified by requirements are singled out.
+   b. Profiling (Performance analysis). For every command with inadequate performance, it is determined, by using a profiler, which portions of code are the so-called bottlenecks for that command, that is the portions of code where, between the beginning of the command and its completion, more time is spent and more memory space is allocated are singled out.
+   c. Algorithmic optimization. In bottlenecks, optimization techniques substantially independent from the programming language and totally independent from the platform are applied. They are the techniques that can be found in algorithm theory textbooks. This optimization consists in attempting to decrease the number of the executed machine instructions, and, in particular, the number of the calls to costly routines, or to transform the expensive instructions to equivalent but less costly instructions. For example, the quick sort sorting