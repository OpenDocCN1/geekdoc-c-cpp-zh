# 3.3 Encoding complex event sequence

In the encoding complex event sequence phase, we associate each frequent simultaneous event set with a unique ID and construct an encoded event sequence EES composed of these IDs.

Example 2. Consider the sequence in Figure 1(a) and minsup = 5. After processing phase 1 of TEM-SES, the resultant frequent simultaneous event set and their minimal occurrences are shown in Figure 2. For the simultaneous event set, its occurrence set is equal to its minimal occurrence set. Then, we associate each frequent simultaneous event set with a unique ID, for instance, simultaneous event set (A, C, F) is encoded as ID #3. As shown in Figure 3, the encoded event sequence records the set of frequent simultaneous event set that occurs at each time point. For example, #1, #4 and #10 occur at time point 7, it means that simultaneous event sets (A), (A, F) and (F) occur at time point 7.

# 3.4 Mining frequent target episodes

The complete algorithm of TEM-SES is illustrated in Figure 4. Lines 1 and 2 represent phase 1 and phase 2 of TEM-SES, respectively. Line 4 represents phase 3 of TEM-SES. TEM-SES only grows the target episodes in the mining process. TEM-SES generates new target episodes by making serial concatenation of ID and frequent target episodes.

| ID | Frequent SES | Minimal occurrences set |
|---|---|---|
| #1 | (A) | {[1,1], [4,4], [7,7], [8,8], [11,11], [14,14]} |
| #2 | (A, C) | {[1,1], [4,4], [8,8], [11,11], [14,14]} |
| #3 | (A, C, F) | {[1,1], [4,4], [8,8], [11,11], [14,14]} |
| #4 | (A, F) | {[1,1], [4,4], [7,7], [8,8], [11,11], [14,14]} |
| #5 | (B) | {[3,3], [6,6], [9,9], [12,12], [16,16]} |
| #6 | (B, D) | {[3,3], [6,6], [9,9], [12,12], [16,16]} |
| #7 | (C) | {[1,1], [4,4], [8,8], [11,11], [14,14], [15,15]} |
| #8 | (F) | {[1,1], [4,4], [8,8], [11,11], [14,14], [15,15]} |
| #9 | (D) | {[3,3], [6,6], [9,9], [12,12], [14,14]} |
| #10 | (F) | {[3,3], [5,5], [6,6], [8,8], [12,12], [13,13], [16,16]} |

Fig. 2. Example of frequent simultaneous event sets

```
```
#10 #10 #10 #10 #10
#8 #8 #8 #8 #8
#7 #7 #7 #7 #7
#4 #4 #4 #4 #4 #10
#3 #3 #3 #3 #3 #3 #3 #9
#2 #2 #2 #2 #2 #2 #2 #2 #9
#1 #1 #1 #1 #1 #1 #1 #1 #7 #7 #7 #7 #5
 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16
```
```

Fig. 3. Example of encoded event sequence