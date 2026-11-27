```
Lemma trans_aequiv : (a1 a2 a3 : aexp),
  aequiv a1 a2 -> aequiv a2 a3 -> aequiv a1 a3.

Lemma refl_bequiv : (b : bexp), bequiv b b.

Lemma sym_bequiv : (b1 b2 : bexp),
  bequiv b1 b2 -> bequiv b2 b1.

Lemma trans_bequiv : (b1 b2 b3 : bexp),
  bequiv b1 b2 -> bequiv b2 b3 -> bequiv b1 b3.

Lemma refl_cequiv : (c : com), cequiv c c.

Lemma sym_cequiv : (c1 c2 : com),
  cequiv c1 c2 -> cequiv c2 c1.

Lemma iff_trans : (P1 P2 P3 : Prop),
  (P1 <-> P2) -> (P2 <-> P3) -> (P1 <-> P3).

Lemma trans_cequiv : (c1 c2 c3 : com),
  cequiv c1 c2 -> cequiv c2 c3 -> cequiv c1 c3.
```

# # Behavioral Equivalence Is A Congruence

Less obviously, behavioral equivalence is also a congruence. That is, the equivalence of two subprograms implies the equivalence of the larger programs in which they are embedded:

```
aequiv a1 a1'
---------------------------
cequiv (x ::= a1) (x ::= a1')

cequiv c1 c1'   cequiv c2 c2'
---------------------------------
cequiv (c1;;c2) (c1';;c2')
```

... and so on for the other forms of commands.

(Note that we are using the inference rule notation here not as part of a definition, but simply to write down some valid implications in a readable format. We prove these implications below.)