# ### 13.4 $k^m$-Anonymization

Now we turn to two methods that focus on record linkage attacks (note that the coherence approach also handles record linkage attacks). We discuss the $k^m$-anonymity method proposed in [220], and in Chapter 13.5, we discuss the $k$-anonymity method for transaction data proposed in [112]. Both methods assume that any subset of items can be used as background knowledge and that an item taxonomy is available. Both remove record linkage attacks by generalizing detailed items to general items according to the given item taxonomy. They differ mainly in the notion of privacy.

# #### 13.4.1 $k^m$-Anonymity

Like the coherence approach, the $k^m$-anonymity approach assumes that an adversary is limited by the maximum number $m$ of items that can be acquired as background knowledge in an attack.

**DEFINITION 13.3** $k^m$**-anonymity** A transaction database $D$ is said to be $k^m$**-anonymous** if no adversary that has background knowledge of up to $m$ items of a transaction $t \in D$ can use these items to identify less than $k$ transactions from $D$. The $k^m$-anonymization problem is to find a $k^m$-anonymous transformation $D'$ for $D$ with minimum information loss.

In other words, $k^m$-anonymity means that for any subset of up to $m$ items, there are at least $k$ transactions that contain all the items in the subset. As discussed in Chapter 13.2, this privacy notion coincides with the special case of $(h, k, p)$-coherence with $h = 100\%$ and $p = m$. In this case, a subset of items that causes violation of $k^m$-anonymity is exactly a mole under the $(h, k, p)$-coherence model.

To transform $D$ to a $k^m$-anonymous $D'$, Terrovitis et al. [220] employ an item taxonomy to generalize precise items to general items, in contrast to the suppression operation for coherence. Terrovitis et al. [220] adopt the global recoding scheme: if any child node is generalized to the parent node, all its sibling nodes are generalized to the parent node, and a generalization always applies to all transactions. Figure 13.4 shows a sample database and the transformation using the generalization rule $\{a_1, a_2 ightarrow A\}$. Each possible transformation under the global recoding scheme corresponds to a possible horizontal cut of the taxonomy tree. The set of possible cuts also forms a hierarchy lattice, based on the generalization relationship among cuts. A set of possible cuts is shown in Figure 13.5 for the small taxonomy and the hierarchy lattice for these cuts is shown in Figure 13.6.

The information loss of a cut can be measured in various ways. For con-