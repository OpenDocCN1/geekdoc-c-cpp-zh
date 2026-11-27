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

Careful readers will note that we've defined two notations for specifying a precondition explicitly, one with and one without `a >>>`. The "without" version is intended to be used to supply the initial precondition at the very top of the program.

```
Example dec_while : decorated :=
  {{ fun st => True }}
  WHILE ~ (X = 0)
  DO
    {{ fun st => True => st X <> 0 }}
    X := X - 1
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