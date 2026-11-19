# 19.1.1 Table of Operators

TABLE 19.2 C++ Operators

| Operator | Operands | Description | Example | A | Ovl |
| :--- | :--- | :--- | :--- | :--- | :--- |
| :: | one | Global Scope Resolution | :: name | R | N |
| :: | two | class/namespace scope resolution | className::memberName | L | N |
| -> | two | Member selector via ptr | ptr->memberName | L | N |
| . | two | Member selector via obj | obj.memberName | L | N |
| ->* | one | Smart ptr | obj->member | R | M |
| [ ] | two | Subscription operator | ptr[expr] | L | M |
| ( ) | any* | Function call | function(arglist) | L | N |
| ( ) | any | Value construction | className(arglist) | L | M |
| ++ | one | Post increment | varName++ | R | Y |
| -- | one | Post decrement | varName-- | R | Y |
| typeid | one | Type identification | typeid(type) or typeid(expr) | R | N |
| dynamic_cast | two | runtime checked conv | dynamic_cast<type>(expr) | L | N |
| static_cast | two | compile time checked conv | static_cast<type>(expr) | L | N |
| reinterpret_cast | two | unchecked conv | reinterpret_cast<type>(expr) | L | N |
| const_cast | two | const conv | const_cast<type>(expr) | L | N |
| sizeof | one | Size in bytes | sizeof expr or sizeof(type) | R | N |
| ++ | one | Pre Increment | ++varName | R | Y |
| -- | one | Pre Decrement | --varName | R | Y |
| ~ | one | Bitwise negation | ~ expr | R | Y |
| ! | one | Logical negation | ! expr | R | Y |
| +, - | one | Unary plus, unary minus | +expr or -expr | R | Y |
| * | one | Pointer dereference | *ptr | R | Y |
| & | one | Address-of | &lvalue | R | Y |
| new | one | Allocate | new type or new type(expr-list) | R | Y |
| new [ ] | two | Allocate array | new type [ size ] | L | Y |
| delete | one | Deallocate | delete ptr | R | Y |
| delete [ ] | one | Deallocate array | delete [ ] ptr | R | M |