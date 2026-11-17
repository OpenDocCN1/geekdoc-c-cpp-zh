# Algorithm 5.8: Eliminating $\lambda$-transitions.

```
Input: a $\lambda$ - PFA : $(\Sigma, Q, \{q_1\}, \mathbb{F}_P, \delta_P)$ with only one initial state
Output: a $\lambda$-free PFA : $(\Sigma, Q, \{q_1\}, \mathbb{F}_P, \delta_P)$
while there still are $\lambda$-transitions do
  if there exists a $\lambda$-loop $(q, \lambda, q, P)$ then
    for all transitions $(q, a, q') ((a, q') \neq (\lambda, q))$ do
      $\delta_P(q, a, q') \leftarrow \delta_P(q, a, q') \cdot \frac{1}{1 - \delta_P(q, \lambda, q)}$
    end
    $\mathbb{F}_P(q) \leftarrow \mathbb{F}_P(q) \cdot \frac{1}{1 - \delta_P(q, \lambda, q)}$;
    $\delta_P(q, \lambda, q) \leftarrow 0$
  else /* there are no $\lambda$-loops */
    let $(q, \lambda, q_m)$ be a $\lambda$-transition with $m$ maximal;
    foreach $q_m, \lambda_m, q_n, P_n$) do /* n < m */
      $\delta_P(q, \lambda, q') \leftarrow \delta_P(q, \lambda, q_n) + \delta_P(q, \lambda, q_m) \cdot \delta_P(q_m, \lambda, q_n)$
    end
    foreach $(q_m, a, q_n, P_a)$ do /* $a \in \Sigma$ */
      $\delta_P(q, a, q_n) \leftarrow \delta_P(q, a, q_n) + \delta_P(q, \lambda, q_m) \cdot \delta_P(q_m, a, q_n)$
    end
    $\mathbb{F}_P(q) \leftarrow \mathbb{F}_P(q) + \delta_P(q, \lambda, q_m) \cdot \mathbb{F}_P(q_m)$;
    $\delta_P(q, \lambda, q_m) \leftarrow 0$
  end
end
return $(\Sigma, Q, \{q_1\}, \mathbb{F}_P, \delta_P)$
```

![](bbox=[0.2, 0.6, 0.8, 0.9])

# Fig. 5.6. A PFA.