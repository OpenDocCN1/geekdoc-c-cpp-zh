# **New syntactic forms**
t ::= ...
| fix t

**terms:** fixed point of t

```
**New typing rules**
Γ ⊢ t₁ : T₁ → T₁
----------------- (T-FIX)
Γ ⊢ fix t₁ : T₁
```

```
**New evaluation rules**
t ↦ t'
fix (λx:T₁ . t₂) ↦ [x ↦ (fix (λx:T₁ . t₂))] t₂ (E-FIXBETA)
t₁ ↦ t₁'
---------------- (E-FIX)
fix t₁ ↦ fix t₁'
```

```
**New derived forms**
letrec x:T₁ = t₁ in t₂
def ≜ let x = fix (λx:T₁ . t₁) in t₂
```

# Figure 11-12: General recursion

# 11.11.1 EXERCISE [**]: Define equal, plus, times, and factorial using fix.

The fix construct is typically used to build functions (as fixed points of functions from functions to functions), but it is worth noticing that the type T in rule T-FIX is not restricted to function types. This extra power is sometimes handy. For example, it allows us to define a record of mutually recursive functions as the fixed point of a function on records (of functions). The following implementation of iseven uses an auxiliary function isodd; the two functions are defined as fields of a record, where the definition of this record is abstracted on a record ieio whose components are used to make recursive calls from the bodies of the iseven and isodd fields.

```
ff = \lambda ieio:{iseven:Nat→Bool, isodd:Nat→Bool}.
{iseven = \lambda x:Nat.
    if iszero x then true
    else ieio.isodd (pred x),
 isodd = \lambda x:Nat.
    if iszero x then false
    else ieio.iseven (pred x)};
```

+   > ff : {iseven:Nat→Bool, isodd:Nat→Bool} - {iseven:Nat→Bool, isodd:Nat→Bool}

Forming the fixed point of the function ff gives us a record of two functions

```
r = fix ff;
> r : {iseven:Nat→Bool, isodd:Nat→Bool}
```