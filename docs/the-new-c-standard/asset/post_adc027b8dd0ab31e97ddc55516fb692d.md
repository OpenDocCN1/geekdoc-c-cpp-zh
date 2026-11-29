
- Static analysis of the translated source code (i.e., the machine code making up the program image). Various heuristics have proven to be reliable indicators of branch direction. This technique is known as program-based branch prediction.

- Gather data on the branch decisions made during program execution. This profile of branch decisions is then used in a subsequent translation to build a program image whose branch instructions are encoded to specify the most frequent branch direction taken during the profiling executions. This technique is known as profile-based branch prediction.

## Static analysis of branch direction

The quantity measured in branch prediction is the miss rate (predicted destination incorrect), expressed as a percentage. The perfect predictor selects the branch direction based on the most common direction actually chosen, for each branch, over a large number of executions of the program. A study by Ball and Larus[87] analyzed translator generated machine code to create a number of heuristics that could be used to predict branch behavior. The heuristics found to be worthwhile (see Table 1739.1) were:

- Opcode heuristic. A relational comparison against zero is assumed to fail if it tests for less than (or less than or equal) and assumed to succeed if it tests for greater than (or greater than or equal).

- Loop heuristic. The successor does not postdominate 1739.1 the branch and is either a loop head or a loop preheader (i.e., passes control unconditionally to a loop head which it dominates). If the heuristic applies, predict the successor with the property.

- Call heuristic. The successor block contains a call or unconditionally passes control to a block with a call that it dominates, and the successor block does not postdominate the branch (many conditional calls handle exceptional cases, which are rarely taken). If the heuristic applies, predict the successor without the property.

- Return heuristic. The successor block contains a return or unconditionally passes control to a block that contains a return. If the heuristic applies, predict the successor without the property.

- Guard heuristic. Register r is an operand of the branch instruction, register r is used in the successor block before it is defined, and the successor block does not postdominate the branch (this test can only be performed after code generation and assumes that a translator has performed some form of optimizing register assignment). If the heuristic applies, predict the successor with the property.

- Store heuristic. The successor block contains a store instruction and does not postdominate the branch. If the heuristic applies, predict the successor without the property.

- Pointer heuristic. A test for equality between two pointers (one of them possibly being the null pointer constant) is assumed to fail. A test for inequality between two pointers (one of them possibly being the null pointer constant) is assumed to succeed.

Table 1739.1: Dynamic breakdown of non-loop branches for programs in SPEC89. % of All Branches is the percentage of all branches that are non-loop branches. Heuristics are the results of using the heuristics for predicting the target successor of each non-loop branch. Perfect the results for the perfect predictor. Random the results for predicting each non-loop target randomly. Big is the number of non-loop branches in the program contributing more than 5% of all dynamic non-loop branches (and in parenthesis as a percentage of non-loop branches. Based on Ball and Larus.[97]

| Program | % of All Branches | Heuristics | Perfect | Random | Big (%) | Program | % of All Branches | Heuristics | Perfect | Random | Big (%) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| gcc | 73 | 37 | 11 | 50 | 0 (0) | poly | 20 | 40 | 3 | 31 | 3 (54) |
| lcc | 71 | 32 | 12 | 52 | 1 (13) | fpppp | 86 | 42 | 9 | 41 | 0 (0) |
| qpt | 70 | 26 | 9 | 52 | 0 (0) | costScale | 71 | 29 | 21 | 49 | 6 (52) |
| compress | 66 | 40 | 18 | 66 | 6 (69) | doduc | 52 | 33 | 3 | 49 | 0 (0) |
| xlisp | 62 | 28 | 7 | 50 | 0 (0) | tomcatv | 38 | 2 | 0 | 50 | 2 (98) |
| addalg | 52 | 43 | 4 | 43 | 7 (67) | doduc | 38 | 15 | 8 | 46 | 4 (51) |
| ghostview | 52 | 16 | 30 | 47 | 4 (33) | sc22626 | 21 | 86 | 4 | 52 | 2 (97) |
| eqntott | 49 | 50 | 25 | 50 | 2 (92) | spicef | 18 | 26 | 8 | 61 | 8 (73) |
| ntr | 48 | 34 | 1 | 51 | 3 (25) | dsna7 | 10 | 32 | 4 | 55 | 4 (58) |
| grep | 44 | 1 | 0 | 3 | 3 (96) | matrix300 | 4 | 33 | 0 | 66 | 3 (99) |
| compress | 40 | 28 | 3 | 57 | 2 (10) | Mean | | 29 | 10 | 49 | |
| espresso | 37 | 26 | 13 | 42 | 3 (24) | Std.Dev. | | 12 | 8 | 13 | |
| awk | 29 | 14 | 3 | 57 | 4 (29) | | | | | | |

A more detailed analysis of this heuristic approach can be found in Deitrich.[348] An approach that looked at source code was investigated by Sokolova,[1289] who reported some improvements. Calder[191] trained a neural network, using a corpus of programs, to infer the branching behavior of new programs (they called the approach evidence-based static prediction).

## Conditional instructions

The extent to which large sophisticated branch prediction circuitry can be incorporated into processors used in resource limited environments is limited by the significant amount of power it consumes (up to 10% of a processor's total dynamic power dissipation,[1072] which drains batteries and heats up the device). An alternative solution to the bottleneck created by conditional branches is to do away with them. Some processors (e.g., ARM[94] and Intel Itanium[253,881,1072]) achieve this by making the execution of all instructions conditional. This is implemented by having a sequence of bits in the instruction encoding represent various conditions. During program execution fetched instructions are only executed if the condition encoded in their bit sequence is true. Conditional execution of instructions can be more efficient than using a conditional branch instruction when there are only a few nulled instructions (representing the unexecuted arm). Since the number of instructions in the arms of if statements is often small, use of such instructions can often be worthwhile ([253] gives empirical results).

The following discussion and example is based on one appearing in the Intel XSCALE Microarchitecture Programmers Reference Manual.[639]

```
int f(int x)
{
    if (x > 10) /* if-cond */
        return 0; /* if-stmt */
    else
        return 1; /* else-stmt */
}
```

The unoptimized machine code generated, using branch instructions, for the if statement usually has the form:

```
cmp r0, 10
ble L1
mov r0, 0
b   L2
L1: mov r0, 1
L2:
```

while that generated using conditional instructions has the form:

```
cmp   r0, 10
movgt r0, 0
movle r0, 1
```

Intel recommend [639] using the conditional instruction form when:

N1_C x P1/100 + N2_C x (100 - P1)/100 <= N1_B x P1/100 + N2_B x (100 - P1)/100 + P2/100 x 4   (1739.1)

where:

- N1B: Number of cycles to execute the if_stmt assuming the use of branch instructions.
- N2B: Number of cycles to execute the else_stmt assuming the use of branch instructions.
- P1: Percentage of times the if_stmt is likely to be executed.
- P2: Percentage of times a branch misprediction penalty is likely to be incurred.
- N1C: Number of cycles to execute the if-else portion using conditional instructions assuming if-cond to be true.
- N2C: Number of cycles to execute the if-else portion using conditional instructions assuming the if-cond to be false.

The code generated above requires three cycles to execute the else-stmt and four cycles for the if-stmt, assuming best-case conditions and no branch misprediction penalties.

## Coding Guidelines

### 1 Introduction

Source code comprehension that involves a controlling expression of an if statement can have many facets. Some of these include the following:

- Comprehending the conditional expression itself. In particular the conditions under which it is true and false. These issues are discussed in detail in this subclause.
- Interpreting the conditional expression within the application domain. A conditional expression is used to make one of two choices and these may be driven by applications requirements (e.g. line_len < MAX_LINE_LEN might be the implementation of a requirement on the maximum number of characters that can appear on an output line). These application mapping comprehension issues are outside the scope of these coding guideline subsections and are not discussed further here.
- Control flow dependencies. An if statement may be nested within other if statements. The conditions represented by the additional controlling expressions must need to be taken into account.
- Data dependencies. When reading statements whose execution is directly affected by the flow of control of the conditional expression (e.g., an assignment statement in one of the arms of an if statement). These statements may need to be processed in the context of the conditions interpretation with the application or may involve operands that appear in the condition. For instance, in:

```
1   if ((x > y) && (x < z))
2   {
3       p++;
4       q=z=Y;
5       ...
```
