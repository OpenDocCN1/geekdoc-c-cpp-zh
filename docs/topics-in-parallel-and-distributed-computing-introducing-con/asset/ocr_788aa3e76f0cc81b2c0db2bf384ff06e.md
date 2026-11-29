answer. However, the example also has data races, which Section 8.4 explains must be prevented. We will show that using “ordinary” Java features to try to prevent bad interleavings simply does not work. Instead, we will learn to use locks, which are primitives provided by Java and other programming languages that provide what we need. We will not learn how to implement locks, since the techniques use low-level features more central to courses in operating systems and computer architecture.

Consider the following code for a BankAccount class:

```
class BankAccount (
private int balance = 0;
int getBalance() {
return balance;
}
void setBalance(int x) {
balance = x;
}
void withdraw(int amount) {
int b = getBalance();
if(amount > b)
throw new WithdrawTooLargeException();
setBalance(b - amount);
}
// ... other operations like deposit, etc.
}
```

This code is correct in a single-threaded program. But suppose we have two threads: one calls x.withdraw(100), and the other calls y.withdraw(100). The two could truly run at the same time on different processors. Or they may run one at a time, but the thread scheduler might stop one thread and start the other at any point, switching between them any number of times. Still, in many scenarios it is not a problem for these two method calls to execute concurrently:

+   - If x and y are not aliases, meaning they refer to distinct bank accounts, then there is no problem because the calls are using different memory. This is like two cooks using different pots at the same time.

+   - If one call happens to finish before the other starts, then the behavior is like in a sequential program. This is like one cook using a pot and then another cook using the same pot. When this is not the case, we say the calls interleave. Note that interleaving can happen even with one processor because a thread can be preempted at any point, meaning the thread scheduler stops the thread and runs another one.

So let us consider two interleaved calls to withdraw on the same bank account. We will “draw” interleavings using a vertical timeline (earlier operations closer to the top) with each thread in a separate column. There are many possible interleavings since even the operations in a helper method like getBalance can be interleaved with operations in other threads. But there is one incorrect interleaving. Assume initially the balance field holds 150 and both withdrawals are passed 100. Remember that