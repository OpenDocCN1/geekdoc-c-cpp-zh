# 10.2.4 Deprecated Function Adapters

Table 10.3 lists the predefined function adapter classes that were provided by the C++ standard library before C++11 and are deprecated now.5 Just in case you encounter the deprecated stuff, here are some brief examples of how to use them.

| Expression | Effect |
| :--- | :--- |
| `bind1st(op, arg)` | Calls `op(arg, param)` |
| `bind2nd(op, arg)` | Calls `op(param, arg)` |
| `ptr_fun(op)` | Calls `op(param)` or `*op(param1, param2)` |
| `mem_fun(op)` | Calls `op()` as a member function for a pointer to an object |
| `mem_fun_ref(op)` | Calls `op()` as a member function for an object |
| `not1(op)` | Unary negation: `!op(param)` |
| `not2(op)` | Binary negation: `!op(param1, param2)` |

Table 10.3. Deprecated Predefined Function Adapters

Note that these adapters required certain type definitions in the functions objects used. To define these types, the C++ standard library provides special base classes for function adapters: `std::unary_function<>` and `std::binary_function<>`. These classes also are deprecated now.

Both `bind1st()` and `bind2nd()` operate like `bind()`, with fixed positions that a parameter is bound to. For example:

```
// find first element >=42
std::find_if (coll.begin(), coll.end(), // range
              std::bind2nd(std::greater<int>(), 42)) // criterion
```

However, `bind1st()` and `bind2nd()` couldn't be used to compose binders out of binders or pass ordinary functions directly.

`not1()` and `not2()` are “almost deprecated” because they are useful only with the other deprecated function adapters. For example:

```
std::find_if (coll.begin(), coll.end(),
              std::not1(std::bind2nd(std::modulus<int>(), 2)));
```

finds the position of the first even int (2 yields 0 for even values, which `not1()` negates into true). However, this looks more convenient than using the new binders:

```
std::find_if (coll.begin(), coll.end(),
              std::bind(std::logical_not<bool>(),
                        std::bind(std::modulus<int>(),
                                  std::placeholders::_1,
                                  2)));
```

6 Although `not1()` and `not2()` are not officially deprecated, you need the other deprecated function adapters for real-world usage.