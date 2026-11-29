
![](img/5a770be110e10d07c9c365ae98349a20_1225_0.png)

Consequently, a `thread` can be moved but not copied.

After being the source of a move, a `thread` no longer represents a thread of computation. In particular, it cannot be `join`ed.

The `thread::hardware_concurrency()` operation reports the number of tasks that can simultaneously proceed with hardware support. The exact meaning of that is architecture-dependent, but it is usually less than the number of threads offered by the operating system (e.g., through time multiplexing or time slicing) and sometimes higher than the number of processors or “cores.” For example, my little two-core laptop reports four hardware threads (it is using what is sometimes called *hyper-threading*).

# 42.2.1 Identity

Each thread of execution has a unique identifier represented as a value of type `thread::id`. If a `thread` does not represent a thread of execution, its `id` is the default `id`. The `id` of a `thread` `t` can be obtained by a call of `t.get_id()`.

The `id` of the current `thread` can be obtained by `this_thread::get_id()` (§42.2.6).

A `thread` can have its `id` be `id` if

- it has not had a task assigned,
- it has terminated,
- it has been moved from, or
- it has been `detach`ed.

Every `thread` has an `id`, but a system thread may still be running even though it does not have an `id` (i.e., after a `detach()`).

A `thread::id` can be copied, and `id`s can be compared with the usual comparison operators (`==`, `<`, etc.), output using `<<`, and hashed with a specialization `hash<thread::id>` (§31.4.3.4). For example:

```cpp
void print_id(thread& t)
{
    if (t.get_id()==id())
        cout << "I not joinable\n";
    else
        cout << "t's id is " << t.get_id() << '\n';
}
```

Note that `cout` is a global shared object so that those output statements are not guaranteed to produce output characters in a recognizable sequence unless you make sure that no two `threads` are writing to `cout` at the same time (§iso.27.4.1).

# 42.2.2 Construction

A **thread** constructor takes a task to be executed and the arguments required by that task. The number and types of arguments must match what the task requires. For example:

```cpp
void f0();               // no arguments
void f1(int);            // one int argument

thread t1 {f0};
thread t2 {f0,1};        // error: too many arguments
thread t3 {f1};          // error: too few arguments
thread t4 {f1,1};
thread t5 {f1,1,2};      // error: too many arguments
thread t6 {f1,"I'm being silly"}; // error: wrong type of argument
```

After construction, a **thread** starts executing its task as soon as the run-time system can acquire resources for it to run. Think of that as “immediately.” There is no separate “start the **thread**” operation.

If you want to build a set of tasks and link them together (e.g., to communicate through message queues), you first build the tasks as function objects and then – when they are all ready to run – start **threads**. For example:

```cpp
template<typename T>
class Sync_queue<T> { // a queue providing put() and get() without data races (§42.3.4)
    // ...
};

struct Consumer {
    Sync_queue<Message>& head;
    Consumer(Sync_queue<Message>& q) :head(q) {}
    void operator()(); // get messages from head
};

struct Producer {
    Sync_queue<Message>& tail;
    Producer(Sync_queue<Message>& q) :tail(q) {}
    void operator()(); // put messages on tail
};

Sync_queue<Message> mq;
Consumer c {mq};        // make tasks and “wire them together”
Producer p {mq};

thread pro {p};         // finally: start threads
thread con {c};

// ...
```

Trying to intersperse **thread** creation with the setup of connections among the tasks to be run by the **threads** can easily become complicated and error-prone.

The **thread** constructors are variadic templates (\S28.6). This implies that to pass a reference to a **thread** constructor, we must use a reference wrapper (§33.5.1). For example:

```cpp
void my_task(vector<double>&& arg);

void test(vector<double>&& v)
{
    thread my_thread1 (my_task, v);        // Oops: pass a copy of v
    thread my_thread2 (my_task, ref(v));     // OK: pass v by reference
    thread my_thread3 ([&v]{ my_task(v);}); // OK: dodge the ref() problem
}
```

The problem is that the variadic template uses `std::move` or some equivalent mechanism, so that a reference is by default dereferenced and the result copied. So, if **v** was **(1,2,3)** and **my_task** increments elements, **thread1** would never have any effect on **v**. Note that all three **threads** have a data race on **v**; this is an example of calling conventions, not of good concurrent programming style.

A default-constructed **thread** is primarily useful as the target for a move. For example:

```cpp
vector<thread> worker(1000); // 1000 default threads
for (int i=0; i<worker.size(); ++i) {
    // ... compute argument for worker[i] and create worker thread tmp ...
    worker[i] = move(tmp);
}
```

Moving a task from one **thread** to another does not affect its execution. A **thread** move simply changes what the **threads** refer to.

# 42.2.3 Destruction

Obviously, the **thread** destructor destroys the **thread** object. To prevent a system thread from accidentally outliving its **thread**, the **thread** destructor calls **terminate()** to terminate the program if the **thread** is **joinable()** (that is, if **get_id()!=id()**). For example:

```cpp
void heartbeat()
{
    while(true) {
        output(std::clock::now());
        this_thread::sleep_for(second(1)); // §42.2.6
    }
}

void run()
{
    thread t (heartbeat);
}
// terminate because heartbeat() is still running at the end of t's scope
```

If you really need to have a system thread proceed beyond the lifetime of its **thread** see \S42.2.5.

# 42.2.4 join()

A `t.join()` tells the current thread not to proceed until `t` completes. For example:

```cpp
void tick(int n)
{
    for (int i=0; i!=n; ++i) {
        this_thread::sleep_for(second(1)); // §42.2.6
        output("Alive!");
    }
}

int main()
{
    thread timer {tick,10};
    timer.join();
}
```

This will output Alive! ten times at about 1-second intervals. Had the `timer.join()` been missing, the program would have terminated before `tick()` could have printed anything. The `join()` made the main program wait for the timer to complete.

As mentioned in §42.2.3, trying to have a thread execute past the end of its scope (or more generally, after its destructor is run) without calling `detach()` is considered a fatal (for the program) error. However, we can forget `join()` for a thread. When we view `thread` as a resource, we see that RAII (§5.2, §13.3) applies. Consider a simple test example:

```cpp
void run(int t, int n) // warning: really poor code
{
    thread t1 {f};
    thread t2;
    vector<Foo> v;
    if (t<0) {
        thread t3 {g}; // ...
        t2 = move(t3); // move t3 to outer scope
    }
    v[i] = Foo(); // might throw ...
    t1.join();
    t2.join();
}
```

Here, I have made several bad mistakes. In particular:

- We may never reach the two `join()`s at the end. In that case, the destructor for `t1` will terminate the program.
- We may reach the two `join()`s at the end without the move `t2=move(t3)` having executed. In that case, `t2.join()` will terminate the program.

For this kind of thread use, we need a destructor that implicitly `join()`s. For example:

```cpp
struct guarded_thread : thread {
    using thread::thread;
    guarded_thread() { }
    ~guarded_thread() {
        if (joinable())
            join();
    }
};
```

Unfortunately, `guarded_thread` is not a standard-library class, but in the best RAII tradition `guarded_thread` makes our code shorter and less error-prone. For example:

```cpp
void run2(int i, int n)    // simple use of a guard
{
    guarded_thread t1 {0};
    guarded_thread t2;
    vector<foo> v;
    // ...
    if (i < n) {
        thread t3 {g};
        // ...
        t2 = move(t3);    // move t3 to outer scope
    }
    v[i] = foo();    // might throw
    // ...
}
```

But why doesn’t the `thread`’s destructor join? There is a long-standing tradition of using system threads that “live forever” or decide for themselves when to terminate. Had it worked, the `timer` executing `tick()` (§42.2.2) would have been an example of such a thread. Threads monitoring data structures provide many more examples. Such threads (and processes) are often called `daemons`. Another use for detached threads is to simply initiate a thread to complete a task and forget about it. Doing so leaves the “housekeeping” to the run-time system.

# 42.2.5 `detach()`

Accidentally letting a `thread` try to execute beyond its destructor is considered a very bad error. If you really want a system thread to outlive its `thread` (handle), use `detach()`. For example:

```cpp
void run2()
{
    thread t {heartbeat};
    t.detach();    // let heartbeat run independently
}
```

I have a philosophical problem with detached threads. Given a choice, I would prefer to:

- know exactly which threads are running,
- be able to determine if threads are making progress as expected,
- be able to check if threads that are supposed to delete themselves really do so,
- be able to know whether it is safe to use the results of a thread,
- be sure that all resources associated with a thread are properly released, and
- be sure that a thread does not try to access objects from the scope in which it was created after that scope has been destroyed.
