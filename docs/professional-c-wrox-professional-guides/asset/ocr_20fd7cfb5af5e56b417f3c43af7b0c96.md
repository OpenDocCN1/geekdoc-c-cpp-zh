# Capture Block

The square brackets part is called the lambda capture block. It allows you to specify how you want to capture variables from the enclosing scope. Capturing a variable means that the variable becomes available inside the body of the lambda. There are two ways to capture all variables from the enclosing scope:

+   [=] captures all variables by value

+   [&] captures all variables by reference

Specifying an empty capture block [] means that no variables from the enclosing scope are being captured. It is also possible to selectively decide which variables to capture and how, by specifying a capture list with an optional capture default. Variables prefixed with & are captured by reference. Variables without a prefix are captured by value. The capture default should be the first element in the capture list and be either = or &. For example:

+   [&x] captures only x by reference and nothing else.

+   [x] captures only x by value and nothing else.

+   [=, &x, &y] captures by value by default, except variables x and y, which are captured by reference.

+   [&, x] captures by reference by default, except variable x, which is captured by value.

+   [&x, &x] is illegal because identifiers cannot be repeated.

When you capture a variable by reference, you have to make sure that the reference is still valid at the time the lambda expression is executed. This will be demonstrated with the multiplyBy2Lambda() example in the following section.

# Lambda Expressions as Return Type

std::function defined in the <functional> header file is a polymorphic function object wrapper and is similar to a function pointer. It can be bound to anything that can be called (functors, member function pointers, function pointers, and lambdas) as long as the arguments and return type are compatible with those of the wrapper. A wrapper for a function that returns a double and takes two integers as parameters can be defined as follows:

```
function<double(int, int)> myWrapper;
```

By using std::function, lambda expressions can be returned from functions. Take a look at the following definition:

```
function<int(void)> multiplyBy2Lambda(int x)
{
    return [=]()->int{return 2*x;};
}
```