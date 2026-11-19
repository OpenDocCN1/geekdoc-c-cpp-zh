approach is to first try to show it is a subspace. If you fail and your demonstration seems to suspiciously suggest that perhaps the subset is not a subspace, then perhaps you might want to attempt to supply a counterexample. This is what we do here.

Take $[a_1, b_1]$ and $[a_2, b_2]$ in $U$ (so we know that $a_1b_1 = 0$ and $a_2b_2 = 0$). In order to show that $[a_1, b_1] + [a_2, b_2] = [a_1 + a_2, b_1 + b_2]$ is in $U$ we need to show that $(a_1 + a_2)(b_1 + b_2) = 0$. But notice that

$(a_1 + a_2)(b_1 + b_2) = a_1b_1 + a_1b_2 + a_2b_1 + a_2b_2 = a_1b_2 + a_2b_1.$

It is these two middle terms which linger that leads us to believe that it is not always the case that $(a_1 + a_2)(b_1 + b_2) = 0$ and so $U$ is not a subspace. Now, a specific counterexample is called for to cement in the fact that it is not.

Notice that $[1, 0]$ and $[0, 1]$ are in $U$ but the sum, $[1, 1]$, is clearly not in $U$. Hence, we have shown by counterexample that $U$ is not a subspace.

**Example 3.18** Let $U = \{f \in \mathcal{F} | f(0) = 1\}$.

If $f, g \in U$, then $f(0) = 1$ and $g(0) = 1$. But $(f + g)(0) = f(0) + g(0) = 1 + 1 = 2 
eq 2$ and so $f + g 
otin U$. No specific counterexample is required here, since the first part of Property 0 fails in general.

**Example 3.19** This example of a non-subspace of $\mathcal{F}$ looks suspiciously like a previous example which was a subspace, but there is a subtle difference. Define

$U = \{f \in \mathcal{F} | f(a) = 0 \text{ for some } a \in \mathbb{R}\}.$

The key words here are “for some”. In other words the $a$ is not fixed. The $a$ that puts $f$ in $U$ may be different for each $f$. Again, it is the first part of Property 0 which fails. We provide a specific counterexample. $f(x) = x$ is in $U$, since $f(0) = 0$ (here $a = 0$) and $g(x) = -x + 1$ is in $U$ (here $a = 1$). But $f + g$ is not in $U$, since $(f + g)(x) = f(x) + g(x) = x + (-x + 1) = 1$ a constant function of value 1. Thus, regardless of what $a$ we plug into $f + g$ we have no hope of getting 0 as an output. Hence, $U$ is not a subspace of $\mathcal{F}$.

**Example 3.20** Consider the following subset of $M_{nn}$:

$U = \{A \in M_{nn} \mid AA^T = I_n\}.$

This example illustrates another way to show a subset is not a subspace. The logic is this: For a subset to be a subspace, surely it must contain the zero vector of the larger vector space (look at the proof of Lemma 3.1). Thus, if one can show that $0 \notin U$, then $U$ cannot be a subspace of the vector space. A word of caution is in order here. If you should find that the zero vector is indeed in $U$, you cannot conclude that $U$ is a subspace. Just look at the previous two examples and you’ll see that the zero vector was in $U$ even though $U$ was not a subspace.

But in this example, the method works. The zero vector, $0_{nn} \notin U$, since $0_{nn}0_{nn}^T = 0_{nn}0_{nn} = 0_{nn} \neq I_n$, hence $U$ is not a subspace of $M_{nn}$.