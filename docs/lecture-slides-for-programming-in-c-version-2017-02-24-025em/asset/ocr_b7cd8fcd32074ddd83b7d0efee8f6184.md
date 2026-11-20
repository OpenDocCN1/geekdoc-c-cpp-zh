# Example: Acquire-Release Model

+   shared data:
+   x and y are of type std::atomic<int> and both are initially zero

+   thread 1 code (writes x):
+   x.store(1, std::memory_order_release);

+   thread 2 code (writes y):
+   y.store(1, std::memory_order_release);

+   thread 3 code (reads x then y):
+   int x1 = x.load(std::memory_order_acquire);
+   int y1 = y.load(std::memory_order_acquire);

+   thread 4 code (reads y then x):
+   int y2 = y.load(std::memory_order_acquire);
+   int x2 = x.load(std::memory_order_acquire);

+   no ordering relationship between stores to x and y

+   so, thread 3 and thread 4 do not need to agree about order in which x and y are modified

+   possible to see x1 == 1 and y1 == 0 in thread 3 (i.e., thread 3 sees x change before y) and x2 == 0 and y2 == 1 in thread 4 (i.e., thread 4 sees y change before x)