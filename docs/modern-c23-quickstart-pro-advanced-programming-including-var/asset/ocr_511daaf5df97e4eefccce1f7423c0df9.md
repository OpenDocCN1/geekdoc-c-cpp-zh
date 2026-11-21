```
```cpp
// Lock both mutexes in a deadlock-free manner
std::lock(mtx1, mtx2);

// Use std::lock_guard to manage both locks
std::lock_guard lock1(mtx1, std::adopt_lock);
std::lock_guard lock2(mtx2, std::adopt_lock);

std::cout << "Task 1 acquired both locks.\n";
}

void task2() {

// Lock both mutexes in a deadlock-free manner
std::lock(mtx1, mtx2);

// Use std::lock_guard to manage both locks
std::lock_guard lock1(mtx1, std::adopt_lock);
std::lock_guard lock2(mtx2, std::adopt_lock);

std::cout << "Task 2 acquired both locks.\n";
```
```