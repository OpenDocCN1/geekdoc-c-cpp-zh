**Syntax**
t ::=
x variable
\(\lambda\)X:T. t abstraction
t t application
v ::=
\(\lambda\)X:T. t abstraction value
T ::=
X type variable
\(\lambda\)X:K. T operator abstraction
T T operator application
T -> T type of functions
\(\Gamma\) ::= 
\(\varnothing\) empty context
\(\Gamma\), x:T term variable binding
\(\Gamma\), X::K type variable binding
K ::=
* kind of proper types
K => K kind of operators

**Kinding**
\(\Gamma \vdash T\) :: K
X::K \in \(\Gamma\)
---------------- (K-TVAR)
\(\Gamma \vdash X\) :: K

\(\Gamma\), X::K1 \vdash T2 :: K2
-------------------------------- (K-ABS)
\(\Gamma \vdash \lambda\) X:K1. T2 :: K1 => K2

\(\Gamma \vdash T1\) :: K11 => K12   \(\Gamma \vdash T2\) :: K11
------------------------------------------------ (K-APP)
\(\Gamma \vdash T1 T2\) :: K12

\(\Gamma \vdash T1\) :: *   \(\Gamma \vdash T2\) :: *
------------------------------------------ (K-ARROW)
\(\Gamma \vdash T1 -> T2\) :: *

**Evaluation**
t -> t'
t1 -> t1'
---------------- (E-APP1)
t1 t2 -> t1' t2

t2 -> t2'
---------------- (E-APP2)
v1 t2 -> v1 t2'

(\(\lambda\)X:T11. t12) v2 -> [X -> v2]t12 (E-APPABS)

**Type equivalence**
S = T
T = T
------- (Q-REFL)

T = S
------- (Q-SYMM)
S = T

S = U   U = T
---------------- (Q-TRANS)
S = T

S1 = T1   S2 = T2
------------------- (Q-ARROW)
S1 -> S2 = T1 -> T2

S2 = T2
------------------- (Q-ABS)
\(\lambda\)X:K1. S2 = \(\lambda\)X:K1. T2

S1 = T1   S2 = T2
------------------- (Q-APP)
S1 S2 = T1 T2

(\(\lambda\)X::K11. T12) T2 = [X -> T2]T12 (Q-APPABS)

Figure 29-1: Type operators and kinding (\(\lambda_\omega\))