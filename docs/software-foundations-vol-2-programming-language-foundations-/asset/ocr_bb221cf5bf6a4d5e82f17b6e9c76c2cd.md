# # Compatibility with standard library

The module Program contains definitions that conflict with the current module. If you import Program, either directly or indirectly (e.g., through Setoid or ZArith), you will need to import the compatibility definitions through the top-level command: Import LibTacticsCompatibility.

```
```coq
Module LibTacticsCompatibility.
  Tactic Notation "apply" "*" constr(H) :=
    apply H; auto_star.
  Tactic Notation "subst" "*" :=
    subst; auto_star.
End LibTacticsCompatibility.

Open Scope nat_scope.

(* Thu Feb 7 20:09:27 EST 2019 *)
```
```