+   (iii) Each transition system has a unique normal form (up to isomorphism) with respect to the rewriting system.

Suppose that a transition system g has two normal forms with respect to the rewriting system, say h and h'. Then, by item (i) above this means that h and h' are transition system normal forms. From property (8.4.1), it follows that g <->_rb h and g <->_rb h'. Therefore, also h <->_rb h'. Thus, by Lemma 8.4.7, h >= h'.

Now, the following property can be proven.

# Lemma 8.4.12 Every rewrite step corresponds to a proof in the theory. For any transition systems g and h,

if g -> h, then BSP_T(A) |- (g) = (h).

Proof The rewriting of g into h is due to either the contraction of double states or the contraction of a manifestly inert transition. Suppose that the states involved are s and t. Transition system h is obtained from g by moving all incoming transitions of s to t and by removing s. Let R be the bijection between the states of g minus s and the states of h mentioned in Definition 8.4.9 (Rewriting system). It can be shown that BSP_T(A) |- a(s) = a.(t) = a.(R(t)) for any a in A_T. This is trivial for the case that s and t are a pair of double states since the outgoing transitions of s and t have the same label and target states, also R(t) has the same outgoing transitions up to isomorphism of states, and s, t, and R(t) have the same termination options. For the case that s -> t is a manifestly inert transition, all outgoing transitions of s are also outgoing transitions of t. Then, BSP_T(A) |- a(s) = a.(t, (t) + p) and BSP_T(A) |- (t) = p + q, where p is the result of applying (t) s to without this manifestly inert transition and where q represents the outgoing transitions of t. Then, BSP_T(A) |- a(s) = a.(t, (t) + p) = a.(t, (p+q) + p) = a.(p+q) = a.(t). Since R(t) is isomorphic to t, also in this case, it follows by Corollary 8.4.11 BSP_T(A) |- a(s) = a.(t) = a.(R(t)) for any a in A_T.

For states v that are not in between the root state g and state s, obviously (v) == (R(v)), i.e., the terms are syntactically equal (and hence derivably equal). For any other state v (excluding s), by induction on the distance from state s, it can be proven that BSP_T(A) |- (v) = (R(v)).

+   The distance between v and s is one. Assume, [w↓] denotes 1 if w is a terminating state, and 0, otherwise. Then,