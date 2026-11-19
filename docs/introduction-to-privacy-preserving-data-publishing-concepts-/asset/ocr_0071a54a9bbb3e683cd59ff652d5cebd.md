```
**Algorithm 6.5.3 Bottom-Up Generalization**
1: while T does not satisfy a given k-anonymity requirement do
2:   for all critical generalization g do
3:     compute A_g(QID);
4:   end for
5:   find the Best generalization;
6:   generalize T by Best;
7: end while
8: output T;
```

ILPG(g), whereas a non-critical generalization g has PG(g) = 0 and infinite ILPG(g). Therefore, if at least one generalization is critical, all non-critical generalizations will be ignored by the ILPG(g) information metric. If all generalizations are non-critical, the ILPG(g) metric will select the one with minimum IL(g). In both cases, A_g(QID) is not needed for a non-critical generalization g. Based on this observation, Lines 2-3 in Algorithm 6.5.2 can be optimized as illustrated in Algorithm 6.5.3.

# 6.5.2 Data Structure

To further improve the efficiency of the generalization operation, Wang et al. [239] propose a data structure, called Taxonomy Encoded Anonymity (TEA) index for QID = D_1, ..., D_m. TEA is a tree of m levels. The i^{th} level represents the current value for D_j. Each root-to-leaf path represents a qid value in the current data value, with a(qid) stored at the leaf node. In addition, the TEA index links up the qids according to the generalizations that generalize them. When a generalization g is applied, the TEA index is updated by adjusting the qids linked to the generalization of g. The purpose of this index is to prune the number of candidate generalizations to no more than |QID| at each iteration, where |QID| is the number of attributes in QID. For a generalization g : child(v) -> v, a segment of g is a maximal set of sibling nodes, {s_1, ..., s_t}, such that {s_1, ..., s_t} \subseteq child(v), where t is the size of the segment. All segments of g are linked up. A qid is generalized by a segment if the qid contains a value in the segment.

A segment of g represents a set of sibling nodes in the TEA index that will be merged by applying g. To apply generalization g, we follow the link of the segments of g and merge the nodes in each segment of g. The merging of sibling nodes implies inserting the new node into a proper segment and recursively merging the child nodes having the same value if their parents are merged. The merging of leaf nodes requires adding up a(qid) stored at such leaf nodes. The cost is proportional to the number of qids generalized by g.