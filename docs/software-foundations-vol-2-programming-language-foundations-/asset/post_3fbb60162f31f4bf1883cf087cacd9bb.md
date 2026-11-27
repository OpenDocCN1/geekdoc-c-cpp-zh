
((x=0) /\ (y=0)) -> min x y = 0.
Lemma lemma2 : forall x y,
min (x-1) (y-1) = (min x y) - 1.

plus standard school algebra, as always.

```
{{ True }} ==>
{{
}}
X ::= a;;
{{
}}
Y ::= b;;
{{
}}
Z ::= 0;;
{{
}}
WHILE ~(X = 0) && ~(Y = 0) DO
{{
}} ==>
{{
}}
X ::= X - 1;;
{{
}}
Y ::= Y - 1;;
{{
}}
Z ::= Z + 1
{{
}}
END
{{
}} ==>
{{
Z = min a b }}
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_decorations_in_Min_Hoare : option
(nat*string) := None.
```

## Exercise: 3 stars, standard (two_loops)

Here is a very inefficient way of adding 3 numbers:

```
X ::= 0;;
Y ::= 0;;
Z ::= c;;
WHILE ~(X = a) DO
X ::= X + 1;;
Z ::= Z + 1
END;;
WHILE ~(Y = b) DO
Y ::= Y + 1;;
Z ::= Z + 1
END
```

Show that it does what it should by filling in the blanks in the following decorated program.

```
{{ True }} =>>
{{ }}
X ::= 0;;
{{ }}
Y ::= 0;;
{{ }}
Z ::= c;;
{{ }}
WHILE ~(X = a) DO
{{ }}
{{ }} =>>
X ::= X + 1;;
{{ }}
Z ::= Z + 1
{{ }}
END;;
{{ }}
{{ }} =>>
{{ }}
WHILE ~(Y = b) DO
{{ }}
{{ }} =>>
{{ }}
Y ::= Y + 1;;
{{ }}
Z ::= Z + 1
{{ }}
END
{{ }}
{{ }} =>>
{{ Z = a + b + c }}
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_decorations_in_two_loops : option
(nat*string) := None.
```

## Exercise: Power Series

## Exercise: 4 stars, standard, optional (dpow2_down)

Here is a program that computes the series: 1 + 2 + 2^2 + ... + 2^m = 2^(m+1) - 1

```
X ::= 0;;
Y ::= 1;;
Z ::= 1;;
WHILE ~(X = m) DO
  Z ::= 2 * Z ;;
  Y ::= Y + Z ;;
  X ::= X + 1
END
```

Write a decorated program for this.

```
(* FILL IN HERE *)
```

## Weakest Preconditions (Optional)

Some Hoare triples are more interesting than others. For example,

```
{{ False }} X ::= Y + 1 {{ X <= 5 }}
```

is not very interesting: although it is perfectly valid, it tells us nothing useful. Since the precondition isn't satisfied by any state, it doesn't describe any situations where we can use the command X ::= Y + 1 to achieve the postcondition X <= 5.

By contrast,

```
{{ Y <= 4 \/ Z = 0 }} X ::= Y + 1 {{ X <= 5 }}
```

is useful: it tells us that, if we can somehow create a situation in which we know that Y <= 4 \/ Z = 0, then running this command will produce a state satisfying the postcondition. However, this triple is still not as useful as it could be, because the Z = 0 clause in the precondition actually has nothing to do with the postcondition X <= 5. The most useful triple (for this command and postcondition) is this one:

```
{{ Y <= 4 }} X ::= Y + 1 {{ X <= 5 }}
```

In other words, Y <= 4 is the weakest valid precondition of the command X ::= Y + 1 for the postcondition X <= 5.

In general, we say that "P is the weakest precondition of command c for postcondition Q" if {{ P }} c {{ Q }} and, whenever P' is an assertion such that {{ P' }} c {{ Q }}, it is the case that P' st implies P st for all states st.

```
Definition is_wp P c Q :=
  {{P}} c {{Q}}
  /\ (P', {{P'}} c {{Q}} -> (P' ==> P)).
```

That is, P is the weakest precondition of c for Q if (a) P is a precondition for Q and c, and (b) P is the weakest (easiest to satisfy) assertion that guarantees that Q will hold after executing c.

## Exercise: 1 star, standard, optional (wp)

What are the weakest preconditions of the following commands for the following postconditions?

- 1) {{ ? }} SKIP {{ X = 5 }}
- 2) {{ ? }} X ::= Y + Z {{ X = 5 }}
- 3) {{ ? }} X ::= Y {{ X = Y }}
- 4) {{ ? }}
     TEST X = 0 THEN Y ::= Z + 1 ELSE Y ::= W + 2 FI
     {{ Y = 5 }}
- 5) {{ ? }}
     X ::= 5
     {{ X = 0 }}
- 6) {{ ? }}
     WHILE true DO X ::= 0 END
     {{ X = 0 }}
- (* FILL IN HERE *)

## Exercise: 3 stars, advanced, optional (is_wp_formal)

Prove formally, using the definition of hoare_triple, that Y ≤ 4 is indeed the weakest precondition of X ::= Y + 1 with respect to postcondition X ≤ 5.

```
Theorem is_wp_example :
  is_wp (fun st => st Y ≤ 4)
  (X ::= Y + 1) (fun st => st X ≤ 5).
Proof.
  (* FILL IN HERE *) Admitted.
```

## Exercise: 2 stars, advanced, optional (hoare_asgn_weakest)

Show that the precondition in the rule hoare_asgn is in fact the weakest precondition.

```
Theorem hoare_asgn_weakest : ∀ X a,
  is_wp (Q [X > a]) (X ::= a) Q.
Proof.
  (* FILL IN HERE *) Admitted.
```

## Exercise: 2 stars, advanced, optional (hoare_havoc_weakest)

Show that your havoc_pre rule from the himp_hoare exercise in the Hoare chapter returns the weakest precondition.

```
Module Himp2.
Import Himp.

Lemma hoare_havoc_weakest : (P Q : Assertion) (X : string),
  {{ P }} HAVOC X {{ Q }} ->
  P -> havoc_pre X Q.
Proof.
(* FILL IN HERE *) Admitted.
```

## Formal Decorated Programs (Advanced)

Our informal conventions for decorated programs amount to a way of displaying Hoare triples, in which commands are annotated with enough embedded assertions that checking the validity of a triple is reduced to simple logical and algebraic calculations showing that some assertions imply others. In this section, we show that this informal presentation style can actually be made completely formal and indeed that checking the validity of decorated programs can mostly be automated.

### Syntax

The first thing we need to do is to formalize a variant of the syntax of commands with embedded assertions. We call the new commands decorated commands, or dcoms.

We don't want both preconditions and postconditions on each command, because a sequence of two commands would contain redundant decorations—the postcondition of the first likely being the same as the precondition of the second. Instead, decorations are added corresponding to postconditions only. A separate type, decorated, is used to add just one precondition for the entire program.

```
Inductive dcom : Type :=
| DCSkip : Assertion -> dcom
| DCSeq : dcom -> dcom -> dcom
| DCAsgn : string -> aexp -> Assertion -> dcom
| DCIf : bexp -> Assertion -> dcom -> Assertion -> dcom
  -> Assertion -> dcom
| DCWhile : bexp -> Assertion -> dcom -> Assertion -> dcom
  -> Assertion -> dcom
| DCPre : Assertion -> dcom -> dcom
| DCPost : dcom -> Assertion -> dcom.
```

```
Inductive decorated : Type :=
| Decorated : Assertion -> dcom -> decorated.
```

```
Delimit Scope default with default.
```

```
Notation "'SKIP' {{ P }}" := (DCSkip P)
(at level 10) : dcom_scope.
```

```
Notation "X '::=' a {{ P }}" := (DCAsgn X a P)
(at level 60, a at next level) : dcom_scope.
```

```
Notation "'WHILE' b 'DO' {{ Pbody }} d 'END' {{ Ppost }}"
    := (DCWhile b Pbody d Ppost)
    (at level 80, right associativity) : dcom_scope.
Notation "'TEST' b 'THEN' {{ P }} d 'ELSE' {{ P' }} d 'FI' {{ Q }}"
    := (DCIf b P d P' d Q)
    (at level 80, right associativity) : dcom_scope.
Notation "a '>>=' {{ P P' }} d"
    := (DCPre P d)
    (at level 90, right associativity) : dcom_scope.
Notation "d '>>=' {{ P P' }}"
    := (DCPost d P)
    (at level 80, right associativity) : dcom_scope.
Notation "d ;; d'"
    := (DCSeq d d')
    (at level 80, right associativity) : dcom_scope.
Notation "{{ P }} d"
    := (Decorated P d)
    (at level 90) : dcom_scope.
```

```
Delimit Scope dcom_scope with dcom.
Open Scope dcom_scope.
```

```
Example dec0 :=
  SKIP {{ fun st => True }}.
Example dec1 :=
  WHILE true DO {{ fun st => True }} SKIP {{ fun st => True }} END
  {{ fun st => True }}.
Set Printing All.
```

To avoid clashing with the existing `Notation` definitions for ordinary `command`s, we introduce these notations in a special scope called `dcom_scope`, and we `Open` this scope for the remainder of the file.

Careful readers will note that we've defined two notations for specifying a precondition explicitly, one with and one without `a >>=`. The "without" version is intended to be used to supply the initial precondition at the very top of the program.

```
Example dec_while : decorated :=
  {{ fun st => True }}
  WHILE ~ (X = 0)
  DO
    {{ fun st => True => st X <> 0 }}
    X ::= X - 1
    {{ fun _ => True }}
  END
  {{ fun st => True => st X = 0 }} =>>
  {{ fun st => st X = 0 }}.
```

It is easy to go from a `dcom` to a `com` by erasing all annotations.

```
Fixpoint extract (d : dcom) : com :=
  match d with
  | DCSkip _ => SKIP
  | DCSeq d1 d2 => (extract d1 ;; extract d2)
  | DCAsgn X a _ => X ::= a
```
