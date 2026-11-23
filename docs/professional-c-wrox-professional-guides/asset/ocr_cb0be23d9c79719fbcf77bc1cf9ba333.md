Another example of the bind() function is to use the find_if() algorithm to find the first element in a sequence that is greater than or equal to 100. To solve this problem earlier in this chapter, you wrote a function perfectScore() and passed a function pointer to it to find_if(). Now that you know about the comparison functors, it seems as if you should be able to implement a solution using the greater_equal class template.

The problem with greater_equal is that it takes two parameters, whereas find_if() passes only one parameter to its callback predicate each time. You need the ability to specify that find_if() should use greater_equal, but should pass 100 as the second argument each time. That way, each element of the sequence will be compared against 100. This can be accomplished with bind(). The following code uses bind() to bind the second parameter of greater_equal to a fixed value of 100:

```
// Code for inputting scores into the vector omitted, similar as earlier.
auto end = myVector.end();
auto it = find_if(myVector.begin(), end,
                  bind(greater_equal<int>(), placeholders::_1, 100));
if (it == end) {
    cout << "No perfect scores" << endl;
} else {
    cout << "Found a \'perfect\' score of " << *it << endl;
}
```

Code snippet from FunctionObjects/Binders.cpp

# Pre-C++11 bind2nd and bind1st

If your compiler does not support bind(), you need to use a method like bind2nd(). Unlike bind(), bind2nd() only works with binary functions and only allows you to bind the second argument. The following example shows that the bind2nd() method takes a function and a second argument. Because of bind2nd(), the function is then called with one argument passed in by find_if() and one argument derived from the bind2nd().

```
// Code for inputting scores into the vector omitted, similar as earlier.
vector<int>::iterator end = myVector.end();
vector<int>::iterator it = find_if(myVector.begin(), end,
                                   bind2nd(greater_equal<int>(), 100));
if (it == end) {
    cout << "No perfect scores" << endl;
} else {
    cout << "Found a \'perfect\' score of " << *it << endl;
}
```

Code snippet from FunctionObjects/Binders.cpp

The bind2nd() function in this code binds the value 100 as the second parameter to greater_equal. The result is that find_if() compares each element against 100 with greater_equal.