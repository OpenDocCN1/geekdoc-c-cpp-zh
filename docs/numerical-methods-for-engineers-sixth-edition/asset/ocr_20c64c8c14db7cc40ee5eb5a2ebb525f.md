# PT3.2.2 Matrix Operating Rules

Now that we have specified what we mean by a matrix, we can define some operating rules that govern its use. Two n by m matrices are equal if, and only if, every element in the first is equal to every element in the second, that is, [A] = [B] if aij = bij for all i and j.

Addition of two matrices, say, [A] and [B], is accomplished by adding corresponding terms in each matrix. The elements of the resulting matrix [C] are computed,

cij = aij + bij

for i = 1, 2, ..., n and j = 1, 2, ..., m. Similarly, the subtraction of two matrices, say, [E] minus [F], is obtained by subtracting corresponding terms, as in

dij = eij - fij

for i = 1, 2, ..., n and j = 1, 2, ..., m. It follows directly from the above definitions that addition and subtraction can be performed only between matrices having the same dimensions.

Both addition and subtraction are commutative:

[A] + [B] = [B] + [A]

Addition and subtraction are also associative, that is,

([A] + [B]) + [C] = [A] + ([B] + [C])

The multiplication of a matrix [A] by a scalar g is obtained by multiplying every element of [A] by g, as in

[D] = g[A] = \(\begin{bmatrix} ga_{11} & ga_{12} & \cdots & ga_{1m} \\ ga_{21} & ga_{22} & \cdots & ga_{2m} \\ \vdots & \vdots & & \vdots \\ ga_{n1} & ga_{n2} & \cdots & ga_{nm} \end{bmatrix}\)

The product of two matrices is represented as [C] = [A][B], where the elements of [C] are defined as (see Box PT3.2 for a simple way to conceptualize matrix multiplication)

cij = \(\sum_{k=1}^{n} a_{ik} b_{kj}\) (PT3.2)

where n = the column dimension of [A] and the row dimension of [B]. That is, the cij element is obtained by adding the product of individual elements from the ith row of the first matrix, in this case [A], by the jth column of the second matrix [B].

According to this definition, multiplication of two matrices can be performed only if the first matrix has as many columns as the number of rows in the second matrix. Thus, if [A] is an n by m matrix, [B] could be an m by l matrix. For this case, the resulting [C] matrix would have the dimension of n by l. However, if [B] were an l by m matrix, the multiplication could not be performed. Figure PT3.3 provides an easy way to check whether two matrices can be multiplied.