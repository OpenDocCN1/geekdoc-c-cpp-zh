| Operator | Meaning |
|---|---|
| <<= | Left shift assignment |
| >>= | Right shift assignment |
| &= | Bitwise AND assignment |
| |= | Bitwise inclusive OR assignment |
| ^= | Bitwise exclusive OR assignment |
| Throw | Throw an exception |
| , | Comma |

After discussing operator precedence in C++, let's now focus on the associativity of operators which is important to completely understand the evaluation of operators in a statement.

# Operator Associativity

Operators are associated in an expression either on the left or right of the expression; in C++, this is called associativity. When several operators of the same level are used in an expression, then the C++ compiler executes the operators on the basis of their associativity. For example, as multiplication and division operators, having same precedence, associate from left to right, therefore in the expression 12 / 6 * 4, the C++ compiler will apply the left hand operator first which is /. Table 14 discusses the associativity of all the operators in the C++ language:

| Operator | Meaning | Associativity |
|---|---|---|
| :: | Scope Resolution | None |
| .* | Member selection (object) | Left to right |
| -> | Member selection (pointer) | Left to right |
| ++ | Postfix increment | None |
| -- | Postfix decrement | None |
| [] | Array subscript | Left to right |
| () | Function call | Left to right |
| ( ) | Conversion | None |
| typeid() | type name | None |
| const_cast | Type cast ( conversion) | None |
| dynamic_cast | Type cast ( conversion) | None |
| reinterpret_cast | Type cast ( conversion) | None |
| static_cast | Type cast ( conversion) | None |
| Sizeof | Size of object | None |
| sizeof | Size of type | None |
| ++ | Prefix increment | None |
| -- | Prefix decrement | None |