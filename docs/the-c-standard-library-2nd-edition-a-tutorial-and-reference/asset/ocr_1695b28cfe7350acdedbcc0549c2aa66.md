![](bbox=[0.25, 0.1, 0.75, 0.4])

*Figure 7.17. Internal Structure of Unordered Sets and Multisets*

![](bbox=[0.25, 0.48, 0.75, 0.78])

*Figure 7.18. Internal Structure of Unordered Maps and Multimaps*

tized constant time for insertions, deletions, and element search (“amortized” because the occasional rehashing that occurs can be a large operation with a linear complexity).

The expected behavior of nearly all the operations on unordered containers, including copy construction and assignment, element insertion and lookup, and equivalence comparison, depends on the quality of the hash function. If the hash function generates equal values for different elements,