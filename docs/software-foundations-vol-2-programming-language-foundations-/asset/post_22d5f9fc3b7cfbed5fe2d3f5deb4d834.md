
## Types: Type Systems

of selectively breaking properties — i.e., ways of changing the definitions that break just one of the properties and leave the others alone.

(* FILL IN HERE *)

### Exercise: 1 star, standard (remove_predzro)

The reduction rule ST_Predzro is a bit counter-intuitive: we might feel that it makes more sense for the predecessor of zro to be undefined, rather than being defined to be zro. Can we achieve this simply by removing the rule from the definition of step? Would doing so create any problems elsewhere?

(* FILL IN HERE *)

```
(* Do not modify the following line: *)
Definition manual_grade_for_remove_predzro : option (nat*string) :=
None.
```

### Exercise: 4 stars, advanced (prog_pres_bigstep)

Suppose our evaluation relation is defined in the big-step style. State appropriate analogs of the progress and preservation properties. (You do not need to prove them.)

Can you see any limitations of either of your properties? Do they allow for nonterminating commands? Why might we prefer the small-step semantics for stating preservation and progress?

(* FILL IN HERE *)

```
(* Do not modify the following line: *)
Definition manual_grade_for_prog_pres_bigstep : option (nat*string) :=
None.
```

(* Thu Feb 7 20:09:24 EST 2019 *)

## STLC

### THE SIMPLY TYPED LAMBDA-CALCULUS

The simply typed lambda-calculus (STLC) is a tiny core calculus embodying the key concept of _functional abstraction_, which shows up in pretty much every real-world programming language in some form (functions, procedures, methods, etc.).

We will follow exactly the same pattern as in the previous chapter when formalizing this calculus (syntax, small-step semantics, typing rules) and its main properties (progress and preservation). The new technical challenges arise from the mechanisms of _variable binding_ and _substitution_. It will take some work to deal with these.

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Smallstep.
```

### Overview

The STLC is built on some collection of _base types_: booleans, numbers, strings, etc. The exact choice of base types doesn't matter much — the construction of the language and its theoretical properties work out the same no matter what we choose — so for the sake of brevity let's take just `Bool` for the moment. At the end of the chapter we'll see how to add more base types, and in later chapters we'll enrich the pure STLC with other useful constructs like pairs, records, subtyping, and mutable state.

Starting from boolean constants and conditionals, we add three things:

- variables
- function abstractions
- application

This gives us the following collection of abstract syntax constructors (written out first in informal BNF notation — we'll formalize it below).

```
t ::= x        variable
    | \x:T1.t2 abstraction
    | t1 t2    application
    | tru      constant true
    | fls      constant false
    | test t1 then t2 else t3 conditional
```

The \ symbol in a function abstraction \x:T.t is generally written as a Greek letter "lambda" (hence the name of the calculus). The variable x is called the parameter to the function; the term t is its body. The annotation :T1 specifies the type of arguments that the function can be applied to.

### Some examples:

- \x:Bool. x
  The identity function for booleans.
- (\x:Bool. x) tru
  The identity function for booleans, applied to the boolean tru.
- \x:Bool. test x then fls else tru
  The boolean "not" function.
- \x:Bool. tru
  The constant function that takes every (boolean) argument to tru.
- \x:Bool. \y:Bool. x
  A two-argument function that takes two booleans and returns the first one. (As in Coq, a two-argument function is really a one-argument function whose body is also a one-argument function.)
- (\x:Bool. \y:Bool. x) fls tru
  A two-argument function that takes two booleans and returns the first one, applied to the booleans fls and tru.
  As in Coq, application associates to the left — i.e., this expression is parsed as ((\x:Bool. \y:Bool. x) fls) tru.
- \f:Bool->Bool. f (f tru)
  A higher-order function that takes a function f (from booleans to booleans) as an argument, applies f to tru, and applies f again to the result.
- (\f:Bool->Bool. f (f tru)) (\x:Bool. fls)
  The same higher-order function, applied to the constantly fls function.

As the last several examples show, the STLC is a language of higher-order functions: we can write down functions that take other functions as arguments and/or return other functions as results.

The STLC doesn't provide any primitive syntax for defining *named* functions — all functions are "anonymous." We'll see in chapter *MoreStlc* that it is easy to add named functions to what we've got — indeed, the fundamental naming and binding mechanisms are exactly the same.

The *types* of the STLC include `Bool`, which classifies the boolean constants `tru` and `fls` as well as more complex computations that yield booleans, plus *arrow types* that classify functions.

```
T ::= Bool
    | T -> T
```

For example:

- `\x:Bool. fls has type Bool->Bool`
- `\x:Bool. x has type Bool->Bool`
- `(\x:Bool. x) tru has type Bool`
- `\x:Bool. \y:Bool. x has type Bool->Bool->Bool (i.e., Bool -> (Bool->Bool))`
- `(\x:Bool. \y:Bool. x) fls has type Bool->Bool`
- `(\x:Bool. \y:Bool. x) fls tru has type Bool`

### Syntax

We next formalize the syntax of the STLC.

```
Module STLC.
```

### Types

```
Inductive ty : Type :=
  | Bool : ty
  | Arrow : ty -> ty -> ty.
```

### Terms

```
Inductive tm : Type :=
  | var : string -> tm
  | app : tm -> tm -> tm
  | abs : string -> ty -> tm -> tm
  | tru : tm
  | fls : tm
  | test : tm -> tm -> tm -> tm.
```

Note that an abstraction \x:T.t (formally, abs X T t) is always annotated with the type T of its parameter, in contrast to Coq (and other functional languages like ML, Haskell, etc.), which use type inference to fill in missing annotations. We're not considering type inference here.

### Some examples...

```
Open Scope string_scope.

Definition x := "x".
Definition y := "y".
Definition z := "z".

Hint Unfold x.
Hint Unfold y.
Hint Unfold z.

idB = \\x:Bool. x
Notation idB :=
  (abs x Bool (var x)).

idBB = \\x:Bool->Bool. x
Notation idBB :=
  (abs x (Arrow Bool Bool) (var x)).

idBBBB = \\x:(Bool->Bool) -> (Bool->Bool). x
Notation idBBBB :=
  (abs x (Arrow (Arrow Bool Bool)
          (Arrow Bool Bool))
      (var x)).

k = \\x:Bool. \\y:Bool. x
Notation k := (abs x Bool (abs y Bool (var x))).

notB = \\x:Bool. test x then fls else tru
Notation notB := (abs x Bool (test (var x) fls tru)).

(We write these as Notations rather than Definitions to make things easier for auto.)
```

### Operational Semantics

To define the small-step semantics of STLC terms, we begin, as always, by defining the set of values. Next, we define the critical notions of free variables and substitution, which are used in the reduction rule for application expressions. And finally we give the small-step relation itself.

### Values

To define the values of the STLC, we have a few cases to consider.

First, for the boolean part of the language, the situation is clear: tru and fls are the only values. A test expression is never a value.

Second, an application is not a value: it represents a function being invoked on some argument, which clearly still has work left to do.

Third, for abstractions, we have a choice:

- We can say that \x : T. t is a value only when t is a value — i.e., only if the function's body has been reduced (as much as it can be without knowing what argument it is going to be applied to).
- Or we can say that \x : T. t is always a value, no matter whether t is one or not — in other words, we can say that reduction stops at abstractions.

Our usual way of evaluating expressions in Coq makes the first choice — for example,

```
Compute (fun x:bool => 3 + 4)
```

yields:

```
fun x:bool => 7
```

Most real-world functional programming languages make the second choice — reduction of a function's body only begins when the function is actually applied to an argument. We also make the second choice here.

```
Inductive value : tm -> Prop :=
| v_abs : forall x T t, value (abs x T t)
| v_tru : value tru
| v_fls : value fls.
```

```
Hint Constructors value .
```

Finally, we must consider what constitutes a complete program.

Intuitively, a "complete program" must not refer to any undefined variables. We'll see shortly how to define the free variables in a STLC term. A complete program is closed — that is, it contains no free variables.

(Conversely, a term with free variables is often called an open term.)

Having made the choice not to reduce under abstractions, we don't need to worry about whether variables are values, since we'll always be reducing programs "from the outside in," and that means the step relation will always be working with closed terms.

### Substitution

Now we come to the heart of the STLC: the operation of substituting one term for a variable in another term. This operation is used below to define the operational semantics of function application, where we will need to substitute the argument term for the function parameter in the function's body. For example, we reduce

```
(\x:Bool. test x then tru else x) fls
```
