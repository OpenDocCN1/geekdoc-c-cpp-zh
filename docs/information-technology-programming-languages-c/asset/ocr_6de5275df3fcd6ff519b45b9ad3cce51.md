by communicating the address of the just-constructed object A to another thread via memory_order_relaxed operations on a suitable atomic pointer variable, and then immediately accessing A in the receiving thread. This results in undefined behavior. — end note]

```
#define ATOMIC_VAR_INIT(value) see below
```

+   The macro expands to a token sequence suitable for constant initialization of an atomic variable of static storage duration of a type that is initialization-compatible with value. [Note: This operation may need to initialize locks. — end note] Concurrent access to the variable being initialized, even via an atomic operation, constitutes a data race. [Example: atomic<int> v = ATOMIC_VAR_INIT(5); — end example]

```
static constexpr bool is_always_lock_free = implementation-defined;
```

+   The static data member is_always_lock_free is true if the atomic type's operations are always lock-free, and false otherwise. [Note: The value of is_always_lock_free is consistent with the value of the corresponding ATOMIC_..._LOCK_FREE macro, if defined. — end note]
+   bool is_lock_free() const volatile noexcept;
+   bool is_lock_free() const noexcept;

+   Returns: true if the object's operations are lock-free, false otherwise. [Note: The return value of the is_lock_free member function is consistent with the value of is_always_lock_free for the same type. — end note]
+   void store(T desired, memory_order order = memory_order_seq_cst) volatile noexcept;
+   void store(T desired, memory_order order = memory_order_seq_cst) noexcept;

+   Requires: The order argument shall not be memory_order_consume, memory_order_acquire, nor memory_order_acq_rel.

+   Effects: Atomically replaces the value pointed to by this with the value of desired. Memory is affected according to the value of order.
+   T operator=(T desired) volatile noexcept;
+   T operator=(T desired) noexcept;

+   Effects: Equivalent to: store(desired).

+   Returns: desired.
+   T load(memory_order order = memory_order_seq_cst) const volatile noexcept;
+   T load(memory_order order = memory_order_seq_cst) const noexcept;

+   Requires: The order argument shall not be memory_order_release nor memory_order_acq_rel.

+   Effects: Memory is affected according to the value of order.

+   Returns: Atomically returns the value pointed to by this.
+   operator T() const volatile noexcept;
+   operator T() const noexcept;

+   Effects: Equivalent to: return load();

+   T exchange(T desired, memory_order order = memory_order_seq_cst) volatile noexcept;
+   T exchange(T desired, memory_order order = memory_order_seq_cst) noexcept;
+   Effects: Atomically replaces the value pointed to by this with desired. Memory is affected according to the value of order. These operations are atomic read-modify-write operations (4.7).