# # 28 Metatheory of Bounded Quantification

In this chapter we develop subtyping and typechecking algorithms for F<: . We study both the kernel and the full variants of the system, which behave somewhat differently. Some properties are enjoyed by both but harder to prove for the full variant, while others are lost outright in full F<: —the price we pay for the extra expressiveness of this system.

We first present a typechecking algorithm that works for both systems in §28.1 and §28.2. Then we consider subtype checking, taking first the kernel system in §28.3 and then the full system in §28.4. §28.5 continues the discussion of subtyping in full F<: , focusing on the surprising fact that the subtype relation is undecidable. §28.6 shows that the kernel system has joins and meets, while the full system does not. §28.7 touches on some issues raised by bounded existentials, and §28.8 considers the effects of adding a minimal Bot type.

# ## 28.1 Exposure

In the typechecking algorithm in §16.2 for the simply typed lambda-calculus with subtyping, the key idea was to calculate a minimal type for each term from the minimal types of its subterms. We can use the same basic idea for F<: , but we need to take into account one small complication arising from the presence of type variables in the system. Consider the term

```
f = \X<:Nat->Nat. \y:X. y 5 ;
```

+   ▶ f : \forall X<:Nat->Nat. X -> Nat

This term is clearly well typed, since the type of the variable y in the application y 5 can be promoted to Nat—Nat by T-SUB. But the minimal type of y is

The system studied in this chapter is pure F<: (Figure 26-1). The corresponding implementation is purefsub; the fullfsub implementation also includes existentials (24-1) and several extensions from Chapter 11.