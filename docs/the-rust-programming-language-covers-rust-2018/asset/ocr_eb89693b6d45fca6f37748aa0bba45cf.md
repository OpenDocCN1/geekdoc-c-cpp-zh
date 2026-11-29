| Operator | Example | Explanation | Overloadable? |
|---|---|---|---|
| `;` | `expr;` | Statement and item terminator |
| `;` | `[...; ] len` | Part of fixed-size array syntax |
| `<<` | `expr << expr` | Left-shift | `Shl` |
| `<<=` | `var <<= expr` | Left-shift and assignment | `ShlAssign` |
| `<` | `expr < expr` | Less than comparison | `PartialOrd` |
| `<=` | `expr <= expr` | Less than or equal to comparison | `PartialOrd` |
| `=` | `var = expr, ident = type` | Assignment/equivalence |
| `==` | `expr == expr` | Equality comparison | `PartialEq` |
| `>` | `pat > expr` | Part of match arm syntax |
| `>` | `expr > expr` | Greater than comparison | `PartialOrd` |
| `>=` | `expr >= expr` | Greater than or equal to comparison | `PartialOrd` |
| `>>` | `expr >> expr` | Right-shift | `Shr` |
| `>>=` | `var >>= expr` | Right-shift and assignment | `ShrAssign` |
| `@` | `ident @ pat` | Pattern binding |
| `^` | `expr ^ expr` | Bitwise exclusive OR | `BitXor` |
| `^=` | `var ^= expr` | Bitwise exclusive OR and assignment | `BitXorAssign` |
| `\|` | `pat \| pat` | Pattern alternatives |
| `\|` | `expr \| expr` | Bitwise OR | `BitOr` |
| `\|=` | `var \|= expr` | Bitwise OR and assignment | `BitOrAssign` |
| `\|\|` | `expr \|\| expr` | Logical OR |
| `?` | `expr?` | Error propagation |

# Non-operator Symbols

The following tables contain all non-letters that don’t function as operators; that is, they don’t behave like a function or method call.

Table B-2 shows symbols that appear on their own and are valid in a variety of locations.

**Table B-2: Stand-Alone Syntax**
| Symbol | Explanation |
|---|---|
| `'ident` | Named lifetime or loop label |
| `'...u8, '...i32, '...f64, '...usize, etc.` | Numeric literal of specific type |
| `"..."` | String literal |

(continued)