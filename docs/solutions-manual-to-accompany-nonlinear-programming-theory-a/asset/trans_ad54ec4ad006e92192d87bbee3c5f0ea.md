
### 2.1 令 \( x \in conv(S_1 \cap S_2) \)。则存在 \( \lambda \in [0, 1] \) 和 \( x_1, x_2 \in S_1 \cap S_2 \)，使得 \( x = \lambda x_1 + (1 - \lambda)x_2 \)。由于 \( x_1 \) 和 \( x_2 \) 均在 \( S_1 \) 中，故 \( x \) 必在 \( conv(S_1) \) 中。同样，\( x \) 必在 \( conv(S_2) \) 中。因此，\( x \in conv(S_1) \cap conv(S_2) \)。（或者，由于 \( S_1 \subseteq conv(S_1) \) 和 \( S_2 \subseteq conv(S_2) \)，我们有 \( S_1 \cap S_2 \subseteq conv(S_1) \cap conv(S_2) \)，即 \( conv(S_1 \cap S_2) \subseteq conv(S_1) \cap conv(S_2) \)。）

下面给出了 \( conv(S_1 \cap S_2) \neq conv(S_1) \cap conv(S_2) \) 的一个示例：

![](img/6b84752ac7161b874f009dbcdcb468d6_11_0.png)

在此例中，\( conv(S_1 \cap S_2) = \emptyset \)，而 \( conv(S_1) \cap conv(S_2) = S_1 \)。

### 2.2 一般地，令 \( S \) 为形式 \( S = \{x : Ax \le b\} \)，其中约束可能包括界限限制。由于 \( S \) 是多面体，按定义它是有界的。为证明它是凸集，令 \( y \) 和 \( z \) 为 \( S \) 中的任意点，并令 \( x = \lambda y + (1 - \lambda)z \)，其中 \( 0 \le \lambda \le 1 \)。则有 \( Ay \le b \) 和 \( Az \le b \)，这意味着

\( Ax = \lambda Ay + (1 - \lambda)Az \le \lambda b + (1 - \lambda)b = b \),

或 \( x \in S \)。因此，\( S \) 是凸集。

最后，为证明 \( S \) 是闭集，考虑任意序列 \( \{x_n\} \to x \)，其中 \( x_n \in S, \forall n \)。则有 \( Ax_n \le b, \forall n \)，或者当 \( n \to \infty \) 时取极限，得到 \( Ax \le b \)，即 \( x \in S \)。因此 \( S \) 是闭集。

### 2.3 考虑下面所示的闭集 \( S \) 及其 \( conv(S) \)，其中 \( conv(S) \) 不是闭集：

![](img/6b84752ac7161b874f009dbcdcb468d6_12_0.png)

![](img/6b84752ac7161b874f009dbcdcb468d6_12_1.png)

现在，假设 \( S \subseteq \mathbb{R}^p \) 是闭集。为此，考虑任意序列 \( \{x_n\} \to x \)，其中 \( x_n \in conv(S), \forall n \)。我们必须证明 \( x \in conv(S) \)。由于 \( x_n \in conv(S) \)，根据定义（使用定理 2.1.6），我们可以写出 \( x_n = \sum_{r=1}^{p+1} \lambda_n^r x_n^r \)，其中 \( x_n^r \in S \) 对于 \( r=1, ..., p+1, \forall n \)，且 \( \sum_{r=1}^{p+1} \lambda_n^r = 1, \forall n \)，其中 \( \lambda_n^r \ge 0, \forall r, n \)。由于 \( \lambda_n^r \) 值以及 \( x_n^r \) 点都属于紧集，因此存在子序列 \( K \)，使得 \( \{\lambda_n^r\}_K \to \hat{\lambda}^r, \forall r=1, ..., p+1 \)，以及 \( \{x_n^r\} \to x^r, \forall r=1, ..., p+1 \)。从上面可知，当 \( n \to \infty, n \in K \) 时取极限，得到 \( x = \sum_{r=1}^{p+1} \hat{\lambda}^r x^r \)，其中 \( \sum_{r=1}^{p+1} \hat{\lambda}^r = 1, \hat{\lambda}^r \ge 0, \forall r=1, ..., p+1 \)，且 \( x^r \in S, \forall r=1, ..., p+1 \)（因为 \( S \) 是闭集）。因此，根据定义，\( x \in conv(S) \)，所以 \( conv(S) \) 是闭集。\(\square\)

- 2.7. a. 令 \( y^1 \) 和 \( y^2 \) 属于 \( \alpha S \)。因此，对于某些 \( x^1 \in S \)，有 \( y^1 = \alpha x^1 \)，对于某些 \( x^2 \in S \)，有 \( y^2 = \alpha x^2 \)。考虑 \( y = \lambda y^1 + (1-\lambda)y^2 \)，对于任意 \( 0 \le \lambda \le 1 \)。则 \( y = \alpha[\lambda x^1 + (1-\lambda)x^2] \)。因此，令 \( x \equiv \lambda x^1 + (1-\lambda)x^2 \)，由于 \( S \) 是凸集，故 \( x \in S \)，且 \( y = \alpha x \)。因此 \( y \in \alpha S \)，所以 \( \alpha S \) 是凸集。

- b. 如果 \( \alpha = 0 \)，则 \( \alpha S \equiv \{0\} \)，这是一个凸集。因此，假设 \( \alpha \neq 0 \)。令 \( \alpha x^1 \) 和 \( \alpha x^2 \in \alpha S \)，其中 \( x^1 \in S \) 且 \( x^2 \in S \)。考虑 \( \alpha x = \lambda \alpha x^1 + (1-\lambda)\alpha x^2 \)，对于任意 \( 0 \le \lambda \le 1 \)。则 \( \alpha x = \alpha[\lambda x^1 + (1-\lambda)x^2] \)。由于 \( \alpha \neq 0 \)，我们有 \( x = \lambda x^1 + (1-\lambda)x^2 \)，或者 \( x \in S \)（因为 \( S \) 是凸集）。因此，对于任意 \( 0 \le \lambda \le 1 \)，有 \( \alpha x \in \alpha S \)，所以 \( \alpha S \) 是一个凸集。

### 2.8 \( S_1 + S_2 = \{(x_1, x_2) : 0 \le x_1 \le 1, 2 \le x_2 \le 3\} \).

\( S_1 - S_2 = \{(x_1, x_2) : -1 \le x_1 \le 0, -2 \le x_2 \le -1\} \).

### 2.1.2 令 \( S = S_1 + S_2 \)。

考虑任意 \( y, z \in S \) 和任意 \( \lambda \in (0,1) \)，使得 \( y = y_1 + y_2 \) 和 \( z = z_1 + z_2 \)，其中 \( \{y_1, z_1\} \subseteq S_1 \) 且 \( \{y_2, z_2\} \subseteq S_2 \)。则 \( \lambda y + (1 - \lambda)z = \lambda y_1 + \lambda y_2 + (1 - \lambda)z_1 + (1 - \lambda)z_2 \)。由于集合 \( S_1 \) 和 \( S_2 \) 都是凸集，我们有 \( \lambda y_i + (1 - \lambda)z_i \in S_i, i = 1, 2 \)。因此，\( \lambda y + (1 - \lambda)z \) 仍然是一个来自 \( S_1 \) 的向量与一个来自 \( S_2 \) 的向量之和，因此它在 \( S \) 中。所以 \( S \) 是一个凸集。

考虑下面的示例，其中 \( S_1 \) 和 \( S_2 \) 都是闭集且凸。

![](img/6b84752ac7161b874f009dbcdcb468d6_13_0.png)

令 \( x_n = y_n + z_n \)，对于图中所示的序列 \( \{y_n\} \) 和 \( \{z_n\} \)，其中 \( \{y_n\} \subseteq S_1 \)，且 \( \{z_n\} \subseteq S_2 \)。则 \( \{x_n\} \to 0 \)，其中 \( x_n \in S, \forall n \)，但 \( 0 \notin S \)。因此 \( S \) 不是闭集。

接下来，我们证明如果 \( S_1 \) 是紧集且 \( S_2 \) 是闭集，那么 \( S \) 是闭集。考虑来自 \( S \) 的收敛序列 \( \{x_n\} \)，并令 \( x \) 表示其极限。根据定义，\( x_n = y_n + z_n \)，其中对于每个 \( n \)，\( y_n \in S_1 \) 且 \( z_n \in S_2 \)。由于 \( \{y_n\} \) 是来自紧集的点序列，它必须是有界的，因此它有一个收敛子序列。为简化记法且不失一般性，假设序列 \( \{y_n\} \) 本身是收敛的，并令 \( y \) 表示其极限。因此，\( y \in S_1 \)。这一结果结合序列 \( \{x_n\} \) 的收敛性意味着 \( \{z_n\} \) 收敛于某个 \( z \)。序列 \( \{z_n\} \) 的极限 \( z \) 必须在 \( S_2 \) 中，因为 \( S_2 \) 是闭集。因此，\( x = y + z \)，其中 \( y \in S_1 \) 且 \( z \in S_2 \)，所以 \( x \in S \)。证明完成。\(\square\)

- 2.15 a. 首先，我们证明 \( conv(S) \subseteq \hat{S} \)。为此，我们先证明 \( S_1 \) 和 \( S_2 \) 都属于 \( \hat{S} \)。考虑 \( S_1 \) 的情况（\( S_n \) 的情况类似）。如果 \( x \in S_1 \)，则 \( A_1 x < b_1 \)，因此，\( x \in \hat{S} \)，其中 \( y=x, z=0, \lambda_1=1 \)，以及 \( \lambda_2=0 \)。因此 \( S_1 \cup S_2 \subseteq \hat{S} \)，并且由于 \( \hat{S} \) 是凸集，我们有 \( conv(S_1 \cup S_2) \subseteq \hat{S} \)。

接下来，我们证明 \( \hat{S} \subseteq conv(S) \)。令 \( x \in \hat{S} \)。那么，存在向量 \( y \) 和 \( z \)，使得 \( x=y+z \)，并且 \( A_1 y \le b_1 \lambda_1, A_2 z \le b_2 \lambda_2 \) 对于某些 \( (\lambda_1, \lambda_2) \ge 0 \) 满足 \( \lambda_1 + \lambda_2 = 1 \)。如果 \( \lambda_1 = 0 \) 或 \( \lambda_2 = 0 \)，那么我们分别容易得到 \( y=0 \) 或 \( z=0 \)（由 \( S_1 \) 和 \( S_2 \) 的有界性），分别有 \( x=z \in S_2 \) 或 \( x=y \in S_1 \)，这得出 \( x \in S \)，所以 \( x \in conv(S) \)。如果 \( \lambda_1 > 0 \) 和 \( \lambda_2 > 0 \)，则 \( x = \lambda_1 y_1 + \lambda_2 z_2 \)，其中 \( y_1 = \frac{1}{\lambda_1} y \) 和 \( z_2 = \frac{1}{\lambda_2} z \)。在这种情况下，可以轻松验证 \( y_1 \in S_1 \) 和 \( z_2 \in S_2 \)，这意味着向量 \( y_1 \) 和 \( z_2 \) 都在 \( S \) 中。因此，\( x \) 是 \( S \) 中点的凸组合，所以 \( x \in conv(S) \)。证明完成 \(\square\)

- b. 现在，假设 \( S_1 \) 和 \( S_2 \) 不一定有界。如上所述，可得 \( conv(S) \subseteq \hat{S} \)，并且由于 \( \hat{S} \) 是闭集，我们有 \( clconv(S) \subseteq \hat{S} \)。为了完成证明，我们需要证明 \( \hat{S} \subseteq clconv(S) \)。令 \( x \in \hat{S} \)，其中 \( x=y+z \) 且 \( A_1 y \le b_1 \lambda_1, A_2 z \le b_2 \lambda_2 \)，对于某些 \( (\lambda_1, \lambda_2) \ge 0 \) 满足 \( \lambda_1 + \lambda_2 = 1 \)。如果 \( (\lambda_1, \lambda_2) > 0 \)，则如上所述我们有 \( x \in conv(S) \)，所以 \( x \in clconv(S) \)。因此假设 \( \lambda_1 = 0 \)，所以 \( \lambda_2 = 1 \)（\( \lambda_1 = 1 \) 和 \( \lambda_2 = 0 \) 的情况类似）。因此，我们有 \( A_1 y \le 0 \) 和 \( A_2 z \le b_2 \)，这意味着 \( y \) 是 \( S_1 \) 的衰退方向且 \( z \in S_2 \)（如果 \( S_1 \) 有界，则 \( y=0 \)，进而 \( x=z \in S_2 \) 得出 \( x \in clconv(S) \)）。令 \( \bar{x} \in S_1 \) 并考虑序列

\( x_n = \lambda_n \left[ \bar{x} + \frac{1}{\lambda_n} y \right] + (1 - \lambda_n) z \)，其中 \( 0 < \lambda_n \le 1 \) 对所有 \( n \) 成立。
