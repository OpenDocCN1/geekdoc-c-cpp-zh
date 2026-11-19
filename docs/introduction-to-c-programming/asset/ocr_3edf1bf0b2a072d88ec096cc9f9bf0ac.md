```
else if (counter > 20)
    cout << "The number is greater than 20." << endl;
else
    cout << "The number is between 10 and 20." << endl;

// Same code using a block instead
cout << endl << "Enter a number: ";
cin >> counter;
if (counter < 10) {
    if (counter < 5)
        cout << "The number is less than 5." << endl;
}
else if (counter > 20)
    cout << "The number is greater than 20." << endl;
else
    cout << "The number is between 10 and 20." << endl;

return 0;
}
```

# Possible modifications to this sample program that you can try as separate exercises:

+   - Get an integer value from the user and determine if it is greater than 100. If it is, multiply the value by 5, subtract 8 from that value, and display the result. If the value is less than or equal to 100, get a second value from the user, add the two values together, and display their sum.
+   - Get two decimal numbers (float) from the user. You plan on dividing the first number by the second, but you want to make sure that you don't attempt to divide by 0. If the second number is 0.0f, display an appropriate message; otherwise display the result of dividing the first number by the second.
+   - Prompt the user to enter the current month as a string in lowercase (like "september"). Display the number of days in the month that they specified, knowing September, April, June, and November have 30 days, February has 28, and all the others have 31.
+   - Prompt the user to enter the current month as an integer code (1 for January, 2 for February, etc. and 12 for December). Display the number of days in the month that they specified, knowing September, April, June, and November have 30 days, February has 28, and all the others have 31.
+   - Prompt the user to enter his course grade as an integer. Determine and display his corresponding letter grade, assuming A: 90–100, B: 80–89, C: 70–79, D: 60–69, F: 0–59.
+   - Prompt the user to enter his course grade as a decimal value (float). Determine and display his corresponding letter grade, assuming A: 89.5–100, B: 79.5–89.5, C: 69.6–79.6, D: 59.5–69.5, F: 0–59.5.