If you are running a program that no longer accepts input because you entered bad data, you can prompt the user for a correct statement; you can prompt again until the user enters good data or break out of the program.

4. The following changes must be made to the getInt() function:

+   - Add a string to hold the user's invalid data.
+   - When the invalid data is entered, the cin object no longer works, so must use the clear() function to clear it. You will add a class to clear() within the decision that determines whether the entered value is not an integer.
+   - Read in the rest of the data from the input buffer and store it in the string declared for that purpose.
+   - Replace the instantiation of the runtime_error with a NonIntegerException to which you pass the string of bad data.

The four bold statements in the code below accomplish these tasks:

```
int getInt(string prompt)
{
    int integer;
    string badData;
    cout << prompt;
    cin >> integer;
    if(!(cin >> integer))
    {
        cin.clear();
        cin >> badData;
        NonIntegerException e(badData);
        throw e;
    }
    return integer;
}
```

5. In the program's main() method, change the parameter type in the catch block to NonIntegerException.

6. Within the catch block, following the statement that displays the what() value, add the following statement that displays the value of the invalid data:
cout << "The entered value was " << e.getNonIntegerData();

7. Save the program, compile, and execute it. If you enter an integer for the age, the getInt() method ends normally, nothing is thrown, the catch block in main() is bypassed, and age is simply displayed by the last statement in the program. However, if you enter non-integer data, the execution is similar to that shown in Figure 12-41: An exception object is created, supplied with the improperly-entered data, and thrown to the main() function where several actions are taken—the what() method value is displayed, the bad data is displayed, and the user is informed that age is being set to 0. Then, following the catch block, the last output statement of the program displays age.