| Operator | Operands | Description | Example | A | Ovl |
|---|---|---|---|---|---|
| ( ) | two | C-style type cast | ( type ) expr | R | N b |
| ->* | two | Member ptr selector via ptr | ptr->*ptrToMember | L | M |
| .* | two | Member ptr selector via obj | obj.*ptrToMember | L | N |
| * | two | Multiply | expr1 * expr2 | L | Y |
| / | two | Divide | expr1 / expr2 | L | Y |
| % | two | Remainder | expr1 % expr2 | L | Y |
| + | two | Add | expr1 + expr2 | L | Y |
| - | two | Subtract | expr1 - expr2 | L | Y |
| << | two | Bitwise left shift | expr1 << shiftAmt | L | Y |
| >> | two | Bitwise right shift | expr1 >> shiftAmt | L | Y |
| < | two | Less than | expr1 < expr2 | L | Y |
| <= | two | Less or equal | expr1 <= expr2 | L | Y |
| > | two | Greater | expr1 > expr2 | L | Y |
| >= | two | Greater or equal | expr1 >= expr2 | L | Y |
| == | two | Equals * | expr1 == expr2 | L | Y |
| != | two | Not equal | expr1 != expr2 | L | Y |
| & | two | Bitwise AND | expr1 & expr2 | L | Y |
| ^ | two | Bitwise XOR (exclusive OR) | expr1 ^ e2 | L | Y |
| | | two | Bitwise OR (inclusive OR) | expr1 | expr2 | L | Y |
| && | two | Logical AND | expr1 && expr2 | L | Y |
| || | two | Logical OR | expr1 || expr2 | L | Y |
| = | two | Assign | expr1 = expr2 | R | Y |
| *= | two | Multiply and assign | expr1 *= expr2 | R | Y |
| /= | two | Divide and assign | expr1 /= expr2 | R | Y |
| %= | two | Modulo and assign | expr1 %= expr2 | R | Y |
| += | two | Add and assign | expr1 += expr2 | R | Y |
| -= | two | Subtract and assign | expr1 -= expr2 | R | Y |
| <<= | two | Left shift and assign | expr1 <<= expr2 | R | Y |
| >>= | two | Right shift and assign | expr1 >>= expr2 | R | Y |
| &= | two | And and assign | expr1 &= expr2 | R | Y |
| |= | two | Inclusive or and assign | expr1 |= expr2 | R | Y |