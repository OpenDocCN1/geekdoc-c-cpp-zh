position \(x_0\), the search direction \(\Delta x\), and as output arguments references to the doubles \(\underline{\lambda}\) and \(\overline{\lambda}\), i.e. `xset_bounds` calculates \(\underline{\lambda}\) and \(\overline{\lambda}\) given \(x_0\) and \(\Delta x\). If the function pointer is NULL (the default), no bounds are imposed on \(\lambda\).31

# 2.6 The term structure of interest rates

# 2.6.1 Fixed income terminology

The basic unifying concept of the terminology to be introduced in this section is the zero coupon bond, “zero bond” for short.

**Definition 2.1** The zero coupon bond price \(B(t, T)\) is the value at time\(^{32} t\) of a security paying 1 monetary unit at time \(T\). \(T\) is called the maturity of the zero coupon bond; \(T - t\) is the time to maturity.

\(B(t, T)\) can also be interpreted as a *discount factor*, i.e. the factor with which sure payoffs at time \(T\) must be multiplied in order to calculate their time \(t\) present value. While zero bonds are in general fictitious, meaning that there rarely exist liquid markets for these securities, they are the basic building blocks in terms of which the rest of the fixed income vocabulary may be unambiguously defined. Operating under the standing assumption that securities with the same future payoffs must have the same present value (law of one price), zero bonds can be seen as a canonical vector basis of the space of assets with deterministic payoffs. A coupon bond, for example, can be represented as the sum (or portfolio) of zero bonds:

**Definition 2.2** A coupon bond \(V(t, \mathbb{T}, k)\), pays \(k\) at each coupon date \(T_i \in \mathbb{T}, 1 \le i < n\), and pays \(1 + k\) at the bond maturity \(T_n\). The set \(\mathbb{T} = \{T_0, T_1, \dots, T_n\}\), with \(T_i > T_{i-1}\) for all \(0 \le i \le n\), is called the tenor structure of the coupon bond.

Defining further \(\eta(t)\) as the index of the next date in the tenor structure, i.e.

```
\(\eta(t) = \min\{0 < i \le n | t < T_i\},\) (2.992)
```

the value \(V(t, \mathbb{T}, k)\) at time \(t\) of the coupon bond can be calculated by taking the present value for each payment separately; thus the price of the coupon bond can be written as

```
\(V(t, \mathbb{T}, k) = B(t, T_n) + k \sum_{i=\eta(t)}^n B(t, T_i).\) (2.93)
```