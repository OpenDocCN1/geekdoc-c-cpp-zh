# Remarks on Assumption of Optimal-Replacement Policy

+   reasonable to question validity of assumption of optimal-replacement policy in idealized cache model

+   Sleator and Tarjan (1985) have shown that amortized cost of LRU replacement policy within constant factor of optimal replacement policy

+   suppose that algorithm that incurs Q cache misses on ideal cache of size M

+   then, on fully-associative cache of size 2M that uses LRU replacement policy, at most 2Q cache misses

+   therefore, to within constant factor, LRU replacement as good as optimal replacement

+   implication is that for asymptotic analysis can assume optimal or LRU replacement as convenient

+   in this sense, assumption of optimal-replacement policy is quite reasonable