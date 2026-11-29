(CT-VAR)
x:T ∈ Γ
----------------
Γ ⊢ x : T | {}

(CT-ABS)
Γ, x:T₁ ⊢ t₂ : T₂ | C
---------------------------------
Γ ⊢ λx:T₁.t₂ : T₁ → T₂ | x C

(CT-APP)
Γ ⊢ t₁ : T₁ | C₁   Γ ⊢ t₂ : T₂ | C₂
X₁ ∩ X₂ = X₁ ∩ FV(T₂) = X₂ ∩ FV(T₁) = ∅
X ∉ X₁, X₂, T₁, T₂, C₁, C₂, t₁, t₂ or C' = C₁ ∪ C₂ ∪ (T₁ = T₂ → X)
-----------------------------------------------------------
Γ ⊢ t₁ t₂ : T | X₁ ∪ X₂ ∪ C ∪ C'

(CT-ZERO)
Γ ⊢ 0 : Nat | {}

(CT-SUCC)
C' = C ∪ {T = Nat}
----------------
Γ ⊢ succ t₁ : Nat | C'

(CT-PRED)
Γ ⊢ t₁ : T | X C
C' = C ∪ {T = Nat}
----------------
Γ ⊢ pred t₁ : Nat | X C'

(CT-ISZERO)
Γ ⊢ t₁ : T | X C
C' = C ∪ {T = Nat}
----------------
Γ ⊢ iszero t₁ : Bool | X C'

(CT-TRUE)
Γ ⊢ true : Bool | {}

(CT-FALSE)
Γ ⊢ false : Bool | {}

(CT-IF)
Γ ⊢ t₁ : T₁ | C₁   Γ ⊢ t₂ : T₃ | C₃
X₁, X₂, X₃ nonoverlapping
C' = C₁ ∪ C₂ ∪ C₃ ∪ (T₁ = Bool, T₂ = T₃)
-----------------------------------------------------------
Γ ⊢ if t₁ then t₂ else t₃ : T₂ | X₁ ∪ X₂ ∪ X₃ ∪ C'

# Figure 22-1: Constraint typing rules

speaking, the algorithm is deterministic only if we consider it "modulo the choice of fresh names." We return to this point in Exercise 22.3.9.)

To lighten the notation in the following discussion, we sometimes elide the X and write just Γ ⊢ t : T | C.

+   22.3.3 EXERCISE [* -]: Construct a constraint typing derivation whose conclusion is
+   
+   ⊢ λx:X. λy:Y. λz:Z. (x z) (y z) : S |ₓ C
+   
+   for some S, X, and C.

The idea of the constraint typing relation is that, given a term t and a context Γ, we can check whether t is typable under Γ by first collecting the constraints C that must be satisfied in order for t to have a type, together with a result type S, sharing variables with C, that characterizes the possible types of t in terms of these variables. Then, to find solutions for t, we just look for substitutions σ that satisfy C (i.e., that make all the equations in C into identities); for each such σ, the type σS is a possible type of t. If we find that there are no substitutions that satisfy C, then we know that t cannot be instantiated in such a way as to make it typable.