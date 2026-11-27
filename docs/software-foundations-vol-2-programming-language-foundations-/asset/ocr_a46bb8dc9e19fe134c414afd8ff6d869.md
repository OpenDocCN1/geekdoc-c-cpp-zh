```
| Some T1, Some T2
| if eqb_ty T1 T2 then Some T1 else None
| _ => None
end
| None
end
end.
End FirstTry.
```

# Digression: Improving the Notation

Before we consider the properties of this algorithm, let's write it out again in a cleaner way, using "monadic" notations in the style of Haskell to streamline the plumbing of options. First, we define a notation for composing two potentially failing (i.e., option-returning) computations:

```
Notation "x <- e1 ;; e2" := (match e1 with
  | Some x => e2
  | None => None
end)
(right associativity, at level 60).
```

Second, we define return and fail as synonyms for Some and None:

```
Notation "'return' e" := (Some e) (at level 60).
Notation "'fail'" := None.
```

```
Module STLCChecker.
Import STLCtypes.
```

Now we can write the same type-checking function in a more imperative-looking style using these notations.

```
Fixpoint type_check (Gamma : context) (t : tm) : option ty :=
  match t with
  | var x =>
    match Gamma x with
    | Some T return T
    | None fail
    end
  | abs x T11 t12 =>
    T12 <- type_check (update Gamma x T11) t12 ;;
    return (Arrow T11 T12)
  | app t1 t2 =>
    T1 <- type_check Gamma t1 ;;
    T2 <- type_check Gamma t2 ;;
    match T1 with
    | Arrow T T
```