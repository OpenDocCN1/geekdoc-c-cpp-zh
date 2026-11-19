
## Example 7.3

Consider the labelled table in Table 7.1, where Education and Gender have pre-specified taxonomy trees and the anonymity requirement:

- {$(QID_1 = \{Education, Gender\}, 4), (QID_2 = \{Gender, Age\}, 11)$}.

Initially, all data records are masked to

- \(\langle ANY\_Edu, ANY\_Gender, [1-99)\rangle\),

and

- \(\cup Cut_t = \{ANY\_Edu, ANY\_Gender, [1-99)\}\).

To find the next refinement, we compute the Score for each of ANY\_Edu, ANY\_Gender, and [1-99). Table 7.2 shows the masked data after performing the following refinements in order:

- [1-99) \(\rightarrow\) {[1-37), [37-99)}
- ANY\_Edu \(\rightarrow\) {Secondary, University}
- Secondary \(\rightarrow\) {Junior Sec., Senior Sec.}
- Senior Sec. \(\rightarrow\) {11th, 12th}
- University \(\rightarrow\) {Bachelors, Grad School}.

After performing the refinements, the \(a(gid)\) counts in the masked table are:

- \(a(\langle Junior Sec., ANY\_Gender\rangle) = 7\)
- \(a(\langle 11th, ANY\_Gender\rangle) = 5\)
- \(a(\langle 12th, ANY\_Gender\rangle) = 4\)
- \(a(\langle Bachelors, ANY\_Gender\rangle) = 10\)
- \(a(\langle Grad School, ANY\_Gender\rangle) = 8\)
- \(a(\langle ANY\_Edu, [1-37)\rangle) = 7 + 5 = 12\)
- \(a(\langle ANY\_Gender, [37-99)\rangle) = 4 + 10 + 8 = 22\).

The solution set \(\cup Cut_t\) is:

- {Junior Sec., 11th, 12th, Bachelors, Grad School, ANY\_Gender, [1-37), [37-99)}.

## Table 7.2: The masked table, satisfying {(QID1, 4), (QID2, 11)}

| Rec ID | Education | Gender | Age | ... | Count |
|---|---|---|---|---|---|
| 1-7 | Junior Sec. | ANY | [1-37) | ... | 7 |
| 8-12 | 11th | ANY | [1-37) | ... | 5 |
| 13-16 | 12th | ANY | [37-99) | ... | 4 |
| 17-26 | Bachelors | ANY | [37-99) | ... | 10 |
| 27-34 | Grad School | ANY | [37-99) | ... | 8 |
| | | | Total: | ... | 34 |

## 7.2.4 Evaluation

This step compares the raw cluster structure found in Step 1 in Chapter 7.2.2, denoted by C, with the cluster structure found in the masked data in Step 3, denoted by Cg. Both C and Cg are extracted from the same set of records, so we can evaluate their similarity by comparing their record groupings. We present two evaluation methods: F-measure [231] and match point.

### 7.2.4.1 F-measure

F-measure [231] is a well-known evaluation method for cluster analysis with known cluster labels. The idea is to treat each cluster in C as the relevant set of records for a query, and treat each cluster in Cg as the result of a query. The clusters in C are called "natural clusters," and those in Cg are called "query clusters."

For a natural cluster Ci in C and a query cluster Kj in Cg, let |Ci| and |Kj| denote the number of records in Ci and Kj respectively, let nij denote the number of records contained in both Ci and Kj, let |T| denote the total number of records in T. The recall, precision, and F-measure for Ci and Kj are calculated as follows:

Recall(Ci, Kj) = nij / |Ci| (7.3)

read as the fraction of relevant records retrieved by the query.

Precision(Ci, Kj) = nij / |Kj| (7.4)

read as the fraction of relevant records among the records retrieved by the query.

F(Ci, Kj) = 2 × Recall(Ci, Kj) × Precision(Ci, Kj) / (Recall(Ci, Kj) + Precision(Ci, Kj)) (7.5)

F(Ci, Kj) measures the quality of query cluster Kj in describing the natural cluster Ci, by the harmonic mean of Recall and Precision.

## Table 7.3: The masked labelled table for evaluation

| Rec ID | Education | Gender | Age | ... | Class | Count |
|---|---|---|---|---|---|---|
| 1-7 | Junior Sec. | ANY | [1-37) | ... | $K_1$ | 7 |
| 8-12 | 11th | ANY | [1-37) | ... | $K_1$ | 5 |
| 13-16 | 12th | ANY | [37-99) | ... | $K_2$ | 4 |
| 17-26 | Bachelors | ANY | [37-99) | ... | $K_2$ | 10 |
| 27-34 | Grad School | ANY | [37-99) | ... | $K_2$ | 8 |
| | | | | | Total: | 34 |

## Table 7.4: The similarity of two cluster structures

| Clusters in Table 7.1 | Clusters in Table 7.3 |
|---|---|
| | $K_1$ | $K_2$ |
| $C_1$ | 2 | 19 |
| $C_2$ | 10 | 3 |

The success of preserving a natural cluster $C_i$ is measured by the “best” query cluster $K_j$ for $C_i$, i.e., $K_j$ maximizes $F(C_i, K_j)$. We measure the quality of $C_g$ using the weighted sum of such maximum F-measures for all natural clusters. This measure is called the *overall F-measure* of $C_g$, denoted by $F(C_g)\):

\( F(C_g) = \sum_{C_i \in C} \frac{|C_i|}{|T|} max_{K_j \in C_g} \{F(C_i, K_j)\}.\) (7.6)

Note that $F(C_g)$ is in the range [0,1]. A larger value indicates a higher similarity between the two cluster structures generated from the raw data and the masked data, i.e., better preserved cluster quality.

## Example 7.4

Table 7.3 shows a cluster structure with $k=2$ produced from the masked Table 7.2. The first 12 records are grouped into $K_1$, and the rest are grouped into $K_2$. By comparing with the raw cluster structure in Table 7.1, we can see that, among the 21 records in $C_1$, 19 remain in the same cluster $K_2$ and only 2 are sent to a different cluster. $C_2$ has a similar pattern. Table 7.4 shows the comparison between the clusters of the two structures. The calculations of $Recall(C_i, K_j)$, $Precision(C_i, K_j)$, and $F(C_i, K_j)$ are illustrated below.

\( Recall(C_1, K_1) = 2/11 = 0.10 \)
\( Precision(C_1, K_1) = 2/21 = 0.17 \)
\( F(C_1, K_1) = \frac{2 \times Recall(C_1, K_1) \times Precision(C_1, K_1)}{Recall(C_1, K_1) + Precision(C_1, K_1)} = \frac{2 \times 0.10 \times 0.17}{0.10 + 0.17} = 0.12 \)
\( Recall(C_1, K_2) = 19/21 = 0.90 \)

## Table 7.5: The F-measure computed from Table 7.4

| \(F(C_i, K_j)\) | \(K_1\) | \(K_2\) |
|---|---|---|
| \(C_1\) | 0.12 | 0.88 |
| \(C_2\) | 0.8 | 0.17 |

\(Precision(C_1, K_2) = 19/22 = 0.86\)
\(F(C_1, K_2) = \frac{2 \times Recall(C_1, K_2) \times Precision(C_1, K_2)}{Recall(C_1, K_2) + Precision(C_1, K_2)} = \frac{2 \times 0.90 \times 0.86}{0.90 + 0.86} = 0.88\)

\(Recall(C_2, K_1) = 10/13 = 0.77\)
\(Precision(C_2, K_1) = 10/12 = 0.83\)
\(F(C_2, K_1) = \frac{2 \times Recall(C_2, K_1) \times Precision(C_2, K_1)}{Recall(C_2, K_1) + Precision(C_2, K_1)} = \frac{2 \times 0.77 \times 0.83}{0.77 + 0.83} = 0.8\)

\(Recall(C_2, K_2) = 3/13 = 0.23\)
\(Precision(C_2, K_2) = 3/22 = 0.14\)
\(F(C_2, K_2) = \frac{2 \times Recall(C_2, K_2) \times Precision(C_2, K_2)}{Recall(C_2, K_2) + Precision(C_2, K_2)} = \frac{2 \times 0.23 \times 0.14}{0.23 + 0.14} = 0.17\)

Table 7.5 shows the F-measure. The overall F-measure is:

\(F(C_g) = \frac{21}{34} \times 0.88 + \frac{13}{34} \times 0.8 = 0.85.\)

F-measure is an efficient evaluation method, but it considers *only* the best query cluster \(K_j\) for each natural cluster \(C_i\); therefore, it does not capture the quality of other query clusters and may not provide a full picture of the similarity between two cluster structures. An alternative evaluation method, called *match point*, can directly measure the preserved cluster structure.

### 7.2.4.2 Match Point

Intuitively, two cluster structures \(C\) and \(C_g\) are similar if two objects that belong to the same cluster in \(C\) remain in the same cluster in \(C_g\), and if two objects that belong to different clusters in \(C\) remain in different clusters in \(C_g\). To reflect the intuition, the method builds two square matrices \(Matrix(C)\) and \(Matrix(C_g)\) to represent the grouping of records in cluster structures \(C\) and \(C_g\), respectively. The square matrices are \([T]\)-by-\([T]\), where \([T]\) is the total number of records in table \(T\). The \((i, j)^{th}\) element in \(Matrix(C)\) (or \(Matrix(C_g)\)) has value 1 if the \(i^{th}\) record and the \(j^{th}\) record in the raw table \(T\) (or the masked table \(T'\)) are in the same cluster; 0 otherwise. Then, *match point* is the percentage of matched values between \(Matrix(C)\) and \(Matrix(C_g)\):

\(Match Point(Matrix(C), Matrix(C_g)) = \frac{\sum_{1 \le i,j \le |T|} M_{ij}}{|T|^2}, \quad (7.7)\)
