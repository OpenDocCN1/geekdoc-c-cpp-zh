

## 使用普通字符串：单线程

假设我们希望程序记录下遇到的最后一条错误消息，并自动为其添加生成消息的时间戳。我们可以使用全局字符串值，并配合获取和设置状态的辅助函数来实现：

```
// Example A-1: A simple error recording subsystem
//
String err;
int count = 0;
String GetError()
{
    return err;
}
String SetError( const String& msg )
{
    err = AsString( ++count ) + ": ";
    err += msg;
    err += " (" + TimeAsString() + ")";
    return err;
}
```

只要程序是单线程的，我们就不必担心 GetError() 或 SetError() 在不同线程上同时被调用，一切都没问题。例如，给定：

```
String newer = SetError( "A" );
newer += " (set by A)";
cout << newer << endl;
// ...later...
newer = SetError( "B" );
newer += " (set by B)";
cout << newer << endl;
```

输出将类似于：

- 1: A (12:01:09.65) (set by A)
- 2: B (12:01:09.125) (set by B)

## 使用普通字符串：多线程

即使你已经熟悉线程安全问题，并知道如何通过使用互斥锁序列化访问来安全地在线程间共享资源，也请浏览本节。它为后面更详细的示例奠定了基础。

简而言之，如果程序是多线程的，情况会有些不同。GetError() 和 SetError() 之类的函数可能会在不同线程上同时被调用。在这种情况下，对这些函数的调用可能会交错，它们将不再像上面最初编写的那样正常工作。例如，考虑如果以下两段代码可能同时执行会发生什么：

```
// thread A
String newerr = SetError( "A" );
newerr += " (set by A)";
cout << newerr << endl;
```

```
// thread B
String newerr = SetError( "B" );
newerr += " (set by B)";
cout << newerr << endl;
```

出错的方式有很多种。下面是一种情况：假设线程 A 正在运行，在 SetError( "A" ) 调用内部，它将 err 设置为 "1. "，此时操作系统决定抢占它并切换到线程 B。线程 B 完全执行；然后线程 A 被重新激活并运行至完成。输出将是

2: B (12:01:09.125) (set by B)
2: B (12:01:09.125A) (12:01:09.195) (set by A)

很容易编造出产生更奇怪输出的情况，1 但实际上，你能得到如此合理的结果已经算幸运了。因为线程的执行可能在任何地方被抢占，包括在 String 操作（例如 String::operator+() 本身）的中途，你更有可能只是看到间歇性崩溃，因为不同线程上的 String 成员函数试图同时更新同一个 String 对象。（如果你没有立即看到这个问题，试着编写这些 String 成员函数，看看如果它们的执行被交错会发生什么。）

1. 仅在线程的 SetError() 调用和随后的 cout 语句之间中断它，就可能影响输出的顺序（尽管不影响内容）。读者练习：与 cout 本身相关的线程安全问题有哪些，无论是在标准 iostreams 子系统内部，还是在调用代码中？首先考虑部分输出的顺序。

纠正此问题的方法是确保同一时间只有一个线程在操作共享资源。我们通过使用互斥锁或类似设备对函数进行“序列化”，以防止函数交错。但是，谁应该负责进行序列化？我们可以在两个层级上进行此操作。主要的权衡是：操作层级越低，需要进行的锁定就越多，往往是不必要的。这是因为较低层级不知道对于给定操作是否需要获取锁，因此它们每次都要执行，以防万一。过度锁定是一个主要问题，因为在大多数系统上，获取互斥锁通常是一项昂贵的操作，其成本接近或超过通用动态内存分配的成本。

- 1. [错误] 在 String 成员函数内进行锁定。这样一来，String 类本身将承担其所有对象线程安全的责任。这是一个糟糕的选择，原因有二（可能显而易见）。首先，它没有解决问题，因为粒度不正确。选项 1 只能确保 String 对象不会损坏。（也就是说，就 String 而言，它们仍然是有效的 String 对象。）但它无法解决 SetError() 函数的交错问题。（String 对象仍可能持有意外值，正如刚才所示，这意味着就 Error 模块而言，它们不是有效的错误消息。）其次，它会严重降低性能，因为锁定的频率远高于必要程度——至少每个变更 String 的操作都要锁定一次，甚至可能对非变更操作也进行锁定！

- 2. [正确] 在拥有/操作 String 对象的代码中进行锁定。这始终是正确的选择。锁定不仅在真正需要时才进行，而且始终在正确的粒度上进行。我们锁定“一个操作”，这里的操作不是低级的 String 成员函数，而是高级的 Error 模块消息格式化函数。此外，用于对错误字符串进行序列化的额外代码被隔离在 Error 模块中。

- 3. [有问题] 两者都做。在目前的示例中，仅选项 2 就足够了。选项 1 显然是一个糟糕的选择，你可能会奇怪我为什么要提及它。原因很简单：在后面的讨论中，我们将看到为什么写时复制“优化”迫使我们做出那个降低性能的选择，并在类内部进行所有锁定。但是，由于（如前所述）仅选项 1 并不能真正解决整个问题，我们最终可能不得不同时进行选项 1 和选项 2，而不是二选一。正如你所料，这纯粹是坏消息。

在我们的示例中，实现选项 2 意味着 Error 子系统应负责对其拥有的 String 对象的访问进行序列化。下面是一种典型的做法：

```
// Example A-2: A thread-safe error recording subsystem

String err;
int count = 0;
Mutex m; // to protect the err and count values

String GetError()
{
    Lock<Mutex> l(m); //---enter mutual exclusion block-----
    String ret = err;
    l.Unlock(); //---exit mutual exclusion block-----
    return ret;
}

String SetError( const String& msg )
{
    Lock<Mutex> l(m); //---enter mutual exclusion block-----
    err = AsString( ++count ) + ": ";
    err += msg;
    err += " (" + TimeAsString() + ")";
    String ret = err;
    l.Unlock(); //---exit mutual exclusion block-----
    return ret;
}
```

一切都没问题，因为就 err 和 count 而言，每个函数体现在都是原子的，不会发生交错。SetError() 调用会自动序列化，因此它们的函数体根本不会重叠。

有关线程、临界区、互斥锁、信号量、竞态条件、哲学家就餐问题以及许多有趣的相关主题的更多细节，请参考任何一本关于操作系统或多线程编程的优秀教材。从现在开始，我将假设你了解基础知识。

## 辅助锁管理器

假设示例 A-2 和此处显示的类似代码使用了一个辅助锁管理器类。该辅助类确保锁能够及时获取，并且随后恰好释放一次。将这些知识封装在管理器类中，可以让像示例 A-2 这样的代码更具异常安全性，避免出现诸如在 String 操作抛出异常时留下已获取却永不释放的锁等尴尬情况。

Lock 辅助类大致如下：

```
template<typename T>
class Lock
{
public:
    Lock( T& t )
    : t_(t)
    , locked_(true)
    {
        t_.Lock();
    }
    ~Lock()
    {
        Unlock();
    }
    void Unlock()
    {
        if( locked_ )
        {
            t_.Unlock();
            locked_ = false;
        }
    }
private:
    T& t_;
    bool locked_;
};
```

