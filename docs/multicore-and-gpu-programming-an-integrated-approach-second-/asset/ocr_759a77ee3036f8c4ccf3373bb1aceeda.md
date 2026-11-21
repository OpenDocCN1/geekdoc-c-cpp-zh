continue (both essential functionalities for establishing critical sections), monitors provide a mechanism called a condition variable.

A condition variable, which is typically accessed only inside a monitor, has a queue and supports two operations:

+   - A wait operation: if a thread executes the wait operation of a condition variable, it is blocked and placed in the condition variable's queue.
+   - A signal operation: if a thread executes the signal operation of a condition variable, a thread from the condition variable's queue is released (i.e., it becomes ready). If the queue is empty, the signal is ignored.

The wait and signal operations resemble the semaphore ones. However, there are distinct differences: a wait operation on a condition variable results in the unconditional blocking of the thread, whereas for a semaphore the block depends on its value. Also, a condition variable signal may be ignored, while in the case of a semaphore a release always increments it.

A condition variable is always associated with a condition, i.e., a set of rules that dictate when a thread will block or continue execution. This is actually one of the biggest advantages of monitors over semaphores, as any complex condition can be easily handled without an intertwoven sequence of semaphore acquisitions, as the ones we saw in the readers-writers problem.

As a simple example, let us consider a monitor class for performing transactions to a bank account. The pseudocode of the withdraw and deposit methods would be similar to this:

```
class AccountMonitor
{
private:
    Condition insufficientFunds;
    Mutex m;
    double balance;
public:
    void withdraw(double s) {
        m.lock();
        if(balance < s) {
            m.unlock();
            insufficientFunds.wait();
            m.lock();
        }
        balance -= s;
        m.unlock();
    }
    void deposit(double s) {
        m.lock();
        balance += s;
```