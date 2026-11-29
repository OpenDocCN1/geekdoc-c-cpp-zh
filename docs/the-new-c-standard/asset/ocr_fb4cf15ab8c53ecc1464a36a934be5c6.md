| Program | %Instructions Altering Control Flow | %UB | %CB | %IC | %PC | %Ret | %Oth | %Conditional Branch Taken | Instructions Taken Between Branches |
|---|---|---|---|---|---|---|---|---|---|
| burg | 17.1 | 74.1 | 6.9 | 0.0 | 9.5 | 9.5 | 0.0 | 68.8 | 7.9 |
| diroff | 17.5 | 76.3 | 4.2 | 0.1 | 9.7 | 9.8 | 0.0 | 58.1 | 7.5 |
| tex | 10.0 | 75.9 | 10.7 | 0.0 | 5.8 | 5.8 | 1.9 | 57.5 | 13.2 |
| xfig | 17.5 | 73.6 | 7.5 | 0.6 | 8.6 | 9.2 | 0.3 | 54.8 | 7.8 |
| xtex | 14.1 | 78.2 | 7.7 | 0.2 | 6.0 | 7.9 | 0.2 | 59.3 | 8.1 |
| compress | 13.9 | 88.5 | 7.6 | 0.0 | 2.0 | 2.0 | 0.0 | 88.3 | 8.1 |
| eqntott | 11.5 | 93.5 | 2.1 | 1.5 | 0.7 | 2.2 | 0.0 | 90.3 | 9.3 |
| espresso | 17.1 | 93.2 | 1.9 | 0.1 | 2.3 | 2.4 | 0.1 | 61.9 | 6.3 |
| gcc | 16.0 | 78.9 | 7.4 | 0.4 | 6.1 | 6.5 | 0.8 | 59.4 | 7.9 |
| li | 17.7 | 63.9 | 8.7 | 0.4 | 12.9 | 13.2 | 0.9 | 49.3 | 8.9 |
| sc | 22.3 | 83.5 | 3.9 | 0.0 | 6.3 | 6.3 | 0.0 | 64.3 | 5.4 |
| Mean | 15.9 | 80.0 | 6.3 | 0.3 | 6.3 | 6.6 | 0.5 | 62.4 | 8.3 |

| Program | 10% | 20% | 30% | 40% | 50% | 60% | 70% | 80% | 90% | 95% | 99% | 100% | Static count |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| burg | 3 | 3 | 5 | 9 | 19 | 33 | 58 | 95 | 135 | 162 | 268 | 859 | 1,766 |
| diroff | 3 | 11 | 19 | 28 | 38 | 50 | 64 | 91 | 132 | 201 | 359 | 867 | 1,974 |
| tex | 3 | 7 | 15 | 26 | 39 | 58 | 89 | 139 | 259 | 416 | 788 | 2,369 | 6,050 |
| xfig | 8 | 31 | 74 | 138 | 230 | 356 | 538 | 814 | 1,441 | 2,060 | 3,352 | 7,476 | 25,224 |
| xtex | 2 | 8 | 15 | 22 | 36 | 63 | 104 | 225 | 644 | 1,187 | 2,647 | 6,325 | 21,597 |
| compress | 1 | 2 | 2 | 3 | 4 | 5 | 6 | 8 | 12 | 14 | 16 | 26 | 1,124 |
| eqntott | 1 | 1 | 1 | 3 | 2 | 2 | 2 | 3 | 4 | 4 | 7 | 496 | 1,636 |
| espresso | 4 | 10 | 19 | 30 | 44 | 63 | 88 | 121 | 163 | 221 | 470 | 1,737 | 4,568 |
| gcc | 13 | 38 | 77 | 143 | 245 | 405 | 641 | 991 | 1,612 | 2,309 | 3,724 | 7,639 | 16,294 |
| li | 2 | 4 | 7 | 11 | 16 | 22 | 29 | 38 | 52 | 80 | 128 | 557 | 2,428 |
| sc | 2 | 3 | 4 | 6 | 9 | 16 | 30 | 47 | 76 | 135 | 353 | 1,465 | 4,478 |
| Mean | 3 | 10 | 21 | 38 | 62 | 97 | 149 | 233 | 412 | 620 | 1,107 | 2,726 | 7,912 |

# Semantics

1783 A jump statement causes an unconditional jump to another place.

# Commentary

For the goto, continue, and break statements the other place is within the function body that contains the statement.

# Other Languages

Some languages allow labels to be treated as types. In such languages jump statements can jump between functions (there is usually a requirement that the function jumped to must have an active invocation in the current call chain at the time the jump statement is executed). In Algol 68 a label is in effect a function that jumps to that label. It is possible to call that function or take its address. In C terms: