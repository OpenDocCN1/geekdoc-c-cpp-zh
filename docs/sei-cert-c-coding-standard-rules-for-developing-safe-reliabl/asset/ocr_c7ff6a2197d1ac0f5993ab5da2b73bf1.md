This noncompliant code example refers to a static variable with file scope and internal linkage from within an external inline function:

```
static int I = 12;
extern inline void func(int a) {
    int b = a * I;
    /* ... */
}
```

# 15.7.2 Compliant Solution (Inline, Internal Linkage)

This compliant solution omits the static qualifier; consequently, the variable I has external linkage by default:

```
int I = 12;
extern inline void func(int a) {
    int b = a * I;
    /* ... */
}
```

# 15.7.3 Noncompliant Code Example (inline, Modifiable Static)

This noncompliant code example defines a modifiable static variable within an extern inline function.

```
extern inline void func(void) {
    static int I = 12;
    /* Perform calculations which may modify I */
}
```

# 15.7.4 Compliant Solution (Inline, Modifiable Static)

This compliant solution removes the static keyword from the local variable definition. If the modifications to I must be retained between invocations of func(), it must be declared at file scope so that it will be defined with external linkage.

```
extern inline void func(void) {
    int I = 12;
    /* Perform calculations which may modify I */
}
```