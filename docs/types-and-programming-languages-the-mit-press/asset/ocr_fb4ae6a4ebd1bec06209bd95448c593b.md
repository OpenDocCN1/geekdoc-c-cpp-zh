# Type equivalence

[S ≡ T]

T ≡ T (Q-REFL)

S ≡ T
T ≡ S (Q-SYMM)

S ≡ U   U ≡ T
S ≡ T (Q-TRANS)

S₁ ≡ T₁   S₂ ≡ T₂
S₁ → S₂ ≡ T₁ → T₂ (Q-ARROW)

S₁ ≡ T₁   S₂ ≡ T₂
∀X<:S₁.S₂ ≡ ∀X<:T₁.T₂ (Q-ALL)

ΛX<:K₁.S₂ ≡ ΛX<:K₁.T₂ (Q-ABS)

S₁ ≡ T₁   S₂ ≡ T₂
S₁ S₂ ≡ T₁ T₂ (Q-APP)

(ΛX:K₁.T₁T₂) ≡ T₂ ≡ [X → T₂]T₁₂ (Q-APPABS)

# Subtyping

[Γ ⊢ S <: T]

Γ ⊢ S <: U   Γ ⊢ U <: T
Γ ⊢ S <: T (S-TRANS)

Γ ⊢ S :: *
Γ ⊢ S <: Top (S-TOP)

Γ ⊢ T₁ <: S₁   Γ ⊢ S₂ <: T₂
Γ ⊢ S₁ → S₂ <: T₁ → T₂ (S-ARROW)

X<:T ∈ Γ
Γ ⊢ X <: T (S-TVAR)

Γ ⊢ U₁ :: K₁   Γ, X<:U₁ ⊢ S₂ <: T₂
Γ ⊢ ∀X<:U₁.S₂ <: ∀X<:U₁.T₂ (S-ALL)

Γ, X<:Top[K₁] ⊢ S₂ <: T₂
Γ ⊢ ΛX<:K₁.S₂ <: ΛX<:K₁.T₂ (S-ABS)

Γ ⊢ S₁ <: T₁
Γ ⊢ S₁ U <: T₁ U (S-APP)

Γ ⊢ S :: K   Γ ⊢ T :: K   S ≡ T
Γ ⊢ S <: T (S-EQ)

# Typing

[Γ ⊢ t : T]

x:T ∈ Γ
Γ ⊢ x : T (T-VAR)

Γ ⊢ T₁ :: *   Γ, x:T₁ ⊢ t₂ : T₂
Γ ⊢ λx:T₁.t₂ : T₁ → T₂ (T-ABS)

Γ ⊢ t₁ : T₁₁ → T₁₂   Γ ⊢ t₂ : T₁₁
Γ ⊢ t₁ t₂ : T₁₂ (T-APP)

Γ, X<:T₁ ⊢ t₂ : T₂
Γ ⊢ ΛX<:T₁.t₂ : ∀X<:T₁.T₂ (T-TABS)

Γ ⊢ t₁ : ∀X<:T₁₁.T₁₂   Γ ⊢ T₂ <: T₁₁
Γ ⊢ t₁ [T₂] : [X → T₂]T₁₂ (T-TAPP)

Γ ⊢ t : S   Γ ⊢ S <: T   Γ ⊢ t :: *
Γ ⊢ t : T (T-SUB)