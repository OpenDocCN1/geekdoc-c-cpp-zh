# Member Types

| Name | Description |
|---|---|
| `mutex_type` | underlying mutex type |

# Construction, Destruction, and Assignment

| Name | Description |
|---|---|
| constructor | construct unique lock |
| destructor | destroy unique lock |
| `operator=` | move assign |

# Locking Functions

| Name | Description |
|---|---|
| `lock` | acquire mutex, blocking if not available |
| `try_lock` | try to lock mutex without blocking |
| `try_lock_for` | try to lock mutex without blocking |
| `try_lock_until` | try to lock mutex without blocking |
| `unlock` | release mutex |