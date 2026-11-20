# Store-Buffer Example: With Store Buffer (Not SC)

| Core 1 Code | Core 1 Store Buffer | Core 2 Code | Core 2 Store Buffer | Memory x | Memory y |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `x = 1;` | write 1 to x pending | | | 0 | 0 |
| | no change | `y = 1;` | write 1 to y pending | 0 | 0 |
| `a = y;`<br>`// a = 0;` | no change | | no change | 0 | 0 |
| | no change | `b = x;`<br>`// b = 0;` | no change | 0 | 0 |
| | write 1 to x completed | | | no change | 1 | 0 |
| | | | | write 1 to y completed | 1 | 1 |

+   The execution of the program results in a and b **both** being 0, which *violates SC*.

+   The program behaves as if the lines of code in each thread were *reordered* (i.e., reversed), yielding: a = y; b = x; x = 1; y = 1;.

+   A store buffer (or cache) must be avoided, *if SC is to be maintained*.