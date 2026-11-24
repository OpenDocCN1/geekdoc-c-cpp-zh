# BINARY OPERATORS

Note: All operators in the right column are assignment operators.

| Operator | Syntax | Description |
| :--- | :--- | :--- |
| = | --and-= = | Constant assignment (CON blocks) |
| := | --and- := | Variable assignment (PUB/PRI blocks) |
| + | --or- += | Add |
| - | --or- -= | Subtract |
| * | --or- *= | Multiply and return lower 32 bits (signed) |
| ** | --or- **= | Multiply and return upper 32 bits (signed) |
| / | --or- /= | Divide (signed) |
| // | --or- //= | Modulus (signed) |
| ## | --or- ##= | Limit minimum (signed) |
| <# | --or- <#= | Limit maximum (signed) |
| -> | --or- ->= | Shift arithmetic right |
| << | --or- <<= | Bitwise: Shift left |
| >> | --or- >>= | Bitwise: Shift right |
| <- | --or- <-= | Bitwise: Rotate left |
| -> | --or- ->= | Bitwise: Rotate right |
| >< | --or- ><= | Bitwise: Reverse |
| & | --or- &= | Bitwise: AND |
| | | --or- |= | Bitwise: OR |
| ^ | --or- ^= | Bitwise: XOR |
| AND | --or- AND= | Boolean: AND (promotes non-0 to -1) |
| OR | --or- OR= | Boolean: OR (promotes non-0 to -1) |
| == | --or- == | Boolean: Is equal |
| <> | --or- <> | Boolean: Is not equal |
| < | --or- <= | Boolean: Is less than (signed) |
| > | --or- >= | Boolean: Is greater than (signed) |
| <= | --or- <= = | Boolean: Is equal or less (signed) |
| >= | --or- >= = | Boolean: Is equal or greater (signed) |