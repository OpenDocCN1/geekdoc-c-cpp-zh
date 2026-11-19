

### Algorithm 14.2.14 Trajectory Data Anonymizer
Input: Raw trajectory data table T
Input: Thresholds L, K, C, and K'
Input: Sensitive values S
Output: Anonymous T' that satisfies LKC-privacy
1: generate V(T) by Algorithm 14.2.13 and build MVS-tree;
2: generate U(T) by MFS algorithm and build MFS-tree;
3: while PG Table is not empty do
4: select a pair w that has the highest Score to suppress;
5: delete all MVS and MFS containing w from MVS-tree and MFS-tree;
6: update the Score(p) if both w and p are contained in the same MVS or MFS;
7: remove w from PG Table;
8: add w to Sup;
9: end while
10: forall w \in Sup, suppress all instances of w from T;
11: return the suppressed T as T';

| | b2 | d3 | e4 | f6 | c7 | e8 |
|---|---|---|---|---|---|---|
| PrivGain | 3 | 1 | 3 | 1 | 1 | 1 |
| UtilityLoss (+1) | 4 | 4 | 2 | 5 | 6 | 5 |
| Score | 0.75 | 0.25 | 1.5 | 0.2 | 0.16 | 0.2 |

The PG table, removes all the MVS and MFS that contain w; incrementally updates the Score of the affected candidates, and adds w to the set of suppressed values, denoted by Sup. Values in Sup are collectively suppressed in Line 10 in one scan of T. Finally, Algorithm 14.2.14 returns the anonymized T as T'. The most expensive operations are identifying the MVS and MFS containing w and updating the Score of the affected candidates. Below, we propose two tree structures to efficiently perform these operations.

### DEFINITION 14.6 MVS-tree
MVS-tree is a tree structure that represents each MVS as a tree path from root-to-leaf. Each node keeps track of a count of MVS sharing the same prefix. The count at the root is the total number of MVS. MVS-tree has a PG table that maintains every candidate pair p for suppression, together with its PrivGain(p). Each candidate pair in the PG table has a link, denoted by Link_p, that links up all the nodes in an MVS-tree containing p. PrivGain(p) is the sum of the counts of MVS on Link_p.

![](img/d26b616af703f079de5d6ddf63d95c83_290_0.png)

### FIGURE 14.1: MVS-tree and MFS-tree for efficient Score updates

![](img/d26b616af703f079de5d6ddf63d95c83_290_1.png)

### FIGURE 14.2: MVS-tree and MFS-tree after suppressing c4

### DEFINITION 14.7 MFS-tree
MFS-tree is a tree structure that represents each MFS as a tree path from root-to-leaf. Each node keeps track of a count of MFS sharing the same prefix. The count at the root is the total number of MFS. MFS-tree has a UL table that keeps the UtilityLoss(p) for every candidate pair p. Each candidate pair p in the UL table has a link, denoted by Link_p, that links up all the nodes in MFS-tree containing p. UtilityLoss(p) is the sum of the counts of MFS on Link_p.

### Example 14.5
Figure 14.1 depicts both an MVS-tree and an MFS-tree generated from Table 14.1, where

$V(T) = \{b2d3, b2c4, b2f6, c4c7, c4e8\}$ and
$U(T) = \{b2c5c6, b2c7c6, b2c7c6, d3c5c6, d3c4c6, d3c6c7, d3c7c6, d3c6c8\}$

with L = 2, K = 2, C = 50%, and K' = 2. Each root-to-leaf path represents one sequence of MVS or MFS. To find all the MVS (or MFS) containing c4, follow Link_c4 starting from the PG (or UL) table. For illustration purposes, we show PG and UL as a single table.

Table 14.5 shows the initial Score(p) of every candidate in the PG table in the MVS-tree. Identify the winner pair c4 from the PG table. Then traverse Link_c4 to identify all MVS and MFS containing c4 and delete them from the MVS-tree and MFS-tree accordingly. These links are the key to efficient Score updates and suppressions. When a winner pair w is suppressed from the trees, the entire branch of w is trimmed. The trees provide an efficient structure for updating the counts of MVS and MFS. For example, when c4 is suppressed, all its descendants are removed as well. The counts of c4's ancestor nodes are decremented by the counts of the deleted c4 node. If a candidate pair p and the winner pair w are contained in some common MVS or MFS, then UtilityLoss(p), PrivGain(p), and Score(p) have to be updated by adding up the counts on Link_p. A pair p is removed from the PG table if PrivGain(p) = 0. The shaded blocks in Figure 14.1 represent the nodes to be deleted after suppressing c4. The resulting MVS-tree and MFS-tree are shown in Figure 14.2. Table 14.6 shows the updated Score of the remaining candidate pairs. In the next iteration, b2 is suppressed and thus all the remaining MVs are removed. Table 14.3 shows the resulting anonymized table T' for (2, 2, 50%)-private.

| | b2 | d3 | f6 |
|---|---|---|---|
| PrivGain | 2 | 1 | 1 |
| UtilityLoss (+1) | 4 | 3 | 4 |
| Score | 0.5 | 0.33 | 0.25 |

## 14.2.2.3 Analysis

### THEOREM 14.4.2
Given a trajectory data table T and a LKC-privacy requirement, it is NP-hard to find the optimum anonymous solution.

### PROOF
The problem of finding the optimum anonymous solution can be converted into the vertex cover problem. The vertex cover problem is a well-known problem in which, given an undirected graph G = (V, E), it is NP-hard to find the smallest set of vertices S such that each edge has at least one endpoint in S. To reduce the problem into the vertex cover problem, we consider the set of candidate pairs as the set of vertices V. The set of MVS, denoted by V(T), is analogous to the set of edges E. Hence, the optimum vertex cover, S, means finding the smallest set of candidate pairs that must be suppressed to obtain the optimum anonymous data set T'. Given that it is NP-hard to determine the smallest set of vertices S, it is also NP-hard to find the optimum set of candidate pairs for suppression.

The presented trajectory anonymization method has two steps. In the first step, we determine the set of MVS and the set of MFS. In the second step, we build the MVS-tree and MFS-tree, and suppress the winner pairs iteratively according to their Score. We modified MAFIA [39], which is originally designed for mining maximal frequent itemsets, to mine MFS. Any alternative MFS algorithm can be used as a plug-in to the presented anonymization method. The most expensive operation of the method is scanning the raw trajectory data table T once to compute |T(q)| and |P(s/q)| for all sequence q in the candidate set Xi. This operation takes place during MVS generation. The cost of this operation is approximated as Cost = \(\sum_{i=1}^L m_i\), where mi = |Xi|. Note that the searching cost depends on the value of L and size of the candidate set. When i = 1, the candidate set Xi is the set of all distinct pairs in T. Hence, the upper limit of m1 = |d|, where |d| is the number of dimensions. It is unlikely to have any single pair violating the LKC-privacy; therefore, m2 = |d|(|d| - 1)/2. In practice, most of the candidate sets are of size-2; therefore, the lower bound of the Cost <= m1 + m2 = |d|^2. Finally, including the dependence on the data size, the time complexity of the presented anonymization algorithm is O(|d|^n).

In the second step, we insert the MVS and MFS into the respective trees and delete them iteratively afterward. This operation is proportional to the number of MVS and thus in the order of O(|V(T)|). Due to MVS-tree and MFS-tree data structures, the anonymization method can efficiently calculate and update the score of the candidate pairs.

## 14.2.3 Discussion

### 14.2.3.1 Applying LKC-Privacy on RFID Data
Radio Frequency IDentification (RFID) is a technology of automatic object identification. Figure 14.3 illustrates a typical RFID information system, which consists of a large number of tags and readers and an infrastructure for handling a high volume of RFID data. A tag is a small device that can be attached to a person or a manufactured object for the purpose of unique identification. A reader is an electronic device that communicates with the RFID tag. A reader broadcasts a radio signal to the tag, which then transmits its information back to the reader [204]. Streams of RFID data records, in the format of (EPC, loc, t), are then stored in an RFID database, where EPC (Electronic Product Code) is a unique identifier of the tagged person or object, loc is the location of the reader, and t is the time of detection. The path of an object, like the path defined in Chapter 14.2.1, is a sequence of paths that can be obtained by first grouping the RFID records by EPC and then sorting the records in each group by timestamps. A data recipient (or a data analysis module) could obtain the information on either specific tagged objects or general workflow patterns [105] by submitting data requests to the query engine. The query engine then responds to the requests by joining the RFID data with some object-specific data.

Retailers and manufacturers have created compelling business cases for deploying RFID in their supply chains, from reducing out-of-stocks at Wal-Mart to up-selling consumers in Prada. Yet, the uniquely identifiable objects pose a privacy threat to individuals, such as tracing a person's movements, and pro-

