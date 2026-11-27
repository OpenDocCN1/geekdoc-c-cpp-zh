

所提供的参数。

```
Module ExamplesLets.
Import Sub.
```

```
(* To illustrate the working of lets, assume that we want to
exploit the following lemma. *)
```

```
Import Sub.
```

```
Axiom typing_inversion_var : (G:context) (x:string) (T:ty),
has_type G (var x) T ->
S, G x = Some S -> subtype S T.
```

首先，假设我们有一个形式为 has_type G (var x) T 的假设 H。我们可以通过调用策略 lets K: typing_inversion_var H 来获取引理 typing_inversion_var 的结论，如下所示。

```
Lemma demo_lets_1 : (G:context) (x:string) (T:ty),
has_type G (var x) T ->
True.
Proof.
intros G x T H. dup.
(* step-by-step: *)
lets K: typing_inversion_var H.
destruct K as (S & Eq & Sub).
admit.
(* all at-once: *)
lets (S & Eq & Sub): typing_inversion_var H.
admit.
Abort.
```

假设现在我们知道 G、x 和 T 的值，并希望得到 S，同时将 has_type G (var x) T 作为子目标生成。为了表示我们希望 typing_inversion_var 的所有剩余参数作为子目标生成，我们使用三下划线符号 ___。（我们稍后将介绍一个名为 forwards 的简写策略，以避免编写三个下划线。）

```
Lemma demo_lets_2 : (G:context) (x:string) (T:ty), True.
Proof.
intros G x T.
lets (S & Eq & Sub): typing_inversion_var G x T ___.
Abort.
```

通常，只有一个上下文 G 和一个类型 T 适合用于证明 has_type G (var x) T，因此我们不需要费心显式地提供 G 和 T。调用 lets (S & Eq & Sub): typing_inversion_var x 即可。随后，变量 G 和 T 将使用存在性变量进行实例化。

```
Lemma demo_lets_3 : (x:string), True.
Proof.
intros x.
lets (S & Eq & Sub): typing_inversion_var x ___.
Abort.
```

我们甚至可以不提供任何参数来实例化 typing_inversion_var。在这种情况下，将引入三个统一变量。

```
Lemma demo_lets_4 : True.
Proof.
lets (S & Eq & Sub): typing_inversion_var ___.
Abort.
```

注意：如果我们只将引理的名称作为参数提供给 lets，它只会将该引理添加到证明上下文中，而不会尝试实例化其任何参数。

```
Lemma demo_lets_5 : True.
Proof.
lets H: typing_inversion_var.
Abort.
```

lets 的最后一个有用特性是双下划线符号，它允许在多个参数具有相同类型时跳过一个参数。在以下示例中，我们的假设对两个变量 n 和 m 进行量化，两者类型均为 nat。我们希望 m 被实例化为值 3，但不指定 n 的值。这可以通过编写 lets K: H ___ 3 来实现。

```
Lemma demo_lets_underscore :
( n m, n <= m -> n < m+1) ->
True.
Proof.
intros H.
(* If we do not use a double underscore, the first argument,
which is n, gets instantiated as 3. *)
lets K: H 3. (* gives K of type m, 3 <= m -> 3 < m+1 *)
clear K.
(* The double underscore preceding 3 indicates that we want
to skip a value that has the type nat (because 3 has
the type nat). So, the variable m gets instantiated as 3. *)
lets K: H ___ 3. (* gives K of type ?X <= 3 -> ?X < 3+1 *)
clear K.
Abort.
```

注意：可以使用 lets : E0 E1 E2 代替 lets H : E0 E1 E2。在这种情况下，名称 H 是任意选择的。

注意：策略 lets 最多接受五个参数。对于提供超过五个参数的情况，有另一种语法可用。它由特殊符号 >> 引入的列表组成，例如 lets H: (>> E0 E1 E2 E3 E4 E5 E6 E7 E8 E9 10)。

```
End ExamplesLets.
```

## applies、forwards 和 specializes 的工作原理

策略 applies、forwards 和 specializes 是简写形式，可用于代替 lets 来执行特定任务。

- forwards 是实例化引理所有参数的简写。更准确地说，forwards H : E0 E1 E2 E3 与 lets H : E0 E1 E2 E3 ___ 相同，其中三下划线具有前面解释过的相同含义。

- applies 允许使用 lets 的高级实例化模式构建引理，并立即应用该引理。因此，applys E0 E1 E2 E3 与 lets H : E0 E1 E2 E3 后跟 eapply H 然后 clear H 相同。

- specializes 是使用特定参数就地实例化上下文中假设的简写。更准确地说，specializes H E0 E1 与 lets H' : H E0 E1 后跟 clear H 并将 H' 重命名为 H 相同。

applys 的使用示例将在后面出现。forwards 的多个示例可以在教程章节 UseAuto 中找到。

## 实例化示例

```
Module ExamplesInstantiations.
Import Sub.
```

以下证明展示了几个用 lets 代替 destruct 的示例，以及用 applys 代替 apply 的示例。该证明还包含一些需要作为练习填空的空白处。

```
Lemma substitution_preserves_typing : Gamma x U v t S,
  has_type (update Gamma x U) t S ->
  has_type empty v U ->
  has_type Gamma ([x:=v]t) S.
Proof with eauto.
  intros Gamma x U v t S Htypt Htypv.
  generalize dependent S. generalize dependent Gamma.
  (induction t); intros; simpl.
  - (* var *)
    rename s into y.
    (* An example where destruct is replaced with lets. *)
    (* old: destruct (typing_inversion_var __ _ Htypt) as T [Hctx
    Hsub].*)
    (* new: *) lets (T&Hctx&Hsub): typing_inversion_var Htypt.
    unfold update, t_update in Hctx.
    destruct (eqb_stringP x y)...
    + (* x=y *)
      subst.
      inversion Hctx; subst. clear Hctx.
      apply context_invariance with empty...
      intros x Hcontra.
    (* A more involved example. *)
    (* old: destruct (free_in_context __ _ S empty Hcontra)
    as T' HT'... *)
    (* new: *)
    lets [T' HT']: free_in_context S (@empty ty) Hcontra...
    inversion HT'.
  - (* app *)
    (* Exercise: replace the following destruct with a lets. *)
    (* old: destruct (typing_inversion_app __ __ HTypt)
    as T1 [HTypt1 HTypt2]. apply T_App... *)
    (* FILL IN HERE *) admit.
  - (* abs *)
    rename s into y. rename t into T1.
    (* Here is another example of using lets. *)
    (* old: destruct (typing_inversion_abs __ __ HTypt). *)
    (* new: *) lets (T2&Hsub&HTypt2): typing_inversion_abs HTypt.
    (* An example of where apply with can be replaced with applys. *)
    (* old: apply T_Sub with (Arrow T1 T2)... *)
    (* new: *) applys T_Sub (Arrow T1 T2)...
    apply T_Abs...
    destruct (eqb_stringP x y).
    + (* x=y *)
      apply context_invariance...
      subst.
      intros x Hafi. unfold update, t_update.
      destruct (eqb_stringP y x)...
    + (* x<>y *)
      apply IHt. eapply context_invariance...
      intros z Hafi. unfold update, t_update.
      destruct (eqb_stringP y z)...
      subst. rewrite false_eqb_string...
  - (* tru *)
    lets: typing_inversion_true HTypt...
  - (* fls *)
    lets: typing_inversion_false HTypt...
  - (* test *)
    lets (HTyp1&HTyp2&HTyp3): typing_inversion_if HTypt...
  - (* unit *)
    (* An example where assert can be replaced with lets. *)
    (* old: assert (subtype Unit S)
    by apply (typing_inversion_unit __ HTypt)... *)
    (* new: *) lets: typing_inversion_unit HTypt...
    Admitted.
End ExamplesInstantiations.
```

## 总结

- introv 和 inverts 改进命名和反演。
- false 和 tryfalse 有助于丢弃荒谬的目标。
- unfolds 自动对头定义调用 unfold。
- gen 帮助设置用于归纳的目标。
- cases 和 cases_if 有助于情况分析。
- splits 和 branch 用于处理 n-ary 构造。
- asserts_rewrite、cuts_rewrite、subsths 和 fequals 有助于处理等式。
- lets、forwards、specializes 和 applies 提供非常方便地实例化引理的方法。
- applys_eq 可以节省在应用引理之前执行手动重写步骤的需要。
- admits、admit_rewrite 和 admit_goal 提供灵活性，以选择先尝试和解决哪些子目标。

使用这些策略可以提高 Coq 证明中的生产力。

如果您有兴趣在自己的开发中使用 LibTactics.v，请确保从以下网址获取最新版本：http://www.chargueraud.org/softs/tlc/。

( * Thu Feb 7 20:09:27 EST 2019 * )

