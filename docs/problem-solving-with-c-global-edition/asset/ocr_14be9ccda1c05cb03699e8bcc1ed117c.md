Note that the sorted subarray has grown by one entry.

Repeat the process for the first to-be-sorted subarray entry, a[2], finding a place where a[2] can be placed so that the subarray remains sorted. Since a[2] is already in place—that is, it is larger than the largest element in the sorted subarray—the inside loop has nothing to do.

The result is as follows:

| sorted | | | | to-be-sorted | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| a[0] | a[1] | a[2] | a[3] | a[4] | a[5] | a[6] | a[7] | a[8] | a[9] |
| 6 | 8 | 10 | 2 | 16 | 4 | 18 | 14 | 10 | 12 |

Again, pick the first to-be-sorted array element, a[3]. This time the inside loop has to swap values until the value of a[3] is in its proper position. This involves some swapping:

| sorted | | | | to-be-sorted | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| a[0] | a[1] | a[2] | a[3] | a[4] | a[5] | a[6] | a[7] | a[8] | a[9] |
| 6 | 8 | 10<-->2 | | 16 | 4 | 18 | 14 | 10 | 12 |

| sorted | | | | to-be-sorted | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| a[0] | a[1] | a[2] | a[3] | a[4] | a[5] | a[6] | a[7] | a[8] | a[9] |
| 6 | 8<-->2 | 10 | | 16 | 4 | 18 | 14 | 10 | 12 |

| sorted | | | | to-be-sorted | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| a[0] | a[1] | a[2] | a[3] | a[4] | a[5] | a[6] | a[7] | a[8] | a[9] |
| 6<-->2 | 8 | 10 | | 16 | 4 | 18 | 14 | 10 | 12 |

The result of placing the 2 in the sorted subarray is

| sorted | | | | to-be-sorted | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| a[0] | a[1] | a[2] | a[3] | a[4] | a[5] | a[6] | a[7] | a[8] | a[9] |
| 2 | 6 | 8 | 10 | 16 | 4 | 18 | 14 | 10 | 12 |

The algorithm continues in this fashion until the to-be-sorted array is empty and the sorted array has all the original array's elements.