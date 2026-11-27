

## 练习：1 星，标准 (smallstep_bools)

以下哪些命题是可证明的？（这只是一个思维练习，但如果想要额外的挑战，欢迎在 Coq 中证明你的答案。）

```
| test : tm -> tm -> tm -> tm.
Inductive value : tm -> Prop :=
| v_tru : value tru
| v_fls : value fls.
Reserved Notation "t --> t'" (at level 40).
Inductive step : tm -> tm -> Prop :=
| ST_IfTrue : t1 t2,
    test tru t1 t2 --> t1
| ST_IfFalse : t1 t2,
    test fls t1 t2 --> t2
| ST_If : t1 t1' t2 t3,
    t1 --> t1'
    test t1 t2 t3 --> test t1' t2 t3
where "t --> t'" := (step t t').
```

```
Definition bool_step_prop1 :=
  fls --> fls.
(* FILL IN HERE *)
```

```
Definition bool_step_prop2 :=
  test
    tru
    (test tru tru tru)
    (test fls fls fls)
  --> tru.
(* FILL IN HERE *)
```

```
Definition bool_step_prop3 :=
  test
    (test tru tru tru)
    (test tru tru tru)
    fls
  -->
  test
    tru
    (test tru tru tru)
    fls.
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_smallstep_bools : option (nat*string) :=
  None.
```

## 练习：3 星，标准，可选 (progress_bool)

正如我们为加法表达式证明了进展定理一样，我们也可以对布尔表达式这样做。

```
Theorem strong_progress : t,
value t   ( t', t --> t').
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：2 星，标准，可选 (step_deterministic)

```
Theorem step_deterministic :
  deterministic step.
Proof.
(* FILL IN HERE *) Admitted.
```

```
Module Temp5.
```

## 练习：2 星，标准 (smallstep_bool_shortcut)

假设我们想要为布尔表达式的步进关系添加一个“短路”，以便它可以识别条件表达式的 then 分支和 else 分支是否为相同的值（要么是 tru，要么是 fls），并将整个条件表达式在单步中归约为这个值，即使守卫尚未归约为值。例如，我们希望以下命题是可证明的：

```
test
  (test tru tru tru)
fls
fls
-->
fls.
```

为步进关系编写一个额外的子句以实现此效果，并证明 bool_step_prop4。

```
Reserved Notation "t --> t'" (at level 40).
Inductive step : tm -> tm -> Prop :=
  | ST_IfTrue  : t1 t2,
      test tru t1 t2 --> t1
  | ST_IfFalse : t1 t2,
      test fls t1 t2 --> t2
  | ST_If   : t1 t1' t2 t3,
      t1 --> t1',
```

```
test t1 t2 t3 --> test t1' t2 t3
(* FILL IN HERE *)
where "t --> t'" := (step t t').
Definition bool_step_prop4 :=
test
(test tru tru tru)
fls
fls
--> fls.
Example bool_step_prop4holds :
bool_step_prop4.
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：3 星，标准，可选 (properties_of_altered_step)

可以证明，讲义中步进关系的确定性和强进展定理对于上面给出的 step 定义也成立。在我们添加子句 ST_ShortCircuit 后...

- 步进关系是否仍然确定性？写 yes 或 no，并简要（1 句话）解释你的答案。

可选：在 Coq 中证明你的答案是正确的。

```
(* FILL IN HERE *)
```

- 强进展定理是否成立？写 yes 或 no，并简要（1 句话）解释你的答案。

可选：在 Coq 中证明你的答案是正确的。

```
(* FILL IN HERE *)
```

- 一般来说，如果我们从原始步进关系中移除一个或多个构造子，是否有任何方式会导致强进展失败？写 yes 或 no，并简要（1 句话）解释你的答案。

```
(* FILL IN HERE *)
```

```
End Temp5.
End Temp4.
```

## 多步归约

到目前为止，我们一直在使用单步归约关系 -->，它形式化了执行程序的抽象机器的单个步骤。

我们可以使用同一台机器将程序归约到完成——以找出它们产生的最终结果。这可以形式化如下：

- 首先，我们定义一个多步归约关系 -->*，如果 t 可以通过任意数量（包括零个）单步归约到达 t'，则它将项 t 和 t' 相关联。

- 然后，我们将项 t 的“结果”定义为 t 通过多步归约可以到达的范式。

由于我们将多次重用多步归约的概念，让我们费一点事，将其泛化地定义。

给定一个关系 R（就当前目的而言，它将是 -->），我们定义一个关系 multi R，称为 R 的多步闭包，如下所示。

```
Inductive multi {X : Type} (R : relation X) : relation X :=
  | multi_refl : (x : X), multi R x x
  | multi_step : (x y z : X),
      R x y ->
      multi R y z ->
      multi R x z.
```

(在《逻辑基础》的 Rel 章节和 Coq 标准库中，这个关系被称为 clos_refl_trans_n。我们在这里给它一个更短的名称，以提高可读性。)

这个定义的效果是，multi R 将两个元素 x 和 y 相关联，如果

- x = y，或者

- R x y，或者

- 存在某个非空序列 z1, z2, ..., zn，使得

```
R x z1
R z1 z2
...
R zn y.
```

因此，如果 R 描述单步计算，那么 z1 ... zn 就是 x 和 y 之间的中间计算步骤序列。

我们将 -->* 写作项上的多步关系。

```
Notation "t -->* t' " := (multi step t t') (at level 40).
```

关系 multi R 有几个关键属性。

首先，它显然是自反的（即，x, multi R x x）。在 -->*（即 multi step）关系的情况下，直觉是一个项可以通过执行零步来执行到自身。

其次，它包含 R——也就是说，单步执行是多步执行的一种特例。（正是这一事实证明了术语“R 的多步闭包”中“闭包”一词的合理性。）

```
Theorem multi_R : (X : Type) (R : relation X) (x y : X),
R x y -> (multi R) x y.
```

第三，multi R 是传递的。

```
Theorem multi_trans :
(X : Type) (R : relation X) (x y z : X),
multi R x y ->
multi R y z ->
multi R x z.
```

特别是，对于项上的多步关系，如果 t1 -->* t2 且 t2 -->* t3，则 t1 -->* t3。

## 示例

以下是多步关系的一个具体实例：

```
Lemma test_multistep_1:
P
(P (C 0) (C 3))
(P (C 2) (C 4))
-->*
C ((0 + 3) + (2 + 4)).
```

以下是证明同一事实的另一种证明，它使用 eapply 来避免显式构造所有中间项。

```
Lemma test_multistep_1':
P
(P (C 0) (C 3))
(P (C 2) (C 4))
-->*
C ((0 + 3) + (2 + 4)).
Proof.
apply multi_step. { apply ST_Plus1. apply ST_PlusConstConst. }
apply multi_step. { apply ST_Plus2. apply v_const.
apply ST_PlusConstConst. }
apply multi_step. { apply ST_PlusConstConst. }
apply multi_refl.
Qed.
```

## 练习：1 星，标准，可选 (test_multistep_2)

```
Lemma test_multistep_2:
C 3 -->* C 3.
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：1 星，标准，可选 (test_multistep_3)

```
Lemma test_multistep_3:
  P (C 0) (C 3)
-->*
  P (C 0) (C 3).
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：2 星，标准 (test_multistep_4)

```
Lemma test_multistep_4:
  P
  (C 0)
  ((P (C 2)
  (P (C 0) (C 3))))
-->*
  P
  (C 0)
  (C (2 + (0 + 3))).
Proof.
(* FILL IN HERE *) Admitted.
```

## 再论范式

如果 t 在零步或多步中归约到 t'，且 t' 是一个范式，我们说“t' 是 t 的一个范式。”

```
Definition step_normal_form := normal_form step.
Definition normal_form_of (t t' : tm) :=
  (t -->* t' step_normal_form t').
```

我们已经看到，对于我们的语言，单步归约是确定性的——也就是说，给定的项最多只能以一种方式进行单步归约。由此可知，如果 t 可以到达一个范式，那么这个范式是唯一的。换句话说，我们实际上可以将 normal_form t t' 读作“t' 是 t 的范式。”

## 练习：3 星，标准，可选 (normal_forms_unique)

```
Theorem normal_forms_unique:
  deterministic normal_form_of.
Proof.
(* We recommend using this initial setup as-is! *)
unfold deterministic. unfold normal_form_of.
intros x Y1 Y2 P1 P2.
inversion P1 as [P11 P12]; clear P1.
```

