In Listing 3.31 the “i” mutex defined on line 9 is used to provide atomicity to the methods of the class. The “block” condition variable is utilized for blocking a thread when the value is zero or negative (line 37). When the value of the semaphore becomes negative, its absolute value corresponds to the number of blocked threads. This property is utilized on lines 51–55 of the release() method, to wake up the “sleeping” threads.

The try_acquire() method works with any non-negative integer parameter, while acquire() comes in two flavors based on whether one or more “resources” need to be reserved. The second version (lines 41–46) acquires all resources at once, instead of trying to acquire them one at a time as in the following code:

```
void semaphore::acquire (unsigned int i)
{
    while (i--)
        this->acquire ();
}
```

The reason for not going this route is that it opens the possibility of deadlock. For example, if we have a semaphore res initialized to two and two threads trying to perform res.acquire( 2 );, we could end up with each one holding one and neither being able to proceed.

The version given in Listing 3.31 is not without problems either, as it does allow for starvation. For example, if we have one thread trying to execute res.acquire( 2 ); in competition with other threads, the possibility of getting all the resources free at one time diminishes as the number of competing threads and/or the frequency of acquire() calls increases.

# 3.10 Applying monitors in classical problems

# 3.10.1 Producers-consumers revisited

The manipulation of the buffer in the producers-consumers context is a typically lightweight affair. However, for the sake of completeness we will explore monitor-based solutions sporting both of the aforementioned designs.

# 3.10.1.1 Producers-consumers: buffer manipulation within the monitor

In this case, the monitor just needs to publish put and get methods for the producers and consumers to use. The expressive power of the monitor construct, especially in comparison to the simplicity of semaphores, becomes apparent from the solution described below:

Listing 3.32: A monitor-based solution to the producers-consumers problem, where the buffer is encapsulated within the monitor.

```
1 // File : monitor1ProdCons.cpp
2 ...
```