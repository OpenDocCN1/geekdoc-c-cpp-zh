# Table 3.8 An Inconsistent Decision Table

| Stub | Rules 1–4 | Rule 5 | Rule 6 | Rule 7 | Rule 8 | Rule 9 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| c1 | T | F | F | F | F | T |
| c2 | — | T | T | F | F | F |
| c3 | — | T | F | T | F | F |
| a1 | X | X | X | — | — | — |
| a2 | — | X | X | X | — | X |
| a3 | X | — | X | X | X | — |

Notice that the action entries in rule 9 are identical to those in rules 1–4. As long as the actions in a redundant rule are identical to the corresponding part of the decision table, we do not have much of a problem. If the action entries are different, as they are in Table 3.8, we have a bigger problem.

If the decision table in Table 3.8 were to process a transaction in which c1 is true and both c2 and c3 are false, both rules 4 and 9 apply. We can make the following two observations:

+   1. Rules 4 and 9 are inconsistent.
+   2. The decision table is nondeterministic.

Rules 4 and 9 are inconsistent because the action sets are different. The whole table is nondeterministic because there is no way to decide whether to apply rule 4 or rule 9.

# 3.2.4 Decision Table Engines

Even though decision tables are deliberately declarative, they have a structure sufficiently rigorous to support a decision table engine. The input to such a decision table execution engine would be all the information needed to complete the condition entries of a rule. The actions in that rule are then the ones that would be executed. One problem: there is no easy way to control the sequence of executed actions. This could be resolved by using integer entries instead of simple Xs to indicate the