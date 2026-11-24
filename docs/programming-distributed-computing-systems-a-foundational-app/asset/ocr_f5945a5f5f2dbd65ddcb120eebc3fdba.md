Figure 8.5 shows the structural congruence rules for Pict. The first three rules specify that parallel composition is associative, commutative, and its identity is the empty process (). The (STR-EXTRUDE) rule specifies scope extrusion. This allows for a channel name to exit its scope if written on an outside channel. An example follows:

```
((new c;^[ ] a!c) | a?x = print!"done")).
```

Because of structural congruence, this expression is equivalent to:

```
(new c;^[ ] (a!c | a?x = print!"done")),
```

which can then evolve after a communication over channel a. We say that the scope of channel c has been extruded to include the process a?x = print!"done".

Finally, the rules (STR-SWAPDEC) and (STR-COALSECE) enable the swapping and the merging of adjacent declarations, as long as naming conflicts are first resolved. Pict uses alpha-renaming of bound variables introduced in new declarations to ensure that names are always different.

# 8.2.2 Operational Semantics of Concurrent Execution

**Pattern Matching** When a pattern p is matched by a value v, the result is a substitution sigma = {v/p}, defined as follows:

```
{v/x;tt} = {v/x}
{v/_;tt} = {}
{v/(xt@ep)} = {v/x} U {v/p}
{[l1 v1 ... ln vn ...]/[l1 p1 ... ln pn]} = {v1/p1} U ... U {vn/pn}.
```

If v and p do not have the same structure, then sigma is undefined.

**Reduction Relation** Figure 8.6 specifies the reduction relation that enables Pict expressions to evolve. The notation e -> e' denotes that e can evolve to e'. The (RED-COMM) rule specifies interprocess communication over channel x where the output value v matches the input pattern p. The process evolves as the expression e where any occurrences of p are substituted by v. The (RED-DEF) rule specifies process definition invocation, where the value v is sent over the defined channel x_i whose input pattern p_i matches v. The process invocation expression x_i!v is substituted for the definition body e_i with the appropriate substitution sigma = {v/p_i} applied. The rules (RED-IF-T/F) specify the behavior of the conditional statement. The rules (RED-DEC) and (RED-PRL) enable reductions under declarations or parallel