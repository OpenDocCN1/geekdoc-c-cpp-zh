action leads to another partial ordering (dynamic priority). This possibility is not considered here, but can be developed using concepts such as the effect function from the previous chapter.

Thus, assume a partial ordering < on the set of actions A. This means the following properties are satisfied:

+   (i) for all a, b ∈ A, at most one of a < b, b < a, a = b is the case;
+   (ii) relation < is transitive, i.e., for all a, b, c ∈ A, a < b and b < c implies a < c.

When a < b, then b has priority over a. Priority relation < is a parameter of the process theory to be defined, BSPθ(A, <), BSP(A) with priorities.

The idea is to define an operator θ that enforces priorities, i.e., if a < b and a < c and b and c are not related by the priority relation, then the following identities are expected to hold, for any processes x and y, θ(a.x + b.y) = b.y, θ(a.x) = a.x, θ(a.x + c.y) = c.y but θ(b.x + c.y) = b.x + c.y(b). When the priority operator is applied to a system of communicating processes, it can be assumed to describe global priorities; when it is applied to separate components of a communication network, it describes local priorities.

It is not straightforward to come up with an axiomatization of the priority operator θ. As in the case of the parallel-composition operator, there is a need for an auxiliary operator. This auxiliary operator is obtained by turning the priority operator into a binary operator. To understand the intuition behind the binary priority operator, observe the two roles of x in a term θ(x). Term x specifies both the high-priority behavior and the low-priority behavior pre-empted by the high-priority behavior. The binary priority operator, -θ-, preserves these two roles. Intuitively, in xθy, term y specifies which behaviors have high priority, filtering all summands of x that are prioritized by a summand of y, turning those low-priority summands of x into 0. The axiomatization of the binary priority operator is straightforward. Table 11.1 presents theory BSPθ(A, <-).

The term deduction system for theory BSPθ(A, <-) is given in Table 11.2. The operational rules in Table 11.2 capture the intuitive behavior of priorities and are not difficult to understand: an action a can be executed when no action with priority can be executed. Notice that this term deduction system contains negative premises.

The equational theory given in Table 11.1 is sound and ground-complete for the term model induced by the term deduction system of Table 11.2. Meta-theory in the style of Chapter 3 that can cope with negative premises and that allows to establish the ground-completeness result is developed in (Verhoef,