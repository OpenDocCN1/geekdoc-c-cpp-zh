

利用与具有变换效用或等待成本函数的社会优化问题的等价性。

## 3.4.1 随时间变化的通行费算法：社会最优性

考虑带有

```
\(\delta(t) = \lambda(t)G'(\lambda(t)) .\) (3.33)
```

的微分方程（3.32）。

即，

```
\(\frac{d}{dt}\lambda(t) = \omega \left( U'(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t))] \right) .\) (3.34)
```

在此情况下，通行费 \(\delta(t)\) 等于时刻 t 系统中流量的外部效应，因此时刻 t 的全价等于等待的边际成本。结果，微分方程右边与边际效用与等待边际成本之差成正比。在对应于该微分方程的动态系统的（正）稳态点处，该差值等于零，这正是（正）社会最优到达率的必要且充分条件。因此，我们可以合理地推测，该动态系统将收敛到社会最优到达率。

要正式证明此结果，令 \(\mathcal{U}(\lambda) := U(\lambda) - \lambda G'(\lambda)\)，即当到达率等于 \(\lambda\) 时的单位时间净效用。我们有

```
\(\mathcal{U}'(\lambda) = U'(\lambda) - [G(\lambda) + \lambda G'(\lambda)] .\) (3.35)
```

考虑 \(\mathcal{U}(\lambda(t))\)，其中 \(\lambda(t)\) 满足微分方程（3.32），且 \(\delta(t)\) 由（3.33）给出。由（3.35）、（3.32）和（3.33）可得

```
\(\frac{d}{dt}\mathcal{U}(\lambda(t)) = \mathcal{U}'(\lambda(t)) \cdot \frac{d}{dt}\lambda(t) = \omega \left( U'(\lambda(t)) - [G(\lambda(t)) + \lambda G'(\lambda(t))] \right)^2 ,\)
```

由此可知，除非最后一行括号内的量等于零，即除非 \(\lambda(t)\) 是一阶条件的解，否则 \(\mathcal{U}(\lambda(t))\) 随时间严格递增。因此，该算法收敛（伴随严格递增的总效用）到一阶条件的唯一解，如前所述，该解即为社会最优到达率（也是在收取社会最优通行费时个体优化客户的纳什均衡）。

该算法的实际实现要求系统运营商能够了解足够多的客户等待成本函数，以便对外部效应做出合理的近似。

有关该算法扩展到多类排队网络的内容，请参见第 8 章。

## 3.4.2 固定通行费算法：个体最优性

考虑由微分方程（3.32）控制的动态系统，但现在假设对每个进入客户收取的通行费是一个固定量 \(\delta\)。微分方程现在为

\(\frac{d}{dt}\lambda(t) = \omega(U'(\lambda(t)) - [G(\lambda(t)) + \delta]) \quad (3.36)\)

如前所述，该系统的一个稳态点 \(\lambda\)（满足（3.30）、（3.31））是在对进入客户收取通行费 \(\delta\) 时个体优化客户的纳什均衡。事实上，它是与通行费 \(\delta\) 对应的唯一纳什均衡，且动态算法（3.36）全局收敛到该均衡。

为证明后两个断言，定义一个新的净效用函数 \(\hat{U}\)，如下：

\(\hat{U}(\lambda) := U(\lambda) - \int_0^\lambda (G(v) + \delta) dv.\)

在我们的假设下，很容易看出 \(\hat{U}(\lambda)\) 在 \(\lambda\) 中是凹的。（事实上，等待成本函数 \(G(\lambda)\) 不必是凸的，只需是非递减的。）因此，\(\hat{U}(\lambda)\) 具有一个唯一的全局最大值，即 \(KKT\) 条件的唯一解。但在此情况下，\(KKT\) 条件等价于上述纳什均衡条件。

新的净效用函数 \(\hat{U}(\cdot)\) 是由微分方程（3.36）控制的动态系统的 Lyapunov 函数，可通过以下论证看出。考虑 \(\hat{U}(\lambda(t))\)，其中 \(\lambda(t)\) 满足微分方程（3.36）。我们有

\(\frac{d}{dt}\hat{U}(\lambda(t)) = U'(\lambda(t)) \cdot \frac{d}{dt}\lambda(t)\)
\(= \omega(U'(\lambda(t)) - [G(\lambda(t)) + \delta])^2\)

由此可知，除非最后一行括号内的量等于零，即除非 \(\lambda(t)\) 是一阶条件的解，否则 \(\hat{U}(\lambda(t))\) 随时间严格递增。因此，该算法收敛（伴随严格递增的总效用）到一阶条件的唯一解，如前所述，该解是在收取固定通行费 \(\delta\) 时个体优化客户的纳什均衡。

我们还表明，算法收敛到的稳态点最大化了总变换效用 \(\hat{U}(\lambda)\)。但该目标函数没有明显的经济解释。

当然，如果在每个资源上将固定通行费设置为问题（\(P\)）全局最优流量分配时该资源上的外部效应，那么算法全局收敛到的纳什均衡将是全局最优流量分配。但实现该算法版本要求系统管理者知道全局最优流量分配及其相关外部效应。在许多（如果不是大多数）应用中，这可能是一个不现实的假设。相比之下，基于系统*当前使用*相关外部效应的随时间变化通行费算法可以在无需预先知道最优解的情况下实现。

## 3.4.3 随时间变化的通行费算法：设施最优性

考虑带有

\(\delta(t) = \lambda(t)G'(\lambda(t)) - \lambda(t)U''(\lambda(t)) . \quad (3.37)\)

的微分方程（3.32）。

将 \(\delta(t)\) 代入（3.32）得到微分方程

\(\frac{d}{dt}\lambda(t) = \omega(U'(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t)) - \lambda(t)U''(\lambda(t))]) . \quad (3.38)\)

在该系统的正稳态点 \(\lambda > 0\) 处，我们有

\(U'(\lambda) + \lambda U''(\lambda) - [G(\lambda) + \lambda G'(\lambda)] = 0 , \quad (3.39)\)

这是 \(\lambda > 0\) 为设施最优到达率的必要 KKT 条件（参见第 2 章中的方程（2.12））。为证明由微分方程（3.38）定义的动态算法收敛到这样的稳态点，我们将再次利用第 2 章备注 3 中指出的设施优化问题与具有修改效用函数 \(\tilde{U}(\lambda) := \lambda U'(\lambda)\) 的社会优化问题之间的等价性。对于这个变换后的社会优化问题，相关的动态算法由微分方程控制

\(\frac{d}{dt}\lambda(t) = \omega\left(\tilde{U}'(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t))]\right) , \quad (3.40)\)

这与微分方程（3.38）等价。定义一个新的净效用函数 \(\tilde{U}_\lambda\)，如下：

\(\tilde{U}(\lambda) := \tilde{U}(\lambda) - \lambda G(\lambda) .\)

注意

\(\tilde{U}'(\lambda) = \tilde{U}'(\lambda) - G(\lambda) + \lambda G'(\lambda)\)
\(= U'(\lambda) + \lambda U''(\lambda) - G(\lambda) + \lambda G'(\lambda) . \quad (3.41)\)

函数 \(\tilde{U}(\cdot)\) 是由微分方程（3.40）控制的动态系统的 Lyapunov 函数，可通过以下论证看出。考虑 \(\tilde{U}(\lambda(t))\)，其中 \(\lambda(t)\) 满足微分方程（3.38）。我们有

\(\frac{d}{dt}\tilde{U}(\lambda(t)) = \tilde{U}'(\lambda(t)) \cdot \frac{d}{dt}\lambda(t)\)
\(= \omega(U'(\lambda(t)) + \lambda(t)U''(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t))])^2 ,\)

由此可知，除非最后一行括号内的量等于零，即除非 \(\lambda(t)\) 是设施最优到达率必要条件（3.39）的解，否则 \(\tilde{U}(\lambda(t))\) 随时间严格递增。因此，该算法收敛（伴随严格递增的总效用）到（3.39）的一个解（如前所述，该解是在收取通行费 \(\delta = \lambda G'(\lambda) - \lambda U''(\lambda)\) 时个体优化客户的纳什均衡）。然而，由于修改后的效用函数 \(\tilde{U}(\lambda)\) 不必是凹的（如我们所观察到的），算法收敛到的（3.39）的解不一定是设施优化问题的全局最优解。

