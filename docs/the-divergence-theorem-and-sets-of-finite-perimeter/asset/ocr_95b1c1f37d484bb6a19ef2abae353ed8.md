parameters p_1, ..., p_k, we write κ = κ(p_1, ..., p_k). With a few exceptions, we use no universal constants. Symbols denoting constants are tied to the context: distinct constants appearing in different contexts are often denoted by the same symbol.

# 1.2. Topology

All topologies considered in this book are assumed to be Hausdorff. If 𝒯 and 𝒮 are topologies in a set X and 𝒯 ⊂ 𝒮, we say that 𝒮 is larger than 𝒯, or equivalently that 𝒯 is smaller than 𝒮. In a topological space (X, 𝒯), the closure of E ⊂ X is denoted by cl_𝒯 E. Unless specified otherwise, each Y ⊂ X is given the subspace topology.

Let X be a topological space. A set E ⊂ X is a G_δ set if it is the intersection of countably many open subsets of X. Borel sets in X are elements of the smallest σ-algebra in X containing all open subsets of X. A map φ from X to a topological space Y is called Borel measurable, or merely Borel, if
φ⁻¹(B) := {x ∈ X : φ(x) ∈ B}
is a Borel subset of X for every Borel set B ⊂ Y.

A subset E of a topological space X is called sequentially closed if each sequence {x_k} in E that converges in X converges to x ∈ E. Each closed subset of X is sequentially closed but not vice versa; see Example 1.2.1 below. If the converse is true, i.e., if every sequentially closed set E ⊂ X is closed, the space X is called sequential. All closed and all open subsets of a sequential space are sequential. A map φ from a sequential space X to any topological space Y is continuous whenever
lim φ(x_k) = φ(lim x_k)
for every convergent sequence {x_k} in X. Each first countable space is sequential, but the converse is false; see Example 10.3.4.

Example 1.2.1. Let ω_1 be the first uncountable ordinal, and let X be the space of all ordinals smaller than or equal to ω_1 equipped with the order topology. The set E = X − {ω_1} is sequentially closed but not closed.

Unless specified otherwise, a linear space is a linear space over ℝ. Let X be a linear space. The zero element of X is denoted by 0, and
A + B := {x + y : x ∈ A and y ∈ B}   and   tA := {tx : x ∈ A}
for A, B ⊂ X and t ∈ ℝ. As usual
−A := (−1)A   and   x + A := {x} + A
for x ∈ X. A set C ⊂ X is called