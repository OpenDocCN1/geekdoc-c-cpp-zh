

{{ True }} X ::= 3 {{ X = 3 }}

并不成立。这个三元组是有效的，但它不是 hoare_asgn 的一个实例，因为 True 和 (X = 3) [X -> 3] 不是语法上相等的断言。然而，它们在逻辑上是等价的，所以如果一个三元组有效，那么另一个也一定有效。我们可以用以下规则来捕捉这一观察：

```
{{P'}} c {{Q}}
P =>> P'
---------------- (hoare_consequence_pre_equiv)
{{P}} c {{Q}}
```

沿着这个思路再进一步，我们可以看到，对有效三元组的前置条件进行加强或对后置条件进行减弱，总会产生另一个有效三元组。这一观察由两个后果规则捕捉。

```
{{P'}} c {{Q}}
P =>> P'
---------------- (hoare_consequence_pre)
{{P}} c {{Q}}
```

```
{{P}} c {{Q}}
Q =>> Q'
---------------- (hoare_consequence_post)
{{P}} c {{Q'}}
```

以下是正式版本：

```
Theorem hoare_consequence_pre : (P P' Q : Assertion) c,
{{P'}} c {{Q}} ->
P =>> P' ->
{{P}} c {{Q}}.
```

```
Theorem hoare_consequence_post : (P Q Q' : Assertion) c,
{{P}} c {{Q}} ->
Q' =>> Q ->
{{P}} c {{Q'}}.
```

例如，我们可以这样使用第一个后果规则：

```
{{ True }} =>>
{{ 1 = 1 }}
X ::= 1
{{ X = 1 }}
```

或者，正式地……

```
Example hoare_asgn_example1 :
(fun st _ => True) X ::= 1 (fun st _ => st X = 1).
Proof.
(* WORKED IN CLASS *)
apply hoare_consequence_pre
with (P' := (fun st _ st X = 1) [X -> 1]).
apply hoare_asgn.
intros st H. unfold assn_sub, t_update. simpl. reflexivity.
Qed.
```

我们也可以用它来证明前面提到的例子。

```
(( X < 4 ) ) =>>
(( ( X < 5 ) [X -> X + 1] ))
X ::= X + 1
(( X < 5 ))
```

或者，正式地……

```
Example assn_sub_example2 :
((fun st => st X < 4 ))
X ::= X + 1
((fun st => st X < 5 )).
Proof.
(* WORKED IN CLASS *)
apply hoare_consequence_pre
with (P' := (fun st => st X < 5) [X -> X + 1]).
apply hoare_asgn.
intros st H. unfold assn_sub, t_update. simpl. omega.
Qed.
```

最后，为了证明方便，这里有一个组合后果规则，允许我们一次性改变前置条件和后置条件。

```
{{P'}} c {{Q'}}
P =>> P'
Q' =>> Q
{{P}} c {{Q}} (hoare_consequence)
```

```
Theorem hoare_consequence : (P P' Q Q' : Assertion) c,
{{P'}} c {{Q'}} ->
P =>> P' ->
Q' =>> Q ->
{{P}} c {{Q}}.
```

## 旁白：eapply 策略

现在正是重新审视 eapply 策略的好时机，我们在《逻辑基础》的 Auto 章节中简要介绍过它。

在上面 hoare_asgn_example1 和 hoare_consequence 的证明中，我们不得不显式地写出 "with (P' := ...)"，以确保 hoare_consequence_pre 规则前件中的所有元变量都被设置为具体值。（由于 P' 不出现在 hoare_consequence_pre 的结论中，将结论与当前目标进行统一的过程不会将 P' 限定为特定的断言。）

这很令人烦恼，一方面是因为断言有点长，另一方面是因为在 hoare_asgn_example1 中，我们接下来要做的事情——应用 hoare_asgn 规则——就会告诉我们它到底应该是什么！我们可以使用 eapply 而不是 apply 来告诉 Coq，

基本上，“耐心点：缺失的部分将在证明后面填补。”

```
Example hoare_asgn_example1' :
  ((fun st => True) ⊢
   X ::= 1
   ⊢ (fun st => st X = 1)).
Proof.
  apply hoare_consequence_pre.
  apply hoare_asgn.
  intros st H. reflexivity. Qed.
```

一般来说，eapply H 策略的工作方式与 apply H 类似，只不过，如果将目标与 H 的结论进行统一无法确定如何实例化 H 前件中出现的所有变量，eapply H 会将这些变量替换为存在变量（写作 ??nat），它们充当占位符，表示将在证明后面（通过进一步的统一）确定的表达式。

为了使 Qed 成功，所有存在变量都需要在证明结束时被确定。否则 Coq 会（理所当然地）拒绝接受该证明。请记住，Coq 策略构建证明对象，而包含存在变量的证明对象是不完整的。

```
Lemma silly1 :
  (P : nat → nat → Prop) (Q : nat → Prop),
  ( x y : nat, P x y →
  Q 42.
Proof.
  intros P Q HP HQ. apply HQ. apply HP.
```

Coq 在 apply HP 之后会发出警告。（“所有剩余目标都搁置了”意味着我们已经完成了所有顶级证明义务，但在过程中我们把一些目标搁置起来稍后处理，而那些目标尚未完成。）尝试用 Qed 关闭证明会报错。

```
Abort .
```

还有一个额外的约束是，存在变量不能被实例化为包含在创建该存在变量时不存在的普通变量的项。（这一技术限制的原因是，允许这种实例化会导致 Coq 逻辑的不一致。）

```
Lemma silly2 :
  (P : nat → nat → Prop) (Q : nat → Prop),
  (exists y, P 42 y) ->
  (forall x y : nat, P x y → Q x) ->
  Q 42.
Proof.
  intros P Q HP HQ. apply HQ. destruct HP as [y HP'].
```

上面执行 apply HP' 会失败，并出现以下错误：

```
Error: Impossible to unify "?175" with "y".
```

在这种情况下，有一个简单的修复方法：在执行 apply HQ 之前先执行 destruct HP。

```
Abort .
```

```
Lemma silly2_fixed :
  (P : nat -> nat -> Prop) (Q : nat -> Prop),
  (exists y, P 42 y) ->
  (forall x y : nat, P x y -> Q x) ->
  Q 42.
Proof.
  intros P Q HP HQ. destruct HP as [y HP']. apply HQ. apply HP'.
Qed.
```

最后一步中的 apply HP' 将目标中的存在变量与变量 y 进行统一。

请注意，assumption 策略在这种情况下不起作用，因为它无法处理存在变量。不过，Coq 还提供了 eassumption 策略，如果某个前件在存在变量实例化程度上与目标匹配，它就能解决目标。如果我们愿意，可以用它来代替 apply HP'。

```
Lemma silly2_assumption : (P : nat -> nat -> Prop) (Q : nat -> Prop),
  (exists y, P 42 y) ->
  (forall x y : nat, P x y -> Q x) ->
  Q 42.
Proof.
  intros P Q HP HQ. destruct HP as [y HP']. eapply HQ. assumption.
Qed.
```

## 练习：2 星，标准 (hoare_asgn_examples_2)。

将这些非正式的 Hoare 三元组……

```
{{ X + 1 <= 5 }} X ::= X + 1 {{ X <= 5 }}
{{ 0 <= 3 /\ 3 <= 5 }} X ::= 3 {{ 0 <= X /\ X <= 5 }}
```

……翻译为正式语句（命名为 assn_sub_ex1' 和 assn_sub_ex2'），并使用 hoare_asgn 和 hoare_consequence_pre 来证明它们。

```
(* FILL IN HERE *)
(* Do not modify the following line: *)
Definition manual_grade_for_hoare_asgn_examples_2 : option
(nat*string) := None.
```

## 跳过

由于 SKIP 不改变状态，它保持任何断言 P：

```
{{ P }} SKIP {{ P }}               (hoare_skip)
```

```
Theorem hoare_skip : P,
  {{P}} SKIP {{P}}.
```

## 顺序执行

更有趣的是，如果命令 c1 将任何满足 P 的状态带入满足 Q 的状态，且 c2 将任何满足 Q 的状态带入满足 R 的状态，那么先执行 c1 再执行 c2 将把任何满足 P 的状态带入满足 R 的状态：

{{ P }} c1 {{ Q }}
{{ Q }} c2 {{ R }}
------------------- (hoare_seq)
{{ P }} c1;;c2 {{ R }}

```
Theorem hoare_seq : P Q R c1 c2,
{{Q}} c2 {{R}} ->
{{P}} c1 {{Q}} ->
{{P}} c1;;c2 {{R}}.
```

请注意，在正式规则 hoare_seq 中，前件的顺序是颠倒的（c2 在 c1 之前）。这与我们使用该规则的许多情况中信息的自然流动相符，因为构建 Hoare 逻辑证明的自然方式是从程序的末尾（带有最终后置条件）开始，并将后置条件通过命令向后推，直到到达开头。

非正式地，使用顺序规则展示证明的一种好方法是将其作为“装饰程序”，其中中间断言 Q 写在 c1 和 c2 之间：

```
{{ a = n }}
X ::= a;;
{{ X = n }} <-- decoration for Q
SKIP
{{ X = n }}
```

下面是一个同时涉及赋值和顺序执行的程序示例。

```
Example hoare_asgn_example3 : a n,
{{fun st => aeval st a = n}}
X ::= a;; SKIP
{{fun st => st X = n}}.
Proof.
intros a n. eapply hoare_seq.
- (* right part of seq *)
  apply hoare_skip.
- (* left part of seq *)
  eapply hoare_consequence_pre. apply hoare_asgn.
  intros st H. subst. reflexivity.
Qed.
```

我们通常将 hoare_seq 与 hoare_consequence_pre 和 eapply 策略结合使用，如本例所示。

