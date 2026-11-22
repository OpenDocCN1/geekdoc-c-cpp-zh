match the size of the matrices (also in Jesshope and Hockney 1979). For example, how should one best compute the product of two 16 x 16 matrices on a 64 x 64 ICL DAP? Obviously it would be very wasteful to adopt the outer-product method and only use one sixteenth of the available processors.

Jesshope and Craigie note that there are n^3 multiplications in the product of two n x n matrices (n^2 inner products, each with n multiplications; see equation (5.27)), and that all these products can be evaluated simultaneously with a parallelism of n^3. The summation of the n terms of all the n^2 inner products can be achieved in log_n steps, also with parallelism n^3, using the cascade sum method. The equivalent FORTRAN code is:

```
DO 1 J = 1, N
DO 1 I = 1, N
DO 1 K = 1, N
1 C(I,J,K) = A(I,J,K)*B(I,J,K)
```

```
DO 2 L = 1, LOG2N
K1 = 2**(L-1)
DO 2 I = 1, N
DO 2 J = 1, N
DO 2 K = 1, N
2 C(I,J,K) = C(I,J,K) + C(I,J,K+K1)
```

In the above, the loop (5.35a) performs all the n^2 multiplications and the loop (5.35b) evaluates the cascade sum. After the execution of the four nested loops (5.35b) the C(I,J) element of the product is found in location C(I,J,1). The above code can be expressed succinctly, using the parallel constructs outlined in §4.31 (see pp 400-1) by the following single statement:

```
C=SUM(XPAND(A,3,N)*XPAND(B,1,N),2)
```

For the case of 16 x 16 matrices on a 64 x 64 ICL DAP, we have n = 16 and n^3 = 4096, hence the parallelism of the algorithm exactly matches the parallelism of the hardware. The three indices of the matrices in the code (5.35) are mapped onto the two indices of the processor array in some regular fashion. In order to reduce the routing during the evaluation of the cascade sum, it is important to store all the values with the same first two subscripts (I and J) near each other. Such mapping is

C(I,J,K) stored in PE(4I + K/4, 4J + MOD(K,4)),

where the subscripts on the PE (,) array designate the row and column number of the PE and are to be evaluated as FORTRAN statements. The result of this mapping is that the 16 values with the same first two subscripts are stored in a compact 4 x 4 array of processing elements, and routing during the summation is kept to a minimum. The long-range routing that is required during the expansion of A and B can be effectively performed