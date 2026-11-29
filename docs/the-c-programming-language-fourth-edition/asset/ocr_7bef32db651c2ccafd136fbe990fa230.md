placed in front of a declaration. There are only two standard attributes (§iso.7.6), and [[noreturn]] is one of them. The other is [[carries_dependency]] (§41.3).

Placing [[noreturn]] at the start of a function declaration indicates that the function is not expected to return. For example:

```
[[noreturn]] void exit(int);
```

```
// exit will never retur n
```

Knowing that a function does not return is useful for both comprehension and code generation.

What happens if the function returns despite a [[noreturn]] attribute is undefined.

# 12.1.8 Local Variables

A name defined in a function is commonly referred to as a _local name_. A local variable or constant is initialized when a thread of execution reaches its definition. Unless declared **static**, each invocation of the function has its own copy of the variable. If a local variable is declared **static**, a single, statically allocated object (§6.4.2) will be used to represent that variable in all calls of the function.

It will be initialized only the first time a thread of execution reaches its definition. For example: void f(int a)

```
{
    while (a--) {
    static int n = 0;
    // initialized once
    int x = 0;
```