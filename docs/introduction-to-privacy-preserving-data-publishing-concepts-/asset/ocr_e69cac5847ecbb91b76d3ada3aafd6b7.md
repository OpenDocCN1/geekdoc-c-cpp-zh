# Table 7.2: The masked table, satisfying {(QID1, 4), (QID2, 11)}

| Rec ID | Education | Gender | Age | ... | Count |
|---|---|---|---|---|---|
| 1-7 | Junior Sec. | ANY | [1-37) | ... | 7 |
| 8-12 | 11th | ANY | [1-37) | ... | 5 |
| 13-16 | 12th | ANY | [37-99) | ... | 4 |
| 17-26 | Bachelors | ANY | [37-99) | ... | 10 |
| 27-34 | Grad School | ANY | [37-99) | ... | 8 |
| | | | Total: | ... | 34 |

# ## 7.2.4 Evaluation

This step compares the raw cluster structure found in Step 1 in Chapter 7.2.2, denoted by C, with the cluster structure found in the masked data in Step 3, denoted by Cg. Both C and Cg are extracted from the same set of records, so we can evaluate their similarity by comparing their record groupings. We present two evaluation methods: F-measure [231] and match point.

# ### 7.2.4.1 F-measure

F-measure [231] is a well-known evaluation method for cluster analysis with known cluster labels. The idea is to treat each cluster in C as the relevant set of records for a query, and treat each cluster in Cg as the result of a query. The clusters in C are called "natural clusters," and those in Cg are called "query clusters."

For a natural cluster Ci in C and a query cluster Kj in Cg, let |Ci| and |Kj| denote the number of records in Ci and Kj respectively, let nij denote the number of records contained in both Ci and Kj, let |T| denote the total number of records in T. The recall, precision, and F-measure for Ci and Kj are calculated as follows:

Recall(Ci, Kj) = nij / |Ci| (7.3)

read as the fraction of relevant records retrieved by the query.

Precision(Ci, Kj) = nij / |Kj| (7.4)

read as the fraction of relevant records among the records retrieved by the query.

F(Ci, Kj) = 2 × Recall(Ci, Kj) × Precision(Ci, Kj) / (Recall(Ci, Kj) + Precision(Ci, Kj)) (7.5)

F(Ci, Kj) measures the quality of query cluster Kj in describing the natural cluster Ci, by the harmonic mean of Recall and Precision.