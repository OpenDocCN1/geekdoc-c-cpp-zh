In the following, we show the reasons why these tasks must be completed at the merging points for transforming $s$ into $t$.

Note that $s$ has $3k$ 1-blocks, while $t$ has $k$ 1-blocks. Hence, transforming $s$ into $t$ must eliminate $2k$ 1-blocks and each elimination can only be done by merging two 1-blocks. Moreover, as mentioned before, there exists one PBI that must split a 1-block in $s$. Therefore, to transform $s$ into $t$, we need to merge two substrings $B_1$ and $B_2$ at least $2k + 1$ times, where $B_1$ ends with "1" and $B_2$ starts with "1".

Notice that the last character of string $t$ is 1, but the last character of string $s$ is not. Obviously, during the transformation, we need to use a PBI to bring at least one "1" to the end of the string. This is equivalent to merge two substrings $B_1$ and $B_2$, where $B_1$ ends with "1" and $B_2$ is an empty block.

Note that $s$ has no singleton 0-block, but $t$ has $k - 1$ singleton 0-blocks. Hence, to transform $s$ into $t$, we need to merge two substrings $B_1$ and $B_2$ at least $k - 1$ times, where either $B_1$ ends with "10" and $B_2$ starts with "1" or $B_1$ ends with "1" and $B_2$ starts with "01".

Note that $s$ has $3k + 1$ 0-blocks and $t$ has $k$ 0-blocks, where the 0-blocks in $s$ are non-singleton. Hence, we need to decrease $2k + 1$ 0-blocks during the transformation from $s$ to $t$. However, completing task (3) will produce additional $k - 1$ singleton 0-blocks, each of which comes from a non-singleton 0-block. Therefore, to transform $s$ into $t$, we need to merge two substrings $B_1$ and $B_2$ at least $(2k + 1) + k - 1 = 3k$ times, where $B_1$ ends with "0" and $B_2$ starts with "0".

It can be observed that no task described above can be completed at the merging point $\alpha$, since for two substrings $B_1$ and $B_2$ to be merged at $\alpha$, $B_1$ must be empty, while $B_1$ is not empty in any task mentioned above. Moreover, for each of the merging points $\beta$, $\gamma$ and $\delta$, no two different tasks can be completed at the same time. In other words, a PBI can complete at most three tasks. As discussed above, there are $6k + 1$ tasks to be completed. Therefore, we need to use at least $\frac{6k+1}{3}$ PBIs to transform $s$ into $t$. As a result, we have $d(s, t) > 2k$. Q.E.D.

# Theorem 3. The 2PBD problem is NP-complete.

Proof. Clearly, the 2PBD problem is in NP, since a positive answer that consists of at most $B$ PBIs can be verified in polynomial time. According to Lemma 2, the 2PBD problem is NP-hard. Therefore, the 2PBD problem is NP-complete. Q.E.D.

By Theorem 3, the prefix block-interchange distance problem is NP-hard.

# 5 Conclusions

In this study, we first proposed a linear-time algorithm for solving the problem of sorting by prefix block-interchanges on binary strings. Next, we proved that the prefix block-interchange distance problem on binary strings is NP-hard. It will be an interesting future work to design an efficient algorithm to solve the problem of sorting by