\(a_k = \left( \sum_{j=1}^m w_j^2 h_j + w_{j0}^2 \right)\) (42)

absorbing the bias and expressing the above equation to:

\(a_k = \left( \sum_{j=0}^m w_j^2 h_j \right)\) (43)

Applying the activation function \(g_k(x)\) to Equ. (43), we can therefore get the \(k^{th}\) output :

\(y_k = g_k(a_k)\) (44)

Combining Equ. (40), Equ. (41), Equ. (43) and Equ. (44), we get a complete representation of the network as:

\(y_k = g_k \left( \sum_{j=0}^m w_{kj}^2 g_j \left( \sum_{i=0}^l w_{ji}^2 x_i \right) \right)\) (45)

![](bbox=[0.12, 0.4, 0.88, 0.84])

Fig. 6. Features based data gathering: Training patterns generations