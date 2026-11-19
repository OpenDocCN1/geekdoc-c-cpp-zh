
generator I, at least one of I(b1), I(b2), I(b3) has timestamp t1; otherwise, one of a1, a2, a3 would have no buddy in R2. The crack size is maximal since the second generator I in Example 10.4 shows that only I(b2) in Figure 10.2, among I(b1), I(b2), I(b3), has timestamp t1.

### DEFINITION 10.6 B-anonymity

Let B(P, qid2) be the sum of the crack sizes of all groups in qid2 with respect to P. B(qid2) denotes the maximum B(P, qid2) for any target P that matches qid2. The B-anonymity of (R1, R2), denoted by BA(R1, R2) or BA, is the minimum (|qid2| - B(qid2)) for all qid2 in R2.

## 10.2.3.4 Detection and Anonymization Problems

A BCF-anonymity requirement states that all of BA, CA and FA are equal to or larger than some data-holder-specified threshold. We study two problems. The first problem checks whether a BCF-anonymity requirement is satisfied, assuming the input (i.e., R1 and R2) as viewed by the adversary.

### DEFINITION 10.7 Detection

Given R1 and R2, as described above, the BCF-detection problem is to determine whether a BCF-anonymity requirement is satisfied.

The second problem is to produce a generalized R2 that satisfies a given BCF-anonymity requirement and remains useful. This problem assumes the input as viewed by the data holder, that is, R1, T1 and T2, and uses an information metric to measure the usefulness of the generalized R2. Examples are discernibility cost [213] and data distortion [203].

### DEFINITION 10.8 Anonymization

Given R1, T1 and T2, as described above, the BCF-anonymization problem is to generalize R2 = T1 U T2 so that R2 satisfies a given BCF-anonymity requirement and remains as useful as possible with respect to a specified information metric.

In the special case of empty T1, F-attack and C-attack do not happen and B-anonymity coincides with k-anonymity of R2 for T2. Since the optimal k-anonymization is NP-hard [168], the optimal BCF-anonymization is NP-hard.

So far, the problem assumes that both R1 and R2 are received by one recipient. In the special case of empty T2, R1 and R2 are two different generalized versions of the same data T1 to serve different information requirements or different recipients. In this case, there are potentially multiple adversaries. What happens if the adversaries collude together? The collusion problem may seem to be very different. Indeed, Definitions 10.7-10.8 subsume the collusion problem. Consider the worst-case collusion scenario in which all recipients collude together by sharing all of their received data. This scenario is equivalent to publishing all releases to one adversary.

## 10.2.4 Detection of Correspondence Attacks

The key to the BCF-detection problem is computing the crack size in Definitions 10.1, 10.3, 10.5. Fung et al. [93] present a method for computing the crack size of a group. Their insight is that if a record r represents the target P for some generator, its buddy in the other release (i.e., the corresponding record) must satisfy some conditions. If such conditions fail, r does not represent P for that generator. One of the conditions is the following “comparable” relationship.

### DEFINITION 10.9

For gid1 in R1 and gid2 in R2, (gid1, gid2) are comparable if for every attribute A in QID, gid1[A] and gid2[A] are on the same path in the taxonomy of A. For a record r1 in R1 (or a group) in gid1 and a record r2 (or a group) in gid2, (r1, r2) are comparable if they agree on the sensitive attribute and (gid1, gid2) are comparable. For comparable (gid1, gid2), CG(gid1, gid2) denotes the set of group pairs ((g1, g2), where g1 and g2 are groups in gid1 and gid2 for the same sensitive value and there is one pair (g1, g2) for each sensitive value (unless both g1 and g2 are empty).

Essentially, being comparable means sharing a common instantiation. For example, gid1 = [Europe, Lawyer] and gid2 = [UK, Professional] are comparable, but gid1 = [Europe, Lawyer] and gid2 = [Canada, Professional] are not. It is easy to see that if a target P matches (gid1, gid2), (gid1, gid2) are comparable; if (r1, r2) are buddies (for some generator), (r1, r2) are comparable; comparable (r1, r2) can be assigned to be buddies (because of sharing a common instantiation). The following fact can be verified.

### THEOREM 10.1

Suppose that P matches (gid1, gid2) and that (r1, r2) are buddies for a generator I. If I(r1) and (r2) match P’s QID, then r1 is in g1 if and only if r2 is in g2, where (g1, g2) is in CG(gid1, gid2).

Theorem 10.1 follows because buddies agree on the sensitive attribute and I(r1) and I(r2) matching P’s QID implies that r1 is in gid1 and r2 is in gid2. The next two lemmas are used to derive an upper bound on crack size. The first states some transitivity of the “comparable” relationship, which will be used to construct a required generator of the upper bound proof.

### LEMMA 10.1 3-hop transitivity

Let r1, r1' be in R1 and r2, r2' be in R2. If each of (r1', r2), (r2, r1), and (r1, r2') is comparable, $(r'_1, r'_2)$ is comparable.

PROOF See [93].

The following is the key lemma for proving the upper bound of crack size.

### LEMMA 10.2

Let $(g_1, g_2)$ be in $CG(qid_1, qid_2)$. There exists a generator in which exactly $min(|g_1|, |g_2|)$ records in $g_1$ have a buddy in $g_2$.

PROOF See [93].

Below, we show how to determine the crack size for F-attack. For C-attack and B-attack, we use examples to illustrate the general. Refer to [93] for the details for determining the crack sizes of C-attack and B-attack.

## 10.2.4.1 F-attack

Assume that $P$ matches $(qid_1, qid_2)$. Consider a group pair $(g_1, g_2)$ in $CG(qid_1, qid_2)$. Since the buddy relationship is injective, if $g_1$ contains more records than $g_2$, i.e., $|g_1| > min(|g_1|, |g_2|)$, at least $|g_1| - min(|g_1|, |g_2|)$ records in $g_1$ do not have a buddy in $g_2$ for any generator. According to Theorem 10.1, these records do not originate from $P$'s QID for any generator. Thus the crack size of $g_1$ is at least $|g_1| - min(|g_1|, |g_2|)$ (i.e., a lower bound). On the other hand, according to Lemma 10.2, there exists some generator in which exactly $|g_1| - min(|g_1|, |g_2|)$ records in $g_1$ do not have a buddy in $g_2$; according to Theorem 10.1, these records do not originate from $P$'s QID for any generator. By Definition 10.1, $|g_1| - min(|g_1|, |g_2|)$ is the crack size of $g_1$.

### THEOREM 10.2

Suppose that a target $P$ matches $(qid_1, qid_2)$. Let $(g_1, g_2)$ be in $CG(qid_1, qid_2)$. (1) $g_1$ has crack size $c$ with respect to $P$, where $c = |g_1| - min(|g_1|, |g_2|)$. (2) $F(qid_1, qid_2) = \sum c$, where $\sum$ is over $(g_1, g_2)$ in $CG(qid_1, qid_2)$ and $g_1$ has the crack size $c$ determined in (1).

Remarks. $F(P, qid_1, qid_2)$ is the same for all targets $P$ that match $(qid_1, qid_2)$, i.e., $F(qid_1, qid_2)$ computed by Theorem 10.2. To compute $FA$, we compute $F(qid_1, qid_2)$ for all comparable $(qid_1, qid_2)$. This requires partitioning the records into equivalence classes and groups, which can be done by sorting the records on all attributes. The F-attack happens when $|g_1| > min(|g_1|, |g_2|)$, that is, $g_1$ contains too many records for their buddies to be contained in $g_2$. This could be the case if $R_2$ has less generalization due to additional records at timestamp $t_2$.

### Example 10.8

Continue with Example 10.5. Alice matches $qid_1=[\text{Europe, Lawyer}]$ and $qid_2=[\text{France, Professional}]$, $qid_1$ consists of $g_1=\{a_1, a_2, a_3\}$ for Flu and $g'_1=\{a_4, a_5\}$ for HIV. $qid_2$ consists of $g_2=\{b_7, b_8\}$ for Flu and $g'_2=\{b_3, b_5, b_6\}$ for HIV. $CG(qid_1, qid_2) = \{(g_1, g_2), (g'_1, g'_2)\}$. $|g_1|=3, |g_2|=2, |g'_1|=2$ and $|g'_2|=3$. So, $g_1$ has crack size 1 and $g'_1$ has crack size 0.

## 10.2.4.2 C-attack

By a similar argument, at least $|g_2| - min(|g_1|, |g_2|)$ records in $g_2$ do not have a buddy in $g_1$ in any generator, so the crack size of $g_2$ is at least $|g_2| - min(|g_1|, |g_2|)$.

### THEOREM 10.3

Suppose that a target $P$ matches $(qid_1, qid_2)$. Let $(g_1, g_2)$ be in $CG(qid_1, qid_2)$. (1) $g_2$ has crack size $c$ with respect to $P$, where $c = |g_2| - min(|g_1|, |g_2|)$. (2) $C(qid_1, qid_2) = \sum c$, where $\sum$ is over $(g_1, g_2)$ in $CG(qid_1, qid_2)$ and $g_2$ has the crack size $c$ determined in (1).

### Example 10.9

Continue with Example 10.6. Alice matches $qid_1=[\text{Europe, Lawyer}]$ and $qid_2=[\text{France, Professional}]$. $qid_1$ consists of $g_1=\{a_1, a_2, a_3\}$ and $g'_1=\{a_4, a_5\}$. $qid_2$ consists of $g_2=\{b_7, b_8\}$ and $g'_2=\{b_4, b_5, b_6\}$. $CG(qid_1, qid_2) = \{(g_1, g_2), (g'_1, g'_2)\}$. $|g_1|=3, |g'_1|=2, |g_2|=2, |g'_2|=3$. Thus $g_2$ has crack size 0 and $g'_2$ has crack size 1.

## 10.2.4.3 B-attack

Suppose that $P$ matches some $qid_2$ in $R_2$. Let $g_2$ be a group in $qid_2$. The crack size of $g_2$ is related to the number of records in $g_2$ that have a buddy in $R_1$ (thus timestamp $t_1$). Let $G_1$ denote the set of records in $R_1$ comparable to some record in $g_2$. So $G_1$ contains all the records in $R_1$ that can have a buddy in $g_2$. Let $G_2$ denote the set of records in $R_2$ comparable to some record in $G_1$. The next lemma implies that all records in $G_1$ can have a buddy in $G_2 - g_2$.

### LEMMA 10.3

Every record in $G_2$ is comparable to all records in $G_1$ and only those records in $G_1$.

From Lemma 10.3, all records in $G_1$ and only those records in $G_1$ can have a buddy in $G_2$. Each record in $G_1$ has its buddy either in $g_2$ or in $G_2 - g_2$, but not in both. If $|G_1| > |G_2| - |g_2|$, the remaining $c = |G_1| - (|G_2| - |g_2|)$ records in $G_1$ must have their buddies in $g_2$, or equivalently, $c$ records in $g_2$
