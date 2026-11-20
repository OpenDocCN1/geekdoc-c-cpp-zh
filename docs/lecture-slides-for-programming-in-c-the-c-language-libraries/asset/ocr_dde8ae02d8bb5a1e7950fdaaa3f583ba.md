```
1 #include <thread>
2 #include <atomic>
3 #include <iostream>
4
5 std::atomic ready(false);
6 int data = 0;
7
8 void produce() {
9     data = 42;
10    std::atomic_thread_fence(std::memory_order_release);
11    ready.store(true, std::memory_order_relaxed);
12}
13
14 void consume() {
15    while (!ready.load(std::memory_order_relaxed)) {}
16    std::atomic_thread_fence(std::memory_order_acquire);
17    std::cout << data << '\n';
18}
19
20 int main() {
21    std::thread t1(produce);
22    std::thread t2(consume);
23    t1.join(); t2.join();
24 }
```

+   release fence synchronizes with acquire fence, due to atomic load (of ready) reading from result of atomic store (to ready)