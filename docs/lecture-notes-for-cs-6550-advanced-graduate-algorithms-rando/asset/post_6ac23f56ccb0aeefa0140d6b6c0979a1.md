
For an integer \( p > 0 \), let \(\text{zeros}(p)\) denote the number of zeros that the binary representation of \( p \) ends with. Formally,

\(\text{zeros}(p) = \max\{i : 2^i \text{ divides } p\}.\)

Our algorithm's key ingredient is a 2-universal hash family, a very important concept that will come up repeatedly. If you are unfamiliar with the concept, working through Exercises 2-1 and 2-2 is strongly recommended. Once we have this key ingredient, our algorithm is very simple.

```
Algorithm 3 The tidemark algorithm for the number of distinct elements
Initialize:
1: Choose a random hash function \( h: [n] \to [n] \) from a 2-universal family
2: \( z \leftarrow 0 \)
Process (token \( j \)):
3: if \(\text{zeros}(h(j)) > z\) then \( z \leftarrow \text{zeros}(h(j)) \)
Output: \( 2^{z+\frac{1}{2}} \)
```

The basic intuition here is that we expect 1 out of the \( d \) distinct tokens to hit \(\text{zeros}(h(j)) \ge \log d\), and we don't expect any tokens to hit \(\text{zeros}(h(j)) \gg \log d\). Thus, the maximum value of \(\text{zeros}(h(j))\) over the stream—which is what we maintain in \( z \)—should give us a good approximation to \( \log d \). We now analyze this.

## 2.3 The Quality of the Algorithm's Estimate

Formally, for each \( j \in [n] \) and each integer \( r \ge 0 \), let \( X_{r,j} \) be an indicator random variable for the event "\(\text{zeros}(h(j)) \ge r\)," and let \( Y_r = \sum_{j:j>0} X_{r,j} \). Let \( T \) denote the value of \( z \) when the algorithm finishes processing the stream. Clearly,

\( Y_r > 0 \iff T \ge r. \) (2.1)

We can restate the above fact as follows (this will be useful later):

\( Y_r = 0 \iff T \le r - 1. \) (2.2)

Since \( h(j) \) is uniformly distributed over the \((\log n)\)-bit strings, we have

\(\mathbb{E}X_{r,j} = \mathbb{P}\{\text{zeros}(h(j)) \ge r\} = \mathbb{P}\{2^r \text{ divides } h(j)\} = \frac{1}{2^r}.\)

We now estimate the expectation and variance of \( Y_r \) as follows. The first step of Eq. (2.3) below uses the pairwise independence of the random variables \(\{X_{r,j}\}_{j \in [n]}\), which follows from the 2-universality of the hash family from which \( h \) is drawn.

\(\mathbb{E}Y_r = \sum_{j:j>0} \mathbb{E}X_{r,j} = \frac{d}{2^r}.\)
\(\text{Var}Y_r = \sum_{j:j>0} \text{Var}X_{r,j} \le \sum_{j:j>0} \mathbb{E}(X_{r,j}^2) = \sum_{j:j>0} \mathbb{E}X_{r,j} = \frac{d}{2^r}.\) (2.3)

Thus, using Markov's and Chebyshev's inequalities respectively, we have

\(\mathbb{P}\{Y_r > 0\} = \mathbb{P}\{Y_r \ge 1\} \le \frac{\mathbb{E}Y_r}{1} = \frac{d}{2^r}. \text{ and } \) (2.4)
\(\mathbb{P}\{Y_r = 0\} \le \mathbb{P}\{|Y_r - \mathbb{E}Y_r| \ge d/2^r\} \le \frac{\text{Var}Y_r}{(d/2^r)^2} \le \frac{2^r}{d}.\) (2.5)

Let $\hat{d}$ be the estimate of $d$ that the algorithm outputs. Then $\hat{d} = 2^{T+\frac{1}{2}}$. Let $a$ be the smallest integer such that $2^{a+\frac{1}{2}} \ge 3d$. Using eqs. (2.1) and (2.4), we have

$$\mathbb{P} \left\{ \hat{d} \ge 3d \right\} = \mathbb{P} \{ T \ge a \} = \mathbb{P} \{ Y_a > 0 \} \le \frac{d}{2^a} \le \frac{\sqrt{2}}{3}.$$ (2.6)

Similarly, let $b$ be the largest integer such that $2^{b+\frac{1}{2}} \le d/3$. Using Eqs. (2.2) and (2.5), we have

$$\mathbb{P} \left\{ \hat{d} \le d/3 \right\} = \mathbb{P} \{ T \le b \} = \mathbb{P} \{ Y_{b+1} = 0 \} \le \frac{2^{b+1}}{d} \le \frac{\sqrt{2}}{3}.$$ (2.7)

These guarantees are weak in two ways. Firstly, the estimate $\hat{d}$ is only of the “same order of magnitude” as $d$, and is not an arbitrarily good approximation. Secondly, these failure probabilities in eqs. (2.6) and (2.7) are only bounded by the rather large $\sqrt{2}/3 \approx 47\%$. Of course, we could make the probabilities smaller by replacing the constant “3” above with a larger constant. But a better idea, that does not further degrade the quality of the estimate $\hat{d}$, is to use a standard “median trick” which will come up again and again.

## 2.4 The Median Trick

Imagine running $k$ copies of this algorithm in parallel, using mutually independent random hash functions, and outputting the median of the $k$ answers. If this median exceeds $3d$, then at least $k/2$ of the individual answers must exceed $3d$, whereas we only expect $k/3$ of them to exceed $3d$. By a standard Chernoff bound, this event has probability $2^{-\Omega(k)}$. Similarly, the probability that the median is below $d/3$ is also $2^{-\Omega(k)}$.

Choosing $k = O(\log(1/\delta))$, we can make the sum of these two probabilities work out to at most $\delta$. This gives us an $(O(1), \delta)\)-estimate for $d$. Later, we shall give a different algorithm that will provide an \((\epsilon, \delta)\)-estimate with \(\epsilon \to 0\).

The original algorithm requires \(O(\log n)\) bits to store (and compute) a suitable hash function, and \(O(\log \log n)\) more bits to store \(z\). Therefore, the space used by this final algorithm is \(O(\log(1/\delta) \cdot \log n)\). When we reattack this problem with a new algorithm, we will also improve this space bound.

## Exercises

These exercises are designed to get you familiar with the very important concept of a 2-universal hash family, as well as give you constructive examples of such families.

Let \(X\) and \(Y\) be finite sets and let \(Y^X\) denote the set of all functions from \(X\) to \(Y\). We will think of these functions as “hash functions.” [The term “hash function” has no formal meaning; strictly speaking, one should say “family of hash functions” or “hash family” as we do here.] A family \(\mathscr{H} \subseteq Y^X\) is said to be 2-universal if the following property holds, with \(h \in_R \mathscr{H}\) picked uniformly at random:

$$\forall x, x' \in X \forall y, y' \in Y \left( x \neq x' \to \mathbb{P}_h \{ h(x) = y \land h(x') = y' \} = \frac{1}{|Y|^2} \right).$$

We shall give two examples of 2-universal hash families from the set \(X = \{0, 1\}^n\) to the set \(Y = \{0, 1\}^k\) (with \(k \le n\)).

### 2.1

Treat the elements of \(X\) and \(Y\) as column vectors with 0/1 entries. For a matrix \(A \in \{0, 1\}^{k \times n}\) and vector \(b \in \{0, 1\}^k\), define the function \(h_{A,b} : X \to Y\) by \(h_{A,b}(x) = Ax + b\), where all additions and multiplications are performed mod 2.

Prove that the family of functions \(\mathscr{H} = \{ h_{A,b} : A \in \{0, 1\}^{k \times n}, b \in \{0, 1\}^k \}\) is 2-universal.

### 2.2

Identify X with the finite field \(\mathbb{F}_{2^w}\) using an arbitrary bijection—truly arbitrary: e.g., the bijection need not map the string \(0^w\) to the zero element of \(\mathbb{F}_{2^w}\). For elements \(a, b \in X\), define the function \(g_{a,b} : X \rightarrow Y\) as follows:

```
g_{a,b}(x) = rightmost k bits of f_{a,b}(x), where
f_{a,b}(x) = ax + b, with addition and multiplication performed in F_{2^w}.
```

Prove that the family of functions \(\mathcal{G} = \{g_{a,b} : a, b \in \mathbb{F}_{2^w}\}\) is 2-universal. Is the family \(\mathcal{G}\) better or worse than \(\mathcal{H}\) in any sense? Why?

## Unit 3

## A Better Estimate for Distinct Elements

### 3.1 The Problem

We revisit the DISTINCT-ELEMENTS problem from Unit 2, giving a better solution, in terms of both approximation guarantee and space usage. We also seek good time complexity. Thus, we are again in the vanilla streaming model. We have a stream \(\sigma = (a_1, a_2, a_3, \dots, a_m)\), with each \(a_i \in [n]\), and this implicitly defines a frequency vector \(f = (f_1, \dots, f_n)\). Let \(d = |\{j : f_j > 0\}|\) be the number of distinct elements that appear in \(\sigma\). We want an \((\epsilon, \delta)\)-approximation (as in Definition 0.2.1) to \(d\).

### 3.2 The BJKST Algorithm

In this section we present the algorithm dubbed BJKST, after the names of the authors: Bar-Yossef, Jayram, Kumar, Sivakumar and Trevisan [BIK$^+$02]. The original paper in which this algorithm is presented actually gives three algorithms, the third (and, in a sense, "best") of which we are presenting. The "zeros" notation below is the same as in Section 2.2. The values \(b\) and \(c\) are universal constants that will be determined later, based on the desired guarantees on the algorithm's estimate.

```
Algorithm 4 The BJKST algorithm for DISTINCT-ELEMENTS
Initialize:
1: Choose a random hash function \(h : [n] \rightarrow [n]\) from a 2-universal family
2: Choose a random hash function \(g : [n] \rightarrow [b\epsilon^{-4} \log^2 n]\) from a 2-universal family
3: \(z \leftarrow 0\)
4: \(B \leftarrow \varnothing\)
Process (token j):
5: if zeros(h(j)) \(\ge z\) then
6: \(B \leftarrow B \cup \{(g(j), zeros(h(j)))\}\)
7: while \(|B| \ge c/\epsilon^2\) do
8: \(z \leftarrow z + 1\)
9: shrink B by removing all \((\alpha, \beta)\) with \(\beta < z\)
Output: \(|B|2^z\)
```

Intuitively, this algorithm is a refined version of the tidemark algorithm from Section 2.2. This time, rather than simply tracking the maximum value of zeros(h(j)) in the stream, we try to determine the size of the bucket B consisting
