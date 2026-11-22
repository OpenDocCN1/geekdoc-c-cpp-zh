![](bbox=[0.18, 0.11, 0.82, 0.61])

FIGURE 2.48 The simultaneous calculation of 31 inner products, (A_i * B_i = 1, 31) using 15 MAX boards. The elements of B are broadcast one-by-one to all boards, and each board accumulates two inner products (S_i = S_i + A_iB_kj, k = 1, 2048).

The DO-I loop is implemented by the broadcast of the scalar quantity B(K,J) to all 31 cpus, multiplying it by the A(I,K) which is an element taken from the local vector A_i, and accumulating the inner product C(I,J) which is taken from the local vector C_i. In these operations all the 31 cpus work in lockstep (i.e. in unison) but on their own individual data (I is the cpu-number), that is to say the control is simd. The DO-K loop accumulates the inner product, and the DO-J loop moves from column to column. All