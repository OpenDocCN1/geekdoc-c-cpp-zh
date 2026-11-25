The output reflects running the program three times, first passing in an array size of 5, then 50,000, and finally 12:

```
Enter the array size: 5
Too small! Received: 5
Done

Enter the array size: 50000
Too big! Received: 50000
Done

Enter the array size: 12
intArray[0] OK
intArray[1] OK ...
intArray[2] OK ...
intArray[3] OK ...
intArray[4] OK ...
intArray[5] OK ...
intArray[6] OK ...
intArray[7] OK ...
intArray[8] OK ...
intArray[9] OK ...
intArray[10] OK ...
intArray[11] OK
Unable to process your input
Done
```

Listing 24.2 declares a virtual function in the XSize class, printError(), that displays an error message and the actual size of the class. This is overridden in each of the derived classes.

On line 147, the exception object is declared to be a reference. When printError() is called with a reference to an object, polymorphism causes the correct version of printError() to be invoked. The first time through the user asks for an array of size 5. This causes the XTooSmall exception to be thrown; that is the xSize exception caught on line 147. The second time through the user asks for an array of 50,000 and that causes the XTooBig exception to be thrown. This is also caught on line 147, but polymorphism causes the right error string to print. When the user finally asks for an array size 12, the array is populated until the XBoundary exception is thrown and caught on line 143.

# Writing Professional-Quality Code

With templates and exceptions under your belt, you are well-equipped with some of the more advanced aspects of C++. Before you put the book down, it's worthwhile to take a moment to discuss some points about writing professional-quality code. When you go beyond hobbyist interest and work as part of a development team, you must write code that not only works but can be understood by others. Your code also must