# CHAPTER 11:
LINEAR COMPLEMENTARY PROBLEM, AND QUADRATIC,
SEPARABLE, FRACTIONAL, AND GEOMETRIC PROGRAMMING

11.1 a. The KKT system for the given LP is as follows:

-u + A'v = -c
Ax = b
u'x = 0, x ≥ 0, u ≥ 0.

b. The KKT system for the problem given in Part (b) is as follows:

2u₁ - u₂ - u₃ = 1
3u₁ + 2u₂ = -u₄ = 3
2x₁ + 3x₂ + y₁ = 6
-x₁ + 2x₂ + y₂ = 2,
x₁u₃ = 0, x₂u₄ = 0, u₁y₁ = 0, u₂y₂ = 0
x₁ ≥ 0, x₂ ≥ 0, y₁ ≥ 0, y₂ ≥ 0, uᵢ ≥ 0 for i = 1, 2, 3, 4.

Let w = [u₃ u₄ y₁ y₂]ᵀ, z = [x₁ x₂ u₁ u₂]ᵀ, q = [-1 -3 6 2]ᵀ,
and M = [
0 0 2 -1
0 0 3 2
-2 -3 0 0
1 -2 0 0
].

Then the KKT system can be rewritten as the following linear complementarity problem: w - Mz = q, w ≥ 0, z ≥ 0, w'z = 0.

The complementary pivoting algorithm then proceeds as follows:

| | w₁ | w₂ | w₃ | w₄ | z₁ | z₂ | z₃ | z₄ | z₀ | RHS |
|---|---|---|---|---|---|---|---|---|---|---|
| w₁ | 1 | 0 | 0 | 0 | 0 | 0 | -2 | 1 | -1 | -1 |
| w₂ | 0 | 1 | 0 | 0 | 0 | 0 | -3 | -2 | (-1) | -3 |
| w₃ | 0 | 0 | 1 | 0 | 2 | 3 | 0 | 0 | -1 | 6 |
| w₄ | 0 | 0 | 0 | 1 | -1 | 2 | 0 | 0 | -1 | 2 |