
In summary, the try block contains the code that may raise an exception, the except block contains the code that will be executed if an exception is raised and the finally block contains code that will always be executed regardless of whether an exception was raised or not.

## 8.3.2 Catching Specific Exceptions in Python

In Python, you can catch specific exceptions by using the except statement along with the specific exception you want to catch. For example:

```
try:
    x = 1 / 0
except ZeroDivisionError:
    print("Cannot divide by zero.")
```

In this example, the try block contains a division operation that may raise a ZeroDivisionError exception, and the except block contains a message that will be printed if the exception is raised.

You can also catch multiple specific exceptions in a single except block by providing a tuple of exception types.

```
try:
    x = int("hello")
except (ValueError, TypeError):
    print("Invalid input.")
```

In this example, the try block contains a conversion operation that may raise a ValueError or TypeError exception, and the except block contains a message that will be printed if either of those exceptions is raised. You can also use the as keyword to assign the raised exception to a variable.

```
try:
    x = 1 / 0
except ZeroDivisionError as e:
    print("Cannot divide by zero. Reason: ", e)
```

In this example, the ZeroDivisionError exception is caught and assigned to the variable e, which can be used to access the exception's information. It's also a good practice to catch the most specific exception first, and then catch more general exceptions. This is because if you catch a general exception first, it will catch all the exceptions including the specific one, thus not giving a chance for the specific exception to be handled.

## 8.3.3 try...finally

In Python, the try and finally statements are used to handle exceptions (i.e. run-time errors) in a controlled way. The try block contains the code that may raise an exception, and the finally block contains code that will always be executed, whether an exception is raised or not.

Here's an example of how to use the try and finally statements in a program:

```
try:
    # code that may raise an exception
    x = 1 / 0
except ZeroDivisionError:
    # code to handle the exception
    print("Cannot divide by zero!")
finally:
    # code that will always be executed
    print("The 'try' block has finished executing.")
```

In the above code, the try block contains the code x = 1 / 0, which raises a ZeroDivisionError exception because it is attempting to divide by zero. The except block then catches the exception and prints a message to the user. The finally block then runs and prints another message, indicating that the try block has finished executing. It is important to note that the finally block will always be executed, even if there is a return statement or an unhandled exception in the try block.

## 8.4 Python User Defined Exceptions

In Python, you can define your own custom exceptions by creating a new class that inherits from the built-in Exception class. This allows you to create specific types of exceptions that are tailored to the needs of your program.

Here's an example of how to create a custom exception class:

### Code 8.4: Illustrating the use of raise keyword in user defined exception.

```
class CustomException(Exception):
    def __init__(self, message):
        self.message = message
raise CustomException("This is a custom exception.")
```

In the above code, we create a new class called CustomException that inherits from the built-in Exception class. We also define an __init__ method that takes a message as an argument, which allows us to specify a custom error message when we raise the exception.

Here's an example of how you might use the custom exception in a program:

### Code 8.5: A program to validate the age.

```
class InvalidAgeError(Exception):
    pass

def validate_age(age):
    if age < 0:
        raise InvalidAgeError("Age cannot be negative.")
    elif age > 150:
        raise InvalidAgeError("Age cannot be greater than 150.")
    else:
        print("Age is valid.")

try:
    validate_age(-5)
except InvalidAgeError as e:
    print(e)
```

In this example, we define a function validate_age that raises an InvalidAgeError exception if the age passed to it is less than 0 or greater than 150. We then call the function in a try block and catch the exception if it is raised, printing the error message.

## 8.5 Summary

In this chapter, we covered the topics of interpreting time errors (syntax errors) and run-time errors, also known as exceptions. Python has a variety of built-in exceptions that can be used to handle different situations that may arise during the execution of a program. Additionally, users have the capability to create their own custom exceptions to handle specific circumstances. We discussed the use of the try, except, and finally constructs, providing examples to illustrate their use. Furthermore, we explained how to create user-defined exceptions and provided an example to demonstrate its usage.

## Review Questions

- 1. What is an exception in Python?
- 2. How do you handle exceptions in Python?
- 3. What is the purpose of the try...except statement in Python?
- 4. What is the syntax for raising an exception in Python?
- 5. What is a built-in exception in Python and how is it used?
- 6. What is the difference between an error and an exception in Python?
- 7. What is a traceback in Python and how can it be used?
- 8. What is a user-defined exception in Python and how is it created?
- 9. What is the purpose of the finally clause in a try...except statement in Python?
- 10. What is the purpose of the assert statement in Python?
- 10. Which of the following is not a built-in exception in Python?
  - (a) ZeroDivisionError
  - (b) IndexError
  - (c) UserWarning
  - (d) ImportError
- 11. Which of the following is true about exception handling in Python?
  - (a) The try...except statement can handle any type of exception
  - (b) The finally clause is optional in a try...except statement
  - (c) User-defined exceptions cannot be raised in Python
  - (d) The raise statement is used to handle exceptions in Python

![](img/c8f08e2fad2cfd1ff9544e7d16fbacf0_196_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## File Management in Python

- Operations on Files
- write() and read() Methods
- Python File Methods
- Renaming and Deleting Files
- Directories in Python

Python provides several ways to work with files, including the built-in open() function, which allows you to read, write and manipulate files in various modes (e.g. read-only, write-only, and read-write). The open() function returns a file object, which you can use to perform various operations on the file, such as reading or writing its contents. Additionally, the os and shutil modules provide additional functionality for working with files and directories, such as creating, renaming, and deleting files and directories, and navigating the file system.

## 9.1 Operations on Files

There are several operations you can perform on files in Python, some of the most common include:

- 1. Reading a file: You can use the read() method of a file object to read the entire contents of a file into a string, or you can use the readline() method to read individual lines of the file.

- 2. Writing to a file: You can use the write() method of a file object to write a string to a file. If you want to add new content to an existing file, you can open the file in "append" mode.

- 3. Updating a file: You can use the seek() method of a file object to move the file pointer to a specific position in the file, and then use the write() method to overwrite the contents of the file at that position.

- 4. Closing a file: Once you have finished working with a file, you should close it using the close() method of the file object.

- 5. Renaming and deleting a file: Python provides functions like os.rename(), os.remove() etc. which can be used to rename and delete files.

- 6. File handling can also be done using context manager with the help of “with” statement, this will automatically close the file when the block of code is exited.

- 7. Iterating through the file: The for loop can be used to iterate through the lines of a file.

- 8. Copying a file: shutil.copy2() function can be used to copy a file from one location to another, while preserving the metadata of the original file.

- 9. Moving a file: shutil.move() can be used to move a file from one location to another.

These are just a few examples of the many operations you can perform on files in Python. The os and shutil modules provide additional functionality for working with files and directories, such as creating, renaming, and deleting files and directories, and navigating the file system.

### 9.1.1 Opening a File

In Python, the built-in open() function is used to open a file. The basic syntax for opening a file is:

```
file_object = open(file_name, mode)
```

where file_name is the name of the file you want to open, and mode is a string that specifies the mode in which the file should be opened. The mode can be "r" for reading, "w" for writing, "a" for appending, and "b" for binary mode.
