
x.store(r1, memory_order_relaxed);
// Thread 2:
r2 = x.load(memory_order_relaxed);
y.store(r2, memory_order_relaxed);
```

should not produce r1 == r2 == 42, since the store of 42 to y is only possible if the store to x stores 42, which circularly depends on the store to y storing 42. Note that without this restriction, such an execution is possible. — end note]

- 10 [Note: The recommendation similarly disallows r1 == r2 == 42 in the following example, with x and y again initially zero:
  ```
  // Thread 1:
  r1 = x.load(memory_order_relaxed);
  if (r1 == 42) y.store(42, memory_order_relaxed);
  // Thread 2:
  r2 = y.load(memory_order_relaxed);
  if (r2 == 42) x.store(42, memory_order_relaxed);
  ```
  — end note]

- 11 Atomic read-modify-write operations shall always read the last value (in the modification order) written before the write associated with the read-modify-write operation.

- 12 Implementations should make atomic stores visible to atomic loads within a reasonable amount of time.
  ```
  template <class T>
  T kill_dependency(T y) noexcept;
  ```

- 13 Effects: The argument does not carry a dependency to the return value (4.7).

- 14 Returns: y.

## 32.5 Lock-free property

```
#define ATOMIC_BOOL_LOCK_FREE unspecified
#define ATOMIC_CHAR_LOCK_FREE unspecified
#define ATOMIC_CHAR16_T_LOCK_FREE unspecified
#define ATOMIC_CHAR32_T_LOCK_FREE unspecified
#define ATOMIC_WCHAR_T_LOCK_FREE unspecified
#define ATOMIC_SHORT_LOCK_FREE unspecified
#define ATOMIC_INT_LOCK_FREE unspecified
#define ATOMIC_LONG_LOCK_FREE unspecified
#define ATOMIC_LLONG_LOCK_FREE unspecified
#define ATOMIC_POINTER_LOCK_FREE unspecified
```

- 1 The ATOMIC_..._LOCK_FREE macros indicate the lock-free property of the corresponding atomic types, with the signed and unsigned variants grouped together. The properties also apply to the corresponding (partial) specializations of the atomic template. A value of 0 indicates that the types are never lock-free. A value of 1 indicates that the types are sometimes lock-free. A value of 2 indicates that the types are always lock-free.

- 2 The function atomic_is_lock_free (32.6.1) indicates whether the object is lock-free. In any given program execution, the result of the lock-free query shall be consistent for all pointers of the same type.

- 3 Atomic operations that are not lock-free are considered to potentially block (4.7.2).

- 4 [Note: Operations that are lock-free should also be address-free. That is, atomic operations on the same memory location via two different addresses will communicate atomically. The implementation should not depend on any per-process state. This restriction enables communication by memory that is mapped into a process more than once and by memory that is shared between two processes. — end note]

## 32.6 Class template atomic

```
namespace std {
template <class T> struct atomic {
    using value_type = T;
    static constexpr bool is_always_lock_free = implementation-defined;
    bool is_lock_free() const volatile noexcept;
    bool is_lock_free() const noexcept;
    void store(T, memory_order = memory_order_seq_cst) volatile noexcept;
    void store(T, memory_order = memory_order_seq_cst) noexcept;
    T load(memory_order = memory_order_seq_cst) const volatile noexcept;
    T load(memory_order = memory_order_seq_cst) const noexcept;
    operator T() const volatile noexcept;
    operator T() const noexcept;
    T exchange(T, memory_order = memory_order_seq_cst) volatile noexcept;
    T exchange(T, memory_order = memory_order_seq_cst) noexcept;
    bool compare_exchange_weak(T&, T, memory_order, memory_order) volatile noexcept;
    bool compare_exchange_weak(T&, T, memory_order, memory_order) noexcept;
    bool compare_exchange_strong(T&, T, memory_order, memory_order) volatile noexcept;
    bool compare_exchange_strong(T&, T, memory_order, memory_order) noexcept;
    bool compare_exchange_weak(T&, T, memory_order = memory_order_seq_cst) volatile noexcept;
    bool compare_exchange_weak(T&, T, memory_order = memory_order_seq_cst) noexcept;
    bool compare_exchange_strong(T&, T, memory_order = memory_order_seq_cst) volatile noexcept;
    bool compare_exchange_strong(T&, T, memory_order = memory_order_seq_cst) noexcept;
    atomic() noexcept = default;
    constexpr explicit atomic(T) noexcept;
    atomic(const atomic&) = delete;
    atomic& operator=(const atomic&) = delete;
    atomic& operator=(const atomic&) volatile = delete;
    T operator=(T) volatile noexcept;
    T operator=(T) noexcept;
};
}
```

- 1 The template argument for T shall be trivially copyable (6.9). [Note: Type arguments that are not also statically initializable may be difficult to use. — end note]

- 2 The specialization atomic<bool> is a standard-layout struct.

- 3 [Note: The representation of an atomic specialization need not have the same size as its corresponding argument type. Specializations should have the same size whenever possible, as this reduces the effort required to port existing code. — end note]

### 32.6.1 Operations on atomic types

- 1 [Note: Many operations are volatile-qualified. The “volatile as device register” semantics have not changed in the standard. This qualification means that volatility is preserved when applying these operations to volatile objects. It does not mean that operations on non-volatile objects become volatile. — end note]

```
atomic() noexcept = default;
```

- 2 Effects: Leaves the atomic object in an uninitialized state. [Note: These semantics ensure compatibility with C. — end note]

```
constexpr atomic(T desired) noexcept;
```

- 3 Effects: Initializes the object with the value desired. Initialization is not an atomic operation (4.7). [Note: It is possible to have an access to an atomic object A race with its construction, for example by communicating the address of the just-constructed object A to another thread via memory_order_relaxed operations on a suitable atomic pointer variable, and then immediately accessing A in the receiving thread. This results in undefined behavior. — end note]

```
#define ATOMIC_VAR_INIT(value) see below
```

- The macro expands to a token sequence suitable for constant initialization of an atomic variable of static storage duration of a type that is initialization-compatible with value. [Note: This operation may need to initialize locks. — end note] Concurrent access to the variable being initialized, even via an atomic operation, constitutes a data race. [Example: atomic<int> v = ATOMIC_VAR_INIT(5); — end example]

```
static constexpr bool is_always_lock_free = implementation-defined;
```

- The static data member is_always_lock_free is true if the atomic type's operations are always lock-free, and false otherwise. [Note: The value of is_always_lock_free is consistent with the value of the corresponding ATOMIC_..._LOCK_FREE macro, if defined. — end note]

- bool is_lock_free() const volatile noexcept;
- bool is_lock_free() const noexcept;

- Returns: true if the object's operations are lock-free, false otherwise. [Note: The return value of the is_lock_free member function is consistent with the value of is_always_lock_free for the same type. — end note]

- void store(T desired, memory_order order = memory_order_seq_cst) volatile noexcept;
- void store(T desired, memory_order order = memory_order_seq_cst) noexcept;

- Requires: The order argument shall not be memory_order_consume, memory_order_acquire, nor memory_order_acq_rel.

- Effects: Atomically replaces the value pointed to by this with the value of desired. Memory is affected according to the value of order.
- T operator=(T desired) volatile noexcept;
- T operator=(T desired) noexcept;

- Effects: Equivalent to: store(desired).

- Returns: desired.
- T load(memory_order order = memory_order_seq_cst) const volatile noexcept;
- T load(memory_order order = memory_order_seq_cst) const noexcept;

- Requires: The order argument shall not be memory_order_release nor memory_order_acq_rel.

- Effects: Memory is affected according to the value of order.

- Returns: Atomically returns the value pointed to by this.
- operator T() const volatile noexcept;
- operator T() const noexcept;

- Effects: Equivalent to: return load();

- T exchange(T desired, memory_order order = memory_order_seq_cst) volatile noexcept;
- T exchange(T desired, memory_order order = memory_order_seq_cst) noexcept;
- Effects: Atomically replaces the value pointed to by this with desired. Memory is affected according to the value of order. These operations are atomic read-modify-write operations (4.7).
