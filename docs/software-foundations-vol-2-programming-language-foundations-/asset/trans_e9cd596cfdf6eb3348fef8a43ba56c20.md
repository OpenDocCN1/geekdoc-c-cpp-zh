

introv I1; introv I2 I3 I4.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5) :=
introv I1; introv I2 I3 I4 I5.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5)
simple_intropattern(I6) :=
introv I1; introv I2 I3 I4 I5 I6.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5)
simple_intropattern(I6) simple_intropattern(I7) :=
introv I1; introv I2 I3 I4 I5 I6 I7.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5)
simple_intropattern(I6)
simple_intropattern(I7) simple_intropattern(I8) :=
introv I1; introv I2 I3 I4 I5 I6 I7 I8.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5)
simple_intropattern(I6) simple_intropattern(I7)
simple_intropattern(I8)
simple_intropattern(I9) :=
introv I1; introv I2 I3 I4 I5 I6 I7 I8 I9.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5)
simple_intropattern(I6) simple_intropattern(I7)
simple_intropattern(I8)
simple_intropattern(I9) simple_intropattern(I10) :=
introv I1; introv I2 I3 I4 I5 I6 I7 I8 I9 I10.

intros_all 会尽可能地重复执行 intro。与 intros 不同，它在过程中会展开任何定义。回顾一下，它还会展开否定的定义，因此对形如 x, P x -> ~Q 的目标应用 intros_all 会引入 x 和 P x 以及 Q，并在目标中留下 False。

Tactic Notation "intros_all" :=
repeat intro.

intros_hnf 引入一个假设并将其设为头范式

Tactic Notation "intro_hnf" :=
intro; match goal with H: _ _ hnf in H end.

## 使用  和 ==>> 进行引入

(* I_1 .. IN 与 intros I_1 .. IN 相同 *)

Ltac ltac_intros_post := idtac.

Tactic Notation " " :=
intros I_1.
Tactic Notation " " simple_intropattern (I_1) :=
intros I_1.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
:=
intros I_1 I_2.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) :=
intros I_1 I_2 I_3.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4) :=
intros I_1 I_2 I_3 I_4.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5) :=
intros I_1 I_2 I_3 I_4 I_5.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5)
simple_intropattern (I_6) :=
intros I_1 I_2 I_3 I_4 I_5 I_6.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5)
simple_intropattern (I_6) simple_intropattern (I_7) :=
intros I_1 I_2 I_3 I_4 I_5 I_6 I_7.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5)
simple_intropattern (I_6) simple_intropattern (I_7)
simple_intropattern (I_8) :=
intros I1 I2 I3 I4 I5 I6 I7 I8.
Tactic Notation " " simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8)
simple_intropattern (I9) :=
intros I1 I2 I3 I4 I5 I6 I7 I8 I9.
Tactic Notation " " simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8)
simple_intropattern (I9) simple_intropattern (I10) :=
intros I1 I2 I3 I4 I5 I6 I7 I8 I9 I10.

(* ==> 首先引入所有非依赖变量，
然后表现得像 intros。如果没有可见的头量词，它使用 hnf 展开目标的头。

备注：Inhab 的实例被视为非依赖并自动引入。 *)

(* 注意：此策略后来被重新定义以支持 Inhab *)

Ltac intro_nondeps_aux_special_intro G :=
fail.

Ltac intro_nondeps_aux is_already_hnf :=
match goal with
| (?P -> ?Q) idtac
| ?G _ _ intro_nondeps_aux_special_intro G;
intro; intro_nondeps_aux true
| ( _,_) intros ?; intro_nondeps_aux true
| _
match is_already_hnf with
| true idtac
| false hnf; intro_nondeps_aux true
end
end.

Ltac intro_nondeps tt := intro_nondeps_aux false.

Tactic Notation "=>" :=
intro_nondeps tt.
Tactic Notation "=>" simple_intropattern (I1) :=
=>; intros I1.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
:=
=>; intros I1 I2.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) :=
=>; intros I1 I2 I3.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4) :=
=>; intros I1 I2 I3 I4.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5) :=
=>; intros I1 I2 I3 I4 I5.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) :=
=>; intros I1 I2 I3 I4 I5 I6.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7) :=
=>; intros I1 I2 I3 I4 I5 I6 I7.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8) :=
=>; intros I1 I2 I3 I4 I5 I6 I7 I8.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8)
simple_intropattern (I9) :=
=>; intros I1 I2 I3 I4 I5 I6 I7 I8 I9.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8)
simple_intropattern (I9) simple_intropattern (I10) :=
=>; intros I1 I2 I3 I4 I5 I6 I7 I8 I9 I10.

(* ------------------------- ------- *)

## 泛化

gen X1 .. XN 是对变量 XN...X1 依次调用 generalize dependent 的简写。请注意，变量按逆序泛化，遵循 generalize 策略的约定：这意味着 X1 将是生成目标中的第一个量化变量。

Tactic Notation "gen" ident (X1) :=
  generalize dependent X1.

Tactic Notation "gen" ident (X1) ident (X2) :=
  gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) :=
  gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4) :=
  gen X4; gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) :=
  gen X5; gen X4; gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) ident (X6) :=
  gen X6; gen X5; gen X4; gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) ident (X6) ident (X7) :=
  gen X7; gen X6; gen X5; gen X4; gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) ident (X6) ident (X7) ident (X8) :=
  gen X8; gen X7; gen X6; gen X5; gen X4; gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) ident (X6) ident (X7) ident (X8) ident (X9) :=
  gen X9; gen X8; gen X7; gen X6; gen X5; gen X4; gen X3; gen
X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) ident (X6) ident (X7) ident (X8) ident (X9) ident (X10) :=
  gen X10; gen X9; gen X8; gen X7; gen X6; gen X5; gen X4; gen X3; gen
X2; gen X1.

generalizes X 是调用 generalize X; clear X 的简写。它比策略 gen X 弱，因为它不支持依赖。它主要用于编写策略。

Tactic Notation "generalizes" hyp (X) :=
  generalize X; clear X.

Tactic Notation "generalizes" hyp (X1) hyp (X2) :=
  generalizes X1; generalizes X2.

Tactic Notation "generalizes" hyp (X1) hyp (X2) hyp (X3) :=
  generalizes X1 X2; generalizes X3.

Tactic Notation "generalizes" hyp (X1) hyp (X2) hyp (X3) hyp (X4) :=
  generalizes X1 X2 X3; generalizes X4.

