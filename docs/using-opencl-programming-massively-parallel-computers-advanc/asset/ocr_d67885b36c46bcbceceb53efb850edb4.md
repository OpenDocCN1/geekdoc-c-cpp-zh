```
kernel // (())
__attribute__((reqd_work_group_size(BLOCK_SIZE, BLOCK_SIZE, 1)))
void matrix mul lx(
global FLOAT_TYPE *c,
const global FLOAT_TYPE *A,
const global FLOAT_TYPE *B,
int2 a, int2 b
) // (2)
{
// (3)
const FLOAT_TYPE IA [BLOCK_SIZE] [BLOCK_SIZE];
const int lx = get_local_id(0);
const int gx = get_group_id(0);
const int x = get_global_id(0); // column
const int ly = get_local_id(1);
const int gy = get_group_id(1); // row
const int y = get_global_id(1);
int k, d;
FLOAT_TYPE sum = 0;
// (3)
for (k = 0; k < a.x; k += BLOCK_SIZE) {
// (4)
barrier(CLK_LOCAL_MEM_FENCE); // crucial for correctness
// (5)
IA [lx] [ly] = A [a.x * (gy * BLOCK_SIZE + ly) + k + lx];
// (6)
barrier(CLK_LOCAL_MEM_FENCE); // crucial for correctness
// (7)
for (d = 0; d < BLOCK_SIZE; d++) {
sum += IA [d] [ly] * B [b.x * (k + d) + x]; // using local memory!
}
}
C [b.x * y + x] = sum;
}
```

# Listing 3.62: Matrix multiplication with local memory used for caching the A matrix elements.

In figure 3.16, this phase for one row is marked by (5). The local memory buffer in the figure is shown as a square below the A matrix.

A very important element that appears in this version of matrix multiplication is the barrier. Memory synchronization must be used in order to ensure memory coherency. When any of the barriers is omitted, then the results of the multiplication are undefined. The first barrier ensures that all local memory reads are finished, so a work-item will not overwrite memory that is read by another work-item. The second barrier guarantees that reading from the local memory will occur only after the writes are done.

When the block fragment of A matrix is copied to the local memory, then the ordinary multiplication operation is performed — but this time using the local memory buffer instead of the global memory. This step is also marked on figure 3.16 by the