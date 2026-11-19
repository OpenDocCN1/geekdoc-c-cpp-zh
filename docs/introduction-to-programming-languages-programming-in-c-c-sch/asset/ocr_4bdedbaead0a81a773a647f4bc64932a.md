![](bbox=[0.18, 0.09, 0.79, 0.34])

# Figure A.6. The organization of the game facility.

```
// This program implements the organization in figure A.5. The teams (data)
// are preloaded in the memory locations 21, 22, 23, 24, 25, 26, 27, 28.
// round 1, four matches
load R1, mem[21] // load the content in memory location 21 into R1
load R2, mem[22] // load the content in memory location 22 into R2
match R1, R1, R2 // call procedure match. The winner is put back into
R1
load R3, mem[23] // load the content in memory location 23 into R3
load R4, mem[24] // load the content in memory location 24 into R4
match R3, R3, R4 // call procedure match. The winner is put back into
R3
load R5, mem[25] // load the content in memory location 25 into R5
load R6, mem[26] // load the content in memory location 26 into R6
match R5, R5, R6 // call procedure match. The winner is put back into
R5
load R7, mem[27] // load the content in memory location 27 into R7
load R8, mem[28] // load the content in memory location 28 into R8
match R7, R7, R8 // call procedure match. The winner is put back into
R7
// round 2, two matches
match R1, R1, R3 // two winners in round 1 play and put winner in R1
match R5, R5, R7 // other two winners in round 1 play and put winner in
R5
// round 3, one match, and store the final result
match R1, R1, R5 // two winners in round 2 play and put winner in R1
store R1, mem[20] // store the champion in memory location 20
// the "match" instruction is implemented as a procedure
```