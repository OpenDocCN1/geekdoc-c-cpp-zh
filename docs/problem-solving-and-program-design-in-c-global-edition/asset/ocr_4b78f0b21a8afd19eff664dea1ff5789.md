logical complement (negation) the complement of a condition has the value 1 (true) when the condition's value is 0 (false), the complement of a condition has the value 0 (false) when the condition's value is nonzero (true)

The third logical operator, ! (not), has a single operand and yields the logical complement, or negation, of its operand (that is, if the variable positive is nonzero (true), !positive is 0 (false) and vice versa). The logical expression

```
! ( 0 <= n && n <= 100 )
```

is the complement of the last expression in the list above. It evaluates to 1 (true) when n does not lie between 0 and 100 inclusive.

Table 4.3 shows that the && operator (and) yields a true result only when both its operands are true. Table 4.4 shows that the || operator (or) yields a false result only when both its operands are false. Table 4.5 shows the ! operator (not).

Tables 4.3 through 4.5 show that the result is always 0 or 1 when C evaluates a logical expression. However, C accepts any nonzero value as a representation of true. For now, we will always use the integer 1 when we need the value true, but knowing how C really views logical expressions will help you understand why some common mistakes that you may make will not be seen by the C compiler as syntax errors.

| operand1 | operand2 | operand1 && operand2 |
|---|---|---|
| nonzero (true) | nonzero (true) | 1 (true) |
| nonzero (true) | 0 (false) | 0 (false) |
| 0 (false) | nonzero (true) | 0 (false) |
| 0 (false) | 0 (false) | 0 (false) |

| operand1 | operand2 | operand1 || operand2 |
|---|---|---|
| nonzero (true) | nonzero (true) | 1 (true) |
| nonzero (true) | 0 (false) | 1 (true) |
| 0 (false) | nonzero (true) | 1 (true) |
| 0 (false) | 0 (false) | 0 (false) |

| operand1 | !operand1 |
|---|---|
| nonzero (true) | 0 (false) |
| 0 (false) | 1 (true) |