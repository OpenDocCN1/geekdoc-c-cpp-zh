# Visibility and Atomicity (VNA)

# Rules

| Rule | Page |
| :--- | :--- |
| VNA00-J. Ensure visibility when accessing shared primitive variables | 302 |
| VNA01-J. Ensure visibility of shared references to immutable objects | 306 |
| VNA02-J. Ensure that compound operations on shared variables are atomic | 309 |
| VNA03-J. Do not assume that a group of calls to independently atomic methods is atomic | 317 |
| VNA04-J. Ensure that calls to chained methods are atomic | 323 |
| VNA05-J. Ensure atomicity when reading and writing 64-bit values | 328 |

# Risk Assessment Summary

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VNA00-J | medium | probable | medium | P8 | L2 |
| VNA01-J | low | probable | medium | P4 | L3 |
| VNA02-J | medium | probable | medium | P8 | L2 |

Continued