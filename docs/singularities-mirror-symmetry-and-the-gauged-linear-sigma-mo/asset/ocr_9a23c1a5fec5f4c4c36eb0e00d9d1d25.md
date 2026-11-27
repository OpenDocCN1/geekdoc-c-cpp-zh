Let us order the set of numbers \(\alpha\) such that \(\Omega_f^j \neq 0\) in an increasing sequence and let us repeat each \(\alpha\) as many times as \(\dim_{\mathbb{C}} \Omega_f^\alpha\). We give a sequence \(\alpha_1 \le \alpha_2 \le \cdots \le \alpha_N\) known as the *Steenbrink's spectrum*. Note that our definition of the Gauss-Manin connection differs from the standard one by a shift corresponding to the normalization factor \((-2\pi i)^{-n/2}\) in front of the oscillatory integral (see formula (2.2)). The Steenbrink's spectrum in our settings has the following symmetry: \(\alpha_i + \alpha_{N+1-i} = 0\). Lemma 3.5 implies that if \(\theta_P\) is a Hodge grading operator, then the eigenvalues of \(\theta_P\) coincide with the Steenbrink spectrum. In particular, they are rational numbers independent of \(P\).

# THEOREM 3.6.

If \(\theta_P\) is a Hodge grading operator, then \(\sigma_P\) is a good section, that is, \(\sigma_P(\Omega_f) \subset \mathbb{H}_+(f, \mathbb{C})\) and \(\sigma_P(\Omega_f^{\ge \alpha}) \subset \widehat{\mathbb{H}}^{\ge \alpha}\).

PROOF. First we prove that \(\sigma_P(\Omega_f^{\ge 0}) \subset \widehat{\mathbb{H}}_+^{\ge 0}(f, \mathbb{C})\). Let \(\{\varphi_i\}\) be an eigenbasis of \(\theta_P\) with eigenvalues \(\{\theta_i\}\). Put \(v_i = \sigma_P(\varphi_i)\). According to Lemma 3.5 we have the following formulas for the generalized eigenspaces of the Gauss-Manin connection

\(\widehat{\mathbb{H}}_+^\alpha = \text{Span}_{\mathbb{C}}\{v_i^{\ge k} \mid k \ge 0 \text{ and } \alpha = k - \theta_i\}.\)

Therefore, under the projection \(\pi : \widehat{\mathbb{H}}_+ \to \Omega_f\) we have

\(\pi(\widehat{\mathbb{H}}_+^\alpha) = \text{Span}_{\mathbb{C}}\{\varphi_i \mid -\theta_i = \alpha\}.\)

Therefore,

\(\Omega_f^{\ge \alpha} = \text{Span}_{\mathbb{C}}\{\varphi_i \mid -\theta_i \ge \alpha\}.\)

The inclusion \(\sigma_P(\Omega_f^{\ge \alpha}) \subset \widehat{\mathbb{H}}^{\ge \alpha}\) is a direct consequence of the above formula.

Suppose that there exists a homogeneous opposite subspace \(P\) for which \(\theta_P\) is a Hodge grading operator, and the image of \(\sigma_P\) is in \(\mathbb{H}_+(f, \mathbb{C})\). Let \(Q\) be another opposite subspace for which \(\theta_Q\) is a Hodge grading operator. Let \(\{v_i\} \subset \sigma_P(\Omega_f)\) and \(\{w_i\} \subset \sigma_Q(\Omega_f)\) be bases corresponding to eigenbases of respectively \(\theta_P\) and \(\theta_Q\). Since the eigenvalues of \(\theta_P\) and \(\theta_Q\) counted with multiplicities coincide, we may assume that \(v_i, w_i \in \widehat{\mathbb{H}}_+^{\alpha_i}\). We get that

\(w_j = \sum_{i=1}^N v_i R_{ij}(z), \quad R_{ij} \in \mathbb{C}[[z]].\)

Applying to both sides \((z\nabla_{\partial/\partial z} - \alpha_j)^r\) with \(r \gg 0\) such that the LHS is 0, we get that if \(R_{ij}(z) \neq 0\), then \(\alpha_j - \alpha_i\) is a non-negative integer and \(R_{ij}(z) \in \mathbb{C}^{\ge \alpha_j - \alpha_i}\). In other words, \(w_j\) is a finite linear combination of terms of the type \(v_i z^k\) with \(k \in \mathbb{Z}_{\ge 0}\). Since we assumed that \(v_i \in \mathbb{H}_+(f, \mathbb{C})\) we get that \(v_i z^k \in \mathbb{H}_+(f, \mathbb{C})\) as well, so \(w_i \in \mathbb{H}_+(f, \mathbb{C})\).

The existence of a single homogeneous subspace \(P\) for which \(\theta_P\) is a Hodge grading operator is a very non-trivial fact. M. Saito (see [15]) proved that the splittings of Steenbrink's mixed Hodge structure on the vanishing cohomology of \(f\) are in one-to-one correspondence with the set of opposite subspace \(P\) for which \(\sigma_P\) is a good section. This correspondence was studied further by C. Hertling in [8]. He proved that Steenbrink's mixed Hodge structure has a polarizing form, i.e., it is a Polarized Mixed Hodge Structure (PMHS), and introduced the notion of an *opposite filtration* for a PMHS (see Definition 10.19 in [8]). If we take an opposite subspace \(P\) corresponding to an opposite filtration for the PMHS, then the operator \(\theta_P\) is