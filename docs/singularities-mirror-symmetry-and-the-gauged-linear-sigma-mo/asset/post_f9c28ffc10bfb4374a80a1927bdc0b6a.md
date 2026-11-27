
where \(d^{-1}\varphi\) is a \((n-1)\)-form \(\eta \in \Omega_{c^n,0}^{n-1}\) such that \(d\eta = \varphi\). Since the higher cohomologies of the de Rham complex \((\Omega_{c^n,0}^\bullet, d)\) vanish, we can always choose such a form \(\eta\), and the equivalence class \([d\eta \wedge \eta] \in \mathbb{H}_+(f, \mathbb{C})\) is independent of the choice of \(\eta\). The quotient map \(\Omega_{c^n,0}^{n-1} \to \widehat{\mathbb{H}}_+(f, \mathbb{C})\) induces an embedding \(\mathbb{H}_+(f, \mathbb{C}) \subset \widehat{\mathbb{H}}_+(f, \mathbb{C})\). In other words, the Brieskorn lattice is identified with the cohomology classes in \(\widehat{\mathbb{H}}_+(f, \mathbb{C})\) that can be represented by holomorphic forms.

Let us recall also the so called Kashiwara-Malgrange filtration. Put

\(\widehat{\mathbb{H}}_+^\alpha := \{v \in \widehat{\mathbb{H}}_+(f, \mathbb{C}) \mid (k\nabla_{\partial/\partial \alpha} - \alpha)^r v = 0 \text{ for } r \gg 0\}.\)

It is known that \(\alpha \in \mathbb{Q}\), otherwise \(\widehat{\mathbb{H}}_+^\alpha = 0\), and we have

\(\widehat{\mathbb{H}} = \bigoplus_{\alpha \in \mathbb{Q}} \widehat{\mathbb{H}}_+^\alpha.\)

Then \(\widehat{\mathbb{H}}^{\ge \alpha} := \widehat{\mathbb{H}}_{\ge \beta > \alpha} \widehat{\mathbb{H}}_+^\beta\) defines a decreasing exhaustive filtration known as the Kashiwara-Malgrange filtration. Let \(\Omega_f^\alpha := \widehat{\mathbb{H}}^\alpha / z \widehat{\mathbb{H}}^{\alpha+1}\) and \(\Omega_f^{\ge \alpha} := \bigoplus_{\beta \ge \alpha} \Omega_f^\beta\) be the induced filtrations.

### PROPOSITION 3.3 (M. Saito). If \(P\) is a homogeneous opposite subspace, s.t.,

- (i) \(\sigma_P(\Omega_f) \subset \mathbb{H}_+(f, \mathbb{C})\),
- (ii) \(\sigma_P(\Omega_f^{\ge \alpha}) \subset \widehat{\mathbb{H}}_+^{\ge \alpha}\).

then the formal Frobenius structure in Proposition 3.2 is analytic.

The proof of this proposition can be obtained from the results of B. Malgrange ([12, 13]). We refer to Section 4.3 in [15] for more details.

## 3.3. Hodge grading operators.

Suppose that \(P\) is a homogeneous opposite subspace and let \(\tilde{\sigma}_P : \Omega_f[\partial] \to \widehat{\mathbb{H}}_+(f, \mathbb{C})\) be the isomorphism from Proposition 2.5, b). The Gauss-Manin connection takes the form

\(\nabla_{z\partial/\partial z} = \frac{\partial}{\partial z} - z^{-1}\rho - \theta_P, \quad \rho, \theta_P \in \text{End}(\Omega_f).\)

### DEFINITION 3.4. The linear operator \(\theta_P\) is said to be a Hodge grading operator if it is diagonalizable and if \([\theta_P, \rho] = -\rho\).

### LEMMA 3.5. Suppose that \(\theta_P\) is a Hodge grading operator. Under the isomorphism \(\tilde{\sigma}_P\), the Kashiwara-Malgrange filtration takes the form

\(\widehat{\mathbb{H}}^{\ge \alpha} = \text{Span}_{\mathbb{C}}\{\varphi_i z^k \mid k - \theta_i \ge \alpha\},\)

where \(\{\varphi_i\}_{i=1}^N\) is an eigenbasis of \(\theta_P\) and where \(\{\theta_i\}_{i=1}^N\) are the corresponding eigenvalues.

### PROOF. In order to avoid cumbersome notation, let us put \(\theta := \theta_P\). Under the isomorphism \(\tilde{\sigma}_P\), the Gauss-Manin connection takes the form

\(z\nabla_{\partial/\partial z} = z\partial_z - z^{-1}\rho - \theta = z^\theta(z\partial_z - \rho)z^{-\theta}.\)

Let us write \(v = \sum_{i,k} c_{i,k} \varphi_i z^k \in \Omega_f[\partial]\). We have

\((z\nabla_{\partial/\partial z} - \alpha)^n(\varphi_i z^k) = z^{\theta - \alpha}(k - \theta_i - \alpha - p)^n \varphi_i z^k.\)

This is 0 for \(n \gg 0\) if and only if \(k = \theta_i + \alpha\). Note that there are finitely many \((k, i)\) for which \(k = \theta_i + \alpha\), therefore if \(v \in \widehat{\mathbb{H}}^\alpha\), then \(v\) is a finite linear combination of \(\varphi_i z^k\).

Let us order the set of numbers \(\alpha\) such that \(\Omega_f^j \neq 0\) in an increasing sequence and let us repeat each \(\alpha\) as many times as \(\dim_{\mathbb{C}} \Omega_f^\alpha\). We give a sequence \(\alpha_1 \le \alpha_2 \le \cdots \le \alpha_N\) known as the *Steenbrink's spectrum*. Note that our definition of the Gauss-Manin connection differs from the standard one by a shift corresponding to the normalization factor \((-2\pi i)^{-n/2}\) in front of the oscillatory integral (see formula (2.2)). The Steenbrink's spectrum in our settings has the following symmetry: \(\alpha_i + \alpha_{N+1-i} = 0\). Lemma 3.5 implies that if \(\theta_P\) is a Hodge grading operator, then the eigenvalues of \(\theta_P\) coincide with the Steenbrink spectrum. In particular, they are rational numbers independent of \(P\).

### THEOREM 3.6.

If \(\theta_P\) is a Hodge grading operator, then \(\sigma_P\) is a good section, that is, \(\sigma_P(\Omega_f) \subset \mathbb{H}_+(f, \mathbb{C})\) and \(\sigma_P(\Omega_f^{\ge \alpha}) \subset \widehat{\mathbb{H}}^{\ge \alpha}\).

### PROOF. First we prove that \(\sigma_P(\Omega_f^{\ge 0}) \subset \widehat{\mathbb{H}}_+^{\ge 0}(f, \mathbb{C})\). Let \(\{\varphi_i\}\) be an eigenbasis of \(\theta_P\) with eigenvalues \(\{\theta_i\}\). Put \(v_i = \sigma_P(\varphi_i)\). According to Lemma 3.5 we have the following formulas for the generalized eigenspaces of the Gauss-Manin connection

\(\widehat{\mathbb{H}}_+^\alpha = \text{Span}_{\mathbb{C}}\{v_i^{\ge k} \mid k \ge 0 \text{ and } \alpha = k - \theta_i\}.\)

Therefore, under the projection \(\pi : \widehat{\mathbb{H}}_+ \to \Omega_f\) we have

\(\pi(\widehat{\mathbb{H}}_+^\alpha) = \text{Span}_{\mathbb{C}}\{\varphi_i \mid -\theta_i = \alpha\}.\)

Therefore,

\(\Omega_f^{\ge \alpha} = \text{Span}_{\mathbb{C}}\{\varphi_i \mid -\theta_i \ge \alpha\}.\)

The inclusion \(\sigma_P(\Omega_f^{\ge \alpha}) \subset \widehat{\mathbb{H}}^{\ge \alpha}\) is a direct consequence of the above formula.

Suppose that there exists a homogeneous opposite subspace \(P\) for which \(\theta_P\) is a Hodge grading operator, and the image of \(\sigma_P\) is in \(\mathbb{H}_+(f, \mathbb{C})\). Let \(Q\) be another opposite subspace for which \(\theta_Q\) is a Hodge grading operator. Let \(\{v_i\} \subset \sigma_P(\Omega_f)\) and \(\{w_i\} \subset \sigma_Q(\Omega_f)\) be bases corresponding to eigenbases of respectively \(\theta_P\) and \(\theta_Q\). Since the eigenvalues of \(\theta_P\) and \(\theta_Q\) counted with multiplicities coincide, we may assume that \(v_i, w_i \in \widehat{\mathbb{H}}_+^{\alpha_i}\). We get that

\(w_j = \sum_{i=1}^N v_i R_{ij}(z), \quad R_{ij} \in \mathbb{C}[[z]].\)

Applying to both sides \((z\nabla_{\partial/\partial z} - \alpha_j)^r\) with \(r \gg 0\) such that the LHS is 0, we get that if \(R_{ij}(z) \neq 0\), then \(\alpha_j - \alpha_i\) is a non-negative integer and \(R_{ij}(z) \in \mathbb{C}^{\ge \alpha_j - \alpha_i}\). In other words, \(w_j\) is a finite linear combination of terms of the type \(v_i z^k\) with \(k \in \mathbb{Z}_{\ge 0}\). Since we assumed that \(v_i \in \mathbb{H}_+(f, \mathbb{C})\) we get that \(v_i z^k \in \mathbb{H}_+(f, \mathbb{C})\) as well, so \(w_i \in \mathbb{H}_+(f, \mathbb{C})\).

The existence of a single homogeneous subspace \(P\) for which \(\theta_P\) is a Hodge grading operator is a very non-trivial fact. M. Saito (see [15]) proved that the splittings of Steenbrink's mixed Hodge structure on the vanishing cohomology of \(f\) are in one-to-one correspondence with the set of opposite subspace \(P\) for which \(\sigma_P\) is a good section. This correspondence was studied further by C. Hertling in [8]. He proved that Steenbrink's mixed Hodge structure has a polarizing form, i.e., it is a Polarized Mixed Hodge Structure (PMHS), and introduced the notion of an *opposite filtration* for a PMHS (see Definition 10.19 in [8]). If we take an opposite subspace \(P\) corresponding to an opposite filtration for the PMHS, then the operator \(\theta_P\) is automatically diagonalizable and the commutation relation \([\theta_P, \rho] = -\rho\) follows from Theorem 11.9, part d) in [8].

The argument in the above theorem allows us to classify all homogeneous opposite subspaces \(P\) for which \(\theta_P\) is a Hodge grading operator. The classification can be stated as follows: Let us introduce the following bilinear form

\(S(a,b) := \langle a, e^{-x_1 \theta} e^{x_2 \theta} b \rangle, \quad a, b \in \Omega_f.\)

where \((, ) = K_f^{(0)}(, )\) is the residue pairing and \(\theta \in \text{End}(\Omega_f)\) is the grading operator associated with the Steenbrink spectrum, i.e.,

\(\theta(\varphi) := -\alpha \varphi, \quad \text{for } \varphi \in \Omega_f^\alpha.\)

Let \(\text{Aut}(\Omega_f^{\bullet \bullet}, S, \rho)\) be the group of all \(g \in \text{End}(\Omega_f)\) satisfying the following conditions:

- (i) \(g(v) \in v \oplus \Omega_f^{<\alpha}\) for all \(v \in \Omega_f^\alpha\).
- (ii) \(S(ga, gb) = S(a, b)\) for all \(a, b \in \Omega_f\).
- (iii) \([g, \rho] = 0\).

The definition of the group \(\text{Aut}(\Omega_f^{\bullet \bullet}, S, \rho)\) can be stated equivalently using Givental's symplectic space formalism associated with \(\Omega_f[[z]]\). Namely, an element \(g \in \text{End}(\Omega_f)\) belongs to \(\text{Aut}(\Omega_f^{\bullet \bullet}, S, \rho)\) if and only if

- (i) \(R_g(z) := z^\theta g z^{-\theta}\) has the form \(R_g(z) = 1 + R_{g,1}z + R_{g,2}z^2 + \cdots\).
- (ii) \(R_g(z)\) is a symplectic transformation: \(R_g(z)R_g(-z)^T = 1\).
- (iii) \([R_g(z), \rho] = 0\).

### PROPOSITION 3.7. The group \(\text{Aut}(\Omega_f^{\bullet \bullet}, S, \rho)\) acts transitively on the space of homogeneous opposite subspaces \(P\) whose grading operator \(\theta_P\) is a Hodge grading operator. The action is given by the following formula:

\(g \cdot P := \bar{\sigma}_P \circ R_g(z) \circ \bar{\sigma}_P^{-1}(P) = \bar{\sigma}_P \circ R_g(z) (\Omega_f[z^{-1}]z^{-1}).\)

### REMARK 3.8. The above proposition and Lemma 10.21 in [8] proves that there exists a one-to-one correspondence between the set of opposite subspaces whose grading operator is a Hodge grading operator and the set of opposite filtrations to the Hertling-Steenbrink's PMHS on the vanishing cohomology of the Milnor fiber of \(f\).

The Frobenius structures corresponding to Hodge grading operators can be used to define a set of total ancestor potentials. Since the group \(\text{Aut}(\Omega_f^{\bullet \bullet}, S, \rho)\) acts on the opposite subspaces, it also acts on the set of total ancestor potentials. Let us describe this action. To begin with, let us recall that according to M. Saito [15] the smallest spectral number \(\alpha_1\) in the Steenbrink spectrum has multiplicity 1, that is, \(\dim \Omega_f^{\alpha_1} = 1\). Suppose that \(\omega \in \Omega_f^{\alpha_1} \setminus \{0\}\) and that \(P \subset \mathbb{H}_+\) is a homogeneous opposite subspace whose grading operator \(\theta_P\) is a Hodge grading operator. Let \(v = (v_1, \dots, v_n)\) be a row vector whose entries \(v_i\) form a basis of \(\sigma_P(\Omega_f) = \mathbb{H}_+ \cap zP\). The Frobenius structure of Li-Saito (see Proposition 3.2) is analytic. Therefore, we can define the total ancestor potential \(\mathcal{A}_{\text{anc}, f}(\hbar, \mathbf{q})\) for all \(t \in B \setminus K\). Note that in order to define the total ancestor potential (see formula (1.1)) we have to choose a basis of flat vector fields. We make such a choice
