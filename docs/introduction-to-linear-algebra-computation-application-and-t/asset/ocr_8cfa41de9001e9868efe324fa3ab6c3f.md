+   1. a partial ordering of $A$ if it is reflexive, anti-symmetric and transitive.

+   2. an equivalence relation on $A$ if it is reflexive, symmetric and transitive.

+   3. a function on $A$ if whenever $a \sim b$ and $a \sim c$, then it must be that $b = c$.

**Example 4.37** We see now that $\subseteq$ is a partial ordering on $\mathcal{P}(\mathbb{Z})$ and $\equiv_n$ is an equivalence relation on $\mathbb{Z}$. Note that if we restrict the relation divides to a relation on positive integers, then it becomes a partial ordering on positive integers.

The focus of our discussion for the remainder of this subsection is equivalence relations. Let's list here the examples introduced above which are equivalence relations. The reader should take the time to prove that they are indeed equivalence relations.

**Example 4.38** Here are some equivalence relations which are not specifically related to linear algebra.

+   1. Take any set $A$ and let $\sim$ be equality, i.e. $a \sim b$ exactly when $a = b$.

+   2. Let $f : A \to B$ be a function from a set $A$ to another set $B$. Define a relation on $A$ as follows: $a \sim b$ iff $f(a) = f(b)$. 

+   3. Define a relation on the set $\mathbb{Z}$ as follows: Fix a positive integer $n$ and define $m \sim k$ iff $m \equiv k \pmod n$.

+   4. Define a relation on $\mathbb{Q}$ as follows: $\frac{a}{b} \sim \frac{c}{d}$ iff $ad = bc$.

Here are some equivalence relations specific to linear algebra.

+   1. Matrix equivalence is an equivalence relation on the set of $m \times n$ matrices, i.e. for two $m \times n$ matrices $A$ and $B$ define $A \sim B$ iff there exist a finite number of elementary row operations which change $A$ into $B$.

+   2. Matrix similarity is an equivalence relation $n \times n$ matrices, i.e. for two $n \times n$ matrices $A$ and $B$ define $A \sim B$ iff there is an invertible matrix $P$ such that $B = P^{-1}AP$.

+   3. Isomorphism is an equivalence relation on the set of vector spaces, i.e. two vector spaces $V$ and $W$ relate iff they are isomorphic.

As we have stated already, for the remainder of this subsection we will be assuming that $\sim$ is an equivalence relation and as such we typically use the notation $\equiv$ in place of $\sim$.

**Definition 4.19** Let $\equiv$ be an equivalence relation on a set $A$ and $a \in A$. The equivalence class of $a$ with respect to $\equiv$, written

```
$[a]_{\equiv} = \{ b \in A : a \equiv b \}.$
```