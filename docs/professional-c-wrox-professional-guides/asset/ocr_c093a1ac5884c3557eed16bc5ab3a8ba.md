| OPERATOR | NAME OR CATEGORY | METHOD OR GLOBAL FRIEND FUNCTION | WHEN TO OVERLOAD | SAMPLE PROTOTYPE |
|---|---|---|---|---|
| operator& | Address-of operator | N/A | Never | N/A |
| operator->* | Dereference pointer-to-member | N/A | Never | N/A |
| operator, | Comma operator | N/A | Never | N/A |

# C++11 Rvalue References

Chapter 9 discusses the new C++11 concept called _rvalue references_, written as `&&` instead of the normal lvalue references, `&`. They are demonstrated in Chapter 9 by defining _move assignment operators_, which are used by the compiler in contexts where the second object is a temporary object that will be destroyed after the assignment. The normal assignment operator from the preceding table has the following prototype:

```
T& operator=(const T&);
```

The move assignment operator has almost the same prototype, but uses an rvalue reference. It will modify the argument so it cannot be passed as `const`. Details are explained in Chapter 9:

```
T& operator=(T&&);
```

The preceding table does not include sample prototypes with rvalue reference semantics. However, for most operators it can make sense to write a version using normal lvalue references and a version using rvalue references, but whether it makes sense depends on implementation details of your class. The `operator=` is one example from Chapter 9. Another example is `operator+` to prevent unnecessary memory allocations. The `std::string` class for example implements an `operator+` using rvalue references as follows (simplified):

```
string operator+(string& lhs, string& rhs);
```

The implementation of this operator will reuse memory of one of the arguments because they are being passed as rvalue references, meaning both are temporary objects that will be destroyed when `operator+` is finished. The implementation of the preceding `operator+` has the following effect:

```
return std::move(lhs.append(rhs));
```

or

```
return std::move(rhs.insert(0, lhs));
```