
as those presented in this example were under discussion but never changed.) However, for portability, you should never rely on this implementation detail. You should always declare the function call operator of predicates as being a constant member function.

Note that with lambdas, you can share the state among all copies of the function object, so this problem doesn't apply. See Section 10.3.2, page 501, for details.

## 10.2 Predefined Function Objects and Binders

As mentioned in Section 6.10.2, page 239, the C++ standard library provides many predefined function objects and binders that allow you to compose them into more sophisticated function objects. This ability, called *functional composition*, requires fundamental function objects and adapters, which are both presented here. To use these function objects and binders, you must include the header file `<functional>`:

```cpp
#include <functional>
```

### 10.2.1 Predefined Function Objects

Table 10.1 lists all predefined function objects (`bit_and`, `bit_or`, and `bit_xor` are available since C++11).

| Expression | Effect |
|---|---|
| `negate<type>()` | - `param` |
| `plus<type>()` | `param1` + `param2` |
| `minus<type>()` | `param1` - `param2` |
| `multiplies<type>()` | `param1` * `param2` |
| `divides<type>()` | `param1` / `param2` |
| `modulus<type>()` | `param1` % `param2` |
| `equal_to<type>()` | `param1` == `param2` |
| `not_equal_to<type>()` | `param1` != `param2` |
| `less<type>()` | `param1` < `param2` |
| `greater<type>()` | `param1` > `param2` |
| `less_equal<type>()` | `param1` <= `param2` |
| `greater_equal<type>()` | `param1` >= `param2` |
| `logical_not<type>()` | ! `param` |
| `logical_and<type>()` | `param1` && `param2` |
| `logical_or<type>()` | `param1` \|\| `param2` |
| `bit_and<type>()` | `param1` & `param2` |
| `bit_or<type>()` | `param1` \| `param2` |
| `bit_xor<type>()` | `param1` ^ `param2` |

Table 10.1. Predefined Function Objects

`less<>` is the default criterion whenever objects are sorted or compared by sorting functions and associative containers. Thus, default sorting operations always produce an ascending order (`element < newElement`). `equal_to<>` is the default equivalence criterion for unordered containers.

To compare internationalized strings, the C++ standard library provides the ability to use locale objects as function objects so that they can be used as a sorting criterion for strings (see Section 16.3, page 868, for details).

### 10.2.2 Function Adapters and Binders

A function adapter is a function object that enables the composition of function objects with each other, with certain values, or with special functions (according to the composite pattern in [GoF:DesignPatterns]). However, over time, the way function objects are composed changed. In fact, all such features that were provided for C++98 are deprecated since C++11, which introduced more convenient and more flexible adapters. Here, I first present the current way to compose function objects. In Section 10.2.4, page 497, I give a very brief overview of the deprecated features.

Table 10.2 lists the function adapters provided by the C++ standard library since C++11.

| Expression | Effect |
|---|---|
| `bind(op,args, ...)` | Binds args to op |
| `mem_fn(op)` | Calls op() as a member function for an object or pointer to object |
| `not1(op)` | Unary negation: `!op(param)` |
| `not2(op)` | Binary negation: `!op(param1,param2)` |

Table 10.2. Predefined Function Adapters

The most important adapter is `bind()`. It allows you to:

- Adapt and compose new function objects out of existing or predefined function objects
- Call global functions
- Call member functions for objects, pointers to objects, and smart pointers to objects

### The `bind()` Adapter

In general, `bind()` binds parameters for callable objects (see Section 4.4, page 54). Thus, if a function, member function, function object, or lambda requires some parameters, you can bind them to specific or passed arguments. Specific arguments you simply name. For passed arguments, you can use the predefined placeholders `_1`, `_2`, ... defined in namespace `std::placeholders`.

A typical application of binders is to specify predefined parameters when using the predefined function objects provided by the C++ standard library (see Section 10.2.1, page 486). For example:

```cpp
// foo/bind1.cpp
#include <functional>
#include <iostream>

int main()
{
    auto plus10 = std::bind(std::plus<int>(),
                            std::placeholders::_1,
                            10);

    std::cout << "+10: " << plus10(7) << std::endl;

    auto plus10times2 = std::bind(std::multiplies<int>(),
                                  std::bind(std::plus<int>(),
                                            std::placeholders::_1,
                                            10),
                                  2);

    std::cout << "+10 *2: " << plus10times2(7) << std::endl;

    auto pow3 = std::bind(std::multiplies<int>(),
                          std::bind(std::multiplies<int>(),
                                    std::placeholders::_1,
                                    std::placeholders::_1),
                          std::placeholders::_1);

    std::cout << "x**3: " << pow3(7) << std::endl;

    auto inversDivide = std::bind(std::divides<double>(),
                                  std::placeholders::_2,
                                  std::placeholders::_1);

    std::cout << "inverse divide: " << inversDivide(49,7) << std::endl;
}
```

Here, four different binders that represent function objects are defined. For example, plus10, defined as

```cpp
std::bind(std::plus<int>(),
          std::placeholders::_1,
          10)
```

represents a function object, which internally calls plus<> (i.e., operator +), with a placeholder _1 as first parameter/operand and 10 as second parameter/operand. The placeholder _1 represents the first argument passed to the expression as a whole. Thus, for any argument passed to this expression, this function object yields the value of that argument +10.

To avoid the tedious repetition of the namespace placeholders, you can use a corresponding using directive. Thus, with two using directives, you condense the whole statement:

```cpp
using namespace std;
using namespace std::placeholders;

bind (plus<int>(), _1, 10) // param1+10
```

The binder can also be called directly. For example,

```cpp
std::cout << std::bind(std::plus<int>(), _1, 10)(32) << std::endl;
```

will write 42 to standard output and, if you pass this function object to an algorithm, the algorithm can apply it to every element the algorithm operates with. For example,

```cpp
// add 10 to each element
std::transform (coll.begin(), coll.end(), // source
                coll.begin(), // destination
                std::bind(std::plus<int>(), _1, 10)); // operation
```

In the same way, you can define a binder that represents a sorting criterion. For example, to find the first element that is greater than 42, you bind greater<> with the passed argument as first and 42 as second operator:

```cpp
// find first element >42
auto pos = std::find_if (coll.begin(), coll.end(),
                         std::bind(std::greater<int>(), _1, 42))
```

Note that you always have to specify the argument type of the predefined function object used. If the type doesn't match, a type conversion is forced, or the expression results in a compile-time error.

The remaining statements in this example program demonstrate that you can nest binders to compose even more complicated function objects. For example, the following expression defines a function object that adds 10 to the passed argument and then multiplies it by 2 (namespaces omitted):

```cpp
bind(multiplies<int>(), // (param1+10)*2
     bind(plus<int>(), _1,
          10),
     2);
```

As you can see, the expressions are evaluated from the inside to the outside.

Similarly, we can raise a value to the power of 3 by combining two multiplies<> objects with three placeholders for the argument passed:

```cpp
bind(multiplies<int>(), // (param1*param1)*param1
     bind(multiplies<int>(), _1,
          _1),
     _1);
```

The final expression defines a function object, where the arguments for a division are swapped. Thus, it divides the second argument by the first argument:

```cpp
bind(divides<double>(), _2,
     _1); // param2/param1
```

Thus, the example program as a whole has the following output:
