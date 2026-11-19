incorporate with other privacy models, such as \(\ell\)-diversity [162], confidence bounding [237], and \((\alpha,k)\)-anonymity [246], to thwart attribute linkages. To adopt these privacy requirements, we make three changes.

+   1. The notion of valid specialization has to be redefined depending on the privacy requirement. The PPMashup algorithm guarantees that the identified solution is local optimal if the privacy measure holds the (anti-)monotonicity property with respect to specialization. \(\ell\)-diversity (Chapter 2.2.1), confidence bounding (Chapter 2.2.2), and \((\alpha,k)\)-anonymity (Chapter 2.2.5) hold such (anti-)monotonicity property.

+   2. The \(AnonyLoss(v)\) function in Chapter 11.2.2 has to be modified in order to reflect the loss of privacy with respect to a specialization on value \(v\). We can, for example, adopt the \(PrivLoss(v)\) function in [237] to capture the increase of confidence on inferring a sensitive value by a qid.

+   3. To check the validity of a candidate, the party holding the sensitive attributes has to first check the distribution of sensitive values in a qid group before actually performing the specialization. Suppose Party \(B\) holds a sensitive attribute \(S_B\). Upon receiving a specialization instruction on value \(v\) from Party \(A\), Party \(B\) has to first verify whether specializing \(v\) would violate the privacy requirement. If there is a violation, Party \(B\) rejects the specialization request and both parties have to redetermine the next candidate; otherwise, the algorithm proceeds the specialization as in Algorithm 11.2.7.

# 11.2.4.5 Analysis

PPMashup in Algorithm 11.2.7 produces the same integrated table as the single party algorithm TDS in Chapter 6.3 on a joint table, and ensures that no party learns more detailed information about the other party other than what they agree to share. This claim follows from the fact that PPMashup performs exactly the same sequence of specializations as in TDS in a distributed manner where \(T_A\) and \(T_B\) are kept locally at the sources. The only information revealed to each other is those in \(\cup C_{out}\) and \(T_q\) at each iteration. However, such information is more general than the final integrated table that the two parties agree to share.

PPMashup is extendable for multiple parties with minor changes: In Line 5, each party should communicate with all the other parties for determining the winner. Similarly, in Line 8, the party holding the winner candidate should instruct all the other parties and in Line 10, a party should wait for instruction from the winner party.

The cost of PPMashup can be summarized as follows. Each iteration involves the following work: