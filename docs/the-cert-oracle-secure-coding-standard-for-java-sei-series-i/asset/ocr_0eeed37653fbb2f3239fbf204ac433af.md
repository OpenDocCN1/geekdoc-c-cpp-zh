# Thread-Safety Miscellaneous (TSM)

# Rules

| Rule | Page |
| :--- | :--- |
| TSM00-J. Do not override thread-safe methods with methods that are not thread-safe | 442 |
| TSM01-J. Do not let the this reference escape during object construction | 445 |
| TSM02-J. Do not use background threads during class initialization | 454 |
| TSM03-J. Do not publish partially initialized objects | 459 |

# Risk Assessment Summary

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TSM00-J | low | probable | medium | P4 | L3 |
| TSM01-J | medium | probable | high | P4 | L3 |
| TSM02-J | low | probable | high | P2 | L3 |
| TSM03-J | medium | probable | medium | P8 | L2 |