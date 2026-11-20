Pr(B_i | \cap_{j \in S_1} \mathcal{G}_j)
= Pr(B_i | (\cap_{j \in S_1} \mathcal{G}_j) \cap (\cap_{l \in S_2} \mathcal{G}_l))
= Pr( (B_i \cap \cap_{j \in S_1} \mathcal{G}_j) | \cap_{l \in S_2} \mathcal{G}_l )
---------------------------------------------------------
Pr( \cap_{j \in S_1} \mathcal{G}_j | \cap_{l \in S_2} \mathcal{G}_l )
\le Pr( B_i | \cap_{l \in S_2} \mathcal{G}_l )
---------------------------------------------------------
Pr( \cap_{j \in S_1} \mathcal{G}_j | \cap_{l \in S_2} \mathcal{G}_l )
\le \frac{Pr(B_i)}{Pr( \cap_{j \in S_1} \mathcal{G}_j | \cap_{l \in S_2} \mathcal{G}_l )}

since B_i is independent of S_2.

Need to bound the Denominator

\le \frac{Pr(B_i)}{\gamma_e} \le e p \le \frac{1}{d+1}  ■

We'll show the Denominator is > 1/e