
matters is *not* how many lines of code a critical section occupies, but how long a critical section takes to execute (longer means larger) and how many shared resources such as memory locations it accesses (more means larger).

If you make your critical sections too short, you are introducing more possible interleavings and potentially incorrect race conditions. For example, compare

```
synchronized(lk) { /* do first thing */
/* do second thing */
}
synchronized(lk) { /* do third thing */
}
```

with

```
synchronized(lk) {
/* do first thing */
/* do second thing */
/* do third thing */
}
```

The first version has smaller critical sections. Smaller critical sections lead to less contention. For example, other threads can use data guarded by lk while the code above is doing the "second thing". But smaller critical sections expose more states to other threads. Perhaps only the second version with one larger critical section is correct. This guideline is therefore a tough one to follow because it requires moderation: make critical sections no longer or shorter than necessary.

Basic operations such as assignment statements and method calls are so fast that it is almost never worth the trouble of splitting them into multiple critical sections. However, expensive computations inside critical sections should be avoided wherever possible for the obvious reason that other threads may end up blocked waiting for the lock. Remember, in particular, that reading data from disk or the network is typically orders of magnitude slower than reading memory. Long running loops and other computations should also be avoided.

*Sometimes* it is possible to reorganize code to avoid long critical sections by repeating an operation in the (hopefully) rare case that it is necessary. For example, consider this large critical section that replaces a table entry by performing some computation on its old value:

```
synchronized(lk) {
v1 = table.lookup(k);
v2 = expensive(v1);
table.remove(k);
table.insert(k,v2);
}
```

We assume the program is incorrect if this critical section is any smaller: We need other threads to see either the old value in the table or the new value. And we need to compute v2 using the current v1. So this variation would be *wrong*:

```
synchronized(lk) {
    v1 = table.lookup(k);
}
v2 = expensive(v1);
synchronized(lk) {
    table.remove(k);
    table.insert(k, v2);
}
```

If another thread updated the table to map k to some v3 while this thread was executing expensive(v1), then we would not be performing the correct computation. In this case, either the final value in the table should be v3 (if that thread ran second) or the result of expensive(v3) (if that thread ran first), but never v2.

However, this more complicated version would work in this situation, under the caveat described below:

```
boolean loop_done = false;
while(!loop_done) {
    synchronized(lk) {
        v1 = table.lookup(k);
    }
    v2 = expensive(v1);
    synchronized(lk) {
        if(table.lookup(k)==v1) {
            loop_done = true;
            table.remove(k);
            table.insert(k, v2);
        }
    }
}
```

The essence of the trick is the second critical section. If table.lookup(k)==v1, then we know what expensive(v1) would compute, having already computed it! So the critical section is small, but does the same thing as our original large critical section. But if table.lookup(k)!=v1, then our precomputation did useless work and the while loop starts over. If we expect concurrent updates to be rare, then this approach is a “good performance bet” while still correct in all cases.

As promised, there is an important caveat to be mentioned. This approach does not check that the table entry for key k was unmodified during the call to expensive. There could have been any number of concurrent updates, removals, insertions, etc., with this key. All we know is that when the second critical section executes, the key k has value v1. Maybe it was unchanged or maybe it was changed and then changed back.

In our example, we assumed it did not matter. There are many situations where it does matter, and in such cases checking the value is wrong because it does not ensure the entry has not been modified. This is known as an “A-B-A” problem, meaning the value started as A, changed to B, and changed back to A, causing some incorrect code to conclude, wrongly, that it was never changed.

## Guideline 4: Think in terms of what operations need to be atomic. Determine a locking strategy after you know what the critical sections are.

An operation is atomic, as in invisibility, if it executes either entirely or not at all, with no other thread able to observe that it has partly executed.3 Ensuring necessary operations appear to be atomic is exactly why we have critical sections. Since this is the essential point, this guideline recommends thinking first in terms of what the critical sections are without thinking about locking granularity. Then, once the critical sections are clear, how to use locks to implement the critical sections can be the next step.

In this way, we ensure we actually develop the software we want—the correct critical sections—without being distracted prematurely by the implementation details of how to do the locking. In other words, think about atomicity (using guideline 3) first and the locking protocol (using guidelines 0, 1, and 2) second.

Unfortunately, one of the most difficult aspects of lock-based programming is when software needs changing. When new critical sections are needed in “version 2.0” of a program, it may require changing the locking protocol, which in turn will require carefully modifying the code for many other already working critical sections. Section 8.6 even includes an example where there is really no good solution. Nonetheless, following guideline 4 makes it easier to think about why and how a locking protocol may need changing.

## Guideline 5: Do not implement your own concurrent data structures. Use carefully tuned ones written by experts and provided in standard libraries.

Widely used libraries for popular programming languages already contain many reusable data structures that you should use whenever they meet your needs. For example, there is little reason in Java to implement your own hash table since the Hashtable class in the standard library has been carefully tuned and tested. For concurrent programming, the advice to “reuse existing libraries” is even more important, precisely because writing, debugging, and testing concurrent code is so difficult. Experts who devote their lives to concurrent programming can write tricky fine-grained locking code once and the rest of us can benefit. For example, the ConcurrentHashMap class implements a hash table that can be safely used by multiple threads with very little contention. It uses some techniques more advanced than those discussed in this chapter, but clients of the library have such trickiness hidden from them. For basic things such as queues and dictionaries, do not implement your own.

If standard libraries are so good, then why learn about concurrent programming at all? For the same reason that educated computer scientists need a basic understanding of sequential data structures in order to pick the right ones and use them correctly (e.g., designing a good hash function), concurrent programmers need to understand how to debug and performance-tune their use of libraries (e.g., to avoid contention). Moreover, standard libraries do not typically handle all the necessary synchronization for an application. For example, `ConcurrentHashMap` does not support atomically removing one element and inserting two others. If your application needs to do that, then you will need to implement your own locking protocol to synchronize access to a shared data structure. Understanding race conditions is crucial. While the examples in this chapter consider race conditions on simple data structures such as stacks, larger applications using standard libraries for concurrent data structures will still often have bad interleavings at higher levels of abstraction.

## 8.6 DEADLOCK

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
