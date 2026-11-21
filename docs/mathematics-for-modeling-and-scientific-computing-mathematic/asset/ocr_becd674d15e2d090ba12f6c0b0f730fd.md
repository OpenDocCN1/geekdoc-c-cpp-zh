# 1.2.5.1. Discrete time model

We begin by considering discrete times. The population's evolution between two instants, k and k + 1, is defined by the linear relation

```
$X^{(k+1)} = L X^{(k)}$
```

where $X^{(k)} = (x_1^{(k)}, \dots, x_n^{(k)})$ is the vector describing the population distribution in age classes at instant $k \in \mathbb{N}$. Even if it is not quite accurate from a biological point of view, we can begin by studying the scalar case involving only a single class. In this case, the sequence $x^{(k)}$ is a simple geometric sequence

```
$x^{(k)} = (t+f)x^{(k-1)} = \dots = (t+f)^k x^{(0)}$
```

and the asymptotic behavior depends on the ratio

```
$$\lim_{k \to \infty} x^{(k)} = \begin{cases} x^{(0)} & \text{if } t+f=1, \\ 0 & \text{if } t+f<1, \\ +\infty & \text{if } t+f>1. \end{cases}$$
```

In other words, the dynamic is governed by the number $R = \frac{f}{1-t}$, with $f > 0$ and $0 \le t < 1$, which we describe in the form of a series

```
$R = \sum_{k=0}^{\infty} t^k = f + ft + ft^2 + ft^3 + \dots$
```

where $t$ is the probability of passing from age k to age k + 1, in particular from age 1 to age 2, $t^2$ is the probability of surviving until age 2, $t^3$ is the probability of surviving up to age 3, etc. We multiply these numbers by f, the probable number of babies per individuals of a given age. Therefore, R is interpreted as the number of babies per individual over an entire lifetime. In the vector case, the population's asymptotic behavior, on a long time scale, can be deduced from the spectral properties of the matrix L. More specifically, we will use the Perron-Frobenius theorem [FRO 12, PER 07], which, as we will see, has several versions with somewhat different conclusions.

# THEOREM 1.13 (Perron-Froebenius Theorem).- Let $A \in M_n(\mathbb{R})$ be a matrix with strictly positive coefficients $a_{k,j}$. Then,

+   i) the spectral radius $\rho := \sup \{|\lambda|, \text{where } \lambda \in \mathbb{C} \text{ is an eigenvalue of } A\}$ is a simple eigenvalue of A;

+   ii) there exists an eigenvector v of A associated with the eigenvalue $\rho$ whose components are strictly positive;