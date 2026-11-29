Syntax
t ::= x | λx:T. t | t t
terms: variable abstraction application
v ::= λx:T. t
values: abstraction value
T ::= T → T
types: type of functions
Γ ::= ∅ | Γ, x:T
contexts: empty context term variable binding

Evaluation
t₁ → t₁'
───────── (E-APP1)
t₁ t₂ → t₁' t₂

t₂ → t₂'
───────── (E-APP2)
v₁ t₂ → v₁ t₂'

(λx:T₁₁. t₁₂) v₂ → [x → v₂]t₁₂ (E-APPABS)

Typing
x:T ∈ Γ
─────── (T-VAR)
Γ ⊢ x : T

Γ, x:T₁ ⊢ t₂ : T₂
───────────────── (T-ABS)
Γ ⊢ λx:T₁. t₂ : T₁ → T₂

Γ ⊢ t₁ : T₁₁ → T₁₂   Γ ⊢ t₂ : T₁₁
───────────────────────────────── (T-APP)
Γ ⊢ t₁ t₂ : T₁₂

# Figure 9-1: Pure simply typed lambda-calculus (λ_)

x:Bool ∈ x:Bool
----------------- T-VAR
x:Bool ⊢ x : Bool

x:Bool ⊢ x : Bool
----------------- T-ABS
⊢ λx:Bool.x : Bool→Bool

----------------- T-APP
⊢ (λx:Bool.x) true : Bool

# 9.2.2 EXERCISE [*] :- Show (by drawing derivation trees) that the following terms have the indicated types:

+   1. f:Bool→Bool ⊢ f (if false then true else false) : Bool

+   2. f:Bool→Bool ⊢ λx:Bool. f (if x then false else x) : Bool→Bool

# 9.2.3 EXERCISE [*] :- Find a context Γ under which the term f x y has type Bool. Can you give a simple description of the set of all such contexts?