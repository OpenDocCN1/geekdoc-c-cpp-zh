
表 4.2. 使用 Skipper/Buchen 公式计算离散监控下行触出障碍期权价格的输入。期权值对看涨期权由 $V^{(1)} - K V^{(2)}$ 给出，对看跌期权由 $K V^{(2)} - V^{(1)}$ 给出。

| | 看涨 $V^{(1)}$ | 看涨 $V^{(2)}$ | 看跌 $V^{(1)}$ | 看跌 $V^{(2)}$ |
|---|---|---|---|---|
| 资产数量 $N =$ | 1 | 1 | 1 | 1 |
| 支付维度 $n =$ | $M + 1$ | $M + 1$ | $M + 1$ | $M + 1$ |
| 观察时间数量 $M =$ | $M$ | $M$ | $M$ | $M$ |
| 行权维度 $m =$ | $M + 1$ | $M + 1$ | $M + 1$ | $M + 1$ |
| 资产索引映射 $i(i) =$ | 1 | 1 | 1 | 1 |
| 时间索引映射 $k(k) =$ | $\begin{cases} k & \text{if } 1 \le k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } 1 \le k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } 1 \le k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } 1 \le k \le M \\ M & \text{if } k = M + 1 \end{cases}$ |
| | $V^{(1)}$ | $V^{(2)}$ | $V^{(1)}$ | $V^{(2)}$ |
| 支付幂 $\alpha$ | $\alpha_{M+1} = 1 \quad \alpha_{j \neq M+1} = 0$ | $\alpha_j = 0$ | $\alpha_{M+1} = 1 \quad \alpha_{j \neq M+1} = 0$ | $\alpha_j = 0$ |
| 符号矩阵 $S$ | $S_{j,j} = 1$ | $S_{j,j} = 1$ | $S_{j,j} = \begin{cases} 1 & \text{if } j \le M \\ -1 & \text{if } j = M + 1 \end{cases}$ | $S_{j,j} = \begin{cases} 1 & \text{if } j \le M \\ -1 & \text{if } j = M + 1 \end{cases}$ |
| 指示幂 $A$ | $A_{j,l} = 1$ | $A_{j,l} = 1$ | $A_{j,l} = 1$ | $A_{j,l} = 1$ |
| 阈值 $a$ | $a_{M+1} = K \quad a_{j \neq M+1} = H$ | $a_{M+1} = K \quad a_{j \neq M+1} = H$ | $a_{M+1} = K \quad a_{j \neq M+1} = H$ | $a_{M+1} = K \quad a_{j \neq M+1} = H$ |

表 4.3 使用 Skipper/Buchen 公式计算离散监控上行触出障碍期权价格的输入。期权值对看涨期权由 \( V^{(1)} - KV^{(2)} \) 给出，对看跌期权由 \( KV^{(2)} - V^{(1)} \) 给出。

| | 看涨 $V^{(1)}$ | 看涨 $V^{(2)}$ | 看跌 $V^{(1)}$ | 看跌 $V^{(2)}$ |
|---|---|---|---|---|
| 资产数量 $N =$ | 1 | 1 | 1 | 1 |
| 支付维度 $n =$ | $M + 1$ | $M + 1$ | $M + 1$ | $M + 1$ |
| 观察时间数量 $M =$ | $M$ | $M$ | $M$ | $M$ |
| 行权维度 $m =$ | $M + 1$ | $M + 1$ | $M + 1$ | $M + 1$ |
| 资产索引映射 $i(i) =$ | 1 | 1 | 1 | 1 |
| 时间索引映射 $\bar{k}(k) =$ | $\begin{cases} k & \text{if } k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } k \le M \\ M & \text{if } k = M + 1 \end{cases}$ |
| | $V^{(1)}$ | $V^{(2)}$ | $V^{(1)}$ | $V^{(2)}$ |
| 支付幂 $\alpha$ | $\alpha_{M+1} = 1 \\ \alpha_{i \neq M+1} = 0$ | $\alpha_j = 0$ | $\alpha_{M+1} = 1 \\ \alpha_{i \neq M+1} = 0$ | $\alpha_j = 0$ |
| 符号矩阵 $S$ | $S_{i,j} = \begin{cases} -1 & \text{if } j \le M \\ 1 & \text{if } j = M + 1 \end{cases}$ | $S_{i,j} = \begin{cases} -1 & \text{if } j \le M \\ 1 & \text{if } j = M + 1 \end{cases}$ | $S_{i,j} = -1$ | $S_{i,j} = -1$ |
| 指示幂 $A$ | $A_{i,l} = 1$ | $A_{i,l} = 1$ | $A_{i,l} = 1$ | $A_{i,l} = 1$ |
| 阈值 $a$ | $a_{M+1} = K \\ a_{i \neq M+1} = H$ | $a_{M+1} = K \\ a_{i \neq M+1} = H$ | $a_{M+1} = K \\ a_{i \neq M+1} = H$ | $a_{M+1} = K \\ a_{i \neq M+1} = H$ |

表 4.4 使用 Skipper/Buchen 公式计算看涨对看涨复合期权价格的输入。

| | $V^{(1)}$ | $V^{(2)}$ | $V^{(3)}$ |
|---|---|---|---|
| 资产数量 $N =$ | 1 | 1 | 1 |
| 支付维度 $n =$ | 2 | 2 | 1 |
| 观察时间数量 $M =$ | 2 | 2 | 1 |
| 行权维度 $m =$ | 2 | 2 | 1 |
| 资产索引映射 $i(i) =$ | 1 | 1 | 1 |
| 时间索引映射 $k(k) =$ | $k$ | $k$ | 1 |
| 支付幂 $\alpha$ | $\begin{pmatrix} 0 & 0 \end{pmatrix}$ | $\begin{pmatrix} 0 & 0 \end{pmatrix}$ | 0 |
| 符号矩阵 $S$ | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | 1 |
| 指示幂 $A$ | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | 1 |
| 阈值 $a$ | $\begin{pmatrix} a_1 & a_2 \end{pmatrix}$ | $\begin{pmatrix} a_1 & a_2 \end{pmatrix}$ | $a_1$ |

复合期权。这些是期权的期权，例如，看涨对看涨复合期权赋予持有者在时间 \( T \) 以现金金额 \( K_1 \) 购买看涨期权的权利，该看涨期权基于某资产 \( X_1 \)，在时间 \( T_2 > T_1 \) 到期，行权价为 \( K_2 \)。如果在时间 \( T_1 \) 该期权价值高于 \( K_1 \)，持有者将行使购买 \( T_2 \) 期权的权利。为了用 M-Binaries 表示复合期权，必须用涉及 \( X_1(T_1) \) 的不等式来表达此条件。由于时间 \( T_1 \) 时基于 \( X_1 \) 的 \( T_2 \) 期权价值关于 \( X_1(T_1) \) 单调，我们可以（通过简单的根搜索）找到一个 \( a_1 \)，使得对于任何 \( X_1(T_1) > a_1 \)，持有者都将行使复合期权。看涨对看涨复合期权在时间 \( T_2 \) 的支付则变为^22

\[
(X_1(T_2) - K_2)\mathbb{I}\{X_1(T_2) > K_2\}\mathbb{I}\{X_1(T_1) > a_1\} - \frac{K}{B(T_1, T_2)}\mathbb{I}\{X_1(T_1) > a_1\} \quad (4.69)
\]

因此，复合期权由三个 M-Binaries 组成，前两个涉及二元正态分布。表 4.4 列出了该期权的 Skipper/Buchen 输入。其他三个一阶^23 复合期权仅在符号矩阵 \( S \) 以及三个 M-Binaries \( V^{(1)} \)、\( V^{(2)} \) 和 \( V^{(3)} \) 组合形成期权价格的方式上有所不同。为了计算这些选项在时间 $t < T_1$ 时的价值，我们设

看涨对看涨: $V_t^{(1)} - K_2 V_t^{(2)} - K_1 \frac{B(t, T_1)}{B(t, T_2)} V_t^{(3)}$
$S^{(1)} = S^{(2)} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} \quad S^{(3)} = 1$

看涨对看跌: $K_2 V_t^{(2)} - V_t^{(1)} - K_1 \frac{B(t, T_1)}{B(t, T_2)} V_t^{(3)}$
$S^{(1)} = S^{(2)} = \begin{pmatrix} -1 & 0 \\ 0 & -1 \end{pmatrix} \quad S^{(3)} = -1$

看跌对看涨: $K_1 \frac{B(t, T_1)}{B(t, T_2)} V_t^{(3)} - (V_t^{(1)} - K_2 V_t^{(2)})$
$S^{(1)} = S^{(2)} = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix} \quad S^{(3)} = -1$

看跌对看跌: $K_1 \frac{B(t, T_1)}{B(t, T_2)} V_t^{(3)} + (V_t^{(1)} - K_2 V_t^{(2)})$
$S^{(1)} = S^{(2)} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} \quad S^{(3)} = 1$

将 (4.52) 应用于这些输入，得到了 Geske (1979) 首先推导的复合期权公式。

### 4.3.4 极大值或极小值期权

双色彩虹期权。这些期权是两个资产的最大值或最小值的看涨期权或看跌期权。例如，两个资产最大值的看涨期权的支付由

\[
\max(\max(X_1(T_1), X_2(T_1)) - K, 0) \quad (4.70)
\]

表 4.5 使用 Skipper/Buchen 公式计算两个资产最大值看涨期权价格的输入。期权值可表示为 \( V^{(1)} + V^{(2)} - K(V^{(3)} + V^{(4)}) \) 或 \( V^{(1)} + V^{(2)} - K(V^{(5)} + V^{(6)} - V^{(7)}) \)。

| | $V^{(1)}$ | $V^{(2)}$ | $V^{(3)}$ | $V^{(4)}$ | $V^{(5)}$ | $V^{(6)}$ | $V^{(7)}$ |
|---|---|---|---|---|---|---|---|
| 资产数量 $N =$ | 2 | 2 | 2 | 2 | 1 | 1 | 2 |
| 支付维度 $n =$ | 2 | 2 | 2 | 2 | 1 | 1 | 2 |
| 观察时间数量 $M =$ | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 行权维度 $m =$ | 2 | 2 | 2 | 2 | 1 | 1 | 2 |
| 资产索引映射 $\bar{\imath}(j) =$ | $j$ | $j$ | $j$ | $j$ | 1 | 2 | $j$ |
| 时间索引映射 $\bar{k}(k) =$ | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 支付幂 $\alpha$ | $(1 \ 0)$ | $(0 \ 1)$ | $(0 \ 0)$ | $(0 \ 0)$ | 0 | 0 | $(0 \ 0)$ |
| 符号矩阵 $S$ | $S_{i,j} = 1$ | $S_{i,j} = 1$ | $S_{i,j} = 1$ | $S_{i,j} = 1$ | | | |
| 指示幂 $A$ | $\begin{pmatrix} 1 & -1 \\ 1 & 0 \end{pmatrix}$ | $\begin{pmatrix} -1 & 1 \\ 1 & 1 \end{pmatrix}$ | $\begin{pmatrix} 1 & -1 \\ 1 & 0 \end{pmatrix}$ | $\begin{pmatrix} -1 & 1 \\ 1 & 0 \end{pmatrix}$ | 1 | 1 | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ |
| 阈值 $a$ | $(1 \ K)$ | $(1 \ K)$ | $(1 \ K)$ | $(1 \ K)$ | $K$ | $K$ | $(K \ K)$ |
