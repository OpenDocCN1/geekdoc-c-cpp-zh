
## Exercises

- 10.6.1 Extend the process theory presented in this section with sequential composition and with parallel composition. Provide term models.

- 10.6.2 Consider the calculations for the Alternating-Bit Protocol in Section 7.8. Replace the data set D employed in that section by the set of natural numbers N, and redo the calculations, using the axioms introduced in the present section.

- 10.6.3 Consider the Fibonacci sequence defined by F(0) = 0, F(1) = 1, and for all n ∈ N, F(n + 2) = F(n + 1) + F(n). Give a simple imperative program to compute the n-th Fibonacci number F(n), for n ∈ N, and provide it with a semantics in line with Example 10.6.7 (Program semantics).

## 10.7 Bibliographical remarks

Most of this chapter is based on (Baeten & Bergstra, 1997). Guarded commands originate from (Dijkstra, 1976). They were first treated in a process-algebraic context in (Ponsé, 1992). The treatment of choice quantification in this chapter is based on (Luttik, 2002). State operators were first introduced in (Baeten & Bergstra, 1988).

Parameterizing processes and actions with data is an essential feature of specification languages. Many process specifications are written in the language PSF, see (Mauw & Veltink, 1993). The language μCRL (Groote & Ponsé, 1995) with its accompanying toolkit has been used extensively in the specification and verification of systems by means of process algebra. Recently, the language and toolkit are superseded by mCRL2, see (Groote et al., 2006). This chapter also provides the basis for the hybrid process algebra of (Bergstra & Middelburg, 2005), and further work in (Khadim, 2008).

## 11 Features

The various chapters so far have introduced the basics of process-algebraic reasoning, including essential concepts such as recursion, parallel composition, and abstraction, and several extensions of this basic framework with time, data, and state. This one-but-last chapter introduces two more extensions, to reason about priorities and probabilities, and elaborates briefly on mobility and variants of parallel composition in Sections 11.3 and 11.4.

### 11.1 Priorities

In order to specify certain applications, it is useful to be able to restrict the non-determinism in process descriptions, by allowing certain actions to have priority over others in a choice context. A priority mechanism has proved itself useful in the following circumstances:

- (i) when describing interrupts and disruptions, where the normal execution of a system is pre-empted by an event that has priority;
- (ii) when giving semantics to certain features of programming languages such as interrupt or error handling mechanisms;
- (iii) when timing is involved, when some events may not happen prematurely and other events may need to happen as soon as possible (maximal progress);
- (iv) when describing scheduling algorithms.

This section introduces a priority mechanism in the equational and operational frameworks introduced in earlier chapters. Assume that certain actions have priority over other actions. This is expressed by assuming there is some (irreflexive) partial ordering < on the set of actions A. For simplicity, consider this partial ordering to be fixed. This means the priority is static. Alternatively, it is possible to specify that, given a certain partial ordering, executing a certain action leads to another partial ordering (dynamic priority). This possibility is not considered here, but can be developed using concepts such as the effect function from the previous chapter.

Thus, assume a partial ordering < on the set of actions A. This means the following properties are satisfied:

- (i) for all a, b ∈ A, at most one of a < b, b < a, a = b is the case;
- (ii) relation < is transitive, i.e., for all a, b, c ∈ A, a < b and b < c implies a < c.

When a < b, then b has priority over a. Priority relation < is a parameter of the process theory to be defined, BSPθ(A, <), BSP(A) with priorities.

The idea is to define an operator θ that enforces priorities, i.e., if a < b and a < c and b and c are not related by the priority relation, then the following identities are expected to hold, for any processes x and y, θ(a.x + b.y) = b.y, θ(a.x) = a.x, θ(a.x + c.y) = c.y but θ(b.x + c.y) = b.x + c.y(b). When the priority operator is applied to a system of communicating processes, it can be assumed to describe global priorities; when it is applied to separate components of a communication network, it describes local priorities.

It is not straightforward to come up with an axiomatization of the priority operator θ. As in the case of the parallel-composition operator, there is a need for an auxiliary operator. This auxiliary operator is obtained by turning the priority operator into a binary operator. To understand the intuition behind the binary priority operator, observe the two roles of x in a term θ(x). Term x specifies both the high-priority behavior and the low-priority behavior pre-empted by the high-priority behavior. The binary priority operator, -θ-, preserves these two roles. Intuitively, in xθy, term y specifies which behaviors have high priority, filtering all summands of x that are prioritized by a summand of y, turning those low-priority summands of x into 0. The axiomatization of the binary priority operator is straightforward. Table 11.1 presents theory BSPθ(A, <-).

The term deduction system for theory BSPθ(A, <-) is given in Table 11.2. The operational rules in Table 11.2 capture the intuitive behavior of priorities and are not difficult to understand: an action a can be executed when no action with priority can be executed. Notice that this term deduction system contains negative premises.

The equational theory given in Table 11.1 is sound and ground-complete for the term model induced by the term deduction system of Table 11.2. Meta-theory in the style of Chapter 3 that can cope with negative premises and that allows to establish the ground-completeness result is developed in (Verhoef, 1994). A ground-completeness proof in a slightly different setting can be found in (Baeten et al., 1986).

BSP(\(\theta\), A, <-)
BSP(A)
unary: \(\theta\); binary: .<- .
x, y, z:

| Rule | Axiom | Rule | Axiom |
| :--- | :--- | :--- | :--- |
| PR10 | \(\theta(x) = x \theta(x)\) | PR14 | \(a.x \theta(1) = a.\theta(x)\) |
| PR11 | \(0 \theta x = 0\) | PR15 | \(a.x \theta b.y = 0\) if \(a < b\) |
| PR12 | \(1 \theta x = 1\) | PR16 | \(a.x \theta b.y = a.\theta(x)\) if \(a \neq b\) |
| PR13 | \(a.x \theta 0 = a.\theta(x)\) | PR17 | \((x + y) \theta z = x \theta z + y \theta z\) |
| | | PR18 | \(x \theta (y + z) = (x \theta y) \theta z\) |

Table 11.1. The process theory BSP(\(\theta\), A, <-) (with \(a, b \in A\)).

TDS(BSP(\(\theta\), A, <-))
TDS(BSP(A)):
unary: \(\theta\); binary: .<- .
x, x', y:

| Premise | Conclusion |
| :--- | :--- |
| \(x /|\) | \(x \xrightarrow{a} x'\) for all \(b \in A\) with \(a < b, x /|\) |
| \(\theta(x) /|\) | \(\theta(x) \xrightarrow{a} \theta(x')\) |
| \(x /|\) | \(x \xrightarrow{a} x'\) for all \(b \in A\) with \(a < b, y /|\) |
| \(x \theta y /|\) | \(x \theta y \xrightarrow{a} \theta(x')\) |

Table 11.2. Term deduction system for BSP(\(\theta\), A, <-) (with \(a \in A\)).

Occurrences of the two priority operators can be eliminated from closed BSP(A, <-)-terms, resulting in closed BSP(A)-terms. BSP(\(\theta\), A, <-) is a conservative ground-extension of BSP(A).
The following two propositions list some expected identities for the unary priority operator \(\theta\) that are derivable from the defining axiom for \(\theta\) and the axioms for the binary priority operator of theory BSP(\(\theta\), A, <-), either for arbitrary terms or for closed terms.

- **Proposition 11.1.1 (Identities)** The following equations are derivable from BSP(\(\theta\), A, <-).
-  
- (i) \(\theta(0) = 0\);
- (ii) \(\theta(1) = 1\);
- (iii) \(\theta(a.\theta(x)) = a.\theta(x)\);
- (iv) \(\theta(x + y) = \theta(x) \theta y + \theta(y) \theta x\);
