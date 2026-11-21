```
// Variadic template function using parameter packs

template<typename... Args>

void print_all(Args... args) {
    (std::cout << ... << args) << std::endl; // Fold expression to print all arguments
}

int main() {
    print_all(1, 2.5, "Hello", 42, 'A'); // Outputs: 1 2.5 Hello 42 A

    return 0;
}
```

Here, Args... is the parameter pack. It represents a collection of arguments of any number and types. The print_all function uses the parameter pack args... to accept multiple arguments. We then use a fold expression to print all the elements of the pack. The fold expression (std::cout << ... << args) iterates over each element in the parameter pack and applies the << operator to print them all. This flexibility can be extended to more