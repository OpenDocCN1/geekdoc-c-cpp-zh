```
int add(int, int); // Prototype without parameter names
int add(int a, int b) { returna + b; }
```

# 1.Unused Parameters:

It is common to see functions with parameters that are not used within the function body. This can happen when writing generic functions or functions intended for future expansion.

Understanding how to declare, define, and use function parameters is essential for creating flexible and reusable functions in C. Function parameters provide a way to pass data into functions, allowing them to perform tasks based on provided values.

In C, function parameters are variables used in a function to receive values from the calling code. They allow data to be passed into the function, enabling the function to perform its task on different input values. Here's a coding example to illustrate the concept of function parameters in C:

```
#include <stdio.h>

// Function declaration with parameters void
greetUser(char name[], int age);

int main() {
  // Call the function with
  arguments greetUser("John",
  25); greetUser("Alice", 30);

  return 0; }
```

```
// Function definition with parameters void
greetUser(char name[], int age) {
  // Function body - prints a personalized greeting
  printf("Hello, %s! You are %d years old.\n", name, age); }
```

Now, let's break down what function parameters specifically mean in C:

# Function Declaration with Parameters:

In the example, the greetUser function is declared with two parameters: char name[] and int age. These parameters act as