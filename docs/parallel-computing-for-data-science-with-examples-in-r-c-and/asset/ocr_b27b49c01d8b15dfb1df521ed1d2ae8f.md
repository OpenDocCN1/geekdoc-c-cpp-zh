which returns **true** if x > y. Due to the way Thrust's sort function is set up, this amounts to specifying a descending-order sort. But we could set up a custom sort, with our own comparison function tailored to our application.

The fact that **Rcpp** and Thrust are both modeled after C++ STL makes them rather similar to each other; learn one, and then learning the other is much easier. Thus statements such as

```
thrust :: copy(dx.begin (), dx.end (), xb.begin ());
```

are straightforward.

# 10.6 Some Timing Comparisons

Here we compare R's built-in serial sort(), our multicore implementation of Bucket Sort, and Rth's rthsort() with an OpenMP backend.²

| n | function | # threads | time (s) |
|---|---|---|---|
| 50000000 | sort() | 1 | 11.132 |
| 50000000 | mcbsort() | 4 | 11.173 |
| 50000000 | rthsort() | 4 | 4.162 |
| 50000000 | mcbsort() | 8 | 11.009 |
| 50000000 | rthsort() | 8 | 3.852 |
| 100000000 | sort() | 1 | 21.445 |
| 100000000 | mcbsort() | 4 | 21.856 |
| 100000000 | rthsort() | 4 | 7.647 |
| 100000000 | mcbsort() | 8 | 22.137 |
| 100000000 | rthsort() | 8 | 7.728 |
| 250000000 | sort() | 1 | 90.079 |
| 250000000 | mcbsort() | 4 | 51.951 |
| 250000000 | rthsort() | 4 | 22.865 |
| 250000000 | mcbsort() | 8 | 51.005 |
| 250000000 | rthsort() | 8 | 19.806 |

Moving from R to C/C++ really paid off here. Note too that the pure R parallelization gave no speed advantage until we tried the largest size, n = 250000000. And even then, mcbsort() did not benefit when we increased the number of threads from 4 to 8.

² The directly OpenMP Quicksort in Section 10.4 was not included, as it was not called from R.