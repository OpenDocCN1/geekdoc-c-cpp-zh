
# 规范化

# 简单类型 λ 演算的规范化

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Lists.List. Import ListNotations.
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Smallstep.

Hint Constructors multi.
```

> (* 本章由 Andrew Tolmach 编写和维护 *)

本章是可选章节，基于 Pierce 的 _类型与程序设计语言_ (_Types and Programming Languages_) 第 12 章。将两章一起阅读可能会有所帮助，因为该章包含此处未重复的解释和非正式证明。

在本章中，我们考虑简单类型 λ 演算的另一个基本理论性质：即，类型正确的程序的求值保证在有限步骤内停止——也就是说，每个类型正确的项都是 _可规范化的_。

与我们迄今考虑过的类型安全性质不同，规范化性质不扩展到全功能编程语言，因为这些语言几乎总是用诸如一般递归（参见 MoreStlc 章节）或递归类型等构造扩展简单类型 λ 演算，这些构造可用于编写非终止程序。然而，当我们考虑多态版本的 λ 演算（如 System F-omega）的元理论时，规范化问题会在类型层面重新出现：在这个系统中，类型语言实际上包含了简单类型 λ 演算的一个副本，而类型检查算法的终止将取决于类型表达式上的“规范化”操作保证终止这一事实。

研究规范化证明的另一个原因是，它们是类型理论文献中最优美——也是最令人震撼——的数学之一，通常（如本章所示）涉及 _逻辑关系_ 这一基本证明技术。

我们在此考虑的演算是基于单个基类型 `bool` 并带有对的简单类型 λ 演算。我们将为基本 λ 演算项提供大部分细节，将 `bool` 视为未解释的基类型，并将布尔运算符和对的扩展留给读者。即使对于基础演算，规范化也并非完全平凡，因为每个项的归约都可能在子项中复制可归约表达式。

## 练习：2 星，标准 (norm_fail)

如果我们尝试通过对类型正确项的大小进行直接归纳来证明规范化，在哪里会失败？

```
(* FILL IN HERE *)
```

```
(* 不要修改以下行：*)
```

```
Definition manual_grade_for_norm_fail : option (nat*string) := None.
```

## 练习：5 星，标准，推荐 (norm)

理解这样复杂证明的最佳方法是（1）帮助填充它和（2）扩展它。我们省略了以下开发中的一些部分，包括一些引理的证明以及所有涉及积和条件的情况。请填充它们。

```
(* 不要修改以下行：*)
```

```
Definition manual_grade_for_norm : option (nat*string) := None.
```

## 语言

我们首先重复相关的语言定义，它与 MoreStlc 章节中的类似，再加上包括类型保持和步骤确定性在内的支持结果。（我们不需要进展。）你可以直接跳到规范化部分……

## 语法与运算语义

```
Inductive ty : Type :=
| Bool : ty
| Arrow : ty -> ty -> ty
| Prod : ty -> ty -> ty
.
```

```
Inductive tm : Type :=
(* 纯 STLC *)
| var : string -> tm
| app : tm -> tm -> tm
| abs : string -> tm -> tm -> tm
(* 对 *)
| pair : tm -> tm -> tm
| fst : tm -> tm
| snd : tm -> tm
(* 布尔值 *)
| tru : tm
| fls : tm
| test : tm -> tm -> tm -> tm.
(* 即，test t0 then t1 else t2 *)
```

## 替换

```
Fixpoint subst (x:string) (s:tm) (t:tm) : tm :=
  match t with
  | var y => if eqb_string x y then s else t
  | abs y T t1 =>
      abs y T (if eqb_string x y then t1 else (subst x s t1))
  | app t1 t2 => app (subst x s t1) (subst x s t2)
  | pair t1 t2 => pair (subst x s t1) (subst x s t2)
  | fst t1 => fst (subst x s t1)
  | snd t1 => snd (subst x s t1)
  | tru => tru
  | fls => fls
  | test t0 t1 t2 =>
      test (subst x s t0) (subst x s t1) (subst x s t2)
  end.
```

Notation "'[' x ':= s ']' t ' := (subst x s t) (at level 20).

## 归约

```
Inductive value : tm -> Prop :=
  | v_abs : x T11 t12,
    value (abs x T11 t12)
  | v_pair : v1 v2,
    value v1 ->
    value v2 ->
    value (pair v1 v2)
  | v_tru : value tru
  | v_fls : value fls
.
```

Hint Constructors value.

Reserved Notation "t1 '-->' t2" (at level 40).

```
Inductive step : tm -> tm -> Prop :=
  | ST_AppAbs : x T11 t12 v2,
    value v2 ->
    (app (abs x T11 t12) v2) --> [x:=v2]t12
  | ST_App1 : t1 t1' t2,
    t1 --> t1' ->
    (app t1 t2) --> (app t1' t2)
  | ST_App2 : v1 t2 t2',
    value v1 ->
    t2 --> t2' ->
    (app v1 t2) --> (app v1 t2')

  (* 对 *)
  | ST_Pair1 : t1 t1' t2,
    t1 --> t1' ->
    (pair t1 t2) --> (pair t1' t2)

  | ST_Pair2 : v1 t2 t2',
    value v1 ->
    t2 --> t2' ->
    (pair v1 t2) --> (pair v1 t2')

  | ST_Fst : t1 t1',
    t1 --> t1' ->
    (fst t1) --> (fst t1')

  | ST_FstPair : v1 v2,
    value v1 ->
    value v2 ->
    (fst (pair v1 v2)) --> v1

  | ST_Snd : t1 t1',
    t1 --> t1' ->
    (snd t1) --> (snd t1')

  | ST_SndPair : v1 v2,
    value v1 ->
    value v2 ->
    (snd (pair v1 v2)) --> v2

  (* 布尔值 *)
  | ST_TestTrue : t1 t2,
    (test tru t1 t2) --> t1

  | ST_TestFalse : t1 t2,
    (test fls t1 t2) --> t2

  | ST_Test : t0 t0' t1 t2,
    t0 --> t0' ->
    (test t0 t1 t2) --> (test t0' t1 t2)
```

where "t1 '-->' t2" := (step t1 t2).

Notation multistep := (multi step).

Notation "t1 '-->*' t2" := (multistep t1 t2) (at level 40).

Hint Constructors step.

Notation step_normal_form := (normal_form step).

Lemma value_normal : t, value t -> step_normal_form t.

## 类型

```
Definition context := partial_map ty.

Inductive has_type : context -> tm -> ty -> Prop :=
  (* 适当项的类型规则 *)
  | T_Var : Gamma x T,
      Gamma x = Some T ->
      has_type Gamma (var x) T,
  | T_Abs : forall x T11 T12 t12,
      has_type (update_context Gamma x T11) t12 T12 ->
      has_type Gamma (abs x T11 t12) (Arrow T11 T12)
  | T_App : T1 T2 Gamma t1 t2,
      has_type Gamma t1 (Arrow T1 T2) ->
      has_type Gamma t2 T1 ->
      has_type Gamma (app t1 t2) T2
  (* 对 *)
  | T_Pair : Gamma t1 t2 T1 T2,
      has_type Gamma t1 T1 ->
      has_type Gamma t2 T2 ->
      has_type Gamma (pair t1 t2) (Prod T1 T2)
  | T_Fst : Gamma t T1 T2,
      has_type Gamma t (Prod T1 T2) ->
      has_type Gamma (fst t) T1
  | T_Snd : Gamma t T1 T2,
      has_type Gamma t (Prod T1 T2) ->
      has_type Gamma (snd t) T2
  (* 布尔值 *)
  | T_True : Gamma,
      has_type Gamma tru Bool
  | T_False : Gamma,
      has_type Gamma fls Bool
  | T_Test : Gamma t0 t1 t2 T,
      has_type Gamma t0 Bool ->
      has_type Gamma t1 T ->
      has_type Gamma t2 T ->
      has_type Gamma (test t0 t1 t2) T
.
Hint Constructors has_type.
Hint Extern 2 (has_type _ (app _ _)) =>
  eapply T_App; auto.
Hint Extern 2 (_ = _) =>
  compute; reflexivity.
```

## 上下文不变性

```
Inductive appears_free_in : string -> tm -> Prop :=
  | afi_var : forall x,
      appears_free_in x (var x)
  | afi_app1 : forall x t1 t2,
      appears_free_in x t1 ->
      appears_free_in x (app t1 t2)
  | afi_app2 : forall x t1 t2,
      appears_free_in x t2 ->
      appears_free_in x (app t1 t2)
  | afi_abs : forall x y T11 t12,
      y <> x ->
      appears_free_in x t12 ->
      appears_free_in x (abs y T11 t12)
  (* 对 *)
  | afi_pair1 : forall x t1 t2,
      appears_free_in x t1 ->
      appears_free_in x (pair t1 t2)
  | afi_pair2 : forall x t1 t2,
      appears_free_in x t2 ->
      appears_free_in x (pair t1 t2)
  | afi_fst : forall x t,
      appears_free_in x t ->
      appears_free_in x (fst t)
  | afi_snd : forall x t,
      appears_free_in x t ->
      appears_free_in x (snd t)
  (* 布尔值 *)
  | afi_test0 : forall x t0 t1 t2,
      appears_free_in x t0 ->
      appears_free_in x (test t0 t1 t2)
  | afi_test1 : forall x t0 t1 t2,
      appears_free_in x t1 ->
      appears_free_in x (test t0 t1 t2)
  | afi_test2 : forall x t0 t1 t2,
      appears_free_in x t2 ->
      appears_free_in x (test t0 t1 t2)
.
Hint Constructors appears_free_in.
```

```
Definition closed (t:tm) :=
  forall x, ~ appears_free_in x t.
```

```
Lemma context_invariance : Gamma Gamma' t S,
  has_type Gamma t S ->
  (forall x, appears_free_in x t -> Gamma x = Gamma' x) ->
  has_type Gamma' t S.
```

```
Lemma free_in_context : x t T Gamma,
  appears_free_in x t ->
  has_type Gamma t T ->
  exists T', Gamma x = Some T'.
```

