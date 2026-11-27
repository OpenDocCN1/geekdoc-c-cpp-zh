# Exercise: 2 stars, standard, optional (variation3)

Suppose instead that we add this rule:

```
| ST_Funny2 : t1 t2 t2' t3,
 t2 --> t2' -->
 (test t1 t2 t3) --> (test t1 t2' t3)
```

Which of the above properties become false in the presence of this rule? For each one that does, give a counter-example. (* FILL IN HERE *)

# Exercise: 2 stars, standard, optional (variation4)

Suppose instead that we add this rule:

```
| ST_Funny3 :
 (prd fls) --> (prd (prd fls))
```

Which of the above properties become false in the presence of this rule? For each one that does, give a counter-example. (* FILL IN HERE *)

# Exercise: 2 stars, standard, optional (variation5)

Suppose instead that we add this rule:

```
| T_Funny4 :
 zro Bool
```

Which of the above properties become false in the presence of this rule? For each one that does, give a counter-example. (* FILL IN HERE *)

# Exercise: 2 stars, standard, optional (variation6)

Suppose instead that we add this rule:

```
| T_Funny5 :
 prd zro Bool
```

Which of the above properties become false in the presence of this rule? For each one that does, give a counter-example. (* FILL IN HERE *)

# Exercise: 3 stars, standard, optional (more_variations)

Make up some exercises of your own along the same lines as the ones above. Try to find ways