```
else if (leftHandSide.Day > rightHandSide.Day)
    result = 1;
else
    result = 0;
return result;
}
```

You should recognize the pattern in this logic by now.

If leftHandSide.Day < rightHandSide.Day and leftHandSide.Day > rightHandSide.Day both are false, the value in the Day properties in both variables must be the same. The Month values and the Year values must also be identical, respectively, for the program logic to have reached this far, so the two dates must be the same, and the program sets the value of result to 0.

The final statement returns the value stored in the result variable.

+   13. On the Debug menu, click Start Without Debugging.

The application is rebuilt and restarted. Once again, the two DateTimePicker controls, first and second, are set to the current date.

+   14. Click Compare.

The following text appears in the text box:

```
first == second : True
first ! = second : False
first < second : False
first <= second : True
first > second : False
first >= second : True
```

These are the correct results for identical dates.

+   15. Click the icon for the second DateTimePicker control, and then click tomorrow's date in the calendar that appears.

+   16. Click Compare.

The following text appears in the text box:

```
first == second : False
first ! = second : True
first < second : True
first <= second : True
first > second : False
first >= second : False
```

Again, these are the correct results when the first date is earlier than the second date.

+   17. Test some other dates, and verify that the results are as you would expect. Click Quit when you have finished.