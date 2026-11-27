```
try (inversion Heval; subst;
  try (rewrite <- pe_bexp_correct, -> H in *; solve_by_invert));
  [];
eauto.
- (* PE_AssStatic *) econstructor. econstructor.
  rewrite -> pe_aexp_correct. rewrite <- pe_update_update_add.
  rewrite H. reflexivity.
- (* PE_AssDynamic *) econstructor. econstructor. reflexivity.
  rewrite <- pe_aexp_correct. rewrite <- pe_update_update_remove.
  reflexivity.
- (* PE_Seq *)
  destruct IHHe1. eassumption. subst.
  edestruct IHHe2. eassumption.
  eauto.
- (* PE_If *) inversion Heval; subst.
  + (* E_IfTrue *) edestruct IHHe1. eassumption.
    econstructor. apply E_IfTrue. rewrite <- pe_bexp_correct.
  assumption.
  apply E_Seq. eassumption. apply eval_assign.
  rewrite <- assign_removes. eassumption.
  + (* E_IfFalse *) edestruct IHHe2. eassumption.
    econstructor. apply E_IfFalse. rewrite <- pe_bexp_correct.
  assumption.
  apply E_Seq. eassumption. apply eval_assign.
  rewrite <- pe_compare_update.
  rewrite <- assign_removes. assumption.
Qed.
```

```
Theorem pe_com_sound:
c pe_st pe_st' c', c / pe_st \\ c' / pe_st' ->
  st '',
(c' / pe_st' / st \\ st'') ->
  (pe_update st pe_st = [ c ] st'').
Proof. intros c pe_st pe_st' c' Hpe.
induction Hpe;
  intros st st'' [st' Heval Heq];
  try (inversion Heval; []; subst); auto.
- (* PE_AssStatic *) rewrite <- pe_update_update_add. apply E_Ass.
  rewrite -> pe_aexp_correct. rewrite -> H. reflexivity.
- (* PE_AssDynamic *) rewrite <- pe_update_update_remove. apply
  E_Ass.
  rewrite <- pe_aexp_correct. reflexivity.
- (* PE_Seq *) apply E_Seq; eauto.
- (* PE_IfTrue *) apply E_IfTrue.
  rewrite <- pe_bexp_correct. rewrite -> H. reflexivity. eauto.
- (* PE_IfFalse *) apply E_IfFalse.
  rewrite <- pe_bexp_correct. rewrite -> H. reflexivity. eauto.
- (* PE_If *)
  inversion Heval; subst; inversion H7;
  (apply ceval_deterministic in H8; [| apply eval_assign]);
  subst.
+ (* E_IfTrue *)
  apply E_IfTrue. rewrite <- pe_bexp_correct. assumption.
  rewrite <- assign_removes. eauto.
+ (* E_IfFalse *)
  rewrite <- pe_compare_update.
```