# Syntax:

```
generator<int> iota(int c = 0) {
    while(true) {
        co_yield c++;
    }
}
```

+   co_return is a keyword that completes execution and returns a value.

# Syntax:

```
lazy<int> g() {
    co_return 5;
}
```

# Restrictions

Variadic arguments, simple return statements, and placeholder return types are not allowed in coroutines (auto or concept).

Coroutines aren't allowed in contexpr functions, constructors, destructors, or the primary function.

# Execution

+   Each coroutine is linked to the following:

+   Manipulation of the promise objects from within the coroutine. The coroutine uses this object to submit its result or exception.

+   Manipulation of the coroutine handles from outside the coroutine. This is a non-owning handle for resuming coroutine execution or destroying the coroutine frame.