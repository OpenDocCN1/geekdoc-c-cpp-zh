+   (ii) \( p(z)K_F(\omega_1, \omega_2) = K_F(p(z)\omega_1, \omega_2) = K_F(\omega_1, p(-z)\omega_2) \).

+   (iii) If \( \xi = \partial/\partial s_a \) or \( \xi = z\partial/\partial z \), then \( \xi K_F(\omega_1, \omega_2) = K_F(\nabla_\xi \omega_1, \omega_2) + K_F(\omega_1, \nabla_\xi \omega_2) \).

+   (iv) Put \( K_F(\omega_1, \omega_2) = \sum_{m=0}^\infty K_F^{(m)}(\omega_1, \omega_2)z^m \). Then

\( K_F^{(0)}(\omega_1, \omega_2) = \frac{1}{(2\pi i)^n} \int_{|F_{s_1}|=\dots=|F_{s_n}|=\epsilon} \frac{\phi_1(x,s)\phi_2(x,s)}{F_{s_1}\cdots F_{s_n}} dx_1 \cdots dx_n, \)

where 
\( \omega_i = (\phi_i(x,s) + O(z))dx_1 \cdots dx_n, \quad i=1,2. \)

# 2.3. Opposite subspaces.

Let \( \widehat{\mathbb{H}}(f, \mathbb{C}) \) be the fiber of the sheaf \( \mathcal{F}(z)|_0 \) at \( 0 \in B \). There is a natural restriction map from the fiber of the sheaf \( p_*\Omega_X \) at 0 to \( \Omega_{\mathbb{C}^n,0}^n \), which induces an isomorphism

\( \widehat{\mathbb{H}}(f, \mathbb{C}) = \Omega_{\mathbb{C}^n,0}^n\langle z \rangle / (zd + df \wedge) \Omega_{\mathbb{C}^n,0}^{n-1}\langle z \rangle. \)

Using the higher residue pairing, we define the following symplectic pairing

\( \Omega(\omega_1, \omega_2) := \text{Res}_{z=0} K_f(\omega_1, \omega_2) dz, \quad \omega_1, \omega_2 \in \widehat{\mathbb{H}}(f, \mathbb{C}), \)

where the residue is understood formally as the coefficient in front of \( dz/z \). Note that

\( \widehat{\mathbb{H}}_+(f, \mathbb{C}) := \Omega_{\mathbb{C}^n,0}^n[z] / (zd + df \wedge) \Omega_{\mathbb{C}^n,0}^{n-1}[z] \)

is a Lagrangian subspace.

# DEFINITION 2.4. A Lagrangian subspace \( P \subset \widehat{\mathbb{H}}(f, \mathbb{C}) \) is said to be

+   a) an opposite subspace if \( \widehat{\mathbb{H}}(f, \mathbb{C}) = \widehat{\mathbb{H}}_+(f, \mathbb{C}) \oplus P \) and \( z^{-1}P \subset P \).
+   b) homogeneous if \( \nabla_{z\partial/\partial z}P \subset P \).

To avoid cumbersome notation, let us put \( \widehat{\mathbb{H}}_+ := \widehat{\mathbb{H}}_+(f, \mathbb{C}) \) and \( \widehat{\mathbb{H}} := \widehat{\mathbb{H}}(f, \mathbb{C}) \).

# PROPOSITION 2.5. If \( P \) is a homogeneous opposite subspace then the following statements hold.

+   a) The projection \( \widehat{\mathbb{H}}_+ \to \widehat{\mathbb{H}}_+/z\widehat{\mathbb{H}}_+ \) has a unique section \( \sigma_P \) such that \( \text{Im}(\sigma_P) = \widehat{\mathbb{H}}_+/zP \).

+   b) Put \( \Omega_f := \widehat{\mathbb{H}}_+/z\widehat{\mathbb{H}}_+ = \Omega_{\mathbb{C}^n,0}^n/df \wedge \Omega_{\mathbb{C}^n,0}^{n-1} \), and let \( \widehat{\sigma}_P : \Omega_f[z] \to \widehat{\mathbb{H}} \) be the unique \( \mathbb{C}[[z]] \)-linear extension of \( \sigma_P \). Then \( \widehat{\sigma}_P \) is an isomorphism and
+   \( \widehat{\mathbb{H}}_+ = \Omega_f[[z]], \quad P = \Omega_f[z^{-1}]z^{-1}. \)

+   c) If \( \{v_i\}_{i=1}^N \) is a basis of \( \widehat{\mathbb{H}}_+ \oplus 2P \), then \( K^{(m)}(v_i, v_j) = 0 \) for all \( m > 0 \) and \( 1 \le i, j \le N \).

+   d) Under \( \widehat{\sigma}_P \), the Gauss-Manin connection takes the form
+   \( z\nabla_{\partial/\partial z} = z \frac{\partial}{\partial z} - z^{-1}\rho - \theta_P, \)

where \( \rho \in \text{End}(\Omega_f) \) is the operator of multiplication by \( f \), and \( \theta_P \in \text{End}(\Omega_f) \) is a linear operator independent of \( z \).

The proof is a direct consequence of the definitions.