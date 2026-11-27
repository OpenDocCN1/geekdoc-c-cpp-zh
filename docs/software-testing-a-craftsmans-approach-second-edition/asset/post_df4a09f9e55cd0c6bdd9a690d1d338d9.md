
### Table 7.3 Refined Decision Table for the Triangle Problem

| c1: a<b+c? | F | T | T | T | T | T | T | T | T | T | T |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| c2: b<a+c? | — | F | T | T | T | T | T | T | T | T | T |
| c3: c<a+b? | — | — | F | T | T | T | T | T | T | T | T |
| c4: a = b? | — | — | — | T | T | T | T | T | F | F | F |
| c5: a = c? | — | — | — | T | T | F | F | T | T | F | F |
| c6: b = c? | — | — | — | T | F | T | F | T | F | T | F |
| a1: Not a triangle | X | X | X | | | | | | | | |
| a2: Scalene | | | | | | | | | | | X |
| a3: Isosceles | | | | | | | X | | X | X | |
| a4: Equilateral | | | | X | | | | | | | |
| a5: Impossible | | | | | X | X | | X | | | |

3, 4, and 6, if two pairs of integers are equal, by transitivity, the third pair must be equal; thus, the negative entry makes these rules impossible.

The decision table in 7.3 illustrates another consideration related to technique: the choice of conditions can greatly expand the size of a decision table. Here, we expanded the old condition (c1: a, b, c form a triangle?) to a more detailed view of the three inequalities of the triangle property. If any one of these fails, the three integers do not constitute sides of a triangle. We could expand this still further because in two ways an inequality could fail: one side could equal the sum of the other two, or it could be strictly greater.

When conditions refer to equivalence classes, decision tables have a characteristic appearance. Conditions in the decision table in 7.4 are from the NextDate Problem; they refer to the mutually exclusive possibilities for the month variable. Because a month is in exactly one equivalence class, we cannot ever have a rule in which two entries are true. The don't care entries (—) really mean "must be false." Some decision table aficionados use the notation F! to make this point.

Use of don't care entries has a subtle effect on the way in which complete decision tables are recognized. For limited entry decision tables, if n conditions exist, there must be 2^n rules. When don't care entries really indicate that the condition is irrelevant, we can develop a rule count as follows. Rules in which no don't care entries occur count as one rule. Each don't care entry in a rule doubles the count of that rule. The rule counts for the decision table in Table 7.3 are shown below in 7.5. Notice that the sum of the rule counts is 64 (as it should be).

### Table 7.4 Decision Table with Mutually Exclusive Conditions

| Conditions | R1 | R2 | R3 |
| :--- | :--- | :--- | :--- |
| c1: month in M1? | T | — | — |
| c2: month in M2? | — | T | — |
| c3: month in M3? | — | — | T |
| a1 | | | |
| a2 | | | |
| a3 | | | |

### Table 7.5 Decision Table for Table 7.3 with Rule Counts

| c1: a<b+c? | F | T | T | T | T | T | T | T | T | T | T |
| c2: b<a+c? | — | F | T | T | T | T | T | T | T | T | T |
| c3: c<a+b? | — | — | F | T | T | T | T | T | T | T | T |
| c4: a = b? | — | — | — | T | T | T | T | T | F | F | F |
| c5: a = c? | — | — | — | T | T | F | F | T | T | F | F |
| c6: b = c? | — | — | — | T | F | T | F | T | F | T | F |
| Rule Count | 32 | 16 | 8 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| a1: Not a triangle | X | X | X | | | | | | | | |
| a2: Scalene | | | | | | | X | | X | X | X |
| a3: Isosceles | | | | X | | | | | | | |
| a4: Equilateral | | | | | X | X | | X | | | |
| a5: Impossible | | | | | | | | | | | |

### Table 7.6 Rule Counts for a Decision Table with Mutually Exclusive Conditions

| Conditions | R1 | R2 | R3 |
| :--- | :--- | :--- | :--- |
| c1: month in M1 | T | — | — |
| c2: month in M2 | — | T | — |
| c3: month in M3 | — | — | T |
| Rule Count | 4 | 4 | 4 |
| a1 | | | |

If we applied this simplistic algorithm to the decision table in 7.4, we get the rule counts shown in 7.6.

We should only have eight rules, so we clearly have a problem. To see where the problem lies, we expand each of the three rules, replacing the “—” entries with the T and F possibilities, as shown in 7.7.

Notice that we have three rules in which all entries are T: rules 1.1, 2.1, and 3.1. We also have two rules with T, T, F entries: rules 1.2 and 2.2. Similarly, rules 1.3 and 3.2 are identical; so are rules 2.3 and 3.3. If we delete the repetitions, we end up with seven rules; the missing rule is the one in which all conditions are false. The result of this process is shown in 7.8. The impossible rules are also shown.

The ability to recognize (and develop) complete decision tables puts us in a powerful position with respect to redundancy and inconsistency. The decision

### Table 7.7 Expanded Version of Table 7.6

| Conditions | 1.1 | 1.2 | 1.3 | 1.4 | 2.1 | 2.2 | 2.3 | 2.4 | 3.1 | 3.2 | 3.3 | 3.4 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| c1: mo. in M1 | T | T | T | T | T | T | F | F | T | T | F | F |
| c2: mo. in M2 | T | T | F | F | T | T | T | T | T | F | F | F |
| c3: mo. in M3 | T | F | T | F | T | F | T | F | T | T | T | T |
| Rule Count | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| a1 | | | | | | | | | | | | |

### Table 7.8 Mutually Exclusive Conditions with Impossible Rules

| | 1.1 | 1.2 | 1.3 | 1.4 | 2.3 | 2.4 | 3.4 |
|---|---|---|---|---|---|---|---|
| c1: mo. in M1 | T | T | T | T | F | F | F |
| c2: mo. in M2 | T | T | F | F | T | T | F |
| c3: mo. in M3 | T | F | T | F | T | F | T |
| Rule Count | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| a1: Impossible | X | X | X | | X | | X |

### Table 7.9 A Redundant Decision Table

| Conditions | 1–4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|
| c1 | T | F | F | F | F | T |
| c2 | – | T | T | F | F | F |
| c3 | – | T | F | T | F | F |
| a1 | X | X | X | – | – | X |
| a2 | – | X | X | X | – | – |
| a3 | X | – | X | X | X | X |

table in 7.9 is redundant — three conditions and nine rules exist. (Rule 9 is identical to rule 4.)

Notice that the action entries in rule 9 are identical to those in rules 1 – 4. As long as the actions in a redundant rule are identical to the corresponding part of the decision table, we do not have much of a problem. If the action entries are different, as they are in 7.10, we have a bigger problem.

If the decision table in 7.10 were to process a transaction in which c1 is true and both c2 and c3 are false, both rules 4 and 9 apply. We can make two observations:

- 1. Rules 4 and 9 are inconsistent.
- 2. The decision table is nondeterministic.

Rules 4 and 9 are inconsistent because the action sets are different. The whole table is nondeterministic because there is no way to decide whether to apply rule 4 or rule 9. The bottom line for testers is that care should be taken when don’t care entries are used in a decision table.

### Table 7.10 An Inconsistent Decision Table

| Conditions | 1–4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|
| c1 | T | F | F | F | F | T |
| c2 | – | T | T | F | F | F |
| c3 | – | T | F | T | F | F |
| a1 | X | X | X | – | – | – |
| a2 | – | X | X | X | – | X |
| a3 | X | – | X | X | X | – |

| Case ID | a | b | c | Expected Output |
|---|---|---|---|---|
| DT1 | 4 | 1 | 2 | Not a Triangle |
| DT2 | 1 | 4 | 2 | Not a Triangle |
| DT3 | 1 | 2 | 4 | Not a Triangle |
| DT4 | 5 | 5 | 5 | Equilateral |
| DT5 | ? | ? | ? | Impossible |
| DT6 | ? | ? | ? | Impossible |
| DT7 | 2 | 2 | 3 | Isosceles |
| DT8 | ? | ? | ? | Impossible |
| DT9 | 2 | 3 | 2 | Isosceles |
| DT10 | 3 | 2 | 2 | Isosceles |
| DT11 | 3 | 4 | 5 | Scalene |

## 7.2 Test Cases for the Triangle Problem

Using the decision table in 7.3, we obtain 11 functional test cases: three impossible cases, three ways to fail the triangle property, one way to get an equilateral triangle, one way to get a scalene triangle, and three ways to get an isosceles triangle (see Table 7.11). If we extended the decision table to show both ways to fail an inequality, we would pick up three more test cases (where one side is exactly the sum of the other two). Some judgment is required in this case because of the exponential growth of rules. In this case, we would end up with many more don’t care entries and more impossible rules.

## 7.3 Test Cases for the NextDate Function

The NextDate function was chosen because it illustrates the problem of dependencies in the input domain. This makes it a perfect example for decision table-based testing, because decision tables can highlight such dependencies. Recall that, in Chapter 6, we identified equivalence classes in the input domain of the NextDate function. One of the limitations we found in Chapter 6 was that indiscriminate selection of input values from the equivalence classes resulted in “strange” test cases, such as finding the next date to June 31, 1812. The problem stems from the presumption that the variables are independent. If they are, a Cartesian product of the classes makes sense. When logical dependencies exist among variables in the input domain, these dependencies are lost (suppressed is better) in a Cartesian product. The decision table format lets us emphasize such dependencies using the notion of the “impossible action” to denote impossible combinations of conditions. In this section, we will make three tries at a decision table formulation of the NextDate function.

### 7.3.1 First Try

Identifying appropriate conditions and actions presents an opportunity for craftsmanship. Suppose we start with a set of equivalence classes close to the one we used in Chapter 6.
