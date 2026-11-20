# # BOUNCE BACK FROM ERRORS

Python uses exception handling to make sure your program can recover from errors and continue running when they occur. For example, exception handling is one way to manage incorrect user input.

Say your program requested an integer, but the user entered a string. Normally, the program would display an error message, which is also called throwing an exception, and then stop running.

With exception handling, you can manage that error yourself: you can keep the program running smoothly, display a useful error message to the user—such as “Please enter a number instead”—and give them a chance to fix their problem without restarting the program.

A try-except statement is one tool you can use to handle errors. It is particularly good for providing useful feedback to the user when they enter incorrect input, and it can prevent your program from stopping when an error occurs.

The statement is made up of two parts: the try and the except. The first part, try, is the code you want to run if no errors occur. This code might take input or print a string. The except part of the statement will run only if an error occurs in the try part.

Imagine a bit of code that asks you how many pairs of sunglasses you own (I own three pairs):

```
try:
    noOfSunglasses = int(input("How many sunglasses do you own? "))
except:
    print("Invalid input: please enter a number")
```

This program requires a number. If you enter letters or symbols, it will print “Invalid input: please enter a number”. The error occurs because the int() function can only convert strings that contain only integers 1. If you enter a number, the code will work, but if you enter something that isn’t a number, like many sunglasses, this input will cause an error in the int() function.

By the way, did you notice anything different about this bit of code? It is our first time using a statement that calls for indentation, which is when you type several spaces before typing any text. I’ll discuss indentation more when I cover if statements in Chapter 6 and for loops in Chapters 7 and 9. For now, just make sure you type your code exactly as it appears in this book.

Usually when an error occurs, Python shows a message that is difficult to understand and doesn’t clearly tell the user how to fix the problem. But with try-except, you can stop Python’s error messages from being displayed to the user when they enter the wrong type of data; instead, you can give the user simple, helpful instructions on what to do. Sometimes the user will just press ENTER instead of entering input. Normally, this creates an error, but with the code inside the try-except statement 2, the string “Invalid input: please enter a number” will be printed instead 2.