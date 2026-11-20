# Inter-Thread Happens-Before Relationships

+   Establishing whether a happens-before relationship exists between operations in different threads is somewhat more complicated than the same-thread case.

+   Inter-thread happens-before relationships establish happens-before relationships for operations in different threads.

+   For two operations A and B in different threads, if A inter-thread happens before B then A happens before B.

+   Inter-thread happens-before relationships are transitive (i.e., if A inter-thread happens before B and B inter-thread happens before C then A inter-thread happens before C).

+   Some form of synchronization is required to establish an inter-thread happens-before relationship.

+   The various forms that this synchronization may take will be introduced on later slides.