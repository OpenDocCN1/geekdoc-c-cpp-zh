
## Handling Errors Gracefully

The best way to handle this kind of error is to not show what Python normally shows for this error. Instead, it would be best to replace that with something the person that's using the app is more likely to understand. To do that, you can code a try...except block using this basic syntax:

```
try:
    # The things you want the code to do
except Exception:
    # What to do if it can't do what you want it to do
```

Here's how we can rewrite the showfilecontents.py code to handle the missing (or misspelled) file error:

```
try:
    # Open file and shows its name.
    thefile = open('people.csv')
    print(thefile.name)
except Exception:
    print("Sorry, I don't see a file named people.csv here")
```

Because we know that if the file the app is supposed to open may be missing, we start with try: and then attempt to open the file under that. If the file opens, great, the print() statement runs and shows the filename. But if trying to open the file raises an exception, the program doesn't "bomb" and display a generic error message. Instead it shows a message that's better for the average computer user, as shown in Figure 7-4.

![](img/dcee1ad8be3cf272156328b546ca6285_268_0.png)

FIGURE 7-4: showfilecontents.py catches the error and displays something nice.

## Being Specific about Exceptions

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

```
try:
    # Open file and shows its name.
    thefile = open('people.csv')
    print(thefile.name)
    print(thefile.wookems())
except FileNotFoundError:
    print("Sorry, I don't see a file named people.csv here")
```

Granted, that doesn't do anything to help with the bad method name. But the bad method name isn't really an exception, it's a programming error that needs to be corrected in the code by replacing .wookems() with whatever method name you really want to use. But at least the error message you see isn't the misleading Sorry, I don't see a file named people.csv here error. This code just works, and so the regular error — object has no attribute 'wookems' — shows instead, as in Figure 7-5.

![](img/dcee1ad8be3cf272156328b546ca6285_270_0.png)

Again, if you're thinking about handling the .wookems error, that's not an exception for which you'd write an exception handler. Exceptions occur when something outside the program upon which the program depends isn't available. Programming errors, like nonexistent method names, are errors inside the program and have to be corrected inside the program by the programmer who writes the code.

## Keeping Your App from Crashing

You can stack up except: statements in a try block to handle different errors. Just be aware that when the exception occurs, it looks at each one starting at the top. If it finds a handler that matches the exception, it raises that one. If some exception occurred that you didn't handle, then you get the standard Python error message. But there's a way around that too.

If you want to avoid all Python error messages, you can just make the last one except Exception: so that it catches any exception that hasn’t already be caught by any preceding except: in the code. For example, here we just have two handlers, one for FileNotFound, and one for everything else:

I know you haven’t learned about open and readline and close, but don’t worry about that. All we care about here is the exception handling, which is the try: and except: portions of the code — for now.

```
try:
    # Open file and shows its name.
    thefile = open('people.csv')
    # Print a couple blank lines then the first line from the file.
    print('\n\n', thefile.readline())
    # Close the file.
    thefile.close()

except FileNotFoundError:
    print("Sorry, I don't see a file named people.csv here")
except Exception:
    print("Sorry, something else went wrong")
```

Running this code produces the following output:

```
Username,FirstName,LastName,Role,DateJoined
Sorry, something else went wrong
```

The first line shows the first line of text from the people.csv file. The second line is the output from the second except: statement, which reads Sorry, something else went wrong. This message is vague and doesn’t really help you find the problem.

Rather than just print some generic message for an unknown exception, you can capture the error message in a variable and then display the contents of that variable to see the message. As usual, you can name that variable anything you like, though a lot of people use e or err as an abbreviation for error.

For example, consider the following rewrite of the preceding code. The generic handler, except Exception now has an as e at the end, which means “whatever exception gets caught here, put the error message in a variable named e.” Then the next line uses print(e) to display whatever is in that e variable:

```
try:
    # Open file and shows its name.
    thefile = open('people.csv')
    # Print a couple blank lines then the first line from the file.
    print("\n", thefile.readline())
    thefile.wigwam()

except FileNotFoundError:
    print("Sorry, I don't see a file named people.csv here")
except Exception as e:
    print(e)
```

Running this code displays the following:

```
Username,FirstName,LastName,Role,DateJoined
._io.TextIOWrapper object has no attribute 'wigwam'
```

The first line with Username, Firstname and so forth is just the first line of text from the people.csv file. There's no error in the code, and that file is there, so that all went well. The second line is this:

```
._io.TextIOWrapper object has no attribute 'wigwam'
```

This is certainly not plain English. But it's better than "Something else went wrong." At least the part that reads object has no attribute 'wigwam' lets you know that the problem has something to do with the word wigwam. So you still handled the error gracefully, and the app didn't "crash." And you at least got some information about the error that should be helpful to you, even though it may not be so helpful to people who are using the app with no knowledge of its inner workings.

## Adding an else to the Mix

If you look at code written by professional Python programmers, they usually don't have a whole lot of code under the try:. This is because you want your catch: blocks to catch certain possible errors and top processing with an error message should the error occur. Otherwise, you want it to just continue on with the rest of the code (which may also contain situations that generate other types of exceptions).

A more elegant way to deal with the problem uses this syntax:

```
try:
    .... The thing that might cause an exception
```
