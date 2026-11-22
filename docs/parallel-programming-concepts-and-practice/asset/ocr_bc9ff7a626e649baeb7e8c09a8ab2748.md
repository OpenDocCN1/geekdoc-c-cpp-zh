```
for (uint64_t id = 0; id < num_threads; id++)
    threads.emplace_back(false_max, false_counter, id);
for (auto& thread : threads)
    thread.join();

TIMERSTOP(incorrect_max)

TIMERSTART(correct_max)
std::atomic<uint64_t> correct_counter(0);
threads.clear();
for (uint64_t id = 0; id < num_threads; id++)
    threads.emplace_back(correct_max, &correct_counter, id);
for (auto& thread : threads)
    thread.join();

TIMERSTOP(correct_max)

std::cout << false_counter << " - "
          << correct_counter << std::endl;
}
```

Listing 5.3: Atomically determine the maximum of a sequence.

The closure false_max in Lines 15–22 occasionally computes the incorrect result since the condition in Line 20 and the atomic store in Line 21 are two independent operations. Thus, two or more threads could have read the same value before performing the assignment in random order. The computed value tends to be less than the expected result 999,999,999. By contrast, the closure correct_max in Lines 25–34 computes the correct result using a CAS loop.

# ARBITRARY ATOMIC OPERATIONS

In this subsection, we implement two atomic assignment operations that turn out to be quite useful in daily programming. The first one atomically computes a new value from the value stored in atomic and another variable operand by means of a given function and subsequently checks if a certain predicate is met. Consider that we want to compute the maximum of a sequence constrained on the subset of even numbers. Hence, the function is the maximum map and the predicate to check whether the result is even. Listing 5.4 shows the corresponding code fragment.

```
#include <iostream>
#include <cstdint>
#include <vector>
#include <thread>
#include <atomic>
#include "../../include/hpc/helpers.hpp"

template <
typename atomic_t,
typename value_t,
typename func_t,
typename predicate_t>
value_t binary_atomic(
atomic_t& atomic,
```