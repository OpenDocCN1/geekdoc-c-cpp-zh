```
α, [e]ₐ ∥ μ ∥ β ─────> α, [e']ₐ ∥ μ' ∥ β
l ∈ {seq, snd, ret}
─────────────────────────────
α, [e@(n,s)]ₐ ∥ μ ∥ β ⟶ α, [e'@(n,s)]ₐ ∥ μ' ∥ β
─────────────────────────────
d, n' : fresh   s' ∈ L
─────────────────────────────
α, [R new B(v) at (n', s')] ◄ @(n,s)ₐ ∥ μ ∥ β
[new]
α, [R ► a' ◄ @(n,s)ₐ, [e@(v',s')]ₐ ∥ μ ∥ β
─────────────────────────────
∀v ∈ v̄ : v ∉ T   s' ∈ L
─────────────────────────────
α, [∃(v)@(n,s)]ₐ ∥ [((īv) : a ⇐ migrate(s') ↑t↑)] ∪ μ ∥ β
[mig]
α, [∃(v)@(n,s')]ₐ ∥ μ[null/t] ∥ β
─────────────────────────────
α, [R ► reference n' ◄ @(n,s)]ₐ, [e@(n',s')]ₐ ∥ μ ∥ β
[ref]
α, [R ► a' ◄ @(n,s)]ₐ, [e@(n',s')]ₗ ∥ μ ∥ β
─────────────────────────────
β(B,m) = B' = m(B) ẋ = {ẋ : ẋ̇ : ;}
∀v ∈ v̄ ∪ v̄' : v ∉ T
─────────────────────────────
θ = ((v̄, v̄', a,n,s) / (ẋ, ẋ,self,name,here))
─────────────────────────────
α, [∃(v)@(n,s)]ₐ ∥ [((īv') : a ⇐ m(v̄') ↑t↑)] ∪ μ ∥ β
[rcv]
α, [(B(ẋ : ẋ̇) θ) ↓ₜ @(n,s)]ₐ ∥ μ ∥ β
```

# Figure 9.18
MFS operational semantics.

the network contains a full message ((īv) : a ⇐ migrate(s') ↑t↑). The message is full
when all its synchronization tokens have been resolved. Furthermore, the location s′
must be valid. In the resulting configuration, actor a is ready with the same behavior
and name, but it is at the new location s′. Additionally, the token t has been resolved
in the network by setting it to null, signaling completion of the migration process.

The rule to get references to actors from their universal actor names is labeled
[ref]. It applies when the redex of the actor in focus is reference n′ and the actor
map contains an actor a′ whose universal actor name is n′. The redex of the actor in
focus becomes the actor reference (or name) a′, which can be used to send messages
to the actor.

The message reception rule (labeled [rcv]) specifies universal actor message
reception, which is the same as the FS language, except that the special variables
referring to key words name and here are replaced by the universal actor's name n
and its current location s. We use θ to represent the extended substitution.