
## A Note on the extrinsic phase Space path Integral Method for quantization on Riemannian Manifold Particle Motions - An application of Nash Embedding Theorem

Through the use of Nash embedding for Riemannian smooth manifolds, we propose a constrained phase space path integral for quantization of one particle motion in Riemannian manifold.

### 11.1 Introduction

The subject of writing path integral representations for describing the quantum propagation of particles (spinorial or scalar) in Riemannian Manifolds remains as a central theme on the search of consistent framework for the quantization of the gravitation. In last decades, we have seen the appearance of several important studies on the subject. However all these works make full recourse to the intrinsic geometrical properties of the Riemann Manifold where the propagation is supposed to take place (see [1]-[4] for a short sample list of references).

In this note we propose a somewhat different path integral quantization geometrical framework, based on a deep theorem due to Nash that asserts roughly that every Riemannian metric in a given d-dimensional \(C^\infty\)-manifold \(\{M, g_{\mu\nu}(x)\}\) can be always obtained from an immersion \(f^A : M \rightarrow R^{S(d)} (f^A \in C^1(M)\) and rank \(D_z f^A = d\)) in a suitable Euclidean space is strictly greater than \(d\) (\(S(d) \ge 2d - 1\)) ([5],[6]). As a consequence one can foreseen to write the metric field \(g_{\mu\nu}(x)\) as

$$ g_{\mu\nu}(x) = \sum_{A=1}^{S(d)} \frac{\partial f^A}{\partial x^\mu} \frac{\partial f^A}{\partial x^\nu} \stackrel{\text{def}}{=} \frac{\partial f^A}{\partial x^\mu} \frac{\partial f_A}{\partial x^\nu} \qquad (11.1) $$

Here \(\{x\} \in Dom(f^A)\), a point of \(R^{S(d)}\) (containing in its turn the manifold chart of \(M\) which \(x\) belongs for). Note that eq. (11.1) is a non-linear first order set of Partial Differential Equations for \(f^A(x^\gamma)_{\gamma=1,\dots,d}\) with the source term \(g_{\mu\nu}(x)\) given explicitly as input.

### 11.2 The Phase Space Path Integral Representation

So, let us start our analysis by re-writing the Lagrangian for free-motion on the manifold in terms of the new extrinsic coordinates.

$$ \overbrace{\mathcal{L}(X^\gamma, \dot{X}^\gamma)}^{\mathcal{L}(Q^A, \dot{Q}^A)} = \overbrace{\frac{1}{2} M g_{ij}(X^\mu(\sigma)) \left( \frac{\partial X^i}{\partial Q^A} \frac{\partial X^j}{\partial Q^B} \right) (\sigma)}^{\frac{1}{2} M \delta_{AB} \left( \frac{dQ^A}{d\sigma} \frac{dQ^B}{d\sigma} \right) (\sigma)} \quad (11.2) $$

where the new particle "extrinsic" coordinates are given explicitly by

$$ X^A(\sigma) = f^A(X^1(\sigma), ..., X^d(\sigma)) \quad (11.3) $$

with \(A = 1, ..., S(d)\) and we suppose besides that the inverse functional relations hold true (the usual inverse theorem ([2]) of advanced calculus is supposed to be at least locally applicable]. Namely:

$$ X^i(\sigma) = G^i(Q^A(\sigma)) \quad (11.4) $$

plus \((S(d) - d)\) smooth constraints on the motion, when viewed on the non-constrained (absolute inertial) reference system \(R^{S(d)}\)

$$ \Phi^\ell(Q^B) = 0 \quad \ell = 1, ..., S(d) - d. \quad (11.5) $$

At the classical level, the intrinsic free motion in the Riemannian Manifold \((M, g_{\mu\nu}(x))\) as given by eq. (11.2) is entirely equivalent to the classical motion in the extrinsic space \(R^{S(d)}\) but now in the full presence of constraints given by eq. (11.5).

We have thus that the Free-Manifold Motion equation

$$ \begin{cases} \frac{d}{dt} \left\{ \frac{\partial \mathcal{L}}{\partial (\dot{X}^i)} \right\} = \frac{\partial \mathcal{L}}{\partial X^i} \ X^i(\sigma) = A^i = \vec{A} \ X^i(\sigma) = B^i = \vec{B} \end{cases} \quad (11.6) $$

is mathematically equivalent to the motion now under constraints ([4]; pages 45-51) in the extrinsic Euclidean Space \(R^{S(d)}\). We have thus the new set of Euler-Lagrange equations on the ambient space \(R^{S(d)}\)

$$ \left( \frac{d}{dt} \left\{ \frac{\partial L}{\partial \dot{Q}^A} \right\} - \frac{\partial L}{\partial Q^A} \right) = \left( \sum_{\ell=1}^{S(d)-d} \lambda(Q^B, \sigma) \left\{ \frac{\partial \Phi^\ell}{\partial Q^A}(Q^B, \sigma) \right\} \right) \quad (11.7) $$

where the Lagrange undetermined multipliers \(\lambda(Q^B, \sigma)\) are functions of general co-ordinates \((Q^B)\) and of the time \(\sigma\) also. They are determined from the constraints, at least locally in suitable manifold charts

$$ \sum_{\ell=1}^{S(d)-d} \left( \frac{\partial \Phi^\ell}{\partial Q^A} \cdot \delta Q^A \right) \equiv 0. \tag{11.8} $$

Note that the set of equations eq. (11.7)-eq. (11.8) must be added with the initial conditions

$$ Q^A(0) = f^A(\vec{A}) \quad \dot{Q}^A(0) = (\nabla f(\vec{A}), \vec{B})_{R^{S(d)-d}}. \tag{11.9} $$

Let us pass now to our proposed phase-space path integral for quantization of this constraint classical system in \(R^{S(d)}\) (eq. (11.2)-eq. (11.5)). So, let us briefly display those basic results on Hamiltonian constraints path integral framework ([5]).

Firstly we consider the classical action functional for such a system. It is given by

$$ S = \int_0^T d\sigma \left( \sum_{A=1}^{S(d)} P_A \dot{Q}^A - H(P_A, Q^A) - \sum_{\ell=1}^{S(d)-d} \lambda_\ell(Q^B) \Phi^\ell(Q^B) \right). \tag{11.10} $$

The set of variables \(\{P_A, Q^A\}\) form the phase space \(R^{2S(d)}\) and \(\Phi^\ell\) are constraints. They clearly satisfy the Poisson-algebra closeness property (with all Poisson-algebra structure constants naturally vanishing in our model). Namely through an explicit check:

$$ \{H, \Phi^\ell\}_{PB} = \sum_{A=1}^{S(d)} \left( \overbrace{\frac{\partial}{\partial Q^A} \left( \frac{1}{2} P^B P_B \right)}^{=-P_A} \overbrace{\frac{\partial}{\partial Q^A} \left( \Phi^\ell(Q^A) \right)}^{=\nabla \Phi^\ell} \right) - \left( \frac{\partial}{\partial Q^A} \left( \frac{1}{2} P^B P_B \right) \right) \overbrace{\frac{\partial}{\partial P^A} \left( \Phi^\ell(Q^A) \right)}^{=0} \right) = \left( \frac{d Q^A}{d \sigma} \right) \cdot \nabla \Phi^\ell(Q^A) = \frac{d}{d \sigma} \{ \Phi^\ell(Q^A(\sigma)) \} = 0 \tag{11.11} $$

with also the result

$$ \{\Phi^A, \Phi^B\}_{PB} = 0. \tag{11.12} $$

Here \(\{,\}_{PB}\) denotes the usual operation of taking Poisson-Brackets.

An important result on these quantization frameworks for constraint classical dynamics is that one must fix a sort of “gauge”, just in order to assure us that when one is evaluating physical variables \(\Omega(Q^A, P^A)\) of the system phase-space along the physical trajectories, they do not depend of the choice of Lagrange multipliers, namely: One must have that

\(\{\Omega, \Phi^\ell\}_{PB} = \sum_\ell d_\ell^\Phi \Phi^\ell\) (11.13)

together with

\(\frac{d\Omega}{d\sigma} = \{H, \Omega\}_{PB} + \sum_\ell \lambda_\ell \{\Phi^\ell, \Omega\}.\) (11.14)

This gauge fixing procedure can be achieved-according ref.[5] - by introducing a set of surfaces \(\chi^\ell(Q^A, P^A) = 0\) on the system’s phase space satisfying the conditions below written

- a) \(\{\chi^\ell, \chi^k\}_{PB} = 0\) (11.15)
- b) \(det \left[ \left\{ \{\chi^\ell, \Phi^r\} \right\}_{PB} \right]_{r=1,...,S(d)-d \atop \ell=1,...,S(d)-d} \neq 0.\) (11.16)

If this is the case, which always happens in our case as can be easily seen, one can perform a canonical transformation which turns the gauge fixing functions \(\chi^\ell(Q^A, P^A) \equiv \pi^\ell\) into new canonical momenta. Let thus, \(Q^i\) be the coordinates conjugate to \(\pi^\ell\) and \(Q^*, P^*\) the remaining set of canonical variables. Note that we can always solve the system \(\Phi^\ell = 0\), and find \(Q^a = Q^a(Q^*, \pi^*)\). So the constraint conditions \(\Phi^\ell = 0\) and the supplementary conditions \(\chi^\ell\) define the new physical phase space \(\Gamma^*\). And within \(\Gamma^*\), we have that

\(\pi^\ell \equiv 0 \quad \ell = 1, ..., S(d)-d\)
\(Q^a = Q^a(Q^*, \pi^*).\) (11.17)

The main result ([8]) to be fully used in our study is the following: The matrix element of the quantum mechanical evaluation operator is explicitly given by the following phase-space path-integral (we have re-introduced a potential \(V(X^i) \equiv \tilde{V}(Q^A)\) into the motion Lagrangian without further mathematical complication)

$$ \left\langle \left( Q_{out}^A, T \right) \left| \exp \left( \frac{iH}{\hbar} T \right) \right| \left( Q_{in}^A, 0 \right) \right\rangle = \int \exp \left\{ \frac{i}{\hbar} \int_0^T d\sigma \left( \sum_{A=1}^{S(d)} P_A \dot{Q}^A - \overbrace{H(P_A, Q^A)}^{P^B P_B + \tilde{V}(Q^A)} \right) (2\pi)^{S(d)-d} \right. \times \left[ \left( \det \left[ \{ \chi^i, \Phi^r \} \right]_{\ell=1, \dots, S(d)-d \atop r=1, \dots, S(d)-d} \right) \times \prod_{\ell=1}^{S(d)-d} \delta \left( \chi^\ell(Q^A, P^A) \right) \right. \times \delta \left( \Phi^r(Q^A) \left( \prod_{\ell=1}^{S(d)} D^{F'}[Q^i(\sigma)] D^{F'}[P^i(\sigma)] \right) \right) \times \delta^{S(d)(d)} \left( Q^A(0) - Q_{in}^A \right) \delta^{S(d)(d)} \left( Q^A(T) - Q_{out}^A \right) \Bigg]. \tag{11.18} $$

Note that it appears (at least in our proposal) that there is not an invariant expression in terms of path integral for the matrix elements asked directly into the original manifold variables \((X_{out}^i, T | X_{in}^i, 0)\).

In this approach of ours, through the full use of the Nash Theorem, one can do quantum mechanics in Riemann manifolds only when the intrinsic geometrical setting is viewed as usual holonomic mechanical constraints in the extrinsic space \(R^{S(d)}\) of absolute embedding frame of the metric manifold.

As useful remark, one can prove that the resulting phase-space path integral eq. (11.18) does not depend on the concrete choice of supplementary conditions \(\chi^\ell(Q^A, P^A)\) ([8]).

As a useful point in the original Feynman Lagrangian framework, the Feynman propagation is easily re-written in the extrinsic space in the
