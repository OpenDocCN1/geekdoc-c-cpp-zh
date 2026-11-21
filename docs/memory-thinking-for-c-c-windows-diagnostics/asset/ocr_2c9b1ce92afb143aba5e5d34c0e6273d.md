# Memory Dereference Layout

| Address | Value | Address | Value | Value |
| :--- | :--- | :--- | :--- | :--- |
| 2ab1009: | 2ab1008 | 2ab1009: | 2ab1008 | 2ab1010 |
| 2ab1004: | ffffffff | 2ab1004: | ffffffff | ???????? |
| 2ab1008: | 2ab1010 | 2ab1008: | 2ab1010 | 00000000 |
| 2ab100c: | 2ab100c | 2ab100c: | 2ab100c | 2ab100c |
| 2ab1010: | 00000000 | 2ab1010: | 00000000 | ???????? |
| 2ab1014: | 00002000 | 2ab1014: | 00002000 | ???????? |

For a 2-column format, a debugger command may interpret the second column as a pointer. In such a case, the third column is a value from a pointer dereference. Also, notice a case when a pointer points to itself.