• A transducer can also handle the fact that the edit weights can have different values at the beginning or at the end of a string. Therefore, learning transducers (see Chapter 18 for some ideas) is an alternative approach.

# 7.7 Exercises

+   7.1 What conditions should the presentation function \(\phi\) meet when learning from counter-examples only?
+   
+   7.2 What conditions should the presentation function \(\phi\) meet when learning from substrings only?
+   
+   7.3 Consider learning by prefixes as proposed in Example 7.2.1 (page 148). Show that the same string can appear both as positive and as negative. Propose a limitation over the class of languages in order to avoid this problem.
+   
+   7.4 Prove that if there can be two presentations that in the limit give the same language but do not yield a unique language, identification in the limit is impossible.
+   
+   7.5 Prove that identification in the limit from text is always possible if \(\mathcal{L}\) is a finite set.

7.6 Let us say that a learning algorithm \(\mathbf{A}\) is an identification algorithm for a class \(\mathcal{G}(\Sigma)\) iff\(_{def}\) \(\mathcal{A}\) identifies \(\mathcal{G}(\Sigma)\) in the limit. Let us now consider the set \(\mathcal{A}(\mathcal{G}(\Sigma))\) of all identification algorithms for a class \(\mathcal{G}(\Sigma)\). A **universal characteristic sample** for \(\mathcal{A}(\mathcal{G}(\Sigma))\) is a sample \(U_{CS}\) such that \(\forall \mathbf{A} \in \mathcal{A}(\mathcal{G}(\Sigma)), \forall \mathcal{G} \in \mathcal{G}, \forall \Phi \in \text{Pres}(L(\mathcal{G})), \forall n \in \mathbb{N} : U_{CS} \subseteq \phi_n \Longrightarrow \mathbb{L}(\mathbf{A}(\phi_n)) = L(\mathcal{G})\). Prove that in the case where \(\mathcal{G}\) is the class of DFAs there is no finite universal characteristic sample.

7.7 Suppose we used the following definition of characteristic samples for learning from text:

**Definition 7.7.1 (Polynomial characteristic sample (2))** A class \(\mathcal{G}\) admits **polynomial characteristic samples** iff\(_{def}\) there exists an algorithm \(\mathbf{A}\) and a polynomial \(p()\) such that \(\forall \mathcal{G} \in \mathcal{G}, \forall \text{CS} \subseteq \mathbf{X} \forall \Phi \in \text{Pres}(L(\mathcal{G})), \forall n \in \mathbb{N} : (|\text{CS}| \le p(||\mathcal{G}||) \land \text{CS} \subseteq \phi_n) \Longrightarrow L(\mathbf{A}(\phi_n)) = L(\mathcal{G})\).

The difference between this definition and Definition 7.3.3 (page 154) relies on the fact that the size of the sample is no longer counted as the number of strings it contains: the length of these strings is no longer an issue. Prove (by producing a convenient, albeit artificial) class, that this definition is weaker than Definition 7.3.3.

+   7.8 Propose a randomised algorithm to learn \(\text{CON}\mathcal{E}(\Sigma)\). Prove that this algorithm, given any presentation, has a convergence point.
+   
+   7.9 Prove that if an algorithm does not have a convergence point for some presentation, it does not identify it in the limit. What do you think of this definition?
+   
+   7.10 Prove that \(\text{B}\mathcal{AL}\mathcal{E}(\Sigma)\) (Section 3.6.1, page 65) is not identifiable in the IPE, MC and CS settings.