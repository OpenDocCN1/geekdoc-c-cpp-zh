Table 6.7: Final masked table by Score

| Education | Sex | Work-Hrs | Class | # of Recs. |
|---|---|---|---|---|
| ANY.Edu | M | 40-99 | 20Y0N | 20 |
| ANY.Edu | M | [1-40) | 0Y6N | 6 |
| ANY.Edu | F | [40-99) | 0Y8N | 8 |
| ANY.Edu | F | [1-40) | 0Y6N | 6 |

$A(QID) = 6 \ge k$. The final masked table is shown in Table 6.7 where the information for separating the two classes is preserved. Thus by considering the information/anonymity trade-off, the $Score$ criterion produces a more desirable sequence of refinements for classification.

An alternative information metric is to heuristically maximize the information gain, denoted by $InfoGain(v)$, for the classification goal and minimize the anonymity loss, denoted by $AnonymLoss(v)$, for the privacy goal. $v$ is a good candidate for specialization if $InfoGain(v)$ is large and $AnonymLoss(v)$ is small. This alternative information metric, $Score(v)$ is choosing the candidate $v$, for the next specialization, that has the maximum information-gain/anonymity-loss trade-off, defined as

$Score(v) = IGPL(v)$, (6.2)

where $IGPL(v)$ is defined in Equation 4.7 in Chapter 4.3. Each choice of $InfoGain(v)$ and $AnonymLoss(v)$ gives a trade-off between classification and anonymity.

**AnonymLoss(v):** This is the average loss of anonymity by specializing $v$ over all $QID_j$ that contain the attribute of $v$:

$AnonymLoss(v) = avg\{A(QID_j) - A_c(QID_j)\}$, (6.3)

where $(QID_j)$ and $A_c(QID_j)$ represent the anonymity before and after specializing $v$. Note that $AnonymLoss(v)$ does not just depend on the attribute of $v$: it depends on all $QID_j$ that contain the attribute of $v$. Hence, $avg\{A(QID_j) - A_c(QID_j)\}$ is the average loss of all $QID_j$ that contain the attribute of $v$.

For a numerical attribute, no prior taxonomy tree is given and the taxonomy tree has to be grown dynamically in the process of specialization. The specialization of an interval refers to the optimal binary split that maximizes the information gain on the $Class$ attribute. Initially, the interval that covers the full range of the attribute forms the root. The specialization on an interval $v$, written $v \rightarrow child(v)$, refers to the optimal split of $v$ into two child intervals $child(v)$ that maximizes the information gain. The anonymity is not used for finding a split good for classification. This is similar to defining a taxonomy tree where the main consideration is how the taxonomy best describes the application. Due to this extra step of identifying the optimal split of the parent