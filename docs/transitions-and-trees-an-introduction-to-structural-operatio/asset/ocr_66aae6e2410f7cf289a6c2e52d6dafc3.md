that \((\Sigma^*, \sqsubseteq)\) is a partially ordered set. The ordering relation given here is often called the *prefix ordering*, since \(u \sqsubseteq v\) if and only if \(u\) is a prefix of \(v\).

# **Problem 15.8** Prove that \((\Sigma^*, \sqsubseteq)\) as defined in Example 15.7 is a partially ordered set. Is it also a totally ordered set?

# Increasing sequences and limits

In our setting, a limit is a *least upper bound* of an increasing sequence.

**Definition 15.9** Let \((D, \sqsubseteq)\) be a partially ordered set. An *increasing sequence* in \(D\) is a subset of points \(Y \subseteq D\), where \(Y = \{y_1, y_2, y_3 \dots \}\) and where we have for all \(i \ge 1\) that \(y_i \sqsubseteq y_{i+1}\).

In the literature on partially ordered sets, an increasing sequence is often called a *chain*.

**Definition 15.10** Let \((D, \sqsubseteq)\) be a partially ordered set and let \(Y \subseteq D\) be any set of points. The point \(x\) is called an *upper bound* of \(Y\) if we have for all \(y \in Y\) that \(y \sqsubseteq x\).

**Definition 15.11** (Limit) Let \(Y\) be an increasing sequence in \((D, \sqsubseteq)\). The point \(x \in D\) is called a *limit* of \(Y\) if the following conditions are satisfied:

+   1. \(x\) is an upper bound of \(Y\)
+   2. For every upper bound \(z\) of \(Y\) we have \(x \sqsubseteq z\).

We denote the limit of \(Y\) in \(D\), if it exists, by \(\lim Y\) or \(\lim_{y \in Y} y\).

**Example 15.12** Let \((\mathbb{N}, \le)\) be the set of natural numbers under the usual ordering. Then 42 is an upper bound of the set \(\{9, 17, 23, 38\}\).

Note that the limit of an increasing sequence is unique. Suppose that \(x_1\) and \(x_2\) are both limits of \(Y\), then it follows from the second condition of Definition 15.11 that \(x_1 \sqsubseteq x_2\), since \(x_1\) is a limit, and that \(x_2 \sqsubseteq x_1\), since \(x_2\) is a limit. But then, since a partial order is antisymmetric, we have that \(x_1 = x_2\).

**A moment's thought 15.13** What is the least upper bound of the set in the above example?

**Example 15.14** Consider again \((\mathbb{R}, \le)\) and let \(Y\) be the set of natural numbers, that is, \(Y = \{1, 2, 3, 4, \dots \}\). Then \(Y\) has no upper bound, so \(\lim Y\) is not defined.

**Example 15.15** Let \(\mathbb{Q}\) be the set of rational numbers and consider the increasing sequence
\(Y = \{x_i | x_i \text{ is the number whose decimals are the first } i \text{ decimals of } \pi, i \ge 0 \}\).