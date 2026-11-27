econstructor. apply E_IfTrue. rewrite <- pe_bexp_correct.
assumption.
eapply E_Seq. assumption. apply eval_assign.
rewrite <- assign_removes. eassumption. eassumption.
+ (* E_IfFalse *) destruct IHHpe2. assumption.
econstructor. apply E_IffFalse. rewrite <- pe_bexp_correct.
assumption.

eapply E_Seq. assumption. apply eval_assign.
rewrite <- pe_compare_update.
rewrite <- assign_removes. assumption. assumption.

- (* PE_WhileTrue *)
edestruct IHHpel as [? ? ? Hskip ?]. assumption.
inversion Hskip. subst.
edestruct IHHpe2. assumption.
econstructor; eauto. omega.

- (* PE_While *) inversion Heval; subst.
+ (* E_WhileFalse *) econstructor. apply E_IffFalse.
rewrite <- pe_bexp_correct. assumption.
apply eval_assignment.
rewrite <- assign_removes. inversion H2; subst; auto.
auto.
+ (* E_WhileTrue *)
edestruct IHHpel as [? ? ? Hskip ?]. assumption.
inversion Hskip. subst.
edestruct IHHpe2. assumption.
econstructor. apply E_IffTrue.
rewrite <- pe_bexp_correct. assumption.
repeat apply E_Seq. eauto. apply eval_assign.
rewrite <- pe_compare_update, <- assign_removes. assumption.
omega.

- (* PE_WhileFixedLoop *) exfalso.
generalize dependent st. intros n.
clear - H H0 IHHpel IHHpe2. generalize dependent st.
induction n using lt_wf_ind; intros st Heval. inversion Heval;
subst.
+ (* E'WhileFalse *) rewrite pe_bexp_correct, H in H7. inversion
H7.
+ (* E'WhileTrue *)
edestruct IHHpel as [? ? ? Hskip ?]. assumption.
inversion Hskip. subst.
edestruct IHHpe2. assumption.
rewrite <- (pe_compare_nil_update __ H0) in H7.
apply H1 in H7; [| omega]. inversion H7.

- (* PE_WhileFixed *) generalize dependent st.
induction n using lt_wf_ind; intros st Heval. inversion Heval;
subst.
+ (* E'WhileFalse *) rewrite pe_bexp_correct in H9. eauto.
+ (* E'WhileTrue *) rewrite pe_bexp_correct in H5.
edestruct IHHpel as [? ? ? Hskip ?]. assumption.
inversion Hskip. subst.
edestruct IHHpe2. assumption.
rewrite <- (pe_compare_nil_update __ H1) in H9.
apply H2 in H9; [| omega]. inversion H9.
econstructor; [ apply E_WhileTrue; eauto | assumption |