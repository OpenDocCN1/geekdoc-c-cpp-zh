```
1 #include <new>
2 #include <cassert>
3
4 void func_1() {
5     // allocating operator new
6     int* ip = static_cast<int*>(::operator new(sizeof(int)));
7     assert(ip);
8     // ... (deallocate memory)
9 }
10
11 void func_2() {
12     // allocating and non-throwing operator new
13     int* ip = static_cast<int*>(::operator new(sizeof(int),
14                                 std::nothrow));
15     // ip may be null
16     // ... (deallocate memory)
17 }
18
19 void func_3() {
20     int i;
21     // non-allocating operator new
22     int* ip = static_cast<int*>(::operator new(sizeof(int),
23                                 static_cast<void*>(&i)));
24     assert(ip == &i);
25 }
```