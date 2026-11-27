

对算术表达式（aexp）进行部分求值非常简单——它基本上与常量折叠（constant folding，fold_constants_aexp）相同，只是有时部分状态会告诉我们变量的当前值，我们可以将其替换为常量表达式。

```coq
Fixpoint pe_aexp (pe_st : pe_state) (a : aexp) : aexp :=
  match a with
  | ANum n => ANum n
  | AId i =>
      match pe_lookup pe_st i with ( * <----- NEW * )
      | Some n => ANum n
      | None => AId i
      end
  | APlus a1 a2 =>
      match (pe_aexp pe_st a1, pe_aexp pe_st a2) with
      | (ANum n1, ANum n2) => ANum (n1 + n2)
      | (a1', a2') => APlus a1' a2'
      end
  | AMinus a1 a2 =>
      match (pe_aexp pe_st a1, pe_aexp pe_st a2) with
      | (ANum n1, ANum n2) => ANum (n1 - n2)
      | (a1', a2') => AMinus a1' a2'
      end
  | AMult a1 a2 =>
      match (pe_aexp pe_st a1, pe_aexp pe_st a2) with
      | (ANum n1, ANum n2) => ANum (n1 * n2)
      | (a1', a2') => AMult a1' a2'
      end
  end.
```

这个部分求值器会折叠常量，但不应用加法的结合律。

```coq
Example test_pe_aexp1:
pe_aexp [(X,3)] (X + 1 + Y)%imp
== (4 + Y)%imp.
```

```coq
Example test_pe_aexp2:
pe_aexp [(Y,3)] (X + 1 + Y)%imp
== (X + 1 + 3)%imp.
```

那么，pe_aexp 在什么意义上是正确的？定义 pe_aexp 正确性如下是合理的：只要完整状态 st:state 与部分状态 pe_st:pe_state 一致（换句话说，pe_st 赋值的每个变量，st 都赋予相同的值），在 st 中对 a 求值和对 pe_aexp pe_st a 求值会得到相同的结果。这一说法确实成立。

```coq
Definition pe_consistent (st:state) (pe_st:pe_state) :=
  forall n, Some n = pe_lookup pe_st V -> st V = n.
```

```coq
Theorem pe_aexp_correct_weak:
  forall st pe_st a,
  pe_consistent st pe_st ->
  aeval st a = aeval st (pe_aexp pe_st a).
```

```coq
Proof. unfold pe_consistent. intros st pe_st H a.
induction a; simpl;
try reflexivity;
try (destruct (pe_aexp pe_st a1);
destruct (pe_aexp pe_st a2);
destruct IHa1; rewrite IHa2; reflexivity).
(* Compared to fold_constants_aexp_sound,
the only interesting case is AId *)
- (* AId *)
remember (pe_lookup pe_st x) as l. destruct l.
+ (* Some *) rewrite H with (n:=n) by apply Heql. reflexivity.
+ (* None *) reflexivity.
Qed.
```

不过，我们很快希望部分求值器能够删除赋值。例如，它会将

```
X ::= 3;; Y ::= X - Y;; X ::= 4
```

简化为仅

```
Y ::= 3 - Y;; X ::= 4
```

通过将对 X 的赋值推迟到最后来实现。为了完成这种简化，我们需要对

```
pe_aexp [(X,3)] (X - Y)
```

进行部分求值的结果等于 3 - Y 和 _不_ 原始表达式 X - Y。毕竟，将

```
X ::= 3;; Y ::= X - Y;; X ::= 4
```

转换为

```
Y ::= X - Y;; X ::= 4
```

不仅是低效，而且是不正确的。尽管输出表达式 3 - Y 和 X - Y 都满足我们刚刚证明的正确性标准。事实上，如果我们只是定义 pe_aexp pe_st a = a，那么定理 pe_aexp_correct_weak 就会平凡地成立。

相反，我们希望以更强的意义证明 pe_aexp 是正确的：部分求值生成的表达式（aeval st (pe_aexp pe_st a)）的求值不得依赖于完整状态 st 中已在部分状态 pe_st 中指定的那些部分。更精确地说，让我们定义一个函数 pe_override，它用 pe_st 的内容更新 st。换句话说，pe_override 在 st 之上执行 pe_st 中列出的赋值。

```coq
Fixpoint pe_update (st:state) (pe_st:pe_state) : state :=
match pe_st with
| [] => st
| (V,n)::pe_st => t_update (pe_update st pe_st) V n
end.
```

示例 test_pe_update：

```coq
pe_update (Y !-> 1) [(X,3); (Z,2)]
= (X !-> 3 ; Z !-> 2 ; Y !-> 1).
```

尽管 pe_update 操作的是表示 pe_state 的具体列表，但其行为完全由 pe_state 的 pe_lookup 解释定义。

```coq
Theorem pe_update_correct: st pe_st V0,
pe_update st pe_st V0 =
match pe_lookup pe_st V0 with
| Some n => n
| None => st V0
end.
Proof. intros. induction pe_st as [| [V n] pe_st]. reflexivity.
simpl in *. unfold t_update.
compare V0 V; auto. rewrite <- eqb_string_refl; auto. rewrite false_eqb_string; auto. Qed.
```

我们可以从两种方式将 pe_consistent 与 pe_update 联系起来。首先，用部分状态覆盖一个状态总是会得到一个与部分状态一致的状态。其次，如果一个状态已经与部分状态一致，那么用部分状态覆盖该状态会得到相同的状态。

```coq
Theorem pe_update_consistent: st pe_st,
pe_consistent (pe_update st pe_st) pe_st.
Proof. intros st pe_st V n H. rewrite pe_update_correct.
destruct (pe_lookup pe_st V); inversion H. reflexivity. Qed.
```

```coq
Theorem pe_consistent_update: st pe_st,
pe_consistent st pe_st -> V, st V = pe_update st pe_st V.
Proof. intros st pe_st H V. rewrite pe_update_correct.
remember (pe_lookup pe_st V) as l. destruct l; auto. Qed.
```

现在我们可以陈述并证明，pe_aexp 在更强的意义下是正确的，这将帮助我们定义部分求值器的其余部分。

直觉上，使用部分求值运行程序是一个两阶段过程。在第一个静态阶段，我们针对某个部分状态对给定程序进行部分求值，得到一个残余程序。在第二个动态阶段，我们针对状态的其余部分对残余程序求值。这个动态状态为在静态（部分）状态中未知的那些变量提供值。因此，残余程序应等同于将部分状态中列出的赋值前置到原始程序之前。

```coq
Theorem pe_aexp_correct: (pe_st:pe_state) (a:aexp) (st:state),
aeval (pe_update st pe_st) a = aeval st (pe_aexp pe_st a).
Proof.
intros pe_st a st.
induction a; simpl.
try reflexivity;
try (destruct (pe_aexp pe_st a1));
destruct (pe_aexp pe_st a2);
rewrite IHa1; rewrite IHa2; reflexivity).
(* Compared to fold_constants_aexp_sound, the only
interesting case is AId. *)
rewrite pe_update_correct. destruct (pe_lookup pe_st x);
```

## 布尔表达式

布尔表达式的部分求值是类似的。事实上，它完全类似于布尔表达式的常量折叠，因为我们的语言没有布尔变量。

```coq
Fixpoint pe_bexp (pe_st : pe_state) (b : bexp) : bexp :=
  match b with
  | BTrue => BTrue
  | BFalse => BFalse
  | BEq a1 a2 =>
    match (pe_aexp pe_st a1, pe_aexp pe_st a2) with
    | (ANum n1, ANum n2) => if n1 =? n2 then BTrue else BFalse
    | (a1', a2') => BEq a1' a2'
    end
  | BLe a1 a2 =>
    match (pe_aexp pe_st a1, pe_aexp pe_st a2) with
    | (ANum n1, ANum n2) => if n1 <=? n2 then BTrue else BFalse
    | (a1', a2') => BLe a1' a2'
    end
  | BNot b1 =>
    match (pe_bexp pe_st b1) with
    | BTrue => BFalse
    | BFalse => BTrue
    | b1' => BNot b1'
    end
  | BAnd b1 b2 =>
    match (pe_bexp pe_st b1, pe_bexp pe_st b2) with
    | (BTrue, BTrue) => BTrue
    | (BTrue, BFalse) => BFalse
    | (BFalse, BTrue) => BFalse
    | (BFalse, BFalse) => BFalse
    | (b1', b2') => BAnd b1' b2'
    end
  end.
```

```coq
Example test_pe_bexp1:
pe_bexp [(X,3)] (~(X <= 3))%imp
= false.
■
```

```coq
Example test_pe_bexp2: forall (b:bexp),
  b = ~((X <= (X + 1)))%imp ->
  pe_bexp [] b = b.
Proof. intros b H. rewrite H. reflexivity. Qed.
```

pe_bexp 的正确性与上面的 pe_aexp 的正确性类似。

```coq
Theorem pe_bexp_correct : (pe_st:pe_state) (b:bexp) (st:state),
beval (pe_update st pe_st) b = beval st (pe_bexp pe_st b).
Proof.
intros pe_st b st.
induction b; simpl;
try reflexivity.
try (remember (pe_aexp pe_st a1) as a1',
remember (pe_aexp pe_st a2) as a2';
assert (H1: aeval (pe_update st pe_st) a1 = aeval st a1');
assert (H2: aeval (pe_update st pe_st) a2 = aeval st a2');
try (subst; apply pe_aexp_correct);
destruct a1'; destruct a2'; rewrite H1; rewrite H2;
simpl; try destruct (n =? n0);
try destruct (n <? n0); reflexivity);
try (destruct (pe_bexp pe_st b); rewrite IHb; reflexivity);
try (destruct (pe_bexp pe_st b1));
destruct (pe_bexp pe_st b2);
rewrite IHb1; rewrite IHb2; reflexivity).
Qed.
```

## 命令的部分求值，无循环

命令的部分求值又如何呢？部分求值与全求值之间的类比继续存在：正如命令的全求值将初始状态转换为最终状态一样，命令的部分求值将初始部分状态转换为最终部分状态。区别在于，由于状态是部分的，命令的某些部分在静态阶段可能无法执行。因此，正如 pe_aexp 返回残余 aexp、pe_bexp 返回残余 bexp 一样，对命令进行部分求值会产生一个残余命令。

我们的部分求值器与全求值器的另一个相似之处在于，它并非对所有命令都会终止。构建一个对所有命令都会终止的部分求值器并不困难；困难的是构建一个既对所有命令都会终止，又能自动执行所需优化（例如循环展开）的部分求值器。通常，通过以不同的方式编写源程序，使静态信息与动态信息的分离更加明显，可以诱导部分求值器更频繁地终止并执行更多优化。这种诱导就是绑定时间改进的艺术。变量的绑定时间告诉我们其值何时已知——要么是“静态”，要么是“动态”。

无论如何，目前我们只能接受这样一个事实：我们的部分求值器不是从源命令和初始部分状态到残余命令和最终部分状态的全函数。为了建模这种非终止性，就像命令的全求值一样，我们使用一个归纳定义的关系。我们写

```
c_1 / st \\ c_1' / st'
```

