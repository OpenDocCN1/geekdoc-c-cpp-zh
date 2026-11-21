Eq. (11.34) holds for \( i \in [1, N-2] \) and we also have the following relation between \( P_0 \) and \( P_1 \):

\( t_{comp}^{(0)} = t_{distr}^{(1)} + t_{comp}^{(1)} + \sum_{j=1}^{N-1} t_{coll}^{(j)} \Rightarrow \
p_0 part_0 L = (l(part_1 L + b_1) + p_1 part_1 L + L(1 - part_0) \Rightarrow \
part_0 L(p_0 + l) = part_1 L(p_1 + l) + (lb_1 + L) \Rightarrow \
part_1 = part_0 \frac{p_0 + l}{p_1 + l} - \frac{lb_1}{L(p_1 + l)} - \frac{l}{p_1 + l}.\) (11.35)

Eq. (11.35) allows us to express the other \( part_i \)s as a function of \( part_0 \):

\( part_2 = part_1 \frac{p_2 + l}{p_2 + l} - \frac{lb_2}{L(p_2 + l)} = \\
\left( part_0 \frac{p_0 + l}{p_1 + l} - \frac{l(b_1 + L)}{L(p_1 + l)} \right) \frac{p_1 + l}{p_2 + l} - \frac{lb_2}{L(p_2 + l)} = \\
part_0 \frac{p_0 + l}{p_2 + l} - \frac{lb_1}{L(p_2 + l)} - \frac{lb_2}{L(p_2 + l)} - \frac{l}{p_2 + l}.\) (11.36)

\( part_3 = part_2 \frac{p_2 + l}{p_3 + l} - \frac{lb_3}{L(p_3 + l)} = \\
\left( part_0 \frac{p_0 + l}{p_2 + l} - \frac{l(b_1 + L)}{L(p_2 + l)} - \frac{lb_2}{L(p_2 + l)} \right) \frac{p_2 + l}{p_3 + l} - \frac{lb_3}{L(p_3 + l)} = \\
part_0 \frac{p_0 + l}{p_3 + l} - \frac{l(b_1 + L)}{L(p_3 + l)} - \frac{lb_2}{L(p_3 + l)} - \frac{lb_3}{L(p_3 + l)} = \\
part_0 \frac{p_0 + l}{p_3 + l} - \frac{lb_1}{L(p_3 + l)} - \frac{lb_2}{L(p_3 + l)} - \frac{lb_3}{L(p_3 + l)} - \frac{l}{(p_3 + l)} = \\
part_0 \frac{p_0 + l}{p_3 + l} - \frac{l}{L(p_3 + l)} \sum_{j=1}^3 b_j - \frac{l}{p_3 + l}.\) (11.37)

or in general

\( part_k = part_0 \frac{p_0 + l}{p_k + l} - \frac{l}{L(p_k + l)} \sum_{j=1}^k b_j - \frac{l}{p_k + l}.\) (11.38)

The normalization equation can then provide us with the answer for \( part_0 \):