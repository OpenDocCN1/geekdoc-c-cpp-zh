```
CNG.EXCP();
cout << "Program terminating." << endl;
return 2;
catch (...)
{
    cout << "Unexpected Exception occurred." << endl;
    cout << "Program Failure" << endl;
    return 1; }
}
cout << "Program termination." << endl;
return 0;
}
```

Only one occurrence of a try-throw-catch exception-handling procedure is demonstrated in this program. However try, throw, and catch can be used at any points in the application program where processing of exceptions is required.

When valid values are entered, the program's run-time interaction appears as follows:

```
Enter two integers (control-z to end) 123 234
The quotient is: 0.525641
```

When a zero value is entered for the denominator the following interaction is seen:

```
Enter two integers (control-z to end) 2 0
Division by Zero not allowed.
```

Thereafter, the program can gather and retain current data values in the program and shut down the program gracefully, or the program may abandon the invalid data values and return to the data acquisition process within the while loop.

However, when invalid values are entered, the following program interaction is seen:

```
Enter two integers (control-z to end) abc asd
Invalid data value entered.
Program terminating.
```

We terminate the program processing for this case because the input process does not clear the invalid characters from the input buffer of the cin object. If the program flow is directed back to the main line of the execution, the program would produce an endless