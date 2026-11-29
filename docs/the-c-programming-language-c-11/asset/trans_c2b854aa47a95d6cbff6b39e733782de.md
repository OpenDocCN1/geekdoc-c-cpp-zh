

## 5.3.2 Passing Arguments

Typically, a task needs data to work upon. We can easily pass data (or pointers or references to the data) as arguments. Consider:

```cpp
void f(vector<double>& v);    // function doing something with v

struct F {                     // function object: do something with v
    vector<double>& v;
    F(vector<double>& vv) : v(vv) { }
    void operator()();        // application operator; §3.4.3
};

int main()
{
    vector<double> some_vec {1, 2, 3, 4, 5, 6, 7, 8, 9};
    vector<double> vec2 {10, 11, 12, 13, 14};

    thread t1 {f, some_vec};   // f(some_vec) executes in a separate thread
    thread t2 {F(vec2)};      // F(vec2)() executes in a separate thread

    t1.join();
    t2.join();
}
```

Obviously, `F(vec2)` saves a reference to the argument vector in `F`. `F` can now use that array and hopefully no other task accesses `vec2` while `F` is executing. Passing `vec2` by value would eliminate that risk.

The initialization with `{f,some_vec}` uses a `thread` variadic template constructor that can accept an arbitrary sequence of arguments (§28.6). The compiler checks that the first argument can be invoked given the following arguments and builds the necessary function object to pass to the thread. Thus, if `F::operator()()` and `f` perform the same algorithm, the handling of the two tasks are roughly equivalent: in both cases, a function object is constructed for the `thread` to execute.

## 5.3.3 Returning Results

In the example in §5.3.2, I pass the arguments by non-**const** reference. I only do that if I expect the task to modify the value of the data referred to (§7.7). That’s a somewhat sneaky, but not uncommon, way of returning a result. A less obscure technique is to pass the input data by **const** reference and to pass the location of a place to deposit the result as a separate argument:

```cpp
void f(const vector<double>& v, double* res) // take input from v, place result in *res

class F {
public:
    F(const vector<double>& vv, double* p) : v(vv), res(p) { }
    void operator()();     // place result in *res

private:
    const vector<double>& v;     // source of input
    double* res;                 // target for output
};

int main()
{
    vector<double> some_vec;
    vector<double> vec2;
    // ...

    double res1;
    double res2;

    thread t1 {f, some_vec, &res1};   // f(some_vec, &res1) executes in a separate thread
    thread t2 {f, vec2, &res2};       // f(vec2, &res2) executes in a separate thread

    t1.join();
    t2.join();

    cout << res1 << ' ' << res2 << '\n';
}
```

I don't consider returning results through arguments particularly elegant, so I return to this topic in §5.3.5.1.

## 5.3.4 Sharing Data

Sometimes tasks need to share data. In that case, the access has to be synchronized so that at most one task at a time has access. Experienced programmers will recognize this as a simplification (e.g., there is no problem with many tasks simultaneously reading immutable data), but consider how to ensure that at most one task at a time has access to a given set of objects.

The fundamental element of the solution is a mutex, a “mutual exclusion object.” A thread acquires a mutex using a lock() operation:

```cpp
mutex m; // controlling mutex
int sh; // shared data

void f() {
    unique_lock<mutex> lck (m); // acquire mutex
    sh += 7; // manipulate shared data
} // release mutex implicitly
```

The unique_lock’s constructor acquires the mutex (through a call m.lock()). If another thread has already acquired the mutex, the thread waits (“blocks”) until the other thread completes its access. Once a thread has completed its access to the shared data, the unique_lock releases the mutex (with a call m.unlock()). The mutual exclusion and locking facilities are found in <mutex>.

The correspondence between the shared data and a **mutex** is conventional: the programmer simply has to know which **mutex** is supposed to correspond to which data. Obviously, this is error-prone, and equally obviously we try to make the correspondence clear through various language means.
For example:

```cpp
class Record {
public:
    mutex rm;
    // ...
};
```

It doesn't take a genius to guess that for a **Record** called *rec*, **rec.rm** is a **mutex** that you are supposed to acquire before accessing the other data of *rec*, though a comment or a better name might have helped a reader.

It is not uncommon to need to simultaneously access several resources to perform some action. This can lead to deadlock. For example, if **thread1** acquires **mutex1** and then tries to acquire **mutex2** while **thread2** acquires **mutex2** and then tries to acquire **mutex1**, then neither task will ever proceed further. The standard library offers help in the form of an operation for acquiring several locks simultaneously:

```cpp
void f()
{
    // ...
    unique_lock<mutex> lck1 {m1, defer_lock};   // defer_lock: don't yet try to acquire the mutex
    unique_lock<mutex> lck2 {m2, defer_lock};
    unique_lock<mutex> lck3 {m3, defer_lock};
    // ...
    lock(lck1, lck2, lck3);                      // acquire all three locks
    // ... manipulate shared data ...
} // implicitly release all mutexes
```

This **lock()** will only proceed after acquiring all its **mutex** arguments and will never block (“go to sleep”) while holding a **mutex**. The destructors for the individual **unique_locks** ensure that the **mutexes** are released when a **thread** leaves the scope.

Communicating through shared data is pretty low level. In particular, the programmer has to devise ways of knowing what work has and has not been done by various tasks. In that regard, use of shared data is inferior to the notion of call and return. On the other hand, some people are convinced that sharing must be more efficient than copying arguments and returns. That can indeed be so when large amounts of data are involved, but locking and unlocking are relatively expensive operations. On the other hand, modern machines are very good at copying data, especially compact data, such as **vector** elements. So don't choose shared data for communication because of “efficiency” without thought and preferably not without measurement.

### 5.3.4.1 Waiting for Events

Sometimes, a **thread** needs to wait for some kind of external event, such as another **thread** completing a task or a certain amount of time having passed. The simplest “event” is simply time passing. Consider:

```cpp
using namespace std::chrono;   // see §35.2
auto t0 = high_resolution_clock::now();
this_thread::sleep_for(milliseconds(20));
auto t1 = high_resolution_clock::now();
cout << duration_cast<nanoseconds>(t1 - t0).count() << " nanoseconds passed\n";
```

Note that I didn’t even need to launch a thread; by default, this_thread refers to the one and only thread (42.2.6).

I used duration_cast to adjust the clock’s units to the nanoseconds I wanted. See 54.1 and 35.2 before trying anything more complicated than this with time. The time facilities are found in <chrono>.

The basic support for communicating using external events is provided by condition_variable found in <condition_variable> (42.3.4). A condition_variable is a mechanism allowing one thread to wait for another. In particular, it allows a thread to wait for some condition (often called an event) to occur as the result of work done by other threads.

Consider the classical example of two threads communicating by passing messages through a queue. For simplicity, I declare the queue and the mechanism for avoiding race conditions on that queue global to the producer and consumer:

```cpp
class Message {   // object to be communicated
// ...
};

queue<Message> mqueue;         // the queue of messages
condition_variable mcond;      // the variable communicating events
mutex mmutex;                 // the locking mechanism
```

The types queue, condition_variable, and mutex are provided by the standard library.

The consumer() reads and processes Message:

```cpp
void consumer()
{
while(true) {
unique_lock<mutex> lck(mmutex);     // acquire mmutex
while (mcond.wait(lck)) { do nothing };  // release lock and wait;
// re-acquire lock upon wakeup
auto m = mqueue.front();            // get the message
mqueue.pop();
lck.unlock();                     // release lock
// ... process m ... }
}
```

Here, I explicitly protect the operations on the queue and on the condition_variable with a unique_lock on the mutex. Waiting on condition_variable releases its lock argument until the wait is over (so that the queue is non-empty) and then reacquires it.

The corresponding producer looks like this:

