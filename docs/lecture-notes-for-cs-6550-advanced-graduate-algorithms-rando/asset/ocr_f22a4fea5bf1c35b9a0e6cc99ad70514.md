# Finding Frequent Items via (Linear) Sketching

# 5.1 The Problem

We return to the FREQUENT problem that we studied in Unit 1 : given a parameter $k$, we seek the set of tokens with frequency $> m/k$. The Misra-Gries algorithm, in a single pass, gave us enough information to solve FREQUENT with a second pass: namely, in one pass it computed a data structure which could be queried at any token $j \in [n]$ to obtain a sufficiently accurate estimate $\hat{f}_j$ to its frequency $f_j$. We shall now give two other one-pass algorithms for this same problem, that we can call FREQUENCY-ESTIMATION.

# 5.2 Sketches and Linear Sketches

Let MG($\sigma$) denote the data structure computed by Misra-Gries upon processing the stream $\sigma$. In Exercise 1-3, we saw a procedure for combining two instances of this data structure that would let us space-efficiently compute MG($\sigma_1 \circ \sigma_2$) from MG($\sigma_1$) and MG($\sigma_2$), where “$\circ$” denotes concatenation of streams. Clearly, it would be desirable to be able to combine two data structures in this way, and when it can be done, such a data structure is called a *sketch*.

**Definition 5.2.1.** A data structure DS($\sigma$) computed in streaming fashion by processing a stream $\sigma$ is called a *sketch* if there is a space-efficient combining algorithm COMB such that, for every two streams $\sigma_1$ and $\sigma_2$, we have
COMB(DS($\sigma_1$), DS($\sigma_2$)) = DS($\sigma_1 \circ \sigma_2$).

However, the Misra-Gries has the drawback that it does not seem to extend to the turnstile (or even strict turnstile) model. In this unit, we shall design two different solutions to the FREQUENT problem that *do* generalize to turnstile streams. Each algorithm computes a sketch of the input stream in the above sense, but these sketches have an additional important property that we now explain.

Since algorithms for FREQUENT are computing functions of the frequency vector $f(\sigma)$ determined by $\sigma$, their sketches will naturally be functions of $f(\sigma)$. It turns out that for the two algorithms in this unit, the sketches will be *linear* functions. That’s special enough to call out in another definition.

**Definition 5.2.2.** A sketching algorithm “sk” is called a *linear sketch* if, for each stream $\sigma$ over a token universe $[n]$, sk($\sigma$) takes values in a vector space of dimension $\ell = \ell(n)$, and sk($\sigma$) is a linear function of $f(\sigma)$. In this case, $\ell$ is called the *dimension* of the linear sketch.

Notice that the combining algorithm for linear sketches is to simply add the sketches (in the appropriate vector space). A data stream algorithm based on a linear sketch naturally generalizes from the vanilla to the turnstile model. If the arrival of a token $j$ in the vanilla model causes us to add a vector $\mathbf{v}_j$ to the sketch, then an update $(j, c)$ in the turnstile model is handled by adding $c\mathbf{v}_j$ to the sketch: this handles both cases $c \ge 0$ and $c < 0$.