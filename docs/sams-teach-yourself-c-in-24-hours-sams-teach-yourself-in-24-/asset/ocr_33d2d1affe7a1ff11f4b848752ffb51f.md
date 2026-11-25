# # Employing Object-Oriented Analysis and Design

# ## What You'll Learn in This Hour:

+   - How to analyze problems from an object-oriented perspective
+   - How to design your program from an object-oriented perspective
+   - How to apply the syntax of C++ to implement design objectives
+   - How to design for reusability and extensibility

# ## The Development Cycle

Many volumes and references have been written about the development cycle. Some propose a _waterfall_ technique, in which designers determine what the program should do. Architects determine how the program will be built, what classes will be used, and so forth. Programmers implement the design and architecture. By the time the design and architecture are given to the programmer, they are complete; all the programmer needs to do is implement the required functionality.

Even if the waterfall technique worked, it would probably be a poor technique for writing good programs. As the programmer proceeds, there is a necessary and natural feedback between what has been written so far and what remains to be done. While it is true that good C++ programs are designed in great detail before a line of code is written, it is not true that design remains unchanged throughout the cycle.

The amount of design that must be finished up front, before programming begins, is a function of the size of the program. A highly complex effort, involving dozens of