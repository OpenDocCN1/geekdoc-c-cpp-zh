# Algorithm 5.6: VITERBI.

```
Data: a PFA A = <\Sigma, Q, I, P_F, \delta_P>, a string x = a_1 a_2 ... a_n
Result: a sequence of states bestpath = q_{p_0} ... q_{p_n} reading x and maximising:
\mathbb{P}(q_{p_0}) \cdot \delta_P(q_{p_0}, a_1, q_{p_1}) \cdot \delta_P(q_{p_1}, a_2, q_{p_2}) ... \delta_P(q_{p_{n-1}}, a_n, q_{p_n}) \cdot \mathbb{P}_F(q_{p_n})
for j : 1 \le j \le |Q| do
  V[0][j] \leftarrow \delta_P(q_j); /\* Initialise \*/
  Vpath[0][j] \leftarrow \lambda;
  Vpath[0][j] \leftarrow \lambda
  for i : 1 \le i \le n do
    V[i][j] \leftarrow 0;
    Vpath[i][j] \leftarrow \lambda
  end
end
for i : 1 \le i \le n do
  for j : 1 \le j \le |Q| do
    for k : 1 \le k \le |Q| do
      if V[i][j] < V[i-1][k] \cdot \delta_P(q_k, a_i, q_j) then
        V[i][j] \leftarrow V[i-1][k] \cdot \delta_P(q_k, a_i, q_j);
        Vpath[i][j] \leftarrow Vpath[i-1][k] \cdot q_j
      end
    end
  end
end
bestscore \leftarrow 0; /\* Multiply by the halting probabilities \*/
for j : 1 \le j \le |Q| do
  if V[n][j] \cdot \mathbb{P}_F[j] > bestscore then
    bestscore \leftarrow V[n][j] \cdot \mathbb{P}_F[j];
    bestpath \leftarrow Vpath[n][j]
  end
end
return bestpath
```

We compute the probability of string ab in the automaton of Figure 5.4:

```
Pr_A(ab) = \mathbb{P}(q_1) \cdot \delta_P(q_1, a, q_2) \cdot \delta_P(q_2, b, q_3) \cdot \mathbb{P}_F(q_3)
         + \mathbb{P}(q_2) \cdot \delta_P(q_2, a, q_4) \cdot \delta_P(q_4, b, q_2) \cdot \mathbb{P}_F(q_2)
         + \mathbb{P}(q_2) \cdot \delta_P(q_2, a, q_4) \cdot \delta_P(q_4, b, q_1) \cdot \mathbb{P}_F(q_1)
         = 0.4 \cdot 0.5 \cdot 0.2 \cdot 0.5 + 0.6 \cdot 0.2 \cdot 0.2 \cdot 0.6 + 0.6 \cdot 0.2 \cdot 0.5 \cdot 0
         = 0.0344.
```