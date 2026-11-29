
### 11.4.1 SOLUTION

The first part is easy; if we desugar ascription using the rule t as T = (Λx:T. x) t x then it is straightforward to check that both the typing and the evaluation rules for ascription can be derived directly from the rules for abstraction and application. If we change the evaluation rule for ascription to an eager version, then we need a more refined desugaring that delays evaluation of t until after the ascription has been thrown away. For example, we can use this one:

```
t as T def = (Λx:Unit→T. x unit) (Λy:Unit. t) where y is fresh.
```

Of course, the choice of Unit here is inessential: any type would do. The subtlety here is that this desugaring, though intuitively correct, does not give us exactly the properties of Theorem 11.3.1. The reason is that a desugared ascription takes two steps of evaluation to disappear, while the high-level rule E-Ascribe works in a single step. However, this should not surprise us: we can think of this desugaring as a simple form of compilation, and observe that the compiled forms of nearly every high-level construct require multiple steps of evaluation in the target language for each atomic reduction in the source language. What we should do, then, is weaken the requirements of 11.3.1 to demand only that each high-level evaluation step should be matched by some sequence of low-level steps:

```
if t —> t', then e* —>* e*.
```

A final subtlety is that the other direction—i.e., the fact that reductions of a desugared term can always be “mapped back” to reductions of the original term—requires a little care to state precisely, since the elimination of a desugared ascription takes two steps, and after the first step the low-level term does not correspond to the desugaring of either the original term with a high-level ascription or the term in which it has been eliminated. What is true, though, is that the first reduction of a desugared term can always be “completed” by taking it one more step to reach the desugaring of another high-level term. Formally, if e(t) —>* s, then s —>* e(t'), with t —> t'.

### 11.5.1 SOLUTION

Here is what you need to add:

```
let rec eval1 ctx t = match t with
  ...
  | TmLet(i, x, v1, t2) when isval ctx v1 ->
      tmSubstTop v1 t2
  | TmLet(i, x, t1, t2) ->
      let t1' = eval1 ctx t1 in
      TmLet(i, x, t1', t2)
  ...
```

### Pattern typing rules

|- x : T => x:T (P-VAR)
for each i |- p_i : T_i => Delta_i
|- {l_i=p_i}^{i in 1..n} : {k_j:T_j}^{j in 1..m} => Delta_1, ..., Delta_n (P-RCD)

### New typing rules

Gamma |- t1 : T1 |- p : T1 => Delta | Gamma, Delta |- t2 : T2
Gamma |- let p=t1 in t2 : T2 (T-LET)
Gamma |- t : T

### Figure A-1: Typed record patterns

```
let rec typeof ctx t =
  match t with
  ...
  | TmAbs(i, x, t1, t2) ->
      let tyT1 = typeof ctx t1 in
      let ctx' = addbinding ctx x (VarBind(tyT1)) in
      (typeof ctx' t2)
```

### 11.5.2 SOLUTION

This definition doesn't work very well. For one thing, it changes the order of evaluation: the rules E-LET and E-LT specify a call-by-value order, where t1 in let x=t1 in t2 must be reduced to a value before we are allowed to substitute it for x and begin working on t2. For another thing, although the validity of the typing rule T-LET is preserved by this translation--this follows directly from the substitution lemma (9.3.8)--the property of ill-typedness of terms is not preserved. For example, the ill-typed term

let x = unit(unit) in unit

is translated to the well-typed term unit: since x does not appear in the body unit, the ill-typed subterm unit(unit) simply disappears.

### 11.8.2 SOLUTION

One proposal for adding types to record patterns is summarized in Figure A-1. The typing rule for the generalized let construct, T-LET, refers to a separate "pattern typing" relation (viewed algorithmically) takes a pattern and a value as input and, if it succeeds, returns a context giving appropriate bindings for the variables in the pattern. T-LET adds this context to the current context Gamma during the typechecking of the body t2. (We assume throughout that the sets of variables bound by different fields of a record pattern are disjoint.)

Note that we can, if we like, refine the record pattern typing rule a little, allowing the pattern to mention fewer fields than will actually be provided by the value it will match:

{t_i}^{i \in I, n} \subseteq {k_j}^{j \in I, m}
\forall i \in I, n, \exists j \in I, m. t_i = k_j \text{ and } \vdash p_i : T_j \Rightarrow \Delta_i
\vdash \{r_i = p_i\}^{i \in I, n} \in \{k_j : T_j\}^{j \in I, m} \Rightarrow \Delta_1, ..., \Delta_n (P-RCD')

If we adopt this rule, we can eliminate the record projection form as a primitive construct, since it can now be treated as syntactic sugar:

t . l \stackrel{\text{def}}{=} \text{let } \{l=x\} = t \text{ in } x

Proving preservation for the extended system is almost the same as for the simply typed lambda-calculus. The only extension that we need is a lemma connecting the pattern typing relation with the run-time matching operation. If \(\sigma\) is a substitution and \(\Delta\) is a context with the same domain as \(\sigma\), then \(\Gamma \vdash \sigma = \Delta\) means that, for each \(x \in \text{dom}(\Delta)\), we have \(\Gamma \vdash \sigma(x) : \Delta(x)\).

LEMMA: If \(\Gamma \vdash t : T\) and \(\vdash p : T \Rightarrow \Delta\), then \(\text{match}(p, t) = \sigma\), with \(\Gamma \vdash \sigma = \Delta\).

The extra notations we've introduced require a slight generalization of the standard substitution lemma (9.3.8):

LEMMA: \(\Gamma, \Delta \vdash t : T\) and \(\Gamma \vdash \sigma = \Delta\), then \(\Gamma \vdash \sigma t : T\).

The preservation argument for the T-LET rule now follows the same pattern as before, using these lemmas for the T-LET case.

### 11.9.1 SOLUTION

Bool \stackrel{\text{def}}{=} Unit+Unit
true \stackrel{\text{def}}{=} inl unit
false \stackrel{\text{def}}{=} inr unit
if t0 then t1 else t2 \stackrel{\text{def}}{=} case t0 of inl x1 => t1 | inr x2 => t2 where x1 and x2 are fresh.

### 11.11.1 SOLUTION

```
equal =
fix
(Aeq:Nat->Nat->Bool.
\m:Nat. \n:Nat.
if iszero m then iszero n
else if iszero n then false
else eq (pred m) (pred n));
> equal : Nat -> Nat -> Bool
```

### 11.11.2 SOLUTION

```
plus = fix (\p:Nat->Nat->Nat.
          \m:Nat. \n:Nat.
          if iszero m then n else succ (p (pred m) n));
```

```
> plus : Nat -> Nat -> Nat
```

```
times = fix (\t:Nat->Nat->Nat.
          \m:Nat. \n:Nat.
          if iszero m then 0 else plus n (t (pred m) n));
```

```
> times : Nat -> Nat -> Nat
```

```
factorial = fix (\f:Nat->Nat.
          \m:Nat.
          if iszero m then 1 else times m (f (pred m)));
```

```
> factorial : Nat -> Nat
```

```
factorial 5;
```

```
> 120 : Nat
```

```
letrec plus : Nat-->Nat-->Nat =
\m:Nat. \n:Nat.
if iszero m then n else succ (plus (pred m) n) in
```

```
letrec times : Nat-->Nat-->Nat =
\m:Nat. \n:Nat.
if iszero m then 0 else plus n (times (pred m) n) in
```

```
letrec factorial : Nat-->Nat =
\m:Nat. if iszero m then 1 else times m (factorial (pred m)) in
```

```
factorial 5;
```

```
> 120 : Nat
```

### 11.12.1 SOLUTION

Surprise! Actually, the progress theorem does not hold. For example, the expression head[T] nil[T] is stuck—no evaluation rule applies to it, but it is not a value. In a full-blown programming language, this situation would be handled by making head[T] nil[T] raise an exception rather than getting stuck: we consider exceptions in Chapter 14.

### 11.12.2 SOLUTION

Not quite all: if we erase the annotation on nil, then we lose the Uniqueness of Types theorem. Operationally, when the typechecker sees a nil it knows it has to assign it the type List T for some T, but it does not know how to choose T without some form of guessing. Of course, more sophisticated typing algorithms such as the one used by the OCaml compiler do precisely this sort of guessing. We will return to this point in Chapter 22.

### 12.1.1 SOLUTION

In the case for applications. Suppose we are trying to show that t1 t2 is normalizing. We know by the induction hypothesis that both t1 and t2 are normalizing; let v1 and v2 be their normal forms. By the inversion lemma for the typing relation (9.3.1), we know that v1 has type T11→T12 for some T11 and T12. So, by the canonical forms lemma (9.3.4), v1 must have the form λx:T11. t12. But reducing t1 t2 to (λx:T11. t12) v2 does not give us a normal form, since the E-APPARBS rule now applies, yielding [x → v2]t12, so to finish the proof we must argue that this term is normalizable. But here we get stuck, since this term may, in general, be bigger than the original term t1 t2 (because the substitution can make as many copies of v2 as there are occurrences of x in t12).

### 12.1.7 SOLUTION

Definition 12.1.2 is extended with two additional clauses:

- RBool(t) iff t halts.
- RT1×T2(t) iff t halts, RT1(t . 1), and RT2(t . 2).

The proof of Lemma 12.1.4 is extended with one additional case:

- Suppose that T = T1 × T2 for some T1 and T2. For the "only if" direction (⇒) we suppose that R(t) and we must show R(t′), where t → t′. We know that RT1(t . 1) and RT2(t . 2) from the definition of RT1×T2. But the evaluation rules E-PROJ1 and E-PROJ2 tell us that t . 1 → t′ . 1 and t . 2 → t′ . 2, so, by the induction hypothesis, RT1(t′ . 1) and RT2(t′ . 2). From these, the definition of RT1×T2 yields RT1×T2(t′). The "if" direction is similar.

Finally, we need to add some cases (one for each new typing rule) to the proof of Lemma 12.1.5:

```
Case T-If: t = if t1 then t2 else t3 Γ ⊢ t1 : Bool Γ ⊢ t2 : T Γ ⊢ t3 : T Γ ⊢ t : T where Γ = x1 : T1, ..., xn : Tn
```

Let σ = [x1 → v1] ... [xn → vn]. By the induction hypothesis, we have RBool(σt1), RT(σt2), and RT(σt3). By Lemma 12.1.3, σt1, σt2, and σt3 are all normalizing; let us write v1, v2, and v3 for their values. Lemma 12.1.4 gives us RBool(v1), RT(v2), and RT(v3). Also, σt itself is clearly normalizing.

We now continue by induction on T.

- If T = A or T = Bool, then RT(σt) follows immediately from the fact that σt is normalizing.
