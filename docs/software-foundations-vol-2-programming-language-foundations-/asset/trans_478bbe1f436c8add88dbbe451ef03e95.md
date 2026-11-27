

## USEAUTO

### Coq证明中自动化的理论与实践

(* 本章由 Arthur Chargueraud 编写和维护 *)

在机器检查的证明中，每一个细节都必须得到证明。这可能会导致巨大的证明脚本。幸运的是，Coq自带证明搜索机制和多个决策过程，使系统能够自动合成简单的证明片段。当设置得当时，自动化非常强大。本章的目的是解释Coq中自动化的工作原理。

本章分为两部分。第一部分侧重于一种称为“证明搜索”的一般机制。简而言之，证明搜索包括以各种可能的方式天真地尝试应用引理和假设。第二部分描述了“决策过程”，这些是擅长解决属于Coq逻辑特定片段的证明义务的策略。

本章中使用的许多示例由小引理组成，这些引理是为了说明自动化的特定方面而编造的。这些示例与软件基础课程的其余部分完全独立。本章还包含一些较大的示例，用于说明如何在现实证明中使用自动化。这些示例取自课程的其他章节（主要来自STLC），我们展示的证明使用了库LibTactics.v中的策略，该库在UseTactics章节中介绍。

```
From Coq Require Import Arith.Arith.
From PLF Require Import Maps.
From PLF Require Import Smallstep.
From PLF Require Import Stlc.
From PLF Require Import LibTactics.
From PLF Require Imp.
From Coq Require Import Lists.List.
Import ListNotations.
```

## 证明搜索的基本特性

证明搜索的思想是用单个策略（例如auto）的调用来替代应用引理和假设的一系列策略。这种证明自动化形式节省了大量精力。它通常会导致更短的证明脚本，并且这些脚本通常对更改更具鲁棒性。如果对定义做了一点小更改，利用自动化的证明可能根本不需要修改。当然，使用过多的自动化是个坏主意。当证明脚本不再记录证明的主要论点时，在定义更改后脚本损坏时，修复它就会变得困难。总的来说，合理使用自动化通常是一大胜利，因为它在构建证明脚本和随后维护这些脚本方面都节省了大量时间。

## 证明搜索的强度

我们将研究四种证明搜索策略：auto、eauto、iauto和jauto。策略auto和eauto是Coq内置的。策略iauto是内置策略try solve [intuition eauto]的缩写。策略jauto定义在库LibTactics中，它在调用eauto之前仅对目标进行一些预处理。本章的目的是解释证明搜索的一般原则，并提供经验法则，以推断上述四种策略中哪一种最适合解决给定的目标。

证明搜索是效率与表达能力之间的折中，即策略能解决的目标的复杂性与策略终止所需时间之间的权衡。策略auto仅通过使用基本策略reflexivity、assumption和apply来构建证明。策略eauto还可以利用apply。策略jauto通过能够打开上下文中出现的合取和存在量词来扩展eauto。策略iauto能够以相当巧妙的方式处理合取、析取和否定；但是它无法从上下文中打开存在量词。此外，当目标涉及多个析取时，iauto通常会变得非常慢。

请注意，证明搜索策略从不执行任何重写步骤（策略rewrite、subst），也不对任意数据结构或属性进行情况分析（策略destruct和inversion），也不进行归纳证明（策略induction）。因此，证明搜索确实旨在自动化证明各个分支的最后几步。它无法发现证明的整体结构。

## 基础

策略auto能够解决可以通过一系列intros、apply、assumption和reflexivity来证明的目标。下面给出两个示例。第一个示例展示了auto随时调用reflexivity的能力。事实上，调用reflexivity始终是auto尝试做的第一件事。

```
Lemma solving_by__reflexivity :
  2 + 3 = 5.
Proof. auto. Qed.
```

第二个示例说明了一个需要连续两次调用apply的证明。目标是证明：如果对于任意n，Q n蕴含P n，且对于任意n，Q n成立，那么P 2成立。

```
Lemma solving_by_apply : (P Q : nat->Prop),
  (n, Q n -> P n) ->
  (n, Q n) ->
  P 2.
Proof. auto. Qed.
```

如果我们想查看auto得出了什么证明，一种可能性是使用命令查看生成的证明项：

```
Print solving_by_apply.
```

证明项是：

```
fun (P Q : nat -> Prop) (H : n : nat, Q n -> P n) (H0 : n : nat, Q n) H 2
(H0 2)
```

这基本上意味着auto应用了假设H（第一个），然后应用了假设H0（第二个）。

策略auto可以调用apply但不能调用eapply。因此，auto无法利用那些实例化无法直接从证明目标中推导出的引理。要利用此类引理，需要调用策略eauto，它能够调用eapply。

在下面的示例中，第一个假设断言P n对于某个m成立，目标是证明Q 1蕴含P 2。这个蕴含直接从假设中得出，通过将m实例化为值1。下面的证明脚本显示eauto成功解决了目标，而auto无法做到。

```
Lemma solving_by_eapply : (P Q : nat->Prop),
  (n m, Q m -> P n) ->
  Q 1 ->
  P 2.
Proof. auto. eauto. Qed.
```

## 合取

迄今为止，我们已经看到eauto比auto更强，因为它可以处理eapply。同样，我们将看到jauto和iauto比auto和eauto更强，因为它们对合取提供了更好的支持。

策略auto和eauto可以证明形式为F /\ F'的目标，其中F和F'是两个命题，只要在当前上下文中F和F'都能被证明即可。下面是一个示例。

```
Lemma solving_conj_goal : (P : nat->Prop) (F : Prop),
  (n, P n) ->
  F /\
  F -> P 2.
Proof. auto. Qed.
```

然而，当假设是合取时，auto和eauto无法利用这个合取。起初，eauto能够证明非常复杂的目标，却无法证明F /\ F'蕴含F，这可能相当令人惊讶。策略iauto和jauto能够分解上下文中的合取。下面是一个示例。

```coq
Lemma solving_conj_hyp : (F F' : Prop),
  F /\ F' ->
  F.
Proof. auto. eauto. jauto. (* or iauto *) Qed.
```

策略jauto的实现是先调用名为jauto_set的预处理策略，然后调用eauto。因此，要了解jauto的工作原理，可以直接调用策略jauto_set。

```coq
Lemma solving_conj_hyp' : (F F' : Prop),
  F /\ F' ->
  F.
Proof. intros. jauto_set. eauto. Qed.
```

接下来是一个更复杂的目标，可以由iauto和jauto解决。

```coq
Lemma solving_conj_more : (P Q R : nat->Prop) (F : Prop),
  (F -> (n m, (Q m /\ R n) -> P n)) ->
  (F -> R 2) ->
  Q 1 ->
  P 2.
Proof. jauto. (* or iauto *) Qed.
```

iauto和jauto的策略是对顶层合取进行全局分析，然后调用eauto。因此，这些策略不擅长处理作为某些全称量词假设的结论出现的合取。下面的示例说明了Coq证明搜索机制的一般弱点。

```coq
Lemma solving_conj_hyp_forall : (P Q : nat->Prop),
  (n, P n /\ Q n) ->
  P 2.
Proof.
auto. eauto. iauto. jauto.
(* Nothing works, so we have to do some of the work by hand *)
intros. destruct (H 2). auto.
Qed.
```

这种情况略显令人失望，因为自动化能够证明下面这个非常相似的目标。唯一的区别是全称量词已被分配到合取上。

```coq
Lemma solved_by_jauto : (P Q : nat->Prop) (F : Prop),
  (n, P n) (n, Q n) ->
  P 2.
Proof. jauto. (* or iauto *) Qed.
```

