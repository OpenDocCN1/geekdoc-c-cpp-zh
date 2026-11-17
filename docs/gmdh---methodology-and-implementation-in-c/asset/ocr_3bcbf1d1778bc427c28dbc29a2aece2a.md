+   Abstraction of the model structure is realized by the Structure class.

+   Generator — the essence abstraction which generates some sequences of models according to the parameters set by user.

+   Hash — purely synthetic abstraction that is the optimized representation of the data sample. This abstraction was distinguished in order to optimize program performance.

In this chapter, the authors show that the realization of the most typical polynomial basis for GMDH algorithms, Poly Basis, is inherited from the Basis. Thus, each of the abstractions is realized in the following way:

+   Model. Polynomial model (polynomial) is characterized by such parameters as the number of input variables n, the number of summands s and the array of polynomial coefficients (coeffs):

![](bbox=[0.2, 0.38, 0.8, 0.43])

+   As a container for storing the polynomial model structure, the following array was chosen:

![](bbox=[0.2, 0.5, 0.8, 0.56])

+   Once created, the Generator class object takes as a parameter the number of input variables of generated models and by every subsequent call of the function generate() returns Models_Max of non-repeating polynomials with the number of summands from s_begin until s_end with limitation on maximum degree max_pow.

+   Hash — the data table is formed on the basis of the training and testing data samples, and with reference to the polynomial basis it has the following format:

![](bbox=[0.1, 0.76, 0.9, 0.9])