
### New syntactic forms

t ::= ...
| fix t

**terms:** fixed point of t

### New typing rules

```
Γ ⊢ t₁ : T₁ → T₁
----------------- (T-FIX)
Γ ⊢ fix t₁ : T₁
```

### New evaluation rules

```
t ↦ t'
fix (λx:T₁ . t₂) ↦ [x ↦ (fix (λx:T₁ . t₂))] t₂ (E-FIXBETA)
t₁ ↦ t₁'
---------------- (E-FIX)
fix t₁ ↦ fix t₁'
```

### New derived forms

```
letrec x:T₁ = t₁ in t₂
def ≜ let x = fix (λx:T₁ . t₁) in t₂
```

### Figure 11-12: General recursion

### 11.11.1 EXERCISE [**]: Define equal, plus, times, and factorial using fix.

The fix construct is typically used to build functions (as fixed points of functions from functions to functions), but it is worth noticing that the type T in rule T-FIX is not restricted to function types. This extra power is sometimes handy. For example, it allows us to define a record of mutually recursive functions as the fixed point of a function on records (of functions). The following implementation of iseven uses an auxiliary function isodd; the two functions are defined as fields of a record, where the definition of this record is abstracted on a record ieio whose components are used to make recursive calls from the bodies of the iseven and isodd fields.

```
ff = \lambda ieio:{iseven:Nat→Bool, isodd:Nat→Bool}.
{iseven = \lambda x:Nat.
    if iszero x then true
    else ieio.isodd (pred x),
 isodd = \lambda x:Nat.
    if iszero x then false
    else ieio.iseven (pred x)};
```

> ff : {iseven:Nat→Bool, isodd:Nat→Bool} → {iseven:Nat→Bool, isodd:Nat→Bool}

Forming the fixed point of the function ff gives us a record of two functions

```
r = fix ff;
```

> r : {iseven:Nat→Bool, isodd:Nat→Bool}

and projecting the first of these gives us the iseven function itself:

```
iseven = r.iseven;
```

> iseven : Nat → Bool

```
iseven 7;
```

> false : Bool

The ability to form the fixed point of a function of type T→T for any T has some surprising consequences. In particular, it implies that every type is inhabited by some term. To see this, observe that, for every type T, we can define a function diverge_T as follows:

```
diverge_T = \_:Unit. fix (λx:T.x);
```

> diverge_T : Unit → T

Whenever diverge_T is applied to a unit argument, we get a non-terminating evaluation sequence in which E-FIXBETA is applied over and over, always yielding the same term. That is, for every type T, the term diverge_T unit is an undefined element of T.

One final refinement that we may consider is introducing more convenient concrete syntax for the common case where what we want to do is to bind a variable to the result of a recursive definition. In most high-level languages, the first definition of iseven above would be written something like this:

```
letrec iseven = Nat→Bool =
λx:Nat.
if iszero x then true
else if iszero (pred x) then false
else iseven (pred (pred x))
in
iseven 7;
```

> false : Bool

The recursive binding construct letrec is easily defined as a derived form:

```
letrec x:T₁=t₁ in t₂ def = let x = fix (λx:T₁.t₁) in t₂
```

### 11.11.2 EXERCISE [*]: Rewrite your definitions of plus, times, and factorial from Exercise 11.11.1 using letrec instead of fix. □

Further information on fixed point operators can be found in Klop (1980) and Winskel (1993).

### 11.12 Lists

The typing features we have seen can be classified into base types like Bool and Unit, and type constructors like -> and x that build new types from old ones. Another useful type constructor is List. For every type T, the type List T describes finite-length lists whose elements are drawn from T.

Figure 11-13 summarizes the syntax, semantics, and typing rules for lists. Except for syntactic differences (List T instead of T List, etc.) and the explicit type annotations on all the syntactic forms in our presentation, these lists are essentially identical to those found in ML and other functional languages. The empty list (with elements of type T) is written nil[T]. The list formed by adding a new element t₁ (of type T) to the front of a list t₂ is written cons[T] t₁ t₂. The head and tail of a list t are written head[T] t and tail[T] t. The boolean predicate isnil[T] t yields true iff t is empty.

### 11.12.1 EXERCISE [***]: Verify that the progress and preservation theorems hold for the simply typed lambda-calculus with booleans and lists.

### 11.12.2 EXERCISE [**]: The presentation of lists here includes many type annotations that are not really needed, in the sense that the typing rules can easily derive the annotations from context. Can all the type annotations be deleted?

### New syntactic forms

```
t ::= ...
    nil[T]                              empty list
    cons[T] t t                         list constructor
    isnil[T] t                          test for empty list
    head[T] t                           head of a list
    tail[T] t                           tail of a list

v ::= ...
    nil[T]                              empty list
    cons[T] v v                         list constructor

T ::= ...
    List T                              type of lists
```

### New evaluation rules

```
t₁ --> t₁'
───────────────────────── (E-ISNIL)
isnil[T] t₁ --> isnil[T] t₁'

──────────────────────────────────── (E-HEADCONS)
head[S] (cons[T] v₁ v₂) --> v₁

t₁ --> t₁'
───────────────────────── (E-HEAD)
head[T] t₁ --> head[T] t₁'

──────────────────────────────────── (E-TAILCONS)
tail[S] (cons[T] v₁ v₂) --> v₂

t₁ --> t₁'
───────────────────────── (E-TAIL)
tail[T] t₁ --> tail[T] t₁'
```

```
t --> t'

t₁ --> t₁'
──────────────────────────────────── (E-CONS1)
cons[T] t₁ t₂ --> cons[T] t₁' t₂

t₂ --> t₂'
──────────────────────────────────── (E-CONS2)
cons[T] v₁ t₂ --> cons[T] v₁ t₂'

──────────────────────────────────── (E-ISNILNIL)
isnil[S] (nil[T]) --> true

──────────────────────────────────── (E-ISNILCONS)
isnil[S] (cons[T] v₁ v₂) --> false
```

### New typing rules

```
Γ ⊢ t : T

──────────────────────────────────── (T-NIL)
Γ ⊢ nil[T₁] : List T₁

Γ ⊢ t₁ : T₁   Γ ⊢ t₂ : List T₁
──────────────────────────────────── (T-CONS)
Γ ⊢ cons[T₁] t₁ t₂ : List T₁

──────────────────────────────────── (T-ISNIL)
Γ ⊢ t₁ : List T₁
────────────────────────────────────
Γ ⊢ isnil[T₁] t₁ : Bool

Γ ⊢ t₁ : List T₁
──────────────────────────────────── (T-HEAD)
Γ ⊢ head[T₁] t₁ : T₁

Γ ⊢ t₁ : List T₁
──────────────────────────────────── (T-TAIL)
Γ ⊢ tail[T₁] t₁ : List T₁
```

### Figure 11-13: Lists

## 12 Normalization

In this chapter, we consider another fundamental theoretical property of the pure simply typed lambda-calculus: the fact that the evaluation of a well-typed program is guaranteed to halt in a finite number of steps—i.e., every well-typed term is **normalizable**.

Unlike the type-safety properties we have considered so far, the normalization property does not extend to full-blown programming languages, because these languages nearly always extend the simply typed lambda-calculus with constructs such as general recursion (§11.11) or recursive types (Chapter 20) that can be used to write nonterminating programs. However, the issue of normalization will reappear at the level of *types* when we discuss the metatheory of System \( F_\omega \) in §30.3: in this system, the language of types effectively contains a copy of the simply typed lambda-calculus, and the termination of the typechecking algorithm will hinge on the fact that a “normalization” operation on type expressions is guaranteed to terminate.

Another reason for studying normalization proofs is that they are some of the most beautiful—and mind-blowing—mathematics to be found in the type theory literature, often (as here) involving the fundamental proof technique of *logical relations*.

Some readers may prefer to skip this chapter on a first reading; doing so will not cause any problems in later chapters. (A full table of chapter dependencies appears on page xvi.)

### 12.1 Normalization for Simple Types

The calculus we shall consider here is the simply typed lambda-calculus over a single base type A. Normalization for this calculus is not entirely trivial to prove, since each reduction of a term can duplicate redexes in subterms.

The language studied in this chapter is the simply typed lambda-calculus (Figure 9-1) with a single base type A (11-1).
