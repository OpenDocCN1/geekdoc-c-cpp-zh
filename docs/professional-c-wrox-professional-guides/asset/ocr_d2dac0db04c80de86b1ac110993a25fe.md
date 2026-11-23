# count_if

The following example uses the count_if() algorithm to count the number of elements in the given vector that satisfy a certain condition. The condition is given in the form of a lambda expression, which captures the variables in its enclosing scope by value. This makes the variable value available in the body of the lambda. Had the capture clause been the empty capture clause, [], then the variable value would not be available in the body of the lambda expression. The lambda expression returns the result of performing the comparison i>value, which causes the compiler to automatically make the return type of the lambda a Boolean value. Note that the example initializes the vector using C++11 uniform initialization, discussed in Chapter 9.

```
vector<int> vec = {1,2,3,4,5,6,7,8,9};
int value = 3;
int cnt = count_if(vec.cbegin(), vec.cend(),
                   [=](int i){return i>value;});
cout << "Found " << cnt << " values > " << value << endl;
```

Code snippet from Lambdas\count_if.cpp

The output is as follows:

```
Found 6 values > 3
```

The preceding example can be extended to demonstrate capturing variables by reference. The following lambda expression will count the number of times it was called by incrementing a variable in the enclosing scope that was captured by reference.

```
vector<int> vec = {1,2,3,4,5,6,7,8,9};
int value = 3;
int cntLambdaCalled = 0;
int cnt = count_if(vec.cbegin(), vec.cend(),
                   [&cntLambdaCalled](int i) {++cntLambdaCalled; return i>value;});
cout << "The lambda expression was called " << cntLambdaCalled
     << " times." << endl;
cout << "Found " << cnt << " values > " << value << endl;
```

Code snippet from Lambdas\count_if_ref.cpp

The output is as follows:

```
The lambda expression was called 9 times.
Found 6 values > 3
```

# generate

The generate() algorithm allows you to fill an iterator range with certain values. The following example uses the generate() algorithm together with a lambda expression to put the numbers 2, 4, 8, 16, and so on in the vector.