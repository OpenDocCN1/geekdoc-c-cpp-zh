


```
if eqb_ty T11 T2 then return T12 else fail
| _ => fail
end
| true => return Bool
| false => return Bool
| test guard t1 t2 =>
Tguard <- type_check Gamma guard ;;
T1 <- type_check Gamma t1 ;;
T2 <- type_check Gamma t2 ;;
match Tguard with
| Bool => if eqb_ty T1 T2 then return T1 else fail
| _ => fail
end
end.
```

## 属性

要验证类型检查算法的正确性，我们证明它对于原始的 has_type 关系是健全且完备的——也就是说，type_check 和 has_type 定义的是同一个偏函数。

> Theorem type_checking_sound : forall Gamma t T,
> type_check Gamma t = Some T -> has_type Gamma t T.

> Theorem type_checking_complete : forall Gamma t T,
> has_type Gamma t T -> type_check Gamma t = Some T.

End STLCChecker.

## 练习

## 练习：5 星，标准 (typechecker_extensions)

在本练习中，我们将扩展类型检查器以处理 MoreStlc 章节中讨论的扩展特性。你的任务是填充以下内容中省略的情况。

```
Module TypecheckerExtensions.
(* Do not modify the following line: *)
Definition manual_grade_for_type_checking_sound : option (nat*string)
:= None.
```

## 类型检查：STLC 的类型检查器

```
(* Do not modify the following line: *)
Definition manual_grade_for_type_checking_complete : option
(nat*string) := None.
Import MoreStlc.
Import STLCExtended.
Fixpoint eqb_ty (T1 T2 : ty) : bool :=
match T1,T2 with
| Nat, Nat => true
| Unit, Unit => true
| Arrow T11 T12, Arrow T21 T22 => andb (eqb_ty T11 T21) (eqb_ty T12 T22)
| Prod T11 T12, Prod T21 T22 => andb (eqb_ty T11 T21) (eqb_ty T12 T22)
| Sum T11 T12, Sum T21 T22 => andb (eqb_ty T11 T21) (eqb_ty T12 T22)
| List T11, List T21 => eqb_ty T11 T21
| _, _ => false
end.
Lemma eqb_ty_refl : forall T1,
eqb_ty T1 T1 = true.
Proof.
intros T1.
induction T1; simpl;
try reflexivity;
try (rewrite IHT1_1; rewrite IHT1_2; reflexivity);
try (rewrite IHT1; reflexivity). Qed.
Lemma eqb_ty__eq : forall T1 T2,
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
| var x =>
match Gamma x with
| Some T => return T
| None => fail
end
| abs x1 T1 t2 =>
```

```
```coq
T2 <- type_check (update Gamma x1 T1) t2 ;;
return (Arrow T1 T2)
| app t1 t2 =>
T1 <- type_check Gamma t1 ;;
T2 <- type_check Gamma t2 ;;
match T1 with
| Arrow T11 T12 => if eqb_ty T11 T2 then return T12 else fail
| _ => fail
end
| const _ => return Nat
| succ t1 =>
T1 <- type_check Gamma t1 ;;
match T1 with
| Nat => return Nat
| _ => fail
end
| pred t1 =>
T1 <- type_check Gamma t1 ;;
match T1 with
| Nat => return Nat
| _ => fail
end
| mult t1 t2 =>
T1 <- type_check Gamma t1 ;;
T2 <- type_check Gamma t2 ;;
match T1, T2 with
| Nat, Nat => return Nat
| _, _ => fail
end
| test0 guard t f =>
Tguard <- type_check Gamma guard ;;
T1 <- type_check Gamma t ;;
T2 <- type_check Gamma f ;;
match Tguard with
| Nat => if eqb_ty T1 T2 then return T1 else fail
| _ => fail
end
```
```

```
```coq
(* Complete the following cases. *)
(* sums *)
(* FILL IN HERE *)
(* lists (the tlcase is given for free) *)
(* FILL IN HERE *)
tlcase t0 t1 x21 x22 t2 =>
| match type_check Gamma t0 with
| Some (List T) =>
match type_check Gamma t1,
```
```

```
type_check (update (update Gamma x22 (List T)) x21 T)
t2 with
| Some T1', Some T2' =>
if eqb_ty T1' T2' then Some T1' else None
| _ => None
end
| _ => None
end
(* unit *)
(* FILL IN HERE *)
(* pairs *)
(* FILL IN HERE *)
(* let *)
(* FILL IN HERE *)
(* fix *)
(* FILL IN HERE *)
...
(* ... and delete this line when you complete the exercise. *)
end.
```

出于娱乐目的，我们将使用比上面多一点自动化的方式来完成健全性证明，使用这些“超级策略”：

```
Ltac invert_typecheck Gamma t T :=
remember (type_check Gamma t) as TO;
destruct TO as [T|];
try solve_by_invert; try (inversion H0; eauto); try (subst; eauto).

Ltac analyze T1 T2 :=
destruct T as [T1 T2| | T1 T2 T1| | T1 T2]; try solve_by_invert.

Ltac fully_invert_typecheck Gamma t T1 T2 :=
let TX := fresh T in
remember (type_check Gamma t) as TO;
destruct TO as [TX|]; try solve_by_invert;
destruct TX as [T1 T2| | T1 T2 T1| | T1 T2];
try solve_by_invert; try (inversion H0; eauto); try (subst; eauto).

Ltac case_equality S T :=
destruct (eqb_ty S T) eqn: Heqb;
inversion H0; apply eqb_ty__eq in Heqb; subst; subst; eauto.
```

```
Theorem type_checking_sound : forall Gamma t T,
type_check Gamma t = Some T -> has_type Gamma t T.
Proof with eauto.
intros Gamma t. generalize dependent Gamma.
induction t; intros Gamma T Htc; inversion Htc.
- (* var *) rename s into x. destruct (Gamma x) eqn:H.
rename t into T'. inversion H0. subst. eauto. solve_by_invert.
- (* app *)
invert_typecheck Gamma t1 T1.
invert_typecheck Gamma t2 T2.
analyze T1 T11 T12.
case_equality T11 T2.
```

## 类型检查：STLC 的类型检查器

```
- (* abs *)
  rename s into x. rename t into T1.
  remember (update Gamma x T1) as Gamma'.
  invert_typecheck Gamma' t2 T0.

- (* const *) eauto.

- (* succ *)
  rename t into t1.
  fully_invert_typecheck Gamma t1 T1 T11 T12.

- (* pred *)
  rename t into t1.
  fully_invert_typecheck Gamma t1 T1 T11 T12.

- (* mult *)
  invert_typecheck Gamma t1 T1.
  invert_typecheck Gamma t2 T2.
  analyze T1 T11 T12; analyze T2 T21 T22.
  inversion H0. subst. eauto.

- (* test0 *)
  invert_typecheck Gamma t1 T1.
  invert_typecheck Gamma t2 T2.
  invert_typecheck Gamma t3 T3.
  destruct T1; try solve_by_invert.
  case_equality T2 T3.

(* FILL IN HERE *)

- (* tcase *)
  rename s into x31. rename s0 into x32.
  fully_invert_typecheck Gamma t1 T1 T11 T12.
  invert_typecheck Gamma t2 T2.
  remember (update (update Gamma x32 (List T11)) x31 T11) as Gamma'2.
  invert_typecheck Gamma'2 t3 T3.
  case_equality T2 T3.

(* FILL IN HERE *)

Qed.

Theorem type_checking_complete : forall Gamma t T,
  has_type Gamma t T -> type_check Gamma t = Some T.
Proof.
  intros Gamma t T Hty.
  induction Hty; simpl;
  try (rewrite IHHty);
  try (rewrite IHHty1);
  try (rewrite IHHty2);
  try (rewrite IHHty3);
  try (rewrite (eqb_ty_refl T1));
  try (rewrite (eqb_ty_refl T1));
  try (rewrite (eqb_ty_refl T2));
  eauto.

- destruct (Gamma x); try solve_by_invert. eauto.

Admitted. (* ... and delete this line *)

(*
Qed. (* ... and uncomment this one *)
*)
```

```
End TypecheckerExtensions.
```

## 练习：5 星，标准，可选 (stlc_step_function)

如前所述，我们展示了如何编写类型检查函数并证明其对于类型关系是健全且完备的。对运行语义也做同样的事——即，编写类型为 tm -> option tm 的函数 stepf，并证明其相对于 MoreStlc 章节中的 step 是健全且完备的。

```
Module StepFunction.
Import MoreStlc.
Import STLCExtended.

(* Operational semantics as a Coq function. *)
Fixpoint stepf (t : tm) : option tm
  (* REPLACE THIS LINE WITH " := _your_definition_ . " *). Admitted.

(* Soundness of stepf. *)
Theorem sound_stepf : forall t t',
  stepf t = Some t' -> t --> t'.
Proof. (* FILL IN HERE *) Admitted.

(* Completeness of stepf. *)
Theorem complete_stepf : forall t t',
  t --> t' -> stepf t = Some t'.
Proof. (* FILL IN HERE *) Admitted.

End StepFunction.
```

## 练习：5 星，标准，可选 (stlc_impl)

以《逻辑基础》中 ImpParser 章节描述的 Imp 解析器为指导，构建扩展 STLC 程序的解析器。将其与上述练习中的类型检查和步进函数结合，为该语言产生一个完整的类型检查器和解释器。

```
Module StlcImpl.
Import StepFunction.

(* FILL IN HERE *)
End StlcImpl.
```

```
(* Thu Feb 7 20:09:25 EST 2019 *)
```

## 记录

### 向 STLC 添加记录

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Imp.
From PLF Require Import Smallstep.
From PLF Require Import Stlc.
```

### 添加记录

我们在 MoreStlc 章节中了解到，记录可以被视为对乘积嵌套使用的语法糖。这对于简单示例是可以接受的，但这种编码是非正式的（实际上，如果我们真的这样处理记录，这将在解析器中完成，这里我们省略了），而且无论如何它效率都不高。因此，了解如何将记录视为语言的头等公民也很有趣。本章展示了如何做到这一点。

回顾我们之前给出的非正式定义：

```
Syntax:
t ::=                                      Terms:
  | {i1=t1, ..., in=tn}                    record
  | t.i                                    projection
  | ...

v ::=                                      Values:
  | {i1=v1, ..., in=vn}                    record value
  | ...

T ::=                                      Types:
  | {i1:T1, ..., in:Tn}                    record type
  | ...
```


