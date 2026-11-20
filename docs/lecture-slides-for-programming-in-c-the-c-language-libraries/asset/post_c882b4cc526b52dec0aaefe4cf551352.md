
## Example: Data Race and/or Race Condition (IntSet)

```
#include <thread>
#include <iostream>
#include <set>

class IntSet {
public:
    bool contains(int i) const
    {return s_.find(i) != s_.end();}
    void add(int i)
    {s_.insert(i);}
private:
    std::set<int> s_;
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

## Section 3.5.6

### Mutexes

- A mutex is a locking mechanism used to synchronize access to a shared resource by providing mutual exclusion.
- A mutex has two basic operations:
  - acquire: lock (i.e., hold) the mutex
  - release: unlock (i.e., relinquish) the mutex
- A mutex can be held by only one thread at any given time.
- If a thread attempts to acquire a mutex that is already held by another thread, the operation will either block until the mutex can be acquired or fail with an error.
- A thread holding a (nonrecursive) mutex cannot relock the mutex.
- A thread acquires the mutex before accessing the shared resource and releases the mutex when finished accessing the resource.
- Since only one thread can hold a mutex at any given time and the shared resource is only accessed by the thread holding the mutex, mutually-exclusive access is guaranteed.

- std::mutex class provides mutex functionality
- not movable and not copyable
- lock member function acquires mutex (blocking as necessary)
- unlock member function releases mutex
- thread that owns mutex should not attempt to lock mutex again
- all prior unlock operations on given mutex synchronize with lock operation (on same mutex) (synchronizes-with relationship to be discussed later)

### Member Types

| Name | Description |
| :--- | :--- |
| `native_handle_type` | system-dependent handle type for underlying mutex entity |

### Construction, Destruction, and Assignment

| Name | Description |
| :--- | :--- |
| constructor | construct mutex |
| destructor | destroy mutex |

### Other Member Functions

| Name | Description |
| :--- | :--- |
| lock | acquire mutex, blocking if not available |
| try_lock | try to lock mutex without blocking |
| unlock | release mutex |
| native_handle | get handle for underlying mutex entity |

```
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
  - `template <class T> class lock_guard;`
- template parameter T specifies type of mutex (e.g., std::mutex, std::recursive_mutex)
- avoids problem of inadvertently forgetting to release mutex (e.g., due to exception or forgetting unlock call)
- constructor takes mutex as argument
- not movable and not copyable
- acquires mutex in constructor
- releases mutex in destructor
- since language ensures that all objects destroyed at end of lifetime, release of mutex guaranteed (even if some code skipped due to thrown exception)
- advisable to use lock_guard instead of calling lock and unlock explicitly

### Member Types

| Name | Description |
|---|---|
| `mutex_type` | underlying mutex type |

### Construction, Destruction, and Assignment

| Name | Description |
|---|---|
| constructor | construct lock guard |
| destructor | destroy lock guard |

## Example: Avoiding Data Race Using Mutex (Counter) (lock_guard)

```
#include <iostream>
#include <thread>
#include <mutex>

std::mutex m;
unsigned long long counter = 0;

void func() {
    for (int i = 0; i < 1000000; ++i) {
        // lock_guard constructor acquires mutex
        std::lock_guard lock(m);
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
    std::lock_guard lg(m_);
    return s_.find(i) != s_.end();
  }

  void add(int i) {
    std::lock_guard lg(m_);
    s_.insert(i);
  }

private:
  std::set<int> s_;
  mutable std::mutex m_;
};

IntSet s;

int main() {
  std::thread t1([&]() {
    for (int i = 0; i < 1000; ++i) s.add(2 * i);
  });
  std::thread t2([&]() {
    for (int i = 0; i < 1000; ++i) s.add(2 * i + 1);
  });
  t1.join(); t2.join();
  std::cout << s.contains(1000) << '\n';
}
```

## The std::scoped_lock Template Class

- `std::scoped_lock` is RAII class for mutexes
- declaration:
  - `template <class... Ts> class scoped_lock;`
- parameter pack Ts specifies types of mutexes to be locked
- can be used with any mutex types providing necessary locking interface (e.g., `std::mutex` and `std::recursive_mutex`)
- constructor takes one or more mutexes as arguments
- mutexes acquired in constructor and released in destructor
- `scoped_lock` objects are **not movable** and **not copyable**
- using `scoped_lock` avoids problem of inadvertently failing to release mutexes (e.g., due to exception or forgetting `unlock` calls)
- in multiple mutex case, employs deadlock avoidance algorithm from `std::lock` (discussed later) when acquiring mutexes
- advisable to use `scoped_lock` instead of calling `lock` and `unlock` explicitly
- `scoped_lock` effectively replaces (and extends) `lock_guard`

```cpp
#include <thread>
#include <iostream>
#include <unordered_set>
#include <mutex>

class IntSet {
public:
  bool contains(int i) const {
    std::scoped_lock lock(m_);
    return s_.find(i) != s_.end();
  }

  void add(int i) {
    std::scoped_lock lock(m_);
    s_.insert(i);
  }
private:
  std::unordered_set<int> s_;
  mutable std::mutex m_;
};

IntSet s;

int main() {
  std::thread t1([&]() {
    for (int i = 0; i < 10'000; ++i) s.add(2 * i);
  });
  std::thread t2([&]() {
    for (int i = 0; i < 10'000; ++i) s.add(2 * i + 1);
  });
  t1.join(); t2.join();
  std::cout << s.contains(1000) << '\n';
}
```

## The std::unique_lock Template Class

- `std::unique_lock` is another RAII class for mutexes
- declaration:
  - `template <class T> class unique_lock;`
- template parameter T specifies type of mutex (e.g., std::mutex, std::recursive_mutex)
- unlike case of std::lock_guard, in case of unique_lock do not have to hold mutex over entire lifetime of RAII object
- have choice of whether to acquire mutex upon construction
- also can acquire and release mutex many times throughout lifetime of unique_lock object
- upon destruction, if mutex is held, it is released
- since mutex is always guaranteed to be released by destructor, cannot forget to release mutex
- unique_lock is used in situations where want to be able to transfer ownership of lock (e.g., return from function) or RAII object needed for mutex but do not want to hold mutex over entire lifetime of RAII object
- *movable* but *not copyable*

### Member Types

| Name | Description |
|---|---|
| `mutex_type` | underlying mutex type |

### Construction, Destruction, and Assignment

| Name | Description |
|---|---|
| constructor | construct unique lock |
| destructor | destroy unique lock |
| `operator=` | move assign |

### Locking Functions

| Name | Description |
|---|---|
| `lock` | acquire mutex, blocking if not available |
| `try_lock` | try to lock mutex without blocking |
| `try_lock_for` | try to lock mutex without blocking |
| `try_lock_until` | try to lock mutex without blocking |
| `unlock` | release mutex |
