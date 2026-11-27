```
[ subst j | ].
```

```
Theorem pe_domain: pe_st V n,
  pe_lookup pe_st V = Some n ->
  In V (map (fst _ _) pe_st).
Proof. intros pe_st V n H. induction pe_st as [| [V' n'] pe_st].
- (* *) inversion H.
- (* :: *) simpl in H. simpl. compare V V'; auto. Qed.
```

In what follows, we will make heavy use of the In property from the standard library, also defined in Logic.v:

```
Print In.
(* ===> Fixpoint In {A:Type} (a: A) (l:list A) : Prop :=
   match l with
   | => False
   | b :: m => b = a \/ In a m
   end
   : forall A : Type, A -> list A -> Prop *)
```

Besides the various lemmas about In that we've already come across, the following one (taken from the standard library) will also be useful:

```
Check filter_In.
(* ===> filter_In : forall (A : Type) (f : A ->
   bool) (x : A) (l : list A),
   In x (filter f l) <->
   In x l /\ f x = true *)
```

If a type A has an operator eqb for testing equality of its elements, we can compute a boolean inb eqb a l for testing whether In a l holds or not.

```
Fixpoint inb_eqb {A : Type} (eqb : A -> A -> bool) (a : A) (l : list A) :=
  match l with
  | [] => false
  | a'::l' => eqb a a' || inb eqb a l'
  end.
```

It is easy to relate inb to In with the reflect property:

```
Lemma inbP : A : Type, eqb : A->A->bool,
  ( a1 a2, reflect (a1 = a2) (eqb a1 a2)) ->
  a l, reflect (In a l) (inb eqb a l).
Proof.
  intros A eqb beqP a l.
  induction l as [| a' l' IH].
  - constructor. intros [].
  - simpl. destruct (beqP a a').
  + subst. constructor. left. reflexivity.
  + simpl. destruct IH; constructor.
    * right. trivial.
    * intros [H1 | H2]; congruence.
  Qed.
```

# Arithmetic Expressions