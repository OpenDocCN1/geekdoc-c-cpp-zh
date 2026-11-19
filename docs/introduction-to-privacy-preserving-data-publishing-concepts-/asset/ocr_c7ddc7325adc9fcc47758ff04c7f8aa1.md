Initial
Root
ANY_Job
Job PoB Sex | P2 | | P2[y] |
ANY_PoB M F
6 4
2 0

After Specialization on ANY_PoB
Link(Europe) Root
ANY_Job
Europe US
M F M
4 <- 4 0
2 0

# FIGURE 9.2: Evolution of Tree2 (y = HIV)

Initial
Root
ANY_Job
ANY_PoB
UK FR US
T2_Job T2_PoB Tr_PoB Tr.Zip a(x) a(x,y)
23 Z5 Z7 Z3 Z5 Z7 Z3
12 4 4 10 4 4 6
4 0 0 4 0 0 0

After Specialization on ANY_PoB
Root
ANY_Job
Europe US
UK Z5 Z3 Z5 Z7 Z3
8 4 4 10 4 4 2
4 0 0 4 0 0 0

# FIGURE 9.3: Evolution of X-tree

join attributes J = {PoB, Sex}, X1 = {PoB, Zip} and X2 = {Job, PoB}. Initially, all values for X2 are generalized to ANY_Job and ANY_PoB, and UCutJ contains these values. To find the winner w, we compute Score(v) for every v in UCutJ. Figure 9.2 shows (static) Tree1 for T1, grouped by X1 U J, and 9.2 shows on the left the initial Tree2 for the most generalized T2, grouped by X2 U J. For example, in Tree2 the partition generalized to {ANY_Job, ANY_PoB, M} on X1 has 6 records, and 2 of them have the value HIV.

Figure 9.3 shows the initial X-tree on the left, a(x) and a(x, y) in the X-tree are computed from Tree1 and Tree2. For example,
a(ANY_Job, ANY_PoB, UK, Z3) = 6 x 2 = 12,
a(ANY_Job, ANY_PoB, UK, Z3, HIV) = 2 x 2 = 4,

where the x2 comes from matching the left-most path in Tree2 with the left-most path in Tree1 on the join attribute J. In this initial X-tree, Ly(X) = 4/12 = 33%.

On specializing ANY_PoB -> {Europe, US}, three partitions are created in Tree2 as depicted in Figure 9.2 on the right. The X-tree is updated accord-