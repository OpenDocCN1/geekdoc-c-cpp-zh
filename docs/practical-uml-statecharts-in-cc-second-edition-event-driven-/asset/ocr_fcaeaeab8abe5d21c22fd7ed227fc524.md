# Task-Level Interrupt Locking

For the task level (code called from active objects), QP-nano employs the simple unconditional locking and unlocking policy, as described in Section 7.3.2 of Chapter 7. In this policy, interrupts are always unconditionally unlocked upon exit from a critical section, regardless of whether they were locked or unlocked before entry to the critical section. The pair of QP-nano macros QF_INT_LOCK() /QF_INT_UNLOCK(), shown in Listing 12.8, encapsulates the actual mechanism the compiler provides to lock and unlock interrupts from C. You need to consult the documentation of your CPU and the compiler to find how to achieve interrupt locking and unlocking in your particular system.

| Listing 12.8 Example of QP-nano interrupt locking and unlocking macros for the task level |
|---|
| `#define QF_INT_LOCK() disable()` |
| `#define QF_INT_UNLOCK() enable()` |

The simple task-level policy of “unconditional locking and unlocking interrupts” matches very well the architecture of low-end MCUs. The critical section is fast and straightforward, but does not allow nesting of critical sections. QP-nano never nests critical sections internally, but you should be careful not to nest critical sections in your own code.

> **NOTE**
> Since most of QP-nano functions lock interrupts internally, you should never call a QP-nano function from within an already established critical section.

# ISR-Level Interrupt Locking

For the ISR level, QP-nano offers three critical section implementation options. The first default option is to do nothing, meaning that interrupts are neither locked nor unlocked inside ISRs. This policy is appropriate when interrupts cannot nest, because in this case the whole ISR represents a critical section of code, unless of course you explicitly unlock interrupts inside the ISR body. But unlocking interrupts inside ISRs is often not advisable, because most low-end micros aren’t really designed to handle interrupt nesting. Low-end MCUs typically lack a fully prioritized interrupt controller and cannot afford the bigger stack requirements caused by nesting interrupts.