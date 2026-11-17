# 3.3 Trees and terms

There are several ways of defining trees, depending on the point of view and the use: in graph theory trees are just a special case of graphs, in data structures trees will often be binary, and in formal language theory they are usually ranked. We choose here to introduce only ranked trees: the labels of the nodes are chosen from a ranked alphabet, each symbol having a unique arity, in which case the order of the subtrees matters.

Well-formed trees are built from a ranked alphabet \(\Sigma\). In a ranked alphabet each \(f\) in \(\Sigma\) has an associated rank given by the arity function \(\rho : \Sigma \to \mathbb{N}\). The maximum value the arity takes is denoted by \(rmax = \max\{\rho(f) : f \in \Sigma\}\). This allows us to partition \(\Sigma\) into \(\Sigma_0 \cup \Sigma_1 \cup \dots \cup \Sigma_{rmax}\).

A Dewey tree (or empty tree, or tree domain) is a (finite) language (\(L_T\)) over an alphabet [\(rmax\)], which verifies, for \(u, v \in [rmax]^*\), \(a, b \in [rmax]\):

+   - \(u \cdot v \in L_T \implies u \in L_T\);
+   - \(u \cdot a \in L_T\) and \(b < a \implies u \cdot b \in L_T\).

In order to better separate the addresses (elements of the Dewey tree) and the labels, the former are represented in bold characters: 112 is an address, whereas a is a label.

**Definition 3.3.1** A tree \(t\) over a (ranked) alphabet \(\Sigma\) is a total mapping \(L_T \to \Sigma\) where \(L_T\) is an empty tree and \(\forall u \in L_T, |\{a \in \mathbb{N} : ua \in L_T\}| = \rho(t(u))\). \(L_T\) is called the **domain** of tree \(t\) and is denoted by Dom(\(t\)).

We use typical notations and terms for trees: nodes, leaves, ... Examples are shown in Figures 3.1(a) and 3.1(b). In the first case, what is depicted is the skeleton with as labels, wrongfully, the addresses of the nodes.

**Definition 3.3.2** A tree \(t\) is a **subtree** of \(t'\) at node \(u\) \(\text{\textit{if}}_{\text{\textit{def}}} \forall w \in \text{Dom}(t), t(w) = t'(uw)\).

**Definition 3.3.3** A **context** \(C[]\) is a tree where exactly one leaf is labelled with a special symbol \(\$\) that does not belong to \(\Sigma\). If \(C[]\) is a context and \(t\) is a tree, the tree \(C[t]\) is

![](bbox=[0.2, 0.6, 0.8, 0.83])

(a) An empty tree.

(b) A tree.

Fig. 3.1. A tree over alphabet {a, b, f, g, h} with its tree domain.