the runtime cost is determined by:

```
T(n) = \begin{cases} \n1 & \text{if } n \le 1, \\ \nT(n-1) + cn & \text{if } n > 1, \\ \n\end{cases}
```

which is a quadratic function (i.e., \(T(n) \in \Theta(n^2)\)). This situation corresponds to the worst case scenario for the algorithm.

# 5.6 BISECTION ALGORITHM FOR ROOT FINDING

Consider a continuous real-valued function \(f(x)\) defined over some interval \([a, b]\). The bisection algorithm (also known as the interval halving, binary search, or dichotomy method) is a strategy for finding an approximation \(\hat{z}\) to a root of \(f(x)\) in the \((a, b)\) interval. Recall that a root, or zero, of \(f(x)\) is a value \(r\) for which \(f(r) = 0\).

The inputs to the problem are the extremes of the interval \(a\) and \(b\), where \(a \le b\), the function \(f\), and a small value \(\epsilon > 0\) that determines the accuracy of the approximation. In particular, the output of the function \(\hat{z}\) will satisfy \(|\hat{z} - r| \le \epsilon\). Thus, the smaller \(\epsilon\) is, the better the approximation will be. In addition, another precondition over the inputs is that \(f(a)\) and \(f(b)\) must have opposite signs. This guarantees that there will exist a root inside the interval \((a, b)\). Lastly, the approximation \(\hat{z}\) is defined as the midpoint between \(a\) and \(b\). In other words, \(\hat{z} = (a + b)/2\).

The method works by progressively dividing the interval by two where the root must exist. Figure 5.9 illustrates a few steps of the process. In the initial setting the root is located to the left of the approximation (\(r < \hat{z}\)). Therefore, in the next step \(b\) is updated to \(\hat{z}\), which halves the interval. Similarly, at step 1, \(\hat{z} < r\), and \(a\) is assigned to the value of \(\hat{z}\) in the following step. This procedure is applied repeatedly until the interval is small enough, guaranteeing that \(\hat{z}\) meets the required accuracy.

The size of the problem depends on the length of the interval \([a, b]\), and the base case occurs when \(b - a \le 2\epsilon\), where the method returns \(\hat{z} = (a + b)/2\). Observe that this condition guarantees \(|\hat{z} - r| \le \epsilon\), as illustrated in Figure 5.10. In particular, if \(\hat{z}\) is the midpoint of the interval \([a, b]\), then the distance between \(\hat{z}\) and \(r\) cannot be greater than \(\epsilon\). In addition, the method can also return \(\hat{z}\) trivially if \(f(z) = 0\) (or if \(f(\hat{z})\) is sufficiently small).

The decomposition of the problem involves dividing its size by two. This is accomplished by replacing one of the extremes of the interval \([a, b]\) by its midpoint \(\hat{z}\). Since the signs of the new extremes must be