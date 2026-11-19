
![](img/d26b616af703f079de5d6ddf63d95c83_99_0.png)

specializes the domain value d. A specialization is valid if the specialization results in a table satisfying the LKC-privacy requirement after the specialization. A specialization is performed only if it is valid. The specialization process can be viewed as pushing the "cut" of each taxonomy tree downwards. A cut of the taxonomy tree for an attribute \(D_i\), denoted by \(Cut_i\), contains exactly one value on each root-to-leaf path. Figure 6.3 shows a solution cut indicated by the dashed curve representing the anonymous Table 6.2. The specialization starts from the topmost cut and pushes down the cut iteratively by specializing a start value in the current cut until violating the LKC-privacy requirement. In other words, the specialization process pushes the cut downwards until no valid specialization is possible. Each specialization tends to increase data utility and decrease privacy because records are more distinguishable by specific values. Two information metrics are defined depending on the information requirement to evaluate the "goodness" of a specialization.

## Case 1: Score for Classification Analysis

For the requirement of classification analysis, information gain, denoted by \(InfoGain(v)\), can be used to measure the \(goodness\) of a specialization on \(v\). One possible information metric, \(Score(v)\) is to favor the specialization \(v \rightarrow child(v)\) that has the maximum \(InfoGain(v)\) [210]:

```
Score(v) = InfoGain(v) = E[T[v]] - \sum_c \frac{|T[c]|}{|T[v]|} E[T[c]], (6.1)
```

where \(E(T[x]\) is the entropy of \(T[x]\). Refer to Equation 4.8 in Chapter 4.3 for more details on \(InfoGain(v)\).

Equation 6.1 uses \(InfoGain\) alone, that is, maximizing the information gain produced by a specialization without considering the loss of anonymity. This \(Score\) function may pick a candidate that has a large reduction in anonymity, which may lead to quick violation of the anonymity requirement, thereby prohibiting refining the data to a lower granularity. A better information metric is to maximize the information gain per unit of anonymity loss. The next example compares the two \(Score\) functions and illustrates using \(InfoGain\) alone may lead to quick violation.

| Education | Sex | Work.Hrs | Class | # of Recs. |
|---|---|---|---|---|
| 10th | M | 40 | 20Y0N | 20 |
| 10th | M | 30 | 0Y4N | 4 |
| 9th | M | 30 | 0Y2N | 2 |
| 9th | F | 30 | 0Y4N | 4 |
| 9th | F | 40 | 0Y6N | 6 |
| 8th | F | 30 | 0Y2N | 2 |
| 8th | F | 40 | 0Y2N | 2 |
| | | Total: | 20Y20N | 40 |

| Candidate | InfoGain | AnonyLoss | Score |
|---|---|---|---|
| ANY_Edu | 0.6100 | 40 - 4 = 36 | 0.6100/(36+1) = 0.0165 |
| ANY_Sex | 0.4934 | 40 - 14 = 26 | 0.4934/(26+1) = 0.0183 |
| [1-99) | 0.3958 | 40 - 12 = 28 | 0.3958/(28+1) = 0.0136 |

## Example 6.3

Consider Table 6.3, the taxonomy trees in Figure 6.4, the 4-anonymity requirement with QID = {Education, Sex, Work.Hrs}, the most masked table containing one row (ANY_Edu, ANY_Sex, [1-99)) with the class frequency 20Y20N, and three candidate specialization:

- ANY_Edu -> {8th, 9th, 10th},
- ANY_Sex -> {M, F}, and
- [1-99) -> {[1-40), [40-99)}.

The class frequency is:

- Education: 0Y4N (8th), 0Y12N (9th), 20Y4N (10th)
- Sex: 20Y6N (M), 0Y14N (F)
- Work.Hrs: 0Y12N ([1-40)), 20Y8N ([40-99))

Table 6.4 shows the calculated InfoGain, AnonyLoss, and Score of the three candidate refinements. The following shows the calculations of InfoGain(ANY_Edu), InfoGain(ANY_Sex), and InfoGain([1-99)):

```
E(T[ANY_Edu]) = -20/40 x log2 20/40 - 20/40 x log2 20/40 = 1
E(T[8th]) = -0 x log2 0 - 4 x log2 4/4 = 0
E(T[9th]) = -4/6 x log2 4/6 - 2/6 x log2 2/6 = 0
E(T[10th]) = -20/24 x log2 20/24 - 4/24 x log2 4/24 = 0.6500
InfoGain(ANY_Edu) = E(T) - (4/40 x E(T[8th]) + 6/40 x E(T[9th]) + 24/40 x E(T[10th])) = 0.6100
E(T[ANY_Sex]) = -20/40 x log2 20/40 - 20/40 x log2 20/40 = 1
E(T[M]) = -20/26 x log2 20/26 - 6/26 x log2 6/26 = 0.7793
```

| Education | Sex | Work.Hrs | Class | # of Recs. |
|---|---|---|---|---|
| 10th | ANY_Sex | [1-99) | 20Y4N | 24 |
| 9th | ANY_Sex | [1-99) | 0Y12N | 12 |
| 8th | ANY_Sex | [1-99) | 0Y4N | 4 |

| Education | Sex | Work.Hrs | Class | # of Recs. |
|---|---|---|---|---|
| ANY_Edu | M | [1-99) | 20Y6N | 26 |
| ANY_Edu | F | [1-99) | 0Y14N | 14 |

\( E(T[F]) = -\frac{6}{10} \times log_2 \frac{6}{10} - \frac{14}{14} \times log_2 \frac{14}{14} = 0 \)
InfoGain(ANY_Sex) = \( E(T[ANY\_Sex]) - (\frac{26}{40} \times E(T[M]) + \frac{14}{40} \times E(T[F])) \)
\( = 0.4934 \)

\( E(T[[1-99]]) = -\frac{20}{40} \times log_2 \frac{20}{40} - \frac{20}{40} \times log_2 \frac{20}{40} = 1 \)
\( E(T[[1-40]]) = -\frac{10}{12} \times log_2 \frac{10}{12} - \frac{12}{12} \times log_2 \frac{12}{12} = 0 \)
\( E(T[[40-99]]) = -\frac{10}{28} \times log_2 \frac{10}{28} - \frac{18}{28} \times log_2 \frac{18}{28} = 0.8631 \)
InfoGain([1-99]) = \( E(T[[1-99]]) - (\frac{12}{40} \times E(T[[1-40]]) + \frac{28}{40} \times E(T[[40-99]])) \)
\( = 0.3958 \)

According to the InfoGain criterion, ANY_Edu will be first specialized because it has the highest InfoGain. The result is shown in Table 6.5 with A(QID) = 4. After that, there is no further valid specialization because specializing either ANY_Sex or [1-99) will result in a violation of 4-anonymity. Note that the first 24 records in the table fail to separate the 4N from the other 20Y.

In contrast, according to the Score criterion, ANY_Sex will be first refined. Below, we show the calculation of AnonyLoss of the three candidate refinements:

- AnonyLoss(ANY_Edu) = A(QID) - A_ANY_Edu(QID)
  = a((ANY_Edu, ANY_Sex, [1-99)) - a((8th, ANY_Sex, [1-99))
  = 40 - 4 = 36, and

- AnonyLoss(ANY_Sex) = A(QID) - A_ANY_Sex(QID)
  = a((ANY_Edu, ANY_Sex, [1-99)) - a((ANY_Edu, F, [1-99))
  = 40 - 14 = 26, and

- AnonyLoss([1-99]) = A(QID) - A_[1-99](QID)
  = a((ANY_Edu, ANY_Sex, [1-99)) - a((ANY_Edu, ANY_Sex, [1-40))
  = 40 - 12 = 28.

Table 6.4 shows the calculation of Score using InfoGain and AnonyLoss. The result is shown in Table 6.6, and A(QID) = 14. Subsequently, further refinement on ANY_Edu is invalid because it will result in a((9th, M, [1-99)) = 2 < k, but the refinement on [1-99) is valid because it will result in

### Table 6.7: Final masked table by Score

| Education | Sex | Work.Hrs | Class | # of Recs. |
|---|---|---|---|---|
| ANY_Edu | M | 40-99 | 20Y0N | 20 |
| ANY_Edu | M | [1-40) | 0Y6N | 6 |
| ANY_Edu | F | [40-99) | 0Y8N | 8 |
| ANY_Edu | F | [1-40) | 0Y6N | 6 |

$A(QID) = 6 \ge k$. The final masked table is shown in Table 6.7 where the information for separating the two classes is preserved. Thus by considering the information/anonymity trade-off, the $Score$ criterion produces a more desirable sequence of refinements for classification.

An alternative information metric is to heuristically maximize the information gain, denoted by $InfoGain(v)$, for the classification goal and minimize the anonymity loss, denoted by $AnonymLoss(v)$, for the privacy goal. $v$ is a good candidate for specialization if $InfoGain(v)$ is large and $AnonymLoss(v)$ is small. This alternative information metric, $Score(v)$ is choosing the candidate $v$, for the next specialization, that has the maximum information-gain/anonymity-loss trade-off, defined as

$Score(v) = IGPL(v)$, (6.2)

where $IGPL(v)$ is defined in Equation 4.7 in Chapter 4.3. Each choice of $InfoGain(v)$ and $AnonymLoss(v)$ gives a trade-off between classification and anonymity.

### AnonymLoss(v)

This is the average loss of anonymity by specializing $v$ over all $QID_j$ that contain the attribute of $v$:

$AnonymLoss(v) = avg\{A(QID_j) - A_c(QID_j)\}$, (6.3)

where $(QID_j)$ and $A_c(QID_j)$ represent the anonymity before and after specializing $v$. Note that $AnonymLoss(v)$ does not just depend on the attribute of $v$: it depends on all $QID_j$ that contain the attribute of $v$. Hence, $avg\{A(QID_j) - A_c(QID_j)\}$ is the average loss of all $QID_j$ that contain the attribute of $v$.

For a numerical attribute, no prior taxonomy tree is given and the taxonomy tree has to be grown dynamically in the process of specialization. The specialization of an interval refers to the optimal binary split that maximizes the information gain on the $Class$ attribute. Initially, the interval that covers the full range of the attribute forms the root. The specialization on an interval $v$, written $v \rightarrow child(v)$, refers to the optimal split of $v$ into two child intervals $child(v)$ that maximizes the information gain. The anonymity is not used for finding a split good for classification. This is similar to defining a taxonomy tree where the main consideration is how the taxonomy best describes the application. Due to this extra step of identifying the optimal split of the parent
