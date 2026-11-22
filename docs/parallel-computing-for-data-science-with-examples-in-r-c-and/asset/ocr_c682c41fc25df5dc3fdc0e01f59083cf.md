indivisible pair, without having any other thread being able to act between the two phases, thus eliminating the danger.

# 4.6.2 Locks

What we need to avoid race conditions is a mechanism that will limit access to the critical section to only one thread at a time, known as *mutual exclusion*. A common mechanism is a *lock variable* or *mutex*. Most thread systems include functions **lock()** and **unlock()**, applied to a lock variable. Just before a critical section, one inserts a call to **lock()**, and we follow the section with a call to **unlock()**. Execution will work as follows.

Suppose the lock variable is already locked, due to some other thread currently being inside the critical section. Then the thread making the call to **lock()** will *block*, meaning that it will just freeze up for the time being, not returning yet. When the thread currently in the critical section finally exits, it will call **unlock()**, and the blocked thread will now unblock: This thread will enter the critical section, and relock the lock. (Of course, if several threads had been waiting at the lock, only one will succeed, and the others will continue waiting.)

To make this concrete, consider this toy example, in **Rds**m. We've initialized **Rds**m as a two-thread system, c2, and set up a 1 x 1 shared variable **tot**. The code simply repeatedly adds 1 to the total, n times, and thus should have a final value of n.

```
# this function is not reliable ; if 2 threads both try
# to increment the total at about the same time, they
# could interfere with each other
s <- function(n) {
  for (i in 1:n) {
    tot[1,1] <- tot[1,1] + 1
  }
}
library(parallel)
c2 <- makeCluster(2)
clusterExport(c2, "s")
mgrinit(c2)
mgrmakevar(c2,"tot",1,1)
tot [1,1] <- 0
clusterEvalQ(c2,s(1000))
tot [1,1] # should be 2000, but likely far from it
```