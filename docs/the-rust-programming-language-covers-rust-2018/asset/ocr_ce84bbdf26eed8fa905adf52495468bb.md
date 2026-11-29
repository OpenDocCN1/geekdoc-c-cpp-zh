Table B-2: (continued)
| Symbol | Explanation |
| :--- | :--- |
| `r"…"`, `r#"…"#`, `r##"…"##`, etc. | Raw string literal; escape characters not processed |
| `b"…"` | Byte string literal; constructs a `[u8]` instead of a `String` |
| `br"…"`, `b##"…"#`, `b##"…"##`, etc. | Raw byte string literal; combination of raw and byte string literal |
| `'…'` | Character literal |
| `b'…'` | ASCII byte literal |
| `|…| expr` | Closure |
| `!` | Always empty bottom type for diverging functions |
| `-` | "Ignored" pattern binding; also used to make integer literals readable |

Table B-3 shows symbols that appear in the context of a path through the module hierarchy to an item.

Table B-3: Path-Related Syntax
| Symbol | Explanation |
| :--- | :--- |
| `ident::ident` | Namespace path |
| `::path` | Path relative to the crate root (i.e., an explicitly absolute path) |
| `self::path` | Path relative to the current module (i.e., an explicitly relative path) |
| `super::path` | Path relative to the parent of the current module |
| `type::ident`, `<type as trait>::ident` | Associated constants, functions, and types |
| `<type>::...` | Associated item for a type that cannot be directly named (e.g., `<&T>::...`, `[T]::...`, etc.) |
| `trait::method(…)` | Disambiguating a method call by naming the trait that defines it |
| `type::method(…)` | Disambiguating a method call by naming the type for which it's defined |
| `<type as trait>::method(…)` | Disambiguating a method call by naming the trait and type |

Table B-4 shows symbols that appear in the context of using generic type parameters.