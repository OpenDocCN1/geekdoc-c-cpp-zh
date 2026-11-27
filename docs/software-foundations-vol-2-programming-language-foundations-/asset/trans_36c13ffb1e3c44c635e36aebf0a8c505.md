

```
remember (@empty ty) as Gamma. intro Ht. gen t'.
induction Ht; intro HST Hstep;
(* old: subst; try solve_by_invert; inversion Hstep; subst; try
(eauto using store_weakening, extends_refl).
new: subst Gamma; inverts Hstep; eauto.
We want to be more precise on what exactly we substitute,
and we do not want to call try solve_by_invert which
is way too slow. *)
subst Gamma; inverts Hstep; eauto.

(* T_App *)
- (* ST_AppAbs *)
(* old:
exists ST. inversion Ht1; subst.
split; try split... eapply substitution_preserves_typing... *)
(* new: we use inverts in place of inversion and splits* to
split the conjunction, and applys* in place of apply... *)
ST. inverts Ht1. splits*. applys* substitution_preserves_typing.

- (* ST_App1 *)
(* old:
eapply IHHt1 in H0...
inversion H0 as ST' [Hext [Hty Hsty]].
exists ST'... *)
(* new: The tactic eapply IHHt1 in H0... applies IHHt1 to H0.
But H0 is the only thing that IHHt1 could be applied to, so
then eauto can figure this out on its own. The tactic
forwards is used to instantiate all the arguments of IHHt1,
producing existential variables and subgoals when needed. *)
forwards: IHHt1. eauto. eauto.
(* At this point, we need to decompose the hypothesis H that has
just been created by forwards. This is done by the first part
of the preprocessing phase of jauto. *)
jauto_set_hyps; intros.
(* It remains to decompose the goal, which is done by the second
part of the preprocessing phase of jauto. *)
jauto_set_goal; intros.
(* All the subgoals produced can then be solved by eauto. *)
eauto. eauto. eauto.

- (* ST_App2 *)
(* old:
eapply IHHt2 in H5...
inversion H5 as ST' [Hext [Hty Hsty]].
exists ST'... *)
(* new: this time, we need to call forwards on IHHt2,
and we call jauto right away, by writing forwards*,
proving the goal in a single tactic! *)
forwards*: IHHt2.

(* The same trick works for many of the other subgoals. *)
- forwards*: IHHt.
- forwards*: IHHt.
- forwards*: IHHt1.
- forwards*: IHHt2.
- forwards*: IHHt1.
- forwards*: IHHt2.

- (* T_Ref *)
+ (* ST_RefValue *)
(* old:
exists (ST ++ T1::nil).
inversion HST; subst.
split.
apply extends_app.
split.
replace (TRef T1)
with (TRef (store_Tlookup (length st) (ST ++ T1::nil))).
apply T_Loc.
rewrite <- H. rewrite app_length_plus_comm. simpl. omega.
unfold store_Tlookup. rewrite <-
H. rewrite app_nth2; try omega.
rewrite minus_diag. simpl. reflexivity.
apply store_well_typed_app; assumption. *)

(* new: In this proof case, we need to perform an inversion
without removing the hypothesis. The tactic inverts keep
serves exactly this purpose. *)
(ST ++ T1::nil). inverts keep HST. splits.
(* The proof of the first subgoal needs no change *)
apply extends_app.
(* For the second subgoal, we use the tactic applys_eq to avoid
a manual replace before T_loc can be applied. *)
applys_eq T_Loc 1.
(* To justify the inequality, there is no need to call rewrite <-
H,
because the tactic omega is able to exploit H on its own.
So, only the rewriting of app_length and the call to the
tactic omega remain, with a call to simpl to unfold the
definition of app. *)
rewrite app_length. simpl. omega.

(* The next proof case is hard to polish because it relies on the
lemma app_nthl whose statement is not automation-friendly.
We'll come back to this proof case further on. *)
unfold store_Tlookup. rewrite <- H. rewrite* app_nth2.
(* Last, we replace apply ...; assumption with apply* .. *)
rewrite minus_diag. simpl. reflexivity.
apply* store_well_typed_app.

- forwards*: IHt.

- (* T_Deref *)
+ (* ST_DerefLoc *)
(* old:
exists ST. split; try split...
destruct HST as _ Hsty.
replace T11 with (store_Tlookup l ST).
apply Hsty..
inversion Ht; subst... *)
(* new: we start by calling ST and splits*. *)
ST. splits*.
(* new: we replace destruct HST as [_ Hsty] by the following *)
lets [_ Hsty]: HST.
(* new: then we use the tactic applys_eq to avoid the need to
perform a manual replace before applying Hsty. *)
applys_eq* Hsty 1.
(* new: we then can call inverts in place of inversion;subst *)
inverts* Ht.

- forwards*: IIHt.

- (* T_Assign *)
  + (* ST_Assign *)
  (* old:
    exists ST. split; try split...
    eapply assign_pres_store_typing...
    inversion Ht_1; subst... *)
  (* new: simply using nicer tactics *)
  ST. splits*. applys* assign_pres_store_typing. inverts* Ht_1.
  - forwards*: IIHt1.
  - forwards*: IIHt2.
Qed.
```

让我们回到那个难以优化的证明案例。困难在于 nth_eq_last 的陈述，其形式为 nth (length l) (l ++ x::nil) d = x。这个引理很难利用，因为它的第一个参数 length l 提到了一个列表 l，该列表必须与 l ++ x::nil 中出现的 l 完全相同。在实践中，第一个参数通常是一个自然数 n，它可以证明等于 length l，但在语法上并不等于 length l。有一个简单的修复方法可以使 nth_eq_last 易于应用：等价地引入中间变量 n，使目标变为 nth n (l ++ x::nil) d = x，并附带一个断言 n = length l。

```
Lemma nth_eq_last' : (A : Type) (l : list A) (x d : A) (n : nat),
  n = length l -> nth n (l ++ x::nil) d = x.
Proof. intros. subst. apply nth_eq_last. Qed.
```

保存定理中关于 ref 的证明案例随后变得容易证明得多，因为 rewrite nth_eq_last' 现在可以成功。

```
Lemma preservation_ref : (st:store) (ST : store_ty) T1,
  length ST = length st ->
  Ref T1 = Ref (store_Tlookup (length st) (ST ++ T1::nil)).
Proof.
intros. dup.

(* A first proof, with an explicit unfold *)
unfold store_Tlookup. rewrite* nth_eq_last'.

(* A second proof, with a call to fequal *)
fequal. symmetry. apply* nth_eq_last'.
Qed.
```

接下来总结优化后的保存证明。

```
Theorem preservation' : ST t t' T st st',
  has_type empty ST t T ->
  store_well_typed ST st ->
  t / st --> t' / st' ->
ST',
(extends ST' ST
  has_type empty ST' t' T
  store_well_typed ST' st').
Proof.
  remember (@empty ty) as Gamma. intro Ht. gen t'.
  induction Ht; intro HST Hstep; subst Gamma; inverts Hstep; eauto.
  - ST. inverts Ht1. splits*. applies* substitution_preserves_typing.
  - forwards*: IAHt1.
  - forwards*: IAHt2.
  - forwards*: IAHt.
  - forwards*: IAHt.
  - forwards*: IAHt1.
  - forwards*: IAHt2.
  - forwards*: IAHt1.
  - forwards*: IAHt2.
  - (ST ++ T1::nil). inverts keep HST. splits.
    apply extends_app.
    applies_eq T_Loc 1.
    rewrite app_length. simpl. omega.
    unfold store_Tlookup. rewrite* nth_eq_last'.
    apply* store_well_typed_app.
  - forwards*: IAHt.
  - ST. splits*. lets [ Hsty]: HST.
    applies_eq* Hsty l. inverts* Ht.
    forwards*: IAHt.
  - ST. splits*. applies* assign_pres_store_typing. inverts* Ht1.
  - forwards*: IAHt1.
  - forwards*: IAHt2.
Qed.
```

## STLCRef 的进展

STLCRef 的进展证明可以在 References 章节中找到。同样，优化后的证明脚本大约只有原来的一半长度。

```
Theorem progress : ST t T st,
  has_type empty ST t T ->
  store_well_typed ST st ->
  (value t \/ t st', t / st --> t' / st').
Proof.
  intro Ht HST. remember (@empty ty) as Gamma.
  induction Ht; subst Gamma; tryfalse; try solve [left*].
  - right. destruct* IAHt1 as [K[]].
    inverts K; inverts Ht1.
    destruct* IAHt2.
  - right. destruct* IAHt as [K[]].
    inverts K; try solve [inverts Ht]. eauto.
  - right. destruct* IAHt as [K[]].
    inverts K; try solve [inverts Ht]. eauto.
  - right. destruct* IAHt1 as [K[]].
    inverts K; try solve [inverts Ht1].
    destruct* IAHt2 as [M[]].
    inverts M; try solve [inverts Ht2]. eauto.
  - right. destruct* IHt1 as [K].
    inverts K; try solve [inverts Ht1]. destruct* IAHt2.
  - right. destruct* IHHt.
  - right. destruct* IHHt as [K].
    inverts K; inverts Ht as M.
    inverts HST as N. rewrite* N in M.
  - right. destruct* IHHt1 as [K].
    destruct* IAHt2.
    inverts K; inverts Ht1 as M.
    inverts HST as N. rewrite* N in M.

Qed.

End PreservationProgressReferences.
```

## 子类型

```
From PLF Require Sub.
Module SubtypingInversion.
Import Subt.
```

考虑在带有子类型的类型系统中，抽象的类型判断的反演引理。

```
Lemma abs_arrow : x S1 s2 T1 T2,
  has_type empty (abs x S1 s2) (Arrow T1 T2) ->
  subtype T1 S1 ->
  has_type (update empty x S1) s2 T2.
Proof with eauto.
intros x S1 s2 T1 T2 Hty.
apply typing_inversion_abs in Hty.
destruct Hty as [S2 [Hsub Hty]].
apply sub_inversion_arrow in Hsub.
destruct Hsub as [U1 [U2 [Heq [Hsub1 Hsub2]]]].
inversion Heq; subst...
Qed.
```

练习：使用 intro、lets 和 inverts* 优化证明脚本。特别是，你会发现将模式 apply K in H. destruct H as I 替换为 lets I : K H 很有用。解决方案只需 3 行。

```
Lemma abs_arrow' : x S1 s2 T1 T2,
  has_type empty (abs x S1 s2) (Arrow T1 T2) ->
  subtype T1 S1 ->
  has_type (update empty x S1) s2 T2.
Proof.
(* FILL IN HERE *) admit.
Admitted.
End SubtypingInversion.

