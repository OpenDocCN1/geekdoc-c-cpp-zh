Strictly speaking, this is not undefined behavior, because we don't have a data race. However, this also would not work as expected, because the resulting value of data might not be 42 yet (the memory order is still not guaranteed). It's behavior that results in data having an unspecified value.

# Overview of Low-Level Operations

Table 18.13 lists the supplementary low-level operations provided for atomics. As you can see, the load, store, exchange, CAS, and fetch operations provide the supplementary ability to pass a memory order as an additional argument.

| Operation | triv | int type | ptr type |
|---|---|---|---|
| a.store(val, mo) | Yes | Yes | Yes |
| a.load(mo) | Yes | Yes | Yes |
| a.exchange(val, mo) | Yes | Yes | Yes |
| a.compare_exchange_strong(exp, des, mo) | Yes | Yes | Yes |
| a.compare_exchange_strong(exp, des, mo1, mo2) | Yes | Yes | Yes |
| a.compare_exchange_weak(exp, des, mo) | Yes | Yes | Yes |
| a.compare_exchange_weak(exp, des, mo1, mo2) | Yes | Yes | Yes |
| a.fetch_add(val, mo) | Yes | Yes | Yes |
| a.fetch_sub(val, mo) | Yes | Yes | Yes |
| a.fetch_and(val, mo) | | Yes | Yes |
| a.fetch_or(val, mo) | | Yes | |
| a.fetch_xor(val, mo) | | Yes | |

Table 18.13. Supplementary Low-Level Operations of Atomics

Some additional functions are provided to manually control memory access. For example, atomic_thread_fence() and atomic_signal_fence() are provided to manually program fences, which are barriers for memory-access reordering.

# No More Details

I don't explain these low-level interfaces in more detail because this feature is for real concurrency experts or those who want to become experts. So, you should definitely use specific resources for that.

One good starting point is Anthony Williams book C++ Concurrency in Action (see [Williams:C++Conc]), especially Chapters 5 and 7. Another is Hans Boehm's list of URLs for material about memory models (see [Boehm:C++MM]).