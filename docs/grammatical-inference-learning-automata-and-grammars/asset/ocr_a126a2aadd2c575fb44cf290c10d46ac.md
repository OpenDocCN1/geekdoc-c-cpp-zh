Note that in the above definition we have not included the special case of the empty language, for which we either have to allow partial functions or the presentation of a special symbol not in \(\Sigma\).

Remember that \(\mathbb{L}\) is the naming function; it takes a grammar \(G\) and returns a language \(\mathbb{L}(G)\) in the class \(\mathcal{L}\).

# Definition 8.1.2 A class of languages \(\mathcal{L}\) is identifiable in the limit from text _ifdef_ there is an algorithm A for which, given any language \(L\) and any presentation \(\phi\) in TEXT(\(L\)), there exists a rank \(n\) such that \(\forall i \ge n, \mathbb{L}(\mathbf{A}(\phi_i)) = L\) and \(\mathbf{A}(\phi_i) = \mathbf{A}(\phi_n)\).

In the above definition the class of grammars concerned is implicit. If explicit, we can rewrite this as follows:

# Definition 8.1.3 A class of grammars \(\mathcal{G}\) is identifiable in the limit from text _ifdef_ there is an algorithm A for which, given any grammar \(G\) in \(\mathcal{G}\) and any presentation \(\phi\) in TEXT(\(\mathbb{L}(G)\)), there exists a rank \(n\) such that \(\forall i \ge n, \mathbb{L}(\mathbf{A}(\phi_i)) = \mathbb{L}(G)\) and \(\mathbf{A}(\phi_i) = \mathbf{A}(\phi_n)\).

We will use both definitions, but will prefer the second one when dealing with complexity issues that depend usually on the type of grammars under scrutiny. In both definitions, not using the restriction that \(\forall i \ge n, \mathbf{A}(\phi_i) = \mathbf{A}(\phi_n)\) leads to the definition of *behaviourally correct identification*: the algorithm may switch indefinitely often between various equivalent descriptions of the language.

# 8.1.3 The main results, grammar-independent

We proved in Section 7.2 (Theorem 7.2.3, page 151) that no super-finite class of languages is identifiable in the limit from text. A class is super-finite if it contains all the finite languages and at least one infinite one. The goal of this section is to generalise this result, and, more importantly, to try to understand the reasons for which it holds, mainly in order to get around it.

We first provide negative results which show that learning from text is going to be an arduous task. These do not depend on a specific representation of the languages. The first two theorems indicate that constructive proofs may not be available:

# Theorem 8.1.11 (Non-union theorem) Let \(\mathcal{L}_1\) and \(\mathcal{L}_2\) be two classes of languages, each identifiable from text. Then \(\mathcal{L}_1 \cup \mathcal{L}_2\) may not be identifiable from text.

Proof Let \(\mathcal{L}_1 = \mathcal{FIN}(\Sigma)\) be the set containing all finite languages over some alphabet \(\Sigma\) and \(\mathcal{L}_2 = \{\Sigma^*\}\). \(\mathcal{L}_1\) and \(\mathcal{L}_2\) are identifiable from text but \(\mathcal{L}_1 \cup \mathcal{L}_2\).

# Theorem 8.1.2 (Non-concatenation theorem) Let \(\mathcal{L}_1\) and \(\mathcal{L}_2\) be two classes of languages, each identifiable from text. \(\mathcal{L}_1 \cdot \mathcal{L}_2\) may not be identifiable from text.

Proof Let \(\mathcal{L}_1 = \mathcal{FIN}(\Sigma)\) as above and \(\mathcal{L}_2 = \{\Sigma^*, \{\lambda\}\}\). Then both \(\mathcal{L}_1\) and \(\mathcal{L}_2\) are identifiable from text but \(\mathcal{L}_1 \cdot \mathcal{L}_2\) is not.

We turn now to finding necessary conditions for identification in the limit from text.