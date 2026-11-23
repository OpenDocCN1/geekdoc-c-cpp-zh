enumeration, but we suppress this dependence in the notation, considering the enumeration fixed.) A stage \( t \) is a \( 1 \)-nondeficiency stage for \( B_1 \) if either \( t = 0 \) or \( \min\{B_1^t - B_1^{t-1}\} < \min\{B_1 - B_1^t\} \). Similarly, for a stage \( s \), we say that \( t < s \) is a \( \langle 1, s \rangle \)-nondeficiency stage for \( B_1 \) if either \( t = 0 \) or \( \min\{B_1^t - B_1^{t-1}\} < \min\{B_1^s - B_1^t\} \).

We use the nondeficiency stages to modify the approximation to \( B_1 \) as follows.

# Definition 2. The \( 1 \)-nondeficiency approximation \(\{\beta_1^s : s \in \mathbb{N}\}\) to \( B_1 \) is defined as follows. For \( s = 0 \), set \(\beta_1^0 = \emptyset\). For \( s > 0 \), let \(\beta_1^s\) be such that \(\beta_1^s \subseteq B_1^s\) with length \(\min\{\beta_1^s - B_1^{s-1}\}\). \(\beta_1^s\) is called the \( 1 \)-nondeficiency oracle for \( B_1 \) at stage \( s \). We say that \( t \) is \( 1 \)-correct if \(\beta_1^t \le B_1\) and that \( t \) is \( \langle 1, s \rangle \)-correct if \( t < s \) and \(\beta_1^t \le \beta_1^s\).

Notice that the nondeficiency approximation really is a \(\Delta_2^0\) approximation in the sense that when the length of \(\beta_1^t\) shrinks, the approximation temporarily removes numbers which are elements of \( B_1 \). The following facts are easy consequences of these definitions for any c.e. set \( B_1 \) with approximations as above.

# Lemma 1. If \( 0 = s_0 < s_1 < \cdots \) are the \( 1 \)-nondeficiency stages for \( B_1 \), then \(\beta_1^{s_0} \supseteq \beta_1^{s_1} \supseteq \cdots \). Furthermore, for any fixed \( s \), if \( 0 = s_0 < s_1 < \cdots < s_k \) are the \( \langle 1, s \rangle \)-nondeficiency stages for \( B_1 \) then \( s_k < s \) and \(\beta_1^{s_0} \supseteq \beta_1^{s_1} \supseteq \cdots \supseteq \beta_1^{s_k} \supseteq \beta_1^s\).

# Lemma 2. A stage \( t \) is a \( 1 \)-nondeficiency stage for \( B_1 \) if and only if \( t \) is \( 1 \)-correct. For \( t < s \), \( t \) is a \( \langle 1, s \rangle \)-nondeficiency stage for \( B_1 \) if and only if \( t \) is \( \langle 1, s \rangle \)-correct.

# Lemma 3. For any \( t < s \), if \( t \) is not \( \langle 1, s \rangle \)-correct, then \( t \) is not \( \langle 1, r \rangle \)-correct for any \( r \ge s \) and \( t \) is not \( 1 \)-correct.

We generalize this concept to 2-CEA sets and then through the CEA hierarchy. We separate the 2-CEA case because it gives the general picture and we will need a special property of the 2-CEA level of the hierarchy for the main theorem of this section.

Consider a set \( B_2 \) which is c.e. relative to a c.e. set \( B_1 \). By convention, we assume that \( B_2 \) has the form \( B_2 = W_e^{B_1} \oplus \mathbb{N} \) for some \( e \) and that the enumeration of \( B_2 \) from \( B_1 \) has the property that \( 2s+1 \) is enumerated into \( B_2 \) at stage \( s+1 \) using no oracle information. We fix a computable approximation \( B_2^s \) to \( B_2 \) by \( B_2^0 = \emptyset \) and for \( s > 0 \), \( B_2^s \) is the set of numbers