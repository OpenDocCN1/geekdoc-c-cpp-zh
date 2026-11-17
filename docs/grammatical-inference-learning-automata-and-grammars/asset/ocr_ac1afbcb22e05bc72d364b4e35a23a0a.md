# 14.2.2 A genetic algorithm in grammatical inference

We show here a simple way of implementing the different points put forward in the previous section for the specific task of learning NFAs from positive and negative examples. We are given a sample $(S_+, S_-)$.

+   (i) What is the search space? We consider the lattice as defined in Section 6.3, containing all NFAs strongly structurally complete with $(S_+, S_-)$. Each NFAs can therefore be represented by a partition of the states over MCA($S_+$). There are several ways to represent partitions as strings. We use the following formalism: let $|E| = n$, and $\Pi$ be a partition. $\Pi = \{B_1, B_2, ..., B_k\}$, of $E$. We associate with the partition $\Pi$ the string $w_\Pi : w_\Pi(j) = m \Longleftrightarrow j \in B_m$. For example, the partition $\{\{1, 2, 6\}, \{3, 7, 9, 10\}, \{4, 8, 12\}, \{5\}, \{11\}\}$ is encoded by the string $w_\Pi = (112341232253)$.

+   (ii) How do we generate the first generation? We randomly start from MCA($S_+$) (see Definition 6.3.2, page 125), make a certain number of merges, obtaining in that way a population of NFAs, all in the lattice and all (weakly) structurally complete.

+   (iii) What are the genetic operators? Structural operators are structural mutation and structural crossing-over over the strings $w_\Pi$. We illustrate this in Example 14.2.1.

+   (iv) What happens when, after an evolution, the given string does not encode a grammar any more? This problem does not arise here, as the operators are built to remain inside the lattice.

+   (v) What fitness function should be used? Here the two key ideas are the number of strings from $S_-$ accepted and the size of the NFA. We obviously want both as low as possible. One possibility is even to discard any NFA such that $\mathbb{L}(A) \cap S_- 
+   eq \emptyset$.

**Example 14.2.1** We start with an MCA for the sample $S_+ = \{aaaa, abba, baa\}$ as represented in Figure 14.3. Consider an element of the initial population obtained by using the partition represented by string $w_\Pi = (112341232253)$. This NFA is drawn in Figure 14.4(a). Then if the second generation is selected and the 1 is substituted by a 4 in string $w_\Pi$, we obtain string $(142341232253)$. Building the corresponding partitions is straightforward.

Now a crossing-over between two partitions is shown in Figure 14.5. The partitions are encoded as strings, which are cut and mixed, resulting in two different partitions.

![](bbox=[0.25, 0.67, 0.75, 0.85])

Fig. 14.3. The MCA for $S_+ = \{aaaa, abba, baa\}$.