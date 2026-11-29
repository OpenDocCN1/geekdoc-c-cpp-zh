Translator vendors targeting modern processors face an additional problem. Successful processors often contain a range of different implementations, creating a processor family, (e.g., the Intel Pentium series). These different processor implementations usually have different performance characteristics, and in the case of the switch statement different levels of sophistication in branch prediction. How does a translator make the decision on whether to use a jump table or if statements when the optimal code varies between different implementations of a particular processor?

A study by Uh and Whalley[14239] compared (see Table 1753.1) the performance of a series of if statements and the equivalent jump table implementation. For three of the processors it was worth using a jump table when there were more than two if statements were likely to be executed. In the case of the ULTRASPARC-1 the figure was more than eight if statements executed (this was put down to the lack hardware support for branch prediction of indirect jumps).

# Table 1753.1: Performance comparison (in seconds) of some implementation techniques for a series of if statements (contained in a loop that iterated 10,000,000 times) using (1) linear search (LS), or (2) indirect jump (IJ), for a variety of processors in the SPARC family; br is the average number of branches per loop. [459]

| Processor Implementation | 2.5br LS | 4.5br LS | 8.5br LS | 2.5br IJ | 4.5br IJ | 8.5br IJ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SPARCSTATION-IPC | 3.82 | 5.53 | 8.89 | 2.61 | 2.71 | 2.76 |
| SPARCSTATION-5 | 1.03 | 1.65 | 2.74 | 0.63 | 0.76 | 0.76 |
| SPARCSTATION-20 | 0.93 | 1.60 | 2.65 | 0.67 | 0.93 | 0.94 |
| ULTRASPARC-1 | 0.50 | 1.16 | 1.56 | 1.50 | 1.51 | 1.51 |

A case or default label is accessible only within the closest enclosing switch statement.

# Commentary

This requirement needs to be explicitly stated because there is no syntactic association between case labels and their controlling switch statement.

# Coding Guidelines

The issue most likely to be associated with a nested switch statement is source layout (because the amount of indentation used is often greater than in nested if statements). However, nested switch statements are relatively uncommon. For this reason the issue of the comprehension effort needed for this form of nested construct is not discussed.

The integer promotions are performed on the controlling expression.

# Commentary

The rationale for performing the integer promotions is the same as that for the operands within expressions.

# Common Implementations

When the controlling expression is denoted by an object having a character type the possible range of values is known to fit in a byte. Even relatively simple optimizers often check for, and make use of, this special case.

The constant expression in each case label is converted to the promoted type of the controlling expression.

# Commentary

Prior to this conversion the type of the constant expression associated with each case label is derived from the form of the literals and result type of the operators it contains. The relationship between the value of a case label and a controlling expression is not the same as that between the operands of an equality operator. The conversion may cause the rank of the case label value to be reduced. If the types of both expressions are unsigned it is possible for the case label value to change (e.g., a modulo reduction). Like all integer conversions undefined behavior may occur for some values and types.