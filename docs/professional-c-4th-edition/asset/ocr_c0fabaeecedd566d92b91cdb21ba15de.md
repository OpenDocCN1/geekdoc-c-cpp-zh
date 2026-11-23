| OPERATOR | NAME OR CATEGORY | METHOD OR GLOBAL FUNCTION | WHEN TO OVERLOAD | SAMPLE PROTOTYPE |
| :--- | :--- | :--- | :--- | :--- |
| `operator*` `operator->` | Dereferencing operators | Method recommended for `operator*` Method required for `operator->` | Useful for smart pointers | `E& operator*() const;` `E* operator->() const;` |
| `operator&` | Address-of operator | N/A | Never | N/A |
| `operator->*` | Dereference pointer-to-member | N/A | Never | N/A |
| `operator,` | Comma operator | N/A | Never | N/A |

# Rvalue References

Chapter 9 discusses rvalue references, written as `&&` instead of the normal lvalue references, `&`. They are demonstrated in Chapter 9 by defining move assignment operators, which are used by the compiler in cases where the second object is a temporary object that will be destroyed after the assignment. The normal assignment operator from the preceding table has the following prototype:

```
T& operator=(const T&);
```

The move assignment operator has almost the same prototype, but uses an rvalue reference. It modifies the argument so it cannot be passed as const. See Chapter 9 for details.

```
T& operator=(T&&);
```

The preceding table does not include sample prototypes with rvalue reference semantics. However, for most operators it can make sense to write both a version using normal lvalue references and a version using rvalue references. Whether it makes sense depends on implementation details of your class. The `operator=` is one example from Chapter 9. Another example is `operator+` to prevent unnecessary memory allocations. The `std::string` class from the Standard Library, for example, implements an `operator+` using rvalue references as follows (simplified):

```
string operator+(string& lhs, string& rhs);
```