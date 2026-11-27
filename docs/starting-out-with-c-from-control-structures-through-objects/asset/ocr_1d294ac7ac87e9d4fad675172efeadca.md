# Figure 18-6

![](bbox=[0.313, 0.133, 0.696, 0.233])

Notice that the pop function uses a reference parameter, num. The value that is popped off the stack is copied into num so it can be used later in the program. Figure 18-7 depicts the state of the class members, and the num parameter, just after the first value is popped off the stack.

# Figure 18-7

![](bbox=[0.313, 0.375, 0.696, 0.475])

The program continues to call the pop function until all the values have been retrieved from the stack.

# Implementing Other Stack Operations

More complex operations may be built on the basic stack class previously shown. In this section, we will discuss a class, MathStack, that is derived from IntStack. The MathStack class has two member functions: add() and sub(). The add() function pops the first two values off the stack, adds them together, and pushes the sum onto the stack. The sub() function pops the first two values off the stack, subtracts the second value from the first, and then pushes the difference onto the stack. The class declaration is as follows.

# Contents of MathStack. h

```
1 // Specification file for the MathStack class\n2 #ifndef MATHSTACK_H\n3 #define MATHSTACK_H\n4 #include "IntStack.h"\n5\n6 class MathStack : public IntStack\n7 {\n8 public:\n9 // Constructor\n10 MathStack(int s) : IntStack(s) {}\n11
```