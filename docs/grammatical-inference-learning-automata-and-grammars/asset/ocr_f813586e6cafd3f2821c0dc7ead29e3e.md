+   11.11 Prove that the class k - REL_V of all k-reversible languages is not identifiable in the limit from text.
+   11.12 Run A_k-REV on S = {aa, aba, abb, aababa, baaba} for k=0, 1, 2, 3.
+   11.13 Prove that identification in the limit from text is always possible if L is a finite set.
+   11.14 Run A_k-REV for k = 1, 2, 3, and 15, and S = {ab, aba, abababab}
+   11.15 Compute the complexity of A_k-REV.
+   11.16 Run algorithm PATTERN_LEARNER (11.5) on S = {abaaa, abaaaa, bbaabb, abaaba, baaaaa}.
+   11.17 Build a characteristic sample for the pair (π, A) where A is algorithm PATTERN_LEARNER (11.5) and π = a|x0ax1|x1bx2|x2ax0.

# 11.6 Conclusions of the chapter and further reading

# 11.6.1 Bibliographical background

The testable languages we introduce in Section 11.1 are usually called k-testable in the strict sense (García & Vidal, 1990, García, Vidal & Oncina, 1990), k-testable or even local. The differences are technical.

Look-ahead languages as defined in Section 11.2 were introduced by Dana Angluin (Angluin, 1982) where they are called k-reversible, but as shown by Henning Fernau (Fernau, 2003) there is a general pattern here that can be used as soon as you have some way to solve non-determinism when parsing the strings from left to right. We have chosen to use the original class here but Henning Fernau's elegant generalisation should be looked into if variants are needed.

The algorithm from Section 11.2 has been applied, for instance by Boris Chidlovskii (Chidlovskii, 2000) for wrapper generation. Using Henning Fernau's extension (Fernau, 2003), Valter Crescenzi and Giansalvatore Mecca define and learn a subclass of regular languages, called the prefix mark-up languages, that abstract structures usually found in HTML (Crescenzi & Mecca, 2004).

Yasubumi Sakakibara built an extension for context-free grammars whose tree language is k-reversible (Sakakibara, 1992). Adaptations to tree languages (Besombes & Marion, 2004b, Oates, Desai & Bhat, 2002) or even to graph grammars (Oates, Doshi & Huang, 2003) have also been done.

Different authors propose learning these automata and then estimating the probabilities as an alternative to learning stochastic automata. A difficult practical matter is that of choosing k (see Chapter 17 for some techniques). If counter-examples exist, then these can be used to decide (see Exercise 11.12). Alternatively, part of the learning sample can be put aside and used for validation: it is then reasonable to choose the largest k such that the validation set is recognised.

Pattern languages (Section 11.3) were introduced by Dana Angluin, whose original class we have chosen to reproduce here (Angluin, 1979, 1987b). There have been numerous