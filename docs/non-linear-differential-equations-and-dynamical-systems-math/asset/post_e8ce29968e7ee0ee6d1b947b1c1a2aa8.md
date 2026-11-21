
$m \to m \pm 2$, so that the solution with even $m = 2r$ (odd $m = 2r + 1$) coefficients have period $\pi (2\pi)$:

$w_1(\theta) = \sum_{r=0}^{\infty} A_{2r} \cos(2r\theta); \quad r > 1: \quad (a - 4r^2) A_{2r} = q(A_{2r+2} + A_{2r-2}), \quad (4.119a-c)$

$w_2(\theta) = \sum_{r=0}^{\infty} A_{2r+1} \cos[(2r+1)\theta]; \quad r \ge 1: \quad [a - (2r+1)^2] A_{2r+1} = q(A_{2r+3} + A_{2r-1}), \quad (4.120a-c)$

$w_3(\theta) = \sum_{r=1}^{\infty} B_{2r} \sin(2r\theta); \quad r > 1: \quad (a - 4r^2) B_{2r} = q(B_{2r+2} + B_{2r-2}), \quad (4.121a-c)$

$w_4(\theta) = \sum_{r=0}^{\infty} B_{2r+1} \sin[(2r+1)\theta]; \quad r \ge 1: \quad [a - (2r+1)^2] B_{2r+1} = q(B_{2r+3} + B_{2r-1}). \quad (4.122a-c)$

Thus the Mathieu equation (4.89) has solutions (problem 91) that are even (4.119a; 4.120a) odd (4.121a; 4.122a) in (4.123a) [(4.123b)] the variable $\theta$:

$w_{1,2}(\theta) = w_{1,2}(-\theta), \quad w_{3,4}(\theta) = -w_{3,4}(-\theta), \quad (4.123a, b)$

$w_{1,3}(\theta) = w_{1,3}(\theta + \pi), \quad w_{2,4}(\theta) = w_{2,4}(\theta + 2\pi), \quad (4.124a, b)$

and with (4.119a; 4.121a) [(4.120a; 4.122a)] period $\pi (2\pi)$ in (4.124a) [(4.124b)]. The recurrence formulas for the coefficients (4.119c; 4.121c) [(4.120c; 4.122c)] hold for $m = 2r \ge 4 (m = 2r + 1 \ge 3)$; the first three relations for the $A_n$ ($B_n$) in (4.116) not included in (4.119a): (4.120a) [(4.121a; 4.122a)] are (4.125a-c) [(4.126a, b)]:

$a A_0 = q A_2, \quad (a - 1) A_1 = q(A_1 + A_3), \quad (a - 4) A_2 = q(2A_0 + A_4), \quad (4.125a-c)$

$(a - 1) B_1 = q(B_3 - B_1), \quad (a - 4) B_2 = q B_4. \quad (4.126a, b)$

In all equations, e.g. (4.118; 4.119c; 4.120c; 4.121c; 4.122c) it is assumed that the coefficients with negative indices (4.127a) are zero (4.127b, c):

$m = 1, 2, 3, \dots : \quad A_{-m} = 0 = B_{-m}. \quad (4.127a-c)$

The proof of (4.125a-c) [4.126a, b] follows from the vanishing of the coefficients of cosines (4.128a) [sines (4.128b)] of lowest order in (4.116):

```
0 = [a - 2q cos(2\theta)] A0 + [(a - 1) cos theta - 2q cos theta cos(2\theta)] A1
+ [(a - 4) cos(2\theta) - 2q cos^2(2\theta)] A2
+ [(a - 9) cos(3\theta) - 2q cos(3\theta) cos(2\theta)] A3
+ [(a - 16) cos(4\theta) - 2q cos(4\theta) cos(2\theta)] A4 + ...
= a A0 - 2q A0 cos(2\theta) + (a - 1) A1 cos theta - q A1 [cos theta + cos(3\theta)]
+ (a - 4) A2 cos(2\theta) - q A2 [1 + cos(4\theta)] + (a - 9) A3 cos(3\theta)
- q A3 [cos theta + cos(5\theta)] + (a - 16) A4 cos(4\theta) - q A4 [cos(2\theta) + cos(6\theta)] + ...
= a A0 - q A2 + [(a - 1) A1 - q(A1 + A3)] cos theta
+ [(a - 4) A2 - q(2 A0 + A4)] cos(2\theta) + ... (4.128a)
```

```
0 = [(a - 1) sin theta - 2q sin theta cos(2\theta)] B1
+ [(a - 4) sin(2\theta) - 2q sin(2\theta) cos(2\theta)] B2
+ [(a - 9) sin(3\theta) - 2q sin(3\theta) cos(2\theta)] B3
+ [(a - 16) sin(4\theta) - 2q sin(4\theta) cos(2\theta)] B4
= (a - 1) B1 sin theta - q B1 [sin(3\theta) - sin theta] + (a - 4) B2 sin(2\theta)
- q B2 sin(4\theta) + (a - 9) B3 sin(3\theta) - q B3 [sin(5\theta) + sin theta]
+ (a - 16) B4 sin(4\theta) - q B4 [sin(6\theta) + sin(2\theta)] + ...
= [(a - 1) B1 + q(B1 - B3)] sin theta + [(a - 4) B2 - q B1] sin(2\theta) + ... (4.128b)
```

The series expansions (4.119a)/(4.120a)/(4.121a)/(4.122a) satisfy the Mathieu differential equation (4.89) by virtue of the recurrence formulas for the coefficients respectively (4.119b, c; 4.125a, c); (4.120b, c; 4.125b); (4.121b, c; 4.126b); (4.122b, c; 4.126a). For the series to converge the Cauchy (subsection I.29.2.1) necessary condition (I.29.16a) must be met, requiring that the coefficients tend to zero for large order:

```
0 = \lim A_{2r} = \lim A_{2r+1} = \lim B_{2r} = \lim B_{2r+1}. (4.128c-f)
```

These conditions are not met for all values of the parameter $a$, but only for a denumerably infinite set of eigenvalues, that are determined next.

## 4.3.9 Denumerable Set of Eigenvalues as Roots of Continued Fractions

The triple recurrence formulas for the coefficients (4.119c)/(4.120c)/(4.121c)/(4.122c) can be written respectively in the form of two-terms fractions (4.129b)/(4.130b)/(4.131b)/(4.132b) starting with (4.129a) $\equiv$ (4.125a)/(4.130a) $\equiv$ (4.125b)/(4.131a) $\equiv$ (4.126b)/(4.132a) $\equiv$ (4.126a):

$aA_0 = qA_2: \qquad \frac{A_{2r}}{A_{2r-2}} = \frac{1}{a - 4r^2/q} - \frac{A_{2r+2}}{A_{2r}}, \qquad (4.129a, b)$

$(a-1)A_1 = q(A_1 + A_3): \qquad \frac{A_{2r+1}}{A_{2r-1}} = \frac{1}{a - (2r+1)^2/q} - \frac{A_{2r+3}}{A_{2r+1}}, \qquad (4.130a, b)$

$(a-4)B_2 = qB_4: \qquad \frac{B_{2r}}{B_{2r-2}} = \frac{1}{a - 4r^2/q} - \frac{B_{2r+2}}{B_{2r}}, \qquad (4.131a, b)$

$(a-1)B_1 = q(B_3 - B_1): \qquad \frac{B_{2r+1}}{B_{2r-1}} = \frac{1}{a - (2r+1)^2/q} - \frac{B_{2r+3}}{B_{2r+1}}, \qquad (4.132a, b)$

Thus the triple recurrence formulas (4.129b)/(4.130b)/(4.131b)/(4.132b) lead (II.19a, b) respectively to the continued fractions (4.133)/(4.134)/(4.135)/(4.136) starting with (4.129a)/(4.130a)/(4.131a)/(4.132a):

$\frac{a}{q} - \frac{1}{(a-4)/q - (a-16)/q - \dots - (a-4r^2)/q - \dots} = \frac{a}{q} - \frac{q}{a-4 - \frac{q^2}{a-16} - \dots - \frac{q^2}{a-4r^2} - \dots} = 0 = \prod_{n=1}^{\infty} [a - c_{1,n}(q)], \qquad (4.133)$

$\frac{a-1}{q} - 1 - \frac{1}{(a-9)/q - \dots} = \frac{a-1}{q} - 1 - \frac{q}{a-9 - \frac{q^2}{a-25} - \dots - \frac{q^2}{a-(2r+1)^2} - \dots} = 0 = \prod_{n=1}^{\infty} [a - c_{2,n}(q)], \qquad (4.134)$

$\frac{a-4}{q} - \frac{1}{(a-16)/q - (a-36)/q - \dots - (a-4r^2)/q - \dots} = \frac{a-4}{q} - \frac{q^2}{a-16 - \frac{q^2}{a-36} - \dots - \frac{q^2}{a-4r^2} - \dots} = 0 = \prod_{n=1}^{\infty} [a - c_{3,n}(q)].$

$\frac{a-1}{q} + 1 - \frac{1}{(a-9)/q - (a-25)/q - \dots - (a - (2r+1)^2)/q - \dots} = \frac{a-1}{q} + 1 - \frac{q^2}{a-9 - \frac{q^2}{a-25} - \dots - \frac{q^2}{a-(2r+1)^2} - \dots} = 0 = \prod_{n=1}^{\infty} [a - c_{4,n}(q)].$

The roots of the continued fractions (4.133)/(4.134)/(4.135)/(4.136) specify the parameter $a$ as a function of $q$ respectively in the recurrence relations (4.119b, c)/(4.120b, c)/(4.121b, c)/(4.122b, c) with (4.125a-c; 4.126a, b). It has been shown that the *Mathieu equation* (4.89) has (problem 91): (i) four solutions as trigonometric series (4.119a; 4.120a; 4.121a; 4.122a) that are even (4.123a) [odd (4.123b)] functions with (4.124a) [(4.124b)] period $\pi(2\pi)$; (ii) in the corresponding recurrence formulas for the coefficients (4.119b, c; 4.125a, c)/(4.120b, c; 4.125b)/(4.121b, c; 4.126b)/(4.122b, c; 4.126a) appear the parameters $(a, q)$; (iii) the convergence of the series requires that the parameters be related by the roots (4.137b) with (4.137a) respectively the continued fraction (4.133)/(4.134)/(4.135)/(4.136);

$p = 1, 2, 3, 4 : a = c_{p,n}(q); w_{p-4}(\theta) = \{ A_0 c_{e2n}(\theta; q), A_1 c_{e2n+1}(\theta; q), B_1 s_{e2n+1}(\theta; q), B_2 s_{e2n+1}(\theta; q) \}$, (4.137a-f)

and (iv) thus there is a denumerably infinite set of solutions depending only on the variable $\theta$ and parameter $q$, namely the *Mathieu cosine (sine) functions* of period $\pi$ in (4.137c) [(4.137e)] and period $2\pi$ in (4.137d) [(4.137f)].

## 4.3.10 Pairs of Mathieu Cosine and Sine Functions

Besides the two pairs of Mathieu cosine and sine functions (4.137c, d) with period $\pi$, and (4.137e, f) with period $2\pi$, it is possible to obtain pairs with period $p\pi$ for all positive integer $p$. All these solutions are incompatible: (i) for different periods; and (ii) between Mathieu cosine and sine functions. The reason is that in each case the set of eigenvalues (4.137a, b) is distinct. Thus only one of the preceding solutions can be used as a particular integral of the Mathieu equation. The general integral requires a second linearly independent particular integral that is obtained subsequently (subsections 9.7.12-9.7.17) in the context of the general theory (section 9.3) of linear differential equations (4.91b) with periodic coefficients (4.91a).

The exact solutions of the Mathieu differential equation (subsections 4.3.7–4.3.9) suggest (subsection 4.3.10) an approximate method (subsections 4.3.11–4.3.20) suitable to study parametric resonance (subsections 4.3.1–4.3.6). For example, consider the Mathieu cosine (4.120a–c; 4.137d) ≡ (4.138a–d) [sine (4.122a–c; 4.137f) ≡ (4.139a–d)] function with period 2π:

```
w_{2,n}(\theta;q) = A_1 \cos \theta + A_3 \cos(3\theta) + ... = A_1 \left[ \cos \theta + \left(\frac{a-1}{q}\right) \cos(3\theta) + ... \right]
= A_1 \left[ \cos \theta + \left[ \frac{c_{2,n}(q)-1}{q} - 1 \right] \cos(3\theta) + ... \right] = A_1 c_{e_{2n+1}}(\theta;q),
(4.138a-d)
```

```
w_{4,n}(\theta;q) = B_1 \sin \theta + B_3 \sin(3\theta) + ... = B_1 \left[ \sin \theta + \left(1 + \frac{a-1}{q}\right) \sin(3\theta) + ... \right]
= B_1 \left[ \sin \theta + \left[ 1 + \frac{c_{4,n}(q)-1}{q} \right] \sin(3\theta) + ... \right] = B_1 s_{e_{2n+1}}(\theta;q),
(4.139a-d)
```

where: (i) the coefficient A_2 (A_3) is related to A_1 (B_1) by (4.125b) ([4.126a]), and all A_{2n+1} (B_{2n+1}) are proportional to A_1 (B_1) leading to (4.138a) ≡ (4.138b) ([4.139a]) ≡ (4.139b); (ii) the eigenvalues c_{2,n} (c_{4,n}) are functions of q specified by the roots of the continued fraction (4.134) ([4.136]) that appear in (4.138c) ([4.139c]); and (iii) each root corresponds to a Mathieu cosine (sine) function of period 2π in (4.138d) ([4.139d]) to within a multiplying constant A_1 (B_1) that can be set to unity.

The lowest-order approximation to the first root of the continued fraction (4.134) ([4.136]) is obtained truncating after the first two terms (4.140a) with upper (lower) sign leading to (4.140b) ≡ (4.140a):

```
\frac{a-1}{q} = \pm 1 \Leftrightarrow a - 1 = \pm q = \mp ha,
(4.140a-c)
```

where (4.90c) was substituted leading to (4.140c). Substituting (4.90b) in (4.140c) ≡ (4.140d) leads to (4.140e):

```
\frac{1}{1+h} = a = \left(\frac{2\omega_0}{\omega_e}\right)^2 \Leftrightarrow \omega_e = 2\omega_0 \sqrt{1 \mp h} = 2\omega_0 \pm \omega_0 h + O(\omega_0 h^2),
(4.140d-f)
```
