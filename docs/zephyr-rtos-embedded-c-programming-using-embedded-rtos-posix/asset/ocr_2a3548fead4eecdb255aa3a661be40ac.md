A philosopher can only take the fork on their right or the one on their left as they become available, and they cannot start eating before getting both forks.

Eating is not limited by the remaining amounts of spaghetti or stomach space; an infinite supply and an infinite demand are assumed.

This problem was designed to illustrate the challenges involved in implementing code that avoids deadlock, a system state in which no progress is possible.

The example solution used in the Zephyr dining philosophers example is based on the use of multiple preemptible and cooperative threads of differing priorities, as well as mutexes and thread sleeping. The solution depends on acquiring resources in a fixed order and then releasing them in a fixed order. In the example code, a philosopher always tries to acquire the lowest fork first, and then, when finished eating, giving back the forks in the reverse order. A philosopher that has two forks is in the EATING state. Otherwise, the philosopher is in the THINKING state. A philosopher alternates between the EATING and the THINKING state in a random manner.

The dining philosophers sample provided in Zephyr is a general-purpose solution that can be built using one of a number of possible synchronization strategies, by defining the synchronization mechanism to use, for example, semaphore, mutex, stack, fifo, or lifo.

The main abstraction used in the sample is the FORK that is #defined in the example phil_obj_abstract.h file. For example, the following code snippet shows using mutexes as the underlying synchronization mechanism

```
#elif FORKS == MUTEXES
#define fork_t struct k_mutex *
#if STATIC_OBJS
    K_MUTEX_DEFINE(forko);
    K_MUTEX_DEFINE(fork1);
```