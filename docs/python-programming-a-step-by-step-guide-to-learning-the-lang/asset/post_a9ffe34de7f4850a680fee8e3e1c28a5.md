
inserted. The second method uses f-strings, which were introduced in Python 3.6 and allow you to embed expressions inside string literals using {}. The last method uses the % operator to perform string interpolation in older version of Python.

## 5.6.6 Python String Built-in Methods

In Python, strings have a variety of built-in methods that can be used to manipulate and interact with them. Some examples of these methods include:

- upper(): Converts all characters in a string to uppercase
- lower(): Converts all characters in a string to lowercase
- replace(old, new): Replaces all occurrences of the old substring with the new substring
- find(sub): Returns the index of the first occurrence of the substring
- count(sub): Returns the number of occurrences of the substring
- split(sep): Returns a list of substrings separated by the specified separator
- strip(): Removes leading and trailing whitespace from a string
- join(iterable): Joins all elements in an iterable(list, tuple, etc) with the string as a separator

Here is a single Python program that demonstrates some of these methods:

```
s = "Hello, World!"

# Using upper() method
print(s.upper()) # "HELLO, WORLD!"

# Using lower() method
print(s.lower()) # "hello, world!"

# Using replace() method
print(s.replace("World", "Python")) # "Hello, Python!"

# Using find() method
print(s.find("World")) # 7

# Using count() method
print(s.count("o")) # 2

# Using split() method
print(s.split(", ")) # ["Hello", " World!"]

# Using strip() method
s = " Hello, World! "
print(s.strip()) # "Hello, World!"

# Using join() method
l = ["Hello", "World"]
print(", ".join(l)) # "Hello, World"
```

## 5.7 Summary

In this chapter, we covered the various native data types in Python in depth. These data types include numbers, strings, lists, tuples, sets, and dictionaries, and they provide different ways to store data in Python. We learned about the characteristics and uses of each data type, as well as the methods and functions associated with them. We also provided programming examples to illustrate the usage of each data type and its related methods and functions. Overall, this chapter aimed to give a comprehensive understanding of the different data types available in Python and how they can be used to store and manipulate data.

## Review Questions

- 1. What are native data types in Python?
- 2. Can you explain the Python Number data type?
- 3. What is a List in Python and how is it used?
- 4. Can you describe the Python Tuple data type and its use?
- 5. How is a Set used in Python and what are its properties?
- 6. What is a Dictionary in Python and how is it different from a List or Tuple?
- 7. Can you give an example of how to create and use a Python String?
- 8. How are string operations, such as concatenation and slicing, performed in Python?
- 9. Can you explain the difference between single and double quotes in Python String definitions?
- 10. How can you format a Python String using the format() method?
- 11. Which of the following is a Python native data type that represents a sequence of characters?
(a) Number
(b) List
(c) String
(d) Dictionary
- 12. Which of the following is a Python native data type that represents an unordered collection of unique elements?
(a) List
(b) Tuple
(c) Set
(d) Dictionary

![](img/c8f08e2fad2cfd1ff9544e7d16fbacf0_156_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# Python Functions

- Highlights
- Python functions
- Types of functions
- Advantages of functions
- Python anonymous functions
- Pass by value vs. Pass by reference
- Recursion

Python functions are a fundamental concept in programming that allow you to encapsulate and reuse code. Functions in Python are blocks of code that perform a specific task and can be called multiple times throughout a program. They can take input parameters, return values, and modify global variables. Functions are defined using the "def" keyword, followed by a function name and any necessary parameters, and then the function body. To use a function, you simply call it by its name, passing any necessary arguments. Python functions can greatly simplify complex programs by breaking them down into smaller, reusable pieces of code.

## 6.1 Python Functions

In Python, a function is a block of code that performs a specific task and can be reused throughout your program. Functions are defined using the "def" keyword, followed by the function name and a set of parentheses for any input parameters. For example, you can define a function called “greet” that takes in a parameter called “name” and prints out a greeting message: “Hello, name!”. Functions can also return a value using the “return” statement, for example, a function called “add” that takes in two parameters “a” and “b” and returns their sum. Functions are called by their name, followed by the parentheses and any necessary input arguments. Functions are useful for organizing and modularizing your code, making it easier to read, understand, and maintain. They also allow you to reuse the same code multiple times, without having to write it over and over again.

## 6.2 Advantages of Python

There are several advantages to using Python as a programming language:

- 1. Easy to Learn and Read: Python has a simple, easy-to-learn syntax which makes it a great language for beginners. It also uses indentation to indicate code blocks, making it more readable than other languages.
- 2. Large and Active Community: Python has a large and active community, which means that there are many resources available for learning and troubleshooting. Additionally, the community continually develops and maintains a wide range of libraries and frameworks, which makes development faster and more efficient.
- 3. Versatile and Cross-Platform: Python can be used for a wide range of applications, including web development, scientific computing, data analysis, artificial intelligence, and more. It also runs on a variety of platforms, including Windows, Mac, and Linux.
- 4. Plenty of Libraries and Frameworks: Python has a wealth of libraries and frameworks available, including NumPy and SciPy for scientific computing, Pygame for game development, and Django and Flask for web development.
- 5. Good for Prototyping: Python’s easy-to-read syntax and short development cycle make it a great choice for prototyping and experimenting with new ideas.
- 6. High-Demand: Python is one of the most popular programming languages, in demand by many industries, such as data science, machine learning, artificial intelligence, and web development.

## 6.3 Types of Functions

A function in Python is a block of reusable code that performs a specific task. Functions can accept input (referred to as arguments or parameters) and return output. Functions are defined using the def keyword, and are called using their name followed by parentheses, with any input passed within the parentheses.

There are two types of functions in Python:

- 1. Python User-defined Functions
- 2. Python Built-in Functions
- 3. Lambda Function
- 4. Recursive Function

- 1. **Built-in functions:** These are the functions that are already available in Python and can be used without importing any modules. Examples include print(), len(), and str().
- 2. **User-defined functions:** These are the functions that are defined by the user and can be reused throughout the program. These can take inputs and can return values.
- 3. **Anonymous or lambda functions:** These are the functions that are small and single-expression functions that are defined without a name, using the "lambda" keyword. These functions are useful for simple operations that can be defined in a single line of code.
- 4. **Recursive Function:** A function that calls itself is said to be recursive. In Python, recursion is a technique where a function calls itself in order to solve a problem.

## 6.4 Built-in Functions

Built-in functions are functions that are already available in Python and can be used without importing any modules. These functions are part of the Python standard library and are always available for use in your code. They can be used to perform a wide variety of tasks, such as converting data types, manipulating strings, and working with mathematical operations.Here's a table of some common built-in functions in Python:
