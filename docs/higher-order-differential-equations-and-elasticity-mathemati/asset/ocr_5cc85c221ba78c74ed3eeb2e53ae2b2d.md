of a thin elastic plate (subsection 6.7.14) may be considered: (i) in the general case when the boundary is a closed regular curve with arbitrary shape (Example 10.13) using the boundary integral in (6.453a); (ii–iii) simpler methods (subsection 6.7.12) can be used in the particular cases of straight or circular boundaries (subsection 6.7.13) covering also some cases of arbitrary boundaries (subsection 6.7.14).

# 6.7.12 Clamped, Pinned, and Free Boundaries

The three most common boundary conditions (problem 258) for the weak linear bending of an elastic plate:

boundary { ζ = 0 = ∂nζ; clamped, (6.460a,b) ζ = 0 = Mn; pinned or supported, (6.460c,d) Mn = 0 = Nn; free, (6.460e,f) }

are: (i) clamped (Figure 6.23a), that is with zero displacement (6.460a) and slope (6.460b); (ii) supported (Figure 6.23b) or pinned (Figure 6.2c), with zero displacement (6.460c) and stress couple (6.460d); and (iii) free boundary (Figure 6.23d), with zero stress couple (6.460e) and zero turning moment (6.460f). Thus, the boundary conditions (i–iii) in (6.460a–f) involve: (a) displacement; (b) slope; (c) stress couple; and (d) turning moment. All four (a–d) are considered next in turn at the boundary. For a plate problem 259 occupying a domain C with arbitrary shape (Figure 6.24a) with regular boundary ∂C, the transverse deflection is a function of the Cartesian coordinates (6.461a), and the boundary curve (6.459b) is specified by the arc length s as a function of the angle θ of the normal with the x-axis, with the derivative specifying the radius of curvature (6.43b) ≡ (6.461c) that is the inverse of the curvature (6.461d):

D: z = ζ(x, y); ∂D: s(θ) ∈ C¹(∂C), R = ds/dθ = 1/k. (6.461a–d)

The unit normal (6.462a) [tangent (6.462c)] to the boundary specify the normal (6.462c) [tangential (6.462d)] derivatives:

n = {cos θ, sin θ}: ∂n = n.∇ = cos θ ∂x + sin θ ∂y, (6.462a, b) s = {-sin θ, cos θ}: ∂s = s.∇ = -sin θ ∂x + cos θ ∂y, (6.462c, d)

where θ is the angle of the normal with a fixed direction like the x-axis (Figure 6.24a). The relation between the normal (6.462b) and tangential (6.462d) derivatives