

## 练习：3 星，标准，可选（箭头类型的规范形式）

```
Lemma canonical_forms_of_arrow_types : forall Gamma s T1 T2,
Gamma |- s : Arrow T1 T2 ->
value s ->
exists x S1 s2,
s = abs x S1 s2.
```

同样，类型 Bool 的规范形式是常量 tru 和 fls。

```
Lemma canonical_forms_of_Bool : forall Gamma s,
Gamma |- s : Bool ->
value s ->
s = tru \/ s = fls.
```

## 进展

进展的证明现在与纯 STLC 中的证明类似，只是在几个地方我们调用了规范形式引理...

> 定理（进展）：对于任何项 t 和类型 T，如果 empty |- t T，那么 t 是一个值或者存在某个项 t' 使得 t --> t'。

> 证明：设 t 和 T 已知，且 empty |- t T。对类型推导进行归纳。

T_Abs、T_Unit、T_True 和 T_False 的情况是直接的，因为抽象、单元、tru 和 fls 已经是值。T_Var 的情况是空的，因为变量在空上下文中不能被类型化。剩下的情况更有趣：

- 如果类型推导的最后一步使用规则 T_App，那么存在项 t1、t2 和类型 T1、T2，使得 t = t1 t2，T = T2，empty |- t1 T1 -> T2，且 empty |- t2 T1。而且，根据归纳假设，要么 t1 是值，要么它可以步进；要么 t2 是值，要么它可以步进。有三种可能性需要考虑：

- 假设存在某个项 t1' 使得 t1 |-> t1'。那么根据 ST_App1，t1 t2 |-> t1' t2。

- 假设 t1 是值且存在某个项 t2' 使得 t2 |-> t2'。那么根据规则 ST_App2，t1 t2 |-> t1 t2'，因为 t1 是值。

- 最后，假设 t1 和 t2 都是值。根据箭头类型的规范形式引理，我们知道 t1 的形式为 λ x:S1.s2，其中 x、S1 和 s2 某些值。但是，(λ x:S1.s2) t2 |-> [x:=t2]s2 根据 ST_AppAbs，因为 t2 是值。

- 如果推导的最后一步使用规则 T_Test，那么存在项 t1、t2 和 t3，使得 t = test t1 then t2 else t3，且 empty |- t1 Bool，empty |- t2 T，empty |- t3 T。而且，根据归纳假设，要么 t1 是值，要么它可以步进。

- 如果 t1 是值，那么根据布尔值的规范形式引理，要么 t1 = tru，要么 t1 = fls。在这两种情况下，t 都可以步进，使用规则 ST_TestTrue 或 ST_TestFalse。

- 如果 t1 可以步进，那么 t 也可以步进，使用规则 ST_Test。

- 如果推导的最后一步由 T_Sub 完成，那么存在类型 S 使得 S <: T 且 empty |- t S。所需结果正是类型子推导的归纳假设。

正式：

```
Theorem progress : forall t T,
  empty |- t T ->
  value t \/ exists t', t --> t'.
```

## 类型化的反演引理

保持性定理的证明在加入子类型化后也变得稍微复杂一些。原因是，与上面的“子类型化的反演引理”一样，在纯 STLC 中有许多关于类型化关系的事实直接来自定义（正式地说：可以直接从反演策略获得），但在存在子类型化时需要真正的证明，因为存在多种方式来推导相同的 has_type 语句。

下面的反演引理告诉我们，如果我们有一个关于某个类型化语句 Gamma |- abs x S1 . t2 : T 的推导，且其主项是抽象，那么必定存在某个子推导为体 t2 赋予类型。

*引理：如果 Gamma |- abs x S1 . t2 : T，那么存在类型 S2，使得 x:S1; Gamma |- t2 : S2 且 S1 -> S2 <: T。*

（注意，引理并*不*说“那么 T 本身是箭头类型”——这很诱人，但是错误的！）

证明：设 Gamma、x、S1、t2 和 T 已知，如所述。对 Gamma |- abs x S1 . t2 : T 的推导进行归纳。情况 T_Var、T_App 是空的，因为那些规则不能用于为语法抽象赋予类型。

- 如果推导的最后一步是使用 T_Abs，那么存在类型 T12 使得 T = S1 -> T12 且 x:S1; Gamma |- t2 : T12。选取 T12 作为 S2 就得到了我们需要的：S1 -> T12 <: S1 -> T12 由 S_Refl 得出。

- 如果推导的最后一步是使用 T_Sub，那么存在类型 S 使得 S <: T 且 Gamma |- abs x S1 . t2 : S。类型子推导的归纳假设告诉我们存在某个类型 S2，使得 S1 -> S2 <: S 且 x:S1; Gamma |- t2 : S2。选取类型 S2 就得到了我们需要的，因为 S1 -> S2 <: T 然后由 S_Trans 得出。

### 正式：

```
Lemma typing_inversion_abs : forall Gamma x S1 t2 T,
Gamma |- (abs x S1 t2) : T ->
exists S2,
Arrow S1 S2 <: T /\
(x:S1; Gamma) |- t2 : S2.
```

### 同样...

```
Lemma typing_inversion_var : forall Gamma x T,
Gamma |- (var x) : T ->
exists S,
Gamma x = Some S /\ S <: T.
```

```
Lemma typing_inversion_app : forall Gamma t1 t2 T2,
Gamma |- (app t1 t2) : T2 ->
exists T1,
Gamma |- t1 : Arrow T1 T2 /\
Gamma |- t2 : T1.
```

```
Lemma typing_inversion_true : forall Gamma T,
Gamma |- tru : T ->
Bool <: T.
```

```
Lemma typing_inversion_false : forall Gamma T,
Gamma |- fls : T ->
Bool <: T.
```

```
Lemma typing_inversion_if : forall Gamma t1 t2 t3 T,
Gamma |- (test t1 t2 t3) : T ->
Gamma |- t1 : Bool /\
Gamma |- t2 : T /\
Gamma |- t3 : T.
```

```
Lemma typing_inversion_unit : forall Gamma T,
Gamma |- unit : T ->
Unit <: T.
```

类型化的反演引理以及箭头类型之间子类型化的反演引理可以打包成一个有用的“组合引理”，告诉我们下面实际需要的确切内容。

```
Lemma abs_arrow : forall x S1 s2 T1 T2,
empty |- (abs x S1 s2) : Arrow T1 T2 ->
T1 <: S1 /\
(x:S1; empty) |- s2 : T2.
```

## 上下文不变性

上下文不变性引理遵循与纯 STLC 中相同的模式。

```
Inductive appears_free_in : string -> tm -> Prop :=
| afi_var : forall x,
appears_free_in x (var x)
| afi_appl : forall x t1 t2,
appears_free_in x t1 -> appears_free_in x (app t1 t2)
| afi_app2 : forall x t1 t2,
appears_free_in x t2 -> appears_free_in x (app t1 t2)
| afi_abs : forall x y T11 t12,
y <> x ->
appears_free_in x t12 ->
appears_free_in x (abs y T11 t12)
| afi_test1 : forall x t1 t2 t3,
appears_free_in x t1 ->
appears_free_in x (test t1 t2 t3)
| afi_test2 : forall x t1 t2 t3,
appears_free_in x t2 ->
appears_free_in x (test t1 t2 t3)
| afi_test3 : forall x t1 t2 t3,
appears_free_in x t3 ->
appears_free_in x (test t1 t2 t3)
```

```
Hint Constructors appears_free_in.
Lemma context_invariance : forall Gamma Gamma' t S,
Gamma |- t : S ->
(forall x, appears_free_in x t -> Gamma x = Gamma' x) ->
Gamma' |- t : S.
Lemma free_in_context : forall x t T Gamma,
appears_free_in x t ->
Gamma |- t : T ->
exists T', Gamma x = Some T'.
```

## 替换

替换引理的证明沿用与纯 STLC 相同的思路。唯一显著的变化是，有几个地方，我们不再使用内置的反演策略，而是需要使用上面证明过的反演引理，从关于子项良好类型化的假设中提取结构信息。

```
Lemma substitution_preserves_typing : forall Gamma x U v t S,
(x:U; Gamma) |- t : S ->
empty |- v : U ->
Gamma |- [x:=v]t : S.
```

## 保持性

保持性的证明现在与早期章节几乎相同，在适当的地方使用替换引理，并再次使用上面的反演引理从类型化假设中提取结构信息。

定理（保持性）：如果 t、t' 是项，T 是类型，使得 empty |- t : T 且 t --> t'，那么 empty |- t' : T。

证明：设 t 和 T 已知，使得 empty |- t : T。我们对这个类型推导的结构进行归纳，保持 t' 一般。T_Abs、T_Unit、T_True 和 T_False 的情况是空的，因为抽象和常量不会步进。T_Var 的情况也是空的，因为上下文是空的。

- 如果推导的最后一步由 T_App 完成，那么存在项 t1 和 t2 以及类型 T1 和 T2，使得 t = t1 t2，T = T2，empty |- t1 : T1 -> T2，且 empty |- t2 : T1。

根据步进关系的定义，t1 t2 有三种步进方式。情况 ST_App1 和 ST_App2 立即由类型化的归纳假设得出。

