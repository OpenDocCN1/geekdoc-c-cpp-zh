# Typechecking: A Typechecker for STLC

```
(* Do not modify the following line: *)
Definition manual_grade_for_type_checking_complete : option
(nat*string) := None.
Import MoreStlc.
Import STLCExtended.
Fixpoint eqb_ty (T1 T2 : ty) : bool :=
match T1,T2 with
| Nat, Nat
true
| Unit, Unit
true
| Arrow T11 T12, Arrow T21 T22
andb (eqb_ty T11 T21) (eqb_ty T12 T22)
| Prod T11 T12, Prod T21 T22
andb (eqb_ty T11 T21) (eqb_ty T12 T22)
| Sum T11 T12, Sum T21 T22
andb (eqb_ty T11 T21) (eqb_ty T12 T22)
| List T11, List T21
eqb_ty T11 T21
| _, _
false
end.
Lemma eqb_ty_refl : T1,
eqb_ty T1 T1 = true.
Proof.
intros T1.
induction T1; simpl;
try reflexivity;
try (rewrite IHT1_1; rewrite IHT1_2; reflexivity);
try (rewrite IHT1; reflexivity). Qed.
Lemma eqb_ty__eq : T1 T2,
eqb_ty T1 T2 = true -> T1 = T2.
Proof.
intros T1.
induction T1; intros T2 Hbeq; destruct T2; inversion Hbeq;
try reflexivity;
try (rewrite andb_true_iff in H0; inversion H0 as [Hbeq1 Hbeq2];
apply IHT1_1 in Hbeq1; apply IHT1_2 in Hbeq2; subst; auto);
try (apply IHT1 in Hbeq; subst; auto).
Qed.
Fixpoint type_check (Gamma : context) (t : tm) : option ty :=
match t with
| var x
match Gamma x with
| Some T return T
| None fail
end
| abs x1 T1 t2
```