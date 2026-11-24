```
try:
    # Open file and shows its name.
    thefile = open('people.csv')
    print(thefile.name)
    print(thefile.wookems())
except FileNotFoundError:
    print("Sorry, I don't see a file named people csv here")
```

Granted, that doesn't do anything to help with the bad method name. But the bad method name isn't really an exception, it's a programming error that needs to be corrected in the code by replacing .wookems() with whatever method name you really want to use. But at least the error message you see isn't the misleading Sorry, I don't see a file named people.csv here error. This code just works, and so the regular error — object has no attribute 'wookems' — shows instead, as in Figure 7-5.

![](bbox=[0.22, 0.37, 0.89, 0.61])

Again, if you're thinking about handling the .wookems error, that's not an exception for which you'd write an exception handler. Exceptions occur when something outside the program upon which the program depends isn't available. Programming errors, like nonexistent method names, are errors inside the program and have to be corrected inside the program by the programmer who writes the code.

# Keeping Your App from Crashing

You can stack up except: statements in a try block to handle different errors. Just be aware that when the exception occurs, it looks at each one starting at the top. If it finds a handler that matches the exception, it raises that one. If some exception occurred that you didn't handle, then you get the standard Python error message. But there's a way around that too.