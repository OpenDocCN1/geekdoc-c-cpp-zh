| Category | Operators | Associativity |
|---|---|---|
| Assignment | = | Right to left |
| | += -= | Right to left |
| | *= /= %= | Right to left |
| | <<= >>= | Right to left |
| | &= ^= |= | Right to left |
| Comma | , | Left to Right |

Figure B.1. Precedence and Associativity of operators.

Note the following important points about precedence and associativity table shown in Figure B.1:

+   (a) Precedence and associativity of operators is pre-decided. We cannot change them.
+   
+   (b) The table lists the C operators in decreasing order of their precedence, i.e., postfix increment/decrement operators have the highest precedence, whereas comma operator has the lowest precedence.
+   
+   (c) If several operators occur within the same group (box) they enjoy equal priority. For example, <, <=, > and >= belong to the same box, hence have equal priority.
+   
+   (d) The comma used in a function call is not the same as the comma operator (often called sequential-evaluation operator).
+   
+   (e) When several operators of same precedence appear in an expression, evaluation proceeds according to associativity of operators.
+   
+   (f) If an expression includes more than one *, &, ], or ^ operator then the direction of evaluation does not affect the results.

For example, in the expression a = 3 * 5 + 6 * 7, whether 3 * 5 is done first and 6 * 7 is done next, or the other way round, does not affect the result of the expression. Same is the case with following expressions:

```
b = 3 + 5 + 6 + 7;
c = 23 | 43 | 56;
d = a && b && c;
```