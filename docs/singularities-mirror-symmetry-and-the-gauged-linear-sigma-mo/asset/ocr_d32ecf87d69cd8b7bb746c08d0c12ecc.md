# ## 3.1. The state space correspondence.

The first step in the LG/CY correspondence is to explain why the state spaces \(H^*(Q)\) and \(\mathcal{H}_W\) are isomorphic. To do so, we introduce a larger space out of which both of these can be built.

Consider the space \(\mathbb{C}^5 \times \mathbb{C}\) with coordinates \((x_1, \dots, x_5, p)\), and let \(\mathbb{C}^*\) act on this space by

\(\lambda(x_1, \dots, x_5, p) = (\lambda x_1, \dots, \lambda x_5, \lambda^{-5} p).\)

Then the polynomial

\(\overline{W}(x_1, \dots, x_5, p) = p(x_1^5 + \dots + x_5^5)\)

is \(\mathbb{C}^*\)-invariant, so it gives a well-defined map out of the quotient \((\mathbb{C}^5 \times \mathbb{C})/\mathbb{C}^*\). This quotient is not separated, but it admits two maximal separated subquotients; in the language of geometric invariant theory, these are the GIT quotients \((\mathbb{C}^5 \times \mathbb{C}) //_\theta \mathbb{C}^*\) associated to the positive and negative characters \(\theta \in \chi(\mathbb{C}^*) \cong \mathbb{Z}\). Namely, they are

\(X_+ := \frac{(\mathbb{C}^5 \setminus \{0\}) \times \mathbb{C}}{\mathbb{C}^*} = \mathcal{O}_{\mathbb{P}^4}(-5)\)

and

\(X_- := \frac{\mathbb{C}^5 \times (\mathbb{C} \setminus \{0\})}{\mathbb{C}^*} = [\mathbb{C}^5/\mathbb{Z}_5].\)

The orbifold cohomology of \(X_-\) relative to a fiber \(\overline{W}^{+\infty}\) of \(\overline{W}: X_- \to \mathbb{C}\) is, by definition, the FJRW state space \(\mathcal{H}_W\). On the other hand, the (orbifold) cohomology of \(X_+\) relative to a fiber \(\overline{W}^{+\infty}\) of \(\overline{W}: X_+ \to \mathbb{C}\) is

\(H^*(\mathcal{O}_{\mathbb{P}^4}(-5), \overline{W}^{+\infty}) \cong H^*(\mathbb{P}^4, \mathbb{P}^4_+ Q) \cong H^*(Q),\)

where the first isomorphism follows from the deformation retraction of \(\mathcal{O}_{\mathbb{P}^4}(-5)\) onto \(\mathbb{P}^4\) (which carries \(\overline{W}^{+\infty}\) bijectively onto \(\mathbb{P}^4 \setminus Q\)) and the second isomorphism is the Thom isomorphism.

Via this argument, the state spaces of Gromov-Witten and FJRW theory arise in completely analogous ways from the larger quotient \((\mathbb{C}^5 \times \mathbb{C})/\mathbb{C}^*\). In fact, this framework can be leveraged—with the help of a number of exact sequences—to prove that the two state spaces are isomorphic:

\(H^*(Q) \cong \mathcal{H}_W.\)

This is the first piece of the LG/CY correspondence; it was first proved by Chiodo-Ruan [7].

EXERCISE 3.1. Show, furthermore, that there is an isomorphism between the ambient part of the cohomology of \(H^*(Q)\)—that is, the cohomology classes pulled back from \(\mathbb{P}^4\)—and the narrow part of \(\mathcal{H}_W\).

# ## 3.2. The moduli spaces of Gromov-Witten and FJRW theory.

The second, more substantial, piece of the correspondence is a comparison of correlators, and in particular, of the moduli spaces and their virtual cycles.

The basic structure of this comparison is modeled on the argument for the state space correspondence explained above; namely, just as the state space correspondence arose by placing both \(H^*(Q)\) and \(\mathcal{H}_W\) in the context of a larger but badly-behaved quotient \((\mathbb{C}^5 \times \mathbb{C})/\mathbb{C}^*\), the moduli comparison begins by finding a larger but badly-behaved moduli space out of which \(\overline{\mathcal{M}}_{g,n}(Q, \beta)\) and \(\overline{\mathcal{M}}^W_{g,n}\) can both be built.