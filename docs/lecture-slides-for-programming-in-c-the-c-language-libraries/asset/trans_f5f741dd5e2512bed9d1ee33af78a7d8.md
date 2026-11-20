

## 示例：数据竞争和/或竞态条件（IntSet）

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

## 第 3.5.6 节

### 互斥量

- 互斥量是一种锁定机制，通过提供互斥来同步对共享资源的访问。
- 互斥量有两个基本操作：
  - acquire：锁定（即持有）互斥量
  - release：解锁（即释放）互斥量
- 任何给定时间，互斥量只能由一个线程持有。
- 如果线程尝试获取已被另一个线程持有的互斥量，该操作将阻塞直到可以获取互斥量，或者失败并报错。
- 持有（非递归）互斥量的线程不能重新锁定该互斥量。
- 线程在访问共享资源前获取互斥量，在完成资源访问后释放互斥量。
- 由于任何给定时间只能有一个线程持有互斥量，且共享资源仅由持有互斥量的线程访问，因此保证了互斥访问。

- std::mutex 类提供互斥量功能
- 不可移动且不可复制
- lock 成员函数获取互斥量（必要时阻塞）
- unlock 成员函数释放互斥量
- 拥有互斥量的线程不应尝试再次锁定互斥量
- 对给定互斥量的所有先前 unlock 操作与同一互斥量上的 lock 操作同步（synchronizes-with 关系将在后面讨论）

### Member Types

| 名称 | 描述 |
| :--- | :--- |
| `native_handle_type` | 底层互斥量实体的系统相关句柄类型 |

### Construction, Destruction, and Assignment

| 名称 | 描述 |
| :--- | :--- |
| 构造函数 | 构造互斥量 |
| 析构函数 | 销毁互斥量 |

### Other Member Functions

| 名称 | 描述 |
| :--- | :--- |
| lock | 获取互斥量，如果不可用则阻塞 |
| try_lock | 尝试在不阻塞的情况下锁定互斥量 |
| unlock | 释放互斥量 |
| native_handle | 获取底层互斥量实体的句柄 |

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

- std::lock_guard 是用于互斥量的 RAII 类
- 声明：
  - `template <class T> class lock_guard;`
- 模板参数 T 指定互斥量类型（例如 std::mutex、std::recursive_mutex）
- 避免意外忘记释放互斥量的问题（例如由于异常或忘记调用 unlock）
- 构造函数以互斥量作为参数
- 不可移动且不可复制
- 在构造函数中获取互斥量
- 在析构函数中释放互斥量
- 由于语言确保所有对象在生命周期结束时销毁，因此保证释放互斥量（即使由于抛出异常而跳过某些代码）
- 建议使用 lock_guard 而不是显式调用 lock 和 unlock

### Member Types

| 名称 | 描述 |
|---|---|
| `mutex_type` | 底层互斥量类型 |

### Construction, Destruction, and Assignment

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造锁卫士 |
| 析构函数 | 销毁锁卫士 |

## 示例：使用互斥量避免数据竞争（计数器）（lock_guard）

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

## std::scoped_lock 模板类

- `std::scoped_lock` 是用于互斥量的 RAII 类
- 声明：
  - `template <class... Ts> class scoped_lock;`
- 参数包 Ts 指定要锁定的互斥量类型
- 可与任何提供必要锁定接口的互斥量类型一起使用（例如 `std::mutex` 和 `std::recursive_mutex`）
- 构造函数接受一个或多个互斥量作为参数
- 互斥量在构造函数中获取并在析构函数中释放
- `scoped_lock` 对象**不可移动**且**不可复制**
- 使用 `scoped_lock` 避免意外未能释放互斥量的问题（例如由于异常或忘记调用 `unlock`）
- 在多个互斥量的情况下，获取互斥量时采用 `std::lock` 中的死锁避免算法（将在后面讨论）
- 建议使用 `scoped_lock` 而不是显式调用 `lock` 和 `unlock`
- `scoped_lock` 有效地取代（并扩展）`lock_guard`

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

## std::unique_lock 模板类

- `std::unique_lock` 是另一个用于互斥量的 RAII 类
- 声明：
  - `template <class T> class unique_lock;`
- 模板参数 T 指定互斥量类型（例如 std::mutex、std::recursive_mutex）
- 与 std::lock_guard 的情况不同，unique_lock 的情况不需要在 RAII 对象的整个生命周期内持有互斥量
- 可以选择在构造时是否获取互斥量
- 还可以在 unique_lock 对象的整个生命周期内多次获取和释放互斥量
- 销毁时，如果持有互斥量，则将其释放
- 由于析构函数始终保证释放互斥量，因此不会忘记释放互斥量
- unique_lock 用于希望能够转移锁所有权（例如从函数返回）或需要用于互斥量的 RAII 对象但不希望在 RAII 对象的整个生命周期内持有互斥量的情况
- *可移动* 但 *不可复制*

### Member Types

| 名称 | 描述 |
|---|---|
| `mutex_type` | 底层互斥量类型 |

### Construction, Destruction, and Assignment

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造独占锁 |
| 析构函数 | 销毁独占锁 |
| `operator=` | 移动赋值 |

### Locking Functions

| 名称 | 描述 |
|---|---|
| `lock` | 获取互斥量，如果不可用则阻塞 |
| `try_lock` | 尝试在不阻塞的情况下锁定互斥量 |
| `try_lock_for` | 尝试在不阻塞的情况下锁定互斥量 |
| `try_lock_until` | 尝试在不阻塞的情况下锁定互斥量 |
| `unlock` | 释放互斥量 |

