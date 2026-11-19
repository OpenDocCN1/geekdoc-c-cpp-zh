
- 15. Prove that for \(v_1, \dots, v_n \in V\) a vector space, the following are equivalent:
  - i. The vectors \(v_1, \dots, v_n\) represent a minimal number of vectors which span \(V\).
  - ii. \(v_1, \dots, v_n\) form a basis for \(V\).

- 16. Prove that if \(V\) is a vector space of finite dimension and \(U\) is a subspace of \(V\), then \(U\) has finite dimension as well.

- 17. Prove by induction that for any subspaces \(U_1, U_2, \dots, U_k\) of a vector space \(V\) we have
\[
\dim(U_1 + U_2 + \dots + U_k) \ge \dim U_1 + \dim U_2 + \dots + \dim U_k.
\]

- 18. Complete the proof of Lemma 3.12.

- 19. Prove Lemma 3.5.

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_202_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Linear Transformations

IN THIS CHAPTER, the general notion of a linear transformation is presented. In Section 4.1, the definition of a linear transformation is introduced and many examples are given in the context of the four classic vector spaces. Methods are given to prove or disprove that a particular map is a linear transformation. In Section 4.2, two special subspaces are defined related to a linear transformation: kernel and image. These subspaces are computed and their dimensions are determined. In Section 4.3, an important connection is made between linear transformations and matrices. In Section 4.4, the inverse linear transformation is discussed and matrix representation is used to compute it. The notion of isomorphism is discussed how two seemingly different vector spaces are essentially the same. In Section 4.5, different matrix representation of a particular linear transformation are shown to be related by similarity. In Section 4.6, the reader will learn how to compute eigenvalues, eigenvectors and eigenspaces as well as diagonalize a linear transformation or matrix (when possible). The final sections of this chapter are for advanced learners. Section 4.7 gives an axiomatic treatment of the determinant. Section 4.8 introduces quotient vector spaces. Section 4.9 introduces the dual vector space and the transpose of a linear transformation.

## 4.1 DEFINITION AND EXAMPLES

Every algebraic structure has its corresponding functions (maps, morphisms). For vector spaces these functions are called **linear transformations**. The inputs are the vectors of one vector space and the outputs are the vectors from another (or perhaps the same) vector space. Just as subspaces are special subsets of a vector space, linear transformations are special functions from one vector set to another; they have the property that they *respect* (or *preserve*) the operations of the vector space. We give the formal definition.

**Definition 4.1** Let V and W be two vector spaces. A function T : V -> W is a linear transformation if

- 1. For all v1, v2 in V, we have T(v1 + v2) = T(v1) + T(v2).

- 2. For all scalars a and v in V, we have T(av) = aT(v).

We remark that the +’s in part a. refer to two different vector additions: \( T(v_1+v_2) \) refers to addition in \( V \) and \( T(v_1) + T(v_2) \) refers to addition in \( W \). There really is no reason for confusion since the context tells you which addition it must be. A similar remark can be made for part b. of the definition regarding scalar multiplication.

We now list a few examples of linear transformations to make the reader more accustomed with the definition and also to illustrate the method by which one verifies that a function is indeed a linear transformation.

### Example 4.1

Consider the function \( T : \mathbb{R}^2 \longrightarrow P_1 \) defined by \( T([a, b]) = b + ax \).

For instance, according to its definition, \( T([-1, 3]) = 3 - x \). In order to simplify our notation, we write just \( T[a, b] \) instead of \( T([a, b]) \). We show that \( T \) is a linear transformation by verifying parts a. and b. of the definition. To prove part a, notice that

$$
\begin{aligned}
T([a_1, b_1] + [a_2, b_2]) &= T[a_1 + a_2, b_1 + b_2] = (b_1 + b_2) + (a_1 + a_2)x \\
&= (b_1 + a_1 x) + (b_2 + a_2 x) = T[a_1, b_1] + T[a_2, b_2] .
\end{aligned}
$$

To prove part b, notice that

$$
\begin{aligned}
T(a[a_1, b_1]) &= T[aa_1, ab_1] = (ab_1) + (aa_1)x \\
&= a(b_1 + a_1 x) = aT[a_1, b_1] .
\end{aligned}
$$

### Example 4.2

Consider the function \( T : \mathbb{R}^2 \longrightarrow \mathbb{R}^3 \) by \( T[a, b] = [a, a + b, a - b] \).

Again, we show that \( T \) is a linear transformation. To prove part a,

$$
\begin{aligned}
T([a_1, b_1] + [a_2, b_2]) &= T[a_1 + a_2, b_1 + b_2] \\
&= [(a_1 + a_2), (a_1 + a_2) + (b_1 + b_2), (a_1 + a_2) - (b_1 + b_2)] \\
&= [a_1, a_1 + b_1, a_1 - b_1] + [a_2, a_2 + b_2, a_2 - b_2] = T[a_1, b_1] + T[a_2, b_2] .
\end{aligned}
$$

To prove part b,

$$
\begin{aligned}
T(a[a_1, b_1]) &= T[aa_1, ab_1] = [(aa_1), (aa_1) + (ab_1), (aa_1) - (ab_1)] \\
&= [aa_1, a(a_1 + b_1), a(a_1 - b_1)] = a[a_1, a_1 + b_1, a_1 - b_1] = aT[a_1, b_1] .
\end{aligned}
$$

The previous example brings up an important observation about linear transformations which will fully come to light in Section 4.3. Notice in the previous example that

$$
T[a, b] = [a, a + b, a - b] = 
\begin{bmatrix} a \\ a + b \\ a - b \end{bmatrix} = 
\begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & -1 \end{bmatrix} 
\begin{bmatrix} a \\ b \end{bmatrix} .
$$

In other words, we can represent the action of the linear transformation as multiplication on the left by an appropriate matrix. Later we will show that this is true in general: If \( T : \mathbb{R}^n \longrightarrow \mathbb{R}^m \) is a linear transformation, there exists a matrix \( A \in M_{mn} \) such that for all \( v \in \mathbb{R}^n \) we have \( T(v) = Av \) (in fact, there is yet a more general statement that can be made about finite dimensional vector spaces which will be presented in Section 4.3). The converse of this statement is true, as we shall see in the next example.

### Example 4.3

Choose any \( A \in M_{mn} \) and define the map

$$
T : \mathbb{R}^n \longrightarrow \mathbb{R}^m \text{ by the formula } T(v) = Av .
$$

We show that \( T \) is a linear transformation using properties of matrices. First, for \( u, v \in \mathbb{R}^n \) we have

$$
T(u + v) = A(u + v) = Au + Av = T(u) + T(v) .
$$

Second, for scalar \( a \) and \( v \in \mathbb{R}^n \) we have

$$
T(av) = A(av) = aAv = aT(v) .
$$

### Example 4.4

Define the map \( T : M_{mn} \longrightarrow M_{mn} \) by \( T(A) = A^T \). We show that \( T \) is a linear transformation using properties of the transpose. First, for \( A, B \in M_{mn} \) we have

$$
T(A + B) = (A + B)^T = A^T + B^T = T(A) + T(B) .
$$

Second, for scalar \( a \) and \( A \in M_{mn} \) we have

$$
T(aA) = (aA)^T = aA^T = aT(A) .
$$

### Example 4.5

The verification that the following are linear transformations is left to the reader.

- Let \( \mathcal{D} \) represent the collection of real-valued differentiable functions. Then the map \( T : \mathcal{D} \longrightarrow \mathcal{F} \) by \( T(f) = f' \) (the derivative) is a linear transformation.

- Let C represent the collection of real-valued continuous functions. Then the map T : C → F by T(f) equals the primary antiderivative (with constant = 0) of f is a linear transformation.

**Special Examples:** The verification that the following are linear transformations is left as exercises.

- 1. Let V be any vector space and define 1<sub>V</sub> : V → V by 1<sub>V</sub>(v) = v for all v ∈ V. This linear transformation is called the **identity** map.

- 2. Let V and W be any vector spaces with identities 0<sub>V</sub> and 0<sub>W</sub>, respectively. Define the map 0 : V → W by 0(v) = 0<sub>W</sub> for all v ∈ V. This linear transformation is called the **zero** map.

- 3. Choose any scalar a and define T : F → R by T(f) = f(a). This linear transformation is called the **evaluation** transformation.

We now present maps that are **not** linear transformations. To verify that a given map is **not** a linear transformation, it is sufficient to show that one of parts a or b of the definition of linear transformation fails, and to show failure we often have to exhibit a specific counterexample. We suggest that, without the hindsight, one should try to prove a given map **is** a linear transformation, and if a property looks suspiciously false then perhaps one should consider seeking a counterexample.

**Example 4.6** Consider the map T : R<sup>2</sup> → R<sup>2</sup> by T(a, b) = [a<sup>2</sup>, b]. We will show that part b fails. Compare the left-hand side

$$
T(a[a_1, b_1]) = T([aa_1, ab_1]) = [(aa_1)^2, ab_1] = [a^2a_1^2, ab_1]
$$

with the right-hand side

$$
aT[a_1, b_1] = a[a_1^2, b_1] = [aa_1^2, ab_1] .
$$

Notice that the two computations above seem to give different results. In fact, it is quite clear that if we choose a ≠ 0, 1, we will not have equality. However, to make it crystal clear choose scalar 2 and vector [1, 0]. Then 2T[1, 0] = 2[1, 0] = [2, 0] while T(2[1, 0]) = T[2, 0] = [4, 0].

**Example 4.7** Consider the map T : D<sub>22</sub> → P<sub>1</sub> by

$$
T [[a, 0], [0, b]] = 1 + (ab)x .
$$

We show that part a fails. Compare the left-hand side of property a

$$
T([[a_1, 0], [0, b_1]] + [[a_2, 0], [0, b_2]]) = T([[a_1 + a_2, 0], [0, b_1 + b_2]])
$$
