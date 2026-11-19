# Linear Transformations

IN THIS CHAPTER, the general notion of a linear transformation is presented. In Section 4.1, the definition of a linear transformation is introduced and many examples are given in the context of the four classic vector spaces. Methods are given to prove or disprove that a particular map is a linear transformation. In Section 4.2, two special subspaces are defined related to a linear transformation: kernel and image. These subspaces are computed and their dimensions are determined. In Section 4.3, an important connection is made between linear transformations and matrices. In Section 4.4, the inverse linear transformation is discussed and matrix representation is used to compute it. The notion of isomorphism is discussed how two seemingly different vector spaces are essentially the same. In Section 4.5, different matrix representation of a particular linear transformation are shown to be related by similarity. In Section 4.6, the reader will learn how to compute eigenvalues, eigenvectors and eigenspaces as well as diagonalize a linear transformation or matrix (when possible). The final sections of this chapter are for advanced learners. Section 4.7 gives an axiomatic treatment of the determinant. Section 4.8 introduces quotient vector spaces. Section 4.9 introduces the dual vector space and the transpose of a linear transformation.

# 4.1 DEFINITION AND EXAMPLES

Every algebraic structure has its corresponding functions (maps, morphisms). For vector spaces these functions are called **linear transformations**. The inputs are the vectors of one vector space and the outputs are the vectors from another (or perhaps the same) vector space. Just as subspaces are special subsets of a vector space, linear transformations are special functions from one vector set to another; they have the property that they *respect* (or *preserve*) the operations of the vector space. We give the formal definition.

+   **Definition 4.1** Let V and W be two vector spaces. A function T : V -> W is a linear transformation if
+   
+   1. For all v1, v2 in V, we have T(v1 + v2) = T(v1) + T(v2).
+   
+   2. For all scalars a and v in V, we have T(av) = aT(v).