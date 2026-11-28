# # Numeric Types and Operations (NUM)

# ## Rules

| Rule | Page |
| :--- | :--- |
| NUM00-J. Detect or prevent integer overflow | 106 |
| NUM01-J. Do not perform bitwise and arithmetic operations on the same data | 114 |
| NUM02-J. Ensure that division and modulo operations do not result in divide-by-zero errors | 119 |
| NUM03-J. Use integer types that can fully represent the possible range of unsigned data | 121 |
| NUM04-J. Do not use floating-point numbers if precise computation is required | 122 |
| NUM05-J. Do not use denormalized numbers | 125 |
| NUM06-J. Use the `strictfp` modifier for floating-point calculation consistency across platforms | 128 |
| NUM07-J. Do not attempt comparisons with NaN | 132 |
| NUM08-J. Check floating-point inputs for exceptional values | 134 |
| NUM09-J. Do not use floating-point variables as loop counters | 136 |
| NUM10-J. Do not construct `BigDecimal` objects from floating-point literals | 138 |
| NUM11-J. Do not compare or inspect the string representation of floating-point values | 139 |
| NUM12-J. Ensure conversions of numeric types to narrower types do not result in lost or misinterpreted data | 141 |
| NUM13-J. Avoid loss of precision when converting primitive integers to floating-point | 146 |