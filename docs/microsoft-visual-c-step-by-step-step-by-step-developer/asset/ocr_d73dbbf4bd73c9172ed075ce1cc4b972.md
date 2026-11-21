As an alternative to using Quick Find, you can locate the methods in a class by using the Class Members dropdown list above the Code and Text Editor window, on the right. This dropdown list displays all the methods in the class, along with the variables and other items that the class contains. (You’ll learn more about these items in later chapters.) In the dropdown list, choose the typeSelectionChanged method; the cursor moves directly to the typeSelectionChanged method in the class.

![](bbox=[0.176, 0.19, 0.81, 0.65])

If you have programmed using another language, you can probably guess how the typeSelectionChanged method works. If not, Chapter 4, “Using decision statements,” makes this code clear. At present, all you need to understand is that when the user selects an item in the ListBox control, the details of the item are passed to this method, which then uses this information to determine what happens next. For example, if the user selects the float value, this method calls another method named showFloatValue.

+   5. Scroll down through the code and find the showFloatValue method, which looks like this:

```
private void showFloatValue()
{
    float floatVar;
    floatVar = 0.42F;
    value.Text = floatVar.ToString();
}
```