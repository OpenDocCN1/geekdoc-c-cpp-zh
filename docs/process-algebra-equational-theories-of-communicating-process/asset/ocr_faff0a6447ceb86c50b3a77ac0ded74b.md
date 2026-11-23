and For any closed terms \( p, q \in C(\Sigma_2) \), \( T_2 \vdash a(s, q(q)) = a(s(p), q) \). (2.2.8)

Both these properties can be proved using Proposition 2.2.20 and structural induction on basic terms (or (2.2.2)). Since the proofs are straightforward, they are deferred to the exercises. The proof of the commutativity property for basic terms is now as follows. Let \( p_1, q_1 \in B(\Sigma_1) \). The proof goes via induction on the structure of basic term \( q_1 \).

**(Base case)** Assume that \( q_1 \equiv 0 \). Using (2.2.7), it follows that \( T_2 \vdash a(p_1, 0) = p_1 = a(0, p_1) \).

**(Inductive step)** Assume that \( q_1 \equiv s(q_2) \) for some \( q_2 \in B(\Sigma_1) \). Assume that the desired commutativity property holds for term \( q_2 \), i.e., assume that \( a(p_1, q_2) = a(q_2, p_1) \). Using (2.2.8), it follows that \( T_2 \vdash a(p_1, q_1) = a(p_1, s(q_2)) = s(a(p_1, q_2)) = s(a(q_2, p_1)) = a(q_2, s(p_1)) = a(s(q_2), p_1) = a(s(q_2), p_1) = a(q_1, p_1) \).

By induction, it may be concluded that (2.2.6) is true for all basic \( \Sigma_1 \)-terms.

In the remainder, to improve readability, the distinction between base cases and inductive steps in structural-induction proofs is not always made explicit.

# Exercises

+   2.2.1 Consider the equational theory \( T_1 = (\Sigma_1, E_1) \) of Example 2.2.5. Give a proof tree for the fact \( T_1 \vdash m(s(0), s(0)) = s(0) \).

+   2.2.2 Consider again equational theory \( T_1 \) of Example 2.2.5. Is it true that \( T_1 \vdash a(s(0), s(0)) = s(0) \)? Can you prove your answer via equational logic (see Definition 2.2.8 (Derivability))? Motivate your answer.

+   2.2.3 Consider the following equational theory:

| | |
|---|---|
| Fun unary: F; | |
| x; | |
| F(F(x)) = x | E1 |
| F(F(F(F(F(x))))) = x | E2 |

Show that for all (open) terms \( t \), Fun \( \vdash F(t) = t \).

+   2.2.4 Prove property (2.2.3) in Example 2.2.11. (Hint: use natural induction and property (2.2.2) in Example 2.2.11.)

+   2.2.5 Prove Proposition 2.2.20. (Hint: see Examples 2.2.11 and 2.2.13, and Exercise 2.2.4.)