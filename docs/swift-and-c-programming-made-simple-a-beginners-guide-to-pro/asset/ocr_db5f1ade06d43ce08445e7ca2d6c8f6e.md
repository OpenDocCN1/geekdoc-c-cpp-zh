- **Scalability**: New functions can be added or existing functions can be modified without affecting the rest of the program. This allows for easy expansion and scalability.

# ### Example: Modular Programming with Functions

Let's consider an example where we want to calculate the area and perimeter of a rectangle. We can modularize the program by defining separate functions for each task:

```
'''cpp
#include <iostream>

// Function to calculate the area of a rectangle
double calculateArea(double length, double width) {
    return length * width;
}

// Function to calculate the perimeter of a rectangle
double calculatePerimeter(double length, double width) {
    return 2 * (length + width);
}

int main() {
    double length, width;
```