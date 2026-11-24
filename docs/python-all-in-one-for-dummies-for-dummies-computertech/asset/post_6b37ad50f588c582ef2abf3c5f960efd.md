
catch (a common exception):
    Explain the problem
catch Exception as e:
    Show the generic error message
else:
    Continue on here only if no exceptions raised
So the logic with this flow is
Try to open the file...
If the file isn't there, tell them and stop.
If the file isn't there, show error and stop
Otherwise...
Go on with the rest of the code.

By limiting the try: to the one thing that's most likely to raise an exception, we can stop the code dead in its tracks before it tries to go any further. But if no exception is raised, then it continues on normally, below the else, where the previous exception handlers don't matter anymore. Here is all the code with comments explaining what's going on:

```
try:
    # Open the file name people.csv
    thefile = open('people.csv')
    # Watch for common error and stop program if it happens.
except FileNotFoundError:
    print('Sorry, I don't see a file named people.csv here')
# Catch any unexpected error and stop program if one happens.
except Exception as err:
    print(err)
# Otherwise, if nothing bad has happened by now, just keep going.
else:
    # file must be open by now if we got here.
    print('\n')  # Print a blank line.
    # Print each line from the file.
    for one_line in thefile:
        print(one_line)
    thefile.close()
    print('Success!')
```

WARNING As always with Python, indentations matter a lot. Make sure you indent your own code as shown in this chapter or your code may not work right.

Figure 7-6 also shows all the code and the results of running that code in VS Code.

![](img/dcee1ad8be3cf272156328b546ca6285_274_0.png)

FIGURE 7-6: Code with try, except, handlers, and an else for when there are no exceptions.

## Using try ... except ... else ... finally

If you look at the complete syntax for Python exception handling, you'll see there is one more option at the end, like this:

```
try:
    try to do this
except:
    if x happens, stop here
except Exception as e:
    if something else bad happens, stop here
else:
    if no exceptions, continue on normally here
finally:
    do this code no matter what happened above
```

The finally: block, if included, is the code that runs whether an exception occurs or not. This pattern tends to be used in more complex apps, such as those in which a new chunk of code that's dependent on the availability of some external resource is called after some series of events is carried out. If the resource is available, the code plays out, but if the resource isn't available, some other code executes.

To illustrate, here is some code that expects to find an external resource named people.csv to be available to the code.

```
print('Do this first')
try:
    open('people.csv')
except FileNotFoundError:
    print('Cannot find file named people.csv')
except Exception as e:
    print('e')
else:
    print('Show this if no exception.')
finally:
    print('This is in the finally block')
print('This is outside the try...except...else...finally')
```

When you run this code with a file named people.csv in the folder, you get this output:

```
Do this first
Show this if no exception.
This is in the finally block
This is outside the try...except...else...finally
```

None of the exception-reported code executed because the open() statement was able to open the file named people.csv.

Run this same code without a file named people.csv in the same folder, you get the following result. This time the code reports that it cannot find a file named people.csv. But the app doesn't "crash". Rather, it just keeps on executing the rest of the code.

```
Do this first
Cannot find file named people.csv
This is in the finally block
This is outside the try...except...else...finally
```

What these examples show you is that you can control exactly what happens in some small part of a program that's vulnerable to user errors or other "outside" exceptions, while still allowing other code to run normally.

## Raising Your Own Errors

Python has lots of built-in exceptions for recognizing and identifying errors, as you’ll see while writing and testing code, especially when you’re first learning. However, you aren’t limited to those. If your app has some vulnerability that isn’t covered by the built-in exceptions, you can invent your own.

![](img/dcee1ad8be3cf272156328b546ca6285_276_0.png)

For a detailed list of all the different exceptions that Python can catch, take a look at https://docs.python.org/3/library/exceptions.html in the Python.org documentation.

The general syntax for raising your own error is:

```
raise error
```

Replace error with the wording of the known error that you want to raise (such as FileNotFoundError). Or, if the error isn’t covered by one of those built-in errors, you can just raise Exception and that will execute whatever is under catch Exception: In your code.

As a working example, let’s say you want two conditions to be met for the program to run successfully:

- The people.csv file must exist so you can open it.
- The people.csv file must contain more than one row of data (the first row is just column names, not data, but if it has only column headings we want to consider it empty.

Here is an example of how you may handle that situation, just looking at the exception handling part:

```
try:
    # Open the file (no error check for this example)
    theFile = open('people.csv')
    # Count the number of lines in file
    lineCount = len(theFile.readlines())
    # If there is fewer than 2 lines, raise exception.
    if lineCount < 2:
        raise Exception
# Handles missing file error.
except FileNotFoundError:
    print('There is no people.csv file here')
# Handles all other exceptions
except Exception as e:
    # Show the error:
    print("\nFailed. The error was " + str(e))
    # Close the file:
    thefile.close()
```

So let's step through it. The first lines try to open the people.csv file:

```
try:
    # Open the file (no error check for this example).
    thefile = open('people.csv')
```

We know that if the people.csv file doesn't exist, execution will jump to this exception handler, which tells the user the file isn't there:

```
except FileNotFoundError:
    print("\nThere is no people.csv file here")
```

Assuming that didn't happen and the file is now open, this next line counts how many lines are in the file:

```
line_count = len(thefile.readlines())
```

If the file is empty, the line count will be 0. If the file contains only column headings, like this:

```
Username,Firstname,Lastname,DateJoined
```

... then the length will be 1. We want the rest of the code to run only if the length of the file is 2 or more. So if the line count is less than 2 the code can raise an exception. You may not know what that exception is, so you tell it to raise a generic exception, like this:

```
if line_count < 2:
    raise Exception
```

The exception handler in the code for general exceptions looks like this:

```
# Handles all other exceptions
except Exception as e:
    # Show the error:
    print("\nFailed. The error was " + str(e))
    # Close the file:
    thefile.close()
```

The `e` grabs the actual exception, and then the next `print` statement shows what that was. So, let's say you run that code and `people.csv` is empty or incomplete. The output will be:

```
Failed: The error was
```

Notice there is no explanation of the error. That's because error that Python can recognize on its own was found. You could raise a known exception instead. For example, rather than raising a general `Exception`, you can raise a `FileNotFoundError`, like this:

```
if line_count < 2:
    raise FileNotFoundError
```

But if you do that, the `FileNotFoundError` handler is called and displays There is no people.csv file, which isn't really true in this case, and it's not the cause of the problem. There is a `people.csv` file; it just doesn't have any data to loop through. What you need is your own custom exception and handler for that exception.

All exceptions in Python are actually objects, instances of the built-in class named `Exception` in Python. To create your own exception, you first have to import the `Exception` class to use as a base class (much like the `Member` class was a base class for different types of users). Then, under that, you define your own error as a subclass of that. This code goes up at the top of the file so it's executed before any other code tries to use the custom exception:

```
# Define Python user-defined exceptions
class Error(Exception):
    """Base class for other exceptions"""
    pass

# Your custom error (inherits from Error)
class EmptyFileError(Error):
    pass
```

As before, the word `pass` in each class just tells Python “I know this class has no code in it, and that's okay here. You don't need to raise an exception to tell me that.”
