
## Coupling:

For an ergodic MC with transition matrix P,

state space \(\Omega\) & stationary distribution \(\Pi\),

a coupling is a joint evolution \((X_t, Y_t) \to (X_{t+1}, Y_{t+1})\)

where

\(Pr(X_{t+1}=j | X_t=i, Y_t=k) = P(i,j)\)
\(Pr(Y_{t+1}=l | X_t=i, Y_t=k) = P(k,l)\)

## Glauber Dynamics for colorings:

\(\Omega = \text{all proper vertex } k\text{-colorings of } G=(V,E)\)

From \(X_t \in \Omega\),

- Choose random \(v \in V\) & \(c \in \{1, \dots, k\}\).
- For \(w \neq v\), \(X_{t+1}(w) = X_t(w)\)
- If \(c \notin X_t(N(v))\) then \(X_{t+1}(v) = c\)
- else \(X_{t+1}(v) = X_t(v)\).

## Identity coupling:

- Choose same \(v \in V\) & \(c\) for both chains.

## Alternative view:

- Choose \(v \in V\) & \(r \in [0,1]\).
- For \(i \in \{1, \dots, k-1\}\), if \(r \in [(i-1)/k, i/k)\) then set \(c=i\)

Hence, can view this coupling as a function

\(f: \Omega \times [0,1] \to \Omega\)

Need that for \(r \in [0,1]\), for all \(x,y \in \Omega\),

\(Pr(f(x,r)=y) = P(x,y)\).

So the random seed \(r\) defines the evolution for all states

Hence, this is a global coupling.

## Another example:

for input graph \(G=(V,E)\),

let \(\Omega\)= all independent sets of \(G\).

## Glauber dynamics :

From \(X_t \in \Omega\),

- Choose \(v \in V\).
- Let \(X' = \begin{cases} X \cup \{v\} & \text{w.p. } 1/2 \\ X \setminus \{v\} & \text{w.p. } 1/2 \end{cases}\)
- If \(X' \in \Omega\) then \(X_{t+1} = X'\) else \(X_{t+1} = X_t\)

Note, it's symmetric & ergodic so \(\pi = \text{uniform}(\Omega)\).

## Coupling:

From \(X_t \in \Omega\),

- Choose \(v \in V\) & \(r \in_p [0,1]\).
- Let \(X' = \begin{cases} X \cup \{v\} & \text{if } r \le 1/2 \\ X \setminus \{v\} & \text{if } r > 1/2 \end{cases}\)
- If \(X' \in \Omega\) then \(X_{t+1} = X'\) else \(X_{t+1} = X_t\)

For bipartite graphs \(V = E \cup O\), then it's monotone.

For \(X,Y \in \Omega\), say \(X \ge Y\) if \(X \cap E \supseteq Y \cap E\) & \(X \cap O \subseteq Y \cap O\).

Note * \(E \ge X\) for all \(X \in \Omega\) & \(X \ge \emptyset\) for all \(X \in \Omega\), So it's a partial order.

And if \(X_t \le Y_t\) then the above coupling ensures that \(X_{t+1} \le Y_{t+1}\).

Intuition: once we've coupled from all pairs of initial states, then we've reached the stationary distribution.

So have \(|\Omega|\) chains with distinct starting states. Run with the global coupling.

Once they've all coupled, output the coupled state. Is this a sample from the stationary dist?

No.

Simple example:

![](img/d08f1a80fbb331dd1e331a465c5a9238_1028_0.png)

Let \(X_T\) be the final state, when they 1st couple.

Note, \(X_T \neq B\) because if \(X_T = B\) then \(X_{T-1} = A\)

so never 1st couple at B.

However \(\pi(B) > 0\), so \(X_T \neq \pi\).

## Instead of coupling forward, we couple backwards

For each time \(t\), let \(\zeta_t \in_R [0, 1]\),

and let \(f_t(\cdot, \zeta_t)\) be the coupling at time \(t\).

Thus, \(X_{t+1} = f_t(X_t)\).

For \(t_1 < t_2\),

let \(F_{t_1}^{t_2}(x) = f_{t_2-1}(\dots(f_{t_1+1}(f_{t_1}(x)))\dots)\)
\(= (f_{t_2-1} \circ f_{t_2-2} \circ \dots \circ f_{t_1})(x)\)

Note, for \(x, y \in \mathbb{Z}\),

\(\Pr(F_{t_1}^{t_2}(x) = y) = P^{t_2 - t_1}(x, y)\)

## Forward alg.: (which Doesn't always work)

Let \(T\) be the 1st time when \(|F_0^T(\Omega)|=1\)

## Backward alg.:

Let \(M\) be the 1st time when \(|F_{-M}^0(\Omega)|=1\).

## Theorem: \(F_{-M}^0(\Omega)\) has Distribution \(\pi\).

& This is coupling from the past by [Propp-Wilson '96]

Proof: Fix \(t > 0\), for \(x, y \in \Omega\),

\(Pr(F_0^t(x) = y) = Pr(F_{-t}^0(x) = y)\)

Thus, \(\lim_{t \to \infty} Pr(F_{-t}^0(x) = y) = \lim_{t \to \infty} Pr(F_0^t(x) = y)\)
\(= \Pi(y)\)

Note, if \(|F_{-M}^0(\Omega)| = 1\), say \(F_{-M}^0(\Omega) = \{x\}\)

Then for all \(t > M\), for \(x \in \Omega\),

So, \(F_{-M}^0(x)\) is the same as \(F_{-\infty}^0(x)\).

For monotone system (such as Bipartite independent sets)

let \(T_{\text{mix}}\) be the mixing time

& \(M\) be the coupling from the past time.

Then, \(\mathbb{E}[M] \leqslant 2 T_{\text{mix}} \ln(4n)\).

## 7.1 Coupling from the Past

### 7.1.1 Introduction

We saw in the last lecture how Markov chains can be useful algorithmically. If we have a probability distribution we’d like to generate random samples from, we design an ergodic Markov chain whose unique stationary distribution is the desired distribution. We then run the chain (i.e., start at an arbitrary state and evolve according to the transition matrix), until the process is at (or close to) the stationary distribution.

In the last lecture we saw that the chain eventually reaches the stationary distribution. In order for this Markov chain approach to be efficient we need to know how fast we converge to stationarity. Most of the class will focus on methods for bounding the convergence rate. However there are many chains which we believe converge quickly, but no one has proved it. Today we’ll look at a method which “notices” when we reach the stationary distribution. The resulting samples are guaranteed to be from the stationary distribution, and in many cases the algorithm is extremely efficient. The method is known as Coupling from the Past, and was introduced by Propp and Wilson in 1996 [1].

Let \(M\) be an ergodic Markov chain defined on a space \(\Omega\) and transition matrix \(P\). Thus, for \(x, y \in \Omega\) and integer \(t > 0\), \(P(x, y)\) is the probability of going from \(x\) to \(y\) in \(t\) steps. Let \(\pi\) be the stationary distribution of \(M\).

We will use the three state Markov chain in Figure 3.1 as a running example. Consider the following experiment. Create three copies of the Markov chain, each with a distinct starting state A, B, and C. Define a “global” coupling for the three chains. More precisely, a global coupling is a joint evolution for all three chains, such that each chain viewed in isolation is a faithful copy of the chain of interest. Now, as soon as all three chains reach the same state (i.e., they’ve all coupled), output the resulting state. Is the output from the stationary distribution?

![](img/d08f1a80fbb331dd1e331a465c5a9238_1034_0.png)

Figure 7.1: A simple three state Markov chain

Our intuition from last class is that once we've coupled from all pairs of initial states, we've reached stationarity. Thus, we might expect that the output is from stationarity. However, this is false. In our example the output will never be state B. This because B is never the first state where all the chains couple, since B has a unique predecessor they would have coupled a step earlier at state A. But B has some positive probability in the stationary distribution, so the output is clearly not from the stationary distribution. However, it turns out that if we run this experiment "backwards", it works. It's a very clever idea. Let's formalize the notion of a global coupling before detailing the general algorithm and analyzing it.

### 7.1.2 Formal Description

Let \( f : \Omega \times [0, 1] \mapsto \Omega \) be a "global" coupling, i.e., for all \( x \in \Omega \) and \( r \) chosen uniformly at random from [0, 1]

\( Pr(f(x, r) = y) = P(x, y). \quad (7.1) \)

Thus, the random seed \( r \) defines the evolution from all states. In words, from \( X_t \in \Omega \), the chain evolves by choosing \( r \) uniformly at random from the interval [0, 1] and then moving to state \( f(X_t, r) \).

Let \( r_t, t \in \mathbb{Z} \) be independent, each chosen uniformly at random from [0, 1]. Let \( f_t : \Omega \to \Omega \) be the function \( f(\cdot, r_t) \) (i.e. \( f_t(x) = f(x, r_t) \)). For a chain \( (X_t) \), the function \( f_t \) will define the evolution at time \( t \), i.e., \( X_{t+1} = f_t(X_t) \). Let \( t_1 < t_2 \) be integers. Let

\( F_{t_1}^{t_2}(x) = (f_{t_2-1} \circ f_{t_2-2} \circ \cdots \circ f_{t_1})(x) = f_{t_2-1}(f_{t_2-2}(\dots f_{t_1}(x) \dots)). \)

Thus, \( F_{t_1}^{t_2} \) defines the evolution from times \( t_1 \to t_2 \). From (7.1) it follows that for every

\(x, y \in \Omega\)

\(Pr(F_{t_1}^{t_2}(x) = y) = P^{t_2-t_1}(x, y).\)

The earlier (wrong!) algorithm can now be formalized as follows. We will run \(|\Omega|\) chains \(X^\sigma\), \(\sigma \in \Omega\) simultaneously. The chain \(X^\sigma\) will have starting state \(\sigma\), i.e., \(X_0^\sigma = \sigma\). We will run all these chains simultaneously, using the coupling \(f\), and outputting the final state when they coalesced. More formally, let \(T\) be the first time when \(|F_0^T(\Omega)| = 1\). (Observe that \(F_0^T\) is a constant function, i.e., \(|F_0^T(\Omega)| = 1\), if all the chains have reached the same state.) Then the output value is the unique element of the set \(F_0^T(\Omega)\). We asked the following question - will the output value be from the stationary distribution?

Our Markov chain in Figure 3.1 shows that the output value does not have to be from the stationary distribution. Now we can formalize the strange question - what would happen if we "run the chain from the past"? More formally, let \(M\) be the first time when \(|F_{-M}^0(\Omega)| = 1\). Output the unique element of \(F_{-M}^0(\Omega)\). What is the distribution of the output?

### Theorem 7.1 ([1]) \(F_{-M}^0(\Omega)\) has the same distribution as \(\pi\).

**Proof:** For any fixed \(t > 0\), note that, for all \(x, y \in \Omega\),

\(Pr(F_0^t(x) = y) = Pr(F_{-t}^0(x) = y) .\)

The probability space for the LHS is over the choices \(r_1, \dots, r_t\), whereas for the RHS it's over \(r_{-t+1}, \dots, r_{-1}, r_0\). Thus, regardless of which order we construct these \(t\) random seeds, the distributions of \(F_0^t\) and \(F_{-t}^0\) are the same.

Therefore, if we run the simulation infinitely far in the past we reach stationarity. More formally, for all \(x, y \in \Omega\),

\(\lim_{t \to \infty} Pr(F_{-t}^0(x) = y) = \lim_{t \to \infty} Pr(F_0^t(x) = y)\)

\(= \pi(y).\)

For \(t = t_1 + t_2\), observe

\(F_{-t}^0 = F_{-t_2}^{-t_1 - 1} \circ F_{-t_1}^0\)

Therefore, if \(F_{-M}^0\) is a constant function, then for all \(t > M\), all \(x \in \Omega\),

\(F_{-t}^0(x) = (F_{-t}^{-M - 1} \circ F_{-M}^0)(x) = F_{-M}^0(x).\)

Outputting \(F_{-M}^0(x)\) is the same as outputting \(F_{-\infty}^0(x)\). This proves the theorem.

\(\blacksquare\)

Note, the above proof gets at the heart of the difference for going backwards versus going forward. Recall \(T\) is the first time \(t\) such that \(F_0^t\) is a constant function. Note for \(t > T\) we know \(F_0^t\) is a constant function, but it is not necessarily true that \(F_0^t(x) = F_0^T(x)\). Hence, after time \(T\) all of the couplings converge, but where they converge might change as the time increases. Whereas, we saw in the last proof, for \(t > M\) we have \(F_{-t}^0(x) = F_{-M}^0(x)\), thus they continue to converge upon the same state.
