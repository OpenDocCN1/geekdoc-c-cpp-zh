```
P ::= x(𝑣̄) Atom
    def D in P Definition
    P | P Molecule

D ::= J > P Reaction rule
    D ∧ D Multiset constructor

J ::= x(𝑣̄) Atom pattern
    J | J Molecule pattern
```

Figure 5.2
Join calculus syntax.

```
∅ ⊢ def D in ready(laser) | job(f!)
⇐⇒ D ⊢ ready(laser) | job(f!)
```

Structural equivalence, denoted by ⇒ relates these two solutions.

The formal syntax of the join calculus is depicted in figure 5.2. Processes are either atoms which can be regarded as asynchronous polyadic messages x(𝑣̄), definitions of new reaction rules, or parallel compositions of other processes. Definitions are multisets of reaction rules, of the form J > P, connected by the ∧ operator, that match patterns J receiving messages to guarded processes P.

Join patterns are compositions of atom patterns of the form x(𝑣̄), where x is called a defined port name and 𝑣̄ are called received names. There is a syntactic restriction on join patterns, which disallows a received variable from appearing twice in the same pattern J. This prevents using join patterns for comparison of names.

# 5.1.1 Free and Bound Variables

The sets of received, bound, and free variables are inductively defined as depicted in figure 5.3. We use the notation u ∈ 𝑣̄ to mean the set {v₀, ..., vₙ}, if 𝑣̄ = v₀, ..., vₙ. The only binding construct is the definition primitive def J > P in P', however it binds differently defined variables and received variables. Received variables in J are only bound in the consequent of the reaction rule P, while defined variables in J are bound in the whole defining process, that is in both P and P'.

For example, consider again the join calculus expression:

```
def ready(printer) | job(file) > printer(file) in ready(laser) | job(f!).
```