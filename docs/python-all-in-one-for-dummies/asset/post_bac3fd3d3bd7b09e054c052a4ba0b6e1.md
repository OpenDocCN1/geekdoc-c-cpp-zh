
you want code execution to proceed normally. You can add an `else:` block to your code to handle the situation when there is no error to catch.

```
try:
    The thing that might cause an exception
catch a common exception:
    Explain the problem
catch Exception as e:
    Show the generic error message
else:
    Continue on here only if no exceptions raised
```

If you convert this code to plain English, the logic of the flow is as follows:

- Try to open the file.
- If the file isn't there, tell the user and stop.
- If there's some other error, show the generic error message and stop.
- Otherwise Go on with the rest of the code.

By limiting `try:` to the one thing that's most likely to raise an exception, we can stop the code dead in its tracks before it tries to go any further. But if no exception is raised, the code continues on normally, below the `else`, where the previous exception handlers don't matter anymore. Here is all the code with comments explaining what's going on:

```
try:
    # Open the file named people.csv
    the_file = open("people.csv")
    # Watch for common errors and stop program if it happens.
except FileNotFoundError:
    print("Sorry, I don't see a file named people.csv here")
    # Catch any unexpected error.
except Exception as err:
    print(err)
# Otherwise, if nothing bad has happened by now, just keep going.
else:
    # File must be open by now if we got here.
    print("\n")  # Print a blank line.
    # Print each line from the file.
    for one_line in the_file:
        print(one_line)
    the_file.close()
    print("Success!")
```

> > As always with Python, indentations matter a lot. Make sure you indent your own code as shown in this chapter. Otherwise, your code will not work right.

Figure 7-6 also shows all the code and the results of running that code in VS Code.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_268_0.png)

FIGURE 7-6 Code with try exception handlers, and an else: block for when there are no exceptions.

## Using try ... except ... else ... finally

If you look at the complete syntax for Python exception handling, you'll see one more option at the end, like this:

```
try:
    try to do this
except ErrorType as e:
    if ErrorType happens, execute this
except:
    if something else bad happens, execute this
else:
    if no exceptions, continue on normally here
finally:
    do this code no matter what happened above
```

The finally code is executed when the try block ends no matter what. For example, if you're inside a function and an except block uses return to exit the function, the finally code still executes. Without that kind of feature, the finally block would be the equivalent of putting its code after and outside the try block.

To illustrate, the upcoming code sets a variable named file_is_open to False. Then it attempts to open the file. If the file cannot be opened, the first except block catches the error, so the program doesn't crash. The file_is_open variable remains set to False.

If the file can be opened, the else: block executes, sets the file_is_open variable to True, and then displays the file's contents on the screen.

Finally (in the finally: block), the code checks to see if is_file_open is True, and if it is True, it closes the file. So regardless of the situation, the program will run without crashing and will also ensure that the file is closed before moving on to the next code.

```
# A variable that starts out False.
file_is_open = False

try:
    # Open the file named people.csv
    the_file = open("people.csv")

# Watch for common error and stop program if it happens.
except FileNotFoundError:
    print("Sorry, I don't see a file named people.csv here")

# Otherwise, if nothing bad has happened by now, just keep going.
else:
    # file must be open by now. Set the open status to True.
    file_is_open = True
    # Show the file contents.
    for one_line in the_file:
        print(one_line)
finally:
    # This executes no matter what. So if the file is open, it's closed.
    if file_is_open:
        the_file.close()
    print("File is closed now")
```

If you forget the syntax for Python try ... catch blocks, just ask Copilot, Claude.ai, or other generative AI to write python code for a try, except, else, finally block. That will get you the basic syntax typed up in an example.

These examples illustrate that you can control exactly what happens in a small part of a program that is vulnerable to user errors or other outside exceptions, while allowing other code to run normally.

## Raising Your Own Exceptions

Python has lots of built-in exceptions for recognizing and identifying errors, as you'll see while writing and testing code, especially when you're first learning. However, you aren't limited to the built-in exceptions. If your app has a vulnerability that isn't covered by the built-in exceptions, you can invent your own.

For a detailed list of all the different exceptions that Python can catch, look at https://docs.python.org/3/library/exceptions.html in the Python.org documentation.

The general syntax for raising your own error is

```
raise error
```

Replace error with the name of the known error that you want to raise (such as FileNotFoundError). Or, if the error isn't covered by one of the built-in errors, you can just use raise Exception, and that will execute whatever is under catch Exception: in your code.

As a working example, say you want two conditions to be met for the program to run successfully:

- The people.csv file must exist so that you can open it.
- The people.csv file must contain more than one row of data. The first row contains column names, not data, so if the file has only column headings, you will consider it empty.

Here is an example of how you might handle the exception-handling part of that situation:

```
# A variable that starts out False.
file_is_open = False

try:
    # Open the file named people.csv
    the_file = open('people.csv')
    # Count the number of lines in file.
    line_count = len(the_file.readlines())
    # If there are fewer than 2 lines, raise exception.
    if line_count < 2:
        raise Exception

# Handles missing file error.
except FileNotFoundError:
    print("\nThere is no people.csv file here")

# Handles all other exceptions
except Exception as e:
    print("\nAn unexpected error occurred.")

# Otherwise, if nothing bad has happened by now, just keep going.
else:
    # File must be open by now. Set the open status to True.
    file_is_open = True
    # Reset the file pointer to the beginning of the file.
    the_file.seek(0)
    for one_line in the_file:
        print(one_line)

finally:
    # This executes no matter what. So the file is closed if it was open.
    if file_is_open:
        the_file.close()
    print("File is closed now")
```

So we'll step you through the code. The first lines try to open the people.csv file:

```
try:
    # Open the file named people.csv.
    the_file = open('people.csv')
```

If the people.csv file doesn't exist, execution will jump to the following exception handler, which tells the user the file isn't there:

```
except FileNotFoundError:
    print("\nThere is no people.csv file here")
```

Assuming that the file was found and no error was thrown, and the file is now open, this next line counts how many lines are in the file:

```
line_count = len(the_file.readlines())
```

If the file is empty, the line count will be 0. If the file contains only column headings, like this:

```
Username,FirstName,LastName,DateJoined
```

the length will be 1. You want the rest of the code to run only if the length of the file is 2 or more. So if the line count is less than 2, the code will raise an exception. There is no built-in predefined exception for this. But you can tell the app to raise a general exception with raise Exception (with an uppercase E):

```
if line_count < 2:
    raise Exception
```

The exception handler for general exceptions looks like this:

```
# Handles all other exceptions
except Exception as e:
    print("\n\nAn unexpected error occurred.")
```

If no error occurred, the file is opened, its contents displayed. The file is closed, if it was opened, as in the previous code example.

All exceptions in Python are objects, or instances of classes that inherit from the base class Exception in Python. To create your own exception, you use the Exception class as a base class (much like the Member class was a base class for different types of users). Then you define your error as a subclass of that base class.

Within your code, define a custom exception class using this code:

```
class CustomException(Exception):
    def __init__(self, message="A custom exception occurred"):
        self.message = message
        super().__init__(self.message)
```

The CustomException class inherits from the Exception class, which means it can look and act like any predefined exception, but use your own wording.
