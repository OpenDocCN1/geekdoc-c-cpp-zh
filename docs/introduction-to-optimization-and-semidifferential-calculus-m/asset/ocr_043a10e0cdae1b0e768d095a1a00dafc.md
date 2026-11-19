For the norm \( f(x) = \|x\| \) which is convex and Lipschitzian and, more generally, for semiconvex functions,\(^{46}\) the identity \( d_H f(x;v) = \bar{d}_C f(x;v) \) holds. For functions enjoying that property, the nice semidifferential calculus and the chain rule are available and the mapping \( v \mapsto d_H f(x;v) \) is convex and uniformly Lipschizian. But this is not necessarily true for an arbitrary Lipschitzian function. The use of upper or lower semidifferentials involving a limsup or a liminf considerably weakens the nice semidifferential calculus associated with Hadamard semidifferentiable functions. For instance, the basic functional operations take the following form:

\(\bar{d}_C(f+g)(x;v) \le \bar{d}_C f(x;v) + \bar{d}_C g(x;v)\)
\(\bar{d}_C(f \vee g)(x;v) \le \bar{d}_C f(x;v) \vee \bar{d}_C g(x;v),\)

where \( (f \vee g)(x) = \max\{f(x), g(x)\} \). In general, the classical chain rule will not hold for the composition of upper semidifferentiable functions\(^{47}\) and only weaker geometric forms will be available.\(^{48}\)

In practice, the choice of a semidifferential and its associated calculus can be important. It should be sufficiently general to effectively deal with the problem at hand but not too general to retain as many features of the classical differential calculus as possible. On this subject, it is amusing to read what Maurice Fréchet was writing about a notion of differential suggested by Paul Lévy

> ...Lastly the definition due to M. Paul Lévy, not necessarily verifying the theorem of composite functions, is still more general, but for this very reason, perhaps too general. ...\(^{49}\)

# 3.6 Continuity, Hadamard Semidifferential, and Fréchet Differential

In dimension \( n=1 \), Fréchet and Gateaux differentials coincide and correspond to the usual derivative of Definition 2.1(iii) and such functions are continuous by Theorem 2.1.

Example 3.8 shows that, in dimension \( n \ge 2 \), a Gateaux differentiable function is not necessarily continuous. So, it is not the linearity of the semidifferential that causes the continuity of the function. Example 3.7 considers a continuous function that is *Hadamard semidifferentiable*, but not Gateaux differentiable (that is, \( d_H f(x) \) is not linear in \( v \)). It is to preserve the continuity of the function that the stronger notion of Fréchet differential has been introduced.

From Theorem 3.1, it is necessary that the function be Hadamard semidifferentiable to make it Fréchet differentiable and thence continuous. It turns out that only the existence of \( d_H f(x;0) \) is sufficient for the continuity of \( f \) at \( x \).