

当前目标中 T1 的出现。语法 rewrites <- E at K 和 rewrites E at K in H 也可用。

```
```
Tactic Notation "rewrites" constr(E) "at" constr(K) :=
  match type of E with ?T1 = ?T2 =>
    ltac_action_at K of T1 do (rewrites E) end.
Tactic Notation "rewrites" "<-" constr(E) "at" constr(K) :=
  match type of E with ?T1 = ?T2 =>
    ltac_action_at K of T2 do (rewrites <- E) end.
Tactic Notation "rewrites" constr(E) "at" constr(K) "in" hyp(H) :=
  match type of E with ?T1 = ?T2 =>
    ltac_action_at K of T1 in H do (rewrites E in H) end.
Tactic Notation "rewrites" "<-" constr(E) "at" constr(K) "in" hyp(H)
:= match type of E with ?T1 = ?T2 =>
    ltac_action_at K of T2 in H do (rewrites <- E in H) end.
```
```

## 替换

replaces E with F 与 replace E with F 相同，只是等式 E = F 会作为第一个子目标生成。语法 replaces E with F in H 也可用。注意，与 replace 相反，replaces 不会尝试通过假设来求解等式。注意：replaces E with F 类似于 asserts_rewrite (E = F)。

```
```
Tactic Notation "replaces" constr(E) "with" constr(F) :=
  let T := fresh "TEMP" in assert (T: E = F); [ | replace E with F;
    clear T ].
Tactic Notation "replaces" constr(E) "with" constr(F) "in" hyp(H) :=
  let T := fresh "TEMP" in assert (T: E = F); [ | replace E with F in
    H; clear T ].
```
```

replaces E at K with F 将当前目标中 E 的第 K 个出现替换为 F。语法 replaces E at K with F in H 也可用。

```
```
Tactic Notation "replaces" constr(E) "at" constr(K) "with" constr(F)
:= let T := fresh "TEMP" in assert (T: E = F); [ | rewrites T at K;
    clear T ].
Tactic Notation "replaces" constr(E) "at" constr(K) "with" constr(F)
  "in" hyp(H) :=
  let T := fresh "TEMP" in assert (T: E = F); [ | rewrites T at K in
    H; clear T ].
```
```

## 更改

changes 类似于 change，但它不会在执行任务时静默失败。（注意，changes 是使用 rewrite 实现的，这意味着与原始 change 策略相比，它可能会执行额外的 beta 归约。）

```
(* --TODO: support "changes (E1 = E2)" *)
```

```
Tactic Notation "changes" constr(E1) "with" constr(E2) "in" hyp(H) :=
  asserts_rewrite (E1 = E2) in H; [ reflexivity | ].
```

```
Tactic Notation "changes" constr(E1) "with" constr(E2) :=
  asserts_rewrite (E1 = E2); [ reflexivity | ].
```

```
Tactic Notation "changes" constr(E1) "with" constr(E2) "in" "*" :=
  asserts_rewrite (E1 = E2) in *; [ reflexivity | ].
```

### 重命名

renames X1 to Y1, ..., XN to YN 是一系列重命名操作的简写

rename X1 into Y1.

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) :=
  rename X1 into Y1.
```

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) ","
  ident (X2) "to" ident (Y2) :=
  renames X1 to Y1; renames X2 to Y2.
```

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) ","
  ident (X2) "to" ident (Y2) "," ident (X3) "to" ident (Y3) :=
  renames X1 to Y1; renames X2 to Y2, X3 to Y3.
```

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) ","
  ident (X2) "to" ident (Y2) "," ident (X3) "to" ident (Y3) ","
  ident (X4) "to" ident (Y4) :=
  renames X1 to Y1; renames X2 to Y2, X3 to Y3, X4 to Y4.
```

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) ","
  ident (X2) "to" ident (Y2) "," ident (X3) "to" ident (Y3) ","
  ident (X4) "to" ident (Y4) "," ident (X5) "to" ident (Y5) :=
  renames X1 to Y1; renames X2 to Y2, X3 to Y3, X4 to Y4, X5 to Y5.
```

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) ","
  ident (X2) "to" ident (Y2) "," ident (X3) "to" ident (Y3) ","
  ident (X4) "to" ident (Y4) "," ident (X5) "to" ident (Y5) ","
  ident (X6) "to" ident (Y6) :=
  renames X1 to Y1; renames X2 to Y2, X3 to Y3, X4 to Y4, X5 to Y5, X6
  to Y6.
```

### 展开

unfolds 展开目标中的头定义，即如果目标形式为 P x1 ... xN，则它会调用 unfold P。如果目标是一个等式，它会尝试展开左侧的头常量，否则尝试右侧。如果目标是一个积类型，它会先调用 intros。警告：此策略在 LibReflect 中被重写。

```
Ltac apply_to_head_of E cont :=
  let go E :=
    let P := get_head E in cont P in
    match E with
    | _ :: _ => intros; apply_to_head_of E cont
    | ?A = ?B => first [ go A | go B ]
    | ?A => go A
    end.
```

```
Ltac unfolds_base :=
  match goal with
  | ?G => apply_to_head_of G ltac:(fun P => unfold P)
  end.
```

```
Tactic Notation "unfolds" :=
  unfolds_base.
```

unfolds in H 展开假设 H 的头定义，即如果 H 的类型为 P x1 ... xN，则它会在 H 中调用 unfold P。

```
Ltac unfolds_in_base H :=
  match type of H with
  | ?G => apply_to_head_of G ltac:(fun P => unfold P in H)
  end.
```

```
Tactic Notation "unfolds" "in" hyp(H) :=
  unfolds_in_base H.
```

unfolds in H1,H2,...,HN 允许一次性在多个假设中展开头常量。

```
Tactic Notation "unfolds" "in" hyp(H1) hyp(H2) :=
  unfolds in H1; unfolds in H2.
Tactic Notation "unfolds" "in" hyp(H1) hyp(H2) hyp(H3) :=
  unfolds in H1; unfolds in H2; unfolds in H3.
Tactic Notation "unfolds" "in" hyp(H1) hyp(H2) hyp(H3) hyp(H4) :=
  unfolds in H1; unfolds in H2; unfolds in H3; unfolds in H4.
Tactic Notation "unfolds" "in" hyp(H1) hyp(H2) hyp(H3) hyp(H4)
hyp(H5) :=
  unfolds in H1; unfolds in H2; unfolds in H3; unfolds in H4; unfolds in H5.
```

unfolds P1,..,PN 是 unfold P1,..,PN in * 的快捷方式。

```
Tactic Notation "unfolds" constr(F1) :=
  unfold F1 in *.
Tactic Notation "unfolds" constr(F1) "," constr(F2) :=
  unfold F1,F2 in *.
Tactic Notation "unfolds" constr(F1) "," constr(F2)
"," constr(F3) :=
  unfold F1,F2,F3 in *.
Tactic Notation "unfolds" constr(F1) "," constr(F2)
"," constr(F3) "," constr(F4) :=
  unfold F1,F2,F3,F4 in *.
Tactic Notation "unfolds" constr(F1) "," constr(F2)
"," constr(F3) "," constr(F4) "," constr(F5) :=
  unfold F1,F2,F3,F4,F5 in *.
```

```
Tactic Notation "unfolds" constr(F_1) "," constr(F_2)
"," constr(F_3) "," constr(F_4) "," constr(F_5) "," constr(F_6) :=
  unfold F_1,F_2,F_3,F_4,F_5,F_6 in *.
Tactic Notation "unfolds" constr(F_1) "," constr(F_2)
"," constr(F_3) "," constr(F_4) "," constr(F_5)
"," constr(F_6) "," constr(F_7) :=
  unfold F_1,F_2,F_3,F_4,F_5,F_6,F_7 in *.
Tactic Notation "unfolds" constr(F_1) "," constr(F_2)
"," constr(F_3) "," constr(F_4) "," constr(F_5)
"," constr(F_6) "," constr(F_7) "," constr(F_8) :=
  unfold F_1,F_2,F_3,F_4,F_5,F_6,F_7,F_8 in *.
```

folds P_1,..,PN 是 fold P_1 in *; ..; fold PN in * 的快捷方式。

```
Tactic Notation "folds" constr(H) :=
  fold H in *.
Tactic Notation "folds" constr(H_1) "," constr(H_2) :=
  folds H_1; folds H_2.
Tactic Notation "folds" constr(H_1) "," constr(H_2) "," constr(H_3) :=
  folds H_1; folds H_2; folds H_3.
Tactic Notation "folds" constr(H_1) "," constr(H_2) "," constr(H_3)
"," constr(H_4) :=
  folds H_1; folds H_2; folds H_3; folds H_4.
Tactic Notation "folds" constr(H_1) "," constr(H_2) "," constr(H_3)
"," constr(H_4) "," constr(H_5) :=
  folds H_1; folds H_2; folds H_3; folds H_4; folds H_5.
```

## 简化

simpls 是 simpl in * 的快捷方式。

```
Tactic Notation "simpls" :=
  simpl in *.
```

simpls P_1,..,PN 是 simpl P_1 in *; ..; simpl PN in * 的快捷方式。

```
Tactic Notation "simpls" constr(F_1) :=
  simpl F_1 in *.
Tactic Notation "simpls" constr(F_1) "," constr(F_2) :=
  simpls F_1; simpls F_2.
Tactic Notation "simpls" constr(F_1) "," constr(F_2)
"," constr(F_3) :=
  simpls F_1; simpls F_2; simpls F_3.
Tactic Notation "simpls" constr(F_1) "," constr(F_2)
"," constr(F_3) "," constr(F_4) :=
  simpls F_1; simpls F_2; simpls F_3; simpls F_4.
```

unsimpl E 用 E 替换 X 的所有出现，其中 X 是策略 simpl 应用于 E 时会给出的结果。它对于撤销 simpl 过度简化的内容很有用。

```
Tactic Notation "unsimpl" constr(E) :=
  let F := (eval simpl in E) in change F with E.
```

unsimpl E in H 类似于 unsimpl E，但它在特定假设 H 内部应用。

```
Tactic Notation "unsimpl" constr(E) "in" hyp(H) :=
  let F := (eval simpl in E) in change F with E in H.
```

unsimpl E in * 在所有可能的地方应用 unsimpl E。unsimpls E 是其同义词。

```
Tactic Notation "unsimpl" constr(E) "in" "*" :=
  let F := (eval simpl in E) in change F with E in *.
Tactic Notation "unsimpls" constr(E) :=
  unsimpl E in *.
```

nosimpl' 保护 Coq 术语 t 免受某些形式的简化。有关此技巧的详细信息，请参阅 Gonthier 的工作。

```
Notation "nosimpl' t" := (match tt with tt _ t end)
  (at level 10).
```

## 归约

```
Tactic Notation "hnfs" := hnf in *.
```

## 代换

substs 与 subst 相同，只是当上下文中存在循环等式时它不会失败。

```
Tactic Notation "substs" :=
  repeat (match goal with H: ?x = ?y _ _
    first [ subst x | subst y ] end).
```

以下是 substs 的实现，它允许在证明上下文中给定位置之后的所有假设上调用 subst。

```
Ltac substs_below limit :=
  match goal with
  | H: ?T _ =>
    match T with
    | limit => idtac
    | ?x = ?y =>
      first [ subst x; substs_below limit
        | subst y; substs_below limit
        ]
    end.
```

substs below body E 对上下文中第一个主体为 E 的假设下方出现的所有等式应用 subst。如果上下文中没有这样的假设，则它等同于 subst。例如，如果 H 是一个假设，则 substs below H 将替换等式

