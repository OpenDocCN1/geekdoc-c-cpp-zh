# Appendix C

# Matrix Multiplication – Algorithm and Implementation

# C.1. Matrix Multiplication

One of the most commonly used linear algebra operations is matrix multiplication. Detailed notation is provided here, since it is going to be reused later in this section. The matrices A and B are of size m x n and n x p, respectively. These matrices will be called A and B, each of them having elements a_ij and b_ij accordingly. Matrix A will look like the representation in equation C.1.

![](bbox=[0.35, 0.54, 0.9, 0.63])

The matrix called C is the result of multiplication of two matrices called A and B, both of size n x n. Each element of C is calculated as shown in equation C.2.

![](bbox=[0.25, 0.71, 0.9, 0.76])

# C.2. Implementation

# C.2.1. OpenCL Kernel

The formula C.2 can easily be translated into any programming language. On a standard CPU, the whole algorithm would involve three levels of loops – first two for traversing through the resulting matrix, and the innermost for calculating c_ij. This