| Operation | triv | int type | ptr type | Effect |
|---|---|---|---|---|
| `atomic a=val` | Yes | Yes | Yes | Initializes a with val (not an atomic operation) |
| `atomic a; atomic_init(&a, val)` | Yes | Yes | Yes | Ditto (without atomic_init(), a is not initialized) |
| `a.is_lock_free()` | Yes | Yes | Yes | true if type internally does not use locks |
| `a.store(val)` | Yes | Yes | Yes | Assigns val (returns void) |
| `a.load()` | Yes | Yes | Yes | Returns copy of the value of a |
| `a.exchange(val)` | Yes | Yes | Yes | Assigns val and returns copy of old value of a |
| `a.compare_exchange_strong(exp, des)` | Yes | Yes | Yes | CAS operation (see below) |
| `a.compare_exchange_weak(exp, des)` | Yes | Yes | Yes | Weak CAS operation |
| `a = val` | Yes | Yes | Yes | Assigns and returns copy of val |
| `a.operator atomic()` | Yes | Yes | Yes | Returns copy of the value of a |
| `a.fetch_add(val)` | | Yes | Yes | Atomic t++=val (returns copy of new value) |
| `a.fetch_sub(val)` | | Yes | Yes | Atomic t--=val (returns copy of new value) |
| `a += val` | | Yes | Yes | Same as t.fetch_add(val) |
| `a -= val` | | Yes | Yes | Same as t.fetch_sub(val) |
| `++a, a++` | | Yes | Yes | Calls t.fetch_add(1) and returns copy of a or a+1 |
| `--a, a--` | | Yes | Yes | Calls t.fetch_sub(1) and returns copy of a or a-1 |
| `a.fetch_and(val)` | | Yes | Yes | Atomic a&=val (returns copy of new value) |
| `a.fetch_or(val)` | | Yes | Yes | Atomic a|=val (returns copy of new value) |
| `a.fetch_xor(val)` | | Yes | Yes | Atomic a^=val (returns copy of new value) |
| `a &= val` | | Yes | Yes | Same as a.fetch_and(val) |
| `a |= val` | | Yes | Yes | Same as a.fetch_or(val) |
| `a ^= val` | | Yes | Yes | Same as a.fetch_xor(val) |