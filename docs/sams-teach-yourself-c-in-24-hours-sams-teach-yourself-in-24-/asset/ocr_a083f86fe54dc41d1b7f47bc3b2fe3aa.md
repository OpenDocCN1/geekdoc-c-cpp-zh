As you can see, the code is longer and more complex. For a simpler approach, classes can be manipulated with operators by using a technique called operator overloading.

Operator overloading defines what happens when a specific operator is used with an object of a class. Almost all operators in C++ can be overloaded.

Expressions written using operators are easier to read and understand.

For your first exploration of operator overloading, the Counter program in Listing 15.1 creates a class of that name. A Counter object will be used in counting, loops, and other tasks where a number must be incremented, decremented, or monitored.

# LISTING 15.1 The Full Text of Counter.cpp

```
1: #include <iostream>
2:
3: class Counter
4: {
5: public:
6: Counter();
7: ~Counter() {}
8: int getValue() const { return value; }
9: void setValue(int x) { value = x; }
10:
11: private:
12: int value;
13: };
14:
15: Counter::Counter():
16: value(0)
17: {}
18:
19: int main()
20: {
21: Counter c;
22: std::cout << "The value of c is " << c.getValue()
23: << '\n';
24: return 0;
25: }
```

This simple program creates a counter and displays its current value:

The value of c is 0

As it stands, this is pretty plain-vanilla stuff. The class is defined on lines 3–13 and has only one member variable, an int named value. The default constructor, which is declared on line 6 and implemented on lines 15–17, initializes the member variable to 0.