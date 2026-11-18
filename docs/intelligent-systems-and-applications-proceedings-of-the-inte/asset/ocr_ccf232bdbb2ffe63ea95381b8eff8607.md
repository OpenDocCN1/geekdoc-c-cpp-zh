# 2.2 Research Problem

Consider any table T in HBase. T may consist of a large number of key-value pairs (denoted by kv), each associated with a timestamp (t). We define T as follows:

# Definition 1. A table T consists of key-value pairs T = {kv(t) : 0 ≤ t ≤ tc}, where 0 is the initial clock time and tc is the present system clock.

# Definition 2. Given two time instances t1 and t2 (where t1 ≤ t2 ≤ tc), historical data (key-value pairs) with respect to T are Ts = {kv(t) : kv(t) ∈ T and t1 ≤ t ≤ t2}.

Data and key-value pairs are interchangeable in this paper. Clearly, Ts ⊆ T is a subset of key-value pairs in T for a time period between t1 and t2. T may be partitioned into a number of regions. These regions are allocated to and served by different region servers in the HBase cluster, which results in the possibility that the set of key-value pairs in Ts may appear in distinct region servers.

# Definition 3. A row key is a prefix string of kv's key that uniquely differentiates distinct key-value pairs in T.

# Definition 4. Let R be a region of T if R ⊆ T and R contains key-value pairs with consecutive row keys in alphabetical order.

# Definition 5. Let R be the complete set of regions with respect to T, and R = {R1, R2, ..., Rk} such that

+   - Ri is a region of T for any 1 ≤ i ≤ k.

+   - Ri ∩ Rj = ∅ for any 1 ≤ i ≤ k, 1 ≤ j ≤ k and i ≠ j;

+   - R = ∪1≤i≤k Ri = T.

# Definition 6. An HBase cluster S that consists of r region servers, denoted by S = {S1, S2, ..., Sr} is valid if any Ri ⊂ R is allocated to a unique Sj at any time instance, where 1 ≤ i ≤ k and 1 ≤ j ≤ r.

Here, Rk may be reallocated from one region server to another due to failure recovery or load balancing in HBase.

We are now ready to define the research problem, namely, the data recovery problem, studied in this paper.

# Definition 7. Given T, the current system clock tc, and any two time instances t1 ≤ t2 (where t2 ≤ tc), then the table restoration process is to find a subset of T, denoted by Ts, such that

```
Ts = {kv(t) : kv(t) ∈ T and t1 ≤ t ≤ t2}. (1)
```

# Definition 8. Given Ts and an HBase cluster S, the table deployment process partitions key-value pairs in Ts into a number of regions and assigns these regions to region servers in S such that S is a valid HBase cluster.