Table 8.2 Classification statistics extracted from the 6-class confusion matrix. Since the confusion matrix is normalized (all classes equally probable, and each row sums to 1.0), the recall is the same as the accuracy. Precision is the ratio of the on-diagonal element to the sum of the column to which it belongs. The recall of the repellers (66%) is much lower than that of the attractors (83%), while the precision of the repellers (81%) is slightly higher than the precision of the attractors (77%)

| Class | Column Sum | Accuracy | Precision | Recall | Type of Class |
|---|---|---|---|---|---|
| 1 | 0.85 | 0.71 | 0.84 | 0.71 | Repeller |
| 2 | 1.04 | 0.82 | 0.80 | 0.82 | Attractor |
| 3 | 1.09 | 0.75 | 0.69 | 0.75 | Attractor |
| 4 | 1.11 | 0.85 | 0.77 | 0.85 | Attractor |
| 5 | 1.12 | 0.90 | 0.80 | 0.90 | Attractor |
| 6 | 0.79 | 0.61 | 0.77 | 0.61 | Repeller |

class. After combining these two classes, the maximum confusion is for the original classes 2 and 4, and then the original classes 1 and 5.

Each of these seems to be an obvious combination, based on the relative confusion within these aggregates compared to the confusion between classes of different aggregates (see, e.g., the F-score discussion in Section 1.9), and so we redefine the set of six classes to be a set of three aggregate classes as follows:

+   - Aggregate class A = Original class 1 + Original class 5;
+   - Aggregate class B = Original class 2 + Original class 4;
+   - Aggregate class C = Original class 3 + Original class 6.

Table 8.3 Confusion (sum of paired off-diagonal elements {i, j}, with j > i, which is the error of mistaking class i with class j). The maximum confusion is for {i = 1, j = 2}, for which the confusion is 0.35.

| i | j (where j > i) | Confusion = (Cij + Cji) |
|---|---|---|
| 1 | 2 | 0.08 |
| 1 | 3 | 0.08 |
| 1 | 4 | 0.03 |
| 1 | 5 | 0.19 |
| 1 | 6 | 0.05 |
| 2 | 3 | 0.04 |
| 2 | 4 | 0.20 |
| 2 | 5 | 0.02 |
| 2 | 6 | 0.06 |
| 3 | 4 | 0.08 |
| 3 | 5 | 0.04 |
| 3 | 6 | 0.35 |
| 4 | 5 | 0.03 |
| 4 | 6 | 0.07 |
| 5 | 6 | 0.04 |