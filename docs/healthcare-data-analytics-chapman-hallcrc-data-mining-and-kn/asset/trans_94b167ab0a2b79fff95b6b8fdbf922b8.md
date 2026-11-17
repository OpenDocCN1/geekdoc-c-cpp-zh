

需要注意的是，此处的 $X$ 与上述定义不同；这里它是一个 $N \times (p+1)$ 矩阵，即在原始输入矩阵 $X$ 的左侧添加了一个单位列向量，相应地，系数向量为 $\beta' = (\alpha, \beta_1, \beta_2, ..., \beta_p)$。$RSS(\beta)$ 的偏导数为

$$\frac{\partial RSS}{\partial \beta} = -2X^T Y + 2(X^T X)\beta,$$ (10.4)

令方程 10.4 等于 0，我们将得到估计参数为

$$\hat{\beta} = (X^T X)^{-1} X^T Y.$$ (10.5)

为提高计算效率，通常在预处理过程中对输入协变矩阵 $X$ 进行归一化，因此 $X^T X = I$，估计系数向量可简化为 $\hat{\beta} = X^T Y$。

## 10.2.2 广义加性模型

在回归中建模连续结果时，常用的选择是使用广义加性模型（GAM）[13]，它是平滑函数的线性组合。它可以被视为一种能够处理非线性分布的线性回归变体。在 GAM 中，对于个体 $X_i$，连续结果 $y_i$ 可通过以下方式估计：

$$\hat{y}_i = \alpha + f_1(x_{i1}) + f_2(x_{i2}) + \cdots + f_p(x_{ip}),$$ (10.6)

其中 $f_i(\cdot), i = 1, 2, ..., p$ 是一组平滑函数，$p$ 为特征数量。

最初，GAM 是使用由 Leo Breiman 和 Jerome Friedman 于 1985 年引入的回拟算法学习的 [14]。这是一种可处理多种平滑函数的迭代方法；然而，迭代的终止标准难以选择，并且几乎总是存在过拟合问题。GAM 估计的替代方法是使用半参数平滑函数，并通过惩罚回归样条拟合模型。关于这些模型的更多细节可见 [15]。

## 10.2.3 逻辑回归

逻辑回归是最流行的二分类方法之一，广泛应用于临床预测任务 [4, 16, 17]。它不是通过特征的线性组合直接预测输出，而是假设特征与概率的对数几率之间存在线性关系。为简化起见，让我们考虑一个包含 $N$ 个样本的二分类场景。对于某个个体 $X_i = (x_{i0}, x_{i1}, x_{i2}, ..., x_{ip})$，观测输出 $y_i$ 可标记为 0 或 1；逻辑回归的表达式为

$$log \frac{Pr(y_i = 1|X_i)}{Pr(y_i = 0|X_i)} = \sum_{l=0}^p x_{il} \beta_l = X_i \beta.$$ (10.7)

这里，$x_{i0} = 1$ 且 $\beta_0$ 为截距。考虑到在二分类中 $Pr(y_i = 1|X_i) + Pr(y_i = 0|X_i) = 1$；因此，由方程 (10.7) 可得

$$Pr(y_i = 1|X_i) = \frac{exp(X_i \beta)}{1 + exp(X_i \beta)}.$$ (10.8)

逻辑回归模型的参数估计通常通过最大化似然函数来完成。训练数据中所有 $N$ 个样本的联合条件概率为

$$Pr(y = y_1|X_1) \cdot Pr(y = y_2|X_2) \cdot ... \cdot Pr(y = y_N|X_N) = \prod_{i=1}^N Pr(y = y_i|X_i),$$ (10.9)

其中 $y_i, i = 1, 2, ..., N$ 是训练集中的实际观测标签；因此，$N$ 次观测的对数似然为

$$\mathfrak{L}(\beta) = \sum_{i=1}^N \log[Pr(y=y_i|X_i)],$$

注意，在“(0, 1) 场景”中，个体 $X_i$ 的条件概率的 logit 变换为

$$\log[Pr(y=y_i|X_i)] = \begin{cases} X_i\beta - \log[1+exp(X_i\beta)] & : y_i=1 \\ -\log[1+exp(X_i\beta)] & : y_i=0 \end{cases},$$

因此，方程 (10.10) 可重写为：

$$\mathfrak{L}(\beta) = \sum_{i=1}^N (X_i\beta - y_i \log[1+exp(X_i\beta)]).$$

通常使用牛顿-拉夫森算法来最大化此对数似然，其中系数向量根据以下公式迭代更新

$$\beta^{(t+1)} = \beta^{(t)} - \left[ \frac{\partial^2 \mathfrak{L}(\beta)}{\partial \beta \partial \beta^T} \right]^{-1} \frac{\partial \mathfrak{L}(\beta)}{\partial \beta},$$

其中

$$\frac{\partial \mathfrak{L}(\beta)}{\partial \beta} = \sum_{i=1}^N X_i(y_i - \frac{exp(X_i\beta)}{1+exp(X_i\beta)})$$

$$\frac{\partial^2 \mathfrak{L}(\beta)}{\partial \beta \partial \beta^T} = - \sum_{i=1}^N X_i X_i^T \frac{exp(X_i\beta)}{[1+exp(X_i\beta)]^2},$$

迭代始终从 $\beta=0$ 开始。已证明该算法可以保证收敛到全局最优，但可能会出现过冲。

### 10.2.3.1 多类逻辑回归

在多类逻辑回归 [18] 中，给定某个特定个体 $X_i$，其观测输出 $y_i = j$ 的概率为

$$Pr(y_i=j|X_i) = \frac{exp(X_i\beta_j)}{\sum_{k \neq j} exp(X_i\beta_k)},$$

其中 $j, k \in L$ 且 $L$ 为标签集。根据此定义，$N$ 次观测的对数似然可写为：

$$\mathfrak{L}(\beta) = \sum_{i=1}^N [(X_i\beta_j) - \log(\sum_{k \neq j} exp(X_i\beta_k))],$$

该目标函数可通过 Broyden-Fletcher-Goldfarb-Shanno (BFGS) 算法 [19] 来最小化。BFGS 是一种爬山优化技术 [20]，它通过在每一步利用梯度向量的信息迭代更新海森矩阵的近似来求解非线性优化问题 [18]。

### 10.2.3.2 多类逻辑回归

多类逻辑回归 [21, 22] 是基本逻辑回归的扩展，旨在处理多类问题。当类别之间没有预定义顺序时使用多类逻辑回归；在临床分析中，它已被用于处理一些复杂数据集，如 CT 扫描 [9]。它为不同类别学习不同的系数集，换句话说，每个特征对每个类别都有不同的系数值；此外，它还假设输出无法由任何单一类别的协变量完美估计。它可以被视为标准二类逻辑回归的简单组合。对于 C 类问题，将拟合 C-1 个二元逻辑回归；例如，如果将最后一个类别（C 类）设为参考类别，则模型将为：

$$
\begin{aligned}
\log \frac{Pr(y = 1|X_i)}{Pr(y = C|X_i)} &= X_i \beta_1 \\
\log \frac{Pr(y = 2|X_i)}{Pr(y = C|X_i)} &= X_i \beta_2 \\
&\vdots \\
\log \frac{Pr(y = C - 1|X_i)}{Pr(y = C|X_i)} &= X_i \beta_{C-1}
\end{aligned}
$$ (10.18)

注意，对于个体 $X_i$，所有 C 个类别的后验概率之和应为 1；因此，对于每个可能的结果，我们得到：

$$
\begin{aligned}
Pr(y = k|X_i) &= \frac{exp(X_i \beta_k)}{1 + \sum_{j=1}^{C-1} exp(X_i \beta_j)}, k = 1, 2, ..., C - 1 \\
Pr(y = C|X_i) &= \frac{1}{1 + \sum_{j=1}^{C-1} exp(X_i \beta_j)}
\end{aligned}
$$ (10.19)

随后，该模型可通过最大后验（MAP）来学习。关于学习过程的更多细节可见 [23]。

### 10.2.3.3 有序逻辑回归

有序逻辑回归（或称有序 logit）是逻辑回归的扩展，旨在解决有序输出预测问题。这里我们将简要介绍两种最流行的 logit 模型：比例优势逻辑回归和广义有序 logit。

**比例优势逻辑回归** 比例优势逻辑回归 [24] 基于以下基本假设提出：不同类别之间的所有差异均由不同的截距引入，而所有水平之间的回归系数相同。在 [25] 中，比例优势逻辑回归被用于元分析，以处理日益增多的疾病和病症。考虑一个 C 级有序输出示例；对于个体 $X_i$，比例优势逻辑回归可表示为：

$$
\logit[Pr(y \le j|X_i)] = log \frac{Pr(y \le j|X_i)}{1 - Pr(y \le j|X_i)} = \alpha_j - X_i \beta,
$$ (10.20)

其中 $j = 1, 2, ..., C$，且 $\alpha_1 < \alpha_2 < ... < \alpha_{C-1}$。另需注意的是，此处的系数向量 $\beta$ 是一个 $P \times 1$ 向量，其中 $P$ 为特征数量，$X_i = (x_{i1}, x_{i2}, ..., x_{iP})$。显然，这是一个高效的模型，训练过程中只需学习一组回归参数；然而，此假设过于受限，因此不适用于广泛的问题。

**广义有序 logit** 广义有序 logit（gologit）[26] 可在数学上定义为：

$$
Pr(y_i > j|X_i) = \frac{exp(X_i \beta_j)}{1 + exp(X_i \beta_j)} = g(X_i \beta_j), j = 1, 2, ..., C - 1,
$$ (10.21)

