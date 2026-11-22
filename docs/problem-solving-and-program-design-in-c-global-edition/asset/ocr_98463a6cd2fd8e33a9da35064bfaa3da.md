# FIGURE 9.24 Recursive Function Tower

```
/*
 * Displays instructions for moving n disks from from_peg to to_peg using
 * aux_peg as an auxiliary. Disks are numbered 1 to n (smallest to
 * largest). Instructions call for moving one disk at a time and never
 * require placing a larger disk on top of a smaller one.
 */
void
tower(char from_peg,
      char to_peg,
      char aux_peg,
      int n),
{
   if (n == 1) {
      printf("Move disk 1 from peg %c to peg %c\n", from_peg, to_peg);
   } else {
      tower(from_peg, aux_peg, to_peg, n - 1);
      printf("Move disk %d from peg %c to peg %c\n", n, from_peg, to_peg);
      tower(aux_peg, to_peg, from_peg, n - 1);
   }
}
```

The implementation of this algorithm is shown as function tower in Fig. 9.24. Function tower has four input parameters. The function call statement
tower('A', 'C', 'B', 5);
solves the problem that was posed earlier of moving five disks from peg A to peg C using B as an auxiliary (see Fig. 9.21).

In Fig. 9.24, when the terminating condition is true, a call to printf displays an instruction regarding moving disk 1. Each recursive step consists of two recursive calls to tower with a call to printf sandwiched between them. The first recursive call solves the problem of moving n – 1 disks to the auxiliary peg. The call to printf displays a message to move the remaining disk to the to peg. The second recursive call solves the problem of moving the n – 1 disks from the auxiliary peg to the to peg.

# TESTING

The function call statement
tower('A', 'C', 'B', 3);
solves a simpler three-disk problem: Move three disks from peg A to peg C. Its execution is traced in Fig. 9.25 and the output generated is shown in Fig. 9.26. Verify for yourself that this list of steps does indeed solve the three-disk problem.