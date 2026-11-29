```
consumer 1: 302
consumer 2: 303
consumer 1: 502
consumer 2: 304
consumer 1: 503
consumer 2: 305
consumer 1: 505
consumer 2: 504
consumer 1: 504
consumer 2: 505
```

Note that the output of the two consumers is not synchronized, so characters might interleave. Note also that the order in which concurrent waiting threads are notified is not defined.

In the same way, you can call notify_all() if multiple consumers will have to process the same data. A typical example would be an event-driven system, where an event has to get published to all registered consumers.

Also note that for condition variables, you have the interface of waiting for a maximum amount of time: wait_for() waits for a duration of time, whereas wait_until() waits until a timeout has arrived.

# 18.6.4 Condition Variables in Detail

The header file <condition_variable> provides two classes for condition variables, class condition_variable and class condition_variable_any.

# Class condition_variable

As introduced in Section 18.6, page 1003, class std::condition_variable is provided by the C++ standard library to be able to wake up one or multiple threads waiting for a specific condition (something necessary prepared or performed or some necessary data provided). Multiple threads can wait for the same condition variable. When a condition is fulfilled, a thread can notify one or all of the waiting threads.

Due to spurious wakeups, notifying a thread is not enough when a condition is fulfilled. Waiting threads have and need to use the ability to double-check that the condition holds after a wakeup.

Table 18.10 lists the interface the C++ standard library provides for class condition_variable in detail. Class condition_variable_any provides the same interface except native_handle() and notify_all_at_thread_exit().

If it can't create a condition variable, the constructor might throw a std::system_error exception (see Section 4.3.1, page 43) with the error code resource_unavailable_try_again, which is equivalent to the POSIX errno EAGAIN (see Section 4.3.2, page 45). Copies and assignments are not allowed.