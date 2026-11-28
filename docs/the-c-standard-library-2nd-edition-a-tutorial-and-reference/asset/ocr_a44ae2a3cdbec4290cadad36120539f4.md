as those presented in this example was under discussion but never changed.) However, for portability, you should never rely on this implementation detail. You should always declare the function call operator of predicates as being a constant member function.

Note that with lambdas, you can share the state among all copies of the function object, so this problem doesn't apply. See Section 10.3.2, page 501, for details.

# 10.2 Predefined Function Objects and Binders

As mentioned in Section 6.10.2, page 239, the C++ standard library provides many predefined function objects and binders that allow you to compose them into more sophisticated function objects. This ability, called _functional composition_, requires fundamental function objects and adapters, which are both presented here. To use these function objects and binders, you must include the header file `<functional>:`

```
#include <functional>
```

# 10.2.1 Predefined Function Objects

Table 10.1 lists all predefined function objects (bit_and, bit_or, and bit_xor are available since C++11).

| Expression | Effect |
| :--- | :--- |
| `negate<type>()` | `- param` |
| `plus<type>()` | `param1 + param2` |
| `minus<type>()` | `param1 - param2` |
| `multiplies<type>()` | `param1 * param2` |
| `divides<type>()` | `param1 / param2` |
| `modulus<type>()` | `param1 % param2` |
| `equal_to<type>()` | `param1 == param2` |
| `not_equal_to<type>()` | `param1 != param2` |
| `less<type>()` | `param1 < param2` |
| `greater<type>()` | `param1 > param2` |
| `less_equal<type>()` | `param1 <= param2` |
| `greater_equal<type>()` | `param1 >= param2` |
| `logical_not<type>()` | `! param` |
| `logical_and<type>()` | `param1 && param2` |
| `logical_or<type>()` | `param1 || param2` |
| `bit_and<type>()` | `param1 & param2` |
| `bit_or<type>()` | `param1 | param2` |
| `bit_xor<type>()` | `param1 ^ param2` |

Table 10.1. Predefined Function Objects