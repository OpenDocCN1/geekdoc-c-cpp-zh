# # 16 Synchronization

![](bbox=[0.406, 0.336, 0.914, 0.606])

Kelvin and Frank at JAOO 2006, synchronizing their watches © Mai Skou Nielsen

Concurrency mechanisms for dividing up and executing tasks across different threads present only one part of the concurrency story. Where objects are shared between threads, there is the question of thread-safe use of their methods. This chapter presents nine patterns that address synchronization or reduction of state change to minimize the need for synchronization.