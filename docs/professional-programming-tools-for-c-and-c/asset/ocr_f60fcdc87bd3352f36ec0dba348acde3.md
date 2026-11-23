performance results. A branch misprediction costs 10-30 cycles.

# How to Use CacheGrind

Compile your program with debug symbols, and compiler optimisation turned to your release settings, to give a realistic simulation.

```
gcc -g -O3 main.c
valgrind --tool=cachegrind --branch-sim=yes ./my_program
```

The output from CacheGrind will list 3 sections:

+   1. Cache accesses for instruction fetches (prefixed by 'I').
+   2. Cache accesses for data fetches (prefixed by 'D').
+   3. Combined statistics for both.
+   4. Branch simulation statistics.

```
==1774== I  refs:     207,674
==1774== I1  misses:    1,097
==1774== LLi misses:   1,080
==1774== I1  miss rate:    0.53%
==1774== LLi miss rate:   0.52%

==1774==
==1774== D  refs:     67,889  (51,824 rd  + 16,065 wr)
==1774== D1  misses:   3,134   ( 2,501 rd  +   633 wr)
==1774== LD  misses:   2,595   ( 2,033 rd  +   562 wr)
==1774== D1  miss rate:    4.6%  (   4.8%  +    3.9%  )
==1774== LLd miss rate:    3.8%  (   3.9%  +    3.5%  )

==1774==
==1774== LL refs:      4,231  ( 3,598 rd  +   633 wr)
==1774== LL misses:    3,675  ( 3,113 rd  +   562 wr)
==1774== LL miss rate:     1.3%  (   1.2%  +    3.5%  )

==1774==
==1774== Branches:    40,098  (39,311 cond +    787 ind)
```