
TDS(TCPdrt**(A, γ))
TDS(BSP(drt**(A)):

x, x', y, y' ...
x ↓_n y ↓_m
x · y ↓_{n+m}
x ↓_n x'
x · y ↓_n x' · y
x ↓_n y ↓_m
x · y ↓_m x · y'
x ↓_n y ↓_m
x · y ↓_{n+m}
x · y ↓_n
x ↓_n ~n→m
x ↓_n ~n→m
x ↓_0
v(x) ↓_0
x ↓_0 a → x'
v(x) ↓_0 a → x'
x ↓_n
∂_H(x) ↓_n
a ∉ H
x ↓_n a → x'
a ∉ H
x ↓_n ~n→m
∂_H(x) ↓_n ~n→m
x ↓_n y ↓_n
x || y ↓_n
x ↓_n y ↓_n
x || y ↓_n
x ↓_n a → x' y ↓_n
x || y ↓_n a → x' || y
x ↓_n ~n→n
y ↓_n a → y'
x || y ↓_n a → x' || y
x ↓_n a → x' y ↓_n
x || y ↓_n a → x || y'
x ↓_n ~n→n
y ↓_n ~n→n
x || y ↓_n ~n→n
x ↓_n a → x' y ↓_n a → y'
(x || y) ↓_n a → (x' || y')
x ↓_n a → x' y ↓_n b → y'
(x || y) ↓_n c → (x' || y')
x ↓_n ~n→n
y ↓_n ~n→n
x || y ↓_n ~n→n
x ↓_n ~n→n
y ↓_n ~n→n
x || y ↓_n ~n→n
x ↓_{n+m} a → x'
n >> x ↓_m a → x'
x ↓_{n+m}
n >> x || m
x ↓_{n+m}
n >> x ~m→m

Table 9.7. Term deduction system for TCPdrt** >> (A, γ) (with a, b, c ∈ A, n, m ∈ N, and H ⊆ A).

Proof See Exercise 9.7.14.

### Theorem 9.7.8 (Ground-completeness)
Theory TCPdrt** >> (A, γ) is a complete axiomatization, the term model P(TCPdrt** >> (A, γ)) / ≈_i, i.e., for any closed TCPdrt** >> (A, γ)-terms p and q, P(TCPdrt** >> (A, γ)) / ≈_i ⊢ p = q implies TCPdrt** >> (A, γ) ⊢ p = q.

Proof The proof goes along the usual lines, see e.g., Theorem 6.3.9 (Ground-completeness of TSP(A)), but using the generalized operational framework with transition systems with multiple types of transitions and/or state predicates with (Baeten & Verhoef, 1995).

To end this section, it is interesting to observe that the process theory developed in this section is a conservative ground-extension with respect to earlier timed and untimed theories.

### Theorem 9.7.9 (Conservative ground-extension)
Theory TCPdrt* >> (A, γ) is a conservative ground-extension of theory BSPdrt*(A).

Proof The theorem follows from results for the generalized operational framework with transition systems with multiple types of transitions and/or state predicates with (Baeten & Verhoef, 1995).

### Theorem 9.7.10 (Conservative ground-extension)
Theory TCPdrt* >> (A, γ) is a conservative ground-extension of theory TCP(A, γ).

Proof The proof uses a generalization of Proposition 9.6.1 (Timed vs. strong bisimilarity) to closed TCP(A, γ)-terms, and then goes along the same lines as Theorem 9.6.2 (Conservative ground-extension). Alternative proofs use the meta-theory of (Baeten et al., 2005) or the result of Exercise 9.7.4.

### Exercises

- 9.7.1 Prove Proposition 9.7.1 (Identities in TCPdrt*(A, γ)).
- 9.7.2 Prove Proposition 9.7.2 (Identities in TCPdrt*(A, γ)).
- 9.7.3 Prove Proposition 9.7.3 (Delayability of untimed processes).
- 9.7.4 Prove that, for all closed TCP(A, γ)-terms, all axioms of the untimed process theory TCP(A, γ) are derivable from the axioms of TCPdrt*(A, γ).
- 9.7.5 Prove that TCPdrt*(A, γ) |= v(∂H(p)) = ∂H(v(p)), for all H ⊆ A and all closed TCPdrt*(A, γ)-terms p.
- 9.7.6 Prove that TCPdrt*(A, γ) ⊢ ↓ | p = v(∂a(p)), for all closed TCPdrt*(A, γ)-terms p.
- 9.7.7 Prove that in the process theory obtained from TCPdrt*(A, γ) by removing axioms 1 || 1 = 1 and a.x || 1 = 0, and adding axiom 1 || x = v(∂a(x)) the removed identities are derivable.
- 9.7.8 Prove that TCPdrt*(A, γ) ⊢ 1 | p = ∂a(p), for all closed TCPdrt*(A, γ)-terms p.
- 9.7.9 Prove that the following identities are derivable from TCPdrt*(A, γ) for all TCPdrt*(A, γ)-terms x, y.
  - (a) 1 || 1 = 1;
  - (b) 1 || σ.x = σ.1 || x;
  - (c) 1 || (x + y) = 1 || x + 1 || y.
- 9.7.10 Establish whether the following identities are derivable from theory TCPdrt*(A, γ); if so, give a derivation, if not, give a counterexample.
  - (a) σ^x || σ^y = σ^a(σ^x || σ^y);
  - (b) σ^x || x* y = σ^a(σ^x || x* σ^y);
  - (c) σ^x || σ^y σ* = σ^a(σ^x || σ^y σ*).
- 9.7.11 Establish whether the following identities are derivable from theory TCPdrt*(A, γ) for closed terms p and q; if so, give a proof, if not, give a counterexample.
  - (a) σ^p p || v(q) = v(p) || v(q);
  - (b) σ^p p || q(q) = v(p) || v(q);
  - (c) σ^p p || σ^q q = σ^p(p || σ^q q);
  - (d) σ^{v(p)} || σ^{v(q)} = σ^v(σ(p) || v(q)).
- 9.7.12 Prove that the identity σ^x(x || y) = σ^x || σ^y is not derivable from the axioms of TCPdrt*(A, γ).
- 9.7.13 Prove Theorem 9.7.4 (Elimination).
- 9.7.14 Prove Theorem 9.7.7 (Soundness).

## 9.8 Fischer's protocol

Fischer's protocol (Lamport, 1987) is a well known mutual-exclusion protocol for timed processes. This section describes the protocol using the theory TCPdrt*(A, γ) extended with recursion. The protocol is linearized, i.e., written in the form of a linear recursive specification, and the timed transition system corresponding to the protocol is given. Recursion has not been introduced formally in the previous sections of this chapter. Recursion can be added similarly as in the untimed theory, be it that the time-prefix operator σ… should also be considered as a guard for recursion variables. On the other hand, time iteration cannot be considered a guard.

Mutual exclusion is relevant in a context where processes have so-called critical sections. The goal of a mutual-exclusion protocol is to guarantee that at any time at most one of the processes, called protocol entities from now to distinguish them from other processes, is in a critical section, in combination with the requirement that at least one of the protocol entities is able to proceed at each moment in time.

The protocol entities that use Fischer's protocol to guarantee mutual exclusion make use of a shared variable to exchange information. A protocol entity that wants to enter its critical section, checks if the value of the shared variable is 0, which represents that no entity is trying to enter the critical section. Then, it assigns its unique identifier to the shared variable. In case the variable still has this value after some time, it decides to enter the critical section. Otherwise, it will try again later. The delay that is introduced before an entity enters a critical section causes the protocol entity to wait sufficiently long so that other protocol entities that concurrently assigned their unique identifiers have had time enough to do so. This is necessary to guarantee the mutual-exclusion property.

In the variant of Fischer's protocol that is described in this section, only two protocol entities are considered for which the unique identifiers 1 and 2 are used. The protocol entities can perform two actions with respect to the shared variable x. The first action is inspection of the value of the variable; the second is the assignment of a value to the variable. For the description in this section, it is assumed that both the assignment of a value to the shared variable and the testing of the shared variable for a specific value take no time, i.e., occur instantaneously.

In TCPdrt*(A, γ), the shared variable x is modeled by a set of recursion variables X_v, where v denotes the value of x. The actions of the two entities with respect to the shared variable are modeled by communication. The shared-variable process is at all times willing to send its value to the environment with the action !(x = v). Of course this has no effect on the value of the variable. On the other hand, the shared-variable process receives assignments to the variable by means of the action ?(x := w), where w is some value. Of course the value of the variable is adapted accordingly. Finally, the variable may terminate at any time. This behavior is described by the following recursive equation:

X_v = 1 + {(x = v).X_v + ∑_{w ∈ {0,1,2}} ?(x := w).X_w}
