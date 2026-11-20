

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex m;
unsigned long long counter = 0;

void func() {
    for (int i = 0; i < 1000000; ++i) {
        m.lock(); // acquire mutex
        ++counter;
        m.unlock(); // release mutex
    }
}

int main() {
    std::thread t1(func);
    std::thread t2(func);
    t1.join();
    t2.join();
    std::cout << counter << '\n';
}
```

- std::lock_guard is RAII class for mutexes
- declaration:
```
template <class T> class lock_guard;
```
- template parameter T specifies type of mutex (e.g., std::mutex, std::recursive_mutex)
- avoids problem of inadvertently forgetting to release mutex (e.g., due to exception or forgetting unlock call)
- constructor takes mutex as argument
- *not movable and not copyable*
- acquires mutex in constructor
- releases mutex in destructor
- since language ensures that all objects destroyed at end of lifetime, release of mutex guaranteed (even if some code skipped due to thrown exception)
- advisable to use lock_guard instead of calling lock and unlock explicitly

### Member Types

| Name | Description |
| --- | --- |
| `mutex_type` | underlying mutex type |

### Construction, Destruction, and Assignment

| Name | Description |
| --- | --- |
| constructor | construct lock guard |
| destructor | destroy lock guard |

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex m;
unsigned long long counter = 0;

void func() {
    for (int i = 0; i < 1000000; ++i) {
        // lock_guard constructor acquires mutex
        std::lock_guard<std::mutex> lock(m);
        ++counter;
        // lock_guard destructor releases mutex
    }
}

int main() {
    std::thread t1(func);
    std::thread t2(func);
    t1.join();
    t2.join();
    std::cout << counter << '\n';
}
```

```cpp
#include <thread>
#include <iostream>
#include <set>
#include <mutex>

class IntSet {
public:
    bool contains(int i) const {
        std::lock_guard<std::mutex> lg(m_);
        return s_.find(i) != s_.end();
    }

    void add(int i) {
        std::lock_guard<std::mutex> lg(m_);
        s_.insert(i);
    }

private:
    std::set<int> s_;
    mutable std::mutex m_;
};

IntSet s;

int main() {
    std::thread t1([]() {
        for (int i = 0; i < 1000; ++i) s.add(2 * i);
    });
    std::thread t2([]() {
        for (int i = 0; i < 1000; ++i) s.add(2 * i + 1);
    });
    t1.join(); t2.join();
    std::cout << s.contains(1000) << '\n';
}
```

## The std::unique_lock Template Class

- std::unique_lock is another RAII class for mutexes
- declaration:
```
template <class T> class unique_lock;
```
- template parameter T specifies type of mutex (e.g., std::mutex, std::recursive_mutex)
- unlike case of std::lock_guard, in case of unique_lock do not have to hold mutex over entire lifetime of RAII object
- have choice of whether to acquire mutex upon construction
- also can acquire and release mutex many times throughout lifetime of unique_lock object
- upon destruction, if mutex is held, it is released
- since mutex is always guaranteed to be released by destructor, cannot forget to release mutex
- unique_lock is used in situations where want to be able to transfer ownership of lock (e.g., return from function) or RAII object needed for mutex but do not want to hold mutex over entire lifetime of RAII object
- movable but not copyable

### Member Types

| Name | Description |
| :--- | :--- |
| `mutex_type` | underlying mutex type |

### Construction, Destruction, and Assignment

| Name | Description |
| :--- | :--- |
| constructor | construct unique lock |
| destructor | destroy unique lock |
| `operator=` | move assign |

### Locking Functions

| Name | Description |
| :--- | :--- |
| `lock` | acquire mutex, blocking if not available |
| `try_lock` | try to lock mutex without blocking |
| `try_lock_for` | try to lock mutex without blocking |
| `try_lock_until` | try to lock mutex without blocking |
| `unlock` | release mutex |

### Observer Functions

| Name | Description |
| --- | --- |
| owns_lock | tests if lock owns associated mutex |
| **operator bool** | tests if lock owns associated mutex |

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex m;
unsigned long long counter = 0;

void func() {
    for (int i = 0; i < 1000000; ++i) {
        // Create a lock object without locking the mutex.
        std::unique_lock<std::mutex> lock(m, std::defer_lock);
        // ...
        // Lock the mutex.
        lock.lock();
        ++counter;
        // The unique_lock destructor releases the mutex.
    }
}

int main() {
    std::thread t1(func);
    std::thread t2(func);
    t1.join();
    t2.join();
    std::cout << counter << '\n';
}
```

- std::lock variadic template function that can acquire multiple locks simultaneously without risk of deadlock (assuming the only locks involved are ones passed to lock)
- declaration:
```
template <class T1, class T2, class... TN>
void lock(T1&, T2&, TN& ...);
```
- takes as arguments one or more locks to be acquired

## Example: Acquiring Two Locks for Swap (Incorrect)

```cpp
#include <thread>
#include <vector>
#include <mutex>

class BigBuf // A Big Buffer
{
public:
    static constexpr int size() { return 16 * 1024 * 1024; }
    BigBuf() : data_(size()) {}
    BigBuf& operator=(const BigBuf&) = delete;
    BigBuf& operator=(BigBuf&&) = delete;
    void swap(BigBuf& other) {
        if (this == &other)
            return;
        // acquiring the two mutexes in this way can result in deadlock
        std::lock_guard<std::mutex> lock1(m_);
        std::lock_guard<std::mutex> lock2(other.m_);
        std::swap(data_, other.data_);
    }
    // ...
private:
    std::vector<char> data_;
    mutable std::mutex m_;
};

BigBuf a;
BigBuf b;

int main()
{
    std::thread t1([]() {
        for (int i = 0; i < 100000; ++i) a.swap(b);
    });
    std::thread t2([]() {
        for (int i = 0; i < 100000; ++i) b.swap(a);
    });
    t1.join(); t2.join();
}
```

## Example: Acquiring Two Locks for Swap

```cpp
#include <thread>
#include <vector>
#include <mutex>

class BigBuf // A Big Buffer
{
public:
    static constexpr int size() { return 16 * 1024 * 1024; }
    BigBuf() : data_(size()) {}
    BigBuf& operator=(const BigBuf&) = delete;
    BigBuf& operator=(BigBuf&&) = delete;
    void swap(BigBuf& other) {
        if (this == &other)
            return;
        std::unique_lock<std::mutex> lock1(m_, std::defer_lock);
        std::unique_lock<std::mutex> lock2(other.m_, std::defer_lock);
        std::lock(lock1, lock2);
        std::swap(data_, other.data_);
    }
    // ...
private:
    std::vector<char> data_;
    mutable std::mutex m_;
};

BigBuf a;
BigBuf b;

int main()
{
    std::thread t1([]() {
        for (int i = 0; i < 100000; ++i) a.swap(b);
    });
    std::thread t2([]() {
        for (int i = 0; i < 100000; ++i) b.swap(a);
    });
    t1.join(); t2.join();
}
```

- std::timed_mutex class provides mutex that allows timeout to be specified when acquiring mutex
- if mutex cannot be acquired in time specified, acquire operation fails (i.e., does not lock mutex) and error returned
- adds try_lock_for and try_lock_until member functions to try to lock mutex with timeout

```cpp
#include <vector>
#include <iostream>
#include <thread>
#include <mutex>
#include <chrono>

std::timed_mutex m;

void doWork() {
    for (int i = 0; i < 10000; ++i) {
        std::unique_lock<std::timed_mutex> lock(m,
            std::defer_lock);
        int count = 0;
        while (!lock.try_lock_for(
            std::chrono::microseconds(1))) {++count;}
        std::cout << count << '\n';
    }
}

int main() {
    std::vector<std::thread> workers;
    for (int i = 0; i < 16; ++i) {
        workers.emplace_back(doWork);
    }
    for (auto& t : workers) {t.join();}
}
```

