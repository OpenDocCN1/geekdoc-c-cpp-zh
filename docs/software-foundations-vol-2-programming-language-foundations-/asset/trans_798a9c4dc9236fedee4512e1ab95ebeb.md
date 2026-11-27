

```
hoare_proof P (WHILE b DO c END) (fun st => P st /\ ~(bassn b st))
| H_Consequence : forall (P Q P' Q' : Assertion) (c:com),
hoare_proof P' c Q' ->
(forall st, P st -> P' st) ->
(forall st, Q' st -> Q st) ->
hoare_proof P c Q.
```

我们不需要包含对应于 hoare_consequence_pre 或 hoare_consequence_post 的公理，因为这些可以很容易地从 H_Consequence 证明出来。

```
Lemma H_Consequence_pre : forall (P Q P': Assertion) (c:com),
hoare_proof P' c Q ->
(forall st, P st -> P' st) ->
hoare_proof P c Q.
```

```
Lemma H_Consequence_post : forall (P Q Q' : Assertion) (c:com),
hoare_proof P c Q' ->
(forall st, Q' st -> Q st) ->
hoare_proof P c Q.
```

作为示例，让我们构建一个表示 hoare 三元组推导的证明对象。

```
{{(X=3) [X > X + 2] [X > X + 1]}}
X ::= X + 1 ;; X ::= X + 2
{{X=3}}.
```

我们可以使用 Coq 的策略来帮助构建证明对象。

```
Example sample_proof :
hoare_proof
((fun st:state X = 3) [X > X + 2] [X > X + 1])
(X ::= X + 1 ;; X ::= X + 2)
(fun st:state X = 3).
Proof.
apply H_Seq; apply H_Asgn.
Qed.
(* Print sample_proof.
```

```
====>
H_Seq
((fun st : state => st X = 3) X > X + 2) X > X + 1)
(X ::= X + 1)
((fun st : state => st X = 3) X > X + 2)
(X ::= X + 2)
(fun st : state => st X = 3)
(H_Asgn
(fun st : state => st X = 3) X > X + 2)
X (X + 1))
(H_Asgn
(fun st : state => st X = 3)
X (X + 2))
```

## 属性

### 练习：2 星，标准 (hoare_proof_sound)

证明此类证明对象代表真实的主张。

```
Theorem hoare_proof_sound : forall P c Q,
hoare_proof P c Q -> ({{P}} c {{Q}}).
Proof.
(* FILL IN HERE *) Admitted.
```

我们也可以使用 Coq 的推理设施来证明关于 Hoare 逻辑的元定理。例如，这里是我们在 Hoare 章中看到的两个定理的类比——这次是用 Hoare 逻辑推导的语法（可证明性）来表达，而不是直接用 Hoare 三元组的语义。

第一个定理表明，对于每个 P 和 c，断言 {{P}} c {{True}} 在 Hoare 逻辑中是可证明的。请注意，该证明比 Hoare 中的语义证明更复杂：我们实际上需要对命令 c 的结构进行归纳。

```
Theorem H_Post_True_deriv:
forall c P, hoare_proof P c (fun _ True).
Proof.
intro c.
induction c; intro P.
- (* SKIP *)
apply H_Consequence.
apply H_Skip.
intros. apply H.
(* Proof of True *)
intros. apply I.
- (* ::= *)
eapply H_Consequence_pre.
apply H_Asgn.
intros. apply I.
- (* ; *)
eapply H_Consequence_pre.
apply H_Seq.
apply (IHc1 (fun _ True)).
apply IHc2.
intros. apply I.
- (* TEST *)
apply H_Consequence_pre with (fun _ True).
apply H_If.
apply IHc1.
apply IHc2.
intros. apply I.
- (* WHILE *)
eapply H_Consequence.
apply H_While.
apply IHc.
intros; apply I.
intros; apply I.
Qed.
```

同样，我们可以证明对于任何 c 和 Q，{{False}} c {{Q}} 是可证明的。

```
Lemma False_and_P_imp: forall P Q,
False -> Q.
Proof.
intros P Q [CONTRA HP].
destruct CONTRA.
Qed.
```

```
Tactic Notation "pre_false_helper" constr(CONSTR) :=
apply H_Consequence_pre;
[apply CONSTR | intros ? CONTRA; destruct CONTRA].
```

```
Theorem H_Pre_False_deriv:
forall c Q, hoare_proof (fun _ False) c Q.
Proof.
intros c.
intro Q.
induction c; intro Q.
- (* SKIP *) pre_false_helper H_Skip.
- (* ::= *) pre_false_helper H_Asgn.
- (* ;; *) pre_false_helper H_Seq. apply IHc1. apply IHc2.
- (* TEST *)
apply H_If; apply H_Consequence_pre.
apply IHc1. intro. apply False_and_P_imp.
apply IHc2. intro. apply False_and_P_imp.
- (* WHILE *)
apply H_Consequence_post.
apply H_While.
apply H_Consequence_pre.
apply IHc.
intro. apply False_and_P_imp.
intro. simpl. apply False_and_P_imp.
Qed.
```

作为最后一步，我们可以证明 hoare_proof 公理集足以证明关于（部分）正确性的任何真实事实。更准确地说，我们能够证明的任何语义 Hoare 三元组也可以从这些公理中证明。这样的公理集被称为 _相对完备_。我们的证明受到以下内容的启发：

http://www.ps.uni-saarland.de/courses/sem-ws11/script/Hoare.html

要进行证明，我们需要使用一种称为 _最弱前置条件_ 的技术装置来发明一些中间断言。给定命令 c 和所需的后置条件断言 Q，最弱前置条件 `wp c Q` 是一个断言 P，使得 {{P}} c {{Q}} 成立，并且，对于任何其他断言 P'，如果 {{P'}} c {{Q}} 成立，则 P -> P'。我们可以更直接地定义如下：

```
Definition wp (c:com) (Q:Assertion) : Assertion :=
fun s => forall s', s =[ c ]=> s' -> Q s'.
```

### 练习：1 星，标准 (wp_is_precondition)

```
Lemma wp_is_precondition: forall c Q,
{{wp c Q}} c {{Q}}.
(* FILL IN HERE *) Admitted.
```

### 练习：1 星，标准 (wp_is_weakest)

```
Lemma wp_is_weakest: forall c Q P',
{{P'}} c {{Q}} -> forall st, P' st -> wp c Q st.
(* FILL IN HERE *) Admitted.
```

以下实用引理也将很有用。

```
Lemma bassn_eval_false : forall b st,
~bassn b st -> beval st b = false.
Proof.
intros b st H. unfold bassn in H. destruct (beval st b).
exfalso. apply H. reflexivity.
reflexivity.
Qed.
```

### 练习：5 星，标准 (hoare_proof_complete)

完成定理的证明。

```
Theorem hoare_proof_complete: forall P c Q,
{{P}} c {{Q}} -> hoare_proof P c Q.
Proof.
intros P c. generalize dependent P.
induction c; intros P Q HT.
- (* SKIP *)
eapply H_Consequence.
apply H_Skip.
intros. assumption.
intro st. apply HT. apply E_Skip.
- (* ::= *)
eapply H_Consequence.
apply H_Asgn.
intros st. apply HT. econstructor. reflexivity.
intros; assumption.
- (* ;; *)
apply H_Seq with (wp c2 Q).
apply IHc1.
intros st' st'' E1 H. unfold wp. intros st'' E2.
apply HT. econstructor; assumption. assumption.
apply IHc2. intros st' st'' E1 H. apply H; assumption.
(* FILL IN HERE *) Admitted.
```

最后，我们可能希望我们的公理化 Hoare 逻辑是 *可判定的*；也就是说，存在一个（终止的）算法（*判定过程*），可以确定给定的 Hoare 三元组是否有效（可推导）。但这样的判定过程不存在！

考虑三元组 `{{True}} c {{False}}`。当且仅当 c 不终止时，该三元组有效。因此，任何能够确定任意三元组有效性的算法都可以解决停机问题。

同样，三元组 `{{True}} SKIP {{P}}` 当且仅当 `forall s, P s` 有效时才有效，其中 P 是 Coq 逻辑中的任意断言。但已知该逻辑不存在判定过程。

总体而言，这种公理化的呈现方式更清晰地说明了“在 Hoare 逻辑中给出证明”意味着什么。然而，从实际编写此类证明的角度来看，它并不完全令人满意：它相当冗长。Hoare2 章中关于形式化装饰程序的部分展示了我们可以做得更好。

```
(* Thu Feb 7 20:09:23 EST 2019 *)
```

## SMALLSTEP

### 小步操作语义

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Arith.Arith.
From Coq Require Import Arith.EqNat.
From Coq Require Import Init.Nat.
From Coq Require Import omega.Omega.
From Coq Require Import Lists.List.
Import ListNotations.
From PLF Require Import Maps.
From PLF Require Import Imp.
```

迄今我们所见的求值器（针对 aexps、bexps、命令等）均采用“大步”风格制定：它们指定给定表达式如何一次性求值为其最终值（或命令加存储如何求值为最终存储），即“一次性完成”。

这种风格对于许多目的来说简单而自然——确实，推广它的 Gilles Kahn 称其为自然语义。但它有一些做得不好的方面。特别是，它没有给我们提供一种自然的方式来讨论并发编程语言，其中程序的语义——即其行为的本质——不仅仅是哪些输入状态映射到哪些输出状态，还包括其沿途经过的中间状态，因为这些状态也可以被并发执行的代码观察到。

大步风格的另一个缺陷更具技术性，但在许多情况下至关重要。假设我们想要定义 Imp 的一个变体，其中变量可以保存数字或数字列表。在这种扩展语言的语法中，将有可能编写像 2 + nil 这样的奇怪表达式，我们对算术表达式的语义随后需要说明此类表达式的行为。一种可能性是维持每个算术表达式都求值为某个数字的约定，通过选择将列表视为数字的某种方式——例如，指定当列表出现在期望数字的上下文中时应将其解释为 0。但这实际上有点 hack。

更自然的方法是简单地说，像 2+nil 这样的表达式的行为是未定义的——即，它根本不求任何结果。我们可以轻松做到这一点：只需将 aeval 和 beval 制定为 Inductive 命题而不是 Fixpoints，以便将它们作为偏函数而不是全函数。

然而，现在我们遇到了一个严重的缺陷。在这种语言中，命令可能无法映射

