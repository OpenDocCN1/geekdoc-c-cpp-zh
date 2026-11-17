# 6.1.7 Beam with One Clamped and One Pinned Support

In the case (Figure 6.3c) of one clamped (6.26a, b) ≡ (6.43a, b) and one pinned (6.36c, d) ≡ (6.43c, d) support the boundary conditions are:

\(\zeta_2(0) = 0 = \zeta'_2(0), \qquad \zeta_2(L) = 0 = \zeta''_2(L). \quad (6.43a-d)\)

In the linear case (6.18) using (6.43a, b) leads to (6.44a, b) ≡ (6.27a, b) and hence to (6.27c). Substituting (6.27c) in the two remaining boundary conditions (6.43c, d) leads to (6.44c):

\(A + C = 0 = B + pD: \quad \begin{bmatrix} \cos(pL) - 1 & \sin(pL) - pL \\ \cos(pL) & \sin(pL) \end{bmatrix} \begin{bmatrix} C \\ D \end{bmatrix} = 0. \quad (6.44a-c)\)

If \(C = 0 = D\) then \(A = 0 = B\) and a trivial solution (6.18) results \(\zeta = 0\). Thus a non-trivial solution requires that \((C, D) \neq (0, 0)\) do not both vanish, and the determinant of the matrix in (6.44c) must vanish:

\(0 = [1 - \cos(pL)] \sin(pL) + \cos(pL) [\sin(pL) - pL \cos(pL)] = \sin(pL) - pL \cos(pL), \quad (6.45a, b)\)

leading to (6.45a), which is a transcendental equation (6.45b) ≡ (6.46a):

\(\tan(p_{2,n} L) = p_{2,n} L: \quad n\pi < p_{2,n} L < (n + \frac{1}{2})\pi, \quad \pi < p_{2,1} L < \frac{3\pi}{2}, \quad (6.46a-c)\)

whose roots (Panel 6.1) lie in the range (6.46b), excluding the trivial root \(pL = 0\). The smallest root of (6.46a) lies (6.46b) in the range (6.46c) corresponding to a critical buckling load:

\(-T_1 = \frac{4\pi^2 EI}{L^2} > \frac{9\pi^2 EI}{4L^2} > EI(p_{2,1})^2 = -T_2 > \pi^2 \frac{EI}{L^2} = -T_3, \quad (6.47a, b)\)

that is larger (6.47b) than in the pinned case (6.39c) and smaller (6.47a) than in the clamped case (6.31c). The precise value (6.48a) of the smallest positive root of (6.46a) is 4.494 radians, corresponding to the angle \(257.5^\circ\) in the range \(180^\circ < p_{2,1} L < 270^\circ\) in (6.46c) in agreement with 0, in the Panel 6.1, and leads to the critical buckling load (6.48b):

\(p_{2,1} L = 4.494 \text{ rad} = 257.5^\circ = a: -T_2 = EI(p_{2,1})^2 = \frac{EIa^2}{L^2} = 20.196 \frac{EI}{L^2} = 2.046\pi^2 \frac{EI}{4L^2}, \quad (6.48a-c)\)