We will see a concrete example of why these congruence properties are important in the following section (in the proof of fold_constants_com_sound), but the main idea is that they allow us to replace a small part of a large program with an equivalent small part and know that the whole large programs are equivalent without doing an explicit proof about the non-varying parts — i.e., the "proof burden" of a small change to a large program is proportional to the size of the change, not the program.

```
Theorem CAss_congruence : x a1 a1',
 aequiv a1 a1' ->
 cequiv (CAss x a1) (CAss x a1').
```

The congruence property for loops is a little more interesting, since it requires induction.

Theorem: Equivalence is a congruence for WHILE — that is, if b1 is equivalent to b1' and c1 is equivalent to c1', then WHILE b1 DO c1 END is equivalent to WHILE b1' DO c1' END.

Proof: Suppose b1 is equivalent to b1' and c1 is equivalent to c1'. We must show, for every st and st', that st = [ WHILE b1 DO c1 END ] st' iff st = [ WHILE b1' DO c1' END ] st'. We consider the two directions separately.

+   • (->) We show that st = [ WHILE b1 DO c1 END ] st' implies st = [ WHILE b1' DO c1' END ] st', by induction on a derivation of st = [ WHILE b1 DO c1 END ] st'. The only nontrivial cases are when the final rule in the derivation is E_WhileFalse or E_WhileTrue.

+   o E_WhileFalse: In this case, the form of the rule gives us beval st b1 = false and st = st'. But then, since b1 and b1' are equivalent, we have beval st b1' = false, and E_WhileFalse applies, giving us st = [ WHILE b1' DO c1' END ] st', as required.

+   o E_WhileTrue: The form of the rule now gives us beval st b1 = true, with st = [ c1 ] st'0 and st'0 = [ WHILE b1 DO c1 END ] st' for some state st'0, with the induction hypothesis st'0 = [ WHILE b1' DO c1' END ] st'. Since c1 and c1' are equivalent, we know that st = [ c1' ] st'0. And since b1 and b1' are equivalent, we have beval st b1' = true. Now E_WhileTrue applies, giving us st = [ WHILE b1' DO c1' END ] st', as required.

+   • (<-) Similar.

```
Theorem CWhile_congruence : b1 b1' c1 c1',
 bequiv b1 b1' -> cequiv c1 c1' ->
 cequiv (WHILE b1 DO c1 END) (WHILE b1' DO c1' END).
```

```
Proof.
 (* WORKED IN CLASS *)
 unfold equiv, cequiv.
 intros b b' c c' Hble Hcle st st'.
```