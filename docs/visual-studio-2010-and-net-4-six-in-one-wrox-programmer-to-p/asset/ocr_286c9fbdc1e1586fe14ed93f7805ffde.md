# # Operators

Tables 25-6, 25-7, and 25-8 summarize selected function, bitwise arithmetic, and logical operators.

### TABLE 25-6: Function Operators

| OPERATOR | EXAMPLE | TYPE | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| `|>` | `a |> f` | `'A -> ('A -> 'B) -> 'B` | Applies `f` to `a`. |
| `>>` | `(f >> g) a` | `('A -> 'B) -> ('B -> 'C) -> 'A -> 'C` | Applies `f` to `a`, then `g` to the result. Equivalent to `g (f (a))`. |
| `<<` | `(f << g) a` | `('A -> 'B) -> ('C -> 'A) -> 'C -> 'B` | Applies `g` to `a`, then `f` to the result. Equivalent to `f (g (a))`. |

### TABLE 25-7: Bitwise Arithmetic Operators

| OPERATOR | EXAMPLE | RESULT | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| `&&&` | `0b001 &&& 0b111` | `0b001` | Bitwise AND |
| `|||` | `0b001 ||| 0b111` | `0b111` | Bitwise OR |
| `^^^` | `0b001 ^^^ 0b111` | `0b110` | Bitwise EXCLUSIVE OR |
| `~~~` | `~~~0x100` | `0xFFFFFeff` | Bitwise negation |
| `<<<` | `0b001 <<< 2` | `0b100` | Left shift |
| `>>>` | `0b100 >>> 2` | `0b001` | Right shift |

Logical operators implement the usual shortcut logic, in `a && b` and `a || b`, `b` is not evaluated if `a` is false and `true`, respectively.

### TABLE 25-8: Boolean Operators

| OPERATOR | EXAMPLE | RESULT | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| `&&` | `true && false` | `false` | Logical AND |
| `||` | `true || false` | `true` | Logical "OR" |
| `not` | `not true` | `false` | Logical negation |

Relational operators are standard, but do note the `<>` operator. Table 25-9 summarizes relational operators.