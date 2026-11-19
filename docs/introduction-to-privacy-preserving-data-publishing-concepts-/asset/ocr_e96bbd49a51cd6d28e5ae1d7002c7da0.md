```
Algorithm 13.2.9 The Greedy Algorithm
1: suppress all size-1 moles from D;
2: while there are minimal moles in D do
3:   suppress a remaining public item e with the maximum Score(e) from D;
4: end while;
```

Two questions remain. The first question is how to tell whether there are minimal moles in D at line 2. The second question is how to identify the public item e with the maximum Score(e) at line 3. Recomputing all minimal moles in each iteration is not scalable because the number of minimal moles is large. Another approach is finding all minimal moles in a preprocessing step and maintaining minimal moles in each iteration. Below, we describe the detail of finding minimal moles and maintaining minimal moles.

# 13.2.3.1 Finding Minimal Moles

A minimal mole contains no subset as a minimal mole. Thus one strategy for finding all minimal moles is examining i-itemsets in the increasing size i until an itemset becomes a mole for the first time, at which time it must be a minimal mole. If an examined i-itemset β is not a mole, we then extend β by one more item; such β is called an extendible non-mole. The benefit of this strategy is that all examined candidates of size i + 1 can be constructed from extendible non-moles of size i, so that we can limit the search to extendible non-moles in each iteration.

Let M_i denote the set of minimal moles of size i and let F_i denote the set of extendible non-moles of size i. For every β = <e_1, ..., e_{i+1}, e_i, e_{i+1}> in M_{i+1} or in F_{i+1}, by definition, no i-subset of β should be in M_i, and both of <e_1, ..., e_{i-1}, e_i> and <e_1, ..., e_{i-1}, e_{i+1}> should be in F_i. In other words, each β = <e_1, ..., e_{i-1}, e_i, e_{i+1}> in M_{i+1} and F_{i+1} can be constructed from a pair of <e_1, ..., e_{i-1}, e_i> and <e_1, ..., e_{i-1}, e_{i+1}> in F_i. This computation is given in Algorithm 13.2.10.

This algorithm shares some similarity with Apriori [18] for mining frequent itemsets. Apriori exploits the subset property that every proper subset of a frequent itemset is a frequent itemset. A minimal mole has the property that every proper subset of a minimal mole (and an extendible non-mole) is an extendible non-mole. To exploit the subset property, we have to construct M_{i+1} and F_{i+1} in parallel.

# 13.2.3.2 Maintaining Minimal Moles

After suppressing an item e in the current iteration in Algorithm 13.2.9, we shall maintain the set of remaining minimal moles, M*, and Score(e') for each remaining public item e'. Note that IL(e') defined by Sup(e') is unaffected by