+   B) any function
+   C) the dot operator
+   D) the scope resolution operator

7.3 Assuming that `scap` is an instance of the Inventory class, which of the following is a valid call to the `setItemNum` member function?

+   A) `setItemNum(20);`
+   B) `scap.setItemNum(20);`
+   C) `scap.setItemNum(20);`
+   D) `Inventory::setItemNum(20);`

7.4 Complete the following code skeleton to declare a class called `Date`. The class should contain member variables and functions to store and retrieve the month, day, and year components of a date.

```
```cpp
class Date
{
    // ...
public:
```
```

# 7.6 Constructors

CONCEPT: A constructor is a member function that is automatically called when a class object is created.

A constructor is a special public member function that is automatically called to construct a class object when it is created. If a class object does not exist, you cannot write C++ statements that provide one. You never see it, but it runs silently in the background each time your program defines an object. Often, however, programmers write their own constructor when they create a class. If they do this, in addition to constructing each newly created object of the class, it will