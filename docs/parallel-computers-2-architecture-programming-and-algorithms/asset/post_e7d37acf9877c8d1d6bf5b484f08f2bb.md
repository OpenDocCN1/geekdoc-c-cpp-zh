
![](img/e827a1dffa5276576313dc41ef4c7c70_277_0.png)

FIGURE 3.8 Two representations of the crossbar switch from four inputs to four outputs.

number of processors to be switched may be as high as 2^14 or greater. Networks of this kind were used in the Burroughs BSP, one with N = 16 and M = 17 and another with M = 16 and N = 17.

Other switching networks are either based on many small interconnected crossbar networks, or on incomplete crossbar networks. These will be discussed later, but first we must introduce a notation and define some permutations which will simplify the discussion considerably.

## 3.3.2 Some fundamental permutations

A permutation on an ordered set of N nodes can be defined by a function \(\pi(x)\), where x and \(\pi(x)\) are integers in the range \(0 \le x, \pi(x) \le N-1\). The function \(\pi(x)\) must also be one-to-one. For example, the function

```
\(e_{i,k}(x) = \left\lfloor \frac{x}{2^k} \right\rfloor 2^k + \|x\|_{2^k} + 2^{k-1} \|x\|\) (3.10)
```

defines an exchange permutation (figure 3.9).

However, for many permutations it is often found that a simpler way of defining the permutation can be obtained by looking at the binary representation of x. Thus

```
\(x = \{b_n b_{n-1} \dots b_1\} = b_n 2^{n-1} + b_{n-1} 2^{n-2} + \dots + b_1 \quad 0 \le b_i \le 1\)
```

represents the binary address of an element in the set. Permutations of the set of inputs can now be defined by operations or permutations on their binary address. This notation has been used to good effect in several papers concerning data manipulation and routing networks (Flanders 1982, Parker 1980, Nassimi and Sahni 1980).

### (i) Exchange permutation

The exchange permutation defined above can now be more simply defined in terms of the binary representation of x.

![](img/e827a1dffa5276576313dc41ef4c7c70_278_0.png)

FIGURE 3.9 Exchange permutations.

\(\epsilon_{(k)}(x) = \{b_n, \dots, \bar{b_k}, \dots, b_1\}.\) (3.11)

The bar denotes the complement of a given bit. Thus the kth exchange permutation can be defined by complementing the kth bit of the binary representation of x.

### (ii) Perfect shuffle permutation

The perfect shuffle is so called as it can be performed by cutting the set in two and interleaving the two sets obtained, as in the perfect card shuffle (see figure 3.10). This permutation corresponds to a unit circular left shift of the binary representation of x:

\(\sigma(x) = \{b_{n-1}, b_{n-2}, \dots, b_1, b_n\}.\) (3.12)

The kth subshuffle \(\sigma_{(k)}\) and kth supershuffle \(\sigma^{(k)}\) can also be defined by cyclic left shifts on the least and most significant k bits respectively:

\(\sigma_{(k)}(x) = \{b_n \dots b_{k+1} b_{k-1} \dots b_1 b_k\}.\) (3.13)

\(\sigma^{(k)}(x) = \{b_{n-1} \dots b_{n-k+1} b_n b_{n-k} \dots b_1\}.\) (3.14)

These are also illustrated in figure 3.14 for n = 3 and k = 2. Clearly

![](img/e827a1dffa5276576313dc41ef4c7c70_279_0.png)

![](img/e827a1dffa5276576313dc41ef4c7c70_279_1.png)

FIGURE 3.10 Perfect shuffle permutations.

```
\sigma^{1}(x) = \sigma_{(n)}(x) = \sigma(x)
```

and

```
\sigma^{n}(x) = \sigma_{(1)}(x) = x.
```

It can also be seen from figure 3.10 that the subshuffles (least significant bits) treat the set as a number of subsets, performing the perfect shuffle on each. The supershuffles, however, shuffle the whole set, but increase the width of the data shuffled.

### (iii) Butterfly permutation

The butterfly permutation (figure 3.11) is defined over the binary representation of x by exchanging the first and last bits:

```
\beta(x) = \{b_1, b_{n-1}, \dots, b_2, b_n\}.
```

As with the shuffle, we can also define the kth sub-butterfly and kth superbutterfly of x. The kth sub-butterfly exchanges kth and first bits, and the kth superbutterfly the nth and (n - k + 1)th bits:

```
\beta_{(k)}(x) = \{b_n, \dots, b_{k+1}, b_1, b_{k-1}, \dots, b_k\},
```

![](img/e827a1dffa5276576313dc41ef4c7c70_280_0.png)

FIGURE 3.11 Butterfly and bit reversal permutations.

```
\(\beta^{(k)}(x) = \{b_{n-k+1}, \dots, b_n, b_{n-k}, \dots, b_1\}.\)
```

The sub- and superbutterfly are also illustrated in figure 3.11, for n = 3 and k = 2. Again

```
\(\beta^{(n)}(x) = \beta_{(n)}(x) = \beta(x)\)
```

and

```
\(\beta^{(1)}(x) = \beta_{(1)}(x) = x.\)
```

### (iv) Bit reversal permutation

The bit reversal permutation, as its name suggests, is defined over the binary representation of x by reversing the order of the bits:

```
\(\rho(x) = \{b_1, b_2, \dots, b_n\}.\)
```

One application where this permutation occurs is in the fast Fourier transform algorithm (see § 5.5).

As with the previous two permutations, the kth sub bit reversal and kth super bit reversal can also be defined over the least and most significant k bits of x:

$\rho_{(k)}(x) = \{b_{n-k}, \dots b_{k+1}, b_1, b_2, \dots b_k\}, \quad (3.19)$

$\rho^{(k)}(x) = \{b_{n-k+1}, b_{n-k+2}, \dots b_n, b_{n-k}, \dots b_1\}. \quad (3.20)$

Figure 3.11 also illustrates the bit reversal for n = 3. However, the two permutations are not always equivalent, as will be shown later when we consider the algebra of permutations.

### (v) Shift permutation

This last permutation is in fact more easily described without resorting to the bit representation of x:

$\alpha(x) = |x + 1|_{2^n}. \quad (3.21)$

Again we define sub- and supershifts on the least and most significant k bits of the binary representation of x. In terms of the bit representation of x, equation (3.21) defines the binary addition over the n-bit field, ignoring overflow. Therefore the sub- and supershifts can be defined as follows:

$\alpha_{(k)}(x) = |x + 1|_{2^k} + \lfloor \frac{x}{2^k} \rfloor 2^k \quad (3.22)$

![](img/e827a1dffa5276576313dc41ef4c7c70_281_0.png)

FIGURE 3.12 Shift permutations.

```
\alpha^{(k)}(x) = |x + 2^{n-k}|_{2^n}. \quad (3.23)
```

These are illustrated in figure 3.12 for n = 3 and k = 2.

## 3.3.3 The algebra of permutations

In order to establish more complex permutations and to establish equivalences, we will wish to combine and manipulate the simple permutations described above. This really is described by the algebra of functions. Thus we combine two functions by writing for example \(\rho(\sigma(x))\), which describes the permutation defined by a perfect shuffle followed by a bit reversal. In terms of the bipartite graphs, this is equivalent to attaching the outputs of the shuffle to the inputs of the bit reversal. In order to simplify expressions, and at the same time preserve this feeling of left to right data flow in bipartite graphs, the expression above will be abbreviated to \(\sigma\rho\). There is precedence for this form of functional product in the syntax of the combination of operators in APL (Iverson 1979). Also, \(\sigma\sigma\) will be abbreviated to \(\sigma^2\).

```
i(x) = x. \quad (3.24)
```

Having defined an identity permutation, we can now define the inverse of a mapping. For example the inverse of the perfect shuffle is denoted by \(\sigma^{-1}\) and \(\sigma\sigma^{-1} = \sigma^{-1}\sigma = i\). The inverse mapping can be understood by reading the bipartite graphs from right to left.

Using this permutations algebra, we will now establish some important identities. In most cases these identities may be verified by considering the binary representation of x.

The first identity concerns the relationships between the kth sub- and superpermutations, where for the general permutation \(\pi\),

```
\pi^{(k)} = \sigma^n \pi_{(k)} \sigma^{-k}. \quad (3.25)
```

Now we give a group of identities which concern the inverses of the permutations defined above:

- \(\epsilon_{(k)}^{-1} = \epsilon_{(k)}, \quad (3.26a)\)
- \(\rho_{(k)}^{-1} = \rho_{(k)}, \quad (3.26b)\)
- \(\beta_{(k)}^{-1} = \beta_{(k)}, \quad (3.26c)\)
- \(x_{(k)}^{-1} = x_{(k)}^{-1}, \quad (3.26d)\)
- \(\sigma_{(k)}^{-1} = \sigma_{(k)}^{-1}. \quad (3.26e)\)

Another group of identities concerns the relationships which can be defined between the different permutations:

```
$\epsilon_{(k)} = \sigma_{(k)} \sigma_{(1)} \sigma_{(k)}^{-1}, \quad (3.27a)$
$\sigma_{(k)} = \beta_{(1)} \cdots \beta_{(k)}, \quad (3.27b)$
$\rho_{(k)} = \sigma_{(1)} \cdots \sigma_{(k)} \quad (3.27c)$
```

The final group of identities concerns the first sub-permutations only:

```
$\sigma_{(1)} = i, \quad (3.28a)$
$\rho_{(1)} = i, \quad (3.28b)$
$\beta_{(1)} = i. \quad (3.28c)$
```

As an example of the use of this algebra and the identities defined, let us establish what was apparent from figure 3.11, that for $n = 3$, $\rho = \beta$. From equations (3.27b) and (3.27c)

```
$\rho_{(3)} = \beta_{(1)} \beta_{(1)} \beta_{(2)} \beta_{(1)} \beta_{(2)} \beta_{(3)}$
```

Since $\beta_{(1)}$ is the identity permutation (equation 3.28c) and $\beta_{(k)}$ is its own inverse (equation 3.26c),

```
$\rho_{(3)} = \beta_{(3)}$
```

## 3.3.4 Single-stage networks

Single-stage networks consist of a fixed or single stage of switches. Thus in a P-processor array, the network would consist of a single array of P multiway selectors. This form of network is easily partitioned, with the selectors being a part of the processor hardware. Thus this form of network is usually associated with the interprocessor switch in figure 3.1.

Single-stage networks normally establish only a limited number of permutations directly. Other more general permutations must be built up iteratively. Thus, for example, if the network provides the shift permutation $\sigma$, then to perform $a^{n-1}$, where $a^{n-k} = a^{2^k}$, would require $2^k$ iterations through the network.

We will now describe a number of single-stage networks, defining their switches in terms of the set of permutations which they can generate. Thus

```
$\text{SW} = \{ \pi_1, \pi_2, \dots, \pi_m \}$
```

defines the switch SW, which performs the m permutations, $\pi_1$ or $\pi_2$ through to $\pi_m$. In all the discussion that follows we will assume that $P = 2^r$, unless otherwise stated.
