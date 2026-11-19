**Proof 3.15** By definition of basis, \(v_1, \dots, v_n\) span \(V\) and \(w_1, \dots, w_k\) are linearly independent. Thus, by Lemma 3.6, \(k \le n\). Now reverse the roles: \(w_1, \dots, w_k\) span \(V\) and \(v_1, \dots, v_n\) are linearly independent. Again, by Lemma 3.6, \(n \le k\). The above two inequalities yield the desired equality.

It is precisely this corollary that allows us to make the following definition:

**Definition 3.14** The dimension of a vector space \(V\), written \(\dim(V)\) (or just \(\dim V\)) is the number of elements in any basis for \(V\).

A few remarks are in order here.

+   1. We emphasize that the corollary ensures us that dimension is well-defined (in the case when a basis has a finite number of elements). In other words for a given vector space \(V\), although we might find different bases for \(V\), our bases will always have the same number of vectors and thus will always be in agreement on the dimension of \(V\).
+   
+   2. If \(V = \{0\}\), we define \(\dim V = 0\)—essentially because \(V\) has no basis, and also to make the dimension theorems in later sections (for instance, Section 3.7) work out nicely.
+   
+   3. If \(V\) has a basis which is infinite, for the purposes of this text we assign it the dimension \(\infty\) (although, infinite dimensional vector spaces can be given a much more in depth treatment).
+   
+   4. The reader should also keep in mind that we have in no way shown that every vector space is guaranteed to have a basis, however this can be proved in a more advanced mathematical setting.

**Example 3.43** Let's use the standard bases for \(\mathbb{R}^n, P_n, P\) and \(M_{mn}\) to compute their dimensions: \(\dim \mathbb{R}^n = n\), \(\dim P_n = n+1\), \(\dim P = \infty\), \(\dim M_{mn} = mn\).

**Example 3.44** Referring to an earlier example in this section,
\(\dim(\text{span}([1, 0, 0], [1, 1, 0], [0, -2, 0])) = 2\),
since \([1, 0, 0], [0, 1, 0]\) form a basis for \(\text{span}([1, 0, 0], [1, 1, 0], [0, -2, 0])\).

We illustrate in the example below a simple but practical observation about bases: If you know the dimension of a vector space, then for a collection of vectors to form a basis for that vector space, it is necessary that the number of vectors in that collection equal the dimension of the vector space.

**Example 3.45** Notice that \(1, 1+x, 1+x^2, x+x^2\) has no hope of being a basis for \(P_2\) since there are too many vectors. Indeed, \(\dim P_2 = 3\). The vectors \([1, 2, 3, 4], [4, 3, 2, 1]\) have no hope of being a basis for \(\mathbb{R}^4\) since there are too few vectors. Indeed, \(\dim \mathbb{R}^4 = 4\).