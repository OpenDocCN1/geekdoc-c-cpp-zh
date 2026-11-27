the condition stub, the condition entries, the action stub, and the action entries. A column in the entry portion is a rule. Rules indicate which actions are taken for the conditional circumstances indicated in the condition portion of the rule. In the decision table in 7.1, when conditions c1, c2, and c3 are all true, actions a1 and a2 occur. When c1 and c2 are both true and c3 is false, then actions a1 and a3 occur. The entry for c3 in the rule where c1 is true and c2 is false is called a “don’t care” entry. The don’t care entry has two major interpretations: the condition is irrelevant, or the condition does not apply. Sometimes people will enter the “n/a” symbol for this latter interpretation.

When we have binary conditions (true/false, yes/no, 0/1), the condition portion of a decision table is a truth table (from propositional logic) that has been rotated 90°. This structure guarantees that we consider every possible combination of condition values. When we use decision tables for test case identification, this completeness property of a decision table guarantees a form of complete testing. Decision tables in which all the conditions are binary are called limited entry decision tables. If conditions are allowed to have several values, the resulting tables are called extended entry decision tables. We will see examples of both types for the NextDate problem.

Decision tables are deliberately declarative (as opposed to imperative); no particular order is implied by the conditions, and selected actions do not occur in any particular order.

# ## 7.1.2 Technique

To identify test cases with decision tables, we interpret conditions as inputs and actions as outputs. Sometimes conditions end up referring to equivalence classes of inputs, and actions refer to major functional processing portions of the item tested. The rules are then interpreted as test cases. Because the decision table can mechanically be forced to be complete, we know we have a comprehensive set of test cases.

Several techniques that produce decision tables are more useful to testers. One helpful style is to add an action to show when a rule is logically impossible.

In the decision table in 7.2, we see examples of don’t care entries and impossible rule usage. If the integers a, b, and c do not constitute a triangle, we do not even care about possible equalities, as indicated in the first rule. In rules

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| c1: a, b, c form a triangle? | N | Y | Y | Y | Y | Y | N | Y | Y | Y |
| c2: a = b? | - | Y | Y | Y | Y | N | N | N | N | N |
| c3: a = c? | - | Y | Y | N | N | Y | Y | N | N | N |
| c4: b = c? | - | Y | N | Y | N | Y | N | Y | N | N |
| a1: Not a triangle | X | | | | | | | | | |
| a2: Scalene | . | | | | | | | | X |
| a3: Isosceles | | | | | X | | X | X | |
| a4: Equilateral | | X | | | | | | | |
| a5: Impossible | | | X | X | | X | | | |