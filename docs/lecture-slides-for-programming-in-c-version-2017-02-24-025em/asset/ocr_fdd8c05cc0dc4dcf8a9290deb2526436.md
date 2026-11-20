# Shared Locking Functions

| Name | Description |
| --- | --- |
| lock_shared | acquire shared ownership of mutex, blocking if not available |
| try_lock_shared | try to acquire shared ownership of mutex without blocking |
| try_lock_shared_for | try to acquire shared ownership of mutex without blocking |
| try_lock_shared_until | try to acquire shared ownership of mutex without blocking |
| unlock_shared | release shared ownership of mutex |