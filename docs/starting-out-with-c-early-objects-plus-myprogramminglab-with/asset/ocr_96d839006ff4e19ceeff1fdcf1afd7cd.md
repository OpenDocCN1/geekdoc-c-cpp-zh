# Figure 18-5

![](bbox=[0.3, 0.13, 0.7, 0.24])

Figure 18-6 shows the state of the member variables after all five calls to the push function. Now top has value 5, and the stack is full.

# Figure 18-6

![](bbox=[0.3, 0.35, 0.7, 0.46])

Notice that the pop function uses a reference parameter, value. The value that is popped off the stack is copied into value so it can be used later in the program. Figure 18-7 depicts the state of the class members and the value parameter, just after the first value is popped off the stack.

# Figure 18-7

![](bbox=[0.3, 0.6, 0.7, 0.71])

The program continues to call the pop function until all the values have been removed from the stack.

# Handling Stack Exceptions

As you learned in Chapter 16, the C++ try/catch statement can be used to catch and recover from exceptions, thereby allowing the program to avoid being terminated. The following program shows how a program using the IntStack class can catch the exceptions that it throws. The program tries to store in the stack more values than the stack can handle, causing push to throw the overflow exception. The main function catches the exception and prints an explanatory error message.