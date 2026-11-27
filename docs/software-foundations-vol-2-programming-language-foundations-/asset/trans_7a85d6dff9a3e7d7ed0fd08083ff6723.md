

inverts H as 对假设 H 执行反演，替换生成的等式，并将其他新创建的假设放入目标中，以便用户显式命名。inverts keep H 与此相同，只是它不会清除 H。TODO: 使用此方法重新实现上面的 inverts

```
Ltac inverts_as_tactic H :=
  let rec go tt :=
    match goal with
    | (ltac:Mark _ _) => intros _
    | (?x = ?y -> _)  => let H := fresh "TEMP" in intro H;
                         first [ subst x | subst y ];
                         go tt
    | (existT ?P ?P x = existT ?P ?P y ?y -> _)
    => let H := fresh "TEMP" in intro H;
       generalize (@inj_pair2 _ P p x y H);
       clear H; go tt
    | ( _, _) =>
       intro; let H := get_last_hyp tt in mark_to_generalize H; go tt
    end
pose ltac_mark; inversion H;
generalize ltac_mark; gen_until_mark;
go tt; gen_to_generalize; unfolds ltac_to_generalize;
unfold eq' in *.
```

```
Tactic Notation "inverts" "keep" hyp(H) "as" :=
inverts_as_tactic H.
```

```
Tactic Notation "inverts" hyp(H) "as" :=
inverts_as_tactic H; clear H.
```

```
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) simple_intropattern(I6)
simple_intropattern(I7) :=
inverts H as; introv I1 I2 I3 I4 I5 I6 I7.
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) simple_intropattern(I6)
simple_intropattern(I7)
simple_intropattern(I8) :=
inverts H as; introv I1 I2 I3 I4 I5 I6 I7 I8.
```

lets_inverts E as I1 .. IN 在直觉上等价于 inverts E，区别在于它适用于任何表达式，而不仅仅是假设的名称。

```
Ltac lets_inverts_base E cont :=
  let H := fresh "TEMP" in lets H: E; try cont H.
```

```
Tactic Notation "lets_inverts" constr(E) :=
lets_inverts_base E ltac:(fun H inverts H).
```

## 带替换的注入

injcts 的底层实现

```
Ltac injcts_tactic H :=
  let rec go _ :=
    match goal with
    | (ltac_mark -> _) => intros _
    | (?x = ?y -> _) =>
      let H := fresh "TEMP" in intro H;
      first [ subst x | subst y | idtac ];
      go tt
    end in
  generalize ltac_mark; injection H; go tt.
```

injcts keep H 获取形式为 C a1 .. aN = C b1 .. bN 的假设 H，并替换所有已生成的等式 ai = bi。

```
Tactic Notation "injcts" "keep" hyp(H) :=
  injcts_tactic H.
```

injcts H 与 injcts keep H 类似，但会清除假设 H。

```
Tactic Notation "injcts" hyp(H) :=
  injcts_tactic H; clear H.
```

injection H as X1 .. XN 等同于执行 injection 后跟 intros X1 .. XN

```
Tactic Notation "inject" hyp(H) :=
  injection H.
Tactic Notation "inject" hyp(H) "as" ident(X1) :=
  injection H; intros X1.
Tactic Notation "inject" hyp(H) "as" ident(X1) ident(X2) :=
  injection H; intros X1 X2.
Tactic Notation "inject" hyp(H) "as" ident(X1) ident(X2) ident(X3) :=
  injection H; intros X1 X2 X3.
Tactic Notation "inject" hyp(H) "as" ident(X1) ident(X2) ident(X3)
ident(X4) :=
injection H; intros X1 X2 X3 X4.
Tactic Notation "inject" hyp(H) "as" ident(X1) ident(X2) ident(X3) ident(X4) ident(X5) :=
injection H; intros X1 X2 X3 X4 X5.
```

## 带替换的反演与注入——粗略实现

本节提供的 inversions 和 injections 策略与 inverts 和 injects 类似，区别在于它们会对上下文中的所有等式执行替换，而不仅仅是新生成的等式。代价是它们的实现更简单。

已弃用：这些策略不应再使用。

inversions keep H 与 inversions H 相同，但不会清除假设 H。

```
Tactic Notation "inversions" "keep" hyp(H) :=
inversion H; subst.
```

inversions H 是 inversion H 后跟 subst 和 clear H 的快捷方式。它是 inverts keep H 的粗略实现，当证明上下文中已包含等式时表现不佳。如果更好的实现证明太慢，则提供此方法作为备选。

```
Tactic Notation "inversions" hyp(H) :=
inversion H; subst; try clear H.
```

injections keep H 与 injection H 后跟 intros 和 subst 相同。它是 injects keep H 的粗略实现，当证明上下文中已包含等式，或目标以 forall 或蕴含式开头时表现不佳。

```
Tactic Notation "injections" "keep" hyp(H) :=
injection H; intros; subst.
```

injections H 与 injection H 后跟 clear H、intros 和 subst 相同。它是 injects keep H 的粗略实现，当证明上下文中已包含等式，或目标以 forall 或蕴含式开头时表现不佳。

```
Tactic Notation "injections" "keep" hyp(H) :=
injection H; clear H; intros; subst.
```

## 情况分析

cases 与 case_eq E 类似，区别在于它在上下文中而非目标中生成等式，并且生成的等式方向相反。语法 cases E as H 允许指定该假设的名称。

```
Tactic Notation "cases" constr(E) "as" ident(H) :=
let X := fresh "TEMP" in
set (X := E) in *; def_to_eq_sym X H E;
destruct X.
```

```
Tactic Notation "cases" constr(E) :=
let H := fresh "Eq" in cases E as H.
```

case_if_post H 将稍后定义为一种策略，用于清理假设 H 和目标。默认情况下，它会查找明显的矛盾。目前，此策略在 LibReflect 中被扩展以清理布尔命题。

```
Ltac case_if_post H :=
tryfalse.
```

case_if 在目标中查找形式为 if ?B then ?E1 else ?E2 的模式，并通过调用 destruct B 对 B 进行情况分析。包含矛盾的子目标会被丢弃。case_if 首先在目标中查找，否则在第一个包含 if 语句的假设中查找。case_if in H 可用于指定要考虑的假设。语法 case_if as Eq 和 case_if in H as Eq 允许命名来自情况分析的假设。

```
Ltac case_if_on_tactic_core E Eq :=
match type of E with
| (_ + _) => destruct E as [Eq | Eq]
| _ => let X := fresh "TEMP" in
sets_eq <- X Eq: E;
destruct X
end.
```

```
Ltac case_if_on_tactic E Eq :=
case_if_on_tactic_core E Eq; case_if_post Eq.
```

```
Tactic Notation "case_if_on" constr(E) "as" simple_intropattern(Eq) :=
case_if_on_tactic E Eq.
```

```
Tactic Notation "case_if" "as" simple_intropattern(Eq) :=
match goal with
| context [if ?B then _ else _] => case_if_on B as Eq
| K: context [if ?B then _ else _] => case_if_on B as Eq
end.
```

```
Tactic Notation "case_if" "in" hyp(H) "as" simple_intropattern(Eq) :=
match type of H with context [if ?B then _ else _]
case_if_on B as Eq with context [if ?B then _ else _]
```

```
Tactic Notation "case_if" :=
let Eq := fresh "C" in case_if as Eq.
```

```
Tactic Notation "case_if" "in" hyp(H) :=
let Eq := fresh "C" in case_if in H as Eq.
```

cases_if 与 case_if 类似，有两个主要区别：如果它创建形式为 x = y 的等式，然后在目标中替换它。

```
Ltac cases_if_on_tactic_core E Eq :=
match type of E with
| (_ + _) => destruct E as [Eq|Eq]; try subst_hyp Eq
| _ => let X := fresh "TEMP" in
sets_eq <- X Eq: E;
destruct X
end.
```

