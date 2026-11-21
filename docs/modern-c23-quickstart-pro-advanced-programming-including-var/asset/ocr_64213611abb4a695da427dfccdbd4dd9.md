```
}
int main() {

std::thread t1(task1);

std::thread t2(task2);

t1.join();

t2.join();

return 0;
}
```

Here, the call to std::lock(mtx1, mtx2) locks both mtx1 and mtx2 simultaneously. It handles the ordering of locks internally, so no thread can be left waiting indefinitely. After locking both mutexes with we use std::lock_guard with the std::adopt_lock tag. This tells lock_guard that the mutexes are already locked, so it does not need to lock them again. This ensures that the mutexes will be automatically released when the lock_guard objects go out of scope.

# Sample Program: Avoid Race Condition using ‘std::unique_lock’