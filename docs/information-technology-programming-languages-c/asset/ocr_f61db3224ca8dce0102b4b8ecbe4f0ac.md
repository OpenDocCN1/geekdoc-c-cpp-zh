# Table 23 — MoveConstructible requirements

| Expression | Post-condition |
| :--- | :--- |
| `T u = rv;` | u is equivalent to the value of rv before the construction |
| `T(rv)` | T(rv) is equivalent to the value of rv before the construction |
| rv's state is unspecified. [Note: rv must still meet the requirements of the library component that is using it. The operations listed in those requirements must work as specified whether rv has been moved from or not. — end note] | |

# Table 24 — CopyConstructible requirements (in addition to MoveConstructible)

| Expression | Post-condition |
| :--- | :--- |
| `T u = v;` | the value of v is unchanged and is equivalent to u |
| `T(v)` | the value of v is unchanged and is equivalent to T(v) |

# Table 25 — MoveAssignable requirements

| Expression | Return type | Return value | Post-condition |
| :--- | :--- | :--- | :--- |
| `t = rv` | T& | t | If t and rv do not refer to the same object, t is equivalent to the value of rv before the assignment |
| rv's state is unspecified. [Note: rv must still meet the requirements of the library component that is using it, whether or not t and rv refer to the same object. The operations listed in those requirements must work as specified whether rv has been moved from or not. — end note] | | | |

# Table 26 — CopyAssignable requirements (in addition to MoveAssignable)

| Expression | Return type | Return value | Post-condition |
| :--- | :--- | :--- | :--- |
| `t = v` | T& | t | t is equivalent to v, the value of v is unchanged |

# Table 27 — Destructible requirements

| Expression | Post-condition |
| :--- | :--- |
| `u.~T()` | All resources owned by u are reclaimed, no exception is propagated. |

+   2 An object t is swappable with an object u if and only if:
+   (2.1) — the expressions swap(t, u) and swap(u, t) are valid when evaluated in the context described below, and
+   (2.2) — these expressions have the following effects:
+   (2.2.1) — the object referred to by t has the value originally held by u and
+   (2.2.2) — the object referred to by u has the value originally held by t.