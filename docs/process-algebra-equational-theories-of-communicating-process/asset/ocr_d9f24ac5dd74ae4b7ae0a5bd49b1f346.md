(ii) Via projections: it is straightforward to see that

(BSP + PR)(A) +
\pi_0(p) = 0,
\pi_1(p) = a.0,
\pi_2(p) = a.\pi_1(b.0 + c.a.1) = a.(\pi_1(b.0) + \pi_1(c.a.1))
= a.(b.0 + c.0),
\pi_n(p) = a.(b.0 + c.a.1) = p (for n \ge 3).

Hence, the projective sequence t(p) equals

([0|..], [a.0|..], [a.(b.0 + c.0)|..], [a.(b.0 + c.a.1)|..],
[a.(b.0 + c.a.1)|..], ...),

which is the same result as was derived in the previous case.

The example shows that the projective sequence corresponding to a bounded-depth closed term (i.e., any closed (BSP + PR)(A)-term, see Theorem 4.5.4 (Bounded depth)) 'converges' in the sense that the projections at some point in the sequence do not change anymore.

# Theorem 5.10.4 (Soundness of (BSP + PR)(A) for I^\infty((BSP + PR)(A)))

Theory (BSP + PR)(A) is a sound axiomatization of the projective limit model I^\infty((BSP + PR)(A)), i.e., I^\infty((BSP + PR)(A)) \models (BSP + PR)(A).

**Proof** It must be shown that I^\infty((BSP + PR)(A)) validates all axioms of (BSP + PR)(A).

Consider Axiom A1, x + y = y + x. Let p_n, q_n, for all n \in \mathbf{N}, be closed (BSP + PR)(A)-terms such that s_1 = ([p_0|..], [p_1|..], [p_2|..], ...) and s_2 = ([q_0|..], [q_1|..], [q_2|..], ...) are projective sequences. It needs to be shown that s_1 +^\infty s_2 = s_2 +^\infty s_1. From the definitions of a projective sequence and an initial algebra, it follows that

s_1 + s_2
= ([p_0|..], [p_1|..], [p_2|..], ...) +^\infty ([q_0|..], [q_1|..], [q_2|..], ...)
\equiv^{\text{cp}} ([p_0|..] + [q_0|..], [p_1|..] + [q_1|..], [p_2|..] + [q_2|..], ...)
=^{\text{rp}} ([p_0 + q_0|..], [p_1 + q_1|..], [p_2 + q_2|..], ...).

Similarly, s_2 +^\infty s_1 \equiv^{\text{rp}} ([q_0 + p_0|..], [q_1 + p_1|..], [q_2 + p_2|..], ...). Obviously, (BSP + PR)(A) \vdash p + q = q + p for any closed (BSP + PR)(A)-terms p and q. This implies that for all n \in \mathbf{N}, (BSP + PR)(A) \vdash p_n + q_n = q_n + p_n, and thus that [p_n + q_n|..] = [q_n + p_n|..]. Hence, s_1 +^\infty s_2 \equiv^{\text{rp}} s_1 +^\infty s_2, completing the proof for Axiom A1.

The other axioms are left as an exercise.

The next step is to show that the projective limit model of (BSP + PR)(A) satisfies recursion principle RDP. For this purpose, it needs to be shown that every recursive specification has a solution in this model. Proposition 5.5.27