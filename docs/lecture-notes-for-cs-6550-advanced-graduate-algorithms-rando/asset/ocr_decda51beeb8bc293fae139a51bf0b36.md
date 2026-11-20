Analyze mixing time = #of steps, from worst X0, to get "close" to \(\pi\).

measure Distance using total variation Distance:

for a pair of Distributions \(u\) & \(v\) on \(S2\),

\(Q_{TV}(u, v) = \frac{1}{2} \sum_{o \in S2} |\mu(o) - v(o)|\)
\(= \sum_{o: \mu(o) \ge v(o)} \mu(o) - v(o)\)
\(= \max_{S \subset S2} \mu(S) - v(S).\)

for \(\epsilon > 0, X_0 \in S2\),

\(T_{mix}^{X_0}(\epsilon) = \min \{t : Q_{TV}(P^+(X_0, \cdot), \pi) \le \epsilon\}\)
Distribution of \(X_t\) given \(X_0\).

\& \(T_{mix}(\epsilon) = \max_{X_0 \in S2} T_{mix}^{X_0}(\epsilon)\).

Let \(T_{mix} = T_{mix}(1/4)\)

then \(T_{mix}(\epsilon) \le T_{mix} \times \log(1/\epsilon)\). (Prove using coupling.)