# 2.9 THE CONST VOLATILE COMBINATION

In C, the `const` and `volatile` keywords can be used together to declare a variable that is both a constant and volatile. This might seem contradictory at first, but it makes sense in certain contexts, particularly in embedded systems programming.

A `const volatile` variable is a variable that cannot be changed by your program (because it's `const`), but it can change for reasons beyond the control of the program (because it's `volatile`). This is typically used for hardware registers in microcontrollers and other embedded systems, where the register is read-only and its value can change due to hardware events.

Here's how you can declare a `const volatile` variable in C:

C:

```
const volatile int registerValue;
```

In this example, `registerValue` is a `const volatile` integer. The program cannot change its value, but the value can change due to external factors, and the compiler will not optimize away reads from `registerValue` assuming that it cannot change.

Similarly, you can have pointers to `const volatile` variables or `const volatile` pointers:

+   - Pointers to const volatile: A pointer to a `const volatile` variable is a pointer that points to a variable that is both `const` and `volatile`.

C: