# Algorithm 1 Find the implicit tags for bug reports

```
Input:
BR_new: Incoming bug report;
BR_pool: The pool of all historical bug reports;
BR_i: The i-th bug report in BR_pool;
Output: Tags for BR_new;
1: Check whether BR_new has tags;
2: if BR_new has tags then
3: Find the most similar BR_i having the same tags;
4: Assign the severity attribute of the tags of BR_i to BR_new;
5: else
6: Find the most similar BR_i from all BRs in BR_pool;
7: Assign the tags of BR_i to BR_new;
8: end if
```

Two control parameter $w_1$ and $w_2$ are respectively used to adjust the feature weights in $REP$. The parameter $w_1$ is for unigram-based $BM25F_{ext}$ scores, and $w_2$ is for bigram-based $BM25F_{ext}$ scores.

Algorithm 1 shows the tagging mechanism. For testing bug reports, if the incoming bug report already has tags, $REP$ is used to decide the severity attribute of these tags. If the bug report does not have any tag, $REP$ is calculated to add the tags of the most similar bug report. For training bug reports, if the reports already have tags, the severity attributes of these tags are decided as the report severity. For each bug report that does not have any tag, a pseudo tag will be attached with report severity.

# 3.4 Classifier Training

In this study, we use the Multinomial Naive Bayes (MNB) classifier to predict the severity of bug reports, because MNB has the best performance among NB, 1-Nearest Neighbor, and Support Vector Machines in predicting severity of bug reports [4]. In the following, we introduce the operations of MNB.

With the MNB classifier for an incoming bug report $r_x$ to be predicted into severity class $s_i$, its probability is $P(s_i|r_x)$, which is calculated as follows:

```
\( P(s_i|r_x) = \frac{P(s_i)P(r_x|s_i)}{P(r_x)}. \tag{7} \)
```

Since $P(r_x)$ is the same for all $s_i$, it can be ignored. Based on the Naive Bayes assumption that each word $t_i$ is independent in $r_x$, the probability $P(s_i|r_x)$ can be derived as follows:

```
\(\begin{aligned} P(s_i|r_x) \propto P(s_i)P(r_x|s_i) \\ = P(s_i)P(t_1, t_2, \dots, t_n|s_i) \\ = P(s_i)P(t_1|s_i)P(t_2|s_i) \times \dots \times P(t_n|s_i) \\ = P(s_i) \prod_{1 \le j \le n} P(t_j|s_i). \end{aligned} \tag{8}\)
```