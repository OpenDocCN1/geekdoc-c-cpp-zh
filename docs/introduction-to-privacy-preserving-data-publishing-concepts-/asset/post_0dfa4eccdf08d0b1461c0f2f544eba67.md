
must have their buddies in $R_1$ (therefore, timestamp $t_1$). The next theorem follows from this observation.

## THEOREM 10.4

Suppose that a target $P$ has timestamp $t_2$ and matches $qid_2$ in $R_2$. Let $g_2$ in $qid_2$. (1) If $|G_2| < |g_2|$, $g_2$ has crack size 0 with respect to $P$. (2) If $|G_2| \ge |g_2|$, $g_2$ has crack size $c$, where $c = max(0, |G_1| - (|G_2| - |g_2|))$. (3) $B(qid_2) = \sum c$, where $\sum$ is over $g_2$ in $qid_2$ and $g_2$ has the crack size $c$ determined in (1) and (2).

## Example 10.10

Continue with Example 10.7. Alice has [UK, Lawyer] and timestamp $t_2$. $qid_2 = $ [UK, Professional] has $g_2$ for Flu and $g'_2$ for HIV:

```
g_2 = {b_1, b_2, b_3}
G_1 = {a_1, a_2, a_3}
G_2 = {b_1, b_2, b_3, b_7, b_8}
|G_1| - (|G_2| - |g_2|) = 3 - (5 - 3) = 1
```

```
g'_2 = {b_9, b_{10}}
G_1 = {a_4, a_5}
G_2 = {b_1, b_5, b_6, b_9, b_{10}}
|G_1| - (|G_2| - |g'_2|) = 2 - (5 - 2) = -1
```

Thus $g_2$ has crack size 1 and $g'_2$ has crack size 0.

## 10.2.4.4 Equivalence of F-attack and C-attack

F-attack and C-attack are motivated under different scenarios and have a different characterization of crack size. Despite such differences, we show that these attacks are not independent of each other at all; in fact, $FA = CA$. Refer to [93] for a formal proof.

## 10.2.5 Anonymization Algorithm for Correspondence Attacks

An algorithm called $BCF$-anonymizer for anonymizing $R_2$ to satisfy all of $FA \ge k, CA \ge k, BA \ge k$ can be found in [93]. BCF-anonymizer iteratively specializes $R_2$ starting from the most generalized state of $R_2$. In the most generalized state, all values for each attribute $A_i \in QID$ are generalized to the top most value in the taxonomy. Each specialization, for some attribute in $QID$, replaces a parent value with an appropriate child value in every record containing the parent value. The top-down specialization approach relies on the anti-monotonicity property of BCF-anonymity: $FA, CA,$ and $BA$ are non-increasing in this specialization process. Therefore, all further specializations can be pruned once any of the above requirements are violated.

```
Algorithm 10.2.6 BCF-Anonymizer
Input: R1, R2 = T1 U T2, k, a taxonomy for each Aj in QID.
Output: a BCF-anonymized R2.
1: generalize every value for Aj in QID in R2 to ANY;
2: let candidate list = UCut2j, containing all ANY;
3: sort candidate list by Score in descending order;
4: while the candidate list is not empty do
5:   if the first candidate w in candidate list is valid then
6:     specify w into w1, ..., wn in R2;
7:     compute Score for all wi;
8:     remove w from UCut2j and the candidate list;
9:     add w1, ..., wn to UCut2j and the candidate list;
10:    sort the candidate list by Score in descending order;
11:  else
12:    remove w from the candidate list;
13:  end if
14: end while
15: output R2 and UCut2j;
```

## THEOREM 10.5

Each of FA, CA and BA is non-increasing with respect to a specialization on R2.

According to Theorem 10.5, if the most generalized R2 does not satisfy FA >= k, CA >= k, and BA >= k, no generalized R2 does. Therefore, we can first check if the most generalized R2 satisfies this requirement before searching for a less generalized R2 satisfying the requirement.

## COROLLARY 10.1

For a given requirement on BCF-anonymity, there exists a generalized R2 that satisfies the requirement if and only if the most generalized R2 does. ■

Below, we study the general idea of an efficient algorithm for producing a locally maximal specialized R2.

Finding an optimal BCF-anonymized R2 is NP-hard. BCF-anonymizer, summarized in Algorithm 10.2.6, aims at producing a maximally specialized (suboptimal) BCF-anonymized R2 which any further specialization leads to a violation. It starts with the most generalized R2. At any time, R2 contains the generalized records of T1 U T2 and Cut2j gives the generalization cut for $A_j \in QID$. Each equivalence class $qid_2$ in $R_2$ is associated with a set of groups $g_2$ with stored $|g_2|$. Each group $g_2$ is associated with the set of raw records in $T_1 \cup T_2$ generalized to the group. $R_1$ is represented similarly with $|qid_1|$ and $|g_1|$ stored, except that no raw record is kept for $g_1$. $Cut_1$ contains the generalization cut $A_j \in QID$ in $R_1$. $Cut_1$ never changes once created.

Initially, $UCut_2$, and the candidate list contain the most general value $ANY_j$ for every $A_j \in QID$ (Lines 1-3). In each iteration, BCF-anonymizer examines the first valid candidate specialization ranked by a criterion $Score$. If the candidate $w$ is $valid$, that is, not violating the BCF-anonymity after its specialization, we specialize $w$ on $R_2$ (Lines 6-10); otherwise, we remove $w$ from the candidate list (Line 12). This iteration is repeated until there is no more candidate. From Theorem 10.5, the returned $R_2$ is maximal (sub-optimal). Similar to the top-down specialization approaches studied in previous chapters, $Score$ ranks the candidates by their “information worth.” We employ the discernibility cost $DM$ (Chapter 4.1) which charges a penalty to each record for being indistinguishable from other records.

In general, Lines 5-7 require scanning all pairs $(qid_1, qid_2)$ and all records in $R_2$, which is highly inefficient for a large data set. Fung et al. [93] present an incremental computation of $FA, CA$, and $BA$ that examines only comparable pairs $(qid_1, qid_2)$ and raw records in $R_2$ that are involved in the current specialization.

## 10.2.6 Beyond Two Releases

Fung et al. [93] also extend the two-release case to the general case involving more than two releases. Consider the raw data $T_1, \dots, T_n$ collected at timestamp $t_1, \dots, t_n$. Let $R_i$ denote the release for $T_1 \cup \cdots \cup T_i, 1 \le i \le n$. All records in $R_i$ have the special timestamp, denoted by $T_i^*,$ that matches any timestamp from $t_1, \dots, t_i$. The correspondence knowledge now has the form that every record in $R_i$ (except the last one) has a corresponding record in all releases $R_j$ such that $j > i$. The notion of “generators” can take this into account. Given more releases, the adversary can conduct two additional types of correspondence attacks described below.

- **Optimal micro attacks:** The general idea is to choose the “best” background release, yielding the largest possible crack size, individually to crack each group.
- **Composition of micro attacks:** Another type of attack is to “compose” multiple micro attacks together (apply one after another) in order to increase the crack size of a group. Composition is possible only if all the micro attacks in the composition assume the same timestamp for the target and the correspondence knowledge required for the next attack holds after applying previous attacks.

The anonymization algorithm can be extended as follows to handle multiple releases.

- 1. The notion of BCF-anonymity should be defined based on the optimal crack size of a group with respect to micro attacks as well as composed attacks on the group.
- 2. Each time we anonymize the next release \( R_n \) for \( T_1 \cup \cdots \cup T_n \), we assume that \( R_1, \dots, R_{n-1} \) satisfy BCF-anonymity. Hence, the anonymization of \( R_n \) only needs to ensure that BCF-anonymity is not violated by any attack that involves \( R_n \).
- 3. The anti-monotonicity of BCF-anonymity, in the spirit of Theorem 10.5, remains valid in this general case. These observations are crucial for maintaining the efficiency.

As the number of releases increases, the constraints imposed on the next release \( R_n \) become increasingly restrictive. However, this does not necessarily require more distortion because the new releases \( T_n \) may help reduce the need of distortion. In case the distortion becomes too severe, the data holder may consider starting a new chain of releases without including previously published records.

## 10.2.7 Beyond Anonymity

The presented detection and anonymization methods can be extended to thwart attribute linkages by incorporating with other privacy models, such as entropy \(\ell\)-diversity and \((c, \ell)\)-diversity in Chapter 2.2.1, confidence bounding in Chapter 2.2.2, and \((\alpha, k)\)-anonymity in Chapter 2.2.5. The first modification is to take the privacy requirements into account to the exclusion of cracked records. In this case, the crack size of each group gives all the information needed to exclude sensitive values from an equivalence class. For the extension of the anonymization algorithm, anonymity is a *necessary* privacy property because identifying the exact record of an individual from a small set of records is too easy. Thus, BCF-anonymity is required even if other privacy requirements are desired. Under this assumption, the proposed approach is still applicable to prune unpromising specializations based on the anti-monotonicity of BCF-anonymity.

## 10.3 Dynamic Data Republishing

Xiao and Tao [251] study the privacy issues in the *dynamic data republishing model*, in which both record insertions and deletions may be performed before every release. They also present a privacy model and an anonymization method for the dynamic data republishing model. The following example [251] illustrates the privacy threats in this scenario.
