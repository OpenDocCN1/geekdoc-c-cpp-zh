# Being Specific about Exceptions

The preceding syntax handled the “file not found” error gracefully. But it could be more graceful. For example, if you rename people.csv to people .csv and run the app again, you see the filename on the screen. No error.

Now suppose you add another line of code under the print statement, something along these lines:

```
try:
    # Open file and shows its name.
    thefile = open('people.csv')
    print(thefile.name)
    print(thefile.wookems())
except Exception:
    print("Sorry, I don't see a file named people.csv here")
```

Running this code displays the following:

```
people.csv
Sorry, I don't see a file named people.csv here
```

It must have found the file in order to print the filename (which it does). But then it says it can’t find the file. So what gives?

The problem is in the line except Exception. What that says is “if any exception is raised in this try block, do the code under the except line.” Hmmm, this is not good because the error is actually caused by the line that reads

```
print(thefile.wookems())
```

This line raises an exception because there is no property named wookems() in Python.

To clean this up, you want to replace Exception: with the specific exception you want it to catch. But how do you know what that specific exception is? Easy. The exception that gets raised with no exceptions handling is:

```
FileNotFoundError: [Errno 2] No such file or directory: 'people.csv'
```

That very first word is the name of the exception that you can use in place of the generic Exception name, like this: