
5 & 3 // Result is 1 (0101 & 0011 = 0001)
```

| (OR): The result is 1 if at least one bit is 1.

```
5 | 3 // Result is 7 (0101 | 0011 = 0111)
```

^ (XOR): The result is 1 if the bits are different. Otherwise, the result is 0.

```
5 ^ 3 // Result is 6 (0101 ^ 0011 = 0110)
```

~ (NOT): The result is the complement of the number (flips all the bits).

```
~5 // Result is -6 (in two's complement representation)
```

<< (Left Shift): Shifts the bits of a number to the left by a specified number of positions. This is equivalent to multiplying the number by 2 raised to the power of the number of shifts.

```
5 << 1 // Result is 10 (0101 << 1 = 1010)
```

>> (Right Shift): Shifts the bits of a number to the right by a specified number of positions. This is equivalent to dividing the number by 2 raised to the power of the number of shifts.

```
5 >> 1 // Result is 2 (0101 >> 1 = 0010)
```

### 9.2.2 Applications of Bitwise Operations

Bitwise operations are often used in scenarios that involve flags, such as setting or clearing bits in a bit-mask. For example:

- Setting a bit (turning it to 1):
  ```
  num |= (1 << pos); // Set the bit at 'pos' position.
  ```

- Clearing a bit (turning it to 0):
  ```
  num &= ~(1 << pos); // Clear the bit at 'pos' position.
  ```

- Toggling a bit (inverting its value):
  ```
  num ^= (1 << pos); // Toggle the bit at 'pos' position.
  ```

- Checking a bit (is the bit 1 or 0)?:
  ```
  if (num & (1 << pos)) {
      // Bit at 'pos' is 1.
  } else {
      // Bit at 'pos' is 0.
  }
  ```

These operations are commonly used in embedded systems, device drivers, and networking applications, where control over individual bits is necessary.

## 9.3 Command-Line Arguments

Command-line arguments are parameters that are passed to a program when it is executed from the command line. These arguments allow users to provide input to the program at runtime, making the program more flexible and interactive.

### 9.3.1 Accessing Command-Line Arguments

In C, command-line arguments are passed to the main() function through two parameters: argc and argv.

- **argc (Argument Count)**: The number of arguments passed to the program, including the program's name.
- **argv (Argument Vector)**: An array of strings (character pointers) that holds each argument passed to the program.

The syntax of the `main()` function with command-line arguments is as follows:

```
int main(int argc, char *argv[])
```

For example, if you run the program like this:

```
$ ./program arg1 arg2 arg3
```

- `argc` will be 4 (because there are four elements: the program name and the three arguments).
- `argv[0]` will be the program name (`./program`).
- `argv[1]` will be `arg1`, `argv[2]` will be `arg2`, and so on.

### 9.3.2 Example Program Using Command-Line Arguments

```
#include <stdio.h>

int main(int argc, char *argv[]) {
    printf("Number of arguments: %d\n", argc);
    for (int i = 0; i < argc; i++) {
        printf("Argument %d: %s\n", i, argv[i]);
    }
    return 0;
}
```

If you run this program with the command:

```
$ ./program hello world
```

The output will be:

```
Number of arguments: 3
Argument 0: ./program
Argument 1: hello
Argument 2: world
```

### 9.3.3 Practical Uses of Command-Line Arguments

Command-line arguments are often used to:

## Chapter 10: Debugging and Optimization

Debugging and optimization are crucial skills for any programmer, allowing them to write efficient, error-free, and high-performance code. In this chapter, we will explore common debugging techniques, dive into popular debugging tools like gdb, and provide best practices for optimizing your code to make it both effective and efficient.

### Common Debugging Techniques

Debugging is the process of identifying and fixing errors, or "bugs," in a program. Bugs can arise from various issues, such as incorrect logic, data inconsistencies, or unexpected behavior due to external factors. Here are some common debugging techniques used to locate and fix issues in your code:

- **Print Statements and Logging** One of the simplest and most common ways to debug is by inserting print statements into your code. By printing the values of variables, the flow of control, or intermediate results at various points, you can track the state of your program. For example:

```
def add_numbers(a, b):
    print(f"Adding {a} and {b}") # Debug statement
    return a + b
```

However, relying on print statements for complex programs may clutter the code and make it difficult to isolate issues. This is where logging can help. Logging allows you to record messages at various levels (e.g., DEBUG, INFO, WARNING, ERROR) and can be turned on or off depending on the need. Python's logging module is an excellent tool for this purpose.

```
import logging
logging.basicConfig(level=logging.DEBUG)

def add_numbers(a, b):
    logging.debug(f"Adding {a} and {b}")
    return a + b
```

- **Unit Testing** Unit testing involves testing individual components (or units) of your code in isolation to verify their correctness. By writing tests for specific functions or modules, you can quickly catch errors early in the development process. Python's built-in unittest module or third-party libraries like pytest are useful for creating and running unit tests.

Example of a simple unit test:

```
import unittest

def add_numbers(a, b):
    return a + b

class TestAddition(unittest.TestCase):
    def test_add_numbers(self):
        self.assertEqual(add_numbers(2, 3), 5)
        self.assertEqual(add_numbers(-1, 1), 0)

if __name__ == "__main__":
    unittest.main()
```

- **Breakpoints** Breakpoints allow you to pause program execution at a specific point and inspect the state of the program. This is especially useful when working with large codebases, as it allows you to examine the values of variables, memory, and the call stack. A breakpoint can be set in an Integrated Development Environment (IDE) or by using the `pdb` debugger in Python.

Example using `pdb`:

```
import pdb

def add_numbers(a, b):
    pdb.set_trace() # Breakpoint
    return a + b

add_numbers(2, 3)
```

Once the breakpoint is hit, you can interact with the program's state, check variable values, and step through the code.

- **Error Handling and Exception Debugging** In many cases, bugs can be tracked by properly handling exceptions and errors. By wrapping potentially problematic code in try-except blocks and printing detailed error messages, you can isolate the specific conditions that lead to errors.

Example:

```
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Error occurred: {e}")
```

- **Code Review and Pair Programming** Debugging can often be improved by working collaboratively. A second pair of eyes might spot issues that you may have missed. Code reviews and pair programming are excellent ways to ensure that bugs are caught early and that coding practices are maintained.

- **Static Analysis Tools** Static analysis tools, such as linters (e.g., flake8, pylint), analyze the source code without running it. These tools can help detect potential issues like syntax errors, logical problems, and style violations. While static analysis tools can't catch all types of bugs, they can certainly help identify problematic patterns early in the development cycle.

### Using Debugging Tools (e.g., gdb)

Debugging tools are software programs that allow developers to control the execution of a program in a more granular way, inspect memory and variables, and pinpoint exactly where a bug occurs. One of the most powerful debugging tools for C/C++ developers is **gdb (GNU Debugger)**. Let's explore how to use gdb for debugging programs.

### Getting Started with gdb

**Compiling Code for Debugging** To use gdb, you must compile your code with debugging information. In C or C++, you can do this by using the `-g` flag when compiling:

```
gcc -g my_program.c -o my_program
```

- This flag includes debugging information in the executable, which gdb can then use to give you more details about the program's execution.

**Starting gdb** To begin debugging with gdb, run the following command in the terminal:

```
gdb ./my_program
```

- This launches gdb and loads your program for debugging.
