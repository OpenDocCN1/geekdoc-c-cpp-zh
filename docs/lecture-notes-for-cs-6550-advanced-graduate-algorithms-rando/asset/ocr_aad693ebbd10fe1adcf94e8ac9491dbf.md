# Example:

![](bbox=[0.3, 0.02, 0.98, 0.26])

Note, \( P^{20} = \begin{bmatrix} .244190 & .244187 & .406971 & .104652 \\ .244187 & .244186 & .406975 & .104651 \\ .244181 & .244185 & .406984 & .104650 \\ .244195 & .244188 & .406966 & .104652 \end{bmatrix} \)

for Distribution \( \pi \propto [.2442, .2442, .4070, .10465] \)

\( \lim_{t \to \infty} P^t = \begin{bmatrix} \pi \\ \pi \\ \pi \\ \pi \end{bmatrix} \)

A stationary distribution satisfies: \( \pi = \pi P \)
i.e., invariant wrt transition matrix
like a fixed point.
(Once you're in \( \pi \), it stays in \( \pi \))
\( \pi \) is an eigenvector of P with eigenvalue 1.