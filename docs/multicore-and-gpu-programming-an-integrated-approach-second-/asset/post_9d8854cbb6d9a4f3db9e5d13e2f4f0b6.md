
- wait: forces a thread to block. To eliminate the need for the programmer to separately unlock–lock the mutex controlling entry to the monitor, a reference to this mutex is passed to the method for performing these operations automatically.
- wait_for: forces a thread to block for a specified amount of time or until it receives a signal.
- wait_until: similar to wait_for, but the time-out is triggered when a specific time point is reached.
- notify_one: notifies one of the blocked threads.
- notify_all: notifies all blocked threads. They will all run, one-by-one, inside the monitor.

C++11 offers an overloaded version of the `wait()` method that allows the checking of the condition that blocks a thread within the `wait()` call itself. For example, one could write:

```cpp
while(someCondToWait)
    waitCond.wait(lock);
```

or equivalently, using a lambda expression (notice the reversal of the condition logic):

```cpp
waitCond.wait(lock, [](){ return !someCondToWait; });
```

There is just one last clarification that we need to do before we can write a proper example using the condition_variable class. The “lock” that needs to be passed to the `wait` methods in order to release the monitor while a thread is blocked needs to be a `unique_lock` instance (first discussed in Section 3.7.4.4), so as to ensure the release of the lock upon termination of a monitor method. Otherwise, the monitor would become inaccessible.

For methods that do not block the calling thread (i.e., `wait` is not called), a `lock_guard` instance is sufficient. The constructor of a `lock_guard` instance locks the mutex passed as a parameter. The mutex is subsequently unlocked when the `lock_guard` is destroyed, same as the `unique_lock` class we saw earlier in Section 3.7.4.3. The difference being the two is that the latter allows locking and unlocking the mutex during the lifetime of the `unique_lock` instance.

Thus a typical monitor class structure would be similar to:

```cpp
class Monitor
{
private:
    mutex i; // monitor lock
    condition_variable cv, ...; // one or more condition variables
public:
    void foo1();
    void foo2();
    ...
};
void foo1()
{
    unique_lock<mutex> ul(i);
    . . .
    cv.wait(ul, [](){ return someCondition; });
    . . .
}
void foo2()
{
    lock_guard<mutex> guard(l);
    . . .
    cv.notify_one();
    . . .
}
```

We are now ready to rewrite the bank account monitor class:

### Listing 3.28: A monitor-based bank account class.

```cpp
// File: accountmonitor.cpp
#include <condition_variable>

class AccountMonitor
{
private:
    condition_variable insufficientFunds;
    mutex m;
    double balance = 0;
public:
    void withdraw(double s) {
        unique_lock<mutex> lk(m);
        while(balance < s) {
            insufficientFunds.wait(lk);
        }
        balance -= s;
    }

    void deposit(double s) {
        lock_guard<mutex> lk(m);
        balance += s;
        insufficientFunds.notify_all();
    }
};
```

The key points of our AccountMonitor class are:

- All methods (except the constructor as each object is constructed once by a single thread) start by locking the mutex. This is done by utilizing a `lock_guard` instance in the `deposit()` method (line 20), where there is no possibility for a thread to block inside the method, while for the `withdraw()` a `unique_lock` is employed. Both `unique_lock` and `lock_guard` will unlock the mutex upon exiting their respective methods.
- `withdraw()` can block a thread when the requested amount exceeds the available balance (lines 14–15). In such a scenario, the mutex locked by the `unique_lock` instance needs to be released, hence the pass by reference of the lk object to the wait method (line 15).

Lines 14–15 in the previous Listing can be also replaced by:

### Listing 3.29: A monitor-based bank account class.

```cpp
// File: accountmonitor.cpp
.
insufficientFunds.wait(lk, [](){
return balance < s; }
);
. . .
```

One can easily distinguish three parts in a monitor’s method, with two of them being optional:

- Entry (optional): checking if the conditions are right for a thread to proceed.
- Mid section: manipulating the state of the monitor to the desired effect, plus performing any operations that require mutual exclusion.
- Exit (optional): signaling to other threads that it is their turn to enter or continue execution in the monitor.

Can you identify these parts in the methods of Listing 3.28?

The mutual exclusion offered by a monitor simplifies the design of multi-threaded applications to a large extent, as it encapsulates the corresponding program logic in a central location, making it easier to understand and modify.

Monitors and semaphores have been proven to be equivalent in the sense that any program using semaphores can be transformed into one using monitors and vice versa. Alas, the complexity of the solutions is a different aspect of the problem.

A monitor-based solution can follow two possible paradigms based on where the critical sections are maintained. One option is to keep the critical sections inside the monitor. The second option is to use the monitor for gaining and releasing entry to the critical sections. Each of these design approaches has its set of advantages and disadvantages. We set out to explore them in the following sections.

## 3.9.1 Design approach #1: critical section inside the monitor

Putting a critical section inside a monitor makes perfect sense as threads are forced to execute one at a time. However, this is a strategy that works only if the critical section is relatively short. Otherwise, efficiency is sacrificed and in extreme cases it may very well turn a multi-threaded program into a sequential one. The bank account example presented above follows this design approach, justifiably so, as the duration of both deposit and withdraw methods is negligible.

Another scenario where this design would also be suitable is the use of a monitor for serializing output to a console or a file:

```cpp
class ConsoleMonitor
{
private:
    mutex m;
public:
    void printOut(string s) {
        lock_guard<mutex> g(m);
        cout << s;
    }
};
```

A twist to the above example brings up the Achilles heel of this approach: what if the output was destined to a collection of different files? Would the solution below still work if only one instance of the class was employed?

```cpp
class FileOutputMonitor
{
private:
    mutex m;
public:
    void writeOut(string s, ofstream &out) {
        lock_guard<mutex> g(m);
        out << s;
    }
};
```

The answer depends on the frequency of the writeOut calls and the number of output streams being used. In principle though, this is a suboptimal solution. A better solution would be to have a different monitor object for each output stream or design a monitor in the fashion described in the next session.

## 3.9.2 Design approach #2: monitor controls entry to critical section

In this approach, a monitor is used as a mutex, i.e., it is designed with a pair of methods, one for allowing entry to the critical section (getting a permit) and one for signaling exit from the critical section (releasing the permit). While this may seem like an overcomplicated approach that mimics the lock-unlock sequence of a simple mutex, the reality is that a monitor is able to exercise much finer control over critical section entry than a simple mutex can.

As an example, let us consider the “cigarette smokers problem.” The problem consists of three smoker threads and one agent thread. Each smoker continuously makes a cigarette and smokes it. But to make a cigarette, a smoker needs three ingredients: tobacco, paper, and a match. Each of the three smokers has an infinite supply of only one of the ingredients: one has only paper, another has only tobacco, and the third has only matches. The agent thread has an infinite supply of everything and places two randomly selected ingredients on the table. Then, it signals the availability of the two ingredients and blocks. The smoker who misses the two ingredients on the table takes
