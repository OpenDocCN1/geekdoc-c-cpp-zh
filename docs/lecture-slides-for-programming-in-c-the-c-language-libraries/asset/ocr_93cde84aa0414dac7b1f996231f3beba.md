| Memory | Cache |
| :--- | :--- |
| Block 0 | Block 0 |
| Block 1 | Block 1 |
| Block 2 | Block 2 |
| Block 3 | Block 3 |
| Block 4 | Block 4 |
| Block 5 | Block 5 |
| Block 6 | Block 6 |
| Block 7 | Block 7 |
| Block 8 | |
| Block 9 | |
| Block 10 | |
| Block 11 | |
| ... | |
| M-1 | |

+   - memory block i can only be placed in cache block mod(i,N), where N is number of blocks in cache

+   - for example, if N = 8 (as above), memory block 10 can only be placed in cache block mod(10, 8) = 2 [recall: mod(1010_2, 2^3) = 010_2 = 2]