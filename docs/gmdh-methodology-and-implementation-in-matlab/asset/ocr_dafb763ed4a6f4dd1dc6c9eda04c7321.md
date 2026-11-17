eliminating unnecessary neurons. Furthermore, the smallest regularity criterion in each layer is saved.

If the smallest regularity criterion in the next layer is larger than the smallest regularity criterion in the previous layer, adding new layers will stop. The final output of the GMDH network will be the output of the neuron with the smallest regularity criterion in the last layer [4].

# 1.5. GMDH Implementation and Algorithm

# 1.5.1. Basic GMDH algorithm

Basic GMDH algorithm makes the following steps:

+   1. Divides data sample onto parts A and B.
+   2. Generates structures for partial models.
+   3. Estimates coefficients of partial models using Least Squares Method and sample A.
+   4. Calculates value of *external criterion* for partial models using sample B.
+   5. Chooses the best model (set of models) indicated by minimal value of criterion.

# 1.5.2. External criteria

External criterion is one of the key features of GMDH (see Fig. 1.4). Criterion describes requirements to the model, for example minimization of list squares. It is always calculated with a separate part of data sample that have not been used for estimation of coefficients. There are several popular criteria:

+   - Criterion of Regularity (CR) — Least Squares of a model at the sample B.
+   - Criterion of Unbiasedness — Sum of CR value and special CR for which A is B and B is A. Ratio of sample lengths must be 1:1, i.e. size of A must be the same as size of B.

If a criterion does not define the number of observations for external data set, then the problem of data dividing ratio appears because