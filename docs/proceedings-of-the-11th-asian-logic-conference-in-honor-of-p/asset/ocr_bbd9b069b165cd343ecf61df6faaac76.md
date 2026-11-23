Therefore, by Lemma 3.1, the following holds.

```
Prob[E_2^{S,n+1}] \times Prob[E_3|E_2^{S,n+1}] \ge Prob[E_2^{S,n+1}] - n \times \sum_{i=f(n)+1}^{f(n+1)} \frac{1}{2^{i+2}}.
```

Therefore, the following holds.

```
Prob[E_3|E_2^{S,n+1}] > 1 - \frac{n}{2^{n+3}}. (7)
```

Now, let $E_4^{n+1}$ and $E_5^{n+1}$ denote the following events (with respect to a randomly chosen forcing condition $T : \{z(0), z(1), \cdots, z(2^{(n+1)} - 1)\} \to \{0, 1\}$).

```
E_4^{n+1} : \rho \le r \le n+1, n+1 \le i \le f(n+1)
T \mid z(2^i) \in \text{rGEN}_1(k, 2^{f(i)}, \alpha)^i,
E_5^{n+1} : \rho \le r \le n+1, n+1 \le i \le f(n)
T \mid z(2^i) \in \text{rGEN}_1(k, 2^{f(i)}, \alpha)^i.
```

We omit the superscripts of $E_4$ and $E_5$.

Claim 1 In the case where $r = n + 1$, the following holds. For every $i$ such that $n + 1 \le i \le f(n+1)$ and for every forcing condition $T'$ of domain $\{z(0), z(1), \cdots, z(2^i - 1)\}$, it holds that $T' \in \text{rGEN}_1(k, 2^{f(i)}, i)$.

Proof of Claim 1: Suppose that $r = n + 1$ and that $T'$ is as above. For every $i$ such that $n + 1 \le i \le f(n+1)$, it holds that $2^{f(i)} \ge 2^{f(n+1)} \ge 2^r$. Hence, by Proposition 3.1, it holds that $T' \in \text{rGEN}_1(k, 2^{f(i)}, i)$. Q.E.D. (Claim 1)

By Claim 1, the ranges of $r$ in the definitions of $E_3, E_4$ and $E_5$ may be replaced by "$\rho \le r \le n$".

In the same way as in the proof of Lemma 4.2, it is shown that

```
Prob[E_4|E_2^{S,n+1}] \ge -1 + Prob[E_5|E_2^{S,n+1}] + Prob[E_5|E_2^{S,n+1}]. (8)
```

With Claim 1, it is shown that the only difference between $E_5$ and $E_5^n$ is the domain of the randomly chosen forcing condition $T$: it is $\{z(0), z(1), \cdots, z(2^{f(n+1)} - 1)\}$ in the former, and it is $\{z(0), z(1), \cdots, z(2^{f(n)} - 1)\}$ in the latter. The same thing holds on the difference between $E_2^{S,n+1}$ and $E_2^{S,n}$. Hence, the following holds.

```
Prob[E_5|E_2^{S,n+1}] = Prob[E_5^n|E_2^{S,n}].
```

Therefore, by our assumption that $R'$ is satisfied, we get the following.

```
Prob[E_5|E_2^{S,n+1}] \ge \frac{1}{2}(1 + g(n)). (9)
```