

to

```
test fls then tru else fls
```

通过将函数体中的参数 x 替换为 fls。

一般来说，我们需要能够将某个给定的项 s 替换为另一项 t 中某个变量 x 的出现。在非正式讨论中，这通常写作 [x:=s]t，并读作“在 t 中用 s 替换 x”。

以下是一些示例：

- [x:=tru] (test x then x else fls) 结果为 test tru then tru else fls
- [x:=tru] x 结果为 tru
- [x:=tru] (test x then x else y) 结果为 test tru then tru else y
- [x:=tru] y 结果为 y
- [x:=tru] fls 结果为 fls（空替换）
- [x:=tru] (\y:Bool. test y then x else fls) 结果为 \y:Bool. test y then tru else fls
- [x:=tru] (\y:Bool. x) 结果为 \y:Bool. tru
- [x:=tru] (\y:Bool. y) 结果为 \y:Bool. y
- [x:=tru] (\x:Bool. x) 结果为 \x:Bool. x

最后一个示例非常重要：在 \x:Bool. x 中用 tru 替换 x 并不会得到 \x:Bool. tru！原因在于，\x:Bool. x 函数体中的 x 被抽象绑定：它是一个新的局部名称，只是碰巧与某个全局名称 x 拼写相同。

以下是非正式定义...

```
[x:=s]x = s
[x:=s]y = y if x != y
[x:=s] (\x:T11. t12) = \x:T11. t12
[x:=s] (\y:T11. t12) = \y:T11. [x:=s]t12 if x != y
[x:=s] (t1 t2) = ([x:=s]t1) ([x:=s]t2)
[x:=s] tru = tru
[x:=s] fls = fls
[x:=s] (test t1 then t2 else t3) = test [x:=s]t1 then [x:=s]t2 else [x:=s]t3
```

... 以及正式定义：

```
Reserved Notation "'[' x ':=' s ']' t" (at level 20).
Fixpoint subst (x : string) (s : tm) (t : tm) : tm :=
  match t with
  | var x' => if eqb_string x x' then s else t
  | abs x' T t1 => if eqb_string x x' then t1 else ([x:=s] t1)
  | app t1 t2 => app ([x:=s] t1) ([x:=s] t2)
  | tru => tru
  | fls => fls
  | test t1 t2 t3 => test ([x:=s] t1) ([x:=s] t2) ([x:=s] t3)
  end
where "[[ x := s ]]" t := (subst x s t).
```

技术说明：如果考虑被替换项 s 本身可能包含自由变量的情况，定义替换会变得更加棘手。由于我们这里只关心在闭项（即像 \x:Bool. x 这样为其提及的所有变量都提供了绑定器的项）上定义步关系，因此可以回避这种额外复杂性，但在形式化更丰富的语言时必须处理它。

例如，使用上述替换定义，将开放项 s = \x:Bool. r（其中 r 是对某个全局资源的自由引用）替换为项 t = \r:Bool. z（其中 r 是绑定变量）中的变量 z，我们将得到 \r:Bool. \x:Bool. r，其中 s 中对 r 的自由引用被 t 开头处的绑定器“捕获”了。

这为什么不好？因为它违反了绑定变量的名称无关紧要的原则。例如，如果我们重命名 t 中的绑定变量，比如令 t' = \w:Bool. z，那么 [x:=s]t' 为 \w:Bool. \x:Bool. r，其行为与 [x:=s]t = \r:Bool. \x:Bool. r 不同。也就是说，重命名绑定变量会改变 t 在替换下的行为。

有关此问题的进一步讨论，参见例如 [Aydemir 2008]。

## 练习：3 星，标准 (substi_correct)

我们上面给出的定义使用 Coq 的 Fixpoint 设施将替换定义为一个函数。假设我们想将替换定义为一个归纳关系 substi。我们已经通过提供 Inductive 头部和一个构造函数开始了定义；你的任务是填写其余的构造函数，并证明你定义的关系与上面给出的函数一致。

```
Inductive substi (s : tm) (x : string) : tm -> tm -> Prop :=
  | s_var : substi s x (var x) s
  (* FILL IN HERE *)
.
```

提示：构造函数 substi。

定理 substi_correct：对所有 s x t t'，[x:=s]t = t' 蕴含 substi s x t t'。

## 归约

STLC 的小步归约关系现在遵循与我们之前见过的相同的模式。直观地说，要归约一个函数应用，我们首先归约其左侧（函数），直到它变成一个抽象；然后归约其右侧（参数），直到它也是一个值；最后，我们将参数替换为抽象体中的绑定变量。这最后一条规则，非正式地写作

```
(\x:T.t12) v2 --> [x:=v2]t12
```

传统上称为 β-归约。

```
   value v2
--------------------------------------- (ST_AppAbs)
(\x:T.t12) v2 --> [x:=v2]t12
```

```
   t1 --> t1'
----------------------- (ST_App1)
t1 t2 --> t1' t2
```

```
   value v1   v2 --> v2'
----------------------- (ST_App2)
v1 t2 --> v1 t2'
```

... 以及条件语句的常规规则：

```
--------------------------------------- (ST_TestTru)
(test tru then t1 else t2) --> t1
```

```
--------------------------------------- (ST_TestFls)
(test fls then t1 else t2) --> t2
```

```
   t1 --> t1'
------------------------------------------------- (ST_Test)
(test t1 then t2 else t3) --> (test t1' then t2 else t3)
```

正式定义：

```
Reserved Notation "t1 '-->' t2" (at level 40).
Inductive step : tm -> tm -> Prop :=
  | ST_AppAbs : x:T.t12 v2,
      value v2 ->
      (app (abs x T t12) v2) --> [x:=v2]t12
  | ST_App1 : t1 t1' t2,
      t1 --> t1' ->
      app t1 t2 --> app t1' t2
  | ST_App2 : v1 t2 t2',
      value v1 ->
      t2 --> t2' ->
      app v1 t2 --> app v1 t2'
  | ST_TestTru : t1 t2,
      (test tru t1 t2) --> t1
  | ST_TestFls : t1 t2,
      (test fls t1 t2) --> t2
  | ST_Test : t1 t1' t2 t3,
      t1 --> t1' ->
      (test t1 t2 t3) --> (test t1' t2 t3)
```

其中 "t1 '-->' t2" := (step t1 t2)。

提示：构造函数 step。

记法 multistep := (multi step)。

记法 "t1 '-->* t2" := (multistep t1 t2)（优先级 40）。

## 示例

### 示例：

```
(\x:Bool -> Bool. x) (\x:Bool. x) -->* \x:Bool. x
```

即，

```
idBB idB -->* idB
```

引理 step_example1：

```
(app idBB idB) -->* idB.
```

证明。

```
apply multi_step.
apply ST_AppAbs.
apply v_abs.
simpl.
apply multi_refl. Qed.
```

### 示例：

```
(\x:Bool -> Bool. x) ((\x:Bool -> Bool. x) (\x:Bool. x))
-->* \x:Bool. x
```

即，

```
(idBB (idBB idB)) -->* idB.
```

引理 step_example2：

```
(app idBB (app idBB idB)) -->* idB.
```

证明。

```
eapply multi_step.
apply ST_App2. auto.
apply ST_AppAbs. auto.
eapply multi_step.
apply ST_AppAbs. simpl. auto.
simpl. apply multi_refl. Qed.
```

### 示例：

```
(\x:Bool -> Bool. x)
((\x:Bool. test x then fls else tru) tru
tru
-->* fls
```

即，

```
(idBB notB) tru -->* fls.
```

引理 step_example3：

```
app (app idBB notB) tru -->* fls.
```

证明。

```
eapply multi_step.
apply ST_App1. apply ST_AppAbs. auto. simpl.
eapply multi_step.
apply ST_AppAbs. auto. simpl.
eapply multi_step.
apply ST_TestTru. apply multi_refl. Qed.
```

### 示例：

```
(\x:Bool -> Bool. x)
((\x:Bool. test x then fls else tru) tru
-->* fls
```

即，

```
idBB (notB tru) -->* fls.
```

（注意，这个术语实际上不能通过类型检查；即便如此，我们仍可以询问它如何归约。）

引理 step_example4：

```
app idBB (app notB tru) -->* fls.
```

证明。

```
eapply multi_step.
apply ST_App2. auto.
apply ST_AppAbs. auto. simpl.
eapply multi_step.
apply ST_App2. auto.
apply ST_TestTru.
eapply multi_step.
apply ST_AppAbs. auto. simpl.
apply multi_refl. Qed.
```

我们可以使用 Smallstep 章节中定义的 normalize 策略来简化这些证明。

引理 step_example1'：

```
app idBB idB -->* idB.
```

证明. normalize. Qed.

引理 step_example2'：

```
app idBB (app idBB idB) -->* idB.
```

证明. normalize. Qed.

引理 step_example3'：

```
app (app idBB notB) tru -->* fls.
```

证明. normalize. Qed.

引理 step_example4'：

```
app idBB (app notB tru) -->* fls.
```

证明. normalize. Qed.

## 练习：2 星，标准 (step_example5)

尝试同时使用和不使用 normalize 来完成此题。

引理 step_example5：

```
app (app idBBBB idBB) idB
-->* idB.
```

证明。

(* FILL IN HERE *) Admitted.

引理 step_example5_with_normalize：

```
app (app idBBBB idBB) idB
-->* idB.
```

证明。

(* FILL IN HERE *) Admitted.

## 类型

接下来我们考虑 STLC 的类型关系。

## 上下文

问题：术语 "x y" 的类型是什么？

答案：这取决于 x 和 y 的类型！

即，为了给术语赋予类型，我们需要知道应该对其自由变量的类型做出什么假设。

这引出了一个三元类型判断，非正式地写作 Gamma t |- T，其中 Gamma 是一个“类型上下文”——即从变量到其类型的映射。

遵循部分映射的常规记法，我们写 (x |-> T11, Gamma) 表示“将部分函数 Gamma 更新为将 x 映射到 T。”

```
Definition context := partial_map ty.
```

