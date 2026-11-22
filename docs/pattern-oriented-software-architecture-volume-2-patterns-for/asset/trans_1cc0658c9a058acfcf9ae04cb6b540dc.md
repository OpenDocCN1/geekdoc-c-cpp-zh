

每个代理支持的数据结构和方法。它还在对线程特定对象调用指定方法之前，对线程特定对象集执行所有必要操作。参数化可以消除与多态相关的间接引用，从而提高代理的性能。

使用参数化类型策略时出现的一个关键设计问题是，选择一种方便的机制来访问代理封装的线程特定对象的方法。特别是，不同类型的线程特定对象具有不同的接口。因此，访问这些对象的机制无法定义任何具体服务方法。这与上面描述的多态策略不同。

解决此问题的一种方法是使用智能指针 [Mey95]，例如 `operator->`，也称为 C++ 箭头运算符 [Str97]。该运算符允许客户端应用程序线程访问代理，就像直接访问线程特定对象一样。`operator->` 方法会得到 C++ 编译器的特殊处理。它首先获取适当类型线程特定对象的指针，然后委托在其上调用的原始方法。

访问线程特定对象方法的另一种通用方式是应用扩展接口模式 [141]。此解决方案为代理引入了一种通用方法，允许客户端检索配置的线程特定对象支持的具体接口。

在我们的示例中，我们使用 C++ 参数化类型来定义一个类型安全的模板，应用程序可以使用该模板与具体的线程特定对象实例化线程特定对象代理：

```
template <class TYPE>
class TS_Proxy {
public:
    // Constructor and destructor.
    TS_Proxy ();
    ~TS_Proxy ();

    // Define the C++ '->' and '*' operators to access
    // the thread-specific <TYPE> object.
    TYPE *operator-> () const;
    TYPE &operator* () const;

private:
    // Key that uniquely identifies the 'logically'
    // global object that 'physically' resides locally
    // in thread-specific storage.
    mutable pthread_key_t key_;

    // "First time in" flag.
    mutable bool once_;

    // Avoid race conditions during initialization.
    mutable Thread_Mutex keylock_;

    // A static cleanup hook method that deletes
    // dynamically allocated memory.
    static void cleanup_hook (void *ptr);
};
```

此线程特定代理模板由将通过线程特定存储访问的对象类型进行参数化。此外，它定义了 C++ 智能指针 operator-> 以访问类型 TYPE 的线程特定对象。

## 2.2 实现线程特定对象代理的创建和销毁。

无论我们应用多态策略还是参数化类型策略来定义线程特定对象代理，都必须管理线程特定对象代理的创建和销毁。

我们线程特定对象代理模板类的构造函数非常简单，它仅初始化对象的数据成员：

```
template <class TYPE>
TS_Proxy<TYPE>::TS_Proxy () : once_ (false), key_ (0) { }
```

通常，代理的构造函数不会在构造函数中分配键或新的线程特定对象实例，原因有二：

- 线程特定存储语义。线程特定对象代理通常由一个线程创建，例如应用程序的主线程，该线程与使用代理的线程不同。因此，在构造函数中预初始化新的线程特定对象没有好处，因为该实例只能由创建它的线程访问。

- 延迟创建。在某些操作系统中，键是有限资源，不应在绝对必要之前分配。因此，应将它们的创建推迟到首次调用代理方法时。在我们的示例实现中，此时间点发生在 operator-> 方法中。

线程特定对象代理的析构函数给我们带来了几个棘手的设计问题。'显而易见'的解决方案是释放由键工厂分配的键。然而，这种方法存在几个问题：

- 不可移植性。编写可移植地释放键的代理析构函数很困难。例如，Solaris 线程与 Win32 和 POSIX Pthreads 不同，缺乏释放不再需要的键的 API。

- 竞争条件。Solaris 线程不提供释放键的 API 的一个原因是，高效且正确实现这一点很困难。问题是，每个线程维护键引用的对象的独立副本。只有在所有线程都退出且内存被回收后，才能安全地释放键。

由于这些问题，代理的析构函数通常是一个 'no-op'。这意味着我们在此实现中不回收键。因此，我们不实现析构函数，而是实现一个线程退出钩子函数，如实现活动 1.5 (489) 中所讨论。当线程退出时，线程特定存储实现会自动调度此钩子。它删除线程特定对象，从而确保调用对象的析构函数。

我们 TS_Proxy 类的析构函数是一个 'no-op'：

```
template <class TYPE>
TS_Proxy<TYPE>::~TS_Proxy () { }
```

为了确保调用正确的析构函数，线程退出钩子在删除之前将其 ptr 参数强制转换为适当 TYPE 的指针：

```
template <class TYPE>
void TS_Proxy<TYPE>::cleanup_hook (void *ptr) {
  // This cast invokes the destructor (if exists).
  delete (TYPE *) ptr;
}
```

请注意，cleanup_hook() 在 TS_Proxy 类中定义为静态方法。通过将此方法定义为静态，它可以作为指向函数的线程退出钩子传递给 pthread_key_create()。

## 2.3 实现对线程特定对象的访问。

如前所述，访问由代理表示的线程特定对象的方法有两种一般策略——多态和参数化类型。

使用多态策略时，每个具体代理的接口必须包含该类所代表的线程特定对象提供的所有方法。具体代理中的方法实现通常执行四个步骤：

- 创建一个新键，如果尚未创建此类线程特定对象。我们必须通过防止多个线程同时为同一 TYPE 的线程特定对象创建新键来避免竞争条件。我们可以通过应用双重检查锁定优化模式 (365) 来解决此问题。

- 该方法接下来必须使用代理拥有的键，通过其线程特定对象集获取线程特定对象。

- 如果对象尚不存在，则按需创建它。

- 请求的操作转发到线程特定对象。任何操作结果都返回到客户端应用程序线程。

为了避免在每个代理方法中重复此代码，我们建议在线程特定对象代理基类中引入一个辅助方法，以实现这些一般步骤。

使用参数化类型实例化通用代理时，可以应用实现活动 2.1 (492) 中描述的智能指针和扩展接口模式 (365) 策略，以实现任何线程特定对象方法的通用访问机制。类似于多态策略，通用访问机制必须遵循上述实现步骤。

通过使用参数化类型策略并重载 C++ 箭头运算符 operator->，应用程序可以调用 TS_Proxy 实例上的方法，就像调用 TYPE 参数实例上的方法一样。C++ 箭头运算符控制对类 TYPE 的线程特定对象的所有访问。它执行大部分工作，如下所示：

```
template <class TYPE>
TYPE *TS_Proxy<TYPE>::operator->() const {
  TYPE *tss_data = 0;
  // Use the Double-Checked Locking Optimization
  // pattern to avoid excessive locking.
  if (!tss_data) {
    // Use Scoped Locking idiom to ensure <keylock_>
    // is acquired to serialize critical section.
    Guard <Thread_Mutex> guard (keylock_);
    if (!tss_data) {
      pthread_key_create (&key_,
                          cleanup_hook);
      // Must create last so that other threads
      // don't use the key until it's created.
      once_ = true;
    }
    // <Guard> destructor releases the lock.
  }
  // Get data from thread-specific storage. Note that no
  // locks are required, because this thread's own copy
  // of the thread-specific object will be accessed.
  pthread_getspecific (key_, (void **) &tss_data);
  // Check if it's the first time in for this thread.
  if (tss_data == 0) {
    // Allocate memory dynamically off the heap,
    tss_data = new TYPE;
    // Store pointer in thread-specific storage.
    pthread_setspecific (key_, (void *) tss_data);
  }
  return tss_data;
}
```

