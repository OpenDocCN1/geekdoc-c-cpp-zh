the overhead of thread creation compared to forking a new process is orders of magnitude smaller, it can still be significant, especially if threads need to be dynamically spawned at runtime. A classic example is that of a `concurrent` web or database server, which listens to incoming requests and dedicates a thread to serving each one. Instead of creating a new thread for every request, the thread could be reused, taken from a repository of idle threads. This repository is exactly the kind of functionality the `QThreadPool` class provides, and the one we hand-crafted in Section 3.12.

The `QThreadPool` class and `QtConcurrent` namespace functions provide the means for an efficient and easy transition to multi-threaded applications, especially when the threads do not have to share common resources. The only problem is that the functions which are designated to be run by separate threads will only run if there is a free thread available.

As an example to how these can be utilized, the following program is a rewrite of the producers-consumers code of Listing 3.13:

Listing 9.2: Generic solution to the n-producer and m-consumer problem, with a fixed number of iterations, using the `QThreadPool` class and `QtConcurrent::run` function. Only the differences from Listing 3.13 are shown.

```
```cpp
// File : qtconcurProdCons.cpp
...
if (N + M > QThreadPool::globalInstance() -> maxThreadCount())
    QThreadPool::globalInstance() -> setMaxThreadCount (N+M);
QFuture<void> prodF[N];
QFuture<void> consF[M];
shared_ptr<Producer<int>> p[N];
shared_ptr<Consumer<int>> c[N];
for (int i = 0; i < N; ++i) {
    p[i] = make_shared<Producer<int>>(i);
    prodF[i] = QtConcurrent::run(*p[i], &Producer<int>::operator ());
}
for (int i = 0; i < N; ++i) {
    c[i] = make_shared<Consumer<int>>(i);
    consF[i] = QtConcurrent::run(*c[i], &Consumer<int>::operator ());
}
for (int i = 0; i < N; ++i)
    prodF[i].waitForFinished();
for (int i = 0; i < N; ++i)
    consF[i].waitForFinished();
...
```
```

As can be easily deduced from the length of the above listing, only minimal changes are required in order to introduce the new functionality. As can be seen