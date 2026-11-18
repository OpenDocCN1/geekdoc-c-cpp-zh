![](bbox=[0.2, 0.08, 0.8, 0.4])

Fig. 1. Structure of the neuro-fuzzy system constructed by adaptive clustering algorithm and TSK-type fuzzy reasoning.

$u_j^{(1)} = x_i$

Layer 2 (Fuzzification Layer) - Each node in this layer calculates the output from layer 1 into a fuzzy set as fuzzification layer.

$u_y^{(2)} = \exp(- \frac{(u_j^{(1)} - m_{ij})^2}{\sigma_{ij}^2})$

where $m_{ij}$ and $\sigma_{ij}^2$ are the mean and variance of the Gaussian membership function, respectively, of the $j_{th}$ term of the $i_{th}$ input variable $x_i$.

Layer 3 (Rule Layer) - The fuzzy AND operator is adopted to perform the precondition part of fuzzy rules. As a result, the output function of each rule node can be denoted by

$u_j^{(3)} = \phi_j = \prod_j (u_{ij}^{(2)})$

where the $\prod_j u_{ij}^{(2)}$ of a rule node represents the firing strength of its corresponding rule.