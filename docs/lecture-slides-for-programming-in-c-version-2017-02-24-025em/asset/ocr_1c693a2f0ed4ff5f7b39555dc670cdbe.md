Acquire semantics is a property that can only apply to operations that *read from memory* (i.e., read-modify-write operations or plain reads).

A read operation that has acquire semantics is called a *read acquire*.

A read acquire operation R cannot be reordered with any read or write operation that *follows* R in program order (i.e., memory operations cannot be moved from after R to before R).

The term acquire semantics originates from mutexes.

In the context of mutexes, the operations following a mutex acquire operation, which correspond to operations in a critical section, must not be moved before the mutex acquire operation, as operations before the mutex acquire operation are not protected by the mutex.

![](bbox=[0.15, 0.7, 0.95, 0.9])