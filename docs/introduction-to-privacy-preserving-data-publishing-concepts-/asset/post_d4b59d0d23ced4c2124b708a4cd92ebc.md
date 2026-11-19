
Times, Oct. 2, 2006) discussed in Chapter 1. Netflix wanted to provide the participants the greatest flexibility to perform their desired analysis, instead of limiting them to a specific type of analysis.

For concreteness, let us consider the classification problem where the goal is to classify *future cases* into some pre-determined classes, drawn from the same underlying population as the training cases in the published data. The training cases contain both the useful *classification information* that can improve the classification model, and the useless *noise* that can degrade the classification model. Specifically, the useful classification information is the information that can differentiate the target classes, and holds not only on training cases, but also on future cases. In contrast, the useless noise holds only on training cases. Clearly, only the useful classification information that holds on training cases should be retained. For example, a patient's birth year is likely to be part of the information for classifying Lung Cancer if the disease occurs more frequently among elderly people, but the exact birth date is likely to be noise. In this case, generalizing birth date to birth year in fact helps classification because it eliminates the noise. This example shows that simply minimizing the distortion to the data, as adopted by all general purpose metrics and optimal k-anonymization, is not addressing the right problem.

To address the classification goal, the distortion should be measured by the classification error on future cases. Since future data is not available in most scenarios, most developed methods [95, 96, 123] measure the accuracy on the training data. Research results in [95, 96] suggest that the useful classification knowledge is captured by different combinations of attributes. Generalization and suppression may destroy some of these useful “classification structures,” but other useful structures may emerge to help. In some cases, generalization and suppression may even improve the classification accuracy because some noise has been removed.

Iyengar [123] presents the first work on PPDP for classification. He proposed the *classification metric* or *CM* to measure the classification error on the training data. The idea is to charge a penalty for each record suppressed or generalized to a group in which the record's class is not the majority class. The intuition is that a record having a non-majority class in a group will be classified as the majority class, which is an error because it disagrees with the record's original class. The classification metric *CM* is defined as follows:

\( CM = \frac{\sum_{r \in T} penalty(r)}{|T|}, \quad (4.5) \)

where \( r \) is a record in data table \( T \), and

\( penalty(r) = \left\{ \begin{array}{ll} 1 & \text{if } r \text{ is suppressed} \\ 1 & \text{if } class(r) \neq majority(G(r)) \\ 0 & \text{otherwise} \end{array} \right. \quad (4.6) \)

where class(r) is the class value of record r, G(r) is the qid group containing r, and majority(G(r)) is the majority class in G(r). CM is a data metric and, thus, penalizes modification to the training data.

This does not quite address the classification goal, which is actually better off generalizing useless noise into useful classification information. For classification, a more relevant approach is searching for a “good” anonymization according to some heuristics. In other words, instead of optimizing a data metric, this approach employs a search metric to rank anonymization operations at each step in the search. An anonymization operation is ranked high if it retains useful classification information. The search metric could be adopted by different anonymization algorithms. For example, a greedy algorithm or a hill climbing optimization algorithm can be used to identify a minimal sequence of anonymization operations for a given search metric. We will discuss anonymization algorithms in Chapter 5.

Neither a data metric nor a search metric guarantees a good classification on future cases. It is essential to experimentally evaluate the impact of anonymization by building a classifier from the anonymous data and seeing how it performs on testing cases. Few works [95, 96, 123, 150, 239] have actually conducted such experiments, although many such as [29] adopt CM in an attempt to address the classification problem.

### 4.3 Trade-Off Metrics

The special purpose information metrics aim at preserving data usefulness for a given data mining task. The catch is that the anonymization operation that gains maximum information may also lose so much privacy that no other anonymization operation can be performed. The idea of trade-off metrics is to consider both the privacy and information requirements at every anonymization operation and to determine an optimal trade-off between the two requirements.

Fung et al. [95, 96] propose a search metric based on the principle of information/privacy trade-off. Suppose that the anonymous table is searched by iteratively specializing a general value into child values. Each specialization operation splits each group containing the general value into a number of groups, one for each child value. Each specialization operation s gains some information, denoted by IG(s), and loses some privacy, denoted by PL(s). This search metric prefers the specialization s that maximizes the information gained per each loss of privacy:

IGPL(s) = \frac{IG(s)}{PL(s) + 1}. (4.7)

The choice of IG(s) and PL(s) depends on the information metric and privacy model. For example in classification analysis, $IG(s)$ could be the information gain $InfoGain(v)$ [191] defined as the decrease of the class entropy [210] after specializing a general group into several specialized groups. $InfoGain(v)$ measures the *goodness* of a specialization on $v$.

**InfoGain(v):** Let $T[x]$ denote the set of records in $T$ generalized to the value $x$. Let $freq(T[x], cls)$ denote the number of records in $T[x]$ having the class $cls$. Note that $|T[v]| = \sum_c |T[c]|$, where $c \in child(v)$.

```
InfoGain(v) = E[T[x]] - \sum_c \frac{|T[c]|}{|T[v]|} E[T[c]], (4.8)
```

where $E[T[x]]$ is the entropy of $T[x]$ [191, 210]:

```
E[T[x]] = - \sum_{cls} \frac{freq(T[x], cls)}{|T[x]|} \times log_2 \frac{freq(T[x], cls)}{|T[x]|}, (4.9)
```

Intuitively, $E[T[x]]$ measures the entropy, or the impurity, of classes for the records in $T[x]$ by estimating the average minimum number of bits required to encode a string of symbols. The more dominating the majority class in $T[x]$ is, the smaller $E[T[x]]$ is, due to less entropy in $E[T[x]]$. $InfoGain(v)$ is the reduction of the impurity by specializing $v$ into $c \in child(v)$. $InfoGain(v)$ is non-negative.

Alternatively, $IG(s)$ could be the decrease of distortion measured by $MD$, described in Chapter 4.1, after performing $s$. For $k$-anonymity, Fung et al. [95, 96] measure the privacy loss $PL(s)$ by the average decrease of anonymity over all $QID_j$ that contain the attribute of $s$, that is,

```
PL(s) = avg\{A(QID_j) - A_s(QID_j)\}, (4.10)
```

where $A(QID_j)$ and $A_s(QID_j)$ denote the anonymity of $QID_j$ before and after the specialization. One variant is to maximize the gain of information by setting $PL(s)$ to zero. The catch is that the specialization that gains maximum information may also lose so much privacy that no other specializations can be performed. Note that the principle of information/privacy trade-off can also be used to select a generalization $g$, in which case it will minimize

```
ILPG(g) = \frac{IL(g)}{PG(g)} (4.11)
```

where $IL(g)$ denotes the information loss and $PG(g)$ denotes the privacy gain by performing $g$.

## Chapter 5

## Anonymization Algorithms

In this chapter, we examine some representative anonymization algorithms. Refer to Tables 5.1, 5.2, 5.3, and 5.4 for a characterization based on privacy model (Chapter 2), anonymization operation (Chapter 3), and information metric (Chapter 4). Our presentation of algorithms is organized according to linkage models. Finally, we discuss the potential privacy threats even though a data table has been anonymized.

### 5.1 Algorithms for the Record Linkage Model

We broadly classify record linkage anonymization algorithms into three families: the first two, optimal anonymization and minimal anonymization, use generalization methods; the third family uses perturbation methods.

### 5.1.1 Optimal Anonymization

The first family finds an optimal k-anonymization, for a given data metric, by limiting to full-domain generalization and record suppression. Since the search space for the full-domain generalization scheme is much smaller than other schemes, finding an optimal solution is feasible for small data sets. This type of exhaustive search, however, is not scalable to large data sets, especially if a more flexible anonymization scheme is employed.

### 5.1.1.1 MinGen

Sweeney [217]'s MinGen algorithm exhaustively examines all potential full-domain generalizations to identify the optimal generalization, measured in MD. Sweeney acknowledged that this exhaustive search is impractical even for the modest sized data sets, motivating the second family of k-anonymization algorithms to be discussed later. Samarati [201] proposes a binary search algorithm that first identifies all minimal generalizations, and then finds the optimal generalization measured in MD. Enumerating all minimal general-
