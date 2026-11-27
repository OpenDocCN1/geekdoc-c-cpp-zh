```
12 // MathStack operations
13 void add();
14 void sub();
15 };
16 #endif
```

The definitions of the member functions are shown here:

# Contents of MathStack.cpp

```
1 // Implementation file for the MathStack class
2 //include "MathStack.h"
3
4 //********************************************************************
5 // Member function add. Add pops the *
6 // the first two values off the stack and *
7 // adds them. The sum is pushed onto the stack. *
8 //********************************************************************
9
10 void MathStack::add()
11 {
12 int num, sum;
13
14 // Pop the first two values off the stack.
15 pop(sum);
16 pop(num);
17
18 // Add the two values, store in sum.
19 sum += num;
20
21 // Push sum back onto the stack.
22 push(sum);
23 }
24
25 //********************************************************************
26 // Member function sub. sub pops the *
27 // first two values off the stack. The *
28 // second value is subtracted from the *
29 // first value. The difference is pushed *
30 // onto the stack. *
31 //********************************************************************
32
33 void MathStack::sub()
34 {
35 int num, diff;
36
37 // Pop the first two values off the stack.
38 pop(diff);
39 pop(num);
40
41 // Subtract num from diff.
42 diff -= num;
43
44 // Push diff back onto the stack.
45 push(diff);
46 }
```