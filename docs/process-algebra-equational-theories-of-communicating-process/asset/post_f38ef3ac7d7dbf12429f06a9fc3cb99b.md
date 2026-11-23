
An equivalent, but from the viewpoint of manipulation by means of the axioms more convenient specification of the variable is the following, where the any-time-slice termination and the any-time-slice action prefixes are removed and all initial time passage is combined into one summand:

```
X_v = 1 + ![x := r].X_v + \sum_{w \in \{0, 1, 2\}} ?(x := w).X_w + \sigma.X_v.
```

The two protocol entities that play a role in the version of Fischer's protocol that is described in this section have similar behavior. The only difference is that they have different identities, 1 and 2 respectively. The delay period between setting the value of the shared variable and testing the shared variable for this same value, is taken to be one time unit, which is sufficient given the assumption that writing a value to the shared variable is instantaneous. Furthermore, once a protocol entity has entered its critical section, it can stay there for any amount of time. The recursive specifications for the protocol entities are as follows. Recursion variable \( A \) describes protocol entity 1 and recursion variable \( B \) describes protocol entity 2.

```
A = 1 + ?(x = 0).!(x := 1).\sigma.
( ?(x = 0).A
+ ?(x = 1).enterCS_1.leaveCS_1.!(x := 0).A
+ ?(x = 2).A
).
```

```
B = 1 + ?(x = 0).!(x := 2).\sigma.
( ?(x = 0).B
+ ?(x = 1).B
+ ?(x = 2).enterCS_2.leaveCS_2.!(x := 0).B
).
```

The whole system is given by the recursion variable \( FP \) with the following recursive specification:

```
FP = \delta_H(A || X_0 || B),
```

where for all \(\alpha \in \{x = i, x := i | i \in \{0, 1, 2\}\}\)

```
\gamma(!\alpha, ?\alpha) = \gamma(?\alpha, !\alpha) = ?\alpha
```

and \(\gamma\) is undefined otherwise, and where

```
H = \{\alpha, \overline{\alpha} | \alpha \in \{x = i, x := i | i \in \{0, 1, 2\}\}\}.
```

Using the axioms, a linear version of Fischer's protocol is obtained easily. First, linear versions of the protocol entities themselves are presented. The recursion variables \( A_i \) describe protocol entity 1 and the recursion variables \( B_i \) describe protocol entity 2. It can be proven that \((\text{TCP}^{\text{det}} + \text{RSP})(A, \gamma) \vdash A = A_0\) and \((\text{TCP}^{\text{det}} + \text{RSP})(A, \gamma) \vdash B = B_0\).

```
+   A_0 = 1 + ?(x=0).A_1 + \sigma.A_0
+   A_1 = !(x:=1).A_2
+   A_2 = \sigma.A_3
+   A_3 = ?(x=0).A_0 + ?(x=1).A_4 + ?(x=2).A_0
+   A_4 = \underline{enterCS_1}.A_5
+   A_5 = \underline{leaveCS_1}.A_6 + \sigma.A_5
+   A_6 = !(x:=0).A_0

+   B_0 = 1 + ?(x=0).B_1 + \sigma.B_0
+   B_1 = !(x:=2).B_2
+   B_2 = \sigma.B_3
+   B_3 = ?(x=0).B_0 + ?(x=1).B_0 + ?(x=2).B_4
+   B_4 = \underline{enterCS_2}.B_5
+   B_5 = \underline{leaveCS_2}.B_6 + \sigma.B_5
+   B_6 = !(x:=0).B_0
```

Linearizing process FP, which is derivably equal to \(\partial_H(A_0 \parallel X_0 \parallel B_0)\), results in the following 32 recursive equations. The recursion variable \(S_{ijk}\) corresponds to the process term \(\partial_H(A_i \parallel X_j \parallel B_k)\), which means that \(FP \equiv S_{000}\).

```
+   S_{000} = \partial_H(A_0 \parallel X_0 \parallel B_0)
+   = 1 + ?(x=0).\partial_H(A_1 \parallel X_0 \parallel B_0)
+   + ?(x=0).\partial_H(A_0 \parallel X_0 \parallel B_1) + \sigma.\partial_H(A_0 \parallel X_0 \parallel B_0)
+   = 1 + ?(x=0).S_{100} + ?(x=0).S_{001} + \sigma.S_{000}
+   S_{100} = \partial_H(A_1 \parallel X_0 \parallel B_0)
+   = ?(x:=1).\partial_H(A_2 \parallel X_1 \parallel B_0) + ?(x=0).\partial_H(A_1 \parallel X_0 \parallel B_1)
+   = ?(x:=1).S_{210} + ?(x=0).S_{101}
+   S_{001} = \partial_H(A_0 \parallel X_0 \parallel B_1)
+   = ?(x=0).\partial_H(A_1 \parallel X_0 \parallel B_1) + ?(x:=2).\partial_H(A_0 \parallel X_2 \parallel B_2)
+   = ?(x=0).S_{101} + ?(x:=2).S_{022}
+   S_{210} = \partial_H(A_2 \parallel X_1 \parallel B_0)
+   = \sigma.\partial_H(A_3 \parallel X_1 \parallel B_0)
+   = \sigma.S_{310}
+   S_{101} = \partial_H(A_1 \parallel X_0 \parallel B_1)
+   = ?(x:=1).\partial_H(A_2 \parallel X_1 \parallel B_1) + ?(x:=2).\partial_H(A_1 \parallel X_2 \parallel B_2)
+   = ?(x:=1).S_{211} + ?(x:=2).S_{122}
```

$S_{022} = \partial_H(A_0 \parallel X_2 \parallel B_2)$
$= \sigma.\partial_H(A_0 \parallel X_2 \parallel B_3)$
$= \sigma.S_{023}$

$S_{310} = \partial_H(A_3 \parallel X_1 \parallel B_0)$
$= ?(x = 1).\partial_H(A_4 \parallel X_1 \parallel B_0)$
$= ?(x = 1).S_{410}$

$S_{211} = \partial_H(A_2 \parallel X_1 \parallel B_1)$
$= ?(x := 2).\partial_H(A_2 \parallel X_2 \parallel B_2)$
$= ?(x := 2).S_{222}$

$S_{122} = \partial_H(A_1 \parallel X_2 \parallel B_2)$
$= ?(x := 1).\partial_H(A_2 \parallel X_1 \parallel B_2)$
$= ?(x := 1).S_{212}$

$S_{023} = \partial_H(A_0 \parallel X_2 \parallel B_3)$
$= ?(x = 2).\partial_H(A_0 \parallel X_2 \parallel B_4)$
$= ?(x = 2).S_{024}$

$S_{410} = \partial_H(A_4 \parallel X_1 \parallel B_0)$
$= enterCS_1.\partial_H(A_5 \parallel X_1 \parallel B_0)$
$= enterCS_1.S_{510}$

$S_{222} = \partial_H(A_2 \parallel X_2 \parallel B_2)$
$= \sigma.\partial_H(A_3 \parallel X_2 \parallel B_3)$
$= \sigma.S_{323}$

$S_{212} = \partial_H(A_2 \parallel X_1 \parallel B_2)$
$= \sigma.\partial_H(A_3 \parallel X_1 \parallel B_3)$
$= \sigma.S_{313}$

$S_{024} = \partial_H(A_0 \parallel X_2 \parallel B_4)$
$= enterCS_2.\partial_H(A_0 \parallel X_2 \parallel B_5)$
$= enterCS_2.S_{025}$

$S_{510} = \partial_H(A_5 \parallel X_1 \parallel B_0)$
$= leaveCS_1.\partial_H(A_6 \parallel X_1 \parallel B_0) + \sigma.\partial_H(A_5 \parallel X_1 \parallel B_0)$
$= leaveCS_1.S_{610} + \sigma.S_{510}$

$S_{323} = \partial_H(A_3 \parallel X_2 \parallel B_3)$
$= ?(x = 2).S_{023} + ?(x = 2).S_{524}$

$S_{313} = \partial_H(A_3 \parallel X_1 \parallel B_3)$
$= ?(x = 1).S_{313} + ?(x = 1).S_{510}$

$S_{025} = \partial_H(A_0 \parallel X_2 \parallel B_5) = leaveCS_2.S_{026} + \sigma.S_{025}$
$S_{610} = \partial_H(A_6 \parallel X_1 \parallel B_0) = ?(x:=0).S_{000}$
$S_{324} = \partial_H(A_3 \parallel X_2 \parallel B_4) = ?(x=2).S_{024} + enterCS_2.S_{325}$
$S_{413} = \partial_H(A_4 \parallel X_1 \parallel B_3) = enterCS_1.S_{513} + ?(x=1).S_{410}$
$S_{026} = \partial_H(A_0 \parallel X_2 \parallel B_0) = ?(x:=0).S_{000}$
$S_{325} = \partial_H(A_3 \parallel X_2 \parallel B_5) = ?(x=2).S_{025} + leaveCS_2.S_{326}$
$S_{513} = \partial_H(A_5 \parallel X_1 \parallel B_3) = leaveCS_1.S_{613} + ?(x=1).S_{510}$
$S_{326} = \partial_H(A_3 \parallel X_2 \parallel B_6) = ?(x=2).S_{026} + ?(x:=0).S_{500}$
$S_{613} = \partial_H(A_6 \parallel X_1 \parallel B_3) = ?(x:=0).S_{003} + ?(x=1).S_{610}$
$S_{300} = \partial_H(A_3 \parallel X_0 \parallel B_0) = ?(x=0).S_{000} + ?(x:=0).S_{501}$
$S_{003} = \partial_H(A_0 \parallel X_0 \parallel B_3) = ?(x=0).S_{000} + ?(x:=0).S_{500}$
$S_{301} = \partial_H(A_3 \parallel X_0 \parallel B_1) = ?(x=0).S_{000} + ?(x:=2).S_{322}$
$S_{103} = \partial_H(A_1 \parallel X_0 \parallel B_3) = ?(x:=1).S_{513} + ?(x:=0).S_{100}$
$S_{322} = \partial_H(A_3 \parallel X_2 \parallel B_2) = ?(x=0).S_{022}$
$S_{213} = \partial_H(A_2 \parallel X_1 \parallel B_3) = ?(x=1).S_{210}$

Figure 9.3 gives the timed transition system corresponding to the process term FP. The ? symbol is omitted from the labels. Also the enter and leave labels are simplified. Whenever a transition has a natural number n as a label, this means that there is a transition for every natural number. By careful inspection of the timed transition system, it can easily be established that indeed there is no possibility to enter a critical section in case the other critical section has already been entered and not yet left.

![](img/619ff34883e27f18a1edbc94b2635249_350_0.png)

Fig. 9.3. Timed transition system for Fischer's protocol.

## 9.9 Bibliographical remarks

This chapter finds its origin in (Baeten & Bergstra, 1996). Further development took place in (Baeten, 2003; Baeten & Middelburg, 2002; Baeten & Reniers, 2004; Baeten et al., 2005). Notation follows these references, except that this book uses single underlining instead of double underlining for relative-time theories.

The operational semantics as it is given in this chapter is based on (Baeten
