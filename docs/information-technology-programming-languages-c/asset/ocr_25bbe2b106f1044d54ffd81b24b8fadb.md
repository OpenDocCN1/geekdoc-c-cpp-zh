| Expression | Return type | Pre/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `is >> v` | reference to the type of `is` | With `is.fmtflags` set to `ios_base::dec`, sets `v`'s state as determined by reading its textual representation from `is`. If bad input is encountered, ensures that `v`'s state is unchanged by the operation and calls `is.setstate(ios::failbit)` (which may throw `ios::failure` (30.5.5.4)). If a textual representation written via `os << x` was subsequently read via `is >> v`, then `x == v` provided that there have been no intervening invocations of `x` or of `v`. Requires: `is` provides a textual representation that was previously written using an output stream whose imbued locale was the same as that of `is`, and whose type's template specialization arguments `charT` and `traits` were respectively the same as those of `is`. Postconditions: The `is.fmtflags` are unchanged. | O(size of state) |

5 E shall meet the requirements of `CopyConstructible` (Table 24) and `CopyAssignable` (Table 26) types. These operations shall each be of complexity no worse than O(size of state).

# 29.6.1.5 Random number engine adaptor requirements [rand.req.adapt]

1 A random number engine adaptor (commonly shortened to adaptor) a of type A is a random number engine that takes values produced by some other random number engine, and applies an algorithm to those values in order to deliver a sequence of values with different randomness properties. An engine b of type B adapted in this way is termed a base engine in this context. The expression a.base() shall be valid and shall return a const reference to a's base engine.

+   2 The requirements of a random number engine type shall be interpreted as follows with respect to a random number engine adaptor type.

```
A : A();
```

+   3 Effects: The base engine is initialized as if by its default constructor.

```
bool operator==(const A& a1, const A& a2);
```

+   4 Returns: true if a1's base engine is equal to a2's base engine. Otherwise returns false.

```
A::A(result_type s);
```

+   5 Effects: The base engine is initialized with s.