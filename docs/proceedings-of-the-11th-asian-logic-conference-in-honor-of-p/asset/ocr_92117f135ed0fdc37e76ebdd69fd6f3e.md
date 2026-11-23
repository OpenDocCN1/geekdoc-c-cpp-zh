# Theorem 8.9 {$\phi : \phi$ is a complete sentence} is complete-$\Pi_1$.

The argument requires some preparation. We begin by recalling the usual Karp-Scott back-and-forth analysis.

# Definition 8.10 If $M$ and $N$ are $	au$-structures, we inductively define $\sim_\alpha$ by:

($M, a$) $\sim_0$ ($N, b$) if $M \models \phi(a)$ if and only if $N \models \phi(b)$ for all atomic $	au$-formulas $\phi$.

For all ordinals $\alpha$, ($M, a$) $\sim_{\alpha+1}$ ($N, b$) if for all $c \in M$ there is $d \in N$ such that ($M, a, c$) $\sim_\alpha$ ($N, b, d$) and for all $d \in N$ there is $c \in M$ such that ($M, a, c$) $\sim_\alpha$ ($N, b, d$)

For all limit ordinals $eta$, ($M, a$) $\sim_eta$ ($N, b$) if and only if ($M, a$) $\sim_\alpha$ ($N, b$) for all $\alpha < eta$.

A classical fact is that ($M, a$) $\sim_\alpha$ ($N, b$) if and only if $M \models \phi(a) \leftrightarrow N \models \phi(b)$ for all formulas $\phi$ of quantifier rank at most $\alpha$.

We say that $\phi$ has Scott rank $\alpha$ if $\alpha$ is the least ordinal such that if $M, N \models \phi$ and ($M, a$) $\sim_\alpha$ ($N, b$) then ($M, a$) $\sim_eta$ ($N, b$) for all ordinals $eta$.

We need to analyze the complexity of $\sim_\alpha$.

# Definition 8.11 Let WO* (the class of pseudo-well-orders) be the set of all linear orders $R$ with domain $\omega$ such that:

+   i) 0 is the R-least element;

+   ii) if n is not R-maximal, then there is y such that xRy and there is no z such that xRz and zRx, we say y is the R-successor of x and write y = s_R(x). If n $
+   eq$ 0 is not an R-successor we say it is an R-limit.

Note that WO*, $s_R(n) = m$ and 'n is an R-limit' are arithmetic.

# Definition 8.12 We say that z is an R-analysis of M and N if

+   i) $z \subseteq \omega 	imes igcup_{n \in \omega} (\omega^n 	imes \omega^n)$;

+   ii) (0, a, b) $\in z$ if and only if $M \models \phi(a) \leftrightarrow N \models \phi(b)$ for all quantifier free $\phi$;

+   iii) if (n, a, b) and mRn, then (m, a, b);

+   iv) ($s_R(n)$, a, b) $\in z$ if and only if for all $c \in \omega$ there is $d \in \omega$ such that (n, a $\frown$ c, b $\frown$ d) $\in z$ and for all $d \in \omega$ there is for $c \in \omega$ such that (n, a $\frown$ c, b $\frown$ d) $\in z$;

+   v) if n is an R-limit, then (n, a, b) $\in z$ if and only if (m, a, b) $\in z$ for all mRn.

Note:

+   • {(z, R, M, N) : 'z is an R-analysis'} is arithmetic.