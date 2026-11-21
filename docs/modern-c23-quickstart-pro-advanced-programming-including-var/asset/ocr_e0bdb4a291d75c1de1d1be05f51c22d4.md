```
#include

// Function to print all elements of the tuple
void print(int i, double d, const std::string& s) {
    std::cout << i << ", " << d << ", " << s << std::endl;
}

int main() {
    std::tuple<double, std::string> data(42, 3.14, "Hello");

    // Applying the function to the tuple elements
    std::apply(print, data); // Outputs: 42, 3.14, Hello

    return 0;
}
```

In the above sample script, std::apply automatically unpacks the elements of the tuple and passes them as arguments to the print function. This technique eliminates the need for manual unpacking and gives you a way to seamlessly integrate tuple data into existing functions.