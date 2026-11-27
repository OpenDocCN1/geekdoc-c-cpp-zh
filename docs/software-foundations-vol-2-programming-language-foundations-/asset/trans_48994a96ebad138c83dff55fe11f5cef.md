

```
st Y <> st X }} =>
{{ fun st st Z + st X = ((st Y) + 1) * m st X = m }}
Z := Z + X
{{ fun st st Z = ((st Y) + 1) * m st X = m }};;
Y := Y + 1
{{ fun st st Z = (st Y) * m st X = m }}
END
{{ fun st (st Z = (st Y) * m st X = m) st Y = st X }} =>
{{ fun st st Z = m * m }}.
```

Theorem square_simpler_dec_correct : forall m,
dec_correct (square_simpler_dec m).

Proof.
intro m. verify.
rewrite mult_plus_distr_r. simpl. rewrite <- plus_n_O.
reflexivity.
Qed.

## 两个循环

```
Definition two_loops_dec (a b c : nat) : decorated :=
{{ fun st True }} =>
{{ fun st c = 0 + c 0 = 0 }}
X := 0
{{ fun st c = st X + c 0 = 0 }};;
Y := 0
{{ fun st c = st X + c st Y = 0 }};;
Z := c
{{ fun st st Z = st X + c st Y = 0 }};;
WHILE ~(X = a) DO
{{ fun st (st Z = st X + c st Y = 0) st X <> a }} =>
{{ fun st st Z + 1 = st X + 1 + c st Y = 0 }}
X := X + 1
{{ fun st st Z + 1 = st X + c st Y = 0 }};;
Z := Z + 1
{{ fun st st Z = st X + c st Y = 0 }}
END
{{ fun st (st Z = st X + c st Y = 0) st X = a }} =>
{{ fun st st Z = a + st Y + c }};;
WHILE ~(Y = b) DO
{{ fun st st Z = a + st Y + c st Y <> b }} =>
{{ fun st st Z + 1 = a + st Y + 1 + c }}
Y := Y + 1
{{ fun st st Z + 1 = a + st Y + c }};;
Z := Z + 1
{{ fun st st Z = a + st Y + c }}
END
{{ fun st (st Z = a + st Y + c) st Y = b }} =>
{{ fun st st Z = a + b + c }}.
```

Theorem two_loops_correct : forall a b c,
dec_correct (two_loops_dec a b c).

Proof. intros a b c. verify. Qed.

## 幂级数

```
Fixpoint pow2 n :=
  match n with
  | 0 => 1
  | S n' => 2 * (pow2 n')
  end.
```

```
Definition dpow2_down (n : nat) :=
  (( fun st => True ) =>>
   (( fun st => 1 = (pow2 ((0 + 1)) - 1 = pow2 0 ))
   X := 0
   {{ fun st => 1 = (pow2 ((0 + 1)) - 1 = pow2 (st X) };;
   Y := 1
   {{ fun st => st Y = (pow2 ((st X + 1)) - 1 = pow2 (st X) };;
   Z := 1
   {{ fun st => st Y = (pow2 ((st X + 1)) - 1 /\ st Z = pow2 (st X) };;
   WHILE ~(X = n) DO
   {{ fun st => (st Y = (pow2 ((st X + 1)) - 1 /\ st Z = pow2 (st X))
   st X <> n ) } =>>
   {{ fun st => st Y + 2 * st Z = (pow2 ((st X + 2)) - 1
   2 * st Z = pow2 (st X + 1) }}
   Z := 2 * Z
   {{ fun st => st Y + st Z = (pow2 ((st X + 2)) - 1
   st Z = pow2 (st X + 1) };;
   Y := Y + Z
   {{ fun st => st Y = (pow2 ((st X + 2)) - 1
   st Z = pow2 (st X + 1) };;
   X := X + 1
   {{ fun st => st Y = (pow2 ((st X + 1)) - 1
   st Z = pow2 (st X) }}
   END
   {{ fun st => (st Y = (pow2 ((st X + 1)) - 1 /\ st Z = pow2 (st X))
   st X = n ) } =>>
   {{ fun st => st Y = pow2 (n+1) - 1 }}.
```

```
Lemma pow2_plus_1 : forall n,
pow2 (n+1) = pow2 n + pow2 n.
Proof. induction n; simpl. reflexivity. omega. Qed.
```

```
Lemma pow2_le1 : forall n, pow2 n >= 1.
Proof. induction n. simpl. constructor. simpl. omega. Qed.
```

```
Theorem dpow2_down_correct : forall n,
dec_correct (dpow2_down n).
Proof.
intro n. verify.
- (* 1 *)
rewrite pow2_plus_1. rewrite <- H0. reflexivity.
- (* 2 *)
rewrite <- plus_n_O.
rewrite <- pow2_plus_1. remember (st X) as n.
replace (pow2 (n + 1) - 1 + pow2 (n + 1))
with (pow2 (n + 1) + pow2 (n + 1) - 1) by omega.
rewrite <- pow2_plus_1.
replace (n + 1 + 1) with (n + 2) by omega.
reflexivity.
- (* 3 *)
rewrite <- plus_n_O. rewrite <- pow2_plus_1.
reflexivity.
- (* 4 *)
replace (st X + 1 + 1) with (st X + 2) by omega.
reflexivity.
Qed.
```

## 进一步练习

## 练习：3 星，高级 (slow_assignment_dec)

在上面的 slow_assignment 练习中，我们看到一种将当前存储在 X 中的数字赋值给变量 Y 的迂回方法：将 Y 设为 0，然后递减 X 直到它达到 0，每步递增 Y。编写这个装饰程序的正式版本并证明其正确性。

```
Example slow_assignment_dec (m : nat) : decorated
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
Theorem slow_assignment_dec_correct : forall m,
dec_correct (slow_assignment_dec m).
Proof. (* FILL IN HERE *) Admitted.
(* Do not modify the following line: *)
Definition manual_grade_for_check_defn_of_slow_assignment_dec : option (nat*string) := None.
```

## 练习：4 星，高级 (factorial_dec)

回顾我们之前使用过的阶乘函数：

```
Fixpoint real_fact (n : nat) : nat :=
match n with
| O => 1
| S n' => n * (real_fact n')
end.
```

遵循 subtract_slowly_dec 的模式，编写一个实现阶乘函数的装饰程序 factorial_dec，并将其正确性证明为 factorial_dec_correct。

```
(* FILL IN HERE *)
(* Do not modify the following line: *)
Definition manual_grade_for_factorial_dec : option (nat*string) := None.
```

## 练习：4 星，高级，可选 (fib_eqn)

斐波那契函数通常这样编写：

```
Fixpoint fib n :=
  match n with
  | 0 => 1
  | 1 => 1
  | _ => fib (pred n) + fib (pred (pred n))
  end.
```

这无法通过 Coq 的终止检查器，但这里有一个稍微笨拙一些的可以通过的定义：

```
Fixpoint fib n :=
  match n with
  | 0 => 1
  | S n' =>
    match n' with
    | 0 => 1
    | S n'' => fib n' + fib n''
    end
  end.
```

证明 fib 满足以下等式：

```
Lemma fib_eqn : forall n,
  n > 0 ->
  fib n + fib (Init.Nat.pred n) = fib (n + 1).
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：4 星，高级，可选 (fib)

以下 Imp 程序在终止时将 fib n 的值留在变量 Y 中：

```
X := 1;;
Y := 1;;
Z := 1;;
WHILE ~(X = n + 1) DO
  T := Z;;
  Z := Z + Y;;
  Y := T;;
  X := X + 1
END
```

填写以下 dfib 的定义，并证明它满足此规范：

`{{ True }} dfib {{ Y = fib n }}`

```
Definition T : string := "T".
```

```
Definition dfib (n : nat) : decorated
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
Theorem dfib_correct : forall n,
dec_correct (dfib n).
(* FILL IN HERE *) Admitted.
```

## 练习：5 星，高级，可选 (improve_dcom)

本节中定义的正式装饰程序旨在尽可能与本章前面定义的非正式程序相似。如果我们放弃这一要求，就可以消除几乎所有注释，只要求显式提供最终后条件和循环不变式。执行此操作——即，定义一个注释尽可能少的 dcom 新版本，并调整导致 verification_correct 定理的其余形式化开发。

```
(* FILL IN HERE *)
```

## 练习：4 星，高级，可选 (implement_dcom)

调整 Logical Foundations 中 ImpParser 章节介绍的 Imp 解析器，以解析装饰命令（可以是我们的，或者更好的是，你在上一个练习中定义的命令）。

```
(* FILL IN HERE *)
```

```
(* Thu Feb 7 20:09:23 EST 2019 *)
```

## HOAREASLOGIC

## 作为逻辑的 Hoare 逻辑

Hoare 逻辑在 Hoare 章节中的表述可以被描述为“模型论的”：每个构造子的证明规则都被呈现为关于程序求值行为的 *定理*，程序正确性（Hoare 三元组的有效性）的证明是通过直接在 Coq 中组合这些定理来构建的。

呈现 Hoare 逻辑的另一种方法是定义一个完全独立的证明系统——一组关于命令、Hoare 三元组等的公理和推理规则——然后说 Hoare 三元组的证明是该逻辑中的有效推导。我们可以通过给出这个新逻辑中 *有效推导* 的归纳定义来做到这一点。

本章为可选章节。阅读之前，你需要先阅读 *Logical Foundations (Software Foundations, 第 1 卷)* 中的 ProofObjects 章节。

```
From PLF Require Import Imp.
From PLF Require Import Hoare.
```

## 定义

```
Inductive hoare_proof : Assertion -> com -> Assertion -> Type :=
  | H_Skip : P,
    hoare_proof P (SKIP) P
  | H_Asgn : Q V a,
    hoare_proof (assn_sub V a Q) (V := a) Q
  | H_Seq : P c Q d R,
    hoare_proof P c Q -> hoare_proof Q d R -> hoare_proof P (c;;d) R
  | H_If : P Q b c1 c2,
    hoare_proof (fun st => P st /\ bassn b st) c1 Q ->
    hoare_proof (fun st => P st /\ ~(bassn b st)) c2 Q ->
    hoare_proof P (TEST b THEN c1 ELSE c2 FI) Q
  | H_While : P b c,
    hoare_proof (fun st => P st /\ bassn b st) c P ->
```

