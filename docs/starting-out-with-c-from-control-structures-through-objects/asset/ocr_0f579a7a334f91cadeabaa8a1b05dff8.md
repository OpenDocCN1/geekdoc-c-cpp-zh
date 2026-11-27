```
catch ( Rectangle::NegativeWidth)
{
    cout << "Please enter a nonnegative value: ";
    cin >> width;
}
}
// Get the rectangle's length.
cout << "Enter the rectangle's length: ";
cin >> length;
// Store the length in the myRectangle object.
tryAgain = true;
while (tryAgain)
{
    try
    {
        myRectangle.setLength(length);
        // If no exception was thrown, then the
        // next statement will execute.
        tryAgain = false;
    }
    catch ( Rectangle::NegativeLength)
    {
        cout << "Please enter a nonnegative value: ";
        cin >> length;
    }
}
// Display the area of the rectangle.
cout << "The rectangle's area is "
     << myRectangle.getArea() << endl;
return 0;
}
```

```
Program Output with Example Input Shown in Bold
Enter the rectangle's width: -1 [Enter]
Please enter a nonnegative value: 10 [Enter]
Enter the rectangle's length: -5 [Enter]
Please enter a nonnegative value: 50 [Enter]
The rectangle's area is 500
```

Let's look at how this program recovers from a NegativeWidth exception. In line 10 a bool flag variable, tryAgain, is defined and initialized with the value true. This variable will indicate whether we need to get a value from the user again. Lines 16 and 17 prompt the user to enter the rectangle's length. Then the program enters the while loop in lines 20 through 34. The loop repeats as long as tryAgain is true. Inside the loop, the Rectangle class's setWidth member function is called in line 24. This statement is in a try block. If a NegativeWidth exception is thrown, the program will jump to the catch statement in line 29. In the catch block that follows, the user is asked to enter a nonnegative number.