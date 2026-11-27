
invariant by the time it finishes). And this leads us to the final version of the rule:

```coq
{{P \land b}} c {{P}}
------------------------------------ (hoare_while)
{{P}} WHILE b DO c END {{P \land \neg b}}
```

The proposition P is called an _invariant_ of the loop.

```coq
Theorem P_is_while_invariant : P b c,
  {{fun st => P st \land b st}} c {{P}} ->
  {{P}} WHILE b DO c END {{fun st => P st \land \neg (b st)}} .
```

One subtlety in the terminology is that calling some assertion P a "loop invariant" doesn't just mean that it is preserved by the body of the loop in question (i.e., {{P}} c {{P}}), where c is the loop body), but rather that P _together with the fact that the loop's guard is true_ is a sufficient precondition for c to ensure P as a postcondition.

This is a slightly (but importantly) weaker requirement. For example, if P is the assertion X = 0, then P is an invariant of the loop

```coq
WHILE X = 2 DO X := 1 END
```

although it clearly _not_ preserved by the body of the loop.

```coq
Example while_example :
  {{fun st => st X <= 3}}
  WHILE X <= 2
  DO X ::= X + 1 END
  {{fun st => st X = 3}} .
```

We can use the WHILE rule to prove the following Hoare triple...

```coq
Theorem always_loop_hoare : P Q,
  {{P}} WHILE true DO SKIP END {{Q}} .
```

Of course, this result is not surprising if we remember that the definition of `hoare_triple` asserts that the postcondition must hold _only_ when the command terminates. If the command doesn't terminate, we can prove anything we like about the postcondition.

Hoare rules that only talk about what happens when commands terminate (without proving that they do) are often said to describe a logic of "partial" correctness. It is also possible to give Hoare rules for "total" correctness, which build in the fact that the commands terminate. However, in this course we will only talk about partial correctness.

## Exercise: REPEAT

## Exercise: 4 stars, advanced (hoare_repeat)

In this exercise, we'll add a new command to our language of commands: `REPEAT c UNTIL b` END. You will write the evaluation rule for REPEAT and add a new Hoare rule to the language for programs involving it. (You may recall that the evaluation rule is given in an example in the Auto chapter. Try to figure it out yourself here rather than peeking.)

```coq
Module RepeatExercise.

Inductive com : Type :=
  | CSkip : com
  | CAsgn : string → aexp → com
  | CSeq : com → com → com
  | CIf : bexp → com → com → com
  | CWhile : bexp → com → com → com
  | CRepeat : com → bexp → com.
```

REPEAT behaves like WHILE, except that the loop guard is checked after each execution of the body, with the loop repeating as long as the guard stays false. Because of this, the body will always execute at least once.

```coq
Notation "'SKIP'" :=
  CSkip.

Notation "c1 ;; c2" :=
  (CSeq c1 c2) (at level 80, right associativity).

Notation "'X' '::=' a" :=
  (CAsgn X a) (at level 60).

Notation "'WHILE' b 'DO' c 'END'" :=
  (CWhile b c) (at level 80, right associativity).

Notation "'TEST' e1 'THEN' e2 'ELSE' e3 'FI'" :=
  (CIf e1 e2 e3) (at level 80, right associativity).

Notation "'REPEAT' e1 'UNTIL' b2 'END'" :=
  (CRepeat e1 b2) (at level 80, right associativity).
```

Add new rules for REPEAT to ceval below. You can use the rules for WHILE as a guide, but remember that the body of a REPEAT should always execute at least once, and that the loop ends when the guard becomes true.

```coq
Reserved Notation "st '=[ c ]→ st'" (at level 40).

Inductive ceval : state → com → state → Prop :=
  | E_Skip : ∀ st,
      st =[ SKIP ]→ st
  | E_Ass : ∀ st a1 n x,
      aeval st a1 = n →
      st =[ x ::= a1 ]→ (x !-> n ; st)
  | E_Seq : ∀ c1 c2 st st' st'',
      st =[ c1 ]→ st' →
      st' =[ c2 ]→ st'' →
      st =[ c1 ;; c2 ]→ st''
  | E_IfTrue : ∀ st b c1 c2,
      beval st b = true →
      st =[ c1 ]→ st' →
      st =[ TEST b THEN c1 ELSE c2 FI ]→ st'
  | E_IfFalse : ∀ st st' b c1 c2,
      beval st b = false →
      st =[ c2 ]→ st' →
      st =[ TEST b THEN c1 ELSE c2 FI ]→ st'
  | E_WhileFalse : ∀ b st c,
      beval st b = false →
      st =[ WHILE b DO c END ] st
  | E_WhileTrue : ∀ st st' st'' b c,
      beval st b = true →
      st =[ c ]→ st' →
      st' =[ WHILE b DO c END ]→ st'' →
      st =[ WHILE b DO c END ]→ st''
  (* FILL IN HERE *)
where "st '=[ c ]→ st''" := (ceval st c st'').
```

A couple of definitions from above, copied here so they use the new ceval.

```coq
Definition hoare_triple (P : Assertion) (c : com) (Q : Assertion)
: Prop :=
  ∀ st st', st =[ c ]→ st' → P st → Q st'.
```

```coq
Notation "{{ P }} c {{ Q }}" :=
  (hoare_triple P c Q) (at level 90, c at next level).
```

To make sure you've got the evaluation rules for REPEAT right, prove that ex1_repeat evaluates correctly.

```coq
Definition ex1_repeat :=
  REPEAT
  X ::= 1;;
  Y ::= Y + 1
  UNTIL X = 1 END.
```

```coq
Theorem ex1_repeat_works :
  empty_st =[ ex1_repeat ] (Y !-> 1 ; X !-> 1).
Proof.
(* FILL IN HERE *) Admitted.
```

Now state and prove a theorem, hoare_repeat, that expresses an appropriate proof rule for repeat commands. Use hoare_while as a model, and try to make your rule as precise as possible.

```coq
(* FILL IN HERE *)
```

For full credit, make sure (informally) that your rule can be used to prove the following valid Hoare triple:

```coq
{{ X > 0 }}
REPEAT
Y ::= X;;
X ::= X - 1
UNTIL X = 0 END
{{ X = 0 \land Y > 0 }}
End RepeatExercise.
(* Do not modify the following line: *)
Definition manual_grade_for_hoare_repeat : option (nat*string) :=
None.
```

## Summary

So far, we've introduced Hoare Logic as a tool for reasoning about Imp programs. The rules of Hoare Logic are:

```coq
{{Q [X := a]}} X::=a {{Q}} (hoare_asgn)

{{ P }} SKIP {{ P }} (hoare_skip)

{{ P }} c1 {{ Q }}
{{ Q }} c2 {{ R }}
------------------- (hoare_seq)
{{ P }} c1;;c2 {{ R }}

{{P \land b}} c1 {{Q}}
{{P \land \neg b}} c2 {{Q}}
-------------------------------- (hoare_if)
{{P}} TEST b THEN c1 ELSE c2 FI {{Q}}

{{P \land b}} c {{P}}
---------------- (hoare_while)
{{P}} WHILE b DO c END {{P \land \neg b}}

{{P'}} c {{Q'}}
P ->> P'
Q' ->> Q
----------- (hoare_consequence)
{{P}} c {{Q}}
```

In the next chapter, we'll see how these rules are used to prove that programs satisfy specifications of their behavior.

## Additional Exercises

Exercise: 3 stars, standard (hoare_havoc)

In this exercise, we will derive proof rules for a HAVOC command, which is similar to the nondeterministic any expression from the Imp chapter.

First, we enclose this work in a separate module, and recall the syntax and big-step semantics of Himp commands.

```coq
Module Himp.

Inductive com : Type :=
  | CSkip : com
  | CAsgn : string → aexp → com
  | CSeq : com → com → com
  | CIf : bexp → com → com → com
  | CWhile : bexp → com → com
  | CHavoc : string → com.
```

```coq
Notation "'SKIP' := CSkip.
Notation "X '::=' a" :=
  (CAsgn X a) (at level 60).
Notation "c1 ;; c2" :=
  (CSeq c1 c2) (at level 80, right associativity).
Notation "'WHILE' b 'DO' c 'END'" :=
  (CWhile b c) (at level 80, right associativity).
Notation "'TEST' e1 'THEN' e2 'ELSE' e3 'FI'" :=
  (CIf e1 e2 e3) (at level 80, right associativity).
Notation "'HAVOC' X" := (CHavoc X) (at level 60).
```

```coq
Reserved Notation "st =[ c ]→ st'" (at level 40).
```

```coq
Inductive ceval : com → state → state → Prop :=
  | E_Skip : ∀ st,
      st =[ SKIP ]→ st
  | E_Ass : ∀ st a1 n x,
      aeval st a1 = n →
      st =[ x ::= a1 ]→ (x !-> n ; st)
  | E_Seq : ∀ c1 c2 st st' st'',
      st =[ c1 ]→ st' →
      st' =[ c2 ]→ st'' →
      st =[ c1 ;; c2 ]→ st''
  | E_IfTrue : ∀ st st' b c1 c2,
      beval st b = true →
      st =[ c1 ]→ st' →
      st =[ TEST b THEN c1 ELSE c2 FI ]→ st'
  | E_IfFalse : ∀ st st' b c1 c2,
      beval st b = false →
      st =[ c2 ]→ st' →
      st =[ TEST b THEN c1 ELSE c2 FI ]→ st'
  | E_WhileFalse : ∀ b st c,
      beval st b = false →
      st =[ WHILE b DO c END ] st
  | E_WhileTrue : ∀ st st' st'' b c,
      beval st b = true →
      st =[ c ]→ st' →
```
