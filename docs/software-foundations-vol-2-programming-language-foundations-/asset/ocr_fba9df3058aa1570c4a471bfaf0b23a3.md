```
S T1 T2,
(S <: T1 -> T2) ->
S1 S2,
S = S1 -> S2 T1 <: S1 S2 <: T2
```

```
S,
S <: S--S
```

```
S,
S--S <: S
```

```
S T1 T2,
S <: T1*T2 ->
S1 S2,
S = S1*S2 S1 <: T1 S2 <: T2
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_subtype_instances_tf_2 : option (nat*string) := None.
```

# Exercise: 1 star, standard (subtype_concepts_tf)

Which of the following statements are true, and which are false?

+   - There exists a type that is a supertype of every other type.
+   - There exists a type that is a subtype of every other type.
+   - There exists a pair type that is a supertype of every other pair type.
+   - There exists a pair type that is a subtype of every other pair type.
+   - There exists an arrow type that is a supertype of every other arrow type.
+   - There exists an arrow type that is a subtype of every other arrow type.
+   - There is an infinite descending chain of distinct types in the subtype relation—that is, an infinite sequence of types S0, S1, etc., such that all the Si's are different and each S(i+1) is a subtype of Si.
+   - There is an infinite ascending chain of distinct types in the subtype relation—that is, an infinite sequence of types S0, S1, etc., such that all the Si's are different and each S(i+1) is a supertype of Si.

```
(* Do not modify the following line: *)
Definition manual_grade_for_subtype_concepts_tf : option (nat*string) := None.
```