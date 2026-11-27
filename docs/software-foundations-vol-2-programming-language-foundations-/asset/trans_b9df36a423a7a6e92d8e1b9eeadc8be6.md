

```coq
Inductive has_type : tm -> ty -> Prop :=
  | T_Tru :
      has_type tru Bool
  | T_Fls :
      has_type fls Bool
  | T_Test : t1 t2 t3 T,
      t1 Bool ->
      t2 T ->
      t3 T ->
      test t1 t2 t3 T
  | T_Zro :
      has_type zro Nat
  | T_Scc : t1,
      t1 Nat ->
      scc t1 Nat
  | T_Prd : t1,
      t1 Nat ->
      prd t1 Nat
  | T_Iszro : t1,
      t1 Nat ->
      iszro t1 Bool
```

```coq
where "' ' t ' ' T'" := (has_type t T).
```

```coq
Hint Constructors has_type.
```

```coq
Example has_type_l :
  test fls zro (scc zro) Nat.
Proof.
  apply T_Test.
  - apply T_Fls.
  - apply T_Zro.
  - apply T_Scc.
    + apply T_Zro.
Qed.
```

（由于我们已将类型关系的所有构造函数都包含在提示数据库中，auto 策略实际上可以自动找到此证明。）

重要的是要意识到，类型关系是一种保守的（或静态的）近似：它不考虑约简项时会发生什么——特别是，它不计算其正规形式的类型。

## 练习：1 星，标准，可选 (scc_hasty_nat__hastype_nat)

```coq
Example scc_hastype_nat__hastype_nat : t,
  scc t Nat ->
  t Nat.
Proof.
(* FILL IN HERE *) Admitted.
```

## 规范形式

以下两个引理捕捉了布尔值和数值的定义与类型关系一致的基本属性。

```coq
Lemma bool_canonical : t,
t Bool -> value t -> bvalue t.
```

```coq
Lemma nat_canonical : t,
t Nat -> value t -> nvalue t.
```

## 进展

类型关系享有两个关键属性。第一个是，带类型的正规形式不会卡住——或者说，如果一项带类型，那么它要么是一个值，要么至少可以走一步。我们称之为进展。

## 练习：3 星，标准 (finish_progress)

```coq
Theorem progress : t T,
t T ->
value t \/ t', t --> t'.
```

完成进展属性的正式证明。（在开始之前，请确保你理解下一个练习中给出的非正式证明部分——这将为你节省大量时间。）

## 练习：3 星，高级 (finish_progress_informal)

完成相应的非正式证明：

定理：如果 t T，那么要么 t 是一个值，要么存在某个 t' 使得 t --> t'。

证明：对 t T 的推导进行归纳。

- 如果推导中的最后一条规则是 T_Test，那么 t = test t1 then t2 else t3，且 t1 Bool、t2 T、t3 T。根据归纳假设，要么 t1 是一个值，要么 t1 可以步进到某个 t₁'。
  - 如果 t₁ 是一个值，那么根据规范形式引理以及 t₁ Bool 的事实，我们有 t₁ 是一个 bvalue——即它要么是 tru，要么是 fls。如果 t₁ = tru，则 t 通过 ST_TestTru 步进到 t₂；如果 t₁ = fls，则 t 通过 ST_TestFls 步进到 t₃。无论哪种情况，t 都可以步进，这正是我们要证明的。
  - 如果 t₁ 本身可以走一步，那么根据 ST_Test，t 也可以。
  - (* 此处填充 *)

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_finish_progress_informal : option
(nat*string) := None.
```

这个定理比我们在 Smallstep 章中看到的强进展定理更有趣，在那里所有正规形式都是值。在这里，一项可以卡住，但前提是它没有带类型。

## 类型保持

类型的第二个关键属性是，当一个带类型的项走一步时，结果也是一个带类型的项。

## 练习：2 星，标准 (finish preservation)

```coq
Theorem preservation : t t' T,
t T ->
t -> t'.
t' T.
```

完成保持属性的正式证明。（同样，请先确保你理解下一个练习中的非正式证明片段。）

![](img/db308fc389ea4d8f8d0e3de086ebe28b_157_0.png)

## 练习：3 星，高级 (finish_preservation_informal)

完成以下非正式证明：

> 定理：如果 t T 且 t --> t'，那么 t' T。

证明：对 t T 的推导进行归纳。

- 如果推导中的最后一条规则是 T_Test，那么 t = test t₁ then t₂ else t₃，且 t₁ Bool、t₂ T、t₃ T。检查小步归约关系的规则，并记住 t 的形式为 test ...，我们看到只有 ST_TestTru、ST_TestFls 或 ST_Test 可能被用来证明 t --> t'。
  - 如果最后一条规则是 ST_TestTru，那么 t' = t2。但我们知道 t2 T，所以我们完成了。
  - 如果最后一条规则是 ST_TestFls，那么 t' = t3。但我们知道 t3 T，所以我们完成了。
  - 如果最后一条规则是 ST_Test，那么 t' = test t1' then t2 else t3，其中 t1 --> t1'。我们知道 t1 Bool，因此根据归纳假设，t1' Bool。T_Test 规则随后给出 test t1' then t2 else t3 T，正如所要求的。
  - (* 此处填充 *)

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_finish_preservation_informal : option
(nat*string) := None.
```

## 练习：3 星，标准 (preservation_alternate_proof)

现在通过对评估推导（而非类型推导）进行归纳，再次证明同一属性。首先仔细阅读并思考上述证明的前几行，以确保你理解每个证明在做什么。此证明的设置类似，但不完全相同。

```coq
Theorem preservation' : t t' T,
t T ->
t --> t' ->
t' T.
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

保持定理常被称为主体归约，因为它告诉我们当类型关系的“主体”被归约时会发生什么。这一术语源于将类型语句视为句子的思考方式，其中项是主语，类型是谓语。

## 类型健全性

将进展和保持结合起来，我们看到一个带类型的项永远不会到达卡住状态。

```coq
Definition multistep := (multi step).
Notation "t1 '-->*' t2" := (multistep t1 t2) (at level 40).
```

```coq
Corollary soundness : t t' T,
t T ->
t -->* t' ->
~(stuck t').
```

## 附加练习

## 练习：2 星，标准，推荐 (subject_expansion)

在看到主体归约属性后，人们可能会想知道对立属性——主体扩展——是否也成立。也就是说，是否总是如此：如果 t --> t' 且 t' T，那么 t T？如果是，请证明它。如果不是，请给出一个反例。（你不需要在 Coq 中证明你的反例，但可以随意这样做。）

```coq
(* FILL IN HERE *)
```

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_subject_expansion : option (nat*string) := None.
```

## 练习：2 星，标准 (variation1)

假设我们向类型关系添加以下新规则：

```coq
| T_SccBool : t,
  t Bool ->
scc t Bool
```

在存在此规则的情况下，以下哪些属性仍然成立？对于每一个，写出“仍然成立”或“变为假”。如果一个属性变为假，请给出一个反例。

- 步进的确定性 (* 此处填充 *)
- 进展 (* 此处填充 *)
- 保持 (* 此处填充 *)

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_variation1 : option (nat*string) := None.
```

## 练习：2 星，标准 (variation2)

假设，相反，我们向步进关系添加以下新规则：

```coq
| ST_Funny1 : t2 t3,
  (test tru t2 t3) --> t3
```

在存在此规则的情况下，上述哪些属性变为假？对于每一个变为假的属性，请给出一个反例。(* 此处填充 *)

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_variation2 : option (nat*string) := None.
```

## 练习：2 星，标准，可选 (variation3)

假设相反，我们添加以下规则：

```coq
| ST_Funny2 : t1 t2 t2' t3,
 t2 --> t2' ->
 (test t1 t2 t3) --> (test t1 t2' t3)
```

在存在此规则的情况下，上述哪些属性变为假？对于每一个变为假的属性，请给出一个反例。(* 此处填充 *)

## 练习：2 星，标准，可选 (variation4)

假设相反，我们添加以下规则：

```coq
| ST_Funny3 :
 (prd fls) --> (prd (prd fls))
```

在存在此规则的情况下，上述哪些属性变为假？对于每一个变为假的属性，请给出一个反例。(* 此处填充 *)

## 练习：2 星，标准，可选 (variation5)

假设相反，我们添加以下规则：

```coq
| T_Funny4 :
 zro Bool
```

在存在此规则的情况下，上述哪些属性变为假？对于每一个变为假的属性，请给出一个反例。(* 此处填充 *)

## 练习：2 星，标准，可选 (variation6)

假设相反，我们添加以下规则：

```coq
| T_Funny5 :
 prd zro Bool
```

在存在此规则的情况下，上述哪些属性变为假？对于每一个变为假的属性，请给出一个反例。(* 此处填充 *)

## 练习：3 星，标准，可选 (more_variations)

尝试自行编写一些类似上述的练习。试着找到方法

