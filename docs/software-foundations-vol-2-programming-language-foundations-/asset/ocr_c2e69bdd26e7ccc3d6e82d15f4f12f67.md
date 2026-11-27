# A couple of useful facts about bassn:

```
Lemma bexp_eval_true : b st,
beval st b = true → (bassn b) st.
```

```
Lemma bexp_eval_false : b st,
beval st b = false → ¬((bassn b) st).
```

Now we can formalize the Hoare proof rule for conditionals and prove it correct.

```
Theorem hoare_if : P Q b c1 c2,
{{fun st P st bassn b st}} c1 {{Q}} →
{{fun st P st ¬(bassn b st)}} c2 {{Q}} →
{{P}} TEST b THEN c1 ELSE c2 FI {{Q}}.
```

# Example

Here is a formal proof that the program we used to motivate the rule satisfies the specification we gave.

```
Example if_example :
{{fun st True}}
TEST X = 0
THEN Y := 2
ELSE Y := X + 1
FI
{{fun st st X ≤ st Y}}.
```

# Exercise: 2 stars, standard (if_minus_plus)

Prove the following hoare triple using hoare_if. Do not use unfold hoare_triple.

```
Theorem if_minus_plus :
{{fun st True}}
TEST X ≤ Y
THEN Z := Y - X
ELSE Y := X + Z
FI
{{fun st st Y = st X + st Z}}.
Proof.
(* FILL IN HERE *) Admitted.
```

# Exercise: One-sided conditionals