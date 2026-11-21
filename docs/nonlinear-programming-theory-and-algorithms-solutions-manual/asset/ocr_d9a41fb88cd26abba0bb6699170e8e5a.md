\(\theta(\pi) = \min \{c'x + \pi'(Ax - b) : Dx = d, x \in X\} = \min \{c'x + \pi'(Ax - b) : x \in S\}.\)

Now, consider the LP : \(\min \{c'x : Ax = b, x \in S\}\). Then, by strong duality for LPs, we get

\(\min \{c'x : Ax = b, x \in S\} = \max_{\pi \in R^m} \min_{x \in S} \{c'x + \pi'(Ax - b)\} = \max_{\pi \in R^m} \theta(\pi). \quad (1)\)

This establishes the required result. Moreover, the optimal value of Problem DP is given by \(v^* = \min \{c'x : x \in S^*\}\), where

\(S^* \equiv conv \{x : Ax = b, Dx = d, x \in X\} \subseteq \{x : Ax = b, x \in S\}. \quad (2)\)

Thus, we get \(v^* \ge \min \{c'x : Ax = b, x \in S\}\), which yields from (1) that \(v^* \ge \max_{\pi \in R^m} \theta(\pi)\), where a duality gap exists if this inequality is strict.

Therefore, the disparity in (2) potentially causes such a duality gap.

# 6.8 Interchanging the role of x and y as stated in the exercise for convenience, and noting Exercise 6.7 and Section 6.4, we have

\(v_1 = \max_\mu \bar{\theta}(\mu) = \max_\mu \min_{(x,y)} \{c'x + \mu'(x - y) : Ay = b, y \in Y, Dx = d, x \in X\}\)

and

\(v_2 = \max_\pi \theta(\pi) = \max_\pi \min_x \{c'x + \pi'(Ax - b) : Dx = d, x \in X\}.\)

Let \(S_1 \equiv conv \{x \in X : Dx = d\}\) and \(S_2 \equiv conv \{y \in Y : Ay = b\}\).

Then from Exercise 6.7 (see also Section 6.4), we have that

\(v_1 = \min \{c'x : x \in S_1, y \in S_2, x = y\} \quad (1)\)

and

\(v_2 = \min \{c'x : Ax = b, x \in S_1\}. \quad (2)\)

Hence, we get

\(v_2 = \min \{c'x : Ay = b, x = y, x \in S_1\}\)