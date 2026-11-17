process [6], classification of electroencephalogram (EEG) signals [7] and disease recognition [3].

All variants mentioned in Table 6.1 were taken into account when developing the software framework described in Section 6.2, which allows users of our software to use/modify/implement modules/utilities according to the key. The following variant of modified PNN construction was implemented in the software framework: usage of input variables on every network layer, search of neuron structures, setting a number of neuron inputs, usage of least squares to find neuron parameters (in HIA this corresponds to “combined iterative-combinatorial algorithm” (CICA) type [2]). Variants 4, 6 and 7 use other methods of artificial intelligence, so they are out of bounds of this chapter.

Let's consider algorithm of construction of modified polynomial neural network of CICA type. The data sample is divided into the training data sample and testing data sample. For all partial descriptions, the maximum degree and complexity of the polynomial are chosen. In the research works devoted to PNN, polynomials of types such as bilinear (6.1), biquadratic (6.2) and bicubic (6.3) dependencies are usually used:

```
\varphi_k(x_i, x_j)_{bilinear} = a_0 + a_1 \cdot x_i + a_2 \cdot x_j, i, j \in [1, N], i \neq j (6.1)
```

with \(\varphi_k\) being the partial description of neuron k; \(x_i, x_j\) the input variables; and \(N\) the quantity of input variables.

```
\varphi_k(x_i, x_j)_{biquadratic} = \varphi(x_i, x_j)_{bilinear} + a_3 \cdot x_i^2 + a_4 \cdot x_j^2 + a_5 \cdot x_i \cdot x_j, i, j \in [1, N], i \neq j (6.2)
```

```
\varphi_k(x_i, x_j)_{bicubic} = \varphi(x_i, x_j)_{biquadratic} + a_3 \cdot x_i^3 + a_4 \cdot x_j^3 + a_5 \cdot x_i \cdot x_j + a_6 \cdot x_i \cdot x_j^2, i, j \in [1, N], i \neq j (6.3)
```

The most typical polynomial for the generation of partial descriptions, the quadratic dependence (6.2), is commonly used and is also called the polynomial of Ivakhnenko as referred to in [3]. In papers [4, 6], two variants of MPNN construction were proposed: in the first case, the degree of the partial descriptions polynomial is the same in every layer, in the second case, the degree of the partial descriptions polynomial in the second layer or higher has a different or modified type in comparison with the degree of the partial descriptions in the first layer. The first case is considered in detail in this chapter.

Selection of the structure of the partial descriptions and calculation of the coefficients are held according to the group method of data handling (GMDH) paradigm. That is, calculation of the coefficients is carried out