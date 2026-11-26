# 15.5.2 Compliant Solution (assert)

In this compliant solution, the assert() macro is wrapped in a helper function, removing the undefined behavior:

```
#include <assert.h>
typedef void (*handler_type)(int);
void execute_handler(handler_type handler, int value) {
    handler(value);
}
static void assert_handler(int value) {
    assert(value);
}
void func(int e) {
    execute_handler(&assert_handler, e < 0);
}
```

# 15.5.3 Noncompliant Code Example (Redefining errno)

Legacy code is apt to include an incorrect declaration, such as the following in this noncompliant code example:

```
extern int errno;
```

# 15.5.4 Compliant Solution (Declaring errno)

This compliant solution demonstrates the correct way to declare errno by including the header <errno.h>:

```
#include <errno.h>
```

C-conforming implementations are required to declare errno in <errno.h>, although some historic implementations failed to do so.

# 15.5.5 Risk Assessment

Accessing objects or functions underlying the specific macros enumerated in this rule is undefined behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| MSC38-C | Low | Unlikely | Medium | P2 | L3 |