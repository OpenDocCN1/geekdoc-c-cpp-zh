# Syntax 7.3 Handling Exceptions

```
Syntax
try :
    statement
    statement
    ...
except ExceptionType :
    statement
    statement
except ExceptionType as varName :
    statement
    statement
    ...

This function can raise an
IOError exception.

try :
    infile = open("input.txt", "r")
    line = infile.readline()
    process(line)
except IOError :
    print("Could not open input file.")
except Exception as exceptObj :
    print("Error:", str(exceptObj))

When an IOError is raised,
execution resumes here.

Additional except clauses
can appear here. Place
more specific exceptions
before more general ones.

This is the exception object
that was raised.
```

Here is an example:

```
try :
    filename = input("Enter filename: ")
    infile = open(filename, "r")
    line = infile.readline()
    value = int(line)
    ...
except IOError :
    print("Error: file not found.")
except ValueError as exception :
    print("Error:", str(exception))
```

Two exceptions may be raised in this try block:

+   - The open function can raise an IOError exception if the file with the given name
+     cannot be opened.
+   - The int function can raise a ValueError exception if the string contains any charac-
+     ters that cannot be part of a integer literal.

If either of these exceptions is actually raised, then the rest of the instructions in the
try block are skipped. Here is what happens for the various exception types:

+   - If an IOError exception is raised, then the except clause for the IOError exception is
+   executed.