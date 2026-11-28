# The EXACT Method

Let's begin with the EXACT method because its underlying model is probably more plausible for most applications. Since arrests can occur at any point in time, it's reasonable to suppose that ties are merely the result of imprecise measurement of time and that there is a true but unknown time ordering for the five arrests that occurred in week 8. If we knew that ordering, we could construct the partial likelihood in the usual way. In the absence of any knowledge of that ordering, however, we have to consider all the possibilities. With five events, there are 5! = 120 different possible orderings. Let's denote each of those possibilities by \(A_i\), where \(i = 1, ..., 120\). What we want is the probability of the *union* of those possibilities, that is, Pr(\(A_1\) or \(A_2\) or ... or \(A_{120}\)). Now, a fundamental law of probability theory is that the probability of the union of a set of mutually exclusive events is just the sum of the probabilities for each of the events. Therefore, we can write

\(L_q = \sum_{i=1}^{120} \text{Pr}(A_i).\) (5.12)

Each of these 120 probabilities is just a standard partial likelihood. Suppose, for example, that we arbitrarily label the five arrests at time 8 with the numbers 8, 9, 10, 11, and 12, and suppose further that \(A_1\) denotes the ordering (8, 9, 10, 11, 12). Then

\(\text{Pr}(A_i) = \left( \frac{e^{\beta_{8_i}}}{e^{\beta_{8_i}} + e^{\beta_{9_i}} + ... + e^{\beta_{12_i}}} \right) \left( \frac{e^{\beta_{9_i}}}{e^{\beta_{9_i}} + e^{\beta_{10_i}} + ... + e^{\beta_{12_i}}} \right) \cdots \left( \frac{e^{\beta_{12_i}}}{e^{\beta_{12_i}} + e^{\beta_{11_i}} + ... + e^{\beta_{12_i}}} \right).\)

On the other hand, if \(A_2\) denotes the ordering (9, 8, 10, 11, 12), we have

\(\text{Pr}(A_i) = \left( \frac{e^{\beta_{9_i}}}{e^{\beta_{9_i}} + e^{\beta_{8_i}} + ... + e^{\beta_{12_i}}} \right) \left( \frac{e^{\beta_{8_i}}}{e^{\beta_{8_i}} + e^{\beta_{10_i}} + ... + e^{\beta_{12_i}}} \right) \cdots \left( \frac{e^{\beta_{12_i}}}{e^{\beta_{12_i}} + e^{\beta_{11_i}} + ... + e^{\beta_{12_i}}} \right).\)

We continue in this way for the other 118 possible orderings. Then \(L_q\) is obtained by adding all the probabilities together.

The situation is much simpler for week 9 because only two arrests occurred, giving us two possible orderings. For \(L_q\), then, we have

\(L_q = \left( \frac{e^{\beta_{14_i}}}{e^{\beta_{13_i}} + e^{\beta_{14_i}} + ... + e^{\beta_{42_i}}} \right) \left( \frac{e^{\beta_{14_i}}}{e^{\beta_{14_i}} + ... + e^{\beta_{42_i}}} \right) + \left( \frac{e^{\beta_{14_i}}}{e^{\beta_{13_i}} + e^{\beta_{14_i}} + ... + e^{\beta_{42_i}}} \right) \left( \frac{e^{\beta_{13_i}}}{e^{\beta_{13_i}} + ... + e^{\beta_{42_i}}} \right)\)