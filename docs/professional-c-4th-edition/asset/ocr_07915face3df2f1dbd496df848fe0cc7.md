To give you a second teaser about the power of lambda expressions, the `geometricMean()` function could be written as follows, without using the `product()` function:

```
```cpp
double geometricMeanLambda(const vector<int>& nums)
{
    double mult = accumulate(cbegin(nums), cend(nums), 1,
                             [](int num1, int num2){ return num1 * num2; });
    return pow(mult, 1.0 / nums.size());
}
```
```

However, later in this chapter you will learn how to use `accumulate()` in the `geometricMean()` function without writing a function callback or lambda expression.

# Move Semantics with Algorithms

Just like Standard Library containers, Standard Library algorithms are also optimized to use move semantics at appropriate times. This can greatly speed up certain algorithms, for example, `remove()`, discussed in detail later in this chapter. For this reason, it is highly recommended that you implement move semantics in your custom element classes that you want to store in containers. Move semantics can be added to any class by implementing a move constructor and a move assignment operator. Both should be marked as `noexcept`, because they should not throw exceptions. Consult the “Move Semantics” section in Chapter 9 for details on how to add move semantics to your classes.

# STD::FUNCTION

std::function, defined in the <functional> header file, can be used to create a type that can point to a function, a function object, or a lambda expression—basically anything that is callable. std::function is called a polymorphic function wrapper. It can be used as a function pointer, or as a parameter for a function to implement callbacks. The template parameters for the std::function template look a bit different than most template parameters. Its syntax is as follows:

```
std::function<R(ArgTypes...)>
```

R is the return type of the function, and ArgTypes is a comma-separated list of parameter types for the function.

The following example demonstrates how to use std::function to implement a function pointer. It creates a function pointer f1 to point to the function func(). Once f1 is defined, you can call func() by using the name func or f1:

```
```cpp
void func(int num, const string& str)
{
    cout << "func(" << num << ", " << str << ")" << endl;
}

int main()
{
    function<void(int, const string&)> f1 = func;
    f1(1, "test");
    return 0;
}
```
```