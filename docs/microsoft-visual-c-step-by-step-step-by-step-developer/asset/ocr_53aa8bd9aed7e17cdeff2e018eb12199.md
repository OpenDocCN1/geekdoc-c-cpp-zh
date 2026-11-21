8. In the original statement in this method, change the string "to do" to intVar.ToString(); The method should now look exactly like this:

```
```csharp
private void showIntValue()
{
    int intVar;
    intVar = 42;
    value.Text = intVar.ToString();
}
```
```

9. On the Debug menu, select Start Debugging. The form appears again.

10. In the Choose a data type list, select int. Confirm that the value 42 is displayed in the Sample Value box.

11. Return to Visual Studio and then, on the Debug menu, select Stop Debugging.

12. In the Code and Text Editor window, find the showDoubleValue method.

13. Edit the showDoubleValue method exactly as shown in bold type in the following code:

```
```csharp
private void showDoubleValue()
{
    double doubleVar;
    doubleVar = 0.42;
    value.Text = doubleVar.ToString();
}
```
```

This code is similar to the showIntValue method, except that it creates a variable called doubleVar that holds double values and is assigned the value 0.42.

14. In the Code and Text Editor window, locate the showBoolValue method.

15. Edit the showBoolValue method exactly as follows:

```
```csharp
private void showBoolValue()
{
    bool boolVar;
    boolVar = false;
    value.Text = boolVar.ToString();
}
```
```

Again, this code is similar to the previous examples, except that boolVar can only hold a Boolean value, true or false. In this case, the value assigned is false.

16. On the Debug menu, select Start Debugging.

17. In the Choose a data type list, select float, double, and bool. In each case, verify that the correct value is displayed in the Sample Value box.

18. Return to Visual Studio and then, on the Debug menu, select Stop Debugging.