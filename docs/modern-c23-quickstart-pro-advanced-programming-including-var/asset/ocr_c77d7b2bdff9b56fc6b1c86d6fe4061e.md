```
int main() {
// Lambda function to perform division
auto divide = [](int x, int y) -> int {
    return y != 0 ? x / y : 0; // Simple division with a check for division
by zero
};

// Call the higher-order function with a lambda
execute_operation(divide, 20, 4); // Outputs: Result: 5

return 0;
}
```

In the above program, the execute_operation function accepts a std::function<int(int)> as a parameter, allowing any callable object with that signature to be passed. We pass a lambda that performs division to and the lambda is invoked dynamically within the function. This approach makes the code more flexible and reusable, as you can pass different functions to execute_operation without changing its internal implementation.

# Storing Functions in Containers