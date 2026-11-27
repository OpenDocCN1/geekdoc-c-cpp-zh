

```
Ltac cases_if_on_tactic E Eq :=
cases_if_on_tactic_core E Eq; try false; case_if_post Eq.
```

```
Tactic Notation "cases_if_on" constr(E) "as" simple_intropattern(EQ) :=
cases_if_on_tactic E Eq.
```

```
Tactic Notation "cases_if" "as" simple_intropattern(EQ) :=
match goal with
| context [if ?B then _ else _] cases_if_on B as Eq
| K: context [if ?B then _ else _] _ cases_if_on B as Eq
end.
```

```
Tactic Notation "cases_if" "in" hyp(H) "as" simple_intropattern(EQ) :=
match type of H with context [if ?B then _ else _]
cases_if_on B as Eq end.
```

```
Tactic Notation "cases_if" :=
let Eq := fresh "C" in cases_if as Eq.
```

```
Tactic Notation "cases_if" "in" hyp(H) :=
let Eq := fresh "C" in cases_if in H as Eq.
```

case_ifs 类似于 repeat case_if

```
Ltac case_ifs_core :=
repeat case_if.
```

```
Tactic Notation "case_ifs" :=
case_ifs_core.
```

destruct_if 在目标中查找形式为 if ?B then ?E_1 else ?E_2 的模式，并通过调用 destruct B 对 B 进行案例分析。它首先在目标中查找，否则在第一个包含 if 语句的假设中查找。

```
Ltac destruct_if_post := try false.
```

```
Tactic Notation "destruct_if"
"as" simple_intropattern(EQ1) simple_intropattern(EQ2) :=
match goal with
| context [if ?B then _ else _] destruct B as [EQ1|EQ2]
| K: context [if ?B then _ else _] _ destruct B as [EQ1|EQ2]
end;
destruct_if_post.
```

```
Tactic Notation "destruct_if" "in" hyp(H)
"as" simple_intropattern(EQ1) simple_intropattern(EQ2) :=
match type of H with context [if ?B then _ else _]
destruct B as [EQ1|EQ2] end;
destruct_if_post.
```

```
Tactic Notation "destruct_if" "as" simple_intropattern(EQ) :=
destruct_if as Eq Eq.
```

```
Tactic Notation "destruct_if" "in" hyp(H) "as" simple_intropattern(EQ) :=
destruct_if in H as Eq Eq.
```

```
Tactic Notation "destruct_if" :=
  let Eq := fresh "C" in destruct_if as Eq Eq.
Tactic Notation "destruct_if" "in" hyp(H) :=
  let Eq := fresh "C" in destruct_if in H as Eq Eq.
```

自 v8.5beta2 起已损坏。TODO：清理。

destruct_head_match 在目标形式为 match ?E with ... 或 match ?E with ... = _ 或 _ = match ?E with ... 时，对头模式匹配的参数进行案例分析。由于 Ltac 的限制，如果未出现匹配，此 tactic 不会失败。相反，它可能会对目标中的某个未指定子项进行案例分析。

警告：实验性。

```
Ltac find_head_match T :=
  match T with
  | context [?E] => E
  | _ => fail 1
  end.
```

```
Ltac destruct_head_match_core cont :=
  match goal with
  | ?T1 = ?T2 first [ let E := find_head_match T1 in cont E
                      | let E := find_head_match T2 in cont E ]
  | ?T1 => let E := find_head_match T1 in cont E
  end;
destruct_if_post.
```

```
Tactic Notation "destruct_head_match" "as" simple_intropattern(I) :=
  destruct_head_match_core ltac:(fun E => destruct E as I).
```

```
Tactic Notation "destruct_head_match" :=
  destruct_head_match_core ltac:(fun E => destruct E).
```

(**--为与 remember 兼容而提供 *)

cases' E 与 case_eq E 类似，不同之处在于它在上下文中生成等式，而不是在目标中。语法 cases' E as H 允许指定该假设的名称 H。

```
Tactic Notation "cases'" constr(E) "as" ident(H) :=
  let X := fresh "TEMP" in
  set (X := E) in *; def_to_eq X H E;
  destruct X.
```

```
Tactic Notation "cases'" constr(E) :=
  let x := fresh "Eq" in cases' E as x.
```

cases_if' 与 cases' if 类似，不同之处在于它生成对称等式。

```
Ltac cases_if_on' E Eq :=
  match type of E with
  | {_}+{_} => destruct E as [Eq|Eq]; try false; subst_hyp Eq
  | _ => let X := fresh "TEMP" in
         sets_eq X Eq E;
         destruct X
  end; case_if_post Eq.
```

```
Tactic Notation "cases_if'" "as" simple_intropattern(Eq) :=
  match goal with
  | context [ if ?B then _ else _ ] cases_if_on' B Eq
  | K: context [ if ?B then _ else _ ] _ cases_if_on' B Eq
  end.
```

```
Tactic Notation "cases_if'" :=
  let Eq := fresh "C" in cases_if' as Eq.
```

## 归纳

inductions E 是 dependent induction E 的简写。inductions E gen X1 .. XN 是 dependent induction E generalizing X1 .. XN 的简写。

From Coq Require Import Program.Equality.

```
Ltac inductions_post :=
  unfold eq' in *.

Tactic Notation "inductions" ident(E) :=
  dependent induction E; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) :=
  dependent induction E generalizing X1; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2) :=
  dependent induction E generalizing X1 X2; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) :=
  dependent induction E generalizing X1 X2 X3; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) ident(X4) :=
  dependent induction E generalizing X1 X2 X3 X4; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) ident(X4) ident(X5) :=
  dependent induction E generalizing X1 X2 X3 X4 X5; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) ident(X4) ident(X5) ident(X6) :=
  dependent induction E generalizing X1 X2 X3 X4 X5 X6;
  inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) ident(X4) ident(X5) ident(X6) ident(X7) :=
  dependent induction E generalizing X1 X2 X3 X4 X5 X6 X7;
  inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) ident(X4) ident(X5) ident(X6) ident(X7) ident(X8) :=
  dependent induction E generalizing X1 X2 X3 X4 X5 X6 X7 X8;
  inductions_post.
```

induction_wf IH: E X 用于应用给定良基关系的良基归纳原理。它适用于目标 PX，其中 PX 是关于 X 的命题。首先，它使用模式 X 将目标设置为 (fun a => P a) X 的形式，然后应用在 E 上实例化的良基归纳原理。

此处 E 可以是以下之一：

- R 类型为 A-->Prop 的 wf R 的证明
- 类型为 A-->Prop 的二元关系
- 类型为 A -> nat 的度量 / 仅在使用 LibWf 时

语法 induction_wf: E X 和 induction_wf E X。

```
(* DEPRECATED
Tactic Notation "induction_wf" ident(IH) ":" constr(E) ident(X) :=
pattern X; apply (well_founded_ind E); clear X; intros X IH.
*)
```

```
(* Tactic is later extended in module LibWf *)
Ltac induction_wf_core_then IH E X cont :=
let T := type of E in
let T := eval hnf in T in
let clearX tt :=
first [ clear X | fail 3 "the variable on which the induction is
done appears in the hypotheses" ] in
match T with
(* Support for measures from LibWf, add this:
| ?A -> nat =>
induction_wf_core_then IH (wf_measure E) X cont
*)
| ?A -> ?A -> Prop
pattern X;
first [
applies well_founded_ind E;
clearX tt;
(* Support for wf from LibWf
change well_founded with wf; auto with wf *)
intros X IH; cont tt ]
|
pattern X;
applies well_founded_ind E;
clearX tt;
intros X IH;
cont tt
end.
```

```
Ltac induction_wf_core IH E X :=
induction_wf_core_then IH E X ltac:(fun _ idtac).
```

```
Tactic Notation "induction_wf" ident(IH) ":" constr(E) ident(X) :=
induction_wf_core IH E X.
Tactic Notation "induction_wf" ":" constr(E) ident(X) :=
let IH := fresh "IH" in induction_wf IH: E X.
```

关于推导高度的归纳：辅助 tactic `induct_height` 有助于证明包含最大高度计数器的辅助判断的等价性（示例请参见 LibTactics Demos）。

```
From Coq Require Import Arith.Compare_dec.
From Coq Require Import omega.Omega.
```

```
Lemma induct_height_max2 : n1 n2 : nat,
  n, n1 < n  n2 < n.
Proof using.
  intros. destruct (lt_dec n1 n2).
  (S n2). omega.
  (S n1). omega.
Qed.
```

```
Ltac induct_height_step x :=
  match goal with
  | H: _ =>
    let n := fresh "n" in let y := fresh "x" in
    destruct H as [n ?];
    forwards (y&?&?) induct_height_max2 n x;
    induct_height_step y
  | _ => (S x); eauto
  end.
```

```
Ltac induct_height := induct_height_step O.
```

## 共归纳

Tactic `cofixs IH` 类似于 `cofix IH`，不同之处在于共归纳假设被标记为 IH : COIND P 的形式，而不是仅为 IH : P。这有助于其他 tactic 使用 `clear_coind` 清除共归纳假设。

```
Definition COIND (P:Prop) := P.
```

```
Tactic Notation "cofixs" ident(IH) :=
  cofix IH;
  match type of IH with ?P => change P with (COIND P) in IH end.
```

Tactic `clear_coind` 清除所有共归纳假设，前提是它们已被标记。

```
Ltac clear_coind :=
  repeat match goal with H: COIND _ => clear H end.
```

Tactic `abstracts tac` 类似于 `abstract tac`，不同之处在于它清除共归纳假设，以便生产力检查会通过。例如，可以使用 `abstracts omega` 以获得与 `omega` 相同的行为，但会生成一个辅助引理。

```
Tactic Notation "abstracts" tactic(tac) :=
  clear_coind; tac.
```

