```
#include

int main() {

    // Creating a tuple with different types

    std::tuple<double, std::string> data(42, 3.14, "Hello");

    // Accessing elements using std::get

    std::cout << std::get<0>(data) << std::endl; // Outputs 42

    std::cout << std::get<1>(data) << std::endl; // Outputs 3.14

    std::cout << std::get<2>(data) << std::endl; // Outputs "Hello"

    return 0;

}
```

In this program, we create a tuple that stores an integer, a double, and a string. The std::get function allows us to access elements of the tuple by their index, and the tuple automatically ensures type safety—if you try to access the wrong type at a particular index, the program will fail to compile.