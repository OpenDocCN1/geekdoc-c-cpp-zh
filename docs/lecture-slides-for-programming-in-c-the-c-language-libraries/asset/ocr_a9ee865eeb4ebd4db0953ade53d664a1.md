```
1 #include <vector>
2 #include <iostream>
3 #include <thread>
4 #include <mutex>
5 #include <chrono>
6
7 std::timed_mutex m;
8
9 void doWork() {
10     for (int i = 0; i < 10000; ++i) {
11         std::unique_lock lock(m, std::defer_lock);
12         int count = 0;
13         while (!lock.try_lock_for(
14             std::chrono::microseconds(1))) {++count;}
15         std::cout << count << '\n';
16     }
17 }
18
19 int main() {
20     std::vector<std::thread> workers;
21     for (int i = 0; i < 16; ++i) {
22         workers.emplace_back(doWork);
23     }
24     for (auto& t : workers) {t.join();}
25 }
```