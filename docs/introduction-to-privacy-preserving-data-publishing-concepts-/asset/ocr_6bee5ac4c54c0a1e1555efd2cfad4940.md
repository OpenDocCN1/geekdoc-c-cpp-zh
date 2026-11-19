# Algorithm 9.3.5 Top-Down Specialization for Sequential Anonymization (TDS4SA)

Input: T1, T2, a (X,Y)-privacy requirement, a taxonomy tree for each categorical attribute in X1.
Output: a generalized T2 satisfying the privacy requirement.

+   1: generalize every value of Aj to ANYj where Aj ∈ X2;
+   2: while there is a valid candidate in UCut do
+   3: find the winner w of highest Score(w) from UCut;
+   4: specialize w on T2 and remove w from UCut;
+   5: update Score(v) and the valid status for all v in UCutj;
+   6: end while
+   7: output the generalized T2 and UCutj;

chooses the winner w that maximizes Score. A candidate is valid if the join simplified by the candidate does not violate the privacy requirement. The algorithm then updates Score(v) and status for the candidates v in UCutj. This process is repeated until there is no more valid candidate. On termination, Corollary 9.2 implies that a further specialization produces no score, so T2 is a maximally specialized state satisfying the given privacy requirement. Below, we focus on the three key steps in Lines 3 to 5.

# 9.3.2 Information Metrics

TDS4SA employs the information metric Score(v) = IGPL(v) presented in Chapter 4.2 to evaluate the “goodness” of a specialization v for preserving privacy and information. Each specialization gains some “information,” InfoGain(v), and loses some “privacy,” PrivLoss(v). TDS4SA chooses the specialization that maximizes the trade-off between the gain of information and the loss of privacy, which has been studied in Chapter 6.2.2.

InfoGain(v) is measured on T2 whereas PrivLoss(v) is measured on the join of T1 and T2. Consider a specialization v -> <v1, ..., vc>. For a numerical attribute, c = 2, and v1 and v2 represent the binary split of the interval v that maximizes InfoGain(v). Before the specialization, T2[v] denotes the set of generalized records in T2 that contain v. After the specialization, T2[v1] denotes the set of records in T2 that contain v1, 1 ≤ i ≤ c.

The choice of InfoGain(v) and PrivLoss(v) depends on the information requirement and privacy requirement. If T2 is released for classification on a specified class column, InfoGain(v) could be the reduction of the class entropy defined by Equation 4.8 in Chapter 4.3. The computation depends only on the class frequency and some count statistics of v and vi in T2[v] and T2[v1] ∪ ... ∪ T2[vc]. Another choice of InfoGain(v) could be the notion of minimal distortion MD or ILoss discussed in Chapter 4.1. If generalizing a