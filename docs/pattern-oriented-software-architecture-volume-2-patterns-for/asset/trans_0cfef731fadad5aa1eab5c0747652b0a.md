

```cpp
private:
    // pointer to the lock we're managing.
    Lock *lock_;
    // Records if the lock was acquired successfully.
    bool owner_;
};
```

- 参数化类型。在此方法中，定义一个由将被自动获取和释放的锁类型参数化的模板守卫类。

- 以下示例展示了一个由 LOCK 模板参数策略化的 Guard 类：

```cpp
template <class LOCK>
class Guard {
public:
    // Store a pointer to the lock and acquire the lock.
    Guard (LOCK &lock) : lock_ (&lock), owner_ (false)
    { lock_->acquire (); owner_ = true; }

    // Release the lock when the guard goes out of scope,
    // but only if <<acquire>> succeeded.
    ~Guard () { if (owner_) lock_->release (); }

private:
    // pointer to the lock we're managing.
    LOCK *lock_;

    // Records if the lock is held by this object.
    bool owner_;

    // ... disallow copying and assignment ...
};
```

- 3 更新组件接口和实现。同步机制被策略化后，组件可以使用这些机制来保护其临界区，要么显式地获取或释放锁，要么使用实现活动 2.2（336）中定义的守卫类。后一种方法遵循作用域锁定习惯法（325）。根据所使用的是多态类型策略还是参数化类型策略，锁可以作为构造函数中的参数传递给组件，也可以通过向组件声明添加锁模板参数来传递。无论哪种情况，传递给组件的锁都必须遵循守卫类所期望的签名，如实现活动 2.2（336）中所述。

我们的文件缓存组件的这个版本接收一个多态锁参数：

```cpp
class File_Cache {
public:
  // Constructor.
  File_Cache (Lock &l): lock_ (l) { }

  // A method.
  void *lookup (const string &path) const {
    // Use the Scoped Locking idiom to acquire
    // and release the <lock> automatically.
    Guard guard (*lock_);
    // Implement the <lookup> method.
  }

  // ...
private:
  // The polymorphic strategized locking object.
  mutable Lock *lock_;
  // Other data members and methods go here...
};
```

同样，我们可以定义文件缓存的模板化版本：

```cpp
template <class LOCK>
class File_Cache {
public:
  // A method.
  const void *lookup (const string &path) const {
    // Use the Scoped Locking idiom to acquire
    // and release the <lock> automatically.
    Guard<LOCK> guard (lock_);
    // Implement the <lookup> method.
  }

  // ...
private:
  // The parameterized type strategized locking object.
  mutable LOCK lock_;
  // Other data members and methods go here...
};
```

如果 C++ 编译器支持默认模板参数，添加默认 LOCK 以处理最常见的用例可能很有用。例如，我们可以将默认 LOCK 定义为读写锁：

```cpp
template <class LOCK = RW_Lock>
class File_Cache { /* ... */ }
```

- 4 修订组件实现以避免死锁并消除不必要的锁定开销。如果发生组件内方法调用，开发人员必须仔细设计其组件实现，以避免自死锁和不必要的同步开销。线程安全接口模式 [345] 提供了一种直接的技术来防止这些问题。

- 5 定义一组具有统一接口的锁定策略，以支持各种特定于应用程序的并发设计。常见的锁定策略包括递归和非递归互斥量、读写锁、信号量和文件锁。

在应用多态方法时，将锁定策略实现为抽象类 Lock 的子类，如实现活动 2（335）中所述。如果使用参数化类型，请确保所有具体锁实现都遵循实现活动 2（335）中定义的锁签名。

除了 Wrapper Facade（47）中定义的 Thread_Mutex 锁定策略外，Null_Mutex 也出奇地有用。此类为单线程应用程序和组件定义了一种高效的锁定策略：

```cpp
class Null_Mutex {
public:
    Null_Mutex () { }
    ~Null_Mutex () { }
    void acquire () { }
    void release () { }
};
```

Null_Mutex 中的所有方法都是空的 C++ 内联函数，优化编译器可以将其完全删除。此类是空对象模式 [PLOPD3] 的示例，它通过定义一个“无操作”占位符来简化应用程序，从而删除组件实现中的条件语句。Null_Mutex 和其他锁定策略的用法出现在示例解决部分。

如果现有锁定机制具有不兼容的接口，请使用 Wrapper Facade（47）或 Adapter [GoF95] 模式来确保接口符合组件同步方面所期望的签名。

以下类封装了 Wrapper Facade 模式（47）实现部分中的 Thread_Mutex，从而将其连接到我们的多态锁包装器层次结构：

```cpp
class Thread_Mutex_Lock : public Lock {
public:
  // Acquire and release the lock.
  virtual void acquire () { lock_.acquire (); }
  virtual void release () { lock_.release (); }
private:
  // Concrete lock type.
  Thread_Mutex lock_;
};
```

我们可以应用策略化锁定模式的参数化类型形式，为各种单线程和多线程并发模型实现一个针对 Web 服务器内容进行调优的文件缓存：

- 单线程文件缓存。
  `typedef File_Cache<Null_Mutex> Content_Cache;`
- 使用线程互斥量的多线程文件缓存。
  `typedef File_Cache<Thread_Mutex> Content_Cache;`
- 使用读写锁的多线程文件缓存。
  `typedef File_Cache<RW_Lock> Content_Cache;`
- 使用支持默认模板参数的 C++ 编译器的多线程文件缓存，锁默认为读写锁，如实现活动 3（337）中声明。
  `typedef File_Cache<> Content_Cache;`

请注意，在每种配置中，Content_Cache 接口和实现都无需更改。这种灵活性源于策略化锁定模式，该模式将同步方面抽象为“可插拔”的参数化类型。此外，锁定细节已通过 C++ typedef 进行策略化。因此，定义一个不向应用程序公开同步方面的 Content_Cache 对象非常简单：

```cpp
Content_Cache cache;
```

## 变体

### 桥接策略

不幸的是，实现活动 3（337）中配置多态文件缓存与配置模板化文件缓存不同，因为作为指针实现的多态锁不能作为参数传递给模板化 File_Cache 和 Guard 类。相反，我们需要一个“真实”对象，而不是对象的指针。幸运的是，Bridge 模式 [GoF95] 可以帮助我们实现一组适用于多态和参数化类型方法的锁定策略。要应用此桥接策略变体，我们只需定义一个额外的抽象类来封装多态锁，并可将其配置为多态锁。然后，此抽象类的实例可以统一传递给多态和模板化组件。

将实现活动 2（335）中定义的多态锁层次结构视为 Bridge 实现类层次结构。然后，可以使用以下抽象类来封装此层次结构：

```cpp
class Lock_Abstraction {
    public:
    // Constructor stores a reference to the base class.
    Lock_Abstraction (Lock &l): lock_ (l) { }

    // Acquire the lock by forwarding to the
    // polymorphic acquire() method.
    void acquire () { lock_.acquire (); }

    // Release the lock by forwarding to the
    // polymorphic release() method.
    void release () { lock_.release (); }

    private:
    // Maintain a reference to the polymorphic lock.
    Lock &lock_;
};
```

请注意，此设计允许我们使用单个 Lock_Abstraction 类来初始化我们的多态和参数化 File_Cache 和 Guard 类，该类可以配置为我们锁定机制层次结构中的具体锁。

由于使用了这种策略化锁定变体，锁定机制家族变得更加可重用且更易于跨应用程序应用。但是请注意，虽然此方案灵活，但实现起来也更复杂。因此应谨慎使用。

