```
#define PI 3.14159
#define MAX_VALUE 100
#define NEW_LINE '\n'
int main() {
    float radius = 5.0;
    float area = PI * radius * radius;
    if (area > MAX_VALUE) {
        printf("The area is larger than the maximum value.\n");
    }
    printf("Area of the circle: %f%c", area, NEW_LINE);
    return 0;
}
```

In this example, PI, MAX_VALUE, and NEW_LINE are numeric constants defined using #define. The program calculates the area of a circle and checks if it exceeds the maximum value. Using constants enhances code readability and makes it easy to adjust the values if needed.

Symbolic constants, on the other hand, are names given to represent a value or expression. They are typically used to define meaningful names for values that may change over time. The #define directive is also used to create symbolic constants.

Let's look at an example of using symbolic constants:

```
#include <stdio.h>
#define MAX_LENGTH 50
#define MIN_VALUE 0
int main() {
    int userInput;
    printf("Enter a value between %d and %d: ", MIN_VALUE,
    MAX_LENGTH);
    scanf("%d", &userInput);
```