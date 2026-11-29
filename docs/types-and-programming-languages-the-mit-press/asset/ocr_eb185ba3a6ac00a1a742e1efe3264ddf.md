# New syntactic forms

```
t ::= ...
  | inl t           tagging (left)
  | inr t           tagging (right)
  | case t of inl x => t | inr x => t   case

v ::= ...
  | inl v           tagged value (left)
  | inr v           tagged value (right)

T ::= ...
  | T+T             sum type
```

```
t0 --> t0'
-----------------------------------
case t0 of inl x1 => t1 | inr x2 => t2
--> case t0' of inl x1 => t1 | inr x2 => t2
(E-CASE)
```

```
t1 --> t1'
------------------
inl t1 --> inl t1'
(E-INL)

t1 --> t1'
------------------
inr t1 --> inr t1'
(E-INR)
```

# New evaluation rules

```
t --> t'
```

```
case (inl v0) of inl x1 => t1 | inr x2 => t2
--------------------------------------------- (E-CASEINL)
--> [x1 |-> v0]t1

case (inr v0) of inl x1 => t1 | inr x2 => t2
--------------------------------------------- (E-CASEINR)
--> [x2 |-> v0]t2
```

# New typing rules

```
Gamma |- t1 : T1
------------------- (T-INL)
Gamma |- inl t1 : T1+T2

Gamma |- t1 : T2
------------------- (T-INR)
Gamma |- inr t1 : T1+T2

Gamma, x1:T1 |- t1 : T   Gamma, x2:T2 |- t2 : T
------------------------------------------------- (T-CASE)
Gamma |- case t0 of inl x1 => t1 | inr x2 => t2 : T
```

Figure 11-9: Sums

# 11.9 Sums

Many programs need to deal with *heterogeneous* collections of values. For example, a node in a binary tree can be either a leaf or an interior node with two children; similarly, a list cell can be either `nil` or a `cons` cell carrying a head and a tail, 3 a node of an abstract syntax tree in a compiler can represent a variable, an abstraction, an application, etc. The type-theoretic mechanism that supports this kind of programming is *variant types*.

Before introducing variants in full generality (in §11.110), let us consider the