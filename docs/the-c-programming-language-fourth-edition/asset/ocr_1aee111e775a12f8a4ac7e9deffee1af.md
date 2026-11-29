```
// OK: memberwise initialization
S1 x13(1);
// error : no constructor
S1 x14 {1};
// OK: x14.b becomes 0
S2 x21(1,2);
// OK: use constructor
S2 x22 {1,2};
// OK: use constructor
S2 x23(1);
// OK: use constructor and one default argument
S2 x24 {1};
// OK: use constructor and one default argument
```

The uniform use of {} initialization only became possible in C++11, so older C++ code uses () and = initialization. Consequently, the () and = may be more familiar to you. However, I don't know any logical reason to prefer the () notation except in the rare case where you need to distinguish between initialization with a list of elements and a list of constructor arguments. For example: vector<int> v1 {77};

```
// one element with the value 77
vector<int> v2(77);
```