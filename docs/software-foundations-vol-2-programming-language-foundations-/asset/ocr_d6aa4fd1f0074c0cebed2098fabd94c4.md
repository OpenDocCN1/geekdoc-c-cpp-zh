```
Tactic Notation "rewrite" "**" "<-" constr(E) "in" "**" :=
  rewrite <- E in *; auto_star.
Tactic Notation "rewrite_all" "**" constr(E) :=
  rewrite_all E; auto_star.
Tactic Notation "rewrite_all" "**" "<-" constr(E) :=
  rewrite_all <- E; auto_star.
Tactic Notation "rewrite_all" "**" constr(E) "in" ident(H) :=
  rewrite_all E in H; auto_star.
Tactic Notation "rewrite_all" "**" "<-" constr(E) "in" ident(H) :=
  rewrite_all <- E in H; auto_star.
Tactic Notation "rewrite_all" "**" constr(E) "in" "**" :=
  rewrite_all E in *; auto_star.
Tactic Notation "rewrite_all" "**" "<-" constr(E) "in" "**" :=
  rewrite_all <- E in *; auto_star.

Tactic Notation "asserts_rewrite" "**" constr(E) :=
  asserts_rewrite E; auto_star.
Tactic Notation "asserts_rewrite" "**" "<-" constr(E) :=
  asserts_rewrite <- E; auto_star.
Tactic Notation "asserts_rewrite" "**" constr(E) "in" hyp(H) :=
  asserts_rewrite E; auto_star.
Tactic Notation "asserts_rewrite" "**" "<-" constr(E) "in" hyp(H) :=
  asserts_rewrite <- E; auto_star.
Tactic Notation "asserts_rewrite" "**" constr(E) "in" "**" :=
  asserts_rewrite E in *; auto_tilde.
Tactic Notation "asserts_rewrite" "**" "<-" constr(E) "in" "**" :=
  asserts_rewrite <- E in *; auto_tilde.

Tactic Notation "cuts_rewrite" "**" constr(E) :=
  cuts_rewrite E; auto_star.
Tactic Notation "cuts_rewrite" "**" "<-" constr(E) :=
  cuts_rewrite <- E; auto_star.
Tactic Notation "cuts_rewrite" "**" constr(E) "in" hyp(H) :=
  cuts_rewrite E in H; auto_star.
Tactic Notation "cuts_rewrite" "**" "<-" constr(E) "in" hyp(H) :=
  cuts_rewrite <- E in H; auto_star.

Tactic Notation "erewrite" "**" constr(E) :=
  erewrite E; auto_star.

Tactic Notation "fequal" "**" :=
  fequal; auto_star.
Tactic Notation "fequals" "**" :=
  fequals; auto_star.

Tactic Notation "pi_rewrite" "**" constr(E) :=
  pi_rewrite E; auto_star.
Tactic Notation "pi_rewrite" "**" constr(E) "in" hyp(H) :=
  pi_rewrite E in H; auto_star.

Tactic Notation "invert" "**" hyp(H) :=
  invert H; auto_star.
Tactic Notation "inverts" "**" hyp(H) :=
  inverts H; auto_star.
Tactic Notation "inverts" "**" hyp(E) "as" :=
  inverts E as; auto_star.
Tactic Notation "injects" "**" hyp(H) :=
  injects H; auto_star.
```