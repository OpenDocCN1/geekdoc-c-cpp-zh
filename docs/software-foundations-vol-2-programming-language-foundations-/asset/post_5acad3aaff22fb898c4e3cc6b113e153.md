
a fixed point of function f is an input x such that f(x) = x. Here, a fixed point of a function F of type (Nat -> Nat) -> (Nat -> Nat) is a function f of type Nat -> Nat such that F f behaves the same as f.)

### Syntax:

```
t ::
  | ...
  | fix t             fixed-point operator
```

### Reduction:

```
  t1 --> t1'
------------------- (ST_Fix1)
fix t1 --> fix t1'

--------------------------------- (ST_FixAbs)
fix (\x:T1.t2) --> [x:=fix (\x:T1.t2)] t2
```

### Typing:

```
  Gamma   t1   T1 -> T1
------------------------- (T_Fix)
  Gamma   fix t1   T1
```

Let's see how ST_FixAbs works by reducing fact 3 = fix F 3, where F = (\f. \x. test x=0 then 1 else x * (f (pred x))) (type annotations are omitted for brevity).

```
fix F 3
=> ST_FixAbs + ST_App1
   (\x. test x=0 then 1 else x * (fix F (pred x))) 3
=> ST_AppAbs
   test 3=0 then 1 else 3 * (fix F (pred 3))
=> ST_Test0_Nonzero
   3 * (fix F (pred 3))
=> ST_FixAbs + ST_Mult2
   3 * ((\x. test x=0 then 1 else x * (fix F (pred x))) (pred 3))
=> ST_PredNat + ST_Mult2 + ST_App2
   3 * ((\x. test x=0 then 1 else x * (fix F (pred x))) 2)
=> ST_AppAbs + ST_Mult2
   3 * (test 2=0 then 1 else 2 * (fix F (pred 2)))
=> ST_Test0_Nonzero + ST_Mult2
   3 * (2 * (fix F (pred 2)))
=> ST_FixAbs + 2 x ST_Mult2
   3 * (2 * ((\x. test x=0 then 1 else x * (fix F (pred x))) (pred 2)))
=> ST_PredNat + 2 x ST_Mult2 + ST_App2
   3 * (2 * ((\x. test x=0 then 1 else x * (fix F (pred x))) 1))
=> ST_AppAbs + 2 x ST_Mult2
   3 * (2 * (test 1=0 then 1 else 1 * (fix F (pred 1))))
=> ST_Test0_Nonzero + 2 x ST_Mult2
3 * (2 * (1 * (fix F (pred 1)))))
~~> ST_FixAbs + 3 x ST_Mult2
3 * (2 * (1 * (\x. test x=0 then 1 else x * (fix F (pred x))) (pred 1))))
~~> ST_PredNat + 3 x ST_Mult2 + ST_App2
3 * (2 * (1 * (\x. test x=0 then 1 else x * (fix F (pred x))) 0)))
~~> ST_AppAbs + 3 x ST_Mult2
3 * (2 * (1 * (test 0=0 then 1 else 0 * (fix F (pred 0)))))
~~> ST_Test0Zero + 3 x ST_Mult2
3 * (2 * (1 * 1))
~~> ST_MultNats + 2 x ST_Mult2
3 * (2 * 1)
~~> ST_MultNats + ST_Mult2
3 * 2
~~> ST_MultNats
6
```

One important point to note is that, unlike Fixpoint definitions in Coq, there is nothing to prevent functions defined using fix from diverging.

### Exercise: 1 star, standard, optional (halve_fix)

Translate this informal recursive definition into one using fix:

```
halve =
\x:Nat.
  test x=0 then 0
  else test (pred x)=0 then 0
  else 1 + (halve (pred (pred x)))
(* FILL IN HERE *)
```

### Exercise: 1 star, standard, optional (fact_steps)

Write down the sequence of steps that the term `fact 1` goes through to reduce to a normal form (assuming the usual reduction rules for arithmetic operations).

```
(* FILL IN HERE *)
```

The ability to form the fixed point of a function of type `T->T` for any `T` has some surprising consequences. In particular, it implies that *every* type is inhabited by some term. To see this, observe that, for every type `T`, we can define the term

```
fix (\x:T.x)
```

By `T_Fix` and `T_Abs`, this term has type `T`. By `ST_FixAbs` it reduces to itself, over and over again. Thus it is a diverging element of T.

More usefully, here's an example using fix to define a two-argument recursive function:

```
equal =
  fix
    (\eq:Nat->Nat->Bool.
      \m:Nat. \n:Nat.
        test m=0 then iszero n
        else test n=0 then fls
        else eq (pred m) (pred n))
```

And finally, here is an example where fix is used to define a pair of recursive functions (illustrating the fact that the type T₁ in the rule T_Fix need not be a function type):

```
evenodd =
  fix
    (\eo: (Nat->Bool * Nat->Bool).
      let e = \n:Nat. test n=0 then tru else eo.snd (pred n) in
      let o = \n:Nat. test n=0 then fls else eo.fst (pred n) in
      (e, o))
even = evenodd.fst
odd = evenodd.snd
```

## Records

As a final example of a basic extension of the STLC, let's look briefly at how to define records and their types. Intuitively, records can be obtained from pairs by two straightforward generalizations: they are n-ary (rather than just binary) and their fields are accessed by label (rather than position).

Syntax:

```
t ::=             Terms
  | ...
  | {i1=t1, ..., in=tn}   record
  | t.i           projection

v ::=             Values
  | ...
  | {i1=v1, ..., in=vn}   record value

T ::=             Types
  | ...
  | {i1:T1, ..., in:Tn}   record type
```

The generalization from products should be pretty obvious. But it's worth noticing the ways in which what we've actually written is even more informal than the informal syntax we've used in previous sections and chapters: we've used "..." in several places to mean "any number of these," and we've omitted explicit mention of the usual side condition that the labels of a record should not contain any repetitions.

### Reduction:

```
ti --> ti'
--------------------------------------- (ST_Rcd)
{i1=v1, ..., im=vm, in=ti , ...}
--> {i1=v1, ..., im=vm, in=ti', ... }
```

```
t1 --> t1'
------------------- (ST_Proj1)
t1.i --> t1'.i
```

```
({..., i=vi, ...}).i --> vi   (ST_ProjRcd)
```

Again, these rules are a bit informal. For example, the first rule is intended to be read "if ti is the leftmost field that is not a value and if ti steps to ti', then the whole record steps..." In the last rule, the intention is that there should be only one field called i, and that all the other fields must contain values.

### The typing rules are also simple:

```
Gamma   t1   T1   ...   Gamma   tn   Tn
--------------------------------------- (T_Rcd)
Gamma   {i1=t1, ..., in=tn}   {i1:T1, ..., in:Tn}

Gamma   t   {..., i:Ti, ...}
--------------------------- (T_Proj)
Gamma   t.i   Ti
```

There are several ways to approach formalizing the above definitions.

- We can directly formalize the syntactic forms and inference rules, staying as close as possible to the form we've given them above. This is conceptually straightforward, and it's probably what we'd want to do if we were building a real compiler (in particular, it will allow us to print error messages in the form that programmers will find easy to understand). But the formal versions of the rules will not be very pretty or easy to work with, because all the ... s above will have to be replaced with explicit quantifications or comprehensions. For this reason, records are not included in the extended exercise at the end of this chapter. (It is still useful to discuss them informally here because they will help motivate the addition of subtyping to the type system when we get to the Sub chapter.)

- Alternatively, we could look for a smoother way of presenting records — for example, a binary presentation with one constructor for the empty record and another constructor for adding a single field to an existing record, instead of a single monolithic constructor that builds a whole record at once. This is the right way to go if we are primarily interested in studying the metatheory of the calculi with records, since it leads to clean and elegant definitions and proofs. Chapter Records shows how this can be done.

Finally, if we like, we can avoid formalizing records altogether, by stipulating that record notations are just informal shorthands for more complex expressions involving pairs and product types. We sketch this approach in the next section.

### Encoding Records (Optional)

Let's see how records can be encoded using just pairs and `unit`. (This clever encoding, as well as the observation that it can also extend to systems with subtyping, is due to Luca Cardelli.)

First, observe that we can encode arbitrary-size *tuples* using nested pairs and the `unit` value. To avoid overloading the pair notation `(t1, t2)`, we'll use curly braces without labels to write down tuples, so `()` is the empty tuple, `(5)` is a singleton tuple, `(5, 6)` is a 2-tuple (morally the same as a pair), `(5, 6, 7)` is a triple, etc.

```
{ } ---> unit (t1, t2, ..., tn) ---> (t1, rest) where (t2, ..., tn) ---> trest
```

Similarly, we can encode tuple types using nested product types:

```
{ } ---> Unit (T1, T2, ..., Tn) ---> T1 * TRest where (T2, ..., Tn) ---> TRest
```

The operation of projecting a field from a tuple can be encoded using a sequence of second projections followed by a first projection:

```
t.0 ---> t.fst t.(n+1) ---> (t.snd).n
```

Next, suppose that there is some total ordering on record labels, so that we can associate each label with a unique natural number. This number is called the *position* of the label. For example, we might assign positions like this:

| LABEL | POSITION |
|-------|----------|
| a | 0 |
| b | 1 |
| c | 2 |
| ... | ... |
| bar | 1395 |
| ... | ... |
| foo | 4460 |
| ... | ... |

We use these positions to encode record values as tuples (i.e., as nested pairs) by sorting the fields according to their positions. For example:

```
{a=5,b=6} ---> (5, 6) {a=5,c=7} ---> (5,unit,7) {c=7,a=5} ---> {5,unit,7} {c=5,b=3} ---> (unit,3,5) {f=8,c=5,a=7} ---> {7,unit,5,unit,8} {f=8,c=5} ---> {unit,unit,5,unit,8}
```

Note that each field appears in the position associated with its label, that the size of the tuple is determined by the label with the highest position, and that we fill in unused positions with `unit`.

We do exactly the same thing with record types:

```
{a:Nat,b:Nat} ---> {Nat,Nat} {c:Nat,a:Nat} ---> {Nat,Unit,Nat} {f:Nat,c:Nat} ---> {Unit,Unit,Nat,Unit,Nat}
```

Finally, record projection is encoded as a tuple projection from the appropriate position:

```
t.l ---> t.(position of l)
```

It is not hard to check that all the typing rules for the original "direct" presentation of records are validated by this encoding. (The reduction rules are "almost validated" — not quite, because the encoding reorders fields.)

Of course, this encoding will not be very efficient if we happen to use a record with label `foo` But
