```
std::cout << "Hello, world!" << std::endl;
}
...
```

In this example, the `greet` function has a return type of `void`, indicating that it doesn't return a value. It simply prints "Hello, world!" to the console.

# ### Function Overloading

Function overloading allows us to define multiple functions with the same name but different parameter lists. C++ determines which function to call based on the arguments provided during the function call. Here's an example:

```
```cpp
int square(int number) {
    return number * number;
}

double square(double number) {
    return number * number;
}
...```
```

In this example, we define two `square` functions. One takes an integer parameter, and the other takes a double