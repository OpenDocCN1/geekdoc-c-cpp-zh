| Name, ID | Normal Close | EEUC-2b |
| :--- | :--- | :--- |
| Description | A closing door reaches the end of the down track. | |
| Preconditions | s5: Door is Closing | — |
| — | \multicolumn{2}{c}{Event Sequence} |
| — | Inputs | Outputs |
| — | 1. e2: end of down track reached | 2. a3: stop drive motor |
| Postconditions | s2: Door is closed | — |
| Events Used | e2 | a3 |

9.3.2.2.2.1 Use Case/Event Incidence (Second Try)

As before, we need a set of use cases that “covers” the input events and output actions; the incidence matrix in Table 9.3 shows that the second try use cases satisfy this criterion.

The narrative descriptions of the second try use cases are repeated here. Table 9.4 contains the pre- and postconditions of these use cases.

# Table 9.3 Incidence Matrix for the Second Try Use Cases

| EEUC- | e1 | e2 | e3 | e4 | | a1 | a2 | a3 | a4 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1a | x | | | | | | x | | |
| 1b | | | x | | | | | X | |
| 2a | x | | | | | x | | | |
| 2b | | x | | | | | | X | |
| 3 | x | | | | | | | X | |
| 4 | x | | | | | x | | | |
| 5 | x | | | | | | | X | |
| 6 | x | | | | | | x | | |
| 7 | | | x | | | | | | X |