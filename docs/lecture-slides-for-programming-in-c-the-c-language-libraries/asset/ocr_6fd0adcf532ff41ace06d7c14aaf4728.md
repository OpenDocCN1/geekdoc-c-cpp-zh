# Example: Thread-Function Argument Passing (Move Semantics)

```
1 #include <iostream>
2 #include <vector>
3 #include <utility>
4 #include <thread>
5
6 void doWork(std::vector<int>&& v)
7 {
8     for (auto i : v) {
9         std::cout << i << '\n';
10     }
11 }
12
13 int main()
14 {
15     std::vector v{1, 2, 3, 4};
16
17     // move semantics
18     std::thread t1(doWork, std::move(v));
19     t1.join();
20 }
```