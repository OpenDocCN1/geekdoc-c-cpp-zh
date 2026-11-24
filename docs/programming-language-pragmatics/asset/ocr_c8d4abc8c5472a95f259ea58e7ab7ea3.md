```
shared buf : array [1..SIZE] of bdata
shared next_full, next_empty : integer := 1, 1
shared mutex : semaphore := 1
shared empty_slots, full_slots : semaphore := SIZE, 0

procedure insert(d : bdata)
  P(empty_slots)
  P(mutex)
  buf[next_empty] := d
  next_empty := next_empty mod SIZE + 1
  V(mutex)
  V(full_slots)

function remove() : bdata
  P(full_slots)
  P(mutex)
  d : bdata := buf[next_full]
  next_full := next_full mod SIZE + 1
  V(mutex)
  V(empty_slots)
  return d
```

Figure 13.16 Semaphore-based code for a bounded buffer. The mutex binary semaphore protects the data structure proper. The full.slots and empty.slots general semaphores ensure that no operation starts until it is safe to do so.

a scheduler-based mutual exclusion lock: the P operation acquires the lock; V releases it. More generally, a semaphore whose counter is initialized to k can be used to arbitrate access to k copies of some resource. The value of the counter at any particular time indicates the number of copies not currently in use. Exercise 13.19 notes that binary semaphores can be used to implement general semaphores, so the two are of equal expressive power, if not of equal convenience.

EXAMPLE 13.39 Bounded buffer with semaphores

Figure 13.16 shows a semaphore-based solution to the bounded buffer problem. It uses a binary semaphore for mutual exclusion, and two general (or counting) semaphores for condition synchronization. Exercise 13.17 considers the use of semaphores to construct an n-thread barrier.

# CHECK YOUR UNDERSTANDING

+   25. What is mutual exclusion? What is a critical section?
+   26. What does it mean for an operation to be atomic? Explain the difference between atomicity and condition synchronization.
+   27. Describe the behavior of a test_and_set instruction. Show how to use it to build a spin lock.
+   28. Describe the behavior of the compare_and_swap instruction. What advantages does it offer in comparison to test_and_set?