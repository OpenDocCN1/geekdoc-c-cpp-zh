# **Fact 7** (Fermat's Little Theorem). If $n$ is prime, then for all $x \in \mathbb{Z}_n^*$,

$x^{n-1} \equiv 1 \pmod n.$

Fermat's Little Theorem is not an if, and only if statement. There exist composite numbers—known as _Carmichael numbers_—such that for all $x \in \mathbb{Z}_n^*$, $x^{n-1} \equiv 1 \pmod n$. The smallest Carmichael number is $561 = 3 * 11 * 17$. Although Carmichael numbers are relatively rare—it was (relatively) recently shown that there are an infinite number of such numbers; in fact, there are at least $n^{2/7}$ Carmichael numbers less than any given number $n$. [4]. [Although Erdos conjectured that there are an infinite number of Carmichael numbers, this was only rigorously proved in 1994, and their asymptotic density is still not well understood.]

In contrast to the above, the following polynomial version of Fermat's Little Theorem is a characterization of primes (which we will see how to turn into a randomized primality test in the next homework):

# **Fact 8** (Fermat's Little Theorem for Polynomials). $n$ is prime if, and only if, for all $a \in \mathbb{Z}_n$, the following polynomial equation holds: $(x - a)^n \equiv x^n - a \pmod n$.

# ## 4 Algorithms for Checking Primality

The simplest algorithm for checking the primality of an integer $n$ is to simply check each integer $1, 2, \dots, \sqrt{n}$ to see if it divides $n$. While there are slightly more clever variants of this type of search (for example, only checking the prime factors), they all have the property that their runtime is super-polynomial in the length of the representation of $n$, which is prohibitive in practice even when searching for modest-sized primes.

# ### 4.1 Fermat's Test

Fermat's Little Theorem (Fact 7) motivates the following very simple primality test, known as _Fermat's Test_

```
Algorithm 9. FERMAT'S TEST
Given $n$ :
* Choose $x \in \{1, \dots, n-1\}$ uniformly at random.
* If $x^{n-1} = 1 \pmod n$ output _prime_ else output _composite_.
```

The runtime of the algorithm is dominated by the computation of $x^{n-1} \pmod n$, which can be done by repeated squaring, involving at most $O(\log n)$ multiplications of $O(\log n)$-bit numbers.
If $n$ is prime, then Fermat's Little Theorem guarantees that the above algorithm will correctly output that $n$ is prime. If $n$ is a Carmichael number, then the above algorithm will obviously fail, and will falsely say that $n$ is a prime. Nevertheless, the following proposition shows that Carmichael numbers are the _only_ bad inputs for this algorithm, in that for any other composite input, the algorithm will correctly output "composite" with probability at least $1/2$ (which can be boosted to $1 - 1/2^d$ be repeating the algorithm $d$ times).