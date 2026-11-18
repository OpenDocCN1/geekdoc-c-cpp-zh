# ## 20.9.7.2 Reference modifications

Table 53 — Reference modifications

| Template | Comments |
|---|---|
| `template <class T>
struct remove_reference;` | If T has type "reference to T1" then the member typedef type shall name T1; otherwise, type shall name T. |
| `template <class T>
struct add_lvalue_reference;` | If T names an object or function type then the member typedef type shall name T&; otherwise, if T names a type "rvalue reference to T1" then the member typedef type shall name T1&; otherwise, type shall name T. |
| `template <class T>
struct add_rvalue_reference;` | If T names an object or function type then the member typedef type shall name T&&; otherwise, if T names type T&, type shall name T. [Note: This rule reflects the semantics of reference collapsing (8.3.2). For example, when a type T names a type T1&, the type add_rvalue_reference<T>& :type is not an rvalue reference. — end note] |

# ## 20.9.7.3 Sign modifications

Table 54 — Sign modifications

| Template | Comments |
|---|---|
| `template <class T>
struct make_signed;` | If T names a (possibly cv-qualified) signed integer type (3.9.1) then the member typedef type shall name the type T; otherwise, if T names a (possibly cv-qualified) unsigned integer type then type shall name the corresponding signed integer type, with the same cv-qualifiers as T; otherwise, type shall name the signed integer type with smallest rank (4.13) for which sizeof(T) == sizeof(type), with the same cv-qualifiers as T. Requires:T shall be a (possibly cv-qualified) integral type or enumeration but not a bool type. |
| `template <class T>
struct make_unsigned;` | If T names a (possibly cv-qualified) unsigned integer type (3.9.1) then the member typedef type shall name the type T; otherwise, if T names a (possibly cv-qualified) signed integer type then type shall name the corresponding unsigned integer type, with the same cv-qualifiers as T; otherwise, type shall name the unsigned integer type with smallest rank (4.13) for which sizeof(T) == sizeof(type), with the same cv-qualifiers as T. Requires:T shall be a (possibly cv-qualified) integral type or enumeration but not a bool type. |