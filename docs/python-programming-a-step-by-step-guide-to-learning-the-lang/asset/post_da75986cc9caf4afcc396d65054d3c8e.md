
## Python Modules

- Python Modules
- Creating a Module
- Importing Module
- Standard Modules
- Python Packages

A module in Python is a file containing Python definitions and statements. The file name is the module name with the suffix .py added. Modules can define functions, classes, and variables, and can also include runnable code. The import statement is used to include a module in a Python script and access the definitions and statements defined within the module. Additionally, specific functions or variables can be imported from a module using the from ... import ... statement. Aliases can also be assigned to modules or functions using the as keyword when importing.

Modules can also be included in Python's built-in library, such as sys and os, which provide access to certain variables and functions used or maintained by the interpreter and operating system functionality respectively.

### 7.1 Need of Module

Modules are a fundamental concept in programming and are used to organize and reuse code. They are a way to divide a large program into smaller and more manageable parts. By breaking code into modules, you can make it easier to understand, maintain, and update. Modules provide a way to organize related code and variables into a separate namespace, which helps to avoid naming conflicts and makes your code more organized and readable. Additionally, modules allow you to reuse code across multiple projects, saving time and effort. Modules also make it easy to use the built-in and third-party functionality in Python. Python has a large library of built-in modules that provide a wide range of functionality, and a large community of developers who have created a wide variety of modules that can be imported and used in your code. This makes it easy to accomplish certain tasks, such as machine learning, web scraping, and more.

Modules in Python serve several purposes, including:

- 1. **Code Reusability:** Modules allow you to organize your code into reusable and self-contained blocks. This means that you can write a module once and use it in multiple projects, saving time and effort.

- 2. **Namespace:** Modules provide a way to organize related code and variables into a separate namespace. This helps to avoid naming conflicts and makes your code more organized and readable.

- 3. **Code Maintenance:** Modules help to separate different parts of your code and make it easier to maintain. You can make changes to a module without having to worry about affecting other parts of your code.

- 4. **Standard Library:** Python has a large library of built-in modules that provide a wide range of functionality, including file handling, string manipulation, mathematical functions, and more. These modules can be imported and used in your code, saving time and effort in developing your own solutions.

- 5. **Third-party Libraries:** Python has a large community of developers who have created a wide variety of modules that can be imported and used in your code. These libraries provide additional functionality and can make it easier to accomplish certain tasks, such as machine learning, web scraping, and more.

In summary, modules help you to organize your code, increase code reusability, and make it easy to use the built-in and third-party functionality.

### 7.2 Module Definition

A module in Python is a file containing Python definitions and statements. The file name is the module name with the suffix .py added. For example, a file named "example.py" would be considered a module in Python. A module can contain various types of definitions such as functions, classes, and variables, and can also include runnable code. Functions and classes defined in a module can be called and instantiated by other parts of the program. Variables defined in a module can be accessed and modified by other parts of the program.

You can create a module by creating a new .py file and adding your Python code to it. Once the module is created, it can be imported into other Python scripts using the import statement and the definitions and statements within the module can be accessed using the dot notation. For example, if you have a module called example.py that defines a function called example_function, you can import the module and call the function like this:

```
import example
example.example_function()
```

It's worth noting that Python also has a mechanism of package which is a collection of related modules. With packages, you can organize your modules into a single namespace, making it easy to keep related modules together and organized.

### 7.3 Creating a Module

Creating a module in Python is as simple as creating a new .py file and adding your Python code to it. Here are the basic steps to create a module:

- 1. Open a text editor or an IDE, such as IDLE or PyCharm.
- 2. Create a new file and save it with a .py file extension. The name of the file will be the name of the module. For example, if you want to create a module called "example", you would save the file as "example.py".
- 3. Add your Python code to the file. You can define functions, classes, and variables in the module. For example:

**Code 7.1: Illustrating the concept of module in Python**

```python
def example_function():
    print("This is an example function.")

class ExampleClass:
    pass

example_variable = "This is an example variable."
```

- 4. Save the file.

To use the module in another Python script, you need to import it using the import statement. For example:

```
import example
example.example_function()
```

Once the module is imported, you can access the functions, classes and variables that are defined inside that module, using the dot notation. It's also worth noting that, if you want to make some of the functions, classes or variables defined in the module to be accessible by importing the module directly, you can use the __all__ variable in the module.

```
__all__ = ["example_function", "ExampleClass"]
```

This will make only the example_function and ExampleClass available when importing the module directly.

### 7.4 Importing Module in the Interpreter

In Python, you can import a module using the “import” keyword. For example, to import the “math” module, you would use the following command:

```
import math
```

Once the module is imported, you can access its functions and variables using the dot notation. For example, you can use the “math.sqrt()” function to find the square root of a number.

### Code 7.2: A program to find the square root of a number.

```
import math

print(math.sqrt(16)) # Output: 4.0
```

You can also use the “from” keyword to import specific functions or variables from a module. For example, to import only the “sqrt” function from the “math” module, you would use the following command:

```
from math import sqrt

print(sqrt(16)) # Output: 4.0
```

You can also use the “as” keyword to give a module a different name when importing it. For example, to import the “math” module as “m”, you would use the following command:

```
import math as m
print(m.sqrt(16)) # Output: 4.0
```

### 7.5 Importing Module in Another Script

To import a module in another script in Python, use the import statement followed by the name of the module you wish to import. For example, if you want to import the math module, you would use the following statement:

```
import math
```

Once the module is imported, you can use its functions and variables by referencing them with the module name as a prefix. For example, you can use the math.sqrt() function to calculate the square root of a number.

```
import math
x = math.sqrt(16)
print(x)
```

You can also import specific functions or variables from a module using the from keyword, followed by the name of the module, and then the name of the function or variable you wish to import. For example:

### Code 7.3: Illustrate the use of from keyword to import a module.

```
from math import sqrt
x = sqrt(16)
print(x)
```

This can be useful if you only need to use a small number of functions or variables from a module and do not want to have to use the module name as a prefix every time you use them.

### 7.6 Importing Modules

In Python, modules are libraries of pre-written code that you can use in your own programs. To use a module in a Python script, you need to import it using the import statement.
