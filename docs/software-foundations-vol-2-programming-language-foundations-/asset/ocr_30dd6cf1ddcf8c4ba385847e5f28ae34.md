sure you also understand how to prove them on paper!

# Exercise: 1 star, standard, optional (subtyping_example_1)

```
Example subtyping_example_1 :
  (Arrow Top Student) <: (Arrow (Arrow C C) Person).
  (* Top->Student <: (C->C)->Person *)
Proof with eauto.
  (* FILL IN HERE *) Admitted.
```

# Exercise: 1 star, standard, optional (subtyping_example_2)

```
Example subtyping_example_2 :
  (Arrow Top Person) <: (Arrow Person Top).
  (* Top->Person <: Person->Top *)
Proof with eauto.
  (* FILL IN HERE *) Admitted.

End Examples.
```

# Typing

The only change to the typing relation is the addition of the rule of subsumption, T_Sub.

```
Definition context := partial_map ty.

Reserved Notation "Gamma '|-' t '∈' T" (at level 40).

Inductive has_type : context → tm → ty → Prop :=
  (* Same as before *)
  | T_Var : ∀ Gamma x T,
      Gamma x = Some T →
      Gamma ⊢ var x T
  | T_Abs : ∀ Gamma x T11 T12 t12,
      (x ⊢ T11 ; Gamma) ⊢ t12 T12 →
      Gamma ⊢ abs x T11 t12 Arrow T11 T12
  | T_App : ∀ T1 T2 Gamma t1 t2,
      Gamma ⊢ t1 Arrow T1 T2 →
      Gamma ⊢ t2 T1 →
      Gamma ⊢ app t1 t2 T2
  | T_True : ∀ Gamma,
      Gamma ⊢ tru Bool
  | T_False : ∀ Gamma,
      Gamma ⊢ fls Bool
  | T_Test : ∀ t1 t2 t3 T Gamma,
      Gamma ⊢ t1 Bool →
      Gamma ⊢ t2 T →
      Gamma ⊢ t3 T →
```