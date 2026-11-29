```
```cpp
X x;
mutex lx;                              // If we need a lock to initialize an X
atomic<bool> x_init {false};           // If the mutex to be used to lock x during initialization
                                       // an atomic used to minimize locking

void some_code()
{
    if (!x_init) {                     // Proceed if x is uninitialized
        lx.lock();
        if (!x_init) {                 // Proceed if x is still uninitialized
            // ... initialize x ...
            x_init = true;
        }
        lx.unlock();
    }
    // ... use x ...
}
```
```

Had `init x` not been `atomic`, instruction reordering could have moved the initialization of `x` ahead of the apparently unrelated test of `init x` (see §41.2.2). Making `init x` atomic prevents that.

The `x_init` relies on the implicit conversion from an `atomic<T>` to a `T`.

This code can be simplified further by using RAII (§42.3.1.4).

The double-checked locking idiom is represented in the standard library by `once_flag` and `call_once()` (§42.3.3), so you don't have to write such code directly.

The standard library also supports atomic pointers:

**atomic<T> for Pointers (§iso.29.6.4)**

x.val represents the value of the atomic x; all operations are `noexcept`

| Operation | Effect |
|---|---|
| `z=x.fetch_add(y)` | `x.val+=y; z is the previous x.val` |
| `z=x.fetch_add(y,order)` | `z=x.fetch_add(y); use order` |
| `z=x.fetch_sub(y)` | `x.val-=y; z is the previous x.val` |
| `z=x.fetch_sub(y,order)` | `z=x.fetch_sub(y); use order` |
| `++x` | `++x.val; return x.val` |
| `x++` | `x.val++; return previous x.val` |
| `--x` | `--x.val; return x.val` |
| `x--` | `x.val--; return previous x.val` |
| `x+=y` | `x.val+=y; return x.val` |
| `x-=y` | `x.val-=y; return x.val` |

To allow the C standard library to be compatible, the atomic member function types have freestanding equivalents:

**atomic_* operations (§iso.29.6.5) (continues)**

All operations are `noexcept`

| Operation | Effect |
|---|---|
| `atomic_is_lock_free(p)` | Are objects of `*p`'s type atomic? |
| `atomic_init(p,v)` | Initialize `*p` with `v` |