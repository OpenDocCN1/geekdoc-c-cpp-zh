Pr[∃(i, ℓ) ∈ A_M : (v_ℓ - v_i) · r ≥ 2σ] ≥ δ. Thus for at least a δ/2 fraction of the probability space of random vectors r, both statements are true, and for some j ∈ Γ_k^-(i) and some (i, ℓ) ∈ A_M, (v_i - v_j) · r ≥ σk/4 and (v_ℓ - v_i) · r ≥ 2σ. Thus we can extend the path by the arc (i, ℓ), and this new path has projection

```
(v_ℓ - v_j) · r = [(v_ℓ - v_i) + (v_i - v_j)] · r = (v_ℓ - v_i) · r + (v_i - v_j) · r ≥ 1/4 σk + 2σ = 1/4 σ(k + 1) + 7/4 σ.
```

This gives us a new set of length k + 1 paths, but now for the second step, we need to pick a subset of them so that the induction hypothesis holds. In particular, we pick a set H_{k+1} ⊆ Γ^+(H_k) as the new heads of the paths. For each ℓ ∈ Γ^+(H), let p(ℓ) be the fraction of the probability space of random vectors r such that one of the paths constructed above has ℓ as its head. Observe that for each i ∈ H_k, we extended the path from i for a δ/2 fraction of the random vectors r. Observe also that since for any random vector r, M(r) is a matching, for a given r and different heads i, i' ∈ H_k, i ≠ i', it cannot be the case that the paths from i and i' are extended by edges to the same vertex ℓ. These two observations together imply that ∑_{ℓ ∈ Γ^+(H_k)} p(ℓ) ≥ δ/2 |H_k|. Note that trivially p(ℓ) ≤ 1 for all ℓ ∈ Γ^+(H_k). Let the new set of heads H_{k+1} be those that have a significant probability of paths extended to them; in particular, we let H_{k+1} = {ℓ ∈ Γ^+(H_k) : p(ℓ) ≥ δ|H_k| / 4|Γ^+(H_k)|}. Then we have

```
\frac{\delta}{2} |H_k| \le \sum_{\ell \in \Gamma^+(H_k)} p(\ell) = \sum_{\ell \in \Gamma^+(H_k) - H_{k+1}} p(\ell) + \sum_{\ell \in H_{k+1}} p(\ell)
\le |\Gamma^+(H_k) - H_{k+1}| \frac{\delta |H_k|}{4|\Gamma^+(H_k)|} + |H_{k+1}|
\le \frac{\delta}{4} |H_k| + |H_{k+1}|,
```

so that |H_{k+1}| ≥ δ/4 |H_k|. Thus if we choose the paths constructed above that have their heads in H_{k+1}, we have that |H_{k+1}| ≥ δ/4 |H_k| ≥ (δ/4)^{k+1} |V_M|. Also, as we argued above, for each ℓ ∈ H_{k+1}, the projection of each path is 1/4 σ(k + 1) + 7/4 σ with probability at least \frac{\delta |H_k|}{4|\Gamma^+(H_k)|} \ge \frac{\delta}{4} \frac{(\delta/4)^k |V_M|}{|\Gamma^+(H_k)|} \ge (\frac{\delta}{4})^{k+1}.

For the third and final step of the induction, we apply Lemma 15.26 to increase the probability of the paths by decreasing their projection by at most 1/4 σ. To achieve a probability of 1 - δ/2, we need to set β = (δ/4)^{k+1} and λ = √(2 ln(2/δ)), so that 1 - e^{-λ^2/2} = 1 - δ/2. Then we set

```
\gamma = \sqrt{2 \ln(1/\beta)} + \lambda = \sqrt{2 \ln(1/\beta)} + \sqrt{2 \ln(2/\delta)}
= \sqrt{2(k+1) \ln(4/\delta)} + \sqrt{2 \ln(2/\delta)}
\le (\sqrt{k+1} + 1) \sqrt{2 \ln(4/\delta)}
\le 2 \sqrt{k+1} \sqrt{2 \ln(4/\delta)},
```

using δ ≤ 1 and k ≥ 1. By the lemma, the projection of the length k + 1 paths decreases by at most 1/4 σ exactly when γ √((k + 1)Δ) ≤ 1/4 σ. This inequality holds when

```
2(k + 1)\sqrt{2\Delta \ln(4/\delta)} \le \frac{7}{4}\sigma
```

or when

```
k + 1 \le \frac{7\sigma}{8\sqrt{2\Delta \ln(4/\delta)}}.
```