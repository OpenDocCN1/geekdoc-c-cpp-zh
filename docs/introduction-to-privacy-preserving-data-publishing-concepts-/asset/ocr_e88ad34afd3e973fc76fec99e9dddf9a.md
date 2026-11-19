# 2.4 Probabilistic Model

There is another family of privacy models that does not focus on exactly what records, attribute values, and tables the adversary can link to a target victim, but focuses on how the adversary would change his/her probabilistic belief on the sensitive information of a victim after accessing the published data. In general, this group of privacy models aims at achieving the uninformative principle [160], whose goal is to ensure that the difference between the prior and posterior beliefs is small.

# 2.4.1 (c, t)-Isolation

Chawla et al. [46] suggest that having access to the published anonymous data table should not enhance an adversary’s power of isolating any record owner. Consequently, they proposed a privacy model to prevent (c, t)-isolation in a statistical database. Suppose p is a data point of a target victim v in a data table, and q is the adversary’s inferred data point of v by using the published data and the background information. Let \(\delta_p\) be the distance between p and q. We say that point q (c, t)-isolates point p if \(B(q, c\delta_p)\) contains fewer than t points in the table, where \(B(q, c\delta_p)\) is a ball of radius \(c\delta_p\), centered at point q. Preventing (c, t)-isolation can be viewed as preventing record leakages. Their model considers distances among data records and, therefore, is more suitable for numerical attributes in statistical databases.

# 2.4.2 \(\epsilon\)-Differential Privacy

Dwork [74] proposes an insightful privacy notion: the risk to the record owner’s privacy should not substantially increase as a result of participating in a statistical database. Instead of comparing the prior probability and the posterior probability before and after accessing the published data, Dwork [74] proposes to compare the risk with and without the record owner’s data in the published data. Consequently, the privacy model called \(\epsilon\)-differential privacy ensures that the removal or addition of a single database record does not significantly affect the outcome of any analysis. It follows that no risk is incurred by joining different databases. Based on the same intuition, if a record owner does not provide his/her actual information to the data holder, it will not make much difference in the result of the anonymization algorithm.

The following is a more formal definition of \(\epsilon\)-differential privacy [74]: A randomized function F ensures \(\epsilon\)-differential privacy if for all data sets \(T_1\) and \(T_2\) differing on at most one record,

```
\(|ln \frac{P[F(T_1) = S]}{P[F(T_2) = S]}| \le \epsilon\) (2.2)
```