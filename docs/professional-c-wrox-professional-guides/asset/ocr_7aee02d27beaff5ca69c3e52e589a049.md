```
while (!myQueue.empty()) {
    cout << myQueue.top() << " ";
    myQueue.pop();
}
```

Code snippet from FunctionObjectsQueueGreater.cpp

The output now is as follows:

1 2 3 4

Due to a syntactic restriction in pre-C++11 versions of C++, it was necessary to put a space between two angle brackets if they were not operator>>. This syntactic restriction has been removed in C++11, and spaces are no longer required. This is covered in the "Angle Brackets" section in Chapter 9. Therefore, the declaration of myQueue can be written without the formerly-required space, as follows:

```
priority_queue<int, vector<int>, greater<int>> myQueue;
```

Several algorithms that you will learn about later in this chapter require comparison callbacks, for which the predefined comparators come in handy.

# Logical Function Objects

C++ provides function object classes for the three logical operations: logical_not (operator!), logical_and (operator&&), and logical_or (operator||).

> Logical operations deal only with the values true and false. In the original STL, there was no provision for dealing with bitwise operations on integer-type values. C++11 has bitwise function objects (covered in the next section).

Logical functors can for example be used to implement an allTrue() function that checks if all the Boolean flags in a container are true. This can be implemented as follows:

```
bool allTrue(const vector<bool>& flags)
{
    return accumulate(flags.begin(), flags.end(), true,
        logical_and<bool>());
}
```

Code snippet from FunctionObjects\LogicalFunctors.cpp

Similarly, the logical_or functor can be used to implement an anyTrue() function that returns true if there is at least one Boolean flag in a container true:

```
bool anyTrue(const vector<bool>& flags)
{
    return accumulate(flags.begin(), flags.end(), false,
```