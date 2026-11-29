| Rule | Definition |
|---|---|
| [START-G-SS] | (par(S1, ..., Sn), s) =>_g ((S1, ..., Sn|_s), s) |
| [LOCAL-1G-SSS] | ((S1, s) =>_1 (S1', s')) / ((| ..., S1, ..., |, s) =>_g ((| ..., S1', ..., |, s')) |
| [LOCAL-2G-SSS] | ((S1, s) =>_1 s') / ((| ..., S1, ..., |, s) =>_g ((| ..., |, s')) |
| [COMM-G-SS] | ((S1, s) =>_1^c (S1', s'), (Sj, s) =>_j^c (Sj', s)) / ((| ..., S1, ..., Sj, ..., |, s) =>_g ((| ..., S1', ..., Sj', ..., |, s')) |

# Table 8.3 Synchronous communication: transition rules for the global level

# Problem 8.4 Let the statements S1, S2 and S3 be given by

```
S1 : x1 := 1;
   c?x2;
   if x1 = x2 then x1 := x1 + 1;
        a!x1
   else x2 := x2 + 1;
        b!x2

S2 : z1 = 5;
   z2 := 1;
   c!z2

S3 : r := 7;
   c!r + 2;
   a?r
```

Find all computation steps from par(S1, S2, S3) starting in state s where sx1 = sx2 = sr = sz1 = sz2 = 0.

As we can see from the semantics in this section and the ones that follow, parallel programs are in general nondeterministic, so, even in a setting where programs are known to terminate, there are complications: for a given initial state and a given statement, more than one final state may be possible.