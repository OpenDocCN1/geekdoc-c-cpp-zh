(e.g., designing a good hash function), concurrent programmers need to understand how to debug and performance-tune their use of libraries (e.g., to avoid contention). Moreover, standard libraries do not typically handle all the necessary synchronization for an application. For example, `ConcurrentHashMap` does not support atomically removing one element and inserting two others. If your application needs to do that, then you will need to implement your own locking protocol to synchronize access to a shared data structure. Understanding race conditions is crucial. While the examples in this chapter consider race conditions on simple data structures such as stacks, larger applications using standard libraries for concurrent data structures will still often have bad interleavings at higher levels of abstraction.

# ## 8.6 DEADLOCK

There is another common concurrency bug that you must avoid when writing concurrent programs: if a collection of threads are blocked forever, all waiting for another thread in the collection to do something (which it will not because it is blocked), we say the threads are `deadlocked`. Deadlock is a different kind of bug from a race condition, but unfortunately preventing a potential race condition can cause a potential deadlock and vice versa. Deadlocks typically result only with some, possibly rare, thread schedules (i.e., like race conditions they are nondeterministic). One advantage compared with race conditions is that it is easier to tell a deadlock occurred: some threads never terminate because they are blocked.

As a canonical example of code that could cause a deadlock, consider a bank-account class that includes a method to transfer money to another bank account. With what we have learned so far, the following `wrong` code skeleton looks reasonable:

```
class BankAccount {
  ...
  synchronized void withdraw(int amt) { ... }
  synchronized void deposit(int amt) { ... }
  synchronized void transferTo(int amt, BankAccount a) {
    this.withdraw(amt);
    a.deposit(amt);
  }
}
```

This class uses a fine-grained locking strategy where each account has its own lock. There are no data races because the only methods that directly access any fields are (we assume) synchronized like `withdraw` and `deposit`, which acquire the correct lock. More subtly, the `transferTo` method appears atomic. For another thread to see the intermediate state where the withdrawal has occurred but not the deposit would require operating on the withdrawn-from account. Since `transferTo` is synchronized, this cannot occur.