

### 练习：3 星，标准，可选 (sub_inversion_arrow)

```
Lemma sub_inversion_arrow : U V1 V2,
subtype U (Arrow V1 V2) ->
forall U1 U2, U = Arrow U1 U2 -> subtype V1 U1 -> subtype U2 V2.
```

## 类型化

```
Definition context := partial_map ty.
```

```
Reserved Notation "Gamma '|- t 'in' T" (at level 40).
```

```
Inductive has_type : context -> tm -> ty -> Prop :=
  | T_Var : Gamma x T,
    Gamma x = Some T ->
    well_formed_ty T ->
    Gamma |- x \in T
  | T_Abs : Gamma x T11 T12 t12,
    well_formed_ty T11 ->
    update Gamma x T11 |- t12 \in T12 ->
    Gamma |- abs x T11 t12 \in Arrow T11 T12
  | T_App : T1 T2 Gamma t1 t2,
    Gamma |- t1 \in Arrow T1 T2 ->
    Gamma |- t2 \in T1 ->
    Gamma |- app t1 t2 \in T2
  | T_Proj : Gamma i t T Ti,
    Gamma |- t \in T ->
    Tlookup i T = Some Ti ->
    Gamma |- rproj i t \in Ti
  (* Subsumption *)
  | T_Sub : Gamma t S T,
    Gamma |- t \in S ->
    subtype S T ->
    Gamma |- t \in T
  (* Rules for record terms *)
  | T_RNil : Gamma,
    Gamma |- rnil \in RNil
  | R_Cons : Gamma i t T tr Tr,
    Gamma |- t \in T ->
    Gamma |- tr \in Tr ->
    record_ty Tr ->
    record_tm tr ->
    Gamma |- rcons i t tr \in RCons i T Tr
```

```
where "Gamma '|- t 'in' T" := (has_type Gamma t T).
```

```
Hint Constructors has_type.
```

### 类型化示例

```
Module Examples2.
Import Examples.
```

### 练习：1 星，标准 (typing_example_0)

```
Definition trcd_kj :=
  (rcons k (abs z A (var z))
    (rcons j (abs z B (var z))
      rnil)).
```

```
Example typing_example_0 :
  has_type empty
    (rcons k (abs z A (var z))
      (rcons j (abs z B (var z))
        rnil))
  trcd_kj.
(* empty
   (k=(\z:A.z), j=(\z:B.z)) : (k:A=>A, j:B=>B) *)
```

### 练习：2 星，标准 (typing_example_1)

```
Example typing_example_1 :
  has_type empty
    (app (abs x trcd_j (rproj (var x) j))
      (trcd_kj))
  (Arrow B B).
(* empty
   (\x:(k:A=>A,j:B=>B). x.j)
   (k=(\z:A.z), j=(\z:B.z))
   : B=>B *)
```

### 练习：2 星，标准，可选 (typing_example_2)

```
Example typing_example_2 :
  has_type empty
    (app (abs z (Arrow (Arrow C C) trcd_j)
      (rproj (app (var z)
        (abs x C (var x))))
      j))
    (abs z (Arrow (Arrow C C) trcd_kj))
  (Arrow B B).
(* empty
   (\z:(C=>C)=>{j:B=>B}. (z (\x:C.x)).j)
   (\z:C=>C. (k=(\z:A.z), j=(\z:B.z)))
   : B=>B *)
```

```
End Examples2.
```

## 类型化的性质

### 良构性

```
Lemma has_type_wf : Gamma t T,
has_type Gamma t T -> well_formed_ty T.
```

```
Lemma step_preserves_record_tm : tr tr',
record_tm tr ->
tr --> tr' ->
record_tm tr'.
```

### 字段查找

```
Lemma lookup_field_in_value : v T i Ti,
value v ->
has_type empty v T ->
Tlookup i T = Some Ti ->
forall vi, tlookup i v = Some vi -> has_type empty vi Ti.
```

### 进步性

### 练习：3 星，标准 (canonical_forms_of_arrow_types)

```
Lemma canonical_forms_of_arrow_types : Gamma s T1 T2,
has_type Gamma s (Arrow T1 T2) ->
value s ->
forall x S1 s2, s = abs x S1 s2.
```

```
Theorem progress : t T,
has_type empty t T ->
value t \/ exists t', t --> t'.
```

定理：对于任意项 t 和类型 T，如果 empty |- t : T，则 t 是一个值，或者存在某项 t' 使得 t --> t'。

证明：设 t 和 T 满足 empty |- t : T。我们对给定的类型化推导进行归纳。

- 如果类型化推导的最后一步是 T_Abs 或 T_RNil，则结论立即成立，因为抽象和 {} 始终是值。T_Var 的情况是空的，因为变量在空上下文中不能被类型化。

- 如果类型化推导的最后一步由 T_App 给出，则存在项 t1、t2 和类型 T1、T2，使得 t = t1 t2，T = T2，empty |- t1 : T1 -> T2 且 empty |- t2 : T1。

这些类型化推导的归纳假设得出：t1 是值或可以归约，且 t2 是值或可以归约。

- 假设存在某项 t1' 使得 t1 --> t1'。则由 ST_App1 得 t1 t2 --> t1' t2。

- 否则，t1 是一个值。

- 假设存在某项 t2' 使得 t2 --> t2'。由于 t1 是值，由规则 ST_App2 得 t1 t2 --> t1 t2'。

- 否则，t2 是一个值。根据引理 canonical_forms_of_arrow_types，存在某些 x、S1 和 s2 使得 t1 = \x:S1.s2。但由于 t2 是值，由 ST_AppAbs 得 (\x:S1.s2) t2 --> [x:=t2]s2。

- 如果推导的最后一步由 T_Proj 给出，则存在某项 tr、类型 Tr 和标签 i，使得 t = tr.i，empty |- tr : Tr，且 Tlookup i Tr = Some T。

根据归纳假设，tr 要么是值，要么可以归约。如果存在某项 tr' 使得 tr --> tr'，则由规则 ST_Proj1 得 tr.i --> tr'.i。

如果 tr 是值，则引理 lookup_field_in_value 得出存在某项 ti 使得 tlookup i tr = Some ti。由此，由规则 ST_ProjRcd 得 tr.i --> ti。

- 如果推导的最后一步由 T_Sub 给出，则存在类型 S 使得 S <: T 且 empty |- t : S。所需结果正是类型化子推导的归纳假设。

- 如果推导的最后一步由 T_RCons 给出，则存在某些项 t1、tr，类型 T1、Tr 和标签 t，使得 t = (i=t1, tr)，T = (i:T1, Tr)，record_ty tr，record_tm tr，empty |- t1 : T1 且 empty |- tr : Tr。

这些类型化推导的归纳假设得出：t1 是值或可以归约，且 tr 是值或可以归约。我们分别考虑每种情况：

- 假设存在某项 t1' 使得 t1 --> t1'。则由规则 ST_Rcd_Head 得 (i=t1, tr) --> (i=t1', tr)。

- 否则，t1 是一个值。

- 假设存在某项 tr' 使得 tr --> tr'。由于 t1 是值，由规则 ST_Rcd_Tail 得 {i=t1, tr} --> {i=t1, tr'}。

- 否则，tr 也是一个值。因此，{i=t1, tr} 是一个值，由 v_rcons 得出。

### 反演引理

```
Lemma typing_inversion_var : Gamma x T,
has_type Gamma (var x) T ->
forall S, Gamma x = Some S -> subtype S T.
```

```
Lemma typing_inversion_app : Gamma t1 t2 T2,
has_type Gamma (app t1 t2) T2 ->
forall T1, has_type Gamma t1 (Arrow T1 T2) -> has_type Gamma t2 T1.
```

```
Lemma typing_inversion_abs : Gamma x S1 t2 T,
has_type Gamma (abs x S1 t2) T ->
exists S2, subtype (Arrow S1 S2) T /\
has_type (update Gamma x S1) t2 S2.
```

```
Lemma typing_inversion_proj : Gamma i t1 Ti,
has_type Gamma (rproj t1 i) Ti ->
exists T Si, Tlookup i T = Some Si /\ subtype Si Ti /\ has_type Gamma t1 T.
```

```
Lemma typing_inversion_rcons : Gamma i ti tr T,
has_type Gamma (rcons i ti tr) T ->
exists Si Sr, subtype (RCons i Si Sr) T /\
has_type Gamma ti Si /\ record_tm tr /\ has_type Gamma tr Sr.
```

```
Lemma abs_arrow : x S1 s2 T1 T2,
has_type empty (abs x S1 s2) (Arrow T1 T2) ->
subtype T1 S1 ->
has_type (update empty x S1) s2 T2.
```

### 上下文不变性

```
Inductive appears_free_in : string -> tm -> Prop :=
  | afi_var : x,
    appears_free_in x (var x)
  | afi_appl : x t1 t2,
    appears_free_in x t1 -> appears_free_in x (app t1 t2)
  | afi_app2 : x t1 t2,
    appears_free_in x t2 -> appears_free_in x (app t1 t2)
  | afi_abs : x y T11 t12,
    y <> x ->
    appears_free_in x t12 ->
    appears_free_in x (abs y T11 t12)
  | afi_proj : x t i,
    appears_free_in x t ->
    appears_free_in x (rproj t i)
  | afi_rhead : x i t tr,
    appears_free_in x t ->
    appears_free_in x (rcons i t tr)
  | afi_rtail : x i t tr,
    appears_free_in x tr ->
    appears_free_in x (rcons i t tr).
```

```
Hint Constructors appears_free_in.
```

```
Lemma context_invariance : Gamma Gamma' t S,
  has_type Gamma t S ->
  forall x, appears_free_in x t -> Gamma x = Gamma' x ->
  has_type Gamma' t S.
```

```
Lemma free_in_context : x t T Gamma,
  appears_free_in x t ->
  has_type Gamma t T ->
  exists T', Gamma x = Some T'.
```

### 保存性

```
Lemma substitution_preserves_typing : Gamma X U v t S,
  has_type (update Gamma X U) t S ->
  has_type empty v U ->
  has_type Gamma ([X:=v]t) S.
```

```
Theorem preservation : t t' T,
  has_type empty t T ->
  t --> t' ->
  has_type empty t' T.
```

定理：如果 t、t' 是项，T 是类型，且 empty |- t : T 与 t --> t'，则 empty |- t' : T。

证明：设 t 和 T 满足 empty |- t : T。我们对该类型化推导的结构进行归纳，t' 保持一般性。T_Abs 和 T_RNil 的情况是空的，因为抽象和 {} 不会归约。T_Var 的情况也是空的，因为上下文为空。

- 如果推导的最后一步由 T_App 给出，则存在项 t1、t2 和类型 T1、T2，使得 t = t1 t2，T = T2，empty |- t1 : T1 -> T2 且 empty |- t2 : T1。

通过检查归约关系的定义，t1 t2 有三种归约方式。ST_App1 和 ST_App2 的情况直接由类型化子推导的归纳假设以及 T_App 的使用得出。

- 假设 t1 t2 通过 ST_AppAbs 归约。则存在某类型 S 和项 t12 使得 t1 = \x:S.t12，且 t' = [x:=t2]t12。

根据引理 abs_arrow，我们有 T1 <: S 且 x:S1 s2 : T2。随后，根据引理 substitution_preserves_typing，得到 empty [x:=t2]t12 : T2，如所期望。

- 如果推导的最后一步由 T_Proj 给出，则存在某项 tr、类型 Tr 和标签 i，使得 t = tr.i，empty |- tr : Tr，且 Tlookup i Tr = Some T。

该类型化推导的归纳假设告诉我们：对于任意项 tr'，如果 tr --> tr'，则 empty |- tr' : Tr。检查归约关系的定义可知，投影有两种归约方式。ST_Proj1 的情况直接由归纳假设得出。

相反，假设 tr.i 通过 ST_ProjRcd 归约。则 tr 是值，且存在某项 vi 使得 tlookup i tr = Some vi 并且 t' = vi。但根据引理 lookup_field_in_value，得到 empty |- vi : T，如所期望。

- 如果推导的最后一步由 T_Sub 给出，则存在类型 S 使得 S <: T 且 empty |- t : S。结果直接由类型化子推导的归纳假设以及 T_Sub 的应用得出。

- 如果推导的最后一步由 T_RCons 给出，则存在某些项 t1、tr，类型 T1、Tr 和标签 t，使得 t = (i=t1, tr)，T = (i:T1, Tr)，record_ty tr，record_tm tr，empty |- t1 : T1 且 empty |- tr : Tr。

根据归约关系的定义，t 必须通过 ST_Rcd_Head 或 ST_Rcd_Tail 归约。第一种情况下，结果由 t1 的类型化推导的归纳假设及 T_RCons 得出。第二种情况下，结果由 tr 的类型化推导的归纳假设、T_RCons 以及 step_preserves_record_tm 引理的使用得出。

