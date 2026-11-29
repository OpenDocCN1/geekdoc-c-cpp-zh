| Name, ID | Normal Close | LongEEUC-2 |
| :--- | :--- | :--- |
| Description | A fully open door is closed with a control device signal | |
| Preconditions | s1: Door is open | — |
| — | Event Sequence | |
| — | Inputs | Outputs |
| — | 1. e1: Control device signal | 2. a1: Start drive motor down |
| — | 3. e2: End of down track reached | 4. a3: Stop drive motor |
| Postconditions | s2: Door is closed | — |
| Events used | e1, e2 | a1, a3 |

| Name, ID | Open with Intermediate Stop | LongEEUC-3 |
| :--- | :--- | :--- |
| Description | A fully closed door is opened with a control device signal, then stopped, then started again. | |
| Preconditions | s2: Door is closed | — |
| — | Event Sequence | |
| — | Inputs | Outputs |
| — | 1. e1: Control device signal | 2. a2: Start drive motor up |
| — | 3. e1: Control device signal | 4. a3: Stop drive motor |
| — | 5. e1: Control device signal | 6. a2: Start drive motor up |
| — | 7. e3: End of up track reached | 8. a3: Stop drive motor |
| Postconditions | s1: Door is open | — |
| Events used | e1, e3 | a2, a3 |

| Name, ID | Close with Intermediate Stop | LongEEUC-4 |
| :--- | :--- | :--- |
| Description | A fully open door is closed with a control device signal, then stopped, then started again. | |
| Preconditions | s1: Door is open | — |
| — | Event Sequence | |
| — | Inputs | Outputs |
| — | 1. e1: Control device signal | 2. a1: Start drive motor down |
| — | 3. e1: Control device signal | 4. a3: Stop drive motor |