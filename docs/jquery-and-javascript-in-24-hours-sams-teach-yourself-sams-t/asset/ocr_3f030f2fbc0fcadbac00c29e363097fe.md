The important change is on line 8, where the constructor is overloaded to take an int, and on lines 19–21, where the constructor is implemented. The effect of this constructor is to create a Counter out of an int.

Given this constructor, the compiler knows to call it when an integer is assigned to a Counter object in line 26.

# ## The int() Operator

The preceding project demonstrated how to assign a built-in type to an object. It's also possible to assign an object to a built-in value, which is attempted in this code:

```
```cpp
Counter gamma(18);
int delta = gamma;
cout << "delta = " << delta << "\n";
```
```

If this code was added to the Counter6 program, it would not compile successfully. The class knows how to create a Counter from an integer, but it does not know how to accomplish the reverse and create an integer from a Counter.

C++ provides conversion operators that can be added to a class to specify how to do implicit conversions to built-in types. The Counter7 program in Listing 15.8 illustrates this.

# ### LISTING 15.8 The Full Text of Counter7.cpp

```
```cpp
1: #include <iostream>
2:
3: class Counter
4: {
5:   public:
6:     Counter();
7:     ~Counter() {}
8:     Counter(int newValue);
9:     int getValue() const { return value; }
10:    void setValue(int newValue) { value = newValue; }
11:    operator unsigned int();
12:   private:
13:     int value;
14: };
15:
16: Counter::Counter() :
17:   value(0)
18: {
19: }
20:
21: Counter::Counter(int newValue):
22:   value(newValue)
```
```