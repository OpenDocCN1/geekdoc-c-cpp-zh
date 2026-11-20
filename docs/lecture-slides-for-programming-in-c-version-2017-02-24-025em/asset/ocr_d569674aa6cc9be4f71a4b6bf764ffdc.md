```
1 #include <atomic>
2 #include <thread>
3 #include <cassert>
4
5 std::atomic<int> x, y, c;
6
7 void w_x() {x.store(1, std::memory_order_relaxed);}
8
9 void w_y() {y.store(1, std::memory_order_relaxed);}
10
11 void r_xy() {
12     while (!x.load(std::memory_order_relaxed)) {}
13     if (y.load(std::memory_order_relaxed)) {++c;}
14 }
15
16 void r_yx() {
17     while (!y.load(std::memory_order_relaxed)) {}
18     if (x.load(std::memory_order_relaxed)) {++c;}
19 }
20
21 int main() {
22     x = 0; y = 0; c = 0;
23     std::thread t1(w_x), t2(w_y), t3(r_xy), t4(r_yx);
24     t1.join(); t2.join(); t3.join(); t4.join();
25     assert(c != 0); // assertion can fail
26 }
```

+   - assertion can fail: one thread seeing x or y being nonzero does not imply other thread sees same