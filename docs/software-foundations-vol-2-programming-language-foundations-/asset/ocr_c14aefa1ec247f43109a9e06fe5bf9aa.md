```
(* The second subgoal becomes 3 > 3, which is not provable. *)
+ skip.

(* A correct proof: *)
- false. eapply le_gt_false.
+ eauto. (** here, eauto uses H, as expected, to prove ?x ≤ 3 *)
+ eauto. (** so the second subgoal becomes x > 3 *)

(* The same proof using false: *)
- false le_gt_false. eauto. eauto.

(* The lemmas le_not_gt and gt_not_le work as well *)
- false. le_not_gt. eauto. eauto.

Abort.
```

In the above example, false le_gt_false; eauto proves the goal, but false le_gt_false; auto does not, because auto does not correctly instantiate the existential variable. Note that false* le_gt_false would not work either, because the star symbol tries to call auto first. So, there are two possibilities for completing the proof: either call false le_gt_false; eauto, or call false* (le_gt_false 3).

# Automation for Transitivity Lemmas

Some lemmas should never be added as hints, because they would very badly slow down proof search. The typical example is that of transitivity results. This section describes the problem and presents a general workaround.

Consider a subtyping relation, written subtype S T, that relates two object S and T of type typ. Assume that this relation has been proved reflexive and transitive. The corresponding lemmas are named subtype_refl and subtype_trans.

```
Parameter typ : Type.

Parameter subtype : typ -> typ -> Prop.

Parameter subtype_refl : T,
subtype T T.

Parameter subtype_trans : S T U,
subtype S T -> subtype T U -> subtype S U.
```

Adding reflexivity as hint is generally a good idea, so let's add reflexivity of subtyping as hint.

```
Hint Resolve subtype_refl.
```

Adding transitivity as hint is generally a bad idea. To understand why, let's add it as hint and see what happens. Because we cannot remove hints once we've added them, we are going to open a "Section," so as to restrict the scope of the transitivity hint to that section.

```
Section HintsTransitivity.

Hint Resolve subtype_trans.
```