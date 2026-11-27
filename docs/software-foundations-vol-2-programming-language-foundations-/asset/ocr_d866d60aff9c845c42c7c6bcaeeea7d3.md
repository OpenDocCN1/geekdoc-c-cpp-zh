```
inversion H. (test x0 t2 t3)...
Qed.
```

Exercise: optimize the above proof. Hint: make use of destruct* and inverts*. The solution fits on 10 short lines.

```
Theorem progress' : t T,
  has_type empty t T ->
  value t \/ t', t --> t'.
Proof.
  (* FILL IN HERE *) admit.
Admitted.
End PreservationProgressStlc.
```

# BigStep and SmallStep

```
From PLF Require Import Smallstep.
Require Import Program.
Module Semantics.
```

Consider the proof relating a small-step reduction judgment to a big-step reduction judgment.

```
Theorem multistep__eval : t v,
  normal_form_of t v -> n, v = C n t ==> n.
Proof.
  intros t v Hnorm.
  unfold normal_form_of in Hnorm.
  inversion Hnorm as [Hs Hnf]; clear Hnorm.
  rewrite nf_same_as_value in Hnf. inversion Hnf. clear Hnf.
  n. split. reflexivity.
  induction Hs; subst.
  - (* multi_refl *)
    apply E_Const.
  - (* multi_step *)
    eapply step__eval. eassumption. apply IHs. reflexivity.
Qed.
```

Our goal is to optimize the above proof. It is generally easier to isolate inductions into separate lemmas. So, we are going to first prove an intermediate result that consists of the judgment over which the induction is being performed.

Exercise: prove the following result, using tactics introv, induction and subst, and apply*. The solution fits on 3 short lines.

```
Theorem multistep__eval_ind : t v,
  t -->* v -> n, C n = v -> t ==> n.
Proof.
  (* FILL IN HERE *) admit.
Admitted.
```

Exercise: using the lemma above, simplify the proof of the result multistep__eval. You should use the tactics introv, inverts, split* and apply*. The solution fits on 2 lines.