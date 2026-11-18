![](bbox=[0.13, 0.08, 0.9, 0.42])

| AssetID | AssetName | Layer | solutionID |
|---|---|---|---|
| 1 | P | 1 | 1 |
| 2 | F | 2 | 1 |
| 3 | E | 2 | 1 |
| 4 | I | 3 | 1 |
| 5 | I | 3 | 1 |
| 6 | K | 3 | 1 |
| 7 | L | 4 | 1 |
| 8 | M | 4 | 1 |
| ... | ... | ... | ... |

| Relationship | HeadNode | TailNode |
|---|---|---|
| Compose | 1 | 2 |
| Realized by | 1 | 3 |
| Compose | 3 | 4 |
| Realized by | 3 | 5 |
| Associate with | 5 | 6 |
| Realized by | 4 | 7 |
| Realized by | 4 | 8 |
| ... | ... | ... |

Fig. 4. The graph feature tables.

Assuming that the asset database contains multiple asset solutions whose graph structures are shown as Fig. 3, the corresponding features extracted from asset solution 1 are shown in Fig. 4. For space limit, only parts of the features are shown in the figure. The relationship feature table and the asset node table can be joined to get the necessary asset information of the nodes in a relationship.

# ## 4. Query Processing Strategy

# ### 4.1 Graph Matching Strategy

A query graph is modeled as a hierarchical graph structure composing the required assets. After a query graph is given to the system, its graph features are extracted for using them as search targets. In the following, the three kinds of searching strategies: exactly matching, similar search, and aggregation search are introduced, respectively.