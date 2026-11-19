
## 2.3 APPLICATION: MARKOV CHAINS

In this section, we will consider dynamic systems which can at any moment be in exactly one of a finite number of states. Perhaps a simple example might be the weather with states “sunny”, “cloudy” or “precipitating”. Suppose, in addition, that we observe this system at discrete intervals (maybe once per hour, or day, or year, etc.). We are concerned with the probabilities of changing from one of the states to another and ultimately concerned with the probability of being in any of the finite number of states in the long run.

### Definition 2.5

Suppose a system can be in exactly one of the following m states: $s_1, s_2, \dots, s_m$. The transition probability, $p_{ij}$, represents the probability of changing from state $s_j$ to state $s_i$. Set $P = [p_{ij}] \in M_{m \times m}$ which is called the transition matrix.

Note the following observations:

- For all $i$ and $j$, we have $0 \le p_{ij} \le 1$.
- The sum of the entries in any column of $P$ equals 1.
- The number $p_{ij}$ represents a conditional probability, namely, $p_{ij} = p(\text{state is now } s_i \mid \text{state was } s_j)$.

### Example 2.8

A survey is done on adults and smoking. It was found that if someone was smoking during one year, then there was a 70% chance that they would be smoking next year. If someone was not smoking during one year, there was a 10% chance they would be smoking next year.

Our system has two states,

$s_1 = \text{smoking}$, $s_2 = \text{not smoking}$.

Our discrete interval for observation is one year. The survey says that $p_{11} = 0.7$ and $p_{12} = 0.1$. The other probabilities are inferred, i.e. $p_{21} = 0.3$ and $p_{22} = 0.9$ and so we form the transition matrix

P =

| 0.7 | 0.1 |
| 0.3 | 0.9 |

What we are interested in is how the system will look in the long run, that is, after an extended amount of time what is probability of being in each of the states. In our example, we would like to know what percentage of the population will be smokers and non-smokers in the long run.

Suppose initially that 30% of our population smoke. We can represent this information in a column vector

\( X_0 = \begin{bmatrix} 0.3 \\ 0.7 \end{bmatrix} \leftarrow \begin{matrix} \text{Smokers} \\ \text{Non-smokers} \end{matrix} \).

Using the information in \( P \), let's compute what the percentages will be like next year. Of the 30% who smoke 70% will remain smokers, i.e. \( (0.7)(0.3) = 0.21 \) or 21%. Of the 70% who do not smoke 10% will become smokers, i.e. \( (0.1)(0.7) = 0.07 \) or 7%. Hence, 21% + 7% = 28% of the population will smoke on the following year, and therefore 72% will not smoke. We can represent these results as a vector.

\( X_1 = \begin{bmatrix} 0.28 \\ 0.72 \end{bmatrix} \leftarrow \begin{matrix} \text{Smokers} \\ \text{Non-smokers} \end{matrix} \).

Notice that we can use matrix multiplication to obtain \( X_1 \):

\( X_1 = \begin{bmatrix} 0.28 \\ 0.72 \end{bmatrix} = \begin{bmatrix} 0.7 & 0.1 \\ 0.3 & 0.9 \end{bmatrix} \begin{bmatrix} 0.3 \\ 0.7 \end{bmatrix} = PX_0 \).

This is certainly true for the successive observations as well.

\( X_2 = PX_1 = \begin{bmatrix} 0.7 & 0.1 \\ 0.3 & 0.9 \end{bmatrix} \begin{bmatrix} 0.28 \\ 0.72 \end{bmatrix} = \begin{bmatrix} 0.268 \\ 0.732 \end{bmatrix} \).

\( X_3 = PX_2 = \begin{bmatrix} 0.2608 \\ 0.7392 \end{bmatrix} \, , \, X_4 = PX_3 = \begin{bmatrix} 0.2565 \\ 0.7435 \end{bmatrix} \, , \, X_5 = PX_4 = \begin{bmatrix} 0.2539 \\ 0.7461 \end{bmatrix} \, , \, etc. \)

Thus, the question is whether or not these vectors tend towards a fixed vector. Before we get ahead of ourselves let's formalize what we have defined and observed thus far.

### Definition 2.6

- The column vector \( X_n = \begin{bmatrix} a_{1n} \\ a_{2n} \\ \vdots \\ a_{mn} \end{bmatrix} \) is called the \( n \)-th state vector if for \( 1 \le i \le m, a_{in} \) is the probability of being in state \( i \) after \( n \) discrete intervals of observation of the system.
- A steady state vector, \( X_\infty \), for a system with state vectors \( X_1, X_2, \dots \) is defined as

  \( X_\infty = \lim_{n \to \infty} X_n, \)

  when the limit exists. We will forego the formal definition of a limit and simply say that the limiting steady state vector is a constant vector which the state vectors are tending towards.
- Any vector \( v \in \mathbb{R}^m \) is called a probability vector if its entries are non-negative and sum up to 1 (thus \( X_n \) and \( X_\infty \) are particular probability vectors).

### Theorem 2.4

Given a system with transition matrix \( P \) and state vectors \( X_n \),

- \( X_n = P X_{n-1} \)
- \( X_n = P^n X_0 \).

### Proof 2.4

Part i is evident and part ii is proved by induction (and left as an easy exercise).

We would like to focus on systems where the state vectors are tending towards a fixed steady state vector. Our hope is to find certain transition matrices which guarantee a steady state vector. As we shall see below, our hopes are fulfilled and furthermore, we present a simple method for computing the steady state vector. The following matrices are the ones we consider:

### Definition 2.7

A transition matrix \( P \) is regular if for some positive integer \( k \), \( P^k \) has no zero entries.

### Example 2.9

In the previous example on smoking, certainly \( P \) is regular since \( P^1 \) has no zero entries.

### Example 2.10

The following transition matrix is regular:

\[ P = \begin{bmatrix} 0 & 1/2 & 1/2 & 1/3 \\ 1/3 & 0 & 0 & 1/3 \\ 1/3 & 0 & 0 & 1/3 \\ 1/3 & 1/2 & 1/2 & 0 \end{bmatrix} . \]

Indeed,

\[ P^2 = \begin{bmatrix} 4/9 & 1/6 & 1/6 & 1/3 \\ 1/9 & 1/3 & 1/3 & 1/9 \\ 1/9 & 1/3 & 1/3 & 1/9 \\ 1/3 & 1/6 & 1/6 & 4/9 \end{bmatrix} , \]

which has no zero entries.

We shall see other examples below, but first we require the foundational result, namely that a regular transition matrix guarantees a steady state vector. The proof is somewhat technical and requires a basic knowledge of real analysis and limits. For this reason we delegate the proof to an appendix at the back of the text and simply state the result here.

### Theorem 2.5

If $P$ is a regular transition matrix, then $P^n$ converges to a matrix $Q$ as $n \to \infty$ and has the following properties:

- The columns of $Q$ are identical probability vectors.
- Each entry of $Q$ is positive.

Let's see why this theorem guarantees a steady state vector for the system.

### Corollary 2.2

Let $P$ and $Q$ be as in Theorem 2.5 and set $Q = [q \ q \ \cdots \ q]$ with its identical columns. Then the following hold:

- For any probability vector $X$, we have $QX = q$.
- $X_\infty = q$.

### Proof 2.5

For any probability vector $X = \begin{bmatrix} a_1 \\ \vdots \\ a_m \end{bmatrix}$, by Lemma 1.2,

$QX = a_1q + \cdots + a_mq = (a_1 + \cdots + a_m)q = 1q = q.$

Therefore, by Lemma 2.4,

$X_\infty = \lim_{n \to \infty} X_n = \lim_{n \to \infty} P^n X_0 = QX_0 = q.$

Notice that Corollary 2.2 proves something stronger than just the existence of a steady state vector. By observing the proof, we see that we have shown that regardless of how the system is initially started it will always tends towards the same steady state vector.

Now we give a simple method for finding the steady state vector in the case when we know it exists (as in the case of a regular transition matrix).

### Theorem 2.6

If $P$ is a transition matrix which has a steady state vector, then that steady state vector is the unique (probability vector) solution to $PX = X$ or equivalently, the system $(I - P)X = 0$.

### Proof 2.6

Notice that

$X_\infty = \lim_{n \to \infty} X_n = \lim_{n \to \infty} P X_{n-1} = P \lim_{n \to \infty} X_{n-1} = P X_\infty.$

Therefore, $P X_\infty = X_\infty$ or $(I-P)X_\infty = 0$, and so $X_\infty$ is a solution to $(I-P)X = 0$. Now suppose that we have another probability vector $Y$ which is a solution to $(I-P)X = 0$. Then $PY = Y$ and certainly $P^nY = Y$ for all $n = 1, 2, 3, \dots$. But then by Theorem 2.2,

$Y = \lim_{n \to \infty} P^n Y = QY = q = X_\infty.$

### Example 2.11

Let's revisit our earlier example on smoking adults in which we found the (regular) transition matrix to be $\begin{bmatrix} 0.7 & 0.1 \\ 0.3 & 0.9 \end{bmatrix}$. Then

$I - P = \begin{bmatrix} 0.3 & -0.1 \\ -0.3 & 0.1 \end{bmatrix}$ which reduces to $\begin{bmatrix} 1 & -(1/3) \\ 0 & 0 \end{bmatrix}$. 

Hence, the solution set is $\left\{ \begin{bmatrix} (1/3)b \\ b \end{bmatrix} : b \in \mathbb{R} \right\}$. The unique probability vector solution has the property that $(1/3)b + b = 1$ and so $b = 3/4$. Hence, $X_\infty = \begin{bmatrix} 1/4 \\ 3/4 \end{bmatrix}$. Therefore, in the long run, 25% of the population will be smokers. Of course, we can simply add the equation $a + b = 1$ to the system $(I - P)X = 0$ to immediately get this final result.

### Example 2.12

Consider a particle moving along the graph below:

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_60_0.png)

Suppose it travels from one vertex of the graph to another and observations are made after each transition is completed. In addition, assume that the particle has an equal probability of traveling to any of the other vertices (and must transition). We wish to know in the long run what are the chances the particle will be at each
