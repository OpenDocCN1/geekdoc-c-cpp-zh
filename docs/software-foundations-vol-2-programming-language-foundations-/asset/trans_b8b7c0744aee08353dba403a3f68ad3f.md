

Tactic Notation "rapply_8" constr(t) :=
  old_refine (@t ________).
Tactic Notation "rapply_9" constr(t) :=
  old_refine (@t __________).
Tactic Notation "rapply_10" constr(t) :=
  old_refine (@t ___________).

lets_base H E 将假设 H : T 添加到上下文中，其中 T 是术语 E 的类型。如果 H 是引入模式，它将根据该模式析构 H。

```
Ltac lets_base I E := generalize E; intros I.
```

applys_to H E 通过将假设 H 的类型替换为将术语 E 应用于 H 的结果来转换假设 H 的类型。直观地说，它相当于 lets H : (E H)。

```
Tactic Notation "applys_to" hyp(H) constr(E) :=
  let H' := fresh "TEMP" in rename H into H';
  (first [ lets_base H (E H')
    | lets_base H (E _ H')
    | lets_base H (E _ _ H')
    | lets_base H (E _ _ _ H')
    | lets_base H (E _ _ _ _ H')
    | lets_base H (E _ _ _ _ _ H')
    | lets_base H (E _ _ _ _ _ _ H')
    | lets_base H (E _ _ _ _ _ _ _ H')
    | lets_base H (E _ _ _ _ _ _ _ _ H')
    ]); clear H'.
```

applys_to H1, ..., HN E 将 E 应用于多个假设

```
Tactic Notation "applys_to" "hyp (H1) ," "hyp (H2)" constr(E) :=
  applys_to H1 E; applys_to H2 E.
Tactic Notation "applys_to" "hyp (H1) ," "hyp (H2) ," "hyp (H3)" constr(E)
  :=
  applys_to H1 E; applys_to H2 E; applys_to H3 E.
Tactic Notation "applys_to" "hyp (H1) ," "hyp (H2) ," "hyp (H3) ,"
  "hyp (H4)" constr(E) :=
  applys_to H1 E; applys_to H2 E; applys_to H3 E; applys_to H4 E.
```

constructors 调用 constructor 或 econstructor。

```
Tactic Notation "constructors" :=
  first [ constructor | econstructor ]; unfold eq'.
```

## 断言

asserts H: T 是 assert (H : T) 的另一种语法，也适用于引入模式。例如，可以写：asserts [x P] ( n, n = 3 )，或 asserts [H|H] (n = 0 n = 1)。

```
Tactic Notation "asserts" simple_intropattern(I) : constr(T) :=
  let H := fresh "TEMP" in assert (H : T);
[ | generalize H; clear H; intros I ].
```

asserts H1 .. HN: T 是 asserts [H1 H2 .. HN] T 的简写。

```
Tactic Notation "asserts" simple_intropattern(I1)
simple_intropattern(I2) ":" constr(T) :=
asserts [I1 I2]: T.
```

```
Tactic Notation "asserts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) ":" constr(T) :=
asserts [I1 [I2 I3]]: T.
```

```
Tactic Notation "asserts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) ":" constr(T) :=
asserts [I1 [I2 [I3 I4]]]: T.
```

```
Tactic Notation "asserts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) simple_intropattern(I5) ":" constr(T) :=
asserts [I1 [I2 [I3 [I4 I5]]]]: T.
```

```
Tactic Notation "asserts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) simple_intropattern(I5)
simple_intropattern(I6) ":" constr(T) :=
asserts [I1 [I2 [I3 [I4 [I5 I6]]]]]: T.
```

asserts: T 是 asserts H: T，其中 H 会自动选择。

```
Tactic Notation "asserts" ":" constr(T) :=
let H := fresh "TEMP" in asserts H : T.
```

cuts H: T 与 asserts H: T 相同，只是生成的两个子目标被互换：子目标 T 排在第二位。请注意，与 cut 不同，它会引入假设。

```
Tactic Notation "cuts" simple_intropattern(I)
cut (T); [ intros I | idtac ].
```

cuts: T 是 cuts H: T，其中 H 会自动选择。

```
Tactic Notation "cuts" ":" constr(T) :=
let H := fresh "TEMP" in cuts H: T.
```

cuts H1 .. HN: T 是 cuts [H1 H2 .. HN] T 的简写。

```
Tactic Notation "cuts" simple_intropattern(I1)
simple_intropattern(I2) ":" constr(T) :=
cuts [I1 I2]: T.
```

```
Tactic Notation "cuts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) ":" constr(T) :=
cuts [I1 [I2 I3]]: T.
```

```
Tactic Notation "cuts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) ":" constr(T) :=
cuts [I1 [I2 [I3 I4]]]: T.
Tactic Notation "cuts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) simple_intropattern(I5) ":" constr(T) :=
cuts [I1 [I2 [I3 [I4 I5]]]]: T.
Tactic Notation "cuts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) simple_intropattern(I5)
simple_intropattern(I6) ":" constr(T) :=
cuts [I1 [I2 [I3 [I4 [I5 I6]]]]]: T.
```

## 实例化与前向链式推理

实例化策略用于在某些参数上实例化引理 E（其类型为积）。E 的类型由蕴含和全称量化组成，例如 x, P x -> y z, Q x y z -> R z。

第一种可能性是按顺序提供参数：先 x，然后是 P x 的证明，然后是 y 等等。在这种模式下，称为“Args”，所有参数都必须提供。如果提供了通配符（写作 __），则会在参数位置引入一个存在性变量。

非常方便的是，可以给出引理应实例化的某些参数，并让策略自动找出下划线应插入的位置。下划线参数 __ 的解释如下：下划线表示我们想要跳过与下一个真实参数（real means not an underscore）具有相同类型的参数。如果下划线后面没有真实参数，则下划线用于第一个可能的参数。

一般语法是 tactic (>> E1 .. EN)，其中 tactic 是策略名称（可能带有一些参数），Ei 是参数。此外，某些策略接受语法 tactic E1 .. EN 作为 tactic (>> E1 .. EN) 的简写，适用于 N 最大为 5 的值。

最后，如果参数 EN 是三重下划线 ___，则相当于提供一组通配符，带有适当数量的通配符。这意味着引理的所有剩余参数都将被实例化。在这种情况下，结论中的定义不会展开。

```
(* Underlying implementation *)
Ltac app_assert t P cont :=
let H := fresh "TEMP" in
assert (H : P); [ | cont (t H); clear H ].
```

```
Ltac app_evar t A cont :=
let x := fresh "TEMP" in
evar (x:A);
let t' := constr:(t x) in
let t'' := (eval unfold x in t') in
subst x; cont t''.

Ltac app_arg t P v cont :=
let H := fresh "TEMP" in
assert (H : P); [ apply v | cont (t H); try clear H ].
```

```
Ltac build_app_alls t final :=
let rec go t :=
match type of t with
| ?P -> ?Q app_assert t P go
| _:?A, _ app_evar t A go
end in
go t.
```

```
Ltac boxerlist_next_type vs :=
match vs with
| nil constr:(ltac_wild)
| (boxer ltac_wild)::?vs' boxerlist_next_type vs'
| (boxer ltac_wilds)::_ constr:(ltac_wild)
| (@boxer ?? _)::_ constr:(T)
end.
```

```
(* Note: refuse to instantiate a dependent hypothesis with a proposition;
refuse to instantiate an argument of type Type with one that
does not have the type Type.
*)
```

```
Ltac build_app_hns t final :=
let rec go vs :=
match vs with
| nil first [ final t | fail 1 ]
| (boxer ltac_wilds)::_ first [ build_app_alls t final | fail 1 ]
| (boxer ?v)::?vs'
| let cont' t := go t' vs in
let cont' t' := go t' vs' in
let T := type of t in
let T := eval hnf in T in
match v with
| ltac_wild
first [ let U := boxerlist_next_type vs' in
match U with
| ltac_wild
match T with
| ?P -> ?Q first [ app_assert t P cont' | fail 3 ]
| _:?A, _ first [ app_evar t A cont' | fail 3 ]
end
|
match T with (* should test T for unifiability *)
| U -> ?Q first [ app_assert t U cont' | fail 3 ]
| _:U, _ first [ app_evar t U cont' | fail 3 ]
| ?P -> ?Q first [ app_assert t P cont | fail 3 ]
| _:?A, _ first [ app_evar t A cont | fail 3 ]
end
end
| fail 2 ]
| _
match T with
| ?P -> ?Q first [ app_arg t P v cont'
| app_assert t P cont
fail 3 ]
| _:Type, _
match type of v with
| Type first [ cont' (t v)
| app_evar t Type cont
fail 3 ]
| _ first [ app_evar t Type cont
| fail 3 ]
end
| _:?A,
let V := type of v in
match type of V with
| Prop first [ app_evar t A cont
| fail 3 ]
| _ first [ cont' (t v)
| app_evar t A cont
fail 3 ]
end
end
end
end
end
in
go t vs.
```

## 较新版本：支持类型类

```
Ltac app_typeclass t cont :=
let t' := constr:(t _) in
cont t'.
```

```
Ltac build_app_alls t final :=
let rec go t :=
match type of t with
| ?P -> ?Q app_assert t P go
| _:?A,
first [ app_evar t A go
| app_typeclass t go
| fail 3 ]
| _ final t
end in
go t.
```

```
Ltac build_app_hnts t vs final :=
let rec go vs :=
match vs with
| nil first [ final t | fail 1 ]
| (boxer ltac_wilds):: _ first [ build_app_alls t final | fail 1 ]
| (boxer ?v)::?vs'
let cont t' := go t' vs in
let cont' t' := go t' vs' in
let T := type of t in
let T := eval hnf in T in
match v with
```

