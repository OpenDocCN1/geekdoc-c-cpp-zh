the form ∀X<:T₁ . T₂. Generalizing to higher-order (i.e., to quantification over type operators) requires no change to this syntax: we just observe that T₁ here may be any type expression, including a type operator. The unbounded higher-order quantifiers that we inherit from F<sub>ω</sub> can be treated as abbreviations for bounded quantifiers with maximal bounds—i.e., we regard ∀X<:T₁ . T₂ as an abbreviation for ∀X<:Top[K₁] . T₂.

Lastly, F<sub>ω</sub><sup>g</sup> inherits from F<sub>c</sub> the issue of whether to use the more tractable kernel variant or the more powerful full variant of the rule S-ALL. We choose the kernel variant here; the full variant also makes semantic sense, but its metatheoretic properties (even those that one would expect should hold, by analogy with full F<sub>c</sub>) have not yet been established.

# ## 31.2 Definitions

The rules defining F<sub>c</sub><sup>g</sup> are listed in Figure 31-1. One technicality in the definition is that, although the system provides two different sorts of binding for type variables (X::K in type operators and X<:T in quantifiers), we allow only the latter form of binding in contexts. When we move an X::K binder from the right-hand side of the turnstile to the left, in rules K-ABS and S-ABS, we change it to X<:Top[K].

Another fine point is that the rules S-REFL from F<sub>c</sub> and T-EQ from F<sub>ω</sub> are dropped in F<sup>g</sup>. Instances of the old S-REFL are immediate consequences of S-EQ and Q-REFL, while T-EQ is derivable from T-SUB and S-EQ.

# ### 31.2.1 EXERCISE [★]: if we define Id = ∀X.X and

```
Γ = B<:Top, A<:B, F <: Id
```

then which of the following subtype statements are derivable?

+   | Γ ⊢ A | <: Id B |
+   | --- | --- |
+   | Γ ⊢ Id A | <: B |
+   | Γ ⊢ ∀X.X | <: ∀X. Top |
+   | Γ ⊢ ∀X. ∀Y<:X. Y | <: ∀X. ∀Y<:Top. Y |
+   | Γ ⊢ ∀X. ∀Y<:X. Y | <: ∀X. ∀Y<:X. X |
+   | Γ ⊢ F B | <: B |
+   | Γ ⊢ B | <: F B |
+   | Γ ⊢ F B | <: F B |
+   | Γ ⊢ ∀F<:C:(∀Y.Top→Y). F A | <: ∀F<:C:(∀Y.Top→Y). Top→B |
+   | Γ ⊢ ∀F<:C:(∀Y.Top→Y). F A | <: ∀F<:C:(∀Y.Top→Y). F B |
+   | Γ ⊢ Top[*⇒*⇒*] | <: Top[*⇒*⇒*] |