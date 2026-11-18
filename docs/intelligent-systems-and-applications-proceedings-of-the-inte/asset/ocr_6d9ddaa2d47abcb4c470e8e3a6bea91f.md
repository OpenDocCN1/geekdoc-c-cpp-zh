**Independent graph-based VSS schemes** In some case of choosing basis matrices, we see the next boring example, which has same row vectors in basis matrices. This means that different participants have same shares.

*Example 5.*

```
Adj(G) = \left[ \begin{array}{ccc} 0 & 1 & 1 \\ 1 & 0 & 0 \\ 1 & 0 & 0 \end{array} \right] , S_0 = \left[ \begin{array}{c} 1 \\ 0 \\ 1 \\ 0 \end{array} \right] , S_1 = \left[ \begin{array}{c} 1 \\ 0 \\ 0 \\ 1 \end{array} \right] .
```

Now we define new concept because we would like to exclude the above case.

**Definition 6 (Independent).** The GVSSS-(G, m) is called independent if all shadow images are different each other, strictly speaking, i, j (i != j) does not exist such that w_i-th vector in S_0 equal w_j-th vector in S_0 and w_i-th vector in S_1 equal w_j-th vector in S_1.

Note that example 2 is independent, but example 5 is not independent. We discuss independent graph-based VSS schemes and some results are obtained.

**Remark 7.** [symbol] independent GVSSS-(G, 2) <=> G in Ind(K_{2,2}).

*Example 8.*

```
Adj(G) = \left[ \begin{array}{cccc} 0 & 1 & 1 & 0 \\ 1 & 0 & 0 & 1 \\ 1 & 0 & 0 & 1 \\ 0 & 1 & 1 & 0 \end{array} \right] .

S_0 = \left[ \begin{array}{c} 1 \\ 0 \\ 1 \\ 0 \\ 0 \\ 1 \end{array} \right] , S_1 = \left[ \begin{array}{c} 1 \\ 0 \\ 0 \\ 1 \\ 0 \\ 1 \end{array} \right] .
```

**Remark 9.** [symbol] independent GVSSS-(G, 3) s.t. G not in Ind(K_{2,2}) => independent GVSSS-(G, 3) is optimal.

We can see that example 8 is optimal. Moreover, we obtain the following theorem and corollary obviously.

**Remark 10.** [symbol] GVSSS-(G, 2) <=> G in Ind(K_{a1, a2, a3, a4}(K_{2,2})).

**Remark 11.** [symbol] GVSSS-(G, 3) s.t. G not in Ind(K_{a1, a2, a3, a4}(K_{2,2})) => GVSSS-(G, 3) is optimal.

# ## 2.3 Classification of m* = 3

We already see that some optimal examples exist, so it is natural to have been renewal of interest in clarification of optimal graph-based VSS schemes. Several studies have been made on classification of optimal case in ordinary (non visual) secret sharing schemes [18], they restricted the number of participants and classified at small order.